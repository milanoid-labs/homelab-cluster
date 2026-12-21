# Proxmox host metrics

The Proxmox host (`proxmox`, 192.168.1.200) is outside the k3s cluster, so its exporter is
set up by hand. Prometheus scrapes it via
`monitoring/configs/staging/scrape/proxmox.yaml`, and the "Proxmox Host" Grafana dashboard
(`monitoring/configs/staging/dashboards/proxmox.json`) is built on it.

- `prometheus-node-exporter` (Debian package) on :9100 provides RAM, CPU and coretemp (hwmon).
- node_exporter can't see LVM thin pool usage, so `lvm-thin-textfile.sh` runs every minute
  and writes `proxmox_lvm_thin_*` metrics for the textfile collector.
- SMART/NVMe health (`smartmon_*`, `nvme_*`) comes from `prometheus-node-exporter-collectors`,
  a Recommends of the exporter package, via its smartmon and nvme timers (every 15 min).
  It needs `smartmontools` and `nvme-cli`, which Proxmox already ships.

## Install (as root on the host)

The Debian package's node_exporter reads textfiles from `/var/lib/prometheus/node-exporter`
by default (compiled in; `ARGS` in `/etc/default/prometheus-node-exporter` stays empty). On
other distros, add `--collector.textfile.directory=/var/lib/prometheus/node-exporter`.

```bash
apt install -y prometheus-node-exporter
install -m 755 lvm-thin-textfile.sh /usr/local/bin/
install -m 644 lvm-thin-textfile.service lvm-thin-textfile.timer /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now lvm-thin-textfile.timer
curl -s localhost:9100/metrics | grep -E '^proxmox_lvm_thin|coretemp|^smartmon_device_smart_healthy|^nvme_critical_warning'
```

## Nexus Hugging Face disk (iSCSI from the NAS)

LXC 203 (Nexus) keeps the `huggingface` blob store on its own disk: a 400 GB thin LUN
`proxmox-nexus-hf` on the NAS, mapped to the Synology default target. In DSM → SAN Manager →
Hosts, the host `proxmox` (initiator `iqn.1993-08.org.debian:01:e7584cef5da0`) has Read/Write
on that LUN only. Nexus config: `milanoid-labs/nexus-config-terraform` (README "Hugging Face").

- open-iscsi logs in at boot: one node record, the IPv4 portal `192.168.1.36:3260`,
  `node.startup=automatic`. It isn't a Proxmox `iscsi` storage on purpose: that plugin
  rediscovers the NAS's IPv6 portals, can't reach them, and fails every 10 s in pvestatd.
  Don't run a bare `sendtargets` discovery here without deleting the extra records after it:
  it also adds the k3s CSI PVC targets.
- LVM storage `nas-nexus-hf` (VG `nexus-hf`) on the LUN; mp0 of LXC 203 is a 398 GB ext4 LV
  at `/opt/nexus/nexus-data/blobs-hf`, `backup=0` (a cache, not in vzdump).
- `pve-guests-after-iscsi.conf` makes onboot guests wait for the iSCSI login. Without it
  LXC 203 can start before its LV exists and fail.
- If the NAS is down, LXC 203 (all of Nexus) won't start. Start the NAS first; or detach the
  disk with `pct set 203 -delete mp0` (it becomes `unused0`, data kept) and reattach later with
  `pct set 203 -mp0 "nas-nexus-hf:vm-203-disk-0,mp=/opt/nexus/nexus-data/blobs-hf,backup=0"`.
  While it's detached, the `huggingface` blob store must stay unused, or Nexus writes it to the rootfs.

```bash
install -D -m 644 pve-guests-after-iscsi.conf /etc/systemd/system/pve-guests.service.d/after-iscsi.conf
systemctl daemon-reload
iscsiadm -m session          # one session to NAS2.default-target
pvesm status | grep nas-nexus-hf
```

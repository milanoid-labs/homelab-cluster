# llmbox: AMD GPU node

`llmbox` (192.168.1.235) is a Framework Desktop (AMD Ryzen AI Max+ 395 "Strix Halo", 16c/32t,
128 GB unified memory, Radeon 8060S iGPU = ROCm `gfx1151`, 2 TB NVMe) on Ubuntu 26.04, joined
to k3s as an agent on 2026-12-21. It runs GPU/LLM workloads only.

## Host facts (not done by us, keep when rebuilding)

- GPU driver: the in-kernel `amdgpu`; `/dev/kfd` and `/dev/dri/renderD128` (group `render`).
  ROCm user space comes with the container images, nothing ROCm is installed on the host.
- GPU memory: BIOS carve-out 512 MB; kernel cmdline `ttm.pages_limit=31457280
  ttm.page_pool_size=31457280` (4 KiB pages = 120 GiB) lets the iGPU map up to ~120 GB of RAM.
- Swap 8 GB is fine: k3s runs the kubelet with `--fail-swap-on=false`, pods don't swap.

## 1. OS prep (`ssh -t llmbox`)

```bash
# Tailscale must not manage DNS, or it rewrites resolv.conf back to the stub
sudo tailscale set --accept-dns=false
# Static resolv.conf: bypass the systemd-resolved stub that pi-hole's klipper-lb hijacks
sudo rm /etc/resolv.conf
printf '# Static on purpose: bypasses the systemd-resolved stub (127.0.0.53), which\n# pi-hole klipper-lb iptables rules hijack; see homelab-cluster memory/pihole trap.\nnameserver 1.1.1.1\nnameserver 1.0.0.1\nsearch milanoid.net\n' | sudo tee /etc/resolv.conf
sudo apt-get update && sudo apt-get -y full-upgrade
```

Trade-off: llmbox can't resolve `*.ts.net` names itself any more.

**No open-iscsi on purpose** (an exception to the CLAUDE.md rule): `synology-csi-node` doesn't
tolerate the GPU taint, so no iSCSI PVC can land here anyway. If an app on llmbox ever needs
one: install `open-iscsi`, check `/etc/iscsi/initiatorname.iscsi` is unique, and add a
toleration to the CSI node DaemonSet.

## 2. Join k3s

```bash
ssh -t hpmini01 'sudo k3s token create --ttl 1h --description llmbox-join'
```

`/etc/rancher/k3s/config.yaml` on llmbox (mode 600):

```yaml
server: https://192.168.1.231:6443
token: <bootstrap token>
node-ip: 192.168.1.235          # not the tailscale0 address
node-label:
  - homelab.milanoid.net/gpu=amd
node-taint:
  - homelab.milanoid.net/gpu=amd:NoSchedule
```

```bash
# Same version as the cluster (infrastructure/k3s-upgrade-plans/plans.yaml)
ssh -t llmbox 'curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.37.4+k3s1 INSTALL_K3S_EXEC=agent sh -'
kubectl label node llmbox node-role.kubernetes.io/worker=worker   # admin kubectl
```

## What runs on llmbox

| Component | Runs? | Why |
|---|---|---|
| node-exporter | yes | tolerates every taint |
| system-upgrade `agent-plan` jobs | yes | explicit toleration in `infrastructure/k3s-upgrade-plans/plans.yaml` |
| svclb-traefik / svclb-pihole-dns | no | good: no ingress endpoint, no pi-hole DNS trap rules |
| synology-csi-node | no | no open-iscsi here, see above |
| GPU workloads | yes | `nodeSelector: homelab.milanoid.net/gpu: amd` + toleration for `homelab.milanoid.net/gpu` |

Model downloads go through the Nexus Hugging Face proxy (CLAUDE.md, Nexus bullet).

## Remove

```bash
kubectl drain llmbox --ignore-daemonsets --delete-emptydir-data
kubectl delete node llmbox
ssh -t llmbox 'sudo /usr/local/bin/k3s-agent-uninstall.sh'
```

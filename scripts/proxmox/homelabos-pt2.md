# homelabos-pt2: Proxmox VM for castra devcontainers

`homelabos-pt2` is Proxmox VM 301 (192.168.1.237), a standalone Ubuntu 26.04 VM that runs
[castra](https://github.com/mischavandenburg/castra): devcontainers on rootless Podman, reached
over SSH with the ssh-agent forwarded. It is **not** a k3s node.

Why a VM and not the Mac: castra is released and tested only on Linux. macOS builds exist only
as `v0.2.0-rc.*` pre-releases and haven't been tested hands-on (castra issue #1, open as of
2026-12-11). Why not an LXC: rootless Podman in an unprivileged LXC needs nested user
namespaces and fuse-overlayfs, which is fiddly; castra is tested on plain Linux hosts.

Why 26.04: castra is tested on Podman 5. Ubuntu 26.04 ships Podman 5.7, but 24.04 ships 4.9.
castra's CI also runs on Ubuntu 26.04.

## 1. Create the VM (as root on Proxmox)

The Mac key (`~/.ssh/id_rsa.pub`) is already on Proxmox as `/root/kubevirt01.pub`: `cp /root/kubevirt01.pub /root/homelabos-pt2.pub`.

```bash
wget -O /var/lib/vz/import/resolute-server-cloudimg-amd64.qcow2 \
  https://cloud-images.ubuntu.com/resolute/current/resolute-server-cloudimg-amd64.img

qm create 301 --name homelabos-pt2 --ostype l26 --machine q35 \
  --cpu host --cores 4 --memory 8192 --balloon 0 \
  --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-single \
  --agent enabled=1 --onboot 1 --serial0 socket --vga serial0

qm set 301 --scsi0 local-lvm:0,import-from=/var/lib/vz/import/resolute-server-cloudimg-amd64.qcow2,discard=on,ssd=1,iothread=1
qm resize 301 scsi0 80G
qm set 301 --boot order=scsi0

qm set 301 --ide2 local-lvm:cloudinit
qm set 301 --ciuser milan --sshkeys /root/homelabos-pt2.pub \
  --ipconfig0 ip=192.168.1.237/24,gw=192.168.1.1 \
  --nameserver "192.168.1.232 8.8.4.4"
qm start 301
```

- `--cpu host`: faster than the default CPU type. No nested virtualisation is needed.
- `--balloon 0`: fixed RAM, so builds aren't squeezed when the host is short.
- `discard=on`: freed blocks (deleted images) go back to the `local-lvm` thin pool.
- RAM budget: the host has 32 GB. With kubevirt01 (12 GB), this VM (8 GB) and the LXCs running,
  don't also start VM 102 win2022 (8 GB). Drop this VM to 6 GB if the host gets tight.
- 192.168.1.237 didn't answer ping or ARP on 2026-12-11 (.235 is taken by `llmbox`, which is off, and .236 is in use). Keep it out of the router's DHCP range.
- Not a k3s node, so no iSCSI initiator, taint or pi-hole `resolv.conf` workaround is needed.
  It uses pi-hole for DNS like any other LAN host.

Mac `~/.ssh/config`:

```
Host homelabos-pt2
  HostName 192.168.1.237
  User milan
```

## 2. OS prep (`ssh homelabos-pt2`)

```bash
sudo apt-get update && sudo apt-get full-upgrade -y
sudo apt-get install -y qemu-guest-agent podman openssh-client git curl
sudo systemctl start qemu-guest-agent

# Rootless Podman stops containers when the last login session ends; keep them running
sudo loginctl enable-linger milan

podman info --format '{{.Host.Security.Rootless}} {{.Version.Version}}'   # true 5.x
ls /var/run/reboot-required && sudo reboot
```

On Proxmox, `qm agent 301 ping` should now succeed.

## 3. Install castra and the devcontainer CLI (with mise)

```bash
curl https://mise.run | sh
echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc
exec bash

mise use -g node@lts npm:@devcontainers/cli
mise use -g github:mischavandenburg/castra
castra doctor
```

castra puts the full path of its binary into the SSH Host blocks it writes, and `mise up` moves
that path (castra issue #5). After upgrading castra, run `castra up` again in each workspace.

Optional dotfiles, cloned over the forwarded agent on each container's first `up`:

```yaml
# ~/.config/castra/config.yaml
dotfiles:
  repo: git@github.com:<you>/dotfiles.git
```

## 4. Use it

The project repos live on the VM, because castra builds from a local `.devcontainer/` folder.
Forward the agent when you run `up`, so that git and the dotfiles clone work:

```bash
ssh -A homelabos-pt2
git clone git@github.com:<org>/<repo>.git && cd <repo>
castra up
castra ssh <repo>
```

### Straight from the Mac (shell, VS Code Remote-SSH)

castra's own Host blocks (on the VM, in `~/.ssh/castra/`) use `ProxyCommand castra proxy <name>`,
which pipes SSH through `podman exec -i` into the container. The Mac can use the same proxy one
hop further. Mac `~/.ssh/config`:

```
Host *.castra
  ProxyCommand ssh -T homelabos-pt2 '~/.local/share/mise/shims/castra proxy "$(basename %n .castra)"'
  ForwardAgent yes
  StrictHostKeyChecking no
  UserKnownHostsFile /dev/null
  ServerAliveInterval 30
  # must match the devcontainer's remoteUser (see `castra ls --json` on the VM)
  User vscode
```

Then `ssh <repo>.castra` (or VS Code Remote-SSH to `<repo>.castra`). The SSH session runs from
the Mac to the container, so the Mac's agent goes straight to the container and the VM never
holds it. Untested as of 2026-12-11: check the quoting and the shim path the first time.

## Rebuild / remove

Workspaces, images and repos live only on this VM. Push your work before destroying it.

```bash
# on Proxmox
qm stop 301 && qm destroy 301 --purge
```

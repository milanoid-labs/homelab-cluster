# HomeLab

This repo holds code for my HomeLab. I am in the process of learning Kubernetes, GitOps, and Linux as I transition to DevOps and there is no better way than to have a hands on experience. 

### Hardware

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/d9e7abdb-89a0-47ca-9fee-3ea338af9414" />


The Kubernetes cluster has 4 nodes. Three are second-hand mini PCs, picked for low power use and price: two [HP EliteDesk 705 G2 Mini](https://milanoidx.substack.com/p/homelab-the-hardware) and one HP ProDesk 400 G3 DM. The fourth is a VM on a Proxmox host. They sit below the TV set alongside a Sony PlayStation 4 and yet another mini PC with [Batocera](https://batocera.org/) Linux.

| Node | Role | Machine | CPU | RAM | Disk |
|---|---|---|---|---|---|
| `hpmini01` | control plane | HP EliteDesk 705 G2 Mini | AMD PRO A8-8600B (4 cores) | 16 GB | 128 GB SATA SSD |
| `hpmini02` | worker | HP EliteDesk 705 G2 Mini | AMD PRO A8-8600B (4 cores) | 12 GB | 128 GB SATA SSD |
| `hpmini03` | worker | HP ProDesk 400 G3 DM | Intel Core i3-7100T (2 cores / 4 threads) | 16 GB | 256 GB SATA SSD + 250 GB NVMe |
| `kubevirt01` | worker (tainted) | Proxmox VM on an Intel i5-8600T host | 4 vCPU, nested KVM | 12 GB | 100 GB virtual disk |

`kubevirt01` carries the taint `homelab.milanoid.net/kubevirt-runners=true:NoSchedule`, so only KubeVirt VMs for self-hosted GitHub Actions runners land there. Rebuild steps: [`scripts/proxmox/kubevirt01.md`](scripts/proxmox/kubevirt01.md).

Storage comes from a Synology NAS: a shared NFS volume for the media apps, and iSCSI LUNs (Synology CSI, StorageClass `synology-iscsi`) for databases and other apps that need block storage.

### Operating System

Ubuntu 24.04 LTS on every node.

### Kubernetes cluster

The nodes run [K3s](https://k3s.io/), an easy-to-use, lightweight Kubernetes distribution. K3s itself is upgraded by [system-upgrade-controller](https://github.com/rancher/system-upgrade-controller): Renovate bumps the version in `infrastructure/k3s-upgrade-plans/plans.yaml`, and the controller upgrades the control plane first, then the workers one at a time.

### Flux CD (GitOps)

With Flux CD, managing the cluster and deploying applications is driven by git changes. No need to run `kubectl` commands manually. Push a change to the git repository and Flux will take care of the rest.

### ArgoCD

ArgoCD is deployed for testing/evaluation alongside Flux. By convention, it is used for apps under `apps/argocd/`; this README does not imply an enforced isolation boundary from Flux-managed resources. UI available at `argocd.milanoid.net` (LAN/VPN).

Guestbook app health:

[![Guestbook status](https://argocd-badge.milanoid.net/api/badge?name=guestbook&showAppName=true&revision=true)](https://argocd.milanoid.net/applications/guestbook)


### Hosted apps

- Webhosting https://web.milanoid.net/
- Pi-hole (pihole.milanoid.net - LAN/VPN only)
- ArgoCD (argocd.milanoid.net - LAN/VPN only)

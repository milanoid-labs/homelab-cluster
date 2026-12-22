# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

K3s Kubernetes homelab cluster managed via **GitOps with Flux CD**. All changes are driven by Git commits — Flux watches this repo and reconciles automatically. There are no build, test, or lint commands; this is purely declarative YAML.

## Architecture

### Base + Overlay Pattern (Kustomize)

- **`apps/base/<app>/`** — Base manifests: deployment, service, storage (PVC), namespace, kustomization
- **`apps/staging/<app>/`** — Overlays: ingress, SOPS-encrypted secrets, Cloudflare tunnel configs
- **`apps/staging/kustomization.yaml`** — Registry of all deployed apps (add/remove apps here)

### Flux Reconciliation (in `clusters/staging/`)

| Flux Kustomization | Path | Purpose |
|---|---|---|
| `apps.yaml` | `./apps/staging` | All user applications |
| `infrastructure.yaml` | `./infrastructure/controllers/staging` | Controllers (Renovate) |
| `monitoring.yaml` | `./monitoring/` | kube-prometheus-stack (HelmRelease) |
| `persistent-volumes.yaml` | `./persistent-volumes/staging` | NFS PV definitions |
| `workflows.yaml` | `./workflows/staging` | Argo Workflows/CronWorkflows |
| `databases.yaml` | `./databases/staging` | CloudNativePG Postgres clusters (`dependsOn: infrastructure-controllers` for the CRDs; `wait: true` + `healthCheckExprs`, so it's Ready only once every role/database is applied) |
| `dependencytrack.yaml` | `./apps/staging/dependencytrack` | DependencyTrack, split out of `apps` so it can `dependsOn: databases` |
| `llm-serving.yaml` | `./apps/staging/llm-serving` | KServe ServingRuntimes + InferenceServices, split out of `apps` because KServe's webhooks fail closed (a KServe outage would stall every app's dry-run); `dependsOn: infrastructure-controllers` |

All have `interval: 1m0s` and `prune: true`, except `infrastructure.yaml` (`10m0s`, because it pulls upstream git). Most also have SOPS decryption enabled, except `monitoring.yaml`'s `monitoring-controllers` Kustomization (no secrets needed there).

### Shared PostgreSQL (CloudNativePG)

- Operator: HelmRelease in `infrastructure/controllers/base/cloudnative-pg/` (namespace `cnpg-system`).
- One shared `Cluster` named `postgres` in namespace `databases` (`databases/base/postgres/`), 1 instance on `synology-iscsi`, `enablePDB: false` so node drains aren't blocked. Apps connect to `postgres-rw.databases.svc.cluster.local:5432`.
- Apps don't get their own Cluster. Each gets a standalone `DatabaseRole` CR (password from a basic-auth SOPS secret in `databases` with `cnpg.io/reload=true`) and a `Database` CR owned by that role, under `databases/base/<app>/`. Don't use `Cluster.spec.managed.roles`: CNPG treats a role declared in both places as a conflict. Example: `databases/base/dtrack/`.
- The app needs its own copy of the credentials secret in its namespace (CNPG secrets are namespace-local). Nothing syncs the two copies; rotating means editing both and restarting the app.
- An app on the shared Postgres gets its own Flux Kustomization in `clusters/staging/<app>.yaml` with `dependsOn: databases` (not a line in `apps/staging/kustomization.yaml`), so it never starts before its role exists.
- Renovate tracks `imageName:` through a regex custom manager. Postgres minors automerge; majors (offline `pg_upgrade`) and operator chart bumps (0.x) stay manual.
- Backups to S3 aren't set up yet (issue #814).

### Model serving (KServe)

- cert-manager (`infrastructure/controllers/base/cert-manager/`, issues KServe's webhook cert) and KServe v0.21 in **Standard mode** (`infrastructure/controllers/base/kserve/`: plain Deployment + Service + Traefik Ingress + HPA per InferenceService; no Knative/Istio). Hostname template `{{.Name}}-{{.Namespace}}.milanoid.net`.
- Everything runs in namespace `llm` on `llmbox`. `apps/base/llm/` (in `apps`): namespace, PVC `models` (static local PV `llmbox-models`, `/var/lib/llm-models` on the NVMe; Namespace and PVC carry `prune: disabled`), the SOPS `hf-nexus` token and one download Job per model. `apps/base/llm-serving/` (own Flux Kustomization): the namespaced ServingRuntime `vllm-rocm` and the InferenceServices.
- Image: `ghcr.io/milanoid-labs/vllm-rocm-gfx1151` = AMD's `rocm/vllm` gfx1151 build + `chmod 0711 /root` (its Python lives under `/root`, 0700 upstream, so non-root couldn't exec it). Built by `.github/workflows/build-vllm-rocm-image.yml` with `crane mutate --append` (no docker build: the base is ~10 GB). Tag `<base tag>-<sha7>`; Renovate doesn't bump it, a base bump means editing `images/vllm-rocm/Dockerfile`, then the new tag + digest in the runtime, the download Jobs and the ISVC init containers.
- An InferenceService: `storageUri: pvc://models/<org>/<model>` (mounted read-only at `/mnt/models`, no copy), `minReplicas = maxReplicas = 1`, `deploymentStrategy: Recreate` (one GPU: a rolling update would hang), pod `securityContext` uid 1000 + `supplementalGroups [991, 44]` (ServingRuntime has no such field), and an init container waiting for the download Job's `.download-complete` marker. Extra vLLM flags go in `model.args` (appended after the runtime's; last wins).
- GPU memory: the iGPU has no VRAM, vLLM takes `--gpu-memory-utilization` × the 120 GiB GTT (shared system RAM). That memory is **not** charged to the pod's cgroup or seen by the scheduler, so the shares of all models must add up to < 1 by hand. The runtime default is 0.25 (llama32-3b: 30 GiB).
- vLLM needs `Authorization: Bearer <VLLM_API_KEY>` (SOPS secret `vllm-api-key`). Adding a model, the key and calling the API: `scripts/llmbox.md` section 4.
- Chat UI: Open WebUI at `http://chat.milanoid.net` (`apps/{base,staging}/open-webui`, namespace `llm` so it reads `vllm-api-key` directly; on the hpminis, data on `synology-iscsi`). Settings are git-only (`ENABLE_PERSISTENT_CONFIG=false`): a new model server is a new entry in `OPENAI_API_BASE_URLS` (`;`-separated, with its key in `OPENAI_API_KEYS` in the same order). No self-signup; the admin from SOPS secret `open-webui` adds users.

### Secrets Management

SOPS with age encryption. Config in `.sops.yaml` — only `data` and `stringData` fields are encrypted. Edit with: `sops apps/staging/<app>/<app>-secrets.yaml`

### Two Access Patterns

- **Traefik Ingress** — LAN/VPN access via `*.milanoid.net` subdomains (`ingressClassName: traefik`). Pi-hole answers any `*.milanoid.net` with Traefik's IP, but public Cloudflare DNS has only explicit A records (`traefik_records` in `milanoid-labs/milanoid-net-terraform` `dns.tf`), and clients on other resolvers (the Mac on the work VPN) only see those. A new hostname needs a record there.
- **Cloudflare Tunnels** — Public internet access via cloudflared sidecar deployments (2 replicas for HA), routing defined in ConfigMap

An app can use both, with different hostnames (an internal one for LAN/VPN, a public one through its tunnel).

### Storage

- **Shared NFS** (Synology NAS): Single PV `synology-nfs-pv` → single PVC `synology-nfs-pvc` in `downloaders` namespace. `ReadWriteMany`. Used by media apps (sonarr, radarr, bazarr, prowlarr, torrent-client). Due to 1:1 PV-to-PVC binding, all apps sharing NFS must use the same PVC/namespace.
- **iSCSI (Synology CSI)**: StorageClass `synology-iscsi` (`infrastructure/controllers/base/synology-csi/`) dynamically creates a LUN on the NAS per PVC. `ReadWriteOnce`, ext4. Use it for SQLite/H2 and other file-based databases that corrupt on NFS. `reclaimPolicy: Retain`: deleting a PVC leaves the LUN/target in DSM SAN Manager to clean up by hand. DSM credentials are in the SOPS secret `infrastructure/controllers/staging/synology-csi/client-info-secret.yaml`. **Node prerequisite:** every node needs `open-iscsi` (the node plugin runs the host's `iscsiadm` via chroot; `iscsid` is socket-activated, so `systemctl is-enabled iscsid.socket` should say `enabled`) and a unique `/etc/iscsi/initiatorname.iscsi`. A node joining the cluster without these will run the plugin pod fine, but PVCs scheduled there will fail to stage.
- **Local PVCs**: Per-app `ReadWriteOnce` config volumes via K3s local-path provisioner.
- **Nexus** (outside the cluster): LXC 203 on Proxmox, `http://192.168.1.204:8081`, 3.99.2 CE in docker-compose (`/opt/nexus/docker-compose.yml`, tag + digest pinned by hand; Renovate doesn't see it). Config as code in `milanoid-labs/nexus-config-terraform`. Hosts `docker-hosted` (runner VM image) and `huggingface-proxy` (HF model cache for pods on the GPU node `llmbox`; its blob store is on an iSCSI LUN from the NAS, see `scripts/proxmox/README.md`). Pods use `HF_ENDPOINT=http://192.168.1.204:8081/repository/huggingface-proxy`, `HF_TOKEN` = a Nexus-issued token for user `hf-pull` (SOPS secret in the app's namespace), `HF_HUB_DISABLE_XET=1`, `HF_HUB_DOWNLOAD_TIMEOUT=300`, `HF_HUB_ETAG_TIMEOUT=1800`.
- **NAS off-site backup**: Synology Hyper Backup (task "Hetzner photos": `photo` and `homes/*/Photos`, daily 01:00) writes an encrypted, multi-version backup to a Hetzner Storage Box (BX11, `fsn1`) over rsync on port 23, logged in as the `synology` subaccount. The box, the subaccount and the daily ZFS snapshots are managed with OpenTofu in `milanoid-labs/milanoid-hetzner-terraform`; the DSM side is configured by hand (settings in that repo's README). Not in this cluster, and not a backup of cluster PVCs. **Restore** needs the Hyper Backup encryption password or `.pem` key, which are kept off the NAS (password manager plus a paper/USB copy); without them the data can't be decrypted. Use DSM Hyper Backup → Restore → Data (on a new NAS: "rsync-compatible server", the subaccount's host and username from `tofu output`, port 23), or download `nas2-photos.hbk` over SFTP and open it with Hyper Backup Explorer. If the backup folder itself was damaged, roll back to a Storage Box snapshot first. Full steps: the README's Restore section. Test a restore every 6 months (#879).

## Common Tasks

### Adding a new application

1. Create `apps/base/<app>/` with deployment.yaml, service.yaml, storage.yaml, namespace.yaml, kustomization.yaml
2. Create `apps/staging/<app>/` with kustomization.yaml (referencing `../../base/<app>`), ingress.yaml, optional secrets and cloudflare.yaml
3. Register in `apps/staging/kustomization.yaml` (or, for an app on the shared Postgres, give it its own Flux Kustomization; see Shared PostgreSQL above)

### Updating an application image

Edit image tag in `apps/base/<app>/deployment.yaml`. Renovate also creates PRs for updates automatically.

### Checking Flux status

```bash
flux get kustomizations
flux logs
```

## Key Conventions

- All container images pinned to specific versions (Renovate manages updates)
- Containers run as non-root: `securityContext.allowPrivilegeEscalation: false`, specify `runAsUser`
- Helm charts deployed via Flux HelmRelease with explicit versions, CRD management, and drift detection enabled
- Cloudflare tunnel deployments include `/ready` liveness probe on port 2000 and a catch-all `http_status:404` rule

## Hardware

5-node K3s cluster, Ubuntu 24.04 LTS (llmbox: 26.04). This is a learning homelab.

- `hpmini01` (control plane), `hpmini02`, `hpmini03`: HP EliteDesk Minis (12-16 GB RAM, not uniform).
- `kubevirt01`: Proxmox VM 300 (4 vCPU, 12 GB, nested KVM), reserved for KubeVirt runner VMs by the taint
  `homelab.milanoid.net/kubevirt-runners=true:NoSchedule`. Anything that must run on every node (upgrade
  plans, monitoring DaemonSets) needs a toleration for it. The one other tenant is the `homelab-runners-kvm`
  ARC scale set (one pod with `/dev/kvm`, for kubevirt-scaleset's VM image build), which the VMs can preempt. Rebuild steps: `scripts/proxmox/kubevirt01.md`.
- `llmbox` (192.168.1.235): Framework Desktop, AMD Ryzen AI Max+ 395 (16c/32t), 128 GB unified memory, Radeon 8060S iGPU
  (ROCm `gfx1151`, `amdgpu` in-kernel; GPU may use ~120 GB of RAM via `ttm.pages_limit`), 2 TB NVMe. GPU/LLM workloads only:
  label + taint `homelab.milanoid.net/gpu=amd` (`NoSchedule`), so GPU pods need both a `nodeSelector` and a toleration.
  No open-iscsi (synology-csi-node doesn't tolerate the taint): model weights go on local NVMe, stateful helpers run elsewhere.
  Runbook: `scripts/llmbox.md`.

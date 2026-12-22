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
| k3s `local-path` volumes | no | its helper pod only tolerates disk-pressure, so it can't create a directory here: use a static `local` PV (section 3) |

Model downloads go through the Nexus Hugging Face proxy (CLAUDE.md, Nexus bullet).

## 3. Model storage

Weights live in `/var/lib/llm-models` on the NVMe, served to pods as the static `local` PV
`llmbox-models` (`persistent-volumes/base/llmbox-models-pv.yaml`) bound to PVC `llm/models`.
Not the k3s `local-path` class: its helper pod doesn't tolerate the GPU taint.

```bash
# Once, before the PV is first used (the kubelet doesn't create a local PV's directory)
ssh -t llmbox 'sudo install -d -o 1000 -g 1000 -m 0755 /var/lib/llm-models'
```

The download Jobs (`apps/base/llm/download-*.yaml`) pull through Nexus with a
Nexus-issued token for `hf-pull`, kept in the SOPS secret `apps/staging/llm/hf-nexus-secret.yaml`.
Make or rotate it (admin shell). The subshell stops at the first failure, refuses an empty
token, and only replaces the committed file once the new one is encrypted. The token is
never written unencrypted, and neither secret appears in a process's argv (printf is a
shell builtin; curl reads the password from its config on stdin):

```bash
cd ~/repos/homelab-cluster
(
  set -euo pipefail
  PW=$(cd ~/repos/nexus-config-terraform && source ~/.config/nexus-config-terraform.env \
    && TOFUENV_TOFU_VERSION=1.12.2 tofu output -raw hf_pull_password)
  TOKEN=$(printf 'user = "hf-pull:%s"\n' "$PW" \
    | curl -sf -K - http://192.168.1.204:8081/repository/huggingface-proxy/api/token \
    | python3 -c 'import json,sys; print(json.load(sys.stdin)["token"])')
  [ -n "$TOKEN" ] || { echo "empty token" >&2; exit 1; }
  f=apps/staging/llm/hf-nexus-secret.yaml
  printf '%s' "$TOKEN" \
    | kubectl create secret generic hf-nexus -n llm --from-file=HF_TOKEN=/dev/stdin \
        --dry-run=client -o yaml \
    | sops encrypt --filename-override "$f" --input-type yaml --output-type yaml /dev/stdin \
        > "$f.new"
  mv "$f.new" "$f"
)
```

Adding a model: copy a download Job, change the repo id and the directory (also in the
`.download-complete` touch), merge, wait for it to complete. The weights then sit under
`pvc://models/<org>/<model>`. Each Job writes `.download-complete` last; the model
server's init container waits for that file.

## 4. Model serving (KServe)

ServingRuntimes and InferenceServices live in `apps/{base,staging}/llm-serving`, applied by
their own Flux Kustomization `llm-serving` (`clusters/staging/llm-serving.yaml`), not by
`apps`: KServe's webhooks fail closed, so a KServe outage would otherwise stall every app.

vLLM requires an API key (`VLLM_API_KEY`, SOPS secret `vllm-api-key` in `llm`). Make or
rotate it (the key is never on disk unencrypted, nor in any process's argv):

```bash
cd ~/repos/homelab-cluster
(
  set -euo pipefail
  f=apps/staging/llm-serving/vllm-api-key-secret.yaml
  openssl rand -hex 32 | tr -d '\n' \
    | kubectl create secret generic vllm-api-key -n llm --from-file=VLLM_API_KEY=/dev/stdin \
        --dry-run=client -o yaml \
    | sops encrypt --filename-override "$f" --input-type yaml --output-type yaml /dev/stdin \
        > "$f.new"
  mv "$f.new" "$f"
)
```

Adding a model:

1. A download Job in `apps/base/llm/` (copy `download-llama-3-2-3b.yaml`; repo id and directory in both places).
2. An InferenceService in `apps/base/llm-serving/` (copy `isvc-llama-3-2-3b.yaml`): name, `storageUri`, the marker path in `wait-for-model`, `--max-model-len`, `--gpu-memory-utilization` if it isn't 0.25, and the model family's `--tool-call-parser` (Open WebUI sends `tool_choice: auto`; vLLM refuses it without `--enable-auto-tool-choice`).
3. Budget the GPU memory: the shares of all models must stay under 1 (of 120 GiB GTT). The
   kernel doesn't charge it to the pod, so neither limits nor the scheduler catch an overcommit.
4. An A record `<isvc>-llm` in `milanoid-net-terraform` `dns.tf` (`traefik_records`).

First start of llama32-3b: 53 s to Ready (weights 1.9 s, torch.compile 11 s); the compile cache
is an emptyDir, so every new pod pays that again.

After a rotation, restart the predictor (`kubectl rollout restart deploy -n llm`); env from a
Secret isn't reloaded. Calling it:

```bash
KEY=$(sops decrypt --extract '["data"]["VLLM_API_KEY"]' \
  apps/staging/llm-serving/vllm-api-key-secret.yaml | base64 -d)
# The header comes from stdin, so the key isn't in curl's argv either.
printf 'Authorization: Bearer %s\n' "$KEY" \
  | curl -s http://llama32-3b-llm.milanoid.net/v1/chat/completions \
    -H @- -H 'Content-Type: application/json' \
    -d '{"model": "llama32-3b", "messages": [{"role": "user", "content": "Hi"}]}'
```

### Open WebUI (chat.milanoid.net)

Chat front end for the models (`apps/{base,staging}/open-webui`, runs on the hpminis). The
SOPS secret `open-webui` holds the session key and the admin account it creates on its
first start (only while it has no users; later password changes happen in the UI, not
here). Make it (the email and password are read from the terminal, never echoed, and
appear in no process's argv):

```bash
cd ~/repos/homelab-cluster
(
  set -euo pipefail
  f=apps/staging/open-webui/open-webui-secret.yaml
  read -r -p 'Admin email: ' EMAIL
  read -r -s -p 'Admin password: ' PW; echo
  # bcrypt takes at most 72 bytes; a longer password makes the admin creation fail.
  n=$(printf %s "$PW" | LC_ALL=C wc -c | tr -d ' ')
  [ -n "$EMAIL" ] && [ "$n" -ge 12 ] && [ "$n" -le 72 ] \
    || { echo "need an email and a 12-72 byte password" >&2; exit 1; }
  printf 'WEBUI_SECRET_KEY=%s\nWEBUI_ADMIN_EMAIL=%s\nWEBUI_ADMIN_PASSWORD=%s\n' \
      "$(openssl rand -hex 32)" "$EMAIL" "$PW" \
    | kubectl create secret generic open-webui -n llm --from-env-file=/dev/stdin \
        --dry-run=client -o yaml \
    | sops encrypt --filename-override "$f" --input-type yaml --output-type yaml /dev/stdin \
        > "$f.new"
  mv "$f.new" "$f"
)
```

**After the first start, check that the admin was created** before anyone else opens the
URL: `kubectl logs -n llm deploy/open-webui | grep -c 'Admin account created successfully'`
should say 1. If it failed (the log says why), the users table is empty, and Open WebUI
lets the *first person to sign up* become admin, whatever `ENABLE_SIGNUP` says. Scale it to
0, fix the secret, and start it again.

Plain HTTP: the browser won't give an insecure page the microphone, so voice input
doesn't work, and the login and session cookie cross the LAN unencrypted.

Rotating `WEBUI_SECRET_KEY` logs everyone out; nothing else depends on it.

## Remove

```bash
kubectl drain llmbox --ignore-daemonsets --delete-emptydir-data
kubectl delete node llmbox
ssh -t llmbox 'sudo /usr/local/bin/k3s-agent-uninstall.sh'
```

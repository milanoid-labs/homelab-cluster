# AMD's official vLLM image for gfx1151 (Strix Halo, llmbox), made runnable as non-root.
#
# Its Python interpreter is uv-managed under /root/.local/share/uv/python, and
# /opt/python/bin/python (what `vllm` and `hf` exec) links into it. /root is 0700, so any
# non-root uid gets "permission denied" before Python starts. 0711 lets other users
# traverse /root to the interpreter without listing it; everything below is already
# world-readable.
#
# Not built with `docker build`: .github/workflows/build-vllm-rocm-image.yml does the same
# change with `crane mutate --append` (one tar layer holding only the /root directory entry), which
# streams the ~10 GB of base layers registry to registry instead of pulling and extracting
# them. llmbox already has those layers by digest, so it only pulls the new one. Keep the
# two in step: this file is the reference (and where Renovate tracks the base digest).
FROM docker.io/rocm/vllm:rocm7.13.0_gfx1151_ubuntu24.04_py3.13_pytorch_2.10.0_vllm_0.19.1@sha256:394194d36edcf9b36bcb563e143b21b80e64e7d04f33a447b448c0c0c00c04a8

RUN chmod 0711 /root

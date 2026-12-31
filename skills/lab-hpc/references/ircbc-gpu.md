# IRCBC-GPU — browser-portal H20 GPU server

Operational reference for `IRCBC-GPU`, the lab's 5x NVIDIA H20 GPU server managed by the
PlatforMAX v5.1.0 browser portal. Reserve `ircbc` for the CPU-only CentOS 7.6 Slurm cluster
(`ircbc-hpc.md`), and `ircbc-transfer` for the shared jump and SOCKS5 relay VM. Never record
portal URLs, IP addresses, usernames, passwords, or Harbor tokens in Git or `~/.claude/lab/personal.md`.

## Access and VPN

- **VPN required.** `IRCBC-GPU` sits on the IRCBC network behind the user-managed aTrust VPN.
  If the portal or SSH hangs, stop and tell the user to check the VPN.
- **Per-user config.** Store only local `/etc/hosts` or `~/.ssh/config` aliases, workspace
  names, and Harbor project namespace in `~/.claude/lab/personal.md`.
- **Interactive modes.** PlatforMAX supports Web Terminal, built-in JupyterLab, VNC Desktop,
  and direct SSH/SFTP on a dynamic mapped port (`ssh -p <port> root@<portal-alias>`) using the
  password set at container creation. Built-in JupyterLab needs no `ssh -L` tunnel.

## Resource pools, hardware, and job lifecycle (verified 2026-12-31)

All five H20 GPUs sit on one 8-GPU HGX H20 host (`2x Xeon Platinum 8480+`, 112 cores,
`2.0 TiB` host RAM, NVIDIA driver `550.127.05` / CUDA `12.4`, `97,871 MiB` VRAM per H20,
Hopper `sm_90`), split across two pools (max 4 GPUs per job):

| Pool / workspace | GPUs | Guaranteed CPU / RAM | Interconnect |
| --- | --- | --- | --- |
| `4cards` | 1x NVIDIA H20 | 14 CPU, 256 GB RAM | Single GPU |
| `4cards-2` | 4x NVIDIA H20 | 56 CPU, 1,024 GB RAM | All-to-all `NV18` NVSwitch (`478 GB/s` uni, P2P `OK`) |

- **Job naming:** lowercase alphanumeric, 1 to 40 characters, starting with a letter (no
  hyphens or underscores).
- **Lifecycle:** containers have no pause state. Deleting a container wipes its ephemeral
  rootfs (`/`, `878 GB` overlay) unless committed to an image. No hard wall-time cap is
  currently shown, but idle time is tracked; keep all state you want to preserve under
  `/opt/data/private`.
- **Kubernetes cgroup v1 caveat:** inside containers, `nproc` reports host `112` cores and
  `free -h` reports host `2.0 TiB` RAM, even though cgroup limits enforce `256 GB` (`4cards`)
  or `1,024 GB` (`4cards-2`) with no swap (`27.8` / `111.8` burstable cores). Pass explicit
  CPU worker counts and memory limits (for example, PyTorch DataLoaders and `ray.init`)
  instead of auto-sizing from `nproc` or `free`.
- **`/dev/shm`:** mounts uncapped host `tmpfs` (`1008G`), bounded by the container memory
  cgroup even when the portal UI displays `512 MB`.
- **RDMA:** `/dev/infiniband` is not mounted inside containers; intra-node 4-GPU NCCL uses
  `NV18` NVSwitch and shared memory.

## Storage

- **Persistent storage:** `/opt/data/private` (`7.0 TB` shared NVMe, `~4.0 GB/s` sequential
  write, `~6.4 GB/s` sequential read), shared across both `4cards` and `4cards-2` pools.
- **No `/share` mount:** CPU `ircbc`'s `/share` filesystem is not mounted on `IRCBC-GPU`.
- **Disk hygiene:** run `df -h /opt/data/private` before any transfer above `50 GB`. Keep
  canonical datasets and finished outputs on `arc` and treat `/opt/data/private` as a working
  cache.

## Managed Docker containers and Harbor delivery

- **No container runtime inside jobs:** there is no `docker`, `podman`, or `singularity`
  inside `IRCBC-GPU` containers. Launch containers from pre-registered portal images.
- **Avoid `pytorch-repaired:IRCBC`:** the cluster's default PyTorch image crashes `import torch`
  on a missing symbol in `/opt/hpcx/ucc/lib/libucc.so.1`. Build project-specific Docker images
  (single-stage `pixi`, `linux/amd64`) and push them to the internal Harbor registry
  (`registry.cluster.local`, `50 GB` per-image cap). Browser `.tar` upload is capped at `< 5 GB`.
- **Stream images from GHCR to Harbor via `ircbc-transfer`:** use a static `crane` binary on
  `ircbc-transfer` (`~4.6 MB/s` from GHCR, `< 1 ms` LAN RTT to Harbor) with Harbor
  credentials (`软件环境 -> 本地镜像 -> 获取 Docker 仓库认证信息`) and private namespace
  `registry.cluster.local/user_<account>/<image>:<tag>`. Pass `--platform=linux/amd64` to push
  a clean single-arch manifest without BuildKit attestation indexes.
- **Harbor delivery gotchas (verified 2026-12-31):**
  - **DNS without `/etc/hosts`:** Harbor's Bearer auth redirects to `registry.cluster.local`.
    If `/etc/hosts` on `ircbc-transfer` lacks that entry, route `crane` through an ephemeral
    local HTTP CONNECT shim (`HTTPS_PROXY`) mapping `registry.cluster.local` to the portal
    host without requiring root.
  - **GHCR ~9.5 min CDN cutoff:** GHCR closes single HTTP/2 blob streams around 9.5 min
    (`PROTOCOL_ERROR`), cutting off layers above ~2.5 GiB at ~4.6 MB/s. Fetch oversized layers
    in parallel resumable HTTP/1.1 `Range` chunks with fresh GHCR tokens, verify SHA-256,
    `PUT` the blob directly to Harbor over the LAN (`~42 MB/s`), then run `crane copy` to
    finalize the manifest in seconds.
  - **Project binding in PlatforMAX:** Wait ~1 min after pushing, open `软件环境 -> 本地镜像`,
    and confirm the **`关联项目（<project>）`** dialog to bind the image to `h20` / `h20h20`
    before it appears in job creation.
  - **Custom `Terminal` images:** PlatforMAX `Terminal` mode runs `/usr/sbin/sshd -D` with
    password auth; install `openssh-server` with `PermitRootLogin yes` (or start `sshd` from
    Web Terminal after launch).
- **Shared-account credential hygiene:** `ircbc-transfer` is a shared lab account. Never save
  personal GHCR or Harbor logins in `~/.docker/config.json`. Cache only the static `crane`
  binary and `ca.crt`, and run `crane` with an ephemeral `DOCKER_CONFIG`:

```bash
DOCKER_CONFIG=$(mktemp -d)
trap 'rm -rf "$DOCKER_CONFIG"' EXIT
export DOCKER_CONFIG
# Authenticate to ghcr.io and registry.cluster.local inside $DOCKER_CONFIG, then:
crane copy --insecure --platform=linux/amd64 ghcr.io/<org>/<repo>:<tag> \
  registry.cluster.local/user_<account>/<image>:<tag>
```

## Network routing and ARC transfers

- **Never connect directly from `IRCBC-GPU` to `arc`.** Direct egress also blocks Docker Hub
  and HuggingFace and throttles GHCR, PyPI, `conda-forge`, and GitHub Releases.
- **US registries and packages:** open an SSH SOCKS5 tunnel through `ircbc-transfer`
  (`ssh -f -N -D 127.0.0.1:1080 <ircbc-transfer>`) and export `all_proxy=socks5h://127.0.0.1:1080`
  (gives `3–12 MB/s` on GHCR, PyPI, `conda-forge`, `bioconda`, and GitHub Releases).
- **ARC transfers (`~5.0–5.7 MB/s` sustained):** run `rsync -a --partial` between
  `chimera-transfer` and `/opt/data/private` using `ProxyJump` through `ircbc-transfer` with
  `KexAlgorithms=diffie-hellman-group14-sha256`.
  - For transfers up to ~1 h, run `rsync` from inside the `IRCBC-GPU` container (in `tmux` if
    over 10 min) with SSH agent forwarding (`ssh -A`) from the local machine so ARC private
    keys stay off `IRCBC-GPU`.
  - For longer unattended transfers, stage onto `ircbc-transfer` first, then copy to
    `IRCBC-GPU` over the `~110 MB/s` LAN link.

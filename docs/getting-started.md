# Getting started

This page separates two jobs that are often confused:

1. **Use Sparky from the Mac** against a deployment that already exists.
   This is supported and fast.
2. **Stand up a new two-Spark deployment.** This is not a one-command
   bootstrap today. The steps below state what must already exist so you
   do not discover it halfway through.

## Prerequisites

Hard requirements (from the code, not aspiration):

- **Exactly two NVIDIA DGX Spark boxes** (GB10, Linux ARM64). The central
  configuration must define `spark01` and `spark02`; there is no
  single-node or three-node mode.
- **A Mac (Apple Silicon) or Linux ARM64 client** for the `sparky` binary.
- **Tailscale** between the Mac and both Sparks, plus SSH aliases for the
  admin and agent accounts. Sparky routes through Tailscale and SSH; it
  does not set up the network for you.
- **Docker and systemd** on both Sparks, with passwordless `sudo -n`
  `docker` for the admin account used by model units.
- **A Bifrost gateway** already installed on Spark01 (the `garuda-gateway`
  container), and the controller's gateway connection established.
- **Model weights and recipes already installed** on the Sparks
  (`<remote_root>/models`, per-model `start.py` units under
  `extra/<name>-<date>/`). Sparky manages residency of installed models;
  it does not download or build most models for you.
- **The native lifecycle** (`"lifecycle": "native"` in the central file)
  for profiles and per-load placement. Legacy `llama-swap` mode still
  exists for migration; see [Development](development.md).

If any of these are missing, the honest answer is: install them first
(NVIDIA's DGX Spark playbooks and Sync Cluster Assistant cover fabric/SSH
setup), then follow the client steps below.

## Install the CLI

From a release (see [Development](development.md) for the full
checksum-verified procedure):

```sh
# Mac (Apple Silicon): download sparky-<version>-darwin-arm64.tar.gz
# and SHA256SUMS, verify the archive you downloaded, then:
./sparky-<version>-darwin-arm64/bin/sparky-install \
    --source ./sparky-<version>-darwin-arm64/bin/sparky
sparky --version
```

Repeat with the `linux-arm64` archive on each Spark (using `sha256sum`).

Or build from source:

```sh
make build        # dist/sparky and dist/sparky-install on this machine
make crossbuild   # darwin/arm64 and linux/arm64 under dist/
```

## Configure the Mac client

```sh
sparky init --gateway https://spark01.your-tailnet:8443 \
    --admin-host spark01-admin --worker-host spark02 \
    --remote-root /home/you/spark-cluster
```

This creates `~/.config/sparky/client.json` (mode 0600). It stores only
gateway, SSH, and preference settings — model settings belong in the
central file on Spark01. `init` refuses to overwrite an existing file;
edit the file directly instead. Environment overrides:
`SPARKY_CONFIG` (client file path), `SPARKY_STATE_DIR` (local state).

## Verify

```sh
sparky status      # memory, running models, queued work (read-only)
sparky models      # configured models and limits (read-only)
sparky doctor      # gateway, harnesses, OCR route, service registration
```

A green `status` plus `doctor` exit 0 means the client, controller, and
gateway agree. If `status` fails with "Cannot reach the server", check
Tailscale first, then that the gateway and controller are running.

## First switch

```sh
sparky plan load glm    # preview: what stops, what starts, memory check
sparky load glm         # drain active work, then load
sparky status           # confirm it is ready
```

Never start with `load --force`: it cancels conflicting requests.

## Standing up a new cluster (manual, today)

The server-side install is a private protocol, not a public quickstart:

1. Stage a cluster configuration folder containing `models.json`
   (adapted from `cluster.example.json` — it is a full reference, not a
   template you can copy blindly).
2. Run `sparky node install --dir /path/to/staged-config` on Spark01.
   It creates the controller service and ComfyUI guards, waits for image
   queues to drain, preserves running LLM/Parakeet containers, and keeps
   private backups of changed files. Normal users do not need this
   command; it is documented here so the boundary is explicit.
3. Install the Bifrost gateway and connect its `garuda` provider to the
   new controller (the installation does this when it can reach an
   existing gateway setup; the cluster root must already contain the
   Bifrost setup).
4. Install each model's weights, recipe, and systemd unit on the nodes
   it should run on, register the model in `models.json`, then
   `sparky config validate` and a `plan` before any load.

This is the largest adoption gap in the project: there is no supported
path from bare Sparks to a working deployment that does not involve
hand-editing recipes. Track it as an open problem, not a documented
feature. If you are evaluating Sparky for a fresh cluster, budget for
that work — or use the client side against a deployment you already
run, which is the supported shape today.

## Next

- [Concepts](concepts.md) — what the terms mean.
- [Daily use](daily-use.md) — status, profiles, harnesses, images.
- [Configuration](configuration.md) — changing settings safely.

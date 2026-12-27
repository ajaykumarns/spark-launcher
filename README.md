# Sparky

**Sparky decides what runs on your two NVIDIA DGX Spark boxes — and keeps
inference pointed only at models that are actually ready.**

It is a single Go binary that runs on a Mac and on two Linux ARM64 Sparks.
On the first Spark (`spark01`) it runs a controller that loads and unloads
GPU models, checks unified memory before starting anything, drains active
requests before a model leaves, and updates the gateway so `spark-auto`
routes only to ready models. On the second Spark (`spark02`) it supervises
the same kind of workloads. From the Mac you get one command surface for
models, profiles, coding harnesses (Claude Code, Codex, Hermes, OpenCode),
images, speech, transcription, and OCR.

## Why it exists

On a DGX Spark, CPU and GPU share one physical memory pool (~121 GiB). A
30B model can consume most of a box. Loading the wrong thing, or two
things at once, does not degrade gracefully — it OOMs the host. At the
same time, model servers are *engines*: vLLM, SGLang, ComfyUI, Kokoro,
Parakeet each do one job and none of them decides what should be resident,
where, or when it is safe to stop something.

Sparky is the layer above the engines: **explicit, planned, memory-gated
residency for a fixed set of pre-installed models on exactly two machines.**
Inference never loads a stopped model. Switching is a transaction:
plan, drain, stop, start, verify — never a fire-and-forget kill.

## What it is not

- Not Kubernetes. No API server, etcd, replicas, autoscaling, RBAC, or
  namespaces. It is a single-purpose controller for two fixed nodes.
- Not a model server. It starts and stops vLLM, ComfyUI, and other
  Docker/systemd backends; it does not do inference itself.
- Not a multi-node cluster in general. `spark01`, `spark02`, and `both`
  are the only placements. `both` means *one distributed model* across
  both boxes, not two replicas.
- Not a one-command cluster bootstrap. See
  [Getting started](docs/getting-started.md) for what must already exist
  (Bifrost gateway, SSH/Tailscale, installed model weights and recipes).

## Architecture in one picture

```mermaid
flowchart LR
    subgraph Mac["Your Mac"]
        CLI["sparky CLI / menu bar app<br/>(management + launch)"]
        H["Claude Code · Codex<br/>Hermes · OpenCode"]
    end
    subgraph S1["spark01 — control + compute"]
        CTRL["sparky-controller :8020<br/>admission, lifecycle, plans"]
        GW["Bifrost gateway<br/>/v1 · /anthropic · spark-auto"]
        CFG["models.json · profiles.yaml<br/>(authoritative)"]
        ENG1["vLLM · other models (Docker)<br/>via systemd units + start.py"]
    end
    subgraph S2["spark02 — compute"]
        AGENT2["sparky-model@ units<br/>node supervise"]
        ENG2["vLLM · ComfyUI · Kokoro<br/>Parakeet · OCR (Docker)"]
    end
    CLI -.->|"launch only: fetch catalog,<br/>start harness pointed at gateway"| H
    H -->|"inference requests — direct,<br/>every request"| GW
    CLI -->|"status · load · profiles<br/>(SSH / Tailscale)"| CTRL
    CLI -.->|"models / catalog"| GW
    GW -->|"admission check<br/>127.0.0.1:8020"| CTRL
    CTRL -->|"admitted inference<br/>(ready models only)"| ENG1
    CTRL -->|"direct link"| AGENT2
    CTRL -.->|"admitted inference"| ENG2
    AGENT2 --> ENG2
    CTRL --> CFG
```

Two paths, keep them apart: **launching** a harness goes through
`sparky` (once — it fetches the catalog and starts the harness with
the gateway's URL in its environment); **inference** then goes
harness → gateway → controller admission → backend, with `sparky`
out of the request path. `sparky status`/`load`/`profiles` are a
separate management path to the controller.

Full diagrams, request flow, and the load/profile transaction:
[Architecture](docs/architecture.md). Concepts and vocabulary:
[Concepts](docs/concepts.md).

## First check (existing deployment)

If your Sparks already have a Sparky controller and Bifrost gateway, the
Mac side is three commands:

```sh
sparky init --gateway https://spark01.your-tailnet:8443 \
    --admin-host spark01-admin --worker-host spark02 \
    --remote-root /home/you/spark-cluster
sparky status
sparky doctor
```

`init` only writes `~/.config/sparky/client.json`. It does not install
anything on the Sparks. Then:

```sh
sparky models            # what is configured
sparky plan load glm     # preview a switch — changes nothing
sparky load glm          # apply it, draining active work first
sparky claude --model glm --dry-run   # preview a harness launch
sparky claude --model glm -- --continue
```

New cluster, prerequisites, and honest limits:
[Getting started](docs/getting-started.md).

## Daily use

| Task | Command |
|---|---|
| See what is running and how much memory is free | `sparky status` |
| Preview a switch | `sparky plan load NAME` / `sparky profiles plan NAME` |
| Switch one model | `sparky load NAME [--on spark01\|spark02\|both]` |
| Switch a whole capability set | `sparky profiles apply NAME` |
| Launch a coding harness | `sparky claude\|codex\|hermes\|opencode --model NAME` |
| Generate an image | `sparky run comfyui workflow-api.json --on spark02` |
| Health check | `sparky doctor` / `sparky canary` (cron-friendly) |

More: [Daily use](docs/daily-use.md). Every command has its own help:
`sparky load --help`.

## Documentation

| Doc | Contents |
|---|---|
| [Getting started](docs/getting-started.md) | Prerequisites, install, `init`, first verification, what must pre-exist |
| [Concepts](docs/concepts.md) | Models, recipes, placements, profiles, ready-only routing, unified memory |
| [Architecture](docs/architecture.md) | Diagrams: topology, request flow, load/profile transaction, config ownership |
| [Configuration](docs/configuration.md) | `client.json`, `models.json`, `profiles.yaml`, gateway config; the safe change loop |
| [Daily use](docs/daily-use.md) | Status, models, plans, harnesses, images, OCR, updates |
| [Troubleshooting](docs/troubleshooting.md) | 409s, blocked ownership, memory-gate evictions, gateway restarts |
| [Profiles](docs/profiles.md) | Deep dive on capability profiles and routing weights |
| [Advanced services](docs/advanced-services.md) | OCR install, image sharing, decision-model routing |
| [Image profiles](docs/image-profiles.md) | Shared vs dedicated image memory limits |
| [Menu bar](docs/menubar.md) | macOS app build and settings |
| [Development](docs/development.md) | Building, testing, releases, updater, native lifecycle, legacy Python |

Examples: [`examples/minimal-profiles.yaml`](examples/minimal-profiles.yaml),
[`examples/minimal-models.json`](examples/minimal-models.json) (illustrative
structure only — see its README), [`cluster.example.json`](cluster.example.json)
(full reference deployment), [`config.example.json`](config.example.json).

## Safety rules (the short version)

1. **Plan before you change.** `plan` and `profiles plan` change nothing.
2. **Inference never loads a model.** A stopped model returns an error
   asking a human to switch. `spark-auto` routes only to ready models and
   returns 503 when none are ready.
3. **`--force` interrupts work.** It cancels conflicting requests. Use it
   only when interruption is authorised.
4. **Memory is one pool.** CPU and GPU memory on a Spark are the same
   physical RAM. Never add the two figures, and never approve a load by
   adding both boxes' free memory.
5. **Prefer Sparky for lifecycle changes.** Direct `systemctl`/`docker`
   starts bypass its ownership records and can leave it refusing to route
   to a healthy container.

## Status

Sparky is a personal two-Spark system that is in active use; it is not a
packaged distribution. Releases publish `sparky` binaries for
darwin/arm64 and linux/arm64 plus the macOS menu bar app — see
[Development](docs/development.md) for release and update procedures.

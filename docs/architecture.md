# Architecture

One diagram per question. Do not read a single picture as the whole
system: where things live, how a harness starts, how a request flows,
how models are managed, and how a switch happens are five different
stories.

| # | Diagram | Question it answers |
|---|---|---|
| 1 | [Where things live](#1-where-things-live) | What runs where? |
| 2 | [Launching a harness](#2-launching-a-harness) | How does a coding tool get pointed at the Sparks? |
| 3 | [An inference request](#3-an-inference-request) | What happens per request? |
| 4 | [Managing models](#4-managing-models) | How do `status` / `load` / `profiles` reach the machines? |
| 5 | [Load / profile transaction](#5-load--profile-transaction) | What happens during a switch? |
| 6 | [Config ownership](#6-config-ownership) | Which file is authoritative for what? |

Diagrams are Mermaid source, rendered by GitHub. Keep them in sync
with the code: `internal/sparky/server.go` (controller HTTP surface),
`coordinator.go` (admission, load/unload), `profile.go` (profiles),
`native_supervisor.go` (node lifecycle).

## 1. Where things live

Placement only. No arrows: this diagram says nothing about who calls
whom — that is diagrams 2–5.

```mermaid
flowchart TB
    subgraph Mac["Your Mac — client only"]
        CLI["sparky CLI + menu bar app"]
        H["Coding harnesses<br/>Claude Code · Codex · Hermes · OpenCode"]
        CC["~/.config/sparky/client.json"]
    end
    subgraph S1["spark01 — control + compute"]
        CTRL["sparky-controller.service :8020"]
        GW["Bifrost gateway (Docker)"]
        CFG["spark-cluster/config/<br/>models.json · profiles.yaml"]
        ENG1["Model containers (Docker)<br/>via systemd units + start.py"]
    end
    subgraph S2["spark02 — compute"]
        AGENT2["sparky-model@ units<br/>node supervise"]
        ENG2["Model containers (Docker)<br/>vLLM · ComfyUI · Kokoro · Parakeet · OCR"]
    end
```

Key facts:

- **One binary everywhere.** `sparky` on the Mac and both Sparks is the
  same Go program. On the nodes it additionally acts as the private
  `node` protocol server for supervision and lifecycle.
- **Spark01 is the authority.** The controller, the authoritative
  `models.json` / `profiles.yaml`, and the gateway all live there.
  Spark02 holds only its own service files, never a second config.
- **Engines are external.** vLLM, SGLang, ComfyUI, Kokoro, Parakeet run
  as Docker containers started by per-model systemd units. Sparky owns
  the unit names and lifecycle records, not the inference code.
- **Networks:** the Mac reaches the Sparks over Tailscale; the
  controller reaches Spark02 over the direct link.

## 2. Launching a harness

One-time, at launch. This is the only step where `sparky` and a
harness interact directly — and it is not the request path.

```mermaid
sequenceDiagram
    participant U as Operator
    participant CLI as sparky CLI
    participant GW as Bifrost gateway
    participant H as Harness (child process)
    U->>CLI: sparky claude --model glm
    CLI->>GW: GET /sparky/catalog (once)
    GW-->>CLI: catalog (models, contexts, routing)
    CLI->>H: start harness with gateway URL<br/>in its environment
    Note over H: every later request goes<br/>directly to the gateway
```

`--dry-run` previews the plan and starts nothing; `--prepare` writes
settings without starting. Launching never loads a model.

## 3. An inference request

Every request, harness → gateway → controller → backend. `sparky`
(the CLI) is not in this path.

```mermaid
sequenceDiagram
    participant H as Harness / client
    participant GW as Bifrost gateway
    participant CTRL as Controller :8020
    participant BE as Model backend (Docker)
    H->>GW: POST /v1/chat/completions (model, x-bf-session-id)
    GW->>CTRL: admission / readiness check (loopback)
    CTRL->>BE: health + served-model-id match
    alt ready
        CTRL-->>GW: admit, lease reserved
        CTRL->>BE: forward request
        BE-->>CTRL: stream response
        CTRL-->>GW: stream
        GW-->>H: stream
        GW->>CTRL: release lease
    else not ready
        CTRL-->>GW: 409 "not ready — ask human to switch"
        GW-->>H: 409
    end
```

Admission is the safety point: the controller reserves the device,
confirms generation, health, and served-model identity, and only then
forwards. Inference never starts a stopped model.

## 4. Managing models

`status`, `load`, `unload`, `profiles`, `config` — a separate path
from inference. The CLI talks to the controller over SSH/Tailscale;
the controller talks to the nodes over the direct link (Spark02) and
locally (Spark01), through node agents that start the real systemd
units and Docker containers.

```mermaid
flowchart LR
    CLI["sparky CLI (Mac)"] -->|"SSH / Tailscale"| CTRL["sparky-controller<br/>(Spark01)"]
    CTRL -->|"local"| U1["systemd units<br/>(Spark01)"]
    CTRL -->|"direct link"| U2["sparky-model@ units<br/>(Spark02)"]
    U1 --> D1["Docker containers"]
    U2 --> D2["Docker containers"]
```

The controller checks memory (`MemAvailable` against
`minimum_available_gib`) and drains active work before any stop.
Direct `systemctl`/`docker` starts bypass this path and its ownership
records — prefer Sparky commands for lifecycle changes.

## 5. Load / profile transaction

What a switch does, once, after the operator decides. The same shape
applies to a single `load`: plan → drain → stop conflicts → start →
verify.

```mermaid
sequenceDiagram
    participant U as Operator
    participant CLI as sparky CLI
    participant CTRL as Controller
    participant N as Node agents
    participant GW as Bifrost gateway
    U->>CLI: profiles plan NAME
    CLI->>CTRL: plan (read-only)
    CTRL-->>CLI: steps, evictions, memory floors
    U->>CLI: profiles apply NAME
    CLI->>CTRL: apply
    CTRL->>CTRL: re-plan, fence if needed
    CTRL->>N: stop outgoing (drain active work)
    CTRL->>N: start incoming (parallel across nodes,<br/>in order per node, wait for readiness)
    CTRL->>CTRL: verify readiness + memory
    CTRL->>GW: sync routing pools (ready only)
    CTRL->>CTRL: save selected profile
```

A failed step stops new starts, waits for starts already in progress,
reports completed steps, and keeps the last applied profile.
`--expect-plan ID` makes `apply` refuse if the plan changed since
`plan` was run.

## 6. Config ownership

Which file is authoritative, and who consumes it. The arrows here are
*read / restart* relationships, not request flows.

```mermaid
flowchart LR
    subgraph Files["Files"]
        A["client.json<br/>(Mac)"]
        B["models.json<br/>(Spark01)"]
        C["profiles.yaml<br/>(Spark01)"]
        D["gateway/data/config.json<br/>(Spark01)"]
    end
    subgraph Consumers["Consumers"]
        CTRL["sparky-controller"]
        GW["Bifrost gateway"]
        CLI["sparky CLI"]
    end
    CLI -->|"reads"| A
    A -->|"gateway URL, SSH aliases"| CLI
    B -->|"restart controller<br/>to pick up"| CTRL
    C -->|"read on each<br/>plan / apply"| CTRL
    D -->|"gateway restart<br/>re-seeds DB"| GW
    CTRL -->|"maintains<br/>routing rules"| GW
```

Rules of thumb:

- **Client file** (`~/.config/sparky/client.json`): connection
  settings only. Never put model settings here.
- **Central file** (`models.json`): the only model authority. Edits
  take effect on controller restart (not hot-reloaded).
- **Profiles** (`profiles.yaml`): read on each plan/apply.
- **Gateway config** (`gateway/data/config.json`): source of truth
  for providers and key allow-lists. The SQLite DB is re-seeded from
  it on gateway restart — edit the JSON, never the DB.
- **Changing `spark-auto` membership** needs three things to agree:
  `auto.targets` in `models.json`, the controller-maintained routing
  rule (ready models only), and the gateway key allow-list. Adding a
  model to only one layer silently omits it from the pool.

## Failure shape

The controller's periodic loop reconciles only two narrow things:
ComfyUI job leases vs engine state, and the `spark-auto` routing pool.
Model lifecycle is transactional, not self-healing: a dead rank marks
the model `failed`, releases its peers, and waits for a human. That is
a deliberate trade — correctness and explicitness over autonomy — on
hardware where a wrong automatic decision can OOM the box.

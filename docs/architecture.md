# Architecture

Diagrams are Mermaid source, rendered by GitHub. Keep them in sync with
the code: `internal/sparky/server.go` (controller HTTP surface),
`coordinator.go` (admission, load/unload), `profile.go` (profiles),
`native_supervisor.go` (node lifecycle).

## 1. Topology

```mermaid
flowchart LR
    subgraph Mac["Mac (client only)"]
        CLI["sparky CLI + menu bar app"]
        H["Coding harnesses"]
        CC["~/.config/sparky/client.json"]
    end
    subgraph S1["spark01 — control + compute"]
        CTRL["sparky-controller.service :8020<br/>admission · lifecycle · plans · routing sync"]
        GW["Bifrost gateway (Docker)<br/>/v1 · /v1/responses · /anthropic<br/>/sparky/catalog · spark-auto"]
        CFG["spark-cluster/config/<br/>models.json · profiles.yaml"]
        ENG1["Model containers (Docker)<br/>via systemd units + start.py"]
    end
    subgraph S2["spark02 — compute node"]
        AGENT2["sparky-model@ units<br/>node supervise"]
        ENG2["vLLM · ComfyUI · Kokoro<br/>Parakeet · OCR (Docker)"]
    end
    CLI -.->|"launch only: fetch /sparky/catalog,<br/>start harness with gateway URL"| H
    H -->|"inference — direct, every request"| GW
    CLI -->|"management: status / load / profiles<br/>(SSH / Tailscale)"| CTRL
    CLI -.->|"models / catalog"| GW
    GW -->|"admission check<br/>http://127.0.0.1:8020"| CTRL
    CTRL -->|"admitted inference, ready only"| ENG1
    CTRL -->|"direct link"| AGENT2
    CTRL -.->|"admitted inference, ready only"| ENG2
    AGENT2 --> ENG2
    CTRL --> CFG
```

Do not read the harness arrow as a proxy. `sparky <harness>` fetches
the catalog once, builds a launch plan whose environment points the
harness at the gateway (e.g. `ANTHROPIC_BASE_URL=<gateway>/anthropic`),
and starts it as a child process. From then on the harness calls the
gateway directly; `sparky` is out of the request path. Management
(`status`, `load`, `profiles`) is the separate solid path from the CLI
to the controller.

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

## 2. Request flow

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
        CTRL->>BE: forward request (admitted inference)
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

## 3. Load / profile transaction

```mermaid
sequenceDiagram
    participant U as Operator
    participant CLI as sparky CLI
    participant CTRL as Controller
    participant N as Node agents
    participant GW as Bifrost gateway
    U->>CLI: sparky profiles plan NAME
    CLI->>CTRL: plan (read-only)
    CTRL-->>CLI: steps, evictions, memory floors
    U->>CLI: sparky profiles apply NAME
    CLI->>CTRL: apply
    CTRL->>CTRL: re-plan, fence if needed
    CTRL->>N: stop outgoing (drain active work)
    CTRL->>N: start incoming (parallel across nodes,<br/>in order per node, wait for readiness)
    CTRL->>CTRL: verify readiness + memory
    CTRL->>GW: sync routing pools (ready only)
    CTRL->>CTRL: save selected profile
```

The same shape applies to a single `load`: plan → drain → stop
conflicts → start → verify. A failed step stops new starts, waits for
in-flight starts, reports completed steps, and keeps the last applied
profile. `--expect-plan ID` makes `apply` refuse if the plan changed
since `plan` was run.

## 4. Config ownership

```mermaid
flowchart TB
    subgraph MAC["Mac — client.json"]
        A["gateway URL, SSH aliases,<br/>remote_root, model prefix"]
    end
    subgraph HEAD["Spark01 — authoritative"]
        B["models.json<br/>catalog, recipes, placements,<br/>auto targets, policy"]
        C["profiles.yaml<br/>capability → model → placement"]
        D["gateway/data/config.json<br/>Bifrost providers, keys,<br/>allow-lists (source of truth)"]
        E["controller/profile.json<br/>last applied profile"]
    end
    MAC -->|"reads catalog + status"| B
    B -->|"restart controller to pick up"| CTRL2["sparky-controller"]
    C --> CTRL2
    D -->|"gateway restart re-seeds DB"| GW2["Bifrost"]
    CTRL2 -->|"maintains routing rules"| GW2
    E -.->|"display only, not enforced"| CTRL2
```

Rules of thumb:

- **Client file** (`~/.config/sparky/client.json`): connection settings
  only. Never put model settings here.
- **Central file** (`models.json`): the only model authority. Edits take
  effect on controller restart (not hot-reloaded).
- **Profiles** (`profiles.yaml`): read on each plan/apply.
- **Gateway config** (`gateway/data/config.json`): source of truth for
  providers and key allow-lists. The SQLite DB is re-seeded from it on
  gateway restart — edit the JSON, never the DB.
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

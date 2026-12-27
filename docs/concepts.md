# Concepts

The vocabulary Sparky uses, and the one idea everything else follows
from: **residency is explicit, planned, and memory-gated.**

## The one idea

A model is either *resident* (loaded, ready, routable) or *not*. Nothing
in Sparky loads a model because a request arrived. Clients ask for a
model by ID; if it is not ready, the gateway returns an error asking a
human to switch. `spark-auto` is the only automatic route, and it only
ever picks among models that are already ready — an empty pool is a 503,
never a load trigger.

This is the opposite of most local-LLM tools (Ollama, llama-swap,
LM Studio), which load on first request. Sparky's stance exists because
on a 121 GiB unified-memory box, an automatic load can evict a model a
human deliberately chose, and the failure mode is a host OOM, not a
slow request.

## Terms

| Term | Meaning |
|---|---|
| **Model** | A catalog entry in `models.json`: an LLM, audio service, ComfyUI engine, image checkpoint, or decision model. Has an ID, aliases, kind, and supported placements. |
| **Recipe** | The per-placement startup description for a model: systemd units, backend URL, context, concurrency, weights, runtime parameters, and `minimum_available_gib`. A recipe is a claim about how to start it, not proof it was ever loaded successfully. |
| **Placement** | `spark01`, `spark02`, or `both`. `both` = one distributed model across both boxes (tensor/pipeline ranks), not two copies. |
| **Profile** | A named desired set of capabilities — chat, decisions, images, speech, transcription, OCR — each pinned to a placement. `profiles apply` is a transaction that moves the running set toward it. |
| **Controller** | `sparky-controller.service` on Spark01. Owns admission (leases/queues), lifecycle records, plans, and routing-pool updates. Binds loopback :8020. |
| **Node agent** | The same `sparky` binary on each Spark, invoked as `sparky-model@<model>.service` → `node supervise`. Starts/stops the model's real systemd units and Docker containers. |
| **Gateway** | Bifrost (`garuda-gateway`) on Spark01. The request front door: `/v1`, `/v1/responses`, `/anthropic`, `spark-auto`, catalog. It routes; it does not decide residency. |
| **Ready** | The backend answers, its served model ID matches the catalog exactly, and the controller's lifecycle record agrees. A container that is `Up` but not recorded ready is *not* routable. |
| **Protected model** | A model the controller will not stop during normal switches (e.g. Parakeet, `keep_loaded: true`). |

## Unified memory, in practice

Each Spark has one physical memory pool shared by CPU and GPU. The
controller measures `MemAvailable` (the kernel's estimate of memory
available for new work) and compares it with each placement's
`minimum_available_gib`. If free memory is below the floor, a load or
profile apply may stop *other* loaded models to make room — the plan
says so explicitly ("May first stop … if memory is low"), and you should
read that line before applying.

Consequences:

- Do not add GPU memory and host RAM together; they overlap.
- Do not approve a single-device load by adding both boxes' free memory.
- A startup floor is not a runtime cap. Backend memory use is bounded by
  its own parameters (e.g. vLLM `gpu_memory_utilization`), not by Sparky.

## Profiles vs single loads

- `sparky load NAME [--on PLACEMENT]` changes one model. The saved
  default (`run_on`) is unchanged unless you run
  `sparky config placement NAME PLACEMENT`.
- `sparky profiles apply NAME` changes the whole capability set at once:
  stops models outside the profile, keeps models whose placement and
  recipe already match, starts the rest (in parallel across nodes, in
  plan order on a node), then verifies. A failed apply keeps the last
  successfully applied profile name and does not auto-restart the prior
  set.
- Profiles are **not** continuously enforced. Applying a profile records
  it in `controller/profile.json`, but if a model is later stopped by
  hand, Sparky does not re-apply the profile. It is a transaction, not a
  control loop over desired state.

## Routing

- **Named models** go to their single ready placement. If none is ready:
  409, asking the human to switch.
- **`spark-auto`** picks among ready chat models (equal weights, or
  profile `auto_weights`), pinning a session via a stable
  `x-bf-session-id` so later requests stay on the chosen model.
- **`spark-decision/auto`** is the analogous route for decision models
  (`/v1/decisions`). Chat and decision pools are kept separate.
- The controller maintains the gateway routing rules from live readiness
  (on startup, after load/unload, and on a periodic reconciliation).
  A gateway-side rule is only as good as the last sync; `sparky status`
  shows the effective pool.

## What Sparky does not do

No self-healing restart of failed models (a dead rank marks the model
`failed` and releases its peers; a human re-loads it), no replicas or
autoscaling, no HA (Spark01 is a single point of failure), no
multi-tenancy or authentication beyond Tailscale + SSH, no model
downloads or recipe generation. See [Architecture](architecture.md) for
how the pieces fit, and [Configuration](configuration.md) for the files.

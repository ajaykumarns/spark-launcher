# Cluster profiles

A profile is a **named, reusable answer to the question "what should be
running right now?"** — a set of capabilities (chat, decisions, images,
speech, transcription, OCR), each pinned to a Spark, that you can switch
to in one command instead of loading and unloading models one by one.

This page explains what profiles are for, how they work, and how to
change them safely. If you only ever run one model at a time, you do not
need profiles — use `sparky load` / `sparky unload` (see
[Daily use](daily-use.md)).

## Why profiles exist

On two Sparks, "what is running" is a *combination* decision, not a
single-model decision:

- Memory is one shared pool per box. A chat model on Spark01 changes
  what can run on Spark01, and a `both` model changes both boxes at
  once. Switching one model can evict another, and you want to know
  that *before* you apply the change.
- Real work is multi-capability. Coding needs chat *and* decisions;
  a demo needs chat *and* images *and* transcription. Loading each
  service by hand, in the right order, with the right memory floors,
  is error-prone — especially when a high-memory model must start
  before a model that shares its remaining memory.
- You revisit the same combinations. A profile turns "my usual coding
  setup" or "image farm" into one name, so switching back is
  `profiles plan` → `profiles apply` instead of reconstructing the
  state from memory.
- Routing depends on what is ready. `spark-auto` only routes to models
  that are already resident. A profile defines which models *should*
  be resident, so the auto pool and the running state agree.

In short: `models.json` defines **what exists** (recipes and supported
placements). A profile defines **what should be on, right now**.
`profiles apply` is the transaction that moves the running set toward
the profile — it is not a continuous control loop (see
[What a profile is not](#what-a-profile-is-not)).

## What a profile is not

- **Not a model.** A profile never installs, downloads, or builds
  anything. It only uses recipes that already exist in `models.json`.
- **Not a script.** There is no ordering language or shell logic.
  Order comes from the capability groups and their provider lists, in
  file order.
- **Not continuously enforced.** Applying a profile records it as the
  last applied profile, but if a model is later stopped by hand,
  Sparky does not re-apply the profile. It is a switch you make, not
  a state the controller defends.
- **Not a boot policy.** Sparky does not apply a profile at boot and
  does not restart the prior set after a failed apply.
- **Not a single-model shortcut.** For one model, `sparky load NAME
  [--on PLACEMENT]` is simpler and does not disturb anything else.

## Quick start

```sh
sparky profiles list            # names, descriptions, capabilities
sparky profiles plan everyday   # preview the switch — changes nothing
sparky profiles apply everyday  # stop outgoing, start incoming, verify
sparky status                   # confirm readiness and the last profile
```

`plan` is always read-only and names what will stop, start, or be
restarted to meet memory floors. `apply` makes a fresh plan on the
controller, drains active work, and verifies readiness before saving
the profile as applied. Pass the plan's `plan_id` with
`--expect-plan ID` to make `apply` refuse if the plan has changed in
the meantime (the menu bar does this when you confirm a switch).

Profiles require the native lifecycle (`"lifecycle": "native"` in
`models.json`). Both `sparky profile` and `sparky profiles` work; all
three commands accept `--json`.

## Anatomy of a profile

Profiles live in `config/profiles.yaml`, beside `models.json` on the
head Spark (Spark01):

```yaml
version: 1
profiles:
  everyday:
    description: Chat and decisions with audio, images, and OCR.
    capabilities:
      chat:
        - glm: both
      decisions:
        - knowline: spark01
      images:
        - comfyui: spark02
      speech:
        - kokoro: spark01
      transcription:
        - parakeet: spark02
      ocr:
        - spark-ocr: spark01
```

- The YAML key (`everyday`) is the profile ID, used in `plan` and
  `apply`. IDs accept letters, digits, dots, hyphens, and underscores
  only — put the human-readable name in `description`.
- Each capability lists providers and their placements
  (`spark01`, `spark02`, or `both`). Listing a provider starts it or
  keeps it running; **omitting it stops it**. Use `capabilities: {}`
  to stop all profile workloads.
- The gateway, inference proxy, and Sparky controller run
  independently of profiles. A profile only controls model and service
  residency.
- Order matters within a device: start a model with a high memory
  floor before a model that can share the remaining memory. The plan
  shows which later models may need to be restarted to meet an
  earlier model's floor.

### One public ID per capability

Model IDs stay the same across profiles. If two workload entries run
the same model with different memory settings, set `public_model` on
the alternate entry to the canonical workload key. For example,
`inkling-2-mini-shared` can set `"public_model": "inkling-2-mini"`.
Keep the canonical display name independent of the device and memory
settings.

The catalog exposes one public ID. Inference sends it to the ready
runtime in that group. Old workload IDs remain valid aliases.
Requests do not start a stopped runtime. If multiple runtimes in a
group are ready, inference reports an error instead of choosing an
arbitrary target. Profile plans and lifecycle records keep their
internal workload keys so memory and service ownership stay explicit.
OpenCode keeps legacy model-map keys for saved sessions, but those
keys send the canonical API ID.

## How apply works

1. **Re-plan.** Apply makes a fresh plan on the controller and uses
   the existing lifecycle and request-drain rules. New model
   requests may wait while the switch runs.
2. **Stop first.** All planned stops finish before any start. The
   planner keeps a model when its placement and running recipe
   already match and Sparky confirms readiness; it stops loaded
   models outside the profile. Protected models stay running.
3. **Start in parallel across nodes.** Independent starts on
   different devices run at the same time. Steps on the same device
   stay in plan order and wait for readiness. A `both` model waits
   for earlier steps on both devices.
4. **Enforce memory floors.** The scheduler reserves devices used by
   a conditional peer stop or a startup memory check, re-reads
   available memory after earlier steps, and enforces configured
   startup memory floors for models and services. Service starts
   hold an exclusive device reservation through readiness. If memory
   is still low after the planned stops, only the listed models
   needed to make room are stopped — and restarted in profile order.
   The final memory check runs after device admission. The native
   model supervisor keeps its own memory and image-job checks.
5. **Verify, then save.** Final route updates run after all starts
   finish. The saved profile remains the last successful selection
   until the new profile passes its final checks.

Failure semantics are deliberately conservative: after a start fails,
Sparky schedules no new starts, waits for starts already in progress,
and reports completed steps plus all startup errors. A failed switch
keeps the last successfully applied profile name — it does not
auto-restart the prior set. Review live state and plan again.

During apply, the CLI and menu bar show every active step and its
elapsed time; `status --json` includes them under
`profile_transition.active_steps`.

### The memory-floor trap

When the model you are starting is **already running**, it is holding
the memory itself, so free memory looks too low and `apply` may
evict an innocent co-resident model to satisfy the gate. If a plan
says it may stop a model you wanted to keep, stop the target model
first, then apply, and verify afterwards that the models you wanted
kept are still `ready`.

## Verification: ready is not verified

`profiles plan` reports which requested capabilities are available
now (running and ready on their node) and the expected `spark-auto`
targets under the current Bifrost routing policy. That is not proof
that the route through the gateway works.

After a successful apply, the CLI sends one tiny OCR request through
the gateway and reports it under "Route verification". A verified OCR
route means the route reaches the OCR service on its declared node;
a failed check fails the command, so a cron or the menu bar sees a
loud failure instead of an unverified success. Speech, transcription,
and images are reported as "not verified" until a real probe exists
for them — a running service is reported as running, never as
verified. `sparky doctor` checks the same OCR route and exits
nonzero when it fails.

`doctor` also checks per-node service registration with read-only
SSH probes (`tailscale serve status` on the worker node, and the
`spark_ocr` MCP client's connection string through the gateway admin
API). An OCR placement change without a gateway re-point shows up as
a failed MCP connection-string check and as a failed route probe.

## Adding or changing a profile

There is no `sparky profiles add`. To add one:

1. Back up `config/profiles.yaml`.
2. Append a new profile block (copy an existing profile and change
   the model ID on the capability you want different).
3. Validate the YAML, then `sparky profiles plan <new>` and read it.
4. `sparky profiles apply <new>` only when the plan matches intent.
5. Keep the previous profile — rolling back is just applying it.

To change an existing profile, edit the file the same way and plan
first. If the change affects a running model, the plan will show
whether it keeps, restarts, or stops it.

## Services inside profiles

- **ComfyUI:** Sparky refuses to stop ComfyUI while it has active or
  queued jobs. Image workflow requests use the engine selected by the
  applied profile, and the Bifrost image API requires its configured
  model node to match the selected engine. Checkpoints load per
  workflow; profile apply does not change image engine memory limits.
- **Audio:** Containers start in recipe order and stop in reverse
  order. Docker health is checked when the container reports it.
  Stop operations can interrupt active audio or OCR requests.
- **OCR:** Health is checked via the OCR health endpoint and the
  existing OCR controls. Apply does not change system boot policies.
- **Gateway routes and MCP strings are not rewritten by apply or
  doctor.** They are written once when a service is installed.
  Drift after a placement change is detected by the route
  verification and service checks above. To re-point either after
  moving a service, edit the provider or MCP client through the
  gateway admin API (base-URL only) on the gateway host, then re-run
  `sparky doctor`.

## Scheduled checks

`sparky canary` is the cheap scheduled route check: gateway
reachability plus the OCR route through the gateway. It is silent on
success (so a cron delivers nothing) and prints failure details and
exits nonzero on failure (so a cron can deliver an alert). It never
touches harnesses, services, or SSH — `sparky doctor` does the full
check.

## Chat routing weights

With `auto.routing: bifrost`, use optional `auto_weights` to set the
`spark-auto` share for each chat provider in a profile. For example:

```yaml
profiles:
  everyday:
    auto_weights:
      qwen3.8-flash-next: 0.65
      ornith-1.5-35b-a3b-nvfp4: 0.35
    capabilities:
      chat:
        - qwen3.8-flash-next: spark01
        - ornith-1.5-35b-a3b-nvfp4: spark02
```

Each weight must be a finite positive number. Relative values such as
65 and 35 also work. Include every chat provider exactly once. Model
aliases are accepted and stored under their canonical model names.
Unknown providers, decision models, duplicate aliases, and incomplete
maps are rejected.

When a weighted profile is selected, `spark-auto` uses only its ready
chat providers that are also permitted by `auto.targets`. Sparky
normalizes their weights. If only one is ready, it receives 100
percent. If none are ready, Sparky publishes the existing
unavailable target. Routing never loads a stopped model. Models
loaded outside a weighted profile remain available through their
direct routes. Profiles without `auto_weights` retain equal routing
across the ready pool.

Bifrost still owns session affinity. The weights choose a route for
new sessions or requests without an affinity match. A stable
`x-bf-session-id` keeps later requests on the chosen model while that
affinity remains valid. The shares are approximate; they do not divide
tokens or GPU time.

Profile apply uses the target profile's weights even if no models need
a restart. Normal route reconciliation reads the saved profile file,
so controller restarts and `sparky sync` preserve the configured
shares. Invalid edits report an error and leave the last gateway rule
intact. Decision routing is unchanged. `profiles plan`,
`profiles list --json`, and `status --json` expose the configured or
effective shares.

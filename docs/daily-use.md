# Daily use

The commands you will actually run, in the order you usually run them.
Every command has per-command help: `sparky load --help`.

## Check state first

```sh
sparky status      # memory, running models, queued work, last profile
sparky models      # configured models (no load)
sparky devices     # per-node memory, disk, GPU, containers
sparky doctor      # gateway, harnesses, OCR route, service registration
```

`status` is the only proof of residency. A model in `models` is
configured, not necessarily loaded. `doctor` exits nonzero on failure
and reports every failing check, not just the first.

## Switch one model

```sh
sparky plan load glm              # preview: evictions, memory check
sparky load glm                   # drain active work, then load
sparky load glm --on spark02      # one-off placement override
sparky unload glm                 # drain, then unload
sparky config placement glm spark02   # change the saved default
```

- `plan` changes nothing. Read the "May first stop … if memory is low"
  line before applying anything.
- Without `--force`, loads/unloads wait for active requests and image
  jobs to finish. Unknown activity blocks the operation — that is a
  safety feature, not a bug.
- `--force` cancels conflicting requests and can cut off partial
  responses. Protected models and active image jobs still block it.
- Inference never loads a stopped model. If a harness reports 409,
  switch explicitly.

## Switch a whole capability set

```sh
sparky profiles list
sparky profiles plan everyday
sparky profiles apply everyday
sparky status
```

Profiles pin chat, decisions, images, speech, transcription, and OCR
to placements. Apply is a transaction: stops outgoing, starts incoming
(parallel across nodes, in order per node), verifies readiness, then
syncs routing. See [Profiles](profiles.md) for ordering, weights, and
the memory-floor eviction trap.

## Launch a coding harness

```sh
sparky claude --model glm --dry-run      # preview, starts nothing
sparky claude --model glm -- --continue  # native args after --
sparky codex --model glm --project ~/dev/project
sparky hermes --model glm
sparky opencode --model glm -- run 'Explain this project'
```

- `--dry-run` previews; `--prepare` writes settings without starting.
- Launching does not load a model. If the model is not ready, Sparky
  reports the required switch instead of starting it.
- `sparky sync` refreshes Hermes's provider from the live catalog.
- `sparky logs --limit 5` shows recent local launches.

## Images

```sh
sparky run comfyui workflow-api.json --on spark02
```

The workflow must be a ComfyUI **API-format** export (not a browser UI
export). Submission returns a job ID — check job completion separately;
it does not mean the image is done. `sparky image-profile shared |
dedicated` controls whether image jobs may share a device with running
language models (default: dedicated/exclusive).

## OCR, speech, transcription

OCR is managed separately (see
[Advanced services](advanced-services.md)):

```sh
sparky ocr status
sparky ocr start
sparky ocr stop
```

Requests while OCR is stopped fail; they do not start it. Speech and
transcription services are profile-managed; check their readiness in
`sparky status`.

## Scheduled checks

```sh
sparky canary    # gateway + OCR route; silent on success, loud on failure
```

Wire `canary` into cron for a cheap hourly alert. Use `doctor` for the
full check. See [Profiles](profiles.md) for how the canary is scheduled
in the reference deployment.

## Update

```sh
sparky update --check    # report only, writes nothing
sparky update            # update Mac + both Spark CLIs (CLI only)
```

The updater verifies release digests, stages on each Spark, and rolls
back on failure. It refuses while loads are queued or controller state
is unreadable. It does not touch models, configuration, services, or
the menu bar app.

# Configuration

Four files, four owners. Edit the wrong one and the change will be
ignored, overwritten, or applied to the wrong machine.

| File | Lives on | Owner | What it controls |
|---|---|---|---|
| `client.json` | Mac, `~/.config/sparky/` | `sparky init` / hand edit | Gateway URL, SSH aliases, `remote_root`, model prefix |
| `models.json` | Spark01, `<root>/config/` | Hand edit + `sparky config` | Catalog, recipes, placements, `auto` targets, policy |
| `profiles.yaml` | Spark01, `<root>/config/` | Hand edit | Named capability sets → model → placement |
| `gateway/data/config.json` | Spark01, `<root>/gateway/data/` | Hand edit (backed up) | Bifrost providers, keys, allow-lists |

See [Architecture](architecture.md) §4 for the ownership diagram.

## The safe change loop

Every change to any of these files follows the same loop:

1. **Back up the specific file** before editing (dated copy, mode 0600
   for gateway config).
2. **Edit in place.** Keep the bind-mounted inode for the gateway
   `config.json` (edit with a script, do not replace the file).
3. **Validate.** `sparky config validate` for `models.json`.
4. **Plan before applying.** `sparky plan …` / `sparky profiles plan …`.
5. **Restart the right component** (see restart rules below).
6. **Verify live.** `sparky status`, then one real request through the
   gateway. A health endpoint alone does not prove inference works.

## Client file (`client.json`)

Created by `sparky init --gateway …`. See
[`config.example.json`](../config.example.json). Fields:

- `gateway` — Bifrost HTTPS URL (e.g. `https://spark01.your-tailnet:8443`).
- `model_prefix`, `default_model` — how harnesses address models
  (default `garuda/` and `garuda/spark-auto`).
- `admin_ssh_host`, `worker_ssh_host` — SSH aliases for the two nodes.
- `remote_root` — cluster root on the Sparks
  (`/home/<user>/spark-cluster`).
- `timeout_seconds`, `compact_percent` — harness launch settings.

This file never defines models. If you find yourself adding a model
here, it belongs in `models.json` instead.

## Central file (`models.json`)

The authoritative catalog. Top level:

- `version`, `root` — schema version and cluster root path.
- `controller_port` (default 8020), `manager_url` (legacy mode only).
- `policy` — `protected_models` (e.g. `parakeet`), `idle_ttl_seconds`
  (0 = no idle unloading), `interrupt_active_jobs`.
- `nodes` — **exactly** `spark01` and `spark02`, each with `ssh`,
  `direct_ip`, `tailscale_ip`, and ComfyUI settings (`comfy_url`,
  `comfy_root`, `comfy_unit`, `asset_roots`).
- `models` — the catalog (below).
- `auto` / `decision_auto` — permitted targets for `spark-auto` /
  `spark-decision/auto`.

### A model entry

```json
"glm": {
  "kind": "llm",
  "name": "GLM example",
  "aliases": ["glm"],
  "run_on": "spark01",
  "keep_loaded": false,
  "output_tokens": 16384,
  "inputs": ["text"],
  "reasoning": false,
  "settings": {
    "spark01": {
      "units": { "spark01": "garuda-glm.service" },
      "backend_url": "http://127.0.0.1:8001",
      "context_tokens": 262144,
      "concurrency": 4,
      "weights": { "spark01": ["/home/<user>/spark-cluster/models/glm-..."] },
      "minimum_available_gib": { "spark01": 17.5 },
      "parameters": { "max_sequences": 8, "gpu_memory_utilization": 0.8 },
      "parameter_bindings": [ /* how parameters are written into recipe files */ ]
    }
  },
  "monitoring": { "containers": ["garuda-glm"] }
}
```

Field notes:

- `run_on` is the saved default placement. `load --on` overrides it for
  one load; `config placement` changes the saved default (next load
  only, never moves a running model).
- `settings` is per-placement. A placement with no `settings` entry
  cannot be loaded, even with `--force`.
- `units` names the systemd unit Sparky owns. It will refuse to stop a
  container it did not start (see [Troubleshooting](troubleshooting.md)).
- `minimum_available_gib` is the free-memory floor checked before start.
  Set it from measured peak allocation, not weight size alone.
- `parameter_bindings` maps catalog parameters into recipe files
  (`nvidia_json`, `env`, `python`, `command` formats). Editing the
  catalog does not rewrite a running model's recipe; the supervisor
  freezes a recipe snapshot at start.
- Kinds: `llm`, `audio` (Parakeet, Kokoro, Whisper), `comfyui` (engine),
  `comfy_model` (image checkpoint, `engine: comfyui`), decision models
  (`api_kind: "decision"`).

[`cluster.example.json`](../cluster.example.json) is a complete
reference deployment with every kind shown. It uses documentation IPs
and placeholder paths — adapt it, do not copy it blindly.
[`examples/minimal-models.json`](../examples/minimal-models.json) shows
the smallest plausible shape and is **illustrative only**: it has no
real units, backends, or weights.

## Profiles (`profiles.yaml`)

```yaml
version: 1
profiles:
  everyday:
    description: Chat and decisions with audio, images, and OCR.
    capabilities:
      chat:
        - glm: spark01
      decisions:
        - knowline: spark01
      images:
        - comfyui: spark02
      speech:
        - kokoro: spark02
      transcription:
        - parakeet: spark02
      ocr:
        - spark-ocr: spark02
```

- The YAML key is the profile ID (letters, digits, dots, hyphens,
  underscores only). The readable name goes in `description`.
- Listing a provider starts (or keeps) it; omitting it stops it.
  `capabilities: {}` stops all profile workloads.
- Optional `auto_weights` per chat provider weights `spark-auto`
  shares. See [Profiles](profiles.md) for the rules.
- There is no `sparky profiles add`. To add a profile: back up the
  file, append a block, validate the YAML, then `profiles plan` /
  `profiles apply`. Keep the old profile to roll back.
- Profiles require the native lifecycle.

## Gateway config (`gateway/data/config.json`)

Source of truth for Bifrost. The live SQLite DB is re-seeded from it on
every gateway restart, so **edit the JSON, never the DB**.

For `spark-auto` membership, three layers must agree, all by model ID:

1. `auto.targets` in `models.json` — the permitted set.
2. The controller-maintained routing rule `sparky-spark-auto` — ready
   models only, updated on controller restart / `sparky sync`.
3. The gateway key allow-list (`providers.<name>.keys[].models`) — a
   loaded model missing here is silently skipped by `spark-auto`.

Safe order after changing either file: restart the controller
(re-reads `models.json`) → restart the gateway (re-seeds the allow-list)
→ restart the controller again (reinstalls routing rules) → load or
apply the model. Verify with `auto_routing.ready_models` in
`sparky status --json`.

## Restart rules

| Change | Restart needed |
|---|---|
| `client.json` | None — read on each CLI run |
| `profiles.yaml` | None — read on each plan/apply |
| `models.json` (recipes, placements, `auto`) | Restart `sparky-controller.service` on Spark01 |
| Gateway `config.json` (providers, allow-lists) | Restart the gateway container, then the controller (routing rules) |
| `sparky` binary | `sparky update` (CLI-only transaction) |
| Systemd unit / recipe file | Only via Sparky load/unload, not by editing the running unit |

Controller restarts do not interrupt model containers. Gateway restarts
briefly interrupt in-flight gateway traffic.

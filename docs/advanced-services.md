# Advanced services

OCR, image sharing, and decision-model routing. These are opt-in services
on top of the core chat/image/audio setup; the everyday path is covered
in [daily use](daily-use.md).

## OCR service

OCR management uses administrator SSH to Spark01. Update Sparky on the client and
Spark01 before using these commands. It does not require an update on Spark02.
The client file must have `admin_ssh_host`, an absolute `remote_root`, and the
HTTPS Bifrost `gateway`. The cluster root must already contain the Bifrost setup.

Spark01 needs Git access to the private OCR repository, Docker Engine, the Compose
plugin with GPU support, NVIDIA Container Toolkit, and passwordless `sudo -n docker`
for the administrator account. Git authentication stays on Spark01. Do not put
credentials in the repository URL. OCR bootstrap downloads pinned model weights.

```sh
sparky ocr install --repo git@github.com:OWNER/PRIVATE-OCR.git --ref main
sparky ocr status
sparky ocr stop
sparky ocr start
sparky ocr status --json
```

The first install requires `--repo`. Use a commit hash with `--ref` for a fixed
source revision. Later `sparky ocr install` reuses the saved repository and ref.
It checks out that ref again. For a branch, this installs its current commit.
For a commit hash, it keeps that exact commit. Use `--rebuild` to rebuild images;
otherwise an existing image for the package version is reused.

Install builds missing images, prepares models, creates private service settings,
starts OCR, and registers its Bifrost provider and MCP tool. It preserves existing
OCR credentials and custom model-cache paths. It refuses to replace a Mistral
provider owned by another service. A failed activation attempts to restore the
previous OCR service. Build and registration details stay in a private install log
on Spark01. JSON stdout contains one result. Interrupted remote work may continue;
check `sparky ocr status` before retrying.

Files are stored under `<remote_root>/ocr/`: `service.env` holds the private token,
`sparky-install.json` identifies the selected source revision, and `releases/`
contains source checkouts and install logs. Existing `ocr/source/deploy/.env`
settings are adopted on the first managed install. Previous source releases remain
on disk for recovery. They are not removed automatically.

Status reads container state and the HTTP health endpoint. It does not run OCR,
load models, or change services. `api_ready` checks the API, not OCR accuracy or a
warm GPU worker. Start uses the installed image and settings. It does not build
or download weights. Stop stops only the `spark-ocr` container and releases its
worker memory. Model files and Bifrost registrations stay in place. Requests while
OCR is stopped fail; they do not start it. Run `sparky ocr start` explicitly.

These commands do not load, unload, or restart language models. OCR is a separate
Docker service. Resource admission for language and image models does not account
for OCR allocations. A GPU allocation failure produces an OCR error. This interface
does not add a new scheduling or model-switch policy.

### Sharing a device between language models

A language model owns its devices exclusively by default. With the native lifecycle, a placement can set `shared_device: true` to permit other opted-in language models on the same device. Each shared placement must specify a positive `minimum_available_gib` for every device it uses. This is the free memory required before that model starts. Set it high enough for the model's full runtime allocation and the memory reserve needed by the host. Bound each backend's memory use separately; this check is not a runtime memory limit.

Sparky admits a new model only after existing shared owners are ready. It keeps the selected recipe for each running model, so a later catalog edit cannot change that model's ownership. Models that do not opt in remain exclusive. The legacy lifecycle does not support this setting.

### Automatic routing for decision models

Use `spark-decision/auto` with Bifrost's `/v1/decisions` endpoint.
The controller uses the same routing-rule update process as chat auto routing.
It includes only loaded, ready decision models in the rule.
It removes a target before that model stops.
Requests never load or unload a model.
If no decision model is ready, the route returns HTTP 503.

Configure the permitted models in the central file:

```json
"decision_auto": {
  "routing": "bifrost",
  "targets": ["knowline-4b-gen5.5", "jeffan-9b-1211"]
}
```

Each target must have `api_kind: "decision"`.
Bifrost balances requests across ready targets with equal weights.
Stopped models do not enter the pool.
The `decision_auto_routing` field in `sparky status --json` shows the current pool.

The Bifrost alias provider is `spark-decision`.
Its TypeSafe configuration uses the existing controller endpoint and decision request path.
Its key permits `auto` and the internal `sparky-decision-auto-unavailable` error target.
The controller maintains the `sparky-decision-auto` routing rule.
That rule sends ready requests through the existing `spark-decisions` provider.
The chat auto rule and named model routes stay separate.

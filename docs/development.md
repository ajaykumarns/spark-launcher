# Development, releases, and internals

This page collects the maintainer-facing material that used to live in the
top-level README: building from source, the pre-push gate, releases, the
updater, the macOS menu bar, the native lifecycle, and the legacy Python
trees. For using Sparky day to day, see the [README](../README.md) and
[daily use](daily-use.md).

## Install and verify

The Go build is authoritative. It produces the `sparky` command and the
standalone `sparky-install` helper with no system package dependencies.

```sh
make build                # dist/sparky and dist/sparky-install (this machine)
make crossbuild           # darwin/arm64 and linux/arm64 under dist/
make test                 # Go test ./...
make race                 # Go test -race
sparky --help
```

`dist/` is build output and never committed. Builds use reproducible flags
(`-trimpath`, `-buildvcs=false`) and touch no network, services, or models.

## Pre-push gate

The repository carries a versioned `.githooks/pre-push` hook — gofmt
(`make fmt-check`) and `go vet`, nothing expensive — installed once per
clone with:

```sh
git config core.hooksPath .githooks
```

It runs before the push and aborts with a clear message when the tree is not
clean, so a formatting or vet failure never reaches `main` in the first
place (CI only runs after the push lands). It skips the tests and race
detector on purpose; those stay in CI.

Install the compiled `sparky` binary with the standalone installer:

```sh
./dist/sparky-install --source ./dist/sparky
```

The default target is `~/.local/bin/sparky`; pass `--target` to choose another
path. The installer validates that the source is a real binary for the current
machine's architecture, keeps a private backup of the previous target (its
bytes, or the original symlink name when the target is a `uv`-managed link),
and replaces the target atomically. If another writer changes the target
during the install, the install aborts and the target is left untouched. A
running process keeps using its old binary file; the replacement takes effect
on the next launch.

Replacing an old **Python zipapp** helper while the legacy Python controller
is still running would break its lazy imports. The installer refuses that
replacement by default. Drain and stop the old Python controller first, then
run again with `--legacy-processes-stopped`. The installer never kills
processes or changes services; it only confirms that you stopped them. This
explicit flag is for the one-time migration to the native binary.

Stage the cluster configuration on Spark 1. The explicit node installer
creates the controller service and ComfyUI guards. It waits for image queues
to drain before it restarts each ComfyUI service. It preserves running LLM
and Parakeet containers. It keeps private backups of changed server files.

```sh
sparky node install --dir /path/to/staged-config
```

The staged folder must contain `models.json`. The first install creates the central file. A later install preserves an existing central file. The `node` command is the private machine protocol. Normal users do not need it. Its output stays JSON for the manager and SSH transport.

`sparky` is the sole command. Old `spark`, `spark-models`, and `opencode-spark` commands are removed. There are no compatibility wrappers.

## Releases

Releases are cut from `main` by tag. Use a **stable numeric tag** — `vX.Y.Z`
only, for example `v0.6.3`. Prerelease and build-metadata spellings such as
`v0.6.3-rc.1` or `v0.6.3+build7` are rejected, so a published version always
means an approved `main` commit.

```sh
git tag v0.6.3
git push origin v0.6.3
```

`.github/workflows/ci.yml` runs on every pull request and every push to `main`:
`go vet`, `go test ./...`, the race detector, both crossbuilds, and a real
AppKit app build on a macOS ARM64 runner.

Both `ci.yml` and `release.yml` install Go with `go-version-file: .go-version`
(currently `1.27.3`), the pinned release toolchain, so CI tests exactly the
compiler that cuts a release. The `go 1.24.0` line in `go.mod` is only the
language minimum, not the supported release toolchain; `go.mod` and `go.sum`
stay unchanged.

`.github/workflows/release.yml` builds the tag and **fails closed**: nothing is
published unless every gate passes.

- The tag is `vX.Y.Z`, peels to a commit reachable from `origin/main`, and
  still points at that commit when publish runs.
- `go vet`, the tests, and the race run against the tagged commit, not the
  moving tip of `main`.
- Both platforms build from that exact commit and embed its full SHA, so
  `sparky --version` prints `sparky 0.6.3 (commit <sha>)`. A build from a plain
  checkout keeps the development default: it prints `sparky 0.6.2` with no
  commit injected (the version is only written in at release link time).
- Every archive is unpacked and checked before upload: the CLI must be a real
  ARM64 executable for its platform, `BUILDINFO.json` must record the tag,
  version, and commit, and the digests must match what was built.

Each release publishes the same asset set, and each tarball the same layout, so
install scripts never change between versions:

| Asset | Contents |
| --- | --- |
| `sparky-<version>-linux-arm64.tar.gz` | `sparky` and `sparky-install` for both Sparks |
| `sparky-<version>-darwin-arm64.tar.gz` | `sparky` and `sparky-install` for the Mac |
| `Sparky-<version>-darwin-arm64.app.zip` | `Sparky.app` menu bar app |
| `SHA256SUMS` | digest of every asset above |
| `release-metadata.json` | tag, commit, platforms, and per-file digests |

```
sparky-<version>-<os>-<arch>/bin/sparky
sparky-<version>-<os>-<arch>/bin/sparky-install
sparky-<version>-<os>-<arch>/BUILDINFO.json
sparky-<version>-<os>-<arch>/LICENSE
```

Install from a release: download the archive for your platform plus
`SHA256SUMS`, verify **only the archive you downloaded**, then extract and run
the bundled installer. `SHA256SUMS` lists all three assets, so checking the
whole file with a single archive would fail on the two you did not fetch; the
`awk` filter selects the one line for `${ASSET}` before `shasum`/`sha256sum`
verifies it.

On the Mac (Apple Silicon):

```sh
set -eu
VERSION=0.6.3
BASE=https://github.com/ajaykumarns/spark-launcher/releases/download/v${VERSION}
ASSET=sparky-${VERSION}-darwin-arm64.tar.gz
curl -fLO "${BASE}/${ASSET}"
curl -fLO "${BASE}/SHA256SUMS"
awk -v a="${ASSET}" '$2 == a' SHA256SUMS | shasum -a 256 -c -
tar -xzf "${ASSET}"
./sparky-${VERSION}-darwin-arm64/bin/sparky-install \
    --source ./sparky-${VERSION}-darwin-arm64/bin/sparky
sparky --version
```

On each Spark (Linux ARM64), use the `linux-arm64` archive and `sha256sum`:

```sh
set -eu
VERSION=0.6.3
BASE=https://github.com/ajaykumarns/spark-launcher/releases/download/v${VERSION}
ASSET=sparky-${VERSION}-linux-arm64.tar.gz
curl -fLO "${BASE}/${ASSET}"
curl -fLO "${BASE}/SHA256SUMS"
awk -v a="${ASSET}" '$2 == a' SHA256SUMS | sha256sum -c -
tar -xzf "${ASSET}"
./sparky-${VERSION}-linux-arm64/bin/sparky-install \
    --source ./sparky-${VERSION}-linux-arm64/bin/sparky
sparky --version
```

The installer keeps a private backup of the previous binary and replaces the
target atomically, so an interrupted install leaves the old binary serving (see
*Install and verify*). Unzip `Sparky-${VERSION}-darwin-arm64.app.zip` from the
same `${BASE}` URL and copy `Sparky.app` to `~/Applications`; the app is signed
ad-hoc by the build runner and is **not notarized**, so Gatekeeper warns on
first launch.

Build the same artifacts locally without publishing them:

```sh
make release-linux VERSION=0.6.3 COMMIT=$(git rev-parse HEAD)
make release-macos VERSION=0.6.3 COMMIT=$(git rev-parse HEAD)
```

They land in `dist/release/` with the per-platform `SHA256SUMS.<os>-<arch>`
files; only the workflow's publish step uploads anything.

Nothing in the release path deploys, installs, or restarts anything. The
workflow creates a GitHub Release with assets attached and nothing more —
downloading, installing, and restarting Spark stay explicit operator actions,
and publishing never overwrites an already published release.

## Updating an existing cluster

With Sparky 0.6.4 or newer on the Mac, one command updates the Mac CLI
and both Spark CLIs. Spark nodes can start from 0.6.3:

```sh
sparky update --check         # report what would change; writes nothing
sparky update                 # apply the newest release
sparky update --tag v0.6.4    # pin one release
sparky update --json          # machine-readable single object
```

`sparky update` is CLI-only. It replaces the `sparky` binary on each machine
and nothing else: no models, weights, recipes, configuration, services, or
menu bar app change. It reads the cluster hosts and `remote_root` from the
same central configuration every other command uses, so it needs no target
flags of its own.

How it works:

- The release is resolved from GitHub and every asset is verified against
  `SHA256SUMS` before anything is touched. A digest mismatch stops the run.
- Everything is staged locally in a private `0700` task directory first. Each
  Spark receives the verified Linux CLI, installer, and `BUILDINFO.json` under
  `<remote_root>/.sparky-update/<tag>-<task>/`, and every digest is confirmed
  by reading it back before any install runs.
- The head runs one transaction through the **staged** binary. Each Spark
  binary is replaced atomically with a private backup. The head controller
  restarts only when it is active and its running binary is stale. If a step
  fails, the transaction attempts to restore both Spark binaries.
- The Mac updates itself last, only after both Sparks report success, using
  the same verified installer path as a manual install. A failure anywhere
  before that leaves the Mac binary untouched.
- Task staging is removed after verified success or complete recovery.
  Uncertain outcomes keep the staging files for recovery. Backups are kept.

Safety gates: the run refuses while any load is queued, starting, or stopping,
and refuses when the head controller state cannot be read at all — an
unreadable state is treated as busy, never as idle. There is no force flag.
The Mac needs 0.6.4 or newer. Each Spark needs 0.6.3 or newer for the
file transfer protocol. Older installations need one manual update first.
Target releases must publish the per-binary hashes added in 0.6.4.

Exit codes: `0` success (a complete `--check` is also `0` even when an update
is available), `1` failure or an incomplete check, `2` usage error, `130`/`143`
interrupted. A partial per-component report is emitted even on failure or
interrupt, so you always see what converged. `sparky node self-update` is the
private protocol used by the updater; calling it directly returns an error
report and exit `1`.

## macOS menu bar

A native status icon opens a standard macOS menu: Sparky and the current state, the
real loaded model and placement, in-use / total memory per Spark, active
requests, and the last update time. The selected profile name and optional
description appear at the top of the menu.
The Switch Profile submenu lists profile names and descriptions. It marks the
selected profile and shows the plan before it applies a change.
Settings holds start-at-login, show-title, and diagnostics. Quit is a main menu item.

![Sparky native macOS menu showing the active model, per-device memory, and Settings submenu](images/sparky-menu.png)

Build and launch the menu app on macOS:

```sh
make menubar
ditto --norsrc --noextattr dist/Sparky.app ~/Applications/Sparky.app
open ~/Applications/Sparky.app
```

The bundle includes the CLI. Loading a model from the menu runs that CLI in the
background. Closing the menu does not cancel a load. Start at login is opt-in.
The native menu uses system spacing, keyboard navigation, checkmarks, and
submenus. It displays per-device memory; it does not combine the Sparks into
one memory budget.

See [menubar.md](menubar.md)
for flags, install, settings, and signing vs notarization. Go keeps all
business logic and runs the existing CLI in the background; a small AppKit
bridge only draws the view. It never loads a model on its own, and never unloads
or cancels remote work when you quit.

---

## Native lifecycle

The central file's `lifecycle` field selects the model lifecycle. The default
is **llama-swap**: with `lifecycle` unset or `"llama-swap"`, llama-swap keeps
handling explicit load and unload exactly as today, while admitted inference
is proxied by the Go controller straight to the model server (in both
lifecycles), and the native records and supervisor stay dormant
(`internal/sparky/runtime.go`, `internal/sparky/image.go`). Only `"native"` switches the native
path; any other spelling is rejected, never silently mapped.

With `lifecycle: "native"`:

- **Durable supervisor.** Each model start writes a lifecycle record under
  `controller/lifecycle/<name>.json` (single JSON file, `0600`, atomic) before
  any unit is started. The record freezes the recipe snapshot, nodes, units,
  placement, generation token, and recipe fingerprint. A systemd `ExecStop`/
  `ExecStopPost` hook calls `sparky node lifecycle --action stop|cleanup`, so
  a supervisor crash still drains the ranks it owns — ownership is read from
  the durable record, never from a live flag (`internal/sparky/native_supervisor.go`, `native_state.go`).
- **Exact-model readiness.** Readiness requires the backend's `/v1/models` id
  to match the catalog name exactly (not an alias or prefix) and all recorded
  ranks to stay in the exact systemd unit. A stale health endpoint on the
  recipe port refuses the start.
- **Stop and rollback.** Stop only touches the units this generation actually
  attempted (durable attempt flags) or, once ready, all recorded units.
  A failed startup rolls back the ranks it started and confirms them stopped
  before the record goes to `failed`. A failed recipe render rolls the
  original live file back from its captured mode and content.
- **Same-model migration.** A re-run of the same model with the same recipe
  fingerprint adopts the in-progress `queued`/`starting` record instead of
  restarting; a different fingerprint on an in-flight model is refused. The
  switch-over conditions remain the operator's: agent sessions drained and
  idle, gateway auth active, zero queued requests, and the old Python
  controller stopped — see the installer note below for the zipapp rule.
- **Protected guards.** Protected audio (Parakeet) containers and active or
  unknown image-engine work always block a start that needs their devices;
  failures and unknowns are never read as idle. The ComfyUI guard remains the
  engine-owned `internal/sparky/assets/comfy_guard.py`.

The controller serves the compatibility surface Bifrost and clients use:
`GET /v1/models` (exact ids plus aliases), loopback `POST /v1/chat/completions`
and `/v1/completions`, `GET /sparky/catalog`, `GET /v1/image-models`,
`POST /v1/images/generations`, `GET+POST /control/*`, and `POST /jobs/acquire|release|cancel`. The `/v1/responses`, `/v1/embeddings`, Anthropic, and audio routes stay with the nginx/Bifrost layer, and llama-swap's private UI endpoints are deliberately not exposed.

## Legacy Python source

The `src/` and `tests/` Python trees are reference and rollback only. They are
not built or installed; run them only for comparison with
`make test-python-reference`. The migration to the native Go binary drains
and stops the old Python controller before the helper is replaced, keeps the
same selected model placement, retains private backups for rollback, and
brings manager parity up to date before the native path is switched on.
Native deployment is verified and current (see [internal/VALIDATION.md](internal/VALIDATION.md)).
The legacy default is retained for controlled migration and rollback: with
`lifecycle` unset or `"llama-swap"`, llama-swap keeps handling explicit load
and unload as before; admitted inference goes to the model server directly in
both lifecycles. The native lifecycle is an explicit configuration choice
(`"native"`) with its own durable record, supervisor, and rollback path. The
Python-engine-owned ComfyUI guard and the OCR bootstrap are unchanged
exceptions owned by the engines. The Python Sparky trees in `src/` and
`tests/` are reference and rollback only; they are unused by the installed
native binaries.

The interface review is in [internal/usability-review.md](internal/usability-review.md). The full correctness review is in [internal/correctness-review.md](internal/correctness-review.md). Current checks are in [internal/VALIDATION.md](internal/VALIDATION.md).

Focused verification tools cover resource planning, node reservations, guarded ComfyUI execution, numeric recipe rendering, native harness parsers, and synthetic harness requests. Synthetic tests do not prove model quality. Live checks must distinguish a prepared recipe from a loaded and verified model.



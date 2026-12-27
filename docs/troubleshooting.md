# Troubleshooting

Start at the layer that is failing. A successful SSH connection does
not prove the gateway is up, and a healthy container does not prove the
controller thinks it is ready.

## First steps (always)

```sh
sparky status      # actual placement, readiness, queues
sparky doctor      # gateway, harnesses, OCR route, service registration
ssh -G spark01-admin   # resolved host/user/key for SSH aliases
```

## 409 "not ready at the selected placement"

The container may be healthy while `sparky status` shows the model
`stopped`. Cause: the container was started directly with `systemctl`
or `docker`, bypassing the controller, so its lifecycle record still
says `stopped` and the gateway refuses to route.

Fix: stop the externally started unit, then reconcile through Sparky
(`sparky profiles apply <profile>` or a `plan`/`load`). Do not restart
the container again — that deepens the disagreement.

## "Sparky cannot confirm ownership"

Same root cause as above. Sparky deliberately will not seize a
container it did not start. Stop the foreign unit first, then re-run
the profile apply / load.

## A profile apply evicted a model you wanted to keep

The memory gate: if free memory is below the target model's
`minimum_available_gib`, apply may stop other loaded models to make
room. Trap: if the target model is **already running**, it is holding
the memory itself, so free memory looks too low and an innocent
co-resident model gets evicted.

Fix: stop the target model first, then apply. Verify afterwards that
the models you wanted kept are still `ready` in `sparky status`.

## Load blocked by "unknown activity"

Unknown activity is treated as busy, never as idle. Do not repeatedly
send load commands and do not escalate to `--force` without a reason.
Check `sparky status` for active/waiting reservations and image jobs,
wait for them to drain, then retry.

## "Cannot reach the server"

Check Tailscale first. A gateway restart briefly makes `config
validate` / `status` fail this way — wait for the gateway to report
healthy before treating it as a configuration fault.

## Changes did not take effect

- Edited `models.json` but nothing changed? Restart
  `sparky-controller.service` on Spark01 — the controller does not
  hot-reload the file.
- Edited gateway `config.json`? Restart the gateway, then the
  controller (routing rules are reinstalled after the re-seed). Never
  edit the gateway's SQLite DB directly; it is overwritten on restart.
- Changed a model's placement with `config placement` but the running
  model did not move? By design: placement applies on the next load.

## `spark-auto` silently skips a loaded model

All three layers must agree (see
[Configuration](configuration.md#gateway-config-gateway-dataconfigjson)):
`auto.targets` in `models.json`, the controller-maintained routing
rule, and the gateway key allow-list. A model missing from the
allow-list is rejected at the provider key and `spark-auto` falls back
to the other loaded model without an error. Verify
`auto_routing.ready_models` in `sparky status --json`.

## Gateway / OCR route fails after moving a service

Service placement changes (e.g. OCR to the other Spark) do not
re-point gateway provider URLs or MCP client strings by themselves.
`sparky doctor` detects the drift (route probe + serve-mapping +
MCP string checks). Re-point the provider/MCP client through the
gateway admin API on the gateway host, then re-run `doctor`.

## Still stuck?

Check the controller event log on Spark01
(`<root>/controller/events.jsonl`) and the relevant systemd unit
(`sparky-controller.service`, `sparky-model@<model>.service`, then
the model's own unit). Prefer Sparky commands for any repair; direct
service control bypasses its coordination and ownership records.

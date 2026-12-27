# Examples

Illustrative shapes, not installable deployments. Model IDs, units,
backends, and weight paths must exist on your Sparks before any of
these work.

- [`minimal-profiles.yaml`](minimal-profiles.yaml) — the smallest
  plausible `profiles.yaml`: one profile, one provider per capability.
  Copy it to `<root>/config/profiles.yaml` only after the referenced
  models exist in `models.json`.
- [`minimal-models.json`](minimal-models.json) — the smallest plausible
  `models.json` shape: one LLM with one placement, plus the required
  `nodes` block. Every field that would actually start a container
  (`units`, `backend_url`, `weights`) is a placeholder you must replace
  with a real, verified recipe.
- [`../config.example.json`](../config.example.json) — Mac client file.
- [`../cluster.example.json`](../cluster.example.json) — full reference
  deployment with all model kinds. Documentation IPs, placeholder
  paths; adapt, do not copy blindly.

Validate any real `models.json` with `sparky config validate` before
planning a load. See [Configuration](../docs/configuration.md).

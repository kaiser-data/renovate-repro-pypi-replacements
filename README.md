# Reproduction: PyPI package replacements for Renovate

Minimal reproduction for a renovatebot/renovate PR that adds the first PyPI groups to
`lib/data/replacements.json` (`msgpack-python-to-msgpack`, `tensorflow-gpu-to-tensorflow`).

- `requirements.txt` pins two renamed/discontinued PyPI packages.
- `renovate.json` inlines the exact `packageRules` the PR adds, because the presets are not merged
  yet. Once merged, `config:recommended` (via `replacements:all`) applies them with no inline rules.

Expected: one replacement update per package, version kept:

| Current | Replacement |
|---|---|
| `msgpack-python==0.5.6` | `msgpack==0.5.6` |
| `tensorflow-gpu==2.10.0` | `tensorflow==2.10.0` |

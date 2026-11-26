# Reproduction: PyPI package replacements for Renovate

Minimal reproduction for [renovatebot/renovate PR: add replacements for discontinued PyPI packages](https://github.com/renovatebot/renovate/pulls?q=is%3Apr+pypi+replacements).

`requirements.txt` pins five discontinued PyPI packages. `renovate.json` contains the exact
`packageRules` the PR adds to `lib/data/replacements.json`, inlined because the presets are not
merged yet. Once merged, `config:recommended` (via `replacements:all`) applies them without any
inline rules.

Expected: Renovate proposes one replacement update per package:

| Current | Replacement |
|---|---|
| `docopt==0.6.2` | `docopt-ng==0.6.3` |
| `msgpack-python==0.5.6` | `msgpack==0.5.6` |
| `sklearn==0.0` | `scikit-learn==1.9.1` |
| `tensorflow-gpu==2.10.0` | `tensorflow==2.10.0` |
| `TTS==0.22.0` | `coqui-tts==0.22.1` |

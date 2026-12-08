[![Livive](docs/assets/livive-banner.png)](https://www.livive.net/)

# Snap Cite

Offline grounding reports for explicit Roblox API presence claims. The frozen [concept](concept.md) is preserved. This implementation is **development staging, not freeze qualified**—no curated entity suite, day-01 snapshot, or yellow CI policy has been approved.

See [contract](docs/contract.md), [snapshot inspection](docs/snapshot-candidate.md), [intake guide](docs/intake.md), and the static [staging artifacts](staging/README.md).

## Quickstart

Requires Python 3.13+ and [`uv`](https://docs.astral.sh/uv/):

```sh
uv sync --frozen
uv run pytest -v
```

Build and replay an example citation bundle:

```sh
uv run python scripts/make-example.py
uv run python -m snapcite build --manifest build/manifest.json \
  --touchstone build/touchstone.json --snapshot examples/development-snapshot.json \
  --repo . --out build/citations --trust TOUCHSTONE_HASH_PRINTED_ABOVE --pdf
uv run python -m snapcite replay build/citations/MANIFEST_HASH --trust TOUCHSTONE_HASH_PRINTED_ABOVE
```

> **Note:** `build` and `replay` exit `1` for development evidence (including positive presence results); exit `2` indicates execution failure with no verdict.

-----

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/snap-cite-livive-net)](https://getaiatlas.com/projects/jpeckenpaugh/snap-cite-livive-net)

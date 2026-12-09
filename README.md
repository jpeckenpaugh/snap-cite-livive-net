<p align="center">
  <a href="https://www.livive.net/">
    <img src="docs/assets/livive-banner.png" alt="Livive — interactive portfolio of games, AI/ML, vision, language, and dev tools" width="100%">
  </a>
</p>

# snap-cite-livive-net

Offline, hash-addressed citation reports for explicit Roblox/Luau API presence
claims under agentic authorship. Pin one frozen API snapshot and a versioned
touchstone, then judge `class_exists`, `member_exists`, and `enum_item_exists`
assertions as green, yellow, or red — with inline evidence and deterministic replay.

[![CI](https://github.com/jpeckenpaugh/snap-cite-livive-net/actions/workflows/ci.yml/badge.svg)](https://github.com/jpeckenpaugh/snap-cite-livive-net/actions/workflows/ci.yml)
[![Demo](https://img.shields.io/badge/demo-sc.livive.net-blue.svg)](https://sc.livive.net/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](#license)

**▶ [Inspect the evidence in the browser](https://sc.livive.net/)** — follow one
`Part.Name` claim from Luau source to a pinned snapshot, deterministic verdict,
and self-contained PDF.

<p align="center">
  <a href="https://sc.livive.net/">
    <img src="docs/assets/demos/latest/demo.png" alt="Snap Cite inspection demo: an explicit Part.Name assertion, green verdict, named snapshot records, citation hashes, and offline replay command" width="100%">
  </a>
</p>
<p align="center"><sub>Static browser walkthrough of the committed citation · <a href="https://sc.livive.net/">Open live</a> · <a href="https://www.livive.net/p/snap-cite-livive-net/">Livive project page</a></sub></p>

## What it is

- **Explicit assertions only.** Evaluates `class_exists`, `member_exists`, and
  `enum_item_exists` claims at exact case. Green proves presence — never
  constructibility, accessibility, signatures, writability, or runtime behavior.
- **Frozen provenance chain.** Snapshot and rubric hash into a touchstone;
  touchstone and source bytes hash into a manifest; manifest hashes name the
  citation. Build and replay both require an externally trusted touchstone hash.
- **Three bounded verdicts.** Green means a valid pathway, yellow flags a
  Deprecated or edge-case entity pending a human policy, and red stops a missing
  entity with an exhaustive lookup trace. Development runs always exit `1`.
- **Offline and replayable.** A hash-addressed bundle carries manifest, touchstone,
  schemas, rubric, snapshot, exact source bytes, evidence packet, `report.txt`, and
  an optional PDF. Replay re-verifies every pin and recomputes the packet locally.
- **Staging, not freeze-qualified.** The committed example uses a locally authored
  miniature snapshot. A genuine 3/2/1 entity corpus, approved day-01 snapshot,
  yellow CI policy, independent review, and pilot remain human gates.

## Quick start

Requires Python 3.13+ and [`uv`](https://docs.astral.sh/uv/):

```sh
uv sync --frozen
uv run pytest -v
```

Replay the committed citation offline (expected: green presence, blocked
development gate, exit `1`):

```sh
uv run python -m snapcite replay \
  staging/citations/21c499e5932ab745d3dcdd671ed49eb3fc3b4b1e7113ff06be5bb823605bc815 \
  --trust 1776068965d523ed851dc5feed880a350694853982b15f480fbe422e69396ea8
```

Exit `1` is a development verdict and never passes a merge gate; exit `2` means
execution failure with no verdict.

## Documentation

| Doc | Contents |
| --- | --- |
| [Contract](docs/contract.md) | identity, canonical hashing, source binding, coverage, packet and report guarantees |
| [Intake](docs/intake.md) | genuine-fixture collection, completeness, admission, and 3/2/1 coverage checks |
| [Snapshot candidate](docs/snapshot-candidate.md) | inspected upstream snapshot bytes, structural validation, and selection boundary |
| [Concept](concept.md) | frozen v0.1 thesis, citation contract, verdict taxonomy, and self-validation clause |
| [Staging bundle](staging/README.md) | committed citation artifacts, review anchor, and replay instructions |

## Project layout

```
snapcite/   engine, CLI, and genuine-fixture intake
tests/      unittest suites for the engine and intake
schemas/    manifest, touchstone, rubric, and intake-record JSON schemas
examples/   authored development snapshot, Luau source, and intake template
staging/    committed hash-addressed citation bundle
scripts/    make-example.py build-input generator
docs/       contract, intake, and snapshot-candidate documentation
index.html  static browser inspection demo (sc.livive.net)
config/     default TOML configuration
docker/     pinned Python 3.13 container image
```

## License

MIT — see [LICENSE](LICENSE).

-----

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/snap-cite-livive-net)](https://getaiatlas.com/projects/jpeckenpaugh/snap-cite-livive-net)

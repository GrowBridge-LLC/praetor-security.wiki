| Path | Role |
|---|---|
| `scripts/praetor.py` | CLI entry point, engine orchestration |
| `scripts/engine_*.py` | the four engines: `secrets`, `aisec`, `sast`, `sca` |
| `scripts/interpret.py` | dedup, rank, false-positive filtering |
| `scripts/report.py` | text and JSON report rendering |
| `rules/` | bundled offline Semgrep rules |
| `rust/` | an in-progress second implementation (see Architecture) |
| `references/` | architecture, limits, and design-decision documentation |
| `tests/` | the test suite, plus the project's own pre-commit gate |


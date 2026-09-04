| Path | Role |
|---|---|
| `scripts/praetor.py` | CLI entry point, engine orchestration, suppression wiring |
| `scripts/engine_*.py` | the five engines: `secrets`, `aisec`, `sast`, `sca`, `model` |
| `scripts/interpret.py` | dedup, rank, false-positive filtering |
| `scripts/chains.py` | attack-chain correlation (add-only) |
| `scripts/capability.py` | the agent capability profile (add-only) |
| `scripts/lexctx.py` | lexical context: comment / docstring / code |
| `scripts/taint.py` | reachability: does a string reach a dangerous sink? |
| `scripts/report.py` | text and JSON report rendering |
| `rules/` | bundled offline Semgrep rules |
| `rust/` | an in-progress second implementation (see Architecture) |
| `references/` | architecture, limits, design decisions, the self-scan baseline, the test corpus |
| `tests/` | the test suite, plus the project's own pre-commit gate |

## The gate

`bash tests/precommit.sh` is the gate, not a convenience wrapper. It exits non-zero on any failure and
names the one that failed.

**Read its exit code, never its printed output.** A session once chained the gate into `grep -E '...|FAIL'`
and committed over a red gate, because `grep` exited 0 for *finding the word* `FAIL` — so the harder the
gate failed, the more reliably the commit proceeded.

PRAETOR's own code has no required third-party dependencies. The `secrets`, `aisec` and `model` engines
are pure standard library -- `model` uses `pickletools`, which ships with Python and disassembles without
loading. Optional external tools improve coverage:

- **Semgrep** (for the `sast` engine) — install via `pipx install semgrep` or `pip install semgrep`.
- **osv-scanner** (preferred backend for `sca`) — a static, language-agnostic lockfile reader.
- **pip-audit** / **npm audit** — fallback `sca` backends when their respective ecosystem tooling is
  already present.

Every optional tool integration is invoked in a mode that reads and queries only — see
[Security and Limits](Security-and-Limits) for the precise boundary each one respects.


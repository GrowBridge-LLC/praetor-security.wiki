PRAETOR is a small orchestrator around four engines plus an interpretation layer.

```
                 +------------------ praetor.py (CLI) ------------------+
                 |  walk_files() enumerates scannable text files once   |
                 +------------------------------------------------------+
                       |            |             |            |
                   engine_       engine_       engine_      engine_
                   secrets       aisec         sast         sca
                  (built-in)   (built-in)   (Semgrep)   (osv/pip/npm)
                       \            \             /            /
                        \            \           /            /
                         +----------- interpret.py -----------+
                         |  dedup -> rank -> FP-filter        |
                         +------------------------------------+
                                        |
                                   report.py
                                (text + JSON)
```

### Design principles

1. **Static only.** No engine executes, imports, installs, or evaluates the target.
2. **Dependency-light and auditable.** The orchestrator and the two built-in engines (`secrets`, `aisec`)
   are pure Python standard library — no third-party dependency tree to audit or trust.
3. **Graceful degradation over hard requirements.** Missing external tools (Semgrep, osv-scanner) never
   silently abort a scan; the affected engine reports itself unavailable, visibly, and the exit code
   reflects that a scan was not fully measured.
4. **Honest triage.** Likely false positives are surfaced with a stated reason, never silently deleted. A
   clean result is reported as "nothing matched," never as "safe."

### What each engine actually does

- **secrets** combines anchored provider patterns (high confidence — the credential format is specific)
  with a generic entropy-based detector (lower confidence, tuned to avoid drowning results in noise). It
  also unwraps base64-encoded blobs and re-checks the decoded content. Every matched secret is redacted
  before it leaves the engine — a report can never leak a live credential.
- **aisec** covers five detector families mapped to the OWASP Top 10 for LLM Applications: prompt
  injection, hidden/invisible content (zero-width Unicode, bidirectional text tricks, instruction-bearing
  HTML comments), data-exfiltration patterns, dangerous automation hooks, and safety-bypass instructions.
- **sast** wraps Semgrep. It runs a bundled offline ruleset plus, by default, Semgrep's curated public
  rule packs when network access is available. Results are normalized into PRAETOR's own finding format.
- **sca** checks declared dependencies against known-vulnerability databases, preferring a purely static
  lockfile reader and falling back to language-specific tools only when needed — each invoked in a mode
  that reads and queries, and never builds or executes the target's dependency-resolution code.

### The layer that makes it coherent

Findings from all four engines pass through one shared pipeline before reaching the report:

- **Dedup** merges findings that describe the same underlying issue (e.g. the same leaked token flagged
  by two engines) while keeping genuinely distinct issues (e.g. two different vulnerable packages)
  separate.
- **Rank** orders by severity, then confidence, then engine, then location. Agreement across multiple
  engines on the same issue raises confidence.
- **False-positive filtering** moves likely-noise findings into a separate, visible bucket with a stated
  reason — never a silent deletion.

### A second implementation

A Rust port of PRAETOR's engines exists in progress under `rust/` in the repository. Python remains the
only implementation you can actually run today. See [Decision History](Decision-History) for why,
and [Security and Limits](Security-and-Limits) for why a second implementation is itself treated as
a risk to manage, not just a feature to ship.


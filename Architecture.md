PRAETOR is a small orchestrator around five engines plus an interpretation layer.

```
        +--------------------- praetor.py (CLI) ---------------------+
        |  walk_files() enumerates scannable text files once, and    |
        |  separately -- mode="model" -- model-shaped binary files   |
        +------------------------------------------------------------+
             |          |          |          |            |
         engine_    engine_    engine_    engine_      engine_
         secrets    aisec      sast       sca          model
        (built-in) (built-in) (Semgrep) (osv/pip/npm) (built-in)
             \          \         |         /            /
              +--------------- interpret.py -------------+
              |  dedup -> rank -> FP-filter              |
              |  then, ADD-ONLY: chains + capability     |
              +------------------------------------------+
                                  |
                             report.py
                          (text + JSON)
```

### Design principles

1. **Static only.** No engine executes, imports, installs, or evaluates the target.
2. **Dependency-light and auditable.** The orchestrator and the three built-in engines (`secrets`,
   `aisec`, `model`) are pure Python standard library — no third-party dependency tree to audit or trust.
3. **Graceful degradation over hard requirements.** Missing external tools never silently abort a scan;
   the affected engine reports itself unavailable, visibly, and the exit code reflects that the scan was
   not fully measured.
4. **Honest triage.** Likely false positives are surfaced with a stated reason, never silently deleted. A
   clean result is reported as "nothing matched," never as "safe."
5. **Every cap discloses itself.** A cap the operator can see is a decision; a cap nobody records is a
   blind spot. See [Security and Limits](Security-and-Limits).

### What each engine actually does

- **secrets** combines anchored provider patterns (high confidence — the credential format is specific)
  with a generic keyword-and-entropy detector (lower confidence, tuned to avoid drowning the report in
  noise). It also unwraps base64 blobs and re-checks the decoded content against the *same provider
  table*, so a provider added tomorrow is covered in wrapped form on the same commit. Every matched secret
  is redacted before it leaves the engine.
- **aisec** covers six detector families mapped to the OWASP Top 10 for LLM Applications: prompt
  injection, hidden/invisible content, data exfiltration, dangerous automation hooks, safety-bypass
  instructions, and encoded payloads decoded one level and rescanned.
- **sast** wraps Semgrep, running a bundled offline ruleset plus, by default, curated public rule packs
  when the network is reachable.
- **sca** checks declared dependencies against known-vulnerability databases, preferring a purely static
  lockfile reader and invoking language-specific tools only in modes that never build or execute the
  target.
- **model** disassembles pickle opcodes without loading them. See [Model Scanning](Model-Scanning).

### Three walks, not one, and why

- The **text walk** prunes the usual noise directories. It feeds `sast`-adjacent enumeration and `aisec`.
- The **wide secrets walk** prunes only `.git`, `.hg` and `.svn`. A credential committed in `vendor/` is
  disclosed exactly as much as one at the root, and `DEFAULT_SKIP_DIRS` is an *attacker-controlled scope
  boundary* — the scanned tree chooses its own directory names.
- The **agent-config walk** applies the same wide skip list but admits files **by name** before any file
  is opened, so `aisec` reaches a hostile `.cursor/hooks.json` or `package.json` inside `node_modules/`
  without paying to open every vendored file. `.git/hooks/` is walked deliberately: it is the one place
  inside `.git` that git executes.

### The layer that makes it coherent

Findings from every engine pass through one shared pipeline before reaching the report:

- **Dedup** merges findings describing the same underlying issue while keeping genuinely distinct ones
  separate.
- **Rank** orders by severity, then confidence, then engine, then location. Cross-engine agreement raises
  confidence.
- **False-positive filtering** moves likely noise into a separate, visible bucket with a stated reason.
- **Chains and the capability profile** run last, over the active set only, and can **only add** a
  section. See [Attack Chains and the Capability Profile](Attack-Chains-and-Capability-Profile).

### Suppression is scoped, and the scope is the safety

Lexical context can suppress a finding only for what it can honestly speak to: whether something **runs**.
A behavioural pattern in a comment is inert. An **instruction** in a comment is not — an injection does
not need to execute, it needs to be read, and an agent reading a `.py` file reads its comments. Secrets
are excluded from these passes entirely, because a credential is disclosed by *existing*.

That is one rule in three forms, and it is worth more than any of them: **a mechanism's safety is almost
never a property of the mechanism. It is a scope decision made next to it.**

### A second implementation

A Rust port of PRAETOR's engines is in progress under `rust/`. Python remains the only implementation you
can actually run today. See [Decision History](Decision-History) for why, and
[Security and Limits](Security-and-Limits) for why a second implementation is treated as a risk to manage
rather than a feature to ship.

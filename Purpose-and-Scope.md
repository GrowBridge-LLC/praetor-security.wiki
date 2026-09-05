## What PRAETOR is

PRAETOR runs five independent analysis engines over a target directory or file, then merges, ranks, and
de-duplicates their output into one report:

- **secrets** — finds likely credentials and API keys in text.
- **aisec** — finds AI/agent-security issues: prompt injection, hidden/invisible-Unicode content, data
  exfiltration patterns, dangerous automation hooks, safety-bypass instructions, and encoded payloads.
- **sast** — static application security testing, via Semgrep (OWASP Top 10, injection, auth issues, many
  languages).
- **sca** — software composition analysis: known vulnerabilities in declared dependencies.
- **model** — serialized-model scanning: pickle opcodes disassembled, never loaded. See
  [Model Scanning](Model-Scanning).

It then answers two questions no findings list answers on its own:

- **Do any of these findings COMPOSE?** — [attack chains](Attack-Chains-and-Capability-Profile).
- **If I open this repository in an agent right now, what have I authorised?** — the
  [capability profile](Attack-Chains-and-Capability-Profile).

## What PRAETOR is not

- **Not a guarantee of security.** A clean scan means "nothing matched these rules," never "this code is
  safe." See [Security and Limits](Security-and-Limits) in full before trusting a result.
- **Not a replacement for human review, penetration testing, or a threat model.** It is a fast, repeatable
  first pass.
- **Not something that runs your code.** Static analysis only, by design — see the invariant below.
- **Not a service.** Nothing phones home. Every engine runs locally, and no scan data leaves the machine.

## What PRAETOR competes on

Not coverage. On the public `MaliciousSkillBench` held-out split, the largest
incumbent scanner ships 71 detection patterns and scores **0% malicious recall**;
another scores 25.3% recall at a **49.9% benign false-positive rate**. Adding
patterns is not what is missing from this field.

PRAETOR competes on **accuracy and honesty about coverage**: every suppression
carries a written reason, every cap discloses itself, and a clean scan is
reported as `NO FINDING`, never `SAFE`.

⚠️ PRAETOR's own accuracy has **not yet been measured on a public corpus**. That
is stated here rather than left implied, and fixing it is the highest-value item
in `references/PLAN-TO-V1.md`.

## Who it's for

Anyone who needs to vet code they did not write and do not yet trust — a downloaded package, a
contributor's PR, a plugin, an agent-generated skill, a model checkpoint — before running it or granting
it access to anything.

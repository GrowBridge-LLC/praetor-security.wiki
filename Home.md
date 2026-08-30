# PRAETOR

Multi-engine **static** security analysis. It reads code; it never runs it.

> **PRAETOR NEVER EXECUTES, IMPORTS, INSTALLS OR BUILDS THE CODE IT SCANS.**
> That is the invariant everything else is subordinate to, and it is asserted
> behaviourally by a test, not by a comment.

## What it looks for

Four engines, fused into one deduplicated and ranked report.

| engine | finds |
|---|---|
| **SAST** | injection, auth flaws, and the OWASP Top 10 across many languages |
| **secrets** | provider key patterns, high-entropy strings, base64-wrapped values |
| **SCA** | dependencies with known advisories, read from lockfiles |
| **aisec** | prompt-injection payloads, invisible-Unicode and Trojan-Source smuggling, data-exfiltration patterns, dangerous auto-run hooks |

That last engine is the one with no equivalent elsewhere. It exists because
agent-facing files — instructions, hooks, settings — are code that an agent
executes, and nothing else was reading them that way.

## Getting started

```bash
git clone <this repository>
python scripts/praetor.py /path/to/repo
```

⚠️ **Obtain it with `git clone`, never a directory copy.** The self-test corpus
holds deliberately fake credentials and is gitignored for that reason. A clone
never sees it; a copy of someone's working tree does, and inherits fixtures
indistinguishable from a real leak.

Machine-readable output, for CI or another tool:

```bash
python scripts/praetor.py /path/to/repo --format json --out ./reports --fail-on HIGH
```

Exit codes are the contract: **0** nothing at or above the threshold, **1**
findings at or above it, **2** usage or internal error, **3** the scan did not
complete safely enough to pass.

## How to read a result

- **A clean scan is `NO FINDING`, never `SAFE`.** The more a tool checks, the
  more a green result feels like proof. It is not one.
- **Every finding is a lead to verify**, not a verdict.
- **Suppressed findings are visible**, in a separate bucket, each carrying the
  reason it was suppressed. A filtered finding is auditable, never silently
  dropped.
- **Secrets are never suppressed by context or reachability.** A behavioural
  pattern inside a comment is inert, because a comment cannot execute. A
  credential inside a comment is still disclosed — the leak is the writing down,
  and nothing has to run.

## Honest limits

- **Static only.** No runtime, logic, or business-authorization flaws.
- **Coverage equals the active ruleset and the advisory databases.** Both are
  finite. Absence of a finding is not absence of a vulnerability.
- **Secret detection trades recall for precision.** Novel formats and clever
  obfuscation are missed.
- **The AI-security engine is pattern-based.** It raises the cost of an attack
  rather than closing it.

## Reports carry their own provenance

Every JSON report records when the scan ran, what it scanned, and which version
produced it. A consumer can tell a fresh report from a stale one without
trusting the filesystem — check the report's own timestamp against when you
started the scan, and its target against what you asked for.

That advice exists because a consumer once judged a two-day-old report as
current. The information it needed was already in the artifact, unread.

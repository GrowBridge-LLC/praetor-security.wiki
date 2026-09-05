The honest status page. Updated 2026-09-05.

## Percentage complete, three ways, and they disagree on purpose

| Measured against | Complete | What is missing |
|---|---|---|
| **Roadmap items that WORK** | **40%** (4 of 10) | 2 shipped inert, 4 unbuilt |
| **The v1 bar** — install in under a minute, point at a repo, get an actionable result | **~85%** | one PyPI registration |
| **Competitive accuracy** | **unknown, and that is the finding** | nobody has measured PRAETOR on a public corpus |

The three disagree because the checklist counts Rust-port items its own text says
do not change what PRAETOR can detect. The third row is the honest one: *we do not
know how good PRAETOR is*, because nothing has measured it against anything but
itself. Fixing that is the plan's differentiating item.

## Ships and works

Five engines — `secrets`, `aisec`, `sast`, `sca`, `model`. Dedup, ranking and
cross-engine corroboration. Four narrowly-scoped suppression passes that each
fail safe and each record a written reason. Attack-chain correlation. The agent
capability profile. JSON `schema_version` 4.2 with a cross-scan `fingerprint`.
Scan provenance read without ever invoking git. 583 tests behind a 14-check gate.

## Ships but is INERT

| | Why |
|---|---|
| GitHub Action | installed `praetor-security` from PyPI, which **404s**. Repaired to install from the repository, so it works today; the PyPI path still needs a release. |
| pre-commit hook | a consumer must reference an immutable `rev:`. `git tag` is empty. |

🔴 **Both were marked done on a previous day because the FILE EXISTED, not
because anything ran.** That is this project's own "identified is not enforced"
lesson turned back on its own shipping surface. The roadmap now has a third
checkbox state: `[x]` works, verified by running it · `[~]` shipped but inert ·
`[ ]` not built.

## Blocked on the owner, not on engineering

**Registering the PyPI pending publisher for `praetor-security`.** It needs an
account login. It is hours of work and it unblocks three dead channels at once.
`praetor` on PyPI already belongs to an unrelated project, so the name is a live
risk until claimed.

## What the competitive research changed

PRAETOR is not a first mover. NVIDIA's SkillSpector (16k stars), Snyk's
agent-scan (3k) and Cisco's skill-scanner (2.5k) all occupy this niche.

But on the public `MaliciousSkillBench` held-out split, the incumbents' own
published numbers are: SkillSpector **0% malicious recall**; Cisco 2.5%;
SkillFortify 25.3% recall at **49.9% benign false-positive rate**. An independent
audit measured Cisco's MCP scanner at roughly **78% false positives**. Snyk
publishes no accuracy numbers at all.

⇒ **Coverage is a losing axis** and PRAETOR should stop competing on it —
SkillSpector ships 71 patterns and still scores 0% recall. **Accuracy is the open
axis**, and it is what PRAETOR's whole design already aims at.

## Known gaps, named

- **Cross-file analysis.** Every built-in engine is per-file. A payload spread
  across a long call chain is invisible. The *suppression bypass* half is closed —
  a payload split across two files is no longer called "provably inert" — but the
  detection half is staged work.
- **No published accuracy measurement.** See the third row above.
- **The documentation tax.** Writing about a rule can trip that rule. Partly
  relieved by the prohibition pass; the real fix is command-position analysis.
- **One decode level.** A doubly-encoded payload is not found, deliberately.

## Where the detail lives

`references/PLAN-TO-V1.md` — the full plan, sized and ordered.
`references/CAPABILITIES.md` — everything PRAETOR does, with the command to
re-derive every number in it.
`references/ROADMAP-V1.md` — the checklist and its three states.

## The one rule

**A clean scan means "nothing matched these rules," never "this code is safe."** Absence of a finding is
not evidence of absence of a vulnerability. Treat every finding as a lead to verify, and every clean
result as an incomplete negative.

## The invariant PRAETOR is built around

**PRAETOR never executes, imports, installs, or builds the code it scans.** Every engine, and every
optional external tool it invokes, is run in a mode that reads and analyzes statically. Where an external
tool's normal mode of operation would build or execute target code, PRAETOR disables that behavior
explicitly rather than relying on it not happening.

## What PRAETOR cannot do

- **Static analysis only.** It cannot find runtime-only bugs, logic errors, broken authorization checks,
  race conditions, or anything that only manifests during execution.
- **No whole-program taint tracking** in the built-in engines — they work file- and line-locally. Semgrep
  adds intra-file data-flow for its own rules, but full cross-file taint analysis is out of scope.
- **Coverage equals the active ruleset.** A vulnerability class with no matching rule is invisible to that
  engine, by definition.
- **Secret and dependency databases are never exhaustive.** New or rotated credential formats, and
  zero-day vulnerabilities, can be missed.
- **Pattern-based detection can be evaded** by a sufficiently determined adversary rephrasing an attack to
  avoid the patterns. PRAETOR raises the cost of an attack; it does not close the class.

## False positives and false negatives

False positives are surfaced in a separate, visible bucket with a stated reason — never silently deleted;
you are expected to judge them. False negatives are, by nature, invisible — do not infer their absence
from a clean report. Combine PRAETOR with code review, testing, and defense in depth.

## A second implementation is itself a risk

An in-progress Rust port exists alongside the Python implementation. Two implementations that quietly
disagree is a real, historically-demonstrated failure mode for a tool like this — a detector reimplemented
with a subtly different notion of a basic primitive (like "what counts as one line of text") can produce a
finding in one implementation and silence in the other, with both test suites staying green. PRAETOR
addresses this with committed, differential test expectations that both implementations must reproduce
exactly — not merely "both suites pass" — though this bounds divergence rather than eliminating it.


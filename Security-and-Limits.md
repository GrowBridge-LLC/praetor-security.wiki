## The one rule

**A clean scan means "nothing matched these rules," never "this code is safe."** Absence of a finding is
not evidence of absence of a vulnerability. Treat every finding as a lead to verify, and every clean
result as an incomplete negative.

## The invariant PRAETOR is built around

**PRAETOR never executes, imports, installs, or builds the code it scans.** Every engine, and every
optional external tool it invokes, runs in a mode that reads and analyses statically. Where an external
tool's normal mode would build or execute target code, PRAETOR disables that behaviour explicitly rather
than relying on it not happening.

## Every coverage cap discloses itself

This is a design rule, and it exists because the one cap that did *not* disclose became a clean scan over
a live-shaped credential. Padding a source file past the size limit hid it entirely, and one remaining
small file kept the whole-tree floor quiet, so the report read as complete and fully measured.

| Cap | What it drops | How it discloses |
|---|---|---|
| `--max-file-size` | the whole file, every engine | a `file-too-large-skipped` finding + a JSON count |
| binary content sniff | the whole file | a `binary-file-skipped` finding + a JSON count |
| unreadable / unstattable | the whole file | a `unstattable-file-skipped` finding + a JSON count |
| long-line cap | the *unanchored* secrets passes only — provider and connection-string rules still read the whole line | a `secrets-long-line-skip` finding naming which passes ran |
| decode depth 1 | anything encoded more than once | stated here; no per-file finding |
| skip lists, `--exclude` | matching paths | `meta.scope.skipped_dirs`, `excluded_by_pattern` |

These are reported at INFO in the `COVERAGE` category and do **not** gate. A repository with a large asset
has done nothing wrong, and a cap that failed builds would be switched off — which is worse than one that
reports. Gating on reduced coverage is the operator's decision; `--fail-on INFO` and `--allow-degraded`
exist for it.

## What PRAETOR cannot do

- **Static analysis only.** It cannot find runtime-only bugs, logic errors, broken authorization checks,
  race conditions, or anything that only manifests during execution.
- **No whole-program taint tracking** in the built-in engines — they work file- and line-locally. Semgrep
  adds intra-file data flow for its own rules; full cross-file taint analysis is out of scope.
- **Coverage equals the active ruleset.** A vulnerability class with no matching rule is invisible to that
  engine, by definition.
- **Secret and dependency databases are never exhaustive.** New or rotated credential formats, and
  zero-day vulnerabilities, can be missed.
- **Pattern-based detection can be evaded** by a determined adversary rephrasing an attack. PRAETOR raises
  the cost of an attack; it does not close the class.

## Named gaps, so nobody has to discover them

- **Encoded payloads are decoded ONE level.** A payload wrapped twice is not found. That is a bound, not
  an oversight: following attacker-chosen nesting to an attacker-chosen depth is how a scanner is made to
  spend unbounded time on one file. Substitution ciphers are not attempted at all.
- **Agent configs inside skipped directories are reached BY NAME.** A hostile `.cursor/hooks.json`,
  `.cursorrules`, `CLAUDE.md` or `package.json` under `vendor/` or `node_modules/` is found. A vendor
  spelling absent from those lists is not. The **prose** rules deliberately do not run over vendored trees
  at all — running them over every vendored README is cost and noise, not signal.
- **An MCP manifest is also detected by content** (`"mcpServers"` anywhere in the text), and a predicate
  applied before a file is opened cannot see content. A content-detected manifest under a skipped
  directory, with a name outside every list, remains invisible.
- **`executes_on_load` covers one category plus a hand-kept rule list.** A future rule describing
  install-time or load-time execution must be added by hand. Nothing enforces that.
- **Every attack chain has exactly two links.** See
  [Attack Chains and the Capability Profile](Attack-Chains-and-Capability-Profile).

## False positives and false negatives

False positives are surfaced in a separate, visible bucket with a stated reason — never silently deleted;
you are expected to judge them. False negatives are, by nature, invisible — do not infer their absence
from a clean report.

Report the "needs review" count alongside the false-positive count, always. If false positives fall while
needs-review rises, suppression has started eating real findings, and the false-positive count alone would
look like a triumph at exactly that moment.

## A second implementation is itself a risk

An in-progress Rust port exists alongside Python. Two implementations that quietly disagree is a real,
historically demonstrated failure mode for a tool like this — a detector reimplemented with a subtly
different notion of a basic primitive (like "what counts as one line of text") can produce a finding in
one implementation and silence in the other, with both test suites staying green. PRAETOR addresses this
with committed differential expectations both implementations must reproduce exactly — not merely "both
suites pass." That bounds divergence rather than eliminating it: the comparison keys on location, so it
cannot detect description drift, and a finite corpus cannot cover every input shape.

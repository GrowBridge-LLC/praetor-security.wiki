How to consume PRAETOR's output from a dashboard, a CI gate, or a triage store.

Run it with `--format json`. Everything below is in that document, under
`schema_version` **4.2**.

## Pick the right identity field, or you will rebuild

This is the mistake that costs a rewrite, so it is first.

| Field | The question it answers | Includes the line? |
|---|---|---|
| **`fingerprint`** | is this the same finding as one in a **previous scan**? | **no**, deliberately |
| `dedup_key` | are these the same finding **within this scan**? | **yes**, deliberately |

**Key anything historical on `fingerprint`.** Trend lines, "new since last scan",
a triage note that must stay attached to its finding, a CI job that gates only on
newly-introduced findings.

🔴 **Do not key on `dedup_key`, and do not key on `file:line`.** Both move when a
finding moves. Measured: the identical credential at line 1, then at line 3 after
two lines were added above it, produced two different `dedup_key` values. A
dashboard keyed on that reports a wall of false "new findings" on any commit that
adds an import.

`fingerprint` is built from `(rule_id, file, normalised snippet)`. It ignores
severity and confidence on purpose, so a rule re-rating does not orphan an
existing triage record — the issue did not change, the tool's opinion of it did.

⚠️ **Two identical lines in one file share a fingerprint.** Without a line there
is nothing to tell them apart. Group and count. SARIF's `partialFingerprints` has
the same property for the same reason.

⚠️ The snippet is redacted before the fingerprint is computed, so a fingerprint
can be stored and transmitted without carrying a credential.

## Never trust the exit code alone

| Code | Meaning |
|---|---|
| `0` | no active findings at or above `--fail-on` |
| `1` | findings at or above it |
| `2` | usage or internal error |
| `3` | **the scan was not measured enough to pass** |

🔴 **A consumer reading only the exit code cannot tell "clean" from "half the
engines never ran."** Read `meta.engines[<name>].status` for every engine you
depend on. Only **`ok`** means that engine's zero means something. The other
words — `not-applicable`, `disabled`, `unavailable`, `error`, `partial-parse` —
are all different, and an unrecognised one must be treated as a blind spot, never
as a pass.

## What the walker refused

`meta.scope` carries every reason a file was not read: `skipped_dirs`,
`skipped_code_files`, `excluded_by_pattern`, `oversize_files`, `binary_files`,
`unstattable_files`, each with a bounded example list.

Surface these. A scan that read almost nothing looks identical to a clean one if
you only render findings.

⚠️ The counts are **refusals across overlapping walks**, not distinct files. One
file refused by two walks counts twice. Over-counting what was *not* read errs
toward disclosure.

## Provenance — which commit this was

`meta.provenance` carries `commit`, `branch`, `repo` and **`provenance_source`**.

🔴 **Read `provenance_source`.** `caller` means the value came from `--repo` /
`--commit`, i.e. from CI's own environment. `target-git-files` means PRAETOR read
it out of the scanned tree, which the target controls. A consumer that treats
those alike has silently lost the distinction.

PRAETOR reads `.git/HEAD` as text and **never invokes git**, because git would
evaluate the target's own config, which can name external commands.

`meta.duration_seconds` is there for cost and performance tracking.

## The two interpretation sections

**`chains`** — findings that compose. Always present; empty is not "safe".
🔴 **Render the `basis` field next to the severity.** `same-file` means the links
share one file, which is real evidence. `same-tree` means only that both appeared
somewhere in the scan, which in a large repository is close to certain — those are
capped at MEDIUM and are a prompt to look, not an escalation.

**`capability_profile`** — six dimensions of what opening the repository would
authorise. Each has `status` (`present` / `none` — **never** `safe`),
`worst_severity`, and evidence counts split into production and test/example.

⚠️ `none` means *no rule matched*, exactly as an empty findings list does. Do not
render it as a green tick.

## Rendering rules the product should inherit

1. **Never write "safe" or "secure" about a scan result.** PRAETOR's own
   vocabulary refuses to; marketing copy that promises what the tool declines to
   claim undoes the thing it is trusted for. "Nothing matched these rules" is the
   honest phrasing and is more credible to security buyers.
2. **Show the filtered bucket and its `filter_reason`.** Suppression without a
   visible rationale is not triage.
3. **Show coverage notes with the findings**, not in a collapsed panel. They are
   the difference between "clean" and "did not look".

## Not yet available

**SARIF output.** Planned, and the hard half is already done — `fingerprint` is
exactly what `partialFingerprints` needs. Until then, JSON is the contract.

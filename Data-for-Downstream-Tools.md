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

## SARIF 2.1.0

`--format sarif`, and `--out` writes `praetor-report.sarif` alongside the others.
Reaches GitHub code scanning, GitLab, SonarQube, Azure DevOps and DefectDojo.

Three things carried through the translation that most converters lose:

* **A suppressed finding is emitted, marked suppressed, with its justification.**
  Dropping it would make the filtered bucket invisible to every consumer, and
  auditable suppression is the whole point of that bucket.
* **`executionSuccessful` is not "no findings"** — it says the tool ran
  correctly. It reports `false` when any engine was blind **and** when the scan
  read nothing at all.
* **`partialFingerprints`** on every result. Without it GitHub opens duplicate
  alerts on every scan, which makes a scanner unusable in a pull-request loop.
* **Coverage notes appear twice**, as results and as
  `invocations[].toolExecutionNotifications`. See below for why.

No `fixes` are emitted. PRAETOR's `fix` is human guidance, not a patch, and
rendering advice into a field consumers may APPLY would be an overclaim.

### The false clean this field was already wrong about

🔴 The first version of the SARIF writer asked only whether each engine reported
a healthy status. It never asked whether anything had been read. Measured on an
empty directory scanned with four engines:

    SARIF    executionSuccessful: true,  results: 0
    PRAETOR  rc=3, "NOTHING WAS EXAMINED -- 0 files were opened"

Every engine was individually fine and none of them looked at anything. **A
consumer reading `true` with zero results treats that as an authoritative clean
bill, and GitHub may close existing alerts as fixed on exactly that signal.**

⇒ Both questions are now answered, and the whole-scan half is read from the same
measurement the exit code uses. A second consumer deriving its own answer to a
safety question is how those two came to disagree.

### Why a coverage note is emitted twice

A coverage note is a whole-scan fact, so it carries `file="."` — a directory. A
consumer that requires a result to resolve to a real file may drop it, deleting
precisely the finding that says the scan was incomplete. `toolExecutionNotifications`
is SARIF's own channel for "the tool could not process this" and needs no
location. **Both, never instead:** a notification is not an alert in most
consumers, so emitting only there would hide the note from the alert list.

### Uploading it from the GitHub Action

```yaml
- uses: GrowBridge-LLC/praetor-security@<tag>
  id: praetor
  with: {format: sarif}
- uses: github/codeql-action/upload-sarif@v3
  if: always()
  with: {sarif_file: '${{ steps.praetor.outputs.report-sarif }}'}
```

⚠️ **`if: always()` is not optional.** The action exits with PRAETOR's own code,
so a run that *found* something fails the step — and a plain upload is then
skipped, losing exactly the results worth uploading. A user meets this on their
first real finding, which is the worst moment to discover it.

### What is deliberately kept out of the file

A SARIF file is uploaded to a third party, so everything in it is published.
Three routes were carrying more than they should and are now closed: the **host
path and operating-system account name** (via `meta.engines[].detail`, which is
built from tool output and exception text), a **credential written as a file
name**, and a **token inside a `--repo` clone URL** — the
`https://x-access-token:<token>@github.com/...` shape that CI hands over as a
matter of course.

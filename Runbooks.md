## Run your first scan

```bash
python scripts/praetor.py /path/to/target
```

Read the printed "Engine status" block before trusting the finding count — an engine that could not run
(a missing tool, a broken install) is reported there explicitly, and a zero-finding result from an engine
that did not run is not evidence of a clean target.

## Use PRAETOR as a CI gate

```bash
python scripts/praetor.py /path/to/target --fail-on HIGH --format json --out ./praetor-out
```

Check the process exit code, not the printed text. A scan that could not be fully measured (a broken
external tool, an empty target) exits with a distinct code from both "clean" and "findings found" — do
not treat a non-zero exit as automatically meaning "vulnerabilities present" without checking which case
it is.

**Without `--fail-on`, a blind engine still exits `0`.** That mode is a deliberate report-only carve-out,
not a bug — but it means exit code alone cannot tell "clean" from "half the engines never ran." If your
CI step reads the JSON report at all, check `meta.engines[<name>].status` for each engine you depend on;
only `ok` means it actually ran.

## Vet an untrusted target before running anything in it

```bash
python scripts/praetor.py /path/to/untrusted-thing --engines aisec,secrets
```

This uses only the two dependency-free, pure-Python engines — no external tool is invoked, and nothing
in the target is executed to produce this result.

## Run fully offline

```bash
python scripts/praetor.py /path/to/target --no-registry --engines sast,secrets,aisec
```

No network access is used. Coverage is reduced to the bundled rule set rather than the full public
registry.

## Check a report isn't stale before trusting it

Every JSON report records when the scan ran, what it scanned, and which PRAETOR version produced it.
Before acting on a report — especially one someone else handed you, or one read back from a CI
artifact — check its own timestamp and target against what you expected, rather than trusting that the
file on disk is necessarily fresh. A report that looks current can be a leftover from an earlier run
that a later step never overwrote.

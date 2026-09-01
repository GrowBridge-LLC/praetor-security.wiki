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


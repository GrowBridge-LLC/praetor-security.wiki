## Install

PRAETOR is not on a package index — install from source:

```bash
git clone https://github.com/GrowBridge-LLC/praetor-security
cd praetor-security
pip install .          # provides the `praetor` command
praetor --version
```

Or run it directly from a clone with no install step at all:

```bash
python scripts/praetor.py <target>
```

PRAETOR has no required runtime dependencies. The `secrets`, `aisec` and `model` engines work
immediately with a plain Python install; the `sast` and `sca` engines shell out to external tools only if
you install them, and report themselves unavailable — visibly — rather than silently returning zero
findings if you have not.

## Usage

```bash
# Full scan, human-readable report
python scripts/praetor.py /path/to/target

# JSON output, for another tool to consume
python scripts/praetor.py /path/to/target --format json --out ./praetor-out

# Vet an untrusted target with only the built-in, dependency-free engines
python scripts/praetor.py /path/to/target --engines aisec,secrets,model

# Scan a downloaded model checkpoint before loading it
python scripts/praetor.py /path/to/checkpoints --engines model

# Fully offline (bundled rules only, no network calls)
python scripts/praetor.py /path/to/target --no-registry --engines sast,secrets,aisec

# Gate: exit non-zero if anything HIGH or worse is found
python scripts/praetor.py /path/to/target --fail-on HIGH --format json
```

Read the exit code, not just the printed text — PRAETOR's exit codes distinguish "clean," "findings
present," "usage error," and "the scan did not complete safely enough to trust." See
[Runbooks](Runbooks) for reading a report correctly.


## What to read in the report, in order

1. **Engine status.** A zero from an engine that did not run is not evidence of anything.
2. **The agent capability profile.** Three sentences telling you what opening this repository would
   authorise. It reads `present` or `none` — never `safe`.
3. **Attack chains.** Findings that compose. Read the `basis` line before the severity: `same-file` is
   evidence, `same-tree` is a prompt to look.
4. **The findings themselves**, then the filtered bucket and its stated reasons.
5. **The coverage notes.** Anything PRAETOR did not read says so. Their absence from the list above is
   not evidence those files are clean.

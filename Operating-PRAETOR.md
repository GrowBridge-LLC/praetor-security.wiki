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

PRAETOR has no required runtime dependencies. The `secrets` and `aisec` engines work immediately with a
plain Python install; the `sast` and `sca` engines shell out to external tools only if you install them,
and report themselves unavailable — visibly — rather than silently returning zero findings if you have
not.

## Usage

```bash
# Full scan, human-readable report
python scripts/praetor.py /path/to/target

# JSON output, for another tool to consume
python scripts/praetor.py /path/to/target --format json --out ./praetor-out

# Vet an untrusted target with only the built-in, dependency-free engines
python scripts/praetor.py /path/to/target --engines aisec,secrets

# Fully offline (bundled rules only, no network calls)
python scripts/praetor.py /path/to/target --no-registry --engines sast,secrets,aisec

# Gate: exit non-zero if anything HIGH or worse is found
python scripts/praetor.py /path/to/target --fail-on HIGH --format json
```

Read the exit code, not just the printed text — PRAETOR's exit codes distinguish "clean," "findings
present," "usage error," and "the scan did not complete safely enough to trust." See
[Runbooks](Runbooks) for reading a report correctly.


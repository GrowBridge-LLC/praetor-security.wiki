Seeing a payload that no single file reveals.

## The problem

Every other built-in engine is per-file. So is the reachability check. An
attacker who splits a payload across a module boundary was invisible to all of
them:

```
payload.py    CMD = "<a remote-execution pipe>"    # a constant
runner.py     from payload import CMD              # an import
              os.system(CMD)                       # a variable
```

Nothing in either file looks wrong on its own. That is the attack.

## What PRAETOR does now

It joins them, and reports `crossfile-payload-reaches-sink` naming **both** ends
— the file that defines the value and the file that passes it to a dangerous
call.

**Measured:** 5.80 ms per file, projecting about 29 seconds for 5,000 files
against a 30-second budget. Within it, and **not comfortably** — on a sample
whose files are larger than a typical repository's.

⚠️ **An earlier version of this page said "zero false positives on 720
standard-library modules", which was true and misleading.** The measurement was
real; the population had no example of the failure. An agent briefed to break the
pass found **six false positives at HIGH** and **26 evasions**, and every test
in the module's own file passed throughout. A clean measurement on a corpus that
cannot contain the defect is not evidence about the defect.

## Two findings that shaped the design

### `importlib` executes the code you are scanning

Resolving an import the obvious way would have broken PRAETOR's one invariant,
inside the module whose entire job is reading other people's code. Measured
before a line of it was written:

```
after ast.parse   -> executed: False
after compile     -> executed: False
after find_spec   -> executed: True
```

`importlib.util.find_spec("pkg.sub")` runs `pkg/__init__.py`.

⇒ Import resolution is **name arithmetic only** — a file at `a/b/c.py` is
`a.b.c`, computed as string manipulation. That is a simplification: it ignores
`sys.path` roots and namespace packages. It is the right trade, because the
alternative executes code. A test poisons `find_spec` and `import_module` and
asserts the pass still works — so a future edit reaching for the "proper"
resolution fails loudly rather than quietly running someone's payload.

### Propagating over import edges says nothing

The tempting design is: mark a module dangerous, then propagate that to
everything importing it. Measured on 2,244 standard-library modules:

| policy | modules flagged |
|---|---|
| the module's own contents | 141 (7.6%) |
| one hop over import edges | 1,024 (55.4%) |
| transitive over import edges | 1,646 (**89.0%**) |

**Import edges are not use edges.** A claim covering 89% of a codebase conveys
almost nothing — the same lesson the attack-chain work learned as `same-tree`,
one level up.

⇒ This pass traces a **specific value** to a **specific sink**. Nothing else.

## What it deliberately cannot see

- a payload passed as a **function parameter** through an aliased call;
- a name built at **run time** — `getattr`, a string-built identifier;
- a constant built by **any expression** — `"a" + "b"`, an f-string, or one name
  assigned from another. Only a literal string assigned to a name is a source;
- a sink argument that is not a bare name or `alias.NAME`, so
  `os.system(CMD + " -q")` and `subprocess.run([CMD], shell=True)` are missed;
- a sink whose name is not in the list — `os.execvp` is absent while `os.execv`
  is present, and `subprocess.getoutput` is absent entirely;
- a **relative** import, a star import, and a name re-exported through a
  package's `__init__.py`;
- a string **assembled in a loop**;
- anything outside Python.

🔴 **That list used to have four items, and the four were honest.** An agent
briefed to break this pass found twenty-six evasions — every one a real payload
flow reported as nothing. A stated known-gaps list reads to a reader as
exhaustive, so an incomplete one is worse than none. **Assume this one is still
incomplete.**

## Where it used to lie

The pass had **no scope model**. It joined "a name was imported at module level"
to "a call somewhere in this file took an argument spelled that way", with
nothing in between:

```python
from payload import CMD      # a documentation constant, never used
def go(CMD):                 # the PARAMETER shadows it
    os.system(CMD)           # this is the parameter
```

That was reported at HIGH, asserting a flow that does not exist. Four spellings
of the same defect were confirmed — parameter, local variable, module-level
reassignment, `for` target — plus a case where two modules could answer to one
import and walk order decided which was named.

A name must now be bound **exactly once**, by the import, before anything is
emitted. That is a count, not a scope graph, on purpose: it is crude, it cannot
be wrong in the dangerous direction, and a partial scope resolver would fail
toward *reporting*.

## Two shapes it was completely silent on, neither exotic

**`import payload` then `payload.CMD`** — the commonest import idiom in Python.
Two independent causes, either alone sufficient: `import X` was never recorded,
and a sink argument was only considered when it was a bare name.

**A `src/` layout**, which needs no attacker at all. Module names are path
arithmetic from the scan root, so scanning the root of an ordinary `src/`
project gave every module a `src.` prefix that no import statement carries. The
two never met and the pass reported nothing — on a large fraction of real Python
projects, as a clean scan.

## It never says "reachable"

It says a value defined in one file is passed to a dangerous call in another.
Whether that code actually runs is a question static analysis cannot answer, and
the finding text says so to the reader.

## Add-only

Like attack-chain correlation, this pass may **report**. It may never suppress,
downgrade or re-bucket a finding. A cross-file pass that could quiet something
would be a suppression mechanism with a whole-repository blast radius.

It also runs **before** the suppression passes, so its findings are subject to
the same filters as any other and cannot smuggle themselves past them.

## The optimisation that was deleted, and what it teaches

A text pre-filter skipped `ast.walk` when the raw source named no sink. It was
documented as a **4x** speed-up whose bias was "the safe one", with a test
asserting it never loses a finding. Measured against its own claims:

| | |
|---|---|
| pre-filter ON (as shipped) | 1329.2 ms — 2.234 ms/file |
| pre-filter OFF (always walk) | 1326.3 ms — 2.229 ms/file |
| **actual speed-up** | **1.00x** |

`ast.parse` runs **before** the filter and is 72.6% of the cost, so the filter's
ceiling was 1.12x whatever it skipped. Its supporting claim that most files name
no sink was false too: **59.3%** do, driven by the substrings `call` and `run`.

🔴 **And it lost real findings.** Python NFKC-normalises identifiers at
tokenisation, so a sink written in mathematical-bold characters *is* `os.system`
to the compiler while sharing no byte with it in the source. The filter saw
nothing, skipped the walk, and dropped the finding. Its own test exercised only
ASCII spellings, so it was green on a filter that did the thing it forbade.

⇒ A shortcut that buys 0% and costs detection is not a trade. The two traversals
it left behind are now merged into one, which loses nothing — that is the
difference between the two changes.

**An optimisation whose test cannot see its failure mode is worse than no
optimisation.**

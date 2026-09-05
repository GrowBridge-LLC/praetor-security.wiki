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

**Measured:** 5.65 ms per file, projecting about 28 seconds for 5,000 files, with
**zero** false positives on 720 standard-library modules and on PRAETOR's own
source.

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

Stated here rather than left to be discovered:

- a payload passed as a **function parameter** through an aliased call;
- a name built at **run time** — `getattr`, a string-built identifier;
- a string **assembled in a loop**;
- anything outside Python.

Those are the next stages, not oversights.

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

## The optimisation, and why it has its own test

The first version cost 22.8 ms/file — about 114 seconds on a 5,000-file
repository, which is slow enough that the feature would simply be switched off.
Profiling put 3.6 of 8.7 seconds inside `ast.walk`, visiting 1.25 million nodes
looking for sink calls in files that mostly contain none.

A file whose raw text names no sink now skips that walk. Four times faster.

⚠️ That is exactly the kind of shortcut that silently loses detection, so it has
a test of its own, and the probe is deliberately over-broad — a substring match,
so `system` also matches `filesystem`. **A wasted walk is the safe failure; a
missed one is not.**

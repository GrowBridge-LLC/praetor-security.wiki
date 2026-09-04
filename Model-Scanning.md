The `model` engine scans serialized models — the file formats that reconstruct a Python object graph when
loaded, and therefore run code.

## Why this is compatible with the invariant

PRAETOR never executes what it scans, and a pickle is a program. The engine disassembles the **opcode
stream** with `pickletools.genops()` and never calls `pickle.load`. It reads the instructions; it does not
run them.

## What it covers

`.pt` · `.pth` · `.ckpt` · `.pkl` · `.npy` · `.npz` · `.h5` · `.hdf5` · `.keras` · `.bin` · `.joblib` ·
`.dill` — including zip-wrapped containers (the modern PyTorch layout) and object-dtype numpy members.

The finding that matters is a **dangerous global**: a `GLOBAL` or `STACK_GLOBAL` opcode naming something
that executes, such as `os.system` or `builtins.eval`. A checkpoint that reconstructs itself by calling
`os.system` is reported before anyone loads it.

## Why it has its own file walk

A pickle byte stream cannot pass the UTF-8 decode contract the text engines rely on. The model engine
therefore uses a separate, binary-safe walk (`mode="model"`, `read_bytes`) rather than the shared text
walk — the same traversal code with a different admission rule, not a second walker kept in sync by hand.

Its admission ceiling is deliberately much larger than the text byte cap. A real checkpoint's pickled
object graph is kilobyte-scale, while the file on disk routinely runs to gigabytes of raw tensor storage
the engine never opens. Applying the operator's text byte cap here would have rejected essentially every
real model file from candidacy.

## What it deliberately does not do

Lexical-context and reachability suppression do not apply to model findings. There is no source to parse
and no sink-reachability question that means anything for an opcode stream. That is a scope decision made
next to the mechanism, not a property the mechanism has on its own — the same shape of decision that keeps
the `secrets` engine out of those passes, for a different underlying reason.

Inline-ignore comments do not apply either. That pass had no engine allowlist at all, so it would have
called the text decoder on pickle bytes, most likely raised, and polluted the *text* unreadable
accumulator — degrading unrelated scans through a path nobody would have connected to a model file.

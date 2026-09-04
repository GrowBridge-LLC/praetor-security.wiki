Two sections of a PRAETOR report are not findings lists. They answer questions a findings list leaves to
the reader, and both exist because every scanner surveyed answers only "what is wrong in this tree?"

## Attack chains

A findings list says "here are 34 problems." It leaves you to notice that some of them compose:

```
    a .mcp.json auto-starts a server              (MEDIUM alone)
  + the SAME .mcp.json hands it a credential      (MEDIUM alone)
  ------------------------------------------------------------
  = one config that starts a third-party process and gives it a
    credential, before anyone has decided to trust it.
```

PRAETOR is unusually placed to see this: fusing five engines into one report is already its design
premise, so by the time this runs the findings are sitting in one list.

### Read the `basis` line before you act on the severity

Every chain prints a basis:

- **`same-file`** — both links came from ONE file. That is real evidence of composition, and such a chain
  may be rated above its own links.
- **`same-tree`** — the links appeared somewhere in the scan, in different files. In a repository of any
  size, two unrelated findings of two given categories co-occurring is close to certain. Those chains are
  **capped at MEDIUM** and are a prompt to look, never an escalation.

That distinction exists because the first version did not have it. Run against PRAETOR's own repository,
it composed the secrets engine's own redaction *template string* with the project's teaching example of an
*inert comment*, and narrated the pair as "A real credential in the tree... Rotate the credential
regardless." Every word was false. It was produced by a well-tested mechanism working exactly as written,
because nothing asked whether the two links had anything to do with each other.

**If a `same-tree` chain feels compelling, that feeling is the thing to distrust.**

### What a chain is not

A chain is a **hypothesis about composability**, not proof of exploitability. It does not assert the path
is reachable, that injected text will be read, or that a hook will fire. It says: these could compose; go
and verify.

### The safety property

This layer can **only add** a section. It never suppresses, downgrades, or re-buckets a finding. That
makes it structurally incapable of producing a false clean — the failure this whole tool exists to
prevent. A correlation pass that could downgrade would be a suppression mechanism wearing a friendlier
name.

Chains are computed over **active** findings only. A filtered finding was assessed inert with a written
reason; letting it form a link would re-admit it invisibly to whoever reads that reason.

### Known limits, stated rather than left to be found

- Every chain today has **exactly two links**. The correlator walks the link list generically, so an
  N-link chain needs only a table entry — but none exists, so a three-way composition is reported as its
  separate two-link parts.
- A finding in the `COVERAGE` category can never form a link. It used to: an INFO note meaning "the
  scanner looked less hard at this line" satisfied the credential link and produced a HIGH "rotate the
  credential" claim on a tree with no credential in it.

## The agent capability profile

The question a developer actually faces before opening an unfamiliar repository:

> If I open this repo in Claude Code / Cursor / Windsurf right now, **what have I just authorised?**

Six dimensions, each answered from the active findings:

| Dimension | The question it answers |
|---|---|
| `executes_on_load` | Does anything here run without being asked? |
| `holds_credentials` | Are there credentials here, or credentials handed to something else? |
| `reaches_network` | Can anything here move data outward? |
| `carries_agent_instructions` | Does any content try to steer an agent that reads it? |
| `hides_content_from_review` | Is there content a human reviewer cannot see on screen? |
| `runs_unpinned_code` | Does anything fetch code at load time from a source that can change? |

### `present` or `none` — never `safe`

`none` means **no rule matched one**, exactly as an empty findings list does. A profile with every
dimension at `none` is not a clean bill of health, and the vocabulary refuses to let it read like one.

The profile inherits every limit of the findings it reads. An audit demonstrated that directly: a secrets
engine miss propagated straight into `holds_credentials: none` on a tree that held a credential.

### What it shows, and why

- **The worst severity behind each dimension.** A flat list read identically whether a dimension rested on
  one LOW-confidence hit or ten CRITICAL ones.
- **Production evidence split from test/example evidence** — marked, never dropped. Twelve production MCP
  configs and one test fixture used to render identically. A fixture-only capability is still reported,
  because a fixture is still a file an agent can read, and dropping it would be suppression on path alone.

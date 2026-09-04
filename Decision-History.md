## Why the licence is AGPL-3.0

PRAETOR relicensed from MIT to AGPL-3.0 on 2026-09-04. The reasoning, and what it does and does not
change for a user, is on the [License](License) page. The short version: scanning your own code is
unaffected; modifying PRAETOR and running it as a network service is what triggers section 13.

The cost was accepted knowingly — some organisations prohibit AGPL software internally, and that loses
adoption. It is written into the README rather than left to be discovered.

## Why the frontier capabilities are in the open core

Attack-chain correlation, the agent capability profile and serialized-model scanning could all have been
held back for a commercial tier. They were not, and the argument is short: they are the reason to choose
PRAETOR over an alternative, and they cannot be that if nobody can see them work. Holding them back would
have made the open core a commodity scanner with nothing the alternatives lack.

## Why suppression is scoped by CATEGORY, not by engine

Lexical-context suppression says a matched pattern "cannot execute" because it sits in a comment. That is
exactly right for a **behaviour** and false for an **instruction**: a prompt injection does not need to
execute, it needs to be *read*, and an agent reading a `.py` file reads its comments and its docstrings.

It was measured on byte-identical text: an instruction in a `.txt` file reported HIGH and exited 1; the
same words in two `#` comments were filtered, exited 0, and the capability profile then reported
`carries_agent_instructions: none`. The sharpest instance was the rule whose entire subject is an
instruction hidden in a comment, suppressed on the grounds that it was in a comment.

The `secrets` engine is excluded from these passes for a related but distinct reason: a credential is
disclosed by *existing*, so no reachability or context argument can make one inert.

**The general rule, worth more than any of the three cases: a mechanism's safety is almost never a
property of the mechanism. It is a scope decision made next to it.** When you catch yourself arguing that
a technique is inherently safe, that is the moment the carve-out is about to be omitted.

## Why a chain must prove proximity

The first correlation pass required only that both link predicates matched *somewhere* in the tree. Run
against PRAETOR's own repository, it composed a detector's own template string with the project's teaching
example of an inert comment and narrated it as a confident credential leak.

Chains now declare `same-file` or `same-tree`, the basis is printed next to the severity, and a
`same-tree` chain is capped at MEDIUM in code — not in a comment. An audit demonstrated that the comment
version was unenforced by adding a CRITICAL row and watching the entire suite stay green.

## Why a second (Rust) implementation exists

Python is the reference implementation, chosen for the same reason the built-in engines have no
dependencies: auditability. A Rust port was started for performance and distribution. Two conditions bind
anyone extending it:

1. **No new backend merges before the "never execute the target" invariant has a behavioural test
   covering it.** Every new engine or backend widens the surface that guarantee must cover.
2. **Acceptance is differential, not "the tests pass."** Both implementations must produce identical
   results over a shared, committed corpus. Two implementations that are not continuously reconciled are
   not a port of one tool — they are two tools that happen to share a name.

## Why the self-scan pin is a pair of numbers

The pre-commit gate pins both the active and the filtered count. Pinning only the active count would miss
the failure that matters: if filtered falls while active also falls, suppression has started eating real
findings. The pair is the control.

When the pin moves, the change record classifies every finding that moved, by name. A number that moved
for an unexamined reason is not a measurement.

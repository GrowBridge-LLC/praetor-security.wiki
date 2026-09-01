## Why a second (Rust) implementation exists

PRAETOR's reference implementation is Python, chosen originally for the same reason the built-in engines
have no dependencies: auditability. A Rust port was started for performance and distribution reasons. The
decision recorded two conditions that bind anyone extending it:

1. **No new backend merges before the project's core "never execute the target" invariant has a
   behavioural test covering it.** Every new engine or backend widens the surface that guarantee has to
   cover.
2. **Acceptance is differential, not "the tests pass."** Both implementations must produce identical
   results over a shared, committed test corpus. Two implementations that are not continuously
   reconciled against each other are not a port of one tool — they are two different tools that happen to
   share a name.


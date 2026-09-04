## Current licence: AGPL-3.0

PRAETOR is licensed under the **GNU Affero General Public License, version 3**. The full text is in
`LICENSE` in the repository.

## What that means for you

- **Using PRAETOR to scan your code changes nothing.** Running a scanner over your repository, in a
  terminal or in CI, does not make your repository a derivative work. Scan whatever you like, including
  proprietary code.
- **Modifying PRAETOR and running it as a network service** triggers the AGPL's section 13: your users
  must be able to obtain your modified source.
- **Some organisations prohibit AGPL software internally.** That is a real cost of this choice, stated
  here rather than left to be discovered.

## The MIT history

PRAETOR was MIT-licensed until 2026-09-04. **A licence change is not retroactive.** Every commit published
before the change remains available under MIT, and anyone who obtained a copy under those terms keeps
them permanently.

The MIT text and the last MIT-licensed commit are recorded in `LICENSE-MIT-HISTORICAL.txt` in the
repository, so that fact stays checkable rather than resting on someone's memory of it.

## What is in the open core

**All of it.** Attack-chain correlation, the agent capability profile and serialized-model scanning are in
the open-source core, uncapped, with nothing phoning home. They are the reason to choose PRAETOR over an
alternative, and they cannot be that if nobody can see them work.

## What PRAETOR is

PRAETOR runs four independent analysis engines over a target directory or file, then merges, ranks, and
de-duplicates their output into one report:

- **secrets** — finds likely credentials and API keys in text.
- **aisec** — finds AI/agent-security issues: prompt injection, hidden/invisible-Unicode content, data
  exfiltration patterns, dangerous automation hooks, and safety-bypass instructions.
- **sast** — static application security testing, via Semgrep (OWASP Top 10, injection, auth issues, many
  languages).
- **sca** — software composition analysis: known vulnerabilities in declared dependencies.

## What PRAETOR is not

- **Not a guarantee of security.** A clean scan means "nothing matched these rules," never "this code is
  safe." See [Security and Limits](Security-and-Limits) in full before trusting a result.
- **Not a replacement for human review, penetration testing, or a threat model.** It is a fast, repeatable
  first pass.
- **Not something that runs your code.** Static analysis only, by design — see the invariant below.

## Who it's for

Anyone who needs to vet code they did not write and do not yet trust — a downloaded package, a
contributor's PR, a plugin, an agent-generated skill — before running it or granting it access to
anything.


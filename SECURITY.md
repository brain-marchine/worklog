# Security Policy

## Supported versions

| Version | Supported |
|---------|-----------|
| latest minor on `main` / `docs/v1-design` | yes |
| older minors | no |

During v0/v1 we support security fixes for the latest minor release only.

## Reporting a vulnerability

Please report security issues through **GitHub Private Vulnerability Reporting**:

https://github.com/Saber5656/worklog/security/advisories/new

- We aim to send an **initial reply within 7 days**.
- There is **no bug bounty program** for this repository.

> **Repository owner checklist:** enable Private Vulnerability Reporting under
> **Settings → Security → Private vulnerability reporting** so the advisory
> link above works.

## Scope

### In scope (security vulnerabilities)

Report these as advisories:

- **Invariant violations** as defined in [`docs/DESIGN.md`](docs/DESIGN.md) §1.2:
  - any external network I/O outside the configured loopback LLM endpoint
  - any modification of source files worklog reads
  - redaction bypass using the built-in ruleset
  - writes outside declared output paths, the config file from `worklog init`, or other documented write targets
  - secret exposure in diagnostics or reports when redaction is enabled with built-in rules
- Path traversal, symlink abuse, or unsafe writes on report output
- Terminal escape injection via rendered report content

### Out of scope (ordinary issues)

Please open a regular GitHub issue instead:

- bugs in **your** local LLM server or model behavior
- redaction misses for token formats **not** covered by the built-in ruleset
- feature requests, UX issues, and report quality feedback
- threats that assume a fully compromised local machine (see [`docs/SECURITY-MODEL.md`](docs/SECURITY-MODEL.md))

## Disclosure

We prefer coordinated disclosure. Please do not open public issues for
exploitable security problems before we have had a chance to respond.

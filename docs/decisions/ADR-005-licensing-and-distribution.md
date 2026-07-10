# ADR-005: Licensing and distribution posture

Status: Proposed — license choice **requires explicit user confirmation**
(all other points accepted). Urgency note: the repository was found to be
**already public** on 2026-07-10.

## Context

The repository is a public OSS project **as of design time** — it is already
visible on GitHub with no LICENSE file, which legally means
all-rights-reserved: the public can read but not lawfully reuse the code.
Everything pushed to it is immediately public, so the design docs were
scanned for personal data and secrets before the first docs push (clean; the
pre-existing history is a two-line README only). The user has not yet stated
a license preference.

## Decision

1. **License: MIT (proposed default).** Rationale: maximal adoption for a
   small CLI tool, matches ecosystem norms. Open alternative: Apache-2.0
   (explicit patent grant, better for larger corporate reuse). The LICENSE
   file lands via issue 01 **only after the user confirms the choice**;
   until then the public repo remains all-rights-reserved.
2. **Distribution v1**: `go install github.com/Saber5656/worklog/cmd/worklog@latest`
   plus GitHub Releases with cross-compiled binaries
   (darwin/arm64, darwin/amd64, linux/amd64, linux/arm64) and a
   `SHA256SUMS` file. Homebrew tap: v2.
3. **Release integrity**: tag-triggered GitHub Actions workflow with pinned
   action SHAs, minimal `permissions:` (contents: write only for the release
   job), reproducible `-trimpath -ldflags` builds, checksums published.
   Artifact signing (Sigstore/cosign): v2.
4. **No telemetry ever** is part of the public product promise (ADR-002).
5. Ongoing requirement (from the user's global policy, adapted to the
   already-public reality): every push is a publication — scan content for
   personal data and secrets **before each push**, not as a one-time
   go-public gate. History to date: initial README commit + docs commits,
   verified clean.

## Consequences

- v1 issues include LICENSE placement (01), release workflow (32), and
  security/privacy documentation (31, 33).
- Because the repo is already public, the LICENSE decision blocks issue 01's
  LICENSE file but nothing else; code contributions before the LICENSE lands
  would be legally murky for outside contributors, so confirming the license
  is the most urgent open decision.
- If the user chooses Apache-2.0 instead, only the LICENSE file and README
  badge change; no code impact.

## Open question for the user

- Confirm MIT vs Apache-2.0 (tracked in the design PR description).

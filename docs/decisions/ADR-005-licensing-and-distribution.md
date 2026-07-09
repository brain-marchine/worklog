# ADR-005: Licensing and distribution posture

Status: Proposed — license choice **requires explicit user confirmation
before the repository goes public** (all other points accepted)

## Context

The repository is intended to become a public OSS project. A license, a
distribution channel, and a release-integrity story must exist before
publication. The user has not yet stated a license preference.

## Decision

1. **License: MIT (proposed default).** Rationale: maximal adoption for a
   small CLI tool, matches ecosystem norms. Open alternative: Apache-2.0
   (explicit patent grant, better for larger corporate reuse). The
   implementing agent must not publish the repo; the LICENSE file lands via
   issue 01 and the go-public step is a separate human decision.
2. **Distribution v1**: `go install github.com/Saber5656/worklog/cmd/worklog@latest`
   plus GitHub Releases with cross-compiled binaries
   (darwin/arm64, darwin/amd64, linux/amd64, linux/arm64) and a
   `SHA256SUMS` file. Homebrew tap: v2.
3. **Release integrity**: tag-triggered GitHub Actions workflow with pinned
   action SHAs, minimal `permissions:` (contents: write only for the release
   job), reproducible `-trimpath -ldflags` builds, checksums published.
   Artifact signing (Sigstore/cosign): v2.
4. **No telemetry ever** is part of the public product promise (ADR-002).
5. Pre-publication requirement (from the user's global policy): scan tracked
   files **and full git history** for personal data and secrets before the
   repo is made public.

## Consequences

- v1 issues include LICENSE placement (01), release workflow (32), and
  security/privacy documentation (31, 33); actually flipping the repo public
  is intentionally *not* an issue — it is a human gate.
- If the user chooses Apache-2.0 instead, only the LICENSE file and README
  badge change; no code impact.

## Open question for the user

- Confirm MIT vs Apache-2.0 before publication (tracked in the design PR
  description).

# Title

Release workflow: cross-compile, checksums, tag automation

# Summary

Implement the tag-triggered GitHub Actions release pipeline: reproducible
cross-compiled binaries for the four v1 platforms, SHA256SUMS, GitHub
Release creation, and version stamping via ldflags — per ADR-005.

# Context

Release integrity is part of the security posture: pinned actions, least
privileges, checksums, and `-trimpath` reproducibility are what let users
verify what they run. Signing (cosign) is explicitly v2.

# Scope

- `.github/workflows/release.yml`, `scripts/build_release.sh`,
  `scripts/changelog_extract.sh`, `CHANGELOG.md` (Keep-a-Changelog skeleton
  with `## [Unreleased]`), Makefile `release-dry` target.

# Detailed Requirements

1. Triggers: (a) `push` of tags matching the **glob** `v*.*.*` (GitHub
   Actions tag filters are globs, not regexes), with a first job step that
   validates the tag against the shell regex
   `^v[0-9]+\.[0-9]+\.[0-9]+(-[A-Za-z0-9.]+)?$` and fails otherwise;
   (b) `workflow_dispatch` with a required `version` input (same regex
   validation) that runs the full pipeline but ALWAYS as a dry run: build +
   checksum + reproducibility check, upload artifacts to the workflow run
   only, and skip the `gh release create` step. Workflow
   `permissions: contents: write` on the release job only (the dispatch
   dry-run job needs only `contents: read`); all actions SHA-pinned
   (mirroring issue 02's rule).
2. `scripts/build_release.sh <version> <outdir>`: loops
   `GOOS/GOARCH ∈ {darwin,linux} × {amd64,arm64}`; builds
   `CGO_ENABLED=0 go build -trimpath
   -ldflags "-s -w -X github.com/Saber5656/worklog/internal/version.Version=<version>
   -X github.com/Saber5656/worklog/internal/version.Commit=<sha>"
   -o <outdir>/worklog_<version>_<os>_<arch>/worklog ./cmd/worklog`;
   packages each dir as `.tar.gz` (deterministic: `--sort=name`,
   `--mtime=@0`, `--owner=0 --group=0` — use `gtar` guidance on macOS or
   build tars only on the ubuntu runner: pick ubuntu-only packaging,
   simplest reproducible choice, document it); emits
   `SHA256SUMS` over the tarballs.
3. Workflow steps: checkout (full depth for tag) → setup-go (go.mod) → run
   the full CI gate first (reuse: `workflow_call` the ci.yml or duplicate
   the steps — implement `workflow_call` reuse) → build_release.sh →
   `gh release create <tag> --draft --verify-tag <outdir>/*.tar.gz
   <outdir>/SHA256SUMS --notes-file` release notes extracted from
   CHANGELOG section for the tag (script `scripts/changelog_extract.sh
   <tag>`; empty section → fail the job: forces changelog discipline).
   Draft release — a human publishes it (merge ≠ release, per the user's
   global policy).
4. Version stamping verified: `worklog version` on a built artifact prints
   the tag and commit.
5. `make release-dry`: runs build_release.sh with a fake version into
   `bin/release-dry/` for local verification (no upload paths).
6. Reproducibility smoke: building the linux/amd64 tarball twice in the
   job yields identical SHA256 (assert in workflow; catches
   non-determinism creep).

# Acceptance Criteria

- [ ] `workflow_dispatch` dry run produces 4 tarballs + SHA256SUMS as run
      artifacts (no release created); checksums verify; binaries run on
      macOS arm64 and linux amd64 (`worklog version` output pasted).
- [ ] A scratch tag `v0.0.1-rc1` produces a DRAFT release with the same
      artifact set; the draft and tag are deleted after validation.
- [ ] Double-build reproducibility check green in the job log.
- [ ] `changelog_extract.sh` fails the job when the tag section is missing
      (demonstrated then fixed in the rc tag).
- [ ] CI gate runs before artifacts are built (red CI blocks release).
- [ ] All actions SHA-pinned; job permissions minimal; no secrets used
      beyond `GITHUB_TOKEN`.
# Validation

Workflow run URLs (green release dry-run + the demonstrated changelog
failure) in the PR; local `make release-dry` output.

# Dependencies

01, 02.

# Non-goals

Homebrew tap, signing/SLSA provenance (v2 per ADR-005), auto-tagging,
publishing (draft only — human gate), Windows builds.

# Design References

- `docs/DESIGN.md` §16, §12.2 (supply chain)
- `docs/decisions/ADR-005-licensing-and-distribution.md`

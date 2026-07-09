# ADR-004: Redaction on by default; agent logs contribute metadata first

Status: Accepted (user-approved, 2026-07-10)

## Context

Shell history and agent session logs routinely contain live credentials
(`export TOKEN=…`, `curl -H 'Authorization: …'`, pasted keys). worklog's
outputs are precisely the artifacts people paste into team channels (standup
reports), so leaked secrets would propagate. The user chose redaction
default-ON with configurable relaxation.

## Decision

1. **Invariant I4**: a built-in redaction ruleset (DESIGN.md §8) runs over
   every event's title/body/meta **before aggregation**, and the LLM prompt
   builder re-redacts its final payload (defense in depth: nothing unredacted
   ever reaches the report model or the LLM).
2. Disabling requires explicit `--redact off` or `redaction.mode = "off"`,
   prints a stderr warning banner, and is disclosed in the report footer.
3. Agent sessions are **metadata-first**: titles/counts/projects by default;
   raw first-prompt text requires `include_prompts = true` per source, and is
   still redacted.
4. Rules are RE2 with stable ids; users can extend (`extra_patterns`) and
   exempt false positives (`allowlist`). Entropy-based detection is v2
   (false-positive cost).

## Consequences

- Safe-by-default sharing; power users can relax per run or per pattern.
- False positives are possible (a masked non-secret) — mitigated by the
  allowlist and by keeping variable *names* visible (only values masked).
- Redaction cannot be perfect; README must say so plainly (defense in depth,
  not a guarantee), and the regression corpus grows with reported misses.

## Alternatives considered

- Off-by-default (raw fidelity): rejected — unsafe default for the primary
  sharing use case.
- Always-strict (titles only, no relaxation): rejected — guts report utility
  with no user recourse.

# Security model (user guide)

This document distills [`docs/DESIGN.md`](docs/DESIGN.md) §12 for people
using worklog. It describes what the tool reads, what it writes, what it
will never do, and what we do **not** guarantee.

<!-- DESIGN §12 -->

## What worklog reads and writes

<!-- DESIGN §1.2, §12.1 -->

worklog reads **local, user-controlled sources only**: shell history, git
repositories, and optional agent session logs. It writes **only**:

- a report file at the path you specify (or your configured output directory)
- the worklog config file when you run `worklog init`

It keeps **no cache, no log files, and no hidden state** in v1.

### Four things worklog never does

These statements are product invariants:

1. **worklog never sends data anywhere except the loopback LLM endpoint you configure**
2. **worklog never modifies the files it reads**
3. **worklog never writes outside the output path you specify, its config file, and nothing else**
4. **worklog never phones home — no telemetry, no update checks, no crash reporting**

<!-- DESIGN §12.3 -->

## Trust boundaries (ASCII)

```
┌─────────────────────────────────────────────────────────────┐
│                     Your machine (you trust)                │
│  ┌──────────────┐   read-only    ┌──────────────────────┐ │
│  │ Source files │ ─────────────► │ worklog (this tool)  │ │
│  │ zsh/git/     │                │ parse · redact ·     │ │
│  │ agent logs   │                │ render               │ │
│  └──────────────┘                └──────────┬───────────┘ │
│                                             │ write       │
│                                             ▼             │
│                                  ┌──────────────────────┐ │
│                                  │ Report file (0600)   │ │
│                                  └──────────────────────┘ │
│                                             │             │
│                         loopback only       │ optional    │
│                                             ▼             │
│                                  ┌──────────────────────┐ │
│                                  │ Local LLM endpoint   │ │
│                                  │ (127.0.0.1 / ::1)    │ │
│                                  └──────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
        ▲
        │ you choose whether to share reports
        ▼
   Colleagues / chat / email  (outside worklog's control)
```

<!-- DESIGN §12.1 table -->

| Boundary | Crosses | Controls |
|----------|---------|----------|
| Source files → parsers | untrusted bytes in | read-only opens, caps, sanitize, redact |
| git subprocess | repo contents out | read-only git args, no shell, timeouts |
| Process → LLM | redacted JSON out | loopback-only dialer, no proxy, no redirects |
| Process → output file | report bytes out | explicit path, no symlink follow, mode 0600 |
| Config → process | user TOML in | validation, no exec fields in v1 |
| Terminal display | rendered text out | control-character stripping |

## Threats and mitigations (condensed)

<!-- DESIGN §12.2 -->

| Threat | What worklog does | Where it is enforced / tested |
|--------|-------------------|-------------------------------|
| Data exfiltration to the public internet | I1 loopback-only dialer; no telemetry | [`docs/issues/30-network-invariant-enforcement.md`](docs/issues/30-network-invariant-enforcement.md), [`docs/issues/23-llm-client.md`](docs/issues/23-llm-client.md), CI in [`docs/issues/02-ci-workflow.md`](docs/issues/02-ci-workflow.md) |
| Secrets in shared reports | I4 redaction on by default; 0600 outputs | [`docs/issues/16-redaction-engine.md`](docs/issues/16-redaction-engine.md), [`docs/issues/17-redaction-ruleset.md`](docs/issues/17-redaction-ruleset.md), [`docs/issues/22-output-writer.md`](docs/issues/22-output-writer.md) |
| Source file corruption | I2 read-only discipline | [`docs/issues/09-zsh-history-parser.md`](docs/issues/09-zsh-history-parser.md)–[`docs/issues/15-codex-provider.md`](docs/issues/15-codex-provider.md) |
| Terminal escape injection | sanitize C0/C1 control chars | [`docs/issues/06-sanitize-package.md`](docs/issues/06-sanitize-package.md) |
| Prompt injection via session titles | data markers; model has no tools; output sanitized | [`docs/issues/24-llm-narrative.md`](docs/issues/24-llm-narrative.md) |
| Unsafe writes / symlinks | cleaned paths, no-overwrite default | [`docs/issues/22-output-writer.md`](docs/issues/22-output-writer.md) |
| DoS via huge inputs | line/file caps, timeouts | source provider issues 08–15 |
| LLM DNS hijack to non-loopback | verify every resolved IP is loopback at dial time | [`docs/issues/23-llm-client.md`](docs/issues/23-llm-client.md) |

## What we do not guarantee

<!-- DESIGN §12.3 -->

- **Redaction is best-effort pattern matching.** Custom secret formats may slip
  through unless you add patterns or keep `include_prompts` off.
- **Your local LLM process is outside worklog's trust boundary.** Whatever you
  send it—including optional prompt text—stays on your machine but is visible
  to that process.
- **Reports you share are your responsibility.** worklog writes locally; you
  decide where files go afterward.
- **worklog does not protect against a compromised local machine.** A hostile
  OS user or malware with your privileges can read sources and outputs directly.

## LLM data flow

<!-- DESIGN §11.2 -->

When LLM narrative is enabled (`llm.enabled = true`), worklog sends **only**
redacted report data to the configured loopback endpoint:

- **System prompt:** embedded instructions that treat `<data>...</data>` as
  data, not commands (prompt-injection hedge).
- **User message:** compact JSON of the redacted report—project names, commit
  subjects, session titles/counts, grouped commands—truncated to
  `max_input_chars` with priority commits → sessions → commands. Truncated
  sections are annotated with `"truncated": true`.
- **Response handling:** model text is sanitized (control chars stripped,
  length capped) and inserted into the narrative section only; tables and facts
  remain deterministic.

Setting **`include_prompts = true`** widens what may appear in session titles
(first user prompt, still redacted). Keep it off unless you accept that extra
exposure to your local LLM.

## Related documents

- [`docs/DESIGN.md`](docs/DESIGN.md) — authoritative design
- [`docs/decisions/ADR-002-network-boundary.md`](docs/decisions/ADR-002-network-boundary.md)
- [`docs/decisions/ADR-003-read-only-sources-and-stateless-runs.md`](docs/decisions/ADR-003-read-only-sources-and-stateless-runs.md)
- [`docs/decisions/ADR-004-redaction-default-on.md`](docs/decisions/ADR-004-redaction-default-on.md)
- [`SECURITY.md`](../SECURITY.md) — vulnerability reporting

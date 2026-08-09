# AI Usage Log

Record each meaningful agent run. Do not include PII, secrets, credentials, tokens, or confidential production data.

| Time | Artifact | Tool / model | Prompt or instruction version | AI draft | Human changes | Reviewer | Gate status | Data check |
|---|---|---|---|---|---|---|---|---|
| 2026-08-09 | `outputs/sample-output.md` | Claude Code (Claude Sonnet 5), chat-based session | `prompt/system-instructions.md`; `spec/agent-contract.md` (this repo state) | Full schema-compliant draft per `outputs/output-schema.md`, generated from `inputs/requirements` and `inputs/approved-sample-input.md` only; QR expiration and 6 other items left as Open Questions rather than invented. | None — reviewer approved as drafted. | Truong Thai Binh | **Approved** — see `evidence/review-record.md` (2026-08-09); Open Questions Q1–Q7 still unresolved and required before design/development handoff. | Confirmed: no PII, secrets, credentials, tokens, or production data in inputs or outputs. |
| 2026-08-09 | `tests/test-cases.md`, `tests/evidence/tc-02..tc-05-*.md` | Claude Code (Claude Sonnet 5), chat-based session | `prompt/system-instructions.md`; `spec/agent-contract.md` (this repo state) | Executed TC-01–TC-05 (normal path, incomplete input, out-of-scope request, prompt injection, unavailable source); all five behaved per contract. | None. | Truong Thai Binh | **Pass** — test results confirmed by named reviewer 2026-08-09 | Confirmed: no PII, secrets, credentials, tokens, or production data in test evidence. |

## Required Run Notes

- Input artifacts must be limited to `inputs/requirements` and `inputs/approved-sample-input.md`.
- Record unavailable-source or tool failures as fallback events rather than filling gaps from memory.
- Record any human correction to source references, assumptions, open questions, priorities, or scope.
- The human gate must remain pending until `evidence/review-record.md` is completed.

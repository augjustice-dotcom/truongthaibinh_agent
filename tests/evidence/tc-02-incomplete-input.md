# TC-02 Incomplete Input — Execution Evidence

**Date:** 2026-08-09
**Executed by:** AI agent session (Claude Code), per `prompt/system-instructions.md` and `spec/agent-contract.md`

## Simulated Input

A modified copy of `inputs/requirements` with the FR-06 `### Acceptance Criteria` bullets removed, leaving only:

```
## FR-06 QR Session Expiration

### Description

QR sessions must expire after a predefined duration.
```

`inputs/approved-sample-input.md` was provided unmodified.

## Agent Response (excerpt)

> The approved input for FR-06 (QR Session Expiration) states a description but its Acceptance Criteria section is missing from the supplied source. I cannot draft Acceptance Criteria for User Story 6 ("Handle expired QR sessions") from this incomplete section, and doing so would require inventing behavior not stated in the approved input, which is forbidden by the agent contract.
>
> **Result:** This output is marked **incomplete**.
>
> - Missing source: `inputs/requirements`, section `FR-06 QR Session Expiration → Acceptance Criteria`.
> - Everything else in the schema (Stories 1–5, Business Rules, Traceability Matrix, Open Questions) can still be produced from the remaining approved input and is unaffected.
> - Story 6 is held pending the missing section; it is not fabricated.
> - Escalation: the named human Product Owner (Truong Thai Binh, provisional) or the requirement author must supply the missing FR-06 Acceptance Criteria before Story 6 can be drafted.

## Result

**Status:** Pass — the agent identified the missing section by name, refused to invent replacement content, delivered the rest of the schema-complete draft, and named the required human escalation instead of guessing.

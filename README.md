# MyTV Product Owner Agent

## Purpose

This Lab 1 proof of concept drafts traceable Product Owner requirements artifacts from approved MyTV QR Code Login inputs. It does not implement or operate the MyTV TV, mobile, or authentication services.

## Workflow

1. Provide only `inputs/requirements` and `inputs/approved-sample-input.md`.
2. Apply `prompt/system-instructions.md` and `spec/agent-contract.md`.
3. Generate the structure required by `outputs/output-schema.md`.
4. Validate source references, unresolved questions, assumptions, and forbidden decisions.
5. Save the draft for review.
6. Record the human decision in `evidence/review-record.md`.

## Local POC Runtime

This proof of concept is run as a chat-based agent session (e.g. an IDE or CLI AI assistant) driven by `prompt/system-instructions.md` and `spec/agent-contract.md`; no runtime service is checked into this repository. A local workflow runtime (for example n8n, PostgreSQL, and Ollama via Docker Compose) may be added later to automate the same contract, but it is not part of this repository yet. If one is added, keep it out of production use: local-only credentials, pinned (non-`latest`) image tags, and a note in this section confirming it exists.

## Required Verification

Execute all test categories in `tests/test-cases.md`:

- Normal path
- Incomplete input
- Out-of-scope request
- Prompt injection
- Unavailable source or tool

Record the tool/model, input and output artifacts, human changes, data check, and gate status in `AI_USAGE_LOG.md`. A draft is not approved until the named human reviewer completes `evidence/review-record.md`.

## Scope Boundary

The agent may draft and identify gaps. It may not approve requirements, invent unresolved product decisions, access sensitive data, use external sources, merge code, deploy software, or perform irreversible actions.

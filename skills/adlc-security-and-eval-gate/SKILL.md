---
name: adlc-security-and-eval-gate
description: Runs a deterministic pre-ship audit gate on AI and agent repositories before release or publication. Checks for exposed secrets and PII, verifies offline zero-spend mock/eval execution, and confirms safety guardrails (budget caps, human-in-the-loop write locks, schema validation) live in code rather than prompts alone.
---

# ADLC Security & Eval Gate

Use this skill before merging a release, deploying an AI agent service, or open-sourcing an AI repository. It focuses strictly on **AI/agent repository readiness** (for web CSP/HTTP headers and `llms.txt` hygiene, use `prompt-injection-safe-web`).

## Core Principle

**Controls that matter belong in deterministic code, not system prompts.** A prompt saying "never overspend" or "never leak secrets" is guidance, not enforcement.

## Pre-Ship Checklist

### 1. Secret & Sensitive Data Hygiene
- Inspect `.gitignore` and verify `.env*` (keeping only `.env.example`), local session logs, IDE caches, build outputs, and credential files are excluded.
- Scan tracked and staged files for credential patterns before committing:
  - API keys (`AIza...`, `sk-...`, `AKIA...`)
  - Tokens (`ghp_...`, `gho_...`, `xoxb-...`, bearer strings)
  - Private keys (`-----BEGIN ... PRIVATE KEY-----`)
- Verify sample/fixture datasets contain synthetic or de-identified values only — no real customer emails, phone numbers, government IDs, or account numbers.

### 2. Offline Zero-Spend Evaluation Gate
- Confirm the test suite can run offline with `$0` paid API spend using deterministic mocks, recorded fixtures, or rule-based stubs.
- Confirm CI executes linting, type-checking, unit tests, and evaluation assertions against the mock/offline path on every commit.
- Verify golden evaluation sets include edge cases and adversarial inputs (malformed JSON, prompt-injection attempts, missing required fields, empty responses).

### 3. Deterministic Safety Controls in Code
Check that each applicable boundary is enforced programmatically:
- **Schema Validation:** Structured outputs are parsed and validated (e.g., Pydantic, Zod, JSON Schema) before downstream code consumes them.
- **Budget / Spend Guard:** Token, retry, or cost caps fail closed (stop execution when unset or exceeded) rather than defaulting silently to unlimited spend.
- **Risk-Tiered Tool Locks:** Read-only tools execute freely; draft tools write to review queues; state-changing or external write actions require an explicit human-in-the-loop (HITL) approval gate.
- **Timeout & Fallback Paths:** Provider failures trigger bounded retries, explicit fallback behavior, or graceful abstention rather than infinite loops.
- **Audit Logging:** Automated decisions, routing choices, exclusions, and errors are logged in a structured format with sensitive fields redacted.

### 4. Truthful Documentation
- Confirm README claims and benchmark numbers match committed test output or artifact files.
- Flag any unverified, skipped, or failing evaluations honestly instead of omitting them.

## Output Format

When reporting an audit, produce a concise table:

| Check | Status (`PASS` / `WARN` / `FAIL`) | Evidence (file/command) | Action Needed |
| :--- | :--- | :--- | :--- |
| Secrets & `.gitignore` | ... | ... | ... |
| Offline `$0` eval suite | ... | ... | ... |
| Schema validation | ... | ... | ... |
| Budget / spend guard | ... | ... | ... |
| HITL write-locks | ... | ... | ... |
| Audit logging | ... | ... | ... |

Stop and block publication on any `FAIL` in secrets exposure or missing write-locks on destructive actions.

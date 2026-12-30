---
name: deterministic-filter-designer
description: Architectural guide for deciding where deterministic code (schema validation, regex filters, exact arithmetic, confidence abstention, risk-tiered approvals) should wrap LLM calls instead of relying on system prompts alone. Includes a decision matrix and minimal test template.
---

# Deterministic Filter Designer

Use this skill when designing, reviewing, or hardening any AI workflow where hallucinations, formatting drift, unsafe language, or exact calculations cause real-world risk or unnecessary token spend.

## Core Principle

**Let LLMs handle ambiguity and synthesis; let deterministic code enforce invariants.** Every rule that can be expressed unambiguously, cheaply, and testably in code should run *outside* the model.

## Decision Matrix: Deterministic Code vs. LLM

| Task / Guarantee | Put In | Why |
| :--- | :--- | :--- |
| Input file validation (MIME, size, magic bytes) | **Deterministic code (pre-LLM)** | Prevents wasted tokens and malformed/malicious inputs before inference. |
| PII redaction / secret masking | **Deterministic code (pre-LLM)** | Ensures sensitive identifiers never leave your trust boundary. |
| Exact currency, date, quota, or tax math | **Deterministic code (post-LLM or tool)** | Models approximate arithmetic; `Decimal` / typed functions are exact. |
| Schema & enum compliance | **Deterministic code (post-LLM)** | Catch missing keys, wrong types, and invalid statuses immediately. |
| Known banned patterns / clickbait / profanity | **Deterministic code (post-LLM filter)** | Second line of defense when prompt instructions occasionally drift. |
| Low-confidence abstention (`score < threshold`) | **Deterministic code (gate)** | Stops weak retrievals from becoming confident-sounding fabrications. |
| Destructive or external write actions | **Deterministic code (approval lock)** | Requires explicit human confirmation regardless of model output. |
| Nuanced summarization, ranking, synthesis | **LLM (bounded & cited)** | Plays to semantic strengths while verified by upstream/downstream checks. |

## Three-Stage Pattern

```text
Input ──▶ [ Pre-LLM Guard ] ──▶ [ LLM Call (bounded) ] ──▶ [ Post-LLM Verifier ] ──▶ Output
           • validate type       • typed schema             • schema/enum check
           • redact PII          • step/cost budget         • banned-pattern filter
           • check allowlist     • cited sources            • confidence abstention
                                                            • human approval lock
```

1. **Fail closed:** When a verifier fails, reject, retry with bounded attempts, fall back to a safe default, or abstain — never silently pass unverified output through.
2. **Track false positives and false negatives:** Keep a small fixture file of rejected and accepted examples so regex/rule tweaks never silently regress behavior.
3. **Avoid over-fitting rules:** Regex and static rules should enforce clear structural invariants, not replace semantic understanding of ambiguous prose.

## Minimal Test Template (Language-Agnostic)

For every deterministic filter you add, commit at least four offline test cases:

1. **Clear pass:** Valid input passes unchanged.
2. **Clear block:** Known bad/unsafe/malformed input is deterministically caught.
3. **Boundary case:** Threshold edge (e.g., `score == threshold - 0.01` vs. `score == threshold`).
4. **Adversarial input:** Obfuscation attempt (extra whitespace, Unicode lookalikes, mixed case, injection text) behaves safely without crashing or timing out.

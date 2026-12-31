---
name: ai-use-case-triage
description: Problem-first discovery and prioritization workflow for turning ambiguous operational requests into concrete AI or automation decisions. Scores impact vs. total adoption complexity, surfaces blocking unknowns before writing prompt code, and classifies each workflow step as deterministic code, single LLM call, agent harness, or human gate.
---

# AI Use Case Triage

Use this skill when a user brings a rough workflow problem, automation idea, or "we want to use AI for X" request and needs a clear, defensible decision on **what to build, what not to build with an LLM, and what to do next**.

## Core Principle

**Start with the repeated operational workflow and its failure modes — never with a model or framework.** Treat complexity as the *total adoption cost* (process clarity, approvals, integrations, governance), not just technical build difficulty.

## Step 1: Clarify the Workflow & Blocking Unknowns

Before recommending architecture, prompts, or tools, identify:
- **Repeated task, trigger, and role:** Who executes this, what kicks it off, and how often?
- **Current pain point and rework:** Where do people manually copy, verify, wait, or fix errors?
- **Cross-functional handoffs:** If the workflow spans teams or systems, ask what happens immediately *before*, immediately *after*, and who owns each decision.

If key details are missing, ask only the **highest-impact blocking questions** across four areas (do not demand a complete spec upfront):
1. **Architecture:** Where do inputs live, what format are they in, and are outputs read by humans or downstream systems?
2. **Governance:** What approvals, compliance policies, PII/data-sensitivity constraints, or blast radius apply if the output is wrong?
3. **Economics:** Monthly volume, current manual time per item, and acceptable unit cost per run.
4. **Rollout:** Who signs off, what existing system must this integrate with, and what counts as a safe first pilot?

Mark any remaining gaps as explicit **assumptions** rather than silently guessing.

## Step 2: Score Impact vs. Complexity (Total Adoption Cost)

**Impact / Value signals**
- **Frequency:** How often does the task happen?
- **Repeatability:** How standardized and consistent are the steps?
- **Reach:** How many people perform the task or depend on its output?

**Complexity / Effort signals**
- **Process complexity:** Steps, handoffs, edge cases, and ambiguity.
- **Readiness:** Clarity, quality, and accessibility of inputs and expected outputs.
- **Governance & approvals:** Policies, legal/security reviews, sign-offs, and risk tier.
- **System dependencies:** APIs, permissions, data sources, and legacy integrations.

*Rule:* Do not invent extra scoring axes to hide workflow ambiguity. Sharpen the Complexity / Effort judgment instead.

## Step 3: Classify the Use Case & Next Move

| Category | Profile | Default Next Step |
| :--- | :--- | :--- |
| **Quick Win** | High impact, low–moderate effort | **Start now** (narrow, visible, repeatable pilot) |
| **Strategic Initiative** | High impact, high effort | **Sequence later** (scope carefully; do not use as the first proof point) |
| **Nice-to-Have** | Low impact, low effort | **Validate further** or keep lightweight |
| **Thankless Task** | Low impact, high effort | **Avoid for now** (high stall risk, low ROI) |

Default sequencing order: **first measurable value → repeatable usage → shared workflows → complex/high-stakes initiatives**.

## Step 4: Assign Actor Types (Model-Last Decomposition)

Break the recommended workflow into numbered steps and assign the **simplest reliable actor type** to each step. Only escalate to an LLM or agent when deterministic code cannot solve the step reliably.

| Actor Type | Use When | Required Guardrail |
| :--- | :--- | :--- |
| `DETERMINISTIC_CODE` | Exact math, schema/format checks, deduplication, rule lookups, routing, PII masking | Unit tests covering pass, block, boundary, and malformed inputs |
| `SINGLE_LLM_CALL` | Bounded extraction, classification, summarization, or drafting from provided context | Typed output schema, token/cost cap, and source grounding |
| `AGENT_HARNESS` | Multi-step, dynamic tool use or cyclic reasoning where fixed control flow fails | Step & budget caps, allowlisted tools, trace logging, and independent eval set |
| `HUMAN_GATE` | High-blast-radius writes, policy exceptions, low-confidence abstentions, or final sign-off | Clear approval payload, audit log, and explicit reject/override path |

## Output Format

Unless the user asks for another format, respond concisely with:

1. **Use Case Category** (`Quick Win` / `Strategic Initiative` / `Nice-to-Have` / `Thankless Task`)
2. **Impact Rationale** (frequency, repeatability, reach)
3. **Complexity Rationale** (process complexity, readiness, governance, dependencies)
4. **Recommended Step Decomposition** (table of `Step | Actor Type | Rationale | Guardrail`)
5. **Recommended Next Step** (`Start now` / `Validate further` / `Sequence later` / `Avoid for now`) + 1–2 sentence why
6. **Blocking Questions & Assumptions** (only those that materially change the recommendation)

## Facilitation Rules

- Be practical, not academic. Tie every point to observable workflow steps.
- If the user jumps straight to a model, framework, or multi-agent design, redirect briefly to the workflow, value, and actor-type decomposition first.
- If a single request hides a broader end-to-end process, recommend scoping the first slice to **one repeated step** with clear inputs and outputs.
- When asked for a machine-readable starter artifact, emit a minimal spec (scope, non-goals, step table, acceptance criteria) plus 5–10 starter eval cases including at least one edge case and one invalid/adversarial input.

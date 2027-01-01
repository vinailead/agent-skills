# Open Agent Skills (`SKILL.md`)

Reusable, vendor-neutral `SKILL.md` playbooks distilled from building, hardening, and shipping production AI systems and static web apps. Zero personal branding, zero project-specific dependencies, MIT licensed.

## Included Skills

| Skill | What It Does | When to Use |
| :--- | :--- | :--- |
| [`adlc-security-and-eval-gate`](skills/adlc-security-and-eval-gate/SKILL.md) | Pre-ship audit gate for AI and agent repositories: secret/PII scans, offline `$0` mock/eval verification, and code-level guardrail checks (budget caps, HITL write-locks, schema validation). | Before merging a release, open-sourcing an agent repo, or shipping to production. |
| [`prompt-injection-safe-web`](skills/prompt-injection-safe-web/SKILL.md) | Attack-surface reduction for LLM-facing websites and `llms.txt`: separates factual data from directives, removes hidden/ARIA/zero-contrast instruction sinks, bans unsafe DOM sinks, and ships hardened HTTP headers. | Building or auditing public websites, documentation portals, or machine-readable profiles. |
| [`evidence-only-portfolio-builder`](skills/evidence-only-portfolio-builder/SKILL.md) | Builds zero-bloat, accessible, SEO + LLM-searchable static sites strictly from verified artifacts — never fabricates URLs, metrics, or descriptions. Style- and person-agnostic. | Creating a portfolio, project showcase, or technical storefront from real repos and resumes. |
| [`deterministic-filter-designer`](skills/deterministic-filter-designer/SKILL.md) | Architectural guide and test template for placing deterministic code (schema validation, regex filters, exact math, confidence abstention, tiered approvals) before or after LLM calls. | Designing reliable AI pipelines where system prompts alone are too fragile or costly. |
| [`ai-use-case-triage`](skills/ai-use-case-triage/SKILL.md) | Problem-first discovery and prioritization workflow: scores impact vs. total adoption complexity, surfaces blocking unknowns before prompting, and assigns each step to `DETERMINISTIC_CODE`, `SINGLE_LLM_CALL`, `AGENT_HARNESS`, or `HUMAN_GATE`. | Scoping new AI initiatives, turning rough workflow requests into concrete specs, or deciding what should *not* use an LLM. |
| [`triad-eval-scorecard`](skills/triad-eval-scorecard/SKILL.md) | Standardizes every AI evaluation around the 3-axis Pareto scorecard (Intelligence, Time per Task, Cost per Task) with a canonical `scorecard.json` schema, exact `Decimal` cost math, independent best-first sorting, and a zero-spend CI regression gate. | Benchmarking models, comparing prompts or routers, or adding consistent quality/latency/cost gates across repos. |

## How to Use

Each skill is a self-contained folder containing a `SKILL.md` file with YAML frontmatter (`name` and `description`). Drop the folder(s) you need into your coding agent's skills directory:

```bash
# Clone the repo
git clone https://github.com/<owner>/agent-skills.git

# Copy one or all skills into your agent skills directory
cp -r agent-skills/skills/* ~/.agents/skills/
```

Compatible with any tool that loads `SKILL.md` instructions (e.g., Antigravity, Claude Code, Codex, Cursor, or custom agent harnesses). You can also paste an individual `SKILL.md` directly into any system prompt or project instructions file (`AGENTS.md` / `CLAUDE.md`).

## Contributing

Contributions that keep skills concise, verifiable, vendor-neutral, and free of hardcoded secrets or personal references are welcome.

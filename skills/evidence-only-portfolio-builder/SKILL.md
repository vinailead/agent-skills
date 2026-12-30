---
name: evidence-only-portfolio-builder
description: Builds zero-bloat, accessible, SEO- and LLM-searchable static portfolios or project showcases strictly from verified artifacts (resumes, local READMEs, public git remotes). Enforces a "claims = evidence" rule — never fabricates metrics, URLs, or project descriptions. Style- and person-agnostic.
---

# Evidence-Only Portfolio Builder

Use this skill when generating a personal portfolio, consultant site, or open-source showcase from existing source materials.

## Core Rule: Claims = Evidence

Every metric, role, date, tech stack tag, and URL on the page must trace directly to a verified artifact provided by the user or inspected in the workspace.

- **Verified repo present:** Extract exact problem, stack, rationale, and `git remote -v` URL from the repository itself.
- **Repo missing or private:** Do **not** guess a URL or invent features. Render an explicit non-broken placeholder (e.g., `GitHub (link coming soon)`) and ask the user for confirmation.
- **Metrics & credentials:** Copy figures verbatim from the source resume or committed benchmark artifacts. Never round up, extrapolate, or embellish.

## Design & Architecture Defaults (Style-Agnostic)

1. **Zero-bloat static output:** Plain semantic HTML5, modular CSS with custom properties, and minimal vanilla JS (no unnecessary frameworks or trackers).
2. **Accessible structure:**
   - Single `<h1>` per view; sequential heading levels (`<h2>` → `<h3>`).
   - Landmarks: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`.
   - Skip-to-content link, visible `:focus-visible` outlines, and `prefers-reduced-motion` support.
   - Use native `<dialog>` for modals (e.g., resume viewer, case-study preview) with `overscroll-behavior: contain` and light-dismiss fallback.
3. **Clear project cards:** Organize each item around **Problem → Tech Stack → Why It Matters → Verified Link** so both humans and LLM readers can scan rapidly.
4. **LLM & search discoverability:**
   - `llms.txt`: concise, factual Markdown summary with a clear declarative data boundary.
   - `robots.txt`: allow standard search and AI crawlers, referencing `sitemap.xml`.
   - `sitemap.xml`: valid XML listing canonical URLs (use a clearly marked placeholder domain until confirmed).
   - Inline `<script type="application/ld+json">` (`Person` or `Organization` schema) validated as legal JSON.
5. **Security baseline:** Apply `prompt-injection-safe-web` defaults (no dangerous DOM sinks, `rel="noopener noreferrer"`, CSP + `_headers`, strict file validation if client-side uploads exist).

## Workflow

1. **Gather artifacts:** Read the source resume/bio, inspect requested repositories/READMEs, and confirm public URLs and social links.
2. **Ask before guessing:** If a repo is missing/private, contact handle is unverified, or privacy preference is unclear (e.g., phone number inside a public PDF), flag it explicitly.
3. **Build clean files:** `index.html`, `styles.css`, `app.js`, `llms.txt`, `robots.txt`, `sitemap.xml`, `_headers`.
4. **Validate before handing off:**
   - Syntax-check JS (`node --check app.js`).
   - Parse `sitemap.xml` and embedded JSON-LD.
   - Confirm zero broken links, zero dangerous DOM sinks, and zero fabricated claims.

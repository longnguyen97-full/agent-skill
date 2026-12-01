---
name: setup-rules
description: Scan workspace to detect existing stack (or interview for greenfield projects), generate a concise spec.md, and build tailored .agents/rules/ files with minimal token usage.
---

# Setup Project Spec & Rules

Execute strictly in 3 sequential phases. Wait for user confirmation before advancing to the next phase.

## Token Efficiency Rules
- **Scan lightly:** Inspect only top-level folders (depth <= 2) and key manifest/config files (`package.json`, `tsconfig.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, framework/CSS/ORM configs, existing `spec.md`, `.agents/rules/`). Never read lockfiles, `node_modules`, `.git`, `dist`, `build`, or bulk source files.
- **Keep outputs compact:** Use tight bullet points. Never echo full file contents in chat—provide clickable file links and a 3–5 line summary.

## Phase 1: Scan Workspace & Clarify
1. Run a lightweight workspace scan (top-level listing + manifest/config files).
2. **If workspace is empty (no source/config files):**
   - Ask 5–6 short, numbered questions covering: (1) core goal & audience, (2) key pages/features, (3) preferred tech stack (or offer to recommend), (4) design direction & UI library, (5) SEO/content/i18n needs, (6) auth/integrations (if any).
3. **If existing project is detected:**
   - Report detected stack & existing `spec.md`/`.agents/rules/` in a compact bullet list.
   - Ask whether to **keep or change the current stack**, plus only the missing questions (goal, upcoming features, design/SEO direction) without re-asking what is already clear from the codebase.
4. Wait for the user's reply before Phase 2.

## Phase 2: Generate `spec.md`
- Write a concise `spec.md` in the project root (update/merge if one exists) containing only:
  - **Overview & Goals**
  - **Tech Stack & Folder Structure**
  - **Core Features & Pages**
  - **Data / API** (omit if static frontend-only)
  - **SEO & Performance**
- Share a short summary + link to `spec.md` and ask (in the user's language) whether to edit anything or proceed to generating `.agents/rules/`.
- Wait for confirmation before Phase 3.

## Phase 3: Generate `.agents/rules/`
- Create tailored rule files directly inside `.agents/rules/` (no subdirectories) based on `spec.md`:
  - `core-stack.md` (`trigger: always_on`): exact stack, folder structure, naming, framework/TS conventions.
  - `ui-design.md` (`trigger: glob` with valid `glob:`): styling system, UI library, layout patterns.
  - `api-data.md` (`trigger: glob` or `model_decision`): DB, ORM, API patterns (omit if static frontend-only).
  - `seo.md` (`trigger: model_decision` with `description:`): framework metadata, JSON-LD, sitemap/robots (omit if internal/non-SEO app).
- Constraints:
  - Exactly ONE `trigger` type per file in valid YAML frontmatter.
  - Under 80 lines per file, imperative bullets only.
  - Do NOT duplicate generic rules already in Global Rules (basic security, general clean code, basic `h1`/`alt`).
- List created rule files with their triggers as clickable links.

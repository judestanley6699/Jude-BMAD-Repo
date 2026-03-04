# AGENTS.md

## Cursor Cloud specific instructions

### Repository overview

BMad Method V1 is a **documentation-only repository** containing AI agent persona prompts and Markdown templates for agile software development workflows. There is **no application code, no build system, no test suite, and no runnable services**.

Contents:
- `custom-mode-prompts/` — 7 Markdown persona files (architect, ba, dev, pm, po, sm, ux)
- `ai/templates/` — 3 Markdown templates (architecture, PRD, story)
- `ai/stories/` — directory for generated story files (initially empty)

### Development notes

- **No dependencies to install** — no `package.json`, `requirements.txt`, or similar exists.
- **No services to start** — there is no backend, frontend, or database.
- **No automated tests** — there is no test framework configured.
- **Linting**: `markdownlint` (installed globally via `npm install -g markdownlint-cli`) can be used to lint all Markdown files: `markdownlint '**/*.md' --ignore node_modules`. Pre-existing lint warnings (line length, inline HTML) are expected and intentional.
- The `.gitignore` is a generic Node.js template; no Node.js project actually exists in the repo.

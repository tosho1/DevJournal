# Shared AI Agent Instructions

These rules apply to every AI coding agent working in DevJournal. This file is the shared source of agent-specific development rules. Follow it together with `README.md` and the approved requirements in `docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/DESIGN_SYSTEM.md`, and `docs/ROADMAP.md`.

## Scope and phase control

- Follow the approved project requirements, architecture, design system, and roadmap. The project files are the source of product and technical decisions; do not invent requirements.
- Use only the approved stack: native PHP, lightweight MVC, HTML5, CSS3, vanilla JavaScript, MySQL, PDO, PHP sessions, and Composer.
- Do not introduce a framework, dependency, service, or technology without explicit approval.
- Work on one user-approved roadmap phase at a time. Do not skip ahead or implement unrelated features.
- Before starting a phase, inspect relevant project files and identify unresolved decisions that affect that phase. Ask the user to resolve blocking decisions before implementing dependent work.
- Do not proceed to another phase until the user approves it.

## Project preservation and database boundaries

- Inspect relevant files before changing them. Preserve existing work and make focused edits only within the approved scope.
- Never connect DevJournal to, modify, migrate, or delete the `portfolio_blog` practice database or its records.
- Use `devjournal_dev` locally and plan for `devjournal_prod` in production. Use only the dedicated least-privilege MySQL application account, never MySQL root. Use a database only after it has been provisioned and approved.
- Do not execute destructive commands, install system software, or modify unrelated files without explicit approval. Do not create databases or alter existing data unless separately authorized.

## Security requirements

- Use PDO prepared statements for query values and allowlist SQL identifiers and sort expressions.
- Hash and verify passwords with PHP password APIs. Never store plaintext passwords.
- Apply CSRF protection to state-changing requests, validate input server-side, enforce authorization, and safely escape/render output.
- Preserve the approved login rate limiting and session rules: 30-minute inactivity timeout, 8-hour maximum lifetime, and HTTPS in production.
- Render Markdown safely and validate uploaded files according to the approved requirements.
- Never expose, hardcode, log, or commit credentials, passwords, tokens, or session identifiers. Keep real secrets out of tracked files.
- Ensure Draft articles remain inaccessible through every public route, list, category, and search result.

## Testing, reporting, and documentation

- Test completed functionality against the phase acceptance criteria. Report test commands and results accurately; disclose failures, limitations, and unresolved issues.
- At the end of each phase, report:
  1. Files created and modified
  2. Features implemented
  3. Tests performed and results
  4. Known issues
  5. Acceptance criteria status
  6. Recommended next action
- Keep project documentation synchronized with approved changes. Do not silently change approved scope or resolve open decisions by assumption.
- Wait for explicit user approval before starting another implementation phase or creating Git commits.

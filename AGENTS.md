# Repository Guidelines

## Project Structure & Module Organization

This repository is in its foundations stage. `PLAN.md` is the product and delivery source of truth; read it before changing scope. `README.md` will contain setup and demo instructions. `n.png` is a repository visual asset.

The planned application is a Next.js 15 App Router project with TypeScript and Tailwind CSS. Keep route handlers in `app/api/`, UI and page code in `app/`, reusable components in `components/`, shared logic in `lib/`, and curriculum/topic data in a clearly named data module (for example, `lib/topics/`). Store prompt specifications in `prompts/`; do not bury long model instructions in UI components.

## Build, Test, and Development Commands

After the Next.js scaffold is added, use the package scripts declared in `package.json`:

- `npm run dev` — start the local development server.
- `npm run build` — produce a production build and catch type/build failures.
- `npm run lint` — run the configured lint rules.
- `npm test` — run automated tests when the test suite is present.

Do not document or rely on commands that are not defined in `package.json`. Run lint and build before opening a pull request.

## Coding Style & Naming Conventions

Use TypeScript throughout. Follow the formatter and linter configuration once introduced; otherwise use 2-space indentation, semicolons, and single quotes consistently. Name React components in PascalCase (`TeachLoop.tsx`), functions and variables in camelCase, and route/data files in kebab-case where the framework permits. Prefer small, typed modules and validate API input/output at boundaries, especially GPT structured responses.

## Testing Guidelines

Add focused tests beside or near the code they cover using the repository's selected test runner. Name test files `*.test.ts` or `*.test.tsx` and describe observable behavior, e.g. `examVerifier rejects knowledge absent from transcript`. Cover topic progression, misconception classification, and transcript-only exam constraints; mock model calls rather than requiring API credentials.

## Commit & Pull Request Guidelines

Git history currently starts with a short imperative commit (`first commit`). Continue with concise, imperative subjects such as `Add evaluator response schema`. Keep commits narrow and commit meaningful milestones regularly. Pull requests should explain the user-facing change, list verification commands, link the relevant issue or plan section, and include screenshots for UI changes. Never commit API keys or real student/pilot data; use environment variables and sanitized fixtures.

## Scope Discipline

Build only what the active prompt spec in `prompts/` describes. Do not add authentication, teacher dashboards, user-created custom characters, voice input, or multi-language support unless PLAN.md is explicitly updated to include them — see PLAN.md §7 (Scope Guards). When a prompt spec says a concern is out of scope, do not build placeholders for it.


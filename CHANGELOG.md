# Decision log

## 2026-12-17 — Feature 1: project setup verification

- **Did:** Worked on branch `functional-components_117Isabell` (from `origin/functional-components`). Enabled pnpm 12.4.1 via Corepack (version pinned in `package.json`) and ran `pnpm install`. Verified the starter's tooling: Vite + React + TypeScript (strict), Oxlint (`typescript/no-explicit-any` as error), Oxfmt, Husky (`pre-commit`: harness check + lint + format; `pre-push`: harness check + tests), Vitest + RTL. `pnpm lint`, `pnpm format`, `pnpm test` and `pnpm build` all pass. No application code written.
- **Options considered:** None. This is tooling already provided by the starter and carries no design choice.
- **Decision & justification:** No design decision at this step. Setup was verified, not chosen.
- **Concepts explained:** What each script does (`lint`, `format`, `test`, `build`), and why Husky hooks run lint/format before commit.
- **TODO:** Component decomposition and state placement sketch (student drives). Decision points still open: `useState` vs `useReducer` for saved locations, custom hook boundaries, test strategy.

## 2026-12-17 — Commit message enforcement

- **Did:** Added `@commitlint/cli` and `@commitlint/config-conventional` as dev dependencies, a `commitlint.config.js` extending the conventional preset, and a Husky `.husky/commit-msg` hook running `pnpm exec commitlint --edit "$1"`. Checked it by hand: `added search box` and `Feat: Add search` are rejected; `feat: add search box` and `fix(parser): prevent racing of requests` pass. Lint and format stay clean.
- **Options considered:** (1) rely on `docs/COMMITS.md` only; (2) enforce with commitlint + Husky `commit-msg` hook. Criteria given: likelihood of slips, cost of a bad message after pushing, tooling overhead, ability to explain every added file. Reading: Conventional Commits spec, commitlint docs.
- **Decision & justification:** Student chose option 2 (commitlint) — "safe robust guard" (a guard that automatically rejects a badly formatted message before the commit exists, so it can't slip through).
- **Concepts explained:** What a Git `commit-msg` hook is and how it differs from `pre-commit` (it receives the message file and can reject the commit); what commitlint checks (type, case, subject).
- **TODO:** Commit this change with a message the student writes.

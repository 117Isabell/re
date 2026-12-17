# Decision log

## 2026-12-17 — Feature 1: project setup verification

- **Did:** Worked on branch `functional-components_117Isabell` (from `origin/functional-components`). Enabled pnpm 12.4.1 via Corepack (version pinned in `package.json`) and ran `pnpm install`. Verified the starter's tooling: Vite + React + TypeScript (strict), Oxlint (`typescript/no-explicit-any` as error), Oxfmt, Husky (`pre-commit`: harness check + lint + format; `pre-push`: harness check + tests), Vitest + RTL. `pnpm lint`, `pnpm format`, `pnpm test` and `pnpm build` all pass. No application code written.
- **Options considered:** None. This is tooling already provided by the starter and carries no design choice.
- **Decision & justification:** No design decision at this step. Setup was verified, not chosen.
- **Concepts explained:** What each script does (`lint`, `format`, `test`, `build`), and why Husky hooks run lint/format before commit.
- **TODO:** Component decomposition and state placement sketch (student drives). Decision points still open: `useState` vs `useReducer` for saved locations, custom hook boundaries, test strategy.

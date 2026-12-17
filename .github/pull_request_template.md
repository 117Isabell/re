1. **Task:** <!-- link to the task, e.g. https://github.com/rolling-scopes-school/tasks/blob/master/react/... -->
2. **Screenshot:** <!-- drag-and-drop an image of the completed task into this box -->
3. **Deployment:** <!-- public URL. Naming scheme: GitHub account name - Task name -->
4. **Done** DD.MM.YYYY **/ deadline** DD.MM.YYYY
5. **Score:** ? / 100 <!-- your own self-check against the task's feature list -->

<!-- Break the score down per feature, for example:
- Feature 1: Project setup (5/5)
  - [x] Vite react-ts + Oxlint + Oxfmt + Husky
  - [ ] ...
-->

### Checklist

- [ ] This PR targets the `functional-components` branch, not `main`, and is **not merged**
- [ ] The branch is named `functional-components_{github-account}` and was created from `functional-components`
- [ ] The repository is public and the app is deployed (link above)
- [ ] CI is green: `pnpm lint`, `pnpm format`, coverage thresholds, `pnpm build`
- [ ] No commented-out code, no `console.log`, no leftover or generated files
- [ ] No `any`, no `ts-ignore`, no class components except the Error Boundary, no direct DOM manipulation
- [ ] Commit messages follow Conventional Commits (`docs/COMMITS.md`)
- [ ] `CHANGELOG.md` is up to date and records my decisions and justifications

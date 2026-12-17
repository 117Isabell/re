# Commit requirements

- Commit names follow the [Conventional Commits specification](https://www.conventionalcommits.org/en/v1.0.0/).
- Type casing may vary in the spec, but be consistent. RS School tasks use **lowercase**.
- Use **present tense** ("add feature", not "added feature").
- Use the **imperative mood** ("move cursor to…", not "moves cursor to…").

## Structure

```
<type>[optional scope]: <description>
```

- **type** — required, followed by a colon and a space.
- **scope** — optional noun in parentheses right after the type, naming a section of the codebase.
- **description** — short summary, immediately after the colon and space.

```
fix: prevent racing of requests
fix(parser): prevent racing of requests
```

This is enough for the study tasks. A commit body, footers (e.g. `Refs: #123`) and breaking-change notation
(`feat!:` or a `BREAKING CHANGE:` footer) are optional.

## Types

| Type       | Use for                                                                     | Examples                                                                                   |
| ---------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `feat`     | New functionality from the technical requirements                           | `feat: add basic page layout`, `feat: implement search box`                                |
| `fix`      | A bug fix in previously implemented functionality                           | `fix: relayout header for firefox`, `fix: adjust social links for mobile`                  |
| `refactor` | Restructuring or improving code with no new behavior and no behavior change | `refactor: change structure of the project`, `refactor: rename vars`                       |
| `docs`     | Documentation / README work                                                 | `docs: update readme with additional information`                                          |
| `style`    | Code style and formatting changes only                                      | `style: remove trailing white spaces`, `style: format code with prettier`                  |
| `test`     | Adding or fixing tests                                                      | `test: add unit tests for search box`, `test: cover error handling in api client`          |
| `perf`     | Performance improvements                                                    | `perf: memoize expensive calculations in product list`                                     |
| `build`    | Build system and external dependencies                                      | `build: update webpack config for production build`, `build: bump typescript to 5.4`       |
| `ci`       | CI configuration and scripts                                                | `ci: add github actions workflow for linting`, `ci: run tests on pull request`             |
| `chore`    | Changes that touch neither source nor test files                            | `chore: add .editorconfig file`, `chore: rename environment variable file to .env.example` |
| `revert`   | Reverting a previous commit                                                 | `revert: remove swipe support for horizontal list`                                         |

## FAQ

**How should I write commits in the initial development phase? Do I need an `init` type?**
No. Act as if the product has already been released. The first commits use regular types (`feat:`,
`chore:`, …). `init` is not part of the specification and is not recommended (though not a mistake).

**What if I used the wrong commit type?**

- _Not pushed yet_ — fix locally: `git commit --amend` for the last commit, `git rebase -i` for an earlier one.
- _Pushed, but work not submitted for review_ — edit history, then `git push --force-with-lease`.
- _Already submitted for review_ — don't rewrite history. A force-push detaches reviewer comments from the
  code, and in a cross-check, changes after the deadline cost you the right to appeal. Take the remark into
  account in your next commits and tasks.

**Can I revert a pushed commit without losing score?**
Yes.

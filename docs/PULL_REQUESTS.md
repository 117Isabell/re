# Repository, pull request & review process

Sources: the [general requirements for all tasks](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/tasks/README.md#repository-requirements),
[Commit requirements](https://rs.school/docs/git-convention#commit-requirements) and
[Pull Request requirements](https://rs.school/docs/mentoring/pull-request-review-process#pull-request-requirements-pr).

## Repository & branches

- Your repository is created **once** from `rs-react-setup` (**Use this template → Create a new public
  repository**, with **Include all branches** ticked). It must stay **public** for the whole course.
- Each task lives in its own branch. Task 1 is `functional-components`.
- Create your working branch **from the task branch**, named `<task-branch>_{your-github-account}`
  (for example `functional-components_117Isabell`). Never create it from `main`.
- The commit history should reflect the process of creating the app. See [COMMITS.md](./COMMITS.md).
- Open the PR from **your working branch into the task branch** (`functional-components`), **not** into
  `main` and **not** into another task's branch.
- **Do not merge** the PR, and do not merge task branches into `main`.
- Deploy the app (GitHub Pages, Netlify, Vercel, …) and put the live link in the PR description.

## PR must not contain

- Commented-out code.
- Leftover or irrelevant files, auto-generated code, `node_modules`, etc.

## PR description must contain

1. Task URL.
2. Screenshot of the result (attach as an image: drag-and-drop into the description).
3. Deployment URL. Naming scheme: `GitHub account name - Task name`.
4. Submission date / deadline date.
5. Self-check of the result and your opinion on the score, broken down per feature.

The template in `.github/pull_request_template.md` pre-fills this structure.

## Cross-check

Reviewers get a link to your PR (no cloning needed) and will:

1. Open the **deployed app** from the PR description and check the required functionality works.
2. Review the code structure and the diff in the PR.
3. Check the **CI run** on the PR (`check` job): lint and format clean (no errors or warnings), all tests
   pass, and the **coverage report meets the thresholds**.
4. Go through the PR template checkboxes: the cross-check criteria and penalties, one by one.
5. Read **`CHANGELOG.md`** closely. It is the main record of whether you drove the decisions and understand
   the result.

Code smells they look for:

- props drilling;
- large, complex "god" components;
- direct DOM manipulation (`appendChild`, `setAttribute`, `innerHTML`, …). The argument of `createRoot` is
  an exception.

Principles: **KISS** (as simple as possible), **DRY** (no needless repetition), **YAGNI** (delete what isn't
needed), and **SOLID**, in particular single responsibility.

Comments: ideally there are none. Delete code you don't need rather than commenting it out; git history
keeps it.

A reviewer may still clone and run the repository locally if the work raises doubts.

## Mentor's review

The mentor's review checks what you actually built and understood. It is **not** a line-by-line code review.
The check must be submitted in the **Mentor's review** block in the RS App dashboard **before the
deadline**. It is a weekly live conversation covering:

1. What you learned this week, in theory and in practice.
2. Whether you can explain and defend the decisions behind your code, and are still the real author.
3. **Theory questions** from a prepared set on the week's required theory.
4. **Task questions** about your own implementation.
5. **A small live exercise**: a short change to make on the spot on top of your working project.

Concrete question sets are in the per-task guide in
[`mentors-review-sessions`](https://github.com/rolling-scopes-school/tasks/tree/master/react/modules/tasks/mentors-review-sessions).

## Deadlines

- Up to 3 days late (inclusive): **-10 points**.
- Up to 7 days late (inclusive): **-30%**.
- More than a week late: **-70%**.
- A mentor may waive penalties for a good reason (hospital, army training, …). Rounding favors the student.

If a mentor comment is waiting for your answer, reply in that thread. If you committed changes after a
review, leave a comment saying exactly what changed. Unaddressed comments can cost up to **-50 points**.

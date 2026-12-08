## Contributing
Help of any kind is welcome — code, tests, translations, documentation, new data feed connectors,
or simply a well written bug report. This page describes the workflow. For the development
environment start at [Development](Development).

The short version lives in
[CONTRIBUTING.md](https://github.com/grafioschtrader/grafioschtrader/blob/master/CONTRIBUTING.md)
in the repository; this page is the long form.

## Reporting a bug
Open an issue with the
[bug report template](https://github.com/grafioschtrader/grafioschtrader/issues/new/choose). What
makes a report useful:

- the **GT version** (visible in the user interface) and whether the installation is script-based,
  Docker or a self-built one,
- the steps to reproduce, what happened, and what you expected instead,
- the relevant log excerpt from the back end and, for user interface problems, the browser console,
- for questions rather than defects, the [forum](https://www.grafioschtrader.info/forums/) is the
  better place — German and English are both welcome.

## Proposing a change
Discuss anything non-trivial in an issue before you write code. GT issues follow a deliberately
plain structure:

```markdown
## Problem
What is wrong or missing.

## Solution
What should be done about it.
```

Keep an issue small and focused — one problem, one solution. If a topic is too large, split it.
For larger features the issue is expanded with a *Detailed Solution* section that is precise enough
to be implemented from, which also makes it usable as a specification for an
[AI agent](AI-Assisted-Development). Finished concept documents live in `specification/` in the
repository; drafts and requirement material in `doc/`.

## Branches and commits
Work on a branch off `master` and open a pull request against `master`.

Commit messages use an imperative summary, with an issue hook where one exists:

```
Resolve #158 — reject import rows with a rounding difference above the tolerance
Continue with #143
```

Rules that matter in practice:

- One logical change per commit. A refactoring and a behaviour change belong in separate commits.
- If a change touches both back end and front end — a mirrored enum, a new NLS key, a new entity
  field — keep both sides in the **same** commit. Several guard tests exist precisely because these
  pairs used to drift apart.
- Never commit a secret. Passwords, mail credentials and the JWT secret are encrypted with Jasypt
  and belong in `application-production.properties`; see
  [Jasypt encryption](https://github.com/grafioschtrader/grafioschtrader/blob/master/CLAUDE.md#jasypt-encryption).

## Before you open a pull request
- [ ] `cd backend && mvn clean install -DskipTests` succeeds.
- [ ] The affected backend tests pass — at minimum the guard tests, which fail the build on NLS and
      enum mirroring mistakes. See [Testing](Testing-Grafioschtrader#run-commands).
- [ ] `cd frontend && npm run format:check` and `cd backend && mvn spotless:check` are clean.
- [ ] `cd frontend && npm test` passes.
- [ ] A user interface change was exercised in the browser, and a Playwright spec was added or
      updated if the change is worth protecting. See [Testing](Testing-Grafioschtrader#playwright-end-to-end).
- [ ] A schema change comes with an **idempotent** Flyway migration; `gt_ddl.sql` was **not** edited
      by hand. See [Database migrations](Database-Migrations).
- [ ] New or changed user interface texts exist in both the English and the German properties file.
      See [Internationalization](Internationalization).
- [ ] Public classes and methods carry Javadoc / JSDoc in the house style, see
      [Coding guidelines](Coding-Guidelines).

## What the pull request should say
- the motivation, and the issue it references,
- whether it contains a **database migration** or requires a **configuration change** — this decides
  whether the release gets a new minor version or only a revision,
- screenshots when a layout changes.

Reviews focus on the rules collected in the [coding guidelines](Coding-Guidelines). Most of them are
not stylistic preferences but load-bearing: they exist because breaking them caused a defect once.

## Releases
A release number has the form `major.minor.patch[.revision]`. If only the revision changes, as in
`0.36.3` to `0.36.3.1`, the release contains **no** Flyway migration and only source changes; every
other release does update the database. This is why the migration question above matters. See
[Build and release](Build-and-Release).

## Coding guidelines
> The binding rules live in the repository, in
> [`CLAUDE.md`](https://github.com/grafioschtrader/grafioschtrader/blob/master/CLAUDE.md),
> [`backend/CLAUDE.md`](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md) and
> [`frontend/CLAUDE.md`](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md).
> This page explains what they are for and where to find them. If the two disagree, the repository
> file wins — it travels with the branch, the wiki does not.

Those files are written for AI coding agents, but they are ordinary developer documentation: rules,
rationale and worked examples. Read them as the project's style guide.

This page covers what applies everywhere. The area-specific rules are in
[Backend guidelines](Backend-Guidelines), [Frontend guidelines](Frontend-Guidelines),
[Internationalization](Internationalization) and [Database migrations](Database-Migrations).

## Formatting
Formatting is applied by tools, not by hand.

```bash
cd backend  && mvn spotless:apply   # Java
cd frontend && npm run format       # TypeScript, HTML, SCSS
```

`mvn spotless:check` and `npm run format:check` report without writing, and must be clean before a
commit. Neither is bound to the build: `mvn clean install` never rewrites a source file and never
fails because of formatting, and there is no commit hook.

- **Java** — 2-space indentation, braces at end of line, wrapped at **120 characters**. The definition
  is `gt-code-style/backend/eclipse/gt-java-formatting.xml`, the same profile Spring Tools imports and
  Spotless reads, so the IDE and the command line produce identical bytes. Changing that file changes
  every Java source in the repository.
- **TypeScript** — 2-space indentation, single quotes, no trailing commas, wrapped at **120
  characters**. The definition is `frontend/.prettierrc.json`. There is no IntelliJ code style XML any
  more; IDEA delegates to Prettier.
- Comments respect the same 120-character limit.
- `gt-code-style/README.md` describes how to make Spring Tools and IntelliJ IDEA format on save.

## Structure
- **Keep methods under about 50 lines.** If one grows past that, extract the loop body or the complex
  branch into a named helper. Long methods are where GT's defects have historically accumulated.
- Java: `CamelCase` types, `lowerCamelCase` members, English enum constants, packages grouped by
  domain (`grafioschtrader.entities`, `grafioschtrader.rest`, …). Repositories end in `Repository`.
- TypeScript: `kebab-case` file names, suffixed artefacts (`*.service.ts`, `*-component.ts`).
- Unused lambda parameters use the unnamed variable `_`, see
  [the rule](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md#unused-lambda-parameters--bindings--use-the-unnamed-variable-_).

## Documentation
The full standard with examples is
[Code documentation standards](https://github.com/grafioschtrader/grafioschtrader/blob/master/CLAUDE.md#code-documentation-standards).
The principles:

- **Explain why, not what.** A comment restating the code is noise; a comment explaining the
  constraint that forced the code is worth keeping.
- **Java**: Javadoc on public classes and methods, with every parameter documented including its
  constraints and defaults, and the return value including its edge cases.
- **REST-visible classes**: `@Schema` annotations, triple-quoted for anything that needs more than a
  line. These end up in the OpenAPI document, so they are read by people who cannot see the code.
- **JPA named queries**: long SQL lives in `jpa-named-queries.properties`, which means the SQL is
  invisible at the call site. Document the query **in the repository interface** — what it does, the
  named query identifier, every parameter with its purpose, the ordering of the result. See
  [SQL statement placement](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md#sql-statement-placement).
- **TypeScript**: JSDoc on classes, properties, methods and constructors; mark internals
  `@protected` / `@private`.
- **Tests**: `@DisplayName` so a failing run reads as a sentence.

## Review checklist
Reused from the
[documentation quality checklist](https://github.com/grafioschtrader/grafioschtrader/blob/master/CLAUDE.md#documentation-quality-checklist):

- [ ] Purpose is clear to someone who has not seen the code before.
- [ ] All parameters described, including constraints and defaults.
- [ ] Return values documented, including the empty and error cases.
- [ ] Relationships to other components and typical usage given.
- [ ] Null handling, empty collections and error conditions noted.
- [ ] Lines wrapped at 120 characters, HTML in comments kept to a minimum.
- [ ] Named query parameters explained in the repository interface.
- [ ] `@Schema` complete on everything that crosses the REST boundary.

## The rules that are not style
A number of GT conventions look like preferences but are load-bearing — breaking them produces a
defect that no compiler and often no test will catch. They are collected per area:

| Area | Examples |
|---|---|
| [Backend](Backend-Guidelines) | transaction writes route through one class; `gt_ddl.sql` is generated; enums mirrored in the front end; `@JsonFormat` on `LocalDate` |
| [Frontend](Frontend-Guidelines) | mandatory Optimus UI base classes; format only through GT data types; dialogs must be closable |
| [Internationalization](Internationalization) | every text in the backend properties files; UTF-8 without BOM; no duplicate keys |
| [Database migrations](Database-Migrations) | every migration idempotent; version derived from the current pom version |

Several of these are enforced by guard tests that fail the build. Most are not.

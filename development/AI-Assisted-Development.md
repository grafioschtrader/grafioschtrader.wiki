## AI-assisted development
Parts of GT are developed with coding agents such as
[Claude Code](https://www.anthropic.com/claude-code) and OpenAI Codex, and contributions produced
that way are welcome. This page explains how the repository is set up for them, and — more
importantly — which rules must not be broken. **Every rule on this page applies to human
contributors as well.** They are written down here because an agent will not infer them from the
code, and because the consequences range from a wasted afternoon to a destroyed productive
database.

## How the instructions are layered
The repository carries its own instructions. They travel with the source tree, so they are always in
sync with the branch you are working on — unlike this wiki.

| File | Read by | Contains |
|---|---|---|
| [`AGENTS.md`](https://github.com/grafioschtrader/grafioschtrader/blob/master/AGENTS.md) | Codex and other tools following the AGENTS convention | short repository orientation, and a pointer to the CLAUDE files |
| [`CLAUDE.md`](https://github.com/grafioschtrader/grafioschtrader/blob/master/CLAUDE.md) | Claude Code, in every task | project overview, build and run commands, architecture, testing, Flyway rules, documentation standards |
| [`backend/CLAUDE.md`](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md) | tasks touching `backend/` | the backend rules, see [Backend guidelines](Backend-Guidelines) |
| [`frontend/CLAUDE.md`](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md) | tasks touching `frontend/` | the frontend rules, see [Frontend guidelines](Frontend-Guidelines) |

A task that spans both areas needs all of them. If instructions conflict, `AGENTS.md` wins.

If you use a different agent, point it at these files explicitly — most tools support a
project-level instruction file that can simply include them.

## Hard rules
### The productive database is the default
The back end has **no safe default**. Started without a profile, or with `production`, it connects
to `grafioschtrader` — the real data.

- Always start a development or test back end with an explicit profile:
  `-Dspring-boot.run.profiles=e2e`, or `--spring.profiles.active=e2e` for the jar.
- Verify the JDBC URL in the startup log before running anything destructive.
- Every Spring test class **must** declare `@ActiveProfiles`. Without one, the bootstrap migration
  runs and drops all tables. `test` targets `grafioschtrader_t`, `prod` deliberately targets the
  real database for read-only investigations.

The full table is in [Development](Development#which-database-am-i-pointing-at) and
[Testing](Testing-Grafioschtrader#choosing-the-database-profile-test-vs-prod).

### Do not run the full end-to-end roundtrip on every iteration
`e2eTest.cmd` / `./e2eTest.sh` drops and recreates the test database, starts a back end, runs the
backend integration suite and then the whole Playwright suite. It takes a very long time — among
other reasons because the freshly started back end downloads price data in the background.

When working on a single spec, leave the back end (8080, profile `e2e`) and the front-end dev server
(4200) running and iterate with `npx playwright test e2e/NNN-my-spec.spec.ts`. This only works
because specs are required to be **self-cleaning at the start of the run**, so a leftover from a
failed attempt does not break the retry. Write new specs that way. Reserve the full roundtrip for
final verification. See [Iterating on a single spec](Testing-Grafioschtrader#iterating-on-a-single-spec).

### Never edit generated or shared-by-contract files
- `backend/grafioschtrader-server/src/main/resources/db/migration/gt_ddl.sql` is **generated** by a
  release job. Schema changes go into Flyway migrations only. See
  [Database migrations](Database-Migrations).
- Flyway migrations must be **idempotent**; running one twice must not fail.
- `grafiosch-base` and `grafiosch-server-base` are application-agnostic libraries and must never
  reference a `grafioschtrader-*` class. An agent that "fixes" a compile error by adding such an
  import has broken the module boundary, not fixed anything.

### Build flags
Use `-DskipTests`, not `-Dmaven.test.skip=true`, whenever a `mvn test -pl <module>` follows.
`grafiosch-server-base` publishes its tests as a test-jar; skipping test compilation installs an
empty one and the dependent test sources then fail to compile. See
[Development](Development#first-build).

### Text and encoding
All user interface texts live in four backend `messages*.properties` files, which must be **UTF-8
without BOM**. A guard test decodes them strictly and fails the build on a BOM, an invalid byte or a
replacement character — but an agent that rewrites a whole file with the wrong encoding will corrupt
every German umlaut in it. Prefer targeted edits. See [Internationalization](Internationalization).

### Secrets
Never put credentials into a tracked file, not even temporarily and not in a test fixture. Secrets
are encrypted with Jasypt and read from `application-production.properties`.

## A workflow that works
1. **Write the issue as the specification.** A GT issue with *Problem*, *Solution* and, for anything
   larger, a *Detailed Solution* section is directly usable as an agent prompt. This is the single
   biggest quality lever — see [Contributing](Contributing#proposing-a-change).
2. **Let the agent plan before it edits**, and read the plan. Most bad outcomes are visible in the
   plan, not in the diff.
3. **Verify claims against reality.** Code reading alone has produced confident but wrong statements
   about GT before. A read-only `SELECT` against the database, or a single focused test, settles it.
4. **Review the diff yourself.** Pay particular attention to anything touching the `hold_*` tables,
   transaction processing, or connector semantics — see below.
5. **Run the guards before committing**: the backend build, the NLS and enum guard tests, the
   affected test suite, and the two format checks (`mvn spotless:check`, `npm run format:check`).

## Keeping the instruction files honest
When a convention changes, update the corresponding `CLAUDE.md` **in the same commit** as the code.
A stale instruction file is worse than none: an agent will follow it confidently, and the guard tests
only cover a small fraction of the rules. The same applies to this wiki — if a page here contradicts
a repository file, the repository file is right and the page needs fixing.

## Where agents do well, and where they do not
Reliable with normal review:
- new Playwright specs and backend integration tests,
- NLS key plumbing across the four properties files,
- Flyway migration boilerplate and its idempotent form,
- Javadoc and JSDoc in the house style,
- mechanical refactorings that a guard test covers.

Needs close review, or is better done by hand:
- anything writing to the `hold_*` tables, which only `TransactionJpaRepositoryImpl` maintains and
  which nothing else reconciles,
- transaction processing and the rounding rules around imports,
- data feed connector semantics, where the ground truth is an external website rather than the code,
- performance-sensitive queries.

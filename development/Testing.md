## Testing

This page documents what the two test stacks have in common and how to grow the suites. Test coverage is
intentionally early-stage — these instructions describe the patterns in place today so contributors (human or
AI agent) can add to them as features land.

- Backend: JUnit 6 (Jupiter, version managed by the Spring Boot 4.1 BOM) + Spring Boot Test, with an embedded
  GreenMail SMTP server for integration tests
- Frontend: [Vitest](https://vitest.dev/) for pure-function tests, [Playwright](https://playwright.dev/) for
  end-to-end tests

The fastest way to run everything is the one-command roundtrip `e2eTest.cmd` / `./e2eTest.sh`, which recreates
the test database, starts the backend, runs the backend integration suite and then the whole browser suite.

See also [Development](Development) for the broader development environment setup, and
[Contributing](Contributing) for what is expected before a pull request.

## The two stacks

GT is tested as two independent stacks, each with its own backend module, database, ports and Playwright
config. Almost every concrete value differs between them, so each has its own page:

| | Application stack | Library stack |
| --- | --- | --- |
| Page | [Testing-Grafioschtrader](Testing-Grafioschtrader) | [Testing-Grafiosch](Testing-Grafiosch) |
| What it covers | the whole GT application | `grafiosch-base` + `grafiosch-server-base` alone |
| Backend module | `grafioschtrader-server` | `grafiosch-test-integration` |
| Maven goal | `spring-boot:test-run` | `spring-boot:run` |
| Backend port | 8080 | 8081 |
| Database | `grafioschtrader_t` | `grafiosch_t` |
| Flyway source | `classpath:db/migration/test` | `filesystem:./migration-baseline` |
| Frontend | `npm start` on 4200 | `npm run start:grafiosch` on 4201 |
| Guard endpoint | `/api/gtinfo` | `/api/integration-info` |
| JUnit suite | `ResoureTestSuite` | `ResourceTestSuite` |
| Playwright config | `playwright.config.ts` | `playwright.lib.config.ts` |
| Playwright specs | `frontend/e2e/` | `frontend/e2e/lib/` |
| Roundtrip flag | `./e2eTest.sh` | `./e2eTest.sh --lib` |

Note the spelling of the two suite classes — the application one is `ResoureTestSuite`, with one `c`.

**Both stacks can run at the same time.** No port and no database is shared, so a GT backend on 8080 with its
dev server on 4200 coexists with a library backend on 8081 and its host on 4201. That is what makes it possible
to enter test data through whichever user interface a test needs — see
[Extending the tests from UI-entered data](#extending-the-tests-from-ui-entered-data) below.

### Test databases

Two dedicated MariaDB databases are used, one per stack. Create them once:

```sql
-- Application stack (grafioschtrader-server, JUnit integration tests + main Playwright suite)
CREATE DATABASE grafioschtrader_t;
CREATE USER 'grafioschtrader_t'@'localhost' IDENTIFIED BY 'grafioschtrader_t';
GRANT ALL PRIVILEGES ON grafioschtrader_t.* TO 'grafioschtrader_t'@'localhost';

-- Library stack (grafiosch-test-integration)
CREATE DATABASE IF NOT EXISTS grafiosch_t CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER IF NOT EXISTS 'grafiosch_t'@'localhost' IDENTIFIED BY 'grafiosch_t';
GRANT ALL PRIVILEGES ON grafiosch_t.* TO 'grafiosch_t'@'localhost';

FLUSH PRIVILEGES;
```

Schema and seed data are applied automatically on startup by Flyway, from a different location per stack — see
the two stack pages for the details.

Tests do not auto-clean between runs. The normal way to get a clean slate is to drop and recreate the database
— the grants above survive `DROP DATABASE`, which is why the E2E orchestrator can do this on every run:

```sql
DROP DATABASE grafioschtrader_t;
CREATE DATABASE grafioschtrader_t;
```

Flyway's own clean goal is an alternative:

```bash
cd backend
mvn -pl grafioschtrader-server flyway:clean \
    -Dflyway.url=jdbc:mariadb://localhost:3306/grafioschtrader_t \
    -Dflyway.user=grafioschtrader_t \
    -Dflyway.password=grafioschtrader_t \
    -Dflyway.cleanDisabled=false
```

### Mail: MailHog and GreenMail

The two mail paths are easy to confuse, and only one of them needs an external service:

| | Used by | Port |
| --- | --- | --- |
| **MailHog** (or Mailpit with its MailHog-compatible API) | the Playwright suites and interactive registration in the browser | SMTP 1025, HTTP API 8025 |
| **GreenMail**, embedded in the JVM | the backend JUnit integration suites of both stacks | SMTP 3025 |

```bash
docker run -d -p 1025:1025 -p 8025:8025 mailhog/mailhog
```

The browser flows pick the registration token out of MailHog, so it must be running before any Playwright run
and before registering a user by hand at `http://localhost:8025`. Backend suites need nothing.

### Vitest (unit / pure-function tests)

```bash
cd frontend
npm test            # one-shot
npm run test:watch  # watch mode
```

Specs live next to source code as `src/**/*.spec.ts`. Per the current convention, Vitest is limited to **pure
functions** (helpers, validators) — no DOM or component testing. Component behaviour is covered by Playwright
instead.

### Formatting

```bash
cd frontend
npm run format:check
```

Reports without writing; `npm run format` fixes what it finds. The backend counterpart is
`cd backend && mvn spotless:check`. See the [Coding guidelines](Coding-Guidelines#formatting).

### The `d` / `i` / `e` tag column

Rows in the exported CSV/JSON fixtures carry a routing tag in their last field, which keeps the JUnit and
Playwright suites from fighting over the same records:

| Tag | Meaning |
| --- | --- |
| `d` | **dumped** into the Flyway test data — the row already exists when the database is bootstrapped |
| `i` | exercised by the **JUnit** integration tests, which create it via REST |
| `e` | exercised by the **Playwright** E2E suite, which creates it through the UI |

A spec or test filters the fixture by its own tag, so both suites can share one exported file without creating
duplicates. Both stacks use the convention, including their `testdata/users.csv` files; the application stack
additionally uses `ec` and `er` for the two users of the read-access sharing specs, which `auth.setup.ts`
deliberately does not register because those specs create them themselves.

## Extending the tests from UI-entered data

The usual way a new test is born is not by writing a fixture by hand. It is: bring the test database into a
usable state, enter or import the scenario through the **user interface**, then export what was created into a
fixture and write the test that replays it. The steps below are the same for both stacks; the concrete commands
and paths differ, and are linked per step.

### 1. Bring the database to a known state

Either run the full roundtrip once (`e2eTest.cmd` / `./e2eTest.sh`, or `--lib` for the library stack), or reuse
a `grafioschtrader_t` that a previous roundtrip already populated.

> **Do not re-run the full roundtrip while iterating.** It takes very long, among other reasons because the
> freshly started backend downloads price data in the background. Reserve it for final verification before
> committing.

### 2. Start the user interface and enter the data

Start the backend and the dev server of the stack you are extending and work through the UI as a normal user:

- application stack → [Launching the application UI](Testing-Grafioschtrader#launching-the-application-ui)
- library stack → [Launching the library UI](Testing-Grafiosch#launching-the-library-ui)

Both can be up at once, so there is no need to stop one to work on the other.

### 3. Export the data into a fixture

Export **read-only** from the test database into a committed fixture file.

**Where it goes.** A fixture built this way is hand-authored data and belongs in
`backend/grafioschtrader-server/src/test/resources/testdata/`, next to `portfolios.json`, `watchlists.json`,
`derived-securities.json`, `currencypair.csv` and `taskdatachange.csv`.

> **Never put it in `testdata/generated/`.** That directory is wiped on every run of the maintainer's `nv.bat`
> and regenerated from the **production** `grafioschtrader` database. Data typed into `grafioschtrader_t` does
> not exist in production, so a fixture placed there would disappear at the next regeneration.

**How to export it.** There is no generic table-to-fixture tool; copy whichever of the two existing patterns
fits:

- A **Node script under `scripts/`** taking `--user`, `--password`, `--database` and `--out`, resolving the
  client via `GT_MYSQL_BIN` → `mariadb` → `mysql`. `scripts/export-generic-connectors.mjs` is the reference for
  producing nested JSON whose property names match the REST serialization;
  `scripts/check-hold-tables.mjs` is the reference for a strictly read-only DB script.
- A **double-opt-in Java test** when the export needs decryption or entity logic that only the running
  application has. `ConnectorApiKeyCsvExportTest` is the reference: `@ActiveProfiles("prod")`, guarded by
  `assumeTrue(Boolean.getBoolean("gt.export.apikeys"))` so a blanket test run can never trigger it, and it logs
  counts rather than values.

**What the file should look like:**

- **Pipe-delimited CSV** for flat rows — `OPTIONALLY ENCLOSED BY '"'`, `\N` for NULL. **JSON** when the record
  is nested (portfolios → accounts → trading periods) or when a field is itself multi-line, such as the
  `ruleYaml` of a trading calendar rule set.
- **Reference by natural key, never by id.** ISIN plus currency, MIC, from/to currency, nickname, account or
  security name. Ids differ between databases; `trading_calendar_rule_set.json` resolves its self-referencing
  foreign key to the parent's *name* for exactly this reason.
- **The last field is the `e2e` routing tag** described above, so one file can feed both suites.

### 4. Decide where the new test slots into the existing order

Both suites are order-dependent, and in different ways. Many tests consume rows that earlier tests created, so
a new test has to be placed where its prerequisites already exist.

**JUnit.** The application suite `ResoureTestSuite` pins the order explicitly with `@SelectClasses`:

```text
UserResourceTest → UserEntityChangeLimitRessourceTest → ImportTransactionPlatformResourceTest
→ TradingPlatformPlanResourceTest → StockexchangeResourceTest → TradingCalendarRuleSetResourceTest
→ AssetclassResourceTest → SecurityResourceTest → PortfolioResourceTest → TransactionResourceTest
→ WatchlistResourceTest → TaskDataChangeResourceTest
```

Insert the new class at the position where everything it needs already exists. Such a class **fails when run
standalone** — that is expected, not a bug; run it through the suite. The library suite `ResourceTestSuite`
works the same way, with `UserResourceTest` first.

**Playwright.** Both configs run with `workers: 1` and no explicit ordering list, so the execution order *is*
the lexicographic filename order. Specs carry a three-digit prefix in **steps of five** (`005`, `010`, `012`,
`015`, …). Pick the next free number that puts the spec after whatever creates its prerequisites and before the
teardown specs `844` and `888`. The gaps are deliberate: a new spec can slot in as `042` between `040` and
`045` without renaming its neighbours. Do not repeat the number in the `test.describe` title.

**Across the two suites.** The JUnit suite seeds the baseline that the Playwright specs assume — users,
trading-platform plans, import-platform rows, stock exchanges, asset classes. Run it to completion **before**
the browser suite; the orchestrator enforces this order, and it matters just as much when starting things by
hand.

**What a new test must not break.** A later spec may depend on rows this one creates, so deleting data in
teardown is only safe in the `844` / `888` range. Everything else should clean up only what it owns.

### 5. Write the test against the fixture

Filter the fixture by the tag that belongs to the suite you are writing for. The best worked example is
`trading_calendar_rule_set.json`, the one fixture consumed from both sides:

- **JUnit** — `TradingCalendarRuleSetResourceTest` reads the file with Jackson into a
  `record RuleSetSeed(String mic, String name, String ruleYaml, String extendsName, String e2e)` annotated
  `@JsonIgnoreProperties(ignoreUnknown = true)`, feeds `@ParameterizedTest` from a `@MethodSource` that filters
  `"i".equals(r.e2e())`, and throws `IllegalStateException` when the file is missing.
- **Playwright** — `070-create-trading-calendar-rule-set.spec.ts` reads the same file with `fs.readFileSync` +
  `JSON.parse` and filters `r.e2e === 'e'`. When the file is missing it logs a warning and returns `[]`, so
  collection degrades to zero tests instead of breaking the run.

Fixtures live in the backend tree and are reached from the frontend with
`path.resolve(__dirname, '../../backend/…')` — there are no fixture files under `frontend/e2e/`.

**Write the spec to be self-cleaning and repeatable.** It must delete — or delete and recreate — the data it
creates, and do so **at the start** of the run, so leftovers from a previous failed run cannot break the retry.
That is what lets a spec be executed over and over against the same database while it is still buggy.

### 6. Iterate on the single test

Re-run only what you are working on, against a backend and dev server that stay up:

```bash
cd frontend
npx playwright test e2e/NNN-my-spec.spec.ts --project=grafioschtrader-e2e --no-deps
```

`--no-deps` skips the user-registration setup project, which has nothing to do against an already-populated
database. For the backend, run the single class through its suite, or on its own if it has no prerequisites.
Details and the drop-and-recreate fallback are on
[Iterating on a single spec](Testing-Grafioschtrader#iterating-on-a-single-spec).

## Continuous integration

Today only the Angular production build runs in CI (`.github/workflows/angular.yml`). Backend tests, Vitest and
Playwright are not yet wired into GitHub Actions — they run locally only. Adding CI workflows for the test
suites is an open follow-up.

## Growing the test suite

The current tests are deliberately the start of broader coverage rather than a complete suite. New tests should
follow the patterns already established:

- Backend REST: extend `BaseIntegrationTest` and use `RestTestClient` via the `authenticatedClient(nickname)`
  helper.
- Backend pure logic: plain JUnit tests, no Spring context.
- Backend Spring-context tests: always declare `@ActiveProfiles` explicitly — see
  [Choosing the database profile](Testing-Grafioschtrader#choosing-the-database-profile-test-vs-prod).
- Frontend pure functions: add a `*.spec.ts` file next to the source.
- Frontend behaviour: extend the Playwright suite. Use the next free three-digit number in steps of five, place
  it correctly in the run order, make the spec **self-cleaning at the start of the run**, and skip rather than
  fail when an optional fixture is missing.

Contributions from AI agents (e.g. [Claude Code](https://www.anthropic.com/claude-code)) are encouraged to add
tests as part of feature work — both as regression safety and as machine-readable behaviour documentation that
future agents can rely on. Before letting an agent loose on the test suite, read
[AI-assisted development](AI-Assisted-Development); it lists the rules that protect the productive database and
explains why the full end-to-end roundtrip must not be run on every iteration.

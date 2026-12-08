## Testing-Grafioschtrader

The application stack: `grafioschtrader-server`, the database `grafioschtrader_t`, the backend on port 8080 and
the Angular dev server on 4200. This is where the great majority of the tests live.

For what the two stacks have in common — creating the databases, MailHog vs GreenMail, Vitest, the `d`/`i`/`e`
tag column, and the workflow for turning UI-entered data into a fixture and a test — see [Testing](Testing).
The library stack is on [Testing-Grafiosch](Testing-Grafiosch).

### Launching the application UI

Start the backend and the dev server when you want to work in the application by hand — to enter or import the
data for a new test, or to reproduce something a spec does:

```bash
# backend — port 8080, database grafioschtrader_t
cd backend
mvn -pl grafioschtrader-server spring-boot:test-run -Dspring-boot.run.profiles=e2e

# frontend — port 4200, proxies /api to 8080 via proxy.conf.json
cd frontend
npm start
```

Confirm you are on the right database before touching anything: `GET http://localhost:8080/api/gtinfo` is
public and reports the active profile and the database name. It must say `grafioschtrader_t`.

> **Use `spring-boot:test-run`, not `spring-boot:run`.** The `test-run` goal starts the backend with the **test
> runtime classpath**, so the squashed schema and seed data under `src/test/resources/db/migration/test/` are
> visible to Flyway. The `e2e` profile points Flyway at `classpath:db/migration/test`, which is what lets
> Playwright and the JUnit integration tests share one `grafioschtrader_t` and one migration history, with no
> conflict against the production migration chain. Started with plain `spring-boot:run`, Flyway finds nothing
> there.

The `e2e` profile is defined in
[application-e2e.properties](//github.com/grafioschtrader/grafioschtrader/blob/master/backend/grafioschtrader-server/src/main/resources/application-e2e.properties).
Besides the datasource and the MailHog mail settings it disables request rate limiting
(`gt.limit.request=false`) and the startup price-update task (`gt.startup.price.update.task=false`).

The library stack uses different ports and a different database, so both can be up at the same time — see
[Launching the library UI](Testing-Grafiosch#launching-the-library-ui).

### Choosing the database profile: `test` vs `prod`

Every Spring-context test (`@SpringBootTest(classes = GTforTest.class)`) **must** declare an explicit
`@ActiveProfiles`. There is **no safe default**: a test with no profile resolves to the `production` profile
and the **real `grafioschtrader` database**, while Flyway still runs the destructive test bootstrap
(`V1__schema.sql` drops every table). Running such a test wipes live data — this is not theoretical, it has
happened.

| Annotation | Database | Flyway |
| --- | --- | --- |
| `@ActiveProfiles("test")` | `grafioschtrader_t` | runs the bootstrap (`V1__schema.sql` + `V2__testdata.sql`) — the normal isolated test DB |
| `@ActiveProfiles("prod")` | real `grafioschtrader` | **disabled** (`spring.flyway.enabled=false`) — no migration runs at all |

- Use **`test`** for almost everything — it is the isolated, reproducible database that gets dropped and
  re-seeded by the bootstrap migrations.
- Use **`prod`** only for **read-only** tests that need real data: the `*PdfReaderTest` import-template checks,
  connector tests that need real API keys (`AlphaVantageFeedConnectorTest`), and the API-key export utility
  described under [Connector API keys](#connector-api-keys). It requires `JASYPT_ENCRYPTOR_PASSWORD` to be set
  (the `grafioschtrader` password is inherited as `ENC(...)` from `application.properties`). The `prod` profile
  is defined in `backend/grafioschtrader-server/src/test/resources/application-prod.properties` and is distinct
  from the runtime `production` profile.

> **Why no profile is dangerous.** `GTforTest` pins `application-test.properties` via `@PropertySource`, but
> that only *loads the file* — it does **not** *activate the `test` profile*. With no `@ActiveProfiles`, the
> datasource still resolves to `grafioschtrader` (from `application.properties`, which outranks
> `@PropertySource`) while the Flyway location resolves to the destructive `db/migration/test`. Real DB +
> destructive bootstrap = data loss.

> **`prod` does not reset the database.** With Flyway disabled there is no clean slate, so any test that
> creates/updates/deletes rows will mutate real data. Restrict `prod` to read-only tests; run write-heavy tests
> under `test`.

> **Pre-run check.** In the Spring Boot startup banner, confirm the active profile and the
> `Database: jdbc:mariadb://…` line. For `test` it must be `grafioschtrader_t`; for `prod` it must be
> `grafioschtrader` with **no** `Migrating schema … to version "1 - schema"` lines. If a test prints
> `The following 1 profile is active: "production"` and connects to `grafioschtrader`, **stop it immediately**
> — it is about to wipe the database.

### Test categories

- **Unit tests** — Pure JUnit, no Spring context, no database. Examples: `StandingOrderDateComputeTest`,
  `ImportTransactionPosRoundingTest` and lightweight calendar utilities. These are fast and have no external
  dependencies.

- **Integration tests** — Extend
  [`BaseIntegrationTest`](//github.com/grafioschtrader/grafioschtrader/blob/master/backend/grafioschtrader-server/src/test/java/grafioschtrader/rest/BaseIntegrationTest.java).
  They start the full Spring Boot context on a random port, run Flyway against `grafioschtrader_t`, and
  exercise REST endpoints via `RestTestClient` with JWT-authenticated helpers. Outgoing mail goes to an
  **embedded GreenMail SMTP server on port 3025** — no external mail service is required. Examples:
  `UserResourceTest`, `StockexchangeResourceTest`, `AssetclassResourceTest`, `SecurityResourceTest`,
  `GlobalParameterResourceTest`, `TradingCalendarRuleSetResourceTest`, `TaskDataChangeResourceTest`,
  `DeleteALLDataTest`.

  Several of these classes are **order-dependent** — later tests assume rows created by earlier ones. They are
  grouped into the JUnit suite
  [`ResoureTestSuite`](//github.com/grafioschtrader/grafioschtrader/blob/master/backend/grafioschtrader-server/src/test/java/grafioschtrader/rest/ResoureTestSuite.java),
  which is the canonical way to run the REST integration tests. The suite also seeds `grafioschtrader_t` with
  the baseline data that the Playwright E2E flow later relies on, so it is the natural hand-off point between
  the backend integration run and an E2E run.

- **Round-trip fixture tests** — `exportcsv/TransactionCsvExportRoundTripTest` and
  `receipt/TransactionReceiptRoundTripTest` export transactions and then re-parse the result through the real
  import templates in `src/test/resources/testdata/import_template/`, asserting the parsed values equal the
  source transaction. They guard the export format and the import templates against drifting apart.

- **Connector / data-feed tests** — Located under
  `backend/grafioschtrader-server/src/test/java/grafioschtrader/connector/`. Many of these call **live external
  services** (Yahoo, ECB, DivvyDiary, etc.) and use `assumeTrue(...)` to skip when a connector is unconfigured
  or the API is unreachable. These should be run **individually** — see [Run commands](#run-commands) below. A
  blanket `mvn test` is not a useful workflow here: at any given moment at least one upstream API is typically
  rate-limiting, timing out, or returning a changed payload, so a full run will almost always report a
  connector failure unrelated to the code under change. Connectors that need credentials are covered under
  [Connector API keys](#connector-api-keys).

- **Specialised tests** — PDF reader, repository data-verification and report tests, plus the `calendar/`,
  `instrument/` and `task/` groups. Mostly Spring-context tests, narrower in scope than the REST integration
  tests.

### Run commands

Run from the `backend/` directory.

**The canonical entry point is `ResoureTestSuite`.** It is a JUnit
[`@Suite`](https://junit.org/junit5/docs/current/api/org.junit.platform.suite.api/org/junit/platform/suite/api/Suite.html)
that pins the execution order of the REST integration tests that depend on one another
(`UserResourceTest` → `UserEntityChangeLimitRessourceTest` → `ImportTransactionPlatformResourceTest` →
`TradingPlatformPlanResourceTest` → `StockexchangeResourceTest` → `TradingCalendarRuleSetResourceTest` →
`AssetclassResourceTest` → `SecurityResourceTest` → `PortfolioResourceTest` → `TransactionResourceTest` →
`WatchlistResourceTest` → `TaskDataChangeResourceTest`). Running these classes individually — or letting JUnit
pick an order — will fail because later tests rely on data created by earlier ones. Always invoke them through
the suite:

```bash
# Recommended: run the ordered REST integration suite
mvn -pl grafioschtrader-server test -Dtest=ResoureTestSuite

# Just the server module — not recommended in day-to-day work, see the note below
mvn -pl grafioschtrader-server test

# A single non-suite test class (unit / specialised tests, or for debugging in isolation)
mvn -pl grafioschtrader-server test -Dtest=StandingOrderDateComputeTest

# A single test method
mvn -pl grafioschtrader-server test -Dtest=UserResourceTest#createUserForVerification
```

> **Do not run `mvn test` at the repository level.** A blanket run pulls in the connector / data-feed tests, and
> those talk to live external APIs — at least one will almost always fail or be rate-limited at any given
> moment. Run connector tests one class at a time with `-Dtest=<ClassName>` when you specifically need to
> validate a connector change.

When adding a class to the suite, place it where its prerequisites already exist — see
[Deciding where a new test slots into the existing order](Testing#4-decide-where-the-new-test-slots-into-the-existing-order).

### Useful annotations

Integration test classes typically combine:

```java
@SpringBootTest(classes = GTforTest.class, webEnvironment = WebEnvironment.RANDOM_PORT)
@AutoConfigureRestTestClient
@ActiveProfiles("test")
```

Non-REST Spring-context tests (PDF reader, data-verification, report and connector tests) carry
`@SpringBootTest` and `@ActiveProfiles` directly. **Always pick a profile explicitly** — see
[Choosing the database profile](#choosing-the-database-profile-test-vs-prod):

```java
@SpringBootTest(classes = GTforTest.class)
@ActiveProfiles("prod")   // real grafioschtrader, Flyway disabled — read-only tests only;
                          // use "test" for grafioschtrader_t (the usual choice)
public class SwissquotePdfReaderTest extends PdfReaderTest { … }
```

Test users (`admin`, `alledit`, `user`, `limit1`, `limit2`) and the `authenticatedClient(nickname)` helper are
defined on `BaseIntegrationTest` / `RestTestHelper` and are inherited by every subclass. They come from
`src/test/resources/testdata/users.csv`, all with password `A123abcd`.

#### Why `classes = GTforTest.class`?

[`GTforTest`](//github.com/grafioschtrader/grafioschtrader/blob/master/backend/grafioschtrader-server/src/main/java/grafioschtrader/test/start/GTforTest.java)
is a dedicated, lightweight Spring Boot entry point used **only by tests**. It bootstraps the same entity scan
(`grafiosch.entities`, `grafioschtrader.entities`) and `@EnableAsync` as the production application, but
deliberately differs from
[`GrafioschtraderApplication`](//github.com/grafioschtrader/grafioschtrader/blob/master/backend/grafioschtrader-server/src/main/java/grafioschtrader/GrafioschtraderApplication.java)
in four ways:

- **No Tomcat connector bean.** The production class declares a `TomcatServletWebServerFactory` with fixed
  HTTP / AJP ports (8080 / 9090), which would conflict with `WebEnvironment.RANDOM_PORT` and with parallel test
  runs.
- **No `@EnableScheduling`.** The scheduled EOD quote, dividend and calendar jobs do not start during tests, so
  the suite stays hermetic and does not hit external services on its own. Neither does the catch-up of missed
  daily jobs, which `application-test.properties` also switches off with `gt.schedule.catchup=false`.
- **GTNet is excluded from component scanning.** Filters on the `@ComponentScan` drop
  `grafiosch.gtnet.handler.*` and `grafiosch.gtnet.GTNetLifecycleListener` so the peer-network lifecycle does
  not boot inside the test context.
- **`application-test.properties` is pinned via `@PropertySource`.** This loads the file's properties as a
  low-precedence source (so the GreenMail and bandwidth-limit settings are available), but it **does not
  activate the `test` profile**. A test that omits `@ActiveProfiles` is therefore *not* protected — its
  datasource still resolves to the real `grafioschtrader`, and Flyway to the destructive `db/migration/test`
  bootstrap. Every `GTforTest` test must declare an explicit `@ActiveProfiles`; see
  [Choosing the database profile](#choosing-the-database-profile-test-vs-prod).

`BaseIntegrationTest` already carries
`@SpringBootTest(classes = GTforTest.class, webEnvironment = RANDOM_PORT)`, so REST integration tests that
extend it inherit this configuration automatically and do not need to repeat the annotation.

## Generated test fixtures

Much of the test data is not written by hand — it is exported from the maintainer's own **production** database
and **committed**, so a contributor needs nothing extra to run the tests.

| Fixture | Consumed by |
| --- | --- |
| `src/test/resources/db/migration/test/V1__schema.sql` | Flyway bootstrap — schema only (no data) |
| `src/test/resources/db/migration/test/V2__testdata.sql` | Flyway bootstrap — roles, globalparameters, MIC maps, the system user `id_user=0`, UDF metadata and a selection of securities with their history quotes. Stored via git-lfs |
| `src/test/resources/testdata/generated/*.csv` | `@CsvFileSource` parameterized REST tests: `StockexchangeResourceTest`, `AssetclassResourceTest`, `SecurityResourceTest`, `TradingPlatformPlanResourceTest`, `ImportTransactionPlatformResourceTest` |
| `src/test/resources/testdata/generated/*.json` | `TradingCalendarRuleSetResourceTest`, the trading-calendar spec and the generic-connector spec |
| `src/test/resources/testdata/*.csv`, `*.json`, `import_template/` | hand-authored, **not** generated |

The generated files are refreshed by a local script on the maintainer's machine, which is deliberately **not**
part of the repository (it holds database credentials). Contributors never need to run it; they consume the
committed result.

> **The two directories are not interchangeable.** Everything under `testdata/generated/` is **deleted and
> rebuilt from the production database** on every regeneration run. Anything hand-authored — including a
> fixture exported from `grafioschtrader_t` after entering data through the UI — must live one level up in
> `testdata/`, which the regeneration never touches. See
> [Extending the tests from UI-entered data](Testing#extending-the-tests-from-ui-entered-data).

## Connector API keys

Some data-feed connectors need a provider API key. These live in the `connector_apikey` table and are
**encrypted at rest** by the entity itself (`ConnectorApiKey.setApiKey()` encrypts, `getApiKey()` decrypts,
keyed by `JASYPT_ENCRYPTOR_PASSWORD`).

The keys are **not** created by any backend test and are not part of any committed fixture. In
`grafioschtrader_t` they are created by the Playwright spec `frontend/e2e/005-connector-api-key.spec.ts`, which
runs first in the E2E suite and enters each key through the admin UI — so the keys are stored exactly the way
the application stores them.

Its fixture is `backend/grafioschtrader-server/src/test/resources/local-seed/connector_apikey.csv`, a
pipe-delimited `idProvider|apiKey|subscriptionType` file holding the keys in **plaintext** (the dialog submits
a plain value which the backend then encrypts). The whole `local-seed/` directory is git-ignored for that
reason — it is the one place under `src/test/resources` that contains usable credentials.

**Without the file, everything skips cleanly** — the normal state for contributors and for CI:

- the Playwright spec skips both of its tests;
- the API-key connector tests running against `grafioschtrader_t` skip via `assumeTrue(connector.isActivated())`:
  `FinnhubConnectorTest`, `EodHistoricalDataConnectorTest`, `StockDataFeedConnectorTest`,
  `FredFeedConnectorTest`.

`AlphaVantageFeedConnectorTest` is the exception: it runs under `@ActiveProfiles("prod")` and therefore reads
the keys of the real database, independent of the fixture. That is the pattern to follow for any connector test
that needs a genuine key.

### Producing the CSV (maintainers)

A maintainer exports their own keys with a dedicated test class. It runs under `@ActiveProfiles("prod")` —
read-only against the real database, Flyway disabled — and reuses the entity's own encryptor to decrypt, so no
key material has to be handled manually:

```bash
cd backend
mvn -pl grafioschtrader-server test -Dtest=ConnectorApiKeyCsvExportTest -Dgt.export.apikeys=true
```

`JASYPT_ENCRYPTOR_PASSWORD` must be set — it is what decrypts the keys. The export is opt-in twice over:
without `-Dgt.export.apikeys=true` and without the password the test skips, so a blanket test run can never
touch the real database through it. It logs only the number of exported keys, never a key value. This class is
also the reference pattern for any other export that has to go through the running application rather than
through SQL.

> **One-time Flyway note.** Earlier versions seeded these keys through a Flyway Java migration
> `V3__seed_connector_apikey`, which has been removed. A `grafioschtrader_t` that still has version `3` in its
> `flyway_schema_history` will fail Flyway validation on the next start with *"Detected applied migration not
> resolved locally: 3"*. Recreating the database fixes it — which the E2E orchestrator does on every run
> anyway. If you want to keep an existing database, set `spring.flyway.ignore-migration-patterns=*:missing`
> instead.

## Playwright (end-to-end)

### One command

From the repository root, `e2eTest.cmd` (Windows) or `./e2eTest.sh` (Linux/macOS/Git Bash) runs the complete
roundtrip. Both are thin wrappers around
[`scripts/e2e-test.mjs`](//github.com/grafioschtrader/grafioschtrader/blob/master/scripts/e2e-test.mjs), whose
header is the authoritative documentation.

```bash
./e2eTest.sh          # application suite
./e2eTest.sh --lib    # library suite
./e2eTest.sh --all    # application suite first, then the library suite
```

The application suite performs, in order:

1. Check that MailHog is reachable (SMTP 1025, HTTP API 8025) — exit if not.
2. Refuse to continue if port 8080 is already open — dropping the database under a live backend is not safe.
3. `DROP` + `CREATE` the database `grafioschtrader_t`; Flyway rebuilds it on backend startup.
4. Start `grafioschtrader-server` on port 8080 with the `e2e` profile.
5. Poll `/api/gtinfo` until it reports `databaseName: grafioschtrader_t`.
6. Ensure a frontend dev server on port 4200 — reused if one is already running, otherwise started with
   `npm start`.
7. Run the backend integration suite `ResoureTestSuite`, which seeds the baseline data.
8. Run the Playwright suite.

The backend, and any dev server the script started itself, are stopped again at the end — also on failure or
Ctrl+C. A dev server that was already running is left untouched. The test phases are data-driven
(`SUITES[...].testPhases`), so further backend/Playwright phases can be interleaved later.

**Prerequisites**

- MariaDB on `localhost:3306`, with the grants from [Test databases](Testing#test-databases) so the script may
  drop and recreate its database.
- **MailHog** — or Mailpit with its MailHog-compatible API — on SMTP `1025` and HTTP `8025`:
  ```bash
  docker run -d -p 1025:1025 -p 8025:8025 mailhog/mailhog
  ```
- Maven and Node/npm on the `PATH`, and `npm install` done in `frontend/`.
- Ports 8080 (application) resp. 8081 (library) free — the script refuses to drop a database while a backend
  might still hold connections to it.
- Playwright browsers installed (`npx playwright install chromium`); needed again after a Playwright version
  bump.

**Environment overrides** — `GT_MYSQL_BIN` (path to the `mariadb`/`mysql` CLI), `E2E_BACKEND_URL`,
`LIB_E2E_BACKEND_URL`, `LIB_E2E_MAIL_API_URL`. All of them are inherited by the Playwright child processes.

Note: the **backend integration tests do not use MailHog** — they use embedded GreenMail on port 3025. MailHog
is only needed by the Playwright flows.

### Iterating on a single spec

**Do not run the full roundtrip on every iteration.** It takes very long, among other reasons because the
freshly started backend downloads price data in the background. When adding or fixing a single spec:

1. Leave the backend (port 8080, `e2e` profile, database `grafioschtrader_t`) and the frontend dev server
   (port 4200) running from a previous roundtrip or a manual start.
2. Run only the affected spec:
   ```bash
   cd frontend
   npx playwright test e2e/NNN-my-spec.spec.ts --project=grafioschtrader-e2e --no-deps
   ```
   `--no-deps` skips the `setup` project, which only registers users and has nothing to do against an
   already-populated database.
3. Re-run just that spec until it is green.

**Write new specs to be self-cleaning and repeatable.** A spec must clean up — or delete and then recreate —
the data it creates, and it must do so **at the start** of the run, so leftovers from a previous failed run
cannot break the retry. This way a spec can be executed repeatedly against the same database while it is still
buggy, with no database reset in between.

**Fallback when the database is too polluted**: `DROP DATABASE grafioschtrader_t; CREATE DATABASE
grafioschtrader_t;`, restart the backend on the `e2e` profile (Flyway rebuilds schema and test data), clear
`frontend/e2e/.auth/`, then re-run the single spec — still no full roundtrip needed.

Reserve the full `e2eTest.cmd` / `e2eTest.sh` run for final verification before committing, or when explicitly
asked.

### Manual start and npm scripts

```bash
cd frontend
npm run e2e            # headless run of all E2E specs
npm run e2e:headed     # same, with the browser UI visible
npm run e2e:setup      # only the auth setup (registers the users, verifies via MailHog, creates tenants)
npm run e2e:tests      # the E2E specs only (skips setup if credentials are cached)
```

Started by hand, the backend must use the `e2e` profile via `spring-boot:test-run` — see
[Launching the application UI](#launching-the-application-ui) for the command and the reason.

Don't run JUnit integration tests and Playwright simultaneously; they share `grafioschtrader_t`.

> **Run order matters: integration suite → E2E.** The Playwright specs assume baseline data (users,
> trading-platform plans, import-platform rows, stock exchanges, asset classes) that `ResoureTestSuite` creates
> in `grafioschtrader_t`. The orchestrator enforces this order; when starting things by hand, always run
> `ResoureTestSuite` **to completion** first.

### Spec layout and ordering

Specs live in `frontend/e2e/` and target `http://localhost:4200`.

- `playwright.config.ts` runs with `workers: 1`, so the execution order is simply the lexicographic filename
  order. A `setup` project (`auth.setup.ts`) is a dependency of the main `grafioschtrader-e2e` project.
- Spec files carry a **three-digit prefix in steps of five** — `005`, `010`, `012`, `015`, `025`, … The gaps
  are deliberate: a new spec slots in as `042` between `040` and `045` without renaming its neighbours. Do not
  repeat the number in the `test.describe` title.
- `005-connector-api-key` runs first; `844-delete-watchlist` and `888-delete-portfolio` are the teardown specs
  and run last. Deleting shared data is only safe in that range.
- `e2e/global.setup.ts` is a safety net: it calls `/api/gtinfo` and aborts the whole run — before any browser
  context is created — unless the backend reports database `grafioschtrader_t`.
- Files that are helpers rather than specs end in `.helpers.ts` and are not collected as tests.

[`frontend/e2e/README.md`](//github.com/grafioschtrader/grafioschtrader/blob/master/frontend/e2e/README.md)
documents each spec individually — what it creates, how it cleans up and how to run it on its own. It is the
place to look before adding a spec next to an existing one.

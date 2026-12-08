## Testing-Grafiosch

The library stack: `grafiosch-test-integration`, the database `grafiosch_t`, the backend on port 8081 and the
`grafiosch-host` Angular application on 4201. It exists to test the two reusable modules `grafiosch-base` and
`grafiosch-server-base` **without** Grafioschtrader, and it doubles as the reference consumer — it shows
concretely which classes an application built on those modules has to supply for itself.

For what the two stacks have in common — creating the databases, MailHog vs GreenMail, Vitest, the `d`/`i`/`e`
tag column, and the workflow for turning UI-entered data into a fixture and a test — see [Testing](Testing).
The application stack is on [Testing-Grafioschtrader](Testing-Grafioschtrader).

### What the module provides

An application built on the reusable modules must supply at least these four pieces; this module contains one
example of each, which is why it is worth reading before extending the library:

| Piece | Here |
| --- | --- |
| A concrete `TenantBase` subclass with its repository and resource | `integration/entities/Tenant`, `integration/repository/Tenant*`, `integration/rest/TenantResource` |
| Spring Security wiring including the stateless login filter | `integration/security/SecurityIntegrationConfig` |
| A message source over the library bundles | `integration/config/IntegrationMessageConfig` |
| **JPA auditing** — without it every insert into an audited table fails with `Column 'created_by' cannot be null` | `integration/config/IntegrationJpaConfig` |

On the frontend side the equivalent list is in
[`frontend/CLAUDE.md`](//github.com/grafioschtrader/grafioschtrader/blob/master/frontend/CLAUDE.md): the
`grafiosch-host` application supplies the dialog handler, the after-login handler, at least one main-tree
contributor, the tenant page, and the route table.

### Launching the library UI

```bash
# backend — port 8081, database grafiosch_t
cd backend
mvn -pl grafiosch-test-integration spring-boot:run -Dspring-boot.run.profiles=e2e

# frontend — port 4201, proxies /api to 8081 via proxy.grafiosch-host.conf.json
cd frontend
npm run start:grafiosch
```

Confirm the target before touching anything: `GET http://localhost:8081/api/integration-info` is public and
reports the active profiles and the database name. It must say profile `e2e` and database `grafiosch_t`.

> **`-Dspring-boot.run.profiles=e2e` is not optional.** Without it the module falls back to its own
> `application.properties`, which is **port 8080 and database `grafiosch`** — it collides with a running
> Grafioschtrader backend and points at the wrong database. Only `application-e2e.properties` sets port 8081,
> the `grafiosch_t` datasource, the Flyway baseline location and the MailHog mail settings.

The `-pl` works from any directory: the module pom pins `<workingDirectory>` to the module basedir, which is
what makes the relative Flyway location `filesystem:./migration-baseline` resolve no matter where `mvn` was
started.

The application stack uses different ports and a different database, so both can be up at the same time — see
[Launching the application UI](Testing-Grafioschtrader#launching-the-application-ui).

If the reactor has not been built yet:

```bash
cd backend
mvn clean install -DskipTests
```

> **Use `-DskipTests`, never `-Dmaven.test.skip=true`.** `grafiosch-server-base` publishes its `src/test/java` as
> a test-jar — the shared registration/login fixture in `grafiosch.test.rest` — and this module and
> `grafioschtrader-server` depend on it. `-Dmaven.test.skip=true` produces no test-jar while Maven still resolves
> the test classpath, so the build stops with `Could not find artifact grafioschtrader:grafiosch-server-base:jar:tests`.

### Test database and migration baseline

`grafiosch_t` is migrated from `backend/grafiosch-test-integration/migration-baseline/`, a plain filesystem
location rather than a classpath one:

| File | Origin |
| --- | --- |
| `V0_10_0__init.sql` | **generated** — the schema of the shared tables plus reference data for `globalparameters` and `role` |
| `V0_10_1__portable_e2e_compat.sql` | manual — relaxes `tenant.tenant_kind_type` / `tenant.currency`, adds `tenant_access` and `home_tenant_read_only` |
| `V0_10_2__allow_unauthenticated_registration.sql` | manual — makes `user.created_by` / `user.last_modified_by` nullable |
| `V0_10_3__null_gtnet_my_entry_id.sql` | manual — repairs `g.gnet.my.entry.id` |

The directory sits **outside** `src/main/resources` on purpose, so it never reaches the classpath of an
application that consumes the library. `spring.flyway.validate-on-migrate` is `false` because `V0_10_0__init.sql`
is a regenerated snapshot whose checksum legitimately changes; `fail-on-missing-locations` is `true` so a moved
or mistyped location fails loudly instead of leaving an empty schema behind.

Creating the database and user is covered under [Test databases](Testing#test-databases).

### Test users

`backend/grafiosch-test-integration/src/test/resources/testdata/users.json` is the single source, in the same
format as the application fixture. The `e2e` property decides who creates the row:

- `i` — registered by `ResourceTestSuite` through `POST /api/user`, the mail token, the role promotion and the
  tenant.
- `e` — registered through the browser by `frontend/e2e/lib/auth.setup.ts`.

All users have the password `A123abcd`. `admin@test.local` must stay the **first** row: `application.properties`
names it in `gt.main.user.admin.mail`, and `UserServiceImpl.createUser` grants `ROLE_ADMIN` to exactly that
address. Every other user starts as `LIMITEDIT` and is promoted according to its `role` property.

> **A fresh `grafiosch_t` has no users.** There is no JDBC seeding — the former `IntegrationE2EDataInitializer`
> was removed. A newly created database has roles and global parameters from the migrations and nothing else,
> until either `ResourceTestSuite` or the browser setup has run. To get in interactively, register at
> `http://localhost:4201/register` and pick the verification link out of MailHog at `http://localhost:8025`.

### Run commands

```bash
# backend integration suite — profile "test", in-process GreenMail on 3025, no MailHog needed
cd backend
mvn test -pl grafiosch-test-integration -Dtest=ResourceTestSuite

# the whole library roundtrip: recreate grafiosch_t, start the backend, run both suites
./e2eTest.sh --lib

# only the browser suite, against a backend and host that are already running
cd frontend
npm run e2e:lib
npm run e2e:lib:headed
```

`ResourceTestSuite` pins the order of its five classes with `@SelectClasses` —
`UserResourceTest` → `EntityLimitResourceTest` → `MailSendRecvResourceTest` →
`MailSettingForwardResourceTest` → `TaskDataChangeResourceTest`. `UserResourceTest` must run first because
nothing else creates the `e2e: "i"` users that every following class authenticates as, and
`EntityLimitResourceTest` sits second because it raises the daily CUD limit of the limited users before they
change anything.

Almost everything is inherited from the shared fixture in `grafiosch-server-base` (`grafiosch.test.rest`,
published as a test-jar): the `users.json` reader, the JWT acquisition and the whole registration flow. Only
`UserResourceTest.createTenantForUser` is local, because the tenant entity is.

> **Run the backend suite before the browser suite.** Since the JDBC seeder was removed, the browser suite has
> nobody to log in as unless `ResourceTestSuite` has created the `i` users first. `./e2eTest.sh --lib`
> sequences the two automatically; when starting things by hand, run the backend suite to completion first.

The `--lib` roundtrip performs, in order: check MailHog, refuse to continue if port 8081 is open, `DROP` +
`CREATE` `grafiosch_t`, start the backend on 8081 with the `e2e` profile, poll `/api/integration-info` until it
reports profile `e2e` and database `grafiosch_t`, ensure the host on 4201, then run `ResourceTestSuite`
followed by the Playwright library suite.

> **Eclipse users:** run *Maven > Update Project* on this module and on `grafioschtrader-server` after the
> test-jar dependency was added. Until then the Eclipse builder does not see `grafiosch.test.rest` and writes
> class files containing *Unresolved compilation problems* into `target/test-classes`, which Maven then runs.
> The symptom is a `NoClassDefFoundError: UserRegister` during test discovery; `mvn clean test` recompiles and
> clears it.

### Spec layout

Specs live in `frontend/e2e/lib/` and target `http://localhost:4201` through
[`playwright.lib.config.ts`](//github.com/grafioschtrader/grafioschtrader/blob/master/frontend/playwright.lib.config.ts).

- Projects are `lib-setup` (`auth.setup.ts`) and `lib-e2e`, which depends on it. `workers: 1`, so the execution
  order is the lexicographic filename order, and the same three-digit / steps-of-five numbering applies as in
  the application suite.
- The viewport is set to 1280×1024 rather than the Playwright default, because the library's `position: fixed`
  dialogs put the mail dialog's send button below a 720-pixel fold.
- `e2e/lib/global.setup.ts` aborts the run — before any browser context is created — unless
  `/api/integration-info` reports profile `e2e` **and** database `grafiosch_t`, and unless the MailHog API
  answers.
- Endpoints can be redirected with `LIB_E2E_BACKEND_URL`, `LIB_E2E_FRONTEND_URL` and `LIB_E2E_MAIL_API_URL`.
- `frontend/e2e/lib/helpers.ts` owns every shared flow for this suite — the fixture reader, registration, the mail
  token poll, login and credential caching in `e2e/lib/.auth/`.

> **`e2e/lib` must never import from `e2e/`.** The library suite has to stay movable together with the library
> it tests; a single import from the application suite would tie the two together again. Duplication between
> the two `helpers.ts` files is accepted for that reason.

### Where does a new spec belong?

Keep application workflows such as portfolio management, transactions and sharing in the application suite,
even when the workflow also asserts that an email was sent. Put a spec in `e2e/lib/` only when it can run
against the generic backend and the `grafiosch-host` application — that is, when it exercises something that
lives entirely in `src/app/lib` and the two `grafiosch-*` backend modules.

The same test applies to user interface texts: anything used from `src/grafiosch-host/**` or `src/app/lib/**`
counts as library layer and its NLS keys must live in `grafiosch-base`, or the standalone server renders a raw
key. `node scripts/nls-tool.mjs check` verifies this.

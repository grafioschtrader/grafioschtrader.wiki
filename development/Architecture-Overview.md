## Architecture overview
A map of the source tree and the reasoning behind its shape. The authoritative short form is
[CLAUDE.md → Architecture](https://github.com/grafioschtrader/grafioschtrader/blob/master/CLAUDE.md#architecture);
this page adds the *why*.

## The two layers: Grafiosch and Grafioschtrader
GT is split into a **reusable application framework** (`grafiosch-*`) and the **portfolio management
application** built on it (`grafioschtrader-*`). The framework knows about users, tenants, roles,
mail, change requests, shared data and connector API keys — but nothing about securities,
transactions or portfolios.

This split is only worth anything if it is enforced, so there is one absolute rule:

> `grafiosch-base` and `grafiosch-server-base` must never reference a `grafioschtrader-*` class.

The proof that the boundary holds is `grafiosch-test-integration`: a small Spring Boot application
built on the two library modules **alone**. It is simultaneously
- the **reference consumer** — it shows exactly which classes an application has to extend
  (`TenantBase`, security wiring, the message source, JPA auditing), and
- the **host under test** for the library test suites, with the standalone Angular front end
  `grafiosch-host` talking to it on port 8081.

If a change to a library module breaks that application, the change belonged in the GT layer.

## Backend modules
Maven multi-module project under `backend/`, in dependency order:

| Module | Role |
|---|---|
| `grafiosch-base` | JPA entities and domain model of the framework, framework-agnostic |
| `grafiosch-server-base` | server base classes: REST, JWT, mail, the shared integration test fixture (published as a test-jar) |
| `grafioschtrader-common` | GT domain: entities, DTOs, report views, business services, messages |
| `grafioschtrader-server` | the Spring Boot application: REST controllers, connectors, import/export, algo, WebSocket, Flyway migrations |
| `grafiosch-test-integration` | standalone reference application on the two library modules, host for the library test suites |

Entry point:
`backend/grafioschtrader-server/src/main/java/grafioschtrader/GrafioschtraderApplication.java`.

Each module has a short README explaining why it exists —
[grafiosch-base](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/grafiosch-base/README.md),
[grafiosch-server-base](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/grafiosch-server-base/README.md),
[grafiosch-test-integration](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/grafiosch-test-integration/README.md).

### Entities are the transfer objects
GT deliberately does **not** map entities to separate DTOs for the REST layer. The JPA entities are
serialized directly, and their annotations drive validation, the OpenAPI schema and even the
generated edit forms in the front end. The rationale is in the
[grafiosch-base README](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/grafiosch-base/README.md).
The consequence for contributors: an annotation on an entity field is not decoration, it is
behaviour — see
[Dynamic form definitions](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md#dynamic-form-definitions--entity-annotations-drive-the-frontend-form).

### REST layer
Controllers live in `grafioschtrader-server/src/main/java/grafioschtrader/rest/` and are suffixed
`*Resource.java`. Authentication is a JWT in the `Authorization: Bearer` header. With a running back
end the API browses at `http://localhost:8080/swagger-ui/index.html`, the OpenAPI document at
`http://localhost:8080/api-docs`.

Validation belongs into `saveOnlyAttributes` of the service, not into the resource — the resource is
not the only entry point into a save. See
[Validation placement](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md#validation-placement--saveonlyattributes-not-resource).

## Frontend
Angular application in `frontend/src/app/`, organized by functional module:

`portfolio` · `transaction` · `assetclass` · `cashaccount` · `securityaccount` ·
`securitycurrency` · `watchlist` · `gtnet` · `algo` · `user` · `shared`

`frontend/src/grafiosch-host/` is the separate host application for the framework layer, served with
`npm run start:grafiosch` on port 4201 against a back end on 8081.

The front end is intentionally thin: business logic belongs into the back end, and the front end
formats and displays. Even dropdown option lists come from the server. See
[Frontend guidelines](Frontend-Guidelines).

## Cross-cutting concerns
**Multi-tenancy.** Data is partitioned by tenant, resolved from the authenticated user per request.
Tenant configuration is in the database. Shared data (securities, stock exchanges, connectors) is
edited through a change-request mechanism rather than directly.

**Holdings tables.** The `hold_*` tables are denormalized, cumulative period records used by the
reports. They are maintained **only** by `TransactionJpaRepositoryImpl`; nothing else reconciles
them, and there is no cron job that rebuilds them. Every write path to transactions must therefore
go through that class. See
[Transaction processing](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md#transaction-processing--always-route-through-transactionjparepositoryimpl).

**Connectors.** Price, dividend and split data comes from pluggable connectors under
`grafioschtrader-server/src/main/java/grafioschtrader/connector/` (Yahoo, Finnhub, Boursorama and
others). Each connector maps a security to a provider URL and parses the response. They are the part
of GT most exposed to the outside world, and therefore the part that breaks without any code change.

**Scheduled and asynchronous work.** End-of-day quotes, dividends and calendar updates run as cron
jobs configured in `application.properties` (UTC). A cron method does not do the work itself: it puts
a row into `task_data_change`, and the background worker executes it. Long-running imports and price
loads are `@Async` so they do not block the HTTP response.

The daily jobs (EOD prices, dividend update, standing orders, inactive-instrument check, hold
consistency check, daily total value, ECB rates) implement `DailyScheduledTrigger` and enqueue through
`DailyRunGuard`. It claims each scheduled instant once in `task_daily_claim`, in the same transaction
as the task row, so the cron, `ExecuteStartupTask` and the catch-up can never enqueue the same instant
twice. `DailyRunCatchUp` checks every 15 minutes for an instant of the last 24 hours that passed while
the backend was down or the computer slept, and enqueues it once; the jobs of the morning chain keep
their time offsets to the price update. It is on by default and switched off with
`gt.schedule.catchup=false`, as the `e2e` and `test` profiles do. A new daily job joins by
implementing `DailyScheduledTrigger` and calling `DailyRunGuard.enqueueOnce` from its cron method,
rather than saving its `TaskDataChange` directly.

**Caching.** Hibernate second-level cache with EHCache; stock exchange calendars and user-defined
field definitions are cached.

**Real-time updates.** WebSocket messages inform connected clients about progress of background
tasks, integrated with Spring Security.

## Database
MariaDB, schema owned by Flyway migrations in
`backend/grafioschtrader-server/src/main/resources/db/migration/`. `gt_ddl.sql` in the same
directory is **generated** and must never be edited by hand. Details and the idempotency rules:
[Database migrations](Database-Migrations).

Not every table has a JPA entity — some are maintained by native queries only.

## Related repositories
- [gt-user-manual](https://github.com/grafioschtrader/gt-user-manual) — the HUGO help pages the user
  interface links to
- [gt-import-transaction-template](https://github.com/grafioschtrader/gt-import-transaction-template) — CSV/PDF import templates
- [gt-pdf-transform](https://github.com/grafioschtrader/gt-pdf-transform) — PDF transaction parsing

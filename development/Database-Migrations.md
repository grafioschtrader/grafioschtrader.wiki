## Database migrations
GT uses [Flyway](https://flywaydb.org/) against MariaDB. The migrations are the **only** place the
schema is defined; they run automatically on the first start of a new back-end version.

Location: `backend/grafioschtrader-server/src/main/resources/db/migration/`

> `gt_ddl.sql` in that directory is **generated** by a release job and must **never** be edited by
> hand. A schema change goes into a `V*__*.sql` migration, nothing else.
> → [gt_ddl.sql — do not edit](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md#gt_ddlsql---do-not-edit)

## Naming and version
Pattern: `VX_Y_Z__description.sql`, for example `V0_36_5__standing_order_currency.sql`.

Derive the version from the **current version in `backend/pom.xml`** and the highest existing
migration in that series. Do not backfill into an older series.

If the highest-version migration is still unreleased on your branch — that is, it has not shipped —
**fold your SQL into it** and broaden its filename, rather than starting a new version. A release
number whose revision digit changes (`0.36.3` → `0.36.3.1`) signals *no* migration at all, so an
extra migration file is not free.

## Every migration must be idempotent
Running the same migration twice must not fail and must not produce a different result. This is not
a theoretical concern: test databases get rebuilt, a failed migration gets re-run, and the
[test bootstrap](Testing#test-databases) replays them from empty.

MariaDB 10.3+ supports `IF EXISTS` / `IF NOT EXISTS` for many but not all DDL operations.

### Native support — use directly
```sql
DROP TABLE IF EXISTS my_table;
CREATE TABLE IF NOT EXISTS my_table (...);

ALTER TABLE my_table ADD COLUMN IF NOT EXISTS my_col INT NOT NULL DEFAULT 0;
ALTER TABLE my_table DROP COLUMN IF EXISTS my_col;

DROP INDEX IF EXISTS idx_name ON my_table;
ALTER TABLE my_table DROP INDEX IF EXISTS idx_name;

ALTER TABLE my_table DROP FOREIGN KEY IF EXISTS fk_name;
ALTER TABLE my_table DROP CONSTRAINT IF EXISTS constraint_name;
```

### No native support — workarounds
**`ADD INDEX` / `ADD UNIQUE` / `ADD CONSTRAINT` / `ADD FOREIGN KEY`** — drop first, then add:
```sql
DROP INDEX IF EXISTS idx_name ON my_table;
ALTER TABLE my_table ADD UNIQUE idx_name (col1, col2);
```

**`CHANGE COLUMN`** (rename and retype) — wrap in a procedure that checks `INFORMATION_SCHEMA`:
```sql
DELIMITER //
CREATE OR REPLACE PROCEDURE MigrateMyTable()
BEGIN
    IF EXISTS (
        SELECT * FROM INFORMATION_SCHEMA.COLUMNS
        WHERE TABLE_SCHEMA = DATABASE()
        AND TABLE_NAME = 'my_table'
        AND COLUMN_NAME = 'old_name'
    ) THEN
        ALTER TABLE my_table CHANGE COLUMN old_name new_name INT NOT NULL;
    END IF;
END //
DELIMITER ;
CALL MigrateMyTable();
DROP PROCEDURE IF EXISTS MigrateMyTable;
```

**`MODIFY COLUMN`** — usually safe to re-run, since setting the same type is a no-op. If the change
is conditional, use the same procedure pattern.

**`INSERT INTO`** — pick one:
```sql
-- delete first, then insert
DELETE FROM globalparameters WHERE property_name = 'my.property';
INSERT INTO globalparameters (property_name, property_int) VALUES ('my.property', 42);

-- or skip on duplicate key
INSERT IGNORE INTO my_table (id, value) VALUES (1, 'x');

-- or update on duplicate key
INSERT INTO my_table (id, value) VALUES (1, 'x')
  ON DUPLICATE KEY UPDATE value = VALUES(value);
```

**Full table recreation** — respect foreign-key ordering, drop children before parents:
```sql
DROP TABLE IF EXISTS child_table;
DROP TABLE IF EXISTS parent_table;
CREATE TABLE parent_table (...);
CREATE TABLE child_table (...);
```

### Quick reference
| Operation | Idempotent syntax | Workaround needed? |
|---|---|---|
| `CREATE TABLE` | `CREATE TABLE IF NOT EXISTS` | No |
| `DROP TABLE` | `DROP TABLE IF EXISTS` | No |
| `ADD COLUMN` | `ADD COLUMN IF NOT EXISTS` | No |
| `DROP COLUMN` | `DROP COLUMN IF EXISTS` | No |
| `DROP INDEX` | `DROP INDEX IF EXISTS` | No |
| `DROP FOREIGN KEY` | `DROP FOREIGN KEY IF EXISTS` | No |
| `ADD INDEX` / `UNIQUE` | — | Yes: drop first, then add |
| `ADD CONSTRAINT` / `FOREIGN KEY` | — | Yes: drop first, then add |
| `CHANGE COLUMN` | — | Yes: procedure with `INFORMATION_SCHEMA` check |
| `MODIFY COLUMN` | — | Usually safe; procedure if conditional |
| `INSERT INTO` | — | Yes: delete-first, `INSERT IGNORE`, or `ON DUPLICATE KEY` |

→ [Idempotent Flyway migrations](https://github.com/grafioschtrader/grafioschtrader/blob/master/CLAUDE.md#idempotent-flyway-migrations)

## Column types with a surprise
Never declare a `TINYINT(1)` column that is read through a Spring Data interface projection. MariaDB
reports the display width, the JDBC driver maps it to `Boolean`, and the projection then fails to
convert. Use `TINYINT` without a display width.

## Seed data and global parameters
A new `globalparameters` entry needs an idempotent `INSERT` in the migration plus a constant and an
accessor in the back end. Values that are meaningful only on one instance should be sanitized to
`NULL` rather than deleted, so the row keeps existing.
→ [Globalparameters: adding new entries](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/CLAUDE.md#globalparameters-adding-new-entries)

## Test databases
`grafioschtrader_t` is built from empty by the same migrations plus the generated test migrations —
which is exactly why idempotency matters. The framework-only database `grafiosch_t` has its own
Flyway baseline with a
[README](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/grafiosch-test-integration/migration-baseline/README.md)
explaining what is generated and what is maintained by hand.

If a test database becomes unusable, `DROP DATABASE grafioschtrader_t; CREATE DATABASE
grafioschtrader_t;` and restart the back end with the `e2e` profile — Flyway rebuilds schema and
test data. See [Testing](Testing#test-databases).

## In production
On a productive instance the migrations run at the first start of the new back end; no manual step
is required. Take a backup before a version change. See [Updating GT](Updating-GT).

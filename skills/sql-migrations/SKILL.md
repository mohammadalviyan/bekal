---
name: sql-migrations
description: Conventions for database schema migrations and the SQL or ORM code that queries them. Covers safe migrations on live tables, constraints, indexes, transactions, and N+1 queries. Use when reading, writing, or reviewing migrations, schema files, SQL, or repository and query code.
paths: ["**/migrations/**", "**/migrate/**", "**/*.sql", "**/schema.prisma", "**/db/schema.rb", "**/alembic/**"]
---

# SQL and migration conventions

The repo's own conventions win. Read the existing migrations and queries first, and follow their tool, naming, and file layout even where they differ from the rules below. Apply these rules where the repo is silent. Examples use Postgres. For another database, use its equivalent.

## Migration files

- Never edit a migration that is merged or applied anywhere. Add a new one.
- Create migrations with the repo's tool, so the name and order are right.
- Write the down migration too, when the tool supports one. When a step cannot be undone, such as a dropped column, say so in a comment.
- Keep schema changes and data backfills in separate migrations.

## Changes on live tables

Assume the old code keeps running while the migration runs, and for a while after it.

- **Rename or retype a column in steps.** Add the new column, write to both, backfill, switch reads, and drop the old column in a later release. Never rename or drop a column that the running code still reads.
- **Add a required column in steps.** Add it nullable, or with a constant default. Backfill in batches. Then set `NOT NULL`.
- **Create indexes without blocking writes.** On large tables use `CREATE INDEX CONCURRENTLY`, outside a transaction. Check how the repo's tool runs non-transactional migrations.
- **Set a lock timeout** (`SET lock_timeout = '5s'`) before DDL on a busy table, so the migration fails fast instead of blocking traffic.
- **Batch backfills** by primary key range. Make them safe to rerun.

## Constraints

- Enforce invariants in the schema: `NOT NULL`, `UNIQUE`, `CHECK`, and foreign keys. "One active subscription per user" is a partial unique index, not an application check.
- Every foreign key states its `ON DELETE` behaviour.
- Index each foreign key column, and the columns that new queries filter or sort by.

## Types

- `timestamptz` for points in time, stored in UTC.
- `numeric` or integer minor units for money, never `float`.
- Enums follow the repo's style: a database enum, a check constraint, or a lookup table.

## Queries

- Parameterized queries only. Never build SQL by concatenating input. Sort columns and directions from user input go through an allowlist.
- No N+1 queries. Load related rows in one query, with a join or `WHERE id = ANY($1)`, or with the ORM's eager loading.
- Select the columns you need in hot paths.
- Keep transactions short. No network calls to other services inside a transaction.
- A read that decides a write either runs in the same transaction with a row lock (`SELECT ... FOR UPDATE`) or is replaced by a conditional update whose affected row count you check.
- Paginate with a stable order and a unique tiebreaker.

## Tests

- Test queries against a real database of the same engine when the repo has one for tests (docker compose, testcontainers), not against a mock.
- For each `invariant` criterion, add a test that runs the risky operations concurrently and asserts the constraint holds.

## Checks before reporting done

When the bekal profile has a migrate command and a local database is running, run the new migration up, then down, then up again. Run the query codegen (sqlc, prisma generate, and the like) when the schema changed, then run the area's tests.

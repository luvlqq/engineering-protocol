# Database Work

Identify the database engine and version, affected schema and callers,
and the project's persistence and migration conventions.

## Repositories, ORM, and SQL

- Keep database access within the project's existing persistence boundaries.
- Bind query values as parameters. Select dynamic SQL identifiers from an allowlist.
- Select only the required columns using explicit SQL column lists or ORM projections.
  Wildcard projections such as `SELECT *` and `SELECT t.*` are prohibited.
- Paginate list queries on large tables at the database level. Use a bounded page
  size and a deterministic order with a unique tie-breaker.
- Enforce data invariants with database constraints where applicable. Use atomic
  statements or transactions for changes that must succeed together, and account
  for concurrent writes when choosing the isolation level.
- Inspect generated SQL when ORM changes affect queries or relationship loading.
  Check for repeated queries and inspect the query plan for performance-sensitive changes.

## Schema and Migrations

- Use the project's migration workflow for schema and data changes. Keep migrations
  applied in shared environments immutable and make corrections in follow-up migrations.
- Preserve compatibility with application versions that overlap during rollout.
  For changes that rewrite or remove data, assess lock duration and data loss,
  and stage the change when a single step would be unsafe.
- Follow the [production operations rules](production.md) for production changes.
  Validate the recovery path for changes that risk data loss or downtime.

## Verification

- Test affected persistence behavior against an isolated instance of the target
  database engine. Verify relevant query results, constraints, or transaction behavior.
- Test migrations from the supported starting schema with representative data.
  Check the resulting schema and confirm that data is preserved or transformed as specified.

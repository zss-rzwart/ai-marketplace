---
name: ef-core-datamodel
description: Design and review EF Core datamodels with long/BIGINT keys, explicit relationships, per-entity configurations, safe migrations, and a separate deployable migration runner.
---

# EF Core datamodel design and review

## Trigger and scope

**MUST use this skill before and during the creation or modification of any EF Core datamodel.** It is not only a post-implementation review. Use it to design the data project and migration-runner boundaries before coding, guide entity, `DbContext`, configuration, and migration-runner implementation while coding, and run the final review checklist after implementation.

The skill applies to new datamodels, changes to existing entities or relationships, `DbContext` and configuration changes, migration creation or editing, provider changes, and changes to the migration runner or its deployment configuration.

## Required workflow

### Before implementation

- Identify the target .NET and EF Core versions, database provider, existing solution/project boundaries, and repository terminology.
- Design the entity key, relationship, configuration, migration, and migration-runner boundaries before writing code.
- Plan how the data project owns the `DbContext`, models, per-entity configurations, and migrations, and how the separate console runner will resolve configuration and apply migrations.
- Record compatibility, data-preservation, rollout, and testing concerns for changes that affect an existing database.

### During implementation

- Keep this skill active while creating or modifying entities, navigation properties, configurations, the `DbContext`, migrations, provider registration, or the migration runner.
- Apply the required architecture below as implementation rules, not merely as findings to report later.
- Re-check generated model metadata, migrations, SQL, project references, and environment configuration as each related change is made.

### After implementation

- Run the final review checklist in this skill against the complete change.
- Report confirmed defects and unresolved risks with file/line evidence, and distinguish them from suggestions.

Review the persistence layer as a schema, mapping, deployment, and maintainability audit. Find concrete issues, cite the file and line, explain the impact, and recommend the smallest clear fix. Identify the target .NET and EF Core versions and the database provider before applying version- or provider-specific advice. Use current Microsoft Learn guidance and provider documentation at review time rather than assuming older EF Core behavior.

Inspect the entity/model project, `DbContext`, per-entity configurations, migrations, migration runner console project, API/worker registration, environment configuration, and tests. Confirm that the project boundaries and migration deployment path are real and buildable, not only described in documentation.

## Required data-model architecture

- Every entity primary key must be a `long` mapped to a database `BIGINT`. Do not introduce `int` keys, `Guid` keys, or `uniqueidentifier` primary-key columns for this architecture. Check generated migrations and the provider mapping, not only the C# property type.
- Configure database-generated key behavior explicitly and consistently with the provider's identity or sequence convention. Do not hide key generation or mix incompatible key strategies without a documented reason.
- Model every relationship explicitly. The dependent has a clearly named foreign-key property, and the entity types expose the appropriate reference and collection navigation properties. Configure principal/dependent ends, foreign keys, alternate keys when truly required, and cardinality with the fluent API.
- Make required versus optional relationships intentional. Nullable reference types and nullable FK properties must agree with the database nullability and business rule.
- Set delete behavior deliberately for every important relationship. Review cascade, restrict/no-action, and client behaviors for data loss, orphan rows, and cascade cycles; never accept an accidental provider default for a destructive relationship.
- Use one separate configuration unit per entity. The standard form is one `EntityNameConfiguration : IEntityTypeConfiguration<EntityName>` class with its own `Configure(EntityTypeBuilder<EntityName> builder)` scope. If the repository uses a separate configuration builder or field per entity, preserve that terminology and one-to-one mapping. Do not combine unrelated entities in one configuration class or put all mapping in a giant `DbContext.OnModelCreating` block.
- Apply the per-entity configurations consistently, such as with `ApplyConfigurationsFromAssembly` or the repository's established explicit registration pattern, and verify that every entity is included exactly once.

## Entity shape and inheritance decisions

- Keep distinct domain entities separate by default. Do not collapse similar-but-different entities into one table merely to reuse columns or code.
- Decide the shape from domain meaning and invariants first, then verify query patterns, null or sparse columns, lifecycle, constraints, operational ownership, and migration complexity. Do not choose an inheritance strategy only because it is the most DRY model.
- Shared base classes and table-per-concrete-type (TPC) are appropriate when entities share common properties or behavior but also have meaningful subtype-specific data, rules, or lifecycle. Keep separate concrete tables and separate per-entity configurations, and inspect the generated schema and migrations.
- A pragmatic hybrid is valid when variants truly share the same persisted shape: use one main entity with a required discriminator/type field and shared constraints, rather than duplicating tables. Keep variant-specific validation and behavior explicit, and do not allow the discriminator to become a collection of unrelated sparse columns.
- Use separate entities and tables for materially different or complex variants, especially when they have different required fields, relationships, constraints, lifecycle, permissions, or high-value query paths. Composition through related tables may be clearer than inheritance.
- Avoid a rigid all-separated or all-single-table rule. Compare the alternatives against domain semantics, invariants, query and reporting patterns, nullability/sparsity, lifecycle and ownership, database constraints, rollout compatibility, migration cost, and long-term maintenance.
- Example: `PaymentAccount`, `SavingsAccount`, and `InvestmentAccount` can share a base contract and use TPC when savings and investment accounts have meaningful subtype-specific rules and fields. If all account variants have the same persisted shape and behavior, one `PaymentAccount` table with an `AccountType` discriminator can be simpler.
- Example: model `Cost` variants such as labor, material, and subscription as separate entities/tables when their fields, invariants, lifecycle, or queries differ materially. Use one `Cost` entity with a discriminator only when those variants genuinely share the same shape and constraints.

## Project and migration boundaries

Keep the `DbContext`, entity models, per-entity configurations, and migrations together in one data project. Create a separate migration-runner console project that references that data project and applies migrations to the configured database. The application host may consume the data project, but it should not be the only place that knows how to discover or apply migrations.

Treat the migration runner as a deployable/runtime concern:

- Build and publish it as an explicit deployment artifact or job with clear logging, cancellation, and non-zero exit codes on failure.
- Resolve the `DbContext` through dependency injection and configured provider options, then apply pending migrations once per deployment using the project's supported API (for example, `Database.MigrateAsync`) or execute a reviewed migration bundle/script.
- Prevent concurrent runners through the provider/EF Core migration-locking strategy when available, and coordinate deployment ownership explicitly when it is not.
- Do not silently run schema changes from normal web-request startup in production. If runtime migration is deliberately chosen, document the startup, locking, permissions, availability, and rollback trade-offs.
- Keep migration files committed, deterministic, and associated with the data project. Do not generate migrations in the runner project or scatter them across API projects.

## Configuration and secrets

- Configure the provider through the host/runner dependency-injection registration and environment-specific configuration. Do not hardcode connection strings, passwords, tokens, or database endpoints in entities, migrations, source code, or committed settings.
- Use environment variables, secret stores, managed identity, or the platform's approved secret mechanism. Keep development defaults safe and clearly separate from deployment configuration.
- Give the migration runner a deployment identity with schema-change permissions; keep the normal application identity limited to the data operations it needs.
- Check that the runner fails clearly when configuration is missing or invalid. Do not substitute an empty, local, or success-shaped fallback database.
- Add a design-time `IDesignTimeDbContextFactory<TContext>` only when EF tooling needs it, and ensure it follows the same safe configuration rules without embedding secrets.

## DbContext lifetime and provider setup

- Use a scoped `DbContext` per unit of work in web applications. A context is not thread-safe and should not be registered as a singleton or shared across concurrent operations.
- Use `IDbContextFactory<TContext>` or an explicit short-lived scope for background jobs, parallel work, and the migration runner; dispose contexts deterministically.
- Configure the selected provider explicitly and keep provider-specific options, retry behavior, command timeouts, and migrations assembly settings in the composition root.
- Keep persistence services focused. Repositories or application services should not leak a context across request boundaries, accept arbitrary unbounded queryables, or conceal transaction ownership.
- Verify that the configured provider, migrations, generated SQL, and integration tests agree. A model that only works with an in-memory provider is not evidence that the relational schema is correct.

## Mapping and database conventions

- Use consistent table, column, key, FK, index, and constraint names. Avoid accidental pluralization or provider-specific naming drift when the project has an established convention.
- Add indexes for common filters, joins, ordering, and foreign keys after checking actual query patterns. Use unique constraints/indexes only for real business invariants, not as a substitute for application validation.
- Review composite index column order, included columns, filtered/partial indexes, and provider support before adding them.
- Map required/optional strings, maximum lengths, Unicode, precision/scale, and database defaults explicitly where conventions could produce an unsafe schema.
- Map monetary and measured values with an intentional decimal precision and scale; never rely on a provider default for financial data.
- Choose date/time types based on semantics. Prefer UTC/`DateTimeOffset` for instants, use `DateOnly`/`TimeOnly` for date or time-only values where supported, and document timezone conversion at boundaries.
- Map enums deliberately. A numeric representation is compact but couples data to enum values; a string representation is more readable but needs length and rename planning. Use value converters only with tests for the chosen provider.
- Use owned/value-object mappings only when their lifecycle and query behavior are clear. Keep persistence concerns out of domain types where the repository architecture separates them.
- Configure optimistic concurrency with a provider-appropriate token such as a rowversion or explicit concurrency value. Handle `DbUpdateConcurrencyException` and define the conflict policy instead of silently overwriting changes.

## Query and change-tracking review

- Project only the columns needed by a use case instead of loading entire graphs by default.
- Use `AsNoTracking()` for read-only queries when identity resolution and updates are not needed. Keep tracking for intentional unit-of-work updates and understand the cost of large graphs.
- Check for N+1 queries, accidental lazy loading, unnecessary `Include` chains, client-side evaluation, unbounded result sets, and expensive expressions that defeat indexes.
- Use stable pagination and deterministic ordering for lists. Prefer keyset pagination for large or frequently changing datasets when offset pagination is not sufficient.
- Pass cancellation tokens through asynchronous database operations and avoid synchronous blocking.
- Measure generated SQL and query plans for important paths. Do not infer database performance from LINQ readability alone.

## Migrations and deployment safety

- Review every generated migration and its SQL. Verify renames are represented as renames rather than drop-and-add operations, and look for destructive changes, data truncation, lock duration, backfill cost, and provider-specific limitations.
- Test migrations from a clean database and from representative previous migration states. Run the separate migration runner more than once to verify that an already-current database is a safe no-op.
- Prefer reviewed idempotent SQL scripts or migration bundles for automated deployment when appropriate. Keep the exact reviewed artifact that is applied, and do not assume that `Down` operations can restore data deleted or transformed by a forward migration.
- Use transactions where the provider and operation support them, and document operations that require suppressed transactions or phased deployment.
- Coordinate migration ordering with application rollout. Use expand/contract changes for incompatible schema transitions, preserve compatibility during rolling deployments, and separate data backfills from schema-only steps when they may be long-running.
- Account for provider/version-specific migration locking and seeding behavior. Verify the behavior against the target EF Core version instead of assuming all versions use the same transaction or lock semantics.
- Never treat successful migration generation as proof that the migration is safe to deploy.

## Tests and verification

Check for focused tests that:

- Build the model and assert key types, table names, required/optional relationships, navigation mappings, delete behavior, indexes, constraints, conversions, precision, and concurrency tokens.
- Use the real relational provider or a disposable database/container for schema and query behavior; do not rely only on `UseInMemoryDatabase`.
- Apply migrations to a fresh database, upgrade a representative existing database, run the migration runner twice, and verify important data is preserved.
- Exercise the runner's configuration, cancellation, logging, failure exit code, and least-privilege deployment path without exposing secrets.
- Cover concurrency conflicts, transaction boundaries, query performance regressions, and provider-specific behavior that the model depends on.

## Final review checklist and output

Before declaring the datamodel change complete, verify:

- The key, relationship, per-entity configuration, data-project, and migration-runner requirements above are implemented and represented in the generated model.
- Entity boundaries and inheritance choices are justified by domain meaning, invariants, query patterns, sparsity, lifecycle, constraints, and migration complexity; no similar-but-different entities were merged only for reuse.
- The migration runner builds as a separate deployable console project, reads safe configured settings, applies pending migrations idempotently for the chosen strategy, and returns a failure exit code when it cannot connect or migrate.
- Generated migrations and SQL were inspected for data loss, lock duration, provider compatibility, and rollout safety.
- The model, migrations, runner, queries, concurrency behavior, and configuration are covered by appropriate relational integration tests.

Report findings in priority order:

1. **High** - data loss, incorrect schema, security/secrets, migration deployment, concurrency, or severe performance risk.
2. **Medium** - a clear mapping, architecture, maintainability, or test gap that should be fixed.
3. **Low** - a worthwhile convention, clarity, or optimization improvement.

For every finding include the file and line, the observed pattern, the applicable rule, why it matters, and a concrete recommendation. Distinguish confirmed defects from suggestions. End with a short summary of the model/project boundaries, provider and EF Core version, migrations and runner checks, tests/build checks run, and any checks that could not be performed.

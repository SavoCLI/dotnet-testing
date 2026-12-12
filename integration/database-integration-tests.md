# Database integration tests and test doubles

Load when: database tests, EF InMemory vs SQLite Testcontainers, DbContext tests, migration tests, seeding for tests.

## Rule

Match the test double to the failure you are hunting. EF InMemory is a
dictionary with LINQ-flavoured syntax; SQLite in-memory is a real
relational engine with SQLite semantics; Testcontainers are the real
engine. Green tests on the wrong double are worse than no test, because
they certify behaviour production will not reproduce.

## Choosing the double

| Double | Proves | Blind spots |
| --- | --- | --- |
| EF InMemory | handler logic over a context-shaped API | no SQL translation, no constraints/transactions fidelity, query operators silently differ |
| SQLite in-memory (kept-open connection) | real relational store, constraints, transactions, migrations | SQLite dialect differs from SQL Server/Postgres (types, locking, `DateTime` storage) |
| Testcontainers (real engine) | production dialect, plans, concurrency, provider specifics | slower start, Docker/CI plumbing (see `testcontainers.md`) |

Default: SQLite or Testcontainers for anything touching queries,
constraints, or migrations; InMemory only for pure service logic where
the context is a stub-shaped seam and everyone knows it.

## Isolation patterns

- Fresh database/schema per test class; per-test transactions rolled
  back when the test only reads/writes through one context and the
  provider supports it cheaply.
- Seed through public factories/builders (see
  `../unit/test-data-builders.md`), not raw SQL dumps that bypass the
  invariants production code maintains.
- Migrations get their own test: apply from empty and from the previous
  release's schema, against the real engine. Rollback (down) direction
  tested where downgrades are a supported path.

## Provider-specific traps to pin with tests

- Query translation failures (`ClientEval`) appear under the real
  provider, not InMemory.
- Parameter limits, JSON operators, full-text, and enum mapping differ
  per provider; one integration test per provider you ship.
- Transaction isolation and concurrency tokens behave per engine;
  optimistic-concurrency tests belong here, not in unit tests.

## Boundaries

Repository-pattern seams let unit tests fake persistence honestly, but
the integration suite must still prove the EF mappings themselves.
Faking the repository in integration tests deletes the point.

## Check before merging

- Double choice matches the failure class (see table); InMemory never
  certifies query/migration behaviour.
- Migrations tested from empty and previous schema on the real engine.
- Isolation is per class/test with disposal; no shared mutable DB state.
- Provider-specific features have provider-specific tests.

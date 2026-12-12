# Synthetic test data and privacy

Load when: synthetic data, test data privacy, production data in tests, anonymization, seeded fixtures, PII in snapshots, fake data generation.

## Rule

Tests never contain production personal data. Generate synthetic data
that preserves the shapes, distributions, and edge cases your code
cares about, with deterministic seeds, and treat production dumps in
fixtures as incidents, not conveniences.

## Why production copies leak

Prod-derived fixtures carry real emails, names, tokens, and behaviour
into repos, CI logs, snapshot files, and developer laptops, where access
control and retention are weakest. They also rot: assertions pinned to
one person's data teach the suite the wrong invariants and break when
that data is scrubbed.

## Synthetic generation discipline

- **Deterministic seeds** (see `determinism-time-random-culture.md`):
  the same seed reproduces the same dataset, and failures print it.
- **Shape fidelity**: generate from the schema and constraints (lengths,
  distributions, referential integrity, unicode and boundary values),
  using libraries such as Bogus with locale rules, or hand-written
  generators where the domain is specific. Random strings are not a
  substitute for valid-domain modelling.
- **Edge-case injection**: deliberately include the max-length,
  empty-collection, leap-day, and overflow-adjacent values your rules
  care about; volume generators miss them by luck, builders place them
  on purpose (see `test-data-builders.md`).
- **Separation**: synthetic generators live in test support code; if
  production needs the same generator (seed data), it earns its own
  reviewed implementation in the app, not a test-project copy.

## When production-shaped data is genuinely needed

Load testing and data-migration rehearsals sometimes need realistic
volume. The path is anonymisation with a documented method per field
(tokenisation, hashed identifiers with per-environment salts,
generalisation of dates/geography), executed in a controlled pipeline,
never a raw dump copied to a laptop. Verify the output cannot be
re-linked to subjects before it enters test environments (see the
dotnet-security pack's privacy guide).

## Boundaries

Snapshots and golden files are data too: scrub identifiers, timestamps,
and free text including in failure artifacts (screenshots, traces).
A snapshot containing a real email is a leak with a `.txt` extension.

## Check before merging

- No production-derived rows, dumps, or real identifiers in fixtures.
- Generators are seeded; failures reproduce from the seed.
- Edge cases are placed deliberately, not hoped for from volume.
- Snapshot/artifact scrubbing verified (ids, dates, free text).

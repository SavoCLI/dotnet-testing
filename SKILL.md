# .NET Testing

Writing tests that catch bugs, one small guide at a time. This file is
the router: keep it lean, load the detail only when a topic is in play.

## When this skill runs

At **initial design/planning**, before code exists: what gets tested at
which level, which seams (clocks, ports, fakes) the design needs, and
which contracts will be snapshotted are decisions that shape the code.

And at **review** (`savo stage review` or `savo stage quality-control`),
even if it was not loaded earlier: audit the new tests for weak
assertions, mock choreography, nondeterminism, and missing regression
coverage for changed behaviour. Tests reviewed only for "green" drift
into theatre. Run it at both.

## Stage discipline

- **Research**: route from the task signals below. Decide the level for
  each new behaviour (unit, integration, contract, e2e) before writing it.
- **Confirm**: name the test strategy in the plan: levels, fixtures,
  containers/CI stage placement, and any contract snapshots that will move.
- **Execute**: write tests with the code (or first, for rules), keep them
  deterministic, and grow builders instead of copy-pasted setups.
- **Quality control / review**: check assertion strength, flake sources,
  coverage of changed lines, and that bug fixes carry regression tests.

## Routing table

| When the task mentions | Load |
| --- | --- |
| test strategy, pyramid, unit vs integration vs e2e, what to test | `fundamentals/test-strategy-and-pyramid.md` |
| test naming, Arrange Act Assert, assertion quality, readability | `fundamentals/readable-tests-arrange-act-assert.md` |
| mocking, Moq, NSubstitute, fakes, stubs, spies, test doubles | `unit/mocks-fakes-stubs.md` |
| flaky tests, DateTime.Now, TimeProvider, seeding, culture, parallel interference | `unit/determinism-time-random-culture.md` |
| test data builders, AutoFixture, Bogus, object mothers, golden values | `unit/test-data-builders.md` |
| property-based testing, FsCheck, invariants, shrinking | `property/property-based-testing.md` |
| WebApplicationFactory, API integration tests, pipeline tests, test auth | `integration/web-api-integration-tests.md` |
| Testcontainers, Docker fixtures, Postgres/Redis/Kafka in tests | `integration/testcontainers.md` |
| database tests, EF InMemory vs SQLite, migration tests, test doubles for data | `integration/database-integration-tests.md` |
| architecture tests, NetArchTest, module boundaries, public API surface | `architecture/architecture-tests.md` |
| contract tests, snapshot/approval tests, OpenAPI snapshots, golden files | `contracts/contract-and-snapshot-testing.md` |
| load testing, BenchmarkDotNet, NBomber, percentiles, performance in CI | `performance/load-and-benchmark-testing.md` |
| mutation testing, Stryker, weak assertions, survivor mutants | `quality/mutation-testing.md` |
| code coverage, coverlet, coverage gates, patch coverage | `quality/coverage-gates.md` |
| flaky tests, retries, quarantine, parallel CI, test sharding | `ci/flaky-tests-and-parallel-ci.md` |
| Playwright, browser tests, e2e UI tests, locators | `browser/browser-automation-testing.md` |
| accessibility, a11y, WCAG, axe, keyboard/screen reader testing | `browser/accessibility-testing.md` |
| concurrency tests, race conditions, deadlock tests, TaskCompletionSource gates | `concurrency/concurrency-testing.md` |
| characterization tests, golden master, legacy code, refactoring untested code | `fundamentals/characterization-tests-for-legacy-code.md` |
| async tests, async void, sync-over-async in tests, cancellation tests, test timeouts | `unit/async-testing-pitfalls.md` |
| security tests, fuzzing, authorization matrix, negative tests, SharpFuzz | `security/security-testing-and-fuzzing.md` |
| synthetic data, production data in tests, anonymized fixtures, PII in tests | `unit/synthetic-test-data-and-privacy.md` |
| visual regression, screenshot tests, pixel diffs, baselines | `browser/visual-regression-testing.md` |

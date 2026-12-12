# dotnet-testing

A Savo skill pack for writing tests that actually catch bugs in .NET
systems. It is a set of small, single-topic guides an LLM loads on
demand through Savo, so only the context a task actually needs enters
the conversation: test strategy and the pyramid, readable
Arrange-Act-Assert tests, mock discipline, determinism for time and
randomness, test-data builders, property-based testing,
`WebApplicationFactory` and Testcontainers integration, architecture
and contract tests, load/benchmark testing, mutation and coverage
gates, flaky-test CI hygiene, Playwright browser tests, accessibility
testing, and concurrency testing.

This pack runs at two moments that matter. At **initial design and
planning**, because test level choices, seams for clocks and ports,
fixture strategy, and contract snapshots shape the code that gets
written. And again at **review** (quality-control and final-review
stages), where new tests are audited for weak assertions, mock
choreography, nondeterminism, and missing regression coverage. A
suite that only ever gets asked "is it green?" drifts into theatre;
this pack exists to keep it honest.

## Install and use

```bash
savo install github:SavoCLI/dotnet-testing
savo install github:SavoCLI/dotnet-testing -g   # global
savo get-skills testing
savo read dotnet-testing unit/mocks-fakes-stubs.md
savo stage review                               # load at review time
```

In a task prompt, ask the LLM to use Savo (`savo introduce`), then let
it route by tag and load guides as topics come up. The guides are small
on purpose: each states a rule, the mechanism that makes the naive
approach fail, the shape to use instead, where it stops applying, and
the checks to run before merging.

## Categories

| Category | Guides |
| --- | --- |
| `fundamentals/` | Test strategy and the pyramid, readable Arrange-Act-Assert tests, characterization tests for legacy code |
| `unit/` | Mocks/fakes/stubs/spies, determinism (time, random, culture, parallelism), test-data builders, async testing pitfalls, synthetic data and test-data privacy |
| `property/` | Property-based testing with FsCheck, invariants and shrinking |
| `integration/` | Web API integration tests, Testcontainers, database test doubles |
| `architecture/` | Architecture tests as executable dependency and convention rules |
| `contracts/` | Contract, snapshot, and OpenAPI golden-file testing |
| `performance/` | BenchmarkDotNet and load testing discipline |
| `quality/` | Mutation testing with Stryker, coverage gates that mean something |
| `ci/` | Flaky-test triage, quarantine, parallel and sharded CI |
| `browser/` | Playwright browser automation, visual regression baselines, accessibility testing |
| `security/` | Authorization-matrix negative tests and fuzzing parsers/codecs |
| `concurrency/` | Deterministic race/deadlock reproduction with gates and invariants |

## Stance

Tests are production code with a different job: they buy change
confidence. Prefer behaviour assertions over interaction choreography,
determinism over retries, real infrastructure at the seams that carry
risk (containers, real engines) over fakes that smooth over semantics,
and regression tests for every bug fixed. Coverage and mutation scores
are flashlights for finding weak tests, not targets to game.

Part of the `SavoCLI` skill family. See the `savo-skills` contributor
guide (`Creating-A-Skill.md`) for how guides like these are written and
kept small.

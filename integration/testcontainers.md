# Testcontainers for real infrastructure

Load when: Testcontainers, container fixtures, Postgres tests, Redis tests, Kafka tests, wait strategies, Docker in CI.

## Rule

When behaviour depends on a real server (database dialect, broker
semantics, Redis eviction), test against the real server in a container
scoped to the test class/collection, with deterministic readiness
waits, not sleeps. In-memory fakes that smooth over the actual
semantics are how staging incidents get green CI.

## Fixture shape

```csharp
public sealed class PostgresFixture : IAsyncLifetime
{
    public PostgreSqlContainer Container { get; } = new PostgreSqlBuilder()
        .WithDatabase("tests")
        .WithWaitStrategy(Wait.ForUnixContainer()
            .UntilExternalTcpPortIsAvailable(5432))
        .Build();

    public string ConnectionString => Container.GetConnectionString();

    public Task InitializeAsync() => Container.StartAsync();
    public Task DisposeAsync() => Container.DisposeAsync().AsTask();
}
```

- **Lifetime**: one container per test class/collection with isolated
  databases/schemas per test class (or per test, if your suite affords
  it). Shared mutable fixture state across parallel tests is a flake
  factory; follow `../unit/determinism-time-random-culture.md`.
- **Wait strategies**: wait for the actual port/protocol readiness, not
  `Task.Delay`. A container that accepts TCP is not necessarily a
  database that finished migrations; seed/migrate after start.
- **Configuration**: builders pin image major versions (match
  production's major), database names, and mounts for init scripts.
  Floating `latest` tags make suites non-reproducible.

## CI realities

- Ryuk (the reaper sidecar) cleans up stray containers; ensure Docker
  socket access in CI and on dev machines, and surface a clear skip
  message when Docker is unavailable rather than mysteriously failing.
- Container startup dominates suite time: parallelise across classes,
  reuse read-only seed containers where safe, and tag the slowest
  container suites for their own CI stage if the unit gate must stay
  under a minute.
- Resource limits on CI runners make neighbour noise real; keep payload
  data small and assertions on semantics, not wall-clock performance.

## Boundaries

Testcontainers are for infrastructure-shaped behaviour (SQL dialect,
transactions, broker redelivery). They are not a licence to move all
tests up a level: pure logic still belongs in fast unit tests
(see `../fundamentals/test-strategy-and-pyramid.md`).

## Check before merging

- Images pinned to majors matching production; readiness via wait
  strategies, never sleeps.
- Fixtures dispose containers and isolate data per class/collection.
- No-Docker environments fail with an actionable message or a
  deliberate skip, recorded in CI docs.
- Startup cost is measured and staged appropriately in CI.

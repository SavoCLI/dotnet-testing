# Determinism: time, randomness, culture, parallelism

Load when: flaky tests, DateTime.Now, TimeProvider, random seeding, culture-sensitive tests, parallel test interference, test isolation.

## Rule

A flaky test is a bug in the test (or in the determinism of the code
under test). Remove the nondeterminism sources: wall-clock time, RNG,
ambient culture/timezone, shared state, and ordering assumptions. Do
not paper over flakes with retries; quarantine and fix.

## The usual suspects

- **Wall clock**: code calling `DateTime.Now/UtcNow` directly cannot be
  tested at boundaries (expiry, scheduling, aging). Inject
  `TimeProvider` (`.NET 8+` built-in) or a clock abstraction, and use
  `FakeTimeProvider` in tests to step time deterministically.
- **Randomness**: inject the RNG or seed it. Tests that generate random
  inputs need the seed logged on failure so the case reproduces; on
  failure, print the seed or the generated case.
- **Culture and timezone**: formatting/parsing tests pass on the dev
  machine's locale and fail on CI's. Set culture explicitly in the
  test (or production code takes culture as input), and run suites
  under a second culture/timezone in CI to catch ambient assumptions.
- **Shared mutable state**: static caches, shared files/ports,
  in-memory databases with shared names, and test-order dependencies
  make parallel runs lie. Isolate per test (unique resources) or
  serialize the specific fixture with a collection definition, and
  randomise test order in CI runs to expose coupling.

## Parallelism discipline

xUnit-style parallelization by test class is a speed win only with true
isolation: unique connection strings/database names, unique ports or
in-memory servers, no shared static state mutations. When a fixture
cannot be isolated, mark the collection non-parallel deliberately and
say why in the fixture, instead of discovering it via weekly flakes.

## Triaging a flake

1. Capture the failing run's inputs (seed, culture, time, order).
2. Reproduce locally with those inputs; a flake that only fails "sometimes"
   usually has a missing input in that sentence.
3. Fix the source (usually one of the list above), not the symptom:
   retries and sleeps convert deterministic bugs into slow, still-flaky
   suites.

## Boundaries

Some timing behaviour is genuinely timing-based (timeout policies,
scheduling). Test those with fake clocks, controlled task completion
(`TaskCompletionSource` gates), and short real durations as smoke only.
Never assert on `Thread.Sleep` boundaries.

## Check before merging

- No `DateTime.Now`, unseeded `Random`, or ambient culture in code under
  test without an injected replacement.
- Failure output includes seeds/inputs needed to reproduce.
- Parallel fixtures are isolated or explicitly serialized with reasons.
- CI retries, if any, quarantine-and-file rather than silently pass.

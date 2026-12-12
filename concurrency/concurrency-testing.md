# Testing concurrency

Load when: concurrency tests, race conditions, deadlock tests, TaskCompletionSource gates, stress tests, interleavings.

## Rule

Concurrency bugs hide in schedules, so tests must control scheduling
instead of hoping threads collide. Gate progress with explicit signals,
repeat intentionally, and assert invariants that hold under every
interleaving, not the one ordering that happened to run.

## Controlling interleavings

- Use `TaskCompletionSource` gates and manual-reset events to park
  tasks at exact points (before a lock, mid-transaction, during a
  callback) and release them in the order under test. This turns
  "sometimes deadlocks" into a deterministic reproduction.
- Inject delays at seams (fake clocks, gated dependencies) instead of
  `Thread.Sleep` races; sleeps make suites slow and still flaky.
- For lock-free/atomics code, stress with many tasks hammering the
  structure while asserting invariants (counts sum, no lost updates,
  monotonicity where required), with timeouts so deadlocks fail fast
  and visibly rather than hanging CI.

## What to assert

- **Invariants, not schedules**: final state properties that must hold
  regardless of order (conservation of count, no duplicates, linearizable
  results). Exact interleaving assertions belong only to orchestrated
  gate-driven tests.
- **Deadlock/liveness**: every wait has a test timeout; a hung test
  with a stack dump beats a hung CI job found tomorrow.
- **Cancellation paths**: cancelling mid-operation leaves state
  consistent (no partial writes), tested by cancelling at gates.
- **Backpressure**: producers block or shed as designed when consumers
  stall (see the dotnet-performance pack's pipelines guide).

## Boundaries

Stress tests find classes of bugs, not proofs. For algorithmically
tricky lock-free structures, model-checked or property-based invariant
tests (`../property/property-based-testing.md`) plus review carry more
weight than longer stress runs. Thread-pool starvation scenarios belong
in load tests (see `../performance/load-and-benchmark-testing.md`).

## Check before merging

- Race/deadlock fixes land with a gated, deterministic regression test.
- No sleep-based synchronization anywhere in the new tests.
- Every async test has timeouts; failures dump where tasks were parked.
- Invariants are asserted, not specific thread schedules (unless gated).

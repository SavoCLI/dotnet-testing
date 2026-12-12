# Async testing pitfalls

Load when: async tests, async void tests, deadlock in tests, synchronization context, TaskCompletionSource, CancellationToken tests, test timeouts.

## Rule

Async code under test needs controlled scheduling, not sleeps and hope.
Most async test failures are deterministic once time, context, and
completion order are made explicit inputs instead of ambient accidents.

## Traps

- **Sync-over-async in tests**: `.Result`/`.Wait()` in test code can
  deadlock under a captured synchronization context and hide the very
  bugs the test exists to catch. Tests are `async Task` all the way
  down; `[Fact] async void` is banned because failures vanish into the
  context instead of failing the test.
- **Sleep-based synchronization**: `Thread.Delay`/`Task.Delay` waits
  assert that something probably happened by now. Gate progress with
  `TaskCompletionSource`, fake clocks, or observable state polling with
  a deadline (see `../concurrency/concurrency-testing.md`).
- **Unobserved tasks**: fire-and-forget work started by the SUT (or the
  test) outlives the test and races the next one. Await or explicitly
  drain everything; use a test scope that fails if tasks remain.
- **Cancellation theatre**: asserting a token was passed is not
  asserting behaviour. Cancel at controlled points (gates, fake delays)
  and assert partial state is consistent: no half-written records, no
  leaked leases, cleanup ran.

## Deterministic async patterns

- Fake dependencies whose completion the test releases step by step
  (`TaskCompletionSource` returned from the fake, completed by the test
  after asserting intermediate state).
- `FakeTimeProvider` (or an injected clock) advanced explicitly for
  delays, retries, and expiry paths.
- Timeouts on every await that can hang: a test that deadlocks should
  fail with stacks in seconds, not hold CI until the job timeout.
- Exception assertions use `Assert.ThrowsAsync<T>` (and check the
  exception is not wrapped differently by async machinery than the
  contract promises).

## Boundaries

Some timing behaviour (real timeouts, scheduler fairness) can only be
smoke-tested with real time; keep those few tests short, tolerant, and
labelled. Everything else gets gates and fake time.

## Check before merging

- No `async void` tests, no `.Result` waits, no sleeps as synchronization.
- Interleavings are controlled by gates/fake clocks, with timeouts.
- Cancellation tests assert resulting state, not just token plumbing.
- No orphan tasks survive the end of a test.

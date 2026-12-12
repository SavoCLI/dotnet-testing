# Flaky tests and parallel CI

Load when: flaky tests, test retries, parallel test runs, test sharding, CI test stages, quarantine, order dependence.

## Rule

A flaky test is a failing test with extra steps. Quarantine it visibly,
capture its inputs, and fix the nondeterminism (time, shared state,
ordering, environment); a suite trained to retry until green teaches
everyone to ignore red.

## Sources, in frequency order

- Shared mutable state: statics, databases, files, ports, in-memory
  stores with shared names (see `../unit/determinism-time-random-culture.md`).
- Time: wall-clock assertions, sleeps as synchronization, expiry races
  around minute boundaries.
- Order dependence: test N passes only because test N-1 left state, or
  fails because it ran first. Randomized order in CI exposes this.
- Environment drift: culture, timezone, available fonts/locales, Docker
  in CI, network reachability to real services from unit suites.

## Operating the suite

- **Parallel by isolation**: test classes parallel with per-class
  resources; serialize only what genuinely cannot isolate, declared in
  collection fixtures with reasons.
- **Sharding**: split assemblies/classes across CI agents by duration
  history (balanced shards, not alphabetical chunks); merge TRX/results
  for one report.
- **Quarantine protocol**: known flake → mark quarantined (visible in
  reports, excluded from the gate), ticket with the captured failing
  inputs, owner and deadline. Quarantine without a ticket is deletion
  with extra steps.
- **Retries**: at most for infrastructure-level transient failures at
  the job level (resume the stage), never per-test `retry 3x and pass`
  semantics in the gate. A test that passes on retry must still report
  the first failure.

## Signal quality

- Track flake rate per test like a defect metric; rising flakes precede
  incidents because the same nondeterminism often lives in production
  paths.
- CI runs the fast suite on every PR, integration container suites in
  their own staged jobs, and load/mutation schedules separately
  (see `../performance/load-and-benchmark-testing.md`).
- Failure artifacts (logs, traces, seeds, screenshots for UI tests)
  upload on every red run, pass or fail uploads are noise budgets.

## Check before merging

- No new sleeps, shared-name resources, or order assumptions.
- Flaky tests are quarantined with tickets, not retried silently.
- New parallel suites document their isolation story.
- Stage timing budget is explicit; slow suites moved stages, not gates.

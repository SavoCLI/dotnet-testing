# Load and benchmark testing

Load when: load testing, BenchmarkDotNet, NBomber, k6, performance tests in CI, latency percentiles, soak tests.

## Rule

Benchmarks compare code shapes; load tests compare systems under
realistic traffic. Use BenchmarkDotNet to choose between
implementations of a hot operation, and load tooling (NBomber, k6) to
prove the deployed system holds its SLOs at expected and peak load.
Neither replaces the other, and neither belongs in the pull-request
unit gate.

## Benchmarking discipline

- BenchmarkDotNet with `[MemoryDiagnoser]`, realistic input sizes, and
  warm-up accounted. Report allocations/op alongside time; the fastest
  option that allocates 10x is usually tomorrow's GC incident.
- Benchmark in Release, no debugger, on a quiet machine; CI numbers are
  for regression alarms with generous thresholds, not precise ranking.
- Keep the naive/correct reference implementation as a benchmark
  column and, ideally, a property test oracle
  (see `../property/property-based-testing.md`).

## Load testing discipline

- Model the traffic, don't just blast RPS: closed vs open arrival
  models, think time, per-endpoint mix from production logs, and data
  volume matching production cardinality.
- Assert on percentiles and saturation signals (p95/p99 latency, error
  rate, CPU, pool queue lengths, GC time), not averages. Averages hide
  the tail users feel.
- Include soak (hours at steady load for leaks/growth) and spike tests
  for the incidents you actually fear (deploy thundering herds, retry
  storms, cache-cold mornings).
- Test in an environment shaped like production (sizing, pooling,
  downstream doubles with realistic latency) or label results as
  directional.

## CI placement

- PR gate: unit + integration suites. Benchmarks and load tests run on
  schedule, on merge to main, or behind a manual workflow dispatch,
  with results archived as artifacts and trended.
- Regression alarms: compare architecture-level metrics (allocations
  per request, p95 on the golden endpoint) against a stored baseline
  with tolerance bands tuned wider than CI noise.

## Boundaries

Load tests with production data copies implicate privacy and masking
(see the dotnet-security pack). Synthetic data generators that respect
shape without copying identities are the default.

## Check before merging

- Hot-path changes cite benchmark deltas at realistic sizes.
- Load scenarios model arrival patterns and assert percentiles.
- Results are trended/archived, environments labelled honestly.
- No load test gates PRs at unit-test latency expectations.

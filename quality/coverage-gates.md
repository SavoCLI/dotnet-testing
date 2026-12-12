# Coverage and quality gates

Load when: code coverage, coverlet, coverage thresholds, quality gates, line vs branch coverage, patch coverage.

## Rule

Coverage is a flashlight, not a score to maximize. Gate on *patch*
coverage (new/changed lines are tested) and on suite signals that
correlate with escaped defects, and use branch coverage to find
unexercised decisions. A repo-wide percentage target rewards testing
getters while rules go unverified.

## Metrics that mean something

- **Patch/diff coverage**: changed lines exercised by tests. High-value,
  cheap to gate (fail below, say, 80% on new code with human review of
  the gaps), and gameable only by claiming the lines are trivial, which
  reviewers can judge.
- **Branch coverage** on domain logic: surfaces the else-paths and
  boundary conditions line coverage misses.
- **Mutation score** (see `mutation-testing.md`) for assertion strength
  on core assemblies, scheduled rather than per-PR.

## Tooling shape

- `coverlet` collector in test projects, Cobertura/XML output to CI,
  merged from unit + integration runs before reporting (one layer's
  number alone misleads).
- Exclusions are declared for generated code, DTOs with no behaviour,
  and framework glue, with reasons in the collector settings; blanket
  exclusions to hit a number recreate the problem.

## Failure modes to avoid

- Tests written to execute lines: calling a method and asserting
  nothing (or `Assert.True(true)`) to raise the percentage. Mutation
  runs expose this; reviewers should too.
- Threshold theatre: a 90% gate nobody can meet becomes a waiver
  factory. Ratchet from current reality upward.
- Coverage of tests themselves counted toward product coverage; keep
  test assemblies out of the denominator.

## Boundaries

Coverage claims belong in the same honesty frame as performance
claims: state the layer measured (unit only vs merged), the denominator
(exclusions), and the date. A bare percentage in a badge is marketing.

## Check before merging

- Patch coverage gate exists and gaps are reviewed, not waived silently.
- Exclusions are enumerated with reasons.
- Metrics merge unit+integration; denominators exclude tests/generated.
- Assertions, not just execution, are spot-checked on new code.

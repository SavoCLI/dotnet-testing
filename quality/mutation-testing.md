# Mutation testing

Load when: mutation testing, Stryker, weak assertions, survivor mutants, test effectiveness.

## Rule

Coverage says code ran; mutation testing asks whether your assertions
noticed when the code changed. Mutators flip operators, negate
conditions, alter constants and remove statements; surviving mutants
are tests that executed the line without verifying its behaviour.

## Reading results

- **Killed**: a test failed under the mutation. The line is verified.
- **Survived**: all tests still passed. Either the assertion is too
  weak (the common case) or the mutation is equivalent (no observable
  difference, e.g. dead code). Survivors are a prioritized reading list
  of your weakest assertions.
- **No coverage**: the mutant never ran, which coverage reports already
  flag. Mutation score refines coverage: killed / (killed + survived).

## Operating Stryker.NET

- Scope mutation runs to changed assemblies or the domain layer in PRs;
  full-solution mutation belongs in scheduled/nightly jobs. It is
  minutes-to-hours of compute, not a per-commit gate for large suites.
- Thresholds as ratchets (fail below baseline, never demand 100%):
  equivalent mutants and framework-generated code cap the achievable
  score, and chasing the last points breeds assertion theatre.
- Treat survivor clusters as design feedback: a method whose every
  mutant survives is usually tested only for "does not throw".

## Boundaries

Mutation testing proves sensitivity of tests to behaviour changes in
the mutated code, not requirement correctness. Pair with coverage for
reach and with reviews for meaning. Generated code and third-party
shims are excluded deliberately.

## Check before merging

- New logic has assertions strong enough to kill obvious mutants
  (boundary flips are the cheap first check).
- Scheduled mutation runs exist for core assemblies with a ratchet.
- Survivor reports are triaged periodically, not archived unread.

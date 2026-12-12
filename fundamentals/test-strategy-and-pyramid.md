# Test strategy and the pyramid

Load when: test strategy, test pyramid, unit vs integration vs e2e, what to test, few tests, slow tests, quality gates.

## Rule

Test behaviour at the cheapest level that can catch the failure, and
ratio the suite like a pyramid: many fast unit tests, fewer integration
tests through real infrastructure seams, a handful of end-to-end tests
for critical user journeys. An inverted pyramid (mostly e2e) is slow,
flaky, and uninformative about where things broke.

## Choosing the level

- **Unit**: pure decisions, calculations, state transitions, rule
  engines. Milliseconds each, hundreds of them, pinpoint failures.
- **Integration**: wiring reality: HTTP pipeline + auth + database +
  serialization. The failures here are contract failures unit tests
  structurally cannot see (binding, routing, DI lifetimes, SQL
  translation).
- **End-to-end**: one or two critical journeys through the real UI/API
  as a smoke alarm. If an e2e test is the only thing covering a rule,
  the rule is under-tested by construction.

## What deserves a test at all

- Business rules and invariants (the expensive bugs live here).
- Boundaries: parsing, empty/null/max inputs, permission edges,
  failure paths, retry and timeout behaviour.
- Regressions: every production bug gets a test that fails without the
  fix, at the lowest level that reproduces it.
- Public contracts: API shapes, file formats, serialized DTOs.

Trivial getters, framework behaviour, and generated code earn tests only
when a wrapper around them carries logic.

## Boundaries

100% coverage is not a strategy; it optimizes line execution, not
risk. A small suite with strong assertions on rules and contracts beats
a large suite asserting mocks were called. Pyramid ratios are
guidelines by surface: a pure library is almost all unit; a thin API
over a database inverts toward integration legitimately.

## Check before merging

- New behaviour has tests at the cheapest level that catches its
  failure class.
- Every bug fix lands with its regression test.
- E2E count stays small and journey-level; details live below.
- Suite runtime is reported; unit suite stays in seconds.

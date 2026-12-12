# Mocks, fakes, stubs and spies

Load when: mocking, Moq, NSubstitute, fakes, stubs, spies, test doubles, mocking everything, brittle tests.

## Rule

Use the lightest double that expresses the dependency honestly: stubs
return canned answers, fakes are working in-memory implementations,
spies record calls on a real object, mocks verify interactions. Mocking
the system under test's own internals is how suites become change
detectors that punish refactors instead of catching bugs.

## Choosing

| Double | Shape | Use for |
| --- | --- | --- |
| Dummy | passed but never used meaningfully | filling constructor slots |
| Stub | returns canned values, no assertions | controlling inputs (clock, config, gateway replies) |
| Fake | functional in-memory implementation | repositories, stores, queues the SUT drives in many tests |
| Spy | real object wrapped with call recording | asserting a real collaborator was invoked |
| Mock | expectations verified after the fact | narrow ports where the interaction *is* the behaviour (mailer send, event publish) |

State-based assertions on the fake (query the in-memory store after the
act) age far better than interaction expectations. For a repository
fake, asserting "order is retrievable" survives refactors; asserting
"Save was called once with this graph" does not.

## The interface-segregation tax

Mock-heavy pain usually means the seam is wrong: a 30-method service
interface forces 29 stubbed members per test. Narrow ports per
capability (one interface per external concern) make doubles honest and
tests readable. If a test needs a setup ritual of ten `ReturnsAsync`
lines, the production design is asking for a fake or a redesign.

## Pitfalls

- Mocking concrete classes with heavy constructors, sealed types, or
  static calls (`DateTime.Now`, `Guid.NewGuid`) drags mocking frameworks
  into contortions. Introduce a seam (clock, id generator, factory) in
  production code instead; that is design feedback, not test debt.
- `ReturnsAsync(null)` defaults hiding contract violations: configure
  doubles to fail loudly on unexpected calls in strict suites.
- Over-verification (`VerifyAll`) turns every refactor into a test
  edit. Verify the few interactions that are the behaviour.

## Boundaries

Pure domain logic needs no doubles at all; if everything is mocked, the
unit under test is a forwarding layer and belongs in integration tests.
External infrastructure (databases, HTTP) gets fakes at service seams
in unit tests and real instances in integration tests (see
`../integration/testcontainers.md`).

## Check before merging

- Each double is classifiable (stub/fake/spy/mock) and the lightest fit.
- Assertions prefer observable state over call counts, except at ports.
- No mocking of the SUT's own concrete internals or statics without a seam.
- Unexpected calls fail loudly rather than returning default nulls.

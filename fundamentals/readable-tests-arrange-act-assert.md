# Readable tests: Arrange, Act, Assert

Load when: test naming, Arrange Act Assert, assertion quality, test readability, one assert per test, descriptive test names.

## Rule

A test is documentation that executes. Name it for the behaviour it
protects, keep Arrange/Act/Assert visibly separated, and assert outcomes
worth caring about exactly once logically. A test nobody can diagnose
from its failure output is a liability with a green tick.

## Naming that pays rent

Method name states subject, condition, and outcome:

```csharp
[Fact]
public async Task CreateOrder_WhenStockInsufficient_ThrowsAndDoesNotReserve()
```

`CreateOrder_Works`, `Test1`, and `HappyPath` force a code read to learn
what failed. Given/When/Then phrasing in the name works equally well;
consistency within a suite matters more than the exact convention.

## Assertion discipline

- Assert the outcome that matters (returned value, persisted state,
  thrown type with message), not the internal conversation a mock had.
  Interaction assertions (`Received(1)`) are legitimate for ports and
  adapters, brittle as a substitute for behaviour anywhere else.
- One logical assertion per test. Multiple independent claims belong
  in separate tests so failures point at one thing; a loop asserting
  per item inside one test hides which item failed.
- For collections, assert the whole expected sequence. Approximate
  checks (`Contains`, `Any`) pass code that produces wrong extras of
  the right type.
- Failure output should show expected vs actual without a debugger:
  fluent assertion libraries earn their keep here.

## Organization

- Group by system under test (one test class per class/behaviour area,
  nested classes per scenario family where the framework supports it).
- Shared setup lives in builders/factories (see
  `../unit/test-data-builders.md`), not in ever-growing constructors.
- Comments in tests explain *why* an odd input matters; the code itself
  must explain *what* happens.

## Boundaries

Some tests legitimately assert several facets of one result (a response
DTO's fields). The rule is one logical behaviour, not one syntactic
`Assert.` call.

## Check before merging

- Failure messages alone identify subject, condition, and divergence.
- No test name requires reading the body to understand.
- Assertions check outcomes, not call choreography, except at ports.
- No loop-of-assertions without per-item context in failure output.

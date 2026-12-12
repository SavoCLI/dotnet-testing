# Test data builders and object mothers

Load when: test data builders, AutoFixture, Bogus, object mother, factories, random test data, golden values.

## Rule

Build test objects through named builders whose defaults are valid and
whose overrides state exactly the variation under test. Inline
ten-property object initializers in every test are maintenance debt;
fully random objects are assertions nobody can read.

## Builder shape

```csharp
public static class OrderBuilder
{
    public static OrderDraft Draft() => new()
    {
        CustomerId = Guid.Parse("11111111-1111-1111-1111-111111111111"),
        Lines = [new OrderLine("SKU-1", 2, 10m)],
    };

    public static OrderDraft DraftWithTotal(decimal total) =>
        Draft() with { Lines = [new OrderLine("SKU-1", 1, total)] };
}
```

- Defaults are stable, valid, and boring. The delta a test cares about
  is visible at the call site: `DraftWithTotal(0m)`, not a property
  list screenshot.
- Builders live with the tests (or a shared testing support project),
  never in production assemblies.
- For entities with invariants, builders construct via the same
  factories/constructors production uses, so tests exercise the real
  guards instead of bypassing them with reflection or `init` back doors.

## Random data, used carefully

Generators (Bogus, AutoFixture customizations) are excellent for volume
and edge inputs, poor as defaults: random strings and dates make failure
output unreadable unless seeds/cases are captured (see
`determinism-time-random-culture.md`). Prefer:

- Fixed golden values for behaviour assertions.
- Seeded generators for fuzz-ish coverage, with the seed printed on failure.
- Property-based generation where invariants matter
  (see `../property/property-based-testing.md`).

AutoFixture-style auto-completion hides which properties the SUT actually
reads; customize specimens for the properties under test and freeze the
rest deliberately.

## Boundaries

Builders shared across suites become a contract: changing a default can
break fifty tests for unrelated reasons. Keep builder scope local to the
fixture area, and treat cross-suite builders like production test-support
API with the same care.

## Check before merging

- Each test's interesting variation is visible in one or two builder calls.
- Defaults satisfy production invariants via public construction paths.
- Random generation is seeded and reproducible from failure output.
- No production-visible test-only constructors/back doors added for tests.

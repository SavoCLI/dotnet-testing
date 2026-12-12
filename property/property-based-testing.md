# Property-based testing

Load when: property-based testing, FsCheck, Hypothesis-style tests, invariants, shrinking, generators, edge cases.

## Rule

Example tests check the cases you thought of. Property tests check the
ones you did not: state an invariant over all generated inputs, let the
generator hunt, and let shrinking reduce failures to the smallest
reproducible case. Reach for them where correctness is a rule over a
domain, not a list of scenarios.

## Shape

```csharp
[Property]
public Property OrderTotal_is_sum_of_lines(UTVCustomer customer, PositiveInt quantity, Money unitPrice)
{
    // invariants: totals add up, rounding is consistent, never negative
}
```

With FsCheck (the standard .NET property library): `[Property]`
methods returning `Prop.ForAll` chains, custom `Arbitrary<T>` generators
constrained to valid domains, and `Shrink` behaviour so failures arrive
minimal. The property states the invariant; the framework explores
counterexamples including boundaries nobody enumerates by hand
(empty, maximal, unicode, leap dates, overflow neighbours).

## Where it earns its keep

- Parsers and formatters (round-trip: parse(format(x)) equals x).
- Money, date, and unit arithmetic. Rounding and overflow bugs are
  generator catnip.
- State machines and collections logic (set operations, ordering,
  merge/split invariants).
- Protocol codecs and serialization (encode/decode round-trips).
- Optimizations: the fast path must equal the naive reference
  implementation on every generated input; keep the naive version under
  test as oracle.

## Discipline

- Constrain generators to the valid domain; a property over invalid
  inputs tests your generator, not the code.
- Keep properties deterministic: seeds matter, and failures must print
  the shrunk case. Treat a shrinking failure as a gift, minimize it
  into a named example test afterwards.
- Runtime discipline: property tests run thousands of cases; keep them
  in the fast suite by keeping the SUT allocation-light, or tag the
  heavy ones for CI stages.

## Boundaries

Workflow and UI behaviour are not properties; they are scenarios for
example tests. Property testing complements, never replaces, named
regression tests for known bugs.

## Check before merging

- Invariant stated over the domain, not over one example input.
- Generators encode validity constraints; seeds/shrunk cases reported.
- Failures distilled into named example tests once found.
- Property runtime fits the intended CI stage.

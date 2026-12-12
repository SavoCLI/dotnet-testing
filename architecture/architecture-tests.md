# Architecture tests as executable rules

Load when: architecture tests, NetArchTest, layer dependencies, module boundaries, cyclic dependencies, public API surface tests.

## Rule

Turn the architecture's non-negotiables into tests the build enforces:
dependency direction, module isolation, naming/attribute conventions,
and public API surface. Rules that live only in diagrams and wikis are
suggestions; rules in tests are load-bearing.

## Shape (NetArchTest-style)

```csharp
[Fact]
public void Domain_does_not_depend_on_infrastructure()
{
    var result = Types.InAssembly(typeof(Order).Assembly)
        .Should().NotHaveDependencyOnAny("MyApp.Infrastructure")
        .GetResult();
    Assert.True(result.IsSuccessful, string.Join("; ", result.FailingTypeNames ?? []));
}
```

- **Dependency rules**: inner layers must not reference outer ones;
  features must not reach into other features' internals; the domain
  depends on nothing but the BCL and its own abstractions.
- **Convention rules**: controllers are sealed/named/suffixed, DTOs live
  in contract namespaces, types in `Domain` carry no ASP.NET/EF types.
- **Public API surface**: snapshot the exported API (PublicApiGenerator
  style) so adding a public member is a reviewed diff, just like a
  schema change. Unreviewed API growth is how surface area becomes debt.

## Operating the suite

- Failures must print the offending types; a rule that says "failed"
  without showing the dependency chain gets disabled by Tuesday.
- Exemptions are explicit, small, and dated (a known legacy coupling
  with a removal ticket beats a blanket namespace exclusion).
- Run architecture tests in the fast unit stage: they inspect loaded
  assemblies and cost milliseconds compared to integration suites.

## Boundaries

Architecture tests encode decisions already made; they cannot make the
decision. Pair them with ADRs (short decision records) so a failure
points at the *why*, not just the *what*. Over-specifying style as
architecture tests (exact class suffixes everywhere) creates friction
without protection: test boundaries and directions, not taste.

## Check before merging

- New project/module references respect the dependency rules by test.
- Public API snapshot diffs are reviewed like contract changes.
- Exemptions are enumerated, dated, and ticketed.
- Failure output names violating types and dependencies.

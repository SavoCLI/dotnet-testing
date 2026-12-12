# Web API integration tests

Load when: WebApplicationFactory, integration tests ASP.NET, TestServer, API contract tests, auth in tests, pipeline tests.

## Rule

Exercise the real pipeline: routing, binding, middleware, auth, DI
lifetimes, and serialization exactly as clients experience them. Unit
tests with mocked `HttpContext` cannot catch the failures this layer
exists for (wrong binding source, missing auth metadata, unwired
scoped service).

## Harness shape

```csharp
public sealed class ApiFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder) =>
        builder.ConfigureServices(services =>
        {
            // replace DbContext registration with the test store
            // replace downstream clients with fakes
            // swap authentication for a test scheme minting chosen principals
        });
}
```

- Top-level statements generate an internal `Program`; add
  `public partial class Program { }` to the app so the factory can see it.
- Substitute at the composition root only. Product code carries no
  test hooks, environment branches for tests, or public setters added
  for the harness.
- Authentication: a test scheme that builds principals from headers is
  the standard seam. Test anonymous, wrong-role, and happy-path
  principals explicitly; object-level checks get cross-user cases
  (see the dotnet-security pack's IDOR guide).
- The factory client traverses the full middleware stack, so assert on
  the wire contract: status codes, `ProblemDetails` shapes, headers,
  JSON property names and casing.

## Database for API tests

Prefer a real engine via Testcontainers or SQLite in-memory over the
EF InMemory provider for anything touching queries/transactions:
InMemory does not enforce relational constraints and translates
queries differently, so green tests can hide red production. The
tradeoff detail lives in `database-integration-tests.md`.

## Boundaries

Integration tests are slower and fewer; domain rules belong in unit
tests below. If every service call needs the full host, the service
boundaries are probably wrong rather than the tests.

## Check before merging

- New endpoints ship with pipeline-level tests (happy + unhappy paths).
- Auth principals cover anonymous, insufficient, and sufficient cases.
- Contract assertions check wire shapes, not internal call counts.
- Contract/OpenAPI snapshot updated deliberately when shapes change
  (see `../contracts/contract-and-snapshot-testing.md`).

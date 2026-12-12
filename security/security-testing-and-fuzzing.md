# Security testing and fuzzing

Load when: security tests, fuzzing, authorization matrix tests, negative security tests, SharpFuzz, penetration test automation, abuse cases.

## Rule

Security properties get negative tests: the forbidden request, the
cross-tenant id, the malformed payload, the oversized input. A suite
that only proves legitimate users succeed proves nothing about attackers.

## Authorization matrix tests

- Table-drive principals (anonymous, user A, user B, wrong role, admin)
  against operations (read/update/delete/export per resource) and
  assert the designed status per cell, including object-level cases:
  user A touching user B's object returns 404/403 as designed (see the
  dotnet-security pack's object-level authorization guide).
- Cover the boring bypasses: id in query vs route, batch endpoints,
  nested resources, alternate verbs on the same path.
- Keep the matrix data-driven so adding a principal or operation is a
  row, not a new test file.

## Fuzzing parsers and codecs

- Fuzz anything that parses attacker-controlled bytes into structure:
  custom parsers, file format readers, protocol decoders, deserializers.
  SharpFuzz/libFuzzerDotNet harnesses run as fuzz targets in CI
  schedules, with crashes becoming regression tests on fix.
- Property-based generators (see `../property/property-based-testing.md`)
  double as structured fuzzing when invariants are the oracle; fuzzing
  adds hostile mutation beyond valid-domain generation.
- Seed corpora from real fixtures plus the regression cases found;
  a fuzzer without seeds rediscovers shallow bugs slowly.

## Dependency and configuration checks

- NuGet audit warnings fail the build or carry dated waivers (see the
  dotnet-security pack's supply-chain guide).
- Header/auth configuration assertions belong in integration tests:
  security headers present, unauthenticated requests rejected,
  dev-only surfaces absent in production-shaped configuration.
- Secret scanning gates merges (dotnet-security pack, CI secret
  scanning guide); test fixtures use synthetic secrets only.

## Boundaries

Automated security tests are regression nets, not a penetration test.
Schedule periodic manual/NDAST review for business-logic abuse cases
(pricing manipulation, workflow skipping) that matrices do not invent.
Fuzzers find robustness bugs (crashes, hangs, huge allocations); they
do not prove authorization correctness.

## Check before merging

- New endpoints/resources extend the authorization matrix.
- Parsers have fuzz targets or property tests with hostile inputs.
- Dependency/header/config assertions run in CI with waivers dated.
- Crashers from fuzzing become named regression tests.

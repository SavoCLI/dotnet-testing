# Contract and snapshot testing

Load when: contract tests, snapshot tests, approval tests, OpenAPI snapshot, golden files, serialization compatibility.

## Rule

Anything another process consumes is a contract: APIs, serialized
payloads, file formats, event schemas. Snapshot the contract, diff it
in review, and make breaking changes a deliberate, versioned event
instead of a runtime surprise for consumers.

## Shapes

- **OpenAPI snapshots**: render the schema in a test, store it as a
  golden file, compare on every build. Diffs are reviewed like code;
  regenerated clients (see the dotnet-http pack's client-generation
  guide) update in the same PR.
- **Approval/snapshot libraries** (Verify-style): serialize the
  interesting output (response body, event payload, generated code,
  report) and compare against the accepted snapshot file. Received
  files on mismatch make the diff concrete.
- **Serialization compatibility**: pin golden payloads for versioned
  DTOs/events and assert old payloads still deserialize, new payloads
  carry additive-only changes. Unknown-member tolerance is tested, not
  assumed.

## Operating the snapshots

- Scrub nondeterminism before snapshotting: dates, Guids, ordering,
  machine paths. A snapshot that changes every run teaches the team to
  auto-accept it, which disables the control.
- Accepting a new snapshot is a reviewed act (diff read, breakage
  judged against consumers), never a `-accept` reflex in CI.
- Consumer-driven contracts (provider states published by consumers)
  scale this pattern across teams: the provider verifies against
  consumer expectations in its own pipeline.

## Boundaries

Snapshots prove sameness, not correctness. A snapshot of wrong output
locks the wrongness in unless a human reads the first approval. Pair
snapshots with behaviour assertions on the golden paths.

## Check before merging

- Contract-affecting changes include snapshot diffs in the PR.
- Snapshots contain no timestamps, random ids, or machine paths.
- Breaking diffs carry a version decision, not just acceptance.
- Old-payload deserialization is asserted for versioned formats.

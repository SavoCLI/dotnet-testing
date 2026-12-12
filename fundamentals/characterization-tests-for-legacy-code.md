# Characterization tests for legacy code

Load when: characterization tests, golden master, legacy code, refactoring untested code, approval tests, pinning behaviour.

## Rule

Before refactoring code with no tests, pin its current observable
behaviour with characterization (golden-master) tests, even where the
behaviour looks wrong. The point is not to bless bugs forever; it is to
make change safe by knowing exactly what moved.

## The pass

1. **Pick a seam worth pinning.** A public method, endpoint, CLI
   command, or file format with inputs you control and outputs you can
   observe deterministically.
2. **Drive representative and edge inputs** through it: empty, maximal,
   malformed, boundary values, the weird case support sees weekly.
   Capture outputs (return values, serialized bytes, side effects on
   fakes) as approved snapshots (see
   `../contracts/contract-and-snapshot-testing.md`).
3. **Refactor under the pin.** Run the characterization suite after
   every structural step. A diff means behaviour changed: fix the
   refactor, or consciously re-approve the snapshot with the change
   explained in review.
4. **Replace pins with intent over time.** As the area gains real
   behaviour tests, characterization snapshots shrink to regression
   coverage of formats and edge outputs.

## Determinism first

Characterization only works on observable, repeatable behaviour. Pin
down time, randomness, ordering, and culture (see
`../unit/determinism-time-random-culture.md`) before snapshotting, or
every run diffs for the wrong reason and the team learns to auto-accept.

## Boundaries

A characterization test that approves a security bug (leaked data,
missing auth check) locks the bug in as "expected". Read first
snapshots with security eyes; where current behaviour is wrong, pin the
correct behaviour and let the refactor proposal include the fix
explicitly. Characterize behaviour, not implementation: call counts and
private state make refactors impossible by design.

## Check before merging

- Seam is public/observable with deterministic inputs and outputs.
- Snapshots cover representative and edge inputs, scrubbed of time/ids/order noise.
- Refactors keep the suite green or re-approve diffs deliberately.
- Known-wrong pinned behaviour is ticketed, not silently blessed.

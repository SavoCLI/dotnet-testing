# Visual regression testing

Load when: visual regression, screenshot tests, pixel diffs, Playwright screenshots, design drift, baseline images.

## Rule

Screenshot diffs catch unintended layout changes that DOM assertions
miss, and cry wolf over rendering noise until nobody reads them. Use
them narrowly, baseline deterministically, and treat every accepted
diff as a reviewed design change.

## Operating baselines

- Pin the rendering environment: same browser version, OS fonts,
  viewport, device scale factor, forced colour scheme, and locale.
  Font rendering differences across machines are the number-one source
  of false diffs; containerised runs with pinned images make baselines
  portable.
- Freeze animation, clocks, randomness, and network data in shots
  (seeded data, fake time, disabled animations). A baseline that
  includes "current date" breaks daily for non-visual reasons.
- Thresholds per area, not globally: allow antialiasing tolerance in
  text, stricter comparison on layout-critical components. A single
  global threshold either misses real regressions or flags modality.
- Accepting a new baseline is a design review: the diff image sits in
  the PR like any other change, with the reason recorded.

## What it is for

- Layout regressions from CSS/framework upgrades.
- Component states (empty, loading, error, long-content) that DOM
  assertions cannot judge.
- Cross-viewport breakage (mobile overflow, clipped actions).

## Boundaries

Visual tests do not prove behaviour, accessibility, or performance.
Pair with semantic browser tests (`browser-automation-testing.md`) for
flows and accessibility testing for semantics; a pixel-perfect,
keyboard-hostile page passes screenshots and fails users. Keep the
shot list small and stable: hero pages and components, not every route
in every state.

## Check before merging

- Baselines generated in pinned environments, diffs reviewed as design.
- Animations/clocks/random data frozen in every shot.
- Thresholds scoped per component/area with reasons.
- Shot inventory stays small; new shots justify themselves.

# Browser automation testing (Playwright)

Load when: Playwright, browser tests, end-to-end UI tests, locators, flaky UI tests, visual regression.

## Rule

Drive the real browser for the few journeys that justify it, using
role/text/test-id locators and web-first assertions that auto-wait.
Sleeps, CSS-path locators, and coordinate clicks are how UI suites
become the flakiest thing in CI.

## Locator discipline

- Prefer semantic locators in order: `getByRole`, `getByLabel`,
  `getByText`, `getByTestId`. These survive redesigns that break class
  or XPath selectors, and they double as accessibility checks; a page
  whose button has no accessible name fails the locator for the right
  reason.
- Never assert on implementation details (internal state classes,
  framework ids) that styling changes churn.

## Waiting done right

- Use web-first assertions (`Expect(locator).ToBeVisibleAsync()`,
  `ToHaveTextAsync` with polling) instead of `WaitForTimeout`/`Sleep`.
  Playwright retries until timeout, so the test expresses intent and
  the framework absorbs loading jitter.
- Synchronise on observable state (URL, toast, network idle where
  meaningful), not on arbitrary delays. Seeding data through APIs
  directly is faster and stabler than driving creation through the UI,
  except for the one journey that is itself the creation flow.

## Suite shape

- A handful of golden journeys in the PR gate; broader browser matrix
  (browsers, viewports) on schedule or weekly. Mobile emulation covers
  layout paths, not device behaviour.
- Traces/screenshots/video captured on failure (Playwright tracing is
  the time machine for flake triage). Visual regression, where used,
  baselines with tolerance for font rendering differences and lives
  outside the fast gate.
- Test data isolation per run: unique accounts/data per worker, API
  reset endpoints in test environments only.

## Boundaries

Browser tests prove the assembled product in a browser; they are the
worst place to debug business rules (use unit tests) or API contracts
(use integration tests). If a journey needs fifteen setup clicks, the
setup belongs in API calls through a test data builder.

## Check before merging

- Locators are semantic; no sleeps, no CSS/XPath-first selectors.
- Assertions auto-wait on observable state; failure artifacts captured.
- Journeys stay few, critical, and isolated with unique test data.
- Accessibility-breaking locators fixed in markup, not worked around.

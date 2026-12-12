# Accessibility testing

Load when: accessibility, a11y, WCAG, axe, keyboard navigation, screen reader testing, focus management.

## Rule

Accessibility is behaviour, not decoration: keyboard operability, focus
order, names/roles, and contrast are testable properties of the UI.
Automated scans catch a third of issues; the keyboard walk and screen
reader pass catch the rest.

## Automated layer

- Run axe-core (via Playwright or direct injection) against key pages
  in CI: missing labels, contrast failures, landmark/nesting errors,
  and ARIA misuse surface immediately. Violations fail the build like
  broken locators, not warnings nobody reads.
- Fix the markup, not the scan: suppressing rules wholesale to go green
  converts the tool into a rubber stamp. Per-instance suppressions
  carry reasons and expiry, like coverage exclusions.

## Manual layer (the part automation misses)

- **Keyboard-only walk**: tab order follows visual/logical order,
  focus is always visible, modals trap and return focus, skip links
  work, every action reachable without a pointer.
- **Screen reader pass** on critical journeys: names and roles announce
  correctly (`button` is a button, icon-only controls have labels),
  status changes are announced (live regions), form errors are
  associated and described (`aria-describedby`, `aria-invalid`).
- **Zoom/reflow**: 200% zoom and 320px width without horizontal scroll
  or clipped content; text spacing adjustments do not break layout.

## .NET specifics

Razor/MVC surfaces inherit semantics from elements and tag helpers:
labelled inputs (`asp-for` generates `id`/`for` pairs), button elements
over clickable divs, image `alt` text meaningful or deliberately empty.
Custom components (Blazor, JS widgets) own focus management after
re-renders; test the component contract, not just initial render.

## Boundaries

WCAG AA is the usual procurement and legal baseline; document the
target level per product instead of implying "accessible" absolutely.
Perfect scores on automated scans with unusable keyboard flows are a
known failure mode: the manual pass is not optional garnish.

## Check before merging

- Key pages pass axe in CI with no blanket suppressions.
- New interactive components are keyboard-operable with visible focus.
- Icon-only controls have accessible names; errors are associated.
- Critical journeys survive a screen-reader and zoom pass periodically.

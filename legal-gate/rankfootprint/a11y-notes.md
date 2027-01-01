# Accessibility notes (automated)

Tool: axe-core 4.10.2 via Playwright, 2027-01-01.

| URL | Result |
|---|---|
| https://rankfootprint.com/ | 1× moderate `region` (content not in landmark) |
| https://rankfootprint.com/privacy | 0 violations |
| https://rankfootprint.com/tools/gbp-optimization-checklist | 0 violations |

## Proposed fix

Wrap primary content in `<main id="main">` (home currently missing a main landmark). Ensure the future consent dialog uses `role="dialog"`, labelled title, focus trap, and Escape to close/reject — see `consent-gate.snippet.html`.

Automated axe is not a WCAG 2.2 AA conformance claim. After consent UI ships, re-test keyboard tab order and screen reader announcements manually.

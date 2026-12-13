# MADAR — HTML & CSS Final Project

## Project structure
- `index.html`, `courses.html`, `course.html`, `schedule.html`, `contact.html`: five main pages.
- `widgets/preview.html`: outer preview iframe.
- `widgets/session-card.html`: nested session-card iframe.
- `base.css` and `index.css`: shared and home-page styles.
- `css/`: page-specific styles.
- `assets/guide.pdf`: downloadable course guide.

## Run locally
Open the folder with VS Code and use Live Server from `index.html`.

## Navigation tests
- `widgets/session-card.html` has `_self`, `_parent`, and `_top` links.
- `_self` changes the inner session-card frame.
- `_parent` replaces the outer preview frame with `schedule.html`.
- `_top` opens `contact.html` in the full browser tab.
- External references use `_blank` with `noopener` and `noreferrer`.

## External link security
`noopener` prevents the opened page from controlling the source page through `window.opener`. `noreferrer` also suppresses the HTTP referrer information.

This is a static front-end project built with HTML and CSS only; there is no account system, payment flow, backend, or working form submission.


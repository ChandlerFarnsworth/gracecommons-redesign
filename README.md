# Grace Commons — Accessible Redesign Draft

ATLS-CSCI 3150 Final Project · Chandler Farnsworth & Jake Huebner

A small, working draft of the Grace Commons redesign. Four static pages
(`index.html`, `event.html`, `give.html`, `contact.html`) plus one shared
stylesheet (`style.css`). Everything is plain HTML/CSS with a few lines of
JavaScript for the mobile menu — no build step, no frameworks. Open
`index.html` in a browser to view.

## Corrected components (each fixes a finding from our Draft 2 audit)

Counting each issue class once, this draft corrects **10** components; the
requirement is at least 6.

1. **Header/nav contrast (F4, WCAG 1.4.3):** header green darkened `#4EAC7F` → `#2E7A54`, lifting white nav text from 2.79:1 to ~5.0:1 — one fix, every page.
2. **Visible keyboard focus (F7, 2.4.7):** a `:focus-visible` outline on every link, button, and field (the original used `outline:none`).
3. **Skip-navigation link (F8, 2.4.1):** "Skip to main content," hidden until focused.
4. **Landmarks (F9, 1.3.1):** real `<header> <nav aria-label> <main> <footer>` on every page.
5. **Named links + real mobile menu (F10, 4.1.2):** the hamburger is a `<button aria-expanded>` with an accessible name; social links have `aria-label`s.
6. **Labeled search (F11, 3.3.2):** the search box has an associated `<label>`.
7. **Heading structure (F3, 1.3.1):** exactly one `<h1>` per page, logical `<h2>`/`<h3>` order.
8. **Event content as real text, not images (F2, 1.1.1 / 1.4.5):** event titles, dates, and tags are HTML text — readable by screen readers, zoom, and translation.
9. **Accessible tag & date colors (F5, F6, 1.4.3):** tag and date colors meet 4.5:1; the event info line went from 2.14:1 to ~6.6:1.
10. **Descriptive links, titled map, new-tab warning (F12, F13, F14):** self-describing links (no repeated "Click to learn more"), a `title` on the map iframe, and "(opens in new tab)" on the giving link.

## Verification

All three pages pass an automated check for: language declared, one h1,
zero images missing alt, zero unlabeled inputs, zero unnamed links, main +
footer + labeled nav present, skip link present, titled iframe, and a
button-based hamburger with `aria-expanded`. Re-run WAVE on the posted pages
to capture before/after figures.

## Posting online (required: components must be viewable in a browser)

Free option — GitHub Pages:
1. Create a new public repo (e.g., `gracecommons-redesign`).
2. Upload `index.html`, `event.html`, `give.html`, `style.css`.
3. Settings → Pages → Source: `main` branch, root folder → Save.
4. The site publishes at `https://<username>.github.io/gracecommons-redesign/`.
   Put that URL in the report.

## Added since the first draft (Jake)

- **`contact.html`** — an accessible "Get in touch" form for extra credit (5 pts):
  every field has a real `<label>`, required fields are marked in visible text
  (not color/asterisk alone) inside a `<fieldset>`/`<legend>`, and Name/Email/
  Reason/Message use native HTML5 validation (`required`, `type="email"`,
  `minlength`) — confirmed the browser blocks submission and flags the first
  empty required field.
- **Wired links:** header "Connect" → `contact.html` on all four pages; the
  "Kids" ministry tile on the home page → `event.html` (the one real subpage
  we have). Everything else intentionally still points at `#` — building out
  full subpages for About/Grow/Serve wasn't in scope for the audit findings.
- Before/after **WAVE screenshots** — see `/wave-screenshots` referenced in the report; not committed to this repo since they're report evidence, not site content.

## Not yet built (next steps)

- Full subpages for About / Grow / Serve, if we want the nav to be more than a demo.

# Agent notes

Notes from the daily code-improvement agent. Newest entry first. The date on the latest entry is
how the agent decides which repo to work on next.

## 2026-12-11

Checks: served the folder locally and loaded it in headless Chromium at desktop, phone (390 and
320 px) and reduced-motion sizes (no console errors, every reveal shown, no sideways overflow),
plus pixel diffs of a still render to confirm the screen look did not change where it shouldn't.
Google Fonts is blocked in the agent's sandbox, so renders use fallback fonts.

Changes:
- Keyboard focus ring is blue on the light sections (gold was ~1.6:1 there) and stays gold on the
  dark contact block.
- Footer year is filled in by the script; the markup keeps 2026 as the no-JS fallback.
- Copy-email: the "Press Ctrl+C" fallback hint now stays up 6 s instead of 2 s.
- New `404.html` (absolute links, system fonts, noindex), tested at a nested missing path with a
  local server that mimics GitHub Pages.
- `twitter:image:alt` added next to `og:image:alt`.
- Print: LinkedIn/GitHub URLs printed after the contact links, "Back to top" hidden, and
  "Let's talk." printed in blue instead of pale gold.

Ideas for later:
- Opened a proposal for a site-wide "Pause motion" control (WCAG 2.2.2: marquee, hobby icons,
  contour canvases and previews keep moving). Waiting on Preston.
- Trim Google Fonts weights: Bricolage is only used at 700 and Caveat only at 600 (Caveat 500 is
  unused). Needs a session that can reach fonts.googleapis.com to confirm the trimmed URL works.
- Self-host the fonts to drop the third-party request.
- Full-size JPEG fallbacks are 180–440 KB; only browsers without WebP load them.

## 2026-12-05

Site: one static `index.html` on GitHub Pages (branch `main`, no Actions workflow, no build,
lint or tests). Each change was checked by serving the folder locally and loading it in headless
Chromium at desktop, phone and reduced-motion sizes (no console errors, all content revealed),
plus pixel diffs of a still render where the change should not alter the look.

Changes:
- Copy-email button: when the clipboard is blocked, it now selects the address, shows Ctrl+C or
  ⌘C to match the system, and announces this to screen readers.
- Experience and Projects section labels are now `h2`s and job titles `h3`s, so heading
  navigation works. Looks the same.
- Nav highlight clears when scrolling back up to the hero.
- Skills marquee stops its animation loop while off screen.
- World Animal Tracker screenshot lazy-loads; the hero portrait has `fetchpriority="high"`.
- Person JSON-LD structured data in `<head>` (facts taken from the page).
- Print stylesheet: no nav, marquee, canvases or dark block; nothing left hidden by animations;
  jobs, projects and headings don't split across pages.
- README: how the site works, local preview, file map, how the `?v=` cache-busting hashes are made.

Ideas for later:
- A small branded `404.html` (GitHub Pages serves it for missing paths). Check first that it
  can't affect the project sites under `/weekend-trip-planner/` etc.
- The skills marquee moves continuously; consider letting the existing "Pause previews" button
  (or a click on the strip) pause it too, for WCAG 2.2.2.
- Footer year is hard-coded "© 2026"; update in January or set it from the script.
- Self-host the fonts (or trim the Google Fonts weights) to cut a third-party request.
- Full-size JPEG fallbacks are 180–440 KB; only browsers without WebP load them, but they could
  be recompressed.

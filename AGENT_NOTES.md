# Agent notes

Notes from the daily code-improvement agent. Newest entry first. The date on the latest entry is
how the agent decides which repo to work on next.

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

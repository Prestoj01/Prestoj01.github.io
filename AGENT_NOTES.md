# Agent notes

Notes from the daily code-improvement agent. Newest entry first. The date on the latest entry is
how the agent decides which repo to work on next.

## 2026-12-29

Checks: served the folder locally and loaded it in headless Chromium at desktop, phone (390 and
320 px), reduced-motion, Windows high contrast (forced colors) and no-JavaScript (no console errors,
no sideways overflow, every reveal shown). Full-page pixel diffs against the previous commit with
the contour seed fixed: the normal look is identical at desktop and phone. Scripted tests for the
copy button (found by its new name; clipboard allowed and blocked), Tab focus on rows and chips,
and hover on touch vs mouse contexts. axe-core on `index.html` (normal and forced colors) and
`404.html`: no violations.

Changes:
- Windows high contrast: buttons get a border (their background was dropped, leaving bare text)
  and the pause/play icon is drawn in the system button color. Same button fix on `404.html`.
- Copy button is named "Copy email address" for screen readers (it was just "Copy").
- Hobby tiles and the portrait card only lift on devices that can hover, so a tap on a phone no
  longer leaves a tile stuck blue.
- Keyboard focus on Earlier work rows and More on GitHub chips shows the same fill as hover.
- `robots.txt` (allow all, same as before) and `sitemap.xml` so crawlers stop getting the 404 page.

Ideas for later:
- Font weight trim and self-hosting still need a session that can reach fonts.googleapis.com.
- If the project sites should appear in the sitemap, list their URLs there (they are in other
  repos, so it would need updating when one moves).
- Headless taps don't reproduce sticky hover, so the touch fix was checked by forcing :hover in a
  touch context; worth a look on a real phone.

## 2026-12-23

Checks: served the folder locally and loaded it in headless Chromium at desktop, phone (390 and
320 px), reduced-motion, Save-Data and no-JavaScript (no console errors, no sideways overflow, nav
height unchanged, section layout compared box by box against the previous commit). Scripted tests
for the new button: marquee, contour canvases, ping, hobby icons and clips all stop and resume,
paused clips don't download, the setting survives a reload, the old `previewsPaused` setting
carries over, and reduced motion switched on/off mid-visit stops/resumes the JS loops. axe-core
scan of `index.html` and `404.html`: no violations.

Changes (approved proposal #1, closed):
- "Pause motion" button in the sticky nav (WCAG 2.2.2) stops the marquee, contour lines, hobby
  icons and the location ping. Hidden for reduced-motion and no-JS visitors.
- It also pauses the project previews; the separate "Pause previews" button is gone (Selected
  work heading is 7 px shorter as a result). Old "previews paused" choice carries over.
- Turning reduced motion on while the page is open now stops the canvases, marquee and clips too.
- README: how the motion switch works for future code.

Ideas for later:
- Font weight trim and self-hosting still need a session that can reach fonts.googleapis.com.
- Tilt, magnetic buttons and the cursor label only move with the pointer, so they were left out of
  Pause motion on purpose.
- Turning reduced motion *off* mid-visit resumes the loops, but if the page loaded with it on, the
  reveal and parallax code was never set up; a reload is needed. Fine as is.

## 2026-12-17

Checks: served the folder locally and loaded it in headless Chromium at desktop, phone (390 and
320 px), reduced-motion and no-JavaScript (no console errors, every reveal shown, no sideways
overflow), plus full-page pixel diffs with the contour seed fixed to confirm the look did not
change. Targeted scripts for the previews button (paused/unpaused, downloads, accessible name)
and for keyboard focus under the sticky nav.

Changes:
- "Pause previews" button no longer shows for reduced-motion, Save-Data or no-JS visitors
  (`display: inline-flex` was overriding `hidden`).
- Preview clips don't download while previews are paused; pressing Play loads them.
- `scroll-padding-top` keeps keyboard focus clear of the sticky nav (backwards Tab hid project
  links under it). Sections cancel it with a negative `scroll-margin`, so nav-link jumps land
  where they did before.
- "Current" badge is read as a separate word ("AI & Data Engineer — Current").
- Previews button dropped `aria-pressed` (paused state read as "Play previews, pressed"); the icon
  now keys off `data-paused`.

Ideas for later:
- Pause-motion proposal (#1) still waiting on Preston.
- Checked re-encoding the 2000 px JPEG fallbacks: ~40% smaller at q82, but they are text-heavy
  screenshots, chroma subsampling blurs colored text, and only browsers without WebP load them.
  Not worth it.
- Font weight trim and self-hosting still need a session that can reach fonts.googleapis.com.
- The script reads `prefers-reduced-motion` once; turning it on while the page is open stops CSS
  motion but not the canvases, marquee or clips until reload.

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

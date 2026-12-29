# Prestoj01.github.io

Portfolio website for Preston Meekins, live at <https://prestoj01.github.io/>.

## How it works

- One hand-written page: `index.html` holds the markup, styles and script. There is no build step,
  framework or package install.
- GitHub Pages serves the `main` branch as-is, so a push to `main` goes live within a minute or two.
- The page works without JavaScript. The script only adds the motion layer (reveals, contour
  canvases, marquee, preview videos), and if anything in it throws, it removes the `js` class so
  no content stays hidden.
- Visitors who ask for reduced motion get a still page, and phones get the smaller 480p preview
  videos (`media/*-sm.mp4`).
- A "Pause motion" button in the nav stops everything that moves on its own (marquee, contour
  canvases, hobby icons, location ping and preview videos) and is remembered in `localStorage`
  (`motionPaused`). In the script, anything new that loops should check `still()` and register
  with `onMotion()` so the button and a mid-visit reduced-motion switch both stop it.

## Preview locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole site |
| `404.html` | Page GitHub Pages shows for any missing address (links are absolute, since it can be served at any depth) |
| `robots.txt`, `sitemap.xml` | Crawler rules and the page list for search engines. `robots.txt` sits at the domain root, so it also covers the project sites under `/weekend-trip-planner/` etc.; keep it allowing everything unless they should change too |
| `Preston_Meekins_Resume.pdf` | Résumé linked from the hero and contact sections |
| `images/` | Portrait, project screenshots (JPEG fallback + 800/1280/1920 px WebP) and `share.jpg` for link previews |
| `media/` | Project preview clips (full size and `-sm` for phones) |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` | Icons |

## Updating an image or video

Asset URLs carry a `?v=` value so browsers fetch the new file instead of a cached one. It is the
first 8 characters of the file's SHA-256 hash:

```sh
sha256sum images/preston-400.webp | cut -c1-8
```

After replacing a file, update its `?v=` value in `index.html` to match.

## Visitor stats (off by default)

`index.html` has an opt-in hook for Cloudflare Web Analytics (free, cookie-free). It stays off
until a site token is pasted into `CF_ANALYTICS_TOKEN`, and it only runs on `prestoj01.github.io`.

## Keeping it accurate

The About text, Experience bullets and the structured data block in `<head>` should match the
résumé. When the résumé changes, update all three.

# ahlehjelm.se

My site. Static, no build step, no dependencies.

German at `/`, English at `/en/`. Each page is self-contained — layout, styles,
the animated agentic workflow and the script that drives it all live in that one
file. Opening it in a browser shows exactly what the live site shows.

**Live:** https://ahlehjelm.se

## Decisions worth explaining

**No build step.** A personal site changes a few times a year. A toolchain would
mean it stops being editable the moment its dependencies go stale. Plain HTML and
CSS still work in five years without maintenance.

**No third-party requests.** No analytics, no tag manager, no CDN, no webfonts.
The page loads from one origin and sends nothing to anyone else, so there is no
cookie banner and nothing to disclose beyond the host's own server logs.
Typography uses the system UI font — San Francisco on Apple devices, Segoe UI on
Windows — so nothing is fetched to render text.

**SVG rather than video or GIF** for the workflow animation. It stays sharp at
any size, weighs nothing, and the individual nodes stay addressable from
JavaScript, so execution states are driven by adding and removing classes rather
than by playing a clip.

**Motion is opt-out and considerate.** The animation honours
`prefers-reduced-motion` — those visitors get the finished workflow as a static
diagram — and an `IntersectionObserver` pauses it when it scrolls out of view, so
it costs nothing when nobody is looking.

**Accessibility and layout checked, not assumed.** Text contrast passes WCAG AA
throughout. Heading outlines run `h1 → h2 → h3` with no skipped levels. The
workflow is exposed to screen readers as one labelled image rather than a stream
of changing status text, and German terms carry `lang="de"` so they are
pronounced correctly. Both pages are checked in a headless browser at 390, 768
and 1440 px for horizontal overflow.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | German page |
| `en/index.html` | English page |
| `impressum.html` | Impressum (§ 5 DDG) |
| `datenschutz.html` | Datenschutzerklärung |
| `404.html` | Styled not-found page, served automatically by GitHub Pages |
| `favicon.svg` | Tab icon |
| `og-image.png`, `og-image-en.png` | Link preview cards, 1200×630 |
| `robots.txt`, `sitemap.xml`, `llms.txt` | Crawler and search-engine basics |
| `.nojekyll` | Stops GitHub running Jekyll over the files |

## Editing

Open the file in any editor, save, reload the browser. That is the whole
workflow.

Both language pages are generated from one template (`build.py`, kept outside
this repo) so they cannot drift apart structurally. Editing the published HTML
directly is fine for small changes; for anything structural, change the template
and regenerate both.

The animation is driven by the `steps` array near the bottom of each page. Each
entry declares which nodes light up immediately (`act`), which light up the
moment a signal reaches them (`arrive`), which wire carries that signal (`edge`,
with `dur` in seconds), and what the execution log says. `STEP` sets the
milliseconds per step and `PAUSE` the gap before the run repeats; keep each `dur`
at or just below `STEP` so a signal arrives before the next step starts.

Two CSS traps this layout has already hit, worth remembering:

- A CSS `transform` **replaces** an SVG element's `transform` attribute rather
  than combining with it. The completion badges are positioned by the attribute,
  so any transform animation on them needs a nested `<g>` — outer for position,
  inner for animation.
- `text-overflow: ellipsis` does nothing on a flex child without `min-width: 0`.
  The child refuses to shrink below its content and pushes the whole grid wider
  than the viewport.

# Irodori (experiment 17) — design

*Short design: the work is to ship a page that already exists and was validated as an artifact (v10).*

## Intent

A painter paints your photo while you watch. You choose a brush (oil, the default, or watercolour), optionally tick "Dipingilo come se fossi Van Gogh", and pick a photo (one of six samples or your own). The painter then tests the photo's main colours on the side of the sheet, labelled with Van Gogh's pigment names and their share, and paints over the colour photo, colour by colour. A last choice, "Dipinto 3/5 · 4/5 · 5/5", sets how much of the photo stays visible between the strokes. At the end you can download the painting.

It is a show to watch: strokes have a human rhythm (few hands, overlapping gestures, reloads), each refresh is different, it takes about ten seconds and runs smoothly on a phone. Its name is Japanese (彩り, "colouring"), but unlike the other experiments it is not about Japan: it has its own look, a painter's colour chart on paper.

## Goals

- The validated page becomes `packages/experiment-17-irodori/` and paints exactly as artifact v10 does.
- It is reachable from the landing (its own card) and published on GitHub Pages with the other experiments.
- The repo documents it like the others: README section and deploy step (the README's structure tree stops at 05, so 17 gets no line there, like 06–16).

## Non-goals

- No new features and no restyle.
- No framework or build step, no split into modules, no test suite: the repo has none of these.

## Anti-goals

- The published page painting differently from the validated artifact.
- Personal data in the photos (EXIF/GPS).
- Breaking the landing or another experiment.

## Constraints

- **Repo convention:** one self-contained `index.html` per package, served statically (`npx serve`, port 30NN). The Pages workflow copies each package folder into `_site/`.
- **Photos:** the six samples are the user's own photos, which they allowed on GitHub. They are already free of EXIF and GPS (checked: 0 tags), each 190–650 KB, plus a 3–7 KB thumbnail.
- **Libraries:** none; the page uses raw WebGL2. The only external request is Google Fonts (Besley).

## Approaches

1. **Copy the page as it is into the package, plus the series links.** Picked: it is the validated page, it follows the repo convention, and the deploy works unchanged.
2. **Rewrite it in Vue/Nuxt with a build step.** Rejected: no experiment has a build, Pages only copies folders, and it adds tooling without changing what the visitor sees.
3. **Split JS, CSS and shaders into files.** Rejected: the repo keeps one `index.html` per experiment, and at this size the split brings nothing.

## Decided with the user during the spike

- The flow described above.
- Oil is the default.
- The Van Gogh checkbox changes the strokes and the pigment names.
- No captions on the page.
- The colour photo stays under the painting.
- Coverage 3/5 · 4/5 · 5/5, default 5/5, for both oil and watercolour.
- The page can carry its own identity, apart from the other experiments.

## My calls (please check)

- **Package:** `packages/experiment-17-irodori/` holds `index.html`, the 6 photos, the 6 thumbnails and `package.json`. The package runs on port 3017, with the same scripts as experiment 16.
- **Series links:**
  - Add the two links every experiment has: "Experiments", back to the landing, and "Exp · 17".
  - Draw them in Irodori's own type and colours, with no kanji and none of the series fonts, as its own identity asks.
  - Keep the top bar on one line at 1280 px. The control already moved to the footer for this reason.
  - As built: a quiet row of its own above the title on larger screens; on phones only the arrow, first in the title row, so the painting keeps the spike's size there.
- **Page head:**
  - `<title>IRODORI 彩り — Experiment 17</title>`;
  - an Italian meta description;
  - a `theme-color`;
  - `lang="it"` stays.
- **Landing card:**
  - Number and title: "EXP · 17", "Iro<wbr>dori".
  - Subtitle: "彩り — Dare Colore".
  - Description: "Your photo, painted stroke by stroke in oil or watercolour. A colour test with Van Gogh's pigments first, then the brush covers the photo; choose how much stays visible and download the painting."
  - Tags: WebGL2, Brushes, Van Gogh.
  - Accent `--c17`: a pigment colour picked for contrast on the landing.
- **README:**
  - a "17 · IRODORI 彩り" section in the style of 15 and 16;
  - the intro notes that 17 ships its sample photos;
  - the tech table notes that 17 uses no library, only WebGL2.
- **Deploy:** one more `cp -r packages/experiment-17-irodori _site/` line.
- **Code kept as it is:**
  - The save code tries the artifact viewer's download capability first and falls back to a normal link. On GitHub Pages the link is used, and the same file keeps working in the artifact.
  - The small `window.__irodori` hook (seek and state) stays: it lets the reviews check frames.

## Phone on its side (added after the Codex review)

- **Problem:** on short landscape phones (844×340, 667×320, 740×330, 568×270, and also 640×360, 740×360, 812×375, 667×375) the right column is taller than the screen. The page cannot scroll, so "Scarica" and the coverage choice are cut off. The spike had the same problem.
- **Approaches:**
  - A: compact the controls with CSS only. It fixes 844×340 but not 667×320 or 740×330.
  - B: the right column scrolls and the painting stays put. **Picked by the user.**
  - C: move the actions under the painting. The painting loses about 15% of its height, and it still fails at 568×270.
- **Decided (B), in the landscape-phone layout only:**
  - The page may grow taller than the screen and scroll.
  - The painting stays where it is (sticky), at most as tall as the screen.
  - The colour test is drawn on the canvas, so it follows its labels while the page scrolls. The script re-measures on scroll: one line, the only change to the spike's script.
  - A pull down at the top doesn't reload the page (`overscroll-behavior`), so the painting isn't lost.
  - When everything fits, nothing changes: no scroll and the same painting size and place.
  - Where the column is taller, the painting is now centred on the screen rather than on the column, so it may sit a little higher.

## Left to the builder

- The exact place of the two series links in the top bar, checked at 1280×800, 1440×900, 1024×768, 390×844 and 844×390.
- The `--c17` value.

## Delivery

1. Commit on `claude/interactive-painting-effect-d07umd` and open a draft PR.
2. Run "@codex review" rounds until no issues are left.
3. Merge to `main` only when the user says so; GitHub Pages then deploys on its own.

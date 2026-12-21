# Vocal Group Utrecht — website

Concept for the new [vocalgrouputrecht.nl](https://www.vocalgrouputrecht.nl/): a single-page site built with Vue 3, Vite and TypeScript, deployed to GitHub Pages.

## Develop

Requires Node 22.12 or newer.

```bash
npm install
```

```bash
npm run dev
```

```bash
npm run build
```

`npm run build` type-checks and writes the static site to `dist/`. `npm run preview` serves that build locally.

## Editing content

All texts, links and agenda items live in one file: [`src/content/site.ts`](src/content/site.ts). The components only handle layout.

- **Agenda** — add an entry to `agenda.items` with a `date` in `YYYY-MM-DD` form. Shows are sorted automatically and move to "Eerder" by themselves once the date has passed. Remove the entry marked `placeholder: true` when real dates are in.
- **Vacancy** ("Gezocht: lage bas") — edit `vacancy.notice`, or set `vacancy.open` to `false` once the spot is filled: the notice bar at the top disappears and "Zing mee" switches to the general text in `join.closed`.
- **Video** — set `video.youtubeId` to the part after `youtu.be/` in the link. The player only connects to YouTube once the visitor presses play.
- **Conductor portrait** — import an image and set `conductor.photo`; it then appears next to the text.
- **Photos** — optimised WebP files in `src/assets/images/`, referenced from the section components.

## Design

One calm pattern throughout: every section is a label and heading on the left and its content on the right, under a hairline. Headings are set in Instrument Serif, text in Instrument Sans.

Colours are defined by role (`--c-bg`, `--c-text`, `--c-panel`, …) at the top of `src/styles/main.css`. The base palette there ("Zand", currently overridden by the try-out palettes below):

| Colour | Hex | Used for |
| --- | --- | --- |
| Pearl | `#F7F2E0` | page background |
| Dark Pewter | `#3A3D3A` | text, buttons, the closing contact block |
| Soft Sandstone | `#DAC2B2` | the "Zing mee" panel, notice bar, hairlines |
| Salmon Pink | `#BF897F` | underlines, active menu item, closing heading |
| Olive Slate | `#707B6D` | tagline, labels, dates |

Salmon and Olive are mid-tones: on Pearl they are only legible at large sizes, which is why body text and buttons use Dark Pewter.

### Palette switcher (try-out only)

The floating control in the bottom-right corner switches between three candidate palettes, to compare them live. The choice is remembered in the browser, and `?palet=<id>` in the link opens the site in that palette (`oceaan-donker`, `roze-licht`, `roze-donker`). Without a choice the site opens in `roze-licht`, set on `<html>` in `index.html`.

Once a palette is chosen: move its values from `src/styles/palettes.css` into the `:root` block of `main.css`, delete `palettes.css` and `src/components/PaletteSwitcher.vue`, remove the two `PaletteSwitcher` lines from `App.vue`, and drop `data-palette` from `index.html`.

## Structure

```
src/
  content/site.ts       all copy and data
  components/           one component per page section
  styles/main.css       design tokens (colours, type, spacing) and shared styles
  directives/reveal.ts  v-reveal scroll animation
  composables/          active-section tracking for the navigation
```

## Deployment

`.github/workflows/deploy.yml` builds every push and publishes the default branch to GitHub Pages. One-time setup: **Settings → Pages → Source: GitHub Actions**.

Two settings in `.env` matter when the site moves to its own domain:

- `VITE_SITE_URL` — the public URL, used for the social share image.
- `VITE_ROBOTS` — `noindex` while this is a concept; change to `index, follow` at launch.

The build uses a relative base path, so it works unchanged on a `github.io/<repo>/` URL and on a custom domain.

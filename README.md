# Aaws Oday — Portfolio

Personal portfolio built with [Astro](https://astro.build), deployed free on GitHub Pages.

## Run it locally

```sh
npm install
npm run dev        # http://localhost:4321
npm run build      # production build into dist/
npm run preview    # serve the production build
```

The dev site lives at `http://localhost:4321/Aaws_Oday_Portfolio/`.

## Where to edit things

| What | File |
|---|---|
| Name, tagline, intro, email, location, social links (empty `''` hides a link) | `src/data/site.ts` |
| "Open to …" pill at the top (`availability`; `''` hides it) and the proof numbers under the intro | `src/data/site.ts` |
| Focus areas, experience, education, skills | `src/data/site.ts` |
| Projects shown in the hero mosaic | `SHOWCASE` at the top of `src/components/Hero.astro` |
| Projects (one Markdown file each) | `src/content/projects/*.md` |
| Hero text | `src/components/Hero.astro` |
| About text | `src/components/About.astro` |
| Your photo | `src/assets/me.jpg` (or `.png` / `.webp`) — it appears in About |
| Colors and fonts | `src/styles/global.css` (the `:root` block) |
| Link-preview image | `public/og.jpg` (1200 × 630) |

### Adding a project

Create `src/content/projects/my-project.md`:

```md
---
title: My Project
role: Technical Artist
period: Spring 2027
order: 7            # position in the work grid
featured: false     # true = full-width card
summary: One or two sentences shown on the card.
tags: [Blender, Geometry Nodes]
highlights:
  - What you built and why it matters.
cover: ../../assets/projects/my-project/cover.jpg   # optional
coverAlt: Describe the image
videos:                                              # optional YouTube videos
  - { id: dQw4w9WgXcQ, title: 'Trailer' }
links:
  - { label: 'Superhive', url: 'https://...' }
---

Longer write-up in Markdown.
```

Until a project has a `cover`, the site draws a generated topographic placeholder for it.

Each project's frontmatter also takes `stats` (key numbers) and `gallery` (images; `alt` is the caption,
`wide: true` spans the full width). `kind: side` plus a one-line `note` shows a project as a compact card
under the main grid instead of in it (used for PixelScan WSI).

### Regenerating the STRATA figures

The technical figures on the STRATA page (layer progression, erosion models) are built from the add-on's
raw exports. With the add-on installed and enabled in Blender (its module is still named `Terrain_Engin`) —
this runs headless and does not touch any open Blender session:

```sh
"C:\Program Files\Blender Foundation\Blender 5.2\blender.exe" -b --python tools/strata/te_export.py -- C:/tmp/te_out 1024 0 ALPINE
"C:\Program Files\Blender Foundation\Blender 5.2\blender.exe" -b --python tools/strata/te_figures.py -- C:/tmp/te_fig
node tools/strata/te_figures.mjs . C:/tmp/te_fig C:/tmp/te_out C:/tmp/strata_figures
```

The script also writes resolution, data-map, before/after and shaded-relief figures plus its own
`cover.webp`. Copy only the figures you want into `src/assets/projects/strata/`; don't overwrite the site's
`cover.webp`, which is the STRATA logo render.

### Adding renders

Put images in `src/assets/projects/<project-name>/` and reference them from the project's
frontmatter (`cover:` and `gallery:`). Astro converts them to optimized, responsive WebP at build time,
so you can drop in full-size renders.

## Deploy (free) on GitHub Pages

The site deploys from [github.com/aaws424/Aaws_Oday_Portfolio](https://github.com/aaws424/Aaws_Oday_Portfolio)
to **https://aaws424.github.io/Aaws_Oday_Portfolio/**.

1. One-time: on GitHub, **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. Every push to `main` rebuilds and publishes the site (see the **Actions** tab for progress):
   ```sh
   git add .
   git commit -m "Describe the change"
   git push
   ```

`base: '/Aaws_Oday_Portfolio'` in `astro.config.mjs` must match the repo name exactly. Internal links
use `withBase()` from `src/lib/url.ts`, so they keep working if the base changes.

**Shorter URL:** rename the repo to `aaws424.github.io` and remove `base` from `astro.config.mjs`;
the site then lives at https://aaws424.github.io. A custom domain can be added under
Settings → Pages; put the domain in `public/CNAME`, set `site` to it and remove `base`.

# Ibrheam Khalaf — Portfolio

Personal portfolio site for **Ibrheam Khalaf**, freelance developer from Gaza.

- Live: https://ibrheamkhalaf88-collab.github.io/portfolio/
- Repo: https://github.com/ibrheamkhalaf88-collab/portfolio

## Stack
Single-file static site: `index.html` (HTML + CSS + a little vanilla JS, no build step, no libraries).
Hosted on GitHub Pages (`.github/workflows/pages.yml` deploys `main`).

## Design
- Colors: ink `#0F1512`, panel `#17201B`, sand `#EDE6D6`, sage `#A3B2A8`, moss `#7F8F85`, olive `#7DB58E`, clay `#E2774A` (only for the WhatsApp action).
- Fonts: Alexandria (headings), IBM Plex Sans Arabic (text), IBM Plex Mono (code, stacks, terminal).
- Animation: one particle system (`detonation()` in the script). WebGL2 draws it on `#gl`, with a Canvas 2D fallback on `#fx`. Shapes are drawn in `SHAPES`, sampled into points, assembled, then blown apart into the next one.
- Welcome scene: once per browser session (`sessionStorage.welcomed`), skipped by any click or key.
- With reduced motion the page is static: no welcome scene, no blasts. The round button pauses the animation.

## How to edit
- Text is bilingual: every element has `data-ar` and `data-en`; the page swaps them on the language button. Keep both in sync.
- Add a project: copy an `<article class="project">` block in `#work` (big, with screenshot in `images/`), a small card in `.compact`, or an `<li>` in `.more` (short row).
- Upwork / CV: set `LINKS.upwork` / `LINKS.cv` at the top of the `<script>`; the row shows up in the contact list.
- Certificates live in `images/certs/`. Cover ID numbers before adding one.
- Videos are vertical (9:16). Posters live in `videos/posters/` (one frame per video, made with ffmpeg).

## How to publish
Push to `main`; GitHub Pages rebuilds automatically.

## Local preview
Serve the folder, for example `python -m http.server`, then open http://localhost:8000. Add `?lang=ar` or `?lang=en` to force a language.

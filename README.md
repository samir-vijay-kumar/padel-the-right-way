<!-- Author: Samir Vijay Kumar · © 2026 Samir Vijay Kumar. All rights reserved. -->
# Padel, the Right Way

A 4-week padel beginner track: a ₹199 first game, a safety check, short coached drills, visible small wins, and a skill-matched doubles game with a club ladder as what's next.

**Unofficial concept.** Not affiliated with, or endorsed by, Cult.fit or Cult. No Cult logos or brand assets are used; the interface follows Cult's public design language. People in the prototype are fictional. Photos are from Unsplash (see `app/CREDITS.md`).

Concept, design and prototype by **Samir Vijay Kumar**.

## What's here

| Path | What it is |
|---|---|
| `showcase/` | The story page: `index.html`, `404.html`, `assets/` (screens, wireframes, resume) |
| `app/` | The working prototype: `index.html` and `img/` |
| `.github/workflows/deploy.yml` | GitHub Pages deploy: the page at the site root, the prototype at `/app/` |

Plain HTML, CSS and JavaScript. No build step, no dependencies, no API keys.

## Preview locally

```sh
rm -rf _site && mkdir -p _site/app && cp -R showcase/. _site/ && cp -R app/. _site/app/ && python3 -m http.server 8765 --directory _site
```

Then open http://localhost:8765

## Prototype modes

- `app/`: full prototype. Phones open full screen; wider screens show a phone frame.
- `app/?embed=1`: used inside the story page, which drives it through `postMessage` (same origin only).
- `app/?view=1` to `7`: opens at that screen.

## Rights

© 2026 Samir Vijay Kumar. All rights reserved. No licence is granted to copy, modify or redistribute this work.

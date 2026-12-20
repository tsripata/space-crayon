# Space Crayon 🚀 · ยานอวกาศฝีมือหนู

Kids draw and colour a spaceship on paper, take a photo, and the system cuts it out and flies it on the big screen: fight an alien, explore the planets, or fly it in 3D. Built for the school New Year event.

**Live:** https://tsripata.github.io/space-crayon/

| Page | What it does |
|---|---|
| `index.html` | Menu of the three modes |
| `start.html` | Kid-friendly start screen (EN / ไทย) |
| `defend.html` | Ships team up to fight an alien |
| `explore.html` | Fly around the solar system, planet narration |
| `fly.html` | 3D flight (three.js) |

Shared code is in `shared.js` (camera scan, cut-out, ship handling) and `sound.js`. Planet sprites are in `planets/`; how to re-render them is in `blender/README.md`.

Moved here from [tsripata/thor-events](https://github.com/tsripata/thor-events) (`space/`, at commit 3f37bed). Old `thor-events/space/...` links redirect here.

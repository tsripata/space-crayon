# Space Crayon 🚀 · ยานอวกาศฝีมือหนู

Kids draw and colour a spaceship on paper, hold it up to the camera (or snap a photo), and the app cuts out the ship and flies it on the big screen. Made for classrooms, school fairs and kids' events: run it on any laptop connected to a projector or TV.

**Try it:** https://tsripata.github.io/space-crayon/

## Games

| Page | What it does |
|---|---|
| `index.html` | Start screen: pick a game (English / ไทย) |
| `explore.html` | Explore the solar system with your ships, with planet narration (up to 4 players) |
| `fly.html` | Galaxy Flight in 3D (1 pilot, keyboard or joystick) |

## Run it yourself

It is a plain static site with no build step and no server code.

- **Use the hosted copy** at the link above, or
- **Host your own:** fork this repo and turn on GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root), or
- **Run locally:** `python3 -m http.server` in this folder, then open http://localhost:8000. Camera access needs `localhost` or HTTPS.

Settings (language, camera, game options) are saved in the browser.

## What's inside

- `shared.js`: camera scan, ship cut-out and ship handling shared by the games
- `sound.js`: sound effects
- `audio/`: planet narration (English and Thai)
- `planets/`, `textures/`: planet images; `blender/README.md` explains how to re-render them
- `vendor/three.min.js`: three.js for the 3D flight
- `shots/`: preview images used on the start screen

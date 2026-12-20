# Space Crayon 🚀 · ยานอวกาศฝีมือหนู

Kids draw and colour a spaceship on paper, hold it up to the camera (or snap a photo), and the app cuts out the ship and flies it on the big screen. Made for classrooms, school fairs and kids' events: run it on any laptop connected to a projector or TV.

**Try it:** https://tsripata.github.io/space-crayon/

## Games

| Page | What it does |
|---|---|
| `index.html` | Start screen: pick a game (English / ไทย) |
| `explore3d.html` | **Version 2.** The same game in real-time 3D: planet photos lit by the Sun, Saturn's ring shadows, ships fly behind planets, drawings become paper cut-outs (up to 4 players, 1 or 2 projectors) |
| `explore.html` | Classic 2D version of Explore the solar system (up to 4 players) |
| `fly.html` | Galaxy Flight in 3D (1 pilot, keyboard or joystick) |

## Run it yourself

It is a plain static site with no build step and no server code.

- **Use the hosted copy** at the link above, or
- **Host your own:** fork this repo and turn on GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root), or
- **Run locally:** `python3 -m http.server` in this folder, then open http://localhost:8000. Camera access needs `localhost` or HTTPS.

Settings (language, camera, game options) are saved in the browser.

## Two projectors (version 2)

`explore3d.html` can fill two projectors side by side as one wide picture. In ⚙️ Settings pick **2 projectors side by side**: the top bars move to the middle of each half so nothing sits on the seam.

On a Mac, extend the desktop to both projectors and turn off *Displays have separate Spaces* (System Settings → Desktop & Dock → Mission Control, then log out and back in). Then open one Chrome window that covers both, for example:

    open -na "Google Chrome" --args --app="https://tsripata.github.io/space-crayon/explore3d.html?screens=2" --window-position=0,0 --window-size=3840,1080

The ⛶ full-screen button only fills one display, so use the window instead. The page lowers its own detail if the frame rate drops; add `?fps=1` to see the frame rate on screen.

## What's inside

- `shared.js`: camera scan, ship cut-out and ship handling shared by the games
- `sound.js`: sound effects
- `audio/`: planet narration (English and Thai)
- `planets/`, `textures/`: planet images; `blender/README.md` explains how to re-render them
- `vendor/three.min.js`: three.js for the 3D flight
- `shots/`: preview images used on the start screen

# Space Crayon 🚀 · สเปซเครยอน

Kids draw and colour a spaceship on paper, hold it up to the camera (or snap a photo), and the app cuts out the ship and flies it on the big screen. Made for classrooms, school fairs and kids' events: run it on any laptop connected to a projector or TV.

**Try it:** https://tsripata.github.io/space-crayon/

## Games

| Page | What it does |
|---|---|
| `index.html` | Start screen: pick a game (English / ไทย) |
| `explore3d.html` | Explore the solar system, **version 2**: the same game in real-time 3D (planet photos lit by the Sun, ships fly behind planets, drawings become paper cut-outs). Works on 1 screen or 2 projectors / 2 walls (up to 4 players) |
| `explore.html` | Explore the solar system, version 1 (classic 2D). The landing page and each game's ⚙️ Settings switch between the two |
| `fly.html` | Galaxy Flight in 3D (1 pilot, keyboard or joystick) |

## Run it yourself

It is a plain static site with no build step and no server code.

- **Use the hosted copy** at the link above, or
- **Host your own:** fork this repo and turn on GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root), or
- **Run locally:** `python3 -m http.server` in this folder, then open http://localhost:8000. Camera access needs `localhost` or HTTPS.

Settings (language, camera, game options) are saved in the browser.

In both Explore versions, ⚙️ Settings → **Keyboard controls** chooses which keys (W A S D, arrows, I J K L or numpad) each player uses. Picking keys that another player has swaps the two.

Each kid gets a set play time (⚙️ **Play time per kid**, 2 minutes by default). Pressing the same number 1–4 again ends that turn early: the new drawing takes over and the old ship flies on by itself. Turn on **Lock number until time is up** to block the number until the time runs out.

## Two projectors on two walls (version 2)

`explore3d.html` can spread one picture over two projectors, for example on two walls that meet in a corner. In ⚙️ Settings pick **2 projectors / 2 walls** (or open it with `?screens=2`):

- Mercury to Mars go on the left wall and Jupiter to Neptune on the right; nothing sits on the corner fold
- planets, the Sun, labels and the top bars get bigger, and everything stays clear of the bottom third (furniture and heads)
- the top bars sit in the middle of each wall, and event captions show on both walls
- ⚙️ **Brightness** helps when the room is not fully dark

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

# Linden Park

A 3D skateboarding game set in a concrete skate plaza inside a leafy city park at golden hour. Carve a pool-style bowl, drop the six-stair, grind the handrail and ledges, and chain tricks into combos before the sun goes down.

Runs in any modern browser, on desktop and on phones.

## Screenshots
<img width="960" height="600" alt="image" src="https://github.com/user-attachments/assets/25abf145-13e7-45d0-b575-0c1c08d68a77" />
<img width="960" height="600" alt="image" src="https://github.com/user-attachments/assets/370156d0-29db-48a2-a9b0-abc72b06e03d" />
<img width="960" height="600" alt="image" src="https://github.com/user-attachments/assets/0874f689-f6e3-4be5-aa1d-49502fa1d06a" />


## Features

- **The park:** a deep bowl, a big quarter pipe, a six-stair with a handrail and hubba ledges, a funbox, a kicker, a flat bar, a manual pad, seat walls, planters, benches, paths, trees and a pond you can fall into.
- **Tricks:** ollies, kickflips, heelflips, tre flips, shove-its, doubles, grabs (Indy, Melon, Method, Stalefish), 180 to 900 spins, grinds and slides on rails, ledges and coping.
- **Combos:** chain tricks for a multiplier, then land clean to bank the points. Bail and you lose the combo.
- **Collectibles:** 13 gold wheels (each adds 3 seconds in a timed run) and 5 hidden golden decks.
- **Two camera views:** the classic third-person chase camera, or first person looking down at your board.
- **Goals:** six goals, saved in your browser along with your best score.
- **Sound:** generated in the browser, including rolling, grinding, landings and a laid-back music loop.

## Modes

- **2-minute session:** score as much as you can before the timer runs out.
- **Free skate:** no timer, just ride.

## Controls

### Keyboard

| Key | Action |
| --- | --- |
| ↑ / W | Push |
| ↓ / S | Brake |
| ← → / A D | Carve, or spin in the air |
| Space | Hold to crouch, release to ollie |
| J or Z | Kickflip (hold an arrow for heelflip, tre flip or shove-it) |
| K or X | Grab (let go before you land) |
| V | Switch between third-person and first-person view |
| Esc or P | Pause |
| M | Mute |

### Touch

- **Left thumb:** drag up to push, down to brake, sideways to carve and spin.
- **Ollie:** hold to crouch, release to pop. Tap on a rail to hop off.
- **Flip:** kickflip. Hold the stick left, right or down for other flips.
- **Grab:** hold in the air, let go before you land.
- **Eye button (top right):** switch between third-person and first-person view. Your choice is saved for next time.

## Run it locally

No build step and no install. Open `index.html` in a browser.

If your browser blocks anything when opening the file directly, serve the folder instead:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
## Tech

- [three.js](https://threejs.org/) r128, loaded from cdnjs
- Web Audio API for all sound
- All textures, trees and the skater are generated in code, so the game has no image or model files
- Everything lives in a single `index.html`

## Project structure

```
.
├── index.html   # the whole game: HTML, CSS and JavaScript
├── README.md
└── .gitignore
```

# Finding Rahul — 3D Neon City Bike Adventure

A playable 3D browser adventure game built with **Three.js**, **React 19**, and **Tailwind CSS**, packaged as a zero-build single-file HTML bundle and hosted on GitHub Pages.

🔗 **Live Demo:** https://buzzhvn.github.io/3d-city-game/

---

## Story & Gameplay

Abhi's best friend **Rahul** has gone missing somewhere in **Neon City**. Ride your motorcycle across the neon-lit grid city, navigate using the live **radar minimap** and directional compass, and scan landmarks (Stadium, Bar, Club, Mall, Park, and Station) to track him down.

Watch out for ambushes — goons may guard Rahul or jump you at empty landmarks! Fight them off with punches or ram them at high speed to rescue Rahul and bring him home safely. Every playthrough randomizes Rahul's hiding spot.

---

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Ride / Steer | `WASD` or `Arrow Keys` | On-screen D-Pad (`▲ ◀ ▼ ▶`) |
| Scan Landmark / Pick up Rahul | `E` | `E` button |
| Punch Goons (or ram at high speed) | `SPACE` | `👊` button |

---

## Features

- **3D Neon City World (Three.js / WebGL)**
  - Real-time 3D city grid with buildings, dynamic club lights, directional sunlight/shadows, procedural rider & motorcycle with animated wheels, lean physics, NPC pedestrians, enemies, and particle burst effects.
- **Mission & Combat System**
  - Randomized objective placement across 6 city landmarks.
  - Expanding 3D area scanner ring with progress HUD.
  - Melee punch cooldown & animation, high-speed bike ramming damage, knockback, health bar, win/loss states, and instant replay.
- **Interactive HUD & Navigation**
  - Live HTML5 `<canvas>` radar minimap showing city grid, scanned/unscanned landmarks, and player heading.
  - Directional arrow & distance indicator (`m`) to the next target / Rahul.
  - Speedometer (`km/h`), elapsed timer, scan log, and toast mission alerts.
- **Responsive Desktop & Mobile Support**
  - Automatically switches between keyboard hints on desktop and touch controls on mobile viewports.
- **Zero-Build Standalone Bundle**
  - All JS, CSS, Three.js, and React 19 assets are bundled into a single self-contained `index.html` — works instantly on GitHub Pages or directly in a browser.

---

## Quick Start

### Play Online
Open **https://buzzhvn.github.io/3d-city-game/** in any modern browser with WebGL enabled.

### Run Locally
```bash
git clone https://github.com/buzzhvn/3d-city-game.git
cd 3d-city-game
```
Open `index.html` in Chrome, Edge, Firefox, or Safari.

---

## Tech Stack

- **3D Engine:** Three.js (WebGL)
- **UI & State:** React 19
- **Styling:** Tailwind CSS v4
- **2D Minimap:** HTML5 Canvas API
- **Hosting:** GitHub Pages

---

## License

MIT License — see [LICENSE](LICENSE).

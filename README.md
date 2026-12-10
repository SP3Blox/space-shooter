# Space Shooter — Galactic Defense

![Gameplay](https://img.shields.io/badge/genre-arcade%20shooter-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![Single-file HTML5](https://img.shields.io/badge/built%20with-single%20HTML5-orange) ![Version](https://img.shields.io/badge/version-2.0.0-brightgreen)

A fast, browser-based vertical space shooter. Pilot your fighter, blast waves of enemy ships, grab power-ups, and survive as every wave gets faster and harder.

## Overview

- **Single file:** the entire game — UI, graphics, and logic — lives in one `index.html`. No build step, no dependencies to install. Just open it in a browser.
- **Play online:** GitHub Pages serves the live game (see [Play online](#play-online)).
- **Play offline:** open `index.html` locally, or install the Android build from [Releases](#android-app-releases).
- **Wave progression:** every 15 kills advances a wave — spawn rate and enemy speed scale with your wave.
- **Power-ups:** destroyed enemies can drop boosts (spread shot, rapid fire, extra life).

## Play online

▶️ **[Play Space Shooter online](https://sp3blox.github.io/space-shooter/)**

## How to play

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | Arrow keys / `A` `D` | Drag to move |
| Fire | `Space` | Hold touch (auto-fires while dragging) |
| Start / restart | `Enter`, `Space`, or click **Start Game** | Tap **Start Game** |

You have **3 lives** (shown as ♥ in the HUD). Getting hit costs a life and makes you briefly invulnerable. Lose all lives and the run ends — press **Play Again** to retry.

## Features

- **6 enemy types** with different size, HP, speed, score, and firing behavior:
  scout · fighter · raider · brute · hunter · support (heals itself)
- **Power-ups:** spread shot (up to 3-way), rapid fire, extra life (max 5)
- **Wave system:** difficulty ramps with every wave
- **Effects:** particle explosions, scrolling starfield, enemy HP bars, invulnerability blink
- **Responsive:** full-screen canvas with devicePixelRatio-aware rendering; works on desktop and mobile
- **Offline-friendly:** no server, no accounts — your browser is the whole platform

## Enemies

| Enemy | HP | Points | Notes |
| --- | --- | --- | --- |
| Scout | 1 | 10 | Small and weak |
| Fighter | 2 | 25 | Shoots back |
| Raider | 3 | 45 | Shoots more often |
| Brute | 8 | 80 | Big and tanky |
| Hunter | 2 | 50 | Fast, aggressive shooter |
| Support | 1 | 30 | Slowly regenerates HP |

## Android app (Releases)

The game targets Android as a **WebView app** (the HTML5 game wrapped in a native shell — no separate native code to maintain). Grab the latest build from the [Releases page](https://github.com/SP3Blox/space-shooter/releases):

1. On your phone, open **Releases** above and download the `.apk` from the newest release.
2. Allow installs from your browser if Android asks (Settings → Special app access → Install unknown apps) — this is normal for sideloaded apps.
3. Install and launch **Space Shooter**.

> The APK is a sideload build signed for personal use; it is **not** published on Google Play.

### Build it yourself (from source)

```text
space-shooter/
├── index.html   # the whole game (HTML, CSS, JS in one file)
├── README.md
└── (android wrapper provided in the release source archive)
```

Options to produce an APK from this repo's `index.html`:

- **Online builder (no local SDK):** open [apps.workers.dev / PWABuilder](https://www.pwabuilder.com/) or a similar WebView-to-APK service, point it at the [live site](https://sp3blox.github.io/space-shooter/), and download the generated Android package. This is the easiest path if you don't have the Android SDK installed.
- **Local Android SDK:** create a WebView project in Android Studio, copy `index.html` into `app/src/main/assets/`, load it with `file:///android_asset/index.html`, set the app name/icon, then **Build → Build App Bundle / APK**.
- **Capacitor / Cordova:** `npx cap add android` in a project containing this `index.html`, then build with Gradle.

## Run locally

No install needed:

```bash
git clone https://github.com/SP3Blox/space-shooter.git
cd space-shooter
# open index.html in any modern browser, or serve it:
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Project structure

```text
.
├── index.html   # Space Shooter v2.0 — Galactic Defense (all-in-one game)
└── README.md    # this file
```

Gameplay tuning lives in the `CONFIG` object at the top of the script in `index.html` (player speed, spawn rates, power-up durations, wave kill target, etc.).

## Tech

- Vanilla HTML5 / CSS / JavaScript — Canvas 2D rendering
- Google Fonts (Orbitron + Inter) for the HUD and menus
- GitHub Pages for hosting the live demo

## License

MIT — use, modify, and share freely.

## Contributing

Issues and pull requests are welcome. Keep the game single-file and dependency-free unless there's a good reason not to.

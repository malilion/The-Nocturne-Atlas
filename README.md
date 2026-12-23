# The Nocturne Atlas

**English** · [繁體中文](README.zh-TW.md)

**A moonlit wizarding world, grown from a single word.**

Type any word as a seed and a world rises around it: a gothic castle, a lakeside village, a forest, distant ruins. Tour it like a film, walk it, or fly over it, all in your browser.

### [▶ Enter the world](https://malilion.github.io/The-Nocturne-Atlas/)

Free to play, with nothing to install and no account.

[![Castle of Veyra in daylight, with floating candles around its towers](docs/screenshots/castle-day.png)](https://malilion.github.io/The-Nocturne-Atlas/)

## What you'll find

- **A world of your own.** The same seed always recreates the same world, so you can share a place by sharing its word.
- **Eight landmarks.** Castle of Veyra, Lumen Row, Mirror Mere, the Thorn Veil, the Astral Spire, the Umbravale Range, Orison Ruins, and Veilcross Station.
- **Three interiors.** Step inside the candlelit Great Hall, the Veilcross waiting hall, and the Veyra Archive library.
- **A small quest.** Decode the departure board at Veilcross, speak with Clerk Elyra, and carry a delivery to a landmark chosen by your seed.
- **Night and day.** One key changes the sky, fog, light, water, and music level.
- **Original music.** "Beyond the Mist" stays silent until you turn the sound on.

| | |
| --- | --- |
| ![Lumen Row and its fountain at night](docs/screenshots/village.png) | ![The Astral Spire surrounded by floating candles in daylight](docs/screenshots/tower-day.png) |
| ![The Veilcross waiting hall with its glowing departure board](docs/screenshots/station-hall.png) | ![Floating candles and banners in the Great Hall](docs/screenshots/great-hall-day.png) |

<details>
<summary>All ten scenes, by night and by day</summary>

Captured in the live scene from seed `MAGIC-001`, generator `2.9.0`, Medium quality.

| Scene | Night | Day |
| --- | --- | --- |
| Castle of Veyra | ![Castle of Veyra at night](docs/screenshots/castle.png) | ![Castle of Veyra in daylight](docs/screenshots/castle-day.png) |
| Lumen Row | ![Lumen Row at night](docs/screenshots/village.png) | ![Lumen Row in daylight](docs/screenshots/village-day.png) |
| Mirror Mere | ![Mirror Mere at night](docs/screenshots/lake.png) | ![Mirror Mere in daylight](docs/screenshots/lake-day.png) |
| The Thorn Veil | ![The Thorn Veil at night](docs/screenshots/forest.png) | ![The Thorn Veil in daylight](docs/screenshots/forest-day.png) |
| Astral Spire | ![Astral Spire at night](docs/screenshots/tower.png) | ![Astral Spire in daylight](docs/screenshots/tower-day.png) |
| Moving Stair | ![Moving Stair at night](docs/screenshots/courtyard-stair.png) | ![Moving Stair in daylight](docs/screenshots/courtyard-stair-day.png) |
| Aerial Survey | ![Aerial Survey at night](docs/screenshots/aerial.png) | ![Aerial Survey in daylight](docs/screenshots/aerial-day.png) |
| The Great Hall | ![The Great Hall at night](docs/screenshots/great-hall.png) | ![The Great Hall in daylight](docs/screenshots/great-hall-day.png) |
| Veilcross Waiting Hall | ![Veilcross Waiting Hall at night](docs/screenshots/station-hall.png) | ![Veilcross Waiting Hall in daylight](docs/screenshots/station-hall-day.png) |
| Veyra Archive | ![Veyra Archive at night](docs/screenshots/library-hall.png) | ![Veyra Archive in daylight](docs/screenshots/library-hall-day.png) |

</details>

## How to explore

1. Keep the suggested seed or type your own, then choose **Enter realm**.
2. You arrive at the castle. Press `Space` or **Resume** to start the guided tour, or pick a place from the bar at the bottom.
3. Press `M` for sound and `N` to switch between night and day.

| Move | Keys |
| --- | --- |
| Guided tour | `T`, then `Space` to pause or resume |
| Walk | `G`, click the world, then `WASD`; hold `Shift` to go faster |
| Fly | `F`, click the world, then `WASD` and `Q` / `E`; hold `Shift` to go faster |
| Orbit | `O`, then drag to rotate and scroll to zoom; `A` toggles auto-rotation |
| Release the mouse | `Esc` |

| Go to | Keys |
| --- | --- |
| Castle, Village, Lake, Forest, Tower, Mountains, Ruins, Station | `1`–`8` |
| Moving Stair, Aerial Survey | `9`, `0` |
| Great Hall, Veilcross waiting hall, Veyra Archive | `H`, `I`, `L` |
| A new random world | `R` |

**On a phone or tablet,** use the tour, the scene bar, and orbit: drag with one finger and pinch to zoom. Walking and flying need a keyboard. The interface is in English.

**If it runs slowly,** open **HUD** and choose the Low quality tier. The same panel has a reduced camera motion option.

## How it's made

The Nocturne Atlas is built directly on Three.js and TypeScript, inside a React and Next.js app bundled with Vite. Architecture, terrain, water, vegetation, and residents are generated in the browser at runtime. No third-party models, textures, characters, or franchise assets are used.

The [implementation notes](docs/implementation-notes.md) cover the shaders, instancing, distance streaming, rebuild pipeline, and generator history.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Code: MIT](https://img.shields.io/badge/Code-MIT-yellow.svg)
![Art and music: CC BY-NC 4.0](https://img.shields.io/badge/Art_%26_music-CC_BY--NC_4.0-lightgrey.svg)

### Run it locally

Use Node.js 24. The app also builds on 22.13 or later, but the test command does not run on Node.js 22.

```bash
npm install
npm run dev
```

| Command | Purpose |
| --- | --- |
| `npm run build` | Production build |
| `npm test` | Deterministic regression tests |
| `npm run lint` | Static checks |

## Credits and license

Created by **Malilion** · [malilion.com](https://malilion.com) · [GitHub](https://github.com/malilion/The-Nocturne-Atlas)

| Part | License | In short |
| --- | --- | --- |
| Source code | [MIT](LICENSE) | Free to use, including commercially, if you keep the license notice |
| Original music, images, and screenshots | [CC BY-NC 4.0](ASSETS_LICENSE.md) | Share and adapt with credit to Malilion, for non-commercial use |

© 2026 Malilion. Third-party packages keep their own licenses.

---

<!-- malilion-ecosystem-footer -->
<p align="center"><sub>🦁 Part of the <a href="https://github.com/malilion">MaliLion</a> ecosystem · <a href="https://malilion.com">malilion.com</a> · <a href="https://github.com/malilion?tab=repositories">More projects</a></sub></p>

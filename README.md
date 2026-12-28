# Car Race 3D

A self-contained, **100% offline 3D car racing game** built with pure WebGL, procedural Canvas 2D textures, and synthesized Web Audio. No external CDNs, assets, or build steps required — open `index.html` directly in any modern browser to play.

## Features

- **Zero Dependencies / Offline Ready** — Single `index.html` file (~146 KB) with inline shaders, procedural textures, synthesized sound effects, and inline SVG favicon.
- **3 Selectable 3D Circuits**
  - **Suncoast** — Golden-hour coastal GP with turquoise ocean, sailboats, cypress trees, and Mediterranean villas.
  - **Redline Canyon** — High-noon desert mesa with flat-top rock spires, saguaro cacti, and elevation crests.
  - **Midnight Metro** — Night bayfront loop with illuminated skyscrapers, steel-and-glass control tower, wet-sheen asphalt, and warm-amber / cool-cyan streetlamp pools.
- **3 Selectable Supercars**
  - **Veloce GT** — Balanced handling and speed.
  - **Stratos RS** — Higher top speed.
  - **Titan VX** — Rapid acceleration and grip.
- **Gameplay & Feel**
  - 3- or 5-lap races against **5 AI racers** with subtle rubber-banding.
  - 5-light start countdown (hold gas on `GO!` for a launch boost).
  - Drift-to-charge **Nitro** system, glowing track **boost pads**, velocity-aligned skidmarks, and wispy drift smoke.
  - 4-sector anti-cheat lap timing, live lap delta badge, `WRONG WAY` alert, and offline `localStorage` track records.
  - 3 camera modes (`CHASE`, `HOOD`, `HIGH`) with dynamic FOV kick and configurable trauma-based camera shake.
- **Synthesized Web Audio**
  - Bus-routed engine synthesizer with 6-speed shifts, drift tire screech, nitro jet roar, curb rumble, impact crunch, countdown beeps, and lap chimes behind a master compressor/limiter.
- **Responsive & Touch Friendly** — Includes automatic touch controls on mobile/touch devices.

## Play

Download or clone this repository and open `index.html` in Chrome, Edge, Firefox, or Safari. No local server or internet connection is needed.

## Controls

| Key | Action |
|---|---|
| `W` / `↑` | Accelerate |
| `S` / `↓` | Brake / Reverse |
| `A` / `D` or `←` / `→` | Steer |
| `Space` | Drift (charges Nitro) |
| `Shift` / `N` | Nitro Boost |
| `C` | Switch Camera (`CHASE` / `HOOD` / `HIGH`) |
| `R` | Reset car to track centerline |
| `P` / `Esc` | Pause menu (Volume & Camera Shake sliders) |
| `M` | Mute / unmute SFX |

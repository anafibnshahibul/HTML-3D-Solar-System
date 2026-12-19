# Solar Engine PRO

An interactive, single-page Three.js solar-system experience with cinematic lighting, procedural worlds, orbital motion, and an astronomical HUD.

![Solar Engine PRO preview](img/solar-engine-preview.svg)

## Highlights

- HDR-style Unreal Bloom post-processing makes the Sun, corona, and atmospheric rims glow naturally.
- Procedural canvas textures, bump maps, cloud layers, rings, moons, asteroid belts, comets, nebulae, and layered starfields are generated at runtime.
- Click a planet to inspect its data and satellite system.
- OrbitControls supports rotate, zoom, and pan navigation.
- Time Warp changes orbital and rotation speed without stopping the visual simulation.
- Cinematic Tour follows the planets automatically.
- Ultra Quality uses device pixel ratio and stronger bloom; Performance Mode reduces GPU load for smaller devices.
- Optional `music.mp3` audio starts after the first pointer interaction so browser autoplay policies are respected.

## Run locally

The project has no build step or package manifest. Serve the repository root so browser asset and audio rules work correctly:

```sh
rtk proxy py -m http.server 8000
```

Open <http://localhost:8000> in a modern WebGL-capable browser.

## Deploy to Vercel

This is a static site, not an Angular application. The included `vercel.json` disables the build step and serves `index.html` directly. If the Vercel dashboard still shows `ng build`, open Project Settings and set:

- Framework Preset: `Other`
- Build Command: empty / disabled
- Output Directory: `.`

The `ng: command not found` error means Vercel is using an Angular build command even though this repository has no Angular CLI or `package.json`.

## Controls

- Left-drag: rotate the camera
- Mouse wheel / pinch: zoom
- Right-drag: pan
- Click a planet: open its detail panel
- `Top View`: return to the system overview
- `Cinematic Tour`: start or stop the guided camera
- `Ultra Quality`: toggle between the full-resolution and performance render paths
- `Time Warp`: adjust simulation speed

## Project structure

```text
index.html                 Markup, styles, procedural textures, Three.js scene, and interactions
img/solar-engine-preview.svg  README hero artwork
img/                       Additional preview images
music.mp3                  Optional background audio
```

## Development checks

There is no automated test suite. After visual changes, inspect the scene at desktop and narrow-screen widths, test planet selection, camera controls, tour mode, time warp, audio, and both quality modes. Confirm the browser console has no JavaScript or WebGL errors.

## Technology

The experience uses Three.js r128 from CDN scripts, OrbitControls, EffectComposer, RenderPass, UnrealBloomPass, HTML5 Canvas textures, WebGL shaders, and vanilla HTML/CSS/JavaScript. Keep new dependencies optional and compatible with the existing CDN-based setup.

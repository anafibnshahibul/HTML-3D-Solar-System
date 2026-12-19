# Repository Guidelines

## Project Structure

This is a small, static Three.js experience. `index.html` contains the page markup, styles, and scene logic; `img/` holds README preview images; `music.mp3` is the optional background audio; and `README.md` documents the project and controls. There is no separate source, test, or build directory.

## Run and Verify

There is no package manifest, build step, or automated test suite. Serve the repository root locally to avoid browser restrictions on assets:

```sh
rtk proxy py -m http.server 8000
```

Then open `http://localhost:8000`. Verify changes in a browser, including planet selection, camera controls, the tour, time-speed slider, audio, and narrow-screen layout. Check the browser console for JavaScript or WebGL errors.

## Style and Conventions

Keep the project dependency-light and compatible with its existing Three.js r128 CDN scripts. Put page-specific CSS and JavaScript in `index.html` unless a change clearly benefits from a separate file. Use four spaces for HTML/CSS/JavaScript indentation, descriptive camelCase JavaScript names, and uppercase planet labels to match the existing UI. Keep generated textures and effects efficient; avoid per-frame allocations where practical.

## Tests

No test framework or coverage requirement is configured. For visual or interaction changes, manually inspect the scene at desktop and mobile widths, test the affected controls, and confirm the page still loads without console errors. For static content changes, check the affected paths and links.

## Commits and Pull Requests

Recent history uses short, direct subjects, though several messages are generic. Prefer an imperative summary such as `Improve planetary lighting`. Pull requests should explain the visible change, list manual checks performed, link related issues when applicable, and include before/after screenshots for visual updates.

## Assets and Configuration

Keep referenced assets in the repository and use relative paths (for example, `img/img1.jpg` and `music.mp3`). External Three.js and font URLs currently load from CDNs; avoid adding dependencies or credentials without documenting the need.

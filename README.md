# wpscon
 .gitignore
# Eye - Crimson

An animated crimson ASCII-style 3D eye, drawn on a canvas and shown inside a mock code editor and terminal. Created by Fwebyon11,11.

## Live demo

Once GitHub Pages is enabled for this repository, the page is available at:
`https://YOUR_USERNAME.github.io/crimson-eye/`

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and metadata |
| `style.css` | All styles (editor, eye window, terminal, search bar) |
| `script.js` | Eye rendering, animation, mouse/touch gaze, terminal log, search |
| `LICENSE` | All rights reserved (see below) |

## Running locally

No build step and no dependencies. Put the three files in one folder and open `index.html` in a modern browser.

The layout is designed for a 576×1024 portrait frame. It scales and centres itself to fit any screen, including phones.

## Features

- **Eye:** a spherical eye drawn as text glyphs on a canvas, with red iris striations, a breathing pupil, a limbal ring and veined sclera.
- **Blinks:** the eye blinks about every 3 seconds.
- **Gaze:** the eye wanders on its own. Moving the mouse or touching the canvas steers it for about 2.5 seconds.
- **Glitch:** occasional horizontal row shifts.
- **Terminal:** a typed startup log and a live readout of gaze and pupil values.
- **Search bar:** type a query and choose Google, Wikipedia or YouTube. Results open in a new tab.

## Tuning

| Constant | Where | Effect |
| --- | --- | --- |
| `CW`, `CH`, `FONT` | `script.js`, canvas setup | Glyph cell size and font size |
| `RAMP` | `script.js` | Glyph set, darkest to brightest |
| `R = W0 * 0.44` | `script.js`, `render` | Eyeball width |
| `ri = R * 0.47` | `script.js`, `render` | Iris radius |
| `nextBlink` interval | `script.js`, `update` | Blink frequency |
| `Math.random() < 0.02` | `script.js`, `update` | Glitch frequency |
| `ENGINES` | `script.js` | Search engines and their URLs |

## Publishing with GitHub Pages

1. Push this repository to GitHub as a public repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute, the site is live at the address shown on that page.

## License

Copyright (c) 2026 Fwebyon11,11. All rights reserved. See `LICENSE`. Viewing in a browser for personal evaluation is permitted; copying, modifying or redistributing requires written permission.

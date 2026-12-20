# Endless Flight

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

A tiny, relaxing arcade flight simulator that runs entirely in the browser — no missions, no objectives, just an endless procedurally generated world to fly over.

![Screenshot](./assets/screenshot.png)

Built with [Three.js](https://threejs.org/), a single self-contained HTML file, no build step, no dependencies to install.

## Play it

Just open [`endless-flight.html`](./endless-flight.html) in a browser (Chrome, Safari, Firefox — anything with WebGL). No server required, though a local one works too:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/endless-flight.html
```

## Controls

| Key | Action |
|---|---|
| `W` / `S` | Pitch up / down |
| `A` / `D` | Turn left / right |
| `Shift` / `Ctrl` | Throttle up / down |
| `C` | Change view (external / cockpit) |
| `M` | Music on / off |
| `R` | Reset plane |

## Features

- Infinite procedurally generated terrain — mountains, lakes, rivers, deserts, oceans, islands
- Small towns and coastal villages, lit up at night
- Ships drifting on the open ocean, with navigation lights
- Day/night cycle with a sun, a moon, and a time-of-day control you can scrub or speed up
- Zone-based weather: drifting storm fronts with rain, lightning, and wind that actually pushes the plane around
- A soft, hazy atmosphere that drifts between clear and overcast

## Contributing

This started as a weekend side project and is very much a work in progress. If you'd like to improve it — better flight physics, new terrain features, mobile/touch controls, anything — pull requests and issues are very welcome.

The whole thing lives in one file (`endless-flight.html`): HTML, CSS and JavaScript together, to keep it trivially easy to open and run anywhere.

## License

MIT — see [LICENSE](./LICENSE).

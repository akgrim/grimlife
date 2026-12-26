# GrimLIFE

A full-screen, audio-reactive pixel experience on black — crafted by Art Piatek (GrimLIFE Design). Up to 262,144 GPU particles form seven morphing worlds that react to the mouse and to sound. One HTML file, no dependencies, no build step.

## Quick launch
- Double-click `C:\=projects=\GrimLIFE\GrimLIFE.html` to run the last verified version (Chrome or Edge).
- Source and Git repository: `versions\v0.1.0\` (everything is in `index.html`).

## Controls
| Input | Action |
|---|---|
| Move / click / hold | Stir, shockwave, black hole (release to burst) |
| `1`-`7`, `Space` | Pick a world, next world |
| `A` | Change worlds automatically |
| `+` `-` or scroll | Pixel size |
| `M` `F` `S` | Mute, fullscreen, performance readout |
| `I`, `Esc` | Open/close GrimLIFE Studio info card |

Sound sources: built-in generative music, microphone, system audio, or a song file (button or drag and drop).

## Development
- Edit `index.html` and reload. There is nothing to install or build.
- After verifying, copy it over the root `GrimLIFE.html` and run `debug\health-check.cmd`.
- `window.grimlife` exposes `state`, `go(world)`, `frame(ms)`, `gl` and `sound` for testing.

## GitHub and hosting
- Repository (public): https://github.com/akgrim/grimlife
- Live site: https://grimlife.akp-grim.workers.dev
- Deploy: run `wrangler deploy` in the version folder. Only `index.html` is published.

## Known limitations
- Needs WebGL2 with hardware acceleration.
- Frame rate follows the display: 120 fps needs a 120 Hz or faster screen.
- Microphone and system audio are blocked when the page is embedded, such as in a claude.ai artifact.
- Microphone, system audio, song file input, `file://` direct launch, real touch devices and non-Chromium browsers have not been tested yet.
- Details and current verification status are listed in `debug\HANDOFF.md`.

## Windows launcher artwork

The Windows icon is `branding/app.ico`. Keep the same artwork in launcher and installer builds.
In the Projects workspace, run `debug\build-launcher.cmd` to rebuild `GrimLIFE.exe` and `debug\health-check.cmd` to check icon resources and the project. The builder tests the launch target before replacing the EXE.

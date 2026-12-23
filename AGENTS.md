# GrimLIFE: guide for AI agents

Read `C:\=projects=\AGENTS.md` first. Its workspace rules (folder layout, two copies of README and CHANGELOG, versioning, no pushing without being told) apply here. This file covers only the code.

## What it is
A full-screen, audio-reactive pixel visualizer. Everything is in `index.html`: CSS, HTML, GLSL and plain JavaScript. No libraries, no build step, no network requests.

## What the owner asked for (keep these true)
In their words: "pixel-perfect mesmerising, ultra low latency", "crazy pixel animations that interact with the mouse and sound", "lightweight 120fps", "on a black background", "an experience". In practice:
- One dependency-free file that opens by double-click from `file://`.
- Black background. Every grid cell is a whole number of device pixels. No blur or anti-aliasing in the final image.
- A frame must fit in 8.3 ms on integrated graphics.
- The product name is written `GrimLIFE`, exactly.

## How a frame works (`frame()`)
1. `meter()` adjusts the particle count; `listen()` turns audio into 64 bins, 4 bands and a kick value.
2. `fluid()` runs a small fluid solver (long side about 144 cells) stirred by the pointer.
3. `PARTICLE` simulates and draws all particles in one pass, using transform feedback, into `now`.
4. `TRAIL` drifts and fades the previous frame, then keeps the brighter of trail and live pixels. Live pixels appear at full brightness at once, so trails add no lag.
5. `INK` converts brightness and hue to an 8x8 palette (64 entries) with ordered dithering, and draws the pointer.
6. `blitFramebuffer` enlarges the low-resolution grid by the whole number `px`, with NEAREST.

Render targets store brightness in R and brightness x hue in G. Positions are in grid pixels with y pointing up.

## Where things are in `index.html`
| Section | Contents |
|---|---|
| Worlds | `WORLDS`: name, colours, trail drift. Index 0 is the title screen, 1-7 are selectable |
| Shaders | All GLSL. `world()` in `PARTICLE` holds the shape of each world; Swarm (6) is handled in `main()` instead |
| GL plumbing | Programs, textures, particle buffers, `GLYPH` title letters |
| Pixel grid | `grid()`: resizing and render targets |
| Colour | OKLCH palette generation |
| Pointer | Input, shockwaves, idle hiding |
| Sound | `sound`: synth, sequencer, mic, system audio, song files. `listen()`: analysis |
| Frame / Frame budget | `frame()`, `meter()`, GPU timer |
| Controls | Buttons, keys, wheel, drag and drop |

## Adding a world
1. Add an entry to `WORLDS`.
2. Add a branch to `world()` that returns `vec4(x, y, light, hue)`. Position is in half-screen units and hue runs 0 to 1. Mandala is the fall-through case at the end, so give it an `if(w==7)` or put the new branch before it.
3. Replace the hard-coded seven: `to % 7` appears in several places, and the number keys stop at `'7'`.
4. Update the README controls and both changelogs.

## Changing the title
Letters are 5x7 bitmaps in `GLYPH`, spaced 6 cells apart. For n letters the width is `6n-1`. The shader hard-codes that width (47) twice and half of it (23.5) once.

## Traps
- **Hidden windows:** browsers throttle `requestAnimationFrame` in hidden or covered windows. A reading of 1-4 fps there is not a real regression. This caused a false alarm once already.
- **Benchmarking:** `grimlife.frame(ms)` steps a frame by hand. Keep its timestamps increasing by about 8 ms. Mixing them with the live loop makes `meter()` cut the particle count and spoils the result.
- **GPU timing:** call `gl.readPixels` after a batch of frames to force the GPU to finish before you read the clock.
- **WebGL feedback:** a texture cannot be read while it is being drawn to. That is why `trail`, `flow` and `press` are swapped pairs.
- **Browser permissions:** sound needs a user click to start. Microphone and system audio also need the owner to accept a browser prompt.

## Testing by hand
Open the page, press `S` for the readout, then check in the console:
- `grimlife.state`: grid size, particle count, audio bands, kick.
- `grimlife.go(n)`: switch world.
- `grimlife.gl.getError()`: should be 0.

<!-- project-manager:start -->
**Library rules first.** If `../../../AGENTS.md` exists, read it before changing anything here. This checkout belongs to a library run by the Project Manager. The project rules below still apply.
<!-- project-manager:end -->

# GrimLIFE: guide for AI agents

Read `C:\=projects=\AGENTS.md` first. Its workspace rules (folder layout, two copies of README and CHANGELOG, versioning, no pushing without being told) apply here. This file covers only the code.

## What it is
A full-screen, audio-reactive pixel visualizer and brand webpage for Art Piatek (GrimLIFE Design). Everything is in `index.html`: CSS, HTML, GLSL, inline SVG favicon and plain JavaScript. No libraries, no build step, no network requests on load.

## What the owner asked for (keep these true)
In their words: "pixel-perfect mesmerising, ultra low latency", "crazy pixel animations that interact with the mouse and sound", "lightweight 120fps", "on a black background", "an experience", plus brand promotion and a clever hidden link to their GL portfolio (`https://gldesign.akp-grim.workers.dev/`). In practice:
- One dependency-free file that opens by double-click from `file://` or hosts directly as a webpage.
- Black background. Every grid cell is a whole number of device pixels. No blur or anti-aliasing in the final image (and no CSS `backdrop-filter` blur on overlays).
- A frame must fit in 8.3 ms on integrated graphics.
- The product name is written `GrimLIFE`, exactly (never put `GrimLIFE` inside an `uppercase` label).

## How a frame works (`frame()`)
1. `meter()` adjusts the particle count (including a 45-frame light probe at 16,000 particles to relearn slower display refresh rates without mistaking real GPU overload for a slower screen); `listen()` turns audio into 64 bins, 4 bands and a kick value.
2. `fluid()` runs a small fluid solver (long side about 144 cells) stirred by the pointer.
3. `PARTICLE` simulates and draws all particles in one pass, using transform feedback, into `now`.
4. `TRAIL` drifts and fades the previous frame, then keeps the brighter of trail and live pixels. Live pixels appear at full brightness at once, so trails add no lag.
5. `INK` converts brightness and hue to an 8x8 palette (64 entries) with ordered dithering, and draws the pointer.
6. `blitFramebuffer` enlarges the low-resolution grid by the whole number `px`, with NEAREST.

Render targets store brightness in R and brightness x hue in G. Positions are in grid pixels with y pointing up.

## Brand layer & hidden GL portfolio portal
- The opening screen (World 0) stays completely minimal (particle `GrimLIFE` title + original hint; `#brand` starts `hidden`). After `begin()`, the minimal top-right `#brand` (`GrimLIFE`) appears, auto-hides with `.idle` alongside `#bar`, and toggles `#about` (also bound to `I` / `Esc`).
- `#about` promotes GrimLIFE / Art Piatek with Instagram (`https://www.instagram.com/grimlife_racing/`), SoundCloud (`https://soundcloud.com/addy-grim/tracks`), and a Share button — intentionally without exposing the portfolio link until unlocked.
- `unlockGL(via)` reveals both `#portal` (top-center dismissible pill) and `#secretSlot` (inside `#about`) linking to `https://gldesign.akp-grim.workers.dev/`, firing a shockwave and `sound.chime()`. Three triggers:
  1. Keyboard: press `G` then `L` within 1.5 s.
  2. Studio wordmark: open `#about`, click `G` then `L` in `#aboutTitle`.
  3. Canvas singularity: hold a black hole down for 3.5 s (`performance.now() - M.downAt >= 3500`).

## Where things are in `index.html`
| Section | Contents |
|---|---|
| Head & CSS | Webpage meta/OG tags, inline SVG pixel favicon, pure-black zero-blur UI styles |
| Worlds | `WORLDS`: name, colours, trail drift. Index 0 is the title screen, 1-7 are selectable |
| Shaders | All GLSL. `world()` in `PARTICLE` holds the shape of each world; Swarm (6) is handled in `main()` instead |
| GL plumbing | Programs, textures, particle buffers, `GLYPH` title letters |
| Pixel grid | `grid()`: resizing and render targets |
| Colour | OKLCH palette generation |
| Pointer | Input, shockwaves, idle hiding |
| Sound | `sound`: synth, sequencer, `chime()`, mic, system audio, song files. `listen()`: analysis |
| Frame / Frame budget | `frame()`, `meter()` (with display-rate probe), GPU timer |
| Controls | Buttons, keys, wheel (220 ms cooldown), drag and drop, Studio modal & hidden GL portal |

## Adding a world
1. Add an entry to `WORLDS`.
2. Add a branch to `world()` that returns `vec4(x, y, light, hue)`. Position is in half-screen units and hue runs 0 to 1. Mandala is the fall-through case at the end, so give it an `if(w==7)` or put the new branch before it.
3. Replace the hard-coded seven: `to % 7` appears in several places, and the number keys stop at `'7'`.
4. Update the README controls and both changelogs.

## Changing the title
Letters are 5x7 bitmaps in `GLYPH`, spaced 6 cells apart. For n letters the width is `6n-1`. The shader hard-codes that width (47) twice and half of it (23.5) once.

## Traps
- **Hidden windows:** browsers throttle `requestAnimationFrame` in hidden or covered windows. A reading of 1-4 fps there is not a real regression. `visibilitychange` resets `ti` and `slowStreak` on return, and `meter()` ignores intervals `> 200 ms` or `< 2 ms` and refuses display-rate probes slower than `42 ms` (~24 Hz).
- **Benchmarking:** `grimlife.frame(ms)` steps a frame by hand. Keep its timestamps increasing by about 8 ms. Mixing them with the live loop makes `meter()` cut the particle count and spoils the result.
- **GPU timing:** call `gl.readPixels` after a batch of frames to force the GPU to finish before you read the clock.
- **WebGL feedback:** a texture cannot be read while it is being drawn to. That is why `trail`, `flow` and `press` are swapped pairs.
- **Browser permissions:** sound needs a user click to start. Microphone and system audio also need the owner to accept a browser prompt.
- **Elapsed timers vs clamped `dt`:** `dt` is clamped to `1/30 s`, so real-time holds (like the 170 ms black-hole onset and 3.5 s singularity portal) must measure `performance.now() - M.downAt`, not accumulated `dt`.

## Testing by hand
Open the page, press `S` for the readout, then check in the console:
- `grimlife.state`: grid size, particle count, audio bands, kick, `best`, `portal`.
- `grimlife.go(n)`: switch world.
- `grimlife.gl.getError()`: should be 0.

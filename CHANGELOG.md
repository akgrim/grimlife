# Changelog

All notable changes to **GrimLIFE** are documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased] - 2026-12-23

### Changed
- The Windows launcher uses the project artwork from `branding/app.ico`.

### Verified
- The launch target passed `--check`. All embedded icon sizes matched the ICO.

## [Unreleased] - 2026-12-23
### Added
- Cloudflare Workers setup: `wrangler.jsonc`, which publishes only `index.html`.
- Live at https://grimlife.akp-grim.workers.dev and on GitHub at https://github.com/akgrim/grimlife.
- Brand-promoting webpage polish: SEO & Open Graph metadata, inline SVG pixel favicon, an auto-hiding top-right `GrimLIFE` trigger that appears only after clicking to begin (keeping the opening particle-title screen completely minimal), and a zero-blur pure-black Studio dialog (`I` / `Esc`) featuring Art Piatek's brand overview, capabilities, Instagram, SoundCloud and a Share button.
- Hidden GL portfolio portal (`https://gldesign.akp-grim.workers.dev/`) with three discovery paths (keyboard `G` then `L`, clicking `G` then `L` in the Studio dialog wordmark, or holding a black hole past 3.5 s to reach singularity) plus a synth chord chime and dismissible top portal pill.

### Changed
- Synced `Fullscreen` button `aria-pressed` state via `fullscreenchange`, prevented `#stats` and `#portal` from overlapping, and added an explicit `AudioContext.resume()` guard before `capture()` / `song()` playback.
- Replaced the legacy `claude:search` meta tag with standard webpage metadata.

### Fixed
- **Mute before starting:** `sound.init()` now initializes output gain to `this.muted ? 0 : .8`, and toggling Mute while the `AudioContext` is not running updates gain immediately.
- **Slower-display refresh relearning:** `meter()` now runs a brief 45-frame light probe at 16,000 particles after two steady slow windows to distinguish a slower display (e.g. 145 Hz to 60 Hz or 120 Hz) from real GPU overload, updating `best` and restoring particle count cleanly.

### Verified
- Visible browser (1440×810, local HTTP): 145 fps on 145 Hz display, CPU 0.18–0.33 ms, GPU 1.38–3.49 ms, 0 console errors across Title and all 7 worlds.
- Verified in browser: mute-before-start UI flow, Studio dialog & Share button, all 3 hidden GL portfolio unlocks (`G`+`L` keys, `G`+`L` wordmark, 3.5 s black-hole singularity hold), `+`/`-` pixel sizing, 220 ms scroll-wheel cooldown, `#stats`/`#portal`/`#brand` spacing, and `#full` button press.
- Verified via deterministic Node unit tests against extracted `index.html` code: `sound.init()` mute gain = 0, and `meter()` across 145→60 Hz, 145→120 Hz, 60→145 Hz, real 145 Hz GPU overload, and hidden-tab 2 fps throttling.
- Launcher check (`launch.py --check`) passed and root `GrimLIFE.html` matches `versions\v0.1.0\index.html`.
- Edge, muted: opening `GrimLIFE.html` from `file://` and playing a song through the file picker, 144 fps.
- Not yet tested: microphone, system audio, song drag and drop, real touch devices, Firefox/Safari, and subjective audio/latency feel.

## [v0.1.0] - 2026-12-22
### Added
- Seven worlds: Pulse, Galaxy, Tunnel, Terrain, Attractor, Swarm, Mandala.
- Pointer interaction with a live fluid simulation, shockwaves and a black hole.
- Built-in generative music, microphone, system audio and song file input.
- Automatic particle budget to hold the display's refresh rate.
- Agent guide (`AGENTS.md`) and handoff notes (`debug\HANDOFF.md`).

### Changed
- Renamed from the working title Phosphene to GrimLIFE, with a new pixel title.

### Verified
- Integrated Intel UHD graphics: 145 fps at 1440x810; 1.75 ms per frame at 1080p; 5.9 ms at 4K with 262,144 particles.
- Whole-number pixel scaling: 0 mismatched pixels at 1440x810.
- Not yet tested: microphone, system audio and song file input.

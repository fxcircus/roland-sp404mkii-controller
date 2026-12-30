# SP-404MKII Controller

A single-file Web MIDI controller for the Roland SP-404MK2. It puts the things that need menu diving on the hardware one click away in the browser: every effect is visible at once, and each one is drawn as a shape you can grab. No build step, no dependencies. Effect tables, parameter names, CC numbers, note ranges and the button-combo reference are loaded at runtime from JSON files next to the page.

**Live:** https://fxcircus.github.io/roland-sp404mkii-controller/ (open in **Chrome or Edge** — Web MIDI required)

## Run locally

```
python3 -m http.server 8404
```

Then open http://localhost:8404/ in **Chrome or Edge** (`file://` won't work because the app fetches the JSON files).

## UI

One screen. The left side is the sound, the right side is the pads. The pads never move and nothing opens over them.

**The five buses** run left to right the way the signal flows: Input, Bus 1, Bus 2, Bus 3, Bus 4. Each has its own colour, and the open one lends that colour to the rest of the page. Closed buses are spines you can click open or switch on and off.

- **The shape** is the effect: a slope for a filter, falling towers for an echo, a hillside for a reverb. Drag it to move its two main controls together. Every other control changes the shape too, in its own way: level raises it, a high cut wears down the far end, balance sinks it toward dry, sync snaps it to a grid. So when you ride or mod something, you can see it. A bus that is off is flat.
- **Faders** cover every CTRL parameter in real units where the manual pins the scale down. Short lists (LPF / BPF / HPF, OFF / ON) are switches. "SP's own" means the app has not set that control yet, so the unit is using its own value.
- **Hold to punch in / Hold to cut** flips the effect only while held.
- **Mod** puts an LFO on a fader, in time with the SP's clock or free, with a suggested setting for most parameters.
- **The Effects window** lists every effect the open bus can hold, grouped by what it does. One click selects it and switches it on.
- **The routing sentence** ("Input into Bus 1...") is where you tell the app how the unit is set up. Click the underlined words. It is never sent.

**The pads side** has banks A-J, velocity and external input. **Label pads** gives each pad a name and one of 23 icons (kick, snare, hats, cymbal, bass, synth, vocal and so on). A name picks its own icon, so "Kick 2" gets a kick; choose another, or none, to override it. The **looper** sits directly under the pads and folds away when you don't need it.

**Windows** open under the bands: Effects, Keys (chromatic, CH16), Voice (vocoder keys and pitch bend, CH11), Patterns and DJ. Click several and they tile side by side, as many as fit at a playable width; closing one brings back whatever it pushed out. On screens too narrow for both sides, Effects and Play become two pages.

**Along the top:** connection (ports, follow the SP, tempo, MIDI monitor), tempo (tap it, or let the SP's clock set it), **Scenes** (folded away until clicked: recall one, `+` saves the current setup as the next number, `...` opens naming, sharing, export and import), **Donate**, **Find** (press `/`; searches effects, actions and all 70 hardware button combos), **Light / Dark** (dark is the default), and **Stop all**.

Slider gestures: drag, Shift for fine, wheel to nudge, arrow keys when focused, double-click for the default.

## Repo layout

Tracked (the app):
- `index.html` — the whole app.
- `sp404mk2-midi-map.json` — runtime MIDI map; single source of truth for effects, CCs, ranges and notes.
- `sp404mk2-shortcuts.json` — the hardware button combos behind Find anything.
- `sp404mk2-modulation.json` — suggested movements per effect.
- `sp404mk2-horizon.json` — how the UI groups, draws and labels effects, plus the starter scenes.
- `sw.js`, `manifest.webmanifest`, `icon*.svg`, `apple-touch-icon.png` — the installable, offline-capable part.

Reference & planning material lives in a **local-only `plans/` folder** (git-ignored, never pushed): the extracted manual text + index, `MIDI-VERIFICATION.md` (cross-check of every map value against the official manual), `FUTURE-PLANS.md`, the design reference image, and the original Roland PDF. Keep adding anything you don't want uploaded there.

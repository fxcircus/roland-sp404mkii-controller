# CLAUDE.md — roland-sp404mkii-controller

Single-file Web MIDI controller for the Roland SP-404MK2. No build step, Chrome/Edge only.

Installable as a PWA (`manifest.webmanifest` + `sw.js` + `icon.svg` / `icon-16.svg`), and it works offline once visited. `icon-16.svg` is a simplified mark for the browser tab. `apple-touch-icon.png` is a 180×180 render of `icon.svg`, since iOS ignores SVG favicons.

Only external dependency: two Google Fonts (`Anybody` for display type, `Archivo` for everything else), loaded via `<link>` in `<head>`. Local fallbacks are declared, so the app still works offline before they are cached. `Anybody` is loaded for its **width axis**: `fitName()` stretches or squeezes each effect name to fill its band at one height. Everything else is self-contained.

## Run locally
```
python3 -m http.server 8404
```
Open http://localhost:8404/ in Chrome or Edge (Web MIDI needs a Chromium browser; `file://` won't work because the app `fetch`es the JSON files).

## Architecture
- `index.html` — the entire app. `#stage` is a grid of three areas: `#buses` (the five bands), `#dock` (windows that tile: Effects, Keys, Voice, Patterns, DJ) and `#padsPage` (pads + looper), plus three sheets (find, scenes, connection). Below 1280px it splits into two pages, `data-page="fx"` and `"play"`.
- `sp404mk2-midi-map.json` — **single source of truth** for the MIDI panels. Every effect name, CC number, parameter, and note range is loaded from here at runtime. Do NOT hardcode effect names or CC values in the UI code — render from the JSON.
- `sp404mk2-shortcuts.json` — the hardware button combos in Find anything, same runtime-render pattern.
- `sp404mk2-modulation.json` — suggested mods per effect. Opinions, not MIDI facts. The UI calls them **Mod**; `move`/`mv` in the code is the same thing.
- `sp404mk2-horizon.json` — how the UI groups, draws and labels effects, plus the starter scenes. Also opinions: every effect and parameter name in it must exist in the MIDI map, and an effect missing from it still works (group "Other", generic shape).
- The map and shortcuts JSONs were verified line-by-line against the official v5.50 manual — see `plans/MIDI-VERIFICATION.md`.

## Design rules ("Horizon")
There is one look in two lights. **Dark is the default** (`data-dark` on `<html>`, set in the markup); light is opt-in and stored as `sp404_look` only when someone presses the button. Never write the default to storage. Keep these or it stops being one design:
- **Colour is the bus.** `--c1`..`--c5` belong to the buses and the open one is lent to the page as `--c`. Do not colour anything else; Stop all is the only exception.
- **Every effect is a silhouette** drawn by `horizon()`. The handle must sit ON the line and follow the pointer; `aim()` finds the parameter value by asking the picture, so new shapes need no inverse. All shapes share one point count so they can morph.
- **Every parameter changes the picture.** Two are the handle (`x`, `y`, or `bands`); each of the rest has a role in `sp404mk2-horizon.json` (`roles`, with per-effect overrides) that `horizon()` applies once the value is known. A new effect or parameter needs a role, or it falls back to `variant`. Two parameters of one effect must not share a role.
- **Noise never moves the handle.** Grain goes in `fuzz`, added after the handle's height is read.
- **The handle's values are printed in one fixed place** (`.f-read`), never in a label that follows the dot: following meant jumping sides at the edges.
- **Flat.** No gradients as decoration, bevels, shadows or rounded corners.
- **Never show a value we do not know.** `known()` on a parameter is false until it is set here or reported by the SP; the fader then reads "SP's own". Only resolve a range to real units in `parseRange()` when the map's text pins the scale down.
- **No dropdowns for effects.** Everything a bus can hold stays visible and one click away.
- **The pads are never compromised.** Nothing covers, replaces or resizes them except the looper section under them. Anything new that wants space is a window: add it to `WINS` with its least useful width and `layoutWins()` tiles it.
- **Pad icons** (`PAD_ICONS`) are solid silhouettes on a 48 grid that must read at 30px. Only hand-picked icons are stored (`sp404_padicons`); the rest are derived from the pad's name each time, so do not write derived ones to storage.
- Saved state is still format v1 (`collectState` / `applyState`). Scenes, share links and exports from before the redesign must keep loading.

## Local-only `plans/` folder (git-ignored — NEVER pushed)
The entire `plans/` directory is in `.gitignore`. It holds reference/planning material we deliberately keep out of the public repo: `plans/manual-v550-text.txt` + `plans/manual-index.md` (grep the .txt), `plans/MIDI-VERIFICATION.md`, `plans/FUTURE-PLANS.md`, `plans/reference_ui.jpg` (the target design), and `plans/SP-404mk2_v550_reference_eng04_W.pdf` (the 26 MB Roland manual — heavy + copyrighted, never commit it). Keep adding anything that shouldn't be uploaded to `plans/`. The runtime JSONs (`sp404mk2-*.json`) must stay in the **repo root** — the app fetches them relative to `index.html`, so moving them into `plans/` breaks the app.

## GitHub / deploy workflow — push after EVERY finished change
Don't wait to be told "push". As soon as a change is complete, do this without asking:
1. `git add -A && git commit -m "…"`
2. `git push origin main`

Pushing *is* how Roy reviews the work — GitHub Pages redeploys from `main` automatically and he looks at the live site, not localhost.

- Remote: `origin` = `git@github.com:fxcircus/roland-sp404mkii-controller.git` (SSH — this Mac pushes over SSH as `fxcircus`; no gh CLI, no tokens).
- GitHub Pages serves from branch `main`, folder `/root`. **Live site: https://fxcircus.github.io/roland-sp404mkii-controller/** — a push to `main` redeploys it automatically (no extra step). `.nojekyll` is present so Pages serves the files as-is.
- Never commit the Roland PDF (see above). It's in `.gitignore`; keep it there.

### PWA / service worker — no per-push step needed
`sw.js` is **network-first** for everything we ship, so a push to main reaches people on their next load with no action from us. Do NOT convert it to cache-first "for speed": that is exactly the recipe that pins installs to a stale build when someone forgets to bump a constant.

- The cache is written on the way past and only ever **read when the network is unavailable**.
- Same-origin fetches use `cache: 'no-cache'`, forcing revalidation against GitHub Pages instead of accepting its 10-minute `max-age`. A deploy is visible on the next load, not up to ten minutes later.
- `VERSION` in `sw.js` exists **only** so `activate()` can bin older cache stores. Content updates do not need it bumped. Bump it if you change the caching logic itself or want to force every install to re-fetch its offline copy.
- The page is deliberately **not** auto-reloaded when a new worker activates — network-first means the document already came off the network, so a reload would gain nothing and could interrupt a take.
- Adding a new runtime file (another JSON, another asset)? Add it to `PRECACHE` in `sw.js`, or it will not be there offline.

### Verifying before you push
Browser automation is **not** a gate — it's often unavailable, and Roy doesn't expect it. Verify what can be checked statically, then push:
- `node --check` the extracted inline `<script>` (the app is one file, so a syntax error takes the whole page down).
- Confirm CSS `{`/`}` balance and that every `$('id')` in the script has a matching `id="…"` in the markup.
- For visual/SVG work, render to PNG offline and actually look at it — e.g. write a standalone `.svg` and `qlmanage -t -s 1400 -o . file.svg`. This has caught real defects that reasoning alone missed.
- Say plainly what was and wasn't verified in the summary.

## Notes
- No SysEx in either direction: the app can't read the SP's current state (effect, knob positions, sample names, or audio routing). It owns its own UI state and only sends.
- Hardware bus routing (BUS 1/2 TYPE A serial vs TYPE B parallel; BUS 3/4 FAVORITE Bypass/1-16; DRY routing; Input Bus) is hardware-only and not MIDI-readable — the app cannot detect it.

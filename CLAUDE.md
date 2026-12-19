# Reel Studio: project memory

Read this first before any update. Claude Code loads this file automatically at the start of a session.

## What this is
Reel Studio is a browser-only video and social editor. There is no build step, no server and no npm. Open `index.html` in Chrome or Edge. It works offline. Do not add a CDN, a cloud API or an API key.

## Rules for every update
- Add code. Do not delete features, files or existing code. Upgrade and update only.
- Keep the old features working. Run a check after each change (see "How to test").
- Keep chat replies short. The owner has ADHD and wants only the facts. Use `/caveman` and `/rtk` for terse replies and small command output.
- The root `*.js` files (`brand`, `caption-presets`, `drone`, `mask-tracker`, `packs`, `rs-store`) are byte-identical copies of the files in `js/`. If you edit one, edit both.
- Colours: the accent is mint (`--accent: #5EDDBA`, set in the `vn-mint` block of `video.html` and `pv-skin` of `post.html`). Use `var(--accent)` and `var(--on-accent)` for new UI. Do not hard-code yellow.
- `.agents/` is unrelated reverse-engineering material. Leave it alone.
- Never write personal details, such as the owner's email, into outside services or into files that get shared.

## Files
- `index.html`: the home shell. Its mint theme (home, brand settings and splash) is the `rs-mint-home` block at the end. The brand preview colours are the user's own brand data and are not themed. It holds the brand bar, the tabs, and an iframe for each tool. The bar can be compacted or hidden (state key `reelstudio-shell-bar`; `Esc` brings it back). It has a Guide link.
- `video.html`: the main editor (about 15k lines). Timeline, canvas, captions, plots, speed ramps, text, export.
- `post.html`: social post and flyer editor (upgraded the same way, see below). It still loads Google Fonts from a CDN; that was already there.
- `bg-remover.html`: background removal that runs on the device.
- `guide.html` and `guide/img/*.png`: the user guide with screenshots. Update it when a feature is added.
- `js/mediapipe/`: self-hosted WASM and models.

## How `video.html` is built
The original app code is in the big main script. The upgrades were added as separate `<style>` and `<script>` blocks just before `</body>`, each with an id. Existing DOM is moved into the new layout, not rebuilt, so the old handlers and IDs still work. Top-level functions and globals (`P`, `TOTAL`, `select`, `seek`, `now`, `changed`, `renderInspector`, `recalcDur`, `RAMPS`, `el`, `fSelect`, `fSlider`, `fChips`, `plotColorField`, `renderOff`, `openGallery`) can be used from those blocks.

Upgrade blocks, in order:
- `vn-skin`, `vn-rail`: speed preset cards and the left tab rail (Media, Highlights, Format, Brand, Voice, Music, Effects, Plots, Text). The app turns the left groups into `details.acc`, so the rail selects both `.group` and `details.acc`.
- `vn-layout`, `vn-toolbar`, `vn-filmora`, `vn-right`: floating rounded panels, the top toolbar, dark theme by default, and the right panel tabs (Edit, Export, Project).
- `vn-menubar`: File, Edit, Tools, View and Help menus, the centred project title, and the teal Export button.
- `vn-railscroll`: the left tab rail scrolls by wheel, drag and the `»` button.
- `vn-layoutctl`, `vn-edgetabs`, `vn-viewtoggles`: drag-resize for the left, right and bottom panels, the layout button with presets, and show or hide for each panel. Saved keys: `reelstudio-video-th` (timeline height) and `reelstudio-video-layout`.
- `vn-polish`, `vn-fixes`: the scrub bar, icon-only timeline tools and layout fixes.
- `vn-search`: the search box (`Ctrl` or `⌘` + `K`), instant tooltips, and the Speed button on the timeline. `window.__vnGoSpeed` jumps to the speed section.
- `vn-embedded-bar`: a slim top bar when the editor runs inside the home page (`html.embedded`).
- `vn-speedfocus`: Speed ramp focus mode, a big curve editor that replaces the timeline. `window.__vnSpeedFocus` opens it and `__vnSpeedFocusClose` closes it.
- `vn-textfx`: Text effects studio and the "Styled text" overlay type (`type:"fx"`), drawn by `drawFxText`. It wraps `drawTextOverlay`, `openTexts` and `openGallery`. The preset list is `window.__vnTextFxPresets`.
- `vn-tllabels`: timeline track labels with a colour dot, on one line.
- `vn-insp`: the right Edit panel grouped into collapsible sections with jump chips (open or closed state saved under `reelstudio-insp-open`). It groups by `H2` headings for clips, and by marker text for the Plot highlight panel.

Other changes made inside the main script:
- `el()` now creates SVG elements correctly, which fixed the speed curve editor.
- `RAMPS` gained `flashin`, `flashout` and `pulse`. `speedPresetGrid` and `speedKeyframeEditor` (with a `big` option) build the speed UI.
- `commit()` and `restore()` in the history code flush a pending edit, so undo right after an edit works.
- `fitCanvas` allows a smaller preview.

## How `post.html` was upgraded
Two blocks sit before `</body>`: `pv-skin` (CSS) and `pv-js` (script). They are additive. Nothing was removed.
- Mint accent (`#5EDDBA`) replaces the yellow, in all themes. Dark is the default when no theme is saved. Hover, press and focus effects match the video editor (one shared `rs-hover` block at the end of each editor file; it uses `!important` to beat the old brown and yellow hover rules).
- Floating rounded cards for the left panel, preview and right panel (screens wider than 1180px only).
- Every panel `.group` became a collapsible section (`.group.isec`) with a line icon that follows the accent colour. State is saved under `reelstudio-post-ui`. A sticky row of jump chips sits at the top of each panel.
- Drag-resize for the left and right panels (CSS vars `--lw` and `--rw`; saved as `reelstudio-post--lw` and `reelstudio-post--rw`; double-click a handle to reset).
- Hide or show each panel with the toggle buttons in the preview header, the screen-edge tabs, or the Focus button (hides both). Saved under `reelstudio-post-layout`. The grid places the panels in explicit columns, so a hidden panel never shifts the preview.
- Header search (`Ctrl` or `⌘` + `K`) finds sections and buttons by their text. A mint Export button jumps to the Export section.
- The `isec` section icons are inline SVG with `currentColor`, so they follow the theme. The same icon set is used in the video editor's right panel.

## Speed ramp model
A ramp preset is a list of `[progress, speed]` points over one continuous clip. `speedMap` builds a cumulative table. `recalcDur` sets the clip length from the average speed. `ramp:"custom"` uses `customPts`; `_rampRev` is the cache key and `_lastRamp` is the seed preset.

## How to test
There is no test suite in the repo. The checks used so far ran in headless Chromium (Playwright's `chrome-headless-shell`), driven over the Chrome DevTools Protocol from a Node script:
1. Copy `video.html`, hiding the `#start` screen with a small style rule.
2. Make a test clip in the page with a canvas and `MediaRecorder` (webm). There is no ffmpeg `lavfi` source available.
3. Add it to `P.clips`, call `refresh()` and `select("clip", clip)`, then click through the UI and assert on the results.
4. Always syntax-check every inline script: run `new Function(code)` on each `<script>` body.
Test events dispatched on `document` can throw `e.target.closest is not a function`. That is a test artifact, not an app bug.

## Known gaps and ideas
- Not tested by hand: dragging speed keyframes with a real mouse, exporting a real MP4, photo, intro, outro and scene inspector panels after grouping.
- The left panel opens on the Captions section at startup because existing app code opens that accordion.
- The transition icon on the timeline can sit over a clip label (it was already like this).
- Ideas: tabs for photo and scene inspectors, a screenshot for the Text effects studio and the Right panel sections in the guide, Speed ramp presets saved by the user.

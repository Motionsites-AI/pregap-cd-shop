# PREGAP — Scroll-Scrubbed CD Shop Hero (exact recreation brief)

Build a single-page, scroll-driven landing + shop for an invented portable-CD label called **pregap**. The page opens on a misty forest still with a huge silver discman in the foreground and a giant mixed-type title "Pre / Gap". One scroll (or one click on "Press play") scrubs a cinematic film frame-by-frame: the camera pulls back, the girl in the meadow lifts the player toward the lens, and the scene lands on a blurred meadow where a real-time **3D holographic CD** spins on the left, with a curved ribbon of rotating text orbiting it, a **3D jewel case** bottom-centre and a full **shop panel** (album title, track list, artist, "Add to bag €38", transport controls with a progress bar) on the right. Every text change on the page — nav, copy, titles, track names, numbers — is done with a **pixel-dissolve type-in**: letters appear as coarse pixel blocks, then refine to fine pixels, then become crisp live text. Album titles dissolve in as large pixel cells sweeping left-to-right.

Everything happens inside a fixed **1600 × 900 design stage** that is scaled to fit the window (letterbox-free: the stage grows its logical width/height to cover the window and pins elements to edges with CSS variables). The mood is cold, foggy, desaturated green-grey, Y2K-meets-editorial.

---

## 1. Assets (use these exact URLs)

| Role | URL |
|---|---|
| Intro still (first frame, full-bleed, `object-fit:cover`, `object-position:60% 40%`), also `<link rel="preload" as="image" fetchpriority="high">` | `https://motionsites-ai.github.io/pregap-cd-shop/assets/intro.jpg` |
| Scroll-scrubbed film (16:9 mp4, 121 frames @ 24 fps, scrubbed by seeking) | `https://motionsites-ai.github.io/pregap-cd-shop/assets/film.mp4` |
| Shop end-state still (blurred meadow, `object-fit:cover`, `object-position:100% 40%`) | `https://motionsites-ai.github.io/pregap-cd-shop/assets/shop.jpg` |
| Ambient loop video for the shop end state (193 frames, plays muted+looped once the film reaches the end) | `https://motionsites-ai.github.io/pregap-cd-shop/assets/loop.mp4` |
| Album 1 cover "Glass Pearl" (1024² jpg; used as the disc label texture, the jewel-case insert, and the case back) | `https://motionsites-ai.github.io/pregap-cd-shop/assets/cover-glass-pearl.jpg` |
| Album 2 cover "Dense Cities" | `https://motionsites-ai.github.io/pregap-cd-shop/assets/cover-dense-cities.jpg` |
| three.js (ES module) | `https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.min.js` |
| Fallback font (only if Helvetica Neue is missing) | `https://fonts.googleapis.com/css2?family=Inter:wght@400;500&display=swap` |

Both mp4s are fetched as `ArrayBuffer` and turned into `blob:` object URLs before assigning to `<video>.src` (makes seeking instant and avoids range-request stalls). Cover images are fetched, turned into `ImageBitmap` with `{imageOrientation:'flipY', premultiplyAlpha:'none', colorSpaceConversion:'none'}` and wrapped in `THREE.Texture` (`flipY=false`, `anisotropy=8`), then pre-uploaded with `renderer.initTexture` one per frame to avoid a hitch.

Two tiny JSON sidecars drive the video (inline them as constants):

**Film map** (`fps 24`, `frames 121`) — a 49-point easing table mapping scroll progress (0..1, 48 equal segments, linear interpolation between points) to normalised film time:
`[0, .0207, .04, .0581, .075, .0911, .1066, .1217, .1365, .1514, .1664, .1816, .197, .2128, .2283, .2437, .259, .2742, .2886, .3021, .3147, .327, .3393, .3516, .3636, .3756, .3876, .4001, .4137, .4283, .4441, .4609, .4794, .4997, .5219, .5457, .5715, .5994, .6292, .6606, .6934, .7273, .7617, .7966, .832, .8688, .9078, .9508, 1]`
Target frame = `round(mapValue × (frames − 1))`; seek to `(frame + .5) / fps`. Only one seek in flight: on `seeked`, if the wanted frame changed, seek again.

**Loop alignment** — the ambient loop is registered on top of the film's last frame with a 2-D affine `fix = [1.01155, .00051, −.0006, 1.03408, .00396, −.0008]` (a, b, c, d, tx, ty; tx/ty are multiplied by the video's rendered width), `gain 1.045`, `frames 193`.

---

## 2. Typography

- Primary face: **"Helvetica Neue"**, weight 500, with `Inter` then `sans-serif` fallback. A boot script measures `'mmmmmlliiWWQ@'` at 72px in monospace vs `"Helvetica Neue", monospace`; if the widths match (Helvetica missing) it injects the Inter stylesheet (400/500) and exposes `window.INTER` as a promise (resolves on load/error or after 3 s). The app waits for `document.fonts.load('500 42px Inter')` and `'400 15px Inter'` before the first type-in.
- Stage base: `500 17px/1.18`, `letter-spacing −.02em`, `-webkit-font-smoothing: antialiased`, colour `#fff`.
- `.cap` (nav labels): 15px / 1.15, `letter-spacing −.015em`, `white-space: nowrap`.
- `.copy` (body paragraphs, track list, artist): 27px / 1.06, `letter-spacing −.04em`, margin 0. `.copy.in` = `text-indent: 3.6em`. `<sup>` track numbers: 11px, letter-spacing 0, line-height 0, `vertical-align: .72em`, margin `0 .5em 0 .25em`.
- `.play` ("Press play"): flex, gap 12px, 27px, `−.04em`, play triangle SVG 19 × 22 (`viewBox 0 0 26 30`, path `M0 0l26 15L0 30z`).
- **Display titles are SVG outlines, not a font.** Each word is a pre-built SVG (`fill=currentColor`, viewBox padded by 20 units) mixing three letter styles: a swash **copperplate-script capital** (long hairline flourishes), then lowercase letters chosen per word from three styles — a clean **grotesque sans**, a **chunky 8-bit pixel** face, and occasionally a **script lowercase**. Words used: `Pre` (script P · sans r · pixel e), `Gap` (script G · sans a · pixel p), `Glass` (script G · sans l · sans a · pixel s · sans s), `Pearl` (script P · pixel e · sans a · script r · sans l), `Dense` (script D · sans e · sans n · pixel s · script e), `Cities` (script C · sans i · sans t · sans i · pixel e · sans s). Each title's metrics are stored as `box = [x, minY, width, height]` in font units (≈1000-unit cap height; e.g. Pre `[0,−1112,1880,1126]`, Gap `[0,−1139,1806,1329]`). Every glyph is a separate `<path>` with absolute coordinates (the pixel effect re-draws them via `Path2D`).

---

## 3. Layout grid & stage scaling

- `#stage`: `position:fixed; left:0; top:0; width:1600px; height:900px; overflow:hidden; transform-origin:0 0`. On resize: `k = min(innerWidth/1600, innerHeight/900)`, logical `w = innerWidth/k`, `h = innerHeight/k`; set `width:w; height:h; transform:scale(k); --dx:(w−1600)px; --dy:(h−900)px`. Children are absolutely positioned; positions use `calc(Xpx + var(--dx)*ax)` / `calc(Ypx + var(--dy)*ay)` so right/bottom-anchored items slide with the extra space.
- 12-column grid: `col(n) = round(40 + n × 1540 / 12)` → col 0 = 40, col 6 = 810, col 7 = 938, col 8 = 1067, col 10 = 1323, col 11 = 1452.
- Body is tall: `body{height: calc(100vh × (1 + 1.9))}` (`--long: 1.9`), html `overflow: clip scroll` with hidden scrollbar, `overscroll-behavior:none`, background `#0d100e`. `history.scrollRestoration='manual'`, scroll to 0 on load.
- Golden-ratio title sizing: `FI = 1.618`, `KP = 900 × (1 − 1/FI) / 1126` (scale of "Pre"), `KG = KP / √FI` (scale of "Gap"). A title of scale k is placed at width `(box.w + 40) × k`, top offset `(box.minY − 20) × k`, left offset `−20 × k`.

---

## 4. Screen A — Intro (scroll 0)

Layer order: intro still → dark overlay → titles → nav → copy → play.

- Full-bleed intro still (asset 1).
- Overlay gradient (fades out by 12 % scroll):
  `linear-gradient(#0a141680, #0a141652 50px, #0a141600 170px)`, `radial-gradient(660px 400px at 260px calc(100% − 100px), #0c161a73, #0c161a40 50%, #0c161a00)`, `radial-gradient(640px 470px at calc(100% − 200px) 320px, #0c161a47, #0c161a30 50%, #0c161a00)`.
- **"Gap"** title, scale KG, right-aligned so its glyph box ends at x = 1560 (left = 1560 − 1806·KG), baseline at y = 74 + 1139·KG, anchored right (moves with --dx), `filter: blur(3px); opacity:.97` (applied on a wrapper layer so the pixel canvas inherits it).
- **"Pre"** title, scale KP, left x = 40, baseline y = 860, anchored bottom (moves with --dy). Sharp.
- Nav row at y = 34: "Discs" at col 6, "Shipping" at col 8 (x anchored proportionally: `ax = c/12`), "Bag 0" pinned `right:40px`. (On the intro the "pregap" wordmark at col 0 is removed.)
- Copy at (col 10, 444), width 250px, `.copy.in`: "Some CDs hide a song before track 01. You have to hold rewind to find it." (anchored ax 1, ay .5).
- "▶ Press play" at (col 10, 834), anchored right/bottom. Clicking it auto-scrolls to the end over 3200 ms (see §7). Its triangle fades out (`opacity 0`, .2s) once the intro leaves.
- On load the stage has class `boot` (titles/caps/copy/play `visibility:hidden`) until fonts + pixel module are ready, then everything types in: "Pre" title (cell 36, sweep 420 ms), "Gap" title (cell 28, sweep 420, delay 220), nav caps (delay 420 + i·60), copy (delay 520, speed 9 ms/char), "Press play" label (delay 860).
- Leaving (scroll > 5 % of a viewport) types everything out (titles dissolve to pixels and clear; text clears). Returning (< 3 %) types it back in with delays × .4.

---

## 5. The film (between screens)

- `<video class="film" muted playsinline preload=auto>` sized to cover the stage at 16:9: `k = max(w/16, h/9)`, `W = 16k`, `H = 9k`, `cut = [w − W, h − H, W, H]`.
- Smoothed scroll value `x` follows raw scroll `raw = scrollY / (scrollHeight − innerHeight)` with a critically-damped-ish spring integrated at 240 Hz substeps: `vx += ((raw − x)·60 − vx·15.5)·h; x += vx·h`. Snaps when `|raw−x| < 2e-4 && |vx| < 2e-3`.
- Draw each frame (p = x):
  - `e = smoothstep(.05, .95, p)`, `q = smoothstep(.65, .87, p)`.
  - Film transform: `translate(cut0·(.6 + .4e) − cut2·.01·q px, cut1·.4 − cut3·.01·q px) scale(1 + .02q)` (a slow pan from 60 % to 100 % of the horizontal overflow plus a 2 % push-in near the end).
  - Intro still opacity `1 − smoothstep(.008, .018, p)` (hidden at 0 → visibility hidden), overlay opacity `1 − smoothstep(0, .12, p)`.
  - Film frame from `brake((p − .02)/.98)` through the film map, where `brake(u)` with `SLOW = .6`: `s = 2/(1+SLOW)`; `u < SLOW ? s·u : 1 − s/(2(1−SLOW))·(1−u)²` (linear, then decelerating into the last frame).
- Gates (with hysteresis):
  - disc canvas shown when `x > .655 && raw > .655`, hidden when `raw < .6` (`.shop.cd` toggles the WebGL canvas opacity, .45 s, delay .1 s).
  - shop text enters when `x > .72 && raw > .72`, leaves when `raw < .67`.
  - end state when `x > .972`: shop gets `.end` (end still fades in .4 s), the ambient loop starts (reset to 0, play, then `.live` fades it in over .6 s), and after 900 ms the stage gets `.deep` which hides the film and the end still under the loop. Leaving end: remove `.live`, pause the loop after 600 ms.
- Loop video sits directly above the shop's end still, sized W × H, transformed `translate(cut0 − W·.01, cut1·.4 − H·.01) scale(1.02) matrix(a,b,c,d,tx·W,ty·W)` with the `fix` above. Paused when the tab is hidden. Skipped entirely under `prefers-reduced-motion`.

---

## 6. Screen B — Shop (end state)

Background: shop still (asset 3) + loop video. Nav row now at col 7 ("pregap" wordmark at col 0 — clicking it auto-scrolls back to top over 2000 ms; "Discs" col 7, "Shipping" col 9, all anchored right), "Bag N" pinned right:40.

### 6.1 Album title (top right)
`.name` layer (`inset:0; filter: blur(4px); opacity:.96; pointer-events:none`). The album's two title words are laid out right-aligned ending at x = 1560, y = 226 (anchored ax 1, ay .2), word gap 90 units, scale `k = min(.139, 858 / totalWidth)`; each word at `top = 226 + (box.minY − 20)·k`. Changes by pixel-title dissolve.

### 6.2 Track list
`.copy.in.list` at (col 7, 322), width 622px (ax 1, ay .4). Each song is `<span>Title<sup>01</sup></span>` joined with spaces. Hover a song → all other spans get `filter: blur(4px); opacity:.7` (`.5s cubic-bezier(.16,1,.3,1)`), and after 70 ms the transport "plays" it: track label types `"04 Pearl Diver"` (speed 9), time resets to `0:00`, progress bar animates `scaleX 0→1` over a 15 s clip (infinite), timer text updated every 200 ms as `m:ss`. Leaving the list rewinds the bar to 0 over 420 ms with `cubic-bezier(.23,1,.32,1)` and shows the song's full duration.

### 6.3 Artist + buy
- Artist `.copy` at (col 8, 671), width 420px.
- Button `.btn` at (col 8, 719), width `col11 − col8 − 20` = 365px, height 52px, padding 0 18px, radius 4px, background `#fff`, colour `#0a0b0b`, 19px, `−.03em`, flex space-between: left label "Add to bag", right price "€38". Hover inverts (`#0a0b0b` bg, white text, .25 s); active `scale(.97)` (.16 s `cubic-bezier(.23,1,.32,1)`). Click → the CD flies into the jewel case (§8.4), label types "Added", then "Add to bag" again; "Bag N" increments with a type-in.
- Invisible `.hot` button (aria-label "Next disc") over the jewel case at (col 7, 676), 108 × 95. Hover → case tilts toward the cursor (`hover(1)`), click → next disc.

### 6.4 Transport panel
`.panel` flex row at left col 7, bottom 34px, gap 18px, 15px, tabular numbers: `[Disc 1 of 2] [prev ⏮] [pause ⏸] [next ⏭] [01 Wet Asphalt] [bar 128×3px, track #ffffff59, fill #fff, transform-origin left] [3:24]` (the track label is CSS `order:1` so it sits after the bar; time span min-width 30px). Icons 24 × 24, `:active scale(.88)`. Prev/next call `go(±1)`; pause toggles disc auto-spin and swaps the icon between pause bars and a play triangle.
- Shop controls are hidden (`opacity 0`, .35 s) until `.shop.in`, then fade in with a .25–.4 s delay.

### 6.5 Data (invented albums)
1. **Glass Pearl** — artist "Velvet Static", €38. Ring text: "Released in 2009 by Night Bus / Twelve songs" centred at angle 2.5 rad, "47 minutes" at −.82 rad. Songs (sec): Wet Asphalt 204, Flashbulb 178, Cold Signal 263, Pearl Diver 341, Static Bloom 126, Low Orbit 238, Shutter Kiss 215, Night Bus 182, 2009 121, Glasshouse 251, Afterglow Tape 247, Rewind Me 254.
2. **Dense Cities** — artist "Lowlight Nine", €38. Ring: "Nine songs / 36 minutes / static memory909" at −2.02 rad, "2024" at 1.16 rad. Songs: Tower Block 262, ninthfloor 171, Fog Index 158, If You Stay 182, 404 windows 231, Birch Static 348, Dense Cities 194, Sodium Light 318, XIX 296.

On every album change (`onFlip`), stagger over rAFs: title dissolve → track list (delay 75) → artist (260) → price swap → "Disc i of 2" (340) → "01 <first song>" (400) → first song's duration (460), and the bar rewinds over 300 ms.

---

## 7. Auto-scroll ("Press play" / wordmark)

`ride(to, ms)`: animate `scrollTo` from current to `to × maxScroll` with easing `run(k) = k < .2 ? k²/.36 : (k − .1)/.9` (ease-in then linear) for forward rides and `1 − run(1 − k)` backwards. Any wheel / pointerdown / keydown / touchstart cancels it. Forward ride = 3200 ms, home ride = 2000 ms. If "Press play" is clicked before the app finished loading, the ride starts as soon as it's ready.

---

## 8. The 3D disc & jewel case (three.js r170)

### 8.1 Renderer & camera
WebGLRenderer (`alpha`, `antialias`, `outputColorSpace = LinearSRGBColorSpace`) on a canvas covering the stage (`pointer-events:none; z-index:2`), but rendered only up to the right edge of the jewel case + 64px (`setViewOffset` crop) for performance. Pixel ratio `min(2, max(.5, dpr × k))`. Perspective camera at distance D = 2600, fov `2·atan(H/2/D)` (so 1 world unit = 1 CSS px at z = 0), positioned so the disc centre is at stage (cx, cy) = (411 + dx·.3, 448 + dy·.5), disc radius r = 330. A circular hit area (2r) receives drag.

### 8.2 Disc geometry & shaders
- Disc = RingGeometry(r·.125 → r, 160 segments) front (HOLO shader) + back (LABEL shader, rotated π) + open cylinder edge (h = r·.02, `#dfe6ea`, opacity .9).
- Shared env function: vertical gradient grey-green `(.30,.35,.35)` → `(.56,.60,.63)` → near white `(.95,.97,1)` with a hot spot toward `(−.5,.45,.74)`.
- **HOLO** (data side): reflective base `env(reflect)·.74 + .12`; on the data band (r/R .385–.975) four lights add an anisotropic **diffraction rainbow**: tangent-aligned lobes `exp(−(T·H × 3.9)²)` tinted by a 4-order spectral function `spectrum(|R·H|·2.1 + r·.35)` (22 % desaturated) plus white specular streaks (`×2.3` and `×13` widths), and micro-grooves `.97 + .03·sin(r·620)`. Hub (r < .30) is semi-transparent with two rings at .29 and .135; clamp ring (.30–.385) is a bright mirror with a groove at .335. Tone-map `c/(1 + .16c)`, gamma .92.
- **LABEL** (printed side): album cover texture mapped by UV, lit by two tangent highlights, silver rim at r > .979, transparent hub with stacking rings for r < .2.

### 8.3 Spin, drag & rotating text ribbon
- Default auto-spin speed 1.15 rad/s, friction .9; wheel adds `delta × .0042`; drag adds `dx × .0085` rad and sets angular velocity from drag speed (clamped ±18). Release after an 80 ms pause stops the throw. Pointer position also parallax-tilts the disc (`x ±.22`, `y ±.16` rad, spring 14/7.2). Base tilt Euler `(.16 + ty, tx, −.1)`.
- **Ring text**: the album's ring strings are drawn character-by-character into a 64-px glyph atlas (8 columns, `500 42px "Helvetica Neue", Inter`, white) and rendered as instanced quads (17px glyphs) on a circle of radius r + 26 around the disc, each sentence centred at its angle and reading along the circumference (front + mirrored back copies). The ribbon **lags behind the disc like a chain**: 9 spring-linked control angles (first link lag .03 s, others `(.2 + .26·longest)/8` s, softness .8) smoothed with a cubic B-spline; the visual twist is `1.1·tanh(Δ/1.1)`; the ribbon flares outward with lag (`flare 70·l²`), spreads 90 px and fades as spin speed rises from 3.2 to 9 rad/s; glyphs dim when facing away (`dim [.12,.5]`), are hidden behind the disc's plane with a soft 14-px veil, and turn to face the camera by 1.6.
- Two disc "units" alternate so the outgoing and incoming discs can be on screen at once.

### 8.4 Switching discs & bagging
- `go(±1)`: target index changes; a spring (stiffness 24, damping .92) moves position p. Outgoing disc flies left and shrinks (`x −= (cx + 449)·w^1.15`, `y −= 190(1 − cos)`, scale `.8^w`, roll 1.15/unit), incoming comes from the lower right (`x += 290 sin`, drops by `H − cy + 238`, scale `.3^(w^1.25)`), plus `roll 4.6` rad of spin per step. Track list etc. re-type.
- **Jewel case** (bottom of column 7, 108px wide, aspect 2.36 : 2.08): black extruded rounded box with a spine and four ridges, dark tray, hub with 10 teeth, a hinged lid with the cover print, a translucent glass plate and glossy rim; the back shows the cover darkened. It rotates a full turn per disc step, tilts with hover (`−.32 + mx·.3` yaw, `−my·.5` pitch, 5 % grow), and always shows the current/nearest album's cover.
- **Add to bag**: case grows to `P.box`, lid opens (−.7π), the disc flies along a quadratic Bézier arc (up 400 px) into the tray while slerping to the case orientation and scaling down, lid closes with a bounce (`dip` spring 420/.34), the bag count increments, and the next disc slides in.
- Pause button toggles the base spin speed. Reduced-motion: no spin, instant switches, ribbon twist ×.4, no title dissolve.
- Render loop sleeps after 50 consecutive still frames and wakes on any input.

---

## 9. Pixel dissolve engine (every text change)

Uses the **CSS Custom Highlight API** (`::highlight(wait){color:transparent}`) to hide not-yet-revealed characters of the live DOM text while a canvas overlay draws the transition (disabled under reduced-motion or if `CSS.highlights` is unsupported).

**Text type-in** `type(el, change, {delay=0, speed=14, all=560})`:
- Measure every character's box with `Range.getBoundingClientRect` (in stage units), font from computed style.
- Render the old and new text into two low-res grids: `fine = max(2, round(fontPx/9))` px cells and `big = 2·fine` cells (fillText downscaled with smoothing off; big cells drawn twice at 50 % for weight).
- Overlay canvas (pointer-events none, z 3, DPR ≤ 2).
- Old letters (if any) break up in 320 ms: per letter `e = t − i/N·130 − rand·50`; fine cells while `e < 50`, then big cells fading to 30 % until `e = 120`.
- New letters: `step = min(speed, all/N)` ms per char, 150 ms hold, 110 ms gap after old text. For each char `e = u − i·step − rand·45`: big cells at 55 % alpha (< 35 ms) → big cells (< 65 ms) → fine cells → then the real DOM character is un-highlighted (revealed crisp). Done when all chars revealed and t > 320 ms.

**Title dissolve** `title(host, change, {delay, cell=24, sweep=430})`:
- Rasterise the SVG paths (via `Path2D`, honouring clip rects) at three resolutions: `cell`, `cell/2`, and native.
- Grid of `cell`-sized tiles with random offsets. Old title tiles (per tile `a = t − x/nx·110 − r·130`): half-res (< 30 ms) → coarse at 60 % (< 45) → coarse (< 90) → gone. New title tiles sweep left→right (`b = u − x/nx·sweep − r·170`): coarse 60 % (< 40 ms) → coarse (< 95) → half (< 185) → native, then the real SVG is shown. Gap after old = 120 ms.
- Intro uses cell 36 for "Pre" and 28 for "Gap"; shop titles use the default 24.

---

## 10. Interaction summary

1. Load → titles and copy pixel-type in over the foggy still.
2. Scroll (or "Press play") → film scrubs smoothly (spring-damped), text dissolves away, discman pulls back, girl raises the player.
3. ~65 % → holographic CD fades in on the left, spinning with its orbiting text ribbon.
4. ~72 % → shop UI types in: blurred album title, track list, artist, white "Add to bag €38" button, transport.
5. End → ambient loop video takes over the background.
6. Hover tracks → blur others, progress bar plays a 15 s preview loop. Drag/wheel the CD → throw spin, the text ribbon lags and flares. Hover the jewel case → it tilts; click → next disc with a sweeping fly-out/fly-in. Add to bag → disc flies into the case, lid snaps shut, bag counter increments.
7. Click "pregap" → ride back to the top.

Colours: background `#0d100e`; text `#fff`; button `#fff`/`#0a0b0b`; bar track `rgba(255,255,255,.35)`; overlays `#0a1416` / `#0c161a` at the alphas listed. No other UI colours — the palette comes from the photography.

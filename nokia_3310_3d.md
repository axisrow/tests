# Prompt: Interactive 3D Nokia 3310 with Pixel Screen, Snake, SMS & Ringtone Visualizer

## Task

Create a single-file HTML page featuring a realistic, interactive 3D model of a **Nokia 3310** mobile phone, sitting in front of the camera. The phone must be fully usable: its **monochrome pixel LCD** runs a tiny operating system with three working applications — the classic **Snake** game, a **multi-tap SMS composer**, and a **Nokia Tune ringtone player with a real-time spectrum visualizer**. Use **Three.js** (import from CDN) for all 3D rendering, and a procedurally drawn **2D Canvas texture** mapped onto the LCD plane for the pixel screen. Everything — geometry, materials, animations, lighting, controls, sound, application logic — must live in one self-sufficient `.html` file with **no external assets** (no image textures, no audio files, no fonts, no model files). The phone body, buttons, plastics, glass, and the LCD pixel grid must all be built procedurally.

---

## Scene Composition

### Background
- A clean, minimalist gradient backdrop (`#1a1f2e` → `#2d3548`) filling the entire viewport behind the phone. Optionally a faint vignette so the phone reads as the focal subject.
- A soft circular shadow / contact shadow under the phone on an implied flat surface — just enough to ground it.

### The Phone (subject)
- A single Nokia 3310 sitting roughly upright (slight back-tilt ~10°) in the centre of the scene, screen toward the camera.
- Default scale fills ~50–60% of the viewport vertically. Camera framed so the whole phone is visible with comfortable padding.

---

## Nokia 3310 — 3D Model

The phone must be a detailed **multi-part 3D model built from Three.js geometries**, NOT a flat sprite. Use rounded, chunky proportions reminiscent of the iconic 2000-era device. Approximate world-unit size: 5.0 (height) × 2.4 (width) × 0.9 (depth).

### Body Shell — Required Parts

| Part | Geometry approach | Details |
|---|---|---|
| **Front shell** | Rounded `BoxGeometry` (or `ExtrudeGeometry` with rounded-rectangle profile) covering the front face | Matte plastic, default colour **Nokia Dark Blue** `#1f3a5f`. Slight bevel on all four edges. |
| **Back shell** | Same rounded-box approach for the rear | Same dark blue, with a faint inset rectangle suggesting a removable battery cover. |
| **Side rim / parting line** | A slightly darker band (`#15294a`) where front meets back | Subtle but visible all the way around. |
| **Screen recess** | An inset rectangular cavity in the upper third of the front shell (≈ 60% of the body width, 30% of the body height), recessed by ~0.04 units | The LCD plane sits inside this recess. A thin black bezel (`#0a0a0a`) frames it. |
| **LCD glass** | A thin `PlaneGeometry` with `MeshPhysicalMaterial` (slight transmission, low roughness) sitting just in front of the pixel-canvas plane | Adds a subtle reflective sheen so it reads as glass over the LCD. |
| **Earpiece grille** | A row of 5–7 tiny extruded slots (or a small darker oval recess) at the very top centre of the front face | Matte black, recessed. |
| **Speaker / mic slot** | Small dark slot at the bottom centre of the front shell | Optional but adds realism. |

> **Note on antenna**: Skip the external pull-out antenna. Keep the silhouette clean per the minimalist scene direction.

### Keypad — Required Parts

All keys must be **separate 3D meshes** that visibly depress (move ~0.04 units into the body) for ~120 ms when activated.

| Key | Geometry / position | Behaviour |
|---|---|---|
| **5-way Navigation key** | Cross / plus-shaped key directly below the screen — built from one central rounded square plus 4 directional arrow caps (Up, Down, Left, Right) merged into a "navi-key" cluster. Centre acts as **Select / OK / Menu**. | Up/Down navigate menus & SMS cursor; Left/Right also used for Snake turning and SMS cursor; Centre confirms. Each arm depresses independently. |
| **Green Call key** | Rounded-rectangle key, lower-left flank of the nav cluster. Top face material **bright green** `#2ecc40`. A small white phone-handset glyph extruded or painted on top. | Acts as **"Soft Left / Confirm"** in apps (e.g. "Send" in SMS, "Start" on idle, "OK" in menus). |
| **Red End key** | Mirror of the green key, lower-right flank. Top face **bright red** `#e74c3c`. White hang-up glyph on top. | Acts as **"Back / Cancel / Power"** — exits the current app back to the main menu / idle screen. |
| **Numeric keys 1–9, *, 0, #** | Twelve slightly convex rounded-rectangle keys arranged in a 4-row × 3-column grid below the soft keys. The rows form a **subtle concave arc** (each row slightly higher at the edges than in the centre) to match the distinctive 3310 keypad ergonomics. Each key has the digit on top in white, with the multi-tap letters in smaller text below it (e.g. `2 abc`, `3 def`, … `9 wxyz`, `0 ␣`, `*`, `#`). | Cause T9-style input in SMS app; control digits in Snake (e.g. `5` to pause); play DTMF-like blip on press for tactile feel. |

### Materials & Finish
- Plastic surfaces: `MeshStandardMaterial` with `roughness: 0.55`, `metalness: 0.05`. Dark navy-blue body with slightly lighter key caps.
- LCD glass: `MeshPhysicalMaterial`, `transmission: 0.05`, `roughness: 0.08`, `clearcoat: 0.6`, very subtle tint.
- Tiny silver "NOKIA" wordmark above the screen and "3310" below the keypad — built either as extruded `TextGeometry` (using a procedural built-in font path is fine if the bundle stays small) **or** simply painted into a tiny canvas texture applied to a small plane. Wordmark must be legible but understated.

---

## The Pixel Screen (LCD)

The screen is the heart of the experience. It is a **2D Canvas (`<canvas>` in memory) of exactly 84 × 48 logical pixels**, drawn each frame with `ctx.imageSmoothingEnabled = false`, then bound as a `CanvasTexture` to the LCD plane in 3D. Use `texture.magFilter = THREE.NearestFilter` and `minFilter = THREE.NearestFilter` so individual pixels stay crisp.

### Colours & Look
- **Background colour** (LCD substrate): muted olive-yellow-green `#9bb53c` / `#a8c139` (the classic "dead-pixel green" of monochrome STN LCDs). Slight noise / inhomogeneity is welcome but optional.
- **Foreground (pixel ON) colour**: very dark grey-black `#1a1a14`.
- Render each "lit" pixel as a filled square with a **~10% gap** on each side (so a thin grid of substrate shows between pixels — this sells the LCD aesthetic).
- The 84×48 canvas should be **upscaled** onto a screen plane that occupies the inset bezel (e.g. drawn at ~336×192 device pixels then displayed). Use crisp nearest-neighbour scaling.

### Procedural Bitmap Font
- Implement a **3×5 or 5×7 monospace pixel font** for digits 0–9 and uppercase A–Z (lowercase optional). Define each glyph as a small array of bit rows in code. No external font files.
- Provide helper functions: `drawText(x, y, str)`, `drawPixel(x, y)`, `drawRect(x, y, w, h, fill)`, `clearScreen()`.
- A single dotted/striped "header bar" (1px tall) at row 0 may be used to render the status bar (signal bars left, battery right) on idle/menu screens.

---

## Phone OS — Screens & Navigation

### Idle / Home Screen
- Top status bar: 3–5 vertical "signal" bars on the left, a tiny battery icon on the right, both drawn pixel-by-pixel.
- Centre: large "NOKIA" wordmark and a small digital clock that ticks with `Date.now()`.
- Bottom soft-key labels: **"Menu"** above the green key, **""** above the red key (empty / decorative on idle).

### Main Menu
- Triggered by pressing **Green key (Menu)** or **Centre Nav (Select)** from idle.
- A vertical list with three items, one selected (inverted: black background, green-yellow text):
  1. `Snake II`
  2. `Messages`
  3. `Ringtone`
- Up / Down nav arrows move the highlight; Centre / Green confirms; Red returns to idle.
- A small triangular cursor or solid bar indicates the active item.

### App: Snake (Snake II)
- 84×48 canvas → use a **15 × 15 cell** play area (cell size: 4 pixels with 1-pixel gutter, leaving room for a top score bar). Score bar shows current score (e.g. `SCORE 042`).
- Snake starts **4 cells long** in the centre, moving right.
- A single food pixel (cell) appears at a random empty cell. Eating it grows the snake by 1 and increments score.
- **Walls kill** (no wrap-around) — collision with edge or with self ends the game with a centred `GAME OVER` blink and final score; pressing any key returns to idle/menu.
- Movement speed: ~6 cells/sec base, gently increasing every 5 fruits.
- Controls: Nav Up/Down/Left/Right (or arrow keys on physical keyboard) to turn; cannot reverse 180°. `5` or Centre Nav pauses.
- A short pixel-bleep on each fruit (Web Audio sine 880 Hz, 60 ms) and a descending three-tone fanfare on game over.

### App: Messages (SMS Composer)
- Header line: `New message`. Below it, a multi-line text area showing the composed body (word-wrap at 14 chars/line, ~4 visible lines).
- A small character counter top-right: `12/160`.
- **Multi-tap input** on numeric keys (ITU-T E.161 layout):
  - `1` → punctuation cycle: `. , ? ! 1`
  - `2` → `A B C 2`
  - `3` → `D E F 3`
  - `4` → `G H I 4`
  - `5` → `J K L 5`
  - `6` → `M N O 6`
  - `7` → `P Q R S 7`
  - `8` → `T U V 8`
  - `9` → `W X Y Z 9`
  - `0` → space (and `0` after multi-tap)
- Pressing the same key within **1.0 s** cycles to the next letter; after 1.0 s of inactivity the current letter is committed and the cursor advances. A blinking underscore cursor at the insertion point shows the pending letter.
- **`*`** toggles case (`Abc` → `ABC` → `abc`); show the current mode in a tiny corner indicator.
- **`#`** toggles 123 numeric mode.
- **`C`** (use the **Red key** as backspace **only when there is text**; otherwise Red exits to menu) deletes the last committed character. Long-press (≥500 ms) clears all text.
- **Green key** = "Send": shows a brief `Message sent!` splash with a tiny envelope animation, then returns to idle.

### App: Ringtone Visualizer
- Title row: `Nokia Tune`.
- Pressing **Green key** plays the classic **Nokia Tune (Gran Vals, Francisco Tárrega, 1902)**, synthesised via Web Audio API — no audio files. Use a square or triangle oscillator (more authentic to a monophonic Nokia ringer) routed through a short ADSR envelope per note.
- Note sequence (canonical 13-note melody, in scientific pitch notation, durations in 16ths at ~144 BPM):
  ```
  E5(1/8) D5(1/8) F#4(1/4) G#4(1/4)
  C#5(1/8) B4(1/8) D4(1/4)  E4(1/4)
  B4(1/8) A4(1/8) C#4(1/4) E4(1/4)
  A4(1/2)
  ```
  (If the assistant prefers a slightly different transcription that is widely attested, that is acceptable — the goal is recognisability.)
- Connect the oscillator output through an `AnalyserNode` (FFT size 64–128). Each animation frame, read the frequency-domain data and draw a **pixel-art bar equalizer** across the lower half of the LCD: ~16 vertical bars, each filled to a height proportional to its bin's amplitude, snapped to the 84×48 pixel grid (every bar is 4 px wide with 1 px gap).
- Above the bars: the title `Nokia Tune`, current note name, and a small play/stop icon. Below: a soft-key hint `Stop` over the green key while playing, `Play` while stopped.
- Red key returns to menu (and stops audio).
- After the melody finishes, automatically loop after a 1.5 s pause, OR stop and wait — pick one and stay consistent.

### Sound Considerations
- **All audio is generated via Web Audio API** (oscillators + gain envelopes). No `<audio>` files, no buffers loaded from URLs.
- Initialise the `AudioContext` lazily on first user interaction (any keypress / click) to comply with browser autoplay policies.
- Master gain ≤ 0.15 so the demo isn't startling.
- Add a tiny **DTMF-style blip** (50 ms sine, 600–1200 Hz randomised) on every keypad press for tactile feedback.

---

## Controls (User → Phone)

Provide **dual input — clickable 3D keys AND keyboard shortcuts** that mirror them:

| Action | 3D button | Keyboard |
|---|---|---|
| Nav Up / Down / Left / Right | Click respective arm of the nav-cluster | Arrow keys |
| Select / Centre | Click centre of nav | `Enter` or `Space` |
| Green / Soft-Left / Send | Click green key | `Q` |
| Red / Back / Power | Click red key | `Escape` or `W` |
| Digits `0`–`9`, `*`, `#` | Click the corresponding 3D key | `0`–`9`, `*` (or `[`), `#` (or `]`) |

Every input — whether mouse or keyboard — must:
1. Visually depress the corresponding 3D key for ~120 ms.
2. Play the keypress blip.
3. Trigger the same logical action.

**Picking**: use Three.js `Raycaster` against the keypad meshes for click detection. Make sure clicks pass through the LCD glass plane onto the keys (i.e. don't make the LCD a click target).

---

## Camera & Controls

- Use `OrbitControls` from Three.js addons (CDN: `three/addons/controls/OrbitControls.js`).
- **Default camera position**: roughly `(0, 0.4, 7)` looking at the centre of the phone, slight 3/4 angle so the screen and keys are clearly readable but the depth of the body is visible.
- The user can:
  - **Rotate** (left-click drag) — orbit the phone
  - **Zoom** (scroll wheel) — get close on the keys/screen or pull back
  - **Pan** (right-click drag) — slight reframing
- Constrain `minDistance` / `maxDistance` (e.g. 4 / 12) and **`maxPolarAngle ≈ 1.6 rad`** so users can't flip the scene upside down.
- The orbit target is the centre of the phone.
- Importantly: **OrbitControls' damping must not consume click events on the keys.** Use `controls.enableDamping = true` plus a per-frame raycast that fires only on `pointerdown`/`pointerup` over the canvas with no drag in between.

---

## Lighting

- **Ambient light**: soft white (`#ffffff`, intensity 0.35) for overall fill so the dark blue body never goes pitch black.
- **Key directional light** (top-front-right): warm white (`#fff4e0`, intensity 1.0), casting soft shadows onto the implied ground plane below the phone.
- **Fill directional light** (top-back-left): cool blue (`#aac4ff`, intensity 0.4), no shadow — gives the dark plastic a subtle rim.
- **Tiny screen-emit "glow"**: an unlit additive plane just in front of the LCD with very low opacity, faintly illuminating the bezel — sells the idea that the screen emits light. Alternatively, a soft point light at the LCD position with intensity 0.15 and short range.
- A simple `ContactShadows`-style dark elliptical decal under the phone (or a real `PlaneGeometry` ground receiving shadow from the directional light) provides grounding.

---

## Animation & Performance

- Use `requestAnimationFrame` for the main render loop, target 60 fps.
- Per-frame work:
  - Update OrbitControls
  - Step Snake game (gated by its own internal timer at game speed, NOT at 60 fps)
  - Update SMS multi-tap timeout / blinking cursor
  - Update Ringtone analyser → repaint EQ bars on the LCD canvas
  - Repaint LCD canvas only when its content changed (dirty-flag) OR every frame for the Ringtone screen
  - Mark the `CanvasTexture` as `needsUpdate = true` when redrawn
  - Update key-depress animations (lerp keys back to rest)
- `renderer.setPixelRatio(window.devicePixelRatio)`, handle `resize` events.
- `renderer.shadowMap.enabled = true`, `PCFSoftShadowMap`.
- `toneMapping: THREE.ACESFilmicToneMapping`, `toneMappingExposure: 1.1`.

---

## Technical Requirements

- **One single `.html` file**, no external assets except CDN imports of Three.js & OrbitControls.
- ES module imports, e.g. `import * as THREE from 'https://unpkg.com/three@0.160.0/build/three.module.js'` and `import { OrbitControls } from 'https://unpkg.com/three@0.160.0/examples/jsm/controls/OrbitControls.js'`. All code in `<script type="module">`.
- Responsive: `width: 100vw; height: 100vh; margin: 0; overflow: hidden`. Resize handler updates renderer + camera aspect.
- No console errors, no missing fonts, no missing audio buffers, no blocked autoplay errors after first interaction, no broken imports.
- Code organised as small clear sections/functions: `buildPhoneBody()`, `buildKeypad()`, `createLCDCanvas()`, `drawIdleScreen()`, `drawMenuScreen()`, `runSnake()`, `runSMS()`, `runRingtone()`, `playNote()`, `handleKey()`, etc.
- A small unobtrusive caption in the bottom-left of the page (HTML, not LCD): `Click the keys or use ← ↑ → ↓ Enter Esc 0–9` — discoverable without cluttering.

---

## Quality Bar

The final result should look and feel like a **polished interactive product demo** — instantly recognisable as a Nokia 3310: the chunky dark-blue plastic, the recessed olive-green LCD, the wave-shaped keypad, the green/red call keys. Up close, the LCD's individual pixels must be clearly visible as little squares with substrate showing between them — that's the soul of the look.

The phone should not just be sculpture: every key must press, every app must work end-to-end, Snake should be playable to a real game-over, SMS should produce an actual readable message via multi-tap, and the Nokia Tune should play with a live spectrum visualisation that obviously responds to the music. The vibe is **nostalgic, tactile, alive**. The whole thing should be screenshottable in one frame and shareable.

---

## Verification

Open the resulting HTML in a modern browser (Chrome / Firefox / Safari). Verify in order:

1. **Loads with no console errors** — no 404s, no module-resolution failures, no missing-font warnings.
2. **3D phone is visible**, roughly centred, with clearly identifiable Nokia 3310 silhouette: dark blue rounded body, recessed LCD with olive substrate, nav-key, green/red call keys, 12-key numeric pad with letters labelled.
3. **OrbitControls work** — drag rotates the phone, scroll zooms within limits, the phone never flips upside down.
4. **Idle screen** shows the "NOKIA" wordmark, signal+battery in the status bar, and a ticking clock. Pixels are visibly square with grid spacing.
5. **Pressing Green** (or `Q`) opens the menu, Up/Down (arrows or nav arms) moves the highlight, Centre (Enter) enters Snake, Messages, or Ringtone.
6. **Snake** is playable to a game-over: snake grows on fruit, dies on wall hit, score increments, and a simple bleep plays on each fruit. Red key (Esc) exits to menu.
7. **Messages**: pressing `2` `2` `2` produces `C`; waiting 1 s commits; pressing `0` inserts a space; `*` toggles case; Red key (with text) backspaces, Red key (no text) exits; Green sends and shows a confirmation.
8. **Ringtone**: pressing Green plays the Nokia Tune via Web Audio (oscillators only — verify no network audio request in DevTools). The pixel-bar equalizer in the lower half of the LCD visibly reacts to the melody.
9. **Mouse vs keyboard parity**: clicking a 3D key produces the same depress animation, blip, and effect as pressing its keyboard shortcut.
10. **Performance**: comfortably 60 fps on a modern laptop. Window-resize keeps everything sharp without distortion.

If any of the above fails, fix before declaring done.

---

## Critical Files / Constants Reference

- Three.js & OrbitControls CDN: `https://unpkg.com/three@0.160.0/build/three.module.js` and `https://unpkg.com/three@0.160.0/examples/jsm/controls/OrbitControls.js`
- LCD logical resolution: `84 × 48`
- Snake grid: `15 × 15`, start length `4`, walls kill, no wrap
- Multi-tap timeout: `1000 ms`
- Nokia body colour: `#1f3a5f` (Dark Blue)
- LCD substrate: `#9bb53c`
- LCD pixel ON: `#1a1a14`
- Pixel font: 3×5 or 5×7 monospace, hand-defined per glyph in code
- Web Audio: lazy-init on first interaction, master gain ≤ `0.15`

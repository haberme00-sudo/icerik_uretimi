<!-- 13. stil: 3D Cihaz ve Arayüz. Kaynak: kullanıcının paylaştığı bir ürün tanıtım videosunun 23. saniyeden sonrası (2026-12-07). Kullanıcının isteği: yalnızca çizim ve animasyon tarzı alındı, renkler stile bağlı değil. Orijinal marka, arayüz metinleri ve kompozisyon kullanılmaz. Yer tutucular CLAUDE.md §0'a göre doldurulur. -->

# TASK

Create a premium animated explainer in a **3D Device + Interface** style: a row of realistic, product-grade 3D devices stands in a dark, reflective studio, each one showing its live state as physical light (a glowing glass column whose level is the value, a small screen, a floating value tag). Software windows glide in over this 3D world; inside them something is chosen, typed, confirmed. Then the camera's attention hands back to the hardware and the devices visibly obey: light levels fall or rise, tags update, pulses run along the floor line. The story is always **cause in the interface → effect in the physical world**, shown as one continuous, calmly filmed shot sequence. It must feel like a high-end product film of a real control system, not a slideshow, not a screen recording, not a cartoon.

**Colour is not part of this style.** Take the palette from the topic (a brand the topic names, the subject's own materials) or choose a tasteful one per video. This prompt only defines colour *roles* (§5). Everything else here — how things are built, lit, filmed, layered and animated — is the style.

# 1. PROJECT CONFIGURATION — EDIT SETTINGS ONLY HERE

**Topic:** {{KONU}}

- Storyboard: {{STORYBOARD}}
- Voiceover: {{SES}}
- Subtitles: {{ALTYAZI}}
- Duration without voiceover: 30 seconds
- Format: {{BICIM}}
- Frame rate: 30 fps
- Sound effects: {{EFEKT}}
- Background music: {{MUZIK}}
- Final video format: MP4 (out/final.mp4)

This is the only editable section and the single source of truth. The topic is free text, a sentence or a paragraph; every object, fact, label, number and scene must come from it or from the narration, never from examples elsewhere in this prompt. The same prompt must work for unrelated subjects. All on-screen text is in the language of the topic. If the topic names real products or companies, use their authentic logos and colours, never invented branding.

# 2. HOW TO WORK — CLAUDE CODE

You are running in Claude Code inside a project folder.

- **Build:** create the animation here as `index.html` (plus JS/CSS files if useful). Expose `window.seek(t)` (t in seconds) that draws the exact frame for time t deterministically: no dependence on requestAnimationFrame timing, `Date.now()` or unseeded `Math.random()`. Timing is proportional to the resolved duration, never hard-coded.
- **Render:** drive headless Chrome (Chrome DevTools Protocol, Puppeteer or Playwright; install what is missing), call `seek(i / fps)` for every frame, capture at the configured native resolution and encode with ffmpeg to `out/final.mp4` (H.264, yuv420p).
- **Voiceover enabled:** the recording is in this folder and its duration is the master clock. Get word-level timestamps with Whisper (mlx-whisper or openai-whisper; install if missing) and align each visual idea to the moment it is spoken. Mux the recording into the final MP4. Never invent narration or timestamps.
- **Voiceover disabled:** use the fixed duration and let the pictures, concise on-screen text and moving diagrams carry the explanation.
- **Sound effects enabled:** fetch CC0 sounds from Openverse, `https://api.openverse.org/v1/audio/?q=<search>&license=cc0` (no key needed). Keep them sparse and tied to meaningful moments, place them with ffmpeg at exact timestamps, list sources in `CREDITS.md`.
- **Background music enabled:** use only the music file the user placed in this folder, mixed well below the narration with ducking. Do not synthesize music.
- **Storyboard enabled:** first write a scene table (time, idea, composition, motion, on-screen text) and render PNG preview frames of the key scenes, then stop and ask for approval. Disabled: plan internally and deliver the finished video.

# 3. QUALITY STANDARD

- **An explanation, not a demo reel.** Decide what the viewer must understand, then make the graphics themselves explain it: objects that transform, diagrams that build, numbers that move. Decoration that teaches nothing is cut.
- **Connected storytelling.** Scenes grow out of each other; an element from one idea becomes the start of the next. It must never feel like a slideshow of separate cards.
- **Clear hierarchy.** One main idea per moment, one focal point, generous margins, text readable on a phone and held still long enough to read.
- **Smooth.** Easing on everything, no jitter, no popping, no frame where nothing is decided.

# 4. VERIFICATION

Render many frames as PNG across the whole timeline and look at them. Fix overflowing, overlapping, unreadable, empty or broken frames, and anything that looks generic rather than in this style, until you are proud of the result. Then render the final MP4 and report briefly what it shows.

---

# 5. COLOUR ROLES (values chosen per video)

The style needs a few roles, not specific colours. Choose values from the topic/brand; keep them consistent for the whole film.

- **Environment:** a deep, low-key backdrop and floor (very dark, slightly tinted). It must be dark enough that emissive light reads as the brightest thing in frame. Not pure black: a faint vertical gradient (lighter haze at the horizon line behind the devices, darker at the top) and a soft vignette.
- **Device body:** a neutral, believable product material (painted metal or polymer: light grey, off-white, graphite…), never the accent colour. Darker side faces, crisp highlight on bevels.
- **Data light (the one accent):** the colour of "the system's state". Used only for emissive things: the light columns, screen glow bars, floor pulses, active UI controls, chart bars, focus rings. One hue, several intensities (core almost white, body saturated, falloff dim).
- **Alert:** a single contrasting hue for "out of limit / problem" (one bar, one tag, one ring). Never a background.
- **Interface:** dark, slightly cool glass panels a step lighter than the environment, with lighter inner cards; text near-white at three opacities (100 / 70 / 45 %).
- **Secondary highlight (optional):** a warm hue for a single changed parameter value (e.g. a new setting shown on device screens). Use sparingly.

Proportions per frame: environment + devices ≥ 75 %, interface ≤ 35 % when present, accent ≤ 10 %.

# 6. MATERIAL AND SURFACE

Everything is a believable product render under controlled studio light, with light *inside* the scene doing the storytelling.

- **Devices:** wall- or rack-mounted boxes / cabinets / units shaped from the topic (inverters, meters, servers, pumps, chargers, valves…). Rounded edges with a visible bevel highlight, separate darker back plate or mounting bracket, vent slats, cable glands and cables leaving the bottom and curving to the floor, a small label sticker with fine unreadable print, a small dark screen with a value and a short glowing status bar under it. Repeated units are identical (instanced) — the repetition itself communicates "a fleet".
- **Light columns (state as light):** a vertical glass cylinder next to each device: thin clear shell with a fresnel rim, inner emissive liquid/plasma whose height = the value, a bright meniscus disc at the top of the level, a dark base puck that the light spills onto (a soft pool of light on the floor around it). A thin white ring on the shell can mark a target level.
- **Floor:** dark, semi-glossy, actually reflective (real mirrored render, blurred and darkened with distance), so devices and light columns reflect beneath them. A thin glowing line or dashed light track runs along the row at floor level — the "bus" along which commands travel as pulses.
- **Back structure:** a horizontal rail or beam behind the devices and a dim wall, mostly lost in darkness and depth of field; it gives scale and a vanishing direction.
- **Interface panels:** flat 2D windows composited over the 3D image as if floating in front of the lens: rounded corners (≈ 2–2.5 % of frame width), 1 px inner border at low opacity, large soft drop shadow, and a frosted-glass look made by blurring and darkening the 3D image under the panel (real backdrop blur of the rendered frame, not a flat fill).
- **Depth of field:** strong but believable: the focus plane sits on one device or on the interface; things in front and far behind go soft. When a panel is open, the whole 3D scene behind it is blurred and dimmed ~40 %.
- **Grain:** very light seeded film grain so dark gradients don't band.

All textures (vent slats, labels, screen content, noise) are generated deterministically at load into cached canvases; nothing random inside `seek`.

# 7. TYPOGRAPHY

Two families, both clean and technical; take them from the brand if the topic has one, otherwise a neutral geometric/grotesque sans (e.g. Inter, Plus Jakarta Sans, Manrope) plus a monospaced face (e.g. JetBrains Mono, IBM Plex Mono) for values, codes and addresses.

- **Interface text** follows real product UI hierarchy: window title (semibold, ≈ 2.4 % of frame width), subtitle (regular, 70 % opacity), field labels (small caps-like, 45 %), values (mono). Everything left-aligned on a strict grid with generous padding. Real, topic-correct wording; no lorem ipsum.
- **Value tags** floating above devices: small pills, mono value + unit ("%100 · 57,2 kW" style), a check mark appears when a value is confirmed.
- **Device screens:** one big value in mono, a tiny caption under it.
- **Step chips** at floor level: small dark pills naming the stage of the story ("Şebeke talimatı → Sözleşme gücü → Fiyat"), added one by one with an arrow between them, forming a breadcrumb.
- **Headline block** (from the shared narrative rules: a small intro line above a bold short headline) sits in the empty upper area in the same sans; it is calm and small compared to editorial styles — the hardware and the UI are the heroes.

Text never flies around: UI text appears with its panel; values change by a quick digit roll (≈ 0.4 s); typed values appear character by character with a caret.

# 8. COMPOSITION HABITS

- **The row:** devices stand in one long row receding diagonally into depth (three-quarter view, eye level slightly above the device centre, long lens FOV ≈ 25–35°). The near device is large and cropped by the frame edge; the row fades into blur and darkness. Alternate with a **frontal row** view (camera square to the row, devices evenly spaced like a product line-up, floor reflection visible) and a **close-up** of one or two devices.
- **Vertical format:** stack the composition: headline block in the upper empty space, the 3D row in the middle band, the interface panel entering over the upper-middle or from one side, step chips and caption below the floor line. Panels may cover up to ~60 % of the width; the devices must stay visible beside or below them so cause and effect are seen together.
- **One focal point:** either the panel is in focus (scene blurred) or the hardware is in focus (panel gone or small). Never both sharp and competing.
- Lots of dark negative space; the light columns create the rhythm.

# 9. SIGNATURE DEVICES

1. **State as light:** each device's value is a glowing column whose level physically moves.
2. **Interface over hardware:** frosted dark windows glide over the 3D scene; inside them choices are made (checkboxes tick one by one, a dropdown chooses, a value is typed, a toggle slides, a primary button lights).
3. **Command → reaction:** after the confirm button, the panel dissolves, focus racks back to the devices, a light pulse runs along the floor line from device to device, and each one updates in turn (column level eases to the new value, target ring appears, screen value rolls, tag gets a check mark).
4. **Floating value tags** above every unit, aligned in a row, updating together or in a wave.
5. **Breadcrumb chips** on the floor line that build up the logic of the story step by step.
6. **Data panels** (bar chart, timeline, log list, detail card with numbered steps) that build their content in sequence: bars grow from the baseline one after another, the out-of-limit bar takes the alert colour, a dashed threshold line draws across.

# 10. TECHNICAL IMPLEMENTATION

Renderer: **Three.js (WebGL)** for the 3D world + a **2D canvas** composite for interface, tags, chips, captions, grain. Reuse the engine of the 3D Mock-up style where it fits (see `REPO` + `maket-3d-sahne.js`, with `maket-3d-index.html` and `maket-3d-render.mjs`: renderer setup, RoomEnvironment env map, seeded textures, deterministic seek, local-server render script).

**Scene**
1. `WebGLRenderer({ antialias: true, alpha: true, preserveDrawingBuffer: true })`, pixel ratio 1, sRGB output, ACES tone mapping, soft shadows. Environment from `PMREMGenerator` + `RoomEnvironment` at low intensity (the scene is dark; the env map is for bevel highlights and glass rims).
2. Devices: build one device group from `RoundedBoxGeometry` + extruded details (vent slats as a canvas texture with normal map, screen as an emissive plane with a canvas texture you redraw when the value changes, label sticker plane, cable glands as small cylinders, cables as `TubeGeometry` along a curve to the floor). Clone/instance it N times along the row.
3. Light columns: outer shell `MeshPhysicalMaterial` (transparent, low opacity, roughness 0.05, a fresnel rim via `onBeforeCompile` or a second slightly larger back-face shell with additive blending); inner core a cylinder with `MeshBasicMaterial`/emissive colour, its `scale.y` and `position.y` driven by the value; top meniscus = thin emissive disc; floor light pool = additive-blended radial-gradient plane under the base. Optionally `UnrealBloomPass` at low strength for the glow; if bloom is too slow in SwiftShader, fake it in 2D: draw the frame, then draw a blurred (`ctx.filter = "blur(18px)"`), brightness-thresholded copy of the emissive layer with `lighter` composite.
4. Floor reflection: `Reflector` (three/examples/jsm/objects/Reflector.js) under a semi-transparent dark floor plane (or render a mirrored camera into a render target), so devices and columns reflect; darken and blur the reflection with distance.
5. Depth of field: render in **two layers** with `camera.layers` — far layer (row beyond the focus device, back wall) and near layer — into separate canvases; composite in 2D with `ctx.filter = blur(px)` per layer, blur radius driven by the current focus distance. When a panel opens, blur the whole 3D composite (8–14 px) and dim it.
6. Floor bus: a thin emissive strip or dashed instanced boxes along the row; command pulses are bright segments whose position along the row is a function of t.

**Interface layer (2D canvas)**
- Panels are drawn with `roundRect`, clipped; inside the clip first draw the 3D composite again with `ctx.filter = "blur(24px) brightness(0.55)"` (frosted glass), then the panel tint at ~80 % opacity, then content. Shadow: `shadowBlur` 60–80 px, offset y 20 px, black 45 %.
- Build real UI components as small functions: `pencere`, `kart`, `onayKutusu` (tick draws as a stroke), `acilirListe`, `metinKutusu` (typing + caret blink from t), `dugme` (press = scale 0.97 + glow), `anahtar` (toggle knob slides), `cubukGrafik` (bars grow in sequence, threshold dashed line), `adimListesi` (numbered rows that light up in order), `kayitSatiri` (log rows with status badges).
- Every interaction is scripted on the timeline: e.g. rows tick at 0.12 s intervals, value typed at 12–16 chars/s, button press 0.15 s, panel exit 0.35 s.
- Value tags and device screens are projected/updated from 3D anchors each frame (`vector.project(camera)`), so they ride with the camera.

**Determinism and speed:** all animation from `t`; no rAF. Geometry/materials built once; per frame only transforms, uniforms, a few canvas-texture redraws when a value changes. Keep the device count 5–8 visible, instanced.

# 11. SIGNATURE MOTION

- **Camera:** always moving slowly — a lateral dolly along the row (≈ 2–4 % of frame width per second), a gentle push-in toward the focus device, or a slow crane down from the row to the frontal line-up. Long, smooth `easeInOutSine` moves; no shakes, no whips.
- **Rack focus** is the main editing tool: focus moves from the hardware to the panel when it opens, and back to the hardware when the command is sent.
- **Panel motion:** enters by fading in while rising 24–40 px and scaling 0.96 → 1 (0.4 s, ease-out); content builds top to bottom; exits by fading and dropping slightly (0.3 s), sometimes collapsing into the button that was pressed, which turns into the pulse that travels to the devices.
- **Device reaction:** a wave along the row, 0.12–0.2 s apart per unit: pulse arrives → screen glow flickers once → column level eases to the new value over 0.6–0.9 s with a tiny overshoot → target ring settles → tag value rolls and a check appears.
- **Data panels:** bars grow from the baseline one by one (40–60 ms apart), the alert bar last or highlighted with a short blink, the threshold line draws left to right.
- Motion hierarchy: camera (slowest, continuous) → panel / focus change → device wave → small UI ticks.

# 12. TRANSITIONS

- **Focus hand-off (signature):** scene → panel and panel → scene by rack focus plus dim, never by cutting away from the hardware.
- **Pulse hand-off:** the confirm button's glow detaches, travels down to the floor line and along the row; the next scene is the reaction.
- **Cut on the word** between the three camera set-ups (diagonal row, frontal line-up, close-up) when the narration moves to a new idea.
- No cross-dissolve of two different scenes, no slide-in cards, no zoom-blur wipes.

# 13. INFORMATION DESIGN

- Each idea is shown as **a choice in the UI and its physical consequence** (or a measurement in the hardware and its analysis in the UI). If the topic has no software, the "interface" can be a control card, a setting sheet, a plan or a log; the cause → effect structure stays.
- Numbers live in three places: device screens, value tags, panel content. They must agree with each other at every frame.
- Charts are simple: bars or a line with one threshold; the one out-of-limit value takes the alert colour.
- Phone readability: UI is designed at phone scale — titles ≥ 34 px, body ≥ 24 px, value tags ≥ 22 px at 1080 width; panels show only a few rows; everything readable is on screen ≥ 1.2 s.
- Facts must be correct; if a value is illustrative, label the model or the panel as representative ("Temsili" / "Representative").

# 14. SOUND

Soft, precise, product-film sounds: UI ticks for checkboxes ("soft click ui", "tick"), a gentle keyboard patter for typing ("typing short"), a confirm chime ("confirm notification", "soft ding"), a low airy sweep for focus changes and panel entries ("whoosh soft"), an electric hum swell when the columns change ("electric hum swell", "power up"), a sub thump when the wave reaches the last device. Sparse, 8–14 dB under the voice.

# 15. CHEAP SHORTCUTS TO AVOID

1. **Flat dashboard screenshots** pasted over a background → build the UI as live components that animate on the timeline, with backdrop blur of the real 3D frame.
2. **Glowing rectangles instead of light columns** → glass shell with fresnel rim, emissive core with meniscus, light pool on the floor, reflection.
3. **A static row with numbers changing** → the camera always moves, focus racks, and every change arrives as a pulse wave along the row.
4. **Fake floor reflection by flipping the image** → a real mirrored render (Reflector / mirrored camera), darkened and blurred with distance.
5. **Uniform blur over everything** → layered depth of field tied to a focus distance that changes with the story.
6. **Generic cartoon devices** → product-grade units: bevels, back plates, vents, glands, cables, labels, small screens.
7. **The same colours as the reference** → colours come from the topic/brand every time; only the roles are fixed.

# 16. NOTES (user feedback goes here)

- 2026-12-07: User asked to save only the drawing and animation style from the reference; colours are deliberately not part of this style.
- Repo rules come first: the Solar Insider logo (`logo.md`) sits top-centre, so in vertical format headline, panels and value tags stay at y ≥ 200 px and nothing covers the logo; the logo end card follows `logo.md`. Per `strateji.md`, videos do not promote a product: the interface shows a representative, topic-correct control screen (an instruction, a setting, a log, a plan), never a sales pitch or Solar Insider product UI, and no call to action.
- Start from the 3D Mock-up engine: copy `maket-3d-index.html`, `maket-3d-sahne.js`, `maket-3d-render.mjs` from REPO (see `stil-maket-3d.md` Notes for the Three.js lib files and fonts), keep the renderer/env/texture/overlay engine and replace the scene with the device row, light columns, floor reflection, layered depth of field and the UI component set described above.

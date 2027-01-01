# Visual Style Guide

Evidence-backed visual direction rules for stylized 3D long-form animated storytelling, upgraded to eliminate common procedural defects.

## 1. Core Rendering Aesthetic

- **Smooth-Shaded Stylized 3D + Pre-DOF Black Ink Outlines**:
  - Soft continuous lighting falloff across faces, hair, and clothing (gives warmth and depth without flat 2-band plastic cel harshness).
  - Thin uniform dark ink outline around silhouettes and key garment seams — rendered **before** Depth-of-Field post-processing so out-of-focus background characters blur naturally *including* their outlines.
- **Readable Aspect & Output**:
  - Long-form YouTube target: **`16:9` widescreen**, `1920×1080` minimum (`2560×1440` optional master), **`30 fps` CFR**, `yuv420p`, `bt709`.
  - Keep primary faces and critical props inside safe central framing so mobile viewers watching horizontally can read every expression immediately.

## 2. Character Silhouette & Color Coding

- **Modular Expressive Base**: Big readable white-sclera eyes, dark crisp eyebrows (high emotional leverage!), clear lip-sync mouth cavities, distinct hair silhouettes, and articulated rounded hands.
- **Instant Color Separation**: Assign each main character **one distinct saturated outfit palette** that pops against cool/dark backgrounds (e.g., warm amber, bright cyan, magenta, cobalt, emerald, khaki). Avoid putting multiple main characters in identical dark grey/black unless deliberately executing a disguise twist.
- **Age & Role Markers**: Glasses, facial hair, bindis/jewelry, uniforms, hats, height scaling, and posture clearly distinguish roles even in quick 1.5-second cuts.
- **Zero Duplicate Cast Signatures**: Every speaking character must look distinct in silhouette and primary color.

## 3. Environment & Lighting Storytelling

- **Functional Palette Contrast**:
  - *Danger / Exterior / Mystery*: Cool slate-indigo/blue-hour ambient with localized warm amber streetlamps or vehicle headlights. Use `toneMapping: 'agx'` (in `cinema_post.js`) for night/blue-hour/noir to prevent shadow crush and hue skew.
  - *Refuge / Safety / Truth*: Clean bright interior light (warm tungsten or crisp fluorescent) visually framing safe zones.
  - *Daylight / Epilogue*: Switch explicitly via declared `time_jump: true` / `colorScript` transition using `toneMapping: 'neutral'` for crisp daylight color integrity.
- **Lived-In 3-Layer Staging**:
  - *Foreground Frame*: Door edge, counter rim, railing, steering rim, branch.
  - *Midground Action Stage*: Cluttered storytelling props grouped logically (anchor + connected prop + clutter).
  - *Background Enclosure*: Full closed rooms/streets with horizon silhouettes and matched atmospheric fog — never abrupt dead-end roads or empty void walls.
- **Diegetic UI & Signage ONLY**:
  - Render phone call screens, alarms, maps, license plates, shop signs, and dashboards as crisp high-contrast in-world textures (matching the script's language!).
  - **HARD BAN**: Zero burned-in captions/subtitles on the frame, and **zero floating 2D comic overlays** (`?`, `!`, badges, sunburst planes, screen-space speed lines).

## 4. Mandatory Quality Upgrades (Defects to Prevent)

Never ship these common low-budget procedural glitches:
1. Kickstands left down on moving bikes/scooters.
2. Floating visors, disconnected tube scarves/straps, or floating bead garlands.
3. Hovering hand props or pocket phones floating outside clothes.
4. Hands/sleeves/feet clipping through phones, torsos, or vehicle pedals.
5. Jagged wrist-to-palm Z-fighting intersections or mirrored mustache split seams.
6. Open/roofless vehicle shells with missing clear glass — build hollow multi-part cabins with clear low-opacity glass (`opacity ~0.22`) and interior seats/dashboard!
7. Plain untextured cylinders standing in for foreground medicine jars/props — apply proper silhouette detail + label textures.
8. Indoor trees or misplaced modular props inside hallways/rooms.
9. Flat washed-out shadows or milky bloom haze — keep matte dielectrics strictly matte and clamp bloom thresholds cleanly.

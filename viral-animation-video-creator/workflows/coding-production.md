# Workflow 9: Coding Production (Animation Studio Integration)

**Input**: Locked `director_blueprint.json`, `visual_plan.md`, `camera_plan.md`, `anim_timeline.json`, `audio/word_timings.vtt`.
**Output**: Complete deterministic Three.js WebGL2 project ready for audio/lip-sync & verification.

## Mandatory Pre-Code Rule
**Inspect the live installed Animation Studio source code first.** Never assume a version number, and never import nonexistent functions or files. Verify exact exports directly in `vendor/*.js`.

## Steps
1. **Scaffold Project**: Call `studio_scaffold_project` with `project_dir`, `title`, `aspect: "16:9"`, `duration_sec` (exact `voiceover_master.wav` length + tail!), `fps: 30`, `style_mode`.
2. **Structure Modular Acts (for `10–15 min` long-form)**:
   - `cast.js` — Shared cast instantiation using `char3d_rig.js`, `hero_npc.js`, `face_pack_v2.js`, `hand_rig.js`, `mouth_pack.js`.
   - `worlds/<location>.js` — Reusable closed rooms/streets (`room_dresser.js`, `street_world.js`, `world_enclosure.js`, `world_director.js`), batched repeating props (`InstancedMesh`), zero empty voids.
   - `props_ui.js` — Hero vehicles (`vehicles3d.js`), registered sockets (`prop_sockets.js`), diegetic Devanagari/local-language textures (`diegetic_ui.js`), weather/FX FSM (`fx_fsm.js`, `water_fx.js`).
   - `timeline_shots.js` — Shot schedule driven directly from `director_blueprint.json` + `multicam_sequencer.js` + `camera_smooth_engine.js` (`evaluateTimeSplineC1`, `bakeUltraSmoothCameraTrack60Hz`).
   - `app.js` — Preload gate (`Promise.all` before `window.__toonforgeReady = true`), deterministic `window.renderFrame(fi, tSec, w, h, fps, dur)` and `window.seekTo(...)`, `cinema_post.js` post pipeline (`SSAA <= 1.25` Android-safe cap + `FXAA`, `AgX` night / `Neutral` daylight, subtle DOF bokeh keeping heroes sharp), `lipsync_runtime.js`, and `scene_validator.js`.
   *(If rendering a 14+ min video on constrained hardware/Android WebView, split chapter builds cleanly per act reusing `cast.js` + `worlds/` modules so each chunk stays lean and fast!)*
3. **Deterministic Time Law**: ZERO stateful `dt` drift, ZERO `Math.random()` flicker — every particle, wheel angle, blink, cloth chain, camera pose, and FX state is a pure deterministic function of `tSec`.
4. **Enforce Anti-Defect Guardrails**:
   - No floating 2D comic overlays or burned-in subtitles.
   - Check `smoothstep(low, high, x)` has `low < high` and `Math.pow(Math.max(0, ...))`.
   - Keep `PerspectiveCamera` `near >= 0.12` and `far <= 320` (`far/near <= 3000`).
   - Separate coplanar surfaces by `>= 0.02–0.05m` to eliminate Z-fighting.
   - Verify `window.__checkSafeZoneNDC()` matches active `16:9` aspect!
5. **Run Static Audit Gate**: Execute `studio_audit_scene(project_dir, strict_director=true, strict_vram=true)`. Fix every reported error/warning until clean!

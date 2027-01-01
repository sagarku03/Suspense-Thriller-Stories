# Animation & Coding Quality-Control Checklist

> Verify visually via `studio_preview_char`, `studio_preview_motion`, `studio_audit_scene`, and `studio_verify_keyframes(..., capture_qa_sheets=true)`.

- [ ] **Live Repo API Audit**: Every imported `vendor/*.js` symbol verified in the installed Animation Studio repo (zero invented APIs, zero version assumptions).
- [ ] **5-Angle Rig Preview Passed**: Every speaking character inspected cleanly (hair, glasses, ears, collar, hands, colors distinct).
- [ ] **Zero-Void Worlds**: Every outdoor/indoor set closed with 3-layer foreground/midground/background dressing and matched fog.
- [ ] **Vehicle Integrity**: Hollow multi-part cabins, subtle clear glass, seated interiors, distance-coupled wheel spin, folded kickstands while moving.
- [ ] **Prop Contact & Sockets**: Zero hovering wrenches/phones/garlands/keys; zero sleeve/hand/foot clipping through phones, torsos, or pedals.
- [ ] **Smooth Anti-Robot Motion**: Continuous `30 fps` breathing/blinks/micro-drift, anticipation/overshoot/settle, grounded 2-bone leg IK (no treadmill walking!).
- [ ] **Real Audio Lip-Sync**: `lipsync_data.js` wired cleanly to `lipsync_runtime.js` + `mouth_pack.js` (`-2f` lead, hard bilabial closures, accurate speaker windows).
- [ ] **Lighting & Color Cohesion**: Consistent locked color script per time-of-day (`agx` night / `neutral` daylight), matte dielectrics stay matte, no milky bloom wash, no Z-fighting coplanar overlaps.
- [ ] **Zero Banned Overlays**: Hard check — zero floating `?`, `!`, badges, speed lines, sunburst planes, or burned-in captions!
- [ ] **Deterministic `tSec` Playback**: Preload gate finishes before `__toonforgeReady = true`; scrubbing produces identical pixels with zero `Math.random()` shimmer.
- [ ] **Static Audit Clean**: `studio_audit_scene(strict_director=true, strict_vram=true)` passes with `0` blocking issues.
- [ ] **Visual Keyframe + QA Sheets Clean**: `0` console/shader errors, `0` blank frames, `topdown_ortho`, `face_pack`, `mouth_pack`, `lipsync_demo`, and `hand_showcase` visually inspected clean.

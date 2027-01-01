# Continuity Quality-Control Checklist

> Cross-check every scene transition, prop handoff, wardrobe state, and time-of-day jump.

- [ ] **Character Wardrobe & Hair Lock**: Same outfits, hair, glasses, jewelry, and height across scenes — changes happen ONLY on declared disguise/injury/time-jump beats (with a clear distinguishing cue!).
- [ ] **Injury / Damage Persistence**: Scratches, tears, bite marks, spilled residue, broken locks, or fallen furniture stay consistent in subsequent shots!
- [ ] **Prop Custody Continuity**: Keys, phones, bags, tools, and vehicles obey `prop_ledger` (never teleport between hands or appear simultaneously in two places!).
- [ ] **Count Conservation**: Number of suspects, witnesses, vehicles, keys, or doors stays mathematically consistent (`object_inventories`)!
- [ ] **Location Geography**: Left/right room layouts, doors, stairs, road directions, and parked vehicle angles stay consistent across cross-cuts.
- [ ] **Time-of-Day / Lighting Lock**: Identical light rig across scenes inside the same night/day block; shifts occur only on explicit `time_jump: true` / blackout triggers!
- [ ] **Weather & FX Continuity**: Zero premature rain/wetness before the declared trigger cue (`environment_timeline` + `fx_fsm.js`).
- [ ] **Diegetic Text Accuracy**: Every signboard, phone caller name, license plate, dashboard value, and battery percentage reads consistently across shots!
- [ ] **File Sync Integrity**: `script_final.md`, `voiceover_master.wav`, `word_timings.vtt`, `storyboard.md`, `director_blueprint.json`, and `lipsync_data.js` all reflect the SAME approved version!

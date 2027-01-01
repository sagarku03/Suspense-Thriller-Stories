# Storyboard & Director Quality-Control Checklist

> Do NOT mark `[PASS]` until `studio_direct_storyboard` / `studio_critique_storyboard` AND manual line-by-line review complete.

- [ ] **Real Audio Timing Lock**: All shot timestamps derive strictly from verified `audio/word_timings.vtt` / `phrases.json` (zero guessed timings).
- [ ] **100% Narration/Dialogue Coverage**: Every single spoken line has an active shot; zero uncovered gaps.
- [ ] **Unexplained Visual Gaps**: Zero dead black or placeholder shots.
- [ ] **Pacing Curve Healthy**: Hook targets `~28–34 cuts/min`; peaks alternate cleanly with suspense/emotional valleys (`12–22 cuts/min`).
- [ ] **Clear Camera Direction**: Every shot specifies shot type, angle, movement, lens/framing, DOF focus target, and story motivation.
- [ ] **180° & 30° Rules**: Opposing dialogue axis holds consistently; adjacent shots avoid jarring near-duplicate jump cuts.
- [ ] **Director Formal Checks**: `causal_dag`, `prop_ledger`, `object_inventories`, `environment_timeline`, and `scene_breakdown` populated accurately.
- [ ] **Director Score Passed**: `studio_critique_storyboard` returns **`>= 80/100`** with **`0` hard failures**.
- [ ] **Clean Frame Policy**: Zero burned-in subtitles and zero floating 2D comic overlays planned.
- [ ] **Clue Visibility**: Every planted clue / UI / warning light receives a clear readable insert (ECU or steady static frame).

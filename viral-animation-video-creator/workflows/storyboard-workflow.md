# Workflow 6: Storyboard & Director Blueprint Gate

**Input**: Locked `script_final.md`, `audio/word_timings.vtt`, `audio/phrases.json`, `audio/speaker_windows.json`.
**Output**: `storyboard.md`, `scene_breakdown.md`, and `director_blueprint.json`.
**Templates**: [`../templates/storyboard-template.md`](../templates/storyboard-template.md), [`../templates/scene-breakdown-template.md`](../templates/scene-breakdown-template.md).
**QC Gate**: [`../quality-control/storyboard-checklist.md`](../quality-control/storyboard-checklist.md) + `studio_critique_storyboard >= 80/100` (`0` hard failures).

## Steps
1. **Map Every Spoken Line to Real Timestamps**: Use `word_timings.vtt` / `phrases.json` to anchor every scene and shot's exact `start_sec` and `end_sec` (0% uncovered narration gaps!).
2. **Design Shot Rhythm** (see [`../references/editing-principles.md`](../references/editing-principles.md)):
   - Hook `0:00–1:00`: `~28–34 cuts/min`.
   - Action peaks: `~25–34 cuts/min`.
   - Dread/strategy valleys: `~15–22 cuts/min`.
   - Resolution: `~12–18 cuts/min`.
3. **Document Every Shot Completely**: Include Scene ID, Shot ID, exact `HH:MM:SS.mmm` range, exact narration/dialogue line, visual description, cast + actions + expressions, location, props, camera framing/angle/move, lighting mood, composition, animation beats, SFX cues, and transition.
4. **Construct Formal Director Data**:
   - `causal_dag`: nodes + edges ordering every cause → effect (prevents retroactive plot errors!).
   - `prop_ledger`: single-owner custody intervals for every key prop (key, phone, bag, tool, weapon, etc.).
   - `object_inventories`: count conservation for countable props/people/vehicles!
   - `environment_timeline`: exact trigger cues for weather/blackout/lighting shifts (prevents premature rain/darkness at `t=0`!).
   - `scene_breakdown`: dramatic `{objective, obstacle, value_turn}` per scene.
5. **Run Animation Studio Director Gate**: Call `studio_direct_storyboard` (`aspect: "16:9"`, `style_preset: "thriller_story"` / `"cinematic_arc"` / etc.) with `vtt_path` and rich shots → verify `studio_critique_storyboard` returns `>= 80/100` and `0` hard fails! Revise weak shots and re-score until clean.

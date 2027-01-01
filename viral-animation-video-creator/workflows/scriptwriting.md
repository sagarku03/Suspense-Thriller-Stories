# Workflow 3: Scriptwriting (Dialogue-First Long-Form)

**Input**: Approved `story_bible.md` + Setup-Payoff Ledger.
**Output**: `script_v1.md` → QC pass → locked `script_final.md` (using [`../templates/script-template.md`](../templates/script-template.md)).
**QC Gate**: [`../quality-control/script-checklist.md`](../quality-control/script-checklist.md).

## Steps
1. **Target Word Count**: Compute `target_words = target_minutes × 142` (range `135–150 WPM`; e.g., `12 min ≈ 1,700 words`, `14.5 min ≈ 2,060 words`).
2. **Write Pure-Dialogue Scenes (Default)**: Skip third-person narration unless user explicitly requests a narrated format. Every scene line specifies:
   - `[SCENE ID | LOCATION | TIME | EMOTIONAL VALUE TURN]`
   - `SPEAKER (delivery/tone cue): Spoken line.`
   - `[SFX / AMBIENCE / VISUAL ACTION cue]`
3. **Hook First 20 Seconds Ruthlessly**: First spoken line within `0.5–1.5s`; conflict visible immediately; core question clear by `0:20–1:00`.
4. **Tighten Every Spoken Line**: Aim for `3–10` words per line during tension, natural spoken rhythm, contractions/colloquial flow matching the language.
5. **Verify 100% Loop Closure**: Cross-check every Setup-Payoff Ledger item appears cleanly in dialogue/action AND pays off on screen.
6. **Run Script QC & Lock Version**: Check originality, pacing, ending satisfaction, and word count. Save final approved draft as `script_final.md` (record version tag + SHA-256 hash in `production_status.md`). Ask user sign-off before paid voiceover synthesis if applicable!

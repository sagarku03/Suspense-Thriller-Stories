# Workflow 10: Lip-Sync, Audio Mixing & Rendering

**Input**: Audited Animation Studio project + `audio/voiceover_master.wav` + `audio/speaker_windows.json` + `audio/word_timings.vtt`.
**Output**: `lipsync_data.js`, `audio/final_mix.m4a`, verified keyframe/QA sheets, rendered MP4 (and chapter concat if split).
**QC Gate**: [`../quality-control/audio-checklist.md`](../quality-control/audio-checklist.md) + visual inspection!

## Steps
1. **Generate Real Audio Lip-Sync**:
   - Call `studio_generate_lipsync_data` with `audio_path: "audio/voiceover_master.wav"`, `project_dir`, `fps: 30`, `speaker_windows`, and `transcript_words` parsed from `word_timings.vtt`.
   - Wire emitted `lipsync_data.js` into `lipsync_runtime.js` + `mouth_pack.js` (`-2f` visual lead, hard bilabial closures).
   - *(Optional RMS pause helper: `studio_align_voice_pauses` when aligning un-transcribed stems.)*
2. **Prepare Music Beds & Timed SFX**:
   - Generate clean-room beds/SFX via `studio_generate_audio_soundscape` (e.g., `plucked_suspense`, `plucked_emotional`, `cinematic_drone`, `sfx_thud`, `sfx_door_slam`, `sfx_whoosh`, `sfx_gasp`, `sfx_ding`, `sfx_boom_riser`) OR royalty-free/CC0 licensed assets.
   - Align every SFX cue `at_sec` directly to the visual impact frame from `director_blueprint.json`!
   - Program intentional `0.5–1.0s` dramatic silence cliffs by automating gain cuts right before peak reveals.
3. **Master Mix to `-14 LUFS`**:
   - Call `studio_mix_audio_lufs` with `voice_path`, `music_path`, `sfx`, `target_lufs: -14`, `lra_target: 4.5`, `duration_sec`, `output_path: "audio/final_mix.m4a"`.
   - Verify loudness & silence with `ffmpeg -af ebur128,silencedetect=noise=-38dB:d=0.6` (`I` between `-14.7` and `-13.5 LUFS`, `LRA 3.5–5.5 LU`, zero unintended dead gaps!).
4. **Fast Keyframe & QA-Sheet Verification First**:
   - Call `studio_verify_keyframes` with `project_dir`, `width`, `height` (`16:9`, e.g. `960x540` preview / `1920x1080` final check), `capture_qa_sheets: true`, and explicit `timestamps` covering every act & cut!
   - **Visually inspect** every contact sheet and QA sheet (`face_pack`, `mouth_pack`, `lipsync_demo`, `hand_showcase`, `topdown_ortho`) for clipping, floating objects, dark/crushed shadows, text typos, blank frames, or WebGL console/shader errors!
   - Fix every defect, re-audit, and re-verify until 0 errors!
5. **Full Frame-Sequence Render & Mux**:
   - Render `0 .. totalFrames - 1` (`1920×1080 @ 30fps`) via verified WebGL2 headless capture or ToonForge offline bundle export.
   - If rendered per chapter, concat losslessly (`ffmpeg -f concat -safe 0 -c copy`) and mux `audio/final_mix.m4a` (`-c:v libx264 -pix_fmt yuv420p -crf 18..20 -movflags +faststart -c:a aac -b:a 192k`).
6. **Actually Watch the Rendered Output**: Inspect rendered MP4 video & audio segments end-to-end (beginning, middle, climax, chapter joins, ending) to confirm zero flicker, sync drift, black frames, or missing scenes!

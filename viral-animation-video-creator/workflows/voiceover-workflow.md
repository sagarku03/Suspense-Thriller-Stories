# Workflow 4: Voiceover Generation

**Input**: Locked `script_final.md` (do NOT alter wording silently!).
**Output**: `audio/voiceover_master.wav` (plus optional per-character stems and `speaker_windows.json` for lip-sync!).
**QC Gate**: [`../quality-control/audio-checklist.md`](../quality-control/audio-checklist.md) (voiceover section).

## Steps
1. **Discover Available Voiceover Tools First**: Inspect installed MCP tools (e.g., `shortvideo_generate_voiceover_audio`) and confirm whether `CARTESIA_API_KEY` is configured — OR use user-provided recorded voice stems. Never print API keys!
2. **Choose Single-Voice vs Multi-Voice Strategy**:
   - *Multi-character dialogue drama (recommended)*: Map every speaking character to a **distinct `voice_id`** and suitable `style` (`"storyteller"`, `"urgent"`, `"mysterious"`, `"dramatic"`, `"documentary"`). Synthesize character lines/turns sequentially into `audio/stems/line_XXX_<speaker>.wav` preserving exact script wording and natural emotional pauses (`continuous: true` for multi-sentence blocks by the same speaker), record exact `[speaker, start_sec, end_sec]` into `audio/speaker_windows.json`, and stitch cleanly via FFmpeg with deliberate micro-pauses (`0.15–0.45s` between turns, `0.5–1.0s` dramatic silence cliffs!).
   - *Single-voice narration (if explicitly chosen)*: Call `shortvideo_generate_voiceover_audio` directly with full `script_text`, `output_wav`, `language`, `style`, `continuous: true`, `sync_groq_words: true`.
3. **Apply Remote-Line EQ Where Motivated**: On phone/intercom/dispatch/recorded voices, apply clean band-pass EQ (`highpass=f=350,lowpass=f=3400`) during stem prep or mixdown so speakers clearly read as remote.
4. **Verify Actual Audio File**: Check duration (`ffprobe`), listen to generated audio for missing words, mispronunciations, robotic pacing, clipping, or awkward gaps. Fix bad stems immediately!
5. **Version Lock**: Once approved, treat `audio/voiceover_master.wav` as the **immutable timing master** for Stages 5–11. If script changes later, re-run affected stems + re-stitch + regenerate VTT!

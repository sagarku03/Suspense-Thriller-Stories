# Workflow 5: Word-Level VTT Generation (Groq Whisper)

**Input**: Verified `audio/voiceover_master.wav` + locked `script_final.md` spoken text.
**Output**: `audio/word_timings.vtt` (strict 1-word-per-cue `HH:MM:SS.mmm`) + `audio/phrases.json`.
**QC Gate**: [`../quality-control/audio-checklist.md`](../quality-control/audio-checklist.md) (VTT section).

## Critical Rule
**NEVER guess, estimate, or interpolate timestamps from written text.** Always transcribe/align against the *actual* generated `voiceover_master.wav`.

## Steps
1. **Load Secret Safely**: Ensure `GROQ_API_KEY` is loaded from environment / `~/.bashrc` (`source ~/.bashrc` in non-interactive shells). Never echo, log, or write the key to disk.
2. **Generate Word-Level VTT**: Call `shortvideo_generate_word_timings_vtt` with:
   - `audio_path`: absolute path to `audio/voiceover_master.wav`
   - `script_text`: exact spoken text from `script_final.md` (so exact Hindi/Hinglish/English spelling is preserved!)
   - `output_vtt_path`: `audio/word_timings.vtt`
   - `output_phrases_path`: `audio/phrases.json`
   *(Note: if `voiceover_master.wav` was produced by `shortvideo_generate_voiceover_audio` with `sync_groq_words: true`, inspect the generated VTT and re-verify it matches the stitched master!)*
3. **Programmatic VTT Integrity Check** (run Python verifier):
   - Every timestamp follows `HH:MM:SS.mmm`.
   - Strict monotonic ordering (`cue[i].start <= cue[i].end <= cue[i+1].start + tiny tolerance`).
   - Zero negative durations, zero unsupported overlaps, zero words missing vs `script_final.md`.
   - Final cue end `<= voiceover_master.wav` duration.
4. **Audio-Spot Alignment Check**: Verify 5+ random words across start/middle/end against the actual audio waveform/playback.
5. **Save Clean Manual CC Copy**: Also export a sentence-grouped `audio/captions_clean.vtt` for final YouTube closed-caption upload (separate from the 1-word-per-cue animation sync VTT!).

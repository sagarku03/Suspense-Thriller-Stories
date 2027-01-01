# Workflow 11: Final Quality Control, Picture Lock & Packaging

**Input**: Verified rendered project + `audio/final_mix.m4a` + `audio/captions_clean.vtt` + final MP4.
**Output**: `picture_lock.json`, `release_manifest.json`, verified ToonForge ZIP (if delivering bundle), and final YouTube upload package.
**QC Gate**: [`../quality-control/final-video-checklist.md`](../quality-control/final-video-checklist.md).

## Steps
1. **Sync Audit Across All 7 Production Artifacts**:
   Confirm identical story/timing alignment across:
   `script_final.md` ↔ `voiceover_master.wav` ↔ `word_timings.vtt` ↔ `storyboard.md` ↔ `director_blueprint.json` ↔ `lipsync_data.js` ↔ final rendered MP4!
2. **Technical MP4 Verification (`ffprobe` + `ffmpeg`)**:
   - Resolution (`1920×1080` or `2560×1440`), DAR `16:9`, CFR `30/1`, `yuv420p`, `bt709`.
   - Audio `aac`, `44.1/48 kHz`, stereo, `-14 ± 0.7 LUFS`, `LRA 3.5–5.5 LU`, true peak `<= -1 dBTP`.
   - Black-frame scan: `ffmpeg -vf blackdetect=d=0.2:pix_th=0.05` (zero unintended black gaps!).
   - Freeze-frame scan on active scenes (`freezedetect`).
   - Exact duration matches `voiceover_master.wav` + intentional outro tail (`<= 5s`).
3. **Run Fail-Closed Picture Lock**: Call `studio_approve_picture_lock(project_dir, reject_drafts=true, require_causal_dag=true, strict_vram=true)`. Confirm SHA-256 `picture_lock.json` is written with zero failures!
4. **Package Offline ToonForge ZIP (When Required)**:
   - Call `studio_package_toonforge_zip(project_dir, output_zip, strict_director=true, strict_vram=true, write_manifest=true)`.
   - Verify archive with `unzip -t`, list entries, check zero API keys/temp caches/large raw source videos inside ZIP!
5. **Prepare YouTube Upload Kit**:
   - Final title (`45–60` chars, tested hook pattern)
   - Concise curiosity description (never empty!) + optional chapters
   - Clean manual CC file (`audio/captions_clean.vtt`)
   - High-contrast thumbnail brief matching hero outfit colors & focal prop
   - Optional multi-language dubbing recommendation
6. **Honest Final Report**: List every verified PASS item separately from any remaining limitations or unverified checks.

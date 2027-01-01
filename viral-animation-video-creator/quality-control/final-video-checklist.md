# Final Video & Release Package QC Checklist

> Mark `[PASS]` ONLY after inspecting actual rendered MP4/audio and verified ZIP output!

## Rendered Video Verification
- [ ] **Container & Video Stream**: `ffprobe` confirms MP4 (`yuv420p`, `bt709`), target resolution (`1920×1080` or `2560×1440`), `16:9`, CFR `30 fps`.
- [ ] **Audio Stream**: `aac`, `44.1/48 kHz`, stereo, complete end-to-end audio matching video duration.
- [ ] **Loudness & Mix**: `-14.0 ± 0.7 LUFS`, `LRA 3.5–5.5 LU`, true peak `<= -1.0 dBTP`.
- [ ] **End-to-End Watch Check**: Opening, Act 1/2/3 transitions, climax, chapter joins, and ending actually watched — zero flicker, missing scenes, or broken transitions.
- [ ] **A/V Sync**: Lip-sync, door/horn/impact SFX, and music drops land tightly on exact visual events.
- [ ] **Black-Frame & Freeze Audit**: `ffmpeg blackdetect` shows zero unintended black frames; zero accidental frozen scenes.
- [ ] **Exact Final Duration**: Matches `voiceover_master.wav` + intended outro tail (`<= 5s`).
- [ ] **Clean Visual Frame**: Zero burned-in captions, zero floating 2D comic overlays, zero leftover debug/QA overlays!

## Picture Lock & Export Bundle (If Packaging ToonForge ZIP)
- [ ] **Picture Lock Written**: `studio_approve_picture_lock` succeeded with SHA-256 `picture_lock.json`.
- [ ] **Release ZIP Verified**: `studio_package_toonforge_zip(strict_director=true, strict_vram=true, write_manifest=true)` completed.
- [ ] **Archive Integrity**: `unzip -t` reports `No errors detected`; zero API keys, `.env`, temp caches, or large raw reference videos inside ZIP.

## YouTube Upload Readiness
- [ ] **Title** (`45–60` chars, strong curiosity hook)
- [ ] **Description** (concise 2–3 line hook + optional chapters — NOT empty!)
- [ ] **Manual CC Track** (`audio/captions_clean.vtt` reviewed for spelling)
- [ ] **Thumbnail** (high-contrast 2–4 word hook, expressive faces, matching hero colors, focal prop)
- [ ] **Honest Delivery Report**: Verified PASS items clearly separated from any unverified checks/limitations.

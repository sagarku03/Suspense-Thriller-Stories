---
name: viral-animation-video-creator
description: End-to-end reusable AI Agent skill for planning, writing, voicing, timestamping, storyboarding, coding, verifying, and exporting original long-form stylized 3D animated YouTube story videos (16:9, 30fps). Covers topic discovery (user-approval gated), dialogue-first suspense/drama scripting, voiceover, Groq Whisper word-level VTT, Director blueprint gates, Animation Studio integration, audio mastering, and strict QC.
---

# Viral Animation Video Creator

Build **original, high-retention, long-form animated YouTube story videos** (`10–15 min`, `16:9`, `30 fps`, dialogue-driven stylized 3D toon/ink animation) from raw topic discovery all the way to a verified rendered MP4 or ToonForge-ready offline ZIP bundle.

> **Self-Contained Guarantee**: This skill works independently for any new topic without needing any external research folder or reference videos.
> **Originality Guarantee**: Every video produced under this skill MUST have completely original topics, plots, characters, names, costumes, dialogue, props, sets, and branding. Never reuse or imitate copyrighted characters, scripts, or scene sequences.
> **Zero Version Assumptions**: Never assume or hardcode a version number for the installed Animation Studio. Always inspect the live installed project source (`vendor/`, `mcp_server/`, `assets/`) and live MCP tool schemas before writing scene code.

---

## Core Production Laws (Non-Negotiable)

1. **User Topic Approval Gate**: Present a ranked shortlist of original topics and wait for user selection before starting story development (unless the user explicitly authorized autonomous topic selection).
2. **Evidence & Real-Tool Honesty**: Never invent tool names, API parameters, function exports, audio durations, timestamps, or QC pass results. Always call and verify real tools.
3. **Audio Is the Single Timing Source of Truth**: Lock the approved script → generate final voiceover → derive word-level `HH:MM:SS.mmm` WebVTT from that *actual* audio via Groq Whisper → build storyboard, lip-sync, camera cuts, and animation strictly from those real timestamps. If script wording changes after voiceover, re-generate/re-verify voiceover and VTT; never reuse stale timestamps.
4. **Pure-Dialogue Story Craft (Default)**: Default to **100% character dialogue (`0%` third-person narrator)** for dramatic story videos (`~135–150 WPM`, `~1,400–2,200` words for `10–15 min`), with third-person narration used only when the chosen format explicitly calls for it.
5. **No Cheap Visual Shortcuts**: No burned-in subtitles (use clean manual CC tracks), no floating 2D comic overlays (`?`, `!`, speed lines, pop-up badges), no hovering/floating props, no clipped hands/feet, no open/roofless vehicle shells without clear glass, no Z-fighting seams, and no empty void backgrounds.
6. **Mandatory Render-Watch-Fix Loop**: Never claim a video or export succeeded until static audit, keyframe/QA-sheet verification, actual rendered video/audio inspection, and archive integrity checks all pass.
7. **Secrets Safety**: Never print, log, store in scripts, or commit `GROQ_API_KEY`, `CARTESIA_API_KEY`, or any credentials. Load them strictly from environment variables / `~/.bashrc`.

---

## 11-Stage Master Workflow

Execute stages sequentially and track progress using [`templates/production-status-template.md`](templates/production-status-template.md).

| Stage | Workflow Guide | Output Artifact | Mandatory Gate |
|---|---|---|---|
| 1. Topic Discovery | [`workflows/topic-research.md`](workflows/topic-research.md) | `topic_shortlist.md` | **User selects topic** |
| 2. Story Development | [`workflows/story-development.md`](workflows/story-development.md) | `story_bible.md` + Setup-Payoff Ledger | 100% loops planned, original |
| 3. Scriptwriting | [`workflows/scriptwriting.md`](workflows/scriptwriting.md) | `script_v1.md` (locked `script_final.md`) | [`quality-control/script-checklist.md`](quality-control/script-checklist.md) |
| 4. Voiceover | [`workflows/voiceover-workflow.md`](workflows/voiceover-workflow.md) | `audio/voiceover_master.wav` | Clean pronunciation, zero gaps |
| 5. Word-Level VTT | [`workflows/vtt-generation.md`](workflows/vtt-generation.md) | `audio/word_timings.vtt` + `phrases.json` | Real audio Groq Whisper sync |
| 6. Storyboard & Director | [`workflows/storyboard-workflow.md`](workflows/storyboard-workflow.md) | `storyboard.md` + `director_blueprint.json` | Critique `>= 80/100`, 0 hard fails |
| 7. Visual Direction | [`workflows/visual-planning.md`](workflows/visual-planning.md) | `visual_plan.md` + `asset_list.md` | [`quality-control/continuity-checklist.md`](quality-control/continuity-checklist.md) |
| 8. Camera & Animation Plan | [`workflows/animation-planning.md`](workflows/animation-planning.md) | `camera_plan.md` + `anim_timeline.json` | [`quality-control/animation-checklist.md`](quality-control/animation-checklist.md) |
| 9. Coding Production | [`workflows/coding-production.md`](workflows/coding-production.md) | Modular Animation Studio WebGL2 project | Live API check + `studio_audit_scene` |
| 10. Audio Mix & Rendering | [`workflows/rendering-workflow.md`](workflows/rendering-workflow.md) | `lipsync_data.js`, `-14 LUFS` mix, MP4/ZIP | `studio_verify_keyframes` + watch MP4 |
| 11. Final QC & Lock | [`workflows/final-quality-control.md`](workflows/final-quality-control.md) | `picture_lock.json` + verified export | [`quality-control/final-video-checklist.md`](quality-control/final-video-checklist.md) |

---

## Reference Guides (Read On Demand)

- [`references/storytelling-principles.md`](references/storytelling-principles.md) — 10-beat narrative spine, setup-and-payoff craft, dual-layer conflict, dialogue speed, flexible vs fixed choices.
- [`references/visual-style-guide.md`](references/visual-style-guide.md) — Stylized 3D ink-outlined toon aesthetics, color-coded silhouettes, diegetic UI/signage, lighting moods, defect prevention.
- [`references/camera-direction-guide.md`](references/camera-direction-guide.md) — Mobile-first CU/MCU dominance, ECU prop inserts, spatial mirrors, OTS/wide orientation, smooth C1 splines.
- [`references/animation-principles.md`](references/animation-principles.md) — 30fps continuous life, facial/brow/lid swaps, 14-viseme lip-sync, IK/socket grounding, smart cut-on-action transitions.
- [`references/audio-design-guide.md`](references/audio-design-guide.md) — `-14 LUFS` mastering, `LRA 3.5–5.0 LU`, phone-EQ filtering, continuous beds, plot-critical SFX, dramatic silence cliffs.
- [`references/editing-principles.md`](references/editing-principles.md) — Opening `~30+ cuts/min` urgency, peak/valley pacing curve, clean hard cuts, packaging & metadata hygiene.
- [`references/video-production-blueprint.md`](references/video-production-blueprint.md) — Complete verified mapping between creative pipeline and installed Animation Studio / Groq / Cartesia MCP tools.

---

## Reusable Templates

- [`templates/topic-research-template.md`](templates/topic-research-template.md)
- [`templates/story-template.md`](templates/story-template.md)
- [`templates/script-template.md`](templates/script-template.md)
- [`templates/storyboard-template.md`](templates/storyboard-template.md)
- [`templates/scene-breakdown-template.md`](templates/scene-breakdown-template.md)
- [`templates/camera-plan-template.md`](templates/camera-plan-template.md)
- [`templates/asset-list-template.md`](templates/asset-list-template.md)
- [`templates/production-status-template.md`](templates/production-status-template.md)

## Quality Control Checklists

- [`quality-control/script-checklist.md`](quality-control/script-checklist.md)
- [`quality-control/storyboard-checklist.md`](quality-control/storyboard-checklist.md)
- [`quality-control/animation-checklist.md`](quality-control/animation-checklist.md)
- [`quality-control/audio-checklist.md`](quality-control/audio-checklist.md)
- [`quality-control/continuity-checklist.md`](quality-control/continuity-checklist.md)
- [`quality-control/final-video-checklist.md`](quality-control/final-video-checklist.md)

---

## Interruption Recovery

If a multi-day production session is interrupted, resume by:
1. Reading `production_status.md` inside the active project folder.
2. Checking locked artifact checksums/versions (`script_final.md`, `voiceover_master.wav`, `word_timings.vtt`, `director_blueprint.json`, `picture_lock.json`).
3. Verifying no stale timestamps exist after any script edit.
4. Resuming from the exact next pending stage without redoing verified completed stages.

# Viral Animation Video Creator Skill

A standalone, reusable AI Agent Skill for producing original **long-form stylized 3D animated YouTube story videos** (`16:9`, `30 fps`, `10–15 min`) from raw topic discovery through verified final video/ZIP delivery.

## Package Layout

- `SKILL.md` — Entry-point instructions, non-negotiable production laws, and 11-stage workflow map.
- `references/` — Evidence-backed creative, visual, camera, animation, audio, editing, and tool-integration guides.
- `workflows/` — Step-by-step operational SOPs for every production stage (topic → story → script → voiceover → Groq VTT → storyboard → visual → animation → coding → render/mix → final QC).
- `templates/` — Ready-to-copy Markdown templates for every production deliverable.
- `quality-control/` — Blocking pass/fail checklists for script, storyboard, animation, audio, continuity, and final video QC.

## Installation

Copy or symlink the `viral-animation-video-creator/` folder into your Agent Skills directory (for example, `~/.gemini/config/skills/viral-animation-video-creator`).

## Prerequisites (External to This Package)

- Access to your installed Animation Studio workspace & MCP server (the skill inspects the live installed source code — no version number assumed).
- `GROQ_API_KEY` configured in your environment (e.g., `~/.bashrc`) for Groq Whisper word-level VTT generation.
- Voiceover generation credentials/tools (e.g., `CARTESIA_API_KEY` for `shortvideo_generate_voiceover_audio`, or user-supplied voice recordings for multi-voice drama).
- `ffmpeg` / `ffprobe` and Python 3 for audio mastering, verification, and packaging checks.

> **Security**: This package contains zero API keys, tokens, credentials, caches, or copyrighted media.

# Suspense-Thriller-Stories

Reusable AI Agent Skill for creating **original long-form stylized 3D animated suspense & survival thriller YouTube stories** (`16:9`, `30 fps`, `10–15 min`, dialogue-driven).

- **Category:** Entertainment
- **Niche:** Hindi / Multilingual 3D Animated Suspense & Survival Thriller Stories (*Dialogue-Driven Family Crisis & Mystery Drama*)

## Repository Contents

| Path | Description |
|---|---|
| [`viral-animation-video-creator/`](./viral-animation-video-creator/) | Full installable AI Agent Skill (`34` Markdown files) |
| [`viral-animation-video-creator.zip`](./viral-animation-video-creator.zip) | Clean, integrity-verified ZIP package ready to extract into any Agent Skills directory |

### Inside `viral-animation-video-creator/`

- `SKILL.md` — Core entry point, production laws, and 11-stage workflow map
- `README.md` — Skill installation and external prerequisites
- `references/` — Storytelling, visual style, camera direction, animation, audio mastering, editing, and verified tool-integration blueprint
- `workflows/` — Step-by-step SOPs from topic discovery (user-approval gated) → story → script → voiceover → Groq Whisper word-level VTT → storyboard & Director gate → visual/animation planning → coding → render/mix → final QC & packaging
- `templates/` — Ready-to-copy templates for every stage
- `quality-control/` — Blocking pass/fail checklists for script, storyboard, animation, audio, continuity, and final video QC

## Quick Install

Download and unzip `viral-animation-video-creator.zip` (or copy the `viral-animation-video-creator/` folder) into your Agent Skills directory:

```bash
unzip viral-animation-video-creator.zip -d ~/.gemini/config/skills/
```

## External Prerequisites (Not Included)

- Your own installed Animation Studio workspace & MCP server (the skill inspects the live installed source directly — no version number assumed)
- `GROQ_API_KEY` in your local environment for word-level Whisper VTT generation
- Voiceover generation credentials/tools or recorded voice stems
- `ffmpeg`, `ffprobe`, and Python 3

> **Originality & Security:** Zero copyrighted media, transcripts, API keys, tokens, credentials, or caches are included in this repository. All future videos produced with this skill must use 100% original topics, characters, scripts, and assets.

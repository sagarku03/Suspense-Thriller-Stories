# Editing Principles

Pacing, cut rhythm, transitions, and YouTube packaging rules for long-form animated story videos.

## 1. Pacing Architecture (Peaks & Valleys)

- **Opening Hook (`0:00–1:00`)**: High urgency — **`~28–34 cuts/min`** (`~1.6–2.1s` avg shot) to launch crisis, establish characters, and hook curiosity instantly.
- **Action / Confrontation Peaks**: **`~25–34 cuts/min`** — alternating tight reactions, obstacle inserts, and spatial geography shots.
- **Strategy / Clue / Dread Valleys**: **`~15–22 cuts/min`** — let clues register, hold suspenseful silences, give whispered dialogue breathing room.
- **Emotional Resolution**: **`~12–18 cuts/min`** — linger calmly on faces, warm lighting, and the final callback beat.
- **Automated Cut-Detection Warning**: Never rely blindly on automated color-delta scene detectors inside uniform interiors (e.g., same-color car cabins), where true reverse cuts can be undercounted; verify pacing visually on rendered strips!

## 2. Transition Discipline

- **95%+ Clean Hard Cuts**: Cut cleanly on dialogue beats, eye-line shifts, reaction turns, or physical impacts. Avoid flashy spinning/wiping/glitch transitions that cheapen narrative immersion.
- **Cut-on-Action**: Bridge costume reveals, prop pickups, or falls across matched motion vectors.
- **Audio Bridges (J-cuts / L-cuts)**: Let phone rings, engine roars, or urgent shouts enter `0.2–0.5s` ahead of the picture cut to pull viewers smoothly into the next location.
- **Time-Jump Signal**: Shift lighting palette/time-of-day unmistakably (e.g., cool night → bright warm morning) plus a crisp environmental sound cue rather than relying on cheesy text cards.

## 3. Captions, Text & Metadata Hygiene

- **Clean Frame**: Do **NOT** burn subtitles or floating kinetic text directly into 16:9 story video frames.
- **Manual Closed Captions**: Export clean punctuation-checked captions (`.vtt` / `.srt`) from the verified Groq Whisper transcript and upload them as YouTube CC tracks!
- **SEO & Discovery Package**:
  - Title (`45–60` chars): Urgent command or timestamp + crisis + curiosity/dilemma hook.
  - Description: Concise 2–3 line spoiler-free hook + optional chapters once final timestamps lock.
  - Thumbnail: High-contrast 2–4 word hook, terrified/curious faces, foreground focal prop, exact character color match.
  - Optional Localization: Consider multi-language dubbing tracks where platform tools support it.

# Audio Design Guide

Audio carries half of suspense, emotion, and perceived production value in dialogue-driven animated videos.

## 1. Loudness & Mastering Targets

- **Integrated Loudness**: **`-14.0 LUFS`** (allow `-14.7` to `-13.5 LUFS` tolerance for YouTube normalization parity).
- **Loudness Range (`LRA`)**: **`3.5 – 5.0 LU`** for mobile-friendly narrative clarity — whispered suspense lines stay clear without loud action peaks blasting listeners.
- **Peak Safety**: True peak `<= -1.0 dBTP` to prevent AAC clipping distortion.
- **Zero Unintended Dead Air**: Maintain a subtle continuous ambient room-tone or musical bed throughout (`0` unintended silences below `-38 dB` lasting `>= 0.6s`).

## 2. Voice Casting & Performance

- Assign **distinct vocal profiles** for every speaking character (pitch, timbre, pace, accent, emotional register).
- Keep speaking rate natural and tight: **`~135–150 WPM`** conversational delivery.
- Preserve natural breath marks, whispers, urgency, and hesitations — never flatten emotional peaks.
- **Telephone / Radio / Recording EQ**: Apply clean band-pass filtering (`~350 Hz – 3.4 kHz`) plus subtle speaker saturation on phone calls, intercoms, dispatch operators, and voice recordings so viewers immediately hear who is remote vs in-room!

## 3. Music & Plot-Critical SFX

- **Sidechain Music Ducking**: Automatically dip background music beds underneath active speech so dialogue intelligibility always wins.
- **Dynamic Energy Plateaus**: Build dense rhythmic/percussive/drone layers during action peaks, then soften into sparse piano/ambient pads during emotional confessions.
- **Sound as Story Clue**: Treat key sounds as narrative props — engine pitch shifts, creaking hinges/shoes, ringtones, latches, switch clicks, handbrake ratchets, metal scrapes, distant crowd/band swells.
- **Intentional Dramatic Silence Cliffs**: Right at a climax impact or shock realization, cut music and ambient roar cleanly for **`0.5–1.0 s`** before the first whispered reaction line — maximum audience chills!
- **Copyright Cleanliness**: Use original, royalty-free, CC0, or clean-room synthesized beds and SFX only. Never pull copyrighted film scores or trending commercial tracks without licenses.

## 4. Synchronization Contract

1. Master voiceover audio (`voiceover_master.wav`) sets the exact project timeline duration and beat timestamps.
2. Word-level VTT (`word_timings.vtt`) derives exclusively from that master audio.
3. Sound effects snap directly to visual contact events (door slam, switch flip, horn double-tap, key drop, ringtone start).
4. Re-verify lip-sync and mixed output loudness (`ffmpeg ebur128`) on the final muxed MP4.

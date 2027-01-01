# Animation Principles

Guidelines for crisp, believable, scrub-safe `30 fps` stylized 3D character and object animation.

## 1. Frame Cadence & Living Idle Motion

- Render **true `30 fps` CFR** unique frames (continuous breathing, micro head-drift, eye blinks, gentle camera motion — zero frozen mannequin stills!).
- Every frame must be a **deterministic pure function of time `tSec`** so scrubbing, parallel rendering, and re-verification produce identical pixels every time.

## 2. Facial Acting & Lip-Sync (Highest Viewer Focus)

- **Eyes First**: Gaze direction leads head turns; asymmetric blinks, slight pupil/lid shifts (wide-open shock, narrowed suspicion, half-closed fatigue, clean closed-arc sleep).
- **Eyebrow Leverage**: Eyebrows carry 60%+ of instant emotional readability on small screens (worried raised arches, sharp V-angle determination, tilted disbelief).
- **Real Audio-Driven Lip-Sync**: Drive 14-viseme mouth cavities from the actual voiceover audio + word timestamps (`-2f` visual lead, firm closures on M/B/P bilabials, open vowels scaled to RMS peaks). Never fake lip movement with blind sine loops.
- **Tears / Sweat / Emotion Signifiers**: Use subtle, integrated translucent decals or tiny droplets when dramatically earned — never giant floating cartoon overlays.

## 3. Body Mechanics & Anti-Robot Polish

- **Continuous Pose Blending**: Use anticipation → action → overshoot → settle with smooth damping/minimum-jerk easing (never instant hard snaps between poses inside a continuous shot!).
- **Grounded Locomotion**: Translate actor world root along a real path matched to stride frequency with 2-bone leg IK and foot roll (zero treadmill-in-place walking!).
- **Natural Hands**: Rest palms angled naturally inward toward thighs; curl fingers dynamically during holds, pointing, mouth-covering, throttle gripping, or phone calls.
- **Secondary Motion**: Drive scarves, hair strands, drawstrings, loose fabric, dust motes, or glitter trails with deterministic spring/particle dynamics.
- **Crowd Separation & Patrols**: Keep background crowds collision-separated and on closed/off-camera turnarounds — zero mid-frame vanishing teleports!

## 4. Prop Contacts & Smart Cut-on-Action

- **Single-Owner Prop Sockets**: Every held prop (phone, key, tool, cup, bag, flashlight) attaches cleanly to a registered grip socket with verified contact distance (zero floating tools or penetrating sleeves).
- **Wheel & Speed Coupling**: Rotate vehicle wheels strictly by distance traveled (`angle = dist / radius`) and fold kickstands automatically while moving.
- **Cut-on-Action Economy**: When a complex physical swap occurs (removing a helmet past hair, knocking a chair over, unlocking a heavy door), **cut cleanly across the peak action moment** into the completed contact state — keeping motion crisp and glitch-free without awkward floating geometry!

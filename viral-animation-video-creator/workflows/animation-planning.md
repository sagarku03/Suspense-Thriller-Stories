# Workflow 8: Camera & Animation Planning

**Input**: `storyboard.md`, `director_blueprint.json`, `visual_plan.md`, `asset_list.md`.
**Output**: `camera_plan.md` (using [`../templates/camera-plan-template.md`](../templates/camera-plan-template.md)) + `anim_timeline.json`.
**QC Gate**: [`../quality-control/animation-checklist.md`](../quality-control/animation-checklist.md).

## Steps
1. **Build Shot-by-Shot Camera Plan**: For every shot specify:
   - Shot type (CU/MCU/ECU/OTS/Wide/Mirror/POV)
   - Camera position, angle, focal length (`mm` → FOV), and focus target
   - Movement type (`static`, `slow_push`, `dolly`, `track`, `whip`, `crane`) + duration + C1 easing
   - Active `16:9` safe-zone framing, headroom, look-room, and 180°/30° axis check!
   - Transition into next shot (hard cut / cut-on-action / J-cut audio bridge)
2. **Design Animation Beats Per Shot**: Specify start pose → action/gesture → anticipation/overshoot → ending pose, facial expression & brow/lid state, eye gaze target, prop socket custody, and physical interactions.
3. **Plan Motion & Locomotion Tools**:
   - Use `studio_plan_char_anim` for validated `anim_timeline.json` beats (breathing, gait coupled to path velocity, anticipation, overshoot).
   - For complex choreography (dance, boxing, martial kicks, acrobatics), fetch & retarget real CC0/user BVH mocap via `studio_fetch_motion_clip` + `studio_retarget_motion` — never fake with crude `Math.sin()` loops!
4. **Verify Motion Contact Sheets**: Run `studio_preview_motion` (with `director_overlay` & silhouette checks when helpful) for complex interactions or fights before full coding.
5. **Confirm Zero Shortcut Defects**: Every handheld prop registered in `prop_sockets.js` (`gripAnchor`), vehicles use closed hollow cabins + clear glass + folded kickstands while moving, and cut-on-action bridges complex swaps cleanly!

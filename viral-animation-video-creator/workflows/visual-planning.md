# Workflow 7: Visual Planning & Asset Discovery

**Input**: Approved `storyboard.md` + `director_blueprint.json`.
**Output**: `visual_plan.md` + `asset_list.md` (using [`../templates/asset-list-template.md`](../templates/asset-list-template.md)).
**QC Gate**: [`../quality-control/continuity-checklist.md`](../quality-control/continuity-checklist.md).

## Steps
1. **Lock Color Script & Lighting Rig**: Choose one consistent `COLOR_SCRIPTS` mood per time-of-day/location (`toneMapping: 'agx'` for night/blue-hour; `'neutral'` for crisp daylight!). Shift ONLY on explicit `time_jump: true` / `flashback: true` / motivated mood beats.
2. **Design Cast Differentiation Table**: Guarantee zero duplicate silhouettes or primary costume colors; list age markers, hair shape, glasses/accessories, expression pack needs, and voice mapping for every actor.
3. **Reuse Existing Studio Libraries First**:
   - Call `studio_search_library` before writing new buildings, trees, props, or rigs!
   - For high-detail realistic elements (where style matches), call `studio_search_cc0_assets` / `studio_fetch_polyhaven_pbr` / `studio_fetch_polyhaven_model` (include Poly Haven attribution if used).
   - Reserve `studio_fetch_cc0_kit_model` strictly for explicit `lowpoly_arcade` mode.
   - Plan missing hero props via `studio_plan_new_prop` and register reusable builds via `studio_register_asset`.
4. **Plan Diegetic UI & Signage Textures**: List every phone call screen, alarm UI, signboard, license plate, dashboard gauge, photo frame, and control-room map text (exact script-language spelling, crisp contrast, zero burned-in subtitles or 2D comic overlays!).
5. **Lock 3-Layer Set Enclosure**: For every location, plan Foreground Frame, Midground 3-prop Storytelling Clusters, and Background Closed Horizon/Interior (zero void edges!).
6. **Preview Character Rigs Early**: Run `studio_preview_char` (5-angle check) for every main cast member and fix hair/eyewear/hand seams before scene assembly.

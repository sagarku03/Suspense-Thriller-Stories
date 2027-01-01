# Video Production Blueprint (Verified Tool Integration Map)

This blueprint maps every workflow stage strictly to **real, verified tools** available in the user's workspace. **Do NOT assume or cite any Animation Studio version number** — inspect the live installed repository before generating code.

## 1. Mandatory Pre-Code Discovery Step

Before coding any new video project:
1. Locate and inspect the installed Animation Studio repository (`vendor/`, `mcp_server/`, `assets/`, `camera/`, `director/`, `qa_tools/`).
2. Confirm exact exported symbols in each `vendor/*.js` module you plan to import.
3. Verify available MCP tools and parameter schemas (`animation_studio`, `shortvideo` voice/VTT tools).
4. If an MCP server or API key is missing, report the exact blocker honestly — never fabricate fake tool calls or stub outputs.

## 2. Verified Stage-to-Tool Integration Matrix

| Stage | Verified Tool / Module | Exact Key Contract / Notes |
|---|---|---|
| **Voiceover** | `shortvideo_generate_voiceover_audio` | Takes `script_text`, `output_wav`, `language`, `model_id`, `voice_id`, `style`, `continuous`, `sync_groq_words`, `output_vtt_path`, `output_phrases_path`. Uses `CARTESIA_API_KEY`. For multi-voice cast drama, synthesize per-speaker lines/stems with distinct `voice_id` values (or accept user-supplied recordings), concatenate cleanly on timeline, then run VTT alignment on the stitched master WAV! |
| **Word-Level VTT** | `shortvideo_generate_word_timings_vtt` | Uses Groq Whisper (`whisper-large-v3`) reading `GROQ_API_KEY` from env / `~/.bashrc` (`source ~/.bashrc` in non-interactive shells; never print key!). Takes `audio_path`, `script_text` (preserves exact wording), `output_vtt_path`, `output_phrases_path`. Produces 1-word-per-cue `HH:MM:SS.mmm` WebVTT. |
| **Project Scaffold** | `studio_scaffold_project` | Pass `project_dir`, `title`, `aspect: "16:9"`, `duration_sec`, `fps: 30`, `style_mode`. Exposes deterministic `window.renderFrame(...)`, `window.seekTo(...)`, and `<meta name="duration">`. |
| **Storyboard & Director Gate** | `studio_direct_storyboard` → `studio_critique_storyboard` | Pass `project_dir`, `title`, `aspect`, `style_preset` (`"thriller_story"`, `"cinematic_arc"`, `"comedy_punch"`, `"explainer_fast"`), `vtt_path`, `shots`, `cast`, `props`, `locations`, `causal_dag`, `prop_ledger`, `object_inventories`, `environment_timeline`, `scene_breakdown`. Must score `>= 80/100` with `0` hard fails! |
| **Library & Assets** | `studio_search_library`, `studio_search_cc0_assets`, `studio_fetch_polyhaven_pbr`, `studio_fetch_polyhaven_model`, `studio_fetch_cc0_kit_model`, `studio_plan_new_prop`, `studio_register_asset`, `studio_generate_character_part` | Reuse existing modules & high-poly CC0 Poly Haven assets first. `studio_fetch_cc0_kit_model` (low-poly kits) is strictly for explicit `lowpoly_arcade` style mode! Keep Poly Haven attribution visible where required. |
| **Characters & Mocap** | `studio_preview_char`, `studio_plan_char_anim`, `studio_fetch_motion_clip`, `studio_retarget_motion`, `studio_preview_motion` | Preview 5-angle rigs before building shots; validate motion contact sheets before packaging. |
| **Audio Beds, SFX & Mix** | `studio_generate_audio_soundscape`, `studio_align_voice_pauses`, `studio_generate_lipsync_data`, `studio_mix_audio_lufs` | Clean-room presets: `cinematic_drone`, `plucked_suspense`, `plucked_emotional`, `plucked_action`, `plucked_upbeat`, `sfx_whoosh`, `sfx_thud`, `sfx_door_slam`, `sfx_gasp`, `sfx_ding`, `sfx_boom_riser`, `sfx_static_crackle`, `sfx_rain_bed`, `sfx_splash`, `sfx_pop`, `forest_wind`, `waterfall`. Mix with `target_lufs: -14`, `lra_target: 4.5`! |
| **Audit & Visual QA** | `studio_audit_scene`, `studio_verify_keyframes` | Set `strict_director: true`, `strict_vram: true`. Set `capture_qa_sheets: true` to inspect face/mouth/hand/lip-sync/top-down sheets + explicit `timestamps` strips. Verify BOTH `16:9` (primary) and `9:16` (if dual-aspect delivery requested). |
| **Picture Lock & ZIP** | `studio_approve_picture_lock`, `studio_package_toonforge_zip` | Writes SHA-256 `picture_lock.json`, seals `release_manifest.json`, and builds fail-closed offline ToonForge ZIP bundle! |

## 3. Verified `vendor/` Module API Map (Confirm Against Live Repo)

- **Characters & Ink**: `char3d_rig.js` (`createToon3DCharacter`, `createSmoothOutlineGeo`, `getSharedInkMaterial`, `createToon3ZoneMaterial`), `hero_npc.js` (`createHeroFamilyNPC`), `toon_head_sdf.js` (`createSdfFaceHead`, `addInkOutline`, `attachPropToHandBone`).
- **Faces, Hands & Lip-Sync**: `face_pack_v2.js` (`upgradeActorFace`, `drawFaceStateToCanvas`, `EXPRESSION_PRESETS`, `computeAsymmetricBlink`), `mouth_pack.js` (`VISEME_SHAPES`, `MOUTH_EXPRESSIONS`, `drawVisemeMouth`, `drawExpressionMouth`), `lipsync_runtime.js` (`createLipSyncRuntime`, `sampleActorLipSync`, `setActiveLipSyncData`, `sampleAudioRms`), `hand_rig.js` (`upgradeActorHands`, `applyHandState`, `blendHandState`, `HAND_PRESETS`).
- **Animation Pipeline**: `anim_pipeline.js` (`buildDefaultStudioPipeline`, `evaluateActorPipeline`), `char3d_anim.js` (`solveTwoBoneLegIK`, `evaluateGait`, `sampleBeatPose`, `applyCharacterMotion`), `smooth_motion.js` (`bakeCustomActorTimeline`, `applySmoothBakedActing`, `evaluateSmoothnessQA`).
- **Diegetic UI & Signage**: `diegetic_ui.js` (`createPhoneScreenTexture`, `createShopSignTexture`, `createCastPhotoTexture`, `createNewsBroadcastTexture`, `createCalendarTexture`, `createTallyBoardTexture`, `createRulesPosterTexture`).
- **Vehicles & Props**: `vehicles3d.js` (`createProceduralVehicle`, `createProceduralBus`, `createProceduralTruck`, `createProceduralScooterOrBike`, `createProceduralMotorcycle`, `createProceduralAutoRickshaw`), `prop_sockets.js` (`createPropRoot`, `attachPropToSocket`, `applyPropStateAtTime`, `checkPropContact`, `checkUprightBowl`, `checkPropScreenFootprint`, `auditProps`).
- **Worlds & FX**: `world_enclosure.js` (`createAtmosphericSkyDome`, `applyMatchedHorizonFog`, `createUnifiedLightRig`, `createHorizonSilhouetteRing`, `scatterInstancedRing`), `room_dresser.js` (`createLivedInRoom`), `street_world.js` (`createLivingStreet`), `world_director.js` (`planWorldFromTopic`, `generateCrowdSpec`), `fx_fsm.js` (`evaluateWeatherFSM`, `validateWeatherTimeline`), `water_fx.js` (`createReflectiveWater`, `createParticleSystem`), `sky_weather.js` (`createSkyAndCloudShadows`).
- **Camera, Post & QA**: `director_cam.js` (`solveDirectedCamera`, `checkAxis180`, `computeShotScore`), `camera_rig.js` (`evaluateCameraRig`, `applyEvaluatedCamera`, `solveOTSShot`, `computeDollyZoomFov`, `computeCoCAperture`, `checkSafeZone9x16`), `camera_smooth_engine.js` (`evaluateTimeSplineC1`, `bakeUltraSmoothCameraTrack60Hz`, `computeAutoWhipBlurFromVelocity`), `multicam_sequencer.js` (`createMultiCamSequencer`, `snapCutsToBeatMarkers`), `cinema_post.js` (`createCinemaPostPipeline`, `COLOR_SCRIPTS`, `DOF_PRESETS`), `scene_validator.js` (`createSceneValidator`).

## 4. Long-Form Production Tip (`10–15 min` Scale)

For `10–15 min` videos (`18,000–27,000` frames at `30 fps`), consider organizing scenes as **modular deterministic acts/chapters** (reusing shared cast/world asset modules and rendering per-chapter chunks if Android WebView/Chromium memory demands it), then concatenating losslessly with FFmpeg and muxing the unified `-14 LUFS` master audio track! Verify seamless cut continuity and zero black frames across chapter joins.

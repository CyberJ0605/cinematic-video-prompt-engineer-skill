# Multimodal Reference Roles

Read for supplied video/audio, mixed or competing references, boards, ordered stages and blockouts. Image authority and approvals remain in `reference_first_video_workflow.md`. For source edits use generation_repair.md; for extensions use continuation_workflow.md.

## Design structural guides

Use when **creating** a board, ordered state prompts or previs plan. Choose by what is unclear: shot order → board, a hard change of state → ordered stills, intersecting paths or camera timing → previs. A single readable shot needs none by default. Distinguish a shot list (text), one board (one canvas), and separate image prompts (one per state). Respect the requested format and stop there.

1. Fix the intended video ratio, cast count, stable landmarks, light, prop ownership and axis as relevant. In an early text sketch define them as proposed, not verified. For production combinations of existing assets use Foundation and combination-image dependencies in reference_first_video_workflow.md; no approval loop for a standalone concept sketch.
2. **Board prompt:** name canvas layout, panel aspect, reading order, consistent visual treatment and count once. Honor explicit count; otherwise select the fewest distinct beats that explain setup, evidence, response and outcome. For each cell specify one frozen instant, angle/size, who is where, what is visible, sightline or hand contact, and what changed. Do not ask a single still to show a sequence of actions. Keep one character identity across cells, not copies in a single space. No captions/arrows unless requested. A sheet of multiple views of one room is not a story sequence.
3. **Ordered still prompts:** deliver standalone, identifiable prompts with common anchors and a local visible state. Use only necessary start, intermediate or end states; for a handoff distinguish offer, shared grip, release. Check that successive poses can connect in time without jumping ownership or reversing the route. Keep directions about how to interpolate outside still prompts.
4. **Previs plan:** mark start and end positions against fixed landmarks, route, pause or crossing, camera side/height and follow timing. Separate subject travel from camera travel. For a narrow path give the passing order. State what a rough guide must show and what final rendering replaces. Planning marks are not in-world content. Do not claim a video was created.

Example of two board cells: “左格：侧面中景，女子在左，信封仍压在她掌下，男人在右，手尚未碰到。右格：同轴近景，男人的拇指已压住信封右角，女子的指尖刚离开左角。” If the user wants a video from it, inspect the actual sheet and apply Structural references instead of rendering another grid.

## Structural references

Bind each active file to a subject, time/shot and controlled attributes. Exclude only plausible interference (e.g. inherit gait and timing, not the demonstrator's identity, costume, camera or soundtrack). Separate identity from start pose, layout from grade. Resolve conflicting authorities per attribute before writing; never invent uploads, active platform tags or automatic frame adherence.

- Board: state panel reading order, key beat and composition per panel, cuts versus continuous movement. Render full-frame video, not grid, borders, labels or sketch style unless requested.
- Ordered frames: map each image to an observable state and describe what moves between them. Distinguish required endpoints from approximate intermediate guides. If ordered inputs are unavailable, use shot prompts with matching boundary states.
- Blockout: select path, timing, staging, camera, cuts or light independently. Replace proxy geometry and surfaces with approved designs. Keep arrows and markers out of final inputs; if they obscure contact or motion is incomplete, request a clean guide or describe the path instead. Suggest these assets only when simpler references leave a real ambiguity.

For conversion, verify actual cell order, missing/duplicated subjects and impossible state jumps. Map cells to timed beats, not necessarily cuts: adjacent cells showing one continuous move share a shot. Supply movement and motivation between states. A required cut gets distinct before/after framing; never interpolate through a deliberate cut. A board controls coverage, not exact lens, cast appearance, grade or timing unless assigned. If the platform cannot consume a board, translate it to shot text or selected individual stills rather than treating the full grid as frame one. Keep a given clip's recorded words separate from its blocking unless both were assigned.

## Assign only needed authority

- Images control the assigned identity, costume, prop, space, look or boundary state, not every visible attribute.
- Video may provide action, camera path, rhythm, scene or sound. Select the requested dimensions; motion reference does not automatically import its performers, costumes, setting, effects, music or dialogue. If the observed action/order already supplies the desired motion, bind it concisely rather than re-choreographing the same sequence in conflicting text. Specify necessary story deltas and readable endpoints.
- Audio may provide voice identity, spoken content, delivery/accent, ambience, effects or music. Bind it to the named speaker or sound source and only the requested dimensions. A voice reference does not automatically supply its words or background music. Supplied script controls words unless the user requests reuse of the recording's speech. Resolve a material conflict instead of silently merging alternatives; preserve intended overlap and offscreen speech.

Keep supplied identifiers and user-selected mappings stable. Different speaking/visible roles need unambiguous bindings; several views of one entity remain one entity. Do not infer hidden identity, relationships or motives from appearance, filename or upload order. Inspect accessible media; distinguish sampled visual states from verified motion, and listened audio from an available audio track. Preserve explicit bindings for inaccessible media, but do not invent observations or claim verified compilation; use the main skill's dependency/provisional-draft handling.

## Activate per scene

Distinguish the reusable library from this scene's inputs. Activate only materials needed for its roles; do not add unused candidates to an already sufficient user mapping. Recommend omitting irrelevant uploads where practical. If a still-supplied asset poses likely contamination, name its narrow exclusion briefly; do not append an exhaustive unused-material list or claim text exclusions guarantee isolation. Scope bindings per shot only when authority changes.

Merge necessary role statements into the existing reference binding or scene summary, within the current prompt budget; no mandatory table or extra heading. Do not repeat static descriptions or force reference images for a video/audio-only task. No new media call or dependency on another skill is introduced.

Example, assuming inspected and selected assets:

```text
图片1锁定女主身份与服装；图片2锁定走廊布局。视频1只参考闪避步法与动作衔接，不继承人物、场景和声音；摄影机按本段分镜执行。音频1只提供女主音色，台词使用本段中文原文，不采用录音里的配乐。
```

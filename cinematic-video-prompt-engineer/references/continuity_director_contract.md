# Continuity, Reference Coverage, and Director Delivery Contract

Read this reference for continuation, multi-shot reference-driven prompts, and repairs involving cuts, geometry or coverage. It takes precedence over older examples that conflate a previous tail frame with a required opening composition.

Scope: the new-angle default and narrative headings below apply to story continuation, not to a source lead-in, same-take extension, silent hold, bounded edit or review. For those use Production routing in SKILL.md and the relevant source edge. Apply geometry, evidence and duration checks to what changes. An ongoing join needs motion continuity, not an extra 1–2 s pause. Only narrative answers use the narrative heading check; technical repairs use the repair output rules.

## 1. Tail-frame state is not an opening-frame command

Default: a previous tail frame controls story state (identity, costume, physical layout, contact, handedness, prop state, action phase and emotional residue), not the next clip's exact composition. Start a continuation with a motivated new angle and clearly differentiated shot size. Never default to “原样接续尾帧”, “准确首帧” or one second of duplicated composition before the new angle. A same-shot extension is an explicit user choice, not a synonym for “继续”. Preserve real object locations while allowing their screen coordinates to change with camera perspective.

Distinguish reference input from first-frame input. If the tool supports ordinary image references, assign the tail frame state-only authority. If it forces an input image to be the first frame, a text instruction cannot reliably make that first frame a different angle: prepare a compatible new-angle opening image, or explicitly plan to trim the generated opening and cut at the new view. Do not promise seamless pixels. Inspect actual media before claiming a join works.

### Cut audit (including the boundary between clips)

- Judge a cut by its information, perceptible framing difference and action continuity, not adjacency in a shot-size list. 全景→中景, 中景→近景 and 近景→特写 are valid when they clarify action, attention or emotion. Near-identical same-subject views need a meaningful composition/size change, roughly 30 degrees or more of horizontal angle change, or a readable action match; sound alone does not repair a visual discontinuity. Continuous reframing is not a cut. Honor any explicit user size/angle prohibition without silently granting an exception.
- Preserve world positions, the 180-degree axis and eyelines. Use the 30-degree guide for near-identical same-subject cuts, not as a mandatory relocation for every reaction, insert or reverse shot. A Dutch roll is not horizontal relocation; focal length/height can change framing but do not prove horizontal angle change when the user explicitly requires it. A new location needs readable geography, not a fabricated relative angle.
- Use environment, object or listener inserts only when they carry information, a reaction, elapsed time or a sound bridge. Do not hide a physically impossible reset with an insert.
- Budget 1–2 seconds after the last key line or completed performance beat for reaction, breath, sound decay or continued movement. Include it in total duration. For match-on-action, use flowing action handles/overlap for editing instead of freezing halfway; trim overlap so the action is not repeated on screen.
- Match-on-action specifies previous action phase, next phase, contact, direction, active hand, prop ownership and cut point. Use differentiated sizes/angles; do not restart a completed gesture.

## 2. Keep model instructions local and visible

Keep plot diagnosis and directorial rationale outside the copy-ready prompt. Inside it describe this clip's visible actions, performance, camera, sound, reference roles and necessary continuity facts. Omit future events, backstory, thematic commentary and “铺垫下一段”. A normal character reference needs no “还没有尸变”; write the required reaction and position. Replace “开始信任” alone with observable gaze, breath and voluntary contact. Do not repeat static identity and costume already supplied by references. Preserve story-critical present facts such as a removed poster or an occupied hand. Negative constraints target demonstrated or likely physical failures only, not an inventory of unrelated plot events.

## 3. Shot-first reference coverage

For a direct text-only prompt ensure the needed geometry is described, not that images exist. For reference-grounded production, design the shots before deciding the reference set. Map each important shot to available, inspected visual evidence:

| Reference role | Authority |
|---|---|
| Previous tail frame | Current story/action/prop state, not default framing |
| Main character identity/full-body | Face, hair, proportions, clothing and recurring accessories |
| Scene angle | Architecture, openings, furniture, paths and occlusion from that camera |
| Relationship/action keyframe | Critical contact, relative scale and body positions |
| Key prop/animal | Design, scale, tack or other story-critical state |

One tail frame does not prove an unseen reverse wall or hidden passage. Check each new angle, close-up and full-body action for coverage. Reuse approved references; do not generate every category automatically. If a missing view creates material geometry/identity risk, first deliver a reference-image prompt specifying its source images and roles, camera location/height/direction/shot size, fixed layout and current-state changes. Preserve world geometry, do not redesign a set to fit a shot. Say which planned shots depend on it. Inspect and reconcile the actual new image before final image-grounded compilation. Prompt-only requests do not authorize media generation; generation does not confirm a foundation for dependent combinations. Use `Foundation and combination-image dependencies` in `reference_first_video_workflow.md`. If the user explicitly asks for a full text package before assets exist, label dependent video text provisional.

Preserve user-assigned identifiers and roles. If the platform requires upload indices, map them explicitly; use upload order for otherwise unlabeled files. Do not silently swap an identity and a first frame. Conflicting earlier states do not override the latest confirmed state. A character sheet controls identity, not its pose or background. New-angle images must agree with existing doors, partitions, routes and lighting; unknown geometry is not verified evidence.

## 4. Delivery sections remain visible

Apply the current stage and presentation rules in Production routing first. Narrative workshop drafts show concise 【剧情诊断】 and 【电影化改写策略】, local to the current clip. Use the template in continuation_workflow.md for the rest, not a second continuity report. For plans, text patches, review, repair or prompt-only output keep the relevant checks internal and return exactly the requested deliverable.

## 5. Camera geometry before numeric decoration

Specify important camera positions relative to fixed landmarks, view direction, height, subject angle and movement path. For critical cuts describe horizontal angle change and axis side. Do not overload every shot with every field.

Use full-frame-equivalent focal length when perspective/subject distance matters; pair it with framing and desired spatial effect. Use aperture or a range only when depth of field serves evidence, performance or focus transfer; specify exactly which face/contact/background must be readable. Treat numeric lens/aperture values as visual intent, not guaranteed optical simulation. Do not put a critical gun hit, hand contact or route in blur merely to get a cinematic look. Skip gratuitous numeric settings for simple shots. Example: “85mm等效视角，f/2.8浅景深效果，双眼清晰，身后麻袋虚化但可辨；机位与人物眼睛等高”.

### Conditional lens and depth selection

Use this decision chain only when optics affects readability; keep the reasoning internal and print the necessary result:

1. Required evidence: identify the face, contact, full-body action or spatial relationship that must be readable in this beat.
2. Geometry: establish near/far subject positions, occlusion, usable camera distance/path and enough framing room for action endpoints. Do not use a focal-length label to solve an inaccessible camera position.
3. Framing and lens intent: choose the shot size and a compatible view from that position. Add one equivalent focal length only when it clarifies the desired spatial effect; do not prescribe a universal focal length by genre or imply that a number alone establishes perspective.
4. Clarity: decide simultaneous readability versus sequential attention. If two unequal-depth faces and a contact must be seen together, favor sufficient depth, compatible blocking or another useful view over ornamental blur. If attention transfers in time, name the focus origin, destination, trigger and readable dwell; focus transfer is not enlargement or zoom.
5. Aperture: optional calibration after clarity is decided, never a mandatory field or a guarantee of depth. Prefer `两张脸和交接手部清楚，背景出口仍可辨` when that is the important control. If user-specified shallow depth and simultaneous evidence cannot coexist in the chosen setup, first adjust authorized blocking/framing; if the hard requirements remain incompatible, identify the concrete conflict rather than promising both.
6. Movement: recheck focus and framing as people approach, separate or change level. Maintain the important face/contact through the movement. Preserve an explicit fixed-lens or locked-camera requirement; do not quietly introduce optical zoom or cuts to solve it.

## 6. Choose camera language by dramatic purpose

Read camera_movement_prompt_library.md when a move materially carries the scene. One primary camera behavior per shot, with clear start/path/end and sufficient time.

- Character POV: identify whose eyes, physical eye height, gaze target and movement; distinguish optical POV from an over-shoulder view. Do not show the observer's face in their own optical POV without a visible mirror.
- Follow/orbit: name fixed landmarks, orbit direction/extent, start/end and axis handling; it must reveal an opponent, decision or spatial relation, not circle decoratively.
- Natural handheld: small irregular body/footstep-driven motion, readable faces and contact; avoid generic violent shake masking action.
- Dutch angle: a bounded roll motivated by destabilization; state when it begins or settles. Roll is not a 30-degree horizontal camera relocation.
- Stable coverage: keep emotionally important faces still enough to read. A transition from handheld conflict to stable connection is useful when motivated. No obligation to use POV, orbit, handheld and Dutch angle in every clip.

For narrative films, audit camera variety across the scene and across clip boundaries. Flag a long locked setup when it carries only routine movement, restates established geography, or hides a meaningful change. Once geography is clear, cut on a new dramatic beat or use a motivated move. Change shot size to shift attention between layout, interaction, evidence and reaction; change angle to clarify eyeline, access or a new perspective; use a restrained follow, push, pan or tilt when revealing information or carrying action. Keep a locked hold when its duration serves performance, suspense, readable evidence or an explicit brief. Avoid fixed quotas, decorative moves and cuts that fragment continuous action. In the prompt, give each significant change a trigger, a framing or path, and a visible payoff. For example, show the entrance in a short wide shot, then cut on the approach into a closer counter angle rather than watching the entire walk from the same setup.

## Cross-shot reference and action checks

- Give every recurring character, location and critical prop one canonical prompt name from binding through action and ending state. Distinguish separate objects or instances with stable qualifiers. Keep future props, later dialogue and editorial notes outside the copy-ready block.
- Treat a rendered endpoint as stronger evidence than the draft prompt. Check the attached frame or sample the relevant video beat when possible. If unverified, state the assumed endpoint outside the prompt and avoid claiming the edit or audio was verified. Use a literal first frame only when the requested opening composition calls for it.
- Assign each image a shot-specific role. Keep required character identity and costume references in partial reshoots; a state frame or action still does not replace them. Use empty plates for topology and prop placement. If occupancy matters in that view and an empty plate repeatedly erases the performer, use an occupied framing reference showing the performer connected to the action and the prop on its support.
- An action still may establish spatial relations without prescribing a pose or hold. Specify contact before the cut and the continuing action after it. For a discard, hands descend through the cut, release in motion over the opening, and withdraw; put a reaction beat after the fall, not between lowering and release. Verify support, contact and occlusion from both the camera and character eyelines. If the required contact or sightline is blocked, reframe or move the character along a plausible path before adding prompt detail.
- During regression, distinguish a user report, sampled visual evidence, verified contact over time, and separately verified audio. Keep successful parts of a clip and patch the smallest failing shot or beat.

## Final delivery gate

Before delivering, check: delivery matches the requested stage and format; tail-frame role separated from first-frame binding; first cut and internal cuts audited; for reference-grounded work, critical shots covered by inspected references or clearly marked pending; current visible instructions without future plot leakage; readable camera geometry and purposeful lens/depth choices; moves physically grounded; actions fit real time; allow ending space appropriate to the cut, including an intentional abrupt ending or moving join. Resolve conflicts by simplifying camera/decorative detail before sacrificing physical causality, performance or continuity. Passing this gate is text validation, not proof of generated-media continuity.

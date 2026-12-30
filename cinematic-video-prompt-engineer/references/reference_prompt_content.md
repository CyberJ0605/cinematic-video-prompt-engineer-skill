# Reference Prompt Content Module

Read when writing or planning standalone image prompts or video references. Paths are relative to the skill root. The main-file route/stage rules and reference_first_video_workflow.md govern actual-image authority.

## Standalone still prompts

Treat a request for the text of a film still, keyframe or empty scene as a complete deliverable. A story, screenplay, clip duration in the source or a possible future video does not itself require a video plan. Infer the requested image type from the intended result. “空镜视频，固定拍八秒” is video. “一张空镜图的生图词” is a still. Preserve a requested storyboard sheet or other explicit layout.

- `电影剧照图` captures one expressive instant. Pick the strongest visible beat, including a climax or aftermath. A standalone portrait of a recurring lead in a scene stays a single narrative frame.
- `关键帧` establishes the specified state (opening, contact, change or outcome). For a sequence, map one visual change to each requested image. Match stable identity, wardrobe, prop design, geography and light. Preserve deliberate changes. Show the actual endpoint in a tail frame and leave movement space in a start frame when relevant.
- `空景图 / 无人场景` depicts the place without visible people by default. A scenic cutaway may concentrate on atmosphere or a detail. A reusable clean plate also needs the requested routes and work surfaces readable. Respect explicit exceptions such as distant passersby or reflections. Apply the empty constraint only to the requested views.

Use the type controls below and `cinematic_still_writing.md`. A new text-designed still or series needs no prior render, four-view card, asset inventory, confirmation or provisional label. Reuse an established project look and any relevant approved designs. When the user requires a specific real asset, follow the actual-image authority rules in `reference_first_video_workflow.md`. Missing required pixels affect only that binding. A staged production combination remains subject to foundation confirmation even if delivery is text-only. Do not force that dependency on independent concepts.

Return one independently copyable prompt per requested image in the requested language (default Chinese). Use a brief type/number label outside each block when helpful. Repeat necessary shared visual facts in each block, or bind actual supplied references by identifier and purpose. Avoid “同上”, invented uploads, grids and extra variations. For one prompt-only request return the prompt alone. Respect explicit counts, order, ratio, style, exclusions and length. Inherit a matching project ratio or use 16:9 for ordinary unspecified stills. Compose vertical views natively using `references/vertical_9x16_adaptation.md`. For an open series use the fewest distinct beats that tell the requested change.

Stop there. Omit diagnosis, strategy, asset planning, timed directions, sound cues, dialogue tracks and follow-up menus unless separately requested. A visible sign or an expression caught mid-speech can belong to a still. Text requests never trigger rendering. If both stills and video are explicitly requested, honor their order and use the existing video route for the video portion.

## Visual Reference Image Prompts

For an explicitly requested standalone board, series of states or previs plan, use Design structural guides in `references/multimodal_reference_roles.md`. Use only relevant controls below. Do not prepend a mandatory asset pack to a text concept, or present that concept as a verified production combination. When the board alone is requested, stop before video compilation.

Offer optional reference-image prompts when they help control identity, setting, costume, product, props, or atmosphere. These are for generating still images first, then using them as references with the video prompt.

For route selection, staged delivery, reference authority, static-information deduplication, and image-to-video compilation, read `references/reference_first_video_workflow.md`. The rules below define reference content; that file defines how references and video text divide control.

- Discuss alternative production paths only at a still-unresolved production choice. A standalone board, ordered states or previs plan is not such a choice.
- Do not output a complete reference set and a complete self-contained video prompt together by default. Keep the current turn scoped to the chosen production path and stage.
- Character references should stabilize identity, not look like fashion posters. Read `Reference Image Prompt Compiler` in `references/reference_first_video_workflow.md` for the character information budget. Identity/role, age range, era, facial impression, body type/posture, hair, clothing/state, dirt/wetness/injury/makeup, emotional baseline, framing and non-stylization are candidate fields, not a completeness checklist. A single-character reference must contain only that character; do not mention a child, parent, lover, enemy, partner, crowd, hand holding, hugging, protecting another person, or any other visible person.
- For principal/recurring character identity assets, read `references/character_card_prompts.md`: directly combine the text-designed identity/costume with its four-view layout; no prior portrait is required. One identity may appear in isolated panels, never as several story characters. Supporting roles, simple face-only tasks and existing satisfactory assets retain the smaller appropriate form. This card is a foundation asset and does not bypass confirmation before dependent relationship/first-frame images.
- Scene references should define usable video space with content-matched photography and light, not just inventory a room. Read `Scene photography and lighting execution` in `references/reference_first_video_workflow.md` alongside the scene information budget: select useful depth, visual emphasis, source-related light/shadow and material/color relationships while keeping entrances, action paths and planned performance zones readable. Use `无人物` for a clean plate; lighting a future action area does not add actors or a first-frame composition.
- When the same location needs reverse views or topology-sensitive coverage, read `Scene multi-view prevention` in `references/reference_first_video_workflow.md` before drafting new angles. Use only needed views; a layout sketch and numbered contact sheet are optional planning aids, not default assets.
- Key prop references should be used only when the object drives the story: old sweater, music box, letter, phone, car, sword, cup, ring.
- Choose the smallest reference set that covers required identity, space, contact and planned views. 1-2 images for simple scenes and 2-3 for some complex scenes are planning estimates, not caps. Add a distinct necessary asset when coverage requires it, reuse existing assets, and do not multiply redundant references. Distinguish the series asset library from images active in one generation; an actual tool input limit calls for compatible shot/asset batching, not silently dropping required evidence.
- For video production, keep references consistent with the video brief.
- Apply `Visual Style Integration` in `references/style_patterns.md` to the requested image asset: integrate only relevant visual qualities with its light/texture description, preserve identity and topology readability, and share the chosen look across related assets. This is not permission to add image types, change approved design, or restyle an actual selected reference.
- A requested production foundation package defaults to the needed identity, unpeopled scene and key prop references. Select relationship/two-shot or first/tail/action-frame references only when needed, after the actual constituent foundations are confirmed under `Foundation and combination-image dependencies` in `references/reference_first_video_workflow.md`. Do not output every type by default or hide a relationship inside a single-character identity image. Changed foundations require checking affected combinations before reuse.
- For continuation or split clips, update references only when the visible state changes: new costume, wet/dusty/bloody-but-non-gory state, injury, hairstyle change, new prop, new location, or a meaningfully different emotional baseline. Otherwise reuse existing references and restate only the minimum current-state anchor.

## Gaze evidence

Check separately: can the audience see the target, and can they tell who notices it? Trace head angle, eyeline, hand and competing highlights at normal viewing size. For a hidden event test why the other person cannot see it. If eye-only edits repeatedly fail, preserve identity and grade but choose a neighboring beat where posture and gesture point together. Do not silently change a locked action. If necessary separate reaction and object with an eyeline cut.

## Scene Plates and Narrative Keyframes

Use `cinematic_still_writing.md` for both standalone images and video references. For a linked video, work backward from the intended action to choose the single visible state. Internal planning must not spill multiple time beats into the image. Separate reusable design anchors from shot-specific choices.

- For a reusable scene plate, choose a viewpoint that makes the entrances, depth, and performance zones legible. Ground the look in a practical light source, its direction, what it illuminates, what stays in shadow, and how real materials carry the palette. Use foreground geometry only if it clarifies depth without hiding reusable space. Keep the plate unoccupied when its role is an empty foundation.
- For a narrative keyframe, choose where the audience is looking from and what story evidence must be visible in this instant. A doorframe, window, or mirror can convey separation or hide information, but never apply a fixed occlusion percentage. For an ensemble, organize attention around a shared event or prop and give only the relevant people distinct, believable tasks or reactions. Use material wear, air, or optical texture only when motivated by the setting and shot.
- Specify whether the selected image guides layout, first-frame composition, lighting and grade, or a combination. If it is the approved look anchor, check the actual image for light direction and softness, shadow detail, highlight behavior, palette and skin tone before compiling the video prompt. Carry forward its most important visible qualities without imposing a contradictory grade. A layout-only image need not dictate the grade. For an intentional lighting change, state when and why it happens. If the actual reference conflicts with the intended look, resolve the mismatch before generation by changing its role or replacing it, rather than asking the video prompt to fight the image.

## Reference selection examples

Illustrative choices, not minimum counts or required additions:

- Emotional close-up: character reference only.
- Dialogue or intimacy scene: character references plus scene reference if identity and space matter.
- Product/person texture film: product/person reference plus environment reference.
- Period drama: character/costume reference plus scene reference.
- Large scene: main character reference plus scene/crowd environment reference.
- Object-led memory scene: key prop reference plus scene reference.


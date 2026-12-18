# Continuation Delivery Module

Use Boundary direction for extra footage at a source edge, Continuation Workflow for a new story segment. Resolve an outstanding “继续” on an approval or delivery stage before assuming either. Apply the main skill's scope, timing and continuity rules.

## Boundary direction

Decide first whether to add time to a source or write what happens next. "下一场/续写" permits a new shot; "从原片往前补/无缝延长/只留余韵" preserves the requested boundary, not a new angle by default. “一镜到底” constrains the join only if it includes the existing footage. A requested new shot inside an extension comes AFTER the matched entry or BEFORE the matched landing.

| Added interval | Write in playback order | Do not |
|---|---|---|
| Lead-in before a clip | Work back from the actual FIRST frame and opening sound. Pick the nearest plausible starting state, perform only the missing cause, arrive with matching gesture, framing, sound and momentum. | Reverse playback, add a pause into ongoing motion, or repeat the original opening. |
| Forward extension | Start at the actual LAST state, continue an unfinished step, line or camera move at its current speed, then deliver the requested consequence. | Restart a completed action or force a new event when only duration is requested. |
| Same-take constraint, either direction | Preserve lens/perspective, travel, screen direction, contacts and acoustic space through the join; allow motivated changes within the new material. | Treat a moving boundary as a frozen pose or insert a hidden cut. |
| Hold / decay | Continue only existing breath, gaze, settling motion, ambience or reverberation. Maintain any specified silence. | New dialogue, reveals, decisions, arbitrary camera drift or a mandatory emotional turn. |

Separate requested total runtime from added duration. A 12 s clip extended **to** 15 s gets 3 s, not 15. Time the addition locally from zero; count each generated interval against its own duration and text budget. If adding both ends, label two intervals and keep the source intact. An internal replacement is a local edit, not an extension.

Inspect available boundary frames and nearby movement; audio needs actual listening. Match only relevant anchors: crop, facing, grip, contact, light, ongoing movement, emotion, speech phase and room tone. A still cannot establish velocity or sound. For a described boundary draft from the stated facts, without claiming verification. If missing facts would change the join, request the minimum missing endpoint or mark a provisional assumption. When the source and a proposed addition conflict, protect the source and identify the conflict.

Deliver only the requested added footage prompt with the join encoded; optional brief join note outside it. Without native extension support offer a matching standalone segment and trim point. For moving joins, provide action handles within budget and trim duplicated motion or syllables. Never promise a frame-perfect join.

## Continuation Workflow

Use this when the user wants the next narrative segment. Resolve “用尾帧继续” as story-state continuity unless a literal opening or same-take join is requested. Extra time on existing footage follows Boundary direction instead.

Continuation is not a new unrelated prompt. It must preserve continuity and move the story forward.

Use this template for a workshop continuation only. For a requested table, outline, patch or prompt alone return just that deliverable. Include the asset block only when using or requesting production references:

```text
【剧情诊断】
本段可见变化与时长风险：

【电影化改写策略】
表演、切点与摄影选择：

【接续判断】
上一段结尾状态：
下一段情绪推进：
连续性注意：

【参考资产状态】
沿用上一段人物/场景/道具参考：
本段衔接方式：
新增人物参考图：
新增场景参考图：
新增关键道具参考图：

【下一段最终视频提示词】
基础概括：
...
```

Rules:

- Continue from the previous segment's story state, not necessarily from the exact previous tail frame. Preserve continuity, but choose a natural bridge: different shot size/angle for continuous drama, match-on-action for unfinished movement, or a new content-timed shot group when the previous segment already has a finished mini-arc.
- Preserve identity: same character age, face, hairstyle, clothing, injury/makeup state, emotional residue, and body position when relevant.
- Preserve setting: same location layout, lighting direction, weather, time of day, color palette, important furniture/vehicles/objects, and sound bed.
- Preserve key props: phone, letter, cup, car, music box, sword, old sweater, ring, document, weapon, etc.
- For continuous novel adaptation, keep the established story state. Repeat only visible or causal anchors: make each text-only prompt self-contained; in a reference-grounded prompt bind the approved source and state only meaningful changes. Do not assume the receiving model remembers another clip.
- Emotion should progress, not restart. If the previous segment ended in shock, the next can move into denial, action, numbness, anger, or collapse; it should not replay the same discovery.
- Keep one clear throughline per clip; a longer clip can include several related beats. Apply Duration Rules in SKILL.md to each new clip, including any explicit duration override for this segment.
- In direct video mode, introduce any new person, place, costume or prop in the clip text; never force an image stage. For reference-first work check existing coverage before proposing a new asset. A changed state needs a separate image only when a recurring fact or important view cannot be held with current material. Keep the latest confirmed state, even when the tail frame is not a bound input.
- In continuous-short-film mode, maintain an internal character bible and scene continuity sheet with an anchor budget: keep 4-6 stable identity anchors for the main character, 3-5 for an important supporting character, 4-6 spatial/light anchors for each recurring scene, and 1-2 group-level anchors for background people. Track temporary story state separately, including held/placed props, missing accessories, wetness/injury, body position, travel direction, voice condition, and emotional residue. Causally necessary state overrides the numeric budget. Repeat only the anchors visible or relevant in the current shot; when the prompt becomes crowded, remove decorative identity detail before action causality, spatial direction, prop state, key dialogue, or the ending reaction. Print compact bible/sheet versions only when they help the user generate multiple segments consistently.
- Resolve “继续” against the pending stage first: approval, the next batch, the next supplied story beat, then free continuation only when authorized. If a faithful adaptation has exhausted the supplied text, request the next passage rather than inventing an ending. Never imply approval of unseen assets.
- Apply the main Duration Rules to each new clip.


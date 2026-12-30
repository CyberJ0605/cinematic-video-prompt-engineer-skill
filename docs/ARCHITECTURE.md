# 架构与维护指南

[回到首页](../README.md) · [更新历史](CHANGELOG.md) · [免安装轻量版](../PROMPT_VERSION.md)

## 哪些文件决定输出

安装时保留整个 [cinematic-video-prompt-engineer/](../cinematic-video-prompt-engineer/) 目录。主包能独立工作，参考库是包内文档，不需要把每个文件安装成独立技能。首页、案例视频、通用提示词和本目录只供读者使用，不参与主包运行。

- [SKILL.md](../cinematic-video-prompt-engineer/SKILL.md) 是入口。先判断用户现在要什么，再选择制作路径与详略，最后按需查阅参考章节。默认流程、时长、交付条件与显式更新均以这里为准。
- [agents/openai.yaml](../cinematic-video-prompt-engineer/agents/openai.yaml) 提供宿主展示信息和默认提示，不存放创作规则。
- [scripts/read_sections.py](../cinematic-video-prompt-engineer/scripts/read_sections.py) 是可选的章节读取器。没有 Python 时可按标题直接阅读 Markdown。

## 如何决定下一步

1. **先定交付范围。** “先诊断，等我确认”只交付诊断与策略；“先诊断再写提示词”在同一轮完成。只做审稿、素材规划或成片复盘时，不追加整套创作输出。
2. **按交付物决定是否进入视频流程。** 独立剧照、关键帧、空景图提示词逐张交付。用户明确要求成图时，按当前助手的生图能力处理。 直接视频要让单段提示词独立可用。参考图优先时，先补齐缺少的基础图，再根据选定的实图安排关系图、关键帧或视频。已选定且可读的图不重复确认；还没看到实图的依赖稿只能标为草案。
3. **按任务查规则。** 只加载需要的章节。要求“只给成品”可以省略分析，不能跳过素材核对、时长检查或用户保留的确认步骤。文字请求不等于授权生成媒体。
4. **用实际结果接片。** 例如剧本写“收起车票”，但选定尾帧上票还在右手。下一段要从右手持票开始，或先修正前段；不能让车票在切镜后自行消失。

## 按问题找参考文件

| 问题 | 先看哪里 |
| --- | --- |
| 输出格式、常用镜头与导演专项怎么选？ | [输出与风格](../cinematic-video-prompt-engineer/references/style_patterns.md)、[导演模块](../cinematic-video-prompt-engineer/references/director_modules.md) |
| 怎么把心理动机写成表演和运镜？ | [情绪表演](../cinematic-video-prompt-engineer/references/emotion_performance_prompt_library.md)、[运镜](../cinematic-video-prompt-engineer/references/camera_movement_prompt_library.md) |
| 不切镜怎样交代表情变化？追逐时如何保持空间清晰？ | [一镜到底](../cinematic-video-prompt-engineer/references/one_take_emotional_coverage.md)、[追逐动作](../cinematic-video-prompt-engineer/references/chase_action_coverage.md) |
| 只想生成电影剧照、关键帧或空景图，如何写？ | [静帧写法与示例](../cinematic-video-prompt-engineer/references/cinematic_still_writing.md)、[独立生图词交付规则](../cinematic-video-prompt-engineer/references/reference_prompt_content.md#standalone-still-prompts) |
| 先做哪些图？角色、环境和道具怎么写？ | [参考图优先流程](../cinematic-video-prompt-engineer/references/reference_first_video_workflow.md)、[图片提示词](../cinematic-video-prompt-engineer/references/reference_prompt_content.md)、[角色卡](../cinematic-video-prompt-engineer/references/character_card_prompts.md) |
| 图、视频、声音分别约束什么？怎么改竖屏？ | [多模态参考分工](../cinematic-video-prompt-engineer/references/multimodal_reference_roles.md)、[9:16 适配](../cinematic-video-prompt-engineer/references/vertical_9x16_adaptation.md) |
| 补前段、延长尾部和写下一场有什么区别？ | [续写流程](../cinematic-video-prompt-engineer/references/continuation_workflow.md)、[连续性与导演交付](../cinematic-video-prompt-engineer/references/continuity_director_contract.md) |
| 成片出错应改提示词、素材还是剪辑？ | [制作复盘与交接](../cinematic-video-prompt-engineer/references/production_review.md)定位首次偏差，[生成返修](../cinematic-video-prompt-engineer/references/generation_repair.md)设计改法与复查 |
| 改完规则怎样复测？ | [评测用例](../cinematic-video-prompt-engineer/references/evaluation_cases.md)、[实测输入](../cinematic-video-prompt-engineer/references/field_validation_inputs.md)、[实测检查点](../cinematic-video-prompt-engineer/references/field_validation_probes.md)，仅供维护时选用 |

### 表演问题从哪里开始

- **写新表演**：从情绪表演库的“表演力度与过程”选择适合的变化，再用导演模块的 `Acting coverage` 检查景别、视线、声音与可见动作。只写一拍时不扩成整场。
- **审已有文字**：查 [创作规则库](../cinematic-video-prompt-engineer/references/style_patterns.md) 的 `Acting draft audit`，从具体措辞判断误读风险，不把风险当成成片事实。
- **看已有成片**：在生成返修中先查 `Take diagnosis` 和 `Acting diagnosis`，区分反应、拍摄和剪辑问题。需要对照试拍时再查 `Trial design` 和 `Acting calibration`。维护时可按评测用例中的 `Acting regressions (v2.2)` 复查。

例如排查一句对白错配，可在仓库根目录列出复盘章节，再只读归因部分：

```sh
python cinematic-video-prompt-engineer/scripts/read_sections.py references/production_review.md --list
python cinematic-video-prompt-engineer/scripts/read_sections.py references/production_review.md --section "Attribute a failure"
```

先核对实际提交的说话人标记和声音绑定，再比较生成原片与导出片。原片正确、导出片才错位时，优先检查剪辑音轨。若只有截图，不能断言声音出了问题。

## 修改与验证

- **改共用行为**：先看入口的 `Production routing`、`Duration Rules` 和 `Output Format`，再检查受影响的参考章节与示例。例：“全片 60 秒”默认按每段最长 30 秒规划；“单段 60 秒”用一条时间轴；只有“一镜到底”禁止切镜。提示词长度按实际单段时长计算，不代表平台一定能一次生成。
- **改专项能力**：优先改对应参考文件。只有需要改变触发条件或交付边界时才同步改入口。用一个应该启用、一个不应启用的案例复查，分开记录文字检查与真实生成结果。
- **改通用版**：用空白对话单独粘贴测试，不依赖主包文件、脚本或安装环境。只保留常用决策和可执行写法，避免把专业库整段复制进去。
- **发布前**：核对主包与首页的工作流、用法、安装更新、版本号和案例链接。首页只列最近三次真实发布，完整记录写入 [CHANGELOG.md](CHANGELOG.md)。文档维护不单独虚构技能版本。

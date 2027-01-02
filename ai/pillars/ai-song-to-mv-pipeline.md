---
id: "pillars/ai-song-to-mv-pipeline"
site: "ai"
cat: "L"
title: "从主题卡到成片：本地 AI 歌曲与 MV 的七步管线"
title_en: "From Theme Card to Finished MV: A Seven-Step Local AI Song and Video Pipeline"
summary: "从主题卡、同题生成、QA、歌词门禁到 MV 分镜、字幕对齐与打包发布的完整管线。"
summary_en: "An end-to-end theme card, same-brief generation, QA, lyric gate, MV keyframes, caption alignment and release pipeline."
level: "page"
tags:
  - "AI音乐"
  - "MV"
  - "管线"
  - "QA"
  - "歌词门禁"
tags_en:
  - "AI music"
  - "music video"
  - "pipeline"
  - "QA"
  - "lyric gate"
alias:
  - "AI 歌曲管线"
  - "AI MV 制作流程"
  - "S0-S6 管线"
  - "AI song pipeline"
order: 1104
links:
  - "[[glossary:mastering]]"
  - "[[glossary:true-peak]]"
  - "[[glossary:sync-license]]"
sources:
  - "https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline"
  - "https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/core/qa_audio.py"
  - "https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/core/mv_worker.py"
  - "https://studio.midicn.com/"
updated: 2027-01-02
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
content_type: article
---

::: zh
把 AI 音乐做成一首能发布的歌，难点很少在“生成”按钮本身。真正决定成品率的，是有没有一条**从主题卡到成片、每一步都有输入输出和硬门禁**的管线。midicn Studio 的 S0–S6 流程就是为此设计的：它不追求让模型自由发挥，而是把该锁的变量锁死，把该留的记录留全，再让多个模型在同一条跑道上比较。

本文按七个阶段说明每一步做什么、产出什么、哪些地方最容易翻车，以及如何把音频、字幕与画面合成一支可交付的 MV。Studio 的规则原文见[AI 音乐工坊的 S0–S6 流程与硬门禁](../../studio/how-it-works/)。

## S0：主题卡与歌词，先把题目写清楚

一切从一张主题卡开始。主题卡不只写“来一首好听的歌”，而是锁定七个维度：主题与场景、音乐风格、情绪弧线、曲式结构、速度与调性、时长与是否循环、画面方向。人声主题再配一份歌词，器乐主题配一份 master brief。主题卡与歌词是后面所有模型共享的同一道题，任何模型都不允许单独改题。

主题卡还要写 seed、BPM、调性、请求时长和循环要求。这些参数不是装饰：它们保证同题对比时差异来自模型，而不是来自随机数。歌词则要经过可唱性检查——每行不要塞太满、句尾留换气、押韵自然；否则再好的模型也只能把句子唱得含糊。

**本步产出**：`theme.json`、`lyrics.txt` 或 `master brief`、画面方向说明。

## S1：提示词编译，把一首歌拆成可执行约束

同一张主题卡会被编译成各模型入口的提示词。提示词不是把“史诗、震撼、高级感”堆在一起，而是分成可执行的层次：**风格与年代、主奏乐器与人声类型、节奏与律动、情绪推进、段落结构、混音气质、禁止项**。所有模型拿到语义等价的提示词，不在某个模型的提示词里偷偷加料。

这一步还要固定负面约束：不要削波、不要突然截断、不要人声忽远忽近、不要未授权的歌手音色模仿。提示词与参数一起进入任务记录，后续复现时才能知道当时到底给了什么。

**本步产出**：`prompts/master.md` 与各模型入口的编译结果。

## S2：同题生成，让模型在同一张跑道上比赛

同题生成阶段按主题需要选择多个模型，同一组 BPM、调性、时长、seed 与歌词原样传入。模型原生采样率可能不同，但在母带阶段统一到同一规格再比较。每个模型至少保留一个可复现版本；人声主题通常会生成 3 个或更多模型版本，形成对比。

这个阶段最忌讳“边听边改题”：听到某版主歌好就单独给它改歌词，最终无法比较。正确做法是先按主题卡跑完一轮，记录每个版本的模型、权重哈希、seed、耗时与输出路径，再进入下一阶段。

**本步产出**：各模型候选音频、参数与耗时记录、原始输出哈希。

## S3：客观 QA 与歌词门禁，先挡掉坏结果

客观 QA 不评价“好不好听”，它负责挡掉明显不可交付的坏结果：是否削波、是否有长段静音、是否突然截断、响度与真峰值是否异常、动态是否离谱、采样率与声道是否符合交付规格。Studio 的 QA 把这些问题做成硬门禁：不过门禁的版本不进入排名，也不进入公开包。

人声主题还要过歌词门禁：用本地 ASR 把唱出的内容逐行转写，与歌词原文比对，检查漏唱、错唱与整段跳过。为什么必须做？因为旋律好听会让人自动忽略“第二段其实没唱”；这类问题在手机外放上不明显，戴耳机或看字幕就露馅。**歌词完整度不过关，音色再好也只能算半成品。**

**本步产出**：`qa.json`、歌词核对结果、门禁判定（PASS 或阻断原因）。

## S4：人工复听与首选，不让分数替耳朵做决定

通过硬门禁的版本才进入人工复听。复听建议盲听：隐藏模型名与分数，请不参与生产的人按题面贴合、旋律与编曲、人声可懂度、完成度四个维度比较。代理评分与客观指标可以帮助排序和发现退化，但它们对风格差异不敏感，不能代替听感判断。

Studio 把“自动首选”和“公开首选”分开：自动首选可以按评分规则产生，公开首选必须经人工确认。遇到歌词未唱全、风格偏离或明显拼接感的版本，即使分数高也不应公开为最佳。要把理由写进评审记录，而不是只留一个结果。

**本步产出**：`review/compare`、`review/best-pick`、首选与退回理由。

## S5：MV 分镜、关键帧与逐字字幕

MV 不是把动态波形铺在封面上。一个可交付的 MV 管线至少包含五件事：

1. **分镜脚本**：按歌词段落拆镜头，每个镜头写时长、场景、人物、动作与情绪；镜头不要太长，避免单一画面拖满全曲。
2. **关键帧**：每个镜头先出定妆关键帧，确认人物、服装、场景连续性，再进入图生视频；人物一致性靠统一设定与逐镜核对，而不是靠运气。
3. **视频片段**：按分镜生成或剪辑每段素材，记录每个片段的来源、提示词与模型；不满足的镜头重做，不拿不相关画面凑时长。
4. **歌词对齐**：字幕必须与唱出的每一句同起同落；有条件的用音频对齐与逐句人工复核，至少做到时间轴不整体偏移、不漏句、不把上一句留在下一句画面里。
5. **合成与验收**：统一分辨率、帧率与音频，检查口型或节奏点、字幕可读性、片头片尾与音量；导出前看一遍全片，不只抽看截图。

**本步产出**：`mv/storyboard`、`mv/keyframes`、`mv/shots`、`mv/final`、`mv/qa.json`。

## S6：打包、台账与发布，把“可复现”交给下一个人

最后一步是把能发的东西和能证明它的东西一起打包：

- 公开音频包：只放许可状态为开放的曲目，附许可与署名说明；待复核或未通过的曲目不混入公开包。
- MV 包与封面、字幕文件。
- 生产台账：主题、模型、权重哈希、seed、参数、QA、评审、首选、许可快照与文件哈希。
- 下载清单与校验和：让别人下载后能确认文件没有损坏。
- 发布页与内容副产品：同题多模型对比报告、失败修复记录、Prompt／参数／seed 笔记。

**本步产出**：Release 包、sha256 清单、台账审计结果与发布说明。

## 七个阶段里最常见的翻车点

- **先做歌再想许可**：生成几十首后才发现服务条款不允许，返工成本最高；把许可核对放在 S0 前。
- **主题卡太松**：BPM、调性与情绪都没写，模型只能靠猜，结果无法比较也无法复现。
- **只看前 20 秒**：副歌塌、结尾截断、第二段漏唱都在后半段；QA 与复听必须覆盖全程。
- **跳过歌词核对**：人声主题最容易被旋律骗过，逐行核对是硬门禁而不是加分项。
- **MV 字幕整体偏移**：导完才发现口型不对，原因通常是帧率或音频起点不一致；先对齐时间轴再合成。
- **公开包混入待复核曲目**：许可状态与发布口径没对齐，给后续分发埋雷。

## 常见问题

### 一个人做完整管线，最短可以压缩到几步？

最少可以压成“主题卡与歌词 → 生成 → QA 与歌词门禁 → 人工复听 → 打包”五步；MV 另算。不要省略 QA、歌词核对与许可记录，这三项是交付质量与合规的底线。

### 为什么自动首选和公开首选可能不一样？

自动首选依据评分与硬门禁产生，公开首选还要过人工复听与许可确认。评分高但歌词没唱全、风格偏题或听感有明显拼接感的版本，不应作为公开最佳。

### MV 的歌词字幕必须用自动识别吗？

不必须，但必须有逐句对齐的验收。自动对齐可以提高效率，仍需人工抽查每段起止时间；没有可靠对齐工具时，按段落手动打轴也比“整段字幕挂全程”强。

## 相关阅读

- [AI 音乐商用许可总览](../ai-music-commercial-license/)：先确认能不能按你的方式发布。
- [AI 歌词与提示词手册](../ai-lyrics-prompting-playbook/)：把主题卡变成稳定的输入。
- [AI 混音与质量验收](../ai-music-mixing-qa/)：S3 与 S4 的具体做法。

### 关联条目

[[glossary:mastering]]、[[glossary:true-peak]]、[[glossary:sync-license]]
:::

::: en
Making AI music release-ready is rarely about the generate button. It is about a pipeline with clear inputs, outputs and hard gates from theme card to finished MV. Studio's S0–S6 process locks variables that should not change, keeps a full record, and compares models on the same track.

## S0: theme card and lyrics

Lock topic and scene, genre, emotional arc, form, tempo and key, duration and loop, and visual direction. Vocal themes get one shared lyric sheet; instrumental themes get a master brief. Include seed, BPM, key and requested duration. Check that lyric lines are singable and leave room to breathe.

## S1: prompt compilation

Compile the card into equivalent prompts for each model: genre and era, lead instruments and vocal type, groove, emotional progression, section structure, mix character and prohibitions. Do not secretly add favours for one model. Record prompts and parameters.

## S2: same-brief generation

Pass the same BPM, key, duration, seed and lyrics to every candidate. Keep at least one reproducible version per model. Do not change the brief midway; otherwise the comparison is meaningless.

## S3: objective QA and lyric gate

Reject clipping, long silences, truncation, abnormal loudness or true peak, and wrong sample rate or channels. For vocal tracks, transcribe with local ASR and compare line by line with the lyric sheet. A beautiful melody does not excuse an unsung verse.

## S4: human review and public pick

Blind-listen without model names or scores. Compare brief fit, melody and arrangement, vocal intelligibility and completion. Keep automated and public picks separate; the public pick requires human confirmation and licence status.

## S5: MV storyboard, keyframes and captions

Write a shot-by-shot storyboard, create a keyframe for every shot to check character and scene continuity, generate or edit clips, align captions line by line with the sung audio, then composite and verify the full video. Check frame rate, audio start offset, readability and loudness before export.

## S6: packaging and ledger

Publish only open-licensed audio in the public bundle, with attribution and licence notes. Include the MV, cover and subtitle files, production ledger, licence snapshots, checksums and companion notes such as model comparisons, failure fixes and prompt/seed notes.

## Common failure points

Thinking about licences after generating; vague theme cards; judging only the first 20 seconds; skipping lyric verification; globally offset captions; and mixing pending-review tracks into public bundles.

## FAQ

### What is the shortest solo version of the pipeline?

Theme card and lyrics, generation, QA plus lyric gate, human review, packaging — with MV as a separate track. Never remove QA, lyric checks or licence records.

### Why can automated and public picks differ?

Automated picks follow scores and gates; public picks also require human listening and licence confirmation.

### Do MV captions need automatic alignment?

No, but every line must be verified. Automatic alignment speeds up the work; manual spot checks remain necessary.

## Related reading

- [AI music commercial licensing](../ai-music-commercial-license/)
- [AI lyrics and prompting playbook](../ai-lyrics-prompting-playbook/)
- [AI mixing and quality assurance](../ai-music-mixing-qa/)
:::

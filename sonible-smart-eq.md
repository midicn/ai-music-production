---
id: sonible-smart-eq
site: prod
cat: C
order: 400
title: smart:EQ
title_en: sonible smart:EQ
summary: 按素材类型分析并给出起始曲线，哪些频段该留仍由人决定。
summary_en: It analyses the material and proposes a starting curve; a person still decides which bands should stay.
level: standard
tags: [插件, 均衡, 智能均衡, 混音]
tags_en: [plugin, EQ, smart EQ, mixing]
alias: [smart:EQ, sonible smart EQ, 智能均衡, smart EQ]
links:
  - "[[glossary:eq]]"
  - "[[glossary:dynamic-eq]]"
  - "[[glossary:plugin]]"
  - "[[glossary:mixdown]]"
instances:
  - groove-001086 | 86 BPM 嘻哈鼓循环，低频与踩镲的比例适合检验自动曲线（C1）
  - atepp-001115 | 肖邦第一叙事曲，钢琴低音区厚，自动衰减容易削掉琴体（C1）
  - musicnet-000067 | 弦乐四重奏四件乐器挤在中频，最适合看 group 怎么分空间（C1）
  - groove-000000 | 138 BPM 放克鼓组，军鼓与踩镲的瞬态不能被抹平（C1）
sources:
  - sonible 官方 smart:EQ 4 产品页与用户手册，profile、smart:filter 与 group 说明（产品文档）
  - sonible 官方教程，smart:EQ 在混音与母带中的用法（厂商资料）
  - Sound on Sound 对 sonible smart 系列的公开评测（行业媒体）
updated: 2026-12-18
tool_kind: plugin
tool_vendor: sonible
tool_form: 插件（VST3 / AU / AAX）
tool_platforms: [macOS, Windows]
tool_price: 买断（单插件与套装分档，以官方为准）
tool_jobs: [混音, 母带, 现场]
tool_verified: 2026-10-31
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 它先给一条曲线

把 smart:EQ 挂上轨道，选一个 profile，播几秒素材，它会分析频谱并给出一条起始曲线。这条曲线解决的是“从哪开始”，不是“最终该是什么样”。直接接受，通常得到一个没有明显毛病、也没有特点的声音。

## 三块功能各管什么

| 功能 | 做什么 | 适合 | 注意 |
|---|---|---|---|
| profile 分析 | 按素材类型给出起始曲线 | 陌生素材、快速起步 | 类型选错，曲线方向就错 |
| smart:filter | 让频段随信号强弱动作 | 随段落变化的堆积 | 范围过大像两套 EQ |
| group | 多条轨道一起比较、分配频段 | 鼓组、人声与伴奏 | 轨道角色要先分清楚 |

profile 的选项按人声、鼓、贝斯、钢琴、弦乐等类型划分；选错类型比不选更糟，曲线会朝错误方向修。group 模式把几条轨道放在同一张频谱上，按重要性互相让位，前提是每条轨道的角色已经明确。

## 放在工作流的哪个位置

混音前段用它做清理：修掉录音里固定的共振，给陌生素材一个可用的起点。中段用它做 group 平衡：鼓组内部、人声与伴奏之间，让掩蔽关系先成立。母带前不建议再叠一层自动曲线，除非清楚它要解决什么；母带阶段的每一次宽频提升，都会改变整张专辑的平衡。

## 上手先学什么

先学 profile 与素材类型的对应，再学 smart:filter 的阈值与范围，最后学 group 里谁让谁。配合“均衡器”“动态均衡”“插件格式”三篇读；需要手动精修时，仍要回到参量均衡。

## 哪些判断不能交给它

- 自动曲线不知道歌曲风格，也不知道这一段该不该亮
- 对白、样本与电子音色的 profile 判断常失准，先试听再决定
- group 的分配基于分析时的那几秒，段落一变就要重看
- 动态频段开得太宽，弱奏与强奏会像两版混音
- 它不替代声源与话筒位置，录音里的问题仍要回到录音解决

## 读者前提与学习目标

读前你需要知道参量均衡的一条频段由频率、增益与宽度组成，也大致明白掩蔽是怎么发生的；静态与动态均衡的区别不清楚时，先看这里的均衡器与动态均衡两篇。学完这篇，你应该能回答：起始曲线在什么阶段值得用、在什么阶段要关掉；怎么按素材选 profile；以及怎么用 group 让几条轨互相让位而不破坏角色。文中数值都是起点或示例。

```image
{"src":"assets/images/prod-sonible-smart-eq.svg","alt":"smart:EQ 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for sonible smart:EQ: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先明确用途：清理固定共振、做 group 平衡，还是最后微调；这个工具主要放在前两段。
2. 选与素材类型匹配的 profile，拿不准时宁可不选；播几秒让分析跑完。
3. 先接受起始曲线，再逐段旁通，听哪一段修得对、哪一段削掉了该留的东西。
4. 对随段落变化的堆积开 smart:filter，起点取小范围，先看阈值落在哪里。
5. 用 group 前先给每条轨定角色，再把鼓组内部或人声与伴奏放到同一张图上比较。
6. 编曲或段落变了要重新分析，别把旧曲线硬套在新段落上。
7. 需要精确修一个点时回到参量均衡，并把自动曲线旁通作为对照。

## 具体案例

用 groove-001086（86 BPM 嘻哈鼓循环）检验自动曲线：低频与踩镲的比例清楚，先听曲线先削哪一段，再判断该不该留。用 atepp-001115（肖邦第一叙事曲）检查削削的边界：钢琴低音区厚，自动衰减容易连琴体一起削掉，重点听低音还在不在。用 musicnet-000067（弦乐四重奏）试 group：四件乐器挤在中频，看谁给谁让位。用 groove-000000（138 BPM 放克鼓组）检查动态段：军鼓与踩镲的瞬态不能被抹平，听起音是否被吃掉。四首都在实例清单里，可逐条回放复核。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 选对 profile | 曲线方向合理、少做无用功 | 换一个错 profile 对比 |
| 旁通自动曲线 | 听出它到底改了什么 | 等响 A/B |
| 收窄 smart:filter 范围 | 强弱段差别变小 | 听同一段的弱奏与强奏 |
| group 里重排角色 | 中频拥挤减轻 | 逐轨 solo 后再合起来 |
| 回到参量均衡 | 单点修得更准 | 与自动曲线对照 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 曲线越修越怪 | profile 选错 | 重选或不用 profile |
| 钢琴低音变薄 | 自动衰减削掉琴体 | 限制该频段或旁通该段 |
| 弱奏强奏像两版混音 | 动态频段范围太宽 | 收窄范围、看阈值 |
| group 让错对象 | 轨道角色没先定清 | 先标角色再分析 |
| 换段落后平衡又乱 | 分析来自旧几秒 | 重新分析一遍 |
| 母带后整体失衡 | 母带前又叠自动曲线 | 撤掉，回到混音阶段解决 |

## 练习与验收标准

练习一：在 groove-001086 上选对 profile 并接受起始曲线，验收：低频与踩镲都还在，自动衰减没有削掉鼓的骨架。练习二：在 atepp-001115 上对照自动曲线与参量均衡，验收：低音区的琴体厚度能保住。练习三：在 musicnet-000067 上用 group 排一次角色，验收：四件乐器中频不再互相盖住，且 solo 时各自仍成立。三项通过，才算把自动曲线用成起点。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","G3","C4","E4","G4"],"label":"低音区偏厚的和弦","label_en":"A chord with a thick low end","hint":"先听低音区的堆积，再想自动曲线会先削哪一段、你又想留下哪一段","hint_en":"Hear the low-mid build-up, then guess which band the auto curve cuts first and which you would keep"}
```

## 相关条目

进一步对照：[[glossary:eq]]、[[glossary:dynamic-eq]]、[[glossary:plugin]]、[[glossary:mixdown]]。
:::

::: en
## It starts with a curve

Load smart:EQ on a track, choose a profile and play a few seconds. The plug-in analyses the spectrum and proposes a starting curve. That curve answers "where do I begin", not "what should this become". Accept it untouched and you usually get a sound with no obvious faults and no character.

## Three parts, three jobs

| Part | What it does | Good for | Watch out |
|---|---|---|---|
| Profile analysis | Proposes a start curve by material type | Unknown material, quick setup | A wrong type sends the curve the wrong way |
| smart:filter | Moves a band with signal level | Build-up that changes by section | Too wide a range sounds like two EQs |
| Group | Compares tracks and shares out bands | Drums, vocal against backing | Roles must be clear before grouping |

Profiles are organised by material: voice, drums, bass, piano, strings and so on. A wrong profile is worse than none, because the curve corrects in the wrong direction. Group mode places several tracks on one spectrum and makes them yield to one another by importance, which only works once each track's role is settled.

## Where it belongs in the chain

Use it early in a mix to clean up: remove a fixed resonance from a recording, or give unfamiliar material a usable starting point. Use it mid-chain for group balance, inside a drum kit or between vocal and backing, so masking is addressed before fader moves. Do not stack another automatic curve just before mastering unless you know what it is meant to solve; every broad boost at that stage changes the balance of the whole album.

## What to learn first

Learn how profiles map to material types, then the threshold and range of smart:filter, then who yields to whom inside a group. Read it alongside the pages on EQ, dynamic EQ and plug-in formats; when a fix needs precision, return to a parametric EQ.

## Judgements not to hand over

- The curve does not know the genre or whether this section should be bright
- Profiles misread dialogue, samples and electronic timbres; audition first
- Group decisions come from the seconds analysed, and change when the arrangement does
- A dynamic band set too wide makes quiet and loud passages sound like two mixes
- It cannot replace source and microphone placement; recording faults go back to recording

## Reader prerequisites and learning goals

Before reading, you should know that a parametric EQ band is built from frequency, gain and width, and have a rough sense of masking. If static and dynamic EQ are unfamiliar, read the EQ and dynamic EQ pages first. By the end you should be able to answer: at which stage a starting curve helps and at which stage it should be bypassed; how to choose a profile from the material; and how to use group so tracks yield to one another without losing their roles. All values are starting points or examples.

## Executable steps

1. Decide the purpose first: cleaning a fixed resonance, group balance, or a final tweak. This tool belongs mainly in the first two.
2. Choose a profile matching the material; if unsure, use none. Play a few seconds and let the analysis finish.
3. Accept the starting curve, then bypass band by band to hear what it fixed and what it took away.
4. For build-up that changes by section, enable smart:filter with a small range as the starting point and check where the threshold sits.
5. Before using group, assign a role to each track, then compare the drum kit or vocal against backing on one spectrum.
6. Re-analyse when the arrangement or section changes instead of forcing an old curve onto new material.
7. When one precise point needs fixing, return to a parametric EQ and keep the auto curve bypassed as a reference.

## Concrete cases

Use groove-001086 (an 86 BPM hip-hop loop) to test the auto curve: low end and hi-hats are clearly proportioned, so hear which band it cuts first and decide whether to keep it. Use atepp-001115 (Chopin's First Ballade) for the limit of cutting: the piano's low register is thick and an automatic cut can remove the body with it, so listen for whether the low end survives. Use musicnet-000067 (a string quartet) for group: four instruments crowd the mids, so watch who yields to whom. Use groove-000000 (a 138 BPM funk kit) for the dynamic band: snare and hat transients must not be smoothed away, so listen for softened attacks. All four tracks are in the instance list and can be replayed.

```image
{"src":"assets/images/prod-sonible-smart-eq-en.svg","alt":"smart:EQ 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for sonible smart:EQ: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| Right profile | Sensible curve, less wasted work | Compare against a wrong profile |
| Auto curve bypassed | You hear what it actually changed | A/B at matched loudness |
| Narrower smart:filter range | Less difference between quiet and loud | Hear the same passage twice |
| Roles reassigned in group | Less midrange crowding | Solo tracks, then compare the whole |
| Return to parametric EQ | A single point is fixed more precisely | Compare against the auto curve |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The curve makes things worse | Wrong profile | Choose again, or use none |
| Piano low end thins out | Automatic cut removed the body | Limit that band or bypass it |
| Quiet and loud sound like two mixes | Dynamic band range too wide | Narrow the range and check the threshold |
| Group makes the wrong track yield | Roles were never assigned | Mark roles before analysis |
| Balance drifts after a section change | Analysis came from older seconds | Re-analyse |
| Album balance shifts after mastering | Another auto curve near mastering | Remove it and solve the issue in the mix |

## Exercises and acceptance criteria

Exercise one: pick the right profile on groove-001086 and accept the start curve. Pass when low end and hats survive and the kit's skeleton is intact. Exercise two: compare the auto curve with a parametric EQ on atepp-001115. Pass when the body of the low register is preserved. Exercise three: assign roles in group on musicnet-000067. Pass when the four instruments no longer mask one another and each still holds up in solo. All three mean the auto curve has become a starting point.

## Related entries

See also: [[glossary:eq]], [[glossary:dynamic-eq]], [[glossary:plugin]], [[glossary:mixdown]].
:::

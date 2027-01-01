---
id: stems-delivery
site: prod
cat: A1
title: Stems 交付
title_en: Delivering Stems
summary: 按约定把混音拆成若干组音频，交给母带、影视或现场使用。
summary_en: Splitting a mix into agreed groups of audio for mastering, film or live use, with formats and names that others can actually work with.
level: standard
tags: [交付, Stems, 工作流]
tags_en: [delivery, stems, workflow]
alias: [Stems, 分轨交付, 分组导出, stems delivery]
links:
  - "[[glossary:stems]]"
  - "[[glossary:bus]]"
  - "[[glossary:bit-depth]]"
instances:
  - pdmx-000407 | 《春》的合奏层次清楚，适合练按乐器组拆 stems
  - oga-000004 | 游戏战斗曲分层明显，交付时可按鼓、低音与旋律拆组
  - groove-000010 | 放克鼓循环的时值与力度层次，适合练分组的命名与对齐
sources:
  - https://help.ableton.com/hc/en-us/articles/360000843404-Importing-and-exporting-stems
  - https://www.ableton.com/en/manual/managing-files-and-sets/
  - Stems 与分轨、总线的区别，对照影视声音与母带交付惯例整理。
  - 48 kHz、24 bit 与等长起点等交付惯例（后期交付规范）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
Stems 是按约定拆开的几组音频，每一组可以独立调整，合起来又接近原来的混音。它不是分轨，也不是随便导出的几条总线。

## 为什么会用到

母带师要单独修鼓，影视混音要压对白下的音乐，游戏要按场景切换层次。给对方一条立体声混音不够用，给几十条分轨又太重。

## 为什么这样有效

Stems 通常按乐器组拆，比如鼓、贝斯、吉他、键盘、人声、效果。所有 stem 同时播放应接近混音，所以处理要提前分配好。文件从同一时间点开始，等长，采样率与位深统一，命名清楚。

## 参数与取舍

先按接收方要求确定分组、采样率、位深与处理版本，不把 48 kHz、24 bit 当作唯一标准。所有文件使用同一起点与完整尾音范围，关闭逐条归一化，并附立体声参考混音。说明返回效果、组总线和主总线处理怎样分配；经过压缩、限制或饱和等非线性总线处理时，逐组独立导出再相加未必能精确重建原混音。

## 耳朵要抓的点

先逐个 solo，再全放，检查相加是否与混音一致。若全放时某组突然变大，说明总线处理没有分配好。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","G4","D5"],"label":"一条弦乐 stem 的材料","label_en":"Material for one string stem","hint":"先听这一组，再想象它与其他组合起来","hint_en":"Hear this group alone, then imagine it summed with others"}
```

## 容易弄错的

Stems 不是分轨，分轨是每一件乐器，stems 是若干组。Stems 也不该各自母带，那会让相加后的平衡走样。

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道混音可以拆成几组音频分别交给别人，不必先学总线架构。你要先分清三件事：stems 是按约定拆开的组，不是每件乐器的分轨；每组要能独立调整，合起来又接近原混音；格式与命名由接收方决定。学完应该能回答三个问题：为什么一条立体声混音不够用而几十条分轨又太重；相加为什么不总能精确重建原混音；以及怎样用一次 solo 与全放检查交付是否成立。下面的 48 kHz、24 bit 与等长起点都是起点和示例，用来建立尺度感，不是唯一标准；真正的判断要回到接收方的要求。本节之后的所有判据都围绕三条线：分组是否按约定、文件起点与尾音是否对齐、总线处理有没有分配清楚。

## 为什么这些判据成立
母带师要单独修鼓，影视混音要压对白下的音乐，游戏要按场景切换层次，一条立体声混音不够用、几十条分轨又太重，所以 stems 按乐器组拆开，比如鼓、贝斯、吉他、键盘、人声、效果。所有 stem 同时播放应接近混音，所以处理要提前分配好；如果经过压缩、限制或饱和等非线性总线处理，逐组独立导出再相加未必能精确重建原混音，这说明说明返回效果、组总线和主总线处理怎样分配是交付的一部分。文件从同一起点开始、等长、采样率与位深统一、命名清楚，是因为接收方要把这些文件叠在同一时间线上，任何起点错位都会让相位与节奏出问题。关闭逐条归一化，是因为归一化会改变每组相对电平，相加后平衡就走样。附立体声参考混音，是因为接收方需要一个目标来核对相加结果。Stems 也不该各自母带，那会让相加后的平衡走样；先逐个 solo、再全放，检查相加是否与混音一致，若全放时某组突然变大，说明总线处理没有分配好。

```image
{"src":"assets/images/prod-stems-delivery.svg","alt":"Stems 交付的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Delivering Stems: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先按接收方要求确定分组、采样率、位深与处理版本，不把 48 kHz、24 bit 当唯一标准。
2. 把所有文件从同一起点导出，保留完整尾音范围，确认等长。
3. 关闭逐条归一化，并附一份立体声参考混音。
4. 写清返回效果、组总线和主总线处理怎样分配，特别是非线性处理。
5. 逐个 solo 每条 stem，记录是否有意外的电平或音色变化。
6. 全放一次，与参考混音比较，确认某组没有突然变大或变小。
7. 回到本页 audiolab，先听这一组，再想象它与其他组合起来。

## 具体案例
示例一：pdmx-000407 是《春》的合奏层次清楚，适合练按乐器组拆 stems；把弦乐组与通奏低音分开导出，再全放核对是否与参考一致。示例二：oga-000004 是游戏战斗曲分层明显，交付时可按鼓、低音与旋律拆组；听每组单独存在时是否仍有意义，全放时是否回到原混音。示例三：groove-000010 是放克鼓循环的时值与力度层次，适合练分组的命名与对齐；把文件起点对齐到同一拍，检查相加后节奏有没有错位。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，采样率与位深只是起点，结论必须来自你自己的交付。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 全放时某组突然变大 | 总线处理没有分配好 | 写清组总线与主总线处理，重导一次 |
| 相加后与原混音不同 | 非线性处理无法逐组重建 | 附参考混音，并说明哪些处理是共享的 |
| 文件叠加后节奏错位 | 起点不一致或尾音被截断 | 统一同一起点与完整尾音范围 |
| 相加后平衡走样 | 逐条归一化改变了相对电平 | 关闭归一化，再核对 |
| 接收方无法使用文件 | 格式与命名没有按约定 | 先确认分组、采样率、位深与命名 |
| 每条 stem 都被单独母带 | 把 stems 当成独立成品 | 保持组间平衡，不要各自母带 |

## 练习与验收标准
练习一：给一段素材做一组 stems，写清分组与处理分配。验收：能说明哪类处理必须共享，哪类可以逐组导出。练习二：把 stems 对齐起点并全放，与参考混音比较。验收：能指出某组是否突然变大，并说出原因。练习三：换一个接收方要求，重做格式与命名。验收：能说明为什么 48 kHz、24 bit 不是唯一标准。三项全过，才算把 stems 交付当成按约定重建混音的流程。

## 相关条目

进一步对照：[[glossary:stems]]、[[glossary:bus]]、[[glossary:bit-depth]]。
:::

::: en
Stems are a few agreed groups of audio that can be adjusted independently and still add up to something close to the mix. They are not multitracks, and not any bus you happen to export.

```image
{"src":"assets/images/prod-stems-delivery-en.svg","alt":"Stems 交付的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Delivering Stems: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Why you reach for it

A mastering engineer wants to fix only the drums; a film mixer must duck music under dialogue; a game needs layers that switch by scene. One stereo mix is not enough, and dozens of multitracks are too much.

## Why it works

Stems are usually split by instrument group, such as drums, bass, guitars, keys, vocals and effects. Played together they should resemble the mix, so processing must be divided deliberately. Files start at the same time, run the same length, share sample rate and bit depth, and carry clear names.

## Settings and trade-offs

Agree on grouping, sample rate, bit depth and processing with the recipient rather than prescribing one universal format. Use a common start and a complete tail range, disable per-file normalization and include a stereo reference. Document shared returns and group/main processing: separately rendered groups may not exactly reconstruct a mix that used nonlinear bus compression, limiting or saturation.

## What the ear catches

Solo each stem, then play all together and check that the sum matches the mix. If one group jumps forward in the full set, the bus processing was not divided well.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C4", "G4", "D5"], "label": "Material for one string stem", "label_en": "Material for one string stem", "hint": "先听这一组，再想象它与其他组合起来", "hint_en": "Hear this group alone, then imagine it summed with others"}
```

## Easy to get wrong

Stems are not multitracks. Multitracks are individual instruments; stems are groups. Stems should not be mastered separately either, because that breaks the balance when they are summed.

## Prerequisites and learning goals: what this is
Before reading, you only need to know that a mix can be split into groups of audio and handed to someone else; no bus architecture is required. Separate three things first: stems are agreed groups rather than one file per instrument, each group can be adjusted on its own and still approaches the original mix when summed, and format and naming are decided by the recipient. By the end you should answer three questions: why one stereo mix is not enough while dozens of multitracks are too much; why summing does not always reconstruct the original mix; and how a solo pass plus a full playback checks whether a delivery holds up. The 48 kHz, 24 bit and common start below are starting points and examples for a sense of scale, not a universal standard; real judgement returns to the recipient's requirements. Every criterion that follows turns on three lines: whether grouping follows the agreement, whether starts and tails line up, and whether bus processing is documented.

## Why these criteria hold
A mastering engineer wants to fix only the drums, a film mixer must duck music under dialogue, and a game needs layers that switch by scene; one stereo mix is not enough and dozens of multitracks are too much, so stems are split by instrument group such as drums, bass, guitars, keys, vocals and effects. Played together they should resemble the mix, so processing must be divided deliberately; if the mix used nonlinear bus compression, limiting or saturation, separately rendered groups may not exactly reconstruct it, which makes documenting shared returns, group and main processing part of the delivery. Files start at the same time, run the same length, share sample rate and bit depth, and carry clear names because the recipient stacks them on one timeline, where any start offset causes phase or rhythm problems. Per-file normalization is disabled because it changes each group's relative level and unbalances the sum. A stereo reference is included because the recipient needs a target against which to check the sum. Stems should not be mastered separately, because that breaks the balance when they are summed; solo each stem then play all together, and if one group jumps forward the bus processing was not divided well.

## Executable steps: how to hear it
1. Agree on grouping, sample rate, bit depth and processing version with the recipient rather than treating 48 kHz and 24 bit as a universal standard.
2. Export all files from one common start, keep the complete tail range, and confirm equal length.
3. Disable per-file normalization and include a stereo reference mix.
4. Document how shared returns, group buses and the main bus are processed, especially nonlinear processing.
5. Solo each stem in turn and note any unexpected change in level or tone.
6. Play all stems together and compare with the reference, confirming no group jumps forward or drops back.
7. Return to the audiolab on this page, hear this group alone, then imagine it summed with others.

## A concrete case
Case one, pdmx-000407: the ensemble in "Spring" has clear layers and suits practising stems by instrument group; export the strings and the continuo separately, then play everything and check against the reference. Case two, oga-000004: this game battle cue has obvious layers and suits splitting into drums, bass and melody; hear whether each group makes sense alone and whether the full set returns to the original mix. Case three, groove-000010: this funk drum loop has clear note values and dynamics and suits practising naming and alignment; align every file's start to the same beat and check that the sum has no rhythmic offset. All three are in this page's instance list and can be re-listened to in the library; no measurement beyond what can be heard is given, the sample rate and bit depth are starting points only, and the conclusion must come from your own delivery.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| One group jumps forward in full playback | Bus processing not divided well | Document group and main processing and export again |
| The sum differs from the original mix | Nonlinear processing cannot be rebuilt per group | Include a reference and state which processing is shared |
| Rhythm offsets when files are stacked | Starts differ or tails are cut | Use one common start and a complete tail range |
| Balance changes after summing | Per-file normalization altered relative levels | Disable normalization and check again |
| The recipient cannot use the files | Format and naming were not agreed | Confirm grouping, sample rate, bit depth and naming first |
| Each stem has been mastered on its own | Stems treated as finished products | Keep the balance between groups and do not master them separately |

## Exercises and acceptance criteria
Exercise one: make a set of stems from a passage and document the grouping and processing. Pass: you can say which processing must be shared and which can be rendered per group. Exercise two: align the stems to one start and play them all against the reference. Pass: you can point out whether any group jumps forward and say why. Exercise three: redo the format and naming for a different recipient's requirements. Pass: you can explain why 48 kHz and 24 bit are not a universal standard. Pass all three and you have treated stems delivery as a process of rebuilding a mix to an agreement.

## Related entries

See also: [[glossary:stems]], [[glossary:bus]], [[glossary:bit-depth]].
:::

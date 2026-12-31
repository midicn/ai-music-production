---
id: platform-loudness-targets
site: prod
cat: A8
title: 各平台响度目标
title_en: Platform Loudness Targets
summary: 不同平台回放目标不同，母带响度要按发布场景取舍。
summary_en: Streaming, broadcast and club playback normalise or expect different levels, so a master's loudness should follow its release context.
level: core
tags: [母带, 响度, 流媒体]
tags_en: [mastering, loudness, streaming]
alias: [平台响度, 流媒体响度, platform loudness]
links:
  - "[[glossary:lufs]]"
  - "[[glossary:loudness-normalization]]"
  - "[[glossary:true-peak-limiter]]"
instances:
  - pdmx-000995 | 段落对比可作响度实验素材，先渲染再施加固定增益，检查动态关系 | Render contrasting sections, then apply fixed gain to inspect their dynamic relationship
  - mutopia-001411 | 稀疏钢琴织体便于比较增益调整，音源底噪与尾音需以实际渲染为准 | Sparse piano helps compare gain changes; source noise and tails depend on the actual render
  - essen-000024 | 短曲便于练习整段 LUFS 与真峰值测量，按实际平台要求生成交付版本 | A short piece supports integrated-LUFS and true-peak practice; create delivery versions for actual platform requirements
sources:
  - "https://support.spotify.com/us/artists/article/loudness-normalization/"
  - Spotify、Apple Music 与 YouTube 的响度归一目标——依据来自平台公开帮助文档。
  - 流媒体与广播响度目标的差异，对照交付与母带惯例整理。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
平台会按自己的目标调整回放音量。母带做得过响，不一定在平台上更响，反而可能被压小。

## 问题

同一首母带在不同回放模式下可能有不同电平。若制作时已经用重限制牺牲瞬态，平台后来降低整体增益不会把瞬态恢复；这项增益调整本身也不等于再做一次动态压缩。比较时须区分母带处理与播放器行为。

## 目标与标准

回放归一目标不等于所有母带的强制交付响度。以Spotify截至2026-11-02的说明为例，Normal模式使用−14 LUFS，另有用户选择的其他模式，网页与第三方设备行为也可能不同。广播、影视和其他平台须分别查当前规范，不能把−14 LUFS与−1 dBTP当作全行业统一标准。

## 做法

先确认发行方要接收什么，再检查归一化后的试听。专辑或EP不必每首都做成同一个整体响度：有意的曲间对比应保留，平台也可能采用整张专辑的共同增益。保留高质量母版，需要不同用途版本时，分别记录处理目标和设置。

## 听什么

用匹配响度的参考判断音色、瞬态和段落关系。平台只降低增益时，不会自动修复此前压坏的动态，也不会再把它压得更扁；若听到明显失真，应分别检查原母版、编码和播放模式。

```audiolab
{"type":"instrument","gm":"Flute","synth":"blown","phrase":["C5","E5","G5","E5","C5"],"label":"固定增益调整的测试短句","label_en":"A phrase for a fixed-gain comparison","hint":"在 DAW 录下后测整段响度，再只用固定增益调整。音量会变，内部强弱比例不应被当作压缩改变。","hint_en":"Record and measure integrated loudness, then change only fixed gain. Level changes; do not mistake that for compression of internal dynamics."}
```

## 常见误解

平台会归一，不代表母带可以随便做响，音色与动态仍由母带决定。-14 LUFS 不是所有平台的统一值，各家算法与目标并不相同。归一也不会让压坏的瞬态恢复。

## 读者前提与学习目标：这是什么

读这一节前，你只要知道播放器的音量调整与母带上的动态处理是两回事，也知道同一文件在不同模式下可能以不同电平回放。不必先掌握全部响度标准，但要分清三件事：平台做的是回放增益调整、母带决定音色与动态、交付目标要按发行场景确认。学完应能回答三个问题：平台响度目标是什么，为什么母带做得过响不一定在平台上更响，以及如何把固定增益调整与动态压缩分开判断。下文的 −14 LUFS 与 −1 dBTP 只来自原文的示例与提醒，不是全行业统一标准；广播、影视和其他平台须分别查当前规范。本节之后的所有判据都围绕三条线：发行方要什么、播放器做什么、母带留下了什么。

## 为什么这些判据成立

同一首母带在不同回放模式下可能有不同电平，是因为平台按自己的目标调整回放音量；母带做得过响，不一定在平台上更响，反而可能被压小，这就是回放归一与母带处理必须分开的原因。若制作时已经用重限制牺牲瞬态，平台后来降低整体增益不会把瞬态恢复，因为固定增益改变的是整体电平而不是内部强弱比例；这项调整也不等于再做一次动态压缩，所以比较时须区分母带处理与播放器行为。回放归一目标不等于强制交付响度，因此以Spotify截至2026-11-02的说明为例，Normal模式使用−14 LUFS、另有用户选择的其他模式，网页与第三方设备行为也可能不同，不能把它当成所有平台的统一值。广播、影视和其他平台须分别查当前规范，不能把−14 LUFS与−1 dBTP当作全行业统一标准。专辑或EP不必每首都做成同一个整体响度，是因为有意的曲间对比应保留，平台也可能采用整张专辑的共同增益。保留高质量母版并记录处理目标和设置，是为了在不同用途之间切换时不丢失可回退的来源。用匹配响度的参考判断音色、瞬态和段落关系，是因为只有电平对齐后，听感差异才来自处理本身。

```image
{"src":"assets/images/prod-platform-loudness-targets.svg","alt":"各平台响度目标的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Platform Loudness Targets: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先确认发行方要接收什么：起点是按发布场景查当前规范，不要从任何单一数值推断所有平台的要求。
2. 检查归一后的试听：起点是在匹配响度下比较音色、瞬态与段落关系，确认差异来自母带处理而不是回放电平。
3. 做固定增益对照：起点是在 DAW 录下一段后测整段响度，再只改固定增益，听音量变化但不要把内部强弱比例的变化当成压缩。
4. 检查瞬态：起点是问制作时是否已经用重限制牺牲瞬态；若已牺牲，平台降低增益不会把它恢复。
5. 保留曲间对比：起点是检查专辑或EP里是否有意保留曲间响度差，不要为统一而抹平。
6. 记录版本：起点是保留高质量母版，并为不同用途版本分别记录处理目标和设置。
7. 排查失真：起点是听到明显失真时分别检查原母版、编码和播放模式，不要只归因于平台。
8. 回到本页 audiolab，先录下短句并测整段响度，再只用固定增益调整；确认音量变了，但内部的强弱关系没有被理解成压缩。

## 具体案例

示例一：pdmx-000995，段落对比可作响度实验素材，先渲染再施加固定增益，检查动态关系；起点是保持渲染不变，只改固定增益，确认段落间的强弱比例没有被误当成压缩变化。示例二：mutopia-001411，稀疏钢琴织体便于比较增益调整，音源底噪与尾音需以实际渲染为准；起点是只在已渲染的文件上比较增益，不把底噪与尾音的差异算作处理效果。示例三：essen-000024，短曲便于练习整段 LUFS 与真峰值测量，按实际平台要求生成交付版本；起点是测整段响度后，按发行方给出的当前规范生成版本，而不是套用单一数值。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出原文的响度数值，−14 LUFS 只是示例，结论要来自你自己的测量与回听。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 母带越响，平台上反而越小 | 平台按自己的目标调整回放音量 | 起点是确认回放模式，不要只看文件电平 |
| 瞬态怎么调都不回来 | 制作时已用重限制牺牲瞬态 | 起点是回到高质量母版，而不是继续加增益 |
| 把增益调整当成再次压缩 | 没有区分整体电平与内部强弱比例 | 起点是只改固定增益再听，确认两者不同 |
| 各曲响度被抹平 | 误以为每首必须同一整体响度 | 起点是检查是否有意的曲间对比，并考虑专辑共同增益 |
| 按统一数值交付出错 | 把−14 LUFS与−1 dBTP当作全行业标准 | 起点是按发行方与平台当前规范分别确认 |
| 听到失真却只怪平台 | 没有分别检查母版、编码和播放模式 | 起点是逐项排查，先确认原母版 |

## 练习与验收标准

练习一：用 pdmx-000995 做固定增益对照，只改整体电平。验收：能说明增益调整不等于动态压缩，并解释为什么内部强弱比例不能被误读。练习二：在 mutopia-001411 上比较两种增益，注意底噪与尾音以实际渲染为准。验收：能区分处理效果与音源本身的差异。练习三：在 essen-000024 上测整段 LUFS 与真峰值，再按一个假设的发行要求生成版本。验收：能说明为什么要按当前规范生成，而不是套用单一数值。练习四：在匹配响度下比较两版母带的音色与瞬态。验收：能说清音色与动态由母带决定、归一不会修复压坏的瞬态。四项全过，才说明你能把平台响度目标当成可核查的交付判断。

## 相关条目

进一步对照：[[glossary:lufs]]、[[glossary:loudness-normalization]]、[[glossary:true-peak-limiter]]。
:::

::: en
Platforms adjust playback level to their own target. A very loud master may simply be turned down, its dynamics gone.

```image
{"src":"assets/images/prod-platform-loudness-targets-en.svg","alt":"各平台响度目标的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Platform Loudness Targets: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

One master can play at different levels under different playback modes. If heavy limiting already sacrificed transients, later fixed-gain reduction will not restore them; the gain change itself is not another stage of dynamic compression. Separate mastering decisions from player behaviour when comparing.

## Goals and standards

Playback normalisation targets are not mandatory loudness values for every master. Spotify’s guidance checked on 2026-11-02 uses −14 LUFS for Normal with other user modes and different behaviour on web or third-party devices. Check current requirements separately for broadcast, picture and other platforms rather than imposing one industry-wide LUFS/true-peak pair.

## Practice

Confirm delivery requirements before checking normalised playback. Album or EP tracks need not have identical integrated loudness: preserve intentional contrasts, and a platform may apply a common album gain. Retain a high-quality master and document goals and settings for any use-specific versions.

## What to listen for

Use loudness-matched references for timbre, transients and section relationships. Gain reduction neither repairs previously lost dynamics nor automatically compresses them further. Investigate the master, codec and playback mode separately when audible distortion appears.

```audiolab
{"type":"instrument","gm":"Flute","synth":"blown","phrase":["C5","E5","G5","E5","C5"],"label":"A phrase for a fixed-gain comparison","label_en":"A phrase for a fixed-gain comparison","hint":"Record and measure integrated loudness, then change only fixed gain. Level changes; do not mistake that for compression of internal dynamics.","hint_en":"Record and measure integrated loudness, then change only fixed gain. Level changes; do not mistake that for compression of internal dynamics."}
```

## Common misunderstandings

Normalisation does not mean any loudness will do, because tone and dynamics still come from the master. Nor is -14 LUFS universal; services differ. Normalisation is not quality control, since crushed transients do not return.

## Prerequisites and learning goals: what this is

Before reading, you only need to know that a player's volume adjustment and mastering dynamics are two different things, and that one file can play at different levels in different modes. You need no complete set of loudness standards first, but you must separate three things: the platform applies playback gain, the master decides timbre and dynamics, and delivery targets are confirmed by release context. By the end you should answer three questions: what platform loudness targets are, why a very loud master is not necessarily louder on a platform, and how to tell fixed-gain adjustment from dynamic compression. The −14 LUFS and −1 dBTP below come only from the original text's example and warning and are not industry-wide standards; broadcast, picture and other platforms need their current specifications checked separately. Every criterion that follows turns on three lines: what the distributor wants, what the player does, and what the master retained.

## Why these criteria hold

One master can play at different levels under different modes because platforms adjust playback level to their own target; a very loud master may be turned down rather than play louder, which is why normalisation and mastering must be separated. If heavy limiting already sacrificed transients, a later fixed-gain reduction will not restore them, because fixed gain changes overall level rather than internal dynamics; nor is it another stage of dynamic compression, so comparisons must distinguish mastering from player behaviour. A normalisation target is not a mandatory delivery loudness, so Spotify's guidance checked on 2026-11-02 uses −14 LUFS for Normal with other user modes and different behaviour on web or third-party devices, and this cannot be treated as every platform's value. Broadcast, picture and other platforms need their current requirements checked separately rather than imposing one industry-wide LUFS/true-peak pair. Album or EP tracks need not share one integrated loudness because intentional contrasts should be preserved and a platform may apply a common album gain. Retaining a high-quality master and documenting goals and settings lets you switch between uses without losing a source you can return to. Loudness-matched references let you judge timbre, transients and section relationships, because only with levels aligned do differences come from processing.

## Executable steps: how to hear it

1. Confirm what the distributor wants first: start by checking current requirements for the release context rather than inferring every platform from one number.
2. Check normalised playback: start by comparing timbre, transients and section relationships at matched loudness, so differences come from mastering rather than playback level.
3. Make a fixed-gain comparison: start by recording a passage in the DAW, measuring integrated loudness, then changing only fixed gain; hear the level change but do not read internal dynamics as compression.
4. Check transients: start by asking whether heavy limiting already sacrificed them; if so, lowering gain will not bring them back.
5. Preserve track-to-track contrast: start by checking whether the album or EP has intentional loudness differences and avoid flattening them for uniformity.
6. Document versions: start by keeping a high-quality master and recording goals and settings for each use-specific version.
7. Investigate distortion: start by checking the master, codec and playback mode separately when audible distortion appears, rather than blaming the platform alone.
8. Return to the audiolab on this page: record the phrase and measure integrated loudness, then change only fixed gain; confirm the level changed without treating internal dynamics as compression.

## A concrete case

Case one, pdmx-000995, where contrasting sections can be used for a loudness experiment by rendering first and then applying fixed gain: start by leaving the render untouched and changing only gain, confirming the dynamic relationship between sections is not misread as compression. Case two, mutopia-001411, a sparse piano texture that helps compare gain changes while source noise and tails depend on the actual render: start by comparing gain only on the rendered file and not counting noise and tails as processing effects. Case three, essen-000024, a short piece suited to integrated-LUFS and true-peak practice with delivery versions made for actual platform requirements: start by measuring integrated loudness and then produce a version for the distributor's current specification rather than a single number. All three are in this page's instance list and can be re-listened to in the library; no loudness figures beyond the original text are given here, and −14 LUFS is an example only. The conclusion must come from your own measurement and listening.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| A louder master plays quieter | Platform adjusts playback to its own target | Start by confirming the playback mode, not just file level |
| Transients never return | Heavy limiting sacrificed them in mastering | Start by returning to the high-quality master rather than adding gain |
| Gain change read as compression | Overall level and internal dynamics were not separated | Start by changing only fixed gain and hearing the difference |
| Track contrasts flattened | Assumption that every track needs one loudness | Start by checking intentional contrasts and possible album gain |
| Delivery from one number failed | −14 LUFS and −1 dBTP treated as universal | Start by confirming current requirements with the distributor and platform |
| Distortion blamed on the platform | Master, codec and mode not checked separately | Start by checking each, beginning with the original master |

## Exercises and acceptance criteria

Exercise one: make a fixed-gain comparison on pdmx-000995, changing only overall level. Pass: you can say gain adjustment is not dynamic compression and explain why internal dynamics must not be misread. Exercise two: compare two gain settings on mutopia-001411, keeping source noise and tails tied to the actual render. Pass: you can separate processing effects from the source itself. Exercise three: measure integrated LUFS and true peak on essen-000024 and produce a version for an assumed delivery requirement. Pass: you can explain why the version follows a current specification rather than a single number. Exercise four: compare two masters at matched loudness for timbre and transients. Pass: you can say timbre and dynamics come from the master and normalisation does not restore crushed transients. Pass all four and you can treat platform loudness targets as a checkable delivery judgement.

## Related entries

See also: [[glossary:lufs]], [[glossary:loudness-normalization]], [[glossary:true-peak-limiter]].
:::

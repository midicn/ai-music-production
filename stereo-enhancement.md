---
id: stereo-enhancement
site: prod
cat: A8
title: 立体声增强
title_en: Stereo Enhancement
summary: 在不过度牺牲单声道兼容的前提下，让混音更宽更深。
summary_en: Widening and deepening a master through careful mid-side work while keeping mono compatibility and a solid centre.
level: standard
tags: [母带, 立体声, 声场]
tags_en: [mastering, stereo, imaging]
alias: [立体声加宽, 声场增强, stereo widening]
links:
  - "[[glossary:lufs]]"
  - "[[glossary:limiter]]"
  - "[[glossary:maximizer]]"
instances:
  - mutopia-000514 | 贝多芬第七第一乐章的乐队铺陈，适合听加宽后声场是否仍然稳
  - musicnet-000090 | 贝多芬四重奏的声部位置清楚，适合检查中置是否被拉空
  - pdmx-000407 | 维瓦尔第《春》的弦乐层次，适合对照加宽前后的单声道折叠
sources:
  - mid-side 处理与单声道兼容的判断，对照立体声与母带惯例整理。
  - 低频保持中置、侧向信号谨慎提升的做法（母带工程惯例）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
宽度首先来自编曲与空间，而不是插件上的旋钮。母带的立体声增强只能整理已有的空间，不能凭空造出深度。

## 问题

混音在音箱上听着很宽，折成单声道后鼓和人声却变薄。有人把 side 推得很高，结果低频散开，中心空了，手机外放只剩一层高频。

## 目标与标准

增强后，中心的人声、底鼓与贝斯仍然扎实，左右信息更清楚但不过分。单声道折叠时，主要元素不应明显掉音量或改变音色。常见做法是只提升 1 到 2 dB 的 side，低频保持中置，高频可以稍宽。宽度要服务音乐。

## 做法

先检查单声道，再决定是否需要加宽。需要时用 M/S 工具轻微提升 side，或只对 side 做高频搁架。加宽后重新检查相位与低频，必要时把低频单独留在中置。Haas 延迟要谨慎，超过三十毫秒就会变成可听的回声。

## 听什么

听中心的人声是否还站得住，鼓的低频是否仍集中，左右细节是否更清楚而不是更模糊。下面这段弦乐和声可以听声部之间的空间。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","B4"],"label":"和声里的空间","label_en":"Space inside a chord","hint":"先听四个声部的层次，再想加宽会不会把它们推散","hint_en":"Hear the four parts, then ask whether widening would pull them apart"}
```

## 常见误解

越宽越好的想法常让中心失去支撑。加宽插件也救不了本身很窄的编曲，那要回到声像与配器。

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道立体声混音可以看成中间信息与两侧信息，不必先学矩阵编码。你要先分清三件事：宽度首先来自编曲与空间，母带增强只能整理已有空间；单声道折叠是检验兼容的底线；中心的人声、底鼓与贝斯必须站得住。学完应该能回答三个问题：为什么混音在音箱上很宽、折成单声道却变薄；side 推得过高会出什么问题；以及怎样用一次单声道折叠判断增强是否安全。下面的 1 到 2 dB、三十毫秒与低频中置都是起点和示例，用来建立尺度感，不是固定配方；真正的判断要回到你自己的回听。本节之后的所有判据都围绕三条线：中心是否扎实、单声道折叠是否掉电平或变音色、宽度有没有服务音乐。

## 为什么这些判据成立
宽度首先来自编曲与空间而不是插件上的旋钮，母带的立体声增强只能整理已有的空间，不能凭空造出深度，所以加宽插件救不了本身很窄的编曲，那要回到声像与配器。混音在音箱上听着很宽、折成单声道后鼓和人声却变薄，说明两侧的相位关系在折叠时相互抵消；把 side 推得很高，低频散开、中心空了，手机外放只剩一层高频，这是同一问题的另一面。增强后中心的人声、底鼓与贝斯仍然扎实，左右信息更清楚但不过分，单声道折叠时主要元素不应明显掉音量或改变音色，这些标准把宽度限制在兼容的边界内。常见做法是只提升 1 到 2 dB 的 side、低频保持中置、高频可以稍宽，是因为低频波长长、相位抵消在单声道里最明显，高频稍宽则不容易伤害中心。先检查单声道再决定是否需要加宽，是因为增强的前提是原混音已经稳定；加宽后重新检查相位与低频，必要时把低频单独留在中置，是因为处理本身会改变相位关系。Haas 延迟要谨慎，超过三十毫秒就会变成可听的回声，这是听觉对延迟时间的固有分辨边界。越宽越好的想法常让中心失去支撑，说明宽度要服务音乐。

```image
{"src":"assets/images/prod-stereo-enhancement.svg","alt":"立体声增强的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Stereo Enhancement: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先把混音折成单声道，确认中心的人声、底鼓与贝斯没有掉电平或变音色。
2. 用 M/S 工具轻微提升 side，起点是 1 到 2 dB，听左右信息是否更清楚。
3. 或只对 side 做高频搁架，低频保持中置，确认低频没有散开。
4. 加宽后重新检查相位与低频，必要时把低频单独留在中置。
5. 用 Haas 延迟时控制在三十毫秒以内，超过就听成回声。
6. 再折回单声道听一次，确认主要元素仍然扎实。
7. 回到本页 audiolab，听四个声部的层次，再想加宽会不会把它们推散。

## 具体案例
示例一：mutopia-000514 是贝多芬第七第一乐章的乐队铺陈，适合听加宽后声场是否仍然稳；先记住原混音的中心，再小幅提升 side 看中心是否散掉。示例二：musicnet-000090 是贝多芬四重奏的声部位置清楚，适合检查中置是否被拉空；把每个声部的中心位置记下来，加宽后逐一核对。示例三：pdmx-000407 是维瓦尔第《春》的弦乐层次，适合对照加宽前后的单声道折叠；折成单声道后听弦乐是否还集中。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，分贝与毫秒只是起点，结论必须来自你自己的回听。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 单声道折叠后鼓和人声变薄 | 两侧相位抵消 | 回到单声道检查，降低 side 量 |
| 低频散开、中心空了 | side 推得过高或低频没有中置 | 把低频单独留在中置，减小 side |
| 手机外放只剩高频 | 中心支撑被削弱 | 增强后重新确认中心扎实 |
| 加宽后声部被推散 | side 提升过多 | 把量退回 1 到 2 dB 的起点 |
| Haas 延迟变成回声 | 延迟超过三十毫秒 | 把延迟收在三十毫秒以内 |
| 加宽插件救不了编曲 | 原混音本身很窄 | 回到声像与配器，不在母带硬拉 |

## 练习与验收标准
练习一：把一段混音折成单声道，记录中心三项的表现。验收：能说清掉电平或变音色意味着什么。练习二：用 M/S 工具做 1 到 2 dB 的 side 提升，再折回单声道。验收：能判断宽度是否安全，且中心没有散。练习三：试一次 Haas 延迟，控制在三十毫秒以内和以外各听一次。验收：能听出哪一版变成回声。三项全过，才算把宽度当成有边界的整理，而不是越宽越好的旋钮。

## 相关条目

进一步对照：[[glossary:lufs]]、[[glossary:limiter]]、[[glossary:maximizer]]。
:::

::: en
Width comes first from arrangement and space, not from a knob. Mastering can tidy existing space; it cannot invent depth.

```image
{"src":"assets/images/prod-stereo-enhancement-en.svg","alt":"立体声增强的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Stereo Enhancement: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

A mix that sounds wide on speakers can turn thin in mono, with drums and vocal losing body. Push the side hard and the low end spreads, the centre empties.

## Goals and standards

After enhancement, the vocal, kick and bass still feel solid, while left and right information is clearer. In mono, key elements should not lose level or change tone. A common approach raises the side by only 1 to 2 dB and keeps lows centred.

## Practice

Check mono first, then decide whether widening is needed. Use a mid-side tool to lift the side gently, or add a high shelf to the side only. Recheck phase and low end, and keep bass centred. Haas delays over about thirty milliseconds become audible echoes.

## What to listen for

Hear whether the centre vocal still stands, whether drum low end stays focused, and whether side detail becomes clearer.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C4", "E4", "G4", "B4"], "label": "Space inside a chord", "label_en": "Space inside a chord", "hint": "先听四个声部的层次，再想加宽会不会把它们推散", "hint_en": "Hear the four parts, then ask whether widening would pull them apart"}
```

## Common misunderstandings

Wider is not better; excess width removes the centre's support. A widening plugin cannot rescue a narrow arrangement. Clumsy mid-side settings also break mono compatibility.

## Prerequisites and learning goals: what this is
Before reading, you only need to know that a stereo mix can be seen as a middle and a side; no matrix encoding is required. Separate three things first: width comes first from arrangement and space, and mastering enhancement can only tidy existing space; mono fold-down is the bottom line for compatibility; and the centre vocal, kick and bass must stay solid. By the end you should answer three questions: why a mix that sounds wide on speakers turns thin in mono; what goes wrong when the side is pushed too high; and how a mono fold-down tells you whether enhancement is safe. The 1 to 2 dB, thirty milliseconds and centred low end below are starting points and examples for a sense of scale, not fixed recipes; real judgement returns to your own listening. Every criterion that follows turns on three lines: whether the centre is solid, whether mono fold-down loses level or changes tone, and whether width serves the music.

## Why these criteria hold
Width comes first from arrangement and space rather than a plug-in knob, and mastering enhancement can only tidy existing space rather than invent depth, so a widening plug-in cannot rescue a narrow arrangement; that return goes to panning and orchestration. A mix that sounds wide on speakers but turns thin in mono shows the two sides cancelling each other on fold-down; pushing the side high spreads the low end, empties the centre and leaves only a high-frequency layer on a phone speaker, which is the same problem from another angle. After enhancement the vocal, kick and bass stay solid while left and right information is clearer, and in mono key elements should not lose level or change tone; these standards keep width within compatible bounds. Raising the side by only 1 to 2 dB, keeping lows centred and allowing slightly more high-end width works because low frequencies are long and cancel most visibly in mono, while a little extra high-end width does not hurt the centre. Mono is checked before deciding whether widening is needed because enhancement presumes the original mix is already stable; phase and low end are rechecked afterwards because the processing itself changes phase relationships. A Haas delay must be used carefully because beyond about thirty milliseconds it becomes an audible echo, a fixed boundary in how hearing resolves delay. The idea that wider is always better removes the centre's support, which is why width has to serve the music.

## Executable steps: how to hear it
1. Fold the mix to mono first and confirm the centre vocal, kick and bass have not lost level or changed tone.
2. Lift the side gently with an M/S tool, starting at 1 to 2 dB, and hear whether left and right information becomes clearer.
3. Or apply a high shelf to the side only, keep the low end centred, and confirm it has not spread.
4. Recheck phase and low end after widening, and keep the bass centred if needed.
5. Keep any Haas delay within thirty milliseconds; beyond that it is heard as an echo.
6. Fold back to mono once more and confirm the key elements are still solid.
7. Return to the audiolab on this page, hear the four parts, then ask whether widening would pull them apart.

## A concrete case
Case one, mutopia-000514: the orchestral layering in Beethoven's Seventh, first movement, suits hearing whether the soundstage stays stable after widening; memorise the original centre, then lift the side slightly and see whether it scatters. Case two, musicnet-000090: a Beethoven quartet with clear part positions suits checking whether the centre has been pulled empty; note each part's central position and check them one by one after widening. Case three, pdmx-000407: the string layers in Vivaldi's "Spring" suit comparing mono fold-down before and after widening; folded to mono, hear whether the strings still stay focused. All three are in this page's instance list and can be re-listened to in the library; no measurement beyond what can be heard is given, the decibels and milliseconds are starting points only, and the conclusion must come from your own listening.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| Drums and vocal thin out in mono | The two sides cancel on fold-down | Return to mono and lower the side amount |
| Low end spreads and the centre empties | Side pushed too high or lows not centred | Keep the low end centred and reduce the side |
| Only highs remain on a phone speaker | The centre's support was removed | Reconfirm that the centre is solid after enhancement |
| Parts pulled apart after widening | Side raised too far | Return to the 1 to 2 dB starting point |
| Haas delay becomes an echo | Delay longer than thirty milliseconds | Keep the delay within thirty milliseconds |
| Widening cannot rescue the arrangement | The original mix is narrow | Return to panning and orchestration rather than forcing it in mastering |

## Exercises and acceptance criteria
Exercise one: fold a mix to mono and record the three centre qualities. Pass: you can say what losing level or changing tone means. Exercise two: lift the side by 1 to 2 dB with an M/S tool and fold back to mono. Pass: you can judge whether the width is safe and the centre has not scattered. Exercise three: try a Haas delay inside and outside thirty milliseconds. Pass: you can hear which version becomes an echo. Pass all three and you have treated width as a bounded tidy-up rather than a knob where wider is always better.

## Related entries

See also: [[glossary:lufs]], [[glossary:limiter]], [[glossary:maximizer]].
:::

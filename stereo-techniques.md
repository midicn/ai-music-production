---
id: stereo-techniques
site: prod
cat: A4
title: 立体声制式
title_en: Stereo Techniques
summary: XY、ORTF、AB、MS 在宽度、相位与单声道兼容上各有取舍
summary_en: XY, ORTF, AB and MS trade width against phase and mono compatibility.
level: standard
tags: [录音, 立体声, 话筒摆位]
tags_en: [recording, stereo, microphone array]
alias: [立体声制式, 立体声拾音, XY, ORTF, AB, MS, stereo technique]
links:
  - "[[glossary:stereo-technique]]"
  - "[[glossary:phase]]"
  - "[[instrument:choir-scoring]]"
instances:
  - pdmx-000166 | 管弦乐声部铺得开，适合比较 XY 与 ORTF 的宽度
  - musicnet-000067 | 弦乐四重奏声像集中，适合听单声道兼容
  - m21-000602 | 合唱声部横向分布清楚，适合听 AB 的中间空洞
sources:
  - Streicher and Dooley, Basic Stereo Microphone Perspectives, AES preprint
  - Eargle, The Microphone Book, 3rd ed., stereo array chapters
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题

单支话筒只有一个点，听不出乐队宽度。两支话筒一放，时间差又会让某些频率抵消。制式就是在这两件事之间做选择，没有一种能同时拿到最宽、最稳与最好的单声道兼容。

## 信号链

XY 两支话筒重合，只有强度差，单声道兼容最好。ORTF 两支相距 17 厘米、夹角 110 度，兼有强度差与时间差。AB 间距更大，时间差主导，宽度大但单声道会变薄。MS 用一支中置心形与一支侧向 8 字，解码后宽度可调。

## 摆位与参数

XY 夹角 90 至 135 度，对准声源中心。ORTF 保持 17 厘米与 110 度。AB 从 40 至 60 厘米起，按声源宽度调整。MS 的侧向话筒要正对两侧，中置正对前方，再按 M+S 与 M-S 解码。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","C5"],"label":"宽度从哪里来","label_en":"Where the width comes from","hint":"先听合成近似，再听 GM 采样，注意声部是否铺开","hint_en":"Compare synth and GM sample, listening for how the parts spread"}
```

## 听什么

切到单声道，听中央是否变薄、低频是否还在；再听声源左右移动时是否连续。宽度不是越大越好，稳定更重要。

## 常见误解

- 间距越大越宽越好 → 时间差过大，单声道抵消更严重。
- ORTF 属于 AB → 它是夹角与间距的组合制式。
- MS 必须三支话筒 → 两支就够，一支中置、一支侧向。

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道两支话筒会因为位置不同产生时间差与强度差，不必先学干涉公式。你要先分清三件事：XY 只有强度差，AB 以时间差为主，ORTF 与 MS 是两种折中；单声道兼容是检验制式的底线；制式选择是取舍而不是排名。学完应该能回答三个问题：为什么单支话筒听不出乐队宽度；间距增大为什么会牺牲单声道兼容；以及怎样用一次单声道切换判断某种制式是否适合当前声源。下面的 17 厘米、110 度与 40 至 60 厘米都是起点和示例，用来建立尺度感，不是固定配方；真正的判断要回到你自己的回听。本节之后的所有判据都围绕三条线：宽度从哪里来、单声道是否变薄、移动是否连续。

## 为什么这些判据成立
单支话筒只有一个点，听不出乐队宽度；两支话筒一放，时间差又会让某些频率抵消，所以制式就是在这两件事之间做选择，没有一种能同时拿到最宽、最稳与最好的单声道兼容。XY 两支话筒重合，只有强度差，单声道兼容最好；ORTF 两支相距 17 厘米、夹角 110 度，兼有强度差与时间差；AB 间距更大，时间差主导，宽度大但单声道会变薄；MS 用一支中置心形与一支侧向 8 字，解码后宽度可调。这说明宽度与兼容是此消彼长的，选制式就是选侧重点。XY 夹角 90 至 135 度并对准声源中心，是为了在保持重合的同时取得足够强度差；ORTF 保持 17 厘米与 110 度，是为了让时间差落在可接受的边界；AB 从 40 至 60 厘米起、按声源宽度调整，是因为间距越大时间差越明显；MS 侧向话筒正对两侧、中置正对前方，再按 M+S 与 M-S 解码，是因为宽度在解码端才确定。切到单声道听中央是否变薄、低频是否还在，再听声源左右移动时是否连续，是因为这两项正好对应时间差与强度差带来的问题；宽度不是越大越好，稳定更重要。间距越大越宽越好是误解，时间差过大单声道抵消更严重；ORTF 属于 AB 也是误解，它是夹角与间距的组合制式；MS 必须三支话筒同样是误解，两支就够，一支中置、一支侧向。

```image
{"src":"assets/images/prod-stereo-techniques.svg","alt":"立体声制式的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Stereo Techniques: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先用单支话筒录一段，确认它只有一个点、听不出宽度。
2. 按 XY 夹角 90 至 135 度、对准声源中心摆放，听强度差带来的宽度。
3. 按 ORTF 17 厘米与 110 度摆放，听强度差与时间差的组合。
4. 按 AB 从 40 至 60 厘米起摆放，按声源宽度调整间距。
5. 按 MS 中置正对前方、侧向正对两侧摆放，再按 M+S 与 M-S 解码，听宽度怎样在解码端变化。
6. 每种制式都切到单声道，听中央是否变薄、低频是否还在；再让声源左右移动，听是否连续。
7. 回到本页 audiolab，先听合成近似，再听 GM 采样，注意声部是否铺开。

## 具体案例
示例一：pdmx-000166 是管弦乐声部铺得开，适合比较 XY 与 ORTF 的宽度；先记下 XY 的中心稳定度，再换 ORTF 听宽度是否增加。示例二：musicnet-000067 是弦乐四重奏声像集中，适合听单声道兼容；切到单声道后确认四个声部是否仍然清楚。示例三：m21-000602 是合唱声部横向分布清楚，适合听 AB 的中间空洞；把 AB 间距从 40 厘米起逐步加大，听中间什么时候开始变空。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，厘米与角度只是起点，结论必须来自你自己的回听。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 单声道中央变薄 | 间距过大时间差主导 | 收小间距或改用 XY / MS |
| 低频在单声道消失 | 时间差造成抵消 | 回到重合或近距制式，再听一次 |
| 声源移动时不连续 | 制式宽度与声源不匹配 | 按声源宽度调整间距或角度 |
| 以为间距越大越宽越好 | 忽略单声道抵消 | 先听单声道，再决定要不要加大间距 |
| 把 ORTF 当作 AB | 混淆组合制式与间距制式 | 按 17 厘米与 110 度重新核对 |
| 以为 MS 需要三支话筒 | 把解码与拾音混为一谈 | 用一支中置与一支侧向，两支就够 |

## 练习与验收标准
练习一：用同一声源分别摆 XY、ORTF、AB、MS，记录各自的宽度。验收：能说出四种制式各靠什么产生宽度。练习二：每种制式切到单声道，记录中央与低频的变化。验收：能判断哪种制式在当前声源上兼容最好。练习三：让声源左右移动，听是否连续。验收：能说明移动不连续时应调整间距还是角度。三项全过，才算把制式当成一组取舍，而不是一个越宽越好的排名。

## 相关条目

进一步对照：[[glossary:stereo-technique]]、[[glossary:phase]]、[[instrument:choir-scoring]]。
:::

::: en

```image
{"src":"assets/images/prod-stereo-techniques-en.svg","alt":"立体声制式的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Stereo Techniques: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

One microphone gives a single point and no sense of width. Two microphones introduce a time difference that cancels some frequencies. A stereo technique is a choice between those problems. None of them delivers maximum width, stability and mono compatibility at once.

## Signal chain

XY places two capsules together, so only level differs and mono compatibility is best. ORTF spaces them 17 cm apart at 110 degrees, combining level and time differences. AB uses a wider spacing where time dominates; it is wide but thins out in mono. MS uses a forward cardioid and a sideways figure-eight, with width adjustable at decode.

## Placement and settings

Set XY between 90 and 135 degrees, aimed at the centre of the source. Keep ORTF at 17 cm and 110 degrees. Start AB at 40 to 60 cm and widen for a larger source. For MS, point the side capsule at the sides and the mid capsule forward, then decode with M+S and M-S.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C4", "E4", "G4", "C5"], "label": "Where the width comes from", "label_en": "Where the width comes from", "hint": "先听合成近似，再听 GM 采样，注意声部是否铺开", "hint_en": "Compare synth and GM sample, listening for how the parts spread"}
```

## What to listen for

Switch to mono and hear whether the centre thins and the low end survives. Then listen for continuity as the source moves across the image. More width is not automatically better; stability matters more.

## Common misconceptions

- Wider spacing always gives better width → too much time difference causes stronger mono cancellation.
- ORTF is a kind of AB → it is a combined angle-and-spacing array.
- MS needs three microphones → two are enough, one mid and one side.

## Prerequisites and learning goals: what this is
Before reading, you only need to know that two microphones in different places produce a time difference and a level difference; no interference formula is required. Separate three things first: XY has level difference only, AB is dominated by time difference, and ORTF and MS are two compromises; mono compatibility is the bottom line for judging an array; and choosing a technique is a trade-off rather than a ranking. By the end you should answer three questions: why one microphone cannot convey an ensemble's width; why increasing spacing sacrifices mono compatibility; and how a mono switch tells you whether a technique suits the source. The 17 cm, 110 degrees and 40 to 60 cm below are starting points and examples for a sense of scale, not fixed recipes; real judgement returns to your own listening. Every criterion that follows turns on three lines: where width comes from, whether mono thins out, and whether movement stays continuous.

## Why these criteria hold
One microphone gives a single point and no sense of width; two microphones introduce a time difference that cancels some frequencies, so a stereo technique is a choice between those two problems, and none delivers maximum width, stability and mono compatibility at once. XY places two capsules together with level difference only, giving the best mono compatibility; ORTF spaces them 17 cm apart at 110 degrees, combining level and time differences; AB uses wider spacing where time dominates, giving width but thinning in mono; MS uses a forward cardioid and a sideways figure-eight with width adjustable at decode. Width and compatibility therefore trade against each other, and choosing a technique means choosing an emphasis. XY at 90 to 135 degrees aimed at the source centre obtains enough level difference while the capsules stay coincident; ORTF's 17 cm and 110 degrees keep the time difference within acceptable bounds; AB starting at 40 to 60 cm and widening for a larger source reflects that more spacing makes time difference more obvious; MS points the side capsule at the sides and the mid capsule forward, then decodes with M+S and M-S because width is decided at decode. Switching to mono to hear whether the centre thins and the low end survives, then listening for continuity as the source moves, addresses exactly the problems created by time and level differences; more width is not automatically better because stability matters more. The idea that wider spacing is always better is a misconception because too much time difference worsens mono cancellation; calling ORTF a kind of AB is a misconception because it is a combined angle-and-spacing array; saying MS needs three microphones is a misconception because two are enough, one mid and one side.

## Executable steps: how to hear it
1. Record a passage with one microphone first and confirm that a single point conveys no width.
2. Set XY at 90 to 135 degrees aimed at the source centre and hear the width from level difference.
3. Set ORTF at 17 cm and 110 degrees and hear the combination of level and time differences.
4. Set AB starting at 40 to 60 cm and adjust the spacing to the source's width.
5. Set MS with the mid capsule forward and the side capsule to the sides, then decode with M+S and M-S and hear how width changes at decode.
6. Switch each technique to mono and hear whether the centre thins and the low end survives; then move the source across the image and hear whether it stays continuous.
7. Return to the audiolab on this page, hear the synthetic approximation then the GM sample, and note whether the parts spread.

## A concrete case
Case one, pdmx-000166: an orchestral passage with widely spread sections suits comparing XY and ORTF width; note XY's centre stability first, then switch to ORTF and hear whether width increases. Case two, musicnet-000067: a string quartet with a focused image suits checking mono compatibility; switch to mono and confirm that all four parts remain clear. Case three, m21-000602: a choir with a clear sideways spread suits hearing the AB centre hole; increase the AB spacing from 40 cm upwards and hear when the middle starts to empties. All three are in this page's instance list and can be re-listened to in the library; no measurement beyond what can be heard is given, the centimetres and angles are starting points only, and the conclusion must come from your own listening.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| Centre thins in mono | Spacing too wide, time difference dominant | Narrow the spacing or switch to XY / MS |
| Low end disappears in mono | Time difference causes cancellation | Return to a coincident or close array and listen again |
| Source movement is not continuous | Array width does not match the source | Adjust spacing or angle to the source's width |
| Wider spacing assumed to be better | Mono cancellation ignored | Listen in mono first, then decide whether to increase spacing |
| ORTF treated as AB | A combined array confused with a spacing array | Recheck the 17 cm and 110 degree geometry |
| MS assumed to need three microphones | Decoding confused with capture | Use one mid and one side capsule; two are enough |

## Exercises and acceptance criteria
Exercise one: set XY, ORTF, AB and MS on the same source and record each one's width. Pass: you can say what produces width in each technique. Exercise two: switch each technique to mono and record the changes in the centre and low end. Pass: you can judge which array is most compatible on this source. Exercise three: move the source across the image and listen for continuity. Pass: you can say whether a broken movement calls for a change of spacing or of angle. Pass all three and you have treated techniques as a set of trade-offs rather than a ranking where wider is always better.

## Related entries

See also: [[glossary:stereo-technique]], [[glossary:phase]], [[instrument:choir-scoring]].
:::

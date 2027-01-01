---
id: sample-loops-and-crossfades
site: prod
cat: B4
title: 采样循环与交叉淡化
title_en: Sample Loops and Crossfades
summary: 循环点决定长音能否续住，交叉淡化决定接缝听不听得见。
summary_en: Loop points keep a sustained note alive; crossfades decide whether the seam is audible.
level: standard
tags: [循环, 交叉淡化, 采样器]
tags_en: [loop, crossfade, sampler]
alias: [循环点, 交叉淡化, loop point, crossfade loop]
links:
  - "[[glossary:sampler]]"
  - "[[glossary:timbre]]"
  - "[[instrument:samplers]]"
instances:
  - pdmx-000070 | 巴伯《弦乐柔板》的长弦音没有明显起音，循环点错位会听成脉动
  - cyberhymnal-000000 | 风琴持续和弦最容易暴露循环接缝
  - pdmx-000183 | 合唱长音的气口与颤音让交叉淡化更难藏
sources:
  - Curtis Roads, The Computer Music Tutorial — 用于核对循环与交叉淡化的做法。
  - Ken C. Pohlmann, Principles of Digital Audio — 用于核对采样回放的接缝与相位问题。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 难在哪

一个只有两秒的样本，为什么能撑住十秒的和弦，而且听不出接缝？

## 读者前提与学习目标

你需要先接受一件事：让声音持续的，不是把样本拉长，而是让采样器在同一段里反复走。知道这一点，循环与淡化就有了分工。读完应做到四件事：说清循环点与交叉淡化各解决什么问题；按先波形后频谱的顺序找到一对点；判断一处音色变薄是不是淡化过长；用长音验收一个改好的循环。文中的 20 到 80 毫秒是起点和示例，用来开始试听，不是固定设置。

## 工作方式

采样器在循环起点与终点之间反复播放，让声音持续。循环点若没有落在波形的整周期上，每次回头都会产生跳变，听起来像脉动或嗡嗡声。常见解法有两种，一是把循环点对齐到过零点或整周期，二是用交叉淡化，让尾部和头部重叠一段，平滑过渡。淡化太短会留下接缝，太长会把两个相位不同的波形叠在一起，产生梳状滤波，音色变薄。起音段通常不参与循环，循环只覆盖稳定段。

## 旋钮与做法

持续音样本的循环区放在波形最稳定的中段，长度取几个周期。交叉淡化从 20 到 80 毫秒起步，按音高调整，低音可以更长。对齐时先看波形再看频谱，别把拍频当成音色。循环点不要放在渐弱段，否则每次回头都听到音量回升。改完循环点，用连续长音检查一分钟。

```image
{"src":"assets/images/prod-sample-loops-and-crossfades.svg","alt":"采样循环与交叉淡化的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample Loops and Crossfades: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 选一段持续音素材，确认起音与衰减都在循环区之外。
2. 在波形上画出最稳定的中段，长度覆盖几个周期。
3. 把起点和终点放到过零点与整周期上，先不加淡化听一遍。
4. 有咔声才加交叉淡化，从 20 到 80 毫秒这个起点试起。
5. 低音区可以把淡化稍微加长，高音区则收短。
6. 看频谱确认没有被挖空的中频或多出的低频。
7. 用连续长音听满一分钟，记录任何规律起伏出现的时刻。
8. 最后在上下两个音区各听一遍，确认循环仍然成立。

## 耳朵要抓的点

听长弦音，注意有没有规律的起伏。听风琴和弦，接缝会让某个音头出现轻微的咔声。听合唱长音，交叉淡化过长时声音会变薄，像被挖掉中频。听低音持续音，循环错位时最容易听成颤音。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["D3","A3","D4"],"label":"长音能否续住","label_en":"Can the long note hold","hint":"按住长音的余韵，听它是否平稳；循环接缝只有在采样器里反复播放同一段时才会出现","hint_en":"Hold the long note and hear whether it stays steady; a loop seam only appears when a sampler repeats the same region"}
```

## 具体案例

用 pdmx-000070 做第一组：巴伯《弦乐柔板》的长弦音没有明显起音，循环点错位会听成脉动，适合按可执行步骤找稳定段。第二组用 cyberhymnal-000000，风琴持续和弦最容易暴露循环接缝，重点听某个音头有没有轻微咔声。第三组用 pdmx-000183，合唱长音的气口与颤音让交叉淡化更难藏，适合判断淡化是否过长、中频是否被挖。三首都列在本页实例里，可以在库中回听核查；这里不给出淡化毫秒的测量结论。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 长音有规律起伏 | 循环点没落在整周期 | 微调首尾到同一相位 |
| 接缝处有咔声 | 跳变没有被平滑 | 加短交叉淡化再听 |
| 声音变薄像挖掉中频 | 淡化过长产生梳状滤波 | 缩短淡化，回听厚度 |
| 长音像在呼吸 | 循环放进了渐弱段 | 把循环移回稳定中段 |
| 低音听成颤音 | 循环错位且周期太短 | 加长循环区并重新对齐 |
| 高音区接缝更明显 | 淡化按低音设置没收回 | 高音区收短淡化再验 |

## 容易弄错的

以为循环点越短越省内存就越好；以为交叉淡化能掩盖任何接缝；以为循环只影响长度，不影响音色。

## 练习与验收标准

练习一：在一段风琴长音上只改循环点、不加淡化，写出首尾对齐前后的听感差别。验收标准是能说明整周期对齐为什么能去掉脉动。

练习二：在 pdmx-000183 上把淡化从短调到你认为过长，写出音色开始变薄的位置。验收标准是能把变薄与梳状滤波联系起来，而不是只说「不好听」。

练习三：找一处有咔声的循环，按可执行步骤从短淡化开始修正。验收标准是能说明为什么先听接缝再决定淡化长度，并给出修正前后的一句对比。

练习四：把同一循环分别设为不淡化与过长淡化，写出两次听感里接缝与厚度的差别。验收标准是能说明淡化长度同时影响接缝和音色厚度，而不只是盖住咔声。

## 相关条目

进一步对照：[[glossary:sampler]]、[[glossary:timbre]]、[[instrument:samplers]]。
:::

::: en

```image
{"src":"assets/images/prod-sample-loops-and-crossfades-en.svg","alt":"采样循环与交叉淡化的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample Loops and Crossfades: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it gets hard

How does a two-second sample hold a ten-second chord without an audible seam?

## Prerequisites and learning goals

First accept one thing: what keeps a sound going is not stretching the sample but having the sampler repeat the same region. With that in place, loops and crossfades have separate jobs. By the end you should be able to do four things: say which problem loop points solve and which one crossfades solve; find a usable pair by looking at the waveform before the spectrum; judge whether a thinning tone means the fade is too long; and accept a fixed loop with a long note. The 20 to 80 ms range here is a starting point for auditioning, not a fixed setting.

## The working principle

The sampler repeats the region between loop start and loop end. If those points do not land on whole cycles, every return creates a jump that reads as pulsing or buzzing. Two fixes are common: align to zero crossings or whole periods, or crossfade so the tail overlaps the head. A short fade leaves a seam; a long one sums two out-of-phase waveforms and produces comb filtering, thinning the tone. The attack stays outside the loop, which covers only the steady portion.

## Knobs and practice

Place the loop in the most stable middle of the waveform and span several periods. Start crossfades at 20 to 80 ms and lengthen them for low notes. Align by eye on the waveform, then confirm on a spectrum so beating is not mistaken for character. Never loop inside a decaying section, or level will rise on every pass. After editing, audition a sustained note for a full minute.

## Executable steps

1. Pick a sustained source and confirm the attack and decay sit outside the loop region.
2. Mark the most stable middle on the waveform, spanning several periods.
3. Put start and end on zero crossings and whole cycles, then listen with no fade first.
4. Add a crossfade only if a click remains, working from the 20 to 80 ms starting range.
5. Lengthen the fade slightly for low notes and shorten it for high ones.
6. Check the spectrum for a scooped midrange or added low end.
7. Listen to a continuous note for a full minute and note when any regular swell appears.
8. Finally listen at the top and bottom of the range to confirm the loop still holds.

## What the ear catches

Hear a long string note and listen for regular undulation. Hear an organ chord, where a seam may click at the attack of one voice. Hear a choir sustain, which thins like a scooped midrange when the crossfade is too long. Hear a low drone, where a misaligned loop is most easily heard as vibrato.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["D3", "A3", "D4"], "label": "Can the long note hold", "label_en": "Can the long note hold", "hint": "Hold the long note and hear whether it stays steady; a loop seam only appears when a sampler repeats the same region", "hint_en": "Hold the long note and hear whether it stays steady; a loop seam only appears when a sampler repeats the same region"}
```

## A concrete case

Use pdmx-000070 for the first pair: the long string tone from Barber's Adagio has no obvious attack, and a misplaced loop reads as a pulse, which suits finding the steady stretch with the executable steps. The second is cyberhymnal-000000, where an organ sustained chord exposes a loop seam most easily; listen for a slight click at the head of one voice. The third is pdmx-000183, where breath and vibrato in a choir sustain make a crossfade harder to hide, ideal for judging whether the fade is too long and the midrange scooped. All three are in this page's instance list and can be re-listened to in the library; no measured fade values are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Regular undulation on a long note | Loop points not on whole cycles | Nudge head and tail to the same phase point |
| A click at the seam | A jump is not smoothed | Add a short crossfade and listen again |
| The tone thins like a scooped midrange | Fade too long, causing comb filtering | Shorten the fade and re-listen for body |
| The sustain breathes | Loop sits inside a fading section | Move the loop back to the stable middle |
| A low note reads as vibrato | Misaligned loop with too short a period | Lengthen the loop region and re-align |
| The seam is clearer high up | Fade kept at a low-note setting | Shorten the fade for the high register and recheck |

## Easy to get wrong

That a shorter loop always saves memory without cost; that a crossfade hides any seam; that looping affects length but not timbre.

## Exercises and acceptance criteria

Exercise one: change only the loop points on an organ sustain, with no fade, and write down the difference before and after alignment. The acceptance criterion is explaining why whole-cycle alignment removes the pulse.

Exercise two: on pdmx-000183 move the fade from short to longer than you think right, and note where the tone starts to thin. The acceptance criterion is linking the thinning to comb filtering rather than just saying it sounds worse.

Exercise three: find a loop with a click and correct it following the executable steps from a short fade. The acceptance criterion is explaining why you listen to the seam before deciding fade length, plus one sentence of comparison before and after.

Exercise four: set the same loop once with no fade and once with an overlong fade, and write down the difference in seam and body. The acceptance criterion is saying that fade length affects both the seam and the thickness of the tone, not only the click.

## Related entries

See also: [[glossary:sampler]], [[glossary:timbre]], [[instrument:samplers]].
:::

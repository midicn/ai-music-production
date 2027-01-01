---
id: sample-loop-points
site: prod
cat: B4
order: 494
title: 采样循环点
title_en: Finding Sample Loop Points
summary: 循环点要落在稳定段与整周期上，还要经得起移调和立体声检查。
summary_en: A loop point belongs on a steady, whole-cycle stretch, and must survive transposition and a stereo check.
level: standard
tags: [循环点, 采样, 波形, 移调]
tags_en: [loop point, sampling, waveform, transposition]
alias: [采样循环点, 循环起点, 循环终点, loop start, loop end, sustain loop]
links:
  - "[[glossary:sampler]]"
  - "[[glossary:timbre]]"
  - "[[instrument:samplers]]"
instances:
  - cyberhymnal-000000 | 风琴持续和弦没有起音后的衰减，循环接缝最容易听成脉动
  - pdmx-000070 | 巴伯《弦乐柔板》的长弦音，循环点错位会变成有规律的起伏
  - cyberhymnal-000005 | 四声部赞美诗的风琴长音，低音声部最适合检查循环是否漂移
sources:
  - SFZ Format 规范，loop_start、loop_end 与 loop_mode 的定义（公开规范）。
  - Native Instruments Kontakt 手册，Wave Editor 的循环与交叉淡化（官方文档）。
  - Ken C. Pohlmann, Principles of Digital Audio，采样回放与接缝。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
一段两秒的风琴录音要撑住二十秒的和弦，靠的是让波形在一个稳定段里转圈，不是把样本拉长。循环点就是那个圈的起点和终点。

## 两秒的样本要撑二十秒

起音与衰减都留在循环外，只有中段最平稳的波形参与反复。循环点落进渐弱段，每转一圈电平就回升一次，长音会听成呼吸；落在颤音的某一侧，颤音被冻住，声音变得机械。循环区太短，反复会变成一个音高，叠在原来的音上。

## 读者前提与学习目标

只要你能在一张波形图上认出起音、稳定段和衰减，就够开始。本节不要求会写采样器格式，只要你愿意边听边改。读完应做到四件事：说清循环点为什么必须避开起音与衰减；按可执行顺序找到一对可用点；断言移调后循环是否仍然成立；判断哪些素材根本不该循环。文中的 20 到 80 毫秒与移调一个八度都是起点和示例，用来建立检查习惯，不是通用设置。

## 循环的四种设置

| 形态 | 用在哪 | 听感风险 |
|---|---|---|
| 单向前进 | 最常见的持续音 | 接缝不在整周期时听到脉动 |
| 交替往返 | 波形左右对称的素材 | 方向反转处多出瞬态 |
| 释音循环 | note-off 之后的尾音 | 尾音被无限延长，像卡住 |
| 一次性 | 打击、拨弦、钢琴 | 循环反而破坏自然衰减 |

持续音用单向前进；交替往返多用于波形对称的合成素材，原声录音里少见。释音循环要单独设，别和持续循环共用同一对点。

## 找点的顺序

1. 在波形上找振幅稳定、泛音不变的中段，避开起音与衰减。
2. 起点与终点先对齐过零点，再微调到整周期。
3. 先不加淡化听接缝，有咔声再加 20 到 80 毫秒的交叉淡化。
4. 用频谱看有没有多出低频，或中频被梳状滤波挖空。
5. 上下各移一个八度，再听一遍。

对齐时看波形，也看频谱。拍频有时像音色，其实是两个相位不同的波形叠在一起。交叉淡化能盖住咔声，盖不住相位差；淡化越长，梳状滤波越明显。

```image
{"src":"assets/images/prod-sample-loop-points.svg","alt":"采样循环点的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Finding Sample Loop Points: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 确认素材属于持续类而不是衰减类，先决定用单向前进还是释音循环。
2. 在波形上标出起音结束与衰减开始的位置，把候选区间限制在中间。
3. 把起点先放到过零点，再左右微调到整周期，记下此时的位置。
4. 把终点放到同样的相位位置，让首尾波形对齐。
5. 先不加淡化，用长音听有没有咔声或脉动。
6. 有咔声才加交叉淡化，从 20 到 80 毫秒的起点慢慢试。
7. 用频谱检查是否多出低频或被挖空中频，判断淡化是否过长。
8. 把循环存成预设后，再按移调与立体声两项复查。

## 移调之后才见真章

采样升高八度，循环缩短一半，反复频率也翻倍。整周期的循环移调后仍是整周期，非整周期的循环会把新的脉动暴露出来。立体声还要查左右声道：两边循环点差几个采样，声像会随每次回头轻微摆动。用长音听一分钟，再换到高低两个音区各听一遍。

## 具体案例

用 cyberhymnal-000000 做第一组：风琴持续和弦没有起音后的衰减，循环接缝最容易听成脉动，适合按找点顺序检查首尾相位。第二组用 pdmx-000070，巴伯《弦乐柔板》的长弦音，循环点错位会变成有规律的起伏，重点听起伏是否随长音持续。第三组用 cyberhymnal-000005，四声部赞美诗的风琴长音，低音声部最适合检查循环是否漂移。三首都列在本页实例里，可以在库中回听核查；这里不给出循环点的采样编号或测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 长音像在呼吸 | 循环落进渐弱段 | 把循环区间移回振幅稳定的中段 |
| 有规律的脉动 | 首尾不在整周期 | 微调起点与终点到同一相位 |
| 听到咔声 | 接缝有跳变 | 加短交叉淡化，再查相位 |
| 中频被挖空 | 淡化过长产生梳状滤波 | 缩短交叉淡化，回听音色厚度 |
| 移调后出现新脉动 | 循环不是整周期 | 重新对齐到整周期再移调复查 |
| 声像来回摆 | 左右声道循环点不一致 | 让两声道使用同样的循环点 |

## 不该循环的样本

钢琴、拨弦与打击的尾音本来就在衰减，循环会把它们变成持续音。带长颤音的人声或弦乐，循环锁住一个相位，颤音会失去方向。呼吸声与弓噪这类噪声素材，循环容易形成周期性的喘息。遇到这些素材，宁可把样本录长，或用多条样本拼接，也不要硬找一对点。

## 练习与验收标准

练习一：在一段风琴长音上只改循环点、不加淡化，写出首尾对齐前后的听感差别。验收标准是能说明整周期对齐为什么能去掉脉动。

练习二：用 pdmx-000070 检查移调后的循环，写出高一个八度后脉动是否出现。验收标准是能把新脉动与相位不对齐联系起来。

练习三：找一处移调后出现新脉动的循环，按可执行步骤重新对齐到整周期。验收标准是能说明为什么整周期循环移调后仍成立，并给出修正前后的一句对比。

练习四：在同一段风琴长音上比较整周期对齐与差几个采样两种循环，写出移调后各自的差别。验收标准是能把声像漂移与左右声道循环点不一致联系起来。

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"blown","phrase":["C3","G3","C4","E4"],"label":"风琴长音里的接缝","label_en":"A seam inside an organ sustain","hint":"听长音是否平稳；循环接缝只在采样器反复播放同一段时出现","hint_en":"Hear whether the sustain stays steady; a loop seam appears only when a sampler repeats the same region"}
```

## 相关条目

进一步对照：[[glossary:sampler]]、[[glossary:timbre]]、[[instrument:samplers]]。
:::

::: en
A two-second organ recording has to hold a twenty-second chord. The sample is not stretched; the waveform circles through a steady stretch, and the loop points mark where that circle starts and ends.

```image
{"src":"assets/images/prod-sample-loop-points-en.svg","alt":"采样循环点的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Finding Sample Loop Points: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Two seconds holding twenty

The attack stays outside the loop, the decay stays outside it, and only the calm middle repeats. Put the loop inside a fading section and the level rises on every pass, so the sustain breathes. Put it on one side of a vibrato cycle and the vibrato freezes. Make the loop short enough and its repetition becomes a pitch sitting on top of the note.

## Prerequisites and learning goals

If you can recognise attack, steady stretch and decay on a waveform display, that is enough to begin. No sampler format knowledge is required, only a willingness to listen and adjust. By the end you should be able to do four things: say why loop points must avoid the attack and the decay; find a usable pair in a set order; state whether the loop still holds after transposition; and decide which material should not be looped at all. The 20 to 80 ms range and the octave transposition here are starting points and examples for building a checking habit, not universal settings.

## Four loop settings

| Shape | Where it is used | Audible risk |
|---|---|---|
| Forward | The usual sustained note | Pulses when the seam misses a whole cycle |
| Alternating | Material with a symmetrical waveform | A new transient where direction reverses |
| Release loop | The tail after note-off | The tail never ends and sounds stuck |
| One-shot | Percussion, plucked strings, piano | Looping destroys the natural decay |

Sustains usually run forward. Alternating loops suit synthetic material whose waveform is already symmetrical and are rare in acoustic recordings. A release loop needs its own points; do not share them with the sustain.

## The order to work in

1. Find a middle stretch with steady amplitude and stable overtones, away from attack and decay.
2. Align start and end to zero crossings, then nudge them onto whole cycles.
3. Listen without a fade first; add a 20 to 80 ms crossfade only if a click remains.
4. Check the spectrum for added low end or a scooped midrange from comb filtering.
5. Transpose an octave up and down and listen again.

Watch the waveform and the spectrum. Beating can pass for tone colour when it is really two out-of-phase waveforms summed. A crossfade hides a click but not a phase difference, and a longer fade makes the comb filtering clearer.

## Executable steps

1. Confirm the material is sustained rather than decaying, then choose forward or release loop mode.
2. Mark where the attack ends and the decay begins, and restrict the candidate region to the middle.
3. Put the start on a zero crossing, then nudge it to a whole cycle and note the position.
4. Put the end at the same phase point so head and tail line up.
5. Listen with no fade first and check for a click or a pulse on a long note.
6. Add a crossfade only if a click remains, working from the 20 to 80 ms starting range.
7. Check the spectrum for added low end or a scooped midrange and judge whether the fade is too long.
8. Save the points into a preset, then recheck transposition and stereo.

## Transposition is the real test

Raise the sample an octave and the loop lasts half as long in time, so its repetition rate doubles. A whole-cycle loop stays whole; a loop that only looked aligned reveals a new pulse. In stereo, check both channels: a few samples of difference between left and right makes the image drift on every pass. Audition a sustain for a minute, then try it at the top and bottom of the range.

## A concrete case

Use cyberhymnal-000000 for the first pair: an organ sustained chord with no decay after the attack, where a loop seam is most easily heard as a pulse, which suits checking head and tail phase with the working order above. The second is pdmx-000070, the long string tone from Barber's Adagio, where a misplaced loop becomes a regular swell; listen for whether the swell keeps returning through the note. The third is cyberhymnal-000005, a four-part hymn with organ sustains, whose low voice is the best place to hear whether the loop drifts. All three are in this page's instance list and can be re-listened to in the library; no sample indexes or measurement figures are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The sustain breathes | Loop sits inside a fading section | Move the loop back to a steady-amplitude middle |
| Regular pulsing | Head and tail are not on the same cycle | Nudge start and end to the same phase point |
| A click is audible | The seam jumps | Add a short crossfade and recheck phase |
| Midrange is scooped | Fade too long, causing comb filtering | Shorten the crossfade and re-listen for body |
| A new pulse appears after transposition | Loop is not a whole cycle | Re-align to a whole cycle and recheck transposition |
| The image drifts | Left and right loop points differ | Use the same loop points in both channels |

## Samples that should not loop

Piano, plucked strings and percussion are already decaying. A loop turns that decay into a drone that sounds like an organ. A voice or string line with slow vibrato locks one phase and loses its direction. Breath and bow noise can turn into a periodic gasp. For these, record a longer sample or stitch several takes instead of forcing a pair of points.

## Exercises and acceptance criteria

Exercise one: change only the loop points on an organ sustain, with no fade, and write down the difference before and after alignment. The acceptance criterion is explaining why whole-cycle alignment removes the pulse.

Exercise two: use pdmx-000070 to check the loop after transposition and note whether a pulse appears an octave higher. The acceptance criterion is linking a new pulse to phase misalignment.

Exercise three: find a loop that pulses after transposition and re-align it to a whole cycle following the executable steps. The acceptance criterion is explaining why a whole-cycle loop survives transposition, plus one sentence of comparison before and after.

Exercise four: compare a whole-cycle loop with one a few samples off on the same organ sustain and write down the difference after transposition. The acceptance criterion is linking image drift to mismatched left and right loop points.

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"blown","phrase":["C3","G3","C4","E4"],"label":"A seam inside an organ sustain","label_en":"A seam inside an organ sustain","hint":"Hear whether the sustain stays steady; a loop seam appears only when a sampler repeats the same region","hint_en":"Hear whether the sustain stays steady; a loop seam appears only when a sampler repeats the same region"}
```

## Related entries

See also: [[glossary:sampler]], [[glossary:timbre]], [[instrument:samplers]].
:::

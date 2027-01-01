---
id: electronic-arranging
site: prod
cat: A2
title: 电子编曲
title_en: Electronic Arranging
summary: 电子编曲先定低频与骨架，再用删层和滤波做段落。
summary_en: Electronic arranging sets the low end and skeleton first, then shapes sections by muting and filtering.
level: standard
tags: [编曲, 电子, 织体]
tags_en: [arranging, electronic, texture]
alias: [电子编曲, 电子音乐编配, electronic arranging, electronic production]
links:
  - "[[glossary:ostinato]]"
  - "[[glossary:timbre]]"
  - "[[instrument:polysynth]]"
  - "[[instrument:electronic-drums]]"
instances:
  - oga-000067 | 迷幻 trance 循环，方波与锯齿主音分层叠加，低音由合成贝斯承担
  - oga-000287 | quantum 循环，鼓组、锯齿合成器与贝斯各占一层，结构清楚
  - groove-000006 | 138 BPM 流行鼓循环，底鼓与军鼓先定骨架，可作电子编曲的起点
sources:
  - The New Grove Dictionary of Music and Musicians, 2nd ed., entry Electronic Music（Oxford University Press），用于核对电子音色与分层概念
  - Curtis Roads, The Computer Music Tutorial（MIT Press, 1996），用于核对循环、滤波与电平操作
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
电子编曲从循环与音色开始。鼓、贝斯、主音与铺底各占一层，先用八小节立住骨架，再决定哪里加、哪里删。它的段落感更多来自滤波、静音与低频进出，而不是写更多音符。

## 读者前提与学习目标

读这篇之前，你需要能在工程里认出鼓、贝斯、主音与铺底四条轨，并把低频单独监听。不需要会用特定合成器，但要能把滤波截止频率画成一条随时间变化的线。读完你应该能回答四个问题：八小节的骨架里必须留哪几层，频段怎样分工，副歌前进出什么，以及滤波与静音开关各适合什么场合。段落感来自这些决定，而不是音符数量。

## 问题
循环层层叠加，每段听起来一样。低频与鼓抢同一块空间，主音色反而被埋住。

## 织体或频段
按频段分工。次低频给底鼓与超低音，中低频给和弦与琶音，中高频给主音与人声，高频给镲片与空气。低频保持单声道，宽度留给中高频。

## 做法
先做八小节循环，只留鼓、贝斯与一个主音色。每八小节换一层，加铺底、换滤波或加打击。副歌前用一两小节降层或降频，进入时只加回低频与鼓。用自动化写滤波与音量，不要只靠静音开关。

## 听什么
听迷幻 trance 循环里方波与锯齿主音怎样叠加。听 quantum 循环里鼓、锯齿合成器与贝斯的分工。再听流行鼓循环，注意底鼓与军鼓怎样先定骨架。

## 常见误解
电子编曲不等于音色堆叠，删层与滤波更能制造段落。低音也不是越宽越好，单声道更稳。

```audiolab
{"type":"instrument","gm":"Lead 2 (sawtooth)","synth":"plucked","phrase":["C4","C4","G4","C4","A4","G4","E4","D4"],"label":"锯齿主音的音型","label_en":"A sawtooth lead figure","hint":"先听音型本身，再想象滤波慢慢打开时它怎样变亮","hint_en":"Hear the figure first, then imagine the filter opening to brighten it"}
```

```image
{"src":"assets/images/prod-electronic-arranging.svg","alt":"电子编曲的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Electronic Arranging: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，新建一个八小节循环，只放鼓、贝斯与一个主音色，别的都静音。第二步，按频段分工：次低频给底鼓与超低音，中低频给和弦与琶音，中高频给主音与人声，高频给镲片与空气，低频保持单声道。第三步，每八小节只改一层，加铺底、换滤波或加打击，一次不要动两样。第四步，副歌前一两小节降层或降频，进入时只加回低频与鼓。第五步，把滤波与电平写成自动化曲线，不用静音开关硬切。小节数是起点示例。

## 具体案例

以 oga-000067 的迷幻 trance 循环为例，方波与锯齿主音分层叠加，低音由合成贝斯承担，可以先单独听这两层主音，再想象滤波打开时亮度怎样变化。oga-000287 的 quantum 循环里，鼓组、锯齿合成器与贝斯各占一层，结构清楚，适合逐层核对频段分工有没有重叠。groove-000006 是 138 BPM 的流行鼓循环，底鼓与军鼓先定骨架，可以作为八小节起步的模板。三条都能直接听，不需要虚构段落。

## 失败案例与排查

第一种失败是每段听起来一样，原因是循环层层叠加却从不减层，排查时数一数每八小节有没有至少一样东西改变。第二种是低频与鼓抢位置、主音被埋，把次低频只留给底鼓与超低音，中高频让给主音。第三种是副歌进入没有冲击，多半是前面没有降层，补一两小节降频。第四种是用静音开关硬切，听起来像断线，改成滤波与电平的自动化。

| 症状 | 先查什么 | 处理动作 |
|---|---|---|
| 每段听起来一样 | 每八小节有没有改动一层 | 加铺底、换滤波或加打击，只改一样 |
| 主音被埋 | 次低频是否堆了多件乐器 | 只留底鼓与超低音在次低频 |
| 副歌进入没冲击 | 前一两小节有没有降层 | 降层或降频，进入时只加回低频与鼓 |
| 切换像断线 | 是否用了静音开关 | 改用滤波与电平自动化 |
| 低频发飘 | 低频是否被做成宽立体声 | 把低频收回单声道 |

## 练习与验收标准

练习时做一个八小节循环，按五步做出两个段落，再按三条验收：把主音单独播放，能听出滤波开合带来的亮度变化；把低频单独播放，确认底鼓与超低音之外没有别的乐器长期占据次低频；蒙住画面听两个段落，能说出哪一层进了、哪一层撤了。三条都过，说明段落感来自分层与滤波。不过关时回到对应步骤，先改层次与滤波，不要靠加更多音符掩盖。

每次练习存两份对照：一份只有鼓与贝斯，一份是完整两段循环，都从第一拍对齐。先听骨架版确认低频没有多件乐器重叠，再听完整版数一数每八小节改了哪一层。把滤波截止的自动化曲线截图随工程存档，下一轮按图核对，避免凭记忆说不清段落是怎么做出来的。

复核时把每八小节一行写进表格，列出该段改了哪一层：加铺底、换滤波或加打击，只记一项。回听时按表逐段核对，若某一段表里没写改动而听起来有变化，说明有别的参数被误改，回到该段检查自动化。把滤波曲线与层表一起归档，下一轮按表复盘，不必凭记忆重做。每次只改一项，改完隔一天再听，段落差异仍清楚才算成立。另留一份没有滤波只有干声的对照版，与完成版交替播放，确认亮度变化来自滤波而不是音色本身换了。若干声版已经听起来不同，说明换错了音色，回到第一步重选。

## 相关条目

进一步对照：[[glossary:ostinato]]、[[glossary:timbre]]、[[instrument:polysynth]]、[[instrument:electronic-drums]]。
:::

::: en
Electronic arranging starts with loops and timbre. Drums, bass, lead and pad each occupy a layer. Build an eight-bar skeleton first, then decide what to add or remove. Sections come more from filtering, muting and low-end entries than from writing extra notes.

```image
{"src":"assets/images/prod-electronic-arranging-en.svg","alt":"电子编曲的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Electronic Arranging: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

Before reading, you should be able to identify the drum, bass, lead and pad tracks in a session and monitor the low end on its own. You do not need a particular synthesiser, but you must be able to draw a filter cutoff as a line that changes over time. By the end you should answer four questions: which layers must be in an eight-bar skeleton, how the frequency ranges are divided, what enters and leaves before a chorus, and when filtering or a mute switch is the right tool. Section identity comes from these decisions, not from note count.

## The problem
Loops stack up and every section sounds the same. The bass and kick fight for the same space, and the lead disappears underneath.

## Texture or frequency band
Assign frequency ranges. Sub-bass goes to the kick and sub, low-mid to chords and arpeggios, upper-mid to lead and voice, highs to hats and air. Keep the low end mono and leave width for the upper range.

## Approach
Make an eight-bar loop with only drums, bass and one lead. Change one layer every eight bars by adding a pad, moving a filter or adding percussion. Drop a layer or filter the low end for one or two bars before a chorus, then bring back only bass and drums. Automate filter and level rather than relying on mute switches.

## What to listen for
Hear the square and saw leads stack in a trance loop. Hear the drums, saw synth and bass divide their roles in the quantum loop. Then hear a pop drum loop and notice how kick and snare set the skeleton first.

## Common misunderstandings
Electronic arranging is not stacking timbres, since muting and filtering create sections more clearly. A wider bass is not always better, and mono is steadier.

```audiolab
{"type": "instrument", "gm": "Lead 2 (sawtooth)", "synth": "plucked", "phrase": ["C4", "C4", "G4", "C4", "A4", "G4", "E4", "D4"], "label": "A sawtooth lead figure", "label_en": "A sawtooth lead figure", "hint": "先听音型本身，再想象滤波慢慢打开时它怎样变亮", "hint_en": "Hear the figure first, then imagine the filter opening to brighten it"}
```

## Actionable steps

First, build an eight-bar loop with only drums, bass and one lead; mute everything else. Second, divide by frequency: sub-bass for the kick and sub, low-mid for chords and arpeggios, upper-mid for lead and voice, highs for hats and air, with the low end kept mono. Third, change only one layer every eight bars, adding a pad, moving a filter or adding percussion, never two at once. Fourth, drop a layer or filter the low end for one or two bars before the chorus, then bring back only bass and drums. Fifth, write filter and level as automation curves instead of hard mute switches. Bar counts are starting examples.

## A concrete case

In the psychedelic trance loop oga-000067, square and saw leads are stacked and the bass is a synth bass; listen to those two lead layers alone, then imagine how opening the filter changes the brightness. In the quantum loop oga-000287, drums, saw synth and bass each hold one layer with a clear structure, useful for checking whether frequency roles overlap. groove-000006 is a 138 BPM pop drum loop where kick and snare set the skeleton first, a workable template for an eight-bar start. All three are directly listenable, with no invented sections.

## Failure cases and how to troubleshoot

The first failure is that every section sounds the same, because loops keep stacking without ever dropping a layer; check whether something changes every eight bars. The second is the bass and kick fighting while the lead disappears; give sub-bass only to the kick and sub, and leave upper-mid to the lead. The third is a chorus with no impact, usually because nothing dropped before it; add a bar or two of filtering. The fourth is a hard mute switch that sounds like a cut; replace it with filter and level automation.

| Symptom | Check first | Action |
|---|---|---|
| Every section sounds the same | Whether a layer changes every eight bars | Add a pad, move a filter or add percussion, one at a time |
| Lead buried | Several instruments stacked in sub-bass | Leave sub-bass only to kick and sub |
| Chorus has no impact | Whether anything dropped before it | Drop or filter a layer, then bring back bass and drums |
| Transition sounds like a cut | Whether a mute switch was used | Replace with filter and level automation |
| Low end feels unstable | Whether the low end was widened | Return the low end to mono |

## Practice and acceptance criteria

Practise with an eight-bar loop and make two sections using the five steps, then self-check against three conditions: solo the lead and hear brightness change as the filter opens and closes; solo the low end and confirm nothing but kick and sub occupies sub-bass for long; listen to the two sections with the screen hidden and name which layer entered and which left. If all three hold, section identity comes from layering and filtering. If one fails, return to that step and change layers and filtering rather than adding more notes.

## Related entries

See also: [[glossary:ostinato]], [[glossary:timbre]], [[instrument:polysynth]], [[instrument:electronic-drums]].
:::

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
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
电子编曲从循环与音色开始。鼓、贝斯、主音与铺底各占一层，先用八小节立住骨架，再决定哪里加、哪里删。它的段落感更多来自滤波、静音与低频进出，而不是写更多音符。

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

## 上手操作

第一步，新建一个八小节循环，只放鼓、贝斯与一个主音色，别的都静音。第二步，按频段分工：次低频给底鼓与超低音，中低频给和弦与琶音，中高频给主音与人声，高频给镲片与空气，低频保持单声道。第三步，每八小节只改一层，加铺底、换滤波或加打击，一次不要动两样。第四步，副歌前一两小节降层或降频，进入时只加回低频与鼓。第五步，把滤波与电平写成自动化曲线，不用静音开关硬切。小节数是起点示例。

## 常见故障定位

第一种失败是每段听起来一样，原因是循环层层叠加却从不减层，排查时数一数每八小节有没有至少一样东西改变。第二种是低频与鼓抢位置、主音被埋，把次低频只留给底鼓与超低音，中高频让给主音。第三种是副歌进入没有冲击，多半是前面没有降层，补一两小节降频。第四种是用静音开关硬切，听起来像断线，改成滤波与电平的自动化。

| 症状 | 先查什么 | 处理动作 |
|---|---|---|
| 每段听起来一样 | 每八小节有没有改动一层 | 加铺底、换滤波或加打击，只改一样 |
| 主音被埋 | 次低频是否堆了多件乐器 | 只留底鼓与超低音在次低频 |
| 副歌进入没冲击 | 前一两小节有没有降层 | 降层或降频，进入时只加回低频与鼓 |
| 切换像断线 | 是否用了静音开关 | 改用滤波与电平自动化 |
| 低频发飘 | 低频是否被做成宽立体声 | 把低频收回单声道 |

## 相关条目

进一步对照：[[glossary:ostinato]]、[[glossary:timbre]]、[[instrument:polysynth]]、[[instrument:electronic-drums]]。
:::

::: en
Electronic arranging starts with loops and timbre. Drums, bass, lead and pad each occupy a layer. Build an eight-bar skeleton first, then decide what to add or remove. Sections come more from filtering, muting and low-end entries than from writing extra notes.

```image
{"src":"assets/images/prod-electronic-arranging-en.svg","alt":"电子编曲的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Electronic Arranging: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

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

## Failure cases and how to troubleshoot

The first failure is that every section sounds the same, because loops keep stacking without ever dropping a layer; check whether something changes every eight bars. The second is the bass and kick fighting while the lead disappears; give sub-bass only to the kick and sub, and leave upper-mid to the lead. The third is a chorus with no impact, usually because nothing dropped before it; add a bar or two of filtering. The fourth is a hard mute switch that sounds like a cut; replace it with filter and level automation.

| Symptom | Check first | Action |
|---|---|---|
| Every section sounds the same | Whether a layer changes every eight bars | Add a pad, move a filter or add percussion, one at a time |
| Lead buried | Several instruments stacked in sub-bass | Leave sub-bass only to kick and sub |
| Chorus has no impact | Whether anything dropped before it | Drop or filter a layer, then bring back bass and drums |
| Transition sounds like a cut | Whether a mute switch was used | Replace with filter and level automation |
| Low end feels unstable | Whether the low end was widened | Return the low end to mono |

## Related entries

See also: [[glossary:ostinato]], [[glossary:timbre]], [[instrument:polysynth]], [[instrument:electronic-drums]].
:::

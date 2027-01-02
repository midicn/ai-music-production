---
id: timeline-vs-sequencer
site: prod
cat: A1
title: 时间线与音序器
title_en: Timeline and Sequencer
summary: 两种组织音乐时间的界面，决定你先想秒还是先想小节。
summary_en: Two ways to organise musical time, one counting seconds and one counting bars, and how that choice shapes editing.
level: standard
tags: [DAW, 时间线, 音序器, 工作流]
tags_en: [DAW, timeline, sequencer, workflow]
alias: [时间线, 音序器, 线性编辑, timeline, sequencer]
links:
  - "[[glossary:daw]]"
  - "[[glossary:automation]]"
  - "[[period:baroque]]"
instances:
  - oga-000018 | 短循环的城堡配乐，按小节复制与变奏最顺手
  - atepp-003869 | 自由速度的钢琴奏鸣曲，段落靠绝对时间定位
  - pdmx-000531 | 十四分钟的协奏曲，通篇结构需要时间线总览
sources:
  - 时间线与音序器的界面差异——依据来自 DAW 文档与音序软件说明。
  - 速度轨、吸附与片段时间基准的用法，对照数字音频工作流惯例整理。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
时间线按秒走，音序器按小节走。多数 DAW 两者都有，差别不在功能，而在你第一眼看到什么。

## 卡住的地方

给画面配乐，要卡在台词后两秒；做舞曲，要让八小节循环严丝合缝。两种任务对时间的提问不同，界面若逼你用另一单位思考，就会多出换算。

## 为什么这样有效

时间线以绝对时间为横轴，片段自由摆放，适合对白、音效与画面同步。音序器以拍和小节为单位，循环、量化与复制是原生动作。现代 DAW 常共用一条时间线，只切换标尺与吸附，区别在习惯，不在品类。

## 参数与取舍

看标尺单位、速度轨与吸附。有渐慢、自由速度或同步点时，用绝对时间；节拍稳定的段落用音乐时间。循环片段要确认起点落在拍上，速度变化时检查片段是否跟随。

## 耳朵要抓的点

先听一段按小节循环的配乐，再听一首速度自由的钢琴曲。前者让你数拍，后者让你看秒。把同一短句放进两种视图，注意先找网格还是时间点。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","G4","E4","C5"],"label":"同一材料换一种时间观","label_en":"One phrase under two views of time","hint":"先听循环感，再想它落在时间线的哪里","hint_en":"Hear the loop first, then place it on a timeline"}
```

## 容易弄错的

时间线不只属于影视，音序器也不只属于电子音乐。决定因素是素材有无稳定拍点，以及你要不要跟画面某一帧对齐。

## 为什么这些判据成立

给画面配乐要卡在台词后两秒，做舞曲要让八小节循环严丝合缝；两种任务对时间的提问不同，界面若逼你用另一单位思考，就会多出一层换算。时间线以绝对时间为横轴，片段可以放在任何一秒，因此对白、音效与画面同步是原生动作；音序器以拍和小节为单位，循环、量化与复制片段是原生动作，因此对稳定律动最顺手。现代 DAW 常共用一条时间线，只切换标尺与吸附，区别在习惯而不在品类，所以把两者当成两个软件来学是多余的学习成本。看标尺单位、速度轨与吸附，就能知道当前工程把哪一种时间当主尺：有渐慢、自由速度或同步点时，绝对时间更可靠；节拍稳定的段落用音乐时间更快。循环片段要确认起点落在拍上，否则每次重复都会差一点；速度变化时检查片段是否跟随，否则音乐时间会与绝对时间脱钩。时间线不只属于影视，音序器也不只属于电子音乐；决定因素是素材有无稳定拍点，以及要不要对齐某一帧。

```image
{"src":"assets/images/prod-timeline-vs-sequencer.svg","alt":"时间线与音序器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Timeline and Sequencer: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先问任务，起点是列出这一段的对齐对象：台词、画面帧，还是八小节循环。
2. 有渐慢、自由速度或同步点时，起点是把标尺切到绝对时间，再用秒定位事件。
3. 节拍稳定的段落起点是切到拍与小节，让循环、量化与复制成为原生动作。
4. 检查速度轨，起点是确认有没有渐快渐慢；若有一条曲线，记录音乐时间与绝对时间在哪里开始分岔。
5. 循环片段起点是让起点落在拍上，再听一次首尾接缝有没有多出空白。
6. 速度变化时起点是检查片段是否跟随；不跟随的片段要重新对齐到速度图。
7. 把同一短句分别放进两种视图，起点是留意自己先找网格还是时间点，记录哪一种更省事。
8. 回到本页 audiolab，先听四音材料的循环感，再想它落在时间线的哪一秒；若你能说出哪种任务该用哪种单位，这套判据已经可用。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 台词后的同步点总是差一点 | 用小节单位去找绝对时间点 | 起点是把标尺切到秒，再重新定位 |
| 循环首尾有空白或抢拍 | 片段起点没落在拍上 | 起点是把起点吸附到拍，再听接缝 |
| 速度变化后片段错位 | 片段没有跟随速度轨 | 起点是检查片段时间基准，再对齐速度图 |
| 数小节比数秒还累 | 素材没有稳定拍点 | 起点是改用绝对时间，不要硬套网格 |
| 以为时间线只给影视用 | 把界面当成品类标签 | 起点是按任务选单位，而不是按软件分类 |
| 自由速度段落被量化削平 | 在音乐时间视图里做量化 | 起点是切到绝对时间，保留演奏的伸缩 |
| 两种视图改出两个版本 | 同一工程里混用主尺没有约定 | 起点是明确当前段落用哪种单位，再统一编辑 |

### 相关条目

进一步对照：[[glossary:daw]]、[[glossary:automation]]、[[period:baroque]]。
:::

::: en
A timeline counts seconds; a sequencer counts bars. Most DAWs offer both, and the difference is less about features than about what you see first.

```image
{"src":"assets/images/prod-timeline-vs-sequencer-en.svg","alt":"时间线与音序器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Timeline and Sequencer: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it snags

A cue must land two seconds after a line; a dance track must loop eight bars without a seam. The two tasks ask different questions about time, and an interface that forces the other unit adds mental arithmetic.

## Why it works

A timeline uses absolute time as its horizontal axis, so clips can sit anywhere and follow dialogue, effects or picture. A sequencer works in beats and bars, where looping, quantising and pattern copying are native actions. Modern DAWs often share one timeline and switch only the ruler and snap, so the difference is habit, not product category.

## Settings and trade-offs

Watch the ruler unit, tempo map and snap. Use absolute time for ritardandi, free tempo or picture sync points; use musical time for steady sections. Check that loop starts fall on beats, and that clips follow when tempo changes.

## What the ear catches

Hear a cue that loops by bars, then a free-tempo piano sonata. The first makes you count; the second makes you watch seconds. Place the same short phrase in both views and notice whether you look for a grid or a time point first.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C4", "G4", "E4", "C5"], "label": "One phrase under two views of time", "label_en": "One phrase under two views of time", "hint": "先听循环感，再想它落在时间线的哪里", "hint_en": "Hear the loop first, then place it on a timeline"}
```

## Walkthrough

1. Ask about the task first, starting by listing what this passage must align to: dialogue, a picture frame, or an eight-bar loop.
2. With ritardandi, free tempo or sync points, start by switching the ruler to absolute time and locating events in seconds.
3. For steady sections, start by switching to beats and bars so looping, quantising and copying become native actions.
4. Check the tempo track, starting with whether any acceleration or slowing exists; if there is a curve, note where musical and absolute time begin to diverge.
5. For a loop, start by landing its downbeat on a beat, then listen to the seam for an extra gap.
6. When tempo changes, start by checking whether clips follow; clips that do not must be realigned to the tempo map.
7. Put the same short phrase into both views, starting with which you look for first, the grid or the time point, and note which is less effort.
8. Return to the audiolab on this page, hear the four-note material loop, then place it on a second marker on the timeline. If you can say which task wants which unit, the criteria are working.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| A sync point after the line is always slightly off | Bars were used to find an absolute time | Start by switching the ruler to seconds and locating it again |
| A loop has a gap or jumps the beat | The clip start is not on a beat | Start by snapping the start to the beat and listening to the seam |
| Clips misalign after a tempo change | Clips do not follow the tempo track | Start by checking the clip time base and realigning to the map |
| Counting bars is harder than counting seconds | The material has no steady pulse | Start by using absolute time rather than forcing a grid |
| A timeline is assumed to be film-only | The interface is treated as a category label | Start by choosing the unit by task, not by software type |
| A free passage is flattened by quantisation | Quantising in a musical-time view | Start by switching to absolute time and keeping the performance stretch |
| Two views produce two versions | No agreement on which ruler is primary | Start by deciding the unit per passage and editing consistently |

## Exercises and acceptance criteria

Exercise one: locate an event two seconds after a line in both seconds and bars. Pass: you can say why absolute time is more direct there. Exercise two: loop eight bars snapped and unsnapped to the beat. Pass: you can hear the difference in the seam and say why the start belongs on a beat. Exercise three: change the tempo of a clip with slowing and see whether it follows. Pass: you can tell whether the clip time base has come apart from the tempo track. Exercise four: edit the same phrase in both views. Pass: you can say which you look for first, grid or time point, and choose a primary ruler for the task. Pass all four and you can treat a view of time as a switchable tool rather than a property of the software.

## Related entries

See also: [[glossary:daw]], [[glossary:automation]], [[period:baroque]].
:::

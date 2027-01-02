---
id: piano-roll
site: prod
cat: B2
title: 钢琴卷帘
title_en: Piano Roll
summary: 音符变成横条，音高、时值与力度在一张网格里同时可见。
summary_en: Notes become horizontal bars, so pitch, length and velocity share one editable grid.
level: standard
tags: [音序, 钢琴卷帘, MIDI 编辑, 网格]
tags_en: [sequencing, piano roll, MIDI editing, grid]
alias: [钢琴卷帘, 卷帘窗, 钢琴卷轴, piano roll, pianoroll]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:velocity]]"
  - "[[glossary:daw]]"
instances:
  - atepp-001997 | 前奏的分解和弦在卷帘里是一排整齐的横条
  - pdmx-000373 | 左手长音与右手旋律的时值差别，在卷帘上一目了然
  - oga-000018 | 多轨游戏配乐，各声部的音区与重叠关系同屏可见
sources:
  - 钢琴卷帘的坐标、力度条与吸附设置，参考 DAW 文档。
  - 音符时值、连奏与多轨叠加的编辑方法；数字音频工作流惯例是主要依据。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
钢琴卷帘把音符画成横条，纵轴是音高，横轴是时间，条的左端是音头。

## 为什么会碰到

和弦是否叠在一起、声部有没有交叉、一个音拖了多长，这些在事件列表里要逐行读。卷帘把这些问题摊在同一张图上，改音高只需上下拖一格。

## 背后的机制

纵轴按半音排列，旁边常配键盘；横轴按拍与小节分格。横条长度就是发声时长，下方力度条控制每个音的力度，再往下是控制器与踏板。多条轨道可以叠在同一视图里，用颜色区分；吸附决定拖动时落在哪个格。

## 旋钮与做法

网格设到实际用到的最大分辨率，常见是十六分或八分三连；需要连奏时把条的右端拖过下一音的音头；检查和弦内各音是否对齐；用另一轨的浅色音符作参照，避免声部撞在一起。

## 耳朵要抓的点

先听和弦是齐的还是依次滚开，再听长音有没有被下一个音切断。拖动一个音后，注意音头位置变化带来的推拉感。

## 容易弄错的

卷帘不只服务钢琴，任何有音高的声部都能用；它也不是乐谱的替代，读谱需要的连线与分句在这里看不到。横条不是音频，改长度不会改变音色。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5","G4","E4"],"label":"卷帘里的一串音符","label_en":"A phrase as bars in the roll","hint":"听音高与长短，想象它们在格子里的位置","hint_en":"Hear pitch and length, then picture the bars"}
```

## 为什么这些判据成立

和弦是否叠在一起、声部有没有交叉、一个音拖了多长，在事件列表里要逐行读，而卷帘把它们摊在同一张图上，所以改音高只需上下拖一格——把空间关系变成可见的图形，是它比列表高效的根本原因。纵轴按半音排列并配键盘、横轴按拍与小节分格，是为了让音高与时间共享一套坐标；横条长度就是发声时长，下方力度条控制力度，再往下是控制器与踏板，是为了把演奏的信息放在同一处。多条轨道用颜色叠在同一视图里，是为了让声部交叉一眼可见；吸附决定拖动落在哪个格，是为了防止手抖造成的微小偏移。网格设到实际用到的最大分辨率、常见十六分或八分三连，是因为网格太粗容不下最短音值，太细则让正常对齐变得困难。需要连奏时把条的右端拖过下一音的音头，是因为音符之间不留空隙才不会听见断裂。先检查和弦内各音是否对齐，再用另一轨的浅色音符作参照，是为了在视觉上避免声部撞在一起。耳朵回听仍然必要：先听和弦是齐的还是依次滚开，再听长音有没有被下一个音切断，拖动一个音后注意音头位置变化的推拉感，因为卷帘显示的是位置，不是听感。

```image
{"src":"assets/images/prod-piano-roll.svg","alt":"钢琴卷帘的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Piano Roll: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先定网格：起点是这段音乐实际用到的最大分辨率，常见十六分或八分三连，不要凭习惯直接选最细的格。
2. 读横条：起点是确认纵轴音高、横轴时间、左端音头与条形长度各自对应什么，再动手编辑。
3. 检查对齐：起点是看和弦内各音的左端是否在同一格；若要连奏，把条的右端拖过下一音的音头。
4. 打开参照轨：起点是把另一轨设为浅色，对照音区与重叠关系，避免声部撞在一起。
5. 检查力度与控制器：起点是看下方力度条是否随乐句起伏，再确认控制器与踏板通道有没有多余事件。
6. 做一次听觉回听：起点是先听和弦齐不齐，再听长音有没有被下一个音切断；卷帘里的整齐不等于听感上的整齐。
7. 拖动后复查：起点是听音头位置变化带来的推拉感，确认这个变化是你想要的，而不是吸附替你做的决定。
8. 回到本页 audiolab，听音高与长短并想象它们在格子里的位置；若听到意料之外的推拉，起点是回到卷帘检查该音是否落在错误的格上。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 和弦听起来依次滚开 | 和弦内各音左端没有对齐 | 起点是在卷帘里把左端拖到同一格 |
| 长音被切断 | 横条右端没有覆盖下一音的音头 | 起点是把右端拖过下一音的音头 |
| 拖动后音头位置意外改变 | 吸附把音符落到了错误的格 | 起点是检查网格分辨率与吸附设置 |
| 两个声部挤在同一音区 | 没有用参照轨检查重叠 | 起点是把另一轨设为浅色，对照音区 |
| 力度听起来平直 | 力度条没有随乐句起伏 | 起点是查看力度条，再回听确认 |
| 编辑后声音没有变化 | 把横条误当成音频 | 起点是记住横条只是音符，改长度不会改变音色 |

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:velocity]]、[[glossary:daw]]。
:::

::: en
A piano roll draws notes as horizontal bars, with pitch vertical, time horizontal and the left edge as the attack.

```image
{"src":"assets/images/prod-piano-roll-en.svg","alt":"钢琴卷帘的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Piano Roll: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Why you meet it

Stacked or spread chords, crossing voices and note lengths take line-by-line reading in an event list. The roll puts them on one surface, and a pitch change becomes a one-cell drag.

## The mechanism

The vertical axis is chromatic, usually beside a keyboard, while the horizontal axis divides into beats and bars. Bar length is duration, a velocity lane sits below, and controller or pedal lanes follow. Several tracks can share the view in colours, and snap sets where a drag lands.

## Settings and practice

Set the grid to the finest value the part uses, often a sixteenth or an eighth-note triplet. For legato, drag the right edge past the next attack. Check chord alignment and use a ghosted track as a reference.

## What the ear catches

Hear whether chords arrive together or roll open, then whether a long note is cut. After moving a note, notice the push and pull of the new attack.

## Common misunderstandings

The roll serves any pitched part, not only piano, and it is not notation; slurs and phrasing are absent. Bars are not audio, so length does not change timbre.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5", "G4", "E4"], "label": "A phrase as bars in the roll", "label_en": "A phrase as bars in the roll", "hint": "听音高与长短，想象它们在格子里的位置", "hint_en": "Hear pitch and length, then picture the bars"}
```

## Walkthrough

1. Fix the grid first: start with the largest resolution the passage actually uses, often a sixteenth or eighth triplet, rather than habitually choosing the finest.
2. Read the bars: start by confirming what the pitch axis, time axis, left-edge attack and bar length each mean before editing.
3. Check alignment: start by seeing whether the left edges of a chord sit on the same cell; for legato, drag the right edge past the next attack.
4. Open a reference track: start by setting another track to a ghosted colour and compare ranges and overlap so voices do not collide.
5. Check velocity and controllers: start with whether the velocity lane rises and falls with the phrase, then look for stray events in controller and pedal lanes.
6. Do a listening pass: start by hearing whether chords arrive together and whether a long note is cut; visual tidiness is not the same as audible tidiness.
7. Recheck after a drag: start by hearing the push and pull of the new attack and confirming the change was yours rather than a snap decision.
8. Return to the audiolab on this page and hear pitch and length while picturing the bars; if you hear unexpected push and pull, start by checking whether that note landed on the wrong cell.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| A chord rolls open | Left edges of its notes are not aligned | Start by dragging the left edges to the same cell |
| A long note is cut | The bar's right edge does not cover the next attack | Start by dragging it past the next attack |
| Attack moves unexpectedly after a drag | Snap put the note on the wrong cell | Start by checking grid resolution and snap settings |
| Two voices crowd one register | No reference track was used to check overlap | Start by ghosting another track and comparing ranges |
| Velocity sounds flat | Velocity lane does not follow the phrase | Start by viewing the velocity lane and listening again |
| Editing changes nothing | A bar was mistaken for audio | Start by remembering a bar is a note; changing length does not change timbre |

## Exercises and acceptance criteria

Exercise one: on atepp-001997, check whether the broken chord's bar left edges align and then listen. Pass: you can say visual tidiness in the roll is not the same as audible tidiness. Exercise two: on pdmx-000373, compare the bar lengths of the left-hand long note and the right-hand melody. Pass: you can read the length difference from the graph and say whether the long note is cut. Exercise three: edit the same passage with a sixteenth grid and an eighth-triplet grid. Pass: you can explain why the grid follows the shortest note value rather than being as fine as possible. Exercise four: on oga-000018, use a ghosted track to check overlap. Pass: you can say how the roll exposes voice crossing and that it is not a substitute for notation, where slurs and phrasing are absent. Pass all four and you can treat the piano roll as a checkable editing tool.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:velocity]], [[glossary:daw]].
:::

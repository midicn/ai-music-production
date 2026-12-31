---
id: daw-introduction
site: prod
cat: A1
title: 数字音频工作站
title_en: Digital Audio Workstation
summary: 把录音、编辑、混音与导出放进同一条时间线的软件。
summary_en: Software that puts recording, editing, mixing and export on one timeline, and what that changes in practice.
level: core
tags: [DAW, 工作流, 基础]
tags_en: [DAW, workflow, basics]
alias: [DAW, 宿主软件, 音频工作站, digital audio workstation]
links:
  - "[[glossary:daw]]"
  - "[[glossary:sample-rate]]"
  - "[[glossary:bit-depth]]"
instances:
  - pdmx-000922 | 八十秒的巴洛克协奏曲，导入、编辑到导出可以在一节课内走完
  - oga-000001 | 短小的游戏管弦片段，适合练片段复制、循环与工程结构
  - groove-000006 | 单轨鼓循环，第一次建工程时用来确认速度、网格与监听
sources:
  - 数字音频工作站的功能范围与工程结构，对照 DAW 文档与音频工程教材整理。
  - 采样率、位深与缓冲的取舍（数字音频基础惯例）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
DAW 是一类把录音、编辑、混音与导出收进同一张时间线的工具。它不改变声音，只让这些工作共享时间。

## 起点：一个问题

录音机、编辑器与调音台分开用时，换工具就要重新对时，状态也散在几个文件里。DAW 把素材、处理与决定放在一处，让改动可回退、可比较。

## 它怎么工作

工程文件不存声音，只记轨道、片段位置、插件参数与自动化。音频引擎按缓冲区分块计算，缓冲越小延迟越低，CPU 压力越大。采样率与位深在建工程时定下，再改需重采样。

## 参数与取舍

先定采样率与位深，再定缓冲。录音用 128 到 256 样本，混音放到 512 以上。速度与拍号要跟素材一致。导出前确认无轨道静音或旁路。

## 耳朵要抓的点

用同一段钢琴短句，在监听与导出文件之间切换。差别通常不在音色，而在延迟、尾音与电平。若导出更闷，先查采样率与监听链，而不是插件。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"工程里的试听短句","label_en":"A short phrase in the project","hint":"听尾音与房间感，再对比导出文件","hint_en":"Listen to the tail and space, then compare the export"}
```

## 容易弄错的

DAW 不保证音质，音质取决于录音、处理与导出。工程能打开也不等于能复现，缺插件或采样库时声音会被换掉。工程文件不是音频，不能当成品发给别人。

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道声音可以录成音频片段，也知道这些片段可以被放在一条时间线上前后移动。你不必先学某个具体软件的按钮，但要分清三件事：工程文件记录的是决定而不是声音，缓冲区分块影响的是延迟与 CPU，采样率与位深在建工程时就要定下。学完应该能回答三个问题：DAW 是什么，为什么工程文件不等于音频成品，以及怎么用同一段素材比较监听与导出的差别。下面的 128 到 256、512 以上都只是起点和示例，用来建立第一次建工程的尺度，不是固定值；真正的设置要跟着设备与素材走。本节之后的所有判据都围绕三条线：素材与时间是否共享一处、参数是否前后一致、导出是否可复现。

## 为什么这些判据成立
录音机、编辑器与调音台分开时，每次换工具都要重新对时，状态散在几个文件里；DAW 把素材、处理与决定放在一处，改动才可回退、可比较。工程文件不存声音，只记轨道、片段位置、插件参数与自动化，所以它能被打开并不等于能复现——缺插件或采样库时，声音会被悄悄换掉。音频引擎按缓冲区分块计算，缓冲越小延迟越低、CPU 压力越大，因此录音与混音会选不同的值，起点是录音用 128 到 256 样本、混音用 512 以上。采样率与位深在建工程时定下，再改需重采样，所以要先定它们再定缓冲；速度与拍号要跟素材一致，否则网格会对不上。导出前确认没有轨道被静音或旁路，是为了让导出与监听听到同一件事。若导出更闷，先查采样率与监听链而不是插件，是因为问题更可能出在格式与链路上；工程文件不是音频，不能当成品发给别人。

```image
{"src":"assets/images/prod-daw-introduction.svg","alt":"数字音频工作站的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Digital Audio Workstation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 建工程时先定采样率与位深，起点是按素材与接收方要求决定；再定缓冲，不要反过来。
2. 录音时把缓冲设在 128 到 256 样本这个起点，听监听延迟是否可承受；CPU 吃紧时再往大调。
3. 混音时把缓冲放到 512 以上作为起点，听稳定性是否提高，而不是继续追低延迟。
4. 让速度与拍号跟素材一致，起点是先对上素材的第一拍，再决定网格。
5. 用同一段钢琴短句在监听与导出文件之间切换，起点是固定监听音量，只切文件。
6. 若导出更闷，起点是先查采样率与监听链，再怀疑插件；同时确认没有轨道静音或旁路。
7. 导出前检查工程能否复现：起点是确认插件与采样库齐全，并把工程文件与音频成品分开发送。
8. 回到本页 audiolab，听尾音与房间感，再对比导出文件；若你能说出差别来自延迟、尾音还是电平，判据已经可用。

## 具体案例
示例一：八十秒的巴洛克协奏曲，导入、编辑到导出可以在一节课内走完；起点是把同一段素材从导入做到导出，确认每一步都发生在同一时间线上。示例二：短小的游戏管弦片段适合练片段复制、循环与工程结构；起点是复制一个片段并循环，再检查速度与拍号是否仍与素材一致。示例三：单轨鼓循环适合第一次建工程时确认速度、网格与监听；起点是把缓冲设在录音区间，听监听延迟，再到导出文件里听同一段鼓的尾音。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，样本数与格式都只是起点，结论要来自你自己的工程操作。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 导出比监听闷 | 采样率或监听链不一致 | 起点是先查两者设置，再怀疑插件 |
| 工程换机器后声音变了 | 缺插件或采样库 | 起点是确认依赖齐全，不能只看工程能打开 |
| 监听延迟大 | 缓冲过小或 CPU 吃紧 | 起点是录音区间往大调一点，混音时再放宽 |
| 网格对不上素材 | 速度与拍号不一致 | 起点是让速度与拍号跟素材一致 |
| 导出少了某条轨 | 轨道被静音或旁路 | 起点是导出前逐条检查静音与旁路状态 |
| 工程被当成成品发出 | 混淆工程文件与音频 | 起点是分别导出音频成品与工程备份 |

## 练习与验收标准
练习一：从导入到导出走完一段短素材，列出每一步所在的时间线位置。验收：能说明素材、处理与决定都在一处。练习二：分别在录音与混音缓冲设置下听同一段素材。验收：能说出延迟与 CPU 的取舍，而不是追一个数。练习三：把工程拿到缺插件的机器上打开。验收：能说明"能打开"不等于"能复现"。练习四：比较监听与导出文件，找出差别来自延迟、尾音还是电平。验收：判断与排查表一致，且能说出工程文件不是成品。四项全过，才说明你能把 DAW 当成可核查的工作流。

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:sample-rate]]、[[glossary:bit-depth]]。
:::

::: en
A DAW is not a brand name but a class of tool that gathers sound work onto one timeline. It does not make sound better; it makes recording, editing, mixing and export share one clock and level scale.

```image
{"src":"assets/images/prod-daw-introduction-en.svg","alt":"数字音频工作站的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Digital Audio Workstation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Starting point: a problem

When recorder, editor and console live in separate tools, every switch costs a re-alignment, and the work scatters across files. A DAW keeps material, processing and decisions together so changes can be undone and compared.

## How it works

The project file stores no audio, only tracks, clip positions, plug-in settings and automation. The audio engine works in buffer blocks, so a smaller buffer lowers latency and raises CPU load. Sample rate and bit depth are fixed at creation; changing them later means resampling.

## Settings and trade-offs

Set sample rate and bit depth first, then buffer size. Use 128 to 256 samples for recording, 512 or more for mixing. Match tempo, meter and grid to the material. Before export, check that no track is soloed or bypassed.

## What the ear catches

Play the same piano phrase through live monitoring and through the export. The difference is usually latency, tail and level, not tone. If the export sounds duller, check sample rate and monitoring before blaming a plug-in.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5"], "label": "A short phrase in the project", "label_en": "A short phrase in the project", "hint": "听尾音与房间感，再对比导出文件", "hint_en": "Listen to the tail and space, then compare the export"}
```

## Easy to get wrong

A DAW does not guarantee quality; recording, processing and export settings do. A project that opens may not reproduce, because missing plug-ins or samples are replaced silently. A project file is not an audio file and cannot be sent as a master.

## Prerequisites and learning goals: what this is
Before reading, you only need to know that sound can be recorded as an audio clip and that clips can be moved along one timeline. You need no particular software's buttons, but you must separate three things: the project file records decisions rather than sound, buffer blocks affect latency and CPU, and sample rate and bit depth are set when the project is created. By the end you should answer three questions: what a DAW is, why a project file is not an audio deliverable, and how one piece of material compares between monitoring and export. The 128-to-256 and 512-plus numbers below are starting points and examples for a first session, not fixed values; real settings follow your equipment and material. Every criterion that follows turns on three lines: whether material and time share one place, whether settings stay consistent, and whether the export can be reproduced.

## Why these criteria hold
With recorder, editor and console in separate tools, every switch costs a re-alignment and the work scatters across files; a DAW keeps material, processing and decisions together so changes can be undone and compared. The project file stores no audio, only tracks, clip positions, plug-in settings and automation, so opening it does not mean it can be reproduced — missing plug-ins or samples are silently replaced. The audio engine works in buffer blocks: a smaller buffer lowers latency and raises CPU load, so recording and mixing use different values, starting with 128 to 256 samples for recording and 512 or more for mixing. Sample rate and bit depth are fixed at creation and changing them later means resampling, so they come before the buffer setting; tempo and meter must match the material or the grid will not align. Checking that no track is soloed or bypassed before export makes the export hear the same thing as monitoring. If the export sounds duller, checking sample rate and monitoring before plug-ins is right because the fault is more likely in format and chain; a project file is not an audio file and cannot be sent as a master.

## Executable steps: how to hear it
1. Set sample rate and bit depth first when creating the project, starting from the material and recipient requirements; then set the buffer, not the other way round.
2. Set the buffer to 128 to 256 samples for recording as a starting point and hear whether monitoring latency is bearable; raise it if the CPU struggles.
3. Set the buffer to 512 or more for mixing as a starting point and hear whether stability improves, instead of chasing lower latency.
4. Match tempo and meter to the material, starting by aligning the first beat before deciding the grid.
5. Switch the same piano phrase between live monitoring and the export, starting by fixing the monitor volume and changing only the file.
6. If the export is duller, check sample rate and monitoring first, then suspect plug-ins; also confirm no track is soloed or bypassed.
7. Check reproducibility before export: start by confirming plug-ins and samples are present, then send the project file and the audio deliverable separately.
8. Return to the audiolab on this page, hear the tail and space, then compare the export. If you can say whether the difference came from latency, tail or level, the criteria are working.

## A concrete case
Case one, an eighty-second baroque concerto: import, edit and export can be completed in one session, so start by taking one piece of material all the way from import to export and confirming every step happened on the same timeline. Case two, a short game-orchestra cue, ideal for practising clip copying, looping and project structure: start by copying a clip and looping it, then check that tempo and meter still match the material. Case three, a single-track drum loop, ideal for a first project to confirm tempo, grid and monitoring: start with the buffer in the recording range, hear the monitoring latency, then hear the same drums' tail in the export. All three are in this page's instance list and can be re-listened to in the library; no figures beyond what can be heard are given here, and the sample counts and formats are starting points. The conclusion must come from your own project operations.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| Export duller than monitoring | Sample rate or monitoring chain differs | Start by checking both settings before blaming plug-ins |
| Sound changes on another machine | Missing plug-ins or samples | Start by confirming dependencies; opening the project is not enough |
| Monitoring latency high | Buffer too small or CPU strained | Start by raising it a little for recording, then widen it for mixing |
| Grid does not match material | Tempo or meter disagrees | Start by matching tempo and meter to the material |
| A track missing from export | Track soloed or bypassed | Start by checking every track's solo and bypass state before export |
| Project sent as the deliverable | Project file confused with audio | Start by exporting the audio and keeping the project as a separate backup |

## Exercises and acceptance criteria
Exercise one: take a short piece of material from import to export and list the timeline position of each step. Pass: you can show that material, processing and decisions share one place. Exercise two: listen to the same material with recording and mixing buffer settings. Pass: you can describe the latency-versus-CPU trade-off rather than chasing one number. Exercise three: open the project on a machine missing plug-ins. Pass: you can explain that "opens" does not mean "reproduces". Exercise four: compare monitoring with the export and identify whether the difference is latency, tail or level. Pass: your judgement matches the troubleshooting table and you can say the project file is not the deliverable. Pass all four and you can treat a DAW as a checkable workflow.

## Related entries

See also: [[glossary:daw]], [[glossary:sample-rate]], [[glossary:bit-depth]].
:::

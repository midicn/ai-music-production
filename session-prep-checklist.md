---
id: session-prep-checklist
site: prod
cat: A4
title: 录音前准备
title_en: Session Prep Checklist
summary: 把能提前决定的事全部提前，到场的人只做演奏
summary_en: Decide everything that can be decided early, so the people in the room only have to play.
level: standard
tags: [录音, 流程, 准备]
tags_en: [recording, workflow, preparation]
alias: [准备清单, 开录清单, 录音准备, checklist, session prep, prep list]
links:
  - "[[glossary:metronome-mark]]"
  - "[[glossary:tempo]]"
  - "[[instrument:voice]]"
instances:
  - openscore-000131 | 人声与钢琴编制参照，可用于讨论调性、速度和自由段落 | Voice-and-piano instrumentation for discussing key, tempo and free-time sections
  - groove-000039 | 打击乐节拍参照，可用于讨论引入与返送需求 | Percussion pulse for discussing count-in and monitor requirements
  - mutopia-001540 | 独奏吉他编制参照，可用于讨论定弦与座位安排 | Solo-guitar instrumentation for discussing tuning and seating
sources:
  - Huber and Runstein, Modern Recording Techniques, session preparation chapters
  - AES Convention paper on studio documentation and session planning
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能列出一场录音需要的话筒、线材与耳机返送，也知道工程文件与音频文件通常放在同一个项目目录里。不需要先录过大编制，但要先接受一个前提：录音当天最贵的不是设备，是所有人的时间。读完你应该能说明清单为什么从作品本身开始、输入表要写哪些字段、自由速度段落要事先约定什么、以及保存关闭重开测试在检查什么。你还要能用三十秒试音核查整条信号链，并知道这里的节拍演示只提供速度与引入方式的参照，不能代替与演奏者的当面确认。

## 问题

录音当天最贵的不是设备，是所有人的时间。准备清单的作用，是把可以提前决定的事全部提前，让到场的人只做演奏。

准备不足的代价在录音当天才会显现：调性没定，演奏者要等；速度没定，节拍器要现场改；返送没安排，歌手听不见自己；文件命名没统一，后期找不到素材。这些决定本身不难，难的是在时钟走动、所有人等着的时候做。清单把决定挪到之前，到场的人只需要执行。经验越多，越清楚漏项的代价——漏掉一项，往往要用整条重录来补。

## 信号链

清单从作品开始：定调、定速度、定编制，再到话筒、线材、耳机返送与文件命名。每一项都在开录之前确认，避免现场临时改方案，把时间耗在决定上。

信号链的说法容易让人以为清单从话筒开始，其实顺序相反。先定作品：调性是什么、速度是多少、编制有哪些声部、哪里是自由速度段落。这些决定影响后面每一项——调性决定定弦与转调需求，速度决定节拍轨与剪辑网格，编制决定话筒数量与座位。作品层面定完，再往下走话筒型号与摆位、线材与接口、幻象供电、耳机返送的分配、文件命名与保存路径。每一项都在开录之前确认，现场只做执行与微调。

## 摆位与参数

建立输入表，逐项写清通道号、乐器或人名、话筒、是否需幻象供电、轨名与返送去向。给参考轨标版本和速度变化；需要自由速度的段落，事先约定口令或引入方式。建立工程后做保存、关闭和重新打开测试，并确认所有素材确实写入项目目录。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q","bpm":92,"label":"节拍参考","label_en":"Count-in reference","hint":"这条节拍可作为讨论速度与引入方式的参照；实际录音前还需与演奏者确认节拍变化、自由速度段和返送。","hint_en":"Use this pulse to discuss tempo and count-in. Confirm tempo changes, free-time passages and monitoring with performers before recording."}
```

这条节拍可作为讨论速度与引入方式的参照，但实际录音前还需与演奏者确认节拍变化、自由速度段和返送。输入表要逐项写清通道号、乐器或人名、话筒、是否需幻象供电、轨名与返送去向，让接手的人不用问就能接线。参考轨要标版本与速度变化，自由速度段落事先约定口令或引入方式，避免现场用手势猜。建立工程之后做保存、关闭、重新打开测试，并确认所有素材确实写进项目目录——这一步能提前暴露丢音频、丢插件与路径错误。

## 听什么

开录前先录三十秒试音，回听整条链：有没有哼声、串音、相位问题，返送里能不能听清自己。确认之后再请演奏者正式进入。

三十秒试音不是形式，它检查的是整条链：电源有没有哼声、相邻话筒有没有串音、立体声对有没有相位抵消、每个演奏者在返送里能不能听清自己。听的时候按固定顺序走：先听底噪与哼声，再听串音与相位，最后逐个问返送。任何一项不通过，都在正式录音之前修正；确认之后再请演奏者进入，把最贵的时间留给演奏本身。

## 常见误解

清单是给新手用的 → 经验越多，越清楚漏项的代价。

试音可以省 → 问题留到正式录音，代价是整条重录。

准备越久越好 → 该准备的是决定，不是设备堆叠。

把清单当成新手工具，等于把经验当成可以替代记录的记忆；实际经验越多，越清楚漏一项要付什么代价，反而越依赖清单。试音可以省的想法，会把问题推迟到正式录音，代价是整条重录。准备越久越好的说法也不准确：该提前准备的是决定，不是不断堆叠设备；把时间花在换话筒上，不如花在定速度、定编制、定返送上。

```image
{"src":"assets/images/prod-session-prep-checklist.svg","alt":"录音前准备的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Session Prep Checklist: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先定作品层面的事项：调性、速度、编制、自由速度段落与总长度。
2. 建立输入表，逐项写清通道号、乐器或人名、话筒、幻象供电、轨名与返送去向。
3. 给参考轨标版本与速度变化，与演奏者约定自由速度段落的口令或引入方式。
4. 建立工程后做保存、关闭、重新打开测试，确认所有素材写入项目目录。
5. 开录前录三十秒试音，按底噪、串音相位、返送的顺序回听并修正问题。
6. 确认每一项之后再请演奏者进入，把正式录音时间留给演奏。

## 具体案例

场景一：人声与钢琴的编制。先定调性与速度，再决定人声话筒与钢琴话筒数量、各自通道与返送；自由段落约定由钢琴给出进入口令，不在现场临时商量。

场景二：打击乐录音。先定节拍与引入方式，再安排话筒摆位与返送；打击动态大，试音时要专门听有没有削波与串音。

场景三：独奏吉他录音。先确认定弦与座位，再决定话筒距离与返送音量；试音时听指板噪声与低频共振，确认后才开始正式录音。

## 失败案例与排查

| 录音当天的问题 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 演奏者等决定 | 调性速度编制是否提前定 | 作品层面的决定留到现场 | 提前定好并写进清单 |
| 歌手听不见自己 | 返送去向是否安排 | 输入表漏填返送 | 补填返送，试音时逐人确认 |
| 自由段落进不齐 | 是否约定口令 | 现场靠手势猜 | 事先约定口令或引入方式 |
| 换机器后丢素材 | 工程保存关闭重开测试 | 素材不在项目目录 | 把音频收进目录后重做测试 |
| 试音有哼声或串音 | 三十秒试音记录 | 供电或摆位问题 | 修正后再请演奏者进入 |
| 后期找不到文件 | 命名规则 | 现场随手命名 | 提前统一命名并写进清单 |

排查顺序是：先确认作品层面的决定，再看输入表与返送，然后做保存重开测试，最后才听试音。决定层面的遗漏会让后面所有设备调整都白费，必须先解决。

## 练习与验收标准

练习一：为一场人声与钢琴录音写出作品层面的决定清单。验收标准是调性、速度、编制与自由段落都写明，而不是只列设备。

练习二：填一张输入表，逐项写清通道号、人名、话筒、幻象供电、轨名与返送。验收标准是接手的人不用提问就能按表接线。

练习三：建一个工程并做保存、关闭、重新打开测试，再录三十秒试音。验收标准是重开后素材齐全、试音中未发现哼声串音且返送清楚。

完成这三步后，面对一场录音你应该先定作品层面的决定，再填输入表，最后试音确认。如果第一反应是先挑话筒，回到排查表从作品决定那一行重新开始。

## 相关条目

进一步对照：[[glossary:metronome-mark]]、[[glossary:tempo]]、[[instrument:voice]]。
:::

::: en

```image
{"src":"assets/images/prod-session-prep-checklist-en.svg","alt":"录音前准备的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Session Prep Checklist: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can list the microphones, cables and headphone mixes a session needs, and know that session and audio files normally live in one project folder. You do not need a large ensemble behind you, but you must accept one premise: on a session day the most expensive thing is not gear but everyone's time. By the end you should explain why the list starts with the music, which fields an input sheet needs, what to agree for free-time passages, and what a save-close-reopen test checks. You should also use a thirty-second sound check to verify the whole chain, and know that the pulse here only offers a reference for tempo and count-in rather than replacing a conversation with performers.

## The problem

On a session day the most expensive thing is not gear but everyone's time. A prep list exists to decide in advance everything that can be decided, so the people in the room only have to play.

The cost of poor preparation appears on the day: the key is undecided so players wait, the tempo is unset so the click changes live, monitoring is unassigned so the singer cannot hear themselves, and naming is inconsistent so post cannot find files. None of these decisions is hard; what is hard is making them while the clock runs and everyone waits. The list moves decisions earlier so only execution remains. Experience makes the cost of a missing item more visible, not less, which is why experienced engineers rely on lists rather than memory.

## Signal chain

The list starts with the music: key, tempo, instrumentation. Then microphones, cables, headphone mixes and file naming. Every item is confirmed before the first take, so nothing has to be redesigned on the floor while the clock runs.

"Signal chain" can suggest the list starts at the microphone, but the order is the reverse. Decide the work first: key, tempo, parts, and where free time happens. These decisions affect everything downstream — key determines tuning and transposition needs, tempo sets the click and edit grid, and instrumentation sets mic count and seating. Only then move to microphone choice and placement, cables and interfaces, phantom power, headphone mix assignment, and file naming and storage paths. Confirm each before the first take so the floor is for execution and small adjustments.

## Placement and settings

Create an input sheet with channel, instrument or performer, microphone, phantom-power requirement, track name and monitor destination. Version the reference track and mark tempo changes; agree a count-in or cue for free-time sections. Save, close and reopen the session, confirming that its media are actually inside the project directory.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q","bpm":92,"label":"Count-in reference","label_en":"Count-in reference","hint":"Use this pulse to discuss tempo and count-in. Confirm tempo changes, free-time passages and monitoring with performers before recording.","hint_en":"Use this pulse to discuss tempo and count-in. Confirm tempo changes, free-time passages and monitoring with performers before recording."}
```

Use this pulse to discuss tempo and count-in, but confirm tempo changes, free-time passages and monitoring with performers before recording. The input sheet should state channel, instrument or performer, microphone, phantom power, track name and monitor destination so a stranger can patch without asking. Version the reference track and mark tempo changes, and agree a count-in or cue for free sections rather than guessing from gestures. After building the session, save, close and reopen it and confirm all media are inside the project folder; this exposes missing audio, plug-ins and path errors before the expensive hours begin.

## What to listen for

Record thirty seconds before the session and check the whole chain: hum, bleed, phase, and whether each player can hear themselves in the cue. Only then invite the performers in.

A thirty-second check is not a formality; it tests the whole chain. Listen for hum from power, bleed between neighbouring microphones, phase cancellation in a stereo pair, and whether every player can hear themselves in the cue. Follow a fixed order: noise and hum first, then bleed and phase, then ask each player about monitoring. Fix any failure before the real take, then invite the performers in so the most expensive time goes to playing.

## Common misconceptions

Checklists are for beginners → experience shows what a missing item costs.

A sound check can be skipped → the problem then appears during the take.

Longer preparation is always better → you prepare decisions, not piles of gear.

Treating a checklist as a beginner tool assumes experience can replace written records, when in fact experience makes the cost of a missing item clearer and engineers rely on lists more, not less. Skipping the sound check pushes the problem into the take, where it costs a full retake. Longer preparation is not automatically better either: what needs preparing early is decisions, not ever more gear, and time spent swapping microphones is better spent fixing key, tempo, parts and monitoring.

## Actionable steps

1. Decide the work-level items: key, tempo, instrumentation, free-time passages and total length.
2. Create an input sheet with channel, instrument or performer, microphone, phantom power, track name and monitor destination.
3. Version the reference track and mark tempo changes, and agree a cue or count-in for free passages with the performers.
4. Save, close and reopen the session and confirm all media are inside the project directory.
5. Record thirty seconds and listen in order for hum, bleed, phase and cue clarity, fixing what you find.
6. Invite performers in only after every item passes, keeping the paid time for playing.

## A concrete case

Case one: a voice-and-piano setup. Decide key and tempo first, then the vocal and piano microphones, their channels and monitoring; agree that the piano gives the cue for free passages instead of deciding on the floor.

Case two: a percussion session. Fix tempo and count-in first, then arrange mic placement and monitoring; because percussion is dynamic, listen specifically for clipping and bleed during the sound check.

Case three: a solo guitar session. Confirm tuning and seating first, then microphone distance and cue level; listen for fret noise and low-frequency resonance in the check before recording.

## Failure cases and checks

| Problem on the day | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Players wait for decisions | Key, tempo and parts decided early | Work-level decisions left to the room | Decide in advance and write into the list |
| Singer cannot hear themselves | Monitor destination on the sheet | Input sheet missing cue assignment | Fill it in and confirm with each player in the check |
| Free passages enter unevenly | An agreed cue | Gestures guessed on the spot | Agree a cue or count-in in advance |
| Media missing on another machine | Save-close-reopen test | Audio outside the project folder | Move audio into the folder and repeat the test |
| Hum or bleed in the check | Thirty-second recording | Power or placement fault | Fix before inviting performers in |
| Post cannot find files | Naming convention | Ad hoc naming during the session | Unify names in advance and record the rule |

Check work-level decisions first, then the input sheet and monitoring, then the save-and-reopen test, and only then the sound check. Missing decisions at the top make every later equipment adjustment wasted effort.

## Exercises and acceptance

Exercise one: write the work-level decision list for a voice-and-piano session. You pass when key, tempo, parts and free passages are all stated rather than only a gear list.

Exercise two: fill an input sheet with channel, performer, microphone, phantom power, track name and monitoring destination. You pass when a stranger can patch from it without asking questions.

Exercise three: build a session, run a save-close-reopen test and record thirty seconds of check audio. You pass when media survive the reopen and the check reveals no hum, bleed or unclear cue.

With these done, a session should first prompt work-level decisions, then the input sheet, and finally the sound check. If your first move is to choose microphones, return to the check table and start at the decisions row.

## Related entries

See also: [[glossary:metronome-mark]], [[glossary:tempo]], [[instrument:voice]].
:::

---
id: midi-merge-split
site: prod
cat: B1
title: MIDI 合并与拆分
title_en: Merging and Splitting MIDI
summary: 合并丢的是轨道名与通道分配，拆分要先定通道再定轨道。
summary_en: Merging loses track names and channel assignments, so split by channel before rebuilding tracks.
level: core
tags: [MIDI, 轨道, 通道, 编辑]
tags_en: [MIDI, tracks, channels, editing]
alias: [MIDI 合并, MIDI 拆分, 轨道合并, 通道拆分, midi merge, midi split]
order: 340
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:velocity]]"
  - "[[instrument:drum-kit]]"
instances:
  - oga-000025 | 十六个通道各有名字，钢琴、吉他、贝斯、小号、弦乐分列，合并前能一眼看到归属 | Sixteen named channels covering piano, guitars, bass, trumpet and strings
  - oga-000297 | 格式 0 的单轨文件，五个通道共 1081 个音符，拆分只能按通道抽 | A format 0 file with five channels and 1081 notes in one track
  - pdmx-000007 | 莫扎特《第四十交响曲》，十一条轨与十五个通道并存，轨名写乐器，通道数却多过轨数 | Mozart's Fortieth Symphony, eleven tracks against fifteen channels, with more channels than tracks
  - pdmx-000068 | 巴赫《三架羽管键琴协奏曲》，十条轨只落在五个通道上 | Bach's triple harpsichord concerto, ten tracks collapsed onto five channels
sources:
  - MIDI 1.0 Detailed Specification, MMA, 通道消息与轨道块的定义
  - Apple Logic Pro User Guide, MIDI 编辑与合并操作
  - Ableton Live Reference Manual, MIDI 轨道与片段
  - "https://en.wikipedia.org/wiki/Special:Search?search=Merging%20and%20Splitting%20MIDI · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
把钢琴左右手两条轨合并成一条，再拆开时，踏板曲线常常只剩一条，另一只手的位置全丢了。合并与拆分都不是无损操作，差别在于丢的是什么、能不能提前补回来。

## 读者前提与学习目标：是什么与为什么

读者需要先分清轨道、通道与端口：轨道是文件里的容器，通道是状态字节低四位的地址，端口是软件之间的虚拟线。这里的「是什么」是两步操作的定义：合并把多条轨并成一条，拆分把一条轨按通道或音高拆开；「为什么」要单独讲，是因为合并看似只动容器，实际会把通道归属、控制器与名字一起压扁，拆分时再想找回就晚了。读完应能回答：操作是什么、为什么信息会丢、怎么听出来丢的是哪一类、哪里容易错。四问答完，才敢在交付前动手合并。

## 合并时丢的是什么

音符、时值、力度都还在，丢的是轨道名、通道分配、端口和控制器归属。两条轨原本各走一个通道，合并后如果都落到通道 1，两个音色切换会互相覆盖，只剩最后一个生效。鼓轨更明显：[[instrument:drum-kit|鼓组]]的键号一旦从打击通道换到旋律通道，整套鼓就变成一串音高。还有一类损失不立刻显现：端口信息被忽略后，多端口工程里的同名通道会叠到一起，直到混音阶段才暴露。把「丢」理解成元数据与被覆盖的参数，而不是音符本身，才能提前判断哪些内容必须另存。

## 轨道、通道、端口

轨道是文件里的容器，通道是消息里的四位地址，端口是软件之间的虚拟线。一个轨道可以写多个通道，一个通道也可以跨轨道。合并通常按轨道走，拆分却常按通道走，信息就是在这里丢的。

| 概念 | 范围 | 合并时 | 拆分时 |
|---|---|---|---|
| 轨道 | 文件内任意条 | 名字与顺序会合并 | 需要重新命名 |
| 通道 | 每端口十六个 | 同号通道互相覆盖 | 按通道拆分最稳 |
| 端口 | 软件虚拟端口 | 常被忽略 | 多端口要分别处理 |
| 控制器 | 绑定通道 | CC 只跟一个通道 | 拆分前先复制 |

把这张表当成判据使用：凡是在「合并时」一列写着会丢的字段，动手前都要先复制或记录；凡是「拆分时」一列写着要重做的步骤，都要安排在时间线里，而不是等拆完再补。

## 什么时候该合并

鼓的多支麦克风、同一条线的八度加倍、分段录的 comping，都适合并成一条。合并后检查通道号、第一个音色切换和 CC 的位置。需要保留演奏细节时，先复制一份再合并，原件留着对照。合并之前先确认这条轨不再需要分开编辑。判断标准可以再明确一点：如果两条轨之后还要单独改力度或时间，就不要合；如果它们只是一个声音的多个来源，且未来只会整体处理，合并才划算。合并之后立刻听一遍开头，确认音色切换没有互相覆盖，这比相信操作对话框的默认设置可靠。

## 拆分怎么不丢

先按通道拆，再按音高拆。拆之前把延音踏板、表情和弯音复制到每条新轨，拆之后逐个确认开头有没有音色切换。名字要重写，不要留下 Track 1 copy 这种默认名。格式 0 的文件只有一条轨，拆分等于把[[glossary:midi-protocol|通道]]一条条抽出来，抽完要重新存成格式 1。拆完之后要做的检查还有两处：一是确认每条新轨的时间起点仍然对齐，二是确认力度曲线没有被统一缩放。控制器复制不是可选项，踏板与表情都绑定在通道上，漏复制就等于把演奏表情留在原轨。

## 失败模式

两条轨落到同一个通道号，音符就会叠在一起，[[glossary:velocity|力度]]也乱了；鼓轨与旋律轨合并，键号越界；拆分时只拆音符不拆 CC，踏板全留在原轨；轨道名重复，混音时找不到对应的乐器。合并前先存一版，比事后猜更省时间。失败模式有个共同点：症状出现在听感里，原因却在元数据。因此听到音色不对时，先回查通道号与音色切换，再调音源；听到踏板不见了，先查新轨有没有 CC 数据，而不是补录一遍演奏。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5","G4"],"label":"合并后的一条钢琴轨","label_en":"One piano track after a merge","hint":"这些音原本可能分属两只手，合并后只剩一条轨，踏板也只能跟一条","hint_en":"These notes may have come from two hands; after the merge there is one track and one pedal line"}
```

```image
{"src":"assets/images/prod-midi-merge-split.svg","alt":"MIDI 合并与拆分的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Merging and Splitting MIDI: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

动手前先复制一份原始文件，并写下当前每条轨的名字、通道号与端口。再列出要合并的轨，确认它们是否使用不同通道，若有，先把通道差异记下来。然后执行合并，立刻检查第一个音色切换是否只剩一个，以及 CC 事件是否还在预期位置。需要拆分时，先按通道抽出各轨，再把踏板、表情与弯音复制到每条新轨；接着重写名字，让每条轨的命名对应真实乐器。最后逐轨试听，确认音符、力度、控制器与时间起点都还在原位。每一步都留一个可对照的记录，合并后的文件与原件应能逐项比对。

## 具体案例

库里的 oga-000025 有十六个具名通道，钢琴、吉他、贝斯、小号、弦乐分列，合并前能一眼看到归属，适合讲「先看通道再动手」。oga-000297 是格式 0 的单轨文件，五个通道共 1081 个音符，拆分只能按通道抽，抽完还要另存为格式 1。pdmx-000007 是莫扎特《第四十交响曲》，十一条轨与十五个通道并存，轨名写乐器而通道多过轨，说明轨与通道不是同一层。pdmx-000068 是巴赫《三架羽管键琴协奏曲》，十条轨只落在五个通道上，是另一种比例。听这些例子时只关心归属是否清楚，具体数值以解析为准。

## 失败案例与排查

合并或拆分之后，按现象回查，先元数据后声音。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 两个声部变成同一乐器 | 同号通道的音色切换互相覆盖 | 首个小节的程序号 | 改回不同通道再合并 |
| 鼓变成一串音高 | 鼓轨被写到旋律通道 | 状态字节低四位是否为鼓通道 | 恢复第 10 通道与 GM 映射 |
| 踏板只剩一条 | 拆分时只复制音符 | 新轨的 CC 数据 | 拆分前复制控制器 |
| 混音找不到乐器 | 轨道名重复或用了默认名 | 轨名列表 | 按乐器重命名 |
| 大编制文件拆不开 | 格式 0 只有一条轨 | MThd 的 format 字段 | 按通道抽后另存格式 1 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从备份比较开始：拿一条双轨钢琴，先复制原件，再合并，再拆开，逐项比较踏板曲线、力度与时间起点，列出丢失的字段。第二步是盲听：让别人把一条鼓轨故意写到旋律通道，你只凭听感指出「这不是鼓了」，再说回应该查的通道位。验收标准写具体：能说出合并会丢哪几类信息，能解释为什么拆分要先按通道，能说明格式 0 拆分后要另存格式 1。哪里容易错，就错在把轨道当通道、只拆音符不拆控制器、以为合并无损；这三点说清，本条即达标。
:::

::: en
Merge the two piano tracks into one, split them again, and the sustain pedal is often a single curve while one hand has lost its place. Neither operation is lossless; the question is what is lost and whether it can be restored in time.

```image
{"src":"assets/images/prod-midi-merge-split-en.svg","alt":"MIDI 合并与拆分的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Merging and Splitting MIDI: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers should first separate track, channel and port: a track is a container in the file, a channel is the four-bit address in a status byte, and a port is a virtual cable between programs. The "what" covers two operations: merging folds several tracks into one, splitting pulls one track apart by channel or pitch. The "why" needs its own space because a merge appears to touch only containers yet flattens channel ownership, controllers and names, and by split time it is too late to recover them. By the end you should answer: what the operations are, why information disappears, how to hear which kind went missing, and where mistakes hide. All four make you safe to merge before delivery.

## What a merge loses

Notes, lengths and velocities survive. Track names, channel assignments, ports and controller ownership do not. If two tracks that used separate channels both land on channel 1, their program changes overwrite each other and only the last one applies. Drums make it obvious: move a drum part off the percussion channel and the kit turns into a row of pitches. Port information is another quiet loss — once ignored, same-numbered channels from different ports pile up and only surface at mix time. Treat "lost" as metadata and overwritten parameters rather than the notes themselves, and you can decide in advance what must be saved.

## Tracks, channels, ports

A track is a container in the file, a channel is the four-bit address inside a message, and a port is a virtual cable between programs. One track can carry several channels, and one channel can span tracks. Merging usually works by track, while splitting usually works by channel, which is exactly where information disappears.

| Idea | Scope | On merge | On split |
|---|---|---|---|
| Track | Any number per file | Names and order collapse | Rename afterwards |
| Channel | Sixteen per port | Same number overwrites | Split by channel first |
| Port | Virtual cable | Often ignored | Handle each port separately |
| Controller | Bound to a channel | CC follows one channel only | Copy before splitting |

Use the table as criteria: anything in the "on merge" column that says something is lost must be copied or recorded before you act; anything in the "on split" column that says redo must be scheduled, not patched later.

## When to merge

Multiple drum microphones, octave doublings and comped takes all belong on one track. After merging, check channel numbers, the first program change and the position of the CC data. If performance detail matters, duplicate before merging and keep the original for comparison. Confirm the track no longer needs separate editing before merging it. Make the test sharper: if two parts will still need individual velocity or timing edits, do not merge; if they are sources of one sound that will only be handled as a whole, merging pays off. Listen to the opening right after the merge to confirm program changes did not overwrite each other — more reliable than trusting dialog defaults.

## Splitting without loss

Split by channel first, then by pitch. Before splitting, copy sustain, expression and pitch bend onto every new track, then confirm each one starts with the right program. Rename everything instead of leaving Track 1 copy in place. A format 0 file has one track, so splitting means pulling channels out one by one and saving the result as format 1. Two more checks follow: confirm each new track still starts at the same time position, and confirm velocity curves were not uniformly scaled. Copying controllers is not optional — pedal and expression are bound to a channel, so leaving them behind removes the performance expression.

## Failure modes

Two tracks land on the same channel number, so notes pile up and velocities scramble. A drum track merges with a melody and the keys fall outside the drum map. Only notes are split, so the pedal stays behind on the original track. Track names repeat and the mixer no longer shows which instrument is which. Save a copy before merging; guessing afterwards costs more time. Failure modes share one trait: the symptom is audible but the cause is metadata. So when a sound changes, check channel numbers and program changes before adjusting the source; when a pedal vanishes, check CC data in the new tracks instead of re-recording the part.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5", "G4"], "label": "One piano track after a merge", "label_en": "One piano track after a merge", "hint": "These notes may have come from two hands; after the merge there is one track and one pedal line", "hint_en": "These notes may have come from two hands; after the merge there is one track and one pedal line"}
```

## Executable steps

Before acting, duplicate the original and write down each track's name, channel and port. List the tracks to merge and confirm whether they use different channels; if so, record the difference. Merge, then immediately check that only one program change remains at the start and that CC events sit where expected. For a split, first pull tracks by channel, then copy sustain, expression and pitch bend into every new track; rename each one to match its real instrument. Finally listen track by track to confirm notes, velocity, controllers and start positions survived. Keep one comparable record per step so the merged file can be checked item by item against the original.

## A concrete case

In the library, oga-000025 has sixteen named channels covering piano, guitars, bass, trumpet and strings — clear ownership to inspect before merging. oga-000297 is a format 0 single-track file with five channels and 1081 notes, so a split can only pull channels out and must then be saved as format 1. pdmx-000007 is Mozart's Fortieth Symphony with eleven tracks against fifteen channels, showing that names and channels live on different layers. pdmx-000068 is Bach's triple harpsichord concerto with ten tracks on only five channels, another ratio. Listen only for clarity of ownership; verify figures by parsing.

## Failure cases and checks

After a merge or split, work back by symptom — metadata first, sound second.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Two parts become one instrument | Program changes overwrite on the same channel | Program number at the opening | Restore different channels before merging |
| Drums turn into pitches | Drum track written to a melody channel | Low nibble of the status byte | Restore channel 10 and GM mapping |
| Only one pedal line remains | Notes copied but CC not | CC data in the new tracks | Copy controllers before split |
| Mixer cannot find an instrument | Duplicate or default track names | Track name list | Rename after instrument |
| Large file will not split | Format 0 has one track | Format field in MThd | Pull by channel, save as format 1 |

## Exercises and acceptance: how to hear it and where it goes wrong

Start with a backup comparison: take a two-track piano part, duplicate the original, merge, split, then compare pedal curve, velocity and start position item by item, listing every lost field. Next, listening: have someone deliberately write a drum track to a melody channel and identify by ear that "this is not drums any more", then name the channel bit to check. Acceptance is concrete: you can say which kinds of information a merge loses, why splitting starts by channel, and why a format 0 split must be saved as format 1. The places to go wrong are treating track as channel, splitting notes without controllers, and assuming a merge is lossless. Get those three right and this entry is learned.
:::

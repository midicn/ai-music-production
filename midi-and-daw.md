---
id: midi-and-daw
site: prod
cat: B1
title: MIDI 与 DAW 的交互
title_en: MIDI and the DAW
summary: DAW 把 MIDI 文件拆成轨，再按端口与通道送到音源，轨道只是视图。
summary_en: A DAW turns a MIDI file into tracks, then routes them by port and channel; a track is only a view.
level: standard
tags: [MIDI, DAW, 轨道, 导入]
tags_en: [MIDI, DAW, track, import]
alias: [DAW 交互, MIDI 导入, 轨道映射, SMF 导入]
links:
  - "[[glossary:daw]]"
  - "[[instrument:sequencer]]"
  - "[[glossary:midi-protocol]]"
instances:
  - oga-000077 | 32 条轨塞进 15 个通道，31 次音色切换，没有任何 CC
  - pdmx-000799 | 43 条轨、15 个通道、40 处速度变化，导入后最容易看出轨与通道的差别
  - pdmx-000594 | 47 条轨共用 15 个通道，63 次音色切换分布在整曲
sources:
  - SMF 规范对格式 0 与格式 1 的区分（MMA 公开规范）。
  - DAW 导入导出时的轨与通道路由规则，参考软件文档。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能在 DAW 里导入和导出 MIDI 文件，也知道音符消息里带着通道号。不需要先读完整份规范，但至少要能打开事件列表，看到控制器号、音色切换与速度事件。读完你应该能回答四个问题：轨和通道各是什么的单位；SMF 0 与 SMF 1 在结构上差在哪；为什么连续控制器需要追捕；导出时格式 0 与格式 1 该怎么选。更重要的是，你要能用事件列表和回放核查映射结果，而不是靠轨道颜色和名字猜。

## 问题

同一份文件导入两台 DAW，轨数可能不同，声部也可能错位。有人以为一条轨就是一个通道，导出之后就乱了。

轨是文件的组织单位，通道是消息的地址。两者混为一谈，鼓轨会落到钢琴上，两条弦乐会共用一条表情曲线，速度变化也会整体偏移。库里有的文件把 32 条轨塞进 15 个通道，有的用 43 条轨、15 个通道承载 40 处速度变化，这些数字本身就说明轨数与通道数不是一回事。

## 协议或消息

SMF 0 把所有事件塞进一条轨，SMF 1 按轨分装再共享时间轴。DAW 导入时按轨建轨，输出时再映射到端口与通道。速度变化写在 Tempo Map，连续控制器需要追捕，否则播放头落在中间时状态不对。多端口时，轨道还要记住自己输出到哪一个端口。

可从文件头与事件列表核查这些结构：SMF 的文件头记录格式编号与轨数，格式 0 只有一条轨，格式 1 有多条轨共用一条时间轴。每条音符与控制器消息都带通道号，它决定消息送到哪个地址；轨名只是文字，不参与寻址。速度事件落在 Tempo Map 上，控制器则靠追捕在播放头跳入时恢复当前值。端口是多组 16 通道的容器，轨道要记住自己输出到哪一个端口。

## 参数与做法

导入后先看轨数与通道表。鼓轨固定第 10 通道。多端口时给每轨标清输出。导出前决定用格式 0 还是 1，交换用 1，老设备用 0。别把轨名里的通道号当成唯一依据。

具体核查顺序是：先在事件列表里确认哪些轨真正带音符，再逐轨读通道号，找出鼓声部所在的通道；然后在工程里给每条轨指定输出端口与通道，特别是多端口场景。导出时交换用格式 1，便于对方按轨编辑；老设备用格式 0，便于单轨回放。轨名里的数字可以作为线索，但不能替代消息里的通道字节。

## 听什么

轨道映射错，钢琴会落到鼓组，或两个声部共用一条表情曲线。速度图错位，整段会提前或延后。

听的时候先找最容易辨认的声部：鼓组应该落在打击乐音色上，而不是钢琴；两条弦乐各自的表情应该独立，而不是同进同退；速度变化出现的位置应该和谱面或参考录音一致。这些听感问题最终都要回到事件列表里找原因，不能只靠重放一遍碰运气。

## 常见误解

轨数不等于通道数。DAW 的乐器轨不等于 MIDI 轨。导入时的颜色与顺序不携带音乐信息。

还有一种误解是把 DAW 显示的轨道当成文件本身。同一份文件在不同 DAW 里可能拆出不同轨数，因为拆轨规则属于软件行为，不是文件里的音乐信息。真正跨软件稳定的只有消息本身：通道号、控制器号、音色号和速度事件。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","G3","C4","E4"],"label":"轨道只是视图","label_en":"A track is only a view","hint":"听这段音乐，再想 32 条轨如何映射到 16 个通道","hint_en":"Hear the phrase and picture 32 tracks mapping onto 16 channels"}
```

这个音源只提供固定音符的钢琴参照，不会替你导入文件，也不会显示通道号。它的作用是提醒：你听到的组合来自消息里的通道与音色，不是来自轨道面板的排列。

```image
{"src":"assets/images/prod-midi-and-daw.svg","alt":"MIDI 与 DAW 的交互的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI and the DAW: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一份 MIDI 文件，在两台 DAW 里各导入一次，记录两次显示的轨数。
2. 打开事件列表，逐轨读通道号，确认鼓声部所在的通道与音色切换出现的位置。
3. 检查 Tempo Map 里速度事件的时间位置，再对照谱面或参考录音。
4. 在一条轨上单独改 CC11，回放确认它只影响目标声部，不带动另一条弦乐。
5. 多端口时给每条轨标清输出端口与通道，再回放确认没有串到别的音源。
6. 导出格式 1 后重新导入，检查轨数、通道表与速度事件是否保留；再导出格式 0 做同样核查。
7. 保存事件列表截图或记录，作为交付时的核查依据。

## 具体案例

设想一份文件导入后鼓声部变成了钢琴。可核查的做法是：在事件列表里找到鼓音符所在的轨，读出这些音符的通道号；如果它不是通道 10，就在导入映射或轨道输出里改到正确通道，再回放确认。判断依据是通道字节与回放音色，不是轨名。

第二个场景是两条弦乐共用一条表情曲线。做法是分别在事件列表里看两条轨的 CC 事件，确认它们是否落在同一通道；若共用，给其中一条改到独立通道，再单独推一条的表情，看另一条是否不动。

第三个场景是播放头从中间开始，弦乐没有起伏。做法是检查控制器追捕是否开启，并从段落开头重新播放作对照；若开头正常而中间无声变化，问题在状态恢复而不是曲线本身。

## 失败案例与排查

| 现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 鼓声部变成钢琴音色 | 鼓轨通道号 | 消息未落在通道 10 | 改通道映射并回放确认 |
| 两条弦乐共用表情 | 各自的通道号 | 两轨指向同一通道 | 给其中一轨独立通道，单独推 CC 验证 |
| 整段提前或延后 | Tempo Map | 速度事件位置偏移 | 对照谱面重放速度事件 |
| 从中间播放没有控制器状态 | 控制器追捕 | 追捕未开启 | 开启追捕，并从开头与中间各播一次 |
| 两台 DAW 轨数不同 | 导入拆轨规则 | 轨是软件视图 | 以事件列表的通道号为准 |
| 导出后声部错位 | 导出格式与端口 | 格式或端口映射丢失 | 重新导入导出文件，逐项核对 |
| 轨名正确但声音不对 | 消息里的通道字节 | 把轨名当地址 | 读事件列表，不信文字标签 |

排查顺序建议固定为：先确认通道号，再查端口映射，然后查 Tempo Map，最后才看控制器追捕。轨道显示只作参考。

## 练习与验收标准

练习一：把同一份文件导入两台 DAW，记录两次轨数，并在事件列表里数出实际通道数。验收标准是你能说明为什么轨数不同不影响消息里的通道号。

练习二：找到鼓声部所在通道，改一次映射并回放。验收标准是鼓组回到打击乐音色，且你能指出事件列表里是哪一条消息证明了这一点。

练习三：导出格式 1 与格式 0 各一份，重新导入后核对通道表与速度事件。验收标准是你能在两份文件里都找到相同的通道与速度信息，并说明各自适合什么用途。

完成这三步后，你应该能把轨、通道、端口与 Tempo Map 分开核查，而不是靠轨道外观判断。做不到时，回到排查表按顺序重来。

## 相关条目

进一步对照：[[glossary:daw]]、[[instrument:sequencer]]、[[glossary:midi-protocol]]。
:::

::: en

```image
{"src":"assets/images/prod-midi-and-daw-en.svg","alt":"MIDI 与 DAW 的交互的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI and the DAW: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can import and export MIDI files in a DAW and know that a note message carries a channel number. You do not need the whole specification first, but you should be able to open an event list and see controller numbers, program changes and tempo events. By the end you should answer four questions: what unit a track is and what unit a channel is; how SMF 0 and SMF 1 differ structurally; why continuous controllers need chase; and how to choose format 0 or 1 on export. More importantly, you should be able to verify mapping with an event list and by playback rather than guessing from track colours and names.

## The problem

The same file can import with different track counts, and parts can land in the wrong place. Treating one track as one channel breaks on export.

A track is an organising unit, while a channel is an address inside a message. Confusing them sends drums to a piano, shares one curve across two parts, and shifts the tempo map. One file in the library packs 32 tracks into 15 channels, while another uses 43 tracks and 15 channels to carry 40 tempo changes. Those numbers alone show that track count and channel count are not the same thing.

## Protocol or message

SMF 0 puts every event in one track; SMF 1 splits by track and shares a timeline. A DAW builds tracks on import, then maps them to ports and channels. Tempo changes live in the tempo map, and continuous controllers need chase so a mid-file start still has the right state. With several ports, each track must remember its destination.

You can check these structures in the file header and event list. The SMF header records the format number and track count: format 0 has one track, format 1 has several sharing a timeline. Every note and controller message carries a channel number that decides its destination; a track name is just text and takes no part in addressing. Tempo events sit on the tempo map, while controllers rely on chase to restore the current value when the playhead jumps in. A port is a container for 16 channels, and a track has to remember which port it outputs to.

## Settings and practice

Check the track and channel table after import. Keep drums on channel 10. Label the output port when several are in use. Choose format 0 or 1 before export, 1 for exchange and 0 for old gear. Never treat a track name as the only channel clue.

A concrete order: first find which tracks actually carry notes, then read the channel of each track and locate the drum part. Next assign an output port and channel to every track, especially with multiple ports. For export, use format 1 when the recipient will edit by track and format 0 for simple playback on old gear. A number in a track name is a clue but cannot replace the channel byte in a message.

## What to listen for

A wrong map sends piano to the drums, or makes two parts share one expression curve. A misplaced tempo map moves the whole passage earlier or later.

Listen for the most identifiable part first: drums should reach a percussion sound rather than a piano; two string parts should breathe independently rather than move together; tempo changes should fall where the score or reference recording places them. Each of these audible faults should lead back to the event list rather than to another playback guess.

## Common misunderstandings

Track count is not channel count. An instrument track is not a MIDI track. Colours and order in the DAW carry no musical data.

A related mistake is treating what the DAW shows as the file itself. The same file can open with different track counts in two DAWs because splitting is a software behaviour, not musical information in the file. What stays stable across programs is the messages: channel numbers, controller numbers, program numbers and tempo events.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C3", "G3", "C4", "E4"], "label": "A track is only a view", "label_en": "A track is only a view", "hint": "听这段音乐，再想 32 条轨如何映射到 16 个通道", "hint_en": "Hear the phrase and picture 32 tracks mapping onto 16 channels"}
```

This source only plays a fixed piano phrase. It will not import a file or display channel numbers for you. Its point is that what you hear comes from channels and programs inside messages, not from the arrangement of the track panel.

## Actionable steps

1. Pin one MIDI file and import it into two DAWs, recording the track count each time.
2. Open the event list and read the channel of each track, noting the drum channel and where program changes occur.
3. Check the position of tempo events in the tempo map against a score or reference recording.
4. Change CC11 on one track alone and confirm in playback that it affects only that part.
5. With several ports, label each track's output port and channel, then play back to confirm nothing reaches the wrong sound source.
6. Export format 1 and re-import it, checking that track count, channel table and tempo events survived; do the same for format 0.
7. Keep an event-list record or screenshot as the check evidence at delivery.

## A concrete case

Take a file whose drum part turns into a piano after import. A checkable approach: find the track carrying the drum notes in the event list, read their channel number, and if it is not channel 10, correct the import mapping or track output and play back to confirm. The basis is the channel byte and the heard sound, not the track name.

A second case is two string parts sharing one expression curve. Look at the CC events on both tracks to see whether they land on the same channel. If they do, give one an independent channel, push expression on one alone and confirm the other does not move.

A third case is a playhead starting mid-file with no string movement. Check whether controller chase is enabled and compare a restart from the beginning with a start in the middle. If the beginning behaves correctly and the middle does not, the problem is state recovery rather than the curve.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Drums sound like piano | Drum track's channel | Messages not on channel 10 | Correct the channel mapping and confirm in playback |
| Two strings share expression | Each track's channel | Both tracks on one channel | Give one an independent channel and test CC alone |
| Whole passage early or late | Tempo map | Tempo events displaced | Restore event positions against the score |
| No controller state mid-file | Controller chase | Chase disabled | Enable chase and play from both the start and the middle |
| Two DAWs show different track counts | Import splitting rule | Tracks are a software view | Trust channel numbers in the event list |
| Parts shift after export | Export format and ports | Format or port mapping lost | Re-import the export and check each item |
| Right name, wrong sound | Channel byte in messages | Track name treated as an address | Read the event list, not the text label |

Keep the checking order fixed: channel number, port mapping, tempo map, controller chase. Track display is only a reference.

## Exercises and acceptance

Exercise one: import the same file into two DAWs, record both track counts and count the actual channels in the event list. You pass when you can explain why different track counts do not change the channel numbers inside messages.

Exercise two: locate the drum channel, change the mapping once and play back. You pass when drums return to a percussion sound and you can point to the exact message in the event list that proves it.

Exercise three: export format 1 and format 0, re-import both and check the channel table and tempo events. You pass when both files contain the same channel and tempo information and you can say which format suits which purpose.

After these three, you should separate track, channel, port and tempo map when checking a file instead of judging by its appearance. If you cannot, go back to the check table in order.

## Related entries

See also: [[glossary:daw]], [[instrument:sequencer]], [[glossary:midi-protocol]].
:::

---
id: mpe
site: prod
cat: B1
title: MPE 复音表达
title_en: MPE
summary: MPE 把每个音分到独立通道，让弯音、压力和音色各自随音走。
summary_en: MPE gives every note its own channel so bend, pressure and timbre follow the note.
level: standard
tags: [MIDI, MPE, 复音, 表情]
tags_en: [MIDI, MPE, polyphony, expression]
alias: [MPE, 多维复音表达, 每音弯音, polyphonic expression]
links:
  - "[[glossary:midi-protocol]]"
  - "[[instrument:violin]]"
  - "[[instrument:midi-controller]]"
instances:
  - oga-000087 | 11 个通道里弯音最密的一条有 5725 条，但 34 个音共享同一条曲线
  - oga-000327 | 14 个通道共 5848 条弯音，主音与节奏吉他各占一条通道
  - oga-000003 | 176 条弯音有 173 条在第 1 通道，150 个音一起承受
sources:
  - https://www.steinberg.help/r/halion/7.5/en/halion/topics/midi_editing_and_controllers/mpe_editor_r.html
  - https://midi.org/mpe-midi-polyphonic-expression
  - https://cdn-resources.ableton.com/resources/pdfs/push-manual/3/2024-11-05/push3-manual-en.pdf
  - MPE 规范对 Zone、主通道与成员通道的约定，对照 MMA 公开规范整理。
  - 每音弯音与 RPN 6 的配置方式（公开实现文档）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
传统通道消息由整条通道共享。和弦里想把一个音推高，其他音也会跟着弯；想让一个音变亮，整条通道都变。MPE 的做法是把每个音放到独立通道，让表情跟着音走而不是跟着通道走。

## 读者前提与学习目标：是什么与为什么

读者需要知道通道是状态字节低四位的地址，弯音、CC 与通道压力都是通道消息，理解一个通道上的消息会被该通道所有音共享。这里的「是什么」是 MPE 这种一音一通道的分配方式，以及主通道与成员通道的分工；「为什么」要单独学，因为弦乐四重奏、吉他推弦与合成器独奏都需要每音独立表情，而普通通道消息做不到。读完应能回答：MPE 是什么、为什么要占这么多通道、怎么听出来每音表情独立、哪里容易错。四问答完，才知道为什么通道会突然不够用。

## 问题

弦乐四重奏、吉他推弦、合成器独奏，都需要每个音有自己的表情。通道只有 16 个，按声部分配很快就会用完。问题不只是数量：按声部分配时，一条通道上的弯音影响整个声部，于是和弦里的一个音推高，其余音一起跑调；通道压力也一样，按下去整条通道一起变。MPE 用更多通道换独立性，16 个通道不再等于 16 个声部，而等于十几个可独立表达的音。资源分配方式一变，编曲习惯也要跟着变。

## 协议或消息

MPE 用一音一通道。一个 Zone 分为主通道与成员通道，主通道发全局设置，成员通道各管一个音。成员通道常用的默认弯音范围为 ±48 半音；主通道的弯音范围可能不同，须在发送端与接收端分别核对，CC74 传递音色维度，通道压力传递持续压力；它们如何影响滤波、音量等参数，由音色的调制映射决定。RPN 6 用来声明 Zone 的范围。上行与下行 Zone 可以分居两端，互不干扰。把判据落到字段上：成员通道的弯音消息只影响该通道上那一个音；CC74 的取值随音变化，常用于控制亮度；通道压力在该通道内持续作用；RPN 6 设定 Zone 占哪些通道，主通道在 Zone 的一端。主通道与成员通道的弯音范围若不一致，同一个弯音值会产生不同音高，这是两端必须分别核对的原因。

## 参数与做法

控制器与音源都要开 MPE 模式，否则弯音范围对不上。每音的表情要画在对应通道上。成员通道数决定可独立控制的表情数量，不能直接等同于音源的总复音数。某些实现会在通道紧张时复用成员通道，此时共用通道的音会共用相关表情。录完保留原有通道与控制器数据，避免普通「合并通道」操作破坏每音表情。做法上可以先确认两端都进入 MPE 模式，再用 RPN 6 检查 Zone 分配；演奏时每个音的表情写在它自己的成员通道，不要写成全局消息；导出后检查通道分配是否还在。成员通道被复用时，要在工程里标明哪些音共享，避免误以为它们各自独立。

## 听什么

和弦中单个音可以独立滑音或颤音，其他音保持不动。音色随压力变化，像每个音都有自己的呼吸。听辨时先按一个四音和弦，只推高其中一个音：普通模式下整个和弦一起弯，MPE 模式下只有那个音移动。再对每个音施加不同压力，听亮度是否各自变化；若多个音一起变亮，说明它们仍共享一条通道。还可以听 CC74 的连续变化，亮度随手指滑动而不是随音头跳变。关键判断标准只有一句：表情是不是跟着音走。

## 常见误解

MPE 不是新协议，仍是 MIDI 1.0 消息。它不是复音触后的别名。不开 MPE 模式时，通道压力仍作用于整条通道。还有一种误解是以为成员通道数就是复音数：成员通道限制的是可独立控制的表情数量，音源可能用别的机制发出更多音。也不要以为一条通道只能有一个音，非 MPE 模式下它本来就承载多个音，只是表情共享。把「通道数」与「独立表情数」分开，才知道资源花在哪里。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["C4","E4","G4","C5"],"label":"一个通道，一条表情","label_en":"One channel, one expression","hint":"听和弦共享同一条曲线，想象 MPE 把每个音分到独立通道","hint_en":"Hear the chord share one curve and imagine MPE giving each note its own channel"}
```

```image
{"src":"assets/images/prod-mpe.svg","alt":"MPE 复音表达的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MPE: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

先确认控制器与音源都开启 MPE 模式，再读两端的弯音范围，确保主通道与成员通道的设置符合预期。然后用 RPN 6 设定 Zone，记下主通道与成员通道的编号。接着弹一个和弦，逐个音施加弯音，听是否只有目标音移动；再逐个施加压力与 CC74，确认亮度变化只落在该音上。录完后检查通道分配是否完整，尤其不要执行合并通道操作。最后把成员通道数与复用情况写进工程说明。每一步都留下可核对的结果，例如「第三个音的弯音只影响自己」，而不是笼统的「表情正常」。

## 具体案例

库里的 oga-000087 有 11 个通道，其中弯音最密的一条有 5725 条，但 34 个音共享同一条曲线，正好是普通通道消息共享表情的反例。oga-000327 有 14 个通道共 5848 条弯音，主音与节奏吉他各占一条通道，可以看出按声部分配时的边界。oga-000003 的 176 条弯音有 173 条在第 1 通道，150 个音一起承受，说明共享通道时表情几乎不能独立。听这些文件时重点看弯音事件落在哪些通道上，具体数值以实际解析为准，这里只示范怎样判断共享还是独立。

## 失败案例与排查

按现象回查，先确认模式与范围，再谈表情曲线。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 一个音弯音，全和弦都弯 | 未开启 MPE 模式 | 两端模式设置 | 同时开启 MPE |
| 同一弯音值音高不一致 | 主/成员弯音范围不同 | 两端弯音范围 | 分别核对并统一 |
| 多个音一起变亮 | 成员通道被复用 | 通道分配记录 | 增加通道或减少同时音数 |
| 压力改变整条通道 | 把通道压力当复音触后 | 消息类型与模式 | 在 MPE 模式下使用成员通道 |
| 录音后表情丢失 | 执行了合并通道 | 通道与控制器数据 | 保留原通道分配 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从对比开始：先用普通模式弹一个四音和弦，只弯其中一个音，听整条通道一起移动；再切到 MPE 模式重复，确认只有目标音移动。第二步是压力测试，给四个音不同压力，说出亮度是否各自变化，并回查它们所在的通道。验收标准写具体：能说明 MPE 仍是 MIDI 1.0 消息，能解释为什么成员通道数不等于复音数，能说出 RPN 6 的作用。哪里容易错，就错在把 MPE 当新协议、把成员通道当复音数、把通道压力当复音触后；这三点说清，本条即达标。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[instrument:violin]]、[[instrument:midi-controller]]。
:::

::: en
Channel messages are shared by the whole channel. Bend one note of a chord and the others follow; brighten one note and the entire part brightens. MPE assigns each note its own channel so expression follows the note rather than the channel.

```image
{"src":"assets/images/prod-mpe-en.svg","alt":"MPE 复音表达的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MPE: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers should know a channel is the low nibble of a status byte, that bend, CC and channel pressure are channel messages, and that messages on one channel are shared by all notes there. The "what" is MPE's one-channel-per-note allocation and the split between master and member channels. The "why" matters because a string quartet, a bent guitar note and a synth solo all need expression per note, which ordinary channel messages cannot give. By the end you should answer: what MPE is, why it consumes so many channels, how to hear independent per-note expression, and where mistakes hide. All four explain why channels suddenly run short.

## The problem

A string quartet, a bent guitar note and a synth solo all need expression per note. Sixteen channels disappear quickly when each part takes one. The issue is not just count: with parts assigned by channel, bend on a chord moves the whole part, and channel pressure affects everyone at once. MPE trades channels for independence — sixteen channels no longer mean sixteen parts but a dozen or so independently expressive notes. Change the allocation, and arranging habits must change with it.

## Protocol or message

MPE uses one channel per note. A zone has a master channel for global settings and member channels for individual notes. A common default for member-channel bend is ±48 semitones; check master/manager and member ranges separately on both devices, CC74 carries the timbre dimension and channel pressure carries continuous pressure; the patch determines their audible modulation targets. RPN 6 declares the zone. Lower and upper zones can sit at opposite ends without interfering. On the fields: a member channel's bend affects only its single note; CC74's value follows the note and often controls brightness; channel pressure acts continuously within that channel; RPN 6 sets which channels the zone occupies, with the master at one end. If master and member ranges disagree, the same bend value yields different pitches — the reason both ends must be checked separately.

## Settings and practice

Enable MPE on both the controller and the sound source, or the bend ranges will disagree. Draw per-note expression on the matching channel. Member count limits independent expression, not necessarily the instrument's total polyphony. Some implementations reuse member channels under pressure, making notes on that channel share expression. Preserve channel assignments and controller data; a generic merge-channels operation can destroy per-note control. Start by enabling MPE on both ends and reading the bend ranges, then set the zone with RPN 6 and note master and member numbers. While playing, write each note's expression on its own member channel, never as a global message; after recording, confirm channel assignments survived. When member channels are reused, mark which notes share so no one assumes independence.

## What to listen for

One note in a chord can slide or vibrate while the others hold. Timbre follows pressure, as if each note had its own breath. Hold a four-note chord and bend only one note: in ordinary mode the whole chord bends, in MPE mode only that note moves. Then apply different pressure to each note and see whether brightness changes individually; if several brighten together, they still share a channel. CC74 also gives a continuous brightness change following the finger rather than jumping at the attack. The test is one sentence: does expression follow the note?

## Common misunderstandings

MPE is not a new protocol but MIDI 1.0 messages. It is not another name for poly aftertouch. Without MPE mode, channel pressure still affects the whole channel. Another mistake is equating member channels with polyphony: member channels limit independently controllable expression, while the source may produce more notes by other means. Nor does one channel hold only one note — outside MPE it already carried several, just with shared expression. Separate "channel count" from "independent expression count" and you see where the resources go.

```audiolab
{"type": "instrument", "gm": "Violin", "synth": "bowed", "phrase": ["C4", "E4", "G4", "C5"], "label": "One channel, one expression", "label_en": "One channel, one expression", "hint": "听和弦共享同一条曲线，想象 MPE 把每个音分到独立通道", "hint_en": "Hear the chord share one curve and imagine MPE giving each note its own channel"}
```

## Executable steps

Confirm both controller and source are in MPE mode, then read bend ranges on both ends so master and member settings match expectations. Set the zone with RPN 6 and record master and member channel numbers. Play a chord and bend each note in turn, checking that only the target moves; then apply pressure and CC74 individually, confirming brightness changes only on that note. After recording, check that channel assignments survived — especially that no merge-channels was run. Finally write member count and reuse into the session notes. Keep a checkable result per step, such as "third note's bend affects only itself", not "expression looks fine".

## A concrete case

In the library, oga-000087 has 11 channels, the densest bend channel carrying 5725 events while 34 notes share that one curve — a clear counterexample to independent expression. oga-000327 has 14 channels and 5848 bends, with lead and rhythm guitar each on one channel, showing the boundary when allocating by part. oga-000003 has 176 bends, 173 of them on channel 1, with 150 notes sharing them — shared channels leave almost no independence. Focus on which channels carry bend events; verify figures by parsing. These entries only show how to judge shared versus independent.

## Failure cases and checks

Work by symptom: mode and range first, expression curve second.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Bending one note bends the chord | MPE not enabled | Mode on both ends | Enable MPE on both |
| Same bend yields different pitches | Master/member ranges differ | Bend ranges on both ends | Check and align separately |
| Several notes brighten together | Member channels reused | Channel allocation record | Add channels or reduce simultaneous notes |
| Pressure changes whole channel | Channel pressure read as poly aftertouch | Message type and mode | Use member channels in MPE mode |
| Expression lost after recording | Channels merged | Channel and controller data | Preserve original assignments |

## Exercises and acceptance: how to hear it and where it goes wrong

Start with a comparison: in ordinary mode bend one note of a four-note chord and hear the whole channel move; switch to MPE and repeat, confirming only the target moves. Next, pressure test: give four notes different pressures, say whether brightness changes individually, and check their channels. Acceptance is concrete: you can state that MPE is still MIDI 1.0, explain why member channels are not polyphony, and say what RPN 6 does. The places to go wrong are treating MPE as a new protocol, member channels as polyphony, and channel pressure as poly aftertouch. Get those three right and this entry is learned.

## Related entries

See also: [[glossary:midi-protocol]], [[instrument:violin]], [[instrument:midi-controller]].
:::

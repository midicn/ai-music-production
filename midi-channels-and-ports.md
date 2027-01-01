---
id: midi-channels-and-ports
site: prod
cat: B1
title: MIDI 通道与端口
title_en: MIDI Channels and Ports
summary: 16 个通道组成一个端口，轨道数与通道数从来不是一回事。
summary_en: Sixteen channels make one port, and track count is never the same thing as channel count.
level: standard
tags: [MIDI, 通道, 端口, 鼓]
tags_en: [MIDI, channel, port, drums]
alias: [MIDI 通道, 端口, 通道与端口, channel, port]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:daw]]"
  - "[[instrument:drum-kit]]"
instances:
  - oga-000003 | 16 个通道都收到设置消息，实际只有 4 个通道发声，全部装在 5 条轨里
  - oga-000077 | 32 条轨挤进 16 个通道，鼓固定在第 10 通道
  - oga-000025 | 16 个通道各有音色，第 10 通道打了 1300 个鼓音
sources:
  - MIDI 1.0 规范的通道消息与端口概念，对照 MMA 公开规范整理。
  - GM 对第 10 通道的鼓组约定（通用 MIDI 规范）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你知道音符消息的状态字节里带有通道号，也能在 DAW 里给轨道指定输出端口。不需要先配置多个硬件接口，但至少要能分清工程里的轨道面板与事件列表里的通道字节。读完你应该能回答四个问题：端口与通道各是什么层级；为什么不同端口可以有相同通道号；两轨共用通道会发生什么；16 个通道不够时该怎么办。更重要的是，你要能用事件列表和逐轨回放确认通道与端口分配，而不是靠轨道数量推断。

## 问题

通道是消息的地址，端口是通道的容器。两者都数得清，却经常被混为一谈。

声部一多，16 个通道就不够用。有人把两条轨指向同一通道，结果一轨的推子带动另一轨；也有人以为换端口就能自动分开通道。库里有的文件把 32 条轨挤进 16 个通道，有的 16 个通道都收到设置消息却只有 4 个通道发声，这些例子说明轨道、通道与实际发声是三件事。

## 协议或消息

一个端口有 16 个通道，编号 0 到 15。GM 规定第 10 通道为鼓。端口可以是 DIN 接口、USB 接口或虚拟端口，每个端口独立计数，因此不同端口可以有相同的通道号。Omni 打开时接收所有通道。轨道是文件里的组织单位，通道是消息里的地址，两者不必相等。

这里有一个容易踩坑的编号细节：消息字节里的通道号从 0 起算，而 GM 习惯把鼓称为第 10 通道，不同 DAW 的界面又可能从 1 起算显示。不要凭界面上的数字判断，要读事件列表里的通道字节，并用回放确认鼓真的落在打击乐音色上。端口则是通道的容器：DIN、USB 与虚拟端口各自有一组 0 到 15 的通道，所以两个端口上的同名通道互不干扰。Omni 模式下接收端不筛通道，所有通道的消息都会被响应。

## 参数与做法

每个声部固定通道，鼓留 10。多端口时在工程里标清端口。虚拟回环用来连接两个软件。避免两轨同通道同音区。16 个通道不够时，优先拆端口，而不是让声部共用。

实操时，先给每个声部定一个通道，把鼓声部留在第 10 通道；再在事件列表里确认每条轨的消息确实带着这个通道号。多端口工程里给每条轨标明输出端口，避免只写通道号而漏掉端口。若两个软件要互联，用虚拟回环对接，并在两端确认端口映射。两轨同通道且音区重叠最容易出事，应尽量避免；16 个通道用满时，优先增加端口，而不是让两个声部共用一个地址。

## 听什么

两轨共用通道，一轨的 CC7 会改另一轨的音量；鼓落到 1 号通道，会变成钢琴键。

核查时只推一条轨的 CC7，听另一条是否跟着变化；再把鼓声部单独回放，确认它落在打击乐而不是钢琴上。这些听感现象都能回到事件列表里找到对应的通道字节：问题不在推子，而在地址。

## 常见误解

轨道数不等于通道数。第 10 通道不是第十轨。USB 不等于无限通道。

还有一种误解是以为换端口就能自动分开通道。端口只是另一组 16 个地址，如果你把两条轨仍指向新端口上的同一通道，问题原样保留。真正分开声部靠的是给它们不同的通道，或分别落在不同的端口与通道组合上。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","G3","C4","E4"],"label":"一条通道，一条地址","label_en":"One channel, one address","hint":"听和弦，再想每个音都带着同一个通道号","hint_en":"Hear the chord, then picture every note carrying the same channel number"}
```

这个音源只提供固定音符的钢琴参照，不会显示通道号，也不会替你分配端口。它能提醒：一个和弦里的每个音都带着同一个通道号；真正的通道核查要在事件列表里做。

```image
{"src":"assets/images/prod-midi-channels-and-ports.svg","alt":"MIDI 通道与端口的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI Channels and Ports: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一份工程，打开事件列表，逐轨读出消息里的通道号。
2. 给每个声部定一个通道，把鼓声部留在第 10 通道，并在事件列表里确认。
3. 多端口时给每条轨标明输出端口，确认端口与通道组合不重复。
4. 只推一条轨的 CC7，回放确认另一条轨的音量是否变化。
5. 单独回放鼓声部，确认它落在打击乐音色而不是钢琴键。
6. 两个软件互联时用虚拟回环对接，并在两端确认端口映射。
7. 16 个通道用满时，增加端口而不是让声部共用，并记录最终分配表。

## 具体案例

设想两条弦乐推一条的 CC7 时另一条也跟着变。可核查的做法是：在事件列表里读两条轨的通道号，如果相同，给其中一条改到空闲通道，再单独推 CC7 验证另一条是否不动。判断依据是通道字节和回放结果，不是轨道面板上的行号。

第二个场景是鼓声部听起来像钢琴。做法是找到鼓音符的通道号并核对它是否落在 GM 约定的鼓通道；库里的文件把鼓固定在第 10 通道，如果你的鼓音符落在其他通道，就改回并用打击乐音色回放确认。

第三个场景是 16 个通道用满后还有新声部。做法是增加端口，把新声部放到新端口的空闲通道上，并在工程里标清端口；不要让它和现有声部共用通道，否则两轨会互相带动控制器。

## 失败案例与排查

| 现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 一轨推子带动另一轨 | 两轨通道号 | 共用通道 | 给其中一轨独立通道并单独推 CC7 验证 |
| 鼓变成钢琴音色 | 鼓音符通道号 | 不在鼓通道 | 改回第 10 通道并回放确认 |
| 界面数字与预期不符 | 通道编号起点 | 0 起算与 1 起算混用 | 读事件列表的通道字节，不凭界面数字 |
| 同通道号互相干扰 | 端口归属 | 两个端口的同号通道被当成同一个 | 在工程中标清端口并分别回放 |
| Omni 模式下串音 | 接收模式 | 接收端未筛通道 | 关闭 Omni 或指定通道后重放 |
| 通道用满 | 端口数量 | 只用一个端口 | 增加端口而不是共用通道 |
| USB 接口声部不够 | 端口与通道概念 | 以为 USB 等于无限通道 | 按端口与通道组合重新分配 |

排查顺序建议固定为：通道字节、端口归属、编号起点、接收模式、端口数量。先用回放确认地址，再谈音区与音色。

## 练习与验收标准

练习一：在一份文件里逐轨读出通道号，画出轨道与通道的对应表。验收标准是你能在事件列表里找到通道字节，并说明为什么轨道数可以多于通道数。

练习二：制造两轨共用通道的情况，推一条轨的 CC7 验证另一条是否变化，再改到独立通道重测。验收标准是你能在改通道前听到串扰、改完后听不到。

练习三：在两个端口上配置相同通道号，分别回放确认互不干扰。验收标准是你能在工程里指出端口与通道组合，并说明为什么同号通道在不同端口上不冲突。

完成这三步后，你应该能把轨道、通道与端口分开核查，并解释通道不够时该拆端口而不是共用。做不到时，回到排查表按顺序重来。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:daw]]、[[instrument:drum-kit]]。
:::

::: en

```image
{"src":"assets/images/prod-midi-channels-and-ports-en.svg","alt":"MIDI 通道与端口的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI Channels and Ports: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you know a note message's status byte carries a channel number and that you can assign an output port to a track in a DAW. You do not need several hardware interfaces first, but you should tell the track panel from the channel byte in an event list. By the end you should answer four questions: what level a port is and what level a channel is; why the same channel number can exist on two ports; what happens when two tracks share a channel; and what to do when 16 channels run out. More importantly, you should be able to confirm channel and port assignment with an event list and track-by-track playback instead of inferring from track count.

## The problem

A channel is the address inside a message, and a port is the container for channels. Both can be counted, yet they are often confused.

With many parts, sixteen channels run out. Two tracks aimed at one channel mean one fader moves the other, while changing ports is expected to separate channels automatically. One file in the library packs 32 tracks into 16 channels; another has all 16 channels receiving setup messages while only 4 actually sound. These cases show that tracks, channels and sounding parts are three different things.

## Protocol or message

A port holds 16 channels, numbered 0 to 15. GM fixes channel 10 to drums. A port can be a DIN socket, a USB connection or a virtual port, and each counts separately, so the same channel number can appear on two ports. Omni mode receives every channel. A track is an organising unit in a file, a channel is an address in a message, and the two need not match.

There is a numbering trap here. Channel bytes count from 0, GM conventionally calls the drum channel the tenth, and DAW displays may count from 1. Do not judge by a number on screen: read the channel in the event list and confirm by playback that drums reach a percussion sound. A port is a container with its own set of 16 channels: DIN, USB and virtual ports each have 0 to 15, so a channel number on one port does not collide with the same number on another. In Omni mode the receiver does not filter by channel and responds to all of them.

## Settings and practice

Give each part its own channel and leave 10 for drums. Label ports in the project when more than one is in use. Virtual loopbacks connect two programs. Avoid two tracks sharing a channel and register. When sixteen channels run out, add a port instead of sharing.

In practice, assign a channel to each part and keep drums on channel 10, then confirm in the event list that each track's messages carry that number. In a multi-port project label the output port as well, so a channel number is never given without its port. To connect two programs, use a virtual loopback and confirm mapping on both ends. Two tracks on one channel with overlapping ranges are the worst case and should be avoided. When all 16 channels are used, add a port rather than making parts share an address.

## What to listen for

When two tracks share a channel, one track's CC7 changes the other's level. A drum part sent to channel 1 turns into piano keys.

Push CC7 on one track alone and hear whether another follows. Then play the drum part alone and confirm it reaches a percussion sound rather than piano. Both faults trace back to a channel byte in the event list: the problem is the address, not the fader.

## Common misunderstandings

Track count is not channel count. Channel 10 is not the tenth track. USB does not mean unlimited channels.

A related mistake is expecting a port change to separate channels by itself. A port is just another set of 16 addresses; if you point two tracks at the same channel on the new port, nothing changed. What separates parts is giving them different channels, or different port-and-channel combinations.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C3", "G3", "C4", "E4"], "label": "One channel, one address", "label_en": "One channel, one address", "hint": "听和弦，再想每个音都带着同一个通道号", "hint_en": "Hear the chord, then picture every note carrying the same channel number"}
```

This source only plays a fixed piano phrase. It will not display channel numbers or assign ports for you. It carries the reminder that every note in a chord shares one channel number; the real check belongs in the event list.

## Actionable steps

1. Pin one project, open the event list and read the channel of each track's messages.
2. Assign a channel to each part, keeping drums on channel 10, and confirm it in the event list.
3. With several ports, label every track's output port and make sure no port-and-channel pair repeats.
4. Push CC7 on one track alone and hear whether another track's level follows.
5. Play the drum part alone and confirm it reaches a percussion sound rather than piano keys.
6. For two connected programs, use a virtual loopback and confirm port mapping on both ends.
7. When 16 channels run out, add a port rather than sharing, and record the final assignment table.

## A concrete case

Take two string tracks where pushing CC7 on one also moves the other. A checkable approach: read both tracks' channel numbers in the event list. If they match, move one to a free channel, push CC7 alone again and confirm the other no longer moves. The basis is the channel byte and the playback result, not the row number in the track panel.

A second case is a drum part that sounds like piano. Find the drum notes' channel and check it against the GM drum convention. The library file keeps drums on channel 10; if yours sits elsewhere, move it back and confirm with a percussion sound in playback.

A third case is needing another part after all 16 channels are used. Add a port, place the new part on a free channel there and label the port clearly in the project. Do not let it share a channel with an existing part, or the two will move each other's controllers.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| One fader moves another track | Both tracks' channels | Shared channel | Give one an independent channel and test CC7 alone |
| Drums sound like piano | Drum note channel | Not on the drum channel | Move back to channel 10 and confirm in playback |
| Screen numbers do not match | Channel numbering start | 0-based and 1-based mixed | Read the channel byte in the event list |
| Same channel interferes | Port assignment | Same number on two ports treated as one | Label ports and play each separately |
| Crosstalk in Omni mode | Receive mode | Receiver not filtering by channel | Turn Omni off or assign a channel and replay |
| Channels run out | Number of ports | Only one port in use | Add a port instead of sharing channels |
| Not enough parts on USB | Port versus channel concept | USB treated as unlimited channels | Reassign by port-and-channel pairs |

Keep the checking order fixed: channel byte, port assignment, numbering start, receive mode, port count. Confirm the address by playback before discussing range and timbre.

## Exercises and acceptance

Exercise one: read each track's channel in one file and draw a track-to-channel table. You pass when you can find the channel byte in the event list and explain why track count can exceed channel count.

Exercise two: create two tracks on one channel, push CC7 to hear the crosstalk, then move one to an independent channel and repeat. You pass when the crosstalk is audible before the change and gone after it.

Exercise three: configure the same channel number on two ports and play each separately. You pass when you can point to the port-and-channel pair in the project and explain why the same number on different ports does not collide.

After these three, you should separate track, channel and port when checking a project and explain why a full set of channels calls for another port rather than sharing. If you cannot, go back to the check table in order.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:daw]], [[instrument:drum-kit]].
:::

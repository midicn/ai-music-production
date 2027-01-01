---
id: midi-origins
site: prod
cat: B1
title: MIDI 的由来
title_en: How MIDI Began
summary: 1983 年定下的串行协议，用三字节讲清音高、力度与开关。
summary_en: A serial agreement from 1983 that describes pitch, touch and switches in three bytes.
level: standard
tags: [MIDI, 历史, 协议, 1983]
tags_en: [MIDI, history, protocol, 1983]
alias: [MIDI 由来, MIDI 历史, 1983, MIDI 1.0]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:synthesizer]]"
  - "[[period:contemporary]]"
instances:
  - oga-000297 | 格式 0 单轨文件，5 个通道 1081 个音符，仍是 1983 年的消息骨架
  - groove-000007 | 单轨鼓循环，210 个音符全靠 Note On 与 Note Off 说清
  - pdmx-000799 | 格式 1 的 43 条轨，15 个通道共用同一套三字节语法
sources:
  - MIDI 1.0 规范对物理层、串行速率与消息格式的定义——依据来自 MMA 公开规范。
  - 1983 年规范发布前后的行业协作背景，对照公开技术史料整理。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
MIDI 不是音源，也不是文件格式，而是一份关于怎样把演奏动作说清楚的约定。1983 年之前，各家合成器用各自的接口，互相对不上；一份共同协议让不同厂商的机器第一次能坐在同一条线上说话。

## 读者前提与学习目标：是什么与为什么

读者只要知道音高、力度、音色切换与时钟这几个词，理解信号需要通过线缆传递即可，不需要熟悉模拟电路。这里的「是什么」指 MIDI 1.0 这套 1983 年定下的串行协议，以及它用状态字节加数据字节描述动作的方法；「为什么」要单独学，是因为今天很多怪象——换设备后音色变了、长链路上时间飘了、老机器不响应新消息——都能追溯到当年定下的物理层与消息约定。读完应能回答：协议是什么、为什么当年那样定、怎么听出来它保住的是动作而不是声音、哪里容易错。四问答完，才算理解 MIDI 的边界。

## 问题

两台设备要一起演奏，先得对齐电压、扫描方式与时间单位。没有共同语言，音高与力度只能靠耳朵和手去凑，换一台机器就要重来。1983 年之前的问题是具体的：每台合成器有自己的接口与电压范围，连线之后要么不响应，要么音高错位；时钟也各走各的，合奏很快散架。协议要解决的不是音质，而是「谁在什么时候按了哪个键、按得多重」这件事如何被不同的机器同样理解。把动作说清楚之后，声音交给各自的音源，问题就被切成两层。

## 协议或消息

1981 年 Sequential Circuits 提出方案，1983 年 MIDI 1.0 规范由 MMA 与 JMSC 发布。物理层是 5 针 DIN 电流环，31250 比特每秒，接收端用光耦隔离。数据字节只有 7 位，最高位留给状态。音符、力度、音色切换与时钟，都在同一根线上排队。16 个通道让一台控制器分派多个声部。把判据落到字节上：状态字节最高位为 1，数据字节最高位为 0，接收端靠这一位同步；一个典型 Note On 是状态、键号、力度三个字节，因此「三字节讲清音高、力度与开关」不是修辞；通道号写在状态字节低四位，从 0 数到 15；时钟与系统消息不属于某个通道。电流环与光耦隔离的意义是抗干扰与避免地环路，这也是老设备接线简单却可靠的原因。

## 参数与做法

MIDI OUT 接 MIDI IN，THRU 只转发不加工。链路过长会累积延迟，超过三台就改用分配器。两台设备争当主时钟时，只留一个时钟源。老设备只认通道消息，别急着发 SysEx。做法上可以再细一点：接线时先确认两端方向，OUT 对 IN 是基本规则；串接多台时每经过一级都会增加一点点传输时间，因此设备多了要用分配器而不是一路串下去；时钟只留一个主源，其余跟随，否则节拍会互相拉扯；面对老设备先发最基本的音符与控制器消息，确认能响应后再试系统专有消息。这些做法都源自当年物理层的限制，今天仍成立。

## 听什么

同一份演奏换到另一台音源，音高与节拍仍在，音色与力度曲线会变。协议保住了动作，保不住声音。听辨时可以先固定演奏数据，只换音源：音高顺序与节奏骨架不会变，但音头、尾音与力度响应会明显不同。再反过来听一条长链路上经过多级转发的鼓点，如果重音开始不稳，先怀疑链路时间累积，而不是鼓音源。理解这层分工，就知道为什么「同一份 MIDI 文件在两个软件里不一样」不是文件坏了，而是声音本来就不在文件里。

## 常见误解

MIDI 不是音频，线里没有声音。MIDI 文件也不是波形文件。1983 年的消息今天仍在用，新版只是加宽了数值。还有一种误解是以为 DIN 线被淘汰就等于协议过时：传输介质可以换成 USB 或网络，承载的消息骨架仍是那一套。也不要以为 16 个通道是 16 条物理线，它们只是状态字节低四位的地址。把协议与接口、文件、音色分开，才知道该在哪一层找问题。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"三字节里的演奏","label_en":"A performance in three bytes","hint":"听音头，再想 1983 年的接收器也收到同样的状态、键号与力度","hint_en":"Hear the attack, then picture a 1983 receiver getting the same status, key and velocity"}
```

```image
{"src":"assets/images/prod-midi-origins.svg","alt":"MIDI 的由来的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for How MIDI Began: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

先确认手上的设备各支持哪些消息类型，老设备从最基本的通道消息开始试。再按 OUT 对 IN 接好，避免把 THRU 当成输出口反复串接。然后设一个主时钟，其余设备跟随，听一段节拍确认没有互相拉扯。接着发送一条最简单的音符消息，确认接收端响应后，再试音色切换与控制器。之后逐步增加设备，每加一台就重听一次鼓点，找出时间开始变松的临界点。最后把链路连接方式与主时钟选择写进记录。每一步都对应一个可复现的现象，例如「第三台接入后重音开始晃」，而不是笼统的「系统不稳」。

## 具体案例

库里的 oga-000297 是格式 0 单轨文件，5 个通道、1081 个音符，仍是 1983 年的消息骨架，适合看三字节语法怎样反复出现。groove-000007 是单轨鼓循环，210 个音符全靠 Note On 与 Note Off 说清，能听出状态字节的最高位区分有多重要。pdmx-000799 是格式 1 的 43 条轨，15 个通道共用同一套三字节语法，说明多轨结构并不改变底层消息。听这些例子时，重点是把「某台设备怎么理解这条消息」与「它发出什么声音」分开；数值以实际解析为准，这里只示范观察角度。

## 失败案例与排查

按现象回查，先看接线与时钟，再看消息类型。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 接收端完全无响应 | 方向接反或速率不匹配 | OUT 是否接 IN、两端协议是否一致 | 重新接线并统一设置 |
| 音高错位 | 设备用各自电压或扫描方式 | 是否双方都按 MIDI 约定 | 换回标准 MIDI 设备 |
| 合奏越走越散 | 多台设备争当主时钟 | 时钟源数量 | 只留一个主时钟 |
| 长链路时间变松 | 串接累积延迟 | 设备数量与链长 | 超过三台改用分配器 |
| 老机器不理新消息 | 发了 SysEx 或扩展消息 | 消息类型是否在老设备支持范围 | 先用通道消息确认 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从接线开始：按 OUT 对 IN 接两台设备，只发音符消息，确认响应后再加时钟与控制器；每加一种消息都重听一次，记录哪一步开始出问题。第二步是换音源：拿同一份演奏数据换一台音源，说出哪些没变、哪些变了，并把「动作」与「声音」分列。验收标准写具体：能解释 31250 比特每秒与三字节消息的关系，能说出最高位怎样区分状态与数据，能说明 16 个通道是地址而非线数。哪里容易错，就错在把协议当音质、把通道当线、把新版当另起炉灶；这三点说清，本条即达标。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:synthesizer]]、[[period:contemporary]]。
:::

::: en
MIDI is neither a sound nor a file format but an agreement about describing performance actions. Before 1983, every synth had its own interface. A shared protocol let machines from different vendors share one wire for the first time.

```image
{"src":"assets/images/prod-midi-origins-en.svg","alt":"MIDI 的由来的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for How MIDI Began: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers need only know what pitch, velocity, program change and clock mean, and that signals travel over cables; analogue electronics is unnecessary. The "what" is MIDI 1.0, the serial protocol settled in 1983, and its method of describing actions with a status byte plus data bytes. The "why" matters because many present-day oddities — timbre shifting after a device swap, timing drifting on a long chain, old gear ignoring new messages — trace back to the physical layer and message conventions fixed then. By the end you should answer: what the protocol is, why it was defined that way, how to hear that it preserves actions rather than sound, and where mistakes hide. All four define MIDI's boundary.

## The problem

Two devices had to agree on voltage, scanning and time. Without a shared language, pitch and touch were matched by ear, and every new machine started over. Before 1983 this was concrete: each synth had its own connector and voltage range, so a cable either produced no response or the wrong pitch, and clocks ran independently so ensembles fell apart. The protocol was not about sound quality but about making "who pressed which key, when, and how hard" mean the same thing on different machines. Once actions were described clearly, sound was left to each source and the problem split into two layers.

## Protocol or message

Sequential Circuits proposed a scheme in 1981, and MIDI 1.0 appeared in 1983 from the MMA and JMSC. Its physical layer is a five-pin DIN current loop at 31,250 bits per second, isolated by an opto-coupler. Data bytes carry seven bits, the top bit reserved for status. Notes, velocity, program changes and clock queue on one wire. Sixteen channels let a controller address several parts. On the bytes: a status byte has its top bit set, a data byte has it clear, and the receiver syncs on that single bit. A typical Note On is status, key number, velocity — three bytes — so "three bytes describe pitch, touch and switching" is literal. The channel lives in the low nibble, counting 0 to 15; clock and system messages belong to no channel. The current loop and opto-isolation buy noise immunity and break ground loops, which is why old gear was simple to wire yet reliable.

## Settings and practice

Connect MIDI OUT to MIDI IN; THRU forwards unchanged. Long chains accumulate delay, so use a splitter beyond three devices. When two devices want to be clock master, keep one source. Old gear understands channel messages, so skip SysEx at first. Refine the routine: check directions before wiring, since OUT to IN is the basic rule; each hop on a chain adds a little transmission time, so use a splitter rather than daisy-chaining; keep one clock master and let the rest follow, or the beat pulls against itself; with old gear send basic notes and controllers first, then try system-exclusive messages. These practices come from the physical layer defined in 1983 and still hold.

## What to listen for

Move the performance to another sound source and pitch and tempo remain, while timbre and the velocity curve change. The protocol preserves the action, not the sound. Fix the performance data and change sources: note order and rhythmic skeleton stay, while attack, tail and velocity response differ clearly. Then listen to a drum passage forwarded through several stages of a long chain; if accents become unsteady, suspect accumulated link time before blaming the drum source. This division explains why "the same MIDI file sounds different in two programs" is not a broken file — the sound was never in it.

## Common misunderstandings

MIDI is not audio and the cable carries no sound. A MIDI file is not a waveform. Messages from 1983 still work, and newer versions widen the numbers. Another mistake is treating the disappearance of DIN cables as protocol obsolescence: the medium can become USB or network while the message skeleton stays the same. Nor are sixteen channels sixteen physical wires; they are addresses in the low nibble of a status byte. Keep protocol, interface, file and timbre separate and you know which layer to inspect.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5"], "label": "A performance in three bytes", "label_en": "A performance in three bytes", "hint": "听音头，再想 1983 年的接收器也收到同样的状态、键号与力度", "hint_en": "Hear the attack, then picture a 1983 receiver getting the same status, key and velocity"}
```

## Executable steps

First check which message types each device supports, starting old gear on basic channel messages. Wire OUT to IN, avoiding repeated daisy-chaining through THRU. Set one master clock, let the rest follow, and listen to a passage to confirm nothing pulls against itself. Send a single note message; once the receiver responds, add program changes and controllers. Then add devices one at a time, listening to drums after each, to find where timing starts to loosen. Finally record the wiring and clock choice. Each step should produce a repeatable observation — "accents started to drift after the third device" — rather than a vague "system is unstable".

## A concrete case

In the library, oga-000297 is a format 0 single-track file with five channels and 1081 notes, still the 1983 message skeleton, ideal for seeing the three-byte syntax recur. groove-000007 is a single-track drum loop whose 210 notes rely entirely on Note On and Note Off, showing why the top bit must distinguish status from data. pdmx-000799 is a format 1 file with 43 tracks whose 15 channels share the same three-byte syntax, proving that multi-track structure does not change the underlying messages. Focus on how a device interprets a message versus the sound it produces; verify figures by parsing.

## Failure cases and checks

Work by symptom: wiring and clock first, message type second.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Receiver never responds | Wrong direction or mismatched rate | Is OUT connected to IN and protocol aligned | Rewire and match settings |
| Pitch is displaced | Devices use their own voltage or scanning | Do both follow MIDI conventions | Return to standard MIDI gear |
| Ensemble drifts apart | Several devices claim master clock | Number of clock sources | Keep one master |
| Long chain feels loose | Daisy-chain delay accumulates | Device count and chain length | Use a splitter beyond three devices |
| Old gear ignores messages | SysEx or extended messages sent | Message types the gear supports | Confirm with channel messages first |

## Exercises and acceptance: how to hear it and where it goes wrong

Start with wiring: connect two devices OUT to IN, send notes only, confirm response, then add clock and controllers, listening after each addition and recording where trouble starts. Next, change sources with the same performance data and say what stayed and what changed, listing "action" and "sound" separately. Acceptance is concrete: you can explain 31,250 bits per second against a three-byte message, say how the top bit separates status from data, and state that sixteen channels are addresses, not wires. The places to go wrong are treating protocol as sound quality, channels as wires, and the new version as a fresh start. Get those three right and this entry is learned.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:synthesizer]], [[period:contemporary]].
:::

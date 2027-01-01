---
id: pitch-bend
site: prod
cat: B1
title: 弯音（Pitch Bend）
title_en: Pitch Bend
summary: 弯音用 14 位数值表示偏离中心的量，范围由 RPN 决定。
summary_en: Pitch Bend sends a 14-bit offset from centre, and an RPN decides how far that offset reaches.
level: standard
tags: [MIDI, 弯音, 音高, RPN]
tags_en: [MIDI, pitch bend, pitch, RPN]
alias: [弯音, 弯音轮, Pitch Bend, 滑音轮]
links:
  - "[[glossary:midi-protocol]]"
  - "[[instrument:violin]]"
  - "[[period:romantic]]"
instances:
  - oga-000089 | 含 241 条弯音，按有符号偏移统计为 −2702 至 0；此处 0 代表原始值 8192 的中心 | Contains 241 bends spanning signed offsets −2702 to 0; offset 0 corresponds to raw centre value 8192
  - oga-000025 | 含 91 条弯音，有符号偏移最低 −8192；实际下滑音程仍由音源范围决定 | Contains 91 bends reaching signed offset −8192; the actual interval still depends on receiver bend range
  - oga-000013 | 含 43 条中心弯音事件：有符号偏移为 0，原始 14 位值为 8192 | Contains 43 centre-bend events — signed offset 0, raw 14-bit value 8192
sources:
  - "https://midi.org/summary-of-midi-1-0-messages"
  - "https://midi.org/midi-1-0-control-change-messages"
  - MIDI 1.0 规范对弯音消息的 14 位编码；MMA 公开规范是主要依据。
  - RPN 0 的弯音范围设置——依据来自合成器文档。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
Pitch Bend 以通道为单位发送音高偏移。MIDI 1.0 的中心数值固定为 8192；偏移对应多少半音，由接收音源的弯音范围决定。

## 问题

吉他的推弦、弦乐的滑音、合成器的俯冲，都靠弯音。范围没对齐，同样的数值会滑出不同的音程；忘了回中，整段都会偏高。

核查弯音有三个位点：发送端与接收端的范围是否一致；一串弯音之后有没有回到 8192；弯音作用在哪些音符上。第三点最容易被忽略，因为通道弯音会影响同通道所有发声音符，和弦里的某一根弦想单独滑动，不能用普通通道弯音实现。

## 读者前提与学习目标

开始前只需知道弯音是一条表示相对偏移的消息，不是音符：它自己不发声，只改变音源当前音符的音高。不必先学 14 位二进制换算，只要能分清中心值、偏移量与接收范围三者就够。读完应做到四件事：说出 8192 为什么是中心而不是零；判断范围不匹配时音程如何变化；在一段弯音之后核对回中；区分通道弯音与逐音控制。本节的范围数字都是起点和示例，用来建立尺度感，不是固定设置。

## 协议或消息

状态字节 0xEn，后跟两个数据字节，低 7 位在前，高 7 位在后，合成 14 位数值。0x2000 为中心，0 为最低，0x3FFF 为最高，实际偏移由音源设定的范围决定，默认常见为上下各两个半音。RPN 0 可以改范围，先发 CC101 与 CC100 都为 0，再用 CC6 写半音数、CC38 写音分。弯音作用于所在通道的所有发声音符。

14 位的意义在于分辨率：把中心到端点分成八千多步，慢速滑音也能写得平滑。两个数据字节各自只用低 7 位，这是 MIDI 的既定编码，不要把高位置误读成负号。有符号偏移是把 8192 当作零点重新记数，取值范围约为 −8192 到 +8191，这只是记法，不改变线上的数值。RPN 0 的设置是发送端与接收端共同的约定，只在一边改会造成音程不一致。

## 参数与做法

工程与音源的弯音范围要一致，结束后发送 8192 回中。可围绕中心画周期性弯音来做颤音，也可使用音源映射到 CC1 的内部调制，两者的曲线与控制范围不同。普通通道弯音会影响同通道所有发声音符；要让和弦中一音独立滑动，应分通道或使用双方支持的逐音控制方案。

颤音的两种做法要分清：画弯音是显式写出每一个偏移，曲线可任意编辑但占用事件；用 CC1 调制是交给音源的内部 LFO，控制量小且曲线由音源决定。两者不要叠加，否则音高会同时被两路控制。回中的时机也要核查：一段弯音结束后若停在非中心值，下一句从这里起音就会整体偏高或偏低，听起来像音准问题而不是弯音问题。

```image
{"src":"assets/images/prod-pitch-bend.svg","alt":"弯音（Pitch Bend）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pitch Bend: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在工程与接收音源上核对弯音范围，确认两边半音数一致。
2. 发送一次最低值，听下滑是否到达预期的音程，再发送最高值核对上滑。
3. 发送 8192 回中，确认音高回到原始位置。
4. 在一段弯音之后检查最后一个事件是不是中心值。
5. 画一条围绕中心的周期性弯音，听颤音速率与深度是否可控。
6. 改用 CC1 调制做同一段颤音，比较两种方式的控制范围。
7. 在和弦上发送通道弯音，确认所有音一起移动，而不是只有某个音滑动。
8. 若需单音独立滑动，改为分通道或确认双方支持逐音控制方案。

## 听什么

从中心拉到最低，默认范围下是两个半音的下滑；小幅弯音更像音准漂移，大幅才像滑音。

听的时候先定一个参照音，再拉到端点，看是否落在预期的音程上。小幅偏移容易被听成音准不稳，这是尺度问题而不是错误：判断标准是它是否覆盖到目标音。回中之后要再听一次参照音，确认没有残留偏移。和弦上的弯音要听所有音是否同向移动，若只有一个音动，说明用了逐音控制而不是通道弯音。

## 具体案例

本页实例给出三种弯音分布。oga-000089 含 241 条弯音，按有符号偏移统计为 −2702 至 0，其中 0 代表原始值 8192 的中心，适合核对一段弯音之后是否回到中心。oga-000025 含 91 条弯音，有符号偏移最低 −8192，达到最低端点，但实际下滑音程仍由音源范围决定，适合验证范围设置。oga-000013 含 43 条中心弯音事件，有符号偏移为 0、原始 14 位值为 8192，适合练习在事件列表里辨认中心值。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 常见误解

弯音不是音符，不能单独发声。范围不是固定的。中心值不是 0。

把中心值当成零是常见误读：在线上，8192 才是中心，0 是最低端点；有符号偏移里的零只是另一种记法。另一个误区是把弯音当成音量或表情控制，它只改音高，力度与音色要靠其他消息。还要留意弯音的作用范围：它不是逐音的，同一个通道上正在响的所有音符都会跟着移动。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["A4","B4","C5","D5"],"label":"弦乐音高参照","label_en":"String pitch reference","hint":"这里播放离散音符，没有执行两秒弯音。实际滑音需在音序器中发送连续 Pitch Bend，并检查音源的半音范围。","hint_en":"This plays discrete notes, not a two-second bend. An actual slide needs continuous Pitch Bend events and the receiver’s semitone range checked."}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 同样的数值滑出不同音程 | 发送端与接收端范围不一致 | 用 RPN 0 对齐两边半音数，再重发一次 |
| 弯音之后整段偏高或偏低 | 最后一个事件没有回到 8192 | 在事件列表里检查末尾是否为中心值 |
| 弯音听起来像音准漂移 | 偏移量太小没有覆盖目标音 | 增大偏移或核对范围，不要误判为音准问题 |
| 颤音控制不了深度 | 弯音与 CC1 调制叠加或冲突 | 只用一种方式，删掉另一路控制 |
| 和弦里只有一个音滑动 | 用的是逐音控制而非通道弯音 | 确认音源支持的方案，或改为分通道 |
| 把 0 当成中心导致音高错乱 | 混淆了有符号偏移与原始 14 位值 | 记住线上中心是 8192，有符号零只是记法 |
| 回中后音高仍不对 | 音源自身有微调或音准设置 | 在音源里核对微调，排除其他音高控制 |

## 练习与验收标准

练习一：在 oga-000089 里找一段弯音，核对它是否回到原始值 8192。验收标准是能在事件列表里辨认中心值与有符号零的对应关系。

练习二：把工程范围设为上下各两个半音，在音源上分别设为两个与四个半音，各发一次最低值。验收标准是能听出同一个数值滑出不同音程，并说明原因。

练习三：用弯音与 CC1 各做一段颤音。验收标准是能说出两者的曲线和控制范围差别，且不把它们叠加。

练习四：在一个三音和弦上发送通道弯音。验收标准是能确认三个音一起移动，并说明让单音滑动需要什么条件。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[instrument:violin]]、[[period:romantic]]。
:::

::: en

```image
{"src":"assets/images/prod-pitch-bend-en.svg","alt":"弯音（Pitch Bend）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pitch Bend: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Guitar bends, string slides and synth dives all depend on it. If the range is mismatched, the same value produces a different interval, and a forgotten return to centre leaves the whole part sharp.

Three points are worth checking: whether sender and receiver agree on the range; whether a run of bends returns to 8192; and which notes the bend affects. The third is most often missed, because a channel bend moves every sounding note on that channel, so a single string in a chord cannot slide on its own with an ordinary bend.

## Prerequisites and learning goals

Before starting, know that Pitch Bend is a relative offset message, not a note: it makes no sound itself and only changes the pitch of notes already sounding. You need not learn 14-bit conversions; separating centre value, offset and receiver range is enough. By the end you should be able to do four things: say why 8192 is the centre rather than zero; judge how a range mismatch changes the interval; verify a return to centre after a run of bends; and distinguish channel bend from per-note control. The range figures here are starting points and examples for scale, not fixed settings.

## Protocol or message

The status byte is 0xEn followed by two data bytes, low 7 bits first and high 7 bits second, forming a 14-bit value. 0x2000 is centre, 0 is the bottom and 0x3FFF the top. The offset comes from the instrument's range, often two semitones each way. RPN 0 changes that range. Send CC101 and CC100 as 0, then CC6 for semitones and CC38 for cents. A bend affects every sounding note on the channel.

Fourteen bits mean resolution: the span from centre to either end is divided into more than eight thousand steps, so a slow slide can still be written smoothly. Each data byte uses only its low seven bits, an established encoding, and the high bit is not a sign. A signed offset simply re-counts with 8192 as zero, running roughly from −8192 to +8191; this is notation only and does not change the wire value. RPN 0 is an agreement shared by sender and receiver, and changing it on one side alone causes interval mismatch.

## Settings and practice

Match bend range in the sequencer and receiver, and send 8192 to return to centre. Vibrato can be drawn as periodic bends around centre or generated by an instrument's CC1 mapping; their control and response differ. Ordinary channel bends affect every sounding note on that channel. Independent movement within a chord requires separate channels or a mutually supported per-note control scheme.

The two vibrato methods must be distinguished. Drawn bends write every offset explicitly, giving an editable curve at the cost of many events. CC1 modulation hands the task to the instrument's internal LFO, using little data with a curve decided by the instrument. Do not stack them, or pitch will be driven by two routes at once. Check the return point too: if a run of bends ends away from centre, the next phrase starts sharp or flat and sounds like an intonation fault rather than a bend problem.

## Executable steps

1. Check the bend range in both the project and the receiving instrument and confirm the semitone counts match.
2. Send the lowest value and hear whether the slide reaches the intended interval, then check the top.
3. Send 8192 to return to centre and confirm the pitch goes back to its original place.
4. After a run of bends, check whether the last event is the centre value.
5. Draw a periodic bend around centre and hear whether rate and depth are controllable.
6. Use CC1 modulation for the same vibrato and compare the two control ranges.
7. Send a channel bend over a chord and confirm all notes move together rather than one string sliding.
8. If a single note must slide independently, use separate channels or confirm a supported per-note scheme.

## What to listen for

Pulling to the bottom gives a two-semitone slide at the default range. A small bend sounds like drifting intonation, while a large one sounds like a slide.

Fix a reference note first, then pull to the endpoint and see whether it lands on the intended interval. A small offset is easily heard as unstable intonation, which is a matter of scale rather than error: the test is whether it reaches the target note. After returning to centre, hear the reference again to confirm no residue remains. Over a chord, listen for all notes moving in the same direction; if only one moves, a per-note scheme is in use rather than a channel bend.

## A concrete case

The instances give three bend distributions. oga-000089 contains 241 bends with signed offsets from −2702 to 0, where 0 represents the raw centre value 8192, ideal for checking whether a run of bends returns to centre. oga-000025 contains 91 bends reaching signed offset −8192, the bottom endpoint, yet the actual downward interval still depends on the receiver range, making it a test of range setting. oga-000013 contains 43 centre-bend events, signed offset 0 and raw 14-bit value 8192, useful for practising recognition of the centre in an event list. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Common misunderstandings

A bend is not a note and cannot sound alone. The range is not fixed. The centre value is not 0.

Reading the centre as zero is a common error: on the wire, 8192 is centre and 0 is the bottom; the signed zero is only another notation. Another mistake is treating bend as volume or expression control, when it changes pitch only, leaving velocity and timbre to other messages. Also note the scope: a bend is not per-note, and every note sounding on the channel moves with it.

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["A4","B4","C5","D5"],"label":"String pitch reference","label_en":"String pitch reference","hint":"This plays discrete notes, not a two-second bend. An actual slide needs continuous Pitch Bend events and the receiver’s semitone range checked.","hint_en":"This plays discrete notes, not a two-second bend. An actual slide needs continuous Pitch Bend events and the receiver’s semitone range checked."}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The same value slides by different intervals | Sender and receiver ranges disagree | Align both with RPN 0 and resend |
| The part stays sharp or flat after a bend | The last event was not 8192 | Check the event list for a centre value at the end |
| A bend sounds like drifting intonation | Offset too small to reach the target note | Increase offset or check the range before blaming intonation |
| Vibrato depth cannot be controlled | Drawn bends and CC1 modulation are stacked | Use one method and remove the other |
| Only one note in a chord slides | A per-note scheme is in use instead of channel bend | Confirm the instrument's supported scheme or split channels |
| Treating 0 as centre derails pitch | Signed offset was confused with raw 14-bit value | Remember the wire centre is 8192 and signed zero is notation |
| Pitch is still wrong after returning to centre | Instrument has fine tune or other pitch settings | Check fine tune on the instrument and rule out other pitch controls |

## Exercises and acceptance criteria

Exercise one: find a bend run in oga-000089 and check whether it returns to raw 8192. The acceptance criterion is recognising the relation between centre and signed zero in the event list.

Exercise two: set the project range to two semitones and the instrument to two and then four, sending the bottom value each time. The acceptance criterion is hearing the same value slide by different intervals and explaining why.

Exercise three: write one vibrato with bends and one with CC1. The acceptance criterion is stating the difference in curve and control range without stacking them.

Exercise four: send a channel bend over a three-note chord. The acceptance criterion is confirming all three move together and stating what is needed for one note to slide alone.

## Related entries

See also: [[glossary:midi-protocol]], [[instrument:violin]], [[period:romantic]].
:::

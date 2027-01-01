---
id: midi-latency-and-jitter
site: prod
cat: B1
title: MIDI 延迟与抖动
title_en: MIDI Latency and Jitter
summary: 延迟是消息到达晚，抖动是每次晚得不一样；两者都改变律动。
summary_en: Latency is a message arriving late; jitter is each arrival being late by a different amount.
level: standard
tags: [MIDI, 延迟, 抖动, 缓冲]
tags_en: [MIDI, latency, jitter, buffer]
alias: [MIDI 延迟, 抖动, jitter, 回环延迟]
links:
  - "[[glossary:latency]]"
  - "[[glossary:midi-protocol]]"
  - "[[glossary:latency-compensation]]"
  - "[[instrument:software-synth]]"
instances:
  - musicnet-000315 | 包含演奏速度变化，可区分谱面时间变化与链路延迟 | Tempo-changing performance data for distinguishing scored timing from link latency
  - groove-000693 | 鼓点偏离网格的律动参照，不是传输抖动测量 | Off-grid drum phrasing, not a transmission-jitter measurement
  - pdmx-000799 | 含速度变化的音符时序参照，不证明实时设备发生漂移 | Note and tempo timing reference, not evidence of real-time device drift
sources:
  - "https://help.ableton.com/hc/en-us/articles/360010545559-How-Latency-Works"
  - "https://midi.org/summary-of-midi-1-0-messages"
  - MIDI 1.0 串行速率与 USB MIDI 类帧长的公开定义——依据来自规范。
  - 本库文件的音符落点统计，由本地 SMF 解析脚本核对，数值随文件而定
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
软音源按下键盘有拖尾，录音后音符整体偏后，或前后不稳。多半不是音源慢，而是链路与缓冲。延迟与抖动都改变律动，但一个能补偿，一个只能减小，混为一谈就会用错办法。

## 读者前提与学习目标：是什么与为什么

读者需要知道 MIDI 传的是事件而不是声音，理解音符从按下到出声会经过接口、软件与音频输出几段，见过音序器的缓冲设置即可。这里的「是什么」是两个量的区分：延迟是消息到达晚了一个相对稳定的量，抖动是每次晚得不一样。「为什么」必须单独学，因为稳定偏移可以靠时间线补偿，分散程度却只能靠减小缓冲、稳定调度去压；把抖动当延迟补偿，结果只会让落点看起来对齐而听起来仍不稳。读完应能回答：两者是什么、为什么来源不同、怎么听出来、哪里容易错。四问都答得出，才不会把演奏问题全推给音源。

## 问题

延迟与抖动常被混为一谈。前者让整段一起晚，后者让每个音晚得不同。前者可以补偿，后者只能减小。实际问题往往叠加：整段偏后几十毫秒，同时每个音还有几毫秒的随机分散，此时只做整体补偿，听感依旧松。另一个常见误会是拿谱面时间的变化当链路抖动：演奏者故意的提前与推迟属于表达，不是传输缺陷。判断之前必须先把「写下来的时间」与「实际到达的时间」分开记录，否则测的是演奏而不是链路。

## 协议或消息

传统五针 DIN MIDI 1.0 的串行速率为 31,250 bit/s，一个带起止位的字节约 320 μs，三字节消息约 0.96 ms；Running Status 可减少后续重复消息的字节数。USB、蓝牙和网络传输有不同的封包与调度方式，不能一概说成固定 1 ms 延迟。演奏到出声还包括音频缓冲、插件运算和转换器延迟。把判据落到可测量的点上：串行链路上每条消息的长度可直接换算成传输时间，重复消息因省略状态字节而更短；USB 与网络则要看帧长与调度周期，不给固定值；从按键到扬声器，至少要分别记下发送时刻、接收时刻与音频输出时刻，三者两两相减才得到链路段与渲染段各自的偏移。只测其中一段，无法解释整体现象。

## 参数与做法

分别测量 MIDI 事件到达时间与音频输出的往返延迟，重复多次，区分稳定偏移与分散程度。软件音源要降低的是实际监听链路延迟；接口的直接监听通常只绕过外部音频输入的 DAW 路径，不能让尚未渲染的软件乐器提前发声。不要用补偿后的时间线位置代替演奏者实际听到的延迟。做法上可固定为：先做多次回环测试，把每次的偏移量列成序列，看它是集中在一个值附近还是散开；再单测音频输出路径，把缓冲与插件造成的延迟单独量出来；最后才考虑补偿，且只补偿稳定部分。直接监听对外部输入有效，对软件音源无效，这个边界要分清楚。

## 听什么

整体偏后像拖拍，抖动像鼓手不稳。低频与鼓点最敏感，几毫秒就能听出松。听辨时先放一段稳定的鼓循环，若每个音都同样晚，重音位置还在，像是拖拍；若重音忽前忽后，就是分散在起作用。再听贝斯与底鼓同时进入的地方，这里对时间差最敏感，几毫秒的分散已经能听出「不咬合」。长音与铺底不适合判断抖动，因为它们没有清晰的起音点。把耳朵判断与测量序列对照，才能确认自己听的是偏移还是分散。

## 常见误解

延迟不是音源的问题。降低缓冲不总是更好。MIDI 时间戳不等于音频采样位置。还有一种误解是以为开启直接监听就能解决软件音源的拖尾：直接监听只绕过外部音频进入 DAW 的路径，尚未渲染的虚拟乐器不会因此提前出声。把补偿后的时间线当成真实体验也不对，时间线对齐不等于演奏者听到的声音对齐。谱面上的不规则落点同样不能拿来证明设备漂移，那是演奏本身的信息。

```audiolab
{"type":"rhythm","sig":"4/4","bpm":100,"pattern":"q e e q e e","label":"节奏落点参照","label_en":"Rhythmic placement reference","hint":"预先排好的节奏不是 MIDI 链路延迟测试。测量时要记录发送、接收和音频输出的时间，并重复比较。","hint_en":"A pre-sequenced pattern is not a MIDI-link latency test. Measure send, receive and audio-output times repeatedly."}
```

```image
{"src":"assets/images/prod-midi-latency-and-jitter.svg","alt":"MIDI 延迟与抖动的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI Latency and Jitter: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

先搭一条最小回环：由软件发出测试音符，记录发送时刻，再在接收端记录到达时刻，重复若干次，把偏移列成序列。接着用同一套方法测音频输出，从接收端触发到实际出声，记录多次结果。然后把两组序列分开看：第一组看是否集中，第二组看是否集中，分别算出稳定偏移与分散范围。再做 listening 对照，选一段有清晰底鼓的素材，先听原始版本，再听人为加入固定偏移的版本和加入随机分散的版本，确认自己能区分两者。最后只对稳定偏移做补偿，并保留测量记录。每一步都写明数值来源，别用「感觉好一点」代替结论。

## 具体案例

库里的 musicnet-000315 包含演奏速度变化，可用来区分谱面时间变化与链路延迟：把音符落点与速度曲线一起看，就能看出哪些不规则来自演奏。groove-000693 的鼓点偏离网格是律动参照，不是传输抖动的测量，拿它证明设备漂移会得出错误结论。pdmx-000799 含速度变化的音符时序同样只是参照，不证明实时设备发生漂移。三者共同说明一件事：库内文件是静态记录，不能直接当实时链路的测量报告。数值以实际解析为准，这里的例子只示范如何区分表达与缺陷。

## 失败案例与排查

按现象回查，先分清偏移还是分散，再决定补偿还是减缓冲。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 整段一起偏后 | 稳定链路或缓冲延迟 | 多次偏移是否集中 | 只补偿稳定部分 |
| 重音忽前忽后 | 抖动或调度不稳 | 偏移序列的分散范围 | 减小缓冲、稳定调度 |
| 直接监听后仍拖 | 软件音源未渲染 | 监听路径是否覆盖虚拟乐器 | 降低实际监听链路延迟 |
| 谱面不规则被当成故障 | 演奏本身的时间差 | 是否含速度变化 | 分离表达与链路 |
| 补偿后仍听起来松 | 把抖动当延迟处理 | 补偿是否只作用于稳定偏移 | 撤销过度补偿并测分散 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从测量开始：搭一次回环，记录发送、接收与音频输出三个时刻，重复多次，把偏移画成一列，说出它是集中还是散开。第二步是听辨：准备同一段鼓素材的三个版本，原样、固定偏移、随机分散，盲听后指出哪一个是哪一种。验收标准写具体：能解释 DIN 串行速率与三字节消息的关系，能说出直接监听对软件音源无效的原因，能说明时间戳不等于采样位置。哪里容易错，就错在把抖动当延迟补偿、把谱面表达当设备故障、把补偿后的时间线当真实听感；这三点说清，本条即达标。

## 相关条目

进一步对照：[[glossary:latency]]、[[glossary:midi-protocol]]、[[glossary:latency-compensation]]、[[instrument:software-synth]]。
:::

::: en
A software instrument feels sluggish, a recording lands behind the beat, or notes drift. The cause is often the chain and the buffer, not the sound engine. Latency and jitter both change groove, but one can be compensated and the other only reduced — confusing them sends you to the wrong fix.

```image
{"src":"assets/images/prod-midi-latency-and-jitter-en.svg","alt":"MIDI 延迟与抖动的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI Latency and Jitter: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers should know MIDI carries events rather than sound, understand that a keypress reaches the ear through an interface, software and audio output, and have seen buffer settings in a sequencer. The "what" is a distinction between two quantities: latency is a relatively stable lateness, jitter is a different lateness each time. The "why" needs its own treatment because a stable offset can be corrected on a timeline while spread can only be pushed down with smaller buffers and steadier scheduling; compensating jitter makes the grid look aligned while the groove still feels loose. By the end you should answer: what the two are, why their sources differ, how to hear them, and where mistakes hide. All four keep you from blaming the sound source for everything.

## The problem

Latency and jitter are easily confused. The first moves a whole passage late, the second makes every note late by a different amount. One can be compensated, the other only reduced. Real cases often combine both: a passage sits tens of milliseconds behind while each note scatters by a few more, so a global fix leaves the feel loose. A second mistake is reading changes in scored timing as link jitter — a performer's deliberate push and pull is expression, not a transmission fault. Separate written time from arrival time before judging anything, or you measure the player rather than the link.

## Protocol or message

Traditional five-pin DIN MIDI 1.0 uses 31,250 bit/s: roughly 320 μs per framed byte and 0.96 ms for three bytes. Running Status can shorten subsequent repeated messages. USB, Bluetooth and network MIDI have different packet and scheduling behaviour, so they do not share a fixed one-millisecond delay. Playing-to-sound latency also includes audio buffering, plug-in processing and conversion. On measurable points: on a serial link each message's byte count converts directly into transmission time, and repeated messages are shorter when the status byte is omitted; USB and network depend on frame length and scheduling, so no fixed value is given. From keypress to speaker, record at least the send, receive and audio-output instants — subtracting pairs isolates the link segment from the render segment. Measuring one segment alone cannot explain the whole.

## Settings and practice

Measure MIDI event arrival and audio round-trip latency separately, repeating the test to distinguish a stable offset from timing spread. For a software instrument, reduce the actual monitoring path. Interface direct monitoring generally bypasses the DAW for incoming external audio; it cannot make an unrendered virtual instrument sound sooner. A compensated timeline position is not the same as the performer's experienced delay. Fix the routine: run a loopback several times, list the offsets, and see whether they cluster or scatter; then measure the audio output path alone to isolate buffer and plug-in cost; only then compensate, and only the stable part. Direct monitoring helps external inputs, not software sources — keep that boundary clear.

## What to listen for

A constant offset sounds like dragging; jitter sounds like an unsteady drummer. Bass and kick reveal it first, where a few milliseconds already feel loose. Play a steady drum loop: if every note is equally late and accents stay in place, it reads as dragging; if accents move about, spread is at work. Then listen where bass and kick enter together, the most sensitive spot for a few milliseconds of spread, which makes them fail to lock. Long pads are poor jitter tests because they lack a clear attack. Match what you hear with the measurement series to confirm whether you are hearing offset or spread.

## Common misunderstandings

Latency is not the sound source's fault. A smaller buffer is not always better. A MIDI timestamp is not an audio sample position. Another mistake is expecting direct monitoring to fix a software instrument's tail: it only bypasses the DAW path for incoming external audio, and an unrendered virtual instrument cannot sound earlier because of it. Treating the compensated timeline as the real experience is also wrong — an aligned grid is not the same as aligned sound. Irregular written note positions cannot prove device drift either; they are information from the performance.

```audiolab
{"type":"rhythm","sig":"4/4","bpm":100,"pattern":"q e e q e e","label":"Rhythmic placement reference","label_en":"Rhythmic placement reference","hint":"A pre-sequenced pattern is not a MIDI-link latency test. Measure send, receive and audio-output times repeatedly.","hint_en":"A pre-sequenced pattern is not a MIDI-link latency test. Measure send, receive and audio-output times repeatedly."}
```

## Executable steps

Build a minimal loopback: have software send a test note, record the send instant, then record arrival at the receiver, repeating enough times to list a series. Measure the audio output the same way, from receiver trigger to audible sound. Read the two series separately: note whether each clusters and note the stable offset and spread of each. Then do a listening comparison with three versions of one drum passage — original, fixed offset, random spread — and identify which is which by ear. Finally compensate only the stable offset and keep the measurement record. Write the source of every figure; "feels better" is not a conclusion.

## A concrete case

In the library, musicnet-000315 contains tempo changes useful for separating scored timing from link latency: read note positions against the tempo curve to see which irregularities belong to the performance. groove-000693 offers off-grid drum phrasing as a groove reference, not a jitter measurement; using it to prove device drift fails. pdmx-000799 is another note-and-tempo timing reference, not evidence of real-time drift. All three show that library files are static records, not live link measurements. Verify figures by parsing; these entries only model the distinction between expression and defect.

## Failure cases and checks

Work by symptom: decide offset or spread first, then choose compensation or a smaller buffer.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Whole passage sits late | Stable chain or buffer delay | Do offsets cluster | Compensate only the stable part |
| Accents move about | Jitter or unstable scheduling | Spread of the offset series | Reduce buffer, stabilise scheduling |
| Still drags after direct monitoring | Software source unrendered | Does the path cover virtual instruments | Reduce the real monitoring path |
| Written irregularity called a fault | Performance timing | Tempo changes present | Separate expression from link |
| Still loose after compensation | Jitter treated as latency | Was compensation applied only to offset | Undo over-compensation and measure spread |

## Exercises and acceptance: how to hear it and where it goes wrong

Start with measurement: build one loopback, record send, receive and audio-output instants, repeat, then say whether the offsets cluster or scatter. Next, listening: prepare three versions of one drum passage — as-is, fixed offset, random spread — and identify each blind. Acceptance is concrete: you can explain DIN serial rate against a three-byte message, say why direct monitoring does not reach software sources, and state that a timestamp is not a sample position. The places to go wrong are compensating jitter as latency, reading expression as a fault, and treating a compensated timeline as real listening. Get those three right and this entry is learned.

## Related entries

See also: [[glossary:latency]], [[glossary:midi-protocol]], [[glossary:latency-compensation]], [[instrument:software-synth]].
:::

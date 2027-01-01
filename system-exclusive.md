---
id: system-exclusive
site: prod
cat: B1
title: 系统专用消息（SysEx）
title_en: System Exclusive
summary: SysEx 可传递厂商专用或通用系统设置；是否含校验和由具体消息格式决定。
summary_en: System Exclusive carries manufacturer-specific or universal settings; checksum requirements depend on the message format.
level: standard
tags: [MIDI, SysEx, 复位, 校验和]
tags_en: [MIDI, SysEx, reset, checksum]
alias: [系统专用消息, 系统码, SysEx, system exclusive]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:daw]]"
  - "[[instrument:timpani]]"
instances:
  - musicnet-000300 | 开头两条 SysEx，GM System On 之后紧跟 GS 复位
  - musicnet-000301 | 同一组 GM 与 GS 复位，后面接 16 次音色切换
  - musicnet-000302 | 复位之后低音通道在 43 与 45 之间往返
sources:
  - https://midi.org/midi-1-0-universal-system-exclusive-messages
  - https://static.roland.com/assets/media/pdf/MC-80_MC-80EX_OM.pdf
  - MIDI 1.0 规范对系统专用消息的结构定义；MMA 公开规范是主要依据。
  - GM System On 与 Roland GS 复位的字节序列，由本地文件解析核对
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
有些设置不属于任何通道，只能整机对话。这类消息就是系统专用消息。

## 问题

GM 复位、混响类型、采样载入，都不是某个音符的事。用 CC 做不到，用音色切换也做不到，只能走 SysEx。

## 读者前提与学习目标

读这节前，你只要知道 MIDI 消息由状态字节与数据字节组成，并能在十六进制视图里找到 F0 与 F7；不必先写过设备驱动，也不必背下各厂商手册。读完应做到四件事：说出 SysEx 与 CC、音色切换的分工差别；从一条消息里指出厂商 ID、数据与校验和的位置；判断一次复位该放在音符之前还是之后；在导出文件里确认 SysEx 没有被剥离。下面提到的时序余量与发送次数都是起点和示例，不是固定设置，换设备要按手册重查。还要接受一个前提：接收端可以不响应，发错了设备通常安静地忽略，所以排查要靠消息本身，而不是靠等待听感变化。

## 协议或消息

消息以 0xF0 开头，0xF7 结尾，中间是厂商 ID 与 7 位数据。厂商 ID 可以是一字节，也可以是 00 加两字节。接收端可以不响应。并非每条 SysEx 都带校验和；还有以 7E、7F 标识的通用 SysEx，不属于某一厂商。GM System On 是 F0 7E 7F 09 01 F7。Roland GS 复位是 F0 41 10 42 12 40 00 7F 00 41 F7，最后的 41 是校验和。文件里 SysEx 以带长度的 F0 事件保存。

## 参数与做法

复位消息通常安排在音符之前，并按设备手册留出执行时间；其他参数或数据传输消息则按用途发送，不是一律只发一次。确认设备 ID，发错时设备会安静地忽略。导出后检查 SysEx 是否被剥离。不同设备的校验和算法不同，不要照抄。有些音序器默认不记录 SysEx，导出前要确认轨道设置。复位只作用于当前端口，多端口时要逐个发送。

```image
{"src":"assets/images/prod-system-exclusive.svg","alt":"系统专用消息（SysEx）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for System Exclusive: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在十六进制视图里找到以 F0 开头、F7 结尾的事件，确认它是 SysEx，而不是普通通道消息。
2. 拆开一条已知消息，标出厂商 ID（一字节或 00 加两字节）与后面的 7 位数据。
3. 确认这条消息有没有校验和，按设备手册的算法核对最后一个字节，不要照抄别家的算法。
4. 把复位消息放到第一个音符之前，并按手册留出执行时间作为起点。
5. 对通用 SysEx（7E、7F 标识）与厂商 SysEx 分别发一次，确认设备是否响应。
6. 多端口时逐端口发送复位，不要只在当前端口发一次就以为全部完成。
7. 导出文件后重新打开，检查 SysEx 事件是否带有长度、是否被音序器剥离。
8. 最后听复位后的第一声，记录混响与音色是否回到默认，与复位前对照。

## 听什么

复位后混响与音色回到默认，紧接着的钢琴会更干或更湿，取决于复位前的设置。

## 常见误解

SysEx 不是音频。不是所有设备都响应。校验和也不是加密。

```audiolab
{"type":"instrument","gm":"Timpani","synth":"struck","phrase":["D2","A2","D3"],"label":"复位之后的第一声","label_en":"The first hit after a reset","hint":"听混响尾巴，想象 GS 复位把空间改回默认","hint_en":"Hear the reverb tail and imagine a GS reset returning the space to default"}
```

## 具体案例

拿 musicnet-000300 做第一组对照：开头两条 SysEx，GM System On 之后紧跟 GS 复位；在十六进制视图里逐字节读这两条消息，确认 F0、厂商标识、数据与 F7 都在，并核对 GS 复位末字节的校验和。第二组用 musicnet-000301，同一组 GM 与 GS 复位后接 16 次音色切换；听复位后第一声与第 16 次切换后的音色差别，判断复位有没有真的执行。第三组用 musicnet-000302，复位之后低音通道在 43 与 45 之间往返；把复位消息挪到一个音符之后，再听混响尾巴是否不同。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 复位后声音没变 | 设备不响应该 SysEx | 确认设备型号与手册支持范围 |
| 复位发生在音符之后 | 消息被排到了音符后面 | 把复位移到第一个音符之前并留执行时间 |
| 校验和不通过 | 照抄了别家的算法 | 按本设备手册重算末字节 |
| 导出后 SysEx 不见了 | 音序器默认不记录 SysEx | 检查轨道设置，重导一次 |
| 多端口只复位了一个 | 复位只作用于当前端口 | 逐端口发送，再逐端口回听 |
| 厂商 ID 写错 | 一字节与 00 加两字节混用 | 按手册核对 ID 长度再发 |
| 多台设备同时收到消息 | 没有确认设备 ID | 先设定目标设备 ID 再发 |
| 把校验和当成加密 | 误读了校验和的作用 | 按规范把它当作完整性检查手段 |

## 练习与验收标准

练习一：在 musicnet-000300 里拆出两条 SysEx，标出 F0、厂商 ID、数据与 F7。验收标准是能指出 GS 复位的末字节是校验和。

练习二：用 musicnet-000301 做一次复位前后的听感对照。验收标准是能说明第一声变干还是变湿，并把它与复位前的设置联系起来。

练习三：把 musicnet-000302 的复位消息移到音符之后导出一次。验收标准是能听出混响尾巴的差别，并说明时序为什么重要。

练习四：在一个多端口工程里逐端口发复位，再导出重开。验收标准是确认每条端口的 SysEx 都保留下来，而不是只看当前端口。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:daw]]、[[instrument:timpani]]。
:::

::: en
Some settings belong to no channel and require a conversation with the whole device. Those are System Exclusive messages.

```image
{"src":"assets/images/prod-system-exclusive-en.svg","alt":"系统专用消息（SysEx）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for System Exclusive: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

A GM reset, a reverb type or a sample upload is not about one note. CC cannot do it, Program Change cannot do it, so SysEx takes over.

## Prerequisites and learning goals

You only need to know that a MIDI message is made of a status byte and data bytes, and to find F0 and F7 in a hex view. You need not write a device driver or memorise every manufacturer manual. By the end you should be able to do four things: explain how SysEx differs from CC and Program Change; identify the manufacturer ID, data and checksum inside a message; decide whether a reset belongs before or after the first note; and confirm in an exported file that SysEx was not stripped. The timing margins and send counts below are starting points and examples, not fixed settings; check the manual for each device. Accept one premise too: a receiver may ignore the message, and a wrong one is usually ignored silently, so troubleshooting must read the message itself rather than wait for a change in sound.

## Protocol or message

The message starts with 0xF0 and ends with 0xF7, with a manufacturer ID and 7-bit data in between. The ID is one byte, or 00 plus two bytes. A receiver may ignore the message. Not every SysEx message has a checksum. Universal SysEx uses reserved identifiers such as 7E and 7F rather than a particular manufacturer. GM System On is F0 7E 7F 09 01 F7. The Roland GS reset is F0 41 10 42 12 40 00 7F 00 41 F7, where the final 41 is a checksum. In a file, SysEx is stored as an F0 event with a length.

## Settings and practice

Place reset messages before notes and allow the processing time required by the device manual. Parameter changes and bulk transfers have different timing needs; SysEx is not universally a once-per-song operation. Confirm the device ID. Check after export that SysEx was not stripped. Checksum rules differ between devices, so never copy one blindly.

## Executable steps

1. In a hex view, find an event that starts with F0 and ends with F7 and confirm it is SysEx rather than an ordinary channel message.
2. Open a known message and mark the manufacturer ID (one byte, or 00 plus two bytes) and the 7-bit data that follows.
3. Check whether the message has a checksum and verify the last byte with this device's manual algorithm rather than copying another.
4. Place the reset before the first note and allow processing time as a starting point.
5. Send a universal SysEx (7E or 7F identifier) and a manufacturer SysEx separately, and note whether the device responds.
6. On a multi-port setup, send the reset to each port in turn instead of assuming one send covered everything.
7. Reopen the exported file and check that SysEx events still carry a length and were not stripped by the sequencer.
8. Finally, listen to the first hit after the reset and note whether reverb and timbre returned to defaults, compared with before.

## What to listen for

After a reset, reverb and timbre return to defaults, so the next piano sounds drier or wetter depending on what came before.

## Common misunderstandings

SysEx is not audio. Not every device answers. A checksum is not encryption.

```audiolab
{"type": "instrument", "gm": "Timpani", "synth": "struck", "phrase": ["D2", "A2", "D3"], "label": "The first hit after a reset", "label_en": "The first hit after a reset", "hint": "听混响尾巴，想象 GS 复位把空间改回默认", "hint_en": "Hear the reverb tail and imagine a GS reset returning the space to default"}
```

## A concrete case

Use musicnet-000300 for the first comparison: two SysEx events open the file, GM System On followed immediately by a GS reset. Read both byte by byte in a hex view, confirm F0, the identifiers, the data and F7 are all present, and check the final byte of the GS reset as a checksum. Next, musicnet-000301, where the same GM and GS resets are followed by sixteen program changes; hear the first hit after the reset against the sixteenth change and judge whether the reset actually executed. Third, musicnet-000302, where the bass channel moves back and forth between 43 and 45 after the reset; move the reset after a note and hear whether the reverb tail differs. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Nothing changes after a reset | The device ignores that SysEx | Confirm the model and the manual's supported scope |
| The reset happens after a note | The message was placed too late | Move it before the first note and allow processing time |
| The checksum fails | Another device's algorithm was copied | Recompute the last byte from this device's manual |
| SysEx vanished after export | The sequencer does not record it by default | Check track settings and export again |
| Only one port was reset | A reset affects only the current port | Send to each port and listen back on each |
| The manufacturer ID is wrong | One-byte and 00-plus-two-byte forms were mixed | Check the ID length against the manual before sending |
| Several devices received the message | No target device ID was set | Set the target ID before sending |
| The checksum was read as encryption | Its role was misunderstood | Treat it as an integrity check under the specification |

## Exercises and acceptance criteria

Exercise one: extract the two SysEx events in musicnet-000300 and mark F0, manufacturer ID, data and F7. The acceptance criterion is identifying the final byte of the GS reset as a checksum.

Exercise two: run a before-and-after listening comparison on musicnet-000301. The acceptance criterion is saying whether the first hit became drier or wetter and linking it to the setting before the reset.

Exercise three: move the reset in musicnet-000302 to after a note and export again. The acceptance criterion is hearing the difference in the reverb tail and explaining why timing matters.

Exercise four: send the reset port by port in a multi-port project, then export and reopen. The acceptance criterion is confirming SysEx survived on every port, not just the current one.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:daw]], [[instrument:timpani]].
:::

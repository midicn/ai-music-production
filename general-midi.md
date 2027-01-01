---
id: general-midi
site: prod
cat: B1
title: General MIDI
title_en: General MIDI
summary: GM 规定了 128 个音色、16 个通道与第 10 通道的鼓组。
summary_en: GM fixes 128 programs, 16 channels and a drum kit on channel 10 so files travel between devices.
level: standard
tags: [MIDI, GM, 音色表, 兼容]
tags_en: [MIDI, GM, program map, compatibility]
alias: [通用 MIDI, GM, General MIDI, GM 标准]
links:
  - "[[glossary:midi-protocol]]"
  - "[[instrument:drum-kit]]"
  - "[[glossary:velocity]]"
instances:
  - oga-000297 | 以 GM 音色 32、25、28 开场，分给三个通道，第 10 通道打鼓
  - musicnet-000300 | 弦乐按 40 到 43 分配，钢琴用 0 号音色
  - groove-000007 | 只有第 10 通道，没有音色切换，完全依赖 GM 鼓映射
sources:
  - https://midi.org/general-midi-level-1
  - https://midi.org/general-midi
  - 通用 MIDI 一级规范对音色表与通道的约定——依据来自 MMA 公开规范。
  - GM 2 增加的音色库与控制器，对照通用 MIDI 规范整理。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能把一份 MIDI 文件导入音序器，看到 Program Change 消息与第 10 通道上的鼓音符。不需要先熟悉整张音色表，但至少要能区分音色号在文件里与列表里的两种写法。读完你应该能回答四个问题：GM 解决的是什么兼容问题；128 个音色与 16 个族怎么对应；为什么鼓固定在第 10 通道；为什么文字音色名不能代替实际消息。更重要的是，你要能在事件列表里核查 Program Change 的位置、通道与编号，并在目标播放器上验证鼓键映射。

## 问题

GM 是一份最小共同约定，让同一份文件在不同设备上大致可听。

没有约定，0 号音色在每台设备上可以是任何东西。GM 把 128 个音色、16 个通道与一套鼓固定下来，文件才有可交换性。库里有的文件用 32、25、28 号音色开场，有的把弦乐放在 40 到 43 号，离开这套约定，这些数字就失去共同含义。

## 协议或消息

GM 规定 128 个旋律音色，按 16 个族排列，每族 8 个。通道 10 固定为鼓组，键号 35 到 81 对应打击乐器。音符编号 0 到 127。GM System On 用 SysEx 复位。GM 2 增加音色库、更多的 CC 与包络控制。文件里的音色号是 0 到 127，人读的列表常写成 1 到 128。

这里有几条可核查的判据：Program Change 的状态字节是 0xCn，其中 n 是通道，后跟一个 0 到 127 的音色号；鼓音符应该落在第 10 通道，并使用 GM 1 约定的键号范围；GM System On 是 GM 1 规范的 SysEx 复位消息，用于把设备带回约定状态。GM 2 与 GS、XG 的扩展行为不在 GM 1 的保证范围内，核查时要分清你在测的是哪一层。音色号的两种写法只差 1，交换文件时必须说清用的是哪一种。

## 参数与做法

播放前确认设备处于 GM 模式。鼓固定在第 10 通道。不要依赖扩展音色。按声部选择对应的 GM 音色，不要把所有声部都改成钢琴。将所需 Program Change 写在对应通道首个音符之前，并注明软件使用 0–127 还是 1–128 编号；说明文件中的文字音色名不能代替实际消息。交付前在目标播放器回放，检查旋律音色和鼓键映射。

实操时，先在事件列表里逐个通道找 Program Change，确认它出现在该通道第一个音符之前；再核对鼓音符是否都在第 10 通道，键号是否落在约定的打击乐范围。若文件来自不同软件，先确认音色编号写法，再对照音色表分配声部。最后在目标播放器上完整回放，听旋律音色是否可辨、鼓是否落在正确的打击乐器上。

## 听什么

GM 钢琴在哪台设备上都认得出，但亮度与尾音不同；弦乐齐奏的厚度差异最大。同一份文件换音源，先听鼓与贝斯。鼓的键号在 GM 下含义固定，换音源也不改语义。

对照时先听鼓，因为鼓键映射是最稳定的共同点；再听贝斯与旋律音色，接受亮度与尾音的差异，不要要求两台设备完全一致。如果鼓的语义变了，说明接收端不在 GM 1 约定下，而不是你的耳朵出了问题。

## 常见误解

GM 规定兼容行为与音色名称，不规定具体采样或音质。这里的固定鼓映射以 GM 1 为边界；GM 2、GS、XG 的鼓组选择与扩展行为应另查相应规范。

还有一种误解是把音色名当成事实。文件里写“弦乐”只是给人看的说明，真正决定音源做什么的是 Program Change 里的编号；如果编号与名字不一致，回放时以编号为准，并回到事件列表核查。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","C5"],"label":"GM 弦乐的共同底线","label_en":"The common floor of GM strings","hint":"听齐奏的厚度，再想同一份文件在另一台设备上的差别","hint_en":"Hear the unison weight, then imagine the same file on another device"}
```

这个音源只提供 GM 弦乐的合成参照，不会切换设备，也不会发送 Program Change。它能说明共同底线在哪；真正的兼容性核查要在目标播放器上回放实际文件。

```image
{"src":"assets/images/prod-general-midi.svg","alt":"General MIDI 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for General MIDI: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一份 MIDI 文件，打开事件列表，逐通道找 Program Change 消息。
2. 确认每条 Program Change 出现在该通道首个音符之前，并读出音色编号。
3. 确认文件使用的音色编号写法是 0–127 还是 1–128，并在交付说明中写明。
4. 核查鼓音符是否都在第 10 通道，键号是否落在 GM 1 约定的打击乐范围。
5. 播放前让设备进入 GM 模式，必要时发送 GM System On 复位。
6. 在目标播放器完整回放，检查旋律音色可辨、鼓键映射正确。
7. 保存事件列表记录，作为交付时的核查依据。

## 具体案例

设想一份文件在 A 设备上正常，在 B 设备上鼓变成钢琴。可核查的做法是：在事件列表里看鼓音符的通道号是否仍是第 10 通道，再确认 B 设备是否处于 GM 模式；若通道正确而设备未复位，问题在接收端状态而不是文件。

第二个场景是弦乐听起来不对。做法是读出弦乐通道上的 Program Change 编号，按文件采用的编号写法对照 GM 音色表；库里的文件把弦乐放在 40 到 43 号，若你的文件编号落在别处，先核对写法再改编号。

第三个场景是同一份文件换音源后强弱语义变了。做法是分别只听鼓与贝斯，确认鼓键含义是否保留；若鼓仍然正确，变化来自音色本身，不是映射错误。

## 失败案例与排查

| 现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 鼓变成钢琴音色 | 鼓音符通道号 | 不在第 10 通道 | 改到通道 10 并回放确认 |
| 换设备后鼓键含义变了 | 接收端模式 | 不在 GM 1 约定下 | 发送 GM System On 或查设备规范 |
| 音色与文字说明不符 | Program Change 编号 | 写了名字没写消息 | 在首音前补上正确编号 |
| 音色整体差一位 | 编号写法 | 0–127 与 1–128 混用 | 统一写法并在说明中注明 |
| 弦乐厚度差别大 | 音源实现 | GM 不规定采样与音质 | 接受差异，只核查音色类别 |
| 扩展音色无法播放 | 规范层级 | 依赖 GM 2 或厂商扩展 | 改回 GM 1 音色或确认接收端支持 |
| 回放状态不对 | 设备初始化 | 未进入 GM 模式 | 先复位再回放 |

排查顺序建议固定为：通道、Program Change 编号、编号写法、设备模式、规范层级。先确认文件里的消息正确，再谈音质差异。

## 练习与验收标准

练习一：在一份文件里找出三个通道的 Program Change，写出通道号与编号。验收标准是你能在事件列表里定位 0xCn 消息，并说明它必须在首个音符之前。

练习二：核查鼓音符的通道与键号范围，并在一台 GM 设备上回放。验收标准是鼓音落在打击乐器上，且你能指出是哪条消息证明它走的是第 10 通道。

练习三：把一份文件的音色编号在 0–127 与 1–128 两种写法间转换，并回放对照。验收标准是你能在说明中写清所用写法，且转换后音色类别不变。

完成这三步后，你应该能用消息层面的判据判断 GM 兼容性，而不是凭设备外观或音色名。做不到时，回到排查表按顺序重来。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[instrument:drum-kit]]、[[glossary:velocity]]。
:::

::: en

```image
{"src":"assets/images/prod-general-midi-en.svg","alt":"General MIDI 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for General MIDI: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can import a MIDI file into a sequencer and see Program Change messages and drum notes on channel 10. You do not need the whole sound map first, but you should tell the two ways of writing program numbers apart. By the end you should answer four questions: what compatibility problem GM solves; how 128 programs map to 16 families; why drums are fixed on channel 10; and why a written instrument name cannot replace the actual message. More importantly, you should be able to check a Program Change's position, channel and number in an event list and verify drum mapping in the target player.

## The problem

General MIDI is a minimum agreement that lets one file sound roughly right on many devices.

Without it, program 0 can be anything on any device. GM fixes 128 sounds, 16 channels and one drum kit, which is what makes a file portable. One file in the library opens with programs 32, 25 and 28, while another places strings at 40 to 43. Without the agreement those numbers carry no common meaning.

## Protocol or message

GM defines 128 melodic programs in 16 families of eight. Channel 10 is always drums, with keys 35 to 81 mapped to percussion. Notes run from 0 to 127. GM System On resets the device over SysEx. GM 2 adds banks, more controllers and envelope control. Program numbers in files run 0 to 127, while printed lists often show 1 to 128.

Several checkable criteria follow. A Program Change has status byte 0xCn, where n is the channel, followed by one program number from 0 to 127. Drum notes should sit on channel 10 and use the GM 1 percussion key range. GM System On is the SysEx reset message defined by GM 1 that returns a device to the agreed state. GM 2, GS and XG extensions are outside what GM 1 guarantees, so identify which layer you are testing. The two ways of writing program numbers differ by one, and any exchange must state which is in use.

## Settings and practice

Confirm the device is in GM mode before playback. Keep drums on channel 10. Do not depend on extension sounds. Choose the GM program appropriate to each part instead of replacing every part with piano. Place Program Change messages before the first note on the relevant channel and state whether the software uses 0–127 or 1–128 numbering. A written instrument name does not replace the actual message. Verify melodic sounds and drum mappings in the receiving player.

In practice, find Program Changes channel by channel in the event list and confirm each sits before that channel's first note. Then check that drum notes are all on channel 10 with keys in the agreed range. If the file came from another program, settle the numbering convention before mapping parts to the sound table. Finally play the whole file in the target player and listen for recognisable melodic sounds and correctly mapped drums.

## What to listen for

A GM piano is recognisable everywhere, but brightness and tails differ. String ensembles vary most in weight. When changing sound sources, listen to drums and bass first.

Listen to drums first, since drum mapping is the most stable common point. Then check bass and melodic sounds, accepting differences in brightness and decay rather than demanding identical devices. If the meaning of a drum key changes, the receiver is not following GM 1; that is not an ear problem.

## Common misunderstandings

GM specifies compatible behavior and sound names, not a particular sample set or sound quality. The fixed drum-map discussion here concerns GM 1; consult the relevant specification for GM 2, GS or XG kit-selection behavior.

A related mistake is treating an instrument name as fact. A word such as strings in a file is a note for humans; what makes the source play a sound is the number in the Program Change. When the name and number disagree, playback follows the number, and the event list is where you check.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C4", "E4", "G4", "C5"], "label": "The common floor of GM strings", "label_en": "The common floor of GM strings", "hint": "听齐奏的厚度，再想同一份文件在另一台设备上的差别", "hint_en": "Hear the unison weight, then imagine the same file on another device"}
```

This source only plays a synthesised GM string reference. It will not switch devices or send a Program Change. It shows where the common floor is; a real compatibility check needs the actual file played in the target device.

## Actionable steps

1. Pin one MIDI file, open the event list and find Program Changes channel by channel.
2. Confirm each Program Change sits before that channel's first note and read its program number.
3. Establish whether the file uses 0–127 or 1–128 numbering, and state it in the delivery note.
4. Check that drum notes are on channel 10 with keys in the GM 1 percussion range.
5. Put the device into GM mode before playback, sending GM System On if a reset is needed.
6. Play the whole file in the target player and check for recognisable melodic sounds and correct drum mapping.
7. Keep an event-list record as delivery evidence.

## A concrete case

Take a file that plays correctly on device A but turns drums into piano on device B. A checkable approach: look in the event list to see whether the drum notes still sit on channel 10, then confirm device B is in GM mode. If the channel is right and the device was not reset, the problem is receiver state rather than the file.

A second case is strings that sound wrong. Read the Program Change on the string channel and compare its number with the GM sound table under the file's numbering convention. The library file places strings at 40 to 43; if yours sits elsewhere, settle the convention before changing the number.

A third case is a file whose dynamics feel different after a sound-source change. Listen to drums and bass separately and see whether drum key meaning survived. If drums are still correct, the change came from the sounds themselves rather than from mapping.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Drums sound like piano | Drum note channel | Not on channel 10 | Move to channel 10 and confirm in playback |
| Drum key meaning changes across devices | Receiver mode | Not under GM 1 | Send GM System On or check the device specification |
| Sound disagrees with its written name | Program Change number | Name written but no message | Add the correct number before the first note |
| All programs off by one | Numbering convention | 0–127 mixed with 1–128 | Unify the convention and state it in the note |
| String weight varies widely | Sound-source implementation | GM sets no sample set or sound quality | Accept the difference and check only the sound family |
| Extension sound will not play | Specification layer | Depends on GM 2 or vendor extension | Return to a GM 1 sound or confirm receiver support |
| Playback state is wrong | Device initialisation | GM mode not entered | Reset first, then play |

Keep the checking order fixed: channel, Program Change number, numbering convention, device mode, specification layer. Confirm the file's messages first, then discuss sound quality.

## Exercises and acceptance

Exercise one: find Program Changes on three channels of one file and write down each channel and number. You pass when you can locate a 0xCn message in the event list and explain why it must precede the first note.

Exercise two: check the drum note channel and key range and play the file on a GM device. You pass when drums reach a percussion sound and you can point to the message proving channel 10.

Exercise three: convert a file's program numbers between 0–127 and 1–128 and compare playback. You pass when you can state the convention in the delivery note and the sound family stays the same after conversion.

After these three, you should judge GM compatibility by messages rather than by device appearance or sound names. If you cannot, go back to the check table in order.

## Related entries

See also: [[glossary:midi-protocol]], [[instrument:drum-kit]], [[glossary:velocity]].
:::

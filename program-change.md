---
id: program-change
site: prod
cat: B1
title: 音色切换消息
title_en: Program Change
summary: 音色切换消息只改通道上的音色，不改音符，也不改轨道。
summary_en: Program Change swaps the timbre on one channel without touching notes, tracks or sounding voices.
level: standard
tags: [MIDI, 音色, 通道, GM]
tags_en: [MIDI, program, channel, GM]
alias: [音色切换, 换音色, Program Change, 程序切换]
links:
  - "[[glossary:midi-protocol]]"
  - "[[instrument:violin]]"
  - "[[period:classical]]"
instances:
  - musicnet-000302 | 以 1 起算的第 4 通道在程序值 43 与 45 间切换，可在事件列表核对 | Human-numbered channel 4 switches between program values 43 and 45, visible in the event list
  - oga-000297 | 单轨文件含 6 次程序消息，旋律通道和鼓通道共存 | A single-track file containing six program messages with melodic and drum channels
  - oga-000077 | 32 轨共享 MIDI 通道，含 31 次程序消息；轨道与通道并非一一对应 | 32 tracks share MIDI channels and contain 31 program messages; tracks and channels are not one-to-one
sources:
  - "https://midi.org/summary-of-midi-1-0-messages"
  - MIDI 1.0 规范对 Program Change 与音色库选择的定义，对照 MMA 公开规范整理。
  - GM 音色表与 0 起算的编号约定（通用 MIDI 规范）。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
换音色是一条短消息，不是换轨。

## 问题

一段音乐中途要换乐器，复制轨道最省事，却让通道与音符翻倍。用 Program Change 可以在同一条通道上换，但发错时机就会切在音上。

核查一次切换有三个位点：消息落在哪个通道、程序值是否正确、发送时刻是否在乐句之前。三者有一个出错，听感上就是音色不对、切在音上，或者换完没声音。复制轨道之所以省事，是因为它把这三点都交给轨道属性处理，代价是通道数量翻倍。

## 协议或消息

状态字节 0xCn，后跟一个 0 到 127 的音色号。人读的 GM 列表从 1 起算，文件里从 0 起算，40 号对应小提琴。需要音色库时先发 CC0 与 CC32 选库，再发音色号。第 10 通道在 GM 下固定为鼓，音色号对它无效。消息只改通道，不改轨道，也不改已经发出的音符。

0 起算与 1 起算的差值是这类消息最常见的错误来源：写在文档里的第 41 号乐器，在文件里是程序值 40。音色库选择用两个控制器分工，CC0 选高半部分、CC32 选低半部分，两者合起来指向一个库，再配合程序值定位库内音色。第 10 通道例外，GM 规定它承载鼓组，程序值不改变鼓映射。还要注意消息的作用域：它改变的是通道后续触发的音色，已经发声的音符不会因此变声。

## 参数与做法

把选库和音色消息放在乐句之前，给设备按说明书留出载入时间。先释放音符与延音踏板，再检查换音色是否截断尾音、重置效果或丢失控制器状态。不要假定重复发送同一程序值永远无副作用；有的设备会重新载入音色。多轨共用通道时，一次切换会影响这些轨后续触发的音符。

时机是最关键的参数。把消息放在乐句之前，留出设备载入时间；若正好落在音符延续期间，不同设备的处理不同，有的让尾音继续，有的直接切掉。控制器状态也要复核，切换后弯音范围、调制量等值是否保留，取决于设备实现。多轨共用通道的情况尤其要留意，一次切换影响的是所有共用这条通道的轨道后续音符，而不是只影响写消息的那一条。

```image
{"src":"assets/images/prod-program-change.svg","alt":"音色切换消息的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Program Change: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 在事件列表里找到一次程序切换，记下通道号与程序值。
2. 把文件中的程序值加一，核对它对应 GM 列表里的哪件乐器。
3. 检查消息是否落在乐句之前，若落在音符中间，标记需要复核。
4. 切换前先释放音符与延音踏板，再听尾音是否被截断。
5. 需要音色库时，确认 CC0 与 CC32 先于程序值发出。
6. 检查第 10 通道上的程序消息，确认它没有改变鼓映射。
7. 重复发送同一个程序值，听设备是否重新载入音色或重置控制器。
8. 在多轨共用通道的工程里改一次程序值，确认受影响的轨道范围。

## 听什么

同一段旋律用钢琴与弦乐，音头与延音完全不同。低音从 43 换到 45，断奏感立刻出现。

听切换时先固定音量，重点听音头形状与衰减：钢琴的音头硬、衰减快，弦乐的音头软、能持续。切换若发生在音符中间，听尾音是被保留还是被切断，这决定消息该往前移多少。控制器状态的差别也要听：切换后弯音或调制量若被重置，同样的演奏动作会得到不同结果。鼓通道要确认程序值无效，鼓组声音不应改变。

## 常见误解

切换音色不会改已发出的音符。GM 编号与厂商编号不是一套。程序切换也不是轨道属性。

把程序值当成轨道属性会导致排查方向错误：在事件列表里看不到程序消息时，应先确认它是否被写进了另一条轨，或是否由共用通道上的其他轨发出。另一个误区是以为切换会立刻改变正在响的音符，实际上它只影响后续触发。重复发送同一个程序值也不是永远无副作用，有的设备会重新载入音色并重置效果。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G4","B4","D5","G5"],"label":"乐器音色参照","label_en":"Instrument timbre reference","hint":"这里的固定乐句用于熟悉音色，没有在曲中发送 Program Change。实际切换要检查通道、程序值与载入时机。","hint_en":"This fixed phrase illustrates timbre without an in-song Program Change. Check channel, program value and loading time for an actual switch."}
```

## 常见故障定位

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 换出来的乐器不是想要的 | 把 1 起算编号直接写进文件 | 把人读编号减一后再写程序值 |
| 切换发生在音符中间且尾音被切 | 消息时机太晚或设备立即换音色 | 把消息前移到乐句之前，留出载入时间 |
| 切完没声音 | 音色库没有先选对 | 确认 CC0 与 CC32 先于程序值发出 |
| 第 10 通道的音色没变化 | GM 规定该通道固定为鼓 | 核对鼓映射，不要用程序值去改鼓组 |
| 切换后弯音或调制量变了 | 设备重置了控制器状态 | 在切换后重新发送必要的控制器消息 |
| 多轨中只有部分轨换了音色 | 轨道与通道不是一一对应 | 检查哪些轨共用该通道，确认影响范围 |
| 重复发送同一程序值引起重启 | 设备重新载入音色 | 避免无意义的重复发送，必要时合并 |

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[instrument:violin]]、[[period:classical]]。
:::

::: en
Changing an instrument is one short message, not a new track.

```image
{"src":"assets/images/prod-program-change-en.svg","alt":"音色切换消息的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Program Change: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

When a piece needs another sound halfway, copying the track is easy but doubles channels and notes. Program Change can switch within one channel, though a badly timed message cuts a sounding note.

Three points check a switch: which channel it lands on, whether the program value is correct, and whether the moment precedes the phrase. Fail any one and the ear hears a wrong instrument, a cut on a sounding note, or no sound at all. Copying a track is convenient because it hands all three to track properties, at the cost of doubled channels.

## Protocol or message

The status byte is 0xCn, followed by a program number from 0 to 127. The GM list people read starts at 1, while files start at 0, so 40 is Violin. To select a bank, send CC0 and CC32 first, then the program. Channel 10 is fixed to drums under GM and ignores the program number. The message changes a channel, not a track, and not notes already sounding.

The difference between zero- and one-based numbering is the most common source of error: an instrument written as number 41 in a document is program value 40 in a file. Bank selection splits across two controllers, CC0 for the high part and CC32 for the low part, which together point to a bank that the program value then locates within. Channel 10 is the exception: GM reserves it for drums and program values do not change the kit. Also note the scope: the message changes the timbre used for later notes on the channel; notes already sounding do not change.

## Settings and practice

Send bank and program selection before the phrase and allow the loading time specified by the device. Release notes and sustain, then check whether the change cuts tails, resets effects or loses controller state. Repeating a program value is not universally harmless: some instruments reload the patch. Tracks sharing a channel also share its subsequent program selection.

Timing is the key parameter. Put the message before the phrase with time for the device to load; if it lands during a sustained note, devices differ, some keeping the tail and others cutting it. Controller state also needs a check, since bend range and modulation depth may or may not survive a switch depending on the instrument. Shared channels matter especially: one switch affects the later notes of every track using that channel, not only the track that carries the message.

## Walkthrough

1. Find a program change in the event list and note its channel and program value.
2. Add one to the file value and check which GM instrument it names.
3. Check whether the message precedes the phrase; mark it for review if it falls inside a note.
4. Release notes and sustain before the switch, then listen for a cut tail.
5. If a bank is needed, confirm CC0 and CC32 are sent before the program value.
6. Check program messages on channel 10 and confirm they do not change the drum kit.
7. Repeat the same program value and hear whether the instrument reloads or resets controllers.
8. In a project with shared channels, change one program value and confirm which tracks are affected.

## What to listen for

The same melody on piano and strings differs in attack and decay. A bass moving from 43 to 45 gains an audible pluck.

Fix the level first and listen to attack shape and decay: a piano has a hard attack and fast decay, while strings attack softly and sustain. If a switch falls inside a note, hear whether the tail is kept or cut, which decides how far earlier the message should go. Controller differences matter too: if bend or modulation is reset after a switch, the same gesture gives a different result. On the drum channel, confirm program values have no effect and the kit stays the same.

## Common misunderstandings

A switch does not retune sounding notes. GM numbers are not vendor numbers. Program Change is not a track property.

Treating a program value as a track property sends troubleshooting in the wrong direction: when no program message appears in the event list, first check whether it was written on another track or emitted by a track sharing the channel. Another mistake is assuming a switch changes notes already sounding, when it only affects later ones. Repeating the same program value is not always harmless either, since some instruments reload the patch and reset effects.

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G4","B4","D5","G5"],"label":"Instrument timbre reference","label_en":"Instrument timbre reference","hint":"This fixed phrase illustrates timbre without an in-song Program Change. Check channel, program value and loading time for an actual switch.","hint_en":"This fixed phrase illustrates timbre without an in-song Program Change. Check channel, program value and loading time for an actual switch."}
```

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The wrong instrument appears | A one-based number was written directly into the file | Subtract one to get the program value |
| A switch inside a note cuts the tail | The message is too late or the device switches immediately | Move it before the phrase and allow loading time |
| No sound after the switch | The bank was not selected first | Confirm CC0 and CC32 precede the program value |
| Channel 10 keeps the same sound | GM fixes it to drums | Check the kit mapping rather than using program values |
| Bend or modulation changes after a switch | The device reset controller state | Re-send necessary controllers after the switch |
| Only some tracks change | Tracks and channels are not one-to-one | Find which tracks share the channel and confirm the scope |
| Repeating a value restarts the patch | The instrument reloads the sound | Avoid meaningless repeats and merge them where possible |

## Exercises and acceptance criteria

Exercise one: find the switch between program values 43 and 45 in musicnet-000302. The acceptance criterion is naming the GM instruments and explaining why the file value is one less.

Exercise two: check melodic and drum program messages in oga-000297. The acceptance criterion is explaining why channel 10 is unaffected by program values.

Exercise three: move a switch from inside a note to before the phrase. The acceptance criterion is hearing that the tail is no longer cut and saying that loading time comes from the device manual rather than a guess.

Exercise four: change a shared-channel program value in oga-000077. The acceptance criterion is listing the affected tracks and explaining why the track name does not decide the timbre.

### Related entries

See also: [[glossary:midi-protocol]], [[instrument:violin]], [[period:classical]].
:::

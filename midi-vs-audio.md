---
id: midi-vs-audio
site: prod
cat: B1
title: MIDI 与音频的区别
title_en: MIDI versus Audio
summary: MIDI 记动作，音频记波形，两者能改的地方完全不同。
summary_en: MIDI stores actions and audio stores waveforms, so what can still be changed afterwards differs completely.
level: standard
tags: [MIDI, 音频, 录音, 工作流]
tags_en: [MIDI, audio, recording, workflow]
alias: [MIDI 与音频, MIDI 和音频的区别, MIDI vs audio, 音频与 MIDI]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:sampler]]"
  - "[[instrument:piano]]"
instances:
  - musicnet-000300 | 390 秒的五重奏只有 75 KB，换音源就能重新配器
  - groove-000007 | 28 秒鼓组不到 2 KB，击打位置与力度都在，声音不在
  - oga-000012 | 两个力度值、规整网格，听得出这是一串指令而不是录音
sources:
  - MIDI 1.0 的传输速率与消息长度；MMA 公开规范是主要依据。
  - 数字音频采样率与量化的定义——依据来自数字音频教材。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
录下来的音频是一段波形，改一个音就要重录或切开。MIDI 记的是动作，改音高、改速度、换乐器都只是改数字。两者在同一个工程里并存，职责却完全不同。

## 读者前提与学习目标：是什么与为什么

读者需要知道声音可以被采集成一串振幅数值，也知道 MIDI 文件里存的是事件而不是波形，见过音序器里的音频轨与 MIDI 轨即可。这里的「是什么」是两条记录方式的分工：音频记波形，MIDI 记动作；「为什么」要单独学，因为在错的那条轨上找问题最费时间——音频轨里改不动的音准，在 MIDI 轨只是一条弯音，而 MIDI 轨做不出的真实房间，只有音频轨才有。读完应能回答：两者是什么、为什么职责不同、怎么听出来区别、哪里容易错。四问答完，才知道该录哪一种。

## 问题

分不清这两件事，就会在错的轨道上找问题。音频轨里改不动的音准，换到 MIDI 轨只是一条弯音；MIDI 轨里做不出的真实房间，换到音频轨才有。工程里两种轨常常同时存在，职责要分开。具体到工作流：想要保留演奏细节又想随时换音色，就必须先录 MIDI 再渲染；想要真实话筒声、房间与噪声，只能录音频。若在 MIDI 轨上追求房间感，或者在音频轨上逐音改音高，都会事倍功半。把「可改什么」列成清单，比凭感觉选轨更有效。

## 协议或消息

音频按采样率把振幅存成一串数值，44.1 kHz 就是每秒四万四千一百个采样，每个采样再按位深取整。MIDI 每秒最多传 3125 个字节，一条音符三个字节。音频的长度由采样数决定，MIDI 的长度由速度与拍数决定。音频的音高已经固化在波形里，MIDI 的音高只是一个键号。把判据落到可核对的差异上：音频的数据量随采样率、位深与时长增长，MIDI 的数据量随事件数量增长，两者不在同一量纲；音频变速会改变音高或留下拉伸痕迹，MIDI 改速度只改变事件之间的时间；音频的重复段每次都有细小声差，MIDI 的重复段逐字相同。MIDI 文件里也没有插件状态、话筒摆位与房间信息，这些只存在于音频或工程设置里。

## 参数与做法

要保留演奏细节又想要音色自由，就录 MIDI 再渲染成音频。要有真实话筒声、房间与噪声，只能录音频。两者对齐时用同一个起点，并补偿渲染延迟。混音阶段 MIDI 轨最后都要变成音频，或由 DAW 实时合成。做法上可以先判断哪些东西不可再生：真人演奏的微差、房间、噪声与话筒特性不可再生，就录音频；音高、时值、力度、控制器这些可写的参数，录 MIDI。两者同时存在时，用同一个起点对齐，再把渲染造成的延迟补偿掉。到混音阶段，MIDI 要么渲染成音频，要么由 DAW 实时合成，最终进入总线的仍是声音。

## 听什么

音频变速会变调，或留下拉伸的痕迹；MIDI 变速音色不变。同一段旋律改音色，MIDI 一瞬间换完，音频只能重录。音频的重复段每次都有细小声差，MIDI 的重复段逐字相同。听辨时先做变速：同一段素材加速一成，音频要么音高上移，要么出现拉伸痕迹，MIDI 则保持原音色。再做换音色：同一段旋律换成另一种乐器，MIDI 立刻完成，音频需要重录或找素材。最后听重复：把同一小节复制两遍，音频两遍之间有细微差异，MIDI 两遍完全一致。这些差异不需要仪器，耳朵就能判定。

## 常见误解

MIDI 不是压缩音频。MIDI 轨也能发声，但声音来自音源。音频也能改音高，只是代价不同。两种轨可以进同一条总线。还有一种误解是以为 MIDI 文件小就等于音质差：文件大小描述的是记录方式，不是声音质量，同一份 MIDI 在不同音源上差别很大。也不要以为音频轨不能做编辑，它能做很多处理，只是音高与时间的修改会留下痕迹。把「可改什么」想清楚，比争论哪种更好更重要。

```audiolab
{"type":"instrument","gm":"Electric Guitar (clean)","synth":"plucked","phrase":["E3","G3","A3","B3"],"label":"同一份文件，换一种乐器","label_en":"One file, another instrument","hint":"声音可以被替换，写下的动作不能","hint_en":"The sound can be replaced; the actions written down cannot"}
```

```image
{"src":"assets/images/prod-midi-vs-audio.svg","alt":"MIDI 与音频的区别的流程与核对点示意：按正文整理出 4 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI versus Audio: 4 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

先列出素材里哪些元素不可再生：真人微差、房间、噪声、话筒特性，只要有一项关键，就选音频。再列出哪些元素日后可能改：音高、时值、力度、乐器，只要有一项需要灵活，就录 MIDI。然后按决定录音，录 MIDI 时确认音源与监听链路，录音频时确认话筒与房间。两者都要用时，用同一个起点对齐，并记下渲染延迟以便补偿。混音前把 MIDI 渲染成音频或确认 DAW 实时合成正常。最后做一次换乐器与变速的试听，确认自己选的记录方式确实支持这些改动。

## 具体案例

库里的 musicnet-000300 是 390 秒的五重奏，只有 75 KB，换音源就能重新配器，说明动作数据可以很小。groove-000007 是 28 秒鼓组，不到 2 KB，击打位置与力度都在，声音却不在，适合讲「记录不等于声音」。oga-000012 只有两个力度值、规整网格，听得出这是一串指令而不是录音，说明 MIDI 的重复段逐字相同。听这些例子时对照文件大小与可改之处，具体数值以实际解析为准，这里只示范观察方式。

## 失败案例与排查

按需求回查，先确认该录什么，再谈怎么处理。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| MIDI 听起来没有房间感 | 文件里没有房间信息 | 记录方式是否选错 | 改录音频或加混响 |
| 音频改音高留下痕迹 | 音高固化在波形里 | 是否用了拉伸处理 | 回源头重录或换素材 |
| 两种素材对不齐 | 起点不同或渲染延迟未补 | 起点与延迟记录 | 统一起点并补偿 |
| 重复段完全一样显得假 | MIDI 逐字相同 | 是否需要人为微差 | 加轻微时间或力度变化 |
| MIDI 文件换音源后大变样 | 音色不在文件里 | 是否依赖插件状态 | 附音频参考或固定音源 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从选择开始：给三个场景，独唱带房间、需要反复改音高的旋律、要换鼓组的节奏，分别判断该录 MIDI 还是音频，并写出不可再生元素。第二步是听辨：把同一段旋律的 MIDI 与音频版本加速一成，说出哪一个变调、哪一个不变。验收标准写具体：能说明 44.1 kHz 与 3125 字节每秒描述的不是同一件事，能解释 MIDI 重复段为何逐字相同，能说出混音阶段 MIDI 最终要变成音频。哪里容易错，就错在把 MIDI 当压缩音频、把文件小当音质差、把两种轨当成互斥；这三点说清，本条即达标。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:sampler]]、[[instrument:piano]]。
:::

::: en
Recorded audio is a waveform, so changing one note means re-recording or cutting it apart. MIDI stores actions, and pitch, tempo or instrument changes are only edits to numbers. Both live in one session yet do completely different jobs.

```image
{"src":"assets/images/prod-midi-vs-audio-en.svg","alt":"MIDI 与音频的区别的流程与核对点示意：按正文整理出 4 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI versus Audio: 4 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers should know sound can be sampled into a series of amplitude values and that a MIDI file holds events rather than a waveform; an audio track and a MIDI track in a sequencer are enough familiarity. The "what" is the division of labour: audio records waveforms, MIDI records actions. The "why" matters because hunting for a problem on the wrong track wastes the most time — intonation audio cannot fix is one pitch bend away on a MIDI track, while a real room cannot be produced by MIDI at all. By the end you should answer: what each is, why their roles differ, how to hear the difference, and where mistakes hide. All four tell you which one to record.

## The problem

Confusing the two sends you to the wrong track. Intonation that audio cannot fix is one pitch bend away on a MIDI track, while a real room cannot be produced by MIDI at all. Sessions hold both. Concretely: to keep performance detail with free timbre you must record MIDI and render it; for a real microphone, room and noise you must record audio. Chasing room feel on a MIDI track or editing pitch note by note in audio both cost far more than necessary. Listing "what can still be changed" is more effective than guessing which track to use.

## Protocol or message

Audio stores amplitude at the sample rate, so 44.1 kHz means 44,100 samples per second, each rounded to a bit depth. MIDI carries at most 3,125 bytes per second, and a note message takes three bytes. Audio length comes from the sample count; MIDI length from tempo and bars. Audio pitch is fixed in the waveform, while a MIDI pitch is only a key number. On checkable differences: audio data grows with sample rate, bit depth and duration, while MIDI data grows with event count — different units altogether. Audio sped up shifts pitch or shows stretch artefacts; changing MIDI tempo only changes the timing between events. Repeated audio phrases differ slightly, while repeated MIDI phrases are identical. A MIDI file also holds no plug-in state, microphone placement or room information — those exist only in audio or session settings.

## Settings and practice

Record MIDI and render it for performance detail with free timbre. Record audio for a real microphone, room and noise. Align both from one start point and compensate for render delay. By the mix, MIDI becomes audio or is synthesised by the DAW. Decide first what cannot be recreated: human nuance, room, noise and microphone character — if any matters, record audio. Decide next what may change later: pitch, timing, velocity, instrument — if any needs flexibility, record MIDI. When both are used, align from one start point and note the render delay for compensation. At mix time, render MIDI or let the DAW synthesise it; what reaches the bus is sound either way.

## What to listen for

Audio stretched in tempo shifts pitch or leaves artefacts; MIDI changes tempo without touching timbre. Swapping a melody's sound takes an instant in MIDI and a new take in audio. Repeated audio phrases differ slightly, while repeated MIDI phrases are identical. Speed a passage up by a tenth: audio either rises in pitch or shows stretch marks, while MIDI keeps its timbre. Then swap instruments on the same melody: MIDI changes instantly, audio needs a new take or a new source. Finally listen to repetition: copy one bar twice, audio differs subtly between copies, MIDI matches exactly. All three need no instruments — the ear decides.

## Common misunderstandings

MIDI is not compressed audio. A MIDI track makes sound, but the sound comes from a source. Audio pitch can be edited, at a different cost. Both kinds of track feed one bus. Another mistake is equating a small MIDI file with poor sound: file size describes the recording method, not audio quality, and the same MIDI sounds vastly different on different sources. Nor does an audio track forbid editing — it allows many processes, though pitch and time changes leave traces. Thinking about "what can be changed" matters more than arguing which format is better.

```audiolab
{"type": "instrument", "gm": "Electric Guitar (clean)", "synth": "plucked", "phrase": ["E3", "G3", "A3", "B3"], "label": "One file, another instrument", "label_en": "One file, another instrument", "hint": "声音可以被替换，写下的动作不能", "hint_en": "The sound can be replaced; the actions written down cannot"}
```

## Executable steps

List which elements cannot be recreated: human nuance, room, noise, microphone character — if any is essential, choose audio. List which elements may change later: pitch, timing, velocity, instrument — if any needs freedom, record MIDI. Record accordingly, checking source and monitoring for MIDI, microphone and room for audio. If both are used, align from one start point and record the render delay for compensation. Before mixing, render MIDI or confirm DAW synthesis works. Finally do a swap-and-speed listening test to confirm your chosen format supports the changes you expected.

## A concrete case

In the library, musicnet-000300 is a 390-second quintet of only 75 KB, and changing the source re-orchestrates it — action data can be tiny. groove-000007 is a 28-second drum kit under 2 KB with hit placement and velocity present but no sound — a clear case of "record is not sound". oga-000012 has only two velocity values and a regular grid, audible as a string of instructions rather than a recording, showing that repeated MIDI phrases are identical. Compare file size against what can be changed. Verify figures by parsing; these entries only model the approach.

## Failure cases and checks

Work back by need: decide what to record before discussing treatment.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| MIDI has no room feel | No room information in the file | Was the format right | Record audio or add reverb |
| Audio pitch edit leaves marks | Pitch fixed in the waveform | Was stretch processing used | Re-record or change source |
| Two formats will not align | Different start point or missed delay | Start point and delay record | Align starts and compensate |
| Repeats sound unnaturally exact | MIDI is byte-identical | Is human variation needed | Add slight timing or velocity variation |
| MIDI changes wildly on another source | Timbre is not in the file | Does it depend on plug-in state | Attach audio reference or fix the source |

## Exercises and acceptance: how to hear it and where it goes wrong

Start with selection: for three scenarios — a sung vocal with room, a melody whose pitch will change repeatedly, a rhythm needing a new drum kit — decide MIDI or audio and list the non-recreatable elements. Next, listening: speed up MIDI and audio versions of one melody by a tenth and say which shifts pitch and which does not. Acceptance is concrete: you can explain that 44.1 kHz and 3,125 bytes per second describe different things, why repeated MIDI phrases are identical, and why MIDI must become audio by mix time. The places to go wrong are treating MIDI as compressed audio, small files as poor sound, and the two tracks as mutually exclusive. Get those three right and this entry is learned.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:sampler]], [[instrument:piano]].
:::

---
id: midi-file-format
site: prod
cat: B1
title: MIDI 文件格式
title_en: MIDI File Format
summary: SMF 用 MThd 与 MTrk 组织事件，0 与 1 两种格式各有用途。
summary_en: SMF stores events in MThd and MTrk chunks, and formats 0 and 1 serve different jobs.
level: core
tags: [MIDI, SMF, 文件, 轨道]
tags_en: [MIDI, SMF, file, track]
alias: [MIDI 文件, SMF, 标准 MIDI 文件, Standard MIDI File]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:sample-rate]]"
  - "[[glossary:daw]]"
instances:
  - oga-000297 | format 0，单条 MTrk 装着 5 个通道、1081 个音符
  - musicnet-000300 | format 1，18 条 MTrk，速度表里有多次变速
  - oga-000077 | format 1，32 条 MTrk，却只用 16 个通道
sources:
  - https://mido.github.io/mido/files/midi.html
  - https://midi.org/standard-midi-files
  - SMF 1.0 规范对 MThd 与 MTrk 的结构定义（MMA 公开规范）。
  - format 0、1、2 与 division 的用法，参考音序器文档。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
文件格式决定事件怎样排队，也决定拆轨与变速是否方便。同样一段演奏，存成一条轨还是多条轨，编辑体验完全不同；文件打不开、速度不对、轨道挤在一起，往往要从文件头找原因。

## 读者前提与学习目标：是什么与为什么

读者需要先知道一条 MIDI 消息是状态字节加数据字节，理解通道与事件的区别，见过音序器的轨道界面即可，不必会写解析器。这里的「是什么」指 SMF 这套容器：它用 MThd 写全局信息，用 MTrk 装事件，format 0 与 format 1 决定轨道怎样组织。「为什么」要单独学，因为同一段音乐在不同软件里被拆得七零八落时，问题多半出在格式选择而不是音源；导出前花一分钟确认格式，比事后逐轨对照省时得多。读完应能回答：文件是什么、为什么格式会影响编辑、怎么听出来两种格式回放一致、哪里容易错。四问都答得出，才算会使用而不是只会双击打开。

## 问题

同一段演奏，存成一条轨还是多条轨，编辑体验完全不同。拿到的文件打不开、速度不对、轨道全挤在一起，往往要从文件头找原因。格式选错带来的副作用很具体：只支持单轨的设备读到 format 1 可能拒绝打开；需要分轨编辑的工程拿到 format 0，只能先按通道拆开；division 解释错了，整首曲子的速度会成倍偏差。还有一种更隐蔽的情况是轨道数与通道数被混为一谈，于是有人以为 32 条轨就是 32 个声部，实际通道只有 16 个。把文件头读懂，这些现象就不再神秘。

## 协议或消息

文件以 MThd 开头，头长 6 字节，记录 format、ntrks 与 division，整个头共 14 字节。format 0 只有一条 MTrk；format 1 有多条同步的 MTrk，通常第一条放速度与拍号；format 2 是彼此独立的片段，很少见。每条 MTrk 里是 delta time 加事件，delta 用可变长度编码。division 表示每四分音符的 tick 数，也可以写成 SMPTE。Meta 事件以 0xFF 开头，0x51 是速度，0x58 是拍号，0x2F 是结束。把判据再压实一点：format 字段写在 MThd 的数据区开头，ntrks 紧随其后，division 决定 tick 与时间的换算；若 division 是每四分音符 tick 数，速度事件 0x51 给出的微秒值才能换算出实际播放速度；若写成 SMPTE，则按帧率与每帧 tick 解释。结束标记 0x2F 只结束当前轨，不是整首曲子的停止。多个 MTrk 共用同一条时间线，因此 split 之后各轨仍对齐。

## 参数与做法

先确认接收软件支持的格式，再选择导出：format 1 便于保留同步分轨；只支持单轨文件的设备可能要求 format 0。合并成 format 0 不等于改成单通道。交接时复核速度图、拍号、通道与音色切换；MIDI 文件通常不包含插件、音频录音或完整 DAW 工程设置，重要音色另附音频参考。做法上可以固定成一张清单：先看 format 与 ntrks，再看 division 的单位，然后确认第一条轨里有没有速度与拍号，最后抽查每条轨的结束标记是否齐全。需要交付给不明设备时，同时给一份 format 0 兜底。音色依赖插件时，MIDI 文件带不走插件状态，附上音频参考比口头描述可靠。

## 听什么

两种格式回放应当一致。若不一致，多半是速度轨或通道分配出了问题。拆轨后逐轨听，确认力度与踏板还在原来的位置。听辨时先用同一种音源分别加载 format 0 与 format 1 版本，比较起始点、速度与各声部进入的先后；如果 format 1 版本明显更快或更慢，先查 division 与速度事件，而不是急着改音符。逐轨检查时，踏板曲线最容易丢：把 pedal 关掉再打开一遍，听听尾音有没有变短。通道分配错位则表现为某个声部突然换了乐器，回到状态字节的低四位核对更快。

## 常见误解

轨道数不等于通道数。format 1 的所有轨共用一条时间线。扩展名相同不代表都是 GM。还有一种误解是以为 format 2 等于 format 1 的多轨版本：实际上 format 2 存的是彼此独立的片段，不能当作同步多轨使用。也不要以为 MThd 的 14 字节里藏着全部音乐，它只描述容器；真正的音符在 MTrk 里。把 MIDI 文件扩展名当成音色保证同样危险，同一份文件换音源后声音完全不同，GM 只是常见的约定而非文件自带属性。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","D4","E4","G4","C5"],"label":"一条轨与多条轨","label_en":"One track or many","hint":"两种存法听感相同，差别在文件里的事件怎样排队","hint_en":"Both storage ways sound alike, the difference is how events queue inside the file"}
```

```image
{"src":"assets/images/prod-midi-file-format.svg","alt":"MIDI 文件格式的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI File Format: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

拿到一个文件，先看 MThd：读出 format 与 ntrks，判断它是单轨还是多轨同步。再确认 division 的单位，是每四分音符 tick 数还是 SMPTE，这决定后面所有时间换算。然后检查第一条 MTrk 是否含有速度 0x51 与拍号 0x58，缺速度时软件会用自己的默认值，回放自然不同。接着逐条 MTrk 检查是否以 0x2F 结束，并抽查 delta time 的累加是否 monotone。最后用同一音源回放，与原始版本对照速度与声部进入顺序。每一步都写下一个可核查的结论，例如「format 1，18 条轨，速度事件齐全」，而不是「看起来正常」。

## 具体案例

库里的 oga-000297 是 format 0，单条 MTrk 装着 5 个通道与 1081 个音符，适合观察「一条轨里如何靠通道位区分声部」。musicnet-000300 是 format 1，有 18 条 MTrk，速度表里有多次变速，可以检验速度事件与时间线是否同步。oga-000077 同样是 format 1，32 条 MTrk 却只用 16 个通道，正好说明轨道数与通道数不是一回事。听这些文件时，把注意力放在速度曲线与声部进入先后，而不是旋律好不好听。具体数值以实际解析为准，这里只示范应该看哪几处。

## 失败案例与排查

按现象列表排查，先看文件头，再看时间线，最后才怀疑音符内容。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 设备打不开文件 | 只支持 format 0 | MThd 的 format 字段 | 另存一份 format 0 |
| 整首速度不对 | division 单位解释错 | MThd 的 division 字段 | 按单位重算 tick 与时间 |
| 各轨不同步 | 误把 format 2 当同步多轨 | format 字段是否为 2 | 改用 format 1 导出 |
| 踏板或力度错位 | 拆轨时漏掉控制器 | 新轨的 CC 数据是否齐全 | 拆分前复制控制器 |
| 回放与参考不一致 | 缺速度事件，用了默认值 | 首轨是否有 0x51 | 补写速度事件 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从读头开始：打开一个 format 1 文件，只看 MThd 就说出 format、ntrks 和 division 单位；再导出成 format 0，确认 ntrks 变成 1 而通道数不变。第二步是变速对照：找一首有多次变速的文件，静音所有声部，只听速度变化，确认自己能指出变化落在哪条轨的哪个事件上。验收标准写具体：能解释 14 字节的头里各字段的作用，能说出 0x2F 只结束当前轨，能区分轨道数与通道数。哪里容易错，就错在把 format 2 当多轨同步、把扩展名当音色保证、把 MTrk 当成整首曲子；这三点说清，本条即达标。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:sample-rate]]、[[glossary:daw]]。
:::

::: en
The format decides how events queue and how easily tempo can be edited. Storing the same performance as one track or many changes editing completely; a file that will not open, plays at the wrong tempo or crams parts together points to the header.

```image
{"src":"assets/images/prod-midi-file-format-en.svg","alt":"MIDI 文件格式的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI File Format: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers should know that a MIDI message is a status byte plus data bytes, understand channels versus events, and have seen a sequencer's track view. No parser writing is required. The "what" is the SMF container: MThd holds global information, MTrk holds events, and format 0 or 1 decides how tracks are organised. The "why" deserves its own space because when one piece falls apart across programs, the culprit is usually format choice rather than the sound source; checking the format before export saves far more time than reconciling tracks afterwards. By the end you should answer: what the file is, why format affects editing, how to hear that two formats play alike, and where mistakes hide. All four mean you can use the format rather than merely double-click it.

## The problem

Storing the same performance as one track or many changes editing completely. A file that will not open, plays at the wrong tempo or crams parts together points to the header. A wrong format has concrete effects: a single-track-only device may reject format 1; a session needing per-part editing gets format 0 and must split by channel first; a misread division makes the whole piece play at the wrong speed. A subtler case is confusing track count with channel count, leading someone to think 32 tracks mean 32 parts when there are only 16 channels. Once the header is readable, none of these are mysterious.

## Protocol or message

A file begins with MThd, a 6-byte field holding format, ntrks and division, so the header is 14 bytes. Format 0 has one MTrk. Format 1 has several synchronised MTrk chunks, usually with tempo and time signature first. Format 2 holds independent patterns and is rare. Each MTrk holds delta times and events, with delta as a variable-length number. Division gives ticks per quarter note, or an SMPTE value. Meta events start with 0xFF, where 0x51 is tempo, 0x58 is time signature and 0x2F ends the track. Sharpening the criteria: the format field sits at the start of MThd's data area, followed by ntrks and division, which governs tick-to-time conversion. When division is ticks per quarter, the microsecond value in 0x51 yields real playback speed; when it is SMPTE, frame rate and ticks per frame apply. The 0x2F end marker closes only the current track, not the whole song. All MTrk chunks share one timeline, so split tracks stay aligned.

## Settings and practice

Check the receiving application first. Format 1 preserves synchronized tracks; a single-track player may require format 0. Merging tracks does not merge their MIDI channels. Verify tempo changes, meter, channels and program changes after import. MIDI alone does not preserve the complete DAW project, plug-ins or recorded audio; include an audio reference when the sound matters. Turn this into a checklist: read format and ntrks, identify the division unit, confirm the first MTrk carries tempo 0x51 and time signature 0x58, then spot-check that every track ends with 0x2F and that delta times accumulate monotonically. When handing off to unknown gear, ship a format 0 fallback as well. If the sound depends on plug-ins, an audio reference beats a verbal description.

## What to listen for

Both formats should sound identical. A difference usually means a tempo track or channel problem. After splitting tracks, listen one by one and check that velocity and pedal stayed put. Load the format 0 and format 1 versions with the same sound source and compare start point, tempo and part entries. If format 1 sounds faster or slower, check division and tempo events before touching notes. During per-track checks, pedal curves are the easiest to lose: turn the pedal off and on again and hear whether tails shorten. A channel mix-up shows up as a part suddenly changing instrument, and the low nibble of the status byte is the fastest confirmation.

## Common misunderstandings

Track count is not channel count. Every track in format 1 shares one timeline. The same extension does not guarantee GM. Another mistake is treating format 2 as a multi-track version of format 1: it actually holds independent patterns and cannot serve as synchronized tracks. Nor does the 14-byte MThd contain the music — it describes the container; notes live in MTrk. Assuming the file extension guarantees timbre is equally risky: the same file sounds completely different on another source, and GM is a common convention, not a property of the file.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "D4", "E4", "G4", "C5"], "label": "One track or many", "label_en": "One track or many", "hint": "两种存法听感相同，差别在文件里的事件怎样排队", "hint_en": "Both storage ways sound alike, the difference is how events queue inside the file"}
```

## Executable steps

Take a file and read MThd first: extract format and ntrks to see whether it is single-track or synchronised. Confirm the division unit — ticks per quarter or SMPTE — since all later time maths depends on it. Check whether the first MTrk contains tempo 0x51 and time signature 0x58; without a tempo event the software uses its own default, which explains playback differences. Then make sure each MTrk ends with 0x2F and spot-check that delta times accumulate monotonically. Finally play it with the same sound source and compare against the reference for tempo and entry order. Record one checkable conclusion per step, such as "format 1, 18 tracks, tempo events present", not "looks fine".

## A concrete case

In the library, oga-000297 is format 0 with one MTrk carrying five channels and 1081 notes, good for seeing how parts separate by channel inside one track. musicnet-000300 is format 1 with 18 MTrk chunks and several tempo changes, useful for checking that tempo events stay aligned with the timeline. oga-000077 is also format 1, with 32 MTrk chunks but only 16 channels — a direct demonstration that track and channel counts differ. Focus on the tempo curve and entry order rather than the melody. Verify figures by parsing; these entries only show what to look at.

## Failure cases and checks

Work by symptom: header first, timeline second, note content last.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Device will not open | Only format 0 supported | Format field in MThd | Export a format 0 copy |
| Whole piece at wrong speed | Division unit misread | Division field in MThd | Recompute ticks against time |
| Tracks drift apart | Format 2 mistaken for synced tracks | Is the format field 2 | Re-export as format 1 |
| Pedal or velocity shifted | Controllers dropped when splitting | CC data in new tracks | Copy controllers before split |
| Playback differs from reference | No tempo event, default used | Does the first track have 0x51 | Insert a tempo event |

## Exercises and acceptance: how to hear it and where it goes wrong

Start by reading headers: open a format 1 file and state its format, ntrks and division unit from MThd alone, then export it as format 0 and confirm ntrks becomes 1 while channel count does not change. Next, compare tempo: mute all parts in a file with several tempo changes and listen only to the speed shifts, naming which event on which track causes each. Acceptance is concrete: you can explain the fields in the 14-byte header, say that 0x2F closes only the current track, and distinguish track count from channel count. The places to go wrong are treating format 2 as synchronized tracks, the extension as a timbre guarantee, and MTrk as the whole song. Get those three right and this entry is learned.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:sample-rate]], [[glossary:daw]].
:::

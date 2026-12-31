---
id: midi-message-structure
site: prod
cat: B1
title: MIDI 消息结构
title_en: MIDI Message Structure
summary: 一条消息由状态字节与数据字节组成，读懂骨架才能读懂事件流。
summary_en: A message is a status byte plus data bytes, and its frame explains most playback oddities.
level: core
tags: [MIDI, 协议, 字节, 状态字节]
tags_en: [MIDI, protocol, bytes, status byte]
alias: [消息结构, MIDI 字节, 状态字节, message structure]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:bit-depth]]"
  - "[[instrument:drum-kit]]"
instances:
  - groove-000007 | 单轨鼓循环，210 个音符都由三字节的通道消息构成
  - oga-000297 | 单条轨里装着 5 个通道与 1081 个音符，状态字节的通道位很清楚
  - oga-000025 | 17 条轨、16 个通道，事件流里能同时看到音符、CC 与弯音
sources:
  - MIDI 1.0 规范对状态字节与数据字节的定义（MMA 公开规范）。
  - 本库 main 区文件的字节统计，由本地 SMF 解析脚本核对，数值随文件而定
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
MIDI 传送的不是声音，而是一串结构固定的短消息。看懂骨架，回放怪象就有落点：音跑到别的乐器、力度忽大忽小、长音突然断掉，都能在字节里找到对应的一处。

## 读者前提与学习目标：是什么与为什么

读这一条之前，只要知道音高、力度、通道这三个词大致指什么，并能读懂 0x 开头的十六进制写法就够了，不必先学会编程或电子电路。这里要回答的「是什么」很具体：一条通道消息由一个状态字节加一到两个数据字节组成，状态字节说明「做什么、给谁」，数据字节说明「做多少」。「为什么」要单独学，是因为同样的音在不同软件里表现不同时，人很容易归咎于音源或插件，却忽略了消息本身写错了。读完应当能回答四个问题：消息是什么、为什么会错位、怎么听出来、哪里容易错。四者合起来，才算真正读懂事件流，而不是背下几个字节值。

## 问题

同一个音在不同软件里时而正常时而错位，问题常在消息而非音源。通道错一位，钢琴会落到鼓组；数据字节越界，会被当成新状态。还有一类更隐蔽的错位：状态字节被省略后接收方误判运行状态，于是后面的数据被当成新消息；delta time 读错，事件会整体提前或拖后。把同一份文件在两台设备上回放，若差异稳定落在某个声部，优先怀疑该声部的通道位，而不是先去调音色。消息层面的错误有一个共同特征：它在文件里是可定位的，改一个字节就能复现或消失，这和音源音色的主观差异完全不同。

## 协议或消息

状态字节最高位为 1，高四位是类型，低四位是通道。0x9n 是 Note On，0x8n 是 Note Off，0xBn 是 CC，0xCn 是 Program Change。数据字节最高位为 0，取值 0 到 127。鼓循环里的 99 2A 57 表示第 10 通道、键号 42、力度 87。文件里每条事件前还有可变长度的 delta time。连续同类消息可省略状态字节，这叫运行状态。把这套骨架展开，能得到更细的判据：低四位 n 从 0 数到 15，对应界面上的 1 到 16 通道；0x90 后跟力度 0x00 时，等价于 Note Off；0xB0 后第一个数据是控制器号，第二个是 7 位取值；0xC0 只带一个程序号；0xE0 弯音用两个数据字节拼成 14 位，中心习惯上落在中间值附近。系统消息以 0xF0 或 0xF7 起头，不属于任何通道。所有数据字节都必须落在 0x00 到 0x7F 之间，一旦出现最高位为 1 的数据，接收方就会把它当作新的状态字节。

## 参数与做法

排查先看通道，再看类型，最后看数值是否在 0 到 127。超过 127 的值要拆成两条消息或改用 14 位控制器。手工编辑别依赖运行状态，导出时让音序器自己写。具体顺序可以固定下来：第一步只看状态字节的低四位，确认声部落在预期通道；第二步看高四位，确认事件类型是音符、控制器还是弯音；第三步逐个核对数据字节的最高位与取值范围；第四步看 delta time 是否与节拍网格吻合。高分辨率控制器成对出现，一个控制器号负责粗调，另一个负责细调，两者合起来才得到更细的分辨率，单独看其中一个都会误判。导出前让音序器重写运行状态，比人手工补齐更可靠。

## 听什么

通道差一位，钢琴可能变成鼓，音头与尾音全变。力度差几个数值听感还在，差到二十以上，重音位置就会移动。把长音单独拎出来听，如果音头变得像打击、尾音变短，先怀疑它被写到了鼓通道；如果每个音都像被同一只手按下，力度曲线可能被抹平，这时回到数据字节看取值是否只剩一两个固定值。弯音只写了半条消息时，音高会卡在中间值附近不再回来，听起来像跑调而不是表现力。听辨的关键是把「声音变了」翻译成「哪个字节变了」，否则每次只能笼统地说不好听。

## 常见误解

消息不是音频采样，删掉不会留下声音。通道从 0 数起，界面上的 1 到 16 只是显示习惯。运行状态不是压缩算法，只省略重复的状态字节。还有一种常见误解是以为状态字节和数据字节可以互换位置：实际上最高位就是它们的分界线，最高位为 1 一定是状态，为 0 一定是数据，接收方靠这一位同步整个流。也别把 delta time 当成消息的一部分，它是事件之间的间隔，不描述声音本身。理解了这层分工，看十六进制转储才不会把时间字节误读成音色参数。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"三个字节能说明什么","label_en":"What three bytes can say","hint":"听第一个音的音头，再想状态、键号与力度各占一个字节","hint_en":"Hear the first attack, then picture status, key and velocity each taking one byte"}
```

```image
{"src":"assets/images/prod-midi-message-structure.svg","alt":"MIDI 消息结构的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI Message Structure: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

拿一段可疑的文件，按下面的顺序走一遍。先把事件流按通道分组，列出每个通道出现的消息类型，看看有没有不该出现的鼓通道音符。再随机挑三个 Note On，把状态字节拆成类型与通道两半，核对高四位是否符合 0x9，低四位是否等于目标通道减一。然后把数据字节抄成两列，检查有没有落在 0x00 到 0x7F 之外的值。接着看同类消息连续出现时第二条是否省略了状态字节，若有，确认接收端也启用了同样的运行状态解析。最后把 delta time 累加，与实际播放时间对照。每一步都留下一个可复述的结论，例如「通道位正确、力度值越界」，而不是笼统的「文件有问题」。

## 具体案例

库里的 groove-000007 是单轨鼓循环，210 个音符都由三字节的通道消息构成，适合用来看同一个状态字节反复出现时的形态：鼓组落在第 10 通道，键号决定打哪件乐器，力度决定轻重。oga-000297 把 5 个通道与 1081 个音符装进一条轨，可以在同一条事件流里比较不同低四位的状态字节，看声部怎样靠通道位分开。oga-000025 有 17 条轨、16 个通道，音符、CC 与弯音同时出现，适合分辨 0x9、0xB、0xE 三类高四位各自的字节长度。听这些例子时，重点不是评价音乐，而是把听到的变化对应回具体的字节位置。数值都要以实际解析结果为准，这里的例子只示范观察方法。

## 失败案例与排查

把常见故障按现象列成表，排查时先找现象，再顺着核查点走，不要一上来就改文件。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 钢琴声部变成鼓 | 状态字节低四位写错 | 0x9n 的 n 是否指向鼓通道 | 改回目标通道，重写状态字节 |
| 音符无声 | 状态字节被当成数据 | 数据字节最高位是否为 0 | 重新导出，避免手工拼接 |
| 力度忽大忽小 | 数据字节越界或被截断 | 第二个数据是否在 0x00 到 0x7F | 拆成两条消息或用 14 位控制器 |
| 长音突然断 | 力度 0x00 被当作 Note Off | 检查 0x90 后是否跟 0x00 | 改用明确的 Note Off 状态 |
| 整体提前或拖后 | delta time 读错 | 可变长度字节的累加值 | 按变量长度规则重算 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从听辨开始：放一段只有单音的片段，先不看文件，凭耳朵说出它是像 piano 还是像鼓、力度是否平稳；再打开字节转储，把自己的判断逐项对回状态字节与数据字节，能对上两项以上就算过关。第二步是改错练习，故意把一条 Note On 的通道位加一，再听一次，确认自己能在回放前就指出「这个音会串到别的声部」。验收标准写清楚：能在十六进制里圈出状态字节和数据字节，能说出 0x9n 中 n 与界面通道的换算，能解释为什么 0x80 与 0x90 加零力度都可能表示音符结束。哪里容易错，就错在把通道当轨道、把 delta time 当音色、把运行状态当压缩；把这三点说清，这条就算掌握了。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:bit-depth]]、[[instrument:drum-kit]]。
:::

::: en
MIDI carries short, rigidly structured messages rather than sound. Once the frame is clear, odd playback has a place to land: a note drifting to another instrument, uneven dynamics, or a long note cut short all trace back to a byte.

```image
{"src":"assets/images/prod-midi-message-structure-en.svg","alt":"MIDI 消息结构的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI Message Structure: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

You only need to know roughly what pitch, velocity and channel mean, and be able to read hexadecimal values written with a 0x prefix. No programming or electronics is required. The "what" here is concrete: one channel message is a status byte plus one or two data bytes, the status saying what to do and for whom, the data saying how much. The "why" deserves its own study because when the same note behaves differently in two programs, it is easy to blame the sound source and miss a malformed message. By the end you should answer four questions: what the message is, why it goes wrong, how to hear it, and where mistakes hide. Together these four mean you read the event stream rather than memorise a few byte values.

## The problem

The same note behaves differently in two programs, often because of the message. A channel off by one sends piano to the drums, while an out-of-range byte reads as a new status. A quieter failure comes from running status: when a repeated status byte is omitted, a receiver that parses it differently treats the following data as a fresh message, and everything after it lands on the wrong slot. Misread delta times shift events earlier or later as a block. When the same file plays back differently on two devices and the difference stays in one part, suspect that part's channel bits before touching the sound. Message-level errors share one trait: they are locatable in the file, and changing one byte makes them appear or vanish — unlike subjective differences in timbre.

## Protocol or message

A status byte has its top bit set; the high nibble is the type, the low nibble the channel. 0x9n is Note On, 0x8n is Note Off, 0xBn is Control Change, 0xCn Program Change. Data bytes run 0 to 127. A drum loop here stores 99 2A 57, meaning channel 10, key 42, velocity 87. Each event also carries a variable-length delta. Repeated messages may drop the status byte, called running status. Expanded, the rules get sharper: n runs from 0 to 15, matching channels 1 to 16 in an interface; 0x90 followed by velocity 0x00 equals Note Off; 0xB0 carries a controller number then a 7-bit value; 0xC0 carries only a program number; 0xE0 pitch bend joins two data bytes into 14 bits, centred near the middle value. System messages start with 0xF0 or 0xF7 and belong to no channel. Every data byte must sit between 0x00 and 0x7F — once a data byte has its top bit set, the receiver reads it as a new status byte.

## Settings and practice

Check the channel, the type, then the value range. A value above 127 needs two messages or a 14-bit controller. Do not rely on running status in hand edits; let the sequencer write the file. Fix an order for the check: first read only the low nibble of the status byte and confirm the part sits on the expected channel; then read the high nibble to confirm the type; then check the top bit and range of each data byte; then see whether a repeated message dropped its status byte and whether the receiver parses it the same way; finally sum the delta times against the musical grid. High-resolution controllers arrive in pairs — one number for coarse, another for fine — and only together do they give finer resolution; reading one alone misleads. Before export, let the sequencer rewrite running status rather than patching it by hand.

## What to listen for

Move a phrase to a neighbouring channel and piano may become drums, changing attack and tail. A few velocity steps go unnoticed, twenty move the accents. Isolate a held note: if the attack turns percussive and the tail shortens, suspect it was written to a drum channel; if every note sounds struck by the same hand, the velocity curve may have been flattened, so check whether the data bytes hold only one or two values. A half-written pitch bend leaves the pitch near the centre and it never returns, which sounds out of tune rather than expressive. The skill is translating "the sound changed" into "this byte changed" — otherwise all you can say is that it sounds worse.

## Common misunderstandings

Messages are not samples, so deleting one leaves no sound. Channels count from 0, while 1 to 16 in interfaces is only a habit. Running status only omits a repeated status byte; it is not compression. Another mistake is swapping the roles of status and data bytes: the top bit is their dividing line — set means status, clear means data — and the receiver syncs the whole stream on that one bit. Delta time is also not part of the message; it is the gap between events and describes no sound by itself. Once that division is clear, a hexadecimal dump stops looking like a wall of numbers.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5"], "label": "What three bytes can say", "label_en": "What three bytes can say", "hint": "听第一个音的音头，再想状态、键号与力度各占一个字节", "hint_en": "Hear the first attack, then picture status, key and velocity each taking one byte"}
```

## Executable steps

Take a suspect file and walk through this order. Group events by channel, list the message types on each, and look for drum-channel notes where they do not belong. Pick three Note On events, split the status byte into type and channel, and check that the high nibble is 0x9 and the low nibble equals the target channel minus one. Copy the data bytes into two columns and check for values outside 0x00 to 0x7F. Then see whether a repeated message dropped its status byte, and confirm the receiver uses the same parsing. Finally sum the delta times and compare with playback time. Keep one repeatable conclusion per step — "channel bit correct, velocity out of range" — instead of a vague "file is broken".

## A concrete case

groove-000007 in the library is a single-track drum loop whose 210 notes are all three-byte channel messages, ideal for seeing the same status byte recur: drums sit on channel 10, the key number picks the piece of the kit, and velocity sets the weight. oga-000297 packs five channels and 1081 notes into one track, so a single stream lets you compare status bytes with different low nibbles and see how parts separate by channel. oga-000025 has 17 tracks and 16 channels with notes, CC and pitch bend together, which makes the byte lengths of the 0x9, 0xB and 0xE types easy to tell apart. Listen for the mapping from what you hear back to a byte position, not for a judgement of the music. Treat every figure as something to verify by parsing; these cases only show the method.

## Failure cases and checks

Lay out common faults by symptom and follow the check point rather than editing blindly.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Piano part turns into drums | Wrong low nibble in status | Is n in 0x9n the drum channel | Restore the target channel |
| Note is silent | Status read as data | Is the data byte's top bit clear | Re-export; avoid hand splicing |
| Velocity jumps | Data byte out of range or truncated | Is the second byte in 0x00 to 0x7F | Split into two messages or use 14-bit |
| Long note cuts off | Velocity 0x00 read as Note Off | Does 0x90 have 0x00 after it | Use an explicit Note Off status |
| Whole passage shifts | Delta time misread | Variable-length accumulated value | Recompute by variable-length rules |

## Exercises and acceptance: how to hear it and where it goes wrong

Start by ear: play a single-note passage without looking at the file, say whether it sounds like piano or drums and whether the dynamics are even, then open the byte dump and match each judgement back to a status or data byte. Two matches out of four is a pass. Next, deliberately add one to a Note On's channel bit and, before playing, predict "this note will jump to another part". Acceptance is concrete: you can circle the status and data bytes in a hex dump, explain the n-to-channel conversion in 0x9n, and say why both 0x80 and 0x90 with zero velocity can end a note. The places to go wrong are treating channel as track, delta time as timbre, and running status as compression. Get those three right and this entry is learned.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:bit-depth]], [[instrument:drum-kit]].
:::

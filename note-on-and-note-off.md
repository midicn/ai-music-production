---
id: note-on-and-note-off
site: prod
cat: B1
title: Note On 与 Note Off
title_en: Note On and Note Off
summary: 区分按键事件与实际止音，核对力度零、延音踏板和接收音源的处理
summary_en: Distinguish key events from audible note endings, including zero velocity, sustain and receiver behaviour
level: standard
tags: [MIDI, 音符, 力度, 事件]
tags_en: [MIDI, note, velocity, event]
alias: [音符开关, 音符结束, Note On, Note Off]
links:
  - "[[glossary:velocity]]"
  - "[[glossary:midi-protocol]]"
  - "[[instrument:piano]]"
instances:
  - musicnet-000265 | 钢琴四重奏，7702 条 Note Off 全写成力度 0 的 Note On
  - musicnet-000073 | 钢琴奏鸣曲，6615 条 Note Off 全用 0x80 写成，可与上一条对照
  - groove-000000 | 放克鼓循环，闭镲 42 键重复 101 次；其实际止音行为须结合接收音源检查
sources:
  - https://docs.oracle.com/en/java/javase/26/docs/api/java.desktop/javax/sound/midi/MidiChannel.html
  - https://midi.org/about-midi-part-3midi-messages
  - MIDI 1.0 规范对 Note On 与 Note Off 的定义，参考 MMA 公开规范。
  - 力度 0 的旧约定与重叠音处理；音序器文档是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
一个音要两条消息才完整，开始一条，结束一条。收尾方式决定了断奏、连奏与鼓的时值。

## 问题

只发 Note On 会留下挂音，Note Off 发早了会截断尾音。重叠的同音更难处理，前一个音的结束消息可能把后一个音一起关掉。判断一段 MIDI 是否干净，不是看开始消息对不对，而是看每个结束消息是否落在正确的音上、落在正确的时间点。

这里的判据可以拆成三个可核查的位点：一是结束消息是否存在，二是它对应的键号与通道是否与开始消息一致，三是它的时间是否落在期望的松键时刻。三者缺一，听感上就会出现挂音、错关或尾音被切。速写时先按这三点逐条对，再谈音色。

## 读者前提与学习目标

开始前只需知道 MIDI 文件里存的是事件而不是音频：每条事件带键号、力度与时间偏移，接收音源按这些事件决定一个音何时起、何时止。不必先学完整个协议，只要能分清按键时长与延音踏板是两件事就够。读完应做到四件事：说出力度零 Note On 与 0x8n Note Off 的关系；判断一条结束消息会不会误关重叠音；区分松键与松踏板；在目标音源上复核鼓的止音行为。本节出现的时间数字都是起点和示例，用来建立尺度感，不是固定设置。

## 协议或消息

Note On 用 0x9n 加键号与力度，Note Off 用 0x8n。力度为 0 的 Note On 按 Note Off 处理，这是省字节的旧约定。Note Off 自带的释放力度，多数音源并不读取。同一个键连续敲两次时，必须先结束前一个音，否则音源分不清哪条结束消息对应哪个音。文件里事件按 delta 排序，结束消息可以晚于下一个开始。

通道号写在状态字节的低四位，因此同一时刻不同通道上的同键号互不干扰。核查重叠音时要连通道一起看：只有通道与键号都相同，两个音才会争同一条结束消息。释放力度字段在规范里存在，但多数合成器与采样器把它忽略，把它当成音量控制会落空；若要控制尾音长度，应使用音源提供的释放时间或包络参数，而不是指望这条字节。

## 参数与做法

先区分按键时长与踏板：音符结束位置表示何时松键，CC64 另行表示延音踏板，两者不能互相替代。鼓是否响应 Note Off 取决于音源的单次触发、门控及止音组设置；不要把鼓的音符长度当作通用尾音控制。重复同音和踏板释放都应在目标音源上复核。

量化会移动结束消息的位置，把原本错开的松键压到同一格，这会让重叠音误关更容易发生。做法上先在不量化的情况下核对事件顺序，再决定量化策略。多轨共用通道时，一条结束消息只按通道与键号配对，不看轨道名，因此分轨不等于分音源。

```image
{"src":"assets/images/prod-note-on-and-note-off.svg","alt":"Note On 与 Note Off 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Note On and Note Off: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 打开事件列表，筛出某个键号在某通道上的开始与结束消息，按时间排序。
2. 检查每个开始消息后面是否紧跟对应的结束消息；若没有，标记为疑似挂音。
3. 找到同一键号连续两次开始的位置，确认第一次的结束早于第二次的开始。
4. 把力度为零的 Note On 与 0x8n Note Off 分别标色，看两种写法是否混用在同一文件里。
5. 检查 CC64 的按下与释放时刻，确认踏板释放没有和两个音符的结束挤在同一毫秒。
6. 在目标音源上单独播放一条鼓轨，试长短两种音符长度，听止音是否变化。
7. 对一段渐弱的钢琴句做量化前后的对照，听尾音被切的位置有没有改变。
8. 关掉其他轨，只保留被怀疑的轨，确认误关不是别的轨发出的结束消息造成的。

## 听什么

断奏与连奏的差别就在结束的时刻，提前二十毫秒就能听出干湿不同。重叠音被误关时，尾音会突然消失。

对照时把同一句分别以短结束与长结束播放，重点听音符之间的缝隙是否有可闻的停顿；再播放含重叠音的段落，听后一个音进入时前一个音是否被干净地收掉。踏板的效果要单独听：松键之后声音仍在，说明 CC64 仍在保持，而不是结束消息没发。鼓组要听单次触发与门控的差别，前者结束消息不起作用，后者会随音符长度截断。

## 具体案例

本页实例给出三种可核查的写法。musicnet-000265 的钢琴四重奏把 7702 条 Note Off 全写成力度零的 Note On，说明旧约定在真实文件里仍然大量存在；在事件列表里筛 0x9n 且力度为零，就能复现这种写法。musicnet-000073 的钢琴奏鸣曲把 6615 条结束消息全写成 0x80，可与上一条形成逐项对照，两种写法听起来应当一致，若不一致就要查接收端实现。groove-000000 的放克鼓循环里闭镲 42 键重复 101 次，适合检验重复同音是否误关，以及接收音源对单次触发与门控的处理。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 常见误解

Note Off 的释放力度不是音量。在 MIDI 1.0 中，力度为 0 的 Note On 是规定的关音写法；若目标设备处理异常，应检查实现或事件路由。音符长度也不等于响度。

还有一种常见误判是把"听不见尾音"直接归咎于结束消息发早了。实际原因可能是音源本身释放时间很短，也可能是踏板先被释放，还可能是同一键号被另一条消息关掉。排查顺序应当先从事件列表确认消息本身，再去音源里看包络与止音设置，最后才怀疑文件写错。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","C4","E4","G4"],"label":"重复音怎样收尾","label_en":"How a repeated note ends","hint":"听第二个 C4 进来时，前一个音是否被干净地关掉","hint_en":"When the second C4 arrives, hear whether the first one was closed cleanly"}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 播放后留下挂音 | 开始消息没有对应的结束消息 | 按通道与键号筛事件，补齐缺失的结束 |
| 后一个音进来时前一个尾音突然消失 | 重复同音的结束消息误关了新音 | 检查两次开始之间是否插入了结束消息 |
| 力度零的写法在别的设备上失效 | 接收端没有按旧约定处理 | 改用 0x8n 明确写出结束，或核对设备说明 |
| 松键后声音仍在 | 延音踏板 CC64 未释放 | 对照 CC64 的按下与释放时刻，不要把踏板当成长音符 |
| 鼓的音符长度不起作用 | 音源设为单次触发而非门控 | 在音源里切换触发模式后再听止音 |
| 量化后尾音被切 | 结束消息被压到网格上 | 量化前先核对事件顺序，必要时保留未量化副本 |
| 释放力度改了却听不出音量变化 | 多数音源忽略释放力度 | 改用音源的释放时间或包络参数控制尾音 |

## 练习与验收标准

练习一：在 musicnet-000265 里筛出力度零的 Note On，统计它与 0x8n 的比例。验收标准是能说明两种写法在规范里等价，并指出本机音源是否都正确处理。

练习二：在 musicnet-000073 里找一处同键重复，画出开始与结束消息的先后顺序。验收标准是能判断后一个音会不会被误关，并说出判据是通道加键号而不是轨道名。

练习三：在 groove-000000 上分别用单次触发与门控播放闭镲轨。验收标准是能用耳朵区分两种止音行为，而不是只看音符长度数值。

练习四：给一段钢琴句同时设置松键与踏板释放，听尾音的变化。验收标准是能说出哪一个动作真正让声音停下，并能解释为什么音符长度不等于响度。

## 相关条目

进一步对照：[[glossary:velocity]]、[[glossary:midi-protocol]]、[[instrument:piano]]。
:::

::: en
Every note needs two messages, one to start and one to stop. How it stops decides staccato, legato and the length of a drum hit.

```image
{"src":"assets/images/prod-note-on-and-note-off-en.svg","alt":"Note On 与 Note Off 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Note On and Note Off: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

A Note On without an end leaves a stuck note, while an early Note Off cuts the tail. Overlapping the same pitch is harder, since the first end may close the second. A clean MIDI passage is judged not by whether its start messages are right, but by whether every end message lands on the right note at the right time.

The check splits into three points: whether the end message exists, whether its key and channel match the start, and whether its time falls where the key should be released. Miss any one and the ear hears a stuck note, a wrong closure or a cut tail. Check these three point by point before discussing tone.

## Prerequisites and learning goals

Before starting, know that a MIDI file stores events rather than audio: each event carries a key, a velocity and a time offset, and the receiver decides when a note starts and stops. You do not need the whole protocol; separating key duration from the sustain pedal is enough. By the end you should be able to do four things: state the relation between a zero-velocity Note On and a 0x8n Note Off; judge whether an end message will close an overlapping note; distinguish key release from pedal release; and verify drum behaviour on the target instrument. All timing figures here are starting points and examples for scale, not fixed settings.

## Protocol or message

Note On uses 0x9n with key and velocity, Note Off uses 0x8n. A Note On with velocity 0 counts as Note Off, an old byte-saving convention. Most instruments ignore the release velocity. When the same key repeats, the first note must end before the second starts, or the instrument cannot pair ends with starts. Events are ordered by delta time, so an end can follow the next start.

The channel lives in the low nibble of the status byte, so the same key on another channel is unaffected. When checking overlap, read channel and key together: only matching pairs compete for the same end message. Release velocity exists in the specification but most synths and samplers ignore it, so treating it as volume control fails. To shape a tail, use the instrument's release time or envelope instead of relying on that byte.

## Settings and practice

Distinguish key duration from the sustain pedal: note endings represent key release, while CC64 carries pedal state. Neither substitutes for the other. Drum response to Note Off depends on one-shot, gated and choke-group behavior in the receiving instrument. Check repeated pitches and pedal release on the target sound source.

Quantisation moves end messages onto the grid and can push previously separated releases together, making wrong closures more likely. Verify event order before quantising, then decide the quantise strategy. When several tracks share a channel, an end message pairs by channel and key only, not by track name, so separate tracks do not mean separate sound sources.

## Executable steps

1. Open the event list and filter one key on one channel, sorting its start and end messages by time.
2. Check that every start has a matching end; flag any without one as a suspected stuck note.
3. Find each place where the same key starts twice and confirm the first end precedes the second start.
4. Colour zero-velocity Note On and 0x8n Note Off separately and see whether both forms are mixed in one file.
5. Check when CC64 goes down and up, and make sure pedal release does not coincide with two note endings.
6. Play one drum track alone on the target instrument and compare short and long note lengths.
7. Compare a decaying piano phrase before and after quantisation and listen for a changed cut point.
8. Mute all other tracks so the suspected track alone can be checked for foreign end messages.

## What to listen for

Staccato and legato differ at the moment of release, and twenty milliseconds changes what you hear. When an end closes the wrong note, the tail disappears.

Play the same phrase with short and long endings and listen for an audible gap between notes. Then play a passage with overlap and hear whether the first note is cleanly closed as the second enters. Pedal needs its own listen: if sound continues after release, CC64 is still holding, not a missing end message. For drums, compare one-shot with gated mode, where the end message either does nothing or cuts the sound with note length.

## A concrete case

The instances provide three checkable writings. musicnet-000265, a piano quartet, writes all 7702 Note Off messages as zero-velocity Note On, showing that the old convention is still common in real files; filter for 0x9n with velocity zero to reproduce it. musicnet-000073, a piano sonata, writes all 6615 endings as 0x80, giving a item-by-item contrast; the two should sound identical, and a difference points to receiver behaviour. groove-000000, a funk drum loop, repeats closed hat on key 42 a hundred and one times, ideal for testing wrong closures and one-shot versus gated handling. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Common misunderstandings

Release velocity is not volume. In MIDI 1.0, a zero-velocity Note On is a defined note-ending form; unexpected behavior calls for checking the receiver or routing. Note length is not loudness.

Another common misdiagnosis blames an early end message whenever a tail cannot be heard. The real cause may be a short release time in the instrument, a pedal released too soon, or another message closing the same key. Check the messages in the event list first, then the instrument's envelope and choke settings, and only then suspect a bad file.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "C4", "E4", "G4"], "label": "How a repeated note ends", "label_en": "How a repeated note ends", "hint": "听第二个 C4 进来时，前一个音是否被干净地关掉", "hint_en": "When the second C4 arrives, hear whether the first one was closed cleanly"}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| A note stays stuck | A start has no end message | Filter by channel and key and add the missing end |
| The previous tail vanishes as the next note enters | A repeated key's end closes the new note | Check whether an end sits between the two starts |
| The zero-velocity form fails on another device | The receiver does not honour the old convention | Write an explicit 0x8n end or check the device manual |
| Sound continues after release | Sustain pedal CC64 has not been released | Compare CC64 down and up, and do not treat pedal as a long note |
| Drum note length has no effect | The instrument is set to one-shot rather than gated | Switch the trigger mode on the instrument and listen again |
| Quantisation cuts a tail | End messages were snapped to the grid | Check event order before quantising and keep an unquantised copy |
| Changing release velocity changes no volume | Most instruments ignore release velocity | Use the instrument's release time or envelope for the tail |

## Exercises and acceptance criteria

Exercise one: filter zero-velocity Note On in musicnet-000265 and count its share against 0x8n. The acceptance criterion is being able to say the two forms are equivalent in the specification and whether your local instrument handles both.

Exercise two: find one repeated key in musicnet-000073 and draw the order of starts and ends. The acceptance criterion is judging whether the second note will be closed, and naming channel plus key rather than track name as the criterion.

Exercise three: play the closed-hat track of groove-000000 in one-shot and in gated mode. The acceptance criterion is distinguishing the two stop behaviours by ear rather than by note-length values.

Exercise four: set both key release and pedal release on a piano phrase and listen to the tail. The acceptance criterion is stating which action actually stops the sound and explaining why note length is not loudness.

## Related entries

See also: [[glossary:velocity]], [[glossary:midi-protocol]], [[instrument:piano]].
:::

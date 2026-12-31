---
id: sampler-architecture
site: prod
cat: B4
title: 采样器的结构
title_en: Sampler Architecture
summary: 采样器由样本池、映射、声部与包络组成，不只是一个播放键。
summary_en: A sampler is a pool, a map, voices and envelopes working together, not a play button.
level: core
tags: [采样器, 声部, 映射]
tags_en: [sampler, voices, mapping]
alias: [采样器结构, 采样器架构, sampler architecture]
links:
  - "[[glossary:sampler]]"
  - "[[instrument:samplers]]"
  - "[[instrument:drum-kit]]"
instances:
  - pdmx-000183 | 多声部与多音色并存，能听出声部分配与映射表的层次
  - groove-000000 | 鼓组每个键对应独立样本，是一次性触发的典型结构
  - oga-000004 | 战斗曲把多层音色叠在一起，能听出样本池与包络的分工
sources:
  - Curtis Roads, The Computer Music Tutorial — 用于核对采样器声部与循环结构。
  - MIDI Association, General MIDI 1 Sound Set — 用于核对音色与鼓组编号。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你在 DAW 里打开过采样器或虚拟乐器，知道键位、力度、包络与滤波各是什么，也能把一段鼓循环分配到几个键上试听。不需要先学音频编程，但要先接受一个前提：采样器不是一段录音加一个播放键，而是一套把样本按键区与力度区分配出去、再经声部与包络限时地发出的系统。读完你应该能说清样本池、映射表、声部引擎、包络与滤波、调制矩阵各管哪一段；能按最密的段落估算声部数并留出余量；能用可核查的听辨判断首音延迟、声部截断与包络起点错位。还要知道，这里的鼓组演示只说明结构，不能证明某个采样器的音质。

## 起点：一个问题

采样器看起来只是放录音，为什么它还有滤波、包络、调制和路由？

问题不在于录音本身，而在于同一份录音要在不同音高、不同力度、不同时长下被反复触发。一个键按下去，采样器要做的事情包括：找到该键该力度对应的样本、决定它从哪个位置开始、以多快的速度播放、循环到哪里结束、分配一个空闲声部、用包络控制音量与滤波随时间的变化、再把结果送到总线。少了其中任何一步，同一份样本在不同上下文里就会露出破绽。所以结构不是多余的装饰，而是让录音变成可演奏乐器的必要条件。

## 工作方式

采样器由几部分组成。样本池存放录音与元数据；映射表把键区与力度区指向样本；声部引擎负责变调、循环与交叉淡化；包络与滤波塑造音头与亮度；调制矩阵把 LFO、力度与控制器接到参数；效果与输出段负责声像、混响与总线。多声部时，每个按键分配一个声部，声部数决定同时能响多少音。流式读取让大样本不必全部进内存，代价是首次触发可能延迟。

把这些部分串起来看，一条声音的旅程是这样的：按键事件先查映射表，命中某个键区与力度区的样本；声部引擎按音高差计算播放速率，按循环点决定何时回头，并在多层样本之间做交叉淡化；包络从起音到衰减、延音、释音逐段改变音量，滤波包络同时改变亮度；调制矩阵把力度、调制轮或 LFO 叠加到音高、截止频率与声像上；最后效果段加上房间感与空间位置，送入总线。声部不够时，新按键会抢占最早或最弱的声部，也就是声部偷取，被偷的声部会提前淡出。流式读取先把样本头预读进内存，播放到后面再继续从盘上取，所以预读长度与磁盘速度共同决定首音是否跟手。

## 旋钮与做法

先用映射表把样本摆好，再调包络，最后加滤波与效果。包络的起音不要短于样本本身的音头，否则会削掉瞬态。滤波截止跟着力度走，可以补回变调丢失的亮度。声部数按最密的段落估算，留出余量。流式读取的预读长度影响首音延迟，现场演奏时优先保证响应。改完任何一段，从最低音到最高音过一遍。

映射阶段要检查键区之间有没有缝隙或重叠，力度层之间的切换点是否平滑；重叠区太久会让同一个音触发两层而变厚，缝隙则会让某些力度突然换音色。包络阶段先把起音调到刚好容下样本本身的声音，再用衰减与延音控制长度，释音留给手指离开之后。滤波先把截止放在能听清原始音色的位置，再让力度或包络去微调，不要一上来就把亮度锁死。声部数不要按平均和弦估算，要找全曲最密集的那一小节，数出同时按下的键再多留几声部的余量。每一次改动之后，从最低音到最高音逐键过一遍，因为映射与循环的问题往往只出现在两端。

## 耳朵要抓的点

听快速和弦，声部数不足时先触发的声音会被截断。听低音区，流式读取不畅时首音会迟一拍。听滤波包络，截止太低会让音头变闷，太高则露出变调的毛边。听多层叠加，确认各层的包络起点是否一致。

```audiolab
{"type":"instrument","drum":38,"synth":"perc","phrase":["36","38","42","38"],"label":"底鼓、军鼓与闭镲","label_en":"Kick, snare and closed hat","hint":"每个键都是一个独立样本，听每次触发是否共用同一套包络与滤波","hint_en":"Each key is an independent sample; hear whether every trigger shares one envelope and filter setting"}
```

这段鼓组循环里，每个键对应一个独立样本，可以听每次触发是否共用同一套包络与滤波设置。它适合说明映射与声部分配的结构，但单凭这段演示听不出声部偷取或首音延迟，因为要暴露这些问题，需要密集和弦或大样本流式加载的对照。把演示的结论限定在它能证明的范围内，是听辨的基本要求。

## 容易弄错的

以为采样器只有一个播放引擎；以为声部数只影响音量；以为滤波只是装饰。

更具体地说，第一个错误是把采样器等同于录音机，于是不去看映射表与循环点，样本在键盘两端露出破绽时无从下手。第二个错误是把声部数当成音量旋钮，声音变薄就加大声部数，结果并没有解决声部偷取，反而增加 CPU 负担；声部数决定的是同时发声的数量，不是响度。第三个错误是把滤波当成音色装饰，忽略它承担的两件事：削掉变调带来的高频毛边，以及用截止随时间的变化塑造音头。还有一个常见误解是认为样本越多越好，实际上样本池越大，流式读取与内存管理的压力越大，首先要保证的是映射清楚、循环点准确。

```image
{"src":"assets/images/prod-sampler-architecture.svg","alt":"采样器的结构的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sampler Architecture: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 建立一个最小工程，只放一条鼓组样本，确认每个键触发独立样本，先不加载任何其他音色。
2. 打开映射表，把键区与力度层铺满整个键盘，检查有没有缝隙或重叠。
3. 调包络，把起音设为刚好容下样本本身的音头，再依次设置衰减、延音与释音。
4. 把滤波截止跟随力度，检查轻击与重击下亮度是否连续，而不是阶梯式跳变。
5. 找到全曲最密集的小节，数出同时按键数，把声部数设到这个数之上并留出余量。
6. 从最低音到最高音逐键试听，再用密集和弦与快速重复音验证声部偷取，记录改动前后的差别。

## 具体案例

场景一：一段钢琴采样在高音区变薄。先查映射表，看最高几个键是否超出了样本键区而触发了变调极限；再查循环点，看高音区的循环是否过早回到起点；最后才考虑滤波截止是否跟着力度走到了太低的位置。

场景二：现场演奏时第一个音偶尔迟到。这是流式读取的预读长度不够或磁盘跟不上，先在编辑环境里加大预读长度复测，再确认样本是否放在足够快的存储上；不要把它误判为包络起音太慢。

场景三：多层叠加的打击 sounded 不整齐。逐层单独播放，看各层的包络起点是否对齐；若某一层有额外的起音时间，把它的包络起点提前，再整体听一次是否变厚。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 快速和弦里早按的音被切掉 | 声部数与声部偷取策略 | 声部数低于同时按键数 | 按最密段落重设声部数并留余量 |
| 低音区首音迟到 | 流式读取预读长度 | 预读太短或盘速跟不上 | 加大预读、换更快的存储再测 |
| 音头被削掉、瞬态消失 | 包络起音与样本本身音头 | 起音短于样本音头 | 把起音调到刚好容下音头 |
| 高音区变调后露毛边 | 滤波截止与力度跟随 | 截止过高或没有跟随 | 让截止随力度走，逐键复听 |
| 多层叠加不整齐 | 各层包络起点 | 某层起音时间不同 | 对齐起点后再整体听一次 |
| 某些力度突然换音色 | 力度层切换区 | 键区或力度区有缝隙、重叠 | 重新铺满映射表并平滑切换点 |

排查顺序是：先查映射与键区是否覆盖完整，再查声部数是否够用，然后查包络与循环点，最后才调滤波与效果。映射出错时，后面所有音色调整都建立在错误的位置上，必须先解决。

## 练习与验收标准

练习一：用一条鼓组样本铺满整张键盘，逐键试听并画出键区与力度层的边界。验收标准是你能说出每个键区命中哪个样本，并找出至少一个原本存在的缝隙或重叠。

练习二：故意把声部数设到低于和弦音数，再用密集和弦触发声部偷取。验收标准是你能指出哪个声部被偷、被偷后音量如何变化，并把声部数改到不再发生偷取为止。

练习三：把包络起音设得比样本音头更短，与正确设置做盲听对照。验收标准是你能听出瞬态被削掉，并说明为什么起音不能短于样本本身的音头。

完成这三步后，面对一个陌生的采样器你应该先看映射、再看声部、最后才动音色。如果第一反应是调滤波，回到排查表从映射那一栏重新开始。

## 相关条目

进一步对照：[[glossary:sampler]]、[[instrument:samplers]]、[[instrument:drum-kit]]。
:::

::: en

```image
{"src":"assets/images/prod-sampler-architecture-en.svg","alt":"采样器的结构的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sampler Architecture: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you have opened a sampler or virtual instrument in a DAW, know what keys, velocity, envelopes and filters are, and can assign a drum loop across a few keys for a listen. You do not need audio programming, but you must accept one premise: a sampler is not a recording plus a play button, it is a system that assigns samples to key and velocity zones and sounds them through voices and envelopes in real time. By the end you should explain what the pool, the map, the voice engine, the envelopes and filter, and the modulation matrix each do; size voices for the densest passage with headroom; and use checkable listening to judge first-note latency, voice stealing and misaligned envelope starts. You should also know that the drum example here illustrates structure only and cannot prove a sampler's sound quality.

## Starting point: a problem

A sampler looks like it only plays recordings, so why does it also have filters, envelopes, modulation and routing?

The problem is not the recording itself, but that one recording has to be triggered repeatedly at different pitches, velocities and lengths. When a key goes down, the sampler has to find the sample for that key and velocity, decide where it starts, how fast it plays, where it loops and ends, allocate a free voice, shape volume and brightness over time with envelopes, and send the result to a bus. Without any one of these steps, the same sample exposes flaws in different contexts. The structure is not decoration; it is what turns a recording into a playable instrument.

## The working principle

A sampler is built from parts. The sample pool holds recordings and metadata; the map points key and velocity zones at samples; the voice engine handles transposition, looping and crossfades; envelopes and filters shape attack and brightness; the modulation matrix connects LFOs, velocity and controllers to parameters; effects and output handle pan, reverb and bus routing. Each keypress takes a voice, and the voice count sets how many notes sound at once. Disk streaming keeps large samples out of memory, at the cost of latency on the first trigger.

Follow one sound through the chain: a note-on queries the map and hits a sample in a key and velocity zone; the voice engine computes playback rate from the pitch distance, decides when to loop back, and crossfades between layers; the envelope moves volume through attack, decay, sustain and release while a filter envelope changes brightness; the modulation matrix adds velocity, mod wheel or LFO to pitch, cutoff and pan; finally the effects section adds room and position and sends the result to the bus. When voices run out, a new note steals the oldest or quietest voice, which fades early. Streaming prereads the sample head into memory and fetches the rest from disk during playback, so preread length and disk speed together decide whether the first note is responsive.

## Knobs and practice

Place samples in the map first, then shape envelopes, then add filtering and effects. Do not set an attack shorter than the sample's onset, or the transient is cut. Let filter cutoff follow velocity to restore brightness lost in transposition. Size the voice count for the densest passage and leave headroom. Streaming preload length affects first-note latency, so prioritise response in live use. After any change, sweep from the lowest note to the highest.

At the mapping stage, check for gaps or overlaps between key zones and whether velocity layers cross over smoothly; long overlaps make one note trigger two layers and thicken, while gaps switch timbre abruptly. At the envelope stage, set attack just wide enough to contain the sample's own onset, then use decay and sustain for length and release for the time after the key lifts. For filtering, put cutoff where the original timbre is clearest first, then let velocity or the envelope nudge it, rather than locking brightness from the start. Do not size voices by the average chord; find the densest bar in the piece, count simultaneous keys and add a few voices of headroom. Sweep every key from low to high after each change, because mapping and loop faults usually appear at the extremes.

## What the ear catches

Hear a fast chord: with too few voices, the earliest notes cut off. Hear the low register, where poor streaming delays the first note by a beat. Hear the filter envelope: too low a cutoff dulls the attack, too high exposes transposition grit. Hear stacked layers and check whether envelopes start together.

```audiolab
{"type": "instrument", "drum": 38, "synth": "perc", "phrase": ["36", "38", "42", "38"], "label": "Kick, snare and closed hat", "label_en": "Kick, snare and closed hat", "hint": "Each key is an independent sample; hear whether every trigger shares one envelope and filter setting", "hint_en": "Each key is an independent sample; hear whether every trigger shares one envelope and filter setting"}
```

In this drum loop each key triggers an independent sample, so you can hear whether triggers share one envelope and filter setting. It illustrates mapping and voice allocation, but this example alone cannot reveal stealing or first-note latency, because exposing those needs a dense chord or a large streaming sample with a comparison. Keep conclusions within what a demonstration can prove.

## Easy to get wrong

That a sampler has one playback engine; that voice count only affects loudness; that the filter is decoration.

More concretely, the first error is treating a sampler like a tape machine and never looking at the map and loop points, so the sample breaks at the ends of the keyboard with no clue where to start. The second is treating voice count as a volume knob and raising it when the sound thins, which does not fix stealing and only adds CPU load; voice count sets how many notes sound together, not loudness. The third is treating the filter as decoration and ignoring its two real jobs: removing transposition grit and shaping the attack through a time-varying cutoff. A related mistake is assuming more samples are always better, when a larger pool increases streaming and memory pressure; clear mapping and accurate loop points come first.

## Actionable steps

1. Build a minimal session with one drum sample and confirm each key triggers an independent sample, with no other instruments loaded.
2. Open the map and spread key and velocity zones across the whole keyboard, checking for gaps and overlaps.
3. Shape the envelope, setting attack just wide enough for the sample's own onset, then decay, sustain and release.
4. Make cutoff follow velocity and check that brightness changes continuously between soft and hard hits rather than stepping.
5. Find the densest bar, count simultaneous keys and set the voice count above that with headroom.
6. Sweep low to high, then test stealing with dense chords and fast repeated notes, recording what changed.

## A concrete case

Case one: a piano sample thins out in the high register. Check the map first to see whether the top keys exceed the sample zone and hit the transposition limit; then check whether the loop returns too early; only then consider whether cutoff follows velocity into too low a position.

Case two: the first note is occasionally late in a live set. That is preread length or disk speed, not envelope attack. Increase preread in the editing environment and retest, then confirm the samples live on fast enough storage.

Case three: layered hits sound uneven. Play each layer alone and check envelope starts; if one layer has extra attack time, move its start earlier and listen again for thickening.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Early notes cut off in a fast chord | Voice count and stealing policy | Voices below simultaneous keys | Reset voices from the densest passage with headroom |
| First note late in the low register | Streaming preread length | Preread too short or disk too slow | Increase preread, use faster storage, retest |
| Onset and transient cut | Envelope attack versus sample onset | Attack shorter than the sample's onset | Widen attack to contain the onset |
| Grit after transposition in high notes | Cutoff and velocity follow | Cutoff too high or not following | Make cutoff follow velocity and sweep again |
| Layers not aligned | Envelope starts of each layer | One layer has extra attack time | Align starts and listen as a whole |
| Timbre jumps at certain velocities | Velocity layer crossovers | Gaps or overlaps in key and velocity zones | Respread the map and smooth the crossovers |

Check map coverage first, then whether voices suffice, then envelopes and loop points, and only then filters and effects. When the map is wrong, every later tone decision sits on the wrong foundation.

## Exercises and acceptance

Exercise one: spread one drum sample across the whole keyboard, sweep every key and draw the key and velocity zone boundaries. You pass when you can say which sample each zone hits and identify at least one original gap or overlap.

Exercise two: deliberately set voices below the chord size and trigger stealing with dense chords. You pass when you can point out which voice was stolen, how its level changed, and raise voices until stealing stops.

Exercise three: set attack shorter than the sample onset and compare blind with the correct setting. You pass when you can hear the missing transient and explain why attack cannot be shorter than the sample's own onset.

With these done, a stranger's sampler should be approached by checking the map, then the voices, and only then the tone. If your first move is to touch the filter, return to the check table and start at the mapping row.

## Related entries

See also: [[glossary:sampler]], [[instrument:samplers]], [[instrument:drum-kit]].
:::

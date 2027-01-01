---
id: latency-budget
site: prod
cat: B5
title: 延迟预算
title_en: Latency Budget
summary: 输入、处理、输出三段延迟相加，决定演奏跟手与否。
summary_en: Input, processing and output buffers add up to a round-trip delay that decides whether playing feels immediate.
level: standard
tags: [延迟, 缓冲, 监听, 演奏]
tags_en: [latency, buffering, monitoring, performance]
alias: [延迟, 往返延迟, 监听延迟, round-trip latency]
links:
  - "[[glossary:latency]]"
  - "[[glossary:buffer-size]]"
  - "[[glossary:latency-compensation]]"
instances:
  - thesession-000083 | 里尔舞曲速度快、装饰音密，监听延迟一大就拖拍（C1）
  - groove-000000 | 138 BPM 的十六分音符间隔约 109 毫秒，往返延迟占多少一算便知（C1）
  - oga-000005 | 战斗曲切分重音多，边弹边听时延迟会让重音落到拍后（C1）
sources:
  - 缓冲、采样率与往返延迟的换算（音频接口厂商公开资料）。
  - 监听距离与声速的关系，参考声学惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
延迟不是一种音色问题，而是一笔可以计算、可以测量的时间预算。这一节把预算拆成三段，给出录音与混音两种场景下的起点设置，并用三首真实曲目练耳。

## 读者前提与学习目标

开始前你需要：一个能稳定运行的工程、一副监听耳机或音箱、一个可播放的真实鼓循环，以及愿意在录完之后重新测一次往返延迟的准备。你不必先掌握声学测量，但需要知道采样率与缓冲样点这两个名词。读完这一节，你应能回答四件事：延迟是什么、为什么它由三段相加、怎么在录制与播放两条路径上把它听出来、哪些看起来省事的设置反而把问题藏起来。学习目标是形成一句可执行的话：这一版工程在多少毫秒的往返延迟下，装饰音仍然跟手。

## 是什么：问题

按下琴键到听见声音，中间要经过输入缓冲、插件处理与输出缓冲。三段相加就是往返延迟，超过一二十毫秒，演奏者会觉得声音落在手后面。这里的“一二十毫秒”是经验起点，不是统一门槛：快速装饰音比缓慢长音更早暴露问题，耳机近距离监听与外放音箱的距离也会改变感知。把延迟当作一段可分配的时间，比把它当作某个插件的毛病更有用。预算一旦被某一段吃掉，其他两段就没有多少余量，演奏者会下意识提前触键来找齐，听感反而变得急促。

## 为什么：原理

缓冲按块处理，块大小除以采样率就是一块的时间。48 kHz 下 256 个样点约 5.3 毫秒，往返约 10.7 毫秒，加上转换器与驱动开销常到 15 到 20 毫秒。声学乐器本身也有延迟，钢琴击弦到出声、管风琴管道充气都要时间，监听距离每米约 2.9 毫秒。延迟是一笔预算。这些数字是计算示例，会随采样率、驱动与接口变化，换设备后要重新测。把三段分开看很重要：输入缓冲决定按下到进电脑，插件处理决定信号在电脑里走多久，输出缓冲决定从电脑到耳朵。软件面板显示的是设定值，不是实测值；驱动与转换器的开销不会写在缓冲大小那一栏里。声学延迟与监听距离属于同一笔预算的另一部分，离音箱远一点，等于在预算里多花了几毫秒。

## 做法与参数：怎么做

录音时把缓冲降到 64 到 128 个样点，混音时放宽到 256 到 512。能用硬件直接监听就绕开软件通路。测量实际往返延迟，不要只看设置面板。重插件用冻结或渲染。换接口后重新测。这些样点数是起点示例：录音追求跟手，混音追求稳定，两者共用一套设置必然互相迁就。硬件直接监听绕开的是软件往返，不等于零延迟，声学距离仍在。测量时用一个短脉冲或一次拍手，录进工程后量出时间差，比读面板可靠。重插件占的是处理段预算，冻结或渲染把它从实时路径移走，但冻结前要确认它没有依赖后续自动化。

```image
{"src":"assets/images/prod-latency-budget.svg","alt":"延迟预算的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Latency Budget: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 记录当前采样率、缓冲样点与接口型号，先算出一缓冲块的时间，作为基线。
2. 用拍手或短脉冲录一条测试轨，量出按下到听见的实测往返时间，与基线比较。
3. 录音前把缓冲降到起点范围，关闭非必要重插件，改用硬件直接监听。
4. 在目标曲目最密的装饰音处试录一段，听是否跟手；若仍拖，重复测而不是继续猜。
5. 混音阶段放宽缓冲，把重插件冻结或渲染，但仍保留一条未冻结备份。
6. 换接口、换驱动或换电脑后，从第一步重测一次，并把结果写进工程说明。

## 具体案例

第一个案例是 thesession-000083 的里尔舞曲：速度快、装饰音密，把缓冲从起点放宽一档，装饰音会先失去颗粒感，演奏者会开始抢拍。做法是只在这一段试录，不改动整首的设置。第二个案例是 groove-000000 的 138 BPM 放克鼓循环：以约 109 毫秒的十六分音符间隔为参照，往返延迟若占去其中相当一部分，切分听起来会往后坠。这个间隔是按 138 BPM 与四个十六分音符推算的示例，速度改变后要重算。第三个案例是 oga-000005 的战斗曲：切分重音多，边弹边听时延迟会让重音落到拍后。先在手机外放与耳机各听一次，因为监听距离改变了预算中的声学部分。三首曲目分别练装饰音、间隔与重音，合起来覆盖延迟的主要听感。

## 怎么听出来：听什么

在里尔舞曲的装饰音上听跟手程度，在 138 BPM 的放克鼓循环里数十六分音符的间隔，在战斗曲的切分重音上听重音是否落到拍后。延迟大时演奏者会不自觉赶拍，听起来反而更急。听的时候先固定监听音量，否则响度变化会被误读成时间变化。赶拍是一个陷阱：演奏者补偿了延迟，听者听到的是更急的节奏，于是问题被归咎于演奏而不是系统。把已录素材与现场监听交替听，就能区分这两者。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":138,"label":"138 BPM 的十六分音符","label_en":"Sixteenths at 138 BPM","hint":"每一格约 109 毫秒，往返延迟占几格一听便知","hint_en":"Each step is about 109 ms, so count how many steps the round trip eats"}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 录进去比监听慢半拍 | 监听路径与录音路径不同 | 用拍手测实测往返，检查是否开了硬件直接监听 | 实测值落在工程记录的预算内 |
| 播放时爆音 | 缓冲过小导致欠载 | 把缓冲从起点调大一档，关闭后台占用 | 连续播放一段不再爆音 |
| 换接口后更拖 | 驱动开销变化 | 重新测往返，不沿用旧数值 | 新数值写入工程说明 |
| 推子与旋钮响应迟钝 | 混音缓冲设得过大 | 录音与混音分别保存一套设置 | 操作跟手且无爆音 |
| 插件加完后声部错位 | 重插件未做延迟补偿 | 冻结或渲染重插件后重听 | 对齐后不再出现错位 |

## 哪里容易错：常见误解

缓冲越小越好，太小会欠载爆音。延迟不只影响录音，混音时推子与旋钮的响应也受影响。USB 麦克风不一定延迟大，取决于驱动与缓冲。延迟补偿只对齐已录素材，不能消除监听延迟。把这些误解连起来看，会发现它们都指向同一个习惯：只改设置、不测量。缓冲、驱动、接口与监听距离各自贡献一部分，任何单独一项都不能代表整体。把预算写在工程说明里，下一次出问题时才有比较的基准。

## 练习与验收标准

练习一：在同一采样率下分别用起点范围的小缓冲与大缓冲录一段装饰音，对齐后盲听，指出哪一段更跟手。练习二：测出自己系统的实测往返时间，再用十六分音符间隔算出它占几格，写成一句话。练习三：给一段含重插件的工程做冻结，确认冻结前后没有自动化错位。验收标准是：能说出三段延迟各自的来源；能给出一次实测数值并说明测量条件；能在录音与混音两种场景下分别给出一组起点设置；看到缓冲越小越好的说法时，能说明欠载的代价。四项都做到，这一节就算读完。

## 相关条目

进一步对照：[[glossary:latency]]、[[glossary:buffer-size]]、[[glossary:latency-compensation]]。
:::

::: en
Latency is not a tone problem but a time budget you can calculate and measure. This section splits that budget into three parts, gives starting points for tracking and mixing, and trains the ear with three real tracks.

## Reader prerequisites and learning goals

You need a stable session, headphones or monitors, a playable drum loop, and the willingness to measure the round trip again after recording. You do not need acoustic measurement skills, but you should know the terms sample rate and buffer size. By the end you should answer four questions: what latency is, why it is a sum of three parts, how to hear it on both the recording and playback paths, and which convenient settings actually hide the problem. The goal is one usable sentence: this session, at this measured round-trip time, still lets ornaments sit under the fingers.

## What it is: the problem

From key press to speaker, sound passes input buffering, plug-in processing and output buffering. They add up to a round-trip delay; past ten or twenty milliseconds, playing feels behind the hand. That ten-to-twenty-millisecond figure is a starting point, not a universal threshold: fast ornaments expose the problem earlier than slow sustained notes, and headphone monitoring versus a distant pair of monitors changes perception. Treating latency as an allocatable budget is more useful than blaming one plug-in. When one part eats the budget, the others have little room, and the player starts anticipating the beat, which sounds hurried rather than tight.

## Why: how it works

Buffers work in blocks; block size divided by sample rate gives one block's time. At 48 kHz, 256 samples last about 5.3 ms, so a round trip is about 10.7 ms, while converter and driver overhead push it to 15 or 20 ms. Acoustic instruments carry their own delay, and each metre of monitoring distance adds about 2.9 ms. Latency is a budget. These numbers are calculation examples and change with sample rate, driver and interface, so re-measure after any swap. The three parts matter separately: input buffering covers press to computer, plug-in processing covers time inside the computer, and output buffering covers computer to ear. The panel shows a setting, not a measurement; driver and converter overhead never appears in the buffer-size field. Acoustic delay and monitoring distance belong to the same budget, and stepping back from the monitors spends a few more milliseconds.

## Method and settings: how to do it

Drop the buffer to 64 or 128 samples when tracking and relax to 256 or 512 when mixing. Use hardware direct monitoring to bypass the software path. Measure the real round trip rather than trusting a settings panel, then re-measure after changing interfaces. Freeze or render heavy plug-ins. Those sample counts are starting examples: tracking needs immediacy, mixing needs stability, and one shared setting forces a compromise. Hardware direct monitoring bypasses the software round trip but is not zero latency, because acoustic distance remains. Measure with a short impulse or a handclap recorded into the session and read the time difference; that is more reliable than a panel. Heavy plug-ins spend the processing part of the budget; freezing or rendering moves them off the real-time path, but check first that they do not depend on later automation.

## Actionable steps

1. Record the sample rate, buffer size and interface model, then calculate one block's time as a baseline.
2. Record a handclap or short impulse and measure the real round trip; compare it with the baseline.
3. Before tracking, drop the buffer into the starting range, disable unnecessary heavy plug-ins and switch to hardware direct monitoring.
4. Record a short pass at the densest ornament of the target track and listen for immediacy; if it still drags, measure again rather than guessing.
5. For mixing, widen the buffer and freeze or render heavy plug-ins, but keep an unfrozen backup.
6. After changing interface, driver or computer, repeat step one and write the result into the session notes.

## A concrete case

The first case is the reel in thesession-000083: it is fast and ornament-heavy, and widening the buffer by one step from the starting point makes ornaments lose their grain first, after which the player begins to rush. Test only that passage rather than changing the whole session. The second is the 138 BPM funk loop in groove-000000: against a sixteenth-note spacing of about 109 ms, a round trip that eats a substantial part of it makes the groove feel behind. That 109 ms is an example derived from 138 BPM and four sixteenths, so recalculate if the tempo changes. The third is the battle track in oga-000005: with many syncopated accents, monitoring while playing pushes accents after the beat. Check it on a phone speaker and on headphones, because monitoring distance changes the acoustic part of the budget. The three tracks train ornaments, spacing and accents, covering the main ways latency is heard.

```image
{"src":"assets/images/prod-latency-budget-en.svg","alt":"延迟预算的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Latency Budget: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: what to listen for

On a reel, hear how ornaments sit under the fingers. In a 138 BPM funk loop, count the sixteenth-note spacing. Too much delay makes a player rush, which sounds hurried. Fix the monitoring level before listening, or a level change will be read as a timing change. Rushing is a trap: the player compensates for the delay, the listener hears a faster rhythm, and the fault is blamed on the performance rather than the system. Alternate between the recorded material and the live monitor to tell the two apart.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "s s s s s s s s s s s s s s s s", "bpm": 138, "label": "Sixteenths at 138 BPM", "label_en": "Sixteenths at 138 BPM", "hint": "每一格约 109 毫秒，往返延迟占几格一听便知", "hint_en": "Each step is about 109 ms, so count how many steps the round trip eats"}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Recording lands late against the monitor | Monitoring and recording paths differ | Measure a handclap and check direct monitoring | Measured value stays inside the documented budget |
| Dropouts during playback | Buffer too small, causing underruns | Raise the buffer one step from the start and close background load | A continuous passage plays without dropouts |
| Worse after an interface swap | Driver overhead changed | Re-measure instead of reusing old numbers | New value is written into the session notes |
| Faders and knobs feel sluggish | Mixing buffer set too large | Keep separate settings for tracking and mixing | Control response feels immediate with no dropouts |
| Parts shift after adding plug-ins | Heavy plug-ins lack delay compensation | Freeze or render them and listen again | No residual shift remains |

## Where it goes wrong: common misconceptions

Smaller buffers are not always better, because too small causes dropouts. Latency affects mixing too, in fader and knob response. A USB microphone is not necessarily slow; the driver and buffer matter. Delay compensation aligns recorded material but does not remove monitoring delay. Together these misconceptions point to one habit: changing settings without measuring. Buffer, driver, interface and monitoring distance each contribute a share, and no single item represents the whole. Writing the budget into the session notes gives you a reference the next time something goes wrong.

## Practice and acceptance criteria

Practice one: record an ornament with a small buffer and a large buffer at the same sample rate, align them, listen blind and say which feels tighter. Practice two: measure your own round trip, work out how many sixteenth notes it occupies, and write it as one sentence. Practice three: freeze a session with heavy plug-ins and confirm no automation drift before and after. Acceptance: you can name the source of each of the three parts; you can give one measured value with its conditions; you can give a starting setup for both tracking and mixing; and you can explain the cost of underruns when someone claims smaller is always better. All four mean this section is done.

## Related entries

See also: [[glossary:latency]], [[glossary:buffer-size]], [[glossary:latency-compensation]].
:::

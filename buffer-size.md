---
id: buffer-size
site: prod
cat: B5
title: 缓冲区大小
title_en: Buffer Size
summary: 块越大越省 CPU，延迟越高；块越小越跟手，越易爆音。
summary_en: A larger block saves CPU but adds delay, a smaller one feels immediate but risks dropouts.
level: standard
tags: [缓冲, CPU, 实时, 爆音]
tags_en: [buffer, CPU, real time, dropouts]
alias: [缓冲区, 缓冲大小, 块大小, buffer size, block size]
links:
  - "[[glossary:buffer-size]]"
  - "[[glossary:latency]]"
  - "[[glossary:monitoring]]"
instances:
  - groove-000010 | 鼓点时序参照；预先播放不测量实时输入延迟（C1） | Drum-event timing reference; scheduled playback does not measure live-input latency (C1)
  - giantmidi-001994 | 密集钢琴音型参照；缓冲大小不会自动改变文件内的连奏（C1） | Dense piano figures; buffer size does not automatically alter the file’s legato (C1)
  - thesession-000040 | 吉格舞曲的拍点与装饰音参照，不是不同缓冲设置的处理结果（C1） | Jig beats and ornaments, not renders using different buffer settings (C1)
sources:
  - "https://help.ableton.com/hc/en-us/articles/209070329-How-to-avoid-crackles-and-audio-dropouts"
  - "https://help.ableton.com/hc/en-us/articles/360010545559-How-Latency-Works"
  - 块大小与欠载的关系；音频接口与宿主公开文档是主要依据。
  - Pohlmann, Principles of Digital Audio, real-time processing sections.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
缓冲区大小是实时音频里少有的两难旋钮：调小了跟手但容易爆音，调大了稳定但反应迟钝。理解它只影响处理块的时长、而不等于整条链路的延迟，是正确使用这个旋钮的第一步。

## 读者前提与学习目标

读这一条前，应已知道音频以样点为单位按固定采样率流动，也明白播放一段已排好的 MIDI 与实时演奏是两回事。不必懂驱动内部实现，但要能区分缓冲块时长和总监听延迟。读完应能做到：换算给定采样率下某个块长的时长；用实际演奏而不是预排 MIDI 测试跟手程度；在稳定性和延迟之间找到适合当前任务的设置。相关术语可回查 [[glossary:buffer-size]]、[[glossary:latency]] 与 [[glossary:monitoring]]。

## 问题

声卡按块工作，一块填满才处理。块大省 CPU 但反应慢，块小跟手但容易断，缓冲区大小就是两者之间的旋钮。

这个旋钮的难点是它没有一个对所有电脑都正确的位置。同一设置在一台机器上流畅，在另一台上可能爆音，因为 CPU 负载、驱动质量和插件数量都不同。把它当成需要随任务调整的起点，而不是一次设好永远不动的数值，才符合实际工作方式。

## 原理

单个缓冲块的时长等于样点数除以采样率。48 kHz 下，64 样点约为 1.33 ms，1024 样点约为 21.33 ms；这不是整条监听链路的总延迟。输入与输出缓冲、转换器、驱动和带前瞻的插件还会增加时间。实时处理来不及交付下一块数据时，可能出现爆音或中断。

换算关系是起点而非固定结论：块长除以采样率得到这一块的时长，但总延迟还要加上输入和输出两侧的缓冲、转换器延迟、驱动开销以及带前瞻的插件。一个带大量前瞻的压缩器可能比缓冲本身贡献更多延迟。实时处理的 deadline 是下一块必须交付的时刻，CPU 或总线来不及就会欠载，表现为爆音或短暂停顿；这些事件的间隔不一定等于一个缓冲周期，所以不能靠数爆音次数精确反推块长。

```image
{"src":"assets/images/prod-buffer-size.svg","alt":"缓冲区大小的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Buffer Size: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 确认接口驱动已安装并选对设备，先排除驱动层面的问题。
2. 从接口支持的较小块开始，边演奏边观察是否稳定。
3. 若出现爆音，逐档增大块长，每次都重新测试同一段演奏。
4. 用实际键盘或录音输入测试跟手程度，不用预排 MIDI 代替。
5. 记录 DAW 报告的总延迟与爆音次数，作为下次调整的基线。
6. 需要更低延迟但当前块已不稳时，冻结重插件、检查后台负载，再回来调块长。

## 参数与做法

从接口支持的较小块开始，边演奏边观察是否稳定，再逐档增大。64–128 样点可作为录音时的试验起点，不是所有电脑都能稳定使用；混音不需实时跟手时可放宽。冻结重插件、检查驱动和后台负载，往往比一直改数值更有效。离线导出不必服从声卡的实时缓冲设置，取决于 DAW 的渲染实现。

64–128 样点是录音场景的起点，不是保证：在负载重的工程里，可能需要加大到更大块才稳定。混音阶段没有实时演奏的压力，把块调大换取稳定是合理的。冻结重插件和关闭后台负载常被低估，它们解决的是欠载的根因，而调大块长只是提高容错。离线导出属于另一套机制，由 DAW 的渲染实现决定，不必也不该服从声卡的实时缓冲设置；把两者混为一谈会导致导出设置错误。

## 具体案例

groove-000010 是鼓点时序参照，适合用来看鼓的拍点是否清楚，但预先播放不能测量实时输入延迟。它提醒我们：要测跟手程度，必须有真实的演奏输入和返回声音，而不是听一段排好的节奏。

giantmidi-001994 是密集钢琴音型参照，缓冲大小不会自动改变文件内的连奏；拿它来比较不同缓冲设置，只会得到相同的结果。thesession-000040 是吉格舞曲的拍点与装饰音参照，不是不同缓冲设置的处理结果，因此也不能拿来证明某个块长更好。三条素材都是真实条目，用途是练习听拍点和装饰音，不是充当延迟测试的证据。

## 听什么

用实际键盘或录音输入测试跟手程度，单纯播放已经排好的 MIDI 不能说明演奏延迟。再用同一工程逐档改变缓冲，记录爆音次数和 DAW 报告的总延迟。爆音通常与调度、驱动或瞬时负载有关，不保证以一个缓冲块的周期出现。

测试时让演奏者连续弹一段有明确重拍的节奏，听的是自己声音返回的及时感，而不是素材本身的节奏好不好。下面这段连续短击用来练听击打之间的时间关系，它并没有改变音频接口缓冲；缓冲延迟必须用实际演奏输入与返回声音来测量。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":120,"label":"连续短击","label_en":"Repeated short attacks","hint":"听短击的节奏关系。这里没有改变音频接口缓冲；缓冲延迟要用实际演奏输入与返回声音测量。","hint_en":"Listen to attack timing. This block does not change the audio-interface buffer; measure buffer latency using live input and returned sound."}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 监听有明显延迟，演奏跟不上 | 缓冲是否设得过小、是否经软件监听 | 适度增大块，或改用接口直接监听 |
| 连续爆音 | 块长、CPU 负载、后台程序、驱动 | 逐档增大块，冻结重插件，更新驱动 |
| 加大缓冲后以为音质变好 | 是否真的在比较音质 | 缓冲只影响延迟和稳定性，不提升音质 |
| 把缓冲当硬盘缓存处理 | 概念是否混淆 | 回到处理块的定义，别去调磁盘缓存 |
| 播放预排 MIDI 判断延迟 | 是否用了实时输入 | 换成实际演奏输入与返回声音测量 |
| 离线导出也被爆音困扰 | 导出是否沿用了实时缓冲设置 | 按 DAW 渲染实现单独设置导出 |

## 常见误解

缓冲区是硬盘缓存，其实它属于音频接口的处理块。加大缓冲不提升音质，只降低爆音概率。爆音不一定是声卡坏了，也可能是驱动或插件。所有实时音频都要经过它，不只 MIDI。

还有一种误解认为爆音有固定周期，可以靠计数精确推出缓冲时长；实际上爆音取决于调度、驱动和瞬时负载，间隔并不稳定。也有人把 DAW 报告的总延迟当成缓冲时长本身，忽略了转换器、驱动和插件前瞻的贡献，结果在别处调了半天却没动真正的问题。

## 练习与验收标准

做三个练习。第一，在 48 kHz 下换算 64、128、256、1024 样点的块时长，写成一张小表，确认自己理解块长与采样率的关系。第二，用同一工程从较小块逐档往上试，每档录一段实际演奏，记录爆音次数和 DAW 报告的总延迟，找出稳定的起点。第三，冻结一个重插件，比较冻结前后同一块长是否更稳，确认负载的作用。

验收标准是：能说清缓冲块时长与总监听延迟的区别；能用实际演奏而不是预排 MIDI 测出跟手程度；能在延迟与稳定性之间为录音和混音分别给出不同的设置理由。做到这三点，缓冲设置就从盲调数字变成了有依据的选择。
:::

::: en
Buffer size is one of the few genuine two-way knobs in real-time audio: smaller feels immediate but risks dropouts, larger is stable but sluggish. Understanding that it changes only the processing block's duration — not the whole monitoring path — is the first step to using it well.

```image
{"src":"assets/images/prod-buffer-size-en.svg","alt":"缓冲区大小的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Buffer Size: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that audio flows as samples at a fixed rate, and that playing a pre-sequenced MIDI file differs from performing live. You need not know driver internals, but you should separate block duration from total monitoring latency. By the end you should be able to: convert a block length to milliseconds at a given rate; test responsiveness with real playing rather than pre-arranged MIDI; and find a setting that suits the task between stability and latency. Revisit [[glossary:buffer-size]], [[glossary:latency]] and [[glossary:monitoring]] for terminology.

## The question

An interface works in blocks, processing only when one fills. A large block saves CPU but reacts slowly; a small one feels immediate but breaks up.

The difficulty is that no setting is right for every computer. The same value runs smoothly on one machine and drops out on another because CPU load, driver quality and plug-in count all differ. Treat it as a starting point to adjust per task, not a number set once and forgotten.

## How it works

One buffer lasts its sample count divided by sample rate: about 1.33 ms for 64 samples at 48 kHz, or 21.33 ms for 1024. That is not the total monitoring delay. Input and output buffers, converters, drivers and look-ahead plug-ins add time. Missing a real-time processing deadline can cause clicks or dropouts.

The conversion is a starting point, not a fixed conclusion: block length over sample rate gives that block's duration, but total latency adds input and output buffering, converter delay, driver overhead and look-ahead plug-ins. A compressor with heavy look-ahead may contribute more than the buffer itself. The real-time deadline is when the next block must be delivered; if the CPU or bus cannot keep up, underruns appear as clicks or brief gaps. Their spacing need not equal one buffer period, so you cannot infer block length precisely by counting dropouts.

## Actionable steps

1. Confirm the interface driver is installed and the right device selected, ruling out driver-level problems first.
2. Start with a small block the interface supports, play through the session and watch for stability.
3. If dropouts appear, increase the block step by step, replaying the same passage each time.
4. Test responsiveness with a real keyboard or recording input, not pre-arranged MIDI.
5. Log the DAW's reported total latency and dropout count as a baseline for next time.
6. When you need lower latency but the current block is unstable, freeze heavy plug-ins and check background load before adjusting again.

## Settings and practice

Start with a small supported block, play through the session, and increase it if stability suffers. A 64–128-sample tracking buffer is a trial starting point, not a guarantee for every computer. Mixing can tolerate more delay. Freeze heavy plug-ins and check drivers and background load. Offline rendering may use a different processing scheme and need not follow the interface's real-time buffer setting.

The 64–128 range is a starting point for tracking, not a promise: in a heavy session you may need a larger block to stay stable. Mixing has no live playing pressure, so a larger block for stability is reasonable. Freezing plug-ins and closing background load are underrated because they address the cause of underruns, while raising the block only buys tolerance. Offline export belongs to a different mechanism decided by the DAW's renderer; it should not follow the interface's real-time buffer, and confusing the two leads to wrong export settings.

## Concrete cases

groove-000010 is a drum-timing reference, useful for seeing whether the beats are clear, but scheduled playback cannot measure live-input latency. It reminds us that responsiveness must be tested with real playing input and returned sound, not a pre-arranged rhythm.

giantmidi-001994 is a dense piano figure, and buffer size does not automatically change the file's legato; comparing buffer settings on it yields the same result. thesession-000040 is a jig's beats and ornaments, not renders at different buffer settings, so it cannot prove one block length is better. All three are real entries, useful for practising beat and ornament listening, not as evidence about latency.

## What to listen for

Test responsiveness with a keyboard or live recording input; playing a pre-sequenced MIDI file does not measure playing latency. Change the buffer one step at a time in the same session and record dropout count and reported overall latency. Dropouts can depend on scheduling, drivers and load spikes; their spacing need not equal one buffer period.

Have the player run a passage with clear downbeats and listen for how promptly your own sound returns, not whether the material's rhythm is good. The repeated short attacks below train listening to timing between hits; they do not change the audio-interface buffer, which must be measured with live input and returned sound.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s s s s s s s s s","bpm":120,"label":"Repeated short attacks","label_en":"Repeated short attacks","hint":"Listen to attack timing. This block does not change the audio-interface buffer; measure buffer latency using live input and returned sound.","hint_en":"Listen to attack timing. This block does not change the audio-interface buffer; measure buffer latency using live input and returned sound."}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Audible monitoring delay, player cannot keep up | Buffer too small, software monitoring route | Increase the block moderately, or use direct monitoring |
| Repeated dropouts | Block length, CPU load, background programs, driver | Increase the block stepwise, freeze heavy plug-ins, update driver |
| Bigger buffer mistaken for better sound | Whether sound quality was actually compared | Buffer affects latency and stability, not quality |
| Buffer treated as a disk cache | Conceptual confusion | Return to the processing-block definition; do not tune disk cache |
| Latency judged from pre-arranged MIDI | Whether live input was used | Measure with real playing input and returned sound |
| Offline export still drops out | Whether export inherited the real-time buffer | Set export separately per the DAW's renderer |

## Common misconceptions

A buffer is not a disk cache but the processing block of the interface. Raising it does not improve quality, only the odds against dropouts. Clicks may come from drivers or plug-ins, not a broken one. Every real-time audio path uses it, not only MIDI.

Another misconception assumes dropouts have a fixed period so block length can be inferred by counting them; in practice they depend on scheduling, drivers and load spikes. Some also take the DAW's reported total latency as the buffer itself, ignoring converters, drivers and plug-in look-ahead, then spend effort adjusting the wrong thing.

## Exercises and acceptance criteria

Run three exercises. First, at 48 kHz convert 64, 128, 256 and 1024 samples to milliseconds in a small table to confirm the link between block length and rate. Second, in one session step from a small block upward, record a live passage at each step, log dropouts and reported latency, and find a stable starting point. Third, freeze one heavy plug-in and see whether the same block becomes more stable, confirming the role of load.

The acceptance criteria are these: you can state the difference between block duration and total monitoring latency; you can measure responsiveness with real playing rather than pre-arranged MIDI; and you can give different setting rationales for tracking and mixing. Reach that point and buffer setting turns from blind number-twiddling into an informed choice.
:::

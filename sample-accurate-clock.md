---
id: sample-accurate-clock
site: prod
cat: B2
title: 采样精度时钟
title_en: Sample-Accurate Clock
summary: 音频事件落在采样格上，精度远高于 MIDI 时钟。
summary_en: Audio events land on the sample grid, far more precisely than any MIDI clock.
level: standard
tags: [音序, 时钟, 采样率, 同步]
tags_en: [sequencing, clock, sample rate, sync]
alias: [采样精度, 采样时钟, 采样级对齐, sample accurate, sample clock, sample accuracy]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:automation]]"
  - "[[glossary:midi-protocol]]"
instances:
  - groove-001104 | 迪斯科电子鼓组，四拍位置按网格排列
  - groove-000664 | 新奥尔良鼓循环，底鼓与军鼓的叠层关系清楚
  - atepp-002441 | 钢琴演奏的速度与力度连续变化，适合观察网格外的偏差
sources:
  - 采样间隔与 MIDI 消息传输时间的换算；数字音频与 MIDI 规范是主要依据。
  - 叠层对齐与采样级淡化的做法——依据来自混音工程惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
音频的每一次采样都由采样时钟定位，事件落在哪一个采样点，决定了它有多准。

## 要解决的事

两条同样的底鼓叠在一起，若起点差了几个采样，低频会互相抵消。MIDI 的时间精度比采样网格粗得多，靠它对齐只能做到毫秒级。

## 工作方式

四十四点一千赫兹下，一个采样间隔是二十二点七微秒。音频事件按采样格调度，自动化曲线也按采样点写入。MIDI 一个三字节消息在三十一点二五千波特下要占近一毫秒，多个消息还会排队。

## 旋钮与做法

让音频接口提供主时钟；叠层音色用采样级对齐，放大波形看第一个峰；淡入淡出写到采样级，避免阶梯噪声；缓冲区只影响监听延迟，不改变网格精度；需要精确对齐时先渲染再微调。

## 耳朵要抓的点

叠层底鼓发闷或发薄，常是相位差而不是音色差。把其中一轨前后移动一个采样，低频的厚度会立刻变化。

## 容易弄错的

提高采样率不能消除 MIDI 抖动；减小缓冲区也不会让 MIDI 消息更准。采样精度描述的是音频网格，不是所有输入的时间质量。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"s s s s s s s s","bpm":120,"label":"采样网格上的短脉冲","label_en":"Short pulses on the sample grid","hint":"每一击都落在同样的采样位置","hint_en":"Every hit lands on the same sample position"}
```

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道数字音频把声音切成一串采样，也知道 MIDI 传的是事件消息而不是声音本身，不必先学时钟电路。你要先分清三件事：采样时钟给每个采样定位，音频事件按采样格调度，MIDI 的时间精度比采样网格粗得多。学完应该能回答三个问题：为什么两条底鼓叠起来会抵消，采样精度描述的是什么，以及怎样用采样级对齐解决叠层发闷。下面的赫兹、微秒与毫秒数只是起点和示例，用来建立尺度感，不是固定配方；真正的判断要回到你自己的工程。本节之后的所有判据都围绕三条线：事件是否落在同一采样格、叠层是否相位对齐、缓冲区是否被误当成精度。把提高采样率换成让事件落在同一格，是这一节最重要的转变。

## 为什么这些判据成立

音频的每一次采样都由采样时钟定位，事件落在哪一个采样点决定了它有多准。两条同样的底鼓叠在一起，若起点差了几个采样，低频会互相抵消；四十四点一千赫兹下一个采样间隔是二十二点七微秒，几个采样就足以让低频相位错位。MIDI 一个三字节消息在三十一点二五千波特下要占近一毫秒，多个消息还会排队，所以靠它对齐只能做到毫秒级，远粗于采样网格。音频事件按采样格调度、自动化曲线也按采样点写入，是因为转换器只认采样边界；让音频接口提供主时钟，是为了让所有设备共享同一个时间基准。放大波形看第一个峰做采样级对齐、淡入淡出写到采样级避免阶梯噪声，是因为波形与包络都存在于采样格上；缓冲区只影响监听延迟、不改变网格精度，是因为缓冲是数据搬运的块大小而不是时间分辨率。提高采样率不能消除 MIDI 抖动、减小缓冲区也不会让 MIDI 消息更准，是因为采样精度描述的是音频网格，不是所有输入的时间质量。需要精确对齐时先渲染再微调，是把浮点事件固化到采样格后再做最后修正。这些判据之所以成立，是因为它们把对齐问题定位到了采样这一层，而不是笼统地说时间不准。

```image
{"src":"assets/images/prod-sample-accurate-clock.svg","alt":"采样精度时钟的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample-Accurate Clock: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 让音频接口提供主时钟，起点是所有设备共享同一时间基准，再检查是否有设备试图做主。
2. 叠层音色用采样级对齐，起点是放大波形看第一个峰，不要靠听感估计。
3. 淡入淡出写到采样级，起点是避免阶梯噪声，听边缘是否干净。
4. 确认缓冲区只影响监听延迟，起点是不要用它来改善对齐精度。
5. 需要精确对齐时先渲染再微调，起点是把事件固化到采样格后再做最后修正。
6. 回到本页 audiolab，听每一击都落在同样的采样位置；若你能听出叠层底鼓发闷来自相位差而不是音色差，这套判据已经可用。

## 具体案例

示例一：groove-001104 是迪斯科电子鼓组，四拍位置按网格排列；用 audiolab 的短脉冲先记住落在同一采样位置的感觉，再对照鼓组听叠层是否发闷。示例二：groove-000664 是新奥尔良鼓循环，底鼓与军鼓的叠层关系清楚；把其中一轨前后移动一个采样，听低频厚度是否变化。示例三：atepp-002441 是钢琴演奏的速度与力度连续变化，适合观察网格外的偏差；重点听人为演奏的微小时间偏移，与采样格上的事件形成对比。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，赫兹与微秒都只是起点，结论必须来自你自己的工程。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 叠层底鼓发闷或发薄 | 起点差几个采样，相位抵消 | 放大波形看第一个峰，做采样级对齐 |
| 靠 MIDI 对齐仍不准 | MIDI 消息本身有毫秒级延迟 | 改用音频事件在采样格上对齐 |
| 淡入淡出有阶梯噪声 | 淡化没写到采样级 | 把淡化精度设到采样级 |
| 提高采样率后仍抖动 | 抖动来自 MIDI，不在采样网格 | 不要把采样率当成 MIDI 精度旋钮 |
| 改缓冲区想改善精度 | 缓冲只影响监听延迟 | 回到波形对齐，不动缓冲 |
| 自动化听着跳 | 自动化点不在采样格上 | 检查自动化是否按采样点写入 |

## 练习与验收标准

练习一：叠两条相同底鼓，在对齐与错开几个采样时各听一次。验收：能说明发闷来自相位抵消而不是音色。练习二：在波形上放大第一个峰，做一次采样级对齐。验收：能指出对齐前后低频厚度的变化。练习三：分别改动采样率与缓冲区，判断它们是否改变 MIDI 时间精度。验收：能说明采样精度描述的是音频网格，不是所有输入。三项全过，才说明你能把采样精度当成可验证的对齐工具，而不是一个越高越好的数字。

## 相关条目

进一步对照：[[glossary:sample-rate]]、[[glossary:automation]]、[[glossary:midi-protocol]]。
:::

::: en
Every audio sample is placed by the sample clock, and which sample an event lands on decides how precise it is.

```image
{"src":"assets/images/prod-sample-accurate-clock-en.svg","alt":"采样精度时钟的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample-Accurate Clock: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem to solve

Two identical kicks stacked with a start difference of a few samples cancel low frequencies. MIDI timing is far coarser than the sample grid, so aligning with it only reaches the millisecond range.

## The working principle

At forty-four point one kilohertz one sample lasts twenty-two point seven microseconds. Audio events and automation points are scheduled on the sample grid. A three-byte MIDI message takes nearly a millisecond at thirty-one point two five kilobaud, and messages queue behind each other.

## Settings and practice

Let the audio interface supply the master clock. Align layered sounds at sample level by zooming into the first peak, and write fades at sample resolution to avoid stair-step noise. Buffer size changes monitoring latency, not grid precision. Render before fine alignment when precision matters.

## What the ear catches

A stacked kick that sounds dull or thin is often a phase difference, not a timbre difference. Nudge one track by a single sample and the low end changes at once.

## Common misunderstandings

A higher sample rate does not remove MIDI jitter, and a smaller buffer does not make MIDI messages more accurate. Sample accuracy describes the audio grid, not the timing quality of every input.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "s s s s s s s s", "bpm": 120, "label": "Short pulses on the sample grid", "label_en": "Short pulses on the sample grid", "hint": "每一击都落在同样的采样位置", "hint_en": "Every hit lands on the same sample position"}
```

## Prerequisites and learning goals: what this is

Before reading, you only need to know that digital audio cuts sound into a string of samples and that MIDI carries event messages rather than sound itself; no clock circuitry is required. Separate three things first: the sample clock locates every sample, audio events are scheduled on the sample grid, and MIDI timing is far coarser than that grid. By the end you should answer three questions: why two stacked kicks cancel, what sample accuracy actually describes, and how sample-level alignment fixes a dull stack. The hertz, microseconds and milliseconds below are starting points and examples for a sense of scale, not fixed recipes; real judgement returns to your own project. Every criterion that follows turns on three lines: whether events land on the same sample, whether layers are phase-aligned, and whether the buffer is mistaken for precision. Replacing "raise the sample rate" with "land events on the same sample" is the most important shift in this section.

## Why these criteria hold

Every audio sample is placed by the sample clock, and which sample an event lands on decides its precision. Two identical kicks stacked with a start difference of a few samples cancel low frequencies; at forty-four point one kilohertz a sample lasts twenty-two point seven microseconds, and a few samples are enough to put the low end out of phase. A three-byte MIDI message takes nearly a millisecond at thirty-one point two five kilobaud and messages queue behind one another, so aligning with MIDI only reaches the millisecond range, far coarser than the sample grid. Audio events and automation points are scheduled on the sample grid because the converter only recognises sample boundaries; letting the audio interface supply the master clock gives all devices one time reference. Zooming into the first peak for sample-level alignment and writing fades at sample resolution avoids stair-step noise because waveforms and envelopes live on the sample grid; the buffer only changes monitoring latency, not grid precision, because it is the block size for moving data rather than a time resolution. Raising the sample rate cannot remove MIDI jitter and a smaller buffer cannot make MIDI messages more accurate, because sample accuracy describes the audio grid, not the timing quality of every input. Rendering before fine alignment fixes floating-point events onto the grid before the last correction. These criteria hold because they locate alignment at the sample layer rather than saying vaguely that the timing is off.

## Executable steps: how to hear it

1. Let the audio interface supply the master clock, starting so all devices share one time reference, then check that no device is trying to become master.
2. Align layered sounds at sample level, starting by zooming into the first peak rather than estimating by ear.
3. Write fades at sample resolution, starting by avoiding stair-step noise and listening for clean edges.
4. Confirm the buffer only affects monitoring latency, starting by not using it to improve alignment precision.
5. Render before fine alignment when precision matters, starting by fixing events onto the grid before the last correction.
6. Return to the audiolab on this page and hear that every hit lands on the same sample position. If you can hear that a dull stacked kick comes from phase difference rather than timbre, the criteria are working.

## A concrete case

Case one, groove-001104: a disco electronic kit with four-on-the-floor hits on the grid. Memorise the feel of hits landing on one sample position with the audiolab's short pulses, then compare the kit and hear whether the stack sounds dull. Case two, groove-000664: a New Orleans drum loop with a clear kick-to-snare stack; nudge one track by a single sample and hear whether the low end changes weight. Case three, atepp-002441: a piano performance with continuous tempo and dynamic change, ideal for observing deviations outside the grid; listen for the small human time shifts against events on the sample grid. All three are in this page's instance list and can be re-listened to in the library; no figures beyond what can be heard are given, hertz and microseconds are starting points only, and the conclusion must come from your own project.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Stacked kick dull or thin | Start differs by a few samples and phases cancel | Zoom into the first peak and align at sample level |
| MIDI alignment still inaccurate | MIDI messages themselves carry millisecond delay | Move alignment to audio events on the sample grid |
| Stair-step noise in fades | Fades not written at sample resolution | Set fade precision to the sample level |
| Jitter remains after raising the rate | Jitter comes from MIDI, not the sample grid | Do not treat sample rate as a MIDI precision knob |
| Buffer changed to improve precision | The buffer only affects monitoring latency | Return to waveform alignment and leave the buffer alone |
| Automation sounds jumpy | Automation points are not on the sample grid | Check that automation is written at sample points |

## Exercises and acceptance criteria

Exercise one: stack two identical kicks and listen aligned and a few samples apart. Pass: you can say that dullness comes from phase cancellation rather than timbre. Exercise two: zoom into the first peak in the waveform and perform a sample-level alignment. Pass: you can point out the change in low-end weight before and after. Exercise three: change the sample rate and the buffer separately and decide whether either changes MIDI timing precision. Pass: you can explain that sample accuracy describes the audio grid, not every input. Pass all three and you can treat sample accuracy as a verifiable alignment tool rather than a number that is always better when higher.

## Related entries

See also: [[glossary:sample-rate]], [[glossary:automation]], [[glossary:midi-protocol]].
:::

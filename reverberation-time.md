---
id: reverberation-time
site: prod
cat: A5
title: 混响时间 RT60
title_en: Reverberation Time (RT60)
summary: RT60 描述房间衰减快慢，是判断录音与混音空间的基准。
summary_en: RT60 describes how fast a room decays and is the baseline for judging recording and mixing spaces.
level: standard
tags: [混响时间, RT60, 临界距离, 声学测量, 衰减]
tags_en: [reverberation time, RT60, critical distance, acoustic measurement, decay]
alias: [混响时间, 残响时间, RT60, reverberation time, decay time]
links:
  - "[[glossary:reverb]]"
  - "[[glossary:absorption]]"
  - "[[glossary:room-treatment]]"
  - "[[glossary:monitoring]]"
instances:
  - cyberhymnal-000785 | 持续和弦与停顿可作房间重放练习；量化衰减需测量信号与脉冲响应 | Chords and pauses support room playback practice; quantitative decay requires measurement signals and impulse responses
  - atepp-000369 | 可用钢琴断句作听感参考，勿把音源或踏板尾音直接计为房间 RT60 | Piano phrasing is a listening reference; do not count source or pedal decay directly as room RT60
  - essen-000191 | 短句可用于辨认停顿后的残响，房间衰减测量仍需覆盖目标频段 | A short phrase helps identify residual reverb; room measurements still require coverage of the target frequency bands
sources:
  - Everest, F. Alton，Master Handbook of Acoustics（McGraw-Hill）— 混响时间与临界距离章节核对，未引用
  - Newell, Philip，Recording Studio Design（Focal Press）— 控制室衰减目标章节核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题

同一套鼓，在小房间录得像纸盒，在大厅里却拖成一片；混音时加多少混响都不对。问题常不在效果器，而在房间的衰减时间。

## 物理或房间

混响时间按频带描述声能衰减，常以衰减60 dB的等效时间表示。实际测量可能从较短的有效衰减区间外推，需满足信噪比和测量规范。Sabine公式适用于一定扩散声场等假设，小房间的低频常由离散模态主导，不能只用一个宽带RT60数字评价。临界距离描述直达与混响能量相当的区域，并不是越过后音色突然改变的边界。

## 做法与判断

用合适的测量声源和分析方法，在多个位置检查各频带衰减与早期反射。拍手只适合发现明显回声，不足以可靠测量低频。是否使用吸收、扩散或改变位置，应由测量和用途决定；不能把“低频陷阱→反射点→后墙扩散”当所有房间的施工顺序。

## 听什么

主观听音可记录停顿后的尾音、语音清晰度和位置差异，但播放音色自身的混响、扬声器与房间会共同影响结果。需要比较房间时固定音源、播放电平和位置；不要把某个MIDI音色的长尾直接当作房间RT60。

## 常见误解

RT60 不是一个数，它随频率变化，单个数字会掩盖低频问题。混响长不一定坏，教堂与大厅需要长混响。地毯只吸高频，不能解决低频拖尾。

```audiolab
{"type":"instrument","gm":"Timpani","synth":"struck","phrase":["D2","A2","D3"],"label":"鼓声尾音与房间尾音","label_en":"Instrument decay and room decay","hint":"鼓音源自身有尾音，播放它只能作房间听感参考；测 RT60 请使用合适激励、测量麦克风及分频段衰减分析。","hint_en":"The drum source has its own decay, so playback is only a room-listening reference. Measure RT60 with suitable excitation, a measurement mic and band-limited decay analysis."}
```

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道声音在房间里会反射、反射会随距离衰减，也知道拍手能听出回声，不必先学统计声学。你要先分清三件事：RT60 是按频带描述的衰减量，临界距离是直达与混响能量相当的位置，测量与听感是两回事。学完应该能回答三个问题：为什么一个宽带数字不够评价房间，拍手为什么测不了低频，以及怎样从停顿后的尾音判断房间是否需要处理。下面的赫兹、毫秒与分贝数只是起点和示例，用来建立尺度感，不是固定配方；真正的判断要回到你自己的房间与用途。本节之后的所有判据都围绕三条线：衰减是否随频率变化、测量是否满足信噪比与方法要求、听感是否被音源自身的尾音误导。把房间好不好换成各频段的衰减是多少，是这一节最重要的转变。

## 为什么这些判据成立

混响时间按频带描述声能衰减，常以衰减 60 dB 的等效时间表示；实际测量可能从较短的有效衰减区间外推，但必须满足信噪比和测量规范，否则外推出来的数字不可信。Sabine 公式假设扩散声场等条件，小房间的低频常由离散模态主导，所以一个宽带 RT60 会掩盖真正的问题；同一套鼓在小房间像纸盒、在大厅拖成一片，正是低频模态与长尾巴的不同表现。临界距离描述直达与混响能量相当的区域，不是越过后音色突然改变的边界，所以不能把麦克风放在某条线上就指望音色跳变。拍手只适合发现明显回声，因为它的能量集中在中高频、持续时间太短，不足以可靠测出低频衰减；测量要用合适的声源与分析方法，在多个位置检查各频带衰减与早期反射。是否使用吸收、扩散或改变位置，应由测量和用途决定，因为教堂与大厅需要长混响，长混响不一定坏；地毯只吸高频，不能解决低频拖尾。播放音色自身的混响、扬声器与房间会共同影响听感，所以比较房间时要固定音源、播放电平和位置，不能把某个 MIDI 音色的长尾直接当作房间 RT60。这些判据之所以成立，是因为它们把主观的尾巴感受拆成了按频带、有信噪比要求、可复现的测量动作。

```image
{"src":"assets/images/prod-reverberation-time.svg","alt":"混响时间 RT60 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Reverberation Time (RT60): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 明确用途，起点是判断房间用于录音还是监听，以及是否需要长混响，再决定目标衰减。
2. 用合适的测量声源和分析方法，起点是在多个位置检查各频带衰减与早期反射，而不是只测一个点。
3. 确认外推满足信噪比和测量规范，起点是检查有效衰减区间是否足够长，不满足就重测而不是相信读数。
4. 用拍手只做回声筛查，起点是听有没有明显回声，不把拍手结果当成低频 RT60。
5. 主观听音记录停顿后的尾音、语音清晰度和位置差异，起点是固定音源、播放电平和位置后再比较房间。
6. 回到本页 audiolab，注意鼓音源自身有尾音，播放它只能作房间听感参考；若你能分清音源尾音与房间尾音，这套判据已经可用。

## 具体案例

示例一：cyberhymnal-000785 的持续和弦与停顿可作房间重放练习；用 audiolab 的定音鼓短音先记住音源自身的衰减，再在房间里重放，听停顿后还剩多少房间尾巴，量化衰减仍须测量信号与脉冲响应。示例二：atepp-000369 的钢琴断句可作听感参考；重点听断句之间停顿的尾音是否均匀，不要把音源或踏板尾音直接计为房间 RT60。示例三：essen-000191 的短句可用于辨认停顿后的残响，但房间衰减测量仍需覆盖目标频段；先在多个位置听位置差异，再用扫频确认低频是否明显更长。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，赫兹与毫秒都只是起点，结论必须来自你自己的房间与测量。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 只有一个宽带数字 | 用单一 RT60 掩盖了频率差异 | 改按频带报告衰减，重点看低频 |
| 拍手测不出低频问题 | 拍手能量集中在中高频 | 改用合适激励与分频段衰减分析 |
| 读数忽大忽小 | 信噪比不足或外推区间太短 | 重测并确认有效衰减区间满足规范 |
| 同一房间结论随位置变 | 模态主导或测量点太少 | 在多个位置测，不要单点下结论 |
| 误把音源尾音当房间 | MIDI 音色自带混响 | 固定音源与电平，或改用测量信号 |
| 处理后高频干净但低频仍拖 | 只用薄吸声材料 | 低频需要厚结构或专门设计，并复核用途 |

## 练习与验收标准

练习一：在同一房间用拍手与持续和弦各听一次，写出停顿后尾音的差别。验收：能分清音源尾音与房间尾音，不把前者当成 RT60。练习二：在三个位置听同一段语音，记录清晰度与位置差异。验收：能说明为什么单点结论不可靠。练习三：给定一个宽带 RT60 数字，列出它无法回答的两个频带问题。验收：能指出低频模态与外推信噪比这两个盲点。三项全过，才说明你能把 RT60 当成按频带、有测量前提的判据，而不是一个好听或不好听的形容词。

## 相关条目

进一步对照：[[glossary:reverb]]、[[glossary:absorption]]、[[glossary:room-treatment]]、[[glossary:monitoring]]。
:::

::: en

```image
{"src":"assets/images/prod-reverberation-time-en.svg","alt":"混响时间 RT60 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Reverberation Time (RT60): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

The same drums sound like a box in a small room and smeared in a hall; no reverb setting fixes it. The room's decay is the usual culprit.

## Physics or room

Reverberation time describes decay by frequency band, commonly as an equivalent 60 dB decay time. Measurements may extrapolate from shorter usable decay intervals subject to noise and method requirements. Sabine's formula assumes conditions such as a diffuse field; small-room bass may be dominated by discrete modes, so one broadband RT60 figure is insufficient. Critical distance is not an abrupt tonal boundary.

## Practice and judgement

Measure decay and early reflections in several positions using an appropriate source and analysis method. Claps can reveal obvious echoes but do not reliably measure bass decay. Choose absorption, diffusion or repositioning for the findings and use, not one construction sequence for every room.

## What to listen for

Listening can log tails, speech clarity and positional differences, but instrument reverb, loudspeaker and room all contribute. Fix source, level and positions for room comparisons rather than taking a MIDI instrument's decay as the room RT60.

## Common misunderstandings

RT60 is not one number; it changes with frequency, and one figure hides bass problems. Long reverb is not always wrong; halls need it. Carpet absorbs highs, not bass ring.

```audiolab
{"type":"instrument","gm":"Timpani","synth":"struck","phrase":["D2","A2","D3"],"label":"Instrument decay and room decay","label_en":"Instrument decay and room decay","hint":"The drum source has its own decay, so playback is only a room-listening reference. Measure RT60 with suitable excitation, a measurement mic and band-limited decay analysis.","hint_en":"The drum source has its own decay, so playback is only a room-listening reference. Measure RT60 with suitable excitation, a measurement mic and band-limited decay analysis."}
```

## Prerequisites and learning goals: what this is

Before reading, you only need to know that sound reflects in a room and reflections weaken with distance, and that a clap reveals an echo; no statistical acoustics is required. Separate three things first: RT60 is a decay quantity described by frequency band, critical distance is where direct and reverberant energy are comparable, and measurement and listening are different activities. By the end you should answer three questions: why one broadband number cannot judge a room, why clapping cannot measure bass, and how to tell from the tail after a pause whether a room needs treatment. The hertz, milliseconds and decibels below are starting points and examples for a sense of scale, not fixed recipes; real judgement returns to your own room and its use. Every criterion that follows turns on three lines: whether decay changes with frequency, whether measurement meets signal-to-noise and method requirements, and whether listening is misled by the source's own tail. Replacing "is the room good" with "what is the decay in each band" is the most important shift in this section.

## Why these criteria hold

Reverberation time describes energy decay by frequency band, commonly as an equivalent 60 dB decay time. Real measurements may extrapolate from shorter usable intervals but must satisfy signal-to-noise and method requirements, or the extrapolated figure is not trustworthy. Sabine's formula assumes a diffuse field, while small-room bass is often dominated by discrete modes, so a single broadband RT60 hides the real problem; the same drums sounding boxy in a small room and smeared in a hall is exactly the difference between modal bass and a long tail. Critical distance is where direct and reverberant energy are comparable, not a boundary after which the tone suddenly changes, so placing a microphone on some line will not make timbre jump. Clapping only screens for obvious echoes because its energy sits in the mids and highs and is too short to measure bass decay reliably; measurement needs a suitable source and analysis method, checking decay and early reflections at several positions. Whether to use absorption, diffusion or repositioning follows the measurements and the use, because halls and churches need long reverb and long reverb is not automatically bad; carpet absorbs highs, not bass ring. A played timbre's own reverb, the loudspeaker and the room all shape what you hear, so comparisons must fix source, playing level and position, and a MIDI instrument's long tail must not be taken as the room RT60. These criteria hold because they turn a subjective sense of "tail" into band-by-band, signal-to-noise-bound, reproducible measurement.

## Executable steps: how to hear it

1. Define the use first, starting with whether the room is for recording or monitoring and whether long reverb is wanted, then decide the target decay.
2. Use a suitable measurement source and analysis method, starting by checking decay and early reflections in each band at several positions rather than one point.
3. Confirm the extrapolation meets signal-to-noise and method requirements, starting by checking whether the usable decay interval is long enough; if not, re-measure rather than trusting the number.
4. Use clapping only as an echo screen, starting with whether an obvious echo is audible, and do not treat claps as low-frequency RT60.
5. Log the tail after pauses, speech clarity and positional differences by ear, starting only after source, level and position are fixed for room comparisons.
6. Return to the audiolab on this page and note that the drum source has its own decay, so playback is only a listening reference. If you can separate source tail from room tail, the criteria are working.

## A concrete case

Case one, cyberhymnal-000785: sustained chords and pauses support room playback practice. Memorise the timpani's own decay with the audiolab, replay it in the room and hear how much room tail remains after each pause; quantitative decay still requires measurement signals and impulse responses. Case two, atepp-000369: piano phrasing is a listening reference; focus on whether the tail between phrases is even, and do not count source or pedal decay directly as room RT60. Case three, essen-000191: the short phrase helps identify residual reverb after pauses, but room measurement must still cover the target bands; first hear positional differences at several spots, then use a sweep to confirm whether the bass is noticeably longer. All three are in this page's instance list and can be re-listened to in the library; no figures beyond what can be heard are given, hertz and milliseconds are starting points only, and the conclusion must come from your own room and measurement.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Only one broadband number | A single RT60 hides frequency differences | Report decay by band, with focus on the bass |
| Clapping shows no bass problem | Clap energy sits in the mids and highs | Use suitable excitation and band-limited decay analysis |
| Readings swing wildly | Poor signal-to-noise or too short an extrapolation interval | Re-measure and confirm the usable decay interval meets the method |
| Verdict changes with position | Modal dominance or too few measurement points | Measure at several positions rather than concluding from one |
| Source tail mistaken for the room | The MIDI timbre carries its own reverb | Fix source and level, or use a measurement signal |
| Highs clean after treatment but bass still rings | Only thin absorbing material was used | Bass needs depth or dedicated design, and the use must be rechecked |

## Exercises and acceptance criteria

Exercise one: listen once in the same room with claps and with sustained chords, and write down the difference in the tail after each. Pass: you can separate source tail from room tail and do not call the former RT60. Exercise two: listen to the same speech in three positions and record clarity and positional differences. Pass: you can explain why a single-point verdict is unreliable. Exercise three: given one broadband RT60 figure, list two band-specific questions it cannot answer. Pass: you can name the blind spots of modal bass and extrapolation signal-to-noise. Pass all three and you can treat RT60 as a band-by-band criterion with measurement preconditions rather than an adjective for good or bad sound.

## Related entries

See also: [[glossary:reverb]], [[glossary:absorption]], [[glossary:room-treatment]], [[glossary:monitoring]].
:::

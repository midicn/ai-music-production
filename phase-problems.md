---
id: phase-problems
site: prod
cat: A4
title: 相位问题
title_en: Phase Problems
summary: 两支话筒收同一声音，时间差会把某些频率抵消，先查相位再调音色
summary_en: Two microphones on one source produce time differences that cancel frequencies. Check phase before tone.
level: standard
tags: [录音, 相位, 多话筒]
tags_en: [recording, phase, multiple microphones]
alias: [相位, 相位抵消, 梳状滤波, 极性, phase, comb filtering, polarity]
links:
  - "[[glossary:phase]]"
  - "[[glossary:phase-check]]"
  - "[[glossary:stereo-technique]]"
instances:
  - groove-000010 | 可渲染鼓组，再用同一录音的延迟副本检查音头与求和变化 | Render the kit, then compare attacks and summation using a delayed copy of the same recording
  - atepp-003869 | 可渲染持续钢琴音，在 DAW 里制作等增益延迟副本，检查梳状滤波 | Render sustained piano and create an equal-gain delayed copy in a DAW to inspect comb filtering
  - musicnet-000067 | 可将四重奏渲染为音频，检查声部独奏与合奏，勿把配器差异当话筒相位证据 | Render the quartet to compare isolated and combined parts; orchestration differences do not establish mic phase
sources:
  - "https://www.shure.com/en-US/docs/education/Microphone-Techniques-for-Recording"
  - AES Convention paper on comb filtering and microphone arrays
  - Eargle, The Microphone Book, 3rd ed., multi-microphone phase chapters
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题

同一声源的相关信号从两支话筒相加时，时间、幅度和频响差异可能造成梳状滤波。表现可以是音色变薄，也可能是局部增强；结果取决于距离、声源带宽和两路电平。先比较单路与合成，再判断是否需要处理。

## 信号链

相关信号以不同时间或不同滤波响应相加，可能产生频率相关的增强与抵消。极性反转把整个波形乘以−1；纯延迟的相位变化则随频率而变。对单一正弦，两者在某个频率可能恰好相当，但不能因此把宽带信号的极性当成一段固定延迟。

## 摆位与参数

三比一是降低多话筒串音相加影响的经验规则：话筒间距约为话筒到各自目标声源距离的三倍或更多，并非“第二支离同一声源三倍远”。它不是立体声主阵列或近远话筒的普遍几何要求。先听目标声与串音比例，再比较极性、摆位和必要的延迟；保留未移位版本，避免破坏需要的空间关系。

```audiolab
{"type":"instrument","drum":"36","synth":"perc","phrase":["36","38","42"],"label":"用于制作延迟对照的鼓点","label_en":"Drum hits for a delay comparison","hint":"本按钮切换合成与采样音色；要比较相位，请在 DAW 复制同一录音，给一路加延迟后单声道求和。","hint_en":"This button changes synthetic and sampled timbres. For phase comparison, duplicate one recording in a DAW, delay one copy and sum to mono."}
```

## 听什么

把两支话筒合到单声道，听低频与中频是否变薄；移动一支话筒几厘米，听音色是否突然变空。也可以只在一支话筒上做极性反转，比较两种叠加结果。

## 常见误解

- 极性反转和时间移动是不同操作
- 一个频段改善不代表所有频段都改善
- 同一声源的多个拾音点不必全部对齐到同一波峰
- 最终按完整混音、单声道兼容与所需空间感判断

## 读者前提与学习目标：这是什么

读这一节前，你只要知道两支话筒收同一个声源时，两路信号会在某个时刻被相加，而时间差会让某些频率抵消。不必先掌握声学测量，但要分清三件事：极性反转是把波形乘以负一、时间移动是改变到达时刻、两者对宽带信号的影响不同。学完应能回答三个问题：相位问题是什么，三比一规则到底在说什么，以及如何用单路与合成的比较决定要不要处理。下文的“三倍”“几厘米”都是起点和示例，用来建立尺度感，不是普遍几何要求；真正的判断来自目标声与串音比例。本节之后的所有判据都围绕三条线：两路信号是否相关、用什么方法对照、最终按什么标准取舍。

## 为什么这些判据成立

同一声源的相关信号从两支话筒相加时，时间、幅度和频响差异会造成频率相关的增强与抵消；结果取决于距离、声源带宽和两路电平，所以先比较单路与合成再决定要不要处理，而不是一上来就调音色。极性反转把整个波形乘以−1，纯延迟的相位变化则随频率而变；对单一正弦两者在某个频率可能恰好相当，但不能把宽带信号的极性当成一段固定延迟，否则换个频率判断就会出错。三比一是降低多话筒串音相加影响的经验规则，指话筒间距约为话筒到各自目标声源距离的三倍或更多，说的是串音相对于目标声的衰减；它不是“第二支离同一声源三倍远”，也不是立体声主阵列或近远话筒的普遍几何要求。移动一支话筒几厘米会改变到达时间，所以音色可能突然变空；只在一支话筒上做极性反转，则是在不移动话筒的前提下换一种叠加结果。保留未移位版本，是因为修正抵消可能破坏需要的空间关系，而最终判断必须按完整混音、单声道兼容与所需空间感一起做。

```image
{"src":"assets/images/prod-phase-problems.svg","alt":"相位问题的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Phase Problems: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先确认两路是否相关：起点是同一声源的两支话筒、或同一录音的延迟副本；不相关的信号不会因时间差产生梳状滤波。
2. 做单路对照：起点是分别只听两支话筒，再听它们合起来，听低频与中频是否变薄，先建立基线。
3. 用同一录音做延迟对照：起点是在 DAW 里复制一路、给它加延迟后单声道求和，避免把不同演奏当成相位证据。
4. 做极性对照：起点是只在一支话筒上反转极性，比较两种叠加结果，确认哪一种更实。
5. 检查三比一：起点是量话筒间距与到各自目标声源的距离，确认说的是串音衰减而不是把第二支挪到三倍远。
6. 移动话筒：起点是只移动几厘米，听音色是否突然变空；移动后重新检查目标声与串音比例。
7. 保留未移位版本：起点是每次处理前先存一份，避免修正抵消时破坏需要的空间关系。
8. 做最终判断：起点是按完整混音、单声道兼容与所需空间感一起听，而不是只看某一个频段的改善。

## 具体案例

示例一：groove-000010，可渲染鼓组，再用同一录音的延迟副本检查音头与求和变化；起点是保留原始渲染，另一份加延迟，合到单声道后听音头是否变软。示例二：atepp-003869，可渲染持续钢琴音，在 DAW 里制作等增益延迟副本检查梳状滤波；起点是保持等增益，只改时间差，确认抵消随频率变化而不是整体变轻。示例三：musicnet-000067，可将四重奏渲染为音频，检查声部独奏与合奏，勿把配器差异当话筒相位证据；起点是先独奏与合奏各听一遍，确认差异来自配器，再决定相位问题是否存在。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出原文的测量数值，几厘米与三倍都只是起点，结论要来自你自己的回听。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 合成后低频与中频变薄 | 相关信号时间差造成抵消 | 起点是分别单听两路，再合起来比较 |
| 用不同演奏做对照，结论不稳 | 把演奏差异当成相位证据 | 起点是改用同一录音的延迟副本 |
| 极性反转没有改善 | 问题来自时间差而不是极性 | 起点是移动话筒或加延迟，再比较 |
| 移动一点后音色突然变空 | 到达时间改变抵消位置 | 起点是几厘米为步长微调，并保留未移位版本 |
| 按三比一挪错了话筒 | 把规则理解成离同一声源三倍远 | 起点是回到目标声与串音比例，按间距定义重算 |
| 一个频段改善但整体更差 | 只看局部频段 | 起点是按完整混音、单声道兼容与空间感一起判断 |

## 练习与验收标准

练习一：用 groove-000010 做同一录音的延迟副本对照。验收：能说明为什么要用同一录音，而不是两次不同演奏。练习二：在 atepp-003869 上做等增益延迟副本，听抵消是否随频率变化。验收：能说明极性乘以负一与延迟的频率相关相位变化不是一回事。练习三：在两支话筒上分别试极性反转与移动几厘米。验收：能指出哪一种解决了抵消、哪一种破坏了空间关系，并说明为什么要保留未移位版本。练习四：在 musicnet-000067 上先独奏再合奏。验收：能区分配器差异与话筒相位证据，不把前者当成后者。四项全过，才说明你能把相位问题当成可核查的录音判断。

## 相关条目

进一步对照：[[glossary:phase]]、[[glossary:phase-check]]、[[glossary:stereo-technique]]。
:::

::: en

```image
{"src":"assets/images/prod-phase-problems-en.svg","alt":"相位问题的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Phase Problems: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Summing related signals from two microphones can create comb filtering through differences in timing, amplitude and response. The result may be thinning or reinforcement in some bands, depending on distance, source bandwidth and relative level. Compare each mic with the sum before deciding what needs correction.

## Signal chain

Related signals combined with different delays or filtering can reinforce and cancel by frequency. Polarity inversion multiplies the waveform by −1; a pure delay produces frequency-dependent phase. They can coincide for one sine at one frequency without making polarity inversion equivalent to a fixed delay on broadband sound.

## Placement and settings

The 3:1 guideline reduces the summed impact of spill: spacing between microphones is roughly three times or more their distance to their respective intended sources. It does not mean placing a second mic three times farther from one source, nor is it universal geometry for stereo or close/room arrays. Check wanted/spill balance, polarity, placement and any necessary delay, retaining an unshifted version.

```audiolab
{"type":"instrument","drum":"36","synth":"perc","phrase":["36","38","42"],"label":"Drum hits for a delay comparison","label_en":"Drum hits for a delay comparison","hint":"This button changes synthetic and sampled timbres. For phase comparison, duplicate one recording in a DAW, delay one copy and sum to mono.","hint_en":"This button changes synthetic and sampled timbres. For phase comparison, duplicate one recording in a DAW, delay one copy and sum to mono."}
```

## What to listen for

Sum the two microphones to mono and hear whether the lows and low mids thin out. Move one microphone a few centimetres and listen for a sudden hollow tone. You can also invert polarity on one microphone and compare the two sums.

## Common misconceptions

- Polarity inversion and time shifting are different operations
- Improvement in one band does not prove improvement everywhere
- Multiple captures of one source need not all align to one peak
- Judge the full mix, mono compatibility and intended space

## Prerequisites and learning goals: what this is

Before reading, you only need to know that when two microphones capture the same source, the two paths are summed and time differences cancel certain frequencies. You need no acoustic measurement first, but you must separate three things: polarity inversion multiplies the waveform by minus one, time shifting changes the moment of arrival, and their effects on broadband sound differ. By the end you should answer three questions: what a phase problem is, what the 3:1 rule actually says, and how a comparison of single paths and the sum tells you whether to act. The "three times" and "a few centimetres" below are starting points and examples for a sense of scale, not universal geometry; the real judgement comes from the wanted-to-spill balance. Every criterion that follows turns on three lines: whether the paths are related, how you compare them, and what standard settles the decision.

## Why these criteria hold

When related signals from two microphones are summed, differences in timing, amplitude and response reinforce and cancel by frequency; the result depends on distance, source bandwidth and relative level, so compare single paths with the sum before adjusting tone. Polarity inversion multiplies the whole waveform by −1 while a pure delay produces frequency-dependent phase; they can coincide for one sine at one frequency, but treating polarity as a fixed delay on broadband sound will fail as soon as the frequency changes. The 3:1 rule reduces the summed impact of spill: mic spacing is roughly three times or more their distance to their respective intended sources, which is about spill attenuation relative to the wanted sound. It does not mean putting the second mic three times farther from one source, nor is it universal geometry for stereo or close/room arrays. Moving one mic a few centimetres changes arrival time, which is why the tone can suddenly hollow out; inverting polarity on one mic changes the sum without moving anything. Keep an unshifted version because correcting a cancellation can destroy intended space, and the final judgement must use the full mix, mono compatibility and intended space together.

## Executable steps: how to hear it

1. Confirm whether the paths are related, starting with two mics on one source or a delayed copy of one recording; unrelated signals do not comb from time differences.
2. Make a single-path comparison, starting by hearing each mic alone and then the sum, listening for thinning in the lows and low mids to establish a baseline.
3. Make a delay comparison from one recording, starting by duplicating it in the DAW, delaying one copy and summing to mono, so different performances are not mistaken for phase evidence.
4. Make a polarity comparison, starting by inverting one mic only and hearing which sum sounds more solid.
5. Check 3:1, starting by measuring mic spacing against distance to each intended source and confirming the rule is about spill attenuation, not moving the second mic three times farther away.
6. Move a microphone, starting with a few centimetres and listening for a suddenly hollow tone; recheck the wanted-to-spill balance afterwards.
7. Keep an unshifted version, starting by saving one before each treatment so a correction cannot silently destroy intended space.
8. Make the final judgement, starting with the full mix, mono compatibility and intended space together rather than one improved band.

## A concrete case

Case one, groove-000010, where the kit can be rendered and a delayed copy of the same recording used to check attacks and summation: start by keeping the original render, delaying the other copy and summing to mono to hear whether the attack softens. Case two, atepp-003869, where sustained piano can be rendered and an equal-gain delayed copy made in a DAW to inspect comb filtering: start by keeping gain equal and changing only time, confirming the cancellation varies with frequency rather than simply getting quieter. Case three, musicnet-000067, where the quartet can be rendered to compare isolated and combined parts and orchestration differences must not be read as mic-phase evidence: start by listening once solo and once together, confirm the difference comes from orchestration, then decide whether a phase problem exists. All three are in this page's instance list and can be re-listened to in the library; no measurement figures beyond the original text are given here, and the centimetres and "three times" are starting points only. The conclusion must come from your own listening.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Lows and low mids thin after summing | Time difference cancels related signals | Start by hearing each path alone and then the sum |
| Unstable conclusions from different performances | Performance difference mistaken for phase evidence | Start by using a delayed copy of one recording |
| Inversion does not help | The problem is time, not polarity | Start by moving a mic or adding delay, then compare again |
| Tone hollows after a small move | Arrival time shifted the cancellation | Start with a few centimetres at a time and keep an unshifted version |
| The 3:1 move was applied to the wrong mic | Rule read as three times farther from one source | Start by returning to the wanted-to-spill balance and the spacing definition |
| One band improves but the whole worsens | Only a local band was checked | Start with the full mix, mono compatibility and intended space together |

## Exercises and acceptance criteria

Exercise one: make a delayed copy of groove-000010 from one recording. Pass: you can say why the same recording is needed rather than two different performances. Exercise two: make an equal-gain delayed copy on atepp-003869 and hear whether cancellation varies by frequency. Pass: you can say inversion by −1 and frequency-dependent phase from delay are not the same thing. Exercise three: try polarity inversion and a few-centimetre move on two microphones. Pass: you can say which fixed the cancellation and which damaged intended space, and why an unshifted version was kept. Exercise four: solo and then sum parts on musicnet-000067. Pass: you can tell orchestration differences from mic-phase evidence and do not confuse the two. Pass all four and you can treat phase problems as a checkable recording judgement.

## Related entries

See also: [[glossary:phase]], [[glossary:phase-check]], [[glossary:stereo-technique]].
:::

---
id: sample-playback-synthesis
site: prod
cat: B3
title: 采样回放合成
title_en: Sample Playback Synthesis
summary: 录下真实乐器的一个音，再用变调与循环铺满键盘。
summary_en: Record one real note, then stretch, loop and pitch it across the keyboard.
level: standard
tags: [合成, 采样, 回放, 音色]
tags_en: [synthesis, sampling, playback, timbre]
alias: [采样回放合成, 采样合成, sample playback, sample-based synthesis]
links:
  - "[[glossary:sampler]]"
  - "[[glossary:timbre]]"
  - "[[instrument:samplers]]"
  - "[[period:modern]]"
instances:
  - oga-000330 | 钢琴、电钢琴与无品贝斯同场，三种采样音色的音头差别清楚
  - oga-000195 | 尼龙弦与闷音吉他交替，拨弦噪声与衰减来自录音而非振荡器
  - oga-000143 | 拉杆风琴与管钟并置，持续音与击发音是两类采样
sources:
  - Curtis Roads, The Computer Music Tutorial.
  - MIDI Association, General MIDI 1 Sound Set.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 起点：一个问题

采样器里只有几个录好的音，为什么按不同的键都能响，而且听起来仍像那件乐器？采样回放合成要回答「一个音如何变成一整片键盘」。

答案可以拆成三个可核查的动作：按键先选一个样本，再按比例改变播放速度以改变音高，最后用循环把短录音延长。三个动作各有破绽，选样不当会露音区接缝，变调过多会像加速录音，循环点对不齐会产生脉动。

## 读者前提与学习目标

开始前只需知道录音是一段随时间变化的波形，放快一点音高就升高、时长就变短，放慢则相反。不必先学采样器内部结构，只要能分清键区、力度层与循环点三件事就够。读完应做到四件事：说明一个样本怎样覆盖多个键；判断变调过多会露出什么；听出循环点对不齐的脉动；区分持续音与击发音两类采样。本节的参数描述是起点和示例，用来建立尺度感，不是固定设置。

## 背后的机制

录音被切成若干键区与力度层，每个区里放一个或几个样本。按键时先选样本，再按音高比例改变播放速度，于是音高变了，时长与共振也一起变。为了省内存，持续音会在循环点之间反复播放；循环点对不齐会产生脉动。样本之间的衔接靠交叉淡化，淡化太长会糊，太短会听见接缝。合成器再给样本加滤波、包络与效果，弥补变调后的失真。

变调的关键副作用是时长与共振一起移动：把一个音提高一个八度，播放速度加倍，尾音也减半，共振峰跟着上移，于是高音区听起来像被加速的录音。循环点的作用是延长短样本，但两点之间的波形必须平滑衔接，否则每次循环都会出现脉动。交叉淡化负责键区与力度层之间的过渡，淡化太长会抹掉音头，太短会露出接缝。滤波与包络是最后的修补手段，压掉变调的亮边，但压多了会失去原乐器的质感。

## 数值怎么变成声音

变调越多，样本越像被加速的录音，短促且共振偏移。循环点靠近音头会让音色发紧，靠近尾部则容易听见周期。力度层少时，轻重只靠音量，缺少真实的音色变化。滤波可以压掉变调的亮边，但压多了会失去原乐器的质感。

调参可以按四条线走。变调范围越小越自然，超出原录音一两个八度就开始露出加速感。循环点从音头往后移，音色由紧变松，但太靠尾部会听出周期。力度层增加时，轻重的差别从音量变成音色，更接近真实乐器。滤波截止用来收掉亮边，收得太多会让声音失去质感。这些数值都是起点和示例，实际要按样本质量调整。

```image
{"src":"assets/images/prod-sample-playback-synthesis.svg","alt":"采样回放合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample Playback Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在一个样本上向上下各变调一个八度，听音高、尾音长度与共振如何一起变化。
2. 找出样本开始露"加速录音"感的位置，记录还能接受的范围。
3. 把循环点从靠近音头逐步后移，听音色由紧变松的过程。
4. 继续后移到尾部，确认周期脉动出现的位置，再退回可用范围。
5. 用一层与多层力度的样本分别弹同一个音，比较轻重时音色是否变化。
6. 在键区边界来回弹奏，听交叉淡化是否露出接缝或抹掉音头。
7. 给变调后的样本加滤波，收掉亮边但保留原乐器的质感。
8. 在实例里找到对应的采样音色，核对自己的判断。

## 耳朵要抓的点

先听钢琴高音区，注意音头仍像钢琴，但尾巴比低音区短。再听尼龙弦吉他，拨弦噪声每次都有细微差别。最后听管钟，击发后的长衰减是否在循环处出现规律的起伏。

听变调时把注意力放在尾音长度与共振上，而不仅是音高：高音区尾音变短、共振上移，正是播放速度改变的结果。拨弦噪声的细微差别来自录音本身，这是采样优于振荡器的地方，也是判断样本是否真实的好听点。管钟的长衰减最容易暴露循环，规律起伏说明循环点没有对齐，应把它移到波形更平稳的位置。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"一个样本铺满四个音","label_en":"One sample spread across four notes","hint":"先按真实音色听采样，再按合成近似听模型；注意越高音越像被加速的录音，尾音也越短","hint_en":"Play the real timbre, then the synth approximation; the higher notes sound like a sped-up recording and their tails shorten"}
```
## 具体案例

本页实例给出三种采样形态。oga-000330 是钢琴、电钢琴与无品贝斯同场，三种采样音色的音头差别清楚，适合判断力度层与音区划分是否到位。oga-000195 是尼龙弦与闷音吉他交替，拨弦噪声与衰减来自录音而非振荡器，适合听录音细节带来的真实感。oga-000143 是拉杆风琴与管钟并置，持续音与击发音是两类采样，适合核对循环策略：前者靠循环延长，后者靠长衰减自然维持。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 容易弄错的

以为采样回放只是「放录音」；以为一个样本能覆盖所有音区；忽略循环点与力度层对真实感的影响。

采样回放是一条完整的合成链：选样、变调、循环、交叉淡化、滤波与包络，每一步都可能露馅，不能只用"录音真实"一句话概括。另一个误区是把滤波当成万能修补，滤掉亮边的同时也滤掉了原乐器的质感，正确的做法是先控制变调范围与循环点，再考虑滤波。


## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 高音区像被加速的录音 | 变调范围超出原样本太多 | 缩小变调范围或换用更高音的源样本 |
| 尾音随音高一起变短 | 播放速度改变时时长按比例变化 | 这是机制本身，用更长的源样本或分层采样缓解 |
| 长音出现规律脉动 | 循环点没有对齐 | 把循环点移到波形更平稳的位置再听 |
| 键区边界露出接缝 | 交叉淡化太短 | 加长淡化，注意不要抹掉音头 |
| 音头被抹掉 | 交叉淡化太长 | 缩短淡化范围，只覆盖接缝附近 |
| 轻重只有音量变化 | 力度层太少 | 增加力度层，让音色随力度改变 |
| 滤波后失去原乐器质感 | 截止收得太低 | 先控制变调与循环，再少量滤波 |

## 练习与验收标准

练习一：把一个样本上下各变调一个八度。验收标准是能听出尾音变短与共振上移，并指出还能接受的范围。

练习二：移动循环点三次，从靠近音头到靠近尾部。验收标准是能听出音色由紧变松，并找出周期脉动开始的位置。

练习三：用单层与多层力度的样本弹同一个音。验收标准是能说出力度的差别何时从音量变成音色。

练习四：在 oga-000143 里对照持续音与击发音。验收标准是能说明两者为什么需要不同的循环策略，并指出各自的破绽出现在哪里。

## 相关条目

进一步对照：[[glossary:sampler]]、[[glossary:timbre]]、[[instrument:samplers]]、[[period:modern]]。
:::

::: en

```image
{"src":"assets/images/prod-sample-playback-synthesis-en.svg","alt":"采样回放合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample Playback Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Starting point: a problem

A sampler holds a handful of recorded notes, yet every key sounds and still reads as the original instrument. How does one note become a keyboard?

The answer splits into three checkable actions: select a sample for the key, change playback speed in proportion to pitch, and extend a short recording with looping. Each has its own flaw: poor selection exposes key-zone seams, excessive transposition sounds like an accelerated recording, and misaligned loop points produce pulsing.

## Prerequisites and learning goals

Before starting, know that a recording is a waveform over time: play it faster and pitch rises while duration shortens, and vice versa. You need not learn the sampler's internals; separating key zones, velocity layers and loop points is enough. By the end you should be able to do four things: explain how one sample covers many keys; judge what excessive transposition reveals; hear pulsing from misaligned loops; and distinguish sustaining from struck samples. The parameter descriptions here are starting points and examples for scale, not fixed settings.

## The mechanism

Recordings are divided into key zones and velocity layers, each holding one or more samples. A keypress selects a sample, then playback speed changes in proportion to pitch, so pitch, duration and resonance all move together. To save memory, sustained notes loop between loop points; misaligned points produce pulsing. Zones are joined by crossfades, which blur if too long and expose a seam if too short. The synth then adds filtering, envelopes and effects to hide the artefacts of transposition.

The key side effect of transposition is that duration and resonance move with pitch: raising a sample an octave doubles playback speed, halves the tail and shifts the resonance upward, so upper notes sound like an accelerated recording. Loops extend a short sample, but the waveform at the two points must join smoothly or every cycle pulses. Crossfades cover key zones and velocity layers; too long and the attack is blurred, too short and the seam shows. Filtering and envelopes are final repairs that tame bright edges, but too much removes the original instrument's body.

## From numbers to sound

The further a sample is transposed, the more it resembles an accelerated recording, short and shifted in resonance. Loop points close to the attack make the tone tight, while points near the tail expose the cycle. Few velocity layers mean loudness alone carries the accent, without real colour change. Filtering can tame the bright edge of transposition, but too much removes the instrument's body.

Tune along four lines. Smaller transposition sounds more natural; beyond an octave or two from the source the accelerated character shows. Moving loop points back from the attack takes the tone from tight to loose, but too close to the tail reveals periodicity. More velocity layers turn a change of loudness into a change of colour, closer to a real instrument. Filter cutoff tames bright edges, but too much costs character. These figures are starting points and examples, and should be adjusted to sample quality.

## Executable steps

1. Transpose one sample up and down an octave and hear how pitch, tail length and resonance move together.
2. Find where the accelerated-recording character appears and record the usable range.
3. Move the loop point gradually back from near the attack and hear the tone loosen.
4. Keep moving toward the tail until periodic pulsing appears, then retreat.
5. Play the same note with one-layer and multi-layer velocity samples and compare colour change.
6. Play back and forth across a key-zone boundary and listen for a seam or a lost attack.
7. Filter a transposed sample to tame the bright edge without losing its body.
8. Find the matching sampler tones in the instances and check your judgement.

## What the ear should catch

Hear a piano's upper register: the attack still reads as piano, but the tail is shorter than below. Then hear a nylon-string guitar, where the finger noise differs slightly on every note. Finally hear tubular bells and check whether the long decay pulses at the loop.

When transposing, listen to tail length and resonance rather than pitch alone: a shorter tail and raised resonance in the upper register are the direct result of playback speed. Finger noise differences come from the recording itself, which is where sampling beats oscillators and a good test of realism. A long bell decay exposes looping most easily; regular pulsing means the loop points are not aligned and should be moved to a steadier part of the waveform.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5"], "label": "One sample spread across four notes", "label_en": "One sample spread across four notes", "hint": "先按真实音色听采样，再按合成近似听模型；注意越高音越像被加速的录音，尾音也越短", "hint_en": "Play the real timbre, then the synth approximation; the higher notes sound like a sped-up recording and their tails shorten"}
```
## A concrete case

The instances give three sampler shapes. oga-000330 places piano, electric piano and fretless bass together, with clear attack differences among three sampled tones, suited to judging whether velocity layers and key zones are well divided. oga-000195 alternates nylon and muted guitar, where pluck noise and decay come from the recording rather than an oscillator, ideal for hearing the realism recording detail brings. oga-000143 sets a drawbar organ beside tubular bells, two kinds of sample: sustaining and struck, useful for checking loop strategy, since one is extended by looping and the other by a long natural decay. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Easy to get wrong

That sample playback is merely pressing play on a recording; that one sample can cover the whole keyboard; that loop points and velocity layers hardly affect realism.

Sample playback is a full synthesis chain: selection, transposition, looping, crossfade, filtering and envelope, any of which can show a flaw, so "the recording is real" is not enough. Another mistake is treating filtering as a universal repair; removing bright edges also removes the instrument's character, so control transposition range and loop points first.


## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Upper notes sound accelerated | Transposition too far from the source sample | Narrow the range or use a higher source sample |
| The tail shortens as pitch rises | Playback speed changes duration in proportion | Inherent to the mechanism; use longer sources or more layers |
| A long note pulses regularly | Loop points are misaligned | Move the loop to a steadier part of the waveform |
| A seam shows at a key-zone boundary | Crossfade too short | Lengthen the fade without blurring the attack |
| The attack is blurred | Crossfade too long | Shorten the fade to cover only the seam |
| Loudness changes without colour change | Too few velocity layers | Add layers so colour changes with velocity |
| The instrument's character disappears after filtering | Cutoff set too low | Control transposition and looping first, then filter lightly |

## Exercises and acceptance criteria

Exercise one: transpose one sample up and down an octave. The acceptance criterion is hearing the shorter tail and raised resonance and naming the usable range.

Exercise two: move the loop point three times from near the attack toward the tail. The acceptance criterion is hearing the tone loosen and locating where periodic pulsing begins.

Exercise three: play one note with single-layer and multi-layer velocity samples. The acceptance criterion is saying when a change of loudness becomes a change of colour.

Exercise four: compare sustaining and struck samples in oga-000143. The acceptance criterion is explaining why they need different loop strategies and where each one's flaw appears.

## Related entries

See also: [[glossary:sampler]], [[glossary:timbre]], [[instrument:samplers]], [[period:modern]].
:::

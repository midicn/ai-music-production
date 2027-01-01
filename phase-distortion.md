---
id: phase-distortion
site: prod
cat: B3
title: 相位失真
title_en: Phase Distortion
summary: 不改波形，只改相位，就能让正弦长出锯齿般的亮度。
summary_en: Keep the waveform and bend its phase; a sine gains the edge of a sawtooth.
level: standard
tags: [合成, 相位失真, 数字合成, 波形]
tags_en: [synthesis, phase distortion, digital, waveform]
alias: [相位失真, 相位扭曲, phase distortion, PD 合成]
links:
  - "[[glossary:timbre]]"
  - "[[glossary:synthesizer]]"
  - "[[instrument:software-synth]]"
  - "[[period:modern]]"
instances:
  - oga-000101 | 金属铺底与钢琴同场，硬亮边缘不靠滤波扫出
  - oga-000270 | 吉他泛音与金属铺底叠置，高频边缘比常规锯齿更硬
  - oga-000160 | 钢鼓与卡林巴并置，硬亮瞬态适合对照相位折线
sources:
  - Casio CZ-101 Owner's Manual.
  - Curtis Roads, The Computer Music Tutorial.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 起点：一个问题

滤波靠削掉高频来变暗，相位失真却能在不削任何东西时让正弦变亮。它改了什么，为什么像锯齿却没有整齐的谐波？

可核查的线索有两条：一是基频没有变，说明改变的不是音高；二是高频一直保留到很靠上的位置，说明没有经过低通。把这两条合起来，答案就落在"相位不再匀速推进"上——波形本身还是正弦，只是读取它的速度在周期内被重新分配。

## 读者前提与学习目标

开始前只需知道一个周期的波形可以沿时间轴匀速读取，也可以加快或减慢某些段；后者会改变谐波分布而不改变基频。不必先学数字信号处理，只要能分清频率与相位是两件事就够。读完应做到四件事：说出相位失真与滤波的本质差别；判断失真量推大后亮度与刺耳感如何变化；用包络让音头变硬、尾巴变圆；在实例里辨认硬亮边缘。本节的参数描述是起点和示例，用来建立尺度感，不是某台设备的精确数值。

## 它怎么工作

相位失真把一个周期内的读取速度加快或减慢，相当于给相位加了一条折线。波形本身仍是正弦，但周期内的相位不再匀速，于是谐波被重新分配，出现类似锯齿或方波的边缘。Casio 的 CZ 系列用数字查表实现这件事，调制的是读取相位而不是频率。波表换整张波形，相位失真只改读取轨迹。因为不经过滤波器，高频可以一直保留到很靠上的位置。

折线的作用是重新分配能量：读取快的那一小段被压缩，谐波向高次移动，于是出现硬边；读取慢的段落被拉长，能量向低次集中。基频由一整周期的时间决定，只要总时长不变，音高就不变，这是它区别于变调的关键。把折点放在周期的不同位置，会得到不同的谐波重心，这也是它能做出类似元音共振的原因。与波表合成相比，波表是换一整张波形，相位失真始终用同一张正弦表，只改变读取的轨迹，因此存储更省，但可塑性也不同。

## 数值怎么变成声音

失真量小时，音色只是稍微变硬；推大后会出现明显的谐振峰与金属感。把相位折点对准不同位置，会产生类似人声元音或木管的共振。包络推动失真量，可以让音头很硬、尾巴变软。折点过陡时会有刺耳的高频，音量也容易突然增大。

调这张表可以按四个量走。失真量决定硬到什么程度，从小往大推时先变硬再出现金属感。折点位置决定能量集中在哪里，对准不同位置会扫出不同的共振。包络把失真量与时间绑起来，音头推大、随后回落，就得到硬起软收。陡峭度要谨慎，折线越陡高次谐波越多，刺耳与电平突增都随之而来；这些数值都是起点和示例，实际要按音源响应调整。

```image
{"src":"assets/images/prod-phase-distortion.svg","alt":"相位失真的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Phase Distortion: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先听一个纯正弦，确认基频与圆润的音色作为参照。
2. 加入小量相位失真，听亮度增加但基频不动，验证"改相位不改音高"。
3. 逐渐推大失真量，标出从变硬到出现金属感的转折。
4. 移动折点位置，记录不同位置带来的共振差异。
5. 给失真量加一条包络，让音头推大、随后回落，听硬起软收。
6. 与锯齿波做同音高对照，听高次谐波的规整程度差别。
7. 推到过陡的位置，确认刺耳与电平突增，再退回到可用范围。
8. 在实例里找到硬亮边缘，核对它是否靠滤波之外的方式得到。

## 耳朵要抓的点

先听一个纯正弦，再听加了相位失真的版本，注意亮度增加但基频没变。然后听它和锯齿的区别：相位失真的高次谐波更不规则，像加了金属味。最后听音头，失真量随包络下降时，声音会从硬变圆。

对照时把音量固定，避免把电平突增误当成亮度。正弦与相位失真的差别要在同一个音高上听，基频不动才能确认变的是谐波分布。与锯齿对照时，重点不是谁更亮，而是高次谐波是否规整：锯齿像整齐的梯子，相位失真更像不规则的尖峰。包络那一段要听音头与尾音的接口，硬到软的过渡是否自然，决定了这个音色是否能用在真实乐句里。

```audiolab
{"type":"instrument","gm":"Lead 3 (calliope)","synth":"reed","phrase":["C4","E4","G4","C5"],"label":"正弦被相位折线推亮","label_en":"A sine brightened by a phase bend","hint":"先听主音的硬边，再想象把失真量关小；亮度会退成接近正弦的圆润，而基频不动","hint_en":"Hear the hard edge, then imagine reducing the distortion amount; the tone rounds toward a sine while the fundamental stays put"}
```
## 具体案例

本页实例给出三种硬亮边缘。oga-000101 是金属铺底与钢琴同场，硬亮边缘不靠滤波扫出，适合验证亮度来自相位折线：先听钢琴的圆润，再听金属铺底的边缘。oga-000270 是吉他泛音与金属铺底叠置，高频边缘比常规锯齿更硬，适合对照"不规整的高次谐波"这一听感。oga-000160 是钢鼓与卡林巴并置，硬亮瞬态适合对照相位折线，听音头那一下是否在极短时间内完成亮度跃升。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 容易弄错的

以为相位失真等于相位器；以为它必须靠滤波器收尾；以为数字合成一定冷硬，其实它可以做得很圆。

相位器是把信号分成两路并让一路产生随时间变化的延迟，造成梳状滤波与扫动感，作用在时间上；相位失真是改变一个周期内读取的速度，作用在波形的形状上，两者不是一回事。另一个误区是以为数字合成必然冷硬，实际上失真量小、折点平缓时，音色可以非常圆润，甚至接近人声。


## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 改了失真量却像变了音高 | 总周期时长被改变，基频跟着移动 | 确认折线只重分配周期内速度，总时长不变 |
| 高音区出现刺耳多余音 | 折线过陡导致高次谐波过多 | 减小陡峭度或失真量，退回可用范围 |
| 电平突然增大 | 波形能量因压缩段而集中 | 推大失真后重新核对电平，不要只靠耳朵估 |
| 音色始终像正弦 | 失真量太小或折点位置不敏感 | 从小量逐步推大，记录首次变硬的位置 |
| 听起来像相位器扫动 | 把随时间延迟当成相位折线 | 关闭时间调制，只改周期内的读取速度 |
| 音头硬但尾音也硬 | 失真量没有随包络回落 | 给失真量加包络，让音头推大后回落 |
| 实例里的边缘与预期不符 | 只看了失真量没看折点位置 | 在库里回听完整音色，核对折点与包络 |

## 练习与验收标准

练习一：在一个正弦上做三档递增的相位失真。验收标准是能指出从变硬到出现金属感的转折，并说明基频始终没有移动。

练习二：把折点移到周期的三个不同位置各听一次。验收标准是能描述共振位置的变化，并说出这与滤波扫频的区别。

练习三：给失真量加一条从大到小的包络。验收标准是能听出音头硬、尾巴圆的过渡，并说明如果没有包络会怎样。

练习四：在 oga-000270 里对照金属铺底与常规锯齿。验收标准是能说明硬亮边缘来自不规整的高次谐波，而不是靠滤波扫出来的。

## 相关条目

进一步对照：[[glossary:timbre]]、[[glossary:synthesizer]]、[[instrument:software-synth]]、[[period:modern]]。
:::

::: en

```image
{"src":"assets/images/prod-phase-distortion-en.svg","alt":"相位失真的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Phase Distortion: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Starting point: a problem

A filter darkens by removing highs, yet phase distortion brightens a sine without removing anything. What changes, and why does it read as a sawtooth without orderly harmonics?

Two clues are checkable: the fundamental does not move, so pitch is not being changed; and highs survive far up, so no low-pass is involved. Together they point to phase no longer advancing evenly — the wave is still a sine, but the speed of reading it is redistributed within the cycle.

## Prerequisites and learning goals

Before starting, know that one cycle of a wave can be read evenly along time or with some parts sped up and others slowed; the latter changes harmonic distribution without changing fundamental. You need no DSP; separating frequency from phase is enough. By the end you should be able to do four things: state the essential difference between phase distortion and filtering; judge how brightness and harshness change as the amount rises; use an envelope to make a hard attack and a round tail; and identify hard bright edges in the instances. The parameter descriptions here are starting points and examples for scale, not exact values of any device.

## How it works

Phase distortion speeds up or slows the read-through of one cycle, drawing a bend into the phase. The wave is still a sine, but phase no longer advances evenly, so energy is redistributed and saw-like edges appear. Casio's CZ range did this with digital lookup tables, modulating the read phase rather than the frequency. A wavetable swaps the whole wave; phase distortion changes only the reading path. Without a filter, high partials survive far up.

The bend redistributes energy: a sped-up segment compresses and pushes harmonics upward, creating a hard edge, while a slowed segment stretches and concentrates energy lower. The fundamental depends on the time of a whole cycle, so if total duration is unchanged, pitch is unchanged — the key difference from transposition. Placing the bend at different positions shifts the harmonic centre of gravity, which is why vowel-like resonances are possible. Compared with wavetable synthesis, which swaps a whole wave, phase distortion always reads the same sine table and only changes the path, saving memory at the cost of a different kind of flexibility.

## From numbers to sound

At low amounts the tone merely hardens. Push further and a clear resonant peak and metallic colour appear. Placing the phase break at different points produces vowel-like or woody resonances. An envelope on the distortion amount can make the attack hard and the tail soft. Very steep bends add harsh highs, and the level can jump.

Read this table in four quantities. The amount sets how hard the tone gets, moving from hardening to metallic as it rises. The break position decides where energy concentrates, sweeping out different resonances. An envelope ties amount to time, pushing the attack up and letting it fall for a hard start and round release. Steepness needs care: a steeper bend means more high partials, and both harshness and level jumps follow. These figures are starting points and examples, and should be adjusted to the instrument's response.

## Executable steps

1. Hear a pure sine first as a reference for fundamental and round tone.
2. Add a small amount of phase distortion and hear brightness rise while pitch stays fixed.
3. Increase the amount gradually and mark where hardening turns metallic.
4. Move the break position and record the differences in resonance.
5. Put an envelope on the amount so the attack is pushed up and then falls.
6. Compare with a sawtooth at the same pitch and listen to the regularity of high partials.
7. Push to a very steep bend, confirm harshness and level jump, then retreat to a usable range.
8. Find hard bright edges in the instances and check whether they came from means other than filtering.

## What the ear should catch

Hear a pure sine, then the distorted version; brightness rises while the fundamental stays fixed. Compare it with a sawtooth; its upper partials are less regular and carry a metallic taste. Last, hear the attack: as the amount falls with the envelope, the sound rounds off.

Fix the level so a jump is not mistaken for brightness. Compare sine and distorted versions at the same pitch so an unmoving fundamental confirms that only harmonic distribution changed. Against a saw, the point is not which is brighter but whether high partials are orderly: a saw is a tidy ladder, phase distortion more like irregular spikes. For the envelope passage, listen to the joint between attack and tail, since a natural hard-to-round transition decides whether the patch works in a real phrase.

```audiolab
{"type": "instrument", "gm": "Lead 3 (calliope)", "synth": "reed", "phrase": ["C4", "E4", "G4", "C5"], "label": "A sine brightened by a phase bend", "label_en": "A sine brightened by a phase bend", "hint": "先听主音的硬边，再想象把失真量关小；亮度会退成接近正弦的圆润，而基频不动", "hint_en": "Hear the hard edge, then imagine reducing the distortion amount; the tone rounds toward a sine while the fundamental stays put"}
```
## A concrete case

The instances give three kinds of hard bright edge. oga-000101 sets a metallic pad beside piano, with an edge not swept out by a filter — ideal for verifying that brightness comes from the phase bend: hear the piano's roundness, then the pad's edge. oga-000270 layers guitar harmonics with a metallic pad whose high edge is harder than a conventional saw, suited to the irregular partials described above. oga-000160 places steel drums beside kalimba, whose hard transient suits a phase bend; listen for whether the brightness jumps within a very short attack. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Easy to get wrong

That phase distortion is a phaser; that it needs a filter; that digital synthesis must be cold, when it can be round and vocal.

A phaser splits the signal and delays one path with a time-varying delay, producing comb filtering and sweep — it acts over time. Phase distortion changes the speed of reading within one cycle — it acts on the shape of the wave. They are not the same. Another mistake is assuming digital synthesis must sound cold: with a small amount and a gentle bend, the tone can be very round, even vocal.


## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Changing the amount seems to change pitch | Total cycle duration changed and the fundamental moved | Ensure the bend only redistributes speed within a fixed cycle |
| Harsh residue appears high up | A too-steep bend produced excessive high partials | Reduce steepness or amount and return to a usable range |
| The level jumps | Energy concentrated in the compressed segment | Re-check level after raising the amount, not by ear alone |
| The tone never leaves the sine character | Amount too small or break position insensitive | Increase gradually and mark the first hardening point |
| It sounds like a phaser sweep | Time delay was mistaken for a phase bend | Turn off time modulation and only change in-cycle reading speed |
| The attack is hard but the tail stays hard | Amount did not fall with an envelope | Add an envelope that pushes the attack then falls |
| An instance does not match expectation | Only the amount was read, not the break position | Re-listen to the full patch and check the break and envelope |

## Exercises and acceptance criteria

Exercise one: apply three increasing amounts of phase distortion to a sine. The acceptance criterion is naming the point where hardening turns metallic and stating that the fundamental never moved.

Exercise two: move the break to three positions in the cycle and listen once each. The acceptance criterion is describing how the resonance shifts and how this differs from a filter sweep.

Exercise three: add a falling envelope to the amount. The acceptance criterion is hearing a hard attack turn into a round tail and saying what would happen without the envelope.

Exercise four: compare the metallic pad with a conventional saw in oga-000270. The acceptance criterion is explaining that the hard edge comes from irregular high partials rather than a filter sweep.

## Related entries

See also: [[glossary:timbre]], [[glossary:synthesizer]], [[instrument:software-synth]], [[period:modern]].
:::

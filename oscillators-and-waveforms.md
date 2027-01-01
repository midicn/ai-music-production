---
id: oscillators-and-waveforms
site: prod
cat: B3
title: 振荡器与波形
title_en: Oscillators and Waveforms
summary: 波形是一张谐波配方，决定音色的底色与滤波起点。
summary_en: A waveform is a harmonic recipe that sets the base colour and where filtering begins.
level: standard
tags: [合成, 振荡器, 波形, 谐波]
tags_en: [synthesis, oscillator, waveform, harmonics]
alias: [振荡器, 波形, 锯齿波, 方波, oscillator, waveform]
links:
  - "[[glossary:timbre]]"
  - "[[glossary:eq]]"
  - "[[instrument:prophet-5]]"
  - "[[period:modern]]"
instances:
  - oga-000013 | 方波主音在失真吉他之上仍可辨认，空心感来自缺少偶次谐波
  - oga-000163 | 锯齿主音谐波连续，与同曲的陶笛音色对照最清楚
  - oga-000334 | 单声部气氛铺底音色柔和，适合与方波、锯齿的锐利边缘对照
sources:
  - Gordon Reid, Sound On Sound Synth Secrets.
  - Udo Zölzer, DAFX.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 为什么会用到它

合成器面板上第一个旋钮常常是波形。正弦、三角、方波、锯齿都能当起点，可它们究竟差在哪里，为什么换一个波形整条音色就变了？

波形的差别可以落到一张可核查的谐波表上：哪些次数存在，幅度按什么规律下降。正弦只有基频；三角与方波都只有奇次，但下降速度不同；锯齿包含全部整数倍谐波。知道这张表，就能预判它经过低通之后还剩下什么，而不必靠试错碰运气。

## 读者前提与学习目标

开始前只需知道任何周期性波形都能拆成一个基频加上若干整数倍谐波，这个拆解叫傅里叶分解，不必会算也能用。只要能分清基频决定音高、谐波决定音色就够。读完应做到四件事：说出四种基本波形的谐波构成；判断某个波形经过低通后还剩什么；用失谐让一条线变宽并说出代价；在实例里辨认方波与锯齿。本节的谐波描述是起点和示例，用来建立尺度感，不是某台设备的精确参数。

## 它怎么工作

任何周期波都能拆成基频与整数倍谐波。正弦只有基频；三角波含奇次谐波且幅度按次数平方衰减，听感柔和；方波也只含奇次，但幅度按次数衰减，空洞而有木管感；锯齿含全部谐波，最亮也最粗糙。脉冲波的占空比会改变谐波分布，窄脉冲更薄更尖。实际振荡器还要处理混叠，高音区尤其明显。

谐波的奇偶决定空心还是饱满：缺偶次谐波时声音带木管般的空洞，补上偶次就会变厚。下降速度决定明暗：按次数平方衰减的三角波很柔和，按一次方衰减的方波边缘更硬，锯齿不衰减得那么快所以最亮。脉冲宽度从一半收窄，谐波能量向高次移动，声音先变薄再变尖。混叠是数字振荡器必须处理的问题，高音区谐波超过采样率一半时会折回可听范围，产生不协和的多余音；好的实现会用带限波形或过采样来抑制它。

## 数值怎么变成声音

波形决定基础亮度与谐波的奇偶，八度决定音区，微调与失谐让多个振荡器相互拍频，宽度因此变厚。脉冲宽度从一半收窄时，声音先变薄再变尖。锯齿适合主音与贝斯，方波适合空心主音，三角适合柔和铺底。

失谐的尺度感可以这样建立：两个振荡器相差很小的时候，声音像在慢慢起伏，宽度增加但不明显变脏；差得大一些，拍频变快，声音明显变宽也变粗糙。把其中一组降一个八度，基频关系变简单，厚度主要来自谐波而不是拍频。脉冲宽度从中心往任意一侧偏离，音色都会变薄，只是偏离方向决定偏亮还是偏闷。这些数值都是起点和示例，实际要按音源响应调整。

```image
{"src":"assets/images/prod-oscillators-and-waveforms.svg","alt":"振荡器与波形的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Oscillators and Waveforms: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在一个音色里依次选正弦、三角、方波、锯齿，同一个音高同一个力度，记录明暗与厚薄。
2. 给每个波形加同一个低通截止，听滤波后方波是否保留空洞、锯齿是否顺滑过渡。
3. 把脉冲宽度从中心逐渐收窄，标出声音由薄变尖的位置。
4. 用两个振荡器做轻微失谐，记录拍频由慢变快的听感变化。
5. 在高音区重复一次，听有没有混叠带来的多余音。
6. 把锯齿分别用作主音与贝斯，比较同一个波形在不同音区的表现。
7. 在实例里找到方波与锯齿的段落，核对听感与谐波表的预测是否一致。
8. 最后把波形选择写在音色说明里，注明它给后续滤波留下了什么。

## 耳朵要抓的点

先单独听方波与锯齿的同一个音，再各加低通。方波缺少偶次谐波，滤波后更容易留下空洞感；锯齿的谐波连续，扫动时过渡更顺。听两个失谐锯齿，注意拍频让声音变宽，也让它变脏。

对照时先固定音量，避免把亮度误当成响度。方波的空洞感来自缺失的偶次谐波，这一点在滤波后仍然存在；锯齿的谐波连续，低通扫过时是一层层递减而不是突然塌陷。失谐的锯齿要分别听单振荡器与双振荡器，宽度差别明显，但失真与CPU负担也随之增加。高音区要留意非谐波的多余音，那是混叠而不是音色设计。

```audiolab
{"type":"instrument","gm":"Lead 1 (square)","synth":"bowed","phrase":["A4","C5","E5","A5"],"label":"方波主音","label_en":"A square-wave lead","hint":"先听方波的空心感，再想象同一条旋律换成锯齿；高频会更满，边缘也更糙","hint_en":"Hear the hollow square, then imagine the same line on a saw; the top fills in and the edge roughens"}
```
## 具体案例

本页实例给出三种可对照的谐波形态。oga-000013 的方波主音叠在失真吉他之上仍可辨认，空心感正来自缺少偶次谐波，适合验证"波形决定底色"这一点。oga-000163 的锯齿主音谐波连续，与同曲的陶笛音色对照最清楚：一个谐波密集边缘锐利，一个接近正弦柔和。oga-000334 的单声部气氛铺底音色柔和，适合与方波、锯齿的锐利边缘对照，听完之后再回过来判断哪个起点适合做铺底。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 容易弄错的

以为波形只影响音色、不影响滤波后的表现；以为锯齿一定更响，其实亮度与响度不是一回事；以为相位无所谓，叠层时相位会改变瞬态。

还有一种误判是把混叠当成音色设计。高音区出现的不协和多余音往往来自谐波超过可表示范围后折回，应当用带限波形或降低音区处理，而不是加更多滤波去掩盖。另一个误区是把脉冲宽度当成音量旋钮，它移动的是谐波分布，不是整体电平。


## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 换波形后音色几乎没变 | 低通截止太低把差异都削掉 | 先开足截止听原始波形，再逐步关小 |
| 高音区出现刺耳的多余音 | 混叠，谐波超过可表示范围后折回 | 用带限波形或降低音区，不要只加滤波 |
| 锯齿听起来不够亮 | 把亮度当成响度去调音量 | 固定音量后再比较谐波密度 |
| 两个振荡器叠起来变脏 | 失谐量过大导致拍频太快 | 减小失谐，先要宽度再考虑厚度 |
| 脉冲波越调越闷 | 宽度偏离中心过大 | 把宽度退回接近中心的位置再听 |
| 滤波扫动的过渡不连续 | 波形谐波不连续或层间切换 | 换用谐波连续的锯齿再扫一次 |
| 实例里的音色与预期不符 | 只看了波形名没看后续处理 | 在库里回听完整音色，核对包络与滤波 |

## 练习与验收标准

练习一：在同一个音高上依次听四种基本波形，写出各自的明暗与奇偶特征。验收标准是能根据谐波表预测哪个波形经过低通后还会保留空洞感。

练习二：给方波与锯齿各加一次低通扫动。验收标准是能听出方波保留空洞核心而锯齿顺滑递减，并说明原因是谐波是否连续。

练习三：用两个振荡器做三档递增的失谐。验收标准是能指出从变宽到变脏的转折，并说出拍频速度与失谐量的关系。

练习四：在 oga-000163 里对照锯齿主音与陶笛。验收标准是能说明哪个起点适合做主音、哪个适合做柔和铺底，理由落在谐波构成而不是个人偏好。

## 相关条目

进一步对照：[[glossary:timbre]]、[[glossary:eq]]、[[instrument:prophet-5]]、[[period:modern]]。
:::

::: en

```image
{"src":"assets/images/prod-oscillators-and-waveforms-en.svg","alt":"振荡器与波形的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Oscillators and Waveforms: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Why reach for it

The first knob on many synths is the waveform. Sine, triangle, square and saw can all be a starting point, so what differs, and why does a change recolour everything?

The difference can be read from a checkable harmonic table: which partial numbers exist and how their amplitudes fall. A sine has only the fundamental. Triangle and square both have odd partials but fall at different rates. A saw contains every integer harmonic. Knowing the table, you can predict what survives a low-pass instead of guessing.

## Prerequisites and learning goals

Before starting, know that any periodic wave splits into a fundamental plus integer harmonics, a decomposition called Fourier analysis that you can use without computing it. Separating pitch, which comes from the fundamental, from tone, which comes from the harmonics, is enough. By the end you should be able to do four things: state the harmonic makeup of the four basic waves; predict what remains after a low-pass; widen a line with detuning and name the cost; and identify square and saw in the instances. The harmonic descriptions here are starting points and examples for scale, not exact parameters of any one device.

## How it works

Any periodic wave splits into a fundamental and integer harmonics. A sine has only the fundamental. A triangle carries odd harmonics falling as the square of the number, so it reads soft. A square also carries odd harmonics, falling more slowly, which gives the hollow, woody tone. A saw carries every harmonic and is the brightest and roughest. Pulse width redistributes the harmonics, and a narrow pulse sounds thinner and sharper. Real oscillators must manage aliasing, especially high up.

Whether partials are odd or even decides hollow versus full: missing even partials give a woody hollow, and adding them fills the tone. The rate of fall decides brightness: a triangle falling as the square is soft, a square falling as the first power is harder, and a saw falls slowly enough to be brightest. Narrowing pulse width pushes energy upward, so the tone first thins then sharpens. Aliasing is unavoidable in digital oscillators: harmonics above half the sample rate fold back into the audible range and add dissonant residue. Good implementations use band-limited waves or oversampling to suppress it.

## From numbers to sound

Waveform sets brightness and whether even harmonics exist. Octave sets register; fine tune and detune make oscillators beat and thicken the width. Narrowing pulse width first thins, then sharpens. Saws suit leads and basses, squares hollow leads, triangles soft pads.

Detuning can be scaled by ear: with a very small difference the sound slowly swells and widens without obvious dirt; with a larger difference the beating quickens and the tone becomes both wider and rougher. Dropping one group an octave simplifies the fundamental relation, so thickness comes from harmonics rather than beating. Moving pulse width away from centre in either direction thins the tone; the direction decides whether it brightens or dulls. These figures are starting points and examples, and should be adjusted to the instrument's response.

## Executable steps

1. On one patch, cycle sine, triangle, square and saw at the same pitch and velocity, noting brightness and weight.
2. Apply the same low-pass to each and listen for whether the square keeps its hollow core and the saw sweeps smoothly.
3. Narrow pulse width from centre gradually and mark where the tone changes from thin to sharp.
4. Detune two oscillators slightly and record the change from slow to fast beating.
5. Repeat in the upper register and listen for aliased residue.
6. Use the saw as a lead and then as a bass, comparing the same wave in two registers.
7. Find square and saw passages in the instances and compare what you hear with the harmonic table.
8. Finally write the waveform choice into the patch notes, stating what it leaves for later filtering.

## What the ear should catch

Hear a square and a saw on the same note, then add a low-pass to each. The square lacks even harmonics, so it keeps a hollow core after filtering; the saw has continuous harmonics and sweeps smoothly. Detune two saws and notice the beating widen the sound and dirty it at the same time.

Fix the level first so brightness is not mistaken for loudness. The square's hollow core comes from missing even partials and survives filtering; the saw decreases layer by layer rather than collapsing. For detuned saws, compare one oscillator with two: the width difference is clear, but distortion and CPU cost rise too. In the upper register, watch for non-harmonic residue, which is aliasing rather than design.

```audiolab
{"type":"instrument","gm":"Lead 1 (square)","synth":"bowed","phrase":["A4","C5","E5","A5"],"label":"A square-wave lead","label_en":"A square-wave lead","hint":"Hear the hollow square, then imagine the same line on a saw; the top fills in and the edge roughens","hint_en":"Hear the hollow square, then imagine the same line on a saw; the top fills in and the edge roughens"}
```
## A concrete case

The instances give three harmonic comparisons. oga-000013 keeps a square lead audible above a distorted guitar, its hollow core coming from missing even partials — a direct check that the waveform sets the base colour. oga-000163 has a continuous-harmonic saw lead, clearest against the ocarina timbre in the same piece: one dense and sharp, one close to a sine and soft. oga-000334 is a soft single-line pad, a contrast to the sharp edges of square and saw, useful for deciding which starting point suits a pad. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Easy to get wrong

That waveform affects only tone and not how a filter behaves; that a saw is always louder, when brightness and level are different things; that phase is irrelevant, when it changes transients in stacked layers.

Another misjudgement is mistaking aliasing for sound design. Dissonant residue high up usually means harmonics folded back after exceeding the representable range; use a band-limited wave or lower the register rather than hiding it under more filtering. Also avoid treating pulse width as a volume knob: it moves the harmonic distribution, not the overall level.


## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Changing the wave barely changes the tone | The low-pass is set too low and removes the difference | Open the cutoff and hear the raw wave, then close it gradually |
| Dissonant residue appears high up | Aliasing from harmonics folding back | Use a band-limited wave or lower the register, not more filtering |
| A saw does not sound bright enough | Brightness was confused with loudness | Fix the level before comparing harmonic density |
| Two oscillators sound dirty | Detuning too large and beating too fast | Reduce detune, aiming for width before weight |
| A pulse gets duller as you turn it | Width moved too far from centre | Return the width toward centre and listen again |
| A filter sweep steps instead of gliding | The wave's harmonics are discontinuous | Switch to a continuous-harmonic saw and sweep again |
| An instance does not match expectation | Only the wave name was read, not the later processing | Re-listen to the full patch and check envelope and filter |

## Exercises and acceptance criteria

Exercise one: listen to the four basic waves at one pitch and write down brightness and partial parity. The acceptance criterion is predicting from the harmonic table which wave keeps a hollow core after a low-pass.

Exercise two: sweep a low-pass once on a square and once on a saw. The acceptance criterion is hearing the square keep its hollow centre while the saw decreases smoothly, and explaining the reason in terms of harmonic continuity.

Exercise three: detune two oscillators in three increasing steps. The acceptance criterion is naming the point where width turns into dirt and relating beating speed to detune amount.

Exercise four: compare the saw lead with the ocarina in oga-000163. The acceptance criterion is saying which starting point suits a lead and which a soft pad, with reasons from harmonic makeup rather than preference.

## Related entries

See also: [[glossary:timbre]], [[glossary:eq]], [[instrument:prophet-5]], [[period:modern]].
:::

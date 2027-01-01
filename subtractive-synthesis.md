---
id: subtractive-synthesis
site: prod
cat: B3
title: 减法合成
title_en: Subtractive Synthesis
summary: 从富谐波波形出发，用滤波器与包络削出音色。
summary_en: Start with a harmonically rich waveform and carve the tone with a filter and envelope.
level: standard
tags: [合成, 减法, 滤波器, 包络]
tags_en: [synthesis, subtractive, filter, envelope]
alias: [减法合成, 模拟合成, subtractive, subtractive synthesis]
links:
  - "[[glossary:timbre]]"
  - "[[glossary:eq]]"
  - "[[instrument:minimoog]]"
  - "[[period:modern]]"
instances:
  - oga-000163 | 曲名与配器都指向锯齿主音，低通开合时明暗变化最直观
  - oga-000287 | 电子贝斯与锯齿主音分层，适合听滤波器怎样削掉高频
  - oga-000067 | 合成贝斯与方波、锯齿主音同场，滤波与共振的差别容易比较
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
## 难在哪

同样的振荡器，为什么有人做出铜管，有人做出风琴？减法合成要回答的是，音色不必从零叠加，可以先造一个谐波很满的波，再把不需要的部分削掉。

## 读者前提与学习目标

读这一节只需要先知道三件事：振荡器会产生波形，波形可以拆成一列谐波，滤波器会让某些频率少一些。不需要会读电路图，也不需要记住模拟合成器的历史。读完你应该能做到四件事：说清一条减法合成的信号链从哪到哪；预测截止、共振与包络量各自改变听感的哪个维度；从一个富谐波波形出发搭出一个可听的预设；用耳朵判断一个发闷或刺耳的预设该先动哪个旋钮。这一节里的数值都是起点和示例，用来建立手感，不是必须照抄的固定值。

## 工作方式

锯齿波包含全部整数倍谐波，方波只有奇次谐波，两者都比正弦波亮。滤波器接在振荡器之后，低通把截止频率以上的成分滚降；在截止处提升共振，会让某一频带先被听见。包络再让截止频率随按键时间移动，音头因此可能比持续段更亮。音量包络同时塑形起音与释放，两者合起来决定「像什么」。

## 数值怎么变成声音

截止频率决定明暗，共振决定截止点附近的突出程度，包络量决定音头比持续段亮多少。截止低时声音发闷，慢慢抬高会先露出中频，再出现齿音般的边缘；共振过高会盖住基频，甚至啸叫。键盘跟踪让高音区自动开大截止，避免越往高越暗。

```image
{"src":"assets/images/prod-subtractive-synthesis.svg","alt":"减法合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Subtractive Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 选一个富谐波波源，锯齿或方波都可以，先听干净的原样。
2. 接一个低通滤波器，把截止放在约 8 kHz 这个起点，共振从低位开始。
3. 把一条包络接到截止，包络量先给小一点，让音头略亮于持续段。
4. 另设音量包络，决定起音与释放的长短。
5. 打开键盘跟踪，让高音区自动开大截止。
6. 边弹边扫截止，从 8 kHz 往 300 Hz 方向移动，记录亮度与响度分别在哪一刻变化。
7. 再单独推共振，确认突出的是某个频带而不是整体变响。

以上顺序是可复现的操作框架，具体数值随波源与音区调整。

## 耳朵要抓的点

播一段锯齿和弦，把低通从 8 kHz 往下扫，注意不是音量变小，而是高频先退。再对比慢起音与快起音，前者像弦乐铺底，后者像拨弦。听贝斯时留意共振是否让某个音突出。

```audiolab
{"type":"instrument","gm":"Lead 2 (sawtooth)","synth":"bowed","phrase":["A3","C4","E4","A4"],"label":"锯齿和弦与滤波扫动","label_en":"Saw chord under a filter sweep","hint":"先听原样，再想象截止从 8 kHz 缓慢降到 300 Hz；听高频先退而不是音量先退","hint_en":"Hear it plain, then imagine the cutoff falling from 8 kHz to 300 Hz; the top goes before the level does"}
```

## 具体案例

用 oga-000163 做第一次验证：它是锯齿主音，低通开合时明暗变化最直观。先听原样，再把截止从 8 kHz 缓慢降到 300 Hz，检查是不是高频先退、音量后变。接着听 oga-000287，电子贝斯与锯齿主音分层，重点听滤波器怎样削掉高频而保留低音的体量。最后听 oga-000067，合成贝斯与方波、锯齿主音同场，把共振从低位推高，比较方波的奇次谐波与锯齿的全部谐波在截止处被抬起的差别。这三首都来自本页的实例列表，可以在库里直接核查，这里不额外假定任何测量数据。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 整体发闷，抬截止才亮 | 截止起点过低 | 把截止抬回约 8 kHz 起点，再往下扫 |
| 音头与持续段一样亮 | 包络量太小 | 增大截止包络量，重听音头 |
| 某个音突然尖叫 | 共振过高或接近自激 | 降低共振，检查是否叠了多层滤波 |
| 两层音色对不齐 | 滤波器改变相位 | 统一两层的滤波设置或重新对齐 |
| 高音区越弹越暗 | 键盘跟踪没开 | 打开键盘跟踪，让截止随音高上移 |

## 容易弄错的

以为减法合成只能模仿老式模拟琴；把共振当成越多越好的亮度开关；忽略滤波器也会改变响度与相位，叠层时因此对不齐。

## 练习与验收标准

练习一：用同一个锯齿波，分别做出偏铜管与偏风琴的两种音色，把截止、共振、包络量的设置写成两行文字。验收标准是能指出每种音色里哪一段谐波被削掉、哪一段被保留。

练习二：在 oga-000163 上按可执行步骤走一遍，写出高频与音量各自开始变化的大致顺序。验收标准是能说明为什么先听到高频退而不是先听到音量退。

练习三：找一个发闷的预设，只用截止、包络量、键盘跟踪三个控制去修正。验收标准是能定位到其中至少一个控制并说明修正前后听感的差别；做不到时回到失败案例表对照。

练习四：把一条锯齿音从起音到释放听完，写下你的截止、共振与包络量设置，再说明如果关掉键盘跟踪，高音区会出现什么问题。验收标准是能把键盘跟踪与截止位置联系起来，并给出一句可回听的验证方法。

## 相关条目

进一步对照：[[glossary:timbre]]、[[glossary:eq]]、[[instrument:minimoog]]、[[period:modern]]。
:::

::: en

```image
{"src":"assets/images/prod-subtractive-synthesis-en.svg","alt":"减法合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Subtractive Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it gets hard

Why does the same oscillator become a brass section in one patch and a harmonica in another? Subtractive synthesis starts with a harmonically rich wave and removes what the ear does not need.

## Prerequisites and learning goals

You only need three ideas before starting: an oscillator produces a waveform, a waveform can be split into a series of harmonics, and a filter reduces some frequencies more than others. No circuit diagrams and no analogue history are required. By the end you should be able to do four things: describe a subtractive signal chain from source to output; predict which dimension of the sound each of cutoff, resonance and envelope amount changes; build an audible patch starting from a rich waveform; and decide by ear which control to reach for when a patch sounds dull or harsh. Every number in this section is a starting point or an example for building intuition, not a value to copy permanently.

## The working principle

A sawtooth contains every integer harmonic, a square the odd ones, and both are brighter than a sine. A filter follows the oscillator; a low-pass rolls off everything above the cutoff. Resonance at the cutoff makes one band speak first. An envelope moves the cutoff over time, so the attack can be brighter than the sustain. A second envelope shapes level, and together they decide what instrument the ear hears.

## From numbers to sound

Cutoff sets brightness, resonance sets emphasis around the cutoff, and envelope amount sets how much brighter the attack is. A low cutoff sounds muffled; raising it reveals midrange and an edgy top. Too much resonance masks the fundamental and can whistle. Key tracking opens the cutoff in the high register so the top notes do not go dull.

## Executable steps

1. Pick a rich source, sawtooth or square, and hear it dry first.
2. Insert a low-pass filter, put the cutoff near 8 kHz as a starting point, and keep resonance low.
3. Route one envelope to cutoff with a small amount so the attack is slightly brighter than the sustain.
4. Set a separate amplitude envelope for attack and release length.
5. Enable key tracking so the cutoff opens in the high register.
6. Sweep the cutoff down from about 8 kHz toward 300 Hz while playing, and note when brightness and level each change.
7. Raise resonance on its own and confirm that a band is emphasised rather than the whole sound getting louder.

This order is a reproducible framework; the actual values move with the source and the register.

## What the ear should catch

Play a saw chord and sweep the low-pass down. Notice the level hardly drops while the top disappears. Compare a slow attack with a fast one; the first reads as a pad, the second as a pluck. On bass, hear whether resonance makes a note jump out.

```audiolab
{"type":"instrument","gm":"Lead 2 (sawtooth)","synth":"bowed","phrase":["A3","C4","E4","A4"],"label":"Saw chord under a filter sweep","label_en":"Saw chord under a filter sweep","hint":"Hear it plain, then imagine the cutoff falling from 8 kHz to 300 Hz; the top goes before the level does","hint_en":"Hear it plain, then imagine the cutoff falling from 8 kHz to 300 Hz; the top goes before the level does"}
```

## A concrete case

Use oga-000163 for the first check: it is a sawtooth lead where low-pass opening and closing make brightness change most directly. Hear it dry, then move the cutoff from about 8 kHz down to 300 Hz and check whether the top goes before the level. Next hear oga-000287, where an electronic bass and a sawtooth lead are layered; listen for how the filter removes high frequencies while keeping the body of the low end. Finally hear oga-000067, where a synth bass sits alongside square and sawtooth leads; raise resonance from low and compare how the odd harmonics of the square and the full harmonic series of the saw are lifted at the cutoff. All three come from this page's instance list and can be checked in the library; no extra measurement data is assumed here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Dull throughout, brightens only when cutoff is raised | Cutoff starting point too low | Return cutoff to the 8 kHz starting point, then sweep down |
| Attack and sustain equally bright | Envelope amount too small | Increase the cutoff envelope amount and re-listen to the attack |
| One note suddenly whistles | Resonance too high or near self-oscillation | Lower resonance and check for stacked filters |
| Two layers will not line up | The filter shifts phase | Match filter settings across layers or re-align them |
| Higher notes get duller | Key tracking is off | Enable key tracking so cutoff follows pitch |

## Easy to get wrong

That subtractive synthesis only imitates old analogue synths; that resonance is a brightness control; that a filter changes only tone, when it also shifts level and phase.

## Exercises and acceptance criteria

Exercise one: from one sawtooth, make two patches leaning toward brass and toward organ, and write down the cutoff, resonance and envelope amount for each as two lines. The acceptance criterion is being able to say which harmonics are removed and which are kept in each.

Exercise two: run through the executable steps on oga-000163 and write down the rough order in which the top and the level start changing. The acceptance criterion is explaining why the top recedes before the level does.

Exercise three: take a dull preset and correct it using only cutoff, envelope amount and key tracking. The acceptance criterion is locating at least one of those controls and describing the difference before and after; if you cannot, go back to the failure table.

Exercise four: listen to one sawtooth note from attack to release, write down your cutoff, resonance and envelope amount, then say what happens in the high register if key tracking is switched off. The acceptance criterion is linking key tracking to cutoff position and giving one verification method you can re-listen to.

## Related entries

See also: [[glossary:timbre]], [[glossary:eq]], [[instrument:minimoog]], [[period:modern]].
:::

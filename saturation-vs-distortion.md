---
id: saturation-vs-distortion
site: prod
cat: A7
title: 饱和与失真
title_en: Saturation vs Distortion
summary: 同样是非线性，饱和留住轮廓，失真改写轮廓。
summary_en: Both are nonlinear, yet saturation keeps the shape of a transient while distortion rewrites it.
level: standard
tags: [效果器, 饱和, 失真, 谐波]
tags_en: [effects, saturation, distortion, harmonics]
alias: [饱和与失真, 软削波, 硬削波, 过载, saturation vs distortion, overdrive]
links:
  - "[[glossary:clipping]]"
  - "[[glossary:bus]]"
  - "[[instrument:electric-guitar]]"
instances:
  - pdmx-000031 | 拉威尔《波莱罗》钢琴版力度层层增强，饱和与失真的分界随电平移动
  - oga-000004 | 战斗段落的合成器与打击密集，少量处理就会改变整体的硬度
  - mutopia-000005 | 古典吉他拨弦颗粒细，失真会先把指尖噪声一起放大
sources:
  - Zölzer, DAFX.
  - FabFilter, Saturn 2 user manual, drive, mix and oversampling controls.
  - Sound On Sound, saturation and harmonic distortion explained.
updated: 2026-12-18
order: 448
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能在插件里找到驱动量、混量、输出补偿与过采样这些控制，也能在同一句拨弦上做旁通对照。不需要先学谐波分析，但要知道两者都来自非线性，差别在曲线拐得多急、输入被推得多高。读完你应该能说明：为什么把饱和器推到失真器的位置，人声不会更厚；同一插件如何随驱动量从饱和过渡成失真；以及在一段拨弦上，靠什么对照判断起音是被保留还是被压平，并确认比较的是音色而不是谁更响。

把饱和器推到失真器的位置，人声不会更厚，只会更早变硬。两者都来自非线性，差别在曲线拐得多急、输入被推得多高。

## 曲线决定音色

饱和的传输曲线是软拐点，输入超过某点后增益缓慢下降，峰值被压圆，低次谐波先出现。失真的曲线接近硬拐点，越过阈值立刻削平，方波边缘带来大量高次谐波。同一个插件把驱动推高，饱和会过渡成失真，分界不在名字，而在工作点。轻柔演奏时几乎不出现，重击时突然变硬，说明曲线已经接近硬拐点。

把两者当作两种效果器，不如把它们看作同一条曲线上的两个工作点。软拐点让增益缓慢下降，峰值被压圆，低次谐波先出现；硬拐点越过阈值立刻削平，方波边缘带来大量高次谐波。驱动量越高，工作点越往硬拐点方向移动，于是饱和过渡成失真——分界不在效果器的名字，而在你把它推到了哪里。轻柔演奏时几乎不出现、重击时突然变硬，正说明曲线已接近硬拐点。理解这一点，就不会再问"哪个插件是饱和器"，而会问"我现在把它推到了哪里"。

## 一张对照

| 维度 | 饱和 | 失真 |
|---|---|---|
| 传输曲线 | 软拐点，渐进 | 硬拐点，突然 |
| 驱动量 | 少量，峰值变圆 | 大量，波形趋方 |
| 动态 | 起音保留 | 起音压平 |
| 谐波 | 低次为主，随电平变化 | 高次多，音色固定 |
| 常见位置 | 总线、人声、贝斯 | 吉他、合成器、音效 |

这张对照里最值得注意的是"动态"与"谐波"两行：饱和的起音被保留、低次谐波随电平变化，所以听起来更自然、更有弹性；失真的起音被压平、高次谐波多且音色固定，所以听起来更硬、更"效果化"。常见位置只是起点示例——总线、人声、贝斯常用饱和，吉他、合成器、音效常用失真，但风格决定一切。把这张表当成听辨清单，而不是选插件的规则：逐行确认你听到的是保留还是压平、是低次还是高次。

## 电平先于旋钮

非线性处理看见的是输入电平。前一环节的均衡推了 3 dB，饱和的量就跟着变。比较两种失真之前，先把输入对齐到同一响度，否则听到的只是谁更响。输入差 2 dB，谐波比例就会换一个档位；用固定设置对比两种插件，结论往往只是电平差。并联一点干声能保住起音，混量从一成开始试。

非线性处理看见的是进入它的电平，而不是面板上的驱动数字。前一环节均衡推了三分贝，饱和量就跟着变；比较两种失真之前不先对齐输入响度，听到的只是谁更响。这里的两分贝与三分贝是起点示例，用来说明电平差的敏感度：输入差两分贝，谐波比例就可能换一个档位。用固定设置对比两种插件，结论往往只是电平差。并联一点干声能保住起音，混量从一成开始试——这些数字都是起点，最终要按素材判断。

```audiolab
{"type":"instrument","gm":"Electric Guitar (clean)","synth":"plucked","phrase":["E2","E2","G2","A2","B2","E3"],"label":"从干净到推满的同一句","label_en":"One phrase from clean to driven","hint":"先听干净拨弦，再想驱动加大后，第二遍的起音是保留还是被压平","hint_en":"Hear the clean pluck, then ask whether the second pass keeps its attack or flattens it as drive rises"}
```

这段拨弦只提供干净素材，没有施加任何非线性处理。要核查饱和与失真的分界，必须在 DAW 里对同一句做驱动量递增的几版，匹配输出响度后逐版听起音是否被压平、谐波是否从低次转向高次。不匹配响度的对照只会听出谁更响，无法说明曲线的工作点在哪里。

## 用错的地方

没有过采样的失真器会在高频折叠，镲片与齿音先出现砂砾感。贝斯加失真后失去音高轮廓，多半是低频谐波堆得太密。多级串联把每一级都推一点，听到的是压缩而不是厚度。素材本身已经密，再叠饱和只会让混音失去层次。

用错的地方有共同特征：把非线性当成万能增厚工具。没有过采样的失真器会在高频折叠，镲片与齿音先出现砂砾感，这不是"味道"而是失真伪影。贝斯加失真后失去音高轮廓，多半是低频谐波堆得太密。多级串联每级都推一点，听到的是压缩而不是厚度。素材本身已经密，再叠饱和只会让混音失去层次。判断的起点始终是：当前需要处理的是音色、动态还是层次？非线性只解决其中一部分问题。

```image
{"src":"assets/images/prod-saturation-vs-distortion.svg","alt":"饱和与失真的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Saturation vs Distortion: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条拨弦或人声素材，保留干净旁通版，并把输出补偿打开，避免响度差干扰判断。
2. 把驱动量从低到高做几版，匹配输出响度后逐版听：起音是被保留还是被压平。
3. 在曲线接近硬拐点的那一版停一下，确认这正是你要的分界，而不是继续往上推。
4. 比较两种插件前，先把输入对齐到同一响度，再固定设置做对照，避免把电平差当成音色差。
5. 做一版并联干声，混量从一成开始试，确认起音是否回来、厚度是否还在。
6. 在高频密集素材上检查是否启用过采样，确认镲片与齿音没有出现砂砾感。

## 具体案例

场景一：同一句拨弦想从干净推到有力量。可核查的做法是做驱动量递增的几版，匹配响度后只听起音是否还保留；若起音被压平，说明工作点已经越过你要的分界。

场景二：比较两款失真插件。先把输入对齐到同一响度，再固定驱动设置做对照；若不对齐，结论只是谁更响。这里的电平差是起点示例，敏感到足以改变谐波比例。

场景三：贝斯加失真后失去音高轮廓。退回较小驱动量，检查低频谐波是否堆得太密；必要时改为并联一点干声，保住原有的轮廓。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 人声变硬而不变厚 | 驱动量是否过高 | 工作点越过软拐点进入硬拐点 | 退回驱动量，做旁通对照 |
| 两版只听出谁更响 | 输入与输出是否匹配 | 电平差掩盖了音色差 | 匹配响度后重做对照 |
| 镲片与齿音起砂 | 是否启用过采样 | 高频折叠失真 | 开启过采样或降低驱动 |
| 贝斯失去音高轮廓 | 低频谐波密度 | 低频谐波堆得太密 | 减小驱动或并联干声 |
| 多级串联后变压缩 | 每级驱动量 | 每级都推一点，动态累积 | 减少级数，只保留一级有效处理 |

排查顺序建议为：先匹配电平，再确认工作点，然后确认过采样，最后才讨论音色偏好。电平不匹配时，任何关于"哪个更厚"的结论都不可靠。

## 练习与验收标准

练习一：在同一句拨弦上做驱动量递增的几版，匹配响度后盲听。验收标准是你能指出起音从保留到压平的转折点，并说明这是工作点而非插件名字造成的。

练习二：比较两款插件，先对齐输入响度再做对照。验收标准是你能说明听到的差别来自音色，而不是电平。

练习三：在高频密集素材上开关过采样各做一版。验收标准是你能指出砂砾感是否来自折叠失真，并说明判断来自哪一次对照。

完成这三步后，面对新素材你应该先匹配电平，再找工作点，然后确认有没有伪影。如果第一反应是把驱动推满求厚度，回到排查表从匹配电平重新走一遍。

## 相关条目

进一步对照：[[glossary:clipping]]、[[glossary:bus]]、[[instrument:electric-guitar]]。
:::

::: en

```image
{"src":"assets/images/prod-saturation-vs-distortion-en.svg","alt":"饱和与失真的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Saturation vs Distortion: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can find drive, mix, output trim and oversampling controls on a plug-in and compare a plucked phrase with bypass. You do not need harmonic analysis, but you should know that both effects come from nonlinearity and differ in how abruptly the curve bends and how hard the input is pushed. By the end you should explain why driving a saturator to where a distortion lives makes a vocal harder, not thicker, how one plug-in moves from saturation into distortion as drive rises, and what comparison on a plucked phrase tells you whether the attack survives or flattens — and that the comparison is about tone, not which one is louder.

Drive a saturator to where a distortion pedal lives and a vocal does not get thicker; it hardens sooner. Both are nonlinear. The difference is how abruptly the curve bends and how hard the input is pushed.

## The curve sets the tone

Saturation uses a soft knee: past a point, gain falls gradually, peaks round off, and low-order harmonics appear first. Distortion approaches a hard knee, flattening everything above the threshold so square edges add many high harmonics. Push one plugin harder and saturation becomes distortion. The border is a working point, not a label. A stage that stays clean in soft playing and hardens under a heavy attack is already close to a hard knee.

Thinking of them as two kinds of effect is less useful than seeing them as two working points on one curve. A soft knee lets gain fall gradually, rounding peaks and adding low-order harmonics first; a hard knee flattens everything past the threshold, and square edges add many high harmonics. The higher the drive, the closer the working point moves toward the hard knee, so saturation becomes distortion — the border is where you have pushed it, not what the plug-in is called. A stage that stays clean in soft playing and hardens under a heavy attack is already near the hard knee. With that in mind, the question is no longer "which plug-in is a saturator" but "where have I pushed it".

## A side-by-side view

| Dimension | Saturation | Distortion |
|---|---|---|
| Transfer curve | Soft knee, gradual | Hard knee, abrupt |
| Drive | Little; peaks round | Much; waveform squares |
| Dynamics | Attack survives | Attack flattened |
| Harmonics | Mostly low order, level-dependent | Many high orders, fixed tone |
| Usual place | Bus, vocal, bass | Guitar, synth, sound design |

The most telling rows are dynamics and harmonics: saturation keeps the attack and its low-order harmonics change with level, so it sounds natural and springy; distortion flattens the attack and has many fixed high harmonics, so it sounds harder and more like an effect. Usual places are starting examples only — bus, vocal and bass for saturation; guitar, synth and sound design for distortion — with style deciding the rest. Use the table as a listening checklist rather than a rule for choosing plug-ins: confirm row by row whether the attack survives and whether the harmonics are low or high order.

## Level comes before the knob

A nonlinear stage sees input level. If the EQ before it adds 3 dB, the amount of saturation changes with it. Match input loudness before comparing two kinds of drive, or you only hear which one is louder. A 2 dB difference at the input moves the harmonic balance to another step; comparing two plugins at fixed settings then measures level, not character. Blend a little dry signal to keep the attack, starting around ten percent mix.

A nonlinear stage sees the level entering it, not the drive number on the panel. If the EQ before it adds three decibels, the saturation changes with it; comparing two distortions without matching input loudness means hearing only which is louder. The two- and three-decibel figures here are starting examples showing how sensitive level differences are: a two-decibel input difference can move the harmonic balance to another step, and comparing two plug-ins at fixed settings often measures level rather than character. Blending a little dry signal keeps the attack, with around ten percent mix as a starting point — again a starting figure, judged by ear.

```audiolab
{"type": "instrument", "gm": "Electric Guitar (clean)", "synth": "plucked", "phrase": ["E2", "E2", "G2", "A2", "B2", "E3"], "label": "One phrase from clean to driven", "label_en": "One phrase from clean to driven", "hint": "先听干净拨弦，再想驱动加大后，第二遍的起音是保留还是被压平", "hint_en": "Hear the clean pluck, then ask whether the second pass keeps its attack or flattens it as drive rises"}
```

This plucked phrase supplies clean material only; no nonlinearity is applied. To check the saturation-to-distortion border, make several versions of the same phrase in the DAW with rising drive, match output loudness and listen version by version: whether the attack survives and whether harmonics shift from low to high order. An unmatched comparison tells you only which is louder, not where the curve's working point sits.

## Where it goes wrong

A distortion stage without oversampling folds high frequencies, and cymbals and sibilance turn gritty first. Bass that loses its pitch outline usually has too many low harmonics packed together. Stack several gentle stages and the result is compression, not weight. On material that is already dense, more saturation only costs separation.

These failures share a habit: treating nonlinearity as a universal thickener. A distortion without oversampling folds high frequencies, and cymbals and sibilance turn gritty — that is an artefact, not flavour. Bass losing its pitch outline usually means low harmonics are packed too densely. Stack several gentle stages and you hear compression, not weight. On already dense material, more saturation only costs separation. The starting question is always whether the problem is tone, dynamics or separation; nonlinearity solves only part of it.

## Actionable steps

1. Pin one plucked or vocal passage, keep a clean bypassed version, and turn on output trim so loudness differences do not confuse the judgement.
2. Make versions from low to high drive, match output loudness and listen for whether the attack survives or flattens.
3. Pause at the version where the curve nears the hard knee and confirm that is the border you want, rather than pushing past it.
4. Before comparing two plug-ins, match input loudness first, then compare at fixed settings so level is not mistaken for tone.
5. Make one parallel-dry version, starting mix around ten percent, and check whether the attack returns without losing weight.
6. On high-frequency-dense material, check whether oversampling is on and confirm cymbals and sibilance stay free of grit.

## A concrete case

Case one: one plucked phrase you want to take from clean to powerful. A checkable approach is to make rising-drive versions, match loudness and listen only for whether the attack survives; if it flattens, the working point has passed the border you wanted.

Case two: comparing two distortion plug-ins. Match input loudness first, then compare at fixed settings; otherwise the conclusion is just about level. The level differences here are starting examples, sensitive enough to change the harmonic balance.

Case three: bass loses its pitch outline after distortion. Return to a smaller drive and check whether low harmonics are packed too densely; if needed, blend a little dry signal to keep the outline.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| A vocal hardens instead of thickening | Whether drive is too high | Working point passed the soft knee into the hard knee | Reduce drive and compare with bypass |
| Two versions differ only in loudness | Whether input and output are matched | Level difference masks tone | Match loudness and redo the comparison |
| Cymbals and sibilance turn gritty | Whether oversampling is on | High-frequency folding | Enable oversampling or lower drive |
| Bass loses its pitch outline | Density of low harmonics | Low harmonics packed too densely | Reduce drive or blend dry signal |
| Several stages sound compressed | Drive on each stage | Every stage pushed a little | Reduce the count to one effective stage |

Match levels first, then find the working point, then confirm oversampling, and only then discuss tonal preference. With mismatched levels, no conclusion about which is thicker is reliable.

## Exercises and acceptance

Exercise one: from one plucked phrase, make rising-drive versions and listen blind at matched loudness. You pass when you can identify the point where the attack shifts from surviving to flattened and say it came from the working point, not the plug-in's name.

Exercise two: compare two plug-ins after matching input loudness. You pass when you can say the difference came from tone rather than level.

Exercise three: on high-frequency-dense material, make versions with oversampling on and off. You pass when you can say whether grit came from folding and name the comparison behind the judgement.

With these done, a new passage should first prompt matched levels, then a working point, then a check for artefacts. If your first move is to push drive to maximum for weight, go back to the check table and start from matched levels.

## Related entries

See also: [[glossary:clipping]], [[glossary:bus]], [[instrument:electric-guitar]].
:::

---
id: multisampling-and-velocity-layers
site: prod
cat: B4
title: 多采样与力度层
title_en: Multisampling and Velocity Layers
summary: 音区与力度各录一层，键盘才不会像一台变调器。
summary_en: Separate samples per register and velocity keep a keyboard from sounding like a pitch shifter.
level: standard
tags: [多采样, 力度层, 采样器]
tags_en: [multisampling, velocity layers, sampler]
alias: [多采样, 力度层, 力度分层, velocity layer]
links:
  - "[[glossary:velocity]]"
  - "[[glossary:timbre]]"
  - "[[instrument:piano]]"
instances:
  - atepp-001114 | 肖邦《叙事曲》从极弱到极强，力度层不足时音色会突然换脸
  - atepp-005385 | 拉威尔《绞刑架》大量极弱和弦，考验弱力度层的细节
  - atepp-003121 | 贝多芬《迪亚贝利变奏曲》主题与进行曲段落在力度上跳变明显
sources:
  - Curtis Roads, The Computer Music Tutorial — 用于核对多采样与力度分层的概念。
  - The New Grove Dictionary of Music and Musicians, entry Piano — 用于核对力度与音色的关系。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 起点：一个问题

同一个钢琴音色，为什么轻弹和重弹的音色不一样，而不只是音量变小？

## 读者前提与学习目标

先承认一件事：力度改变的不只是响度，还改变发声方式。知道这一点，就能理解为什么一个样本加拉音量不够用。读完应做到四件事：说清音区层与力度层各解决什么问题；判断一次渐强里有没有突然换脸；为钢琴安排一套起点式的音区与层数；识别层数堆叠带来的内存与加载代价。文中的四到八层、一到两个音区样本都是起点和示例，用来建立配置感，不是固定设置。

## 背后的机制

真实乐器的力度变化会改变激励方式与共鸣。钢琴轻弹时，弦的振动集中在低次谐波，重弹时高次谐波迅速增加，音头也更亮。只用一个样本加音量包络，无法重现这种变化。多采样按音区与力度分别录音，力度层常见四到八层，层与层之间用阈值切换，并用音量与滤波微调做过渡。层数越多，切换越平滑，内存与加载时间也越高。音区层解决变调带来的共振偏移，力度层解决演奏方式带来的频谱变化，两者不能互相替代。

## 旋钮与做法

钢琴常用每八度一到两个音区样本，力度四到八层。弦乐与管乐的力度层可以少一些，但表情层要跟上。切换点放在演奏中较少停留的力度值，避免在长音中间跳层。层间过渡用短交叉淡化或轻微的音量补偿，不要用明显的滤波跳变。检查时弹一段极弱到极强的渐强。

```image
{"src":"assets/images/prod-multisampling-and-velocity-layers.svg","alt":"多采样与力度层的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Multisampling and Velocity Layers: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 确定素材的音域，按每八度一到两个样本的起点划分音区。
2. 在每个音区里确定力度层数，从四到八层这个起点考虑。
3. 把切换点放在演奏较少停留的力度值，避开长音常驻区。
4. 逐层录音或选样，确认弱层保留细节、强层增加高次泛音。
5. 在层间加短交叉淡化或轻微音量补偿，不要做明显滤波跳变。
6. 检查音区边界，确认变调没有把共振峰推到不自然的位置。
7. 弹一段从极弱到极强的渐强，标出任何突然换脸的时刻。
8. 评估层数带来的内存与加载代价，决定是否需要减层。

## 耳朵要抓的点

听渐强，注意音色是否在某一刻突然换了一张脸。听重复和弦，弱奏与强奏的泛音比例是否不同。听中音区到高音区的连续半音，注意有没有某个音突然变闷。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"轻与重不是同一张脸","label_en":"Soft and hard are not one face","hint":"切到真实音色再切回合成近似，注意强奏时高次泛音是否跟着增加，而不只是变响","hint_en":"Switch to the real timbre, then the synth approximation; hear whether hard playing adds upper partials rather than just level"}
```

## 具体案例

用 atepp-001114 做第一组：肖邦《叙事曲》从极弱到极强，力度层不足时音色会突然换脸，适合按渐强检查法找换脸时刻。第二组用 atepp-005385，拉威尔《绞刑架》大量极弱和弦，考验弱力度层的细节，重点听弱奏时低次谐波是否还在。第三组用 atepp-003121，贝多芬《迪亚贝利变奏曲》主题与进行曲段落在力度上跳变明显，适合检验切换点是否落在演奏常停留的值上。三首都来自本页实例列表，可以在库里核查；这里不给出层数或谐波的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 渐强中突然换脸 | 力度层太少或切换点太集中 | 加层或把切换点分散到少用力度 |
| 弱奏只剩音量没有细节 | 弱层录音或选样不足 | 补录弱层，确认低次谐波保留 |
| 长音中间跳层 | 切换点落在常驻力度 | 把切换点移到不常停留的值 |
| 高音区突然变闷 | 音区层共振偏移 | 增加该音区的样本或调整分界 |
| 层过渡像滤波扫动 | 层间做了明显滤波跳变 | 改用短淡化与轻微音量补偿 |
| 加载很慢 | 层数超出需要 | 减少层数，保留听感差别最大的几层 |

## 容易弄错的

以为力度层只是音量档位；以为层数越多越真实；以为音区层可以随意取整。

## 练习与验收标准

练习一：为一架钢琴设计音区与力度层的配置表，写出每八度样本数与力度层数。验收标准是能说明音区层与力度层各自解决什么问题。

练习二：在 atepp-001114 上听一段渐强，标出音色换脸的位置。验收标准是能把换脸与力度层不足联系起来，而不是只说「变响了」。

练习三：找一处弱奏只剩音量的音色，只改弱层选样与层间过渡去修正。验收标准是能说明弱层细节与音量档位的区别，并给出修正前后的一句对比。

练习四：把力度层数减到只剩一层，再与原来的多层版本并排听一段渐强。验收标准是能指出层数减少后最先消失的听感细节，并说明它对应哪一层。

## 相关条目

进一步对照：[[glossary:velocity]]、[[glossary:timbre]]、[[instrument:piano]]。
:::

::: en

```image
{"src":"assets/images/prod-multisampling-and-velocity-layers-en.svg","alt":"多采样与力度层的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Multisampling and Velocity Layers: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Starting point: a problem

On one piano patch, why does a soft note differ in colour from a hard one, not just in volume?

## Prerequisites and learning goals

Start by accepting one thing: dynamics change more than loudness — they change how the sound is produced. With that in place, it is clear why one sample with a volume envelope is not enough. By the end you should be able to do four things: say which problem key zones solve and which velocity layers solve; hear whether a crescendo changes face at some point; arrange a starting configuration of zones and layers for a piano; and recognise the memory and load cost of stacking layers. The four to eight layers and one or two samples per octave here are starting points and examples for building a sense of configuration, not fixed settings.

## The mechanism

On a real instrument, dynamics change the excitation and resonance of the string or air column. A soft piano strike concentrates energy in low partials; a hard strike adds upper partials quickly and brightens the attack. One sample plus a volume envelope cannot do that. Multisampling records separate zones and velocity layers, often four to eight, switched by thresholds and smoothed with level and filter offset. More layers mean smoother switches but more memory and load time. Key zones address transposition's resonance shift; velocity layers address the spectral change of playing style, and neither replaces the other.

## Knobs and practice

Pianos often use one or two samples per octave and four to eight velocity layers. Strings and winds use fewer, but expression layers still matter. Put switch points where players rarely hold, so a sustained note does not jump mid-breath. Use short crossfades or gentle level compensation between layers, not an obvious filter jump. Test with a slow crescendo from silence to full force.

## Executable steps

1. Determine the range of the source and divide it at roughly one or two samples per octave.
2. Decide the number of velocity layers in each zone, starting from the four to eight range.
3. Place switch points where players rarely hold, away from long-note sustain levels.
4. Record or select each layer, confirming soft layers keep detail and hard layers add upper partials.
5. Add a short crossfade or gentle level compensation between layers, with no obvious filter jump.
6. Check zone boundaries for transposition pushing resonance into unnatural places.
7. Play a crescendo from very soft to very loud and mark any moment the colour changes face.
8. Weigh the memory and load cost of the layers and decide whether fewer will do.

## What the ear catches

Hear a crescendo and notice whether the tone changes face at some point. Hear repeated chords and compare partial balance between soft and hard. Hear a chromatic run upward and listen for a note that suddenly turns dull.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5"], "label": "Soft and hard are not one face", "label_en": "Soft and hard are not one face", "hint": "Switch to the real timbre, then the synth approximation; hear whether hard playing adds upper partials rather than just level", "hint_en": "Switch to the real timbre, then the synth approximation; hear whether hard playing adds upper partials rather than just level"}
```

## A concrete case

Use atepp-001114 for the first pair: a Chopin Ballade runs from very soft to very loud, and insufficient velocity layers make the tone change face, which suits the crescendo check. The second is atepp-005385, Ravel's Gibet, with many very soft chords that test detail in the soft layer; listen for whether low partials remain on soft playing. The third is atepp-003121, Beethoven's Diabelli Variations, whose theme and march sections jump clearly in dynamics, ideal for checking whether switch points land on values players hold. All three come from this page's instance list and can be checked in the library; no measured layer counts or partial figures are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The tone changes face during a crescendo | Too few layers or clustered switch points | Add layers or spread the switch points over less-used velocities |
| Soft playing is only level, no detail | Soft layer recording or selection too thin | Re-record the soft layer and confirm low partials remain |
| A long note jumps layers mid-way | Switch point on a held velocity | Move the switch away from values players hold |
| A high note suddenly turns dull | Resonance shift in the key zone | Add a sample for that register or move the split |
| The transition sounds like a filter sweep | An obvious filter jump between layers | Use a short fade and gentle level compensation instead |
| Loading is slow | More layers than needed | Reduce layers, keeping those with the clearest audible difference |

## Easy to get wrong

That velocity layers are just volume steps; that more layers are always more realistic; that key zones can be rounded off freely.

## Exercises and acceptance criteria

Exercise one: design a zone and layer table for a piano and write down samples per octave and velocity layers. The acceptance criterion is saying which problem key zones solve and which velocity layers solve.

Exercise two: listen to a crescendo on atepp-001114 and mark where the tone changes face. The acceptance criterion is linking the change to insufficient velocity layers rather than just saying it got louder.

Exercise three: find a timbre where soft playing is only level and fix it using soft-layer selection and transitions only. The acceptance criterion is explaining soft-layer detail versus volume steps, plus one sentence of comparison before and after.

Exercise four: reduce the velocity layers to one and listen to a crescendo beside the original multi-layer version. The acceptance criterion is naming the detail that disappears first and saying which layer it belonged to.

## Related entries

See also: [[glossary:velocity]], [[glossary:timbre]], [[instrument:piano]].
:::

---
id: interactive-adaptive-music
site: prod
cat: A9
title: 交互音乐与自适应音频
title_en: Interactive and Adaptive Music
summary: 分层、分支与参数化，让音乐随战斗强度与探索状态连续变化。
summary_en: Layers, branches and parameters let music change continuously with combat intensity and exploration.
level: core
tags: [交互音乐, 自适应音频, 分层, 状态切换, 游戏]
tags_en: [interactive music, adaptive audio, layering, state change, games]
alias: [交互音乐, 自适应音乐, interactive music, adaptive music]
links:
  - "[[glossary:stems]]"
  - "[[glossary:automation]]"
  - "[[glossary:cue]]"
instances:
  - oga-000004 | 战斗曲 battle 01，可作高强度层的参考，听鼓组与低音如何维持推力
  - oga-000031 | 氛围循环 creepy-ambient-loop，适合当作低强度层，观察它如何长期不抢注意力
  - oga-000011 | Boss 曲 boss 01，材料更密，可对比普通战斗与 Boss 战的分层差别
sources:
  - Collins, Karen，Game Sound（MIT Press）— 自适应与交互音乐分类核对，未引用
  - Marks, Aaron，The Complete Guide to Game Audio（Focal Press）— 分层与过渡实现核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
自适应音乐把一条曲子拆成若干层或若干段，由游戏状态决定哪一层响起、哪一段接上。玩家听到的是一个连续变化的结果。

## 问题

如果战斗开始就硬切一首新曲，音乐会打断沉浸感。如果始终播放同一首，强度又跟不上局势。自适应要解决的是切换的平滑与状态的可读性。

## 交互或流程

常见做法是垂直分层与水平重组。垂直分层让同一段音乐的高强度层随时淡入，水平重组则在段落之间跳转。参数可以是生命值、敌人数量或距离。设计时先定状态，再定每层负责什么，最后才写音符。

## 做法与判断

层数控制在三到五层，每层都要能单独成立。切换阈值留出迟滞，避免玩家在边界来回触发。判断标准是闭眼听能否说出当前状态；若说不出来，说明层的区分不够，而不是音量不够。

## 听什么

听战斗曲的鼓与低音怎样单独撑住节奏，听氛围循环怎样在长时间里保持稳定，再听 Boss 曲多出来的高频与打击乐。演示用弦乐叠一个长音，再逐层加入，听感如何从安静变成紧张。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C3","G3","C4","E4","G4","C5"],"label":"逐层加入的弦乐","label_en":"Strings entering layer by layer","hint":"每两个音当作一层，听厚度怎样改变紧张度","hint_en":"Hear each pair of notes as a layer, and how thickness changes the tension"}
```

## 常见误解

自适应不是随机播放，规则必须可预测。分层越多也不越好，层数过多会让混音失去空间。另一点，过渡时间通常以毫秒到几秒计，写得太快会像故障。

## 读者前提与学习目标：这是什么

前提：你能听出同一段音乐里逐层加入的配器，知道淡入淡出与触发阈值是什么意思。学完要能用一张状态表判断自适应音乐是否成立：每个状态是否可听辨、层数是否克制、切换是否有迟滞。下文的层数、毫秒与分贝都是起点，具体关卡按玩法调整。四要素对应四件事：是什么指分层与分支的机制，为什么指连续性与可读性的约束，怎么听出来靠本页 audiolab，哪里容易错在末尾表里逐条排查。

## 为什么这些判据成立

战斗开始就硬切一首新曲会打断沉浸感，始终播放同一首又跟不上局势；自适应要解决的是切换的平滑与状态的可读性。垂直分层让同一段音乐的高强度层随时淡入，水平重组在段落之间跳转，两者都要求每层能单独成立。层数控制在三到五层，是因为层太多会让混音失去空间，耳朵也分不出状态。切换阈值留出迟滞，是为了避免玩家在边界来回触发。判断标准是闭眼听能否说出当前状态；说不出来，是层的区分不够，而不是音量不够。过渡时间通常以毫秒到几秒计，写得太快会像故障。

```image
{"src":"assets/images/prod-interactive-adaptive-music.svg","alt":"交互音乐与自适应音频的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Interactive and Adaptive Music: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先定状态：列出探索、战斗、Boss、休息等状态，写清每个状态由哪个参数触发。
2. 给每层分工：底层维持调性与脉冲，中层加和声与低音，高层给高点与打击；每层都能单独成立。
3. 把层数控制在三到五层作为起点，层多时先合并相近职能的层。
4. 给切换阈值留迟滞：进入与退出用不同门槛，避免边界来回触发。
5. 设置过渡：以毫秒到几秒为起点，写得太快会像故障，太慢则跟不上画面。
6. 听本页 audiolab，每两个音当作一层，听厚度怎样改变紧张度，再闭眼说出当前状态。

## 具体案例

示例一：垂直分层战斗曲。起点写法是底层鼓与低音维持脉冲，玩家接近敌人时淡入中层铜管，进入战斗再淡入高层打击；撤掉高层后底层仍成立。示例二：氛围循环。低强度层长期不抢注意力，用缓慢的参数变化维持听感，长时间播放也不疲劳。示例三：Boss 战。比普通战斗多出高频与打击乐，材料更密，但状态切换仍靠迟滞与过渡，不靠硬切。三例的共同点是：状态先定、层能独立、切换可预测。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 切换打断沉浸 | 硬切新曲 | 起点：改分层淡入并留过渡时间 |
| 状态听不出来 | 层区分不够 | 起点：让每层有独特音区或节奏 |
| 边界反复触发 | 阈值没留迟滞 | 起点：进出用不同门槛 |
| 混音失去空间 | 层数过多 | 起点：合并相近职能的层到三到五层 |
| 过渡像故障 | 时间太短 | 起点：以毫秒到几秒为起点 |
| 长时间听疲劳 | 层内没有变化 | 起点：用参数做缓慢变化而不是加层 |

## 练习与验收标准

练习一：为一段关卡列出状态表与触发参数。验收：每个状态都有唯一可听辨的层组合。练习二：把同一段音乐分三层写出进入与退出门槛。验收：进出门槛不同，边界不会来回触发。练习三：闭眼听三段自适应片段，说出当前状态。验收：三段都说对，且能说出靠哪一层判断。三项全过，才说明你把自适应音乐当成了一张可核查的状态表。

## 相关条目

进一步对照：[[glossary:stems]]、[[glossary:automation]]、[[glossary:cue]]。
:::

::: en
Adaptive music splits a piece into layers or segments, and the game state decides which layer sounds and which segment comes next. What the player hears is a continuous result.

```image
{"src":"assets/images/prod-interactive-adaptive-music-en.svg","alt":"交互音乐与自适应音频的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Interactive and Adaptive Music: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Hard-cutting to a new track when combat starts breaks immersion. One track throughout fails to follow the situation. Adaptive music must make transitions smooth and states legible.

## Interaction or workflow

The usual methods are vertical layering and horizontal re-sequencing. Vertical layering fades a high-intensity layer in and out of the same music; horizontal re-sequencing jumps between segments. Parameters can be health, enemy count or distance. Define the states and each layer's role before writing notes.

## Practice and judgement

Keep three to five layers, each able to stand alone. Add hysteresis to the switch thresholds so the player cannot trigger them back and forth at the boundary. The test is whether a listener with eyes closed can name the state. If not, the layers are not distinct enough; the answer is not more volume.

## What to listen for

Hear drums and bass hold the rhythm alone in the battle cue, the ambient loop stay steady over a long stretch, and the boss cue add high end and percussion. The demo stacks a string chord one layer at a time; hear the mood turn from calm to tense.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C3", "G3", "C4", "E4", "G4", "C5"], "label": "Strings entering layer by layer", "label_en": "Strings entering layer by layer", "hint": "每两个音当作一层，听厚度怎样改变紧张度", "hint_en": "Hear each pair of notes as a layer, and how thickness changes the tension"}
```

## Common misunderstandings

Adaptive is not random playback; its rules must be predictable. More layers are not better, since too many leave no room in the mix. Transitions are measured in milliseconds to seconds; too fast sounds like a glitch.

## Prerequisites and learning goals: what this is

You can hear layers entering the same piece and you know what a fade and a trigger threshold are. By the end you should use one state table to judge adaptive music: whether each state is audible, whether the layer count is restrained, and whether switches carry hysteresis. Layer counts, milliseconds and decibels below are starting points; set them to the gameplay. The four signals map to four questions: what layering and branching are, why continuity and legibility constrain them, how to hear it in the audiolab, and where it goes wrong in the table at the end.

## Why these criteria hold

Hard-cutting a new track when combat starts breaks immersion, and one track throughout fails to follow the situation; adaptive music needs smooth switching and legible states. Vertical layering fades a high-intensity layer into the same music, while horizontal re-sequencing jumps between segments, and both require each layer to stand alone. Keep three to five layers as a starting point because too many leave no room in the mix and the ear cannot tell the states apart. Add hysteresis to thresholds so the player cannot trigger them back and forth at the boundary. The test is whether a listener with eyes closed can name the state; if not, the layers are not distinct enough, not too quiet. Transitions run from milliseconds to seconds; too fast sounds like a glitch.

## Executable steps: how to hear it

1. Define the states first: exploration, combat, boss, rest, and write which parameter triggers each.
2. Give each layer a job: the base holds key and pulse, the middle adds harmony and bass, the top adds peaks and percussion; each layer stands alone.
3. Keep three to five layers as a starting point; merge layers with similar jobs when there are more.
4. Add hysteresis to thresholds: enter and exit at different levels so the boundary cannot retrigger.
5. Set transitions from milliseconds to seconds as a starting point; too fast is a glitch and too slow lags the picture.
6. Hear the audiolab, treating each pair of notes as a layer; notice how thickness changes tension, then name the state with eyes closed.

## A concrete case

Case one, a vertically layered battle cue. Starting point: drums and bass hold the pulse at the base, mid brass fades in as the player nears an enemy, and top percussion enters on combat; the base still stands with the top removed. Case two, an ambient loop. The low-intensity layer never grabs attention, and slow parameter changes keep it alive over a long stretch without fatigue. Case three, a boss fight. Compared with ordinary combat it adds high end and percussion with denser material, yet the switch still relies on hysteresis and transitions rather than a hard cut. All three share one rule: states defined first, layers standing alone, switches predictable.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Switching breaks immersion | Hard cut to a new track | Starting point: layered fades with a transition window |
| State cannot be named | Layers not distinct enough | Starting point: give each layer its own register or rhythm |
| Boundary retriggers | No hysteresis on thresholds | Starting point: enter and exit at different levels |
| Mix loses its space | Too many layers | Starting point: merge similar jobs down to three to five layers |
| Transition sounds like a glitch | Window too short | Starting point: milliseconds to seconds as a starting point |
| Long playback fatigues | No change inside a layer | Starting point: slow parameter change instead of adding layers |

## Exercises and acceptance criteria

Exercise one: list a state table and trigger parameters for a level. Pass: every state has a unique audible layer combination. Exercise two: write enter and exit thresholds for three layers of the same piece. Pass: the two thresholds differ and the boundary cannot retrigger. Exercise three: listen to three adaptive excerpts with eyes closed and name the state. Pass: all three correct, with the deciding layer named. Pass all three and you are reading adaptive music as a checkable state table.

## Related entries

See also: [[glossary:stems]], [[glossary:automation]], [[glossary:cue]].
:::

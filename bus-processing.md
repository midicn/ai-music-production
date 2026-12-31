---
id: bus-processing
site: prod
cat: A6
title: 总线的处理
title_en: Bus Processing
summary: 总线只做全局粘合与控峰，单轨的问题要回到单轨解决。
summary_en: The bus glues and controls peaks; problems belonging to one track must go back to that track.
level: core
tags: [混音, 总线, 压缩, 粘合]
tags_en: [mixing, bus, compression, glue]
alias: [总线处理, 总线压缩, bus processing]
links:
  - "[[glossary:bus]]"
  - "[[glossary:compressor]]"
  - "[[glossary:eq]]"
  - "[[instrument:drum-kit]]"
instances:
  - oga-000011 | 密集游戏配乐的声部参照，尚未施加总线压缩（C1） | Dense game-music parts without bus compression (C1)
  - musicnet-000019 | 赋格声部参照，总线EQ效果需要另做处理对照（C1） | Fugal-part reference; bus-EQ effects require a separate processing comparison (C1)
  - groove-000010 | 鼓组长循环的源素材，不包含总线处理前后版本（C1） | A source drum loop without before-and-after bus processing (C1)
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, mix bus processing.
  - David Gibson, The Art of Mixing, subgroup and master bus strategy.
  - "https://en.wikipedia.org/wiki/Special:Search?search=Bus%20Processing · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
总线处理最容易被当成让混音专业起来的捷径：在母线上挂一个压缩器，声音好像立刻紧凑了。但总线不是万能胶，它只做全局粘合与控峰；属于某一轨的问题，回到那一轨解决往往更干净。

## 读者前提与学习目标

读这一条前，应已知道总线把多条轨道汇到同一路径，也明白压缩器由阈值、启动、释放等参数控制。不必记住某种总线压缩器的品牌设置，但要能听出音头是否被保留、安静段是否被抬高。读完应能做到：说清进入总线的轨道和返回信号如何处理；在匹配响度的前提下比较旁通与处理；判断某个问题是单轨问题还是全局问题。相关术语可回查 [[glossary:bus]]、[[glossary:compressor]] 与 [[glossary:eq]]。

## 问题

总线把多个信号汇到共同路径，可用于分组平衡、共享效果或整体动态处理。是否从混音开始就带着总线压缩工作，是工作方式选择；关键是知道它改变了什么，并保留足够余量。

从开始就挂总线压缩是一种工作方式，混完再加是另一种，两者没有绝对高下。前者让所有平衡决策都在处理后听感下进行，后者便于先获得干净平衡。真正要有意识的是余量：总线压缩和后续处理会改变峰值，余量留得不够，最后阶段就会被迫补救。看清总线在做什么，比争论哪种工作方式正确更重要。

## 目标与判断

先确认进入总线的是哪些轨道、返回信号是否会被再次处理，再匹配处理与旁通的响度。若单个过响声部一直触发全组衰减，可先调整该声部、检测滤波或编配。衰减量是否合适由目标与素材决定，不以超过某个dB数就判错。

判断的第一步是画清路由：哪些轨道进总线，效果返回是否也进来被二次处理。第二步是匹配响度，否则响一点的版本自然显得更好。若某个声部每次都把全组压下去，正确动作是回到那个声部降低电平或调整检测滤波，而不是把总线压得更狠。衰减量没有通用上限，由你要的密度、控峰或泵动感决定，超过某个 dB 就判错的说法站不住脚。

```image
{"src":"assets/images/prod-bus-processing.svg","alt":"总线的处理的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bus Processing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 画一遍路由，确认进入总线的轨道与效果返回是否会被再次处理。
2. 把组内平衡做稳，确保没有哪一轨靠总线处理才听得见。
3. 插入总线处理器，先只做一个参数的变化，其余保持默认或原位。
4. 匹配处理与旁通的响度，在同一小节上反复切换比较。
5. 听启动是否保留所需音头、释放是否在下一次重拍前恢复、EQ是否改动了不想改的声部。
6. 记录输出补偿，按要密度、控峰还是明显泵动分别调整并保存版本。

## 做法

把组内平衡做稳后，一次只改一个总线参数。听启动时间是否保留所需音头，释放是否在下一次重拍前恢复，EQ是否改动了不想改的声部。记录输出补偿；想要密度、控峰或明显泵动时，会需要不同设置。

一次只改一个参数是从单轨处理沿用过来的好习惯，在总线上更重要，因为一处变化会作用到所有声部。启动太快会削掉音头，太慢会让瞬态冲过去；释放太慢会让下一次重拍仍处在压下去的状态，太快会让音量忽上忽下。EQ改动的是整体频段，某个声部依赖的高频可能被一起切掉。记录输出补偿能让不同设置之间的比较保持公平。密度、控峰、泵动是三种不同目标，对应不同设置，不要把一种的参数套到另一种上。

## 具体案例

oga-000011 是密集游戏配乐的声部参照，尚未施加总线压缩。密集声部最容易听出总线压缩带来的粘合：把同一组声部分别做压缩与旁通对照，可以判断密度是否改善，可按 ID 检索核对。

musicnet-000019 是赋格声部参照，总线 EQ 的效果需要另做处理对照，素材本身不带前后版本，因此不能拿它宣称某种 EQ 更好。groove-000010 是鼓组长循环的源素材，不包含总线处理前后版本，适合作为自己动手做对照的起点。三条素材都真实存在，都没有预设处理版本，比较实验要自己完成。

## 听什么

在同一小节的全组音频上比较，先看重音、低频与主线的关系，再听安静段是否被带起。不要把单音示例的音色变化当作整个总线的检测行为。

同一小节里信息密度最高，最容易听出重音和低频是否还站得住，也最容易听出安静段被抬高多少。单音示例只能说明音色变化，不能说明检测器如何对整组信号反应，所以不能用它推断总线行为。下面这段多音高音色只是一个参照，并没有总线处理器；把同一组轨道送入总线后，才可比较压缩、均衡和旁通结果。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","G4","E4","B4"],"label":"多音高音色参照","label_en":"Multi-pitch timbre reference","hint":"这里没有总线处理器。将同一组轨道送入总线后，才可比较压缩、均衡和旁通结果。","hint_en":"There is no bus processor in this block. Route the same tracks through a bus to compare compression, EQ and bypass."}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 单个过响声部一直触发全组衰减 | 该声部电平、检测滤波、编配 | 回到该声部调整，而不是加大总线压缩 |
| 处理前后响度不一致 | 是否做了输出补偿 | 匹配响度后重比，记录补偿值 |
| 音头被削平 | 启动时间是否过快 | 放慢启动，保留所需瞬态 |
| 下一次重拍仍被压着 | 释放时间是否过慢 | 加快释放，让电平及时恢复 |
| 某些声部的高频被一起切掉 | 总线 EQ 是否误伤 | 缩小 EQ 范围，或回到单轨处理 |
| 出现非预期反馈或信号叠加 | 返回信号是否被再次送入总线 | 检查路由，避免重复处理 |

## 常见误解

总线处理既可影响峰值，也可影响响度和音色。分组数量不代表制作水平；每多一条路由，都应能说明它的用途并检查没有非预期反馈。

有人以为总线压缩只控峰值，实际上它也改变响度和音色。也有人以为分组越多越专业，结果每条路由都没有明确用途还引入了反馈。判断一条总线是否该存在，就看能不能一句话说清它做什么，以及关掉它是否真的少了什么。说不清又关不掉，往往是路由出了问题。

## 练习与验收标准

做三个练习。第一，在同一小节上做总线压缩的旁通比较，先匹配响度，再记录音头、安静段和低频的变化。第二，故意让一个声部偏响，观察它是否反复触发全组衰减，然后回到该声部调整，比较两种做法。第三，分别以密度、控峰和泵动为目标各存一版设置，写出三者在启动、释放和衰减量上的差别。

验收标准是：能画出自己工程的路由并说清每条总线的用途；能在匹配响度后可靠地比较旁通与处理；能把单轨问题和全局问题分开处理。做到这三点，总线处理就从追求专业的修饰变成了有明确职责的工具。
:::

::: en
Bus processing is easily mistaken for a shortcut to a professional mix: put a compressor on the master and things seem tighter instantly. But a bus is not universal glue; it does global bonding and peak control. Problems belonging to one track are usually cleaner to fix at that track.

```image
{"src":"assets/images/prod-bus-processing-en.svg","alt":"总线的处理的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bus Processing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that a bus combines several tracks onto one path, and that a compressor is governed by threshold, attack, release and similar controls. You need not memorise a particular bus compressor's settings, but you should hear whether attacks survive and whether quiet passages are lifted. By the end you should be able to: say which tracks feed the bus and how returns are handled; compare bypass and processing at matched loudness; and decide whether a problem is track-specific or global. Revisit [[glossary:bus]], [[glossary:compressor]] and [[glossary:eq]] for terminology.

## The problem

A bus combines signals for group balance, shared effects or collective dynamic processing. Mixing into a bus compressor from the start is a workflow choice; understand what it changes and retain sufficient headroom.

Working into a bus compressor from the start is one workflow; adding it after the mix is another, and neither is universally right. The former makes every balance decision under processed conditions, the latter helps you obtain a clean balance first. What matters is intention and headroom: bus compression and later processing change peaks, and insufficient margin forces rescue work at the end. Knowing what the bus is doing beats arguing over which workflow is correct.

## Goal and judgement

Confirm which tracks feed the bus and whether returns are processed again, then loudness-match bypass and active paths. If one loud part constantly ducks the group, adjust that part, detector filtering or arrangement. Suitable gain reduction depends on the aim and material rather than a universal dB limit.

The first step is to draw the routing: which tracks enter the bus and whether effect returns enter and get processed twice. The second is to match loudness, or the louder version will simply seem better. If one part keeps pushing the whole group down, the right move is to lower that part or adjust detector filtering, not to compress the bus harder. There is no universal ceiling for gain reduction; it follows the density, peak control or pumping you want, so a rule about a fixed dB count does not hold.

## Actionable steps

1. Draw the routing once, confirming which tracks feed the bus and whether returns are processed again.
2. Stabilise the group balance so no track is audible only because of bus processing.
3. Insert the bus processor and change one parameter at a time, leaving the rest in place.
4. Loudness-match bypass and processing, switching back and forth on the same bar.
5. Check whether attack keeps the needed transient, release recovers before the next accent, and EQ leaves intended parts alone.
6. Log output compensation, then adjust and save separate versions for density, peak control and deliberate pumping.

## Method

After stabilising group balance, change one bus parameter at a time. Check attack retention, recovery before the next accent and whether EQ alters unintended parts. Log output compensation: density, peak control and deliberate pumping need different settings.

Changing one parameter at a time matters more on a bus than on a single track because every change acts on all parts. Too-fast attack shaves the transient; too-slow attack lets it through; release that is too slow leaves the next accent still ducked, while too-fast release makes level bounce. Bus EQ affects a whole frequency range, so a high band some part depends on may be cut too. Logging output compensation keeps comparisons fair. Density, peak control and pumping are three different aims with different settings; do not paste one set onto another.

## Concrete cases

oga-000011 is dense game-music parts without bus compression. Dense parts reveal the glue most clearly: run the same group with and without compression to judge whether density improves. It can be checked by ID.

musicnet-000019 is a fugal-part reference, and bus-EQ effects need a separate comparison because the material carries no before-and-after versions; it cannot support a claim about one EQ setting. groove-000010 is a source drum loop without before-and-after bus processing, a good starting point for building your own comparison. All three are real entries without pre-made processed versions, so the experiment must be done yourself.

## What to listen for

Compare the same bar of grouped audio, examining accents, bass and the lead, then whether quiet passages are lifted. A timbre change in a single-note example does not establish the detector behaviour of the full bus.

One bar carries the most information: it shows whether accents and bass still stand and how far quiet passages are lifted. A single-note example only shows a timbre change, not how the detector reacts to the whole group, so it cannot establish bus behaviour. The multi-pitch passage below is a reference with no bus processor; route the same tracks through a bus to compare compression, EQ and bypass.

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","G4","E4","B4"],"label":"Multi-pitch timbre reference","label_en":"Multi-pitch timbre reference","hint":"There is no bus processor in this block. Route the same tracks through a bus to compare compression, EQ and bypass.","hint_en":"There is no bus processor in this block. Route the same tracks through a bus to compare compression, EQ and bypass."}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| One loud part keeps ducking the group | That part's level, detector filtering, arrangement | Fix at the part, not by compressing the bus harder |
| Bypass and processing differ in loudness | Whether output compensation was applied | Match loudness and re-compare, log the offset |
| Transient attack shaved off | Attack time too fast | Slow the attack and keep the needed transient |
| Next accent still ducked | Release time too slow | Speed up release so level recovers |
| High band of some part cut away | Bus EQ harming it | Narrow the EQ range, or treat at the track |
| Unexpected feedback or summed signal | Whether returns are fed into the bus again | Check routing and avoid double processing |

## Common misconceptions

Bus processing can affect peaks, loudness and timbre. Group count does not measure production skill; each added route should have a purpose and no unintended feedback.

Some believe bus compression only controls peaks when it also changes loudness and tone. Others think more groups mean a more professional mix, ending up with routes that have no purpose and introduce feedback. A good test of a bus is whether you can say in one sentence what it does and whether turning it off actually removes something. If you cannot explain it and cannot remove it, the routing is probably at fault.

## Exercises and acceptance criteria

Run three exercises. First, bypass-compare bus compression on the same bar: match loudness first, then log changes in attack, quiet passages and bass. Second, deliberately push one part louder, watch it repeatedly duck the group, then fix it at the part and compare the two approaches. Third, save one version each aimed at density, peak control and pumping, and write the differences in attack, release and gain reduction.

The acceptance criteria are these: you can draw your session's routing and state each bus's purpose; you can reliably compare bypass and processing at matched loudness; and you can separate track-level problems from global ones. Reach that point and bus processing turns from a badge of professionalism into a tool with a clear job.
:::

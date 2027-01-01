---
id: quantize
site: prod
cat: B2
title: 量化
title_en: Quantise
summary: 把演奏的音头吸到网格上，用强度决定吸多少。
summary_en: Pulls performed attacks onto a grid, with strength deciding how far each note moves.
level: standard
tags: [音序, 量化, 节奏, 网格]
tags_en: [sequencing, quantise, rhythm, grid]
alias: [量化, 对齐网格, 音符吸附, quantize, quantise, quantization]
links:
  - "[[glossary:tempo]]"
  - "[[glossary:velocity]]"
  - "[[instrument:sequencer]]"
instances:
  - groove-000664 | 新奥尔良第二线鼓型，节奏骨架清楚，适合对照网格
  - atepp-000195 | 月光的速度自由起伏，量化会削掉呼吸
  - groove-000725 | 嘻哈鼓循环，踩镲的微差最容易被听出
sources:
  - 量化的网格分辨率与强度混合，对照音序软件说明整理。
  - 音频切片量化的边界处理（数字音频工作流惯例）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
量化把音头吸到最近的网格线上，强度决定吸过去多少。

## 卡住的地方

演奏的音头总会偏离节拍，偏得整齐是律动，偏得零散是拖沓。量化要解决后者，而不是把所有偏差抹平。

## 背后的机制

引擎读每个音的起点，找最近的网格点，再按强度在原点与格点之间取中间值。网格可以是十六分、八分三连或摇摆格；音符终点与力度默认不动。音频的量化要先切片，再移动切片边界。

## 旋钮与做法

先选能容纳最短音值的网格，宁可粗一点；强度从一半开始试，听不出改善再提高；只量化音头，保留尾音；三连音材料不要用直网格；鼓组保留人性的微差，贝斯与和弦可以更贴格。

## 耳朵要抓的点

听音头是否一齐，以及重音有没有被吸走。踩镲与底鼓的关系最能暴露过度量化，军鼓稍微靠后常更有推力。

## 容易弄错的

量化不能修复写错的音符，也不能自动产生律动。百分之百贴格不是标准答案，很多时候一半强度更自然。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e e e e e e e e","bpm":100,"label":"八分音符的网格","label_en":"An eighth-note grid","hint":"听每一拍被切成两半","hint_en":"Hear each beat split in two"}
```

## 读者前提与学习目标：这是什么

读这一节前，你只要知道演奏的音头很少正好落在网格线上，也知道网格可以有不同分辨率与摇摆设置。不必先学完整的音序软件操作，但要分清三件事：网格决定音头被吸向哪里、强度决定吸过去多少、量化只处理起点而不默认动终点与力度。学完应能回答三个问题：量化是什么，为什么偏得整齐是律动而偏得零散是拖沓，以及如何用强度与网格选择保住呼吸。下文的十六分、八分三连、摇摆格与一半强度都是起点和示例，用来建立尺度感，不是固定答案；真正的判断来自你自己的回听。

## 为什么这些判据成立

演奏的音头总会偏离节拍，偏得整齐是律动，偏得零散是拖沓，所以量化要解决后者而不是把所有偏差抹平。引擎读每个音的起点、找最近的网格点、再按强度在原点与格点之间取中间值，这就是强度的意义：它决定移动多少，而不是简单地开或关。网格可以是十六分、八分三连或摇摆格，是因为不同材料需要不同的格；三连音材料不要用直网格，正是这个道理。音符终点与力度默认不动，是为了让量化只处理起点，尾音与力度仍由演奏决定。音频的量化要先切片、再移动切片边界，是因为音频没有可编辑的音符起点，只能处理切片。先选能容纳最短音值的网格、宁可粗一点，是因为太细的网格会把正常偏差都吸走。强度从一半开始试、听不出改善再提高，是因为百分之百贴格不是标准答案，很多时候一半强度更自然。鼓组保留人性的微差、贝斯与和弦可以更贴格，是因为不同声部对整齐的耐受不同。踩镲与底鼓的关系最能暴露过度量化、军鼓稍微靠后常更有推力，说明听感判断必须回到具体声部关系。量化不能修复写错的音符，也不能自动产生律动，因为它只移动音头位置，不改变音高与演奏意图。

```image
{"src":"assets/images/prod-quantize.svg","alt":"量化的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Quantise: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先选网格：起点是能容纳最短音值的分辨率，常见十六分或八分三连，宁可粗一点也不要过细。
2. 设强度：起点是一半强度，听不出改善再提高；不要把百分之百贴格当标准答案。
3. 只量化音头：起点是确认终点与力度默认不动，尾音仍由演奏决定。
4. 区分材料：起点是三连音材料用八分三连或摇摆格，不用直网格；贝斯与和弦可以更贴格，鼓组保留微差。
5. 处理音频：起点是先切片，再移动切片边界，而不是当作可编辑音符处理。
6. 听声部关系：起点是听踩镲与底鼓的关系是否暴露过度量化，军鼓稍微靠后是否更有推力。
7. 检查重音：起点是听重音有没有被吸走，音头是否一齐；若重音消失，回到强度设置。
8. 回到本页 audiolab，听每一拍被切成两半，再想哪些音头会被吸到格上；若听到节奏失去呼吸，起点是降低强度或改回更粗的网格。

## 具体案例

示例一：groove-000664，新奥尔良第二线鼓型，节奏骨架清楚，适合对照网格；起点是先用十六分网格、一半强度量化一遍，再回听律动是否被抹平。示例二：atepp-000195，月光的速度自由起伏，量化会削掉呼吸；起点是只量化音头、保留尾音，并比较不同强度下呼吸还在不在。示例三：groove-000725，嘻哈鼓循环，踩镲的微差最容易被听出；起点是专门听踩镲与底鼓的关系，判断微差是被保留还是被吸走。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，网格与强度都只是起点，结论要来自你自己的回听。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 节奏失去呼吸 | 强度过高或网格过细 | 起点是回到一半强度与更粗的网格 |
| 三连音被拉直 | 用了直网格 | 起点是改用八分三连或摇摆格 |
| 重音被吸走 | 强度把音头全推到格点 | 起点是降低强度，只量化音头 |
| 尾音被切短 | 量化动了终点 | 起点是确认终点与力度默认不动 |
| 音频量化后边界不对 | 没有先切片 | 起点是先切片，再移动切片边界 |
| 鼓循环变僵硬 | 鼓组微差被抹平 | 起点是保留人性微差，只让贝斯与和弦贴格 |

## 练习与验收标准

练习一：在 groove-000664 上用十六分网格与一半强度量化一遍。验收：能说明为什么强度从一半开始、百分之百贴格不是标准答案。练习二：在 atepp-000195 上比较量化前后的呼吸。验收：能说明只量化音头、保留尾音为什么重要，并指出量化不能自动产生律动。练习三：在 groove-000725 上专门听踩镲与底鼓的关系。验收：能指出微差如何暴露过度量化，并说明军鼓稍微靠后为何更有推力。练习四：对三连音材料分别用直网格与八分三连网格。验收：能说明为什么三连音材料不要用直网格，以及网格要能容纳最短音值。四项全过，才说明你能把量化当成可核查的编辑决定。

## 相关条目

进一步对照：[[glossary:tempo]]、[[glossary:velocity]]、[[instrument:sequencer]]。
:::

::: en
Quantise pulls each attack to the nearest grid line, and strength decides how far it travels.

```image
{"src":"assets/images/prod-quantize-en.svg","alt":"量化的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Quantise: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it snags

Attacks always sit off the beat; an even offset is groove, a scattered one is drag. Quantise fixes the second, not every deviation.

## The mechanism

The engine reads each note start, finds the nearest grid point, and blends between origin and grid by strength. The grid can be a sixteenth, an eighth triplet or a swing grid; note ends and velocity stay put by default. Audio is sliced first, and then slice edges move.

## Settings and practice

Choose the coarsest grid that still holds the shortest value, start strength at half and raise it only if the result is unclear. Quantise onsets and keep tails, never put triplets on a straight grid, and leave drum micro-timing while bass and chords can sit tighter.

## What the ear catches

Hear whether attacks lock and whether accents are pulled away. The hat-to-kick relation exposes over-quantising, while a slightly late snare adds push.

## Common misunderstandings

Quantise cannot fix wrong notes or create groove. Full snapping is not the goal, and half strength is often more natural.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "e e e e e e e e", "bpm": 100, "label": "An eighth-note grid", "label_en": "An eighth-note grid", "hint": "听每一拍被切成两半", "hint_en": "Hear each beat split in two"}
```

## Prerequisites and learning goals: what this is

Before reading, you only need to know that performed attacks rarely fall exactly on grid lines and that a grid can have different resolutions and swing settings. You need no full sequencer workflow first, but you must separate three things: the grid decides where an attack is pulled, strength decides how far, and quantisation handles starts without moving ends or velocity by default. By the end you should answer three questions: what quantisation is, why an even offset is groove while a scattered one is drag, and how grid and strength choices preserve the breath. The sixteenth, eighth triplet, swing grid and half strength below are starting points and examples for a sense of scale, not fixed answers; the real judgement comes from your own listening.

## Why these criteria hold

Attacks always sit off the beat; an even offset is groove, a scattered one is drag, so quantisation fixes the second rather than flattening every deviation. The engine reads each start, finds the nearest grid point and blends between origin and grid by strength — that is what strength means: how far the note moves, not a simple on or off. The grid can be a sixteenth, an eighth triplet or a swing grid because different material needs different grids, and triplets must not go on a straight grid for exactly that reason. Note ends and velocity stay put by default so quantisation handles only starts and the tail and dynamics remain with the performance. Audio must be sliced first and then slice edges moved because audio has no editable note start. Choosing a grid that holds the shortest value, and favouring a coarser one, matters because an overly fine grid pulls away normal deviations. Starting strength at half and raising it only when the result stays unclear matters because full snapping is not the goal and half strength is often more natural. Drums keep their micro-timing while bass and chords sit tighter because parts tolerate uniformness differently. The hat-to-kick relation exposing over-quantising and a slightly late snare adding push show that judgement must return to specific part relationships. Quantisation cannot fix wrong notes or create groove because it only moves attacks, not pitch or intent.

## Executable steps: how to hear it

1. Choose the grid first: start with the resolution that holds the shortest note value, often a sixteenth or eighth triplet, favouring coarser over finer.
2. Set strength: start at half and raise only if the result stays unclear; do not treat full snapping as the goal.
3. Quantise onsets only: start by confirming ends and velocity stay put and the tail still belongs to the performance.
4. Distinguish material: start with eighth-triplet or swing grids for triplet material, never a straight grid; bass and chords can sit tighter while drums keep micro-timing.
5. Handle audio: start by slicing first and then moving slice edges rather than treating audio as editable notes.
6. Listen to part relationships: start with the hat-to-kick relation for over-quantising and whether a slightly late snare adds push.
7. Check accents: start by hearing whether accents were pulled away and attacks locked; if accents vanish, return to the strength setting.
8. Return to the audiolab on this page and hear each beat split in two, then picture which attacks would be pulled to a cell; if the rhythm loses its breath, start by lowering strength or returning to a coarser grid.

## A concrete case

Case one, groove-000664, a second-line New Orleans drum pattern with a clear rhythmic foundation suited to grid comparison: start with a sixteenth grid at half strength and listen to whether the groove is flattened. Case two, atepp-000195, "Moonlight", whose free tempo would lose its breath under quantisation: start by quantising onsets only and keeping tails, then compare whether the breath survives at different strengths. Case three, groove-000725, a hip-hop drum loop where hi-hat micro-differences are easiest to hear: start by listening specifically to the hat-to-kick relation and deciding whether the micro-differences were kept or pulled away. All three are in this page's instance list and can be re-listened to in the library; no figures beyond hearing are given here, and grids and strengths are starting points only. The conclusion must come from your own listening.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Rhythm loses its breath | Strength too high or grid too fine | Start with half strength and a coarser grid |
| Triplets pulled straight | A straight grid was used | Start with an eighth-triplet or swing grid |
| Accents pulled away | Strength pushed every attack to the grid | Start by lowering strength and quantising onsets only |
| Tails cut short | Quantisation moved note ends | Start by confirming ends and velocity stay put |
| Audio slice edges wrong | Audio was not sliced first | Start by slicing, then moving slice edges |
| Drum loop stiffens | Drum micro-timing flattened | Start by keeping human micro-differences and letting only bass and chords sit tight |

## Exercises and acceptance criteria

Exercise one: quantise groove-000664 with a sixteenth grid at half strength. Pass: you can say why strength starts at half and full snapping is not the goal. Exercise two: compare the breath before and after quantising atepp-000195. Pass: you can say why quantising onsets and keeping tails matters and that quantisation cannot create groove. Exercise three: listen specifically to the hat-to-kick relation in groove-000725. Pass: you can name how micro-differences expose over-quantising and why a slightly late snare adds push. Exercise four: quantise triplet material with a straight grid and an eighth-triplet grid. Pass: you can explain why triplets must not go on a straight grid and that the grid must hold the shortest note value. Pass all four and you can treat quantisation as a checkable editing decision.

## Related entries

See also: [[glossary:tempo]], [[glossary:velocity]], [[instrument:sequencer]].
:::

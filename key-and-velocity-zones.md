---
id: key-and-velocity-zones
site: prod
cat: B4
title: 采样映射
title_en: Key and Velocity Zones
summary: 键区与力度区把演奏切成格子，格线两侧的音色要接得上。
summary_en: Key and velocity zones cut performance into cells, and the sound must join across each border.
level: standard
tags: [采样映射, 键区, 力度区]
tags_en: [sample mapping, key zones, velocity zones]
alias: [采样映射, 键区, 力度区, key zone]
links:
  - "[[glossary:pitch]]"
  - "[[glossary:velocity]]"
  - "[[instrument:samplers]]"
instances:
  - atepp-005536 | 《侏儒》在极低与极高音区之间跳跃，键区分界点很容易听出来
  - pdmx-002097 | 《野蜂飞舞》高速经过高音区，键区接缝会被快速音群放大
  - pdmx-000183 | 《安魂曲》从低音声部到高音独唱，跨度覆盖多个键区
sources:
  - Curtis Roads, The Computer Music Tutorial — 用于核对键区与力度区的映射做法。
  - MIDI Association, General MIDI 1 Sound Set — 用于核对鼓组键位范围。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 要解决的事

一个采样器里几十个样本，按键时它怎么知道该用哪一个？

## 读者前提与学习目标

你只要知道两件事：音高有高低，力度有强弱。映射就是把这两把尺子切成格子，再给每格指定一个样本。读完应做到四件事：说清键区与力度区分别管什么；在键盘上找到一处音色变薄的分界；判断一次音色变化是换了样本还是只改了音量；按 GM 鼓映射核对键位。文中的 64 与 96、35 到 81 都是起点和示例，用来定位分界，不是必须照抄的设置。

## 背后的机制

采样映射把键盘与力度切成网格，每个格子指向一个样本。键区负责音高，力度区负责演奏强度，两者交叉形成二维表。映射的边界叫分界点，分界点两侧若来自不同录音，音色会有细微跳变。设计时让分界点落在使用较少的音上，并让相邻样本的音区略有重叠，切换时用交叉淡化或力度渐变。鼓组是另一套映射，每个键对应一个独立样本，不再按音高变调。映射表还记录调音、声像与输出通道。

## 旋钮与做法

钢琴类每八度一个键区，分界点避开常用音。贝斯与吉他可以更密，因为低音区变调感更明显。力度分界常放在 64 与 96 附近，避开演奏最常停留的中间值。鼓组按 GM 鼓映射排键，保留 35 到 81 的标准位置。检查映射时从最低音到最高音弹半音阶，听有没有突然变薄的音。

```image
{"src":"assets/images/prod-key-and-velocity-zones.svg","alt":"采样映射的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Key and Velocity Zones: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 列出素材覆盖的音域，决定每个键区需要几个样本。
2. 给每个键区标出一个分界点，尽量避开常用音与长音。
3. 让相邻键区在边界两侧略有重叠，准备交叉淡化。
4. 按力度把每个键区切成若干层，把分界放在 64 与 96 这类起点附近。
5. 逐格填入样本，记录调音、声像与输出通道。
6. 鼓组改用独立键位，按 GM 映射排到 35 到 81 的标准位置。
7. 从最低音到最高音弹半音阶，标记音色变薄的位置。
8. 对同一音弹轻与重，确认换的是样本而不是只改了音量。

## 耳朵要抓的点

听跨分界点的半音，注意音色是否从厚变薄。听同一音的高力度与低力度，判断是换了样本还是只改了音量。听鼓组每个键，确认键位与音色对得上。听极端音区，确认最高与最低的样本没有超出录制范围。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["A1","A2","A3","A4","A5","A6"],"label":"从最低到最高","label_en":"Lowest to highest","hint":"听这串跨音区的音，注意音色在哪一段变薄，那通常就是键区分界的位置","hint_en":"Hear this run across registers; where the colour thins is usually a key-zone split"}
```

## 具体案例

用 atepp-005536 做第一组：《侏儒》在极低与极高音区之间跳跃，键区分界点很容易听出来，适合按半音阶检查法找出变薄位置。第二组用 pdmx-002097，《野蜂飞舞》高速经过高音区，键区接缝会被快速音群放大，重点听快速经过时有没有一格突然变薄。第三组用 pdmx-000183，《安魂曲》从低音声部到高音独唱，跨度覆盖多个键区，适合确认最高与最低样本没有超出录制范围。三首都来自本页实例列表，可以在库里核查；这里不给出分界点的具体音名或测量数据。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 某个半音突然变薄 | 分界点落在常用音上 | 把分界移到较少使用的音 |
| 长音中间换了音色 | 力度层在长音中跳变 | 把力度分界移开演奏常停留的值 |
| 轻弹重弹只是变响 | 力度层没换成样本 | 确认力度区指向不同样本 |
| 鼓键音色对不上 | 键位偏离 GM 映射 | 按 35 到 81 的标准位置重排 |
| 极端音区音色不自然 | 样本超出录制范围 | 缩小键区或补录该音区 |
| 边界处有跳变 | 相邻区没有重叠淡化 | 加入轻微重叠与交叉淡化 |

## 容易弄错的

以为一个样本可以覆盖整个键盘；以为分界点越多越好；以为鼓组也按音高变调。

## 练习与验收标准

练习一：给一个钢琴音色画出键区与力度区的二维表，写出每个分界点的位置。验收标准是能说明分界点为什么避开常用音与长音。

练习二：在 pdmx-002097 上听快速经过高音区的一段，标出可能的键区接缝。验收标准是能用半音阶变薄作为判断依据，而不是凭猜。

练习三：找一处轻弹重弹只变响的映射，只改力度区设置去修正。验收标准是能说明换样本与改音量的区别，并给出修正前后的一句对比。

练习四：在一台采样器上先关掉力度层再打开，比较同一段渐强的变化。验收标准是能说明力度层换了样本而不是只改了音量，并写出一处你听到的分界。

## 相关条目

进一步对照：[[glossary:pitch]]、[[glossary:velocity]]、[[instrument:samplers]]。
:::

::: en

```image
{"src":"assets/images/prod-key-and-velocity-zones-en.svg","alt":"采样映射的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Key and Velocity Zones: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem to solve

With dozens of samples inside a sampler, how does a keypress know which to use?

## Prerequisites and learning goals

You only need two ideas: pitch goes low to high and velocity goes soft to hard. Mapping simply cuts those two rulers into cells and assigns a sample to each. By the end you should be able to do four things: say what key zones and velocity zones each control; find a split where the colour thins on the keyboard; judge whether a change swapped the sample or only the level; and check drum keys against the GM map. The 64 and 96 values and the 35 to 81 range here are starting points and examples for locating splits, not settings to copy.

## The mechanism

Mapping cuts the keyboard and velocity range into a grid, and each cell points to a sample. Key zones handle pitch, velocity zones handle playing strength, and together they form a two-dimensional table. Boundaries are split points; if the two sides come from different recordings, the colour shifts. Designers place splits on less-used notes and let neighbouring zones overlap, smoothing the switch with a crossfade or velocity fade. Drum kits use another map, where each key is an independent sample and transposition stops. The map stores tuning, pan and output routing.

## Knobs and practice

Pianos usually take one key zone per octave, with splits away from common notes. Basses and guitars can be denser; transposition is more audible low down. Velocity splits often sit near 64 and 96, away from values players hold. Drum kits follow the GM map and keep standard 35 to 81 positions. To check a map, play a chromatic scale from bottom to top and listen for a thin spot.

## Executable steps

1. List the range the source material covers and decide how many samples each key zone needs.
2. Mark one split per zone, keeping it away from common notes and long notes.
3. Let neighbouring zones overlap slightly across the split and prepare a crossfade.
4. Divide each zone by velocity into layers, putting splits near starting values such as 64 and 96.
5. Fill each cell with a sample and record tuning, pan and output routing.
6. Switch drum kits to independent keys arranged at the GM positions 35 to 81.
7. Play a chromatic scale from lowest to highest and mark every place the colour thins.
8. Play one note soft and hard and confirm the sample changed rather than only the level.

## What the ear catches

Hear semitones across a split and notice whether the tone thins. Hear one note at high and low velocity; did the sample change or only the level? Hear every drum key and confirm the match. Hear the extremes and confirm both samples stay inside their recorded range.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["A1", "A2", "A3", "A4", "A5", "A6"], "label": "Lowest to highest", "label_en": "Lowest to highest", "hint": "Hear this run across registers; where the colour thins is usually a key-zone split", "hint_en": "Hear this run across registers; where the colour thins is usually a key-zone split"}
```

## A concrete case

Use atepp-005536 for the first pair: the piece leaps between the very low and very high registers, so key-zone splits are easy to hear, which suits the chromatic check. The second is pdmx-002097, "Flight of the Bumblebee", whose fast run through the high register magnifies a seam; listen for one cell that thins as the notes fly by. The third is pdmx-000183, a Requiem moving from low voices to a high solo, covering several zones, which suits checking that the extreme samples stay inside their recorded range. All three come from this page's instance list and can be checked in the library; no specific split notes or measurement figures are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| One semitone suddenly thins | Split sits on a common note | Move the split to a less-used note |
| A long note changes colour mid-way | Velocity layer jumps inside a held note | Move the velocity split away from values players hold |
| Soft and hard only change level | Velocity zones do not point to different samples | Confirm the zones select different samples |
| Drum keys do not match | Keys drift from the GM map | Re-arrange to the standard 35 to 81 positions |
| Extreme notes sound unnatural | Sample outside its recorded range | Narrow the zone or record that register |
| A jump at the boundary | Neighbouring zones lack overlap or fade | Add slight overlap and a crossfade |

## Easy to get wrong

That one sample covers the keyboard; that more splits are better; that drum kits are transposed by pitch.

## Exercises and acceptance criteria

Exercise one: draw the key and velocity grid for a piano patch and write down each split. The acceptance criterion is explaining why splits avoid common notes and long notes.

Exercise two: on pdmx-002097 listen to a fast high-register passage and mark the likely key-zone seam. The acceptance criterion is using a thinning semitone as evidence rather than guessing.

Exercise three: find a mapping where soft and hard only change level and fix it using velocity-zone settings only. The acceptance criterion is explaining swapped samples versus level change, plus one sentence of comparison before and after.

Exercise four: on a sampler turn velocity layers off and then on, and compare the same crescendo. The acceptance criterion is saying that velocity layers swap samples rather than only level, plus one split you could hear.

## Related entries

See also: [[glossary:pitch]], [[glossary:velocity]], [[instrument:samplers]].
:::

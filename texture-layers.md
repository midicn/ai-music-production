---
id: texture-layers
site: prod
cat: A2
title: 织体层次
title_en: Texture Layers
summary: 把同时发声的声音分成可数的层，再决定谁前谁后。
summary_en: Split simultaneous sound into countable layers, then decide what sits in front.
level: standard
tags: [编曲, 织体, 层次]
tags_en: [arranging, texture, layers]
alias: [织体层次, 层次感, texture layers, layering]
links:
  - "[[glossary:texture]]"
  - "[[glossary:doubling]]"
  - "[[instrument:cello]]"
  - "[[period:classical]]"
instances:
  - musicnet-000067 | 贝多芬第十五弦乐四重奏首乐章，四件弦乐器分占旋律、对位、和声与低音四层
  - oga-000001 | 游戏管弦小品，弦乐、铜管与打击分层进入，适合数清同时发声的层数
  - cyberhymnal-003945 | 管风琴圣咏，右手旋律与左手和弦只构成两层，可作层数最少的对照
sources:
  - The New Grove Dictionary of Music and Musicians, 2nd ed., entry Texture（Oxford University Press），用于核对织体分类
  - Wallace Berry, Structural Functions in Music（Prentice-Hall, 1976），用于核对层次与音区的关系
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
一段音乐听起来满或空，往往不是音轨数量的问题，而是同时发声的东西没有分层。先回答这一刻有几层在动，各自做什么。

## 问题
层数不清时，加音轨只会更糊。先判断哪些声音承担同一功能，才能决定留下谁。

## 织体或频段
常见分层是低音、和声、节奏、旋律，再加一条对位或装饰层。层不等于轨道，两把提琴齐奏同一旋律只算一层，钢琴左右手也可能同时占两层。层与层靠音区、音色和节奏型分开，而不是靠音量硬推。

## 做法与判断
先写下每层的功能，再删掉功能重复的层。旋律层留出容易记住的轮廓，和声层用长音或分解音型并避开旋律的换气点，低音层保住根音与拍点。层数增加时，每层的信息量要减少。

## 听什么
独奏或纯钢琴版本里，旋律与伴奏的界线最清楚。换成四重奏后，跟着同一条旋律，听它怎样从一件乐器交到另一层。若所有层同时做切分，重心会消失。

## 常见误解
层多不等于丰富，齐奏也不等于加厚。让织体变厚的，是各层在音区与节奏上互相让路。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C3","G3","E4","C5","G5","E5","C5","G4"],"label":"四层逐渐叠起","label_en":"Four layers stacking up","hint":"从低音到高音依次进入，听每一层怎样留出自己的位置","hint_en":"Enter low to high, each layer keeping its space"}
```

## 为什么这些判据成立

一段音乐听起来满或空，往往不是轨数的问题，而是同时发声的东西没有分层。层数不清时加轨只会更糊，因为新轨承担的是已有的功能，只是在同一位置多按了一次。先写下每层的功能再删掉重复，是在回答哪个声音可以被替代；功能相同的两条中，留下轮廓更清楚的那一条，织体立刻松一口气。旋律层留出容易记住的轮廓，是因为听众靠它抓住段落；和声层用长音或分解音型并避开旋律的换气点，是因为它一旦抢占旋律的空隙，两条就会互相盖住。低音层保住根音与拍点，是因为它是整段的位置参照。层与层靠音区、音色与节奏型分开，而不是靠音量硬推：推音量只会把冲突抬得更响。层数增加时每层信息量要减少，是因为耳朵能同时跟踪的独立线索有限；齐奏不是加厚，只是同一条线被多件乐器重复。让织体变厚的，是各层在音区与节奏上互相让路。

```image
{"src":"assets/images/prod-texture-layers.svg","alt":"织体层次的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Texture Layers: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先整段听一遍，起点是数这一刻有几层在动；先不要按乐器名数轨。
2. 给每层写一句功能，起点是旋律、和声、节奏、低音四类；对位或装饰另算一层。
3. 把功能重复的层并掉，起点是留下轮廓更清楚的那条，听织体是否立刻变松。
4. 检查旋律层，起点是它的轮廓能否被记住；若被和声层挤掉，先把和声移到长音或分解音型上。
5. 检查低音层，起点是根音与拍点是否还在；低音一乱，整段的位置参照就没了。
6. 检查节奏型，起点是别让所有层同时切分；若重心消失，先让一层回到正拍。
7. 层数增加时起点是每层减少信息量，而不是加更多音。
8. 回到本页 audiolab，听四层从低到高依次进入，确认每层都留出自己的位置；若你能说出每层的功能，这套判据已经可用。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 加轨之后更糊 | 新轨承担了已有功能 | 起点是写下每层功能，删掉重复的那条 |
| 旋律听不见 | 和声层占了旋律的换气点 | 起点是把和声改成避开空隙的长音或分解音型 |
| 整段没有重心 | 所有层同时切分 | 起点是让一层回到正拍，其余层再错开 |
| 低音一乱全段散 | 根音与拍点丢失 | 起点是先把低音层稳住，再判断其余层 |
| 越加越厚却越窄 | 齐奏被当成加厚 | 起点是让各层在音区与节奏上互相让路 |
| 靠推音量分开失败 | 层之间没有真正的差异 | 起点是改音色或节奏型，而不是继续推推子 |
| 层数多却显得空 | 每层信息量没有随层数减少 | 起点是给每层做减法，再听整体密度 |

## 相关条目

进一步对照：[[glossary:texture]]、[[glossary:doubling]]、[[instrument:cello]]、[[period:classical]]。
:::

::: en
A passage sounds full or empty less because of track count than because its simultaneous parts were never separated into layers. Arranging starts by asking how many layers move and what each does.

```image
{"src":"assets/images/prod-texture-layers-en.svg","alt":"织体层次的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Texture Layers: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem
When the layer count is unclear, adding tracks only muddies things. Decide which sounds share a function before deciding which to keep.

## Texture or frequency band
The usual layers are bass, harmony, rhythm and melody, plus an optional counterline. A layer is not a track, since two violins in unison are one, and a piano's hands may occupy two. Layers separate through register, timbre and rhythm, not volume.

## Approach and judgement
Name each layer's function, then delete duplicates. Keep the melody's contour easy to remember, put harmony in long notes that avoid its breathing points, and let the bass hold roots and beats. As layers increase, each should carry less information.

## What to listen for
A solo or piano version shows the melody and accompaniment border most clearly. In a quartet or orchestra, follow one melody as it passes from instrument to layer. If every layer syncopates at once, the centre disappears.

## Common misunderstandings
More layers do not mean a richer texture, and unison is not thickness. What thickens a texture is each layer yielding register and rhythm to the others.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C3", "G3", "E4", "C5", "G5", "E5", "C5", "G4"], "label": "Four layers stacking up", "label_en": "Four layers stacking up", "hint": "从低音到高音依次进入，听每一层怎样留出自己的位置", "hint_en": "Enter low to high, each layer keeping its space"}
```

## Walkthrough

1. Listen through once, starting by counting how many parts move at this moment; do not count instrument names yet.
2. Write one sentence of function per layer, starting with melody, harmony, rhythm and bass; a counterline or ornament counts separately.
3. Merge duplicated functions, starting by keeping the clearer contour and listening for the texture to loosen.
4. Check the melody, starting with whether its contour can be remembered; if harmony crowds it, move harmony to long notes or broken figures.
5. Check the bass, starting with whether roots and beats survive; without the bass the passage loses its position reference.
6. Check rhythmic patterns, starting by not letting every layer syncopate at once; if the centre disappears, return one layer to the downbeat.
7. As layers increase, start by reducing information in each rather than adding more notes.
8. Return to the audiolab on this page and hear four layers enter low to high, each keeping its space. If you can state each layer's function, the criteria are working.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| Adding tracks makes it muddier | The new track repeats an existing function | Start by writing each function and deleting the duplicate |
| The melody disappears | Harmony took the melody's breathing points | Start by moving harmony to long notes or broken figures |
| The passage has no centre | Every layer syncopates at once | Start by returning one layer to the downbeat and offsetting the rest |
| The whole passage falls apart once the bass slips | Roots and beats were lost | Start by stabilising the bass before judging the rest |
| Denser but narrower | Unison was mistaken for thickness | Start by having layers yield register and rhythm |
| Pushing faders fails to separate | The layers have no real difference | Start by changing timbre or rhythm instead of the fader |
| Many layers still sound empty | Each layer carries too much information | Start by subtracting from each and listening to the whole |

## Exercises and acceptance criteria

Exercise one: mark how many layers move in a quartet passage. Pass: you can write one function per layer rather than a list of instruments. Exercise two: merge two tracks with the same function. Pass: the texture loosens without losing the job. Exercise three: move a harmony layer off the melody's breathing point onto long notes. Pass: the melody's contour is memorable and the two no longer cover each other. Exercise four: compare the two-layer organ chorale with the layered game cue. Pass: you can say that layer count is not a measure of richness, but yielding is. Pass all four and you can treat texture as countable functional allocation rather than a pile of tracks.

## Related entries

See also: [[glossary:texture]], [[glossary:doubling]], [[instrument:cello]], [[period:classical]].
:::

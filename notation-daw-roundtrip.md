---
id: notation-daw-roundtrip
site: prod
cat: B6
title: 制谱与 DAW 往返
title_en: Score and DAW Round Trips
summary: 乐谱与 DAW 往返，真正的难题是力度、连奏与时间基准的转换。
summary_en: Round trips between score and DAW succeed or fail on velocity, legato and the time base.
level: standard
tags: [制谱, DAW, 交换, 工作流]
tags_en: [notation, DAW, exchange, workflow]
alias: [制谱与 DAW 往返, 乐谱往返, 谱面交换, score DAW round trip, notation workflow]
links:
  - "[[glossary:daw]]"
  - "[[glossary:score]]"
  - "[[glossary:tempo]]"
instances:
  - oga-000052 | 配乐里有速度与拍号变化，往返时最容易暴露时间基准问题
  - atepp-001875 | 三声部创意曲的连奏细密，换成 MIDI 后声部容易粘在一起
  - m21-000001 | 众赞歌节奏方正，适合逐小节对比往返前后的音符数
  - atepp-000369 | 自由速度的夜曲，往返后重音与呼吸最容易移位
sources:
  - MusicXML 与标准 MIDI 文件在符号与事件上的差异，参考公开规范。
  - 制谱软件与 DAW 之间交换工程的通行做法；公开文档是主要依据。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
在 DAW 里改完回谱，或在谱里改完回 DAW，两次转换都要经过格式，每次都会重新解释一部分信息。

## 卡住的地方

谱面关心分句、连线、力度记号与排练号，DAW 关心精确时间、控制器与自动化。两边都以为自己保存了完整信息，交换后才发现各少一半。

## 原理与流程

MusicXML 保存符号与版面，MIDI 保存事件与时间。连奏在谱上是连线，在 MIDI 里是音尾重叠或 CC64；渐强在谱上是发夹记号，在 MIDI 里是一串力度值。往返时轨道名、速度图与小节编号常被重写。

同一件事在两边有不同的表示方式，这是往返有损的根源：连线是画在图上的形状，MIDI 只能靠时间关系去近似；发夹是一个方向性的记号，MIDI 只能记录一串逐音变化的数值。轨道名、速度图与小节编号常被重写，是因为两边对结构的理解不同。知道了这一点，就不会把往返无损当成默认前提。

## 做法与判断

先定一个主版本，结构修改只在一端进行。谱面交换用 MusicXML，演奏交换用 MIDI。每次往返后对比小节数、速度事件、轨道数与首尾音；总谱与分谱分开管理；交付前冻结一次。

主版本的作用是给结构一个唯一的出处：在哪一端改，就以哪一端为准，另一端只接收结果。谱面交换用 MusicXML，演奏交换用 MIDI，是因为两者分别保住符号与时间。每次往返后核对小节数、速度事件、轨道数与首尾音，是为了尽早发现被重写的结构。交付前冻结一次，是为了避免最后一刻的改动让前面所有核对失效。

```image
{"src":"assets/images/prod-notation-daw-roundtrip.svg","alt":"制谱与 DAW 往返的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Score and DAW Round Trips: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 指定一个主版本，写明结构修改只能在哪一端进行。
2. 按交换目的选格式：谱面用 MusicXML，演奏用 MIDI。
3. 导出前记录小节数、速度事件、轨道数与首尾音，作为核对基线。
4. 完成一次往返后，逐项对比基线，发现差异立即停下查找原因。
5. 检查连奏是否变成断奏，音尾有没有失去重叠或控制器信息。
6. 检查重音是否移位、渐强是否还在，必要时手动补回力度串。
7. 把往返前后的同一段接起来听，用接缝处的音头定位问题。
8. 总谱与分谱分开管理，交付前冻结一次并再做一轮核对。

## 耳朵要抓的点

听连奏是否变成断奏，重音是否移位，渐强是否还在。把往返前后的同一段接起来听，接缝处的音头最说明问题。

连奏变成断奏，是因为音尾重叠或控制器信息在转换中丢失；重音移位，通常来自量化或力度映射被重算；渐强消失，是因为发夹记号没有变成连续的力度值。把前后两段接起来听，接缝处的音头最说明问题：如果音头突然变硬或位置偏移，说明转换改写了时间或力度。这种听法比逐个核对参数更快，因为它直接指向听者实际会听到的结果。

## 常见故障定位

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 连奏变成断奏 | 音尾重叠或 CC64 在转换中丢失 | 手动补回音尾重叠或控制器，再听一次 |
| 重音位置变了 | 量化或力度映射被重算 | 回到主版本，重新映射力度并核对 |
| 渐强变成平直 | 发夹记号没有转成力度串 | 手动补上逐音力度，确认走向还在 |
| 小节数对不上 | 速度事件或拍号被重写 | 对照基线，找出被改写的位置并修正 |
| 声部粘在一起 | 多声部 MIDI 合并后失去独立轨道 | 分轨导出，保持每声部独立 |
| 交付前最后一改让核对失效 | 没有冻结版本 | 冻结后重做一轮核对，再交付 |

## 容易弄错的

往返无损；格式开放就通用；DAW 的量化可以替代谱面分句。量化只对齐时间，不会替你决定哪里换气。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","D4","E4","F4","G4"],"label":"一条连奏线，听音与音之间有没有缝","label_en":"A legato line, hear the seam between notes","hint":"先听音尾怎样交给下一个音，再想它经过两种格式后会变成什么样","hint_en":"Hear how each tail hands over to the next, then imagine it after two format conversions"}
```

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:score]]、[[glossary:tempo]]。
:::

::: en
Revise in the DAW and return to the score, or revise the score and return to the DAW. Each trip goes through a format, and each can lose something.

```image
{"src":"assets/images/prod-notation-daw-roundtrip-en.svg","alt":"制谱与 DAW 往返的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Score and DAW Round Trips: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it snags

A score cares about phrasing, slurs, dynamics and rehearsal marks. A DAW cares about exact time, controllers and automation. Both assume they hold everything until the exchange shows what is missing.

## Principle and process

MusicXML keeps symbols and layout; MIDI keeps events and time. A slur is a curve in the score, but overlapping tails or CC64 in MIDI. A hairpin is a mark on the page, but a stream of velocity values. Track names, tempo maps and bar numbers are rewritten on the way.

The same thing has different representations on the two sides, which is why round trips are lossy: a slur is a shape drawn on the page, and MIDI can only approximate it through timing; a hairpin is a directional mark, and MIDI can only record a series of per-note values. Track names, tempo maps and bar numbers are rewritten because the two sides understand structure differently. Knowing this prevents treating a lossless round trip as a default.

## Practice and judgement

Choose one master version and make structural edits at one end only. Exchange notation with MusicXML and performance with MIDI. After each trip compare bar count, tempo events, track count and first and last notes. Keep full and part scores separate, then freeze before delivery.

The master gives structure a single source of truth: edits happen at one end and the other only receives the result. Notation goes as MusicXML and performance as MIDI because each preserves its own kind of information. Comparing bar count, tempo events, track count and first and last notes catches rewritten structure early. Freezing before delivery prevents a last-minute change from invalidating every earlier check.

## Walkthrough

1. Name one master version and state which end may carry structural edits.
2. Choose the format by purpose: MusicXML for notation, MIDI for performance.
3. Before export, record bar count, tempo events, track count and first and last notes as a baseline.
4. After one round trip, compare each baseline item and stop at once if something differs.
5. Check whether legato became staccato and whether tails lost their overlap or controller information.
6. Check whether accents shifted and the crescendo survived, restoring velocity streams by hand where needed.
7. Join the passage from before and after and use the attack at the seam to locate the problem.
8. Keep full and part scores separate, then freeze once before delivery and run another check.

## What the ear catches

Hear whether legato turns into staccato, accents shift or the crescendo survives. Join the passage from before and after; the attack at the seam tells the story.

Legato turns into staccato when overlapping tails or controller information are lost. Accents shift usually because quantisation or velocity mapping was recalculated. A crescendo disappears when a hairpin never became a continuous velocity stream. Joining the two passages makes the seam attack the clearest evidence: a suddenly hard or displaced attack shows that the conversion rewrote time or level. This is faster than checking parameters one by one because it points straight at what a listener will actually hear.

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Legato became staccato | Overlapping tails or CC64 lost in conversion | Restore the overlap or controller and listen again |
| Accents moved | Quantisation or velocity mapping recalculated | Return to the master, remap velocity and compare |
| Crescendo became flat | Hairpin never converted to a velocity stream | Add per-note velocities by hand and confirm the shape |
| Bar counts do not match | Tempo events or time signature rewritten | Compare against the baseline and fix the rewritten point |
| Voices glue together | Multi-voice MIDI merged into one track | Export as separate tracks, one per voice |
| A last-minute edit invalidated checks | Version not frozen | Freeze, redo a full check, then deliver |

## Exercises and acceptance criteria

Exercise one: do one round trip on m21-000001 and log bar count, tempo events, track count and first and last notes. The acceptance criterion is explaining why each item is checked rather than trusting the sound alone.

Exercise two: compare legato before and after on atepp-001875 and write down what happened to the tails. The acceptance criterion is naming the concrete cause of the loss and a way to restore it.

Exercise three: listen for shifted accents and breaths on atepp-000369. The acceptance criterion is stating what free timing most easily loses in conversion and why quantisation cannot replace phrasing.

Exercise four: design a freeze procedure for a delivery. The acceptance criterion is redoing the check after a last-minute change and explaining why full and part scores are kept separate.

## Related entries

See also: [[glossary:daw]], [[glossary:score]], [[glossary:tempo]].
:::

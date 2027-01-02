---
id: tempo-mapping
site: prod
cat: B2
title: 速度映射
title_en: Tempo Mapping
summary: 速度不是一条直线，速度映射把演奏的呼吸画进时间轴。
summary_en: Tempo is never a straight line; a tempo map draws a performance's breathing onto the timeline.
level: standard
tags: [速度, 映射, 自由速度, 时间轴]
tags_en: [tempo, mapping, rubato, timeline]
alias: [速度映射, tempo map, 变速, 弹性速度]
links:
  - "[[glossary:tempo]]"
  - "[[glossary:daw]]"
  - "[[glossary:velocity]]"
instances:
  - atepp-001115 | 肖邦第一叙事曲的自由速度，演奏速度不断伸缩，固定节拍器对不上（C1）
  - musicnet-000068 | 贝多芬四重奏的乐句呼吸，速度微调让句尾自然松开（C1）
  - cyberhymnal-008729 | 管风琴赞美诗的稳定速度，作为对照听速度映射的必要性（C1）
sources:
  - 速度映射与自由速度的处理方式——依据来自 DAW 公开文档。
  - 演奏速度变化与记谱的关系，对照表演实践惯例整理。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 常见卡点

在 DAW 里给演奏录音配网格，常遇到一个麻烦：演奏者并没有按固定速度弹，句尾会松、高潮会赶。强行把网格设成一条直线，音符就会离网格越来越远。速度映射就是把演奏实际的速度变化画出来，让网格跟着人走。

## 背后的道理

速度映射在时间轴上放置一系列速度值，两点之间线性或曲线过渡。MIDI 文件里对应的是速度事件，音频文件则需要先分析瞬态或让演奏者跟着点击声录。映射好之后，量化、复制段落与添加虚拟乐器才有共同的参照。自由速度段落的速度曲线可以很密，机械段落则保持平直。

## 怎么绕过去

先听整段，标出速度明显变化的节点，再在节点之间做平滑过渡。句尾放慢、高潮略快是常见处理，但幅度要克制。用点击声录制时，点击声本身也要跟随速度变化。映射完成后检查网格与小节线是否落在乐句的自然位置上。复制段落前确认速度曲线也一起复制。给虚拟乐器加自动化时，速度映射能让它与人声或独奏贴合。

## 听这几处

在叙事曲里听速度伸缩是否被完整记录，在四重奏里听句尾的松开是否自然，在赞美诗的稳定段落里听固定速度与自由速度的对比。速度映射做得好，时间轴会看起来像演奏，而不是像节拍器。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["E4","G4","B4","E5","D5","B4","G4","E4"],"label":"句尾的松开","label_en":"A phrase easing at the end","hint":"最后两个音稍慢一点，速度映射就是把这种变化画出来","hint_en":"The last two notes ease; a tempo map is how that easing gets drawn"}
```

## 为什么这些判据成立

强行把网格设成一条直线，音符就会离网格越来越远，因为演奏从未按直线走。速度映射在时间轴上放置一系列速度值，两点之间线性或曲线过渡；MIDI 文件里对应速度事件，音频则要先分析瞬态或让演奏者跟着一个同样会动的点击声录。两条路得到的是同一种东西：一条可以被量化、复制与自动化共同引用的时间参照。先整段听再标节点，是因为速度变化以乐句为单位，逐音打点只会把噪声写进曲线；节点之间做平滑过渡，是因为演奏的伸缩是连续的，硬折角会在回放时听成顿挫。句尾放慢、高潮略快是常见处理，但幅度要克制：画得过度的曲线会让每个小节都像在被人拽着走。复制段落时确认速度曲线一起复制，是因为同一材料在不同段落里应该落在同一条呼吸上；漏掉曲线，复制出来的段落会从第一拍起就与新位置错开。给虚拟乐器加自动化时依赖这条映射，正是为了让它们与人声或独奏贴合，而不是各自数拍。

```image
{"src":"assets/images/prod-tempo-mapping.svg","alt":"速度映射的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Tempo Mapping: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先整段听一遍，起点是只标出速度明显变化的节点；听不出差的段落不标。
2. 在节点之间做平滑过渡，起点是让曲线连续；听到顿挫就回到折角处重画。
3. 处理句尾时起点是幅度克制；先让松开能被听出，再判断是否还需要更多。
4. 用点击声录制时起点是让点击本身跟随速度变化；固定点击会把演奏带回直线。
5. 映射完成后检查网格与小节线，起点是确认它们落在乐句的自然位置上，而不是落在音符的正中间。
6. 复制段落前起点是确认速度曲线一起复制；复制后从第一拍听一遍，检查呼吸是否还在同一处。
7. 给虚拟乐器加自动化时起点是让它们贴着这条映射走，再与人声或独奏对照。
8. 回到本页 audiolab，听最后两个音怎样松开，再想这条松开如何被画成曲线；若你能说出哪里该画节点、哪里不该画，这套判据已经可用。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 回放听起来一顿一顿 | 节点之间是硬折角 | 起点是把折角改成平滑过渡，再听一遍 |
| 每个小节都像被拽住 | 曲线画得过密或幅度过大 | 起点是删掉听不出的节点，减小句尾放慢的幅度 |
| 复制段落从第一拍就错开 | 速度曲线没有一起复制 | 起点是连同曲线复制，再从第一拍听对齐 |
| 跟着点击录反而更僵 | 点击声没有跟随速度变化 | 起点是让点击也走同一条映射 |
| 量化后音头仍不成组 | 映射完成前就先量化 | 起点是先画曲线，再量化 |
| 虚拟乐器与人声对不上 | 自动化没有引用这条映射 | 起点是让虚拟乐器贴着映射走，再对照独奏 |
| 小节线落在音符中间 | 映射后没检查小节位置 | 起点是把小节线移到乐句自然落点 |

## 相关条目

进一步对照：[[glossary:tempo]]、[[glossary:daw]]、[[glossary:velocity]]。
:::

::: en
## Common snags

Putting a played take on a DAW grid runs into a familiar snag: the player did not keep a fixed tempo, easing at phrase ends and pushing at climaxes. Force the grid to a straight line and notes drift further and further from it. A tempo map draws the performance's actual speed changes so the grid follows the player.

## The logic behind it

A tempo map places a series of tempo values along the timeline with linear or curved transitions between them. In a MIDI file they are tempo events; for audio you first analyse transients or record the player against a click that itself moves. Once mapped, quantising, copying sections and adding virtual instruments all share one reference. Free passages can carry a dense curve while mechanical sections stay flat.

```image
{"src":"assets/images/prod-tempo-mapping-en.svg","alt":"速度映射的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Tempo Mapping: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to get around it

Listen through first and mark the points where tempo clearly shifts, then smooth the transitions between them. Easing at phrase ends and lifting slightly at climaxes is normal, but keep the amounts modest. When recording to a click, make the click follow the tempo changes too. After mapping, check that bars and grid lines land on natural phrase points. Confirm the tempo curve copies with any duplicated section. Automating virtual instruments against a tempo map is what lets them sit with a voice or a soloist.

## Listen to these

In the ballade, whether the rubato is captured whole; in the quartet, whether phrase endings relax naturally; in the hymn, how steady tempo contrasts with free playing. A good tempo map makes the timeline look like a performance rather than a metronome.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["E4","G4","B4","E5","D5","B4","G4","E4"],"label":"A phrase easing at the end","label_en":"A phrase easing at the end","hint":"The last two notes ease; a tempo map is how that easing gets drawn","hint_en":"The last two notes ease; a tempo map is how that easing gets drawn"}
```

## Walkthrough

1. Listen through once, starting with only the clearly audible points of tempo change; leave passages unmarked where you hear no difference.
2. Smooth the transitions between points, starting with a continuous curve; return to any corner you hear as a stumble.
3. For phrase endings, start with a modest amount: make the relaxation audible first, then decide whether more is needed.
4. When recording to a click, start by making the click follow the same changes; a fixed click pulls the player back to a straight line.
5. After mapping, check grid and bar lines, starting with whether they land on natural phrase points rather than in the middle of a note.
6. Before copying a section, start by confirming the tempo curve copies with it; listen from the first beat to check the breathing survived.
7. When automating virtual instruments, start by following this map, then compare against the voice or soloist.
8. Return to the audiolab on this page, hear the last two notes ease, then picture that easing as a curve. If you can say where a point belongs and where it does not, the criteria are working.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| Playback stumbles | Hard corners between points | Start by smoothing the corners and listening again |
| Every bar feels dragged | Too many points or an excessive amount | Start by deleting inaudible points and easing less at endings |
| A copied section is off from beat one | The tempo curve was not copied | Start by copying with the curve and listening from the first beat |
| Recording to a click feels stiffer | The click does not follow the map | Start by making the click follow the same changes |
| Note onsets still fail to group | Quantisation came before mapping | Start by drawing the curve, then quantising |
| Virtual instruments ignore the voice | Automation does not reference the map | Start by following the map and comparing with the soloist |
| Bar lines cut through notes | Bars were not checked after mapping | Start by moving them to natural phrase points |

## Exercises and acceptance criteria

Exercise one: mark three tempo points on a free piano take and draw the transitions. Pass: no stumble is audible and the ending relaxes naturally. Exercise two: quantise the same passage once to a fixed grid and once to a map. Pass: you can name what the fixed grid removed. Exercise three: copy a section with its tempo curve and listen for alignment. Pass: the copy breathes like the original and lines up from beat one. Exercise four: run a virtual track on a fixed beat and then on the map, against a voice. Pass: you can hear which sits better and say why. Pass all four and you can treat a tempo map as a description of a performance rather than extra lines on a graph.

## Related entries

See also: [[glossary:tempo]], [[glossary:daw]], [[glossary:velocity]].
:::

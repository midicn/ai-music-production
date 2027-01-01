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
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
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

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道节拍器是均匀的，而演奏者会在句尾松开、在高潮处稍快；也要知道时间轴上的每一秒都可以带一个速度值。你不必先学记谱法或乐句分析术语，但要分清速度映射与量化：前者让网格描述演奏，后者让演奏服从网格。学完应能回答三件事：速度映射是什么，为什么 MIDI 的速度事件与音频的瞬态分析通向同一个结果，以及怎么从句尾是否自然松开判断映射是否成立。本页提到的节点数量与幅度都是起点示例，用来建立第一次画线的尺度；真正的判断要来自你自己听到的伸缩。后面所有判据都围绕三条线：变化发生在哪里，过渡是不是平滑，复制段落时曲线有没有一起带走。

## 为什么这些判据成立

强行把网格设成一条直线，音符就会离网格越来越远，因为演奏从未按直线走。速度映射在时间轴上放置一系列速度值，两点之间线性或曲线过渡；MIDI 文件里对应速度事件，音频则要先分析瞬态或让演奏者跟着一个同样会动的点击声录。两条路得到的是同一种东西：一条可以被量化、复制与自动化共同引用的时间参照。先整段听再标节点，是因为速度变化以乐句为单位，逐音打点只会把噪声写进曲线；节点之间做平滑过渡，是因为演奏的伸缩是连续的，硬折角会在回放时听成顿挫。句尾放慢、高潮略快是常见处理，但幅度要克制：画得过度的曲线会让每个小节都像在被人拽着走。复制段落时确认速度曲线一起复制，是因为同一材料在不同段落里应该落在同一条呼吸上；漏掉曲线，复制出来的段落会从第一拍起就与新位置错开。给虚拟乐器加自动化时依赖这条映射，正是为了让它们与人声或独奏贴合，而不是各自数拍。

```image
{"src":"assets/images/prod-tempo-mapping.svg","alt":"速度映射的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Tempo Mapping: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先整段听一遍，起点是只标出速度明显变化的节点；听不出差的段落不标。
2. 在节点之间做平滑过渡，起点是让曲线连续；听到顿挫就回到折角处重画。
3. 处理句尾时起点是幅度克制；先让松开能被听出，再判断是否还需要更多。
4. 用点击声录制时起点是让点击本身跟随速度变化；固定点击会把演奏带回直线。
5. 映射完成后检查网格与小节线，起点是确认它们落在乐句的自然位置上，而不是落在音符的正中间。
6. 复制段落前起点是确认速度曲线一起复制；复制后从第一拍听一遍，检查呼吸是否还在同一处。
7. 给虚拟乐器加自动化时起点是让它们贴着这条映射走，再与人声或独奏对照。
8. 回到本页 audiolab，听最后两个音怎样松开，再想这条松开如何被画成曲线；若你能说出哪里该画节点、哪里不该画，这套判据已经可用。

## 具体案例

示例一，肖邦第一叙事曲的自由速度：起点是整段听后只标出伸缩最明显的几个节点，再让速度线在它们之间过渡；把每个音都钉住，反而听不出乐句。示例二，贝多芬四重奏的乐句呼吸：起点是听句尾的松开是否自然，然后在松开处放一个节点，幅度只到刚好能听出为止。示例三，管风琴赞美诗的稳定速度：起点是保持曲线平直，用它对照前两首，确认速度映射的价值不是让所有段落都起伏，而是让该起伏的段落有起伏。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，节点数量与幅度都只是起点示例，结论要来自你自己的对照。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 回放听起来一顿一顿 | 节点之间是硬折角 | 起点是把折角改成平滑过渡，再听一遍 |
| 每个小节都像被拽住 | 曲线画得过密或幅度过大 | 起点是删掉听不出的节点，减小句尾放慢的幅度 |
| 复制段落从第一拍就错开 | 速度曲线没有一起复制 | 起点是连同曲线复制，再从第一拍听对齐 |
| 跟着点击录反而更僵 | 点击声没有跟随速度变化 | 起点是让点击也走同一条映射 |
| 量化后音头仍不成组 | 映射完成前就先量化 | 起点是先画曲线，再量化 |
| 虚拟乐器与人声对不上 | 自动化没有引用这条映射 | 起点是让虚拟乐器贴着映射走，再对照独奏 |
| 小节线落在音符中间 | 映射后没检查小节位置 | 起点是把小节线移到乐句自然落点 |

## 练习与验收标准

练习一：给一段自由钢琴录音标出三个速度节点并画出过渡。验收：回放时听不到折角，句尾松开自然。练习二：把同一段用固定网格与速度映射各量化一次。验收：能指出固定网格把哪一处推拉削掉了。练习三：复制一个带速度曲线的段落，再听对齐。验收：复制段的呼吸与原段一致，第一拍就对齐。练习四：让一条虚拟乐器轨分别按固定拍与映射走，与人声对照。验收：能听出映射版更贴合，并说明为什么。四项全过，才说明你能把速度映射当成演奏的描述，而不是多画几条线。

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

## Prerequisites and learning goals: what this is

Before reading, you only need to know that a click is even while a player eases at phrase ends and pushes at climaxes, and that every second on a timeline can carry a tempo value. You need no notation theory or phrase-analysis vocabulary, but you must separate a tempo map from quantisation: the first makes the grid describe the performance, the second makes the performance obey the grid. By the end you should answer three questions: what a tempo map is, why MIDI tempo events and transient analysis of audio lead to the same result, and how a natural relaxation at a phrase end tells you the map works. The number of points and the amounts here are starting examples for a first pass at drawing a curve; the real judgement must come from the stretching you hear. Every criterion turns on three lines: where the change happens, whether the transition is smooth, and whether the curve travels with a copied section.

## Why these criteria hold

Forcing a straight grid makes notes drift further from it, because the performance never followed a straight line. A tempo map places a series of tempo values on the timeline with linear or curved transitions between them: in MIDI these are tempo events, while in audio you first analyse transients or record the player against a click that moves as well. The two routes produce the same thing, a time reference that quantising, copying and automation can all share. Listening through before marking points matters because tempo change is phrased, and tapping every note only writes noise into the curve. Smoothing between points matters because a performance stretches continuously, and a hard corner is heard as a stumble on playback. Easing at endings and pushing at climaxes is normal but the amount should stay modest; an over-drawn curve makes every bar feel dragged. Confirming that the curve copies with a section matters because the same material should keep the same breathing in each passage; a missing curve misaligns the copy from the first beat. Virtual-instrument automation leans on the map so those parts sit with a voice or soloist instead of counting on their own.

## Executable steps: how to hear it

1. Listen through once, starting with only the clearly audible points of tempo change; leave passages unmarked where you hear no difference.
2. Smooth the transitions between points, starting with a continuous curve; return to any corner you hear as a stumble.
3. For phrase endings, start with a modest amount: make the relaxation audible first, then decide whether more is needed.
4. When recording to a click, start by making the click follow the same changes; a fixed click pulls the player back to a straight line.
5. After mapping, check grid and bar lines, starting with whether they land on natural phrase points rather than in the middle of a note.
6. Before copying a section, start by confirming the tempo curve copies with it; listen from the first beat to check the breathing survived.
7. When automating virtual instruments, start by following this map, then compare against the voice or soloist.
8. Return to the audiolab on this page, hear the last two notes ease, then picture that easing as a curve. If you can say where a point belongs and where it does not, the criteria are working.

## A concrete case

Case one: the freely moving ballade. Start by hearing the whole take and marking only the most audible stretches, then draw the curve between them; pinning every note hides the phrase. Case two: the quartet's breathing. Start by hearing whether the ending relaxes naturally, place a point there, and keep the amount just audible. Case three: the steady organ hymn. Start by keeping the curve flat and use it against the other two, confirming that a tempo map is not about making every passage move but about letting the right ones move. All three are in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here, and point counts and amounts are starting examples only. The conclusion must come from your own comparison.

## Failure cases and troubleshooting: where it goes wrong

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

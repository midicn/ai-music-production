---
id: panning-and-width
site: prod
cat: A6
title: 声像与宽度
title_en: Panning and Stereo Width
summary: 用声像、左右差异和中心层次安排宽度，同时检查单声道兼容性。
summary_en: Arrange width through panning, left/right differences and centre balance, while checking mono compatibility.
level: standard
tags: [混音, 声像, 宽度, 单声道]
tags_en: [mixing, panning, width, mono]
alias: [声像, 立体声宽度, 展宽, panning, stereo width]
links:
  - "[[glossary:bus]]"
  - "[[instrument:piano]]"
  - "[[instrument:drum-kit]]"
  - "[[period:classical]]"
instances:
  - oga-000004 | 可在 DAW 将管弦与打击分组，比较居中与左右声像布局 | Group orchestral and percussion parts in a DAW to compare centred and left/right layouts
  - pdmx-000087 | 可渲染后调整钢琴声像与宽度，比较单声道求和及低音定位 | Render and adjust piano position and width, checking mono summation and bass location
  - openscore-000018 | 可尝试人声居中、钢琴不同宽度的布局，按作品意图决定位置 | Try a centred vocal with different piano widths, choosing positions for the piece
sources:
  - David Gibson, The Art of Mixing, stereo field chapter.
  - Huber and Runstein, Modern Recording Techniques, panning and monitoring.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
声像决定位置，宽度决定范围，两者不相等。这一节把主线与低频的稳定位置放在第一位，说明三种宽度的来源差别，并给出一次只移动一条声部的做法。

## 读者前提与学习目标

开始前你需要一段可声像移动的节目、一个能折叠单声道的监听方式，以及一种能补偿平移律电平差的方法。你不必先画出整张声场图，但要知道声像控制改变的是左右位置。读完这一节，你应能回答四件事：声像与宽度各描述什么、为什么主线位置要先定、三种宽度来源有什么不同、以及为什么不能用“有空洞”断言配器有问题。学习目标是一句可执行的话：主线与低频位置稳定，其余声部围绕它逐条安排。

## 是什么：问题

声像主要描述声音在左右的位置，宽度描述它占据的横向范围。单声道乐器可被放在一侧而仍很窄；左右存在不同演奏、音色或反射时，整体可能变宽。先确定主线位置，再安排其他声部与它的关系。把位置与范围分开，很多争论就消失了：把一件乐器推到极左只是移动，不是把它变宽；真正变宽需要左右出现差异。这个区分也决定了检查方法：位置用左右切换听，宽度用单声道折叠听。

## 为什么：目标与判断

先确定主线与低频的稳定位置，再安排其他声部。底鼓、贝斯和主唱居中是常见做法，不是所有编制的硬规则。某一侧留白可能是有意设计，也可能需要调整电平或配器，不能仅由“有空洞”断言缺少对位。居中之所以常见，是因为这些元素承载节拍与和声重心，中心稳定后其他声部才有参照；但作品意图可以改变这一点。某一侧留白有两类原因：有意让另一侧突出，或该侧声部电平太低、配器太薄。只凭“有空洞”无法区分，必须回到作品意图与整段听感。

## 做法与参数：怎么做

一次移动一条声部，检查与主线的关系并补偿平移律造成的电平差。真实双轨、立体声音源和延迟复制产生的宽度不同；用短延迟展宽时要听单声道求和与定位是否漂移。自动化按段落目标设置，不必限定只在某一位置或固定百分比移动。平移律是起点示例中的关键补偿：声像移动会改变感知电平，不补偿就会把变响误认为变宽。真实双轨带来演奏差异，立体声音源带来录音差异，延迟复制只带来时间差异，三者的稳定性不同。自动化服务于段落目标，百分比只是实现手段。

```image
{"src":"assets/images/prod-panning-and-width.svg","alt":"声像与宽度的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Panning and Stereo Width: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先定主线与低频位置，写下它们在第几轨、位于何处。
2. 从靠近中心的声部开始，一次只移动一条，并补偿平移律造成的电平差。
3. 每次移动后回到整段，检查与主线的关系是否仍成立。
4. 需要宽度时先判断来源：双轨、立体声音源还是短延迟，分别听其稳定性。
5. 用短延迟展宽时，检查单声道求和与定位是否漂移。
6. 按段落目标设置自动化，并在手机外放与单只音箱上复核。

## 具体案例

第一个案例是 oga-000004 的管弦与打击素材。可在 DAW 中把管弦与打击分组，比较居中与左右声像布局：把打击组推到一侧、管弦居中，听重心是否还在；再把两者都展开，检查单声道折叠后是否还稳。第二个案例是 pdmx-000087 的钢琴素材。可渲染后调整声像与宽度，比较单声道求和及低音定位：钢琴在极左与极右之间移动时，低音音符的定位会先暴露问题，因为低频对相位更敏感。第三个案例是 openscore-000018 的无词练声曲。可尝试人声居中、钢琴不同宽度的布局：人声固定中心，钢琴从窄到宽，按作品意图决定哪一层该有空间感。三个案例分别覆盖分组布局、低音定位与人声钢琴关系，说明同一套原则如何随作品变化。

## 怎么听出来：听什么

听左右切换时主唱是否移动；听极左极右是否有孤立元素；按单声道，听军鼓与和弦是否互相抵消。左右切换是起点示例，用来确认中心元素是否真的居中；极左极右的孤立元素说明它与整体缺少联系，可能是电平或混响不足；单声道下军鼓与和弦互相抵消，说明左右差异过大。听的时候把三件事分开：位置问题用左右切换听，宽度问题用单声道听，孤立问题用整段听。这样才不会把三种不同现象混成一句“声场不好”。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","G4","E4","G4"],"label":"声像练习的弦乐短句","label_en":"A string phrase for panning practice","hint":"先在 DAW 录下短句，再用声像控制比较居中与偏侧；匹配增益，避免把变响误认为变宽。","hint_en":"Record the phrase in a DAW, then compare centre and side positions with pan controls. Match gain so a level change is not mistaken for width."}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 主唱随左右切换移动 | 主唱未居中 | 回到主线位置重设，再检查单声道 | 主唱在中心稳定 |
| 极左极右元素孤立 | 与整体缺少电平或空间联系 | 补一点中心成分或混响 | 孤立感消失 |
| 单声道下军鼓与和弦抵消 | 左右差异过大 | 降低展宽量或移动声像 | 折叠后元素仍在 |
| 移动声像后变响 | 未补偿平移律电平差 | 匹配电平后再判断是否变宽 | 差异只来自位置 |
| 自动化段落间跳动 | 按固定百分比而非段落目标设置 | 按段落目标重设自动化 | 段落间过渡自然 |

## 哪里容易错：常见误解

以为越宽越好；以为每件乐器都要有独立位置；以为单声道检查只适合老歌。三条误解都把声像当成修饰。宽度必须服从中心稳定；很多乐器共享位置反而更自然，强行分开会破坏乐队的整体性；单声道检查关系到真实的回放环境，不是复古习惯。把“先定主线与低频”写在工程旁，每次移动前对照一次，能挡住这三种偏差。

## 练习与验收标准

练习一：取一段多声部素材，先定主线与低频位置，再逐条移动其他声部并补偿电平差。练习二：用真实双轨、立体声音源与短延迟三种方式分别制造宽度，比较单声道折叠后的稳定性。练习三：为人声与钢琴做一版居中加钢琴展宽的布局，按作品意图判断宽度是否合适。验收标准是：能区分声像与宽度；能说明为什么主线与低频要先定；能描述从定位到单声道复核的顺序；看到越宽越好的说法时，能指出中心必须成立这个前提。四项都做到，这一节就算读完。

## 相关条目

进一步对照：[[glossary:bus]]、[[instrument:piano]]、[[instrument:drum-kit]]、[[period:classical]]。
:::

::: en
Panning sets position and width sets extent; they are not the same. This section puts stable lead and low-end positions first, explains the three sources of width, and gives a one-part-at-a-time method.

```image
{"src":"assets/images/prod-panning-and-width-en.svg","alt":"声像与宽度的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Panning and Stereo Width: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

You need a programme whose parts can be panned, a way to fold to mono, and a method to compensate pan-law level changes. You do not need a drawn soundstage first, but you should know that pan controls change left-right position. By the end you should answer four questions: what panning and width each describe, why the lead position must be set first, how three sources of width differ, and why a gap alone cannot prove an arrangement fault. The goal is one usable sentence: lead and low-end positions are stable, and every other part is arranged around them one at a time.

## What it is: the problem

Panning mainly describes left/right position; width describes the horizontal extent occupied. A mono instrument can sit to one side while remaining narrow. Different performances, timbres or reflections on the two sides can create width. Choose the main line's position, then arrange other parts around that relationship. Separating position from extent removes much of the argument: pushing an instrument hard left only moves it, it does not widen it; real width needs difference between the sides. The distinction also decides the check: position is tested by switching sides, width by folding to mono.

## Why: goal and judgement

Establish stable positions for the lead and bass before other parts. Centred kick, bass and vocal are common choices, not universal rules. Space on one side can be intentional or require level or arrangement changes; it does not by itself diagnose missing counterpoint. Centring is common because these elements carry pulse and harmonic weight, giving other parts a reference once the centre is stable; intention can change that. A gap has two possible causes: a deliberate focus on the other side, or a part whose level is too low or arrangement too thin. A gap alone cannot distinguish them; you must return to intention and the full section.

## Method and settings: how to do it

Move one part at a time and compensate level changes from the pan law while checking the lead. True double-tracking, stereo sources and delayed copies create different width. For short-delay widening, check mono summation and localisation. Automate for sectional goals rather than prescribed positions or percentages. Pan law is the key compensation in the starting example: moving a pan changes perceived level, and without compensation a level change is mistaken for width. Double tracking brings performance differences, stereo sources bring recording differences, and delayed copies bring only time differences, so their stability differs. Automation serves section goals; percentages are only a means.

## Actionable steps

1. Set the lead and low-end positions first and note which track each sits on and where.
2. Start with parts near the centre, moving one at a time and compensating pan-law level changes.
3. After each move, return to the full section and check the relationship with the lead.
4. When width is needed, identify its source first: double-track, stereo source or short delay, and judge stability separately.
5. With short-delay widening, check mono summation and whether localisation drifts.
6. Set automation for sectional goals and re-check on a phone speaker and a single cabinet.

## A concrete case

The first case is the orchestral and percussion material in oga-000004. Group them in a DAW and compare centred and left/right layouts: push percussion to one side with the orchestra centred and see whether the centre of gravity holds, then widen both and check the mono fold. The second is the piano material in pdmx-000087. Render and adjust position and width, checking mono summation and bass location: as the piano moves between hard left and hard right, low notes expose problems first because low frequencies are more phase-sensitive. The third is the wordless vocalise in openscore-000018. Try a centred vocal with different piano widths, choosing positions for the piece: hold the voice in the centre and widen the piano from narrow to broad, deciding which layer should carry space. The three cases cover grouped layouts, bass location and voice-piano relationships, showing how one principle adapts to each piece.

## What to listen for

Whether the lead moves when you switch sides; whether hard-panned elements sound isolated; whether snare and chords cancel in mono. Switching sides is a starting example to confirm that centre elements really are centred; isolated hard-panned elements lack level or reverb connection to the whole; snare and chords cancelling in mono means the side difference is too large. Ask the three things separately: position by switching sides, width by folding to mono, isolation by listening to the full section. That keeps three different phenomena from collapsing into one vague complaint about the soundstage.

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","G4","E4","G4"],"label":"A string phrase for panning practice","label_en":"A string phrase for panning practice","hint":"Record the phrase in a DAW, then compare centre and side positions with pan controls. Match gain so a level change is not mistaken for width.","hint_en":"Record the phrase in a DAW, then compare centre and side positions with pan controls. Match gain so a level change is not mistaken for width."}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Lead moves when switching sides | Lead not centred | Reset the lead position and check mono | Lead stays stable in the centre |
| Hard-panned elements sound isolated | Missing level or reverb connection | Add centre content or reverb | Isolation disappears |
| Snare and chords cancel in mono | Side difference too large | Reduce widening or reposition | Elements survive the fold |
| Moving a pan makes it louder | Pan-law level not compensated | Match level before judging width | Difference comes only from position |
| Automation jumps between sections | Fixed percentages instead of section goals | Re-set automation for section goals | Transitions feel natural |

## Common misconceptions

That wider is better; that every instrument needs its own position; that mono checks belong only to old records. All three treat panning as decoration. Width must serve a stable centre; many instruments sharing a position can be more natural, and forcing separation damages ensemble cohesion; mono checks concern real playback environments and are not a retro habit. Write set the lead and low end first beside the session and check it before each move.

## Practice and acceptance criteria

Practice one: take a multi-part programme, set the lead and low-end positions, then move other parts one at a time with level compensation. Practice two: create width by double-tracking, a stereo source and a short delay, then compare stability after folding to mono. Practice three: build a centred vocal with widened piano and judge whether the width fits the piece. Acceptance: you can distinguish panning from width; you can say why lead and low end come first; you can describe the order from positioning to mono check; and when someone claims wider is better, you can name the requirement that the centre must hold. All four mean this section is done.

## Related entries

See also: [[glossary:bus]], [[instrument:piano]], [[instrument:drum-kit]], [[period:classical]].
:::

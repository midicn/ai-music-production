---
id: polyrhythm-programming
site: prod
cat: B2
order: 371
title: 复节奏编程：3 对 4 与层间对位
title_en: "Programming Polyrhythms: Three Against Four and Layered Counterpoint"
summary: 3 对 4 先找十二格公共网格，再让两层各自数得通。
summary_en: Three against four starts with a shared twelve-step grid, then each layer has to count on its own.
level: core
tags: [复节奏, 3 对 4, 对位, 网格, 层]
tags_en: [polyrhythm, 3 against 4, counterpoint, grid, layers]
alias: [复节奏, 复节奏编程, 三对四, 交叉节奏, polyrhythm, cross rhythm]
links:
  - "[[glossary:polyrhythm]]"
  - "[[glossary:cross-rhythm]]"
  - "[[glossary:hemiola]]"
  - "[[glossary:tuplet]]"
instances:
  - atepp-001261 | 肖邦《Fantaisie-Impromptu》，右手十六分音符对左手三连音，4 对 3 的典型（C1）
  - atepp-000492 | 李斯特《Un sospiro》，三连音琶音托着二连音旋律，3 对 2 的层次清楚（C1）
  - abcmisc-000743 | 《Daichovo Horo》9/8 按 2+2+2+3 分组，三拍组与二拍组在同一小节里交错（C1）
sources:
  - Peter Magadini, Polyrhythms — The Musician's Guide（教材）
  - Toussaint, The Geometry of Musical Rhythm（节奏结构教材）
  - Ableton Live 用户手册，网格分辨率与连音符（软件文档）
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 先算公共网格

3 对 4 的公共格是十二：从第一格起，三的那层每隔四格落一次，四的那层每隔三格落一次，第十二格后重新对齐。5 对 4 要二十格，3 对 2 只要六格。先算清这个数，再决定网格分辨率。用直十六分画 3 对 4，总有一层落在格子之间；把一小节切成十二份，两层都能落在整格。这个数算错一次，后面的对齐都会偏。

## 每条轨用各自的网格

底鼓与贝斯留在 4/4 的十六分网格，另一条轨用三连音或五连音。拍号不用改，改的是每条轨的网格与音符时值。两条轨都量化到同一个网格，对位会被抹平；至少让其中一条保留演奏的偏差。DAW 的连音符开关通常只作用于当前轨，切轨时先确认网格，别把三连音画到直十六分上。

## 层间对位

| 比例 | 公共格 | 听感 | 常见写法 |
|---|---|---|---|
| 3:2 | 6 | 滚动、摇摆 | 6/8 与 3/4 交替、爵士八分 |
| 4:3 | 12 | 稳定但悬 | 左手三连音、右手十六分 |
| 3:4 | 12 | 重心相反 | 鼓组对旋律 |
| 5:4 | 20 | 紧张、不易数 | 现代配乐、前卫摇滚 |

3:4 与 4:3 的公共格相同，差别在谁先落、谁更密。比例不是越复杂越好：3:2 已经足够给一段 4/4 第二个重心；5:4 放在快速度里，听众只会听到乱。写的时候先决定哪一层负责锚点，再决定另一层往哪里偏。

## 先分开听，再合起来

单独听每一层，确认它自己数得通；再合起来，听重合的那一拍是否落在该落的地方。低频层通常负责锚点，让它简单；复杂的那层放中高频，才有空间被听见。单声道再检查一遍，别让宽度掩盖拍点冲突。两层都成立之后再考虑第三层，三层以上要有明确的主次，否则每层都在抢耳朵。

## 哪里会坏

最常见的失败是把两条轨都量化到十六分：三连音被拉直，对位消失，只剩一个切分节奏。第二个失败是层数太多，每层都在动，听众抓不到任何一层。第三个失败是频率打架，两层都占低频，公共网格算得再准也听不出来。先做两层，确认各自成立，再考虑加层。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C2","E4","E4","G5","C2","E4","G5","E4","C2","G5","E4","E4"],"label":"十二格里的 3 与 4","label_en":"Three and four inside twelve steps","hint":"低音 C 每四格落一次，高音 G 每三格落一次，第十二格后重新重合","hint_en":"The low C lands every four steps, the high G every three, and they realign after the twelfth"}
```

## 读者前提与学习目标：这是什么

读这一节前，你只要知道一小节可以被切成若干等份，而两层不同速度的音型可以共享同一组等份。不必先学复杂的非洲节奏体系，但要分清三件事：公共格数、每层的网格与音符时值、哪一层负责锚点。学完应能回答三个问题：复节奏编程是什么，为什么 3 对 4 要先算出十二格，以及如何判断一层是独立成立还是被量化抹平。下文的六格、十二格、二十格都来自原文的公共格计算，用来建立起点；真正的听感要靠分开与合起来两轮回听确认。本节之后的所有判据都围绕三条线：公共格算得对不对、每层是否保留自己的走法、合起来后主次是否清楚。

## 为什么这些判据成立

3 对 4 的公共格是十二，是因为三的那层每隔四格落一次、四的那层每隔三格落一次，到第十二格才重新对齐；5 对 4 要二十格、3 对 2 只要六格，都是同一算法。用直十六分画 3 对 4，总有一层落在格子之间，所以先把一小节切成十二份，两层才能都落在整格——这个数算错一次，后面的对齐都会偏。每条轨用各自的网格，是因为拍号不必改，改的是网格与音符时值；两条轨都量化到同一个网格会把三连音拉直、把对位抹平，所以至少让其中一条保留演奏的偏差。DAW 的连音符开关通常只作用于当前轨，切轨时先确认网格，才不会把三连音画到直十六分上。3:4 与 4:3 公共格相同而听感不同，差别在谁先落、谁更密。比例不是越复杂越好，3:2 已经足够给一段 4/4 第二个重心，5:4 在快速度里听众只会听到乱，所以先决定哪一层负责锚点。低频层通常负责锚点，让它简单、复杂的那层放中高频才有空间被听见；单声道检查是防止宽度掩盖拍点冲突。层数太多、两层都占低频，都会让算准的公共格听不出来，所以先做两层、各自成立后再加层。

```image
{"src":"assets/images/prod-polyrhythm-programming.svg","alt":"复节奏编程：3 对 4 与层间对位的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Programming Polyrhythms: Three Against Four and Layered Counterpoint: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先算公共格：起点是 3 对 4 用十二格、5 对 4 用二十格、3 对 2 用六格，算清后再决定网格分辨率。
2. 把一小节切成公共格数：起点是让两层都能落在整格，而不是用直十六分让一层落在格子之间。
3. 给每条轨设自己的网格：起点是底鼓与贝斯留在 4/4 十六分网格，另一条轨用三连音或五连音，保持拍号不变。
4. 检查连音符设置：起点是切轨时先确认当前轨的网格与连音符开关，别把三连音画到直十六分上。
5. 决定量化程度：起点是至少让一条轨保留演奏偏差，避免两层都被拉直后对位消失。
6. 分开听每一层：起点是确认它自己数得通，再合起来听重合的那一拍是否落在该落的地方。
7. 安排频率与主次：起点是让低频层简单负责锚点、复杂的层放中高频，并在单声道里检查拍点冲突。
8. 回到本页 audiolab，听低音 C 每四格落一次、高音 G 每三格落一次；想象第十二格重合的位置，若合起来只剩一个切分节奏，说明量化把对位抹平了。

## 具体案例

示例一：atepp-001261，肖邦《Fantaisie-Impromptu》，右手十六分音符对左手三连音，是 4 对 3 的典型；起点是先用十二格公共网格画出两层，再分别单独听右手与左手。示例二：atepp-000492，李斯特《Un sospiro》，三连音琶音托着二连音旋律，3 对 2 的层次清楚；起点是用六格公共网格，确认简单的那层负责锚点、复杂的那层在中高频被听见。示例三：abcmisc-000743，《Daichovo Horo》9/8 按 2+2+2+3 分组，三拍组与二拍组在同一小节里交错；起点是先把分组画成格，再听两种组如何在小节内交错而不互相抹平。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出原文的格数，十二、二十、六都只是起点，结论要来自你自己的回听。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 对位变成普通切分 | 两条轨都量化到十六分 | 起点是让一条轨保留演奏偏差 |
| 三连音被拉直 | 连音符开关没跟上切轨 | 起点是确认当前轨的网格与连音符设置 |
| 合起来后抓不到任何一层 | 层数太多，每层都在动 | 起点是退回两层，确认各自成立后再加 |
| 公共格算对但听不出来 | 两层都占低频 | 起点是把复杂层移到中高频，并做单声道检查 |
| 宽度掩盖了拍点冲突 | 没有做单声道检查 | 起点是单声道再听一遍，确认重合拍落在正确位置 |
| 快速度里只剩乱 | 比例太复杂 | 起点是改用 3:2 这类更简单比例，先建立第二个重心 |

## 练习与验收标准

练习一：用十二格画出 3 对 4 的两层，并回听。验收：能说明三的那层每隔四格、四的那层每隔三格落一次，并在第十二格重合。练习二：在 atepp-001261 上分别单独听右手与左手，再合起来听。验收：能指出哪一层负责锚点，并说明为什么先分开再合起来。练习三：在 atepp-000492 上用六格公共网格重做一次。验收：能说明 3 对 2 为何比 5 对 4 更容易听清，并给出判断比例复杂程度的依据。练习四：在 abcmisc-000743 上按 2+2+2+3 分组画格。验收：能说明三拍组与二拍组如何在小节内交错，而不把配器差异当成节奏对位。四项全过，才说明你能把复节奏编程当成可核查的编写决定。

## 相关条目

进一步对照：[[glossary:polyrhythm]]、[[glossary:cross-rhythm]]、[[glossary:hemiola]]、[[glossary:tuplet]]。
:::

::: en

```image
{"src":"assets/images/prod-polyrhythm-programming-en.svg","alt":"复节奏编程：3 对 4 与层间对位的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Programming Polyrhythms: Three Against Four and Layered Counterpoint: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Find the shared grid first

Three against four shares twelve steps: from the first step, the three layer lands every four steps and the four layer every three, then they realign after the twelfth. Five against four needs twenty steps; three against two needs only six. Work out that number before choosing a grid resolution. Drawn on straight sixteenths, three against four always leaves one layer between grid lines; cut the bar into twelve and both layers land on whole steps. Get the number wrong once and every alignment after it drifts.

## Each track keeps its own grid

Keep the kick and bass on the 4/4 sixteenth grid and put the other track on triplets or quintuplets. The meter stays put; what changes is each track's grid and note values. Quantise both tracks to the same grid and the counterpoint is erased, so let at least one track keep some of its played deviation. A DAW's tuplet setting usually applies only to the active track; check the grid when you switch tracks, or triplets end up drawn on straight sixteenths.

## Layer against layer

| Ratio | Shared steps | Sound | Common writing |
|---|---|---|---|
| 3:2 | 6 | Rolling, swaying | 6/8 against 3/4, jazz eighths |
| 4:3 | 12 | Stable but suspended | Left-hand triplets, right-hand sixteenths |
| 3:4 | 12 | Opposite weight | Drums against melody |
| 5:4 | 20 | Tense, hard to count | Modern scores, prog rock |

3:4 and 4:3 share the same grid; the difference is who starts first and who is denser. Complexity is not a virtue by itself: 3:2 is enough to give a 4/4 section a second centre of gravity, while 5:4 at a fast tempo mostly reads as confusion. Decide which layer anchors before deciding where the other one leans.

## Hear each layer alone, then together

Listen to each layer on its own and check that it counts. Then put them together and hear whether the shared hit lands where it should. The low layer usually anchors, so keep it simple; put the complex layer in the midrange where it has room. Check in mono so width does not hide a clash. Add a third layer only after two already stand, and give three or more layers a clear hierarchy, or every layer fights for the ear.

## Where it breaks

The usual failure is quantising both tracks to sixteenths: triplets get pulled straight, the counterpoint disappears, and only a syncopated rhythm remains. The second failure is too many layers, with everything moving and nothing for the ear to hold. The third is frequency collision: if both layers occupy the low end, even a correct shared grid will not be heard. Build two layers, confirm each stands alone, then consider a third.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C2","E4","E4","G5","C2","E4","G5","E4","C2","G5","E4","E4"],"label":"Three and four inside twelve steps","label_en":"Three and four inside twelve steps","hint":"The low C lands every four steps, the high G every three, and they realign after the twelfth","hint_en":"The low C lands every four steps, the high G every three, and they realign after the twelfth"}
```

## Prerequisites and learning goals: what this is

Before reading, you only need to know that a bar can be divided into equal steps and that two layers at different speeds can share the same set. You need no advanced African rhythm system first, but you must separate three things: the shared step count, each layer's grid and note values, and which layer anchors. By the end you should answer three questions: what polyrhythm programming is, why three against four starts with twelve steps, and how to tell whether a layer stands on its own or has been flattened by quantising. The six, twelve and twenty steps below come from the original shared-grid calculation and give starting points; real tightness must be confirmed by hearing each layer alone and then together. Every criterion that follows turns on three lines: whether the shared grid is right, whether each layer keeps its own pattern, and whether the hierarchy is clear when they combine.

## Why these criteria hold

Three against four shares twelve steps because the three layer lands every four steps and the four layer every three, realigning only at the twelfth; five against four needs twenty and three against two needs six by the same calculation. Drawn on straight sixteenths, one layer always falls between grid lines, so cut the bar into twelve and both land on whole steps — get the number wrong once and every alignment drifts. Each track keeps its own grid because the meter need not change; what changes is grid and note values. Quantising both tracks to one grid pulls triplets straight and erases the counterpoint, so at least one track keeps its played deviation. A DAW's tuplet setting usually applies only to the active track, so check the grid when switching tracks or triplets end up on straight sixteenths. 3:4 and 4:3 share a grid but sound different because of who starts and who is denser. Complexity is not a virtue: 3:2 already gives a 4/4 section a second centre of gravity, while 5:4 at speed mostly reads as confusion, so decide which layer anchors first. The low layer usually anchors and stays simple, while the complex layer in the midrange has room to be heard; mono checks stop width from hiding a clash. Too many layers or two layers sharing the low end make a correct grid inaudible, so build two layers and confirm each stands alone before adding more.

## Executable steps: how to hear it

1. Compute the shared grid first: start with twelve for three against four, twenty for five against four and six for three against two, then choose the resolution.
2. Divide the bar into that many steps, starting so both layers land on whole steps rather than one falling between straight sixteenths.
3. Set each track's own grid, starting with kick and bass on the 4/4 sixteenth grid and the other track on triplets or quintuplets, leaving the meter unchanged.
4. Check tuplet settings, starting by confirming the active track's grid and tuplet switch when you change tracks, so triplets are not drawn on straight sixteenths.
5. Decide how much to quantise, starting by keeping at least one track's played deviation so the counterpoint is not flattened away.
6. Hear each layer alone, starting by checking that it counts, then combine and hear whether the shared hit lands where it should.
7. Arrange frequency and hierarchy, starting with a simple low anchor and the complex layer in the midrange, then checking clashes in mono.
8. Return to the audiolab on this page and hear the low C every four steps and the high G every three, picturing the twelfth-step realignment; if the combination leaves only a syncopated rhythm, quantising erased the counterpoint.

## A concrete case

Case one, Chopin's "Fantaisie-Impromptu", right-hand sixteenths against left-hand triplets, a typical 4 against 3: start by drawing both layers on a twelve-step grid, then hear the right and left hands alone. Case two, Liszt's "Un sospiro", triplet arpeggios supporting a duplex melody with clear 3 against 2 layers: start with a six-step grid and confirm the simple layer anchors while the complex one is heard in the midrange. Case three, "Daichovo Horo" in 9/8 grouped 2+2+2+3, with three-beat and two-beat groups interleaving in one bar: start by drawing the groups as steps, then hear how the two group sizes interleave without erasing each other. All three are in this page's instance list and can be re-listened to in the library; no step counts beyond the original text are given here, and twelve, twenty and six are starting points only. The conclusion must come from your own listening.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Counterpoint becomes plain syncopation | Both tracks quantised to sixteenths | Start by keeping one track's played deviation |
| Triplets pulled straight | Tuplet switch did not follow the track change | Start by checking the active track's grid and tuplet setting |
| No layer is audible in the combination | Too many layers, all moving | Start by returning to two layers and confirming each stands |
| Correct grid but inaudible | Both layers occupy the low end | Start by moving the complex layer to the midrange and checking mono |
| Width hides a clash | No mono check | Start by listening in mono and confirming the shared hit lands correctly |
| Fast tempo reads as confusion | Ratio too complex | Start with a simpler ratio such as 3:2 to establish a second centre of gravity |

## Exercises and acceptance criteria

Exercise one: draw two layers of three against four on twelve steps and listen. Pass: you can say the three layer lands every four steps, the four layer every three, and they realign at the twelfth. Exercise two: hear the right and left hands alone and then together in atepp-001261. Pass: you can name the anchoring layer and explain why you hear alone before together. Exercise three: redo three against two on six steps in atepp-000492. Pass: you can say why 3 against 2 is easier to hear than 5 against 4 and give a criterion for complexity. Exercise four: draw 2+2+2+3 groups in abcmisc-000743. Pass: you can explain how three-beat and two-beat groups interleave in one bar without mistaking orchestration for counterpoint. Pass all four and you can treat polyrhythm programming as a checkable writing decision.

## Related entries

See also: [[glossary:polyrhythm]], [[glossary:cross-rhythm]], [[glossary:hemiola]], [[glossary:tuplet]].
:::

---
id: tempo-map-and-meter
site: prod
cat: A1
title: 速度与拍号图
title_en: Tempo and Meter Maps
summary: 让网格跟着音乐走，而不是让音乐迁就网格。
summary_en: Mapping tempo and meter changes so the grid follows the performance instead of forcing rubato onto a fixed click.
level: standard
tags: [速度, 拍号, 网格]
tags_en: [tempo, meter, grid]
alias: [速度图, 拍号变化, 变速, tempo map]
links:
  - "[[glossary:tempo]]"
  - "[[glossary:meter]]"
  - "[[glossary:rubato]]"
instances:
  - atepp-001124 | 叙事曲速度自由，适合练按乐句画速度图
  - pdmx-000600 | 进行曲拍点稳定，适合练固定网格与重拍对齐
  - abcmisc-000139 | 三拍子民谣，适合练 3/4 与 4/4 的网格切换
sources:
  - 速度图与拍号变化的编辑方式；DAW 文档是主要依据。
  - 自由速度与固定网格的取舍——依据来自配乐与指挥实践惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
网格是方便，不是法律。速度图让小节跟着演奏走，而不是把自由的演奏塞进固定节拍。

## 问题

不跟节拍器录下的钢琴会自然漂移，小节线落在错误的位置。硬量化到固定网格，又会削掉让音乐成立的推拉。配乐还有第二个问题，画面上的点必须落在精确的帧上。

## 做法

先选方向。自由素材先录，再用打点或检测把拍点找出来，让小节线贴住演奏。写作素材则先在指挥轨上画好渐快、渐慢与拍号变化，再录。速度图放在一条轨上，拍号只在小节线处改，网格才读得清。

## 参数与判断

速度精度到 0.01 BPM 已够用。别把每一次呼吸都画进去，图会变成噪声，编辑反而更慢。有画面时把音频锁到时间码，并保留一份固定速度的版本用于对照。

## 听什么

让节拍器跟着速度图走，听它是否漂移。它应当贴着演奏，而不是与之打架。如果每一遍都在同一个小节对不上，是图错了，不是演奏者错了。

```audiolab
{"type":"rhythm","sig":"3/4","pattern":"q q q","bpm":90,"label":"三拍子的网格","label_en":"A three-beat grid","hint":"先听三拍循环，再想象把其中一小节改成四拍","hint_en":"Hear the three-beat loop, then imagine one bar becoming four"}
```

## 常见误解

速度图不是多加几步的量化。画图不能让松散的演奏变紧，固定网格也不代表自由演奏是错的。拍号变化与速度变化是两件事，混淆会让后面所有小节错位。

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道节拍器给出的是均匀脉冲，而真实演奏会围绕它前后推拉；也要知道小节线是谱面上的分组，不等于某一秒的绝对位置。你不必先学乐谱识别算法，但要分清两件事：速度图描述拍与拍之间有多快，拍号描述一小节里数几拍。学完应能回答三件事：速度与拍号图是什么，为什么网格必须跟着演奏走，以及怎么让节拍器跟着图走时听出漂移。本页提到的精度与操作步骤都是起点示例，用来建立第一次画图的尺度；真正的判断要来自你手里的演奏与画面。后面所有判据都围绕三条线：先录还是先画，画在什么地方，跑起来之后还齐不齐。

## 为什么这些判据成立

不跟节拍器录下的钢琴会自然漂移，小节线于是落到错误的位置；硬量化到固定网格，又会削掉让音乐成立的推拉。这是两种方向相反的错误，速度图存在的理由就是在它们之间给出一条可读的折线。配乐多出第三重约束：画面上的点必须落在精确帧上，所以时间尺不能只靠小节数。先录再画，是因为自由素材的呼吸只能从演奏里听出来，提前设定网格等于替演奏者做决定；先画再录，是因为写作素材的渐快、渐慢与拍号变化本来就是设计的一部分。速度图放在一条轨上、拍号只在小节线处改，是为了让网格可读；混在多条轨上或在小节中间换拍号，后面所有小节都会错位。精度到零点零一拍每分已经够用，再细只是把噪声写进图里；每一次呼吸都画进去，编辑速度反而下降。留一份固定速度版本用于对照，是为了让自由处理的价值可被听见，而不是只有一种听感。

```image
{"src":"assets/images/prod-tempo-map-and-meter.svg","alt":"速度与拍号图的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Tempo and Meter Maps: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先选方向，起点是问素材是否已经录好：自由素材先录后画，写作素材先画后录。
2. 对自由素材逐句听，起点是标出句尾松动与高潮催促的节点，而不是逐音打点。
3. 在节点之间做平滑过渡，起点是让速度线只记录明显的伸缩；听不出区别的拐点不要留下。
4. 对写作素材在指挥轨上画出渐快、渐慢与拍号变化，起点是把 Changes 放在小节线上，而不是段落中间。
5. 速度图只写在一条轨上，起点是确认拍号与速度分开管理；两者混淆会让后面所有小节错位。
6. 有画面时把音频锁到时间码，起点是保留一份固定速度版本，随时用来对照自由处理的得失。
7. 让节拍器跟着速度图走一遍，起点是检查它在同一小节是否反复对不上；若每一遍都是同一处，错的是图，不是演奏者。
8. 回到本页 audiolab，先听三拍循环，再想象把其中一小节改成四拍；若你能说出网格变了而拍速没变，这套判据已经可用。

## 具体案例

示例一，叙事曲速度自由，适合练按乐句画速度图：起点是先整段听一遍，把乐句松开的点标出来，再让速度线只在这些点之间过渡，而不是把每个音都钉住。示例二，进行曲拍点稳定，适合练固定网格与重拍对齐：起点是让节拍器保持直线，检查小节线是否正好落在重拍上；这里不需要速度图。示例三，三拍子民谣适合练三拍与四拍的网格切换：起点是把拍号变化放在小节线上，听切换前后重拍的位置如何重排，而不是把速度改快或改慢来掩盖。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，零点零一拍每分只是精度起点而不是目标，结论要来自你自己的对齐检查。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 每一遍都在同一小节对不上 | 速度线在该处拐错了位置 | 起点是只听这一小节前后两句，重画节点 |
| 节拍器听起来在跟演奏打架 | 图太密，把呼吸也画了进去 | 起点是删掉听不出区别的拐点，再跑一遍 |
| 量化后音乐失去推拉 | 演奏被硬塞进固定网格 | 起点是先画图，再量化 |
| 切换拍号后后面全错位 | 拍号在小节中间改 | 起点是把所有拍号变化移到小节线上 |
| 画面上的点越跑越晚 | 音频没有锁到时间码 | 起点是确认帧率与起点偏移，再重新对齐 |
| 编辑越做越慢 | 速度线把每个呼吸都记录了 | 起点是删到只剩明显节点，比较编辑前后的速度 |
| 分不清是图错还是演奏错 | 没有固定速度对照版 | 起点是放固定速度版本，比较同一处的松紧 |

## 练习与验收标准

练习一：给一段自由演奏标出三个速度节点并画出过渡。验收：节拍器贴着演奏走，在同一处不再反复对不上。练习二：给一段稳定进行曲设固定网格，检查小节线与重拍。验收：能说明这里为什么不需要速度图。练习三：在一段三拍子里把一小节改成四拍，只在小节线上改。验收：能听出拍数变了而速度没变，后面小节没有错位。练习四：把同一段音频分别用固定速度与速度图量化。验收：能指出固定网格削掉了哪一处推拉，并说明保留自由处理的理由。四项全过，才说明你能把速度图当成描述演奏的工具，而不是另一种量化。

## 相关条目

进一步对照：[[glossary:tempo]]、[[glossary:meter]]、[[glossary:rubato]]。
:::

::: en
A grid is a convenience, not a law. A tempo map lets bars follow the performance instead of forcing a free take onto a fixed click.

```image
{"src":"assets/images/prod-tempo-map-and-meter-en.svg","alt":"速度与拍号图的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Tempo and Meter Maps: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Recorded without a click, a piano take drifts and bar lines miss the beat. Quantised to a fixed grid, the same take loses the push and pull that made it musical. Film cues add a problem, because hits must land on exact frames.

## The practice

Choose a direction. For free material, record first, then tap or detect the beat and set bar lines to the performance. For composed material, draw tempo and meter changes on a conductor track before recording. Keep the map on one track, and change meter only at bar lines so the grid stays legible.

## Settings and judgement

A hundredth of a beat per minute is enough resolution for most work. Do not map every hesitation, or the map becomes noise and editing slows. Lock audio to timecode when picture is involved, and keep a fixed-tempo copy for comparison.

## What to listen for

Run the click against the map and listen for drift. It should track the performance without fighting it. If click and player disagree at the same bar every time, the map is wrong, not the player.

```audiolab
{"type": "rhythm", "sig": "3/4", "pattern": "q q q", "bpm": 90, "label": "A three-beat grid", "label_en": "A three-beat grid", "hint": "先听三拍循环，再想象把其中一小节改成四拍", "hint_en": "Hear the three-beat loop, then imagine one bar becoming four"}
```

## Common misunderstandings

A tempo map is not quantisation with extra steps. Mapping does not make a sloppy take tight, and a fixed grid does not make a free take wrong. Meter changes are not tempo changes, and confusing them shifts every following bar.

## Prerequisites and learning goals: what this is

Before reading, you only need to know that a click gives an even pulse while a real performance pushes and pulls around it, and that a bar line is a grouping on the page rather than an absolute second. You need no beat-detection theory, but you must separate two things: a tempo map says how fast beat to beat, while a meter says how many beats make a bar. By the end you should answer three questions: what tempo and meter maps are, why the grid has to follow the performance, and how to hear drift when the click follows the map. The precision and steps here are starting examples for a first pass at mapping; the real judgement must come from your own take and picture. Every criterion turns on three lines: record first or draw first, where the change is placed, and whether things stay aligned once running.

## Why these criteria hold

An unfollowed piano take drifts and the bar lines land in the wrong place; hard quantisation to a fixed grid removes the push and pull that made the take work. These are opposite errors, and a tempo map exists to draw a readable line between them. Picture work adds a third constraint: hits must land on exact frames, so the ruler cannot be bar counts alone. Record first for free material because its breathing can only be heard from the performance, and setting a grid in advance decides on the player's behalf. Draw first for composed material because its accelerandos, ritardandi and meter changes are part of the design. Keeping the map on one track and changing meter only at bar lines makes the grid readable; mixing tracks or changing meter mid-bar shifts every later bar. A hundredth of a beat per minute is enough resolution, since finer values only write noise into the map, and mapping every breath makes editing slower. Keeping a fixed-tempo copy lets the value of the free treatment be heard rather than assumed.

## Executable steps: how to hear it

1. Choose a direction first, starting with whether the material is already recorded: free material is recorded then mapped, composed material is mapped then recorded.
2. Listen through a free take phrase by phrase, starting by marking where endings relax and climaxes push; do not tap every note.
3. Smooth the transitions between marks, starting with only clearly audible stretches; remove any bend you cannot hear.
4. For composed material, draw accelerando, ritardando and meter changes on a conductor track, starting with changes placed on bar lines rather than mid-section.
5. Keep the tempo map on one track, starting by managing meter separately; confusing the two shifts every following bar.
6. With picture, lock audio to timecode, starting by keeping a fixed-tempo copy for side-by-side comparison.
7. Run the click against the map, starting with the spot where it disagrees on every pass; if it is always the same bar, the map is wrong, not the player.
8. Return to the audiolab on this page, hear the three-beat loop, then imagine one bar becoming four. If you can say the grid changed while the speed did not, the criteria are working.

## A concrete case

Case one: the freely moving ballade suits learning to map by phrase. Start by hearing the whole take and marking where phrases relax, then draw transitions only between those points instead of pinning every note. Case two: the steady march suits a fixed grid and downbeat alignment. Start by leaving the click straight and checking that bar lines fall on strong beats; no tempo map is needed here. Case three: the three-beat folk tune suits switching between 3/4 and 4/4. Start by placing the meter change on a bar line and listening to how downbeats rearrange, rather than hiding the switch behind a speed change. All three are in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here, and a hundredth of a beat per minute is only a resolution starting point. The conclusion must come from your own alignment check.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| The same bar disagrees on every pass | The tempo bend sits in the wrong place | Start by listening to the two phrases around that bar and redraw the point |
| The click seems to fight the player | The map is too dense and tracks every breath | Start by deleting bends you cannot hear and running again |
| Quantisation removed the push | The take was forced onto a fixed grid | Start by mapping, then quantising |
| Every bar shifts after a meter change | Meter changed mid-bar | Start by moving every meter change onto a bar line |
| Picture hits arrive late | Audio is not locked to timecode | Start by checking frame rate and start offset, then realign |
| Editing slows down | Every breath was mapped | Start by reducing to obvious points and compare editing speed |
| You cannot tell map from player | No fixed-tempo reference exists | Start by playing the fixed copy and compare looseness at the same spot |

## Exercises and acceptance criteria

Exercise one: mark three tempo points on a free take and draw the transitions. Pass: the click tracks the player and no longer disagrees at the same spot. Exercise two: set a fixed grid on a steady march and check bar lines against downbeats. Pass: you can say why no tempo map is needed there. Exercise three: change one bar of a 3/4 passage to 4/4, changing meter only on the bar line. Pass: you hear the beat count change while the speed stays, with no later shift. Exercise four: quantise the same audio twice, once to fixed tempo and once to a map. Pass: you can name what the fixed grid removed and why the free treatment is worth keeping. Pass all four and you can treat a tempo map as a description of a performance rather than another form of quantisation.

## Related entries

See also: [[glossary:tempo]], [[glossary:meter]], [[glossary:rubato]].
:::

---
id: score-engraving-rules
site: prod
cat: B6
title: 打谱与排版规范
title_en: Engraving and Layout Rules
summary: 谱面排版靠间距、连线与分页规则，让演奏者第一遍就能读对。
summary_en: Engraving rules govern spacing, slurs and page turns so a player reads the music correctly at sight.
level: standard
tags: [制谱, 排版, 乐谱, 版式]
tags_en: [engraving, layout, score, notation]
alias: [打谱与排版规范, 乐谱排版, 制谱规范, engraving rules, music engraving]
links:
  - "[[glossary:score]]"
  - "[[glossary:full-score]]"
  - "[[glossary:clef]]"
  - "[[glossary:ledger-line]]"
instances:
  - m21-000000 | 四声部众赞歌，声部间距与符干方向直接决定读谱是否顺畅
  - atepp-000075 | 钢琴奏鸣曲音区跨度大，加线密集，最能检验纵向避让
  - oga-000045 | 管弦配乐层次多，适合观察总谱的系统断点与分谱抽取
  - mutopia-000789 | 人声与钢琴两个谱表，歌词与伴奏的对齐最考验间距
sources:
  - 传统雕版与当代制谱软件的间距、连线与分页规则（公开规范）。
  - 总谱与分谱的版面惯例，参考出版与制谱资料。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能在制谱软件里输入音符、调整谱表大小并导出 PDF，也知道加线、符干、临时记号与连线是什么。不需要先学出版印刷，但要先接受一个前提：排版的目标不是漂亮，而是减少误读。读完你应该能说清水平间距与垂直避让各按什么规则分配、系统断点与翻页为什么要落在乐句之间、总谱与分谱为什么分别排版，并能用可核查的方法检查一份谱面是否第一遍就能读对。你还要知道，这里的四声部演示只能提示声部间距的听感，不能替代缩到七成后的视觉检查。

## 难在哪

谱表挤在一起，临时记号容易看错行；连线跨过系统，分句就断；翻页落在乐句中间，排练必然停。

同一段音乐，间距、连线与分页不同，演奏者读到的难度完全不同。难点集中在三处：一是纵向，谱表之间太近，临时记号、加线与符干互相挤压，眼睛要把记号对到正确的线上，多花一秒就多一次误读；二是横向，连线跨过系统断点，乐句被切成两半，分句的呼吸感消失；三是分页，翻页正好落在乐句中间，演奏者必须一手翻页一手演奏，排练因此停顿。这三处都不改变音符，却改变读谱的速度与准确性。

## 它怎么运转

水平间距按最短时值分配，再按和声密度、装饰音与歌词伸缩；垂直方向避免声部、符干与临时记号碰撞；连线避开符头；系统断点落在乐句之间，分页留出翻页时间。软件用碰撞检测与弹性间距实现，总谱与分谱分别排版。

把这套机制拆开看，水平方向先给每个时值一个基础宽度，最短的音符决定网格，再按和声密度、装饰音与人声歌词伸缩——密集的和弦与长歌词都需要更多横向空间，否则挤成一片。垂直方向要做避让：不同声部的符干朝向相背，临时记号贴近对应音符，加线不穿过相邻谱表，连线走在符头之外。系统断点落在乐句之间而不是音节中间，分页要给翻页留出时间。软件用碰撞检测找出重叠，再用弹性间距推开，但规则本身仍是人定的。总谱要展示所有声部的关系，分谱要给单个演奏者清晰的阅读路径，两者目标不同，必须分别排版，不能从总谱直接裁出分谱就交付。

## 做法与判断

先定谱表大小与页边距，再调节拍间距，最后处理连线与分页。检查同音连线是否跨行、临时记号是否重复、符干方向是否清楚；缩到七成看是否仍可读；总谱通过后再抽分谱。

顺序从大到小：先定谱表大小与页边距，这决定一页能放多少个系统；再调节拍间距，让最短时值有稳定宽度，密集段落不被压扁；最后处理连线与分页。检查清单要逐项过：同音连线是否跨行且两端都清楚，临时记号在本小节内是否重复多余，相邻声部的符干方向是否分开，加线是否穿过别的谱表。把页面缩到七成再看一遍，缩略后仍可读，才说明间距与线宽足够稳健。总谱通过之后再抽分谱，检查分谱的谱表数量、休止符与行号是否适合单人阅读，不能假设总谱好看分谱就自动可用。

## 耳朵要抓的点

跟着慢速回放读谱，卡住的地方往往就是间距或连线的问题。听分句的气口，判断系统断点是否落在正确位置。

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"blown","phrase":["C3","G3","C4","E4","G4"],"label":"四个声部叠在一起，听它们的间距","label_en":"Four voices stacked, hear the spacing","hint":"听低音与高音之间有没有空隙，再想象它们在谱表上的垂直距离","hint_en":"Hear the gap between bass and treble, then picture their vertical distance on the staves"}
```

听低音与高音之间有没有空隙，再想象它们在谱表上的垂直距离。跟着慢速回放读谱，凡是眼睛卡住的地方，往往就是间距或连线出了问题；听分句的气口，判断系统断点是否落在正确位置。听觉在这里是辅助手段，帮助找到乐句边界与声部空隙，最终判断仍要回到缩略后的视觉检查。这个四声部演示只提示声部间距的听感，不能替代看谱。

## 容易弄错的

自动排版不是一键完成；留白多不等于清楚；总谱好看不代表分谱可用。系统拉得太满时，页数少反而更难读。

第一个错误是以为点一下自动排版就万事大吉，实际上碰撞检测只能解决已知的重叠，乐句边界、歌词对齐与翻页时机仍需人判断。第二个错误是把留白当成清晰，谱面过空时眼睛要在行间走更远，反而更难追踪声部；清晰来自有规律的间距，不是越多空白越好。第三个错误是假设总谱好看分谱就可用，分谱要按单人阅读重新排版。还有一个反直觉的点：系统拉得越满页数越少，但行内音符挤在一起，读谱速度下降，页数少反而更难读。

```image
{"src":"assets/images/prod-score-engraving-rules.svg","alt":"打谱与排版规范的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Engraving and Layout Rules: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 定下谱表大小与页边距，确认一页能容纳的系统数与目标演奏场景相符。
2. 调节拍间距，让最短时值保持稳定宽度，密集和弦与装饰音得到额外空间。
3. 处理垂直避让：分开相邻声部的符干，让临时记号贴近对应音符，避免加线穿过别的谱表。
4. 安排连线与系统断点，让连线不跨断行、断点落在乐句之间。
5. 设置分页，给翻页留出时间，检查翻页是否落在乐句中间。
6. 缩到七成做视觉检查，再从总谱抽取分谱逐份核对，最后跟着慢速回放读一遍。

## 具体案例

场景一：众赞歌的四个声部挤在一起。先看谱表间距与符干方向，让相邻声部的符干相背；再检查临时记号是否对到正确的线，必要时拉开纵向距离。

场景二：钢琴奏鸣曲音区跨度大，加线密集。检查加线是否穿过相邻谱表，低音区的加线是否让谱表整体上移；必要时调整谱表间距或用八度记号减少加线。

场景三：人声与钢琴的歌词与伴奏对不齐。先给人声歌词预留横向空间，再检查钢琴声部的拍点是否与歌词重音对齐；歌词行与伴奏行不要共用一套间距参数。

## 失败案例与排查

| 读谱时的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 临时记号看错行 | 谱表间距与记号位置 | 谱表过近、记号偏离音符 | 拉开谱表，把记号贴近对应音符 |
| 连线在系统断点处断开 | 连线与断点的位置 | 断点落在乐句中间 | 把断点移到乐句之间，重排连线 |
| 翻页时排练停住 | 分页位置 | 翻页落在乐句中间 | 调整分页，留出翻页时间 |
| 加线穿过别的谱表 | 纵向避让 | 音区跨度大、谱表过近 | 拉开谱表或用八度记号减少加线 |
| 缩略后读不清 | 间距与线宽 | 系统拉得过满 | 放宽间距、增加页数，不用页数衡量质量 |
| 分谱不好用 | 是否从总谱直接裁切 | 未按单人阅读重排 | 从通过检查的总谱重新抽取并逐份核对 |

排查顺序是：先看纵向碰撞，再看横向间距，然后看连线与断点，最后看分页与缩略可读性。纵向碰撞没解决时，调整横向间距不会让读谱变清楚。

## 练习与验收标准

练习一：取一份四声部众赞歌，检查每个临时记号是否对到正确的线、相邻声部符干是否分开。验收标准是你能指出至少一处原稿中的碰撞，并说明用什么调整解决。

练习二：把一份带歌词的乐谱缩到七成，再跟慢速回放读一遍。验收标准是你能说清缩略后仍可读的段落与读不清的段落，并把读不清的原因归到间距或线宽。

练习三：从一份总谱抽取分谱，检查行号、休止符与翻页是否适合单人演奏。验收标准是你能说明分谱为什么不能从总谱直接裁切，并列出至少两处需要重排的地方。

完成这三步后，面对一份谱面你应该先查碰撞、再查间距、最后查分页与缩略可读性。如果第一反应是页数越少越好，回到排查表从纵向碰撞那一行重新开始。

## 相关条目

进一步对照：[[glossary:score]]、[[glossary:full-score]]、[[glossary:clef]]、[[glossary:ledger-line]]。
:::

::: en

```image
{"src":"assets/images/prod-score-engraving-rules-en.svg","alt":"打谱与排版规范的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Engraving and Layout Rules: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can enter notes in an engraving program, adjust staff size and export a PDF, and know what ledger lines, stems, accidentals and slurs are. You do not need publishing knowledge, but you must accept one premise: engraving aims at fewer misreadings, not decoration. By the end you should explain how horizontal spacing and vertical avoidance are allocated, why system breaks and page turns belong between phrases, why full and part scores are laid out separately, and how to check at sight with a reproducible method. You should also know that the four-voice example here only suggests how spacing sounds and cannot replace a visual check at seventy percent.

## Where it gets hard

Crowded staves make accidentals point to the wrong line. A slur broken across a system cuts a phrase, and a page turn inside a phrase stops rehearsal.

The same music reads very differently with different spacing, slurs and page breaks. The hard spots cluster in three places: vertically, staves too close together make accidentals, ledger lines and stems crowd, and the eye spends an extra second assigning a sign to the right line; horizontally, a slur across a system break cuts a phrase in two and removes its breath; and at page turns, a turn in the middle of a phrase forces the player to turn with one hand and play with the other. None of these changes a note, yet all of them change the speed and accuracy of reading.

## How it runs

Horizontal spacing follows the shortest duration, then stretches for dense harmony, ornaments and lyrics. Vertically, voices, stems and accidentals avoid collisions, and slurs clear noteheads. System breaks fall between phrases, and pages leave time to turn. Software uses collision detection and elastic spacing. Full and part scores are laid out separately.

Take the mechanism apart: horizontally each duration gets a base width, the shortest note sets the grid, and dense harmony, ornaments and vocal lyrics stretch it further because chords and long words need more room. Vertically the layout avoids collisions by pointing neighbouring stems opposite ways, keeping accidentals close to their notes, and preventing ledger lines from crossing other staves; slurs travel outside noteheads. System breaks belong between phrases, not inside syllables, and pages leave time to turn. Software finds overlaps with collision detection and pushes them apart with elastic spacing, but the rules remain human decisions. A full score shows relationships among all parts; a part score gives one player a clear reading path. Their goals differ, so each is laid out separately and a part cannot simply be cut from the full score.

## Practice and judgement

Set staff size and margins, adjust beat spacing, then slurs and page turns. Check tied notes across systems, repeated accidentals and stem direction between voices. Shrink to seventy percent to test legibility; extract parts after the full score.

Work from large to small: set staff size and margins, which decide how many systems fit a page; then adjust beat spacing so the shortest value keeps a stable width and dense passages are not crushed; then handle slurs and pagination. Run a checklist: tied notes across systems clear at both ends, accidentals not redundantly repeated within a bar, stems of adjacent voices separated, ledger lines not crossing other staves. Shrink the page to seventy percent and read again; if it still reads at that size, spacing and line weights are robust. Only after the full score passes, extract parts and check that their staff count, rests and system numbers suit a single reader; a good full score does not automatically make a usable part.

## What the ear catches

Layout is silent, but reading along at slow playback shows where you stumble. Hear the breath at phrase ends and judge whether system breaks support it.

```audiolab
{"type": "instrument", "gm": "Church Organ", "synth": "blown", "phrase": ["C3", "G3", "C4", "E4", "G4"], "label": "Four voices stacked, hear the spacing", "label_en": "Four voices stacked, hear the spacing", "hint": "听低音与高音之间有没有空隙，再想象它们在谱表上的垂直距离", "hint_en": "Hear the gap between bass and treble, then picture their vertical distance on the staves"}
```

Hear the gap between bass and treble, then picture their vertical distance on the staves. Reading along at slow playback exposes where the eye stumbles, and that is usually where spacing or slurs are wrong. Hearing the breath at phrase ends tells you whether system breaks support the phrasing. Hearing is a helper here, locating phrase edges and voice gaps; the final judgement returns to the visual check at reduced size. This four-voice example only suggests how spacing sounds and cannot replace looking at the score.

## Easy to get wrong

Auto layout is not one click; white space is not clarity; a fine full score does not make a usable part. Fewer pages can read worse when systems are stretched full.

The first error is assuming auto layout finishes the job; collision detection handles known overlaps, but phrase boundaries, lyric alignment and turn timing still need human judgement. The second is treating white space as clarity: an over-empty page makes the eye travel farther between lines and harder to follow a voice; clarity comes from regular spacing, not more blank area. The third is assuming a good full score makes a usable part, since a part must be relaid out for one reader. A counterintuitive point: fuller systems mean fewer pages, but notes crowd together and reading slows, so fewer pages can read worse.

## Actionable steps

1. Set staff size and margins, confirming how many systems fit a page in the intended playing situation.
2. Adjust beat spacing so the shortest value keeps a stable width and dense chords and ornaments receive extra room.
3. Handle vertical avoidance: point neighbouring stems opposite ways, keep accidentals close to their notes, and stop ledger lines crossing other staves.
4. Arrange slurs and system breaks so slurs do not cross a break and breaks fall between phrases.
5. Set pagination to leave time for turns and check that no turn lands inside a phrase.
6. Do a visual check at seventy percent, then extract and verify each part from the full score, and finally read along with slow playback.

## A concrete case

Case one: four voices crowd in a chorale. Look at staff spacing and stem direction first, pointing adjacent stems opposite ways; then check that accidentals point to the right line and widen vertical distance if needed.

Case two: a piano sonata spans a wide range with dense ledger lines. Check whether ledger lines cross adjacent staves and whether low lines push the staff upward; use wider spacing or octave marks to reduce them.

Case three: lyrics and accompaniment do not align in a vocal score. Reserve horizontal room for the lyrics first, then check that piano attacks match lyric stress; lyric and accompaniment lines should not share one spacing setting.

## Failure cases and checks

| What you read | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Accidentals point to the wrong line | Staff spacing and sign position | Staves too close or signs detached | Widen staves and move signs near their notes |
| A slur breaks at a system end | Slur and break placement | Break falls inside a phrase | Move the break between phrases and redraw the slur |
| Rehearsal stops at a page turn | Pagination | Turn falls inside a phrase | Adjust pagination to leave turning time |
| Ledger lines cross another staff | Vertical avoidance | Wide range with close staves | Widen staves or use octave marks |
| Illegible when reduced | Spacing and line weight | Systems stretched too full | Widen spacing and accept more pages |
| A part is unusable | Whether it was cut from the full score | Not relaid out for one reader | Re-extract from the approved full score and check each part |

Check vertical collisions first, then horizontal spacing, then slurs and breaks, and finally pagination and legibility at reduced size. Fixing horizontal spacing does not clarify a score whose vertical collisions remain.

## Exercises and acceptance

Exercise one: take a four-voice chorale and check that every accidental points to the right line and adjacent stems are separated. You pass when you can identify at least one collision in the original and say how you fixed it.

Exercise two: shrink a vocal score to seventy percent and read it along with slow playback. You pass when you can name the passages that remain legible and those that do not, and attribute the failure to spacing or line weight.

Exercise three: extract a part from a full score and check system numbers, rests and page turns for a single player. You pass when you can explain why a part cannot simply be cut from the full score and list at least two things that need relaying out.

With these done, a score should first prompt a collision check, then spacing, then pagination and legibility at reduced size. If your first move is to minimise page count, return to the check table and start at the vertical collision row.

## Related entries

See also: [[glossary:score]], [[glossary:full-score]], [[glossary:clef]], [[glossary:ledger-line]].
:::

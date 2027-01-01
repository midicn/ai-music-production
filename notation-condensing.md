---
id: notation-condensing
site: prod
cat: B6
title: 总谱缩编
title_en: Condensing a Full Score
summary: 缩编是给眼睛看的版本，分谱与力度仍要逐行还原。
summary_en: A condensed score is a reading view; parts, dynamics and cues still have to be unfolded line by line.
level: standard
tags: [记谱, 总谱, 缩编, 分谱]
tags_en: [notation, full score, condensing, parts]
alias: [总谱缩编, 缩编谱, condensing, condensed score]
order: 513
links:
  - "[[glossary:full-score]]"
  - "[[glossary:short-score]]"
  - "[[glossary:doubling]]"
  - "[[glossary:part]]"
  - "[[glossary:rehearsal-mark]]"
instances:
  - pdmx-000007 | 莫扎特《第四十交响曲》，长笛、双簧管、单簧管、巴松与圆号各占一轨，弦乐五部另起五行 | Mozart's Fortieth, flute, oboes, clarinet, bassoon and horns on separate tracks, five string lines beside them
  - mutopia-000497 | 贝多芬第五第一乐章，12 条轨按 one 到 twelve 编号，木管四支、圆号两支与弦乐五部各占一行 | Beethoven's Fifth, first movement, twelve tracks named one to twelve, four winds, two horns and five strings kept apart
  - oga-000052 | 游戏配乐《exploring the halls》除鼓组外有 8 条乐器轨，其中四条同为 Synth Strings 2，缩编时按功能并成两行 | A game cue with eight instrument tracks besides drums, four of them on the same Synth Strings 2 patch, where folding begins
sources:
  - Dorico 官方文档的 Condensing 章节，缩编组、分裂与合并规则
  - Samuel Adler, The Study of Orchestration, W. W. Norton，木管与铜管的加倍写法
  - Elaine Gould, Behind Bars, Faber Music，总谱布局与分谱标记
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
把四支圆号压成两行，指挥看得更清楚，圆号手却可能不知道哪一行是自己。缩编解决的是阅读，不是省纸。

## 缩编给谁看

缩编总谱主要给指挥、作曲者与排练用：一眼看到声部关系、和声密度与进入顺序。录音与出版仍用完整总谱，每个演奏员一行，力度、换乐器与休止都写清楚。缩编是显示层，底下的分谱与源文件不动。把缩编谱发给演奏员，等于让每个人猜自己属于哪一声部。

## 读者前提与学习目标

开始前只要能从总谱上找到某个声部，并知道分谱是从总谱派生出来的，就够用了。不需要先学会配器，知道两支同组乐器经常共享节奏即可。读完应做到四件事：说出缩编与完整总谱各自的读者；判断哪几行可以合并、哪几行必须保持独立；解释合并后力度、换乐器与提示音符怎样处理；识别自动缩编在哪些情况下会反复分合。文中的分组与行数都是起点和示例，用来建立尺度感，不是固定做法。下面的可执行步骤、具体案例、失败排查与练习验收，是通向这些目标的具体路径。

## 哪些行能并

能并的前提是节奏相同或互补，并且两台乐器在同一段里不需要各自的力度。木管两支一行最常见，铜管按 1/2 与 3/4 分两行，弦乐分奏不并。

| 组 | 常见缩法 | 前提 | 丢了什么 |
|---|---|---|---|
| 长笛 1/2 | 一行，符干分上下 | 节奏一致 | 各自的呼吸与力度 |
| 双簧管 1/2 | 一行，标 a2 | 节奏一致 | 音色差别 |
| 单簧管 B♭ 与 A | 一行，换乐器处注明 | 移调已处理 | 换乐器的间隙 |
| 巴松 1/2 | 一行 | 低音区分奏少 | 低音独立线 |
| 圆号 1 到 4 | 两行，1/2 与 3/4 | 分组固定 | 四支各自的力度 |
| 小号 1 到 3 | 一行或两行 | 换弱音器处拆开 | 弱音器切换 |
| 长号 1/2 与低音长号 | 两行，低音长号单列 | 低音长号有独立声部 | 合并后的低音走向 |
| 弦乐分奏 | 不并，按 div. 展开 | 分奏段 | 并了会被读成齐奏 |

表中丢掉的信息不是无关紧要的：各自的力度、呼吸与换乐器间隙，正是演奏员需要看到的内容。因此缩编只改变显示层，源文件里的每个声部仍独立存在。分组也不是固定规则，换乐器、加弱音器或分奏出现时都要拆开重写。

## 标记与分谱

缩编行里的力度要么写两份，要么写成 1. 强 2. 弱；两支吹同一句标 a2，只有一支时标 1. 或 solo。换乐器、加弱音器、分奏与合奏都要在行首写清。分谱从缩编总谱导出时逐行还原，提示音符与排练号跟着声部走。圆号 3 与 4 写在同一行时，用符干方向区分，别让一支替另一支让位。

标记的目的，是让读谱的人知道合并行里有几个人、各自做什么。写两份力度比只写一份更安全，因为演奏员按自己的那一半理解。提示音符与排练号必须跟着声部走，否则删掉源声部后提示会变成空白。分谱导出时要逐行还原，缩编谱上的合并不能带进分谱。

```image
{"src":"assets/images/prod-notation-condensing.svg","alt":"总谱缩编的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Condensing a Full Score: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认缩编的读者是谁，指挥、作曲还是排练，据此决定合并的程度。
2. 从完整总谱里挑出节奏相同或互补的同组声部，列出可并的候选行。
3. 检查每一行里是否存在各自的力度、换乐器或弱音器切换，有则拆开或标注。
4. 对合并行写明 a2、1./2. 或 solo，力度写两份或分别标明。
5. 把换乐器、加弱音器、分奏与合奏写在行首，提示音符与排练号跟声部走。
6. 用符干方向区分同行的两支乐器，避免一支替另一支让位。
7. 自动缩编后逐处检查声部交叉、换乐器与单边休止，必要时手动锁定。
8. 导出分谱，逐行还原合并，确认力度、提示与排练号都在各自声部上。

## 哪里会坏

节奏不同的声部硬并，看起来像一个人吹，实际要两个人，排练才发现。缩编后丢了提示音符，演奏员在长休止里数错小节。软件的自动缩编遇到声部交叉、换乐器或一方休止，会反复分合，需要手动锁死。页面少了，信息密度反而更高，翻页更急。拿缩编谱进录音棚，平衡与力度全凭猜。

最隐蔽的失败是看起来合理：两行合成一行后，谱面整齐，但演奏员按一个人的力度吹，结果两个人一起吹过了头。提示音符丢失的问题也要到排练中长休止处才暴露。自动缩编在边界情况下反复分合，会让同一段在不同页上呈现不同行数，读谱的人会以为自己看错了。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["G3","B3","D4","D4"],"label":"两个声部落到同一个音，缩编后只画一个音头","label_en":"Two parts land on the same pitch, drawn as one note head after condensing","hint":"听最后两个音重合，再想这一处在谱上标 a2 还是只写一个音","hint_en":"Hear the last two notes merge, then decide whether the page says a2 or just one note"}
```

## 具体案例

拿 pdmx-000007 做第一组对照：莫扎特《第四十交响曲》里长笛、双簧管、单簧管、巴松与圆号各占一轨，弦乐五部另起五行，照可执行步骤第 2 步挑出节奏一致的同组声部。第二组用 mutopia-000497，贝多芬第五第一乐章的 12 条轨按 one 到 twelve 编号，木管四支、圆号两支与弦乐五部各占一行，适合检查 1/2 与 3/4 的分组。第三组用 oga-000052，游戏配乐里四条同为 Synth Strings 2 的轨适合按功能并成两行，也最容易看出自动缩编的边界问题。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 排练时发现一行要两个人吹 | 节奏不同的声部被硬并 | 拆回两行，按各自主奏分别写力度 |
| 演奏员在长休止里数错小节 | 提示音符丢失 | 恢复提示音符，让它跟着声部走 |
| 同一段在不同页上行数不同 | 自动缩编反复分合 | 手动锁定合并组，尤其在声部交叉处 |
| 演奏员不知道自己是哪一支 | 同行两支没有用符干区分 | 用符干上下分开，并标 1./2. |
| 换弱音器处读不出来 | 合并行没有在切换处拆开 | 在切换行首写明，并临时拆成两行 |
| 缩编谱进棚后平衡全靠猜 | 把缩编当成了录音用总谱 | 换回完整总谱，每个演奏员一行 |

## 容易弄错的

缩编不是省纸，也不改变源文件；缩编行里的力度不能只写一份；分谱必须从缩编还原，不能把合并带进去。指挥看得清楚，不等于演奏员看得清楚。

## 练习与验收标准

练习一：在 pdmx-000007 上列出可并的候选行，并说明每一行丢掉了什么信息。验收标准是能指出合并的前提是节奏一致或互补，而不是乐器同组。

练习二：在 mutopia-000497 上为圆号 1 到 4 设计两行缩编，写明力度与符干方向。验收标准是能说明 1/2 与 3/4 分组的理由，并让四支各自的力度可读。

练习三：在 oga-000052 上比较自动缩编与手动锁定的结果。验收标准是能识别声部交叉与单边休止处的反复分合，并给出锁定方案。

练习四：从一份缩编谱导出分谱并逐行核对。验收标准是确认力度、提示音符与排练号都在各自声部上，而不是留在合并行里。

## 相关条目

进一步对照：[[glossary:full-score]]、[[glossary:short-score]]、[[glossary:doubling]]、[[glossary:part]]、[[glossary:rehearsal-mark]]。
:::

::: en
Put four horns on two staves and the conductor reads faster, while the horn players may no longer recognise their own line. Condensing serves reading, not paper.

```image
{"src":"assets/images/prod-notation-condensing-en.svg","alt":"总谱缩编的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Condensing a Full Score: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Who reads it

A condensed score serves the conductor, the composer and the rehearsal: voice leading, harmonic density and the order of entries at a glance. Recording and publication keep the full score, one staff per player, with dynamics, instrument changes and rests spelled out. Condensing is a view; the parts and the source file stay untouched. Hand a condensed score to a player and you ask each one to guess their own line.

## Prerequisites and learning goals

Before starting, it is enough to find a part in a full score and know that parts are derived from the score. You do not need orchestration first; knowing that two instruments in a section often share a rhythm is enough. By the end you should be able to do four things: say who reads a condensed score and who reads a full one; judge which staves can merge and which must stay apart; explain how dynamics, instrument changes and cues are handled after a merge; and recognise when automatic condensing keeps splitting and recombining. The groupings and staff counts here are starting points and examples for getting a sense of scale, not fixed practice. The executable steps, concrete case, troubleshooting and exercises below are the route to those goals.

## Which staves can merge

Merging works when the rhythms match or interlock and neither instrument needs its own dynamic in that passage. Two woodwinds share a staff most often, horns split 1/2 and 3/4, and divisi strings stay open.

| Group | Usual fold | Condition | What is lost |
|---|---|---|---|
| Flutes 1/2 | One staff, stems up and down | Same rhythm | Separate breaths and dynamics |
| Oboes 1/2 | One staff marked a2 | Same rhythm | Timbre difference |
| Clarinets B♭ and A | One staff, change noted | Transposition handled | The gap for the swap |
| Bassoons 1/2 | One staff | Little low divisi | Independent bass line |
| Horns 1 to 4 | Two staves, 1/2 and 3/4 | Fixed pairing | Four separate dynamics |
| Trumpets 1 to 3 | One or two staves | Split at mute changes | Mute changes |
| Trombones 1/2 plus bass | Two staves, bass separate | Bass has its own line | The merged bass motion |
| Divisi strings | Do not fold, expand | Divisi passage | Folded, it reads as unison |

What the table loses is not trivial: separate dynamics, breaths and gaps for instrument changes are exactly what a player needs to see. Condensing changes only the display layer; every part remains independent in the source. Grouping is not a fixed rule either — an instrument change, a mute or a divisi passage calls for a split.

## Marks travel with the staff

Dynamics on a folded staff are printed twice or written as 1. loud 2. soft. Two players on one phrase take a2; one player takes 1. or solo. Instrument changes, mutes, divisi and tutti belong at the start of the line. Extracting parts unfolds every fold, and cue notes and rehearsal marks follow the voice. Horns 3 and 4 on one staff need opposing stems so one does not yield to the other.

Marks tell the reader how many players are on a folded staff and what each one does. Writing dynamics twice is safer than once, because each player reads their own half. Cues and rehearsal marks must follow the voice, or deleting the source leaves an empty cue. Extracting parts unfolds every fold; a merge on the condensed page must never travel into a part.

## Executable steps

1. Confirm who reads the condensed score — conductor, composer or rehearsal — and decide how far to merge.
2. From the full score, pick same-section parts with matching or interlocking rhythms and list candidate staves.
3. Check each candidate for individual dynamics, instrument changes or mute changes, and split or mark them.
4. Mark a2, 1./2. or solo on merged staves and write dynamics twice or separately.
5. Put instrument changes, mutes, divisi and tutti at the start of the staff, with cues and rehearsal marks following the voice.
6. Use opposing stems for two instruments on one staff so neither yields to the other.
7. After automatic condensing, check voice crossings, instrument changes and one-sided rests, and lock manually where needed.
8. Extract parts and unfold every fold, confirming dynamics, cues and rehearsal marks sit on the right voice.

## Where it breaks

Fold parts with different rhythms and the page looks like one player while the music needs two; the rehearsal finds out. Lose the cue notes and a player miscounts bars of rest. Automatic condensing splits and recombines around voice crossings, instrument changes and one-sided rests unless you lock it. Fewer pages raise the density, so page turns get harder. Take a condensed score into a session and balance becomes guesswork.

The most hidden failure is one that looks right: two staves become one, the page is tidy, but players read one dynamic and together play too loud. Missing cues only surface during a long rest in rehearsal. Automatic condensing around boundary cases can show different staff counts on different pages, making the reader think they misread the score.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["G3", "B3", "D4", "D4"], "label": "Two parts settle on one pitch and share a line after condensing", "label_en": "Two parts settle on one pitch and share a line after condensing", "hint": "Hear the last two notes merge, then decide whether the page says a2 or just one note", "hint_en": "Hear the last two notes merge, then decide whether the page says a2 or just one note"}
```

## A concrete case

Use pdmx-000007 for the first comparison: in Mozart's Fortieth, flute, oboes, clarinet, bassoon and horns each have a track and the five string parts another five, so follow step 2 to pick same-section staves with matching rhythm. The second pair is mutopia-000497, whose twelve tracks in Beethoven's Fifth are named one to twelve with four winds, two horns and five strings, ideal for checking the 1/2 and 3/4 pairing. The third is oga-000052, where four tracks on the same Synth Strings 2 patch can be folded into two lines by function, and where automatic condensing shows its boundary problems most clearly. All three are in this page's instance list and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| A line turns out to need two players | Parts with different rhythms were folded | Split back into two staves with separate dynamics |
| A player miscounts bars of rest | Cue notes were lost | Restore the cue so it follows its voice |
| Staff counts differ between pages | Automatic condensing keeps splitting and recombining | Lock the fold manually, especially at crossings |
| A player cannot tell which horn they are | Two instruments on one staff lack stem direction | Use opposing stems and mark 1./2. |
| A mute change cannot be read | The merged staff was not split at the change | Mark it at the staff head and split temporarily |
| Balance is guesswork in a session | A condensed score used as a recording score | Return to the full score, one staff per player |

## Common misunderstandings

Condensing is not about saving paper and does not change the source; dynamics on a folded staff cannot be written once; parts must be unfolded from the condensed score rather than inheriting the merge. A clear score for the conductor is not necessarily clear for the player.

## Exercises and acceptance criteria

Exercise one: on pdmx-000007 list candidate staves for merging and say what each loses. The acceptance criterion is naming matching or interlocking rhythm as the condition, not simply belonging to the same section.

Exercise two: design a two-stave fold for horns 1 to 4 on mutopia-000497 with dynamics and stem direction. The acceptance criterion is justifying the 1/2 and 3/4 pairing and keeping all four dynamics readable.

Exercise three: compare automatic condensing with a manually locked version on oga-000052. The acceptance criterion is identifying repeated splits at voice crossings and one-sided rests and proposing a lock.

Exercise four: extract parts from a condensed score and check them staff by staff. The acceptance criterion is confirming dynamics, cues and rehearsal marks sit on each voice, not on the merged staff.

## Related entries

See also: [[glossary:full-score]], [[glossary:short-score]], [[glossary:doubling]], [[glossary:part]], [[glossary:rehearsal-mark]].
:::

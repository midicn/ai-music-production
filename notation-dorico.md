---
id: notation-dorico
site: prod
cat: B6
order: 500
title: Dorico 工作流
title_en: A Dorico Workflow
summary: 先建编制与 Flow，再录音符；分谱与缩编是派生物，顺序反了返工最久。
summary_en: Set the ensemble and flows before entering notes; parts and condensing are derived, and the wrong order costs the most rework.
level: standard
tags: [Dorico, 制谱, 工作流, 分谱]
tags_en: [Dorico, notation, workflow, parts]
alias: [Dorico 工作流, Dorico 制谱流程, Dorico 分谱, Dorico workflow]
links:
  - "[[glossary:score]]"
  - "[[glossary:full-score]]"
  - "[[glossary:clef]]"
instances:
  - m21-000001 | 四声部众赞歌，声部进行规矩，适合走完编制、录入、分谱的全程
  - musicnet-000248 | 木管五重奏，五件乐器各有分谱，缩编与分谱的先后最容易在这里出错
  - openscore-000008 | 舒伯特《魔王》，人声与钢琴两个谱表，歌词落位与伴奏间距一起考验版面
  - mutopia-000498 | 贝多芬第五交响曲第二乐章，声部多、系统长，适合检查缩编后的总谱
sources:
  - Steinberg Dorico 操作手册，Setup、Write、Engrave 与 Condensing 章节（官方文档）。
  - Elaine Gould, Behind Bars, Faber，总谱与分谱的版面规则。
  - MusicXML 4.0 规范，谱面交换的字段定义。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
打开 Dorico 先点音符，是返工的起点。编制、Flow 与版面还没定，后面每加一件乐器都要重排一次。

## 先建编制，别急着打音符

Setup 里把演奏者、乐器与人数定下来，再决定这份工程分几个 Flow。一个乐章一个 Flow，或一套配乐一段一个 Flow，速度、调号与排练号各自独立。编制写错，Condensing 会把不该合并的声部并到一行，分谱也跟着错。模板里先选纸张与谱表大小，页面定得越早，后面手动避让越少。

## 读者前提与学习目标

开始前只要能说出一份总谱里有哪些乐器、每样几件，并知道分谱是从总谱派生的，就够用了。不需要先学完所有命令，知道 Setup、Write、Engrave 大致分工即可。读完应做到四件事：按 Setup 到 Export 的顺序列出六个阶段；说明编制变动为什么会连带影响缩编与分谱；在总谱改动后完成三处回头检查；解释为什么顺序反了返工最久。文中的阶段顺序与检查项都是起点和示例，用来建立尺度感，不是固定流程。下面的可执行步骤、具体案例、失败排查与练习验收，是通向这些目标的具体路径。

## 六个阶段

| 阶段 | 在哪做 | 做完检查 |
|---|---|---|
| 建编制 | Setup | 乐器、人数、移调是否正确 |
| 录音符 | Write | 时值、连音线、歌词是否成句 |
| 加表情 | Write | 力度、奏法、分句是否落到音符 |
| 排版 | Engrave | 系统断点、翻页、避让是否可读 |
| 缩编与分谱 | Setup / Engrave | 合并声部是否正确，分谱是否同步 |
| 导出 | File | PDF 字体、MusicXML、音频是否完整 |

阶段之间会来回走，但每次回到前面的阶段，都要把后面的结果重新看一遍。尤其是编制变动，它会让缩编与分谱一起重算。

表中每一步的检查项，都是为了在错误扩大之前把它挡住：编制错会传到缩编与分谱，音符错会传到表情与排版，排版错会传到导出。来回走不是问题，问题是回到前面之后没有重看后面的结果。

## 分谱是派生物，不是副本

Dorico 的分谱由总谱派生，改总谱后分谱跟着变。分谱里手动挪过的力度、换页与提示会作为局部覆盖保留；改编制时这些覆盖可能失效，需要回头看。给每份分谱单独设版面，别在总谱里替演奏者决定翻页。排练号与提示也要在分谱上检查，总谱整齐不代表分谱好读。

派生的意思是：总谱是源头，分谱是结果。手动覆盖只是临时补丁，一旦源头变了，补丁可能落错位置。给每份分谱单独设版面，是因为演奏者看到的页面与指挥看到的完全不同。总谱整齐，说明不了分谱好读，这是两件事。

```image
{"src":"assets/images/prod-notation-dorico.svg","alt":"Dorico 工作流的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for A Dorico Workflow: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在 Setup 里定下演奏者、乐器与人数，核对移调设置，再决定分几个 Flow。
2. 在模板里先选纸张与谱表大小，把页面定得越早越好。
3. 在 Write 里录音符，逐句核对时值、连音线与歌词是否成句。
4. 继续在 Write 里加力度、奏法与分句，确认它们落在音符上而不是小节上。
5. 到 Engrave 里调整系统断点、翻页与避让，以演奏者能读为准。
6. 检查 Condensing 的合并结果，确认缩编组符合编制意图。
7. 给每份分谱单独设版面，并检查排练号与提示在分谱上是否清楚。
8. 导出后逐页看 PDF，确认字体、MusicXML 与音频都完整。

## 改完总谱回头查三处

一查 Condensing：加人、减人、换移调乐器后，合并行是否还成立。二查提示谱：删掉源声部后，提示可能变成空白。三查版面覆盖：总谱里拉过的间距不会自动传给分谱，分谱可能挤在一起。每次大改后导出 PDF 逐页翻，不要只看屏幕。

三处检查对应三种不同的连带影响：编制变动改变合并关系，删除声部改变提示来源，手动间距改变不会跨文件传递。只看屏幕容易漏掉问题，因为屏幕上的显示与导出的 PDF 在字体和分页上可能有差别。逐页翻 PDF 是最后的保险。

## 具体案例

拿 m21-000001 做第一组对照：四声部众赞歌的声部进行规矩，适合走完编制、录入、分谱的全程，照可执行步骤从第 1 步做到第 8 步。第二组用 musicnet-000248，木管五重奏的五件乐器各有分谱，缩编与分谱的先后最容易在这里出错，适合检验第 6 与第 7 步。第三组用 openscore-000008，舒伯特《魔王》的人声与钢琴两个谱表，歌词落位与伴奏间距一起考验版面；mutopia-000498 的声部多、系统长，适合检查缩编后的总谱。这些都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 每加一件乐器都要重排 | 编制在录音符之后才改 | 回到 Setup 定好编制，再继续录入 |
| 缩编把不该合并的声部并到一行 | 编制或移调设置写错 | 核对 Setup 后重新检查 Condensing 分组 |
| 分谱里的力度位置不对 | 总谱改动后局部覆盖失效 | 在分谱上重看手动覆盖，必要时重做 |
| 分谱页面挤在一起 | 总谱的间距覆盖没有传给分谱 | 给分谱单独设版面，不要依赖总谱 |
| 提示谱变成空白 | 删掉了源声部 | 恢复或重新指定提示来源 |
| 导出后字体或分页不对 | 只看屏幕没有逐页看 PDF | 导出 PDF 逐页翻，再核对字体与分页 |

## 顺序错在哪

先排版后改编制，所有手动断行都要重来；先导分谱后改总谱，分谱里的旧覆盖会和新音符打架；用 MusicXML 从别处导入，音符与多数记号能带过来，手动调过的版面带不过来。Dorico 的强项是结构，结构没建对，强项就变成返工。

顺序错的共同点，是把本应在前一步决定的事留到了后面。排版在编制之前，等于在没定稿的页面上做精细工作；分谱在总谱之前，等于让结果反过来约束源头。MusicXML 导入能带过来音符与多数记号，是因为这些属于语义；带不过来手动版面，是因为那些属于坐标。结构没建对，Dorico 的强项反而放大返工。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["D4","E4","F4","G4","A4"],"label":"总谱上的一行，分谱上的一个乐句","label_en":"One staff in the score, one phrase in the part","hint":"听五个音的呼吸，再想它在总谱与分谱上各要占几行","hint_en":"Hear the breath across five notes, then picture the space it needs in score and part"}
```

## 练习与验收标准

练习一：在 m21-000001 上按 Setup 到 Export 走完六个阶段，记录每一步的检查项。验收标准是能说明为什么要先建编制、后录音符，而不是照抄阶段名称。

练习二：在 musicnet-000248 上改动一次编制，再做三处回头检查。验收标准是能说出 Condensing、提示谱与版面覆盖各受什么影响。

练习三：给一份分谱单独设版面，并与总谱比较。验收标准是能说明为什么总谱整齐不代表分谱好读，以及手动覆盖为什么不跨文件传递。

练习四：用 MusicXML 导入一份外部谱，列出带过来与带不过来的内容。验收标准是能区分语义信息与手动坐标，并解释顺序错在哪里。

## 相关条目

进一步对照：[[glossary:score]]、[[glossary:full-score]]、[[glossary:clef]]。
:::

::: en
Opening Dorico and typing notes first is how rework begins. Until the ensemble, the flows and the page are set, every added instrument forces another layout pass.

```image
{"src":"assets/images/prod-notation-dorico-en.svg","alt":"Dorico 工作流的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for A Dorico Workflow: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Build the ensemble first

In Setup, fix the players, instruments and section sizes, then decide how many flows the project needs. One flow per movement, or one per cue, keeps tempo, key and rehearsal marks separate. A wrong ensemble makes Condensing merge voices that should stay apart, and the parts inherit the mistake. Choose paper and staff size in the template; the earlier the page is fixed, the less manual collision work later.

## Prerequisites and learning goals

Before starting, it is enough to name the instruments in a full score, how many of each, and know that parts are derived from the score. You do not need every command first; knowing roughly what Setup, Write and Engrave do is enough. By the end you should be able to do four things: list the six stages from Setup to Export; explain why an ensemble change also affects condensing and parts; perform the three post-edit checks; and say why the wrong order costs the most rework. The stage order and check items are starting points and examples for getting a sense of scale, not a fixed procedure. The executable steps, concrete case, troubleshooting and exercises below are the route to those goals.

## Six stages

| Stage | Where | Check before moving on |
|---|---|---|
| Ensemble | Setup | Instruments, player counts and transpositions |
| Notes | Write | Durations, slurs and lyrics form a phrase |
| Expression | Write | Dynamics, articulations and phrasing sit on notes |
| Layout | Engrave | System breaks, page turns and collisions read clearly |
| Condensing and parts | Setup / Engrave | Merged staves are correct and parts follow |
| Export | File | PDF fonts, MusicXML and audio are complete |

You will move back and forth, but every return to an earlier stage means rechecking what came after. An ensemble change, in particular, recalculates condensing and parts together.

Each check in the table stops an error before it grows: an ensemble error reaches condensing and parts, a note error reaches expression and layout, and a layout error reaches export. Moving back and forth is fine; the problem is returning to an earlier stage without rechecking what came after.

## Parts are derived

Dorico derives parts from the score, so a score edit reaches the part. Manual moves of dynamics, page turns and cues stay as local overrides; change the ensemble and those overrides may no longer apply. Give each part its own layout instead of deciding page turns for the player from the score. Check rehearsal marks and cues in the part as well; a tidy score says little about a readable part.

Derived means the score is the source and the part is the result. A manual override is only a temporary patch, and when the source changes the patch may land in the wrong place. Give each part its own layout because what a player sees differs completely from what a conductor sees. A tidy score says nothing about whether a part reads well — those are separate questions.

## Executable steps

1. Fix players, instruments and section sizes in Setup, check transpositions, then decide how many flows you need.
2. Choose paper and staff size in the template, settling the page as early as possible.
3. Enter notes in Write and check durations, slurs and lyrics phrase by phrase.
4. Still in Write, add dynamics, articulations and phrasing, confirming they sit on notes rather than bars.
5. In Engrave, adjust system breaks, page turns and collisions with the player's reading in mind.
6. Check the Condensing result and confirm the fold groups match the ensemble's intent.
7. Give each part its own layout and check that rehearsal marks and cues read clearly in the part.
8. Export, then turn every page of the PDF and confirm fonts, MusicXML and audio are complete.

## Three checks after a score edit

First, condensing: after adding, removing or transposing an instrument, do the merged staves still hold? Second, cues: delete the source voice and a cue may turn blank. Third, layout overrides: spacing pulled in the score does not travel to the part, which may now be cramped. After any large edit, export a PDF and turn every page rather than trusting the screen.

The three checks cover three kinds of knock-on effect: an ensemble change alters merge relationships, deleting a voice alters cue sources, and manual spacing does not cross files. Trusting the screen misses problems because display and exported PDF can differ in fonts and pagination. Turning every page of the PDF is the final insurance.

## A concrete case

Use m21-000001 for the first comparison: a four-part hymn with regular voice leading suits the full pass from ensemble to parts, so follow steps 1 to 8. The second pair is musicnet-000248, whose five woodwinds each have a part and where the order of condensing and parts most often goes wrong, ideal for steps 6 and 7. The third is openscore-000008, where Schubert's Erlkönig puts voice and piano on two staves and tests lyric placement against accompaniment spacing; mutopia-000498 has many parts and long systems, suitable for checking the condensed score. All are in this page's instance list and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Every added instrument forces a re-layout | Ensemble changed after notes were entered | Return to Setup and settle the ensemble before continuing |
| Condensing merges staves that should stay apart | Ensemble or transposition set wrongly | Check Setup, then re-examine Condensing groups |
| Dynamics sit in the wrong place in a part | Local overrides failed after a score edit | Recheck manual overrides in the part and redo where needed |
| A part page is cramped | Score spacing overrides did not travel | Give the part its own layout instead of relying on the score |
| A cue turned blank | Source voice deleted | Restore or reassign the cue source |
| Fonts or pagination are wrong after export | Screen checked instead of the PDF | Export and turn every page, checking fonts and pagination |

## Where the order breaks

Lay out before changing the ensemble and every manual break is lost. Export parts before the score is final and old overrides fight the new notes. Import through MusicXML and notes plus most markings survive, but hand-adjusted layout does not. Dorico is strong on structure; get the structure wrong and that strength becomes the rework.

Every wrong order shares the same fault: leaving a decision that belongs to an earlier step until later. Layout before ensemble is fine work on an unfinished page; parts before score lets the result constrain the source. MusicXML brings notes and most markings because they are semantic, but not manual layout because that is coordinates. With the structure wrong, Dorico's strength amplifies the rework.

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["D4","E4","F4","G4","A4"],"label":"One staff in the score, one phrase in the part","label_en":"One staff in the score, one phrase in the part","hint":"Hear the breath across five notes, then picture the space it needs in score and part","hint_en":"Hear the breath across five notes, then picture the space it needs in score and part"}
```

## Exercises and acceptance criteria

Exercise one: take m21-000001 through the six stages from Setup to Export, logging each check. The acceptance criterion is explaining why the ensemble precedes the notes rather than copying the stage names.

Exercise two: change the ensemble once on musicnet-000248 and perform the three post-edit checks. The acceptance criterion is stating what condensing, cues and layout overrides each inherit.

Exercise three: give one part its own layout and compare it with the score. The acceptance criterion is explaining why a tidy score does not guarantee a readable part and why manual overrides do not cross files.

Exercise four: import an external score through MusicXML and list what survived and what did not. The acceptance criterion is distinguishing semantic information from manual coordinates and locating where the order went wrong.

## Related entries

See also: [[glossary:score]], [[glossary:full-score]], [[glossary:clef]].
:::

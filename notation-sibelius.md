---
id: notation-sibelius
site: prod
cat: B6
order: 502
title: Sibelius 工作流
title_en: A Sibelius Workflow
summary: 拿到别人的谱，先清理再排版；分谱随总谱一起长，不是最后才抽。
summary_en: With a score from someone else, clean before you lay out; parts grow with the score, not at the end.
level: core
tags: [Sibelius, 制谱, 分谱, 改编]
tags_en: [Sibelius, notation, parts, arranging]
alias: [Sibelius 工作流, Sibelius 制谱流程, Sibelius 分谱, Sibelius workflow]
links:
  - "[[glossary:score]]"
  - "[[glossary:full-score]]"
  - "[[instrument:voice]]"
instances:
  - musicnet-000248 | 木管五重奏，五份分谱各自独立，适合检查 Dynamic Parts 是否跟着总谱改
  - cyberhymnal-000005 | 四声部赞美诗加管风琴，声部与和声规矩，导入后最容易看出清理是否到位
  - pdmx-000600 | 《拉德茨基进行曲》，反复多、段落短，分谱的跳转与排练号最容易被改乱
  - pdmx-000007 | 莫扎特第四十交响曲，声部密，适合检查总谱到分谱的版面继承
sources:
  - Avid Sibelius Reference Guide，Dynamic Parts、Magnetic Layout 与 Review 章节（官方文档）。
  - Elaine Gould, Behind Bars, Faber，分谱与总谱的版面规则。
  - MusicXML 4.0 规范，导入导出的字段定义。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
别人发来的 MusicXML 打开就能印，是很少见的情况。导入后的第一小时，决定的不是版面，而是后面还要改几遍。

## 拿到一份别人的谱

先看三件事：拍号与速度有没有落在正确的小节，移调乐器是否按谱表设置，歌词与力度是否还在各自的位置。导入器会把认得的记号放进去，认不出的变成文字或直接丢失。先别动版面，把结构对齐，再谈排版。结构错一小节，后面每一页都要跟着挪。

## 读者前提与学习目标

开始前只要能认出拍号、调号与力度记号，并知道分谱是随总谱生成的，就够用了。不需要先学完所有设置，知道导入会认出一部分记号、丢掉另一部分即可。读完应做到四件事：按清单完成导入后的清理；说明为什么结构没对齐之前不能排版；解释 Dynamic Parts 与总谱的同步关系；说出 Magnetic Layout、House Style 与 Document Setup 各管什么。文中的检查项与开关都是起点和示例，用来建立尺度感，不是固定做法。下面的可执行步骤、具体案例、失败排查与练习验收，是通向这些目标的具体路径。

## 导入后的清理清单

| 检查项 | 通过标准 |
|---|---|
| 拍号、调号、速度 | 从小节线开始，速度文字附着在拍号上 |
| 连音线与三连音 | 跨过正确的小节，括号完整 |
| 移调乐器 | 谱表设置与显示音高一致 |
| 力度、奏法、文字 | 附着在音符上，不浮在小节线上 |
| 隐藏谱表与空白小节 | 没有多余空页与空系统 |
| 分谱页面 | 尺寸与页边继承总谱，不是默认值 |

清单过完再改版面。清理时用 Focus on Staves 一次只看几行，比在满页总谱里找错快。遇到认不出的文字，先确认它是记号还是注释，再决定删掉还是重做。

清单的顺序反映了错误的传播路径：拍号与速度错会挪动后面所有小节，移调错会改变整个声部的音高，力度与文字错会影响演奏解读，隐藏谱表与空白小节会浪费页面。分谱页面放在最后，是因为它依赖总谱的设置。Focus on Staves 缩小视野，让错误更容易被发现；认不出的文字先判断性质，再决定怎么处理。

## 分谱与总谱的关系

Sibelius 的 Dynamic Parts 从总谱生成，改总谱时分谱同步。分谱里手动挪过的对象会保留局部位置，改得越多，越要在每次大改后重看。给分谱设单独的页面与谱表大小，别把总谱的缩编版面直接套给演奏者。排练号、提示与翻页要按分谱检查，总谱上看不出来。

同步关系意味着总谱是源头，分谱是结果；但手动挪过的对象会保留局部位置，成为源头之外的例外。例外越多，越需要在每次大改后重看。给分谱单独设页面与谱表大小，是因为演奏者看到的页面与指挥不同。排练号、提示与翻页的问题只在分谱上暴露，总谱整齐说明不了什么。

```image
{"src":"assets/images/prod-notation-sibelius.svg","alt":"Sibelius 工作流的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for A Sibelius Workflow: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 打开导入的谱，先按清单检查拍号、调号、速度与小节线是否对齐。
2. 检查连音线与三连音的跨小节与括号，确认移调乐器按谱表设置。
3. 检查力度、奏法与文字是否附着在音符上，而不是浮在小节线上。
4. 删除隐藏谱表与空白小节，确认分谱页面尺寸继承总谱。
5. 清理完成后再动版面，清理时用 Focus on Staves 一次看几行。
6. 设置 Magnetic Layout 的避让、House Style 的字体与间距、Document Setup 的纸张与页边。
7. 每次大改后逐份检查分谱的排练号、提示与翻页。
8. 交付前导出 PDF 逐页看，并把分谱当独立文件读一遍。

## 版面三个开关

Magnetic Layout 负责避让，关掉它会得到更多自由，也会得到更多碰撞。House Style 决定字体、线宽与间距，从一份已经合格的谱导入样式，比逐项调快。Document Setup 管纸张、页边与谱表大小，改它会让所有手动断行重算。三个开关都动过之后，导一次 PDF 逐页看。

三个开关的作用层次不同：Magnetic Layout 管局部碰撞，House Style 管全局样式，Document Setup 管页面骨架。关掉避让看似自由，实则把碰撞的责任转嫁给你。导入合格样式比逐项调快，是因为样式是一套互相配合的值。改纸张会让所有手动断行重算，所以它要最先定。三个都动过之后，必须用 PDF 做最终核对。

## 具体案例

拿 musicnet-000248 做第一组对照：木管五重奏的五份分谱各自独立，适合检查 Dynamic Parts 是否跟着总谱改，照可执行步骤第 7 步逐份看。第二组用 cyberhymnal-000005，四声部赞美诗加管风琴的声部与和声规矩，导入后最容易看出清理是否到位。第三组用 pdmx-000600，《拉德茨基进行曲》反复多、段落短，分谱的跳转与排练号最容易被改乱；pdmx-000007 声部密，适合检查总谱到分谱的版面继承。这些都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 每页都要跟着挪 | 结构错了一小节 | 回到清单第 1 步，先对齐拍号与速度 |
| 三连音听着对但读不出来 | 导入时丢了括号 | 手动补回括号，再核对跨小节位置 |
| 力度浮在小节线上 | 记号没有附着在音符上 | 重新附着到音符，确认随音符移动 |
| 分谱页面是默认值 | 没有让页面继承总谱 | 设置分谱页面尺寸与页边，别用默认 |
| 分谱有碰撞或空页 | 大改后没有重看局部覆盖 | 逐份检查分谱，必要时重做手动覆盖 |
| 对方机器上字体被替换 | 字体缺失撑开间距 | 导出 PDF 核对，或嵌入字体后再交付 |

## 交付前的失败模式

只查总谱不查分谱，演奏者拿到的是另一份版面；导入时丢了三连音括号，回放听着对，谱面却读不出三连音；字体在对方机器上缺失，替换字体把间距撑开。Sibelius 能记住很多局部修改，代价是这些修改不会自己变干净。交付前把分谱当独立文件读一遍，比再调一次总谱有用。

三种失败模式的共同点，是检查的对象与交付的对象不一致：你查的是总谱，演奏者拿到的是分谱；你听的是回放，读者看的是谱面；你用的是自己的机器，对方用的是另一台。Sibelius 记住局部修改的能力是双刃剑，修改不会自己变干净，所以要主动把分谱当独立文件读一遍。

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"blown","phrase":["C4","E4","G4","C5"],"label":"赞美诗的四声部","label_en":"Four voices in a hymn","hint":"听四个声部是否同时换气，再想它们在总谱与分谱上各占一行","hint_en":"Hear whether the four voices breathe together, then picture each one on its own staff"}
```

## 练习与验收标准

练习一：在 cyberhymnal-000005 上按清理清单逐项检查。验收标准是能说明为什么结构没对齐之前不能排版，以及清单各项的传播顺序。

练习二：在 musicnet-000248 上改动一次总谱，再逐份检查分谱。验收标准是能说出 Dynamic Parts 的同步关系，以及手动覆盖为什么会失效。

练习三：分别调整 Magnetic Layout、House Style 与 Document Setup，记录各自的用途。验收标准是能说明三个开关管的是局部碰撞、全局样式还是页面骨架。

练习四：为一份谱做交付前核对。验收标准是把分谱当独立文件读一遍，并确认字体与间距在对方机器上不会变样。

## 相关条目

进一步对照：[[glossary:score]]、[[glossary:full-score]]、[[instrument:voice]]。
:::

::: en
A MusicXML file from someone else rarely opens ready to print. The first hour decides not the layout but how many more passes the score will need.

```image
{"src":"assets/images/prod-notation-sibelius-en.svg","alt":"Sibelius 工作流的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for A Sibelius Workflow: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## A score someone else wrote

Check three things first: whether time signatures and tempo marks land on the right bar, whether transposing instruments follow their staves, and whether lyrics and dynamics still sit where they belong. The importer keeps what it recognises; the rest becomes text or disappears. Leave the layout alone until the structure lines up. One bar off and every page after it shifts.

## Prerequisites and learning goals

Before starting, it is enough to recognise time signatures, key signatures and dynamics and know that parts are generated from the score. You do not need every setting first; knowing that import recognises some markings and drops others is enough. By the end you should be able to do four things: complete the clean-up checklist; explain why layout waits until structure aligns; describe how Dynamic Parts stay in sync with the score; and say what Magnetic Layout, House Style and Document Setup each control. The checks and switches here are starting points and examples for getting a sense of scale, not fixed practice. The executable steps, concrete case, troubleshooting and exercises below are the route to those goals.

## Clean-up checklist

| Check | Pass condition |
|---|---|
| Time signature, key, tempo | Start on the barline; tempo text attaches to the mark |
| Slurs and triplets | Cross the correct bars with complete brackets |
| Transposing instruments | Staff setting matches the displayed pitch |
| Dynamics, articulations, text | Attach to notes, not floating over barlines |
| Hidden staves and empty bars | No stray blank pages or systems |
| Part pages | Size and margins follow the score, not defaults |

Finish the list before touching layout. Focus on Staves, a few lines at a time, finds errors faster than a full page. When text is unrecognised, decide whether it was a marking or a comment before deleting or rebuilding it.

The list follows how errors spread: a wrong time signature or tempo shifts every later bar, a wrong transposition changes a whole part's pitch, wrong dynamics and text alter interpretation, and hidden staves and empty bars waste pages. Part pages come last because they depend on the score's settings. Focus on Staves narrows the view so errors stand out; unrecognised text must be judged before it is deleted or rebuilt.

## How parts relate to the score

Sibelius generates Dynamic Parts from the score, and a score edit reaches the part. Objects moved by hand keep local positions, so the more edits you make, the more often the part needs another look. Give parts their own page and staff size instead of applying the condensed score layout to the player. Check rehearsal marks, cues and page turns in the part; the score will not show the problem.

Sync means the score is the source and the part the result; but objects moved by hand keep local positions, becoming exceptions outside the source. The more exceptions, the more often a part needs another look after a big edit. Give parts their own page and staff size because a player sees a different page from a conductor. Rehearsal marks, cues and page turns only surface in the part; a tidy score says nothing.

## Executable steps

1. Open the imported score and check time signatures, key, tempo and barlines against the list.
2. Check slurs and triplets across bars with complete brackets, and transposing instruments against staff settings.
3. Check that dynamics, articulations and text attach to notes rather than floating over barlines.
4. Remove hidden staves and empty bars and confirm part pages inherit the score's size.
5. Touch layout only after cleaning, using Focus on Staves a few lines at a time.
6. Set Magnetic Layout avoidance, House Style fonts and spacing, and Document Setup paper and margins.
7. After each large edit, check rehearsal marks, cues and page turns in every part.
8. Before delivery, export a PDF and turn every page, then read each part as a separate document.

## Three layout switches

Magnetic Layout handles collision avoidance. Turn it off and you gain freedom and collisions in equal measure. House Style sets fonts, line widths and spacing; importing a style from a score that already reads well beats adjusting each value. Document Setup controls paper, margins and staff size, and changing it recalculates every manual break. After touching all three, export a PDF and read every page.

The switches work at different levels: Magnetic Layout handles local collisions, House Style global styling, and Document Setup the page skeleton. Turning off avoidance seems to free you but actually transfers collision work to you. Importing a good style beats adjusting each value because a style is a set of values that work together. Changing paper recalculates every manual break, so it must be settled first. After all three have changed, a PDF is the final check.

## A concrete case

Use musicnet-000248 for the first comparison: a woodwind quintet has five independent parts, ideal for checking whether Dynamic Parts follow a score edit; follow step 7 part by part. The second pair is cyberhymnal-000005, whose four-part hymn and organ have regular voices and harmony, so import problems are easy to spot. The third is pdmx-000600, the Radetzky March, where many repeats and short sections make part jumps and rehearsal marks easy to scramble; pdmx-000007 has dense voices and suits checking layout inheritance from score to part. All are in this page's instance list and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Every page shifts | One bar is structurally wrong | Return to list item 1 and align time signature and tempo |
| A triplet sounds right but cannot be read | Brackets lost on import | Restore brackets and recheck cross-bar placement |
| Dynamics float over a barline | Markings not attached to notes | Reattach to notes and confirm they move with them |
| Part pages are the default size | Pages were not set to inherit the score | Set part page size and margins, not defaults |
| A part has collisions or blank pages | Local overrides not reviewed after a big edit | Review each part and redo manual overrides where needed |
| Fonts substitute on another machine | Missing fonts widen spacing | Check the exported PDF or embed fonts before delivery |

## Failure modes before delivery

Check the score but not the parts and the player receives a different layout. Lose a triplet bracket on import and playback still sounds right while the page no longer reads as a triplet. A missing font on the recipient's machine substitutes another and pushes the spacing open. Sibelius remembers many local edits, and those edits do not clean themselves up. Read each part as a separate document before delivery; it is more useful than another pass on the score.

The three failure modes share one fault: what you checked is not what you delivered. You checked the score, the player receives the part; you heard playback, the reader sees the page; you used your machine, they use another. Sibelius's ability to remember local edits is double-edged because those edits never clean themselves, so read each part as a separate document.

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"blown","phrase":["C4","E4","G4","C5"],"label":"Four voices in a hymn","label_en":"Four voices in a hymn","hint":"Hear whether the four voices breathe together, then picture each one on its own staff","hint_en":"Hear whether the four voices breathe together, then picture each one on its own staff"}
```

## Exercises and acceptance criteria

Exercise one: check cyberhymnal-000005 against the clean-up checklist item by item. The acceptance criterion is explaining why layout waits for structure and the order in which list items propagate errors.

Exercise two: make one score edit on musicnet-000248 and review every part. The acceptance criterion is stating how Dynamic Parts stay in sync and why manual overrides can fail.

Exercise three: adjust Magnetic Layout, House Style and Document Setup and log each one's purpose. The acceptance criterion is saying whether each controls local collisions, global styling or the page skeleton.

Exercise four: perform a pre-delivery check on a score. The acceptance criterion is reading each part as a separate document and confirming fonts and spacing survive on another machine.

## Related entries

See also: [[glossary:score]], [[glossary:full-score]], [[instrument:voice]].
:::

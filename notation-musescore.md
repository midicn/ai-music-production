---
id: notation-musescore
site: prod
cat: B6
order: 504
title: MuseScore 工作流
title_en: A MuseScore Workflow
summary: 免费方案也能交付：先把模板、分谱与导出格式定好，再谈排版细节。
summary_en: A free tool can still deliver: settle the template, parts and export format before polishing the layout.
level: standard
tags: [MuseScore, 制谱, 开源, 教学]
tags_en: [MuseScore, notation, open source, teaching]
alias: [MuseScore 工作流, MuseScore 制谱流程, MuseScore 分谱, MuseScore workflow]
links:
  - "[[glossary:tablature]]"
  - "[[glossary:lead-sheet]]"
  - "[[instrument:classical-guitar]]"
instances:
  - thesession-000000 | 单声部舞曲，调号与反复清楚，适合课堂或社区乐团的短谱
  - nottingham-000001 | 单声部舞曲旋律短小，导入后改动少，适合检查模板与分谱
  - mutopia-000005 | 阿瓜多吉他练习曲，六线谱与标准谱并排，最考验谱表类型设置
  - pdmx-000013 | 《绿袖子》的简易改编，声部少，适合走完导出与分享
sources:
  - MuseScore Studio Handbook，音符输入、分谱与导出章节（官方文档）。
  - Elaine Gould, Behind Bars, Faber，基础版面规则。
  - MusicXML 4.0 规范，跨软件交换的字段定义。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
给学校乐队、社区合唱团或一节吉他课做谱，MuseScore 通常够用。够用的前提是先把模板与交付格式定下来，而不是打到一半再换纸张。

## 先问这份谱给谁

给演奏者读，还是给课堂投影，决定谱表大小、纸张与是否要六线谱。给业余乐团，分谱的翻页与排练号比总谱的缩编更重要。给自己改，MusicXML 与可编辑源文件比 PDF 更重要。先答这个问题，后面的模板选择才有依据。

## 读者前提与学习目标

开始前只要能认出五线谱与六线谱，并知道一份分谱是从总谱来的，就够用了。不需要先学复杂制谱，知道纸张与谱表大小会影响读谱即可。读完应做到四件事：根据读者决定模板与纸张；为吉他设置链接的标准谱与六线谱；按建谱、分谱、排版、交付的顺序检查任务；说出免费方案在复杂总谱与成品音频上的边界。文中的模板选择与纸张都是起点和示例，用来建立尺度感，不是固定做法。下面的可执行步骤、具体案例、失败排查与练习验收，是通向这些目标的具体路径。

## 模板与谱表

New Score 里选模板，再逐件加乐器；模板缺的声部手动补，别用复制谱表硬凑。吉他用标准谱加六线谱，两条谱表链接同一份音符，改一处两边同步。合唱用歌词行，不要用文字框逐字摆。页面设置先定 A4 或 Letter 与谱表毫米数，后面再调会牵动所有断行。

先定模板，是因为模板决定了纸张、谱表大小与默认样式，后面再改会让所有断行重来。模板缺的声部要手动补，复制谱表看似快，却会留下错误的乐器定义。吉他的两条谱表必须链接，否则改一处漏一处。合唱用歌词行而不是文字框，是因为歌词行会跟着音符走，文字框不会。页面设置越早定，后面的手动避让越少。

## 输入与排版

步进输入最适合有明确节奏的谱，先放时值再改音高；实时输入适合即兴素材，但量化会把连奏改成格子。力度、奏法与反复从面板拖到音符上，拖到小节上不会跟着音符走。排版先调风格里的间距与字体，再手动断行；手动断行会被下一次重排覆盖，能少用就少用。

输入方式的选择取决于素材：有明确节奏的谱用步进输入最稳，即兴素材用实时输入更快，但量化会把连奏改成格子。力度、奏法与反复必须拖到音符上，拖到小节上的记号不会跟着音符移动。排版先调风格，再手动断行，因为风格改动会触发重排，把手动断行覆盖掉；手动断行越少，后面的改动越省事。

```image
{"src":"assets/images/prod-notation-musescore.svg","alt":"MuseScore 工作流的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for A MuseScore Workflow: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先回答这份谱给谁读：演奏者、课堂投影还是自己改，据此定纸张与谱表大小。
2. 在 New Score 里选模板，逐件加乐器，缺的声部手动补，不复制谱表硬凑。
3. 吉他加标准谱与六线谱并链接，确认改一处两边同步。
4. 合唱加歌词行，不用文字框逐字摆。
5. 按素材选输入方式：明确节奏用步进，即兴素材用实时并小心量化。
6. 把力度、奏法与反复拖到音符上，而不是小节上。
7. 先在 Style 与页面设置里调间距和字体，再考虑手动断行。
8. 分谱单独检查翻页与排练号，交付时同时给 PDF 与可编辑源文件。

## 任务对照表

| 任务 | 在哪做 | 容易错的地方 |
|---|---|---|
| 建谱 | New Score / 模板 | 模板缺声部，后面加乐器会改版面 |
| 分谱 | Parts | 改总谱后忘了看分谱换页 |
| 吉他谱 | 链接谱表 | 两条谱表没有链接，改一处漏一处 |
| 排版 | Style / 页面设置 | 先手动断行，再改纸张，全部重来 |
| 交付 | Export | 只交 PDF，对方无法改；只交 MusicXML，版面丢失 |

表中每一项的错误都来自顺序或遗漏：模板缺声部是起点错，分谱忘看是漏项，谱表没链接是设置错，先断行后改纸是顺序错，只交一种格式是交付错。按表的顺序走，能把错误挡在扩大之前。

## 具体案例

拿 thesession-000000 做第一组对照：单声部舞曲的调号与反复清楚，适合课堂或社区乐团的短谱，照可执行步骤从第 1 步做到第 8 步。第二组用 nottingham-000001，单声部舞曲旋律短小，导入后改动少，适合检查模板与分谱。第三组用 mutopia-000005，阿瓜多吉他练习曲的六线谱与标准谱并排，最考验第 3 步的谱表链接；pdmx-000013 的《绿袖子》简易改编声部少，适合走完导出与分享。这些都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 加乐器后版面全变 | 模板缺声部，后补乐器改了版面 | 重选模板或从一开始就补齐声部 |
| 改一处谱表另一处没变 | 标准谱与六线谱没有链接 | 建立链接后重新确认两边同步 |
| 力度记号不跟着音符走 | 拖到了小节而不是音符 | 重新拖到音符上，再核对位置 |
| 手动断行在重排后消失 | 先断行后改纸张或风格 | 先在 Style 里定好，再断行 |
| 分谱翻页不顺 | 改总谱后没有检查分谱 | 逐份看分谱的翻页与排练号 |
| 对方无法继续编辑 | 只交了 PDF | 同时给出 PDF 与 MusicXML 或可编辑源文件 |

## 免费方案的边界

复杂管弦乐的总谱，MuseScore 的自动间距不如商业软件稳，声部多时手动避让会变多。内置音源适合校对，不适合当成品音频；要听真实音色，仍要导 MIDI 或 MusicXML 到 DAW。MuseScore.com 的分享与下载依赖账号与订阅档位，公开谱面的授权也要自己确认。免费省下的是授权成本，不是校对时间。

边界的核心是把工具用在适合的任务上：声部少、结构清楚的谱，MuseScore 很顺手；声部多的复杂总谱，自动间距需要更多人工介入。内置音源的价值在校对，而不是成品。分享与授权属于账号与法律层面，与制谱能力无关。免费省下的是授权成本，校对时间不会因此减少。

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (nylon)","synth":"plucked","phrase":["E3","G3","B3","E4"],"label":"吉他谱上的两个声部","label_en":"Two voices on a guitar staff","hint":"听低音与旋律是否分得开，再想它们在六线谱与标准谱上怎样并排","hint_en":"Hear whether bass and melody stay apart, then picture them side by side in tab and staff notation"}
```

## 练习与验收标准

练习一：为一份短谱确定读者、纸张与谱表大小，并说明理由。验收标准是能说明读者如何决定模板选择，而不是凭习惯。

练习二：在 mutopia-000005 上设置链接的标准谱与六线谱，改一处看另一处。验收标准是能确认两条谱表同步，并说出不链接会怎样。

练习三：按任务对照表检查一份谱的建谱、分谱、排版与交付。验收标准是能指出每一步最容易错在哪里，并给出排查动作。

练习四：比较内置音源与 DAW 回放。验收标准是能说明内置音源适合校对还是成品，以及复杂总谱的边界在哪里。

## 相关条目

进一步对照：[[glossary:tablature]]、[[glossary:lead-sheet]]、[[instrument:classical-guitar]]。
:::

::: en
For a school band, a community choir or a guitar class, MuseScore is usually enough. It is enough when the template and the delivery format are settled first, not when the paper changes halfway through.

```image
{"src":"assets/images/prod-notation-musescore-en.svg","alt":"MuseScore 工作流的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for A MuseScore Workflow: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Who reads this score

A player reading at a stand, a class reading a projection and a guitarist reading tab need different staff sizes, paper and staves. For an amateur ensemble, page turns and rehearsal marks in the parts matter more than a condensed score. For your own edits, MusicXML and an editable source matter more than a PDF. Answer that question before choosing a template.

## Prerequisites and learning goals

Before starting, it is enough to recognise staff and tablature notation and know that a part comes from a score. You do not need advanced engraving first; knowing that paper and staff size affect reading is enough. By the end you should be able to do four things: choose a template and paper from the reader; set linked standard and tab staves for guitar; check tasks in the order of score, parts, layout and delivery; and state the limits of the free route on complex scores and finished audio. The template and paper choices here are starting points and examples for getting a sense of scale, not fixed practice. The executable steps, concrete case, troubleshooting and exercises below are the route to those goals.

## Templates and staves

Pick a template in New Score, then add instruments one by one; add missing sections by hand instead of duplicating staves to fake them. For guitar, put standard notation and tablature on linked staves so both follow the same notes. Use a lyric line for a choir, not text boxes placed syllable by syllable. Set A4 or Letter and the staff size in millimetres early; changing it later moves every line break.

Choosing the template first matters because it fixes paper, staff size and default style, and changing them later redoes every break. Missing sections should be added by hand; duplicating a staff looks quick but leaves the wrong instrument definition. Guitar staves must be linked or editing one misses the other. A choir uses a lyric line rather than text boxes because the lyric line follows the notes and a text box does not. The earlier the page is fixed, the less manual collision work follows.

## Entry and layout

Step-time entry suits music with a clear rhythm: choose the duration, then the pitch. Real-time entry suits improvised material, but quantisation turns a legato line into a grid. Drag dynamics, articulations and repeats from the palette onto notes; drop them on a bar and they will not follow the note. Set spacing and fonts in Style before breaking lines by hand, because manual breaks are lost at the next reflow.

The entry method depends on the material: step-time is safest for clear rhythm, real-time is faster for improvised material but quantisation turns legato into a grid. Dynamics, articulations and repeats must be dropped on notes, not bars, or they will not move with the note. Set spacing and fonts in Style before breaking lines by hand, because a style change triggers a reflow that wipes manual breaks. Fewer manual breaks make later edits cheaper.

## Executable steps

1. Decide who reads the score — player, projected class or your own edits — and set paper and staff size accordingly.
2. Pick a template in New Score and add instruments one by one, adding missing parts by hand rather than duplicating staves.
3. For guitar, add standard and tab staves and link them, confirming an edit reaches both.
4. For a choir, add a lyric line rather than placing text boxes syllable by syllable.
5. Choose the entry method by material: step-time for clear rhythm, real-time with careful quantisation for improvisation.
6. Drag dynamics, articulations and repeats onto notes rather than bars.
7. Set spacing and fonts in Style and page settings before considering manual line breaks.
8. Check page turns and rehearsal marks in each part, and deliver a PDF together with an editable source.

## Task table

| Task | Where | Common mistake |
|---|---|---|
| Create the score | New Score / template | A missing section changes layout when added later |
| Parts | Parts | Score edits made without checking part page turns |
| Guitar notation | Linked staves | Staves are not linked, so one edit misses the other |
| Layout | Style / page settings | Manual breaks first, paper change later, all redone |
| Delivery | Export | PDF only cannot be edited; MusicXML only loses layout |

Every error in the table comes from order or omission: a missing section is a wrong start, an unchecked part is an omission, unlinked staves are a wrong setting, breaks before paper is a wrong order, and one format only is a delivery error. Following the table catches errors before they grow.

## A concrete case

Use thesession-000000 for the first comparison: a single-line dance with clear key and repeats suits a short score for a class or community ensemble, so follow steps 1 to 8. The second pair is nottingham-000001, whose short dance melody needs few changes after import, ideal for checking template and parts. The third is mutopia-000005, whose Aguado study puts tab and staff side by side and most tests step 3; pdmx-000013, a simple Greensleeves arrangement with few parts, suits the full export and sharing pass. All are in this page's instance list and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Adding an instrument changes the whole layout | Template missing a section | Re-pick the template or complete the sections from the start |
| Editing one staff leaves the other unchanged | Standard and tab staves not linked | Link them and confirm both follow one edit |
| Dynamics do not follow the note | Dropped on a bar instead of a note | Move them onto the note and check the position |
| Manual breaks vanish after reflow | Breaks made before changing paper or style | Set Style first, then break lines |
| Part page turns read badly | Parts not checked after a score edit | Review each part's page turns and rehearsal marks |
| Recipient cannot keep editing | PDF delivered alone | Provide a PDF and MusicXML or an editable source |

## Limits of the free route

In a dense orchestral score, automatic spacing is less settled than in commercial software, and manual collision work grows with the number of staves. The built-in sounds are for proofing, not for a finished mix; real tone still means MIDI or MusicXML into a DAW. Sharing and downloading on MuseScore.com depend on an account and a subscription tier, and the licence of a public score is still yours to confirm. The free route saves licence cost, not proofreading time.

The limit is really about using the tool for suitable tasks: a score with few parts and clear structure is smooth in MuseScore, while a dense orchestral score needs more manual spacing. Built-in sounds are valuable for proofing, not for a finished result. Sharing and licensing belong to accounts and law, not engraving. The free route saves licence cost, and proofreading time stays the same.

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (nylon)","synth":"plucked","phrase":["E3","G3","B3","E4"],"label":"Two voices on a guitar staff","label_en":"Two voices on a guitar staff","hint":"Hear whether bass and melody stay apart, then picture them side by side in tab and staff notation","hint_en":"Hear whether bass and melody stay apart, then picture them side by side in tab and staff notation"}
```

## Exercises and acceptance criteria

Exercise one: choose a reader, paper and staff size for a short score and justify them. The acceptance criterion is explaining how the reader decides the template rather than following habit.

Exercise two: set linked standard and tab staves on mutopia-000005 and edit one to see the other change. The acceptance criterion is confirming both staves follow one edit and saying what happens without a link.

Exercise three: check a score's creation, parts, layout and delivery against the task table. The acceptance criterion is naming each step's most likely error and its troubleshooting action.

Exercise four: compare built-in playback with a DAW rendering. The acceptance criterion is saying whether built-in sounds suit proofing or a finished result and where the dense-score limit lies.

## Related entries

See also: [[glossary:tablature]], [[glossary:lead-sheet]], [[instrument:classical-guitar]].
:::

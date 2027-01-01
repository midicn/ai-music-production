---
id: notation-software-introduction
site: prod
cat: B6
title: 记谱软件导论
title_en: Introduction to Notation Software
summary: 记谱软件把音符、符号与版面存成可编辑结构，供人读也供机器读。
summary_en: Notation software stores pitches, symbols and page layout as an editable structure for players and machines alike.
level: standard
tags: [记谱, 制谱软件, 乐谱, 排版]
tags_en: [notation, scoring software, score, engraving]
alias: [记谱软件导论, 制谱软件, 打谱软件, notation software, scoring software]
links:
  - "[[glossary:score]]"
  - "[[glossary:midi-protocol]]"
  - "[[glossary:daw]]"
instances:
  - m21-000000 | 四声部众赞歌，每个声部在谱面上各有清楚的走向
  - atepp-001875 | 三声部创意曲，声部交叉与主题追逐在谱面上一眼可辨
  - oga-000052 | 游戏配乐的多层编制，适合观察总谱怎样压缩成若干谱表
  - mutopia-000439 | 人声与钢琴两个谱表，能看清歌词与钢琴伴奏怎样对齐
sources:
  - MusicXML 与 SMuFL 的谱面结构与符号定义（公开规范）。
  - 常见记谱软件的录入、回放与交换设置，参考公开文档。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
记谱软件不只是把音符画得好看，它把音高、时值、分句与版面存成可编辑结构，能打印、回放和交换。

## 要解决的事

手写谱改一个调号要重抄整页，DAW 的钢琴卷帘能听却给不了分句、指法与翻页。演奏者要读得顺，编曲者要改得动，这两件事只能由记谱软件承担。

## 读者前提与学习目标

开始前只要能认出五线谱上的音高与节奏，并知道 MIDI 可以记录音高与时值，就够用了。不需要先学编程或高级排版，知道谱面既要给人读也要给机器交换即可。读完应做到四件事：说出输入层、符号层与版面层各自做什么；解释文件为什么同时保存语义与坐标；判断一次交换该用 MusicXML 还是 MIDI；用回放与导出检查软件做了哪些量化。文中的层次与格式选择都是起点和示例，用来建立尺度感，不是固定做法。下面的可执行步骤、具体案例、失败排查与练习验收，是通向这些目标的具体路径。

## 它怎么运转

输入层接收 MIDI 键盘、电脑键盘或鼠标，记下音高与时值；符号层补连线、力度记号、装饰音与歌词；版面层决定系统和小节怎样落页。文件同时保存语义与坐标，导出时转成 MusicXML 或 MIDI。回放依据速度曲线与力度映射，和真人演奏仍有距离。

三层分工解释了为什么记谱软件既不同于手写，也不同于 DAW：输入层解决怎么把音记下来，符号层解决怎么把音乐的意思记下来，版面层解决怎么让人读得顺。文件同时保存语义与坐标，是为了兼顾交换与打印；这也解释了为什么导出的格式各有取舍。回放依据速度曲线与力度映射，只是近似，不能当成真人演奏。

## 做法与判断

先定编制、纸张与谱表大小，再录入音符，最后做分句和版面。判断标准是演奏者第一遍读谱能否找到拍点、气口与下一页。交换用 MusicXML，编曲或音频再导 MIDI。录入阶段不必追求完美排版，后续改谱会让间距反复变化。

先定结构再录入，是因为编制与纸张决定后面所有页面的布局。判断标准来自读者的第一遍体验：拍点、气口与下一页，任何一项找不到，谱就不好读。交换用 MusicXML 是因为它保住符号与版面，编曲或音频用 MIDI 是因为它保住事件与时间。录入阶段不追求完美排版，是因为后续改谱会不断改变间距，早做精细排版只会返工。

```image
{"src":"assets/images/prod-notation-software-introduction.svg","alt":"记谱软件导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Introduction to Notation Software: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先定编制、纸张与谱表大小，把页面骨架定下来。
2. 选择输入方式录入音符：MIDI 键盘、电脑键盘或鼠标，确认音高与时值正确。
3. 到符号层补连线、力度记号、装饰音与歌词，确认它们附着在正确的音符上。
4. 到版面层调系统断点、间距与翻页，以演奏者第一遍读得顺为准。
5. 用回放检查连奏是否被切断、重音是否落在拍点、长音有没有留够余量。
6. 导出 MIDI 再听一遍，确认软件做了哪些量化。
7. 交换谱面用 MusicXML，编曲或音频用 MIDI，按目的选择。
8. 交付前同时给 PDF 与可编辑源文件，让接收方有选择。

## 耳朵要抓的点

听回放的连奏有没有被切断，重音是否落在拍点上，长音有没有留够余量。把同一段导出 MIDI 再听，能听出软件做了哪些量化。

连奏被切断，说明连线没有转成音尾重叠或控制器信息；重音不落拍，可能是力度映射把重音移了位；长音余量不足，说明释放或时值被截短。导出 MIDI 再听，是为了把软件的量化听出来：机器把音符贴到网格上，与原演奏的细微偏差会丢失。这些听感比参数面板更直接，因为它们就是读者与听众最终会遇到的结果。

## 具体案例

拿 m21-000000 做第一组对照：四声部众赞歌的每个声部在谱面上各有清楚的走向，适合照可执行步骤从第 1 步做到第 8 步。第二组用 atepp-001875，三声部创意曲的声部交叉与主题追逐在谱面上一眼可辨，适合检查符号层是否把分句写清楚。第三组用 oga-000052，游戏配乐的多层编制适合观察总谱怎样压缩成若干谱表；mutopia-000439 的人声与钢琴两个谱表，能看清歌词与伴奏怎样对齐。这些都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 回放把连线切断了 | 符号层没有转成音尾重叠或控制器 | 补上音尾重叠或控制器，再听一遍 |
| 重音不在拍点上 | 力度映射被重算 | 回到符号层检查重音记号，再核对回放 |
| 长音收得太早 | 时值或释放被截短 | 检查音符时值与释放设置，留够余量 |
| 导出 MIDI 后听起来被贴平 | 软件做了量化 | 降低量化强度，或与原始回放比较 |
| 读谱时找不到下一页 | 翻页安排不合理 | 调整系统断点与翻页，以第一遍读得顺为准 |
| 对方无法继续编辑 | 只交了 PDF | 同时给出 PDF 与 MusicXML 或可编辑源文件 |

## 容易弄错的

记谱软件不等于 DAW，它不擅长多轨混音；导出的 MIDI 也不等于乐谱，分句与力度记号多半留不住。页面好看不代表读得顺，谱表太密或翻页太急都会让排练停下来。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"四个音同时进入，像谱面上的四个声部","label_en":"Four notes entering together, four voices on a score","hint":"听这四个音是否整齐，再想象它们在谱上分行写成四个声部","hint_en":"Hear whether the four notes align, then picture them written as four separate voices"}
```

## 练习与验收标准

练习一：在 m21-000000 上按输入层、符号层、版面层各做一遍，写出每层处理了什么。验收标准是能说明文件为什么同时保存语义与坐标。

练习二：把同一段分别导出 MusicXML 与 MIDI，比较保留了什么。验收标准是能说出交换谱面与编曲各该用哪种格式，以及 MIDI 留不住哪些记号。

练习三：在 atepp-001875 上检查回放与导出后的连奏。验收标准是能听出软件做了哪些量化，并指出连线丢失的具体表现。

练习四：为一份谱安排翻页与谱表大小。验收标准是能以演奏者第一遍读谱能否找到拍点、气口与下一页作为判断依据。

## 相关条目

进一步对照：[[glossary:score]]、[[glossary:midi-protocol]]、[[glossary:daw]]。
:::

::: en
Notation software does more than draw tidy notes. It stores pitch, duration, phrasing and page layout as an editable structure that can be printed, played back and exchanged.

```image
{"src":"assets/images/prod-notation-software-introduction-en.svg","alt":"记谱软件导论的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Introduction to Notation Software: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem to solve

Changing a key signature by hand means recopying a page, while a DAW piano roll can play but cannot show phrasing, fingering or page turns. Players need a score that reads smoothly; arrangers need a file that stays editable.

## Prerequisites and learning goals

Before starting, it is enough to recognise pitch and rhythm on a staff and know that MIDI stores pitch and duration. You do not need programming or advanced engraving first; knowing that a score is both read by people and exchanged between machines is enough. By the end you should be able to do four things: say what the input, symbol and layout layers each do; explain why the file stores both meaning and coordinates; choose MusicXML or MIDI for an exchange; and hear what quantisation the software applied. The layers and format choices here are starting points and examples for getting a sense of scale, not fixed practice. The executable steps, concrete case, troubleshooting and exercises below are the route to those goals.

## How it runs

An input layer takes notes from a MIDI keyboard, the computer keyboard or the mouse. A symbol layer adds slurs, dynamics, ornaments and lyrics. A layout layer places systems and bars on the page. The file keeps meaning and coordinates together, then exports MusicXML or MIDI. Playback follows a tempo curve and a velocity map, short of a human performance.

The three layers explain why notation software differs from both handwriting and a DAW: input records the notes, symbols record the meaning, and layout makes it readable. Keeping meaning and coordinates together serves both exchange and print, and also explains why export formats involve trade-offs. Playback follows a tempo curve and velocity map and is only an approximation, not a human performance.

## Practice and judgement

Set the ensemble, paper size and staff size first, enter notes, then shape phrasing and layout. The test is whether a player finds the beat, the breath and the next page at sight. Use MusicXML for notation and MIDI for arranging. Do not chase perfect spacing early; later edits move everything.

Setting structure before entry matters because ensemble and paper decide the layout of every later page. The test comes from the reader's first pass: beat, breath and next page, and any missing item makes the score hard to read. MusicXML preserves symbols and layout, while MIDI preserves events and time. Perfect spacing early is wasted because later edits keep moving spacing; fine layout belongs at the end.

## Executable steps

1. Set the ensemble, paper size and staff size to fix the page skeleton.
2. Enter notes with a MIDI keyboard, computer keyboard or mouse, confirming pitch and duration.
3. In the symbol layer, add slurs, dynamics, ornaments and lyrics, confirming they attach to the right notes.
4. In the layout layer, adjust system breaks, spacing and page turns so a player reads smoothly at sight.
5. Use playback to check whether slurs are cut, accents land on the beat and long notes keep enough tail.
6. Export as MIDI and listen again for the quantisation the software applied.
7. Exchange notation with MusicXML and use MIDI for arranging or audio, choosing by purpose.
8. Deliver a PDF together with an editable source so the recipient has a choice.

## What the ear catches

Hear whether playback cuts slurs, whether accents land on the beat and whether long notes keep enough tail. Export it as MIDI and listen for the quantisation applied.

A cut slur means it was never turned into overlapping tails or controllers. An accent off the beat may come from a velocity map that moved it. An insufficient tail means duration or release was shortened. Exporting as MIDI reveals quantisation: the machine snapped notes to a grid, losing the small deviations of the original. These impressions are more direct than a parameter panel because they are what readers and listeners will actually meet.

## A concrete case

Use m21-000000 for the first comparison: a four-part hymn has a clear line in each voice, so follow steps 1 to 8. The second pair is atepp-001875, whose three-part invention makes crossings and thematic chase obvious on the page, ideal for checking whether the symbol layer wrote phrasing clearly. The third is oga-000052, whose multi-layer game score shows how a full score compresses into a few staves; mutopia-000439 puts voice and piano on two staves and shows how lyrics align with accompaniment. All are in this page's instance list and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Playback cuts a slur | Symbol layer never made overlapping tails or controllers | Add overlap or controllers and listen again |
| An accent is off the beat | Velocity map recalculated | Check the accent mark in the symbol layer and compare playback |
| A long note ends too early | Duration or release shortened | Check note values and release, leaving enough tail |
| MIDI export sounds snapped flat | Software quantised | Lower quantise strength or compare with original playback |
| A page turn cannot be found while reading | Poor page-turn planning | Adjust system breaks and turns for a smooth first read |
| Recipient cannot keep editing | PDF delivered alone | Provide a PDF and MusicXML or an editable source |

## Easy to get wrong

Notation software is not a DAW and does not mix many tracks. Exported MIDI is not the score; phrasing and dynamic marks rarely survive. A handsome page is not always readable; tight spacing and rushed page turns stop rehearsals.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5"], "label": "Four notes entering together, four voices on a score", "label_en": "Four notes entering together, four voices on a score", "hint": "听这四个音是否整齐，再想象它们在谱上分行写成四个声部", "hint_en": "Hear whether the four notes align, then picture them written as four separate voices"}
```

## Exercises and acceptance criteria

Exercise one: take m21-000000 through the input, symbol and layout layers and write what each handled. The acceptance criterion is explaining why the file stores both meaning and coordinates.

Exercise two: export the same passage as MusicXML and as MIDI and compare what survived. The acceptance criterion is saying which format suits notation and which suits arranging, and which markings MIDI cannot retain.

Exercise three: check playback and export legato on atepp-001875. The acceptance criterion is hearing the quantisation the software applied and naming the concrete sign of a lost slur.

Exercise four: plan page turns and staff size for a score. The acceptance criterion is using the reader's first-pass ability to find beat, breath and next page as the test.

## Related entries

See also: [[glossary:score]], [[glossary:midi-protocol]], [[glossary:daw]].
:::

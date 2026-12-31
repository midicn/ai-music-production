---
id: dorico
site: prod
cat: C
order: 41
title: Dorico（记谱与排版）
title_en: Dorico
summary: 把音符、分句与版面做成可交付的总谱与分谱，面向出版与配乐。
summary_en: A notation program built for score and part production, from chamber music to orchestral and film sessions.
level: core
tags: [记谱, 制谱, 排版, 分谱]
tags_en: [notation, engraving, parts, orchestral]
alias: [Dorico, 多里科, Dorico Pro, Steinberg 制谱, Dorico 记谱]
links:
  - "[[glossary:score]]"
  - "[[glossary:full-score]]"
  - "[[glossary:clef]]"
instances:
  - musicnet-000067 | 弦乐四重奏乐章，四个声部同页，是总谱与分谱交付的参照
  - mutopia-000498 | 交响曲慢乐章，系统多、声部密，可对照自动分谱后的版面，是该工具常见产出的参照
  - openscore-000008 | 人声与钢琴两个谱表，歌词与伴奏的对齐最考验间距，是该工具常见产出的参照
  - m21-000001 | 四声部众赞歌，声部走向与符干方向一眼可辨，是该工具常见产出的参照
sources:
  - Dorico 的 Flow、Condensing 与 Engrave 模式，对照Steinberg 公开文档整理。
  - 总谱与分谱的版面规则（制谱与出版资料）。
tool_kind: notation
tool_vendor: Steinberg
tool_form: 桌面应用
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [制谱, 排版, 管弦乐, 影视配乐]
tool_verified: 2026-10-30
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
Dorico 的目标不是把音符画上去，而是让一份总谱在改过十次之后仍然能直接印。它把演奏者、编制与版面当成结构的一部分。

## 能替你做完什么

把一首弦乐四重奏从空白工程做到可打印的总谱与四份分谱。把管弦乐总谱按编制压成双行谱表，需要时再展开。在一个工程里放下多乐章或整套配乐，每段有自己的速度、调号与排练号。为画面写谱，并把速度映射对齐到帧。给学校或教堂做四声部赞美诗，歌词逐字落位。

## 它怎么工作

工程按 Flow 分段，每段带自己的速度、调号与谱表模板。Write 模式负责音符、歌词与和弦符号；Engrave 模式负责间距、连线、分页与手动避让；Condensing 把同族乐器合成一行，分谱由总谱派生，改总谱时分谱同步更新。版面用 frame chain 串起页面，回放走内置音源或 VST3，导出 PDF、MusicXML 与音频。

## 哪里会坑你

- 模式划分与术语自成一套，前两周会比在 Sibelius 里慢；键盘输入习惯建立后才反过来快。
- 回放是校对工具，不是混音环境；音色层与效果远不如 DAW，成品音频仍要回去做。
- Condensing 依赖正确的编制与声部编号，编制写错时合并会错行，返工比重排更久。
- 从别处导入的复杂谱面，MusicXML 带得走音符与多数记号，带不走手动调过的版面。
- 没有 Linux 版，激活走 Steinberg 账号，首次需要联网。

## 换成什么

院校或出版社已有 Sibelius 流程时，换 Dorico 的收益主要在自动分谱与弹性间距，不在功能有无。预算为零时先用 MuseScore 把编制与段落跑通，再决定是否换。需要完全用文本控制版面，LilyPond 仍是另一条路。

## 先学三件事

先学三件事：Flow 与编制模板、Write 模式的键盘输入、Engrave 模式的间距与分页。再读这里的打谱与排版规范、记谱软件导论、配乐交付与分轨，用一首四声部众赞歌走完总谱到分谱。

## 读者前提与学习目标

读前你需要能读一份总谱，知道谱表、谱号与分谱各是什么，也要明白改总谱时分谱同步更新为什么重要。如果还不熟悉制谱术语，先读「总谱」与「谱号」。学完这篇，你应该能回答：什么工作非用制谱软件不可；键盘输入为什么比鼠标点写更快；以及怎么用一个四声部众赞歌验证总谱到分谱的整条链路。文中提到的做法都是起点或示例，不是唯一流程。

```image
{"src":"assets/images/prod-dorico.svg","alt":"Dorico（记谱与排版）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Dorico: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 新建工程时先把编制模板设好：乐器、声部编号与谱表数量，这一步错了后面 condensing 会串行。
2. 用 Flow 分段，每段单独设速度、调号与排练号，避免用临时记号硬凑。
3. 在 Write 模式用键盘输入音符、歌词与和弦符号，起点是双手不离键盘。
4. 到 Engrave 模式处理间距、连线、分页与手动避让，一次只改一处再回调。
5. 检查 Condensing：同族乐器是否正确合并到一行，分谱是否随总谱更新。
6. 导出 PDF、MusicXML 与音频各一份，在另一台机器上打开 PDF 核对字体与分页。
7. 音频若要做成成品，回 DAW 重新混音，不要把回放当成品。

## 具体案例

用库里的 musicnet-000067（弦乐四重奏乐章）做总谱到分谱的主线：四个声部同页，分谱要能单独打印，改一个声部的音高后确认分谱同步。用 m21-000001（四声部众赞歌）练键盘输入与符干方向：声部走向清楚，一眼能看出对错的排版。用 openscore-000008（人声与钢琴）检验歌词与伴奏的间距：歌词逐字落位最考验 Engrave 模式的手动微调。三首都在实例的清单里，可对照复核。

## 怎么听出来：参数与听感的对应

这里的听指的是回放校对，判断谱面是否写对：

| 操作 | 听感与读谱变化 | 验证办法 |
|---|---|---|
| 编制设对 | 回放的乐器与总谱一致 | 对照分谱听声部数 |
| Condensing 合并 | 双行谱表读起来更省地方 | 展开后确认没有串行 |
| 加连线与分句 | 乐句在回放里更连贯 | 与无连线的版本对比 |
| 速度映射对齐 | 画面切点与重音一致 | 在配乐 Flow 里逐帧核对 |
| 导出音频 | 只能校对音高 | 成品仍要回 DAW |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 分谱与总谱不一致 | 编制或声部编号写错 | 回模板重设，再重新派生分谱 |
| 合并后串行 | Condensing 依赖编制 | 关闭合并，先修编制 |
| 导入后版面全乱 | MusicXML 不带手动版面 | 接受重排，别逐项还原 |
| 回放听着不像成品 | 内置音源不是混音环境 | 回 DAW 做声音 |
| 首次激活失败 | 账号或联网检查 | 按官方流程登录并联网 |

## 练习与验收标准

练习一：用 m21-000001 从空白做到四份分谱。验收：改一个音高后四份分谱同步更新。练习二：用 musicnet-000067 做一次 Condensing 与展开。验收：展开后四件乐器各自回到正确谱表。练习三：用 openscore-000008 对齐歌词。验收：打印的 PDF 上歌词与音符一一对应，没有挤在一起。三项通过，才算能用这套流程交付。


## 四问自检：是什么、为什么、怎么听出来、哪里容易错

收尾时用四句话自检。是什么——这页解决的是哪一类具体工作，而不是一张功能清单；为什么——判据来自工作流、参数与听感的对应，不是名字或价格；怎么听出来——用实例里的真实曲目做等响 A/B，先对齐响度再判断；哪里容易错——版本、授权、交接与主观响度差是最常见的翻车点。四句都写得出来，才算把判据学会。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G3","D4","A4","E5"],"label":"一条要被读成乐句的旋律","label_en":"One line that must read as a phrase","hint":"听四个音之间的连接，再想它在谱上要写成怎样的连线与分句","hint_en":"Hear how the four notes connect, then picture the slurs and phrasing on the page"}
```

## 相关条目

进一步对照：[[glossary:score]]、[[glossary:full-score]]、[[glossary:clef]]。
:::

::: en
Dorico is built so that a score is still printable after the tenth revision. Performers, ensemble and layout are part of the structure, not decoration applied at the end.

## What it finishes for you

Take a string quartet from an empty project to a printable score and four parts. Condense a full orchestral score onto two staves and expand it again. Keep several movements or a whole cue set in one project, each with its own tempo, key and rehearsal marks. Write to picture with a tempo map that lands on frames. Set a four-part hymn with lyrics under every syllable. Export the score as PDF, MusicXML and audio for players, copyists or a DAW.

## How it works

A project is split into flows, each with its own tempo, key and staff template. Write mode handles notes, lyrics and chord symbols. Engrave mode handles spacing, slurs, page breaks and manual collisions. Condensing merges instruments of one family onto a single staff; parts are derived from the score and follow later edits. Frame chains place music on the page. Playback uses the bundled sounds or VST3 instruments; export goes to PDF, MusicXML and audio.

## Where it bites

- The mode split and vocabulary are their own language; the first two weeks are slower than Sibelius, and only keyboard entry makes it faster later.
- Playback is a proofing tool. It is not a mixing environment, and finished audio still belongs in a DAW.
- Condensing depends on correct ensemble setup and voice numbering; a wrong setup merges the wrong lines and costs more time than redoing the layout.
- MusicXML from another program carries notes and most markings, but not hand-adjusted layout.
- There is no Linux version, and activation runs through a Steinberg account with an online first check.

## What to swap in

If an institution or publisher already runs Sibelius, the gain from Dorico is automatic part generation and elastic spacing rather than features that do not exist elsewhere. With no budget, MuseScore is enough to settle the ensemble and the sections before switching. When every spacing decision must be scripted, LilyPond remains the other route. Pair it with a DAW: the score is finished here, the sounds and mix are finished there.

## First three things

Flows and ensemble templates, keyboard note entry in Write mode, and spacing and page turns in Engrave mode. Then read Engraving and Layout Rules, Introduction to Notation Software, and Score Delivery and Stems, and take one four-part chorale from score to parts.

## Reader prerequisites and learning goals

Before reading, you should be able to read a score and know what staves, clefs and parts are, and why parts following the score matters. If the vocabulary is new, read the full score and clef pages first. By the end you should be able to answer: which work genuinely needs notation software; why keyboard entry beats mouse entry; and how a four-part chorale verifies the whole score-to-parts chain. The methods below are starting points or examples, not the only way.

## Executable steps

1. Set the ensemble template first in a new project: instruments, voice numbers and staff count; a mistake here makes condensing cross lines later.
2. Divide the work into flows, each with its own tempo, key and rehearsal marks, instead of forcing everything with accidentals.
3. Enter notes, lyrics and chord symbols by keyboard in Write mode, keeping hands on the keys as a starting habit.
4. Handle spacing, slurs, page breaks and manual collisions in Engrave mode, changing one thing at a time before adjusting back.
5. Check condensing: are instruments of one family merged onto one staff, and do parts follow score edits?
6. Export PDF, MusicXML and audio; open the PDF on another machine to check fonts and page breaks.
7. If the audio is a deliverable, remix it in a DAW; playback is not a finished mix.

## Concrete cases

Use musicnet-000067 (a string quartet movement) as the main score-to-parts line: four voices on one page, parts printable separately, and changing one voice's pitch should update the part. Use m21-000001 (a four-part chorale) to practise keyboard entry and stem direction: the voice leading is clear, so bad layout is obvious. Use openscore-000008 (voice and piano) to check spacing between lyrics and accompaniment: note-by-note lyric placement is the hardest manual adjustment in Engrave mode. All three are in the instance list and can be checked against it.

```image
{"src":"assets/images/prod-dorico-en.svg","alt":"Dorico（记谱与排版）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Dorico: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

Here "hearing" means proofing by playback, to judge whether the notation is right:

| Operation | What changes | How to verify |
|---|---|---|
| Correct ensemble | Playback matches the score | Count voices against the part |
| Condensing merge | Two-line staves save space | Expand and confirm no crossed lines |
| Added slurs and phrasing | The line plays more connected | Compare with an unslurred version |
| Tempo map aligned | Cuts and accents land together | Check frame by frame in a scoring flow |
| Exported audio | Useful for pitch proofing only | The finished mix still belongs in a DAW |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Part disagrees with score | Ensemble or voice numbering wrong | Reset the template, then re-derive parts |
| Merged lines cross | Condensing relies on ensemble setup | Turn condensing off and fix the setup |
| Imported layout collapses | MusicXML does not carry manual layout | Accept the reflow instead of restoring each item |
| Playback does not sound finished | Bundled sounds are not a mixing environment | Do the sound in a DAW |
| First activation fails | Account or online check | Sign in and connect following the official flow |

## Exercises and acceptance criteria

Exercise one: take m21-000001 from empty project to four parts. Pass when editing one pitch updates all four parts. Exercise two: condense and expand musicnet-000067. Pass when each of the four instruments returns to the right staff. Exercise three: align lyrics on openscore-000008. Pass when the printed PDF shows each lyric under its note with no collisions. All three mean the workflow is delivery-ready.


## Self-check: what it is, why it works, how to hear it, where it goes wrong

Close with four sentences. What it is: the specific job this page helps with, not a feature list. Why it works: the criteria come from workflow, parameters and what you hear, not from names or prices. How to hear it: use the real tracks in the instance list for level-matched A/B. Where it goes wrong: versions, licensing, handoff and unequal loudness are the common failures. If all four can be written in your own words, the criteria are learned.

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G3","D4","A4","E5"],"label":"One line that must read as a phrase","label_en":"One line that must read as a phrase","hint":"Hear how the four notes connect, then picture the slurs and phrasing on the page","hint_en":"Hear how the four notes connect, then picture the slurs and phrasing on the page"}
```

## Related entries

See also: [[glossary:score]], [[glossary:full-score]], [[glossary:clef]].
:::

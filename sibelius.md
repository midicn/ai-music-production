---
id: sibelius
site: prod
cat: C
order: 42
title: Sibelius（记谱与院校生态）
title_en: Sibelius
summary: 老牌制谱软件，强在院校教学、分谱与既有出版流程的衔接。
summary_en: A long-established notation program whose strength is teaching workflows, parts and the publishing chain around it.
level: standard
tags: [记谱, 制谱, 分谱, 教学]
tags_en: [notation, engraving, parts, education]
alias: [Sibelius, 西贝柳斯制谱, Avid Sibelius, Sibelius Ultimate]
links:
  - "[[glossary:score]]"
  - "[[glossary:full-score]]"
  - "[[instrument:voice]]"
instances:
  - musicnet-000248 | 木管五重奏乐章，五份分谱的声部独立，是院校合奏交付的参照
  - pdmx-000600 | 进行曲短小、反复多，适合学校乐队的排练谱，是院校排练交付的参照
  - cyberhymnal-000005 | 四声部赞美诗加管风琴，歌词与和声都规矩，是教学用谱的参照
  - pdmx-000007 | 交响曲的钢琴缩编，是教材与排练用缩编谱的参照
sources:
  - Sibelius 的 Dynamic Parts、Magnetic Layout 与 Review 模式；Avid 公开文档是主要依据。
  - 分谱与教学用谱的版面惯例——依据来自制谱与音乐教育资料。
tool_kind: notation
tool_vendor: Avid
tool_form: 桌面应用
tool_platforms: [macOS, Windows]
tool_price: 订阅
tool_jobs: [制谱, 分谱, 教学, 管弦乐]
tool_verified: 2026-10-30
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
Sibelius 的价值不只在软件本身，还在它周围那一整套流程：院校的课程、出版社的模板、抄谱员的习惯与指挥手里的分谱。选它，多半是为了接上这套流程。

## 适用工作

为管乐团写总谱并抽出分谱，排练前改一次调号也不用重排整份。给合唱队做带钢琴伴奏的谱，歌词、呼吸记号与钢琴缩编在同一份文件里。把配乐总谱交给抄谱员，保留批注与修改记录。让指挥在平板上看动态分谱。为教材做带指法、弓法与歌词的练习谱，并按班级复制。

## 原理

单窗口工作，Keypad 用小键盘选时值与临时记号，输入以键盘为主。Magnetic Layout 在排版时自动避让谱号、临时记号与连线。Dynamic Parts 让每份分谱独立成页，并随总谱改动同步。Review 模式加批注，云共享把分谱发给演奏者。回放走内置音源或 NotePerformer，导出 PDF、MusicXML、音频与图形。

## 边界

- 订阅制，停止续费就无法启动，旧工程也打不开。
- Magnetic Layout 解决常见碰撞，不替代排版判断，密集谱面仍要逐页看。
- 大型总谱在旧机器上滚动与重排会卡，分谱多时更明显。
- MusicXML 往返会丢手动版面与部分记号，跨软件交接要留出返工时间。
- 云共享依赖网络与 Avid 账号；教育授权绑定机构，离校后要重新授权。
- 回放音色偏旧，试听效果不代表最终音频。

## 替代

Dorico 在自动分谱与弹性间距上更强，新项目值得比较；MuseScore 免费且能跑 Linux，适合预算为零的班级；LilyPond 适合模板化批量出谱。与 Pro Tools 的配合是老流程：Sibelius 出谱，Pro Tools 录音与混音。配器阶段可以在 DAW 里试听，定稿再回 Sibelius 排版。

## 上手

先学 Keypad 输入、Dynamic Parts、Magnetic Layout 的开关。读这里的打谱与排版规范、记谱软件导论、乐谱交换格式，用一首赞美诗走完总谱到分谱。

## 读者前提与学习目标

读前你需要知道总谱与分谱的区别，也知道 MusicXML 在换软件时承担什么角色；如果还没用过制谱软件，先看这里的记谱软件导论。学完这篇，你应该能回答：什么场景值得为 Sibelius 的院校与出版流程付订阅费；Dorico 与 MuseScore 分别在什么条件下更合适；以及怎么用一首赞美诗验证分谱是否随总谱同步。文中数值都是起点或示例，不代表固定设置。

```image
{"src":"assets/images/prod-sibelius.svg","alt":"Sibelius（记谱与院校生态）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sibelius: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认订阅或教育授权能覆盖你要用的机器，再决定离线工作时怎么归档。
2. 从一份带歌词的赞美诗模板起步，用 Keypad 输入时值与临时记号，别急着做复杂编制。
3. 排完一页后检查 Magnetic Layout 的避让结果，密集处仍要逐页看一遍。
4. 用 Dynamic Parts 抽出每个声部，改动总谱后重新生成一次，确认分谱跟着变。
5. 在 Review 模式里留下批注，把修改记录一起交给抄谱员或同事。
6. 导出 PDF 与 MusicXML 各一份，再把 MusicXML 导回来看丢了哪些手动版面。
7. 最后用平板打开一份分谱，确认翻页与字号在实际使用场景里可读。

## 具体案例

用 cyberhymnal-000005（四声部赞美诗加管风琴）走第一步：歌词、和声与管风琴伴奏都在同一份文件里，最适合检查四个声部各自的谱表是否对齐。用 musicnet-000248（木管五重奏乐章）试 Dynamic Parts：五份分谱的声部独立，抽谱后改一次总谱，看五份是否同步。用 pdmx-000600（进行曲短小、反复多）做学校乐队排练谱，检验多次反复后的页码与段落标记。用 pdmx-000007（交响曲钢琴缩编）判断密集谱面的排版边界：缩编把多个声部压在两行上，Magnetic Layout 解决不了所有碰撞。这四条曲目都在实例清单里，可逐条回放与复核。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 回放切到 NotePerformer | 长音与声部进入更接近真人 | 与内置音源等响 A/B |
| 分谱独立成页 | 演奏者翻页更顺 | 打印一份分谱看 |
| 关掉 Magnetic Layout | 密集小节暴露碰撞 | 放大该页逐处看 |
| 改一次调号再抽谱 | 分谱随之更新 | 对比改动前后的分谱 |
| MusicXML 往返 | 手动版面可能丢失 | 重新导入后逐页对照 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 停止续费后旧工程打不开 | 订阅授权失效 | 提前归档 PDF 与 MusicXML |
| 分谱没有跟着总谱改 | Dynamic Parts 未刷新 | 重新生成分谱再核对 |
| 导出的谱面缺了记号 | MusicXML 往返有损 | 留出返工时间，用 PDF 交付定稿 |
| 密集页面仍有碰撞 | 自动避让有边界 | 手动微调该页 |
| 老机器上滚动卡顿 | 大型总谱与多分谱 | 分批处理，关闭不必要的显示 |
| 离校后无法启动 | 教育授权绑定机构 | 离校前确认个人授权路径 |

## 练习与验收标准

练习一：在 cyberhymnal-000005 上用 Keypad 输入一个四声部段落，验收：歌词与四个声部在总谱与分谱里都对齐。练习二：在 musicnet-000248 上改一次调号后重抽五份分谱，验收：五份分谱都反映改动且页码连续。练习三：在 pdmx-000007 上完成一次 MusicXML 往返，验收：能列出丢失的手动版面项并在 PDF 定稿里保留。三项通过，才算接上这套制谱流程。

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"vocal","phrase":["C4","E4","G4","C5"],"label":"四个声部同唱一个和弦","label_en":"Four voices on one chord","hint":"听四个音是否齐，再想它们在分谱上要各自成页","hint_en":"Hear whether the four notes align, then picture each voice on its own part"}
```

## 相关条目

进一步对照：[[glossary:score]]、[[glossary:full-score]]、[[instrument:voice]]。
:::

::: en
Sibelius matters less as a program than as a chain: courses, publisher templates, copyist habits and the parts in a conductor's hands. Most people choose it to join that chain.

## Jobs it covers

Write a wind band score and extract the parts, then change a key signature before rehearsal without redoing the layout. Set a choral piece with piano accompaniment, lyrics and breath marks in one file. Hand a score to a copyist and keep comments and revisions attached. Let a conductor read dynamic parts on a tablet. Build teaching scores with fingering, bowing and lyrics, and duplicate them for a class.

## How it works

Work happens in one window. The Keypad selects durations and accidentals, and entry is keyboard-first. Magnetic Layout moves clefs, accidentals and slurs out of each other's way during layout. Dynamic Parts give each part its own pages and keep them in step with the score. Review mode adds comments, and cloud sharing sends parts to players. Playback uses the built-in sounds or NotePerformer; export goes to PDF, MusicXML, audio and graphics.

## Limits

- It is subscription software. Stop paying and it will not start, so old projects stop opening too.
- Magnetic Layout prevents common collisions; it does not make layout decisions, and dense pages still need a human pass.
- Large scores scroll and reflow slowly on older machines, especially with many parts.
- MusicXML round trips lose manual layout and some markings; cross-program handoff needs slack in the schedule.
- Cloud sharing depends on the network and an Avid account; education licences are tied to an institution and must be replaced after leaving.
- Playback sounds are dated, and what you hear is not the finished audio.

## Alternatives

Dorico is stronger on automatic part generation and elastic spacing, and new projects deserve a comparison. MuseScore is free and runs on Linux, which suits a class with no budget. LilyPond handles templated batch output. The pairing with Pro Tools is an old workflow: Sibelius makes the score, Pro Tools records and mixes. Sketch in a DAW if you like, then return to Sibelius to engrave.

## First three things

Keypad entry, Dynamic Parts, and when to switch Magnetic Layout off. Then read Engraving and Layout Rules, Introduction to Notation Software, and Score Exchange Formats, and take one hymn from score to parts.

## Reader prerequisites and learning goals

Before reading, you should know the difference between a full score and parts, and what MusicXML does when you move between programs. If you have not used notation software, start with the introduction to notation software on this site. By the end you should be able to answer: which situations justify paying for Sibelius's teaching and publishing chain; when Dorico or MuseScore fits better; and how to verify with one hymn that parts follow the score. All values here are starting points or examples, not fixed settings.

## Executable steps

1. Confirm that a subscription or education licence covers the machines you use, and decide how to archive work for offline use.
2. Start from a hymn template with lyrics; enter durations and accidentals with the Keypad before attempting complex scoring.
3. After one page, check what Magnetic Layout avoided, then look at dense pages by eye.
4. Extract every voice with Dynamic Parts; after a score edit, regenerate once and confirm the parts follow.
5. Leave comments in Review mode so revisions travel with the score to a copyist or colleague.
6. Export both PDF and MusicXML, then import the MusicXML back to see which manual layout was lost.
7. Open a part on a tablet and check that page turns and font size work in the real playing situation.

## Concrete cases

Start with cyberhymnal-000005 (a four-part hymn with organ): lyrics, harmony and accompaniment sit in one file, so it is the cleanest way to check that all four staves line up. Use musicnet-000248 (a wind quintet movement) for Dynamic Parts: five independent parts, so change the score once and see whether all five follow. Use pdmx-000600 (a short march with many repeats) for a school band rehearsal part, checking page numbers and repeat marks after several repeats. Use pdmx-000007 (a piano reduction of a symphony) to find the limit of automatic layout: a reduction squeezes several voices onto two staves, and Magnetic Layout cannot fix every collision. All four tracks are in the instance list and can be replayed.

```image
{"src":"assets/images/prod-sibelius-en.svg","alt":"Sibelius（记谱与院校生态）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sibelius: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| Playback via NotePerformer | Long notes and entries sound more human | A/B against built-in sounds at matched level |
| Parts on their own pages | Easier page turns for players | Print one part and look |
| Magnetic Layout switched off | Collisions show up in dense bars | Zoom in and inspect that page |
| Change a key signature, then re-extract | Parts follow the score | Compare parts before and after |
| MusicXML round trip | Manual layout may be lost | Re-import and compare page by page |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Old projects will not open after the subscription ends | Licence expired | Archive PDF and MusicXML in advance |
| Parts did not follow a score edit | Dynamic Parts not refreshed | Regenerate the parts and check again |
| Exported score is missing markings | Lossy MusicXML round trip | Allow rework time; deliver the final in PDF |
| Collisions remain on a dense page | Automatic avoidance has limits | Adjust that page by hand |
| Scrolling stutters on an old machine | Large score with many parts | Work in batches, disable unneeded display |
| Cannot start after leaving school | Education licence tied to an institution | Confirm a personal licence path before leaving |

## Exercises and acceptance criteria

Exercise one: enter a four-part passage with the Keypad on cyberhymnal-000005. Pass when lyrics and all four voices line up in both score and parts. Exercise two: change a key signature on musicnet-000248 and re-extract five parts. Pass when all five reflect the change and page numbers stay continuous. Exercise three: complete a MusicXML round trip on pdmx-000007. Pass when you can list the manual layout items lost and keep them in the PDF final. All three mean the engraving chain is connected.

```audiolab
{"type":"instrument","gm":"Choir Aahs","synth":"vocal","phrase":["C4","E4","G4","C5"],"label":"Four voices on one chord","label_en":"Four voices on one chord","hint":"Hear whether the four notes align, then picture each voice on its own part","hint_en":"Hear whether the four notes align, then picture each voice on its own part"}
```

## Related entries

See also: [[glossary:score]], [[glossary:full-score]], [[instrument:voice]].
:::

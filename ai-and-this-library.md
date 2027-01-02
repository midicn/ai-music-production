---
id: ai-and-this-library
site: prod
cat: B7
title: AI 与本库
title_en: AI and This Library
summary: 本库文字采用 CC BY 4.0，曲目另有许可，训练用途不能一概而论。
summary_en: This library's text is CC BY 4.0, tracks carry their own licences, and training use cannot be treated as one case.
level: standard
tags: [AI, 许可, 训练数据, midicn]
tags_en: [AI, licensing, training data, this site]
alias: [AI 与本库, midicn 与 AI, 训练条款, AI and this library, LLM terms]
links:
  - "[[glossary:creative-commons]]"
  - "[[glossary:midi-protocol]]"
  - "[[glossary:music-copyright]]"
instances:
  - thesession-000001 | 社区曲库来源的曲调，条目元数据保留了它的许可字段
  - m21-000000 | 巴赫众赞歌属公有领域，文字与曲目的许可要分开看
  - atepp-001875 | 演奏录音采用开放许可，但许可条件与 midicn 文字不同
  - oga-000033 | 游戏配乐采用 CC0，是曲目中限制最少的一类
sources:
  - 文字许可与曲目来源条款（站内公开说明）。
  - 知识共享许可 4.0 与 robots 排除惯例，参考官方文本。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
midicn 的文字与曲目不是一份许可。文字用 CC BY 4.0，曲目逐首保留上游条款，训练用途要分开判断。

## 要解决的事

读者常把“站上能看到”当成“可以随便用”。实际上，文字、曲目数据与录音是三类对象，许可各不相同。

## 原理与流程

文字采用 CC BY 4.0，允许复制、改写与商用，条件是署名并给出 midicn 的链接；该许可不限制用途，也未另设禁止训练的条款。曲目不由 midicn 授权，每首的许可记在数据集的 l 字段，部分社区来源还有自己的再分发条款。把整库当成一份训练语料，会同时踩到多种条款。

## 做法与判断

引用文字时保留署名与链接；使用曲目时按单曲许可核对；训练前确认文字与曲目各自的条件，不要把 midicn 当作免清权素材库；需要批量使用时先取得书面许可；发现异常抓取可依 robots 与站点条款处理。

```image
{"src":"assets/images/prod-ai-and-this-library.svg","alt":"AI 与本库的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for AI and This Library: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 把这次用途写成一句可核查的话：用哪一段文字、哪几首曲目、做什么、是否商用、在哪个地区。
2. 文字线：保留署名与指向本库的链接，确认改写与商用是否被允许，再记下来源条目。
3. 曲目线：逐首打开条目，核对许可字段与上游条款，不要按整库推断。
4. 对照实例列表，看四首的来源类型为什么不同，把差异写成一张核对表而不是一句总结。
5. 训练用途另起一行：文字与曲目分别判断，确认没有把站点当成免清权素材库。
6. 需要批量使用时，先整理清单并提出书面确认，拿到之前不扩大范围。
7. 抓取与镜像按 robots 与站点条款处理，异常访问不要自行绕过。
8. 把每次判断的来源、日期与结论记在同一份记录里，方便日后复核或替换。

## 耳朵要抓的点

这一条没有声音可听。用一首传统曲与一首受版权保护的改编对照，听旋律相近而权利不同，能记住许可与作品是两件事。

## 常见故障定位

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 以为站上能看到就能随便用 | 把可见性当成许可 | 拆成文字与曲目两条线分别核对 |
| 引用文字时漏掉署名或链接 | 把 CC BY 当作无需署名 | 补上署名与本库链接再发布 |
| 用一首的条款推断整库 | 曲目条款逐首不同 | 逐首核对许可字段与上游说明 |
| 把文字许可套到曲目上 | 两类对象混为一谈 | 分别记录来源与条款，不合并判断 |
| 训练前没有分清用途 | 把商用与研究当成同一种 | 先写清用途与地区，再逐类确认 |
| 批量使用后才发现缺授权 | 没有提前取得书面确认 | 先列清单申请，拿到之前不扩大范围 |
| 抓取异常被当成技术问题解决 | 忽略 robots 与站点条款 | 按条款处理，不自行绕过限制 |

## 容易弄错的

CC BY 等于无需署名；站点免费等于素材免费；标注 midicn 就完成清权。署名是义务，不是万能钥匙。

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (nylon)","synth":"plucked","phrase":["G3","B3","D4","G4","D4","B3"],"label":"一段传统曲调，听它被怎样演奏","label_en":"A traditional tune, hear how it is performed","hint":"同一个曲调可以有不同编配与录音，旋律、表演与文件各有各的权利","hint_en":"One tune can carry different arrangements and recordings; melody, performance and file each hold separate rights"}
```
## 相关条目

进一步对照：[[glossary:creative-commons]]、[[glossary:midi-protocol]]、[[glossary:music-copyright]]。
:::

::: en
The text and the tracks on this site do not share one licence. Text is CC BY 4.0; each track keeps its upstream terms; training use must be judged separately.

```image
{"src":"assets/images/prod-ai-and-this-library-en.svg","alt":"AI 与本库的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for AI and This Library: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem to solve

Readers treat "visible on the site" as "free to use". In fact text, track data and recordings are three different objects with different licences.

## Principle and process

Text is CC BY 4.0, which permits copying, adaptation and commercial use on condition of attribution and a link to this site. The licence does not restrict purpose, and the site adds no separate ban on training. Tracks are not licensed by this site; each carries its licence in the dataset's licence field, and some community sources add their own redistribution terms. Treating the whole library as one training corpus collides with several sets of terms.

## Practice and judgement

Keep attribution and a link when quoting text; check each track's licence before use; confirm the conditions for text and tracks separately before training; do not treat the site as a clearance-free stock library; seek written permission for bulk use; handle abnormal crawling through robots and site terms.

## Walkthrough

1. Write the intended use as one verifiable sentence: which text, which tracks, what purpose, commercial or not, and in which region.
2. Text line: keep attribution and a link back to this site, confirm adaptation and commercial use, then record the source entry.
3. Track line: open each entry, check its licence field and upstream terms, and never infer from the whole library.
4. Compare the four instances and note why their source types differ; write a check table rather than a one-line summary.
5. Treat training as a separate line: judge text and tracks separately, and do not treat the site as a clearance-free stock library.
6. For bulk use, prepare a list and request written confirmation first; do not widen scope before it arrives.
7. Handle crawling and mirroring through robots and site terms; do not route around abnormal-access limits yourself.
8. Record source, date and conclusion for each judgement in one place so it can be re-checked or replaced later.

## What the ear catches

This entry has no sound. Compare a traditional tune with a copyrighted arrangement; the melodies may be close while the rights differ, which keeps licence and work separate in mind.

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Visibility is read as permission | Seeing a page is treated as a licence | Split the request into a text line and a track line |
| Attribution or link is missing when quoting | CC BY was read as no-credit | Add attribution and a link to this site before publishing |
| One track's terms are applied to the whole library | Terms differ track by track | Check the licence field and upstream note for each |
| A text licence is applied to a track | Two objects were merged | Record sources and terms separately and judge separately |
| Purpose was not separated before training | Research and commercial use were treated alike | Write down purpose and region, then confirm each class |
| Missing authority is found after bulk use | Written confirmation was not sought early | Request against a list and do not widen scope before it arrives |
| Abnormal crawling is handled as a technical issue | Robots and site terms were ignored | Follow the terms instead of routing around the limits |

## Exercises and acceptance criteria

Exercise one: split an imaginary use into a text line and a track line, with one verification goal each. The acceptance criterion is listing the evidence each object needs without mixing terms.

Exercise two: pick two of the four instances and copy out where the licence field and upstream note appear. The acceptance criterion is explaining why different source types cannot be grouped.

Exercise three: write a correct attribution example for a quoted passage and mark where the link should point. The acceptance criterion is complete attribution and link, with attribution not mistaken for clearance.

Exercise four: draft an application list for a bulk use and the condition for waiting. The acceptance criterion is stating clearly that scope stays unchanged until written confirmation arrives.

## Related entries

See also: [[glossary:creative-commons]], [[glossary:midi-protocol]], [[glossary:music-copyright]].
:::

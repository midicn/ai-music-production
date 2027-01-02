---
id: ai-copyright-training-data
site: prod
cat: B7
title: 版权与训练数据争议
title_en: Copyright and Training Data
summary: 训练数据、风格模仿与版权边界，是 AI 音乐最难绕开的问题。
summary_en: Training data, style imitation and copyright boundaries are the hardest issues in AI music.
level: standard
tags: [AI, 版权, 训练数据, 清权]
tags_en: [AI, copyright, training data, clearance]
alias: [版权与训练数据争议, AI 版权, 训练数据, training data, AI copyright]
links:
  - "[[glossary:music-copyright]]"
  - "[[glossary:public-domain]]"
  - "[[glossary:fair-use]]"
  - "[[glossary:creative-commons]]"
instances:
  - thesession-000000 | 传统曲调本身多已进入公有领域，具体记谱与录音仍受各自条款约束
  - atepp-000238 | 肖斯塔科维奇的作品是二十世纪创作，适合讨论风格与具体作品的界线
  - mutopia-000439 | 巴赫众赞歌属公有领域，做风格参照时风险最低
  - abcmisc-000139 | 现代作曲家写的克莱兹默圆舞曲，风格传统而作品不旧
sources:
  - 美国版权局关于 AI 生成材料登记政策的公开说明；官方文件是主要依据。
  - 知识共享许可 4.0 的署名与再分发条款——依据来自官方文本。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
模型从大量作品里学统计规律，输出又常与原作相似。权利归谁、署名给谁、训练是否合法，三件事要分开谈。

## 难在哪

一首歌有两层权利，词曲与录音；MIDI 曲目涉及的是词曲与演奏数据。训练数据来自公有领域、授权曲库或网络抓取，来源不同，风险不同。

## 原理与流程

风格本身不受版权保护，具体的旋律、和声进行与编曲可以受版权保护。判断侵权看输出与原作是否实质相似，不看模型是否听过。文本与数据挖掘的例外在各司法辖区不同，商用与研究的边界也不同。

## 做法与判断

记录数据来源与许可，避免用受保护作品做明确模仿。生成后做相似度检查，商用前确认平台条款与输出权利归属，保留人类修改的证据。用公有领域作品做风格参照，风险最低。

```image
{"src":"assets/images/prod-ai-copyright-training-data.svg","alt":"版权与训练数据争议的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Copyright and Training Data: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先写下这次要做的事：是风格参照、素材生成，还是要发布的成品，三者风险不同。
2. 记录每个来源与许可，按作品、表演数据、文件三层分别记，不合并成一行。
3. 选公有领域作品做风格参照时，也核对具体记谱或录音版本的条款。
4. 生成后做相似度检查：先听旋律轮廓，再听标志性和声与节奏型，最后听配器与织体。
5. 商用前确认平台条款与输出权利归属，把需要人类修改的地方列出来并实际改。
6. 保留人类修改的过程证据，例如工程版本、编辑记录与日期。
7. 要明确模仿某首受保护作品时，先停下来取得授权，而不是靠改几个音绕开。
8. 把每次检查写成一页记录，随交付一起归档。

## 耳朵要抓的点

听旋律轮廓是否与原曲重合，听标志性和声与节奏型是否被照搬。再听编曲层，配器与织体常比旋律更容易露出原型。

## 常见故障定位

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 说不清一段生成像哪里来的 | 没有记来源清单 | 补记录来源与许可，逐层写作品、表演与文件 |
| 只改了几个音就以为安全 | 把改音符当成改作品 | 再查和声进行、节奏型与织体是否仍重合 |
| 把非商用当成不侵权 | 误读用途例外 | 按当地规则确认用途边界，再决定是否回避 |
| 标注来源后就不再核查 | 把署名当成授权 | 署名与许可分别处理，商用前确认输出权利 |
| 平台条款与输出归属没看清 | 直接使用默认设置 | 商用前逐条核对平台条款与归属 |
| 没有人类修改的证据 | 生成结果原样交付 | 留下工程版本、编辑记录与日期 |
| 试图靠风格模仿受保护作品 | 把风格与具体作品混在一起 | 停止模仿，改取授权或换公有领域参照 |

## 容易弄错的

非商业就不侵权；标注来源就没事；风格可以版权。标注只解决署名，不解决授权。

```audiolab
{"type":"instrument","gm":"Clarinet","synth":"reed","phrase":["D4","F4","A4","G4","E4","D4"],"label":"一段可被追溯到原型的旋律","label_en":"A melody that can be traced to a prototype","hint":"听它的轮廓与节奏型，再想改几个音是否就算新作品","hint_en":"Hear the contour and rhythmic figure, then ask whether changing a few notes makes a new work"}
```
## 相关条目

进一步对照：[[glossary:music-copyright]]、[[glossary:public-domain]]、[[glossary:fair-use]]、[[glossary:creative-commons]]。
:::

::: en
Models learn statistical patterns from many works, and their output resembles existing music. Ownership, credit and the legality of training are three separate questions.

```image
{"src":"assets/images/prod-ai-copyright-training-data-en.svg","alt":"版权与训练数据争议的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Copyright and Training Data: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it gets hard

A song carries two layers of rights, composition and recording; MIDI tracks involve composition and performance data. Training data comes from the public domain, licensed libraries or scraping, and each source carries different risk.

## Principle and process

Style itself is not protected, while a specific melody, harmonic progression or arrangement may be. Infringement turns on substantial similarity between output and original, not on whether the model heard it. Text and data mining exceptions differ by jurisdiction, and the line between research and commercial use differs too.

## Practice and judgement

Record sources and licences, and avoid deliberate imitation of protected works. Run a similarity check after generation, confirm platform terms and output ownership before commercial use, and keep evidence of human edits. Public domain works make the safest style references.

## Walkthrough

1. Write down what this job is: a style reference, material generation, or a finished release. The risk differs.
2. Record every source and its licence in three separate lines — work, performance data, file — instead of one merged line.
3. Even when using a public-domain work as a style reference, check the terms of the specific notation or recording version.
4. After generation, run a similarity check: melodic contour first, then signature harmony and rhythm, then orchestration and texture.
5. Before commercial use, confirm platform terms and output ownership, list the places needing human change, and actually make the changes.
6. Keep evidence of human edits, such as project versions, edit logs and dates.
7. If you intend to imitate a specific protected work, stop and obtain authorisation rather than relying on changing a few notes.
8. Write each check into a one-page record and archive it with the delivery.

## What the ear catches

Hear whether a melodic contour matches an existing song, or a signature harmony and rhythm is copied. Then hear the arrangement; orchestration and texture reveal a prototype more than the melody.

## Troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| You cannot say where a generation came from | No source list was kept | Add a record of sources and licences in three separate layers |
| Changing a few notes is treated as safe | Note edits were read as work edits | Check harmonic progression, rhythm and texture for overlap |
| Non-commercial is read as non-infringing | A purpose exception was misread | Confirm the boundary under local rules and decide whether to avoid it |
| Credit ends the inquiry | Attribution was read as permission | Handle credit and permission separately and confirm output rights before commercial use |
| Platform terms and output ownership were not checked | Defaults were used | Read each term and ownership clause before commercial use |
| No evidence of human edits | The raw generation was delivered | Keep project versions, edit logs and dates |
| A style prompt imitates a protected work | Style and specific work were merged | Stop the imitation and seek authorisation or use a public-domain reference |

## Exercises and acceptance criteria

Exercise one: take one instance and write work, performance data and file on three separate lines. The acceptance criterion is that the three lines never share a term and each points to its evidence.

Exercise two: run a contour, harmony and texture similarity check on one of your own generations. The acceptance criterion is naming which layer is closest to a prototype rather than saying only that it sounds alike.

Exercise three: write a checklist for one commercial delivery covering platform terms, output ownership and human-edit evidence. The acceptance criterion is that each item cites a record you can produce.

Exercise four: rewrite a prompt that explicitly imitates a work into a style-reference prompt and say what changed. The acceptance criterion is explaining the boundary between style and a specific work, with no pointer to that work remaining.

## Related entries

See also: [[glossary:music-copyright]], [[glossary:public-domain]], [[glossary:fair-use]], [[glossary:creative-commons]].
:::

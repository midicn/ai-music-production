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
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
模型从大量作品里学统计规律，输出又常与原作相似。权利归谁、署名给谁、训练是否合法，三件事要分开谈。

## 难在哪

一首歌有两层权利，词曲与录音；MIDI 曲目涉及的是词曲与演奏数据。训练数据来自公有领域、授权曲库或网络抓取，来源不同，风险不同。

## 读者前提与学习目标

开始前只需要分清三层：作品、表演或演奏数据、以及你拿去做参照或训练的那份文件。风格不是可被拥有的东西，具体的旋律、和声进行与编曲可以是。本节讲的是发布前的核查动作，不替任何作品下法律结论；法域差异要按当地规则确认。读完应做到四件事：把一首歌的两层权利分开写；说清相似与借鉴的区别；列出生成后要做的相似度检查；把人类修改的证据留下来。

## 原理与流程

风格本身不受版权保护，具体的旋律、和声进行与编曲可以受版权保护。判断侵权看输出与原作是否实质相似，不看模型是否听过。文本与数据挖掘的例外在各司法辖区不同，商用与研究的边界也不同。

## 做法与判断

记录数据来源与许可，避免用受保护作品做明确模仿。生成后做相似度检查，商用前确认平台条款与输出权利归属，保留人类修改的证据。用公有领域作品做风格参照，风险最低。

```image
{"src":"assets/images/prod-ai-copyright-training-data.svg","alt":"版权与训练数据争议的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Copyright and Training Data: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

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

## 具体案例

用本页四首实例做一次来源分层的对照：thesession-000000 是传统曲调，适合看曲调本身与具体记谱版本如何分开；mutopia-000439 是巴赫众赞歌，适合做风格参照时对照不同记谱来源；atepp-000238 是二十世纪创作，适合讨论风格相近与具体作品保护之间的界线；abcmisc-000139 是现代作曲家写的克莱兹默圆舞曲，风格传统而作品不旧。可核查的动作是：逐首打开条目看来源说明，再拿一段自己的生成结果按轮廓、和声、织体三层比对，写出哪一层像、哪一层不像。四首都列在本页实例里，可以在库中回听核查；这里不给法律结论，也不替任何作品判断许可。

## 失败案例与排查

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
## 练习与验收标准

练习一：选一首实例，把作品、表演数据与文件三层分别写成一行。验收标准是三层不混用，且每层都能指出证据在哪。

练习二：拿一段自己的生成结果做轮廓、和声、织体三层相似度检查。验收标准是能指出哪一层最接近原型，而不是只说整体像或不像。

练习三：为一次商用交付写一份核查清单，包含平台条款、输出归属与人类修改证据。验收标准是每一项都有可引用的记录。

练习四：把一段明确模仿某首作品的提示改写成风格参照提示，并说明改了什么。验收标准是能说清风格与具体作品的分界，且不再指向那一首。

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

## Prerequisites and learning goals

Before starting, separate three layers: the work, the performance or performance data, and the file you actually use as reference or training material. Style cannot be owned; a specific melody, harmonic progression or arrangement can be. This entry covers checks before release, not legal conclusions about any work; jurisdictional differences must be confirmed under local rules. By the end you should be able to do four things: write the two layers of rights for one song; state the difference between similarity and influence; list the similarity checks to run after generation; and keep evidence of human edits.

## Principle and process

Style itself is not protected, while a specific melody, harmonic progression or arrangement may be. Infringement turns on substantial similarity between output and original, not on whether the model heard it. Text and data mining exceptions differ by jurisdiction, and the line between research and commercial use differs too.

## Practice and judgement

Record sources and licences, and avoid deliberate imitation of protected works. Run a similarity check after generation, confirm platform terms and output ownership before commercial use, and keep evidence of human edits. Public domain works make the safest style references.

## Executable steps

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

## A concrete case

Use the four instances for a layer-by-layer comparison: thesession-000000 is a traditional tune, useful for separating a tune from a specific notated version; mutopia-000439 is a Bach chorale, useful for comparing notation sources when taking a style reference; atepp-000238 is a twentieth-century work, useful for discussing the line between a similar style and a protected work; abcmisc-000139 is a klezmer waltz by a modern composer — traditional in style, not old as a work. The verifiable action is to open each entry for its source note, then take one of your own generations and compare it in three layers — contour, harmony, texture — writing down which layer matches and which does not. All four are listed in this page's instances and can be re-listened to in the library; no legal conclusion and no licence verdict is given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| You cannot say where a generation came from | No source list was kept | Add a record of sources and licences in three separate layers |
| Changing a few notes is treated as safe | Note edits were read as work edits | Check harmonic progression, rhythm and texture for overlap |
| Non-commercial is read as non-infringing | A purpose exception was misread | Confirm the boundary under local rules and decide whether to avoid it |
| Credit ends the inquiry | Attribution was read as permission | Handle credit and permission separately and confirm output rights before commercial use |
| Platform terms and output ownership were not checked | Defaults were used | Read each term and ownership clause before commercial use |
| No evidence of human edits | The raw generation was delivered | Keep project versions, edit logs and dates |
| A style prompt imitates a protected work | Style and specific work were merged | Stop the imitation and seek authorisation or use a public-domain reference |

## Easy to get wrong

Non-commercial use cannot infringe; crediting the source settles it; style can be copyrighted. Credit answers attribution, not permission.

```audiolab
{"type": "instrument", "gm": "Clarinet", "synth": "reed", "phrase": ["D4", "F4", "A4", "G4", "E4", "D4"], "label": "A melody that can be traced to a prototype", "label_en": "A melody that can be traced to a prototype", "hint": "听它的轮廓与节奏型，再想改几个音是否就算新作品", "hint_en": "Hear the contour and rhythmic figure, then ask whether changing a few notes makes a new work"}
```
## Exercises and acceptance criteria

Exercise one: take one instance and write work, performance data and file on three separate lines. The acceptance criterion is that the three lines never share a term and each points to its evidence.

Exercise two: run a contour, harmony and texture similarity check on one of your own generations. The acceptance criterion is naming which layer is closest to a prototype rather than saying only that it sounds alike.

Exercise three: write a checklist for one commercial delivery covering platform terms, output ownership and human-edit evidence. The acceptance criterion is that each item cites a record you can produce.

Exercise four: rewrite a prompt that explicitly imitates a work into a style-reference prompt and say what changed. The acceptance criterion is explaining the boundary between style and a specific work, with no pointer to that work remaining.

## Related entries

See also: [[glossary:music-copyright]], [[glossary:public-domain]], [[glossary:fair-use]], [[glossary:creative-commons]].
:::

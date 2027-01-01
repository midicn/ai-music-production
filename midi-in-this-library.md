---
id: midi-in-this-library
site: prod
cat: B1
title: MIDI 在本库中的样子
title_en: MIDI in This Library
summary: 库里的每首曲子都是一个 id、一条路径与一串可解析的 MIDI 事件。
summary_en: Every track in the library is an id, a path and a stream of parseable MIDI events.
level: standard
tags: [MIDI, 曲库, 元数据, 实例]
tags_en: [MIDI, library, metadata, examples]
alias: [本库, catalog, MIDI 文件统计, 库内呈现]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:daw]]"
  - "[[instrument:midi-controller]]"
instances:
  - oga-000297 | 单轨格式 0，5 个通道 1081 个音符，57.9 秒，适合看事件如何挤在一条轨里
  - groove-000007 | 单轨鼓循环，210 个音符，27.6 秒，依赖第 10 通道与 GM 鼓映射
  - pdmx-000594 | 格式 1，47 条轨 15 个通道，15205 个音符，487.5 秒，适合看大编制的轨与通道比例
sources:
  - 本库 catalog 的字段定义与许可分档（库内文档）。
  - 本库文件的格式与事件统计，由本地 SMF 解析脚本核对，数值随文件而定
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
面对十三万个文件，怎么知道某一首里有什么？只看标题不够，得看事件与统计。本库把这件事做成了可查的字段，让每个文件既有身份，也有可核对的内容描述。

## 读者前提与学习目标：是什么与为什么

读者只需知道一个 SMF 里能读出轨道、通道、音符数与速度，不必熟悉数据库。这里的「是什么」指本库的呈现方式：每首曲子有一个 id、一条按来源与风格分组的路径，以及 catalog 里的一组字段；真正的内容是可解析的事件流。「为什么」要单独学，是因为标题常常来自文件名或采集源，既不能说明编制，也不能说明同一首曲子的哪个版本被引用。读完应能回答：库里的条目是什么、为什么要看字段而不只看标题、怎么听出来不同版本的差异、哪里容易错。四问答完，引用实例时就不会张冠李戴。

## 问题

标题常常来自文件名或采集源，不能说明编制与内容。同一首曲子可能有多个版本，音符数、时长与许可都不一样，凭印象引用就会张冠李戴。更具体地说，一首只有标题的曲子可能实际是一条单轨鼓循环，也可能是几十条轨的大编制；拿后者当前者去讲「单轨里的通道分配」，结论自然站不住。许可档位同样不能靠猜：不同版本分属不同档位，条目实例要优先取 main，这不是偏好而是约束。把 id、路径与字段一起看，才能确定自己谈的究竟是哪一份文件。

## 协议或消息

库以 SMF 保存，catalog 给每首一个 id、标题、来源、许可、时长与音符数。文件路径按来源与风格分目录。解析后能看到轨、通道、音色、CC 与速度。许可分为 main、piano-special、study 三档，条目实例优先取 main。把判据落到字段上：id 是全库唯一标识，不能等同于文件名；时长与音符数来自本地解析脚本的统计，随文件而定，应视为可复核的计算值而不是音频长度；轨数与通道数分别描述容器与地址，二者可能相差很大；program change 在库内文件中并不总是出现，因此音色的具体听感还需要实际加载才能确认。来源与许可写在一起，是为了让引用者一眼看到使用边界。

## 参数与做法

先用 id 定位，再读 catalog 的音符数与时长。需要验证某条消息时，直接解析对应文件。引用实例时写清为什么选它，别只写标题。跨条目复用同一首时，换一个听点。做法可以固定下来：先抄下 id 与文件路径，确认来源与许可档位；再看 format、轨数与通道数，判断它适合说明哪一类概念；然后按需解析具体事件，例如弯音的通道分布或 CC 的取值；最后在正文里写明选择理由，让理由与能听到的现象对应。复用同一首曲子时，换一个听点比重复同一句描述更有价值。数值都注明随文件而定，避免把一次统计写成固定事实。

## 听什么

同一首在不同音源上，鼓与贝斯最先暴露差异。文件里的音符数不等于听感密度，长音与重复音都算。听辨时先固定音源，只换文件，比较各声部进入的先后与力度的分布；再固定文件，只换音源，注意鼓组与贝斯最先变样，因为它们最依赖 GM 映射与音色质量。音符数多不意味着听起来密：长音只算一个音符，重复音也逐个计数，因此统计值必须与耳朵判断分开。若某个版本听起来明显更稀疏，先检查它的时长与音符数，再决定是不是引用错了版本。

## 常见误解

库里的文件不是录音。id 不是文件名。catalog 的时长是计算值，不是音频长度。还有一种误解是以为音符数越多越适合做实例：实际上实例的价值在于能否清楚说明某个概念，一条简单的鼓循环有时比大编制更适合讲通道位。也不要把许可档位当成音质排名，档位说的是使用边界，不是声音好坏。把文件名当标题来源也会误事，同一段音乐在不同采集源那里可能挂着完全不同的名字，只有 id 稳定。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"文件里的一行事件","label_en":"One line of events in a file","hint":"听这段钢琴，再想它在库里只是一个 id 与若干事件","hint_en":"Hear the piano and picture it as an id plus a stream of events"}
```

```image
{"src":"assets/images/prod-midi-in-this-library.svg","alt":"MIDI 在本库中的样子的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI in This Library: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

先用一个 id 定位文件，把路径、来源、许可、时长与音符数抄成一行记录。再看 format 与轨数、通道数，判断它属于单轨还是多轨同步，以及通道位怎样分布。然后按需要解析某一类事件：想看通道分配就抽状态字节的低四位，想看表情就抽 CC 与弯音。接着听一遍，把能听到的现象与字段逐项对应，例如「第 10 通道对应鼓」。最后写引用理由时，只写这条理由真正依赖的字段，不堆无关统计。每一步都留下可复核的记录，别人拿到同一 id 应能重复你的结论。

## 具体案例

库里的 oga-000297 是单轨格式 0，5 个通道、1081 个音符、57.9 秒，适合看事件怎样挤在一条轨里。groove-000007 是单轨鼓循环，210 个音符、27.6 秒，依赖第 10 通道与 GM 鼓映射，适合讲通道位与键号的关系。pdmx-000594 是格式 1，47 条轨、15 个通道、15205 个音符、487.5 秒，可以看大编制里轨与通道的比例。三者放在一起比较，就能看出「标题相似与否」和「内容结构」几乎没有关系。所有统计都以实际解析为准，这里只示范怎样选实例与怎样写理由。

## 失败案例与排查

引用出错时，按下面的现象回查，不要凭印象改正文。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 讲单轨却用了多轨文件 | 只看标题没看 format | MThd 的 format 与 ntrks | 换单轨文件重写 |
| 通道描述对不上 | 把轨数当通道数 | 解析出的通道集合 | 按通道重新统计 |
| 同一曲子被重复引用 | 没记录复用时的听点 | 正文里的选择理由 | 换一个听点或换版本 |
| 时长与听感不符 | 把计算值当音频长度 | catalog 时长字段含义 | 改述为计算值 |
| 许可描述越界 | 没看来源与许可字段 | catalog 的许可档位 | 优先改选 main 实例 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从选实例开始：给一个概念，例如「一音一通道」，从库里找出能说明它的文件，写出 id 与选择理由，再让同伴按 id 复现你的结论。第二步是换版本：找到同一首曲子的两个版本，分别听鼓与贝斯，说清差异来自音源还是文件本身。验收标准写具体：能区分 id 与文件名，能说明时长是计算值，能解释为什么轨数不等于通道数。哪里容易错，就错在用标题代替字段、把统计当固定事实、把许可当音质；这三点说清，本条即达标。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:daw]]、[[instrument:midi-controller]]。
:::

::: en
With over a hundred thousand files, a title says little about what is inside. Events and statistics answer the question, and the library turns them into fields, so every file has both an identity and a checkable description.

```image
{"src":"assets/images/prod-midi-in-this-library-en.svg","alt":"MIDI 在本库中的样子的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for MIDI in This Library: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers only need to know that an SMF contains tracks, channels, note counts and tempo; database experience is unnecessary. The "what" is how the library presents a piece: an id, a path grouped by source and genre, and a set of catalog fields, with the real content a parseable event stream. The "why" matters because titles often come from file names or collectors and say nothing about scoring or which version an entry cites. By the end you should answer: what a library entry is, why fields beat titles, how to hear differences between versions, and where mistakes hide. All four mean you can cite an example without attaching the wrong facts.

## The problem

Titles often come from file names or collectors, so they say nothing about scoring or content. One piece may exist in several versions with different note counts, durations and licences, and a guess attaches the wrong facts. A title alone may hide a single-track drum loop or a large multi-track session; using the latter to explain "channels inside one track" makes the conclusion worthless. Licence tiers cannot be guessed either: versions differ, and entry examples prefer main as a constraint rather than a taste. Reading id, path and fields together settles which file you are actually discussing.

## Protocol or message

The library stores Standard MIDI Files, and the catalog gives each track an id, title, source, licence, duration and note count. Paths are grouped by source and genre. Parsing reveals tracks, channels, programs, controllers and tempo. Licences fall into main, piano-special and study, and entry examples prefer main. On the fields: an id is the global unique key, not a file name; duration and note count come from a local parsing script and vary by file, so they are computed values to verify rather than audio lengths; track and channel counts describe the container and the address respectively and can differ widely; program changes do not always appear, so actual timbre still needs loading to confirm. Source and licence are written together so a reader sees the usage boundary at a glance.

## Settings and practice

Locate a track by id, then read its note count and duration from the catalog. Parse the file when a message needs proof. Explain why an example was chosen instead of quoting its title. When reusing a track across entries, listen for a different detail. Fix the routine: copy the id and path, confirm source and licence tier, check format, track and channel counts to see what the file suits, then parse only the events needed — channel nibbles for allocation, CC and bend for expression. Finally write a reason that matches something audible. Mark figures as varying by file so a single statistic never hardens into a fixed fact.

## What to listen for

Drums and bass expose differences first when the same file meets another sound source. Note count is not density, since long notes and repeats both count. Fix the sound source and change files to compare part entries and dynamic distribution, then fix the file and change sources to hear drums and bass shift first because they depend most on GM mapping and sample quality. Many notes do not guarantee a dense texture: a long note counts once and repeated notes count individually, so keep statistics apart from the ear. If a version sounds sparser, check its duration and note count before deciding you cited the wrong version.

## Common misunderstandings

Library files are not recordings. An id is not a file name. Catalog duration is computed, not an audio length. Another mistake is assuming more notes make a better example: what matters is whether the file shows a concept clearly, and a simple drum loop often beats a large ensemble for explaining channel bits. Licence tiers are not sound-quality rankings; they describe usage boundaries. Treating the file name as a stable title also fails, since one piece carries different names at different sources and only the id stays fixed.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5"], "label": "One line of events in a file", "label_en": "One line of events in a file", "hint": "听这段钢琴，再想它在库里只是一个 id 与若干事件", "hint_en": "Hear the piano and picture it as an id plus a stream of events"}
```

## Executable steps

Locate a file by id and copy its path, source, licence, duration and note count into one record. Check format, track and channel counts to decide whether it is single-track or synchronised and how channels are distributed. Parse only the events you need: low nibbles for channel allocation, CC and bend for expression. Listen once and map each audible detail to a field, such as "channel 10 is the drums". When writing the citation, include only the fields your reason actually depends on. Keep a record another person can reproduce from the same id.

## A concrete case

In the library, oga-000297 is format 0 single-track with five channels, 1081 notes and 57.9 seconds — good for seeing events packed into one track. groove-000007 is a single-track drum loop with 210 notes and 27.6 seconds, depending on channel 10 and GM drum mapping, ideal for channel bits and key numbers. pdmx-000594 is format 1 with 47 tracks, 15 channels, 15205 notes and 487.5 seconds, showing the track-to-channel ratio in a large scoring. Together they show that title similarity and content structure barely relate. Verify all figures by parsing; these entries model how to choose and justify an example.

## Failure cases and checks

When a citation goes wrong, work back by symptom rather than rewriting from memory.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Explaining single-track with a multi-track file | Title read instead of format | Format and ntrks in MThd | Switch to a single-track file |
| Channel description does not match | Track count taken for channels | Parsed channel set | Recount by channel |
| Same piece cited twice | Listening point not recorded | Reason in the body text | Change the listening point or version |
| Duration contradicts listening | Computed value read as audio length | Meaning of the duration field | Restate as computed |
| Licence described beyond scope | Source and fields ignored | Licence tier in catalog | Prefer a main example |

## Exercises and acceptance: how to hear it and where it goes wrong

Start with selection: given a concept such as "one channel per note", find a file in the library that shows it, write the id and a reason, then ask someone else to reproduce your conclusion from the id. Next, compare versions: find two versions of one piece, listen to drums and bass in each, and say which difference comes from the source and which from the file. Acceptance is concrete: you can distinguish an id from a file name, explain duration as a computed value, and say why track count is not channel count. The places to go wrong are using titles instead of fields, statistics as fixed facts, and licence tiers as quality labels. Get those three right and this entry is learned.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:daw]], [[instrument:midi-controller]].
:::

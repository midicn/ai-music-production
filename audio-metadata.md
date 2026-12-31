---
id: audio-metadata
site: prod
cat: B5
title: 音频元数据
title_en: Audio Metadata
summary: 曲名、作曲家与作品号写错，检索和归档立刻失效。
summary_en: A wrong title, composer or work number breaks search and archiving immediately.
level: core
tags: [元数据, 标签, 归档, 检索]
tags_en: [metadata, tags, archiving, search]
alias: [元数据, 标签, ID3, Vorbis comment, metadata]
links:
  - "[[glossary:opus]]"
  - "[[glossary:daw]]"
instances:
  - mutopia-000178 | 曲名、作曲家与 BWV 编号齐全，标签缺失时这条就退化成无名的托卡塔（C1）
  - thesession-000083 | 传统曲调只有曲名与体裁，没有作曲家，元数据字段的空白也要如实保留（C1）
  - atepp-000195 | 演奏版带作品名与乐章号，正是标签该承载的三层信息（C1）
sources:
  - ID3v2、Vorbis comment 与 MP4 原子的字段结构，对照公开规范整理。
  - 归档元数据的最小字段集（档案与图书馆惯例）。
  - "https://en.wikipedia.org/wiki/Special:Search?search=Audio%20Metadata · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
元数据不产生声音，却决定声音能不能被找到。一份曲库里如果标签口径混乱，同一部作品会被拆成十几个条目，随机播放把作曲家串成一团，归档也失去意义。越早把标签规范定下来，后面的返工越少。

## 读者前提与学习目标

读这一条前，应已知道音频文件除声音数据外还有一块文字信息区，用来放曲名、艺术家等字段。不必记住每种格式的标签块名称，但要理解格式转换时标签可能丢失。读完应能做到：说清曲名、作曲家、作品号该分别放哪里；为一批文件定下统一的填写口径；在转换或批量修改后知道抽查什么。作品号的含义可回查 [[glossary:opus]]，工程文件相关背景可回查 [[glossary:daw]]。

## 问题

音频文件除了声音，还带曲名、作曲家、专辑、音轨号与封面。标签写错或缺失，检索、归档与随机播放都会跟着乱。

问题往往不是没有标签，而是标签不一致：同一位作曲家有时写在艺术家栏，有时塞进曲名；作品号有时在注释，有时被当成专辑。单看一个文件看不出毛病，几百个文件混在一起就全乱了。所以元数据问题要在批量层面看，而不是逐个文件凭感觉修。

## 原理

不同格式用不同的标签块。WAV 用 LIST 与 INFO 块，AIFF 用文本块，FLAC 用 Vorbis comment，MP3 用 ID3v2，MP4 用 iTunes 风格的原子。常见字段包括曲名、艺术家、专辑、音轨号、年份、版权与封面。格式转换时字段名对不上就会丢，中文还涉及编码。

标签块是文件内部的独立区域，与声音数据分开存放。转换工具若只转声音不搬标签，新文件就成了无名文件；即便搬，字段名不一致时也可能对不上。中文场景还要考虑编码：用不支持 Unicode 的工具写入，换个系统就变乱码。理解标签与声音分离这一点，就能明白为什么音质完全相同的两份文件，检索体验可以天差地别。

```image
{"src":"assets/images/prod-audio-metadata.svg","alt":"音频元数据的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audio Metadata: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先定口径：艺术家一栏到底写作曲家还是演奏者，全库保持一致。
2. 列一份最小字段集，至少含曲名、艺术家、作品名、乐章号与年份。
3. 把作品号写进专辑或注释，不要塞进曲名。
4. 批量修改前先备份原始文件与标签。
5. 用支持 Unicode 的工具写入，转换后抽查中文与封面。
6. 做一次检索测试：按作曲家、作品号和体裁各搜一次，看结果是否符合预期。

## 参数与做法

先统一口径，艺术家一栏写作曲家还是演奏者，全库保持一致。作品号写进专辑或注释，避免塞进曲名。批量修改前备份。用支持 Unicode 的工具，转换后抽查中文与封面。

口径没有唯一正确答案，但必须有且只有一个。演奏版多的曲库可以把艺术家留给演奏者、作曲家另立字段；以作品为中心的曲库则相反。关键在于写下规则并执行，而不是每个文件临时决定。备份之所以必须，是因为批量修改一旦跑错，逐文件恢复的成本远高于一次备份。抽查要覆盖中文曲名与封面图，这两项最容易被转换工具漏掉。

## 具体案例

mutopia-000178 的曲名、作曲家与 BWV 编号齐全，是标签完整的样本：一旦标签缺失，这条就退化成无名的托卡塔，检索时几乎找不到。它说明完整字段对可发现性的价值，可按 ID 检索核对。

thesession-000083 是传统曲调，只有曲名与体裁，没有作曲家。这里的关键不是硬填一个名字，而是让字段空白如实保留——民间曲调本就无明确作曲者，编造署名比留空更有害。atepp-000195 是演奏版，带作品名与乐章号，正好承载曲名、作品名、乐章号这三层信息。三条素材展示了完整、空白、分层三种真实情形，都来自曲库条目。

## 听什么

这一条听的不是声音，而是能否找到。随机播放时看标签能否让曲目可辨，同一作品的不同版本能否靠标签区分。在巴赫托卡塔、里尔舞曲与《月光》之间切换，看作曲家、体裁与乐章号是否各就各位。

所谓听，其实是看检索结果和播放列表是否讲得通。若同一部托卡塔在列表里出现成三个不同作曲家，说明口径出了问题。下面这段动机用来把问题具体化：想象它被存成十个文件，标签决定你还能不能找回这一段。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"一段可命名的动机","label_en":"A motif that can be named","hint":"想象它被存成十个文件，标签决定你还能不能找回这一段","hint_en":"Imagine it saved as ten files, where tags decide whether you find this one again"}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 按作曲家搜索漏掉一批文件 | 艺术家栏口径是否混用了作曲家与演奏者 | 统一口径后批量重写 |
| 转换后中文曲名变乱码 | 写入工具是否支持 Unicode | 换工具重写标签，重新抽查 |
| 作品号挤在曲名里 | 字段规划是否把作品号当曲名一部分 | 移到专辑或注释字段 |
| 转换后封面丢失 | 新格式是否支持封面、工具是否搬运 | 重新嵌入封面 |
| 同一作品不同版本无法区分 | 乐章号与版本信息是否填写 | 补齐乐章号与版本字段 |
| 批量改错后无法恢复 | 是否留有备份 | 从备份恢复，缩小批量范围重试 |

## 常见误解

文件名就是标签，换设备后文件名往往不作数。标签不影响音质所以不重要，它决定的是能否被检索。转格式标签一定保留，实际常丢。封面只是装饰，缺封面会让归档难以辨认。

也有人以为标签填得越多越好，把演奏感受、听音笔记都塞进注释字段，结果字段失去一致性，检索反而更难。字段的价值在于结构化，自由文本应放在专门位置，不与标准字段混用。

## 练习与验收标准

做三个练习。第一，取五份同类文件，按自己定的口径填好曲名、艺术家、作品名与乐章号，再按作曲家、作品号各搜一次，看是否都对。第二，把一份带中文曲名和封面的文件转一次格式，检查两项是否还在，丢了就换工具重试。第三，故意把作品号塞进曲名，体会检索会怎样坏掉，再改回正确字段。

验收标准是：能说出自己曲库的艺术家栏写法及理由；能在转换后主动抽查中文与封面；能在看到同一作品的多个版本时，靠标签而不是文件名把它们区分开。做到这三点，元数据就从可有可无的文字变成了可靠的检索入口。
:::

::: en
Metadata produces no sound, yet it decides whether sound can be found. In a library with inconsistent tags, one work splits into a dozen entries, shuffle mixes composers together and archiving loses its meaning. The earlier you fix the tagging rules, the less rework follows.

```image
{"src":"assets/images/prod-audio-metadata-en.svg","alt":"音频元数据的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Audio Metadata: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that an audio file carries a separate text area besides sound data, holding fields such as title and artist. You need not memorise every format's tag block name, but you should understand that tags can be lost in conversion. By the end you should be able to: say where title, composer and work number belong; set one consistent convention for a batch of files; and know what to spot-check after conversion or bulk edits. The meaning of a work number can be revisited via [[glossary:opus]], and project-file background via [[glossary:daw]].

## The question

An audio file carries more than sound: title, composer, album, track and cover. Wrong or missing tags scramble search, archiving and shuffle.

The problem is usually not the absence of tags but their inconsistency: one composer sometimes sits in the artist field and sometimes inside the title; a work number lands in the comment one time and is mistaken for an album another. No single file looks wrong, but hundreds together descend into chaos. Metadata problems must therefore be judged at the batch level, not fixed file by file on a whim.

## How it works

Formats use different tag blocks. WAV uses LIST and INFO chunks, AIFF text chunks, FLAC Vorbis comments, MP3 ID3v2, and MP4 iTunes-style atoms. Common fields include title, artist, album, track number, year, copyright and cover. Field names differ across formats, so conversion loses data, and Chinese adds encoding issues.

A tag block is a separate region inside the file, stored apart from the sound. A converter that transfers only audio leaves the new file anonymous; even when tags move, mismatched field names can fail to map. Chinese adds an encoding dimension: a tool without Unicode support writes bytes that turn to gibberish on another system. Once you see that tags and sound live apart, it becomes clear why two files with identical audio can offer completely different search experiences.

## Actionable steps

1. Settle the convention first: does the artist field mean composer or performer? Keep it consistent library-wide.
2. List a minimum field set: at least title, artist, work name, movement number and year.
3. Put work numbers in album or comment, never in the title.
4. Back up original files and tags before any bulk edit.
5. Use a Unicode-aware tool and spot-check Chinese text and covers after conversion.
6. Run a search test: search by composer, work number and genre, and see whether results match expectations.

## Settings and practice

Decide first whether artist means composer or performer, and keep it consistent. Put work numbers in album or comment, not the title. Back up before batch edits. Use a Unicode-aware tool and spot-check Chinese text and covers after conversion.

There is no single right convention, but there must be one and only one. A library full of performances may reserve artist for the performer and give the composer a separate field; a work-centred library does the opposite. The point is to write the rule down and apply it, rather than deciding afresh per file. Backups are essential because a bad bulk run costs far more to undo file by file than a single backup costs to make. Spot-checks should cover Chinese titles and cover art, the two items converters most often drop.

## Concrete cases

mutopia-000178 has title, composer and BWV number all present, a sample of complete tagging: strip the tags away and it degrades to a nameless toccata, nearly impossible to find. It shows the value of full fields for discoverability and can be checked by ID.

thesession-000083 is a traditional tune with only a title and genre and no composer. The lesson is not to fabricate a name but to leave the field honestly blank — folk tunes often have no identifiable composer, and an invented credit is worse than emptiness. atepp-000195 is a performance with work name and movement number, exactly the three layers of title, work and movement that tags should carry. The three show complete, blank and layered real cases from the library.

## What to listen for

This entry is about finding, not hearing. In shuffle, see whether tags identify the track, and whether versions of one work stay distinct. Switch between a Bach toccata, a reel and Clair de lune, and check that composer, genre and movement each sit in the right field.

What you are checking is whether search results and playlists make sense. If one toccata shows up under three different composers, the convention has broken. The motif below makes the problem concrete: imagine it saved as ten files, where tags decide whether you find this one again.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5"], "label": "A motif that can be named", "label_en": "A motif that can be named", "hint": "想象它被存成十个文件，标签决定你还能不能找回这一段", "hint_en": "Imagine it saved as ten files, where tags decide whether you find this one again"}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Composer search misses a batch | Whether artist mixes composer and performer | Unify the convention and rewrite in bulk |
| Chinese titles turn to gibberish after conversion | Whether the tool supports Unicode | Rewrite tags with a capable tool and re-check |
| Work number crammed into the title | Field plan treated the number as part of the title | Move it to album or comment |
| Cover art lost after conversion | Whether the new format supports covers and the tool moved them | Re-embed the cover |
| Versions of one work cannot be distinguished | Movement and version fields filled? | Fill in movement and version fields |
| Bad bulk edit cannot be undone | Whether a backup exists | Restore from backup and retry on a smaller batch |

## Common misconceptions

The file name is not the tag, and it often does not travel. Tags do affect whether music is found, even if not the sound. Conversion does not always keep tags. Cover art is not decoration; it helps identify an archive.

Some also think the more fields filled the better, stuffing listening notes and personal impressions into comment fields until the fields lose consistency and search gets harder. A field's value lies in structure; free text belongs in a dedicated place, not mixed with standard fields.

## Exercises and acceptance criteria

Run three exercises. First, take five similar files, fill title, artist, work name and movement number to your own convention, then search by composer and by work number to see if all match. Second, convert one file with a Chinese title and cover, check both survive, and switch tools if they do not. Third, deliberately put a work number into a title, watch how search breaks, then move it back.

The acceptance criteria are these: you can state your library's artist-field convention and why; you spot-check Chinese text and covers after conversion without being reminded; and you can tell versions of one work apart by tags rather than file names. Reach that point and metadata turns from optional text into a reliable search entry.
:::

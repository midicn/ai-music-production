---
id: score-delivery-and-stems
site: prod
cat: A9
title: 配乐交付与分轨
title_en: Score Delivery and Stems
summary: 交付不是交一个立体声文件，分轨命名与响度标准同样算交付内容。
summary_en: Delivery is more than one stereo file; stem naming and loudness standards are part of the hand-off.
level: core
tags: [交付, 分轨, 命名, 响度]
tags_en: [delivery, stems, naming, loudness]
alias: [配乐交付, 分轨交付, 交片, stems, delivery]
links:
  - "[[glossary:stems]]"
  - "[[glossary:lufs]]"
  - "[[glossary:headroom]]"
instances:
  - mutopia-000497 | 贝多芬第五的第一乐章，若按声部拆成弦乐、木管、铜管分轨，剪辑师可单独调整（C1）
  - musicnet-000069 | 贝多芬四重奏的慢乐章，四声部拆分后仍要能合回原样（C1）
  - atepp-005387 | 拉威尔《绞刑架》，极弱段落的分轨要保留动态，不能被归一化压平（C1）
sources:
  - 影视与游戏配乐的分轨交付惯例——依据来自后期制作公开资料。
  - 响度与真峰值的交付标准，对照流媒体与广播规范说明整理。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能从 DAW 导出立体声混音与若干分轨，知道采样率、位深与响度的含义，也见过后期把音乐压到对白之下的情形。不需要先做过大项目，但要先接受一个前提：交付的质量由后期能改多少来衡量，而不是由立体声文件单独播放时有多好听来衡量。读完你应该能说清分轨相加为什么要等于完整混音、交付清单通常包含哪些文件、命名为什么必须写清曲名段落版本与日期、以及响度与真峰值留余量各解决什么问题。你还要能用三条可核查的听辨判断交付是否合格，并知道这里的弦乐演示只是一条分轨素材，不能代替相加核对。

## 容易停住的地方

导演、剪辑师、混录师拿到音乐后要能改：某段太响要压、某件乐器要抽掉、结尾要延长。只交一个立体声混音，等于把这些可能性全关掉。交付的质量，决定后期有多少回旋余地。

停住的原因往往是把自己当成最终听众，而不是后期链条中的一环。最终听众只需要一个好听的立体声文件，后期却需要把音乐拆开：对白进来时要压低某段，画面改了要抽掉一件乐器，结尾延长要补几小节。只交混音，这些操作只能在已经合并的音频上做，要么一刀切影响所有声部，要么干脆做不到。交付做得好，后期几乎不需要回头问问题；交付做得差，追着补文件会耗掉本该用于创作的时间。

## 为什么会这样

分轨是把混音按功能拆成若干组，常见拆法是弦乐、木管、铜管、打击、合成与音效层。所有分轨相加应与完整混音一致，否则后期一改就对不上。分轨要同步起始、统一采样率与位深，命名清晰。响度按交付平台标准给，一般留出余量给后期混音。交付还包括总谱、MIDI、工程文件与授权说明。

为什么相加必须一致：后期拿到分轨后，常把各组重新平衡再混一次，如果分轨之和与原混音不同，任何改动都建立在一个不同的起点上，改完更难对齐原片。同步起始指所有分轨从同一时间零点开始，长度一致，否则剪辑师一移动片段就错位。统一采样率与位深避免宿主隐式转换带来的相位与电平变化。命名承载信息，曲名、段落、版本与日期写进文件名，才能在几十条文件里找到正确的那一条。响度按平台标准给，同时留出真峰值余量，因为后期还要在对白之上重新安排电平；交付还包括总谱、MIDI、工程文件与授权说明，让对方在需要时能回到源头。

## 怎么绕过去

先确认交付清单：立体声混音、分轨、无人声版、短版、总谱与分轨说明。分轨从同一时间零点开始，长度一致，文件名写清曲名、段落、版本与日期。采样率与位深统一，别混用。响度按平台定值，真峰值留余量。检查每一条分轨单独播放时不爆音，合起来与原混音一致。附一份说明文档，写清楚授权范围与使用限制。

清单要在开工前和对方确认，而不是交付当天才商量：立体声混音、分轨、无人声版、短版、总谱与分轨说明，每一项都写清格式与数量。导出时让所有分轨从同一时间零点开始，长度一致；文件名写清曲名、段落、版本与日期，避免只写 Stem 1 这类无法检索的名字。采样率与位深统一，不在一批文件里混用不同设置。响度按交付平台的定值给，真峰值留出余量，给后期在对白之下重新平衡的空间。检查分两条：每条单独播放不爆音、没有孤立噪声；所有分轨相加与原混音逐段一致。最后附一份说明文档，写清授权范围、使用限制与版本关系。

## 听这几处

在交响曲的分轨里听弦乐、木管、铜管是否能单独成立又能合回原样，在四重奏里听四声部拆分后是否仍然对齐，在极弱段落里听分轨是否保住动态。交付做得好的项目，后期几乎不需要回头问问题。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","C5","B4","G4","E4","C4"],"label":"一条弦乐分轨","label_en":"One string stem","hint":"单独听这条分轨应当完整，与其他分轨相加又应当回到原混音","hint_en":"Alone the stem should stand, and summed with the others it should equal the mix"}
```

单独听这条弦乐分轨应当完整，与其他分轨相加又应当回到原混音。这两件事要分开验证：单独成立保证后期抽掉其他声部时这条还能用；相加一致保证重新平衡时起点没变。四重奏的四声部拆分后要逐音对齐，极弱段落要保住动态，不能被归一化压平。这里的弦乐演示只提供一条分轨素材，不做相加核对，不能代替实际交付前的逐段比对。

```image
{"src":"assets/images/prod-score-delivery-and-stems.svg","alt":"配乐交付与分轨的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Score Delivery and Stems: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 与导演或后期确认交付清单，列出立体声混音、分轨、无人声版、短版、总谱与分轨说明及各自格式。
2. 统一所有文件的采样率与位深，确认起始时间码一致，分轨长度相同。
3. 按功能组导出分轨，命名写清曲名、段落、版本与日期，不用默认名。
4. 按平台定值设置响度，真峰值留余量，不对极弱段落做归一化压平。
5. 逐条检查分轨单独播放是否爆音、是否残留孤立噪声，再把所有分轨相加与原混音逐段比对。
6. 写一份说明文档，写清授权范围、使用限制与版本关系，连同总谱与 MIDI 一起交付。

## 具体案例

场景一：剪辑师要在对白进来时压低音乐。若交付了按弦乐、木管、铜管、打击拆好的分轨，可以只压某几组；若只有立体声混音，只能整体拉低，其他声部也跟着损失。

场景二：四重奏的慢乐章拆成四条分轨后，某一条晚进了几毫秒。先在时间线上看起始点是否一致，再逐音对齐；不对齐会让后期重新混合时出现相位抵消。

场景三：极弱段落的分轨被归一化到与强段相同的电平。交付后后期无法恢复原有动态，正确做法是保留动态，让响度标准由整段目标决定，而不是把每条分轨拉平。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 分轨相加与原混音不一致 | 起始点与处理链是否一致 | 分轨漏了总线处理或起点不同 | 用同一零点重新导出，逐段相加比对 |
| 某条分轨单独听不完整 | 分组是否合理、是否有孤立噪声 | 拆分时漏掉共享效果 | 补上共享效果或重新分组 |
| 四声部拆分后不对齐 | 各条起始时间码 | 导出时起点漂移 | 统一时间零点，逐音对齐后复听 |
| 极弱段落动态消失 | 是否做了归一化 | 把分轨拉平到同一电平 | 保留动态，按整段目标设响度 |
| 文件找不到对应版本 | 命名是否含曲名段落版本日期 | 使用 Stem 1 这类默认名 | 按规范重命名，附版本说明 |
| 后期电平余量不够 | 真峰值是否留余量 | 响度顶得太满 | 按平台标准重设，为真峰值留空间 |

排查顺序是：先确认分轨相加是否等于原混音，再看起始点是否一致，然后检查命名与格式，最后才讨论响度与动态。相加不一致时，后面所有后期操作都建立在不同起点上，必须先修正。

## 练习与验收标准

练习一：把一段配乐导出为若干分轨，再把它们相加与原混音逐段比对。验收标准是你能说明相加在哪些段落一致、哪些段落不一致，并找出不一致的原因。

练习二：给一批分轨按曲名、段落、版本与日期重命名，再让另一个人找出指定版本。验收标准是对方能在短时间内定位到正确文件，而不是逐条打开试听。

练习三：处理一段含极弱段落的素材，分别做归一化与保留动态两个版本。验收标准是你能听出归一化压平了动态，并说明为什么交付要保留动态、让响度按整段目标设定。

完成这三步后，面对一次交付你应该先确认清单、再核对相加一致性、最后才处理命名与响度。如果第一反应是只导出一个立体声文件，回到排查表从分轨相加那一行重新开始。

## 相关条目

进一步对照：[[glossary:stems]]、[[glossary:lufs]]、[[glossary:headroom]]。
:::

::: en
## Prerequisites and goals

This assumes you can export a stereo mix and several stems from your DAW, know what sample rate, bit depth and loudness mean, and have seen music ducked under dialogue. You do not need a large project behind you, but you must accept one premise: delivery quality is measured by how much post-production can change, not by how good the stereo file sounds alone. By the end you should explain why summed stems must equal the full mix, what a delivery list normally contains, why names must carry title, cue, version and date, and what loudness and true-peak headroom each solve. You should also use three checkable listening tests to judge a delivery, and know that the string example here is one stem of material, not a substitute for summing checks.

## Where people stall

Directors, editors and re-recording mixers need to change things after the music arrives: duck a loud passage, drop an instrument, extend an ending. Handing over a single stereo mix closes all those doors. Delivery quality decides how much room post-production still has.

The stall usually comes from thinking of yourself as the final listener rather than a link in a post chain. The final listener needs one good stereo file; post needs the music taken apart. When dialogue arrives, a passage must be ducked; when picture changes, an instrument must be removed; when an ending grows, bars must be added. With only a mix, these operations act on merged audio and either affect every part at once or cannot be done at all. A good delivery leaves post almost no questions; a bad one costs creative time chasing missing files.

## Why it happens

Stems split a mix into functional groups, commonly strings, woodwinds, brass, percussion and synth or effects layers. Summed together they must equal the full mix, or later changes will not line up. Stems start at the same time zero, share sample rate and bit depth, and carry clear names. Loudness follows the delivery platform standard, usually with headroom left for the final mix. Delivery also includes the score, MIDI, session files and a licence statement.

Summing must match because post will often rebalance the groups and mix them again; if the sum differs from the original mix, every change starts from a different point and grows harder to align with the picture. A shared time zero means all stems begin at the same instant and run the same length, or moving a clip throws them out of alignment. One sample rate and bit depth avoids implicit conversion changing phase and level. Names carry the information needed to find the right file among dozens: title, cue, version and date. Loudness follows the platform standard with true-peak headroom, because post must place music under dialogue, and delivery also includes the score, MIDI, session files and licence statement so the other side can return to the source if needed.

```image
{"src":"assets/images/prod-score-delivery-and-stems-en.svg","alt":"配乐交付与分轨的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Score Delivery and Stems: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to get around it

Agree the list first: stereo mix, stems, instrumental version, short edits, score and stem notes. Start stems at the same zero point and keep equal lengths, with file names giving title, cue, version and date. Unify sample rate and bit depth rather than mixing them. Set loudness to the platform target and leave true-peak headroom. Check each stem alone for clipping and all stems together against the original mix. Attach a document describing usage rights and limits.

Agree the list with the director or post team before work starts, not on delivery day: stereo mix, stems, instrumental version, short edits, score and stem notes, with format and count for each. Export stems from the same zero point at equal lengths, and name them with title, cue, version and date rather than Stem 1. Use one sample rate and bit depth across the batch. Set loudness to the platform target and leave true-peak headroom for rebalancing under dialogue. Check twice: each stem alone for clipping and stray noise, then all stems summed against the original mix section by section. Attach a document stating usage rights, limits and version relationships.

## Listen to these

In the symphony stems, whether strings, woodwinds and brass stand alone and still sum correctly; in the quartet, whether four parts stay aligned after splitting; in the quiet passage, whether dynamics survive. A well-delivered project leaves post-production with almost no questions to ask.

Alone the string stem should stand, and summed with the others it should equal the mix. Verify these separately: standing alone means post can drop other groups and still use this one, while a correct sum means the starting point has not changed when they rebalance. The quartet's four parts must align note by note, and a quiet passage must keep its dynamics rather than being flattened by normalisation. The string example here supplies one stem and performs no summing check, so it cannot replace a real section-by-section comparison before delivery.

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","C5","B4","G4","E4","C4"],"label":"One string stem","label_en":"One string stem","hint":"Alone the stem should stand, and summed with the others it should equal the mix","hint_en":"Alone the stem should stand, and summed with the others it should equal the mix"}
```

## Actionable steps

1. Confirm the delivery list with the director or post team, listing the stereo mix, stems, instrumental version, short edits, score and stem notes with formats.
2. Unify sample rate and bit depth across all files, confirm one start timecode and equal stem lengths.
3. Export stems by functional group and name them with title, cue, version and date rather than defaults.
4. Set loudness to the platform target with true-peak headroom, and do not flatten quiet passages by normalising them.
5. Check each stem alone for clipping and stray noise, then sum all stems and compare with the original mix section by section.
6. Write a document stating usage rights, limits and version relationships, and deliver it with the score and MIDI.

## A concrete case

Case one: the editor wants to duck music under dialogue. With stems split into strings, woodwinds, brass and percussion, only some groups need ducking; with a stereo mix, everything drops together and the other parts lose level too.

Case two: a quartet's slow movement splits into four stems but one arrives a few milliseconds late. Check the start point on the timeline first, then align note by note, because a shift causes phase cancellation when post remixes.

Case three: a quiet passage's stems were normalised to the level of the loud ones. Post cannot recover the dynamics; keep them intact and let the loudness target apply to the whole passage rather than flattening each stem.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Stems do not sum to the mix | Start point and processing chain | Missing bus processing or differing starts | Re-export from one zero point and compare section by section |
| A stem sounds incomplete alone | Grouping and stray noise | A shared effect was left out | Add the shared effect or regroup |
| Quartet parts misalign | Start timecode of each stem | Drift during export | Unify the zero point and align note by note |
| Dynamics vanish in a quiet passage | Whether normalisation was applied | Stems flattened to one level | Keep dynamics and set loudness for the whole passage |
| The right version cannot be found | Names with title, cue, version, date | Default names such as Stem 1 | Rename to the convention and attach version notes |
| Not enough headroom in post | True-peak margin | Loudness pushed to the ceiling | Reset to the platform target with true-peak headroom |

Check whether stems sum to the mix first, then whether starts align, then names and formats, and only then loudness and dynamics. A failed sum means every later post operation starts from the wrong point and must be fixed first.

## Exercises and acceptance

Exercise one: export a cue as several stems and sum them against the original mix section by section. You pass when you can say which sections match, which do not, and why.

Exercise two: rename a batch of stems with title, cue, version and date, then ask someone else to find a specified version. You pass when they locate the right file quickly instead of opening each one.

Exercise three: process a passage with a quiet section twice, once normalised and once with dynamics preserved. You pass when you can hear normalisation flatten the dynamics and explain why delivery keeps them and sets loudness for the whole passage.

With these done, a delivery should first prompt a confirmed list, then a summing check, and only then naming and loudness. If your first move is to export a single stereo file, return to the check table and start at the summing row.

## Related entries

See also: [[glossary:stems]], [[glossary:lufs]], [[glossary:headroom]].
:::

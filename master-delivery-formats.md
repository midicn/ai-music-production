---
id: master-delivery-formats
site: prod
cat: A8
title: 母带交付格式
title_en: Master Delivery Formats
summary: 母带交付要写清格式、采样率、位深与真峰值余量。
summary_en: A master handoff should state format, sample rate, bit depth and true-peak margin so nobody has to guess.
level: core
tags: [母带, 交付, 格式]
tags_en: [mastering, delivery, formats]
alias: [交付格式, 母带导出, master delivery]
links:
  - "[[glossary:true-peak-limiter]]"
  - "[[glossary:lufs]]"
  - "[[glossary:limiter]]"
instances:
  - musicnet-000265 | 弗雷钢琴四重奏的弱奏与尾音，适合检查交付文件的噪声与淡出
  - pdmx-000855 | 柴可夫斯基第六的强奏段落，适合对照交付版与有损预览的峰值
  - pdmx-001623 | 舒伯特《未完成》的段落转换，适合练习按发行格式导出不同版本
sources:
  - 母带交付的位深、采样率与真峰值规格——依据来自发行与母带交付惯例。
  - 元数据、命名与 DDP 的用途，对照唱片制作与发行流程整理。
  - "https://en.wikipedia.org/wiki/Special:Search?search=Master%20Delivery%20Formats · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
交付不是把文件拖进文件夹。格式、位深、采样率、响度与命名都会影响后面的人怎么用，也影响听众最终听到什么。一份写清楚的交付说明，往往比多导一个版本更省事。

## 读者前提与学习目标

读这一条前，应已知道采样率、位深与 PCM 的基本概念，也见过 WAV 与 MP3 文件。不必熟悉发行流程的每个环节，但要能听出有损压缩后高频与尾音的变化。读完应能做到：说清制作格式与交付格式的区别；按发行方要求给出格式、采样率、位深、真峰值与命名；在导出后用转码试听确认没有削波或尾音截断。相关术语可回查 [[glossary:true-peak-limiter]] 与 [[glossary:lufs]]。

## 问题

有人把 32 bit 浮点工程文件当母带交出去，发行方不认；有人从 44.1 kHz 升到 96 kHz，以为更高级，文件却更大而内容没变。最容易忽略的是真峰值，文件在本地不削波，转成有损格式后却出现失真。

这三类问题都来自一个共同心态：把「参数更高」当成「质量更好」。32 bit 浮点适合制作时的余量，交付要的是固定的 PCM 位深；升频不会补回采样时没抓住的信息；而真峰值考虑的是编码后的过冲，本地不削波不代表转码后安全。把「够用且符合要求」当成目标，比追求数字更大更可靠。

## 目标与标准

常见的母带交付是 24 bit PCM 的 WAV，采样率与混音一致，通常 44.1 或 48 kHz。流媒体分发接受 24 bit，CD 用 16 bit 加 DDP。真峰值留在 -1 dBTP 左右，文件开头与结尾留少量静音，命名写清曲名、版本与日期。

这些数值是起点而不是通用答案：不同发行方对位深、采样率、响度目标与文件命名各有要求，必须以对方规格为准。真峰值留 -1 dBTP 是一个保守起点，具体还要看编码格式与后续处理；头尾静音的长度也随平台而变。把要求写成一张清单逐项核对，比凭记忆更稳。

```image
{"src":"assets/images/prod-master-delivery-formats.svg","alt":"母带交付格式的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Master Delivery Formats: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先向发行方索取交付规格，逐条记下格式、采样率、位深、响度目标、真峰值与命名规则。
2. 从最终母带导出 24 bit PCM 的 WAV，采样率保持与混音一致，不做无意义的升频。
3. 按规格设置真峰值余量，起点可设在 -1 dBTP 左右，再按平台要求调整。
4. 在文件头尾留少量静音，确认没有交叉淡化把尾音截断。
5. 写入曲名、艺人、ISRC 等元数据，并写一份说明，注明是否做过限制、采样率与真峰值。
6. 导出无损母带、平台上传版与一个 320 kbps 的试听版，三者的响度与尾音保持一致。
7. 做一次转码试听，检查高频、低频与尾音，最后备份所有交付文件。

## 做法

先确认发行方要求，再决定格式。导出无损母带、平台上传版与一个 320 kbps 的试听版，三者的响度与尾音要一致。写入曲名、艺人、ISRC 等元数据，附一份说明，写清是否做过限制、采样率与真峰值。最后做一次转码试听与备份。

三个版本共用同一个响度目标，是为了让对方在切换时不需要重新适应；尾音一致，是为了让试听版代表正式版。说明文件要写「做过什么」而不是「听起来如何」，因为后者不可核查。备份至少保留两份并放在不同位置，交付后才发现源文件被覆盖是最常见的后悔。

## 具体案例

musicnet-000265 是弗雷钢琴四重奏的弱奏与尾音，适合检查交付文件的噪声与淡出：弱奏段落能暴露低位深或编码带来的底噪，尾音则能看出淡出是否被截断。pdmx-000855 是柴可夫斯基第六的强奏段落，适合对照交付版与有损预览的峰值，听强奏处是否因真峰值不足而在转码后失真。

pdmx-001623 是舒伯特《未完成》的段落转换，适合练习按发行格式导出不同版本：同一段落分别按无损与试听格式导出，比较转换处的响度与尾音是否一致。三条素材都在库中有真实 ID，可按 ID 检索核对；它们提供的是用于听音检查的素材，不是已经完成的母带文件。

## 听什么

听有损版的高频是否刺，低频是否失真，尾音是否被截。下面这段钢琴可以对照无损与压缩版的起音和余韵。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","G4","E4","C5"],"label":"转码后的起音","label_en":"Attack after encoding","hint":"先听无损，再听压缩版，注意高频与尾音的变化","hint_en":"Hear lossless first, then the encoded file, watching highs and tail"}
```

先听无损，再听压缩版，注意高频与尾音的变化。这是合成演示，没有真实的有损编码链路，练的是对比方法而不是某个编码器的评测。做真实检查时，必须用导出的无损文件与其转码版对切，并保持响度一致，否则响度差会冒充音质差。

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 发行方退回文件 | 格式、位深、采样率是否符合规格 | 索取书面规格，逐项重导 |
| 转码后强奏处失真 | 真峰值余量是否不足 | 留出真峰值余量，重新导出 |
| 试听版尾音被截 | 头尾静音与淡出设置、渲染范围 | 留足尾音，渲染完整长度 |
| 三个版本响度不一致 | 是否各自做了独立限制 | 共用同一响度目标重导 |
| 元数据缺失 | 曲名、艺人、ISRC 是否写入 | 补齐元数据再交付 |
| 升频后文件变大听感不变 | 原始采样是否已有对应内容 | 保持与混音一致的采样率 |

## 常见误解

32 bit 浮点不一定更适合交付，它适合制作过程，发行常要 24 bit PCM。采样率也不是越高越好，没有对应内容时升频只增加体积。MP3 不能当母带，它只能做试听或预览。

还有一种误解是认为交付只需一个「最好的」文件。实际上发行链路常需要一组文件：无损母带、平台上传版、试听版，加上说明与备份。缺了说明，对方就要猜你的处理意图；缺了备份，一次误覆盖就无法恢复。

## 练习与验收标准

做三个练习。第一，取一段包含弱奏与尾音的素材，分别以 24 bit 与 16 bit 导出，在放大后比较底噪，理解位深的实际影响。第二，把一段强奏素材分别以不同真峰值余量导出并转成有损格式，听哪一份在转码后出现失真。第三，为一首曲子导出无损、上传与试听三个版本，写一份交付说明，请人按说明核对格式、采样率、位深与命名。

验收标准是：能说清制作格式与交付格式的区别，以及为什么 32 bit 浮点不等于更好的交付；能按发行方规格列出格式、采样率、位深、真峰值与命名的完整清单；遇到退回、转码失真或尾音截断，能分别定位到规格不符、真峰值不足与渲染范围。做到这三点，母带交付就从「导出一个文件」变成了一份可核查的清单。
:::

::: en
Delivery is not dragging a file into a folder. Format, bit depth, sample rate, loudness and naming affect how others use the master. A clear handoff note often saves more work than one extra exported version.

```image
{"src":"assets/images/prod-master-delivery-formats-en.svg","alt":"母带交付格式的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Master Delivery Formats: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know the basics of sample rate, bit depth and PCM, and have seen WAV and MP3 files. You need not know every step of distribution, but you should be able to hear changes in highs and tails after lossy encoding. By the end you should be able to: say how a production format differs from a delivery format; state format, sample rate, bit depth, true peak and naming according to the distributor's spec; and check a transcoded copy for clipping or a cut tail. Revisit [[glossary:true-peak-limiter]] and [[glossary:lufs]] for terminology.

## The problem

Some send a 32-bit float session as the master and the distributor rejects it. Others upsample 44.1 to 96 kHz and get larger files with no new content. True peak is easiest to miss, since a file that does not clip locally can distort after encoding.

All three come from the same habit: treating higher numbers as better quality. 32-bit float is useful for headroom during production, while delivery wants a fixed PCM depth. Upsampling does not restore what sampling never captured. And true peak is about overshoot after encoding, so a file that is clean locally may not survive transcoding. Aiming for "adequate and compliant" is more reliable than chasing bigger figures.

## Goals and standards

A common master is a 24-bit PCM WAV at the mix sample rate, usually 44.1 or 48 kHz. Streaming accepts 24 bit, while CD uses 16 bit with a DDP. Keep true peak near -1 dBTP, leave head and tail silence, and name files with title, version and date.

These figures are starting points, not universal answers: distributors differ on depth, rate, loudness target and naming, so their spec wins. -1 dBTP is a conservative starting margin that still depends on codec and downstream processing, and head/tail silence varies by platform. Keep the requirements as a checklist and go through it item by item rather than relying on memory.

## Actionable steps

1. First ask the distributor for the delivery spec and record format, sample rate, bit depth, loudness target, true peak and naming rules line by line.
2. Export a 24-bit PCM WAV from the final master, keep the mix sample rate, and skip meaningless upsampling.
3. Set the true-peak margin to the spec, starting near -1 dBTP and adjusting for the platform.
4. Leave a little silence at head and tail and confirm no crossfade has cut the decay.
5. Write title, artist and ISRC metadata, and note whether limiting was applied along with rate and true peak.
6. Export the lossless master, the upload version and a 320 kbps preview with matching loudness and tails.
7. Do a transcoded listen for highs, lows and tails, then back up every delivery file.

## Practice

Confirm the distributor's requirements first. Export the lossless master, the upload version and a 320 kbps preview with matching loudness and tails. Write title, artist and ISRC metadata, note limiting and true peak, then do a transcoded listen and a backup.

The three versions share one loudness target so the recipient need not readjust when switching, and matching tails make the preview represent the master. The note should say what was done rather than how it sounds, because the latter cannot be checked. Keep at least two backups in different places; discovering an overwritten source after delivery is the most common regret.

## Concrete cases

musicnet-000265 is Fauré's piano quartet with quiet playing and long tails, suited to checking noise and fade in a delivered file: quiet passages expose noise from low depth or encoding, and the tail shows whether the fade was cut. pdmx-000855 is a loud passage from Tchaikovsky's Sixth, suited to comparing peaks between the delivered version and a lossy preview, listening for encoding distortion when the true-peak margin is too small.

pdmx-001623 is a section transition in Schubert's Unfinished, suited to practising exports at different release formats: export the same passage lossless and as a preview, then compare loudness and tails across the transition. All three have real library IDs and can be checked by ID; they supply material for listening checks, not finished master files.

## What to listen for

Hear whether the lossy version hardens highs, distorts lows or cuts the tail. The piano figure below compares attack and decay.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "G4", "E4", "C5"], "label": "Attack after encoding", "label_en": "Attack after encoding", "hint": "先听无损，再听压缩版，注意高频与尾音的变化", "hint_en": "Hear lossless first, then the encoded file, watching highs and tail"}
```

Hear lossless first, then the encoded file, watching highs and tail. This is a synthesis demo with no real lossy chain, so it trains the comparison method rather than evaluating a codec. For a real check, cut between the exported lossless file and its transcode at matched loudness, or a loudness difference will masquerade as a quality difference.

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Distributor rejects the file | Format, depth and rate against the spec | Get a written spec and re-export item by item |
| Loud passage distorts after transcode | True-peak margin too small | Leave margin and re-export |
| Preview tail is cut | Head/tail silence, fade, render range | Leave a full tail and render complete length |
| Three versions differ in loudness | Each limited independently | Re-export to one shared loudness target |
| Metadata missing | Title, artist, ISRC written? | Fill in metadata before delivery |
| Upsampled file bigger but unchanged | Source had no matching content | Keep the mix sample rate |

## Common misunderstandings

32-bit float is not necessarily better for delivery; it suits production, while releases often want 24-bit PCM. Higher sample rates are not automatically better, since upsampling only adds size. An MP3 is for preview only.

A further misconception is that delivery means one "best" file. In practice a release needs a set: a lossless master, an upload version, a preview, plus a note and backups. Without the note the recipient has to guess your intent; without backups a single mistaken overwrite cannot be undone.

## Exercises and acceptance criteria

Run three exercises. First, take a passage with quiet playing and a long tail, export at 24 and 16 bit, and compare the noise floor at high gain to understand what depth actually changes. Second, export a loud passage at two true-peak margins, transcode both, and hear which distorts. Third, export lossless, upload and preview versions of one track, write a handoff note, and ask someone to check format, rate, depth and naming against it.

The acceptance criteria are these: you can say how a production format differs from a delivery one and why 32-bit float is not a better delivery; you can list format, rate, depth, true peak and naming from a distributor's spec; and you can locate rejection, transcode distortion and a cut tail respectively in spec mismatch, insufficient true-peak margin and render range. Reach that point and delivery stops being "export one file" and becomes a checklist you can verify.
:::

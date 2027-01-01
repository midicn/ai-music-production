---
id: delivery-checklist
site: prod
cat: A1
order: 302
title: 交付清单
title_en: Delivery Checklist
summary: 响度、峰值、静音、命名、元数据，五项都过再发出去。
summary_en: Loudness, peaks, silence, naming and metadata, all checked before anything leaves the building.
level: standard
tags: [交付, 质检, 响度, 元数据]
tags_en: [delivery, quality control, loudness, metadata]
alias: [交付清单, 交付前检查, 收尾清单, delivery checklist, delivery QC]
links:
  - "[[glossary:lufs]]"
  - "[[glossary:true-peak]]"
  - "[[glossary:isrc]]"
  - "[[glossary:headroom]]"
instances:
  - pdmx-000855 | 柴可夫斯基第六的钢琴版，强奏与长尾都在，适合查真峰值与淡出（CC0）
  - oga-000004 | 近一分钟的战斗曲，密度高，导出前要留真峰值余量（CC BY-SA 4.0）
  - groove-000010 | 80 BPM 的放克鼓循环，头尾静音留多少，一听便知（CC BY 4.0）
sources:
  - ITU-R BS.1770 与 EBU R128 关于节目响度与真峰值测量的建议书
  - Spotify 与 Apple Music 官方帮助中心关于交付规格与响度归一化的说明
  - DDEX 关于数字发行元数据与 ISRC 的标准
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
被打回的交付，多数不是音乐问题：文件名里有空格、母带比参考响两 LU、结尾留了半秒噪声。这些在监听室里听不出来，在发行方的批处理脚本里一定会炸。

## 读者前提与学习目标

读这篇之前，你需要能把一段导出音频的波形放大到采样级，并在响度表上读出整曲积分值。不需要会做母带，但要能拿到一份写明格式与响度目标的工单。读完你应该能回答四个问题：开工前必须写清哪七项规格，响度与真峰值各按什么标准判，头尾与命名各留多少，以及为什么不能在错的系统上检查。交付清单让返工发生在自己这里，而不是发行方的邮件里。

## 先把规格拿到手

平台、格式、采样率、位深、响度目标、命名规则、截止时间，这七项要在开工前写进邮件或工单。只说“发个母带”的客户，往往收到文件后才想起还要伴奏版和无人声版。规格越模糊，返工越贵。把规格抄进工程备注，交付时逐项对照，比事后解释有效。

## 响度与真峰值

响度按测量结果说话，不按推子或感觉。流媒体常见目标是整体响度负 14 LUFS 左右，广播按 EBU R128 的负 23 LUFS 或 ATSC A/85 的负 24 LKFS；真峰值控制在负 1 dBTP 以下，给有损编码留余量。测的时候用整曲积分响度，不要只看副歌；单曲与专辑的差别，也要先问清。

| 项目 | 合格线 | 怎么查 |
|---|---|---|
| 整体响度 | 按平台或合同目标，整曲积分 | 响度表，整曲播放 |
| 真峰值 | 低于负 1 dBTP | 真峰值表，含升采样 |
| 头尾 | 头不留长静音，尾收到数字静音 | 波形放大看首尾 |
| 命名 | 项目、版本、采样率、位深 | 批量检查，无空格 |
| 元数据 | 曲名、作者、版权、ISRC | 播放器与发行后台各看一次 |

## 头尾、命名与元数据

文件头留一两毫秒即可，留太长会让播放器起播迟钝；文件尾要收到数字静音，不能把混响尾巴硬切，也不能留一段底噪。循环素材的尾音要能接回开头，最好同时给首尾对齐的版本。文件名只用字母、数字、下划线与连字符，把项目、版本、采样率、位深写进去，避开“最终版”三个字。元数据填曲名、作者、版权、ISRC，工程里的 BPM 与调性写进说明文件。规则一旦定下，大小写与分隔符都不能例外。

## 别在错的系统上检查

用响度表而不是耳朵猜，用真峰值表而不是采样峰值，用发行方给的参考曲做 A/B。最常见的失败是把限制器推得过狠，文件在平台上被降到同样响度后反而更扁；也有人只查了 WAV，没查转成 AAC 后的峰值。交付清单的作用不是让你更慢，而是让返工发生在自己这里，而不是在发行方的邮件里。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5","G4","E4","C4"],"label":"同一段，两个响度","label_en":"One phrase at two levels","hint":"先对齐响度再比较，别把更响当成更好","hint_en":"Match loudness first, and do not mistake louder for better"}
```

```image
{"src":"assets/images/prod-delivery-checklist.svg","alt":"交付清单的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Delivery Checklist: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，开工前把平台、格式、采样率、位深、响度目标、命名规则、截止时间七项写进邮件或工单，并抄进工程备注。第二步，导出前按规格逐项核对：整曲积分响度按目标，真峰值低于负 1 dBTP，这些是起点示例，按合同调整。第三步，放大波形查头尾，头留一两毫秒，尾收到数字静音，混响尾巴不要硬切。第四步，按规则批量检查文件名与元数据，大小写与分隔符不许例外。第五步，转成实际交付格式后再测一遍峰值并做 A/B，不要只查 WAV。

## 具体案例

以 pdmx-000855 柴可夫斯基第六的钢琴版为例，强奏与长尾都在，适合查真峰值与淡出：放大尾部看是否收到数字静音。oga-000004 是近一分钟的战斗曲，密度高，导出前要留真峰值余量，可以对照波形密集处看限制器有没有压出失真。groove-000010 是 80 BPM 的放克鼓循环，头尾静音留多少一听便知，适合练循环素材的首尾对齐。三首都可直接听，检查结果能逐项核对。

## 失败案例与排查

第一种失败是文件名有空格或缺元数据，发行方脚本直接报错，按命名规则批量重导。第二种是限制器推得太狠，平台降响后反而更扁，把峰值退回负 1 dBTP 以下再测。第三种是只查 WAV 没查转码后的 AAC，转码后再测一次峰值。第四种是尾音被硬切或留了底噪，重做淡出并确认收到数字静音。第五种是把更响当成更好，先对齐响度再 A/B。

| 症状 | 先查什么 | 处理动作 |
|---|---|---|
| 发行方脚本报错 | 文件名与元数据是否合规 | 按规则批量重命名、补齐元数据 |
| 平台降响后变扁 | 真峰值是否被推到接近零 | 退回负 1 dBTP 以下 |
| 转码后峰值超标 | 是否只查了 WAV | 转码后再测一次 |
| 尾部有噪声或被切 | 淡出是否收到数字静音 | 重做淡出，保留混响尾 |
| 更响被当成更好 | 是否做了等响度 A/B | 对齐响度后再比较 |

## 练习与验收标准

练习时拿一份自己的导出文件，按五步做一次交付前检查，再按三条验收：七项规格都能在工单上找到对应勾选；响度、真峰值、头尾、命名、元数据五项都过表；转成实际交付格式后再测一遍，与参考曲等响度 A/B 后没有偏移。三条都过，文件才能发出去。不过关时回到对应步骤重做，不要用听起来没问题代替测量。

## 相关条目

进一步对照：[[glossary:lufs]]、[[glossary:true-peak]]、[[glossary:isrc]]、[[glossary:headroom]]。
:::

::: en
Most deliveries come back for reasons that have nothing to do with music: a space in the file name, a master two LU louder than the reference, half a second of noise at the tail. None of it is audible in the studio, and all of it breaks the recipient's batch script.

```image
{"src":"assets/images/prod-delivery-checklist-en.svg","alt":"交付清单的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Delivery Checklist: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

Before reading, you should be able to zoom a rendered file down to sample level and read integrated loudness on a meter. You do not need to master records, but you must have a ticket stating the format and loudness target. By the end you should answer four questions: which seven specifications must be written before work starts, how loudness and true peak are judged, how much head and tail to leave, and why the wrong system gives a false result. A checklist keeps rework on your side rather than in the recipient's inbox.

## Get the specification in writing

Platform, format, sample rate, bit depth, loudness target, naming rule and deadline belong in an email or ticket before work starts. A client who asks only for a master often remembers the instrumental and the no-vocal version after the files arrive. Vague specifications cost more in rework. Copy them into the session notes and tick them off at delivery instead of explaining later.

## Loudness and true peak

Loudness follows a measurement, not a fader or a feeling. Streaming services commonly target around minus fourteen LUFS integrated, broadcast follows EBU R128 at minus twenty-three LUFS or ATSC A/85 at minus twenty-four LKFS, and true peak should stay below minus one dBTP to leave room for lossy encoding. Measure integrated loudness over the whole track, not just the chorus, and ask whether the job is a single or an album.

| Item | Pass condition | How to check |
|---|---|---|
| Integrated loudness | Platform or contract target, whole track | Loudness meter, full playback |
| True peak | Below minus one dBTP | True-peak meter with oversampling |
| Head and tail | No long lead-in, digital silence at the end | Zoom into the waveform |
| Naming | Project, version, rate, bit depth | Batch check, no spaces |
| Metadata | Title, writer, copyright, ISRC | Player and distribution backend |

## Tails, names and metadata

A millisecond or two of lead-in is enough; longer makes players feel slow to start. The tail should reach digital silence, with no reverb chopped off and no noise floor left behind. Loops need a tail that joins the head, ideally with an aligned version supplied alongside. Use only letters, digits, underscores and hyphens in file names, and put project, version, sample rate and bit depth in the name rather than the word 'final'. Fill in title, writer, copyright and ISRC, and note tempo and key in the readme. Once the rule is set, case and separators admit no exceptions.

## Do not check on the wrong system

Use a loudness meter rather than guessing, a true-peak meter rather than sample peak, and the reference track supplied by the recipient for A/B. The common failure is a limiter pushed too hard, so the file sounds flatter once the platform turns it down; another is checking only the WAV and never the AAC. A checklist does not slow you down. It keeps the rework on your side of the handoff instead of in the recipient's inbox.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5", "G4", "E4", "C4"], "label": "One phrase at two levels", "label_en": "One phrase at two levels", "hint": "Match loudness first, and do not mistake louder for better", "hint_en": "Match loudness first, and do not mistake louder for better"}
```

## Actionable steps

First, write platform, format, sample rate, bit depth, loudness target, naming rule and deadline into an email or ticket before work starts, and copy them into the session notes. Second, check each item before export: integrated loudness to target and true peak below minus one dBTP, all starting examples to adjust to the contract. Third, zoom the waveform to check head and tail: a millisecond or two of lead-in and a tail reaching digital silence, without chopping the reverb. Fourth, batch-check file names and metadata against the rule, with no exceptions in case or separators. Fifth, measure again after converting to the actual delivery format and A/B there, not only on the WAV.

## A concrete case

Take the piano version of Tchaikovsky's Sixth, pdmx-000855, where strong passages and long tails remain, to check true peak and fade: zoom the tail to see whether it reaches digital silence. oga-000004 is a nearly minute-long battle cue with dense material; leave true-peak headroom before export and check the dense sections for limiter distortion. groove-000010 is an 80 BPM funk drum loop where the amount of head and tail silence is audible, useful for loop alignment. All three are directly listenable and each check can be verified item by item.

## Failure cases and how to troubleshoot

The first failure is a space in the file name or missing metadata, which breaks the recipient's batch script; batch-rename and complete the metadata. The second is a limiter pushed too hard, so the file sounds flatter after the platform turns it down; pull the peak back below minus one dBTP and measure again. The third is checking only the WAV and never the transcoded AAC; measure once more after conversion. The fourth is a chopped tail or leftover noise floor; redo the fade and confirm digital silence. The fifth is mistaking louder for better; match loudness before A/B.

| Symptom | Check first | Action |
|---|---|---|
| Recipient's batch script fails | Whether names and metadata comply | Batch-rename and complete metadata |
| File sounds flatter after playback | Whether true peak was pushed near zero | Pull back below minus one dBTP |
| Peak exceeds after conversion | Whether only the WAV was checked | Measure again after conversion |
| Tail is noisy or cut | Whether the fade reaches digital silence | Redo the fade and keep the reverb tail |
| Louder mistaken for better | Whether loudness was matched for A/B | Match loudness before comparing |

## Practice and acceptance criteria

Practise one pre-delivery check on one of your own exports using the five steps, then self-check against three conditions: all seven specifications have a tick on the ticket; loudness, true peak, head and tail, naming and metadata all pass the table; after conversion to the delivery format, measure again and the matched-loudness A/B against the reference shows no drift. Only when all three hold does the file go out. If one fails, return to that step rather than substituting 'it sounds fine' for a measurement.

## Related entries

See also: [[glossary:lufs]], [[glossary:true-peak]], [[glossary:isrc]], [[glossary:headroom]].
:::

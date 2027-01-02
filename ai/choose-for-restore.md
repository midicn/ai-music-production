---
id: "choose-for-restore"
site: "ai"
cat: "K"
title: "修复选型"
title_en: "Choosing Tools for Restoration"
summary: "修复的上限是原始素材，不是软件；先定修到什么程度，再选工具。"
summary_en: "Restoration stops at the source material, not the software; decide how far to go before choosing a tool."
level: standard
tags: ["选型", "修复", "降噪", "老录音"]
tags_en: ["selection", "restoration", "noise reduction", "archival"]
alias: ["修复选型", "降噪工具", "restoration"]
order: 15
links: ["[[glossary:headroom]]", "[[glossary:monitoring]]", "[[glossary:mastering]]"]
tool_kind: "guide"
tool_vendor: "—"
tool_form: "网页"
tool_platforms: ["浏览器"]
tool_price: "免费"
tool_jobs: ["选型", "修复"]
tool_verified: "2026-10-30"
instances: []
sources:
  - https://www.adobe.com/
  - https://www.izotope.com/
updated: 2027-01-02
example_mode: "references"
example_basis: "本页讨论语音增强与修复的取舍，需要按原件噪声类型、可编辑范围和上传条件核对当前产品用途与处理记录；合成 MIDI 不含原录音底噪，无法评判降噪质量或授权边界，故不作为证据。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
修复的上限是原始素材，不是软件。三种活要分开看：把家庭卡带修到能送人，把有空调声的采访修到能上播客，把老唱片修到能发数字版。前两个要的是听得清，后一个还要说得出改了什么，因此交付物不只是一条音频，还有一份处理记录。

## 它能完成什么

本页按目标分活并向硬门要答案：听得清、可发布、可追溯。判断依据是原件噪声类型、可编辑范围和处理前后记录，不是某段听起来变干净的回放；固定播放一条合成 MIDI 没有底噪，也无法证明降噪没有吃掉齿音与空间感。

## 它怎么工作

四条路线，按控制力、交付形态、学习成本、权利风险分。分离再分别修（Demucs、LALAL.AI 加逐轨处理）控制力中等，能单独修人声，代价是串音与水声；交付是分轨或重混，二次发行仍需授权。一体化修复套件（iZotope RX 一类）控制力最高，去嗡、去噪、去爆音与谱修复都能局部画出来，交付是修复版加处理链说明，本地处理、素材不外传。云端一键增强（Adobe Enhance 一类）控制力低、参数少，常见结果是高频被补出来、人声发塑料味，交付是增强文件，但素材上传、用途与再分发都要看条款。转 MIDI 重演或重合成交付的其实是新录音，署名与权利另算。背景见[修复伪影](../fixing-artifacts/)与[分轨分离工具](../stem-separation-tools/)，收尾见[母带处理](../mastering-ai-generated/)。

## 图示：先定修复目标再选路线

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"先定义交付物，再检查控制、文件、权利、成本和隐私，最后才试听音质。","alt_en":"Define the deliverable, then check control, files, rights, cost and privacy before comparing sound quality.","caption":"自绘示意图：任何硬门不满足，先换路线。","caption_en":"Original diagram: change route when any hard gate fails.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 留一份未处理的原件，只在工作副本上操作。
2. 写下目标：送人、上播客还是发行，以及允许改到什么程度。
3. 标注噪声类型与位置，例如 50 Hz 嗡声整段、空调声只在采访段。
4. 按硬门筛路线：交付形态、局部可控性、是否允许上传、权利状态、成本、隐私。
5. 每一步只做一件事，处理前后做等电平 A/B，并把参数写进处理链记录。
6. 档案版保留原件与处理链，发行版才允许修得激进。
7. 涉及分离轨的新发行先清权，不授权就不进入交付。

## 常见故障定位

- 修完像新的却不像真的：补出来的高频不是录到的信息，回退到较温和的设置。
- 一次连开三个降噪：喷气声与齿音一起被削掉，按步骤拆开逐项 A/B。
- 把增强文件当档案母版：档案与发行必须分开，原件与处理链同时归档。
- 分离轨直接做新发行：分离不改变权利状态，先清权再发布。
- 七十八转唱片被补成宽频：不要声称那是原始音质，标注处理方式。
- 云端上传后条款不覆盖用途：核对当前条款，不确定就选本地路线。

## 相关条目

进一步对照：[[glossary:headroom]]、[[glossary:monitoring]]、[[glossary:mastering]]。
:::

::: en
Restoration stops at the source material, not the software. Three jobs need separating: a family cassette repaired enough to give away, an interview with air-conditioner noise repaired enough for a podcast, and an old record repaired enough for digital release. The first two need audibility, the third also needs an account of what changed, so the deliverable is not only audio but a processing record.

## What it lets you finish

This page sorts work by target and asks hard gates for answers: audible, releasable, traceable. Evidence is the noise type in the original, the editable range and before/after records, not a clip that happens to sound cleaner; fixed playback of a synthetic MIDI carries no noise floor and cannot prove sibilance or room tone survived.

## How it works

Four routes, judged on control, deliverable, learning cost and rights exposure. Separate first, then treat each stem, using Demucs or LALAL.AI plus per-stem work: control is medium, you can fix the voice alone at the cost of bleed and watery artefacts, the deliverable is stems or a remix, and redistribution still needs clearance. A restoration suite such as iZotope RX gives the most control, with hum, noise, clicks and spectral repair painted in locally; the deliverable is a repaired master with a written processing chain and local processing. One-click cloud enhancement such as Adobe Enhance gives the least control and few parameters, often inventing high end and a plastic vocal; the deliverable is an enhanced file, but upload, permitted use and redistribution follow the terms. Transcribing to MIDI and replaying delivers a new recording, with credit and rights counted separately. Background is in [fixing artifacts](../fixing-artifacts/) and [stem separation tools](../stem-separation-tools/), with finishing in [mastering](../mastering-ai-generated/).

## Diagram: define the restoration target first

```image
{"src":"assets/images/choosing-a-tool.svg","alt":"先定义交付物，再检查控制、文件、权利、成本和隐私，最后才试听音质。","alt_en":"Define the deliverable, then check control, files, rights, cost and privacy before comparing sound quality.","caption":"自绘示意图：任何硬门不满足，先换路线。","caption_en":"Original diagram: change route when any hard gate fails.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Walkthrough

1. Keep an untouched original and work only on a copy.
2. Write the target: give away, publish as a podcast or release, and how far change may go.
3. Mark noise type and location, for example 50 Hz hum throughout and air conditioning only in the interview section.
4. Apply hard gates: delivery form, local controllability, whether upload is allowed, rights status, cost and privacy.
5. Change one thing per pass, A/B at matched level, and write parameters into the processing chain record.
6. Keep the original and the chain for the archive; only the release may be pushed harder.
7. Clear rights before any new release built on separated stems; without clearance, stop.

## Worked case: an interview with air-conditioner noise

A twenty-minute interview carried air-conditioner noise from 3:10 to 6:40. The separation route removed the vocal and took sibilance and room tone with it, so it was abandoned. A restoration suite was used instead, painting selections only inside the noisy section in three steps: a narrow 50 Hz cut, broadband reduction of 6 dB and a 2 dB dynamic de-ess. Every step had a level-matched A/B and was logged. The archive kept the original; the podcast used the treated file.

| Step | Parameter | Range | Verdict |
|---|---|---:|---|
| Hum cut | 50 Hz | 3:10 to 6:40 | Keep |
| Broadband reduction | Minus 6 dB | Same section | Keep |
| Dynamic de-ess | 2 dB | Vocal | Keep |
| Separation trial | Sibilance lost | Whole file | Reject |
| Archive copy | Untreated original | Whole file | Store separately |

## Troubleshooting

- Repaired until it sounds new but false: invented high frequencies are not recorded information, so return to gentler settings.
- Three reducers in one pass: plosives and sibilance disappear together, so split the passes and A/B each one.
- An enhanced file filed as the archival master: keep archive and release apart, with the original and its chain together.
- Separated stems used for a new release: separation does not change rights, so clear before publishing.
- A 78 rpm transfer widened to full bandwidth: label the processing instead of calling it the original sound.
- Uploaded material whose terms do not cover the use: check current terms, or choose a local route.

### Related entries

See also: [[glossary:headroom]], [[glossary:monitoring]], [[glossary:mastering]].
:::

---
id: "work-sample-flip"
site: "ai"
cat: "K"
title: "采样再创作"
title_en: "A Sample Flip"
summary: "先查许可再切片，采样包与老唱片是两套规则"
summary_en: "Clear the sample before chopping; packs and old records follow different rules."
level: standard
tags: ["采样", "切片", "授权", "编曲"]
tags_en: ["sampling", "chopping", "clearance", "beatmaking"]
alias: ["采样再创作", "采样翻转", "sample flip", "切片"]
order: 8
links: ["[[glossary:rhythm]]", "[[glossary:tempo]]", "[[glossary:stems]]"]
instances: []
sources:
  - https://support.image-line.com/action/knowledgebase?ans=717
  - https://www.copyright.gov/register/pa-sr.html
updated: 2027-01-02
example_mode: "references"
example_basis: "采样再创作需区分采样库许可与现成唱片权利，并在实际切片上检查切点与变调；播放成品不能证明采样来源合法或允许单独再分发原始素材，证据只取许可文件、操作步骤与自绘清单。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 需求长什么样

用一段采样做一首新 beat，采样来自免版税采样包，或来自一张老唱片。两种来源的授权完全不同：采样包允许你使用声音，通常不允许把原始采样再分发；老唱片要同时清词曲与录音。客户要的是可发行版本，不是 loop 练习，交付里要能看出采样从哪来。本页不提供曲目试听，因为播放成品无法证明来源合法或允许再分发原始文件。

## 工具与权利边界

切片与编曲在 Ableton Live 或 FL Studio 里做，按瞬态切、映射到键盘；清理用 iZotope RX 去嗡声与噪声；Demucs 可从老唱片分出人声或鼓，但不解决授权；补充层用 Serum 或 Vital，需要氛围时用 Suno 或 Udio 生成；母带用 Ozone。工具的功能、版本、价格与条款会变，编辑按 2026-11-28 核对官方说明，推断处标明，不作永久承诺。平台许可不等于著作权，也不等于不侵权；采样包通常禁止原始 wav 再分发，老唱片需两套授权。

## 上手操作

1. 查采样来源与许可条款，写下包名、作者与购买凭证。
2. 选一到两小节最有辨识度的片段，按军鼓或元音切点。
3. 把切片映射到键盘，重排成新节奏，触发延迟控制在 10 ms 内。
4. 变速用切片模式，避免整段拉长变形；变调后检查共振峰。
5. 加鼓、贝斯与和声层，编成带 intro 与 breakdown 的完整段落。
6. 混音后做母带，成品做到 -14 LUFS、真峰值不高于 -1 dBTP。
7. 写交付文档：采样来源、许可范围、清权状态与核验日。

## 图示：六项权利核验清单

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

这张自绘清单列出用途、素材来源、声音同意、模型条款、署名披露与地域期限六项；任一未知进入待确认，任一否即阻断。对采样再创作而言，素材来源是第一硬门，清单不构成法律保证。

## 常见故障定位

- 从流媒体抓的音频直接切、没有清权：停止使用，改用已清权素材或取得书面许可。
- 采样包禁止再分发，却把原始 wav 一起交付：只交付工程与成品，原始文件留在本地。
- 切片点落在噪声上、每次触发都带爆音：把切点移到瞬态起点，并在切片首尾各留 2 ms 静音。
- 大幅变调后音色像玩具：把变调控制在两三个半音内，必要时换采样。
- 鼓组盖住采样、辨识度没了：在采样段切出中频位置，降低鼓组密度。
- 客户要求换采样、工程却已混完：在编曲阶段冻结采样选择，换采样前先备份工程。
- 没记录来源、发行时无法证明授权：建立来源台账，写明包名、作者、凭证与核验日。

## 相关条目

进一步对照：[[glossary:rhythm]]、[[glossary:tempo]]、[[glossary:stems]]。
:::

::: en
## What the brief looks like

A new beat is built from a sample, from a royalty-free pack or from an old record. The two clear differently: a pack lets you use the sound but usually forbids redistributing the raw sample, while an old record needs both the composition and the master cleared. The client wants a release-ready track, not a loop exercise, and the delivery must show where the sample came from. This page offers no track audition, because playing the result cannot prove the source is lawful or that raw files may be redistributed.

## Tools and rights boundary

Chop and arrange in Ableton Live or FL Studio, cutting on transients and mapping slices to keys; clean with iZotope RX to remove hum and noise; Demucs can pull a vocal or drum layer from an old record but settles no rights; add layers with Serum or Vital, and use Suno or Udio for an atmosphere if needed; master with Ozone. Features, versions, prices and terms change: the editor checked official notes on 2026-11-28, inferences are marked, and no permanent claim is made. A platform licence is neither copyright ownership nor a guarantee of non-infringement; packs usually forbid redistributing the raw wav, and old records need two rights layers.

## Walkthrough

1. Check the sample's source and terms; record the pack name, author and purchase receipt.
2. Choose one or two bars with the strongest identity and cut on snares or vowels.
3. Map the slices across the keyboard and resequence them, keeping trigger latency under 10 ms.
4. Use slice mode when changing tempo so the phrase is not stretched; check formants after pitch shifts.
5. Add drums, bass and harmony, then arrange full sections with an intro and a breakdown.
6. Mix, then master the track to -14 LUFS with true peak no higher than -1 dBTP.
7. Write delivery notes: source, licence scope, clearance status and verification date.

## Diagram: a six-item rights checklist

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

This original checklist covers use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release. For a sample flip, source is the first hard gate, and the checklist is not legal advice.

## Worked case: flipping a two-bar record drum loop

Take a two-bar drum sample from an old record, chopped into eight slices on snare transients, mapped to C3 through G3 and resequenced into a new 92 BPM groove; the sample is shifted +1 semitone with natural formants. Both the composition and the master have written clearance, and the raw wav is not delivered with the session.

| Check | Recorded value | Verdict |
|---|---|---|
| Slice trigger latency | 5 ms | Pass (10 ms limit) |
| Slice points | Snare transients, no clicks | Pass |
| Transposition | +1 semitone, natural formants | Pass |
| Loudness / true peak | -14.0 LUFS / -0.9 dBTP | Pass |
| Clearance | Composition + master in writing | Pass |
| Raw sample redistribution | Raw wav not delivered | Pass |

Figures are a teaching example from an editor-tested workflow; the licence conclusion follows written documents, and this page gives no legal guarantee.

## Troubleshooting

- Audio ripped from a streaming service is chopped with no clearance: stop using it and switch to cleared material or obtain written permission.
- A pack forbids redistribution and the raw wav ships with the project: deliver only the session and the master, keeping raw files local.
- Cuts land on noise and every trigger pops: move cuts to the transient start and leave 2 ms of silence at each slice edge.
- Heavy pitch shifting turns the sample into a toy: keep transposition within two or three semitones or change the sample.
- Drums bury the sample and its identity disappears: carve a midrange space in the sample section and reduce drum density.
- The client asks for a different sample after the mix is finished: freeze the sample at the arrangement stage and back up the session before swapping.
- No source is recorded, so the licence cannot be proven at release: keep a source ledger with pack name, author, receipt and verification date.

### Related entries

See also: [[glossary:rhythm]], [[glossary:tempo]], [[glossary:stems]].
:::

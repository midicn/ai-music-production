---
id: "dataset-bias"
site: "ai"
cat: "G"
title: "数据偏差"
title_en: "Dataset Bias"
summary: "语料偏向英语世界的流行与欧洲古典，输出会把偏向当成常识"
summary_en: "Corpora lean toward Anglophone pop and European classical, and output treats the lean as normal"
level: standard
tags: ["数据偏差", "传统音乐", "代表性", "符号化"]
tags_en: ["dataset bias", "traditional music", "representation", "notation"]
alias: ["数据偏差", "语料偏差", "dataset bias"]
order: 7
links: ["[[glossary:timbre]]", "[[instrument:voice]]"]
instances: []
sources:
  - https://huggingface.co/facebook/musicgen-small
  - https://arxiv.org/abs/2301.11325
updated: 2027-01-02
example_mode: "references"
example_basis: "本页讨论训练语料构成与适用范围，需要依据模型卡及研究的数据说明核对；普通曲库 MIDI 不是训练数据统计，也不能证明模型在某传统或语言上的偏差。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
让模型写「非洲节奏」或「亚洲旋律」，结果往往是英美流行乐的骨架加上五声音阶。这不是模型笨，是语料结构造成的。本页给出可核查的偏差来源和一套跨文化项目的操作流程。本页不构成法律意见；平台许可不等于著作权，也不等于不侵权，涉及特定社群的素材使用需另行确认。

## 起点：为什么平均味会被当成默认

训练数据里，英语世界的流行、摇滚与欧洲古典占多数，其他传统要么样本少，要么被简化成单声部旋律或鼓循环。用这样的工具做跨文化项目，输出的「平均味」会被当成默认。模型卡中的数据说明属于官方声明，本页对具体传统的观察属于编辑实测，而关于某传统应如何呈现的判断属于编辑推断；三者不要混为一谈。核验日 2026-11-28，语料与版本可能变化，不写永久承诺。

## 偏差的三个来源

| 来源 | 发生了什么 | 可核查的证据 |
|---|---|---|
| 覆盖偏差 | 某些传统没有被录下来或没有数字化 | 模型卡的数据范围说明 |
| 表示偏差 | MIDI 与 ABC 只记音高、时值与力度 | 对照参考音频检查微分音、滑音、装饰 |
| 标注偏差 | 许多曲种被塞进一个 world 标签 | 抽样查看同一标签下的差异 |

模型学的是统计规律，样本少的方向会被邻近的多数样本拉过去。结果是越冷门的传统，输出越像主流风格的变体。把「能生成」当成「懂这个传统」，是这套流程里最常见的误判。

## 上手操作

1. 读模型卡，记录版本、数据范围与已知限制，标出哪些是官方声明。
2. 明确项目要呈现的传统与用途，列出必须由人判断的元素：音律、装饰、句法、编制。
3. 请该传统的演奏者参与并付费，请他们校对，而不是让模型代替。
4. 准备有权利依据的参考音频，用条件生成而不是纯文本描述，参照[参考曲匹配](../reference-matching/)。
5. 把输出当草稿，逐条检查音律、装饰、句法与乐器编制，记录不通过的项。
6. 每轮只改一个变量，保留旧版本，避免把偶然改进当成方法有效。
7. 对外说明哪些部分由工具生成、哪些由顾问修订，见[署名与披露](../attribution-and-disclosure/)。
8. 涉及特定社群时提前沟通用途与署名；有些素材有使用禁忌，不在公开条款里。

## 图示：把权利与来源一起核验

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 把「能生成」当「懂传统」：请该传统的演奏者校对并付费。
- 只有文字描述没有参考音频：改用条件生成，并先确认参考音频的权利。
- 用 MIDI 判断装饰是否准确：对照真实录音逐项听辨，符号格式会丢信息。
- 一轮同时改提示、音源与参考：每轮只改一个变量，保留旧版本。
- 把 world 标签当成细分类：抽样查看标签内部差异，再决定是否可用。
- 忽略社群使用禁忌：提前沟通用途与署名，未确认写「待确认」。
- 把平台许可当不侵权证明：单独核对来源、同意与地域期限。

## 相关条目

进一步对照：[[glossary:timbre]]、[[instrument:voice]]。
:::

::: en
Ask a model for African rhythms or Asian melodies and you often get an Anglophone pop skeleton with a pentatonic scale on top. This is not stupidity, it is corpus structure. This page gives verifiable sources of bias and a workflow for cross-cultural projects. It is not legal advice: platform terms are not copyright ownership and not a guarantee of non-infringement; use of material from a specific community needs separate confirmation.

## Starting point: why the average becomes the default

Training data leans heavily on English-language pop, rock and European classical, while other traditions are either thinly sampled or reduced to a single melodic line or a drum loop. Use such tools for cross-cultural work and the average becomes the default. Data descriptions in a model card are official statements; observations about a particular tradition here are editorial tests; judgements about how that tradition should sound are editorial inference. Keep them apart. Verification date 2026-11-28; corpora and versions change and no permanent promise is made.

## Three sources of bias

| Source | What happens | Checkable evidence |
|---|---|---|
| Coverage | Some traditions were never recorded or digitised | Data-scope note in the model card |
| Representation | MIDI and ABC carry pitch, duration and velocity only | Compare against reference audio for microtones, slides and ornaments |
| Labelling | Many traditions are filed under one world tag | Sample the differences inside a single tag |

A model learns statistical regularity, so thinly sampled directions get pulled toward the neighbouring majority. The rarer the tradition, the more the output resembles a variant of the mainstream. Treating "it generated" as "it understands" is the most common mistake in this workflow.

## Walkthrough

1. Read the model card and record version, data scope and known limits; mark which statements are official.
2. Define the tradition and intended use, listing elements that require human judgement: tuning, ornament, phrasing and instrumentation.
3. Hire and pay players from that tradition to review, rather than letting the model stand in.
4. Prepare rights-cleared reference audio and use conditioned generation instead of text alone, see [Reference Matching](../reference-matching/).
5. Treat output as a draft and check tuning, ornament, phrasing and instrumentation item by item, logging failures.
6. Change one variable per round and keep old versions so an accidental improvement is not mistaken for a method.
7. State publicly which parts were generated and which were revised by a consultant, see [Attribution and Disclosure](../attribution-and-disclosure/).
8. Discuss use and credit in advance where a community is involved; some material carries restrictions absent from public terms.

## Diagram: check rights and provenance together

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a review table for traditional material

The following is a fictional teaching project; the numbers are examples and describe no model's actual statistics or legal conclusion.

| Check | Sampled | Passed | Main issue | Action |
|---|---:|---:|---|---|
| Tuning | 10 | 4 | Microtones pulled to equal temperament | Consultant re-recorded 6 |
| Ornament | 10 | 3 | Slides and ornaments missing | Conditioned generation with reference audio |
| Phrasing | 10 | 5 | Forced into four-bar regularity | Manual edit and reassembly |
| Instrumentation | 10 | 6 | Instruments replaced by common timbres | Swap sound sources and retest |
| Source and consent | 10 | 8 | 2 community restrictions unconfirmed | Pending, hold release |

Only a minority passes, so without human review the output cannot represent the tradition. The checklist locates problems but is not a legal guarantee; see [How to Read a Model Card](../model-cards/) for recording versions and limits.

## Troubleshooting

- "It generated" treated as "it understands": hire and pay a player from that tradition to review.
- Text-only prompts without reference audio: use conditioned generation and clear reference-audio rights first.
- Judging ornament from MIDI: compare against real recordings; symbolic formats drop information.
- Changing prompt, sound source and reference in one round: change one variable and keep the old version.
- Treating a world tag as a fine category: sample variation inside the tag before relying on it.
- Ignoring community restrictions: agree use and credit in advance and mark unknowns as pending.
- Treating platform terms as proof of non-infringement: check source, consent and territory separately.

### Related entries

See also: [[glossary:timbre]], [[instrument:voice]].
:::

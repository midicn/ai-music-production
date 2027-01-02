---
id: "localization-and-dubbing"
site: "ai"
cat: "F"
title: "本地化配音"
title_en: "Localization and Dubbing"
summary: "合成配音要过三关，时长、重音、发音，还有授权。"
summary_en: "Synthetic dubbing must pass timing, stress and pronunciation, then consent."
level: standard
tags: ["配音", "本地化", "合成语音", "授权"]
tags_en: ["dubbing", "localization", "synthetic voice", "consent"]
alias: ["配音本地化", "多语版本", "dubbing"]
order: 7
links: ["[[glossary:sync-license]]", "[[glossary:timbre]]"]
instances: []
sources:
  - https://www.wipo.int/
  - https://www.itu.int/
updated: 2027-01-02
example_mode: "references"
example_basis: "本页讨论语种、音素时序与本地化人声，需要查具体模型语种能力及实际语音渲染与母语者审听；无歌词 MIDI 不能验证母语发音、口音、句长或配音时长适配，因此用可核查的适配表、操作步骤与自绘图说明，不以曲目试听或合成音作证据。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
一部片子要做五六个语言版本，合成语音听起来已经很像，但一对口型就露馅。本页不提供曲目试听，而是把时长适配、发音表、母语审听与授权核验写成可复算的步骤，让每个语种都能验收。

## 卡住的地方

中文一句话八个字，英语可能要十二个音节，画面里的嘴还在动。人名、品牌、缩写的读法也常错，观众第一秒就听出来了。判断不能靠「听起来很像」，要靠每句的音节数、时长与母语者结论。

## 背后的原理

配音受三个约束：时长要贴合原声的句子长度，重音要落在原演员的动作上，发音要符合当地习惯。合成语音按文本长度生成，不按画面长度，所以要么语速怪，要么溢出。韵律按标点走，不会因为画面里人物抬手而停顿。音色克隆还牵涉授权，训练数据从哪里来、能不能商用、能不能再训练，都要单独确认。与画面中其他声音的让位关系可对照[互动对白与音乐](../interactive-dialogue/)。

## 上手操作

1. 给配音单独排期，不把它当作翻译的附属品。
2. 先做翻译的时长适配，标出每句字数或音节数。
3. 超出的句子改写，不要靠加速硬塞。
4. 给合成引擎一份发音表，人名、品牌、缩写逐条写清。
5. 需要严格对口型时，用音素对齐工具重排句子，或接受画外音。
6. 让母语者审听发音、语义与自然度，不只是听懂。
7. 合同写清声音授权的范围、期限与是否允许训练。
8. 交付时说明哪些段落是合成的，并附核验记录，见[署名与披露](../attribution-and-disclosure/)。

## 图示：配音授权与验收清单

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

六项逐条核验：用途、素材来源、声音同意、模型条款、署名披露、地域期限。任一未知进入待确认，任一否即阻断。授权清单不构成法律保证；平台许可不等于著作权，也不等于不侵权。工具更替时授权要重新核对，见[退出与迁移](../ai-vendor-exit/)。

## 常见故障定位

- 语速怪或溢出：按文本长度生成，没做时长适配，改写句子而不是加速。
- 口型对不上：画面长度与音节数不匹配，用音素对齐或接受画外音。
- 人名读错：没给引擎发音表，逐条写清人名、品牌、缩写。
- 重音不对：韵律只按标点走，按原演员动作指定重音位置。
- 自己听不出问题：缺母语者审听，找母语者判断发音、语义与自然度。
- 授权未确认就交付：六项中有未知或否，进入待确认或阻断。
- 换工具后沿用旧授权：声源与条款可能不同，重新核验六项。

## 相关条目

进一步对照：[[glossary:sync-license]]、[[glossary:timbre]]。
:::

::: en
One film needs five or six language versions. Synthetic voices already sound close, but the lip sync gives them away. This page offers no track audition. It turns length adaptation, pronunciation lists, native-speaker review and rights checks into reproducible steps, so every language can be accepted.

## Where it snags

A Chinese line of eight characters becomes twelve syllables in English while the mouth on screen is still moving. Names, brands and acronyms are also read wrongly, and the audience hears it in the first second. Judge by each line's syllable count, duration and a native speaker's verdict, not by "it sounds close".

## The principle

Dubbing is bound by three constraints: the length of the original line, the stress that matches the actor's gesture, and pronunciation that fits local usage. A synthetic voice is generated from text length, not picture length, so it either rushes or overruns. Prosody follows punctuation and will not pause because a character raises a hand. Voice cloning also raises consent questions, where the training data came from, whether commercial use is allowed, and whether it may be trained again. For how dialogue yields to music elsewhere in the mix see [interactive dialogue and music](../interactive-dialogue/).

## Walkthrough

1. Schedule dubbing on its own, not as a by-product of translation.
2. Adapt the translation for length first, marking the character or syllable count of each line.
3. Rewrite whatever overruns instead of speeding it up.
4. Give the engine a pronunciation list that spells out every name, brand and acronym.
5. Where lip sync must be tight, use phoneme alignment to reorder the sentence, or accept a voice-over.
6. Have a native speaker review pronunciation, meaning and naturalness, not just intelligibility.
7. Define the scope and term of the voice licence in the contract, including whether training is permitted.
8. State which passages are synthetic in the delivery and attach the check record; see [attribution and disclosure](../attribution-and-disclosure/).

## Diagram: dubbing rights and acceptance checks

```image
{"src":"assets/images/rights-checklist.svg","alt":"用途、素材来源、声音同意、模型条款、署名披露与地域期限六项并列核验，任一未知进入待确认，任一否即阻断。","alt_en":"Six checks cover use, source, voice consent, model terms, credit and territory; any unknown waits and any no blocks release.","caption":"自绘示意图：平台许可不等于著作权，也不等于不侵权。","caption_en":"Original diagram: platform terms are not copyright ownership and not a guarantee of non-infringement.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Run all six checks: purpose, source, voice consent, model terms, credit and territory. Any unknown waits; any no blocks release. The checklist is not legal advice; platform terms are not copyright ownership and not a guarantee of non-infringement. When tools change, re-check consent, see [vendor exit and migration](../ai-vendor-exit/).

## Worked case: adapting three language versions

A ten-second shot has a twelve-character Chinese line and needs English, Japanese and Spanish versions. The adaptation log below is a teaching example; the native speaker's verdict is the authority.

| Language | Syllable mapping of the 12 characters | Adaptation | Lip sync | Native verdict |
|---|---|---|---|---|
| English | 18 syllables | Rewritten to 14, no speed-up | Not fully matched, voice-over used | Pass |
| Japanese | 16 beats | Compressed to 13, stress on the hand raise | Lip sync passes | Pass |
| Spanish | 19 syllables | Reduced to 15, brand name per pronunciation list | Partly matched | Brand reading pending |

Record tool capability in three categories: official statements come from model language documentation, editorial tests come from speech generated by the steps on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made. Check against the [quality checklist](../quality-checklists/) before delivery.

## Troubleshooting

- Odd speed or overrun: generation followed text length, not picture length; rewrite instead of accelerating.
- Lip sync off: syllable count does not match picture length; use phoneme alignment or accept a voice-over.
- Names read wrongly: no pronunciation list; spell out names, brands and acronyms.
- Stress off: prosody followed punctuation; specify stress positions against the actor's gesture.
- You cannot hear the problem: no native review; have a native speaker judge pronunciation, meaning and naturalness.
- Rights unresolved at delivery: an unknown or no in the six checks means wait or block.
- Old consent reused after a tool change: sources and terms differ; re-run all six checks.

### Related entries

See also: [[glossary:sync-license]], [[glossary:timbre]].
:::

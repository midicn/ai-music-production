---
id: "genre-and-reference-words"
site: "ai"
cat: "B"
title: "风格与参考词"
title_en: "Genre Words and References"
summary: "风格词是捷径也是陷阱，参考曲比风格标签更精确。"
summary_en: "Genre words are shortcuts and traps; a reference track is more precise than a genre label."
level: standard
tags: ["风格", "参考", "提示", "描述"]
tags_en: ["genre", "reference", "prompt", "description"]
alias: ["风格词", "参考曲", "genre words", "reference"]
order: 2
links: ["[[glossary:timbre]]", "[[glossary:tempo]]", "[[instrument:piano]]"]
instances: []
sources:
  - https://kb.stability.ai/knowledge-base/stable-audio-3-prompt-guide
  - https://kb.stability.ai/knowledge-base/tips-for-using-the-audio-to-audio-api
updated: 2027-01-02
example_mode: "references"
example_basis: "本页讨论风格语言与参考音频条件，需要依据对应产品输入机制并用真实候选测试；固定曲库 MIDI 未经过提示或条件推理，不能证明词语控制效果。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
“爵士”“电子”“电影感”这类词很好用，但每个词背后是一大片互不相同的音乐。模型对风格词的理解是统计平均，写“爵士”往往得到最典型的那个版本。想要更具体的结果，光靠风格词不够。本页不提供曲目试听或合成音作证据，因为固定曲库 MIDI 未经过提示或条件推理，不能证明词语控制效果；判断只依据产品输入机制、可核查的测试步骤与自绘条件控制流程。

## 问题：风格词为什么既好用又危险

风格词的价值是压缩信息：一个词就能把速度、配器、音色与情绪大致框住，适合定大方向。危险也在这里，一个词覆盖的是一大片互不相同的音乐，模型读到的是统计平均，结果往往是“最典型的那个版本”。想要某些具体细节，例如某种鼓机、某种混响大小，风格词给不了。另一个危险是标签冲突：同时写“爵士”和“金属”，模型会在中间取一个模糊结果，听起来哪边都不像。因此风格词应作为起点而不是终点，真正的精度来自具体描述与合规的参考音频。

## 判断标准：词、描述、参考的层级

风格词适合定大方向，参考曲适合定细节。参考曲能同时传达音色、节奏、混音质感与情绪，但要注意模型是否允许使用受版权保护的参考，以及参考音频涉及的声音授权；平台许可不等于著作权，也不等于不侵权。描述性词语介于两者之间：说清乐器、演奏法与录音响度，比堆风格标签有效。三者的关系是先词、再描述、后参考，逐层收窄，而不是同时堆满。

## 上手操作

1. 先用一个风格词定框，不写第二个互相冲突的风格词。
2. 用两三个具体描述收窄：乐器、演奏法、速度、混响大小、失真程度。
3. 需要特定质感时用参考曲，先核对模型条款与参考素材的声音授权，并记录核验日期。
4. 说明参考的是哪一层：音色、节奏、混音质感或情绪，不让模型自己猜。
5. 把“像某年代的某类唱片”拆成可执行要素：乐器、鼓机、混响大小、失真程度。
6. 生成后写明版本、提示词原文与参考来源，按[过程记录](../documentation-of-process/)存档。
7. 一次只改一个描述变量，用[盲听测试](../blind-listening-tests/)确认改动是否真的可听。
8. 对外披露时按[署名与披露](../attribution-and-disclosure/)记录参考来源与授权状态，不作法律保证。

## 图示：参考音频的条件控制

```image
{"src":"assets/images/reference-audio-conditioning.svg","alt":"参考音频先确认权利和隐私，再分析可借鉴维度，按模型要求输入，生成后比较并记录差异。","alt_en":"Reference audio is cleared for rights and privacy, analysed for transferable traits, submitted in the model's required form, then compared and archived.","caption":"自绘示意图：参考音频是条件，不是复制许可证。","caption_en":"Original diagram: reference audio is a condition, not a copying licence.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 堆多个风格标签：模型取模糊中间值，改为一个风格词加两三个描述。
- 写某年代某唱片但没有拆解：结果不可控，拆成乐器、鼓机、混响与失真四项。
- 用受版权保护的参考却没核对条款：先确认模型输入规则与授权，无法确认就改用描述。
- 参考整首当模板：模型可能带出旋律或人声，注明借鉴层并做盲听对照。
- 一次改多个描述：无法归因，改为一次只改一个变量。
- 把平台许可当版权保证：平台许可不等于著作权，也不等于不侵权；披露与核验见[署名与披露](../attribution-and-disclosure/)。

## 相关条目

进一步对照：[[glossary:timbre]]、[[glossary:tempo]]、[[instrument:piano]]。
:::

::: en
Words like “jazz”, “electronic” or “cinematic” are convenient, but each covers a wide field of very different music. A model reads genre words as statistical averages, so “jazz” tends to return the most typical version. For something specific, genre words are not enough. This page offers no track audition or synthesised sound as evidence, because fixed library MIDI has not gone through prompting or conditioning and cannot prove the effect of word control; the evidence is limited to product input mechanisms, checkable testing steps and an original conditioning diagram.

## The problem: why genre words help and mislead

A genre word compresses information: one term roughly frames tempo, instrumentation, timbre and mood, which is good for setting direction. The danger is the same: one term covers many different kinds of music, the model reads a statistical average, and the result is the most typical version. If you need a specific drum machine or reverb size, genre words cannot supply it. Another danger is conflicting labels: writing “jazz” and “metal” together makes the model settle somewhere vague that sounds like neither. Genre words should therefore be a starting point, not an endpoint; real precision comes from concrete description and lawfully usable reference audio.

## Judging it: words, description, reference

Genre words set direction and references set detail. A reference track conveys timbre, rhythm, mix texture and mood at once, though you must check whether the model accepts copyrighted references and whether the voice rights in the reference are cleared; platform terms are not copyright ownership and not a guarantee of non-infringement. Descriptive language sits between the two: naming instruments, playing techniques and recording character works better than stacking labels. The order is word, then description, then reference, narrowing layer by layer rather than piling everything in at once.

## Walkthrough

1. Frame with one genre word and do not add a second, conflicting genre.
2. Narrow with two or three concrete descriptions: instruments, playing technique, tempo, reverb size, distortion amount.
3. When a specific texture is needed, use a reference only after checking model terms and voice rights, with a verification date recorded.
4. State which layer the reference is for: timbre, rhythm, mix texture or mood; do not let the model guess.
5. Break “like a record from a certain era” into executable parts: instruments, drum machine, reverb size, amount of distortion.
6. After generating, record version, verbatim prompt and reference source with the [process log](../documentation-of-process/).
7. Change one description variable at a time and confirm with a [blind listening test](../blind-listening-tests/) that the change is audible.
8. For public disclosure, record reference source and rights status per [attribution and disclosure](../attribution-and-disclosure/), without offering legal guarantees.

## Diagram: reference audio as a condition

```image
{"src":"assets/images/reference-audio-conditioning.svg","alt":"参考音频先确认权利和隐私，再分析可借鉴维度，按模型要求输入，生成后比较并记录差异。","alt_en":"Reference audio is cleared for rights and privacy, analysed for transferable traits, submitted in the model's required form, then compared and archived.","caption":"自绘示意图：参考音频是条件，不是复制许可证。","caption_en":"Original diagram: reference audio is a condition, not a copying licence.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: from genre word to executable prompt

The target is a “soft electronic piece with a seventies feel”. Step one, frame: keep only “electronic” and drop extra tags such as “cinematic”. Step two, unpack the era into “analogue synth pads, mechanical drum machine, short dense room reverb, light tape saturation”, four executable descriptions. Step three, choose a reference: if the tool's terms allow, upload an authorised clip and state that the borrowed layers are reverb and drum timbre, not melody or the recording itself. Step four, compare: one version with the genre word only, one with the four descriptions, one with the reference added; see which stably approaches the target. Step five, narrow: change only “reverb size” and generate again to confirm the change is audible. Archive all three prompts and reference sources, and write the conclusion as checkable elements rather than “version three is best”.

| Level | Wording | Gives | Limit |
|---|---|---|---|
| Genre word | Electronic | Direction | Statistical average, no detail |
| Description | Analogue synth, drum machine, short reverb, light saturation | Specific timbre and texture | Each item needs verification |
| Reference | Authorised audio plus borrowed-layer note | Overall texture | Bound by terms and rights |

## Troubleshooting

- Stacked genre labels: the model settles on a vague middle; use one genre word plus two or three descriptions.
- An era written without unpacking: results are uncontrollable; break it into instruments, drum machine, reverb and distortion.
- Copyrighted reference used without checking terms: check input rules and rights first; if unclear, use description only.
- A whole reference used as a template: the model may carry over melody or voice; state the borrowed layer and run a blind comparison.
- Several descriptions changed at once: attribution is impossible; change one variable at a time.
- Platform terms treated as a copyright guarantee: platform terms are not copyright ownership and not a guarantee of non-infringement; see [attribution and disclosure](../attribution-and-disclosure/).

### Related entries

See also: [[glossary:timbre]], [[glossary:tempo]], [[instrument:piano]].
:::

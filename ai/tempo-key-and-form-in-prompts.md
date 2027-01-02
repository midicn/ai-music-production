---
id: "tempo-key-and-form-in-prompts"
site: "ai"
cat: "B"
title: "速度、调性与曲式"
title_en: "Tempo, Key and Form"
summary: "速度写数字、调性写名称、曲式写段落，抽象的“起伏”换不来结构。"
summary_en: "Give tempo as a number, key by name and form as sections; abstract words buy no structure."
level: standard
tags: ["速度", "调性", "曲式", "提示"]
tags_en: ["tempo", "key", "form", "prompt"]
alias: ["速度提示", "调性描述", "曲式描述", "tempo in prompts"]
order: 4
links: ["[[glossary:tempo]]", "[[glossary:key]]", "[[glossary:ternary-form]]"]
instances: []
sources:
  - https://stability.ai/guides/stable-audio-3-prompt-guide
  - https://help.suno.com/en/articles/6141505
updated: 2027-01-02
example_mode: "references"
example_basis: "提示中的速度、调性与曲式是待核验的控制目标，需结合平台字段和生成后分析；随意播放同速度曲目无法证明模型遵守了这些约束，方括号也只是变量标记而非通用语法。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
提示里写“有起伏”“有层次”，模型只能给出模糊的变化。速度、调性与曲式是可以写死的三个参数，写清楚它们，结构才有骨架。本页不借某段现成音乐当证据，而是把三个参数写成可检查的字段，并在生成后逐段核对它们是否真的出现。

## 问题：抽象词换不来结构

“有起伏”可以是任何东西：音量变化、配器增减、情绪推进，模型只能猜一个。抽象词并非全无用，但它们适合描述气质，不适合定义结构。速度、调性与曲式不同，它们有明确的写法和检查方法，能把提示从形容词清单变成一份可验收的规格。写不清这三件事，生成结果即使好听，也无法在下一版里复现或微调，因为你不知道模型到底听到了什么。核验只针对生成后的实测，不拿同速度的别的曲子当证明。

## 写法：数字、调名与段落名

速度用数字加单位，如 86 BPM；要变速就写清在哪个段落变、变到多少，别写“渐快”就结束。调性用调名，如 D 小调；需要无调性或调式色彩时明说，不要指望模型从情绪词里猜出来。曲式用段落名，如“前奏八小节、主歌、副歌、间奏、副歌、尾奏”，并说明各段长度与重复关系。段落的情绪变化单独写，别和结构混在一起。方括号只是我们标记变量的写法，不是跨模型通用语法；有的平台需要专门字段，有的把这段文字直接送进模型，两者都要按当前文档核对，并把核验日期写进记录。

## 上手操作

1. 定框架：先定曲式，列出段落名、顺序、小节数与重复关系。
2. 填参数：逐段填速度、调性与接入方式（直接进入、渐强过渡或留白）。
3. 分描述：把情绪、音色、配器写在结构之外，避免一句里塞三类信息。
4. 查字段：确认平台是否有速度／调性／结构字段；有就填字段，没有再把文字写进提示。
5. 分段生成：变速段落最好分段生成，避免模型把速度平均掉。
6. 逐段验收：生成后检查段落是否真的出现，速度是否兑现，缺少哪段就单独补。
7. 记版本：写下模型版本、提示全文、种子与生成时间，方便回退。
8. 单变量改：下一轮只改一个参数，才能判断它造成了什么变化。

## 图示：提示词解剖

```image
{"src":"assets/images/prompt-anatomy.svg","alt":"用途、曲风、配器、速度、结构、人声、制作和排除项组成提示词，生成后按结构、歌词、音质和可编辑性验收。","alt_en":"Purpose, genre, instrumentation, tempo, structure, vocals, production and exclusions form a prompt, followed by structural, lyric, audio and editability checks.","caption":"自绘示意图：方括号是变量标记，不是跨模型通用语法。","caption_en":"Original diagram: brackets mark variables and are not universal model syntax.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 写“起伏”“层次”却期待固定结构：换成段落名与小节数。
- 变速段落被平均掉：分段生成再拼接，参见[速度漂移修复](../tempo-drift-fix/)。
- 调性没兑现：确认平台是否有调性字段；文字提示可能只被当成风格词。
- 段落缺失：逐段核对后单独补那一段，不要整首重抽。
- 把方括号当通用语法：查当前平台文档，按它的字段格式改写。
- 一次改三类参数：改为单变量迭代，否则无法归因。
- 没记模型版本与种子：下一版无法复现，也无法判断是模型更新还是提示改动造成差异。

## 相关条目

进一步对照：[[glossary:tempo]]、[[glossary:key]]、[[glossary:ternary-form]]。
:::

::: en
Prompts that ask for “rise and fall” or “layers” leave the model guessing. Tempo, key and form are three parameters that can simply be stated, and stating them gives structure a skeleton. This page borrows no existing music as evidence; it writes the three parameters as checkable fields and verifies after generation whether each one actually appeared.

## The problem: abstract words buy no structure

“Rise and fall” could mean anything: level changes, orchestration changes, emotional movement. The model has to guess. Abstract words are not useless, but they suit mood, not structure. Tempo, key and form have precise notation and checking methods, turning a prompt from a list of adjectives into a specification you can accept or reject. Without them, a good result cannot be reproduced or adjusted, because you cannot tell what the model heard. Verification concerns the generated output only; other tracks at the same tempo prove nothing.

## How to write: numbers, key names and sections

Give tempo as a number and unit, such as 86 BPM; for a change, say which section moves and to what rather than just “speed up”. Name the key, such as D minor, and state atonality or modal colour explicitly instead of expecting the model to infer it from mood words. Describe form with section names, such as intro of eight bars, verse, chorus, interlude, chorus, outro, plus lengths and repeats. Write emotional change separately from structure. Brackets are our way of marking variables, not universal model syntax: some platforms need dedicated fields, others take the text directly, and both must be checked against current documentation with the verification date recorded.

## Walkthrough

1. Fix the frame: list section names, order, bar counts and repeats first.
2. Fill parameters: per section, write tempo, key and entrance (straight in, crescendo or silence).
3. Separate descriptions: keep mood, timbre and orchestration outside the structure so one sentence carries one kind of information.
4. Check fields: confirm whether the platform offers tempo, key or structure fields; use the fields if present, otherwise put the text in the prompt.
5. Generate sections: generate tempo changes section by section so the model does not average them away.
6. Verify section by section: check that sections and tempos actually appear, and add any missing section separately.
7. Record versions: write down model version, full prompt, seed and generation time for rollback.
8. Change one variable: alter only one parameter next round so you can attribute the effect.

## Diagram: prompt anatomy

```image
{"src":"assets/images/prompt-anatomy.svg","alt":"用途、曲风、配器、速度、结构、人声、制作和排除项组成提示词，生成后按结构、歌词、音质和可编辑性验收。","alt_en":"Purpose, genre, instrumentation, tempo, structure, vocals, production and exclusions form a prompt, followed by structural, lyric, audio and editability checks.","caption":"自绘示意图：方括号是变量标记，不是跨模型通用语法。","caption_en":"Original diagram: brackets mark variables and are not universal model syntax.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: rewriting one prompt

The original prompt is “a warm song with rise and fall”. Rewrite it as: a thirty-second ad cue; tempo 86 BPM throughout; key D minor with the chorus moving to F major; form of eight-bar intro, eight-bar verse, eight-bar chorus and four-bar outro, with the chorus entering through a crescendo from the verse's last bar; piano and strings, no drums; mood written outside the structure, with the verse marked restrained and the chorus open. After generation, check section by section: all 28 bars are present, the first sixteen hold 86 BPM, and the chorus modulates at bar 17. If the model averages the tempo to 84 BPM, generate the chorus separately and splice, recording seed and splice point. Next round change exactly one variable, say the intro from eight bars to four, leaving everything else still.

| Field | Writing | Post-generation check |
|---|---|---|
| Tempo | 86 BPM throughout | First 16 bars on target |
| Key | D minor, chorus to F major | Modulation at bar 17 |
| Form | 8＋8＋8＋4 bars | All four sections present |
| Entrance | Crescendo into chorus | Needs review |
| Model | Version, seed, time | Recorded |

## Troubleshooting

- “Rise and fall” is expected to produce a fixed structure: replace it with section names and bar counts.
- Tempo changes get averaged: generate sections separately and splice; see [fixing tempo drift](../tempo-drift-fix/).
- The key does not materialise: check whether the platform has a key field; text may be treated as a style word.
- A section is missing: verify section by section and add only that section instead of redrawing the whole piece.
- Brackets are treated as universal syntax: check current platform documentation and convert to its field format.
- Three parameters change at once: switch to single-variable iteration so effects can be attributed.
- No model version or seed: the next version cannot be reproduced or distinguished from a model update.

### Related entries

See also: [[glossary:tempo]], [[glossary:key]], [[glossary:ternary-form]].
:::

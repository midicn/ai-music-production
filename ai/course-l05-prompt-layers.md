---
id: "course-l05-prompt-layers"
site: "ai"
cat: "COURSE"
title: "第 5 课 · 提示词解剖"
title_en: "Lesson 5 · Prompt Anatomy"
summary: "把需求写成八层结构，让 AI 听懂你要什么，而不是堆形容词。"
summary_en: "Write needs as eight layers so AI understands, instead of stacking adjectives."
level: "page"
tags: ["课程", "提示词", "八层结构", "写法", "验收"]
tags_en: ["course", "prompt", "eight layers", "writing", "acceptance"]
alias: ["提示词解剖", "八层提示", "course l05"]
order: 5
links: []
sources:
  - https://ai.midicn.com/prompt-anatomy/
  - https://ai.midicn.com/prompt-grammar/
updated: "2026-12-12"
reviewed_on: 2026-12-12
next_review: 2027-06-10
freshness: current
source_level: B
---

::: zh

阶段二开始。前面你学会了选工具、选模型，这一课学**怎么把需求写成 AI 听得懂的指令**——提示词。这是从「会用工具」到「用好工具」的分水岭。核心观念：提示词是**写清任务**，不是堆形容词。

## 这节课你将学到

- 掌握**提示词八层结构**：体裁、情绪、配器、速度调性、结构、参考、排除、验收。
- 理解「先定骨架、再下约束、最后排除」的写法顺序。
- 学会用**单变量实验**验证提示词改动是否有效。
- 完成一个**互动练习**：用提示构建器组装一条完整提示。

## 提示词八层

```image
{"src":"assets/images/course-l05-prompt-layers.svg","alt":"一条完整音乐提示词的八个层次：体裁、情绪、配器、速度调性、结构、参考、排除、验收。","alt_en":"Eight layers of a music prompt: genre, mood, instrumentation, tempo and key, structure, reference, exclusions and acceptance.","caption":"自绘示意图：八层是写全提示的参照框架。","caption_en":"Original diagram: the eight layers are a reference frame for a complete prompt.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

不是每个任务都要写满八层——短任务可以只用前三层。但八层是「写全」的参照，缺哪层心里要有数：

- **① 体裁与风格**：什么类型、什么年代感。参考曲比风格标签更精确。
- **② 情绪与氛围**：想让人感觉到什么。用具体情境替代「好听」「震撼」这种抽象词。
- **③ 配器与角色**：谁在演奏、怎么演奏、占多大比重。说清主次，别全堆满。
- **④ 速度·调性·曲式**：BPM 写数字、调性写名称、曲式写段落。抽象的「起伏」换不来结构。
- **⑤ 结构与小节数**：几段、每段几小节、能量曲线怎么安排。
- **⑥ 参考与条件**：参考音频或旋律条件。分清文字与参考的分工（下一课细讲）。
- **⑦ 排除项**：不要什么往往比要什么更有效。反向提示要具体。
- **⑧ 验收口径**：怎样算合格。生成后逐段核对。

## 写法顺序：先骨架，再约束，最后排除

写的时候，把提示当分句写：先定骨架（①②③④），再下约束（⑤⑥），最后排除（⑦）。验收（⑧）是你自己核对用的，不一定写进提示。顺序对了，AI 才知道先保什么、后让什么。

## 动手：组装一条完整提示

下面这个构建器帮你把八层组装成一条可复制的提示。先看一条**写好的完整示例**（给纪录片做 60 秒铺垫音乐），体会八层怎么落成语句：

> 体裁：纪录片氛围配乐。情绪：沉稳内省、略带悬念，不煽情。配器：弦乐铺底为主、钢琴点缀，无人声无鼓。速度调性：BPM 70、D 小调。结构：intro 8 小节 → A 段铺陈 16 小节 → 收尾 4 小节，能量平稳。参考：BBC 自然纪录片铺垫质感。排除：无鼓点、无突兀转折、无人声。验收：能量不抢对白、段落接缝自然。

注意这条提示**没有堆形容词**（没说「史诗感」「震撼」），每层都是可核对的判据。试着用构建器为另一个任务填一填，填完你会发现，写清八层比写一堆形容词靠谱得多。

```prompt-builder
{"title":"八层提示构建器","title_en":"Eight-layer prompt builder","description":"按八层组装一条可复制的音乐提示；每层对应一个可核对判据，生成后仍须逐段验收。","description_en":"Assemble a copyable music prompt across eight layers; each layer maps to a checkable criterion, and every section still needs acceptance after generation."}
```

## 常见误区

- **「提示词越花哨、形容词越多越好。」** —— 提示词是分句写的任务说明，抽象形容词换不来结构。
- **「一层写不全就随便填。」** —— 缺哪层要心里有数；速度调性曲式不写，结构就守不住。
- **「改提示靠感觉。」** —— 改动是否有效要靠单变量对照记录，不是靠听一遍的感觉（下一课细讲）。

## 深入阅读

- [提示词结构](../prompt-anatomy/) —— 八层提示的完整写法与单变量验收。
- [提示语法与结构标记](../prompt-grammar/) —— 把提示当分句写：先骨架、再约束、最后排除。
- [提示模板](../prompt-templates/) —— 把验证有效的提示存成模板，换素材只改变量。
- [项目需求单](../music-brief-template/) —— 把用途、段落、输入素材与验收写成可复制说明。
- [多语言提示](../prompt-multilingual/) —— 换语言不只是换字幕，声调、重音与音节数都会改变结果。。
- [反向提示](../negative-prompts/) —— 说清不要什么，往往比反复强调要什么更有效。。
- [批量生成与队列](../batch-generation-queue/) —— 把一次性生成变成可排队、可重试、可恢复的批量生产流程。。
- [生成变体](../generation-variants/) —— 保存候选及实际参数，区分可选种子、随机差异与真正的编辑控制。。

## 下一课预告

第 6 课《风格、配器与参考》：深入讲八层里的③⑥——怎么用参考曲替代风格标签，怎么描述配器，以及文字与参考音频怎么分工。

## 本课验收

你能做到这三件事就算过关：① 说出八层的顺序与各自作用；② 为「纪录片铺垫音乐」写出一条含至少五层的提示；③ 完成提示构建器练习并指出哪层最容易被忽略。

## 课程导航

[← 上一课：第 4 课 · 第一段可验证曲](../course-l04-first-track/) · [📋 课程目录](../course-index/) · [下一课：第 6 课 · 风格、配器与参考 →](../course-l06-reference-division/)

## 八层提示中的节奏层

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q e e q q e e q", "bpm": 96, "label": "两小节分句节奏", "label_en": "Two-bar phrase rhythm", "hint": "浏览器合成示意；把节奏层单独写清，避免用形容词代替拍号、速度与重音。", "hint_en": "Browser-synthesised illustration; write the rhythm layer explicitly instead of replacing metre, tempo and accents with adjectives."}
```

:::

::: en

Stage two begins. You have learned to choose tools and models; this lesson teaches **how to write needs as instructions AI understands** — the prompt. This is the watershed from "using tools" to "using tools well". The core idea: a prompt is a **clear task description**, not a pile of adjectives.

## What you will learn in this lesson

- Master the **eight-layer prompt structure**: genre, mood, instrumentation, tempo and key, structure, reference, exclusions, acceptance.
- Understand the writing order: skeleton first, then constraints, then exclusions.
- Learn to verify prompt changes with **single-variable experiments**.
- Complete an **interactive exercise**: assemble a complete prompt with a builder.

## The eight layers

```image
{"src":"assets/images/course-l05-prompt-layers.svg","alt":"Eight layers of a music prompt: genre, mood, instrumentation, tempo and key, structure, reference, exclusions and acceptance.","alt_en":"Eight layers of a music prompt: genre, mood, instrumentation, tempo and key, structure, reference, exclusions and acceptance.","caption":"Original diagram: the eight layers are a reference frame for a complete prompt.","caption_en":"Original diagram: the eight layers are a reference frame for a complete prompt.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Not every task needs all eight layers — short tasks can use just the first three. But the eight layers are the reference for "writing it complete"; know which layer you are missing:

- **① Genre and style.** What type, what era feel. A reference track is more precise than style tags.
- **② Mood and atmosphere.** What you want people to feel. Replace abstract words like "nice" or "epic" with concrete situations.
- **③ Instrumentation and roles.** Who plays, how, and at what weight. Make the hierarchy clear; do not stack everything.
- **④ Tempo, key and form.** BPM as a number, key as a name, form as sections. Abstract "dynamics" cannot replace structure.
- **⑤ Structure and bar counts.** How many sections, bars each, and how the energy curve is arranged.
- **⑥ Reference and conditioning.** Reference audio or melodic conditions. Know the division between text and reference (next lesson).
- **⑦ Exclusions.** What to avoid is often more effective than what to ask for. Negative prompts must be specific.
- **⑧ Acceptance criteria.** What counts as passing. Check section by section after generation.

## Writing order: skeleton, constraints, exclusions

Write the prompt as sentences: fix the skeleton first (①②③④), then set constraints (⑤⑥), then exclude (⑦). Acceptance (⑧) is for your own checking and need not go into the prompt. With the right order, AI knows what to protect first and what to yield later.

## Hands-on: assemble a complete prompt

First look at a **complete written example** (a 60-second documentary underscore) to see how the eight layers become sentences:

> Genre: documentary underscore. Mood: steady and introspective, slightly suspenseful, not sentimental. Instrumentation: strings as the bed with piano accents, no vocals, no drums. Tempo and key: BPM 70, D minor. Structure: intro 8 bars → A-section development 16 bars → outro 4 bars, steady energy. Reference: the texture of a BBC nature-doc underscore. Exclude: no drums, no abrupt turns, no vocals. Acceptance: energy never fights the dialogue, seams feel natural.

Note this prompt **stacks no adjectives** (it never says "epic" or "stunning"); every layer is a checkable criterion. Try the builder for another task; filling it in shows that writing eight clear layers beats a pile of adjectives.

```prompt-builder
{"title":"Eight-layer prompt builder","title_en":"Eight-layer prompt builder","description":"Assemble a copyable music prompt across eight layers; each layer maps to a checkable criterion, and every section still needs acceptance after generation.","description_en":"Assemble a copyable music prompt across eight layers; each layer maps to a checkable criterion, and every section still needs acceptance after generation."}
```

## Common misconceptions

- **"The fancier the prompt, the more adjectives, the better."** — A prompt is a sentence-based task description; abstract adjectives cannot replace structure.
- **"If a layer is unclear, just fill it randomly."** — Know which layer is missing; without tempo, key and form, structure collapses.
- **"Tweak prompts by feel."** — Whether a change works must be recorded through single-variable comparison, not by one listen (next lesson).

## Further reading

- [Prompt Anatomy](../prompt-anatomy/) — the full eight-layer method and single-variable acceptance.
- [Prompt Grammar and Structure Markers](../prompt-grammar/) — write prompts as sentences: skeleton, constraints, exclusions.
- [Prompt Templates](../prompt-templates/) — save proven prompts as templates; change only variables when swapping material.
- [Music Brief Template](../music-brief-template/) — write purpose, sections, input material and acceptance as a copyable spec.
- [Prompting Across Languages](../prompt-multilingual/) — 换语言不只是换字幕，声调、重音与音节数都会改变结果。.
- [Negative Prompts](../negative-prompts/) — 说清不要什么，往往比反复强调要什么更有效。.
- [Batch Generation and Queues](../batch-generation-queue/) — 把一次性生成变成可排队、可重试、可恢复的批量生产流程。.
- [Generating Variants](../generation-variants/) — 保存候选及实际参数，区分可选种子、随机差异与真正的编辑控制。.

## Next lesson preview

Lesson 6, "Style, Instrumentation and Reference": a deep dive into layers ③ and ⑥ — how to replace style tags with reference tracks, how to describe instrumentation, and how text and reference audio divide the work.

## Lesson check

You pass if you can do three things: ① state the order and role of the eight layers; ② write a prompt with at least five layers for "documentary underscore"; ③ complete the builder exercise and point out the most easily overlooked layer.

## Course navigation

[← Previous: Lesson 4 · First Verifiable Track](../course-l04-first-track/) · [📋 Catalogue](../course-index/) · [Next: Lesson 6 · Style, Instrumentation and Reference →](../course-l06-reference-division/)

## The rhythm layer in an eight-layer prompt

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q e e q q e e q", "bpm": 96, "label": "两小节分句节奏", "label_en": "Two-bar phrase rhythm", "hint": "浏览器合成示意；把节奏层单独写清，避免用形容词代替拍号、速度与重音。", "hint_en": "Browser-synthesised illustration; write the rhythm layer explicitly instead of replacing metre, tempo and accents with adjectives."}
```

:::
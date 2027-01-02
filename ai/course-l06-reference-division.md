---
id: "course-l06-reference-division"
site: "ai"
cat: "COURSE"
title: "第 6 课 · 风格、配器与参考"
title_en: "Lesson 6 · Style, Instrumentation and Reference"
summary: "用参考曲替代风格标签，文字定骨架、参考音频给质感。"
summary_en: "Replace style tags with reference tracks: text sets the skeleton, reference adds texture."
level: "page"
tags: ["课程", "参考音频", "配器", "风格", "分工"]
tags_en: ["course", "reference audio", "instrumentation", "style", "division"]
alias: ["风格配器与参考", "参考音频分工", "course l06"]
order: 6
links: []
sources:
  - https://ai.midicn.com/genre-and-reference-words/
  - https://ai.midicn.com/reference-audio-conditioning/
updated: 2027-01-02
reviewed_on: 2026-12-12
next_review: 2027-06-10
freshness: current
source_level: B
content_type: article
---

::: zh
上一课你学了八层结构。这一课深入其中两层——③配器与⑥参考，因为它们最容易写错。核心观念：**风格标签是捷径也是陷阱，参考曲比风格标签更精确；文字和参考音频各管一摊。**

## 这节课你将学到

- 理解为什么**参考曲比风格标签更精确**，以及风格词的陷阱。
- 学会**描述配器**：谁在演奏、怎么演奏、占多大比重。
- 分清**文字与参考音频的分工**：各擅长控制什么。
- 完成一个 **A/B 对照练习**：判断参考音频到底改变了什么。

## 风格标签是捷径也是陷阱

「来点史诗感的」「加点中国风」——这种风格标签写起来快，但你有没有想过：每个模型对它们的理解不一样，你根本没法核对。「参考一首具体的曲子」反而更精确：它把抽象形容词换成了可听的对象。

但参考曲有代价：它会**把参考曲的权利一起带进来**。用别人的歌当参考前，先想清输出用途与授权边界。

## 文字 vs 参考音频：各管一摊

```image
{"src":"assets/images/course-l06-reference-division.svg","alt":"文字描述与参考音频各自擅长控制什么，以及两者如何分工配合。","alt_en":"What text and reference audio each control well, and how they divide the work.","caption":"自绘示意图：文字定骨架，参考音频给质感。","caption_en":"Original diagram: text sets the skeleton, reference audio adds texture.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**文字擅长**：体裁、情绪、配器角色、速度调性曲式、排除项。这些是「骨架」，能写成明确判据。

**参考音频擅长**：音色质感、演奏风格、律动与微差。这些是「质感」，文字很难精确描述，但一段参考音频能直接传给模型。

**配合方式**：用文字定骨架（结构、速度、排除），用参考音频给质感（音色、律动）。两者映射到工具的实际输入——别预设万能控制，不同工具对参考音频的用法不同。

## 描述配器：说清主次

「配器丰富」没用。要写清：谁在演奏、怎么演奏、占多大比重。主次不分，AI 会把所有乐器堆满，糊成一团。看一组对比：

>  **坏描述**：「配器丰富，有气势。」——AI 不知道谁主谁次，只能把所有乐器堆满。
>
>  **好描述**：「弦乐组铺底占 60%（长音、弱奏），钢琴奏主旋律占 30%（中音区、清晰），木管点缀占 10%（句尾呼应），鼓组不进。」——每个乐器有角色、有比重、有进出不进。

好描述的三个要素：**谁在演奏**（乐器）、**怎么演奏**（奏法/音区）、**占多大比重**（主次/进退）。写配器时对照这三条，就不会糊。

## 动手：听配器——同一句旋律，两种配器

配器描述要「说清主次」，光看文字没感觉，听一下就有了。下面这个练习用**同一句旋律**配两种音色：先听弦乐铺底（合成近似），再听 GM 真实弦乐采样——体会「配器不同，质感完全不同」。这就是为什么「配器丰富」没用、要写清「谁在演奏、占多大比重」。真实练习时，固定提示与种子，只换参考音频或配器描述，对比两版差别（第 7 课单变量思想的第一次接触）。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","A4","G4","E4","D4","C4"],"label":"配器对照：同一句旋律的弦乐铺底","label_en":"Instrumentation contrast: the same melody as a string pad","hint":"浏览器合成示意（先听合成近似，再听 GM 弦乐采样）；真实练习请固定提示与种子，只换配器或参考音频，对比两版差别。","hint_en":"A browser-synthesized sketch (hear the synth approximation first, then the GM string sample); in the real exercise, fix prompt and seed, swap only the instrumentation or reference, and compare the two."}
```

## 常见误区

- **「风格标签写得越多越准。」** —— 标签是捷径，每个模型理解不同，无法核对；参考曲更精确。
- **「参考音频随便用，反正只是参考。」** —— 参考曲会带走权利，商用前必清授权边界。
- **「文字和参考音频谁强用谁。」** —— 各管一摊：文字定骨架，参考给质感，混用才有效。

## 深入阅读

- [风格与参考词](../genre-and-reference-words/) —— 风格词是捷径也是陷阱，参考曲比标签精确。
- [描述配器](../describing-instrumentation/) —— 说清谁在演奏、怎么演奏、占多大比重。
- [参考音频与文字的分工](../reference-vs-description/) —— 把文字与参考分别映射到工具的实际输入。
- [参考音频条件](../reference-audio-conditioning/) —— 分清旋律条件、音频变换与风格参考。
- [风格模仿](../style-mimicry/) —— 学一种手法可以，借一个在世者的名字卖钱要另说。。
- [局部重绘与编辑](../inpainting-and-editing/) —— 只重做一小节而不是整段，难的不是生成，是把接缝藏好。。
- [续写与接续](../extending-and-continuing/) —— 续写的难点不在第一个音，而在八小节之后往哪里去。
- [和弦锁定](../chord-lock/) —— 用级数锁走向，用低音核对转位，锁太死会压扁旋律。

## 下一课预告

第 7 课《迭代修改与单变量实验》：学「一次只改一个变量」的迭代法——这是让提示词改动可判断、可回溯的核心方法。

## 本课验收

你能做到这三件事就算过关：① 解释为什么参考曲比风格标签精确、代价是什么；② 把「配器丰富」改写成一句主次分明的配器描述；③ 完成 A/B 对照练习并说出参考音频改变了什么。

## 课程导航

[← 上一课：第 5 课 · 提示词解剖](../course-l05-prompt-layers/) · [📋 课程目录](../course-index/) · [下一课：第 7 课 · 迭代修改与单变量实验 →](../course-l07-iteration-loop/)
:::

::: en
The last lesson taught you the eight-layer structure. This one goes deep into two of them — ③ instrumentation and ⑥ reference — because they are the easiest to get wrong. The core idea: **style tags are a shortcut and a trap; a reference track is more precise than style tags; text and reference audio each control what they are good at.**

## What you will learn in this lesson

- Understand why **a reference track is more precise than style tags**, and the trap of style words.
- Learn to **describe instrumentation**: who plays, how, and at what weight.
- Tell apart the **division between text and reference audio**: what each controls well.
- Complete an **A/B comparison exercise**: judge what the reference audio actually changed.

## Style tags are a shortcut and a trap

"Make it epic", "add some Chinese flavor" — these style tags are quick to write, but every model understands them differently, and you cannot verify them. "Reference a specific track" is more precise: it turns an abstract adjective into a listenable object.

But reference tracks have a cost: they **bring the reference's rights along**. Before using someone else's song as reference, think through the output's use and licensing boundary.

## Text vs reference audio: each controls its own domain

```image
{"src":"assets/images/course-l06-reference-division.svg","alt":"What text and reference audio each control well, and how they divide the work.","alt_en":"What text and reference audio each control well, and how they divide the work.","caption":"Original diagram: text sets the skeleton, reference audio adds texture.","caption_en":"Original diagram: text sets the skeleton, reference audio adds texture.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**Text is good at**: genre, mood, instrumentation roles, tempo, key, form, exclusions. These are the "skeleton", writable as clear criteria.

**Reference audio is good at**: timbral texture, performance style, groove and micro-variation. These are the "texture", hard to describe precisely in words, but a reference clip can pass them straight to the model.

**How they work together**: use text to set the skeleton (structure, tempo, exclusions) and reference audio to add texture (timbre, groove). Map both to the tool's actual input — do not assume universal control; different tools use reference audio differently.

## Describing instrumentation: make the hierarchy clear

"Rich instrumentation" is useless. Write who plays, how, and at what weight. Without a clear hierarchy, AI stacks every instrument and it turns to mush. Compare a pair:

>  **Bad**: "Rich instrumentation, powerful." — AI cannot tell lead from backup, so it stacks everything.
>
>  **Good**: "Strings as the bed at 60% (sustained, soft), piano as lead at 30% (mid register, clear), woodwind accents at 10% (answering at phrase ends), no drums." — every instrument has a role, a weight, an enter-or-exit.

Three elements of a good description: **who plays** (instrument), **how** (technique/register), **at what weight** (hierarchy/enter-exit). Check these three and you will not turn to mush.

## Hands-on: hear the instrumentation — one melody, two arrangements

Describing instrumentation as "who plays and at what weight" is hard to feel from text alone; one listen makes it click. This exercise plays the **same melody** with two timbres: first a string pad (synth approximation), then the GM real string sample — feel how "different instrumentation, completely different texture". That is why "rich arrangement" is useless and you must write "who plays, at what weight". In the real exercise, fix the prompt and seed, swap only the reference audio or instrumentation description, and compare the two versions (your first contact with the single-variable idea lesson 7 details).

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","A4","G4","E4","D4","C4"],"label":"Instrumentation contrast: the same melody as a string pad","label_en":"Instrumentation contrast: the same melody as a string pad","hint":"A browser-synthesized sketch (hear the synth approximation first, then the GM string sample); in the real exercise, fix prompt and seed, swap only the instrumentation or reference, and compare the two.","hint_en":"A browser-synthesized sketch (hear the synth approximation first, then the GM string sample); in the real exercise, fix prompt and seed, swap only the instrumentation or reference, and compare the two."}
```

## Common misconceptions

- **"The more style tags, the more precise."** — Tags are a shortcut; every model understands them differently and they cannot be verified; a reference track is more precise.
- **"Reference audio is free to use, it is only a reference."** — A reference carries rights; clear the licensing boundary before commercial use.
- **"Use whichever of text or reference is stronger."** — Each controls its own domain: text sets the skeleton, reference adds texture; mixing them is what works.

## Further reading

- [Genre and Reference Words](../genre-and-reference-words/) — style words are a shortcut and a trap; a reference track beats tags.
- [Describing Instrumentation](../describing-instrumentation/) — write who plays, how, and at what weight.
- [Reference vs Description](../reference-vs-description/) — map text and reference to the tool's actual input.
- [Reference Audio Conditioning](../reference-audio-conditioning/) — tell apart melodic conditioning, audio transformation and style reference.
- [Style Mimicry](../style-mimicry/) — 学一种手法可以，借一个在世者的名字卖钱要另说。.
- [Inpainting and Editing](../inpainting-and-editing/) — 只重做一小节而不是整段，难的不是生成，是把接缝藏好。.
- [Extending and Continuing](../extending-and-continuing/) — 续写的难点不在第一个音，而在八小节之后往哪里去.
- [Locking Harmony](../chord-lock/) — 用级数锁走向，用低音核对转位，锁太死会压扁旋律.

## Next lesson preview

Lesson 7, "Iterative Refinement and Single-Variable Experiments": learn the "change one variable at a time" iteration method — the core technique that makes prompt changes judgeable and traceable.

## Lesson check

You pass if you can do three things: ① explain why a reference track beats style tags and what it costs; ② rewrite "rich instrumentation" into a sentence with a clear hierarchy; ③ complete the A/B exercise and state what the reference audio changed.

## Course navigation

[← Previous: Lesson 5 · Prompt Anatomy](../course-l05-prompt-layers/) · [📋 Catalogue](../course-index/) · [Next: Lesson 7 · Iterative Refinement and Single-Variable Experiments →](../course-l07-iteration-loop/)
:::

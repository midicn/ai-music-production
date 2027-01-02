---
id: "course-l01-what-ai-music-is"
site: "ai"
cat: "COURSE"
title: "第 1 课 · AI 做音乐是什么"
title_en: "Lesson 1 · What AI Music Is"
summary: "从零起步：分清 AI 做音乐的三条路线与核心术语。"
summary_en: "Start from zero: the three routes of AI music and its core terms."
level: "page"
tags: ["课程", "入门", "能力边界", "术语", "路线"]
tags_en: ["course", "beginner", "capability boundary", "terminology", "routes"]
alias: ["AI 音乐第一课", "从零起步", "course l01"]
order: 1
links: []
sources:
  - https://help.suno.com/en/
  - https://stability.ai/guides/stable-audio-3-prompt-guide
  - https://github.com/facebookresearch/audiocraft
updated: 2027-01-02
reviewed_on: 2026-12-12
next_review: 2027-06-10
freshness: current
source_level: B
content_type: article
---

::: zh
欢迎来到 AI 音乐课。这门课从零起步：你不需要任何编程或乐理基础，只要带着一段「想做点什么音乐」的念头。第一课我们不急着打开工具，先建立一张地图——**AI 到底能帮你做什么，分几条路，每条路产出什么**。这张地图会让你后面每一课都不迷路。

## 这节课你将学到

- 说出 AI 做音乐的**三条路线**：生成音频、生成 MIDI、辅助工具，以及各自的产出物。
- 认出**五个核心术语**：生成、采样、种子、提示词、分轨——它们会贯穿整门课。
- 理解为什么**权利意识从第一课就要有**，而不是等做完了才补。
- 完成一个**听辨练习**：用耳朵区分「浏览器合成示意」和「真实音乐」的差别。

## 先建立框架：三条路线

很多人以为「用 AI 做音乐」就是打开一个网站、输入一句话、等它吐出一首歌。嘿，那只是其中一条路。完整地说，AI 帮你做音乐有三条路线，产出物完全不同：

```image
{"src":"assets/images/course-l01-three-routes.svg","alt":"从一句需求出发分成三条路线：生成音频得到成品、生成 MIDI 得到可编辑音符、辅助工具帮你做某一环节。","alt_en":"From a one-line brief, three routes: generating audio yields a finished piece, generating MIDI yields editable notes, assistive tools help with one stage.","caption":"自绘示意图：三条路线的产出物与可控性不同。","caption_en":"Original diagram: the three routes differ in output and controllability.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**路线一 · 生成音频**：你给一段文字或一首参考曲，AI 直接产出一整段能听的成品（WAV/MP3）。优点是快、门槛低；缺点是可控性低——你没法精确指定「第 24 秒必须有一个鼓点」，只能多生成几版靠耳朵筛。适合快速出 demo、提案、氛围样片。

**路线二 · 生成 MIDI**：AI 产出的不是声音，而是**音符数据**（MIDI 文件）。每个音的音高、时长、力度都能改，可以拖进 DAW 逐音编辑。可控性高，但要自己找音色、自己编曲。适合要精确控制、要交付工程文件的场景。

**路线三 · 辅助工具**：AI 不替你做整首曲子，而是帮你做**某一个环节**——把人声和伴奏分开（分轨）、修走音、自动母带、把录音转成谱。主体仍然是你，AI 是加速器。适合已有素材、要提质或提效。

这三条路线不是互相排斥的，一个真实项目常常混着用：先用路线一出情绪参考，再用路线二重建可编辑的骨架，最后用路线三做分轨和母带。

## 五个核心术语

| 术语 | 一句话解释 | 你会在哪里用到 |
|---|---|---|
| **生成** | AI 按概率采样产出内容，不是固定输出 | 所有路线的底层机制 |
| **提示词** | 你写给 AI 的指令，决定它生成什么 | 路线一、二的输入 |
| **种子** | 控制生成随机性的数值，同种子倾向同结果 | 想复现某次生成时 |
| **分轨** | 把混好的成品拆成人声/鼓/贝斯等单独轨 | 路线三、混音阶段 |
| **采样** | 录制的真实声音片段，或生成式模型的取样过程 | 音色与节奏制作 |

这五个词会在这门课里反复出现。现在不用背，混个脸熟即可——后面每课都会具体用到。完整的术语地图见深入阅读里的[AI 音乐术语地图](../ai-music-literacy-map/)。

## 动手：第一个听辨练习

在学任何工具之前，先练耳朵。下面这段是**浏览器合成的节奏示意**——它不是 AI 模型生成的音乐，只是让你听清「机器能稳定产出什么」。注意听：它的节奏是否每次都一样？这种「稳定」是机器合成的特点，也是后面你要学会判断的东西。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":100,"label":"合成节奏示意：四分音符稳定循环","label_en":"Synthesized rhythm: steady quarter-note loop","hint":"浏览器合成示意；不是模型输出。留意它的稳定与单调——真实音乐会有呼吸与微差。","hint_en":"A browser-synthesized exercise, not model output. Notice its steadiness and monotony — real music breathes and varies."}
```

听完之后问自己三个问题：这段节奏给你什么情绪？它和真实乐队演奏差在哪？如果让你用它做广告背景乐，还缺什么？这三个问题，就是这门课要带你逐步解决的。

## 为什么权利意识从第一课就要有

这是很多教程会跳过、但我们偏要放在第一课讲的点：**AI 生成的音乐，权利不是天然的**。

- 你用的模型学过什么数据？这决定你能拿输出做什么（商用还是仅个人）。
- 你克隆了谁的声音？声音可能指向具体的人，用之前要有同意。
- 你的输出要不要署名、要不要披露是 AI 做的？

这些不是法务才关心的事。从第一课就养成「先想清用途和权利」的习惯，你后面做的每一版东西才敢交付、敢发布。权利核验的具体做法，第 13、14 课会专门讲，现在先记住一句话：**能听 ≠ 能用，好听 ≠ 能交付**。

## 常见误区

- **「打开一个网站生成一首歌就是 AI 做音乐的全部。」** —— 那只是三条路线之一，而且可控性最低的那条。真实项目常要混用三条路线。
- **「提示词写得越花哨，生成越好。」** —— 提示词是写清任务，不是堆形容词。第 5 课会教你八层结构。
- **「权利是做完之后的事。」** —— 权利决定你能不能用、能不能交付，必须从选路线时就想。

## 深入阅读

这几篇是这门课第 1 课的「教材」，建议按顺序读：

- [AI 音乐能力边界](../ai-music-capability-boundary/) —— 什么时候**不该**用 AI，比什么时候该用更重要。
- [概率生成基础](../probabilistic-generation-basics/) —— 为什么 AI 生成是「采样」而不是「固定输出」，种子和参数到底控制什么。
- [AI 音乐术语地图](../ai-music-literacy-map/) —— 把本课的五个术语扩展到完整词汇表，按需求到交付的流程分组。
- [何时不该用 AI](../concept-when-not-to-use/) —— 「不用 AI」也是一种生产决定，六道闸门帮你判断。

## 下一课预告

第 2 课《工具地图与选型方法》：我们会画一张完整的工具地图，让你面对一个具体需求（比如「做一条 30 秒广告」）时，能说出该选哪两个候选工具、为什么。

## 本课验收

你能做到这三件事，就算过关：① 不看资料说出三条路线及各自产出物；② 认出五个核心术语并各用一句话解释；③ 完成听辨练习并回答那三个问题。做到这些，你就有了这门课的第一张地图。

## 课程导航

[📋 课程目录](../course-index/) · [下一课：第 2 课 · 工具地图与选型方法 →](../course-l02-tool-selection/)
:::

::: en
Welcome to the AI music course. This course starts from zero: you need no programming or music-theory background, only the idea that you want to make some music. In the first lesson we do not rush to open a tool. We first build a map — **what AI can actually do for you, how many routes there are, and what each route produces**. This map keeps you from getting lost in every lesson that follows.

## What you will learn in this lesson

- Name the **three routes** of AI music — generating audio, generating MIDI, and assistive tools — and what each produces.
- Recognize **five core terms**: generation, sampling, seed, prompt, and stems — they run through the whole course.
- Understand why **rights awareness starts in lesson one**, not as an afterthought.
- Complete a **listening exercise**: use your ears to tell a browser-synthesized sketch apart from real music.

## Build the framework first: three routes

Many people think "making music with AI" means opening a website, typing one sentence, and waiting for a song. That is only one route. Fully speaking, AI helps you make music along three routes, and their outputs are completely different:

```image
{"src":"assets/images/course-l01-three-routes.svg","alt":"From a one-line brief, three routes: generating audio yields a finished piece, generating MIDI yields editable notes, assistive tools help with one stage.","alt_en":"From a one-line brief, three routes: generating audio yields a finished piece, generating MIDI yields editable notes, assistive tools help with one stage.","caption":"Original diagram: the three routes differ in output and controllability.","caption_en":"Original diagram: the three routes differ in output and controllability.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**Route one · generating audio.** You give a line of text or a reference track, and AI produces a whole listenable piece (WAV/MP3). It is fast and has a low barrier, but controllability is low — you cannot specify "a drum hit exactly at second 24"; you generate several versions and pick by ear. Good for quick demos, pitches, and mood sketches.

**Route two · generating MIDI.** What AI produces is not sound but **note data** (a MIDI file). Every note's pitch, duration, and velocity can be edited, and you can drag it into a DAW to edit note by note. Controllability is high, but you must find timbres and arrange yourself. Good when you need precise control or must deliver a project file.

**Route three · assistive tools.** AI does not make the whole song for you; it helps with **one stage** — splitting vocals from accompaniment (stem separation), fixing pitch, auto-mastering, transcribing a recording into notation. You remain in charge; AI is the accelerator. Good when you already have material and want better quality or speed.

These three routes are not mutually exclusive. A real project often mixes them: use route one for an emotional reference, then route two to rebuild an editable skeleton, then route three for stems and mastering.

## Five core terms

| Term | One-line explanation | Where you will use it |
|---|---|---|
| **Generation** | AI samples by probability; output is not fixed | The underlying mechanism of all routes |
| **Prompt** | The instruction you write to decide what AI generates | Input for routes one and two |
| **Seed** | A number controlling randomness; same seed tends to give same result | When you want to reproduce a generation |
| **Stems** | Splitting a finished mix into separate vocal/drum/bass tracks | Route three and the mixing stage |
| **Sampling** | Recorded real sound snippets, or the sampling process of a generative model | Timbre and rhythm work |

These five words reappear throughout the course. Do not memorize them now; just get familiar — every later lesson uses them concretely. The full terminology map is in the further reading, [AI Music Literacy Map](../ai-music-literacy-map/).

## Hands-on: your first listening exercise

Before learning any tool, train your ear. The following is a **browser-synthesized rhythm sketch** — it is not AI-model music, only a way to hear "what a machine produces stably". Listen: is its rhythm the same every time? This "steadiness" is a feature of machine synthesis, and also something you will learn to judge later.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":100,"label":"Synthesized rhythm: steady quarter-note loop","label_en":"Synthesized rhythm: steady quarter-note loop","hint":"A browser-synthesized exercise, not model output. Notice its steadiness and monotony — real music breathes and varies.","hint_en":"A browser-synthesized exercise, not model output. Notice its steadiness and monotony — real music breathes and varies."}
```

After listening, ask yourself three questions: what mood does this rhythm give you? Where does it differ from a real band playing? If you used it as ad background music, what would be missing? These three questions are what the course walks you through step by step.

## Why rights awareness starts in lesson one

This is a point many tutorials skip, but we put it in lesson one on purpose: **rights in AI-generated music are not automatic**.

- What data did the model you use learn from? This decides what you can do with the output (commercial or personal only).
- Whose voice did you clone? A voice can point to a specific person; you need consent before using it.
- Does your output need attribution or disclosure that it was made by AI?

These are not things only lawyers care about. Building the habit of "thinking through use and rights" from lesson one means every version you make later can be delivered and published with confidence. The concrete method for rights verification is covered in lessons 13 and 14; for now remember one line: **listenability ≠ usability, and pleasant ≠ deliverable**.

## Common misconceptions

- **"Opening a website and generating a song is all there is to AI music."** — That is only one route, and the least controllable one. Real projects often mix all three.
- **"The fancier the prompt, the better the generation."** — A prompt is a clear task description, not a pile of adjectives. Lesson 5 teaches the eight-layer structure.
- **"Rights are an afterthought."** — Rights decide whether you can use and deliver it, so think of them when choosing the route.

## Further reading

These are the "textbooks" for lesson one; read them in order:

- [Capability Boundaries of AI Music](../ai-music-capability-boundary/) — when **not** to use AI matters more than when to.
- [Probabilistic Generation Basics](../probabilistic-generation-basics/) — why AI generation is "sampling" not "fixed output", and what seeds and parameters really control.
- [AI Music Literacy Map](../ai-music-literacy-map/) — expands this lesson's five terms into a full vocabulary, grouped from need to delivery.
- [When Not to Use AI](../concept-when-not-to-use/) — "not using AI" is also a production decision; six gates help you judge.

## Next lesson preview

Lesson 2, "Tool Map and Selection Method": we draw a complete tool map so that, facing a concrete need (say, "make a 30-second ad"), you can name which two candidate tools to pick and why.

## Lesson check

You pass this lesson if you can do three things: ① name the three routes and their outputs without notes; ② recognize the five core terms and explain each in one sentence; ③ complete the listening exercise and answer the three questions. Do these and you have the first map of the course.

## Course navigation

[📋 Catalogue](../course-index/) · [Next: Lesson 2 · Tool Map and Selection Method →](../course-l02-tool-selection/)
:::

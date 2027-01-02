---
id: "course-l08-structure-control"
site: "ai"
cat: "COURSE"
title: "第 8 课 · 结构控制：分段生成与曲式"
title_en: "Lesson 8 · Structure Control: Segmented Generation and Form"
summary: "长曲靠分段：能量曲线、小节数、逐段验收，结构是设计出来的。"
summary_en: "Long pieces are segmented: energy curve, bar counts, per-section checks — structure is designed."
level: "page"
tags: ["课程", "结构", "分段生成", "曲式", "能量曲线"]
tags_en: ["course", "structure", "segmented generation", "form", "energy curve"]
alias: ["结构控制", "分段生成", "course l08"]
order: 8
links: []
sources:
  - https://ai.midicn.com/structure-control/
  - https://ai.midicn.com/section-by-section-generation/
updated: 2027-01-02
reviewed_on: 2026-12-12
next_review: 2027-06-10
freshness: current
source_level: B
content_type: article
---

::: zh
阶段二收官课。前面你学了写提示、用参考、迭代修改。这一课解决一个更难的问题：**长曲子怎么守住结构。** 核心观念：长曲难以一次生成，**分段写提示、再缝合，结构才守得住**——结构是设计出来的，不是指望出来的。

## 这节课你将学到

- 理解为什么**长曲一次生成会散掉**，必须分段。
- 掌握**能量曲线设计**：intro → A → B → 副歌 → 收尾的起伏安排。
- 学会**逐段生成与验收**：每段独立提示、共享速度调性、检查接缝。
- 完成一个**分段结构练习**：设计一段 32 小节的能量曲线。

## 先画能量曲线

```image
{"src":"assets/images/course-l08-structure-control.svg","alt":"长曲分段生成的流程：设计能量曲线、逐段写提示、生成各段、检查接缝、拼接成长曲。","alt_en":"Segmented generation for long pieces: design the energy curve, write per-section prompts, generate, check seams and stitch.","caption":"自绘示意图：结构是设计出来的。","caption_en":"Original diagram: structure is designed, not hoped for.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

动手生成前，先别急着抽卡，画一张整首曲的能量曲线：intro 低 → A 段铺陈 → B 段抬升 → 副歌峰值 → 收尾回落。每段的小节数与进入退出动作先定好。这张曲线就是你的结构骨架——没有它，AI 生成的段落会各走各的，拼起来散架。

## 分段生成：每段独立提示

常见流行结构可以作为起点（不是教条）：

| 段 | 小节数 | 作用 |
|---|---|---|
| Intro | 4-8 | 低能量铺底，定调性与速度 |
| A 段 | 8-16 | 主题铺陈，动机第一次出现 |
| B 段/预副歌 | 8 | 能量抬升，为副歌蓄势 |
| 副歌 | 8-16 | 峰值、最抓耳，动机重复+强化 |
| 收尾 | 4-8 | 回落、解决 |

每段写**独立提示**，但共享速度、调性与小节边界——这三样是段与段能接上的前提。逐段生成，不要指望一次出整首。

## 接缝是难点

分段生成的难处不在生成，在**缝合**。每段生成后要检查接缝：节奏接不接得上、能量断不断档、调性有没有漂。遇到速度漂移，先分清是**拼接错位**还是**演奏伸缩**——前者要对齐时间，后者要考虑拉伸还是重生成。

## 动手：听和声起伏——结构骨架的听觉版

能量曲线不只是小节数，更是和声的张弛。下面这个练习播放一段经典和声进行（I–V–vi–IV，流行歌最常用的走向）：听每个和弦的「稳定—张力—解决」，体会副歌为什么放在张力最强的地方。试着为一段 32 小节的曲子分配能量：intro 几小节、A 段几小节、副歌放哪、收尾怎么落——把小节数写下来，这就是你的第一段结构骨架。真实作业时，你会为每一段写独立提示。

```audiolab
{"type":"progression","key":"C4","degrees":["I","V","vi","IV"],"beat":0.9,"label":"和声起伏：I–V–vi–IV 经典进行","label_en":"Harmonic arc: the classic I–V–vi–IV progression","hint":"浏览器合成示意；听每个和弦的稳定与张力，体会副歌为何放在张力最强处。真实练习请先画能量曲线、分配小节数，再为每段写独立提示并检查接缝。","hint_en":"A browser-synthesized sketch; hear each chord's stability and tension, and why the chorus sits where tension peaks. In the real exercise, draw the energy curve, assign bar counts, write per-section prompts and check seams."}
```

## 常见误区

- **「想一口气生成整首，省事。」** —— 长曲一次生成守不住结构；分段写提示、逐段验收才立得住。
- **「每段提示各写各的，不用对齐。」** —— 段与段要共享速度、调性、小节边界，否则接不上。
- **「接缝出问题就整段重生成。」** —— 先分清是拼接错位还是演奏伸缩，再决定对齐、拉伸还是重生成。

## 深入阅读

- [段落结构控制](../structure-control/) —— 用小节数、进入退出、能量曲线和动机重复设计结构。
- [分段生成](../section-by-section-generation/) —— 长曲难以一次生成，分段写提示、再缝合。
- [速度、调性与曲式](../tempo-key-and-form-in-prompts/) —— 速度写数字、调性写名称、曲式写段落。
- [速度漂移修复](../tempo-drift-fix/) —— 先分清拼接错位与演奏伸缩，再决定拉伸还是重生成。
- [编曲控制](../arrangement-control/) —— 密度靠分配音区与角色，不靠一层层往上加。
- [和声控制](../harmony-control/) —— 把和弦走向写清楚，用低音与转位逐小节核对生成结果。。
- [旋律控制](../melody-control/) —— 哼唱给轮廓，MIDI 给音符，参考音频会把风格一起借来。
- [节奏控制](../rhythm-control/) —— 律动靠重音与微差，量化网格会把它压成直尺。

## 下一课预告

阶段二到此结束。第 9 课进入阶段三《导入 DAW 与 MIDI 编辑》：把生成结果拖进宿主工程，学 MIDI 后期编辑与量化——从「生成音频」走向「做能改的工程」。

## 本课验收

你能做到这三件事就算过关：① 解释为什么长曲必须分段生成；② 为一段 32 小节的曲子画出能量曲线并分配小节数；③ 说出段与段要共享哪三样才能接上。

## 课程导航

[← 上一课：第 7 课 · 迭代修改与单变量实验](../course-l07-iteration-loop/) · [📋 课程目录](../course-index/) · [下一课：第 9 课 · 导入 DAW 与 MIDI 编辑 →](../course-l09-daw-import/)
:::

::: en
The closing lesson of stage two. You have learned to write prompts, use references and iterate. This one tackles a harder problem: **how to hold structure in a long piece.** The core idea: long pieces are hard to generate in one pass; **write per-section prompts and stitch them, and only then does structure hold** — structure is designed, not hoped for.

## What you will learn in this lesson

- Understand why **a long piece generated in one pass falls apart** and must be segmented.
- Master **energy-curve design**: the rise and fall of intro → A → B → chorus → outro.
- Learn **per-section generation and acceptance**: independent prompts per section, shared tempo and key, seam checks.
- Complete a **segmented structure exercise**: design the energy curve for a 32-bar piece.

## Draw the energy curve first

```image
{"src":"assets/images/course-l08-structure-control.svg","alt":"Segmented generation for long pieces: design the energy curve, write per-section prompts, generate, check seams and stitch.","alt_en":"Segmented generation for long pieces: design the energy curve, write per-section prompts, generate, check seams and stitch.","caption":"Original diagram: structure is designed, not hoped for.","caption_en":"Original diagram: structure is designed, not hoped for.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

Before generating, draw the energy curve of the whole piece: intro low → A section builds → B section rises → chorus peak → outro falls. Fix each section's bar count and entry/exit actions first. This curve is your structural skeleton — without it, generated sections drift apart and the stitch collapses.

## Segmented generation: independent prompt per section

A common pop structure works as a starting point (not dogma):

| Section | Bars | Role |
|---|---|---|
| Intro | 4-8 | Low-energy bed; sets key and tempo |
| A section | 8-16 | Theme presentation; motive first appears |
| B section / pre-chorus | 8 | Energy rises; charges the chorus |
| Chorus | 8-16 | Peak, most memorable; motive repeated and reinforced |
| Outro | 4-8 | Fall and resolution |

Write an **independent prompt** per section, but share tempo, key and bar boundaries — these three are the precondition for sections to connect. Generate section by section; do not expect one pass for the whole piece.

## The seam is the hard part

The difficulty of segmented generation is not generating but **stitching**. After each section, check the seam: does the rhythm connect, does the energy break, does the key drift. On tempo drift, first tell apart **stitch misalignment** from **performance rubato** — the former needs time alignment, the latter a decision to stretch or regenerate.

## Hands-on: hear the harmonic arc — the audible structural skeleton

An energy curve is not just bar counts; it is the tension and release of harmony. This exercise plays a classic progression (I–V–vi–IV, the most common pop progression): listen to each chord's "stability–tension–resolution" and feel why the chorus sits where tension peaks. Try assigning energy for a 32-bar piece: how many bars for intro, how many for A, where does the chorus go, how does the outro land. Write the bar counts down — this is your first structural skeleton. In the real task you will write an independent prompt for each section.

```audiolab
{"type":"progression","key":"C4","degrees":["I","V","vi","IV"],"beat":0.9,"label":"Harmonic arc: the classic I–V–vi–IV progression","label_en":"Harmonic arc: the classic I–V–vi–IV progression","hint":"A browser-synthesized sketch; hear each chord's stability and tension, and why the chorus sits where tension peaks. In the real exercise, draw the energy curve, assign bar counts, write per-section prompts and check seams.","hint_en":"A browser-synthesized sketch; hear each chord's stability and tension, and why the chorus sits where tension peaks. In the real exercise, draw the energy curve, assign bar counts, write per-section prompts and check seams."}
```

## Common misconceptions

- **"Generate the whole piece in one pass to save effort."** — A long piece generated at once loses structure; segment, verify per section, and it holds.
- **"Write each section's prompt independently, no need to align."** — Sections must share tempo, key and bar boundaries, or they will not connect.
- **"If the seam fails, regenerate the whole section."** — First tell apart stitch misalignment from performance rubato, then align, stretch or regenerate.

## Further reading

- [Structure Control](../structure-control/) — design structure with bar counts, entries and exits, energy curves and motive repetition.
- [Section-by-Section Generation](../section-by-section-generation/) — long pieces are hard in one pass; write per-section prompts and stitch.
- [Tempo, Key and Form in Prompts](../tempo-key-and-form-in-prompts/) — tempo as a number, key as a name, form as sections.
- [Tempo Drift Fix](../tempo-drift-fix/) — tell apart stitch misalignment from performance rubato, then stretch or regenerate.
- [Controlling Arrangement](../arrangement-control/) — 密度靠分配音区与角色，不靠一层层往上加.
- [Controlling Harmony](../harmony-control/) — 把和弦走向写清楚，用低音与转位逐小节核对生成结果。.
- [Controlling Melody](../melody-control/) — 哼唱给轮廓，MIDI 给音符，参考音频会把风格一起借来.
- [Controlling Rhythm](../rhythm-control/) — 律动靠重音与微差，量化网格会把它压成直尺.

## Next lesson preview

Stage two ends here. Lesson 9 enters stage three, "Importing to a DAW and MIDI Editing": drag generated results into a host project and learn MIDI post-editing and quantization — from "generating audio" to "making an editable project".

## Lesson check

You pass if you can do three things: ① explain why a long piece must be segmented; ② draw the energy curve and assign bar counts for a 32-bar piece; ③ name the three things sections must share to connect.

## Course navigation

[← Previous: Lesson 7 · Iterative Refinement and Single-Variable Experiments](../course-l07-iteration-loop/) · [📋 Catalogue](../course-index/) · [Next: Lesson 9 · Importing to a DAW and MIDI Editing →](../course-l09-daw-import/)
:::

---
id: "course-l07-iteration-loop"
site: "ai"
cat: "COURSE"
title: "第 7 课 · 迭代修改与单变量实验"
title_en: "Lesson 7 · Iterative Refinement and Single-Variable Experiments"
summary: "一次只改一个变量，靠记录而非感觉判断改动是否有效。"
summary_en: "Change one variable at a time; judge by records, not by feel."
level: "page"
tags: ["课程", "迭代", "单变量", "实验", "排错"]
tags_en: ["course", "iteration", "single variable", "experiment", "debugging"]
alias: ["迭代修改", "单变量实验", "course l07"]
order: 7
links: []
sources:
  - https://ai.midicn.com/iterative-refinement/
  - https://ai.midicn.com/prompt-debugging/
updated: 2027-01-02
reviewed_on: 2026-12-12
next_review: 2027-06-10
freshness: current
source_level: B
content_type: article
---

::: zh
前两课你学会了写提示、用参考。这一课学**怎么改**——生成第一版往往不够好，关键是能不能系统地改到好。核心观念：**一次生成靠运气，迭代靠方法；每次只改一个变量，并保留上一版。**

## 这节课你将学到

- 掌握**单变量迭代环**：记录基线 → 只改一处 → 对照 → 留或退。
- 理解为什么**同时改多处就不知道哪个起了作用**。
- 学会**分层排错**：结果不对先定位，别急着加形容词。
- 完成一个**单变量对照练习**：判断一个改动到底有没有效。

## 单变量迭代环

```image
{"src":"assets/images/course-l07-iteration-loop.svg","alt":"迭代修改的循环：记录基线、只改一个变量、对照、保留或回退，每轮只动一处。","alt_en":"The iteration loop: record baseline, change one variable, compare, keep or revert — one change per round.","caption":"自绘示意图：迭代靠方法，不靠运气。","caption_en":"Original diagram: iteration relies on method, not luck.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① 记录基线**：把当前的提示词、种子、版本号记下来。没有基线，你无法判断「改好了还是改坏了」。

**② 只改一处**：一次只改一个变量——只改速度、或只改配器、或只改参考。同时改多处，你就不知道是哪个改动起了作用。

**③ 对照**：与基线比，别凭感觉。靠记录判断改动是否有效。

**④ 留或退**：好则留下并更新基线，差则回退。每轮只动一处，环环可回溯。

## 为什么必须「只改一个」

为什么必须「只改一个」？因为生成是概率采样，本身就有随机性。如果你同时改了提示、换了种子、又动了参考，输出变了你根本不知道是哪个原因。**单变量对照把随机性隔离出来**，让每个改动都可判断。种子要记录在案，但别指望两次完全一样——这是概率生成的天性。

## 结果不对？先分层定位

输出不满意时，别急着往提示里加形容词。先分层定位问题出在哪：

- 是**提示问题**吗？（需求没写清，或写错了层）
- 是**参考问题**吗？（参考音频带偏了，或权利不对）
- 还是**模型能力边界**？（这个模型就是做不好这类东西）

定位对了，改一处就够；定位错了，改十处也白搭。这就是「提示排错」的核心：先诊断，再动手。

## 动手：单变量对照

下面这个练习是单变量思想的第一次实操。固定一段节奏基线，试着判断：如果我只把速度从 96 调到 88，其他都不动，输出会怎么变？把判断写下来，再真的去改一次验证。这就是迭代环的最小单元。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":96,"label":"迭代基线：固定节奏型 96 BPM","label_en":"Iteration baseline: fixed rhythm at 96 BPM","hint":"浏览器合成示意；真实练习请记录基线，只改一个变量（如速度），对照后决定留或退。","hint_en":"A browser-synthesized sketch; in the real exercise, record the baseline, change one variable (like tempo), compare, then keep or revert."}
```

## 常见误区

- **「一次多改几处，反正能听出好坏。」** —— 多处同改，你无法归因；单变量才能判断每个改动。
- **「结果不好就加形容词。」** —— 先分层定位是提示、参考还是模型边界，定位对了改一处就够。
- **「种子记了就能完全复现。」** —— 种子记录在案，但概率生成两次不会完全一样，别指望逐波形复现。

## 深入阅读

- [迭代修改](../iterative-refinement/) —— 一次生成靠运气，迭代靠方法：每次只改一个变量并保留上一版。
- [提示排错](../prompt-debugging/) —— 结果不对先分层定位，别急着往提示里加形容词。
- [提示词单变量对照](../lab-prompt-one-variable/) —— 同输入一次只改一个提示变量，靠记录判断。
- [种子与可复现](../seed-and-reproducibility/) —— 记下种子与全部参数，但别指望两次完全一样。
- [可复现](../reproducibility/) —— 能复现的是流程与决策，不是波形。
- [人机协作决策点](../human-in-the-loop-decisions/) —— 把人工放在候选选择、边界案例和权利确认上，其余交给可复算检查。。
- [本地与 API 输出对照](../local-api-output-parity/) —— 用同输入单变量对照，核查本地与 API 输出是否可复核。。

## 下一课预告

第 8 课《结构控制：分段生成与曲式》是阶段二收官：学长曲怎么分段生成、怎么用能量曲线和小节数守住结构、怎么缝合接缝。

## 本课验收

你能做到这三件事就算过关：① 说出迭代环四步的顺序；② 解释为什么必须「只改一个变量」；③ 完成单变量对照练习并写出「改了什么、观察到什么、留还是退」。

## 课程导航

[← 上一课：第 6 课 · 风格、配器与参考](../course-l06-reference-division/) · [📋 课程目录](../course-index/) · [下一课：第 8 课 · 结构控制：分段生成与曲式 →](../course-l08-structure-control/)
:::

::: en
The last two lessons taught you to write prompts and use references. This one teaches **how to revise** — the first generation is often not good enough; what matters is whether you can systematically improve it. The core idea: **one generation relies on luck, iteration relies on method; change one variable at a time and keep the previous version.**

## What you will learn in this lesson

- Master the **single-variable iteration loop**: record baseline → change one thing → compare → keep or revert.
- Understand why **changing several things at once leaves you unable to attribute the effect**.
- Learn **layered debugging**: locate the problem first instead of piling on adjectives.
- Complete a **single-variable comparison exercise**: judge whether one change actually works.

## The single-variable iteration loop

```image
{"src":"assets/images/course-l07-iteration-loop.svg","alt":"The iteration loop: record baseline, change one variable, compare, keep or revert — one change per round.","alt_en":"The iteration loop: record baseline, change one variable, compare, keep or revert — one change per round.","caption":"Original diagram: iteration relies on method, not luck.","caption_en":"Original diagram: iteration relies on method, not luck.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① Record the baseline.** Write down the current prompt, seed and version number. Without a baseline you cannot tell "better or worse".

**② Change one thing.** Change only one variable at a time — only tempo, or only instrumentation, or only the reference. Change several at once and you cannot tell which one worked.

**③ Compare.** Compare against the baseline, not by feel. Judge by records whether the change works.

**④ Keep or revert.** Keep it if better and update the baseline; revert if worse. One change per round, every round traceable.

## Why "change only one" is mandatory

Generation is probabilistic sampling and is inherently random. If you change the prompt, swap the seed and move the reference at the same time, and the output changes, you cannot know the cause. **Single-variable comparison isolates randomness** and makes each change judgeable. Record the seed, but do not expect two runs to be identical — that is the nature of probabilistic generation.

## Output is wrong? Locate by layer first

When the output disappoints, do not rush to add adjectives to the prompt. Locate the problem by layer first:

- Is it a **prompt problem**? (need unclear, or wrong layer)
- Is it a **reference problem**? (reference led it astray, or rights are wrong)
- Or a **model capability boundary**? (this model simply cannot do this kind of thing well)

Locate it right and one change is enough; locate it wrong and ten changes are wasted. This is the core of prompt debugging: diagnose first, then act.

## Hands-on: single-variable comparison

This exercise is your first hands-on use of the single-variable idea. Fix a rhythm baseline and judge: if I change only the tempo from 96 to 88 and leave everything else alone, how will the output change? Write your judgment, then actually make the change to verify. This is the minimal unit of the iteration loop.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":96,"label":"Iteration baseline: fixed rhythm at 96 BPM","label_en":"Iteration baseline: fixed rhythm at 96 BPM","hint":"A browser-synthesized sketch; in the real exercise, record the baseline, change one variable (like tempo), compare, then keep or revert.","hint_en":"A browser-synthesized sketch; in the real exercise, record the baseline, change one variable (like tempo), compare, then keep or revert."}
```

## Common misconceptions

- **"Change several things at once; I can still hear good from bad."** — With several changes you cannot attribute; only single variables judge each change.
- **"If the result is bad, add adjectives."** — Locate by layer first (prompt, reference, or model boundary); one change suffices once located.
- **"If I record the seed I can fully reproduce."** — Record the seed, but probabilistic generation will not be identical twice; do not expect waveform-level reproduction.

## Further reading

- [Iterative Refinement](../iterative-refinement/) — one generation relies on luck, iteration on method: change one variable and keep the previous version.
- [Prompt Debugging](../prompt-debugging/) — when output is wrong, locate by layer instead of piling on adjectives.
- [Prompt Single-Variable Comparison](../lab-prompt-one-variable/) — change one prompt variable per run on the same input; judge by records.
- [Seed and Reproducibility](../seed-and-reproducibility/) — record seed and all parameters, but do not expect two identical runs.
- [Reproducibility](../reproducibility/) — 能复现的是流程与决策，不是波形.
- [Human-in-the-loop Decision Points](../human-in-the-loop-decisions/) — 把人工放在候选选择、边界案例和权利确认上，其余交给可复算检查。.
- [Local and API Output Parity](../local-api-output-parity/) — 用同输入单变量对照，核查本地与 API 输出是否可复核。.

## Next lesson preview

Lesson 8, "Structure Control: Segmented Generation and Form", closes stage two: how to segment long pieces, use energy curves and bar counts to hold structure, and stitch the seams.

## Lesson check

You pass if you can do three things: ① state the order of the four iteration steps; ② explain why "change only one variable" is mandatory; ③ complete the comparison exercise and write "what changed, what I observed, keep or revert".

## Course navigation

[← Previous: Lesson 6 · Style, Instrumentation and Reference](../course-l06-reference-division/) · [📋 Catalogue](../course-index/) · [Next: Lesson 8 · Structure Control: Segmented Generation and Form →](../course-l08-structure-control/)
:::

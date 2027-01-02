---
id: "course-l15-eval-delivery"
site: "ai"
cat: "COURSE"
title: "第 15 课 · 评估与交付"
title_en: "Lesson 15 · Evaluation and Delivery"
summary: "用四维量表评估候选、按清单交付、管理版本，把成品规范地交到对方手里。"
summary_en: "Evaluate candidates with a four-axis rubric, deliver by checklist, manage versions — hand over cleanly."
level: "page"
tags: ["课程", "评估", "交付", "版本管理", "清单"]
tags_en: ["course", "evaluation", "delivery", "version management", "checklist"]
alias: ["评估与交付", "交付清单", "course l15"]
order: 15
links: []
sources:
  - https://ai.midicn.com/evaluation-rubric/
  - https://ai.midicn.com/delivery-qc/
updated: 2027-01-02
reviewed_on: 2026-12-12
next_review: 2027-06-10
freshness: current
source_level: B
content_type: article
---

::: zh
上一课你把权利判断落成了合同。这一课学**怎么把成品规范地交出去**：评估候选、按清单交付、管理版本。核心观念：**交付是一份可核对的清单，不是一条 mp3**——让对方能接着做，才是交付的目的。

## 这节课你将学到

- 掌握**四维评估量表**：结构、音质、权利、可用，分开打分。
- 理解**交付清单**该包含什么：文件、规格与版本记录。
- 学会**版本管理**：版本不只是文件，是提示词+种子+后期的组合。
- 完成一个**交付清单走查练习**：确认交付包对方能接着做。

## 评估与交付流程

```image
{"src":"assets/images/course-l15-eval-delivery.svg","alt":"从候选评估到交付的流程：四维量表打分、按清单交付、版本管理、过程记录。","alt_en":"The flow from candidate evaluation to delivery: four-axis scoring, checklist delivery, version management and process records.","caption":"自绘示意图：让对方能接着做。","caption_en":"Original diagram: so the receiver can keep working.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① 四维评估**：结构、音质、权利、可用，**分开打分**。别让总分遮住一个一分——结构再好听，权利不清也不能交付。判断顺序也有讲究：先听结构，最后才听混音。

**② 按清单交付**：给接收方一张能核对的文件清单：分轨、响度、完整性限制。**目标不是给全，而是让对方能接着做**——给全不等于给对。在新位置重新打开检查。

**③ 版本管理**：版本不只是一个文件，而是**提示词、种子与后期的组合**。每轮改稿锁定为可回退版本，确认只认书面签收。

**④ 过程记录**：把工具、版本、提示词、种子和改动写下来，结果才站得住。**可复现的是流程与决策，不是波形。**

## 客户审阅：一次给三个选项

客户审阅时，**一次给三个选项，按阶段收反馈，修改有边界**。无限改稿会拖垮项目，也拖垮你。每轮改稿锁定为可回退版本。

## 动手：交付清单走查

下面这个练习帮你确认交付包是否「对方能接着做」。先看**一份填好的交付清单示例**，体会「让对方能接着做」具体指什么：

> **交付清单（示例：30 秒广告配乐）**
> - 文件：成品 `ad_30s_master.wav`、分轨 `stems/`（人声/音乐各一轨）、工程 `session/`（含 MIDI 与效果链）
> - 规格：48 kHz / 24 bit、综合响度 -14 LUFS、真峰值 -1 dBTP
> - 版本：`v2_final`（v1 已废弃，原因：副歌能量不足）
> - 权利证据：平台商用档截图、提示词存档、披露文案
> - 复现说明：在新工程打开 `session/` 需挂载的音色列表
>
> 注意每项都写清「对方拿到能接着做」：规格是数字、版本有原因、权利有证据、复现有条件。这就是交付前必做的一遍。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":100,"label":"交付对照示意：稳定成品供清单核对","label_en":"Delivery comparison sketch: steady product for checklist","hint":"浏览器合成示意；真实练习请列交付清单并在新位置重新打开检查，确认对方能接着做。","hint_en":"A browser-synthesized sketch; in the real exercise, list the delivery checklist and reopen it in a new location to confirm the receiver can keep working."}
```

## 常见误区

- **「交付就是发一条 mp3。」** —— 交付是可核对的清单：文件、规格、版本记录，让对方能接着做。
- **「总分高就能交付。」** —— 四维分开打分，别让总分遮住权利或可用的一分。
- **「版本就是文件名加 v2。」** —— 版本是提示词+种子+后期的组合，要能回退与复现。

## 深入阅读

- [生成结果评估量表](../evaluation-rubric/) —— 四个维度分开打分，别让总分遮住一个一分。
- [交付前检查](../delivery-qc/) —— 以接收方确认的规格检查实际文件，记录分轨、响度和完整性限制。
- [版本管理](../versioning-ai-projects/) —— 版本不只是一个文件，而是提示词、种子与后期的组合。
- [过程记录](../documentation-of-process/) —— 把工具、版本、提示词、种子和改动写下来，结果才站得住。
- [质量清单](../quality-checklists/) —— 交付前的清单按修改成本排序，不靠再听一遍。
- [交付清单：文件、规格与版本记录](../delivery-manifest-template/) —— 给接收方一张可核对的文件清单，并在新位置重新打开检查。。
- [归档格式](../archive-formats/) —— 归档选格式看的是十年后还能不能打开。
- [交付到引擎](../delivering-to-engine/) —— 采样率、循环点、响度、命名，四项错一项就返工。
- [客户审阅](../client-review-workflow/) —— 一次给三个选项，按阶段收反馈，修改有边界。
- [参考曲匹配](../reference-matching/) —— 参考曲是尺子不是模板，先对齐电平，每次只比一个维度。

## 下一课预告

第 16 课《实战工作流》是毕业项目：把整门课 16 课所学合起来，独立走通「需求 → 交付」全流程，做出一版可交付成品 + 一份完整记录。

## 本课验收

你能做到这三件事就算过关：① 说出四维评估是哪四维；② 解释为什么「交付是清单不是 mp3」；③ 完成交付清单走查并指出对方接着做还缺什么。

## 课程导航

[← 上一课：第 14 课 · 署名、披露与合同](../course-l14-attribution-contract/) · [📋 课程目录](../course-index/) · [下一课：第 16 课 · 实战工作流（毕业项目） →](../course-l16-capstone/)
:::

::: en
The last lesson turned rights judgment into a contract. This one teaches **how to hand the product over cleanly**: evaluate candidates, deliver by checklist, manage versions. The core idea: **delivery is a checkable checklist, not an mp3** — the goal is that the receiver can keep working.

## What you will learn in this lesson

- Master the **four-axis evaluation rubric**: structure, quality, rights, usability — scored separately.
- Understand what a **delivery checklist** should contain: files, specs and version records.
- Learn **version management**: a version is not just a file but a combination of prompt, seed and post.
- Complete a **delivery checklist walkthrough**: confirm the package lets the receiver keep working.

## The evaluation and delivery flow

```image
{"src":"assets/images/course-l15-eval-delivery.svg","alt":"The flow from candidate evaluation to delivery: four-axis scoring, checklist delivery, version management and process records.","alt_en":"The flow from candidate evaluation to delivery: four-axis scoring, checklist delivery, version management and process records.","caption":"Original diagram: so the receiver can keep working.","caption_en":"Original diagram: so the receiver can keep working.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① Four-axis evaluation.** Structure, quality, rights, usability — **scored separately**. Do not let a total hide a one-score axis — no matter how good the structure, unclear rights still block delivery. Judgment order: structure first, mix last.

**② Deliver by checklist.** Give the receiver a checkable file list: stems, loudness, completeness limits. **The goal is not to give everything but to let the receiver keep working** — giving all is not giving right. Reopen it in a new location to check.

**③ Version management.** A version is not just a file but a **combination of prompt, seed and post**. Lock each revision as a revertible version; confirmation only counts in writing.

**④ Process records.** Write down tools, versions, prompts, seeds and changes so the result stands. **What is reproducible is the process and decisions, not the waveform.**

## Client review: give three options at a time

When reviewing with a client, **give three options at a time, collect feedback by stage, and keep revisions bounded**. Endless revisions drag down the project and you. Lock each revision as a revertible version.

## Hands-on: delivery checklist walkthrough

This exercise helps you confirm whether the package "lets the receiver keep working". First look at a **filled delivery checklist example** to see what "lets the receiver keep working" means concretely:

> **Delivery checklist (example: 30-second ad score)**
> - Files: product `ad_30s_master.wav`, stems `stems/` (vocals/music), project `session/` (with MIDI and effect chain)
> - Specs: 48 kHz / 24 bit, integrated loudness -14 LUFS, true peak -1 dBTP
> - Version: `v2_final` (v1 discarded, reason: chorus energy too low)
> - Rights evidence: platform commercial-tier screenshot, prompt archive, disclosure copy
> - Reproduction notes: timbre list required to open `session/` in a new project
>
> Note every item says "the receiver can keep working": specs are numbers, versions carry reasons, rights carry evidence, reproduction carries conditions. This is a must-do pass before delivery.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":100,"label":"Delivery comparison sketch: steady product for checklist","label_en":"Delivery comparison sketch: steady product for checklist","hint":"A browser-synthesized sketch; in the real exercise, list the delivery checklist and reopen it in a new location to confirm the receiver can keep working.","hint_en":"A browser-synthesized sketch; in the real exercise, list the delivery checklist and reopen it in a new location to confirm the receiver can keep working."}
```

## Common misconceptions

- **"Delivery means sending an mp3."** — Delivery is a checkable checklist: files, specs, version records, so the receiver can keep working.
- **"A high total means it can be delivered."** — Score four axes separately; do not let a total hide a rights or usability score.
- **"A version is just a filename with v2."** — A version is a combination of prompt, seed and post; it must be revertible and reproducible.

## Further reading

- [Evaluation Rubric](../evaluation-rubric/) — score four axes separately; do not let a total hide a one-score axis.
- [Delivery QC](../delivery-qc/) — check actual files against the receiver's confirmed specs; record stems, loudness and completeness limits.
- [Versioning AI Projects](../versioning-ai-projects/) — a version is not just a file but a combination of prompt, seed and post.
- [Documentation of Process](../documentation-of-process/) — write down tools, versions, prompts, seeds and changes so the result stands.
- [The Quality Gate](../quality-checklists/) — 交付前的清单按修改成本排序，不靠再听一遍.
- [Delivery Manifest Template](../delivery-manifest-template/) — 给接收方一张可核对的文件清单，并在新位置重新打开检查。.
- [Archiving Formats](../archive-formats/) — 归档选格式看的是十年后还能不能打开.
- [Delivering to the Engine](../delivering-to-engine/) — 采样率、循环点、响度、命名，四项错一项就返工.
- [Client Review](../client-review-workflow/) — 一次给三个选项，按阶段收反馈，修改有边界.
- [Matching a Reference](../reference-matching/) — 参考曲是尺子不是模板，先对齐电平，每次只比一个维度.

## Next lesson preview

Lesson 16, "Real-World Workflow", is the capstone: combine everything from the 16 lessons to independently run the full "brief → delivery" flow, producing one deliverable product plus a complete record.

## Lesson check

You pass if you can do three things: ① name the four evaluation axes; ② explain why "delivery is a checklist, not an mp3"; ③ complete the walkthrough and point out what the receiver still lacks to keep working.

## Course navigation

[← Previous: Lesson 14 · Attribution, Disclosure and Contract](../course-l14-attribution-contract/) · [📋 Catalogue](../course-index/) · [Next: Lesson 16 · Real-World Workflow (Capstone) →](../course-l16-capstone/)
:::

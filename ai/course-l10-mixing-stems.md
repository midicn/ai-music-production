---
id: "course-l10-mixing-stems"
site: "ai"
cat: "COURSE"
title: "第 10 课 · 分轨与混音基础"
title_en: "Lesson 10 · Stems and Mixing Basics"
summary: "把分轨混成能听的东西：增益、平衡、动态、空间，顺序对了才不白修。"
summary_en: "Mix stems into something listenable: gain, balance, dynamics and space — in the right order."
level: "page"
tags: ["课程", "混音", "分轨", "增益", "平衡"]
tags_en: ["course", "mixing", "stems", "gain", "balance"]
alias: ["分轨与混音", "混音基础", "course l10"]
order: 10
links: []
sources:
  - https://ai.midicn.com/mixing-ai-stems/
  - https://ai.midicn.com/balance-and-masking-ai/
updated: 2027-01-02
reviewed_on: 2026-12-12
next_review: 2027-06-10
freshness: current
source_level: B
content_type: article
---

::: zh
上一课你把生成结果导进了 DAW。这一课学**怎么把分轨混成能听的东西**。核心观念：**混 AI 分轨先验收来源、起点与串音，再走增益、平衡、动态、空间和母带**——顺序反了只会越修越薄。

## 这节课你将学到

- 掌握混音**五步顺序**：验收分轨 → 增益 → 平衡 → 动态空间 → 母带。
- 理解为什么**声部先抢频段、再谈均衡**。
- 认识常见**五症状**（闷刺飘抽平）及各自的「先动的那一下」。
- 完成一个**分轨相加核对练习**：检验分轨齐不齐。

## 混音五步顺序

```image
{"src":"assets/images/course-l10-mixing-stems.svg","alt":"AI 分轨混音的顺序：先验收分轨，再走增益、平衡、动态、空间，最后母带。","alt_en":"The order of mixing AI stems: accept the stems first, then gain, balance, dynamics and space, then master.","caption":"自绘示意图：顺序对了才不白修。","caption_en":"Original diagram: the right order saves wasted fixes.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① 验收分轨**：先别急着推推子，查来源、共同起点、串音。分轨不齐或有串音，混得再细也是在地基上糊墙。用「相加残差」核对——把分轨加起来应该约等于原混音。

**② 增益结构**：区分峰值、试听增益和内部动态，保留分轨之间的参考电平关系。先增益再谈平衡。

**③ 平衡与遮蔽**：生成的声部先抢频段，再谈均衡。**顺序反了只会越修越薄**——先让每个声部在该在的位置，再动 EQ。

**④ 动态与空间**：AI 素材天生偏平，留多少起伏是审美决定。声场宽度要先过单声道这一关——宽度不等于深度。

**⑤ 母带**：自动母带能修电平和亮度，判断不了结构、呼吸与取舍。响度对齐先做。

## 常见五症状

闷、刺、飘、抽、平——每种症状都有「先动的那一下」。别一上来就乱推推子。

| 症状 | 听感 | 先动的那一下 |
|---|---|---|
| 闷 | 高频糊住、像隔墙听 | 查高频是否被其他声部遮蔽，先让位再 EQ |
| 刺 | 某频段扎耳朵 | 找扎耳频点（通常 2-5 kHz），先降该点再谈整体亮度 |
| 飘 | 声部定位游移不定 | 查声像与相位，先把主要声部钉住中心或固定位置 |
| 抽 | 音量一突一突 | 查压缩器阈值/释放是否过激，先回退压缩再谈平衡 |
| 平 | 没有起伏、像一条直线 | 查总线压缩是否压死动态，先松总线再谈母带 |

用法：听出症状 → 对表找到「先动的那一下」→ 只做那一步 → 再听。一次治一个症状，别五管齐下。

## 动手：分轨相加核对

下面这个练习是验收分轨的最小单元。理论上把人声、鼓、贝斯等分轨加起来，应该约等于原混音；如果差很多，说明分轨不齐或有串音。真实作业时，你会用相加残差来检验拿到的分轨干不干净。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":92,"label":"分轨核对示意：稳定节奏供叠加对照","label_en":"Stem check sketch: steady rhythm for sum comparison","hint":"浏览器合成示意；真实练习请用分轨相加残差检验分轨是否齐全、对齐且未被错误处理。","hint_en":"A browser-synthesized sketch; in the real exercise, use the stem sum residual to check whether stems are complete, aligned and unmisprocessed."}
```

## 常见误区

- **「跳过验收直接混。」** —— 分轨不齐或串音，混得再细也是在地基上糊墙。
- **「先动 EQ 找平衡。」** —— 声部先抢频段，顺序反了越修越薄；先位置再 EQ。
- **「响度越大越好听。」** —— AI 素材偏平，响度对齐先做，动态取舍是审美决定。

## 深入阅读

- [混 AI 分轨](../mixing-ai-stems/) —— AI 分轨先验收来源、起点与串音，再走增益、平衡、动态、空间和母带。
- [平衡与遮蔽](../balance-and-masking-ai/) —— 生成的声部先抢频段，再谈均衡，顺序反了只会越修越薄。
- [AI 分轨的增益结构](../gain-staging-ai/) —— 区分峰值、试听增益和内部动态，保留分轨间的参考电平关系。
- [常见混音问题](../common-mix-problems-ai/) —— 闷、刺、飘、抽、平，五种症状各有先动的那一下。
- [分轨分离工具](../stem-separation-tools/) —— 从混音里拆出人声、鼓、贝斯，是二次创作与学习的入口，也是残渣的来源。。
- [分轨验收表：先确认拿到的是什么](../stem-acceptance-sheet/) —— 核对分轨来源、共同起点、尾音、串音和可编辑范围，记录与原混音的差异。。
- [分轨命名规范](../stem-naming/) —— 三套名字要能互相对上，而不是各自好看。
- [文件与分轨](../file-formats-and-stems/) —— 交付包的目标不是给全，而是让对方能接着做。
- [总线处理](../bus-processing-ai/) —— 总线胶合对 AI 素材是双刃，已经压平的东西再压只会更死。
- [空间与混响](../reverb-and-space-ai/) —— 素材自带空间时，补混响之前先决定要一个空间还是两个。
- [声场与宽度](../stereo-and-width/) —— 宽度不等于深度，生成的混响撑开的声场要先过单声道这一关。。
- [AI 混音的单声道兼容](../mono-check-ai/) —— 生成素材的宽度常靠声道差异撑着，单声道一求和就露出抵消、变薄和残留。。

本课讲的是**混音的流程与顺序**（先动哪一下、为什么这个顺序）。EQ 怎么设、压缩器参数怎么调、声像怎么摆、侧链怎么做——这些**具体技术**不在本课范围，去[音频与音乐制作](https://prod.midicn.com/)站系统学。流程给你骨架，技术给你血肉，两者都要。

## 下一课预告

第 11 课《人声与音效》：学合成人声的三道关（咬字、换气、权利）与音效三关（瞬态、尾巴、单声道）——能听不等于能用。

## 本课验收

你能做到这三件事就算过关：① 说出混音五步顺序；② 解释为什么「先抢频段再谈均衡」；③ 完成分轨核对练习并解释相加残差说明什么。

## 课程导航

[← 上一课：第 9 课 · 导入 DAW 与 MIDI 编辑](../course-l09-daw-import/) · [📋 课程目录](../course-index/) · [下一课：第 11 课 · 人声与音效 →](../course-l11-vocal-sfx/)
:::

::: en
The last lesson imported generated results into a DAW. This one teaches **how to mix stems into something listenable**. The core idea: **mixing AI stems means accepting source, start and bleed first, then gain, balance, dynamics, space and mastering** — the wrong order only makes it thinner.

## What you will learn in this lesson

- Master the **five-step mixing order**: accept stems → gain → balance → dynamics and space → master.
- Understand why **parts grab frequency ranges before you reach for EQ**.
- Know the common **five symptoms** (muddy, harsh, floaty, pumping, flat) and the "first move" for each.
- Complete a **stem sum check exercise**: verify whether stems are complete.

## The five-step mixing order

```image
{"src":"assets/images/course-l10-mixing-stems.svg","alt":"The order of mixing AI stems: accept the stems first, then gain, balance, dynamics and space, then master.","alt_en":"The order of mixing AI stems: accept the stems first, then gain, balance, dynamics and space, then master.","caption":"Original diagram: the right order saves wasted fixes.","caption_en":"Original diagram: the right order saves wasted fixes.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① Accept the stems.** Check source, common start and bleed first. If stems are incomplete or leaky, fine mixing is just plastering a wrong foundation. Verify with the "sum residual" — adding the stems back should approximate the original mix.

**② Gain structure.** Distinguish peak, monitoring gain and internal dynamics; keep the reference level relationship between stems. Gain before balance.

**③ Balance and masking.** Generated parts grab frequency ranges before you reach for EQ. **The wrong order only makes it thinner** — put each part in its place first, then touch EQ.

**④ Dynamics and space.** AI material is naturally flat; how much dynamic variation to keep is an aesthetic decision. Pass the stereo width through mono first — width is not depth.

**⑤ Master.** Auto-mastering fixes level and brightness but cannot judge structure, breathing or trade-offs. Match loudness first.

## Five common symptoms

Muddy, harsh, floaty, pumping, flat — each has a "first move". Do not start by randomly pushing faders.

| Symptom | How it sounds | First move |
|---|---|---|
| Muddy | Highs smothered, like hearing through a wall | Check whether highs are masked by other parts; yield space first, then EQ |
| Harsh | One band pierces the ear | Find the piercing point (usually 2–5 kHz), cut it first before talking overall brightness |
| Floaty | Part positions wander | Check panning and phase; pin the main parts to center or fixed positions first |
| Pumping | Volume bulges and dips | Check whether compressor threshold/release is too aggressive; back the compressor off first |
| Flat | No movement, like a straight line | Check whether bus compression crushed dynamics; loosen the bus first |

How to use: hear the symptom → find the "first move" in the table → do only that step → listen again. Treat one symptom at a time, never all five at once.

## Hands-on: stem sum check

This exercise is the minimal unit of stem acceptance. In theory, adding vocals, drums, bass and other stems back should approximate the original mix; if the difference is large, stems are incomplete or leaky. In the real task you will use the sum residual to check whether the stems you got are clean.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":92,"label":"Stem check sketch: steady rhythm for sum comparison","label_en":"Stem check sketch: steady rhythm for sum comparison","hint":"A browser-synthesized sketch; in the real exercise, use the stem sum residual to check whether stems are complete, aligned and unmisprocessed.","hint_en":"A browser-synthesized sketch; in the real exercise, use the stem sum residual to check whether stems are complete, aligned and unmisprocessed."}
```

## Common misconceptions

- **"Skip acceptance and mix directly."** — If stems are incomplete or leaky, fine mixing is plastering a wrong foundation.
- **"Reach for EQ to find balance first."** — Parts grab frequency ranges first; the wrong order makes it thinner; position before EQ.
- **"Louder sounds better."** — AI material is flat; match loudness first, and dynamics trade-offs are an aesthetic decision.

## Further reading

- [Mixing AI Stems](../mixing-ai-stems/) — accept source, start and bleed first, then gain, balance, dynamics, space and mastering.
- [Balance and Masking](../balance-and-masking-ai/) — parts grab frequency ranges before EQ; the wrong order makes it thinner.
- [Gain Staging for AI Stems](../gain-staging-ai/) — distinguish peak, monitoring gain and internal dynamics; keep reference level relationships.
- [Common Mix Problems](../common-mix-problems-ai/) — muddy, harsh, floaty, pumping, flat; each has a first move.
- [Stem Separation Tools](../stem-separation-tools/) — 从混音里拆出人声、鼓、贝斯，是二次创作与学习的入口，也是残渣的来源。.
- [Stem Acceptance Sheet](../stem-acceptance-sheet/) — 核对分轨来源、共同起点、尾音、串音和可编辑范围，记录与原混音的差异。.
- [Stem Naming](../stem-naming/) — 三套名字要能互相对上，而不是各自好看.
- [Files and Stems](../file-formats-and-stems/) — 交付包的目标不是给全，而是让对方能接着做.
- [Bus Processing](../bus-processing-ai/) — 总线胶合对 AI 素材是双刃，已经压平的东西再压只会更死.
- [Space and Reverb](../reverb-and-space-ai/) — 素材自带空间时，补混响之前先决定要一个空间还是两个.
- [Stereo Field and Width](../stereo-and-width/) — 宽度不等于深度，生成的混响撑开的声场要先过单声道这一关。.
- [Mono Compatibility for AI Mixes](../mono-check-ai/) — 生成素材的宽度常靠声道差异撑着，单声道一求和就露出抵消、变薄和残留。.

This lesson covers the **mixing workflow and order** (which move first, why this order). How to set EQ, dial compressor parameters, place panning, build sidechain — these **specific techniques** are outside this lesson; learn them systematically at [Audio and Music Production](https://prod.midicn.com/). The workflow gives you the skeleton, the technique gives it flesh; you need both.

## Next lesson preview

Lesson 11, "Vocals and SFX": learn the three gates for synthetic vocals (intelligibility, breath, rights) and the three for SFX (transient, tail, mono) — listenable does not mean usable.

## Lesson check

You pass if you can do three things: ① state the five-step mixing order; ② explain why "parts grab frequency ranges before EQ"; ③ complete the stem check and explain what the sum residual tells you.

## Course navigation

[← Previous: Lesson 9 · Importing to a DAW and MIDI Editing](../course-l09-daw-import/) · [📋 Catalogue](../course-index/) · [Next: Lesson 11 · Vocals and SFX →](../course-l11-vocal-sfx/)
:::

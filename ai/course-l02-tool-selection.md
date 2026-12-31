---
id: "course-l02-tool-selection"
site: "ai"
cat: "COURSE"
title: "第 2 课 · 工具地图与选型方法"
title_en: "Lesson 2 · Tool Map and Selection Method"
summary: "先定需求再比工具：五步选型法，用候选对比学会为具体任务挑工具。"
summary_en: "Define needs before comparing tools: a five-step method and candidate comparison for real tasks."
level: "page"
tags: ["课程", "选型", "工具地图", "候选对比", "交付物"]
tags_en: ["course", "selection", "tool map", "candidate comparison", "deliverable"]
alias: ["工具选型", "怎么选工具", "course l02"]
order: 2
links: []
sources:
  - https://ai.midicn.com/ai-music-tool-map/
  - https://ai.midicn.com/choosing-a-tool/
updated: "2026-12-12"
reviewed_on: 2026-12-12
next_review: 2027-06-10
freshness: current
source_level: B
---

::: zh

第 1 课你建立了三条路线的地图。这一课解决一个更实际的问题：**面对一个具体任务，我到底该用哪个工具？** 先别急着搜「最好的工具」——答案不是「哪个最有名」，而是一套可复用的选型方法。学完这课，你拿到「做一条 30 秒广告」这样的需求时，能说出该列哪两个候选、为什么。

## 这节课你将学到

- 掌握**五步选型法**：写清交付物 → 定控制需求 → 列候选 → 小样本验证 → 锁定并记录。
- 理解为什么**需求决定工具**，而不是反过来。
- 会用**候选对比**的方法，把「感觉哪个好」变成「按判据选」。
- 完成一个**互动练习**：用模型对比工具走一遍选型判据。

## 先建立框架：五步选型法

```image
{"src":"assets/images/course-l02-tool-selection.svg","alt":"从写清交付物到锁定候选工具的五步选型流程，强调先定需求再比工具，并用小样本验证。","alt_en":"Five steps from defining the deliverable to locking candidate tools: define needs before comparing, then verify with a small sample.","caption":"自绘示意图：先定需求，再比工具。","caption_en":"Original diagram: define needs before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① 写清交付物**：给谁听、在哪播、多长、什么格式、要几个版本、改几次、什么时候要。写不出这些，你根本无法判断什么工具合适。

**② 定控制需求**：要不要逐个事件修改？有没有权利或隐私约束？这一步决定你走第 1 课的哪条路线——要精确落点就偏 MIDI 或混合路线，只要氛围就走生成音频。

**③ 列候选工具**：按任务去查工具地图，列 2-3 个候选。别按热度列，按「谁最可能满足①②」列。

**④ 小样本验证**：用同一个任务在每个候选上各跑一遍，核对真实导出能力、可编辑性和条款。**看宣传页不算数**——很多功能在宣传页上有、在你的账号档位里没有。

**⑤ 锁定并记录**：选定后写下理由和核验日。将来换工具时，你才知道当初为什么选它。

## 核心原则：需求决定工具

先想一个场景：同一条 30 秒广告，需求不一样，答案就完全不一样。如果客户要「第 24 秒精确落点 + 15 秒/6 秒剪版」，你需要的是能精确编辑的工具（MIDI 或 DAW 混合路线）；可要是只要「提案阶段听个气氛」，一键生成工具反而最快。**需求不同，答案完全不同**——这就是为什么先写交付物是第一不可跳的一步。

## 动手：用候选对比走一遍选型

下面这个互动工具把「模型对比」的判据做成了可填的表。试着为一个具体任务（比如「给竖屏短视频做 15 秒背景乐」）填一填：你会列哪几个候选？每个候选在「导出格式、可控性、权利、成本」上怎么打分？记住判据来自你的交付物，不是来自工具名气。

```model-compare
{"title":"候选工具对比：按交付物打分","title_en":"Candidate comparison: score against the deliverable","description":"为具体任务列候选并按判据打分；判据来自交付物与控制需求，未知项保持 unknown。三个虚构候选只演示选型流程，不是真实产品排名。","description_en":"List candidates for a concrete task and score them by criteria drawn from the deliverable; keep unknowns as unknown. Three fictional candidates demonstrate the selection process, not a real product ranking.","candidates":[{"id":"cloud-oneliner","name":"云端一键生成（虚构）","name_en":"Cloud one-click (fictional)","description":"上手最快，适合只要氛围样片；逐事件控制、分轨与商用权待核验。","description_en":"Fastest to start, good for mood sketches; event-level control, stems and commercial rights unverified.","gates":{"delivery":"yes","control":"unknown","files":"unknown","rights":"unknown","cost":"unknown","privacy":"unknown"}},{"id":"local-open-weight","name":"开放权重本地（虚构）","name_en":"Open-weight local (fictional)","description":"隐私好、可批量；权重许可常限非商业，需自己配环境。","description_en":"Better privacy and batching; weight licenses often non-commercial, environment self-configured.","gates":{"delivery":"unknown","control":"yes","files":"yes","rights":"unknown","cost":"unknown","privacy":"yes"}},{"id":"midi-assist","name":"MIDI 辅助（虚构）","name_en":"MIDI assist (fictional)","description":"产出可编辑音符，控制最高；音色与编曲要自己来。","description_en":"Produces editable notes with highest control; timbres and arrangement are on you.","gates":{"delivery":"unknown","control":"yes","files":"yes","rights":"unknown","cost":"unknown","privacy":"unknown"}}]}
```

## 常见误区

- **「直接搜『最好的 AI 音乐工具』然后选第一个。」** —— 没有交付物判据，任何排名都帮不了你；热度不等于适合你的任务。
- **「宣传页说支持某功能，就当成可用。」** —— 账号档位、地区、导出格式都可能让宣传能力落空，必须小样本实测。
- **「选型是一次性的。」** —— 工具、条款、价格都会变，每次真实项目都要重跑选型，并记录核验日。

## 深入阅读

- [工具地图](../ai-music-tool-map/) —— 沿八阶段制作链定位工具，本课五步法的「查候选」就靠它。
- [选型方法](../choosing-a-tool/) —— 把交付物、控制需求与权利边界写成判据的完整方法。
- [接口与应用](../api-vs-app/) —— 从一次创作到批量生产，按工作量选入口。
- [云端与本地模型](../cloud-vs-local-models/) —— 隐私、成本与迭代的取舍，影响你列哪类候选。
- [网页生成工具](../tool-ai-browser/) —— 打开浏览器就能出歌，省掉安装；卡人的地方在导出格式、额度与账号条款。。
- [移动端音乐工具](../tool-ai-mobile/) —— 手机最适合抓住刚冒出来的八小节，精修与交付仍要回到桌面。。
- [DAW 内置 AI 功能](../tool-daw-ai-features/) —— 生成、对齐与和声建议被放进工程，省去往返，判断仍归你。。
- [tool-churn-and-lock-in](../tool-churn-and-lock-in/) —— 。
- [做歌 Demo 选型](../choose-for-song-demo/) —— 一晚要出三版，还是要一版能改到单音的稿，选的是路线不是软件。。
- [人声 Demo 选型](../choose-for-vocal/) —— 嗓子是自己的、借来的还是合成的，决定人声 Demo 走哪条路线。。
- [修复选型](../choose-for-restore/) —— 修复的上限是原始素材，不是软件；先定修到什么程度，再选工具。。
- [采样包选型](../choose-for-sample-pack/) —— 采样包卖的是授权与元数据，不是文件数量。。

## 下一课预告

第 3 课《主流模型巡礼》：我们会把候选缩小到三类模型——云端一键生成、开放权重本地、MIDI 生成，看清每类的产出、可控性、成本与权利要点。

## 本课验收

你能做到这三件事就算过关：① 说出五步选型法的顺序；② 为「30 秒广告」这个需求列出 2 个候选并说明判据；③ 完成候选对比练习并指出哪个 unknown 项需要先补证据。

## 课程导航

[← 上一课：第 1 课 · AI 做音乐是什么](../course-l01-what-ai-music-is/) · [📋 课程目录](../course-index/) · [下一课：第 3 课 · 主流模型巡礼 →](../course-l03-model-families/)

## 选型五步的最小节奏测试

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q e e q q e e", "bpm": 96, "label": "最小选型节奏", "label_en": "Minimum selection rhythm", "hint": "浏览器合成示意；用同一段节奏测试候选工具的结构、导出与可控性。", "hint_en": "Browser-synthesised illustration; test structure, export and control of candidate tools with the same rhythm."}
```

:::

::: en

In lesson one you built a map of the three routes. This lesson tackles a more practical question: **facing a concrete task, which tool should I actually use?** The answer is not "which is most famous", but a reusable selection method. After this lesson, given a need like "make a 30-second ad", you can name which two candidates to list and why.

## What you will learn in this lesson

- Master the **five-step selection method**: write the deliverable → set control needs → list candidates → verify with a small sample → lock and record.
- Understand why **needs decide tools**, not the other way around.
- Use **candidate comparison** to turn "which feels better" into "choose by criteria".
- Complete an **interactive exercise**: run the selection criteria through a model-comparison tool.

## Build the framework first: the five-step method

```image
{"src":"assets/images/course-l02-tool-selection.svg","alt":"Five steps from defining the deliverable to locking candidate tools: define needs before comparing, then verify with a small sample.","alt_en":"Five steps from defining the deliverable to locking candidate tools: define needs before comparing, then verify with a small sample.","caption":"Original diagram: define needs before comparing tools.","caption_en":"Original diagram: define needs before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① Write the deliverable.** Who listens, where it plays, how long, what format, how many versions, how many revisions, by when. Without these you cannot judge which tool fits.

**② Set control needs.** Do you need event-level editing? Any rights or privacy constraints? This decides which route from lesson one you take — precise hits lean toward MIDI or a hybrid route, mood alone leans toward audio generation.

**③ List candidate tools.** Look them up on the tool map by task and list 2-3 candidates. Not by popularity, but by "who is most likely to satisfy ① and ②".

**④ Verify with a small sample.** Run the same task on each candidate and check real export capability, editability and terms. **The marketing page does not count** — many features exist on the page but not in your account tier.

**⑤ Lock and record.** After choosing, write down the reason and the verification date. When you switch tools later, you will know why you picked this one.

## Core principle: needs decide tools

For the same 30-second ad: if the client wants "an exact hit at second 24 plus 15s/6s cutdowns", you need a precisely editable tool (MIDI or a DAW hybrid); if they only want "a mood for the pitch stage", a one-click generation tool is faster. **Different needs, different answers** — which is why writing the deliverable first is the step you cannot skip.

## Hands-on: run selection through candidate comparison

This interactive tool turns the "model comparison" criteria into a fillable table. Try filling it for a concrete task (say, "make a 15-second background track for vertical video"): which candidates would you list? How would you score each on "export format, control, rights, cost"? Remember the criteria come from your deliverable, not from a tool's fame.

```model-compare
{"title":"Candidate comparison: score against the deliverable","title_en":"Candidate comparison: score against the deliverable","description":"List candidates for a concrete task and score them by criteria drawn from the deliverable; keep unknowns as unknown. Three fictional candidates demonstrate the selection process, not a real product ranking.","description_en":"List candidates for a concrete task and score them by criteria drawn from the deliverable; keep unknowns as unknown. Three fictional candidates demonstrate the selection process, not a real product ranking.","candidates":[{"id":"cloud-oneliner","name":"云端一键生成（虚构）","name_en":"Cloud one-click (fictional)","description":"上手最快，适合只要氛围样片；逐事件控制、分轨与商用权待核验。","description_en":"Fastest to start, good for mood sketches; event-level control, stems and commercial rights unverified.","gates":{"delivery":"yes","control":"unknown","files":"unknown","rights":"unknown","cost":"unknown","privacy":"unknown"}},{"id":"local-open-weight","name":"开放权重本地（虚构）","name_en":"Open-weight local (fictional)","description":"隐私好、可批量；权重许可常限非商业，需自己配环境。","description_en":"Better privacy and batching; weight licenses often non-commercial, environment self-configured.","gates":{"delivery":"unknown","control":"yes","files":"yes","rights":"unknown","cost":"unknown","privacy":"yes"}},{"id":"midi-assist","name":"MIDI 辅助（虚构）","name_en":"MIDI assist (fictional)","description":"产出可编辑音符，控制最高；音色与编曲要自己来。","description_en":"Produces editable notes with highest control; timbres and arrangement are on you.","gates":{"delivery":"unknown","control":"yes","files":"yes","rights":"unknown","cost":"unknown","privacy":"unknown"}}]}
```

## Common misconceptions

- **"Just search 'best AI music tool' and pick the first."** — Without deliverable criteria, any ranking fails you; popularity does not equal fit.
- **"The marketing page says it supports a feature, so it is available."** — Account tier, region and export format can all void a marketed capability; verify with a small sample.
- **"Selection is one-off."** — Tools, terms and prices all change; rerun selection for every real project and record the verification date.

## Further reading

- [Tool Map](../ai-music-tool-map/) — locate tools along the eight-stage production chain; the "list candidates" step of this lesson relies on it.
- [Selection Method](../choosing-a-tool/) — the full method for turning deliverables, control needs and rights boundaries into criteria.
- [API vs App](../api-vs-app/) — from one-off creation to batch production, choose the entry point by workload.
- [Cloud vs Local Models](../cloud-vs-local-models/) — privacy, cost and iteration trade-offs that shape which candidates you list.
- [Browser-Based Generators](../tool-ai-browser/) — 打开浏览器就能出歌，省掉安装；卡人的地方在导出格式、额度与账号条款。.
- [Mobile Music Apps](../tool-ai-mobile/) — 手机最适合抓住刚冒出来的八小节，精修与交付仍要回到桌面。.
- [AI Features Built into DAWs](../tool-daw-ai-features/) — 生成、对齐与和声建议被放进工程，省去往返，判断仍归你。.
- [tool-churn-and-lock-in](../tool-churn-and-lock-in/) — .
- [Choosing a Tool for a Song Demo](../choose-for-song-demo/) — 一晚要出三版，还是要一版能改到单音的稿，选的是路线不是软件。.
- [Choosing a Tool for a Vocal Demo](../choose-for-vocal/) — 嗓子是自己的、借来的还是合成的，决定人声 Demo 走哪条路线。.
- [Choosing Tools for Restoration](../choose-for-restore/) — 修复的上限是原始素材，不是软件；先定修到什么程度，再选工具。.
- [Choosing Tools for a Sample Pack](../choose-for-sample-pack/) — 采样包卖的是授权与元数据，不是文件数量。.

## Next lesson preview

Lesson 3, "Mainstream Model Tour": we narrow candidates to three model families — cloud one-click, open-weight local, and MIDI generation — and see each one's output, control, cost and rights.

## Lesson check

You pass if you can do three things: ① state the order of the five-step method; ② list 2 candidates for the "30-second ad" need with criteria; ③ complete the comparison exercise and point out which unknown needs evidence first.

## Course navigation

[← Previous: Lesson 1 · What AI Music Is](../course-l01-what-ai-music-is/) · [📋 Catalogue](../course-index/) · [Next: Lesson 3 · Mainstream Model Tour →](../course-l03-model-families/)

## Minimum rhythm test for tool selection

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q e e q q e e", "bpm": 96, "label": "最小选型节奏", "label_en": "Minimum selection rhythm", "hint": "浏览器合成示意；用同一段节奏测试候选工具的结构、导出与可控性。", "hint_en": "Browser-synthesised illustration; test structure, export and control of candidate tools with the same rhythm."}
```

:::
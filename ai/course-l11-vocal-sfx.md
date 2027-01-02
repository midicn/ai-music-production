---
id: "course-l11-vocal-sfx"
site: "ai"
cat: "COURSE"
title: "第 11 课 · 人声与音效"
title_en: "Lesson 11 · Vocals and SFX"
summary: "合成人声三道关与音效三关：能听不等于能用，人味是故意留的。"
summary_en: "Three gates for vocals and SFX: listenable is not usable; keep the human touch on purpose."
level: "page"
tags: ["课程", "人声", "音效", "合成人声", "权利"]
tags_en: ["course", "vocals", "SFX", "synthetic vocals", "rights"]
alias: ["人声与音效", "合成人声", "course l11"]
order: 11
links: []
sources:
  - https://ai.midicn.com/synthetic-vocals/
  - https://ai.midicn.com/sound-effects-generation/
updated: 2027-01-02
reviewed_on: 2026-12-12
next_review: 2027-06-10
freshness: current
source_level: B
content_type: article
---

::: zh
上一课你把分轨混成了能听的东西。这一课处理两个最容易被低估的环节：**人声与音效**。核心观念：**能听不等于能用**——合成人声要过咬字、换气、权利三道关，音效要过瞬态、尾巴、单声道三关；而**人味是故意留的，不是漏掉的**。

## 这节课你将学到

- 掌握合成人声**三道关**：咬字清晰度、换气句读、权利同意。
- 掌握音效**三关**：瞬态、尾巴、单声道。
- 理解为什么**机器越准、人味越少**，呼吸与微差要故意留。
- 完成一个**人声清晰度练习**：定位「听不清」的原因。

## 合成人声三道关

```image
{"src":"assets/images/course-l11-vocal-sfx.svg","alt":"合成人声从试唱到发行的三道关：咬字清晰度、换气句读、权利同意；音效则过瞬态尾巴单声道。","alt_en":"Three gates for synthetic vocals: intelligibility, breath and phrasing, rights consent; SFX pass transient, tail and mono.","caption":"自绘示意图：能听不等于能用。","caption_en":"Original diagram: listenable does not mean usable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① 咬字清晰度**：从辅音、字尾到逐句验收，定位并修好合成人声的「听不懂」。听不清先定位是辅音问题还是字尾问题。

**② 换气与句读**：气口决定句子怎么被听懂。记住，**合成人声默认不会替你呼吸**——你不给气口，它就一口气唱到底，听起来假。

**③ 权利同意**：声音能指向具体的人。克隆谁的声音之前，先拿到能拿出来的同意。这一关与技术无关，与用途和授权边界有关。

## 音效三关

**① 瞬态**：起音够不够脆、对不对。用单变量对照测瞬态。

**② 尾巴**：尾音长短与混响合不合场景。生成音效「像」不等于「能用」。

**③ 单声道**：电平与单声道兼容先过——很多生成音效在立体声里好听，单声道一求和就露馅。

一份三关验收记录长这样（示例：游戏「剑击」音效）：

> - 瞬态：起音在 5ms 内到达峰值，脆度符合「金属剑」→ 过
> - 尾巴：余响 0.8 秒，与游戏场景的短混响空间匹配 → 过
> - 单声道：求和后电平下降 1.5 dB 以内、无相位抵消 → 过
> - 结论：可用，归档进音效库，标注场景类型
>
> 三关都写成「数字 + 判断」，验收才不是凭感觉。

## 人味是故意留的

机器越准，人味越少。**呼吸、弹性速度、微小偏差**要故意留，否则听起来「太干净」反而假。修音修的是音高与时间，修过头先丢颤音，再丢人味。这是合成人声从「能听」到「动人」的关键。

## 动手：人声清晰度定位

下面这个练习帮你定位「听不清」。咬字本质是节奏化的——这段节奏示意人声的「节奏骨架」，问自己：如果它唱的是歌词，我会在哪里听不清？是辅音（咬字）还是字尾（收声）？把判断写下来——这就是逐句验收的最小单元。注意： 诚实说明：浏览器合成放不出真实人声，咬字与人味的真实练习要在合成人声素材上逐句听；这里先帮你建立「咬字 = 节奏定位」的直觉。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":84,"label":"人声节奏骨架示意：供咬字定位练习","label_en":"Vocal rhythm skeleton sketch: for intelligibility locating","hint":"浏览器合成示意；咬字是节奏化的，真实练习请在合成人声素材上逐句验收，定位听不清是辅音还是字尾问题。","hint_en":"A browser-synthesized sketch; intelligibility is rhythmic, so check real synthetic-vocal material line by line and locate whether unintelligibility is a consonant or ending issue."}
```

## 常见误区

- **「合成人声好听就能直接用。」** —— 能听不等于能用：咬字、换气、权利三关都要过。
- **「呼吸可有可无。」** —— 不给气口，合成人声一口气唱到底，听起来假；人味要故意留。
- **「音效像真的就行。」** —— 像不等于能用：瞬态、尾巴、单声道三关都要查。

## 深入阅读

- [合成人声](../synthetic-vocals/) —— 从试唱到发行，选对人声路线，逐句控制音高、咬字、气息并核验权利。
- [咬字清晰度](../lyric-intelligibility/) —— 从辅音、字尾到逐句验收，定位并修好合成人声的听不懂。
- [换气与句读](../breath-and-phrasing/) —— 气口决定句子怎么被听懂，合成人声默认不会替你呼吸。
- [音效生成](../sound-effects-generation/) —— 生成的音效像不等于能用，瞬态、尾巴、单声道都要查。
- [人声克隆工具](../voice-cloning-tools/) —— 克隆声音在技术上已很成熟，真正的问题是同意与用途。。
- [声音克隆的同意](../voice-cloning-consent/) —— 把用途、期限、撤回和标注写成可查记录；清单不构成法律保证。。
- [为 AI 写词](../lyric-writing-for-ai/) —— 歌词要按演唱来写，重音、换气与韵脚决定合成人声唱不唱得出来。。
- [人声修音](../vocal-tuning-ai/) —— 修音修的是音高与时间，修过头先丢颤音，再丢人味。
- [叠录与和声](../vocal-doubling-and-harmony/) —— 叠录让一条人声变厚，堆到第三层就开始相位打架。
- [AI歌声校对表](../vocal-pronunciation-checksheet/) —— 把歌词、音节、音符和时间点对应起来，逐句修到能唱清、能接回工程。。
- [音效分类与任务单](../sound-design-taxonomy/) —— 把音效需求拆成可执行的分类与任务单，先定验收再选工具。。
- [AI 声音设计](../sound-design-with-ai/) —— 生成纹理容易，能用难，先过单声道和电平这两关。
- [音效验收清单：从能听到能用](../sound-fx-acceptance-checklist/) —— 按触发、时长、电平、循环与权利逐项核对，让音效从'能听到'变成'能进…。
- [拟音与合成层叠](../foley-vs-synth-layering/) —— 拟音负责真实细节，合成负责可控形状，按层叠顺序做取舍。。
- [音色选择](../instrumental-timbres-ai/) —— 采样、合成与生成音色各有所长，选错是角色错位而非音质问题。。
- [瞬态与尾音验收](../transient-tail-acceptance/) —— 用单变量对照测瞬态与尾音，定通过线再决定要不要返工。。
- [本地化配音](../localization-and-dubbing/) —— 合成配音要过三关，时长、重音、发音，还有授权。。
- [口音与语言](../accent-and-language/) —— 合成人声先过语种关，口音是重音与音素的位移，不是音色开关。
- [人机混合演奏](../hybrid-human-ai-performance/) —— 真人加生成声部，先定谁定拍，再用速度图对齐时间。。
- [局部返修单：把“不满意”变成可操作修改](../local-edit-repair-plan/) —— 按时间段写清保留内容、修改目标和接缝检查，控制局部修补的影响范围。。
- [修复伪影](../fixing-artifacts/) —— 先分清是生成伪影还是演奏处理，再决定修还是重生成。

## 下一课预告

第 12 课《母带与响度》是阶段三收官：学怎么对齐参考响度、做动态取舍、按平台标准定真峰值——把成品送到能交付的响度。

## 本课验收

你能做到这三件事就算过关：① 说出合成人声三道关与音效三关；② 解释为什么「人味是故意留的」；③ 完成清晰度练习并说出听不清的可能原因。

## 课程导航

[← 上一课：第 10 课 · 分轨与混音基础](../course-l10-mixing-stems/) · [📋 课程目录](../course-index/) · [下一课：第 12 课 · 母带与响度 →](../course-l12-mastering-loudness/)
:::

::: en
The last lesson mixed stems into something listenable. This one handles two most-underestimated stages: **vocals and SFX**. The core idea: **listenable does not mean usable** — synthetic vocals must pass three gates (intelligibility, breath, rights), SFX must pass three (transient, tail, mono); and **the human touch is kept on purpose, not lost by accident**.

## What you will learn in this lesson

- Master the **three gates for synthetic vocals**: intelligibility, breath and phrasing, rights consent.
- Master the **three gates for SFX**: transient, tail, mono.
- Understand why **the more accurate the machine, the less human touch** — breath and micro-variations must be kept on purpose.
- Complete a **vocal intelligibility exercise**: locate the cause of "can't understand".

## Three gates for synthetic vocals

```image
{"src":"assets/images/course-l11-vocal-sfx.svg","alt":"Three gates for synthetic vocals: intelligibility, breath and phrasing, rights consent; SFX pass transient, tail and mono.","alt_en":"Three gates for synthetic vocals: intelligibility, breath and phrasing, rights consent; SFX pass transient, tail and mono.","caption":"Original diagram: listenable does not mean usable.","caption_en":"Original diagram: listenable does not mean usable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**① Intelligibility.** From consonants and endings to line-by-line acceptance; locate and fix the "can't understand" of synthetic vocals. When unclear, first locate whether it is a consonant or ending issue.

**② Breath and phrasing.** Breath marks decide how a sentence is understood. **Synthetic vocals will not breathe for you by default** — give no breath marks and it sings to the end in one breath, sounding fake.

**③ Rights consent.** A voice can point to a specific person. Before cloning anyone's voice, get consent you can produce. This gate is not about technology but about use and licensing boundaries.

## Three gates for SFX

**① Transient.** Is the attack crisp and right? Test transients with single-variable comparison.

**② Tail.** Does the tail length and reverb fit the scene? A generated SFX that "sounds like" the real thing is not "usable".

**③ Mono.** Level and mono compatibility pass first — many generated SFX sound good in stereo but fall apart when summed to mono.

What a three-gate acceptance record looks like (example: a game "sword swing" SFX):

> - Transient: peak reached within 5ms, crispness matches a "metal sword" → pass
> - Tail: reverb decay 0.8s, fits the game scene's short-reverb space → pass
> - Mono: after summing, level drop within 1.5 dB, no phase cancellation → pass
> - Verdict: usable; archive to the SFX library tagged with the scene type
>
> Write all three gates as "number + verdict" and acceptance stops being a matter of feel.

## The human touch is kept on purpose

The more accurate the machine, the less human touch. **Breath, elastic tempo and micro-deviations** must be kept on purpose, or it sounds "too clean" and thus fake. Tuning fixes pitch and time; over-tuning loses vibrato first, then the human touch. This is the key from "listenable" to "moving".

## Hands-on: locating vocal unintelligibility

This exercise helps you locate "can't understand". Intelligibility is rhythmic — this sketch shows the "rhythm skeleton" of a vocal line; ask: if it were singing lyrics, where would I fail to understand? Consonants (articulation) or endings (release)? Write your judgment — this is the minimal unit of line-by-line acceptance. 注意： Honest note: browser synthesis cannot produce real vocals, so the real intelligibility and humanity exercise is listening line by line on actual synthetic-vocal material; this only builds the "articulation = rhythmic locating" intuition.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q q q q q","bpm":84,"label":"Vocal rhythm skeleton sketch: for intelligibility locating","label_en":"Vocal rhythm skeleton sketch: for intelligibility locating","hint":"A browser-synthesized sketch; intelligibility is rhythmic, so check real synthetic-vocal material line by line and locate whether unintelligibility is a consonant or ending issue.","hint_en":"A browser-synthesized sketch; intelligibility is rhythmic, so check real synthetic-vocal material line by line and locate whether unintelligibility is a consonant or ending issue."}
```

## Common misconceptions

- **"If synthetic vocals sound good I can use them directly."** — Listenable is not usable: intelligibility, breath and rights must all pass.
- **"Breath is optional."** — Without breath marks, synthetic vocals sing in one breath and sound fake; keep the human touch on purpose.
- **"If the SFX sounds real, it is fine."** — Sounding real is not usable: transient, tail and mono must all be checked.

## Further reading

- [Synthetic Vocals](../synthetic-vocals/) — from demo to release, choose the right vocal route and control pitch, articulation and breath line by line, verifying rights.
- [Lyric Intelligibility](../lyric-intelligibility/) — from consonants and endings to line-by-line acceptance; locate and fix unintelligibility.
- [Breath and Phrasing](../breath-and-phrasing/) — breath marks decide how a sentence is understood; synthetic vocals will not breathe for you.
- [Sound Effects Generation](../sound-effects-generation/) — a generated SFX that sounds like the real thing is not usable; check transient, tail and mono.
- [Voice Cloning Tools](../voice-cloning-tools/) — 克隆声音在技术上已很成熟，真正的问题是同意与用途。.
- [Consent for Voice Cloning](../voice-cloning-consent/) — 把用途、期限、撤回和标注写成可查记录；清单不构成法律保证。.
- [Writing Lyrics for AI](../lyric-writing-for-ai/) — 歌词要按演唱来写，重音、换气与韵脚决定合成人声唱不唱得出来。.
- [Tuning Vocals](../vocal-tuning-ai/) — 修音修的是音高与时间，修过头先丢颤音，再丢人味.
- [Doubling and Harmony](../vocal-doubling-and-harmony/) — 叠录让一条人声变厚，堆到第三层就开始相位打架.
- [AI Vocal Pronunciation Checksheet](../vocal-pronunciation-checksheet/) — 把歌词、音节、音符和时间点对应起来，逐句修到能唱清、能接回工程。.
- [Sound Design Taxonomy and Brief](../sound-design-taxonomy/) — 把音效需求拆成可执行的分类与任务单，先定验收再选工具。.
- [Sound Design with AI](../sound-design-with-ai/) — 生成纹理容易，能用难，先过单声道和电平这两关.
- [Sound FX Acceptance Checklist](../sound-fx-acceptance-checklist/) — 按触发、时长、电平、循环与权利逐项核对，让音效从'能听到'变成'能进项目'。.
- [Foley and Synthetic Layering](../foley-vs-synth-layering/) — 拟音负责真实细节，合成负责可控形状，按层叠顺序做取舍。.
- [Choosing Instrumental Timbres](../instrumental-timbres-ai/) — 采样、合成与生成音色各有所长，选错是角色错位而非音质问题。.
- [Transient and Tail Acceptance](../transient-tail-acceptance/) — 用单变量对照测瞬态与尾音，定通过线再决定要不要返工。.
- [Localization and Dubbing](../localization-and-dubbing/) — 合成配音要过三关，时长、重音、发音，还有授权。.
- [Accent and Language](../accent-and-language/) — 合成人声先过语种关，口音是重音与音素的位移，不是音色开关.
- [Hybrid Human and AI Performance](../hybrid-human-ai-performance/) — 真人加生成声部，先定谁定拍，再用速度图对齐时间。.
- [A Local Revision Plan](../local-edit-repair-plan/) — 按时间段写清保留内容、修改目标和接缝检查，控制局部修补的影响范围。.
- [Fixing Artefacts](../fixing-artifacts/) — 先分清是生成伪影还是演奏处理，再决定修还是重生成.

## Next lesson preview

Lesson 12, "Mastering and Loudness", closes stage three: learn to match reference loudness, make dynamic trade-offs and set true peak to platform standards — bring the product to a deliverable loudness.

## Lesson check

You pass if you can do three things: ① state the three vocal gates and three SFX gates; ② explain why "the human touch is kept on purpose"; ③ complete the intelligibility exercise and state possible causes of unintelligibility.

## Course navigation

[← Previous: Lesson 10 · Stems and Mixing Basics](../course-l10-mixing-stems/) · [📋 Catalogue](../course-index/) · [Next: Lesson 12 · Mastering and Loudness →](../course-l12-mastering-loudness/)
:::

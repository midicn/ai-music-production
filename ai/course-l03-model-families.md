---
id: "course-l03-model-families"
site: "ai"
cat: "COURSE"
title: "第 3 课 · 主流模型巡礼"
title_en: "Lesson 3 · Mainstream Model Tour"
summary: "三类模型对照：云端一键、开放权重本地、MIDI 生成，看清产出、成本与权利。"
summary_en: "Three model families compared: cloud one-click, open-weight local, and MIDI generation."
level: "page"
tags: ["课程", "模型", "云端", "本地", "MIDI", "权利"]
tags_en: ["course", "model", "cloud", "local", "MIDI", "rights"]
alias: ["模型巡礼", "三类模型", "course l03"]
order: 3
links: []
sources:
  - https://ai.midicn.com/ai-model-matrix/
  - https://ai.midicn.com/ai-api-cost-map/
updated: "2026-12-12"
reviewed_on: 2026-12-12
next_review: 2027-06-10
freshness: current
source_level: B
---

::: zh

第 2 课你学会了列候选。这一课把候选缩小到**三类模型**——云端一键生成、开放权重本地、MIDI 生成。你不需要记住每个产品的名字（它们变得太快），但要记住每类的**产出物、可控性、成本形态和权利要点**。有了这个框架，任何新模型出现你都能快速归类。

## 这节课你将学到

- 分清**三类模型**的本质差别，而不是背产品名。
- 理解每类的**成本形态**：订阅积分 vs 硬件电费 vs 混合。
- 知道每类的**权利要点**：为什么「能生成」不等于「能商用」。
- 完成一个**成本试算练习**：估算一次生成任务真正跑几遍要花多少。

## 三类模型对照

```image
{"src":"assets/images/course-l03-model-families.svg","alt":"云端一键生成、开放权重本地、MIDI 生成三类模型的产出、可控性、成本与权利对比。","alt_en":"Cloud one-click, open-weight local, and MIDI generation: comparing output, control, cost and rights.","caption":"自绘示意图：三类模型的产出与权利要点不同。","caption_en":"Original diagram: the three families differ in output and rights.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

先看第一类，**云端一键生成**（Suno、Udio、Stable Audio 这类）：你给文字或参考曲，平台直接吐一段成品音频。门槛最低、上手最快，但可控性低，且**权利完全看平台条款**——有的仅限个人非商业，有的要付费才给商用权。

再看第二类，**开放权重 · 本地**（MusicGen、YuE、DiffRhythm 这类）：模型权重 downloadable，跑在你自己的硬件上。隐私好、可离线、可批量，但要自己配环境，且**权重要核对许可**——很多开放权重明确限非商业使用。成本从「订阅积分」变成「硬件 + 电费 + 运维」。

最后是第三类，**MIDI 生成**（MIDI 模型、Magenta、配器辅助这类）：产出的是可编辑音符，不是声音。可控性最高，能进 DAW 逐音改，但你要自己找音色、自己编曲。权利看底层素材与生成方式。

## 成本形态：别只盯单价

很多新手只问「这个模型多少钱一分钟」，其实成本要算**一次任务真正跑几遍**。生成是概率采样，你往往要出 3-5 个候选再筛，还要算返工。下面这个试算工具把这件事做成了可填的表——试着填一个任务：交付工时、候选数、返工率，看看总成本怎么堆起来。注意它用的是虚构教学值，重点是**理解成本结构**，不是记价格。

```cost-calculator
{"title":"总成本试算（虚构教学值）","title_en":"Total-cost sandbox (fictional)","description":"用交付工时、候选数和返工率试算总成本；默认值均为虚构，金额与积分分账，不含税与未列明服务费。","description_en":"Estimate total cost from delivery hours, candidates and rework. All defaults are fictional; cash and credits stay separate, excluding tax and unlisted fees."}
```

## 权利要点：能生成 ≠ 能商用

这是第三课必须埋下的钉子：**模型能生成一段音乐，不代表你把这段音乐用在哪都行。**

- 云端平台：看条款。Udio 曾明确「输出仅限个人非商业使用」；Suno 的商用权跟账号档位走。
- 开放权重：看权重许可。很多模型（如 MusicGen 官方权重）限非商业研究。
- 任何人声克隆：都要先有同意，这跟模型类型无关。

**怎么查**：以云端模型为例，拿到一个模型先查三处——官方定价页的「商用权」说明（哪个档位给商用）、服务条款里的「输出归属」条目、模型卡（Model Card）的限制声明。三处说法不一致时，以条款为准并截图存档。第 13、14 课会专门讲权利，现在你只要养成一个习惯：**选定模型的同时，查清它的商用边界。**

## 常见误区

- **「模型名字越新越好。」** —— 新模型可能权利更紧、更不稳定；适合任务的才是好的。
- **「开放权重 = 免费随便用。」** —— 开放的是权重下载，商用仍看许可，很多限非商业。
- **「成本就是每分钟单价。」** —— 真实成本 = 单价 × 候选数 × 返工 + 工时，只盯单价会严重低估。

## 深入阅读

- [模型横向对照](../ai-model-matrix/) —— 用十轴矩阵比较候选，先过六项硬门再评分。
- [调用成本与配额](../ai-api-cost-map/) —— 计费单位决定成本结构，先算一次任务跑几遍。
- [文本生成音乐模型](../text-to-music-models/) —— 一句话生成音频的路线、版本与权利核对。
- [云端与本地模型](../cloud-vs-local-models/) —— 隐私、成本与迭代的完整取舍。
- [Suno](../model-suno/) —— 根据风格与歌词生成歌曲，Studio支持混音、分轨与部分MIDI导出。
- [Udio](../model-udio/) —— 平台内歌曲生成与编辑；下载停用，输出仅限个人非商业使用。。
- [DiffRhythm](../model-diffrhythm/) —— 十秒出整曲，快得能当草稿机，结构要自己盯。。
- [MusicGen](../model-musicgen/) —— 可本地运行的音乐生成模型；旋律条件需选对应检查点，官方权重为非商业许…。
- [YuE](../model-yue/) —— 先区分 YuE-v1 与 YuE2，再核对部署、文件与权重许可。。
- [Stable Audio](../model-stable-audio/) —— 涵盖音乐、音效与编辑的模型系列；输入、时长和部署方式按具体版本核对。。
- [Stable Audio Open](../model-stable-audio-open/) —— 开放权重的音效与循环模型，四十七秒，商用有门槛。。
- [MusicLM 研究线](../model-musiclm/) —— 从音频续写到文本生成音乐的研究脉络，方法与限制比产品更有用。。
- [Riffusion（早期频谱模型）](../model-riffusion/) —— 介绍早期riffusion-hobby的频谱扩散与音频还原。
- [昆仑万维天工 SkyMusic](../model-kunlun-tiangong/) —— 中文整曲的早期玩家，八十秒规格，版本与入口要看清。。
- [网易天音](../model-netease-tianyin/) —— 作词、编曲、演唱分三段做，中文初稿快，成品要自己收。。
- [腾讯音乐天琴](../model-tme-tianqin/) —— 平台里的工具链：分轨、分析、修音与曲谱，不是一键整曲。。
- [MiniMax Music](../model-minimax-music/) —— 按账户权限选择服务或开放权重路线，核对版本与导出。。
- [Google MusicFX / Lyria 系](../model-google-musicfx/) —— 按具体入口与 Lyria 版本核对人声、时长和导出。。
- [ElevenLabs 音乐与声音](../model-elevenlabs-music/) —— 音效、配音与短音乐，接口化的声音服务。。
- [Magenta](../model-magenta/) —— 研究工具箱：MIDI 与音频都能碰，产出可复现。。
- [MIDI 生成模型](../model-midi-ai/) —— 生成音符而不是音频，能改能移调，但结构要人来收。。
- [配器辅助模型](../model-orchestration-ai/) —— 把钢琴草图分给各声部，省誊抄时间，平衡仍要人听。。
- [歌词辅助模型](../model-lyric-ai/) —— 按主题、韵脚和结构给候选，可唱性与语气仍要人来定。。
- [Demucs 系分轨模型](../model-demucs/) —— 开源分轨模型，离线批量拆出人声、鼓、贝斯与其他。。
- [LALAL.AI 在线分轨](../model-lalal/) —— 上传即拆的在线分轨服务，人声、伴奏与多种乐器分开。。
- [DiffSinger 开源歌声合成](../model-diff-singer/) —— 本地歌声合成体系；现成声库可推理，自建声库另需录音标注。。
- [ACE Studio（合成演唱）](../model-ace-studio/) —— 把歌词和旋律唱出来，音高曲线可以手绘。。
- [歌声合成：VOCALOID 系](../model-vocaloid-family/) —— 画音符、填歌词得到可控人声；咬字与表情靠手调，许可证按声库核对。。
- [Adobe 人声增强](../model-adobe-enhance/) —— 一键去掉房间声与底噪，把手机录音修到能播的程度。。
- [iZotope 的 AI 助手](../model-izotope-ai/) —— 修复、混音与母带里的助手，把判断变成可修改的建议。。

## 下一课预告

第 4 课《第一段可验证曲》是阶段一的实战：把前三课学的路线、选型、模型知识合起来，独立完成「需求 → 生成 → 盲听筛选 → 导出」的第一版可交付曲。

## 本课验收

你能做到这三件事就算过关：① 说出三类模型及各自产出物；② 解释为什么「能生成」不等于「能商用」，各举一例；③ 完成成本试算并说出真实成本由哪几项构成。

## 课程导航

[← 上一课：第 2 课 · 工具地图与选型方法](../course-l02-tool-selection/) · [📋 课程目录](../course-index/) · [下一课：第 4 课 · 第一段可验证曲 →](../course-l04-first-track/)

## 三类模型的最小和弦素材

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "chord", "root": "C4", "quality": "maj", "label": "C 大三和弦", "label_en": "C major triad", "hint": "浏览器合成示意；以同一三和弦为最小素材，观察不同模型家族对音色与和声的处理。", "hint_en": "Browser-synthesised illustration; use the same triad as minimum material to compare how model families handle timbre and harmony."}
```

:::

::: en

In lesson two you learned to list candidates. This lesson narrows them to **three model families** — cloud one-click, open-weight local, and MIDI generation. You do not need to memorize every product name (they change too fast), but you must remember each family's **output, control, cost shape and rights**. With this frame, you can classify any new model quickly.

## What you will learn in this lesson

- Tell apart the **three model families** by essence, not by product name.
- Understand each family's **cost shape**: subscription credits vs hardware and power vs a mix.
- Know each family's **rights**: why "can generate" does not equal "can use commercially".
- Complete a **cost sandbox exercise**: estimate how much a generation task really costs when it runs several times.

## The three families compared

```image
{"src":"assets/images/course-l03-model-families.svg","alt":"Cloud one-click, open-weight local, and MIDI generation: comparing output, control, cost and rights.","alt_en":"Cloud one-click, open-weight local, and MIDI generation: comparing output, control, cost and rights.","caption":"Original diagram: the three families differ in output and rights.","caption_en":"Original diagram: the three families differ in output and rights.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

**Cloud one-click** (Suno, Udio, Stable Audio and the like): you give text or a reference track and the platform returns a finished audio piece. Lowest barrier, fastest to start, but low control, and **rights depend entirely on platform terms** — some are personal non-commercial only, some require a paid tier for commercial use.

**Open-weight · local** (MusicGen, YuE, DiffRhythm and the like): the weights are downloadable and run on your own hardware. Better privacy, offline and batch-friendly, but you configure the environment yourself, and **you must check the weight license** — many open weights are explicitly non-commercial. Cost shifts from "subscription credits" to "hardware + power + maintenance".

**MIDI generation** (MIDI models, Magenta, orchestration assists): the output is editable notes, not sound. Highest control — you can edit note by note in a DAW — but you must find timbres and arrange yourself. Rights depend on underlying material and generation method.

## Cost shape: do not watch only the unit price

Many beginners only ask "how much per minute". Real cost is **how many times one task actually runs**. Generation is probabilistic sampling; you often produce 3-5 candidates before picking, plus rework. This sandbox makes that fillable — try a task: delivery hours, candidate count, rework rate, and watch total cost stack up. It uses fictional teaching values; the point is to **understand cost structure**, not memorize prices.

```cost-calculator
{"title":"Total-cost sandbox (fictional)","title_en":"Total-cost sandbox (fictional)","description":"Estimate total cost from delivery hours, candidates and rework. All defaults are fictional; cash and credits stay separate, excluding tax and unlisted fees.","description_en":"Estimate total cost from delivery hours, candidates and rework. All defaults are fictional; cash and credits stay separate, excluding tax and unlisted fees."}
```

## Rights: can generate ≠ can use commercially

This is the nail lesson three must drive in: **a model generating a piece of music does not mean you can use it anywhere.**

- Cloud platforms: read the terms. Udio once stated "output for personal non-commercial use only"; Suno's commercial rights follow the account tier.
- Open weights: read the license. Many models (such as MusicGen's official weights) are limited to non-commercial research.
- Any voice cloning: requires consent first, regardless of model type.

**How to check**: with a cloud model, check three places first — the "commercial rights" note on the official pricing page (which tier grants commercial use), the "output ownership" clause in the terms of service, and the restriction statements on the model card. When the three disagree, the terms prevail; screenshot and archive them. Lessons 13 and 14 cover rights in depth; for now build one habit: **when you pick a model, check its commercial boundary.**

## Common misconceptions

- **"The newer the model name, the better."** — New models may have tighter rights and less stability; fit to the task wins.
- **"Open weights = free to use however."** — Weights are open to download; commercial use still depends on the license, often non-commercial.
- **"Cost is just the per-minute price."** — Real cost = price × candidates × rework + labor; watching only the price badly underestimates it.

## Further reading

- [Model Matrix](../ai-model-matrix/) — compare candidates with a ten-axis matrix; pass six hard gates before scoring.
- [API Cost and Quota](../ai-api-cost-map/) — billing units shape cost structure; count how many times a task really runs.
- [Text-to-Music Models](../text-to-music-models/) — routes, versions and rights checks for one-line generation.
- [Cloud vs Local Models](../cloud-vs-local-models/) — the full trade-off of privacy, cost and iteration.
- [Suno](../model-suno/) — 根据风格与歌词生成歌曲，Studio支持混音、分轨与部分MIDI导出.
- [Udio](../model-udio/) — 平台内歌曲生成与编辑；下载停用，输出仅限个人非商业使用。.
- [DiffRhythm](../model-diffrhythm/) — 十秒出整曲，快得能当草稿机，结构要自己盯。.
- [MusicGen](../model-musicgen/) — 可本地运行的音乐生成模型；旋律条件需选对应检查点，官方权重为非商业许可。.
- [YuE](../model-yue/) — 先区分 YuE-v1 与 YuE2，再核对部署、文件与权重许可。.
- [Stable Audio](../model-stable-audio/) — 涵盖音乐、音效与编辑的模型系列；输入、时长和部署方式按具体版本核对。.
- [Stable Audio Open](../model-stable-audio-open/) — 开放权重的音效与循环模型，四十七秒，商用有门槛。.
- [The MusicLM Research Line](../model-musiclm/) — 从音频续写到文本生成音乐的研究脉络，方法与限制比产品更有用。.
- [Riffusion (early spectrogram model)](../model-riffusion/) — 介绍早期riffusion-hobby的频谱扩散与音频还原.
- [Kunlun Tiangong SkyMusic](../model-kunlun-tiangong/) — 中文整曲的早期玩家，八十秒规格，版本与入口要看清。.
- [NetEase Tianyin](../model-netease-tianyin/) — 作词、编曲、演唱分三段做，中文初稿快，成品要自己收。.
- [TME Tianqin](../model-tme-tianqin/) — 平台里的工具链：分轨、分析、修音与曲谱，不是一键整曲。.
- [MiniMax Music](../model-minimax-music/) — 按账户权限选择服务或开放权重路线，核对版本与导出。.
- [Google MusicFX / Lyria](../model-google-musicfx/) — 按具体入口与 Lyria 版本核对人声、时长和导出。.
- [ElevenLabs Music and Sound](../model-elevenlabs-music/) — 音效、配音与短音乐，接口化的声音服务。.
- [Magenta](../model-magenta/) — 研究工具箱：MIDI 与音频都能碰，产出可复现。.
- [Symbolic MIDI Generation](../model-midi-ai/) — 生成音符而不是音频，能改能移调，但结构要人来收。.
- [Orchestration Assistants](../model-orchestration-ai/) — 把钢琴草图分给各声部，省誊抄时间，平衡仍要人听。.
- [Lyric Assistants](../model-lyric-ai/) — 按主题、韵脚和结构给候选，可唱性与语气仍要人来定。.
- [Demucs-Family Stem Separation](../model-demucs/) — 开源分轨模型，离线批量拆出人声、鼓、贝斯与其他。.
- [LALAL.AI Online Stem Separation](../model-lalal/) — 上传即拆的在线分轨服务，人声、伴奏与多种乐器分开。.
- [DiffSinger](../model-diff-singer/) — 本地歌声合成体系；现成声库可推理，自建声库另需录音标注。.
- [ACE Studio](../model-ace-studio/) — 把歌词和旋律唱出来，音高曲线可以手绘。.
- [Singing Synthesis: VOCALOID and Synthesizer V](../model-vocaloid-family/) — 画音符、填歌词得到可控人声；咬字与表情靠手调，许可证按声库核对。.
- [Adobe Enhance Speech](../model-adobe-enhance/) — 一键去掉房间声与底噪，把手机录音修到能播的程度。.
- [iZotope Assistants](../model-izotope-ai/) — 修复、混音与母带里的助手，把判断变成可修改的建议。.

## Next lesson preview

Lesson 4, "First Verifiable Track", is the stage-one practice: combine the routes, selection and model knowledge from the first three lessons to independently complete "brief → generate → blind-listen → export" for your first deliverable.

## Lesson check

You pass if you can do three things: ① name the three families and each one's output; ② explain why "can generate" ≠ "can use commercially", with one example each; ③ complete the cost sandbox and state which items make up real cost.

## Course navigation

[← Previous: Lesson 2 · Tool Map and Selection Method](../course-l02-tool-selection/) · [📋 Catalogue](../course-index/) · [Next: Lesson 4 · First Verifiable Track →](../course-l04-first-track/)

## Minimum chord material across model families

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "chord", "root": "C4", "quality": "maj", "label": "C 大三和弦", "label_en": "C major triad", "hint": "浏览器合成示意；以同一三和弦为最小素材，观察不同模型家族对音色与和声的处理。", "hint_en": "Browser-synthesised illustration; use the same triad as minimum material to compare how model families handle timbre and harmony."}
```

:::
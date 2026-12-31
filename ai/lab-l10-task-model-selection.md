---
id: "lab-l10-task-model-selection"
site: "ai"
cat: "COURSE"
title: "第 10 课 · 按任务选模型：歌曲小样、纯音乐、人声、影视、游戏、音效、分轨与修复"
title_en: "Lesson 10 · Choosing a Model by Task: Song Demos, Instrumentals, Vocals, Film, Games, SFX, Stems and Restoration"
summary: "从交付物反推能力、编辑性、硬件与许可，用两三轮同题小测选出合适模型。"
summary_en: "Work backwards from the deliverable to capability, editability, hardware and licence, then pick with same-brief trials."
level: "page"
tags: ["课程", "模型选型", "任务匹配", "工具对比", "授权"]
tags_en: ["course", "model selection", "task fit", "tool comparison", "licensing"]
alias: ["AI 音乐实验室第 10 课", "按任务选模型", "音乐模型对比", "lab l10"]
order: 111
links: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://huggingface.co/stabilityai/stable-audio-open-1.0
  - https://github.com/ace-step/ACE-Step
  - https://github.com/multimodal-art-projection/YuE
  - https://github.com/facebookresearch/demucs
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

模型列表每隔几周就会变，排行榜也经常把不同任务混在一起比较：拿「30 秒器乐质感」的分数去选一首带中文人声的完整歌曲，结果通常失望。这一课不给你一张「最强模型」表，而是教你用任务反推选型，并把选型结果变成可复查的记录。

> 版本与许可提醒：下面提到的模型只作为**任务类型的代表**，不是排名；同一项目的不同版本、不同权重可能有不同许可。例如 MusicGen 多个官方权重为 CC BY-NC 4.0，Stable Audio Open 1.0 使用带条件的 Stability AI Community License，ACE-Step v1 为 Apache 2.0，YuE 系不同版本/组件的代码与权重许可可能不同，Demucs 代码 MIT 但权重与训练数据说明需另行核对。使用前以官方模型卡为准。

## 学习目标

- 把「我想要一首歌/一段配乐/一个音效」翻译成模型需要的能力清单；
- 区分生成混合成品、生成人声/干声、生成分轨、生成 MIDI 与后处理修复几类任务；
- 用 P0 过滤 + 加权评分 + 同题短测，在 2–3 个候选里做选择；
- 识别「演示好听」与「本地可用」之间的差距；
- 在选型记录里写清硬件、版本、许可、费用和退出方案。

## 前置条件

- 完成第 4 课的 brief 与第 8–9 课的后期流程认知；
- 有 1–2 个本地模型，以及至少一个云端工具账号；
- 准备 `00-brief/MODEL-CHOICE.md` 和 15 秒同一测试片段。

## 一、任务类型与模型能力地图

| 任务 | 需要的核心能力 | 常见模型方向（示例，非排名） | 关键限制/风险 | 交付前重点检查 |
|---|---|---|---|---|
| 歌曲小样（有词有唱） | 歌词对齐、结构、人声与伴奏混合、语言支持 | ACE-Step、YuE、DiffRhythm 等歌词/歌曲生成模型 | 版本/许可差异大；干声与分轨导出能力不同；显存较高；人声可能不自然 | 歌词咬字、结构完整、是否能导出可编辑素材、平台/权重许可 |
| 纯音乐/氛围底稿 | 文本→器乐、短片段质量、风格跟随 | MusicGen、Stable Audio Open 等文本生成音乐/音频模型 | 多数不擅长精确长结构和逐音编辑；许可可能非商用；风格漂移 | 结构/能量是否可用、是否需局部重绘、权重许可 |
| 人声/演唱替换 | 歌词→干声、换气、语言、音色控制 | 歌曲生成模型导出的干声、专门歌声合成/语音转换工具 | 声音同意与真人模仿风险最高；导出可能只是混合成品 | 声音授权/同意、发音、是否可导出干声、平台条款 |
| 影视/视频配乐 | 时长控制、段落进入、情绪曲线、可剪辑 | 文生音乐 + 分段生成 + DAW 编曲；部分支持参考/续写 | 模型不懂画面时间码，必须用 cue 表与 DAW 对齐 | 同步点、开头/结尾、无人声版、分轨与交付规格 |
| 游戏音频 | 循环无缝、分层、可切换状态、短音效 | 文本生成器 + 循环/音效生成 + 切片编辑 | 循环点爆音、尾音、响度一致；运行时格式 | loop 接缝、层间响度、引擎导入格式与授权 |
| 音效/环境声 | 非音乐纹理、短事件、可叠层 | Stable Audio Open、AudioGen 等文本生成音频 | 生成结果是混合纹理，难以拆成事件；长度有限 | 是否有目标质感、噪声、是否可循环、能否叠层 |
| 分轨/修复 | 从混合音频拆声部、去噪/修复 | Demucs 等分离/修复模型 | 分离有串音/伪影；代码许可与权重/数据条款分开；不能改变原素材权利 | 求和残差、独听/合听、输出是否满足后期 |
| MIDI/编曲素材 | 可编辑音符、和声/节奏骨架 | MIDI 生成模型、音频转 MIDI 工具 | 不提供成品音色；转谱会误判复音/鼓；需 DAW 校对 | 音符是否正确、量化、音色权属与编曲能力 |

## 二、从交付物反推：五步选型法

### 第 1 步：写清 P0（不过就淘汰）

从第 4 课 brief 提取不能让步的条件，例如：

- 必须生成中文人声，且可导出至少一条人声干声或分轨；
- 必须允许商业使用且无需另行联系厂商；
- 本机显存 12 GB 内能完成 30 秒以内生成；
- 必须离线运行，素材不能上传。

把候选模型按 P0 逐个过：**任何一条不满足就淘汰**，不要用「声音很好听」补偿「授权不允许商用」。

### 第 2 步：建立 2–4 个候选短名单

每个任务保留不超过 3 个候选：一个本地主力、一个本地备选（或更轻量档）、一个云端兜底。候选太多只会增加测试负担。

### 第 3 步：同题短测（15 秒）

- 用同一 brief、同一段歌词/提示、同一目标时长；
- 本地记录 revision、精度、峰值显存、耗时；云端记录模型名、日期、套餐、实际费用；
- 每候选至少 2 条（若支持种子则固定/对照一次），避免被单次随机结果误导；
- 先看 P0，再看听感：结构、音色、人声、可控性、可编辑性、速度/成本、许可。

### 第 4 步：加权评分（只对通过 P0 的候选）

| 维度 | 权重示例 | 评分依据 |
|---|---|---|
| 交付匹配（结构/时长/声部） | 25% | 是否直接满足 brief 的核心功能 |
| 声音与制作质量 | 20% | 在目标播放环境下的听感，不只看响度 |
| 可控性 | 15% | 提示遵循、局部重绘/续写、参数可复现 |
| 可编辑/交接 | 15% | 干声、分轨、MIDI、工程导出 |
| 权利与合规 | 15% | 权重许可、训练数据说明、平台条款与披露 |
| 速度/显存/成本 | 10% | 真实测得的耗时、峰值显存与费用 |

权重按项目调整：商业发行时「权利与合规」可提高，保密度高的项目「是否可离线」应放进 P0。

### 第 5 步：写选型记录与退出方案

```
任务：
P0（必须满足）：
候选与版本/日期：
短测输入与结果：
加权得分与排序：
选定方案：
备选/退出方案（若模型下架、许可变化或显存不足）：
需要回填的实测数据：
```

## 三、演示效果不等于你的本地效果

- **官方演示**通常经过挑选、剪辑或多次生成，不能代表你的提示、语言、时长和硬件下的平均表现；
- **量化/小显存版本**可能比官方演示明显差，按第 2 课同题对比再决定；
- **模型更新**会改变默认参数与行为；选型记录必须写 revision/日期；
- **云端配额与条款**会变，不要把已上线项目绑死在单一平台；
- **任务拆解优于换更大模型**：长曲分成段落、复杂编曲进 DAW、人声与伴奏分开做，往往比寻找「全能模型」更可靠。

## 四、按场景的补充检查

- **影视/视频**：先做 cue 表（进入点、对白空档、收尾点），生成 10–20 秒段落再在 DAW 对齐；交付前必须有无对白冲突的无人声版与分轨（如合同要求）。
- **游戏**：确认循环点、首尾样本、采样率（常见 48 kHz）、是否要求单声道/分层；不要只交一条 3 分钟成品。
- **音效**：一次只生一个质感目标，多候选筛选后叠层；记录是否含音乐成分，避免把音乐当纯音效用于游戏。
- **歌曲**：先测副歌 10 秒试唱，再决定是否值得生成整首；不要只看整首试听里的高潮片段。
- **分轨/修复**：先确认原素材你有权处理；模型只解决技术分离，不解决版权。

## 五、授权与采购边界

- **权重许可 ≠ 代码许可 ≠ 平台条款**：选型时三列分开写，不用一句「开源」概括；
- **商业限制要落到用途**：广告、客户交付、SaaS、企业内部使用可能分别被条款区分；
- **训练数据披露**：模型卡没披露不等于没有版权风险；高风险商业项目应把这些写成待确认问题，而不是假设安全；
- **云端导出与再授权**：确认平台是否允许客户再分发、是否要求署名/AI 披露、免费层是否限制商用；
- 本课是选型方法，不构成法律意见。

## 本课验收

- [ ] 我为自己的真实任务写了 P0 清单，并至少淘汰了一个不满足硬条件的候选；
- [ ] 我在同一 brief 下对 2–3 个候选做了 15 秒短测，记录了版本、显存/费用和结果；
- [ ] 我用加权表选了方案，并写了一个可执行的备选/退出方案；
- [ ] 我区分了「混合成品、干声、分轨、MIDI」交付能力，没有被演示视频误导；
- [ ] 我在选型记录中分别写了代码许可、权重许可和平台条款；
- [ ] 我知道哪些结论还缺实测数据，没有编造对比分数。

下一课把「凭感觉选」升级为可复查的同题盲测：怎样隐藏品牌偏见、统一参数、计分并得出可信结论。

返回[栏目目录](../lab-index/)；上一课：[第 9 课 · 混音、母带与交付](../lab-l09-mix-master-delivery/)。

## 选型小测的节奏基准

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q e e q q e e q", "bpm": 100, "label": "选型测试节奏型", "label_en": "Selection-test rhythm", "hint": "浏览器合成示意；同题小测固定节奏型、速度与结尾，模型间才具可比性。", "hint_en": "Browser-synthesised illustration; fix rhythm, tempo and ending across models so the comparison is fair."}
```

:::

::: en

Model lists change every few weeks, and leaderboards mix tasks: using a "30-second instrumental texture" score to choose a full Chinese vocal song usually disappoints. This lesson does not give a "best model" table; it teaches task-driven selection and turns the choice into an auditable record.

> Version and licence note: models below represent **task types**, not rankings; versions and checkpoints within a project can have different licences. Several official MusicGen weights are CC BY-NC 4.0; Stable Audio Open 1.0 uses the conditional Stability AI Community License; ACE-Step v1 is Apache 2.0; YuE code and weights differ across releases/components; Demucs code is MIT while weights and training-data notes need separate checking. Always verify the official model card.

## Learning goals

- Translate "I want a song / score / sound effect" into a capability checklist;
- Separate mixed output, vocals/dry stems, separated stems, MIDI and post-processing tasks;
- Choose among 2–3 candidates with P0 filtering + weighted scoring + short same-brief tests;
- Recognise the gap between a good demo and a usable local result;
- Record hardware, version, licence, cost and an exit plan.

## Prerequisites

- Lesson 4 brief and the post-production view from Lessons 8–9;
- One or two local models and at least one cloud tool account;
- Create `00-brief/MODEL-CHOICE.md` and a 15-second test pack.

## 1. Task types and capability map

| Task | Core capability needed | Model directions (examples, not ranking) | Key limits/risks | Check before delivery |
|---|---|---|---|---|
| Song demo (lyrics + vocals) | Lyric alignment, structure, vocal/backing mix, language support | Lyric/song models such as ACE-Step, YuE, DiffRhythm | Versions/licences vary; dry/stem export differs; higher VRAM; vocals may sound unnatural | Diction, structure, editable assets, weight/platform licences |
| Instrumental/atmosphere bed | Text-to-instrumental, short-clip quality, style following | Text-to-music/audio models such as MusicGen, Stable Audio Open | Often weak on precise long form/note edits; licence may be non-commercial; style drift | Structure/energy usable? inpainting needed? weight licence |
| Vocals/singing replacement | Lyrics-to-vocal, breath, language, timbre control | Dry vocals from song models, dedicated singing synthesis/voice conversion | Highest consent/impersonation risk; export may be mixed-only | Voice consent, diction, dry export, platform terms |
| Film/video score | Duration control, section entries, emotional arc, editing | Text-to-music + sections + DAW; some reference/continuation | Models do not know picture timecode; align with cue sheet + DAW | Sync points, start/end, instrumental, stems and spec |
| Game audio | Seamless loops, layers, state changes, short SFX | Text generators + loop/SFX generation + slicing | Loop clicks, tails, loudness consistency; runtime formats | Loop seam, layer loudness, engine formats and licence |
| SFX/ambience | Non-musical texture, short events, layering | Text-to-audio models such as Stable Audio Open, AudioGen | Output is a blended texture, hard to split; limited length | Target texture, noise, loopability, layering |
| Stems/restoration | Split a mix, denoise/repair | Separation/repair models such as Demucs | Bleed/artefacts; code vs weight/data terms; separation does not transfer rights | Sum/residual, solo/combined, fit for post |
| MIDI/arrangement | Editable notes, harmony/rhythm skeleton | MIDI generation, audio-to-MIDI | No finished timbre; polyphony/drum errors; needs DAW correction | Note accuracy, quantisation, sound rights, arranging skill |

## 2. Work backwards from the deliverable: five-step selection

### Step 1: write P0 (fail = eliminate)

Pull non-negotiables from the Lesson 4 brief, e.g.:

- Must generate Chinese vocals and export at least a dry vocal or stem;
- Must permit commercial use without contacting the vendor;
- Must finish a ≤30-second generation on 12 GB VRAM;
- Must run offline; assets cannot be uploaded.

Check every candidate against P0: **one failure eliminates it**; never let "sounds great" compensate for "licence forbids commercial use".

### Step 2: shortlist 2–4 candidates

Keep no more than three per task: one local main, one local backup (or lighter tier), one cloud fallback. More candidates only add test burden.

### Step 3: same-brief 15-second trial

- Same brief, lyrics/prompt and target duration;
- Local: revision, precision, peak VRAM, elapsed; cloud: model name, date, plan, actual cost;
- At least 2 outputs per candidate where possible (fixed/paired seed if supported);
- Check P0 first, then listening: structure, timbre, vocals, controllability, editability, speed/cost, licence.

### Step 4: weighted scoring (only P0 survivors)

| Dimension | Example weight | Evidence |
|---|---|---|
| Deliverable fit (structure/length/voices) | 25% | Directly satisfies the brief's core function |
| Sound and production quality | 20% | On target playback, not just loudness |
| Controllability | 15% | Prompt following, inpainting/continuation, reproducible settings |
| Editability/handoff | 15% | Dry vocal, stems, MIDI, session export |
| Rights/compliance | 15% | Weight licence, training-data notes, platform terms, disclosure |
| Speed/VRAM/cost | 10% | Measured time, peak VRAM and fees |

Adjust weights per project: raise rights/compliance for commercial release; make offline operation a P0 for high confidentiality.

### Step 5: write the choice and exit plan

```
Task:
P0 (must satisfy):
Candidates/version/date:
Trial input and results:
Weighted score and ranking:
Chosen route:
Backup/exit plan (model removed, licence change, VRAM limit):
Measured data still to fill:
```

## 3. Demo quality is not your local quality

- **Official demos** are usually cherry-picked, edited or generated many times; they do not predict average results for your prompt, language, length and hardware;
- **Quantised/small-VRAM versions** can be clearly worse; compare under Lesson 2;
- **Model updates** change defaults and behaviour; record revision/date;
- **Cloud quotas and terms change**; do not lock a live project to one platform;
- **Task decomposition beats a bigger model**: sections for long form, DAW for arrangement, separate vocal/backing work — often more reliable than hunting a do-everything model.

## 4. Scenario checks

- **Film/video**: write a cue sheet (entries, dialogue gaps, endings), generate 10–20 second sections and align in a DAW; deliver a dialogue-free instrumental and stems if contracted.
- **Games**: confirm loop points, start/end samples, sample rate (48 kHz common), mono/layering requirements; do not deliver only a three-minute mix.
- **SFX**: one texture target per generation, select multiple candidates and layer; note any musical content so it is not used as pure SFX by mistake.
- **Songs**: test a 10-second chorus first before generating a full song; do not judge from the best moment of a full demo.
- **Stems/restoration**: confirm you may process the source; a model solves separation, not copyright.

## 5. Licensing and procurement boundaries

- **Weight licence ≠ code licence ≠ platform terms**: keep three columns, never collapse them into "open source";
- **Commercial limits apply to use**: ads, client delivery, SaaS and internal enterprise use may be treated differently;
- **Training-data disclosure**: no disclosure does not mean no risk; record open questions for high-risk commercial work instead of assuming safety;
- **Cloud export and sublicensing**: check client redistribution, attribution/AI disclosure and free-tier commercial limits;
- This is a selection method, not legal advice.

## Self-check

- [ ] I wrote P0 for my real task and eliminated at least one candidate on a hard constraint;
- [ ] I ran 15-second same-brief trials on 2–3 candidates and recorded version, VRAM/cost and results;
- [ ] I chose with a weighted table and wrote an actionable backup/exit plan;
- [ ] I distinguished mixed output, dry vocal, stems and MIDI, and was not misled by demo videos;
- [ ] I recorded code licence, weight licence and platform terms separately;
- [ ] I know which conclusions still lack measurements and invented no comparison scores.

Next, upgrade "I feel it is better" to an auditable same-brief blind test: hide brand bias, fix parameters, score and reach a credible conclusion.

Back to [the catalogue](../lab-index/); previous: [Lesson 9 · Mixing, Mastering and Delivery](../lab-l09-mix-master-delivery/).

## Rhythm basis for model selection

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q e e q q e e q", "bpm": 100, "label": "选型测试节奏型", "label_en": "Selection-test rhythm", "hint": "浏览器合成示意；同题小测固定节奏型、速度与结尾，模型间才具可比性。", "hint_en": "Browser-synthesised illustration; fix rhythm, tempo and ending across models so the comparison is fair."}
```

:::

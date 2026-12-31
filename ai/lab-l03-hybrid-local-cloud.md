---
id: "lab-l03-hybrid-local-cloud"
site: "ai"
cat: "COURSE"
title: "第 3 课 · 本地模型与云端工具的混合工作流"
title_en: "Lesson 3 · Hybrid Workflows: Local Models and Cloud Tools"
summary: "按敏感度、质量、迭代次数与授权把任务分给本地或云端，用交接规范控风险。"
summary_en: "Route tasks between local models and cloud tools by sensitivity, quality, iterations and licence, with a clear handoff spec."
level: "page"
tags: ["课程", "本地部署", "云端工具", "混合工作流", "数据边界"]
tags_en: ["course", "local deployment", "cloud tools", "hybrid workflow", "data boundary"]
alias: ["AI 音乐实验室第 3 课", "本地与云端", "混合工作流", "lab l03"]
order: 104
links: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://huggingface.co/stabilityai/stable-audio-open-1.0
  - https://stability.ai/license
  - https://ffmpeg.org/
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

很多人把「本地部署」和「云端工具」当成站队问题：要么全部自己跑，要么全部交给平台。实际做项目时，更常见的答案是**混合**：把需要保密、要反复试参数或希望掌控权重的环节留在本地；把本地难做的人声、长曲、快速多候选或临时算力交给云端。关键是让每一次交接都可控。

## 学习目标

- 用五个维度判断一个任务应该本地做、云端做，还是两边各做一段；
- 给素材分级，知道什么绝对不能上传到第三方；
- 按统一音频规格与元数据在本地、云端、DAW 之间交接，避免二次降质；
- 给一条混合流程算清时间、金钱和返工成本；
- 保留可审计的生成记录，避免平台条款变化或账号变更导致项目断档。

## 前置条件

- 完成第 2 课，本地至少有一个可运行模型，知道它的权重许可；
- 有一个待做的短项目（30–60 秒即可），以及至少一个云端工具的可用账号；
- 准备一个 `00-brief/DATA-ROUTING.md` 文件用来写你的分流表。

## 一、决策框架：五个问题决定任务放哪里

| 维度 | 偏向本地 | 偏向云端 | 需要额外确认 |
|---|---|---|---|
| 素材敏感度 | 未发行作品、客户保密稿、个人声音、未公开歌词 | 公开提示词、已授权或可公开的参考 | 上传即可能进入平台留存/审核；看条款与隐私设置 |
| 质量与任务 | 短片段、纯音乐、音效、分轨、局部返修 | 整首歌曲、复杂人声、需要最新大模型 | 平台展示效果≠你的任务效果，必须同题试听 |
| 迭代方式 | 大量固定提示/参数扫描、离线批处理 | 少量快速探索、界面交互调整 | 按「每次迭代成本 × 预计次数」算，不按单次价格 |
| 权利与输出 | 权重许可清楚、可下载原始文件 | 账号套餐包含所需用途与导出 | 免费/个人套餐可能不含商业使用；以当前官方条款为准 |
| 运维能力 | 有合适显卡、愿意维护环境 | 不想折腾依赖、显存不足或只在临时电脑上工作 | 网络、队列、平台下线/改模型都是风险 |

一个简单的判定顺序：

1. **素材不能离开控制范围？** 是 → 本地或完全离线的方案；没有合适本地模型就缩小任务范围，而不是直接上传。
2. **任务是本地明显短板（如完整歌曲人声）且素材可上传？** 是 → 云端生成候选，导出无损文件回本地筛选与编辑。
3. **需要几十次参数扫描？** 本地固定成本通常更可控；云端先小批量试，确认方向再加量。
4. **最终交付必须可复查来源？** 无论哪边生成，都把模型/平台、日期、提示、参数、许可记录写进项目档案。

## 二、先做素材分级：三色数据边界

在 `00-brief/DATA-ROUTING.md` 中列出本项目会用到的素材，并按下面三色标记：

- **红色 · 不得上传第三方**：客户未公开材料、受 NDA 约束的脚本/音频、未取得同意的真人声音、可识别个人信息的截图、来源不明的参考曲。
- **黄色 · 确认后才能上传**：已购素材（核对平台是否允许上传做 AI 处理）、带署名要求的参考音频、签约歌手的试唱、内部项目但客户允许使用 AI 云服务。
- **绿色 · 可以上传**：你自己写的通用提示词、公开版权/CC0 素材、无敏感信息且已授权的测试音频。

每项素材至少记录：文件名、来源、权利人、许可、是否可上传、上传到哪个平台、日期。**「只上传一小段」不是匿名化**；人声、旋律与歌词仍可能识别作品或人物。

## 三、统一交接规范：不让文件在搬运中损失

### 1. 音频交付规格

- **原始生成结果**：保留平台/模型导出的原始无损格式，不覆盖；若是云端只给压缩格式，记录下来，并尽早导出可用无损版本。
- **跨工具中间文件**：优先 WAV（PCM）或 FLAC；采样率跟随源与后续流程，常见交付为 44.1 kHz 或 48 kHz、24-bit。不要在本地、云端之间来回转成 MP3/AAC。
- **电平**：中间素材保留约 −6 dBFS 峰值余量，避免平台导出时已经限幅/响度归一，进 DAW 后难以判断动态。
- **命名**：`项目_任务_来源_版本_日期.wav`，例如 `ad30_vocal_cloudA_v03_20261217.wav`；不要把 `final_final_2.wav` 当版本管理。

### 2. 每次交接必带的元数据

```
资产名 / 文件名：
来源：本地模型 + revision，或云端平台 + 页面显示模型名
生成日期：
提示词 / 歌词 / 参考文件：
可见参数（时长、步数、种子、风格强度等）：
导出格式与采样率：
账号套餐与适用条款版本（云端）：
计划用途与地域：
听感结论与待修问题：
```

### 3. 三个可直接套用的混合配方

**配方 A · 云端出候选，本地做精修（最常用）**

1. 云端用 3–5 个差异明显的提示生成短候选，只用来找方向；
2. 选定后导出 WAV，记录平台、日期、提示和账号套餐；
3. 回本地跑分轨/修复/局部返修，再进 DAW 补编曲与混音；
4. 最终交付以本地工程和原始素材为底，不依赖平台在线工程。

**配方 B · 本地做底稿，云端补人声（人声已授权且允许上传）**

1. 本地生成伴奏/结构小样，固定时长、速度与调性；
2. 只用绿色素材上传：上传伴奏与原创歌词，不上传无关保密信息；
3. 云端生成 2–3 条人声候选，导出原始音轨与干声（若套餐支持）；
4. 回本地核对发音、换气、节拍，再决定采用或重新生成；不要在云端反复叠加后期。

**配方 C · 全本地保密流程**

1. 只使用许可清楚的本地模型，断网运行；
2. 接受质量或时长上限，把任务拆成短片段、分轨与更多人工编辑；
3. 任何外部参考只留在本地，不粘进在线服务；
4. 交付时注明工具链与许可，不把「本地」误写成「无版权」。

## 四、成本与时间：算总账，不算单次标价

写一个简单的估算表，每完成一个项目回填实际值：

```
云端：订阅/按次费用 + 失败重跑次数 + 下载与整理时间
本地：设备折旧（可选）+ 电费（可选）+ 排队/生成时间 + 环境维护时间
人工：写提示、筛选、返修、听审、导出与授权核对的小时数
返工：因素材不合规、格式错误、平台改版造成的重做成本
```

很多团队只比较「一次生成多少钱」，忽略了筛选和返修。一个便宜但需要 20 次返修的方案，通常比一次贵一点但能导出干声和可编辑文件的方案更贵。

## 五、风险与边界

- **条款会变**：云端平台可能调整模型、导出格式、商用范围与数据使用政策。每次项目启动时核对当前条款并记录日期，不引用旧截图当永久授权。
- **账号不等于权利**：公司账号、个人账号、免费层与付费层的权利可能不同；以实际订阅与官方条款为准，不以「别人说可以商用」为准。
- **平台下线/锁区**：不要把唯一母带、唯一工程留在云端；交付前至少保留本地无损母带、分轨与工程。
- **模型许可随环节不同**：云端生成的部分和本地后处理部分各有条款；商业项目逐环节核对，不把整套流程笼统标成「AI 生成，无版权问题」。
- 本课是工作流与核对方法，不构成法律意见。

## 本课验收

- [ ] 我完成了 `DATA-ROUTING.md`，项目中的每项素材都有红/黄/绿标记与依据；
- [ ] 我能说出至少两个任务为什么放本地、两个为什么放云端；
- [ ] 我按统一规格完成了一次本地→云端或云端→本地的无损交接；
- [ ] 我保留了平台/模型、日期、提示、参数、套餐与条款查阅日期；
- [ ] 我算了一条流程的时间与返工成本，而不只看单次生成价格；
- [ ] 我没有上传红色素材，也没有把平台上的唯一版本当成最终母带。

下一课从「工具怎么用」转到「作品怎么定义」：把脑中的感觉写成别人也能执行、自己能验收的 brief。

返回[栏目目录](../lab-index/)；上一课：[第 2 课 · 模型与权重管理](../lab-l02-models-weights-quantisation/)。

## 本地与云端的共同和声骨架

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "progression", "key": "C4", "degrees": ["I", "vi", "IV", "V"], "beat": 0.9, "label": "C 大调 I–vi–IV–V", "label_en": "C major I–vi–IV–V", "hint": "浏览器合成示意；本地与云端用同一和声骨架交接，才能比较差异来自模型还是提示。", "hint_en": "Browser-synthesised illustration; hand off the same harmonic skeleton so differences isolate the model or prompt."}
```

:::

::: en

Many people treat local deployment and cloud tools as a team choice: run everything yourself or hand everything to a platform. In real projects the better answer is usually **hybrid**: keep confidential material, parameter sweeps and weight control local; hand vocals, full songs, fast candidate exploration or temporary compute to the cloud. The key is making every handoff controlled.

## Learning goals

- Decide whether a task belongs locally, in the cloud or split across both using five dimensions;
- Classify assets and know what must never be uploaded to a third party;
- Hand audio between local tools, cloud tools and a DAW with one specification so quality is not lost;
- Estimate time, money and rework cost for a hybrid workflow;
- Keep auditable generation records so platform changes or account loss do not break the project.

## Prerequisites

- Lesson 2 complete, with at least one working local model and its weight licence recorded;
- A short project (30–60 seconds is enough) and access to at least one cloud tool;
- A `00-brief/DATA-ROUTING.md` file for your routing table.

## 1. Decision framework: five questions

| Dimension | Leans local | Leans cloud | Check first |
|---|---|---|---|
| Asset sensitivity | Unreleased work, client secrets, personal voice, private lyrics | Public prompts, authorised or public references | Uploads may be retained or reviewed; read terms and privacy settings |
| Quality and task | Short clips, instrumental, SFX, stems, local repairs | Full songs, complex vocals, latest large models | A demo is not your task; test the same brief |
| Iteration pattern | Many fixed-parameter sweeps, offline batches | A few exploratory rounds, interactive editing | Compare cost per iteration × expected iterations, not headline price |
| Rights and outputs | Clear weight licence, downloadable raw files | Plan includes intended use and exports | Free/personal tiers may exclude commercial use; read current terms |
| Operations | Suitable GPU, willing to maintain environments | No GPU or no patience for dependencies | Network, queues, model changes and shutdown risk |

A simple order:

1. **Can the asset leave your control?** No → local or fully offline; if no suitable local model exists, narrow the task instead of uploading.
2. **Is this a clear local weakness (e.g. full-song vocals) and the asset is uploadable?** Yes → generate candidates in the cloud, export lossless files, select and edit locally.
3. **Dozens of parameter sweeps?** Local fixed cost is usually more controllable; run a small cloud batch first to confirm direction.
4. **Final delivery must be auditable?** Record model/platform, date, prompt, settings and licence in the project archive regardless of where it was generated.

## 2. Classify assets: a three-colour data boundary

List every asset in `DATA-ROUTING.md` and mark it:

- **Red · never upload**: unpublished client material, NDA scripts/audio, real voices without consent, screenshots with personal data, references of unknown origin.
- **Yellow · upload only after checking**: purchased assets (does the licence allow AI processing?), references requiring attribution, session singers, internal projects where the client permits AI cloud services.
- **Green · safe to upload**: your own generic prompts, public-domain/CC0 assets, authorised test audio with no sensitive data.

Record filename, source, rights holder, licence, upload permission, destination platform and date. **Uploading a short excerpt is not anonymisation**; voices, melodies and lyrics can still identify a work or person.

## 3. One handoff spec: no quality loss in transit

### 1. Audio delivery spec

- **Raw generation**: keep the original lossless export from the model/platform, never overwrite it. If a platform only offers compressed export, note that and export the best available lossless version as early as possible.
- **Intermediate files between tools**: WAV (PCM) or FLAC where possible; 44.1 or 48 kHz, 24-bit is common for delivery. Do not bounce between local and cloud through MP3/AAC.
- **Levels**: keep around −6 dBFS peak headroom on intermediates; platform loudness normalisation or limiting makes later decisions harder.
- **Naming**: `project_task_source_version_date.wav`, e.g. `ad30_vocal_cloudA_v03_20261217.wav`; never rely on `final_final_2.wav`.

### 2. Metadata required on every handoff

```
Asset / filename:
Source: local model + revision, or cloud platform + model shown
Date generated:
Prompt / lyrics / reference file:
Visible settings (duration, steps, seed, style strength):
Export format and sample rate:
Account tier and terms version (cloud):
Intended use and territory:
Listening verdict and open issues:
```

### 3. Three ready-to-use hybrid recipes

**Recipe A · Cloud candidates, local finishing (most common)**

1. Generate 3–5 clearly different short candidates in the cloud to find direction;
2. Export the chosen one as WAV; record platform, date, prompt and plan;
3. Separate, repair or inpaint locally, then finish arrangement and mix in a DAW;
4. Base final delivery on the local session and raw assets, not on an online project.

**Recipe B · Local backing, cloud vocals (only with consent and upload permission)**

1. Generate a short backing or structure sketch locally and fix duration, tempo and key;
2. Upload only green assets: backing and original lyrics; no unrelated confidential data;
3. Generate 2–3 vocal candidates and export raw tracks/stems where the plan allows;
4. Check pronunciation, phrasing and timing locally; do not stack post-processing in the cloud.

**Recipe C · Fully local confidential workflow**

1. Use only local models with clear licences, offline if needed;
2. Accept quality or duration limits and split into short segments, stems and more manual editing;
3. Keep external references local; never paste them into online tools;
4. Document the toolchain and licences; do not call "local" equivalent to "no copyright".

## 4. Cost and time: total cost, not headline price

Keep an estimate and fill in actuals after each project:

```
Cloud: subscription/usage + failed reruns + download and organising time
Local: device depreciation (optional) + electricity (optional) + queue/generation time + environment maintenance
Human: prompt writing, selection, revisions, listening, export and licence checks
Rework: doing it again because of non-compliant assets, wrong formats or platform changes
```

Teams often compare the price of one generation and ignore selection and rework. A cheap option that needs 20 revisions is usually costlier than a slightly pricier one that exports stems and editable files.

## 5. Risks and boundaries

- **Terms change**: cloud platforms may change models, exports, commercial scope and data usage. Check terms at project start and record the date; old screenshots are not permanent licences.
- **An account is not a right**: company, personal, free and paid tiers may carry different rights; rely on your actual plan and current official terms, not hearsay.
- **Shutdown or region locks**: never keep the only master or session in the cloud; keep a local lossless master, stems and project before delivery.
- **Licences differ per stage**: cloud generation and local post-processing each have terms; check each stage for commercial work rather than labelling the whole chain "AI-generated, no rights issues".
- This lesson is a workflow and verification method, not legal advice.

## Self-check

- [ ] I completed `DATA-ROUTING.md` with red/yellow/green labels and reasons for every asset;
- [ ] I can explain why two tasks stay local and two go to the cloud;
- [ ] I completed one lossless local→cloud or cloud→local handoff to the spec;
- [ ] I recorded platform/model, date, prompt, settings, plan and terms-check date;
- [ ] I estimated time and rework cost, not just per-generation price;
- [ ] I uploaded no red assets and did not treat a platform-only copy as the final master.

Next, move from "which tool" to "what piece": turn a feeling into an executable brief that others can follow and you can verify.

Back to [the catalogue](../lab-index/); previous: [Lesson 2 · Models and Weights](../lab-l02-models-weights-quantisation/).

## Shared harmonic skeleton

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "progression", "key": "C4", "degrees": ["I", "vi", "IV", "V"], "beat": 0.9, "label": "C 大调 I–vi–IV–V", "label_en": "C major I–vi–IV–V", "hint": "浏览器合成示意；本地与云端用同一和声骨架交接，才能比较差异来自模型还是提示。", "hint_en": "Browser-synthesised illustration; hand off the same harmonic skeleton so differences isolate the model or prompt."}
```

:::

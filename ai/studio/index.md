---
id: "studio/index"
site: "ai"
cat: "M"
title: "AI 音乐工坊：同题对比与素材库"
title_en: "AI Music Studio: Comparisons and Free Assets"
summary: "22 类 220 主题的同题多模型工坊，生产管线与免费素材库同步推进"
summary_en: "A 22-category, 220-theme local music studio: same-brief model comparisons, production pipelines and a free asset library."
level: core
tags: ["AI音乐工坊", "同题对比", "免费素材", "本地模型", "管线"]
tags_en: ["ai music studio", "model comparison", "free assets", "local models", "pipeline"]
alias: ["AI 音乐工坊", "音乐工坊", "studio/index", "同题多模型", "免费音乐素材库"]
order: 910
links: ["[[glossary:loudness-normalization]]", "[[glossary:true-peak]]", "[[glossary:mastering]]", "[[glossary:sync-license]]"]
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/AI%E9%9F%B3%E4%B9%90%E5%B7%A5%E5%9D%8A%E4%B8%8E%E6%95%99%E5%AD%A6%E7%AE%A1%E7%BA%BF%E6%80%BB%E8%A7%84%E5%88%92-v3.md
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/catalog.json
updated: 2027-01-02
example_mode: "references"
example_basis: "本页数字取自公开仓库 music-studio 的 taxonomy、catalog、batch-01 summary 与验收报告；工作台与工具站入口依据 studio.midicn.com 与 2026-12-31 工作台 2.0 发布记录；220 主题是路线目标，当前已落地并验收的是 batch-01 的 10 个试点主题。"
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
content_type: article
---

::: zh
**AI 音乐工坊**是「AI 做音乐」站的持续生产栏目：围绕 22 个类别、每类 10 个、共 220 个主题，用同一套本地模型池做同题生成、客观质检、对比评审和示范 MV，把过程中产生的曲目、提示词、工作流、修复记录全部沉淀成免费素材库与可复现的教学记录。它不是一次性的榜单，而是一条滚动运转的生产线：**每跑一个主题，就同时得到可对比的模型结果、可下载的素材和可写回学院站的经验**。

本站目前处于试点批次 **batch-01**：10 个主题（4 个人声 + 6 个器乐）已跑通全链路，产出 **36 条模型级曲目**（36/36 客观 QA 通过，25 首 `open`、11 首 `pending_review`）和 **10 支示范 MV**（9 支 `open`、1 支随 pending 配乐挂起）。剩余 210 个主题按队列滚动推进；本页讲的流程、口径和入口对后续批次同样适用。

**Beta 测试版说明**：工具站 studio.midicn.com 的在线工作台与部分交互功能目前为 Beta 测试版，仍在持续改进，可能出现功能变动、错误、中断或结果异常。AI 生成内容可能不准确、与既有作品相似或不符合你的用途，不保证可版权、独占或不侵权；请自行备份草稿、复核输出并核对模型许可。完整责任边界见站点的[使用条款](https://midicn.com/legal/terms/)与[免责声明](https://midicn.com/legal/disclaimer/)。

```image
{"src":"assets/images/studio-map.svg","alt":"AI 音乐工坊一次生产三处复用的流程图：22 类 220 主题经过本地多模型同题生成、QA 与歌词门禁，产出免费素材库、AI 学院内容和 Studio 工具站，运行中的问题和修复再反哺下一批生产。","alt_en":"How the AI Music Studio turns 22 categories and 220 themes into three reusable outputs: local multi-model generation, QA and lyric checks feed a free library, academy content and the tools site, with fixes feeding back into the next batch.","caption":"自绘示意图：一次生产，三处复用——素材库、学院内容与 Studio 工具站，运行反馈回流到管线。","caption_en":"Original diagram: one production run, three reusable outputs — the free library, academy content and the Studio tools site — with operational lessons feeding back into the pipeline.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 三步用法：选题、试听、拿走

1. **选题**：从下面的 22 类主题池找用途与风格。每个主题是一张七维卡片：用途、风格、地域、形态、情绪、画面场景、规格（BPM / 调性 / 时长 / 声部 / 是否循环），并附结构、seed 和画面方向。
2. **同题试听**：人声主题跑 3 个本地人声模型（ACE-Step 1.5 XL Turbo、MiniMax Music 3、ACE Music V1 Flash INT8）；器乐主题再加 Stable Audio 3 Medium Base，共 4 个。同一主题、同一套歌词或 brief、同一组 BPM / 调性 / 时长 / seed 记录下逐一生成，再按 QA、歌词完整度门禁和五维自动代理评分给出参考排序。**自动首选是“参考”，不是听感冠军**，定稿前仍应人工复听。
3. **拿走或复现**：`release_status=open` 且通过门禁的曲目进入免费素材库，可在线试听、下载 MP3，按模型许可署名使用；`pending_review` 曲目只提供试听，不提供下载。想复现时，按主题页的 seed、提示词摘要、关键参数和 GitHub 上的 `recipe.json` / `workflow.json` 逐项跑回去。

## 22 类 × 10 主题的总览

主题池按用途和风格分为 22 类，每类 10 个主题；人声 101 个、器乐 119 个，全部跑完后预期约 779 首模型级曲目与 220 支示范 MV。当前已落地的是每类首批试点，其余主题按批次计划推进。

| 编号 | 类别 | 编号 | 类别 |
|---|---|---|---|
| 01 | 华语流行人声 | 12 | 电子氛围 / Synthwave / Chill / 实验 |
| 02 | 欧美及全球流行人声 | 13 | 国风 / 中华传统 / 戏曲 |
| 03 | 摇滚 / 金属 / 另类 | 14 | 东亚 / 东南亚流行与地域 |
| 04 | 民谣 / 乡村 / 唱作 | 15 | 欧洲地域与民族 |
| 05 | R&B / Soul / Funk / Disco | 16 | 非洲 / 拉丁 / 中东 / 南亚与世界 |
| 06 | Hip-Hop / Rap / 都市节拍 | 17 | 儿童 / 亲子 / 教育 |
| 07 | 爵士 / 蓝调 / 摇摆 | 18 | 商业 / 品牌 / 广告 / 企业 |
| 08 | 古典 / 管弦 / 合唱 / 声乐 | 19 | 生活 / 功能 / 疗愈 BGM |
| 09 | 影视配乐 / 预告片 / 戏剧 | 20 | 游戏 / 互动音频 |
| 10 | 音乐剧 / 舞台 / 秀场 / 舞蹈 | 21 | 短视频 / 内容平台 / 播客 / 直播 |
| 11 | 电子舞曲 / 俱乐部 / 节庆电音 | 22 | 节庆 / 仪式 / 人生节点 / 运动活动 |

主题的完整筛选、逐曲数据和下载入口由 **Studio 工具站** [studio.midicn.com](https://studio.midicn.com/) 承载（已上线：220 个主题卡、5 条示范管线、batch-01 曲目试听与开放素材下载、三步式类桌面工作台、本地 Runner 直连生成与部署指导）。本栏目只写方法、许可与精选主题的深度拆解，不把 220 个主题逐个灌水成文章。

## 四个本地模型与一句话许可

| 模型 | 角色 | 许可与一句话口径 | 默认状态 |
|---|---|---|---|
| ACE-Step 1.5 XL Turbo | 人声 + 器乐，48 kHz，8 步 | **MIT License**：无条件商用，分发时保留版权与许可声明 | `open` |
| MiniMax Music 3 | 人声 + 器乐，原生 44.1 kHz，30 步 | **MiniMax-Music3 Community License**：商用界面显著展示 “MiniMax-Music3”；年营收超 2000 万美元需事先书面授权；对外服务化需防违规保障措施 | `open` |
| ACE Music V1 Flash INT8 | 人声 + 器乐，48 kHz，15 步 | **ACE Music v1 Flash Community License**：年营收超 50 万美元须 30 天内书面通知并限期取得授权；音乐生成服务化须单独书面授权；展示 “ACE Music” 与 NOTICE；输出默认挂起 | `pending_review` |
| Stable Audio 3 Medium Base | **仅器乐**，原生 44.1 kHz，50 步 | **Stability AI Community License**：年营收低于 100 万美元可免费商用，须在 stability.ai/community-license 注册；显著展示 “Powered by Stability AI” + NOTICE | `open`（仅器乐） |

统一口径：**模型许可允许免费商用（附条件）+ 建议标注 AI 生成 + 不保证独占版权**。逐条条件、必填署名与营收门槛见 [许可与使用边界](license-and-use/)，不要用“开源”两个字概括全部四个模型。

## 一次生产怎样变成三处复用

- **免费素材库**：每条曲目保留 `raw.flac`、`master.wav`、`music_320k.mp3`、`recipe.json`、`workflow.json`、QA 记录与许可卡；通过 QA 和门禁的 `open` 曲目导出到公开下载包，`pending_review` 只试听不下载。视觉侧的示范 MV 只使用该主题的自动首选配乐，人声字幕按实际音轨做本地 ASR 逐句对时。
- **AI 学院内容**：方法、边界、失败与修复都先写进仓库（反馈台账 `feedback/ledger.jsonl`），再整理成学院文章或主题拆解。例如 batch-01 在复核中发现“人声 MV 选曲漏唱 + 手写分镜字幕与演唱不同步”，于是补上本地歌词完整度门禁、重排 MV 字幕并把修复过程沉淀为方法文章。
- **Studio 工具站**：220 主题、779 预期曲目、筛选器、许可卡、示范管线和类桌面工作台（三步流程、本地 Runner 生成、IndexedDB 持久化）已接入 [studio.midicn.com](https://studio.midicn.com/)（batch-01 上线，后续批次继续补齐）；学院站负责“看懂”，工具站负责“筛选、试听、下载、动手做”，两站用同一份 JSON 数据源避免数字漂移。

## 批次记录与栏目边界

- **batch-01（2026-12-30）**：10 主题 / 36 曲 / 10 MV；36/36 客观 QA 通过；25 首 `open`、11 首 `pending_review`；4 个人声主题公开首选歌词覆盖 25/25、24/24、17/17、9/9，均通过本地 ASR 100% 行门禁；MV 10/10 过 QA，公开 MV 包 9 支。
- **下一步**：按批次队列继续跑剩余主题；每批结束更新素材库、验收报告与反哺文章，再并入站点发布。batch-01 的 3 个 Release 资产包（开放 MP3、MV、记录）已上传到 [midicn/ai-music-studio](https://github.com/midicn/ai-music-studio/releases/tag/studio-batch-01) 并通过 SHA-256 与下载校验；线上素材库与主题页已切换为可下载状态。
- **与横评专栏的分工**：[本地 AI 音乐模型横评（2026-12）](../local-music-model-bench-2026-12/)与[榜单与选型](../music-model-leaderboards-2026-12/)回答“这几个模型在一次严格实验里谁更适合什么”；本工坊回答“持续生产时每个主题怎么比、素材去哪拿、怎样复现”。个人 MV 的 [本地实战管线](../pipeline/index/)继续只放个人作品案例，不混用许可口径。
- **全部本地**：音乐、关键帧、视频与歌词检查均在本机完成，不调用在线音乐或视频生成 API；唯一的非本地动作是把文本与小型预览投影到静态站点。

## 相关条目

进一步对照：[[glossary:loudness-normalization]]、[[glossary:true-peak]]、[[glossary:mastering]]、[[glossary:sync-license]]。
:::

::: en
**The AI Music Studio** is the continuous production section of AI Music. It works through 22 categories with 10 themes each — 220 themes in total — using one fixed pool of local models for same-brief generation, objective QA, comparative review and demo MVs. Every run leaves behind tracks, prompts, workflows and repair notes that become a free asset library and a reproducible teaching record. It is not a one-off leaderboard but a rolling production line: **each theme produces comparable model outputs, downloadable assets and lessons that feed back into the academy**.

The section is currently in its pilot batch, **batch-01**: 10 themes (4 vocal, 6 instrumental) have completed the whole chain, producing **36 model-level tracks** (36/36 pass objective QA; 25 `open`, 11 `pending_review`) and **10 demo MVs** (9 `open`, 1 held with a pending-review soundtrack). The remaining 210 themes roll out in queues; the process, rules and entry points on this page apply to later batches as well.

**Beta notice**: the online workbench and some interactive features on studio.midicn.com are in Beta and still being improved; features may change, break, be interrupted or produce unexpected results. AI-generated content may be inaccurate, resemble existing works or be unfit for your purpose, and is not warranted to be copyrightable, exclusive or non-infringing. Back up drafts, review outputs and check model licences yourself. See the [Terms](https://midicn.com/en/legal/terms/) and [Disclaimer](https://midicn.com/en/legal/disclaimer/) for the full liability terms.

```image
{"src":"assets/images/studio-map.svg","alt":"AI 音乐工坊一次生产三处复用的流程图：22 类 220 主题经过本地多模型同题生成、QA 与歌词门禁，产出免费素材库、AI 学院内容和 Studio 工具站，运行中的问题和修复再反哺下一批生产。","alt_en":"How the AI Music Studio turns 22 categories and 220 themes into three reusable outputs: local multi-model generation, QA and lyric checks feed a free library, academy content and the tools site, with fixes feeding back into the next batch.","caption":"自绘示意图：一次生产，三处复用——素材库、学院内容与 Studio 工具站，运行反馈回流到管线。","caption_en":"Original diagram: one production run, three reusable outputs — the free library, academy content and the Studio tools site — with operational lessons feeding back into the pipeline.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Three steps: pick, listen, take or reproduce

1. **Pick a theme** from the 22 categories below. Each theme is a seven-dimension card: purpose, style, region, form, mood, screen scene and specification (BPM, key, duration, voice/instrumental, loop), plus structure, seed and visual direction.
2. **Compare on the same brief**. Vocal themes run three local vocal models (ACE-Step 1.5 XL Turbo, MiniMax Music 3 and ACE Music V1 Flash INT8); instrumental themes add Stable Audio 3 Medium Base for four. All share the same theme, lyrics or brief, BPM, key, duration and recorded seed, then receive a reference ranking from QA, the lyric-completeness gate and a five-dimension automated proxy review. **The automated pick is a reference, not a listening champion** — audition before final use.
3. **Take it or reproduce it**. Tracks with `release_status=open` that pass the gates enter the free library: listen online, download the MP3 and credit the model under its licence. `pending_review` tracks are listen-only. To reproduce a track, follow the theme page's seed, prompt summary, key parameters and the `recipe.json` / `workflow.json` records on GitHub.

## 22 categories × 10 themes

The pool covers 22 categories of 10 themes each: 101 vocal and 119 instrumental themes, expected to yield about 779 model-level tracks and 220 demo MVs when complete. The pilot themes below have landed; the rest roll out by batch plan.

| No. | Category | No. | Category |
|---|---|---|---|
| 01 | Mandarin Pop Vocals | 12 | Electronic Ambient / Synthwave / Chill / Experimental |
| 02 | Western & Global Pop Vocals | 13 | Guofeng / Chinese Traditional / Opera |
| 03 | Rock / Metal / Alternative | 14 | East & Southeast Asian Pop |
| 04 | Folk / Country / Singer-Songwriter | 15 | European Regional & Folk |
| 05 | R&B / Soul / Funk / Disco | 16 | African / Latin / Middle East / South Asia & World |
| 06 | Hip-Hop / Rap / Urban Beats | 17 | Kids / Family / Education |
| 07 | Jazz / Blues / Swing | 18 | Commercial / Brand / Advertising / Corporate |
| 08 | Classical / Orchestral / Choral / Vocal | 19 | Lifestyle / Functional / Healing BGM |
| 09 | Screen Scoring / Trailers / Drama | 20 | Game / Interactive Audio |
| 10 | Musical Theatre / Stage / Fashion / Dance | 21 | Short Video / Creator / Podcast / Live |
| 11 | EDM / Club / Festival | 22 | Festivals / Rituals / Life Events / Sports |

The full filterable index, per-track data and download entry live in the **Studio tools site** at [studio.midicn.com](https://studio.midicn.com/) (live: 220 theme cards, 5 demo pipelines, batch-01 audition and open-asset downloads, a three-step desktop-like workbench, local Runner generation and a deployment guide). This section carries method, licensing and selected theme breakdowns rather than 220 thin articles.

## Four local models and their one-line licences

| Model | Role | Licence in one line | Default status |
|---|---|---|---|
| ACE-Step 1.5 XL Turbo | Vocal + instrumental, 48 kHz, 8 steps | **MIT License**: unconditional commercial use; keep copyright and licence notices when redistributing | `open` |
| MiniMax Music 3 | Vocal + instrumental, native 44.1 kHz, 30 steps | **MiniMax-Music3 Community License**: prominently display “MiniMax-Music3” in commercial interfaces; annual revenue over US$20M needs prior written permission; hosted services need safeguards against misuse | `open` |
| ACE Music V1 Flash INT8 | Vocal + instrumental, 48 kHz, 15 steps | **ACE Music v1 Flash Community License**: revenue over US$500k triggers a 30-day notice and a time-limited written licence; music-generation services need separate written permission; display “ACE Music” and NOTICE; outputs default to held status | `pending_review` |
| Stable Audio 3 Medium Base | **Instrumental only**, native 44.1 kHz, 50 steps | **Stability AI Community License**: free commercial use under US$1M annual revenue after registering at stability.ai/community-license; display “Powered by Stability AI” and NOTICE | `open` (instrumental only) |

Shared wording: **the model licences allow commercial use under conditions + AI-generation disclosure is recommended + exclusivity is not guaranteed**. Read the exact conditions, required credits and revenue thresholds in [Licences and use boundaries](license-and-use/); do not collapse all four models into the word “open source”.

## How one run becomes three outputs

- **Free asset library**: every track keeps `raw.flac`, `master.wav`, `music_320k.mp3`, `recipe.json`, `workflow.json`, QA records and a licence card. `open` tracks that pass QA and gates are exported to public download bundles; `pending_review` tracks are listen-only. Demo MVs use the theme's automated pick; vocal subtitles are timed to the actual audio with local ASR.
- **Academy content**: methods, boundaries, failures and fixes are logged in the repository first (`feedback/ledger.jsonl`), then distilled into academy articles or theme breakdowns. Batch-01's recheck, for example, found a vocal MV whose pick omitted lyrics and whose hand-written storyboard captions did not match the singing; the fix added a local lyric-completeness gate, re-timed the MV subtitles and became a method article.
- **Studio tools site**: the 220 themes, expected 779 tracks, filters, licence cards, demonstration pipelines and the desktop-like workbench (three-step flow, local Runner generation, IndexedDB persistence) are live at [studio.midicn.com](https://studio.midicn.com/) (batch-01 live; later batches follow). The academy explains why; the tools site filters, auditions, downloads and supports making things. Both read the same JSON source so numbers do not drift.

## Batch record and column boundaries

- **batch-01 (2026-12-30)**: 10 themes / 36 tracks / 10 MVs; 36/36 pass objective QA; 25 `open`, 11 `pending_review`; the four vocal public picks cover 25/25, 24/24, 17/17 and 9/9 lyric lines, all passing the local ASR 100% line gate; all 10 MVs pass QA, with 9 MVs in the public bundle.
- **Next**: keep running the remaining themes by batch queue; after each batch update the library, acceptance report and feedback articles before joining a site release. Batch-01's three Release asset bundles (open MP3, MV and records) are uploaded to [midicn/ai-music-studio](https://github.com/midicn/ai-music-studio/releases/tag/studio-batch-01) with SHA-256 and download checks verified; the live library and theme pages now expose downloads.
- **Split from the benchmark column**: [Local AI Music Model Benchmark (Dec 2026)](../local-music-model-bench-2026-12/) and [Leaderboards and selection](../music-model-leaderboards-2026-12/) answer which model suits what under one strict experiment; this studio answers how each theme is compared in continuous production, where assets live and how to reproduce them. The personal-MV [Local Production Pipelines](../pipeline/index/) column keeps personal work and its separate licence framing.
- **All local**: music, keyframes, video and lyric checks run on the local machine; no online music or video generation API is called. The only non-local step is projecting text and small previews to the static site.

## Related entries

See also: [[glossary:loudness-normalization]], [[glossary:true-peak]], [[glossary:mastering]], [[glossary:sync-license]].
:::

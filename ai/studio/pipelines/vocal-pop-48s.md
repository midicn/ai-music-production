---
id: "studio/pipelines/vocal-pop-48s"
site: "ai"
cat: "M"
title: "示范管线 vocal-pop-48s：华语人声流行 48 秒 12 镜"
title_en: "Pipeline vocal-pop-48s: Mandarin vocal pop in 48 seconds and 12 shots"
summary: "以 1-01 为例，逐槽写明三个本地模型与视觉、ASR、合成工具及七步输入输出。"
summary_en: "Using theme 1-01, name three local music models plus visual, video, ASR and muxing slots, and walk seven steps with inputs and outputs."
level: core
tags: ["AI音乐工坊", "示范管线", "vocal-pop-48s", "人声流行", "模型槽位"]
tags_en: ["ai music studio", "demo pipeline", "vocal-pop-48s", "vocal pop", "model slots"]
alias: ["vocal-pop-48s", "人声流行管线", "华语流行 48 秒管线"]
order: 940
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/site-data/pipelines.json
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/music-studio/core
updated: 2027-01-02
example_mode: "references"
example_basis: "管线定义、模型槽位、耗时范围与输出规格来自 content/ai-music-studio/data/pipelines.json 与 batch-01 验收报告；工作台复现步骤依据 workbench/src/app.js（2026-12-31）。"
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
content_type: article
---

::: zh
`vocal-pop-48s` 是 AI 音乐工坊的第一条示范管线，也是最能代表“双站同步生产”的例子：**一个主题（1-01 甜系流行情歌·夏夜告白）→ 三个本地模型同题对比 → 门禁与评审 → 最佳配乐 → 12 镜 48 秒 MV → 免费素材与教程**。它把模型全名、许可与工具都写在槽位里，不使用任何代号。

```image
{"src":"assets/images/studio-model-pool.svg","alt":"四个本地模型对比卡，vocal-pop-48s 使用其中 ACE-Step 1.5 XL Turbo、MiniMax Music 3 与 ACE Music V1 Flash INT8 三个音乐模型。","alt_en":"The four local model cards; vocal-pop-48s uses three of them: ACE-Step 1.5 XL Turbo, MiniMax Music 3 and ACE Music V1 Flash INT8.","caption":"自绘示意图：vocal-pop-48s 从 4 模型池中取 3 个做人声同题对比，Stable Audio 3 Medium Base 因只做器乐不参与。","caption_en":"Original diagram: vocal-pop-48s takes three of the four models for the vocal comparison; Stable Audio 3 Medium Base is excluded because it is instrumental-only.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 管线定位：48 秒人声流行示范

- **管线 ID / 版本**：`vocal-pop-48s` · `1.0.0`，类型 `vocal`，模板 `shots-12x4`。
- **示例主题**：1-01 甜系流行情歌·夏夜告白，分类“华语流行人声 / Mandarin Pop Vocals”。
- **规格**：时长 48 s，12 镜 × 4 s，画幅 16:9，1280×704，24 fps。
- **配乐槽位**：`ace-step-1-5-xl-turbo`、`minimax-music-3`、`ace-music-v1-flash` 三个音乐模型；`stable-audio-3-medium-base` 只做器乐，不参与人声主题。
- **入口**：在 [示范管线页](https://studio.midicn.com/pipelines/) 看槽位图，或打开 `https://studio.midicn.com/workbench/?pipeline=vocal-pop-48s` 套用模板；1-01 的实际对比见 [主题页](https://studio.midicn.com/theme.html?id=1-01)。

## 七步流程：每一步的输入与输出

1. **主题卡**：输入主题 1-01 的七维标签、歌词、BPM、调性与时长；输出 `theme.json`、`lyrics/lyrics.txt`、`prompts/master.md`。
2. **编译模型提示词**：把 master brief 翻成三个模型入口提示词，保持语义一致；输出 `prompts/<model-slug>.txt`。
3. **同题多模型生成**：统一 seed、时长与调性，逐模型生成；输出各模型 raw 与母带。
4. **母带与客观 QA**：48 kHz 立体声、-16 LUFS ±0.4、真峰值 ≤ -1 dBTP；12 项 QA 全过硬门禁；输出 `master.wav`、`music_320k.mp3`。
5. **自动评审与首选**：先过本地 ASR 歌词完整度（100% 行被唱到），再做五维 50 分代理评审；输出 `compare.json/.md` 与 `best-pick.json`（含 `best_pick`、`public_best_pick`）。
6. **关键帧 → 视频 → 字幕**：Z-Image Turbo 出 12 张关键帧，LTX-2.5 22B distilled NVFP4 两阶段 i2v 出镜头，`sync-lyrics` 按实际音轨逐句对齐 ASS 字幕，FFmpeg 合成并加截段响度守卫；输出 `mv/final/1-01_mv.mp4`、封面、分镜与 QA。
7. **素材打包与发布门禁**：素材卡、许可卡、教程、Catalog、Release 资产包与站点投影，通过 `check_catalog` / `check_crosslinks` / `check_site_consistency` 后发布。

## 模型与工具槽位（全部具体名称）

| 槽位 | 具体模型/工具 | 版本/规格 | 许可（以原文为准） |
|---|---|---|---|
| 配乐（基准） | ACE-Step 1.5 XL Turbo | 48 kHz；batch-01 单曲实测 12.05–30.04 s | MIT |
| 配乐（对照） | MiniMax Music 3 | 44.1 kHz，最长约 5 分钟；42.17–201.88 s | MiniMax-Music3 Community（营收/署名/服务义务） |
| 配乐（对照） | ACE Music V1 Flash INT8 | 48 kHz，最长 600 s；18.09–45.21 s | ACE Music v1 Flash Community（默认 pending_review） |
| 关键帧 | Z-Image Turbo `z_image_turbo_nvfp4` | 8 steps | Apache-2.0 / Tongyi-MAI 条款 |
| 视频 | LTX-2.5 22B distilled NVFP4 | 两阶段 i2v，1280×704 | LTX-2.5 社区许可（商用附条件） |
| 歌词 ASR | faster-whisper-small（faster-whisper 1.2.1） | 30 s 窗、5 s 重叠 | MIT |
| 字幕与合成 | FFmpeg + Noto Serif/Sans SC + ASS | H.264 yuv420p + AAC 320 kbps 48 kHz | FFmpeg / 字体许可以官方为准 |

耗时范围来自 batch-01 单曲实测（含模型加载/推理/保存，因硬件与主题而异），不是保证值。

## 1-01 的实际结果与怎么在工坊复现

1-01 的 batch-01 结果：三个音乐模型全部通过 QA；歌词门禁中，ACE Music V1 Flash 在本批 10 首全部 `pending_review`、公开首选顺延（1-01 三版均通过门禁，Minimax 25/25、ACE Music 25/25、ACE-Step 23/25 未过门禁仅作对比）；最终公开首选是 **MiniMax Music 3**，MV 采用其配乐。你可以在 [1-01 主题页](https://studio.midicn.com/theme.html?id=1-01) 切换试听三个版本，看歌词门禁与评分，再点“用作配乐”进入工作台。

在线复现步骤：打开 `https://studio.midicn.com/workbench/?pipeline=vocal-pop-48s`（会载入 1-01 与 12×4 模板），或从主题页点“演示工程”：第 1 步确认主题与时长，第 2 步“配乐画面”换配乐/画面（可选素材、上传文件，或在右侧“本地生成”用 Runner 直接生成），需要改场景和文案时到左侧“可选调整 → 分镜 / 歌词字幕”，最后在第 3 步“导出成片”导出 720p MP4 与项目 JSON。工作台页面本身不托管推理：要生成新歌，按 [本地部署](../../learn/l04-local-deploy/) 启动 ComfyUI 与 Runner 后在工作台直接生成，或用 [第三方 API](../../learn/l05-api-byok/) 测试连接后在服务商处生成并上传音频。

## 常见失败与边界

- **漏唱**：人声模型可能吞句，必须过 ASR 歌词门禁；未过门禁不能成为 best-pick，也不能建 MV。
- **pending_review 混入公开包**：ACE Music V1 Flash 的输出默认挂起，公开首选必须顺延，不能回退到 pending。
- **截段后响度超标**：MV 取 0–28/48 秒时重新做响度守卫，不能只依赖整首母带达标。
- **字幕不同步**：人声字幕只来自实际音轨的 ASR 时间轴，不按每镜 4 秒硬排。
- **画面与歌词非逐字对应**：本管线当前保证选曲、演唱音轨与字幕同步；逐镜画面直译需重生成 keyframes/shots。
- **模型命名**：站点、文章、数据与脚本只写模型全名或 slug，不使用内部代号。

下一步读 [AI 音乐工坊的 S0–S6 流程](../../how-it-works/) 或 [第 06 课：对比与母带](../../learn/l06-compare-and-master/)。
:::

::: en
`vocal-pop-48s` is the first demonstration pipeline in AI Music Studio and the clearest example of “one production run, two sites”: **one theme (1-01 sweet pop love song · summer-night confession) → three local models on the same brief → gates and review → best-pick score → a 12-shot, 48-second MV → free assets and tutorial**. Every model and tool is named in full; no codenames are used.

```image
{"src":"assets/images/studio-model-pool.svg","alt":"The four local model cards; vocal-pop-48s uses three of them: ACE-Step 1.5 XL Turbo, MiniMax Music 3 and ACE Music V1 Flash INT8.","alt_en":"The four local model cards; vocal-pop-48s uses three of them: ACE-Step 1.5 XL Turbo, MiniMax Music 3 and ACE Music V1 Flash INT8.","caption":"Original diagram: vocal-pop-48s takes three of the four models for the vocal comparison; Stable Audio 3 Medium Base is excluded because it is instrumental-only.","caption_en":"Original diagram: vocal-pop-48s takes three of the four models for the vocal comparison; Stable Audio 3 Medium Base is excluded because it is instrumental-only.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What this pipeline is

- **Pipeline ID / version**: `vocal-pop-48s` · `1.0.0`, kind `vocal`, template `shots-12x4`.
- **Example theme**: 1-01, Mandarin Pop Vocals.
- **Specs**: 48 seconds, 12 shots × 4 s, 16:9, 1280×704, 24 fps.
- **Music slots**: `ace-step-1-5-xl-turbo`, `minimax-music-3` and `ace-music-v1-flash`; `stable-audio-3-medium-base` is instrumental-only and does not run on vocal themes.
- **Entry points**: see slot cards on the [pipelines page](https://studio.midicn.com/pipelines/), or open `https://studio.midicn.com/workbench/?pipeline=vocal-pop-48s` to apply the template; real 1-01 results are on its [theme page](https://studio.midicn.com/theme.html?id=1-01).

## Seven steps, inputs and outputs

1. **Theme card**: seven-dimension tags, lyrics, BPM, key and duration for theme 1-01 → `theme.json`, `lyrics/lyrics.txt`, `prompts/master.md`.
2. **Compile model prompts**: translate the master brief into three model prompts with consistent semantics → `prompts/<model-slug>.txt`.
3. **Same-brief generation**: shared seed, duration and key, one run per model → raw tracks and masters.
4. **Mastering and objective QA**: 48 kHz stereo, -16 LUFS ±0.4, true peak ≤ -1 dBTP; all 12 QA checks are hard gates → `master.wav`, `music_320k.mp3`.
5. **Automated review and picks**: local ASR lyric completeness first (100% lines sung), then the five-dimension 50-point proxy review → `compare.json/.md` and `best-pick.json` with `best_pick` and `public_best_pick`.
6. **Keyframes → video → subtitles**: Z-Image Turbo makes 12 keyframes, LTX-2.5 22B distilled NVFP4 runs two-stage i2v, `sync-lyrics` builds ASS subtitles per sung line from the actual track, FFmpeg assembles with an excerpt loudness guard → `mv/final/1-01_mv.mp4`, cover, storyboard and QA.
7. **Packaging and release gates**: asset cards, licence cards, tutorial, catalogue, Release bundles and site projection, passing `check_catalog`, `check_crosslinks` and `check_site_consistency`.

## Model and tool slots (all named in full)

| Slot | Model / tool | Version or spec | Licence (see originals) |
|---|---|---|---|
| Score (baseline) | ACE-Step 1.5 XL Turbo | 48 kHz; batch-01 per-track range 12.05–30.04 s | MIT |
| Score (comparison) | MiniMax Music 3 | 44.1 kHz, up to about 5 min; 42.17–201.88 s | MiniMax-Music3 Community (revenue, credit, serving duties) |
| Score (comparison) | ACE Music V1 Flash INT8 | 48 kHz, up to 600 s; 18.09–45.21 s | ACE Music v1 Flash Community (default pending_review) |
| Keyframes | Z-Image Turbo `z_image_turbo_nvfp4` | 8 steps | Apache-2.0 / Tongyi-MAI terms |
| Video | LTX-2.5 22B distilled NVFP4 | two-stage i2v, 1280×704 | LTX-2.5 Community (commercial with conditions) |
| Lyric ASR | faster-whisper-small (faster-whisper 1.2.1) | 30 s windows, 5 s overlap | MIT |
| Subtitles and mux | FFmpeg + Noto Serif/Sans SC + ASS | H.264 yuv420p + AAC 320 kbps 48 kHz | FFmpeg / font licences per upstream |

Timing ranges are batch-01 single-track observations including model load, inference and save; they vary by hardware and theme and are not guarantees.

## Actual 1-01 result and how to reproduce it in the studio

On 1-01, all three music models passed QA. ACE Music V1 Flash's ten tracks in batch-01 are all `pending_review`, so the public pick fell through to **MiniMax Music 3**, which scored the MV. On the [1-01 theme page](https://studio.midicn.com/theme.html?id=1-01) you can switch between the three versions, inspect the lyric gate and scores, then choose “use as score”.

To reproduce online: open `https://studio.midicn.com/workbench/?pipeline=vocal-pop-48s` (loads 1-01 with the 12×4 template) or use the demo on the theme page. In step 1 confirm topic and duration; in step 2 “Score & visual” change score/visual (pick assets, upload files, or generate directly with the Runner from “Local generate” on the right); edit scenes or subtitles under “Optional → Shots / Lyrics” if needed; then export the 720p MP4 and project JSON in step 3 “Export”. The page itself hosts no inference: to generate new songs, start ComfyUI and the Runner per [Lesson 04](../../learn/l04-local-deploy/) and generate from the workbench, or test a [third-party API](../../learn/l05-api-byok/), generate at the provider and upload the audio.

## Common failures and boundaries

- **Missed lyrics**: vocal models can swallow lines; the ASR lyric gate is mandatory, and a failing track cannot be best-pick or build an MV.
- **pending_review in public bundles**: ACE Music V1 Flash output defaults to pending; the public pick must fall through, never fall back to pending.
- **Loudness after excerpting**: taking 0–28 s of 48 s requires the excerpt loudness guard, not just a compliant full master.
- **Out-of-sync subtitles**: vocal subtitles come only from ASR timestamps of the actual track, never fixed four-second shots.
- **Non-literal visuals**: this pipeline guarantees track choice, singing audio and subtitle sync; literal shot-to-line visuals require regenerating keyframes/shots.
- **Model naming**: the site, articles, data and scripts use full model names or slugs only, never internal codenames.

Next: read [the S0–S6 workflow](../../how-it-works/) or [Lesson 06: comparison and mastering](../../learn/l06-compare-and-master/).
:::

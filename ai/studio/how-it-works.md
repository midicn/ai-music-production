---
id: "studio/how-it-works"
site: "ai"
cat: "M"
title: "AI 音乐工坊的 S0–S6 流程与硬门禁"
title_en: "The Studio's S0–S6 Pipeline and Hard Gates"
summary: "同题公平规则、12 项 QA、五维代理评审、歌词门禁与首选口径"
summary_en: "Fair-comparison rules, 12 objective QA checks, five-dimension proxy review, the local lyric gate and how picks are chosen."
level: core
tags: ["AI音乐工坊", "SOP", "QA", "歌词门禁", "代理评审"]
tags_en: ["ai music studio", "pipeline", "QA", "lyric gate", "proxy review"]
alias: ["工坊流程", "S0-S6", "QA 门禁", "歌词门禁", "best_pick 与 public_best_pick"]
order: 911
links: ["[[glossary:loudness-normalization]]", "[[glossary:true-peak]]", "[[glossary:mastering]]", "[[glossary:sync-license]]"]
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/core/qa_audio.py
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/core/lyric_check.py
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/core/review_theme.py
updated: 2027-01-02
example_mode: "references"
example_basis: "规则、阈值与文件名来自 music-studio/core 的 qa_audio.py、lyric_check.py、review_theme.py、mv_worker.py 与 batch-01 验收报告（2026-12-30）。"
reviewed_on: 2026-12-30
next_review: 2027-06-28
freshness: current
source_level: B
content_type: article
---

::: zh
AI 音乐工坊的“同题对比”不是让几个模型自由发挥，而是把它们放进同一条流水线：**输入尽量锁死，过程全部留痕，先过硬门禁再谈排名**。下面按 S0–S6 说明每一步做了什么、哪些规则用来保证公平、哪些判断交给程序、哪些仍然必须由人来做。

```image
{"src":"assets/images/studio-pipeline-gates.svg","alt":"S0 主题卡到 S6 打包的七步流程，以及 12 项客观 QA 硬门禁、人声 100% 歌词完整度门禁和五维代理评分规则。","alt_en":"The seven-step S0–S6 pipeline together with the 12 objective QA hard gates, the 100% vocal lyric-completeness gate and the five-dimension proxy review.","caption":"自绘示意图：S0–S6 七步管线 + 两道前置门（QA、歌词）+ 一道参考评审（五维）。","caption_en":"Original diagram: the seven S0–S6 steps, two hard gates (QA and lyrics) and one reference review (five dimensions).","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 同题公平规则：锁住不该变的东西

- **同一题面**：一个主题一张 `theme.json`（七维标签、曲式、BPM、调性、时长、loop、seed、画面方向）；人声主题共用同一份 `lyrics/lyrics.txt`，器乐主题共用同一份 master brief。任何模型都不允许单独改题。
- **同一组参数**：BPM、调性、请求时长、是否循环、seed 写入主题卡，并原样传给每个模型。模型原生采样率不同（ACE-Step / ACE Music 为 48 kHz，MiniMax / Stable Audio 为 44.1 kHz），母带阶段统一到 48 kHz。
- **同一套 S0 流程**：所有模型用同一个 `prompts/master.md` 编译各入口提示词，语义保持同题；不针对某个模型偷偷加料或删减。
- **同一次评审**：所有模型产出经同一套母带、QA、歌词门禁和五维代理评分；排序前先执行“门禁优先”，哪怕某条曲目的代理总分更高，只要硬门禁不过就不进入首选。

## S0–S6：七步管线

| 步骤 | 做什么 | 主要产物 |
|---|---|---|
| **S0 主题卡** | 七维标签、歌词或曲式、BPM、调性、时长、循环性、seed、画面方向 | `theme.json`、`lyrics/lyrics.txt`、`prompts/master.md` |
| **S1 提示词编译** | 由 master brief 编译各模型入口提示词，语义一致 | `prompts/<model-slug>.txt` |
| **S2 多模型生成** | 同题、同歌词、同参数逐个模型生成；记录耗时、显存和输出 | `models/<slug>/raw.*`、`recipe.json`、`workflow.json` |
| **S3 统一母带** | 48 kHz 立体声预处理，响度归一到 -16 LUFS ±0.4，真峰值 ≤ -1 dBTP，编码 320 kbps MP3 | `master.wav`、`music_320k.mp3` |
| **S4 QA + 对比评审** | 12 项客观 QA 硬门禁；人声先过本地 ASR 歌词门禁；再做五维代理评分与排序 | `review/qa.json`、`lyric-check.json`、`compare.json/.md`、`best-pick.json` |
| **S5 示范 MV** | 只取该主题自动首选配乐：分镜 → 关键帧 → 图生视频 → 字幕 → 合成 → QA；人声字幕按实际音轨对时 | `mv/storyboard.json`、`mv/final/*.mp4`、`cover.jpg`、`mv/qa.json` |
| **S6 打包与投影** | 素材卡、许可卡、教程、catalog、site-data、预览、下载包与投影 | `catalog.json`、`site-data/`、`releases/`、站内投影 |

## 门禁一：12 项客观 QA（全过才 PASS）

| # | 检查项 | 判定标准 |
|---|---|---|
| 1 | raw 解码 | 原始输出可完整解码，无解码错误 |
| 2 | master 解码 | 母带 WAV 可完整解码 |
| 3 | master 采样率 | 48,000 Hz |
| 4 | master 声道 | 立体声（2 声道） |
| 5 | 母带响度 | -16 LUFS，容差 ±0.5 LU（母带目标 ±0.4，为测量误差留余量） |
| 6 | 真峰值 | ≤ -1 dBTP（测量容差 +0.1 dB） |
| 7 | 无削波 | 母带削波采样数为 0 |
| 8 | 非静音 | RMS > -40 dBFS 且静音比例 < 50% |
| 9 | 起始静音 | 开头静音 ≤ 5 秒 |
| 10 | MP3 解码 | 320 kbps MP3 可完整解码 |
| 11 | MP3 采样率 | 48,000 Hz |
| 12 | 时长 | 实际时长在请求时长的 0.5× 至 1.6× + 2 秒之间 |

任一项为假，`qa.status=fail`，记录 `failed_checks`，该曲不参与排名、不进入公开下载、不用于 MV。器乐与循环主题也走同一套 12 项检查。母带实现曾出现“限幅迭代把上一轮结果继续叠加导致振荡”的缺陷，修复后改为每轮从重采样后的原始信号单次处理并自适应加深限幅余量——这类工程修复同样会记入反馈台账。

## 门禁二：人声主题的本地 ASR 歌词完整度

客观 QA 只能证明“音频合法”，证明不了“歌词唱全了”。从 batch-01 起，所有人声主题在 S4 先过 `core/lyric_check.py`：

1. **本地转写**：`faster-whisper-small`，30 秒窗口、5 秒重叠，仅在本机推理，不调用在线 STT。
2. **模糊匹配**：把转写与 `lyrics/lyrics.txt` 转成无声调拼音序列，容忍同音字、标点、分段和轻微听错。
3. **逐行对齐**：用单调动态规划把转写片段对齐到歌词行，区分“唱到”“疑似”和“缺失”，输出每行的状态与时间线索。
4. **门禁判定**：要求 **100% 的歌词正文行被实际唱到**（`gate_threshold=1.0`、`line_match_frac=0.45`），并同时保留 token 覆盖率供人工参考。标签行、空行与结构标记不计入门禁。
5. **结果落盘**：写入 `review/lyric-check.json`，`compare.json` 和素材卡同步展示；未过门禁的曲目**不成为任何级别的首选**，也不会被拿来配 MV。

batch-01 的 1-01 就是典型例子：ACE-Step 1.5 XL Turbo 五维总分 45.6 最高，但 25 行歌词只唱到 23 行（缺失第 2、3 行），因此被歌词门禁拦下；MiniMax Music 3（25/25）与 ACE Music V1 Flash INT8（25/25，但其输出默认 `pending_review`）通过。最终 1-01 的自动首选与公开首选都是 MiniMax Music 3。同批其余三个人声主题公开首选的歌词覆盖分别为 24/24、17/17、9/9。

**ASR 门禁不是万能**：同音字、连读、说唱或重混可能让拼音匹配误判；它擅长发现“整句漏唱、段落缺失、时长截断”，不能替代人耳对咬字清楚度、情绪和旋律好听程度的判断。因此每批仍保留人工抽听，并把它作为下一轮评分权重的输入。

## 评审三：五维代理评分能与不能

在硬门禁之后，用可复现的声学与结构代理指标给每条曲目打五项分（每项 10 分，总分 50）：

| 维度 | 关注什么 | 主要手段 | 不能替代什么 |
|---|---|---|---|
| 贴合 fit | 时长、调性、速度、循环点与题面是否一致 | 元数据与节奏/调性分析 | 是否符合创作意图 |
| 编曲 arrangement | 段落完整度、层次变化、结构清晰度 | 能量曲线、频谱与分段统计 | 编曲是否有新意 |
| 人声/旋律 vocal_or_melody | 人声存在度与清晰度（器乐看主旋律） | 人声活动比、动态与中频占用 | 咬字是否自然、旋律是否抓耳 |
| 动态情绪 dynamics | 响度范围、情绪起伏与结尾收束 | 动态范围、能量包络 | 情绪是否真的打动人 |
| 瑕疵控制 flaw_control | 爆音、突变、刺耳高频、异常静音 | 峰值/瞬态/频谱异常检测 | 细微失真或风格化噪点 |

五项分是**排序参考与退化筛查工具**，不是听感投票器。它能稳定挡掉截断、过响、明显失衡的坏结果，也会对风格差异不敏感；任何“冠军”“最适合”结论都要以人工复听为准。完整榜单方法见[本地 AI 音乐模型横评（2026-12）](../../local-music-model-bench-2026-12/)。

## 自动首选 vs 公开首选

- **`best_pick`（自动首选）**：在过 QA 且（人声）过歌词门禁的曲目里，按总分 → 立体声宽度 → 固定模型顺序取第一条；它是 S5 示范 MV 的配乐来源，也是对比表里的“本主题自动首选”。
- **`public_best_pick`（公开首选）**：必须在 `best_pick` 基础上满足 `release_status=open`，即许可允许进入公开素材库。若自动首选是 `pending_review`，就顺延到下一个满足条件的曲目；若没有曲目满足条件，则**留空**，不降级使用漏唱曲，也不把待复核曲悄悄放进公开包。
- 两者不一致本身就是信息：说明该主题最好的生成结果来自一个尚未开放下载的模型，或说明总分最高的曲目存在歌词硬伤。

## 单批耗时与成本

- **生成耗时（batch-01，36 条）**：`ace-step-1-5-xl-turbo` 10 条共 225.7 s（均 22.6 s）；`minimax-music-3` 10 条共 1081.2 s（均 108.1 s）；`ace-music-v1-flash` 10 条共 337.3 s（均 33.7 s）；`stable-audio-3-medium-base` 6 条共 105.4 s（均 17.6 s）。合计 **1749.6 s（约 29 分钟）**，仅为模型推理计时，不含母带、QA、ASR、MV 渲染与人工抽听。
- **渲染与人工**：10 支 48 秒左右示范 MV 的关键帧与图生视频、字幕对齐和合成另计；母带、QA、打包和构建均在本机脚本完成。
- **现金成本**：本地模型推理无按次 API 费用，成本主要是本机 GPU 电费、硬件折旧与人工抽听时间；对比表里的耗时是最直接的产能指标。

## 相关条目

进一步对照：[[glossary:loudness-normalization]]、[[glossary:true-peak]]、[[glossary:mastering]]、[[glossary:sync-license]]。
:::

::: en
Same-brief comparison in the AI Music Studio does not let each model freestyle. All models enter one pipeline: **lock the inputs as far as possible, keep every step traceable, and pass hard gates before any ranking**. S0–S6 below explains what each step does, which rules keep the comparison fair, what software decides and what still needs a human.

```image
{"src":"assets/images/studio-pipeline-gates.svg","alt":"S0 主题卡到 S6 打包的七步流程，以及 12 项客观 QA 硬门禁、人声 100% 歌词完整度门禁和五维代理评分规则。","alt_en":"The seven-step S0–S6 pipeline together with the 12 objective QA hard gates, the 100% vocal lyric-completeness gate and the five-dimension proxy review.","caption":"自绘示意图：S0–S6 七步管线 + 两道前置门（QA、歌词）+ 一道参考评审（五维）。","caption_en":"Original diagram: the seven S0–S6 steps, two hard gates (QA and lyrics) and one reference review (five dimensions).","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Fair-comparison rules: lock what should not change

- **Same theme card**: one `theme.json` per theme (seven-dimension tags, form, BPM, key, duration, loop, seed, visual direction). Vocal themes share one `lyrics/lyrics.txt`; instrumental themes share one master brief. No model gets a different brief.
- **Same parameters**: BPM, key, requested duration, looping and seed live in the theme card and go to every model unchanged. Native sample rates differ (ACE-Step and ACE Music render at 48 kHz; MiniMax and Stable Audio at 44.1 kHz) and are unified to 48 kHz in mastering.
- **Same S0 compilation**: every model receives prompt entries compiled from the same `prompts/master.md`, keeping semantics equal; no model gets extra hints or dropped constraints.
- **Same review**: all outputs go through the same mastering, 12 QA checks, lyric gate and five-dimension proxy review. Rankings apply gate-first logic: a higher proxy score never overrides a failed hard gate.

## S0–S6 in seven steps

| Step | What happens | Main outputs |
|---|---|---|
| **S0 Theme card** | Seven-dimension tags, lyrics or form, BPM, key, duration, loop, seed, visual direction | `theme.json`, `lyrics/lyrics.txt`, `prompts/master.md` |
| **S1 Prompt compilation** | Compile model-specific entry prompts from the master brief with consistent semantics | `prompts/<model-slug>.txt` |
| **S2 Multi-model generation** | Generate per model with the same theme, lyrics and parameters; record elapsed time, VRAM and output | `models/<slug>/raw.*`, `recipe.json`, `workflow.json` |
| **S3 Unified mastering** | Resample/prepare stereo at 48 kHz, normalize to -16 LUFS ±0.4 and ≤ -1 dBTP true peak, encode 320 kbps MP3 | `master.wav`, `music_320k.mp3` |
| **S4 QA + comparative review** | 12 objective QA hard gates; local ASR lyric gate first for vocal themes; five-dimension proxy scores and ranking | `review/qa.json`, `lyric-check.json`, `compare.json/.md`, `best-pick.json` |
| **S5 Demo MV** | Only the theme's automated pick: storyboard → keyframes → image-to-video → subtitles → assembly → QA; vocal subtitles are timed to the actual audio | `mv/storyboard.json`, `mv/final/*.mp4`, `cover.jpg`, `mv/qa.json` |
| **S6 Packaging and projection** | Asset cards, licence cards, tutorials, catalog, site-data, previews, download bundles and site projection | `catalog.json`, `site-data/`, `releases/`, site projection |

## Gate one: 12 objective QA checks (all must pass)

| # | Check | Criterion |
|---|---|---|
| 1 | raw decode | Original output decodes fully without errors |
| 2 | master decode | Master WAV decodes fully |
| 3 | master sample rate | 48,000 Hz |
| 4 | master channels | Stereo (2 channels) |
| 5 | master loudness | -16 LUFS, tolerance ±0.5 LU (mastering target ±0.4 for measurement headroom) |
| 6 | true peak | ≤ -1 dBTP (measurement tolerance +0.1 dB) |
| 7 | no clipping | Zero clipped samples in the master |
| 8 | not silent | RMS > -40 dBFS and silent ratio < 50% |
| 9 | lead silence | ≤ 5 seconds at the start |
| 10 | MP3 decode | 320 kbps MP3 decodes fully |
| 11 | MP3 sample rate | 48,000 Hz |
| 12 | duration | Between 0.5× and 1.6× + 2 s of the requested duration |

If any check is false, `qa.status=fail`, the failed check names are recorded, and the track is excluded from ranking, public downloads and MVs. Instrumental and loop themes pass the same 12 checks. Mastering once had a defect where limiter iterations stacked on the previous pass and oscillated; the fix processes the resampled original signal anew each round with an adaptive safety margin. Engineering fixes like this are logged in the feedback ledger too.

## Gate two: local ASR lyric completeness for vocal themes

Objective QA proves the audio is valid, not that every lyric line was sung. Since batch-01, all vocal themes first run `core/lyric_check.py` at S4:

1. **Local transcription**: `faster-whisper-small` in 30-second windows with 5-second overlap, inferred on the local machine with no online STT.
2. **Fuzzy matching**: transcript and `lyrics/lyrics.txt` become toneless pinyin sequences that tolerate homophones, punctuation, phrasing and minor mis-hearing.
3. **Line alignment**: monotonic dynamic programming aligns transcript segments to lyric lines and marks each line as sung, probable or missing, with timing hints.
4. **Gate decision**: **100% of lyric body lines must be actually sung** (`gate_threshold=1.0`, `line_match_frac=0.45`); token coverage is kept for human reference. Tags, blank lines and structure markers are excluded.
5. **Saved results**: written to `review/lyric-check.json` and shown in `compare.json` and asset cards. A track failing this gate **cannot become a pick at any level** and is never used for an MV.

Theme 1-01 in batch-01 is the textbook case: ACE-Step 1.5 XL Turbo had the highest proxy total (45.6) but sang only 23 of 25 lines (lines 2 and 3 missing), so the lyric gate blocked it. MiniMax Music 3 (25/25) and ACE Music V1 Flash INT8 (25/25, but its outputs default to `pending_review`) passed. Theme 1-01's automated and public picks are both MiniMax Music 3. The other three vocal themes' public picks covered 24/24, 17/17 and 9/9 lines.

**The ASR gate is not infallible**: homophones, connected speech, rap and heavy mixes can confuse pinyin matching. It catches wholesale missing lines, skipped sections and truncation; it cannot replace human listening for diction, emotion or melodic appeal. Each batch therefore keeps manual spot-auditions and feeds them into the next scoring revision.

## Review three: what the five-dimension proxy can and cannot do

After the hard gates, each track receives five proxy scores (10 points each, 50 total) from reproducible acoustic and structural indicators:

| Dimension | What it watches | Main signals | What it cannot replace |
|---|---|---|---|
| fit | Duration, key, tempo, loop point versus the brief | Metadata, tempo/key analysis | Fit with creative intent |
| arrangement | Section completeness, layering, structure clarity | Energy curve, spectral and section statistics | Novelty of arrangement |
| vocal_or_melody | Vocal presence/clarity (lead melody for instrumental) | Vocal activity ratio, dynamics, mid-band occupancy | Natural diction, catchiness |
| dynamics | Loudness range, emotional movement, ending closure | Dynamic range, energy envelope | Whether it actually moves a listener |
| flaw_control | Pops, abrupt jumps, harsh highs, abnormal silence | Peak, transient and spectral anomaly detection | Subtle distortion or stylised noise |

These scores are a **ranking reference and degradation screen**, not a taste vote. They reliably reject truncated, overly loud or clearly imbalanced output, and are insensitive to stylistic difference. Any “winner” or “best model” claim must be confirmed by human audition. See the [Local AI Music Model Benchmark (Dec 2026)](../../local-music-model-bench-2026-12/) for the full benchmark method.

## Automated pick vs public pick

- **`best_pick`**: among tracks passing QA and (for vocal themes) the lyric gate, take the first by total score → stereo width → fixed model order. It supplies the S5 demo MV and appears in comparison tables as the theme's automated pick.
- **`public_best_pick`**: must also have `release_status=open`, meaning the licence allows public library release. If the automated pick is `pending_review`, move to the next qualifying track; if none qualifies, **leave it empty** — never downgrade to a track that missed lyrics or quietly put a pending-review track into the public bundle.
- A gap between the two is itself information: either the best output came from a model not yet open for download, or the top-scoring track had a hard lyric defect.

## Time and cost per batch

- **Generation time (batch-01, 36 tracks)**: `ace-step-1-5-xl-turbo` 10 tracks, 225.7 s total (22.6 s avg); `minimax-music-3` 10 tracks, 1081.2 s (108.1 s avg); `ace-music-v1-flash` 10 tracks, 337.3 s (33.7 s avg); `stable-audio-3-medium-base` 6 tracks, 105.4 s (17.6 s avg). Total **1749.6 s (about 29 minutes)** of model inference only, excluding mastering, QA, ASR, MV rendering and manual audition.
- **Rendering and people**: keyframes, image-to-video, subtitle sync and assembly for 10 demo MVs of roughly 48 seconds are additional; mastering, QA, packaging and builds run in local scripts.
- **Cash cost**: local inference has no per-call API fee; the cost is GPU electricity, hardware depreciation and human listening time. Elapsed time is the most direct throughput indicator in the comparison tables.

## Related entries

See also: [[glossary:loudness-normalization]], [[glossary:true-peak]], [[glossary:mastering]], [[glossary:sync-license]].
:::

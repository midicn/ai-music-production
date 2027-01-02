---
id: "pipeline/index"
site: "ai"
cat: "L"
title: "本地实战管线"
title_en: "Local Production Pipelines"
summary: "一页一支作品：公开本地做音乐MV的选型、步骤、耗时、许可与复现"
summary_en: "One page per piece: the model choices, steps, timings, licences and reproduction of a local music-video pipeline."
level: standard
tags: ["管线", "实战", "案例", "本地模型"]
tags_en: ["pipeline", "case study", "local models", "production"]
alias: ["管线实战", "实战管线", "pipeline 专栏", "案例库"]
order: 900
links: ["[[glossary:mastering]]", "[[glossary:loudness-normalization]]", "[[glossary:sync-license]]"]
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/README.md
updated: 2027-01-02
example_mode: "references"
example_basis: "本专栏以公开复现仓库的选型记录、运行日志与校验文件为事实来源：耗时、帧数、响度、哈希都能在仓库里逐项复核，不靠试听印象或转述作证据。"
reviewed_on: 2026-12-28
next_review: 2027-06-26
freshness: current
source_level: B
content_type: article
---

::: zh
「管线实战」是 AI 做音乐站的案例库：**一页一支作品，把从一句歌词到一支可播放成片的全部决定摊开写**。用了什么软件和模型、候选项怎么比、每一步的输入输出和耗时、哪里返工、怎么混编成片、许可边界在哪，以及从哪一行命令开始复现——每出一支新作品，就新增一篇案例页。

所有可复现的脚本、数据、日志与原始记录都放在 GitHub 仓库 [`local-ai-lyrics-song-music-mv-pipeline`](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline)；站内页面只做提炼、对照与阅读引导。每个数字都能在仓库里找到出处：耗时来自运行日志，选型结论来自横评记录，规格来自最终校验文件；仓库里没有的数字，这里也不写。

> 本专栏只放单支个人 MV 的实战案例。如果你想看持续批量生产、同题多模型对比、可免费试听与下载的素材库，请转到 [AI 音乐工坊](../../studio/)：那里用另一套许可口径和 S0–S6 管线滚动生产，两者不要混用。

## 一条管线的八个环节

```image
{"src":"assets/images/pipeline-map.svg","alt":"本地音乐 MV 管线的八个阶段：词曲与分镜、歌曲生成、质检与母带、关键帧、图生视频、裁切拼接、逐帧包装、质检与交付，并标出《山风跑过的地方》的实测耗时。","alt_en":"Eight stages of a local music-video pipeline: lyrics and storyboard, song generation, screening and mastering, keyframes, image-to-video, trim and concat, per-frame packaging, QC and delivery, with measured timings for Where the Mountain Wind Runs.","caption":"自绘示意图：以《山风跑过的地方》为例，八段流水线、各段所用模型与实测机时；全片机时约 80.6 分钟。","caption_en":"Original diagram: the eight-stage pipeline with the models and measured machine time of Where the Mountain Wind Runs; about 80.6 minutes in total.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

一条完整的本地音乐 MV 管线被拆成八段：词曲与分镜、歌曲生成、质检与母带、关键帧、图生视频、裁切拼接、逐帧包装、质检与交付。前两段定「是什么」，接着两段定「唱得对不对、好不好听」，后四段定「画面怎么动、字幕怎么亮、成片怎么封」。每段都留一种可复核的产物：JSON、日志、校验文件，或者成片本身。

模型会换、步骤会增减，但这八段的分工不变——所以案例页之间可以横向对比，换一首歌也能照着走。

## 已发布案例

| 案例 | 规格 | 模型栈 | 实测机时 | 许可 | 入口 |
|---|---|---|---|---|---|
| 01《山风跑过的地方》 | 111.46 秒 · 24 镜 · 1920×1080 / 24 fps | YuE2-3B → Qwen-Image 2.1 → LTX-2.5 → 自研字幕引擎 | ≈80.6 分钟（不含人工） | 非商用组合（CC BY-NC 4.0 等） | [管线全文](../01-shanfeng-mv/) |

第一例《山风跑过的地方》是「山野民谣·五首」的第一首：纯风景、无人物、无对白，18 句歌词落在 24 个镜头里。它第一次把「歌曲 → 关键帧 → 镜头 → 逐帧合成」整条链路完整留档；案例页内可以直接在线观看 720p MV、试听母带 MP3，也可以照着 GitHub 上的脚本复跑。

## 复现前要知道的三件事

- **硬件门槛**：案例 01 在 RTX 5090 Laptop（24 GB 显存）· 32 GB 内存 · Windows 上完成；9 个模型权重合计约 54.4 GiB。生成任务必须串行，并行会超出 24 GB 显存。
- **三种复现方式**：只看结果（读页 + 在案例页直接看 720p MV）；复用母带与 ASR 记录、只重做画面（约 78 分钟机时）；从歌曲 seed 重新生成、走完全程（约 80 分钟，外加试稿）。
- **许可是逐项算的**：代码是 MIT，AI 画面与歌曲是「非商用」组合；想商用，要按仓库里的许可清单逐项替换或取得授权，不能只看「代码开源」四个字。站内在线播放的 MV 预览与试听音频均为 CC BY-NC 4.0，仅限非商业使用。

## 每一篇案例页怎么读

每篇案例固定九块，按「先结论、再过程、后证据」排列：成片规格、在线观看与试听、整条管线的耗时、模型选型、分步脚本、质量判断与返工、混编成片、许可边界、复现入口、与上一支的差异。时间紧就只看每节第一段和表格；要动手就照「复现入口」一节进 GitHub，先跑 00 号预检脚本。

想先补基础，可以按顺序读 [AI 音乐实验室](../../lab-index/) 的本地部署课、[本地批量生成流水线](../../project-local-batch-pipeline/) 与 [模型安装、权重管理、量化与显存/速度取舍](../../lab-l02-models-weights-quantisation/)；本专栏展示的是这些方法在一支真实作品上的合并使用。

## 许可与更新

站内这一专栏的文字与自绘示意图由 midicn 原创，按 CC BY 4.0 发布；案例中引用的歌曲、画面、模型权重与第三方素材保留各自的许可（案例 01 的成片与音频为 CC BY-NC 4.0，仅限非商业使用）。每新增一支作品就加一篇案例页；旧页只做勘误，不改历史数据。

## 相关条目

进一步对照：[[glossary:mastering]]、[[glossary:loudness-normalization]]、[[glossary:sync-license]]。
:::

::: en
"Production pipelines" is the case library of the AI music site: **one page per piece, laying out every decision from a lyric sheet to a playable film**. Which software and models were used, how candidates were compared, what went into and out of each step and how long it took, where rework happened, how the final cut was assembled, where the licence line sits, and which command reproduces it — each new piece adds a case page.

Every reproducible script, data file, log and raw record lives in the GitHub repository [`local-ai-lyrics-song-music-mv-pipeline`](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline); the pages here only distil, compare and guide the reading. Every number has a source in the repository: timings come from run logs, selection verdicts from benchmark records, specifications from the final verification file. If a number is not in the repository, it is not written here.

> This column keeps single personal-MV case studies only. For continuous batch production, same-brief multi-model comparisons and a listenable, downloadable free asset library, go to the [AI Music Studio](../../studio/): it runs its own S0–S6 pipeline under a separate licence framing. Do not mix the two.

## The eight stages of a pipeline

```image
{"src":"assets/images/pipeline-map-en.svg","alt":"Eight stages of a local music-video pipeline: lyrics and storyboard, song generation, screening and mastering, keyframes, image-to-video, trim and concat, per-frame packaging, QC and delivery, with measured timings for Where the Mountain Wind Runs.","alt_en":"Eight stages of a local music-video pipeline: lyrics and storyboard, song generation, screening and mastering, keyframes, image-to-video, trim and concat, per-frame packaging, QC and delivery, with measured timings for Where the Mountain Wind Runs.","caption":"Original diagram: the eight-stage pipeline with the models and measured machine time of Where the Mountain Wind Runs; about 80.6 minutes in total.","caption_en":"Original diagram: the eight-stage pipeline with the models and measured machine time of Where the Mountain Wind Runs; about 80.6 minutes in total.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

A complete local music-video pipeline is broken into eight stages: lyrics and storyboard, song generation, quality screening and mastering, keyframes, image-to-video shots, trimming and concatenation, per-frame packaging, and final QC and delivery. The first two decide what the piece is; the next two decide whether the vocal is right and sounds good; the last four decide how the picture moves, how the lyrics light up and how the film is muxed. Each stage leaves a reviewable artifact: JSON, logs, a verification file, or the film itself.

Models change and steps come and go, but the division of labour across these eight stages stays the same — which is what makes case pages comparable and lets you follow them with a different song.

## Published cases

| Case | Format | Model stack | Measured machine time | Licence | Entry |
|---|---|---|---|---|---|
| 01 · Where the Mountain Wind Runs | 111.46 s · 24 shots · 1920×1080 / 24 fps | YuE2-3B → Qwen-Image 2.1 → LTX-2.5 → custom subtitle engine | ≈80.6 min (excluding human time) | Non-commercial bundle (CC BY-NC 4.0 etc.) | [Full pipeline](../01-shanfeng-mv/) |

Case 01, "Where the Mountain Wind Runs", is the first of five original folk songs: pure landscape, no people, no dialogue, 18 lyric lines carried by 24 shots. It is the first complete record of the song → keyframe → shot → per-frame assembly chain; the case page lets you watch the 720p MV and audition the master MP3, and the scripts on GitHub let you rerun it.

## Three things to know before reproducing

- **Hardware floor**: case 01 ran on an RTX 5090 Laptop (24 GB VRAM), 32 GB RAM and Windows; its nine model weight files total about 54.4 GiB. Generation tasks must run one at a time — parallel jobs exceed 24 GB of VRAM.
- **Three ways to reproduce**: look only (read the page and watch the 720p MV right on the case page); reuse the master and ASR records and redo only the picture (about 78 minutes of machine time); or restart from the song seed and run everything (about 80 minutes plus drafts).
- **Licensing is counted item by item**: the code is MIT, while the AI picture and song form a non-commercial bundle. To go commercial, replace or license items one by one against the repository's licence inventory — "open-source code" alone is not enough. The MV preview and audio streamed on this site are CC BY-NC 4.0, for non-commercial use only.

## How to read a case page

Each case follows the same nine blocks, in the order conclusion → process → evidence: film specs, online video and audio, pipeline timings, model selection, step-by-step scripts, quality checks and rework, assembly, licence boundary, reproduction entry, and what changed from the previous film. Short on time: read the first paragraph and the tables of each section. Ready to build: follow the reproduction entry to GitHub and run the readiness check at step 00 first.

For foundations, read the AI Music Lab lessons on local deployment in order — [AI Music Lab](../../lab-index/), [Local batch generation pipeline](../../project-local-batch-pipeline/) and [Models, weights, quantisation and VRAM/speed trade-offs](../../lab-l02-models-weights-quantisation/); this column shows those methods combined on one real piece.

## Licensing and updates

The text and original diagrams in this column are by midicn and published under CC BY 4.0; songs, pictures, model weights and third-party assets cited in a case keep their own licences (the film preview and audio of case 01 are CC BY-NC 4.0, non-commercial only). Each new piece adds a case page; old pages receive corrections only and never have their historical data rewritten.

## Related entries

See also: [[glossary:mastering]], [[glossary:loudness-normalization]], [[glossary:sync-license]].
:::

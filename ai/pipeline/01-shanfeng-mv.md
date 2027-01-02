---
id: "pipeline/01-shanfeng-mv"
site: "ai"
cat: "L"
title: "01《山风跑过的地方》管线全记录"
title_en: "01 · Where the Mountain Wind Runs: Full Pipeline Record"
summary: "111 秒纯风景 MV 的本地管线：横评选型、8 阶段耗时、逐帧合成与许可边界"
summary_en: "How a 111-second landscape MV was built locally: model selection, eight stages, timings, QC, assembly and licences."
level: core
tags: ["管线实战", "MV", "本地模型", "案例", "山风跑过的地方"]
tags_en: ["pipeline", "music video", "local models", "case study", "landscape folk"]
alias: ["山风跑过的地方", "山风 MV 管线", "shanfeng pipeline", "01-shanfeng-mv"]
order: 901
links: ["[[glossary:loudness-normalization]]", "[[glossary:true-peak]]", "[[glossary:mastering]]", "[[glossary:sync-license]]"]
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/README.md
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/01-overview.md
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/02-model-selection.md
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/07-assembly-and-qc.md
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/08-reproduce-step-by-step.md
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/records/mv/final_verify.json
updated: 2027-01-02
example_mode: "references"
example_basis: "本页数字全部来自公开复现仓库的运行日志、横评记录与最终校验文件：耗时、帧数、响度与哈希都可逐项复核，不依赖转述或听感。"
reviewed_on: 2026-12-29
next_review: 2027-06-27
freshness: current
source_level: B
content_type: article
---

::: zh
《山风跑过的地方》是「山野民谣·五首」的第一首：从清晨山梁唱到黄昏牧铃，画面全部是风景，没有人物、没有对白。成片长 111.458 秒、24 个镜头、1920×1080 / 24 fps，全流程在一台 RTX 5090 Laptop（24 GB 显存）上离线跑完。先看 MV（720p 预览，带完整音轨与字幕），再听成片所用的母带原曲（111.44 秒）：

```video
{"src":"assets/video/song01_preview_720p.mp4","poster":"assets/video/song01_mv_poster.jpg","title":"《山风跑过的地方》MV（720p 预览，带完整音轨与字幕）","title_en":"Where the Mountain Wind Runs — MV (720p preview, with audio and subtitles)","caption":"完整成片预览（720p）：1280×720 · 24 fps · H.264 / AAC，带完整音轨与字幕；点击播放。源仓库许可 CC BY-NC 4.0，仅限非商业使用。","caption_en":"Full film preview (720p): 1280×720 · 24 fps · H.264 / AAC, with complete audio and subtitles; click to play. Source repository licence CC BY-NC 4.0, non-commercial use only.","credit":"midicn · CC BY-NC 4.0","credit_en":"midicn · CC BY-NC 4.0","width":1280,"height":720}
```

```audio
{"src":"assets/audio/song01_final.mp3","title":"《山风跑过的地方》母带（111.44 秒）","title_en":"Where the Mountain Wind Runs — master (111.44 s)","caption":"案例 01 成片所用母带（MP3 320 kbps），响度 −16.0 LUFS；源仓库许可 CC BY-NC 4.0，仅限非商业使用。","caption_en":"The master used in case 01 (MP3 320 kbps) at −16.0 LUFS; source repository licence CC BY-NC 4.0, non-commercial use only.","credit":"midicn · CC BY-NC 4.0","credit_en":"midicn · CC BY-NC 4.0"}
```

## 成片规格、在线观看与试听

| 项目 | 实测值 |
|---|---|
| 时长 / 帧数 | 111.458 s · 2675 帧（24 fps） |
| 画面 | 1920×1080 · H.264 High@L4.2 · yuv420p · 约 17.95 Mbps |
| 音频 | AAC-LC · 48 kHz 立体声 · 192 kbps（实测约 194 kbps）· −16.0 LUFS / −1.9 dBTP / LRA 6.5 LU |
| 母带歌曲 | 111.44 s · FLAC 48 kHz / 16 bit · −16.00 LUFS / −1.98 dBTP；纯线性增益 −1.47 dB |
| 编码设置 | libx264 preset slow · CRF 15 · g=48 · bf=2；AAC 192k；首 0.70 s 淡入、末 0.46 s 淡出 |
| 镜头构成 | 24 镜 = 1 片头 + 18 句歌词各 1 镜 + 4 镜纯风景间奏（两段）+ 1 片尾 |
| 原始成片 | 252,892,526 字节（241.2 MiB）；SHA-256 已记入 `records/mv/final_verify.json`，与 2026-12-27 打包复跑逐字节一致 |
| 仓库预览版（本页在线播放） | 1280×720 · H.264 CRF 29 · AAC 112k · 21 MB（GitHub `assets/preview/preview_720p.mp4`） |

## 整条管线：8 个阶段，约 80.6 分钟机时

```image
{"src":"assets/images/pipeline-01-timings.svg","alt":"《山风跑过的地方》八个阶段的实测耗时条形图：歌曲生成 36.1 秒、ASR 质检约 60 秒、母带约 8 秒、关键帧 800.5 秒、图生视频 3619.1 秒、裁切拼接 34.9 秒、逐帧合成编码 243.1 秒、质检物料约 30 秒。","alt_en":"Bar chart of measured time per stage for Where the Mountain Wind Runs: song generation 36.1 s, ASR check about 60 s, master about 8 s, keyframes 800.5 s, image-to-video 3619.1 s, trim and concat 34.9 s, composite and encode 243.1 s, QC stills about 30 s.","caption":"自绘示意图：04→07 主体 4697.6 秒（约 78.3 分钟），图生视频一段占 60.3 分钟、为主体的 77%。","caption_en":"Original diagram: the 04→07 body takes 4697.6 s (about 78.3 min); image-to-video alone takes 60.3 min, 77% of the body.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

整条管线在 2026-12-17 跑完：**04→07 主体 4697.6 秒 ≈ 78.3 分钟**；加 08 质检物料约 30 秒，再加歌曲 36.1 秒与 ASR / 母带约 70 秒，全片约 **80.6 分钟机时**。开发、五首歌 18 个候选的批量试稿与人工抽帧复核都不计入。模型生成（04 + 05）占主体 94.1%，其中图生视频一段 60.3 分钟——**要提速，先改 05，而不是抠 06 / 07**。

三个不那么直觉的设计决定：

- **视频走两阶段，而不是直出 1080p**：24 GB 显存下直接生成 1920×1088 既慢又容易 OOM；先在 960×544 用 8 步把运动与构图定下来，潜空间 ×2 放大后再用 3 步精修到 1920×1088，平均 1.31 秒/帧。
- **镜头帧数比成片多**：LTX 要求 `length = 8n+1`，脚本向上取到最近的 8n+1；第 06 步再按 `target_frames` 精确截断，24 镜合计 2675 帧。
- **丢弃 LTX 的原生环境声**：LTX 2.5 会同步生成风声鸟鸣，但成片音轨只由母带担任；06 步 `-an` 去掉原声，07 步只混母带 FLAC。

## 选型：三场同题横评，加一次自研

```image
{"src":"assets/images/pipeline-01-selection.svg","alt":"三场同题横评的结果卡：图像 11 个模型选出 Qwen-Image 2.1 Base，视频 4 个模型选出 LTX-2.5 22B 两阶段，音乐 7 个模型对照后本案用 YuE2-3B，字幕自研 overlay_engine.py。","alt_en":"Result cards of three same-prompt benchmarks: Qwen-Image 2.1 Base chosen from 11 image models, two-stage LTX-2.5 22B from 4 video models, YuE2-3B for this film after a 7-model music comparison, and the custom overlay_engine.py for subtitles.","caption":"自绘示意图：每张卡记录同题实测的关键数字与落选原因；原始报告在 GitHub 的 records/selection/。","caption_en":"Original diagram: each card records the key numbers and the reason the alternatives lost; raw reports live in records/selection/ on GitHub.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| 环节 | 最终采用 | 同题实测 | 为什么不是备选 |
|---|---|---|---|
| 关键帧 | Qwen-Image 2.1 Base INT8 + Qwen3-VL 8B | 11 个本地图像模型 × 3 主题 × 3 seed = 99 张；1024² 下 13.6 s/张，唯一 S 档 | Turbo 5.3 s/张留作提速备选；Ideogram 4 在都市主题 3 张全被安全过滤且非商用；其余档位在细节或跨 seed 稳定性上落后 |
| 镜头 | LTX-2.5 22B distilled NVFP4 + Gemma 4 12B | 4 个模型同关键帧、约 5 秒：LTX 92.5 s；H3 220.4 s；FastH3 214.3 s；Wan2.2 111.5 s | H3 动作近乎静态；FastH3 后段脸漂；Wan2.2 只有 832×480@16fps 且无音频 |
| 歌曲 | YuE2-3B INT8 | 另做 3 个带人声 + 4 个器乐可商用模型对照；YuE2 出 1 分 51 秒整曲，3 个 seed 可量化筛选 | 要的是 1.5–2 分钟完整中文民谣与批量出稿；代价是 CC BY-NC 许可与个别字咬字含糊 |
| 字幕 | 自研 `overlay_engine.py`（Pillow + NumPy） | 与原始成片 6 个时刻逐像素比对，MAE 1.3–2.1 / 255 | ASS 字幕与剪映模板做不出逐字弹性缩放、手绘金线、粒子和风线，或者很脆 |
| 合成 | ffmpeg 9.0.2 | 07 步单遍管道 243.1 s | 未试其他方案：单遍管道已够快，不落中间帧 |

**必须说清的局限**：图像横评用的是 1024×1024 人像主题（古风、都市、奇幻），本片是 1080p 纯风景——横评证明的是「同一代际里 Qwen-Image 2.1 Base 的细节与稳定性最好」，不是「它在所有风景上必然第一」。要做严格的风景 A/B，可以复用 `data/shotlist.json` 的 scene，对 11 个模型各跑 3 张。

**为什么不做 4K**：同一台机器上，两阶段 4K（1920×1088 基座 → 潜空间 ×2 → 4K 3 步精修）比直出 4K 快 42%（2 秒镜头 290.8 s 对 502.1 s，峰值显存 23.6 GB），但 3 秒 4K 已要 506.3 s，111 秒全片是 5 小时级。本片没有 4K 交付要求，所以成片定为 1080p。

## 分步怎么做：00–09 十个脚本

| 阶段 | 脚本 | 输入 → 输出 | 实测耗时 |
|---|---|---|---|
| 预检 | [`00_preflight.py`](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/reproduce/00_preflight.py) | 环境、字体、ComfyUI 可达性、9 个权重与 SHA-256 → `READY` | 数秒 |
| 歌曲 | `01_gen_song_yue2.py` | 风格提示 + 18 句歌词 + 3 个 seed → 3 首 FLAC + ABC 曲谱 | 36.1 / 39.1 / 39.2 s |
| 质检 | `02_check_song_asr.py` | 候选 FLAC → faster-whisper small 逐词 JSON、逐句 LCS、覆盖率 | 约 1 分钟 / 首 |
| 母带 | `03_master_song.py` | seed 20262001 → 线性增益 −1.47 dB → −16.00 LUFS / −1.98 dBTP | 约 8 s |
| 关键帧 | `04_gen_keyframes.py` | 24 条 scene → 24 张 1920×1088 PNG | 800.5 s（32.1–36.4 s / 张） |
| 镜头 | `05_gen_shots.py` | 24 张关键帧 + 24 条 motion → 24 段 1920×1088 @ 24 fps | 3619.1 s（54.4–331.3 s / 镜） |
| 裁切拼接 | `06_build_base.py` | 24 段镜头 → 裁 1080 + 精确帧数 + 无损拼接 → `base_timeline.mp4` | 34.9 s |
| 合成封装 | `07_composite_final.py` | 底片 + 母带 FLAC + ASR 时间戳 → 逐帧 RGBA 叠加 → x264 / AAC | 243.1 s（约 11 fps） |
| 物料 | `08_make_deliverables.py` | 成片 → 封面、20 帧接触表、24 镜总览、6 帧字幕图、`final_verify.json` | 约 30 s |
| 终检 | `09_verify_final.py` | 成片 → 7 项硬检查 + 参考哈希比对 | 数秒 |

所有脚本从 `reproduce/config.py` 读路径，优先级是「环境变量 > `config.local.json` > 默认值」；`SHANFENG_OUTPUTS` 可以把产物指到仓库外。每一步都会打印一行可检索的记录：06 的 `BASE_DONE frames=2675/2675`、07 的 `ENCODE_DONE rc=0 dec_rc=0`、08 的 `DONE {...}`、09 的 `ALL_OK`。逐镜 seed 全部显式写死：关键帧 `202618200 + 镜号 − 1`，LTX `202618300 + 镜号 × 7`，精修 seed 再加 1。

运行环境同样全部记录在案：Windows（PowerShell）· ComfyUI 0.49.1 · Python 3.13.14 · PyTorch 2.15.0+cu132 · ffmpeg 9.0.2 · Pillow 13.0.0 · NumPy 2.5.5；质检 ASR 是 faster-whisper small、CPU、int8，只做核对与时间戳，不参与生成。9 个权重合计约 54.4 GiB，清单与 SHA-256 在 `data/model_manifest.json` 与 `docs/08`。

## 质量与返工：怎么判断「能用」

**歌曲先过数字关**。三首选曲用同一份歌词、同一段风格提示（104 BPM、G 大调、吉他民谣女声），由本地 faster-whisper small 逐句核对后打分：

| seed | 生成耗时 | 时长 | 平均 LCS 比 | ≥0.6 覆盖率 | 原始响度 / 真峰值 | 结论 |
|---|---|---|---|---|---|---|
| 20262001 | 36.1 s | 111.44 s | 0.716 | 0.833 | −14.53 LUFS / −0.51 dBTP | 选中：指标准最高，起唱 8.98 s、收尾 109.54 s |
| 20262002 | 39.1 s | 120.0 s | 0.518 | 0.333 | −12.86 LUFS / +0.12 dBTP | 落选：覆盖率低，真峰值已过 0 dBTP |
| 20262003 | 39.2 s | 119.96 s | 0.462 | 0.389 | −14.45 LUFS / −0.34 dBTP | 落选：28.36 秒才进人声，前奏太长 |

选稿后的母带只做一件事：整体线性增益 −1.47 dB，把 −14.53 LUFS / −0.51 dBTP 拉到 **−16.00 LUFS / −1.98 dBTP**（LRA 6.8 LU）。没有压缩、EQ 或限幅——目标是让交付规格稳定，不是把歌做响。

- **关键帧过三关**：24 张全部是纯风景（负向词显式排除人物与文字）、1920×1088 留出上下各 4 px 裁切余量、每张 seed 可复算。
- **镜头逐镜计时**：24 镜全部出片，单镜 54.4–331.3 秒，平均 1.31 秒/帧；最短是 41 帧的片尾 s24，最长是 217 帧的片头 s01。
- **字幕引擎逐像素比对**：6 个时刻渲染帧与原始成片同刻帧的平均绝对误差只有 1.3–2.1 / 255，肉眼一致；差异来自 H.264 压缩，不是图层逻辑。
- **成片过 7 项硬检查**：MP4 / H.264、1920×1080、24 fps、AAC 音轨、2675 帧、响度与 −16.0 LUFS 相差不超过 0.6、真峰值不高于 −1.0 dBTP，最后由 09 独立复核。

**最硬的一条证据是逐字节复现**：2026-12-27 的打包自检里，只给仓库脚本与素材（`base_timeline.mp4`、母带 FLAC、字体），07→08→09 端到端重跑 221.2 秒，输出的成片大小 252,892,526 字节、SHA-256 与 2026-12-17 的原始成片逐字节一致。01 / 04 / 05 依赖 ComfyUI 推理，打包时没有重跑（9 个权重与 SHA-256 已核对齐全）；生成模型在不同驱动或库版本下不保证逐字节相同，用相同 seed 与参数应得到视觉上高度一致的画面。

**返工与大坑**（仓库 README 逐条记录）：歌词先定时间、画面后填；纯风景必须写负向词并在提示词里「#防人」；LTX 用两阶段、不要直出高分辨率；每个 seed 显式写死；歌曲靠 ASR 指标筛而不是凭耳朵；字幕是逐帧图形程序，不是一条 ASS 文件。

## 混编成片：三套时间轴，一次单遍编码

成片不是把 24 段视频和歌直接拼在一起，而是让三套时间各管各的：

| 时间体系 | 来源 | 用途 |
|---|---|---|
| 镜头时间轴 | `shots_data.py` 的 `target_frames` 逐镜累加（24 fps，合计 2675 帧） | 截帧、拼接、分镜总览、片头片尾起止 |
| 歌词显示时间 | `shots_data.py` 的 `LYRICS`（start / end） | 每句的入场、逐字点亮、强调金线、退场 |
| 歌词唱词时间 | ASR 逐词时间戳（过滤掉 8 秒前的器乐误识段后与 18 句配对） | 逐字入场 `t_enter = max(L.start + 0.02, t_sung − 0.20)` |

两套歌词时间故意解耦：镜头可以比一句歌词长或短，字幕引擎只认自己的时间表，改画面不会动字幕。屏幕文字一律用原创歌词原文，ASR 只贡献时间戳——3B 模型个别字含糊，ASR 甚至把「青青山梁」听成了「轻轻善良」。

**最后一遍（07 步）是一条单遍管道**：ffmpeg 解码 `base_timeline.mp4` → Python 逐帧（0…2674，`t = i / 24`）渲染 1920×1080 的 RGBA 透明层——片头 7 个 164 px 大字逐字回弹、18 句歌词逐字点亮、手绘波浪金线、13 种线稿图标、30 光尘 + 11 花瓣 + 风线、片尾卡与 AI 生成标识——`Image.alpha_composite` 叠到画面帧，RGB 直接灌进 ffmpeg 编码器，同时读入母带 FLAC：`-c:v libx264 -preset slow -crf 15 -profile:v high -level 4.2 -pix_fmt yuv420p -g 48 -bf 2 -c:a aac -b:a 192k -ar 48000 -ac 2 -t 111.4583`，首 0.70 秒淡入、末 0.46 秒淡出。实测 243.1 秒（2675 帧，约 11 fps），不落任何中间帧。

## 许可：这一版能不能商用

**结论：现有成片不能直接商用。** 代码、文档、模型权重、字体与输出音频逐项不同：

| 资产 | 许可 | 商用结论 | 说明 |
|---|---|---|---|
| 复现脚本与字幕引擎 | MIT | 可商用 | 代码本身可自由使用、修改、再分发 |
| 文档、数据、日志、预览图 | CC BY-NC 4.0 | 非商业 | 需署名 + 标明修改 + 非商业使用 |
| 歌曲：YuE2-3B 权重与输出 | CC BY-NC 4.0 + Individual Creator Permission | 个人创作者可变现；公司需授权 | 个人可发布、出售、授权其输出；公司或商业实体使用权重需商业许可 |
| 关键帧：Qwen-Image 2.1 Base 与 VAE | Qwen Research License | 不可商用 | 仅限研究 / 评估 |
| 镜头：LTX-2.5 22B、LTX VAE / upscaler / 投影 | LTX-2.x Community License | 有条件商用 | 年营收低于 1000 万美元可免费商用，须遵守社区许可条件 |
| 文本编码器 Qwen3-VL 8B、Gemma 4 12B 基座 | Apache-2.0 | 可商用 | Gemma 的 LTX 投影部分随 LTX 条件 |
| 字幕字体 simkai / msyh | Windows 系统字体 | 不随仓库分发 | 商用需换成 Noto CJK 或霞鹜文楷等 OFL 字体 |
| 本页在线试听音频 | CC BY-NC 4.0 | 非商业 | 仅用于本页试听，非商业使用 |
| 本页在线播放 MV（720p 预览） | CC BY-NC 4.0 | 非商业 | 仅用于本页观看，非商业使用；1080p 原始成片未上站 |

**想商用怎么换**：零门槛路线是音乐换 ACE-Step 1.5 XL Turbo（MIT），关键帧换 MOSS Image、SenseNova U1.6 或 Z-Image Turbo（Apache-2.0），视频换 Wan2.2 I2V 14B（Apache-2.0），字体换 OFL 字体；可接受条件、追求质量的路线见仓库 `docs/13-license-inventory.md` 第 4 节。个人创作者可依 YuE2 的 Individual Creator Permission 商用其输出，但本片的 Qwen-Image 2.1 关键帧仍须替换。

站内这一页的文字、表格与三张自绘示意图由 midicn 原创，按 CC BY 4.0 发布；在线播放的 MV 预览、试听音频、引用的数字与脚本以源仓库许可为准（署名 `local-ai-lyrics-song-music-mv-pipeline contributors`）。

## 复现入口：从哪开始，多久跑完

| 路线 | 你要做什么 | 需要 | 耗时 |
|---|---|---|---|
| A · 只看 | 看 GitHub 里的 720p 预览、24 镜总览、音频与日志 | 无 | 0 |
| B · 复用歌曲重做画面 | `00 → 04 → 05 → 06 → 07 → 08 → 09` | 24 GB 级 NVIDIA GPU + ComfyUI 0.49.1 + 7 个画面权重 | 约 78 分钟 |
| C · 从零全流程 | `00 → 01 → 02 → 03 → 04 → … → 09` | 再加 YuE2-3B 权重（3.69 GiB） | 约 80 分钟（3 个 seed 全抽约多 78 秒） |
| D · 离线重渲染 / 验证 | 只跑 `07 → 08 → 09`（需已有 `base_timeline.mp4`），或只跑 `09` 验片 | 无需 GPU；ffmpeg + Pillow + NumPy + 楷体 / 雅黑 | 07 约 4 分钟 |

开始之前先在仓库根目录运行 [`python reproduce/00_preflight.py`](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/reproduce/00_preflight.py)：它检查 Python 包、ffmpeg、字体、ComfyUI 是否可达，以及 9 个权重的 SHA-256；看到 `READY` 再往下走。生成任务务必串行——同一时刻只跑一个重 GPU 任务（关键帧或 LTX），24 GB 显存刚好够，并行会 OOM。

全部入口都在 GitHub 仓库 [midicn/local-ai-lyrics-song-music-mv-pipeline](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline)：

- [第 01 首 README（含 720p 预览与「最值钱的坑」）](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/README.md)
- [docs/01 · 成片与全流程总览](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/01-overview.md) ｜ [docs/02 · 模型选型全过程](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/02-model-selection.md) ｜ [docs/07 · 组装、编码与质检](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/07-assembly-and-qc.md) ｜ [docs/08 · 从零复现](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/08-reproduce-step-by-step.md)
- [docs/09 · 许可与合规](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/09-licenses-and-compliance.md) ｜ [docs/13 · 逐项许可与免费商用选型](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/13-license-inventory.md) ｜ [LICENSE-CONTENT.md](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/LICENSE-CONTENT.md)
- [reproduce/ 脚本目录](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/songs/01-shanfeng-mv/reproduce) ｜ [data/shotlist.json](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/data/shotlist.json) ｜ [records/selection/](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/songs/01-shanfeng-mv/records/selection) ｜ [records/mv/final_verify.json](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/records/mv/final_verify.json)

## 与上一支的差异

本页是「管线实战」专栏的第一篇，01 就是基线：第一次把歌曲、关键帧、镜头、逐帧合成到成片的全链路连同日志一起留档。后续案例会在本节列出与上一支的差异——换了哪个模型、时长与镜头数怎么变、哪一段更费机时、许可有没有变。版本记录：2026-12-17 成片产出；2026-12-27 复现仓库打包并通过逐字节复跑；2026-12-28 案例页上线，加入在线试听；2026-12-29 页面内嵌 MV 720p 预览在线播放。

## 相关条目

进一步对照：[[glossary:loudness-normalization]]、[[glossary:true-peak]]、[[glossary:mastering]]、[[glossary:sync-license]]。
:::

::: en
Where the Mountain Wind Runs is the first of five original landscape folk songs: it travels from a morning ridge to evening cowbells, and every frame is scenery — no people, no dialogue. The film runs 111.458 seconds in 24 shots at 1920×1080 / 24 fps, built fully offline on one RTX 5090 Laptop (24 GB VRAM). Start by watching the MV (720p preview, with complete audio and subtitles), then listen to the master used in the film (111.44 s):

```video
{"src":"assets/video/song01_preview_720p.mp4","poster":"assets/video/song01_mv_poster.jpg","title":"Where the Mountain Wind Runs — MV (720p preview, with audio and subtitles)","title_en":"Where the Mountain Wind Runs — MV (720p preview, with audio and subtitles)","caption":"Full film preview (720p): 1280×720 · 24 fps · H.264 / AAC, with complete audio and subtitles; click to play. Source repository licence CC BY-NC 4.0, non-commercial use only.","caption_en":"Full film preview (720p): 1280×720 · 24 fps · H.264 / AAC, with complete audio and subtitles; click to play. Source repository licence CC BY-NC 4.0, non-commercial use only.","credit":"midicn · CC BY-NC 4.0","credit_en":"midicn · CC BY-NC 4.0","width":1280,"height":720}
```

```audio
{"src":"assets/audio/song01_final.mp3","title":"Where the Mountain Wind Runs — master (111.44 s)","title_en":"Where the Mountain Wind Runs — master (111.44 s)","caption":"The master used in case 01 (MP3 320 kbps) at −16.0 LUFS; source repository licence CC BY-NC 4.0, non-commercial use only.","caption_en":"The master used in case 01 (MP3 320 kbps) at −16.0 LUFS; source repository licence CC BY-NC 4.0, non-commercial use only.","credit":"midicn · CC BY-NC 4.0","credit_en":"midicn · CC BY-NC 4.0"}
```

## The film at a glance, watch and listen online

| Item | Measured value |
|---|---|
| Duration / frames | 111.458 s · 2675 frames (24 fps) |
| Picture | 1920×1080 · H.264 High@L4.2 · yuv420p · about 17.95 Mbps |
| Audio | AAC-LC · 48 kHz stereo · 192 kbps (about 194 kbps measured) · −16.0 LUFS / −1.9 dBTP / LRA 6.5 LU |
| Song master | 111.44 s · FLAC 48 kHz / 16 bit · −16.00 LUFS / −1.98 dBTP; pure linear gain of −1.47 dB |
| Encode settings | libx264 preset slow · CRF 15 · g=48 · bf=2; AAC 192k; fade in 0.70 s, fade out 0.46 s |
| Shot structure | 24 shots = 1 title + 18 lyric shots (one per line) + 4 instrumental landscape shots (two interludes) + 1 end card |
| Original film | 252,892,526 bytes (241.2 MiB); SHA-256 recorded in `records/mv/final_verify.json`, byte-identical to the 2026-12-27 packaging rerun |
| Repository preview (played on this page) | 1280×720 · H.264 CRF 29 · AAC 112k · 21 MB (GitHub `assets/preview/preview_720p.mp4`) |

## The pipeline: eight stages, about 80.6 minutes of machine time

```image
{"src":"assets/images/pipeline-01-timings-en.svg","alt":"Bar chart of measured time per stage for Where the Mountain Wind Runs: song generation 36.1 s, ASR check about 60 s, master about 8 s, keyframes 800.5 s, image-to-video 3619.1 s, trim and concat 34.9 s, composite and encode 243.1 s, QC stills about 30 s.","alt_en":"Bar chart of measured time per stage for Where the Mountain Wind Runs: song generation 36.1 s, ASR check about 60 s, master about 8 s, keyframes 800.5 s, image-to-video 3619.1 s, trim and concat 34.9 s, composite and encode 243.1 s, QC stills about 30 s.","caption":"Original diagram: the 04→07 body takes 4697.6 s (about 78.3 min); image-to-video alone takes 60.3 min, 77% of the body.","caption_en":"Original diagram: the 04→07 body takes 4697.6 s (about 78.3 min); image-to-video alone takes 60.3 min, 77% of the body.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

The pipeline ran end to end on 17 December 2026: **the 04→07 body took 4697.6 s ≈ 78.3 minutes**; adding stage 08 QC stills (about 30 s), the song (36.1 s) and ASR / mastering (about 70 s) gives about **80.6 minutes of machine time**. Development, the 18 drafts across five songs and manual frame review are excluded. Model generation (04 + 05) is 94.1% of the body, and image-to-video alone takes 60.3 minutes — **to go faster, change stage 05, not 06 / 07**.

Three design decisions that are not obvious:

- **Video runs in two stages, not one 1080p pass**: generating 1920×1088 directly on 24 GB VRAM is both slower and OOM-prone; 8 steps at 960×544 settle motion and composition, a latent ×2 upscale follows, then 3 steps refine to 1920×1088 — 1.31 s per frame on average.
- **Clips are longer than the film**: LTX requires `length = 8n+1`, so the scripts round up to the nearest 8n+1 and stage 06 cuts back to the exact `target_frames`; the 24 shots add up to 2675 frames.
- **LTX native ambience is dropped**: LTX 2.5 also synthesises wind and birdsong, but the film's soundtrack is the master alone; stage 06 strips the clip audio with `-an` and stage 07 muxes only the master FLAC.

## Model selection: three same-prompt benchmarks, one build decision

```image
{"src":"assets/images/pipeline-01-selection-en.svg","alt":"Result cards of three same-prompt benchmarks: Qwen-Image 2.1 Base chosen from 11 image models, two-stage LTX-2.5 22B from 4 video models, YuE2-3B for this film after a 7-model music comparison, and the custom overlay_engine.py for subtitles.","alt_en":"Result cards of three same-prompt benchmarks: Qwen-Image 2.1 Base chosen from 11 image models, two-stage LTX-2.5 22B from 4 video models, YuE2-3B for this film after a 7-model music comparison, and the custom overlay_engine.py for subtitles.","caption":"Original diagram: each card records the key numbers and the reason the alternatives lost; raw reports live in records/selection/ on GitHub.","caption_en":"Original diagram: each card records the key numbers and the reason the alternatives lost; raw reports live in records/selection/ on GitHub.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| Stage | Final pick | Same-prompt measurement | Why not the alternatives |
|---|---|---|---|
| Keyframes | Qwen-Image 2.1 Base INT8 + Qwen3-VL 8B | 11 local image models × 3 topics × 3 seeds = 99 stills; 13.6 s per 1024² image, the only S tier | Turbo at 5.3 s per image is kept as the speed fallback; Ideogram 4 had all 3 urban stills blocked by its safety filter and is non-commercial; the rest trail on detail or seed-to-seed stability |
| Shots | LTX-2.5 22B distilled NVFP4 + Gemma 4 12B | 4 models, same keyframe, about 5 s: LTX 92.5 s; H3 220.4 s; FastH3 214.3 s; Wan2.2 111.5 s | H3 is nearly static; FastH3 drifts in the face late in the clip; Wan2.2 only reaches 832×480@16fps with no audio |
| Song | YuE2-3B INT8 | 3 vocal and 4 instrumental commercially licensed models were compared separately; YuE2 delivers a full 1:51 song and 3 screenable seeds | The brief called for a full 1.5–2 minute Mandarin folk song with batch drafts; the price is a CC BY-NC licence and a few blurred syllables |
| Subtitles | Custom `overlay_engine.py` (Pillow + NumPy) | Per-pixel comparison with the original film at 6 timepoints: MAE 1.3–2.1 / 255 | ASS subtitles and Jianying templates cannot do per-glyph elastic scaling, hand-drawn gold lines, particles and wind strokes — or do them fragilely |
| Mux | ffmpeg 9.0.2 | Stage 07 single-pass pipeline, 243.1 s | No alternative tried: one pass is fast enough and leaves no intermediate frames |

**A limitation worth stating**: the image benchmark used 1024×1024 portrait themes (historical costume, urban fashion, fantasy), while this film is 1080p pure landscape. The verdict it supports is "within this generation Qwen-Image 2.1 Base has the best detail and stability", not "it must win on every landscape". For a strict landscape A/B, reuse the `scene` prompts in `data/shotlist.json` and run three stills per model across the 11 models.

**Why not 4K**: on the same machine, two-stage 4K (1920×1088 base → latent ×2 → 3-step 4K refine) is 42% faster than direct 4K (290.8 s versus 502.1 s for a 2-second shot, 23.6 GB peak VRAM), but a 3-second 4K shot already takes 506.3 s and a 111-second film lands in the five-hour range. This film had no 4K delivery requirement, so it was finished at 1080p.

## Step by step: ten scripts from 00 to 09

| Stage | Script | Input → output | Measured time |
|---|---|---|---|
| Readiness check | [`00_preflight.py`](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/reproduce/00_preflight.py) | Environment, fonts, ComfyUI reachability, 9 weights and SHA-256 → `READY` | a few seconds |
| Song | `01_gen_song_yue2.py` | Style prompt + 18 lyric lines + 3 seeds → 3 FLAC songs and ABC scores | 36.1 / 39.1 / 39.2 s |
| Screening | `02_check_song_asr.py` | Candidate FLACs → faster-whisper small word JSON, per-line LCS, coverage | about 1 min per song |
| Mastering | `03_master_song.py` | Seed 20262001 → linear gain −1.47 dB → −16.00 LUFS / −1.98 dBTP | about 8 s |
| Keyframes | `04_gen_keyframes.py` | 24 scene prompts → 24 stills at 1920×1088 PNG | 800.5 s (32.1–36.4 s each) |
| Shots | `05_gen_shots.py` | 24 stills + 24 motion prompts → 24 clips at 1920×1088 @ 24 fps | 3619.1 s (54.4–331.3 s each) |
| Trim & concat | `06_build_base.py` | 24 clips → crop to 1080 + exact frame counts + lossless join → `base_timeline.mp4` | 34.9 s |
| Composite & mux | `07_composite_final.py` | Base timeline + master FLAC + ASR timestamps → per-frame RGBA overlay → x264 / AAC | 243.1 s (about 11 fps) |
| Deliverables | `08_make_deliverables.py` | Film → cover, 20-frame contact sheet, 24-shot board, 6 subtitle stills, `final_verify.json` | about 30 s |
| Final check | `09_verify_final.py` | Film → 7 hard checks + reference hash comparison | a few seconds |

Every script reads paths from `reproduce/config.py`, with the priority "environment variable > `config.local.json` > default"; `SHANFENG_OUTPUTS` can point outputs outside the repository. Each step prints one greppable record line: stage 06's `BASE_DONE frames=2675/2675`, stage 07's `ENCODE_DONE rc=0 dec_rc=0`, stage 08's `DONE {...}`, stage 09's `ALL_OK`. Every per-shot seed is written down explicitly: keyframes `202618200 + shot − 1`, LTX `202618300 + shot × 7`, and the refine pass adds 1.

The environment is recorded in full as well: Windows (PowerShell) · ComfyUI 0.49.1 · Python 3.13.14 · PyTorch 2.15.0+cu132 · ffmpeg 9.0.2 · Pillow 13.0.0 · NumPy 2.5.5; the ASR checker is faster-whisper small on CPU at int8, used only for checks and timestamps, never for generation. The nine weight files total about 54.4 GiB; the list and SHA-256 values are in `data/model_manifest.json` and `docs/08`.

## Quality control and rework: what "good enough" meant

**The song has to pass the numbers first.** The three candidates share one lyric sheet and one style prompt (104 BPM, G major, folk female vocal) and are scored line by line by local faster-whisper small:

| Seed | Generation | Duration | Mean LCS ratio | Coverage at ≥0.6 | Raw loudness / true peak | Verdict |
|---|---|---|---|---|---|---|
| 20262001 | 36.1 s | 111.44 s | 0.716 | 0.833 | −14.53 LUFS / −0.51 dBTP | Selected: best on every metric; vocal from 8.98 s to 109.54 s |
| 20262002 | 39.1 s | 120.0 s | 0.518 | 0.333 | −12.86 LUFS / +0.12 dBTP | Rejected: low coverage and true peak above 0 dBTP |
| 20262003 | 39.2 s | 119.96 s | 0.462 | 0.389 | −14.45 LUFS / −0.34 dBTP | Rejected: vocals only start at 28.36 s, intro too long |

After the pick, mastering did exactly one thing: a global linear gain of −1.47 dB, moving −14.53 LUFS / −0.51 dBTP to **−16.00 LUFS / −1.98 dBTP** (LRA 6.8 LU). No compression, EQ or limiter — the goal is a stable delivery specification, not a louder song.

- **Keyframes pass three gates**: all 24 are pure landscape (the negative prompt explicitly bans people and text), 1920×1088 leaves 4 px top and bottom for cropping, and every seed can be recomputed.
- **Every shot is timed**: all 24 clips were delivered, 54.4–331.3 s each, averaging 1.31 s per frame; the shortest is the 41-frame end card s24, the longest the 217-frame title s01.
- **The subtitle engine is compared pixel by pixel**: frames rendered at 6 timepoints differ from the original film by a mean absolute error of only 1.3–2.1 / 255, identical to the eye; the gap comes from H.264 compression, not overlay logic.
- **The film passes 7 hard checks**: MP4 / H.264, 1920×1080, 24 fps, AAC audio, 2675 frames, loudness within 0.6 LU of −16.0 LUFS, true peak no higher than −1.0 dBTP — and stage 09 verifies them independently.

**The hardest piece of evidence is byte-identical reproduction**: during the 2026-12-27 packaging self-check, given only the repository scripts and assets (`base_timeline.mp4`, master FLAC, fonts), a 221.2-second end-to-end rerun of 07→08→09 produced a film of 252,892,526 bytes whose SHA-256 matches the 17 December 2026 original byte for byte. Stages 01 / 04 / 05 depend on ComfyUI inference and were not rerun at packaging time (all 9 weights and SHA-256 values were verified); generative models do not promise byte-identical output across drivers or library versions, though the same seeds and parameters should give visually near-identical frames.

**Rework and pitfalls** (logged item by item in the repository README): fix lyric timing before filling pictures; pure-landscape prompts need explicit negatives and a "no people" guard; run LTX in two stages instead of a direct high-resolution pass; write every seed down; screen songs by ASR metrics rather than by ear; subtitles are a per-frame graphics program, not one ASS file.

## Assembly: three timelines, one single-pass encode

The film is not 24 clips joined to a song; three separate timelines each keep their own job:

| Timeline | Source | Used for |
|---|---|---|
| Shot timeline | `target_frames` accumulated per shot in `shots_data.py` (24 fps, 2675 frames in total) | Cutting, concatenation, storyboard board, title and end-card boundaries |
| Lyric display time | `LYRICS` (start / end) in `shots_data.py` | Each line's entry, per-glyph lighting, gold-line sweep, exit |
| Sung-word time | ASR word timestamps (instrumental false hits before 8 s filtered out, then paired with the 18 lines) | Per-glyph entry `t_enter = max(L.start + 0.02, t_sung − 0.20)` |

The two lyric timelines are deliberately decoupled: a shot may be longer or shorter than a line, the subtitle engine only trusts its own schedule, and changing the picture never moves the subtitles. On-screen text always uses the original lyric lines; ASR only contributes timestamps — the 3B model blurs a few syllables, and the ASR even heard one mountain-ridge line as "gently kind".

**The final pass (stage 07) is one single-pass pipeline**: ffmpeg decodes `base_timeline.mp4` → Python renders a 1920×1080 RGBA layer for every frame (0…2674, `t = i / 24`) — the 7-character title springing in at 164 px, 18 lyric lines lighting up glyph by glyph, a hand-drawn wavy gold line, 13 line icons, 30 dust motes + 11 petals + wind strokes, the end card and the AI-generated label — `Image.alpha_composite` lays it over the frame, RGB is piped straight into the ffmpeg encoder while the master FLAC is read in: `-c:v libx264 -preset slow -crf 15 -profile:v high -level 4.2 -pix_fmt yuv420p -g 48 -bf 2 -c:a aac -b:a 192k -ar 48000 -ac 2 -t 111.4583`, with a 0.70 s fade-in and a 0.46 s fade-out. Measured time 243.1 s (2675 frames, about 11 fps) with no intermediate frames written.

## Licensing: can this version be used commercially?

**Verdict: the existing film cannot be used commercially as delivered.** Code, documents, model weights, fonts and the audio output each differ:

| Asset | Licence | Commercial verdict | Notes |
|---|---|---|---|
| Reproduction scripts and subtitle engine | MIT | Commercial use allowed | The code itself may be used, modified and redistributed freely |
| Documents, data, logs, preview stills | CC BY-NC 4.0 | Non-commercial | Attribution + indicate changes + non-commercial use |
| Song: YuE2-3B weights and output | CC BY-NC 4.0 + Individual Creator Permission | Individual creators may monetise; companies need a licence | Individuals may publish, sell and license outputs; companies or commercial entities need a commercial weight licence |
| Keyframes: Qwen-Image 2.1 Base and VAE | Qwen Research License | Not allowed | Research and evaluation only |
| Shots: LTX-2.5 22B, LTX VAE / upscaler / projection | LTX-2.x Community License | Conditional | Free commercial use below USD 10M annual revenue, subject to the community licence terms |
| Text encoders Qwen3-VL 8B, Gemma 4 12B base | Apache-2.0 | Commercial use allowed | The LTX projection part of Gemma follows the LTX terms |
| Subtitle fonts simkai / msyh | Windows system fonts | Not distributed with the repository | Commercial use requires OFL fonts such as Noto CJK or LXGW WenKai |
| Audio streamed on this page | CC BY-NC 4.0 | Non-commercial | Preview listening on this page only |
| MV played on this page (720p preview) | CC BY-NC 4.0 | Non-commercial | Viewing on this page only; the original 1080p film is not hosted here |

**How to switch for commercial use**: the zero-barrier route is ACE-Step 1.5 XL Turbo (MIT) for music, MOSS Image, SenseNova U1.6 or Z-Image Turbo (Apache-2.0) for keyframes, Wan2.2 I2V 14B (Apache-2.0) for shots, and OFL fonts; the quality-first route with acceptable conditions is in section 4 of `docs/13-license-inventory.md` in the repository. Individual creators may commercialise YuE2 outputs under its Individual Creator Permission, but this film's Qwen-Image 2.1 keyframes still have to be replaced.

The text, tables and three original diagrams on this page are by midicn under CC BY 4.0; the MV preview played online, the audio, quoted numbers and scripts follow the source repository licences (attribution: `local-ai-lyrics-song-music-mv-pipeline contributors`).

## Reproducing it: where to start and how long it takes

| Route | What you do | What you need | Time |
|---|---|---|---|
| A · Read only | Browse the 720p preview, 24-shot board, audio and logs on GitHub | Nothing | 0 |
| B · Reuse the song, redo the picture | `00 → 04 → 05 → 06 → 07 → 08 → 09` | A 24 GB-class NVIDIA GPU + ComfyUI 0.49.1 + 7 picture weights | about 78 minutes |
| C · From scratch | `00 → 01 → 02 → 03 → 04 → … → 09` | Plus the YuE2-3B weights (3.69 GiB) | about 80 minutes (3 seeds add about 78 s) |
| D · Offline re-render / verify | Only `07 → 08 → 09` (needs an existing `base_timeline.mp4`), or only `09` to verify a film | No GPU; ffmpeg + Pillow + NumPy + KaiTi / YaHei fonts | 07 takes about 4 minutes |

Before starting, run [`python reproduce/00_preflight.py`](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/reproduce/00_preflight.py): it checks Python packages, ffmpeg, fonts, ComfyUI reachability and the SHA-256 of the 9 weights; continue once it prints `READY`. Run generation jobs one at a time — only one heavy GPU job (keyframes or LTX) at once; 24 GB VRAM is just enough and parallel jobs will OOM.

Every entry point is in the GitHub repository [midicn/local-ai-lyrics-song-music-mv-pipeline](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline):

- [Song 01 README (720p preview and "the most valuable pitfalls")](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/README.md)
- [docs/01 · Film and pipeline overview](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/01-overview.md) | [docs/02 · Model selection](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/02-model-selection.md) | [docs/07 · Assembly, encode and QC](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/07-assembly-and-qc.md) | [docs/08 · Reproduce step by step](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/08-reproduce-step-by-step.md)
- [docs/09 · Licences and compliance](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/09-licenses-and-compliance.md) | [docs/13 · Itemised licences and free-commercial picks](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/13-license-inventory.md) | [LICENSE-CONTENT.md](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/LICENSE-CONTENT.md)
- [reproduce/ scripts](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/songs/01-shanfeng-mv/reproduce) | [data/shotlist.json](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/data/shotlist.json) | [records/selection/](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/songs/01-shanfeng-mv/records/selection) | [records/mv/final_verify.json](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/records/mv/final_verify.json)

## What changed from the previous film

This page is the first entry in the Production pipelines column, so 01 is the baseline: the first time the whole song → keyframes → shots → per-frame assembly chain was archived together with its logs. Later cases will list their differences from the previous film here — which model changed, how duration and shot count moved, which stage costs more machine time, whether the licence changed. Version log: 17 December 2026 film delivered; 27 December 2026 reproduction repository packaged and byte-identical rerun verified; 28 December 2026 case page published with online listening; 29 December 2026 the 720p MV preview embedded for online playback.

## Related entries

See also: [[glossary:loudness-normalization]], [[glossary:true-peak]], [[glossary:mastering]], [[glossary:sync-license]].
:::

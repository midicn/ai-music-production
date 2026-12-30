---
id: "studio/learn/l04-local-deploy"
site: "ai"
cat: "M"
title: "AI 音乐入门 04：本地部署——先检测，再装模型"
title_en: "AI Music 101, Lesson 04: local deployment — check first, then install"
summary: "用只读脚本按显存分档选模型；在ComfyUI跑本地工作流，再把音频接回工作台。"
summary_en: "Run a read-only check, pick a model by VRAM tier, run local workflows in ComfyUI, then bring the audio back to the workbench."
level: "core"
tags: ["AI音乐工坊", "入门课程", "本地部署", "硬件检测", "ComfyUI"]
tags_en: ["ai music studio", "beginner course", "local deployment", "hardware check", "ComfyUI"]
alias: ["本地部署", "deploy-check", "L04"]
order: 934
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/music-studio
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/README.md
updated: "2026-12-30"
example_mode: "references"
example_basis: "检测脚本、分档、权重目录与 ComfyUI 步骤依据 Studio 部署页 studio-deploy.html 与 music-studio/README.md（2026-12-30）。"
---

::: zh

本地部署最容易犯的错，是先下载了几十 GB 权重才发现显存不够、环境缺件、或者模型目录放错。正确顺序是：**先用只读脚本检测机器，再按档选模型，最后才安装和冒烟**。本课全程不要求你成为运维工程师，但要求你别跳过第 1 步。

```image
{"src":"assets/images/studio-deploy-flow.svg","alt":"本地部署四步流程图：只读检测、按档选模型、部署与冒烟、接入在线工作台；四模型权重登记合计约 45.75 GiB。","alt_en":"Four local deployment steps: read-only check, choose a model by tier, deploy and smoke-test, connect to the online workbench; registered weights total about 45.75 GiB.","caption":"自绘示意图：先检测再部署，按显存分档选择模型或改用 BYOK；24 GB 也不代表四个模型能同时常驻。","caption_en":"Original diagram: check before deploying, choose by VRAM tier or use BYOK; 24 GB does not mean all four models fit at once.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 第 1 步：只读检测，不上传任何东西

打开 `https://studio.midicn.com/deploy/`，下载对应系统的检测脚本：

- Windows（PowerShell 5.1+ / 7+）：`deploy-check.ps1`，运行 `powershell -NoProfile -ExecutionPolicy Bypass -File .\deploy-check.ps1`。
- macOS / Linux：`deploy-check.sh`，运行 `bash deploy-check.sh`（可加 `--output ./my-machine-report.json`）。

脚本只读取 GPU/显存、内存、CPU、磁盘、Python、FFmpeg、Git、端口与相关目录，不安装软件、不上传数据。回到部署页选择生成的 JSON（或粘贴文本），页面会在**你的浏览器里本地解析**，给出“档位建议 + 缺口清单”，报告不会上传服务器。

## 第 2 步：按显存分档，不逞强

| 机器 | 建议 | 说明 |
|---|---|---|
| 24 GB+ 独显 | 完整 4 模型池 | 如 RTX 5090 Laptop 24GB；一次加载一个音乐模型，先冒烟 |
| 16 GB 独显 | 先试 ACE Music V1 Flash INT8（6.44 GiB） | 视实际加载情况再试 MiniMax Music 3（11.10 GiB） |
| 8–12 GB 独显 | 优先第三方 API（BYOK） | 或只尝试最小量化模型；不建议以完整模型池为目标 |
| 无独显 | 直接走素材库或 BYOK | 本地部署不是必需路径 |

四模型权重登记合计约 45.75 GiB（18.52 + 11.10 + 6.44 + 9.69），还要预留编码器/VAE、输出和缓存，**磁盘至少留 80–120 GB**。权重大小不等于运行时显存峰值；24 GB 显存也不代表四个模型可以同时常驻。

## 第 3 步：部署环境与最小冒烟

按部署页清单准备：NVIDIA 驱动、Python 3.12+（以 ComfyUI 当前要求为准）、Git、FFmpeg；安装 ComfyUI（官方便携版或 git 克隆 + 虚拟环境），确认 `http://127.0.0.1:8188` 能打开。按模型登记表把权重放到对应目录（`diffusion_models / text_encoders / vae / checkpoints`）；每个主题的 `tutorial/` 保存了 batch-01 用过的 ComfyUI 工作流 JSON，可载入或照节点连接。

**最小冒烟**建议先用 ACE Music V1 Flash INT8 或 ACE-Step 1.5 XL Turbo 跑一条 15 秒提示词，确认能出 WAV、时长与采样率合理，再逐步加载其他模型。要产出 batch-01 规格的 48 kHz 立体声母带，还需要 S3 母带脚本（-16 LUFS、真峰值 ≤ -1 dBTP）。人声主题务必跑本地 ASR 歌词完整度检查（faster-whisper-small，100% 行被唱到）再定稿。最后才考虑图像与视频槽位：Z-Image Turbo 关键帧 + LTX-2.5 i2v + FFmpeg 合成，1280×704 @24 fps。

## 第 4 步：接回在线工作台

在 ComfyUI 生成 WAV/MP3 后，回到 `studio.midicn.com/workbench/` 的配乐槽位选“本地上传”；画面槽位可上传 MP4 或图片。文件只留在浏览器内存里，不上传服务器；**刷新会丢**，请先导出项目 JSON 并保留原文件。

也可以在配乐槽位选“本地引擎”，填端点（例如 `http://127.0.0.1:8188`）并点“测试连接”（依次尝试 `/health`、`/system_stats`、`/v1/models`）。但请注意：本站在线工作台不直接推理；本地 Runner 属于更远期的计划，**当前最稳的本地路径仍是 ComfyUI 生成后上传音频**。

## 本课动作：生成并回填一条本地曲目

1. 在部署页运行检测，保存 JSON 并看到自己的档位建议。
2. 在 24 GB 档或 16 GB 档选一个模型，完成安装并跑出 15 秒 WAV。
3. 用母带脚本处理成 48 kHz、-16 LUFS 左右，听一遍无削波。
4. 在工作台 04 素材的配乐通道选“本地上传”，载入该文件，确认摘要栏配乐来源为本地。
5. 导出项目 JSON，再刷新页面确认草稿恢复后本地文件需要重新上传（这是浏览器安全边界，不是 bug）。

许可与署名见 [许可与使用](../../license-and-use/)；部署遇到问题可对照 [AI 音乐工坊的 S0–S6 流程](../../how-it-works/) 与仓库 issue。

## 接下来

没有本地显卡或想比较第三方服务，进入 [第 05 课：第三方 API](../l05-api-byok/)；已经出歌了，就跳到 [第 06 课：对比与母带](../l06-compare-and-master/)。

:::

::: en

The most common local-deployment mistake is downloading tens of gigabytes of weights before discovering insufficient VRAM, missing dependencies or a wrong model folder. The right order is: **read-only machine check first, choose a model by tier second, install and smoke-test last**. You do not need to become an ops engineer, but do not skip step 1.

```image
{"src":"assets/images/studio-deploy-flow.svg","alt":"Four local deployment steps: read-only check, choose a model by tier, deploy and smoke-test, connect to the online workbench; registered weights total about 45.75 GiB.","alt_en":"Four local deployment steps: read-only check, choose a model by tier, deploy and smoke-test, connect to the online workbench; registered weights total about 45.75 GiB.","caption":"Original diagram: check before deploying, choose by VRAM tier or use BYOK; 24 GB does not mean all four models fit at once.","caption_en":"Original diagram: check before deploying, choose by VRAM tier or use BYOK; 24 GB does not mean all four models fit at once.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Step 1: read-only check, nothing uploaded

Open `https://studio.midicn.com/deploy/` and download the script for your OS:

- Windows (PowerShell 5.1+ / 7+): `deploy-check.ps1`, run `powershell -NoProfile -ExecutionPolicy Bypass -File .\deploy-check.ps1`.
- macOS / Linux: `deploy-check.sh`, run `bash deploy-check.sh` (optional `--output ./my-machine-report.json`).

The script only reads GPU/VRAM, RAM, CPU, disk, Python, FFmpeg, Git, ports and relevant folders; it installs nothing and uploads nothing. Pick the generated JSON (or paste it) back on the deploy page; parsing happens **locally in your browser** and returns a tier recommendation plus a gap list. The report is never uploaded.

## Step 2: choose a tier by VRAM, not optimism

| Machine | Recommendation | Notes |
|---|---|---|
| 24 GB+ discrete GPU | Full four-model pool | e.g. RTX 5090 Laptop 24GB; load one music model at a time, smoke-test first |
| 16 GB discrete GPU | Try ACE Music V1 Flash INT8 (6.44 GiB) first | Try MiniMax Music 3 (11.10 GiB) only if actual loading allows |
| 8–12 GB discrete GPU | Prefer third-party API (BYOK) | Or only the smallest quantised model; do not target the full pool |
| No discrete GPU | Use the library or BYOK | Local deployment is not mandatory |

Registered weights total about 45.75 GiB (18.52 + 11.10 + 6.44 + 9.69), plus encoders/VAEs, outputs and caches: **reserve 80–120 GB of disk**. Weight size is not peak runtime VRAM, and 24 GB does not mean four models fit simultaneously.

## Step 3: environment and a minimal smoke test

Follow the deploy checklist: NVIDIA driver, Python 3.12+ (per current ComfyUI requirements), Git, FFmpeg; install ComfyUI (official portable build or git clone + virtualenv) and confirm `http://127.0.0.1:8188` opens. Place weights in the registered folders (`diffusion_models / text_encoders / vae / checkpoints`); each theme's `tutorial/` holds the ComfyUI workflow JSON used in batch-01 to load or copy.

For the **smoke test**, start with ACE Music V1 Flash INT8 or ACE-Step 1.5 XL Turbo on a 15-second prompt, confirm a WAV appears with sensible length and sample rate, then add other models gradually. Batch-01-grade 48 kHz stereo masters also need the S3 mastering script (-16 LUFS, true peak ≤ -1 dBTP). Vocal themes must pass the local ASR lyric-completeness check (faster-whisper-small, 100% of lines sung) before finalising. Add image and video slots last: Z-Image Turbo keyframes, LTX-2.5 i2v and FFmpeg assembly at 1280×704 @24 fps.

## Step 4: connect back to the online workbench

After ComfyUI produces a WAV/MP3, go to the score slot in `studio.midicn.com/workbench/` and choose “local upload”; the visual slot accepts MP4 or images. Files stay in browser memory and are not uploaded; **a refresh loses them**, so export the project JSON and keep the original files.

You can also choose “local engine” in the score slot, enter an endpoint such as `http://127.0.0.1:8188` and press “test connection” (it tries `/health`, `/system_stats` and `/v1/models`). Note that the online workbench does not run inference itself; a local Runner is a later phase, so **the stable local path today is ComfyUI generation followed by local upload**.

## Lesson action: generate a local track and bring it back

1. Run the check on the deploy page, save the JSON and read your tier recommendation.
2. On the 24 GB or 16 GB tier, install one model and produce a 15-second WAV.
3. Master it to roughly 48 kHz and -16 LUFS, and listen for clipping.
4. In workbench step 04 choose local upload for the score and load the file; confirm the summary bar shows a local score source.
5. Export the project JSON, refresh and confirm that local files must be re-uploaded after restoring the draft — a browser security boundary, not a bug.

For licences and credits see [Licence and use](../../license-and-use/); for pipeline context see [the S0–S6 workflow](../../how-it-works/).

## Next

With no local GPU or to compare providers, continue to [Lesson 05: third-party API](../l05-api-byok/); if you already have a track, jump to [Lesson 06: comparison and mastering](../l06-compare-and-master/).

:::

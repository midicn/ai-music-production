---
id: "studio/learn/l04-local-deploy"
site: "ai"
cat: "M"
title: "AI 音乐入门 04：本地部署——先检测，再装模型"
title_en: "AI Music 101, Lesson 04: local deployment — check first, then install"
summary: "按显存选模型；ComfyUI 跑工作流，再用 Runner 直连回填工作台。"
summary_en: "Run a read-only check, pick a model by VRAM tier, run local workflows in ComfyUI, then generate straight into the workbench via the local Runner."
level: core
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
updated: 2027-01-02
example_mode: "references"
example_basis: "检测脚本、分档、权重目录、Runner 1.0.0 与 ComfyUI 步骤依据 Studio 部署页 studio-deploy.html 与 workbench/src/app.js（2026-12-31）。"
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
content_type: article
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

## 第 4 步：在工作台里直接生成并填入工程

最简单的方式是启动 **MIDICN Studio Runner**（部署页提供下载 `midicn-studio-runner.py`，版本 1.0.0，Python 3.9+，零第三方依赖）：

1. 确认 ComfyUI 已在 `http://127.0.0.1:8188` 启动；
2. 下载 `midicn-studio-runner.py`，在终端运行 `python midicn-studio-runner.py`（Windows 找不到 `python` 时用 `py -3`；加 `--check` 只检查环境，自定义 ComfyUI 端口加 `--comfy http://127.0.0.1:8188`）；
3. 打开 `studio.midicn.com/workbench/`，右侧“本地生成”面板会检测 Runner（默认 `http://127.0.0.1:7790`）；显示“本地引擎在线”与“可以生成（ComfyUI 已连接）”后，选择“配乐生成”或“视频镜头”、模型并填写描述（可点“带入当前工程信息”），再点“生成配乐并填入工程”或“生成视频并填入画面”。

也可以在第 2 步“配乐画面”把配乐切到“本地 AI 生成”、把画面切到“本地 AI 生成视频”，从卡片上的“打开本地生成面板”进入同一个面板。Runner 只监听本机回环地址，只与你的 ComfyUI 通信，不上传文件、不索要 API Key；生成结果保存在你的电脑上（默认 `~/MIDICN-Studio-Output`），完成后自动取回浏览器、填入当前工程并写入“最近生成”，刷新后仍可在“最近生成”里重新填入。配乐支持 ACE-Step 1.5 XL Turbo、MiniMax Music 3、ACE Music V1 Flash INT8、Stable Audio 3 Medium Base；视频使用 Z-Image Turbo 关键帧 + LTX-2.5 22B Distilled NVFP4 图生视频。

暂时不想跑 Runner，也可以回到第 2 步用“上传音频文件 / 上传视频 / 上传图片”手工载入 ComfyUI 的输出。上传与生成的本地素材保存在浏览器 IndexedDB，**刷新后会自动恢复**；它们不会上传服务器，但清除浏览器数据或换浏览器前请保留原文件并导出工程 JSON。

## 本课动作：生成并回填一条本地曲目

1. 在部署页运行检测，保存 JSON 并看到自己的档位建议。
2. 在 24 GB 档或 16 GB 档选一个模型，完成安装并跑出 15 秒 WAV。
3. 用母带脚本处理成 48 kHz、-16 LUFS 左右，听一遍无削波。
4. 在部署页下载并启动 Runner（`python midicn-studio-runner.py`），确认工作台右侧显示“本地引擎在线”。
5. 在工作台第 2 步“配乐画面”确认配乐通道为“本地 AI 生成”，到右侧“本地生成”选配乐模型、填描述并点“生成配乐并填入工程”；也可用“上传音频文件”手工载入该 WAV。确认摘要栏显示配乐名称。
6. 刷新页面，确认草稿与本地素材都自动恢复；再点顶部“保存”或导出项目 JSON。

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

## Step 4: generate straight into the workbench

The simplest route is to start the **MIDICN Studio Runner** (download `midicn-studio-runner.py` from the deploy page; version 1.0.0, Python 3.9+, zero third-party dependencies):

1. Make sure ComfyUI is running at `http://127.0.0.1:8188`.
2. Download `midicn-studio-runner.py` and run `python midicn-studio-runner.py` in a terminal (use `py -3` on Windows if `python` is missing; add `--check` to check the environment only, or `--comfy http://127.0.0.1:8188` for a custom port).
3. Open `studio.midicn.com/workbench/`; the “Local generate” panel on the right detects the Runner (default `http://127.0.0.1:7790`). Once it shows “Local engine online” and “Ready (ComfyUI connected)”, choose Music or Video, pick a model and fill the prompt (or click “Use current project”), then click “Generate score → project” or “Generate video → visual”.

You can also choose “Local AI generate” for the score and “Local AI generate video” for the visual in step 2 “Score & visual”, then use “Open Local generate” on either card to reach the same panel. The Runner binds loopback only, talks only to your ComfyUI, uploads nothing and asks for no API key; outputs stay on your computer (default `~/MIDICN-Studio-Output`), are fetched back into the browser, fill the current project and appear under “Recent generations” — you can re-apply them there after a refresh. Music runs ACE-Step 1.5 XL Turbo, MiniMax Music 3, ACE Music V1 Flash INT8 and Stable Audio 3 Medium Base; video runs Z-Image Turbo keyframes plus LTX-2.5 22B Distilled NVFP4 image-to-video.

If you would rather not run the Runner yet, go back to step 2 and load ComfyUI's output manually with “Upload audio”, “Upload video” or “Upload image”. Uploaded and generated local media live in browser IndexedDB and **are restored automatically after refresh**; nothing is uploaded, but keep the originals and export the project JSON before clearing browser data or switching browsers.

## Lesson action: generate a local track and bring it back

1. Run the check on the deploy page, save the JSON and read your tier recommendation.
2. On the 24 GB or 16 GB tier, install one model and produce a 15-second WAV.
3. Master it to roughly 48 kHz and -16 LUFS, and listen for clipping.
4. Download and start the Runner from the deploy page (`python midicn-studio-runner.py`); confirm the workbench shows “Local engine online” on the right.
5. In workbench step 2 “Score & visual” confirm the score channel is “Local AI generate”, open “Local generate”, pick the music model, write the prompt and click “Generate score → project”; or load the WAV manually with “Upload audio”. Confirm the summary bar shows the score name.
6. Refresh and confirm the draft and local media restore automatically; then click “Save” in the top bar or export the project JSON.

For licences and credits see [Licence and use](../../license-and-use/); for pipeline context see [the S0–S6 workflow](../../how-it-works/).

## Next

With no local GPU or to compare providers, continue to [Lesson 05: third-party API](../l05-api-byok/); if you already have a track, jump to [Lesson 06: comparison and mastering](../l06-compare-and-master/).
:::

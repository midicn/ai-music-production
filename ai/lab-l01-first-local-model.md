---
id: "lab-l01-first-local-model"
site: "ai"
cat: "COURSE"
title: "第 1 课 · 环境搭建：跑通第一个本地音乐模型"
title_en: "Lesson 1 · Environment Setup: Run Your First Local Music Model"
summary: "从检查显卡到第一段可复现音频：隔离环境、轻量模型、日志与验收。"
summary_en: "From GPU check to a first reproducible clip: isolated environment, a lightweight model, logs and acceptance."
level: "page"
tags: ["课程", "本地部署", "环境搭建", "首个模型", "验收"]
tags_en: ["course", "local deployment", "environment setup", "first model", "self-check"]
alias: ["AI 音乐实验室第 1 课", "本地模型跑通", "lab l01"]
order: 102
links: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://huggingface.co/stabilityai/stable-audio-open-1.0
  - https://github.com/facebookresearch/demucs
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

这一课的目标不是做出好听的音乐，而是**验证整条本地链路是通的**：你的显卡和驱动能被调用、模型权重能合法下载、程序能读取提示词、音频能保存到磁盘、你能复现同一次运行。只要走通一次，后面换模型、做对比、做完整作品才有可靠地基。

> 说明：本地模型项目更新很快，具体安装命令和参数请以你选定项目的官方 README / 模型卡为准。本课给出通用的环境骨架、记录方法和验收标准；实测得到的机型、版本、显存与耗时，会按课程批次回填到本页。

## 这节课你将学到

- 用最短步骤确认显卡、驱动、Python、Git 和 FFmpeg 是否就绪；
- 建立一个与系统隔离的项目环境，避免包版本冲突；
- 从三类常见本地音乐模型里选出一个「最容易跑通」的起点；
- 完成一次短片段生成，并保存输入、参数、输出和听感记录；
- 遇到报错时按顺序排查，不盲装依赖、不混用环境。

## 第一步：确认系统与工具链

打开终端（Windows 用 PowerShell，macOS 用「终端」），依次执行并记录结果：

```
# NVIDIA 显卡：查看显卡型号、显存和驱动
nvidia-smi

# 通用：检查版本
python --version
git --version
ffmpeg -version
```

- **Windows + NVIDIA**：确认 `nvidia-smi` 能输出显卡和显存；如果命令不存在，先安装或更新 NVIDIA 驱动；
- **macOS / Apple Silicon**：确认系统版本与统一内存大小；部分模型支持 Metal，部分只支持 CPU，先看模型 README；
- **Linux + NVIDIA**：确认驱动可用，再根据模型要求决定安装 CUDA 版本，不要盲目安装多个 CUDA；
- **只有 CPU**：可以继续，但要选择官方明确支持 CPU 的轻量模型，并把生成长度设短。

把结果写进 `lab01-first-model/ENVIRONMENT.md`，格式示例：

```
date: 2026-12-17
os: Windows 11 / macOS 15 / Ubuntu 24.04
gpu: NVIDIA RTX 4060 8GB / Apple M2 16GB unified / CPU only
driver: 版本号
python: 3.10 / 3.11（按模型 README）
git: 版本号
ffmpeg: 版本号
free_disk: 剩余空间
```

## 第二步：建立隔离的 Python 环境

下面以 `venv` 为例。**不要直接往系统 Python 里装模型依赖**；如果模型 README 推荐 uv 或 conda，就按 README 来，并保持同一个项目只用一个环境。

```
# 1. 进入项目目录
cd ~/midicn-ai-lab/lab01-first-model

# 2. 创建虚拟环境（Python 版本按模型 README 选择）
python -m venv .venv

# 3. 激活环境
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate

# 4. 升级安装工具
python -m pip install --upgrade pip

# 5. 记录 Python 版本
python --version > ENVIRONMENT.md
```

激活后，终端提示符前通常会出现 `(.venv)`。以后每次运行模型前都要先激活同一个环境；如果激活失败，先不要安装下一堆包，先确认 PowerShell 执行策略或路径。

## 第三步：选第一个模型，只追求「最小可跑」

第一次不要同时装三四个模型，也不要上来就跑十分钟长曲。选**一个**满足以下条件的模型：

- 官方仓库有清楚的最小示例（README 可直接照做）；
- 模型权重可以公开下载，模型卡写明了许可证；
- 支持你当前的显卡/内存档位，或者明确支持 CPU；
- 能输出 WAV/其他可保存的音频文件。

按任务类型，本地模型大致分为三类，先了解它们的产出差别：

| 类型 | 代表方向 | 产出 | 第一次试跑建议 |
|---|---|---|---|
| 文生音乐 / 文本生成音频 | MusicGen、Stable Audio Open 等 | 一段完整混合音频 | 选较轻的 checkpoint，先跑 10–20 秒 |
| 歌曲 / 人声生成 | ACE-Step、YuE、DiffRhythm 等方向 | 歌曲、人声或伴奏 | 对显存和依赖要求通常更高，放到第 2 课后再试 |
| 分轨 / 修复 / 后处理 | Demucs 等 | 分离后的分轨或修复音频 | 可作为第 7 课的起点，不适合作为第一个模型 |

本课推荐从「文生音乐 / 文本生成音频」里选一个**最小 checkpoint**，因为输入输出最简单：一段文本进，一段音频出。无论选哪个项目，都先做同一件事：

1. 打开官方仓库和模型卡，确认许可证和下载地址；
2. 把模型名、版本/commit、许可证、查阅日期写进 `LICENSE-NOTES.md`；
3. 只按官方 README 的安装步骤操作，不复制不明来源博客的整段命令；
4. 安装完成后先跑官方最小示例，不要改参数。

## 第四步：最小运行与记录

把目标写成一个可验证的小任务，例如：

```
目标：生成一段 15 秒左右、90 BPM、带鼓和贝斯的暖色 lo-fi 循环
输入：英文或模型支持语言的短提示词
输出：output.wav
记录：模型版本、显存占用、耗时、种子、听感备注
```

运行官方最小示例，把输出保存到 `20-runs/` 下带日期和模型的目录里。每次运行至少保留：

| 文件 | 内容 |
|---|---|
| `prompt.txt` | 原始输入文本；有参考音频时记录文件名与来源 |
| `config.json` | 模型名、版本/commit、时长、采样率、种子、步数等关键参数 |
| `output.wav`（或原始格式） | 模型原始输出，不覆盖，不只在聊天软件里留一份 |
| `listening.md` | 听感与问题：结构、音色、噪声、人声、是否值得继续 |
| `ENVIRONMENT.md` | 本次运行的显卡/内存/驱动/Python/依赖版本 |

一个最小 `config.json` 示例：

```
{
  "model": "模型名",
  "model_version": "版本或 commit",
  "licence_checked_on": "2026-12-17",
  "prompt_file": "prompt.txt",
  "duration_seconds": 15,
  "sample_rate": "以模型输出为准",
  "seed": 42,
  "device": "cuda / mps / cpu",
  "vram_peak_gb": "按实际观察填写",
  "elapsed_seconds": "按实际观察填写",
  "output": "output.wav"
}
```

> 不要编造显存和耗时。没有可靠读数就写「未测」，下一次再补；课程后续会教你统一测量方法。

## 第五步：常见报错按顺序排查

| 现象 | 优先检查 | 处理顺序 |
|---|---|---|
| `CUDA out of memory` | 显存是否低于模型要求 | 缩短时长 → 换更小 checkpoint → 降低精度/量化 → 关闭其他占显存程序 |
| `torch` 找不到 GPU / CUDA 版本不匹配 | 驱动、PyTorch 构建与 CUDA 要求 | 按模型 README 的版本组合重装；不要同时保留多套冲突版本 |
| 依赖安装失败 | Python 版本、系统编译工具、网络 | 先确认 README 指定 Python 版本；新建干净 venv 重来 |
| 模型下载中断 | 磁盘空间与网络 | 检查剩余空间；用官方提供的下载方式，记录权重版本 |
| 音频无法导出 | FFmpeg 是否可用 | 先运行 `ffmpeg -version`，再检查模型保存路径 |
| 跑起来但没声音/音频异常 | 采样率、时长、输出格式 | 用播放器/音频信息工具检查文件；先确认不是空文件 |
| 许可证看不懂或不确定 | 模型卡、仓库 LICENSE、输出条款 | 停止商业使用，记录问题；只做本地学习验证 |

## 本课验收

全部打勾才算跑通：

- [ ] `nvidia-smi` 或对应系统检查命令能确认硬件信息，并已写入 `ENVIRONMENT.md`；
- [ ] 我为本项目创建并激活了独立 Python 环境，没有混用系统环境；
- [ ] 我确认了第一个模型的许可证、版本/commit 和查阅日期，并写入 `LICENSE-NOTES.md`；
- [ ] 我按官方 README 跑通了最小示例，得到可播放的音频文件；
- [ ] `20-runs/` 中保留了 `prompt.txt`、`config.json`、原始输出和 `listening.md`；
- [ ] 我能复述本次运行使用的模型、参数、设备和一个已知问题；
- [ ] 没有使用来源不明的参考音频、歌词、声音或截图。

如果验收通过，你已经有了一台能跑本地模型的机器和一套可复现的项目档案。下一课我们将处理**模型安装、权重管理、量化与显存/速度取舍**：同一台机器上，怎样在多个模型之间切换而不互相破坏，以及怎样判断一次「变快」是否值得牺牲音质。

返回[栏目目录](../lab-index/)；还没建立项目档案的话，先看[第 0 课](../lab-l00-start-here/)。

## 八度对照与输出链路

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "interval", "a": "C4", "b": "C5", "label": "C4–C5 纯八度", "label_en": "C4–C5 octave", "hint": "浏览器合成示意；用八度确认采样率和监听链路没有移调或错误路由。", "hint_en": "Browser-synthesised illustration; use an octave to check that sample rate and routing do not transpose the signal.", "hint2": "先分开听两个音，再听合在一起的关系。"}
```

:::

::: en

The goal of this lesson is not to make a great-sounding track yet. It is to **verify that the local chain works end to end**: your GPU and driver can be used, model weights can be downloaded lawfully, the program reads a prompt, audio is saved to disk, and you can reproduce the run. Once the chain works, changing models, comparing them and finishing a project become reliable.

> Note: local model projects change quickly. Follow the official README and model card of the project you choose for exact install commands and settings. This lesson provides the general environment skeleton, recording method and acceptance criteria; tested machine specs, versions, VRAM and timings will be backfilled into this page as course batches are verified.

## What you will learn

- Check the GPU, driver, Python, Git and FFmpeg with the shortest path;
- Create a project environment isolated from the system Python;
- Choose a "simplest to run" starting point among three common local music model types;
- Generate one short clip and save the input, settings, output and listening notes;
- Troubleshoot in order instead of installing packages blindly or mixing environments.

## Step 1: Confirm system and toolchain

Open a terminal (PowerShell on Windows, Terminal on macOS) and run:

```
# NVIDIA GPU: model, VRAM and driver
nvidia-smi

# General versions
python --version
git --version
ffmpeg -version
```

- **Windows + NVIDIA**: `nvidia-smi` should show the GPU and VRAM; if missing, install or update the NVIDIA driver first;
- **macOS / Apple Silicon**: check the OS version and unified memory; some models support Metal, some only CPU — read the model README first;
- **Linux + NVIDIA**: confirm the driver works, then install only the CUDA version required by the model; do not keep multiple conflicting CUDA versions;
- **CPU only**: continue, but choose a lightweight model that officially supports CPU and keep clips short.

Write the results into `lab01-first-model/ENVIRONMENT.md`, for example:

```
date: 2026-12-17
os: Windows 11 / macOS 15 / Ubuntu 24.04
gpu: NVIDIA RTX 4060 8GB / Apple M2 16GB unified / CPU only
driver: version
python: 3.10 / 3.11 (follow the model README)
git: version
ffmpeg: version
free_disk: free space
```

## Step 2: Create an isolated Python environment

Use `venv` as an example. **Never install model dependencies into system Python.** If the model README recommends uv or conda, follow it, and keep one environment per project.

```
# 1. Go to the project folder
cd ~/midicn-ai-lab/lab01-first-model

# 2. Create a virtual environment (Python version per model README)
python -m venv .venv

# 3. Activate it
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate

# 4. Upgrade the installer
python -m pip install --upgrade pip

# 5. Record the Python version
python --version > ENVIRONMENT.md
```

After activation, the prompt usually starts with `(.venv)`. Activate the same environment before every run. If activation fails, fix PowerShell execution policy or PATH first instead of installing more packages.

## Step 3: Choose one first model — aim for "minimal runnable"

Do not install three or four models at once, and do not start with a ten-minute piece. Choose **one** model that:

- Has a clear minimal example in its official repository;
- Has publicly downloadable weights and a model card that states the licence;
- Fits your GPU/RAM tier or explicitly supports CPU;
- Saves an audio file such as WAV.

Local music models fall into three broad task families:

| Type | Example directions | Output | First-run advice |
|---|---|---|---|
| Text-to-music / text-to-audio | MusicGen, Stable Audio Open, etc. | A complete mixed clip | Pick a lighter checkpoint and 10–20 seconds first |
| Song / vocal generation | ACE-Step, YuE, DiffRhythm directions | Songs, vocals or accompaniment | Usually heavier; leave for a later lesson after Lesson 2 |
| Stems / restoration / post-processing | Demucs, etc. | Isolated stems or restored audio | A good Lesson 7 starting point, not the first model |

For this lesson, start with a **small checkpoint in the text-to-audio family**: one text prompt in, one audio file out. Whichever project you pick, do the same four things:

1. Read the official repository and model card; confirm the licence and download source;
2. Record model name, version/commit, licence and date checked in `LICENSE-NOTES.md`;
3. Follow the official README only — do not paste unknown blog commands;
4. Run the official minimal example before changing any settings.

## Step 4: Minimal run and records

Write a small verifiable task, for example:

```
Goal: a warm lo-fi loop around 15 seconds, 90 BPM, with drums and bass
Input: a short prompt in a language the model supports
Output: output.wav
Record: model version, VRAM use, elapsed time, seed, listening notes
```

Run the official minimal example and save the output under `20-runs/` in a folder named with date and model. Keep at least:

| File | Content |
|---|---|
| `prompt.txt` | Original input text; for reference audio, record filename and source |
| `config.json` | Model name, version/commit, duration, sample rate, seed, steps and other key settings |
| `output.wav` (or native format) | Raw model output, never overwritten or left only in a chat app |
| `listening.md` | Listening notes: structure, timbre, noise, vocals, whether it is worth continuing |
| `ENVIRONMENT.md` | GPU/RAM/driver/Python/dependency versions for this run |

Minimal `config.json` example:

```
{
  "model": "model name",
  "model_version": "version or commit",
  "licence_checked_on": "2026-12-17",
  "prompt_file": "prompt.txt",
  "duration_seconds": 15,
  "sample_rate": "use model output",
  "seed": 42,
  "device": "cuda / mps / cpu",
  "vram_peak_gb": "fill from actual observation",
  "elapsed_seconds": "fill from actual observation",
  "output": "output.wav"
}
```

> Do not invent VRAM or timing numbers. If you have no reliable reading, write "not measured" and fill it in next time; later lessons cover a consistent measurement method.

## Step 5: Troubleshoot in order

| Symptom | Check first | Order of action |
|---|---|---|
| `CUDA out of memory` | Is VRAM below model requirement? | Shorten clip → smaller checkpoint → lower precision/quantisation → close other GPU apps |
| `torch` cannot see GPU / CUDA mismatch | Driver, PyTorch build and CUDA requirement | Reinstall the version combination in the model README; do not keep conflicting versions |
| Dependency install fails | Python version, build tools, network | Confirm README Python version; recreate a clean venv |
| Model download interrupted | Disk space and network | Check free space; use official download method and record weight version |
| Audio export fails | FFmpeg availability | Run `ffmpeg -version`, then check output path |
| Runs but silent or broken audio | Sample rate, duration, output format | Inspect the file with a player/audio tool; confirm it is not empty |
| Licence unclear | Model card, repository LICENSE, output terms | Stop commercial use, record the question; keep to local learning |

## Self-check

All boxes must be ticked:

- [ ] My system check command confirms hardware details and they are recorded in `ENVIRONMENT.md`;
- [ ] I created and activated an isolated Python environment for this project;
- [ ] I confirmed the first model's licence, version/commit and date checked, and wrote them into `LICENSE-NOTES.md`;
- [ ] I ran the official minimal example and obtained a playable audio file;
- [ ] `20-runs/` keeps `prompt.txt`, `config.json`, the raw output and `listening.md`;
- [ ] I can state the model, settings, device and one known issue from this run;
- [ ] I did not use reference audio, lyrics, voices or screenshots of unknown origin.

Once this passes, you have a machine that can run local models and a reproducible project archive. Next, we cover **model installation, weight management, quantisation and VRAM/speed trade-offs**: how to switch models on one machine without breaking each other, and how to judge whether a speed gain is worth the quality cost.

Back to [the catalogue](../lab-index/); if you have not set up the project archive, start with [Lesson 0](../lab-l00-start-here/).

## Octave check and output path

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "interval", "a": "C4", "b": "C5", "label": "C4–C5 纯八度", "label_en": "C4–C5 octave", "hint": "浏览器合成示意；用八度确认采样率和监听链路没有移调或错误路由。", "hint_en": "Browser-synthesised illustration; use an octave to check that sample rate and routing do not transpose the signal.", "hint2": "先分开听两个音，再听合在一起的关系。"}
```

:::

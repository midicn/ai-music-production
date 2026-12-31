---
id: "lab-l00-start-here"
site: "ai"
cat: "COURSE"
title: "第 0 课 · 开始之前：硬件、目录与授权底线"
title_en: "Lesson 0 · Before You Start: Hardware, Folders and Licence Bottom Lines"
summary: "动手前先建立可复现的项目档案：判断显存档位、准备环境、定好文件目录和授权底线。"
summary_en: "Build a reproducible project archive before touching a model: check VRAM tiers, prepare the environment and set folder and licence rules."
level: "page"
tags: ["课程", "本地部署", "硬件", "目录", "授权"]
tags_en: ["course", "local deployment", "hardware", "folders", "licensing"]
alias: ["AI 音乐实验室第 0 课", "本地 AI 音乐准备", "lab l00"]
order: 101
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

欢迎来到 AI 音乐实验室。第 0 课不安装模型，也不急着生成音乐；我们先做三件会让后面每一课都省事的事：**认清自己的硬件、建立统一的文件目录、写清楚授权底线**。很多本地部署失败，不是模型不行，而是环境混在一起、文件找不到、或者做到一半才发现许可不允许商用。

## 这节课你将学到

- 判断自己的显卡、显存、内存和磁盘能支持哪一档本地实验；
- 准备一套隔离的软件环境和统一的工程目录；
- 用一张授权记录表，在下载模型之前先确认能不能用、能不能商用；
- 建立第一份可复查的项目档案，为第 1 课跑通模型做准备。

## 一、先认清硬件：显存决定上限，内存和磁盘决定体验

本地跑音乐模型，最常被问到的是「我的电脑能不能跑」。答案不能只看显卡型号，而要同时看四项：

| 项目 | 它影响什么 | 怎么检查 |
|---|---|---|
| 显存 VRAM | 能否装载模型、能生成多长的片段、能否并行跑多个任务 | NVIDIA 运行 `nvidia-smi`；Apple Silicon 看「系统设置 → 通用 → 关于本机」 |
| 系统内存 RAM | 模型加载、音频缓存、浏览器和 DAW 同时运行的余量 | 任务管理器 / 活动监视器 |
| 可用磁盘 | 模型权重、缓存、候选音频和工程文件往往比想象中大 | 预留至少 30 GB 起步，主力创作建议 100 GB 以上 |
| CPU / 系统 | 安装依赖、音频编码、分轨导出速度 | 看系统信息即可，不必追求最高型号 |

规划参考：

- **6–8 GB 显存**：适合短片段、轻量模型、低步数试验；不要一开始就下载最大的权重；
- **12–16 GB 显存**：可以较从容地试跑多个模型、做歌曲小样和基础分轨；建议 32 GB 内存；
- **24 GB 以上显存**：适合长曲、多模型并行、更多候选和本地缓存；建议 64 GB 内存；
- **Apple Silicon**：看统一内存，16 GB 起可尝试适配 Metal 的轻量模型；
- **只有 CPU**：部分轻量模型能跑，但速度慢，建议先用来学习命令和流程，不要大量试听。

> 注意：不同模型对显存的要求差别很大，量化、精度、生成长度和采样步数都会改变占用。以上只是选型起点，具体以模型卡和官方 README 为准。

## 二、软件环境：隔离，而不是把一切都装进系统 Python

本地模型最怕「装完一个项目，另一个项目跑不起来」。从第 1 课开始，我们统一使用**项目独立环境**：

- 每个项目一个文件夹；
- 每个项目使用独立的 Python 虚拟环境（venv、uv 或 conda 任选其一，但不要混用）；
- 需要系统级工具时，单独记录安装版本：Git、FFmpeg、显卡驱动、CUDA/Metal 运行时；
- 第一次跑通后，把版本号写进项目的 `ENVIRONMENT.md`，不要只靠记忆。

你不需要现在安装任何东西，只要记住这条规则：**环境跟着项目走，项目跟着目录走，目录跟着记录走。**

## 三、统一目录：让每一版音频都知道自己从哪里来

建议每个课程项目使用下面这套目录。命名不追求花哨，关键是每次生成都能追溯：

```
midicn-ai-lab/
  lab01-first-model/
    00-brief/          需求、参考、限制条件
    10-models/         模型信息与许可证记录（不提交大权重）
    20-runs/           每次生成的输入、参数、日志与输出
      20261217-01-musicgen-small_seed42/
        prompt.txt
        config.json
        output.wav
        listening.md
    30-edit/           DAW 工程、分轨、MIDI、后期版本
    40-deliver/        交付音频、文档、封面、授权说明
    ENVIRONMENT.md     系统、驱动、Python、包版本
    LICENSE-NOTES.md   模型/素材/参考音频的许可与日期
    README.md          项目目标与当前状态
```

`20-runs` 里的每一次生成都要保留四样东西：**输入文本或参考文件、关键参数、原始输出、听感记录**。没有这四样，后面很难判断是提示变了、模型变了，还是只是随机种子变了。

## 四、授权底线：下载权重之前先问五个问题

这不是法律意见，而是帮助你不在项目中途踩坑的最低检查表。每拿到一个模型或素材，都写进 `LICENSE-NOTES.md`：

1. **模型权重是什么许可？** 允许个人使用、研究使用还是商业使用？有没有附加限制？
2. **仓库代码和模型权重是不是同一许可？** 代码开源不等于权重可以随意商用，两者要分开看。
3. **训练数据有没有额外说明？** 模型卡是否提示训练来源、风格或声音相关的限制？
4. **输出内容有没有署名、披露或使用范围要求？** 平台条款和模型许可可能同时适用，要同时满足。
5. **参考音频、歌词、声音和截图有没有授权？** 你输入的素材本身如果不合法，模型输出也不能让你免责。

记录时至少写下：**模型名、版本或 commit、来源链接、许可名称、查阅日期、计划用途、待确认问题**。许可条款会更新，所以「查阅日期」很重要。

## 五、第一份练习：先不生成音乐，建好项目档案

在开始第 1 课之前，完成这份最小作业：

1. 建好 `midicn-ai-lab/` 和 `lab01-first-model/` 目录；
2. 在 `LICENSE-NOTES.md` 里写下你打算先试的第一个模型，并填完上面五个问题中能查到的部分；
3. 在 `README.md` 写下你的目标：例如「用本地模型生成一段 15 秒、90 BPM 的鼓组与贝斯循环，并保存提示、参数、显存占用和听感记录」；
4. 运行一次系统检查命令，把显卡、内存和可用磁盘写入 `ENVIRONMENT.md`。

## 本课验收

- [ ] 我知道自己的显存、内存和可用磁盘，并选好了起步档位；
- [ ] 我建立了独立的项目目录，知道每次生成要保存哪四类文件；
- [ ] 我查阅了第一个候选模型的许可证，并记录了来源、版本和查阅日期；
- [ ] 我写下了一条可验证、不过度宏大的第一课目标；
- [ ] 我没有使用来源不明的参考音频、歌词或声音素材。

完成后进入[第 1 课 · 环境搭建：跑通第一个本地音乐模型](../lab-l01-first-local-model/)。返回[栏目目录](../lab-index/)。

## 开工前的节拍器检查

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q q q", "bpm": 80, "label": "开工节拍器", "label_en": "Starting metronome", "hint": "浏览器合成示意；先确认拍号、速度和静音保护，再进入本地环境与目录准备。", "hint_en": "Browser-synthesised illustration; confirm metre, tempo and silence safety before environment setup."}
```

:::

::: en

Welcome to AI Music Lab. Lesson 0 does not install a model or generate music yet. We first do three things that make every later lesson easier: **understand your hardware, set up one consistent folder structure, and write down licence bottom lines**. Many local deployments fail not because the model is bad, but because environments collide, files disappear, or a commercial restriction surfaces halfway through the project.

## What you will learn

- Judge which tier of local experiments your GPU, VRAM, RAM and disk can support;
- Prepare an isolated software environment and a consistent project folder;
- Use a licence record to check whether a model can be used or used commercially before downloading it;
- Create a first reproducible archive ready for running your first model in Lesson 1.

## 1. Know your hardware: VRAM sets the ceiling, RAM and disk set the experience

When people ask "can my computer run it?", the answer is not just the GPU model. Check four things:

| Item | What it affects | How to check |
|---|---|---|
| VRAM | Whether a model fits, how long a clip can be, whether tasks can run in parallel | NVIDIA: run `nvidia-smi`; Apple Silicon: System Settings → General → About |
| System RAM | Model loading, audio buffers, headroom for browser and DAW | Task Manager / Activity Monitor |
| Free disk | Model weights, caches, candidate audio and project files grow quickly | Start with 30 GB free; 100 GB+ for main creative work |
| CPU / OS | Dependency installation, audio encoding and export speed | Check system information; no need for the top model |

Planning reference:

- **6–8 GB VRAM**: short clips, lightweight models and low-step experiments; do not start by downloading the largest weights;
- **12–16 GB VRAM**: comfortable trials of several models, song demos and basic stems; 32 GB RAM recommended;
- **24 GB+ VRAM**: longer pieces, parallel model trials, more candidates and local caches; 64 GB RAM recommended;
- **Apple Silicon**: unified memory matters; 16 GB or more for Metal-compatible lightweight models;
- **CPU only**: some lightweight models run, but slowly; learn commands and workflow first rather than bulk listening tests.

> Note: VRAM requirements vary widely by model, quantisation, precision, length and sampling steps. Treat these tiers as a starting point; the model card and official README are authoritative.

## 2. Software environment: isolate instead of polluting system Python

The biggest local-model risk is "one project installs fine and breaks another". From Lesson 1 onward, use **one isolated environment per project**:

- One folder per project;
- One Python virtual environment per project (venv, uv or conda — pick one, do not mix);
- Record system-level tools separately: Git, FFmpeg, GPU driver, CUDA/Metal runtime versions;
- After the first successful run, write the versions into `ENVIRONMENT.md`; do not rely on memory.

You do not need to install anything yet. Just remember: **the environment follows the project, the project follows the folder, the folder follows the record.**

## 3. One folder layout: every audio version must know where it came from

Use this layout for each course project. Fancy names are not the point; traceability is:

```
midicn-ai-lab/
  lab01-first-model/
    00-brief/          brief, references and constraints
    10-models/         model notes and licence records (no large weights in git)
    20-runs/           prompt, settings, logs and outputs for each run
      20261217-01-musicgen-small_seed42/
        prompt.txt
        config.json
        output.wav
        listening.md
    30-edit/           DAW project, stems, MIDI, post-production versions
    40-deliver/        delivery audio, documents, artwork, licence notes
    ENVIRONMENT.md     OS, driver, Python and package versions
    LICENSE-NOTES.md   licences and dates for models, assets and references
    README.md          project goal and current status
```

Every run in `20-runs` keeps four things: **input text or reference file, key settings, raw output and listening notes**. Without these four, you cannot tell whether a later change came from the prompt, the model or the random seed.

## 4. Licence bottom lines: ask five questions before downloading weights

This is not legal advice; it is the minimum checklist to avoid surprises halfway through a project. For every model or asset, write into `LICENSE-NOTES.md`:

1. **What licence covers the model weights?** Personal, research or commercial use? Any extra restrictions?
2. **Do the code and the weights share a licence?** Open-source code does not automatically mean commercially usable weights; check both.
3. **Are there notes about training data?** Does the model card mention data sources, styles or voice-related restrictions?
4. **Are there attribution, disclosure or scope requirements for outputs?** Platform terms and model licences may both apply; satisfy both.
5. **Are reference audio, lyrics, voices and screenshots authorised?** If your input is unlawful, the model output does not make you safe.

Record at least: **model name, version or commit, source link, licence name, date checked, intended use, open questions**. Licences change, so the "date checked" matters.

## 5. First exercise: build the project archive before generating anything

Before Lesson 1, complete this minimal assignment:

1. Create `midicn-ai-lab/` and `lab01-first-model/`;
2. In `LICENSE-NOTES.md`, write down the first model you plan to try and fill in everything you can verify from the five questions above;
3. In `README.md`, state one verifiable, modest goal — for example: "generate a 15-second 90 BPM drum-and-bass loop locally, saving prompt, settings, VRAM usage and listening notes";
4. Run the system check once and write GPU, RAM and free disk into `ENVIRONMENT.md`.

## Self-check

- [ ] I know my VRAM, RAM and free disk, and have chosen a starting tier;
- [ ] I created an isolated project folder and know the four files every run must keep;
- [ ] I checked the licence of my first candidate model and recorded source, version and date;
- [ ] I wrote one verifiable, modest Lesson 1 goal;
- [ ] I am not using reference audio, lyrics or voice assets of unknown origin.

When you are done, continue to [Lesson 1 · Environment Setup: Run Your First Local Music Model](../lab-l01-first-local-model/). Back to [the catalogue](../lab-index/).

## Metronome check before starting

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q q q", "bpm": 80, "label": "开工节拍器", "label_en": "Starting metronome", "hint": "浏览器合成示意；先确认拍号、速度和静音保护，再进入本地环境与目录准备。", "hint_en": "Browser-synthesised illustration; confirm metre, tempo and silence safety before environment setup."}
```

:::

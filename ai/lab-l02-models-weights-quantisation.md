---
id: "lab-l02-models-weights-quantisation"
site: "ai"
cat: "COURSE"
title: "第 2 课 · 模型安装、权重管理、量化与显存/速度取舍"
title_en: "Lesson 2 · Model Installation, Weights, Quantisation and VRAM/Speed Trade-offs"
summary: "把多个模型装进同一台电脑：记录权重来源、固定版本，比较精度与量化代价。"
summary_en: "Install several models on one machine: track weight provenance, pin versions, compare precision and quantisation cost."
level: "page"
tags: ["课程", "模型安装", "权重管理", "量化", "显存"]
tags_en: ["course", "model install", "weights", "quantisation", "VRAM"]
alias: ["AI 音乐实验室第 2 课", "权重管理", "量化取舍", "lab l02"]
order: 103
links: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://huggingface.co/stabilityai/stable-audio-open-1.0
  - https://huggingface.co/docs/huggingface_hub/guides/cli
  - https://ffmpeg.org/
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

第 1 课验证了「一个模型能跑」。从这一课开始，你会在同一台电脑上放进第二个、第三个模型，还要决定用全精度还是量化版本。真正的难点不是下载，而是**知道每个权重是什么、能不能商用、占多少资源、变快以后损失了什么**。

## 学习目标

- 分清仓库代码、模型权重、缓存、依赖环境四件事，避免「装了 A 弄坏 B」；
- 用固定版本和校验信息管理权重，能复现某一次生成；
- 理解 FP16/BF16、8-bit、4-bit 等精度与量化的大致代价；
- 用同一协议测出峰值显存、耗时、实时倍率与听感变化；
- 在显存不够、速度太慢、音质下降三种情况之间做出有记录的选择。

## 前置条件

- 完成第 0、1 课，已有独立的项目目录和至少一个能运行的模型；
- 知道自己的显存与可用磁盘（第 0 课的 `ENVIRONMENT.md`）；
- 至少有 20–40 GB 空闲磁盘用于缓存和对比实验；只保留一个模型时可更低。

## 一、先把四层东西分开

| 层 | 是什么 | 变了会影响什么 | 怎么记录 |
|---|---|---|---|
| 仓库代码 | GitHub 上的推理脚本、库、界面 | 接口、依赖、默认参数 | 仓库地址 + commit hash |
| 模型权重 | `.safetensors`、`.ckpt`、`.bin` 等大文件 | 声音能力、许可、显存 | 模型 ID + revision + 文件名 + 来源 |
| 运行时依赖 | Python、PyTorch、CUDA/Metal、音频解码库 | 能否启动、速度、算子支持 | 版本号与环境文件 |
| 缓存与输出 | 下载缓存、生成音频、日志 | 磁盘与可追溯性 | 路径规则与清单 |

**代码开源不等于权重复制许可相同。** 例如 AudioCraft 的代码是 MIT，但 MusicGen 的多个官方权重标注 CC BY-NC 4.0；Stable Audio Open 1.0 的权重使用带条件的 Stability AI Community License。每次下载前先看模型卡，不要把「代码许可」当成「权重许可」。

## 二、权重管理：固定版本，保留来源

### 1. 文件格式优先级

- **Safetensors（`.safetensors`）**：目前多数新模型的首选格式，只保存张量，不执行任意代码，加载也更明确；优先选官方提供的 safetensors。
- **`.bin` / `.ckpt` / `.pt`**：常见于旧项目；部分格式依赖 pickle，加载来源不明的文件有安全风险。只从官方仓库或可信镜像获取，并核对文件哈希。
- **分片权重与索引文件**：大模型常拆成多个 `model-00001-of-...` 文件及一个索引 JSON；缺一片都可能加载失败，下载后检查目录是否完整。
- **适配器（LoRA 等）**：不是完整模型，必须记录它依赖的底座模型和版本；底座换了，适配器可能失效。

### 2. 下载命令模板

具体命令以工具官方文档和模型卡为准。Hugging Face 官方 CLI 当前版本使用 `hf download`，旧版本可能是 `huggingface-cli download`；受门控（gated）的模型需要先在网页同意许可并登录，按官方 README 操作。

```
# 先固定 revision，不要长期依赖会移动的 main
hf download <组织>/<模型名> --revision <commit或tag> --local-dir 10-models/<模型名>

# 记录来源与版本
git rev-parse HEAD          # 如果你克隆的是代码仓库
sha256sum 10-models/<文件>  # Windows 可用 Get-FileHash -Algorithm SHA256
```

不要手动改名缓存目录里的哈希文件夹，也不要为了省空间随手删除看不明白的分片；用 `--local-dir` 明确指向项目目录，或设置统一的 `HF_HOME` 缓存位置并记录。

### 3. 给每个模型建一张「模型卡」

在 `10-models/MODEL-REGISTER.md` 里逐项填写：

```
模型名：
来源仓库 / 模型页：
revision / commit：
权重文件与格式：
大概参数量（如模型卡给出）：
代码许可：
权重许可：
训练数据说明（模型卡是否披露）：
查阅日期：
允许用途（个人/研究/商业）：
不允许或待确认：
本机默认精度：
备注：
```

## 三、量化与精度：先懂代价，再调开关

精度决定每个参数用多少位表示，量化则是用更低位数近似原始权重或激活值。**参数量 × 每参数字节数**只能估算权重的理论下限；实际显存还要加上激活、注意力缓存、解码器、音频长度带来的张量与碎片。

```image
{"src":"assets/images/lab-quantisation-tradeoffs.svg","alt":"FP32、FP16/BF16、8-bit 与 4-bit 四档精度在权重占用、速度和音质风险上的对比示意。","alt_en":"Comparison of FP32, FP16/BF16, 8-bit and 4-bit precision across weight footprint, speed and audio-quality risk.","caption":"四档精度的取舍地图：先保能跑，再用同题实测决定是否接受量化代价。","caption_en":"A trade-off map for four precision tiers: get it running, then let a controlled test decide whether the quantisation cost is acceptable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| 精度/方式 | 粗略权重占用（相对 FP16） | 常见收益 | 主要代价与风险 |
|---|---|---|---|
| FP32 | 2 倍 | 训练、调试与数值稳定 | 推理显存高、速度通常更慢 |
| FP16 / BF16 | 1 倍基准 | 常见推理默认；速度快 | 不同显卡支持不同；个别模型对 BF16 敏感 |
| FP8 / INT8 | 约一半 | 显存更省，现代硬件上可提速 | 需要模型与内核支持；可能出现噪声、削波或细节损失 |
| 4-bit（NF4、GGUF 等） | 约四分之一 | 让小显存跑大模型 | 依赖特定加载器；扩散模型/音频解码器更易出现高频、立体声或瞬态问题 |

两个关键判断：

1. **能加载 ≠ 能生成**：模型权重放得下，不代表解码阶段不会 OOM；长音频、batch、高分辨率扩散步数都会增加瞬时占用。
2. **快 ≠ 更好**：量化可能把耗时从数十秒降到数秒，也可能让齿音、镲片、混响尾巴或高频质感变差。是否接受，要按任务听、按记录比。

对没有官方量化脚本或社区验证的模型，**不要自行套用任意量化工具**后把结果当成标准结果；先确认加载器与模型结构支持，再做小片段试跑。

## 四、基准测试：一次只改一个变量

### 1. 固定测试包

准备一个短测试包，避免每次换提示让结果不可比：

- 固定提示词（中英文各一条，按模型支持语言）；
- 固定时长或小节数、步数、引导系数、随机种子（若模型支持）；
- 固定输出格式（优先无损 WAV/FLAC）；
- 跑一次预热（不计入），再连续测 2–3 次取中位数；
- 记录失败：OOM、超时、崩溃也是结果，不要只记成功的那一次。

### 2. 测量方法

- **峰值显存**：NVIDIA 可用 `nvidia-smi --query-gpu=memory.used,memory.total --format=csv` 在运行中采样，或 `nvidia-smi dmon`；若程序支持，同时记录框架内峰值显存。macOS 看「活动监视器 → 内存 → 内存压力/已用内存」，并注明与显存口径不同。
- **耗时**：从按下生成到音频完整落盘的总时间，和纯推理时间分开写。
- **实时倍率 RTF**：`音频时长（秒） ÷ 生成耗时（秒）`。RTF 2 表示 10 秒音频花 5 秒；不同时长、步数、硬件的结果不能直接横比。
- **听感评分**：1–5 分分别记录「结构/可用性、音色与清晰度、噪声/伪影、人声或目标元素、后期可救度」，并写一句具体问题，不只写「好听/不好听」。

### 3. 基准表模板

在 `20-runs/BENCHMARKS.csv` 或等价表格中记录：

| 字段 | 示例 | 说明 |
|---|---|---|
| `date` | 2026-12-17 | 测试日期 |
| `model` / `revision` | `<模型名>` / `<commit>` | 精确版本 |
| `precision` | BF16 / FP8 / 4-bit | 仅改一项时对比 |
| `prompt_id` | `P01` | 对应固定提示词 |
| `duration_s` | 15 | 输出音频时长 |
| `steps` / `seed` | 以模型支持为准 | 不支持种子写 `n/a` |
| `vram_peak_gb` | 实际读数 | 注明工具与口径 |
| `wall_s` | 实际秒数 | 端到端耗时 |
| `rtf` | 音频时长 ÷ wall_s | 注明是否含加载 |
| `output` | `20-runs/.../output.wav` | 原始文件 |
| `quality` | 3/5 | 附一句听感问题 |

## 五、显存不够时，按成本从低到高处理

1. **缩短时长/片段数**：最便宜，先做 8–15 秒验证；
2. **降低 batch、关闭并行候选**：避免同时生成多个结果；
3. **关闭其他占显存的程序**：浏览器硬件加速、游戏、其他推理进程；
4. **换更小的官方 checkpoint**：先保证能跑，再考虑更大模型；
5. **使用模型官方支持的精度/量化方式**：按官方 README 的加载器，不要混搭；
6. **CPU offload / 分阶段加载**：能跑但会显著变慢，适合验证流程而非批量创作；
7. **换模型或换硬件/云端**：当时间成本超过收益时，进入第 3 课的混合工作流。

## 六、对比与授权边界

- 同一模型家族可能同时发布不同参数量、不同语言支持、不同任务版本的权重；**每个 checkpoint 的许可证分开核对**。
- 量化版、蒸馏版、合并版权重可能被当作衍生作品；分发前确认原许可是否要求署名、相同方式共享或禁止商业使用。
- 记录「模型卡查阅日期」。许可和模型卡会更新，课程无法替代官方最新条款，也不构成法律意见。
- 不要为了省空间把权重提交进公开仓库或网盘；先确认许可是否允许再分发。

## 本课验收

- [ ] 我能在 `MODEL-REGISTER.md` 中说明每个模型来自哪里、哪个 revision、什么许可；
- [ ] 我为同一个固定测试包留下了至少两种精度/量化或两个模型的基准记录；
- [ ] 我记录的是峰值显存和端到端耗时，并知道 RTF 的计算口径；
- [ ] 我能说出一次量化带来的具体收益和至少一个具体音质/可用性代价；
- [ ] 我知道 OOM 先缩短时长还是先换 checkpoint，没有盲目安装未经确认的量化工具；
- [ ] 我没有把代码许可当成权重许可，也没有使用来源不明的权重文件。

下一课把这些模型放进真实工作流：哪些任务必须在本地跑，哪些交给云端更省时间，以及怎样在两边之间安全搬运资产。

返回[栏目目录](../lab-index/)；上一课：[第 1 课 · 环境搭建](../lab-l01-first-local-model/)。

## 量化后的和弦质感对照

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "chord", "root": "C4", "quality": "maj", "label": "C 大三和弦", "label_en": "C major triad", "hint": "浏览器合成示意；量化前后的差异要在同一和弦、同一电平下比较，而且本示意不是模型输出。", "hint_en": "Browser-synthesised illustration; compare quantised versions on the same chord at matched level; this is not model output."}
```

:::

::: en

Lesson 1 proved that one model runs. From this lesson onward you will add a second and third model to the same machine and decide between full precision and quantised versions. The hard part is not downloading; it is **knowing what each weight file is, whether it can be used commercially, how much it consumes, and what quality was traded for speed**.

## Learning goals

- Separate repository code, model weights, caches and dependencies so installing A does not break B;
- Manage weights with pinned versions and checksums so a specific generation can be reproduced;
- Understand the rough trade-offs of FP16/BF16, 8-bit and 4-bit precision or quantisation;
- Measure peak VRAM, elapsed time, real-time factor and listening changes with one protocol;
- Make and record a decision among "not enough VRAM", "too slow" and "quality dropped".

## Prerequisites

- Lessons 0 and 1 complete, with an isolated project folder and at least one working model;
- Your VRAM and free disk recorded in `ENVIRONMENT.md`;
- 20–40 GB free disk for caches and comparison runs (less is fine if you keep only one model).

## 1. Separate four layers

| Layer | What it is | What changing it affects | How to record it |
|---|---|---|---|
| Repository code | Inference scripts, libraries, interfaces on GitHub | API, dependencies, defaults | Repo URL + commit hash |
| Model weights | Large files such as `.safetensors`, `.ckpt`, `.bin` | Audio capability, licence, VRAM | Model ID + revision + filename + source |
| Runtime dependencies | Python, PyTorch, CUDA/Metal, audio codecs | Whether it starts, speed, kernel support | Version numbers and environment file |
| Cache and outputs | Download cache, generated audio, logs | Disk and traceability | Path rules and manifest |

**Open-source code does not mean the weights share the same licence.** AudioCraft code is MIT, while several official MusicGen weights are marked CC BY-NC 4.0; Stable Audio Open 1.0 weights use the conditional Stability AI Community License. Read the model card before every download; never assume the code licence covers the weights.

## 2. Weight management: pin versions, keep provenance

### 1. File format priority

- **Safetensors (`.safetensors`)**: the preferred format for most newer models; stores tensors without executing arbitrary code and loads more predictably. Prefer official safetensors when available.
- **`.bin` / `.ckpt` / `.pt`**: common in older projects; some formats rely on pickle, so loading unknown files carries a security risk. Download only from official or trusted sources and verify hashes.
- **Sharded weights and index files**: large models are split into files such as `model-00001-of-...` plus an index JSON. One missing shard breaks loading; check the directory after download.
- **Adapters (LoRA, etc.)**: not a complete model. Record the base model and version they depend on; swapping the base can break the adapter.

### 2. Download command template

Follow the official tool documentation and model card for exact commands. Current Hugging Face CLI uses `hf download`; older versions may use `huggingface-cli download`. Gated models require accepting the licence on the web page and logging in first.

```
# Pin a revision instead of relying on a moving main branch
hf download <org>/<model> --revision <commit-or-tag> --local-dir 10-models/<model>

# Record source and version
git rev-parse HEAD          # if you cloned a code repository
sha256sum 10-models/<file>  # on Windows: Get-FileHash -Algorithm SHA256
```

Do not rename hash folders inside the cache by hand or delete unfamiliar shards to save space. Use `--local-dir` to point into the project, or set one documented `HF_HOME` cache location.

### 3. One model card per model

Fill in `10-models/MODEL-REGISTER.md`:

```
Model name:
Source repo / model page:
revision / commit:
Weight file and format:
Approximate parameter count (if stated):
Code licence:
Weight licence:
Training-data notes (if disclosed):
Date checked:
Permitted uses (personal / research / commercial):
Prohibited or unresolved:
Default precision on this machine:
Notes:
```

## 3. Quantisation and precision: know the cost before flipping the switch

Precision decides how many bits represent each parameter; quantisation approximates original weights or activations at lower bit width. **Parameters × bytes per parameter** only estimates a theoretical lower bound for weights. Real VRAM also includes activations, attention caches, decoders, length-dependent tensors and fragmentation.

```image
{"src":"assets/images/lab-quantisation-tradeoffs-en.svg","alt":"Comparison of FP32, FP16/BF16, 8-bit and 4-bit precision across weight footprint, speed and audio-quality risk.","alt_en":"Comparison of FP32, FP16/BF16, 8-bit and 4-bit precision across weight footprint, speed and audio-quality risk.","caption":"A trade-off map for four precision tiers: get it running, then let a controlled test decide whether the quantisation cost is acceptable.","caption_en":"A trade-off map for four precision tiers: get it running, then let a controlled test decide whether the quantisation cost is acceptable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| Precision / method | Rough weight footprint (vs FP16) | Usual gain | Main cost and risk |
|---|---|---|---|
| FP32 | 2× | Training, debugging, numerical stability | High inference VRAM, usually slower |
| FP16 / BF16 | 1× baseline | Common inference default; fast | Hardware support differs; some models are sensitive to BF16 |
| FP8 / INT8 | About half | Less VRAM, faster on modern hardware | Requires model and kernel support; noise, clipping or detail loss possible |
| 4-bit (NF4, GGUF, etc.) | About a quarter | Runs larger models on small VRAM | Depends on a specific loader; diffusion models and audio decoders are more prone to high-frequency, stereo or transient artefacts |

Two judgements:

1. **It loads ≠ it generates**: weights fit, but decoding may still OOM; long audio, batches and more diffusion steps raise peak memory.
2. **Faster ≠ better**: quantisation may cut generation from tens of seconds to a few, while costing sibilance, cymbals, reverb tails or high-frequency texture. Judge by task and records.

Do not apply arbitrary quantisation tools to a model with no official script or community validation and treat the result as standard. Confirm the loader supports the architecture and test a short clip first.

## 4. Benchmarking: change one variable at a time

### 1. Fixed test pack

Prepare a short test pack so changing prompts does not make results incomparable:

- Fixed prompts (one Chinese, one English where supported);
- Fixed duration or bar count, steps, guidance and seed (if supported);
- Fixed output format (lossless WAV/FLAC first);
- One warm-up run (not counted), then 2–3 measured runs with a median;
- Record failures too: OOM, timeout and crashes are results, not something to hide.

### 2. Measurement

- **Peak VRAM**: on NVIDIA, sample `nvidia-smi --query-gpu=memory.used,memory.total --format=csv` during the run or use `nvidia-smi dmon`; also record framework peak memory if available. On macOS use Activity Monitor and state that the metric differs from dedicated VRAM.
- **Elapsed time**: total time from pressing generate to the complete file on disk, separate from pure inference time.
- **Real-time factor (RTF)**: `audio seconds ÷ elapsed seconds`. RTF 2 means 10 seconds of audio takes 5 seconds. Do not compare across different durations, steps or hardware.
- **Listening score**: 1–5 for structure/usability, timbre and clarity, noise/artefacts, vocals or target elements, post-production recoverability, each with one concrete comment.

### 3. Benchmark table template

Record in `20-runs/BENCHMARKS.csv` or equivalent:

| Field | Example | Note |
|---|---|---|
| `date` | 2026-12-17 | Test date |
| `model` / `revision` | `<model>` / `<commit>` | Exact version |
| `precision` | BF16 / FP8 / 4-bit | Change one at a time |
| `prompt_id` | `P01` | Fixed prompt reference |
| `duration_s` | 15 | Output length |
| `steps` / `seed` | As supported | Write `n/a` if unsupported |
| `vram_peak_gb` | Actual reading | State tool and metric |
| `wall_s` | Actual seconds | End-to-end |
| `rtf` | audio seconds ÷ wall_s | State whether loading is included |
| `output` | `20-runs/.../output.wav` | Raw file |
| `quality` | 3/5 | Add a concrete issue |

## 5. When VRAM is short, go from cheapest to costliest

1. **Shorten duration or segments**: cheapest; verify with 8–15 seconds first;
2. **Reduce batch size / parallel candidates**: avoid generating several outputs at once;
3. **Close other GPU apps**: browser hardware acceleration, games, other inference processes;
4. **Switch to a smaller official checkpoint**: get it running before trying the largest model;
5. **Use officially supported precision/quantisation**: follow the model README's loader, do not mix loaders;
6. **CPU offload / staged loading**: runs but much slower; good for validating workflow, not bulk creation;
7. **Change model, hardware or move to cloud**: when time cost exceeds the benefit, go to Lesson 3.

## 6. Comparison and licence boundaries

- One model family may ship several parameter sizes, language versions and task checkpoints; **check each checkpoint's licence separately**.
- Quantised, distilled or merged weights can be treated as derivatives; before redistribution, check attribution, share-alike and non-commercial clauses.
- Record the date the model card was checked. Licences change, and this lesson is not legal advice.
- Do not commit weights to public repositories or file-sharing sites to save space without confirming redistribution is allowed.

## Self-check

- [ ] I can state each model's source, revision and licence in `MODEL-REGISTER.md`;
- [ ] I have benchmark records for at least two precisions/quantisations or two models on one fixed pack;
- [ ] I recorded peak VRAM and end-to-end time and know how RTF was calculated;
- [ ] I can name a concrete benefit and a concrete audio/usability cost of one quantisation run;
- [ ] I know whether to shorten duration or switch checkpoint on OOM, and did not install unverified quantisation tools blindly;
- [ ] I did not confuse code and weight licences or load weights of unknown origin.

Next, place these models into a real workflow: which tasks must stay local, which are faster in the cloud, and how to move assets safely between them.

Back to [the catalogue](../lab-index/); previous: [Lesson 1 · Environment Setup](../lab-l01-first-local-model/).

## Chord texture after quantisation

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "chord", "root": "C4", "quality": "maj", "label": "C 大三和弦", "label_en": "C major triad", "hint": "浏览器合成示意；量化前后的差异要在同一和弦、同一电平下比较，而且本示意不是模型输出。", "hint_en": "Browser-synthesised illustration; compare quantised versions on the same chord at matched level; this is not model output."}
```

:::

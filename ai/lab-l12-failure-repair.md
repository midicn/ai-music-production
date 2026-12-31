---
id: "lab-l12-failure-repair"
site: "ai"
cat: "COURSE"
title: "第 12 课 · 失败模式与修复手册"
title_en: "Lesson 12 · Failure Modes and Repair Handbook"
summary: "按症状定位问题：从环境、显存、下载到生成、人声、分轨与交付的最小修复手册。"
summary_en: "Fix by symptom: a minimal repair guide from environment, VRAM and downloads to generation, vocals, stems and delivery."
level: "page"
tags: ["课程", "故障排查", "修复手册", "OOM", "音频问题"]
tags_en: ["course", "troubleshooting", "repair handbook", "OOM", "audio issues"]
alias: ["AI 音乐实验室第 12 课", "失败修复", "排查手册", "lab l12"]
order: 113
links: []
sources:
  - https://pytorch.org/get-started/locally/
  - https://github.com/facebookresearch/audiocraft
  - https://huggingface.co/docs/huggingface_hub/guides/cli
  - https://ffmpeg.org/
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

本地 AI 音乐的问题很少只有一种：跑不起来、跑起来没声、有声音但难听、好听但改不了、改完却不能交付。如果每次遇到问题都靠重装或整首重生成，你会把大量时间花在同一个坑里。这一课把常见失败按「症状 → 先查什么 → 最小修复 → 何时放弃」整理成手册。

## 学习目标

- 用最小复现和一次只改一个变量定位问题，而不是同时重装所有东西；
- 区分环境故障、资源故障、模型能力边界与音频后期问题；
- 熟练处理 OOM、CUDA/依赖冲突、下载失败、静音、截断、噪声、串音、循环接缝、响度与格式问题；
- 建立故障记录，避免同一个错误反复发生；
- 判断什么时候该停止修复，改用局部重绘、换模型或回退 brief。

## 前置条件

- 完成第 0–11 课，或至少完成到第 9 课；
- 保留一个已知可用的最小测试片段与一个已知可运行的环境；
- 新建 `20-runs/ISSUES.md` 记录问题和解决过程。

## 一、先做四件事：不要立刻重装

1. **保留证据**：完整报错文本、命令、版本、输入文件、`nvidia-smi` 输出、日志最后 30 行；截图要带上下文。
2. **最小复现**：用最短提示、最短时长、最小模型/单条命令复现；如果最小示例都失败，问题在环境/模型加载；如果最小示例成功、你的项目失败，问题在输入/参数/资源。
3. **一次只改一个变量**：不要同时升级 Python、换 CUDA、换模型、改提示。改一项、测一次、记录一次。
4. **回退已知可用点**：环境记录里的版本、上一版权重、上一版工程，都是你的安全绳。

## 二、环境与启动故障

| 症状 | 先查什么 | 最小修复 | 何时放弃/绕路 |
|---|---|---|---|
| `command not found` / 找不到 Python、FFmpeg | 是否激活虚拟环境、PATH、安装路径 | 激活同一 venv；按官方说明安装 FFmpeg 并重开终端 | 不要从陌生脚本站下载「一键包」 |
| `ModuleNotFoundError` | 是否装进了另一个 Python/环境 | `python -m pip install ...` 确保装进当前解释器；核对 `python -c "import sys; print(sys.executable)"` | 依赖版本冲突严重时重建干净 venv |
| CUDA 不可用 / `torch.cuda.is_available()` 为 False | 驱动、PyTorch 构建版本、GPU 是否可见 | 用 `nvidia-smi` 确认驱动；按 PyTorch 官方安装矩阵选择对应构建；不要混装 pip 与 conda 的 torch | 老显卡/新 CUDA 不匹配时按模型 README 支持的版本组合重建环境 |
| 导入时报 CUDA/驱动版本不匹配 | 驱动版本与 runtime 要求 | 更新驱动或安装 README 指定版本；只保留一套核心组合 | 模型官方已不支持当前系统时换模型/环境，而不是硬改系统文件 |
| 安装依赖时编译失败 | Python 版本、编译器、系统库 | 确认 README 指定 Python 版本（常见 3.10/3.11）；新建干净环境，先装预编译 wheel | 没有官方 wheel 的平台优先换支持平台或 CPU 验证流程 |
| 模型下载 401/403/门控 | 是否同意模型许可、是否登录 | 在模型页接受许可，按官方 CLI 登录（勿把 token 写进代码/日志） | 许可无法接受就换许可清楚的模型 |
| 下载到一半中断 / 文件损坏 | 磁盘空间、网络、分片完整性 | 检查剩余空间；按官方方式续传/重新拉取固定 revision；核对文件大小/哈希 | 校验反复失败换官方镜像/下载方式，别用未知网盘文件 |
| 生成时莫名退出/被系统杀 | 内存 RAM/显存是否耗尽、系统交换 | 先按 OOM 处理，关闭其他程序，缩短时长，查系统日志 | 硬件确实不满足时换更小 checkpoint 或云端 |

## 三、显存与速度故障

| 症状 | 原因判断 | 处理顺序 |
|---|---|---|
| 加载权重时 OOM | 权重本身放不下 | 换更小官方 checkpoint → 官方支持的低精度/量化 → CPU offload（慢） |
| 加载成功、生成/解码时 OOM | 激活/解码/长时长瞬时峰值 | 缩短时长 → batch=1 → 分段生成 → 官方支持的注意力/低显存选项 → 换硬件/云端 |
| 跑起来但只用 CPU，极慢 | CUDA/MPS 未启用或模型不支持 | 检查框架是否识别设备；确认模型 README 是否支持该 GPU/系统；不要强行开不支持的加速 |
| 第一次很慢、后面快 | 模型加载/编译缓存 | 区分冷启动与热运行，记录时分别计时并说明 |
| 任务越跑越慢/显存持续上涨 | 多段结果/张量未释放、内存泄漏 | 分段运行，每段保存后重启进程；更新到官方修复版本；记录复现步骤 |
| 进度条卡住无输出 | 下载/编译/队列 | 先看日志和网络；云端看队列与排队；不要连续重复提交任务 |

## 四、音频质量故障：先听出是哪一类

| 症状 | 可能原因 | 首选验证 | 修复路径 |
|---|---|---|---|
| 输出是静音/纯噪声/NaN | 推理失败、模型与权重不匹配、精度溢出 | 换官方最小示例；换回 FP16/BF16；检查权重是否完整 | 重装正确版本/权重；不要拿坏输出继续后期 |
| 开头/结尾被截断 | 生成时长按字符而非小节裁剪、淡出设置 | 看波形与采样点长度；听原文件 | 留尾音、缩短提示、延长生成再裁切 |
| 突然硬切/结束太早 | 模型最大时长限制或提示结构不清 | 对照模型卡最大时长 | 分段生成/续写（第 5 课） |
| 整段嗡鸣/电流声 | 叠加了错误采样率、哼声、频率混叠 | 检查工程/导出采样率；频谱看窄线 | 统一采样率；窄陷波或重生成 |
| 爆音/削波/破音 | 生成后过响、限幅过重、选区边缘 | 看波峰与真峰值；独听问题点 | 降增益、去削波；严重则重生成/重绘 |
| 声音发糊/闷 | 高频缺失、堆叠过多、低质压缩中转过 | 频谱、A/B 原文件 | 换无损流程；减少叠层；轻均衡；无法恢复则重生成 |
| 声音刺/齿音重 | 模型生成特性、过度激励/EQ | 3–9 kHz 频段检查 | 轻动态均衡/去齿音；过重就重生成 |
| 立体声一边轻/相位怪 | 模型双声道不一致、后期插件 | 单声道检查、相位表 | 合并单声道或修复；后期无法救则重生成 |
| 风格/配器不跟随提示 | 提示太长/否定句、模型能力边界 | 缩短提示到核心 3–4 要素，换同类模型试最小示例 | 重写提示；换模型；不要只靠种子硬抽 |
| 总在重复同一段 | 短片段模型循环倾向、seed/时长 | 改结构分段、续写 | 生成多个段落，DAW 拼接 |

## 五、人声与歌词故障

| 症状 | 先查 | 修复 |
|---|---|---|
| 读错多音字/吞字 | 是否先做了短句试唱 | 换同义词/拆行/调整拍位；查模型是否支持发音提示（第 6 课） |
| 多字/漏字 | 歌词换行与段落标签是否正确 | 一行一乐句，删冗余词；减少单行字数；加 `[Verse]` 等段落标签（按模型语法） |
| 人声被伴奏盖住 | 是混音问题还是生成时混合已糊 | 先分轨，再调平衡/EQ/自动化；如果干声本身糊，考虑重生成 |
| 音高飘/不稳 | 模型能力或后期处理过量 | 局部音高修正；不要全段硬修成电音；必要时局部重绘 |
| 换气不自然/尾音被切 | 句子太长或选区切到尾巴 | 给句尾留拍；剪开气口加短淡化；局部重绘 |
| 只有混合成品没有干声 | 模型/平台导出限制 | 试原始分轨/干声导出；否则分轨只能当分离轨，记录降质（第 7 课） |

## 六、分轨、工程与交付故障

| 症状 | 原因 | 修复/预防 |
|---|---|---|
| 分轨后低频变薄/合听变怪 | 分离相位/串音损失 | 求和残差检查；回滚原混合只替换需要的声部；不要全轨依赖分离 |
| 分轨有人声串进伴奏 | 分离模型限制 | 换模型/设置，手动清串音段，或局部重绘；不要用强降噪硬救 |
| 剪辑点有「哒」声 | 非过零剪切/无淡化 | 剪切处加 5–10 ms 淡化；交叉淡化对齐拍点 |
| 循环结尾有缝 | 尾音/混响未处理、循环点不在零点 | 选过零点/小节线，尾音叠回开头做等功率交叉淡化（第 7–8 课） |
| 工程换电脑打不开/缺素材 | 素材未收集、插件缺失 | Collect All and Save；导出冻结音频/分轨；写插件清单 |
| 导出的 WAV 不播放/格式不对 | 采样率/位深/封装错误 | 用音频分析工具检查；从 DAW 重新导出 PCM WAV；避免改扩展名 |
| 响度够大但发闷/没动态 | 过限幅/母带硬推 | 回母带工程降限幅，回混音找平衡；参考同响度对照 |
| 平台上传后真峰值过线 | 有损编码峰值上浮 | 母带留 −1 dBTP 左右余量；编码后复测（第 9 课） |

## 七、故障记录模板与「何时停止」

```
日期 / 项目：
症状（可复现的最小描述）：
环境（系统、GPU、Python、模型 revision、精度）：
最小复现步骤：
完整报错/波形/频谱证据路径：
假设与排除过程：
最终修复与验证结果：
防复发措施（写入 README / 固定版本 / 限制时长）：
```

**停止修复、改走替代路径的信号**：

- 同一问题在干净环境的最小示例仍失败 → 换官方版本/模型/平台，不要继续改系统；
- 修复代价接近重生成（问题覆盖半段以上或需要同时改结构/音色/节奏）→ 回第 5 课局部重绘或整段重生成；
- 问题来自许可不明、来源不明或未经授权的声音 → 立即停用并替换，技术修复不解决权利问题；
- 投入时间已超过该任务预算 → 用更简单方案先交付可验收版本，再迭代。

## 八、边界

- 不要为了「能跑」关闭系统安全、从不明来源下载脚本/权重或粘贴未知代码；模型与依赖只从官方/可信来源获取。
- 排障日志可能包含路径、账号名、提示词或素材；公开求助前先脱敏。
- 涉及商业交付的许可问题，记录官方条款与日期，必要时咨询专业人士；本课不是法律意见。

## 本课验收

- [ ] 我有一个 `ISSUES.md`，记录了至少一个真实问题的症状、最小复现、修复与验证；
- [ ] 我能区分「最小示例也失败」和「只有我的项目失败」，并据此选排查方向；
- [ ] 我按 OOM 处理顺序解决过一次显存问题，或明确记录了当前硬件无法运行并选了替代方案；
- [ ] 我能对静音、截断、爆音、糊、错拍、串音、循环缝等症状给出首选检查和修复路径；
- [ ] 我知道哪些问题应停止修复、改为局部重绘/重生成/换模型/停用素材；
- [ ] 我的排障过程没有泄露密钥或隐私，也没有使用来源不明的脚本与权重。

下一课进入授权地图：把模型权重、训练数据、代码、平台条款与输出权利一层层分清，建立可复查的项目授权档案。

返回[栏目目录](../lab-index/)；上一课：[第 11 课 · 同题盲测](../lab-l11-blind-model-test/)。

## 先排查速度漂移

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q e e q q e e", "bpm": 96, "label": "用于排查的节奏型", "label_en": "Rhythm pattern for troubleshooting", "hint": "浏览器合成示意；生成异常时先用熟悉节奏核对速度、拍点与导出偏移，再改模型参数。", "hint_en": "Browser-synthesised illustration; check tempo, beats and export offset with a familiar rhythm before changing model settings."}
```

:::

::: en

Local AI music failures are rarely one thing: it will not start, it starts silent, it makes sound but sounds bad, it sounds good but cannot be edited, or it is edited but cannot be delivered. Reinstalling or regenerating everything on every problem traps you in the same pit. This lesson organises common failures as **symptom → check first → minimal fix → when to stop**.

## Learning goals

- Locate problems with minimal reproduction and one change at a time, not by reinstalling everything;
- Separate environment faults, resource faults, model capability limits and post-production issues;
- Handle OOM, CUDA/dependency conflicts, download failures, silence, truncation, noise, bleed, loop seams, loudness and format issues;
- Keep a failure log so the same error does not repeat;
- Decide when to stop fixing and switch to inpainting, another model or a smaller brief.

## Prerequisites

- Lessons 0–11 complete, or at least through Lesson 9;
- One known-good minimal test clip and one known-working environment;
- Create `20-runs/ISSUES.md`.

## 1. Four things before reinstalling

1. **Preserve evidence**: full error text, command, versions, input file, `nvidia-smi` output and last 30 log lines; screenshots need context.
2. **Minimal reproduction**: shortest prompt, shortest duration, smallest model/single command. If even the minimal example fails, suspect environment/loading; if minimal works but your project fails, suspect input/settings/resources.
3. **One variable at a time**: do not upgrade Python, change CUDA, swap model and rewrite prompt together. Change, test, log.
4. **Roll back to known good**: recorded versions, previous weights and prior project version are your safety rope.

## 2. Environment and startup failures

| Symptom | Check first | Minimal fix | When to stop/re-route |
|---|---|---|---|
| `command not found` / no Python, FFmpeg | Is venv active? PATH? install path? | Activate the same venv; install FFmpeg by official instructions and reopen terminal | Do not download "one-click packs" from unknown script sites |
| `ModuleNotFoundError` | Installed into another Python/env? | `python -m pip install ...` with the current interpreter; check `python -c "import sys; print(sys.executable)"` | Rebuild a clean venv if dependency conflicts are deep |
| CUDA unavailable / `torch.cuda.is_available()` False | Driver, PyTorch build, GPU visibility | Confirm driver with `nvidia-smi`; choose the matching build from PyTorch's official install matrix; do not mix pip and conda torch | For old GPU/new CUDA mismatch, rebuild per model README supported combination |
| CUDA/driver mismatch on import | Driver vs runtime requirement | Update driver or install README-pinned version; keep one core stack | If the model no longer supports your OS, change model/environment instead of hacking system files |
| Build failure while installing deps | Python version, compiler, system libraries | Use README Python version (often 3.10/3.11); clean env; prefer prebuilt wheels | On platforms without official wheels, switch platform or validate on CPU first |
| Model download 401/403/gated | Accepted licence? Logged in? | Accept licence on model page; log in with official CLI (never commit tokens/log them) | If you cannot accept the licence, choose a clearly licensed model |
| Download interrupted/corrupt | Disk, network, shard completeness | Check free space; resume/refetch pinned revision with official tooling; verify sizes/hashes | Repeated hash failure → official mirror/method, never unknown file shares |
| Process exits silently | RAM/VRAM exhaustion, swap, system kill | Treat as OOM first; close apps; shorten; check system logs | If hardware truly insufficient, smaller checkpoint or cloud |

## 3. VRAM and speed failures

| Symptom | Likely cause | Order of action |
|---|---|---|
| OOM loading weights | Weights alone do not fit | Smaller official checkpoint → officially supported low precision/quantisation → CPU offload (slow) |
| Loads, OOM during generation/decoding | Activation/decoder/long-length peak | Shorten → batch=1 → sections → officially supported low-memory options → hardware/cloud |
| Runs on CPU, extremely slow | CUDA/MPS not enabled or unsupported model | Check framework device detection; confirm README GPU/OS support; do not force unsupported acceleration |
| First run slow, later fast | Model load/compile cache | Separate cold start from warm runs in records |
| Slower over time / VRAM climbs | Tensors/results not freed, leak | Run sections, save and restart process; update to fixed official version; keep repro |
| Progress bar stuck | Download/compile/queue | Check logs/network; cloud queue; do not resubmit repeatedly |

## 4. Audio quality failures: identify the class by ear

| Symptom | Likely cause | First check | Repair path |
|---|---|---|---|
| Silence / noise / NaN | Inference failure, model-weight mismatch, precision overflow | Official minimal example; switch back to FP16/BF16; check weight completeness | Reinstall correct version/weights; do not post-process broken output |
| Start/end cut off | Trimming by characters not bars; fade settings | Inspect waveform and sample length; listen to raw file | Leave tail; shorten prompt; generate longer and trim |
| Abrupt cut/early ending | Model max duration or unclear structure | Compare model-card max length | Sections/continuation (Lesson 5) |
| Hum/buzz | Wrong sample rate, ground hum, aliasing | Check project/export rate; spectrum lines | Use one rate; narrow notches or regenerate |
| Pops/clipping/distortion | Too loud after generation, heavy limiting, selection edges | Check peaks/true peak; solo the spot | Lower gain, declip; regenerate/inpaint if severe |
| Muddy/dull | Missing highs, too many layers, lossy relay | Spectrum; A/B raw | Lossless pipeline; fewer layers; light EQ; regenerate if unrecoverable |
| Harsh/sibilant | Model character, over-excitation/EQ | Check 3–9 kHz | Light dynamic EQ/de-esser; regenerate if severe |
| One side quieter/odd phase | Inconsistent stereo model, plug-ins | Mono check, phase meter | Mono/repair; regenerate if post cannot fix |
| Style/instruments ignore prompt | Prompt too long/negations, model limit | Shrink prompt to 3–4 core elements; test minimal example on similar model | Rewrite prompt; change model; do not just reroll seeds |
| Repeats one section | Loop bias of short-clip model, seed/duration | Sections/continuation | Generate sections and assemble in DAW |

## 5. Vocal and lyric failures

| Symptom | Check | Fix |
|---|---|---|
| Wrong polyphonic reading/swallowed words | Did you audition a short line? | Synonym, line split, beat placement; check phonetic hints (Lesson 6) |
| Extra/missing words | Lyric line breaks and section tags correct? | One phrase per line, cut filler words; add `[Verse]` tags per model syntax |
| Vocal buried in backing | Mix problem or mixed-blurry generation? | Separate, then balance/EQ/automation; if dry vocal itself is blurry, regenerate |
| Pitch drift/unstable | Model capability or over-processing | Local pitch correction; do not hard-tune the whole take; inpaint locally |
| Unnatural breath/cut tail | Line too long or selection cut the tail | Leave beat at phrase end; edit a gap with short fades; inpaint |
| Mixed only, no dry vocal | Model/platform export limit | Try original stems/dry export; otherwise separation is separated stem, record quality risk (Lesson 7) |

## 6. Stems, session and delivery failures

| Symptom | Cause | Fix/prevention |
|---|---|---|
| Thin lows/odd combined sound after separation | Phase/bleed loss | Sum-residual check; keep original mix and replace only necessary voice; do not rely on all separated stems |
| Vocal bleed in backing | Separator limit | Try another model/setting, clean bleed spots, or inpaint; avoid heavy denoise |
| Click at edit point | Non-zero cut/no fade | 5–10 ms fade; crossfade on beat |
| Loop seam gap | Untreated tail/reverb, loop point not at zero | Zero crossing/bar line; overlap tail into start with equal-power crossfade (Lessons 7–8) |
| Session missing media/plug-ins on another PC | Not collected; plug-in absent | Collect All and Save; frozen audio/stems; plug-in list |
| Exported WAV does not play/wrong format | Rate/depth/container error | Inspect with audio tool; re-export PCM WAV from DAW; do not rename extensions |
| Loud but dull/no dynamics | Over-limiting/pushing master | Lower limiting in master; fix mix balance; compare at matched loudness |
| True-peak overs after platform encode | Lossy codec peak rise | Leave around −1 dBTP headroom; re-measure after encoding (Lesson 9) |

## 7. Issue log and "when to stop"

```
Date / project:
Symptom (minimal reproducible description):
Environment (OS, GPU, Python, model revision, precision):
Minimal reproduction steps:
Error/waveform/spectrum evidence paths:
Hypotheses and eliminations:
Final fix and verification:
Prevention (README / pinned version / duration limit):
```

**Signals to stop fixing and switch route**:

- Minimal example in a clean environment still fails → change official version/model/platform; stop hacking the system;
- Repair cost approaches regeneration (over half the section, or structure/timbre/timing all wrong) → Lesson 5 inpaint or regenerate;
- Unclear licence, unknown source or unauthorised voice → stop and replace; technical repair does not solve rights;
- Time spent exceeds task budget → deliver a simpler passing version first, iterate later.

## 8. Boundaries

- Never disable system security or download scripts/weights from unknown sources to "make it run"; use official/trusted sources only.
- Logs may contain paths, account names, prompts or assets; redact before public help requests.
- For commercial licence questions, record official terms and dates and consult a professional where needed; this lesson is not legal advice.

## Self-check

- [ ] My `ISSUES.md` records at least one real problem with symptom, minimal repro, fix and verification;
- [ ] I can distinguish "minimal example also fails" from "only my project fails" and choose direction;
- [ ] I resolved one VRAM issue by the OOM order, or recorded that this hardware cannot run it and chose an alternative;
- [ ] I can give first checks and repair paths for silence, truncation, pops, mud, bad timing, bleed and loop seams;
- [ ] I know which problems should stop repair and switch to inpaint/regenerate/model change/asset removal;
- [ ] My troubleshooting leaked no keys or private data and used no unknown scripts or weights.

Next, the licence map: separate weights, training data, code, platform terms and output rights layer by layer, and build an auditable project licence file.

Back to [the catalogue](../lab-index/); previous: [Lesson 11 · Same-Brief Blind Test](../lab-l11-blind-model-test/).

## Check tempo drift first

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q e e q q e e", "bpm": 96, "label": "用于排查的节奏型", "label_en": "Rhythm pattern for troubleshooting", "hint": "浏览器合成示意；生成异常时先用熟悉节奏核对速度、拍点与导出偏移，再改模型参数。", "hint_en": "Browser-synthesised illustration; check tempo, beats and export offset with a familiar rhythm before changing model settings."}
```

:::

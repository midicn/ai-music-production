---
id: "lab-l11-blind-model-test"
site: "ai"
cat: "COURSE"
title: "第 11 课 · 同题盲测：结构、音色、人声、可控性、速度、显存与导出对比"
title_en: "Lesson 11 · Same-Brief Blind Test: Structure, Timbre, Vocals, Controllability, Speed, VRAM and Exports"
summary: "把模型对比变成可复查实验：隐藏品牌、固定变量、响度对齐、随机顺序与多人评分。"
summary_en: "Make model comparison reviewable: hide brands, fix variables, match loudness, randomise order and score with several listeners."
level: "page"
tags: ["课程", "盲测", "模型对比", "评估", "实验设计"]
tags_en: ["course", "blind test", "model comparison", "evaluation", "experiment design"]
alias: ["AI 音乐实验室第 11 课", "模型盲测", "同题对比", "lab l11"]
order: 112
links: []
sources:
  - https://arxiv.org/abs/2306.05284
  - https://github.com/facebookresearch/audiocraft
  - https://huggingface.co/stabilityai/stable-audio-open-1.0
  - https://www.itu.int/rec/R-REC-BS.1770/en
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

「我觉得 B 比 A 好」很容易受三件事影响：哪条更响、哪条先听、你知道哪条是谁做的。盲测的目的不是把音乐变成冷冰冰的分数，而是**在去掉这些干扰后，回答一个具体问题**：在同一个 brief、同一段时长、相近响度下，哪个模型更符合任务，差距在哪个维度。

## 学习目标

- 把模糊的「谁更好」改写成可回答的测试问题；
- 控制长度、响度、参数、顺序与品牌信息，做一次可复查的盲测；
- 设计听审评分表，同时记录客观数据（速度、显存、导出能力）；
- 用均值/中位数/偏好票数描述小样本结果，不夸大统计显著性；
- 写出能让别人复现的测试报告与局限说明。

## 前置条件

- 完成第 10 课，已确定 2–4 个候选模型与同一个 15–30 秒测试 brief；
- 每个候选能生成至少 2 条输出，且能导出 WAV；
- 准备 `20-runs/BLIND-TEST/` 目录，内含音频、随机编号映射表、评分表。

## 一、先定问题，再定实验

坏问题：「哪个模型最好？」——不同任务、时长、语言、硬件下没有统一答案。

好问题示例：

- 在 15 秒、无歌词、90 BPM 的 lo-fi 纯音乐 brief 下，A/B/C 三个本地模型中，哪一个在「结构符合 brief」和「音色自然度」上的盲听中位分更高？
- 在同样 12 GB 显存限制下，2 个模型生成 15 秒片段的实际耗时、峰值显存和导出格式差多少？
- 在中文副歌 4 行试唱里，哪个模型让未看过歌词的听者写对的词更多？

一次实验只回答 1–2 个主要问题；把「音质」「速度」「合规」「可编辑」混成一个总分，会掩盖真正的取舍。

## 二、控制变量：哪些必须相同

| 维度 | 做法 | 为什么 |
|---|---|---|
| 提示/歌词 | 完全同一份文本；如模型语言偏好不同，记录版本但不改变语义 | 避免提示差异冒充模型差异 |
| 时长 | 统一截到同一时长（如 15.0 秒） | 长版本天然信息更多 |
| 参数 | 同一时长、相近步数；种子能固定的记录，不支持的写 n/a | 不让调参偏袒某一方 |
| 后期 | 全部不处理，或全部套同一处理链 | 母带/混音会掩盖模型差异 |
| 响度 | 用同一工具测综合 LUFS，统一增益到同一目标（只调增益，不压限），记录前后读数 | 更响的样本几乎总被偏好 |
| 输出格式 | 全部 WAV PCM，同一采样率（必要时高质量重采样并记录） | 压缩格式影响高频与瞬态 |
| 顺序 | 用随机数决定播放顺序，每个听者不同或至少盲化 | 对抗首因/近因偏倚 |
| 标识 | 文件改为 `sample_01.wav` 等随机编号；映射表单独保存 | 隐藏品牌预期 |

> 响度对齐时不要用限幅器「弄响」，只用增益把同一目标对齐；如果某个样本动态特别大导致峰值过高，记录这一事实，别偷偷压缩它。

## 三、样本量与设计：小样本也能诚实

- **生成样本**：每个候选至少 2 条（种子不同或同一种子重复一次，视模型支持）；只测一条很容易把随机好运气当成模型优势。
- **听者**：最少你自己；有条件加 1–2 位不同背景的听者。不要只找同圈子的朋友，也不要把 3 个人的偏好写成普遍结论。
- **轮次**：每轮不超过 12–16 个样本，超过 20 分钟需要休息；可采用「先筛选、后复听」两轮，但两轮都记录样本量。
- **盲法**：
  - 单盲：听者不知道编号对应哪个模型，主测知道；适合个人/小团队；
  - 双盲：主测也不知道当前播放的是哪个样本，用外部人随机化映射表；要求更高但更可信。
- **ABX 仅适合细粒度辨别**：先听参考 A、B，再听 X 判断是 A 还是 B；用于「能否听出差异」，不用于评价整体好坏。多选题/自由评分更适合选型。

## 四、评分表：听感与工程指标分开记

### 1. 盲听评分（每条样本，1–5 分）

| 维度 | 1 分 | 3 分 | 5 分 | 备注 |
|---|---|---|---|---|
| 结构符合 | 与 brief 结构无关 | 部分符合 | 段落与能量清楚符合 | 先看 brief 再听 |
| 音色与自然度 | 明显电子/伪影 | 可用但有毛刺 | 自然、层次清楚 | 关注高频、噪声、失真 |
| 人声/主元素 | 听不清/缺失 | 可听但有问题 | 清楚、情绪合适 | 无歌词任务可改评主旋律 |
| 可控性/提示遵循 | 忽略核心要求 | 对了一半 | 核心要素全部出现 | 对照 brief P0 |
| 伪影/干净度 | 爆音/断裂/糊 | 局部小问题 | 无明显问题 | 写下时间点 |
| 整体可用性 | 必须重做 | 修后可用 | 可直接进后期 | 结合交付目标 |

每条样本留一个开放项：**「最影响打分的一个问题 + 时间点」**。分数会忘，具体问题不会。

### 2. 客观/工程指标（每候选记录）

| 指标 | 记录方式 |
|---|---|
| 模型与 revision / 日期 | 精确来源 |
| 精度/量化、硬件、驱动 | 本地环境；云端写平台与套餐 |
| 峰值显存 | `nvidia-smi`/框架读数/活动监视器，写明工具 |
| 生成耗时 / RTF | 端到端与纯推理分开；注明是否含加载 |
| 导出能力 | 混合/干声/分轨/MIDI/工程（有/无，需额外步骤要写明） |
| 费用 | 云端单次/订阅折算；本地可写电费或不计，口径一致 |
| 许可与条款 | 权重许可、平台条款、查阅日期 |
| 失败记录 | OOM、超时、崩溃、需要重试几次 |

## 五、执行清单

1. 复制同一份 `TEST-BRIEF.md`，生成所有候选并编号；
2. 做响度对齐和统一裁切；保存对齐前后的文件与读数；
3. 用脚本/随机数生成映射表 `KEY.csv`（只让不参与听审的人或自己做完不偷看）；
4. 听者先读 brief（不看评分），再按随机顺序听；
5. 每听完一条立刻打分并写时间点备注；听完一轮再允许回听；
6. 解码映射表，汇总中位数/均值、P0 通过率、偏好票数；
7. 写下结论与「不支持的结论」：例如样本只有 2 位听者、每候选 2 条，不能宣称普遍优越；
8. 保存全部原始输出、评分表、映射表和 `REPORT.md`。

## 六、结果汇总模板

```
测试问题：
日期 / 听者数（人数与背景）/ 是否双盲：
候选与版本：
统一条件（brief、时长、响度目标、格式、是否后期）：
每个候选样本数：
盲听结果（各维度中位数，P0 通过率）：
听者偏好（第一选择票数）：
客观结果（耗时、RTF、峰值显存、费用、导出能力）：
主要发现（最多 3 条）：
反例与异常（哪条样本/哪位听者不符合趋势）：
局限（样本量、单一 brief、硬件、随机性、未测任务）：
最终选型与退出方案：
```

报告结果时至少写三件东西：**样本量、盲法类型、统一条件**。如果用了响度对齐，写出对齐目标与工具；如果有人中途听了品牌信息，记录污染情况。

## 七、常见偏差与授权边界

- **响度偏差**：不匹配响度，结果几乎总偏向更响的一条。
- **顺序偏差**：总先听某个模型；用随机顺序抵消。
- **选择偏差**：从 10 条里挑最好的一条去比；应比「随机/固定条件下的多条平均」。
- **观察者偏差**：主测知道答案，语气和停顿泄露信息；熟人听者可能猜出；必要时做双盲。
- **任务偏差**：一个 lo-fi 测试结论不能推到「中文人声」或「游戏循环」。
- **测试素材授权**：不要把未授权参考曲放进测试包，不要公开分享含未授权人声或风格模仿的测试音频；公开测试结果时按模型/平台条款注明来源与用途。

## 本课验收

- [ ] 我写了一个具体的测试问题，而不是「哪个模型最好」；
- [ ] 我至少比较了 2 个候选、每个 2 条样本，并做了同一时长和响度对齐；
- [ ] 我的听审至少隐藏了品牌（单盲），保留了映射表与统一条件记录；
- [ ] 我记录了每个候选的耗时、峰值显存/费用和导出能力；
- [ ] 我的报告写明了中位数/均值、样本量、局限，没有夸大成普遍结论；
- [ ] 我没有把未授权参考或他人声音放进测试包或公开分享。

下一课把实验中暴露的问题变成修复手册：从 OOM、糊、断裂到人声跑调，按症状快速定位原因与替代路径。

返回[栏目目录](../lab-index/)；上一课：[第 10 课 · 按任务选模型](../lab-l10-task-model-selection/)。

## 盲测前的音程参照

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "interval", "a": "C4", "b": "E4", "label": "C4–E4 大三度", "label_en": "C4–E4 major third", "hint": "浏览器合成示意；盲测前用固定音程校准监听与电平，避免把响度差听成质量差。", "hint_en": "Browser-synthesised illustration; calibrate monitoring and level with a fixed interval so loudness is not mistaken for quality.", "hint2": "先分开听两个音，再听合在一起的关系。"}
```

:::

::: en

"I think B is better than A" is easily swayed by three things: which one is louder, which one came first, and whether you know who made it. A blind test is not about turning music into cold scores; it is about **removing those distractions and answering one specific question**: under the same brief, duration and closely matched loudness, which model fits the task better, and on which dimension.

## Learning goals

- Rewrite "which is better" as an answerable test question;
- Control duration, loudness, settings, order and brand information for a reviewable test;
- Design a listening sheet and record objective data (speed, VRAM, export capability);
- Describe small-sample results with mean/median/preference counts without overstating significance;
- Write a reproducible report and limits.

## Prerequisites

- Lesson 10 complete with 2–4 candidate models and one 15–30 second test brief;
- Each candidate can generate at least 2 outputs and export WAV;
- Create `20-runs/BLIND-TEST/` with audio, a random-ID key and score sheets.

## 1. Fix the question before the experiment

Bad question: "Which model is best?" — there is no universal answer across tasks, duration, language and hardware.

Good examples:

- For a 15-second instrumental lo-fi brief at 90 BPM, among local models A/B/C, which has the higher blind median for "structure follows brief" and "natural timbre"?
- Under the same 12 GB VRAM limit, how do two models differ in real elapsed time, peak VRAM and export formats for 15-second clips?
- For a four-line Chinese chorus, which model lets listeners who have not seen the lyrics transcribe more words correctly?

Answer 1–2 main questions per test. Collapsing audio quality, speed, compliance and editability into one total score hides the real trade-offs.

## 2. Control variables: what must match

| Dimension | Method | Why |
|---|---|---|
| Prompt/lyrics | Identical text; where model language preference differs, keep meaning and record version | Prevent prompt differences posing as model differences |
| Duration | Trim all to the same length (e.g. 15.0 s) | Longer outputs naturally carry more information |
| Settings | Same duration and comparable steps; record seed where supported, `n/a` otherwise | Prevent tuning bias toward one side |
| Post-processing | None, or the identical chain on all | Mastering/mixing hides model differences |
| Loudness | Measure integrated LUFS with one tool, apply gain only to the same target; record before/after | Louder samples are almost always preferred |
| Format | All WAV PCM, same sample rate (or documented high-quality resample) | Codecs affect highs and transients |
| Order | Randomise playback order per listener or at least blind IDs | Counter primacy/recency bias |
| Labels | Rename to `sample_01.wav` etc.; keep key separately | Hide brand expectations |

> Match loudness with gain, not a limiter. If one sample has huge dynamics and hits peak, record that fact; do not secretly compress it.

## 3. Sample size and design: small samples can still be honest

- **Generated samples**: at least 2 per candidate (different seeds, or a repeat if supported). One sample can turn random luck into a fake model advantage.
- **Listeners**: yourself at minimum; add 1–2 people with different backgrounds where possible. Do not generalise three friends' taste into a universal claim.
- **Rounds**: no more than 12–16 samples per round; rest after 20 minutes. A screening + final round is fine; record n for both.
- **Blinding**:
  - Single-blind: listener does not know which sample belongs to which model; facilitator does. Good for individuals/small teams.
  - Double-blind: facilitator also does not know the current sample's identity; an uninvolved person holds the randomised key. More credible but more setup.
- **ABX is for fine discrimination**: hear A and B, then decide whether X is A or B. It answers "can you hear a difference", not "which is better overall". Rating or forced-choice tests fit selection better.

## 4. Score sheet: separate listening from engineering metrics

### 1. Blind listening scores (per sample, 1–5)

| Dimension | 1 | 3 | 5 | Note |
|---|---|---|---|---|
| Structure fit | Unrelated to brief | Partly fits | Sections and energy clearly fit | Re-read brief first |
| Timbre/naturalness | Obviously synthetic/artefacts | Usable with rough edges | Natural, clear layers | Watch highs, noise, distortion |
| Vocal/lead element | Unclear/absent | Audible with issues | Clear and emotionally apt | For instrumentals rate lead melody |
| Controllability/prompt fit | Ignores core asks | Half followed | All core elements present | Against brief P0 |
| Artefacts/cleanliness | Pops/breaks/mush | Local small issues | No obvious issues | Note timestamps |
| Overall usability | Must redo | Usable after fixes | Ready for post | Against deliverable |

Leave one open field per sample: **"one issue that most affected the score + timestamp"**. Scores fade; concrete notes do not.

### 2. Objective/engineering metrics (per candidate)

| Metric | How to record |
|---|---|
| Model and revision / date | Exact source |
| Precision/quantisation, hardware, driver | Local; platform and plan for cloud |
| Peak VRAM | `nvidia-smi`/framework/Activity Monitor; name the tool |
| Elapsed / RTF | End-to-end and pure inference separate; state loading inclusion |
| Export capability | Mix/dry/stems/MIDI/session (yes/no; note extra steps) |
| Cost | Per-run or pro-rated subscription; local electricity optional, state method |
| Licence/terms | Weight licence, platform terms, date checked |
| Failures | OOM, timeout, crash, retries needed |

## 5. Run checklist

1. Copy one `TEST-BRIEF.md`, generate all candidates and assign random IDs;
2. Loudness-match and trim to one length; keep pre/post files and readings;
3. Generate the key `KEY.csv` with a script/random numbers; do not peek if you are a listener;
4. Listeners read the brief (not the scores), then hear samples in random order;
5. Score immediately with timestamp notes; allow replay only after the round;
6. Decode the key and summarise medians/means, P0 pass rates, preference votes;
7. State conclusions and **what the data cannot support**: 2 listeners × 2 samples per candidate cannot claim universal superiority;
8. Keep raw outputs, sheets, key and `REPORT.md`.

## 6. Report template

```
Test question:
Date / listeners (count and background) / double-blind?:
Candidates and versions:
Controlled conditions (brief, duration, loudness target, format, post-processing):
Samples per candidate:
Blind results (median per dimension, P0 pass rates):
Listener first-choice votes:
Objective results (elapsed, RTF, peak VRAM, cost, export capability):
Main findings (max 3):
Counterexamples and outliers:
Limits (sample size, one brief, hardware, randomness, untested tasks):
Final choice and exit plan:
```

Always report **sample size, blinding type and controlled conditions**. If loudness was matched, give the target and tool; if any listener saw a brand, record the contamination.

## 7. Common biases and licence boundaries

- **Loudness bias**: unmatched loudness almost always favours the louder clip.
- **Order bias**: always hearing one model first; randomise.
- **Selection bias**: comparing the best of 10 against the best of 10; compare averages under fixed/random conditions.
- **Observer bias**: a facilitator who knows the answer leaks it through tone/pauses; familiar listeners may guess; use double-blind where needed.
- **Task bias**: one lo-fi result does not generalise to Chinese vocals or game loops.
- **Test asset licensing**: do not put unauthorised references in the pack or publicly share outputs containing unlicensed voices or style imitation; when publishing results, follow model/platform terms and state sources and purpose.

## Self-check

- [ ] I wrote a specific test question instead of "which model is best";
- [ ] I compared at least 2 candidates with 2 samples each, matched duration and loudness;
- [ ] Listening was blinded to brand (at least single-blind), with key and controlled conditions kept;
- [ ] I recorded elapsed time, peak VRAM/cost and export capability per candidate;
- [ ] The report states medians/means, sample size and limits without overclaiming;
- [ ] No unauthorised reference or other person's voice went into the pack or public sharing.

Next, turn problems exposed in tests into a repair handbook: from OOM and muddiness to breaks and off-key vocals, locate causes and alternatives by symptom.

Back to [the catalogue](../lab-index/); previous: [Lesson 10 · Task-Based Model Selection](../lab-l10-task-model-selection/).

## Interval reference before blind testing

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "interval", "a": "C4", "b": "E4", "label": "C4–E4 大三度", "label_en": "C4–E4 major third", "hint": "浏览器合成示意；盲测前用固定音程校准监听与电平，避免把响度差听成质量差。", "hint_en": "Browser-synthesised illustration; calibrate monitoring and level with a fixed interval so loudness is not mistaken for quality.", "hint2": "先分开听两个音，再听合在一起的关系。"}
```

:::

---
id: "lab-l05-generation-control"
site: "ai"
cat: "COURSE"
title: "第 5 课 · 文生音乐、参考音频、续写与局部重绘"
title_en: "Lesson 5 · Text-to-Music, Reference Audio, Continuation and Local Inpainting"
summary: "按任务选输入：文字、参考音频、续写与局部重绘，只在需要处重做。"
summary_en: "Pick the input channel per task: text, reference audio, continuation or local redraw, regenerating only what needs work."
level: "page"
tags: ["课程", "文生音乐", "参考音频", "续写", "局部重绘"]
tags_en: ["course", "text-to-music", "reference audio", "continuation", "inpainting"]
alias: ["AI 音乐实验室第 5 课", "生成控制", "局部重绘", "续写", "lab l05"]
order: 106
links: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://huggingface.co/stabilityai/stable-audio-open-1.0
  - https://github.com/ace-step/ACE-Step
  - https://github.com/Stability-AI/stable-audio-tools
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

同一个模型，输入方式不同，可控性差别很大。只写一句文字，适合找方向和铺垫氛围；给一段旋律，能约束音符走向；给片段续写，能把 15 秒扩成 60 秒；局部重绘，则允许你救回 90% 满意的曲子。这一课把这些输入通道讲清楚，并给出一套不浪费候选的生成流程。

> 版本提醒：各类模型对「参考音频 / 旋律条件 / 续写 / 重绘」的支持不同，接口和参数更新很快。下面讲的是任务方法与检查点，具体按钮、参数名和最大时长以你所用模型当前官方 README 与模型卡为准。

## 学习目标

- 根据「要改的是文字、音符、氛围还是时间区间」选择生成通道；
- 用同一 brief 设计小批量候选，做到可比较、可追溯；
- 正确做续写与拼接，避免接缝处速度漂移、拍点错位和音色断层；
- 用局部重绘只修问题区间，并检查边界；
- 识别参考音频与局部重绘带来的授权、相似度和来源风险。

## 前置条件

- 完成第 4 课，手里有一份写好的 brief 与段落时间表；
- 完成第 2 课的基准流程，知道模型支持的输入和限制；
- 准备 `20-runs/GEN-LOG.md`，或沿用你的 `BENCHMARKS.csv`。

## 一、四种输入通道分别解决什么

| 通道 | 你给它什么 | 它擅长解决 | 它不擅长解决 | 常见误区 |
|---|---|---|---|---|
| 文生音乐（Text-to-Music） | 文字提示、段落/风格标签 | 快速找方向、氛围底稿、短片段、循环素材 | 精确写到某一秒的编曲、长曲的完整起承转合 | 用形容词堆砌代替结构 |
| 参考音频（Audio / Melody / Style Reference） | 一段音频或旋律条件 | 约束旋律走向、节奏感、音色氛围或翻唱/改编方向 | 精确指定和弦与配器；自动保证不相似 | 同时参考所有维度，结果变成复制 |
| 续写 / 延长（Continuation / Extension） | 已有片段 + 续写方向或时长 | 把通过的短段扩成长曲、扩展尾奏 | 修正已生成部分里的错误 | 接缝处不做重叠与监听 |
| 局部重绘（Inpainting / Audio Edit） | 原音频 + 时间选区 + 新提示 | 只修 2–8 秒的破音、节奏错位、缺句、转场 | 重写整首风格；修补严重损坏的全局结构 | 选区太短/太窄导致模型缺少上下文 |

判断顺序：

1. **问题在整体方向？** 换 seed 或改文字重新生成一批，不要先重绘。
2. **问题在某个时间点？** 先确认模型支持局部重绘；不支持就按段落切分，重生成那一段再拼接。
3. **需要更长？** 用续写或分段生成；每一段单独验收，不把整首交给一句 prompt。
4. **需要「像某个参考」？** 只保留一个参考维度（例如鼓的律动或电钢琴音色），并确认参考文件有授权。

## 二、文生音乐：把 brief 变成可执行的提示

### 1. 提示的层次

```
[用途与场景] 30-second warm lo-fi brand cue, loopable feel
[主要声音] brushed drums, upright bass, mellow electric piano
[节奏/速度] 88 BPM, 4/4, relaxed swing
[情绪/能量] calm and intimate, subtle lift in the second half
[制作质感] tape saturation, soft room reverb, no harsh highs
```

不同模型对自然语言或短标签的偏好不同：有的吃逗号分隔的风格标签，有的更听得懂完整句子。**不要为了迎合模型改掉 brief 的硬约束**，只改表达方式，并记录哪一版生效。

### 2. 一次只改一个变量的生成矩阵

| 组 | 模型 | 提示变化 | 时长 | 种子 | 目的 |
|---|---|---|---|---|---|
| A1–A3 | 同一模型 | 原版提示 | 15 s | 固定（若支持） | 测模型稳定性 |
| B1–B3 | 同一模型 | 只改配器词 | 15 s | 同上 | 看配器是否被识别 |
| C1–C3 | 另一模型 | 原版提示 | 15 s | 同上 | 同题比较 |

每批只改一项，候选数控制在 3–6 条；先做短片段，方向确认后再加时长或步数。**不要把 20 个变量一起改**，否则无法知道哪句话起了作用。

### 3. 什么时候该停

候选达到以下任一条件就停止当前批次，转入编辑或重写 brief：

- 三条候选都缺少 P0 必需元素（如指定乐器/节奏），说明提示或模型能力不匹配；
- 连续两条出现相同结构问题（例如总是 8 秒后突然结束），换成段落生成或续写；
- 已经有一条通过 P0，只是音色/细节有偏好差异，进第 7–9 课处理，不再盲抽。

## 三、参考音频：先写清「参考什么」

参考音频是条件输入，不是「帮我做一首一模一样的」。在 `GEN-LOG.md` 里把参考拆开：

```
参考文件：
授权/来源：
参考维度（只能选主要 1–2 项）：节奏律动 / 音色 / 录音空间 / 情绪 / 旋律轮廓 / 人声唱法
不参考的维度：
使用方式（本地旋律条件 / 云端风格参考 / 仅耳朵分析）：
是否允许上传云端：
生成后相似度检查（旋律、和声进行、音色）：
```

- **旋律参考（melody conditioning）**：适合保留一段自写旋律的轮廓，例如把哼唱转成器乐版。确认旋律是你原创或有授权；生成后检查是否仍接近其他作品。
- **音色/风格参考**：更适合参考器乐编制、空间感、律动；不要用在世艺人的声音、唱腔或标志性段落做人声克隆。
- **节奏参考**：注意 BPM 分析误差，输入前先标记速度或小节网格；生成后检查拍点和重音是否匹配。
- 参考文件在云端可能被留存或用于审核；未授权、保密、真人声音按第 3 课标红，不上传。

## 四、续写与长曲：一段一段拼，不要一口气赌

短片段模型通常只擅长 10–30 秒（具体以模型卡为准）。要得到 60 秒或更长，按下面的流程：

### 1. 分段生成

1. 用第 4 课的时间表把曲子切成 15–20 秒的段，每段写清功能和能量；
2. 先生成并验收第一段；它通过后再生成下一段；
3. 下一段可以只给文字，也可以把上一段最后 2–4 秒作为上下文（如果模型支持 audio prompt / continuation）；
4. 每段保留原始输出，不覆盖上一版。

### 2. 续写时的重叠与接缝

- **保留重叠区**：新段最好与上一段有 1–2 小节的交叠，便于在 DAW 里对齐拍点、做交叉淡化；重叠长度以模型输入限制为准。
- **对齐速度**：续写模型可能稍微改变速度；把两段放进同一工程，打开节拍器检查第 1、5、9 小节是否对齐。
- **相位与低频**：交叉淡化区用等功率或短淡入淡出；低频重叠容易相位抵消或变厚，必要时分频处理或让新段从弱拍进入。
- **尾音处理**：不要硬切混响尾巴；保留 0.5–2 秒尾音并在交叉区自然衰减。

### 3. 接缝验收

- [ ] 连续播放时听不出明显速度变化、重拍错位、音量跳变或双轨回声；
- [ ] 波形接缝处无明显点击/爆音；
- [ ] 前后段音色、混响空间和低频量接近；
- [ ] 接缝前后 2 秒在耳机与手机外放都检查过。

## 五、局部重绘：只改问题区间

局部重绘（inpainting / audio editing）适合修短问题，例如鼓点错位、一个破音、一句缺词或 2 秒转场。

### 1. 选区规则

- **留上下文**：选区两侧各保留至少 0.5–1 秒（或 1 小节）的上下文；太窄时模型不知道前后在发生什么。
- **按音乐单位切**：优先按小节、拍或乐句边界选，不要从音符/混响尾中间切。
- **先解决结构再修细节**：如果整段和声或节奏都错，直接重生成整段更快；局部重绘只处理「其余部分已经想保留」的问题。
- **一次修一个问题**：同一时间不要同时改「歌词、节奏、音色」；改完保存一版，再开下一轮。

### 2. 重绘操作步骤（通用）

1. 复制原始文件为 `v01`，在副本上操作；
2. 在支持重绘的工具中导入，设置选区与羽化（几毫秒到几十毫秒，视工具而定）；
3. 写**只描述选区目标**的新提示词，例如「a single clean snare fill, no cymbal wash」；不要把全曲提示整段粘进去；
4. 一次生成 2–4 个候选，保持选区外内容不变；
5. 逐个检查选区边缘：有无突然断句、混响被切断、噪声底变化、拍点偏移；
6. 保存通过的版本和对应参数，保留原文件以便回退。

### 3. 如果模型不支持局部重绘

- 用 DAW 按小节切出问题段，单独重生成同 BPM/调性的短段，再交叉淡化拼回；
- 人声可用分轨工具分离后单独替换（第 6、7 课）；
- 不要用「整首重新生成」假装局部返修，除非旧版本本来就不可用。

## 六、记录、对比与授权边界

每次生成至少记录：

```
run_id：
通道：text / reference / continuation / inpainting
模型与 revision，或平台与模型名：
提示词 / 负向提示（若有）：
参考文件与维度、授权来源：
选区与重叠区（续写/重绘）：
时长、步数、种子、引导系数、采样率：
显存/耗时（本地）或费用（云端）：
输出文件路径：
听感与边界检查结论：
```

- 用参考音频生成的输出可能包含原素材的旋律、音色或声音特征；不要因为「模型重新生成过」就认为与原素材无关。
- 不要用未授权的人声做参考或声音克隆；不要生成冒充真实艺人的「新歌」。
- 云端平台对参考音频、上传素材和输出的条款按第 3、13 课核对并记录日期。

## 本课验收

- [ ] 我能为「整体方向 / 某段问题 / 需要更长 / 参考某一维度」选对生成通道；
- [ ] 我用同一 brief 跑过至少一组只改一个变量的候选，并记录了结果；
- [ ] 我至少完成一次续写或分段拼接，并检查了速度、拍点、接缝点击和尾音；
- [ ] 我至少完成一次局部重绘，选区内修好且边界项逐项通过；
- [ ] 我在记录中写清了参考音频的授权来源和参考维度；
- [ ] 我没有用未授权参考或声音克隆，也没有把「重生成」当成自动清除权利风险。

下一课专门处理人声：歌词怎么排、发音怎么核、换气与咬字怎么听，以及哪些导出才算「可编辑」。

返回[栏目目录](../lab-index/)；上一课：[第 4 课 · 可执行 brief](../lab-l04-executable-brief/)。

## 续写与重绘的和声锚点

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "progression", "key": "C4", "degrees": ["I", "IV", "V", "I"], "beat": 0.85, "label": "C 大调 I–IV–V–I", "label_en": "C major I–IV–V–I", "hint": "浏览器合成示意；续写或局部重绘前先固定和声锚点，再检查入口与出口是否接上。", "hint_en": "Browser-synthesised illustration; fix harmonic anchors before continuation or inpainting and check entry and exit."}
```

:::

::: en

The same model can be far more or less controllable depending on the input channel. A text prompt is great for finding direction and atmosphere; a melody constrains pitch movement; continuation extends a 15-second idea to 60 seconds; local inpainting lets you rescue a track that is 90% right. This lesson explains these channels and gives a generation workflow that does not waste candidates.

> Version note: support for reference audio, melody conditioning, continuation and inpainting differs by model, and interfaces change quickly. This lesson covers the task method and checkpoints; exact buttons, parameter names and maximum durations follow the current official README and model card.

## Learning goals

- Choose the right channel for changing text, notes, atmosphere or one time region;
- Design small comparable candidate batches from one brief;
- Continue and assemble clips without tempo drift, misplaced beats or timbre jumps;
- Repair only the problem region with inpainting and check its boundaries;
- Recognise licensing, similarity and provenance risks from references and inpainting.

## Prerequisites

- Lesson 4 complete, with a brief and section timeline;
- Lesson 2 benchmark workflow complete; you know your model's supported inputs and limits;
- Create `20-runs/GEN-LOG.md` or reuse `BENCHMARKS.csv`.

## 1. What the four input channels solve

| Channel | What you give | Good for | Not good for | Common mistake |
|---|---|---|---|---|
| Text-to-music | Text prompt, section/style tags | Finding direction, atmosphere beds, short clips, loops | Second-level arrangement, full long-form arc | Stacking adjectives instead of structure |
| Reference audio (audio / melody / style) | An audio clip or melody condition | Constraining melody, groove, timbre/mood, cover or arrangement direction | Exact chords/instrumentation; guaranteed non-similarity | Referencing every dimension and getting a copy |
| Continuation / extension | Existing clip + direction or duration | Extending an approved short clip or outro | Fixing errors inside the existing clip | No overlap or seam listening |
| Local inpainting / audio edit | Original audio + time selection + new prompt | Fixing 2–8 seconds of breakage, timing, missing phrase, transition | Rewriting overall style or repairing global structure | Selection too short/narrow for context |

Decision order:

1. **Wrong overall direction?** Change seed or text and regenerate a batch; do not inpaint first.
2. **Problem at one timestamp?** Check inpainting support; if unsupported, regenerate that section and splice.
3. **Need something longer?** Continue or generate in sections; approve each section, do not trust one long prompt.
4. **Need "like a reference"?** Keep one reference dimension (e.g. drum groove or electric-piano timbre) and confirm the reference is authorised.

## 2. Text-to-music: turn the brief into an executable prompt

### 1. Prompt layers

```
[Use and scene] 30-second warm lo-fi brand cue, loopable feel
[Main voices] brushed drums, upright bass, mellow electric piano
[Rhythm/tempo] 88 BPM, 4/4, relaxed swing
[Mood/energy] calm and intimate, subtle lift in the second half
[Production] tape saturation, soft room reverb, no harsh highs
```

Models differ in preference for natural language vs short tags. **Never change the brief's hard constraints to please a model**; change only the wording and record which version worked.

### 2. Generation matrix: one variable at a time

| Group | Model | Prompt change | Duration | Seed | Purpose |
|---|---|---|---|---|---|
| A1–A3 | Same model | Original prompt | 15 s | Fixed (if supported) | Model stability |
| B1–B3 | Same model | Change only instrumentation words | 15 s | Same | Does instrumentation follow? |
| C1–C3 | Other model | Original prompt | 15 s | Same | Same-brief comparison |

Change one factor per batch and keep 3–6 candidates. Start short; add duration or steps after direction is confirmed. **Do not change 20 variables at once** or you cannot tell what worked.

### 3. When to stop

Stop the batch and move to editing or rewriting the brief when:

- All candidates miss a required P0 element (instrument, groove): prompt or model capability mismatch;
- Two consecutive candidates share a structural failure (e.g. abrupt ending after 8 seconds): switch to sections or continuation;
- One candidate passes P0 and only timbre/detail preferences remain: go to Lessons 7–9 instead of rolling more dice.

## 3. Reference audio: state what you are referencing

Reference audio is a condition, not "make an identical song". Break it down in `GEN-LOG.md`:

```
Reference file:
Licence/source:
Reference dimensions (main 1–2 only): groove / timbre / room / mood / melodic contour / vocal delivery
Dimensions NOT referenced:
Use mode (local melody condition / cloud style reference / ear analysis only):
Cloud upload allowed:
Post-generation similarity check (melody, harmony, timbre):
```

- **Melody conditioning**: good for keeping your own hummed melody as an instrumental version. Confirm the melody is original or licensed; check the result against existing works.
- **Timbre/style reference**: best for instrumentation, space and groove. Never use a living artist's voice, delivery or signature passage for vocal cloning.
- **Groove reference**: BPM analysis can be wrong; mark tempo or a bar grid first and check beats/accents afterwards.
- Cloud platforms may retain or review uploads. Mark confidential, unauthorised or real-voice files red per Lesson 3 and do not upload.

## 4. Continuation and long form: build section by section

Short-clip models usually handle 10–30 seconds well (check the model card). For 60 seconds or more:

### 1. Generate in sections

1. Split the Lesson 4 timeline into 15–20 second sections, each with a function and energy;
2. Generate and approve the first section before the next;
3. The next section can use text only, or the last 2–4 seconds of the previous section as context where audio prompt/continuation is supported;
4. Keep every raw output; never overwrite the previous version.

### 2. Overlap and seams in continuation

- **Keep an overlap**: 1–2 bars between sections makes beat alignment and crossfades easiest; exact limits depend on the model.
- **Align tempo**: continuation may drift slightly. Put both sections in one project, use a click, and check bars 1, 5 and 9.
- **Phase and low end**: use equal-power or short fades in the overlap. Overlapping bass can cancel or thicken; consider crossover treatment or entering on a weak beat.
- **Tails**: do not hard-cut reverb; keep 0.5–2 seconds and fade naturally in the overlap.

### 3. Seam acceptance

- [ ] Continuous playback shows no tempo drift, misplaced downbeat, level jump or doubled echo;
- [ ] No visible click/pop at the waveform seam;
- [ ] Timbre, reverb space and low-end weight are close across the seam;
- [ ] Two seconds either side of the seam checked on headphones and phone speaker.

## 5. Local inpainting: repair one region only

Inpainting/audio editing fixes short issues such as a mis-timed drum hit, a crack, a missing lyric or a two-second transition.

### 1. Selection rules

- **Keep context**: leave at least 0.5–1 second (or one bar) on each side; too narrow and the model lacks context.
- **Cut on musical units**: bars, beats or phrase boundaries, never mid-note or mid-reverb-tail.
- **Structure before detail**: if harmony or groove is wrong for a whole section, regenerate that section; inpaint only when the rest is worth keeping.
- **One issue per pass**: do not change "lyrics, timing and timbre" together; save a version after each pass.

### 2. Generic inpainting steps

1. Duplicate the original as `v01` and work on the copy;
2. Import into a tool that supports inpainting; set selection and feather (milliseconds to tens of milliseconds, tool-dependent);
3. Write a prompt that describes **only the selected target**, e.g. "a single clean snare fill, no cymbal wash"; do not paste the whole-track prompt;
4. Generate 2–4 candidates with everything outside the selection unchanged;
5. Check each edge: cut-off phrase, chopped reverb, changed noise floor, shifted beat;
6. Keep the passing version and settings, and keep the original for rollback.

### 3. If the model lacks inpainting

- Cut the problem bars in a DAW, regenerate a matching-tempo/key clip, crossfade it back;
- Separate and replace vocals with stem tools (Lessons 6 and 7);
- Do not call full regeneration "local repair" unless the previous version was unusable anyway.

## 6. Records, comparison and licence boundaries

Log every generation:

```
run_id:
Channel: text / reference / continuation / inpainting
Model and revision, or platform and model name:
Prompt / negative prompt (if any):
Reference file, dimensions and licence source:
Selection and overlap (continuation/inpainting):
Duration, steps, seed, guidance, sample rate:
VRAM/time (local) or cost (cloud):
Output path:
Listening and boundary check result:
```

- Outputs generated from reference audio can carry melody, timbre or voice features of the source; do not assume "regenerated" means unrelated.
- Never use unauthorised voices for reference or cloning; never create a fake "new song" by a real artist.
- Check cloud terms for uploaded references and outputs under Lessons 3 and 13, and record the date.

## Self-check

- [ ] I can choose the right channel for overall direction / one region / more length / one reference dimension;
- [ ] I ran at least one single-variable candidate batch from one brief and logged it;
- [ ] I completed one continuation or section splice and checked tempo, beats, clicks and tails;
- [ ] I completed one local inpaint with a clean interior and passing boundary checks;
- [ ] My log records the reference licence source and dimensions;
- [ ] I used no unauthorised reference or voice clone and did not treat regeneration as clearing rights.

Next, focus on vocals: lyric layout, pronunciation checks, phrasing and breath, and which exports count as editable.

Back to [the catalogue](../lab-index/); previous: [Lesson 4 · Executable Brief](../lab-l04-executable-brief/).

## Harmonic anchors for continuation

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "progression", "key": "C4", "degrees": ["I", "IV", "V", "I"], "beat": 0.85, "label": "C 大调 I–IV–V–I", "label_en": "C major I–IV–V–I", "hint": "浏览器合成示意；续写或局部重绘前先固定和声锚点，再检查入口与出口是否接上。", "hint_en": "Browser-synthesised illustration; fix harmonic anchors before continuation or inpainting and check entry and exit."}
```

:::

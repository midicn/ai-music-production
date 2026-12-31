---
id: "lab-l09-mix-master-delivery"
site: "ai"
cat: "COURSE"
title: "第 9 课 · 混音、母带、响度与交付格式"
title_en: "Lesson 9 · Mixing, Mastering, Loudness and Delivery Formats"
summary: "从分轨到可交付母带：先平衡后效果，按标准测响度与真峰值，按用途导出质检。"
summary_en: "From stems to deliverable master: balance before effects, measure loudness and true peak, export by use and check."
level: "page"
tags: ["课程", "混音", "母带", "响度", "交付格式"]
tags_en: ["course", "mixing", "mastering", "loudness", "delivery formats"]
alias: ["AI 音乐实验室第 9 课", "混音母带", "响度", "lab l09"]
order: 110
links: []
sources:
  - https://www.itu.int/rec/R-REC-BS.1770/en
  - https://tech.ebu.ch/publications/r128
  - https://www.ableton.com/en/manual/
  - https://www.reaper.fm/userguide.php
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

混音是让声部彼此听得见，母带是让成品在目标播放环境里稳定、达到交付规格。AI 生成轨常常自带压缩、响度和染色，这会让后期更难判断：听起来「很响」不等于动态好，也不等于在手机上清楚。本课给你一条可重复的检查和操作顺序。

## 学习目标

- 按「电平 → 声像 → 滤波/均衡 → 动态 → 空间 → 自动化」做一版平衡的混音；
- 理解 LUFS、真峰值（dBTP）和平台响度归一的基本关系，不靠响度冒充质量；
- 做一版保守母带，并按用途导出 24-bit WAV、预览 MP3/AAC 与伴奏/分轨；
- 用交付清单检查格式、电平、单声道、相位、命名、元数据与授权说明。

## 前置条件

- 完成第 8 课，有一个能正常播放、无未处理爆音的 DAW 工程；
- DAW 带有一个响度表（LUFS/短时/综合/真峰值）和基础均衡、压缩、限幅插件；
- 选好至少一条合法来源的参考曲（只用于混音/响度对比，不作为旋律模板）。

## 一、混音顺序：先解决大问题，再修小问题

### 1. 增益与平衡（先单声道，再立体声）

- 把所有推子拉下，逐轨推起：先鼓/节奏，再贝斯，后人声/主旋律，最后和声与装饰；
- 先切到单声道调平衡：左右声道不能互相帮忙时还能听清主次，再回立体声微调；
- 看总线表：混音阶段留 3–6 dB 峰值余量，不要一上来把混音推到 0 dBFS；
- 如果 AI 原始轨已经非常响或已经限幅，先把它的电平拉低 3–6 dB，再判断是否真的动态被压死。

### 2. 修边与均衡：先减再加

- 非低频声部（人声、吉他、pad 等）按需高通，去掉无用低频，让低频留给底鼓和贝斯；
- 找浑浊：常见在 200–400 Hz 一带堆叠，先扫频找到最闷的点小幅衰减；
- 找刺耳：2–5 kHz 让声部突出，但过多会累；齿音常在 5–9 kHz，用动态均衡或去齿音器轻处理；
- 低频冲突：贝斯与底鼓分工（一个负责 sub，一个负责中低频撞击），必要时侧链压缩少量；
- **每次 EQ 不要超过必要幅度**；如果某个音色怎么调都不对，回到第 7 课换分轨或重生成。

### 3. 动态与空间

- **压缩**：先问「哪个动态问题要修？」不够稳、太跳、需要更靠前；慢启动保留瞬态，快释放注意抽吸；
- **并行压缩**：想增加密度又不想压扁瞬态时，轻微混入并行压缩轨；
- **混响/延迟**：优先用发送轨（send）共享空间，而不是每轨各放一个；人声清楚优先，长混响会吃掉歌词；
- **自动化**：段落之间用音量自动化抬升/回落，比全程硬压自然；副歌前减少混响、进副歌再打开空间。

### 4. 混音自检

- [ ] 手机外放还能听清人声/主旋律吗？
- [ ] 耳机里低频是否浑、齿音是否刺？
- [ ] 单声道有没有明显抵消或主次颠倒？
- [ ] 整曲有没有某个段落电平明显跳变或持续疲劳？
- [ ] 与参考曲在**相同 RMS/LUFS 附近**对照，差距是音色、空间还是动态？

> 对比参考曲前先把参考曲降到与自己的混音接近的响度，否则更响的一方总显得更好听。

## 二、响度与真峰值：读表，不猜

| 指标 | 含义 | 交付时怎么用 |
|---|---|---|
| 综合响度（Integrated LUFS） | 整首歌按标准加权的平均响度 | 对齐平台/客户目标；流媒体常见目标约在 −14 LUFS 附近，但各平台不同，以当前官方说明为准 |
| 短时/瞬时响度 | 3 秒/400 ms 窗口响度 | 看段落是否忽大忽小，避免副歌爆冲 |
| 真峰值（True Peak，dBTP） | 采样点之间的重建峰值 | 防止编码后削波；交付母带通常留 −1 dBTP 左右余量，有损编码尤其注意 |
| 响度范围（LRA） | 动态跨度 | 不是越高越好；太窄说明压死，太宽可能听感跳 |

建议工作流：

1. **先定用途**：流媒体发行、视频配乐、游戏循环、影视交付的响度目标不同；向客户要技术规格，而不是套一个万能值；
2. **母带单独建工程**：把混音打印为 24-bit WAV（峰值约 −6 到 −3 dBFS），导入母带工程，不直接在混音轨上盲目叠限幅；
3. **母带处理顺序**：轻微均衡修正 → 温和总线压缩（可选）→ 响度提升 → 真峰值限幅；每一步 A/B 并看表；
4. **不要为了响度牺牲一切**：限幅超过 3–4 dB 持续工作时，先回去改善混音平衡，而不是硬推；
5. **编码后复检**：导出 MP3/AAC 后重新测量并试听，尤其检查真峰值是否过线与齿音是否变刺。

## 三、交付矩阵：不同用途不同文件

| 交付物 | 格式与规格 | 用途 |
|---|---|---|
| 主母带 | WAV PCM 24-bit，44.1 kHz 或 48 kHz（按交付要求） | 发行、视频/游戏母版、存档 |
| 流媒体/通用预览 | WAV 16-bit 或 FLAC；MP3 320 kbps / AAC 256 kbps 仅在要求时 | 试听、审片 |
| 无人声版 | 同主母带规格，来自同一混音 | 广告/视频替代、KTV、同步授权 |
| 分轨 | 原始分轨或经说明的分离轨，统一采样率、位深、起点一致 | 混音、重混、后续制作 |
| 短切版 | 30s / 15s / 6s，带清楚淡入淡出与尾音 | 广告、短视频、片头 |
| 工程包 | DAW 工程 + 素材 + 授权记录 + `SESSION-README.md` | 客户交接、长期维护 |

导出规则：

- **统一采样率与位深**，不要在交付时才发现 44.1k/48k 混乱；导出后逐一用播放器/音频分析工具打开验证；
- **不重采样来回转**：从母带工程一次导出目标格式；MP3/AAC 仅作为派生预览，不替代母带；
- **16-bit 才考虑 dither**（若有相关设置）；24-bit 交付不需要为了「听起来更好」额外处理；
- **命名清楚**：`项目_用途_版本_规格_日期`，例如 `ad30_master_v03_48k24.wav`；
- **保留无处理的混音打印**（mix print），将来改母带目标时不用重混。

## 四、交付前终检：十项逐条过

```
项目/版本：
主母带文件与规格：
综合响度（LUFS） / 真峰值（dBTP）：
参考目标与来源：
是否削波/爆音：
开头与结尾是否完整（无截断、无多余静音）：
单声道/手机/耳机检查：
伴奏、分轨、短切版是否齐全且起点一致：
文件名与版本：
素材授权/模型许可/署名披露文件：
```

再加三项实际操作：

1. **完整播一遍**：从头到尾不跳段，记录任何突兀点；
2. **随机位置抽查**：开头 5 秒、每段交界、最后 5 秒；
3. **换设备检查**：至少手机外放 + 一副耳机；有条件的用车载/音箱再听。

## 五、常见误区

- **响度越高越好**：平台会做响度归一，过推只会损失瞬态和清晰度。
- **母带能救混音**：母带只做微调；人声被盖住、低频糊成一团，应回混音解决。
- **只看波峰表**：数字不过 0 dBFS 不代表编码后真峰值不过线；看 dBTP。
- **直接交付平台导出的压缩文件**：它是预览，不是你的母带；归档必须留无损。
- **忽略授权与元数据**：交付包里要有模型/素材清单、署名披露和客户约定；第 13–14 课会系统讲。

## 本课验收

- [ ] 我按增益→声像→均衡→动态→空间→自动化的顺序完成了一版混音，并保留混音打印；
- [ ] 我在手机外放、耳机和单声道下检查过，人声/主旋律清楚且无明显低频抵消；
- [ ] 我读懂了自己母带的综合 LUFS 与真峰值，并按用途（而非盲目追响）设定目标；
- [ ] 我导出了主母带、至少一个短切或伴奏版本与预览格式，规格和命名清晰；
- [ ] 我完整播放过成品，并完成十项交付终检；
- [ ] 我保留了素材来源、模型许可与署名披露备注，没有把压缩预览当母带。

下一课横向拉通：面对歌曲小样、纯音乐、人声、影视、游戏、音效、分轨与修复，怎样按任务选择模型，而不是按热度。

返回[栏目目录](../lab-index/)；上一课：[第 8 课 · DAW 与编曲补完](../lab-l08-daw-midi-arrangement/)。

## 母带前后的和声留白

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "progression", "key": "C4", "degrees": ["I", "V", "vi", "IV"], "beat": 0.85, "label": "C 大调 I–V–vi–IV", "label_en": "C major I–V–vi–IV", "hint": "浏览器合成示意；听循环的回落处，判断母带压缩是否把应有的动态起伏压平。", "hint_en": "Browser-synthesised illustration; hear the drop after the lift to judge whether mastering flattened the dynamics."}
```

:::

::: en

Mixing makes every part audible; mastering makes the finished track stable on target playback systems and compliant with delivery specs. AI-generated tracks often arrive already compressed, loud and coloured, which makes judgement harder: loud is not dynamic, and loud is not clear on a phone. This lesson gives a repeatable order of checks and actions.

## Learning goals

- Mix in the order level → pan → filtering/EQ → dynamics → space → automation;
- Understand LUFS, true peak (dBTP) and platform loudness normalisation without using loudness as a quality proxy;
- Make a conservative master and export 24-bit WAV, preview MP3/AAC, instrumental and stems by use;
- Run a delivery checklist over format, level, mono, phase, naming, metadata and licence notes.

## Prerequisites

- Lesson 8 complete, with a DAW session that plays cleanly with no untreated pops;
- A DAW with a loudness meter (LUFS/short-term/integrated/true peak) and basic EQ, compression and limiting;
- At least one licensed reference track for mix/loudness comparison only, never as a melodic template.

## 1. Mix order: big problems before small ones

### 1. Gain and balance (mono first, then stereo)

- Pull all faders down, bring tracks up: drums/rhythm, bass, vocal/lead, then harmonies and decoration;
- Balance in mono first so the hierarchy survives without left/right help, then refine in stereo;
- Leave 3–6 dB peak headroom on the master while mixing; never push the mix to 0 dBFS;
- If an AI track is already very loud or limited, pull it down 3–6 dB and check whether dynamics are actually crushed.

### 2. Edge cleaning and EQ: cut before boosting

- High-pass non-bass parts (vocal, guitar, pads) as needed so low end belongs to kick and bass;
- Find mud: often stacked around 200–400 Hz; sweep for the dullest spot and cut a little;
- Find harshness: 2–5 kHz brings parts forward but tires the ear; sibilance often sits at 5–9 kHz, use light dynamic EQ or de-essing;
- Low-end conflict: split roles between bass and kick (one carries sub, one carries mid-low punch); light sidechain compression if needed;
- **Keep EQ moves no larger than necessary**; if a sound never fits, go back to Lesson 7 stems or regenerate.

### 3. Dynamics and space

- **Compression**: first ask which dynamic problem you are solving (stability, jumpiness, forwardness). Slow attack keeps transients; fast release can pump;
- **Parallel compression**: add density without flattening transients by blending in a compressed copy;
- **Reverb/delay**: share one space through sends instead of one reverb per track; keep vocals intelligible, long reverb eats lyrics;
- **Automation**: lift/drop sections with volume automation instead of constant heavy compression; close the reverb before the chorus, open it on entry.

### 4. Mix self-check

- [ ] Can I still hear the vocal/lead on a phone speaker?
- [ ] Are lows muddy or sibilance harsh on headphones?
- [ ] Does mono show cancellation or reversed hierarchy?
- [ ] Does any section jump in level or fatigue the ear?
- [ ] Against the reference at **matched RMS/LUFS**, is the gap timbre, space or dynamics?

> Match the reference loudness before comparing; the louder version almost always sounds better.

## 2. Loudness and true peak: read the meter

| Metric | Meaning | How to use in delivery |
|---|---|---|
| Integrated loudness (LUFS) | Standard-weighted average over the track | Match platform/client target; streaming often sits around −14 LUFS, but platforms differ — follow current official guidance |
| Short-term/momentary loudness | 3 s / 400 ms windows | Catch sections that jump or a chorus that spikes |
| True peak (dBTP) | Reconstructed peak between samples | Prevents clipping after encoding; deliver masters with around −1 dBTP headroom, especially for lossy codecs |
| Loudness range (LRA) | Dynamic span | Not higher-is-better; too narrow is crushed, too wide can jump |

Suggested workflow:

1. **Define the use**: streaming release, video score, game loop and film delivery have different targets; ask the client for specs rather than applying one magic number;
2. **Separate mastering session**: print the mix as 24-bit WAV (peaks around −6 to −3 dBFS), import into a mastering session, do not stack limiters on the mix bus blindly;
3. **Mastering order**: subtle tonal correction → gentle bus compression (optional) → loudness gain → true-peak limiting; A/B and watch meters at each step;
4. **Do not sacrifice everything for loudness**: if the limiter works more than 3–4 dB continuously, fix the mix balance instead of pushing;
5. **Recheck after encoding**: measure and audition MP3/AAC, especially true-peak overs and harsher sibilance.

## 3. Delivery matrix: different files for different uses

| Deliverable | Format and spec | Use |
|---|---|---|
| Main master | WAV PCM 24-bit, 44.1 or 48 kHz per spec | Release, video/game master, archive |
| Streaming/preview | WAV 16-bit or FLAC; MP3 320 kbps / AAC 256 kbps only when requested | Audition, review |
| Instrumental | Same spec as main master, from the same mix | Ad/video alternative, sync licensing |
| Stems | Original or documented separated stems, same rate/depth/start point | Mixing, remixing, further production |
| Cutdowns | 30s / 15s / 6s with clean fades and tails | Ads, short video, idents |
| Project package | DAW session + media + licence notes + `SESSION-README.md` | Client handoff, long-term maintenance |

Export rules:

- **Use one sample rate and bit depth**; do not discover 44.1k/48k chaos at delivery. Open every export in a player/analyser to verify;
- **No repeated resampling**: export target formats once from the master session; MP3/AAC are derived previews, never the master;
- **Dither only for 16-bit** where applicable; 24-bit delivery does not need extra processing to "sound better";
- **Clear names**: `project_use_version_spec_date`, e.g. `ad30_master_v03_48k24.wav`;
- **Keep the untreated mix print** so changing master targets later does not require remixing.

## 4. Final delivery check: ten lines

```
Project/version:
Main master file and spec:
Integrated loudness (LUFS) / true peak (dBTP):
Reference target and source:
Any clipping/pops:
Start and end intact (no cut-off, no stray silence):
Mono/phone/headphone check:
Instrumental, stems, cutdowns complete and aligned at start:
Filenames and versions:
Asset licences/model licences/attribution disclosure:
```

Plus three actions:

1. **Play the whole track** without skipping; note every abrupt moment;
2. **Spot-check** first 5 seconds, every section boundary and last 5 seconds;
3. **Change device**: at least phone speaker + headphones; car/system if available.

## 5. Common mistakes

- **Louder is better**: platforms normalise loudness; over-pushing only costs transients and clarity.
- **Mastering saves the mix**: mastering is fine-tuning; buried vocals or muddy lows go back to the mix.
- **Only watching sample peaks**: below 0 dBFS does not guarantee no true-peak overs after encoding; read dBTP.
- **Delivering the platform's compressed export**: it is preview, not your master; archive lossless.
- **Ignoring licences and metadata**: delivery includes model/asset list, attribution and client terms; Lessons 13–14 cover this systematically.

## Self-check

- [ ] I mixed in the order gain → pan → EQ → dynamics → space → automation and kept a mix print;
- [ ] I checked phone speaker, headphones and mono: vocal/lead clear, no obvious low-end cancellation;
- [ ] I read my master's integrated LUFS and true peak and set targets by use, not by chasing loudness;
- [ ] I exported a main master, at least one cutdown or instrumental, and a preview format with clear naming;
- [ ] I played the whole result and completed the ten-line delivery check;
- [ ] I kept asset provenance, model licences and attribution notes, and did not treat a compressed preview as the master.

Next, connect everything: for song demos, instrumentals, vocals, film, games, SFX, stems and restoration, choose a model by task instead of hype.

Back to [the catalogue](../lab-index/); previous: [Lesson 8 · DAW, MIDI and Arrangement](../lab-l08-daw-midi-arrangement/).

## Harmonic space before and after mastering

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "progression", "key": "C4", "degrees": ["I", "V", "vi", "IV"], "beat": 0.85, "label": "C 大调 I–V–vi–IV", "label_en": "C major I–V–vi–IV", "hint": "浏览器合成示意；听循环的回落处，判断母带压缩是否把应有的动态起伏压平。", "hint_en": "Browser-synthesised illustration; hear the drop after the lift to judge whether mastering flattened the dynamics."}
```

:::

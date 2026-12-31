---
id: "lab-l07-stems-repair-remix"
site: "ai"
cat: "COURSE"
title: "第 7 课 · 分轨、修复、重混与局部返修"
title_en: "Lesson 7 · Stems, Restoration, Remixing and Local Repairs"
summary: "把成品拆成可控声部，判断分离质量，修复点击、噪声与错拍，决定修或重生成。"
summary_en: "Split a mix into controllable parts, judge separation, fix clicks, noise and timing, and decide repair versus regenerate."
level: "page"
tags: ["课程", "分轨", "音频修复", "重混", "Demucs"]
tags_en: ["course", "stems", "restoration", "remixing", "Demucs"]
alias: ["AI 音乐实验室第 7 课", "分轨修复", "重混", "lab l07"]
order: 108
links: []
sources:
  - https://github.com/facebookresearch/demucs
  - https://github.com/adefossez/demucs
  - https://ffmpeg.org/
  - https://www.reaper.fm/userguide.php
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

生成结果里常见的毛病不是「整首不能用」，而是「鼓不错，人声有点糊」「第 14 秒有个爆音」「贝斯太抢」。如果每次都整首重生成，既浪费时间又很难收敛。本课教你用分轨、修复与重混，把这些局部问题变成可控的后期工作。

## 学习目标

- 区分原始分轨、分离轨与多轨工程，知道它们各自能做什么；
- 用「求和残差 + 独听 + 合听」检查分轨质量，不只看试听片段；
- 掌握点击、爆音、底噪、哼声、错拍、轻微削波的修复边界；
- 用增益、滤波、平衡和局部处理做一次保守但可听的重混；
- 用决策表判断一个问题该修、该局部重绘，还是该整段重生成。

## 前置条件

- 完成第 5–6 课，有一个通过基本结构验收的 15–60 秒片段（或人声/伴奏）；
- 本地可用 Demucs 或其他分轨工具，或愿意用可信云端分离；
- 安装 FFmpeg 用于格式转换与电平检查；准备一个 DAW（Audacity 可入门，REAPER/Ableton/Logic 等更适合多轨）。

## 一、先认清三个词

- **原始分轨（original stems）**：生成或录制时就分轨保存的主唱、鼓、贝斯、伴奏等；可以独立编辑，音频信息最完整。
- **分离轨（separated stems）**：用分轨模型从混合成品里「拆」出来的轨道。拆得再好也会残留串音（bleed）和伪影（artefact），不是原始信息。
- **多轨工程（multitrack session）**：DAW 里的轨道、片段、自动化、插件和版本。它可以组织前两者，但分离轨进入工程后不会自动变成原始分轨。

> 许可提醒：Demucs 的代码是 MIT，但「权重是否受训练数据条款影响」需要单独核对模型卡与数据说明（例如 Demucs 权重常与 MUSDB 等研究数据训练相关）。商业项目不要只看代码 LICENSE 就认为全部清白；本课不构成法律意见。

## 二、分离前：保留原件，明确目标

1. 复制混合文件为 `mix-original.wav`，只读不改；所有分离与修复在副本上做；
2. 在 `30-edit/STEM-NOTES.md` 里写：原文件、工具与版本/模型名、分离类型（4 轨/6 轨）、输出采样率、是否保留原始相位、日期；
3. 先决定你要分离来做什么：
   - 只要伴奏唱段/人声？→ 人声分离；
   - 做混音返修？→ 4 轨或更多；
   - 只为了分析听感？→ 分离后检查即可，不必强求每轨干净；
   - 想要 MIDI/编曲改写？→ 分离只是第一步，后面还要第 8 课的记谱/编辑。

## 三、分轨质量检查：四个动作

### 1. 求和残差检查

把各分离轨按原音量相加，与原始混合比较；在 DAW 里复制原轨并做极性反转（invert polarity），与求和轨相加，理论上应接近抵消。听残差里剩什么：鼓瞬态、人声齿音、混响尾巴。残差越大，说明分离损失越多；保留原始混合作为对照。

### 2. 独听（solo）检查

逐轨单独听 10–15 秒，重点听：

- **人声轨**：齿音是否过亮、辅音是否被吃掉、是否夹带鼓点/贝斯串音；
- **鼓轨**：镲片是否发糊、底鼓是否被抽走低频、瞬态是否变薄；
- **贝斯轨**：低频是否被切碎、是否有中频空洞、是否与人声串音；
- **其他轨（other）**：是否残留人声、吉他/键盘是否飘忽、是否有分离产生的环状伪影。

### 3. 合听与相位检查

四轨恢复原音量合听，A/B 原混合；检查低频是否变薄/变浑、空间感是否变窄、瞬态是否变软。把单声道监听打开，确认没有明显抵消。

### 4. 留下「分离质量结论」

```
原始文件：
分离工具/版本/模型：
轨道列表：
最佳可用轨：        （如 drums 4/5，other 3/5）
需谨慎使用轨：      （如 vocals 有 2–3 kHz 齿音增强）
明显串音/伪影：
是否适合继续重混：是 / 仅做局部参考 / 不建议
```

## 四、修复工具箱：先诊断，再动手

| 问题 | 先怎么确认 | 保守处理 | 什么时候别修、去重生成 |
|---|---|---|---|
| 单点点击/爆音 | 放大波形找突然的极窄尖峰 | 短选区 + 1–5 ms 淡化/插值；频谱修复工具局部去掉 | 连续多处损坏或整段削波 |
| 咔嗒/爆裂 | 听感像噼啪声，随内容出现 | 降咔嗒（declick）轻量处理，保留瞬态 | 底噪已覆盖主要频段 |
| 持续底噪/嘶声 | 独听空白处 + 频谱查看 | 轻量降噪（少量 dB 起步），分阶段对比 | 降噪需要很重，导致人声变「水下」 |
| 50/60 Hz 哼声 | 频谱出现窄线及谐波 | 窄陷波去除基频与谐波，边听边扫 | 哼声随音高变化或来自原始合成音色 |
| 轻微削波 | 波形顶端被削平，偶发失真 | 适度修复（declip），降低增益重查 | 大面积削波，信息无法恢复 |
| 错拍/丢拍 | 节拍器下某拍明显偏前/后 | DAW 切片移动、时间拉伸（小范围） | 全段速度漂移，应分段重生成 |
| 音高校准 | 人声或旋律乐器跑音 | 局部音高微调，保留颤音 | 整段音高错乱，应重生成 |
| 一首音量不均 | 段落间跳动 | 增益自动化、压缩（轻） | 削波或严重压缩导致动态死掉 |

通用原则：

1. **先复制再编辑**：每一步保存新版本，`v01 → v02`，不覆盖原始；
2. **少量多次**：降噪/修复插件从最小参数开始，A/B 切换检查是否损伤瞬态与混响尾巴；
3. **先修复后混音**：点击、爆音、错拍先解决，再调平衡与效果；否则混音只会掩盖问题；
4. **不要用母带压掉问题**：压缩/限幅会放大修复痕迹，问题段先处理干净。

## 五、局部返修：修、重绘还是重生成？

先定位问题范围，再按影响面选择：

| 范围 | 优先动作 | 理由 |
|---|---|---|
| 单个点击/短爆音 | 频谱修复或短淡化 | 保留 99% 上下文，几秒完成 |
| 一小节内错拍/缺鼓 | 切片移动或局部重绘 1–2 小节 | 避免影响其他段 |
| 一句歌词发音/音准问题 | 人声分轨后局部重绘或单句替换 | 保持段落连贯 |
| 整段和声/节奏型不成立 | 重生成该段（第 5 课） | 后期很难把错结构修对 |
| 全局音色/风格不对 | 回 brief 改提示或换模型重生成 | 修局部无法改变整体方向 |
| 授权/来源有问题 | 不修，停用并替换素材 | 技术修复不能消除权利风险 |

**经验规则**：如果问题涉及的时长超过该段的一半，或需要同时改旋律、节奏、音色，重生成通常比修补便宜。

## 六、重混：从「能听」到「平衡」

拿到分离轨或原始分轨后，先做一版保守混音：

1. **校准增益**：先拉低所有轨，逐个推到合理工作电平；总输出留 3–6 dB 余量，别一上来就撞限幅器；
2. **先修边**：高通掉非低频声部（贝斯/底鼓保留低频；人声/吉他按需高通，以听感为准），清掉明显串音频段；
3. **先平衡再效果**：先只调音量，找到人声/主旋律与鼓、贝斯的相对关系；再考虑压缩、均衡和混响；
4. **低频单声道**：检查低频相位，避免左右低频互相抵消；在耳机、手机外放和单声道分别听；
5. **A/B 原版**：每次调完都对照原始混合，确认是改善而不是只换了味道；
6. **人声清楚优先**：有歌词的项目先保证人声可懂，再追求氛围和响度（第 9 课会详细讲母带与响度）。

如果分离轨的串音/伪影在合听后明显，宁可减少处理量、保留原混合作参照；不要用重度 EQ 和激励器去掩盖分离瑕疵。

## 七、记录与授权

每次分离/修复/重混在 `STEM-NOTES.md` 写清：

```
输入文件与哈希：
工具/模型/版本：
输出轨道：
修复步骤与参数（从轻到重）：
A/B 结论：
保留版本：v01 / v02 / ...
授权提示：原素材权利、模型许可、训练数据说明（如有）
```

- 分离不改变原作品的权利归属：你拆了别人的歌，不会因此获得原曲的使用权。
- 输出用于商业发布前，逐项核对原素材、分离模型权重和平台条款；涉及真人声音的，确认声音同意范围。

## 本课验收

- [ ] 我保留了未修改的原始混合，并把所有分离/修复版本分别命名；
- [ ] 我完成了至少一次求和残差检查、独听检查与合听 A/B；
- [ ] 我在记录里写清了哪些轨可用、哪些轨有串音/伪影；
- [ ] 我修掉至少一个局部问题（点击、错拍、底噪或音准），并保留了修复前后对比；
- [ ] 我能依据影响范围判断「修 / 局部重绘 / 重生成」，没有用重度处理掩盖结构问题；
- [ ] 我核对了分离工具代码与权重的许可差异，没有把分离轨当原始素材权利证明。

下一课把这些轨道真正放进 DAW：对齐、剪辑、MIDI 编辑和编曲补完，让生成片段变成可继续创作、可交接的工程。

返回[栏目目录](../lab-index/)；上一课：[第 6 课 · 人声与可编辑导出](../lab-l06-vocals-lyrics-editability/)。

## 分轨相加的和声核对

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "chord", "root": "C4", "quality": "maj7", "label": "C 大七和弦", "label_en": "C major seventh chord", "hint": "浏览器合成示意；先听完整和弦，再分解检查分轨相加后内声部是否被抵消或遮蔽。", "hint_en": "Browser-synthesised illustration; hear the full chord, then arpeggiate to check whether the stem sum cancels inner voices."}
```

:::

::: en

The usual problem with generated audio is not "the whole track is unusable" but "the drums are good, the vocal is blurry", "there is a pop at 14 seconds" or "the bass is too forward". Regenerating everything each time wastes time and rarely converges. This lesson turns local problems into controllable post-production.

## Learning goals

- Distinguish original stems, separated stems and multitrack sessions and what each can do;
- Check stem quality with sum/residual, solo and combined listening, not one short demo;
- Know the boundaries of repairing clicks, pops, noise, hum, timing and mild clipping;
- Do a conservative, listenable remix with gain, filtering, balance and local processing;
- Use a decision table to repair, inpaint or regenerate a section.

## Prerequisites

- Lessons 5–6 complete, with a 15–60 second clip (or vocal/backing) that passes basic structure checks;
- Local Demucs or another separator available, or a trustworthy cloud separation service;
- FFmpeg for format conversion and level checks; a DAW (Audacity to start; REAPER/Ableton/Logic for multitrack).

## 1. Three terms first

- **Original stems**: vocal, drums, bass, backing saved separately at generation/recording time; fully editable and most complete.
- **Separated stems**: tracks extracted from a mixed master by a separation model. Even good separation leaves bleed and artefacts; it is not original information.
- **Multitrack session**: tracks, clips, automation, plug-ins and versions in a DAW. It can organise the first two, but importing separated stems does not make them original stems.

> Licence note: Demucs code is MIT, but whether weights are affected by training-data terms must be checked separately against the model card and dataset notes (Demucs weights are commonly associated with research data such as MUSDB). For commercial work do not assume the code LICENSE clears everything; this is not legal advice.

## 2. Before separation: keep the original, define the goal

1. Copy the mix to `mix-original.wav`, read-only; separate and repair copies only;
2. In `30-edit/STEM-NOTES.md` write: source file, tool and version/model, separation type (4/6 stems), sample rate, phase handling, date;
3. Decide why you are separating:
   - Just need vocal/backing? → vocal separation;
   - Remix repairs? → 4 or more stems;
   - Analysis only? → inspect and move on, no need for perfect stems;
   - MIDI/arrangement rewrite? → separation is only step one; notation/editing is Lesson 8.

## 3. Stem quality: four checks

### 1. Sum and residual

Sum the stems at original gains and compare with the original mix. In a DAW, duplicate the original, invert polarity, and sum with the reconstruction; the difference should approach silence. Listen to the residual: drum transients, vocal sibilance, reverb tails. More residual means more lost information; keep the original mix as reference.

### 2. Solo checks

Listen to 10–15 seconds per stem:

- **Vocals**: overly bright sibilance, eaten consonants, drum/bass bleed;
- **Drums**: blurred cymbals, missing kick low end, thinned transients;
- **Bass**: chopped low end, midrange holes, vocal bleed;
- **Other**: leftover vocals, unstable guitars/keys, ring-like separation artefacts.

### 3. Combined and phase checks

Restore original gains and A/B against the mix: thinner or muddier lows, narrower space, softer transients. Switch to mono and check for obvious cancellation.

### 4. Write a separation verdict

```
Source file:
Tool/version/model:
Tracks:
Best usable tracks:      (e.g. drums 4/5, other 3/5)
Use with care:           (e.g. vocals boosted at 2–3 kHz sibilance)
Obvious bleed/artefacts:
Fit for remixing: yes / reference only / not recommended
```

## 4. Repair toolkit: diagnose before touching

| Problem | How to confirm | Conservative fix | When not to fix — regenerate |
|---|---|---|---|
| Single click/pop | Zoom waveform for an ultra-narrow spike | Tiny selection + 1–5 ms fade/interpolation; local spectral repair | Multiple/continuous damage or whole-section clipping |
| Crackle | Crackling that follows content | Light declick, preserve transients | Noise already covers the band |
| Constant hiss/noise | Solo silence + spectrum view | Light denoise (start with a few dB), compare in stages | Heavy denoise leaves vocals "underwater" |
| 50/60 Hz hum | Narrow spectral lines and harmonics | Narrow notches at fundamental and harmonics, sweep by ear | Hum tracks pitch or is part of the synth timbre |
| Mild clipping | Flat-topped waveform, occasional distortion | Moderate declip and lower gain, recheck | Large clipped areas; information is gone |
| Off-beat/missing beat | One beat early/late under a click | Slice and nudge, small time-stretch | Whole-section tempo drift → regenerate sections |
| Pitch correction | Vocal or lead drifts off pitch | Local fine correction, preserve vibrato | Section-wide wrong pitch → regenerate |
| Uneven loudness | Jumps between sections | Gain automation, light compression | Clipping or crushed dynamics |

Principles:

1. **Copy before editing**: save every step `v01 → v02`; never overwrite the original;
2. **Small changes, many passes**: start repair plug-ins at minimum and A/B for transients and reverb tails;
3. **Repair before mixing**: fix clicks, pops and timing before balance and effects; mixing otherwise hides them;
4. **Do not compress problems away**: compression/limiting exaggerates repair artefacts; clean the section first.

## 5. Local repair: fix, inpaint or regenerate?

| Scope | First action | Why |
|---|---|---|
| Single click/pop | Spectral repair or short fade | Keeps 99% context; seconds to do |
| One bar off-beat/missing hit | Slice/nudge or inpaint 1–2 bars | Localised |
| One lyric line/pronunciation | Separate vocal + local inpaint/single-line replace | Preserves flow |
| Whole section's harmony/groove wrong | Regenerate that section (Lesson 5) | Post cannot fix wrong structure |
| Global timbre/style wrong | Rewrite brief or change model | Local edits cannot change direction |
| Licence/provenance problem | Do not fix; stop and replace | Technical repair cannot clear rights |

**Rule of thumb**: if the problem covers more than half the section, or needs simultaneous melody, timing and timbre changes, regeneration is cheaper than repair.

## 6. Remix: from "listenable" to "balanced"

With original or separated stems, start conservative:

1. **Gain staging**: pull all tracks down, bring each up to a sensible working level; leave 3–6 dB headroom on the master, never slam the limiter;
2. **Clean edges first**: high-pass non-bass parts (keep bass/kick low end; high-pass vocal/guitar as taste requires), trim obvious bleed bands;
3. **Balance before effects**: adjust volumes only to find the vocal/lead vs drums/bass relationship; then compression, EQ and reverb;
4. **Mono low end**: check low-frequency phase; avoid left/right cancellation; listen on headphones, phone speaker and mono;
5. **A/B against the original**: after each change, confirm improvement rather than mere difference;
6. **Vocal clarity first**: for lyric projects intelligibility comes before atmosphere and loudness (Lesson 9 covers mastering and loudness).

If bleed/artefacts remain obvious when summed, reduce processing and keep the original mix as reference. Do not bury separation artefacts under heavy EQ and exciters.

## 7. Records and licensing

Write in `STEM-NOTES.md` for every separation/repair/remix:

```
Input file and hash:
Tool/model/version:
Output tracks:
Repair steps and settings (light to heavy):
A/B conclusion:
Kept versions: v01 / v02 / ...
Licence notes: source rights, model licence, training-data notes (if any)
```

- Separation does not transfer rights: separating someone else's song does not grant you rights to the original.
- Before commercial release, check source assets, separator weight licence and platform terms; for real voices, confirm the scope of consent.

## Self-check

- [ ] I kept an untouched original mix and named every separated/repaired version separately;
- [ ] I completed at least one sum/residual check, solo check and combined A/B;
- [ ] My notes state which stems are usable and which have bleed/artefacts;
- [ ] I repaired at least one local issue (click, timing, noise or pitch) with before/after kept;
- [ ] I can decide repair / inpaint / regenerate by scope and did not bury structural problems under heavy processing;
- [ ] I checked code vs weight licence differences for the separator and did not treat stems as proof of source rights.

Next, bring these tracks into a DAW: alignment, editing, MIDI work and arrangement completion so generated clips become a session you can keep building and hand off.

Back to [the catalogue](../lab-index/); previous: [Lesson 6 · Vocals, Lyrics and Editable Exports](../lab-l06-vocals-lyrics-editability/).

## Checking the stem sum harmonically

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "chord", "root": "C4", "quality": "maj7", "label": "C 大七和弦", "label_en": "C major seventh chord", "hint": "浏览器合成示意；先听完整和弦，再分解检查分轨相加后内声部是否被抵消或遮蔽。", "hint_en": "Browser-synthesised illustration; hear the full chord, then arpeggiate to check whether the stem sum cancels inner voices."}
```

:::

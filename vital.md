---
id: vital
site: prod
cat: C
order: 18
title: Vital（免费波表合成）
title_en: Vital (Free Wavetable Synth)
summary: 免费的波表合成器，调制与频谱变换给得很大方。
summary_en: A free wavetable synth that gives away deep modulation and spectral warping.
level: standard
tags: [插件, 合成器, 波表, 免费]
tags_en: [plugin, synthesizer, wavetable, free]
alias: [Vital, Vital Audio, 免费波表合成器, Matt Tytel]
tool_kind: plugin
tool_vendor: Matt Tytel
tool_form: 插件
tool_platforms: [macOS, Windows, Linux]
tool_price: 免费
tool_jobs: [编曲, 声音设计, 游戏音频]
tool_verified: 2026-10-30
links:
  - "[[instrument:wavetable-synthesis]]"
  - "[[instrument:software-synth]]"
  - "[[glossary:synthesizer]]"
instances:
  - oga-000009 | 游戏《海滩》场景配乐，铺底长、变化慢，适合检验波表漂移是否自然（C1）。
  - oga-000003 | 游戏《背刺》配乐，紧张段落的低频与高频噪声层同时存在（C1）。
  - groove-000000 | 138 BPM 放克鼓组，节奏密，合成贝斯只能占中低频的一条缝（C1）。
  - groove-000010 | 80 BPM 放克循环，速度慢，长音与滑音的空间更大（C1）。
sources:
  - Vital 官方产品页的振荡器、频谱变换与授权档位说明；公开资料是主要依据。
  - 波表合成与调制矩阵的常见做法——依据来自合成惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 适用工作

- 不花钱就做出可用的合成贝斯、主奏与铺底。
- 用频谱变换把一条波表改成另一种谐波分布，得到非常规音色。
- 给游戏与短片做会呼吸的持续层，用慢速调制撑住画面。
- 把同一波表复制到多层，做微失谐的宽声部，宽度不靠立体声效果。
- 用采样振荡器读一段素材，再把它当波表来扫。
- 把同一套调制用到多轨，保持音色家族的一致性。

## 原理

振荡器读波表，波表位置可以手绘、导入或由内置表变形得到。Vital 的特色在频谱变换：在波表上做频率轴的拉伸、谐波权重的重排与相位扰动，得到用普通滤波做不到的谐波结构。三个滤波器可以串联或并联，调制矩阵把 LFO、包络、随机源与 MIDI 连到几乎任何参数上，界面用动画显示调制深度。两个频段各自扫，能得到会分叉的音色。采样振荡器读入音频后按音高重放，但它不是完整的采样器。

## 边界

- 频谱变换与多层失谐很吃 CPU，几轨铺底同时开就会顶到上限。
- 免费档不含官方预设包与部分云功能，预设生态要靠社区与自建。
- 免费档与付费档的预设不直接互换，工程交接要注明档位。
- 插件格式以官方下载页为准，Pro Tools 用户要先确认 AAX 是否提供。
- 采样振荡器只做单音重放，不能切片、不能做多重采样映射。
- 界面动画多，老机器上会拖累显示；音频线程与界面线程要分开看。

## 替代

Serum 的波表编辑与预设生态更成熟；Surge XT 同样免费且偏减法与混合合成；Pigments 的引擎更多。它适合与采样器分工：Vital 做合成层，采样器做真实乐器，混音时两边频段分开。

## 上手

先学波表位置与滤波的分工，再学频谱变换的三个轴向，最后学调制矩阵的深度控制。配合「波表合成」「软件合成器」「合成器」三篇读。

## 读者前提与学习目标

读前你需要知道振荡器、滤波器、LFO 与包络各管什么，也大致明白波表是什么；不清楚时先读这里的波表合成、软件合成器与合成器三篇。学完这篇，你应该能回答：什么时候 Vital 比 Serum、Surge XT 或 Pigments 更合适；怎么在一段铺底里验证频谱变换与调制深度是否合用；以及免费档与付费档在交接时怎么处理。文中数值都是起点或示例。

```image
{"src":"assets/images/prod-vital.svg","alt":"Vital（免费波表合成）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Vital (Free Wavetable Synth): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认插件格式与授权档位，Pro Tools 用户先确认 AAX 是否提供；免费档的预设要自己建。
2. 在空工程里载一层波表，先扫波表位置，听静态谐波怎么变。
3. 加上滤波，分清楚波表位置与滤波各自改了什么。
4. 频谱变换只动一个轴向（起点做法），听哪一段先变亮。
5. 让两个频段各自扫，做会分叉的音色，别一次把所有轴都推到底。
6. 在调制矩阵里给一个 LFO 设小深度（起点），听参数是否真的活起来。
7. 多层微失谐时核算 CPU，老机器上把音频线程与显示线程分开看。

## 具体案例

用 oga-000009（游戏《海滩》场景配乐，铺底长、变化慢）检验慢速调制是否自然，别让波表漂移听出周期。用 oga-000003（游戏《背刺》配乐，紧张段落低频与高频噪声层同时存在）试两个频段各自扫，做会分叉的音色。用 groove-000000（138 BPM 放克鼓组，节奏密）验证合成贝斯只占中低频一条缝时的滤波与频谱取舍。用 groove-000010（80 BPM 放克循环，速度慢）试长音与滑音里的调制深度。四首都在实例清单里，可逐条回放复核。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 波表位置移动 | 谐波分布改变 | 静态 A/B |
| 滤波截止降低 | 声音变暗 | 听高频余量 |
| 频谱拉伸（起点） | 某一段先变亮 | 单轴向对比 |
| 两频段分叉 | 音色出现分裂感 | 静音一层再比 |
| 调制深度加大 | 参数变化过头 | 等响 A/B |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| CPU 顶满 | 频谱变换与多层失谐 | 减层或冻结已定轨 |
| 预设找不到 | 免费档不含官方包 | 自建或找社区预设 |
| 交接后音色变了 | 免费与付费档不互换 | 在交接说明里注明档位 |
| 老机器显示卡顿 | 界面动画多 | 分开看音频线程与显示线程 |
| 采样振荡器当采样器用 | 只做单音重放 | 换真正的采样器 |
| Pro Tools 里没插件 | 未提供 AAX | 下载前先确认格式 |

## 练习与验收标准

练习一：在 oga-000009 上做一层铺底，验收：慢速调制听不出机械的周期。练习二：在 oga-000003 上做两频段分叉，验收：低频与噪声层各自可辨，合起来仍有紧张感。练习三：在 groove-000000 上做一条合成贝斯，验收：中低频那条缝里贝斯清楚，不与鼓打架。三项通过，才算把免费合成器用成可用的声部。

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C3","G3","D4","E4"],"label":"一层待变形的铺底","label_en":"A pad waiting to be warped","hint":"先听它的静态谐波，再想频谱拉伸后哪一段会变亮","hint_en":"Hear the static harmonics first, then imagine which region brightens when the spectrum is stretched"}
```

## 相关条目

进一步对照：[[instrument:wavetable-synthesis]]、[[instrument:software-synth]]、[[glossary:synthesizer]]。
:::

::: en
## Jobs it covers

- Make usable synth bass, leads and pads without spending anything.
- Reshape a wavetable's harmonic distribution with spectral warping for unconventional tones.
- Build breathing sustain layers for games and short films, held by slow modulation.
- Stack copies of one wavetable into layers with slight detune, for width without stereo effects.
- Load a piece of audio into the sample oscillator and scan it as a wavetable.
- Apply one modulation scheme across several tracks so a family of sounds stays related.

## How it works

The oscillators read wavetables whose position can be drawn, imported, or produced by morphing the built-in tables. Vital's distinguishing feature is spectral warping: stretching the frequency axis, reweighting harmonics and disturbing phase produce harmonic structures that ordinary filtering cannot reach. Three filters can run in series or parallel, and a modulation matrix connects LFOs, envelopes, random sources and MIDI to nearly every parameter, with depth shown as animation. Two bands sweeping at once produce a tone that splits apart. The sample oscillator reads audio and plays it at pitch, but it is not a full sampler.

## Limits

- Spectral warping and layered detune are CPU-hungry; a few pad tracks at once will reach the ceiling.
- The free tier excludes the official preset packs and some cloud features, so the preset ecosystem depends on the community and on your own patches.
- Presets do not transfer cleanly between the free and paid tiers, so a handover must state which tier the session used.
- Plugin formats follow the official download page, and Pro Tools users should confirm whether AAX is offered.
- The sample oscillator plays one note at a time and does not slice or map multisamples.
- The interface is animation-heavy and slows down on older machines; audio threads and display threads have to be judged separately.

## Alternatives

Serum has the more mature wavetable editor and preset ecosystem. Surge XT is also free and leans toward subtractive and hybrid synthesis. Pigments offers more engines. Vital works well beside a sampler: Vital supplies the synthetic layer, the sampler the real instruments, and the mix keeps their ranges apart.

## First three things

Learn wavetable position against filtering, then the three axes of spectral warping, then modulation depth. Read the site's pages on wavetable synthesis, software synths and the synthesizer alongside it.

## Reader prerequisites and learning goals

Before reading, you should know what an oscillator, a filter, an LFO and an envelope do, and roughly what a wavetable is. If not, read the site's pages on wavetable synthesis, software synths and the synthesizer first. By the end you should be able to answer: when Vital fits better than Serum, Surge XT or Pigments; how to verify spectral warping and modulation depth on one pad; and how to handle the free and paid tiers during a handover. All values are starting points or examples.

## Executable steps

1. Confirm plug-in formats and the licence tier first; Pro Tools users should check whether AAX is offered, and free-tier presets must be built yourself.
2. Load one wavetable layer in an empty session and sweep its position to hear how static harmonics change.
3. Add a filter and separate what wavetable position changes from what filtering changes.
4. Move only one axis of spectral warping as a starting practice and hear which region brightens first.
5. Sweep the two bands separately for a splitting tone instead of pushing every axis at once.
6. Give one LFO a small depth in the matrix as a starting point and listen for audible movement.
7. Count CPU when stacking detuned layers, and on older machines judge audio threads and display threads separately.

## Concrete cases

Use oga-000009 (a long, slowly changing beach cue) to check whether slow modulation sounds natural rather than cyclic. Use oga-000003 (a tense game cue with low end and high noise layers together) to sweep two bands separately for a splitting tone. Use groove-000000 (a dense 138 BPM funk kit) to test the filter and spectral choices when a synth bass can only occupy one slot in the low mids. Use groove-000010 (a slower 80 BPM funk loop) to try modulation depth in long notes and slides. All four tracks are in the instance list and can be replayed.

```image
{"src":"assets/images/prod-vital-en.svg","alt":"Vital（免费波表合成）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Vital (Free Wavetable Synth): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| Wavetable position moved | Harmonic distribution changes | Compare statically |
| Filter cutoff lowered | Sound darkens | Listen for remaining top end |
| Spectral stretch (starting point) | One region brightens first | Compare one axis at a time |
| Two bands split | Tone appears to break apart | Mute one layer and compare |
| Modulation depth raised | Parameters move too much | Compare at matched loudness |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| CPU saturates | Spectral warping and layered detune | Remove layers or freeze finished tracks |
| Presets are missing | Free tier excludes official packs | Build your own or use community presets |
| Tone changes on handover | Free and paid presets do not transfer | State the tier in the handover note |
| Display stutters on an old machine | Animation-heavy interface | Judge audio and display threads separately |
| Sample oscillator behaves like a sampler | It only replays one note at a time | Use a real sampler |
| No plug-in in Pro Tools | AAX not provided | Check formats before downloading |

## Exercises and acceptance criteria

Exercise one: make one pad layer on oga-000009. Pass when slow modulation has no audible cycle. Exercise two: split two bands on oga-000003. Pass when low end and noise layer stay distinct while the tension remains. Exercise three: make a synth bass on groove-000000. Pass when the bass reads in its low-mid slot without fighting the drums. All three mean the free synth is usable as a real part.

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C3","G3","D4","E4"],"label":"一层待变形的铺底","label_en":"A pad waiting to be warped","hint":"先听它的静态谐波，再想频谱拉伸后哪一段会变亮","hint_en":"Hear the static harmonics first, then imagine which region brightens when the spectrum is stretched"}
```

## Related entries

See also: [[instrument:wavetable-synthesis]], [[instrument:software-synth]], [[glossary:synthesizer]].
:::

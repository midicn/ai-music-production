---
id: izotope-rx
site: prod
cat: C
order: 16
title: RX（修复）
title_en: RX (Restoration)
summary: 频谱里直接改，噪声、嗡声与咔嗒各有对应工具。
summary_en: Edit inside the spectrogram, with a dedicated tool for noise, hum and clicks.
level: standard
tags: [插件, 修复, 降噪, 频谱编辑]
tags_en: [plugin, restoration, noise reduction, spectral editing]
alias: [RX, iZotope RX, 音频修复, spectral repair, 降噪插件]
tool_kind: plugin
tool_vendor: iZotope
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [修复, 影视配乐, 母带]
tool_verified: 2026-10-30
links:
  - "[[glossary:noise-floor]]"
  - "[[glossary:transient-shaper]]"
  - "[[glossary:phase]]"
instances:
  - thesession-022200 | 传统曲调的音符参照，不记录原演奏的弓弦摩擦（C1） | Traditional-tune notes without recorded bow friction (C1)
  - mutopia-000001 | 声乐与钢琴的谱面声部，不是待分离的混合录音（C1） | Scored voice-and-piano parts rather than a mixed recording for separation (C1)
  - essen-000009 | 民歌旋律的符号记录，不包含田野录音的环境声音（C1） | Symbolic folk-melody data without field-recording ambience (C1)
sources:
  - "https://www.izotope.com/community/blog/audio-artifacts"
  - iZotope 官方产品页的模块与独立应用说明（公开资料）。
  - 谱减降噪、去嗡与去咔嗒的常见做法，参考修复惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="RX（修复）">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">RX（修复）</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">频谱里直接改，噪声、嗡声与咔嗒各有对应工具。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">能替你做完什么</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">它怎么工作</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">哪里会坑你</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">换成什么</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">先学三件事</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">怎么听出来：参数与听感的对应</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败案例与排查</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## 能替你做完什么

RX用于分析和处理录音中的噪声、点击、失真或其他局部问题。能修到什么程度取决于原始信息和问题的重叠，不能保证把任何手机铃声、混响或缺失片段无痕去掉。先保留原件，再用代表片段验证需要的模块。

## 它怎么工作

不同模块可能使用检测、滤波、插值或学习模型，不宜都解释为从频谱中做减法。频谱选区可定位特定时频事件，但选区范围与周围可用素材影响结果。修复助手给的是处理起点，仍需核对节目类型、保留目标和实际伪影。

## 哪里会坑你

- 对同一片段保留原始、处理和差分监听版本
- 检查瞬态、语音可懂度和低电平细节
- 批处理前验证多种代表片段与异常文件
- 保存处理设置及可独立打开的最终音频
- 交接前核对使用版本、模块与许可条件

## 换成什么

用相同的困难片段比较可选工具，关注修复效果、处理时间、可撤销性与工程交接。对白、音乐母带和档案转录的保留目标不同，不应把某一品牌或固定串联方案当作所有项目的标准。

## 先学三件事

先学噪声采样与降噪量的临界点，再学频谱修复的选区，最后学去嗡与去咔嗒的顺序。配合「音频修复」「本底噪声」「瞬态」三篇读。

## 读者前提与学习目标

读前你需要知道本底噪声、瞬态与相位各是什么，也要能分辨语音可懂度被损伤与噪声被去掉的区别；如果还不熟悉修复，先读「音频修复」与「本底噪声」。学完这篇，你应该能回答：修复能到什么程度取决于什么；为什么先保留原件再验证模块；以及怎么用带噪的实际录音验证降噪临界点。文中做法都是起点或示例，不保证无痕去掉任何声音。

```image
{"src":"assets/images/prod-izotope-rx.svg","alt":"RX（修复）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for RX (Restoration): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先保留原件，建立原始、处理与差分三类监听版本，别在原轨上直接覆盖。
2. 取代表片段，用其中的噪声样本做降噪起点，逐步加大直到细节开始受损。
3. 频谱选区只框出特定时频事件，先小范围试，再扩大；选区范围与周围素材影响结果。
4. 去嗡与去咔嗒按顺序分别处理，每一步都在差分监听里核对损伤。
5. 检查瞬态、语音可懂度与低电平细节，确认没有把需要的信息一起去掉。
6. 批处理前用多种代表片段与异常文件验证，不只测一条。
7. 保存处理设置，导出可独立打开的最终音频，交接前核对版本、模块与许可条件。

## 具体案例

RX 的处理对象必须是获授权的实际录音，库里的曲目是音符参照，不含带噪录音与处理前后对比。因此这里用 thesession-022200（传统曲调的音符参照）作音高与节奏参照，确认修复不能改变音符本身；用 mutopia-000001（声乐与钢琴的谱面声部）说明它不是待分离的混合录音，别拿它练分离；用 essen-000009（民歌旋律的符号记录）说明它不含田野录音的环境声。要验证降噪临界点，请用自己的授权录音，并在差分监听里核对。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 降噪量加大 | 噪声下降、细节受损 | 切原始与差分对比 |
| 频谱选区扩大 | 影响范围变大 | 先小范围试 |
| 去嗡滤波 | 嗡声减少 | 听语音基频是否被削 |
| 去咔嗒 | 爆音消失 | 听瞬态是否还在 |
| 批处理 | 效率提高、风险也放大 | 多种片段先验证 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 修完细节也没了 | 降噪量过大 | 退回临界点，用差分监听 |
| 语音变得不清楚 | 损伤了可懂度 | 只修噪声频带，核对语音 |
| 瞬态被磨平 | 去咔嗒误伤 | 缩小选区，保留起音 |
| 批处理批量翻车 | 只测了一条片段 | 多种代表片段与异常文件先验证 |
| 交接后对方打不开 | 版本或许可条件不明 | 核对版本、模块与许可 |

## 练习与验收标准

练习一：用一段获授权带噪录音做噪声采样与降噪，验收：在差分监听里能指出细节开始受损的临界点。练习二：做一次频谱选区修复，验收：选区外的声音没有变化。练习三：用 thesession-022200 的音符参照核对音高，验收：修复后的音高与节奏没有偏移。三项通过，才算把修复的边界学会。


## 四问自检：是什么、为什么、怎么听出来、哪里容易错

收尾时用四句话自检。是什么——这页解决的是哪一类具体工作，而不是一张功能清单；为什么——判据来自工作流、参数与听感的对应，不是名字或价格；怎么听出来——用实例里的真实曲目做等响 A/B，先对齐响度再判断；哪里容易错——版本、授权、交接与主观响度差是最常见的翻车点。四句都写得出来，才算把判据学会。

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G4","A4","B4","D5","B4","A4","G4"],"label":"弦乐音符参照","label_en":"String-note reference","hint":"这里没有带噪录音或RX处理。应使用获授权的实际录音，检查修复前后被保留和被损伤的细节。","hint_en":"There is no noisy recording or RX processing here. Use authorised actual recordings to assess detail retained or damaged by restoration."}
```

## 相关条目

进一步对照：[[glossary:noise-floor]]、[[glossary:transient-shaper]]、[[glossary:phase]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="RX (Restoration)">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">RX (Restoration)</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Edit inside the spectrogram, with a dedicated tool for noise, hum and clicks.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What it finishes for you</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How it works</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Where it bites</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What to swap in</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">First three things</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Reader prerequisites and learning goals</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Concrete cases</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How to hear it: mapping parameters to sound</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## What it finishes for you

RX analyses and processes noise, clicks, distortion and other recording problems. Recovery depends on overlap with wanted information; it cannot guarantee transparent removal of every ringtone, reverb or missing section. Preserve the original and test required modules on a representative excerpt.

## How it works

Modules may use detection, filtering, interpolation or learned models rather than one spectral-subtraction principle. Spectral selection locates time-frequency events, but selection extent and available neighbouring material affect reconstruction. Assistant suggestions are starting points; check programme type, preservation goals and artifacts.

## Where it bites

- Retain original, processed and difference-audition versions of an excerpt
- Check attacks, speech intelligibility and low-level detail
- Test representative passages and outlier files before batching
- Preserve settings and independently readable final audio
- Confirm versions, modules and licence conditions before handoff

## What to swap in

Compare candidate tools on the same difficult excerpt for result, time, reversibility and handoff. Dialogue, music mastering and archival transfer have different preservation goals; one brand or fixed chain is not a universal standard.

## First three things

Learn noise sampling and the point where reduction starts to damage, then how to make a spectral selection, then the order of de-hum and de-click. Read the site's pages on audio restoration, noise floor and transients alongside it.

## Reader prerequisites and learning goals

Before reading, you should know what noise floor, transients and phase are, and be able to tell damaged speech intelligibility from removed noise. If restoration is new, read the audio restoration and noise floor pages first. By the end you should be able to answer: what determines how far restoration can go; why the original is preserved before modules are tested; and how authorised noisy recordings verify the reduction threshold. The methods below are starting points or examples, not a promise of transparent removal.

## Executable steps

1. Preserve the original and build original, processed and difference-audition versions; never overwrite the source track.
2. Take a representative excerpt, sample its noise as a starting point, and increase reduction until detail starts to suffer.
3. Make a spectral selection around the specific time-frequency event; start small, then widen, since selection extent and neighbouring material affect reconstruction.
4. Handle de-hum and de-click in order, checking damage in the difference audition after each step.
5. Check attacks, speech intelligibility and low-level detail, confirming wanted information is not removed with the noise.
6. Before batching, test several representative passages and outlier files, not just one.
7. Save the settings, export independently readable final audio, and confirm versions, modules and licence conditions before handoff.

## Concrete cases

RX must process authorised recordings; library tracks here are note references and contain no noisy recordings or before-and-after comparisons. Use thesession-022200 (a traditional-tune note reference) as a pitch and rhythm reference, confirming restoration must not change the notes themselves. Use mutopia-000001 (scored voice-and-piano parts) to show it is not a mixed recording for separation practice. Use essen-000009 (symbolic folk-melody data) to show it contains no field-recording ambience. To verify the reduction threshold, use your own authorised recording and check it in the difference audition.

```image
{"src":"assets/images/prod-izotope-rx-en.svg","alt":"RX（修复）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for RX (Restoration): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| More reduction | Noise falls, detail suffers | Switch between original and difference |
| Wider selection | Larger affected area | Start with a small selection |
| De-hum filter | Hum drops | Hear whether the voice fundamental is cut |
| De-click | Clicks disappear | Check that the transient survives |
| Batching | Faster work, bigger risk | Test several passages first |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Detail gone with the noise | Reduction too high | Return to the threshold; use difference audition |
| Speech unclear | Intelligibility damaged | Repair only the noise band; check the voice |
| Transients smoothed over | De-click overreached | Shrink the selection, keep the attack |
| Batch run ruins many files | Only one excerpt tested | Test several representative and outlier files |
| Recipient cannot open the file | Version or licence unclear | Confirm versions, modules and licence conditions |

## Exercises and acceptance criteria

Exercise one: sample noise and reduce it on an authorised noisy recording. Pass when you can name the point where detail begins to suffer in the difference audition. Exercise two: make one spectral selection repair. Pass when sound outside the selection is unchanged. Exercise three: check pitch against thesession-022200. Pass when restored pitch and rhythm have not shifted. All three mean the boundaries of restoration are understood.


## Self-check: what it is, why it works, how to hear it, where it goes wrong

Close with four sentences. What it is: the specific job this page helps with, not a feature list. Why it works: the criteria come from workflow, parameters and what you hear, not from names or prices. How to hear it: use the real tracks in the instance list for level-matched A/B. Where it goes wrong: versions, licensing, handoff and unequal loudness are the common failures. If all four can be written in your own words, the criteria are learned.

```audiolab
{"type":"instrument","gm":"Violin","synth":"bowed","phrase":["G4","A4","B4","D5","B4","A4","G4"],"label":"String-note reference","label_en":"String-note reference","hint":"There is no noisy recording or RX processing here. Use authorised actual recordings to assess detail retained or damaged by restoration.","hint_en":"There is no noisy recording or RX processing here. Use authorised actual recordings to assess detail retained or damaged by restoration."}
```

## Related entries

See also: [[glossary:noise-floor]], [[glossary:transient-shaper]], [[glossary:phase]].
:::

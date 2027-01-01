---
id: izotope-ozone
site: prod
cat: C
order: 15
title: Ozone（母带）
title_en: Ozone (Mastering)
summary: 一条现成的母带链，模块齐全，判断仍要自己做。
summary_en: A ready-made mastering chain with all the modules, while the judgement stays yours.
level: standard
tags: [插件, 母带, 响度, 参考]
tags_en: [plugin, mastering, loudness, reference]
alias: [Ozone, iZotope Ozone, 母带插件, mastering suite]
tool_kind: plugin
tool_vendor: iZotope
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [母带, 混音, 交付]
tool_verified: 2026-10-30
links:
  - "[[glossary:mastering]]"
  - "[[glossary:limiter]]"
  - "[[glossary:headroom]]"
instances:
  - oga-000001 | 三分多钟的管弦游戏配乐，编制满、段落完整，适合对照母带链收住多少动态（C1）
  - groove-000010 | 80 BPM 放克鼓循环，低频与瞬态都清楚，适合检验限幅器是否压扁鼓点（C1）
  - oga-000057 | 三分钟的电子游戏曲，峰值密，适合先定响度目标再动最大化器（C1）
sources:
  - iZotope 官方产品页的模块、参考匹配与响度说明，对照公开资料整理。
  - 母带链顺序与响度标准的常见做法（母带惯例）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Ozone（母带）">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Ozone（母带）</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">一条现成的母带链，模块齐全，判断仍要自己做。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">它能完成什么</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">它怎么工作</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">边界与坑</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">替代与搭配</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">上手路径</text>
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
## 它能完成什么

把一首混好的立体声交成可发布的母带，响度与峰值都达标。用参考曲目对照频响，找出混音里偏多或偏少的一段。在一条链里完成均衡、动态、谐波激励、立体声宽度与限幅。把一批同专辑曲目统一音色与响度，顺序播放时不跳。给单曲与专辑各做一个响度版本，按平台交付。交付前再查一遍单声道、相位、过载与码率。

## 它怎么工作

Ozone 把母带常用模块排成可重排的链，信号自上而下经过。EQ 修整体平衡，动态模块处理整体或分段的电平，激励器加高频谐波，成像器调整宽度与低频单声道化，最大化器做最后一层限幅。参考匹配会分析一首成品曲目的频响与动态，给出目标曲线；助手则从分析出发给一个起点。所有模块都在一个界面里，顺序就是声音的一部分。模块可以单独旁通，A/B 时一次只改一个，因果才听得清。

## 边界与坑

- 助手给的是平均化的起点，直接接受常把有性格的混音压成同一种形状。
- 模块越多、过采样越高，CPU 与延迟越大；母带工程通常只能一次跑一版。
- 参考匹配依赖参考曲目的风格与响度，拿流行参考去套室内乐会得到错误的低频。
- 参考曲目若经过重度压缩，匹配后动态会更少，不要照单全收。
- 响度目标随平台而变，交付前要按发布渠道核对，不是把最大化器推到最响。
- 它修不了混音里的掩蔽与相位问题；母带阶段听到的缺陷，多半要回到分轨解决。
- 插件格式与宿主绑定，换 DAW 前先确认安装器提供的格式。

## 替代与搭配

自己搭链可用 FabFilter Pro-Q 加 Pro-L；要更偏染色的母带看 Waves 的经典限幅与均衡；不想动手时可考虑 LANDR 这类自动母带服务。Ozone 常与 RX 配对：先修复素材，再进母带链。

## 上手路径

先学增益分级与余量，再学限幅器的释放与真峰，最后学参考对照的用法。配合「母带」「限幅器」「动态余量」三篇读。

## 读者前提与学习目标

读前你需要知道均衡、动态、限幅与响度各管什么，也要能听出限幅器压扁鼓点与宽度处理让低频变薄的迹象；如果还不熟悉母带，先读「母带」与「限幅器」。学完这篇，你应该能回答：什么工作该在混音阶段解决、什么留到母带；模块顺序为什么是声音的一部分；以及怎么用一段弦乐验证限幅与宽度的取舍。文中响度与释放都是起点或示例。

```image
{"src":"assets/images/prod-izotope-ozone.svg","alt":"Ozone（母带）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Ozone (Mastering): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认混音已有足够余量，把增益分级定下来，起点是峰值不触顶。
2. 用参考曲目对齐频响，起点是风格相近的成品，不要用流行参考去套室内乐。
3. 一次只改一个模块并做旁通对照，EQ 修整体平衡、动态管电平、激励加高频、成像调宽度、最大化器做最后限幅。
4. 把低频单声道化作为宽度的起点，切单声道核对是否变薄。
5. 限幅的释放按素材调整，起点是鼓点不被压扁、真峰留有余量。
6. 一批曲目统一音色与响度，按平台交付单曲与专辑两个版本。
7. 交付前查单声道、相位、过载与码率，并在另一套系统上回放。

## 具体案例

用库里的 oga-000001（三分多钟管弦游戏配乐）看母带链收住多少动态：编制满、段落完整，适合对比渐强顶被削平的程度。用 groove-000010（80 BPM 放克鼓循环）检验限幅器是否压扁鼓点：低频与瞬态都清楚，一压就露。用 oga-000057（三分钟电子游戏曲）先定响度目标再动最大化器：峰值密，适合按平台目标核对。三首都在实例的清单里。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 参考匹配 | 频响向目标靠拢 | A/B 风格相近的参考 |
| 助手起点 | 得到一条通用链 | 与手动设置对比 |
| 释放变快 | 瞬态被压、声音更响 | 用鼓点判断 |
| 宽度加大 | 空间变宽、低频可能变薄 | 切单声道核对 |
| 真峰留余量 | 编码后不过载 | 导出后检查 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 直接接受助手后有性格的混音变平 | 起点是平均化的 | 回到手动，一次改一个模块 |
| 参考套错风格 | 拿流行参考套室内乐 | 换同风格参考 |
| 宽度处理后低频变薄 | 立体声宽度影响低频 | 单声道化低频起点 |
| 交付平台后响度不对 | 目标随平台变化 | 按渠道核对 |
| 相位与掩蔽问题修不掉 | 不在母带环节 | 回分轨解决 |

## 练习与验收标准

练习一：用 groove-000010 做一次限幅，验收：鼓点瞬态仍在，真峰留有余量。练习二：用 oga-000001 对照参考，验收：你能说出哪一段频响被调整、为什么。练习三：用 oga-000057 按一个平台目标做响度版本，验收：换到另一个平台目标后重新交付，两版不混淆。三项通过，才算把母带链的判断学会。


## 四问自检：是什么、为什么、怎么听出来、哪里容易错

收尾时用四句话自检。是什么——这页解决的是哪一类具体工作，而不是一张功能清单；为什么——判据来自工作流、参数与听感的对应，不是名字或价格；怎么听出来——用实例里的真实曲目做等响 A/B，先对齐响度再判断；哪里容易错——版本、授权、交接与主观响度差是最常见的翻车点。四句都写得出来，才算把判据学会。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C3","G3","D4","A4","E4","C4"],"label":"一段弦乐，待做母带","label_en":"A string passage headed for mastering","hint":"先听渐强的顶，再想限幅器会把哪一段削平、宽度处理会不会让低频变薄","hint_en":"Hear the top of the crescendo first, then imagine where the limiter flattens it and whether width processing thins the low end"}
```

## 相关条目

进一步对照：[[glossary:mastering]]、[[glossary:limiter]]、[[glossary:headroom]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Ozone (Mastering)">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Ozone (Mastering)</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">A ready-made mastering chain with all the modules, while the judgement stays yours.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What it lets you finish</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How it works</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Limits and traps</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Alternatives and pairings</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">First three things to learn</text>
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
## What it lets you finish

Turn a finished mix into a release-ready master with peaks and loudness in range. Compare balance against a reference and find the band your mix over- or under-does. Run EQ, dynamics, harmonic excitation, stereo width and limiting in one chain. Unify tone and level across an album so tracks do not jump in sequence. Make separate loudness versions for single and album, each aimed at its platform. Check mono compatibility, phase, clipping and codec behaviour before delivery.

## How it works

Ozone arranges the usual mastering modules in a reorderable chain, and the signal passes from top to bottom. EQ corrects overall balance, dynamics handles level across the programme or in bands, the exciter adds high harmonics, the imager adjusts width and can mono the low end, and the maximiser applies the final limiting. Reference matching analyses a finished track's spectrum and dynamics and proposes a target curve; the assistant uses that to offer a start. Every module sits in one window, and the order is part of the sound. Modules bypass individually, so change one at a time or the cause is lost.

## Limits and traps

- The assistant offers an averaged start; accepting it presses distinctive mixes into one shape.
- More modules and higher oversampling cost CPU and latency; a mastering session usually runs one version at a time.
- Reference matching depends on the genre and loudness of the reference, and a pop reference applied to chamber music yields the wrong low end.
- A heavily compressed reference yields less dynamics after matching; examine the result.
- Loudness targets differ by platform, so check the destination rather than pushing the maximiser to its ceiling.
- It cannot fix masking or phase; faults heard here usually belong to the multitrack.
- Plugin formats come from the installer, so check availability before changing DAW.

## Alternatives and pairings

Building your own chain means FabFilter Pro-Q plus Pro-L. For a more coloured master, look at Waves' classic limiters and equalisers. If you would rather not make the decisions, an automatic service such as LANDR is the other route. Ozone pairs with RX: repair the source first, then enter the mastering chain.

## First three things to learn

Learn gain staging and headroom, then the release and true-peak behaviour of the limiter, then how to use a reference. Read the site's pages on mastering, limiting and headroom alongside it.

## Reader prerequisites and learning goals

Before reading, you should know what EQ, dynamics, limiting and loudness each do, and be able to hear a limiter squashing drums or width processing thinning the low end. If mastering is new, read the mastering and limiter pages first. By the end you should be able to answer: which jobs belong in the mix and which in mastering; why module order is part of the sound; and how a string passage verifies the trade-off between limiting and width. Loudness and release values are starting points or examples.

## Executable steps

1. Confirm the mix has enough headroom and set gain staging, starting where peaks do not touch the ceiling.
2. Align the spectrum against a reference, starting with a finished track of a similar style; do not use a pop reference for chamber music.
3. Change one module at a time with bypass comparison: EQ for balance, dynamics for level, exciter for highs, imager for width, maximiser for final limiting.
4. Use mono-ing the low end as a starting point for width, and check in mono that it does not thin out.
5. Set limiter release by material, starting where drum hits are not squashed and true peak keeps headroom.
6. Unify tone and level across an album, delivering single and album loudness versions per platform.
7. Before delivery, check mono, phase, clipping and codec behaviour, and play back on another system.

## Concrete cases

Use oga-000001 (a three-minute orchestral game score) to see how much dynamic the mastering chain catches: full scoring and complete sections suit comparing the flattened top of a crescendo. Use groove-000010 (an 80 BPM funk drum loop) to check whether the limiter squashes the drums: clear lows and transients show it immediately. Use oga-000057 (a three-minute electronic game cue) to set a loudness target before touching the maximiser: dense peaks suit a platform-target check. All three are in the instance list.

```image
{"src":"assets/images/prod-izotope-ozone-en.svg","alt":"Ozone（母带）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Ozone (Mastering): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| Reference match | Spectrum moves toward the target | A/B a similar-style reference |
| Assistant start | A general chain appears | Compare with manual settings |
| Faster release | Transients squash, sound gets louder | Judge by a drum hit |
| More width | Space opens, lows may thin | Check in mono |
| True-peak headroom | No overload after encoding | Check the exported file |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Accepting the assistant flattened a distinctive mix | The start is averaged | Return to manual; change one module at a time |
| Wrong-style reference | Pop reference on chamber music | Use a reference of the same style |
| Lows thin after width processing | Stereo width affects low end | Start with mono-ed lows |
| Loudness wrong on the platform | Targets differ by destination | Check the channel's target |
| Phase and masking will not fix | Not a mastering-stage problem | Return to the multitrack |

## Exercises and acceptance criteria

Exercise one: limit groove-000010 once. Pass when drum transients survive and true peak keeps headroom. Exercise two: match a reference with oga-000001. Pass when you can name which frequency band you changed and why. Exercise three: make a loudness version of oga-000057 for one platform target. Pass when switching to another target produces a second, clearly labelled version. All three mean you have learned the chain's judgement.


## Self-check: what it is, why it works, how to hear it, where it goes wrong

Close with four sentences. What it is: the specific job this page helps with, not a feature list. Why it works: the criteria come from workflow, parameters and what you hear, not from names or prices. How to hear it: use the real tracks in the instance list for level-matched A/B. Where it goes wrong: versions, licensing, handoff and unequal loudness are the common failures. If all four can be written in your own words, the criteria are learned.

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C3","G3","D4","A4","E4","C4"],"label":"一段弦乐，待做母带","label_en":"A string passage headed for mastering","hint":"先听渐强的顶，再想限幅器会把哪一段削平、宽度处理会不会让低频变薄","hint_en":"Hear the top of the crescendo first, then imagine where the limiter flattens it and whether width processing thins the low end"}
```

## Related entries

See also: [[glossary:mastering]], [[glossary:limiter]], [[glossary:headroom]].
:::

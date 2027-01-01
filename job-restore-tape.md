---
id: job-restore-tape
site: prod
cat: D
order: 6
title: 修复老录音
title_en: Restoring an Old Recording
summary: 把老录音清洗、降噪、去嗡，并留下可追溯的存档。
summary_en: Clean an old recording of clicks, noise and hum, and leave an archive that can be traced back to the raw transfer.
level: standard
tags: [流程, 修复, 降噪, 存档]
tags_en: [workflow, restoration, denoise, archive]
alias: [老录音修复, 音频修复, tape restoration, 降噪]
links:
  - "[[glossary:noise-floor]]"
  - "[[glossary:sample-rate]]"
  - "[[glossary:dither]]"
instances:
  - pdmx-000107 | 探戈旋律与配器的谱面参照，不是磁带转录 | Scored tango melody and instrumentation rather than a tape transfer
  - pdmx-000077 | 旧式歌曲音符参照，不包含降噪前后的字头录音 | Older-song notes without recorded consonant attacks before and after denoising
  - pdmx-000048 | 小编制歌曲的乐句参照，不记录真实呼吸声 | Small-ensemble phrasing without recorded breathing
  - pdmx-000037 | 伴奏与旋律比例参照，不是音频修复的A/B成品 | Accompaniment/melody balance reference rather than restoration A/B audio
sources:
  - "https://www.iasa-web.org/Handling-and-Storage-of-Audio-and-Video-Carriers"
  - 磁带转录、去嗡与降噪的处理顺序，对照音频修复惯例整理。
  - 原始文件留存、校验和与存档格式（档案数字化惯例）。
tool_kind: guide
tool_vendor: —
tool_form: 流程
tool_platforms: [通用]
tool_price: 不适用
tool_jobs: [流程]
tool_verified: 2026-10-30
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="修复老录音">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">修复老录音</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">把老录音清洗、降噪、去嗡，并留下可追溯的存档。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">你要交的是什么</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">三步走</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">用到的工具与页面</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">验收标准</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">常见返工原因</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标：这是什么</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么这些判据成立</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤：怎么听出来</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败案例与排查：哪里容易错</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## 你要交的是什么

先确定载体状态、录制格式与安全重放条件，再做数字转录。脆化、霉变、粘连或走带异常的磁带不应为“先留副本”而直接播放，应由熟悉该载体的人员评估。交付可包括未经处理的转录母版、修复版和访问版，分别命名并保留校验值与处理日志。采样率和位深按档案或项目规范选择。

## 三步走

在确认可重放后，使用合适且维护良好的机器核对速度、轨宽、均衡和方位角，记录设置并完整转录。处理在数字副本上进行，每一步保留可回退记录。根据具体噪声比较处理顺序，而不是默认点击、去嗡、降噪对所有磁带都相同。

## 用到的工具与页面

先测量是否有稳定的电源基频与谐波，再决定去嗡范围，不能只按所在国家猜频率。宽带降噪一次或多次是否更好，应以同一片段对照判断。不要为了“补老录音的高频”自动提升高频；先确认缺失信息与本来存在的音色，并保留原始转录。

## 验收标准

核对转录完整、左右声道、速度和时间起点；检查处理是否新增金属声、断裂或削波，是否损伤原有音符与语音。未经处理母版不必为了更响而限制动态。修复版应说明目标与不可恢复处，访问版按用途另行编码，所有版本与校验清单一起交付。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","G3","A3","E3"],"label":"修复选材的旋律参照","label_en":"Melodic reference for restoration selection","hint":"合成尾音不含磁带噪声。实际修复要留存未处理转录，并从同一录音制作处理与旁通版本。","hint_en":"Synthesized decays contain no tape noise. Preserve an unprocessed transfer and make processed and bypassed versions from the same recording."}
```

## 常见返工原因

避免覆盖原始转录、只留有损访问版、未记录处理步骤，或把不稳定载体反复试播。出现新伪影时退回上一版本，而不是继续叠加处理。保存载体与机器信息，才能解释数字文件代表了什么。

## 读者前提与学习目标：这是什么

前提：你能分辨转录母版、修复版与访问版，知道校验值与处理日志的作用。学完要能用一张存档清单把老录音做成可追溯的交付：先评估载体安全再转录，处理可回退，版本各自命名。下文的采样率、位深与频率都是起点，具体值按档案规范调整。四要素对应四件事：是什么指修复与存档的流程，为什么指载体脆弱性与可追溯性的约束，怎么听出来靠本页 audiolab，哪里容易错在末尾表里逐条排查。

## 为什么这些判据成立

脆化、霉变、粘连或走带异常的磁带不应为“先留副本”而直接播放，应由熟悉该载体的人员评估；否则一次试播就可能永久损伤内容。确认可重放后，用维护良好的机器核对速度、轨宽、均衡与方位角，记录设置并完整转录，是因为这些参数决定了数字文件代表什么。处理在数字副本上进行，每一步保留可回退记录，出现新伪影时能退回上一版而不是继续叠加。去嗡前先测量稳定的电源基频与谐波，不能只按所在国家猜频率；宽带降噪一次或多次是否更好，用同一片段对照判断。不要为了补高频自动提升高频：先确认缺失信息与本来存在的音色。

```image
{"src":"assets/images/prod-job-restore-tape.svg","alt":"修复老录音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Restoring an Old Recording: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先确定载体状态、录制格式与安全重放条件；不稳定载体交由熟悉该载体的人员评估。
2. 确认可重放后，用合适且维护良好的机器核对速度、轨宽、均衡与方位角，记录设置并完整转录。
3. 在数字副本上处理，每一步保留可回退记录；出现新伪影退回上一版。
4. 根据具体噪声比较处理顺序，不默认点击、去嗡、降噪对所有磁带都相同；去嗡前测电源基频与谐波。
5. 用同一片段对照判断一次或多次降噪；不自动提升高频，保留原始转录。
6. 听本页 audiolab 的旋律参照：合成尾音不含磁带噪声，实际修复要留存未处理转录，并从同一录音制作处理与旁通版本。

## 具体案例

示例一：稳定磁带转录。起点写法是核对速度、轨宽、均衡与方位角后完整转录，保留未处理母版并记录机器设置。示例二：去嗡。起点做法是先测出稳定的电源基频与谐波，再设定去嗡范围，不按国家猜频率；对照旁通版确认音符未受损。示例三：出现金属声。起点做法是退回上一版，而不是继续叠加降噪；记录退回原因。三例的共同点是：先评估后转录，处理可回退，版本可追溯。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 载体进一步损伤 | 不稳定载体反复试播 | 起点：交由熟悉载体的人员评估 |
| 数字文件无法解释 | 没记机器与设置 | 起点：记录速度、轨宽、均衡、方位角 |
| 出现金属声 | 降噪过度或顺序不对 | 起点：退回上一版，重排处理顺序 |
| 去嗡伤到音符 | 按国家猜频率 | 起点：先测电源基频与谐波 |
| 高频被假造 | 自动提升高频 | 起点：区分缺失信息与本来音色 |
| 只剩有损文件 | 覆盖原始转录 | 起点：保留未处理母版与校验值 |

## 练习与验收标准

练习一：为一盘磁带写出转录前的评估清单。验收：包含载体状态与重放安全两项。练习二：对同一片段做一次与多次降噪对照。验收：能说出哪一版伪影更少。练习三：为一份修复版写处理日志。验收：每步可回退，且记下机器与设置。三项全过，才说明你把老录音修复当成了一张可核查的存档清单。

## 相关条目

进一步对照：[[glossary:noise-floor]]、[[glossary:sample-rate]]、[[glossary:dither]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Restoring an Old Recording">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Restoring an Old Recording</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Clean an old recording of clicks, noise and hum, and leave an archive that can be traced back</text>
  <text x="36" y="94" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">to the raw transfer.</text>
  <line x1="36" y1="120" x2="884" y2="120" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="152" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="152" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What you have to hand over</text>
  <rect x="36" y="177" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="177" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="200" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="200" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Three steps</text>
  <rect x="36" y="225" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="225" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="248" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="248" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Tools and pages</text>
  <rect x="36" y="273" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="273" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="296" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="296" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Acceptance checks</text>
  <rect x="36" y="321" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="321" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="344" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="344" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why work gets sent back</text>
  <rect x="36" y="369" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="369" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="392" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="392" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Prerequisites and learning goals: what this is</text>
  <rect x="36" y="417" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="417" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="440" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="440" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why these criteria hold</text>
  <rect x="36" y="465" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="465" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="488" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="488" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps: how to hear it</text>
  <rect x="36" y="513" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="513" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="536" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="536" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <rect x="36" y="561" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="561" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="584" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="584" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting: where it goes wrong</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
```image
{"src":"assets/images/prod-job-restore-tape-en.svg","alt":"修复老录音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Restoring an Old Recording: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What you have to hand over

Assess carrier condition, recording format and safe replay conditions before digitisation. Do not play brittle, mouldy, sticky or mechanically unstable tape merely to obtain a first copy; seek assessment by someone familiar with the carrier. Deliver an unprocessed transfer master, restoration and access copy as appropriate, separately named with checksums and logs. Choose rate and depth for the archival or project specification.

## Three steps

Once replay is judged safe, use a suitable maintained machine and verify speed, track format, equalisation and azimuth, logging settings before a complete transfer. Process digital copies with reversible records. Compare the order for actual defects rather than assuming click repair, de-hum and denoising always follow one sequence.

## Tools and pages

Measure any stable mains fundamental and harmonics before choosing de-hum bands rather than guessing from country. Test whether one denoising pass or several is better on the same excerpt. Do not automatically boost highs to restore an old recording: distinguish lost information from original timbre and retain the raw transfer.

## Acceptance checks

Check complete transfer, channels, speed and time origin. Inspect for new metallic artifacts, discontinuities or clipping and damage to notes or speech. The unprocessed master does not need loudness-driven limiting. Document restoration aims and unrecoverable passages, encode access copies separately, and deliver versions with a checksum inventory.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","G3","A3","E3"],"label":"Melodic reference for restoration selection","label_en":"Melodic reference for restoration selection","hint":"Synthesized decays contain no tape noise. Preserve an unprocessed transfer and make processed and bypassed versions from the same recording.","hint_en":"Synthesized decays contain no tape noise. Preserve an unprocessed transfer and make processed and bypassed versions from the same recording."}
```

## Why work gets sent back

Avoid overwriting the transfer, retaining only a lossy access file, losing processing records or repeatedly trying an unstable carrier. Revert when new artifacts appear rather than stacking more processing. Preserve carrier and machine details so the digital file can be interpreted.

## Prerequisites and learning goals: what this is

You can tell an unprocessed transfer from a restoration and an access copy, and you know what checksums and processing logs are for. By the end you should use one archive checklist to make an old recording traceable: assess the carrier before replay, keep processing reversible and name each version separately. Sample rates, bit depths and frequencies below are starting points; set them to the archive specification. The four signals map to four questions: what the restoration and archive path is, why carrier fragility and traceability constrain it, how to hear it in the audiolab, and where it goes wrong in the table at the end.

## Why these criteria hold

Brittle, mouldy, sticky or mechanically unstable tape should not be played merely to obtain a first copy; seek assessment by someone familiar with the carrier, or one trial pass can permanently damage the content. Once replay is judged safe, use a maintained machine and verify speed, track format, equalisation and azimuth, logging settings before a complete transfer, because these values determine what the digital file represents. Process copies with reversible records at every step, so a new artifact lets you return to the previous version instead of stacking more processing. Measure any stable mains fundamental and harmonics before choosing de-hum bands rather than guessing from the country. Compare one denoising pass with several on the same excerpt. Do not boost highs automatically to restore an old recording: distinguish lost information from original timbre first.

## Executable steps: how to hear it

1. Determine carrier condition, recording format and safe replay conditions; refer an unstable carrier to someone familiar with it.
2. Once replay is safe, use a suitable maintained machine and verify speed, track format, equalisation and azimuth, logging settings before a full transfer.
3. Process digital copies with a reversible record at every step; return to the previous version when a new artifact appears.
4. Compare the processing order for the actual defects rather than assuming click repair, de-hum and denoising always follow one sequence; measure the mains fundamental before de-hum.
5. Compare one denoising pass with several on the same excerpt and do not boost highs automatically; retain the raw transfer.
6. Hear the audiolab's melodic reference: synthesized decays contain no tape noise, so preserve an unprocessed transfer and make processed and bypassed versions from the same recording.

## A concrete case

Case one, a stable tape transfer. Starting point: verify speed, track format, equalisation and azimuth, then transfer in full, keep the unprocessed master and log the machine settings. Case two, de-hum. Starting point: measure the stable mains fundamental and harmonics, set the de-hum bands from that rather than from the country, and compare with a bypassed version to confirm notes are intact. Case three, metallic artifacts appear. Starting point: return to the previous version instead of adding more denoising, and record why. All three share one rule: assess before transfer, keep processing reversible, and keep versions traceable.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Carrier damaged further | Unstable carrier played repeatedly | Starting point: refer it to someone familiar with the carrier |
| File cannot be interpreted | Machine and settings not logged | Starting point: record speed, track format, equalisation and azimuth |
| Metallic artifacts appear | Over-reduction or wrong order | Starting point: return one version and reorder the processing |
| De-hum damages notes | Frequency guessed from the country | Starting point: measure the mains fundamental and harmonics |
| Highs fabricated | Highs boosted automatically | Starting point: distinguish lost information from original timbre |
| Only a lossy file remains | Raw transfer overwritten | Starting point: keep the unprocessed master and checksums |

## Exercises and acceptance criteria

Exercise one: write a pre-transfer assessment checklist for one tape. Pass: it names both carrier condition and replay safety. Exercise two: compare one and several denoising passes on the same excerpt. Pass: you can say which version has fewer artifacts. Exercise three: write a processing log for one restoration. Pass: every step is reversible and the machine settings are recorded. Pass all three and you are reading tape restoration as a checkable archive checklist.

## Related entries

See also: [[glossary:noise-floor]], [[glossary:sample-rate]], [[glossary:dither]].
:::

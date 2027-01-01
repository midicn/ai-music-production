---
id: groove-template
site: prod
cat: B2
order: 372
title: 律动模板
title_en: Groove Templates
summary: 模板存的是推后与提前的毫秒差，不是那串音符
summary_en: A groove template stores the milliseconds of push and lag, not the note pattern.
level: standard
tags: [律动, 模板, 摇摆, 时值, 力度]
tags_en: [groove, template, swing, timing, velocity]
alias: [律动模板, 节奏模板, 手感模板, groove template, groove pool]
links:
  - "[[glossary:velocity]]"
  - "[[glossary:beat]]"
  - "[[glossary:tempo]]"
  - "[[glossary:agogic-accent]]"
instances:
  - groove-000010 | 80 BPM 放克，底鼓与军鼓的落点差异就是可以存下来的手感（C1）
  - groove-000002 | 86 BPM 的灵魂乐循环，适合做“松”模板的参照（C1）
  - groove-000005 | 87 BPM 的嘻哈循环，适合检验十六分摇摆要留多少（C1）
  - groove-000494 | 124 BPM 爵士摇摆，三连音网格的落差是模板的核心参数（C1）
sources:
  - Ableton Live 用户手册，Groove Pool 与 warp 标记（厂商文档）
  - Magenta, Groove MIDI Dataset 数据说明（公开数据集文档）
  - Bernard Purdie 关于 half-time shuffle 的公开访谈
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="律动模板">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">律动模板</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">模板存的是推后与提前的毫秒差，不是那串音符</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">模板存的不是音符</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">该记录的几个量</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">从一段录音里提取，再按速度缩放</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">模板不该做什么</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">是什么：先划清边界</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么：机制与取舍</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">怎么听出来：逐项核查</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## 模板存的不是音符

同一段鼓，换一个人打，音符位置差不多，听感差很远。差在十六分音符的第二下推了多少、军鼓落在拍后几毫秒、踩镲的力度曲线。模板存的是这些偏差，不是那一串音符；把音符存下来，只是存了一个循环。

## 该记录的几个量

| 项目 | 常见范围 | 作用 |
|---|---|---|
| 十六分摇摆 | 54–62% | 决定“直”还是“摆” |
| 底鼓提前 | 5–15 毫秒 | 让低频先到，听感更稳 |
| 军鼓滞后 | 10–25 毫秒 | 制造“拖”的后拍 |
| 力度范围 | 40–110 | 决定动态与呼吸 |
| 音符长度 | 踩镲 30–80 毫秒 | 决定干湿与密度 |

数字只是起点，真正的模板要按曲子的速度与编制微调。速度越快，同样的毫秒差在听感上越小。

## 从一段录音里提取，再按速度缩放

选一段演奏最稳的八小节，把瞬态对齐到网格，量出每一拍的偏差，取平均。只取一段会过拟合：同一套鼓的四个段落，偏差可能不一样。做两三个变体，分别对应“紧”“松”“拖”，比做一个万能模板有用。

模板跟着速度走时，毫秒差要按比例缩放，否则慢歌会显得太拖、快歌又太死。换编制也要改：模板里有房间话筒的尾巴，换成采样鼓时那条尾巴可能不存在。模板是起点，不是终点；先用它把骨架摆好，再按曲子改。

## 模板不该做什么

模板不能替代编曲。段落没有起伏、贝斯和底鼓撞在一起，再好的律动模板也救不了。也别把别人的手感整套搬过来：模板里应该有你自己的取舍，否则每首歌都会像同一个 session 的复制品。

```audiolab
{"type":"instrument","gm":"Woodblock","synth":"perc","phrase":["C5","C5","C5","C5","C5","C5","C5","C5"],"label":"八下均匀的落点","label_en":"Eight evenly spaced hits","hint":"先听这八下均匀的样子，再想第 2、4、6、8 下往后推一点会变成什么","hint_en":"Hear the even eighths, then imagine pushing hits 2, 4, 6 and 8 slightly late"}
```

## 读者前提与学习目标

这一篇面向已经能把音符录准、但想让演奏更有手感的人。你不需要一款特定软件的教程，但要接受一个前提：模板存的是推后与提前的毫秒差，不是那串音符。读完应能量出十六分摇摆、底鼓提前、军鼓滞后等几个量，知道数字只是起点，并能按速度缩放模板。目标是让骨架摆好后还能按曲子改，而不是套一个万能模板。

## 是什么：先划清边界

模板存的不是音符。同一段鼓换一个人打，音符位置差不多，听感差很远，差在十六分音符第二下推了多少、军鼓落在拍后几毫秒、踩镲的力度曲线。模板存这些偏差，把音符存下来只是存了一个循环。边界在于能不能迁移：数字只是起点，真正的模板要按曲子的速度与编制微调。速度越快，同样的毫秒差在听感上越小。模板是起点，不是终点。

## 为什么：机制与取舍

毫秒差决定手感，是因为听觉对时间的敏感远大于对音符位置的逻辑判断。十六分摇摆决定直还是摆；底鼓提前让低频先到，听感更稳；军鼓滞后制造拖的后拍；力度范围决定动态与呼吸；音符长度决定干湿与密度。取一段会过拟合：同一套鼓的四个段落偏差可能不同，做两三个变体（紧、松、拖）比做一个万能模板有用。换编制也要改：模板里有房间话筒的尾巴，换成采样鼓时那条尾巴可能不存在。

```image
{"src":"assets/images/prod-groove-template.svg","alt":"律动模板的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Groove Templates: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 选一段演奏最稳的八小节，把瞬态对齐到网格，量出每拍偏差并取平均。
2. 按五个量建模板：十六分摇摆、底鼓提前、军鼓滞后、力度范围、音符长度。
3. 做两三个变体，分别对应紧、松、拖，不要只做一个万能模板。
4. 按曲速缩放毫秒差，避免慢歌太拖、快歌太死。
5. 换编制时检查尾巴与力度曲线是否还存在，必要时重做。
6. 先用模板摆骨架，再按曲子逐项微调，最后做一次 A/B。

## 具体案例

设想一段 80 BPM 放克：底鼓与军鼓的落点差异就是可存下来的手感，先量出偏差再建模板。对照 86 BPM 灵魂乐循环，它适合作为松模板的参照；对照 87 BPM 嘻哈循环，用它检验十六分摇摆要留多少。再对照 124 BPM 爵士摇摆，三连音网格的落差是模板的核心参数。演示里八下均匀的木鱼落点，先听均匀的样子，再想第 2、4、6、8 下往后推一点会变成什么——推的量就是模板要存的东西，而不是那八个 C5。

## 怎么听出来：逐项核查

用模板前后做四遍 A/B。第一遍听直与摆：十六分是否被推成三连音感，还是保持均匀。第二遍听低频：底鼓是否先到、听起来稳，而不是被军鼓拖住。第三遍听后拍：军鼓是否落在拍后一点，形成拖。第四遍听密度：踩镲长度是否决定干湿，力度曲线是否有呼吸。四遍都对，模板才算贴合。若某遍不对，先回到对应的量微调，不要整体加大摇摆比例。

## 失败案例与排查

| 症状 | 可能原因 | 排查与补救 |
| --- | --- | --- |
| 慢歌显得太拖 | 毫秒差未按速度缩放 | 按曲速重算偏移量 |
| 快歌显得太死 | 同一偏移在快速下听感变小 | 适当加大偏差，或换紧变体 |
| 套模板后每首歌都像同一场 | 直接搬别人整套手感 | 按曲子微调，保留自己的取舍 |
| 换采样鼓后少了尾巴 | 原模板依赖房间话筒 | 重做力度与长度，或补混响 |
| 律动仍散 | 模板替代了编曲 | 先修段落起伏与底鼓贝斯关系 |

## 练习与验收标准

从一段稳定录音里量出五个量，建紧、松两个变体，再把它套到另一首不同速度的曲子上并做 A/B。验收标准：五个量都有记录且注明是起点；两个变体听感可区分；换速后按毫秒差缩放过；换编制后尾巴与力度仍成立；能说清模板不能替代编曲的哪一部分。若某项失败，回到测量步骤重做。练习测的是提取与迁移能力，不是软件操作。

## 相关条目

进一步对照：[[glossary:velocity]]、[[glossary:beat]]、[[glossary:tempo]]、[[glossary:agogic-accent]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Groove Templates">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Groove Templates</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">A groove template stores the milliseconds of push and lag, not the note pattern.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A template is not a note pattern</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What to measure</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Extracting one, then scaling it to tempo</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What a template must not do</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Who this is for and what you will learn</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What it is: drawing the boundary</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why it works: mechanism and trade-offs</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Actionable steps</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How to hear it: a checklist</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## A template is not a note pattern

Hand the same beat to another drummer and the notes land in nearly the same places, yet it sounds like a different record. What changes is how far the second sixteenth is pushed, how many milliseconds the snare sits behind the beat, how the hi-hat velocities curve. A template stores those deviations, not the pattern; saving the notes only saves a loop.

## What to measure

| Item | Usual range | What it does |
|---|---|---|
| Sixteenth swing | 54–62% | Sets straight versus swung |
| Kick ahead | 5–15 ms | Low end arrives first, feels steadier |
| Snare behind | 10–25 ms | Creates the laid-back backbeat |
| Velocity range | 40–110 | Controls dynamics and breath |
| Note length | Hi-hat 30–80 ms | Controls dryness and density |

These numbers are starting points. A real template is tuned to the tempo and instrumentation of the song; the faster the music, the less the same millisecond gap is perceived.

## Extracting one, then scaling it to tempo

Pick the steadiest eight bars, align the transients to the grid, measure the deviation on each beat and average. One section overfits: the four sections of a single drum take may not share the same feel. Make two or three variants, one tight, one loose, one behind, rather than one universal template.

When the template follows tempo, the millisecond offsets need to scale, or slow songs drag and fast songs stiffen. A change of instrumentation matters too: a template built around room-mic tails may lose those tails when the kit becomes samples. A template is a starting point; set the skeleton with it, then adjust to the song.

## What a template must not do

It cannot replace arrangement. If the sections have no shape and the bass collides with the kick, no groove template rescues the track. Nor should you import someone else's feel wholesale; the template should contain your own choices, or every song turns into a copy of the same session.

## Who this is for and what you will learn

This is for people who can already play notes in time but want more feel. You do not need a tutorial for a particular program, but you must accept one premise: a template stores milliseconds of push and lag, not the note pattern. By the end you should measure sixteenth swing, kick-ahead and snare-behind, know the numbers are starting points, and scale a template to tempo. The aim is a skeleton you can still adjust to the song, not a universal preset.

## What it is: drawing the boundary

A template is not a note pattern. Hand the same beat to another drummer and the notes land nearly alike, yet it sounds like a different record — the difference is how far the second sixteenth is pushed, how many milliseconds the snare sits behind, how the hi-hat velocities curve. A template stores those deviations; saving the notes only saves a loop. The boundary is whether it can migrate: numbers are starting points, and a real template is tuned to the song's tempo and instrumentation. The faster the music, the less the same millisecond gap is perceived. A template is a start, not an end.

## Why it works: mechanism and trade-offs

Millisecond offsets decide feel because hearing is far more sensitive to time than to the logic of note placement. Sixteenth swing sets straight versus swung; kick-ahead lets low end arrive first and feel steadier; snare-behind creates the laid-back backbeat; velocity range controls dynamics and breath; note length controls dryness and density. One excerpt overfits: the four sections of a single take may not share the same deviation, so two or three variants — tight, loose, behind — beat one universal template. Instrumentation changes matter too: a template built on room-mic tails may lose them with sample drums.

## Actionable steps

1. Pick the steadiest eight bars, align transients to the grid, measure each beat's deviation and average.
2. Build the template from five quantities: sixteenth swing, kick-ahead, snare-behind, velocity range and note length.
3. Make two or three variants — tight, loose, behind — rather than one universal template.
4. Scale millisecond offsets to the song's tempo so slow songs do not drag and fast ones do not stiffen.
5. When instrumentation changes, check whether tails and velocity curves still exist; rebuild if needed.
6. Set the skeleton with the template, then adjust item by item to the song and A/B once more.

## A concrete case

Take an 80 BPM funk passage: the difference between kick and snare landings is the feel worth storing; measure it before building. Contrast an 86 BPM soul loop, a reference for a loose template; contrast an 87 BPM hip-hop loop to test how much sixteenth swing to leave in. Contrast a 124 BPM jazz swing, where the triplet grid's drop is the core parameter. The demo gives eight even woodblock hits; hear the even version, then imagine pushing hits 2, 4, 6 and 8 slightly late. That pushed amount is what the template stores — not the eight C5s.

```image
{"src":"assets/images/prod-groove-template-en.svg","alt":"律动模板的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Groove Templates: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: a checklist

Four A/B passes around the template. Pass one, straight versus swung: are sixteenths pushed into a triplet feel or kept even. Pass two, low end: does the kick arrive first and feel steady rather than dragged by the snare. Pass three, backbeat: does the snare sit slightly behind the beat. Pass four, density: do hi-hat lengths set dryness and the velocity curve breathe. Only when all four match is the template fitted. If one fails, adjust that quantity back, not the overall swing amount.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check and fix |
| --- | --- | --- |
| Slow song drags | Offsets not scaled to tempo | Recompute offsets for the new tempo |
| Fast song stiffens | Same offset is less perceived at speed | Increase deviations slightly or use the tight variant |
| Every song sounds like the same session | Someone else's whole feel imported | Adjust to the song, keep your own choices |
| Tails vanish with sample drums | Original template relied on room mics | Rebuild velocity and length, or add reverb |
| Groove still scatters | Template replaced arrangement | Fix section shape and kick-bass relation first |

## Exercises and acceptance criteria

Measure five quantities from a steady recording, build tight and loose variants, then apply one to a song at a different tempo and A/B it. Acceptance criteria: all five quantities recorded and marked as starting points; the two variants are audibly distinct; offsets were scaled after the tempo change; tails and velocity still work after instrumentation change; you can name one part of arrangement a template cannot replace. If any item fails, return to measurement. The exercise tests extraction and migration, not software operation.

## Related entries

See also: [[glossary:velocity]], [[glossary:beat]], [[glossary:tempo]], [[glossary:agogic-accent]].
:::

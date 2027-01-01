---
id: job-audiobook
site: prod
cat: D
order: 520
title: 有声书制作
title_en: Producing an Audiobook
summary: 长文本分章、朗读与音乐垫底，交能过平台质检的文件。
summary_en: Chapterized long-form narration with a restrained music bed, delivered to pass a platform's audio check.
level: standard
tags: [流程, 有声书, 朗读, 长文本]
tags_en: [workflow, audiobook, narration, long-form]
alias: [有声书, 有声书制作, audiobook, 长文本朗读]
links:
  - "[[glossary:loudness-normalization]]"
  - "[[glossary:noise-floor]]"
  - "[[instrument:voice]]"
instances:
  - oga-000031 | 五十七秒、只有三十九个音的循环，留白多，可听垫底会不会盖住朗读
  - pdmx-000015 | 九十秒的钢琴独奏，音符稀疏，适合对照章节之间的过渡音乐
  - mutopia-001682 | 三十七秒的熟悉旋律，句法完整，可听它为何不适合垫在正文下
  - oga-000089 | 一分多钟的循环曲，结构稳定，可参考长章节里的重复处理
sources:
  - ACX 音频提交要求（Audible/ACX 官方）— 响度、峰值、底噪与文件格式的验收口径。
  - AES TD1008《Recommendations for Loudness of Internet Audio Streaming and On-Demand Distribution》（2021）— 语音类内容的响度目标。
  - Adobe Audition 官方文档 — Match Loudness 与 Diagnostics 面板的测量与批处理用法。
tool_kind: guide
tool_vendor: —
tool_form: 流程
tool_platforms: [通用]
tool_price: 不适用
tool_jobs: [流程]
tool_verified: 2026-10-31
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="有声书制作">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">有声书制作</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">长文本分章、朗读与音乐垫底，交能过平台质检的文件。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">先确认朗读是不是唯一主线</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">音乐只能放在三个位置</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">录音、剪辑与接缝</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">交付清单</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">哪里会坏</text>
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
## 先确认朗读是不是唯一主线

有声书里，音乐是客人。旁白一开口就是十几分钟，任何带旋律、带歌词、带明显节拍的垫底都会和语句抢重音。先问三件事：有没有角色对白，章节之间要不要过渡，平台允不允许音乐。若平台按单声道人声验收，正文段只留干声，音乐放到章节头尾，别铺满整章。

## 音乐只能放在三个位置

| 位置 | 长度 | 做法 | 容易出的问题 |
|---|---|---|---|
| 章节头 | 5–15 秒 | 一句主题，落在章名之后 | 抢走第一句朗读 |
| 章节尾 | 10–30 秒 | 收束，不淡到全无 | 切断旁白的尾音 |
| 正文垫底 | 通常不做 | 必须做时比人声低 25 dB 以上，去掉旋律 | 长听疲劳，质检不过 |

位置定完再写音乐。章节头用同一条主题做变体，整本书才有统一感；每章换一首新曲，听到第三章就像换了一本书。

## 录音、剪辑与接缝

一次录一章，口误当场重录，别指望后期拼。每章留三五秒环境声，剪辑时用它填缝，接缝才不会一段静、一段有底噪。降噪只去持续噪声，不要把底噪压成抽气声；齿音和气口留着，听感才像人。角色对白靠距离、语气和轻微音色区分，变调会像另一个人。音乐单独一轨，句间让 2–3 dB，句中不要起伏。工具用 Reaper、Pro Tools 或 Audition 都行，批处理与响度报告要能留档。

## 交付清单

- 一个文件一章，文件名含书号、章号与版本
- 单声道 44.1 kHz、24 bit WAV，另交平台要求的 MP3
- 章节头留 0.5–1 秒环境声，章节尾留 1–5 秒，正文不留长空白
- 整章响度按平台目标，峰值低于平台上限
- 安静段底噪可接受，降噪后没有金属尾音
- 首句与末句完整，没有吞字、没有半口气
- 音乐版与纯人声版等长、同起点
- 附一份读音表，列出人名、地名与专有名词

## 哪里会坏

整章响度不齐，听众每章都要调音量；降噪过头，齿音变薄，像隔着纸；音乐在句尾淡出，下一句像从水里冒出来；角色靠变调区分，听着像换了个播音员；章节文件起点不一，连播时有缝；只交 WAV，平台要求 MP3，转码后峰值过冲；垫底带歌词，和朗读互相拆台；把整本书塞进一个文件，平台无法分章，听众也没法跳转。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","G3","E4"],"label":"章节之间的三个音","label_en":"Three notes between chapters","hint":"音与音之间留出空隙，听它是否给下一句朗读让路","hint_en":"Leave space between the notes and hear whether the next spoken line has room"}
```

## 读者前提与学习目标：这是什么

前提：你能分清干声与垫底音乐，知道响度与峰值的区别。学完要能用一张交付清单把长文本做成能过平台质检的有声书：朗读是唯一主线，音乐只出现在头尾，接缝听不出来。下文的分贝、秒数与采样率都是起点，具体值按平台要求调整。四要素对应四件事：是什么指朗读与音乐的关系，为什么指长听的注意力与质检约束，怎么听出来靠本页 audiolab，哪里容易错在末尾表里逐条排查。

## 为什么这些判据成立

有声书里音乐是客人。旁白一开口就是十几分钟，任何带旋律、带歌词、带明显节拍的垫底都会和语句抢重音，所以正文段通常只留干声，音乐放到章节头尾。章节头用同一条主题做变体，整本书才有统一感；每章换一首新曲，听到第三章就像换了一本书。每章留三五秒环境声，剪辑时用它填缝，接缝才不会一段静、一段有底噪。降噪只去持续噪声，齿音和气口留着，听感才像人。角色对白靠距离、语气与轻微音色区分，变调会像另一个人。一次录一章、当场重录口误，是因为后期拼接很难补回表演的连续性。

```image
{"src":"assets/images/prod-job-audiobook.svg","alt":"有声书制作的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Producing an Audiobook: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先问三件事：有没有角色对白、章节之间要不要过渡、平台允不允许音乐；据此决定正文是否只留干声。
2. 按位置表写音乐：章节头 5–15 秒，章节尾 10–30 秒，正文通常不做，必须做时比人声低 25 dB 以上且去掉旋律。
3. 一次录一章，口误当场重录，每章留三五秒环境声。
4. 降噪只去持续噪声，齿音与气口保留；角色靠距离、语气与轻微音色区分，不靠变调。
5. 音乐单独一轨，句间让 2–3 dB，句中不要起伏；按交付清单核对文件、响度与峰值。
6. 听本页 audiolab 的三个音，音与音之间留空隙，听它是否给下一句朗读让路。

## 具体案例

示例一：章节头音乐。起点写法是一条主题落在章名之后，5–15 秒，抢在第一句朗读之前收住；整本书沿用这条主题的变体。示例二：正文垫底。平台允许时比人声低 25 dB 以上，去掉旋律与歌词，句间让 2–3 dB；若质检不过就撤掉。示例三：接缝处理。每章留三五秒环境声，剪辑时用它填空，避免一段静一段嘶声。三例的共同点是：朗读是主线，音乐只在边缘，接缝靠环境声。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 每章音量不齐 | 响度没按平台目标 | 起点：整章按平台目标统一 |
| 齿音发薄 | 降噪过度 | 起点：只去持续噪声，保留气口 |
| 下一句像从水里冒出 | 音乐在句尾淡出 | 起点：句间让 2–3 dB，句中不动 |
| 角色像换了播音员 | 靠变调区分 | 起点：改距离、语气与轻微音色 |
| 连播时有缝 | 章节起点不一 | 起点：统一起点并留环境声 |
| 转码后峰值过冲 | 只交 WAV | 起点：按平台要求另交 MP3 并复核峰值 |

## 练习与验收标准

练习一：为一章写出音乐位置表，标明头、尾与是否垫底。验收：正文段只留干声或给出低于人声 25 dB 的垫底方案。练习二：录一章并留环境声，再用它填一处剪辑缝。验收：接缝处底噪连续。练习三：按交付清单核对一个章节文件。验收：文件名、采样率、响度与峰值四项全对。三项全过，才说明你把有声书当成了一张可核查的交付清单。

## 相关条目

进一步对照：[[glossary:loudness-normalization]]、[[glossary:noise-floor]]、[[instrument:voice]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Producing an Audiobook">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Producing an Audiobook</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Chapterized long-form narration with a restrained music bed, delivered to pass a platform&#x27;s</text>
  <text x="36" y="94" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">audio check.</text>
  <line x1="36" y1="120" x2="884" y2="120" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="152" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="152" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Narration is the only through-line</text>
  <rect x="36" y="177" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="177" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="200" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="200" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Three places music can go</text>
  <rect x="36" y="225" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="225" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="248" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="248" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Recording, editing and seams</text>
  <rect x="36" y="273" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="273" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="296" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="296" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Delivery checklist</text>
  <rect x="36" y="321" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="321" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="344" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="344" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Where it breaks</text>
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
{"src":"assets/images/prod-job-audiobook-en.svg","alt":"有声书制作的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Producing an Audiobook: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Narration is the only through-line

In an audiobook, music is a guest. A narration runs for ten or fifteen minutes without a break, and any bed with a melody, a lyric or a clear pulse competes with the stress of the sentence. Ask three questions first: is there character dialogue, does the chapter need a transition, and does the platform allow music at all. If the platform checks a mono voice track, keep the body dry and put music only at chapter edges.

## Three places music can go

| Position | Length | Approach | Common problem |
|---|---|---|---|
| Chapter opening | 5–15 s | One statement of the theme, after the chapter title | Steals the first spoken line |
| Chapter ending | 10–30 s | Close without fading to nothing | Cuts the narrator's tail |
| Under the body | Usually none | If required, 25 dB or more below the voice and without melody | Long-form fatigue, failed QC |

Decide the position before writing. Reuse one theme at chapter openings so the book feels whole; a new cue for every chapter makes chapter three feel like a different book.

## Recording, editing and seams

Record one chapter at a time and redo fluffs on the spot. Keep three to five seconds of room tone per chapter and use it to fill edits, or the seam will alternate between silence and hiss. Noise reduction should remove steady noise only; do not squeeze the floor into a pumping void. Keep breaths and sibilance. Distinguish characters by distance, delivery and slight timbre, not pitch shifting. Put music on its own track and drop it 2–3 dB between phrases, never inside a phrase. Reaper, Pro Tools or Audition all work; keep batch processing and loudness reports on file.

## Delivery checklist

- One file per chapter, named with book code, chapter and version
- Mono 44.1 kHz, 24 bit WAV, plus the MP3 the platform asks for
- Half a second to one second of room tone at the head, one to five seconds at the tail, no long gaps in the body
- Chapter loudness on the platform target, peak below its ceiling
- Acceptable noise floor in quiet passages, no metallic residue after cleanup
- First and last lines complete, no swallowed words or half breaths
- Music and dry versions equal length and same start
- A pronunciation sheet for names, places and specialist terms

## Where it breaks

Chapter levels drift and the listener adjusts volume every chapter. Over-reduction thins the sibilance until the voice sounds like it is behind paper. Music fades at the end of a phrase and the next line surfaces from underwater. Pitch-shifted characters sound like a different announcer. Chapters start at different points and the seams show in continuous playback. Only WAV is delivered, the platform wants MP3, and the transcode overshoots. A bed with lyrics fights the narration. The whole book arrives as one file, so the platform cannot chapterize it and the listener cannot jump.

## Prerequisites and learning goals: what this is

You can tell dry narration from a music bed and you know loudness from peak. By the end you should use one delivery checklist to turn long text into an audiobook that passes a platform check: narration is the only through-line, music sits at the chapter edges, and edits leave no seam. Decibels, seconds and sample rates below are starting points; set them to the platform. The four signals map to four questions: what the narration-to-music relationship is, why long listening and QC constrain it, how to hear it in the audiolab, and where it goes wrong in the table at the end.

## Why these criteria hold

In an audiobook, music is a guest. Narration runs ten or fifteen minutes without a break, and any bed with a melody, a lyric or a clear pulse competes with the stress of the sentence, so the body usually stays dry and music moves to the chapter edges. Reusing one theme at chapter openings makes the book feel whole; a new cue per chapter makes chapter three feel like another book. Keep three to five seconds of room tone per chapter and use it to fill edits, or the seam alternates between silence and hiss. Noise reduction should remove steady noise only; keep breaths and sibilance so the voice still sounds human. Distinguish characters by distance, delivery and slight timbre, not pitch shifting. Record one chapter at a time and redo fluffs on the spot, because editing cannot rebuild the continuity of a performance.

## Executable steps: how to hear it

1. Ask three questions first: is there dialogue, does the chapter need a transition, and does the platform allow music; decide whether the body stays dry.
2. Place music by the table: 5–15 seconds at an opening, 10–30 seconds at an ending, none under the body unless it sits 25 dB or more below the voice with no melody.
3. Record one chapter at a time, redo fluffs immediately and keep three to five seconds of room tone.
4. Remove steady noise only; keep sibilance and breaths, and use distance, delivery and slight timbre for characters rather than pitch.
5. Keep music on its own track, drop it 2–3 dB between phrases with no movement inside a phrase, and check files, loudness and peak against the delivery list.
6. Hear the audiolab's three notes with space between them, and ask whether the next spoken line has room.

## A concrete case

Case one, music at a chapter opening. Starting point: one statement of a theme sits after the chapter title for 5–15 seconds and closes before the first spoken line; the book reuses variants of that theme. Case two, a bed under the body. When the platform allows it, keep it 25 dB or more below the voice, remove melody and lyrics, and drop 2–3 dB between phrases; pull it out if QC fails. Case three, seam repair. Keep three to five seconds of room tone per chapter and use it to fill an edit so the floor does not jump from silence to hiss. All three share one rule: narration leads, music stays at the edges, and seams are filled with room tone.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Chapter levels drift | Loudness not set to the platform target | Starting point: match every chapter to the target |
| Sibilance turns thin | Over-reduction | Starting point: remove steady noise only and keep breaths |
| Next line surfaces from underwater | Music faded at the phrase end | Starting point: drop 2–3 dB between phrases, not inside one |
| Characters sound like another announcer | Pitch shifting used | Starting point: use distance, delivery and slight timbre |
| Seams show in playback | Chapters start at different points | Starting point: align starts and add room tone |
| Peak overshoots after transcode | Only WAV delivered | Starting point: also deliver the requested MP3 and recheck peak |

## Exercises and acceptance criteria

Exercise one: write a music placement table for one chapter, marking head, tail and whether a bed is used. Pass: the body is dry or has a bed at least 25 dB below the voice. Exercise two: record a chapter with room tone and use it to fill one edit. Pass: the noise floor stays continuous across the seam. Exercise three: check one chapter file against the delivery list. Pass: name, sample rate, loudness and peak are all correct. Pass all three and you are reading an audiobook as a checkable delivery checklist.

## Related entries

See also: [[glossary:loudness-normalization]], [[glossary:noise-floor]], [[instrument:voice]].
:::

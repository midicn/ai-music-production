---
id: overdubbing
site: prod
cat: A4
title: 叠录
title_en: Overdubbing
summary: 一遍一遍叠上去，难点是让每遍贴住第一遍的时间与呼吸
summary_en: Overdubs only work when each pass locks to the first in time, tuning and breath.
level: standard
tags: [录音, 叠录, 多轨]
tags_en: [recording, overdub, multitrack]
alias: [叠录, 多遍录音, 叠加录音, overdub, overdubbing, stacking takes]
links:
  - "[[glossary:headphone-mix]]"
  - "[[glossary:latency]]"
  - "[[instrument:voice]]"
instances:
  - groove-000545 | 鼓组先录成基准，后续声部都贴着这条拍子叠
  - openscore-000818 | 人声与钢琴分属两轨，叠录顺序决定谁跟谁呼吸
  - mutopia-000234 | 四声部赞美诗适合逐部叠录，最后听纵向和声是否齐
sources:
  - Huber and Runstein, Modern Recording Techniques, overdubbing and cue-mix chapters
  - AES Convention paper on latency and timing in layered studio performance
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="叠录">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">叠录</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">一遍一遍叠上去，难点是让每遍贴住第一遍的时间与呼吸</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">问题</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">信号链</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">摆位与参数</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">听什么</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">常见误解</text>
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
## 问题

乐队不能同时演奏，或一个人要奏几个声部时，录音只能一遍一遍叠上去。难的不是录，而是第二遍要贴住第一遍的时间、音准与呼吸，否则叠得越多越散。

## 信号链

先录基准轨，通常是鼓或吉他，它同时是节拍与和声的参照。之后每一遍通过耳机返送听到已有声部，再把自己的演奏录进新轨。返送、延迟与话筒串音共同决定叠得准不准。

## 摆位与参数

基准轨先定速度与调，全程开节拍。返送里给足已录声部，自己的乐器或人声略低一点。缓冲区压到 64 至 128 采样，让往返延迟落在 10 毫秒内。每遍录完立刻回听，不要攒到最后一起听。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q","bpm":96,"label":"每一遍都要贴住的参考拍","label_en":"The pulse every pass must follow","hint":"先跟着拍子数四拍，再想第二遍要在哪一拍进","hint_en":"Count four beats with it, then decide where the second pass enters"}
```

## 听什么

把基准轨与新轨单独合起来，听音头是否同时到达。再听叠了四遍的合唱或吉他，声部一多，时间差会变成一片模糊的宽，而不是更厚。

## 常见误解

- 叠得越多越厚 → 时间不齐时，叠加只增加模糊。
- 返送越大越好 → 听不清自己，音准与力度先失控。
- 必须一遍录到完美 → 分段录、之后切片，是常规做法。

## 读者前提与学习目标：这是什么

叠录前你只需要知道两件事：一条轨可以单独回放，耳机里听到的已有声部不会自动写进正在录的新轨。不必先弄清复杂的信号路由，但要分清基准、返送与新轨三者的关系。学完应能回答三个问题：叠录是什么，为什么第二遍必须贴住第一遍的时间、音准与呼吸，以及如何用单轨与合听两种方式判断叠得准不准。下文的 64 至 128 采样缓冲区、10 毫秒往返延迟都只是起点和示例，用来建立尺度感，不是固定设置；真正的时间基准来自你手上的基准轨。本节之后的所有判据都围绕三条线：乐手听到什么、延迟有多大、每遍录完是否立刻检查。

## 为什么这些判据成立

先录鼓或吉他作基准，是因为它同时携带节拍与和声，后续每一遍都有了共同的参照。返送里给足已录声部而把自己的乐器略降，是为了让乐手听得清别人的同时还能听见自己；返送一大，听不清自己，音准与力度先失控。缓冲区压到 64 至 128 采样、往返延迟落在 10 毫秒内，是因为延迟一大，乐手听到返送的时刻就晚于自己演奏的时刻，手会不自觉地往后拖，叠出来的音头永远差一截。每遍录完立刻回听，是因为问题在刚录完时最容易定位，攒到最后再听，你既记不清当时听到什么，也不知道该改哪一遍。分段录、之后切片之所以是常规做法，是因为人的注意力有限，把长段落拆成可重来的短段，比一遍录到完美更可靠。声部一多，时间差会变成一片模糊的宽而不是更厚，这是叠加的物理结果，不是听感错觉。

```image
{"src":"assets/images/prod-overdubbing.svg","alt":"叠录的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Overdubbing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先定基准轨：起点是鼓或吉他，定好速度与调，全程开节拍，先把它录稳再往下走。
2. 给乐手做返送：起点是已录声部给足，自己的乐器或人声略低一点，确认既能听见别人也能听见自己。
3. 把缓冲区压到 64 至 128 采样这个起点区间，让往返延迟落在 10 毫秒内；若仍有拖拽感，先查延迟再练演奏。
4. 录第一遍新轨时从一小节开始，起点是看音头是否与基准轨的音头同时到达。
5. 每遍录完立刻回听，起点是把新轨与基准轨单独合起来听，而不是攒到最后一起听。
6. 需要长段落时分录，起点是每段留一个可重来的起句，之后用切片拼成完整一遍。
7. 叠到四遍以上时，起点是暂停并单独听其中两遍，确认宽度来自音色而不是时间差。
8. 回到本页 audiolab，先跟拍子数四拍，再想第二遍在哪一拍进；想象两个音头是否同时落下，若听到一片模糊的宽，说明该遍需要重录而不是再叠一层。

## 具体案例

示例一：groove-000545，鼓组先录成基准，后续声部都贴着这条拍子叠；起点是先把鼓轨录稳，再让每件乐器贴着它进入。示例二：openscore-000818，人声与钢琴分属两轨，叠录顺序决定谁跟谁呼吸；起点是先录钢琴作参照，再让人声贴着它进，然后反过来试一次，比较哪一种呼吸更自然。示例三：mutopia-000234，四声部赞美诗适合逐部叠录，最后听纵向和声是否齐；起点是每叠一部就停下来，把已录的各部单独合起来听音头。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，采样缓冲区的数字只是起点，结论要来自你自己的回听。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 音头一片模糊的宽 | 多遍之间时间不齐 | 起点是暂停，单独合听其中两遍 |
| 演奏总比基准慢一点 | 往返延迟过大 | 起点是把缓冲区压到 64 至 128 采样，确认延迟在 10 毫秒内 |
| 音准与力度先失控 | 返送太大，听不清自己 | 起点是把已录声部略降、自己的乐器略升 |
| 越叠越散 | 每遍都攒到最后才回听 | 起点是改成每遍录完立刻回听 |
| 长段落总在末尾出错 | 一遍录完的压力太大 | 起点是分段录，之后切片拼接 |
| 四遍以后反而变薄 | 时间差被当成宽度 | 起点是减少层数，先让两遍贴住 |

## 练习与验收标准

练习一：用 groove-000545 先录一条鼓基准，再叠一件乐器。验收：能说清基准轨同时提供了节拍与和声，并指出第二遍的音头是否贴住。练习二：在 openscore-000818 上分别用先钢琴后人声、先人声后钢琴两种顺序叠录。验收：能说明叠录顺序如何改变呼吸，而不是只说哪一种更好听。练习三：把缓冲区设在 64 至 128 采样的起点区间外再录一遍，比较拖拽感。验收：能指出延迟如何让人越弹越晚，并说明为什么数字只是起点。练习四：在 mutopia-000234 上逐部叠完四声部，每叠一部都单独合听。验收：能区分更厚与一片模糊的宽，并给出重录哪一遍的判断依据。四项全过，才说明你能把叠录当成可核查的录音决定。

## 相关条目

进一步对照：[[glossary:headphone-mix]]、[[glossary:latency]]、[[instrument:voice]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Overdubbing">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Overdubbing</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Overdubs only work when each pass locks to the first in time, tuning and breath.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">The problem</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Signal chain</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Placement and settings</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What to listen for</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Common misconceptions</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Prerequisites and learning goals: what this is</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why these criteria hold</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps: how to hear it</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting: where it goes wrong</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
```image
{"src":"assets/images/prod-overdubbing-en.svg","alt":"叠录的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Overdubbing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

When a band cannot play together, or one player covers several parts, the recording is built one pass at a time. The difficulty is making each new pass sit with the timing, tuning and breath of the first; the more passes, the easier they drift apart.

## Signal chain

Record a reference part first, usually drums or guitar, carrying the tempo and harmony. Each later pass hears the existing parts through headphones and records to a new track. Cue mix, latency and bleed decide how tight the stack becomes.

## Placement and settings

Set tempo and key with the reference part and run a click throughout. Give the existing parts plenty of level in the cue and keep your own instrument slightly lower. Use a buffer of 64 or 128 samples so latency stays under 10 ms, and listen back after every pass.

```audiolab
{"type": "rhythm", "sig": "4/4", "pattern": "q q q q", "bpm": 96, "label": "The pulse every pass must follow", "label_en": "The pulse every pass must follow", "hint": "先跟着拍子数四拍，再想第二遍要在哪一拍进", "hint_en": "Count four beats with it, then decide where the second pass enters"}
```

## What to listen for

Sum the reference and the new pass alone and hear whether the attacks land together. A four-pass stack turns timing differences into blurry width rather than weight.

## Common misconceptions

- More layers means more weight → without timing, layers only add blur.
- The louder the cue the better → if you cannot hear yourself, pitch and dynamics go first.
- Every pass must be perfect → recording in sections and comping later is normal.

## Prerequisites and learning goals: what this is

Before overdubbing you only need to know two things: a track can be played back on its own, and the parts you hear in the headphones are not automatically written into the new track being recorded. You need no complex routing knowledge, but you must separate the reference, the cue feed and the new track. By the end you should answer three questions: what overdubbing is, why the second pass must match the first in time, tuning and breath, and how to judge tightness using both solo and combined listening. The 64-to-128-sample buffer and the 10 ms round trip below are starting points and examples for a sense of scale, not fixed settings; the real time base comes from your reference track. Every criterion that follows turns on three lines: what the player hears, how large the latency is, and whether each pass is checked immediately.

## Why these criteria hold

Record drums or guitar as the reference first because it carries both pulse and harmony, giving every later pass a common anchor. Give the existing parts plenty of level in the cue while lowering your own instrument so the player hears others without losing themselves; a loud cue costs pitch and dynamics first. Keep the buffer at 64 to 128 samples and the round trip under 10 ms because once latency grows, the player hears the cue later than they play, the hand drifts back, and the attacks never quite land together. Listen back after every pass because problems are easiest to locate right after recording; wait until the end and you neither remember what you heard nor know which pass to change. Recording in sections and comping later is normal because attention is limited, and short repeatable passages beat one perfect take. When parts multiply, timing differences turn into blurry width rather than weight — that is a physical result of summing, not an illusion.

## Executable steps: how to hear it

1. Fix the reference first: start with drums or guitar, set tempo and key, run a click throughout, and record it steady before building anything else.
2. Build the cue: start with the recorded parts at a healthy level and your own instrument or voice slightly lower, confirming you can hear both others and yourself.
3. Set the buffer to the 64-to-128-sample starting range so the round trip stays under 10 ms; if it still feels draggy, check latency before practising more.
4. Record the first new pass from a single bar, starting by checking whether its attack lands with the reference attack.
5. Listen back immediately after each pass, starting by summing the new track with the reference alone rather than waiting for the end.
6. For long passages, record in sections, starting with a fresh entry point for each so they can be comped into one pass.
7. Beyond four passes, pause and solo two of them at a time to confirm the width comes from tone and not timing.
8. Return to the audiolab on this page: count four beats with the pulse, then decide where the second pass enters; picture whether the two attacks fall together. If you hear blurry width, that pass needs re-recording rather than another layer.

## A concrete case

Case one, groove-000545, where the kit is recorded first as the reference and later parts are laid against that pulse: start by making the drum track steady, then bring each instrument in against it. Case two, openscore-000818, where voice and piano occupy separate tracks and the overdub order decides who follows whose breath: start with piano as the reference and let the vocal lean on it, then reverse the order and compare which breathing feels more natural. Case three, mutopia-000234, a four-part hymn suited to part-by-part overdubbing: start by stopping after each part and summing the recorded parts alone to hear the attacks. All three are in this page's instance list and can be re-listened to in the library; no figures beyond hearing are given here, and the buffer numbers are starting points only. The conclusion must come from your own listening.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Attacks turn into blurry width | Passes are not time-aligned | Start by pausing and summing two passes alone |
| Playing always lags the reference | Round-trip latency too large | Start by setting the buffer to 64 to 128 samples and checking the 10 ms figure |
| Pitch and dynamics fail first | Cue too loud, cannot hear yourself | Start by lowering the recorded parts and lifting your own instrument |
| The stack gets looser | Every pass is saved for the end | Start by listening back immediately after each pass |
| Long passages break at the end | One perfect take is too much pressure | Start by recording in sections and comping afterwards |
| It thins out after four passes | Timing difference mistaken for width | Start by reducing layers and making two passes lock first |

## Exercises and acceptance criteria

Exercise one: record a drum reference on groove-000545 and overdub one instrument. Pass: you can state that the reference carries both pulse and harmony, and say whether the second attack lands with it. Exercise two: on openscore-000818, overdub piano-then-vocal and vocal-then-piano. Pass: you can explain how order changes the breathing rather than just saying which sounds better. Exercise three: record once with the buffer outside the 64-to-128-sample starting range and compare the drag. Pass: you can say how latency makes you play later and why the number is a starting point. Exercise four: build all four parts of mutopia-000234 part by part, summing the recorded parts after each. Pass: you can tell weight from blurry width and name which pass needs re-recording. Pass all four and you can treat overdubbing as a checkable recording decision.

## Related entries

See also: [[glossary:headphone-mix]], [[glossary:latency]], [[instrument:voice]].
:::

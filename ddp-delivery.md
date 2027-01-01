---
id: ddp-delivery
site: prod
cat: A8
order: 462
title: DDP 交付
title_en: DDP Delivery
summary: DDP 把整张专辑的音频、PQ 与元数据打成一套可校验的交付物。
summary_en: A DDP packages album audio, PQ data and metadata into one verifiable delivery set.
level: core
tags: [母带, 交付, DDP, CD, 元数据]
tags_en: [mastering, delivery, DDP, CD, metadata]
alias: [DDP, DDP 镜像, 唱片交付, DDP image, CD 母盘]
links:
  - "[[glossary:lufs]]"
  - "[[glossary:mastering]]"
  - "[[glossary:headroom]]"
instances:
  - atepp-003300 | 贝多芬 Op.27 No.1 第一乐章以 Andante 开场，末段直接连到第二乐章，适合看 track mark 怎样放在乐句交界
  - atepp-003310 | 第二乐章与第一乐章之间标 attacca，音乐不停，适合练习零间隙的曲目边界
  - atepp-003319 | 第三乐章 Adagio 收束后接第四乐章，适合检查连奏段落是否被误加静音
  - atepp-003329 | 第四乐章回到 Allegro vivace，适合对照末曲尾音在 DDP 里是否完整保留
sources:
  - Red Book（IEC 60908）— CD-DA 的采样率、位深与通道规格。
  - DDP 2.0 规范与唱片厂交付惯例 — 映像、PQ 与校验文件的组成。
  - ISRC 与 CD-Text 的登记与写入规则 — 对照 IFPI 与国家 ISRC 管理机构的公开说明整理。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="DDP 交付">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">DDP 交付</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">DDP 把整张专辑的音频、PQ 与元数据打成一套可校验的交付物。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">交付包里有什么</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">曲目边界与 attacca</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">一张表看清职责</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">校验与试听</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">会坏在哪里</text>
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
DDP 不是一种音频格式，而是一套交付容器：整张专辑的连续音频、每首的起点与索引、ISRC、CD-Text 与校验信息都在里面。唱片厂拿到它就能直接做玻璃母盘，不必再猜曲序和间隙。

## 交付包里有什么

一个可用的 DDP 通常包含连续音频映像、PQ 描述、元数据与校验文件。音频多为 16 bit / 44.1 kHz 的 PCM，按 Red Book 规格；响度与真峰值在交付前已经定稿，DDP 阶段不再改处理。PQ 描述写曲目起点、索引、间隙与预间隙；元数据写专辑名、艺人、ISRC 与 CD-Text；校验文件用 MD5 或厂方指定的清单。

## 曲目边界与 attacca

曲目边界是最容易出错的地方。贝多芬 Op.27 No.1 的第一、二乐章之间标着 attacca，第三、四乐章也连奏，音乐不停，但 CD 仍需要 track mark。做法是把标记放在乐句交界处，间隙设为零，而不是插入一段静音。反过来，现场录音或歌曲之间需要呼吸时，预间隙与淡入淡出要写进 PQ 表，不能靠后期手改。

## 一张表看清职责

| 交付物 | 负责什么 | 不该放什么 |
| --- | --- | --- |
| DDP 映像 | 连续音频与 PQ | 二次限制、未定稿的混音 |
| PQ 表 | 曲序、索引、间隙 | 凭听感临时改的标记 |
| 元数据 | 专辑、艺人、ISRC、CD-Text | 与版权登记不一致的拼写 |
| 校验文件 | 传输完整性 | 可编辑的音频文件 |

## 校验与试听

交付前把 DDP 当成一张真 CD 来听：从第一首的第一秒听到最后一首的最后一秒，检查曲目起点是否切掉起音、间隙是否多出静音、末首尾音是否被截。再用校验工具比对源文件与映像，确认传输没有改动。厂方回执上的 ISRC 与曲序要逐项对，不要只看文件名。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["E4","G4","C5","B4","G4","E4","C4","G3"],"label":"乐章之间不停顿","label_en":"No silence between movements","hint":"注意句尾没有静音，下一段从弱拍接上","hint_en":"Hear the phrase end without silence and the next idea enter on a weak beat"}
```

## 会坏在哪里

把 24 bit 母带直接塞进 DDP，厂方可能拒收；把未定稿的曲序交出去，改一次就要重做映像；在 DDP 之后再做限制或抖动，等于把已经校验过的文件换掉。DDP 适合专辑与 CD 发行，不适合单曲流媒体上传，也不适合作为唯一归档——还要留分轨、工程与未限制母带。

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道一张 CD 由若干首曲目组成，每首有起点，也需要知道"连续音频"和"曲目标记"不是一回事。你不必先学玻璃母盘工艺，但要分清三件事：DDP 是交付容器而不是音频格式，PQ 表描述曲目边界，校验文件负责传输完整性。学完应该能回答三个问题：DDP 是什么，为什么曲目边界最容易出错，以及怎么把 DDP 当成真 CD 来验收。下面的 16 bit / 44.1 kHz、MD5 都只是起点和示例，用来说明常见规格，不是所有厂方的统一要求；真正的规格要按厂方回执确认。本节之后的所有判据都围绕三条线：交付物是否齐全、边界是否落在乐句交界、校验是否对得上。

## 为什么这些判据成立
DDP 不是音频格式而是交付容器，它把连续音频、起点与索引、ISRC、CD-Text 与校验信息打在一处；唱片厂拿到它就能直接做玻璃母盘，不必再猜曲序与间隙。音频多为 16 bit / 44.1 kHz 的 PCM，按 Red Book 规格，但响度与真峰值在交付前已经定稿，DDP 阶段不再改处理——在 DDP 之后再做限制或抖动，等于把已经校验过的文件换掉。PQ 描述写曲目起点、索引、间隙与预间隙，元数据写专辑、艺人、ISRC 与 CD-Text，校验文件用 MD5 或厂方指定清单；四者各管一件事，所以不能互相替代。曲目边界之所以最容易出错，是因为音乐上的"不停"与 CD 上的"必须有 track mark"并不矛盾：attacca 处只要把标记放在乐句交界、间隙设为零，就既保留了音乐又满足了格式。需要呼吸时，预间隙与淡入淡出要写进 PQ 表，不能靠后期手改，否则映像与描述会不一致。把 DDP 当真 CD 从头听到尾，是因为只有完整播放才能发现起点切了起音、间隙多了静音、末首尾音被截。DDP 也不等于归档：还要留分轨、工程与未限制母带。

```image
{"src":"assets/images/prod-ddp-delivery.svg","alt":"DDP 交付的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for DDP Delivery: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先核对交付包是否齐全：起点是连续音频映像、PQ 描述、元数据与校验文件四项，缺一项就不能交付。
2. 确认音频规格：起点是按 Red Book 的 16 bit / 44.1 kHz PCM 准备，并确认响度与真峰值已经定稿；不要在 DDP 阶段再处理。
3. 在 attacca 处把 track mark 放在乐句交界，起点是间隙设为零，而不是插入静音。
4. 需要呼吸的边界，起点是把预间隙与淡入淡出写进 PQ 表，而不是后期手改映像。
5. 逐项对照职责表：起点是检查 PQ 表没有凭听感临时改的标记、元数据拼写与版权登记一致、校验文件不是可编辑音频。
6. 把 DDP 当真 CD 从头听到尾：起点是第一首第一秒到最后一首最后一秒，检查起点是否切掉起音、间隙是否多出静音、末首尾音是否被截。
7. 用校验工具比对源文件与映像，起点是确认传输没有改动；再逐项核对厂方回执上的 ISRC 与曲序，不要只看文件名。
8. 回到本页 audiolab，听句尾没有静音、下一段从弱拍接上；若你能说出标记该落在哪里，判据已经可用。

## 具体案例
示例一：贝多芬 Op.27 No.1 第一乐章以 Andante 开场，末段直接连到第二乐章，适合看 track mark 怎样放在乐句交界；起点是把标记落在乐句呼吸处、间隙设为零，再听连接是否自然。示例二：第二乐章与第一乐章之间标 attacca，音乐不停，适合练习零间隙的曲目边界；起点是比较零间隙与插入静音两版，确认哪一版保留了原意。示例三：第三乐章 Adagio 收束后接第四乐章，适合检查连奏段落是否被误加静音；起点是听收束后的静音段是否来自误操作。示例四：第四乐章回到 Allegro vivace，适合对照末曲尾音在 DDP 里是否完整保留；起点是从最后一首第一秒听到最后一秒，确认尾音没有被截。四首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，规格与清单都只是起点。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 厂方拒收 | 把 24 bit 母带直接塞进 DDP | 起点是按 Red Book 规格准备 16 bit / 44.1 kHz 映像 |
| 曲序改一次就重做 | 未定稿的曲序交了出去 | 起点是先定稿再生成映像 |
| 校验不过 | DDP 之后又做了限制或抖动 | 起点是保持校验过的文件不再改动 |
| attacca 处多出静音 | 把 track mark 当成插静音 | 起点是把标记放在乐句交界、间隙设为零 |
| 回执与曲序不符 | 只看了文件名 | 起点是逐项核对 ISRC 与曲序 |
| 起音被切或尾音被截 | 没有当真 CD 完整听过 | 起点是从第一首第一秒听到最后一秒 |
| 只有 DDP 没有别的 | 把 DDP 当成唯一归档 | 起点是另留分轨、工程与未限制母带 |

## 练习与验收标准
练习一：列出交付包四项，并说出各自负责什么。验收：能说明映像、PQ、元数据、校验不能互相替代。练习二：在一个 attacca 段落上做出零间隙与插静音两版。验收：能说清标记该落在乐句交界。练习三：把 DDP 当真 CD 完整听一遍，记录起点、间隙与末首尾音的问题。验收：能指出至少一处边界问题并给出修正。练习四：核对一份回执上的 ISRC 与曲序。验收：能说明为什么不能只看文件名，且能说出 DDP 不是唯一归档。四项全过，才说明你能把 DDP 当成可核查的交付流程。

## 相关条目

进一步对照：[[glossary:lufs]]、[[glossary:mastering]]、[[glossary:headroom]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="DDP Delivery">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">DDP Delivery</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">A DDP packages album audio, PQ data and metadata into one verifiable delivery set.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What the package contains</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Track edges and attacca</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Who does what</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Check and listen</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Where it goes wrong</text>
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
DDP is not an audio format but a delivery container: one continuous album image, track starts and indices, ISRC, CD-Text and checksums. A plant can cut glass from it without guessing the running order or the gaps.

```image
{"src":"assets/images/prod-ddp-delivery-en.svg","alt":"DDP 交付的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for DDP Delivery: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What the package contains

A usable DDP usually holds a continuous audio image, a PQ description, metadata and a checksum file. The audio is commonly 16-bit / 44.1 kHz PCM to Red Book; loudness and true peak are final before delivery, and no processing changes at the DDP stage. PQ carries track starts, indices, gaps and pre-gaps; metadata carries album, artist, ISRC and CD-Text; the checksum is MD5 or whatever the plant specifies.

## Track edges and attacca

Track edges are the usual failure point. In Beethoven's Op. 27 No. 1 the first two movements are marked attacca and the third runs into the fourth, so the music never stops, yet the CD still needs track marks. Put the marks at phrase boundaries with zero gap instead of inserting silence. When a live recording or a song sequence does need air, write the pre-gap and fades into the PQ sheet rather than fixing them by hand later.

## Who does what

| Item | Carries | Must not contain |
| --- | --- | --- |
| DDP image | Continuous audio and PQ | A second limiter pass, an unfinalised mix |
| PQ sheet | Order, indices, gaps | Marks moved by ear at the last minute |
| Metadata | Album, artist, ISRC, CD-Text | Spellings that disagree with registrations |
| Checksum | Transfer integrity | An editable audio file |

## Check and listen

Audition the DDP as a real CD, from the first second of track one to the last second of the finale. Check that no start clips an attack, no gap adds silence and no ending is cut. Compare source and image with a checksum tool. Then check every ISRC and track number on the plant's receipt, not just the file names.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["E4", "G4", "C5", "B4", "G4", "E4", "C4", "G3"], "label": "No silence between movements", "label_en": "No silence between movements", "hint": "注意句尾没有静音，下一段从弱拍接上", "hint_en": "Hear the phrase end without silence and the next idea enter on a weak beat"}
```

## Where it goes wrong

A 24-bit master dropped into a DDP may be rejected. An unfinalised running order means rebuilding the image. Limiting or dithering after the DDP replaces a file that was already verified. DDP suits albums and CD release, not a single-track streaming upload, and not archiving on its own; keep stems, sessions and the unlimited master as well.

## Prerequisites and learning goals: what this is
Before reading, you only need to know that a CD holds several tracks, each with a start, and that continuous audio and track marks are not the same thing. You need no glass-mastering knowledge, but you must separate three things: a DDP is a delivery container rather than an audio format, the PQ sheet describes track edges, and the checksum guards transfer integrity. By the end you should answer three questions: what a DDP is, why track edges fail most often, and how to accept a DDP by treating it as a real CD. The 16-bit / 44.1 kHz and MD5 below are starting points and examples of common practice, not uniform requirements; real specifications follow the plant's receipt. Every criterion that follows turns on three lines: whether the delivery set is complete, whether edges land at phrase boundaries, and whether the checksum matches.

## Why these criteria hold
A DDP is a delivery container rather than an audio format: it packages continuous audio, starts and indices, ISRC, CD-Text and checksums in one place, so a plant can cut glass without guessing the order or gaps. The audio is commonly 16-bit / 44.1 kHz PCM to Red Book, but loudness and true peak are final before delivery and no processing changes at the DDP stage — limiting or dithering afterwards replaces a file that was already verified. PQ carries starts, indices, gaps and pre-gaps; metadata carries album, artist, ISRC and CD-Text; the checksum is MD5 or what the plant specifies. Each does one job, so they cannot replace one another. Track edges fail most often because musical "never stops" and the CD's "must have a track mark" are not in conflict: at an attacca, putting the mark at a phrase boundary with a zero gap keeps both the music and the format. When air is needed, pre-gaps and fades belong in the PQ sheet rather than hand edits, or the image and description disagree. Listening to the DDP as a real CD from start to finish matters because only a complete play reveals a clipped attack, an added silence or a cut ending. A DDP is also not an archive: keep stems, sessions and the unlimited master as well.

## Executable steps: how to hear it
1. Check the delivery set is complete: start with the continuous image, PQ description, metadata and checksum file; a missing item blocks delivery.
2. Confirm the audio specification: start with Red Book 16-bit / 44.1 kHz PCM and confirm loudness and true peak are final; do no processing at the DDP stage.
3. At an attacca, put the track mark at the phrase boundary, starting with a zero gap rather than inserting silence.
4. Where air is needed, start by writing the pre-gap and fades into the PQ sheet rather than hand-editing the image.
5. Work through the responsibility table: start by checking the PQ sheet has no last-minute marks by ear, metadata spelling agrees with registrations, and the checksum is not an editable audio file.
6. Audition the DDP as a real CD from start to finish: start with the first second of track one through the last second of the finale, checking clipped attacks, added silence and cut endings.
7. Compare source and image with a checksum tool, starting by confirming transfer did not change anything; then check every ISRC and track number on the plant's receipt, not just file names.
8. Return to the audiolab on this page and hear the phrase end without silence and the next idea enter on a weak beat. If you can say where the mark belongs, the criteria are working.

## A concrete case
Case one, the first movement of Beethoven's Op. 27 No. 1, which opens Andante and leads straight into the second: it suits seeing where a track mark sits at a phrase boundary. Start by placing the mark at the breath with a zero gap, then hear whether the join is natural. Case two, the second movement marked attacca with the first, where the music never stops: it suits practising a zero-gap edge; compare zero gap with inserted silence and decide which keeps the intent. Case three, the third movement's Adagio closing into the fourth: it suits checking whether a legato passage was given silence by mistake; listen for a silent stretch after the cadence. Case four, the fourth movement returning to Allegro vivace: it suits checking that the last track's tail survives intact in the DDP; listen from the first second of the last track to its final second. All four are in this page's instance list and can be re-listened to in the library; no figures beyond what can be heard are given here, and the specifications and lists are starting points.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| Plant rejects the delivery | A 24-bit master dropped into DDP | Start by preparing 16-bit / 44.1 kHz PCM to Red Book |
| Order change rebuilds everything | Unfinalised running order delivered | Start by finalising the order before generating the image |
| Checksum fails | Limiting or dithering after the DDP | Start by leaving the verified file untouched |
| Silence added at attacca | Track mark treated as a silence | Start by putting the mark at the phrase boundary with zero gap |
| Receipt disagrees with order | Only file names checked | Start by checking every ISRC and track number |
| Attack clipped or ending cut | Never auditioned as a real CD | Start by listening from the first second to the last |
| DDP is the only copy | DDP mistaken for an archive | Start by keeping stems, sessions and the unlimited master too |

## Exercises and acceptance criteria
Exercise one: list the four items in the delivery set and say what each carries. Pass: you can explain why image, PQ, metadata and checksum cannot replace one another. Exercise two: make zero-gap and silent versions of an attacca passage. Pass: you can say why the mark belongs at the phrase boundary. Exercise three: audition a DDP as a real CD and note problems at starts, gaps and the final tail. Pass: you can identify at least one edge problem and its fix. Exercise four: check ISRCs and track numbers against a receipt. Pass: you can explain why file names are not enough and that the DDP is not the only archive. Pass all four and you can treat DDP as a checkable delivery process.

## Related entries

See also: [[glossary:lufs]], [[glossary:mastering]], [[glossary:headroom]].
:::

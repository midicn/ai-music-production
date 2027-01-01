---
id: job-foley
site: prod
cat: D
order: 522
title: 拟音
title_en: Foley
summary: 用道具和表演对上画面，交同步、无底噪的拟音轨。
summary_en: Props and performance locked to picture, delivered as clean, sync-accurate Foley tracks.
level: standard
tags: [流程, 拟音, 影视后期, 同步]
tags_en: [workflow, foley, post-production, sync]
alias: [拟音, foley, 拟音棚, 脚步拟音]
links:
  - "[[glossary:sound-design]]"
  - "[[glossary:reverb]]"
  - "[[instrument:drum-kit]]"
instances:
  - groove-000007 | 六十五拍的慢速鼓型，间隔宽，可对照脚步与动作的落点
  - groove-000002 | 八十六拍的灵魂乐鼓型，起音清楚，适合练动作与声音的同步
  - oga-000076 | 八秒的四小节鼓型，短而完整，可参考一次性动作的收尾
  - oga-000031 | 五十七秒、只有三十九个音的循环，留白多，可对照拟音轨该留多少空气
sources:
  - SMPTE ST 12-1 — 时间码（Time and Control Code）的帧率与同步口径。
  - Vanessa Theme Ament, The Foley Grail：The Art of Performing Sound for Film, Games, and Animation（Focal Press）— 拟音棚、道具与表演方法。
  - iZotope RX 官方文档 — De-noise、De-click 与频谱修复的使用边界。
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
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="拟音">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">拟音</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">用道具和表演对上画面，交同步、无底噪的拟音轨。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">拟音是表演，不是找素材</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">从道具到轨道</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">同步点清单</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">棚里的声音怎么保真</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">什么时候不该补拟音</text>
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
## 拟音是表演，不是找素材

脚步、衣物、开门、放下杯子，这些声音的说服力来自表演：重量、节奏、犹豫、克制。素材库能给环境层和远处的声音，给不了「这个人踮着脚走过湿地板」。先看锁定画面，列出动作表和每个动作要传达的信息，再决定用哪些道具。观众听不出拟音，只会觉得这个人真实或不真实。

## 从道具到轨道

按动作表准备道具：不同鞋底、布料、钥匙、门锁、杯碟。棚里铺好对应地面，脚步在固定位置原地演，别跟着画面走动。传声器距离固定，录干声，保留动作之间的自然间隔。每一条按动作切，不按整场切，同步点写进标记。轻高通去掉低频轰鸣，用 RX 或同类工具少量去噪，混响留到混音阶段。脚步、衣物、道具分轨，后期才能单独调。

## 同步点清单

- 脚跟落地与画面接触同帧，最多差一帧
- 衣物声比动作晚一到两帧，不提前
- 道具放下先有接触声，再有滑动声
- 每次脚步有变化，不复制同一条
- 用力声只在动作需要时加
- 关门有锁舌与门框两段
- 动作之间保留环境声，不切出真空
- 拟音不与对白抢中频

## 棚里的声音怎么保真

小振膜电容或动圈都行，近讲，避开强反射面；地面铺厚毯，墙面用吸音板压住拍手声。监听用封闭耳机，别把棚的回声当成素材。录 48 kHz、24 bit，保留原始 take 与同步标记。底噪要低于对白轨，否则一叠上去就听到棚的嘶声。降噪只去持续成分，布料和纸张的细碎声一压就假。

## 什么时候不该补拟音

画面没锁定就录，剪辑一改全废；用库音效代替表演，脚步像飘在地上；每条脚步同一 take，听感机械；拟音盖住对白；混响烘得太湿，和场景不匹配；棚的底噪比对白高；动作与声音差两三帧，观众说不出哪里怪；把拟音和音乐混成一轨交，混音师无法单独处理；降噪过度，布料声变成纸片。

```audiolab
{"type":"instrument","drum":"35","synth":"perc","phrase":["35","35","35"],"label":"三下脚步的间隔","label_en":"Three footsteps and the space between","hint":"听三下的间隔是否均匀，再想画面里哪一步该重一点","hint_en":"Hear whether the spacing is even, then decide which step in the picture should land harder"}
```

## 读者前提与学习目标：这是什么

前提：你能把画面锁定的动作逐条列出，知道帧与同步点的意思。学完要能用一张同步清单交出可同步、无底噪的拟音轨：脚跟与接触同帧，衣物稍晚，动作之间留环境声。下文的帧数、采样率与分贝都是起点，具体值按项目调整。四要素对应四件事：是什么指表演与同步本身，为什么指画面的连续性与底噪约束，怎么听出来靠本页 audiolab，哪里容易错在末尾表里逐条排查。

## 为什么这些判据成立

拟音是表演，不是找素材。素材库能给环境层与远处的声音，给不了这个人踮着脚走过湿地板；说服力来自重量、节奏、犹豫与克制。画面没锁定就录，剪辑一改全废，所以先看锁定画面再列动作表。脚步在固定位置原地演，传声器距离固定，录干声，保留动作之间的自然间隔，后期才能单独调。脚跟落地与画面同帧，是因为观众对接触点最敏感；衣物声比动作晚一到两帧，是因为布料总是跟着身体走。每一条脚步都要有变化，复制同一条会机械。混响留到混音阶段，因为棚的空间不是场景的空间。

```image
{"src":"assets/images/prod-job-foley.svg","alt":"拟音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Foley: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 看着锁定画面列动作表，写清每个动作要传达的信息，再决定道具。
2. 棚里铺对应地面，脚步在固定位置原地演，传声器距离固定，录干声。
3. 每一条按动作切，不按整场切，同步点写进标记；脚跟同帧，衣物晚一到两帧。
4. 道具先接触再滑动，关门有锁舌与门框两段，用力声只在需要时加。
5. 轻高通去低频轰鸣，少量去噪，混响留到混音；脚步、衣物、道具分轨。
6. 听本页 audiolab 的三下脚步，先听间隔是否均匀，再想画面里哪一步该重一点。

## 具体案例

示例一：脚步段落。起点写法是同一段路走三遍，每遍重量与节奏略有不同，脚跟与画面同帧，不复制同一 take。示例二：衣物与道具。衣物声比动作晚一到两帧，杯子先有接触声再有滑动声，关门有锁舌与门框两段。示例三：棚里保真。小振膜电容近讲，地面铺厚毯，墙面吸音，录 48 kHz、24 bit，底噪低于对白轨。三例的共同点是：先表演后同步，干声分轨，底噪压在对白之下。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 剪辑一改全废 | 画面没锁定就录 | 起点：等锁定后再列动作表 |
| 脚步像飘着 | 用库音效代替表演 | 起点：棚里按重量演，不找素材 |
| 听感机械 | 每条脚步同一 take | 起点：每遍改重量与节奏 |
| 观众说不出哪里怪 | 声画差两三帧 | 起点：脚跟对齐接触帧，衣物晚一到两帧 |
| 棚的嘶声出现 | 底噪高于对白 | 起点：降到底噪之下，只去持续噪声 |
| 布料变纸片 | 降噪过度 | 起点：保留细碎声，少量去噪 |

## 练习与验收标准

练习一：看一段锁定画面列出动作表，标出每个动作的道具与同步点。验收：每个动作都有道具与帧位置。练习二：走三遍同一段路，每遍改一个参数。验收：三遍的重量或节奏都不同。练习三：听自己录的一条，指出底噪与对白轨的关系。验收：底噪低于对白，且细碎声还在。三项全过，才说明你把拟音当成了一张可核查的同步清单。

## 相关条目

进一步对照：[[glossary:sound-design]]、[[glossary:reverb]]、[[instrument:drum-kit]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Foley">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Foley</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Props and performance locked to picture, delivered as clean, sync-accurate Foley tracks.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Foley is a performance, not a search</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">From prop to track</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Sync checklist</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Keeping the recording clean</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">When not to add Foley</text>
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
{"src":"assets/images/prod-job-foley-en.svg","alt":"拟音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Foley: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Foley is a performance, not a search

Footsteps, cloth, a door, a cup set down: these sounds persuade through performance, through weight, pace, hesitation and restraint. A library can supply ambience and distant sound, but not the sense of someone tiptoeing across a wet floor. Watch the locked picture, list the actions and what each one has to say, then choose the props. The audience does not hear Foley; they only decide whether the person feels real.

## From prop to track

Prepare props from the action list: different soles, fabrics, keys, locks, cups and plates. Lay the matching floor in the studio and perform footsteps in place rather than walking with the picture. Keep the microphone distance fixed, record dry and preserve the natural gaps between actions. Cut each take by action, not by scene, and mark the sync points. Use a gentle high-pass against rumble, light noise reduction in RX or a similar tool, and leave reverb for the mix. Keep footsteps, cloth and props on separate tracks so they can be balanced later.

## Sync checklist

- Heel contact on the same frame as the picture, within one frame at most
- Cloth arrives one or two frames after the move, never before
- A prop makes contact before it slides
- Every step differs; no take is copied
- Effort sounds appear only where the action needs them
- A door close has both latch and door frame
- Room tone stays between actions, with no vacuum
- Foley does not fight dialogue in the midrange

## Keeping the recording clean

Either a small-diaphragm condenser or a dynamic microphone works; stay close and avoid hard reflective surfaces. Cover the floor with thick rug and tame the walls with absorbers so a handclap does not ring. Monitor on closed headphones and do not mistake the room for the source. Record 48 kHz, 24 bit and keep the original takes with sync marks. The noise floor must sit below the dialogue track, or the studio hiss arrives with every layer. Remove steady noise only; over-clean cloth and paper turn into thin sheets.

## When not to add Foley

Recording before picture lock wastes every take when the cut changes. Library effects instead of performance make the feet float. One take for every step sounds mechanical. Foley covers dialogue. Too much reverb does not match the space. The studio floor is louder than the dialogue. Sound and action drift two or three frames and the viewer cannot say why it feels wrong. Foley is mixed into the music stem, so the mixer cannot separate it. Over-reduction turns cloth into paper.

## Prerequisites and learning goals: what this is

You can list the actions in a locked picture one by one and you know what a frame and a sync mark are. By the end you should use one sync checklist to deliver clean, sync-accurate Foley: heel contact on the frame, cloth arriving slightly later, and room tone between actions. Frame counts, sample rates and decibels below are starting points; set them to the project. The four signals map to four questions: what performance and sync are, why picture continuity and the noise floor constrain them, how to hear it in the audiolab, and where it goes wrong in the table at the end.

## Why these criteria hold

Foley is a performance, not a search. A library can supply ambience and distant sound, but not the sense of someone tiptoeing across a wet floor; persuasion comes from weight, pace, hesitation and restraint. Recording before picture lock wastes every take when the cut changes, so watch the locked picture and list the actions first. Perform footsteps in place with a fixed microphone distance, record dry and preserve the natural gaps so the parts can be balanced later. Heel contact lands on the same frame because viewers are most sensitive to the contact point; cloth arrives one or two frames late because fabric follows the body. Every step must differ, since a copied take sounds mechanical. Leave reverb for the mix, because the studio is not the scene.

## Executable steps: how to hear it

1. Watch the locked picture and list an action sheet, writing what each action must say before choosing props.
2. Lay the matching floor in the studio, perform footsteps in place with a fixed microphone distance and record dry.
3. Cut each take by action, not by scene, and mark sync points: heel on the frame, cloth one or two frames late.
4. Let a prop make contact before it slides, give a door both latch and frame, and add effort sounds only where needed.
5. Use a gentle high-pass against rumble, light noise reduction only, and leave reverb for the mix; keep footsteps, cloth and props on separate tracks.
6. Hear the audiolab's three footsteps: first whether the spacing is even, then which step in the picture should land harder.

## A concrete case

Case one, a footsteps passage. Starting point: walk the same stretch three times, varying weight and pace a little, with the heel on the contact frame and no copied take. Case two, cloth and props. Cloth arrives one or two frames late, a cup makes contact before it slides, and a door close has both latch and frame. Case three, keeping the room clean. Use a close small-diaphragm condenser, cover the floor with thick rug, tame the walls with absorbers, record 48 kHz and 24 bit, and keep the floor below the dialogue. All three share one rule: perform before syncing, track dry and separate, and keep the floor under the dialogue.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Every take wasted after an edit | Recorded before picture lock | Starting point: list actions only after lock |
| Feet sound like they float | Library effects instead of performance | Starting point: perform weight in the studio, do not search |
| Mechanical feel | Same take for every step | Starting point: vary weight and pace each pass |
| Viewer cannot say what feels wrong | Sound and action drift two or three frames | Starting point: align heel to contact, cloth one or two frames late |
| Studio hiss arrives with the layers | Floor above the dialogue | Starting point: lower it and remove steady noise only |
| Cloth turns into paper | Over-reduction | Starting point: keep the fine detail and use light cleanup |

## Exercises and acceptance criteria

Exercise one: list an action sheet from a locked picture with a prop and sync point for each. Pass: every action has a prop and a frame position. Exercise two: walk the same stretch three times, changing one parameter each pass. Pass: weight or pace differs on all three. Exercise three: listen to one of your takes and describe its floor against the dialogue track. Pass: the floor sits below the dialogue and the fine detail remains. Pass all three and you are reading Foley as a checkable sync checklist.

## Related entries

See also: [[glossary:sound-design]], [[glossary:reverb]], [[instrument:drum-kit]].
:::

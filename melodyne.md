---
id: melodyne
site: prod
cat: C
order: 22
title: Melodyne（音高与时值编辑）
title_en: Melodyne (Pitch and Timing Editing)
summary: 把音频拆成音符来处理，音高、时值与共振峰各自可动。
summary_en: Audio becomes notes, with pitch, timing and formants edited as separate dimensions.
level: core
tags: [插件, 音高, 时值, 编辑]
tags_en: [plugin, pitch, timing, editing]
alias: [Melodyne, Celemony Melodyne, DNA, 音高编辑, 音频转 MIDI]
tool_kind: plugin
tool_vendor: Celemony
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [混音, 修复, 编曲]
tool_verified: 2026-10-30
links:
  - "[[glossary:pitch]]"
  - "[[instrument:voice]]"
  - "[[instrument:popular-voice]]"
instances:
  - thesession-022200 | 爱尔兰传统曲调独奏，装饰音密集，拆成音符后能逐个改时值（C1）。
  - musicnet-000020 | 巴赫大提琴组曲前奏，单声部、连奏多，音符边界清楚，适合练时值拉伸（C1）。
  - mutopia-000005 | 阿瓜多古典吉他练习曲，同时有旋律与低音，多声部识别是否干净一听就知道（C1）。
  - essen-000009 | 《茶田山歌》，自由节拍的山歌，音符切分与呼吸位置都要手动确认（C1）。
sources:
  - Celemony 官方产品页的音符编辑、多声部识别与 ARA 说明，参考公开资料。
  - 音频转 MIDI 与共振峰编辑的常见做法；编辑惯例是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Melodyne（音高与时值编辑）">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Melodyne（音高与时值编辑）</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">把音频拆成音符来处理，音高、时值与共振峰各自可动。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">适用工作</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">原理</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">怎么听出来</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">边界与坑</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败案例与排查</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">替代与搭配</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">上手路径</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## 读者前提与学习目标

你需要一条自己录的、音准大致可用的人声或独奏音频，一个支持相应编辑方式的宿主，以及一副能听清起音与呼吸的监听；不需要先懂算法，但要能听出哪个音起得早、哪个音收得晚。读完应当会做四件事：说清音符对象与连续波形有什么不同；判断某条素材该修、该留还是该换工具；用一条起点流程完成"检测—改时值—改音高—回听"；在表格里认出误拆、共振峰跑偏与 ARA 往返这几类失败并给出动作。写到的参数都是起点，先立住这条，才不会把"修平了"误当成"修好了"。

## 适用工作

- 把一条唱得可以的声乐轨逐音修到可用，保留原有的语气。
- 把独奏的连奏改得更平均，或故意做出人性的推拉。
- 改音符时值与位置，让演奏和节拍对齐而不切碎音频。
- 在多声部素材上单独移动一个声部，做和声调整或改错音。
- 把音频转成 MIDI，拿去换音色或做编曲草稿。
- 修共振峰与颤音，改变音色的粗细与稳定度。

适用场景的判据：素材的音高与节奏轮廓对、只需要逐音调整时，它是直接工具；素材本身跑调严重、或需要实时修音时，它的离线编辑方式就不是最短路。选型的关键不是"能不能修"，而是修完之后语气还在不在。

## 原理

软件先做音高与瞬态的检测，把连续的音频切成一个个音符对象。每个对象带音高、起点、时长、共振峰与音量等参数，编辑时只改这些参数，再按原相位重建波形。多声部识别会尝试把同时发声的音分开，干净的单声部最稳，密集混音会出错。音符分离阈值可调，太高会把颤音拆成多个音，太低会并掉经过音。ARA 模式下它直接读宿主的时间线，不用把音频传进传出；不支持 ARA 的宿主则走桥接或独立应用。

这条原理决定了一个重要判断：编辑对象是"音符"而不是"波形片段"，所以改时值时音与音之间的气口会一起被拉伸，改音高时共振峰会跟着走。把这两件事分开听，就能判断一次编辑是否越界。检测阈值作为起点，先看它有没有把颤音拆开，再决定要不要调；每一步都在回听中确认，而不是一次设好就批量处理。

```image
{"src":"assets/images/prod-melodyne.svg","alt":"Melodyne（音高与时值编辑）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Melodyne (Pitch and Timing Editing): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，把 essen-000009 这类自由节拍的人声导入，先只做检测，不改任何参数，逐个确认音符边界是否落在真实的起音上。第二步，选一个音，把时值起点往回收一点，听气口是否还自然；这是时值编辑的最小验证。第三步，在 musicnet-000020 这类连奏单声部上，把两个相邻音的边界作为起点前后挪动，听哪一个位置最接近原演奏的呼吸。第四步，改一个音的音高，先只动半音范围内的量，听共振峰有没有跟着变粗或变亮；变化明显就先动共振峰再回听。第五步，在 mutopia-000005 这类同时有旋律与低音的素材上试多声部识别，起点只分两个声部，看低音有没有被拆到旋律里。第六步，把 thesession-022200 这类装饰音密集的片段做一次时值拉伸，听装饰音是否被吞掉。第七步，如果宿主支持 ARA，直接在时间线上做一次往返，确认位置没跑；不支持就导出音频再导入，把往返次数控制到最少。每步只改一个维度，改完回听一次。

## 具体案例

库里的四条都能核查，但都不是 Melodyne 的工程文件。essen-000009《茶田山歌》是自由节拍的山歌，音符切分与呼吸位置都要手动确认：用它练检测，起点逐句确认边界，听错切是否出现在气口而不是音符中间。musicnet-000020 是巴赫大提琴组曲前奏，单声部、连奏多、边界清楚：用它练时值拉伸，起点把一个音的起点往前挪一点，听弓法呼吸是否还在。mutopia-000005 是阿瓜多古典吉他练习曲，同时有旋律与低音：用它检验多声部识别是否干净，起点只分两个声部，听低音有没有混进旋律。thesession-022200 是爱尔兰传统曲调独奏，装饰音密集：用它检查检测阈值，起点用中等阈值，看装饰音是被保留还是被并成一个音。这些曲目提供可播放的参照，不能替你判断自己素材的检测结果。

## 怎么听出来

把回听集中在三个点上。第一听起音：音符边界对不对，全在起音那一瞬；起点把检测结果放大看，逐个听边界是否落在真实起音上，落在音中间就会产生"被剪过"的听感。第二听气口：时值改动最容易伤到呼吸，起点只把一个音收短一点，听音与音之间的空白是否还像人吹出来的；空白变得整齐反而更假。第三听共振峰：音高改动后音色会跟着走，起点只动半音以内的量，听声音有没有变粗；变粗了就先修共振峰，不要继续移音高。三处都听清了，再判断这次编辑是保留还是撤回。

## 边界与坑

- 多声部识别不是万能，混响重、失真多或声部交叠时会把音符分错，改之前要逐段核对。
- 编辑越深，重建痕迹越明显；大幅改时值会让起音变软，大幅移调会改变共振峰。
- ARA 支持因宿主与版本而异，不支持的工程只能导出音频再导入，往返次数要控制。
- 功能按版本分档，多声部与音频转 MIDI 不是每个档位都有，买前先确认。
- 工程采样率变化后要重新分析，旧编辑会错位。
- 它不做实时处理，现场修音要用别的工具。
- 批量处理之前先在一句上确认检测，错切会被批量复制到整条轨。
- 修完先与原始素材做一次 A/B，确认语气还在，再决定交付哪一版。

## 失败案例与排查

下面几种情形在音符级编辑里最常见。左列是听到的现象，中列是被忽略的环节，右列是可执行的核查动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 颤音被拆成一串小音符 | 音符分离阈值设得太高 | 把阈值往回降到起点附近，重新检测一句 |
| 经过音被并进相邻音 | 阈值太低或音太密 | 提高阈值，或手动切开那一个音 |
| 起音听起来被剪过 | 音符边界落在音中间 | 把边界挪到真实起音处再听 |
| 时值改完后呼吸变整齐 | 拉伸幅度过大 | 只收短一点，保留气口的不规则 |
| 移调后声音变粗 | 共振峰跟着音高走了 | 先修共振峰，再小步移调 |
| 多声部里低音跑到旋律轨 | 识别在密集段出错 | 起点只分两个声部，逐段确认 |
| ARA 往返后位置对不上 | 宿主与版本支持不一致 | 核对版本，必要时改为分轨交付 |
| 采样率变了以后编辑错位 | 工程采样率改过 | 按新采样率重新分析一遍 |

## 替代与搭配

Auto-Tune 更适合实时与快速修音；ReVoice Pro 擅长对白与双轨对齐；Cubase 的 VariAudio 与 Logic 的 Flex Pitch 是宿主内置的同类功能。取舍判据：要实时或快速出结果，先试 Auto-Tune；要对白与双轨对齐，看 ReVoice Pro；要留在宿主里做轻量修正，用 VariAudio 或 Flex Pitch；要逐音可动、共振峰与时值分开，才值得单独配 Melodyne。它常与压缩、均衡串成一条链：先用它做音符级编辑，再收动态与音色。改实时演出就用不上它。

## 上手路径

先学音符对象的边界与检测，再学时值与音高的分开编辑，最后学多声部与 ARA 工作流。配合「音高」「人声」「流行唱法」三篇读。把这一顺序当成验证顺序：每学一层，就在前面那条素材上做一次回听，能说清改了什么再往下。

## 练习与验收标准

验收看动作，不看说法。第一，能说清音符对象与波形片段的区别。第二，能在一句人声上确认检测边界落在真实起音上。第三，能只改一个音的时值并保持气口自然。第四，能说明共振峰为什么会跟着音高走，并做一次修正。第五，能在两条参照素材里分别演示干净与错误的识别。第六，能在表格八种症状里认出至少三种并给出动作。六项里独立做到五项，就可以把音符级编辑用进自己的混音；做不到的回到对应那一节。

```audiolab
{"type":"instrument","gm":"Flute","synth":"blown","phrase":["D4","E4","F4","A4","G4","F4","D4"],"label":"一条待拆音符的旋律","label_en":"A line to split into notes","hint":"先听每个音的起音，再想时值拉伸后气口会落在哪里","hint_en":"Hear each onset first, then imagine where the breath lands after timing is stretched"}
```

## 相关条目

进一步对照：[[glossary:pitch]]、[[instrument:voice]]、[[instrument:popular-voice]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Melodyne (Pitch and Timing Editing)">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Melodyne (Pitch and Timing Editing)</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Audio becomes notes, with pitch, timing and formants edited as separate dimensions.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Prerequisites and learning goals</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Jobs it covers</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How it works</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Concrete cases</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What to listen for</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Limits and traps</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Alternatives and pairings</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">First three things to learn</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
```image
{"src":"assets/images/prod-melodyne-en.svg","alt":"Melodyne（音高与时值编辑）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Melodyne (Pitch and Timing Editing): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a recording of your own whose pitch and rhythm are broadly right, a host that supports the relevant editing mode, and monitors that reveal onsets and breaths; you do not need the algorithm first, but you must be able to hear which note starts early and which one ends late. By the end you should be able to say how a note object differs from continuous waveform; judge whether a take should be edited, left alone or handed to another tool; run one starting workflow from detection through timing, pitch and playback; and recognise mis-splitting, formant drift and ARA round trips in the table and name an action for each. Every number below is a starting point. Fix that idea first or "flattened" will keep being mistaken for "fixed".

## Jobs it covers

- Tune a usable vocal take note by note while keeping its original delivery.
- Even out a soloist's legato, or push and pull it deliberately for a human feel.
- Move note timing and duration so a performance sits on the beat without cutting the audio.
- Shift one voice inside polyphonic material for harmony fixes or wrong notes.
- Convert audio to MIDI for a different sound or an arrangement sketch.
- Edit formants and vibrato to change weight and steadiness.

State the selection criterion: when the pitch and rhythmic outline are right and only note-by-note adjustment is needed, this is the direct tool; when the take is seriously out of tune or needs real-time correction, offline editing is not the shortest route. The question is not whether it can fix the take, but whether the delivery survives the fix.

## How it works

The software detects pitch and transients and cuts continuous audio into note objects. Each object carries pitch, onset, duration, formant and level, and editing changes those values before rebuilding the waveform with the original phase. Polyphonic detection tries to separate simultaneous notes; clean single lines are reliable, dense mixes are not. The note-separation threshold is adjustable: too high splits vibrato into several notes, too low merges passing tones. In ARA mode it reads the host timeline directly without exporting audio; hosts without ARA use a bridge or the standalone application.

That principle drives one important judgement: the edit target is a "note", not a waveform slice, so changing timing stretches the breaths between notes and changing pitch drags the formants with it. Listening for those two effects separately tells you whether an edit has gone too far. Use the detection threshold as a starting point: check first whether it has split vibrato, then decide whether to move it. Confirm each step in playback rather than setting once and processing in bulk.

## Executable steps

First, import a free-meter vocal like essen-000009 and only run detection, changing nothing; confirm note by note that boundaries fall on real onsets. Second, take one note and pull its timing start slightly shorter, hearing whether the breath still sounds natural; this is the minimal timing check. Third, on a clean legato line like musicnet-000020, move the boundary between two adjacent notes from its starting point and hear which position best matches the original bowing breath. Fourth, change one note's pitch by no more than a semitone at first and hear whether the formants follow, making the voice thicker or brighter; if they do, correct formants before listening again. Fifth, on material with both melody and bass such as mutopia-000005, try polyphonic detection starting with two voices and see whether the bass gets pulled into the melody. Sixth, run one timing stretch on a dense ornament passage like thesession-022200 and hear whether the ornaments are swallowed. Seventh, if the host supports ARA, make one round trip on the timeline and confirm the position did not move; otherwise export and re-import, keeping round trips to a minimum. Change one dimension at a time and play back after each.

## Concrete cases

All four references can be checked, but none is a Melodyne project. essen-000009, a mountain song in free metre, needs manual confirmation of note breaks and breath positions: use it to practise detection, confirming boundaries phrase by phrase and listening for wrong cuts in the breath rather than inside a note. musicnet-000020 is the prelude of a Bach cello suite with clean single-line legato: use it for timing, moving one onset slightly earlier and hearing whether the bowing breath survives. mutopia-000005 is an Aguado guitar study with melody and low voice together: use it to check polyphonic detection, starting with two voices and listening for bass leaking into the melody. thesession-022200 is a densely ornamented Irish tune: use it to check the detection threshold, starting mid-range and hearing whether ornaments are kept or merged. These tracks provide playable references; they cannot tell you the detection result on your own material.

## What to listen for

Focus playback on three points. First the onset: whether a boundary is right is decided in that instant, so zoom in on the detection result and hear whether each boundary sits on a real attack; one in the middle of a note creates a "cut" impression. Second the breath: timing edits most easily damage breathing, so shorten one note slightly and hear whether the gap between notes still sounds human; a gap that becomes even sounds less natural, not more. Third the formants: pitch changes drag timbre with them, so move less than a semitone and hear whether the voice gets thicker; if it does, correct the formants before moving pitch further. Once all three are clear, decide whether to keep or undo the edit.

## Limits and traps

- Polyphonic detection is not universal. Heavy reverb, distortion or overlapping voices cause misassignment, so verify each section before editing.
- Deep edits leave traces: large timing changes soften attacks, and large pitch moves alter formants.
- ARA support varies by host and version; sessions without it must export and re-import, so limit the round trips.
- Features are tiered, and polyphony plus audio-to-MIDI are not in every edition; confirm before buying.
- Changing a project's sample rate requires re-analysis, and old edits land in the wrong place.
- It does not process in real time, so live tuning needs another tool.
- Confirm detection on one phrase before batch processing, or a wrong cut gets copied across the whole track.
- A/B against the original after editing and confirm the delivery is still there before deciding which version to hand over.

## Failure cases and troubleshooting

These are the detours most common in note-level editing. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Vibrato splits into a string of small notes | Note-separation threshold is too high | Lower the threshold back towards the starting point and re-detect one phrase |
| Passing tones merge into neighbours | Threshold too low or notes too dense | Raise the threshold or split that note by hand |
| An onset sounds cut | Boundary falls inside the note | Move the boundary to the real attack and listen again |
| Breathing becomes too even after timing edits | Stretch was too large | Shorten only slightly and keep the irregular breath |
| Voice gets thicker after pitch move | Formants followed the pitch | Correct formants first, then move pitch in small steps |
| Bass lands in the melody track | Detection failed in a dense passage | Start with two voices and confirm section by section |
| Position drifts after an ARA round trip | Host and version support differ | Check versions, or deliver stems instead |
| Edits misalign after a sample-rate change | Project sample rate was changed | Re-analyse at the new sample rate |

## Alternatives and pairings

Auto-Tune is better for real-time and quick fixes. ReVoice Pro excels at dialogue and double alignment. VariAudio in Cubase and Flex Pitch in Logic are the built-in equivalents. The trade-off: for real-time or fast results, try Auto-Tune; for dialogue and double alignment, look at ReVoice Pro; for light in-host correction, use VariAudio or Flex Pitch; pay for a separate Melodyne only when you need notes you can move individually with timing and formants apart. Melodyne usually handles note-level editing first, then compression and EQ finish the track. For live performance it is not the tool.

## First three things to learn

Learn how note objects are detected, then edit timing and pitch separately, then work with polyphony and ARA. Read the site's pages on pitch, the voice and popular voice alongside it. Treat that order as a verification order: at each layer, play back the material above and only move on once you can say what changed.

## Practice and acceptance criteria

Judge actions, not claims. One: say how a note object differs from a waveform slice. Two: confirm on one vocal phrase that detection boundaries fall on real onsets. Three: change one note's timing while keeping the breath natural. Four: explain why formants follow pitch and make one correction. Five: demonstrate clean and failed detection on two references. Six: recognise at least three of the eight symptoms in the table and give an action for each. Manage five of the six independently and note-level editing is ready for your mixes; revisit the relevant section for the rest.

```audiolab
{"type":"instrument","gm":"Flute","synth":"blown","phrase":["D4","E4","F4","A4","G4","F4","D4"],"label":"一条待拆音符的旋律","label_en":"A line to split into notes","hint":"先听每个音的起音，再想时值拉伸后气口会落在哪里","hint_en":"Hear each onset first, then imagine where the breath lands after timing is stretched"}
```

## Related entries

See also: [[glossary:pitch]], [[instrument:voice]], [[instrument:popular-voice]].
:::

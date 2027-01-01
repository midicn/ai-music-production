---
id: fabfilter-pro-c
site: prod
cat: C
order: 12
title: Pro-C（压缩）
title_en: Pro-C (Compression)
summary: 把动态管住而不改音色，风格预设给的是动作方式。
summary_en: Dynamic control that leaves the tone alone, with styles that describe behaviour rather than genre.
level: standard
tags: [插件, 压缩, 动态, 混音]
tags_en: [plugin, compression, dynamics, mixing]
alias: [Pro-C, FabFilter Pro-C, 压缩插件, compressor plugin]
tool_kind: plugin
tool_vendor: FabFilter
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [混音, 母带, 录音]
tool_verified: 2026-10-30
links:
  - "[[glossary:compressor]]"
  - "[[glossary:sidechain]]"
  - "[[glossary:parallel-compression]]"
instances:
  - groove-000007 | 65 BPM 的摇滚鼓循环，底鼓与军鼓瞬态间隔大，起音与释放的设定一听就分晓（C1）
  - pdmx-000007 | 莫扎特第四十交响曲，弦乐与木管的强弱起伏大，适合看整体动态被收住多少（C1）
  - musicnet-000020 | 巴赫第三无伴奏大提琴组曲前奏，单声部弓压变化连续，适合旁观压缩动作（C1）
sources:
  - FabFilter 官方产品页的风格、膝点、前视与侧链说明（公开资料）。
  - 压缩器起音、释放与增益补偿的常用取值，参考混音惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Pro-C（压缩）">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Pro-C（压缩）</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">把动态管住而不改音色，风格预设给的是动作方式。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">适用工作</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">原理</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">边界</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">替代</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">上手</text>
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
## 适用工作

把一条人声压到句句可闻，又不必逐字画音量。给旁白或播客做温和的电平控制，句尾不忽然掉下去。让贝斯在整首歌里保持同一存在感，低音不忽然冒头。在总线上把几件乐器粘在一起，让它们听起来像在同一间屋子。用侧链让底鼓出现时低频让路，做电子与流行里的呼吸感。用并行压缩补密度，同时保住原轨的瞬态。

## 原理

压缩器读的是超过阈值的电平，按比率缩小，再用起音与释放决定动作快慢。Pro-C 的风格旋钮改的是这套动作的曲线：有的释放带程序依赖，有的拐点更软，对应人声、总线或母带常见的做法。膝点决定拐弯的圆滑程度，前视提前看信号，侧链输入可挂 EQ 做频率选择性触发。干湿比让并行压缩在一个插件里完成。自动增益只是把输出补回响度，不改变压缩本身。比率低于 2 比 1 时更像电平整形，高于 8 比 1 才开始接近限幅。

## 边界

- 它偏干净，想要 1176 或 LA-2A 那种染色，它给不了；风格名是动作描述，不是年代复刻。
- 前视越长延迟越大，录音监听时要把延迟补偿算进去。
- 它是单频段压缩，低频触发导致高频一起被压时，需要多段或侧链 EQ，不是加更多比率能解决。
- 串联两个单段压缩不会变成多段，频段之间仍然互相牵动。
- 侧链触发用立体声还是单声道要统一，否则左右会轮流让路。
- 自动增益容易让人误以为「更响就是更好」，A/B 时要把两版响度对齐再判断。
- 过采样与高内部精度会提高 CPU，几十轨都挂时先算清代价。
- 它是插件，工程交接要确认对方装了同一款，否则只能打印音频。

## 替代

要染色看 Waves CLA-2A 与 CLA-76；要极灵活的比率、前视与侧链滤波看 DMG Compassion；预算有限时 TDR Kotelnikov 可做母带级干净压缩。它常跟在 Pro-Q 后面：先修频段，再管动态，最后用限幅器收顶。

## 上手

先学阈值与比率的配合，再学起音释放对瞬态的影响，最后学增益补偿与并行。配合「压缩器参数」「侧链」「并行压缩」三篇读。

## 读者前提与学习目标

读这篇之前，你需要听得出一条人声的强弱起伏、鼓点的瞬态，以及总线被压住时粘在一起和被压扁的区别；也要知道阈值、比率、起音与释放各自改变什么。如果还分不清起音快慢对瞬态的影响，先读「压缩器参数」。学完这篇，你应该能回答：什么时候需要压缩、什么时候其实该回去修频段；起音与释放如何按素材决定；以及怎么在 A/B 时不被自动增益骗到。文中的数值都是起点或示例。

```image
{"src":"assets/images/prod-fabfilter-pro-c.svg","alt":"Pro-C（压缩）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pro-C (Compression): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 复制原始轨道并全部旁通，固定监听电平。
2. 把阈值从高往低扫，只让峰值附近的电平触发，作为起点。
3. 比率先设低一些作为起点，观察增益减少量，不要一次推到接近限幅。
4. 用鼓或人声判断起音：慢起音留下瞬态，快起音削掉敲击感；按素材选，而不是按风格名选。
5. 释放按节奏设定，起点是让增益在两个音之间回到零，避免抽气或尾音被带起来。
6. 做增益补偿并对齐响度后 A/B。需要密度又不想丢瞬态时，用干湿比在一个插件里做并行。
7. 最后在整曲里核对，确认低频触发没有把高频一起压下去。

## 具体案例

用库里的 groove-000007（65 BPM 摇滚鼓循环）做起音释放练习：底鼓与军鼓瞬态间隔大，先把起音放慢听军鼓还在不在，再把释放缩短听有没有抽气。用 pdmx-000007（莫扎特第四十交响曲）看整体动态被收住多少：弦乐与木管起伏大，比较压缩前后强奏与弱奏的落差。用 musicnet-000020（巴赫第三无伴奏大提琴组曲前奏）旁观单声部的弓压变化，确认压缩动作跟的是演奏而不是噪声。三首都可按实例在库中回放复核。

## 怎么听出来：参数与听感的对应

| 参数动作 | 听感变化 | 验证办法 |
|---|---|---|
| 阈值降低 | 更多电平进入压缩 | 看增益减少量，听强奏是否被收 |
| 比率提高 | 超过阈值的部分被压得更平 | 与原始轨等响 A/B |
| 起音变快 | 瞬态被削、声音变软 | 用军鼓敲击判断 |
| 释放变长 | 声音变粘，可能抽气 | 在鼓点间听呼吸声 |
| 开并行 | 密度上来、瞬态保留 | 对比干湿两条 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 低频一响高频就掉 | 单频段被低频触发 | 用侧链 EQ 或用多段，不要加比率 |
| 声音一直在抽气 | 释放太短 | 延长释放，按节奏重设 |
| 人声变软没力气 | 起音太快 | 放慢起音，留下瞬态 |
| 两版响度不等 | 自动增益在起作用 | 对齐响度后再 A/B |
| 想要 1176 的染色却得不到 | 它是干净取向 | 换染色压缩器，别靠风格旋钮硬找 |

## 练习与验收标准

练习一：在 groove-000007 上用一条压缩器把军鼓瞬态留住，同时收住峰。验收：慢起音与快起音各做一版，你能指出哪版保留了敲击。练习二：在 pdmx-000007 上把强奏与弱奏落差压缩约一半（起点值），验收：整曲回放时落差仍在，但没有一段被压死。练习三：用干湿比做一次并行，验收：密度增加而瞬态仍在，且 A/B 响度一致。


## 四问自检：是什么、为什么、怎么听出来、哪里容易错

收尾时用四句话自检。是什么——这页解决的是哪一类具体工作，而不是一张功能清单；为什么——判据来自工作流、参数与听感的对应，不是名字或价格；怎么听出来——用实例里的真实曲目做等响 A/B，先对齐响度再判断；哪里容易错——版本、授权、交接与主观响度差是最常见的翻车点。四句都写得出来，才算把判据学会。

```audiolab
{"type":"instrument","drum":"36","phrase":["36","38","42","46","42","38","36"],"label":"一组鼓点，听瞬态","label_en":"A drum pattern to hear transients","hint":"先听军鼓的敲击，再想慢起音会削掉多少、快释放会不会抽气","hint_en":"Hear the snare hit first, then imagine what a slow attack removes and where a fast release pumps"}
```

## 相关条目

进一步对照：[[glossary:compressor]]、[[glossary:sidechain]]、[[glossary:parallel-compression]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Pro-C (Compression)">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Pro-C (Compression)</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Dynamic control that leaves the tone alone, with styles that describe behaviour rather than</text>
  <text x="36" y="94" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">genre.</text>
  <line x1="36" y1="120" x2="884" y2="120" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="152" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="152" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Jobs it covers</text>
  <rect x="36" y="177" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="177" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="200" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="200" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How it works</text>
  <rect x="36" y="225" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="225" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="248" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="248" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Limits</text>
  <rect x="36" y="273" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="273" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="296" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="296" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Alternatives</text>
  <rect x="36" y="321" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="321" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="344" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="344" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">First three things</text>
  <rect x="36" y="369" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="369" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="392" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="392" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Reader prerequisites and learning goals</text>
  <rect x="36" y="417" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="417" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="440" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="440" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps</text>
  <rect x="36" y="465" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="465" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="488" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="488" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Concrete cases</text>
  <rect x="36" y="513" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="513" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="536" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="536" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How to hear it: mapping parameters to sound</text>
  <rect x="36" y="561" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="561" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="584" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="584" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## Jobs it covers

Keep a vocal audible in every phrase without drawing volume. Level narration or a podcast without letting the end of each sentence fall away. Hold a bass at one presence level so it stops jumping out between sections. Glue instruments on a bus so they sound like one room. Duck low end under the kick with a sidechain, the breathing motion of pop and electronic music. Add density with parallel compression while transients survive.

## How it works

It reads level above a threshold, scales it by a ratio, and uses attack and release to set how fast it moves. The style control changes the shape of that motion: some styles tie release to the material and bend more softly, which is why some settings suit vocals or a master. Knee sets how rounded the corner is, lookahead reads ahead, and the sidechain input can take an EQ for frequency-selective triggering. A dry/wet control makes parallel compression possible inside one instance. Auto gain only restores output loudness, not the compression itself. A ratio below 2 to 1 shapes level; above 8 to 1 it approaches limiting.

## Limits

- For the colour of an 1176 or LA-2A, this is the wrong box; style names describe behaviour, not vintage emulation.
- Longer lookahead adds latency; count it in when tracking with direct monitoring.
- It is single-band. When a low note pulls the whole spectrum down, the fix is multiband work or a filtered sidechain, not more ratio.
- Two single-band compressors in series do not become multiband; the bands still pull on each other.
- Decide whether the sidechain trigger is stereo or mono, or left and right take turns ducking.
- Auto gain invites the mistake of hearing louder as better; match levels before choosing between two versions.
- Oversampling and high precision cost CPU, so dozens of instances need budget.
- It is a plugin; confirm the other studio has it before handing over, or print audio.

## Alternatives

Waves CLA-2A and CLA-76 supply colour. DMG Compassion offers flexible ratio, lookahead and sidechain filtering. TDR Kotelnikov is a clean mastering option. Pro-C usually follows Pro-Q: fix the bands, control the dynamics, then let a limiter catch the top.

## First three things

Learn threshold against ratio, attack and release against transients, then gain compensation and parallel use. Read the pages on compressor parameters, sidechain and parallel compression alongside it.

## Reader prerequisites and learning goals

Before reading, you should hear the rise and fall of a vocal line, the transient of a drum hit, and the difference between a bus that is glued and one that is squashed. You should also know what threshold, ratio, attack and release each change. If attack and release still sound alike, read compressor parameters first. By the end you should be able to answer: when compression is needed and when the real fix is a frequency decision; how the material decides attack and release; and how auto gain can fool an A/B. All values below are starting points or examples.

## Executable steps

1. Duplicate the original and bypass everything; fix the monitoring level.
2. Sweep the threshold from high to low so only peaks near the top trigger, as a starting point.
3. Set a low ratio to start and watch gain reduction; do not jump near limiting.
4. Judge attack with drums or voice: a slower attack leaves the transient, a faster one softens the hit; choose by material, not by style name.
5. Set release by rhythm, starting where gain returns to zero between hits, avoiding pumping or lifted tails.
6. Compensate gain, match loudness, then A/B. For density without losing transients, use the dry/wet for parallel compression inside one instance.
7. Check in the full song that a low trigger is not pulling the highs down with it.

## Concrete cases

Use groove-000007 (a 65 BPM rock drum loop) for attack and release: kick and snare transients are far apart, so slow the attack and hear whether the snare survives, then shorten the release and listen for pumping. Use pdmx-000007 (Mozart Symphony No. 40) to see how much overall dynamic is caught: strings and woodwinds swing widely, so compare the loud-to-quiet gap before and after. Use musicnet-000020 (Bach's Cello Suite No. 3 prelude) to watch a single line's bow pressure, confirming the compressor follows playing rather than noise. All three can be replayed from the library instances.

```image
{"src":"assets/images/prod-fabfilter-pro-c-en.svg","alt":"Pro-C（压缩）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pro-C (Compression): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Parameter action | What changes | How to verify |
|---|---|---|
| Lower threshold | More level enters compression | Watch gain reduction; hear whether loud notes are caught |
| Higher ratio | Above-threshold material flattens | A/B at matched loudness |
| Faster attack | Transients soften, sound gets softer | Judge by a snare hit |
| Longer release | Sound gets stickier, may pump | Listen between hits |
| Parallel blend | Density rises, transients survive | Compare dry and wet |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Low notes make highs drop | Single band triggered by lows | Use a filtered sidechain or multiband, not more ratio |
| Constant pumping | Release too short | Lengthen release; set by rhythm |
| Vocal soft and lifeless | Attack too fast | Slow attack to keep the transient |
| Unequal loudness | Auto gain at work | Match levels before A/B |
| Wanted 1176 colour but got none | It is a clean design | Use a colouring compressor, not the style control |

## Exercises and acceptance criteria

Exercise one: on groove-000007, keep the snare transient while catching peaks with one compressor. Pass when you can make a slow and a fast attack version and name which kept the hit. Exercise two: on pdmx-000007, halve the loud-to-quiet gap as a starting value. Pass when the gap survives full-song playback with no section crushed. Exercise three: do a parallel pass with dry/wet. Pass when density rises, transients stay, and A/B loudness matches.


## Self-check: what it is, why it works, how to hear it, where it goes wrong

Close with four sentences. What it is: the specific job this page helps with, not a feature list. Why it works: the criteria come from workflow, parameters and what you hear, not from names or prices. How to hear it: use the real tracks in the instance list for level-matched A/B. Where it goes wrong: versions, licensing, handoff and unequal loudness are the common failures. If all four can be written in your own words, the criteria are learned.

```audiolab
{"type":"instrument","drum":"36","phrase":["36","38","42","46","42","38","36"],"label":"一组鼓点，听瞬态","label_en":"A drum pattern to hear transients","hint":"先听军鼓的敲击，再想慢起音会削掉多少、快释放会不会抽气","hint_en":"Hear the snare hit first, then imagine what a slow attack removes and where a fast release pumps"}
```

## Related entries

See also: [[glossary:compressor]], [[glossary:sidechain]], [[glossary:parallel-compression]].
:::

---
id: fabfilter-pro-q
site: prod
cat: C
order: 11
title: Pro-Q（动态均衡）
title_en: Pro-Q (Dynamic EQ)
summary: 频段能跟着电平自己动，修共振与压齿音各走一步。
summary_en: Bands that move with level, so a resonance or a sibilant can be tamed without a second processor.
level: standard
tags: [插件, 均衡, 动态均衡, 混音]
tags_en: [plugin, EQ, dynamic EQ, mixing]
alias: [Pro-Q, FabFilter Pro-Q, 动态均衡, dynamic EQ, 均衡插件]
tool_kind: plugin
tool_vendor: FabFilter
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [混音, 母带, 声音设计]
tool_verified: 2026-10-30
links:
  - "[[glossary:dynamic-eq]]"
  - "[[glossary:eq]]"
  - "[[glossary:sidechain]]"
instances:
  - atepp-001124 | 肖邦《第一叙事曲》的钢琴，低音区厚、高音区亮，适合练分段衰减与窄带处理（C1）
  - musicnet-000067 | 贝多芬第十五弦乐四重奏，四件乐器挤在中频，窄带动作很容易听出（C1）
  - cyberhymnal-000003 | 赞美诗《Child Divine》，长音和声稳定，适合分辨静态衰减与动态段（C1）
sources:
  - FabFilter 官方产品页的频段、动态处理与相位模式说明，参考公开资料。
  - 参量均衡与动态均衡的常见用法；混音惯例是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Pro-Q（动态均衡）">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Pro-Q（动态均衡）</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">频段能跟着电平自己动，修共振与压齿音各走一步。</text>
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

把录好的钢琴、弦乐或人声里固定的共振削掉，不必重录。给某件乐器开一条窄带，让它在副歌里露出来，而不整体提亮。把现场录音里空调与低频轰鸣的一段单独收掉，句子其余部分不动。压住只在强奏时出现的低频堆积或齿音，弱奏时保持原样。在总线上分中、侧处理，修单声道兼容问题。母带前做最后一遍清理，低频、浑浊、刺耳各归一段。

## 它怎么工作

每个频段是一个参量滤波器，中心频率、增益、Q 与斜率独立可调。频段还能挂上动态检测：信号超过阈值时按设定的范围增减，等于把压缩动作限制在一条窄带上。频谱抓取把鼠标停在频谱上就能落一个段，省去猜频率。最小相位模式延迟低，线性相位模式保住相位关系但要付出前摇延迟。中侧模式让中间与两侧分开处理，代价是单声道回放时要再核对一次。增益补偿可以按段或整体生效，A/B 时先对齐响度再判断。

## 哪里会坑你

- 动态段不是压缩器。范围开得太大，弱奏和强奏会像两套 EQ，音色在句子里忽明忽暗。
- 线性相位模式的前摇延迟在录音和现场不能用；零延迟模式在低频仍有相位偏移。
- 段数多、每段都开动态时 CPU 明显上升，几十个实例的工程会先卡在它这里。
- 中侧处理会把两侧的噪声也分开，宽度感可能变假，单声道回放要再核一次。
- 它是插件，没有硬件版。工程交给别人前要确认对方装了同一插件，否则只能导出音频或交截图。
- 频谱显示的时间窗短，低频分辨率有限，看图形不能代替听。

## 换成什么

TDR Nova 也有动态段，免费档就能做窄带控制；需要更多段数与相位模式时看 DMG Equilibrium；通道条式的用法可看 iZotope Neutron。它常与 Pro-C 串联：先用动态段修共振，再用压缩器管整体电平。

## 先学三件事

先学 Q 与增益的配合，再学动态段的阈值与范围，最后学增益补偿与 A/B。配合「均衡器的三种形态」「动态均衡」「侧链」三篇读。

## 读者前提与学习目标

读这篇之前，你需要能听出一条轨道里固定的共振与只在强奏出现的堆积有什么区别，也要知道参量均衡的中心频率、增益与 Q 各自改变什么。如果还分不清窄带与宽带的听感，先读「均衡器的三种形态」。学完这篇，你应该能回答三件事：什么时候静态衰减就够、什么时候必须让频段跟着电平动；面对一条人声或钢琴先动哪一段、后动哪一段；A/B 时怎么不被响度差骗到。文中所有数值都是起点或示例，不是厂家推荐值，也不是唯一正确的设置。

```image
{"src":"assets/images/prod-fabfilter-pro-q.svg","alt":"Pro-Q（动态均衡）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pro-Q (Dynamic EQ): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先复制一份原始轨道，把插件全部旁通，固定监听电平，确认所听即所得。
2. 在频谱上找到问题区域并落一个窄带，Q 先取中等偏窄作为起点，增益先做小幅衰减，不要一上来就挖深。
3. 单独听这段频带，确认它确实是问题源；如果不是，撤销这一步而不是继续加段。
4. 只有当问题随强弱变化时才给这一段挂动态：阈值设在问题刚好出现的电平，范围先给小值作为起点，再逐步放大到强奏被收住而弱奏基本不动。
5. 每段都做一次增益补偿，A/B 时把两版响度对齐，再判断好坏。
6. 最后做单声道核对与整曲回放，确认没有在句子里造成忽明忽暗。

## 具体案例

用库里的 atepp-001124（肖邦《第一叙事曲》的钢琴）做分段练习：这条录音低音区厚、高音区亮。先只处理低音区的堆积，确认高音区没有跟着变暗；再在高音区找一个只在强奏出现的刺点，比较静态衰减与动态段在弱奏时的差别。用 musicnet-000067（贝多芬第十五弦乐四重奏）做窄带辨识：四件乐器挤在中频，窄带一扫就能听出是哪一件被推起来；把 Q 再收窄，确认只动那一条线而不是整段中频。两首都可以在库的播放器中逐段回放，结论可复核。

## 怎么听出来：参数与听感的对应

| 参数动作 | 听感上的变化 | 验证办法 |
|---|---|---|
| Q 变窄 | 影响范围收小，只剩一个点被削 | 把中心频率左右扫动，听问题是否跟着走 |
| 增益加深 | 该段能量下降，但也可能丢失质感 | 与原始轨做等响 A/B |
| 动态范围加大 | 强奏被压住，弱奏保持原样 | 把整段电平拉低约 6 dB 再听动作是否减少 |
| 切换线性相位 | 相位关系保留，但出现前摇 | 在鼓点前找预响，录音与现场改回最小相位 |
| 开中侧处理 | 宽度变化，单声道可能变薄 | 切到单声道核对 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 音色在句子里忽明忽暗 | 动态段范围过大 | 把范围减半，分别重听强弱两句 |
| 处理后更响却更疲劳 | 两版响度不一致 | 对齐响度后再做 A/B |
| 低频发空、瞬态前有预响 | 用了线性相位模式 | 录音与现场改用最小相位或零延迟 |
| 单声道回放变薄 | 中侧处理把两侧噪声分开 | 切回单声道核对宽度 |
| 对方听到的与你不同 | 插件版本或授权不一致 | 交音频或确认同版本 |

## 练习与验收标准

练习一：在 atepp-001124 上只用三个以内的频段，做出一次可 A/B 的清理。验收标准是两版响度差落在你刚好能察觉的范围内，且弱奏的音色没有被改变。练习二：在 musicnet-000067 上用一条动态段只处理强奏的共振。验收标准是把电平拉低约 6 dB 后这条段的动作明显减少。练习三：在 cyberhymnal-000003 上比较静态与动态两种做法。验收标准是你能说出哪一句适合静态、哪一句适合动态，并解释原因。三项都通过，才算把这篇的判据学会。


## 四问自检：是什么、为什么、怎么听出来、哪里容易错

收尾时用四句话自检。是什么——这页解决的是哪一类具体工作，而不是一张功能清单；为什么——判据来自工作流、参数与听感的对应，不是名字或价格；怎么听出来——用实例里的真实曲目做等响 A/B，先对齐响度再判断；哪里容易错——版本、授权、交接与主观响度差是最常见的翻车点。四句都写得出来，才算把判据学会。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","G3","C4","E4","G4"],"label":"待分段的钢琴和弦","label_en":"A piano chord to divide into bands","hint":"先听低音区的堆积，再想哪一段该用动态、哪一段只需静态衰减","hint_en":"Hear the low-mid build-up first, then decide which band needs dynamics and which needs a static cut"}
```

## 相关条目

进一步对照：[[glossary:dynamic-eq]]、[[glossary:eq]]、[[glossary:sidechain]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Pro-Q (Dynamic EQ)">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Pro-Q (Dynamic EQ)</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Bands that move with level, so a resonance or a sibilant can be tamed without a second</text>
  <text x="36" y="94" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">processor.</text>
  <line x1="36" y1="120" x2="884" y2="120" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="129" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="152" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="152" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What it finishes for you</text>
  <rect x="36" y="177" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="177" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="200" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="200" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How it works</text>
  <rect x="36" y="225" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="225" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="248" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="248" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Where it bites</text>
  <rect x="36" y="273" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="273" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="296" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="296" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What to swap in</text>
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
## What it finishes for you

Remove a fixed resonance from a recorded piano, string section or voice without another take. Lift one instrument with a narrow band so it reads in the chorus without brightening the whole mix. Remove air-conditioning rumble from one stretch of a location take and leave the rest alone. Hold a low-mid build-up or a sibilant that appears only on loud notes, leaving quiet phrases untouched. Correct mono compatibility by treating mid and side separately on a bus. Do a last pass before mastering, with low end, mud and harshness each on its own band.

## How it works

Each band is a parametric filter with independent frequency, gain, Q and slope. A band can also carry a dynamics detector: when the signal crosses a threshold, gain moves within a set range, which confines the action to one narrow region. Spectrum grab places a band where you point, so you stop guessing at frequencies. Minimum-phase mode keeps latency low; linear-phase mode preserves phase relationships at the cost of pre-ring and added delay. Mid/side mode processes the centre and the sides separately, at the price of a mono check afterwards. Gain compensation works per band or across the curve, so match loudness before an A/B.

## Where it bites

- A dynamic band is not a compressor. With a wide range, quiet and loud phrases sound like two different EQs, and the timbre breathes within a line.
- Linear-phase mode adds latency that rules it out for tracking and live use; zero-latency mode still shifts phase at low frequencies.
- Many bands with dynamics enabled raise CPU noticeably; a session with dozens of instances will choke here first.
- It is a plugin with no hardware counterpart; before handing a session over, confirm the other studio owns it or print audio.
- The spectrum display uses a short window and resolves lows poorly; the graph does not replace listening.

## What to swap in

TDR Nova also offers dynamic bands and covers narrow control in its free tier. DMG Equilibrium suits projects that need more bands and flexible phase modes. iZotope Neutron is the channel-strip route. Pro-Q usually runs into Pro-C: the dynamic bands fix resonances, then the compressor handles overall level.

## First three things

Learn Q against gain, then a dynamic band's threshold and range, then gain compensation and A/B. Read the pages on EQ shapes, dynamic EQ and sidechain alongside it.

## Reader prerequisites and learning goals

Before reading, you should be able to hear the difference between a fixed resonance and a build-up that appears only on loud notes, and know what frequency, gain and Q each change in a parametric band. If narrow and wide cuts still sound alike, read the page on EQ shapes first. By the end you should be able to answer three questions: when a static cut is enough and when a band must follow level; which band to touch first on a vocal or a piano; and how to avoid being fooled by loudness differences in an A/B. Every number here is a starting point or an example, not a vendor recommendation and not the only correct setting.

## Executable steps

1. Duplicate the original track, bypass the plug-in completely, fix the monitoring level, and confirm you are hearing what is actually there.
2. Find the problem area on the spectrum and place one narrow band. Start with a moderately narrow Q and a small cut; do not dig deep immediately.
3. Solo that band and confirm it really is the source. If it is not, undo the step instead of adding another band.
4. Engage dynamics on that band only if the problem changes with level: set the threshold where the problem just begins, start with a small range, then increase until loud passages are caught and quiet ones stay untouched.
5. Apply gain compensation on every band, and match loudness before judging an A/B.
6. Finish with a mono check and a full-song playback, making sure nothing breathes within a line.

## Concrete cases

Use atepp-001124 (Chopin's Ballade No. 1 piano) from the library for a band-division exercise: the low register is thick and the high register bright. Treat only the low build-up first and confirm the top does not darken with it; then find a high spike that appears only on loud notes and compare a static cut with a dynamic band in quiet passages. Use musicnet-000067 (Beethoven's string quartet) for narrow-band identification: four instruments crowd the midrange, and a narrow sweep reveals which one is being pushed; narrow Q further and confirm only that line moves rather than the whole midrange. Both tracks can be replayed section by section in the library player, so the conclusions are checkable.

```image
{"src":"assets/images/prod-fabfilter-pro-q-en.svg","alt":"Pro-Q（动态均衡）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pro-Q (Dynamic EQ): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Parameter action | What changes in the sound | How to verify |
|---|---|---|
| Narrower Q | The affected range shrinks to one point | Sweep the centre frequency and hear the problem follow |
| Deeper cut | Energy in that band drops, but texture may go too | A/B against the original at matched loudness |
| Wider dynamic range | Loud notes are caught, quiet ones stay intact | Pull the whole passage down about 6 dB and hear the action reduce |
| Linear-phase mode | Phase is preserved but pre-ring appears | Listen before a drum hit; use minimum phase for tracking and live |
| Mid/side processing | Width shifts and mono may thin out | Switch to mono and check |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Timbre breathes within a line | Dynamic range too wide | Halve the range and replay one loud and one quiet phrase |
| Louder after processing but more tiring | The two versions are not level-matched | Match loudness before the A/B |
| Hollow lows and pre-echo before transients | Linear-phase mode in use | Return to minimum phase or zero latency for tracking and live |
| Mono playback thins out | Mid/side split the noise on both sides | Switch back to mono and check the width |
| The other studio hears something different | Plug-in version or authorisation mismatch | Deliver audio or confirm the same version |

## Exercises and acceptance criteria

Exercise one: on atepp-001124, clean the track with no more than three bands, in an A/B you can repeat. Pass when the loudness difference sits just at your threshold of noticing and the quiet timbre is unchanged. Exercise two: on musicnet-000067, use one dynamic band on the loud resonance only. Pass when lowering the level about 6 dB makes that band's action clearly smaller. Exercise three: on cyberhymnal-000003, compare a static and a dynamic approach. Pass when you can say which phrase suits which and explain why. Only after all three pass have you learned the criteria in this page.


## Self-check: what it is, why it works, how to hear it, where it goes wrong

Close with four sentences. What it is: the specific job this page helps with, not a feature list. Why it works: the criteria come from workflow, parameters and what you hear, not from names or prices. How to hear it: use the real tracks in the instance list for level-matched A/B. Where it goes wrong: versions, licensing, handoff and unequal loudness are the common failures. If all four can be written in your own words, the criteria are learned.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C3","G3","C4","E4","G4"],"label":"待分段的钢琴和弦","label_en":"A piano chord to divide into bands","hint":"先听低音区的堆积，再想哪一段该用动态、哪一段只需静态衰减","hint_en":"Hear the low-mid build-up first, then decide which band needs dynamics and which needs a static cut"}
```

## Related entries

See also: [[glossary:dynamic-eq]], [[glossary:eq]], [[glossary:sidechain]].
:::

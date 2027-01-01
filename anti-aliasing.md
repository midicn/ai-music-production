---
id: anti-aliasing
site: prod
cat: B4
title: 抗混叠
title_en: Anti-Aliasing
summary: 采样前压掉超上限的高频，防止它们折回成假声。
summary_en: Filtering above the ceiling before sampling stops high frequencies folding back as false tones.
level: standard
tags: [抗混叠, 采样率, 滤波器]
tags_en: [anti-aliasing, sample rate, filter]
alias: [混叠, 折叠失真, aliasing, anti-aliasing filter]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:harmonics]]"
  - "[[glossary:timbre]]"
instances:
  - groove-000000 | 鼓组音符素材，可另行渲染后做抗混叠实验 | Drum notes for a separately rendered anti-aliasing experiment
  - pdmx-000251 | 高音打击乐的音符参照，不包含降采样后的音频 | High-percussion notes without downsampled audio
  - atepp-000381 | 钢琴高音区音符参照，不证明出现了混叠 | High piano notes that do not establish aliasing
sources:
  - "https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.resample_poly.html"
  - Ken C. Pohlmann, Principles of Digital Audio — 用于核对混叠与过采样的机制。
  - Julius O. Smith III, Digital Audio Resampling — 用于核对重采样滤波与过渡带的说明。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="抗混叠">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">抗混叠</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">采样前压掉超上限的高频，防止它们折回成假声。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">要解决的事</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">它怎么工作</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">旋钮与做法</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">耳朵要抓的点</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">容易弄错的</text>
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
## 要解决的事

为什么有些录音一降采样，镲片就多出一层沙沙的假声，而原始文件里并没有这层声音？

## 它怎么工作

采样率为 Fs 时，输入中超出奈奎斯特频率 Fs/2 的成分可能映射到较低频率。例如以 8 kHz 采样未受限的 6 kHz 正弦，会与 2 kHz 分量混淆。抗混叠滤波必须在这一步折返之前限制带宽；折返一旦与有用信号重叠，事后低通不能自动分开。过渡带、衰减与运算成本需要一起设计。

## 旋钮与做法

降采样应使用带抗混叠滤波的转换器。非线性失真和部分变调算法可能新生成高频成分，可比较其过采样或带限选项；仅把文件采样率调高并不保证算法正确。用扫频或单频测试时，记录输入频率、采样率和处理设置，并在频谱中检查原信号以外的折返分量。

## 耳朵要抓的点

升高一个测试正弦的频率，若出现向相反方向移动的频谱线，可结合采样率计算它是否是混叠。复杂音乐中的金属声、粗糙感或嘶声也可能来自失真、编码和音色本身，不能只凭这些形容词确诊。

## 容易弄错的

以为混叠只发生在低端设备；以为加一个低通效果器就能解决；以为提高音量可以掩盖。

```audiolab
{"type":"instrument","gm":"Lead 2 (sawtooth)","synth":"bowed","phrase":["A5","C6","E6","A6"],"label":"高音区锯齿音色","label_en":"High-register sawtooth timbre","hint":"高音区音色可供参照，但播放器没有切换抗混叠滤波。真正的混叠测试要指定频率、采样率和算法，再检查折返分量。","hint_en":"This high-register timbre is a reference without an anti-alias filter switch. Specify frequency, rate and algorithm before inspecting alias components."}
```

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道采样是把连续声音变成一串离散样本，也知道采样率决定这串样本每秒有多少个。你不必先学数字滤波器设计，但要分清一个界限：采样率的一半是奈奎斯特频率，超过它的成分没有被安全记录的位置。学完应该能回答三个问题：混叠是什么，为什么它必须在采样之前预防，以及怎么用单频或扫频测试确认一条频谱线是不是折返分量。下面的 8 kHz、6 kHz、2 kHz 都只是起点和示例，用来把折返关系讲清楚，不是设备设置；真正的结论要来自你自己的测试记录。本节之后的所有判据都围绕三条线：折返发生在哪里、滤波器在采样前有没有限制带宽、频谱里的新增分量能不能算出来。

## 为什么这些判据成立
采样率为 Fs 时，频率高于 Fs/2 的成分无法被唯一表示，它会被映射到一个较低的频率上，这个映射是数学上的必然，不是设备好坏的问题。以 8 kHz 采样未受限的 6 kHz 正弦会折回到 2 kHz，就是起点示例；只要输入在采样前没有受限，折返就会发生。抗混叠滤波必须在折返之前动作，因为一旦假频率与有用信号落在同一频段，事后低通无法把它们分开——它分不出哪条线是原本就有的，哪条是折回来的。过渡带、衰减与运算成本必须一起设计：过渡太窄要求更重的滤波，衰减不够会让残留高频 sneak 进来，成本则决定它能否实时运行。非线性失真和某些变调算法会在处理过程中新生成高频，所以即便输入原本干净，输出到降采样器之前仍要再限带一次。只把文件采样率数字调高，并不等于算法内部真的做了抗混叠，这两件事不能画等号。

```image
{"src":"assets/images/prod-anti-aliasing.svg","alt":"抗混叠的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Anti-Aliasing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先定测试条件：起点是单频正弦，记录输入频率、采样率与处理设置，每一项都写进同一张测试表。
2. 让正弦频率从低往高走，观察频谱；起点是接近但不超过奈奎斯特频率，再逐步越过它。
3. 当出现一条向相反方向移动的频谱线时，用采样率计算它是否是折返分量；起点是按 Fs 减去输入频率的关系去核对。
4. 切换降采样器的抗混叠选项，起点是打开与关闭各做一次，比较高频段有没有多出不属于输入的成分。
5. 对非线性失真或变调算法，比较过采样与带限选项；起点是同一输入下只切换这一个参数，不要同时改音量。
6. 回到本页 audiolab，听高音区锯齿音色作为参照，但记住播放器没有切换滤波的开关；真正的判断要回到频谱记录。
7. 复杂音乐里听到金属声或粗糙感时，不要立刻判为混叠；起点是先查失真与编码设置，再查带宽限制。

## 具体案例
示例一：鼓组素材可另行渲染后做抗混叠实验；起点是用同一份鼓组分别以带限与不带限的方式降采样，比较镲片段落有没有多出一层沙沙声。示例二：高音打击乐的音符可作为参照，但素材本身不包含降采样后的音频；起点是先记住原始打击乐的频谱样子，再在自行渲染的版本里找折返分量，不要假设素材已经含有所需对照。示例三：钢琴高音区的音符同样只是参照，不证明出现了混叠；起点是把高音区的衰减与可能的折返分开——自然衰减不等于假声。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出测试条件的测量数值，8 kHz、6 kHz、2 kHz 都只是起点示例，结论必须来自你记录的频率、采样率与处理设置。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 降采样后多出沙沙假声 | 采样前没有限制带宽 | 起点是换用带抗混叠滤波的转换器，再比较同一素材 |
| 低通效果器压不掉假声 | 折返已与有用信号重叠 | 回到采样之前限带，不要指望事后分离 |
| 高音区听起来金属化 | 失真或新生成的高频未再限带 | 起点是切换过采样或带限选项，只改这一个参数 |
| 只是把采样率数字调高 | 算法内部并未抗混叠 | 查转换器说明，确认滤波确实在采样前工作 |
| 频谱线跟着输入反向移动 | 可能是折返分量 | 起点是按 Fs 与输入频率的关系计算，不要凭形容词 |
| 把粗糙感一律判为混叠 | 也可能来自失真、编码或音色本身 | 起点是先排除失真与编码，再看带宽限制 |

## 练习与验收标准
练习一：用单频正弦在固定采样率下做一次越界测试，记录输入频率、采样率与频谱上线移动的方向。验收：能用采样率算出折返后的频率，而不是只写"听起来怪"。练习二：同一降采样器在抗混叠开与关两种状态下各渲染一次，写出高频段新增分量。验收：能说明滤波必须在采样前工作。练习三：对一段含非线性失真的素材比较过采样与带限选项。验收：能指出哪一处设置改变了新生成高频，而不是改了音量。练习四：听复杂音乐里的金属声，列出至少两种非混叠的可能来源。验收：判断与排查表一致，且不给素材下确定性诊断。四项全过，才说明你能把抗混叠当成可核查的测试，而不是一个形容词。

## 相关条目

进一步对照：[[glossary:sample-rate]]、[[glossary:harmonics]]、[[glossary:timbre]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Anti-Aliasing">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Anti-Aliasing</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Filtering above the ceiling before sampling stops high frequencies folding back as false tones.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">The problem to solve</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How it works</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Knobs and practice</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What the ear catches</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Easy to get wrong</text>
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
{"src":"assets/images/prod-anti-aliasing-en.svg","alt":"抗混叠的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Anti-Aliasing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem to solve

Why does downsampling sometimes add a sandy layer to cymbals that was not in the original file?

## How it works

At sample rate Fs, components above the Nyquist frequency Fs/2 can map to lower frequencies. An unfiltered 6 kHz sine sampled at 8 kHz, for example, aliases to 2 kHz. Bandwidth must be limited before that folding occurs; a later low-pass cannot automatically separate aliases already overlapping wanted signal. Transition width, attenuation and computation cost must be designed together.

## Knobs and practice

Use an anti-aliased converter for downsampling. Nonlinear distortion and some pitch algorithms can generate new high frequencies, so compare available oversampling or band-limited modes; raising the file rate alone is not a guarantee. For a sine or sweep test, record frequency, rate and settings and inspect folded components in the spectrum.

## What the ear catches

When a test sine rises, an oppositely moving spectral component can be checked against the sample rate as a possible alias. Metallic sound, roughness or hiss in music can also come from distortion, coding or the instrument itself; these descriptions alone do not diagnose aliasing.

## Easy to get wrong

That aliasing only happens on cheap gear; that a low-pass effect fixes it; that louder playback hides it.

```audiolab
{"type":"instrument","gm":"Lead 2 (sawtooth)","synth":"bowed","phrase":["A5","C6","E6","A6"],"label":"High-register sawtooth timbre","label_en":"High-register sawtooth timbre","hint":"This high-register timbre is a reference without an anti-alias filter switch. Specify frequency, rate and algorithm before inspecting alias components.","hint_en":"This high-register timbre is a reference without an anti-alias filter switch. Specify frequency, rate and algorithm before inspecting alias components."}
```

## Prerequisites and learning goals: what this is
Before reading, you only need to know that sampling turns continuous sound into a string of discrete samples, and that the sample rate decides how many samples that string holds per second. You need no filter design up front, but you must grasp one boundary: half the sample rate is the Nyquist frequency, and content above it has no safe place to be recorded. By the end you should answer three questions: what aliasing is, why it must be prevented before sampling, and how a sine or sweep test tells you whether a spectral line is a folded component. The 8 kHz, 6 kHz and 2 kHz below are starting points and examples for explaining the fold, not equipment settings; the real conclusion must come from your own test records. Every criterion that follows turns on three lines: where the fold occurs, whether the filter limited bandwidth before sampling, and whether a new spectral line can be calculated.

## Why these criteria hold
At sample rate Fs, content above Fs/2 cannot be represented uniquely and is mapped to a lower frequency. That mapping is mathematical necessity, not a question of gear quality. An unfiltered 6 kHz sine sampled at 8 kHz folding to 2 kHz is the starting example. As long as input is unlimited before sampling, folding happens. The anti-alias filter must act before the fold, because once a false frequency lands in the same band as wanted signal, a later low-pass cannot tell them apart — it cannot see which line was there originally and which folded back. Transition width, attenuation and computation cost must be designed together: a narrow transition demands a heavier filter, insufficient attenuation lets residual highs through, and cost decides whether it can run in real time. Nonlinear distortion and some pitch algorithms generate new highs during processing, so even clean input needs band limiting again before the downsampler. Merely raising the file's sample-rate number does not mean the algorithm actually filtered before sampling; these two things are not the same.

## Executable steps: how to hear it
1. Fix the test conditions: start with a single sine, recording input frequency, sample rate and processing settings in one test sheet.
2. Move the sine upward through the spectrum; start just below the Nyquist frequency, then cross it step by step.
3. When a spectral line starts moving in the opposite direction, use the sample rate to check whether it is a folded component; start from the relation between Fs and the input frequency.
4. Switch the downsampler's anti-alias option; start with one pass on and one off, comparing whether extra components appear in the high band.
5. For nonlinear distortion or pitch algorithms, compare oversampling with band-limited modes; start by changing only that one parameter on the same input, not the volume.
6. Return to the audiolab on this page and hear the high-register sawtooth as a reference, remembering that the player has no filter switch; the real judgement must return to the spectrum record.
7. When you hear metallic sound or roughness in complex music, do not diagnose aliasing at once; start by checking distortion and coding settings before bandwidth limiting.

## A concrete case
Case one, drum material: render the same drums with and without band limiting, starting point being a downsample of one source, and compare whether a sandy layer appears on the cymbal passage. Case two, high-percussion notes: they are a reference only and do not contain downsampled audio; memorise the original spectrum first, then look for folded components in your own renders rather than assuming the material already contains the comparison. Case three, high piano notes: likewise a reference that does not establish aliasing; separate natural decay in the upper register from a possible fold. All three are in this page's instance list and can be re-listened to in the library; no measurement figures beyond the test conditions are given here. The 8 kHz, 6 kHz and 2 kHz are starting examples, and the conclusion must come from the frequency, rate and settings you recorded.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| Sandy false layer after downsampling | No bandwidth limit before sampling | Start with a converter that has anti-alias filtering, then compare the same source |
| A low-pass effect does not remove it | Fold already overlaps wanted signal | Limit bandwidth before sampling; do not expect later separation |
| High register sounds metallic | Distortion or newly generated highs not limited again | Start by switching oversampling or band-limited mode, changing only that parameter |
| Sample-rate number raised only | Algorithm does not actually filter before sampling | Check the converter documentation to confirm filtering happens first |
| Spectral line moves opposite to input | Possibly a folded component | Start by calculating from Fs and the input frequency, not from adjectives |
| Roughness always labelled aliasing | Could come from distortion, coding or the instrument | Start by excluding distortion and coding, then check bandwidth limiting |

## Exercises and acceptance criteria
Exercise one: run a single sine past the boundary at a fixed sample rate, recording input frequency, rate and the direction the spectral line moves. Pass: you can calculate the folded frequency rather than only writing "sounds odd". Exercise two: render the same downsampler with anti-alias on and off and list extra components in the high band. Pass: you can say the filter must work before sampling. Exercise three: compare oversampling with band-limited mode on a distorted passage. Pass: you can name which setting changed the new highs, not the volume. Exercise four: hear metallic sound in complex music and list at least two non-aliasing sources. Pass: your judgement matches the troubleshooting table and you give no certain diagnosis from the material alone. Pass all four and you can treat anti-aliasing as a checkable test rather than an adjective.

## Related entries

See also: [[glossary:sample-rate]], [[glossary:harmonics]], [[glossary:timbre]].
:::

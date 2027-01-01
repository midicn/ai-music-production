---
id: bit-depth-and-quantization-noise
site: prod
cat: B4
title: 位深与量化噪声
title_en: Bit Depth and Quantization Noise
summary: 位深决定最轻的声音能否留下，量化噪声是它的代价。
summary_en: Bit depth decides whether the quietest detail survives, and quantization noise is the price.
level: standard
tags: [位深, 量化噪声, 数字音频]
tags_en: [bit depth, quantization noise, digital audio]
alias: [位深, 量化噪声, 比特深度, bit depth]
links:
  - "[[glossary:bit-depth]]"
  - "[[glossary:dither]]"
  - "[[glossary:noise-floor]]"
instances:
  - atepp-000195 | 钢琴音符和力度素材，可另行制作低位深淡出实验 | Piano notes and velocities for a separate reduced-depth fade experiment
  - giantmidi-003263 | 和弦衰减的音乐参照，不包含低位深渲染 | A musical reference for chord decay without reduced-depth renders
  - atepp-003869 | 低音区持续音符，不记录量化噪声的实际频谱 | Sustained bass-register notes without a measured quantisation-noise spectrum
sources:
  - "https://downloads.izotope.com/docs/rx6/39-dither/index.html"
  - Ken C. Pohlmann, Principles of Digital Audio — 用于核对量化噪声与位深的换算。
  - Stanley Lipshitz, John Vanderkooy, Quantization and Dither — 用于核对抖动与噪声整形的结论。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="位深与量化噪声">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">位深与量化噪声</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">位深决定最轻的声音能否留下，量化噪声是它的代价。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">起点：一个问题</text>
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
## 起点：一个问题

位深改变幅度量化的精度，实际听到的底噪还包含录音设备和环境。比较两个文件前，应先确认它们来自同一源音频、处理链一致，而不是把不同录音的噪声差异归给位深。

## 它怎么工作

16 位定点 PCM 有 65536 个编码级，24 位有 16777216 个。理想量化器在一定信号与误差模型下，每增加一位，信噪比约改善 6 dB；未加抖动的误差不一定是均匀噪声，也可能与信号相关。浮点使用有效数字和指数表示幅度，可提供很大的数值余量，但精度仍有限，也不能消除原录音噪声。

## 旋钮与做法

录制与交付位深先按设备能力和接收方要求确定。录音时为突发峰值留余量，混音时了解 DAW 的内部运算格式，最终转为定点输出时配置抖动。把原有16位文件放进浮点工程有助于后续计算，却不会恢复已经损失的录音信息。

## 耳朵要抓的点

取同一低电平音频淡出，分别导出低位深的加抖动与不加抖动版本，再在安全监听电平下比较尾音和频谱。文件不同不代表必定可闻；底噪、播放设备和音量都会影响判断。

## 容易弄错的

以为位深决定频率上限；以为 24 位一定比 16 位好听；以为抖动可以补救削波。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["E4","G4","B4","E5"],"label":"钢琴衰减参照","label_en":"Piano-decay reference","hint":"合成与 GM 钢琴都由 MIDI 触发，不能称为原演奏录音。量化对照需另制同一源音频的不同位深版本。","hint_en":"Both synthesized and GM piano are triggered from MIDI, not original performance recordings. Compare quantisation using alternate bit-depth renders of one source."}
```

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道数字音频把幅度写成有限精度的数，也知道位深决定这个数有多少个可能的取值。你不必先学量化误差的统计推导，但要分清三件事：位深影响的是幅度精度，量化噪声是精度有限的代价，底噪里还混着录音设备与环境。学完应该能回答三个问题：位深与量化噪声分别是什么，为什么比较位深必须先固定同一源，以及怎么用同一段淡出做出可闻的对照。下面的 16 位、24 位、6 dB 都只是起点和示例，用来建立尺度感，不是听感承诺；真正的结论要来自你的对照文件。本节之后的所有判据都围绕三条线：源是否相同、处理链是否一致、尾音差异是否真的来自量化。

## 为什么这些判据成立
16 位定点 PCM 有 65536 个编码级，24 位有 16777216 个；在一定信号与误差模型下，每增加一位，信噪比约改善 6 dB，但这是一个起点示例，不等于任何素材都能听出这六分贝。未加抖动的误差不一定是均匀噪声，也可能与信号相关，所以"底噪变成一种颜色"的说法不能一概而论。浮点用有效数字和指数表示幅度，数值余量很大，但精度仍有限，也不能消除原录音里已经存在的噪声。因为听到的底噪同时包含量化误差、设备噪声与环境，比较不同文件前必须确认它们来自同一源音频、处理链一致；否则把不同录音的噪声差异归给位深，就是归因错误。把已有 16 位文件放进浮点工程，确实有助于后续计算，却不会恢复已经损失的录音信息——位深不能倒流。抖动解决的是量化误差的相关性，不是削波；削波是幅度超过上限，属于另一类问题。

```image
{"src":"assets/images/prod-bit-depth-and-quantization-noise.svg","alt":"位深与量化噪声的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bit Depth and Quantization Noise: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先固定源：起点是同一段音频、同一条处理链，只改最终导出的位深；不要拿两份不同录音比较。
2. 取一段低电平淡出，起点是让它衰减到接近底噪，再分别导出加抖动与不加抖动两个版本。
3. 在安全监听电平下比较尾音，起点是先把监听音量固定，不要在两版之间改动它。
4. 打开频谱对照，起点是看尾音段有没有出现与信号相关的分量；文件不同不代表必定可闻，所以耳朵与频谱都要看。
5. 录制时按设备能力留峰值余量，起点是不要让突发峰值顶到上限；混音时了解 DAW 内部运算格式。
6. 最终转定点输出时配置抖动，起点是按接收方要求决定位深，而不是一律取最大。
7. 回到本页 audiolab，把钢琴衰减当作参照，但记住合成与 GM 钢琴都由 MIDI 触发，不是原演奏录音；量化对照需要另制同一源的不同位深版本。

## 具体案例
示例一：钢琴音符与力度素材可另行制作低位深淡出实验；起点是用同一份素材导出两种位深，比较尾音是否多出颗粒感，而不是比较整体响度。示例二：和弦衰减的音乐参照不包含低位深渲染，所以不能拿它直接证明位深差异；起点是先记住原始衰减的样子，再在你自己渲染的版本里找变化。示例三：低音区持续音符不记录量化噪声的实际频谱，因此"低音更干净"之类的说法没有依据；起点是把持续音的稳态段单独拿出来听，避免把环境底噪算成量化噪声。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出对照条件的测量数值，16 位、24 位与 6 dB 都只是起点示例，结论必须来自你自己做的同一源对照。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 两版听起来不同就归因位深 | 源或处理链不同 | 起点是回到同一源音频，只改导出位深 |
| 尾音出现颗粒或相关性噪声 | 未加抖动 | 起点是在定点输出时加抖动，再比较一次 |
| 以为 24 位必然更好听 | 把位深当成音质保证 | 起点是检查录音质量与监听电平，再谈位深 |
| 把位深当成频率上限 | 混淆位深与采样率 | 起点是分别写出两者的作用，不要混为一谈 |
| 想用抖动救回削波 | 把抖动当成修复工具 | 起点是重新录音或降低峰值，抖动不能补救削波 |
| 浮点工程听起来更宽 | 把数值余量当成动态恢复 | 起点是确认原有信息是否已经丢失，浮点不会倒流 |

## 练习与验收标准
练习一：用同一段低电平淡出导出两种位深，各听一遍并写出尾音差别。验收：能说明源与处理链相同，差异只来自导出位深。练习二：对同一低位深版本分别加与不加抖动，比较尾音与频谱。验收：能指出量化误差的相关性，而不是只写"更干净"。练习三：听一段低音区持续音，列出至少两种非量化的噪声来源。验收：判断与排查表一致，不给素材下确定性结论。练习四：把已有 16 位文件放进浮点工程再导出，比较前后。验收：能说明浮点有助于计算但不会恢复已损失的信息。四项全过，才说明你能把位深当成可核查的对照，而不是一个升级口号。

## 相关条目

进一步对照：[[glossary:bit-depth]]、[[glossary:dither]]、[[glossary:noise-floor]]。
:::

::: en


```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Bit Depth and Quantization Noise">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Bit Depth and Quantization Noise</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Bit depth decides whether the quietest detail survives, and quantization noise is the price.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Starting point: a problem</text>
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
{"src":"assets/images/prod-bit-depth-and-quantization-noise-en.svg","alt":"位深与量化噪声的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bit Depth and Quantization Noise: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Starting point: a problem

Bit depth changes amplitude-quantisation precision; audible noise also includes recording equipment and environment. Before comparing files, confirm one source and matching processing rather than attributing differences between recordings to bit depth.

## How it works

16-bit fixed-point PCM has 65536 code levels and 24-bit PCM has 16777216. Under suitable ideal signal and error assumptions, each added bit improves signal-to-noise ratio by about 6 dB. Undithered error need not be uniform noise and may be signal-correlated. Floating point uses a significand and exponent for large numerical headroom, but precision remains finite and existing recording noise remains.

## Knobs and practice

Choose recording and delivery depth for equipment and recipient requirements. Leave room for unexpected peaks, know the DAW’s internal format, and configure dither at final fixed-point quantisation. Loading an existing 16-bit file into a floating-point session supports later computation but does not restore lost recording information.

## What the ear catches

Render one low-level fade at reduced depth with and without dither, then compare decay and spectrum at a safe monitor level. Different files need not sound detectably different; source noise, playback equipment and level affect the judgement.

## Easy to get wrong

That bit depth sets the frequency limit; that 24 bits always sounds better; that dither can rescue clipping.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["E4","G4","B4","E5"],"label":"Piano-decay reference","label_en":"Piano-decay reference","hint":"Both synthesized and GM piano are triggered from MIDI, not original performance recordings. Compare quantisation using alternate bit-depth renders of one source.","hint_en":"Both synthesized and GM piano are triggered from MIDI, not original performance recordings. Compare quantisation using alternate bit-depth renders of one source."}
```

## Prerequisites and learning goals: what this is
Before reading, you only need to know that digital audio writes amplitude as a number of finite precision, and that bit depth decides how many values that number can take. You need no statistical derivation of quantisation error, but you must separate three things: bit depth affects amplitude precision, quantisation noise is the price of that finite precision, and the audible noise floor also contains equipment and environment. By the end you should answer three questions: what bit depth and quantisation noise are, why comparing depths requires one fixed source, and how a single fade can make an audible comparison. The 16-bit, 24-bit and 6 dB below are starting points and examples for a sense of scale, not promises about what you will hear; the real conclusion must come from your own comparison. Every criterion that follows turns on three lines: whether the source is the same, whether the chain matches, and whether a difference in the tail really comes from quantisation.

## Why these criteria hold
16-bit fixed-point PCM has 65536 code levels and 24-bit has 16777216; under suitable signal and error assumptions each added bit improves signal-to-noise ratio by about 6 dB, but that is a starting example, not a guarantee that any material will reveal those six decibels. Undithered error need not be uniform and may correlate with the signal, so "the noise floor becomes a colour" cannot be said in general. Floating point uses a significand and exponent with large numerical headroom, but precision stays finite and cannot remove noise already in the recording. Because the heard noise floor contains quantisation error, equipment noise and environment together, any comparison must start from one source and a matching chain; otherwise attributing the difference between two recordings to bit depth is a mistake. Loading a 16-bit file into a floating-point session does help later computation, but it does not restore information already lost — depth cannot run backwards. Dither addresses the correlation of quantisation error, not clipping; clipping is amplitude exceeding the ceiling and belongs to a different problem.

## Executable steps: how to hear it
1. Fix the source first: start with one piece of audio and one processing chain, changing only the export bit depth; never compare two different recordings.
2. Take a low-level fade, starting by letting it decay close to the noise floor, then export a dithered and an undithered reduced-depth version.
3. Compare the tails at a safe monitor level, starting by fixing the monitor volume and not changing it between versions.
4. Open a spectral comparison, starting by looking for signal-correlated components in the tail; different files need not sound different, so use both ear and spectrum.
5. When recording, leave peak headroom for the equipment, starting by keeping unexpected peaks below the ceiling; when mixing, know the DAW's internal format.
6. Configure dither at final fixed-point output, starting by choosing delivery depth for the recipient rather than always taking the maximum.
7. Return to the audiolab on this page and treat the piano decay as a reference, remembering that synthesized and GM piano are triggered from MIDI rather than being original performances; a quantisation comparison needs alternate depth renders of one source.

## A concrete case
Case one, piano notes and velocities: make a reduced-depth fade experiment from the same source, starting with two export depths and comparing whether the tail gains grain rather than comparing overall loudness. Case two, the chord-decay reference: it contains no reduced-depth render, so it cannot by itself prove a depth difference; memorise the original decay first, then look for changes in your own renders. Case three, sustained bass-register notes: they record no measured quantisation-noise spectrum, so claims like "the bass is cleaner" have no basis; isolate the steady part of a sustained note before listening, so the room's noise floor is not counted as quantisation. All three are in this page's instance list and can be re-listened to in the library; no measurement figures beyond the comparison conditions are given here, and 16-bit, 24-bit and 6 dB are starting examples. The conclusion must come from your own same-source comparison.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| Difference attributed to bit depth | Source or chain differs | Start by returning to one source and changing only export depth |
| Grain or correlated noise in the tail | No dither | Start by adding dither at fixed-point output, then compare again |
| 24 bits assumed always better | Depth treated as a quality guarantee | Start by checking recording quality and monitor level before depth |
| Depth confused with frequency limit | Bit depth mixed up with sample rate | Start by writing out each one's role separately |
| Dither expected to rescue clipping | Dither treated as a repair tool | Start by re-recording or lowering peaks; dither cannot rescue clipping |
| Floating-point session sounds wider | Numerical headroom mistaken for recovered dynamics | Start by checking whether information was already lost; floating point will not restore it |

## Exercises and acceptance criteria
Exercise one: export one low-level fade at two depths, listen to each and write down the difference in the tail. Pass: you can state that the source and chain were identical and the difference came only from export depth. Exercise two: compare dithered and undithered versions of the same reduced-depth render, ear and spectrum. Pass: you can point to the correlation in quantisation error rather than only writing "cleaner". Exercise three: listen to a sustained bass note and list at least two non-quantisation noise sources. Pass: your judgement matches the troubleshooting table and gives no certain conclusion from the material. Exercise four: load an existing 16-bit file into a floating-point session and export again. Pass: you can explain that floating point helps computation but restores no lost information. Pass all four and you can treat bit depth as a checkable comparison rather than an upgrade slogan.

## Related entries

See also: [[glossary:bit-depth]], [[glossary:dither]], [[glossary:noise-floor]].
:::

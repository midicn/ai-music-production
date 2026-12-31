---
id: dither
site: prod
cat: B5
title: 抖动
title_en: Dither
summary: 降位深前加一点噪声，把量化失真换成细噪。
summary_en: A trace of noise before bit-depth reduction turns quantization distortion into a steady hiss.
level: core
tags: [位深, 量化, 噪声整形, 母带]
tags_en: [bit depth, quantization, noise shaping, mastering]
alias: [抖动, 抖动噪声, 量化噪声, dither]
links:
  - "[[glossary:dither]]"
  - "[[glossary:bit-depth]]"
  - "[[glossary:noise-floor]]"
instances:
  - giantmidi-009128 | 钢琴改编的音符素材，可另行制作低位深淡出实验（C1） | Notes from a piano arrangement for a separately rendered low-bit-depth fade (C1)
  - openscore-000000 | 歌声与钢琴的声部参照，不包含加/不加抖动的导出（C1） | Voice-and-piano parts without dithered and undithered exports (C1)
  - atepp-000369 | 渐弱段落的音乐参照，不是噪声整形效果对照（C1） | A musical reference for a fading passage, not a noise-shaping comparison (C1)
sources:
  - "https://downloads.izotope.com/docs/rx6/39-dither/index.html"
  - Lipschitz 与 Vanderkooy 关于抖动的公开论文.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你知道位深决定数字音频的量化精度，也能在导出窗口里找到位深与抖动选项，并能在同一音量下比较两份音频。不需要理解噪声整形的数学，但至少要分得清录音本底、量化失真和有损编码的失真。读完你应该能回答四件事：抖动为什么加在降位深的那一刻；随机噪声为什么能把跟着信号走的失真换成稳定细噪；噪声整形换来什么、又带来什么风险；为什么 24 位也不是绝对不用重新量化。更重要的是，你要能在弱奏尾音上做出加与不加的同素材对照，而不是凭插件名字评价算法。文中的幅度与位深说法是工作起点，具体设置随软件实现与交付规范变化。

## 问题

降位深或把浮点混音落成定点文件时，最弱的部分会撞上量化台阶，得到跟着信号变化的失真。

先确认这个问题发生在哪里。混音与母带处理通常在浮点里进行，内部数值可以很小；只有落到定点输出的那一刻，连续幅度才被截到有限个格点上。弱音、长尾与周期性强的信号最容易把误差排成有规律的形状，听上去像沙沙的颗粒，而且颗粒随音高变化。这就与稳定的磁带嘶声或录音本底不同：后者不跟音高走。判断抖动有没有用，前提就是这段导出真的做了降位深，而且弱处足以让台阶露出来。

## 原理

量化把连续值截到最近的格点，误差在低电平、周期性强的信号上会排成有规律的形状，听感沙哑。抖动在截断前加入约一个最低位的随机噪声，让误差与信号失去相关，代价是底噪略抬。噪声整形再把噪声推向高频，人耳不敏感处多承担，带内噪声更低。

这里说的约一个最低位是幅度量级，不是某个插件的精确刻度，不同实现会有差别。随机噪声的作用是打断误差与信号的相关性：原来误差像一个跟随音高的失真成分，加入随机量后变成与信号无关的细噪，听感从沙哑转成稳定。噪声整形再把这部分噪声的频率分布搬一搬，把更多能量放到人耳不敏感的高频，换取中低频更低的噪声。整形越重，高频能量越集中，在低码率编码或黑胶刻片上可能变成嘶声，所以整形档位要按最终用途试听后决定，不能默认越重越好。

## 参数与做法

若交付要求 16 位定点 PCM，可在最后的限幅和增益处理之后、量化输出时加入合适的抖动。TPDF 是常见选择，是否加噪声整形按软件实现与用途决定。24 位也会重新量化，只是新增噪声常远低于素材本底；不能说加抖动必然没有意义。压缩编码属于另一个环节，保存高质量母版后再生成所需发行文件。

把顺序写清楚就不会乱：抖动属于最后一步，前面还有增益变化、限幅与格式转换。抖动之后再动电平或做限幅，会改变整形噪声的分布，等于让后级重新决定噪声形状。TPDF 是常见的无整形选择，适合先建立可重复的对照。24 位导出也会重新量化，但新增噪声常常低于录音本身的底噪，所以通常不加；这不等于任何 24 位场景都一律不加，若素材本底极低且后续还要大幅处理，按交付规范判断。有损编码另算：先保留高质量母版，再从它生成发行文件，不要在有损文件上补抖动。抖动一旦加过就不要再加第二次，重复只会累积噪声。

## 听什么

用同一条低电平正弦或音频淡出制作加抖动与不加抖动的低位深导出，匹配电平后比较失真成分与噪声。测试应使用真实音频渲染，本站的鲁特琴、人声或钢琴 MIDI 只提供弱奏听感素材，不包含抖动开关，不能听它就判断某种算法好坏。

对照时把弱奏尾音循环播放，注意两件事：尾音是稳定细噪，还是随音高变化的沙声；以及底噪是否只是被整体抬高而没有换来失真下降。下面这段钢琴用弱起与长尾，适合练习"哪里是弱处"这件事。它本身不执行 16 位截断，也不切换抖动，所以不能用来评价某个抖动算法；真正能核查的做法还是从 DAW 导出两份低位深文件，其余设置完全一致，只在抖动上有无区别。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C6","G5","E5","C5"],"label":"弱音与衰减","label_en":"Soft notes and decay","hint":"听音符何时变弱；此演示没有加/不加抖动两种渲染，不能据此评价抖动算法。","hint_en":"Listen to the decay. There are no dithered and undithered renders here, so this block does not evaluate a dithering algorithm."}
```

## 常见误解

抖动把与信号相关的量化失真转为较稳定的噪声，通常用于降低最终定点量化的失真。它不会消除原录音的底噪，也不能修复已经削波的波形。反复加抖动只会累积噪声。

再补两条常见的误判。第一，把抖动当成音质增强器，给本来就不需要降位深的工作文件加上噪声，结果只抬了底噪。第二，把噪声整形档位当成越重越干净，忽视最终用途：低码率编码与黑胶刻片对高频噪声敏感，重整形可能在这些环节反而变差。抖动处理的只是最后一次量化，不是录音缺陷、削波或动态问题的解药；这些要在前面的环节解决。

```image
{"src":"assets/images/prod-dither.svg","alt":"抖动的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Dither: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，确认这次导出是不是最后一次降位深：若还要继续处理，先把抖动留到交付那一步。第二步，按交付对象确定位深：16 位定点交付加抖动，24 位交付通常不加，归档文件保留高精度。第三步，从无整形或轻整形起步，建立一份可重复的对照。第四步，导出两份文件，其余设置完全一致，只在抖动上有无区别。第五步，匹配电平后循环弱奏尾音，判断是稳定细噪还是随音高变化的沙声。第六步，若改用重整形，在低码率编码或黑胶用途上再听一次高频，确认没有嘶声。第七步，测一次真峰值，确认编码后仍有余量；保存未抖动的母版与抖动后的交付版，不把抖动后的文件再当母带继续处理。

## 具体案例

库里的三条都是音乐参照，不含抖动开关或噪声整形对照，所以要拿它们当弱奏素材，在自己的系统里另做导出。

第一个场景对应钢琴改编那条：它的音符与低电平尾巴适合做淡出。做法是从同一份浮点渲染导出两份 16 位文件，只在抖动上区分，循环最后几秒，看量化台阶是否变成稳定细噪；若两版听不出差异，先确认素材是否真的低到让台阶显露。

第二个场景对应歌声与钢琴那条：人声与伴奏同时收弱时，尾音最容易分辨沙声与细噪。做法是匹配电平后做盲听对照，判断哪一份是抖动版，并把判断依据写在交付说明里，而不是只记插件预设名。

第三个场景对应渐弱段落那条：它适合检验噪声整形的用途差别。做法是分别用轻整形与重整形导出 16 位版，再做一次低码率预览；若预览高频出现嘶声，改用轻整形重导，不要在有损文件上补抖动。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 弱奏尾音有随音高变化的沙声 | 抖动是否加上 | 16 位导出未加抖动 | 重导一份加抖动版本对比 |
| 高频出现嘶声 | 整形档位 | 整形过重或用于低码率 | 改轻整形，编码后试听 |
| 底噪抬高但音质没变 | 位深与抖动 | 24 位文件被加了 16 位抖动 | 去掉抖动重导 |
| 有损版噪声更明显 | 抖动顺序 | 编码后才加抖动 | 先 16 位抖动再编码 |
| 抖动效果被抹掉 | 抖动位置 | 抖动后还有处理级 | 把抖动移到链尾 |
| 编码后真峰值超限 | 峰值余量 | 余量留得不够 | 按交付规范留余量并重导 |
| 两版听起来完全一样 | 对照位置 | 没在弱奏尾音上比 | 循环最后几秒做同音量对照 |
| 归档母带底噪偏高 | 是否加了不必要抖动 | 中间文件误加抖动 | 保留未抖动的高精度母版 |

排查顺序建议固定为：位深、抖动有无、抖动位置、整形档位、峰值余量、对照位置。先在弱处建立可听差别，再谈参数。

## 练习与验收标准

练习一：从同一浮点母带导出两份 16 位文件，一份加抖动一份不加，循环弱奏尾音盲听。验收标准是你能否指出哪一份是稳定细噪，并说明判断来自尾音而不是响处。

练习二：把整形档位从轻到重各导一版，并在低码率编码后试听。验收标准是你能否说明重整形换来什么、带来什么风险，而不是只说越重越好。

练习三：检查一份交付文件的位深、抖动状态与真峰值余量。验收标准是你能在不打开插件界面的情况下，说出这份文件是否需要抖动以及余量是否满足交付规范。

练习四：确认一处抖动之后没有任何处理级。验收标准是你能在信号流里指出抖动的位置，并解释为什么限幅或增益不能再放到它后面。

完成这些后，你应该能按交付场景决定抖动的开关、位置与整形档位。做不到时，回到排查表按顺序重来。

## 相关条目

进一步对照：[[glossary:dither]]、[[glossary:bit-depth]]、[[glossary:noise-floor]]。
:::

::: en

```image
{"src":"assets/images/prod-dither-en.svg","alt":"抖动的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Dither: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

This assumes you know bit depth sets the precision of digital audio, can find bit depth and dither options in an export window, and can compare two files at the same volume. You do not need the mathematics of noise shaping, but you should tell the noise floor, quantization distortion and lossy-coding artifacts apart. By the end you should answer four questions: why dither belongs at the moment of bit-depth reduction; how random noise turns signal-linked distortion into steady hiss; what noise shaping buys and what risk it adds; and why 24 bits still involves requantisation. More importantly, you should make a same-material comparison with and without dither on a soft decay instead of judging an algorithm by a plug-in name. The amplitudes and bit depths mentioned here are starting points; exact settings depend on the implementation and delivery specification.

## The question

Reduce bit depth, or print a floating-point mix to a fixed-point file, and the quietest parts hit the steps.

First locate where this happens. Mixing and mastering usually take place in floating point, where internal values can be very small; only at fixed-point output is continuous amplitude snapped to a finite set of steps. Soft notes, long tails and periodic material tend to arrange the error into a pattern that sounds grainy and pitch-linked. That differs from steady tape hiss or a recording's own noise floor, which does not follow pitch. Before deciding whether dither helps, confirm that this export really reduces bit depth and that the quiet part is low enough for the steps to show.

## How it works

Quantization rounds values to the nearest step, and on quiet, periodic material the error lines up into audible grain. Dither adds random noise of about one least significant bit before rounding, so the error decorrelates and the floor rises slightly. Noise shaping then pushes it toward high frequencies, where the ear is less sensitive.

About one least significant bit is an order of magnitude, not an exact plug-in scale; implementations differ. The random noise breaks the correlation between error and signal: instead of a distortion component following pitch, the result becomes signal-independent hiss, changing grit into steady noise. Noise shaping then redistributes that noise, moving more energy into high frequencies where hearing is less sensitive and buying a quieter midrange. Heavier shaping concentrates more energy up high and can become hiss in low-bitrate encoding or lacquer cutting, so choose the shaping setting by listening for the final use rather than assuming heavier is cleaner.

## Settings and practice

For 16-bit fixed-point PCM delivery, apply suitable dither at output quantisation after final limiting and gain changes. TPDF is a common option; noise shaping depends on implementation and use. Requantisation also occurs at 24 bits, though its added noise often lies far below the recording's existing noise. Preserve a high-quality master before making required lossy distribution files.

Keep the order straight: dither is the last step, after gain changes, limiting and format conversion. If you change level or limit after dither, you alter the shaped noise distribution and let a later stage redecide its shape. TPDF without shaping is a common starting point for a repeatable comparison. A 24-bit export is requantised too, but its added noise often falls below the recording's own floor, so dither is usually omitted; that is not the same as a universal rule for every 24-bit case. Lossy encoding is a separate stage: keep a high-quality master and generate release files from it, never adding dither to an already encoded file. Once applied, do not apply dither again; repetition only accumulates noise.

## What to listen for

Render the same low-level sine or audio fade at reduced depth with and without dither, then compare distortion and noise at matched gain. This needs actual audio renders. The lute, voice and piano MIDI examples only supply quiet passages; they have no dither switch and cannot rank dithering algorithms.

Loop a soft tail and listen for two things: steady hiss versus pitch-linked grit, and whether the floor merely rose without any reduction in distortion. The piano figure below starts softly with a long decay, which is useful for practising where the quiet part is. It does not perform a 16-bit truncation and will not toggle dither, so it cannot evaluate an algorithm; the checkable method remains two exports from the DAW with every setting identical except dither.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C6","G5","E5","C5"],"label":"Soft notes and decay","label_en":"Soft notes and decay","hint":"Listen to the decay. There are no dithered and undithered renders here, so this block does not evaluate a dithering algorithm.","hint_en":"Listen to the decay. There are no dithered and undithered renders here, so this block does not evaluate a dithering algorithm."}
```

## Common misconceptions

Dither trades signal-correlated quantisation distortion for more stable noise at fixed-point quantisation. It does not remove recording noise or repair a clipped waveform. Repeated applications accumulate noise.

Two more misjudgements are common. First, treating dither as an enhancer and adding noise to a working file that never needs bit-depth reduction, which only raises the floor. Second, treating the shaping setting as automatically cleaner: low-bitrate codecs and lacquer cutting are sensitive to high-frequency noise, so heavy shaping can make things worse there. Dither only handles the final quantisation, not recording flaws, clipping or dynamic problems; those must be solved earlier.

## Actionable steps

First, confirm whether this export is the final bit-depth reduction; if more processing will follow, leave dither until delivery. Second, choose bit depth by destination: dither for 16-bit fixed-point delivery, normally none for 24-bit delivery, and high precision for archives. Third, begin with no shaping or light shaping to build a repeatable comparison. Fourth, export two files with every setting identical except dither. Fifth, match level, loop the soft decay and decide between steady hiss and pitch-linked grit. Sixth, if you use heavier shaping, listen to the highs again after low-bitrate encoding or vinyl preparation. Seventh, measure true peak and confirm margin after encoding; keep the undithered master and the dithered delivery copy, and do not treat the dithered file as a master for further work.

## A concrete case

The three library entries are musical references with no dither switch or shaping comparison, so use them as soft material and do the exports on your own system.

For the piano arrangement: its notes and low-level tail suit a fade test. Export two 16-bit files from the same float render, differ only in dither, loop the last seconds and see whether quantization steps become steady hiss; if you hear no difference, first check whether the material is quiet enough for steps to show.

For the voice-and-piano entry: with voice and accompaniment fading together, the tail separates grit from hiss easily. Compare blind at matched level, name which version is dithered and record the basis in the delivery note rather than just the preset name.

For the fading passage: it suits testing how shaping changes with final use. Export 16-bit versions with light and heavy shaping, then make a low-bitrate preview; if the preview hisses in the highs, lighten shaping and re-export instead of adding dither to the lossy file.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Pitch-linked grit in a soft tail | Whether dither was applied | 16-bit export without dither | Re-export a dithered version and compare |
| Hiss in the highs | Shaping setting | Shaping too heavy for the target | Lighten shaping and listen after encoding |
| Floor rises with no quality gain | Bit depth and dither | 16-bit dither on a 24-bit file | Remove dither and re-export |
| Noisier lossy version | Dither order | Dither added after encoding | Dither to 16 bit before encoding |
| Dither effect erased | Dither position | Another stage follows the dither | Move dither to the end of the chain |
| Encoded true peak exceeds limit | Peak margin | Margin too small | Leave margin per spec and re-export |
| Two versions sound identical | Comparison spot | Soft decay was not compared | Loop the last seconds at matched volume |
| Archive master has a raised floor | Unnecessary dither | Dither added to an intermediate file | Keep an undithered high-precision master |

Keep the checking order fixed: bit depth, dither on or off, dither position, shaping, peak margin, comparison spot. Establish an audible difference in the quiet part before discussing settings.

## Exercises and acceptance

Exercise one: export two 16-bit files from one float master, one dithered and one not, and listen blind to the soft decay. You pass when you can say which has steady hiss and name the tail as the basis rather than a loud passage.

Exercise two: export one version at each shaping setting from light to heavy and listen after low-bitrate encoding. You pass when you can say what heavier shaping buys and what risk it adds instead of simply saying heavier is better.

Exercise three: inspect a delivery file's bit depth, dither status and true-peak margin. You pass when you can say whether that file needs dither and whether its margin meets the delivery specification without opening a plug-in interface.

Exercise four: confirm that no processing stage follows the dither. You pass when you can point to dither's position in the signal flow and explain why limiting or gain cannot come after it.

After these, you should decide dither's on/off state, position and shaping from the delivery case. If not, go back to the check table in order.

## Related entries

See also: [[glossary:dither]], [[glossary:bit-depth]], [[glossary:noise-floor]].
:::

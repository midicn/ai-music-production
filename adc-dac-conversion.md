---
id: adc-dac-conversion
site: prod
cat: B5
title: 模拟到数字转换
title_en: Analog-to-Digital and Digital-to-Analog Conversion
summary: 采样与重建两道关口，决定数字音频保留了什么。
summary_en: Sampling and reconstruction are the two gates that decide what digital audio keeps.
level: standard
tags: [采样, 转换器, 抗混叠, 重建滤波]
tags_en: [sampling, converters, anti-aliasing, reconstruction]
alias: [模拟数字转换, 模数转换, 数模转换, ADC, DAC, AD/DA]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:oversampling]]"
  - "[[glossary:signal-to-noise]]"
instances:
  - cyberhymnal-006346 | 持续和声的音符素材，可另渲染后用于转换实验（C1） | Sustained-harmony notes for a separately rendered conversion experiment (C1)
  - atepp-000195 | 钢琴弱奏的音乐参照，不包含不同转换器录音（C1） | A quiet-piano musical reference without recordings from different converters (C1)
  - giantmidi-003263 | 钢琴音符与时值素材，不记录原录音的量化噪声（C1） | Piano-note and timing data without original-recording quantisation noise (C1)
sources:
  - "https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.resample_poly.html"
  - Pohlmann, Principles of Digital Audio, sampling and conversion chapters.
  - 转换器滤波模式与时钟的差异（厂商公开技术文档）。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
谈转换器时，最容易听到两种极端说法：一种认为换一台就立刻听出高频和尾音变化，另一种认为反正都是数字，怎么转都一样。两种说法都跳过了真正该看的变量——输入范围、噪声、失真、频率响应和同步条件。把这些变量固定住再比较，结论才可靠。

## 问题

ADC 把模拟输入转换为数字样点，DAC 把数字样点转换为模拟输出。评价一套转换链，应看输入范围、噪声、失真、频率响应和同步条件；换设备不保证一定听到高频或尾音变化。

这里的关键是把设备差异和条件差异分开。如果两次录音的电平、话筒摆位、线缆和监听音量都不一样，听到的差别极可能来自这些条件而不是转换器本身。同理，一段素材在低速渲染后再提高标称采样率，不会把采样时没抓住的信息变回来。问题因此不是哪台更好，而是怎样设计一次公平的比较。

## 原理

采样按固定时间间隔取值，并非每个波形周期只取一点。输入带宽需受抗混叠滤波限制；幅度再由有限精度表示，重新量化会产生误差。DAC 的具体实现可能包含过采样、插值和噪声整形，最终用模拟滤波抑制采样镜像。阶梯图是解释方式，不代表所有转换器都以相同电路输出阶梯。

抗混叠滤波的作用是让高于奈奎斯特频率的成分进不来，否则它们会折返成低频的假信号。过采样把量化噪声推到更高的频率，再用数字滤波和模拟滤波配合处理，让可听带内的噪声更低；噪声整形则把量化误差重新分布。这些技术属于转换器内部实现，不同产品组合不同，所以从原理图上看到的说法不能直接套到某一台设备上。理解这一层，才能明白为什么阶梯图只是教学示意，而不是所有 DAC 的输出实况。

```image
{"src":"assets/images/prod-adc-dac-conversion.svg","alt":"模拟到数字转换的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Analog-to-Digital and Digital-to-Analog Conversion: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先让工程采样率、输入格式和数字接口同步设置一致，避免异步转换引入额外变量。
2. 用电平表给录音留出峰值余量，起点可设在峰值离顶还有若干 dB 的位置。
3. 做回环录音，检查通道是否过载、底噪是否异常、左右是否一致。
4. 若要比较两条转换路径，固定同一输入信号、同一模拟电平、同一监听条件，并校准时间差。
5. 多台数字设备直连时，按各设备手册指定时钟主或从，或明确使用采样率转换。
6. 记录每一步设置，比较时一次只改一个变量。

## 参数与做法

先使工程采样率、输入格式和数字接口同步设置一致，再根据电平表给录音留出峰值余量。提高标称采样率不能补回已经丢失的信息。比较转换器时保持模拟电平、路径、采样率和监听条件一致，并校准时间差；需要多台数字设备直连时，按各设备手册设置时钟或采样率转换。

留峰值余量是起点而非目标：不同素材的动态范围不同，余量要随素材调整。时钟设置尤其容易被忽视，两台设备都觉得自己是主时钟时，轻则偶发爆音，重则整段采样错位。比较两条路径时，时间差哪怕只有几毫秒，也会让人在切换时产生听觉错觉，所以校准时间差不是可选项。若设备之间没有统一的时钟参考，宁可插入一次明确的采样率转换，也不要让异步状态悄悄发生。

## 听什么

可先用回环录音检查通道是否过载、底噪是否异常，再用同一输入信号比较两条转换路径。遇到发闷、失真或噪声，不要直接归因于滤波太陡或位深不足，还要排查电平、线缆、输入模式和原素材。

比较时先听单声道叠加后的结果，再听立体声的宽度有无变化。发闷可能是模拟带宽被限制，也可能是监听系统本身的高频不足；噪声可能是转换器的本底，也可能是前端话放带来的。把问题拆到具体环节，比笼统地换设备更有效。下面这段合成和声没有经过可切换的 AD/DA 转换器，用它练的是听音习惯，不是设备评测。

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"reed","phrase":["C3","G3","C4","E4","G4"],"label":"持续和声参照","label_en":"Sustained-harmony reference","hint":"此演示合成音符，没有经过可切换的 AD/DA 转换器。要比较转换，须使用受控录音或实际设备回环。","hint_en":"This synthesizes notes without switchable AD/DA hardware. Compare converters using controlled recordings or an actual hardware loopback."}
```

## 常见故障定位

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 回录后高频明显变少 | 抗混叠滤波设置、采样率是否一致、线缆高频损耗 | 统一采样率，更换线缆，确认滤波模式 |
| 弱奏处出现颗粒感或噪声 | 输入增益是否太低、位深是否不足、素材本底 | 提高增益到合适区间，检查素材本身 |
| 峰值处出现硬失真 | 模拟电平是否过高、转换器是否削波 | 降低输入电平，留出余量重录 |
| 两设备直连偶发爆音 | 时钟主从句设置、是否异步 | 指定唯一主时钟，或改用采样率转换 |
| 切换两条路径听感不同但条件不等 | 电平、时间差、监听音量是否匹配 | 校准电平与时间差后重比 |
| 提高采样率后细节仍没回来 | 原始采样是否已经丢失信息 | 回到源头重采，别指望后期恢复 |

## 常见误解

采样率限定理论可表示带宽，实际可用通带还受滤波器过渡带影响。位深涉及幅度量化，整条设备链的实际信噪比未必达到标称位数。DAC 输出的重建质量要结合测量与受控听音评估。

还有一种误解是把阶梯图当成实际输出波形，以为DAC在逐级跳变而需要额外平滑。真实实现可能用过采样、插值和噪声整形，电路形态各不相同。另一种误解是认为采样率越高音色越亮，实际上若模拟前端带宽不够，提高采样率只会记录更多超出可听范围的内容，对听感没有帮助。

## 关联条目

[[glossary:sample-rate]]、[[glossary:oversampling]]、[[glossary:signal-to-noise]]
:::

::: en
Talk about converters and you hear two extremes: one claims a swap instantly reveals more treble and longer decays, the other claims it is all ones and zeroes so nothing can change. Both skip the variables that actually matter — input range, noise, distortion, frequency response and synchronisation. Fix those, then compare, and the conclusion becomes reliable.

```image
{"src":"assets/images/prod-adc-dac-conversion-en.svg","alt":"模拟到数字转换的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Analog-to-Digital and Digital-to-Analog Conversion: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The question

An ADC converts analogue input to digital samples; a DAC converts samples to analogue output. Evaluate input range, noise, distortion, frequency response and synchronisation. Changing devices does not guarantee an audible change in treble or decay.

The trick is to separate device differences from condition differences. If the level, microphone placement, cabling and monitoring volume differ between two recordings, what you hear most likely comes from those conditions rather than the converter. Likewise, raising the nominal sample rate after a slow render will not bring back information the sampling never captured. The real question is therefore not which box is better but how to design a fair comparison.

## How it works

Sampling takes values at fixed time intervals, not one value per waveform cycle. Anti-alias filtering limits input bandwidth; finite amplitude precision creates quantisation error. A DAC may use oversampling, interpolation and noise shaping, followed by analogue filtering to suppress sampling images. A staircase illustration does not imply that every converter uses the same output circuit.

The anti-alias filter keeps content above the Nyquist frequency out, or it would fold back as false low-frequency signals. Oversampling pushes quantisation noise higher where digital and analogue filters can deal with it, lowering noise in the audible band; noise shaping redistributes quantisation error. These are internal implementation choices, combined differently in different products, so a claim read from a block diagram cannot be pasted onto a specific unit. Understanding this is why the staircase is a teaching aid rather than a snapshot of every DAC's output.

## Actionable steps

1. First match session rate, input format and digital-interface synchronisation so asynchronous conversion does not add a variable.
2. Use the meter to leave peak headroom; a sensible starting point is a few dB below the ceiling at the loudest moment.
3. Record a loopback and check for overload, abnormal noise and consistency between channels.
4. To compare two conversion paths, hold the same input signal, analogue level, path and monitoring conditions, and compensate timing differences.
5. For linked digital devices, designate a clock master or slave per the manuals, or use sample-rate conversion explicitly.
6. Log every setting; change one variable at a time when comparing.

## Settings and practice

Match session rate, input format and digital-interface synchronisation, then leave suitable peak headroom. Raising a nominal sample rate cannot restore lost information. Compare converters with the same analogue level, path, rate and monitoring, compensating timing differences. For linked digital devices, configure clocks or sample-rate conversion according to their manuals.

Leaving peak headroom is a starting point, not a goal: material differs in dynamic range, so the margin must follow the source. Clock setup is especially easy to overlook. Two devices both believing they are master cause anything from occasional clicks to an entire pass of misaligned samples. When comparing paths, even a few milliseconds of timing difference creates an illusion of tonal change when you switch, so compensating it is not optional. If the devices share no clock reference, insert one explicit sample-rate conversion rather than letting an asynchronous state happen quietly.

## What to listen for

Use a loopback recording to check overload and abnormal noise, then compare paths with one input signal. Dullness, distortion or noise do not identify filter steepness or inadequate bit depth by themselves; also check level, cabling, input mode and source material.

Compare the summed mono result first, then see whether stereo width changes. Dullness can come from limited analogue bandwidth or from monitors weak in the top end; noise can be the converter's floor or the preamp ahead of it. Breaking the problem into stages beats swapping boxes wholesale. The synthesized chord below has not passed through switchable AD/DA hardware, so it trains listening habits rather than evaluating devices.

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"reed","phrase":["C3","G3","C4","E4","G4"],"label":"Sustained-harmony reference","label_en":"Sustained-harmony reference","hint":"This synthesizes notes without switchable AD/DA hardware. Compare converters using controlled recordings or an actual hardware loopback.","hint_en":"This synthesizes notes without switchable AD/DA hardware. Compare converters using controlled recordings or an actual hardware loopback."}
```

## Troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Recorded back with much less treble | Anti-alias settings, rate mismatch, cable losses | Unify rates, change cables, confirm filter mode |
| Grain or noise in quiet passages | Input gain too low, depth insufficient, source floor | Raise gain into range, inspect the source itself |
| Hard distortion at peaks | Analogue level too high, converter clipping | Lower input level, leave headroom and re-record |
| Occasional dropouts on a direct link | Clock master/slave setup, asynchronous state | Set a single master, or use sample-rate conversion |
| Paths sound different but conditions were unequal | Level, timing and monitoring volume matched? | Match level and timing, then compare again |
| More sample rate, still no detail recovered | Information lost at original sampling | Re-record at the source; it cannot be restored later |

## Common misconceptions

Sample rate sets a theoretical representable bandwidth; the usable passband also depends on the filter transition. Bit depth concerns amplitude quantisation, while actual system signal-to-noise ratio may fall short of its nominal depth. Assess DAC reconstruction with measurements and controlled listening.

Another misconception treats the staircase as the actual output, as if a DAC stepped in levels and needed extra smoothing. Real implementations may use oversampling, interpolation and noise shaping, with very different circuit forms. A third assumes a higher sample rate means a brighter tone; if the analogue front end lacks bandwidth, a higher rate only records more content above hearing, which does not help what you hear.

## Exercises and acceptance criteria

Run three exercises. First, loopback one channel: during a quiet passage, raise gain from low to the point where peaks keep a margin, logging noise and peak changes to find a workable starting point. Second, render the same material at two sample rates, record both back through one path, and see whether you can reliably tell them apart with the level matched — a check on whether the perceived difference is real. Third, create a clock mismatch on a direct link, note the pattern of dropouts, then unify the clock and see whether they vanish.

The acceptance criteria are these: you can list every condition that must be fixed for a fair comparison; you can explain why a higher nominal sample rate cannot restore lost information; and you can locate dullness, noise and distortion respectively in level, filtering, cabling or source. Reach that point and your judgement of converters returns to verifiable conditions rather than brand impressions.
:::

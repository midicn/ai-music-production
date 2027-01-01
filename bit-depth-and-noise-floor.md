---
id: bit-depth-and-noise-floor
site: prod
cat: A4
title: 位深与噪声底
title_en: Bit Depth and Noise Floor
summary: 位深决定量化噪声的底，也就是弱奏能安静到哪里
summary_en: Bit depth sets the quantisation noise floor, and therefore how quiet a soft passage can stay.
level: standard
tags: [录音, 位深, 噪声]
tags_en: [recording, bit depth, noise]
alias: [位深, 比特深度, 量化噪声, bit depth, word length, noise floor]
links:
  - "[[glossary:bit-depth]]"
  - "[[glossary:noise-floor]]"
  - "[[glossary:dither]]"
instances:
  - atepp-005000 | 钢琴 MIDI，可另行渲染为低电平音频后做量化实验 | Piano MIDI that can be rendered at low level for a separate quantisation experiment
  - openscore-000818 | 歌声与钢琴声部的 MIDI 参照，不包含不同位深的录音对照 | Voice-and-piano MIDI reference, without alternate bit-depth recordings
  - mutopia-001594 | 吉他练习曲的音符素材，可另制淡出音频检查量化 | Guitar-study notes for separately rendering a fade to examine quantisation
sources:
  - "https://downloads.izotope.com/guides/izotope-dithering-with-ozone.pdf"
  - "https://downloads.izotope.com/docs/rx6/39-dither/index.html"
  - Lipshitz, Wannamaker and Vanderkooy, Quantization and Dither, JAES
  - AES Convention paper on bit-depth audibility in quiet passages
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

你需要一段能渲染成音频的素材、一个能导出不同位深的工程，以及在安静段落里听清底噪的环境；本站的 MIDI 试听只用于观察弱奏与尾音，本身不包含不同位深的音频版本。读完应当会做四件事：说清位深与采样率各管什么；解释量化误差在什么情况下变成失真、抖动起什么作用；按起点选录音与交付位深，并在最终定点量化处配置抖动；用同一条浮点淡出做出可核查的加抖动与未加抖动对照。下面的做法是起点，不是要背的定值，先把这条立住，后面才不会把"提高增益"当成补救录制时留下的噪声。

## 问题

位深决定量化噪声的底，也就是弱奏能安静到哪里。24 位与 16 位的差别不是清晰度，而是安静程度与余量。很多讨论把位深说成清晰度，结果有人以为提高位深就能听到更多细节；真正发生的是噪声底下降，弱奏可以从噪声里露出来。如果录音时弱奏已经埋在话放或环境的噪声里，更高的位深也救不回来。反过来说，一个安静到能听见量化噪声的工程，通常意味着增益结构还有余量可以调整。把位深放在信号链的语境里看，才不会把它当成音色的旋钮。

## 信号链

定点 PCM 的位深决定可表示的幅度级数。量化误差在未加抖动时可能随信号变化，表现为失真；它并不天然集中在高频。合适的抖动可降低误差与信号的相关性，噪声整形则进一步改变噪声的频率分布。实际录音的底噪还受话筒、话放和转换器限制。这条链说明两件事：量化误差不是一种固定的"高频嘶声"，它与信号相关时更像失真；以及位深只是底噪的一部分，前面几级的噪声往往更早成为限制。把位深与抖动分工记清楚：抖动用来打断误差与信号的相关性，噪声整形用来把噪声挪到较不敏感的频段，两者都不是降噪工具。

## 摆位与参数

录音通常选 24 位，为演奏的突发峰值保留余量，电平应按素材和设备设定。源文件是 16 位，不代表 DAW 的内部运算也是 16 位；多数现代工程使用浮点处理。提高增益会同时提高已有噪声，不能恢复录制时没留下的信噪比。交付位深按接收方要求确定，在最终定点量化处配置抖动。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4"],"label":"钢琴弱奏参照","label_en":"Quiet piano reference","hint":"观察音符的衰减即可；这段合成演示没有位深切换，也没有展示录音噪声底。不要为寻找噪声而大幅提高监听音量。","hint_en":"Observe the note decay. This synthesis demo has no bit-depth switch and does not measure a recording noise floor; do not raise monitoring excessively to seek noise."}
```

这些做法是起点，不是定值。24 位为突发峰值留出的余量要让电平按素材和设备设定，而不是一律压得很低；16 位源文件进入浮点工程后，内部处理精度不受源文件限制，但重新量化回定点时仍要处理抖动。提高增益同时抬高信号与已有噪声，所以它不能补回录制时没留下的信噪比，只会在削波前把两者一起推高。交付位深取决于接收方要求；抖动加在最终那一次定点量化上，而不是在每一个中间环节反复添加。

```image
{"src":"assets/images/prod-bit-depth-and-noise-floor.svg","alt":"位深与噪声底的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bit Depth and Noise Floor: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把位深判断写成固定流程。第一步，确认素材来源：现代工程多为浮点处理，源文件位深不等于内部精度；先核对工程的记录方式。第二步，按起点选录音位深：通常用 24 位为突发峰值留余量，电平按素材与设备设定，不要为了余量把所有东西录得极小。第三步，检查弱奏是否原本就清晰：如果弱奏在录音时已经埋在话放或环境噪声里，提高位深不能恢复；回到增益结构去找原因。第四步，做对照时渲染一条浮点淡出，分别导出低位深、加抖动、未加抖动三个版本，统一增益后比较尾音与噪声。第五步，测试前降低监听音量，避免放大噪声时意外过响；把注意力放在音符之间的空隙。第六步，交付前按接收方要求确定位深，只在最终定点量化处配置抖动。第七步，记下对照结论与交付设置，避免下一次重新凭印象判断。

## 具体案例

库里的三条都提供可核查的素材，但都不包含现成的位深对照。钢琴 MIDI 那条可另行渲染为低电平音频后做量化实验：把同一条素材渲染成浮点淡出，再分别导出加抖动与未加抖动版本，统一增益比较尾音；这条参照只是 MIDI，不含不同位深的录音。歌声与钢琴声部的那条不包含位深对照：用它观察弱奏与尾音在实际音乐中的样子，再想想量化噪声会藏在哪一段安静空隙里；它不能证明哪一位深更好。吉他练习曲的音符素材可另制淡出检查量化：用它的音符做一条很轻的淡出，先在低电平下听尾音是否变得不连续，再决定是否需要抖动。这些素材只提供可演奏的内容，不能替你的设备测出噪声底。

## 听什么

要比较量化影响，可把同一条浮点淡出分别导出为低位深、加抖动和未加抖动版本，再统一增益比较尾音与噪声。测试时先降低监听音量，避免放大噪声时意外过响。本站 MIDI 试听用于观察弱奏与尾音，不包含这些不同位深的音频版本，不能据此断言 16 位一定粗糙、24 位一定可闻地更好。听的时候先抓尾音是否连续：未加抖动的低位深版本在极弱处可能出现与信号相关的失真，加抖动后噪声变得均匀但底噪略高。再把三个版本来回切换，而不是各听一遍；记忆会抹掉细微差别。最后确认比较是在统一增益下进行的，否则响度差会被误听成噪声差。

## 失败案例与排查

下面几种情形是位深与噪声底判断常见的弯路。左列是你听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 提高增益后噪声仍在 | 噪声在录音时就已存在 | 回到增益结构，不要指望后期提高位深补救 |
| 低位深淡出尾音出现失真感 | 量化误差与信号相关 | 导出加抖动版本再比较 |
| 加抖动后底噪略高 | 抖动本身是噪声 | 确认它只加在最终定点量化处 |
| 16 位源文件听起来与 24 位一样差 | 误以为内部也是 16 位 | 核对工程是否为浮点处理 |
| 输出文件在接口处削波 | 浮点余量不等于输出余量 | 检查最终定点文件的峰值 |
| 为找噪声把监听开得很大 | 测试音量过高 | 降低监听，在舒适音量下重听空隙 |
| 每个中间环节都加抖动 | 抖动被重复添加 | 只在最终量化处保留一次 |
| 把采样率问题当成位深问题 | 两者分别涉及时间与幅度 | 分别核对采样率与位深设置 |

## 常见误解

位深不能代替采样率，两者分别涉及幅度量化与时间采样。浮点处理的余量不等于音频接口或最终定点文件不会削波。抖动用于控制重新量化的失真，不是降噪或修复削波。还要补两条：位深不是音色的旋钮，它改变的是噪声底与余量；量化噪声也不总是集中在高频，它与信号相关时更接近失真。把这些分清，位深才不会成为玄学。

## 练习与验收标准

验收看动作，不看说法。第一，能说出位深与采样率各管什么。第二，能解释量化误差在什么情况下变成失真以及抖动的作用。第三，能按起点选录音位深，并解释为什么 24 位是起点而非定值。第四，能用同一条浮点淡出做出加抖动与未加抖动的可核查对照。第五，能解释为什么提高增益不能恢复录制时没留下的信噪比。第六，能在表格八种症状里认出至少三种并给出动作。六项里独立做到五项，就可以把这套流程用到自己的工程；做不到的回到对应那一节。

## 相关条目

进一步对照：[[glossary:bit-depth]]、[[glossary:noise-floor]]、[[glossary:dither]]。
:::

::: en

```image
{"src":"assets/images/prod-bit-depth-and-noise-floor-en.svg","alt":"位深与噪声底的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bit Depth and Noise Floor: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need material you can render to audio, a session that can export at different bit depths, and a quiet environment in which to hear the floor; the MIDI audition on this site illustrates soft passages and decays but contains no alternate bit-depth audio. By the end you should be able to say what bit depth and sample rate each control; explain when quantisation error becomes distortion and what dither does; choose recording and delivery depths from starting points and configure dither at final fixed-point quantisation; and make a checkable dithered/undithered comparison from one floating-point fade. The practices below are starting points, not values to memorise — fix that idea first or raising the gain will keep being treated as a cure for noise recorded at capture.

## The problem

Bit depth sets the level of quantisation noise, and therefore how quiet a soft passage can stay. The difference between 24 and 16 bits is not clarity but silence and headroom. Discussions often call bit depth clarity, leading people to expect more detail from a higher number; what actually happens is that the floor drops and soft passages emerge from it. If the soft passage was already buried in preamp or room noise at capture, a higher bit depth cannot bring it back. Conversely, a session quiet enough to reveal quantisation noise usually has gain-structure margin worth examining. Seen in the context of the signal chain, bit depth is not a tone control.

## Signal chain

Fixed-point PCM bit depth sets the number of representable amplitude levels. Without dither, quantisation error can depend on the signal and become distortion; it is not inherently concentrated at high frequencies. Suitable dither reduces that correlation, while noise shaping changes the noise spectrum. Microphones, preamps and converters also limit a recording's noise floor. This chain tells us two things: quantisation error is not a fixed high-frequency hiss but resembles distortion when correlated with the signal, and bit depth is only one part of the floor because earlier stages usually become the limit first. Keep the roles clear: dither breaks the correlation, noise shaping moves the noise to less sensitive bands, and neither is a noise-reduction tool.

## Placement and settings

Recording at 24 bits leaves practical room for unexpected peaks; set the level for the source and equipment. A 16-bit source file does not imply 16-bit internal processing: many DAWs mix in floating point. Gain raises existing noise as well as signal and cannot recover the original recording's signal-to-noise ratio. Choose delivery depth for the recipient and configure dither at final fixed-point quantisation.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4"],"label":"Quiet piano reference","label_en":"Quiet piano reference","hint":"Observe the note decay. This synthesis demo has no bit-depth switch and does not measure a recording noise floor; do not raise monitoring excessively to seek noise.","hint_en":"Observe the note decay. This synthesis demo has no bit-depth switch and does not measure a recording noise floor; do not raise monitoring excessively to seek noise."}
```

These practices are starting points. Twenty-four bits leaves room for unexpected peaks by letting level follow the source and gear rather than forcing everything very low; a 16-bit source entering a floating-point session does not limit internal precision, but requantising to fixed point still needs dither. Gain raises signal and existing noise together, so it cannot restore a signal-to-noise ratio that was never recorded — it just pushes both toward clipping. Delivery depth follows the recipient's requirement; dither belongs at the final fixed-point quantisation, not at every intermediate step.

## Executable steps

Make bit-depth judgement a fixed routine. First, confirm the source: modern sessions are usually floating point, so source depth is not internal precision; check how the session records. Second, choose a starting recording depth — 24 bits is usual to leave room for unexpected peaks, with level set for the source and gear rather than recorded extremely low for the sake of margin. Third, check whether the soft passage was clear at capture: if it was buried in preamp or room noise then, a higher depth cannot recover it; go back to the gain structure. Fourth, for a comparison render a floating-point fade and export reduced-depth, dithered and undithered versions, then compare tails and noise at matched gain. Fifth, lower the monitor level before testing so amplifying noise cannot make it painfully loud, and listen in the gaps between notes. Sixth, choose delivery depth for the recipient and configure dither only at final fixed-point quantisation. Seventh, record the comparison and delivery settings so the next decision does not rely on memory.

## Concrete cases

The three references in the library supply checkable material, none of it a ready-made bit-depth comparison. The piano MIDI can be rendered at low level for a quantisation experiment: render one floating-point fade, export dithered and undithered versions, and compare tails at matched gain; the reference is MIDI only, not alternate bit-depth recordings. The voice-and-piano reference contains no depth comparison: use it to observe how soft passages and decays behave in real music and ask where quantisation noise would hide in a quiet gap; it cannot prove one depth is better. The guitar-study notes can be used to render a separate fade for quantisation checks: make a very quiet fade from those notes, listen at low level for a tail that stops being continuous, then decide whether dither is needed. These references supply playable material; they cannot measure your equipment's floor.

## What to listen for

To examine quantisation, export one floating-point fade at reduced depth with and without dither, then compare the tails at matched gain. Lower monitor level before amplifying noise. The MIDI examples here illustrate soft passages and decays; they are not alternate bit-depth renders and cannot establish that 16 bits always sound grainy or that 24 bits are audibly better. Listen first for whether the tail stays continuous: an undithered low-depth version can become signal-dependent distortion at very low level, while dither makes the noise even at the cost of a slightly higher floor. Then switch among the three versions repeatedly rather than hearing each once, because memory erases small differences. Finally confirm the comparison is at matched gain, or a loudness difference will be mistaken for a noise difference.

## Failure cases and troubleshooting

These are common detours in bit-depth judgement. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Noise remains after raising gain | It was recorded at capture | Revisit the gain structure rather than expecting a higher depth to fix it |
| A low-depth fade sounds distorted at the tail | Quantisation error correlated with signal | Export a dithered version and compare |
| The floor rises slightly after dither | Dither is itself noise | Confirm it is applied only at final quantisation |
| A 16-bit source sounds no better after conversion | Internal processing assumed to be 16-bit | Check whether the session is floating point |
| Output clips at the interface | Floating-point headroom is not output headroom | Check the peak of the final fixed-point file |
| Monitors were raised to hunt for noise | Test level too high | Lower it and listen to the gaps at a comfortable level |
| Dither added at every intermediate step | Dither repeatedly applied | Keep one instance at final quantisation |
| A sample-rate fault treated as a depth fault | Time and amplitude are separate | Check sample rate and bit depth separately |

## Common misconceptions

Bit depth and sample rate describe amplitude quantisation and time sampling respectively. Floating-point headroom does not prevent clipping at an interface or a fixed-point output. Dither controls requantisation distortion; it does not remove noise or repair clipping. Two more: bit depth is not a tone control — it changes the floor and the headroom; and quantisation noise is not always concentrated at high frequencies but resembles distortion when correlated with the signal. Keep these separate and bit depth stops being a mystery.

## Practice and acceptance criteria

Judge actions, not claims. One: say what bit depth and sample rate each control. Two: explain when quantisation error becomes distortion and what dither does. Three: choose a recording depth from a starting point and explain why it is a starting point. Four: make a checkable dithered-versus-undithered comparison from one floating-point fade. Five: explain why raising gain cannot recover a signal-to-noise ratio that was never recorded. Six: recognise at least three of the eight symptoms and give an action for each. Manage five of the six independently and the routine is ready for your sessions; revisit the relevant section for the rest.

## Related entries

See also: [[glossary:bit-depth]], [[glossary:noise-floor]], [[glossary:dither]].
:::

---
id: dither-mastering
site: prod
cat: A8
order: 461
title: 母带抖动
title_en: Dither in Mastering
summary: 只在最后一次降位深时加抖动，16 位交付要算清噪声整形与峰值余量。
summary_en: Add dither only at the final bit-depth reduction, and account for noise shaping and peak margin on 16-bit releases.
level: standard
tags: [母带, 抖动, 位深, 量化, 噪声整形]
tags_en: [mastering, dither, bit depth, quantization, noise shaping]
alias: [母带抖动, 降位深, 抖动噪声, dithering, dither mastering]
links:
  - "[[glossary:dither]]"
  - "[[glossary:bit-depth]]"
  - "[[glossary:noise-floor]]"
  - "[[glossary:true-peak-limiter]]"
instances:
  - giantmidi-009128 | 道兰《鲁特琴教程集》的钢琴改编音量低、织体细，16 位截断时量化台阶最容易在弱音处露出来
  - openscore-000000 | 艺术歌曲的人声与钢琴同时收弱，加不加抖动在尾音上分得开
  - atepp-000369 | 格里格《夜曲》尾音渐弱，噪声整形把噪声推向高频后，弱奏段更耐听
sources:
  - Pohlmann, Principles of Digital Audio（McGraw-Hill）— 量化、抖动与噪声整形章节。
  - Lipschitz 与 Vanderkooy 在 AES 会议上关于量化与抖动噪声的论文 — 误差去相关与噪声整形的依据。
  - ITU-R BS.1770 与 EBU R128 — 真峰值与交付余量的计量口径。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你知道位深决定数字音频的量化精度，也能在 DAW 的导出窗口里找到位深与抖动选项。不需要先理解噪声整形的数学，但至少要能区分噪声底、量化失真和有损编码产生的失真。读完你应该能回答四个问题：抖动为什么只在最后一次降位深时加；随机噪声为什么能换掉跟着信号走的失真；噪声整形换来什么又带来什么风险；不同交付格式为什么要分别设峰值余量。更重要的是，你要能在弱奏尾音上做出加与不加抖动的同素材对照，而不是凭插件名字判断。

## 什么时候才需要抖动

16 位母带在最后一次截断时，最弱的那几秒会先坏。抖动不是给整条母带加一层噪声，而是在降位深的那一刻，把跟着信号走的量化失真换成稳定的细噪。

只在最后一次降位深时加。混音、母带处理与限制都在浮点里完成，导出 24 位时通常不必抖动，因为 24 位的噪声底已经低于大多数录音本底。真正需要的是 16 位交付：CD、部分广播与老式播放链路。若同一版还要转成有损格式，先做 16 位抖动，再编码；不要在有损编码之后补抖动。

判断是否需要抖动的标准只有一个：这一次的导出是不是最后一次降到 16 位。如果只是内部工作文件，或者还要继续处理，抖动应该留到真正交付的那一步。

## 误差怎么变成噪声

量化把连续幅度截到最近的格点，误差在弱音、长音与周期性强的材料上会排成有规律的形状，听感发沙。抖动在截断前加入约一个最低位的随机噪声，让误差与信号失去相关，代价是底噪略抬。噪声整形再把误差推向人耳不敏感的高频，换取中频更低的噪声。整形越重，高频噪声越多，也越容易在低码率编码与黑胶刻片时出问题。

这里说的约一个最低位是抖动幅度的量级，不是某个插件的精确刻度；不同实现与不同整形曲线会有差别。整形越重，高频能量越集中，因此在低码率 MP3 或黑胶刻片上要先试听再决定，不要默认越重越好。

## 参数与交付

位深决定要不要抖动，整形档位决定噪声往哪里去，真峰值余量决定编码后会不会削波。下表按常见交付场景列出起点值，接收方另有规范时以规范为准。

| 交付 | 位深 | 抖动 | 整形 | 峰值余量 |
| --- | --- | --- | --- | --- |
| CD / 16 位 WAV | 16 bit | TPDF | 轻到中 | -1 dBTP |
| 流媒体母带 | 24 bit | 通常不加 | 不加 | -1 dBTP |
| 归档母带 | 24 或 32 bit 浮点 | 不加 | 不加 | 留 3 到 6 dB |
| 有损预览 | 16 bit 源 | 加一次 | 轻 | 编码前留余量 |

表中余量是常见工作起点，不是永久承诺：归档保留 3 到 6 dB 是为了后续处理空间，若交付方指定了别的余量，按交付方要求执行。抖动一旦加过就不要再加第二次，多次抖动只会叠加噪声，不会让量化更干净。

## 听什么

听弱奏的尾音、钢琴的余韵与混响的尾巴。抖动开与关的差别不在响处，而在最后一两秒：是稳定的细噪，还是随音高变化的沙声。下面这段钢琴用弱起与长尾，方便对照。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","G4","E4","C5"],"label":"弱奏尾音里的量化噪声","label_en":"Quantization noise in a soft tail","hint":"注意尾音是稳定的细噪，还是随音高变化的沙声","hint_en":"Listen for steady hiss versus pitch-linked grit in the tail"}
```

这个音源只提供固定音符的钢琴参照，不会真的执行 16 位截断，也不会替你切换抖动。能核查的做法是在 DAW 里导出两份 16 位文件，一份加抖动一份不加，在相同音量下比较尾音。

## 做坏的地方

在有损编码后再加抖动，只会把噪声留在已经损失过的信号上；给 24 位母带加 16 位抖动，等于白抬底噪；重整形在低码率 MP3 或黑胶上可能变成高频嘶声。若发行方要求未抖动母带，就交未抖动版，另附一份 16 位参考。抖动不能补救过载、削波或糟糕的录音，它只处理最后一次量化。

还有一种错误是把抖动放在限制器之前。限制器会改变信号电平，跟着改变噪声整形后的噪声分布，结果等于让后级重新决定了噪声的形状。抖动在链上的位置必须最后，这和它是不是 16 位无关。

```image
{"src":"assets/images/prod-dither-mastering.svg","alt":"母带抖动的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Dither in Mastering: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 确认这次导出是不是最后一次降位深；若还要继续处理，先不要加抖动。
2. 按交付对象选择位深与抖动：16 位交付加抖动，24 位交付通常不加。
3. 选择整形档位，16 位交付从中等整形起步，低码率或黑胶用途先试听高频。
4. 导出两份 16 位文件，一份加抖动一份不加，其他设置完全一致。
5. 在相同音量下比较弱奏尾音，判断是稳定细噪还是随音高变化的沙声。
6. 测一次真峰值，确认有损编码后仍有余量，再编码试听。
7. 保存未抖动的母带与抖动后的交付版，不要把抖动后的文件再当母带继续处理。

## 具体案例

设想一份安静的钢琴改编要交 CD。可核查的做法是：从同一份浮点母带导出两份 16 位文件，只在抖动上做区别，循环最后一两秒弱奏，看量化台阶是否变成稳定细噪。这个测试验证的是抖动，不是某个插件的预设名。

第二个场景是同一版还要交流媒体。做法是保留 24 位未抖动母带作为交付版，另外从 16 位抖动版生成有损预览，并测编码后真峰值。若预览高频出现嘶声，改轻整形档位重导，不要在有损文件上补抖动。

第三个场景是发行方要求未抖动母带。做法是照要求交未抖动版，另附一份 16 位抖动参考，并在交付说明里写清两版的位深与抖动状态，让接收方自行选择。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 弱奏尾音有随音高变化的沙声 | 抖动是否加上 | 16 位导出未加抖动 | 重导一份加抖动版本对比 |
| 高频出现嘶声 | 整形档位 | 整形过重或用于低码率 | 改轻整形，编码后试听 |
| 底噪抬高但音质没变 | 位深与抖动 | 24 位文件被加了 16 位抖动 | 去掉抖动重导 |
| 有损版噪声更明显 | 抖动顺序 | 编码后才加抖动 | 先 16 位抖动再编码 |
| 抖动效果被抹掉 | 抖动位置 | 抖动后还有处理级 | 把抖动移到链尾 |
| 编码后真峰值超限 | 峰值余量 | 余量留得不够 | 按交付规范留余量并重导 |
| 两版听起来完全一样 | 对照方法 | 没在弱奏尾音上比 | 循环最后一两秒做同音量对照 |

排查顺序建议固定为：位深、抖动有无、抖动位置、整形档位、峰值余量、对照位置。先在弱处建立可听差别，再谈参数。

## 练习与验收标准

练习一：从同一浮点母带导出两份 16 位文件，一份加抖动一份不加，循环弱奏尾音盲听。验收标准是你能否指出哪一份是稳定细噪，并说明判断来自尾音而不是响处。

练习二：把整形档位从轻到重各导一版，并在低码率编码后试听。验收标准是你能说明重整形换来什么、带来什么风险，而不是只说越重越好。

练习三：检查一份交付文件的位深、抖动状态与真峰值余量。验收标准是你能在不打开插件界面的情况下，说出这份文件是否需要抖动以及余量是否满足交付规范。

完成这三步后，你应该能按交付场景决定抖动的开关与位置，而不是套用固定设置。做不到时，回到排查表按顺序重来。

## 相关条目

进一步对照：[[glossary:dither]]、[[glossary:bit-depth]]、[[glossary:noise-floor]]、[[glossary:true-peak-limiter]]。
:::

::: en

```image
{"src":"assets/images/prod-dither-mastering-en.svg","alt":"母带抖动的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Dither in Mastering: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you know bit depth sets the precision of digital audio and can find the bit-depth and dither options in your DAW's export window. You do not need the mathematics of noise shaping first, but you should tell the noise floor, quantization distortion and lossy-coding artifacts apart. By the end you should answer four questions: why dither belongs only at the final bit-depth reduction; why random noise replaces signal-linked distortion; what noise shaping buys and what risk it adds; and why different delivery formats need different peak margins. More importantly, you should be able to make a same-material comparison with and without dither on a soft decay instead of judging by a plugin's name.

## When dither belongs

A 16-bit master fails first in its quietest seconds. Dither is not a noise layer over the whole record; it is the choice made at the final truncation, trading signal-linked quantization distortion for steady, low-level hiss.

Only at the last bit-depth reduction. Mixing, mastering and limiting happen in float, and a 24-bit export usually needs no dither because its noise floor already sits below most recordings. The real case is 16-bit delivery: CD, some broadcast chains and older players. If the same version will be encoded lossily, dither to 16 bit first and encode afterwards; never add dither after the codec.

The test for whether dither is needed has one part: is this export the final reduction to 16 bit? If it is an intermediate working file or more processing will follow, leave dither until the delivery step.

## How the error becomes audible

Quantization snaps continuous amplitude to the nearest step. On soft notes, long tones and periodic material the error lines up into a pattern and sounds gritty. Dither adds about one least significant bit of random noise before truncation so the error decorrelates from the signal, at the cost of a slightly higher floor. Noise shaping pushes that error toward high frequencies where hearing is less sensitive, buying a quieter midrange. Heavier shaping means more high-frequency noise and more trouble in low-bitrate codecs and lacquer cutting.

About one least significant bit is an order of magnitude for dither level, not an exact plugin scale; implementations and shaping curves differ. Heavier shaping concentrates more energy up high, so audition before committing to low-bitrate MP3 or vinyl rather than assuming more is better.

## Settings and delivery

Bit depth decides whether dither is needed, the shaping curve decides where the noise goes, and true-peak margin decides whether encoding clips. The table lists starting points for common delivery cases; follow the receiver's specification when one exists.

| Delivery | Bit depth | Dither | Shaping | Peak margin |
| --- | --- | --- | --- | --- |
| CD / 16-bit WAV | 16 bit | TPDF | Light to medium | -1 dBTP |
| Streaming master | 24 bit | Usually none | None | -1 dBTP |
| Archive master | 24 or 32-bit float | None | None | 3 to 6 dB left |
| Lossy preview | 16-bit source | Once | Light | Margin before encoding |

The margins are common working starting points, not permanent promises. Keeping 3 to 6 dB on an archive master preserves room for later work; if the distributor specifies a different margin, follow that requirement. Once dither has been applied, do not add it again: repeated dither only piles up noise without making quantization cleaner.

## What to listen for

Hear the tail of a soft note, piano decay and reverb. The difference is not in the loud part but in the last second or two: steady hiss or pitch-linked grit. The piano figure below starts softly and leaves a long tail.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "G4", "E4", "C5"], "label": "Quantization noise in a soft tail", "label_en": "Quantization noise in a soft tail", "hint": "注意尾音是稳定的细噪，还是随音高变化的沙声", "hint_en": "Listen for steady hiss versus pitch-linked grit in the tail"}
```

This source only plays a fixed piano figure. It does not perform a 16-bit truncation and will not toggle dither for you. The checkable method is to export two 16-bit files from the DAW, one dithered and one not, and compare the tail at the same volume.

## Where it goes wrong

Dither after lossy encoding only adds noise to an already damaged signal. A 16-bit dither on a 24-bit master raises the floor for nothing. Heavy shaping can turn into high-frequency hiss in low-bitrate MP3 or on vinyl. If the distributor asks for an undithered master, send that and attach a 16-bit reference. Dither cannot fix overload, clipping or a bad recording; it only handles the final quantization.

Another mistake is placing dither before the limiter. A limiter changes the signal level and with it the distribution of shaped noise, so a later stage effectively redecides the noise shape. Dither's position must be last, whatever the bit depth.

## Actionable steps

1. Confirm whether this export is the final bit-depth reduction. If more processing will follow, do not add dither yet.
2. Choose bit depth and dither by destination: dither for 16-bit delivery, normally none for 24-bit delivery.
3. Pick a shaping setting, starting from medium for 16-bit, and audition the highs first for low-bitrate or vinyl use.
4. Export two 16-bit files with every setting identical except dither.
5. Compare the soft decay at the same volume, deciding between steady hiss and pitch-linked grit.
6. Measure true peak once, confirm margin after lossy encoding, then encode and listen.
7. Keep the undithered master and the dithered delivery copy. Do not treat the dithered file as a master for further work.

## A concrete case

Take a quiet piano arrangement going to CD. A checkable approach: export two 16-bit files from the same float master, differ only in dither, loop the last second or two of soft playing and see whether quantization steps become steady hiss. This tests dither, not a plugin preset name.

A second case is the same version also going to streaming. Keep the 24-bit undithered master as the delivery copy, generate the lossy preview from the dithered 16-bit version and measure the encoded true peak. If the preview hisses in the highs, reduce the shaping and re-export rather than adding dither after the codec.

A third case is a distributor asking for an undithered master. Send that as requested, attach a separate 16-bit dithered reference and state the bit depth and dither status of each in the delivery note so the receiver can choose.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Pitch-linked grit in a soft tail | Whether dither was applied | 16-bit export without dither | Re-export a dithered version and compare |
| Hiss in the highs | Shaping setting | Shaping too heavy for the target | Lighten shaping and listen after encoding |
| Floor rises with no quality gain | Bit depth and dither | 16-bit dither on a 24-bit file | Remove dither and re-export |
| Noisier lossy version | Dither order | Dither added after encoding | Dither to 16 bit before encoding |
| Dither effect erased | Dither position | Another stage follows the dither | Move dither to the end of the chain |
| Encoded true peak exceeds limit | Peak margin | Margin too small | Leave margin per spec and re-export |
| Two versions sound identical | Comparison method | Soft decay was not compared | Loop the last second or two at matched volume |

Keep the checking order fixed: bit depth, dither on or off, dither position, shaping, peak margin, comparison spot. Establish an audible difference in the quiet part before discussing settings.

## Exercises and acceptance

Exercise one: export two 16-bit files from one float master, one dithered and one not, and listen blind to the soft decay. You pass when you can say which has steady hiss and name the tail as the basis rather than a loud passage.

Exercise two: export one version at each shaping setting from light to heavy and listen after low-bitrate encoding. You pass when you can say what heavier shaping buys and what risk it adds instead of simply saying heavier is better.

Exercise three: inspect a delivery file's bit depth, dither status and true-peak margin. You pass when you can say whether that file needs dither and whether its margin meets the delivery specification without opening a plug-in interface.

After these three, you should decide dither on and position from the delivery case rather than from a fixed setting. If you cannot, go back to the check table in order.

## Related entries

See also: [[glossary:dither]], [[glossary:bit-depth]], [[glossary:noise-floor]], [[glossary:true-peak-limiter]].
:::

---
id: noise-sources
site: prod
cat: B3
title: 噪声源
title_en: Noise Sources
summary: 噪声没有基频，却是鼓、气声与纹理的原料。
summary_en: Noise has no fundamental, yet it supplies drums, breath and texture.
level: standard
tags: [合成, 噪声, 打击乐, 纹理]
tags_en: [synthesis, noise, percussion, texture]
alias: [噪声源, 白噪声, 粉红噪声, 棕噪声, noise, white noise, pink noise]
links:
  - "[[glossary:timbre]]"
  - "[[glossary:eq]]"
  - "[[instrument:drum-kit]]"
  - "[[period:modern]]"
instances:
  - oga-000009 | 曲目可提供海滩场景的配器参考；海浪音色及其频谱取决于渲染音源 | The piece offers beach-scene orchestration; seashore timbre and spectrum depend on the rendering source
  - oga-000014 | 可比较鼓点的有调与噪声成分，具体合成结构仍需查看所用音源 | Compare pitched and noise-like drum components; inspect the sound source before claiming a synthesis structure
  - oga-000098 | 海浪、掌声等 GM 音色可作纹理参考，不等同于原场景音效录音 | Seashore and applause GM patches offer texture references, not original scene recordings
sources:
  - Curtis Roads, The Computer Music Tutorial.
  - Udo Zölzer, DAFX.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
噪声在合成器里为什么和振荡器并列？它没有音高，似乎只能做沙沙声，可鼓组、气声、风声与电影纹理都离不开它。原因不在音高，而在它提供了振荡器给不了的频谱原料。

## 读者前提与学习目标：是什么与为什么

读者需要知道滤波器可以让某些频率通过、包络描述音量随时间的形状，理解频谱是能量按频率的分布即可，不必先学随机过程。这里的「是什么」是白、粉红、棕三类噪声的频谱斜率，以及它们经滤波与包络塑造后的用途；「为什么」要单独学，因为「噪声」在混音里常被当成要去掉的杂质，但在声音设计里它是鼓、气声与纹理的原料，搞不清颜色就会把需要的能量滤掉。读完应能回答：噪声是什么、为什么它能当原料、怎么听出来颜色与滤波的差别、哪里容易错。四问答完，才知道该选哪种噪声。

## 难在哪

难点在于噪声没有音高，无法用「高一个八度」的方式描述，只能用频谱的能量分布。白噪声在每赫兹带宽上能量相同，因此越高的八度包含越宽带宽，总能量越大，听起来偏亮；粉红噪声每升一个八度能量下降，各八度总能量近似相等，听感平衡；棕噪声低频更多，听起来偏暗。实际音频必须带限，不能生成无限带宽的理想噪声，否则既浪费算力又超出听觉范围。还有一层难处：噪声的听感强依赖电平与上下文，同样一段噪声在独奏里像沙沙声，垫在鼓下面就像空气感，不能只靠频谱判断用途。

## 它怎么工作

理想白噪声的功率谱密度在每Hz带宽内相同，因此越高的一个八度包含越宽带宽、总功率越大。粉红噪声的功率谱密度约按1/f下降，即每升一个八度下降3 dB，使每八度总功率近似相等；棕噪声约按1/f²下降，低频比例更高。实际音频必须带限，不能生成无限带宽的理想噪声。把判据落到 octave 上：白噪声每倍频程带宽翻倍，总功率随之增加；粉红噪声每倍频程下降 3 dB，正好抵消带宽增长；棕噪声每倍频程下降 6 dB，低频占优。带限的上限通常设在听觉范围之上，下限则避开直流与极低频，以免占用动态余量。这些斜率为起点，具体实现可有偏差。

## 数值怎么变成声音

先在相同感知响度下比较噪声颜色，再用滤波和包络塑造用途。短噪声叠在鼓音头上可增加擦击感，长包络可形成气流或环境层。滤波共振可让随机信号呈现音高感；是否「近」或「远」还取决于电平、混响和上下文，不能只由高通或低通决定。做法上可以分两步：先定颜色，白噪声适合镲片与短促擦击，粉红适合风声与铺底，棕适合低频纹理；再定形状，短包络做打击，长包络做气流。带通的中心频率扫动时，噪声会在某个位置出现音高感，这是共振在起作用，不是噪声本身有了基频。把「颜色」与「形状」分开调，才不会在两者间反复横跳。

## 耳朵要抓的点

在合成器里先只开噪声源，保持输出电平，给它加缓慢扫动的带通，听中心频率怎样带出音高感。再固定滤波，缩短或延长包络，比较短打击与持续气流。例曲提供节奏或场景参照，具体音色结构需查看所用音源。判断颜色时先对齐感知响度，否则更响的一段会被误听成更亮；判断共振时让中心频率从低到高缓慢移动，记下音高感出现的位置；判断包络时固定其余参数，只改衰减时间，听它从「嚓」变成「呼」。每个判断都只改一个变量，结果才可复现。

```audiolab
{"type":"instrument","drum":"42","synth":"perc","phrase":["42","42","38","42"],"label":"镲片与军鼓的短声","label_en":"Short hat and snare sounds","hint":"比较镲片和军鼓的衰减与明暗；在合成器里用白噪声、滤波与包络重做，才能检验参数的作用。","hint_en":"Compare hat and snare decay and brightness. Rebuild them with white noise, filtering and an envelope in a synth to test those parameters."}
```

## 容易弄错的

以为噪声没有音高就没有用途；以为噪声只是特殊效果，其实它每天都在鼓组与气声里；以为噪声越大越有力量，过量只会把中频糊住。还有一种误解是把共振带来的音高感当成噪声本身有基频：基频来自滤波器的共振峰，不是噪声源。把「近」与「远」完全归因于高通或低通也不对，电平、混响与上下文都参与其中。最后，未带限的理想噪声在现实里不存在，任何实现都必须设上下限。

```image
{"src":"assets/images/prod-noise-sources.svg","alt":"噪声源的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Noise Sources: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

先只开噪声源，把输出电平固定，分别选白、粉红与棕噪声，在相同感知响度下比较明暗。再加一个带通，把中心频率从低到高缓慢扫动，记下音高感开始出现的位置。然后固定滤波，把包络从极短逐步延长，比较「嚓」与「呼」的分界。接着把共振提高，确认音高感随共振增强，而不是随噪声本身变化。最后把噪声叠到一段鼓上，从很小的量开始加，找出擦击感刚好出现的比例。每一步都只改一个参数，并写下一句可核对的听感描述。

## 具体案例

库里的 oga-000009 提供海滩场景的配器参考，但海浪音色及其频谱取决于渲染音源，不能据此断定合成结构。oga-000014 可比较鼓点的有调与噪声成分，具体合成结构仍需查看所用音源。oga-000098 的海浪、掌声等 GM 音色可作纹理参考，不等同于原场景音效录音。听这些例子时把注意力放在明暗、衰减与是否带音高感上，具体频谱以实际音源为准，这里只示范观察角度。

## 失败案例与排查

按听感回查，先定颜色，再看滤波与包络。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 噪声太亮刺耳 | 用了白噪声或未带限 | 噪声颜色与上限频率 | 换粉红或棕，加带限 |
| 听不出颜色差别 | 没对齐感知响度 | 比较时的电平 | 同响度下重听 |
| 出现意外的音高 | 滤波共振过强 | 共振量 | 降低共振或移动中心频率 |
| 中频被糊住 | 噪声量过大 | 叠加比例 | 从更小量开始加 |
| 短声变成长气流 | 包络衰减过长 | 衰减时间 | 缩短包络 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从盲听开始：在相同响度下放白、粉红、棕三种噪声，说出各是哪种，再核对设置。第二步是共振测试：缓慢扫动带通中心频率，指出音高感出现的位置，并说明它来自共振而非基频。验收标准写具体：能说出三种噪声每倍频程的功率变化方向，能解释为什么实际噪声必须带限，能说明颜色与形状是两个独立变量。哪里容易错，就错在把共振当基频、把噪声当纯特效、把远近只归于滤波；这三点说清，本条即达标。

## 相关条目

进一步对照：[[glossary:timbre]]、[[glossary:eq]]、[[instrument:drum-kit]]、[[period:modern]]。
:::

::: en
Why does noise sit beside the oscillator on a synth? It has no pitch and seems useful only for hiss, yet drums, breath, wind and film depend on it. The reason is not pitch but the spectral raw material an oscillator cannot provide.

```image
{"src":"assets/images/prod-noise-sources-en.svg","alt":"噪声源的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Noise Sources: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers should know a filter passes some frequencies and an envelope shapes level over time, and understand a spectrum as energy spread across frequency; stochastic processes are unnecessary. The "what" is the spectral slope of white, pink and brown noise and what they become after filtering and enveloping. The "why" matters because noise is often treated as an impurity to remove in mixing, while in sound design it is the raw material of drums, breath and texture — miss the colour and you filter away the energy you needed. By the end you should answer: what noise is, why it works as a source, how to hear colour versus filtering, and where mistakes hide. All four tell you which noise to pick.

## Where it gets hard

Noise has no pitch, so it cannot be described by "an octave higher" — only by the distribution of energy across frequency. White noise has equal energy per hertz, so each higher octave spans more bandwidth and carries more total energy, sounding bright. Pink noise loses energy per octave, so each octave carries roughly equal total energy and sounds balanced. Brown noise favours lows and sounds dark. Real audio must be band-limited; ideal infinite-bandwidth noise cannot be generated, and would waste computation beyond hearing. A further difficulty is that noise depends strongly on level and context: the same noise reads as hiss alone and as air under a drum, so spectrum alone cannot decide its use.

## How it works

Ideal white noise has constant power spectral density per Hz, so each higher octave spans more bandwidth and contains more total power. Pink-noise density falls approximately as 1/f, or 3 dB per octave, giving roughly equal total power per octave. Brown noise follows about 1/f² and favours lows. Real audio must be band-limited rather than infinite-bandwidth ideal noise. On the octave criterion: white noise doubles bandwidth per octave and gains total power; pink falls 3 dB per octave, exactly offsetting bandwidth growth; brown falls 6 dB per octave, so lows dominate. The upper limit is normally placed above hearing and the lower limit avoids DC and very low frequencies that would eat headroom. These slopes are starting points; implementations may differ.

## From numbers to sound

Compare noise colours at similar perceived loudness before applying filters and envelopes. Short noise can add a scrape to a drum attack; a longer envelope can suggest airflow or ambience. Resonant filtering can give random sound a pitch impression. Distance also depends on level, reverb and context, not high-pass or low-pass filtering alone. Work in two stages: choose the colour — white for cymbals and short scrapes, pink for wind and pads, brown for low texture — then choose the shape — a short envelope for percussion, a long one for airflow. Sweeping a band-pass centre slowly makes a pitch impression appear at some point; that is resonance at work, not a fundamental in the noise. Adjust colour and shape separately or you will keep trading one for the other.

## What the ear should catch

In a synthesizer, enable only the noise source and sweep a band-pass at stable output level to hear pitch emerge near its centre. Hold filtering fixed and shorten or lengthen the envelope to compare percussion and sustained airflow. The linked pieces supply rhythm or scene references; inspect the actual sound source before describing its synthesis structure. When judging colour, align perceived loudness first, or the louder excerpt will be mistaken for brighter. When judging resonance, move the centre slowly from low to high and note where the pitch impression starts. When judging envelope, fix everything else and change only decay, hearing "ch" become "hoo". Change one variable per test so results are repeatable.

```audiolab
{"type": "instrument","drum":"42","synth":"perc","phrase":["42","42","38","42"],"label":"Short hat and snare sounds","label_en":"Short hat and snare sounds","hint":"Compare hat and snare decay and brightness. Rebuild them with white noise, filtering and an envelope in a synth to test those parameters.","hint_en":"Compare hat and snare decay and brightness. Rebuild them with white noise, filtering and an envelope in a synth to test those parameters."}
```

## Easy to get wrong

That noise is useless because it has no pitch; that it is only a special effect, when it is in every kit and breath; that more noise means power, when excess smears the midrange. Another mistake is treating the resonance-induced pitch impression as a fundamental in the noise: it comes from the filter's resonant peak. Attributing near and far entirely to high-pass or low-pass is also wrong — level, reverb and context all participate. Finally, ideal unband-limited noise does not exist in practice; every implementation must set limits.

## Executable steps

Enable only the noise source, fix the output level, and compare white, pink and brown at similar perceived loudness. Add a band-pass and sweep its centre from low to high slowly, noting where a pitch impression appears. Fix the filter and extend the envelope from very short to long, finding the boundary between "ch" and "hoo". Raise resonance and confirm the pitch impression grows with it rather than with the noise itself. Finally layer the noise under a drum passage, starting very quietly, and find the ratio where scrape becomes just audible. Change one parameter per step and write one checkable listening sentence.

## A concrete case

In the library, oga-000009 offers beach-scene orchestration, but seashore timbre and spectrum depend on the rendering source, so no synthesis structure can be claimed. oga-000014 allows comparison of pitched and noise-like drum components, with the actual source still needing inspection. oga-000098's seashore and applause GM patches offer texture references, not original scene recordings. Focus on brightness, decay and whether a pitch impression appears; verify the spectrum against the actual source. These entries only model the approach.

## Failure cases and checks

Work back by symptom: colour first, filtering and envelope second.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Noise is too bright and harsh | White noise used or no band limit | Colour and upper limit | Switch to pink or brown, add a limit |
| Cannot hear colour differences | Loudness not aligned | Level during comparison | Re-listen at equal loudness |
| Unexpected pitch appears | Filter resonance too strong | Resonance amount | Lower resonance or move centre |
| Midrange smeared | Too much noise layered | Mixing ratio | Start from a smaller amount |
| Short sound became long airflow | Envelope decay too long | Decay time | Shorten the envelope |

## Exercises and acceptance: how to hear it and where it goes wrong

Start blind: play white, pink and brown noise at equal loudness, name each, then check the setting. Next, resonance test: sweep a band-pass centre slowly, name where the pitch impression appears, and say it comes from resonance rather than a fundamental. Acceptance is concrete: you can state the power-change direction per octave for all three colours, explain why real noise must be band-limited, and say why colour and shape are independent variables. The places to go wrong are treating resonance as a fundamental, noise as pure effect, and distance as filtering alone. Get those three right and this entry is learned.

## Related entries

See also: [[glossary:timbre]], [[glossary:eq]], [[instrument:drum-kit]], [[period:modern]].
:::

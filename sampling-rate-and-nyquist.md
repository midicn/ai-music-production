---
id: sampling-rate-and-nyquist
site: prod
cat: B4
title: 采样率与奈奎斯特
title_en: Sample Rate and Nyquist
summary: 采样率划出可记录的最高频率，奈奎斯特给出这条上限。
summary_en: Sample rate sets the highest frequency a system can capture; Nyquist gives that ceiling.
level: core
tags: [采样率, 奈奎斯特, 数字音频]
tags_en: [sample rate, nyquist, digital audio]
alias: [采样率, 奈奎斯特频率, 抗混叠上限, nyquist frequency]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:harmonics]]"
  - "[[glossary:pitch]]"
  - "[[instrument:samplers]]"
instances:
  - pdmx-000251 | 钢片琴的高音泛音接近听觉上限，采样率不足时这里最先变空
  - atepp-000381 | 格里格《钟声》依赖高音区的金属泛音，降采样后最先变钝
  - groove-000000 | 放克鼓循环的踩镲集中在高频，低采样率下镲片先失去边缘
sources:
  - Harry Nyquist, Certain Topics in Telegraph Transmission Theory — 用于核对采样上限的原始论述。
  - Ken C. Pohlmann, Principles of Digital Audio — 用于核对采样率与转换滤波的通行说法。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你知道音频以采样率描述、能在 DAW 里查看工程的采样率设置，也能把一段音频导出成不同采样率的文件。不需要先学信号处理，但要先接受一个前提：采样率决定的是可记录频率的上限，而不是声音好坏的刻度。读完你应该能用 fs 除以二算出奈奎斯特频率，说明超过上限的能量为什么不会乖乖消失而会折回低频，解释抗混叠滤波为什么必须在采样前完成，并能说清 44.1、48、88.2 与 96 kHz 各自的用途差别。你还要能在钢片琴或踩镲这类高频素材上设计可核查的对照，并且知道这里的合成演示只是音符素材，不能充当频谱证据。

## 卡住的地方

采样每秒只取有限个点，为什么还能还原连续的声音？又为什么有些高频消失后，变成了另一种声音？

第一个问题指向采样定理：有限个点之所以够用，是因为声音在采样之前已经被限制在可表示的带宽内，重建时按同样规则插值。第二个问题指向它的反面：如果带宽没有被限制住，超过上限的成分不会安静地消失，它们会以另一个频率重新出现。于是同样一段音乐，在采样率不足时不是简单地少了高频，而是多了原本不存在的中频杂音。

## 工作方式

采样把连续波形按固定间隔取值。每秒取 fs 个点，能表示的最高频率是 fs/2，也就是奈奎斯特频率。44.1 kHz 的上限约 22.05 kHz，刚好覆盖多数人的听觉范围。超过上限的成分不会凭空消失，而会折回低频，变成与原始演奏无关的音。所以采样前必须用抗混叠滤波把上限以上压掉，这一步通常由转换芯片完成。48 kHz 给影视与视频留出余量；96 kHz 更多是为后续处理与变调留空间，而不是让耳朵听到更高。

折回的频率可以算出来：一个高于奈奎斯特频率 fs/2 的 f，会被表示成 fs 减 f 落在可听频段里。采样率越低，折回越快，原本在听觉上限之外的能量就越容易落进人耳敏感的区域。抗混叠滤波的任务就是在采样发生之前把这段能量压掉，因此它属于模拟前端的一环，不能等到数字域再补。数字域的滤波器只能拦住已经在采样时折回来的混叠，无法把它们还原成原来的高频。这也是为什么降采样的顺序必须是先滤波再抽点，反过来做会把混叠固化进数据里。

## 旋钮与做法

音乐交付常用 44.1 kHz 或 48 kHz。素材要大幅变调或拉伸时，录 88.2 或 96 kHz，给算法留余量。降采样要先滤波再抽点，顺序不能反。检查频谱时看 20 kHz 附近有没有突然截断，那通常是滤波器的脚印。

选择采样率的依据是用途而不是数字大小：纯音乐交付沿用 44.1 kHz 或 48 kHz 都能满足听觉范围；影视与视频配乐统一到 48 kHz，可以避免后期再转一次；素材要大幅变调或时间拉伸时，用 88.2 或 96 kHz 录制，给算法留出高于听觉范围的余量，让处理之后仍保留可听频段内的细节。做降采样时，先让抗混叠滤波把新奈奎斯特频率以上的能量压掉，再抽取样点，顺序颠倒就等于把混叠写进文件。检查一段转换结果时，看频谱在 20 kHz 附近有没有突然截断的悬崖，那通常是滤波器的脚印；也可以看高频是否出现原本没有的金属味，那是折回能量的听感。

## 耳朵要抓的点

先听钢片琴或钟类的高音，注意上方那层细碎的泛音。再把同一段降到 22.05 kHz 播放，高频会变暗，某些亮片会变成中频的沙声。踩镲的金属感也会先失去边缘。最后听低音，采样率对低频的影响很小，别把变调感错当成采样率问题。

```audiolab
{"type":"instrument","gm":"Celesta","synth":"struck","phrase":["C6","E6","G6","C7"],"label":"钢片琴的高音泛音","label_en":"High partials on celesta","hint":"切到真实音色，听高音区上方的细碎泛音；再想同一段降到 22.05 kHz 后，这些泛音会先消失","hint_en":"Switch to the real timbre and hear the fine partials above the high notes; then imagine the same phrase at 22.05 kHz, where those partials go first"}
```

切到真实音色，听高音区上方的细碎泛音，再对照同一段在 22.05 kHz 上限下的情形，这些泛音会先消失或折回。听辨顺序要固定：先高频泛音，再踩镲边缘，最后低频。低频几乎不受采样率影响，如果把变调或音色变化误判成采样率问题，就会去改一个无关的旋钮。这里的合成演示只提供音符素材，不切换采样率或滤波器，不能拿它当频谱对照的证据。

## 容易弄错的

以为采样率越高声音越好；以为超声波成分完全无用；以为降采样只是把高频音量调小。

第一个错误把采样率当成质量标签，实际上超过 96 kHz 对回放的收益有限，麦克风、房间与监听往往先成为瓶颈，更高的采样率主要给变调、时间拉伸与非线性处理留余量。第二个错误忽略超声波成分虽然不能直接听见，却会在采样与处理中折回可听频段，所以抗混叠滤波要先处理它们。第三个错误把降采样想成拉低高频推子，真正要做的是先滤波再抽点，否则折回的能量会变成新的中频成分，而不是单纯变暗。

```image
{"src":"assets/images/prod-sampling-rate-and-nyquist.svg","alt":"采样率与奈奎斯特的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample Rate and Nyquist: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在 DAW 里确认当前工程与目标文件的采样率，写下奈奎斯特频率，判断素材的高频是否接近上限。
2. 准备一段高频丰富的素材，如钢片琴高音或踩镲，保留未处理的原始文件。
3. 做降采样时先启用抗混叠滤波，再抽点，不要颠倒顺序；另做一版不滤波的对照，只在受控条件下比较。
4. 在频谱上看新奈奎斯特频率附近有没有折回能量，在 20 kHz 附近有没有突然截断。
5. 匹配电平后盲听高频空气感、踩镲边缘与中频是否出现沙声，把结论限定在这段素材与这次设置。
6. 若素材要大幅变调或拉伸，回到录制环节改用 88.2 或 96 kHz 重新采集，而不是事后提高采样率标签。

## 具体案例

场景一：一段 44.1 kHz 的音乐要进 48 kHz 的视频工程。正确做法是重采样一次并保持全程统一，而不是改文件头上的数字；改标签会改变播放速度与音高。

场景二：降采样后踩镲失去金属边缘，中频出现沙声。先看频谱在新奈奎斯特频率附近有没有折回能量，再确认降采样前是否真正做了抗混叠滤波；若没有，重新按先滤波后抽点的顺序渲染。

场景三：素材计划做大幅变调。不要先按 44.1 kHz 录完再想办法，改用 88.2 或 96 kHz 录制，给算法留出高于听觉范围的余量，处理后再交付到目标采样率。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 高频变暗、亮片消失 | 素材是否接近奈奎斯特上限 | 采样率不足或滤波过早 | 提高录制采样率或改用正确滤波设置 |
| 中频出现沙声或金属味 | 新奈奎斯特频率附近的频谱 | 超上限能量折回可听频段 | 确认降采样前做了抗混叠，重新渲染 |
| 播放速度与音高变了 | 是否只改了采样率标签 | 改标签而非重采样 | 用正确重采样流程重新生成 |
| 频谱在 20 kHz 处突然截断 | 滤波器脚印 | 抗混叠滤波设置过陡 | 对照不同转换设置，选择保留更多可听细节的一版 |
| 低频也跟着变 | 是否误判 | 把变调或音色变化当成采样率问题 | 用同一素材做受控对照，只改采样率一项 |
| 以为合成演示能证明频谱变化 | 证据来源 | 演示不切换采样率 | 改用同一音频的已知设置渲染版本 |

排查顺序是：先确认实际采样率与奈奎斯特上限，再看频谱有没有折回，然后核对降采样是否先滤波后抽点，最后才讨论听感差别。标签层面的错误会让后面的判断全部失效。

## 练习与验收标准

练习一：给定 44.1、48、88.2 与 96 kHz，算出各自的奈奎斯特频率，并说明哪一个刚好覆盖多数人的听觉范围。验收标准是你能用 fs 除以二准确算出上限，而不是背采样率数字。

练习二：对一段高频丰富的素材做两次降采样，一次先滤波后抽点，一次颠倒顺序，匹配电平后比较。验收标准是你能指出哪一次出现折回能量，并说明顺序为什么不能反。

练习三：用钢片琴高音或踩镲做受控对照，判断采样率不足时最先出问题的频段。验收标准是你能说出高频泛音先消失或折回、低频基本不变，并说明合成演示为什么不能充当频谱证据。

完成这三步后，面对采样率不一致的素材，你应该先算上限、再查滤波、最后才判断听感。如果第一反应是提高采样率就能更好听，回到排查表从奈奎斯特上限那一栏重新开始。

## 相关条目

进一步对照：[[glossary:sample-rate]]、[[glossary:harmonics]]、[[glossary:pitch]]、[[instrument:samplers]]。
:::

::: en

```image
{"src":"assets/images/prod-sampling-rate-and-nyquist-en.svg","alt":"采样率与奈奎斯特的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Sample Rate and Nyquist: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you know that audio is described by a sample rate, can view a session's rate in your DAW, and can export the same audio at different rates. You do not need signal processing, but you must accept one premise: sample rate sets the ceiling of recordable frequency, not a scale of sound quality. By the end you should compute the Nyquist frequency as fs divided by two, explain why energy above the ceiling does not quietly vanish but folds into lower frequencies, why anti-aliasing must happen before sampling, and what separates 44.1, 48, 88.2 and 96 kHz in use. You should also design a checkable comparison on a high-frequency passage such as celesta or hi-hat, and know that the synthesizer example here is note material, not spectral evidence.

## Where it snags

A sampler stores only a limited number of points each second, yet the result sounds continuous. Why does some high-frequency content seem to become a different sound instead of disappearing?

The first question points to the sampling theorem: a finite set of points suffices because the sound has been limited to a representable bandwidth before sampling, and reconstruction interpolates by the same rule. The second points to the reverse case: if bandwidth is not limited, content above the ceiling does not disappear quietly, it reappears at another frequency. The same piece, sampled too slowly, is not merely missing top end, it gains midrange noise that was never played.

## The working principle

Sampling reads a continuous waveform at fixed intervals. With fs points per second, the highest representable frequency is fs/2, the Nyquist frequency. At 44.1 kHz the ceiling is about 22.05 kHz, covering most listeners. Content above the ceiling does not vanish; it folds back into the audible band as unrelated tones. An anti-aliasing filter before conversion removes that content, usually inside the converter chip. A 48 kHz rate leaves room for video work, while 96 kHz mainly gives processing and pitch shifting more headroom, not more hearing.

The folded frequency can be calculated: a component f above fs/2 is represented as fs minus f inside the audible band. The lower the rate, the faster the fold, and the more easily content beyond hearing lands where the ear is most sensitive. The anti-aliasing filter must remove that content before sampling, which puts it in the analogue front end, not something to add later in the digital domain. A digital filter can only block aliasing that has already folded during sampling; it cannot restore the original high frequency. That is why downsampling must filter first and drop points second, or the aliasing is baked into the data.

## Knobs and practice

Deliver music at 44.1 or 48 kHz. Record at 88.2 or 96 kHz when material will be shifted or stretched far, giving the algorithm room. When downsampling, filter first and drop points second; the order matters. Inspect the spectrum near 20 kHz for a sudden cliff, the filter's footprint.

Choose a rate by purpose, not by size of the number: music delivery works at 44.1 or 48 kHz, both covering the audible range; picture work standardises on 48 kHz to avoid another conversion later; material headed for heavy pitch shifting or time stretching is recorded at 88.2 or 96 kHz so the algorithm has room above hearing and keeps detail in the audible band after processing. Downsampling must remove energy above the new Nyquist frequency before points are dropped; reversing the order writes aliasing into the file. To inspect a conversion, look for a sudden cliff near 20 kHz, usually the filter's footprint, and listen for a metallic edge that was not there, the sound of folded energy.

## What the ear catches

Start with celesta or bell high notes and notice the fine layer of partials above them. Play the same passage at 22.05 kHz: the top turns dull and some bright sparks become midrange hiss. Hi-hats lose their edge first. Hear the bass, which barely changes, and do not mistake a transposition artifact for a rate problem.

```audiolab
{"type": "instrument", "gm": "Celesta", "synth": "struck", "phrase": ["C6", "E6", "G6", "C7"], "label": "High partials on celesta", "label_en": "High partials on celesta", "hint": "Switch to the real timbre and hear the fine partials above the high notes; then imagine the same phrase at 22.05 kHz, where those partials go first", "hint_en": "Switch to the real timbre and hear the fine partials above the high notes; then imagine the same phrase at 22.05 kHz, where those partials go first"}
```

Switch to the real timbre and hear the fine partials above the high notes, then compare with the 22.05 kHz ceiling, where those partials disappear or fold first. Keep the listening order fixed: high partials first, hi-hat edge second, bass last. Bass barely changes with rate, and mistaking a pitch or timbre change for a rate problem sends you to the wrong control. This synthesizer example supplies notes only; it switches no sample rate or filter and cannot serve as spectral evidence.

## Easy to get wrong

That a higher rate always sounds better; that ultrasonic content is useless; that downsampling just turns down the treble.

The first error treats rate as a quality label, when above 96 kHz the playback benefit is limited because microphones, rooms and monitors usually limit first; higher rates mainly leave margin for pitch shifting, time stretching and nonlinear processing. The second ignores that content beyond hearing, though inaudible directly, can fold into the audible band during sampling and processing, which is why anti-aliasing must remove it first. The third imagines downsampling as pulling down a treble fader, whereas the real work is filtering then dropping points; otherwise folded energy becomes new midrange content rather than simple darkness.

## Actionable steps

1. Confirm the session and target file rates in your DAW, write down each Nyquist frequency and judge whether the material's top end nears the ceiling.
2. Prepare a high-frequency-rich passage such as celesta highs or a hi-hat and keep the untreated original.
3. When downsampling, enable anti-aliasing before dropping points, never the reverse; optionally render an unfiltered comparison under controlled conditions.
4. Inspect the spectrum near the new Nyquist frequency for folded energy and near 20 kHz for a sudden cliff.
5. Match levels and listen blind to top-end air, hi-hat edge and any new midrange hiss, limiting conclusions to this material and these settings.
6. If the material will be shifted or stretched far, re-record at 88.2 or 96 kHz rather than raising a label after the fact.

## A concrete case

Case one: a 44.1 kHz piece going into a 48 kHz video project. Resample once and keep one rate throughout; do not edit the header number, which changes speed and pitch.

Case two: after downsampling the hi-hat loses its metallic edge and midrange hiss appears. Look at the spectrum near the new Nyquist frequency for folded energy and confirm that anti-aliasing really happened before point dropping; if not, re-render in the correct order.

Case three: the material is headed for heavy pitch shifting. Do not record at 44.1 kHz and improvise later; record at 88.2 or 96 kHz to leave room above hearing, then deliver at the target rate after processing.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Top end darkens, bright sparks vanish | Whether material nears the Nyquist ceiling | Rate too low or filter too early | Record higher or use correct filter settings |
| Midrange hiss or metallic edge | Spectrum near the new Nyquist | Above-ceiling energy folded back | Confirm anti-aliasing before downsampling and re-render |
| Speed or pitch changed | Whether only the label was changed | Relabelling instead of resampling | Regenerate with a proper resampling pass |
| Sudden cliff near 20 kHz | Filter footprint | Anti-aliasing set too steep | Compare settings and keep the one preserving audible detail |
| Bass seems to change too | Misattribution | A pitch or timbre change read as a rate problem | Use a controlled comparison changing only the rate |
| A synth demo is used as proof | Source of evidence | The demo switches no rate | Use known-setting renders of the same audio |

Check the actual rate and Nyquist ceiling first, then whether energy folded, then whether downsampling filtered before dropping points, and only then discuss audible differences. A label error invalidates every later judgement.

## Exercises and acceptance

Exercise one: compute the Nyquist frequency for 44.1, 48, 88.2 and 96 kHz and say which just covers the audible range. You pass when you calculate fs divided by two accurately rather than reciting rates.

Exercise two: downsample a high-frequency passage twice, once filtering before dropping points and once reversing the order, then compare at matched levels. You pass when you can identify which version folded energy and explain why the order cannot reverse.

Exercise three: use celesta highs or a hi-hat in a controlled comparison to find which band fails first at a low rate. You pass when you can say high partials vanish or fold first while bass barely changes, and why a synth demo is not spectral evidence.

With these done, material at mismatched rates should first prompt a ceiling calculation, then a filter check, and only then a listening judgement. If your first move is to raise the rate for better sound, return to the check table and start at the Nyquist row.

## Related entries

See also: [[glossary:sample-rate]], [[glossary:harmonics]], [[glossary:pitch]], [[instrument:samplers]].
:::

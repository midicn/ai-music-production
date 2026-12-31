---
id: bitcrusher
site: prod
cat: A7
title: 比特压碎
title_en: Bitcrushing
summary: 降位深与降采样率是两件事，一个给颗粒，一个给镜像。
summary_en: Lowering bit depth and sample rate are two different moves, one adds grain, the other aliases.
level: core
tags: [效果器, 低保真, 量化, 混叠]
tags_en: [effects, lo-fi, quantization, aliasing]
alias: [比特压碎, 位深压缩, 降采样, 比特粉碎, bitcrusher, bit crush]
links:
  - "[[glossary:bit-depth]]"
  - "[[glossary:harmonics]]"
  - "[[instrument:software-synth]]"
instances:
  - oga-000013 | 复古游戏旋律的音符参照，未执行降位深处理 | Retro-game melody notes without bit-depth reduction
  - oga-000014 | 短促鼓点素材，没有降采样处理前后的版本 | Short drum events without before-and-after rate reduction
  - oga-000015 | 低音音符的素材参照，不包含可切换的量化台阶 | Bass-note material without switchable quantisation steps
sources:
  - Curtis Roads, The Computer Music Tutorial, quantization sections.
  - Udo Zölzer, DAFX.
  - "https://en.wikipedia.org/wiki/Special:Search?search=Bitcrushing · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
Bitcrusher 常被一句「让声音变复古」概括，结果使用者拧一个旋钮就以为得到了 lo-fi。实际上它至少包含两种机制：降低幅度精度和降低更新速率，两者产生的声音完全不同，混在一起听就无法判断哪个参数在起作用。

## 读者前提与学习目标

读这一条前，应已知道位深决定幅度量化的精细程度，也明白采样率决定时间上的更新密度。不必推导混叠公式，但要能在频谱里认出折返分量。读完应能做到：分别试听降位深和降采样率的效果；解释假频率为什么不一定待在高频；在同一段音频上做单变量比较。相关术语可回查 [[glossary:bit-depth]] 与 [[glossary:harmonics]]，软件音色的背景可回查 [[instrument:software-synth]]。

## 为什么会用到它

Bitcrusher 常提供降低幅度精度、降低更新速率或采样保持等处理；不同插件可能只包含其中一部分。位深和速率改变的机制不同，应分开试听。

使用它的理由通常有三类：追求颗粒感，模拟早期数字设备的量化声；制造破损感，让声音像经过老式传输；或者作为音色设计的一部分，配合其他处理使用。三类理由都要求先知道自己在动哪个参数。插件界面上相邻的两个旋钮可能一个管幅度一个管时间，误把它们当同一个「失真量」来拧，得到的声音会不稳定且难以复现。

## 它怎么工作

降低位深会增大量化误差，低电平信号可能出现与信号相关的失真。降低有效更新率而不做足够带限，会让高频成分折返到较低频率，形成混叠；采样保持也会改变频谱。产生的假频率不只留在高频，具体位置由源频率和有效采样率决定。

位深下降让幅度台阶变粗，弱信号可能被量化成几级，出现与信号相关的颗粒和失真；降低更新率则相当于降低有效采样率，若没有相应带限，高于新奈奎斯特频率的成分会折返。采样保持把每个值保持一段时间，频谱会多出 staircase 相关的高频成分。假频率的位置由源频率和有效采样率共同决定，所以它不一定待在高频，也可能落在中频里和乐音打架。理解了这两条机制，就能明白为什么频谱图是区分它们的好工具。

```image
{"src":"assets/images/prod-bitcrusher.svg","alt":"比特压碎的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bitcrushing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 选一段已渲染的音频，复制一份，保证比较时其他处理完全一致。
2. 把混合量设为全湿，先只降低位深，记录低电平处的变化。
3. 恢复位深，再只降低更新速率，记录假频率出现的位置。
4. 打开频谱观察原有谐波、新增失真和折返分量各自的分布。
5. 按需要混入干声，并补偿输出电平，避免响度差影响判断。
6. 在鼓、贝斯和长音三种素材上各试一次，确认参数需随素材调整。

## 旋钮与耳朵

先把混合量设为全处理，只降低位深，记下电平较小时的变化；恢复位深后再降低更新速率，区分两种效果。随后按需要混入干声并补偿输出电平。鼓、贝斯和长音的反应不同，参数值应跟素材走，不能把某个比特数或百分比当通用效果。

位深降低在鼓上可能表现为瞬态变粗糙，在长音上表现为尾音出现颗粒；降采样率在高频丰富的素材上更容易听到折返。混合量不是越小越安全，而是要让效果处在能听清但不盖住主体的位置。输出电平补偿常被忽略，压碎后的信号峰值可能改变，不补偿就会把响度差误当音色差。把参数写成起点而不是标准答案，是这一节最实用的纪律。

## 具体案例

oga-000013 是复古游戏旋律的音符参照，未执行降位深处理。它的用途是作为对比材料：把同一旋律另行渲染后分别做位深处理，才能听出颗粒来自处理而不是素材本身，可按 ID 检索核对。

oga-000014 是短促鼓点素材，没有降采样处理前后的版本，因此不能拿它宣称某种降采样设置更好；适合的做法是把它作为测试信号，观察短瞬态下折返分量是否明显。oga-000015 是低音音符素材，不包含可切换的量化台阶，正好用来检验低电平处量化误差是否会变成与信号相关的失真。三条素材都真实存在，都没有预设处理版本，比较实验需要自己另做。

## 耳朵要抓的点

使用同一段已渲染音频逐项比较，保持其他处理不变。查看频谱能帮助区分原有谐波、新增失真与折返分量；“复古”属于审美选择，不由低位深或低采样率自动保证。

听的时候先 monaural 检查一遍，因为折返分量在左右声道可能不同，立体声会掩盖问题。再看频谱：原有谐波随音高移动，降位深产生的失真与信号电平相关，折返分量则出现在源频率与有效采样率的差频附近。下面这段方波乐句播放的是预设音色，没有位深或采样保持参数；要听差异，得把同一段音频送进 bitcrusher 分别改两个设置。

```audiolab
{"type":"instrument","gm":"Lead 1 (square)","synth":"reed","phrase":["C4","E4","G4","C5","G4","E4"],"label":"方波乐句参照","label_en":"Square-wave phrase reference","hint":"这里播放预设音色，没有位深或采样保持参数。需将同一音频送入 bitcrusher，分别改变位深和降采样设置。","hint_en":"This plays a preset without bit-depth or sample-hold controls. Send the same audio through a bitcrusher and change depth and rate reduction separately."}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 以为比特压碎等于全部 lo-fi | 是否把其他处理也算进来 | 拆开看，别把磁带饱和等混为一谈 |
| 位深与降采样率被当成同一件事 | 是否做了单变量比较 | 恢复一个再动另一个，分别听 |
| 加上去并不自动复古 | 审美目标是否明确 | 把复古当选择，配合其他处理设计 |
| 假频率出现在中频而非高频 | 源频率与有效采样率的关系 | 用频谱定位，调整速率或加带限 |
| 比较时响度不一致 | 输出电平是否补偿 | 匹配电平后重比 |
| 全湿设置下听不出素材差别 | 是否只用了一种素材 | 在鼓、贝斯、长音上分别试 |

## 容易弄错的

以为比特压碎等于全部 lo-fi；以为降位深与降采样率是一回事；以为加上去就会自动复古。把效应当成风格标签，会让人忽略它对不同素材的不同作用；把两种机制拧在一起，会让任何调整都难以复现。

## 练习与验收标准

做三个练习。第一，取一段钢琴长音，全湿条件下只降位深，从较高值逐步往下试，记下颗粒开始可闻的起点。第二，恢复位深后只降更新速率，用频谱标出折返分量出现的位置，说明它与源频率的关系。第三，在鼓、贝斯、长音三种素材上各做一次同样的比较，写出哪种素材对哪种参数更敏感。

验收标准是：能用两句话分别描述降位深与降采样率的机制；能在频谱里指出折返分量而不把它当原有谐波；能解释为什么某个比特数不能当作通用起点。做到这三点，bitcrusher 就从制造复古的魔法旋钮变成了可分离、可比较的处理。
:::

::: en
A bitcrusher is often summed up as making sound retro, so users turn one knob and expect lo-fi to appear. In truth it contains at least two mechanisms — reduced amplitude precision and reduced update rate — and they sound completely different. Hear them together and you cannot tell which parameter is doing what.

```image
{"src":"assets/images/prod-bitcrusher-en.svg","alt":"比特压碎的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bitcrushing: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that depth sets the precision of amplitude quantisation and sample rate sets the density of time updates. You need not derive the aliasing formula, but you should recognise folded components in a spectrum. By the end you should be able to: audition depth reduction and rate reduction separately; explain why false frequencies need not stay in the highs; and compare one variable at a time on the same audio. Revisit [[glossary:bit-depth]] and [[glossary:harmonics]] for terminology, and [[instrument:software-synth]] for synth background.

## Why reach for it

A bitcrusher may reduce amplitude precision, reduce update rate or use sample-and-hold; plug-ins need not include every operation. Depth and rate changes have different mechanisms and should be auditioned separately.

There are usually three reasons to use one: to add grain like early digital quantisation, to make a sound seem damaged as if through old transmission, or as part of a sound-design chain alongside other processing. All three require knowing which parameter you are moving. Two adjacent knobs may control amplitude and time respectively; treating them as one amount of distortion yields unstable, hard-to-reproduce sound.

## How it works

Reduced depth increases quantisation error and may create signal-correlated distortion at low levels. Reducing effective update rate without adequate band limiting folds higher components into lower frequencies, producing aliases; sample-and-hold also changes the spectrum. These components are not confined to high frequencies: their positions depend on source frequency and effective sample rate.

Lower depth coarsens amplitude steps, so weak signals quantise into a few levels with grainy, signal-correlated distortion. Lowering the update rate is effectively lowering the sample rate; without band limiting, content above the new Nyquist folds back. Sample-and-hold keeps each value for a span, adding staircase-related high-frequency content. Because false frequencies depend on both source frequency and effective rate, they need not stay high — they can land in the midrange and fight the music. This is why a spectrum is a good tool for telling the mechanisms apart.

## Actionable steps

1. Render a passage, keep a copy, and hold all other processing fixed during comparison.
2. Set the mix fully wet and reduce depth alone, noting changes at low levels.
3. Restore depth, then reduce update rate alone, noting where false frequencies appear.
4. Use a spectrum to separate original harmonics, added distortion and folded components.
5. Blend dry signal as needed and compensate output level so loudness does not bias the judgement.
6. Repeat on drums, bass and sustained sounds, since parameters must follow the material.

## Knobs and ears

Set the mix fully wet and reduce depth alone, noting low-level changes. Restore depth before reducing update rate to separate the effects. Then blend dry signal as needed and compensate output level. Drums, bass and sustained sounds respond differently, so no bit count or mix percentage is a universal setting.

Depth reduction may make drum transients ragged and add grain to a sustained tail; rate reduction produces audible folds most readily on high-frequency-rich material. A small wet mix is not automatically safer — the effect should be audible without covering the main part. Output compensation is often skipped; a crushed signal's peak may change, and uncorrected loudness is easily mistaken for tone. Writing parameters down as starting points rather than standard answers is the most useful discipline here.

## Concrete cases

oga-000013 is retro-game melody notes without bit-depth reduction. Its use is as comparison material: render the same melody separately and apply depth reduction to hear whether the grain comes from the processing rather than the source. It can be checked by ID.

oga-000014 is short drum events with no before-and-after rate reduction, so it cannot support a claim about a particular rate setting; use it as a test signal to see whether folds are obvious under a short transient. oga-000015 is bass-note material without switchable quantisation steps, useful for checking whether low-level quantisation error turns into signal-correlated distortion. All three are real entries with no pre-made processed versions, so the comparison must be built yourself.

## What the ear should catch

Compare one rendered audio passage one control at a time, keeping other processing fixed. A spectrum helps distinguish original harmonics, added distortion and aliases. A retro character is an aesthetic choice, not an automatic consequence of low depth or rate.

Check in mono first, since folded components may differ between channels and stereo can hide the problem. Then read the spectrum: original harmonics move with pitch, depth-related distortion tracks signal level, and folded components sit near the difference between source frequency and effective rate. The square-wave phrase below is a preset with no depth or sample-hold controls; to hear differences, send the same audio through a bitcrusher and change the two settings one at a time.

```audiolab
{"type":"instrument","gm":"Lead 1 (square)","synth":"reed","phrase":["C4","E4","G4","C5","G4","E4"],"label":"Square-wave phrase reference","label_en":"Square-wave phrase reference","hint":"This plays a preset without bit-depth or sample-hold controls. Send the same audio through a bitcrusher and change depth and rate reduction separately.","hint_en":"This plays a preset without bit-depth or sample-hold controls. Send the same audio through a bitcrusher and change depth and rate reduction separately."}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Bitcrushing treated as all of lo-fi | Whether other processing is counted in | Separate them; do not merge tape saturation and the like |
| Depth and rate treated as the same | Whether a one-variable comparison was made | Restore one, move the other, listen separately |
| Adding it does not sound retro | Whether the aesthetic goal is defined | Treat retro as a choice, design with other processing |
| False frequencies in the mids, not the highs | Relation of source frequency to effective rate | Locate on the spectrum, adjust rate or add band limiting |
| Loudness differs between comparisons | Whether output level was compensated | Match levels and compare again |
| No material difference heard fully wet | Whether only one source was used | Try drums, bass and sustained sounds separately |

## Easy to get wrong

That bitcrushing accounts for all lo-fi; that lowering bit depth and lowering sample rate are the same; that adding it automatically sounds retro. Treating the effect as a style label hides its different actions on different material; turning both mechanisms together makes any adjustment hard to reproduce.

## Exercises and acceptance criteria

Run three exercises. First, take a sustained piano note, go fully wet and reduce depth alone from a high value downward, noting the starting point where grain becomes audible. Second, restore depth and reduce update rate alone, mark folded components on a spectrum and explain their relation to the source frequency. Third, repeat the comparison on drums, bass and sustained sounds, and note which material is more sensitive to which parameter.

The acceptance criteria are these: you can describe depth reduction and rate reduction in one sentence each; you can point to folded components on a spectrum without mistaking them for original harmonics; and you can explain why a given bit count is not a universal starting point. Reach that point and the bitcrusher stops being a magic retro knob and becomes a separable, comparable process.
:::

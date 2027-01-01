---
id: limiter-types
site: prod
cat: A8
title: 限制器类型
title_en: Limiter Types
summary: 峰值限制、削波与多段限制解决的不是同一个问题。
summary_en: Peak limiting, clipping and multiband limiting solve different problems, and swapping them shows up first in the attack.
level: standard
tags: [母带, 限制器, 削波, 响度]
tags_en: [mastering, limiter, clipping, loudness]
alias: [限制器类型, 砖墙限制, 削波器, 多段限制, limiter types, clipper]
links:
  - "[[glossary:limiter]]"
  - "[[glossary:true-peak-limiter]]"
  - "[[glossary:clipping]]"
  - "[[glossary:lufs]]"
instances:
  - groove-000004 | 可渲染鼓组，再等响度比较限制与削波对音头、尾音的影响 | Render drums and compare limiting and clipping on attack and decay at matched loudness
  - mutopia-000497 | 可渲染动态起伏段，对比不同峰值处理，固定输入与输出响度 | Render dynamic sections and compare peak processing with fixed input and matched output loudness
  - oga-000011 | 密集底鼓可作失真测试素材，限制与削波差异需实际处理后判断 | Dense kicks offer distortion-test material; judge limiting/clipping differences only after processing
sources:
  - Giannoulis, Massberg and Reiss, Digital Dynamic Range Compressor Design, JAES 2012.
  - ITU-R BS.1770-4, Algorithms to Measure Audio Programme Loudness and True-peak Level.
  - FabFilter, Pro-L 2 user manual, limiting styles and oversampling.
updated: 2026-12-18
order: 460
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能把一条混音导入 DAW，找到限制器、削波器与多段处理器，也能做等响度旁通对照。不需要先精通每种算法，但至少要能区分采样点峰值与样点间真峰值，并知道增益衰减表读的不是响度。读完你应该能回答四个问题：四种常见峰值处理各自改写的是什么；为什么相同输出峰值不保证相同听感；交付规范怎样决定 ceiling；多级处理里第二级到底在做什么。更重要的是，你要能用同一输入做出可重复的渲染对照，按音头、失真和动态取舍，而不是按处理器名字选择。

## 四种常见类型

峰值限制与削波都可控制上限，但改写波形和增益包络的方式不同。相同输出峰值并不保证相同响度、音头或失真。用同一输入制作对照，再按目标动态与可接受失真选择，不只看处理器名称。

| 方法 | 主要动作 | 检查重点 |
|---|---|---|
| 峰值限制 | 按检测峰值控制增益 | 起音、恢复、输出峰值 |
| 削波 | 由非线性幅度曲线改写峰值 | 新谐波、互调、混叠 |
| 多段限制 | 分频后分别控峰 | 跨频带平衡、求和与相位 |
| 真峰值限制 | 估算样点间峰值并据此控增益 | 检测精度、输出余量、后续编码结果 |

这四类的差别不只是名字：峰值限制主要动增益包络，削波直接改写波形形状，多段限制把问题拆到频段里再分别处理，真峰值限制改的是检测对象。把它们当成可互换的响度旋钮，是选择错误最常见的来源。

## 选择看交付

先按交付规范确定峰值上限，再根据素材选择限制、削波或其他处理。真峰值限制并不保证所有后续编码器都绝不产生过冲，仍应检查最终编码解码结果。目标响度、保留动态和可接受失真需要共同取舍，不由“原声用某类、电子用另一类”单独决定。

以 16 位、有损编码发行为例，可先留约 1 dBTP 余量再看编码后的实测值；若交付方给出别的峰值规范，以规范为准。这个余量是工作起点，不是永久承诺。素材方面，密集底鼓适合测失真，织体安静的段落适合测动态保留，两者要分别试，不能只靠一类素材下结论。

## 参数与听感

每次只改一项设置，并在相同响度下比较。前瞻和释放怎样改变瞬态取决于算法，不是越长或越短就必然有某种音色。过采样可能减少部分非线性混叠，但检测精度、处理延迟和资源成本应分别查看说明与输出测量。

```audiolab
{"type":"instrument","drum":"38","synth":"perc","phrase":["36","38","42","38","36","38","49","46"],"label":"限制与削波测试的鼓点","label_en":"Drum hits for limiting/clipping tests","hint":"在 DAW 给同一录音分别加限制器与削波器，匹配输出响度，比较音头、低频失真及增益衰减。","hint_en":"Apply a limiter and clipper separately to one recording in a DAW. Match output loudness and compare attack, bass distortion and gain reduction."}
```

这个音源只提供固定鼓点的合成参照，不会替你加限制器或削波器，也不会匹配响度。真正的对照必须把同一段录音分别处理、匹配输出后比较，判断依据是音头与失真，而不是插件面板上的数字。

## 边界与失败模式

限制器不能自动修复编曲或混音失衡。多级处理是否有用，要比较每一级的目标和残留失真；不要因为第二级动作就断定它只在替第一级补错。保存未限制的高精度版本，最终检查峰值、响度和头尾。

另一种边界是动态本身：限制器只管上限，不管段落关系。如果副歌不再比主歌突出，问题在混音或段落自动化，换一种限制器不会把它找回来。

```image
{"src":"assets/images/prod-limiter-types.svg","alt":"限制器类型的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Limiter Types: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定同一段输入，保存副本，先旁通所有峰值处理，记录峰值与响度。
2. 按交付规范确定 ceiling，以 16 位有损发行为例先留约 1 dBTP 余量。
3. 分别用峰值限制与削波处理这同一段，保持输入与输出响度一致。
4. 比较音头、尾音与低频失真，写下哪种处理更接近素材需要的动态。
5. 若使用多段限制，检查跨频带平衡、求和结果与相位变化，而不只是看总峰值。
6. 若使用真峰值限制，导出并解码一次，确认编码后真峰值仍在规范内。
7. 多级串联时逐级记录目标与残留失真，保存未限制的高精度版本，最终检查峰值、响度和头尾。

## 具体案例

设想一段密集底鼓要在限制与削波之间选。可核查的做法是：固定这段录音，分别加限制器与削波器，匹配输出响度后比较音头、低频失真与增益衰减。能做判断的是这些可听结果，不是“电子乐就该削波”这类规则。

第二个场景是一段动态起伏明显的段落，限制后强弱差被压小。做法是先渲染一版只做轻度限制，另一版用削波处理峰值，再在相同响度下比较段落关系是否保留。若削波版保留更多起伏，就用它，但仍要检查新增谐波是否可接受。

第三个场景是编码后真峰值超限。做法是保留未限制版本，降低 ceiling 或减少限制量后重导，再解码测量；不要只在输出端把整体电平拉低，那会改变响度而不解决样点间峰值问题。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 音头变硬或变软 | 处理类型与释放 | 算法改写瞬态的方式不同 | 同素材分别渲染，匹配响度后比较 |
| 低频出现互调失真 | 削波剂量 | 非线性曲线产生新谐波 | 减少削波量或改用峰值限制 |
| 高频有疑似混叠 | 过采样设置 | 非线性未充分过采样 | 查说明并测输出，不默认越高越好 |
| 频带之间失衡 | 多段分频 | 分频后求和或相位变化 | 检查跨频带平衡与求和结果 |
| 编码后真峰值超限 | 检测对象 | 只看采样点峰值 | 用真峰值检测并留余量，解码复测 |
| 第二级动作很大 | 串联目标 | 第一级留下未处理峰值或释放问题 | 逐级比较目标与残留失真 |
| 响度达标但段落关系消失 | 动态取舍 | 把上限控制当成动态处理 | 回到混音或段落自动化 |

排查顺序建议固定为：交付规范、响度匹配、处理类型、参数、级联、编码结果。先排除响度错觉，再讨论算法。

## 练习与验收标准

练习一：用同一段鼓录音分别做限制与削波两版，匹配响度后盲听。验收标准是你能否说出音头与低频失真各来自哪种处理，并指出判断依据来自这次对照。

练习二：用一段动态起伏段落比较轻度限制与削波的段落关系，并记录两者的响度。验收标准是你能否在响度一致的前提下说明哪一版保留了更多起伏。

练习三：导出一份有损编码再解码，测编码后真峰值。验收标准是真峰值在交付规范内，且你能说明余量来自 ceiling 而不是整体拉低输出。

完成这三步后，你应该能按交付规范与素材表现选择峰值处理，而不是按类型名称。做不到时，回到排查表按顺序重来。

## 相关条目

进一步对照：[[glossary:limiter]]、[[glossary:true-peak-limiter]]、[[glossary:clipping]]、[[glossary:lufs]]。
:::

::: en

```image
{"src":"assets/images/prod-limiter-types-en.svg","alt":"限制器类型的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Limiter Types: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can bring a mix into a DAW, find a limiter, a clipper and a multiband processor, and make a level-matched bypass comparison. You do not need to master every algorithm first, but you should tell sample peak from inter-sample true peak and know that a gain-reduction meter does not read loudness. By the end you should answer four questions: what each of the four common peak processors actually rewrites; why equal output peak does not guarantee equal sound; how the delivery specification decides the ceiling; and what the second stage in a chain is really doing. More importantly, you should be able to make repeatable renders from one input and choose by attack, distortion and dynamics rather than by processor name.

## Four common types

Peak limiting and clipping can both control a ceiling but alter waveforms and gain envelopes differently. Equal output peak does not guarantee equal loudness, attack or distortion. Compare the same input and choose for intended dynamics and acceptable artifacts rather than the processor name alone.

| Method | Main action | Check |
|---|---|---|
| Peak limiting | Gain control from detected peaks | Attacks, recovery and output peak |
| Clipping | Nonlinear amplitude mapping | Added harmonics, intermodulation and aliases |
| Multiband limiting | Peak control after splitting bands | Balance, summation and phase |
| True-peak limiting | Gain control using estimated inter-sample peaks | Estimation, headroom and later encoded output |

These four differ in more than name. Peak limiting mainly moves a gain envelope, clipping rewrites the wave shape, multiband limiting splits the problem into bands, and true-peak limiting changes what is detected. Treating them as interchangeable loudness knobs is the most common source of a wrong choice.

## The choice follows delivery

Choose the peak limit from the delivery specification, then select limiting, clipping or another process for the source. True-peak limiting does not guarantee zero overshoot from every later codec; inspect the final encoded/decoded result. Loudness, retained dynamics and acceptable distortion must be considered together rather than by an acoustic/electronic genre rule.

For a 16-bit, lossy-encoded release, roughly 1 dBTP of margin is a working starting point before checking the measured encoded value; if the distributor gives a different peak specification, follow it. That margin is a starting point, not a permanent promise. For material, use dense kicks to test distortion and a quiet, dynamic passage to test dynamics retention. Test both rather than concluding from one kind of source.

## Reading the controls by ear

Change one setting at a time and compare at equal loudness. Look-ahead and release behaviour depend on the algorithm rather than one inevitable long/short result. Oversampling may reduce some nonlinear aliases, but inspect detection precision, latency and resource cost separately.

```audiolab
{"type":"instrument","drum":"38","synth":"perc","phrase":["36","38","42","38","36","38","49","46"],"label":"Drum hits for limiting/clipping tests","label_en":"Drum hits for limiting/clipping tests","hint":"Apply a limiter and clipper separately to one recording in a DAW. Match output loudness and compare attack, bass distortion and gain reduction.","hint_en":"Apply a limiter and clipper separately to one recording in a DAW. Match output loudness and compare attack, bass distortion and gain reduction."}
```

This source only plays a fixed synthetic drum figure. It will not add a limiter or clipper for you and will not match loudness. A real comparison requires processing the same recording two ways, matching output and judging by attack and distortion rather than by numbers on a plug-in panel.

## Limits and failure modes

A limiter does not automatically repair arrangement or mix imbalance. Judge multistage processing by each stage's purpose and residual distortion, not by assuming the second only fixes the first. Preserve an unlimited high-precision version and check final peaks, loudness and boundaries.

There is another boundary: a limiter controls a ceiling, not section relationships. If the chorus no longer stands out from the verse, that belongs to the mix or section automation; changing the limiter type will not bring it back.

## Actionable steps

1. Pin one passage of input, keep a copy, bypass all peak processing and record peak and loudness.
2. Fix the ceiling from the delivery specification. For a 16-bit lossy release, roughly 1 dBTP of margin is a starting point.
3. Process that same passage once with peak limiting and once with clipping, keeping input and output loudness identical.
4. Compare attack, tail and low-end distortion, and write down which treatment better fits the material's dynamics.
5. With multiband limiting, check cross-band balance, summation and phase rather than only the overall peak.
6. With true-peak limiting, export and decode once to confirm encoded true peak stays inside the specification.
7. With stages in series, record each stage's purpose and residual distortion, keep an unlimited high-precision version, and check final peaks, loudness and boundaries.

## A concrete case

Take a passage of dense kicks and choose between limiting and clipping. A checkable approach: hold the recording fixed, apply a limiter and a clipper separately, match output loudness and compare attack, low-end distortion and gain reduction. The basis for the choice is those audible results, not a rule that electronic music should be clipped.

A second case is a dynamic passage whose strong and weak sections get closer after limiting. Render one version with light limiting and another with clipping on the peaks, then compare section relationships at equal loudness. If the clipped version keeps more movement, use it, provided the added harmonics are acceptable.

A third case is an encoded true peak over the limit. Keep the unlimited version, lower the ceiling or limit less, re-export and measure after decoding. Do not simply pull the whole output down: that changes loudness without solving the inter-sample peak.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Attack hardens or softens | Processor type and release | Algorithms rewrite transients differently | Render the same material both ways and compare at matched loudness |
| Low-end intermodulation | Clipping amount | Nonlinear curve adds harmonics | Reduce clipping or use peak limiting |
| Suspected aliases in highs | Oversampling setting | Nonlinearity not sufficiently oversampled | Check documentation and measure the output |
| Bands out of balance | Multiband crossover | Summation or phase change after splitting | Check cross-band balance and summation |
| Encoded true peak exceeds limit | Detection target | Only sample peaks were checked | Use true-peak detection, leave margin and re-measure after decoding |
| Second stage works hard | Series purpose | First stage left peaks or a release issue | Compare each stage's purpose and residual distortion |
| Loudness passes but dynamics vanish | Dynamic trade-off | Ceiling control used as dynamic processing | Return to the mix or section automation |

Keep the checking order fixed: delivery spec, loudness match, processor type, settings, cascade, encoded result. Rule out loudness illusion before discussing algorithms.

## Exercises and acceptance

Exercise one: render one drum recording with limiting and with clipping, match loudness and listen blind. You pass when you can say which treatment caused the attack and low-end distortion changes and name that comparison as the basis.

Exercise two: compare light limiting with clipping on a dynamic passage and record the loudness of each. You pass when you can say which kept more movement at equal loudness.

Exercise three: export a lossy encode, decode it and measure the true peak. You pass when the encoded true peak is inside the delivery specification and you can explain that the margin came from the ceiling rather than from pulling the output down.

After these three, you should choose a peak processor from the delivery spec and the material rather than from the type name. If you cannot, go back to the check table in order.

## Related entries

See also: [[glossary:limiter]], [[glossary:true-peak-limiter]], [[glossary:clipping]], [[glossary:lufs]].
:::

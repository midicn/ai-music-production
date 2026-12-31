---
id: eq-phase
site: prod
cat: A7
title: 均衡与相位
title_en: EQ and Phase
summary: 提升一段的同时，相位也在中心附近转动。
summary_en: A boost moves more than level, since minimum-phase EQ rotates phase around the bell and changes how attacks line up.
level: core
tags: [效果器, 均衡, 相位, 瞬态]
tags_en: [effects, eq, phase, transients]
alias: [均衡相位, 相位旋转, 最小相位, 线性相位, eq phase, linear phase]
links:
  - "[[glossary:eq]]"
  - "[[glossary:phase]]"
  - "[[glossary:phase-check]]"
instances:
  - atepp-003869 | 钢琴音符参照，不是双话筒录音及其合并结果 | Piano-note reference rather than two microphone recordings and their sum
  - musicnet-000067 | 四重奏声部的MIDI参照，不包含窄带EQ前后录音 | Quartet MIDI parts without before-and-after narrow-band EQ recordings
  - groove-000010 | 鼓组音符素材，不证明EQ改变了频段的到达时间 | Drum notes that do not establish EQ-induced changes in arrival time
sources:
  - "https://www.fabfilter.com/help/pro-q/using/processingmode"
  - FabFilter, Pro-Q 4 user manual, minimum-phase and linear-phase modes.
  - Robert Bristow-Johnson, Cookbook Formulae for Audio EQ Biquad Filter Coefficients.
  - Zölzer, DAFX.
updated: 2026-12-18
order: 440
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你知道 EQ 的幅度曲线长什么样，也能在 DAW 里切换处理器的相位模式、看到它报告的处理延迟。不需要先学复变函数，但要知道相位描述的是同一频率成分在时间上的相对位置，而不是音量。读完你应该能说明最小相位 EQ 为什么必然连带改变相位；能区分线性相位承诺的是频率之间相近的群延迟，而不是全频相位不变；也能在一条多话筒录音上设计旁通、最小相位与线性相位的对照，并正确处理报告的处理延迟。

EQ既改变幅度响应，也可能改变相位响应。影响是否可闻、是否影响多轨求和，取决于滤波器设计、修正幅度、源信号和并行路径，不能由一次低频提升直接推断音头错位。

## 最小相位为什么必然动相位

常见最小相位EQ的幅度与相位变化相关；线性相位滤波器则让相关频率成分经历近似相同的群延迟，需要相应处理延迟，并可能带来前振铃。线性相位不是全频相位不变，动态EQ也不只有一种相位设计。

换句话说，幅度曲线和相位曲线在最小相位系统里是一枚硬币的两面：只要幅度在某处被抬起或切掉，相位就会在那一带跟着转。这不是产品缺陷，而是这类滤波器能做到的代价最小的方式——延迟低、计算量可控。线性相位换了一种取舍：让相关频段走几乎相同的延迟，于是频率之间的相对时间关系得到保留，代价是整条链路多出固定延迟，并可能在瞬态之前出现轻微的振铃。

## 三种做法对照

同一处修正可以用不同方式完成，代价各不相同。

| 模式 | 应观察什么 | 取舍 |
|---|---|---|
| 最小相位 | 频率相关相位与多轨求和 | 通常较低延迟，幅相同时变化 |
| 线性相位 | 固定处理延迟、振铃与瞬态 | 可保留频率间相对时间关系，但需检查前振铃 |
| 动态EQ | 检测条件、随时间变化的滤波和所选相位模式 | 不同产品实现不同 |

这张表的作用不是选出永远正确的模式，而是提醒你每次选择都在买一样东西、付另一样东西的代价。最小相位省延迟，代价是相位随频率转动；线性相位保留相对时间，代价是延迟和可能的前振铃；动态EQ增加检测维度，具体相位行为要看产品实现，不能凭模式名字推断。

## 在什么素材上听得出来

用同一测试信号或真实多话筒录音，分别比较EQ旁通、最小相位与线性相位设置，并补偿报告的处理延迟。独听、合听与单声道检查各有用途；频谱变化不能只靠更早或更软的形容词诊断。

这里的补偿是硬要求：如果线性相位模式报告了处理延迟，而你没有在时间轴上对齐两条素材，那么听到的任何音头差别都可能来自错位本身，而不是相位设计。独听用来确认单条轨道的音色，合听用来确认求和后的变化，单声道检查用来暴露只在相加时出现的抵消。三种听法回答不同问题，缺一个都可能得出相反结论。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C2","G2","C3","E3"],"label":"多音高和弦参照","label_en":"Multi-pitch chord reference","hint":"这段合成声音没有双话筒录音和可切换EQ。相位影响须用实际滤波器、测量信号或受控多轨音频检查。","hint_en":"This synthesis has neither a two-microphone recording nor switchable EQ. Examine phase using actual filters, test signals or controlled multitrack audio."}
```

这段音源是合成和弦，没有双话筒录音也没有可切换EQ，不能拿它演示相位模式的差别。要核查相位影响，只能在实际滤波器、测试信号或受控多轨音频上做。

## 哪里会坏

线性相位是否产生明显前振铃，与滤波形状、低频分辨率和素材有关；不是每次使用都会听见。多轨上加入EQ后应重新检查组合音色，但不必认为所有最小相位处理都会破坏对齐。处理器的作用需与演奏、电平和路由问题分别确认。

最常见的错误是把音头变软直接归咎于相位：先确认是否补偿了处理延迟，再确认独听时是否也能听出同样变化。如果只有合听才明显，问题更可能在求和而不是单条音色；如果独听就明显，幅度曲线的改变本身就足以解释，不必引入相位假设。

## 容易弄错的

以为线性相位等于全频相位不变；以为最小相位一定会破坏多轨对齐；以为动态EQ只有一种相位设计；把更早就当成可测量的相位结论。

这些误解的共同来源是拿形容词代替对照。更早、更软、更紧都是听感描述，不是测量结果；能核查的是对齐后的同一段素材在旁通与处理之间究竟差了多少，以及这个差别在独听、合听、单声道三种条件下是否一致。

```image
{"src":"assets/images/prod-eq-phase.svg","alt":"均衡与相位的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for EQ and Phase: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 选一条真实多话筒录音或一份测试信号，不要用合成和弦代替。保留原始素材作为旁通参照。
2. 在处理器里关闭所有EQ，先确认素材本身的对齐情况；如果原本就有问题，先记下来，不要算到后面处理的账上。
3. 做一处窄幅修正作为示例，例如在一个频点做几个 dB 的提升。先用最小相位模式，导出或渲染一份。
4. 切换到线性相位模式，做同样的修正。读取处理器报告的处理延迟，在时间轴上把这一份与旁通版对齐，再导出。
5. 按独听、合听、单声道三种方式分别比较旁通、最小相位与线性相位。每轮只换一个条件，并记下可核查的现象，例如音头是否还能对上、尾音是否变长。
6. 如果使用了动态EQ，单独记录检测条件和所选相位模式；不同产品实现不同，不能把某一款的行为当成通则。

## 具体案例

场景一：鼓组用近距离话筒与房间话筒同时录制，你在近距轨上做了一处窄幅低频提升，合听时觉得军鼓音头往后退了。可核查的顺序是：先把线性相位的处理延迟对齐；再把近距轨单独听，确认音头本身是否已经变软；最后只把两条轨相位反转其中一条再相加，看求和是否改变。只有对齐之后仍存在、且只在合听时出现的差别，才可能与相位有关。

场景二：一段四重奏的 MIDI 分轨被引到不同总线，其中一路加了EQ。因为 MIDI 本身没有录音相位，不能直接拿来证明EQ改变了到达时间；可核查的做法是把各轨渲染成音频后再做上述对照，或者干脆用测试信号验证处理器的相位行为。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 音头好像变晚 | 处理延迟是否补偿 | 线性相位报告的延迟未对齐 | 对齐后重听，再判断相位影响 |
| 合听变薄，独听正常 | 求和与路由 | 多轨相加时的抵消，不是单轨音色 | 做单声道检查，逐轨反转确认 |
| 出现轻微前振铃 | 滤波形状与低频分辨率 | 陡峭的线性相位修正 | 放缓修正或换模式对照，确认是否可闻 |
| 动态EQ结果不一致 | 检测条件与相位模式 | 不同产品实现不同 | 记录设置并在同一产品内对照 |
| 换处理器后结论变了 | 源信号与并行路径 | 对比条件没有固定 | 回到同一测试信号重做全部对照 |

排查顺序建议为：先补偿延迟，再确认独听，然后检查合听与单声道，最后才讨论滤波器设计。跳过前两步，任何相位结论都不可靠。

## 练习与验收标准

练习一：在同一段多话筒录音上做出旁通、最小相位和线性相位三份素材，对齐处理延迟后盲听。验收标准是你能指出哪一份是线性相位，并说明依据来自哪一次对照，而不是来自更早或更软的形容。

练习二：只改一处窄带修正，比较独听与合听的结果。验收标准是你能说清哪个现象只在合听时出现，从而把它归到求和而不是单轨音色。

练习三：在一处陡峭的线性相位修正上检查前振铃是否可闻，再用更缓的修正重做。验收标准是你能说明前振铃是否出现与滤波形状、低频分辨率和素材有关，而不是一概而论。

完成这三步后，面对新的多轨素材你应该先问对齐了没有、独听是否也成立，再讨论相位模式。如果第一反应仍是某一次低频提升让音头错位，回到排查表从处理延迟重新走一遍。

## 相关条目

进一步对照：[[glossary:eq]]、[[glossary:phase]]、[[glossary:phase-check]]。
:::

::: en

```image
{"src":"assets/images/prod-eq-phase-en.svg","alt":"均衡与相位的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for EQ and Phase: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can read an EQ magnitude curve and switch a processor's phase mode while seeing the latency it reports. You do not need complex numbers, but you should know that phase describes where a frequency component sits in time relative to others, not how loud it is. By the end you should explain why a minimum-phase EQ must also move phase; distinguish what linear phase promises — similar group delay across the relevant frequencies, not unchanged phase everywhere; and design a bypass / minimum-phase / linear-phase comparison on a multitrack recording with the reported latency compensated.

EQ changes magnitude and may change phase response. Audibility and multitrack summing depend on filter design, correction, source and parallel paths; a bass boost alone does not establish a shifted attack.

## Why minimum phase must move phase

Magnitude and phase are linked in a typical minimum-phase EQ. A linear-phase filter gives relevant components approximately equal group delay, requiring processing latency and potentially introducing pre-ringing. Linear phase does not mean unchanged phase everywhere, and dynamic EQ does not have one universal phase design.

In a minimum-phase system the magnitude curve and the phase curve are two sides of one coin: lift or cut the level around a frequency and phase rotates there too. That is not a defect; it is the cheapest trade the filter can make, with low latency and manageable processing. Linear phase buys something different. Related frequencies travel with nearly the same delay, so their relative timing survives, at the price of a fixed latency for the whole chain and possibly a faint ring before a transient.

## Three ways to make the same move

The same correction can be done several ways, each with its own price.

| Mode | Inspect | Trade-off |
|---|---|---|
| Minimum phase | Frequency-dependent phase and multitrack sum | Usually low latency with linked magnitude/phase changes |
| Linear phase | Processing latency, ringing and transients | Can preserve relative timing between frequency components; inspect pre-ringing |
| Dynamic EQ | Detection, time-varying filtering and selected phase mode | Implementation differs between products |

The table is not a ranking. Each choice buys one thing and pays for another. Minimum phase saves latency and pays with frequency-dependent phase rotation. Linear phase preserves relative timing and pays with latency and possible pre-ringing. Dynamic EQ adds a detection dimension, and its phase behaviour has to be checked per product rather than inferred from the mode name.

## Where the ear can tell

Use one test signal or real multi-microphone recording to compare bypass, minimum-phase and linear-phase settings, compensating reported processing latency. Solo, summed and mono checks serve different purposes; descriptions such as earlier or softer are not measurements of phase response.

The compensation is non-negotiable. If a linear-phase mode reports latency and you have not aligned the two versions on the timeline, any attack difference you hear may come from the misalignment rather than from the phase design. Solo listening checks a single track's tone. Summed listening checks what changes when tracks combine. Mono checking exposes cancellation that only appears in summing. Each answers a different question, and dropping one can reverse your conclusion.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C2","G2","C3","E3"],"label":"Multi-pitch chord reference","label_en":"Multi-pitch chord reference","hint":"This synthesis has neither a two-microphone recording nor switchable EQ. Examine phase using actual filters, test signals or controlled multitrack audio.","hint_en":"This synthesis has neither a two-microphone recording nor switchable EQ. Examine phase using actual filters, test signals or controlled multitrack audio."}
```

This source is a synthetic chord. It has no two-microphone recording and no switchable EQ, so it cannot demonstrate a phase-mode difference. To verify phase effects, use actual filters, test signals or controlled multitrack audio.

## Where it breaks

Audible linear-phase pre-ringing depends on filter shape, low-frequency resolution and material; it does not occur perceptibly in every use. Recheck combined sound after EQ on multitracks without assuming all minimum-phase processing ruins alignment. Distinguish processor effects from performance, level and routing problems.

The most common error is blaming phase for a softened attack. First check whether latency was compensated; then check whether the same change is audible in solo. If it only shows up in the sum, the cause is more likely in summing than in one track's tone. If solo shows it too, the magnitude change alone explains it and there is no need for a phase hypothesis.

## Easy to get wrong

That linear phase means unchanged phase everywhere; that minimum phase always ruins multitrack alignment; that dynamic EQ has one phase design; that earlier is a measurable phase conclusion.

These mistakes share one source: adjectives in place of comparisons. Earlier, softer and tighter are impressions, not measurements. What can be checked is how much a passage actually differs between bypass and processed versions once aligned, and whether that difference is consistent in solo, summed and mono checks.

## Actionable steps

1. Pick a real multitrack recording or a test signal, not a synthetic chord. Keep the original as the bypass reference.
2. Disable all EQ and confirm how the material is aligned to begin with. Note any existing problem instead of attributing it later to processing.
3. Make one narrow correction as an example, a few dB at one frequency. Render one version with minimum-phase mode.
4. Switch to linear phase with the same correction. Read the reported latency, align that version against bypass on the timeline, then render it.
5. Compare bypass, minimum and linear in three ways: solo, summed and mono. Change one condition at a time and record checkable observations, such as whether attacks still line up or whether the tail grew.
6. If using dynamic EQ, log the detection condition and selected phase mode separately. Implementations differ between products, so one product's behaviour is not a general rule.

## A concrete case

Case one: a drum kit recorded with close and room microphones. You make a narrow low-frequency lift on the close track and, in the sum, the snare attack seems to move back. A checkable order: align the reported linear-phase latency; listen to the close track alone to see whether the attack already softened; then invert one of the two tracks and recombine to see whether the sum changes. Only a difference that survives alignment and appears only in the sum can implicate phase.

Case two: a quartet of MIDI parts routed to separate buses, with EQ on one. MIDI has no recorded phase, so it cannot prove that EQ changed arrival time. The checkable route is to render the parts to audio and repeat the comparison above, or use a test signal to examine the processor's phase behaviour directly.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| The attack seems late | Was latency compensated | Reported linear-phase delay not aligned | Align, then listen again before judging phase |
| The sum thins out but solo is fine | Summing and routing | Cancellation when tracks combine, not single-track tone | Check in mono and invert tracks one at a time |
| A faint pre-ring appears | Filter shape and low-frequency resolution | Steep linear-phase correction | Try a gentler correction or the other mode and confirm audibility |
| Dynamic EQ results differ | Detection condition and phase mode | Implementations differ between products | Log settings and compare within one product |
| Conclusions change with processor | Source and parallel paths | Comparison conditions not fixed | Return to one test signal and redo every comparison |

Check latency first, then solo, then sum and mono, and only then filter design. Skip the first two and no phase conclusion is reliable.

## Exercises and acceptance

Exercise one: from one multitrack recording, produce bypass, minimum-phase and linear-phase versions, align the reported latency and listen blind. You pass when you can identify the linear-phase version and name the comparison your judgement came from, not an impression of earlier or softer.

Exercise two: make one narrow correction and compare solo with summed. You pass when you can say which phenomenon appears only in the sum and assign it to summing rather than single-track tone.

Exercise three: on a steep linear-phase correction, check whether pre-ringing is audible, then redo with a gentler correction. You pass when you can state that pre-ringing depends on filter shape, low-frequency resolution and material rather than treating it as inevitable.

With these done, a new multitrack should first prompt whether things are aligned and whether solo shows the same effect, before phase mode enters the discussion. If your first thought is still that one bass lift shifted the attack, go back to the check table and start from latency.

## Related entries

See also: [[glossary:eq]], [[glossary:phase]], [[glossary:phase-check]].
:::

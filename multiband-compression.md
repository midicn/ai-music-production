---
id: multiband-compression
site: prod
cat: A7
title: 多段压缩
title_en: Multiband Compression
summary: 分频段各自控制动态，让低频不再拖着高频一起抽吸。
summary_en: Separate dynamics per frequency band, so the low end no longer pumps the whole mix.
level: standard
tags: [效果器, 动态, 多段压缩, 分频]
tags_en: [effects, dynamics, multiband, crossover]
alias: [多段压缩, 分频压缩, 多频段压缩, multiband compression, multiband]
links:
  - "[[glossary:compressor]]"
  - "[[glossary:eq]]"
  - "[[instrument:drum-kit]]"
instances:
  - groove-000011 | 鼓循环可渲染后送入多段处理器，分别观察低频与镲片频段的衰减 | Render the drum loop into a multiband processor and observe bass and cymbal-band reduction separately
  - oga-000001 | 管弦素材可检查分频前后差异，先旁通所有动态动作再比较分频本身 | Orchestral material can reveal crossover differences; bypass all dynamics before comparing the crossover itself
  - mutopia-000546 | 声乐与钢琴可用来判断目标频段是否需要独立动态控制，处理效果需实测 | Voice and piano can test whether one band needs independent control; assess actual processing results
sources:
  - Udo Zölzer, DAFX.
  - Giannoulis, Massberg and Reiss, Digital Dynamic Range Compressor Design, JAES 2012.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能分辨一条声音里的低频事件和高频事件，也能在 DAW 里找到多段处理器的分频点、旁通按钮和各段增益衰减表。不需要先学分频器设计，但要知道分频是把信号拆成几段再相加，这个拆和加本身就会留下痕迹。读完你应该能说明为什么一个频段触发的动作会带动整路声音；能列出多段处理引入的三类新问题——分频、时间响应和频带平衡；也能在一条鼓素材上做出全频压缩、只处理目标频段和完全旁通三种可核查的对照。

## 要解决的事

全频压缩使用共同增益控制时，某个频段触发的动作会影响整路声音。多段压缩按频带独立检测和处理，可减少不需要的联动；但也会带来分频、时间响应和频带平衡的新问题，应先确认是否真的需要。

判断是否真的需要，可以先问一个很具体的问题：当你觉得镲片随低频一压一放时，是低频事件触发了同一条增益控制，还是整体电平本来就在起伏？如果全频压缩的增益衰减表在每个底鼓上都跳动，而镲片频段并没有自己的问题，那么多段未必是答案；先试全频压缩的时间常数可能更直接。

## 它怎么工作

多段处理先用分频器分开频带，再分别检测和改变增益，最后相加。Linkwitz–Riley是一种常见分频设计，在满足设计与对齐条件时可得到平坦的求和幅度；并非所有产品都采用它。线性相位可让频带经历相近群延迟，但可能增加延迟和前振铃，不是没有任何副作用。

把这条链路拆开看，问题的来源就清楚了：分频决定每个频带拿到什么，检测决定什么时候动，增益变化决定动多少，相加决定最后听到什么。四步里任何一步出问题，最终听感都会出问题，而它们经常被笼统地归成多段压缩不好。平坦的求和幅度只在设计与对齐条件满足时成立，所以换产品、换分频点之后都要重新检查。

## 数值怎么变成声音

先确定哪一段在何时过量，再用尽量少的频带覆盖问题。独听频带帮助定位，最终以全频混合判断；调阈值让异常事件触发，再检查交叉频率附近是否产生新的音色变化。没有所有低频都要慢启动或每段都压2–4 dB的规则。

频带数量应看成成本而不是规格：每多一段，就多一组分频点要检查，也多一处相加可能出问题的地方。一个常见起点是先只用两段，把分频点放在你怀疑的边界附近；如果问题只落在一侧，再考虑是否需要第三段。这里的段数和分频点都是起点，具体数值必须由素材决定。

## 耳朵要抓的点

比较同一音频的全频压缩、只处理目标频带和旁通版本，匹配输出响度。观察高频是否仍随低频触发而变化，也检查分频本身的影响；需要时试动态EQ以避免不必要的全频带切分。

```audiolab
{"type":"instrument","drum":"36","synth":"perc","phrase":["36","42","38","42","36","42","38","46"],"label":"多段处理的鼓声素材","label_en":"Drum material for multiband processing","hint":"在 DAW 先关闭各段动态，只比较分频与旁通；再让一个频段动作，记录衰减量并等响度比较。","hint_en":"First disable band dynamics in a DAW and compare crossover versus bypass. Then activate one band, log gain reduction and compare at matched loudness."}
```

这段鼓声只是素材，没有加载多段处理器。要核查分频本身的影响，先在 DAW 里关闭各段动态，只比较分频与旁通；再让一个频段动作，记录衰减量并等响度比较。跳过第一步，你会把分频的副作用误认成压缩的效果。

## 容易弄错的

以为多段压缩等于多段 EQ；以为分得越细越好；以为分频不会带来相位问题。

多段 EQ 改变的是固定频段的幅度，多段压缩改变的是随时间变化的增益，两者只在分频这一步相似。分得越细，交叉频率附近需要检查的接缝就越多；分频带来的相位与求和问题也不会因为产品默认设置而自动消失。

```image
{"src":"assets/images/prod-multiband-compression.svg","alt":"多段压缩的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Multiband Compression: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条素材并复制出旁通参照。先听一遍，写出你怀疑过量的频段时间点，而不是先打开处理器。
2. 打开多段处理器，关闭所有段的动态动作，只留下分频。把这份与旁通做等响度对照，确认分频本身没有造成明显音色变化。
3. 只启用一个频段的动态，其余保持旁通。把该段的阈值调到只在你说的时间点触发，并记录衰减读数。
4. 把该段的分频点轻微上下移动，每次都回到第 2 步的分频对照，检查交叉频率附近有没有新的音色变化。
5. 确认单段有效后，才考虑增加第二段。每加一段都重复第 2 到第 4 步，不要一次开满所有段。
6. 最终比较全频压缩、多段处理和旁通三份，匹配响度后再判断。若动态EQ能用更少的切分达到同样目的，优先试它。

## 具体案例

场景一：一条鼓循环，底鼓每次落下时镲片跟着变闷。可核查的做法是先把多段处理器的各段动态全关，只对比分频与旁通；确认分频本身无明显变化后，让低频段单独动作，观察镲片是否还随底鼓变化。如果仍变化，说明触发来自你没关掉的共同路径，而不是低频段本身。

场景二：一段管弦素材，你想知道分频点附近有没有接缝。先旁通所有动态动作，只保留分频，把分频点在目标区域附近小幅移动，逐次比较。能核查的是接缝是否可闻，而不是默认分频点看起来是否合理。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 镲片随低频抽吸 | 是否真的需要多段 | 共同增益控制被低频触发 | 先试全频压缩的时间常数，再决定分频 |
| 分频点附近音色突变 | 分频与求和 | 分频设计或对齐条件不满足 | 关闭动态，只对比分频与旁通 |
| 低频段动作后高频仍变化 | 其他段的动态 | 共同路径或其他段仍在触发 | 逐段旁通，找出实际触发的段 |
| 各段都压，整体变扁 | 频带数量与阈值 | 段数过多，阈值过低的段覆盖了正常信号 | 减少段数，只保留有明确问题的段 |
| 线性相位模式下音头变晚 | 处理延迟 | 报告延迟未补偿 | 对齐后再判断，并检查前振铃 |

排查顺序建议为：先确认分频本身干净，再确认只有一个目标段动作，最后才讨论增加段数。反过来做，问题会被不断叠加的新段掩盖。

## 练习与验收标准

练习一：在同一条鼓素材上做出全频压缩、只处理低频段和旁通三份，匹配响度后盲听。验收标准是你能说出高频是否仍随低频触发，并指出判断来自哪一份对照。

练习二：只保留分频、关闭所有动态，把分频点小幅移动两次。验收标准是你能说明移动前后接缝是否可闻，而不是引用某个默认分频值。

练习三：从一个频段的单段处理开始，逐步加到两段，每加一段都记录衰减读数和分频对照结果。验收标准是你能解释为什么需要第二段，以及它解决了第一段没解决的哪个问题。

完成这三步后，面对新素材你应该先问哪个频段在何时过量，再问是否真的需要分频。如果第一反应是把段数拉满，回到排查表从分频对照重新走一遍。

## 相关条目

进一步对照：[[glossary:compressor]]、[[glossary:eq]]、[[instrument:drum-kit]]。
:::

::: en

```image
{"src":"assets/images/prod-multiband-compression-en.svg","alt":"多段压缩的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Multiband Compression: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can hear low-frequency and high-frequency events as separate things in a sound, and find the crossover points, bypass and per-band reduction meters of a multiband processor in your DAW. You do not need crossover design theory, but you should know that splitting and recombining a signal leaves its own trace. By the end you should explain why an event in one band can move the whole signal; name the three new problems multiband introduces — crossover, timing and band balance; and produce three checkable versions of one drum passage: full-band compression, target-band-only processing and full bypass.

## The problem to solve

With one gain control across the spectrum, an event detected in one band can affect the whole signal. Multiband compression detects and processes bands separately to reduce unwanted interaction, but introduces crossover, timing and balance considerations. First establish whether that separation is needed.

Ask one concrete question: when cymbals duck with every kick, is a shared gain control being triggered by the low end, or is the overall level simply moving? If the full-band reduction meter jumps on every kick while the cymbal range has no problem of its own, multiband may not be the answer. Trying the time constants of a full-band compressor first can be more direct.

## How it works

Multiband processing splits bands, detects and changes gain separately, then sums them. Linkwitz–Riley is one common crossover design whose summed magnitude can be flat under the intended design and alignment conditions; not every product uses it. Linear-phase modes can equalise group delay between bands but may add latency and pre-ringing.

Break the chain apart and the sources of trouble become clear. The crossover decides what each band receives, detection decides when to move, gain change decides how much, and summing decides what you finally hear. Any of the four can go wrong, yet all of them are often lumped together as multiband sounding bad. Flat summed magnitude holds only when design and alignment conditions are met, so recheck whenever you change product or crossover point.

## From numbers to sound

Identify which band is excessive and when, then use as few bands as needed. Solo bands to locate issues but judge the full mix. Set threshold for unwanted events and inspect changes near crossovers. There is no rule that all bass needs slow attack or every band needs 2 to 4 dB reduction.

Treat band count as a cost rather than a specification. Every extra band adds a crossover to check and another summing junction that can misbehave. A reasonable starting point is two bands with the crossover near the boundary you suspect; add a third only if the problem clearly sits on one side. Band counts and crossover points here are starting points — the material decides the values.

## What the ear should catch

Compare full-band compression, target-band processing and bypass on one audio source at matched loudness. Check whether highs still react to bass triggers and assess the crossover itself. Dynamic EQ may avoid unnecessary full-band splitting.

```audiolab
{"type":"instrument","drum":"36","synth":"perc","phrase":["36","42","38","42","36","42","38","46"],"label":"Drum material for multiband processing","label_en":"Drum material for multiband processing","hint":"First disable band dynamics in a DAW and compare crossover versus bypass. Then activate one band, log gain reduction and compare at matched loudness.","hint_en":"First disable band dynamics in a DAW and compare crossover versus bypass. Then activate one band, log gain reduction and compare at matched loudness."}
```

This drum passage is source material only; no multiband processor is loaded. To check the crossover itself, disable every band's dynamics in the DAW first and compare crossover against bypass. Then activate one band, log its reduction and compare at matched loudness. Skip the first step and you will mistake crossover artefacts for compression.

## Easy to get wrong

That multiband compression is multiband EQ; that more bands are always better; that splitting introduces no phase problems.

Multiband EQ changes the level of fixed bands; multiband compression changes gain over time. They resemble each other only at the split. More bands mean more junctions around the crossovers to inspect, and phase and summing problems do not disappear because a product defaults them away.

## Actionable steps

1. Pin one passage and duplicate it as a bypass reference. Listen once and write down when and where you suspect excess, before opening any processor.
2. Open the multiband processor and switch off dynamics on every band, leaving only the crossover. Compare this version with bypass at matched loudness to confirm the split itself is clean.
3. Enable one band only. Set that band's threshold so it triggers at the times you wrote down, and log its reduction reading.
4. Move that band's crossover slightly in both directions. Return to step two's crossover-versus-bypass comparison each time and check for a new tone near the junction.
5. Add a second band only after the first is confirmed useful. Repeat steps two to four for every band you add; do not switch them all on at once.
6. Finally compare full-band compression, multiband processing and bypass at matched loudness. If dynamic EQ reaches the same result with fewer splits, try it first.

## A concrete case

Case one: a drum loop where cymbals dull out on every kick. A checkable approach is to switch off all band dynamics and compare the crossover alone with bypass; once that is clean, let the low band act alone and see whether the cymbals still react to the kick. If they do, the trigger is coming from a shared path you have not disabled, not from the low band itself.

Case two: an orchestral passage where you suspect a seam near the crossover. Bypass all dynamics and keep only the split, then move the crossover point in small steps around the target region and compare each time. What you can verify is whether the seam is audible, not whether a default crossover point looks reasonable.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Cymbals pump with the kick | Whether multiband is needed | Shared gain control triggered by low end | Try full-band time constants before splitting |
| Tone shifts at the crossover | Crossover and summing | Design or alignment conditions unmet | Disable dynamics and compare crossover with bypass |
| Highs still change after low-band action | Other bands' dynamics | A shared path or another band still triggering | Bypass bands one at a time to find the trigger |
| Everything compresses, mix goes flat | Band count and thresholds | Too many bands with thresholds covering normal signal | Reduce bands and keep only clear problems |
| Attack seems late in linear phase | Processing latency | Reported delay not compensated | Align before judging and check pre-ringing |

Check that the crossover is clean first, then that only the target band is acting, and only then discuss adding bands. Working in the opposite order hides problems behind each new band.

## Exercises and acceptance

Exercise one: from one drum passage, produce full-band compression, low-band-only processing and bypass, match loudness and listen blind. You pass when you can say whether highs still react to the low end and name the comparison it came from.

Exercise two: keep only the crossover with all dynamics off and move the crossover point slightly twice. You pass when you can say whether the seam was audible before and after, rather than quoting a default crossover value.

Exercise three: start with one band, then add a second, logging reduction readings and crossover comparisons at each step. You pass when you can explain why the second band was needed and which problem the first did not solve.

With these done, a new passage should first prompt which band is excessive and when, and only then whether splitting is warranted. If your first move is to raise the band count, go back to the check table and start from the crossover comparison.

## Related entries

See also: [[glossary:compressor]], [[glossary:eq]], [[instrument:drum-kit]].
:::

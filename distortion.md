---
id: distortion
site: prod
cat: A7
title: 失真与过载
title_en: Distortion and Overdrive
summary: 三种削波程度如何改写谐波与动态，而不只是变脏。
summary_en: How three degrees of clipping rewrite harmonics and dynamics rather than merely adding dirt.
level: core
tags: [效果器, 非线性, 失真, 谐波]
tags_en: [effects, nonlinear, distortion, harmonics]
alias: [失真, 过载, 模糊, 削波, distortion, overdrive, fuzz]
links:
  - "[[glossary:harmonics]]"
  - "[[glossary:clipping]]"
  - "[[instrument:electric-guitar]]"
instances:
  - cyberhymnal-000000 | 持续和弦的音符素材，可另渲染后施加削波 | Sustained-chord notes for separate rendering and clipping
  - oga-000004 | 铜管齐奏声部参照，未提供过载前后的版本 | Brass-unison parts without before-and-after overload
  - mutopia-000005 | 吉他音符素材，不包含真实拨弦录音中的指尖噪声 | Guitar-note material without recorded finger noise
sources:
  - Udo Zölzer, DAFX.
  - Julius O. Smith, Physical Audio Signal Processing, nonlinear distortion sections.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能听出单音和和弦的区别，能在插件里找到 drive、input、output 与 blend 这类旋钮，也知道把输出电平匹配回去再做比较。不需要推导谐波公式，但要知道削波意味着波形被削平，以及旁通比较为什么必须匹配电平。读完你应该能回答四件事：失真、过载与模糊为什么不是同一条曲线的三个档位；新增谐波与互调分别从哪来；为什么处理贝斯时不能高通整条信号；怎样在同一段干声上做出可重复的旁通对照。更重要的是，你要能从单音到双音再到和弦逐步辨认变化，而不是靠预设名字判断音色。文中给出的旋钮数值是动手起点，实际结果取决于电路或算法，不等于固定配方。

## 为什么会用到它

Distortion、overdrive与fuzz通常指不同设计和风格的非线性效果，不能排成同一算法由轻到重的三个档位。它们可能同时改变谐波、动态和频响，实际行为要看电路或算法。

把名字当成风格标签而不是参数档位，选型才不会错。过载往往保留更多原始动态，响应演奏力度；失真把波形压得更平，动态余量更少；模糊常伴随更强的增益与更宽的频谱扩张。但这些只是常见的设计倾向，某个具体插件完全可能把三者做进同一个界面。判断方法是看它做了什么：单音进来后多出哪些频率，强奏与弱奏被压到什么程度，前后滤波有没有改变频响。预设音色只能说明设计者的意图，不能替你完成这条判断。

## 背后的机制

非线性会产生输入中原本没有的频率分量。对称或不对称的传递曲线会影响谐波组成，但“奇次硬、偶次暖”不是可靠的通用听感定律。复杂和弦还会产生互调；输入电平、前后滤波和处理器内部设计共同决定结果。

机制可以从三处入手。第一是传递曲线：对称曲线产生的谐波以奇次为主，不对称曲线更容易带出偶次分量，但听感上的软硬与冷暖还受滤波、电平和后续处理影响，不能把这条规律当保证。第二是互调：两个以上的音同时进入非线性系统，会产生它们的和频与差频，音程越复杂，新增分量越密集，这也是单音听着还行、和弦一上来就糊的原因。第三是前后滤波与电平：同样的曲线，输入电平不同，进入削波的部分就不同；前置滤波削掉高频会减少刺耳的谐波，后置滤波则塑造已经生成的谐波。因此比较两款处理器时，先让它们接收相同的输入电平，再谈音色差别。

## 旋钮与耳朵

一次改变输入或drive，匹配输出后听新增谐波与音头变化。处理贝斯时可把低频保留在干声支路，只对中高频支路失真，再检查分频与延迟对齐；若直接高通整条贝斯，会连基音一起削弱。并行量和tone按目标调整，不必固定为某个百分比。

这里的操作顺序比具体数字重要。先把 drive 从最小开始，每次只动一格，输出跟着匹配，听音头是被压钝还是被推前。若编码或采样导致的噪声随着 drive 一起上升，先查输入电平而不是继续加量。处理贝斯时，分频点的选择要能保住基音：把低频留在干声支路，把需要质感的中高频送进失真支路，再把两条支路对齐时间与相位；直接对整条贝斯高通，会连它赖以成立的基音一起拿掉。并行量与 tone 按素材和目标调，文中出现的比例只是起点，不要照搬。每次调整后都回到旁通，用相同音量确认自己是想要质感，还是只想更响。

## 耳朵要抓的点

从单音开始区分原有谐波与新增分量，再试双音和和弦，观察互调。用同一段干声比较旁通、全处理和并行混合，并检查峰值；预设失真音色不能代替一条可控的处理链。

对照时按这个顺序做：先放一个长音，记住它原本的谐波分布；再加第二个音，听有没有出现不属于这两个音的新的音高感；最后换成和弦，判断糊是来自互调还是来自电平过高。随后把同一段干声分成旁通、全湿与并行三版，匹配电平后逐版听，检查峰值有没有随着 drive 一起冲上去。下面这段吉他素材是清音与失真音色的参照，它不是一条可切换旁通的失真器；要比较新增谐波，得把同一份干声送进实际处理器再做旁通。

```audiolab
{"type":"instrument","gm":"Distortion Guitar","synth":"plucked","phrase":["E2","E2","B2","B2","G3","G3","D3"],"label":"吉他和弦音色","label_en":"Guitar-chord timbre","hint":"预设失真吉他音色并非可切换的削波处理。要比较新增谐波，应把同一干声送入实际失真器再做旁通。","hint_en":"A distorted-guitar preset is not switchable clipping. Compare added harmonics by routing the same dry audio through an actual distortion processor."}
```

## 容易弄错的

以为失真只是变脏；以为数字失真一定不如模拟；以为 drive 越大越好。

这三个误解分别对应三个盲点。第一，失真同时改写动态与频谱，音头变钝、余音变长或互调变密都是结果，不只是加了一层噪声。第二，数字实现可以很精确地控制曲线与滤波，模拟电路也不天然好听，差别来自设计与使用方式；真正该查的是输入电平、滤波位置和峰值，而不是实现介质。第三，drive 增大到一定程度后，新增分量不再带来质感，只压缩动态并抬高峰值，此时该退回去配合并行量或前后滤波。还有一个常见错误：用预设吉他音色的切换来代表旁通，那换掉的是整个音色设计，而不是一条可比的失真链。

```image
{"src":"assets/images/prod-distortion.svg","alt":"失真与过载的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Distortion and Overdrive: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，固定一段干声并确认输出电平的参照值，后面每一步都匹配电平再听。第二步，从单音开始，把 drive 从小到大逐格试，记录音头变化与新增谐波出现的临界点。第三步，换成双音与和弦，确认互调是否让和声变糊；如果糊得早，降低输入或加重前置滤波。第四步，确定是否需要处理贝斯类低频素材：若需要，建立干声低频支路与失真中高频支路，检查分频点与延迟对齐，不对整条信号高通。第五步，设置并行量，从静音起逐渐加入，每次补偿总输出，避免把更响误认为更好。第六步，用 tone 或前后滤波收拾过刺或过闷的频段，再回到旁通确认改动是否值得。第七步，检查峰值与真峰值，确认后续环节仍有余量，并保存干声版本以备复查。

## 具体案例

库里的三条都是音符素材，不是已经处理好的失真对照，所以要拿它们当可核查的起点，在自己的系统里渲染后再比较。

第一个场景对应持续和弦那条：把和弦渲染成音频，复制两份，一份旁通一份经过实际失真器，只用 drive 做区别并匹配输出。听和弦里有没有出现不属于原音的和频或差频；若有，记录是哪个 drive 值开始出现，作为这条素材的起点。

第二个场景对应铜管齐奏那条：声部的密度高，互调更容易暴露。做法是先单音、再齐奏，比较音符之间是否出现新的粗糙感；若齐奏明显更糊，优先降低输入电平或减轻 drive，而不是靠后置滤波掩盖。

第三个场景对应吉他音符那条：素材没有录音中的指尖噪声，适合单独听非线性产生的谐波。做法是分别试全湿与并行两版，判断想要的是音头的咬劲还是持续的厚度；若并行版让音头变重影，检查两路的延迟对齐再决定是否保留。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 一加失真就糊成一片 | 输入电平与 drive | 进入削波的部分过多、互调密集 | 降低输入或 drive，回到单音重测 |
| 和弦比单音明显更脏 | 是否做了多音对照 | 互调被误当音色问题 | 分别听单音、双音、和弦再定位 |
| 贝斯失去根基 | 是否高通了整条信号 | 基音被切掉 | 低频走干声支路，只失真中高频 |
| 失真支路与干声打架 | 分频点与延迟对齐 | 两路时间或相位不对 | 对齐后再判断并行量 |
| 越调越响却不见质感 | 是否匹配了电平 | 把响度当改善 | 匹配输出后重做旁通比较 |
| 高频刺耳 | 前后滤波位置 | 谐波未受控 | 调 tone 或加重后置衰减 |
| 峰值跟着 drive 上升 | 输出补偿与峰值 | 未检查后续余量 | 降低输出并在交付前复测 |
| 预设切换听起来像失真对比 | 比较方法 | 换的是整套音色设计 | 用同一干声过实际处理器做旁通 |

排查顺序建议固定为：干声、输入电平、drive、多音互调、分频与对齐、并行量、滤波、峰值。先在单音上确认变化来源，再进入和弦。

## 练习与验收标准

练习一：用同一段干声做旁通与全湿两版，匹配电平后只听单音。验收标准是你能否说出新增来自哪一类谐波变化，并说明判断依据不是音量差。

练习二：对同一素材分别做单音、双音、和弦三次试听。验收标准是你能否指出互调从哪一步开始出现，并给出降低输入电平后的对照结果。

练习三：为一段低频素材搭一条干声加失真的并行支路，并做延迟对齐。验收标准是你能否在不看参数的情况下说明为什么不对整条信号高通，以及对齐前后听感差在哪里。

完成这三步后，你应该能用一条可控的处理链讨论失真，而不是用预设名字替代判断。做不到时，回到单音和旁通比较重新建立基线。

## 相关条目

进一步对照：[[glossary:harmonics]]、[[glossary:clipping]]、[[instrument:electric-guitar]]。
:::

::: en

```image
{"src":"assets/images/prod-distortion-en.svg","alt":"失真与过载的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Distortion and Overdrive: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

This assumes you can tell a single note from a chord, find drive, input, output and blend controls on a plug-in, and know to match output level before comparing. You do not need harmonic formulas, but you should know that clipping means a flattened waveform and why bypass comparisons must be level-matched. By the end you should answer four questions: why distortion, overdrive and fuzz are not three strengths of one curve; where added harmonics and intermodulation come from; why you cannot high-pass an entire bass signal; and how to make a repeatable bypass comparison on the same dry audio. More importantly, you should identify changes as you move from one note to two notes to a chord instead of judging by preset names. The knob values given here are starting points; the result depends on the circuit or algorithm and is not a fixed recipe.

## Why reach for it

Distortion, overdrive and fuzz name nonlinear effects with different designs and styles, not three strengths of one algorithm. They may change harmonics, dynamics and frequency response together; behaviour depends on the circuit or algorithm.

Treat the names as style labels rather than settings, and selection gets easier. Overdrive often retains more of the original dynamics and responds to playing effort; distortion flattens the waveform further and leaves less dynamic range; fuzz commonly brings more gain and wider spectral spread. These are tendencies, not guarantees, and one plug-in may implement all three behind a single interface. Judge by what it does: which new frequencies appear around a single note, how far loud and soft playing are squeezed together, and whether pre- or post-filtering changes the response. A preset states the designer's intent; it cannot do this judging for you.

## The mechanism

Nonlinearity creates frequency components absent from the input. Symmetric and asymmetric transfer curves affect harmonic content, but odd means hard and even means warm is not a universal listening rule. Complex chords also produce intermodulation. Input level, pre/post filtering and internal design all affect the result.

Three things are worth separating. First, the transfer curve: symmetric curves favour odd harmonics and asymmetric ones are more likely to produce even components, but perceived hardness or warmth also depends on filtering, level and later processing, so the rule is not a promise. Second, intermodulation: when more than one note enters a nonlinear system, sum and difference frequencies appear; the more complex the interval, the denser the new components. That is why a single note can sound acceptable while a chord turns to mud. Third, level and filtering: the same curve clips different portions at different input levels; pre-filtering reduces the highs that feed harsh harmonics, while post-filtering shapes harmonics already created. When comparing two processors, give them the same input level first.

## Knobs and ears

Change input or drive one at a time and match output to judge harmonics and attacks. For bass, retain lows in a dry branch and distort a higher band if useful, checking crossover and delay alignment. High-passing the whole bass also removes fundamental energy. Set blend and tone for the goal rather than a fixed percentage.

Order matters more than the numbers here. Start drive at minimum and move one step at a time, matching output each time, and listen to whether the attack blunts or pushes forward. If noise rises with drive, check input level before adding more. For bass-like material, keep the low end in a dry branch and send the band needing grit to the distortion branch, then align time and phase between them; high-passing the whole bass removes the fundamental it depends on. Set blend and tone by material and goal; any ratios in this page are starting points, not recipes. After each change, return to bypass at the same volume and ask whether you wanted texture or merely more level.

## What the ear should catch

Start with one note to distinguish original and added components, then test two notes and chords for intermodulation. Compare bypass, wet and parallel versions of the same dry audio and check peaks. A distorted instrument preset is not a substitute for a controlled processing chain.

Work in this order: play one sustained note and remember its original harmonic balance; add a second and listen for pitch-like components belonging to neither; then move to a chord and decide whether muddiness comes from intermodulation or excessive level. Next, split the same dry audio into bypass, full wet and parallel versions, match level and listen to each while checking whether peaks climbed with drive. The guitar figure below is a clean-versus-distorted timbre reference, not a switchable distortion unit; to compare added harmonics, route the same dry audio through a real processor and bypass it.

```audiolab
{"type": "instrument", "gm": "Distortion Guitar", "synth": "plucked", "phrase": ["E2", "E2", "B2", "B2", "G3", "G3", "D3"], "label": "Guitar-chord timbre", "label_en": "Guitar-chord timbre", "hint": "A distorted-guitar preset is not switchable clipping. Compare added harmonics by routing the same dry audio through an actual distortion processor.","hint_en": "A distorted-guitar preset is not switchable clipping. Compare added harmonics by routing the same dry audio through an actual distortion processor."}
```

## Easy to get wrong

That distortion only makes a sound dirty; that digital distortion must sound worse than analog; that more drive is always better.

Each mistake hides a different blind spot. First, distortion rewrites dynamics and spectrum together: blunted attacks, lengthened tails and denser intermodulation are all results, not just a noise layer. Second, digital implementations can control curves and filtering precisely, and analogue circuits are not automatically musical; the useful checks are input level, filter placement and peaks, not the medium. Third, past a point, more drive adds compression and peaks rather than texture, so back off and work with blend or filtering. A related error is switching between guitar presets and calling that a distortion comparison: it changes the whole sound design rather than one controllable chain.

## Actionable steps

First, fix a passage of dry audio and a reference output level, matching level after every later change. Second, starting with a single note, step drive up from minimum and note where the attack changes and where new harmonics appear. Third, move to two notes and a chord, checking whether intermodulation muddies the harmony; if it does early, lower input or add pre-filtering. Fourth, decide whether the material is bass-like: if so, build a dry low branch plus a distorted upper branch, check crossover and delay alignment, and never high-pass the whole signal. Fifth, bring the parallel blend up from silence, compensating total output each time so louder is not mistaken for better. Sixth, tame harsh or dull bands with tone or pre/post filtering, then return to bypass to confirm the change is worth keeping. Seventh, check sample and true peaks, leave margin for the next stage, and keep the dry version for later review.

## A concrete case

The three library entries are note material, not finished distortion comparisons, so use them as checkable starting points and render them on your own system first.

For the sustained-chord entry: render the chord, copy it, and run one copy through a real distortion unit with only drive differing and output matched. Listen for sum or difference tones that were not in the original chord, and record the drive value where they first appear as a starting point for that material.

For the brass-unison entry: the dense unison exposes intermodulation easily. Compare a single note with the unison and listen for new roughness between the parts; if the unison muddies first, reduce input or drive rather than hiding the problem with post-filtering.

For the guitar-note entry: the absence of recorded finger noise makes nonlinear harmonics easier to isolate. Try full wet and parallel versions and decide whether you want bite in the attack or thickness in the sustain; if the parallel version doubles the attacks, check delay alignment before keeping it.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Everything turns to mud as soon as drive rises | Input level and drive | Too much of the signal clips, dense intermodulation | Lower input or drive and retest on a single note |
| Chords sound dirtier than single notes | Whether you compared both | Intermodulation mistaken for tone | Listen to one note, two notes and a chord separately |
| Bass loses its foundation | Whether the whole signal was high-passed | Fundamental removed | Keep lows dry and distort only the upper band |
| Distorted and dry branches fight | Crossover and delay alignment | Time or phase mismatch | Align before judging the blend |
| Louder but no added texture | Level matching | Loudness mistaken for improvement | Match output and redo the bypass comparison |
| Harsh highs | Pre/post filter placement | Harmonics left uncontrolled | Adjust tone or add targeted high-frequency attenuation |
| Peaks rise with drive | Output compensation and peaks | No margin checked downstream | Lower output and re-measure before delivery |
| Preset switching sounds like a comparison | Comparison method | A whole sound design changed | Bypass the same dry audio through one real processor |

Keep the order fixed: dry audio, input level, drive, multi-note intermodulation, crossover and alignment, blend, filtering, peaks. Confirm the source of a change on one note before moving to chords.

## Exercises and acceptance

Exercise one: make bypass and full-wet versions of the same dry passage, match level, and listen only to a single note. You pass when you can describe the added harmonics and cite something other than volume as evidence.

Exercise two: listen to the same material as a single note, two notes and a chord. You pass when you can say where intermodulation begins and show a comparison after lowering input level.

Exercise three: build a parallel low-end chain of dry plus distorted and align its delay. You pass when you can explain, without reading settings, why the whole signal must not be high-passed and what changes after alignment.

After these, you should discuss distortion through a controllable chain rather than preset names. If not, go back to a single note and a bypass comparison to rebuild the baseline.

## Related entries

See also: [[glossary:harmonics]], [[glossary:clipping]], [[instrument:electric-guitar]].
:::

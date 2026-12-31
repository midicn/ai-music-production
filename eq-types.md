---
id: eq-types
site: prod
cat: A7
title: 均衡器的三种形态
title_en: Three Shapes of EQ
summary: 图示、参量与搁架 EQ 各自动了哪一段，听感差别在哪里。
summary_en: What graphic, parametric and shelving EQs each control, and how their moves differ on the same source.
level: core
tags: [效果器, 均衡, 频率, 听感]
tags_en: [effects, eq, frequency, listening]
alias: [EQ, 均衡器, 图示EQ, 参量EQ, 搁架EQ, equalizer]
links:
  - "[[glossary:eq]]"
  - "[[glossary:bus]]"
  - "[[instrument:piano]]"
  - "[[period:classical]]"
instances:
  - pdmx-000031 | 独奏钢琴跨越三个八度，适合分辨低架、钟形与高架各自动了哪一段
  - mutopia-001411 | 萨蒂《裸体歌舞》织体稀疏，窄带提升的染色很容易听出
  - pdmx-000070 | 弦乐慢板频段连续，适合比较搁架与参量在整体亮度上的差别
sources:
  - Huber and Runstein, Modern Recording Techniques, equalisation chapter.
  - Sound On Sound, EQ Explained by Hugh Robjohns.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能听出声音的明暗与箱体感，知道频率、增益与 Q 大概各管什么，也能在插件里找到对应的旋钮并做旁通比较。不需要先记滤波器公式，但要明白"提升 3 dB"在不同形态里意味着不同的作用范围。读完你应该能回答四件事：三种 EQ 各自能调哪几个维度；为什么固定推子会漏掉真正的问题频率；窄带提升与搁架提升在听感上差在哪里；为什么相邻推子会叠加。更重要的是，你要能在同一段钢琴上分别做出窄带与搁架的对照，并说清哪一段被改变。文中的增益与 Q 是起点，不同素材的结论要自己听出来。

## 难在哪

同样标着「提升 3 dB」，图示 EQ、参量 EQ 与搁架 EQ 得到的结果并不一样。分不清形态，参数再准也只是碰运气。

差别来自可控的维度不同。图示 EQ 的推子位置是固定的，你能改的只有增益；参量 EQ 让你移动频率、改增益与宽度；搁架 EQ 只有一个转角与增益，没有峰。于是"提升 3 dB"在这三种界面里分别是：抬某一个固定频段、抬你指定的一小块、抬某个频率以上或以下的整片。把三种形态当成同一件事的三个皮肤，调不准时会归因为耳朵或参数，而不是形态本身。先看界面上能改什么，再看听感，顺序反过来就会绕远路。

## 工作方式

图示 EQ 把频谱切成固定数目的推子，中心频率与带宽都锁死，胜在快；参量 EQ 每段可调中心频率、增益与 Q，Q 越大作用范围越窄；搁架 EQ 只整体抬高或压低某一频率以上或以下的内容，没有峰。三者都是滤波器组合，区别在于可控的维度。

把这条再推一步：图示 EQ 的每个推子背后其实是一个固定中心与固定带宽的钟形滤波器，推子越多，分段越细，但分不到的频率依然分不到；参量段的 Q 决定钟形有多窄，Q 越大越像一根针，适合处理特定共鸣；搁架没有峰，它在转角处开始变化，然后一直延伸到频段尽头，适合整体亮度或厚度的调整。三者都是滤波器组合，没有谁更高级，只有形状是否匹配问题。选择时先问问题是"某个固定频段""某个精确频率"还是"某一端整体"，再选形态。图中推子的数量不等于精度，固定的分段反而会漏掉落在两段之间的麻烦。

## 旋钮与耳朵

参量段动 1–3 dB 已经很明显，Q 超过 4 会出现窄带染色，像在声音上多出一条细窄的共鸣；高架提升让整体变亮，过量则齿音刺耳；低架衰减能减薄，减太多就失去根基。图示 EQ 相邻推子互相叠加，同一频段常被抬两次。

这些数值是起点而不是刻度表。1–3 dB 在参量段上已经可闻，尤其是 Q 较高时，窄带里那一点提升像给声音加了一条新的共鸣；Q 超过 4 更容易出现这种染色，适合精确削掉问题，不适合拿来整体增亮。高架提升改变的是整片高频，听感是整体变亮，过量时齿音与镲片先刺；低架衰减让声音变薄，过量会把根基一起拿掉。图示 EQ 的麻烦在于推子重叠：相邻推子的作用范围相互覆盖，你在两格各抬 3 dB，重叠处可能得到比想象更多的增益，结果比预期更亮或更浑。每次只动一个推子或一段参量，并在旁通之间做电平匹配，才能把变化归因清楚。

## 耳朵要抓的点

放一段钢琴独奏，先听 200–400 Hz 的箱体感，再听 3 kHz 以上的按键噪声。窄带提升只移动一小块，搁架提升把整块布往上提。

练习时按这个顺序：先在 200–400 Hz 附近来回扫，确认箱体感集中的位置；再听 3 kHz 以上的按键噪声，区分它是音色的一部分还是过亮的刺感。然后做两次对照：用高 Q 参量段在某一点提升几 dB，听是不是只有一小块被推动；再用高架提升同样的 dB，听是不是整片高频一起变亮。前者像在布上点一个点，后者像把整块布往上提。图示 EQ 则可以观察相邻推子同时抬起时，重叠频段是否比单推一个更突出。下面这段钢琴素材适合做这些对照；它本身不执行 EQ，所有变化要在实际插件上完成。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","C5"],"label":"待处理的钢琴素材","label_en":"Piano material to process","hint":"先听干声，再分别试搁架与窄带提升","hint_en":"Hear it dry, then try a shelf and a narrow boost"}
```

## 容易弄错的

把 EQ 当作万能修音，忽略相位与共振；以为推子越多越精细，其实固定频段会漏掉真正的问题频率。

再补三条。第一，EQ 改变频响的同时也会带来相位变化，窄带深切尤其在相干叠加处要小心，不能只看频谱图就以为没有代价。第二，推子数量不等于精度：固定分段再多，问题若落在两段之间，就永远调不到那一点；这时该换成参量段。第三，把所有亮度问题都交给搁架：如果刺耳只集中在某个窄带，搁架会在解决刺耳的同时把整个高频一起抬高。还有一个常见误判——在提升之后不匹配电平就旁通比较，结果把响度差当成音色差；正确做法是先匹配，再判断。

```image
{"src":"assets/images/prod-eq-types.svg","alt":"均衡器的三种形态的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Three Shapes of EQ: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，先听干声，写下问题属于固定频段、精确频率还是频段一端，并标出它出现在哪些段落。第二步，按问题选形态：固定频段用图示、精确共鸣用高 Q 参量、整体明暗用搁架。第三步，从约 1–3 dB 的起点开始，只动一个参数；窄带段落的 Q 从 1–4 的区间试，搁架从转角附近试。第四步，每改一次就旁通并匹配电平再听，确认变化发生在你想要的频率位置。第五步，用扫频定位：把增益临时加大、Q 提高，找到问题最集中的点，再回到较小增益。第六步，检查相邻推子或相邻频段有没有叠加出过量增益，必要时减少一处。第七步，在整段与全混音里各听一次，确认单独轨上的调整没有在整体里变成新麻烦。

## 具体案例

库里的三条都是钢琴与弦乐素材，不含处理前后的 EQ 对照，所以要拿它们当练习材料，在自己的插件上做同一素材的两种形态比较。

第一个场景对应跨越三个八度的独奏钢琴那条：音域宽，适合分辨低架、钟形与高架各自动了哪一段。做法是在低架、中段钟形、高架各做一次几 dB 的提升，每次只动一处并匹配电平，记录哪一次改变的是厚度、哪一次改变的是亮度。

第二个场景对应萨蒂《裸体歌舞》那条：织体稀疏，窄带提升的染色很容易听出。做法是找一个窄带做小幅提升，再换成同等增益的搁架，比较是"多出一条共鸣"还是"整片变亮"；若窄带染色明显，说明 Q 偏高，把它降下来再听。

第三个场景对应弦乐慢板那条：频段连续，适合比较搁架与参量在整体亮度上的差别。做法是用搁架抬高频与用宽 Q 参量在中高频抬同样 dB，比较整体亮度是否连续；若参量版只在某处发亮，改用搁架或降低 Q。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 提升后只是更响 | 是否匹配电平 | 把响度当音色变化 | 匹配输出后重做旁通比较 |
| 窄带出现金属染色 | Q 值 | Q 过高形成细窄共鸣 | 降低 Q 到 1–4 的起点区间再听 |
| 齿音或镲片刺耳 | 高架增益 | 高频整体抬过头 | 减小高架或用参量定点衰减 |
| 声音变薄、失去根基 | 低架衰减量 | 低频被切太多 | 抬高转角或减少衰减 |
| 推子抬了两格仍不对 | 推子重叠 | 相邻固定频段叠加 | 只保留一处提升再试 |
| 问题频率调不到 | 形态选择 | 固定推子漏掉问题频段 | 改用参量并扫频定位 |
| 声音变浑 | 中低频提升过量 | 箱体感频段被抬太多 | 回到 200–400 Hz 减小增益 |
| 单独轨好、整体变糟 | 是否只在全混音里判断 | 各轨提升频率相互冲突 | 在整体里复核并让位 |

排查顺序建议固定为：干声、问题归类、形态选择、增益与 Q、扫频定位、推子重叠、电平匹配、全混音复核。先确定问题是"哪一段"，再选工具。

## 练习与验收标准

练习一：在同一段钢琴上做窄带提升与高架提升各一版，匹配电平后盲听。验收标准是你能否指出哪版只动了一小块、哪版抬了整片，并说明判断来自哪一频率区域。

练习二：用图示 EQ 相邻两推子分别抬与同时抬，比较叠加效果。验收标准是你能否说出重叠频段发生了什么，并给出只保留一处提升后的对照。

练习三：用高 Q 参量段在萨蒂那条素材上做染色试验。验收标准是你能否找到染色出现的大致 Q 区间，并解释为什么它不适合整体增亮。

练习四：为一段弦乐决定用搁架还是参量。验收标准是你能否按"整体亮度"与"局部发亮"区分两者，并说明选择依据。

完成这些后，你应该能按问题的形状选 EQ 形态，而不是把三种界面当成一回事。做不到时，回到干声重新归类问题。

## 相关条目

进一步对照：[[glossary:eq]]、[[glossary:bus]]、[[instrument:piano]]、[[period:classical]]。
:::

::: en

```image
{"src":"assets/images/prod-eq-types-en.svg","alt":"均衡器的三种形态的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Three Shapes of EQ: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

This assumes you can hear brightness and boxiness, know roughly what frequency, gain and Q control, and can find those controls in a plug-in and bypass it. You do not need filter formulas first, but you should understand that a 3 dB boost means different affected ranges in different shapes. By the end you should answer four questions: which dimensions each of the three shapes controls; why fixed sliders miss the actual problem frequency; how a narrow boost differs in sound from a shelf boost; and why adjacent sliders overlap. More importantly, you should make narrow-band and shelf comparisons on the same piano passage and say which region changed. The gains and Q values here are starting points; conclusions for other material must be heard for yourself.

## Where it gets hard

Both EQs claim a 3 dB boost, yet a graphic, a parametric and a shelving band give different results. Choose the wrong shape and precise numbers buy nothing.

The difference comes from controllable dimensions. A graphic EQ fixes each slider's centre and bandwidth, leaving only gain for you to change. A parametric band lets you move frequency, gain and width. A shelf has one corner and one gain, with no peak. So a 3 dB boost means lifting one fixed band, lifting a small patch you choose, or lifting everything above or below a corner. Treating the three as skins for the same thing makes a bad result look like an ear or number problem rather than a shape problem. Look at what an interface lets you change before judging by sound.

## The working principle

A graphic EQ divides the spectrum into fixed sliders, with centre frequencies and bandwidth locked; it is fast. A parametric band lets you set centre, gain and Q, and a higher Q narrows the affected range. A shelf raises or lowers everything above or below a corner frequency and has no peak. All three are filters; they differ in which dimensions you control.

Take it one step further: each graphic slider is a bell filter with a fixed centre and width, so more sliders give finer segments but still cannot reach a frequency between them. Q sets how narrow a parametric bell is; a high Q acts like a needle and suits a specific resonance. A shelf has no peak: it starts changing at the corner and continues to the end of the spectrum, which suits overall brightness or weight. All three are filter sets, none superior to the others; the only question is whether the shape matches the problem. Ask whether the problem is a fixed band, an exact frequency or one end of the spectrum, then choose the shape. Slider count is not precision.

## Knobs and ears

On a parametric band, 1 to 3 dB is already audible; above Q 4 the boost rings on one narrow band. A high shelf brightens the whole signal and turns harsh when overdone. A low shelf thins a source, and too much removes its foundation. Adjacent graphic sliders overlap, so one region often gets lifted twice.

These values are starting points, not a calibrated scale. One to three dB is already audible on a parametric band, especially at high Q, where a small boost sounds like an added resonance; above Q 4 that colouring is easier to hear, which suits removing a problem but not brightening a whole signal. A high shelf changes an entire upper region; overdone, sibilance and cymbals turn harsh first. A low shelf thins the sound and, pushed too far, removes its foundation. The graphic EQ's catch is overlap: neighbouring sliders cover shared ranges, so lifting two by 3 dB each can produce more gain in the overlap than expected. Change one slider or one band at a time and level-match around bypass to attribute the change correctly.

## What the ear should catch

Play a solo piano and listen first to the body around 200 to 400 Hz, then to key noise above 3 kHz. A narrow boost moves one small patch; a shelf lifts the whole cloth.

Practise in this order: sweep around 200 to 400 Hz to find where boxiness lives, then listen above 3 kHz to key noise and decide whether it belongs to the tone or is excessive edge. Then make two comparisons: boost a few dB with a high-Q parametric band and hear whether only a small patch moves; boost the same amount with a high shelf and hear whether the whole top lifts together. The first is a point on the cloth, the second lifts the whole cloth. On a graphic EQ, raise two adjacent sliders and check whether the shared region gets louder than either alone. The piano figure below suits these comparisons; it does not perform EQ, so all changes must be made on a real plug-in.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "E4", "G4", "C5"], "label": "Piano material to process", "label_en": "Piano material to process", "hint": "先听干声，再分别试搁架与窄带提升", "hint_en": "Hear it dry, then try a shelf and a narrow boost"}
```

## Easy to get wrong

That EQ can fix anything, ignoring phase and resonance; that more sliders mean more precision, when fixed bands simply miss the frequency that matters.

Three more. First, EQ changes phase as well as response, so narrow deep cuts need care where signals sum coherently; a spectrum view alone does not show the cost. Second, slider count is not precision: however many fixed bands there are, a problem between two of them can never be addressed, and a parametric band is the answer. Third, do not send every brightness problem to a shelf: if the harshness lives in one narrow band, a shelf lifts the whole top while trying to fix it. Another common misjudgement is comparing bypass without matching level, so loudness is mistaken for tone; match first, then judge.

## Actionable steps

First, listen dry and write down whether the problem is a fixed band, an exact frequency or one end of the spectrum, and which passages contain it. Second, choose the shape by problem type: graphic for fixed bands, high-Q parametric for a precise resonance, shelf for overall brightness or weight. Third, start around 1 to 3 dB and change one parameter at a time; try Q in the 1 to 4 range for narrow bands and the corner region for shelves. Fourth, bypass and level-match after every change, confirming the change happened where you intended. Fifth, locate by sweeping: temporarily raise gain and Q to find the exact centre, then return to a smaller gain. Sixth, check whether adjacent sliders or bands summed into too much gain and reduce one place if needed. Seventh, listen in the full passage and in the whole mix to check that a single-track adjustment did not create a new problem elsewhere.

## A concrete case

The three library entries are piano and string material without before-and-after EQ comparisons, so use them as practice material and make two shape comparisons on your own plug-in.

For the piano spanning three octaves: its range suits telling what a low shelf, a bell and a high shelf each change. Make one boost of a few dB in each region, one at a time with matched level, and note which changed weight and which changed brightness.

For the Satie Gymnopédies entry: the sparse texture makes narrow-band colouring easy to hear. Boost one narrow band slightly, then switch to a shelf at the same gain, comparing an added resonance with a generally brighter top; if the narrow version colours the sound, lower Q and listen again.

For the slow string movement: the spectrum is continuous, which suits comparing shelf and parametric brightness. Lift the highs with a shelf and then a wide-Q bell at the same dB, comparing continuous brightness with local glow; if the parametric version only brightens one spot, use the shelf or lower Q.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| It only got louder | Whether level was matched | Loudness mistaken for tone | Match output and redo bypass |
| Metallic colouring after a boost | Q value | Q too high, creating a narrow resonance | Lower Q into the 1 to 4 starting range |
| Sibilance or cymbals turn harsh | High-shelf gain | Too much top lifted | Reduce the shelf or cut the exact band |
| Sound thins and loses foundation | Low-shelf cut | Too much low end removed | Raise the corner or reduce the cut |
| Two sliders still do not work | Slider overlap | Adjacent fixed bands add up | Keep one boost and compare again |
| Problem frequency unreachable | Shape choice | Fixed sliders miss the band | Switch to parametric and sweep |
| Sound turns muddy | Too much low-mid boost | Boxiness region lifted too far | Return to 200 to 400 Hz and reduce gain |
| Good on its own, worse in the mix | Full-mix check | Track boosts conflict | Recheck in context and make room |

Keep the order fixed: dry material, problem type, shape choice, gain and Q, sweep, slider overlap, level matching, full-mix check. Decide which region the problem is in before choosing the tool.

## Exercises and acceptance

Exercise one: make a narrow boost and a high-shelf boost on the same piano passage and listen blind at matched level. You pass when you can say which moved only a small patch and which lifted the whole top, and name the frequency region behind your judgement.

Exercise two: raise two adjacent graphic sliders separately and together. You pass when you can say what happened in the shared region and show a comparison with only one slider raised.

Exercise three: use a high-Q parametric band on the Satie material to test colouring. You pass when you can find the approximate Q range where colouring appears and explain why it is unsuitable for overall brightening.

Exercise four: choose shelf or parametric for a string passage. You pass when you can distinguish overall brightness from a local glow and justify the choice.

After these, you should choose the EQ shape from the shape of the problem rather than treating three interfaces as one. If not, return to the dry material and reclassify the problem.

## Related entries

See also: [[glossary:eq]], [[glossary:bus]], [[instrument:piano]], [[period:classical]].
:::

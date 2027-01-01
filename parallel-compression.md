---
id: parallel-compression
site: prod
cat: A6
title: 并行压缩
title_en: Parallel Compression
summary: 干声保留冲击，重压声补密度，两者并排而不是二选一。
summary_en: Keep the dry transient and add density from a crushed copy, side by side.
level: standard
tags: [混音, 压缩, 并行处理, 鼓]
tags_en: [mixing, compression, parallel, drums]
alias: [并行压缩, 并联压缩, parallel compression, New York compression]
links:
  - "[[glossary:compressor]]"
  - "[[glossary:bus]]"
  - "[[instrument:drum-kit]]"
  - "[[period:contemporary]]"
instances:
  - groove-000000 | 可渲染鼓组，建立干声和压缩返回，匹配输出响度后比较瞬态与持续声 | Render the kit, create dry and compressed returns, then compare attack and sustain at matched loudness
  - groove-000011 | 循环适合固定小节反复比较并行比例，先检查延迟补偿与等响度 | Loop fixed bars to compare parallel balance after checking latency compensation and loudness
  - pdmx-000450 | 合唱可作动态练习；并行压缩会改变强弱比例，并非保证强声完全不变 | Choir offers dynamic practice; parallel compression changes relative levels rather than guaranteeing unchanged loud passages
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, parallel compression section.
  - Huber and Runstein, Modern Recording Techniques, dynamics processing.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
并行压缩把干声与重压声并排放在一起，目标是同时保住音头和密度。这一篇先讲怎么核对两路相加是否干净，再讲混入的顺序，最后用整段等响度比较判断密度是否真的改善。

## 读者前提与学习目标

你需要一段能复制出两条相同路径的素材，最好是可循环的鼓组，并且宿主支持延迟补偿。要能在两条路径都不处理时做一次增益匹配，也要能在整段里旁通与开启并行返回。读完应当会做三件事：确认两路相加没有延迟、极性或滤波造成的异常；从支路静音开始逐步混入，听清持续声与背景声如何被抬高；在匹配响度后判断音头与密度是否同时改善。并行压缩不是把所有素材都变好的开关，它是一种有适用条件的选择，先确认条件再谈参数。

## 问题

并行压缩将原始路径与压缩路径混合，便于分别控制音头、持续部分与密度。常规串联压缩也能保留所需瞬态；是否使用并行取决于目标，不是两种效果无法兼得时的唯一选择。它的基本结构是：一路保持原样，另一路重度压缩，再把后者混回前者。混入量决定重压声的贡献，压缩量决定支路的性格。很多人把它当成唯一能兼顾冲击与密度的方法，其实串联压缩配合合适的启动时间也能做到。把并行当成目标而不是手段，往往会在不需要它的素材上引入相位和延迟问题。

## 目标与判断

加入并行支路后出现变薄、变糊或鼓点重影，应先检查路径延迟、极性和支路滤波，再判断压缩参数。数字插件的延迟补偿和干湿旋钮实现并不总相同；不要只把问题归因于压掉太多高频。两路相加的前提是时间对齐：如果压缩支路比干声晚到哪怕很短一段时间，音头就会出现重影或互相抵消。极性相反会让低频直接变薄，支路滤波也会改变两路的相位关系。先做无处理的相加测试，确认两路干净，再讨论压缩量，这是判断顺序的核心。

## 做法

先把两路设为无处理并匹配增益，验证相加行为；再只在支路加入压缩，保持原路径不变。从支路静音开始逐渐混入，听持续部分和背景声是否被抬高。比率、时间和支路高通应按素材选择；降低支路低频并不总是必要，也可能改变两路相位关系。混入时每次只动一点，回到整段确认音头是否还在、持续声是否变厚。若支路一开就把背景抬到前台，说明混入量偏大或压缩过度；若听不出变化，可能是路由没接对或增益没有对齐。等响度比较贯穿整个过程，否则更响很容易被当成更密。

```image
{"src":"assets/images/prod-parallel-compression.svg","alt":"并行压缩的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Parallel Compression: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

把并行压缩写成固定流程。第一步，复制原始轨道，建立干声路径与压缩返回，并确认两路都没有处理。第二步，把两路增益匹配到相加后不出现明显变厚或变薄，核对延迟补偿与极性，必要时反转支路极性再听一次。第三步，只在支路加入压缩，原路径保持不动；先设较高比率和较快启动，让支路承担密度。第四步，从支路静音开始逐渐混入，每次只加一点，听持续声与背景声抬起的程度。第五步，按素材调整比率、启动和释放，支路高通只在确有必要时加，并留意它对相位关系的影响。第六步，在整段里匹配响度旁通比较，确认音头和密度同时成立。每步只改一处，结果才可归因。

## 具体案例

用工程里的真实素材可以把三种情形各核一次。鼓组可以渲染出来，建立干声和压缩返回，匹配输出响度后比较瞬态与持续声：先把支路推到零，确认两路相加干净，再逐格混入。固定循环的鼓段适合反复比较并行比例：先检查延迟补偿与等响度，再在同样的两小节之间来回切换，避免被段落差异干扰。合唱可作动态练习：并行压缩会改变强弱比例，并非保证强声完全不变，所以要听整体起伏是否还合理，而不是只看弱声有没有被抬起来。这些素材提供的是可回放的场景，不是可以照抄的压缩参数。

## 听什么

在完整混音里比较旁通与并行版本，匹配总体响度，检查音头、持续部分与原有背景声。独听压缩支路可以定位抽吸或失真，但是否合用应听回混后的结果；不要把更响或背景更明显直接当作密度改善。下面这段鼓声素材可以在宿主里复制成两路，一路压缩后混回；核对延迟补偿，等响度比较音头、持续声和尾音。听的顺序是先确认音头没有被抹平，再确认持续声是否更稳，最后确认尾音是否自然收住。

```audiolab
{"type":"instrument","gm":"Taiko Drum","synth":"perc","phrase":["C2","C2","G2","C2"],"label":"并行压缩的鼓声素材","label_en":"Drum material for parallel compression","hint":"在 DAW 复制同一鼓声，一路压缩后混回；核对延迟补偿，等响度比较音头、持续声和尾音。","hint_en":"Duplicate one drum recording in a DAW, compress one path and blend it back. Check latency compensation and compare attack, sustain and decay at matched loudness."}
```

## 失败案例与排查

下面几种情形在并行压缩里反复出现。左列是听到的现象，中列是被忽略的环节，右列是可执行的动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 一开支路鼓点就出现重影 | 两路存在延迟 | 检查插件延迟补偿与两路时间对齐 |
| 低频变薄，鼓失去重量 | 支路极性相反 | 反转支路极性，再做无处理相加测试 |
| 背景抬得太前，音头反而不突出 | 混入量过大 | 把支路退回更低，逐格混入再听 |
| 加高通后声音更空、相位怪异 | 支路滤波改变相位关系 | 移除高通，确认是否真的需要 |
| 开关听起来只是更响 | 比较时响度不一致 | 匹配总体响度后再判断密度 |
| 弱声被抬起，强弱比例全乱 | 压缩过度或素材本身动态敏感 | 降低支路压缩量，或换用串联压缩 |

## 常见误解

以为并行压缩等于并联均衡；以为重压声越大越好；以为所有素材都适合并行压缩。并联均衡改变的是频率内容，并行压缩改变的是两条时间路径的叠加，二者不能互换。重压声只是密度的来源，混入过量会先把背景抬到前台。串联压缩同样能保留瞬态，是否并行取决于素材与目标。还有一种误会是把更响当成更密：不做等响度比较，任何关于密度的判断都不可靠。把这几条误会放下，并行压缩才会从固定套路回到有条件的选择。

## 练习与验收标准

验收看能否独立建成一条干净的并行链。第一，能说明并行压缩与串联压缩各自适用什么目标。第二，能在两路都不处理时做增益匹配，并核对延迟补偿与极性。第三，能从支路静音开始逐格混入，并说出持续声与背景声的变化。第四，能判断支路高通是否必要，并说明它可能影响相位关系。第五，能在整段里匹配响度旁通比较，区分更响与更密。第六，能指出至少一种不适合并行压缩的素材，并给出改用串联的理由。六项里独立做到五项，就可以把这套流程用到自己的工程；做不到的回到对应那一节。

## 相关条目

进一步对照：[[glossary:compressor]]、[[glossary:bus]]、[[instrument:drum-kit]]、[[period:contemporary]]。
:::

::: en
Parallel compression places a dry path and a crushed path side by side to keep both the attack and the density. This page first shows how to check that the two paths add up cleanly, then how to blend, and finally how to judge in matched-loudness playback whether density really improved.

```image
{"src":"assets/images/prod-parallel-compression-en.svg","alt":"并行压缩的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Parallel Compression: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need material you can duplicate into two identical paths, ideally a loopable drum kit, and a DAW with delay compensation. You should be able to match gain with both paths unprocessed and to bypass the parallel return in a full section. By the end you should be able to confirm that the two paths add up without delay, polarity or filtering artefacts; bring the branch up from silence and hear how sustain and background rise; and decide after level matching whether attack and density improved together. Parallel compression is not a switch that improves every source — it is a choice with conditions, and the conditions come before the settings.

## The problem

Parallel compression blends an original and a compressed path to control attacks, sustain and density separately. Serial compression can also preserve wanted attacks; parallel processing is a choice, not the only way to combine impact and body. The basic structure is one untouched path and one heavily compressed path blended back into it. The blend sets how much of the crushed sound contributes; the compression sets its character. It is often treated as the only way to get impact and density at once, but serial compression with the right attack can do the same. Making parallel the goal rather than the means tends to introduce phase and delay problems on material that never needed them.

## Goal and judgement

If a parallel branch thins, blurs or doubles attacks, check delay, polarity and branch filtering before compression settings. Plug-in delay compensation and mix controls differ. Excessive high-frequency reduction is not the only possible cause. Adding two paths cleanly requires them to be time-aligned: if the compressed branch arrives even slightly after the dry path, attacks double up or cancel. Opposite polarity thins the low end directly, and filtering a branch also changes the phase relationship between the two. Run an unprocessed sum test first to confirm the paths are clean, then discuss compression. That order is the crux of the judgement.

## Method

First compare the two paths unprocessed at matched gain, then compress the branch with the original unchanged. Bring the branch up from silence and listen for raised sustain and background sound. Choose ratio, timing and any branch high-pass for the source; low-frequency filtering is not always needed and may change phase relationships. Raise the blend a little at a time and return to the full section to check that attacks remain and sustain thickens. If opening the branch pulls the background forward, the blend is too high or the compression too deep; if nothing changes, the routing may be wrong or the gains unmatched. Loudness matching runs through the whole process, otherwise louder is easily mistaken for denser.

## Executable steps

Make parallel compression a fixed routine. First, duplicate the source into a dry path and a compressed return, with neither processed. Second, match the two gains so their sum is neither obviously thicker nor thinner, and check delay compensation and polarity — flipping the branch polarity once is a useful test. Third, compress only the branch and leave the original alone; start with a high ratio and fast attack so the branch carries density. Fourth, bring the branch up from silence a little at a time, listening to how far sustain and background rise. Fifth, adjust ratio, attack and release for the source, adding a branch high-pass only if genuinely needed and watching its effect on phase. Sixth, bypass and compare in the full section at matched loudness, confirming attack and density together. Change one thing per step so the result is attributable.

## Concrete cases

Real material in the library lets you check three situations. A kit can be rendered, then dry and compressed returns built and compared for attack and sustain at matched output loudness: push the branch to zero first to confirm a clean sum, then blend it in gradually. A fixed drum loop is useful for comparing parallel ratios repeatedly: check delay compensation and loudness first, then switch between the same two bars so section differences do not colour the result. A choir offers dynamic practice; parallel compression changes relative levels rather than guaranteeing unchanged loud passages, so listen for whether the overall contour still makes sense rather than only whether quiet parts came up. These references provide playable scenarios, not compression settings to copy.

## What to listen for

Compare bypass and parallel versions in the full mix at matched loudness, checking attack, sustain and existing background sound. Solo the compressed path to locate pumping or distortion, then judge the blend. More level or more audible background is not automatically useful density. The drum material below can be duplicated into two paths in a DAW, with one compressed and blended back. Check latency compensation and compare attack, sustain and decay at matched loudness. Listen first for whether the attack is smoothed over, then whether sustain is steadier, and finally whether the decay closes naturally.

```audiolab
{"type":"instrument","gm":"Taiko Drum","synth":"perc","phrase":["C2","C2","G2","C2"],"label":"Drum material for parallel compression","label_en":"Drum material for parallel compression","hint":"Duplicate one drum recording in a DAW, compress one path and blend it back. Check latency compensation and compare attack, sustain and decay at matched loudness.","hint_en":"Duplicate one drum recording in a DAW, compress one path and blend it back. Check latency compensation and compare attack, sustain and decay at matched loudness."}
```

## Failure cases and troubleshooting

These situations recur in parallel compression. The left column is what you hear, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Attacks double up as soon as the branch opens | Delay between the two paths | Check plug-in delay compensation and time alignment |
| Low end thins and the drum loses weight | Branch polarity inverted | Flip branch polarity and repeat the unprocessed sum test |
| Background comes forward, attack no longer stands out | Blend too high | Pull the branch down and blend in smaller steps |
| High-pass makes it hollow and phasey | Branch filtering changed phase | Remove the high-pass and confirm it is really needed |
| Off and on only sound louder | Loudness not matched | Match overall loudness before judging density |
| Quiet parts rise and the dynamic contour collapses | Over-compression or a dynamic-sensitive source | Reduce branch compression or use serial compression instead |

## Common misconceptions

That parallel compression is parallel EQ; that more compressed signal is better; that every source suits the technique. Parallel EQ changes frequency content while parallel compression changes the sum of two time paths — they are not interchangeable. The crushed signal is only a source of density, and too much of it pushes the background forward first. Serial compression can preserve attacks too, so whether to go parallel depends on the source and the goal. Another trap is equating louder with denser: without a loudness-matched comparison, any claim about density is unreliable. Set those aside and parallel compression moves from a fixed recipe back to a conditional choice.

## Practice and acceptance criteria

Judge whether you can build a clean parallel chain on your own. One: state what parallel and serial compression each suit. Two: match gain with both paths unprocessed and check delay compensation and polarity. Three: bring the branch up from silence a little at a time and describe what happens to sustain and background. Four: decide whether a branch high-pass is needed and explain how it can affect phase. Five: bypass and compare in the full section at matched loudness, separating louder from denser. Six: name one source that does not suit parallel compression and justify using serial instead. Manage five of the six independently and the routine is ready for your own sessions; revisit the relevant section for the rest.

## Related entries

See also: [[glossary:compressor]], [[glossary:bus]], [[instrument:drum-kit]], [[period:contemporary]].
:::

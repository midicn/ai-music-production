---
id: mastering-chain-order
site: prod
cat: A8
title: 母带链顺序
title_en: Mastering Chain Order
summary: 每一级的位置，由它需要看见什么决定。
summary_en: Each stage earns its place by what it needs to see, not by habit or by the order in a preset.
level: core
tags: [母带, 信号流, 压缩, 限制]
tags_en: [mastering, signal flow, compression, limiting]
alias: [母带链, 母带顺序, 母带信号链, mastering chain, chain order]
links:
  - "[[glossary:limiter]]"
  - "[[glossary:compressor]]"
  - "[[glossary:true-peak]]"
  - "[[glossary:lufs]]"
instances:
  - groove-000007 | 慢速摇滚鼓循环，总线压缩与限制的先后在军鼓上最容易分辨
  - musicnet-000019 | 巴赫赋格的声部交织，均衡放在压缩前后的清晰度差别明显
  - mutopia-001411 | 萨蒂《裸体歌舞》很安静，链上任何一级过量都会先吃掉尾音
sources:
  - Bob Katz, Mastering Audio.
  - iZotope, Ozone 11 documentation, signal chain and module order.
  - ITU-R BS.1770-4, Algorithms to Measure Audio Programme Loudness and True-peak Level.
updated: 2026-12-18
order: 452
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能把一条混音在 DAW 里从头听到尾，也知道增益衰减表和峰值表各读什么。不需要先做完整母带，但至少要能把均衡、压缩、饱和、限制器按旁路状态逐个打开关闭。读完你应该能回答四个问题：为什么修正型处理要在音调处理之前；音色均衡放在压缩前后分别让压缩器对什么反应；为什么饱和必须早于限制器；抖动为什么固定在链尾。更重要的是，你要能在同一条混音上做出可重复的旁通对照，把顺序的影响与参数的影响分开，而不是换一首歌凭印象判断。

## 顺序由依赖决定

先限制再均衡，等于让限制器替一个还没修好的音色做决定。母带链的顺序由依赖关系决定，不由习惯决定。

修正型处理放在前面，因为它要看见原始问题：隆隆声、共振和频段堆积在原始电平上最清楚，一旦先被限制器压平，再回头切就只能在已经被改过的频谱上猜。音色调整放在动态处理之前或之后，取决于你想让压缩器对哪一种频谱反应——把宽搁架放在压缩之前，压缩器会对抬起来的那一段更敏感；放在之后，则先统一起伏再改音色，二者不是等价操作。饱和对电平敏感，放在限制器之前，才不会把已经压平的峰再削一次。抖动只在降位深时出现，位置固定在链尾，中间任何一级都会把它的噪声整形抹掉。

顺序的本质是依赖关系：后一级只能看见前一级交出来的信号。把需要原始信息的处理往后挪，它看见的就是被改过的版本；把对电平敏感的处理放到限制器之后，它面对的已经是被削掉峰的版本。这不是审美偏好，而是信号处理链里可以核查的事实。

## 一条可复用的链

下面这条链适合一条已经平衡好的立体声混音，作为起点而不是处方。每一步都有明确的复核点，复核点不过就回到该步，不要靠后一级掩盖。

| 顺序 | 环节 | 目的 | 复核点 |
|---|---|---|---|
| 1 | 修正均衡 | 去隆隆、收共振 | 低频变紧还是变薄 |
| 2 | 总线压缩 | 统一起伏 | 起音是否还在 |
| 3 | 音色均衡 | 宽搁架微调 | 中频是否塌陷 |
| 4 | 饱和 | 圆峰值、加密度 | 高频是否起沙 |
| 5 | 限制器 | 守住 ceiling | 释放是否抽吸 |
| 6 | 抖动 | 降位深 | 只在 16 bit 时 |

第一次跑这条链时，把所有环节都旁路，只打开修正均衡，记录低频是否变紧而不是变薄；然后逐级加入，每加一级就在同一响度下做一次旁通切换。表中第六步只在导出 16 位时需要执行，24 位交付通常跳过。

## 哪些情况要换顺序

线性相位均衡延迟大，放在限制器前会让前视判断失准，可以移到链首，再用延迟补偿把它接回时间轴。多段压缩若只为修低频，放在宽频压缩之前更清楚，因为先分频段再控峰，不会让全频压缩先动到中频。削波器替代限制器时，ceiling 要留得更低，后级不能再推；削波产生的谐波要在目标码率下试听确认。并行压缩与主链之间要对齐延迟，否则低频先被挖空，听起来像动态变好，实际上是频段相消。

还有一种常见调整：如果母带只差整体电平而频谱与动态都不用动，可以只用限制器与增益，把均衡与压缩整段跳过。链越长，引入误差的机会越多，这不是偷懒，而是减少可核查的变量。

## 耳朵要抓的点

每次只改一级，用同一响度对比。听鼓的起音、贝斯的持续、人声的齿音，以及最静处是否还在。在一段已经稳定的混音上，限制器先推 1–3 dB 就够了，先注意释放是否跟着底鼓抽吸，再听高频有没有砂纸感；如果需要更多响度，应回到混音或分段自动化，而不是继续推限制器。这里的 1–3 dB 是观察起点，不是任何素材的承诺值。

```audiolab
{"type":"instrument","gm":"Brass Section","synth":"brass","phrase":["C3","E3","G3","C4","G3","E3"],"label":"铜管齐奏，听链尾的峰值","label_en":"A brass tutti, listen at the end of the chain","hint":"先听齐奏的起音，再想压缩与限制先后调换后，哪一遍更早变硬","hint_en":"Hear the attack, then ask which order of compression and limiting hardens it sooner"}
```

这个音源只给铜管齐奏的合成参照，不会替你切换压缩与限制的先后。真正能验证顺序差别的做法只有一种：固定同一条混音和同样的参数设置，只交换两级的顺序，各自渲染一份，匹配响度后比较起音变硬的时间点。

## 顺序救不了的事

混音里的频段冲突不会因为母带链顺序正确而消失。压缩过量后，把限制器往后挪只会让抽吸更明显，因为抽吸来自释放时间而不是位置。限制器之后再抖动，噪声整形的效果会被下一级抹掉，所以抖动必须最后。两级限制串联，第二级通常只在替第一级收拾释放；若第二级有明显动作，先检查第一级的释放是否设得太短。

顺序也无法把一首混音的声部平衡重新做一遍。如果低频掩掉了人声，先在混音里处理；母带链上的任何均衡都只是全局修改，会同时改变所有声部。

```image
{"src":"assets/images/prod-mastering-chain-order.svg","alt":"母带链顺序的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Mastering Chain Order: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条混音，保存只读副本，所有对照都在这条音频上做，不要中途换曲。
2. 先全部旁路，记录峰值、响度大致位置与最弱段落，确认没有削波。
3. 按表中顺序逐级接入，每次只打开一级，做一次旁通对照，写下具体变化。
4. 修正均衡之后检查低频是否变紧；总线压缩之后检查音头是否还在；音色均衡之后检查中频是否塌陷。
5. 饱和放在限制器之前，先低剂量试听高频是否起沙，再决定要不要保留。
6. 限制器 ceiling 按下游交付要求设定，以 16 位发行为例可留约 1 dBTP 余量，先只推 1–3 dB，检查释放是否抽吸。
7. 只有确认要降到位深时才在最后接抖动；导出后再测一次真峰值，并试听有损转码结果。

## 具体案例

设想一条慢速摇滚鼓循环，军鼓起音在加限制器后变硬。可核查的做法是：固定这条循环，保持增益与参数不变，只交换总线压缩与限制器的先后，各自渲染一份，匹配响度后盲听，看哪一份先出现起音变硬。这个测试验证的是顺序，不是某个插件的名字。

第二个场景是一段织体密集的赋格，均衡放在压缩前后清晰度不同。做法是把同一段导出两版，一版先均衡后压缩，一版先压缩后均衡，在相同响度下比较声部是否还能分开。如果两版差别很小，说明这段素材不需要为顺序纠结，直接选用更简单的那条链。

第三个场景是安静的钢琴独奏，链上任何一级过量都会先吃掉尾音。做法是逐级旁路，听尾音在哪一级之后开始变短；找到那一级后只调它的参数，不要回头动其他级。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 低频变薄而不是变紧 | 修正均衡 | 切得太多或太宽 | 缩小切除范围，做旁通对照 |
| 音头变软、鼓没力 | 总线压缩的启动 | 启动过短，压掉音头 | 放长启动并重做同素材对照 |
| 中频塌陷、人声后退 | 音色均衡 | 宽搁架抬高低两头 | 回落搁架量，单听中频 |
| 高频起沙 | 饱和 | 剂量过高或放在限制器后 | 降低剂量并确认在限制器前 |
| 释放随底鼓抽吸 | 限制器释放 | 释放过短或推得过多 | 放长释放，先退回 1–3 dB |
| 16 位弱音有沙声 | 抖动位置 | 抖动后还有处理级 | 把抖动移到链尾重导 |
| 两级限制都在动 | 串联限制 | 第一级释放太短 | 先修第一级，再决定是否保留第二级 |

排查顺序建议固定为：电平错觉、修正均衡、压缩、音色均衡、饱和、限制、抖动。先用旁通排除响度错觉，再逐级往前找，不要一次改两级。

## 练习与验收标准

练习一：在同一条鼓循环上交换压缩与限制的先后，匹配响度后让别人盲听，看能否指出哪一份先变硬。验收标准是你能说出判断依据来自这次对照，而不是来自插件名称。

练习二：用一条织体密集的短段，做先均衡后压缩与先压缩后均衡两版，并记录每版的复核点结果。验收标准是你能指出哪一版声部更清楚，并说明是压缩器的反应频谱变了还是音色被改了。

练习三：导出一份 16 位版本，把抖动分别放在链尾和限制器之前，比较弱奏尾音。验收标准是只有链尾那版噪声整形保留下来，且真峰值没有超限。

完成这三步后，你应该能从全旁路状态出发，用一条固定混音搭出可解释的链。做不到时，回到排查表按顺序重来，不要继续叠加环节。

## 相关条目

进一步对照：[[glossary:limiter]]、[[glossary:compressor]]、[[glossary:true-peak]]、[[glossary:lufs]]。
:::

::: en

```image
{"src":"assets/images/prod-mastering-chain-order-en.svg","alt":"母带链顺序的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Mastering Chain Order: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can listen to a stereo mix from start to finish in a DAW and know what a gain-reduction meter and a peak meter each read. You do not need a finished master first, but you should be able to open and bypass EQ, compression, saturation and limiting one at a time. By the end you should answer four questions: why corrective work precedes tone shaping; what spectrum the compressor reacts to when tonal EQ sits before or after it; why saturation must come before the limiter; and why dither belongs at the very end. More importantly, you should be able to make a repeatable bypass comparison on one mix, separating the effect of order from the effect of settings instead of switching songs and trusting memory.

## Order follows dependency

Limiting before EQ asks the limiter to decide the tone of a mix that is not fixed yet. Chain order follows dependencies, not habit.

Corrective work goes first because it has to see the original problem. Rumble, resonances and frequency build-up are clearest at the original level; once a limiter has flattened them, any later cut works on a spectrum that has already been changed. Tone shaping sits before or after dynamics depending on which spectrum you want the compressor to react to. A wide shelf before compression makes the compressor more sensitive to the lifted band; after compression, the movement is unified first and the tone is changed afterwards. These are not equivalent operations. Saturation is level-sensitive, so it belongs before the limiter, where it cannot shave an already flattened peak. Dither appears only when bit depth drops, fixed at the end, because any later stage erases its noise shaping.

Order is really about dependency: each stage only sees what the previous one hands it. Move a stage that needs original information later and it sees an altered version; put a level-sensitive stage after the limiter and it faces peaks that have already been clipped. This is not taste but a checkable property of a signal chain.

## A chain worth reusing

The chain below suits an already balanced stereo mix. Treat it as a starting point rather than a prescription. Each step has a check point; if the check fails, return to that step instead of hiding the problem downstream.

| Step | Stage | Purpose | What to check |
|---|---|---|---|
| 1 | Corrective EQ | Remove rumble, tame resonances | Low end tighter or thinner |
| 2 | Bus compression | Unify the movement | Attack still present |
| 3 | Tonal EQ | Gentle wide shelves | Mids not hollowed |
| 4 | Saturation | Round peaks, add density | Highs not gritty |
| 5 | Limiter | Hold the ceiling | Release not pumping |
| 6 | Dither | Reduce bit depth | Only at 16 bit |

On a first pass, bypass everything, open only the corrective EQ and note whether the low end gets tighter rather than thinner. Then add one stage at a time, making a bypass comparison at matched loudness each time. Step six is needed only for a 16-bit export; a 24-bit delivery normally skips it.

## When the order changes

Linear-phase EQ adds latency, and ahead of a limiter it can mislead lookahead, so it may move to the front and be realigned with delay compensation. Multiband compression used only for the low end reads more clearly before wideband compression, because splitting first keeps the full-band compressor away from the midrange. When a clipper replaces the limiter, set its ceiling lower, since nothing downstream can push again, and audition the added harmonics at the target bitrate. Align the delay between parallel and main paths, or the low end cancels first: what sounds like better dynamics is actually phase cancellation in the bass.

Another common adjustment is to skip whole stages. If a master only needs overall level and neither spectrum nor dynamics need work, use just gain and limiting. A longer chain offers more chances to introduce error; keeping it short reduces the number of variables you can check.

## What the ear should catch

Change one stage at a time and compare at matched loudness. Listen to the kick attack, the sustain of the bass, vocal sibilance, and whether the quietest passage still exists. On a mix that is already stable, 1–3 dB of limiting is often enough to observe: first check whether the release pumps with the kick, then listen for a sandy edge on the highs. If more loudness is needed, go back to the mix or use section automation rather than pushing the limiter further. The 1–3 dB is an observation starting point, not a promise about any material.

```audiolab
{"type": "instrument", "gm": "Brass Section", "synth": "brass", "phrase": ["C3", "E3", "G3", "C4", "G3", "E3"], "label": "A brass tutti, listen at the end of the chain", "label_en": "A brass tutti, listen at the end of the chain", "hint": "先听齐奏的起音，再想压缩与限制先后调换后，哪一遍更早变硬", "hint_en": "Hear the attack, then ask which order of compression and limiting hardens it sooner"}
```

This source only plays a synthesised brass tutti and will not swap the order for you. There is one way to verify an order difference: hold the mix and every setting fixed, exchange the two stages, render both versions, match loudness, and compare when the attack begins to harden.

## What order cannot fix

Frequency clashes in the mix do not vanish because the chain is in the right order. Once compression is excessive, moving the limiter later only makes the pumping clearer, because pumping comes from release time rather than position. Dither followed by another stage loses its noise shaping, so dither must be last. With two limiters in series, the second usually just cleans up the release of the first; if it works hard, check the first limiter's release before deciding to keep the second.

Order also cannot redo the balance between parts. If the low end masks the vocal, fix that in the mix. Any EQ on the master chain is a global change and moves every part at once.

## Actionable steps

1. Pin one mix, keep a read-only copy, and do every comparison on that audio. Do not change songs midway.
2. Bypass everything first. Note the peak, the approximate loudness and the quietest passage, and confirm there is no clipping.
3. Add stages in the table's order, one at a time. Make a bypass comparison after each and write down what actually changed.
4. After corrective EQ, check that the low end is tighter; after bus compression, that the attack survives; after tonal EQ, that the mids have not hollowed out.
5. Place saturation before the limiter. Try a low dose first, listen for grit on the highs, then decide whether to keep it.
6. Set the limiter ceiling from the downstream delivery requirement. For a 16-bit release, roughly 1 dBTP of margin is a working starting point; push only 1–3 dB at first and check for release pumping.
7. Add dither at the very end only if a bit-depth reduction is actually required. After export, measure true peak again and audition a lossy encode.

## A concrete case

Take a slow rock drum loop whose snare attack hardens once the limiter is engaged. A checkable approach: hold that loop and every setting fixed, exchange only the order of bus compression and limiting, render both versions, match loudness and listen blind to see which hardens the attack first. This tests order, not the name of a plugin.

A second case is a dense fugue where EQ before or after compression changes clarity. Export two versions of the same passage, one EQ-then-compress and one compress-then-EQ, and compare at equal loudness to see whether the parts still separate. If the difference is small, this material does not need the extra decision; use the simpler chain.

A third case is a quiet piano piece where any overdone stage eats the tail first. Bypass stages one by one and hear after which stage the tail starts to shorten. Once found, adjust only that stage's settings and leave the others alone.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Low end thins instead of tightening | Corrective EQ | Too much cut, or too wide | Narrow the cut and repeat the bypass test |
| Attack softens, drum loses force | Bus compressor attack | Attack too short, flattening the transient | Lengthen attack and redo the same-material comparison |
| Mids hollow out, vocal falls back | Tonal EQ | Wide shelves lifting both ends | Pull the shelves back and listen to the mids alone |
| Highs turn gritty | Saturation | Dose too high, or placed after the limiter | Reduce the dose and confirm it sits before the limiter |
| Release pumps with the kick | Limiter release | Release too short, or too much pushed | Lengthen release and step back to 1–3 dB |
| Soft 16-bit notes sound gritty | Dither position | Another stage follows the dither | Move dither to the end of the chain and re-export |
| Both limiters are working | Series limiting | First release set too short | Fix the first stage, then decide whether the second stays |

Keep the checking order fixed: level illusion, corrective EQ, compression, tonal EQ, saturation, limiting, dither. Rule out loudness illusion with bypass first, then work forward one stage at a time, never changing two at once.

## Exercises and acceptance

Exercise one: on one drum loop, exchange the order of compression and limiting, match loudness and ask someone to listen blind and say which hardens first. You pass when you can name that comparison as the basis of your judgement rather than a plugin name.

Exercise two: on one dense passage, produce EQ-then-compress and compress-then-EQ versions and record the check-point result for each. You pass when you can say which keeps the parts more separate and whether the change came from the compressor's reactive spectrum or from the tone move itself.

Exercise three: export a 16-bit version with dither at the end and another with dither before the limiter, then compare the soft decay. You pass when only the end-of-chain version keeps its noise shaping and the true peak stays within the target.

After these three, you should be able to start from full bypass and build an explainable chain on one fixed mix. If you cannot, go back to the check table in order instead of stacking more stages.

## Related entries

See also: [[glossary:limiter]], [[glossary:compressor]], [[glossary:true-peak]], [[glossary:lufs]].
:::

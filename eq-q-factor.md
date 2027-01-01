---
id: eq-q-factor
site: prod
cat: A7
title: EQ 的 Q 值
title_en: The Q of an EQ
summary: Q 值决定提升的宽窄，同一条曲线会因它变成两种听感。
summary_en: Q sets how wide a boost or cut reaches, and the same curve can sound like two different moves.
level: standard
tags: [效果器, 均衡, Q 值, 听感]
tags_en: [effects, equalization, q factor, listening]
alias: [Q 值, 品质因数, 带宽, 钟形滤波, q factor, bandwidth]
links:
  - "[[glossary:eq]]"
  - "[[instrument:piano]]"
  - "[[instrument:voice]]"
instances:
  - thesession-000000 | 提琴旋律的音身共鸣集中，窄 Q 扫过时最容易听出音高感
  - giantmidi-000000 | 钢琴低音区有多个接近的共鸣峰，宽窄 Q 的差别很清楚
  - mutopia-000546 | 女声与钢琴同时出现，窄 Q 会先抓住某一个元音
sources:
  - Bristow-Johnson, Cookbook Formulae for Audio EQ Biquad Filter Coefficients.
  - Udo Zölzer, DAFX.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能在 DAW 里找到一段钟形滤波，知道中心频率、增益和 Q 各自的输入位置，也做过至少一次推子提升而不只是拖动预设。不需要先学滤波器数学，但要知道 −3 dB 点是什么意思：它是增益下降到峰值一半的位置，带宽就按这两点之间的距离算。读完你应该能解释为什么同一中心频率、同一提升量，只改 Q 会从整段变厚变成某个音高在叫；也能在一条素材上分别指出宽 Q 和窄 Q 适用的场合，而不是把 Q 当成越高越精确的旋钮。

## 要解决的事

提升同一个频点，Q 值一变，声音就从整段变厚变成某个音高在叫。Q 不决定提升多少，它决定这个提升占多宽。

这也是 Q 最容易被误用的地方：很多人先决定要提 3 dB，再去挑 Q，结果窄 Q 把 3 dB 集中成一个刺耳的音高，宽 Q 又把 3 dB 摊成一层几乎听不出的垫子。真正要先决定的是你想影响多宽的一段频谱，然后才让 Q 去实现这个宽度。

## 工作方式

Q 是中心频率与带宽之比，带宽按 −3 dB 点计算。Q 越高，受影响的频段越窄，相位变化也越集中在中心附近。钟形滤波的 Q 与增益共同决定曲线，增益大时窄 Q 更容易出现振铃。搁架式的 Q 则改变转折的陡峭程度，而不是选出一个频点。

换一种说法：中心频率决定曲线落在哪里，增益决定峰值有多高，Q 决定两侧掉得有多快。三者独立，但听感上会互相放大——窄 Q 配大增益，等于把很窄的一段猛地抬起来，时域上就会出现拖尾的振铃；宽 Q 配同样增益，因为摊得开，反而听不出峰在哪。

## 旋钮与耳朵

宽 Q 约 0.5–1，适合给整体加厚；2–4 用于处理具体的共鸣；高于 8 只适合找啸叫或做很窄的衰减。窄提升会带出类似音高的音色，宽提升更像换了一层垫子。扫频时先用高 Q 找到问题，再放宽度决定要带走多少。这些数字都是起点，不是跨素材通用的处方。

扫频的顺序值得固定下来：先把增益设成一个明显的量，Q 放在偏窄处，让中心频率缓慢移动，听哪个位置出现最刺耳或最发闷的响应；找到之后再收窄增益到需要的量，最后把 Q 放宽到刚好覆盖问题而不过度。反过来做——一上来就用宽 Q 大范围扫——往往只能听出整体变亮变暗，定位不到具体频率。

## 耳朵要抓的点

在提琴或人声上从 200 Hz 扫到 800 Hz，保持提升量不变，只改 Q。窄 Q 经过某个频率时会突然呜一下，宽 Q 则让整段都变厚。换到钢琴低音区，窄 Q 的振铃更容易听成额外的嗡声。

```audiolab
{"type":"instrument","gm":"Fiddle","synth":"bowed","phrase":["G3","D4","A4","E4"],"label":"提琴上的窄 Q 扫频","label_en":"A narrow Q sweep on fiddle","hint":"先听干声，再把 Q 从宽收到窄，注意音身共鸣的变化","hint_en":"Hear it dry, then narrow Q for body resonance"}
```

这个音源只提供提琴短句，没有加载 EQ，也不会替你改变 Q。要听到扫频差别，只能在 DAW 里对同一段音频设置不同的 Q 值，并匹配处理前后的整体电平。

## 容易弄错的

以为 Q 越高越精确就越好；以为 Q 只影响宽度、不影响相位；以为窄衰减没有副作用。

窄衰减的副作用常被忽略：它会让被切掉频率附近的相位变化挤在一起，在时域上留下振铃，听起来像额外多出一条尾音。搁架式的 Q 也不是用来选频点的——它只决定转折有多陡，把它当钟形扫频用，往往会扫出一整片而不是一个点。

```image
{"src":"assets/images/prod-eq-q-factor.svg","alt":"EQ 的 Q 值的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Q of an EQ: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条素材并复制出旁通参照。先用干声听一遍，记住它本来的厚度和共鸣位置。
2. 把增益设成一个明显但不夸张的量作为起点，例如几个 dB；Q 先放在偏窄位置，例如 4 到 8 之间。
3. 只移动中心频率，范围先按 200 Hz 到 800 Hz 走一遍，记下哪个位置出现最突出的响应。这一步只找位置，不调增益。
4. 停在那个频率，保持增益不变，把 Q 从窄到宽来回扫。记录窄 Q 时听到的是某个音高在叫，宽 Q 时听到的是整段变厚。
5. 把增益收到实际需要的量，再把 Q 放宽到刚好覆盖问题。每改一次都做旁通对照并匹配响度。
6. 如果目标是衰减，重复第 2 到第 5 步，但重点检查窄切之后尾音有没有变长；必要时换用更宽的 Q。

## 具体案例

场景一：一条提琴旋律，你怀疑某几个音的音身共鸣过强。可核查的做法是先用偏窄 Q 在 200 Hz 到 800 Hz 扫过，找出让那几个音突然呜一下的中心频率；然后只在该频率做小幅衰减，把 Q 放宽到不影响相邻音的程度，最后用旁通对照确认共鸣被压住而整段厚度还在。

场景二：女声与钢琴同时出现，你想给女声加一点厚度而不动钢琴。这时宽 Q 的低幅提升更合适，因为窄 Q 会先抓住某一个元音，让某几个字听起来像被单独挑出来。判断依据不是频谱图上的曲线好看，而是换到另一句歌词时，是否还只有同一个元音被挑出来。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 提升后某个音一直在叫 | Q 与增益的组合 | 窄 Q 配大增益，把能量集中到一个音高 | 降低增益或放宽 Q，做同素材对照 |
| 扫了半天只听出整体变亮 | 扫频方式 | 一开始就用宽 Q，定位不到具体频率 | 先收窄 Q 找位置，再放宽 |
| 切完之后多出一条尾音 | 窄衰减的相位与振铃 | Q 过高且切得过深 | 放宽 Q 或减小衰减量 |
| 搁架调了却没选中频点 | 滤波器类型 | 搁架的 Q 只改转折陡峭程度 | 想选频点就换钟形滤波 |
| 人声某个元音被挑出来 | 窄 Q 与元音共振 | 窄提升正好压在共振峰上 | 放宽 Q，或把中心频率移开 |

Q 的排查顺序建议为：先确认滤波器类型，再确认增益量，最后才动 Q。把 Q 当成第一位要调的旋钮，是大多数误用的起点。

## 练习与验收标准

练习一：在同一段提琴上，用同一中心频率和同一增益，分别做宽松 Q 与极窄 Q 两个版本，匹配响度后切换。验收标准是你能说出哪一个听起来是整段变厚、哪一个是某个音高在叫，并说明判断来自哪一次对照。

练习二：只靠 Q 把同一个共鸣从可闻变成不可闻，记下中心频率、增益和 Q 三个值。验收标准是相邻音的厚度基本不变，且你能解释为什么中心频率没有跟着改。

练习三：在一个窄切版本上找出尾音是否变长，再用宽 Q 重做一次。验收标准是你能区分幅度切削和时域振铃，不把后者当成前者导致的音质改善。

完成这三步后，面对新的素材你应该先问要影响多宽的一段频谱，再决定 Q 的数值。如果第一反应仍是越高越精确，回到排查表从滤波器类型重新走一遍。

## 相关条目

进一步对照：[[glossary:eq]]、[[instrument:piano]]、[[instrument:voice]]。
:::

::: en

```image
{"src":"assets/images/prod-eq-q-factor-en.svg","alt":"EQ 的 Q 值的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Q of an EQ: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can find a bell filter in your DAW, know where centre frequency, gain and Q are entered, and have pushed up a band at least once rather than only loading presets. You need no filter mathematics, but you should know what the minus 3 dB points mean: where the response falls to half the peak level, with bandwidth measured between them. By the end you should explain why the same centre frequency and the same boost can turn from a thicker range into one pitch calling out when only Q changes. You should also name which material suits a wide Q and which suits a narrow one, rather than treating Q as a control that is better the higher it goes.

## The problem to solve

Lift one frequency and change only Q, and the result moves from a thicker range to one pitch calling out. Q sets how much spectrum the boost occupies, not how much boost there is.

That is where Q is most often misused. People decide on 3 dB first and then pick a Q, only to find a narrow setting turns 3 dB into a piercing pitch while a wide setting spreads the same 3 dB into a layer that is barely audible. The first decision is how wide a stretch of spectrum you want to affect; Q then delivers that width.

## The working principle

Q is the centre frequency divided by the bandwidth, measured between the minus 3 dB points. A higher Q narrows the band and concentrates the phase shift near the centre. On a bell filter, Q and gain shape the curve together, and a narrow high gain rings more. On a shelf, Q changes how abrupt the transition is, not which frequency is chosen.

Put another way: centre frequency decides where the curve sits, gain decides how high the peak is, and Q decides how quickly the sides fall away. They are independent controls, but in listening they multiply each other. A narrow Q with large gain lifts a tiny slice hard, and the time domain grows a tail. The same gain spread wide becomes a bump you cannot locate.

## Knobs and ears

A wide Q near 0.5 to 1 thickens a range. Values from 2 to 4 address a specific resonance. Above 8 suits hunting a whistle. A narrow boost adds a pitch-like character; a wide one feels like another layer. Sweep to find the problem, then widen to decide how much to remove. These figures are starting points, not prescriptions across material.

Fix the sweep order. Set an obvious gain, put Q on the narrow side, move the centre slowly and note where the harshest or most boxy response appears. Once you have the location, bring gain down to the amount you actually need, then widen Q until it covers the problem without spilling over. Starting with a wide Q and sweeping broadly usually only tells you the whole thing got brighter or duller; it will not locate anything.

## What the ear should catch

Sweep a violin or voice from 200 Hz to 800 Hz, keep the boost fixed and change only Q. A narrow setting hums suddenly as it crosses one frequency; a wide one thickens the passage. On low piano notes, narrow ringing sounds like an extra drone.

```audiolab
{"type": "instrument", "gm": "Fiddle", "synth": "bowed", "phrase": ["G3", "D4", "A4", "E4"], "label": "A narrow Q sweep on fiddle", "label_en": "A narrow Q sweep on fiddle", "hint": "先听干声，再把 Q 从宽收到窄，注意音身共鸣的变化", "hint_en": "Hear it dry, then narrow Q for body resonance"}
```

This source only plays a fiddle phrase. It does not load an EQ and will not change Q for you. To hear a sweep difference, set different Q values on one passage in the DAW and match overall level before and after.

## Easy to get wrong

That a higher Q is always better; that Q changes width but not phase; that a narrow cut has no side effects.

The side effects of a narrow cut are easy to miss: phase change crowds around the cut frequency and the time domain grows a ring, which can sound like an extra tail. Shelf Q is another trap — it only sets how steep the turn is, not which frequency is chosen. Using it as a bell sweep tends to move a whole shelf rather than one point.

## Actionable steps

1. Pin one piece of material, duplicate it and keep a bypass copy. Listen dry first and note its thickness and where resonances sit.
2. Set gain to an obvious but moderate amount as a starting point, a few dB, and put Q on the narrow side, say between 4 and 8.
3. Move only the centre frequency across roughly 200 Hz to 800 Hz and note where the most prominent response occurs. Do not touch gain here.
4. Stop at that frequency, hold gain steady and sweep Q from narrow to wide. Note when it sounds like one pitch calling out and when it sounds like a thicker range.
5. Bring gain down to the amount you actually need, then widen Q until it just covers the problem. Make a bypass comparison and match loudness after each change.
6. If the goal is a cut, repeat steps two to five but watch whether a tail appears after a narrow cut. Widen Q if it does.

## A concrete case

Case one: a fiddle line where a few notes sound boxy. A checkable approach is to sweep with a narrow Q from 200 Hz to 800 Hz and find the centre where those notes suddenly hum. Cut slightly at that frequency alone, widen Q until neighbouring notes are unaffected, then use bypass to confirm the boxiness is gone and the body remains.

Case two: voice and piano together, where you want thickness on the voice without touching the piano. A low-level wide boost suits this, because a narrow one will grab a single vowel and make certain words stick out. The test is not how the curve looks; it is whether another line of lyrics still pulls out the same vowel.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| One pitch keeps calling out after a boost | Q and gain together | Narrow Q with large gain concentrates energy on one pitch | Reduce gain or widen Q on the same material |
| Sweeping only changes overall brightness | Sweep method | A wide Q from the start locates nothing | Narrow Q to find the spot, then widen |
| A tail appears after a cut | Phase and ring from a narrow cut | Q too high and cut too deep | Widen Q or reduce the cut |
| A shelf will not select a frequency | Filter type | Shelf Q only changes the steepness of the turn | Switch to a bell filter to select a point |
| One vowel is pulled out on voice | Narrow Q on a formant | Narrow boost sits on a resonance | Widen Q or move the centre away |

Check the filter type first, then gain, and only then Q. Reaching for Q first is the start of most misuse.

## Exercises and acceptance

Exercise one: on one fiddle passage, use the same centre and the same gain for a wide-Q and a very narrow-Q version, match loudness and switch between them. You pass when you can say which sounds like a thicker range and which like one pitch calling out, and name the comparison it came from.

Exercise two: use Q alone to make one resonance audible and then inaudible, and record centre frequency, gain and Q. You pass when neighbouring notes keep their thickness and you can explain why the centre did not move.

Exercise three: on a narrow cut, find out whether the tail grew longer, then redo it with a wider Q. You pass when you can separate amplitude cutting from time-domain ringing and do not call the latter an improvement in tone.

With these done, a new piece of material should first prompt the question of how wide a stretch you want to affect, and only then a Q value. If your first thought is still that higher is more precise, go back to the check table and start from filter type.

## Related entries

See also: [[glossary:eq]], [[instrument:piano]], [[instrument:voice]].
:::

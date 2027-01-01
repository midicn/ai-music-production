---
id: reverb-width
site: prod
cat: A7
title: 混响宽度
title_en: Reverb Width
summary: 宽度来自左右尾巴的不相关，而不是把湿声推满。
summary_en: Width comes from decorrelated reverb tails, not from pushing the wet control higher.
level: standard
tags: [效果器, 混响, 宽度, 单声道]
tags_en: [effects, reverb, width, mono]
alias: [混响宽度, 空间宽度, 立体声混响, reverb width, stereo reverb]
links:
  - "[[glossary:reverb]]"
  - "[[glossary:stereo-technique]]"
  - "[[glossary:mid-side]]"
instances:
  - cyberhymnal-006346 | 管风琴赞美诗尾巴长，适合听左右两路是否真的分开
  - pdmx-000070 | 巴伯《弦乐慢板》持续音多，宽与厚的差别容易分辨
  - m21-000602 | 合唱声部横向铺开，适合检查加宽后中央是否变空
sources:
  - Michael Vorländer, Auralization.
  - Kendall, The Decorrelation of Audio Signals and Its Impact on Spatial Imagery, Computer Music Journal.
  - Valhalla DSP, ValhallaVintageVerb user manual.
updated: 2026-12-18
order: 444
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能听出立体声与单声道的区别，也能在混响插件里找到宽度、扩散、预延迟这些旋钮，并在 DAW 里按一下单声道按钮。不需要先学信号处理，但要知道左右两路完全相同与左右两路互不相关，听感完全不同。读完你应该能说明：为什么把宽度推到最大，人声反而退成一条细线；四种加宽手段分别拿到什么"宽"；以及在一段持续和弦上，靠什么对照判断左右尾巴是否真的分开、单声道折叠后宽度是否只剩音量变化。

把混响宽度推到最大，人声反而退成一条细线。宽度不来自湿声多少，而来自左右两路尾巴有多不相关。

## 相关性决定宽度

左右完全相同的混响叠在中间，听感就是单声道。早期反射的到达时间与方向不同，扩散网络给出不同的尾音，缓慢调制让两路持续错开，宽度才出现。很多宽度旋钮做的只是改变侧声道比例，并没有增加新的反射。

把宽度理解成"湿声推满"是最常见的错误。左右尾巴若完全一致，相加后只剩中间的一条，声音既窄又单薄；真正的宽度来自两路尾巴的不相关——早期反射在不同时间、不同方向到达，扩散网络给出不同的尾音图样，缓慢调制让两路持续错开、不再重合。很多插件的宽度旋钮只是改变侧声道的比例，并没有制造新的反射，所以把旋钮推到底只是在放大已有的相关或失真。理解这一点，才能把"宽度"从音量问题重新定义为"相关性问题"。

## 四种加宽手段

不同手段拿到的宽不是同一种宽。

| 手段 | 做法 | 听感 | 单声道折叠 |
|---|---|---|---|
| 早期反射错开 | 左右使用不同反射图案 | 边缘清楚 | 部分抵消 |
| 扩散与调制 | 提高扩散，加轻微调制 | 尾巴变厚 | 基本保留 |
| 预延迟分离 | 左右预延迟差 5–15 ms | 空间更深 | 产生梳状滤波 |
| 只加宽中高频 | 侧声道高通后提升 | 空气感 | 低频不受影响 |

这张表的关键在最后一列：四种手段在单声道折叠后的表现不同。早期反射错开会带来清楚的空间边缘，但折叠时部分抵消；扩散与调制让尾巴变厚，折叠后基本保留；左右预延迟差五到十五毫秒能加深空间，却容易产生梳状滤波；只加宽中高频则让低频不受影响。这些数字是起点示例，不是固定处方。选哪种手段，取决于你要的是边缘、厚度、深度还是空气感，也取决于作品是否会以单声道播放。

## 低频为什么留在中间

低频波长长，侧声道内容在单声道折叠时会抵消。把侧声道在 120–200 Hz 以下高通，低频回到中间，宽度留给镲片、弦乐与混响尾部。鼓组与贝斯的低频最怕这种抵消，手机扬声器一放就少一半。

低频留在中间不是审美偏好，而是物理与兼容性的共同要求。低频波长长，侧声道里的低频内容在折叠成单声道时会互相抵消，手机扬声器或公共广播只剩中声道时，这部分能量就消失了。把侧声道在一百二十到二百赫兹以下高通，低频回到中央，宽度让给镲片、弦乐与混响尾部。这个切点是起点示例，要按素材听。鼓组与贝斯尤其怕这种抵消，手机外放时少掉的低频往往正是它们。

## 耳朵要抓的点

先听干声，再加混响，比较左右是否真的分开。按单声道按钮，听宽度是否只剩音量变化。把宽度从 0 推到 100，注意中央人声是否后退，尾巴是否盖住下一个字。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["A3","C4","E4","A4"],"label":"持续和弦，听左右尾巴","label_en":"A sustained chord, listen for the two tails","hint":"先听合奏的宽度，再想左右尾巴若完全相同，宽度会塌到哪里","hint_en":"Hear the width first, then imagine where it collapses if both tails are identical"}
```

这段持续和弦只提供听辨素材，没有加载混响。要核查宽度，必须在 DAW 里给同一干声加混响，做宽度 0、中间值、最大三版，再分别按单声道按钮：若折叠后宽度只剩音量变化，说明两路尾巴高度相关，加宽没有制造新的反射。只在立体声下听"宽不宽"，无法判断相关性。

## 什么时候不该加宽

单声道为主的场合不加，俱乐部、手机外放与公共广播都只听到中声道。已经很宽的铺底再加宽，只会让中间空掉。长尾混响加宽后，下一乐句的起音会被前一句的尾巴遮住。相关性表长期偏向负值，说明问题在录音或声像，不在宽度旋钮。

不加宽的情况值得单独记住：单声道为主的场合，俱乐部、手机外放与公共广播都只听到中声道，加宽等于白做。已经很宽的铺底再加宽，只会让中央空掉。长尾混响加宽后，下一乐句的起音会被前一句尾巴遮住。相关性表长期偏向负值，说明问题出在录音或声像，去调宽度旋钮是找错了地方。把"什么时候不加"和"怎么加"一起记住，宽度才不会成为万能旋钮。

```image
{"src":"assets/images/prod-reverb-width.svg","alt":"混响宽度的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Reverb Width: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一段持续和弦，保留干声旁通，先在混响里确认左右两路输出不是同一份复制。
2. 做宽度 0、中间值、最大三版，匹配湿声电平后比较中央人声是否后退、尾巴是否盖住下一句。
3. 每版都按一次单声道按钮，确认折叠后宽度是否只剩音量变化。
4. 选择一种加宽手段做对照：先只调扩散与调制，再试早期反射错开，每次只改一项。
5. 在侧声道做一百二十到二百赫兹高通作为起点，确认低频回到中央且折叠后不消失。
6. 换一段长尾素材复核，确认下一乐句的起音没有被尾巴遮住。

## 具体案例

场景一：一段弦乐持续和弦想更宽。可核查的做法是先提高扩散与调制，匹配湿声电平后做单声道折叠，看尾巴是否还保留；若只剩音量变化，说明两路仍相关，再试早期反射错开。

场景二：加宽后中央人声退成细线。把宽度退回中间值，检查是否推得过高；再让低频回到中央，确认人声是否恢复厚度。判断依据是这两次对照，不是旋钮刻度。

场景三：手机外放时低频少了一半。在侧声道做高通，把低频交回中央，再用单声道复核；不要靠加大整体音量来补，那只会让中高频更刺。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 人声退成一条细线 | 宽度旋钮是否推得过高 | 把宽度当音量推满 | 退回中间值，检查中央是否恢复 |
| 单声道下宽度只剩音量变化 | 左右尾巴的相关性 | 两路高度相关或未做新反射 | 增加扩散或错开早期反射 |
| 折叠后低频消失 | 侧声道低频 | 侧声道低频被抵消 | 对侧声道高通，把低频交回中央 |
| 下一句被尾巴遮住 | 长尾混响的宽度 | 加宽让尾音盖住起音 | 缩短尾巴或降低湿声电平 |
| 中央变空 | 铺底是否已经很宽 | 对已宽素材再次加宽 | 退回原宽度，不再叠加 |

排查顺序建议为：先按单声道确认相关性，再确认低频归属，然后确认中央是否变空，最后才讨论加宽手段。相关性没确认时，任何"更宽"的调整都可能只是在放大问题。

## 练习与验收标准

练习一：在同一段持续和弦上做宽度 0、中间、最大三版，每版做单声道折叠。验收标准是你能指出哪一版在折叠后仍保留宽度、哪一版只剩音量变化，并说明判断依据。

练习二：只调扩散与调制做一次对照，再只错开早期反射做一次。验收标准是你能说出扩散带来厚度、反射错开带来边缘，而不是把两者都说成"更宽"。

练习三：对侧声道做高通后再折叠。验收标准是你能说明低频回到中央、折叠后不再消失，且中高频宽度保留。

完成这三步后，面对新素材你应该先按单声道确认相关性，再决定要不要加宽。如果第一反应是把宽度推满，回到排查表从单声道检查重新走一遍。

## 相关条目

进一步对照：[[glossary:reverb]]、[[glossary:stereo-technique]]、[[glossary:mid-side]]。
:::

::: en

```image
{"src":"assets/images/prod-reverb-width-en.svg","alt":"混响宽度的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Reverb Width: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can hear stereo apart from mono, find width, diffusion and pre-delay controls on a reverb plug-in, and press the mono button in your DAW. You do not need signal processing, but you should know that identical left and right tails sound completely different from decorrelated ones. By the end you should explain why pushing width to maximum makes the vocal retreat into a thin line, what kind of width each of the four widening methods produces, and what comparison on a sustained chord tells you whether the two tails truly separate and whether width collapses into a level change in mono.

Push reverb width to maximum and the vocal retreats into a thin line. Width is not how much wet signal you add; it is how little the two tails correlate.

## Correlation sets the width

Identical left and right reverb sits in the centre as mono. Width appears when early reflections arrive from different directions at different times, when the diffusion network produces different tails, and when slow modulation keeps the two sides drifting apart. Many width controls only change the side level; they add no new reflections.

Treating width as wetness pushed high is the most common error. If the two tails are identical, they sum into a single central line and the sound is narrow and thin. Real width comes from decorrelation: reflections arrive at different times and directions, the diffusion network produces different tail patterns, and slow modulation keeps the sides drifting apart. Many plug-in width controls only change the side level and create no new reflections, so pushing the knob to the end merely amplifies existing correlation or distortion. Understanding this reframes width from a loudness question into a correlation question.

## Four ways to widen

Each method produces a different kind of width.

| Method | What it does | What you hear | In mono |
|---|---|---|---|
| Offset early reflections | Different reflection patterns per side | Clearer edges | Partial cancellation |
| Diffusion and modulation | More diffusion, light modulation | Thicker tail | Mostly survives |
| Split pre-delay | 5–15 ms difference between sides | Deeper space | Comb filtering |
| Widen only mids and highs | High-pass the side, then lift | Air | Low end untouched |

The key column is the last one: the four methods behave differently when folded to mono. Offsetting early reflections gives a clear spatial edge but partly cancels on folding; diffusion and modulation thicken the tail and mostly survive; a five-to-fifteen-millisecond pre-delay split deepens the space but risks comb filtering; widening only mids and highs leaves the low end alone. These figures are starting examples, not fixed prescriptions. Which method you choose depends on whether you want edge, thickness, depth or air, and on whether the work will be heard in mono.

## Why the low end stays centred

Long wavelengths mean side content cancels when folded to mono. High-pass the side channel below 120–200 Hz, keep the low end in the middle, and leave width to cymbals, strings and the reverb tail. Kick and bass suffer most from that cancellation; a phone speaker removes half of it at once.

Keeping the low end centred is not taste but a requirement of physics and compatibility. Low wavelengths are long, so side-channel low content cancels when folded to mono; a phone speaker or public address system that carries only the mid channel loses that energy entirely. High-pass the side below one hundred twenty to two hundred hertz, return the low end to the centre and leave width to cymbals, strings and the reverb tail. That corner is a starting point and must be judged by ear. Kick and bass suffer most from the cancellation, and the low end a phone removes is often exactly theirs.

## What the ear should catch

Hear the dry signal, add reverb, and check whether the sides truly separate. Press mono and listen for whether width turns into a level change only. Sweep width from 0 to 100 and notice the centre vocal stepping back and the tail covering the next word.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["A3", "C4", "E4", "A4"], "label": "A sustained chord, listen for the two tails", "label_en": "A sustained chord, listen for the two tails", "hint": "先听合奏的宽度，再想左右尾巴若完全相同，宽度会塌到哪里", "hint_en": "Hear the width first, then imagine where it collapses if both tails are identical"}
```

This sustained chord supplies listening material only; no reverb is loaded. To check width, add reverb to the same dry source in the DAW, make versions at 0, middle and maximum width, then press mono on each: if folding leaves only a level change, the tails are highly correlated and the widening created no new reflections. Judging width in stereo alone cannot reveal correlation.

## When not to widen

Skip it when mono dominates: clubs, phone speakers and public address all hear the mid channel. Widening a pad that is already wide only hollows out the centre. A long tail that has been widened covers the attack of the next phrase. A correlation meter that sits negative for long stretches points to tracking or panning, not to the width control.

The cases for not widening are worth remembering on their own: where mono dominates — clubs, phone speakers and public address — the listener hears only the mid channel, so widening does nothing. Widening a pad already wide hollows out the centre. A widened long tail covers the next phrase's attack. A correlation meter sitting negative for long stretches points to tracking or panning, not to the width control. Holding "when not to widen" alongside "how to widen" keeps width from becoming a universal knob.

## Actionable steps

1. Pin a sustained chord, keep a bypassed dry version, and confirm in the reverb that left and right outputs are not copies of each other.
2. Make versions at 0, middle and maximum width, match wet level, and compare whether the centre vocal steps back and the tail covers the next line.
3. Press mono on each version and see whether width collapses into a level change.
4. Choose one widening method to test: change diffusion and modulation alone first, then offset early reflections, one at a time.
5. High-pass the side at one hundred twenty to two hundred hertz as a starting point and confirm the low end returns to the centre without disappearing on folding.
6. Verify on a second passage with a long tail that the next phrase's attack is not covered.

## A concrete case

Case one: a sustained string chord you want wider. A checkable approach is to raise diffusion and modulation first, match wet level and fold to mono to see whether the tail survives; if it becomes only a level change, the sides are still correlated and you can try offsetting early reflections.

Case two: after widening, the vocal retreats into a thin line. Pull width back to the middle and check whether the centre recovers; then return the low end to the centre and confirm the vocal regains body. The evidence is these two comparisons, not the knob position.

Case three: on a phone speaker the low end halves. High-pass the side and return the low end to the centre, then check in mono; do not compensate with overall volume, which only makes the mids and highs harsher.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| The vocal retreats into a thin line | Whether width is pushed too high | Treating width as a level control | Return to the middle and check the centre |
| In mono, width becomes only a level change | Correlation of the two tails | Tails highly correlated, no new reflections | Add diffusion or offset early reflections |
| The low end disappears when folded | Side-channel low end | Side lows cancel | High-pass the side and return lows to the centre |
| The next phrase is covered | Width of a long tail | Widening pushes the tail over the attack | Shorten the tail or lower wet level |
| The centre hollows out | Whether the pad was already wide | Widening an already wide bed | Return to the original width and stop stacking |

Check correlation in mono first, then low-end assignment, then whether the centre has hollowed out, and only then the widening method. Until correlation is confirmed, any adjustment toward "wider" may simply be amplifying the problem.

## Exercises and acceptance

Exercise one: from one sustained chord, make width 0, middle and maximum versions and fold each to mono. You pass when you can say which keeps its width on folding and which becomes only a level change, and name the evidence.

Exercise two: compare once changing only diffusion and modulation, then once only offsetting early reflections. You pass when you can say diffusion brings thickness and offset reflections bring edge rather than calling both "wider".

Exercise three: high-pass the side and fold to mono. You pass when you can say the low end returned to the centre, survives folding, and mid-high width remains.

With these done, a new passage should first prompt a mono correlation check, then a decision about widening. If your first move is to push width to maximum, go back to the check table and start from the mono check.

## Related entries

See also: [[glossary:reverb]], [[glossary:stereo-technique]], [[glossary:mid-side]].
:::

---
id: reverb-algorithms
site: prod
cat: A7
title: 混响算法与卷积
title_en: Reverb Algorithms and Convolution
summary: 房间、厅堂、板式与弹簧各自的声音特征，卷积又补上了什么。
summary_en: How room, hall, plate and spring reverbs differ, and where convolution fits among them.
level: standard
tags: [效果器, 混响, 空间, 听感]
tags_en: [effects, reverb, space, listening]
alias: [混响, 混响算法, 房间混响, 厅堂, 板式, 弹簧, 卷积混响, reverb, convolution]
links:
  - "[[glossary:reverb]]"
  - "[[glossary:bus]]"
  - "[[instrument:organ]]"
instances:
  - cyberhymnal-008348 | 持续和弦可渲染成测试素材，再分别送入房间与厅堂混响，匹配湿声电平 | Render sustained chords and send them through room and hall reverbs at matched wet level
  - pdmx-000070 | 持续弦乐可用于外部混响比较，先匹配衰减与湿声电平，再比较密度 | Use sustained strings for an external reverb comparison, matching decay and wet level before judging density
  - mutopia-001413 | 钢琴句间空隙可用于听外加混响的尾音，保留同一干声作参照 | Piano gaps can reveal added reverb tails; retain the same dry source as reference
sources:
  - Välimäki, Parker and Savioja, Fifty Years of Artificial Reverberation, IEEE TASLP 2012.
  - Udo Zölzer, DAFX.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能听出一条声音的干声和它后面的尾音，也能在 DAW 里给一个发送总线挂上混响、找到预延迟、衰减和湿声电平这些旋钮。不需要先学数字信号处理，但要知道混响不是一个开关而是一组反射随时间的分布。读完你应该能分开两组容易混为一谈的词：房间、厅堂、板式和弹簧描述的是空间或装置，算法与卷积描述的是实现方式；也能在一条持续音上做出可核查的对照，说明匹配衰减和湿声电平之后，两种混响在早期反射和尾音密度上究竟差在哪里。

## 为什么会用到它

房间、厅堂、板式和弹簧描述空间或装置特性，算法与卷积描述实现方式。两种分类不是互斥的：算法可以模拟板式，卷积也可以使用板式装置的脉冲响应。先确定需要的反射、衰减和音色，再选实现。

把顺序反过来通常会走弯路。先挑一个卷积文件或一个算法模式，再去调参数让它听起来像某个空间，等于让实现反过来定义目标。更可靠的起点是先用语言描述你要什么：第一反射出现得多早，尾巴持续多久，密度是散开还是成片，音色偏亮还是偏暗。描述清楚了，算法或卷积只是到达那里的一条路。

## 背后的机制

算法混响可用延迟网络、滤波与调制产生反射和衰减；卷积把输入与脉冲响应组合，响应可以来自真实空间、装置或人工设计。固定卷积通常受所录响应限制，但产品可提供编辑和混合方案。某种实现不自动比另一种更真实或更适合所有素材。

算法混响用延迟网络布置反射的到达时间，用滤波改变随时间变暗的速度，用调制让反射不那么规则。卷积则把输入与一个脉冲响应相乘，那个响应记录了某处空间或某台装置对一声冲击的全部回答。固定卷积的边界就是那条响应的边界；产品若提供编辑或混合，边界会被推远，但仍不是无限的。真实与否取决于它是否适合当下素材，不取决于名字。

## 数值怎么变成声音

在同一短句上分别调整预延迟、早期反射、衰减与湿声电平，每次只改一项。目标是让下一句仍清楚、空间与编制相符，而不是给大厅、军鼓或弹簧一律指定秒数。比较时保留干声比例并检查单声道。

这几个旋钮的作用最好分开验证：预延迟改变尾音相对干声的位置，早期反射改变空间的轮廓感，衰减改变尾巴有多长，湿声电平改变混响在整体里占多少。一次只动一项，才能把听到的差别归到正确的旋钮上。这里提到的任何秒数都只是起点或示例，编制和素材决定最终数值。

## 耳朵要抓的点

拍一次手，比较房间与厅堂的尾巴。在军鼓上换板式，变化的不只是长度，还有密度。把弹簧放在吉他上，尾音会带出金属味。

这些例子是用来定位听感的，不是参数处方。拍手听的是反射抵达的疏密；军鼓换板式时，要注意密度变化可能比长度变化更明显；弹簧的金属味来自装置本身的响应，不是随便拉长衰减就能得到。

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"blown","phrase":["C3","G3","C4","E4"],"label":"管风琴混响测试素材","label_en":"Organ material for reverb tests","hint":"在 DAW 中给同一干声分别加厅堂与板式混响，匹配衰减和湿声电平，比较早期反射及尾音密度。","hint_en":"In a DAW, apply hall and plate reverbs to one dry source. Match decay and wet level, then compare early reflections and tail density."}
```

这段管风琴只是测试素材，没有加载任何混响。要核查两种混响的差别，必须在 DAW 里给同一干声分别加厅堂与板式，匹配衰减和湿声电平后再比较早期反射及尾音密度；不匹配的对照只会听出谁更湿。

## 容易弄错的

以为衰减越长空间越大；用混响掩盖音准问题；认为卷积一定比算法真实。

衰减长度只是空间感的一个维度，早期反射的图样同样重要；一个很短却反射密集的房间，可能比一个长而稀疏的尾巴更像真实空间。混响会把音高涂抹开，短句里也许听不出，连续的旋律线里却会暴露更多问题，所以它不是音准问题的遮羞布。卷积受响应限制，算法也有自己的声音，谁更真实要看素材。

```image
{"src":"assets/images/prod-reverb-algorithms.svg","alt":"混响算法与卷积的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Reverb Algorithms and Convolution: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条素材并复制出干声参照。持续和弦或带句间空隙的钢琴句都合适，因为它们能让尾巴单独露出来。
2. 先用语言写下目标：早期反射多早、衰减多长、密度和音色大致如何。这一步不碰任何旋钮。
3. 在同一短句上先只调预延迟，做一次旁通对照；再归零，只调早期反射；依次单独验证衰减和湿声电平。每次只改一项。
4. 选两种实现做对照，例如厅堂与板式。先匹配衰减和湿声电平，再比较早期反射及尾音密度，而不是先比长度。
5. 保留干声比例，做一次单声道检查，确认相加后没有某段频率被抵消或被过度抬高。
6. 把同一设置换成另一段素材再听一遍。空间与编制相符才算合适，只在一个短句上成立的设置不算通用答案。

## 具体案例

场景一：一条持续和弦，你想比较房间与厅堂。可核查的做法是渲染出同一干声的两份，分别送入两种混响，匹配衰减与湿声电平后只比较尾巴的起部和密度。判断依据是匹配后的对照，不是默认值或预设名字。

场景二：钢琴句间空隙里能听到外加混响的尾音。保留同一干声作参照，把湿声电平小幅改动，看尾音是否还盖过下一句的起音。如果下一句变含糊，问题在湿声电平或预延迟，不一定在衰减长度。

场景三：一条持续弦乐要与外部混响比较。先匹配衰减与湿声电平，再比较密度；跳过匹配，你只会听出更湿的那一份。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 两种混响只听出更湿 | 衰减与湿声电平是否匹配 | 对比条件不对等 | 匹配后再比较早期反射和密度 |
| 下一句被尾音盖住 | 湿声电平与预延迟 | 尾音相对干声过强或过早 | 降低湿声电平或调整预延迟，做句间对照 |
| 旋律音高变糊 | 混响与音准 | 用混响掩盖音准问题 | 回到干声检查音准，不要用混响处理 |
| 单声道下某些频率变薄 | 相加与干湿比例 | 相位抵消 | 做单声道检查，调整干声比例 |
| 换素材后空间感不对 | 空间与编制是否相符 | 把某个短句上的设置当通用答案 | 在另一段素材上重做对照 |

排查顺序建议为：先匹配对比条件，再确认单声道，然后确认空间与编制相符，最后才讨论哪种实现更真实。条件不匹配时，任何关于真实感的结论都不成立。

## 练习与验收标准

练习一：在同一段持续和弦上做出房间与厅堂两份，匹配衰减与湿声电平后盲听。验收标准是你能指出哪一份尾音更密、哪一份起部更早，并说明判断来自哪一次对照。

练习二：只调预延迟做一次对照，再只调湿声电平做一次。验收标准是你能分别说出两个旋钮改变了什么，而不是把两者都描述成空间变大。

练习三：在钢琴句间空隙上检查尾音是否盖过下一句，再做单声道检查。验收标准是你能分别指出句间清楚度和单声道相加的问题归属哪个旋钮。

完成这三步后，面对新素材你应该先描述想要的反射、衰减和音色，再选择实现。如果第一反应是找一条更真实的卷积响应，回到排查表从匹配对比条件重新走一遍。

## 相关条目

进一步对照：[[glossary:reverb]]、[[glossary:bus]]、[[instrument:organ]]。
:::

::: en

```image
{"src":"assets/images/prod-reverb-algorithms-en.svg","alt":"混响算法与卷积的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Reverb Algorithms and Convolution: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can hear a dry sound and the tail behind it as separate things, and put a reverb on a send bus in your DAW while finding pre-delay, decay and wet level. You do not need signal-processing theory, but you should know that reverb is not a switch but a distribution of reflections over time. By the end you should keep two easily confused pairs apart: room, hall, plate and spring describe spaces or devices, while algorithmic and convolution describe implementations. You should also make a checkable comparison on one sustained note and say, after matching decay and wet level, exactly how two reverbs differ in early reflections and tail density.

## Why reach for it

Room, hall, plate and spring describe spaces or devices; algorithmic and convolution describe implementations. The categories overlap: an algorithm can model a plate and convolution can use a plate impulse response. Define reflections, decay and timbre before choosing an implementation.

Reversing that order usually wastes time. Picking a convolution file or an algorithm mode first, then tweaking it until it sounds like a space, lets the implementation define the goal. A more reliable start is to describe in words what you want: how early the first reflections arrive, how long the tail lasts, whether density is diffuse or sheet-like, whether the tone leans bright or dark. Once that is clear, algorithm or convolution is just a route there.

## The mechanism

Algorithmic reverbs can use delay networks, filters and modulation; convolution combines input with an impulse response captured from a space or device or designed artificially. Fixed convolution is constrained by its response, though products may offer editing and hybrid methods. Neither implementation is automatically more realistic or suitable for every source.

An algorithmic reverb uses delay networks to place reflections in time, filters to darken the tail at a chosen rate, and modulation to keep reflections from sounding regular. Convolution multiplies the input by an impulse response, a recording of how a space or device answers a single impulse. A fixed convolution inherits the limits of that response; editing or hybrid modes can push the boundary outward but not remove it. Realism depends on fit with the material, not on the name.

## From numbers to sound

Adjust pre-delay, early reflections, decay and wet level separately on one phrase. Aim for clear following phrases and space appropriate to the arrangement rather than fixed decay seconds for halls, snares or springs. Preserve the dry balance and check mono when comparing.

Each control is easiest to verify on its own. Pre-delay moves the tail relative to the dry sound; early reflections reshape the sense of a room's outline; decay sets how long the tail runs; wet level sets how much of the whole the reverb occupies. Change one at a time to attribute what you hear to the right knob. Any seconds mentioned here are starting points or examples; the arrangement and material decide the values.

## What the ear should catch

Clap once and compare a room with a hall. Swap a plate onto a snare and hear density change, not only length. Put a spring on guitar and the tail turns metallic.

These examples locate an impression rather than prescribe settings. A clap reveals how densely reflections arrive. Swapping a plate on a snare may change density more obviously than length. The metallic character of a spring comes from the device's own response and cannot be obtained by simply stretching a decay.

```audiolab
{"type":"instrument","gm":"Church Organ","synth":"blown","phrase":["C3","G3","C4","E4"],"label":"Organ material for reverb tests","label_en":"Organ material for reverb tests","hint":"In a DAW, apply hall and plate reverbs to one dry source. Match decay and wet level, then compare early reflections and tail density.","hint_en":"In a DAW, apply hall and plate reverbs to one dry source. Match decay and wet level, then compare early reflections and tail density."}
```

This organ source is test material only; no reverb is loaded. To check the difference between two reverbs, apply a hall and a plate to one dry source in the DAW, match decay and wet level, then compare early reflections and tail density. An unmatched comparison only tells you which one is wetter.

## Easy to get wrong

That longer decay means a bigger space; that reverb hides tuning problems; that convolution is always more real than an algorithm.

Decay length is only one dimension of space; the pattern of early reflections matters just as much. A short but dense room can feel more real than a long, sparse tail. Reverb smears pitch: it may pass unnoticed on a short phrase but expose more problems on a continuous melodic line, so it is no cover for intonation. Convolution is bound by its response and algorithms have their own sound; which is more real depends on the material.

## Actionable steps

1. Pin one passage and keep the dry version as a reference. Sustained chords or piano lines with gaps work well because they let the tail stand alone.
2. Write down the goal in words before touching a control: how early the reflections, how long the decay, roughly what density and tone.
3. On one phrase, change pre-delay alone and compare with bypass; return it to zero, then change early reflections alone. Verify decay and wet level the same way, one at a time.
4. Pick two implementations, a hall and a plate for example. Match decay and wet level first, then compare early reflections and tail density rather than length.
5. Keep the dry balance and run a mono check to confirm that summing does not cancel or over-emphasise a band.
6. Try the same setting on a second passage. A space that fits the arrangement is a fit; something that works on one phrase only is not a general answer.

## A concrete case

Case one: a sustained chord where you want to compare a room with a hall. Render two copies of the same dry source, send them through the two reverbs, match decay and wet level, then compare only the start of the tail and its density. The evidence is the matched comparison, not a default value or a preset name.

Case two: gaps between piano phrases reveal an added tail. Keep the same dry source as a reference and nudge wet level to see whether the tail still covers the next phrase's onset. If the next phrase blurs, the problem is wet level or pre-delay, not necessarily decay length.

Case three: sustained strings to compare with an external reverb. Match decay and wet level, then compare density. Skip the matching and you will only hear which version is wetter.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Two reverbs only differ in wetness | Whether decay and wet level are matched | Comparison conditions not equal | Match first, then compare early reflections and density |
| The next phrase is covered by the tail | Wet level and pre-delay | Tail too strong or too early relative to dry | Lower wet level or adjust pre-delay and check between phrases |
| Pitch turns mushy | Reverb versus intonation | Using reverb to hide tuning | Check intonation on the dry source instead |
| A band thins out in mono | Summing and dry/wet balance | Phase cancellation | Check in mono and adjust the dry balance |
| The space feels wrong on new material | Fit with the arrangement | Treating one phrase's setting as universal | Redo the comparison on another passage |

Check the comparison conditions first, then mono, then fit with the arrangement, and only then which implementation seems more real. With unmatched conditions no conclusion about realism holds.

## Exercises and acceptance

Exercise one: from one sustained chord, make a room and a hall version, match decay and wet level and listen blind. You pass when you can say which tail is denser and which has earlier reflections, and name the comparison behind the judgement.

Exercise two: make one comparison changing only pre-delay, then another changing only wet level. You pass when you can say what each control did separately rather than describing both as the space getting bigger.

Exercise three: on piano gaps, check whether the tail covers the next phrase, then run a mono check. You pass when you can assign clarity between phrases and summing problems to the right controls.

With these done, a new piece of material should first prompt a description of the reflections, decay and timbre you want, and only then a choice of implementation. If your first move is to search for a more realistic impulse response, go back to the check table and start from matched comparison conditions.

## Related entries

See also: [[glossary:reverb]], [[glossary:bus]], [[instrument:organ]].
:::

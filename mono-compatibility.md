---
id: mono-compatibility
site: prod
cat: A6
title: 单声道兼容检查
title_en: Mono Compatibility Check
summary: 折叠到单声道后主唱、底鼓、贝斯仍要在，宽度才算成立。
summary_en: If the lead, kick and bass survive the mono fold, the width is trustworthy.
level: standard
tags: [混音, 单声道, 相位, 检查]
tags_en: [mixing, mono, phase, check]
alias: [单声道兼容, 单声道检查, 相位检查, mono compatibility, mono check]
links:
  - "[[glossary:bus]]"
  - "[[glossary:stems]]"
  - "[[instrument:drum-kit]]"
  - "[[period:contemporary]]"
instances:
  - oga-000004 | 制作练习素材；须先用自己的音源渲染并设置声像，再比较立体声与单声道 | Production practice material; render with your own instruments and panning before comparing stereo and mono
  - pdmx-000087 | 制作练习素材；须先用自己的音源渲染并设置声像，再比较立体声与单声道 | Production practice material; render with your own instruments and panning before comparing stereo and mono
  - groove-000000 | 制作练习素材；须先用自己的音源渲染并设置声像，再比较立体声与单声道 | Production practice material; render with your own instruments and panning before comparing stereo and mono
sources:
  - https://www.ableton.com/en/manual/live-audio-effect-reference/
  - Huber and Runstein, Modern Recording Techniques, mono compatibility.
  - David Gibson, The Art of Mixing, phase and mono chapter.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
单声道检查不是怀旧，而是一次相关性验证。这一节把相加与抵消讲清楚，说明为什么响度匹配要先于判断，并给出一个能逐条旁通定位原因的排查流程。

## 读者前提与学习目标

开始前你需要一段真实立体声材料、一个能把左右相加的总线开关，以及一处能匹配监听响度的方法。你不必先学完相位数学，但要知道左右相同会相加、反相会抵消。读完这一节，你应能回答四件事：单声道检查在验证什么、为什么宽度越大不一定越好、怎么定位某条声部消失的原因、以及为什么固定分贝下降不能当判据。学习目标是一句可执行的话：折叠后主唱、底鼓与贝斯仍在，且没有元素明显消失。

## 是什么：问题

在耳机上很宽的混音，折成单声道可能变薄、变闷，甚至丢掉一条声部。问题不总在展宽器，也可能在相位。展宽器只是常见嫌疑人；两条经过不同延迟的复制被相加、一支话筒的正负极接反、或左右声像极端分开的同一素材，都可能造成抵消。把问题定义成相关性而不是宽度，检查才会从“收窄一点”转向“找出哪两条互相抵消”。

## 为什么：目标与判断

单声道检查不是复古，而是验证相关性。左右相同的内容会相加，反相的内容会抵消。判断标准是折叠后主唱、底鼓与贝斯仍在，且没有元素明显消失。宽度可以保留，但中心必须成立。原因是相加后的电平取决于两路信号的相位关系：同相叠加，反相相减。一个在立体声里靠左右差异存在的元素，折叠后如果两路几乎反相，就会在这一步消失。保留宽度与保留中心并不矛盾，关键是给侧向元素留一点中心成分，让它折叠后仍有能量。

## 做法与参数：怎么做

在总线上放单声道开关，或把左右声道相加；逐个旁通立体声展宽、哈斯延迟与乒乓延迟；发现某轨消失时，先检查相位，而不是继续加宽。给侧向元素留一点中心成分。最后在手机外放与单只音箱上复核。不要用固定的“下降几分贝”判断兼容性：读数会受求和方式、补偿增益、声像律和素材相关性影响。先匹配监听响度，再判断重要声部是否消失、音色是否严重变薄；必要时旁通单条效果定位原因。匹配响度是起点示例中的第一步，因为折叠本身会改变电平，不先对齐就会把电平变化误认为音色变化。

```image
{"src":"assets/images/prod-mono-compatibility.svg","alt":"单声道兼容检查的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Mono Compatibility Check: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在总线上加单声道开关，先匹配立体声与单声道的监听响度。
2. 切换单声道，只判断主唱、底鼓与贝斯是否还在。
3. 若某条声部消失，逐个旁通展宽器、哈斯延迟与乒乓延迟，定位是哪一步造成的。
4. 对定位到的轨检查相位或极性，并给侧向元素补一点中心成分。
5. 在手机外放与单只音箱上复核，记录是否出现严重变薄或消失。
6. 不要记录固定分贝下降作为结论，记下求和方式、补偿增益与声像律等条件。

## 具体案例

第一个案例是 oga-000004 的练习素材。它须先用自己的音源渲染并设置声像，再比较立体声与单声道：把铺底推到极左与极右，折叠后会发现中心变空；给它留一点中心成分，问题就消失。第二个案例是 pdmx-000087 的练习素材。同样先渲染并设置声像，再比较两种模式：把同一素材复制到左右并做短延迟，折叠后可能出现梳状抵消；逐个旁通延迟，找出是哪一路造成的。第三个案例是 groove-000000 的练习素材。渲染后把鼓组分声像展开，折叠单声道时检查底鼓是否还在中心。三个案例都是制作练习素材，不是现成立体声成品；先渲染、再设声像、最后比较，才能得到可控的结论。

## 怎么听出来：听什么

听主唱是否变远；听镲片与和弦是否变薄；听贝斯是否有空洞；切换单声道时总电平是否大幅下降。主唱变远通常意味着它的中心能量被抵消；镲片与和弦变薄说明侧向差异太大；贝斯空洞是低频反相的典型表现。总电平大幅下降不能直接判红，因为求和方式与补偿增益会改变读数；要先匹配响度，再判断重要声部是否消失。听的时候把四个问题分开问，比笼统地说一句“单声道不好听”有用得多。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","C5"],"label":"立体声弦乐","label_en":"Stereo strings","hint":"此处只有合成乐句；单声道检查需要在 DAW 中对同一段真实立体声材料进行折叠与响度匹配","hint_en":"This is a synthesized phrase; perform the mono test in a DAW using the same stereo recording and matched monitoring loudness"}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 折叠后主唱消失 | 左右反相或中心能量不足 | 检查极性与中心成分，旁通相关效果 | 主唱仍在中心 |
| 镲片与和弦变薄 | 侧向差异过大 | 降低展宽量或补中心成分 | 音色没有严重变薄 |
| 贝斯出现空洞 | 低频反相 | 检查贝斯复制与延迟，修正相位 | 低频重心稳定 |
| 总电平大幅下降 | 求和方式或补偿增益不同 | 先匹配监听响度再判断 | 重要声部仍在，差异可解释 |
| 宽度一大就塌 | 把差异当成信息 | 给侧向元素留中心成分 | 立体声宽，单声道不塌 |

## 哪里容易错：常见误解

以为单声道只适合俱乐部；以为宽度越大越专业；以为相位问题只能靠耳朵猜。三条误解都把检查当成复古或玄学。单声道兼容关系到手机外放、蓝牙音箱与许多实际回放环境；宽度是手段，不是质量；相位问题可以通过逐条旁通定位，不必靠猜。把每次加宽绑定一次单声道切换，就能把隐性风险变成显性检查。

## 练习与验收标准

练习一：取一段自制立体声材料，先匹配响度再折叠单声道，判断主唱、底鼓与贝斯是否还在。练习二：给侧向元素补一点中心成分，比较折叠前后的音色变化。练习三：逐个旁通展宽、哈斯与乒乓延迟，定位某条声部消失的原因。验收标准是：能说明相加与抵消的关系；能解释为什么固定分贝下降不是判据；能描述从响度匹配到定位原因的完整流程；看到宽度越大越专业的说法时，能指出中心必须成立这个前提。四项都做到，这一节就算读完。

## 相关条目

进一步对照：[[glossary:bus]]、[[glossary:stems]]、[[instrument:drum-kit]]、[[period:contemporary]]。
:::

::: en
A mono check is not nostalgia but a correlation test. This section explains summing and cancellation, why level matching must precede judgement, and a workflow that locates the cause by bypassing one effect at a time.

```image
{"src":"assets/images/prod-mono-compatibility-en.svg","alt":"单声道兼容检查的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Mono Compatibility Check: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

You need a real stereo recording, a master switch that sums left and right, and a way to match monitoring loudness. You do not need phase mathematics, but you should know that identical left and right add while opposite phase cancels. By the end you should answer four questions: what a mono check verifies, why more width is not automatically better, how to locate a disappearing part, and why a fixed dB drop cannot be the criterion. The goal is one usable sentence: after the fold, the lead, kick and bass remain and no element disappears.

## What it is: the problem

A mix that feels wide on headphones can thin out, turn dull, or lose a part when folded to mono. The cause is not always the widener; it may be phase. A widener is only the usual suspect: two delayed copies summed, a reversed polarity on one microphone, or the same material panned hard to both sides can all cancel. Defining the problem as correlation rather than width shifts the check from narrowing a little to finding which two signals cancel each other.

## Why: goal and judgement

A mono check tests correlation, not nostalgia. Identical left and right add; opposite phase cancels. The lead, kick and bass must survive the fold, and no element should vanish. Width is allowed, but the centre must hold. The level after summing depends on phase relationship: in-phase adds, out-of-phase subtracts. An element that exists through left-right difference in stereo may vanish on folding if its two paths are nearly opposite in phase. Keeping width and keeping the centre are not in conflict; the key is leaving some centre content in side elements so they retain energy after the fold.

## Method and settings: how to do it

Use a mono switch on the master, or sum left and right. Bypass stereo wideners, Haas delays and ping-pong delays one at a time. If a track disappears, check phase before adding width. Leave some centre content in side elements. Finish on a phone speaker and a single cabinet. There is no universal acceptable dB drop: summing gain, compensation, pan law and correlation affect the reading. Match monitoring loudness first, then check for lost parts or severe tonal thinning. Bypass individual effects to locate the cause. Level matching is the first step of the starting example because folding changes level, and without matching you will read a level change as a tonal change.

## Actionable steps

1. Add a mono switch on the master and match monitoring loudness between stereo and mono.
2. Switch to mono and judge only whether the lead, kick and bass remain.
3. If a part disappears, bypass wideners, Haas delays and ping-pong delays one at a time to locate the step.
4. Check phase or polarity on that track and add some centre content to side elements.
5. Re-check on a phone speaker and a single cabinet, noting severe thinning or loss.
6. Do not record a fixed dB drop as a conclusion; note the summing method, compensation gain and pan law.

## A concrete case

The first case is the practice material in oga-000004. Render it with your own instruments, set panning, then compare stereo and mono: push a pad hard left and hard right and the centre empties on folding; leave some centre content and the problem disappears. The second is the practice material in pdmx-000087. Again render and pan before comparing: copy the same material to both sides with a short delay and comb cancellation may appear on folding; bypass the delays one at a time to find which path caused it. The third is the practice material in groove-000000. Render it, spread the drum parts and check on folding whether the kick remains centred. All three are production practice material rather than finished stereo products; render, set panning, then compare to get a controlled conclusion.

## What to listen for

Whether the lead moves away; whether cymbals and chords thin out; whether the bass develops a hole; whether the overall level drops sharply in mono. A lead moving away usually means its centre energy was cancelled; thinning cymbals and chords mean the side difference is too large; a hollow bass is the typical sign of out-of-phase low frequencies. A sharp level drop is not an automatic failure because summing method and compensation gain change the reading; match loudness first, then judge whether important parts remain. Asking the four questions separately is more useful than saying the mono sounds bad.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C4", "E4", "G4", "C5"], "label": "Stereo strings", "label_en": "Stereo strings", "hint": "此处只有合成乐句；单声道检查需要在 DAW 中对同一段真实立体声材料进行折叠与响度匹配", "hint_en": "This is a synthesized phrase; perform the mono test in a DAW using the same stereo recording and matched monitoring loudness"}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Lead disappears on folding | Out of phase or insufficient centre energy | Check polarity and centre content, bypass the effect | Lead remains centred |
| Cymbals and chords thin out | Side difference too large | Reduce widening or add centre content | Tone is not severely thinned |
| Bass develops a hole | Low frequencies out of phase | Check bass copies and delays, correct phase | Low-end centre stays stable |
| Overall level drops sharply | Summing method or compensation gain differs | Match monitoring loudness before judging | Important parts remain and difference is explainable |
| Mix collapses whenever widened | Difference mistaken for information | Leave centre content in side elements | Stereo is wide, mono does not collapse |

## Common misconceptions

That mono is only for clubs; that more width is more professional; that phase problems can only be guessed by ear. All three treat the check as nostalgia or mysticism. Mono compatibility matters on phone speakers, Bluetooth cabinets and many real playback situations; width is a means, not a quality; phase problems can be located by bypassing effects one at a time. Pairing every widening with a mono switch turns a hidden risk into a visible check.

## Practice and acceptance criteria

Practice one: take a self-made stereo recording, match loudness, fold to mono and judge whether the lead, kick and bass remain. Practice two: add centre content to side elements and compare the tone before and after folding. Practice three: bypass wideners, Haas and ping-pong delays one at a time to locate a disappearing part. Acceptance: you can explain addition and cancellation; you can explain why a fixed dB drop is not a criterion; you can describe the workflow from level matching to locating a cause; and when someone claims more width is more professional, you can name the requirement that the centre must hold. All four mean this section is done.

## Related entries

See also: [[glossary:bus]], [[glossary:stems]], [[instrument:drum-kit]], [[period:contemporary]].
:::

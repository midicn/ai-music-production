---
id: saturation
site: prod
cat: A7
title: 饱和器
title_en: Saturation
summary: 非线性如何造出二次与三次谐波，又为什么让峰值变圆。
summary_en: How nonlinearity adds second and third harmonics, rounds peaks, and changes perceived loudness.
level: standard
tags: [效果器, 谐波, 饱和, 听感]
tags_en: [effects, harmonics, saturation, listening]
alias: [饱和, 饱和器, 谐波失真, 软削波, saturation, saturator]
links:
  - "[[instrument:electric-guitar]]"
  - "[[glossary:eq]]"
  - "[[glossary:bus]]"
instances:
  - pdmx-000031 | 拉威尔《波莱罗》钢琴版力度逐渐增强，饱和对峰值的压缩容易听出
  - oga-000004 | 战斗段落的合成器与打击密集，小量饱和后整体是否变密一听便知
  - groove-000007 | 摇滚鼓循环本身偏厚，加饱和后镲片起沙的程度容易判断
sources:
  - Udo Zölzer, DAFX.
  - Sound On Sound, saturation explained.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能在插件里找到驱动量、混量与输出补偿，也能听出干净正弦或贝斯在加入谐波后的变化。不需要先学傅里叶分析，但要知道非线性会把正弦波折出整数倍频率，也会把峰值压圆。读完你应该能说明：饱和与"失真"为什么不是同义词；曲线对称与否如何决定二次或三次谐波；以及在一条贝斯或鼓组上，靠什么对照判断声音是变密而不是变破、输出补偿有没有让效果只是变响。

## 这件事难在哪

饱和常被当作"失真"的同义词。它确实来自非线性，但目的通常不是破坏，而是增加谐波、压住尖峰，让声音在同样的响度下更靠前。

难点在于两者共享同一套物理机制，却服务于不同目的。把饱和器当失真踏板用，通常不是因为工具错了，而是因为驱动量推过了需要的范围。饱和的目标是让声音更实、更连贯，同时保留原来的轮廓；失真的目标往往是让轮廓本身改变。混淆二者，会让你在需要胶水的地方拿到砂砾感，在需要棱角的地方拿到一团圆滑。判据始终是听感目标，而不是效果器的名字。

## 背后的机制

信号经过一条弯曲的传输曲线，正弦波被折出整数倍频率。曲线上下对称时以三次谐波为主，声音发硬；不对称时出现二次谐波，听感更暖。输入越大，谐波越多，峰值也被软削，动态因此自然收紧。数字实现若不做过采样，高频谐波会折返成混叠。

曲线的形状决定谐波的构成：上下对称时以三次谐波为主，声音发硬、偏"晶体管味"；不对称时冒出二次谐波，听感更暖、更接近电子管。输入越大，进入曲线的部分越多，谐波越丰富，峰值被软削，动态自然收紧。数字实现有个额外陷阱：不做过采样时，曲线产生的高频谐波会折返回可听频段成为混叠，听上去是砂砾感而不是温暖。这一节解释的是"为什么轻推变实、重推起沙"，参数只是把工作点移到曲线的不同位置。

## 数值怎么变成声音

Drive 决定进入曲线的电平，混音控制干湿，输出补偿避免效果只是变响。轻推能让人声变实，重推会让镲片起沙；贝斯加饱和后在中频更容易被听见。

这些控制各管一件事：驱动量决定工作点，混量决定干湿比例，输出补偿让"变实"与"变响"分开。轻推让人声变实，因为低次谐波补上了中频；重推让镲片起沙，因为高频谐波过密或发生混叠。贝斯加饱和后在中频更容易被听见，这是谐波带来的"假高频"，不是真的增加了低音。这里的轻重都是起点示例，最终要按素材判断：判断的依据是厚度与清晰度是否改善，而不是表头数字。

## 耳朵要抓的点

先听干净的正弦或贝斯，再加饱和，注意新出现的谐波与变圆的峰值。在鼓组上小量使用，听整体是否变密而不是变破。

```audiolab
{"type":"instrument","gm":"Overdriven Guitar","synth":"plucked","phrase":["E2","E2","G2","A2"],"label":"过载吉他","label_en":"Overdriven guitar","hint":"先听干声，再想象轻推与重推的差别","hint_en":"Hear it dry, then imagine a light and a heavy push"}
```

这段过载吉他只提供素材，没有在你听到的信号上切换饱和量。要核查饱和效果，必须在 DAW 里对同一干声做旁通与轻推、重推几版，用输出补偿匹配响度后再听：新谐波是否出现、峰值是否变圆、镲片是否起沙。不匹配响度的对照只会听出谁更响，无法判断饱和是否合适。

## 容易弄错的

把饱和当失真踏板；以为推得越多越好而忘了补偿；用饱和去掩盖浑浊。

把饱和当失真踏板，会在需要胶水的轨道上拿到砂砾感。以为推得越多越好，忘了输出补偿，结果只是变响而非变实。用饱和去掩盖浑浊，则把问题往外推了一层：浑浊来自频段拥挤或低频失控，饱和会在此基础上再加谐波，让混音更浑。还有一种常见误判：把"变响"当成"变厚"。输出补偿存在的意义就是把这两件事分开，比较时务必匹配响度。

```image
{"src":"assets/images/prod-saturation.svg","alt":"饱和器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Saturation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条人声、贝斯或鼓组素材，保留干净旁通版，打开输出补偿避免响度差干扰。
2. 从轻驱动起，逐档增加，每档都匹配响度后听峰值是否变圆、中频是否变实。
3. 检查曲线对称性带来的谐波倾向：偏暖就找不对称，偏硬就找对称；每次只改一项。
4. 在镲片密集的素材上确认是否启用过采样，听砂砾感是否来自混叠。
5. 在鼓组总线小量使用，听整体是否变密而不是变破；若变破，退回驱动量。
6. 混量从较小值开始试，确认并联干声是否保住了原来的起音与轮廓。

## 具体案例

场景一：一条人声想更实。可核查的做法是从轻驱动起逐档试，匹配响度后只听中频是否变实、峰值是否变圆；若起砂，说明推过了需要的范围。

场景二：贝斯在小音箱上听不见。加少量饱和，让谐波补上中频，再匹配响度对照；判断是否真的更容易被听见，而不是单纯变响。

场景三：鼓组加饱和后镲片起沙。先确认是否启用过采样，再退回驱动量；每次只改一项，分清是混叠还是谐波过密。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 声音只是变响 | 输出补偿是否生效 | 把响度增加当厚度 | 匹配响度后重做对照 |
| 镲片与齿音起砂 | 过采样是否开启 | 高频谐波混叠 | 开启过采样或降低驱动 |
| 人声变硬而非变实 | 驱动量是否过高 | 工作点进入重驱动区 | 退回驱动量，逐档重听 |
| 混音更浑 | 是否在掩盖浑浊 | 用谐波叠加在拥挤频段上 | 先处理频段与低频，再谈饱和 |
| 贝斯轮廓丢失 | 谐波是否过密 | 低频谐波堆叠 | 减小驱动或并联干声 |

排查顺序建议为：先匹配响度，再确认驱动量，然后确认过采样，最后才讨论谐波偏好。响度不匹配时，任何关于厚度的判断都不可靠。

## 练习与验收标准

练习一：在同一条人声上做旁通与轻推、重推几版，匹配响度后盲听。验收标准是你能说出峰值变圆与起砂的分界，并说明这来自驱动量而非插件名字。

练习二：比较对称与不对称曲线各一版。验收标准是你能指出哪一版偏硬、哪一版偏暖，并把它与三次、二次谐波联系起来。

练习三：在鼓组上开关过采样各做一版。验收标准是你能说明砂砾感是否来自混叠，而不是把任何谐波都当成温暖。

完成这三步后，面对新素材你应该先匹配响度，再找工作点，然后确认有无伪影。如果第一反应是把驱动推满求厚度，回到排查表从匹配响度重新走一遍。

## 相关条目

进一步对照：[[instrument:electric-guitar]]、[[glossary:eq]]、[[glossary:bus]]。
:::

::: en

```image
{"src":"assets/images/prod-saturation-en.svg","alt":"饱和器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Saturation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can find drive, mix and output trim on a plug-in and hear a clean sine or bass change when harmonics are added. You do not need Fourier analysis, but you should know that nonlinearity folds a sine into integer multiples and rounds its peaks. By the end you should explain why saturation is not a synonym for distortion, how curve symmetry decides second or third harmonics, and what comparison on a bass or drum kit tells you that the sound got denser rather than broken and that output trim did not make the effect merely louder.

## What makes it hard

Saturation is often used as a synonym for distortion. It does come from nonlinearity, but the aim is usually not damage, it is extra harmonics and rounded peaks that make a sound sit forward at the same loudness.

The difficulty is that both share the same physics but serve different goals. Reaching for a saturator as if it were a distortion pedal is usually not a question of the wrong tool but of too much drive. Saturation aims to make a sound more solid and continuous while keeping its outline; distortion often aims to change the outline itself. Confusing them gives you grit where you wanted glue and smoothness where you wanted edge. The criterion is always the listening goal, not the name on the plug-in.

## The mechanism

The signal passes through a curved transfer function, and a sine wave gains integer multiples of its frequency. A symmetric curve produces mostly third harmonic and sounds hard; an asymmetric one adds second harmonic and reads warmer. More input means more harmonics and soft peak clipping, so dynamics tighten naturally. Digital versions need oversampling, or high harmonics fold back as aliasing.

The shape of the curve decides the harmonic makeup: symmetric curves favour third harmonic and sound hard or transistor-like; asymmetric ones bring out second harmonic and read warmer, closer to valve character. More input drives more of the signal through the curve, enriching harmonics and softening peaks, so dynamics tighten on their own. Digital implementations have an extra trap: without oversampling, high harmonics generated by the curve fold back into the audible band as aliasing, heard as grit rather than warmth. This section explains why a light push solidifies and a heavy push grits; the controls only move the working point along the curve.

## From numbers to sound

Drive sets the level into the curve, mix controls dry and wet, and output trim stops the effect from being just louder. A light push solidifies a vocal; a heavy push makes cymbals sandy. Bass gains midrange presence after saturation.

Each control does one job: drive sets the working point, mix sets the dry-to-wet ratio, and output trim separates "more solid" from "louder". A light push solidifies a voice because low harmonics fill the mids; a heavy push makes cymbals sandy because high harmonics crowd or alias. Bass becomes more audible in the midrange after saturation — a harmonic illusion, not real added low end. These degrees are starting examples judged by ear: the criterion is whether thickness and clarity improve, not what the display reads.

## What the ear should catch

Hear a clean sine or bass first, then add saturation and notice the new harmonics and rounded peaks. Use a small amount on drums and hear whether the kit gets denser rather than broken.

```audiolab
{"type": "instrument", "gm": "Overdriven Guitar", "synth": "plucked", "phrase": ["E2", "E2", "G2", "A2"], "label": "Overdriven guitar", "label_en": "Overdriven guitar", "hint": "先听干声，再想象轻推与重推的差别", "hint_en": "Hear it dry, then imagine a light and a heavy push"}
```

This overdriven guitar supplies material only; it does not switch the saturation applied to what you hear. To check the effect, make bypassed, light and heavy versions of the same dry source in the DAW, match loudness with output trim, then listen for new harmonics, rounded peaks and whether cymbals turn sandy. An unmatched comparison tells you only which is louder, not whether the saturation fits.

## Easy to get wrong

That saturation is a distortion pedal; that more drive is better without output compensation; that saturation hides mud.

Using saturation as a distortion pedal gives grit where you wanted glue. Thinking more drive is better, without output compensation, produces louder rather than more solid. Using saturation to hide mud pushes the problem one layer down: mud comes from a crowded spectrum or uncontrolled lows, and saturation adds harmonics on top, making the mix muddier. Another common misjudgement is treating "louder" as "thicker". Output trim exists to separate the two, so match loudness whenever you compare.

## Actionable steps

1. Pin one vocal, bass or drum passage, keep a clean bypassed version, and turn on output trim so loudness differences do not confuse the judgement.
2. Start at light drive and increase in steps, matching loudness at each, listening for rounded peaks and fuller mids.
3. Check the harmonic tendency from curve symmetry: asymmetric for warmer, symmetric for harder; change one thing at a time.
4. On cymbal-heavy material, confirm whether oversampling is on and hear whether grit comes from aliasing.
5. Use a small amount on the drum bus and hear whether the kit gets denser rather than broken; if it breaks, reduce drive.
6. Start mix at a small value and see whether parallel dry keeps the original attack and outline.

## A concrete case

Case one: a vocal you want more solid. A checkable approach is to start at light drive and step up, matching loudness and listening only for fuller mids and rounded peaks; if it grits, you have passed the range you needed.

Case two: a bass is inaudible on small speakers. Add a little saturation so harmonics fill the mids, then compare at matched loudness; judge whether it is genuinely easier to hear rather than simply louder.

Case three: cymbals turn sandy after drum-bus saturation. Confirm oversampling first, then reduce drive; change one thing at a time to tell aliasing from dense harmonics.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| The sound only gets louder | Whether output trim is working | Loudness mistaken for thickness | Match loudness and redo the comparison |
| Cymbals and sibilance turn sandy | Whether oversampling is on | High-harmonic aliasing | Enable oversampling or lower drive |
| A vocal hardens instead of solidifying | Whether drive is too high | Working point in heavy-drive range | Reduce drive and listen step by step |
| The mix gets muddier | Whether mud is being masked | Harmonics added to a crowded band | Fix the band and lows before saturating |
| The bass outline is lost | Whether harmonics are too dense | Low harmonics stacked | Reduce drive or blend dry signal |

Match loudness first, then drive, then oversampling, and only then harmonic preference. With mismatched loudness, no judgement about thickness is reliable.

## Exercises and acceptance

Exercise one: from one vocal, make bypassed, light and heavy versions and listen blind at matched loudness. You pass when you can name the point where peaks round off and where grit begins, and say it came from drive rather than the plug-in's name.

Exercise two: compare symmetric and asymmetric curves. You pass when you can say which is harder and which warmer, and link that to third and second harmonics.

Exercise three: on a drum kit, make versions with oversampling on and off. You pass when you can say whether grit came from aliasing rather than calling every harmonic warmth.

With these done, new material should first prompt matched loudness, then a working point, then an artefact check. If your first move is to push drive to maximum for thickness, go back to the check table and start from matched loudness.

## Related entries

See also: [[instrument:electric-guitar]], [[glossary:eq]], [[glossary:bus]].
:::

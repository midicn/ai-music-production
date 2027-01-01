---
id: pitch-correction
site: prod
cat: A7
title: 音高修正
title_en: Pitch Correction
summary: 修音高改的不只是音准，还有滑音、颤音与共振峰。
summary_en: Pitch correction moves more than tuning; it touches glides, vibrato and formants.
level: standard
tags: [效果器, 修音, 人声, 共振峰, 滑音]
tags_en: [effects, pitch correction, vocals, formants, glides]
alias: [音高修正, 修音, 自动修音, pitch correction, vocal tuning]
links:
  - "[[instrument:auto-tune]]"
  - "[[glossary:pitch]]"
  - "[[instrument:voice]]"
instances:
  - mutopia-000546 | 人声长音与钢琴伴奏，修音痕迹在长音尾巴上最容易听出
  - mutopia-000690 | 声乐线条多为半音级进，硬调会把滑音切成阶梯
  - essen-000517 | 单声部民歌旋律，没有伴奏掩盖，修音对滑音的改变很清楚
sources:
  - Zölzer, Udo，DAFX — Digital Audio Effects（Wiley）— 音高移位与共振峰处理章节核对，未引用
  - Sound On Sound, pitch correction explained — 硬调与软调听感描述核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能在 DAW 里给一条人声挂修音插件，找到目标音阶、修正速度、颤音与共振峰这几组控制，也能听出一条旋律里的滑音和颤音。不需要先学基频检测算法，但要知道音高只是其中一件事，滑音、颤音与共振峰会一起被牵动。读完你应该能说明：为什么把表头归零反而让声音僵硬；硬调和软调在音符边界上的差别；以及在一条级进下行的人声上，靠什么对照判断修音有没有把滑音切成半音阶梯、有没有把共振峰留在原处。

## 难在哪

修音高不是把每个音对准十二平均律。它同时改变滑音、颤音与共振峰，处理过头，人声会失去说话般的自然。

真正的难点在于这几件事互相耦合。把基频拉到目标值的同时，音符之间的过渡会被重新安排，颤音的深浅会被抹平或放大，共振峰若跟随移动就会改变音色。人耳对这几种变化极敏感：音准偏一点往往听不出，共振峰错位一点却立刻像换了个人。于是修音的判据几乎从来不是"表头是否归零"，而是"听起来还像不像同一个人在唱"。越依赖视觉反馈，越容易把自然的偏差当成错误清掉。

## 背后的逻辑

工具先检测基频，再通过时间拉伸与重采样把音移到目标。硬调在音符边界瞬间跳变，形成楼梯状的电音；软调用曲线过渡，保留一点滑音。共振峰若不随音高移动，声音会像花栗鼠或变低沉；现代工具把音高与共振峰分开，并允许保留颤音的深度与速率。

硬调与软调的差别，可以理解为修正速度在音符边界上的表现：硬调几乎不等过渡完成就锁定目标，于是两个音之间出现台阶；软调把修正量摊到一段时间里，台阶变成斜坡，滑音因此幸存。共振峰是声道的形状，它决定元音的身份。音高上移而共振峰不动，元音会被拉亮；共振峰跟着移动，元音才保持不变。现代工具把这两条分开，让"音准"和"音色"不再互相绑架，颤音的深度与速率也能单独保留。

## 参数与取舍

先修长音与明显走音，再处理经过音。保留十到二十音分的自然偏差，完全归零反而僵硬。滑音处用曲线，不要用阶梯。合唱或二重唱共用参考音高时要留出差音，否则会出现梳状滤波。修正量以听不出修过为准，而不是以表头归零为准。

这些数字是起点示例，不是处方。十到二十音分的自然偏差之所以要留，是因为真人演唱本就带着围绕目标的微小波动，清掉之后声音会失去生命。滑音处用曲线，等于告诉工具"这是有意的行为，别把它拉直"。二重唱留差音这一点尤其容易被忽略：两条人声被修到完全同一个音高、同一个相位关系时，叠加会出现梳状滤波，声音变空、变薄。判断的顺序也应倒过来：先确定"听不出修过"，再看表头；表头只是过程提示，不是目标。

## 耳朵要抓的点

长音尾巴是否变平，滑音是否被切成半音，共振峰是否随音高移动，二重唱是否出现空洞的合唱效应。

```audiolab
{"type":"instrument","gm":"Voice Oohs","synth":"vocal","phrase":["A3","G3","F3","E3","D3","C3"],"label":"级进下行的人声","label_en":"A descending vocal line","hint":"先听音与音之间的滑动，再想象每一步被瞬间对齐成半音阶后的僵硬","hint_en":"Hear the slide between notes first, then imagine each step snapped instantly to the chromatic scale"}
```

这段级进下行只提供人声线条素材，没有加载修音。要核查修正的痕迹，必须在 DAW 里对同一条干声做旁通与修正两版，匹配响度后逐项听：长音尾巴有没有被拉平、音与音之间的滑动有没有变成台阶、共振峰有没有跟着音高走。不匹配的对照只会听出谁更响，无法判断修音是否自然。

## 容易弄错的

以为修音一定难听。轻量修正几乎不可闻，真正难听的是共振峰不动与零偏差。修音也不只用于人声，独奏管乐同样常见。

把修音等同于电音，来自对极端设置的印象。轻量修正几乎不可闻，真正暴露痕迹的通常是两件事：共振峰被冻结造成的音色突变，以及所有偏差被清零造成的僵硬。修音的对象也不限于人声：独奏管乐的滑音、颤音与共振峰结构和人声相似，同样会被处理。还有一点常被忽略——修音无法替代音准本身。如果演唱者在明确的目标音上持续偏低很多，修音只能把结果拉过去，听感上仍缺乏稳定感，回到演唱或乐句理解往往更根本。

```image
{"src":"assets/images/prod-pitch-correction.svg","alt":"音高修正的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pitch Correction: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 固定一条人声素材，保留干声旁通版本，并把目标音阶设为演唱实际所在的调。
2. 先只处理长音与明显走音，把修正速度设到较软的一档作为起点，做一次旁通对照。
3. 检查共振峰控制：让共振峰跟随音高，逐档听元音是否保持；若出现花栗鼠或低沉感，回到这一项调整。
4. 在滑音处降低修正速度或改用曲线过渡，确认音与音之间的滑动没有被切成半音阶梯。
5. 保留十到二十音分的自然偏差作为起点，匹配响度后再判断是否还需要更多修正。
6. 若是二重唱或合唱，给两条人声留出音高差，做一次单声道检查确认没有梳状滤波。

## 具体案例

场景一：一条级进下行的声乐线条。可核查的做法是对同一干声做硬调与软调两版，匹配响度后只比较音符边界：硬调出现台阶，软调保留斜坡。判断依据是这段对照，不是速度百分比。

场景二：人声长音在修音后变平。先把修正速度调软，再检查共振峰是否跟随；每次只改一项，否则无法区分是速度还是共振峰造成的僵硬。

场景三：二重唱出现空洞的合唱效应。让两条人声的目标音高保留一点差异，做单声道检查，看梳状滤波是否消失。若消失，问题在修音过度对齐，而不是混响或均衡。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 音被切成半音阶梯 | 修正速度与滑音处理 | 硬调在边界瞬间锁定 | 调软速度或改用曲线过渡 |
| 声音像花栗鼠或变低沉 | 共振峰是否跟随 | 音高移动而共振峰冻结 | 让共振峰跟随音高，逐档听元音 |
| 长音失去自然波动 | 自然偏差是否被清零 | 偏差设得过小 | 保留十到二十音分作为起点 |
| 二重唱变空变薄 | 两条人声的音高差 | 修到完全对齐产生梳状滤波 | 留出音高差，做单声道检查 |
| 修音后仍显音准不稳 | 演唱与目标音的关系 | 用修音替代音准本身 | 回到演唱或乐句理解上处理 |

排查顺序建议为：先确认共振峰，再确认修正速度，然后确认自然偏差，最后才讨论修音量。表头归零不是终点；任何一项没核实，都不能凭数值宣布完成。

## 练习与验收标准

练习一：在同一条级进下行素材上做硬调与软调两版，匹配响度后盲听。验收标准是你能指出哪一版出现台阶、哪一版保留滑动，并说明判断来自哪一次对照。

练习二：固定修正速度，只改共振峰跟随做一次对照。验收标准是你能说出共振峰改变的是元音身份而不是音高。

练习三：在一条人声长音上保留十到二十音分偏差，再做一版归零对照。验收标准是你能说明哪一版更自然，并指出自然偏差留在哪里。

完成这三步后，面对新素材你应该先确定"听不出修过"这个目标，再回头调参数。如果第一反应是把表头全部拉到零，回到排查表从共振峰重新走一遍。

## 相关条目

进一步对照：[[instrument:auto-tune]]、[[glossary:pitch]]、[[instrument:voice]]。
:::

::: en

```image
{"src":"assets/images/prod-pitch-correction-en.svg","alt":"音高修正的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pitch Correction: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can put a pitch-correction plug-in on a vocal in your DAW, find scale, correction speed, vibrato and formant controls, and hear the glides and vibrato in a melodic line. You do not need pitch-detection theory, but you should know that pitch is only one of the things being moved — glides, vibrato and formants move with it. By the end you should explain why zeroing the display makes a voice stiff, how hard and soft tuning differ at note boundaries, and what comparison tells you on a descending vocal line whether a glide has become a semitone staircase or a formant has been left behind.

## Where it gets hard

Pitch correction is not just aligning every note to equal temperament. It also moves glides, vibrato and formants, and past a point the voice loses its spoken naturalness.

The difficulty is that these things are coupled. Pulling the fundamental toward a target also rearranges the transition between notes, smooths or enlarges vibrato, and shifts formants if they are allowed to follow. The ear is unusually sensitive to these changes: a small pitch error often passes unnoticed, while a slightly wrong formant immediately sounds like a different person. The criterion is therefore almost never "is the display at zero" but "does this still sound like the same person singing". The more you trust the visual feedback, the more likely you are to erase natural deviation as if it were error.

## The logic behind it

The tool estimates the fundamental, then shifts it with time stretching and resampling. Hard tuning jumps at note boundaries and produces the familiar stair-step effect; soft tuning glides on a curve and keeps some portamento. If formants do not move with pitch, the result sounds like a chipmunk or a giant; modern tools separate pitch from formant and let vibrato depth and rate survive.

Hard and soft tuning differ in how correction speed behaves at a note boundary: hard tuning locks to the target before the transition finishes, producing steps; soft tuning spreads the change over time, turning steps into ramps so the glide survives. A formant is the shape of the vocal tract and decides vowel identity. Raise pitch with formants fixed and the vowel brightens; move formants with pitch and the vowel holds. Modern tools separate the two so pitch and timbre no longer hold each other hostage, and vibrato depth and rate can be preserved on their own.

## Settings and trade-offs

Fix long notes and obvious errors first, then passing notes. Keep ten to twenty cents of natural deviation; zero is stiff. Use curves on glides, never steps. When a duet shares a reference pitch, leave some detune or a comb filter appears. Judge by whether the correction is audible, not by whether the display reads zero.

These figures are starting examples, not prescriptions. The ten to twenty cents of natural deviation are worth keeping because a real voice carries small waves around the target; removing them removes life. Using a curve on a glide tells the tool "this is intentional, do not straighten it". Leaving detune in a duet is especially easy to miss: when two voices are corrected to exactly the same pitch and phase relationship, their sum produces comb filtering and sounds hollow and thin. Reverse the usual order: decide "the correction is inaudible" first, then look at the display. The display is a process hint, not the goal.

## What the ear catches

Whether long notes flatten out, whether glides become semitone steps, whether formants follow the pitch, and whether a duet develops a hollow chorus effect.

```audiolab
{"type": "instrument", "gm": "Voice Oohs", "synth": "vocal", "phrase": ["A3", "G3", "F3", "E3", "D3", "C3"], "label": "A descending vocal line", "label_en": "A descending vocal line", "hint": "先听音与音之间的滑动，再想象每一步被瞬间对齐成半音阶后的僵硬", "hint_en": "Hear the slide between notes first, then imagine each step snapped instantly to the chromatic scale"}
```

This descending line supplies vocal material only; no correction is loaded. To check the trace of correction, make bypassed and corrected versions of the same dry take in the DAW, match loudness, then listen item by item: whether the long-note tail has flattened, whether the slides between notes have become steps, and whether formants followed the pitch. An unmatched comparison tells you only which version is louder, not whether the correction is natural.

## Common misconceptions

That correction always sounds bad. Light correction is nearly inaudible; what sounds bad is frozen formants and zero deviation. Correction is not only for voices either; solo winds receive it just as often.

Equating correction with a robotic sound comes from memories of extreme settings. Light correction is nearly inaudible; what exposes the process is usually frozen formants causing a timbral jump, or all deviation cleared into stiffness. Correction is not limited to voices: solo wind instruments have glides, vibrato and formant structures similar to the voice and are treated the same way. One more point is often missed — correction cannot replace intonation itself. If a singer sits far below the target consistently, correction pulls the result there but the sense of stability is still absent; returning to the singing or the phrasing is often the more fundamental fix.

## Actionable steps

1. Pin one vocal passage, keep a bypassed dry version, and set the target scale to the key the singer is actually in.
2. Treat long notes and obvious errors first, set correction speed to a softer setting as a starting point, and compare with bypass.
3. Check the formant control: let formants follow pitch and listen in steps for whether the vowel holds; if the voice turns chipmunk-like or deep, return to this control.
4. Lower correction speed or switch to a curve on glides, confirming the slide between notes has not become a semitone staircase.
5. Keep ten to twenty cents of natural deviation as a starting point, match loudness, then decide whether more correction is needed.
6. For a duet or chorus, leave a small pitch difference between voices and run a mono check for comb filtering.

## A concrete case

Case one: a descending vocal line. A checkable approach is to make hard- and soft-tuned versions of the same dry take, match loudness and compare only the note boundaries: hard tuning shows steps, soft tuning keeps ramps. The evidence is that comparison, not a speed percentage.

Case two: a long note flattens after correction. Soften the speed first, then check whether formants are following; change one thing at a time or you cannot tell which control caused the stiffness.

Case three: a duet turns hollow. Leave a small difference between the two target pitches and run a mono check to see whether the comb filtering disappears. If it does, the problem was over-correction toward alignment, not reverb or EQ.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Notes become a semitone staircase | Correction speed and glide handling | Hard tuning locks at the boundary | Soften speed or use a curve |
| The voice turns chipmunk-like or deep | Whether formants follow | Pitch moved while formants froze | Let formants follow and listen in steps |
| A long note loses natural movement | Whether deviation was zeroed | Deviation set too small | Keep ten to twenty cents as a starting point |
| A duet turns hollow and thin | Pitch difference between voices | Over-correction into alignment | Leave detune and check in mono |
| Correction still sounds unstable | Relationship of singing to target | Using correction instead of intonation | Work on the singing or the phrasing |

Check formants first, then correction speed, then natural deviation, and only then the amount of correction. A zeroed display is not a finish line; until each item is checked, the numbers cannot declare the job done.

## Exercises and acceptance

Exercise one: from one descending passage, make hard- and soft-tuned versions and listen blind at matched loudness. You pass when you can say which version shows steps and which keeps slides, and name the comparison behind the judgement.

Exercise two: hold speed fixed and compare once changing only formant following. You pass when you can say that formants change vowel identity rather than pitch.

Exercise three: on one long note, keep ten to twenty cents of deviation and compare with a zeroed version. You pass when you can say which sounds more natural and point to where the deviation sits.

With these done, a new passage should first prompt the goal "the correction is inaudible", then a return to the controls. If your first move is to drag every display to zero, go back to the check table and start from formants.

## Related entries

See also: [[instrument:auto-tune]], [[glossary:pitch]], [[instrument:voice]].
:::

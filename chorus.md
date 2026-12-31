---
id: chorus
site: prod
cat: A7
title: 合唱效果
title_en: Chorus
summary: 几毫秒的延迟摆动如何造出宽度，速率与深度又该怎么听。
summary_en: How a few milliseconds of modulated delay create width, and how rate and depth change what you hear.
level: core
tags: [效果器, 调制, 宽度, 听感]
tags_en: [effects, modulation, width, listening]
alias: [合唱, 合唱效果, 合声, chorus]
links:
  - "[[glossary:delay]]"
  - "[[glossary:bus]]"
  - "[[instrument:electric-guitar]]"
instances:
  - pdmx-000070 | 弦乐长音持续稳定，合唱的轻微音高摆动与加宽最容易听出
  - oga-000009 | 游戏场景铺底音色本来就宽，加合唱后能判断宽度是否过头
  - mutopia-001412 | 钢琴与弦乐混合，低音区加合唱后是否失焦一听便知
sources:
  - Udo Zölzer, DAFX.
  - Sound On Sound, chorus and vibrato explained.
  - "https://en.wikipedia.org/wiki/Special:Search?search=Chorus · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
合唱听起来像变宽了，于是常被归进空间效果的抽屉。它其实靠的是几毫秒级的时间摆动，让同一条信号与自己错开，产生音高与相位的微小差别。明白这一点，速率、深度和湿声比例就不再是玄学旋钮。

## 读者前提与学习目标

读这一条前，应已知道延迟是把信号推迟一段时间再叠加，也明白调制是用一个慢速信号周期性改变参数。不必会推导梳状滤波公式，但要能听出音高起伏和两侧差异。读完应能做到：说清合唱与混响、颤音的区别；在干声和浅速合唱之间做可靠比较；判断低频使用该效果后单声道是否还成立。相关术语可回查 [[glossary:delay]] 与 [[glossary:bus]]，吉他音色背景可回查 [[instrument:electric-guitar]]。

## 起点：一个问题

合唱效果听起来像「变宽了」，于是常被当成空间效果。它其实靠的是几毫秒级的时间摆动，让同一条信号与自己错开，产生音高与相位的微小差别。

把它当混响，就会用混响的思路去调，期待它给出房间感，结果只得到摆动和梳状滤波。把它当颤音，又会把速率调得太快，让钢琴听起来走音。先认清它是调制延迟，再谈参数，才不会走弯路。

## 它怎么工作

输入分成两路，一路干燥，一路经过 15–35 ms 的延迟，延迟时间被 0.1–3 Hz 的 LFO 缓慢调制。延迟变短时音高略升，变长时略降，两路相加产生梳状滤波；多声部合唱用几个相位不同的 LFO，让摆动不整齐。湿声越多，直达声被削弱得越明显。

15–35 ms 和 0.1–3 Hz 是常见的起点区间，不是硬边界：更短的时间偏向镶边，更长的偏向回声。延迟时间变化时，叠加处的相位关系不断变化，于是产生梳状滤波；多声部模式用几个相位不同的 LFO，让摆动不整齐，听感更像多人齐唱。湿声比例升高意味着延迟支路占比增大，直达声相对被削弱，音高摆动就更明显。理解这层因果，调节时就知道每个旋钮在改什么。

```image
{"src":"assets/images/prod-chorus.svg","alt":"合唱效果的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Chorus: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 选一条音高稳定、频谱不太复杂的素材，如长音弦乐或清音吉他。
2. 先听干声，记住原始的宽度和音高稳定度。
3. 以较慢速率、较浅深度加入合唱，只判断宽度和轻微摆动是否自然。
4. 逐步提高速率或深度，记录钢琴开始像走音、低频开始散开的临界点。
5. 切到立体声模式时，把结果折成单声道检查是否变空或相位抵消。
6. 回到素材本身，确认效果服务于内容而不是盖住内容。

## 旋钮与耳朵

速率低、深度浅时像双轨录音，适合人声与弦乐；速率快、深度大就接近颤音，钢琴会显得走音。立体声模式把两路分到左右，宽度立刻增加；低频不做单声道处理会散开。

慢速浅度的合唱接近双轨录音，是最常用的起点；速率或深度上去后就进入颤音 territory，钢琴这种音高明确的乐器会显得走音。立体声模式把两路分到左右，宽度立刻增加，但也带来单声道兼容问题：低频若不做单声道处理，折叠后会因为相位差而变薄甚至抵消。湿声比例不是越大越宽，过大反而让直达声失去焦点。把每个旋钮的结果都回到素材上判断，比记住某个推荐值更有效。

## 具体案例

pdmx-000070 是持续稳定的弦乐长音，合唱的轻微音高摆动与加宽在这类素材上最容易听出，可按 ID 检索核对。用它做干湿对照，能清楚听到摆动从哪里开始变得不自然。

oga-000009 是游戏场景铺底音色，本来就宽，加合唱后正好判断宽度是否过头——这类素材提醒我们，宽度不是越多越好。mutopia-001412 是钢琴与弦乐混合，低音区加合唱后是否失焦一听便知，适合用来检验单声道兼容。三条素材都真实存在，分别对应长音、宽铺底和混合低音三种典型场景。

## 耳朵要抓的点

用清音电吉他弹一个长音，先听干声，再加合唱，注意音高轻微起伏与两侧差异。换到低音区，听它是否开始失焦。

听音高起伏时，盯住一个持续音比盯住复杂和弦更容易；听两侧差异时，交替检查左右声道再折成单声道。还要在整段播放中回听一次，确认摆动不会让原本稳定的声部显得游移。下面这段清音吉他就是为此准备的：先听干声，再加浅速合唱，把注意力放在音高是否起伏、两侧是否不同，以及折叠成单声道后宽度是否塌掉。短素材适合练判断，真正的取舍仍要在完整段落里做。

```audiolab
{"type":"instrument","gm":"Electric Guitar (clean)","synth":"plucked","phrase":["E3","B3","E4","G4"],"label":"清音吉他","label_en":"Clean guitar","hint":"先听干声，再加浅速合唱","hint_en":"Hear it dry, then add a slow, shallow chorus"}
```

## 失败案例与排查

| 现象 | 先查什么 | 处理方向 |
|---|---|---|
| 把合唱当混响用 | 期待的是房间感还是宽度 | 改用混响做空间，合唱只做摆动与宽度 |
| 以为声部越多越厚 | 多 LFO 是否造成摆动混乱 | 回到两声部，确认厚来自素材而非数量 |
| 低频大量使用不查单声道 | 折叠后是否变空或抵消 | 低频保持单声道，缩小处理范围 |
| 钢琴听起来走音 | 速率或深度是否过高 | 降低速率与深度，回到浅速起点 |
| 湿声比例过大，直达声失焦 | 干湿比例是否失衡 | 降低湿声，保留直达声焦点 |
| 比较时响度不一致 | 是否匹配电平 | 匹配后再判断宽度与音质 |

## 容易弄错的

把合唱当混响；以为声部越多越厚；在低频上大量使用却不检查单声道。把空间效果与调制效果混为一谈，会让调节目标从一开始就错；把数量当质量，则会让摆动变得混乱而不是更自然。

## 练习与验收标准

做三个练习。第一，取一段弦乐长音，先听干声，再以慢速浅度加入合唱，记录宽度和摆动开始可闻的起点。第二，逐步提高速率与深度，找出钢琴开始像走音的临界点，说明它和颤音的区别。第三，在低频素材上加入合唱，分别听立体声和折叠单声道的结果，判断是否需要把低频保持单声道。

验收标准是：能用一句话说清合唱、混响和颤音各自的机制；能在干湿比较中可靠指出音高起伏与宽度变化；能在低频使用时主动做单声道检查。做到这三点，合唱就从制造宽度的万能效果变成了有边界的调制工具。
:::

::: en
Chorus sounds like width, so it gets filed under space effects. It really works through a few milliseconds of time wobble, running a signal against a delayed copy to create tiny differences in pitch and phase. Once you see that, rate, depth and wet mix stop being mysterious knobs.

```image
{"src":"assets/images/prod-chorus-en.svg","alt":"合唱效果的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Chorus: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Reader prerequisites and learning goals

Before reading, know that delay puts a signal off in time and sums it back, and that modulation uses a slow control signal to change a parameter periodically. You need not derive comb-filter equations, but you should hear pitch movement and differences between sides. By the end you should be able to: tell chorus from reverb and vibrato; compare dry and a slow shallow chorus reliably; and decide whether low-frequency use survives mono fold-down. Revisit [[glossary:delay]] and [[glossary:bus]] for terminology, and [[instrument:electric-guitar]] for guitar background.

## Starting point: a problem

Chorus sounds like width, so it is often filed as a space effect. It really works through a few milliseconds of time wobble, running a signal against a delayed copy and creating tiny differences in pitch and phase.

Treat it as reverb and you will tune it expecting a room, getting only wobble and comb filtering instead. Treat it as vibrato and the rate goes too fast, making a piano sound out of tune. Recognise it as modulated delay first, then discuss parameters, and you avoid the detour.

## How it works

The input splits into a dry path and a copy delayed by 15 to 35 ms, with the delay time modulated by a 0.1 to 3 Hz LFO. A shorter delay raises pitch slightly and a longer one lowers it, and summing the two paths creates comb filtering. Multi-voice chorus uses several LFOs at different phases so the wobble is not uniform. More wet signal weakens the direct sound.

The 15 to 35 ms and 0.1 to 3 Hz ranges are common starting points, not hard boundaries: shorter leans toward flanging, longer toward echo. As delay time changes, the phase relation at the sum keeps moving, producing comb filtering; multi-voice mode uses several LFOs at different phases so the wobble is uneven and resembles a group of singers. A higher wet proportion means the delayed branch dominates and the direct sound is relatively weakened, making pitch movement more obvious. With that causality in mind, each knob's effect becomes predictable.

## Actionable steps

1. Pick a source with a stable pitch and not too complex a spectrum, such as sustained strings or clean guitar.
2. Listen dry first and note the original width and pitch stability.
3. Add chorus at a slow rate and shallow depth, judging only whether width and gentle wobble sound natural.
4. Raise rate or depth gradually, noting where a piano starts to sound out of tune and low frequencies start to spread.
5. In stereo mode, fold the result to mono and check for thinning or phase cancellation.
6. Return to the material and confirm the effect serves it rather than covering it.

## Knobs and ears

Slow and shallow reads as double tracking, good on vocals and strings. Fast and deep approaches vibrato, and a piano starts to sound out of tune. Stereo mode splits the paths left and right for instant width; low frequencies spread apart unless they are kept mono.

A slow, shallow chorus resembles double tracking and is the usual starting point; raise rate or depth and you enter vibrato territory, where a pitch-definite instrument like piano sounds out of tune. Stereo mode splits paths left and right for instant width but raises a mono-compatibility issue: low frequencies, if not kept mono, thin out or cancel when folded down. A larger wet mix is not automatically wider; too much makes the direct sound lose focus. Judge each knob's result against the material rather than memorising a recommended value.

## Concrete cases

pdmx-000070 is sustained, stable string notes, where chorus's slight pitch wobble and widening are easiest to hear. Check it by ID and use it for a dry/wet comparison to hear where the wobble starts to sound unnatural.

oga-000009 is a game-scene pad already wide, so adding chorus shows whether width goes too far — a reminder that width is not the more the better. mutopia-001412 is a piano-and-strings mix where low-register chorus may lose focus, ideal for checking mono compatibility. All three are real entries covering sustained notes, wide pads and mixed low registers.

## What the ear should catch

Hold a long note on a clean electric guitar, first dry, then with chorus, and notice the slight pitch movement and the difference between sides. Move down to the low register and hear whether it starts to lose focus.

For pitch movement, a sustained note is easier to judge than a complex chord; for side differences, check left and right alternately and then fold to mono. The clean guitar below is prepared for exactly this: hear it dry, then add a slow, shallow chorus.

```audiolab
{"type": "instrument", "gm": "Electric Guitar (clean)", "synth": "plucked", "phrase": ["E3", "B3", "E4", "G4"], "label": "Clean guitar", "label_en": "Clean guitar", "hint": "先听干声，再加浅速合唱", "hint_en": "Hear it dry, then add a slow, shallow chorus"}
```

## Failure cases and troubleshooting

| Symptom | Check first | Direction |
|---|---|---|
| Chorus used as reverb | Whether you expect room or width | Use reverb for space; chorus for wobble and width only |
| More voices assumed to mean more thickness | Whether multiple LFOs make wobble chaotic | Return to two voices; let the material, not count, create thickness |
| Heavy bass use without mono check | Whether fold-down thins or cancels | Keep lows mono, narrow the processing range |
| Piano sounds out of tune | Rate or depth too high | Lower rate and depth back to a slow shallow start |
| Direct sound loses focus | Wet mix too high | Reduce wet mix and keep the direct sound in focus |
| Loudness differs between comparisons | Levels matched? | Match levels before judging width and tone |

## Easy to get wrong

That chorus is reverb; that more voices mean more thickness; that heavy use on bass is safe without a mono check. Confusing space with modulation sets the wrong tuning goal from the start, and treating quantity as quality makes the wobble chaotic rather than natural.

## Exercises and acceptance criteria

Run three exercises. First, take a sustained string note, listen dry, then add a slow shallow chorus and note the starting point where width and wobble become audible. Second, raise rate and depth until a piano begins to sound out of tune, and explain the difference from vibrato. Third, add chorus to low-frequency material, listen in stereo and folded mono, and decide whether the lows must stay mono.

The acceptance criteria are these: you can describe chorus, reverb and vibrato in one sentence each; you can point to pitch movement and width changes in a dry/wet comparison; and you check mono compatibility proactively on low frequencies. Reach that point and chorus turns from a universal width effect into a modulation tool with clear boundaries.
:::

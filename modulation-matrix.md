---
id: modulation-matrix
site: prod
cat: B3
title: 调制矩阵
title_en: The Modulation Matrix
summary: 把 LFO、包络与力度指派给任意目标，声音才会自己动。
summary_en: Route LFOs, envelopes and velocity to any destination, and a static patch starts to move.
level: standard
tags: [合成, 调制, LFO, 包络]
tags_en: [synthesis, modulation, lfo, envelope]
alias: [调制矩阵, 调制路由, mod matrix, modulation routing]
links:
  - "[[glossary:synthesizer]]"
  - "[[instrument:moog-modular]]"
  - "[[instrument:prophet-5]]"
  - "[[period:modern]]"
instances:
  - oga-000329 | 合成铜管单独写入两百余个 CC1，调制轮只作用于这一层
  - oga-000327 | 弯音事件密集，音高作为调制目标被反复推动
  - oga-000270 | 多条通道各自写入 CC91 与 CC93，混响与合唱深度分开控制
sources:
  - Gordon Reid, Sound On Sound Synth Secrets.
  - Curtis Roads, The Computer Music Tutorial.
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
一个音色为什么会在按住不放时慢慢变亮、变宽或颤动？如果每个旋钮只能固定一个值，声音就是死的。调制矩阵解决的正是「让谁去推谁」这件事。

## 起点：一个问题

静态音色的每个旋钮都固定在一个值，按住不放时声音完全不变。真实乐器不是这样：音头亮度会衰减，颤音会慢慢加深，重音会更亮。调制矩阵把这些变化写成可指派的连接，而不是把每种变化做成单独的功能。判断要不要用矩阵的标准是「这个音在持续过程中需要几处变化」：一处可以用一个旋钮加一个 LFO，多处就需要矩阵统一管理。模块合成器用线缆连接，软件合成器用表格或下拉菜单表示，本质都是同一件事。

## 一层层看原理

矩阵把调制源与调制目标两两相连，交点上的量就是深度。常见源有 LFO、ADSR 包络、力度、键位、调制轮与触后；常见目标有音高、截止、音量、声像、脉宽与效果发送。深度可正可负，负值让方向反过来。一个源可以同时推多个目标，一个目标也可以被多个源叠加。模块化合成器用线缆完成这件事，软件合成器把它做成一张表格或一串下拉菜单。把判据落到三个维度上：源决定变化的时间形状，LFO 是周期，包络是一次性轨迹，力度是按键瞬间的值；目标决定听感落在哪里，推音高是颤音，推截止是明暗变化，推音量是震音；深度决定幅度，正负决定方向，叠加决定总和。多个源推同一目标时，代数和可能超过目标范围，因此要留余量。

## 旋钮与耳朵

颤音是 LFO 推音高，深度小、速度快；滤波摆动是 LFO 推截止，速度慢时像呼吸。包络推音高会得到打击乐式的下滑音；力度推截止会让重音更亮。深度过大时目标会撞到边界，产生卡住或失真。多个源叠加时要留余量，否则一个占满，另一个就听不见。听辨时先固定一个源，逐个试它的目标，记下每个目标对应的听感词：音高是抖，截止是明暗，音量是轻重，声像是左右。再把同一目标换成不同源，听时间形状的变化：LFO 是循环，包络是一次性，力度随按键而变。源、目标、深度三者都能说出名字，才算读懂矩阵。

## 耳朵要抓的点

先听长音上的颤音，判断它是音高在动还是音量在动；再听铺底的明暗是否周期性起伏；最后听重音与轻音的音色差，判断力度是否被指派到截止。能说出「哪个源在推哪个目标」，就听懂了矩阵。判断力度路由有一个简单办法：弹同一音高的重音与轻音，如果只有音量不同，力度只推了音量；如果重音明显更亮，力度还推了截止。判断包络路由则听音头之后的变化方向：亮度下降是包络推截止的常见形状。把每次判断写成「源→目标」的一行记录，比笼统的「声音在动」有效得多。

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["A3","E4","A4","E5"],"label":"一个 LFO 推两个目标","label_en":"One LFO pushing two destinations","hint":"先听长音，再想象 LFO 同时推音高与截止；颤音很浅，明暗起伏很慢，两者速度可以分开","hint_en":"Hear the held note, then imagine one LFO pushing pitch and cutoff at once; the vibrato is shallow and the brightness moves slowly, so the two depths stay separate"}
```

## 容易弄错的

以为调制就是加效果器；以为源越多越好；忽略负深度与叠加，结果调不出想要的方向。调制改变的是音源内部参数，效果器处理的是已经发出的声音，两者作用点不同，混用会走很多弯路。源越多不一定越好，多个源叠加会互相抵消或占满余量，反而听不出层次。负深度常被忽略，它是让方向反转的关键，例如同一个 LFO 想让截止向下走就需要负值。还有一种错误是把调制轮当成唯一源，力度、键位与触后同样能成为源。

```image
{"src":"assets/images/prod-modulation-matrix.svg","alt":"调制矩阵的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Modulation Matrix: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

先清空所有路由，只留一条：LFO 推截止，深度从零慢慢加，听明暗起伏何时出现。再保持目标不变，把源换成包络，听一次性轨迹与周期循环的区别。然后加第二条路由，让力度推截止，弹重音与轻音比较亮度差。接着把其中一个深度改成负值，确认运动方向反转。最后叠两条源推同一目标，逐步增加深度，找出开始失真的临界点。每一步都写下「源→目标，深度正负，听感词」，形成可对照的记录表。

## 常见故障定位

按听感回查，先确认路由是否存在，再谈深度与方向。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 声音完全不动 | 没有建立路由 | 矩阵里的连接是否存在 | 添加源到目标的连接 |
| 运动方向与预期相反 | 深度符号错了 | 深度正负 | 反转符号 |
| 两个源互相抵消 | 叠加后代数和接近零 | 两条深度的相对符号 | 调整其中一条 |
| 目标卡在边界 | 深度过大 | 深度与目标范围 | 降低深度留余量 |
| 改音色没变化 | 把调制当成效果器 | 目标是内部参数还是效果 | 改在矩阵内指派 |

## 相关条目

进一步对照：[[glossary:synthesizer]]、[[instrument:moog-modular]]、[[instrument:prophet-5]]、[[period:modern]]。
:::

::: en
Why does a held note grow brighter, wider or unsteady? If every knob held one value, the sound would sit still. The modulation matrix answers one question: what pushes what?

```image
{"src":"assets/images/prod-modulation-matrix-en.svg","alt":"调制矩阵的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Modulation Matrix: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers should know an LFO is a slow oscillator, an ADSR envelope describes a level shape over time, and velocity is a numeric value for how hard a key was struck; a synth's modulation panel is enough familiarity. The "what" is a routing table connecting sources to destinations, with a depth at each crossing. The "why" matters because "the sound is moving" must answer who pushes what — saying "added modulation" is neither reproducible nor debuggable. By the end you should answer: what the matrix is, why it animates sound, how to hear which source pushes which destination, and where mistakes hide. All four keep modulation distinct from effects.

## Starting point: a problem

A static patch holds every knob at one value, so a sustained note never changes. Real instruments do: brightness decays after the attack, vibrato deepens, accents brighten. The matrix writes these changes as assignable connections instead of building each into a separate feature. The test is how many changes a sustained note needs: one can be a knob plus an LFO, several need a matrix to manage them together. Modular synths use patch cables; software synths use a table or menus — the same idea in different skins.

## Inside the mechanism

A matrix connects sources to destinations, and the amount at each crossing is the depth. Common sources are LFOs, ADSR envelopes, velocity, key position, the mod wheel and aftertouch. Common destinations are pitch, cutoff, level, pan, pulse width and effect send. Depth can be positive or negative. One source may push several destinations, and one destination may sum several sources. Modular synths use patch cables; software synths reduce it to a table. On the three dimensions: the source decides the time shape — an LFO is a cycle, an envelope a one-shot trajectory, velocity a value at keydown; the destination decides where the effect lands — pitch means vibrato, cutoff brightness, level tremolo; depth sets the amount and its sign sets direction, with sums deciding the total. Several sources on one destination can exceed its range, so headroom is needed.

## Knobs and ears

Vibrato is an LFO on pitch, with small depth and fast rate. A filter wobble is an LFO on cutoff, and slowly it reads as breathing. An envelope on pitch gives a percussion-like fall; velocity on cutoff makes accents brighter. Too much depth drives a destination into its limit, where it sticks. When sources sum, leave headroom, or one will hide the other. Fix one source and try its destinations in turn, noting the listening word for each: pitch shakes, cutoff brightens and darkens, level swells, pan moves. Then keep the destination and change the source, hearing the time shape: LFO cycles, envelope happens once, velocity follows the keypress. Naming source, destination and depth is the point.

## What the ear should catch

On a long note, decide whether vibrato moves pitch or level. Then hear whether the pad's brightness rises and falls in a cycle. Finally compare accent and soft notes and judge whether velocity is routed to cutoff. To test velocity routing, play the same pitch loudly and softly: if only level differs, velocity drives level only; if the accent is clearly brighter, velocity also drives cutoff. For envelope routing, listen to the direction after the attack — brightness falling is a common envelope-on-cutoff shape. Write each judgement as a "source to destination" line rather than "it sounds alive".

```audiolab
{"type": "instrument", "gm": "Pad 2 (warm)", "synth": "bowed", "phrase": ["A3", "E4", "A4", "E5"], "label": "One LFO pushing two destinations", "label_en": "One LFO pushing two destinations", "hint": "先听长音，再想象 LFO 同时推音高与截止；颤音很浅，明暗起伏很慢，两者速度可以分开", "hint_en": "Hear the held note, then imagine one LFO pushing pitch and cutoff at once; the vibrato is shallow and the brightness moves slowly, so the two depths stay separate"}
```

## Walkthrough

Clear all routes and create one: LFO to cutoff, raising depth from zero until brightness movement appears. Keep the destination and swap the source to an envelope, hearing one-shot versus cyclic shape. Add a second route, velocity to cutoff, and compare loud against soft. Invert one depth and confirm the direction reverses. Finally stack two sources on one destination and raise depths until distortion begins. At each step write "source to destination, sign, listening word" into a comparison table.

## Failure cases and checks

Work back by symptom: confirm the route exists before discussing depth and direction.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Sound does not move | No route created | Is a connection present | Add source to destination |
| Motion goes the wrong way | Depth sign wrong | Positive or negative depth | Flip the sign |
| Two sources cancel | Sum near zero | Relative signs of the depths | Adjust one |
| Destination sticks at a limit | Depth too large | Depth versus destination range | Lower depth, leave headroom |
| Changing timbre has no effect | Modulation mistaken for an effect | Internal parameter or effect | Assign inside the matrix |

## Exercises and acceptance: how to hear it and where it goes wrong

Start with a single route: set only LFO to cutoff, name the destination blind, then swap to velocity to cutoff and compare loud against soft. Next, invert depth and predict the direction before playing. Acceptance is concrete: you can name three common sources and destinations, explain negative depth, and state why summing needs headroom. The places to go wrong are treating modulation as an effect, ignoring negative depth, and assuming more sources are better. Get those three right and this entry is learned.

### Related entries

See also: [[glossary:synthesizer]], [[instrument:moog-modular]], [[instrument:prophet-5]], [[period:modern]].
:::

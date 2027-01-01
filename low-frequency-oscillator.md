---
id: low-frequency-oscillator
site: prod
cat: B3
title: 低频振荡器 LFO
title_en: Low-Frequency Oscillator
summary: 慢速振荡器不发声，却让音色持续运动。
summary_en: A slow oscillator makes no sound of its own, yet keeps the timbre in motion.
level: standard
tags: [合成, LFO, 调制, 颤音]
tags_en: [synthesis, LFO, modulation, vibrato]
alias: [LFO, 低频振荡器, 颤音, 震音, low frequency oscillator]
links:
  - "[[glossary:modulation]]"
  - "[[glossary:timbre]]"
  - "[[instrument:moog-modular]]"
  - "[[period:modern]]"
instances:
  - oga-000009 | 持续铺底与海浪声交叠，缓慢起伏容易听出是颤音还是音量变化
  - oga-000067 | 长弦乐与金属铺底贯穿，颤音快慢对紧张感的影响明显
  - oga-000270 | 多层吉他与暖铺底并存，缓慢摆动的宽度可与其他层分开听
sources:
  - Gordon Reid, Sound On Sound Synth Secrets.
  - Curtis Roads, The Computer Music Tutorial.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
低频振荡器自己不发声，却在几乎每台合成器上占一个旋钮。它到底做什么，为什么慢速运动能让音色活起来？答案不在它自身，而在它推动的那个参数上。

## 读者前提与学习目标：是什么与为什么

读者需要知道合成器里音高、音量、滤波器截止与声像都是可调参数，也理解振荡器能周期性变化，不必先学电路。这里的「是什么」是一个工作在音频范围以下的振荡器，它不进耳朵，只去推动别的参数；「为什么」要单独学，因为同样的慢速运动推不同参数，听感完全不同，把它笼统叫成颤音会错过大半用途。读完应能回答：LFO 是什么、为什么它让音色活、怎么听出来它推的是哪个参数、哪里容易错。四问答完，才知道该拧哪个旋钮。

## 为什么会用到它

一个静态音色按住不放就像一张照片：音高、亮度、宽度都固定。真实乐器几乎不会这样，人声与弦乐有颤音，管乐有气息起伏，铺底会缓慢开合。LFO 就是补上这层运动 cheapest 的办法：它不增加声部，只让已有参数随时间变化。用它的场合分三类：让长音不呆板，让重复音有呼吸，让静态铺底产生空间感。判断要不要用 LFO 的标准是「这个音如果被持续按住，会不会太稳」，答案若是，就有一个参数需要被推动。

## 一层层看原理

LFO 是频率低于音频范围的振荡器，通常零点几到二十赫兹。它不直接进入耳朵，而是去推动别的参数。推到音高叫颤音，推到音量叫震音，推到滤波器截止叫摆动，推到声像叫左右，推到脉冲宽度叫脉宽调制。速率决定快慢，深度决定幅度，波形决定平滑、阶梯还是随机。延迟淡入可让长音先稳住再开始颤。把判据落到三个旋钮上：速率是每秒循环次数，零点几赫兹是几十秒一轮的缓慢漂移，四到七赫兹接近人声颤音；深度是调制量，小到几乎听不出、大到夸张都只是比例问题；波形决定运动轨迹，正弦平滑，方波在两端跳变，随机波形不规则。延迟淡入的时间要长于音头的建立时间，否则颤音会破坏起音。

## 旋钮与耳朵

零点一到两赫兹适合缓慢漂移与呼吸感，四到七赫兹接近人声与小提琴的颤音，按拍同步的四分或八分适合有节奏的摆动。深度小则若有若无，深度大则夸张甚至失控。正弦最自然，方波呈阶梯，随机波形适合制造不安。这些数值是起点而不是定规：同一个速率推音高与推截止，听感完全不同，推音高时四到七赫兹是颤音，推截止时同样的速率可能像抖动。按拍同步的摆动要看曲速，四分音符一轮与八分音符一轮在同样的 BPM 下快慢差一倍。深度的上限由目标参数决定，推音高过深会走音，推声像过深会撞到边界。

## 耳朵要抓的点

先听持续铺底，注意音色是否在缓慢开合，而不是音量在起伏。再听长弦乐，判断颤动是音高还是音量。最后把速率从零点三赫兹慢慢提高到六赫兹，听它从呼吸变成紧张，再变成明显的颤音。判断推动目标有一个可靠的办法：只改速率，保持深度不变，如果听感从呼吸变成明显周期，推的可能是截止；如果变成走音式的晃动，推的是音高；如果一直是音量大小的起伏，推的是音量。把耳朵判断记下来，再回到旋钮核对，才算真正听懂。

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C4","E4","G4","C5"],"label":"缓慢起伏的铺底","label_en":"A pad drifting slowly","hint":"先听稳定的长音，再想象一个 0.3 Hz 的慢波在推动截止；音色会像呼吸一样开合","hint_en":"Hear the steady pad, then imagine a 0.3 Hz wave pushing the cutoff; the tone opens and closes like breathing"}
```

## 容易弄错的

把 LFO 等同于颤音，其实它还能推音量、滤波与声像；以为速率越快越有表现力，过快只会让人紧张；以为 LFO 不会改变音高，推到音高时它正是颤音的来源。还有一种常见错误是把深度加到目标参数的边界上，正弦波在顶端被削平，听起来像卡住而不是平滑运动。延迟淡入设得太短会破坏音头，太长则长音结束前还没开始运动，两者都要按时值调整。

```image
{"src":"assets/images/prod-low-frequency-oscillator.svg","alt":"低频振荡器 LFO 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Low-Frequency Oscillator: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

先选一个目标参数，从音高、截止、音量、声像中各试一次，听清楚每种的运动方向。再把速率从零点三赫兹起点慢慢提高，记录听感从呼吸到紧张再到颤音的过渡点。然后固定速率，从小到大调深度，找出「刚好听得出」与「开始夸张」两个边界。接着换波形，比较正弦、方波与随机在同一深度下的差别。最后加延迟淡入，让音头先稳住，再听运动何时开始。每一步都写下一句听感描述，例如「截止在缓慢开合」，别只写「好像动了」。

## 具体案例

库里的 oga-000009 有持续铺底与海浪声交叠，缓慢起伏容易听出是颤音还是音量变化，适合练第一步的目标判断。oga-000067 的长弦乐与金属铺底贯穿，颤音快慢对紧张感影响明显，适合练速率从慢到快的过渡。oga-000270 有多层吉他与暖铺底，缓慢摆动的宽度可以和其他层分开听，适合练声像方向的识别。听这些例子时只关注运动的类型与速率，具体音色结构取决于所用音源，不做无依据的推断。

## 失败案例与排查

按听感回查，先定目标参数，再调速率与深度。

| 现象 | 可能原因 | 核查点 | 处理 |
|---|---|---|---|
| 长音像在走音 | LFO 推到了音高且深度过大 | 目标与深度 | 减小深度或改推截止 |
| 只有音量起伏 | 把截止摆动当成音量 | 是否推了音量参数 | 改推截止并复听 |
| 运动像卡住 | 深度撞到参数边界 | 深度上限 | 降低深度留余量 |
| 音头被破坏 | 延迟淡入太短 | 淡入时间与音头时值 | 延长淡入 |
| 始终听不出运动 | 速率过低或深度过小 | 速率与深度起点 | 从 0.3 Hz 与可听深度重调 |

## 练习与验收标准：怎么听出来、哪里容易错

练习从盲听开始：放三个长音，分别由 LFO 推音高、截止与音量，只凭耳朵说出各推了什么，再回看参数核对。第二步是速率扫描：从零点三赫兹到六赫兹连续变化，说出听感在哪一段从呼吸转为颤音。验收标准写具体：能说出速率、深度、波形各自管什么，能解释为什么推音高会走音而推截止不会，能说明延迟淡入要长于音头。哪里容易错，就错在把 LFO 当颤音的别名、把速率当表现力、把深度推到边界；这三点说清，本条即达标。

## 相关条目

进一步对照：[[glossary:modulation]]、[[glossary:timbre]]、[[instrument:moog-modular]]、[[period:modern]]。
:::

::: en
A low-frequency oscillator makes no sound, yet almost every synth gives it a knob. What does it do, and why does slow motion bring a timbre alive? The answer lies not in the oscillator but in the parameter it pushes.

```image
{"src":"assets/images/prod-low-frequency-oscillator-en.svg","alt":"低频振荡器 LFO 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Low-Frequency Oscillator: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals: what it is and why it matters

Readers should know that pitch, level, filter cutoff and pan are adjustable parameters and that an oscillator can vary periodically; no electronics is needed. The "what" is an oscillator working below the audio range, inaudible itself, pushing another parameter. The "why" matters because the same slow motion applied to different parameters sounds completely different, and calling it all vibrato misses most of its uses. By the end you should answer: what an LFO is, why it animates a timbre, how to hear which parameter it pushes, and where mistakes hide. All four tell you which knob to turn.

## Why reach for it

A static patch held indefinitely is like a photograph: pitch, brightness and width all fixed. Real instruments rarely behave so; voices and strings vibrate, winds breathe, pads open and close slowly. The LFO is the cheapest way to add that motion: it adds no voices, only makes an existing parameter change over time. Uses fall into three groups: keeping a long note from being too steady, giving repeated notes a breath, and giving a static pad a sense of space. The test is whether the note would sound too steady if held — if so, some parameter needs pushing.

## Inside the mechanism

An LFO runs below audio, usually from a fraction of a hertz to twenty hertz. It never reaches the ear directly; it pushes another parameter. To pitch it is vibrato, to level tremolo, to cutoff a wobble, to pan movement, to pulse width PWM. Rate sets speed, depth sets amount, and shape decides whether motion is smooth, stepped or random. A fade-in delay lets a long note settle first. On the three controls: rate is cycles per second — a fraction of a hertz is a drift over tens of seconds, four to seven hertz approaches vocal vibrato; depth is the amount, from inaudible to exaggerated; shape gives the trajectory — sine smooth, square jumping between extremes, random irregular. The delay should exceed the attack time, or vibrato will damage the onset.

## Knobs and ears

Zero point one to two hertz suits slow drift and breathing. Four to seven hertz approaches the vibrato of a voice or a violin. Tempo-synced quarters or eighths give a rhythmic sway. A small depth is barely there, a large one exaggerated. Sine feels natural, square steps, and random shapes unsettle. These figures are starting points, not rules: the same rate on pitch and on cutoff sounds quite different — four to seven hertz is vibrato on pitch but may read as flutter on cutoff. Tempo-synced motion depends on BPM, so a quarter and an eighth differ by a factor of two at the same tempo. Depth is capped by the destination: too much on pitch goes out of tune, too much on pan hits the edge.

## What the ear should catch

Hear a sustained pad and ask whether the tone is opening and closing rather than the level rising and falling. Then hear long strings and decide whether the wobble is pitch or level. Finally raise the rate from 0.3 Hz to 6 Hz and hear it turn from breath to tension to obvious vibrato. A reliable test is to change only rate: if the feel moves from breathing to an obvious cycle, cutoff is likely the target; if it becomes a tuning-like sway, pitch is; if it stays as level rising and falling, level is. Note the judgement first, then check the knobs.

```audiolab
{"type": "instrument", "gm": "Pad 2 (warm)", "synth": "bowed", "phrase": ["C4", "E4", "G4", "C5"], "label": "A pad drifting slowly", "label_en": "A pad drifting slowly", "hint": "Hear the steady pad, then imagine a 0.3 Hz wave pushing the cutoff; the tone opens and closes like breathing", "hint_en": "Hear the steady pad, then imagine a 0.3 Hz wave pushing the cutoff; the tone opens and closes like breathing"}
```

## Easy to get wrong

That an LFO means vibrato, when it can push level, filter and pan; that faster is more expressive, when too fast only creates tension; that an LFO cannot change pitch, when pitch modulation is vibrato. Another common error is driving depth into the destination's limit, where a sine flattens at the top and sounds stuck rather than smooth. A delay too short damages the attack; too long and the motion has not started before the note ends. Both need adjusting to the note's duration.

## Executable steps

Choose a destination and try pitch, cutoff, level and pan in turn, hearing the direction of each. Raise rate from a 0.3 Hz starting point and record where the feel shifts from breathing to tension to vibrato. Hold the rate and increase depth from zero, finding both "just audible" and "too much". Change shape and compare sine, square and random at the same depth. Finally add the delay so the attack settles before motion begins. Write one listening sentence per step, such as "cutoff opens and closes slowly", not just "it moved".

## A concrete case

In the library, oga-000009 overlaps a sustained pad with seashore sounds, making it easy to tell vibrato from level change — good for the first target test. oga-000067 has long strings and a metallic bed where the rate of vibrato clearly affects tension, suited to the rate sweep. oga-000270 has layered guitars and a warm pad whose slow width can be heard apart from other layers, useful for pan identification. Focus on motion type and rate; actual timbre depends on the rendering source, so no claims about synthesis structure are made.

## Failure cases and checks

Work back by symptom: fix the destination first, then rate and depth.

| Symptom | Likely cause | Check point | Fix |
|---|---|---|---|
| Long note sounds out of tune | LFO on pitch with too much depth | Destination and depth | Reduce depth or move to cutoff |
| Only level rises and falls | Cutoff wobble mistaken for level | Was level the destination | Route to cutoff and re-listen |
| Motion seems stuck | Depth hits the parameter limit | Depth ceiling | Lower depth, leave headroom |
| Attack damaged | Delay too short | Delay versus attack time | Lengthen delay |
| No motion heard | Rate too low or depth too small | Starting rate and depth | Restart at 0.3 Hz with audible depth |

## Exercises and acceptance: how to hear it and where it goes wrong

Start blind: play three held notes with an LFO on pitch, cutoff and level, and name each by ear before checking. Next, sweep rate from 0.3 to 6 Hz and say where the feel changes from breathing to vibrato. Acceptance is concrete: you can say what rate, depth and shape control, explain why pitch modulation goes out of tune while cutoff does not, and state that delay should exceed the attack. The places to go wrong are treating LFO as a synonym for vibrato, rate as expressiveness, and depth pushed to the limit. Get those three right and this entry is learned.

## Related entries

See also: [[glossary:modulation]], [[glossary:timbre]], [[instrument:moog-modular]], [[period:modern]].
:::

---
id: velocity-and-aftertouch
site: prod
cat: B1
title: 力度与触后
title_en: Velocity and Aftertouch
summary: 力度写在 Note On 的第二个字节，触后是按住之后继续加的表情。
summary_en: Velocity sits in the second Note On byte, while aftertouch adds pressure held after the key.
level: standard
tags: [MIDI, 力度, 触后, 表情]
tags_en: [MIDI, velocity, aftertouch, expression]
alias: [力度, 触后, aftertouch, 通道压力, 复音触后]
links:
  - "[[glossary:velocity]]"
  - "[[glossary:midi-protocol]]"
  - "[[instrument:drum-kit]]"
instances:
  - groove-000693 | 18 条复音触后落在 49 与 55 号镲上，压力从 127 跳到 0，像镲片止音
  - groove-000507 | 11513 个音符用到 125 个力度值，音头层次最密
  - musicnet-000315 | 钢琴演奏保留 106 个力度级，弱奏与重奏分得很开
sources:
  - MIDI 1.0 规范对 Note On 力度与两类触后的定义，参考 MMA 公开规范。
  - 本库 C1 文件的力度分布与复音触后统计，由本地 SMF 解析脚本核对，数值随文件而定
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
同一个音，轻按与重按的差别常被当成音量。触后更常被忽略，键压下去之后的压力，其实还能单独成消息。

## 问题

钢琴卷帘里画的是力度柱，推子推的是音量，两者一混，表情就只剩响与轻。弦乐长音按住之后没有变化，也常常不是音源的问题，而是根本没有发触后。

## 读者前提与学习目标

读这节前，你只要能在钢琴卷帘里找到力度柱，知道按住一个键之后还能继续施加压力；不必先背下全部 MIDI 状态字节，也不必有带触后的键盘。读完应做到四件事：说出 Note On 力度、通道压力与复音触后各自作用的范围；认出 0x9n、0xDn 与 0xAn 分别对应什么；为钢琴、弦乐长音和镲片止音各选一个起点做法；在库里的鼓与钢琴录音中听出力度差如何移动重音。下面提到的力度区间、差值与控制器编号都是起点和示例，不是固定设置，换音源或换键盘要重新校准。还要接受一个前提：力度不等于音量，音源可以把它映射到亮度或采样层，所以验收要用耳朵，不是看推子。

## 协议或消息

Note On 的状态字节是 0x9n，后跟键号与力度，力度取 1 到 127，取 0 时按 Note Off 处理。通道压力是 0xDn，只带一个字节，作用于整条通道。复音触后是 0xAn，带键号与压力，只作用于那个音。力度在音头发一次，触后可以连续发。鼓轨常用复音触后给镲片止音。

## 参数与做法

钢琴把常用力度留在 20 到 110，两头留余量。弦乐长音用通道压力做渐强，MPE 下则用每音压力。采样器要设力度层，否则数值只改音量。触后曲线在键盘上校准，别直接信默认值。

```image
{"src":"assets/images/prod-velocity-and-aftertouch.svg","alt":"力度与触后的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Velocity and Aftertouch: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在钢琴卷帘里给同一音高的四个音画不同力度，从低到高播放，先听音头变化。
2. 只改力度，不动音量推子，确认音源有没有把力度映射到亮度或采样层。
3. 把力度收在常用区间、两头留余量作为起点，再试一次极端值，听音头有没有失真。
4. 对一条弦乐长音加通道压力，按住之后逐渐加深，听它有没有像揉弦那样继续变化。
5. 在支持 MPE 的工程里改用每音压力，确认它只作用于那一个音，而不是整条通道。
6. 给镲片用复音触后做止音，让压力从高到低，听镲片是不是突然收住。
7. 在没有触后的键盘上用 CC1 代替一部分表情，与有触后的版本交替对比。
8. 最后在键盘上校准触后曲线，别直接信默认值，并把校准值记进工程说明。

## 听什么

力度差二十以上，重音位置就会移动。触后让长音在按住之后继续变化，像逐渐加重的揉弦；止音触后则让镲片突然收住。

## 常见误解

力度不是音量，音源可以把它映射到亮度或采样层。触后不是弯音。没有触后的键盘，也能用 CC1 代替一部分表情。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","D4","E4","G4"],"label":"力度不是音量","label_en":"Velocity is not volume","hint":"听四个音的音头差别，想象力度字节从 30 走到 110","hint_en":"Hear the attacks differ and picture the velocity byte moving from 30 to 110"}
```

## 具体案例

拿 groove-000693 做第一组对照：18 条复音触后落在 49 与 55 号镲上，压力从高值跳到 0，像镲片止音；先听镲片自然衰减，再听触后把声音突然收住，确认两者差别。第二组用 groove-000507，11513 个音符用到 125 个力度值，音头层次最密；挑出力度差最大的几个音，听重音位置怎样随力度移动。第三组用 musicnet-000315，钢琴演奏保留 106 个力度级，弱奏与重奏分得很开；把同一段分别只听弱奏与只听重奏，写出音色而不是音量的差别。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 力度改了但音头没变 | 音源没设力度层 | 在采样器里设力度层再试 |
| 力度被当成音量 | 映射到了推子 | 只改力度字节，不动音量推子再听 |
| 弦乐长音按住后没变化 | 根本没有发触后 | 确认键盘与音源都支持通道压力 |
| 整条通道一起变表情 | 用了通道压力而不是每音压力 | 在 MPE 下改用复音触后 |
| 镲片止音没生效 | 复音触后没送到那个音 | 核对键号与压力，重发一次 |
| 力度差听不出重音移动 | 差值太小 | 加大差值作为起点再试 |
| 换键盘后表情全变 | 触后曲线没校准 | 在新键盘上校准并记进工程说明 |
| 没有触后就没表情了 | 忘了 CC1 也能代替一部分 | 用 CC1 做一版对照 |

## 练习与验收标准

练习一：在 groove-000507 里挑出力度差最大的两个音。验收标准是能说出重音怎么移动，而不是只说哪个音更响。

练习二：在 musicnet-000315 里分别听弱奏与重奏，写出音色的差别。验收标准是提到亮度或采样层，而不是只提音量。

练习三：用 groove-000693 做一次镲片止音对照。验收标准是能听出压力从高值跳到 0 的那一刻，并说出它对应哪个键号。

练习四：对一条弦乐长音分别用通道压力、每音压力与 CC1 做三版表情。验收标准是能说出三者作用范围的不同，并在换键盘后重校一次曲线。

## 相关条目

进一步对照：[[glossary:velocity]]、[[glossary:midi-protocol]]、[[instrument:drum-kit]]。
:::

::: en
Soft and hard presses are often treated as quiet and loud. Aftertouch is missed, though pressure under the finger can travel as its own message.

```image
{"src":"assets/images/prod-velocity-and-aftertouch-en.svg","alt":"力度与触后的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Velocity and Aftertouch: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

The piano roll draws velocity bars while the fader moves volume; mixing them flattens expression. A string note that refuses to change often lacks aftertouch, not a better patch.

## Prerequisites and learning goals

You only need to find velocity bars in a piano roll and to know that you can keep pressing a key after it goes down. You need not memorise every MIDI status byte, nor own a keyboard with aftertouch. By the end you should be able to do four things: state the scope of Note On velocity, channel pressure and polyphonic aftertouch; recognise what 0x9n, 0xDn and 0xAn each carry; choose a starting method for piano, a sustained string note and a cymbal choke; and hear in library drum and piano recordings how a velocity gap moves the accents. The velocity ranges, gaps and controller numbers below are starting points and examples, not fixed settings; recalibrate with another source or keyboard. Accept one premise too: velocity is not volume, since a source can map it to brightness or a sample layer, so acceptance must be by ear rather than by reading a fader.

## Protocol or message

Note On uses 0x9n with key and velocity from 1 to 127, where 0 means Note Off. Channel pressure is 0xDn with one byte and affects the whole channel. Polyphonic aftertouch is 0xAn with key and pressure, affecting one note. Velocity is sent at the attack, while aftertouch can stream. Drum tracks use poly aftertouch to choke cymbals.

## Settings and practice

Keep piano velocity inside 20 to 110 with headroom. Shape a long string note with channel pressure, or per-note pressure under MPE. Set velocity layers in the sampler, or the value changes only level. Calibrate the aftertouch curve on the keyboard, not the default.

## Executable steps

1. Draw four different velocities on the same pitch in a piano roll, play from low to high, and listen to the attacks first.
2. Change velocity only and leave the volume fader alone, to see whether the source maps velocity to brightness or a sample layer.
3. Keep velocities inside a comfortable range with headroom as a starting point, then try an extreme value and hear whether the attack distorts.
4. Add channel pressure to a sustained string note, deepen it while holding, and hear whether it keeps changing like a growing vibrato.
5. Switch to per-note pressure in an MPE project and confirm it affects only that note, not the whole channel.
6. Use polyphonic aftertouch on a cymbal, move pressure from high to zero, and hear whether it cuts the sound short.
7. On a keyboard without aftertouch, use CC1 for part of the expression and alternate it with the aftertouch version.
8. Finally calibrate the aftertouch curve on the keyboard rather than trusting the default, and note the calibration in the project.

## What to listen for

A velocity gap above twenty moves the accents. Aftertouch lets a held note keep changing, like a vibrato that deepens, while choke aftertouch cuts a cymbal short.

## Common misunderstandings

Velocity is not volume, as a sampler may map it to brightness or a layer. Aftertouch is not pitch bend. A keyboard without aftertouch can fake some expression with CC1.

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C4", "D4", "E4", "G4"], "label": "Velocity is not volume", "label_en": "Velocity is not volume", "hint": "听四个音的音头差别，想象力度字节从 30 走到 110", "hint_en": "Hear the attacks differ and picture the velocity byte moving from 30 to 110"}
```

## A concrete case

Use groove-000693 for the first comparison: eighteen polyphonic aftertouch events land on cymbals 49 and 55, with pressure jumping from a high value to zero, like choking a cymbal. Hear the natural decay first, then the sudden cut from aftertouch, and confirm the difference. Next, groove-000507, where 11513 notes use 125 velocity values and the attack layers are dense; pick the notes with the largest gaps and hear how accents move with velocity. Third, musicnet-000315, a piano recording with 106 velocity levels and clear separation of soft and loud playing; listen to soft-only and loud-only passages and describe the difference in timbre rather than level. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Velocity changes but the attack does not | No velocity layers in the source | Set layers in the sampler and try again |
| Velocity is heard as volume | It was mapped to the fader | Change the velocity byte only and listen again |
| A sustained note never changes | No aftertouch was sent at all | Confirm both keyboard and source support channel pressure |
| The whole channel changes expression | Channel pressure was used instead of per-note | Switch to polyphonic aftertouch under MPE |
| A cymbal choke does not fire | Poly aftertouch did not reach that note | Check the key number and pressure, then resend |
| No accent moves with velocity | The gap is too small | Increase the gap as a starting point and retry |
| Expression changes on another keyboard | The curve was never calibrated | Calibrate on the new keyboard and note it in the project |
| No aftertouch means no expression | CC1 was forgotten as a substitute | Build a CC1 version for comparison |

## Exercises and acceptance criteria

Exercise one: pick the two notes with the largest velocity gap in groove-000507. The acceptance criterion is saying how the accent moves, not only which note is louder.

Exercise two: listen to soft and loud passages in musicnet-000315 and describe the timbre. The acceptance criterion is mentioning brightness or a sample layer rather than level alone.

Exercise three: run a cymbal-choke comparison on groove-000693. The acceptance criterion is hearing the moment pressure jumps from high to zero and naming the key number it lands on.

Exercise four: make three expression versions of a sustained string note using channel pressure, per-note pressure and CC1. The acceptance criterion is explaining the different scope of each and recalibrating the curve after switching keyboards.

## Related entries

See also: [[glossary:velocity]], [[glossary:midi-protocol]], [[instrument:drum-kit]].
:::

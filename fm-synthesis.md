---
id: fm-synthesis
site: prod
cat: B3
title: FM 合成
title_en: FM Synthesis
summary: 一个振荡器推另一个，造出钟、电钢与金属。
summary_en: One oscillator modulates another to make bells, electric pianos and metal.
level: standard
tags: [合成, FM, 调制, 电钢琴]
tags_en: [synthesis, FM, modulation, electric piano]
alias: [FM 合成, 频率调制, 调频合成, FM synthesis, frequency modulation]
links:
  - "[[glossary:timbre]]"
  - "[[instrument:dx7-fm]]"
  - "[[period:modern]]"
instances:
  - oga-000205 | 电钢琴贯穿全曲，金属音头与柔和尾音是 FM 音色的典型组合
  - oga-000211 | 电钢琴与管钟并置，非谐波泛音造成的钟形听感最明显
  - oga-000143 | 管钟与金属铺底，击发瞬间的明亮泛音适合辨 FM 类音色
sources:
  - John Chowning, The Synthesis of Complex Audio Spectra by Means of Frequency Modulation.
  - Gordon Reid, Sound On Sound Synth Secrets.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 难在哪

只有两个振荡器，为什么能做出电钢琴、管钟、金属打击和厚贝斯？FM 合成用很少的零件，换来极宽的音色范围。

## 读者前提与学习目标

先知道一件事：改变音高之外的频率内容，会改变听感上的材质。你把调制想成一个振荡器去推另一个的频率就够，不必先学公式。读完应做到四件事：说清载波与调制器各做什么；判断某个比值落在谐波上还是谐波之间；用指数与包络做出金属音头加柔和尾音；听出音高稳定而频谱在变。文中提到的一比一、一比二等比值是起点和示例，用来对照听感，不是唯一正确的设置。

## 声音是怎么来的

一个振荡器当载波，另一个当调制器去推它的频率。调制器每推一次，频谱就多出一对边带，位于载波加减调制频率处。频率比为整数时，边带落在谐波上，声音有音高；为非整数时，边带落在谐波之间，听感接近钟与金属。深度叫指数，越大边带越多，音色越亮也越复杂。包络加在指数上，音头可以先亮后暗。

## 旋钮与耳朵

比值决定音色家族，一比一偏木质感，一比二偏空心，非整数比偏钟形。指数从低到高，正弦会逐渐长出边带，先像电钢，再像铜管，最后接近噪声。调制器包络短则音头有金属撞击，长则整段都亮。反馈会让波形更粗糙，常用于贝斯与打击。

```image
{"src":"assets/images/prod-fm-synthesis.svg","alt":"FM 合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for FM Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先只留载波，听干净的正弦，确认音高稳定。
2. 加入调制器，从一比一这个起点开始，慢慢推指数，听边带一层层出现。
3. 换成一比二与一个非整数比，分别记录音色偏木质、空心还是钟形。
4. 把指数从低往高扫，注意音色由电钢走向铜管再走向噪声，而音高不动。
5. 给指数接一条短包络，做出金属音头后变柔的尾音。
6. 把包络拉长，比较整段都亮与只有音头亮的区别。
7. 少量加入反馈，听波形变粗糙的程度，别一次推太多。
8. 最后回到低指数回听，确认每一步变化都能听出来。

## 耳朵要抓的点

先听电钢琴，注意音头的金属感与随后变柔的尾音。再听管钟，比较非谐波边带带来的钟形泛音。最后把指数想象着推高，听音色从干净的正弦走向金属，而不是音高在抖动。

```audiolab
{"type":"instrument","gm":"Electric Piano 1","synth":"struck","phrase":["C4","E4","G4","B4"],"label":"电钢琴的金属音头","label_en":"The metallic head of an electric piano","hint":"先听音头的亮度与尾音的柔度，再想象把调制指数推高，边带会一层层加进来","hint_en":"Hear the bright head and soft tail, then imagine raising the modulation index as sidebands arrive layer by layer"}
```

## 具体案例

用 oga-000205 做第一组：电钢琴贯穿全曲，金属音头与柔和尾音是 FM 音色的典型组合，重点听指数包络是不是先亮后暗。第二组用 oga-000211，电钢琴与管钟并置，非谐波泛音造成的钟形听感最明显，适合比较整数比与非整数比。第三组用 oga-000143，管钟与金属铺底，击发瞬间的明亮泛音适合辨认 FM 类音色。三首都来自本页实例列表，可以在库里核查；这里不给出任何超出听感的频谱测量数据。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 听起来像颤音 | 调制频率太低 | 把调制提到音频速率，确认是边带不是音高摆动 |
| 音高似乎在抖 | 比值或指数设置不稳 | 固定载波，重新从小指数开始 |
| 音色一直刺耳 | 指数过高 | 降低指数，回到电钢那一档再往上试 |
| 尾音太亮 | 调制器包络太长 | 缩短包络，让音头亮而尾音柔 |
| 贝斯听起来松散 | 反馈过量 | 减少反馈，保留一点粗糙度即可 |

## 容易弄错的

把 FM 当成颤音，颤音是慢速推音高，FM 是音频速率推频率；以为 FM 只能做电钢琴，它也能做贝斯与打击；以为加法合成更直接，FM 用更少的振荡器得到同样复杂的谱。

## 练习与验收标准

练习一：用两个振荡器从零搭出金属音头加柔和尾音，写出比值、指数和包络长度。验收标准是能说明哪一部分来自边带、哪一部分来自包络。

练习二：在 oga-000211 上比较电钢琴与管钟，判断哪种听感来自非整数比。验收标准是能指出钟形泛音落在谐波之间的依据。

练习三：找一处听起来像颤音的 FM 预设，只改调制频率与指数去修正。验收标准是能说明颤音与 FM 的区别，并给出修正前后的一句对比。

练习四：把指数固定在低值，只改比值，分别在一比一、一比二与非整数比上写下听感。验收标准是能区分边带落在谐波上与落在谐波之间的两种音色。

## 相关条目

进一步对照：[[glossary:timbre]]、[[instrument:dx7-fm]]、[[period:modern]]。
:::

::: en

```image
{"src":"assets/images/prod-fm-synthesis-en.svg","alt":"FM 合成的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for FM Synthesis: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it gets hard

With two oscillators, how can one engine produce electric piano, bells, metallic percussion and a fat bass? FM covers a wide range with few parts.

## Prerequisites and learning goals

Start from one idea: changing frequency content beyond the pitch changes the material of a sound. It is enough to picture one oscillator pushing another's frequency; no formula is needed first. By the end you should be able to do four things: say what the carrier and the modulator each do; judge whether a ratio lands on harmonics or between them; use index and an envelope to make a metallic head with a soft tail; and hear that pitch stays stable while the spectrum changes. Ratios such as one to one and one to two here are starting points and examples for comparison, not the only correct settings.

## Where the sound comes from

One oscillator is the carrier, the other the modulator pushing it. Each push adds sidebands at the carrier plus or minus modulator multiples. When the ratio is an integer, the sidebands land on harmonics and the sound has pitch. When the ratio is non-integer, they fall between harmonics and read as bells or metal. Depth is the index; a larger index means more sidebands and a brighter tone. An envelope on the index lets the attack start bright, then soften.

## Knobs and ears

The ratio sets the family; one to one leans woody, one to two hollow, non-integer bell-like. As the index rises, a sine grows sidebands, passing from electric piano to brass to noise. A short modulator envelope strikes metallically, a long one keeps the note bright. Feedback roughens the wave and suits bass and percussion.

## Executable steps

1. Keep only the carrier first and hear the clean sine; confirm the pitch is stable.
2. Add the modulator starting at a one-to-one ratio and raise the index slowly, hearing sidebands arrive layer by layer.
3. Try one to two and one non-integer ratio in turn, noting whether the tone leans woody, hollow or bell-like.
4. Sweep the index from low to high, noticing the move from electric piano to brass to noise while pitch holds.
5. Route a short envelope to index so the metallic head softens into the tail.
6. Lengthen the envelope and compare a bright attack with an all-bright note.
7. Add a small amount of feedback and hear how rough the wave becomes; do not push it far at once.
8. Return to a low index and re-listen, checking that every step was audible.

## What the ear should catch

Hear the electric piano first, noting the metallic head and the softer tail. Then hear the bells and their non-integer sidebands. Finally imagine raising the index and hear the sine move toward metal, without the pitch wobbling.

```audiolab
{"type":"instrument","gm":"Electric Piano 1","synth":"struck","phrase":["C4","E4","G4","B4"],"label":"The metallic head of an electric piano","label_en":"The metallic head of an electric piano","hint":"Hear the bright head and soft tail, then imagine raising the modulation index as sidebands arrive layer by layer","hint_en":"Hear the bright head and soft tail, then imagine raising the modulation index as sidebands arrive layer by layer"}
```

## A concrete case

Use oga-000205 for the first pair: an electric piano runs through the piece with a metallic head and a soft tail, a typical FM combination; listen for whether the index envelope goes bright then soft. The second is oga-000211, where electric piano and tubular bells sit side by side and the bell-like sound from non-integer partials is clearest, which suits comparing integer and non-integer ratios. The third is oga-000143, where bells and a metallic bed give bright partials at the strike, useful for recognising FM-type sounds. All three come from this page's instance list and can be checked in the library; no spectral measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| It sounds like vibrato | Modulation frequency too low | Raise the modulator to audio rate and confirm sidebands, not pitch wobble |
| Pitch seems to waver | Unstable ratio or index | Fix the carrier and start again from a small index |
| The tone is harsh throughout | Index too high | Lower the index and work back up from the electric-piano range |
| The tail stays too bright | Modulator envelope too long | Shorten the envelope so the head is bright and the tail soft |
| The bass sounds loose | Too much feedback | Reduce feedback and keep only a little roughness |

## Easy to get wrong

That FM means vibrato, when FM pushes frequency at audio rate; that FM is only for electric pianos, when it also makes bass; that additive is more direct, when FM reaches a similar spectrum with fewer oscillators.

## Exercises and acceptance criteria

Exercise one: build a metallic head with a soft tail from two oscillators and write down the ratio, index and envelope length. The acceptance criterion is saying which part comes from sidebands and which from the envelope.

Exercise two: compare electric piano and bells on oga-000211 and decide which sound comes from a non-integer ratio. The acceptance criterion is giving evidence that bell-like partials fall between harmonics.

Exercise three: find an FM preset that sounds like vibrato and fix it using modulation frequency and index only. The acceptance criterion is explaining vibrato versus FM, plus one sentence of comparison before and after.

Exercise four: fix the index at a low value and change only the ratio, writing down what you hear at one to one, one to two and one non-integer ratio. The acceptance criterion is distinguishing sidebands on harmonics from sidebands between harmonics.

## Related entries

See also: [[glossary:timbre]], [[instrument:dx7-fm]], [[period:modern]].
:::

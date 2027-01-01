---
id: preamp-gain
site: prod
cat: A4
title: 话放与增益
title_en: Preamps and Gain
summary: 话放把话筒的微弱电压抬到可用电平，增益分配决定底噪与余量
summary_en: The preamp lifts a microphone's tiny voltage to line level. Gain staging sets noise floor and headroom.
level: standard
tags: [录音, 话放, 增益]
tags_en: [recording, preamp, gain]
alias: [话放, 前置放大器, 增益级, 增益分配, preamp, gain staging]
links:
  - "[[glossary:preamp]]"
  - "[[glossary:gain]]"
  - "[[glossary:headroom]]"
  - "[[glossary:noise-floor]]"
instances:
  - mutopia-001541 | 尼龙弦吉他输出低，增益不足时底噪最先暴露
  - atepp-001319 | 钢琴弱奏段多，适合用最强与最弱段设定峰值
  - groove-000010 | 鼓组瞬态强，可听增益过高时低频先糊
sources:
  - Ballou, Handbook for Sound Engineers, 5th ed., console gain and noise chapters
  - AES recommended practice for professional audio, level and interconnection terminology
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 问题

话筒出来的信号只有几毫伏，直接进转换器几乎等于没有声音。话放要把它抬到线路电平。抬多少、在哪里抬，决定了底噪、余量和音色，而不只是音量。

## 信号链

话筒 → 话放 → 转换器 → 工作站。话放通常提供 40 至 60 dB 增益，有的还有衰减垫与阻抗选择。模拟段要留余量，数字段峰值落在 -12 至 -6 dBFS。先保证模拟段不削波，再让转换器拿到足够电平。

## 摆位与参数

大声源先按衰减垫，再开 48V，最后慢慢加增益。用演奏中最强的一段设峰值，不要用弱奏设，也不要用推子补。需要更厚的低频时，先试距离与指向，不要先换话放。

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (nylon)","synth":"plucked","phrase":["E3","A3","C4","E4"],"label":"低输出乐器的增益余量","label_en":"Headroom on a low-output instrument","hint":"先听合成近似，再听 GM 采样，留意音头是否被压住","hint_en":"Compare synth and GM sample, listening for a compressed attack"}
```

## 听什么

把增益从低往高推，听底噪与房间声是否同时变大；接近削波时，低频通常先糊。对比同一段话在两种增益下的瞬态，听字头是否还在。

## 常见误解

- 增益和音量是一回事 → 增益在模拟段，推子在数字段，两者影响的噪声不同。
- 数字表到 0 才够响 → 0 dBFS 是上限，不是目标。
- 话放染色一定好听 → 染色是选择，不是保证。

## 读者前提与学习目标：这是什么

读这一节前，你只要知道话筒输出的电压很小，需要经过放大才能被转换器记录，也知道放大发生在数字转换之前。不必先学电子线路，但要分清三件事：增益在模拟段、推子在数字段、衰减垫与阻抗选择是话放上的另外两个动作。学完应能回答三个问题：话放与增益是什么，为什么抬多少、在哪里抬会影响底噪与余量，以及如何用最强段与听感设定峰值。下文的 40 至 60 dB、-12 至 -6 dBFS 和 48V 都是起点和示例，用来建立尺度感，不是固定设置；真正的判断来自你对底噪、瞬态与削波的回听。

## 为什么这些判据成立

话筒出来的信号只有几毫伏，直接进转换器几乎等于没有声音，所以话放要把它抬到线路电平。抬多少、在哪里抬，决定了底噪、余量和音色而不只是音量，因为模拟段的增益会把话筒自身信号与前置级的自噪声一起放大，放得太小则后面的噪声相对更明显。话放通常提供 40 至 60 dB 增益、有的还有衰减垫与阻抗选择，是为了适配不同输出电平的话筒；模拟段要留余量、数字段峰值落在 -12 至 -6 dBFS，是为了让最响的一下不被截掉，同时给转换器和后期留出空间。先保证模拟段不削波，再让转换器拿到足够电平，是因为模拟段一旦削波，后面无法修复。大声源先按衰减垫、再开 48V、最后慢慢加增益，是为了避免一上来就把模拟段推到削波。用演奏中最强的一段设峰值而不是弱奏、也不用推子补，是因为峰值决定了余量，弱奏会让你在强音处措手不及，推子补不了已经损失的信噪比。需要更厚的低频时先试距离与指向而不是先换话放，是因为低频更多由拾音关系决定。把增益从低往高推能听到底噪与房间声同时变大，接近削波时低频通常先糊，这正是判断增益是否合适的听感依据。

```image
{"src":"assets/images/prod-preamp-gain.svg","alt":"话放与增益的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Preamps and Gain: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先确认信号链：起点是话筒 → 话放 → 转换器 → 工作站，确认增益发生在数字转换之前。
2. 处理大声源：起点是先按衰减垫，再开 48V，最后慢慢加增益，避免一上来就推到削波。
3. 设定峰值：起点是用演奏中最强的一段设峰值，让数字段落在 -12 至 -6 dBFS 这个示例区间，不要用弱奏设。
4. 检查模拟段：起点是确认模拟段留有足够余量、没有削波，再让转换器拿到足够电平。
5. 回听底噪：起点是把增益从低往高推，听底噪与房间声是否同时变大，确认信噪比可以接受。
6. 检查瞬态：起点是对比同一段话在两种增益下的字头是否还在，接近削波时低频通常先糊。
7. 处理低频：起点是先试距离与指向，而不是先换话放；染色是选择不是保证。
8. 回到本页 audiolab，先听合成近似再听 GM 采样，留意音头是否被压住；若音头糊了，起点是回到增益设置而不是换乐器。

## 具体案例

示例一：mutopia-001541，尼龙弦吉他输出低，增益不足时底噪最先暴露；起点是用较强的一段设峰值，再回听弱奏处的底噪是否可接受。示例二：atepp-001319，钢琴弱奏段多，适合用最强与最弱段设定峰值；起点是先用最强段定上限，再用最弱段确认底噪没有盖住音符。示例三：groove-000010，鼓组瞬态强，可听增益过高时低频先糊；起点是把增益从低往高推，听底鼓音头是否从清楚变软、低频是否先糊。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出原文的电平数值，40 至 60 dB 与 -12 至 -6 dBFS 都只是起点，结论要来自你自己的回听。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 强音处削顶 | 用弱奏设了峰值 | 起点是改用演奏中最强的一段设峰值 |
| 弱奏处底噪明显 | 增益给得太小 | 起点是提高模拟段增益，而不是在数字段补推子 |
| 低频先糊 | 增益过高，接近削波 | 起点是把峰值落回 -12 至 -6 dBFS 示例区间 |
| 大声源一开就削波 | 忘记先按衰减垫 | 起点是先按衰减垫、再开 48V、最后慢慢加增益 |
| 低频仍不够厚 | 先换了话放 | 起点是回到距离与指向，再考虑染色 |
| 音头被压住 | 增益设置让瞬态受损 | 起点是对比两种增益下的字头是否还在 |

## 练习与验收标准

练习一：在 mutopia-001541 上用最强段设峰值，再回听弱奏底噪。验收：能说明为什么不能用弱奏设峰值、也不能用推子补。练习二：在 atepp-001319 上分别用最强段与最弱段设两次峰值。验收：能指出余量与底噪如何随设定变化，并解释 -12 至 -6 dBFS 只是示例区间。练习三：在 groove-000010 上把增益从低往高推。验收：能听出底噪与房间声同时变大、低频先糊，并说明 0 dBFS 是上限不是目标。练习四：比较两种增益下同一句话的字头。验收：能说明增益在模拟段、推子在数字段，两者影响的噪声不同，染色也不是保证。四项全过，才说明你能把话放与增益当成可核查的录音决定。

## 相关条目

进一步对照：[[glossary:preamp]]、[[glossary:gain]]、[[glossary:headroom]]、[[glossary:noise-floor]]。
:::

::: en

```image
{"src":"assets/images/prod-preamp-gain-en.svg","alt":"话放与增益的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Preamps and Gain: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

A microphone delivers only a few millivolts; plugged straight into a converter, it gives almost nothing. The preamp raises that signal to line level. How much gain you add, and where, sets the noise floor, the headroom and the tone, not just the loudness.

## Signal chain

Microphone → preamp → converter → workstation. A preamp usually offers 40 to 60 dB, sometimes with a pad and an impedance switch. Leave headroom in the analogue stage, and aim for peaks between -12 and -6 dBFS in the digital stage. Keep the analogue stage clean before asking the converter for more level.

## Placement and settings

For a loud source, engage the pad first, then 48 V, then raise gain slowly. Set the peak from the loudest passage, not the quietest, and do not fix it with a fader. If you want more low-end weight, try distance and polar pattern before changing the preamp.

```audiolab
{"type": "instrument", "gm": "Acoustic Guitar (nylon)", "synth": "plucked", "phrase": ["E3", "A3", "C4", "E4"], "label": "Headroom on a low-output instrument", "label_en": "Headroom on a low-output instrument", "hint": "先听合成近似，再听 GM 采样，留意音头是否被压住", "hint_en": "Compare synth and GM sample, listening for a compressed attack"}
```

## What to listen for

Raise gain from low to high and listen for hiss and room sound rising together. As clipping approaches, the low end usually blurs first. Compare the attack of the same phrase at two gain settings and hear whether it survives.

## Common misconceptions

- Gain and volume are the same → gain lives in the analogue stage, the fader in the digital stage, and they affect noise differently.
- The meter must reach 0 → 0 dBFS is a ceiling, not a target.
- Preamp colour always sounds better → colour is a choice, not a guarantee.

## Prerequisites and learning goals: what this is

Before reading, you only need to know that a microphone's output voltage is very small and must be amplified before a converter can record it, and that amplification happens before conversion. You need no electronics first, but you must separate three things: gain is in the analogue stage, the fader is in the digital stage, and the pad and impedance switch are two further preamp actions. By the end you should answer three questions: what preamps and gain are, why how much and where you add gain affects noise floor and headroom, and how to set a peak using the loudest passage and your ears. The 40-to-60 dB, -12-to--6 dBFS and 48 V below are starting points and examples for a sense of scale, not fixed settings; the real judgement comes from listening to noise, transients and clipping.

## Why these criteria hold

A microphone delivers only a few millivolts and plugged straight into a converter gives almost nothing, so the preamp raises it to line level. How much gain you add and where sets noise floor, headroom and tone rather than just loudness, because analogue gain amplifies the microphone signal together with the stage's self-noise, while too little gain leaves later noise relatively prominent. A preamp usually offers 40 to 60 dB and sometimes a pad and impedance switch to suit microphones of different output; leaving headroom in the analogue stage and peaking between -12 and -6 dBFS keeps the loudest hit from being cut and leaves room for the converter and later work. Keep the analogue stage clean before asking the converter for more level because analogue clipping cannot be repaired downstream. For a loud source, engage the pad, then 48 V, then raise gain slowly to avoid pushing the stage into clipping immediately. Set the peak from the loudest passage, not the quietest, and do not fix it with a fader, because the peak decides headroom, a quiet passage leaves you unprepared for a loud one, and a fader cannot recover lost signal-to-noise ratio. For more low-end weight, try distance and polar pattern before changing the preamp because low end is mostly decided by the capture relationship. Raising gain from low to high makes hiss and room sound rise together, and the low end blurs near clipping — that is the audible evidence for judging gain.

## Executable steps: how to hear it

1. Confirm the signal chain first: start with microphone → preamp → converter → workstation and confirm gain happens before conversion.
2. Handle a loud source: start with the pad, then 48 V, then raise gain slowly so the stage is not pushed into clipping at once.
3. Set the peak: start with the loudest passage and let the digital stage land in the -12-to--6 dBFS example range, not the quietest passage.
4. Check the analogue stage: start by confirming it has headroom and is not clipping before asking the converter for more level.
5. Listen for noise: start by raising gain from low to high and hearing whether hiss and room sound rise together, confirming the signal-to-noise ratio is acceptable.
6. Check transients: start by comparing the attack of the same phrase at two gain settings; near clipping the low end usually blurs first.
7. Treat the low end: start with distance and polar pattern rather than changing the preamp; colour is a choice, not a guarantee.
8. Return to the audiolab on this page and compare the synth approximation with the GM sample, listening for a compressed attack; if the attack blurs, start with the gain setting rather than changing instruments.

## A concrete case

Case one, mutopia-001541, a nylon-string guitar with low output where insufficient gain exposes the noise floor first: start by setting the peak from a louder passage and then listen to whether the noise floor in quiet passages is acceptable. Case two, atepp-001319, a piano with many quiet passages suited to setting peaks from both the loudest and quietest sections: start by setting the ceiling from the loudest section, then use the quietest to confirm noise does not cover the notes. Case three, groove-000010, a drum kit with strong transients where excessive gain blurs the low end first: start by raising gain from low to high and hear whether the kick attack turns from clear to soft and the low end blurs first. All three are in this page's instance list and can be re-listened to in the library; no level figures beyond the original text are given here, and 40 to 60 dB and -12 to -6 dBFS are starting points only. The conclusion must come from your own listening.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Loud passages clip | Peak set from a quiet passage | Start by setting the peak from the loudest passage |
| Noise obvious in quiet passages | Too little gain | Start by raising analogue gain rather than pushing a digital fader |
| Low end blurs first | Gain too high, near clipping | Start by bringing the peak back into the -12-to--6 dBFS example range |
| Loud source clips immediately | Pad not engaged | Start with the pad, then 48 V, then raise gain slowly |
| Low end still lacks weight | Preamp changed first | Start by returning to distance and polar pattern before considering colour |
| Attack compressed | Gain setting damaged the transient | Start by comparing whether the attack survives at two gain settings |

## Exercises and acceptance criteria

Exercise one: set the peak from the loudest passage on mutopia-001541 and listen to quiet-passage noise. Pass: you can say why the quietest passage and a digital fader cannot set the peak. Exercise two: set peaks twice on atepp-001319, once from the loudest and once from the quietest section. Pass: you can say how headroom and noise change and explain that -12 to -6 dBFS is an example range. Exercise three: raise gain from low to high on groove-000010. Pass: you can hear hiss and room sound rising together and the low end blurring first, and say that 0 dBFS is a ceiling, not a target. Exercise four: compare the attack of one phrase at two gain settings. Pass: you can say gain lives in the analogue stage and the fader in the digital stage, that they affect noise differently, and that colour is not a guarantee. Pass all four and you can treat preamp gain as a checkable recording decision.

## Related entries

See also: [[glossary:preamp]], [[glossary:gain]], [[glossary:headroom]], [[glossary:noise-floor]].
:::

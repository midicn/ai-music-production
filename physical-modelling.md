---
id: physical-modelling
site: prod
cat: B3
title: 物理建模
title_en: Physical Modelling
summary: 用弦与管的物理规律，实时算出共鸣。
summary_en: Calculate the resonance of strings and tubes in real time from physical rules.
level: standard
tags: [合成, 物理建模, 拨弦, 共鸣]
tags_en: [synthesis, physical modelling, plucked string, resonance]
alias: [物理建模, 物理模型, 波导合成, physical modelling, waveguide]
links:
  - "[[glossary:timbre]]"
  - "[[instrument:classical-guitar]]"
  - "[[instrument:violin]]"
  - "[[period:contemporary]]"
instances:
  - oga-000195 | 尼龙弦与闷音吉他交替，拨弦起音与琴体共鸣接近物理模型
  - oga-000097 | 三味线与钢琴并置，拨弦的短促衰减与琴弦张力感清楚
  - oga-000134 | 日本筝旋律配气氛铺底，拨弦的共鸣与按弦变化可辨
sources:
  - Julius O. Smith, Physical Audio Signal Processing.
  - Curtis Roads, The Computer Music Tutorial.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 要解决的事

不采样、不叠加正弦，能不能让合成器发出像真琴弦、真管体的声音？物理建模不录声音，而是把发声机制写成实时模型。

可核查的判据有三条：一是改阻尼时尾音长度是否按预期变化，二是改激励时起音是否从拨变成击或吹，三是改琴体共鸣时中低频厚薄是否跟着动。三条都成立，说明模型真的在算机制，而不是在播放固定录音。

## 读者前提与学习目标

开始前只需知道弦与管的发声可以拆成激励与共鸣两部分：拨、击、吹是激励，弦或管体是共鸣器。不必先学波导数学，只要能分清激励方式与共鸣体就够。读完应做到四件事：说出激励与共鸣各自管什么；判断阻尼大小如何影响尾音；用琴体滤波改变厚薄而不改音高；在实例里辨认拨弦与按弦的变化。本节的参数描述是起点和示例，用来建立尺度感，不是某台设备的精确设置。

## 背后的机制

大多数模型分激励与共鸣两部分。拨弦时，一小段噪声或脉冲进入延迟线，延迟长度决定音高，反馈路径里的低通决定高频衰减，这就是 Karplus-Strong 形态。管乐用波导模拟管内压力波，管长决定音高，开口与指孔改变共鸣峰。阻尼、张力、吹气噪声与琴体滤波再进一步修饰。模型越接近真实，越需要处理非线性与稳定性。

延迟线是弦模型的核心：声音在环里一圈圈传播，每圈损失一点高频与能量，于是自然形成衰减的谐波。延迟长度对应弦长，也就对应音高；反馈里的低通越强，高频掉得越快，音色越暗。管乐的波导把这套逻辑搬到压力波上，管长定音高，开口与指孔改变共鸣的位置。真实乐器还有非线性，比如弦的大振幅拉伸会改变音高，弓弦的粘滑会产生锯齿般的激励，模型要处理这些才不会失真或自激。

## 数值怎么变成声音

阻尼大则音尾收得快，像手掌闷住琴弦；阻尼小则余音长，像空弦。激励决定是拨、是击还是吹，琴体共鸣决定中低频的厚薄。张力与硬度改变音头亮度，吹气噪声增加气感。参数极端时，模型可能自激或失控。

调参可以按四条线走。阻尼从大到小，尾音从短到长，对应手掌闷弦到空弦。激励在拨、击、吹之间切换，起音形状随之改变。琴体共鸣抬高或压低中低频，音高不变但厚薄变。张力与硬度推高音头亮度，吹气噪声给管乐加气感。极端值要避免：阻尼太小会自激，非线性太强会失控；这些数值都是起点和示例，实际要按模型响应调整。

```image
{"src":"assets/images/prod-physical-modelling.svg","alt":"物理建模的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Physical Modelling: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先用一个基础拨弦模型，确认延迟长度决定音高，改变它时音高确实移动。
2. 把阻尼从小往大调，记录尾音由长到短的听感变化。
3. 切换激励方式，分别听拨、击、吹的起音差别。
4. 调整反馈里的低通，听高频衰减快慢对明暗的影响。
5. 改变琴体共鸣，确认中低频厚薄变化而音高不动。
6. 给管乐模型加吹气噪声，听气感增加的程度。
7. 推到参数极端，确认自激或失控的边界，再退回可用范围。
8. 在实例里找到对应的拨弦与共鸣，核对自己的判断。

## 耳朵要抓的点

先听尼龙弦与闷音吉他的交替，注意起音的软硬与衰减长度。再听三味线，拨弦短促、张力感强，尾音收得干净。最后听日本筝，按弦后音高与共鸣同时变化，这是采样很难逐音重现的。

听拨弦时先分开起音与尾音：起音由激励决定，软硬差别明显；尾音由阻尼决定，长短差别明显。闷音吉他的尾音短，是因为阻尼大，不是因为音高低。三味线的张力感来自激励与弦的硬度，听音头那一下的紧度。日本筝的按弦要听音高与共鸣一起变化，这正是机制模型优于逐音采样的地方：按弦改变的是弦的状态，不是换一个录音。

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (nylon)","synth":"plucked","phrase":["E3","B3","E4","G4"],"label":"尼龙弦的拨弦","label_en":"A plucked nylon string","hint":"先听起音与余音，再想象阻尼加大，尾音会立刻收短；物理模型调的就是这根弦的损耗","hint_en":"Hear the attack and tail, then imagine more damping shortening the tail at once; a physical model tunes exactly that loss"}
```
## 具体案例

本页实例给出三种拨弦机制。oga-000195 是尼龙弦与闷音吉他交替，拨弦起音与琴体共鸣接近物理模型，适合听阻尼改变尾音长度：尼龙弦尾音长，闷音吉他尾音短。oga-000097 是三味线与钢琴并置，拨弦的短促衰减与琴弦张力感清楚，适合分辨激励方式与弦硬度如何塑造音头。oga-000134 是日本筝旋律配气氛铺底，拨弦的共鸣与按弦变化可辨，适合听按弦时音高与共鸣同时移动。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 容易弄错的

把物理建模当成采样，它算的是机制而不是回放录音；以为模型一定比采样真实，参数不对时会更假；以为它只能做原声乐器，电吉他音箱与金属板也能建模。

还有一种误判是把阻尼当成音量。阻尼改变的是能量衰减的速度，影响尾音长度与高频保留，不是整体响度。另一个误区是以为机制模型无需调参就能自动像真乐器，实际上参数不对时它比采样更假，因为错误机制产生的声音没有真实录音兜底。


## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 模型自激或声音失控 | 阻尼过小或非线性过强 | 增大阻尼、降低非线性，退回稳定范围 |
| 改了参数却像换了采样 | 只调了音量或音高没调机制 | 确认改变的是阻尼、激励或共鸣体 |
| 尾音长短不受控制 | 阻尼参数没有接到衰减路径 | 检查阻尼是否作用于反馈环里的损耗 |
| 音头软硬不变 | 激励方式没有切换 | 在拨、击、吹之间切换后再听起音 |
| 中低频厚薄没变化 | 琴体滤波没有启用 | 打开琴体共鸣，确认音高不动而厚薄变 |
| 管乐听起来没有气感 | 吹气噪声太少 | 增加吹气噪声，注意不要盖过音高 |
| 实例与模型对不上 | 把机制差异当成音色偏好 | 在库里回听，按起音、尾音、共鸣逐项核对 |

## 练习与验收标准

练习一：在基础拨弦模型上做三档阻尼。验收标准是能听出尾音由长到短，并说明阻尼改变的是损耗而不是音量。

练习二：切换拨、击、吹三种激励。验收标准是能描述起音形状的变化，并指出哪一种最接近三味线的紧度。

练习三：只改琴体共鸣，保持音高不变。验收标准是能听出中低频厚薄的变化，并确认音高没有移动。

练习四：在 oga-000134 里听按弦后的变化。验收标准是能说明音高与共鸣同时变化，并解释为什么逐音采样难以重现这一点。

## 相关条目

进一步对照：[[glossary:timbre]]、[[instrument:classical-guitar]]、[[instrument:violin]]、[[period:contemporary]]。
:::

::: en

```image
{"src":"assets/images/prod-physical-modelling-en.svg","alt":"物理建模的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Physical Modelling: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem to solve

Without sampling or sines, can a synth sound like a string or tube? Physical modelling records no sound; it writes the mechanism as a real-time model.

Three checks decide whether it works: whether tail length changes when damping changes, whether the attack turns from pluck to strike or breath when excitation changes, and whether low-mid weight follows the body resonance. When all three hold, the model is computing a mechanism rather than replaying a fixed recording.

## Prerequisites and learning goals

Before starting, know that a string or tube can be split into excitation and resonator: pluck, strike and blow are excitations, while the string or tube is the resonator. You need no waveguide mathematics; separating the two is enough. By the end you should be able to do four things: state what excitation and resonator each control; judge how damping changes tail length; change body weight without changing pitch; and identify plucking and fretting changes in the instances. The parameter descriptions here are starting points and examples for scale, not exact settings of any device.

## The mechanism

Most models split into excitation and resonator. For a plucked string, a noise burst enters a delay line; the delay length sets pitch, and a low-pass in the feedback path sets how fast highs die away, the basic Karplus-Strong form. Wind instruments use waveguides to model pressure in a tube, where length sets pitch and openings shift resonances. Damping, tension, breath and body filtering refine the result. Closer models must handle nonlinearity and stability.

The delay line is the core of a string model: the sound travels round the loop again and again, losing a little high frequency and energy each time, which naturally creates a decaying harmonic tone. Delay length corresponds to string length and hence pitch; a stronger low-pass in the feedback makes highs die faster and the tone darker. Wind waveguides move the same logic onto pressure waves, with tube length setting pitch and openings shifting resonance. Real instruments also have nonlinearity, such as pitch changes from large string amplitude or stick-slip friction producing a saw-like excitation, which a model must handle to avoid distortion or self-oscillation.

## From numbers to sound

More damping shortens the tail, like a hand muting a string; less damping lets it ring. Excitation decides pluck, strike or breath; body resonance sets low-mid weight. Tension and stiffness brighten the attack; breath adds air to a wind model. At extremes, a model can self-oscillate or run away.

Tune along four lines. Damping from high to low takes the tail from short to long, matching a muted string to an open one. Excitation switches among pluck, strike and breath, changing the attack shape. Body resonance raises or lowers low-mid weight without moving pitch. Tension and stiffness brighten the attack, and breath noise adds air to a wind model. Avoid extremes: too little damping self-oscillates and too much nonlinearity runs away. These figures are starting points and examples, and should be adjusted to the model's response.

## Executable steps

1. Start with a basic plucked-string model and confirm that delay length sets pitch by changing it.
2. Move damping from low to high and record the tail changing from long to short.
3. Switch excitation and listen separately to pluck, strike and breath attacks.
4. Adjust the low-pass in the feedback and hear how fast highs decay affects brightness.
5. Change body resonance and confirm low-mid weight moves while pitch stays fixed.
6. Add breath noise to a wind model and hear how much air it adds.
7. Push to extreme values, confirm the edge of self-oscillation or runaway, then retreat.
8. Find the matching plucks and resonances in the instances and check your judgement.

## What the ear should catch

Hear nylon and muted guitar alternate, noting the hardness of the attack and the length of decay. Then hear the shamisen, short and tense, with a clean tail. Finally hear the koto, where pressing a string changes pitch and resonance together, a detail samples struggle to reproduce.

For a pluck, separate attack from tail: the attack comes from excitation and differs clearly in hardness; the tail comes from damping and differs in length. The muted guitar's short tail is due to high damping, not low pitch. The shamisen's tension comes from excitation and string stiffness, heard in the tightness of the attack. For the koto, listen for pitch and resonance moving together, which is where a mechanism model beats per-note sampling: fretting changes the state of the string, not the recording chosen.

```audiolab
{"type":"instrument","gm":"Acoustic Guitar (nylon)","synth":"plucked","phrase":["E3","B3","E4","G4"],"label":"A plucked nylon string","label_en":"A plucked nylon string","hint":"Hear the attack and tail, then imagine more damping shortening the tail at once; a physical model tunes exactly that loss","hint_en":"Hear the attack and tail, then imagine more damping shortening the tail at once; a physical model tunes exactly that loss"}
```
## A concrete case

The instances give three plucking mechanisms. oga-000195 alternates nylon and muted guitar, whose attack and body resonance are close to a physical model, ideal for hearing damping change tail length: the nylon string rings long, the muted one short. oga-000097 sets shamisen beside piano, with short decay and clear string tension, suited to telling how excitation and stiffness shape the attack. oga-000134 pairs a koto melody with a pad, with audible resonance and fretting changes, ideal for hearing pitch and resonance move together. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Easy to get wrong

That physical modelling is sampling, when it computes a mechanism; that a model is more real, when wrong parameters make it faker; that it only handles acoustic instruments, when cabinets and metal plates can be modelled too.

Another misjudgement is treating damping as volume. Damping changes the rate of energy loss, affecting tail length and high-frequency retention, not overall loudness. Also avoid assuming a mechanism model automatically sounds real without tuning: with wrong parameters it sounds faker than a sample, because a wrong mechanism has no real recording to fall back on.


## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The model self-oscillates or runs away | Damping too low or nonlinearity too strong | Increase damping, reduce nonlinearity, return to a stable range |
| A parameter change sounds like a sample swap | Only volume or pitch was changed, not the mechanism | Confirm the change is to damping, excitation or resonator |
| Tail length is uncontrollable | Damping is not wired to the loss in the feedback loop | Check that damping acts on loop losses |
| Attack hardness never changes | Excitation method was not switched | Switch among pluck, strike and blow and listen again |
| Low-mid weight does not move | Body filtering is disabled | Enable body resonance and confirm pitch stays fixed |
| A wind model has no air | Breath noise too low | Increase breath noise without covering the pitch |
| An instance does not match the model | Mechanism difference was mistaken for taste | Re-listen and check attack, tail and resonance one by one |

## Exercises and acceptance criteria

Exercise one: apply three damping settings to a basic pluck. The acceptance criterion is hearing the tail shorten and stating that damping changes loss rather than volume.

Exercise two: switch among pluck, strike and blow. The acceptance criterion is describing the change in attack shape and naming which comes closest to the shamisen's tightness.

Exercise three: change only body resonance while holding pitch. The acceptance criterion is hearing low-mid weight change and confirming that pitch did not move.

Exercise four: listen to the fretting change in oga-000134. The acceptance criterion is explaining that pitch and resonance move together and why per-note sampling struggles to reproduce it.

## Related entries

See also: [[glossary:timbre]], [[instrument:classical-guitar]], [[instrument:violin]], [[period:contemporary]].
:::

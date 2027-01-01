---
id: soundtoys-bundle
site: prod
cat: C
order: 14
title: Soundtoys（饱和、延迟与调制）
title_en: Soundtoys (Saturation, Delay and Modulation)
summary: 一套带明显性格的效果器，染色、回声与摆动各有一件。
summary_en: A bundle with audible character, covering saturation, echo and movement with one tool each.
level: standard
tags: [插件, 饱和, 延迟, 调制]
tags_en: [plugin, saturation, delay, modulation]
alias: [Soundtoys, Soundtoys 5, Decapitator, EchoBoy, Little AlterBoy, 饱和插件]
tool_kind: plugin
tool_vendor: Soundtoys
tool_form: 插件
tool_platforms: [macOS, Windows]
tool_price: 买断
tool_jobs: [混音, 声音设计, 编曲]
tool_verified: 2026-10-30
links:
  - "[[glossary:delay]]"
  - "[[glossary:harmonics]]"
  - "[[glossary:phase]]"
instances:
  - groove-000000 | 138 BPM 放克鼓循环，军鼓与踩镲的瞬态密，饱和加多少立刻听得出来（C1）
  - mutopia-000005 | 阿瓜多古典吉他练习曲，拨弦干净，适合听延迟与调制是否盖住起音（C1）
  - oga-000004 | 游戏战斗配乐，编制满、瞬态硬，失真与滤波的取舍比纯音乐更明显（C1）
sources:
  - Soundtoys 官方产品页的插件清单与授权方式说明（公开资料）。
  - 饱和、延迟与调制类效果的常见用法，参考混音惯例。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 它能完成什么

给鼓组、贝斯或人声加一层可听的厚度与咬字，不必真的过一遍磁带。把一条干旋律送进短延迟或磁带式回声，做出空间与重复。用移调与共振峰控制做人声的另一种性别或年龄，或做和声层。在双轨人声或吉他上做细微的时间与音高差，让声部变宽。把鼓组或贝斯送进失真，做副歌前后的强弱对比。用滤波与颤音做运动感，把静态的铺底推起来。

## 它怎么工作

这一套不是同一个算法的多个皮肤，而是各自独立的处理。饱和类用非线性电路模型给信号加谐波，输入越大越脏；延迟类用磁带、模拟或数字的延迟线，反馈路径里常带滤波；调制类用短延迟与相位偏移做出摆动；移调类把音高与共振峰分开移动，所以能改音色而不只是改音高。共同点是界面直接、听感先行，参数多半只有几个，但每个都会明显改变结果。同一插件在单声道与立体声轨上的行为不同，宽度类尤其明显。

## 边界与坑

- 全部插件都要 iLok 授权，机器授权或加密狗二选一；换电脑与协作前先把授权算进流程。
- 染色是它的目的，不是副作用。需要透明处理时，这套会先把声音改掉。
- 延迟的反馈推高会自激，现场要设上限并留一个旁通。
- 部分插件对采样率与过采样敏感，高频失真在 96 kHz 工程里可能比 48 kHz 更明显。
- 版本升级与插件格式跟随安装器，老工程打开前要确认对方版本不低于制作时的版本。
- 没有独立运行版，也没有硬件复刻；现场要带走的是工程与授权，不是机架。

## 替代与搭配

要更可控的饱和看 FabFilter Saturn 2；要整套复古染色看 Universal Audio 的插件线；只要干净延迟，ValhallaDelay 更省事。它常放在 Valhalla 混响之前：先做出脏与重复，再让混响把尾巴接住。

## 上手路径

先学饱和的输入与输出补偿，再学延迟的反馈与滤波，最后学移调时的共振峰。配合「延迟」「谐波」「相位」三篇读。

## 读者前提与学习目标

读前你需要知道饱和会往信号里加谐波，延迟的反馈会产生重复，调制用短延迟与相位偏移做出摆动，也知道音高与共振峰不是一回事；这些概念在「延迟」「谐波」「相位」三篇里有铺垫。学完这篇，你应该能回答：什么时候值得用明显的染色，什么时候必须换透明插件；怎么在一条干净吉他上验证饱和与短延迟的量；以及 iLok 与版本约束怎么影响协作。文中数值都是起点或示例。

```image
{"src":"assets/images/prod-soundtoys-bundle.svg","alt":"Soundtoys（饱和、延迟与调制）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Soundtoys (Saturation, Delay and Modulation): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先确认 iLok 授权与插件格式在项目机器上可用，打开老工程前确认版本不低于制作时的版本。
2. 在一条干吉他上做饱和：把输入推起，再用输出补偿把响度拉回，等响 A/B。
3. 加短延迟时反馈起点取小，把滤波放在反馈路径上，听拨弦起音有没有被糊掉。
4. 在鼓组上分别试失真与滤波，标出副歌前后需要的强弱对比，不要一次全开。
5. 人声移调先设共振峰再动音高，听元音变化是否自然。
6. 双轨人声或吉他做微小时值与音高差，起点少量，避免 chorus 感过头。
7. 现场用之前给反馈设上限并留旁通；96 kHz 工程里高频失真要单独听。

## 具体案例

用 groove-000000（138 BPM 放克鼓组）判断饱和量：军鼓与踩镲的瞬态很密，饱和加多少立刻听得出来，起点取轻再往上推。用 mutopia-000005（阿瓜多古典吉他练习曲）检查延迟与调制：拨弦干净，任何起音被盖住都容易发现。用 oga-000004（游戏战斗配乐）比较失真与滤波：编制满、瞬态硬，这里取舍比纯音乐更明显，先用滤波试，再决定是否加失真。三首都在实例清单里，可逐条回放复核。

## 怎么听出来：参数与听感的对应

| 调整 | 听感变化 | 验证办法 |
|---|---|---|
| 输入驱动加大 | 谐波更多、更厚也更脏 | 等响 A/B |
| 输出补偿回升 | 响度一致、比较才公平 | 看表头再听 |
| 反馈加大（起点少量） | 回声更多、过高会自激 | 设上限并留旁通 |
| 反馈路径加滤波 | 回声逐次变暗 | 听重复的高频 |
| 保留共振峰 | 移调后音色更自然 | 听元音是否失真 |

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 声音全往同一个方向走 | 把染色当默认 | 与未处理版等响 A/B |
| 啸叫自激 | 反馈推得太高 | 降低反馈并设上限 |
| 高频失真刺耳 | 对采样率敏感 | 换采样率或降低驱动 |
| 老工程打不开 | 版本低于制作版本 | 升级到不低于原版本 |
| 干声变糊 | 短延迟太长或调制太深 | 收短延迟、减小调制 |
| 现场换机无声 | iLok 授权没迁 | 提前确认授权方式 |

## 练习与验收标准

练习一：在 groove-000000 上给鼓组加饱和，验收：等响 A/B 时军鼓起音仍清楚，没有只剩一团。练习二：在 mutopia-000005 上加短延迟与调制，验收：拨弦的起音没被盖住，回声落在节拍之后。练习三：在 oga-000004 上做一次失真与滤波的取舍，验收：战斗段瞬态不糊，且副歌前后的强弱对比能听出来。三项通过，才算把这套装成可用的工具。

```audiolab
{"type":"instrument","gm":"Electric Guitar (clean)","synth":"plucked","phrase":["E3","G3","B3","E4","B3","G3"],"label":"一段干吉他，待加厚","label_en":"A dry guitar line to thicken","hint":"先听拨弦的起音，再想饱和会添哪些谐波、短延迟会不会糊掉它","hint_en":"Hear the pick attack first, then imagine which harmonics saturation adds and whether a short delay smears it"}
```

## 相关条目

进一步对照：[[glossary:delay]]、[[glossary:harmonics]]、[[glossary:phase]]。
:::

::: en
## What it lets you finish

Add audible weight and bite to drums, bass or a vocal without running to tape. Send a dry line into a short delay or tape echo to create space and repetition. Change a voice's apparent age or gender, or build a harmony layer, by moving pitch and formants separately. Widen a doubled vocal or guitar with tiny timing and tuning differences. Push drums or bass into distortion to mark the step from verse to chorus. Create movement with filtering, phase and tremolo so a static bed starts to push.

## How it works

This is not one algorithm reskinned. Saturation tools add harmonics through non-linear circuit models, and the harder they are driven the dirtier they get. Delay tools use tape, analogue or digital delay lines, often with filtering in the feedback path. Modulation tools combine short delays and phase offset to create sway. The pitch tool moves pitch and formants independently, so it changes timbre rather than only tuning. What they share is a direct interface and an ear-first design: few controls, each audibly consequential. A tool behaves differently on mono and stereo tracks, and the width processors show it most.

## Limits and traps

- Every plugin requires iLok authorisation, either machine-bound or on a dongle; factor that into machine changes and collaboration.
- Colour is the purpose, not a side effect. When a job needs transparency, this bundle changes the sound before you can decide.
- High delay feedback self-oscillates, so set a ceiling and keep a bypass ready for live use.
- Some tools are sensitive to sample rate; high-frequency distortion can differ between 96 kHz and 48 kHz sessions.
- Updates and plugin formats come through the installer, so confirm a collaborator's version is not older than the one a session was made with.
- There is no standalone version and no hardware reissue; a show travels with the session and the licence, not a rack.

## Alternatives and pairings

For more controlled saturation, FabFilter Saturn 2. For a whole vintage colour palette, Universal Audio's plugin line. If you only need clean delay, ValhallaDelay is simpler. Soundtoys usually sits before Valhalla reverb: make the dirt and the repeats first, then let the reverb catch the tail.

## First three things to learn

Learn input drive against output compensation, then feedback and filtering in the delay, then formants when shifting pitch. Read the site's pages on delay, harmonics and phase alongside it.

## Reader prerequisites and learning goals

Before reading, you should know that saturation adds harmonics, that a delay's feedback creates repeats, that modulation uses short delays and phase offsets, and that pitch and formants are not the same thing; the pages on delay, harmonics and phase cover these. By the end you should be able to answer: when audible colour is worth using and when a transparent plug-in is required; how to verify the amount of saturation and short delay on one clean guitar; and how iLok and version constraints affect collaboration. All values are starting points or examples.

## Executable steps

1. Confirm the iLok authorisation and plug-in formats work on the project machines, and that older sessions are opened with a version no earlier than the one used to make them.
2. Add saturation on a clean guitar: raise the input, then bring level back with output compensation and compare at matched loudness.
3. For a short delay, start with little feedback and put filtering in the feedback path; listen for a smeared pick attack.
4. Try distortion and filtering separately on a drum kit, marking the contrast needed before and after the chorus rather than opening everything at once.
5. On a vocal, set formants before moving pitch, and listen for natural vowels.
6. Use tiny timing and tuning differences on doubled vocals or guitars, starting small to avoid too much chorus effect.
7. Before a live date, cap feedback and keep a bypass ready; on 96 kHz sessions, listen separately for high-frequency distortion.

## Concrete cases

Use groove-000000 (a 138 BPM funk kit) to judge saturation: dense snare and hat transients make the amount obvious immediately, so start light and push up. Use mutopia-000005 (an Aguado guitar study) to check delay and modulation: clean plucking makes any smeared attack easy to hear. Use oga-000004 (game battle music) to weigh distortion against filtering: a full arrangement and hard transients make the trade-off clearer than in solo music, so try filtering first and add distortion only if needed. All three tracks are in the instance list and can be replayed.

```image
{"src":"assets/images/prod-soundtoys-bundle-en.svg","alt":"Soundtoys（饱和、延迟与调制）的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Soundtoys (Saturation, Delay and Modulation): 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: mapping parameters to sound

| Adjustment | What changes | How to verify |
|---|---|---|
| More input drive | More harmonics, thicker and dirtier | Compare at matched loudness |
| Output compensation restored | Fair level for comparison | Watch the meter, then listen |
| More feedback (start small) | More repeats, self-oscillation if too high | Set a ceiling and keep a bypass |
| Filtering in the feedback path | Repeats darken over time | Hear the top of each repeat |
| Formants retained | Timing-shifted timbre sounds natural | Listen for vowel distortion |

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Everything drifts the same way | Colour used as a default | A/B against the untreated track at matched level |
| Howling feedback | Feedback pushed too high | Lower it and set a ceiling |
| Harsh high-frequency distortion | Sensitivity to sample rate | Change rate or reduce drive |
| Old session will not open | Version older than the session | Update to at least the original version |
| Dry sound turns to mush | Delay too long or modulation too deep | Shorten the delay and reduce depth |
| No sound on another live machine | iLok licence not migrated | Confirm the authorisation route in advance |

## Exercises and acceptance criteria

Exercise one: add saturation to the kit on groove-000000. Pass when the snare attack remains clear at matched loudness rather than becoming one lump. Exercise two: add a short delay and modulation on mutopia-000005. Pass when the pluck attack stays intact and the echo lands behind the beat. Exercise three: choose between distortion and filtering on oga-000004. Pass when the battle transients stay clear and the verse-to-chorus contrast is audible. All three mean the bundle is usable as a tool.

```audiolab
{"type":"instrument","gm":"Electric Guitar (clean)","synth":"plucked","phrase":["E3","G3","B3","E4","B3","G3"],"label":"一段干吉他，待加厚","label_en":"A dry guitar line to thicken","hint":"先听拨弦的起音，再想饱和会添哪些谐波、短延迟会不会糊掉它","hint_en":"Hear the pick attack first, then imagine which harmonics saturation adds and whether a short delay smears it"}
```

## Related entries

See also: [[glossary:delay]], [[glossary:harmonics]], [[glossary:phase]].
:::

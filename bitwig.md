---
id: bitwig
site: prod
cat: C
order: 8
title: Bitwig Studio
title_en: Bitwig Studio
summary: 以调制系统与模块化环境为核心的 DAW，声音设计与现场电子常用。
summary_en: A DAW built around modulation and a modular environment, common in sound design and live electronics.
level: standard
tags: [DAW, 声音设计, 模块化]
tags_en: [DAW, sound design, modular]
alias: [Bitwig, Bitwig Studio, 比特维格]
links:
  - "[[glossary:daw]]"
  - "[[glossary:sound-design]]"
  - "[[instrument:eurorack]]"
instances:
  - oga-000022 | 近一分钟的环境游戏配乐，适合对照调制下的音色变化
  - oga-000056 | 半分钟的神秘循环，用来对照片段触发与声音设计
  - groove-000014 | 两分多钟的爵士放克律动，可对照节奏层的调制与编排
  - oga-000037 | 两分半的荒废场景配乐，用来对照长音与滤波的运动
sources:
  - 厂商公开的产品说明、平台与升级方式（2026-10 复核）。
  - 调制、逐音控制与模块化环境的功能范围（官方文档）。
  - 工程交换与插件格式的限制，参考 DAW 文档。
updated: 2026-12-18
tool_kind: daw
tool_vendor: Bitwig
tool_form: 桌面应用
tool_platforms: [Windows, macOS, Linux]
tool_price: 买断
tool_jobs: [声音设计, 编曲, 现场演出]
tool_verified: 2026-10-30
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 它能完成什么

用片段启动器搭 loop，再把即兴触发录成线性编曲。给任何设备加调制器，做出会呼吸的音色与节奏。在模块化环境里从零搭合成器或效果器，存成可复用设备。用复音表情与逐音调制写表情丰富的合成器声部。用同一套素材做现场版与发行版，编曲与片段共用一个工程，导出成品与分轨或交给别人继续；给影像做氛围底噪与脉冲，虽然不做专业打点。把现场演出录回工程，再在同一份文件里剪成发行版本。

## 读者前提与学习目标

开始前只需要分清两件事：调制是把一个变化送到参数上，模块化是把信号链自己接出来。会动不等于好听，这是最该早一点建立的判断。本节提到的速度与网格数字都是起点和示例，用来建立尺度感，不是固定设置。读完应做到四件事：说清片段启动器与编曲视图各自适合什么任务；把一个调制器指到具体参数上；在模块化环境里接出一条最小信号链；判断一段工程换人接手时要先读什么。你不需要先学完合成，只要知道参数可以被别的东西推动就够。

## 它怎么工作

双视图：片段触发与线性编曲，每条轨可以在两者间切换。调制是核心，调制器能指向设备上的任何参数，逐音调制把表情写到单个音。模块化环境把振荡器、滤波器与逻辑模块连成信号链，自己决定走法。内置合成器覆盖减法、相位失真与采样。调制器可以串联、相乘或按条件触发，复杂运动不必逐段画自动化。工程的速度与调制也能被外部控制器推动。关键词是片段启动器、调制器、模块化环境、复音表情。

## 边界与坑

- 自带采样库与管弦音源少，传统制作要另配。
- 没有记谱与视频配乐流程，长片配乐要换工具。
- 没有 AAF 或 OMF，跨 DAW 只能交分轨。
- 调制与模块化学习成本高，容易做出能动但不好听的声音。
- 生态与教程规模小于 Ableton、Cubase，遇到问题可查的资料少。
- 升级采用按年计划，停更后仍能用，但新功能要续计划。
- 模块化补丁难读，别人接手你的工程要先花时间理解信号链。
- 快捷键与操作习惯自成一套，换宿主后要重建肌肉记忆。

```image
{"src":"assets/images/prod-bitwig.svg","alt":"Bitwig Studio 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bitwig Studio: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先用片段启动器搭两段 loop，把一次触发录进编曲视图，确认两边都能播放。
2. 给一个设备参数加上调制器，把调制量从零慢慢加，听变化是帮忙还是抢戏。
3. 试一次逐音调制：把表情写到单个音上，再关掉比较，确认差别来自调制而不是音色本身。
4. 在模块化环境里接一条最小链：振荡器到滤波器到输出，先让它出声再谈复杂。
5. 给调制器设一个条件触发，比较一直变化与按条件变化的听感差别。
6. 用外部控制器推动速度或调制量，确认工程里的变化可以被手控制。
7. 把做好的设备存成可复用对象，再给信号链写一行说明，方便别人接手。
8. 冻结重轨、设定缓冲，做一次从触发到导出的完整跑通。

## 替代与搭配

现场与电子但想要更大生态，Ableton Live 更稳；想要硬件模块化，Eurorack 与配套接口是另一条路；传统编曲与录音，Logic 或 Cubase 更完整。搭配复音表情控制器、模块化硬件与任何 VST3 插件。

## 具体案例

用本页四首实例做一次可核查的调制对照：oga-000022 是近一分钟的环境游戏配乐，适合对照调制下的音色变化；oga-000056 是半分钟的神秘循环，用来对照片段触发与声音设计；groove-000014 是两分多钟的爵士放克律动，可对照节奏层的调制与编排；oga-000037 是两分半的荒废场景配乐，用来对照长音与滤波的运动。核查动作是：先在第二首上确认触发流程，再拿第一首和第四首听音色与滤波的变化，最后用第三首看节奏层会不会被调制拖住。四首都列在本页实例里，可以在库中回听核查；这里不声称任何补丁一定比原曲好听。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 声音一直在动但不好听 | 调制量过大或目标参数选错 | 把调制量回到零，逐个参数重新加 |
| 片段与编曲互相覆盖 | 两套视图混用 | 明确哪条轨在哪种视图录制，再对照片段 |
| 工程交给别人后没人读懂 | 模块化补丁难读 | 存成可复用设备并写一行信号链说明 |
| 换宿主后操作不跟手 | 快捷键与习惯自成一套 | 先重建常用操作，再谈效率 |
| 传统制作缺音源 | 自带采样库与管弦音源少 | 另配合适的音源，不要靠调制补 |
| 跨 DAW 交不出可编辑工程 | 没有 AAF 或 OMF | 改交分轨并附说明 |
| 停更后没有新功能 | 升级采用按年计划 | 评估长期需要再决定续不续 |

## 上手路径

先学三件事：片段与编曲的录制、调制器、模块化环境里的最小信号链。配合「减法合成」「采样器的结构」「参数自动化」读。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"t t t t t t t t t t t t","bpm":120,"label":"120 BPM 的三连音网格","label_en":"A triplet grid at 120 BPM","hint":"先听三连音的流动，再想调制怎样让它不呆板","hint_en":"Hear the triplet flow, then imagine modulation keeping it alive"}
```
## 练习与验收标准

练习一：用 oga-000056 搭两段片段并录进编曲视图。验收标准是能指出哪条轨用触发、哪条用线性录制，重录一次结果一致。

练习二：给一个参数加调制器，把量从零加上去并写出听感变化。验收标准是能说明什么时候调制从帮忙变成抢戏。

练习三：在模块化环境里接出振荡器到滤波器到输出的最小链，再存成设备。验收标准是另一人照你写的说明能找到信号走向。

练习四：拿 oga-000037 对照长音与滤波运动，再做一次冻结与导出。验收标准是导出前后听感一致，且重轨不再卡顿。

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:sound-design]]、[[instrument:eurorack]]。
:::

::: en

```image
{"src":"assets/images/prod-bitwig-en.svg","alt":"Bitwig Studio 的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Bitwig Studio: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What it lets you finish

Build loops in the clip launcher, then record a performance into a linear arrangement. Add modulators to any device and make timbres and rhythms that breathe. Build a synth or effect from scratch in the modular environment and save it as a reusable device. Write expressive synth parts with polyphonic expression and per-note modulation. Keep a live version and a release version of one set of material, with clips and arrangement in one project, and export a master or stems. Make atmospheric beds and pulses for picture, though not professional hit-points; record a live performance back into the project and cut a release version from it.

## Prerequisites and learning goals

Before starting, separate two things: modulation sends a change to a parameter, and modular patching builds the signal chain yourself. Movement is not the same as musicality, and that distinction is worth learning early. The tempo and grid numbers here are starting points and examples for scale, not fixed settings. By the end you should be able to do four things: say which task each view suits; point a modulator at a specific parameter; build a minimal chain in the modular environment; and say what a newcomer must read first in one of your projects. You do not need synthesis first — knowing that a parameter can be moved by something else is enough.

## How it works

Two views: clip launching and linear arrangement, and each track can switch between them. Modulation is the core; modulators can target any parameter on a device, and per-note modulation writes expression into a single note. The modular environment wires oscillators, filters and logic modules into a signal chain you define. Built-in synths cover subtractive, phase-distortion and sampling. Tempo and modulation can be driven from external controllers. Vocabulary: clip launcher, modulator, modular environment, polyphonic expression.

## Limits and traps

- Stock sample libraries and orchestral sounds are few, so traditional production needs outside material.
- There is no notation and no video-scoring workflow, so long-form scoring means another tool.
- There is no AAF or OMF, so moving between DAWs means stems.
- Modulation and modular patching take time to learn, and it is easy to make sounds that move without sounding good.
- The ecosystem and tutorial base are smaller than Ableton's or Cubase's, so unusual questions find fewer answers.
- Upgrades follow a yearly plan; the app keeps working when it lapses, but new features require renewing.
- Modular patches are hard to read, so whoever inherits your project must first trace the signal chain.

## Executable steps

1. Build two loops in the clip launcher, record one triggering pass into Arrangement, and confirm both play back.
2. Add a modulator to a device parameter; raise the amount from zero and hear whether the change helps or competes.
3. Try per-note modulation: write expression into a single note, switch it off, and confirm the difference comes from modulation rather than the sound itself.
4. In the modular environment, patch a minimal chain — oscillator to filter to output — and make it sound before adding complexity.
5. Set one condition on a modulator and compare continuous change with conditional change.
6. Drive tempo or modulation amount from an external controller and confirm the changes can be shaped by hand.
7. Save the finished device for reuse and write one line about the signal chain for whoever inherits it.
8. Freeze heavy tracks, set the buffer, and run one complete pass from triggering to export.

## Alternatives and pairings

For live electronics with a larger ecosystem, Ableton Live is steadier. For hardware modular, Eurorack with a suitable interface is another route. For traditional arranging and recording, Logic or Cubase is more complete. Pair Bitwig with an expressive controller, modular hardware and any VST3 plug-in.

## A concrete case

Use the four instances for a verifiable modulation comparison: oga-000022 is a near-one-minute ambient game cue, good for changes under modulation; oga-000056 is a half-minute mysterious loop, useful for clip triggering and sound design; groove-000014 is a two-plus-minute jazz-funk groove, useful for checking whether modulation drags the rhythmic layer; oga-000037 is a two-and-a-half-minute abandoned-scene cue for long notes and filter movement. The verifiable action is to confirm the triggering flow on the second, then hear timbral and filter movement on the first and fourth, and finally check the rhythmic layer on the third. All four are listed in this page's instances and can be re-listened to in the library; this entry makes no claim that any patch beats the original.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The sound keeps moving but is unmusical | Too much modulation or the wrong target | Return the amount to zero and add parameters one at a time |
| Clips and arrangement overwrite each other | The two views are mixed | Decide per track where it is recorded, then compare one clip |
| Nobody can read the handed-off project | Modular patches are hard to follow | Save a reusable device and write one line about the chain |
| Shortcuts feel wrong in another host | The app has its own habits | Rebuild common actions before chasing speed |
| Traditional production lacks sounds | Stock sample and orchestral libraries are few | Add suitable sources instead of asking modulation to fill in |
| No editable project crosses DAWs | No AAF or OMF | Deliver stems with a written note |
| New features stop arriving | Upgrades follow a yearly plan | Decide whether to renew based on long-term needs |

## First three things to learn

Learn three things first: recording clips into the arrangement, modulators, and the smallest useful signal chain in the modular environment. Read the entries on subtractive synthesis, sampler architecture and parameter automation.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"t t t t t t t t t t t t","bpm":120,"label":"A triplet grid at 120 BPM","label_en":"A triplet grid at 120 BPM","hint":"Hear the triplet flow, then imagine modulation keeping it alive","hint_en":"Hear the triplet flow, then imagine modulation keeping it alive"}
```
## Exercises and acceptance criteria

Exercise one: build two clips from oga-000056 and record them into Arrangement. The acceptance criterion is naming which track uses triggering and which uses linear recording, with the same result on a second take.

Exercise two: add a modulator to one parameter, raise it from zero, and write down the change. The acceptance criterion is saying when modulation stops helping and starts competing.

Exercise three: patch oscillator to filter to output in the modular environment and save it as a device. The acceptance criterion is that another person can follow the chain from your one-line note.

Exercise four: compare long notes and filter movement on oga-000037, then freeze and export. The acceptance criterion is that the export matches what you heard and heavy tracks no longer stutter.

## Related entries

See also: [[glossary:daw]], [[glossary:sound-design]], [[instrument:eurorack]].
:::

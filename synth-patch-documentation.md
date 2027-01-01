---
id: synth-patch-documentation
site: prod
cat: B3
title: 音色存档
title_en: Documenting a Patch
summary: 音色要能被别人原样调回来，参数、版本与依赖缺一不可。
summary_en: A patch is archived only when someone else can recall it exactly; parameters, versions and dependencies have to travel with it.
level: standard
tags: [音色设计, 预设, 版本, 归档, 复现]
tags_en: [sound design, presets, versions, archiving, recall]
alias: [音色存档, 预设管理, 音色归档, patch documentation, preset recall]
order: 412
links:
  - "[[glossary:synthesizer]]"
  - "[[instrument:prophet-5]]"
  - "[[instrument:software-synth]]"
  - "[[glossary:midi-protocol]]"
instances:
  - oga-000329 | 合成铜管的调制轮事件写了数百条，不记下路由与深度就无法复原（C1）
  - oga-000270 | 多条通道各自写入混响与合唱深度，存档要连控制器一起去（C1）
  - oga-000327 | 弯音事件密集，音高作为调制目标被反复推动，重开工程容易失真（C1）
  - oga-000163 | 锯齿主音与铺底共用音色家族，适合练习按层记录参数（C1）
sources:
  - Sequential Circuits，Prophet-5 用户手册（厂商文档）— 预设保存与调用
  - MIDI Association，MIDI 1.0 Detailed Specification — 控制器与音色消息
  - Gordon Reid，Sound On Sound Synth Secrets — 参数与调制路由
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
三个月后打开旧工程，同一个预设听起来不一样：插件升级了，波表换了版本，采样路径断了。音色存档要解决的不是记下来，而是换一台机器也能调回来。

## 存档要存五样

| 项目 | 记什么 | 为什么 | 怎么记 |
|---|---|---|---|
| 参数 | 振荡器、滤波器、包络、效果 | 决定音色骨架 | 预设文件加参数表 |
| 调制 | 源、目标、深度、曲线 | 决定运动与手感 | 调制矩阵截图或表格 |
| 依赖 | 波表、采样、第三方预设 | 缺一个音色就变 | 文件名加版本与校验值 |
| 环境 | 插件版本、固件、DAW | 升级会改算法 | 写进预设说明 |
| 试听 | 固定 MIDI 与渲染片段 | 用耳朵验收 | 与预设放同一目录 |

## 读者前提与学习目标

读这节前，你只要能打开一个预设窗口，看清振荡器、滤波器、包络与调制矩阵各在哪一页；不必先懂合成原理，也不必会写脚本。读完应做到四件事：列出随音色一起走的五样东西，并说出各自缺了会怎样；判断一份工程该做到预设、工程快照还是文字说明的粒度；用音色名、版本、日期写一条合规的文件名；在改过控制器编号的工程里找出最容易被漏掉的自动化。下面提到的版本号与保存步骤都是起点和示例，不是固定设置，换插件或换团队约定要重新试。还要接受一个前提：存档的目的不是记下来，而是换一台机器也能调回来，所以耳朵验收和参数表同样重要。

## 三种粒度

最小粒度是预设文件，只保证参数一致；中等粒度是工程快照，连同 MIDI、自动化与效果链一起存；最大粒度是文字说明，写清设计意图、可替换部件与已知问题。演出与协作至少要做到中等粒度，因为自动化往往写在工程里，不在预设里。

```image
{"src":"assets/images/prod-synth-patch-documentation.svg","alt":"音色存档的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Documenting a Patch: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先给音色定一个名字，从一点零起版，把设计意图写在预设说明第一行。
2. 导出预设文件，再单独抄一张参数表，覆盖振荡器、滤波器、包络与效果。
3. 把调制矩阵逐行记下来：源、目标、深度、曲线，截图与表格各留一份。
4. 收集波表、采样与第三方预设，文件名带版本与校验值，缺一个就补一个。
5. 记下插件版本、固件与 DAW 版本，写进预设说明，不要只留在心里。
6. 准备一段固定 MIDI 与一次渲染，和预设放在同一目录，当作耳朵验收依据。
7. 保存工程快照，确认自动化与效果链一起存下来，尤其检查被重新映射的控制器编号。
8. 换一台机器或改一次采样率重开，先播固定 MIDI 对照音头与两秒后的亮度，再写一行这次改了什么。

## 命名与版本

文件名用音色名加版本加日期，版本从一点零开始：改听感升大版本，微调参数升小版本。每次保存附一行说明，写清改了什么、为什么改。别用 final、new、good 这类词，三个月后没人分得清。

## 具体案例

拿 oga-000329 做第一组对照：合成铜管的调制轮事件写了数百条，路由与深度不记下来就无法复原；把调制矩阵抄成表，再改一次其中一条的深度，对照固定 MIDI 听手感的差别。第二组用 oga-000270，多条通道各自写入混响与合唱深度，存档要连控制器一起去；逐通道核对控制器编号，看有没有被重新映射。第三组用 oga-000327，弯音事件密集，音高作为调制目标被反复推动，重开工程容易失真；把弯音范围与调制目标一起记，再换机重听。第四组用 oga-000163，锯齿主音与铺底共用音色家族，适合练习按层记录参数。四首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 同一预设听起来不一样 | 插件版本变了 | 核对版本与固件，再播固定 MIDI |
| 波表音色对不上 | 波表换了版本 | 核对文件名与校验值 |
| 采样找不到 | 路径断了或没收集 | 收集素材并重指路径 |
| 自动化没跟过来 | 只存了预设，没存工程快照 | 改用工程快照，检查控制器编号 |
| 改过编号后表情丢了 | 控制器被重新映射 | 逐条核对路由与深度 |
| 换采样率后音色变了 | 振荡器抗混叠与采样率相关 | 固定采样率后再对照一次 |
| 三个月后分不清哪个是最终版 | 用了 final、new、good 这类词 | 改成音色名加版本加日期 |
| 听感改了却说不清改了什么 | 每次保存没写说明 | 补一行改动说明再归档 |

## 复现失败先查什么

先确认插件与固件版本，再确认波表与采样的文件名和校验值，然后查全局设置：复音数、滑音、基准音高、效果发送。工程里的自动化最容易漏，尤其是控制器编号被重新映射过。跨机器时还要看采样率，部分振荡器的抗混叠与采样率相关，换到另一个采样率音色会变。

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C4","E4","G4","B4"],"label":"调回来之后，用同一句验收","label_en":"The same phrase after a recall","hint":"存档前后各播一次这个和弦；先听音头，再听两秒后的亮度，任何一处不同都说明参数没存全。","hint_en":"Play this chord before and after the recall; check the attack first, then the brightness two seconds in. Any difference means something was not saved."}
```

## 练习与验收标准

练习一：为 oga-000163 的锯齿主音写一份五样清单。验收标准是缺任意一样都能说出音色会怎么变，而不是只列出名字。

练习二：给 oga-000270 的多通道混响与合唱深度做一份调制矩阵表。验收标准是表里有源、目标、深度、曲线四项，少一项就算没做完。

练习三：用 oga-000327 的密集弯音做一次复现，改一次控制器编号后再对固定 MIDI。验收标准是能指出丢掉的是哪一段表情。

练习四：为 oga-000329 写一条文件名与一行改动说明，换机重开后交替播放固定 MIDI。验收标准是音头与两秒后的亮度都与存档前一致；若不一致，按上表逐行排查后再交。

## 相关条目

进一步对照：[[glossary:synthesizer]]、[[instrument:prophet-5]]、[[instrument:software-synth]]、[[glossary:midi-protocol]]。
:::

::: en
Open a project three months later and the same patch sounds wrong: the plugin has been updated, the wavetable is a different revision, the sample path is broken. Documentation is not about writing things down; it is about recalling the sound on another machine.

```image
{"src":"assets/images/prod-synth-patch-documentation-en.svg","alt":"音色存档的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Documenting a Patch: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Five things travel with a patch

| Item | What to record | Why it matters | How to keep it |
|---|---|---|---|
| Parameters | Oscillators, filter, envelopes, effects | They are the skeleton of the sound | Preset file plus a parameter sheet |
| Modulation | Source, target, depth, curve | It sets movement and feel | Matrix screenshot or table |
| Dependencies | Wavetables, samples, third-party presets | One missing file changes everything | Names with version and checksum |
| Environment | Plugin build, firmware, DAW | Updates alter algorithms | Note it in the preset description |
| Audio | Fixed MIDI and a render | The ear is the final check | Same folder as the preset |

## Prerequisites and learning goals

You only need to open a preset window and find the pages for oscillators, filter, envelopes and the modulation matrix. You need not understand synthesis theory or write scripts. By the end you should be able to do four things: list the five things that travel with a patch and say what breaks without each; decide whether a project needs a preset, a project snapshot or a written note; write a compliant file name from patch, version and date; and find the automation most likely to be lost when controller numbers have been remapped. The version numbers and saving steps below are starting points and examples, not fixed settings; retry them with another plugin or team convention. Accept one premise too: the point is not writing things down but recalling the sound on another machine, so ear checks matter as much as the parameter sheet.

## Three levels of detail

The smallest unit is the preset file, which only guarantees parameter values. The middle level is a project snapshot, carrying MIDI, automation and the effect chain. The largest is a written note covering intent, replaceable parts and known issues. For sessions and collaboration, aim for the middle level at least, because automation often lives in the project rather than the preset.

## Executable steps

1. Name the patch and start at version one point zero, putting the design intent on the first line of the description.
2. Export the preset file, then copy a separate parameter sheet covering oscillators, filter, envelopes and effects.
3. Write the modulation matrix row by row: source, target, depth and curve, keeping a screenshot and a table of each.
4. Collect wavetables, samples and third-party presets, with version and checksum in each name; fill any gap.
5. Record the plugin build, firmware and DAW version in the description rather than only remembering them.
6. Prepare a fixed MIDI phrase and one render, and put them in the same folder as the preset for ear checks.
7. Save a project snapshot, confirm automation and the effect chain travelled with it, and check remapped controller numbers in particular.
8. Reopen on another machine or at another sample rate, play the fixed MIDI to compare the attack and the brightness two seconds in, and add a line saying what changed.

## Naming and versions

Name files with patch, version and date, starting at one point zero: a change in character raises the major number, a parameter nudge raises the minor. Add one line with each save saying what changed and why. Avoid final, new or good; three months on, nobody can tell them apart.

## A concrete case

Use oga-000329 for the first comparison: a synth brass patch carries hundreds of modulation-wheel events, and without the routing and depths it cannot be recalled. Copy the matrix into a table, change the depth of one row, and compare the feel against the fixed MIDI. Next, oga-000270, where several channels each carry their own reverb and chorus depths; the archive must include the controllers, so check channel by channel for remapped numbers. Third, oga-000327, with dense pitch-bend events driving pitch as a modulation target and a project that can drift on reopen; record the bend range and target together, then listen again on another machine. Fourth, oga-000163, a saw lead and pad sharing a patch family, useful for practising parameter notes layer by layer. All four are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| The same patch sounds different | The plugin build changed | Check version and firmware, then play the fixed MIDI |
| The wavetable does not match | A different revision was loaded | Check the file name and checksum |
| A sample cannot be found | The path broke or material was not collected | Collect material and repoint the path |
| Automation did not travel | Only the preset was saved, not a project snapshot | Use a snapshot and check controller numbers |
| Expression is lost after remapping | Controllers were reassigned | Check routing and depth row by row |
| The timbre changes at another sample rate | Anti-aliasing depends on the rate | Fix the sample rate and compare again |
| Nobody can tell which version is final | Names like final, new or good were used | Rename with patch, version and date |
| A change cannot be explained | No note was written on save | Add a line describing the change before archiving |

## When a recall fails

Check plugin and firmware builds first, then the names and checksums of wavetables and samples, then global settings: polyphony, glide, tuning, effect sends. Automation is the usual omission, especially when controller numbers were remapped. Across machines, check the sample rate too: some oscillators change their anti-aliasing with the rate, and the timbre follows.

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C4","E4","G4","B4"],"label":"The same phrase after a recall","label_en":"The same phrase after a recall","hint":"Play this chord before and after the recall; check the attack first, then the brightness two seconds in. Any difference means something was not saved.","hint_en":"Play this chord before and after the recall; check the attack first, then the brightness two seconds in. Any difference means something was not saved."}
```

## Exercises and acceptance criteria

Exercise one: write a five-item checklist for the saw lead of oga-000163. The acceptance criterion is saying how the sound would change if any one item were missing, not just listing names.

Exercise two: make a modulation matrix table for the reverb and chorus depths of oga-000270. The acceptance criterion is having all four fields, source, target, depth and curve; one missing means the exercise is incomplete.

Exercise three: recall the dense bends of oga-000327, remap one controller number, and compare against the fixed MIDI. The acceptance criterion is naming which passage of expression was lost.

Exercise four: write a file name and one change note for oga-000329, reopen on another machine and alternate the fixed MIDI. The acceptance criterion is that the attack and the brightness two seconds in match the archive; if not, work down the table above before handing it in.

## Related entries

See also: [[glossary:synthesizer]], [[instrument:prophet-5]], [[instrument:software-synth]], [[glossary:midi-protocol]].
:::

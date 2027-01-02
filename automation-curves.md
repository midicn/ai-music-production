---
id: automation-curves
site: prod
cat: A1
title: 参数自动化
title_en: Parameter Automation
summary: 让音量、声像与插件参数随时间变化，而不是靠手一直推。
summary_en: Recording fader and plug-in moves as curves, so a mix can breathe without a hand on the control at every moment.
level: standard
tags: [DAW, 自动化, 工作流]
tags_en: [DAW, automation, workflow]
alias: [自动化, 参数自动化, 包络线, automation]
links:
  - "[[glossary:automation]]"
  - "[[glossary:daw]]"
  - "[[glossary:compressor]]"
instances:
  - pdmx-000031 | 拉威尔《波莱罗》的钢琴改编，长段渐强适合画音量曲线
  - mutopia-001630 | 圆舞曲的乐句起伏明显，适合练呼吸式的推子动作
  - pdmx-000269 | 管弦组曲的强弱层次多，可对照自动化与压缩的分工
sources:
  - 自动化曲线、写入与读取模式的用法——依据来自 DAW 文档。
  - 音量、发送与插件参数在信号链中的位置，对照音频工程教材整理。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
自动化是把推子、旋钮与开关的动作录下来，让参数随时间自己走。它解决的是静态设置管不了整首曲子的起伏。

## 难在哪

一首歌从主歌到副歌，音量、声像与混响都要变。靠手推只能应付一次，而且难以复现。自动化让这些动作成为工程的一部分，可以反复播放与修改。

## 它怎么工作

每个可自动化参数都有一条曲线，横轴是时间，纵轴是参数值。节点之间可以线性、曲线或阶梯连接。写入模式记录你的动作，读取模式回放，锁定模式防止误改。音量自动化通常在推子之后，插件自动化发生在链路内部。

## 参数与取舍

先画大局，再修细节。节点少而平滑，避免听得出阶梯。确认曲线是跟着片段还是跟着绝对时间。写完切回读取，再听一遍有没有突然的跳变。

## 耳朵要抓的点

听《波莱罗》的渐强，听《蓝色多瑙河》的乐句呼吸。短句演示本身没有自动化，但可以把它当素材，想象推子从弱到强推过去。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C4","E4","G4","A4"],"label":"可供画曲线的素材","label_en":"Material for a volume curve","hint":"听长音的余量，想象它在八小节里渐强","hint_en":"Hear the headroom, then imagine it rising over eight bars"}
```

## 容易弄错的

自动化不等于压缩，压缩跟着信号走，自动化跟着你的决定走。曲线也不是越密越好，密到失去整体形状就难改。

```image
{"src":"assets/images/prod-automation-curves.svg","alt":"参数自动化的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Parameter Automation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

第一步，先混出静态平衡，把推子、发送与插件参数定在一个能听的位置，不要在混乱的基础上画曲线。第二步，决定曲线绑定对象：跟着片段还是跟着绝对时间，复制片段时会不会带走曲线。第三步，画大局，只在段落边界放少量节点，音量、声像与混响各画一条。第四步，切回读取模式整曲听一遍，找突然的跳变与听得出的阶梯，把节点减少或拉平。第五步，锁定已完成的曲线，防止后续误改。节点数量是起点示例。

## 常见故障定位

第一种失败是曲线节点太密，整体形状丢失，改一处要动十几格，排查时把节点数减半再听。第二种是写入模式忘了切回读取，播放时继续覆盖曲线，回放结果与预期不同，先检查模式。第三种是曲线跟着片段，复制后参数被带走，导致副歌与主歌一样，改成绑定绝对时间。第四种是把自动化当成压缩，跟着信号起伏而不是跟着决定走，重新按段落画节点。

| 症状 | 先查什么 | 处理动作 |
|---|---|---|
| 曲线难改、形状丢失 | 节点是否过密 | 节点减半，拉成平滑曲线 |
| 回放与预期不同 | 是否停留在写入模式 | 切回读取再听 |
| 复制片段后参数被带走 | 曲线绑定片段还是时间 | 改为绑定绝对时间 |
| 起伏像压缩而非决定 | 节点是否跟着信号走 | 按段落边界重画 |
| 听到阶梯状跳变 | 节点间连接方式 | 改线性或曲线连接 |

### 相关条目

进一步对照：[[glossary:automation]]、[[glossary:daw]]、[[glossary:compressor]]。
:::

::: en
Automation records the moves of faders, knobs and switches so parameters change over time. It handles the ups and downs that a static setting cannot.

```image
{"src":"assets/images/prod-automation-curves-en.svg","alt":"参数自动化的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Parameter Automation: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it gets hard

From verse to chorus, level, pan and reverb all need to change. A hand on the fader works once and is hard to repeat. Automation makes those moves part of the project, playable and editable again and again.

## How it works

Every automatable parameter has a curve, with time across and value up. Nodes join linearly, in curves or in steps. Write mode records your moves, read mode plays them back, and lock mode prevents accidental changes. Volume automation usually sits after the fader; plug-in automation happens inside the chain.

## Settings and trade-offs

Draw the large shape first, then detail. Use few, smooth nodes and avoid audible steps. Decide whether the curve follows the clip or absolute time. Return to read mode and listen for sudden jumps.

## What the ear catches

Hear the build in Bolero and the phrase breathing in the Blue Danube. The short demo has no automation of its own, but you can treat it as material and imagine the fader rising.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C4", "E4", "G4", "A4"], "label": "Material for a volume curve", "label_en": "Material for a volume curve", "hint": "听长音的余量，想象它在八小节里渐强", "hint_en": "Hear the headroom, then imagine it rising over eight bars"}
```

## Actionable steps

First, establish a static mix with faders, sends and plug-in parameters at listenable positions; do not draw curves over a chaotic balance. Second, decide what the curve is bound to: the clip or absolute time, and whether copying a clip carries the curve with it. Third, draw the large shape with few nodes at section boundaries, one curve each for level, pan and reverb. Fourth, return to read mode and listen through, hunting for sudden jumps and audible steps; reduce or smooth the nodes. Fifth, lock completed curves to prevent accidental changes. Node counts here are starting examples.

## Failure cases and how to troubleshoot

The first failure is too many nodes, so the overall shape is lost and one edit means a dozen moves; halve the node count and listen again. The second is forgetting to leave write mode, so playback keeps overwriting the curve; check the mode first. The third is a curve bound to the clip, so copying it carries parameters and the chorus ends up like the verse; bind to absolute time instead. The fourth is treating automation as compression, following the signal rather than a decision; redraw nodes at section boundaries.

| Symptom | Check first | Action |
|---|---|---|
| Curve is hard to edit, shape lost | Whether nodes are too dense | Halve the nodes and smooth the curve |
| Playback differs from expectation | Whether write mode is still active | Return to read mode and listen |
| Copying a clip carries parameters | Whether the curve is bound to clip or time | Bind to absolute time |
| Movement sounds like compression | Whether nodes follow the signal | Redraw nodes at section boundaries |
| Audible steps in the curve | How nodes are joined | Use linear or curved interpolation |

## Related entries

See also: [[glossary:automation]], [[glossary:daw]], [[glossary:compressor]].
:::

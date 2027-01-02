---
id: limiter
site: prod
cat: A7
title: 限制器
title_en: The Limiter
summary: 用前视、释放与真峰值设置控制峰值，并检查瞬态和失真的代价。
summary_en: Use lookahead, release and true-peak settings to control peaks while checking transient and distortion costs.
level: standard
tags: [效果器, 动态, 限制器, 响度]
tags_en: [effects, dynamics, limiter, loudness]
alias: [限制器, 限幅器, 峰值限制, ceiling, limiter]
links:
  - "[[glossary:true-peak-limiter]]"
  - "[[glossary:clipping]]"
  - "[[instrument:drum-kit]]"
instances:
  - groove-000007 | 可渲染鼓循环，提高限制量后等响度比较军鼓音头 | Render the loop, increase limiting and compare snare attacks at matched loudness
  - groove-000000 | 鼓循环可用于检查释放与节奏的关系，抽吸取决于实际检测与恢复行为 | A drum loop tests release against rhythm; pumping depends on actual detection and recovery
  - oga-000004 | 铜管齐奏可作峰值素材，逐步增加限制量并检查失真及真峰值 | Brass tutti supplies peak material; increase limiting gradually while checking distortion and true peak
sources:
  - Giannoulis, Massberg and Reiss, Digital Dynamic Range Compressor Design, JAES 2012.
  - ITU-R BS.1770-4, Algorithms to Measure Audio Programme Loudness and True-peak Level.
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
限制器常被放在交付链末端，因此一个设置的代价会被整首作品放大。这一节把它拆成检测、包络与输出三件事，给出从默认值起步的做法，并说明怎样用等响度对照判断代价是否可接受。

## 是什么：难在哪

限制器是一种重点控制峰值上限的动态处理器，常用于交付链末端，也可用于其他控峰任务。它与压缩器有共同机制，区别不能简单归为一个只管峰值、另一个只管平均电平。难就难在它同时做两件事：把偶发过冲按住，又不让整段音乐失去起伏。这两件事在同一组旋钮上争夺空间，前视与释放就是争夺的焦点。把它理解成一把有成本的保险，比理解成一键变响的按钮更准确。

## 为什么：一层层看原理

限制器可通过峰值检测、增益包络和可选的前视来控峰，具体比率、启动与释放实现各异。前视延迟给处理器提前响应的时间，不保证没有失真。真峰值模式估算重建峰值并据此控制输出；过采样倍率、精度、延迟与后续编码仍需按产品说明和实际导出检查。这里的因果要分清：前视解决的是来不及反应，不是反应得温柔；真峰值解决的是样点之间可能出现的重建峰，不是采样峰值一定错了。不同产品对同样的参数名有不同实现，所以厂家默认值只能当起点，不能当结论。

## 做法：旋钮与耳朵怎么做

先按项目要求设输出上限，再逐渐增加输入增益，听最强音头、低频恢复与安静部分是否受损。释放和前瞻可从厂家默认值开始，但要以具体节奏与算法验证。开启真峰值模式后仍应测量最终输出；有损交付还需检查编码后的峰值。增加输入增益时一次只走一小步，每步都做一次等响度旁通对照，否则耳朵会先适应响度再判断。安静部分是最容易被忽略的检查点，因为限制器在弱奏处几乎不动作，但整体密度的变化会在那里暴露。

```image
{"src":"assets/images/prod-limiter.svg","alt":"限制器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Limiter: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 确认交付规范中的输出上限与真峰值要求，先设好输出，再动输入。
2. 把释放与前视置于厂家默认值，作为起点示例，不急着调。
3. 逐小步增加输入增益，每步旁通对照一次，并匹配响度后判断音头变化。
4. 在鼓循环上检查释放是否与节奏同步，听是否有抽吸或低频提前恢复。
5. 开启真峰值模式后导出一版，重新测导出文件的峰值，必要时再检查有损编码后的结果。
6. 把这一版的设置、测量值与素材名写进交付说明，换素材后重新从头验证。

## 怎么听出来：耳朵要抓的点

用同一音频做旁通与限制对照，匹配响度后判断是保留了所需峰值关系，还是出现抽吸、失真或持续部分被抬高。不要用固定“推进3 dB必然变扁”的结果替代实际听音。3 dB 只是一个常见的起点示例，场景换成稀疏的钢琴或密集的铜管，结果会不同。听的顺序建议固定为：先听最强音头，再听低频恢复，最后听安静段落。这样能把瞬态代价、节奏代价与密度代价分开，而不是笼统地说一声变扁。

```audiolab
{"type":"instrument","drum":"38","synth":"perc","phrase":["36","38","42","38","36","42","38","46"],"label":"限制器测试的鼓点","label_en":"Drum hits for limiter tests","hint":"在 DAW 逐步增加限制量，匹配输出响度，比较音头、尾音与失真；另测导出文件的真峰值。","hint_en":"Increase limiting gradually in a DAW and match output loudness to compare attack, decay and distortion. Measure true peak on the exported file separately."}
```

## 常见故障定位

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 第一耳更响，第二耳更累 | 持续部分被抬高 | 等响度旁通对照，只留少量限制量 | 音头与弱奏的关系仍可辨 |
| 底鼓之后整体下沉再抬起 | 释放与节奏不合 | 从默认值附近调整释放，重听鼓循环 | 抽吸不再随节拍出现 |
| 导出文件仍报真峰值超标 | 只看了采样峰值或编码后未复测 | 开启真峰值模式后重新导出并测最终文件 | 最终文件满足交付规范 |
| 铜管听起来变硬 | 输入增益超过素材承受范围 | 退回一小步并比较失真 | 谐波保持自然，无金属边缘 |
| 安静段落变得拥挤 | 限制量掩盖了弱奏空间 | 单独旁通听弱奏，必要时减少整体处理 | 弱奏仍能呼吸 |

## 哪里容易错：容易弄错的

以为限制器能把响度无限推高；以为 ceiling 设在 0 dBFS 就不会削波；以为限制器只影响峰值、不影响密度。三条误解其实都来自同一个动作：把限制器当成最后一步的补救，而不是从素材阶段就开始管理的约束。输出上限是目标不是保证，编码与重建会在它之后继续改变峰值；密度也不是免费的，持续部分被抬高就是代价。把限制量写成一段可回溯的记录，下一次换素材时才知道该从哪里起步。

### 相关条目

进一步对照：[[glossary:true-peak-limiter]]、[[glossary:clipping]]、[[instrument:drum-kit]]。
:::

::: en
A limiter usually sits at the end of the delivery chain, so one setting's cost is magnified across a whole song. This section separates detection, envelope and output, starts from documented defaults, and shows how to judge the cost with loudness-matched comparisons.

## What it is: where it gets hard

A limiter emphasises peak-ceiling control and is often placed near delivery output, though it has other uses. It shares mechanisms with compressors; the distinction is not simply peaks versus average level. The difficulty is that it does two jobs at once: hold down occasional overshoots and leave the music's contours intact. Those jobs compete for the same controls, and lookahead and release are where the competition shows. Think of it as insurance with a cost rather than a button that makes things louder.

## Why: inside the mechanism

Limiters can control peaks through detection, a gain envelope and optional lookahead; ratios and attack/release designs vary. Lookahead delays the signal to allow advance response but does not guarantee distortion-free results. True-peak mode estimates reconstructed peaks and controls output accordingly; check oversampling, accuracy, latency and later encoding against documentation and exports. Keep the causes separate: lookahead solves not reacting in time, not reacting gently; true peak solves peaks that may appear between samples, not a claim that sample peak is always wrong. The same parameter name means different things in different products, so documented defaults are a starting point, not a conclusion.

## Method and settings: how to do it

Set the output limit for the project, then raise input gradually while checking loud attacks, bass recovery and quiet detail. Start release and look-ahead from documented defaults and test against the rhythm and algorithm. Measure output even with true-peak mode enabled, and check encoded peaks for lossy delivery. Increase input in small steps and do a loudness-matched bypass comparison after each, or the ear adapts to loudness before judging. Quiet passages are the most neglected check: the limiter barely acts there, but changes in overall density show up there.

## Actionable steps

1. Confirm the output ceiling and true-peak requirement in the delivery spec, setting output before touching input.
2. Put release and lookahead at documented defaults as a starting example, and resist changing them immediately.
3. Raise input in small steps, bypassing and matching loudness at each step to judge the attack.
4. On a drum loop, check whether release agrees with the rhythm and listen for pumping or early bass recovery.
5. With true-peak mode enabled, export a version, measure the exported file's peak, and then check lossy-encoded results if needed.
6. Record settings, measurements and material name in the delivery notes, and re-verify from the start when the material changes.

## How to hear it: what the ear should catch

Compare bypass and limiting on the same audio at matched loudness, judging peak relationships, pumping, distortion and raised sustain. A fixed claim that 3 dB of drive must flatten the sound is not a substitute for listening. Three dB is only a common starting example; switch to sparse piano or dense brass and the result changes. Keep the listening order fixed: loudest attack first, bass recovery second, quiet passage last. That separates transient cost, rhythmic cost and density cost instead of calling everything flat.

```audiolab
{"type":"instrument","drum":"38","synth":"perc","phrase":["36","38","42","38","36","42","38","46"],"label":"Drum hits for limiter tests","label_en":"Drum hits for limiter tests","hint":"Increase limiting gradually in a DAW and match output loudness to compare attack, decay and distortion. Measure true peak on the exported file separately.","hint_en":"Increase limiting gradually in a DAW and match output loudness to compare attack, decay and distortion. Measure true peak on the exported file separately."}
```

## Troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Bigger on first listen, tiring on the second | Sustain has been raised | Bypass at matched loudness and reduce limiting | Attack and quiet passages still read |
| Level dips and lifts after the kick | Release fights the rhythm | Adjust release near its default and re-listen to the loop | Pumping no longer follows the beat |
| Exported file still exceeds true peak | Only sample peak was checked, or encoding was not re-measured | Enable true-peak mode, re-export and measure the final file | Final file meets the delivery spec |
| Brass sounds hardened | Input gain exceeds what the material can take | Step back and compare distortion | Harmonics stay natural, without a metallic edge |
| Quiet passage feels crowded | Limiting erased the space for weak material | Bypass and listen to the quiet part alone, then reduce processing | The quiet part can still breathe |

## Related entries

See also: [[glossary:true-peak-limiter]], [[glossary:clipping]], [[instrument:drum-kit]].
:::

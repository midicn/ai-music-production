---
id: loudness-metering
site: prod
cat: B5
title: 响度表
title_en: Loudness Metering
summary: 采样峰值、真峰值与 LUFS 分别描述什么，怎样一起检查导出音频。
summary_en: What sample peak, true peak and LUFS describe, and how to use them together when checking an export.
level: standard
tags: [响度, 峰值, LUFS, 真峰值]
tags_en: [loudness, peak, LUFS, true peak]
alias: [响度表, 电平表, LUFS 表, loudness meter, true peak]
links:
  - "[[glossary:lufs]]"
  - "[[glossary:headroom]]"
  - "[[glossary:meter]]"
instances:
  - groove-000003 | 鼓循环渲染后可同时观察采样峰值、真峰值与短时响度的变化 | Render the drum loop and observe sample peak, true peak and short-term loudness together
  - atepp-001114 | 钢琴演奏数据可作动态素材；用固定音色渲染后测量，不含原现场掌声 | Piano performance data supplies dynamic material; measure a fixed-timbre render without claiming original audience applause
  - cyberhymnal-000001 | 持续管风琴音可用于比较持续响度与峰值，但过载风险需在实际音频链测量 | Sustained organ can compare continuous loudness with peak level; measure overload in the actual audio path
sources:
  - "https://support.spotify.com/us/artists/article/loudness-normalization/"
  - ITU-R BS.1770 响度测量方法的用途，参考公开标准说明。
  - 真峰值与采样峰值之差；数字音频惯例是主要依据。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
响度表与峰值表经常被当成同一个东西来读，其实它们回答的是不同问题。这一节把三类读数分开，给出完整播放与记录的流程，并说明为什么匹配响度是比较两版之前必须先做的一步。

## 读者前提与学习目标

开始前你需要一段可完整播放的节目、一个能同时显示采样峰值与响度的工具，以及一个导出后复测峰值的习惯。你不必先读完整份标准文本，但要理解加权、时间窗口与门限这三个词大意。读完这一节，你应能回答四件事：这些读数分别是什么、为什么它们不能互相替代、怎么在一段节目上把它们一起读、以及哪些做法会让读数看起来漂亮而音乐变差。学习目标是一句可执行的记录：这一段节目在规定测量范围内，整体响度、采样峰值与真峰值各是多少，条件是什么。

## 是什么：容易停住的地方

峰值表描述幅度上限，响度表按规定的加权、时间窗口和门限计算节目电平。它们是不同的测量工具，不能用一个数完全代表主观音量或制作质量。交付要求可能同时包含响度与真峰值限制。停在第一步的人往往只盯着一个数：要么盯峰值，以为不爆就行；要么盯响度，以为命中目标就合格。实际上这两类限制是并列关系，任何一项单独满足都不代表交付成立。

## 为什么：原因

采样峰值以dBFS记录样点幅度；真峰值以dBTP估算重建后样点之间可能出现的峰值。短时响度常用三秒窗口，整体响度对测量范围积分并应用相应门限。平台降低整曲回放增益通常不会再次压缩其内部动态；某些播放模式可能另加限制，须与单纯增益归一化区分。三秒窗口是常见起点示例，用于观察段落内的变化；整体响度则看完整节目，门限让静音与极低电平段落不参与积分。把这两种时间尺度分开，才能解释为什么一段很响的鼓点可以对应并不夸张的整体响度。

## 做法：怎么绕过去怎么做

按交付规范设置测量范围，完整播放节目并记录整体响度、峰值和必要的动态指标。比较两版时先匹配响度，再听音色和段落关系；不要为了命中单一LUFS数值自动削平所有瞬态。输出余量按实际平台、格式与编码要求确定。这里的 LUFS 是一个读数，不是制作目标本身；把余量写在交付说明里，比记住某个平台此刻的数值更可靠，因为平台要求会变。完整播放是关键：只测高潮那三十秒，得到的整体响度没有意义。

```image
{"src":"assets/images/prod-loudness-metering.svg","alt":"响度表的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Loudness Metering: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 确认交付规范中的测量范围、响度目标与真峰值上限，把它们写成一行记录。
2. 从头到尾完整播放节目，记录整体响度、采样峰值、真峰值与需要的动态指标。
3. 把同一节目渲染为另一版，只降低增益，再测一次，确认动态关系是否保持。
4. 再做一版改变压缩的版本，在匹配响度后比较段落关系。
5. 在导出文件上复测峰值，有损交付还要检查编码后的峰值，而不只看工程内部。
6. 把测量条件、平台与格式写进交付记录，换平台后重新按第一步核对。

## 具体案例

第一个案例是 groove-000003 的鼓循环。渲染以后同时观察采样峰值、真峰值与短时响度的变化：三秒窗口会让连续的鼓点形成一个相对稳定的区间，而峰值会随每个音头跳动。两种读数节奏不同，正是它们的用途不同。第二个案例是 atepp-001114 的钢琴演奏数据。它提供动态素材；用固定音色渲染后再测，不把演奏数据当成已录音频，也不声称包含原现场掌声。把弱奏与强奏放在一起测，能看出整体响度对门限的依赖。第三个案例是 cyberhymnal-000001 的持续管风琴音。它适合比较持续响度与峰值：长音让响度读数稳定，但过载风险仍要在实际音频链上测，不能仅凭持续响度判断。三个案例分别覆盖节奏、动态与长音，合起来说明为什么只读一个数不够。

## 怎么听出来：听这几处

把同一鼓循环或钢琴段落渲染为音频，同时看峰值与响度；再做一版只降低增益、一版改变压缩，比较它们怎样影响段落关系。持续管风琴音可帮助观察长音电平，但不能仅凭持续响度判断是否过载，仍需检查实际峰值与输出链。听的时候先匹配响度，再切版本，否则更响的一版会被自动听成更好。注意区分两类变化：只降增益时，段落关系应当保持；改变压缩时，段落关系会变。若两者听起来一样，说明你的监听或素材还不足以分辨这项差别，应记录下来而不是硬下结论。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e e e e e e e e","bpm":80,"label":"响度测量的稳定节奏","label_en":"A steady rhythm for metering","hint":"把节奏录入 DAW，用峰值表与响度表同时观察；改变重音后重测，比较峰值与短时响度的响应。","hint_en":"Record the rhythm in a DAW and watch peak and loudness meters together. Change accents and remeasure their different responses."}
```

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 命中目标响度后瞬态变钝 | 为追单一数值削平了峰值 | 回到母版重做，只处理个别过冲 | 段落关系与音头保持自然 |
| 工程内不过载，导出后真峰值超标 | 未测最终文件与编码后结果 | 在导出文件上复测真峰值 | 交付文件满足规范 |
| 两版对比总是更响的更好 | 未匹配响度 | 先对齐响度再切换 | 差异只来自音色与段落关系 |
| 整体响度读数忽高忽低 | 测量范围不完整或门限设置不合节目 | 从头完整播放并核对测量范围 | 同一节目重复测得一致结果 |
| 长音听起来没问题却报告过载 | 只看持续响度未看实际峰值 | 检查输出链与实际峰值 | 峰值与响度两项都通过 |

## 哪里容易错：常见误解

把响度数字当成质量分数；把采样峰值当成真峰值；把播放平台的增益降低理解成重新压缩。这三条都指向同一个错误：把测量工具当成制作工具。响度表告诉你发生了什么，不告诉你应该怎样做；采样峰值只量样点，样点之间的重建峰要靠真峰值估算；平台降低回放增益通常不改变内部动态，另加限制的模式属于另一种操作。把读数与判断分开写，读数才不会被误用。

## 练习与验收标准

练习一：取一段节目完整播放，记录整体响度、采样峰值与真峰值，并注明测量范围与平台要求。练习二：做一版只降增益、一版改变压缩，匹配响度后描述段落关系的不同。练习三：在导出文件上复测真峰值，说明它与工程内部读数为何可能不同。验收标准是：能分清三类读数各自描述什么；能说明三秒窗口与整体积分的区别；能给出一套完整播放与记录的流程；看到命中某个 LUFS 就一定合格的说法时，能指出测量范围与动态代价这两个前提。四项都做到，这一节就算读完。

## 相关条目

进一步对照：[[glossary:lufs]]、[[glossary:headroom]]、[[glossary:meter]]。
:::

::: en
Loudness meters and peak meters are often read as if they were the same instrument, but they answer different questions. This section separates the three readings, gives a workflow for full playback and logging, and explains why matching loudness must come before comparing two versions.

## Reader prerequisites and learning goals

You need a complete programme, a tool that shows sample peak and loudness together, and the habit of measuring again after export. You do not need the whole standard text, but you should know roughly what weighting, time window and gating mean. By the end you should answer four questions: what each reading is, why they cannot replace one another, how to read them together over one programme, and which practices make numbers look good while the music suffers. The goal is one usable record: for this programme and this measurement scope, the integrated loudness, sample peak and true peak, with the conditions noted.

## What it is: where people stall

Peak meters describe amplitude limits; loudness meters use specified weighting, windows and gating to measure programme level. Neither number completely describes perceived volume or production quality. Delivery requirements may specify both loudness and true-peak limits. People stall by staring at one number: either the peak, assuming not clipping is enough, or the loudness, assuming hitting the target is enough. In fact the two limits run in parallel, and satisfying either alone does not make a delivery valid.

## Why: the reason

Sample peak in dBFS measures sample amplitude; true peak in dBTP estimates reconstructed inter-sample peaks. Short-term loudness commonly uses a three-second window, while integrated loudness measures the selected programme with applicable gating. Turning down playback gain normally does not compress internal dynamics again; any mode that adds limiting is a separate operation. Three seconds is a common starting window for watching change within a section; integrated loudness covers the whole programme, and gating keeps silence and very low level passages out of the integral. Separating the two time scales explains why a very loud drum passage can coexist with a modest integrated loudness.

## Method and settings: how to do it

Measure the complete programme using the required scope, logging integrated loudness, peaks and any required dynamic metrics. Loudness-match versions before judging timbre and sectional relationships rather than flattening every transient to hit one LUFS number. Choose headroom for the actual platform, format and codec. LUFS is a reading, not a production goal in itself; writing the headroom into delivery notes is more reliable than memorising a platform's current number, because requirements change. Full playback matters: measuring only thirty seconds of a chorus makes the integrated figure meaningless.

## Actionable steps

1. Confirm the measurement scope, loudness target and true-peak limit in the delivery spec and write them as one line.
2. Play the programme from start to finish, logging integrated loudness, sample peak, true peak and any required dynamic metrics.
3. Render a second version with gain reduction only, measure again and check that sectional relationships survive.
4. Make a third version with changed compression and compare sectional relationships at matched loudness.
5. Re-measure peaks on the exported file, and check encoded peaks for lossy delivery rather than only the session.
6. Write conditions, platform and format into the delivery log, and re-check from step one when the platform changes.

## A concrete case

The first case is the drum loop in groove-000003. After rendering, observe sample peak, true peak and short-term loudness together: the three-second window gives a fairly stable band across repeated hits while peaks jump with each attack. The two readings move at different rates because they measure different things. The second is the piano performance data in atepp-001114. It supplies dynamic material; measure a fixed-timbre render rather than treating the data as recorded audio or claiming original audience applause. Putting weak and strong passages in one measurement shows how integrated loudness depends on gating. The third is the sustained organ in cyberhymnal-000001, useful for comparing continuous loudness with peak level: a long note stabilises the loudness reading, but overload must still be measured in the actual audio path. The three cases cover rhythm, dynamics and sustained tone, showing together why one number is not enough.

```image
{"src":"assets/images/prod-loudness-metering-en.svg","alt":"响度表的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Loudness Metering: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How to hear it: what to listen for

Render one drum loop or piano passage and observe peak and loudness together. Compare a gain-only reduction with a compressed version to examine their effects on musical contrasts. Sustained organ audio helps inspect continuous level, but loudness alone cannot diagnose overload; check actual peaks and the output path. Match loudness before switching versions, or the louder one will automatically sound better. Distinguish two kinds of change: with gain reduction alone, sectional relationships should stay the same; with compression changed, they should change. If both sound the same, your monitors or material cannot yet resolve the difference, so record that rather than forcing a conclusion.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"e e e e e e e e","bpm":80,"label":"A steady rhythm for metering","label_en":"A steady rhythm for metering","hint":"Record the rhythm in a DAW and watch peak and loudness meters together. Change accents and remeasure their different responses.","hint_en":"Record the rhythm in a DAW and watch peak and loudness meters together. Change accents and remeasure their different responses."}
```

## Failure cases and troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Transients dull after hitting the target | Flattened peaks to chase one value | Return to the master and treat only isolated overshoots | Sections and attacks stay natural |
| Session clean but exported true peak high | Final file and encoded result not measured | Re-measure true peak on the exported file | Delivery file meets the spec |
| The louder version always wins | Loudness not matched | Match loudness before switching | Difference comes only from tone and sections |
| Integrated loudness reading swings | Incomplete scope or unsuitable gating | Play the whole programme and check the measurement scope | Repeat measurements agree |
| Long tone sounds fine but reports overload | Only sustained loudness was watched | Check output path and actual peak | Both peak and loudness pass |

## Common misconceptions

Treating the loudness number as a quality score; treating sample peak as true peak; reading a platform's gain reduction as re-compression. All three share one error: using a measurement tool as a production tool. The meter says what happened, not what to do; sample peak measures samples while reconstruction needs true-peak estimation; lowering playback gain normally leaves internal dynamics alone, and a mode that adds limiting is a different operation. Keep readings and judgements in separate columns and the numbers stay useful.

## Practice and acceptance criteria

Practice one: play a programme from start to finish, log integrated loudness, sample peak and true peak, and note the scope and platform requirement. Practice two: make a gain-only version and a compressed version, then describe the difference in sectional relationships at matched loudness. Practice three: re-measure true peak on the export and explain why it may differ from the session reading. Acceptance: you can say what each of the three readings describes; you can explain the difference between a three-second window and an integrated measure; you can describe a full playback and logging workflow; and when someone claims one LUFS value guarantees success, you can name the missing scope and dynamic-cost premises. All four mean this section is done.

## Related entries

See also: [[glossary:lufs]], [[glossary:headroom]], [[glossary:meter]].
:::

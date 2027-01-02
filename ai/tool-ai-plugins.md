---
id: "tool-ai-plugins"
site: "ai"
cat: "J"
title: "AI 插件（分离/修音/母带）"
title_en: "AI Plug-ins for Separation, Tuning and Mastering"
summary: "把分离、修音与母带助手装进宿主，换来速度，也换来格式与授权约束。"
summary_en: "Separation, tuning and mastering assistants inside the host buy speed, at the price of format and licence constraints."
level: standard
tags: ["插件", "分离", "修音", "母带"]
tags_en: ["plug-in", "separation", "tuning", "mastering"]
alias: ["AI 插件", "智能插件"]
order: 2
links: ["[[glossary:plugin]]", "[[glossary:stems]]", "[[glossary:latency]]"]
tool_kind: "plugin"
tool_vendor: "插件厂商"
tool_form: "插件"
tool_platforms: ["macOS", "Windows"]
tool_price: "买断"
tool_jobs: ["混音", "母带", "人声制作"]
tool_verified: "2026-11-28"
instances: []
sources:
  - https://helpcenter.celemony.com/M5/doc/melodyneAssistant5/en/M5tour_QuickStart_assistant?env=live
  - https://downloads.izotope.com/docs/ozone8/master-assistant/index.html
updated: 2027-01-02
example_mode: "references"
example_basis: "插件条目要核对修音与母带助手的实际控制范围，并在宿主里比较旁通与处理结果；普通音频播放不能证明插件格式、授权或处理延迟。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
把分离、修音与母带助手装进宿主，换来速度，也换来格式与授权约束。本页用宿主里的旁通 A/B、格式核对与自绘流程图作证据，不把普通音频播放当成插件有效的证明。

## 问题与适用边界
它能在工程里把混好的立体声拆成人声、鼓、贝斯与其他，让你单独处理其中一层；能把走音的主唱或独奏修到可发布；能压掉底噪、口水声与房间回声；能在总线上挂母带助手快速得到接近成品的版本。这些工作过去要开独立软件、导出再导入，现在留在一条插件链里。

| 环节 | 插件能做 | 仍需人工 |
|---|---|---|
| 分离 | 四轨重建 | 判断串音与伪影 |
| 修音 | 音高与颤音曲线 | 决定改哪些音 |
| 清理 | 底噪与口水声 | 判断保留多少房间感 |
| 母带 | 均衡压缩限幅 | 判断动态与段落取舍 |

## 上手操作
1. 核对格式：VST3、AU、AAX 买对再装。
2. 确认授权：机器或加密狗激活，先解决协作方与离线演出场景。
3. 保留原始轨：处理前复制未处理版本。
4. 旁通 A/B：同电平比较处理前后，不靠更响更好来判断。
5. 实时离线分工：录音链不挂实时分离与修音；离线渲染用于定稿。
6. 渲染检查：打印一份结果，检查相位、单声道与串音。
7. 存档预设：保存插件预设与版本号，便于复现。

## 图示：按任务找工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位
- 插件打不开：格式买错或宿主大版本升级导致旧插件失效。
- 协作方打开工程没声音：授权未解决，设置不会响。
- 录音时有延迟：实时分离与修音不能挂监听链。
- 分离后有金属味与串音：改用独立软件或只取局部。
- 修音过度颤音变平：降低强度、缩小处理范围。
- 母带把瞬态压成一块：减少压缩，保留段落动态。

## 相关条目

进一步对照：[[glossary:plugin]]、[[glossary:stems]]、[[glossary:latency]]。
:::

::: en
Putting separation, tuning and mastering assistants inside the host buys speed, at the price of format and licence constraints. This page relies on bypass A/B in the host, format checks and an original diagram, not on ordinary audio playback as proof that a plug-in works.

## Problem and fit
It can split a mixed stereo file into vocals, drums, bass and other so one layer can be treated alone; bring a sharp lead vocal or solo instrument close to release quality; suppress noise floor, mouth clicks and room ring; and place a mastering assistant on the bus for a near-finished version. The work that used to require a separate application, an export and a re-import now stays in one chain.

| Stage | What the plug-in does | Still human |
|---|---|---|
| Separation | Four-stem reconstruction | Judge bleed and artefacts |
| Tuning | Pitch and vibrato curve | Decide which notes to change |
| Cleanup | Noise floor and mouth clicks | Decide how much room to keep |
| Mastering | EQ, compression, limiting | Judge dynamics and section balance |

## Walkthrough
1. Check format: buy the right one among VST3, AU and AAX.
2. Confirm authorisation: machine or dongle licensing must work for collaborators and offline shows.
3. Keep the original: copy the untreated track before processing.
4. Bypass A/B: compare at matched level rather than by louder-is-better.
5. Split real-time and offline: keep live separation and tuning off the record chain; use offline rendering for the final.
6. Print and inspect: render a copy and check phase, mono and bleed.
7. Archive presets: save plug-in presets and versions for reproducibility.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case
A vocal is tuned with a plug-in; bypass A/B shows the vibrato flattened and sibilance hardened. The intensity is lowered and only obvious pitch errors are corrected, then a render is checked for phase and mono before a release-ready vocal is kept. A mastering assistant provides the preview version, while the album master goes to an engineer for review.

## Troubleshooting
- The plug-in will not open: wrong format, or a host upgrade broke an older build.
- A collaborator opens the session with no sound: authorisation is unresolved, so the settings do not play.
- Latency while recording: live separation and tuning cannot sit on the monitoring chain.
- Metallic residue and bleed after separation: use a standalone tool or take only a section.
- Over-tuning flattens vibrato: reduce intensity and narrow the range.
- The master crushes transients into a slab: reduce compression and keep section dynamics.

### Related entries

See also: [[glossary:plugin]], [[glossary:stems]], [[glossary:latency]].
:::

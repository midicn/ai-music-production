---
id: mix-completion
site: prod
cat: A6
title: 混音完成度判断
title_en: Judging When a Mix Is Done
summary: 完成不是再也改不动，而是在几套系统上都通过同一张检查表。
summary_en: Done does not mean nothing could change; it means the same checklist passes on several systems.
level: standard
tags: [混音, 完成度, 检查, 决策]
tags_en: [mixing, completion, checks, decision]
alias: [混音完成, 完成度, mix completion]
links:
  - "[[glossary:lufs]]"
  - "[[glossary:headroom]]"
  - "[[glossary:bus]]"
  - "[[instrument:drum-kit]]"
instances:
  - openscore-000008 | 叙事歌曲层次分明，适合检查小音量下歌词是否仍清楚（C1）
  - oga-000004 | 短循环反复听不累，说明平衡经得起重复（C1）
  - musicnet-000069 | 慢乐章尾巴长，适合检查结尾与过渡是否干净（C1）
sources:
  - Bobby Owsinski, The Mixing Engineer's Handbook, mix evaluation and revision.
  - David Gibson, The Art of Mixing, translation across playback systems.
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
完成度不是一种感觉，而是一张能在不同系统上重复通过的检查表。这一节把停止规则写清楚，说明为什么隔天回听与多系统复核比继续微调更有效，并给出冻结与整理工程的具体动作。

## 是什么：问题

混音永远能再改一点：人声再亮一点，军鼓再厚一点。没有停止规则，就会在细节里循环，交付前反而改坏。另一种情况是只在工作室里成立，换到手机或车里，主唱消失、低频爆炸。两种问题其实同源：判断只发生在一套环境里，也没有明确的通过条件。把完成定义成“在几套系统上通过同一张表”，就把无限微调换成了有限验证。

## 为什么：目标与判断

用一张固定检查表判断完成度：小音量下歌词可懂，单声道不塌，手机上不刺，车里低频不轰，段落过渡没有断点，尾巴不盖下一个字，峰值留够余量。逐项通过才算完成，而不是“听起来差不多了”。若只剩三个以内的问题，记录并判断是否值得再改。检查表里的每一项都对应一种常见失效：小音量测可懂度，单声道测相位，手机测中高频刺激，车里测低频，过渡与尾巴测编曲和混响，余量测交付安全。三个以内是起点示例，目的是让修改集合可管理；超过三个就说明基础还没打好，应该回到整体而不是逐项修补。

## 做法与参数：怎么做

先导出二十四位版本，休息一天再听。用参考曲校准响度与频段，不照搬音色。在手机、耳机、车里各听一遍，只记录最明显的三个问题。回到工程只修这三处，再导出对比。确认后冻结工程、整理 stems、写清总线处理与采样率。二十四位是起点示例，具体位深按交付规范确定。休息一天的作用不是忘了作品，而是让耳朵从连续工作的疲劳里恢复；参考曲只给整体尺子，不替作品做音色决定。只修三处是一种约束，它逼你分清哪些问题真正影响交付，哪些只是个人偏好。

```image
{"src":"assets/images/prod-mix-completion.svg","alt":"混音完成度判断的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Judging When a Mix Is Done: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 导出一版候选稿，写下当前采样率、位深与总线处理设置。
2. 休息后再听，先在工作室里用检查表逐项打分，不做任何修改。
3. 在手机、耳机与车里各听一遍，只写下最明显的三个问题。
4. 回到工程只修这三处，保留修改前的版本，再导出一版对比。
5. 逐项复核检查表，确认通过后冻结工程，不再做未记录的改动。
6. 整理 stems 与纯伴奏，写清采样率、位深、总线处理与版本日期。

## 怎么听出来：听什么

听前五秒是否抓人，副歌是否比主歌强，结尾是否自然，循环播放是否疲劳。下面四个音先听整体是否稳，再想换系统会先丢掉哪一层。前五秒是起点示例，目的是快速判断作品是否立刻建立情境；副歌与主歌的比较用整段，不用单句；结尾自然与否要看尾音与静音的交接，而不是最后一秒的响度。换系统会先丢掉哪一层，这道题的答案能帮你判断哪一层需要保留更多中心能量。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["G3","D4","B4","G5"],"label":"换系统还剩下什么","label_en":"What survives a system change","hint":"先听四声部的平衡，再想象手机喇叭会留下哪一层","hint_en":"Hear the four-part balance, then picture which layer a phone speaker keeps"}
```

## 常见故障定位

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 交付前越改越差 | 没有停止规则 | 用检查表代替继续微调 | 逐项通过后不再改动 |
| 工作室好，手机上主唱消失 | 中频被伴奏占据 | 在手机上定位可懂度问题并回修三处之一 | 小音量下歌词可懂 |
| 车里低频轰鸣 | 低频能量依赖大系统 | 在车里复核并修低频堆积 | 车里听不轰，单声道不塌 |
| 尾巴盖住下一个字 | 混响或延音过长 | 检查句尾与过渡，缩短尾音 | 尾巴不遮盖后续信息 |
| 客户点头但交付失败 | 把同意当成验证 | 用同一张表在几套系统上复核 | 检查表全部通过 |

## 哪里容易错：常见误解

以为完成就是不能再改；以为更响就是更完整；以为客户点头就等于混音成立。三条误解都把完成当成一种状态，而不是一个可验证的条件。完成只是说这一版通过了约定条件，明天当然还可以有别的想法；响度是交付参数，跟完整度无关；同意是对方向的认可，不是对技术条件的测试。把检查表当成共同的验收语言，客户与工程师讨论的才是同一件事。

## 相关条目

进一步对照：[[glossary:lufs]]、[[glossary:headroom]]、[[glossary:bus]]、[[instrument:drum-kit]]。
:::

::: en
Completion is not a feeling but a checklist that can be passed again on different systems. This section makes the stopping rule explicit, explains why next-day listening and cross-system checks beat endless tweaking, and gives the concrete steps for freezing and organising a session.

```image
{"src":"assets/images/prod-mix-completion-en.svg","alt":"混音完成度判断的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Judging When a Mix Is Done: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What it is: the problem

A mix can always change a little more: a brighter vocal, a thicker snare. Without a stopping rule, the work circles through details and often worsens before delivery. Or it only works in the studio; on a phone the vocal vanishes and the low end explodes. Both problems share a source: judgement happened in one environment with no stated pass condition. Defining done as passing one checklist on several systems replaces endless refinement with finite verification.

## Why: goal and judgement

Use a fixed checklist: the lyric stays intelligible at low volume, the mix holds in mono, it does not sting on a phone, transitions have no breaks, tails do not cover the next word, and peaks keep enough headroom. Done means every item passes, not that it sounds about right. If three or fewer issues remain, write them down and decide whether another pass is worth it. Each item maps to a failure mode: low level tests intelligibility, mono tests phase, phone tests mid-high irritation, car tests low end, transitions and tails test arrangement and reverb, headroom tests delivery safety. Three or fewer is a starting example to keep the fix set manageable; more than that means the foundation needs work rather than item-by-item patching.

## Method and settings: how to do it

Print a twenty-four-bit version and rest for a day. Calibrate level and spectrum against a reference without copying its timbre. Listen on a phone, headphones and in a car, and note only the three most obvious problems. Fix those three and print again for comparison. Then freeze the session, prepare stems, and document bus processing and sample rate. Twenty-four bit is a starting example; the actual depth follows the delivery spec. Resting for a day is not about forgetting the piece but about recovering from continuous listening fatigue. The reference is a ruler for overall level, not a timbre decision. Fixing only three is a constraint that forces you to separate delivery-critical problems from preferences.

## Actionable steps

1. Print a candidate and note the current sample rate, bit depth and bus processing settings.
2. After a rest, listen in the studio and score the checklist item by item without changing anything.
3. Listen on a phone, headphones and in a car, writing down only the three most obvious problems.
4. Fix those three, keep the pre-change version, and print a second version for comparison.
5. Re-check the checklist item by item, then freeze the session with no further undocumented changes.
6. Prepare stems and an instrumental, documenting sample rate, bit depth, bus processing and version date.

## What to listen for

Hear whether the first five seconds grab attention, whether the chorus is stronger than the verse, whether the ending feels natural, and whether repeat plays cause fatigue. The four notes below should first feel stable as a whole; then imagine which layer a different system would lose. Five seconds is a starting example for judging whether the piece establishes a scene immediately; compare chorus and verse over full sections, not single lines; a natural ending depends on the handover from tail to silence, not the loudness of the final second. Asking which layer a system would lose first tells you which layer needs more centre energy.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["G3", "D4", "B4", "G5"], "label": "What survives a system change", "label_en": "What survives a system change", "hint": "先听四声部的平衡，再想象手机喇叭会留下哪一层", "hint_en": "Hear the four-part balance, then picture which layer a phone speaker keeps"}
```

## Troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Mix worsens before delivery | No stopping rule | Use the checklist instead of more tweaking | All items pass and work stops |
| Studio fine but vocal vanishes on a phone | Midrange occupied by accompaniment | Locate intelligibility on the phone and fix one of three items | Lyric intelligible at low volume |
| Low end booms in the car | Low frequencies rely on a large system | Re-check in the car and fix the build-up | No boom in the car, no collapse in mono |
| Tail covers the next word | Reverb or sustain too long | Check line endings and transitions, shorten the tail | Tail no longer masks information |
| Client approved but delivery failed | Approval treated as verification | Run the same checklist on several systems | Every checklist item passes |

## Common misconceptions

That done means nothing can change; that louder means more complete; that a client's approval proves the mix works. All three treat completion as a state rather than a verifiable condition. Done means this version passed agreed conditions; other ideas can still arrive tomorrow; loudness is a delivery parameter unrelated to completeness; approval endorses a direction, not a technical test. Using the checklist as a shared acceptance language makes client and engineer discuss the same thing.

## Related entries

See also: [[glossary:lufs]], [[glossary:headroom]], [[glossary:bus]], [[instrument:drum-kit]].
:::

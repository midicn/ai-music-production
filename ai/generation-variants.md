---
id: "generation-variants"
site: "ai"
cat: "C"
title: "生成变体"
title_en: "Generating Variants"
summary: "保存候选及实际参数，区分可选种子、随机差异与真正的编辑控制。"
summary_en: "Preserve candidates and actual settings, distinguishing optional seeds, variation and editing controls."
level: standard
tags: ["批量生成", "变体", "筛选", "判断"]
tags_en: ["variants", "batch generation", "selection", "judgement"]
alias: ["批量出片", "多版本对比", "variants"]
order: 1
links: ["[[glossary:tempo]]", "[[glossary:timbre]]", "[[glossary:midi-protocol]]"]
instances: []
sources:
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
  - https://help.suno.com/en/articles/6141505
updated: 2027-01-02
example_mode: "references"
example_basis: "本页说明实际制作流程与文件核验方法，工作表示例为虚拟教学项目；须以工具说明和自己的输出文件核对，普通 MIDI 或合成试听不能证明生成服务的效果。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
一次生成八条候选，挑一条交付，另外七条不是垃圾，而是判断的依据。问题在于多数人只留下选中的那条，参数没存、理由没写，下一轮又从头抽卡。本页不提供曲目试听或合成音作证据，因为普通 MIDI 或合成试听不能证明候选记录、种子状态与编辑控制；判断只依据可核查的工作步骤、虚拟教学工作表与自绘评审流程。所有数字示例均为虚构教学值，须以工具说明与自己的输出文件核对。

## 问题：为什么候选会被浪费

候选的价值有两层。第一层是挑出能用的那条；第二层是看出反复出现的问题，例如每次都在同一小节截断，或每次都缺某个段落。只留最终文件就丢掉了第二层信息。另一个浪费来自混淆三种操作：换种子重新抽取、改一个需求再生成、用编辑工具局部替换。三者的成本、可复现性和证据价值都不同，混在一起记录就无法判断哪种改进真正有效。随机种子只是可能存在的一个参数，不是每个工具都必须提供的功能，也不是能精细控制每个音符的旋钮。

## 种子只是可能存在的一个参数

有些接口开放随机种子，有些应用不显示它。相同种子能否复现结果，还与模型版本、采样设置、运行环境及其他条件有关。因此不要把复现失败一概归咎于工具，也不要把一次成功归功于某个词。工具提供的局部替换、延长或编辑功能，属于编辑控制，应与重新抽取随机候选分开记录。价格、许可与隐私等易变事实按当前条款核验并标注日期，不写永久承诺；来源分为官方声明、编辑实测与编辑推断。

## 上手操作

1. 先保存原候选文件与完整提示，再改一个主要需求；不覆盖原始文件。
2. 为每条候选编号，记录硬条件是否通过、问题时间点、下一步动作。
3. 按工具实际支持选存种子、采样参数、参考输入与编辑选区；没有的字段留空，不猜。
4. 比较多个结果以发现稳定问题，但不从一次成功推断某个词必然有效。
5. 把局部替换、延长与编辑，和重新抽取随机候选分开记录，分别标注成本。
6. 一次只改一个主要变量，做完对照再决定保留哪条路线。
7. 把候选记录与[过程记录](../documentation-of-process/)一起归档，写明理由与版本。
8. 交付前用[盲听测试](../blind-listening-tests/)复核，避免偏好冒充差异。

## 图示：候选评审流程

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 只留最终文件：看不到反复出现的问题，补存候选与淘汰理由。
- 把种子当成万能旋钮：种子不保证复现，也不控制单音；核对模型版本与采样设置。
- 一次改五个变量：无法归因，改为一次只改一个主要变量。
- 随机抽取与局部编辑混记：成本与证据价值不同，分开记录两类操作。
- 从一次成功推断词语有效：多候选只能发现稳定问题，不下因果结论。
- 理由写成“感觉最好”：改为可核对的条件问题，参见[过程记录](../documentation-of-process/)。

## 相关条目

进一步对照：[[glossary:tempo]]、[[glossary:timbre]]、[[glossary:midi-protocol]]。
:::

::: en
Generate eight candidates and ship one; the other seven are not waste but the basis of judgement. The trouble is that most people keep only the chosen file, store no settings and write no reasons, so the next round starts from scratch. This page offers no track audition or synthesised sound as evidence, because ordinary MIDI or synthesis cannot prove candidate records, seed state or editing controls; the evidence is limited to checkable working steps, a fictional teaching worksheet and an original review diagram. All numeric examples are fictional teaching values and must be checked against tool notes and your own output files.

## The problem: why candidates get wasted

Candidates have two values. The first is picking the usable one; the second is seeing recurring problems, such as a cut-off at the same bar every time or a missing section every time. Keeping only the final file throws away the second. Another waste comes from confusing three operations: redrawing with a different seed, changing one requirement and regenerating, and using an edit tool for local replacement. Their cost, reproducibility and evidential value differ, and mixing them in the record makes it impossible to tell which change actually helped. A random seed is only one possibly available parameter, not a mandatory feature and not a knob for controlling individual notes.

## A seed is an optional control

Some interfaces expose a random seed and others do not. Whether the same seed reproduces a result also depends on model version, sampling settings, environment and other conditions. Do not blame the tool for every failed reproduction, and do not credit a single word for a single success. Local replace, extend and edit features are editing controls and should be recorded separately from requesting another random candidate. Volatile facts such as price, licence and privacy are checked against current terms with a verification date and no permanent promise; sources are divided into official statements, editorial measurement and editorial inference.

## Walkthrough

1. Save the original candidate and full prompt before changing one major requirement; never overwrite the original.
2. Number every candidate and record whether hard requirements passed, the problem timestamps and the next action.
3. Store seed, sampling parameters, reference input and edit region where the tool actually supports them; leave absent fields blank rather than guessing.
4. Compare multiple candidates to spot recurring problems, but do not infer that a word always works from one success.
5. Record local replace, extend and edit operations separately from new random draws, with their costs noted.
6. Change one main variable at a time; decide which route to keep only after the comparison.
7. Archive the candidate record with the [process log](../documentation-of-process/), keeping reasons and versions.
8. Before delivery, recheck with a [blind listening test](../blind-listening-tests/) so preference does not masquerade as difference.

## Diagram: candidate review flow

```image
{"src":"assets/images/generation-review-flow.svg","alt":"候选从候选池进入盲听初筛，再写明拒绝理由并做单变量复测，通过四项证据线后归档。","alt_en":"Candidates move from a pool to blind screening, written rejection reasons and single-variable retests, then pass a four-part evidence gate before archiving.","caption":"自绘示意图：评审记录要留下理由和版本，而不只留下最终文件。","caption_en":"Original diagram: keep reasons and versions in review records, not only the final file.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one candidate worksheet

The following is a fictional teaching worksheet, not model benchmark data. Always-record columns are tool and version, full prompt, date, local output file, whether hard requirements passed, problem timestamps and next action. Optional columns are seed, sampling parameters, reference input and edit region where supported.

| Always record | Record where supported |
|---|---|
| Tool/version, full prompt, date and downloaded file | Seed, sampling parameters, reference input and edit region |
| Requirement checks, problem timestamps and next action | Attempts, waiting time and actual cost |

Fictional decision: candidate A has the right form but a cut-off tail; candidate B has a suitable texture but lacks an essential section. A may be worth editing if the repair fits the budget. If all candidates miss the core structure, change the route. These A and B rows are teaching examples, not benchmark data. Record why a problem is repairable and compatible with delivery rather than merely naming a favourite version.

## Troubleshooting

- Only the final file kept: recurring problems stay invisible; store candidates and rejection reasons.
- Seed treated as a universal knob: it guarantees neither reproduction nor note-level control; check model version and sampling settings.
- Five variables changed at once: attribution is impossible; change one main variable at a time.
- Random draws mixed with edits: costs and evidence differ; record the two operation types separately.
- A word declared effective from one success: multiple candidates reveal recurring problems but not causation.
- Reason written as “felt best”: rewrite it as a checkable condition problem, see [process log](../documentation-of-process/).

### Related entries

See also: [[glossary:tempo]], [[glossary:timbre]], [[glossary:midi-protocol]].
:::

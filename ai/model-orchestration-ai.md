---
id: "model-orchestration-ai"
site: "ai"
cat: "I"
title: "配器辅助模型"
title_en: "Orchestration Assistants"
summary: "把钢琴草图分给各声部，省誊抄时间，平衡仍要人听。"
summary_en: "It spreads a piano sketch across sections, saving copying time while balance remains an ear decision."
level: standard
tags: ["模型档案", "配器", "编曲", "管弦", "记谱"]
tags_en: ["model profile", "orchestration", "arranging", "orchestra", "notation"]
alias: ["配器", "自动配器", "编配助手", "orchestration AI", "AIVA"]
order: 17
model_vendor: "AIVA · 记谱软件的编配功能"
model_form: "网页服务"
model_input: ["MIDI", "钢琴谱", "风格描述"]
model_output: ["MIDI", "音频"]
model_licence: "生成式服务的产出归属与署名要求随档位变化，规则式功能的产出按软件许可，均需按官方条款核对"
model_verified: "2026-11-28"
links: ["[[glossary:voicing]]", "[[instrument:violin]]", "[[period:romantic]]"]
instances: []
sources:
  - https://www.orch-idea.org/intro/
  - https://www.orch-idea.org/tutorials/
updated: 2027-01-02
example_mode: "references"
example_basis: "本页介绍计算机辅助配器，需要核对工具机制与真实目标音频、乐器库和配器结果；固定曲库MIDI不是配器算法输入输出的对照，不能证明自动配器的平衡。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 能替你做完什么

把一份钢琴谱展开到弦乐、木管、铜管的各个声部；给旋律配一层和声或对位伴奏；一次出几个配器方案供试奏比较；生成多轨 MIDI，进 DAW 换成音源做 mockup；给教学演示同一材料换编制的差别；把草图快速变成能听的版本，先给导演或客户听方向。

输入是 MIDI 或钢琴谱，加上编制、风格与情绪的描述；输出是多轨 MIDI，或直接渲染的音频。它不给分谱排版，也不检查演奏法，声部数量、音区与换气都需要人工核。规则式功能（记谱软件里的展开与编配）结果可预测；生成式服务偏向按风格重建，不一定贴着你的动机。档案读法可参照[模型卡怎么读](../model-cards/)。

| 路线 | 输入 | 输出 | 主要风险 |
|---|---|---|---|
| 规则式展开 | 钢琴 MIDI 加编制 | 多轨 MIDI | 演奏法与平衡 |
| 生成式重建 | 草图加风格描述 | MIDI 或音频 | 动机偏离 |
| 人工精修 | 上述任一结果 | 定稿总谱 | 工时 |

## 上手操作

1. 备草图：把钢琴草图整理成单轨 MIDI，标出速度、调性与段落。
2. 定目标：写明编制、音区上限、想要的声音方向与不想要的乐器。
3. 出方案：规则式展开至少两版，生成式重建至少两版，参数各留一份。
4. 听平衡：用同一音源渲染，逐轨检查木管是否被弦乐埋、内声部是否糊。
5. 查演奏法：逐声部核对换气、弓法、连奏、双音与竖琴踏板。
6. 查和声：标出平行五度与声部交叉，回到草图修而不是在结果上贴补。
7. 交接：把选中的 MIDI 导入 DAW 做 mockup，参见[候选试听记录](../generation-review-sheet/)。

## 图示：规则式与生成式

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 演奏法不可用：不懂换气、弓法、连奏与双音限制，写得出但不好演，乐团一试就露。
- 平衡糊：音区与力度缺少配器常识，木管常被弦乐埋，内声部混成一片。
- 和声放大错误：展开时把平行五度、声部交叉一起放大，四声部写作尤其明显。
- 生成式偏离：按风格重建时不一定保留动机与结构，改到面目全非。
- 特殊乐器不可用：竖琴踏板、打击乐记谱、铜管弱音器这类细节常缺。
- 权利状态不清：生成式服务的产出归属与免费档署名要求随档位变化，上传的草图是否被用于训练也要问；平台许可不等于著作权，也不等于不侵权。

## 相关条目

进一步对照：[[glossary:voicing]]、[[instrument:violin]]、[[period:romantic]]。
:::

::: en
## What it finishes for you

Spread a piano score across string, woodwind and brass parts; add a harmony or countermelody under a tune; produce several orchestration options to play through and compare; export multi-track MIDI for a mockup with your own sounds; show students how one idea changes with instrumentation; turn a sketch into something audible so a director or client can react to the direction.

You input MIDI or a piano score plus a description of ensemble, style and mood; you get multi-track MIDI or rendered audio. It does not engrave parts or check playability, so part count, register and breathing need human review. Rule-based functions in notation software are predictable; generative services lean toward rebuilding in a style and may not stay close to your motif. Use [how to read a model card](../model-cards/) as a reference for profiles.

| Route | Input | Output | Main risk |
|---|---|---|---|
| Rule-based spreading | Piano MIDI plus ensemble | Multitrack MIDI | Technique and balance |
| Generative rebuilding | Sketch plus style description | MIDI or audio | Motif drift |
| Human refinement | Any of the above | Final score | Labour |

## Walkthrough

1. Prepare the sketch: clean the piano MIDI into one track and mark tempo, key and sections.
2. Set the target: write ensemble, upper registers, desired sound direction and instruments to avoid.
3. Produce options: at least two rule-based spreads and two generative rebuilds, keeping each parameter set.
4. Listen for balance: render with one sound set and check whether woodwind is buried under strings and inner parts smear.
5. Check technique: verify breathing, bowing, slurs, double stops and harp pedalling part by part.
6. Check harmony: mark parallel fifths and voice crossings, and repair the sketch rather than patching the result.
7. Hand off: import the chosen MIDI into a DAW for a mockup; see the [candidate review record](../generation-review-sheet/).

## Diagram: rule-based versus generative

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: eight bars spread for strings

An eight-bar piano motif is spread into four string parts by rule, then rebuilt in a romantic style by a generative service. The rule version keeps the motif but crosses the viola and cello; the generative version is lush but changes the motif beyond recognition. The rule version becomes the base, with the two inner parts swapped by hand and breathing left for the woodwind in bar three. All four versions are rendered with the same sound set, and the judgement rests only on audible comparison, not on the service's marketing.

| Version | Motif kept | Technique | Verdict |
|---|---|---|---|
| Rule A | Yes | Voice crossing | Needs repair |
| Rule B | Yes | Insufficient breathing | Needs repair |
| Generative A | No | Lush texture | Rejected |
| Generative B | No | Motif drift | Rejected |
| Manual revision | Yes | Crossing and breathing fixed | Adopted |

## Troubleshooting

- Unplayable technique: breathing, bowing, slurs and double-stop limits are unknown, so parts look fine and fall apart in rehearsal.
- Muddy balance: register and dynamic sense is missing, woodwind is buried under strings, and inner parts smear together.
- Amplified harmony errors: spreading amplifies parallel fifths and voice crossing, most audibly in four-part writing.
- Generative drift: rebuilding in a style may not preserve your motif or form, and the result can be unrecognisable.
- Special instruments unusable: harp pedalling, percussion notation and brass mutes are often absent.
- Rights status unclear: ownership of generative output and free-tier credit requirements change with the tier, and whether uploaded sketches are used for training must be asked; a platform licence is not copyright and does not establish non-infringement.

### Related entries

See also: [[glossary:voicing]], [[instrument:violin]], [[period:romantic]].
:::

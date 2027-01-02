---
id: "ai-music-literacy-map"
site: "ai"
cat: "A"
title: "AI 音乐术语地图"
title_en: "A Map of AI Music Terms"
summary: "按需求到交付的流程给术语分组，避免把产品名、模型名与能力混为一谈。"
summary_en: "Group terms along the workflow from brief to delivery so product names, model names and capabilities stay distinct."
level: standard
tags: ["术语", "流程", "速查", "模型", "交付"]
tags_en: ["terminology", "workflow", "quick reference", "models", "delivery"]
alias: ["AI 音乐词汇", "名词解释", "terminology map"]
order: 282
links: []
instances: []
sources:
  - https://www.fmod.com/docs/2.04/studio/glossary.html
  - https://help.suno.com/en/
  - https://docs.stability.ai/api-reference/stable-audio/audio-to-audio.md
  - https://github.com/facebookresearch/demucs
updated: 2027-01-02
example_mode: "references"
example_basis: "本页是术语速查，词义须按官方文档与具体入口核对；普通曲目试听不能定义术语边界，也不能证明某产品能力，因此以流程分组、定义与核验步骤为证据，不用曲目试听作证据。"
reviewed_on: 2026-11-29
next_review: 2027-05-28
freshness: current
source_level: B
content_type: article
---

::: zh
同一个词在不同团队里意思不同：分轨可能是网页播放层，也可能是能导入 DAW 的文件；模型可能是算法与权重，也可能是产品名。术语地图按流程分组，先定位你在哪一段，再谈能力，能省掉大量无效争论。

## 图示：八节点流程中的术语分组

```image
{"src":"assets/images/ai-music-tool-map.svg","alt":"从需求、提示、生成、筛选到分轨、编辑、混音和交付的八节点 AI 音乐制作流程。","alt_en":"An eight-stage AI music workflow from brief and prompting through generation, selection, stems, editing, mixing and delivery.","caption":"自绘示意图：工具会变化，但流程与验收维度保持稳定。","caption_en":"Original diagram: tools change, while workflow stages and acceptance dimensions remain stable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 用一句话写出真实需求，保留其中的名词，例如时长、风格、分轨、响度、授权。
2. 把每个名词归到八段中的一段：需求、提示、生成、筛选、分轨、编辑、混音、交付。归不进去的词先标为待查。
3. 分清四类对象：模型是算法与权重，产品是界面与账号，插件是宿主集成，API 是程序接口。产品升级可能换底层模型，不能互相借用能力。
4. 为每个词写一条核验来源：官方文档、模型卡、接口说明、条款文本或一次实测导出。来源要能追溯到版本与日期。
5. 把结果存成术语表，附核验日与负责人；新工具进入流程时只更新受影响的词条，不整表重写。

## 术语分组表

| 流程段 | 常见术语 | 必须核对的事 |
|---|---|---|
| 需求 | 交付物、用途、时长、结构、修订次数 | 能否写成可验收的句子，而非形容词 |
| 提示 | 提示词、变量槽、排除项、参考词、歌词 | 方括号是变量标记，不是跨模型通用语法 |
| 生成 | 文本到音乐、条件、种子、采样参数、候选 | 同输入两次输出不同的原因与记录方式 |
| 筛选 | 盲听、等电平、拒绝理由、通过率 | 去标识与随机排序是否真的执行 |
| 分轨 | 分轨、干声、MIDI、工程、串音 | 能否单独导出并在另一台机器打开 |
| 编辑 | 局部重绘、补写、修复、对齐、尾音 | 修改是否局部生效，备份版本是否保留 |
| 混音 | 增益结构、平衡、空间、响度、母带 | 目标规格来自投放方还是自行假设 |
| 交付 | 许可、署名、披露、地区、清单、快照 | 任一项未知就暂停，不以试听代替结论 |

这张表用于定位，不是性能排名；术语属于哪一段比它听起来多先进更重要。工具分类见[工具地图](../ai-music-tool-map/)，候选比较见[模型横向对照](../ai-model-matrix/)。

## 常见故障定位

| 症状 | 常见原因 | 排查与修正 |
|---|---|---|
| 把产品名当模型名 | 界面品牌与底层算法未分开记录 | 分别写产品、模型、接口和账号档位，附核验日 |
| 以为有分轨就能任意修改 | 播放层分轨与可导出文件混为一谈 | 做一次真实导出和局部编辑，再下结论 |
| 把参考音频当成复制许可 | 条件输入与授权范围混为一谈 | 来源、同意范围与输出限制分开核对 |
| 照搬半年前的功能清单 | 易变事实没有核验日 | 按当前文档重查，旧记录标为历史 |

## 版本、地区与核验日

术语本身相对稳定，术语对应的能力并不稳定。模型版本、账号档位、处理地区、导出格式和条款都会变，因此所有能力类描述按核验日 2026-11-29 记录，写明来源入口与导出样本。核验日过久或文档与实测冲突时，重查受影响的词条，保留旧版本供对照，不覆盖历史记录。

## 相邻主题与互链

[工具地图](../ai-music-tool-map/)按制作阶段给工具分类，[选型方法](../choosing-a-tool/)给出硬门顺序，[模型横向对照](../ai-model-matrix/)把术语变成可比较的轴；[AI 音乐能力边界](../ai-music-capability-boundary/)和[概率生成基础](../probabilistic-generation-basics/)则解释地图背后的两个判断。读地图时按顺序进这几页，术语才不会停留在字面。
:::

::: en
The same word means different things across teams: stems may be browser playback layers or files you can import into a DAW; a model may be an algorithm with weights or a product name. A term map groups words by workflow stage. Locate the stage first, then discuss capability, and much of the argument disappears.

## Diagram: term groups on an eight-stage workflow

```image
{"src":"assets/images/ai-music-tool-map.svg","alt":"从需求、提示、生成、筛选到分轨、编辑、混音和交付的八节点 AI 音乐制作流程。","alt_en":"An eight-stage AI music workflow from brief and prompting through generation, selection, stems, editing, mixing and delivery.","caption":"自绘示意图：工具会变化，但流程与验收维度保持稳定。","caption_en":"Original diagram: tools change, while workflow stages and acceptance dimensions remain stable.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Actionable steps: place terms in the workflow table

1. Write the real brief in one sentence, keeping nouns such as duration, style, stems, loudness and permission.
2. Assign each noun to one of eight stages: brief, prompt, generation, selection, stems, editing, mixing, delivery. Mark unplaceable terms as pending.
3. Separate four kinds of object: a model is the algorithm and weights, a product is the interface and account, a plug-in is host integration, and an API is a programming interface. A product upgrade may replace the underlying model; capabilities do not transfer between them.
4. Give each term one verification source: official documentation, model card, API reference, terms text or a measured export. The source must trace to a version and a date.
5. Store the result as a term table with a verification date and an owner. When a new tool enters the workflow, update only the affected entries rather than rewriting the table.

## Term groups

| Stage | Common terms | What must be checked |
|---|---|---|
| Brief | Deliverable, use, duration, structure, revision count | Whether it can be written as an acceptance sentence rather than an adjective |
| Prompt | Prompt, variable slot, exclusion, reference word, lyrics | Brackets mark variables and are not universal model syntax |
| Generation | Text-to-music, condition, seed, sampling setting, candidate | Why two outputs differ from the same input and how that is recorded |
| Selection | Blind listening, level matching, rejection reason, pass rate | Whether de-identification and random ordering were really performed |
| Stems | Stems, dry voice, MIDI, session, bleed | Whether they export separately and open on another machine |
| Editing | Inpainting, continuation, repair, alignment, tail | Whether a change is local and a backup version exists |
| Mixing | Gain staging, balance, space, loudness, master | Whether the target comes from the placement spec or an assumption |
| Delivery | Licence, credit, disclosure, territory, manifest, snapshot | Any unknown pauses delivery; listening never replaces a conclusion |

This table locates terms; it does not rank performance. Which stage a term belongs to matters more than how advanced it sounds. Tools are classified in the [tool map](../ai-music-tool-map/) and candidates in the [model comparison matrix](../ai-model-matrix/).

## Failure case and troubleshooting

| Symptom | Common cause | Check and fix |
|---|---|---|
| A product name used as a model name | Interface brand and underlying algorithm not recorded separately | Log product, model, interface and tier separately with a verification date |
| Stems assumed to allow arbitrary changes | Playback-layer stems confused with exportable files | Run one real export and local edit before concluding |
| Reference audio treated as a copying licence | Conditional input confused with permission scope | Check provenance, consent scope and output limits separately |
| A six-month-old feature list copied forward | Volatile facts without a verification date | Recheck against current documentation and mark old records as historical |

## Version, territory and verification date

Terms are fairly stable; the capabilities attached to them are not. Model version, account tier, processing territory, export format and terms all change, so every capability statement is recorded against verification date 2026-11-29 with its entry point and an export sample. If the date is stale or documentation conflicts with measurement, recheck the affected entries, preserve the old version for comparison and never overwrite history.

## Related topics and cross-links

The [tool map](../ai-music-tool-map/) classifies tools by production stage, the [selection method](../choosing-a-tool/) gives the hard-gate order, and the [model comparison matrix](../ai-model-matrix/) turns terms into axes. [Capability boundaries of AI music](../ai-music-capability-boundary/) and [probabilistic generation basics](../probabilistic-generation-basics/) explain the two judgements behind the map. Read these in order so terms do not remain at the level of labels.
:::

---
id: "local-model-hardware-budget"
site: "ai"
cat: "A"
title: "本地模型硬件预算"
title_en: "Hardware Budget for Local Models"
summary: "把显存、磁盘、算力、电力和运维放进同一周期，再与云服务成本对照。"
summary_en: "Put VRAM, disk, compute, power and upkeep on one time basis, then compare with cloud service cost."
level: standard
tags: ["本地模型", "硬件", "预算", "显存", "运维"]
tags_en: ["local models", "hardware", "budget", "VRAM", "upkeep"]
alias: ["显卡预算", "本地部署成本", "hardware budget"]
order: 283
links: []
instances: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://github.com/facebookresearch/demucs
  - https://replicate.com/docs/topics/predictions/data-retention
  - https://docs.stability.ai/api-reference/stable-audio/audio-to-audio.md
updated: 2027-01-02
example_mode: "references"
example_basis: "本页核对本地推理的硬件与运维投入，需要按模型要求、实测资源占用和同一周期账单比较；普通曲目试听不能证明显存够用或成本更低，因此以模型文档、环境记录与核算步骤为证据，不用曲目试听。"
reviewed_on: 2026-11-29
next_review: 2027-05-28
freshness: current
source_level: B
content_type: article
---

::: zh
本地模型把费用从账单搬到设备与运维，并不等于免费。显存不足会让模型加载失败，磁盘不足会让工程无法保存，低利用率会把每件成品摊得很贵。预算表的目的不是预测精确到分的数字，而是让路线比较有同一周期和同一单位。

## 图示：云端与本地的六项核对

```image
{"src":"assets/images/cloud-local-boundary.svg","alt":"云端与本地路线按数据去向、保留、训练、跨境、硬件和成本六项逐行比较，敏感数据优先本地，并在同一交付周期内比较硬件投入与云服务费用。","alt_en":"Cloud and local routes are compared across data destination, retention, training, cross-border transfer, hardware and cost; sensitive data favours local processing, with hardware and service fees assessed over one delivery cycle.","caption":"自绘示意图：服务商政策、数据处理区域与许可条款需按当前版本核对。","caption_en":"Original diagram: provider policies, processing regions and licence terms must be checked against their current versions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 冻结比较单位：一个项目或十二个月，写清交付数量、单次时长、候选数和返工上限。周期不同就不能比。
2. 从模型文档记录最低与推荐配置：显存、内存、磁盘、依赖、驱动和许可；区分推理与训练需求。
3. 跑最小样本，实测加载时间、生成时间、峰值显存、峰值磁盘、失败恢复和输出格式，记录设备与版本号。
4. 列出一次性投入与持续支出，按周期分摊；利率、残值和电力单价按本地实际记录，教学示例用虚构值。
5. 用同一任务、同一周期与云端报价对照；若价格或额度来自宣传页，标为待核验而不直接入表。
6. 写出启动与停止条件：利用率低于阈值、维护超过上限或权利条件变化时重算。

## 预算清单：一次性投入与持续支出

| 项目 | 记录字段 | 常见漏算 |
|---|---|---|
| 显卡与显存 | 型号、显存容量、采购额、分摊月数、峰值占用 | 只看容量不看峰值加载要求 |
| 内存与磁盘 | 容量、占用峰值、候选与工程体积、备份量 | 只留成品，忽略候选与工程 |
| 电力与散热 | 功率、运行时长、单价、散热与空间 | 按空载估算，忽略持续推理 |
| 代码与权重许可 | 许可文本、商用限制、署名要求、核验日 | 把开放权重当成可任意商用 |
| 维护与升级 | 驱动、依赖、模型升级后的复测工时 | 升级后不重跑基线 |
| 人工运维 | 安装、监控、故障恢复、备份与归档 | 把自己的时间记为零 |
| 闲置与故障 | 利用率、停机时长、替换费用 | 按满负荷估算单位成本 |

成本分摊到每件可用成品，分母用验收通过数，不用生成数。隐私与离线收益单独记录，不折算成金额，但可以作为选择本地路线的硬条件。

## 常见故障定位

| 症状 | 常见原因 | 排查与修正 |
|---|---|---|
| 模型加载失败或中途退出 | 显存按最低配置估算，忽略峰值 | 记录峰值占用，改用符合推荐配置的设备或较小模型 |
| 磁盘在批量中途写满 | 只算成品，未算候选、分轨与备份 | 按数据量乘保留月数估算，设清理与归档规则 |
| 单件成本远高于预估 | 按满负荷利用率分摊，实际大量闲置 | 用实测工时重算，考虑混合云端或缩小批次 |
| 认为本地部署就解决了权利问题 | 推理位置与输入授权、输出许可混为一谈 | 许可与来源单独核对，未知项暂停交付 |
| 驱动或依赖升级后结果异常 | 未固定环境，也没有旧基线 | 锁定版本，升级后重跑基线并保存旧记录 |

## 易变事实与核验日

模型配置要求、权重许可、驱动版本、价格和处理地区都会变化。所有易变事实按核验日 2026-11-29 记录，并附模型版本、代码提交、设备、驱动、条款链接与最小样本输出。核验日过久或文档与实测冲突时，重新跑最小样本与预算表，不沿用旧结论；云端报价若来自宣传页，先按当前账号与地区试算再入表。

## 相邻主题与互链

路线选择先看[云端与本地模型](../cloud-vs-local-models/)，调用方式见[API 与应用](../api-vs-app/)，候选能力对照见[模型横向对照](../ai-model-matrix/)；任务字段如何落表见[API 任务单](../api-task-schema/)，升级后的可复现基线见[版本管理](../versioning-ai-projects/)。硬件预算接在这几页之后，比较才有共同前提。
:::

::: en
Local models move cost from an invoice to hardware and upkeep; they are not free. Insufficient VRAM stops a model from loading, insufficient disk prevents sessions from being saved, and low utilisation makes each accepted item expensive. A budget sheet is not a precise forecast; it gives both routes the same period and the same unit.

## Diagram: six checks for cloud and local

```image
{"src":"assets/images/cloud-local-boundary.svg","alt":"云端与本地路线按数据去向、保留、训练、跨境、硬件和成本六项逐行比较，敏感数据优先本地，并在同一交付周期内比较硬件投入与云服务费用。","alt_en":"Cloud and local routes are compared across data destination, retention, training, cross-border transfer, hardware and cost; sensitive data favours local processing, with hardware and service fees assessed over one delivery cycle.","caption":"自绘示意图：服务商政策、数据处理区域与许可条款需按当前版本核对。","caption_en":"Original diagram: provider policies, processing regions and licence terms must be checked against their current versions.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Actionable steps: build the hardware budget sheet

1. Freeze the comparison unit: one project or twelve months, with output count, clip duration, candidate count and rework ceiling. Different periods cannot be compared.
2. Record minimum and recommended requirements from model documentation: VRAM, memory, disk, dependencies, drivers and licences; distinguish inference from training needs.
3. Run a minimal sample and measure load time, generation time, peak VRAM, peak disk, recovery and output format, recording device and version numbers.
4. List one-time and recurring costs, allocated over the period. Use local records for power prices and residual value; teaching examples use fictional values.
5. Compare against a cloud quote for the same task and period; if a figure comes from a marketing page, mark it pending rather than entering it as fact.
6. Write start and stop conditions: recalculate when utilisation falls below a threshold, upkeep exceeds a ceiling, or rights conditions change.

## Checklist: one-time and recurring costs

| Item | Fields to record | Common omission |
|---|---|---|
| Card and VRAM | Model, VRAM, purchase amount, allocated months, peak usage | Checking capacity but not peak loading requirement |
| Memory and disk | Capacity, peak usage, candidate and session sizes, backup volume | Counting finals but not candidates and sessions |
| Power and cooling | Draw, runtime, unit price, cooling and space | Estimating at idle instead of sustained inference |
| Code and weight licences | Licence text, commercial limits, credit terms, verification date | Treating open weights as unrestricted commercial use |
| Upkeep and upgrades | Drivers, dependencies, retest labour after model upgrades | Not rerunning the baseline after an upgrade |
| Operator time | Setup, monitoring, recovery, backup and archive | Valuing your own time at zero |
| Idle time and failures | Utilisation, downtime, replacement cost | Allocating cost at full utilisation |

Allocate cost to each accepted deliverable using accepted count, not generated count, as the denominator. Privacy and offline benefits are recorded separately, not converted into money, but may be hard conditions for choosing the local route.

## Failure case and troubleshooting

| Symptom | Common cause | Check and fix |
|---|---|---|
| The model fails to load or exits mid-run | VRAM estimated from minimum rather than peak requirement | Record peak usage, then use recommended hardware or a smaller model |
| Disk fills up mid-batch | Only finals counted, not candidates, stems and backups | Estimate volume times retained months and set cleanup and archive rules |
| Unit cost far above estimate | Cost allocated at full utilisation despite long idle time | Recalculate from measured hours; consider hybrid cloud or smaller batches |
| Local deployment assumed to settle rights | Inference location confused with input permission and output licence | Check licence and provenance separately; unknown pauses delivery |
| Results change after a driver or dependency upgrade | Environment unpinned and no old baseline | Pin versions, rerun the baseline after upgrades and preserve old records |

## Volatile facts and verification date

Model requirements, weight licences, driver versions, prices and processing regions all change. Every volatile fact is recorded against verification date 2026-11-29 with the model version, code commit, device, driver, terms link and minimal-sample output. If the date is stale or documentation conflicts with measurement, rerun the minimal sample and the budget sheet instead of carrying forward an old conclusion. A cloud quote from a marketing page must be tried at the current account and territory before it enters the sheet.

## Related topics and cross-links

Start route selection with [cloud and local models](../cloud-vs-local-models/) and [API versus App](../api-vs-app/); compare candidate capability in the [model comparison matrix](../ai-model-matrix/). See [API task schema](../api-task-schema/) for how task fields are recorded and [version management](../versioning-ai-projects/) for the reproducible baseline after an upgrade. The hardware budget comes after those pages so the comparison shares the same premises.
:::

---
id: "royalty-statement-audit"
site: "prod"
cat: "D"
title: "版税报表核对"
title_en: "Royalty Statement Audit"
summary: "版税核对是把平台结算单、发行商报表与合同比例逐项对照，重点查漏报平台、错误费率。"
summary_en: "Royalty auditing compares platform statements, distributor reports and contract rates, focusing on missing platforms, wrong rates, deductions and period shifts."
level: "brief"
tags:
  - "版税报表核对"
  - "business"
  - "prod"
tags_en:
  - "Royalty Statement Audit"
  - "business"
  - "prod"
alias:
  - "版税报表核对"
  - "Royalty Statement Audit"
order: 828
links:
  - "[[glossary:headroom]]"
  - "[[glossary:latency]]"
  - "[[glossary:limiter]]"
sources:
  - "相关设备、软件与插件官方文档及产品手册（截至 2027-01-02 核对）"
  - "F. Alton Everest & Ken C. Pohlmann, Master Handbook of Acoustics（相关章节，2027-01-02 核对）"
updated: 2027-01-02
reviewed_on: 2027-01-02
next_review: 2027-04-02
freshness: current
source_level: B
content_type: "howto"
---

::: zh
版税核对是把平台结算单、发行商报表与合同比例逐项对照，重点查漏报平台、错误费率、扣除项与跨期结算。

```image
{"src": "assets/images/new-royalty-statement-audit-zh.svg", "alt": "「版税报表核对」三个关键点的结构示意：先核对播放量、下载量与收入是否对得上，再看费率是否按合同等。", "alt_en": "Structure diagram for Royalty Statement Audit: three checkable points on this page.", "caption": "本页结构图：把「版税报表核对」拆成三个可核对要点。", "caption_en": "Page diagram: Royalty Statement Audit in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 原理与取舍

先核对播放量、下载量与收入是否对得上，再看费率是否按合同分层；注意发行商、厂牌与子版权方的多重扣除；异常项要保留截图与结算凭证，按账期书面询问而不是口头沟通。

## 操作流程

拿一份季度报表，抽查三个平台的分成比例与播放数，把差异记在逐项表里再发问询邮件。把「版税报表核对」放进实际工程前，先写下房间、设备与交付格式三项限制。

## 验收要点

执行「版税报表核对」时先确认目标与限制，再决定工具；任何步骤如果无法在监听与回放中核对，就不应写进交付说明。

相关条目：[混响宽度](../reverb-width/) 与 [并行压缩](../parallel-compression/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Royalty auditing compares platform statements, distributor reports and contract rates, focusing on missing platforms, wrong rates, deductions and period shifts.

```image
{"src": "assets/images/new-royalty-statement-audit-en.svg", "alt": "Structure diagram for Royalty Statement Audit: three checkable points on this page.", "alt_en": "Structure diagram for Royalty Statement Audit: three checkable points on this page.", "caption": "Page diagram: Royalty Statement Audit in three checkable points.", "caption_en": "Page diagram: Royalty Statement Audit in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Why It Works

Match streams and downloads to income first, then check tiered contract rates. Watch for multiple deductions by distributor, label and sub-publisher. Keep screenshots and statements for anomalies and query them in writing per period.

## Workflow

Take one quarterly statement, spot-check three platforms' rates and counts, log differences before querying. Before applying Royalty Statement Audit, write down the room, gear and delivery format constraints.

## Acceptance Checks

Before using Royalty Statement Audit, state the goal and constraints; if a step cannot be checked in monitoring or playback, it does not belong in the delivery note.

Related entries: [Reverb Width](../reverb-width/) and [Parallel Compression](../parallel-compression/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::

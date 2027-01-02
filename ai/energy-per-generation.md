---
id: "energy-per-generation"
site: "ai"
cat: "H"
title: "单次生成能耗"
title_en: "Energy per Generation"
summary: "本地生成的能耗可用功率×时间估算，云端则看账单与供应商披露；"
summary_en: "Local generation energy can be estimated from power draw times duration, while cloud relies on bills and provider disclosure;"
level: "brief"
tags:
  - "单次生成能耗"
  - "eval"
  - "ai"
tags_en:
  - "Energy per Generation"
  - "eval"
  - "ai"
alias:
  - "单次生成能耗"
  - "Energy per Generation"
order: 835
links:
  - "[[glossary:latency]]"
  - "[[glossary:headroom]]"
  - "[[glossary:midi-protocol]]"
sources:
  - "相关模型、平台与工具的官方文档及许可页（截至 2027-01-02 核对）"
  - "midicn AI 音乐工坊实测、评估与核对记录（2027-01-02）"
updated: 2027-01-02
reviewed_on: 2027-01-02
next_review: 2027-04-02
freshness: current
source_level: B
content_type: "reference"
---

::: zh
本地生成的能耗可用功率×时间估算，云端则看账单与供应商披露；它帮助团队理解成本与碳排，但精度受硬件与负载影响。

```image
{"src": "assets/images/new-energy-per-generation-zh.svg", "alt": "「单次生成能耗」三个关键点的结构示意：待机功耗与满载功耗差别大，只测生成窗口容易低估等。", "alt_en": "Structure diagram for Energy per Generation: three checkable points on this page.", "caption": "本页结构图：把「单次生成能耗」拆成三个可核对要点。", "caption_en": "Page diagram: Energy per Generation in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

待机功耗与满载功耗差别大，只测生成窗口容易低估；GPU 利用率低时，每瓦产出更低；比较方案时同时报告“每次生成”和“每成品分钟”两个口径。

## 工作流做法

用插座功率计或 GPU 遥测记录 10 次生成的功率与时间，计算平均值并注明测量边界。把「单次生成能耗」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

「单次生成能耗」的自动化只能减少重复劳动，不能替代权利核查、听审与对最终交付负责的人。

相关条目：[第 3 课 · 主流模型巡礼](../course-l03-model-families/) 与 [算力与环境](../environmental-cost/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Local generation energy can be estimated from power draw times duration, while cloud relies on bills and provider disclosure; useful for cost and carbon awareness but sensitive to hardware and load.

```image
{"src": "assets/images/new-energy-per-generation-en.svg", "alt": "Structure diagram for Energy per Generation: three checkable points on this page.", "alt_en": "Structure diagram for Energy per Generation: three checkable points on this page.", "caption": "Page diagram: Energy per Generation in three checkable points.", "caption_en": "Page diagram: Energy per Generation in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Idle and full-load power differ widely, so timing only the generation window underestimates. Low GPU utilisation yields less output per watt. Report both per-generation and per-finished-minute figures.

## Workflow

Log power and time for ten generations with a meter or GPU telemetry, average them and state the measurement boundary. Before adding Energy per Generation to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Energy per Generation can reduce repetitive work but cannot replace rights checks, listening tests or the person accountable for delivery.

Related entries: [Lesson 3 · Mainstream Model Tour](../course-l03-model-families/) and [Compute and Environment](../environmental-cost/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::

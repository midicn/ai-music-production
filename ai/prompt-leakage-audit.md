---
id: "prompt-leakage-audit"
site: "ai"
cat: "H"
title: "提示词泄露检查"
title_en: "Prompt Leakage Audit"
summary: "把内部提示词、模型配置或 API 信息写进用户可见内容会泄露商业策略与密钥。"
summary_en: "Internal prompts, model configs or API details leaking into user-visible output expose strategy and keys; check all side channels before delivery."
level: "brief"
tags:
  - "提示词泄露检查"
  - "delivery"
  - "ai"
tags_en:
  - "Prompt Leakage Audit"
  - "delivery"
  - "ai"
alias:
  - "提示词泄露检查"
  - "Prompt Leakage Audit"
order: 821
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
把内部提示词、模型配置或 API 信息写进用户可见内容会泄露商业策略与密钥，交付前应检查所有旁路输出。

```image
{"src": "assets/images/new-prompt-leakage-audit-zh.svg", "alt": "「提示词泄露检查」三个关键点的结构示意：检查生成平台是否公开分享提示词与种子等。", "alt_en": "Structure diagram for Prompt Leakage Audit: three checkable points on this page.", "caption": "本页结构图：把「提示词泄露检查」拆成三个可核对要点。", "caption_en": "Page diagram: Prompt Leakage Audit in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

检查生成平台是否公开分享提示词与种子；导出文件里可能带元数据、注释与被隐藏的文本层；发布截图前遮住额度、账号、模型名与服务地址。

## 工作流做法

把一份项目导出包做全文搜索，查找“key、token、prompt、internal”等词，并检查文件属性。把「提示词泄露检查」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

「提示词泄露检查」涉及模型版本、平台条款与人工判断；任何一次成功输出都不能替代下一次核验。

相关条目：[MusicGen](../model-musicgen/) 与 [Udio](../model-udio/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
Internal prompts, model configs or API details leaking into user-visible output expose strategy and keys; check all side channels before delivery.

```image
{"src": "assets/images/new-prompt-leakage-audit-en.svg", "alt": "Structure diagram for Prompt Leakage Audit: three checkable points on this page.", "alt_en": "Structure diagram for Prompt Leakage Audit: three checkable points on this page.", "caption": "Page diagram: Prompt Leakage Audit in three checkable points.", "caption_en": "Page diagram: Prompt Leakage Audit in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Check whether the platform makes prompts and seeds public. Exports may carry metadata, comments and hidden text layers. Mask balances, accounts, model names and endpoints in screenshots.

## Workflow

Search a project export for “key”, “token”, “prompt” and “internal”, then inspect file properties. Before adding Prompt Leakage Audit to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Prompt Leakage Audit depends on model version, platform terms and human judgement; one good output never replaces the next verification.

Related entries: [MusicGen](../model-musicgen/) and [Udio](../model-udio/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::

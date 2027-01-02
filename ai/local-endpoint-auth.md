---
id: "local-endpoint-auth"
site: "ai"
cat: "J"
title: "本地端点鉴权"
title_en: "Local Endpoint Authentication"
summary: "把本地模型服务开放给局域网或网页工具时，即使只在家庭网络，也应加访问令牌。"
summary_en: "When exposing a local model server to a LAN or web tool, add access tokens, rate limits and origin restrictions even on a home network to prevent scanning"
level: "brief"
tags:
  - "本地端点鉴权"
  - "security"
  - "ai"
tags_en:
  - "Local Endpoint Authentication"
  - "security"
  - "ai"
alias:
  - "本地端点鉴权"
  - "Local Endpoint Authentication"
order: 837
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
content_type: "howto"
---

::: zh
把本地模型服务开放给局域网或网页工具时，即使只在家庭网络，也应加访问令牌、限流与来源限制，防止被扫描滥用。

```image
{"src": "assets/images/new-local-endpoint-auth-zh.svg", "alt": "「本地端点鉴权」三个关键点的结构示意：默认不监听 0.0.0.0，除非确有跨设备访问需求等。", "alt_en": "Structure diagram for Local Endpoint Authentication: three checkable points on this page.", "caption": "本页结构图：把「本地端点鉴权」拆成三个可核对要点。", "caption_en": "Page diagram: Local Endpoint Authentication in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

默认不监听 0.0.0.0，除非确有跨设备访问需求；使用随机长令牌并通过反向代理统一鉴权；限制请求体大小与并发数，避免单个请求拖垮显存。

## 工作流做法

用手机在同一 Wi-Fi 访问本地服务，确认未带令牌时被拒绝，带令牌时限流生效。把「本地端点鉴权」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

处理「本地端点鉴权」时要保留原始生成、提示、种子与修改记录；模型升级或条款变化后，旧结论可能失效。

相关条目：[本地模型硬件预算](../local-model-hardware-budget/) 与 [第 3 课 · 本地模型与云端工具的混合工作流](../lab-l03-hybrid-local-cloud/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
When exposing a local model server to a LAN or web tool, add access tokens, rate limits and origin restrictions even on a home network to prevent scanning abuse.

```image
{"src": "assets/images/new-local-endpoint-auth-en.svg", "alt": "Structure diagram for Local Endpoint Authentication: three checkable points on this page.", "alt_en": "Structure diagram for Local Endpoint Authentication: three checkable points on this page.", "caption": "Page diagram: Local Endpoint Authentication in three checkable points.", "caption_en": "Page diagram: Local Endpoint Authentication in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Do not listen on 0.0.0.0 unless cross-device access is truly needed. Use a long random token behind a reverse proxy for central auth. Limit body size and concurrency so one request cannot exhaust VRAM.

## Workflow

Open the local server from a phone on the same Wi-Fi, verify requests without token fail and rate limits apply. Before adding Local Endpoint Authentication to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Keep raw generations, prompts, seeds and edit logs for Local Endpoint Authentication; a model upgrade or terms change can invalidate old conclusions.

Related entries: [Hardware Budget for Local Models](../local-model-hardware-budget/) and [Lesson 3 · Hybrid Workflows: Local Models and Cloud Tools](../lab-l03-hybrid-local-cloud/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::

---
id: "cpu-offload-latency"
site: "ai"
cat: "I"
title: "CPU 卸载与生成延迟"
title_en: "CPU Offload and Generation Latency"
summary: "当模型或缓存超过显存时，系统会把部分层或缓存放到内存，生成仍能跑但延迟明显上升。"
summary_en: "When weights or cache exceed VRAM, some layers or cache move to system RAM; generation still runs but latency rises, trading speed for feasibility."
level: "brief"
tags:
  - "CPU 卸载与生成延迟"
  - "local"
  - "ai"
tags_en:
  - "CPU Offload and Generation Latency"
  - "local"
  - "ai"
alias:
  - "CPU 卸载与生成延迟"
  - "CPU Offload and Generation Latency"
order: 804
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
当模型或缓存超过显存时，系统会把部分层或缓存放到内存，生成仍能跑但延迟明显上升，需要权衡可用性与速度。

```image
{"src": "assets/images/new-cpu-offload-latency-zh.svg", "alt": "「CPU 卸载与生成延迟」三个关键点的结构示意：权重卸载会占用 PCIe 带宽，层数越多延迟越不稳定等。", "alt_en": "Structure diagram for CPU Offload and Generation Latency: three checkable points on this page.", "caption": "本页结构图：把「CPU 卸载与生成延迟」拆成三个可核对要点。", "caption_en": "Page diagram: CPU Offload and Generation Latency in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 问题出在哪

权重卸载会占用 PCIe 带宽，层数越多延迟越不稳定；CPU 内存带宽和通道数直接影响卸载后的速度；长时间批量任务可能因系统内存不足触发交换，需监控可用内存。

## 工作流做法

逐步增加卸载层数并测同一段音频的耗时与实时率（RTF），找到仍可接受的临界点。把「CPU 卸载与生成延迟」放进项目前，先确认模型版本、输入素材与验收人。

## 边界与复核

处理「CPU 卸载与生成延迟」时要保留原始生成、提示、种子与修改记录；模型升级或条款变化后，旧结论可能失效。

相关条目：[本地批量生成流水线](../project-local-batch-pipeline/) 与 [第 2 课 · 模型安装、权重管理、量化与显存/速度取舍](../lab-l02-models-weights-quantisation/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
When weights or cache exceed VRAM, some layers or cache move to system RAM; generation still runs but latency rises, trading speed for feasibility.

```image
{"src": "assets/images/new-cpu-offload-latency-en.svg", "alt": "Structure diagram for CPU Offload and Generation Latency: three checkable points on this page.", "alt_en": "Structure diagram for CPU Offload and Generation Latency: three checkable points on this page.", "caption": "Page diagram: CPU Offload and Generation Latency in three checkable points.", "caption_en": "Page diagram: CPU Offload and Generation Latency in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Where It Goes Wrong

Weight offload uses PCIe bandwidth, and more offloaded layers make latency less predictable. System memory bandwidth and channel count determine offloaded speed. Long batches may hit swap when RAM runs low, so monitor available memory.

## Workflow

Increase offloaded layers step by step and measure time and real-time factor on one clip to find the acceptable limit. Before adding CPU Offload and Generation Latency to a project, confirm model version, inputs and the person accepting the result.

## Limits and Verification

Keep raw generations, prompts, seeds and edit logs for CPU Offload and Generation Latency; a model upgrade or terms change can invalidate old conclusions.

Related entries: [Local Batch Generation Pipeline](../project-local-batch-pipeline/) and [Lesson 2 · Model Installation, Weights, Quantisation and VRAM/Speed Trade-offs](../lab-l02-models-weights-quantisation/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::

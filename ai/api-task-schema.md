---
id: "api-task-schema"
site: "ai"
cat: "A"
title: "API 任务单"
title_en: "API Task Schema"
summary: "把一次生成写成可追踪任务：输入、鉴权、队列、重试、缓存、输出与权利。"
summary_en: "Record one generation as a tracked task: inputs, auth, queue, retries, cache, outputs and rights."
level: standard
tags: ["API", "任务单", "幂等", "缓存", "权利"]
tags_en: ["API", "task schema", "idempotency", "cache", "rights"]
alias: ["任务字段", "任务协议", "task schema"]
order: 284
links: []
instances: []
sources:
  - https://elevenlabs.io/docs/api-reference/music/compose
  - https://docs.stability.ai/api-reference/stable-audio/audio-to-audio.md
  - https://replicate.com/docs/topics/predictions/data-retention
updated: 2027-01-02
example_mode: "references"
example_basis: "本页给出 API 任务字段、状态机与重试规则的核对清单，须按当前接口文档与实测响应验证；普通曲目试听不能证明任务状态、幂等或数据处理方式，因此以接口说明、流程步骤与自绘图为证据。"
reviewed_on: 2026-11-29
next_review: 2027-05-28
freshness: current
source_level: B
content_type: article
---

::: zh
调用 API 不是把提示词发过去就结束。一个可维护的生成系统靠的是任务单：它让每次请求有身份、有输入哈希、有版本、有状态、有费用和可回退的输出。没有任务单，重试就是重复扣费，缓存会用错版本，失败也无法复盘。

## 图示：任务在流水线中的位置

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"请求经过输入、鉴权、队列和可替换的推理节点，再按策略重试并写入带版本键的缓存，随后导出音频或 MIDI；监控贯穿延迟、失败和用量。","alt_en":"Requests pass through input, authentication, a queue and a replaceable inference node, then policy-based retries and versioned caching before audio or MIDI export, with latency, failure and usage monitoring throughout.","caption":"自绘示意图：控制面留在本机，执行节点可按同一任务协议切换本地或远端。","caption_en":"Original diagram: keep the control plane local and switch execution nodes between local and remote under one task protocol.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 给任务唯一 ID，写清用途、负责人和所属项目；任务 ID 用于追踪与幂等，不承载秘密。
2. 写输入与参数：输入哈希、提示、模型标识与版本、关键参数、时长、格式、候选数。原始客户素材只保留引用与哈希，不写进日志。
3. 写输出与验收：导出规格、命名规则、目标目录、通过条件、权利状态和预算上限。
4. 定义状态机：已提交、排队中、运行中、成功、失败、已取消；每个状态写清进入条件与下一步。
5. 定重试与幂等：超时按次数与退避重试，限流遵守响应头中的等待提示，参数错误不重试；任务 ID 加输入哈希作为幂等键。
6. 定义缓存键：输入哈希、模型版本、参数、输出格式缺一不可；模型升级后不复用旧结果。
7. 加权利与脱敏字段：用途、地区、来源、声音同意、披露状态只写是、否或未知，未知阻断交付。
8. 用一次失败试跑验证：制造超时、限流和参数错误各一次，检查状态、费用与恢复路径。

## 字段清单：必填、选填与禁止

| 类别 | 字段 | 要点 |
|---|---|---|
| 身份 | 任务 ID、项目、用途、负责人、创建时间 | 可追踪，不含秘密 |
| 输入 | 输入哈希、提示、参考素材引用、模型标识与版本、参数 | 版本必须落字段；素材不直接写日志 |
| 输出 | 格式、采样率、声道、候选编号、目录、导出哈希 | 另机打开验证，不凭后缀判断 |
| 运行 | 状态、开始与结束时间、尝试次数、错误类别、耗时 | 失败记录含错误类别与下一步 |
| 预算 | 单价或积分、上限、已用额度、超时上限 | 金额与积分分账，不互相换算 |
| 权利 | 用途、地区、来源、声音同意、披露、核验日 | 是、否、未知三选一，未知阻断 |
| 禁止 | 密钥、完整客户音频、未脱敏响应、无限自由文本 | 只放环境变量或秘密管理器 |

字段顺序只影响阅读，不影响校验；缺字段的任务不进入队列。接口参数名与取值按当前文档核对，核验日 2026-11-29。

## 常见故障定位

| 症状 | 常见原因 | 排查与修正 |
|---|---|---|
| 同一任务被重复扣费 | 缺幂等键，超时后重新提交整份输入 | 用任务 ID 加输入哈希作幂等键，重试沿用同一任务 |
| 无限重试直到预算耗尽 | 未区分超时、限流与参数错误 | 分类处理：有限退避、遵守等待提示、业务错误不重试 |
| 模型升级后命中旧缓存 | 缓存键缺版本字段 | 把模型版本和参数纳入键，升级后重建基线 |
| 日志里出现密钥或客户音频 | 未设脱敏规则，直接打印请求与响应 | 密钥只放环境变量，素材保留引用与哈希 |
| 权利字段为空仍进入交付 | 未知被当成通过，或字段未设为必填 | 三选一必填，未知阻断，交付前复核 |

## 状态机、幂等与权利字段

状态只有六个：已提交、排队中、运行中、成功、失败、已取消。每次迁移写时间戳和原因；成功、失败、已取消是终态，终态之后只允许显式重开新任务，不能直接改状态。失败必须带错误类别，便于统计重试率与失败成本。

幂等键由任务 ID 与输入哈希组成，保证同一输入不会被重复执行与计费。缓存键再加模型版本、参数和格式，命中时区分完全相同的输出与仅复用元数据。权利字段沿用是、否、未知三选一，任何未知都在交付前阻断；数据保留、删除与处理地区按接口文档核对，核验日 2026-11-29。

## 相邻主题与互链

[API 与应用](../api-vs-app/)决定是否需要接口，[云端与本地模型](../cloud-vs-local-models/)决定执行节点，[模型横向对照](../ai-model-matrix/)提供候选比较；[批量生成与队列](../batch-generation-queue/)把单任务扩展到批处理，[版本管理](../versioning-ai-projects/)说明升级后的复测基线。任务单是这些页面的共同底座。
:::

::: en
Calling an API does not end when the prompt is sent. A maintainable generation system runs on a task schema: every request has an identity, an input hash, a version, a state, a cost and a reversible output. Without one, retries become duplicate charges, caches use the wrong version, and failures cannot be reviewed.

## Diagram: where a task sits in the pipeline

```image
{"src":"assets/images/api-local-pipeline.svg","alt":"请求经过输入、鉴权、队列和可替换的推理节点，再按策略重试并写入带版本键的缓存，随后导出音频或 MIDI；监控贯穿延迟、失败和用量。","alt_en":"Requests pass through input, authentication, a queue and a replaceable inference node, then policy-based retries and versioned caching before audio or MIDI export, with latency, failure and usage monitoring throughout.","caption":"自绘示意图：控制面留在本机，执行节点可按同一任务协议切换本地或远端。","caption_en":"Original diagram: keep the control plane local and switch execution nodes between local and remote under one task protocol.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Actionable steps: write a complete task schema

1. Give the task a unique ID and record purpose, owner and project; the ID tracks work and provides idempotency, never secrets.
2. Write inputs and settings: input hash, prompt, model identifier and version, key parameters, duration, format and candidate count. Keep raw client material as a reference and hash, not in logs.
3. Write outputs and acceptance: export specification, naming rule, target directory, pass condition, rights status and budget ceiling.
4. Define the state machine: submitted, queued, running, succeeded, failed and cancelled, with entry conditions and next actions for each.
5. Set retry and idempotency rules: bounded retries with backoff for timeouts, honour the wait hint in rate-limit responses, never retry invalid parameters; use task ID plus input hash as the idempotency key.
6. Define the cache key: input hash, model version, settings and output format, all required; never reuse stale results after an upgrade.
7. Add rights and redaction fields: purpose, territory, source, voice consent and disclosure accept only yes, no or unknown; unknown blocks delivery.
8. Validate with one failure run: cause one timeout, one rate limit and one parameter error, then check states, cost and recovery.

## Field checklist: required, optional, forbidden

| Category | Fields | Point |
|---|---|---|
| Identity | Task ID, project, purpose, owner, creation time | Traceable, no secrets |
| Input | Input hash, prompt, reference pointer, model identifier and version, settings | Version is mandatory; material stays out of logs |
| Output | Format, sample rate, channels, candidate number, directory, export hash | Open elsewhere; an extension proves nothing |
| Runtime | State, start and end time, attempts, error class, elapsed time | Failure records include class and next action |
| Budget | Unit price or credits, ceiling, spent allowance, timeout ceiling | Cash and credits separate, never converted |
| Rights | Purpose, territory, source, voice consent, disclosure, verification date | Yes, no or unknown only; unknown blocks delivery |
| Forbidden | Keys, full client audio, unredacted responses, unbounded free text | Keys belong in environment variables or a secret manager |

Field order affects reading, not validation; an incomplete task does not enter the queue. Parameter names and ranges follow current documentation at verification date 2026-11-29.

## Failure case and troubleshooting

| Symptom | Common cause | Check and fix |
|---|---|---|
| The same task is charged twice | No idempotency key; a timeout resubmits the whole input | Use task ID plus input hash and retry under the same task |
| Retries continue until the budget is gone | Timeouts, rate limits and parameter errors not distinguished | Classify: bounded backoff, honour wait hints, never retry business errors |
| An upgrade hits a stale cache | Cache key missing version | Include model version and settings in the key and rebuild the baseline |
| Keys or client audio appear in logs | No redaction rule; requests and responses printed directly | Keep keys in environment variables and material as references and hashes |
| A blank rights field still reaches delivery | Unknown treated as pass, or field not required | Make the three-way value mandatory, block on unknown, recheck before delivery |

## State machine, idempotency and rights fields

There are six states: submitted, queued, running, succeeded, failed and cancelled. Every transition records a timestamp and reason; succeeded, failed and cancelled are terminal, and leaving a terminal state requires an explicit new task. Failure always carries an error class so retry rate and failure cost can be measured.

The idempotency key is the task ID plus input hash, preventing the same input from being executed and charged twice. The cache key adds model version, settings and format, and a hit distinguishes an identical output from reused metadata. Rights fields accept yes, no or unknown only; any unknown blocks delivery. Data retention, deletion and processing regions follow the API documentation at verification date 2026-11-29.

## Related topics and cross-links

[API versus App](../api-vs-app/) decides whether an interface is needed, [cloud and local models](../cloud-vs-local-models/) chooses the execution node and the [model comparison matrix](../ai-model-matrix/) compares candidates. [Batch generation and queues](../batch-generation-queue/) scales one task to a batch, and [version management](../versioning-ai-projects/) covers the retest baseline after an upgrade. The task schema is the shared foundation beneath them.
:::

---
id: "ai-vendor-exit"
site: "ai"
cat: "A"
title: "退出与迁移"
title_en: "Leaving a Vendor"
summary: "能不能走，取决于手里有没有可重建的素材、提示与记录"
summary_en: "Whether you can leave depends on owning rebuildable assets, prompts and records."
level: standard
tags: ["迁移", "导出", "供应商锁定", "归档"]
tags_en: ["migration", "export", "vendor lock-in", "archiving"]
alias: ["退出供应商", "迁移", "vendor exit"]
order: 127
links: ["[[glossary:stems]]", "[[glossary:midi-protocol]]", "[[glossary:termination-right]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/
  - https://replicate.com/docs/
updated: 2027-01-02
example_mode: "references"
example_basis: "退出能力取决于实际导出、保存媒体并离开原平台重开的结果，需要导出清单、抽样校验与新服务重建记录作证据；MIDI 试听不能验证服务保留期、许可随订阅终止的条款或工程是否迁移成功。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题：账号还在时没人检查导出

把导出按钮当成可取回性，是最常见的误判。按钮存在不等于导出可用：分轨是不是干声、MIDI 有没有丢速度信息、文件名是否带版本，都要抽样验证。平台条款与保留期以官方文档为准，核验日 2026-11-28；关于哪类资产最难迁移的判断来自编辑实测与推断，不构成法律意见。

## 能带走什么

| 资产 | 常见导出 | 迁移后的状态 | 要提前做 |
|---|---|---|---|
| 成品音频 | WAV、MP3 | 可用，但难再改 | 保留无损版本与母带 |
| 分轨 | WAV，有时限 | 可重混 | 每月导出一次全部分轨 |
| MIDI 与乐谱 | MIDI、MusicXML | 可换音源重建 | 核对速度、调号、音高 |
| 歌词与提示 | 文本、CSV | 可改写，不能直接复用 | 自建提示库与版本号 |
| 种子与参数 | 少见于导出 | 通常绑定模型版本 | 记录模型名、版本、日期 |
| 工程元数据 | 项目文件、JSON | 常缺失 | 截图与字段清单 |

提示是自然语言，换模型后要重写，但结构、约束顺序和排除项可以照搬。种子只在同一模型同一版本内可复现，升级或换供应商后基本失效。歌词、段落标记与和弦进行比种子更耐迁移，应优先保存。

## 上手操作

1. 清点资产：成品、分轨、MIDI、歌词、提示、工程元数据。
2. 批量导出，保留无损格式与原始命名，附一份导出清单。
3. 校验：抽样对比时长、采样率、声道、峰值，并记录结果。
4. 在新服务重建三条代表性任务，比较返工量而非只比音质。
5. 双轨运行一个项目周期，再停旧账号。
6. 归档旧账号的条款版本与删除确认，写明核验日。

## 图示：何时该换路线

当精确事件控制、权利、隐私、实时稳定或真人表达优先时，传统工具或人工流程往往更可控。不用 AI 是一种生产决策，不是能力不足；迁移前先确认目标路线能满足硬门。

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"当精确事件控制、权利、隐私、实时稳定或真人表达优先时，应使用传统工具或人工流程。","alt_en":"Use conventional tools or human workflows when precise event control, rights, privacy, real-time stability or human expression takes priority.","caption":"自绘示意图：不用 AI 是选择更可控的生产方式。","caption_en":"Original diagram: choosing not to use AI can be the more controllable production decision.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 导出只给混合音频：把该服务当临时工具，按周期导出并保留无损母带。
- 分轨链接过期：改为每月导出一次本地副本，并记录导出日期。
- 种子换版本后失效：把歌词、和弦与段落标记作为主要可迁移资产保存。
- 许可随订阅终止：在停账号前核对条款并留档，必要时咨询专业人士；清单不构成法律保证。
- 迁移只比音质：改比返工量、可改性、文件完整性与导出权限。
- 没有删除确认：归档旧账号的条款版本与删除回执，写明核验日。

## 相关条目

进一步对照：[[glossary:stems]]、[[glossary:midi-protocol]]、[[glossary:termination-right]]。
:::

::: en
Nobody checks exports while the login still works. On moving day the archive turns out to hold only mixed audio, prompts are buried in chat history and stems were never downloaded. Exit capability is a signing-time question, not a reaction to a price rise. This page turns portable assets, migration steps and red flags into a checklist, grounded in platform documentation, actual export checks and an original diagram rather than a single audition.

## The problem: nobody checks exports while the login works

Treating an export button as retrievability is the common mistake. A button is not usable export: whether stems are dry, whether MIDI kept tempo, and whether filenames carry versions all need sampling checks. Platform terms and retention follow official documentation verified on 2026-11-28; which assets are hardest to move is editorial testing and inference, not legal advice.

## What actually travels

| Asset | Usual export | State after migration | Do this early |
|---|---|---|---|
| Finished audio | WAV, MP3 | Usable, hard to revise | Keep lossless masters |
| Stems | WAV, sometimes time-limited | Remixable | Export all stems monthly |
| MIDI and scores | MIDI, MusicXML | Rebuildable with new sounds | Verify tempo, key, pitches |
| Lyrics and prompts | Text, CSV | Rewritable, not reusable as-is | Keep a versioned prompt library |
| Seeds and settings | Rarely exported | Tied to a model version | Record model, version, date |
| Project metadata | Project files, JSON | Often missing | Screenshots and a field list |

Prompts are natural language, so they need rewriting for another model, but structure, constraint order and exclusions carry over. A seed reproduces only within one model version and usually dies on upgrade or migration. Lyrics, section tags and chord progressions survive better than seeds and deserve priority.

## Walkthrough

1. Inventory: masters, stems, MIDI, lyrics, prompts and project metadata.
2. Export in bulk, keeping lossless formats and original names, with an export list.
3. Verify by sampling duration, sample rate, channels and peaks, and record the result.
4. Rebuild three representative jobs in the new service and compare rework, not just sound.
5. Run both systems for one project cycle before closing the old account.
6. Archive the old terms version and deletion confirmation, with a verification date.

## Diagram: when to change route

When precise event control, rights, privacy, real-time stability or human expression takes priority, conventional tools or human workflows are usually more controllable. Choosing not to use AI is a production decision, not a lack of capability; confirm the target route passes the hard gates before moving.

```image
{"src":"assets/images/when-not-to-use-ai.svg","alt":"当精确事件控制、权利、隐私、实时稳定或真人表达优先时，应使用传统工具或人工流程。","alt_en":"Use conventional tools or human workflows when precise event control, rights, privacy, real-time stability or human expression takes priority.","caption":"自绘示意图：不用 AI 是选择更可控的生产方式。","caption_en":"Original diagram: choosing not to use AI can be the more controllable production decision.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: rebuilding three representative jobs

A project generated thirty candidates in an online service. Sampling after export found stems behind time-limited links, MIDI missing tempo marks and prompts only in chat history. The team turned prompts and lyrics into text and rebuilt three representative jobs: one instrumental, one with vocals and one with stems. The instrumental passed in two rounds, the vocal job needed a re-record, and the stem job could not be aligned.

| Job | Exported assets | Rebuild result | Conclusion |
|---|---|---|---|
| Instrumental | WAV plus prompt text | Passed in two rounds | Migratable |
| With vocals | WAV, no stems | Vocal re-record needed | Partly migratable |
| With stems | Expired links | Could not align | Not migratable |
| Terms snapshot | Screenshot plus date | Historical terms checkable | Must retain |

## Troubleshooting

- Mixed audio is the only export: treat the service as temporary and keep periodic lossless exports.
- Stem links expired: keep a local copy exported monthly and record the date.
- Seeds died after a version change: preserve lyrics, chords and section tags as the main portable assets.
- The licence ended with the subscription: check terms and archive before closing, and consult a professional where needed; this checklist is not legal advice.
- Migration compared only sound quality: compare rework, editability, file completeness and export access instead.
- No deletion confirmation: archive the old terms version and deletion receipt with a verification date.

### Related entries

See also: [[glossary:stems]], [[glossary:midi-protocol]], [[glossary:termination-right]].
:::

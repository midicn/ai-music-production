---
id: "music-model-leaderboards-2026-12"
site: "ai"
cat: "A"
title: "音乐模型榜单与选型指南（2026-12）"
title_en: "Music Model Leaderboards and Selection Guide (Dec 2026)"
summary: "四张榜单、可二次发布分数、10 模型 × 8 维能力矩阵与五步选型法。"
summary_en: "Four third-party leaderboards, republishable scores, a 10-model × 8-dimension capability matrix and a five-step model-selection guide."
level: "core"
tags: ["音乐模型", "榜单", "模型选型", "成本对比", "Artificial Analysis", "WildSongBench", "MusicJudge"]
tags_en: ["music models", "leaderboards", "model selection", "cost comparison", "Artificial Analysis", "WildSongBench", "MusicJudge"]
alias: ["音乐模型榜单", "音乐模型怎么选", "AI 音乐模型选型", "音乐模型成本对比"]
order: 285
links: ["[[glossary:licensing]]", "[[glossary:stems]]", "[[glossary:sync-license]]"]
instances: []
sources:
  - https://artificialanalysis.ai/music/leaderboard/vocals
  - https://artificialanalysis.ai/music/leaderboard/instrumental
  - https://artificialanalysis.ai/methodology/music
  - https://artificialanalysis.ai/terms-of-use
  - https://huggingface.co/datasets/m-a-p/WildSongBench
  - https://arxiv.org/abs/2609.33757
  - https://arxiv.org/abs/2612.11348
  - https://arxiv.org/abs/2505.10793
  - https://platform.mureka.ai/pricing
  - https://useapi.net/docs/articles/suno-api-alternative
  - https://www.versely.studio/blog/best-ai-music-api-2026
  - https://whizi.io/resources/suno-pricing/
  - https://ai.google.dev/gemini-api/docs/pricing
updated: "2026-12-29"
example_mode: "references"
example_basis: "本页把四张公开榜单（Artificial Analysis、WildSongBench、MusicJudge/GroovaScore、SongEval）与各家 2026-12 的公开标价放进同一张选型表：凡是转载的第三方分数都注明来源、版本与日期；成本折算用本机 2026-12-28 三引擎 30 首实测的首版通过率（11/30）作示例，并明示样本很小。"
---

::: zh
**2026-12-29 整理**：这一页做两件事。第一，找出能给音乐模型打分的第三方榜单，并分清哪些分数可以二次发布——Artificial Analysis 的盲听 Elo 榜只可引用名次、不能整表转载；WildSongBench 与 MusicJudge / GroovaScore 的分数可以带出处引用。第二，把榜单、许可、能力与价格放进同一张表，给出按「听感、咬字、控制力、成本」选模型的五步方案。先说结论：**榜单负责把候选缩到 3 个，许可是第一道硬门，成本按「每首可用曲」算，最后用你自己的 10 条提示词盲测拍板。**

## 先说结论

- **听感最强**（AA 盲听榜，截至 2026-12-29）：人声前三 Mureka V9.6（1166）、ACE Music v1（1155）、Suno v6（1148）；器乐前二 Suno v6（1145）与 Mureka V9.6（1144），只差 1 分，同一档。
- **可二次发布的分数**：WildSongBench 开权重第一是 YuE2（6.73；8 抽选优 6.96），但许可为 CC BY-NC 4.0，不能商用；官方表里可商用的开权重前排是 MiniMax Music 3（6.28）与 ACE-Step 1.5（6.01），ACE Music V1 Flash 自报 6.58。MusicJudge 专家评分把人声第一给 Suno V5.5（4.37），而不是更新的 V6（3.93）。
- **默认答案**：个人或小团队本地跑 → ACE-Step 1.5 XL Turbo（MIT）；中文咬字优先、年营收 < 50 万美元 → ACE Music V1 Flash；年营收 ≤ 2000 万美元、要平均 LCS 最高 → MiniMax Music 3；肯付费、要榜单最强 → Mureka V9.6 / ACE Music v1 / Suno v6。

## 能力矩阵：一张图看强项与短板

先看这张 10 个模型 × 8 个维度的能力矩阵：绿色是第一档强项，琥珀色是可用，玫红是明显短板；「—」只表示没有公开数据或不适用（不代表差）。点击图片可放大查看。

```image
{"src":"assets/images/model-strength-matrix.svg","alt":"音乐模型能力矩阵：Suno v6、Mureka V9.6、ACE Music v1、Lyria 3.5、Eleven Music v2.5、MiniMax Music 3、ACE Music V1 Flash、ACE-Step 1.5 XL Turbo、Stable Audio 3 L/M、YuE2 十个模型，在人声听感、器乐听感、整歌质量、提示遵循、咬字清晰、速度、可用曲成本、商用许可八个维度上的强/中/弱分档，以及每行的优势与短板。","alt_en":"Music model capability matrix: ten models — Suno v6, Mureka V9.6, ACE Music v1, Lyria 3.5, Eleven Music v2.5, MiniMax Music 3, ACE Music V1 Flash, ACE-Step 1.5 XL Turbo, Stable Audio 3 L/M and YuE2 — graded high/mid/low across eight dimensions: vocal listening, instrumental listening, song quality, prompt adherence, diction, speed, cost per usable song and commercial licence threshold, with each row's strengths and gaps.","caption":"自绘能力矩阵：10 个候选 × 8 个维度，绿 = 强、琥珀 = 中、玫红 = 弱，「—」= 无公开数据或不适用；数据与价格截至 2026-12-29。","caption_en":"Original capability matrix: 10 candidates × 8 dimensions; green = strong, amber = mid, rose = weak, — = no public data or not applicable; data and prices as of 29 Dec 2026.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1000,"height":880,"loading":"lazy"}
```

读图：
- **听感第一档**：Suno v6、Mureka V9.6 人声与器乐双强；短板在价格与 API——Suno 无公开 API、按下载计 $0.40–0.50/首；Mureka 的 WSB 咬字（PER 11.7%，Mureka 9 口径）偏弱、API 预付 $10 起。
- **本地三选一**：ACE-Step 1.5（MIT、24.4 s 最快，但 MusicJudge 专家听感最弱 2.95 / 2.42）；ACE Music V1 Flash（中文覆盖 0.967 最高、8 GB 显存，但只有厂商自报 WSB 分数）；MiniMax Music 3（平均 LCS 0.868 最高、咬字好，但 139.8 s 最慢、听感中游）。
- **专精与禁区**：Stable Audio 3 只做器乐（最长 6 分钟）；Eleven Music 支持段落、声线参考与局部重绘，但 $1.23/可用曲；Lyria 3.5 器乐专家前 3 且订阅便宜；YuE2 开权重 WSB 第一（6.73）但 CC BY-NC 4.0 仅非商用。
- **评级怎么来的**：每列独立分档（不是统一打分）。听感取 AA 名次与 MusicJudge 专家分；整歌质量取 WSB SongBench（强 ≥ 6.5，中 6.0–6.49）；提示遵循取 Q3O（强 ≥ 4.5）；咬字取 WSB PER（≤ 8% 为强，> 10.5% 为弱）或本机中文覆盖（≥ 0.93 为强）；速度只用本机实测（≤ 30 s 强、30–90 s 中、> 90 s 弱，未测为 —）；成本按最低官方订阅/API 折算 × 2.7 次重抽（Suno 按下载首，本地只算电费、不含硬件；≤ $0.10 强、$0.10–0.60 中、> $0.60 弱）；许可以 MIT 零门槛为强、付费可商用或营收门槛为中、仅非商用为弱。「—」只表示没有公开数据或不适用，不代表差。

## 第三方榜单地图：谁在测、测什么、能不能转载

| 榜单 | 谁做的 · 更新 | 怎么测 | 能否二次发布 |
|---|---|---|---|
| **Artificial Analysis Music Arena**（AA-Music-Vocal v1.1 / Instrumental board） | Artificial Analysis（独立第三方）· 2026-12 | 付费评审盲听两两选优，拟合 Bradley-Terry Elo；约 500 提示、17 流派、模型自写词、-16 LUFS；人声 16 / 器乐 21 个模型 | **不可整表转载**：条款 §2.1 / §2.2 仅限个人非商业、禁止复制与批量抓取；本页只引名次并链回官网 |
| **WildSongBench**（WSB） | m-a-p / YuE2 团队 · 2026-09-12 | 192 条中英整歌提示；SongBench、Q3O、MuQ-MuLan、AllMusicCaps、PER；17 个系统（10 开权重 + 7 闭源），各家用各自候选协议 | **可引用、可复现**：HF 公开提示、种子与评分脚本；引用 arXiv:2609.33757 |
| **MusicJudge / GroovaScore** | inclusionAI · 2026-12 | 10,532 首（5,335 人类 + 5,197 AI）；175 位评审 + 专家仲裁；评 13 个人声（各 32 首）与 6 个器乐系统（各 48 首） | **可引用**：论文与模型卡公开，转载数值注出处；不搬数据集 |
| **SongEval** | ASLP-lab 等 · 2025 | 2,399 首整歌（约 140 小时、中英、9 流派）；16 位专业评审；5 维审美；多篇论文共用的数据集与自动指标 | 数据集 **CC BY-NC-SA 3.0**；本页只引用论文与数字 |

读法补充：

- **AA 的 Elo 越高越受偏好**（附 95% 置信区间），以 MiniMax Music 3.0 固定 1000 为锚点；每条提示 1 首、成曲约 2–4 分钟，人声榜由模型自己写歌词，统一对齐到 -16 LUFS。它测的是「听感偏好」，不测咬字正确率、分轨、MIDI、许可和价格，只能当第一层筛选。
- **WSB 五项指标**：SongBench（7 个质量维度均值，1–10）、Q3O（Qwen3-Omni 评提示遵循度，0–5）、MuQ-MuLan、AllMusicCaps（音文相似度）、PER（音素错误率，越低越好）；越高越好，PER 越低越好。各系统沿用各自候选筛选协议，**不是同算力对比**。
- **MusicJudge**：专家评分 1–5；GroovaScore 是自动预测分；同表附 SongBench、SongEval 对照。**SongEval** 的五项 1–5 分：整体连贯、记忆度、人声呼吸与乐句自然度、结构清晰度、整体音乐性。
- Crafiq、The AI Rankings 等聚合站只是转述 AA 的 Elo 与各家价格，不是独立测试机构；引用它们的表同样受 AA 条款约束。

## 可以拿来就用的分数

### WildSongBench：整歌质量 + 提示遵循 + 咬字（更新至 2026-09-12）

| 系统 | SongBench ↑ | Q3O ↑ | MuQ-MuLan ↑ | AllMusicCaps ↑ | PER ↓ |
|---|---:|---:|---:|---:|---:|
| YuE2 · 开权重 | 6.73 | 4.68 | 0.507 | 0.405 | 8.44% |
| YuE2（8 抽选优）· 开权重 | 6.96 | 4.70 | 0.505 | 0.398 | 9.79% |
| Mureka 9 · 闭源 | 6.94 | 4.64 | 0.439 | 0.410 | 11.69% |
| Suno v5 · 闭源 | 6.87 | 4.59 | 0.543 | 0.435 | 8.10% |
| Suno v5.5 · 闭源 | 6.71 | 4.59 | 0.509 | 0.392 | 5.96% |
| Suno v4.5 · 闭源 | 6.70 | 4.41 | 0.502 | 0.387 | 5.80% |
| Suno v6 · 闭源 | 6.56 | 4.63 | 0.492 | 0.430 | 7.58% |
| Suno v6（Wild）· 闭源 | 6.42 | 4.59 | 0.500 | 0.432 | 7.45% |
| LeVo 2 · 开权重 | 6.32 | 3.95 | 0.354 | 0.268 | 26.12% |
| MiniMax Music 2.6 · 闭源 | 6.32 | 4.57 | 0.425 | 0.367 | 24.55% |
| MiniMax Music 3 · 开权重 | 6.28 | 4.44 | 0.393 | 0.361 | 6.27% |
| HeartMuLa · 开权重 | 6.25 | 3.49 | 0.382 | 0.279 | 10.71% |
| Muse · 开权重 | 6.03 | 4.40 | 0.394 | 0.347 | 33.42% |
| ACE-Step 1.5 · 开权重 | 6.01 | 4.58 | 0.437 | 0.387 | 7.46% |
| DiffRhythm 2 · 开权重 | 5.24 | 4.09 | 0.378 | 0.325 | 18.41% |
| YuE 1 · 开权重 | 4.92 | 3.73 | 0.262 | 0.288 | 36.38% |
| SongBloom · 开权重 | 4.24 | 3.03 | 0.270 | 0.193 | 19.19% |

注 1：ACE Music 于 2026-12 自报 V1 Flash 的 WSB 成绩——SongBench 6.58、Q3O 4.79、MuQ-MuLan 0.449、AllMusicCaps 0.433、PER 9.49%；它不在上表 17 个系统内，口径与日期不同，未并入。ACE Music 官方称其综合指数 83.28 为开权重最高（仅次于 Mureka 9 的 83.94，WSB 口径）。

注 2：读表要点——
- SongBench 前五：YuE2 两档、Mureka 9、Suno v5、Suno v5.5；官方表内可商用的开权重最高是 MiniMax Music 3（6.28），其次是 ACE-Step 1.5（6.01）。
- 咬字看 PER（越低越好）：Suno v4.5 5.80%、Suno v5.5 5.96% 最好；开权重里 MiniMax Music 3 6.27%、ACE-Step 1.5 7.46% 都优于 YuE2 的 8.44%。
- 提示遵循看 Q3O：YuE2（4.68；8 抽选优 4.70）、Mureka 9（4.64）、Suno v6（4.63）居前，ACE-Step 1.5（4.58）接近 Suno v6。

### MusicJudge / GroovaScore：专家听感 vs 自动指标（2026-12）

人声组（13 个系统，每个 32 首）：

| 排名 | 系统 | 专家评分 ↑ | GroovaScore ↑ | SongBench ↑ | SongEval ↑ |
|---:|---|---:|---:|---:|---:|
| 1 | Suno V5.5 · 闭源 | 4.37 | 3.61 | 6.47 | 4.33 |
| 2 | Suno V6 · 闭源 | 3.93 | 3.52 | 6.28 | 4.34 |
| 3 | Mureka V9.5 · 闭源 | 3.89 | 3.75 | 6.41 | 4.30 |
| 4 | Lyria 3.5 · 闭源 | 3.71 | 3.45 | 6.51 | 4.33 |
| 5 | Lyria 3 Pro · 闭源 | 3.69 | 3.57 | 6.67 | 4.41 |
| 6 | MiniMax V2.6 · 闭源 | 3.55 | 3.44 | 6.19 | 4.12 |
| 7 | StepAudio 3 Music · 闭源 | 3.53 | 3.42 | 6.58 | 4.38 |
| 8 | MiniMax-Music 3 · 开权重 | 3.48 | 3.37 | 5.93 | 4.15 |
| 9 | HappyShrimp 1.0 · 闭源 | 3.45 | 3.32 | 6.23 | 4.54 |
| 10 | YuE2 · 开权重 | 3.35 | 3.38 | 6.32 | 4.27 |
| 11 | ACE-Step 1.5 · 开权重 | 2.95 | 2.71 | 5.83 | 3.72 |
| 12 | LeVo 2 · 开权重 | 2.58 | 2.45 | 5.52 | 3.65 |
| 13 | DiffRhythm 2 · 开权重 | 2.52 | 2.16 | 5.11 | 3.58 |

器乐组（6 个系统，每个 48 首）：

| 排名 | 系统 | 专家评分 ↑ | GroovaScore ↑ |
|---:|---|---:|---:|
| 1 | Mureka V9.5 | 4.17 | 3.91 |
| 2 | Suno V6 | 3.92 | 3.79 |
| 3 | Lyria 3 Pro | 3.90 | 3.77 |
| 4 | Stable Audio 3 Medium | 3.02 | 3.10 |
| 5 | MiniMax V2.5 | 2.92 | 3.12 |
| 6 | ACE-Step 1.5 | 2.42 | 2.52 |

读表要点：
- 人声专家前五：Suno V5.5 4.37、Suno V6 3.93、Mureka V9.5 3.89、Lyria 3.5 3.71、Lyria 3 Pro 3.69；开权重最高是 MiniMax-Music 3 3.48（第 8），其后是 YuE2 3.35（第 10）、ACE-Step 1.5 2.95（第 11）。
- 器乐专家前三：Mureka V9.5 4.17、Suno V6 3.92、Lyria 3 Pro 3.90；Stable Audio 3 Medium 3.02 排第 4，ACE-Step 1.5 2.42 第 6。
- 自动指标并不总跟人走：论文指出 StepAudio 3 Music 在 SongBench 排第 2、专家只排第 7；HappyShrimp 1.0 在 SongEval 排第 1、专家排第 9。**自动分只用来筛候选，最终听感靠人耳。**

### Artificial Analysis：只引名次，不整表转载

- 人声榜（AA-Music-Vocal v1.1，16 个模型）：Mureka V9.6 以 1166 居首，ACE Music v1 1155 第二，Suno v6 1148 第三，Suno v6-mini 1139 第四；MiniMax Music 3.0 以 1000 作固定锚点。完整名次与分流派分数见官网。
- 器乐榜（Instrumental 榜，21 个模型）：Suno v6 1145 第一，Mureka V9.6 1144 第二（差 1 分），Suno v6-mini 1110 第三；Stable Audio 3 Large 1007 排第 11（开权重器乐最高），Stable Audio 3 Medium 989，MusicGen 861 垫底。

## 能力 × 成本：一张表（2026-12-29 标价）

| 模型 | AA 听感（人声 / 器乐） | 官方 API（每首） | 订阅折算（每首） | 门槛与限制 |
|---|---|---|---|---|
| Mureka V9.6 | 1166 / 1144 | $0.15（自备词）· $0.50（只给提示词） | Premier $30 → $0.0225 | 预付 $10 起（1 并发）；高并发预付 $1,000 |
| ACE Music v1 | 1155 / — | $0.12（预付） | Creator $9.90 → $0.02 | 免费 4 首/天（非商用） |
| Suno v6 | 1148 / 1145 | 无公开 API（仅受邀 beta） | Pro $10 → $0.50/下载首 | 月下载 Pro 20 / Premier 60 首；免费档不可商用 |
| Lyria 3.5 | 1054 / 1069 | $0.08（Lyria 4 为 $0.10） | Starter $8 → $0.013 | 编辑另计（Lyria 4 $0.10/次） |
| Eleven Music v2.5 | 1020 / 1000 | $0.15/分钟（≈ $0.45/首） | 见官网订阅档 | 段落、声线参考、局部重绘 |
| MiniMax Music 3.0 | 1000 / 1000（锚点） | $0.15（新用户停售） | Audio Pro $99 → $0.01 | 2026-08-20 起 API 停售；可本地跑 |
| Stable Audio 3 L / M | — / 1007、989 | $0.26/次（≤ 6 分钟） | Solo $12/月起 | 只做纯器乐 |
| TemPolor v4.9 | — | $0.04/次（预付 $100 起） | Ultra $29.99 | 未上 AA 榜；约 300 首/天上限 |

订阅折算按「用满套餐价 ÷ 当月可生成首数」：Mureka Premier $30 → 1,333 首（$0.0225），Pro $10 → 333 首（$0.03）；ACE Creator $9.90 → 500 首（$0.02），Artist 年付 $16.58 → 1,250 首（$0.013）；Suno Pro 年付 $8 → $0.40/下载首、Premier 年付 $24 → $0.40（月付 $10 / $30 均为 $0.50），Platinum 120 首/月；Lyria Flow Music Member $64 → 6,000 首（$0.011，年付 $48 → $0.008）；MiniMax Audio Pro $99 → 10,000 首（$0.01）；Stable Audio Solo $12/月含 660 积分；Eleven Music 3 分钟 ≈ $0.45；TemPolor Ultra 约 300 首/天上限。

**把重抽算进成本：每首可用曲成本 = 标价 × 平均尝试次数。** 本机 10 首同词实测（2026-12-28）里，首版 30 首只有 11 首第一遍过筛，其余 19 首换种子重抽，相当于每首可用曲平均生成约 2.7 次。按 2.7 倍折算上表 API 价：Lyria 3.5 $0.08 → 约 $0.22；ACE Music v1 $0.12 → 约 $0.33；Mureka V9.6（自备歌词）$0.15 → 约 $0.41；Eleven Music（3 分钟）$0.45 → 约 $1.23。订阅档：MiniMax Audio Pro $0.01 → 约 $0.03，ACE Creator $0.02 → 约 $0.05，Mureka Premier $0.0225 → 约 $0.06。Suno 的积分按生成算只有 $0.012–0.02/首，但按下载（20–120 首/月）算 $0.40–0.50/首，重抽也绕不开下载上限。**注意：10 首中文民谣、单机样本很小，2.7 倍只用来留预算余量，不是行业常数。**

## 本地引擎：许可与实测

| 引擎 | 许可 / 免费商用条件 | WSB SongBench | 本机 10 首同词（覆盖 / LCS / 单首） |
|---|---|---|---|
| ACE-Step 1.5 XL Turbo | MIT，无门槛 | 6.01 | 0.930 / 0.837 / 24.4 s |
| ACE Music V1 Flash | 营收 < $50 万；公开产品显示 ACE Music 并链接；不得对外提供生成服务 | 6.58（自报） | 0.967 / 0.861 / 36.8 s |
| MiniMax Music 3 | 年营收 ≤ $2000 万；显示 MiniMax-Music3；标 AI 生成 | 6.28 | 0.953 / 0.868 / 139.8 s |
| Stable Audio 3 Medium | 年营收 < $100 万 | —（器乐） | — |
| YuE2-3B | CC BY-NC 4.0，仅非商用 | 6.73（8 抽 6.96） | —（案例长歌 111.44 s） |

- 一句话：ACE-Step 1.5 零门槛、最快；ACE Music V1 Flash 咬字覆盖最高、8 GB 显存可跑；MiniMax Music 3 平均 LCS 最高、成曲约 113 s；Stable Audio 3 只做器乐（≤ 6 分钟）；YuE2 是开权重 WSB 最高（6.73；8 抽选优 6.96），但只做非商用长歌。
- 本地只付电费与硬件：按 150–200 W、¥0.6/度估算，24.4 s 一首约 ¥0.0008–0.001，139.8 s 一首约 ¥0.005；真正的成本是显卡和你的时间。

## 五步选型法

```image
{"src":"assets/images/model-select-5steps.svg","alt":"从榜单到选型的五步示意图：四张第三方榜单（Artificial Analysis、WildSongBench、MusicJudge / GroovaScore、SongEval），再经许可硬门、交付物、第三方分数、可用曲成本、自己的盲测五步，落到本地默认 ACE-Step 1.5 XL Turbo、ACE Music V1 Flash、MiniMax Music 3 与云端榜首 Mureka V9.6、ACE Music v1、Suno v6。","alt_en":"Five steps from leaderboards to a choice: four third-party leaderboards (Artificial Analysis, WildSongBench, MusicJudge / GroovaScore, SongEval), then licence gate, deliverable, third-party scores, usable-song cost and your own blind test, landing on local defaults ACE-Step 1.5 XL Turbo, ACE Music V1 Flash and MiniMax Music 3, and cloud leaders Mureka V9.6, ACE Music v1 and Suno v6.","caption":"自绘示意图：四张第三方榜单与五步选型法，数字与价格截至 2026-12-29。","caption_en":"Original diagram: four third-party leaderboards and the five-step selection method; numbers and prices as of 29 Dec 2026.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

- **第 1 步 · 先过许可硬门**：零门槛 → ACE-Step 1.5 XL Turbo（MIT）；年营收 < 50 万美元 → ACE Music V1 Flash；年营收 < 100 万美元、只要器乐 → Stable Audio 3；年营收 ≤ 2000 万美元 → MiniMax Music 3；CC BY-NC 的 YuE2 只做非商用；闭源模型核对订阅与 API 的商用条款（例如 Suno 免费档不可商用）。
- **第 2 步 · 写清交付物**：人声歌还是纯器乐？中文还是英文？成曲多长？要不要分轨（stems）、MIDI 或乐谱？要不要 API 批量？要不要本地与隐私？把答案当筛子。
- **第 3 步 · 用第三方榜单缩候选**：听感看 AA；整歌质量与提示遵循看 WSB 的 SongBench / Q3O；咬字看 WSB 的 PER 与本机 ASR 覆盖；编曲审美看 MusicJudge 专家分。记住 MusicJudge 的提醒：自动指标会与专家分歧，只能当参考。
- **第 4 步 · 算成本**：先算「标价 × 平均尝试次数」的可用曲成本，再看封顶（Suno 的下载数、API 的并发档位与预付门槛）。跑量大、预算敏感 → 订阅折算最低的 MiniMax Audio Pro（$0.01/首）、Lyria Flow Member（$0.011/首，年付 $0.008）、ACE Creator（$0.02/首）、Mureka Premier（$0.0225/首）。
- **第 5 步 · 用自己的 10 条提示词盲测**：同一批歌词、同一风格提示，每个候选 1–2 首；隐藏模型名做 A/B 盲听；再用 ASR 记录覆盖与开口时间。留下 2 个：1 个首选、1 个备选。

## 按场景的直接答案

| 你的情况 | 先选 | 备选 / 省钱方案 | 依据 |
|---|---|---|---|
| 个人或小团队，零门槛，本地 24 GB | ACE-Step 1.5 XL Turbo | ACE Music V1 Flash | MIT；24.4 s/首；覆盖 0.930 |
| 中文咬字优先，年营收 < $50 万 | ACE Music V1 Flash | ACE-Step 1.5 XL Turbo | 覆盖 0.967；带标记 3/10 |
| 年营收 ≤ $2000 万，本地要平均 LCS 最高 | MiniMax Music 3 | ACE Music V1 Flash | 平均 LCS 0.868；成曲 112.8 s |
| 要榜单听感最强，肯付费 | 人声：Mureka V9.6 / ACE Music v1 / Suno v6；器乐：Suno v6 / Mureka V9.6 | Mureka Premier $0.0225/首；ACE Creator $0.02/首 | AA 盲听榜 2026-12 |
| 要 API 批量接入 | ACE Music v1 $0.12；Lyria 3.5 $0.08；Mureka V9.6 $0.15 | Lyria 4 $0.10（可编辑） | 官网标价 2026-12 |
| 只做纯器乐 | 在线 Suno v6 / Mureka V9.6；本地 Stable Audio 3 Medium | Lyria 3 Pro / 3.5 | AA 器乐榜 + 许可 |
| 要分轨、MIDI 或乐谱 | Mureka Premier；ACE Music Creator / Artist；Suno Premier 含 Suno Studio | — | 官方订阅页 2026-12 |
| 非商用，要 110 秒级长歌 | YuE2-3B | — | WSB 6.73；CC BY-NC 4.0 |
| 最省钱跑量（订阅） | MiniMax Audio Pro $0.01/首 | Lyria Flow Member $0.011；ACE Creator $0.02；Mureka Premier $0.0225 | 用满套餐折算 |

## 口径、限制与复用声明

- 第三方数字来自公开网页与论文，抓取日 2026-12-29；我们只做整理与换算，不修改原分；榜单更新后分数会变。
- **Artificial Analysis**：按官网使用条款（2026-09-15 修订）§2.1 / §2.2，仅限个人非商业使用，不得复制、转载或批量抓取；本页只引用名次与少量分数并链回官网，要看全表请直接去官网。
- **WildSongBench**：来自 Hugging Face 数据集卡片（结果更新 2026-09-12），数据集与评分脚本公开；引用请注明 YuE2 论文（arXiv:2609.33757）。
- **MusicJudge / GroovaScore**：数字来自 arXiv:2612.11348 的图 1 与表 3（四舍五入到两位小数）；**SongEval** 为 ASLP-lab 的基准与数据集（arXiv:2505.10793，CC BY-NC-SA 3.0，仅引用，不再分发）。
- **价格与许可**：来自各官网与 2026-12-23 至 12-29 的公开汇总；折算价只算「用满套餐」的生成成本，不含税费与失败请求；许可摘要不是法律意见，商用前对照官方原文。
- 站内延伸：[本地 AI 音乐模型横评（2026-12）](../local-music-model-bench-2026-12/)、[模型横向对照](../ai-model-matrix/)、[本地实战管线](../pipeline/index/)。
:::

::: en
**Compiled 29 Dec 2026.** This page does two things. First, it finds the third-party leaderboards that score music models and separates the scores we may republish: Artificial Analysis's blind-listening Elo ranks may only be cited by rank with a link, not copied as a table, while the WildSongBench and MusicJudge / GroovaScore tables may be quoted with attribution. Second, it puts leaderboards, licences, capabilities and prices into one frame and gives a five-step way to choose a model by listening, diction, control and cost. Verdict first: **leaderboards shortlist three candidates, the licence is the hard gate, cost is counted per usable song, and your own ten prompts make the final call.**

## Verdict first

- **Best listened-to** (AA blind arena, as of 29 Dec 2026): vocal top three Mureka V9.6 (1166), ACE Music v1 (1155), Suno v6 (1148); instrumental top two Suno v6 (1145) and Mureka V9.6 (1144) — one point apart, the same tier.
- **Scores we may republish**: the top open-weights entry in WildSongBench is YuE2 (6.73; best-of-8 6.96), but it is CC BY-NC 4.0 and not for commercial use. Among commercially usable open weights on the official table, MiniMax Music 3 (6.28) and ACE-Step 1.5 (6.01) lead, with ACE Music V1 Flash self-reporting 6.58. MusicJudge experts put Suno V5.5 first on vocals (4.37), not the newer V6 (3.93).
- **Default answers**: local on a personal or small-team machine → ACE-Step 1.5 XL Turbo (MIT); steady Chinese diction under US$500k revenue → ACE Music V1 Flash; revenue up to US$20M and top mean LCS → MiniMax Music 3; paying for the very top of the board → Mureka V9.6 / ACE Music v1 / Suno v6.

## Ability matrix: strengths and gaps in one picture

Start with the matrix: 10 models × 8 dimensions. Green marks a top-tier strength, amber is usable, rose is a clear gap; "—" only means no public data or not applicable (not bad). Click the image to enlarge it.

```image
{"src":"assets/images/model-strength-matrix-en.svg","alt":"Music model capability matrix (English): ten models graded high/mid/low across eight dimensions — vocal listening, instrumental listening, song quality, prompt adherence, diction, speed, cost per usable song and commercial licence threshold — with each row's strengths and gaps.","alt_en":"Music model capability matrix (English): ten models graded high/mid/low across eight dimensions — vocal listening, instrumental listening, song quality, prompt adherence, diction, speed, cost per usable song and commercial licence threshold — with each row's strengths and gaps.","caption":"Original capability matrix: 10 candidates × 8 dimensions; green = strong, amber = mid, rose = weak; data and prices as of 29 Dec 2026.","caption_en":"Original capability matrix: 10 candidates × 8 dimensions; green = strong, amber = mid, rose = weak; data and prices as of 29 Dec 2026.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1000,"height":880,"loading":"lazy"}
```

How to read it:
- **Top-tier listening**: Suno v6 and Mureka V9.6 lead both vocals and instrumental; the gaps are price and API — Suno has no public API and charges $0.40–0.50 per downloaded song, while Mureka's WSB diction (PER 11.7%, Mureka 9 figures) is weak and its API starts with a $10 prepaid top-up.
- **The local three**: ACE-Step 1.5 (MIT, fastest at 24.4 s, but the weakest MusicJudge expert scores at 2.95 / 2.42); ACE Music V1 Flash (top Chinese coverage 0.967 on 8 GB VRAM, but only vendor self-reported WSB scores); MiniMax Music 3 (best mean LCS 0.868 and good diction, but slowest at 139.8 s with mid listening scores).
- **Specialists and no-go areas**: Stable Audio 3 is instrumental only (up to 6 minutes); Eleven Music offers sections, voice reference and inpainting but costs $1.23 per usable song; Lyria 3.5 is top-3 instrumental with cheap plans; YuE2 tops open weights on WSB (6.73) but CC BY-NC 4.0 makes it non-commercial only.
- **How the grades are set**: each column uses its own scale, not one score. Listening uses AA ranks and MusicJudge expert scores; song quality uses WSB SongBench (high ≥ 6.5, mid 6.0–6.49); prompt adherence uses Q3O (high ≥ 4.5); diction uses WSB PER (≤ 8% high, > 10.5% low) or our local Chinese coverage (≥ 0.93 high); speed is our local ten-song run only (≤ 30 s high, 30–90 s mid, > 90 s low, unmeasured —); cost is the cheapest official plan/API × 2.7 rerolls (Suno per downloaded song; local power only, no hardware; ≤ $0.10 high, $0.10–0.60 mid, > $0.60 low); licence is high for MIT with no threshold, mid for paid commercial use or a revenue threshold, low for non-commercial only. "—" means no public data or not applicable, not bad.

## Third-party leaderboard map: who tests what, and what may be reused

| Leaderboard | Who · updated | How it tests | May we republish? |
|---|---|---|---|
| **Artificial Analysis Music Arena** (AA-Music-Vocal v1.1 / Instrumental board) | Artificial Analysis (independent) · Dec 2026 | Paid panellists pick the better of two blind songs; Bradley-Terry Elo; ~500 prompts, 17 genres, model-written lyrics, -16 LUFS; 16 vocal / 21 instrumental models | **No full-table copy**: terms §2.1/§2.2, personal non-commercial use only, no copying or bulk scraping; this page quotes ranks and links back |
| **WildSongBench** (WSB) | m-a-p / YuE2 team · 12 Sep 2026 | 192 Chinese + English full-song prompts; SongBench, Q3O, MuQ-MuLan, AllMusicCaps, PER; 17 systems (10 open + 7 closed), each with its own candidate protocol | **Citable and reproducible**: prompts, seeds and scoring scripts public on Hugging Face; cite arXiv:2609.33757 |
| **MusicJudge / GroovaScore** | inclusionAI · Dec 2026 | 10,532 tracks (5,335 human + 5,197 AI); 175 raters plus expert adjudication; 13 vocal systems (32 songs each) and 6 instrumental (48 each) | **Citable**: paper and model card public; quote with attribution, no dataset re-host |
| **SongEval** | ASLP-lab et al. · 2025 | 2,399 full songs (~140 h, Chinese + English, 9 genres); 16 professional raters; 5 aesthetic axes; shared dataset and automatic metric | Dataset **CC BY-NC-SA 3.0**; this page quotes the paper and figures only |

How to read the details:

- **AA: higher Elo means more preferred** (with 95% confidence intervals), anchored at MiniMax Music 3.0 = 1000; one song per prompt, 2–4 minutes, the model writes its own lyrics on the vocal board, loudness aligned to -16 LUFS. It measures listening preference, not lyric accuracy, stems, MIDI, licence or price, so it is only the first filter.
- **WSB's five metrics**: SongBench (mean of 7 quality dimensions, 1–10), Q3O (Qwen3-Omni prompt adherence, 0–5), MuQ-MuLan, AllMusicCaps (audio-text similarity), PER (phoneme error rate, lower is better). Each system keeps its own candidate-selection protocol; **not a matched-compute comparison**.
- **MusicJudge**: expert rating 1–5; GroovaScore is an automatic predictor; SongBench and SongEval are shown alongside. **SongEval**'s five 1–5 axes: overall coherence, memorability, vocal breath and phrasing naturalness, structural clarity, overall musicality.
- Aggregators such as Crafiq and The AI Rankings merely relay AA's Elo and vendor prices; they are not independent testers, and reproducing their tables is still bound by AA's terms.

## Scores you can quote

### WildSongBench: song quality + prompt adherence + diction (updated 12 Sep 2026)

| System | SongBench ↑ | Q3O ↑ | MuQ-MuLan ↑ | AllMusicCaps ↑ | PER ↓ |
|---|---:|---:|---:|---:|---:|
| YuE2 · open weights | 6.73 | 4.68 | 0.507 | 0.405 | 8.44% |
| YuE2 (best-of-8) · open weights | 6.96 | 4.70 | 0.505 | 0.398 | 9.79% |
| Mureka 9 · proprietary | 6.94 | 4.64 | 0.439 | 0.410 | 11.69% |
| Suno v5 · proprietary | 6.87 | 4.59 | 0.543 | 0.435 | 8.10% |
| Suno v5.5 · proprietary | 6.71 | 4.59 | 0.509 | 0.392 | 5.96% |
| Suno v4.5 · proprietary | 6.70 | 4.41 | 0.502 | 0.387 | 5.80% |
| Suno v6 · proprietary | 6.56 | 4.63 | 0.492 | 0.430 | 7.58% |
| Suno v6 (Wild) · proprietary | 6.42 | 4.59 | 0.500 | 0.432 | 7.45% |
| LeVo 2 · open weights | 6.32 | 3.95 | 0.354 | 0.268 | 26.12% |
| MiniMax Music 2.6 · proprietary | 6.32 | 4.57 | 0.425 | 0.367 | 24.55% |
| MiniMax Music 3 · open weights | 6.28 | 4.44 | 0.393 | 0.361 | 6.27% |
| HeartMuLa · open weights | 6.25 | 3.49 | 0.382 | 0.279 | 10.71% |
| Muse · open weights | 6.03 | 4.40 | 0.394 | 0.347 | 33.42% |
| ACE-Step 1.5 · open weights | 6.01 | 4.58 | 0.437 | 0.387 | 7.46% |
| DiffRhythm 2 · open weights | 5.24 | 4.09 | 0.378 | 0.325 | 18.41% |
| YuE 1 · open weights | 4.92 | 3.73 | 0.262 | 0.288 | 36.38% |
| SongBloom · open weights | 4.24 | 3.03 | 0.270 | 0.193 | 19.19% |

Note 1: ACE Music self-reported WSB results for V1 Flash in Dec 2026 — SongBench 6.58, Q3O 4.79, MuQ-MuLan 0.449, AllMusicCaps 0.433, PER 9.49%. It is not among the 17 systems above and uses a different date and protocol, so it is not merged in. ACE Music says its composite index of 83.28 is the highest among open weights, second only to Mureka 9 at 83.94 on the WSB scale.

Note 2: how to read it —
- SongBench top five: the two YuE2 rows, Mureka 9, Suno v5, Suno v5.5. Among commercially usable open weights on the official table, MiniMax Music 3 (6.28) leads, then ACE-Step 1.5 (6.01).
- Diction is PER (lower is better): Suno v4.5 5.80% and Suno v5.5 5.96% lead; open weights MiniMax Music 3 6.27% and ACE-Step 1.5 7.46% both beat YuE2 at 8.44%.
- Prompt adherence is Q3O: YuE2 (4.68; best-of-8 4.70), Mureka 9 (4.64) and Suno v6 (4.63) lead, with ACE-Step 1.5 (4.58) close to Suno v6.

### MusicJudge / GroovaScore: expert listening vs automatic metrics (Dec 2026)

Vocal group (13 systems, 32 songs each):

| Rank | System | Expert ↑ | GroovaScore ↑ | SongBench ↑ | SongEval ↑ |
|---:|---|---:|---:|---:|---:|
| 1 | Suno V5.5 · closed | 4.37 | 3.61 | 6.47 | 4.33 |
| 2 | Suno V6 · closed | 3.93 | 3.52 | 6.28 | 4.34 |
| 3 | Mureka V9.5 · closed | 3.89 | 3.75 | 6.41 | 4.30 |
| 4 | Lyria 3.5 · closed | 3.71 | 3.45 | 6.51 | 4.33 |
| 5 | Lyria 3 Pro · closed | 3.69 | 3.57 | 6.67 | 4.41 |
| 6 | MiniMax V2.6 · closed | 3.55 | 3.44 | 6.19 | 4.12 |
| 7 | StepAudio 3 Music · closed | 3.53 | 3.42 | 6.58 | 4.38 |
| 8 | MiniMax-Music 3 · open | 3.48 | 3.37 | 5.93 | 4.15 |
| 9 | HappyShrimp 1.0 · closed | 3.45 | 3.32 | 6.23 | 4.54 |
| 10 | YuE2 · open | 3.35 | 3.38 | 6.32 | 4.27 |
| 11 | ACE-Step 1.5 · open | 2.95 | 2.71 | 5.83 | 3.72 |
| 12 | LeVo 2 · open | 2.58 | 2.45 | 5.52 | 3.65 |
| 13 | DiffRhythm 2 · open | 2.52 | 2.16 | 5.11 | 3.58 |

Instrumental group (6 systems, 48 songs each):

| Rank | System | Expert ↑ | GroovaScore ↑ |
|---:|---|---:|---:|
| 1 | Mureka V9.5 | 4.17 | 3.91 |
| 2 | Suno V6 | 3.92 | 3.79 |
| 3 | Lyria 3 Pro | 3.90 | 3.77 |
| 4 | Stable Audio 3 Medium | 3.02 | 3.10 |
| 5 | MiniMax V2.5 | 2.92 | 3.12 |
| 6 | ACE-Step 1.5 | 2.42 | 2.52 |

How to read it —
- Vocal expert top five: Suno V5.5 4.37, Suno V6 3.93, Mureka V9.5 3.89, Lyria 3.5 3.71, Lyria 3 Pro 3.69. The best open weights are MiniMax-Music 3 3.48 (8th), then YuE2 3.35 (10th) and ACE-Step 1.5 2.95 (11th).
- Instrumental expert top three: Mureka V9.5 4.17, Suno V6 3.92, Lyria 3 Pro 3.90; Stable Audio 3 Medium is 4th at 3.02 and ACE-Step 1.5 6th at 2.42.
- Automatic metrics do not always follow the experts: the paper notes StepAudio 3 Music ranks 2nd on SongBench but 7th with experts, and HappyShrimp 1.0 ranks 1st on SongEval but 9th with experts. **Use automatic scores to shortlist; let human ears decide.**

### Artificial Analysis: ranks quoted only, no full-table copy

- Vocal board (AA-Music-Vocal v1.1, 16 models): Mureka V9.6 leads with 1166, ACE Music v1 is second at 1155, Suno v6 third at 1148 and Suno v6-mini fourth at 1139; MiniMax Music 3.0 is the fixed anchor at 1000. Full ranks and per-genre scores are on the official site.
- Instrumental board (21 models): Suno v6 first at 1145, Mureka V9.6 second at 1144 (one point behind), Suno v6-mini third at 1110; Stable Audio 3 Large is 11th at 1007 (the best open-weights instrumental model), Stable Audio 3 Medium 989 and MusicGen last at 861.

## Capability × cost: one table (list prices, 29 Dec 2026)

| Model | AA listening (vocal / instrumental) | Official API (per song) | Subscription equivalent (per song) | Thresholds and limits |
|---|---|---|---|---|
| Mureka V9.6 | 1166 / 1144 | $0.15 (your lyrics) · $0.50 (prompt only) | Premier $30 → $0.0225 | Prepaid from $10 (1 concurrent); $1,000 for a higher tier |
| ACE Music v1 | 1155 / — | $0.12 (prepaid) | Creator $9.90 → $0.02 | Free 4 songs/day (non-commercial) |
| Suno v6 | 1148 / 1145 | No public API (invited beta only) | Pro $10 → $0.50/downloaded song | Monthly downloads: Pro 20 / Premier 60; free tier non-commercial |
| Lyria 3.5 | 1054 / 1069 | $0.08 (Lyria 4 is $0.10) | Starter $8 → $0.013 | Edits extra (Lyria 4 $0.10 each) |
| Eleven Music v2.5 | 1020 / 1000 | $0.15 per minute (≈ $0.45 per song) | See vendor tiers | Sections, voice reference, partial re-generation |
| MiniMax Music 3.0 | 1000 / 1000 (anchor) | $0.15 (closed to new users) | Audio Pro $99 → $0.01 | API closed to new users since 20 Aug 2026; runs locally |
| Stable Audio 3 L / M | — / 1007, 989 | $0.26 per generation (≤ 6 min) | Solo from $12/month | Instrumental only |
| TemPolor v4.9 | — | $0.04 per call (prepaid from $100) | Ultra $29.99 | Not on the AA board; about 300 songs/day cap |

Subscription equivalents assume the plan is used in full (price ÷ songs included): Mureka Premier $30 → 1,333 songs ($0.0225), Pro $10 → 333 songs ($0.03); ACE Creator $9.90 → 500 songs ($0.02), Artist annual $16.58 → 1,250 songs ($0.013); Suno Pro annual $8 → $0.40 per downloaded song and Premier annual $24 → $0.40 (monthly $10 / $30 both $0.50), Platinum 120 songs/month; Lyria Flow Music Member $64 → 6,000 songs ($0.011; annual $48 → $0.008); MiniMax Audio Pro $99 → 10,000 songs ($0.01); Stable Audio Solo $12/month includes 660 credits; Eleven Music 3 minutes ≈ $0.45; TemPolor Ultra about 300 songs/day.

**Put rerolls into the cost: cost per usable song = list price × mean attempts.** In our ten-song same-lyric run (28 Dec 2026), only 11 of 30 first-pass songs cleared the screen; the other 19 were rerolled with new seeds, so each usable song took about 2.7 generations. At 2.7×, the API prices above become: Lyria 3.5 $0.08 → about $0.22; ACE Music v1 $0.12 → about $0.33; Mureka V9.6 (your lyrics) $0.15 → about $0.41; Eleven Music (3 minutes) $0.45 → about $1.23. Subscription tiers: MiniMax Audio Pro $0.01 → about $0.03, ACE Creator $0.02 → about $0.05, Mureka Premier $0.0225 → about $0.06. Suno credits cost only $0.012–0.02 per generation, but downloads (20–120 per month) work out at $0.40–0.50 per downloaded song, and rerolls cannot bypass the download cap. **Caveat: ten Chinese folk songs on one machine is a small sample; 2.7× is a budget buffer, not an industry constant.**

## Local engines: licence and our measurements

| Engine | Licence / free commercial terms | WSB SongBench | Ten-song run (coverage / LCS / per song) |
|---|---|---|---|
| ACE-Step 1.5 XL Turbo | MIT, no threshold | 6.01 | 0.930 / 0.837 / 24.4 s |
| ACE Music V1 Flash | Revenue < $500k; show ACE Music with a link in public products; no generation service to others | 6.58 (self-reported) | 0.967 / 0.861 / 36.8 s |
| MiniMax Music 3 | Revenue up to $20M; display MiniMax-Music3; mark AI generation | 6.28 | 0.953 / 0.868 / 139.8 s |
| Stable Audio 3 Medium | Revenue under $1M | — (instrumental) | — |
| YuE2-3B | CC BY-NC 4.0, non-commercial only | 6.73 | — (case long song 111.44 s) |

- In one line: ACE-Step 1.5 has no threshold and is fastest; ACE Music V1 Flash has the highest coverage and runs on 8 GB VRAM; MiniMax Music 3 has the highest mean LCS with songs around 113 s; Stable Audio 3 is instrumental only (up to 6 minutes); YuE2 has the best open-weights WSB score (6.73; best-of-8 6.96) but is non-commercial long songs only.
- Locally you pay only for power and hardware: at 150–200 W and ¥0.6 per kWh, a 24.4 s song costs about ¥0.0008–0.001 and a 139.8 s song about ¥0.005; the real cost is the GPU and your time.

## Five-step selection method

```image
{"src":"assets/images/model-select-5steps-en.svg","alt":"Five steps from leaderboards to a choice: four third-party leaderboards (Artificial Analysis, WildSongBench, MusicJudge / GroovaScore, SongEval), then licence gate, deliverable, third-party scores, usable-song cost and your own blind test, landing on local defaults ACE-Step 1.5 XL Turbo, ACE Music V1 Flash and MiniMax Music 3, and cloud leaders Mureka V9.6, ACE Music v1 and Suno v6.","alt_en":"Five steps from leaderboards to a choice: four third-party leaderboards (Artificial Analysis, WildSongBench, MusicJudge / GroovaScore, SongEval), then licence gate, deliverable, third-party scores, usable-song cost and your own blind test, landing on local defaults ACE-Step 1.5 XL Turbo, ACE Music V1 Flash and MiniMax Music 3, and cloud leaders Mureka V9.6, ACE Music v1 and Suno v6.","caption":"Original diagram: four third-party leaderboards and the five-step selection method; numbers and prices as of 29 Dec 2026.","caption_en":"Original diagram: four third-party leaderboards and the five-step selection method; numbers and prices as of 29 Dec 2026.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

- **Step 1 · Pass the licence gate**: no threshold → ACE-Step 1.5 XL Turbo (MIT); revenue under US$500k → ACE Music V1 Flash; under US$1M and instrumental only → Stable Audio 3; up to US$20M → MiniMax Music 3; CC BY-NC YuE2 is non-commercial only; for closed models check the subscription and API commercial terms (for example Suno's free tier is not for commercial use).
- **Step 2 · Write down the deliverable**: vocal song or instrumental? Chinese or English? How long? Stems, MIDI or scores? Batch API? Local and private? Use the answers as filters.
- **Step 3 · Shortlist with third-party scores**: listening with AA; song quality and prompt adherence with WSB SongBench / Q3O; diction with WSB PER and our ASR coverage; arrangement taste with MusicJudge expert scores. Remember MusicJudge's warning: automatic metrics can diverge from experts, so treat them as reference only.
- **Step 4 · Work out the cost**: first the usable-song cost (list price × mean attempts), then the caps (Suno downloads, API concurrency tiers and prepaid thresholds). For volume on a budget, the lowest subscription equivalents are MiniMax Audio Pro ($0.01 per song), Lyria Flow Member ($0.011, $0.008 annual), ACE Creator ($0.02) and Mureka Premier ($0.0225).
- **Step 5 · Run your own blind test with ten prompts**: same lyrics and style prompt, 1–2 songs per candidate, hide the model names and vote A/B, and log coverage and first-word time with ASR. Keep two: one pick and one backup.

## Direct answers by situation

| Your situation | Pick first | Backup / cheaper | Why |
|---|---|---|---|
| Individual or small team, no threshold, 24 GB local | ACE-Step 1.5 XL Turbo | ACE Music V1 Flash | MIT; 24.4 s/song; coverage 0.930 |
| Chinese diction first, revenue under $500k | ACE Music V1 Flash | ACE-Step 1.5 XL Turbo | Coverage 0.967; 3/10 flagged |
| Revenue up to $20M, top mean LCS locally | MiniMax Music 3 | ACE Music V1 Flash | Mean LCS 0.868; songs 112.8 s |
| Top listening scores, willing to pay | Vocals: Mureka V9.6 / ACE Music v1 / Suno v6; instrumental: Suno v6 / Mureka V9.6 | Mureka Premier $0.0225/song; ACE Creator $0.02/song | AA blind arena, Dec 2026 |
| Batch API access | ACE Music v1 $0.12; Lyria 3.5 $0.08; Mureka V9.6 $0.15 | Lyria 4 $0.10 (with edits) | Vendor list prices, Dec 2026 |
| Instrumental only | Online Suno v6 / Mureka V9.6; local Stable Audio 3 Medium | Lyria 3 Pro / 3.5 | AA instrumental board + licence |
| Stems, MIDI or scores | Mureka Premier; ACE Music Creator / Artist; Suno Premier with Suno Studio | — | Vendor pages, Dec 2026 |
| Non-commercial, 110-second songs | YuE2-3B | — | WSB 6.73; CC BY-NC 4.0 |
| Cheapest volume (subscription) | MiniMax Audio Pro $0.01/song | Lyria Flow Member $0.011; ACE Creator $0.02; Mureka Premier $0.0225 | Plans used in full |

## Method notes, limits and reuse

- Third-party figures come from public web pages and papers fetched on 29 Dec 2026; we only organise and convert them, without changing original scores, which move as boards update.
- **Artificial Analysis**: its terms of use (revised 15 Sep 2026) §2.1/§2.2 allow personal non-commercial use only and prohibit copying, republishing or bulk scraping; this page quotes ranks and a few figures and links back. For the full table, go to the official site.
- **WildSongBench**: from the Hugging Face dataset card (results updated 12 Sep 2026); the dataset and scoring scripts are public; cite the YuE2 paper (arXiv:2609.33757).
- **MusicJudge / GroovaScore**: figures from Figure 1 and Table 3 of arXiv:2612.11348 (rounded to two decimals); **SongEval** is ASLP-lab's benchmark and dataset (arXiv:2505.10793, CC BY-NC-SA 3.0; quoted only, not redistributed).
- **Prices and licences**: from vendor sites and public round-ups dated 23–29 Dec 2026; converted prices assume the subscription is used in full, excluding tax and failed requests; licence summaries are not legal advice — check the official text before commercial use.
- On this site: [Local AI Music Model Benchmark (Dec 2026)](../local-music-model-bench-2026-12/), [Model comparison matrix](../ai-model-matrix/), [Local Production Pipelines](../pipeline/index/).
:::

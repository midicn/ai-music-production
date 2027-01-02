---
id: "music-model-leaderboards-2026-12"
site: "ai"
cat: "A"
title: "音乐模型榜单与选型指南（2026-12）"
title_en: "Music Model Leaderboards and Selection Guide (Dec 2026)"
summary: "8 类可信测试源、合规复用清单、10 模型 × 8 维能力矩阵与五步选型法。"
summary_en: "Eight credible benchmarks, a compliant reuse guide, a 10-model × 8-dimension capability matrix and a five-step selection method."
level: core
tags: ["音乐模型", "榜单", "模型选型", "成本对比", "Music Arena", "WildSongBench", "GroovaScore", "SongEval", "SongBench", "CC BY 4.0"]
tags_en: ["music models", "leaderboards", "model selection", "cost comparison", "Music Arena", "WildSongBench", "GroovaScore", "SongEval", "SongBench", "CC BY 4.0"]
alias: ["音乐模型榜单", "音乐模型怎么选", "AI 音乐模型选型", "音乐模型成本对比"]
order: 285
links: ["[[glossary:licensing]]", "[[glossary:stems]]", "[[glossary:sync-license]]"]
instances: []
sources:
  - https://music-arena.org/
  - https://huggingface.co/datasets/music-arena/music-arena-dataset
  - https://arxiv.org/abs/2507.20900
  - https://huggingface.co/datasets/disco-eth/AIME
  - https://arxiv.org/abs/2408.00179
  - https://artificialanalysis.ai/terms-of-use
  - https://artificialanalysis.ai/music/leaderboard/vocals
  - https://artificialanalysis.ai/music/leaderboard/instrumental
  - https://artificialanalysis.ai/methodology/music
  - https://huggingface.co/datasets/m-a-p/WildSongBench
  - https://arxiv.org/abs/2609.33757
  - https://huggingface.co/inclusionAI/GroovaScore
  - https://arxiv.org/abs/2612.11348
  - https://huggingface.co/datasets/ASLP-lab/SongEval
  - https://arxiv.org/abs/2505.10793
  - https://github.com/Tencent/SongBench
  - https://arxiv.org/abs/2604.25937
  - https://arxiv.org/abs/2501.10811
  - https://www.aishelltech.com/musiceval
  - https://huggingface.co/datasets/i-need-sleep/musicprefs
  - https://arxiv.org/abs/2606.17006
  - https://arxiv.org/abs/2506.19085
  - https://mp.weixin.qq.com/s/coK8CRaRWcNh4N8pYcoK8g
  - https://platform.mureka.ai/pricing
  - https://useapi.net/docs/articles/suno-api-alternative
  - https://www.versely.studio/blog/best-ai-music-api-2026
  - https://whizi.io/resources/suno-pricing/
  - https://ai.google.dev/gemini-api/docs/pricing
updated: 2027-01-02
example_mode: "references"
example_basis: "本页先按 2026-12-30 复核的许可条款给 8 类公开测试来源分级（可署名二次发布 / 仅有限引用 / 仅原站链接 / 厂商自报），再用可公开复用的 Music Arena CC BY 4.0 数据、WildSongBench 有限摘录、GroovaScore 定性摘要、官方价格与本机实测做 10 模型 × 8 维能力矩阵；成本折算用本机 2026-12-28 三引擎 30 首实测的首版通过率（11/30）作示例，并明示样本很小。"
reviewed_on: 2026-12-30
next_review: 2027-06-28
freshness: current
source_level: B
content_type: article
---

::: zh
**2026-12-30 复核**：这一页先把「哪些音乐模型测试数据可以合法引用、哪些可以二次发布、哪些不能碰」讲清楚，再给出 10 个模型 × 8 个维度的能力矩阵、能力 × 成本表和五步选型法。先说结论：**可信来源只负责把候选缩到 3 个；许可是第一道硬门；成本按「每首可用曲」算；最后一定用你自己的 10 条提示词盲测拍板。** 本页是编辑性选型分析，不构成法律意见，许可以原文为准。

## 先说结论

- **可公开复用的真人盲听数据：Music Arena（CMU，CC BY 4.0）**。截至 2026-07-31 的展示榜里，人声组 Riffusion FUZZ v1.0（1132±39，426 票）、Lyria 3 Pro（1107±30，581 票）、ElevenLabs Music v1（998±24，872 票）居前，开权重最高是 ACE-Step 1.5 Turbo（939±29，668 票）；器乐组 Lyria 3 Pro（1394±58）、Stable Audio 3 Medium（1333±38，开权重）、Riffusion FUZZ v1.0（1225±66）居前，开权重 ACE-Step 1.5 Turbo 894±55、Magenta RealTime Large 911±26。它尚未覆盖 Suno、Mureka、MiniMax、ACE Music v1、YuE2 等 2026 新模型。
- **公开专家摘要与开源整歌基准**：WildSongBench（2026-09-12）开权重整歌最高是 YuE2（6.73；8 抽选优 6.96），但许可为 CC BY-NC 4.0，不能商用；可商用的开权重是 MiniMax Music 3（6.28）与 ACE-Step 1.5（6.01），ACE Music V1 Flash 自报 6.58（非独立数据）。GroovaScore 专家摘要里，人声组 Suno V5.5 最高、Suno V6 与 Mureka V9.5 紧随，开权重最好的是 MiniMax Music 3；器乐组 Mureka V9.5、Suno V6、Lyria 3 Pro 居前。**本页只做定性摘要，不复制其排名表。**
- **默认答案**：个人或小团队本地跑 → ACE-Step 1.5 XL Turbo（MIT）；中文咬字优先、年营收 < 50 万美元 → ACE Music V1 Flash；年营收 ≤ 2000 万美元、要平均 LCS 最高 → MiniMax Music 3；肯付费、要第一档听感 → Suno v6 或 Mureka V9.6（ACE Music v1 独立公开数据少，先列观察）。

## 能力矩阵：一张图看强项与短板

先看这张 10 个模型 × 8 个维度的能力矩阵：绿色是第一档强项，琥珀色是可用，玫红是明显短板；「—」只表示没有可复用的公开数据或不适用（不代表差）；`*` 表示厂商自报或同系列代用数据。**这是本站独立归纳的选型矩阵，不是任何榜单的官方排名，也没有复制任何禁止转载榜单的原始分数或表格。** 点击图片可放大查看。

```image
{"src":"assets/images/model-strength-matrix.svg","alt":"音乐模型能力矩阵：Suno v6、Mureka V9.6、ACE Music v1、Lyria 3.5、Eleven Music v2.5、MiniMax Music 3、ACE Music V1 Flash、ACE-Step 1.5 XL Turbo、Stable Audio 3 L/M、YuE2 十个模型，在听感（综合）、器乐听感、整歌质量、提示遵循、咬字清晰、速度、可用曲成本、商用许可八个维度上的强/中/弱分档，以及每行的优势与短板；星号代表厂商自报或同系列代用。","alt_en":"Music model capability matrix: ten models — Suno v6, Mureka V9.6, ACE Music v1, Lyria 3.5, Eleven Music v2.5, MiniMax Music 3, ACE Music V1 Flash, ACE-Step 1.5 XL Turbo, Stable Audio 3 L/M and YuE2 — graded high/mid/low across eight dimensions: vocal listening, instrumental listening, song quality, prompt adherence, diction, speed, cost per usable song and commercial licence threshold, with each row's strengths and gaps; an asterisk marks vendor-reported or same-family proxy data.","caption":"自绘能力矩阵：10 个候选 × 8 个维度，绿 = 强、琥珀 = 中、玫红 = 弱，「—」= 无公开数据或不适用，* = 厂商自报 / 同系列代用；数据与价格截至 2026-12-30。","caption_en":"Original capability matrix: 10 candidates × 8 dimensions; green = strong, amber = mid, rose = weak, — = no public data or not applicable, * = vendor-reported or same-family proxy; data and prices as of 30 Dec 2026.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1000,"height":880,"loading":"lazy"}
```

读图：
- **听感第一档**：Suno v6、Mureka V9.6 在公开专家摘要与 WSB 中交叉靠前；短板在价格与 API——Suno 无公开 API、按下载计 $0.40–0.50/首；Mureka 的 WSB 咬字（PER 11.7%，Mureka 9 口径）偏弱、API 预付 $10 起。ACE Music v1 独立公开数据少，听感暂标「中*」观察。
- **本地三选一**：ACE-Step 1.5（MIT、24.4 s 最快；Music Arena 人声 939±29 / 器乐 894±55 属中游，专家摘要听感偏弱）；ACE Music V1 Flash（中文覆盖 0.967 最高、8 GB 显存，但只有厂商自报 WSB 分数）；MiniMax Music 3（平均 LCS 0.868 最高、咬字好，但 139.8 s 最慢、听感中游）。
- **专精与禁区**：Stable Audio 3 只做器乐（Medium 在 Music Arena 器乐榜第 2，1333±38；最长 6 分钟）；Eleven Music 支持段落、声线参考与局部重绘（听感参考同厂 v1：998 / 1055），但 $1.23/可用曲；Lyria 3.5 器乐强、订阅便宜（Music Arena 用同系列 3 Pro 数据，3.5 本身未入榜）；YuE2 开权重 WSB 第一（6.73）但 CC BY-NC 4.0 仅非商用，且无 Music Arena 数据。
- **评级怎么来的**：每列独立分档，不是统一打分。听感 = 综合 Music Arena 公开 Elo（CC BY 4.0）、WSB / GroovaScore 的定性结论与厂商公开资料（无独立公开数据不硬给分）；整歌质量 = WSB SongBench（高 ≥ 6.5，中 6.0–6.49）；提示遵循 = Q3O（高 ≥ 4.5）；咬字 = WSB PER（≤ 8% 高，> 10.5% 低）或本机中文覆盖（≥ 0.93 高）；速度 = 本机十首同词实测（≤ 30 s 高，30–90 s 中，> 90 s 低，未测为 —）；成本 = 最低官方订阅/API × 2.7 次重抽（Suno 按下载首；本地只算电费；≤ $0.10 高，$0.10–0.60 中，> $0.60 低）；许可 = MIT 零门槛为高，付费商用或营收门槛为中，仅非商用为低。「—」是没有可复用数据或不适用，不代表差。

## 测试来源地图与合规复用分级（2026-12-30 复核）

| 来源 | 谁在做 · 覆盖 | 规模与方法 | 许可 / 条款（2026-12-30 复核） | 本站怎么用 |
|---|---|---|---|---|
| **Music Arena** | CMU Generative Creativity Lab（G-CLef）· 人声 + 器乐，含开权重与闭源 | 真人成对盲听、Bradley-Terry Elo；展示榜 9 个人声 / 15 个器乐模型（≥30 票，投票截至 2026-07-31）；HF 数据集 8,117 场、25.2 GB（2026-08-10 更新）；论文 arXiv:2507.20900 | 数据集 **CC BY 4.0**，代码 MIT；站点条款 §6 明确交互数据按 CC BY 4.0 发布 | **可署名二次发布**：本页列原始 Elo（含 95% CI、票数）并署名；矩阵用其公开 Elo 辅助分档 |
| **AIME** | ETH Zurich DISCO（ICASSP 2025）· 12 个 TTM 模型（2023–2024） | 6,000 首生成歌 + 500 首 MTG-Jamendo；15,600 次成对比较、2,500+ 参与者；10 秒纯器乐片段 | 生成音频与人类评估 **CC BY 4.0**；提示词/标签继承 MTG-Jamendo **CC BY-NC-SA 4.0** | **仅作历史方法对照**：不转载提示词/标签或音频；不用于 2026 排名 |
| **Artificial Analysis Music Arena** | Artificial Analysis（独立）· 人声 16 / 器乐 21 个模型（2026-12） | 付费评审盲听、Bradley-Terry Elo；约 500 条提示、17 种曲风 | **个人非商业、禁止复制**：Terms §2.1/§2.2（2026-09-15 修订）只授权个人非商业访问，禁止复制、再发布、制作衍生作品与抓取 | **仅原站导航**：本页不复制其 Elo、名次、表格、截图，也不把其数据重绘进矩阵；商业转载须联系官方取得书面许可 |
| **WildSongBench（WSB）** | m-a-p / YuE2 团队 · 17 个系统（10 开权重 + 7 闭源） | 192 条中英整歌提示；SongBench、Q3O、MuQ-MuLan、AllMusicCaps、PER 五项指标；2026-09-12 更新；arXiv:2609.33757 | HF 数据卡**未声明开放许可**（ModelScope 标 `other`），默认保留所有权利；论文为 arXiv 非独占分发许可 1.0；数据卡要求引用 YuE2 论文 | **有限事实引用**：仅摘录与候选直接相关的 7/17 行并注明版本与链接；不转载全表、提示词或音频 |
| **GroovaScore（原 MusicJudge）** | inclusionAI · 13 个人声 + 6 个器乐系统（2026-12） | 10,532 首（人工 5,335 + AI 5,197）；175 名评分者 + 专家复核；专家 1–5 分 + 自动 GroovaScore；arXiv:2612.11348 | **GroovaScore Academic Research License**：仅限非商业学术研究，禁止商业使用与生产部署；再分发须附版权声明和完整许可 | **仅定性摘要**：不转载 13+6 排名/分数表，不下载或再分发权重/数据；商业宣传不使用 |
| **SongEval** | ASLP-lab 等 · 2025 | 2,399 首完整歌曲（约 140 小时，中英，9 种曲风）；16 位专业评分者；5 个审美维度 | **CC BY-NC-SA 4.0**（HF 数据卡；此前误记为 3.0，已更正） | **仅引用方法**：不复制数据、分数表或音频；商用需授权 |
| **SongBench** | Tencent AI Lab / 深圳大学等 · 覆盖直至 Suno v4.5+ 等 OOD 模型 | 11,717 个样本；10 位经校准专家；7 个维度（人声、器乐、旋律、结构、编曲、混音、音乐性）；arXiv:2604.25937 | **SongBench License Terms**：免费仅限学术/研究，**禁止商业使用**，须署名 | **仅引用方法**：WSB/GroovaScore 里的 SongBench 分数按各自来源有限引用，不转载 SongBench 仓库数据表 |
| **MusicEval** | 南开 HLT + AISHELL · 2022–2024 的 21 个系统 / 31 个 TTM 模型 | 384 条提示、2,748 段片段；14 位专家、13,740 条评分；2 个维度；arXiv:2501.10811 | **CC BY-NC-SA 4.0**；商用须联系 AISHELL | **仅作历史方法参考**：不转载数据/分数表；不代表 2026 模型 |
| **MusicPrefs** | 学术团队 · 7 个开源 TTM 模型 | 5,040 段 30 秒片段；成对**人类偏好**（保真度、音乐性）；首个开源偏好数据集 | HF 数据卡**未标明确开放许可**（论文称开源发布） | **仅方法参考**：不转载数据；不作为二次发布来源 |

**评估方法补充（不是模型榜）**：**CMI-RewardBench**（arXiv:2606.17006，ICML 2026）用 11 万条伪标签 + 4,027 对专家标注评估音乐奖励模型，数据 CC BY-NC-SA 4.0、代码 Apache 2.0；**TuneJury**（arXiv:2506.19085）是成对奖励模型，代码 Apache 2.0、权重 CC BY-NC 4.0，另有 Apache 2.0 的 PatentPending 变体。两者用于选自动评估器，不用于给生成模型排名。**ACE Song Bench（ASB）**（arXiv:2612.40640，ACE Music v1 Flash）是厂商自测：200 条提示（160 首 30 语种人声 + 40 首器乐）、对比 8 个模型，未声明开放许可；本页只把它和 Flash 自报的 WSB 6.58 当厂商脚注，不并入独立对比。

### 四类复用等级与操作规则

| 等级 | 来源 | 本站规则 |
|---|---|---|
| **A · 可署名二次发布** | Music Arena（CC BY 4.0）；AIME 的生成音频与人类评估（CC BY 4.0，提示词/标签除外）；本站实测与图表（CC BY 4.0） | 必须署名作者/机构 + 许可 + 链接 + 日期；修改或换算要注明；不得暗示原作者背书 |
| **B · 仅有限引用，不转载** | WildSongBench（无开放许可）、GroovaScore（学术非商用）、SongBench（学术非商用）、SongEval（CC BY-NC-SA 4.0）、MusicEval（CC BY-NC-SA 4.0）、MusicPrefs（未标许可） | 只引用必要的事实性数值或定性结论并链接原文；**不复制整表、不转载数据集/音频/提示词、不商业再分发** |
| **C · 不得复制，仅链接** | Artificial Analysis（Terms §2.1/§2.2） | 只给站名与原站链接；不复制 Elo、名次、表格、截图，也不做基于其数据的重绘；商业使用先取得书面许可 |
| **D · 厂商自报，非独立** | ACE Song Bench、ACE Music V1 Flash 的 WSB 自报、各家官方演示/参数 | 只作脚注并明确标 `*`，不进入独立对比和结论排序 |

- **署名写法**：来源名称 + 作者/机构 + 许可 + 链接 + 检索日期，例如「Music Arena (CMU G-CLef), CC BY 4.0, accessed 2026-12-30」。
- **不整表复制**：对 B/C 级来源，不用「改几个字」「重画一次」来绕开限制；只取支撑选型结论的最小事实量。
- **商业使用**：本页面向公开读者、可能产生商业收益，所以按最保守口径处理 NC 许可与未标许可数据；如要商业再发布，请直接联系原作者/机构取得许可。
- **非法律意见**：条款会更新，发布前以原始许可为准；本页不构成律师意见。

## 可公开复用的 Music Arena 数据（CC BY 4.0）

以下两张表按 Music Arena 公开展示榜原样列示，只省略 RTF 与训练数据列；投票截至 **2026-07-31**，只列获得 ≥30 票的模型。Elo 是 Bradley-Terry 相对偏好分（±95% 置信区间），不是绝对质量分，不同榜单不可直接横比。**署名：Music Arena — Generative Creativity Lab (G-CLef), Carnegie Mellon University；许可：CC BY 4.0；代码 MIT；论文 arXiv:2507.20900。**

### 器乐榜（Instrumental，15 个模型）

| 排名 | 模型 | Elo | 95% CI | 票数 | 类型 |
|---:|---|---:|---:|---:|---|
| 1 | Lyria 3 Pro | 1394 | ±58 | 241 | 闭源 |
| 2 | Stable Audio 3 (Medium) | 1333 | ±38 | 444 | 开权重 |
| 3 | Riffusion FUZZ v1.0 | 1225 | ±66 | 220 | 闭源 |
| 4 | Sonauto v2.2 | 1150 | ±41 | 469 | 闭源 |
| 5 | Riffusion FUZZ v1.1 | 1119 | ±43 | 452 | 闭源 |
| 6 | ElevenLabs Music v1 | 1055 | ±40 | 330 | 闭源 |
| 7 | Lyria 3 Clip | 1003 | ±74 | 85 | 闭源 |
| 8 | Sonauto v3 Preview | 950 | ±95 | 41 | 闭源 |
| 9 | Magenta RealTime (Large) | 911 | ±26 | 829 | 开权重 |
| 10 | ACE-Step 1.5 Turbo (1.7B) | 894 | ±55 | 176 | 开权重 |
| 11 | Stable Audio Open | 842 | ±30 | 694 | 开权重 |
| 12 | MusicGen Medium | 838 | ±31 | 569 | 开权重 |
| 13 | Magenta RealTime 2 (Base) | 809 | ±69 | 200 | 开权重 |
| 14 | MusicGen Small | 794 | ±35 | 463 | 开权重 |
| 15 | Stable Audio Open Small | 682 | ±44 | 435 | 开权重 |

### 人声榜（Vocal，9 个模型）

| 排名 | 模型 | Elo | 95% CI | 票数 | 类型 |
|---:|---|---:|---:|---:|---|
| 1 | Riffusion FUZZ v1.0 | 1132 | ±39 | 426 | 闭源 |
| 2 | Lyria 3 Pro | 1107 | ±30 | 581 | 闭源 |
| 3 | Riffusion FUZZ v1.1 | 1103 | ±38 | 421 | 闭源 |
| 4 | Sonauto v3 Preview | 1102 | ±46 | 157 | 闭源 |
| 5 | Lyria 3 Clip | 1019 | ±42 | 243 | 闭源 |
| 6 | ElevenLabs Music v1 | 998 | ±24 | 872 | 闭源 |
| 7 | Sonauto v2.2 | 944 | ±25 | 824 | 闭源 |
| 8 | ACE-Step 1.5 Turbo (1.7B) | 939 | ±29 | 668 | 开权重 |
| 9 | ACE-Step | 656 | ±69 | 312 | 开权重 |

**可复用的边界**：Music Arena 数据集与交互数据为 CC BY 4.0，可再发布、可改编，但必须署名、给许可链接、注明是否修改；代码 MIT。本站只引用其展示榜数值并做选型归纳，未改动原始数值。AIME 虽同属开放数据，但只覆盖 2023–2024 模型，本页只用它说明「开放真人偏好的历史起点」，不复制其提示词或表格。

## 其他来源：只做有限引用或方法参考

### WildSongBench：仅摘录 7 行（7/17）

| 系统 | SongBench ↑ | Q3O ↑ | MuQ-MuLan ↑ | AllMusicCaps ↑ | PER ↓ |
|---|---:|---:|---:|---:|---:|
| YuE2 · 开权重 | 6.73 | 4.68 | 0.507 | 0.405 | 8.44% |
| YuE2 (best-of-8) · 开权重 | 6.96 | 4.70 | 0.505 | 0.398 | 9.79% |
| Mureka 9 · 闭源 | 6.94 | 4.64 | 0.439 | 0.410 | 11.69% |
| Suno v5.5 · 闭源 | 6.71 | 4.59 | 0.509 | 0.392 | 5.96% |
| Suno v6 · 闭源 | 6.56 | 4.63 | 0.492 | 0.430 | 7.58% |
| MiniMax Music 3 · 开权重 | 6.28 | 4.44 | 0.393 | 0.361 | 6.27% |
| ACE-Step 1.5 · 开权重 | 6.01 | 4.58 | 0.437 | 0.387 | 7.46% |

- **引用说明**：上表只摘录与本文 10 个候选直接相关的 7 行，完整 17 个系统表请查 Hugging Face 数据集卡与论文（arXiv:2609.33757，2026-09-12 更新）；本页**不转载全表、不转载提示词/音频**。WSB 数据卡未声明开放许可（ModelScope 标 `other`），按有限事实引用处理。
- **指标**：SongBench 为 7 维质量均分（1–10），Q3O 为提示遵循（0–5），MuQ-MuLan 与 AllMusicCaps 为声文相似度，PER 为音素错误率（越低越好）；每个系统保留各自的候选筛选协议，**不是同算力比较**。
- **怎么读**：WSB 表里开权重第一是 YuE2（6.73；8 抽 6.96），但权重 CC BY-NC 4.0 仅非商用；可商用的开权重是 MiniMax Music 3（6.28）与 ACE-Step 1.5（6.01）。ACE Music V1 Flash 的 6.58 是厂商自报、协议不同，不能并入。

### GroovaScore（原 MusicJudge）：只做定性摘要

GroovaScore（inclusionAI，原题 MusicJudge；arXiv:2612.11348，2026-12）评了 10,532 首（人工 5,335 + AI 5,197），由 175 名评分者初评、专家复核，覆盖 13 个人声系统（各 32 首）与 6 个器乐系统（各 48 首）。论文的专家 1–5 分结论是：**人声组 Suno V5.5 最高，Suno V6 与 Mureka V9.5 紧随；开权重中 MiniMax Music 3 最好，其后是 YuE2，ACE-Step 1.5 靠后。器乐组 Mureka V9.5、Suno V6、Lyria 3 Pro 居前，Stable Audio 3 Medium 中游，ACE-Step 1.5 末位。** 论文同时提醒自动指标与专家判断会分歧（例如自动分高不等于专家分高），所以自动分只用来筛候选。

**许可与本站处理**：GroovaScore 代码/权重采用 **GroovaScore Academic Research License**，明确仅限非商业学术研究，**禁止商业使用与生产部署**；再分发须附版权声明和完整许可。因此本页**不转载其 13+6 排名表与分数表**，只保留上述定性结论并链回论文与模型卡；如用于商业材料，请另行评估许可。

### 其他可信学术基准（只引方法，不转载数据）

| 来源 | 规模与方法 | 覆盖模型 | 许可 / 复用 | 本站用法 |
|---|---|---|---|---|
| **SongEval**（arXiv:2505.10793） | 2,399 首完整歌曲（约 140 小时，中英，9 种曲风）；16 位专业评分者；5 个审美维度 | 2025 年可比模型 | CC BY-NC-SA 4.0（HF 数据卡） | 只引用「整歌人工审美」方法与样本规模，不转载数据或分数 |
| **SongBench**（arXiv:2604.25937） | 11,717 个样本；10 位校准专家；7 个维度；OOD 含 DiffRhythm 2、HeartMuLa、ACE-Step 1.5、MiniMax、Mureka、Suno v4.5+ | 含 2026 新模型 | SongBench License Terms：仅学术/研究，禁止商业，须署名 | 只引方法；WSB/GroovaScore 中的 SongBench 数字按各自来源有限引用 |
| **MusicEval**（arXiv:2501.10811） | 384 条提示、2,748 段片段、21 个系统（31 个 TTM 模型）；14 位专家、13,740 条评分；2 个维度 | 2022–2024 TTM 模型 | CC BY-NC-SA 4.0；商用联系 AISHELL | 只作历史方法对照，不用于 2026 排名 |
| **MusicPrefs**（arXiv:2503.16669） | 5,040 段 30 秒片段；7 个开源 TTM 模型的成对**人类偏好**（保真度、音乐性） | 7 个开源 TTM | HF 数据卡未标明确许可（论文称开源） | 只引方法，不转载数据 |
| **CMI-RewardBench**（arXiv:2606.17006） | 11 万条伪标签 + 4,027 对专家标注；评估音乐奖励模型 | 奖励模型（非生成） | 数据 CC BY-NC-SA 4.0；代码 Apache 2.0 | 评估方法参考，不用于模型榜 |
| **TuneJury**（arXiv:2506.19085） | 成对奖励模型；15 个数据集训练，成对 15 万组 | 奖励模型（非生成） | 代码 Apache 2.0；权重 CC BY-NC 4.0；另有 Apache 2.0 的 PatentPending 变体 | 自动评估方法参考，不用于模型榜 |
| **ACE Song Bench（ASB）**（arXiv:2612.40640） | 200 条提示（160 首 30 语种人声 + 40 首器乐）；对比 8 个模型 | ACE Music V1 Flash 等 | 未声明开放许可；厂商自测 | 仅作厂商自报脚注，不并入独立榜单 |

## 能力 × 成本：一张表（2026-12-29 标价，2026-12-30 复核）

| 模型 | 公开听感依据（不用禁转数据） | 官方 API（每首） | 订阅折算（每首） | 门槛与限制 |
|---|---|---|---|---|
| Mureka V9.6 | WSB Mureka 9 SongBench 6.94；专家摘要 V9.5 人声/器乐居前 | $0.15（自备词）· $0.50（只给提示词） | Premier $30 → $0.0225 | 预付 $10 起（1 并发）；高并发预付 $1,000 |
| ACE Music v1 | 独立公开数据少（仅厂商演示/自报） | $0.12（预付） | Creator $9.90 → $0.02 | 免费 4 首/天（非商用） |
| Suno v6 | WSB SongBench 6.56；专家摘要 V6 人声前二、器乐第 2 | 无公开 API（仅受邀 beta） | Pro $10 → $0.50/下载首 | 月下载 Pro 20 / Premier 60 首；免费档不可商用 |
| Lyria 3.5 | Music Arena（3 Pro 代用）：人声 1107±30 / 器乐 1394±58；专家摘要 3.5 人声前五 | $0.08（Lyria 4 为 $0.10） | Starter $8 → $0.013 | 编辑另计（Lyria 4 $0.10/次） |
| Eleven Music v2.5 | Music Arena（v1 代用）：人声 998±24 / 器乐 1055±40 | $0.15/分钟（≈ $0.45/首） | 见官网订阅档 | 段落、声线参考、局部重绘 |
| MiniMax Music 3.0 | WSB 6.28；专家摘要开权重人声最高 | $0.15（新用户停售） | Audio Pro $99 → $0.01 | 2026-08-20 起 API 停售；可本地跑 |
| Stable Audio 3 L / M | Music Arena 器乐：Medium 1333±38（第 2）；Large 未入榜 | $0.26/次（≤ 6 分钟） | Solo $12/月起 | 只做纯器乐 |
| TemPolor v4.9 | 无公开独立测试（不在本页矩阵） | $0.04/次（预付 $100 起） | Ultra $29.99 | 约 300 首/天上限 |

订阅折算按「用满套餐价 ÷ 当月可生成首数」：Mureka Premier $30 → 1,333 首（$0.0225），Pro $10 → 333 首（$0.03）；ACE Creator $9.90 → 500 首（$0.02），Artist 年付 $16.58 → 1,250 首（$0.013）；Suno Pro 年付 $8 → $0.40/下载首、Premier 年付 $24 → $0.40（月付 $10 / $30 均为 $0.50），Platinum 120 首/月；Lyria Flow Music Member $64 → 6,000 首（$0.011，年付 $48 → $0.008）；MiniMax Audio Pro $99 → 10,000 首（$0.01）；Stable Audio Solo $12/月含 660 积分；Eleven Music 3 分钟 ≈ $0.45；TemPolor Ultra 约 300 首/天上限。

**把重抽算进成本：每首可用曲成本 = 标价 × 平均尝试次数。** 本机 10 首同词实测（2026-12-28）里，首版 30 首只有 11 首第一遍过筛，其余 19 首换种子重抽，相当于每首可用曲平均生成约 2.7 次。按 2.7 倍折算上表 API 价：Lyria 3.5 $0.08 → 约 $0.22；ACE Music v1 $0.12 → 约 $0.33；Mureka V9.6（自备歌词）$0.15 → 约 $0.41；Eleven Music（3 分钟）$0.45 → 约 $1.23。订阅档：MiniMax Audio Pro $0.01 → 约 $0.03，ACE Creator $0.02 → 约 $0.05，Mureka Premier $0.0225 → 约 $0.06。Suno 的积分按生成算只有 $0.012–0.02/首，但按下载（20–120 首/月）算 $0.40–0.50/首，重抽也绕不开下载上限。**注意：10 首中文民谣、单机样本很小，2.7 倍只用来留预算余量，不是行业常数。**

## 本地引擎：许可与实测

| 引擎 | 许可 / 免费商用条件 | WSB SongBench（有限引用） | Music Arena Elo（人声 / 器乐） | 本机 10 首同词（覆盖 / LCS / 单首） |
|---|---|---|---|---|
| ACE-Step 1.5 XL Turbo | MIT，无门槛 | 6.01 | 939±29 / 894±55（Turbo 1.7B） | 0.930 / 0.837 / 24.4 s |
| ACE Music V1 Flash | 营收 < $50 万；公开产品显示 ACE Music 并链接；不得对外提供生成服务 | 6.58（自报） | — / — | 0.967 / 0.861 / 36.8 s |
| MiniMax Music 3 | 年营收 ≤ $2000 万；显示 MiniMax-Music3；标 AI 生成 | 6.28 | — / — | 0.953 / 0.868 / 139.8 s |
| Stable Audio 3 Medium | 年营收 < $100 万 | —（器乐） | — / 1333±38 | — |
| YuE2-3B | CC BY-NC 4.0，仅非商用 | 6.73（8 抽 6.96） | — / — | —（案例长歌 111.44 s） |

- 一句话：ACE-Step 1.5 零门槛、最快，Music Arena 属中游；ACE Music V1 Flash 咬字覆盖最高、8 GB 显存可跑；MiniMax Music 3 平均 LCS 最高、成曲约 113 s；Stable Audio 3 只做器乐（≤ 6 分钟），Medium 在 Music Arena 器乐榜第 2；YuE2 是开权重 WSB 最高（6.73；8 抽 6.96），但只做非商用长歌。
- 本地只付电费与硬件：按 150–200 W、¥0.6/度估算，24.4 s 一首约 ¥0.0008–0.001，139.8 s 一首约 ¥0.005；真正的成本是显卡和你的时间。

## 五步选型法

```image
{"src":"assets/images/model-select-5steps.svg","alt":"从来源到选型的五步示意图：四类可信来源（Music Arena CC BY 4.0、AIME、WSB / GroovaScore、AA / SongEval / SongBench）与各自的复用规则，再经许可硬门、交付物、可信分数、可用曲成本、自己的盲测五步，落到本地默认 ACE-Step 1.5 XL Turbo、ACE Music V1 Flash、MiniMax Music 3 与云端第一梯队 Suno v6、Mureka V9.6。","alt_en":"Five steps from sources to a choice: four credible source types (Music Arena CC BY 4.0, AIME, WSB / GroovaScore, AA / SongEval / SongBench) with their reuse rules, then licence gate, deliverable, credible scores, usable-song cost and your own blind test, landing on local defaults ACE-Step 1.5 XL Turbo, ACE Music V1 Flash and MiniMax Music 3, and cloud top tier Suno v6 and Mureka V9.6.","caption":"自绘示意图：可信来源的许可分级与五步选型法，数据与价格截至 2026-12-30。","caption_en":"Original diagram: licence tiers for credible sources and the five-step selection method; data and prices as of 30 Dec 2026.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

- **第 1 步 · 先过许可硬门**：零门槛 → ACE-Step 1.5 XL Turbo（MIT）；年营收 < 50 万美元 → ACE Music V1 Flash；年营收 < 100 万美元、只要器乐 → Stable Audio 3；年营收 ≤ 2000 万美元 → MiniMax Music 3；CC BY-NC 的 YuE2 只做非商用；闭源模型核对订阅与 API 的商用条款（例如 Suno 免费档不可商用）。
- **第 2 步 · 写清交付物**：人声歌还是纯器乐？中文还是英文？成曲多长？要不要分轨（stems）、MIDI 或乐谱？要不要 API 批量？要不要本地与隐私？把答案当筛子。
- **第 3 步 · 用可信来源缩候选**：先看可署名复用的 Music Arena 公开 Elo（有数据的模型）；再用 WSB 的 SongBench / Q3O / PER 与 GroovaScore 的定性摘要补整歌质量、提示遵循、咬字和专家审美；人工先听 10 秒，再让自动分只做初筛。记住：自动指标会与专家分歧，不能当最终结论。
- **第 4 步 · 算成本**：先算「标价 × 平均尝试次数」的可用曲成本，再看封顶（Suno 的下载数、API 的并发档位与预付门槛）。跑量大、预算敏感 → 订阅折算最低的 MiniMax Audio Pro（$0.01/首）、Lyria Flow Member（$0.011/首，年付 $0.008）、ACE Creator（$0.02/首）、Mureka Premier（$0.0225/首）。
- **第 5 步 · 用自己的 10 条提示词盲测**：同一批歌词、同一风格提示，每个候选 1–2 首；隐藏模型名做 A/B 盲听；再用 ASR 记录覆盖与开口时间。留下 2 个：1 个首选、1 个备选。

## 按场景的直接答案

| 你的情况 | 先选 | 备选 / 省钱方案 | 依据 |
|---|---|---|---|
| 个人或小团队，零门槛，本地 24 GB | ACE-Step 1.5 XL Turbo | ACE Music V1 Flash | MIT；24.4 s/首；覆盖 0.930；Music Arena 939/894 中游 |
| 中文咬字优先，年营收 < $50 万 | ACE Music V1 Flash | ACE-Step 1.5 XL Turbo | 覆盖 0.967；带标记 3/10 |
| 年营收 ≤ $2000 万，本地要平均 LCS 最高 | MiniMax Music 3 | ACE Music V1 Flash | 平均 LCS 0.868；成曲 112.8 s |
| 要第一档听感，肯付费 | Suno v6 / Mureka V9.6 | ACE Music v1（公开数据少，先小样试用） | WSB + 专家摘要 + 公开资料综合；非单一榜单排名 |
| 要 API 批量接入 | ACE Music v1 $0.12；Lyria 3.5 $0.08；Mureka V9.6 $0.15 | Lyria 4 $0.10（可编辑） | 官网标价 2026-12 |
| 只做纯器乐 | 在线 Suno v6 / Mureka V9.6；本地 Stable Audio 3 Medium | Lyria 3 Pro / 3.5 | Music Arena 器乐榜（Lyria 3 Pro、Stable Audio 3 Medium 居前）+ 专家摘要 + 许可 |
| 要分轨、MIDI 或乐谱 | Mureka Premier；ACE Music Creator / Artist；Suno Premier 含 Suno Studio | — | 官方订阅页 2026-12 |
| 非商用，要 110 秒级长歌 | YuE2-3B | — | WSB 6.73；CC BY-NC 4.0 |
| 最省钱跑量（订阅） | MiniMax Audio Pro $0.01/首 | Lyria Flow Member $0.011；ACE Creator $0.02；Mureka Premier $0.0225 | 用满套餐折算 |

## 口径、限制与复用声明

- **复核日 2026-12-30**：所有许可与条款以原文为准；本页只做选型分析，不构成法律意见。价格抓取于 2026-12-23 至 12-29，折算价只算「用满套餐」的生成成本，不含税费与失败请求。
- **Music Arena**：CC BY 4.0（数据集与交互数据）；本页引用公开展示榜的 Elo、95% CI、票数与模型类型，署名「Music Arena (CMU G-CLef), CC BY 4.0」，论文 arXiv:2507.20900。投票截至 2026-07-31，未覆盖 2026 年末新模型。
- **AIME**：生成音频与人类评估 CC BY 4.0，提示词/标签继承 MTG-Jamendo CC BY-NC-SA 4.0；本页只作历史方法对照，不转载其提示词、标签或音频。
- **Artificial Analysis**：按官网使用条款（2026-09-15 修订）§2.1/§2.2，仅限个人非商业访问，禁止复制、再发布、制作衍生作品或抓取；本页**不复制其 Elo、名次、表格或截图，也不将其数据重绘进矩阵**，只保留名称链接，要看全表请直接访问官网。
- **WildSongBench**：arXiv:2609.33757，2026-09-12 更新；HF 数据卡未声明开放许可（ModelScope 标 `other`），本页只做 7/17 行的有限事实引用与署名，不转载全表、提示词或音频。
- **GroovaScore（原 MusicJudge）**：arXiv:2612.11348；GroovaScore Academic Research License 仅限非商业学术研究，禁止商业使用与生产部署；本页只做定性摘要，不转载其排名/分数表，不下载或再分发权重与数据。
- **SongEval**：CC BY-NC-SA 4.0（HF 数据卡，已更正旧版 3.0 记述）；**SongBench**：Tencent SongBench License Terms 仅学术/研究、禁止商业；**MusicEval**：CC BY-NC-SA 4.0；**MusicPrefs**：HF 卡未标明确许可；以上均只引方法，不转载数据。
- **本机实测与自绘图表**：10 首同词、3 引擎、单机单时段，样本小；2.7 倍重抽系数只用于预算留余量，不是行业常数。矩阵与五步图由 midicn 自绘，CC BY 4.0。
- 站内延伸：[本地 AI 音乐模型横评（2026-12）](../local-music-model-bench-2026-12/)、[模型横向对照](../ai-model-matrix/)、[本地实战管线](../pipeline/index/)。

## 相关条目

进一步对照：[[glossary:licensing]]、[[glossary:stems]]、[[glossary:sync-license]]。
:::

::: en
**Reviewed 30 Dec 2026.** This page first separates the music-model evidence we may legally reuse, cite in a limited way, or only link to, then puts 10 models × 8 dimensions into one capability matrix with a capability × cost table and a five-step selection method. Verdict first: **credible sources only shortlist three candidates; the licence is the hard gate; cost is counted per usable song; your own ten prompts make the final call.** This is editorial selection analysis, not legal advice; the original licence text controls.

## Verdict first

- **Publicly reusable human-preference data: Music Arena (CMU, CC BY 4.0).** In the public board through 31 Jul 2026, the vocal leaders are Riffusion FUZZ v1.0 (1132±39, 426 votes), Lyria 3 Pro (1107±30, 581 votes) and ElevenLabs Music v1 (998±24, 872 votes), with ACE-Step 1.5 Turbo the top open-weights entry (939±29, 668 votes); the instrumental leaders are Lyria 3 Pro (1394±58), Stable Audio 3 Medium (1333±38, open weights) and Riffusion FUZZ v1.0 (1225±66), with ACE-Step 1.5 Turbo at 894±55 and Magenta RealTime Large at 911±26. It does not yet cover Suno, Mureka, MiniMax, ACE Music v1 or YuE2.
- **Public expert summaries and open song benchmarks**: WildSongBench (12 Sep 2026) has YuE2 first among open-weights systems (6.73; best-of-8 6.96) but under CC BY-NC 4.0, so not for commercial use; commercially usable open weights are MiniMax Music 3 (6.28) and ACE-Step 1.5 (6.01), while ACE Music V1 Flash self-reports 6.58 (not independent). In the GroovaScore expert summary, Suno V5.5 leads vocals, followed by Suno V6 and Mureka V9.5, with MiniMax Music 3 the best open-weights entry; the instrumental top three are Mureka V9.5, Suno V6 and Lyria 3 Pro. **We summarise it qualitatively and do not reproduce its rank tables.**
- **Default answers**: local on a personal or small-team machine → ACE-Step 1.5 XL Turbo (MIT); steady Chinese diction under US$500k revenue → ACE Music V1 Flash; revenue up to US$20M and top mean LCS → MiniMax Music 3; paying for top-tier listening → Suno v6 or Mureka V9.6 (ACE Music v1 has thin independent public data, so watch it first).

## Ability matrix: strengths and gaps in one picture

Start with the matrix: 10 models × 8 dimensions. Green marks a top-tier strength, amber is usable, rose is a clear gap; "—" only means no reusable public data or not applicable (not bad); `*` marks vendor-reported or same-family proxy data. **This is our independent selection matrix, not an official leaderboard ranking, and it does not reproduce raw scores or tables from any source that prohibits republishing.** Click the image to enlarge it.

```image
{"src":"assets/images/model-strength-matrix-en.svg","alt":"Music model capability matrix: ten models — Suno v6, Mureka V9.6, ACE Music v1, Lyria 3.5, Eleven Music v2.5, MiniMax Music 3, ACE Music V1 Flash, ACE-Step 1.5 XL Turbo, Stable Audio 3 L/M and YuE2 — graded high/mid/low across eight dimensions: vocal listening, instrumental listening, song quality, prompt adherence, diction, speed, cost per usable song and commercial licence threshold, with each row's strengths and gaps; an asterisk marks vendor-reported or same-family proxy data.","alt_en":"Music model capability matrix: ten models — Suno v6, Mureka V9.6, ACE Music v1, Lyria 3.5, Eleven Music v2.5, MiniMax Music 3, ACE Music V1 Flash, ACE-Step 1.5 XL Turbo, Stable Audio 3 L/M and YuE2 — graded high/mid/low across eight dimensions: vocal listening, instrumental listening, song quality, prompt adherence, diction, speed, cost per usable song and commercial licence threshold, with each row's strengths and gaps; an asterisk marks vendor-reported or same-family proxy data.","caption":"Original capability matrix: 10 candidates × 8 dimensions; green = strong, amber = mid, rose = weak, — = no public data or not applicable, * = vendor-reported or same-family proxy; data and prices as of 30 Dec 2026.","caption_en":"Original capability matrix: 10 candidates × 8 dimensions; green = strong, amber = mid, rose = weak, — = no public data or not applicable, * = vendor-reported or same-family proxy; data and prices as of 30 Dec 2026.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1000,"height":880,"loading":"lazy"}
```

How to read it:
- **Top listening tier**: Suno v6 and Mureka V9.6 rank well across public expert summaries and WSB; the gaps are price and API — Suno has no public API and charges $0.40–0.50 per download, while Mureka's WSB diction (PER 11.7%, Mureka 9 figures) is weak and its API starts with a $10 prepaid top-up. ACE Music v1 has thin independent public data, so its listening is marked mid* for now.
- **The local three**: ACE-Step 1.5 (MIT, fastest at 24.4 s; mid-table on Music Arena at 939±29 vocal / 894±55 instrumental, weaker in expert listening); ACE Music V1 Flash (top Chinese coverage 0.967 on 8 GB VRAM, but only vendor self-reported WSB scores); MiniMax Music 3 (best mean LCS 0.868 and good diction, but slowest at 139.8 s with mid listening scores).
- **Specialists and no-go areas**: Stable Audio 3 is instrumental only (Medium is No.2 on Music Arena instrumental at 1333±38; up to 6 minutes); Eleven Music offers sections, voice reference and inpainting (listening proxied by ElevenLabs Music v1: 998 / 1055) but costs $1.23 per usable song; Lyria 3.5 is strong on instrumental with cheap plans (Music Arena data is for the same-family 3 Pro; 3.5 itself is not listed); YuE2 tops open weights on WSB (6.73) but is CC BY-NC 4.0 and non-commercial only, with no Music Arena data.
- **How the grades are set**: each column uses its own scale, not one score. Listening synthesises public Music Arena Elo (CC BY 4.0), WSB / GroovaScore qualitative findings and vendor material (we do not assign a grade without public evidence); song quality uses WSB SongBench (high ≥ 6.5, mid 6.0–6.49); prompt adherence uses Q3O (high ≥ 4.5); diction uses WSB PER (≤ 8% high, > 10.5% low) or our local Chinese coverage (≥ 0.93 high); speed is our local ten-song run (≤ 30 s high, 30–90 s mid, > 90 s low, unmeasured —); cost is the cheapest official plan/API × 2.7 rerolls (Suno per downloaded song; local power only; ≤ $0.10 high, $0.10–0.60 mid, > $0.60 low); licence is high for MIT with no threshold, mid for paid commercial use or a revenue threshold, low for non-commercial only. "—" means no reusable data or not applicable, not bad.

## Source map and compliant reuse tiers (reviewed 30 Dec 2026)

| Source | Who · coverage | Scale and method | Licence / terms (checked 30 Dec 2026) | How we use it |
|---|---|---|---|---|
| **Music Arena** | CMU Generative Creativity Lab (G-CLef) · vocal + instrumental, open weights and proprietary | Human pairwise blind listening, Bradley-Terry Elo; public board has 9 vocal / 15 instrumental models (≥30 votes, through 31 Jul 2026); HF dataset 8,117 battles, 25.2 GB (updated 10 Aug 2026); arXiv:2507.20900 | Dataset **CC BY 4.0**, code MIT; site ToS §6 releases interaction data under CC BY 4.0 | **Reusable with credit**: we list original Elo (95% CI, votes) with attribution; matrix uses its public Elo as one input |
| **AIME** | ETH Zurich DISCO (ICASSP 2025) · 12 text-to-music models (2023–2024) | 6,000 generated songs + 500 MTG-Jamendo tracks; 15,600 pairwise comparisons, 2,500+ participants; 10-second instrumental clips | Generated audio and human evaluation **CC BY 4.0**; prompts/tags inherited from MTG-Jamendo **CC BY-NC-SA 4.0** | **Historical method reference only**: no prompt/tag or audio republishing; not used for 2026 rankings |
| **Artificial Analysis Music Arena** | Artificial Analysis (independent) · 16 vocal / 21 instrumental models (Dec 2026) | Paid panellists, Bradley-Terry Elo; ~500 prompts, 17 genres | **Personal non-commercial, no copying**: Terms §2.1/§2.2 (revised 15 Sep 2026) allow personal non-commercial access only and prohibit copying, republishing, derivative works and scraping | **Link out only**: we copy no Elo, ranks, tables or screenshots, and do not redraw its data in our matrix; commercial reuse requires written permission |
| **WildSongBench (WSB)** | m-a-p / YuE2 team · 17 systems (10 open + 7 closed) | 192 Chinese + English full-song prompts; SongBench, Q3O, MuQ-MuLan, AllMusicCaps, PER; updated 12 Sep 2026; arXiv:2609.33757 | HF card states **no open licence** (ModelScope says `other`), all rights reserved by default; arXiv paper uses arXiv non-exclusive distribution 1.0; card asks citation of YuE2 | **Limited factual citation**: excerpt 7/17 rows relevant to our candidates with version and link; no full table, prompts or audio |
| **GroovaScore (formerly MusicJudge)** | inclusionAI · 13 vocal + 6 instrumental systems (Dec 2026) | 10,532 tracks (5,335 human + 5,197 AI); 175 raters plus expert adjudication; expert 1–5 score + automatic GroovaScore; arXiv:2612.11348 | **GroovaScore Academic Research License**: non-commercial academic research only, commercial use and production deployment prohibited; redistribution requires copyright notice and full licence | **Qualitative summary only**: no 13+6 rank/score tables, no weight/data re-hosting; not used in commercial promotion |
| **SongEval** | ASLP-lab et al. · 2025 | 2,399 full songs (~140 h, Chinese + English, 9 genres); 16 professional raters; 5 aesthetic axes | **CC BY-NC-SA 4.0** (HF card; previously mislabelled as 3.0, corrected) | **Method citation only**: no data, score tables or audio copied; commercial use needs permission |
| **SongBench** | Tencent AI Lab / Shenzhen University et al. · OOD includes Suno v4.5+ and other models | 11,717 samples; 10 calibrated experts; 7 dimensions (vocal, instrument, melody, structure, arrangement, mixing, musicality); arXiv:2604.25937 | **SongBench License Terms**: free for academic/research only, **commercial use prohibited**, attribution required | **Method citation only**: SongBench numbers shown inside WSB/GroovaScore are cited from those sources in limited form; no SongBench repository tables reproduced |
| **MusicEval** | Nankai HLT + AISHELL · 21 systems / 31 TTM models from 2022–2024 | 384 prompts, 2,748 clips; 14 experts, 13,740 ratings; 2 dimensions; arXiv:2501.10811 | **CC BY-NC-SA 4.0**; commercial use requires contacting AISHELL | **Historical method reference only**: no data or score tables; not representative of 2026 models |
| **MusicPrefs** | Academic team · 7 open text-to-music models | 5,040 30-second clips; pairwise **human preference** (fidelity, musicality); first open preference dataset | HF card has **no explicit open licence** (paper calls it open-source) | **Method reference only**: no data republishing |

**Evaluation-method additions (not model leaderboards)**: **CMI-RewardBench** (arXiv:2606.17006, ICML 2026) evaluates music reward models with 110k pseudo-labelled and 4,027 expert pairs; datasets CC BY-NC-SA 4.0, code Apache 2.0. **TuneJury** (arXiv:2506.19085) is a pairwise reward model; code Apache 2.0, weights CC BY-NC 4.0, plus an Apache 2.0 PatentPending variant. Both help choose an automatic evaluator, not a generator ranking. **ACE Song Bench (ASB)** (arXiv:2612.40640, ACE Music v1 Flash) is a vendor test: 200 prompts (160 vocal songs in 30 languages + 40 instrumentals), 8 models compared, no explicit open licence; we treat it and Flash's self-reported WSB 6.58 as vendor footnotes, not independent comparison.

### Four reuse tiers and operating rules

| Tier | Sources | Our rule |
|---|---|---|
| **A · Reusable with credit** | Music Arena (CC BY 4.0); AIME generated audio and human evaluation (CC BY 4.0, excluding prompts/tags); our own runs and charts (CC BY 4.0) | Credit author/institution + licence + link + date; note changes or conversions; never imply endorsement |
| **B · Limited citation only, no republishing** | WildSongBench (no open licence), GroovaScore (academic non-commercial), SongBench (academic non-commercial), SongEval (CC BY-NC-SA 4.0), MusicEval (CC BY-NC-SA 4.0), MusicPrefs (no licence stated) | Cite only the minimum factual values or qualitative conclusions with a link; **no full tables, dataset/audio/prompt republishing, or commercial redistribution** |
| **C · No copying, link only** | Artificial Analysis (Terms §2.1/§2.2) | Name and link only; no Elo, ranks, tables, screenshots or redrawn derivatives; get written permission before commercial use |
| **D · Vendor-reported, not independent** | ACE Song Bench, ACE Music V1 Flash's self-reported WSB, official demos/specs | Footnote only, marked `*`; excluded from independent comparisons and ranking conclusions |

- **Credit format**: source name + author/institution + licence + link + access date, e.g. "Music Arena (CMU G-CLef), CC BY 4.0, accessed 2026-12-30".
- **No full-table copying**: for tiers B/C, do not bypass limits by paraphrasing or redrawing; take only the minimum facts needed for the selection conclusion.
- **Commercial use**: this page is public and may earn revenue, so we treat NC and unlicensed data conservatively; to republish commercially, ask the original author/institution for permission.
- **Not legal advice**: terms change; check the original licence before publishing; this page is not a lawyer's opinion.

## Publicly reusable Music Arena data (CC BY 4.0)

The two tables below reproduce the public Music Arena leaderboards as shown, omitting only RTF and training-data columns. Votes are through **31 Jul 2026**, and only models with ≥30 votes appear. Elo is a Bradley-Terry relative preference score (±95% confidence interval), not absolute quality, and cannot be compared directly across leaderboards. **Credit: Music Arena — Generative Creativity Lab (G-CLef), Carnegie Mellon University; licence CC BY 4.0; code MIT; paper arXiv:2507.20900.**

### Instrumental board (15 models)

| Rank | Model | Elo | 95% CI | Votes | Type |
|---:|---|---:|---:|---:|---|
| 1 | Lyria 3 Pro | 1394 | ±58 | 241 | Proprietary |
| 2 | Stable Audio 3 (Medium) | 1333 | ±38 | 444 | Open weights |
| 3 | Riffusion FUZZ v1.0 | 1225 | ±66 | 220 | Proprietary |
| 4 | Sonauto v2.2 | 1150 | ±41 | 469 | Proprietary |
| 5 | Riffusion FUZZ v1.1 | 1119 | ±43 | 452 | Proprietary |
| 6 | ElevenLabs Music v1 | 1055 | ±40 | 330 | Proprietary |
| 7 | Lyria 3 Clip | 1003 | ±74 | 85 | Proprietary |
| 8 | Sonauto v3 Preview | 950 | ±95 | 41 | Proprietary |
| 9 | Magenta RealTime (Large) | 911 | ±26 | 829 | Open weights |
| 10 | ACE-Step 1.5 Turbo (1.7B) | 894 | ±55 | 176 | Open weights |
| 11 | Stable Audio Open | 842 | ±30 | 694 | Open weights |
| 12 | MusicGen Medium | 838 | ±31 | 569 | Open weights |
| 13 | Magenta RealTime 2 (Base) | 809 | ±69 | 200 | Open weights |
| 14 | MusicGen Small | 794 | ±35 | 463 | Open weights |
| 15 | Stable Audio Open Small | 682 | ±44 | 435 | Open weights |

### Vocal board (9 models)

| Rank | Model | Elo | 95% CI | Votes | Type |
|---:|---|---:|---:|---:|---|
| 1 | Riffusion FUZZ v1.0 | 1132 | ±39 | 426 | Proprietary |
| 2 | Lyria 3 Pro | 1107 | ±30 | 581 | Proprietary |
| 3 | Riffusion FUZZ v1.1 | 1103 | ±38 | 421 | Proprietary |
| 4 | Sonauto v3 Preview | 1102 | ±46 | 157 | Proprietary |
| 5 | Lyria 3 Clip | 1019 | ±42 | 243 | Proprietary |
| 6 | ElevenLabs Music v1 | 998 | ±24 | 872 | Proprietary |
| 7 | Sonauto v2.2 | 944 | ±25 | 824 | Proprietary |
| 8 | ACE-Step 1.5 Turbo (1.7B) | 939 | ±29 | 668 | Open weights |
| 9 | ACE-Step | 656 | ±69 | 312 | Open weights |

**Reuse boundary**: Music Arena datasets and interaction data are CC BY 4.0 — reusable and adaptable with credit, a licence link and a note of changes; code is MIT. We quote the displayed scores unchanged and add our selection synthesis. AIME is also open data but only covers 2023–2024 models; we use it only as the historical starting point of open human preference and do not copy its prompts or tables.

## Other sources: limited citation or method reference only

### WildSongBench: 7 of 17 rows excerpted

| System | SongBench ↑ | Q3O ↑ | MuQ-MuLan ↑ | AllMusicCaps ↑ | PER ↓ |
|---|---:|---:|---:|---:|---:|
| YuE2 · open weights | 6.73 | 4.68 | 0.507 | 0.405 | 8.44% |
| YuE2 (best-of-8) · open weights | 6.96 | 4.70 | 0.505 | 0.398 | 9.79% |
| Mureka 9 · proprietary | 6.94 | 4.64 | 0.439 | 0.410 | 11.69% |
| Suno v5.5 · proprietary | 6.71 | 4.59 | 0.509 | 0.392 | 5.96% |
| Suno v6 · proprietary | 6.56 | 4.63 | 0.492 | 0.430 | 7.58% |
| MiniMax Music 3 · open weights | 6.28 | 4.44 | 0.393 | 0.361 | 6.27% |
| ACE-Step 1.5 · open weights | 6.01 | 4.58 | 0.437 | 0.387 | 7.46% |

- **Citation note**: only 7 rows relevant to our 10 candidates are excerpted; the full 17-system table is in the Hugging Face dataset card and paper (arXiv:2609.33757, updated 12 Sep 2026). We **do not republish the full table, prompts or audio**. The WSB data card declares no open licence (ModelScope says `other`), so we treat it as limited factual citation.
- **Metrics**: SongBench is the mean of 7 quality dimensions (1–10), Q3O is prompt adherence (0–5), MuQ-MuLan and AllMusicCaps are audio-text similarity, and PER is phoneme error rate (lower is better). Each system keeps its own candidate-selection protocol; **it is not a matched-compute comparison**.
- **Reading it**: YuE2 leads open weights on WSB (6.73; best-of-8 6.96) but its weights are CC BY-NC 4.0; commercially usable open weights are MiniMax Music 3 (6.28) and ACE-Step 1.5 (6.01). ACE Music V1 Flash's 6.58 is vendor-reported under a different protocol and is not merged.

### GroovaScore (formerly MusicJudge): qualitative summary only

GroovaScore (inclusionAI; formerly MusicJudge; arXiv:2612.11348, Dec 2026) covers 10,532 tracks (5,335 human + 5,197 AI), with 175 raters plus expert adjudication across 13 vocal systems (32 songs each) and 6 instrumental systems (48 songs each). The paper's expert 1–5 conclusions: **vocals — Suno V5.5 is highest, with Suno V6 and Mureka V9.5 close behind; among open weights, MiniMax Music 3 is best, then YuE2, while ACE-Step 1.5 trails. Instrumental — Mureka V9.5, Suno V6 and Lyria 3 Pro lead; Stable Audio 3 Medium is mid-table and ACE-Step 1.5 last.** The paper also warns that automatic metrics diverge from experts (a high automatic score is not a high expert score), so automatic scores only shortlist candidates.

**Licence and our handling**: GroovaScore code/weights use the **GroovaScore Academic Research License** — non-commercial academic research only, commercial use and production deployment prohibited; redistribution requires the copyright notice and full licence. We therefore **do not reproduce its 13+6 rank or score tables**, and keep only the qualitative summary above with links to the paper and model card. For commercial use, assess the licence separately.

### Other credible academic benchmarks (method citation only)

| Source | Scale and method | Models | Licence / reuse | How we use it |
|---|---|---|---|---|
| **SongEval** (arXiv:2505.10793) | 2,399 full songs (~140 h, Chinese + English, 9 genres); 16 professional raters; 5 aesthetic axes | 2025-era models | CC BY-NC-SA 4.0 (HF card) | Cite method and scale of full-song human aesthetics only; no data or scores |
| **SongBench** (arXiv:2604.25937) | 11,717 samples; 10 calibrated experts; 7 dimensions; OOD includes DiffRhythm 2, HeartMuLa, ACE-Step 1.5, MiniMax, Mureka, Suno v4.5+ | Includes 2026 models | SongBench License Terms: academic/research only, commercial prohibited, attribution required | Method only; SongBench numbers in WSB/GroovaScore are cited from those sources in limited form |
| **MusicEval** (arXiv:2501.10811) | 384 prompts, 2,748 clips, 21 systems (31 TTM models); 14 experts, 13,740 ratings; 2 dimensions | 2022–2024 TTM models | CC BY-NC-SA 4.0; commercial use via AISHELL | Historical method reference only; not used for 2026 ranking |
| **MusicPrefs** (arXiv:2503.16669) | 5,040 30-second clips; pairwise **human preference** (fidelity, musicality) across 7 open TTM models | 7 open TTM models | HF card states no explicit licence (paper calls it open-source) | Method only; no data republishing |
| **CMI-RewardBench** (arXiv:2606.17006) | 110k pseudo-labels + 4,027 expert pairs; evaluates music reward models | Reward models (not generators) | Data CC BY-NC-SA 4.0; code Apache 2.0 | Evaluation-method reference, not a model board |
| **TuneJury** (arXiv:2506.19085) | Pairwise reward model; 15 datasets, 150k pairwise instances | Reward models (not generators) | Code Apache 2.0; weights CC BY-NC 4.0; Apache 2.0 PatentPending variant | Automatic-evaluation reference, not a model board |
| **ACE Song Bench (ASB)** (arXiv:2612.40640) | 200 prompts (160 vocal songs in 30 languages + 40 instrumentals); 8 models compared | ACE Music V1 Flash et al. | No explicit open licence; vendor-run | Vendor footnote only; excluded from independent comparisons |

## Capability × cost: one table (list prices 29 Dec 2026, reviewed 30 Dec 2026)

| Model | Public listening evidence (no restricted data) | Official API (per song) | Subscription equivalent (per song) | Thresholds and limits |
|---|---|---|---|---|
| Mureka V9.6 | WSB Mureka 9 SongBench 6.94; expert summary has V9.5 near the top on vocal/instrumental | $0.15 (your lyrics) · $0.50 (prompt only) | Premier $30 → $0.0225 | Prepaid from $10 (1 concurrent); $1,000 for higher tier |
| ACE Music v1 | Thin independent public data (vendor demo/self-report only) | $0.12 (prepaid) | Creator $9.90 → $0.02 | Free 4 songs/day (non-commercial) |
| Suno v6 | WSB SongBench 6.56; expert summary puts V6 top-two vocal and No.2 instrumental | No public API (invited beta only) | Pro $10 → $0.50/downloaded song | Monthly downloads: Pro 20 / Premier 60; free tier non-commercial |
| Lyria 3.5 | Music Arena (3 Pro proxy): vocal 1107±30 / instrumental 1394±58; expert summary puts 3.5 top-five vocal | $0.08 (Lyria 4 is $0.10) | Starter $8 → $0.013 | Edits extra (Lyria 4 $0.10 each) |
| Eleven Music v2.5 | Music Arena (v1 proxy): vocal 998±24 / instrumental 1055±40 | $0.15 per minute (≈ $0.45 per song) | See vendor tiers | Sections, voice reference, partial re-generation |
| MiniMax Music 3.0 | WSB 6.28; best open-weights vocal in expert summary | $0.15 (closed to new users) | Audio Pro $99 → $0.01 | API closed to new users since 20 Aug 2026; runs locally |
| Stable Audio 3 L / M | Music Arena instrumental: Medium 1333±38 (No.2); Large not listed | $0.26 per generation (≤ 6 min) | Solo from $12/month | Instrumental only |
| TemPolor v4.9 | No independent public test (not in this matrix) | $0.04 per call (prepaid from $100) | Ultra $29.99 | About 300 songs/day cap |

Subscription equivalents assume the plan is used in full (price ÷ songs included): Mureka Premier $30 → 1,333 songs ($0.0225), Pro $10 → 333 songs ($0.03); ACE Creator $9.90 → 500 songs ($0.02), Artist annual $16.58 → 1,250 songs ($0.013); Suno Pro annual $8 → $0.40 per downloaded song and Premier annual $24 → $0.40 (monthly $10 / $30 both $0.50), Platinum 120 songs/month; Lyria Flow Music Member $64 → 6,000 songs ($0.011; annual $48 → $0.008); MiniMax Audio Pro $99 → 10,000 songs ($0.01); Stable Audio Solo $12/month includes 660 credits; Eleven Music 3 minutes ≈ $0.45; TemPolor Ultra about 300 songs/day.

**Put rerolls into the cost: cost per usable song = list price × mean attempts.** In our ten-song same-lyric run (28 Dec 2026), only 11 of 30 first-pass songs cleared the screen; the other 19 were rerolled with new seeds, so each usable song took about 2.7 generations. At 2.7×, the API prices above become: Lyria 3.5 $0.08 → about $0.22; ACE Music v1 $0.12 → about $0.33; Mureka V9.6 (your lyrics) $0.15 → about $0.41; Eleven Music (3 minutes) $0.45 → about $1.23. Subscription tiers: MiniMax Audio Pro $0.01 → about $0.03, ACE Creator $0.02 → about $0.05, Mureka Premier $0.0225 → about $0.06. Suno credits cost only $0.012–0.02 per generation, but downloads (20–120 per month) work out at $0.40–0.50 per downloaded song, and rerolls cannot bypass the download cap. **Caveat: ten Chinese folk songs on one machine is a small sample; 2.7× is a budget buffer, not an industry constant.**

## Local engines: licence and our measurements

| Engine | Licence / free commercial terms | WSB SongBench (limited citation) | Music Arena Elo (vocal / instrumental) | Ten-song run (coverage / LCS / per song) |
|---|---|---|---|---|
| ACE-Step 1.5 XL Turbo | MIT, no threshold | 6.01 | 939±29 / 894±55 (Turbo 1.7B) | 0.930 / 0.837 / 24.4 s |
| ACE Music V1 Flash | Revenue < $500k; show ACE Music with a link in public products; no generation service to others | 6.58 (self-reported) | — / — | 0.967 / 0.861 / 36.8 s |
| MiniMax Music 3 | Revenue up to $20M; display MiniMax-Music3; mark AI generation | 6.28 | — / — | 0.953 / 0.868 / 139.8 s |
| Stable Audio 3 Medium | Revenue under $1M | — (instrumental) | — / 1333±38 | — |
| YuE2-3B | CC BY-NC 4.0, non-commercial only | 6.73 (best-of-8 6.96) | — / — | — (case long song 111.44 s) |

- In one line: ACE-Step 1.5 has no threshold, is fastest and sits mid-table on Music Arena; ACE Music V1 Flash has the highest coverage and runs on 8 GB VRAM; MiniMax Music 3 has the highest mean LCS with songs around 113 s; Stable Audio 3 is instrumental only (up to 6 minutes) and Medium is No.2 on Music Arena instrumental; YuE2 has the best open-weights WSB score (6.73; best-of-8 6.96) but is non-commercial long songs only.
- Locally you pay only for power and hardware: at 150–200 W and ¥0.6 per kWh, a 24.4 s song costs about ¥0.0008–0.001 and a 139.8 s song about ¥0.005; the real cost is the GPU and your time.

## Five-step selection method

```image
{"src":"assets/images/model-select-5steps-en.svg","alt":"Five steps from sources to a choice: four credible source types (Music Arena CC BY 4.0, AIME, WSB / GroovaScore, AA / SongEval / SongBench) with their reuse rules, then licence gate, deliverable, credible scores, usable-song cost and your own blind test, landing on local defaults ACE-Step 1.5 XL Turbo, ACE Music V1 Flash and MiniMax Music 3, and cloud top tier Suno v6 and Mureka V9.6.","alt_en":"Five steps from sources to a choice: four credible source types (Music Arena CC BY 4.0, AIME, WSB / GroovaScore, AA / SongEval / SongBench) with their reuse rules, then licence gate, deliverable, credible scores, usable-song cost and your own blind test, landing on local defaults ACE-Step 1.5 XL Turbo, ACE Music V1 Flash and MiniMax Music 3, and cloud top tier Suno v6 and Mureka V9.6.","caption":"Original diagram: licence tiers for credible sources and the five-step selection method; data and prices as of 30 Dec 2026.","caption_en":"Original diagram: licence tiers for credible sources and the five-step selection method; data and prices as of 30 Dec 2026.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

- **Step 1 · Pass the licence gate**: no threshold → ACE-Step 1.5 XL Turbo (MIT); revenue under US$500k → ACE Music V1 Flash; under US$1M and instrumental only → Stable Audio 3; up to US$20M → MiniMax Music 3; CC BY-NC YuE2 is non-commercial only; for closed models check subscription and API commercial terms (for example Suno's free tier is not for commercial use).
- **Step 2 · Write down the deliverable**: vocal song or instrumental? Chinese or English? How long? Stems, MIDI or scores? Batch API? Local and private? Use the answers as filters.
- **Step 3 · Shortlist with credible sources**: start with the reusable Music Arena public Elo where models are covered; then use WSB SongBench / Q3O / PER and the GroovaScore qualitative summary for song quality, prompt adherence, diction and expert taste; listen to 10 seconds first and let automatic scores only shortlist. Remember: automatic metrics diverge from experts and are not the final word.
- **Step 4 · Work out the cost**: first the usable-song cost (list price × mean attempts), then the caps (Suno downloads, API concurrency tiers and prepaid thresholds). For volume on a budget, the lowest subscription equivalents are MiniMax Audio Pro ($0.01 per song), Lyria Flow Member ($0.011, $0.008 annual), ACE Creator ($0.02) and Mureka Premier ($0.0225).
- **Step 5 · Run your own blind test with ten prompts**: same lyrics and style prompt, 1–2 songs per candidate, hide the model names and vote A/B, and log coverage and first-word time with ASR. Keep two: one pick and one backup.

## Direct answers by situation

| Your situation | Pick first | Backup / cheaper | Why |
|---|---|---|---|
| Individual or small team, no threshold, 24 GB local | ACE-Step 1.5 XL Turbo | ACE Music V1 Flash | MIT; 24.4 s/song; coverage 0.930; Music Arena 939/894 mid-table |
| Chinese diction first, revenue under $500k | ACE Music V1 Flash | ACE-Step 1.5 XL Turbo | Coverage 0.967; 3/10 flagged |
| Revenue up to $20M, top mean LCS locally | MiniMax Music 3 | ACE Music V1 Flash | Mean LCS 0.868; songs 112.8 s |
| Top-tier listening, willing to pay | Suno v6 / Mureka V9.6 | ACE Music v1 (thin public data; trial first) | WSB + expert summary + public data synthesis; not a single-board rank |
| Batch API access | ACE Music v1 $0.12; Lyria 3.5 $0.08; Mureka V9.6 $0.15 | Lyria 4 $0.10 (with edits) | Vendor list prices, Dec 2026 |
| Instrumental only | Online Suno v6 / Mureka V9.6; local Stable Audio 3 Medium | Lyria 3 Pro / 3.5 | Music Arena instrumental (Lyria 3 Pro, Stable Audio 3 Medium lead) + expert summary + licence |
| Stems, MIDI or scores | Mureka Premier; ACE Music Creator / Artist; Suno Premier with Suno Studio | — | Vendor pages, Dec 2026 |
| Non-commercial, 110-second songs | YuE2-3B | — | WSB 6.73; CC BY-NC 4.0 |
| Cheapest volume (subscription) | MiniMax Audio Pro $0.01/song | Lyria Flow Member $0.011; ACE Creator $0.02; Mureka Premier $0.0225 | Plans used in full |

## Method notes, limits and reuse

- **Reviewed 30 Dec 2026**: all licences and terms are governed by their original texts; this is selection analysis, not legal advice. Prices were fetched 23–29 Dec 2026; converted prices assume full use of a plan and exclude tax and failed requests.
- **Music Arena**: CC BY 4.0 (dataset and interaction data); we quote the public board's Elo, 95% CI, votes and model type with credit "Music Arena (CMU G-CLef), CC BY 4.0", paper arXiv:2507.20900. Votes run through 31 Jul 2026 and do not cover late-2026 models.
- **AIME**: generated audio and human evaluation CC BY 4.0; prompts/tags inherited from MTG-Jamendo CC BY-NC-SA 4.0; used only as historical method reference; no prompt, tag or audio republishing.
- **Artificial Analysis**: terms of use (revised 15 Sep 2026) §2.1/§2.2 allow personal non-commercial access only and prohibit copying, republishing, derivative works and scraping; this page **copies no Elo, ranks, tables or screenshots and does not redraw its data in the matrix** — it keeps a name and link only; for the full tables go to the official site.
- **WildSongBench**: arXiv:2609.33757, updated 12 Sep 2026; the HF data card declares no open licence (ModelScope says `other`); we excerpt only 7/17 rows as limited factual citation with credit, and do not republish the full table, prompts or audio.
- **GroovaScore (formerly MusicJudge)**: arXiv:2612.11348; GroovaScore Academic Research License is non-commercial academic research only and prohibits commercial use and production deployment; we give a qualitative summary only, do not reproduce rank/score tables, and do not re-host weights or data.
- **SongEval**: CC BY-NC-SA 4.0 (HF card; old 3.0 note corrected); **SongBench**: Tencent SongBench License Terms, academic/research only and commercial prohibited; **MusicEval**: CC BY-NC-SA 4.0; **MusicPrefs**: no explicit licence on the HF card; all are method citations only, with no data republishing.
- **Our runs and charts**: ten same-lyric songs, three engines, one machine and one time window — a small sample; the 2.7× reroll factor is only a budget buffer, not an industry constant. Matrix and five-step diagram are original midicn charts under CC BY 4.0.
- On this site: [Local AI Music Model Benchmark (Dec 2026)](../local-music-model-bench-2026-12/), [Model comparison matrix](../ai-model-matrix/), [Local Production Pipelines](../pipeline/index/).

## Related entries

See also: [[glossary:licensing]], [[glossary:stems]], [[glossary:sync-license]].
:::

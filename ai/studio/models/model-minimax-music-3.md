---
id: "studio/models/model-minimax-music-3"
site: "ai"
cat: "M"
title: "MiniMax Music 3：高分但慢，商用先读条件"
title_en: "MiniMax Music 3: top scores, slow runs, conditional commercial use"
summary: "均分44.0、自动首选最多；单首约108秒，年营收超2000万美元需另行授权。"
summary_en: "Averages 44.0 with the most automated picks, about 108 seconds per track, and a licence needed above USD 20 million revenue."
level: standard
tags: ["AI音乐工坊", "模型图鉴", "MiniMax Music 3", "社区许可", "本地模型"]
tags_en: ["ai music studio", "model profile", "MiniMax Music 3", "community licence", "local model"]
alias: ["MiniMax Music 3", "MiniMax-Music3", "minimax-music-3"]
order: 951
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/site-data/licenses.json
  - https://huggingface.co/MiniMaxAI/MiniMax-Music3
updated: 2027-01-02
example_mode: "references"
example_basis: "许可条件来自 licenses.json 中 MiniMax-Music3 LICENSE 快照；评分与耗时来自 batch-01/summary.json 与 library.json（2026-12-30）。"
reviewed_on: 2026-12-30
next_review: 2027-06-28
freshness: current
source_level: B
content_type: article
---

::: zh
**MiniMax Music 3** 是 batch-01 里“听感代理分”第一梯队的模型：10 首人声与器乐主题平均 44.0 分，拿到 6 个主题的公开首选，比 ACE-Step 1.5 XL Turbo 多两个。但它也是最慢、许可条件最多的一个——生成一首要约 108 秒，商用前必须逐条核对门槛与署名。

```image
{"src":"assets/images/studio-model-pool.svg","alt":"四个本地音乐模型对比卡：MiniMax Music 3 为社区许可、batch-01 平均 44.0 分、平均生成 108.1 秒。","alt_en":"Four model cards: MiniMax Music 3 is community-licensed, averages 44.0 in batch-01 and takes 108.1 seconds per track.","caption":"自绘示意图：MiniMax Music 3 的 batch-01 表现——分数高、公开首选最多，但耗时约为 ACE-Step 的 4.8 倍。","caption_en":"Original diagram: MiniMax Music 3 in batch-01 — high scores and the most public picks, at about 4.8 times the generation time of ACE-Step.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 模型定位：把时间换成质量

在 batch-01 的 10 个主题里，MiniMax Music 3 与 ACE-Step 1.5 XL Turbo 同题同提示词生成，人声与器乐都参与。结果它拿到 5 个自动首选、6 个公开首选：器乐主题中它在多个主题上分数领先。它的代价是时间：10 首合计 1081.2 秒，平均 108.1 秒，约占整批模型推理时间的六成。

所以它更适合被当作**精修和对照模型**：先用快模型试主题与歌词，再用它跑两条候选做对比；或者在器乐、氛围、编曲层次要求高的主题上直接用它。不要在每个主题上都先跑它，否则大批量生产会被单首两分钟拖慢。

## 许可与商用条件：三条硬约束

MiniMax Music 3 使用 MiniMax-Music3 Community License，属于“允许免费商用但附条件”。根据仓库保存的许可快照，必须同时满足：

1. **显著署名**：产品、服务或发行界面要展示 “MiniMax-Music3”。
2. **营收门槛**：你及关联方年度总收入超过 2000 万美元（USD 20,000,000）时，须事先取得 MiniMax 书面授权（api@minimax.io）。
3. **服务化义务**：向第三方提供可生成输出的产品或托管服务时，要部署并维护防止违规使用的技术与管理保障措施（§4）。

此外，分发时要保留版权与许可声明，遵守 Exhibit A 可接受使用政策，不侵犯第三方知识产权。建议同时标注 AI 生成；不保证独占版权。如果你所在团队年收入接近或超过门槛，先联系授权再商用，不要等到发行后补。

## batch-01 实测数字怎么读

| 指标 | 数值 | 读法 |
|---|---|---|
| 覆盖主题 | 10 个主题 10 首 | 与人声、器乐主题都同题对照 |
| 12 项 QA | 10/10 PASS | 硬门禁全部通过 |
| 平均代理分 | 44.0 / 50 | 仅比 ACE-Step 低 0.4，处第一梯队 |
| 自动首选 / 公开首选 | 5 / 6 | 公开首选最多；6 个主题由它领跑（19-01 为顺延） |
| 平均生成 | 108.1 秒 | 约为 ACE-Step 的 4.8 倍；10 首合计 18 分钟 |
| 登记权重 | 11.10 GiB | 44.1 kHz 原生输出，权重体积小于 ACE-Step |
| 下载状态 | 10 首全部 open | 可直接试听与下载 |

平均分只差 0.4，说明“它明显更好”并不成立；真正的差别在具体主题和听感取向上。把它与快模型配对，用同题对比页直接切换试听，比只看均分可靠。

## 在工坊四条通道里怎么用

- **现成素材**：`studio.midicn.com/library.html?model=minimax-music-3` 可按模型筛选 10 首开放曲目。
- **在线工作台**：`studio.midicn.com/workbench/?model=minimax-music-3` 自动载入该模型最高分开放曲目作为配乐起点。
- **本地部署**：权重登记 11.10 GiB，24 GB 显存档可跑；单首 108 秒，批量跑要预留排队时间。原生 44.1 kHz，导出与母带按管线重采样到 48 kHz。
- **第三方 API**：如服务商提供兼容端点，填 Base URL、模型名与 Key；工作台只做浏览器直连，不代付费、不保存你的 Key。

## 适合谁，不适合谁

**适合**：对编曲层次和听感有更高要求、愿意等待的创作者；器乐主题需要多一个强对照的团队；年营收远低于 2000 万美元、能在界面写明 MiniMax-Music3 的个人与小团队。

**不适合**：需要几分钟内批量试几十个主题的探索阶段；不能展示指定署名的发布场景；年营收超过 2000 万美元又未取得书面授权的商业项目。

对照阅读：[ACE-Step 1.5 XL Turbo](../model-ace-step-1-5-xl-turbo/)，或到 [许可与使用](../../license-and-use/) 看四模型并排条款。
:::

::: en
**MiniMax Music 3** is one of the highest-scoring models in batch-01 by acoustic proxy: ten vocal and instrumental tracks averaged 44.0 and it earned the public best-pick on six themes, two more than ACE-Step 1.5 XL Turbo. It is also the slowest and the most conditional on licensing — about 108 seconds per track, and commercial use requires checking attribution and revenue thresholds first.

```image
{"src":"assets/images/studio-model-pool.svg","alt":"Four local model cards: MiniMax Music 3 is community-licensed, averages 44.0 in batch-01 and takes 108.1 seconds per track.","alt_en":"Four model cards: MiniMax Music 3 is community-licensed, averages 44.0 in batch-01 and takes 108.1 seconds per track.","caption":"Original diagram: MiniMax Music 3 in batch-01 — high scores and the most public picks, at about 4.8 times the generation time of ACE-Step.","caption_en":"Original diagram: MiniMax Music 3 in batch-01 — high scores and the most public picks, at about 4.8 times the generation time of ACE-Step.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Model positioning: trading time for quality

Across the ten batch-01 themes, MiniMax Music 3 ran the same brief and prompt as ACE-Step 1.5 XL Turbo, covering both vocal and instrumental themes. It earned five automated picks and six public picks, leading several instrumental themes. The price is time: 1081.2 seconds for ten tracks, 108.1 seconds on average, about 60% of the batch's total inference time.

That makes it a **polish and comparison model**: explore themes and lyrics with a faster model, then run two candidates here, or use it directly on instrumental and arrangement-heavy themes. Do not start every theme with it if you value batch throughput — two minutes per track adds up quickly.

## Licence and commercial conditions: three hard constraints

MiniMax Music 3 uses the MiniMax-Music3 Community License: free commercial use with conditions. Per the licence snapshot stored in the repository:

1. **Prominent attribution**: display “MiniMax-Music3” in the product, service or distribution interface.
2. **Revenue threshold**: if you and affiliates exceed USD 20,000,000 in annual revenue, obtain prior written permission from MiniMax (api@minimax.io).
3. **Serving obligations**: when offering a generation-capable product or hosted service to third parties, deploy and maintain technical and administrative safeguards against misuse (§4).

Keep the copyright and licence notices, follow Exhibit A acceptable-use policy, and do not infringe third-party rights. Label outputs as AI-generated; exclusivity is not guaranteed. If your team is close to the threshold, secure permission before release.

## Reading the batch-01 numbers

| Metric | Value | Reading |
|---|---|---|
| Themes covered | 10 tracks across 10 themes | Same-brief comparison on both vocal and instrumental themes |
| 12 QA checks | 10/10 PASS | All hard gates passed |
| Mean proxy score | 44.0 / 50 | Near the top across the ten, only 0.4 behind ACE-Step |
| Automated / public picks | 5 / 6 | Most public picks; led six themes (19-01 by fallback) |
| Mean generation | 108.1 s | About 4.8× ACE-Step; 18 minutes for ten tracks |
| Registered weights | 11.10 GiB | Native 44.1 kHz output; smaller than ACE-Step |
| Release status | All 10 open | Ready to audition and download |

A 0.4 mean-score gap does not mean “clearly better”; differences are theme-specific. Pair it with a faster model and switch between same-brief comparison players rather than relying on the average alone.

## Using it through the four studio channels

- **Ready assets**: `studio.midicn.com/library.html?model=minimax-music-3` filters the ten open tracks.
- **Workbench**: `studio.midicn.com/workbench/?model=minimax-music-3` loads its highest-scoring open track as the score.
- **Local deployment**: 11.10 GiB registered weights fit the 24 GB tier. Budget queue time for 108-second generations. Native 44.1 kHz is resampled to 48 kHz by the mastering pipeline.
- **Third-party API**: with a compatible endpoint, fill the Base URL, model name and key; the workbench connects from your browser and never stores or pays for keys.

## Who it is for — and who it is not

**Good for** creators who value arrangement depth and are willing to wait, teams comparing instrumental themes, and individuals or small companies well below USD 20 million revenue that can display the MiniMax-Music3 attribution.

**Less suitable** for rapid exploration of dozens of themes, releases that cannot show the required attribution, or projects over the revenue threshold without written permission.

Read [ACE-Step 1.5 XL Turbo](../model-ace-step-1-5-xl-turbo/) next, or compare all four in [licence and use](../../license-and-use/).
:::

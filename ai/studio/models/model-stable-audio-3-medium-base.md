---
id: "studio/models/model-stable-audio-3-medium-base"
site: "ai"
cat: "M"
title: "Stable Audio 3 Medium Base：只做器乐的快速对照"
title_en: "Stable Audio 3 Medium Base: the fast instrumental comparison"
summary: "仅器乐；均分41.2、17.6秒最快；商用需注册标注Stability AI。"
summary_en: "Instrumental only; six tracks average 41.2 in 17.6 seconds; commercial use needs registration and a Powered by Stability AI credit."
level: standard
tags: ["AI音乐工坊", "模型图鉴", "Stable Audio 3", "器乐", "Stability AI"]
tags_en: ["ai music studio", "model profile", "Stable Audio 3", "instrumental", "Stability AI"]
alias: ["Stable Audio 3 Medium Base", "stable-audio-3-medium-base", "Stable Audio 3"]
order: 953
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/site-data/licenses.json
  - https://huggingface.co/stabilityai/stable-audio-3-medium-base
updated: 2027-01-02
example_mode: "references"
example_basis: "许可条款来自 Stability AI Community License 与 NOTICE 快照；batch-01 6 首器乐统计来自 batch-01/summary.json 与 library.json（2026-12-30）。"
reviewed_on: 2026-12-30
next_review: 2027-06-28
freshness: current
source_level: B
content_type: article
---

::: zh
**Stable Audio 3 Medium Base** 在四模型池里定位很清楚：**只做纯器乐**，不参与任何带歌词的人声主题；batch-01 里只跑了 6 个器乐主题，6 首全部 open。它平均 17.6 秒生成，是四个模型里最快的，平均代理分 41.2，适合当器乐主题的快速基线与风格对照。

```image
{"src":"assets/images/studio-model-pool.svg","alt":"四个本地音乐模型对比卡：Stable Audio 3 Medium Base 仅器乐、batch-01 6 首平均 41.2 分、平均生成 17.6 秒。","alt_en":"Four model cards: Stable Audio 3 Medium Base is instrumental-only, scores 41.2 across six batch-01 tracks and takes 17.6 seconds per track.","caption":"自绘示意图：Stable Audio 3 Medium Base 的 batch-01 结果——6 首器乐、17.6 秒最快，但无自动首选。","caption_en":"Original diagram: Stable Audio 3 Medium Base in batch-01 — six instrumental tracks, fastest at 17.6 seconds, no automated picks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 模型定位：器乐与氛围的快速基线

它原生 44.1 kHz，使用 Base 权重，采样步数约 50，擅长纯器乐、氛围铺底与声音纹理。它**不支持人声与歌词**：所以 4 个人声主题根本不调用它，10 个主题里它只出现在 6 个器乐主题，每主题 1 首共 6 首。6 首平均 41.2 分，没有拿到任何主题的自动首选或公开首选，但单首 17.6 秒的速度让它成为非常有价值的“第一版参考”。

为什么不是最强却仍留在池里？因为同题对比需要不同取向：它在频谱平衡和起音密度上表现稳定，当其他模型把器乐做得太满或太吵时，它的版本能作为干净基线；当主题需要大量氛围铺底时，它也常常是最省时间的选择。另一个重要原因：**严禁使用蒸馏版**。管线只登记 Base 权重，任何以 `stable_audio_3_medium` 为文件名的蒸馏权重要求不进入主轴。

## 许可与商用条件：注册 + 署名 + 100 万门槛

Stable Audio 3 Medium Base 使用 Stability AI Community License，允许一定条件下免费商用：

1. **营收门槛**：研究与非商用免费；个人及关联方合计年收入低于 100 万美元可免费商用；超过 100 万美元许可终止，须向 stability.ai/enterprise 申请企业授权。
2. **注册**：商用用途须在 https://stability.ai/community-license 注册。
3. **署名与随附材料**：分发或基于其提供服务时，附许可副本与 NOTICE，并在网站、界面、博客或文档显著展示 “Powered by Stability AI”。NOTICE 文本为：“This Stability AI Model is licensed under the Stability AI Community License, Copyright © Stability AI Ltd. All Rights Reserved”。
4. **禁止用途**：不得用模型或其输出创建、改进其他基础生成式模型，遵守可接受使用政策；建议标注 AI 生成，不保证独占版权。

只做个人试听不需要注册；一旦你要把输出放进带商业目的的产品、客户交付或站点，先完成注册并放好署名。

## batch-01 实测数字怎么读

| 指标 | 数值 | 读法 |
|---|---|---|
| 覆盖主题 | 6 个器乐主题各 1 首 | 不参与人声主题，不是缺陷而是能力边界 |
| 12 项 QA | 6/6 PASS | 硬门禁全部通过 |
| 平均代理分 | 41.2 / 50 | 低于前三名，但作为基线稳定 |
| 自动首选 / 公开首选 | 0 / 0 | 未在任何主题领先，不等于不可用 |
| 平均生成 | 17.6 秒 | 四模型最快；6 首合计仅 105.4 秒 |
| 登记权重 | 9.69 GiB | Medium Base；须与蒸馏版区分 |
| 下载状态 | 6 首全部 open | 可直接试听与下载 |

这组数字提醒我们：分数不是唯一指标。一个从不拿第一、却能在 18 秒内给出干净器乐基线的模型，对工作流的价值不在“冠军”，而在“用最低成本确认方向”。

## 在工坊四条通道里怎么用

- **现成素材**：`studio.midicn.com/library.html?model=stable-audio-3-medium-base` 筛选 6 首开放器乐。
- **在线工作台**：`studio.midicn.com/workbench/?model=stable-audio-3-medium-base` 载入其最高分开放曲目；也可在器乐主题的对比页与另外三个模型互切。
- **本地部署**：权重 9.69 GiB，24 GB 档轻松跑；采样步数较高但单首仍最快。44.1 kHz 输出会由母带链重采样到 48 kHz。
- **第三方 API**：若经第三方端点调用，确认服务商已取得相应授权；工作台不代收费、不存 Key。

## 适合谁，不适合谁

**适合**：做纯器乐、氛围、背景音乐与音色设计的人；需要快速给器乐主题定方向的内容团队；想用低成本基线判断其他模型是否“过度编曲”的对比者。

**不适合**：任何需要人声或歌词演唱的主题；年收入超过 100 万美元又未取得企业授权的商业项目；把 Base 权重和蒸馏版权重混用的人。

延伸阅读：[MiniMax Music 3](../model-minimax-music-3/)（器乐强对照）与 [AI 音乐工坊的 S0–S6 流程](../../how-it-works/)。
:::

::: en
**Stable Audio 3 Medium Base** has a clear place in the four-model pool: **instrumentals only**, with no sung lyrics or vocal themes. It ran six instrumental tracks in batch-01, all open, at 17.6 seconds each — the fastest of the four — with a mean proxy score of 41.2. Treat it as a fast instrumental baseline and texture reference.

```image
{"src":"assets/images/studio-model-pool.svg","alt":"Four local model cards: Stable Audio 3 Medium Base is instrumental-only, scores 41.2 across six batch-01 tracks and takes 17.6 seconds per track.","alt_en":"Four model cards: Stable Audio 3 Medium Base is instrumental-only, scores 41.2 across six batch-01 tracks and takes 17.6 seconds per track.","caption":"Original diagram: Stable Audio 3 Medium Base in batch-01 — six instrumental tracks, fastest at 17.6 seconds, no automated picks.","caption_en":"Original diagram: Stable Audio 3 Medium Base in batch-01 — six instrumental tracks, fastest at 17.6 seconds, no automated picks.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Model positioning: a fast instrumental baseline

It outputs native 44.1 kHz, uses Base weights and around 50 sampling steps, and is strongest at instrumentals, ambient beds and sound texture. It **cannot produce vocals or sung lyrics**, so the four vocal themes never call it. In batch-01 it ran once on each of the six instrumental themes, six tracks in total, averaging 41.2 with no automated or public picks, yet 17.6 seconds per track makes it a valuable first-pass reference.

Why keep a model that never wins? Same-brief comparison needs contrasting priors: its spectral balance and transient density are steady, so when other models over-arrange an instrumental, it offers a clean baseline; for ambient beds it is often the fastest way to check a direction. Another essential rule: **distilled weights are forbidden**. The pipeline registers only the Medium Base weights; any distilled file named `stable_audio_3_medium` must not enter the main line.

## Licence and commercial conditions: registration, credit and a USD 1M threshold

Stable Audio 3 Medium Base uses the Stability AI Community License, with conditional free commercial use:

1. **Revenue threshold**: free for research and non-commercial use; free commercial use for individuals and affiliates below USD 1,000,000 annual revenue; above that the licence terminates and an enterprise licence is required via stability.ai/enterprise.
2. **Registration**: commercial use must register at https://stability.ai/community-license.
3. **Credit and accompanying materials**: when distributing or offering services based on the model, include the licence copy and NOTICE, and prominently display “Powered by Stability AI” on sites, interfaces, blogs or docs. The NOTICE reads: “This Stability AI Model is licensed under the Stability AI Community License, Copyright © Stability AI Ltd. All Rights Reserved”.
4. **Prohibited uses**: do not use the model or its outputs to create or improve other foundation generative models; follow the acceptable-use policy. Label AI-generated output; exclusivity is not guaranteed.

Personal listening needs no registration. Once outputs enter a commercial product, client delivery or site, register first and place the credit.

## Reading the batch-01 numbers

| Metric | Value | Reading |
|---|---|---|
| Themes covered | 6 tracks, one per instrumental theme | Excluded from vocal themes by capability, not by failure |
| 12 QA checks | 6/6 PASS | All hard gates passed |
| Mean proxy score | 41.2 / 50 | Behind the top three, stable as a baseline |
| Automated / public picks | 0 / 0 | Never led a theme, but still useful |
| Mean generation | 17.6 s | Fastest; only 105.4 seconds for all six |
| Registered weights | 9.69 GiB | Medium Base; must be distinguished from distilled files |
| Release status | All 6 open | Ready to audition and download |

The numbers show that score is not the only measure. A model that never ranks first but returns a clean instrumental baseline in 18 seconds is valuable for confirming direction at minimal cost.

## Using it through the four studio channels

- **Ready assets**: `studio.midicn.com/library.html?model=stable-audio-3-medium-base` filters the six open instrumentals.
- **Workbench**: `studio.midicn.com/workbench/?model=stable-audio-3-medium-base` loads its highest-scoring open track; switch between all four models on instrumental theme pages.
- **Local deployment**: 9.69 GiB fits the 24 GB tier comfortably. Despite more sampling steps it is still the fastest per track. Its 44.1 kHz output is resampled to 48 kHz in mastering.
- **Third-party API**: if calling it via a provider, confirm the provider's licence coverage; the workbench never charges or stores keys.

## Who it is for — and who it is not

**Good for** instrumental, ambient, background-music and sound-design work; teams quickly setting a direction for instrumental themes; and anyone wanting a cheap baseline to judge whether other models over-arrange.

**Less suitable** for any theme needing vocals or lyrics, commercial projects above USD 1 million revenue without an enterprise licence, or mixing Base weights with distilled weights.

Further reading: [MiniMax Music 3](../model-minimax-music-3/) as the strong instrumental counterpart, and [the S0–S6 pipeline](../../how-it-works/).
:::

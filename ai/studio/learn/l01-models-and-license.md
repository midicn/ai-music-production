---
id: "studio/learn/l01-models-and-license"
site: "ai"
cat: "M"
title: "AI 音乐入门 01：四个模型与许可边界"
title_en: "AI Music 101, Lesson 01: four models and their licence boundaries"
summary: "人声与器乐、采样率、速度和代理分，以及四个模型许可的营收门槛与署名要求。"
summary_en: "Vocals versus instrumentals, sample rates, speed, proxy scores, and the revenue and credit rules of four model licences."
level: standard
tags: ["AI音乐工坊", "入门课程", "模型图鉴", "许可", "商用"]
tags_en: ["ai music studio", "beginner course", "model profile", "licence", "commercial use"]
alias: ["四个模型", "模型与许可", "L01"]
order: 931
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/site-data/licenses.json
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/batches/batch-01/summary.json
updated: 2027-01-02
example_mode: "references"
example_basis: "四个模型的许可状态、营收门槛、署名要求与 batch-01 统计来自 licenses.json、library.json 与 summary.json（2026-12-30）；不构成法律意见。"
reviewed_on: 2026-12-30
next_review: 2027-06-28
freshness: current
source_level: B
content_type: article
---

::: zh
市面上的音乐模型很多，midicn 的 batch-01 只选四个进池，原因不是它们都最强，而是它们覆盖了**人声/器乐、快/慢、宽松/附条件许可、大/小显存**四种真实取舍。这一课先认清它们，再谈怎么选。

```image
{"src":"assets/images/studio-learning-path.svg","alt":"8 节入门课路径图中第 01 课“模型与许可”的位置及工坊动作：找 1 首 open 曲。","alt_en":"The eight-lesson path highlighting lesson 01, models and licences, and its studio action: find one open track.","caption":"自绘示意图：第 01 课在 8 节课中的位置；先认清模型与许可，再进入第一首歌。","caption_en":"Original diagram: where lesson 01 sits in the eight-lesson path — understand models and licences before making a first song.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 一页看懂四个模型

| 模型 | 能力 | 采样率 | 登记权重 | batch-01 均分 | 平均生成 | 公开下载 |
|---|---|---|---|---|---|---|
| ACE-Step 1.5 XL Turbo | 人声 + 器乐 | 48 kHz | 18.52 GiB | 44.4 | 22.6 s | 10/10 open |
| MiniMax Music 3 | 人声 + 器乐 | 44.1 kHz | 11.10 GiB | 44.0 | 108.1 s | 10/10 open |
| ACE Music V1 Flash INT8 | 人声 + 器乐 | 48 kHz | 6.44 GiB | 43.7 | 33.7 s | 0/10（全部 pending_review） |
| Stable Audio 3 Medium Base | 仅器乐 | 44.1 kHz | 9.69 GiB | 41.2 | 17.6 s | 6/6 open |

**均分是自动声学代理分（满分 50），不是人工听感打分。** 四个模型分数相差不超过 3.2 分，选择更多取决于许可、速度、显存与主题类型。逐篇图鉴：[ACE-Step 1.5 XL Turbo](../../models/model-ace-step-1-5-xl-turbo/)、[MiniMax Music 3](../../models/model-minimax-music-3/)、[ACE Music V1 Flash INT8](../../models/model-ace-music-v1-flash/)、[Stable Audio 3 Medium Base](../../models/model-stable-audio-3-medium-base/)。

## 许可：四种不同门槛，不是一句“可商用”

**ACE-Step 1.5 XL Turbo（MIT）**：免费商用、无营收门槛、无服务化限制；分发权重或衍生品时保留 MIT 声明。四个里最省心。

**MiniMax Music 3（Community）**：可免费商用，但① 界面显著展示 “MiniMax-Music3”；② 你及关联方年收入超过 2000 万美元须事先取得书面授权；③ 对外提供生成服务要落实防违规的技术与管理措施。

**ACE Music V1 Flash INT8（Community）**：① 年收入首次超过 50 万美元须 30 天内书面通知，可再用 90 天，之后需授权；② 以生成音乐为主要目的的对外 API/网站/应用**无论收入多少都需另行书面授权**；③ 展示 “ACE Music” 并链接 acemusic.ai，保留 NOTICE。正因服务化条款未清，batch-01 的 10 首全部 `pending_review`，只试听不公开下载。

**Stable Audio 3 Medium Base（Stability Community）**：年收入低于 100 万美元可免费商用，但须在 stability.ai/community-license 注册并展示 “Powered by Stability AI”、附许可与 NOTICE；超过 100 万美元许可终止，需企业授权；只做器乐，严禁蒸馏版。

## 怎么按目标选模型

- **想最稳、免费商用最省事**：先 ACE-Step 1.5 XL Turbo；人声与器乐都能做，48 kHz 原生输出，22.6 秒/首。
- **想要更高编曲密度、愿意等**：MiniMax Music 3；batch-01 公开首选 6 个主题，但每首约 108 秒，记得做署名词。
- **显存只有 16 GB**：先试 ACE Music V1 Flash INT8（6.44 GiB）；但公开下载与公开发布前先核对许可。
- **只做器乐、要快基线**：Stable Audio 3 Medium Base（17.6 秒）；商用前完成注册与署名。
- **需要人声或歌词**：不要选 Stable Audio 3 Medium Base，它做不了。

## 本课动作：在素材库找 1 首 open 曲目

1. 打开 `https://studio.midicn.com/library.html`，任选一个模型筛选（如 ACE-Step 1.5 XL Turbo）。
2. 确认曲目卡片标着“开放下载 / open”，点试听 25 秒预览。
3. 点进对应主题对比页，看同一主题下四个模型的分数、歌词门禁与许可标签。
4. 点“用作配乐”进入工作台，看到“已把素材 … 设为配乐”的提示即完成。
5. 如果你点的是一个 `pending_review` 曲目，确认它只可试听、不能导入工作台或导出。

完成后，你已经清楚“能试听 ≠ 能导出 ≠ 能商用”三层区别。

## 接下来

进入 [第 02 课：第一首歌](../l02-first-song-workbench/)，用刚选的素材走完三步工作台；许可原文与四模型并排条款见 [许可与使用](../../license-and-use/)。
:::

::: en
There are many music models on the market; batch-01 keeps only four in the pool not because they are all the strongest, but because together they cover four real trade-offs: **vocals vs instrumentals, fast vs slow, permissive vs conditional licensing, and large vs small VRAM**. This lesson introduces them before choosing.

```image
{"src":"assets/images/studio-learning-path.svg","alt":"The eight-lesson path highlighting lesson 01, models and licences, and its studio action: find one open track.","alt_en":"The eight-lesson path highlighting lesson 01, models and licences, and its studio action: find one open track.","caption":"Original diagram: where lesson 01 sits in the eight-lesson path — understand models and licences before making a first song.","caption_en":"Original diagram: where lesson 01 sits in the eight-lesson path — understand models and licences before making a first song.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Four models on one page

| Model | Capability | Sample rate | Registered weights | batch-01 mean | Mean generation | Public downloads |
|---|---|---|---|---|---|---|
| ACE-Step 1.5 XL Turbo | Vocals + instrumental | 48 kHz | 18.52 GiB | 44.4 | 22.6 s | 10/10 open |
| MiniMax Music 3 | Vocals + instrumental | 44.1 kHz | 11.10 GiB | 44.0 | 108.1 s | 10/10 open |
| ACE Music V1 Flash INT8 | Vocals + instrumental | 48 kHz | 6.44 GiB | 43.7 | 33.7 s | 0/10 (all pending_review) |
| Stable Audio 3 Medium Base | Instrumental only | 44.1 kHz | 9.69 GiB | 41.2 | 17.6 s | 6/6 open |

**Mean scores are automatic acoustic proxy scores out of 50, not human listening ratings.** The four differ by at most 3.2 points, so licence, speed, VRAM and theme type matter more. Full profiles: [ACE-Step 1.5 XL Turbo](../../models/model-ace-step-1-5-xl-turbo/), [MiniMax Music 3](../../models/model-minimax-music-3/), [ACE Music V1 Flash INT8](../../models/model-ace-music-v1-flash/) and [Stable Audio 3 Medium Base](../../models/model-stable-audio-3-medium-base/).

## Licences: four different thresholds, not just “commercial use allowed”

**ACE-Step 1.5 XL Turbo (MIT)**: free commercial use, no revenue threshold, no serving restriction; keep the MIT notice when redistributing weights or derivatives. The easiest of the four.

**MiniMax Music 3 (Community)**: free commercial use subject to (1) prominent “MiniMax-Music3” attribution; (2) prior written permission above USD 20 million annual revenue for you and affiliates; (3) safeguards against misuse when offering generation services to others.

**ACE Music V1 Flash INT8 (Community)**: (1) notify in writing within 30 days after annual revenue first exceeds USD 500,000, continue for 90 days, then obtain permission; (2) an API, website or app whose main purpose is generating music **requires separate written permission regardless of revenue**; (3) show “ACE Music” linking to acemusic.ai and keep the NOTICE. Because the serving clause is unresolved and human review pending, all ten batch-01 tracks are `pending_review`: preview only.

**Stable Audio 3 Medium Base (Stability Community)**: free commercial use below USD 1 million annual revenue, but register at stability.ai/community-license, display “Powered by Stability AI” and include the licence and NOTICE; above USD 1 million the licence terminates and an enterprise licence is needed; instrumental only, distilled weights forbidden.

## Choosing by goal

- **Safest, easiest free commercial use**: ACE-Step 1.5 XL Turbo; vocals and instrumentals, native 48 kHz, 22.6 s per track.
- **Denser arrangements, willing to wait**: MiniMax Music 3; six public picks in batch-01, about 108 s per track, remember the attribution.
- **Only 16 GB VRAM**: try ACE Music V1 Flash INT8 (6.44 GiB), but clear the licence before public distribution.
- **Instrumentals only, fast baseline**: Stable Audio 3 Medium Base (17.6 s), register and credit before commercial use.
- **Need vocals or lyrics**: do not pick Stable Audio 3 Medium Base; it cannot sing.

## Lesson action: find one open track in the library

1. Open `https://studio.midicn.com/library.html` and filter by any model, for example ACE-Step 1.5 XL Turbo.
2. Confirm the card says open/download, and play the 25-second preview.
3. Open the theme comparison page and check scores, lyric gate and licence labels across models.
4. Choose “use as score” and confirm the workbench says the asset was added.
5. If you open a `pending_review` track, confirm it is preview-only and cannot be imported into the workbench or exported.

You now know the three different layers of “can preview”, “can export” and “can use commercially”.

## Next

Go to [Lesson 02: your first song](../l02-first-song-workbench/) and finish the three-step workbench with the asset you picked. For full licence text, see [Licence and use](../../license-and-use/).
:::

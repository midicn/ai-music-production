---
id: "studio/models/model-ace-music-v1-flash"
site: "ai"
cat: "M"
title: "ACE Music V1 Flash INT8：快而省，但公开下载先挂起"
title_en: "ACE Music V1 Flash INT8: fast and light, but public downloads wait for review"
summary: "INT8权重6.44GiB、均分33.7秒；营收与服务化双门槛，十首仅可试听。"
summary_en: "INT8 weights at 6.44 GiB, 33.7 seconds per track, revenue and serving thresholds, and ten preview-only pending tracks."
level: standard
tags: ["AI音乐工坊", "模型图鉴", "ACE Music", "INT8", "pending_review"]
tags_en: ["ai music studio", "model profile", "ACE Music", "INT8", "pending_review"]
alias: ["ACE Music V1 Flash", "ACE Music V1 Flash INT8", "ace-music-v1-flash"]
order: 952
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/site-data/licenses.json
  - https://huggingface.co/ACE-Music/ACE-Music-V1-Flash
updated: 2027-01-02
example_mode: "references"
example_basis: "许可条款来自 ACE-Music-V1-Flash LICENSE 快照；评分、耗时与 pending_review 状态来自 batch-01/summary.json、licenses.json 与 library.json（2026-12-30）。"
reviewed_on: 2026-12-30
next_review: 2027-06-28
freshness: current
source_level: B
content_type: article
---

::: zh
**ACE Music V1 Flash INT8** 是四个模型里体积最小、速度第二快的一个：INT8 权重登记 6.44 GiB，10 首平均 33.7 秒。它的人声与器乐都能做，但有两个必须提前知道的事实：许可对“服务化”另行授权，且 batch-01 的 10 首全部是 `pending_review`，**站点只提供试听，不放进公开下载包**。

```image
{"src":"assets/images/studio-model-pool.svg","alt":"四个本地音乐模型对比卡：ACE Music V1 Flash INT8 为社区许可、batch-01 平均 43.7 分、平均生成 33.7 秒。","alt_en":"Four model cards: ACE Music V1 Flash INT8 is community-licensed, averages 43.7 in batch-01 and takes 33.7 seconds per track.","caption":"自绘示意图：ACE Music V1 Flash INT8 的 batch-01 结果——6.44 GiB、33.7 秒，10 首全部仅试听。","caption_en":"Original diagram: ACE Music V1 Flash INT8 in batch-01 — 6.44 GiB, 33.7 seconds, all 10 tracks preview-only.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 模型定位：低显存档的快速候选

它使用 INT8 量化，48 kHz 原生输出，支持约 30 种语言或纯器乐生成。batch-01 里它跑满 10 个主题，平均代理分 43.7，与另外两个高分模型只差不到 1 分；平均 33.7 秒，介于 ACE-Step（22.6 秒）与 MiniMax Music 3（108.1 秒）之间。单看纸面，它是“显存不大、速度不慢、分数够用”的均衡选手。

但它的许可条款比其他三个复杂，而且 midicn 在 batch-01 阶段主动把它的公开下载默认设为 `pending_review`：原因不是技术失败（10 首 QA 全过），而是许可的服务化条款与人工复核尚未完成。因此站内可以正常试听、做对比，却不能把它选进公开下载包或导出 MV 下载。

## 许可与商用条件：两道额外门槛

ACE Music V1 Flash 使用 ACE Music v1 Flash Community License。允许免费商用，但：

1. **营收门槛与通知**：年收入首次超过 50 万美元，须在 30 天内书面通知 support@acemusic.ai，可继续运行 90 天，之后需另行书面授权。
2. **服务化例外**：以“按提示词或歌词生成音乐/音频”为主要目的对外提供 API、SDK、推理托管或音乐生成网站/应用，**无论收入多少都要另行书面授权**；游戏、视频编辑器、助手等非音乐生成型嵌入，纯人工制作交付，以及免费非营利研究演示除外。
3. **署名词**：面向他人的产品或服务要展示 “ACE Music” 并链接 https://acemusic.ai，并保留指定 NOTICE 文本。

简单说：个人做歌、小团队内部使用、人工交付成品通常没问题；想把模型接进一个“用户输入主题就出歌”的公开网站，需要先联系授权。对 midicn 站点自身，我们只展示试听与本地研究记录，不做公开下载分发。

## batch-01 实测数字怎么读

| 指标 | 数值 | 读法 |
|---|---|---|
| 覆盖主题 | 10 个主题 10 首 | 全局对照模型；人声与器乐都跑 |
| 12 项 QA | 10/10 PASS | 技术上通过，不等于可公开分发 |
| 平均代理分 | 43.7 / 50 | 与头部仅差 0.3–0.7 分 |
| 自动首选 / 公开首选 | 1 / 0 | 有 1 次自动参考；公开首选为 0 |
| 平均生成 | 33.7 秒 | 速度第二，约为 ACE-Step 的 1.5 倍 |
| 登记权重 | 6.44 GiB | 四模型最小，适合 16 GB 档优先尝试 |
| 下载状态 | 10 首 pending_review | 仅试听，不进入公开下载与 MV 下载 |

它在 19-01 主题成为自动首选，但该主题的公开首选因此挂起，MV 也不进公开包。这正好展示了 `best_pick` 与 `public_best_pick` 分离的必要性。

## 在工坊四条通道里怎么用

- **现成素材**：在 `studio.midicn.com/library.html?model=ace-music-v1-flash` 只能试听 25 秒预览；工作台接到该模型链接会提示“暂无开放下载曲目”，不会把 pending 素材塞进项目。
- **在线工作台**：`studio.midicn.com/workbench/?model=ace-music-v1-flash` 会打开空白项目并给出素材库与部署指导入口。
- **本地部署**：16 GB 显存档可先试 INT8（6.44 GiB）；生成结果用于商业发行前请自行核对许可与署名词。
- **第三方 API**：若服务商提供该模型端点，请确认其授权范围；工作台只负责你自填端点的浏览器连接。

## 适合谁，不适合谁

**适合**：显存 16 GB、想本地试 INT8 速度的开发者；做研究对比、不对外分发模型输出的团队；想理解“技术通过但许可未清”的发布边界的人。

**不适合**：想直接下载开放素材做视频的人（当前 10 首全部仅试听）；准备做公开音乐生成网站的人（需先取得 ACE Music 书面授权）；要求无条件 MIT 式商用的人。

延伸阅读：[许可与使用](../../license-and-use/) 与 [在线工作台的三步流程](../../learn/l02-first-song-workbench/)。
:::

::: en
**ACE Music V1 Flash INT8** is the smallest and second-fastest model in the pool: registered INT8 weights of 6.44 GiB and 33.7 seconds per track on average across ten tracks. It handles vocals and instrumentals, but two facts matter up front: the licence requires separate permission for music-generation services, and all ten batch-01 tracks are `pending_review`, so **the site offers previews only and keeps them out of public download bundles**.

```image
{"src":"assets/images/studio-model-pool.svg","alt":"Four local model cards: ACE Music V1 Flash INT8 is community-licensed, averages 43.7 in batch-01 and takes 33.7 seconds per track.","alt_en":"Four model cards: ACE Music V1 Flash INT8 is community-licensed, averages 43.7 in batch-01 and takes 33.7 seconds per track.","caption":"Original diagram: ACE Music V1 Flash INT8 in batch-01 — 6.44 GiB, 33.7 seconds, all 10 tracks preview-only.","caption_en":"Original diagram: ACE Music V1 Flash INT8 in batch-01 — 6.44 GiB, 33.7 seconds, all 10 tracks preview-only.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Model positioning: the fast low-VRAM candidate

It uses INT8 quantisation, outputs native 48 kHz and supports around 30 languages or instrumental-only generation. In batch-01 it ran all ten themes with a 43.7 mean proxy score, less than a point behind the leaders, at 33.7 seconds per track — between ACE-Step (22.6 s) and MiniMax Music 3 (108.1 s). On paper it balances small VRAM, good speed and adequate scores.

Its licence is more involved than the other three, however, and midicn deliberately set its public release to `pending_review` in batch-01. The reason is not technical failure (all ten passed QA) but unfinished review of the serving clause and human editorial check. The site can preview and compare these tracks but will not put them in public download bundles or allow them to be selected for public MV export.

## Licence and commercial conditions: two extra gates

ACE Music V1 Flash uses the ACE Music v1 Flash Community License. Free commercial use is allowed, but:

1. **Revenue threshold and notice**: when annual revenue first exceeds USD 500,000, notify support@acemusic.ai within 30 days; operation may continue for 90 days, after which separate written permission is required.
2. **Serving carve-out**: offering an API, SDK, hosted inference or a music-generation website/app whose main purpose is generating music or audio from prompts or lyrics requires separate written permission **regardless of revenue**. Embedding in games, video editors or assistants, manually delivered production work and free non-profit research demos are excepted.
3. **Attribution**: products or services available to others must display “ACE Music” with a link to https://acemusic.ai and retain the specified NOTICE text.

In short: making songs for yourself, internal team use and manually delivered projects are usually fine; plugging the model into a public “type a theme, get a song” site needs permission first. On midicn we show previews and local research records only, with no public download distribution.

## Reading the batch-01 numbers

| Metric | Value | Reading |
|---|---|---|
| Themes covered | 10 tracks across 10 themes | Global comparison model, both vocals and instrumentals |
| 12 QA checks | 10/10 PASS | Technical pass, not a distribution clearance |
| Mean proxy score | 43.7 / 50 | Within 0.3–0.7 of the leaders |
| Automated / public picks | 1 / 0 | One automated pick; no public picks |
| Mean generation | 33.7 s | Second fastest, about 1.5× ACE-Step |
| Registered weights | 6.44 GiB | Smallest of the four; the first thing to try on 16 GB |
| Release status | 10 pending_review | Preview only; excluded from public bundles |

It was the automated pick on theme 19-01, which left that theme without a public pick and kept its MV out of the public bundle — a clear demonstration of why `best_pick` and `public_best_pick` are separate.

## Using it through the four studio channels

- **Ready assets**: `studio.midicn.com/library.html?model=ace-music-v1-flash` offers 25-second previews only; workbench shows a notice that there are no open downloadable tracks and never puts pending assets into a project.
- **Workbench**: `studio.midicn.com/workbench/?model=ace-music-v1-flash` opens a blank project with links to the library and deploy guide.
- **Local deployment**: try INT8 (6.44 GiB) on a 16 GB GPU first; verify licence terms and attribution before commercial release.
- **Third-party API**: if a provider offers this model, confirm its licence scope; the workbench only connects to endpoints you configure.

## Who it is for — and who it is not

**Good for** developers with 16 GB VRAM testing INT8 speed, teams doing research comparisons without redistributing outputs, and anyone learning how technical pass differs from release clearance.

**Less suitable** for downloading open assets into videos today (all ten tracks are preview-only), public music-generation websites without written permission, or users who want unconditional MIT-style commercial terms.

Further reading: [Licence and use](../../license-and-use/) and [the three-step workbench](../../learn/l02-first-song-workbench/).
:::

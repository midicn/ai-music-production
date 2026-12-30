---
id: "studio/models/model-ace-step-1-5-xl-turbo"
site: "ai"
cat: "M"
title: "ACE-Step 1.5 XL Turbo：batch-01 的人声主力"
title_en: "ACE-Step 1.5 XL Turbo: the vocal workhorse of batch-01"
summary: "MIT许可、48kHz输出、均分44.4与22.6秒；优势、边界与四条接入通道。"
summary_en: "MIT licence, native 48 kHz output, 44.4 average and 22.6 seconds per track: strengths, limits and four ways to connect it."
level: "core"
tags: ["AI音乐工坊", "模型图鉴", "ACE-Step", "MIT", "本地模型"]
tags_en: ["ai music studio", "model profile", "ACE-Step", "MIT", "local model"]
alias: ["ACE-Step 1.5 XL Turbo", "ACE-Step 1.5", "acestep-v15-xl-turbo"]
order: 950
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/models/model-registry.json
  - https://huggingface.co/ACE-Music/acestep-v15-xl-turbo
updated: "2026-12-30"
example_mode: "references"
example_basis: "许可、采样率、batch-01 评分与耗时来自 music-studio/site-data/licenses.json、batch-01/summary.json 与 library.json（2026-12-30）。"
---

::: zh

如果 batch-01 只能留一个本地模型，**ACE-Step 1.5 XL Turbo** 是最稳的起点：它同时覆盖人声与器乐，用 MIT 许可放开了商用，生成也足够快，适合先用它把“主题 → 成品”跑通，再决定要不要换其他模型。

```image
{"src":"assets/images/studio-model-pool.svg","alt":"四个本地音乐模型对比卡：ACE-Step 1.5 XL Turbo 为 MIT 许可、batch-01 平均 44.4 分、平均生成 22.6 秒。","alt_en":"Four model cards: ACE-Step 1.5 XL Turbo is MIT-licensed, scores 44.4 on average in batch-01 and generates in 22.6 seconds on average.","caption":"自绘示意图：ACE-Step 1.5 XL Turbo 在 4 模型池中的位置——MIT、人声与器乐、10 首全部 open。","caption_en":"Original diagram: where ACE-Step 1.5 XL Turbo sits in the four-model pool — MIT, vocals and instrumental, all 10 tracks open.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 模型定位：先跑通，再对比

在 batch-01 里它承担人声主题的主力：人声主题共出 10 首（1-01、4-01、17-01、18-01），全部通过 12 项客观 QA，10 首全部可公开下载。平均代理分 44.4，单首平均生成 22.6 秒，是四个模型中速度最快、许可最干净的一个。它在 11-01、12-01、13-01、17-01 四个主题成为公开首选；不保证每次都是最高分，但“稳定、可用、可商用”三件事同时成立的把握最大。

模型原生 48 kHz，链路上省去一次重采样；它支持中、英、日等多语言歌词与人声提示，也能只出器乐。对于第一次写 prompt 的人，建议先把歌词和曲式写清楚，再交给它试三到五条，而不是一次生成就定稿。

## 许可与使用边界

ACE-Step 1.5 XL Turbo 使用 MIT License，允许免费商用且没有营收门槛，也没有服务化限制。分发权重或衍生文件时保留 MIT 版权与许可声明即可。midicn 的建议是：成品旁标注“AI 生成”，保留模型名与生成记录；同时注意，**不保证独占版权**——你合法生成并使用，但不能阻止别人用相同提示词生成相似内容。

如果你要把输出用于商业发行，请保存本批导出与 `recipe.json` 作为来源凭据；如果你的产品要把它包装成音乐生成服务对外提供，MIT 不设额外门槛，但仍需遵守所在地法律与平台规则。

## batch-01 实测数字怎么读

| 指标 | 数值 | 读法 |
|---|---|---|
| 覆盖主题 | 人声 4 个（10 首） | 人声主力；器乐也由其他模型并行对照 |
| 12 项 QA | 10/10 PASS | 硬门禁全过，不代表听感完美 |
| 平均代理分 | 44.4 / 50 | 自动声学评审，不是人工打分 |
| 自动首选 / 公开首选 | 4 / 4 | 11-01、12-01、13-01、17-01 四个主题的公开首选 |
| 平均生成 | 22.6 秒 | 仅模型推理，不含母带、审核与 MV |
| 登记权重 | 18.52 GiB | 权重体积，不等于运行时显存峰值 |
| 下载状态 | 10 首全部 open | 可直接试听与下载 |

代理分来自时长、节拍、频段、立体声宽度、动态与瑕疵等可复现指标；人声主题还要先过本地 ASR 歌词完整度门禁。分数用于横向比较，**定稿前仍建议你自己戴耳机听一遍**。

## 在工坊四条通道里怎么用

- **现成素材**：打开 `studio.midicn.com/library.html?model=ace-step-1-5-xl-turbo`，挑选 open 曲目，在主题页点“用作配乐”进入工作台。
- **在线工作台**：`studio.midicn.com/workbench/?model=ace-step-1-5-xl-turbo` 会自动载入该模型最高分开放曲目，替你把第一步跑起来。
- **本地部署**：按部署页的 24 GB+ 档准备环境；权重登记 18.52 GiB，实际加载峰值取决于分辨率、时长与精度。先跑一条 15 秒冒烟，再拉长到 48 秒。
- **第三方 API**：如使用兼容 BYOK 的服务，在工作台第 04 步选第三方 API，填 Base URL、模型名与 Key，先用“测试连接”确认可达。

## 适合谁，不适合谁

**适合**：第一次搭本地音乐管线的人；需要快速批量试主题的内容团队；想免费商用又不想研究复杂许可的人；需要人声与器乐都能做的原型阶段。

**不适合**：必须追求最高听感且愿意等更久的人（可与 MiniMax Music 3 同题对照）；只做纯器乐纹理、希望极短生成时间的人（可看 Stable Audio 3 Medium Base）；没有独显又想马上出歌的人（直接走素材库或 BYOK 更省力）。

下一步：读 [AI 音乐工坊的 S0–S6 流程与硬门禁](../../how-it-works/) 了解门禁口径，或打开 [8 节入门课](../../learn/00-start-here/) 按顺序动手。

::: 

::: en

If batch-01 could keep only one local model, **ACE-Step 1.5 XL Turbo** would be the safest starting point: it covers both vocals and instrumentals, uses the MIT licence so commercial use is unrestricted, and generates fast enough to get a theme from brief to finished track before deciding whether to switch.

```image
{"src":"assets/images/studio-model-pool.svg","alt":"Four local model cards: ACE-Step 1.5 XL Turbo is MIT-licensed, averages 44.4 in batch-01 and generates in 22.6 seconds on average.","alt_en":"Four model cards: ACE-Step 1.5 XL Turbo is MIT-licensed, averages 44.4 in batch-01 and generates in 22.6 seconds on average.","caption":"Original diagram: ACE-Step 1.5 XL Turbo in the four-model pool — MIT licence, vocals and instrumentals, all 10 batch-01 tracks open.","caption_en":"Original diagram: ACE-Step 1.5 XL Turbo in the four-model pool — MIT licence, vocals and instrumentals, all 10 batch-01 tracks open.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Model positioning: prove the workflow first

In batch-01 it was the vocal workhorse: vocal themes yielded ten tracks across 1-01, 4-01, 17-01 and 18-01, all ten passed the 12 objective QA checks and all ten are open for public download. Its mean proxy score was 44.4 at 22.6 seconds per track — the fastest and most cleanly licensed model in the pool. It earned the public pick on 11-01, 12-01, 13-01 and 17-01. It will not win every comparison, but it is the safest bet for stable, usable and commercially clean output at the same time.

The model outputs native 48 kHz, saving a resampling step. It handles multilingual lyrics and vocal prompts and can also produce instrumentals alone. For a first prompt, write the lyric and song form clearly and generate three to five takes rather than finalising from the first generation.

## Licence and boundaries

ACE-Step 1.5 XL Turbo uses the MIT License: free commercial use, no revenue threshold and no serving restriction. Keep the MIT copyright and licence notice when redistributing weights or derivatives. Our recommendation is to label outputs as AI-generated and keep the model name and generation record. Note that **exclusivity is not guaranteed** — you may use your output commercially, but you cannot stop someone else generating something similar from the same prompt.

For commercial releases, keep the exported files and `recipe.json` as provenance. If you wrap the model in a music-generation service for others, MIT adds no extra gate, but local law and platform rules still apply.

## How to read the batch-01 numbers

| Metric | Value | Reading |
|---|---|---|
| Themes covered | 4 vocal themes (10 tracks) | Vocal workhorse; instrumentals were cross-checked by other models |
| 12 QA checks | 10/10 PASS | All hard gates passed, not a guarantee of listening quality |
| Mean proxy score | 44.4 / 50 | Automatic acoustic review, not human scoring |
| Automated / public picks | 4 / 4 | Public pick on themes 11-01, 12-01, 13-01 and 17-01 |
| Mean generation | 22.6 s | Model inference only; excludes mastering, review and MV |
| Registered weights | 18.52 GiB | Weight size, not peak runtime VRAM |
| Release status | All 10 open | Ready to audition and download |

Proxy scores come from reproducible measures such as duration, tempo, band balance, stereo width, dynamics and artifact penalties; vocal themes must also pass the local ASR lyric-completeness gate. Scores are useful for comparison — **listen with headphones before finalising**.

## Using it through the four studio channels

- **Ready assets**: open `studio.midicn.com/library.html?model=ace-step-1-5-xl-turbo`, pick an open track, then choose “use as score” on the theme page.
- **Workbench**: `studio.midicn.com/workbench/?model=ace-step-1-5-xl-turbo` loads that model's highest-scoring open track as a starting point.
- **Local deployment**: use the 24 GB+ tier on the deploy page. Registered weights are 18.52 GiB; runtime peak depends on length, resolution and precision. Smoke-test a 15-second prompt before extending to 48 seconds.
- **Third-party API**: choose the BYOK channel in workbench step 04, enter the Base URL, model name and key, and press “test connection”.

## Who it is for — and who it is not

**Good for** first local music pipelines, content teams quickly trying many themes, anyone who wants unconditional free commercial use, and prototypes needing both vocals and instrumentals.

**Less suitable** for people chasing the highest listening score and willing to wait (compare MiniMax Music 3 on the same brief), pure instrumental textures where speed matters most (see Stable Audio 3 Medium Base), or users with no discrete GPU who should start from the asset library or BYOK.

Next: read [the S0–S6 pipeline and hard gates](../../how-it-works/) or start the [eight-lesson course](../../learn/00-start-here/).

:::

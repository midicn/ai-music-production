---
id: "studio/models/model-ace-step-1-5-xl-turbo"
site: "ai"
cat: "M"
title: "ACE-Step 1.5 XL Turbo：batch-01 的人声主力"
title_en: "ACE-Step 1.5 XL Turbo: the vocal workhorse of batch-01"
summary: "MIT 许可、48 kHz 输出；优势、边界与工作台四种用法。"
summary_en: "MIT licence, native 48 kHz output: strengths, limits and four ways to use it in the workbench."
level: standard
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
updated: 2027-01-02
example_mode: "references"
example_basis: "许可、采样率、batch-01 评分与耗时来自 music-studio/site-data/licenses.json、batch-01/summary.json 与 library.json；工作台用法依据 workbench/src/app.js（2026-12-31）。"
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
content_type: article
---

::: zh
如果 batch-01 只能留一个本地模型，**ACE-Step 1.5 XL Turbo** 是最稳的起点：它同时覆盖人声与器乐，用 MIT 许可放开了商用，生成也足够快，适合先用它把“主题 → 成品”跑通，再决定要不要换其他模型。

```image
{"src":"assets/images/studio-model-pool.svg","alt":"四个本地音乐模型对比卡：ACE-Step 1.5 XL Turbo 为 MIT 许可、batch-01 平均 44.4 分、平均生成 22.6 秒。","alt_en":"Four model cards: ACE-Step 1.5 XL Turbo is MIT-licensed, scores 44.4 on average in batch-01 and generates in 22.6 seconds on average.","caption":"自绘示意图：ACE-Step 1.5 XL Turbo 在 4 模型池中的位置——MIT、人声与器乐、9 首 open（4-01 审计挂起）。","caption_en":"Original diagram: where ACE-Step 1.5 XL Turbo sits in the four-model pool — MIT, vocals and instrumental, 9 open tracks (4-01 held after audit).","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 模型定位：先跑通，再对比

在 batch-01 里它承担人声主题的主力：人声主题共出 10 首（覆盖 1-01、4-01、17-01、18-01，另在 6 个器乐主题参与对照），全部通过 12 项客观 QA。经 2026-12-31 台账审计，**9 首 open 可公开试听/下载，1 首（4-01）因开头 0–2 秒出现非预期真人署名“词曲 李宗盛”且漏唱第 1–2 行，已改为 `pending_review` 并撤下公开试听与导出**。平均代理分 44.4，单首平均生成 22.6 秒，是四个模型中速度最快、权重许可最干净的一个。其他模型公开首选覆盖 11-01、12-01、13-01、17-01 等主题；它不保证每次都是最高分，但“稳定、可用、可商用（附条件）”的把握较大。

模型原生 48 kHz，链路上省去一次重采样；它支持中、英、日等多语言歌词与人声提示，也能只出器乐。对于第一次写 prompt 的人，建议先把歌词和曲式写清楚，再交给它试三到五条，而不是一次生成就定稿。

## 许可与使用边界

ACE-Step 1.5 XL Turbo 使用 MIT License，允许免费商用且没有营收门槛，也没有服务化限制。分发权重或衍生文件时保留 MIT 版权与许可声明即可。midicn 的建议是：成品旁标注“AI 生成”，保留模型名与生成记录；同时注意，**不保证独占版权**——你合法生成并使用，但不能阻止别人用相同提示词生成相似内容。

MIT 许可是对**模型权重**最干净的授权，但不等于输出自动没有风险：4-01 的 0–2 秒出现“词曲 李宗盛”就是模型自行带出非预期真人署名的实例。工坊因此把全曲 ASR（检查漏唱、截断与真人姓名/词曲/第三方品牌等敏感实体）作为公开前置门禁；未过门禁的曲目只保留在本地记录与对比中，不上公开下载。对外发布前仍建议人工复听并保存 `recipe.json` 作为来源凭据；如果你把模型包装成音乐生成服务对外提供，MIT 不设额外门槛，但需遵守所在地法律与平台规则。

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
| 下载状态 | 9 首 open / 1 首 pending_review | 4-01 ACE-Step 因开头含非预期真人署名且漏唱 2 行已挂起，不在公开素材库/下载包；其余 9 首可试听与下载 |

代理分来自时长、节拍、频段、立体声宽度、动态与瑕疵等可复现指标；人声主题还要先过本地 ASR 歌词完整度门禁。分数用于横向比较，**定稿前仍建议你自己戴耳机听一遍**。

## 在工坊工作台里怎么用

- **现成素材**：打开 `studio.midicn.com/library.html?model=ace-step-1-5-xl-turbo`，挑选 open 曲目，在主题页点“用作配乐”进入工作台。
- **在线工作台**：`studio.midicn.com/workbench/?model=ace-step-1-5-xl-turbo` 会自动载入该模型最高分开放曲目并设为配乐，省去手动挑选。
- **本地生成（Runner）**：按部署页的 24 GB+ 档准备 ComfyUI 与环境，并启动 `midicn-studio-runner.py`；在工作台第 2 步“配乐画面”把配乐切到“本地 AI 生成”，到右侧“本地生成”选 ACE-Step 1.5 XL Turbo、填描述并点“生成配乐并填入工程”。权重登记 18.52 GiB，实际加载峰值取决于分辨率、时长与精度；先跑一条 15 秒冒烟，再拉长到 48 秒。
- **第三方 API**：在工作台第 2 步“配乐画面”的配乐卡切到“第三方 API”，填 Base URL、模型名与 Key，先用“测试连接”确认可达；生成音频后上传到该通道。

## 适合谁，不适合谁

**适合**：第一次搭本地音乐管线的人；需要快速批量试主题的内容团队；想免费商用又不想研究复杂许可的人；需要人声与器乐都能做的原型阶段。

**不适合**：必须追求最高听感且愿意等更久的人（可与 MiniMax Music 3 同题对照）；只做纯器乐纹理、希望极短生成时间的人（可看 Stable Audio 3 Medium Base）；没有独显又想马上出歌的人（直接走素材库或 BYOK 更省力）。

下一步：读 [AI 音乐工坊的 S0–S6 流程与硬门禁](../../how-it-works/) 了解门禁口径，或打开 [8 节入门课](../../learn/00-start-here/) 按顺序动手。
:::

::: en
If batch-01 could keep only one local model, **ACE-Step 1.5 XL Turbo** would be the safest starting point: it covers both vocals and instrumentals, uses the MIT licence so commercial use is unrestricted, and generates fast enough to get a theme from brief to finished track before deciding whether to switch.

```image
{"src":"assets/images/studio-model-pool.svg","alt":"Four local model cards: ACE-Step 1.5 XL Turbo is MIT-licensed, averages 44.4 in batch-01 and generates in 22.6 seconds on average.","alt_en":"Four model cards: ACE-Step 1.5 XL Turbo is MIT-licensed, averages 44.4 in batch-01 and generates in 22.6 seconds on average.","caption":"Original diagram: ACE-Step 1.5 XL Turbo in the four-model pool — MIT licence, vocals and instrumentals, 9 open (4-01 held after audit).","caption_en":"Original diagram: ACE-Step 1.5 XL Turbo in the four-model pool — MIT licence, vocals and instrumentals, 9 open (4-01 held after audit).","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Model positioning: prove the workflow first

In batch-01 it was the vocal workhorse: vocal themes yielded ten tracks across 1-01, 4-01, 17-01 and 18-01 (and it also ran as a cross-check on all six instrumental themes), all ten passing the 12 objective QA checks. After the 2026-12-31 provenance audit, **nine are open for public audition/download while one (4-01) is `pending_review` and withdrawn from public preview/export because the first 0–2 s contained an unexpected real-person credit “詞曲 李宗盛” and two lyric lines were missed**. Its mean proxy score was 44.4 at 22.6 seconds per track — the fastest and most cleanly licensed weights in the pool. Other models hold public picks on 11-01, 12-01, 13-01 and 17-01; it will not win every comparison, but it is a strong bet for stable, usable output with the cleanest weight licence.

The model outputs native 48 kHz, saving a resampling step. It handles multilingual lyrics and vocal prompts and can also produce instrumentals alone. For a first prompt, write the lyric and song form clearly and generate three to five takes rather than finalising from the first generation.

## Licence and boundaries

ACE-Step 1.5 XL Turbo uses the MIT License: free commercial use, no revenue threshold and no serving restriction. Keep the MIT copyright and licence notice when redistributing weights or derivatives. Our recommendation is to label outputs as AI-generated and keep the model name and generation record. Note that **exclusivity is not guaranteed** — you may use your output commercially, but you cannot stop someone else generating something similar from the same prompt.

MIT is the cleanest licence for the **model weights**, but it does not make every output safe: the 0–2 s “詞曲 李宗盛” credit in 4-01 is an example of the model introducing an unexpected real-person attribution. The studio therefore runs full-track ASR (missing/truncated lines, real names, songwriting credits, third-party brands) as a pre-release gate; tracks that fail stay in local records/comparisons only. Listen manually before external release and keep `recipe.json` as provenance. If you wrap the model in a music-generation service for others, MIT adds no extra gate, but local law and platform rules still apply.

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
| Release status | 9 open / 1 pending_review | 4-01 ACE-Step is held (unexpected real-person credit and two missed lines), excluded from the public library/download bundle; the other 9 are open |

Proxy scores come from reproducible measures such as duration, tempo, band balance, stereo width, dynamics and artifact penalties; vocal themes must also pass the local ASR lyric-completeness gate. Scores are useful for comparison — **listen with headphones before finalising**.

## Using it in the studio workbench

- **Ready assets**: open `studio.midicn.com/library.html?model=ace-step-1-5-xl-turbo`, pick an open track, then choose “use as score” on the theme page.
- **Workbench**: `studio.midicn.com/workbench/?model=ace-step-1-5-xl-turbo` loads that model's highest-scoring open track as the score, so you can skip manual picking.
- **Local generation (Runner)**: prepare ComfyUI and the environment for the 24 GB+ tier on the deploy page, then start `midicn-studio-runner.py`. In workbench step 2 “Score & visual”, switch the score to “Local AI generate”, open “Local generate”, pick ACE-Step 1.5 XL Turbo, write the prompt and click “Generate score → project”. Registered weights are 18.52 GiB; runtime peak depends on length, resolution and precision. Smoke-test a 15-second prompt before extending to 48 seconds.
- **Third-party API**: in step 2 “Score & visual” switch the score card to “Third-party API”, enter the Base URL, model name and key, and press “Test connection”; upload the generated audio to that channel.

## Who it is for — and who it is not

**Good for** first local music pipelines, content teams quickly trying many themes, anyone who wants unconditional free commercial use, and prototypes needing both vocals and instrumentals.

**Less suitable** for people chasing the highest listening score and willing to wait (compare MiniMax Music 3 on the same brief), pure instrumental textures where speed matters most (see Stable Audio 3 Medium Base), or users with no discrete GPU who should start from the asset library or BYOK.

Next: read [the S0–S6 pipeline and hard gates](../../how-it-works/) or start the [eight-lesson course](../../learn/00-start-here/).
:::

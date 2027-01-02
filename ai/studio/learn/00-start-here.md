---
id: "studio/learn/00-start-here"
site: "ai"
cat: "M"
title: "AI 音乐入门 00：先选路，再动手"
title_en: "AI Music 101, Lesson 00: choose a route before you start"
summary: "现成素材、第三方API、本地部署三条路线；15分钟选定起点与8节课程顺序。"
summary_en: "Three routes — ready assets, third-party API and local deployment; decide in 15 minutes where to start and see the full order of the eight lessons."
level: standard
tags: ["AI音乐工坊", "入门课程", "学习路径", "AI 音乐"]
tags_en: ["ai music studio", "beginner course", "learning path", "AI music"]
alias: ["AI 音乐入门", "先选路", "00 先选路"]
order: 930
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/music-studio/workbench
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/tree/main/music-studio/core
updated: 2027-01-02
example_mode: "references"
example_basis: "课程结构对应 AI音乐双站一体化总方案-v1 的 L00–L07；工具步骤对应 studio.midicn.com/workbench 与 deploy 页面（2026-12-31 复核）。"
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
content_type: article
---

::: zh
欢迎来到 AI 音乐工坊。这门入门课不先讲“哪个模型最强”，而是先帮你避开最常见的浪费：**没有独显却先装 45 GiB 权重，或者本地已有显卡却从零手写分镜**。整个课程 8 节，每节都配一个能在工坊里当场验证的动作。

```image
{"src":"assets/images/studio-learning-path.svg","alt":"8 节入门课的路径图：从选路、模型与许可、第一首歌、提示词与 seed、本地部署、第三方 API、对比与母带，到完整 MV，每课配一个可验证的工坊动作。","alt_en":"The eight-lesson path: choosing a route, models and licences, a first song, prompts and seeds, local deployment, third-party API, comparison and mastering, and a full MV, each with one verifiable studio action.","caption":"自绘示意图：8 节课的顺序、三条路线与每课动作；先选路，再按课动手。","caption_en":"Original diagram: the eight lessons, three routes and one studio action per lesson — choose a route, then act.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 三条路线：先判断自己属于哪一种

**路线 A · 现成素材（零配置）**：打开 [素材库](https://studio.midicn.com/library.html)，从 25 首开放曲目里挑一首，点“用作配乐”进入在线工作台，配模板、字幕和画面，导出 720p MP4。适合：第一次接触、没有独显、想当天看到成片、或只是要一条短视频配乐。

**路线 B · 第三方 API（BYOK）**：你有自己的模型服务商账号或兼容端点，愿意按量付费；在工作台第 2 步“配乐画面”的配乐卡选“第三方 API”，填 Base URL、模型名和 Key 并测试连接。当前工作台负责连接测试与结果回填，音频本身要在服务商处生成后上传到该通道。适合：机器没有独显或显存不足，但想接入第三方服务；或者想比较不同服务。

**路线 C · 本地部署**：有独立显卡，愿意按指导安装 ComfyUI 与本地模型，并下载运行 MIDICN Studio Runner。可完整使用 4 模型池：ACE-Step 1.5 XL Turbo、MiniMax Music 3、ACE Music V1 Flash INT8、Stable Audio 3 Medium Base；配好后可在工作台右侧“本地生成”直接出歌或视频镜头并自动填入工程。适合：重视隐私与长期成本、想反复跑同题对比、或要做本批之外的 220 主题生产。

## 用一张表做决定

| 你的情况 | 选哪条 | 第一站 |
|---|---|---|
| 没有独显，只想先做一条成片 | A 现成素材 | [在线工作台](https://studio.midicn.com/workbench/?theme=1-01) |
| 没有独显，但想接第三方服务 | B 第三方 API（生成后上传） | [第 05 课](../l05-api-byok/) |
| 独显 16 GB | C 本地，先试 INT8 | [本地部署页](https://studio.midicn.com/deploy/) 的 16 GB 档 |
| 独显 24 GB+ | C 本地，4 模型池 + Runner 直连 | [第 04 课](../l04-local-deploy/) |
| 不确定机器是否适合 | 先跑只读检测脚本 | [第 04 课](../l04-local-deploy/) 的检测一节 |

如果你还没想好，默认建议是 **A → B 评估 → 需要时再上 C**：先用现成素材把工作台和导出流程跑通，确认自己真的需要自己生成，再投入环境与费用。

## 8 节课怎么排

1. **00 先选路**（本课）：确定路线，打开一个示例项目。
2. [01 模型与许可](../l01-models-and-license/)：认识 4 个模型、营收门槛与署名，挑 1 首 open 曲目。
3. [02 第一首歌](../l02-first-song-workbench/)：走完工作台三步，导出一条 720p 短片。
4. [03 提示词与 seed](../l03-prompt-and-seed/)：理解同题 brief 与固定变量，只改一个变量。
5. [04 本地部署](../l04-local-deploy/)：只读检测硬件，按显存分档，部署后冒烟，再用 Runner 直连工作台。
6. [05 第三方 API](../l05-api-byok/)：BYOK 直连、Key 与费用边界、测试连接。
7. [06 对比与母带](../l06-compare-and-master/)：看懂 QA 硬门禁、歌词门禁、五维代理分。
8. [07 完整 MV](../l07-make-a-mv/)：分镜、字幕、画面与来源记录，导出带 provenance 的项目。

00–03、06 与 07 的大部分内容不需要本地模型；04 的本地生成需要 NVIDIA 独立显卡、ComfyUI 与 Runner，05 需要自己的 API Key。

## 本课动作：打开一个示例，10 分钟看到界面

1. 打开 `https://studio.midicn.com/workbench/?demo=demo-1-01`，等待“已载入 batch-01 示例工程”的提示。
2. 看顶部摘要栏：项目名，以及主题（含时长）、配乐、画面状态 chip 是否齐全。
3. 点左侧三步“1 选主题 / 2 配乐画面 / 3 导出成片”，确认每一步只显示当前卡片；再点“可选调整：分镜、歌词字幕”看默认内容。
4. 在第 3 步“导出成片”查看三项检查清单是否齐备，或是否列出缺项。
5. 不需要登录，不会上传文件；项目草稿保存在本机浏览器，本地上传的素材保存在浏览器 IndexedDB，刷新后自动恢复。

如果页面加载失败，请确认通过站点地址访问而不是直接双击本地文件；若浏览器禁用了本地存储，仍可试用，但草稿不会自动恢复。

## 接下来

读下一课 [01 模型与许可](../l01-models-and-license/)，或先到 [AI 音乐工坊的 S0–S6 流程](../../how-it-works/) 了解为什么同一主题要跑多个模型。
:::

::: en
Welcome to AI Music Studio. This course does not start with “which model is best”; it starts by helping you avoid the common waste: **installing 45 GiB of weights on a laptop with no discrete GPU, or hand-writing storyboards when the machine is already capable**. There are eight lessons, each with an action you can verify in the studio right away.

```image
{"src":"assets/images/studio-learning-path.svg","alt":"The eight-lesson path: choosing a route, models and licences, a first song, prompts and seeds, local deployment, third-party API, comparison and mastering, and a full MV, each with one verifiable studio action.","alt_en":"The eight-lesson path: choosing a route, models and licences, a first song, prompts and seeds, local deployment, third-party API, comparison and mastering, and a full MV, each with one verifiable studio action.","caption":"Original diagram: the eight lessons, three routes and one studio action per lesson — choose a route, then act.","caption_en":"Original diagram: the eight lessons, three routes and one studio action per lesson — choose a route, then act.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Three routes: find your starting point first

**Route A — ready assets (zero setup)**: open the [asset library](https://studio.midicn.com/library.html), pick one of the 25 open tracks, choose “use as score”, then add a template, subtitles and visuals in the online workbench and export a 720p MP4. Best for: first contact, no discrete GPU, a finished clip today, or a quick soundbed for a short video.

**Route B — third-party API (BYOK)**: you have a provider account or compatible endpoint and are willing to pay per use. In step 2 “Score & visual”, choose “Third-party API” on the score card and enter the Base URL, model name and key, then test the connection. The workbench provides the connection test and result upload; generate the audio at your provider and upload it to that channel. Best for: no discrete GPU or not enough VRAM, but you want to connect a third-party service; or when comparing providers.

**Route C — local deployment**: you have a discrete GPU, will install ComfyUI and local models following the guide, and will download and run the MIDICN Studio Runner. You get the full four-model pool: ACE-Step 1.5 XL Turbo, MiniMax Music 3, ACE Music V1 Flash INT8 and Stable Audio 3 Medium Base; once ready, generate music or video shots from the workbench “Local generate” panel and fill the project automatically. Best for: privacy and long-term cost, repeated same-brief comparisons, or producing themes beyond this batch.

## Decide with one table

| Your situation | Route | First stop |
|---|---|---|
| No discrete GPU, just need one finished clip | A, ready assets | [Workbench](https://studio.midicn.com/workbench/?theme=1-01) |
| No discrete GPU, but want a third-party service | B, third-party API (generate, then upload) | [Lesson 05](../l05-api-byok/) |
| 16 GB GPU | C, try INT8 first | The 16 GB tier on the [deploy page](https://studio.midicn.com/deploy/) |
| 24 GB+ GPU | C, full pool + Runner direct generation | [Lesson 04](../l04-local-deploy/) |
| Unsure whether your machine fits | Run the read-only check first | The check section in [Lesson 04](../l04-local-deploy/) |

If you are unsure, the default recommendation is **A → evaluate B → C when needed**: prove the workbench and export pipeline with ready assets, confirm you actually need to generate, then invest in models and fees.

## How the eight lessons fit together

1. **00 Choose a route** (this lesson): pick a route and open a demo project.
2. [01 Models and licences](../l01-models-and-license/): meet the four models, revenue thresholds and credits, and pick one open track.
3. [02 Your first song](../l02-first-song-workbench/): walk the three workbench steps and export a 720p clip.
4. [03 Prompts and seeds](../l03-prompt-and-seed/): understand the shared brief and controlled variables; change one thing at a time.
5. [04 Local deployment](../l04-local-deploy/): read-only hardware check, tier by VRAM, install, smoke-test and connect the Runner.
6. [05 Third-party API](../l05-api-byok/): direct BYOK connection, keys, fees and testing.
7. [06 Comparisons and mastering](../l06-compare-and-master/): objective QA gates, lyric gate, five-dimension proxy scores.
8. [07 A full MV](../l07-make-a-mv/): shots, subtitles, visuals, provenance and export.

Lessons 00–03, 06 and most of 07 need no local model; local generation in 04 needs an NVIDIA discrete GPU, ComfyUI and the Runner, while 05 needs your own API key.

## Lesson action: open a demo and see the interface in 10 minutes

1. Open `https://studio.midicn.com/workbench/?demo=demo-1-01` and wait for the “Loaded the first batch-01 demo project” notice.
2. Read the top summary bar: are the project name and the topic (with duration), score and visual chips present?
3. Click the three steps “1 Topic / 2 Score & visual / 3 Export” on the left and confirm each shows one card; then open “Optional: shots, lyrics” to see the pre-filled content.
4. In step 3 “Export”, check whether the three-item checklist is complete or lists missing items.
5. No login, no upload: drafts stay in this browser and uploaded media persists in browser IndexedDB across refreshes.

If the page fails to load, make sure you opened the site URL rather than a local file. If local storage is disabled, you can still try the workbench, but drafts will not be restored.

## Next

Read [Lesson 01: models and licences](../l01-models-and-license/), or start with [the S0–S6 pipeline](../../how-it-works/) to understand why one theme runs through several models.
:::

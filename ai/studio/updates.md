---
id: "studio/updates"
site: "ai"
cat: "M"
title: "AI 音乐工坊更新记录：batch-01 发布与双站融合"
title_en: "AI Music Studio updates: batch-01 release and two-site integration"
summary: "36曲与十主题、开放素材、Release校验、模型图鉴与课程上线、全站入口。"
summary_en: "Batch-01's ten themes and 36 tracks, open assets and Release checks, model profiles, lessons, workbench fixes and site-wide entries."
level: "core"
tags: ["AI音乐工坊", "更新记录", "batch-01", "发布", "双站"]
tags_en: ["ai music studio", "changelog", "batch-01", "release", "two-site"]
alias: ["更新记录", "updates", "版本记录"]
order: 925
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/README.md
  - https://github.com/midicn/ai-music-studio/releases/tag/studio-batch-01
updated: "2026-12-30"
example_mode: "references"
example_basis: "发布数字、修复条数与站点状态来自 batch-01/summary.json、site-data/downloads.json、library.json、mvs.json 与 GitHub Release studio-batch-01（2026-12-30 复核）。"
---

::: zh

这份更新记录只写已经发生并可核验的事：数字来自 [studio.midicn.com](https://studio.midicn.com/) 的站点数据与 GitHub Release，未完成的部分明确标出。当前版本是 **Studio 站点上线后的首个稳定内容批次（batch-01）**，同步完成 4 模型图鉴、8 节入门课、5 条示范管线与全站双主场入口。

```image
{"src":"assets/images/studio-map.svg","alt":"AI 音乐工坊流程图：22 类 220 主题经过本地多模型同题生成、QA 与歌词门禁，产出免费素材库、AI 学院内容与 Studio 数据站，运行反馈再回流下一批生产。","alt_en":"AI Music Studio flow: 22 categories and 220 themes go through local multi-model generation, QA and a lyric gate, feeding the free asset library, academy content and the Studio data site, with feedback returning to the next batch.","caption":"自绘示意图：一次生产、三处复用；本页记录的是已交付的 batch-01，剩余 210 个主题仍在规划中。","caption_en":"Original diagram: one production run, three reusable outputs; this page covers the delivered batch-01, while 210 remaining themes are still planned.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## batch-01：10 个主题、36 首曲、10 支 MV

| 项目 | 已交付 | 说明 |
|---|---|---|
| 主题 | 10 个已发布 / 220 个规划 | 4 个人声主题、6 个器乐主题；其余 210 个主题尚未生产 |
| 模型级曲目 | 36 首全部通过 12 项 QA | 4 模型池按主题类型调用，人声主题不打分 Stable Audio |
| 公开状态 | 26 首 `open`，10 首 `pending_review` | 10 首 pending 全为 ACE Music V1 Flash INT8，仅试听 |
| 示范 MV | 10 支完成，9 支进入公开包 | 19-01 配乐为 pending，MV 同步挂起 |
| 公开首选 | 10 个主题均有 `public_best_pick` | MiniMax Music 3 获 6 个、ACE-Step 1.5 XL Turbo 4 个；19-01 由 MiniMax 顺延 |
| 许可 | 4 个模型全部登记 | ACE-Step 1.5 XL Turbo / MiniMax Music 3 / ACE Music V1 Flash INT8 / Stable Audio 3 Medium Base |
| 发布包 | 3 个资产包已上传并校验 | GitHub Release `studio-batch-01`：open MP3 约 109.0 MB、MV 约 174.8 MB、records 约 0.4 MB |

公开口径：允许免费商用（附条件）、建议标注 AI 生成、不保证独占版权；每个模型的具体营收门槛、署名与服务化条款见 [许可与使用](../license-and-use/) 与 4 篇模型图鉴。

## AI 学院专栏：从 4 篇扩到 19 篇

本次在 AI 学院 `ai.midicn.com/studio/` 补齐 P0 内容并完成课程主体：

- **4 篇模型图鉴**：[ACE-Step 1.5 XL Turbo](../models/model-ace-step-1-5-xl-turbo/)、[MiniMax Music 3](../models/model-minimax-music-3/)、[ACE Music V1 Flash INT8](../models/model-ace-music-v1-flash/)、[Stable Audio 3 Medium Base](../models/model-stable-audio-3-medium-base/)。
- **8 节入门课**：从 [00 先选路](../learn/00-start-here/) 到 [07 完整 MV](../learn/l07-make-a-mv/)，每课配一个可验证的工坊动作。
- **管线与修复**：[vocal-pop-48s 示范管线](../pipelines/vocal-pop-48s/) 逐槽写明具体模型；[人声 MV 字幕同步修复](../fixes/mv-lyric-sync/) 记录根因、验证与未覆盖边界。
- **路由与互链**：修复 `ai.midicn.com/studio/` 入口 404（现在跳转到专栏首页），新增 4 张原创示意图（模型池、学习路径、工作台流程、本地部署），并生成 `crosslinks.json` 把模型/主题/管线映射到 Studio 深链。
- **双站入口**：全站首页与音乐导航置顶“AI 音乐双主场”卡片：学 AI 音乐（学院）与做 AI 音乐（工坊）；导航站“AI 音乐 · 做音乐”分组新增 AI 工坊入口。

## Studio 工坊：工作台与数据口径更新

- **工作台深链**：`?model=<slug>` 自动载入该模型最高分开放曲目（ACE Music V1 Flash 无开放曲目时给出说明与素材库/部署入口）；`?pipeline=<id>` 载入主题并套用管线模板；`?panel=model` 直接跳到第 04 步；未知或 `pending_review` 素材给出明确提示而不越权。
- **工作台切换**：主题、配乐/画面通道、语言切换的隔离与草稿恢复已在上一轮修复；本轮补充管线/模型深链的参数校验。
- **数据门禁**：新增 `build_crosslinks.py`、`check_crosslinks.py`、`check_site_consistency.py`，在投影阶段自动生成 `crosslinks.json` 并校验 4 模型、已发布主题、5 条管线与计数一致。
- **站点文档**：`music-studio/README.md` 中“Release 尚未上传”等过时描述已更新为 `uploaded_release_verified` 与 231 个投影 JSON 的实际状态。

## 仍待完成，不藏着

- **主题生产**：220 个规划主题中只完成了 batch-01 的 10 个；剩余 210 个需要按批次继续生产（每批停下交验收报告），不能把规划数当作已交付数。
- **AI 专栏扩展**：P1 的剩余管线拆解、bench 实测、更多 fixes 与主题拆解列入后续批次；P0 12 篇与 8 节课程已齐。
- **人工听感**：代理分为自动声学评审，不是人工听感或版权保证；定稿与发行前请复听并核对许可。
- **画面逐镜直译**：人声 MV 已保证选曲/音轨/字幕同步；逐镜与歌词字面一一对应仍需重生成 keyframes/shots。
- **本地 Runner**：本地部署页当前最稳路径是 ComfyUI 生成后上传；更远期的本地“工作台 + 精选量化模型”安装器仍是长期计划，本版本未发布。

后续每批发布都会在这页追加日期、变更与可核验数字；发现 MV 字幕或素材状态问题，可先对照 [修复记录](../fixes/mv-lyric-sync/) 与 [S0–S6 流程](../how-it-works/)。

:::

::: en

This changelog states only what has happened and can be verified: numbers come from site data at [studio.midicn.com](https://studio.midicn.com/) and the GitHub Release, and unfinished parts are labelled. The current version is **the first stable content batch after the Studio site went live (batch-01)**, shipped together with four model profiles, eight lessons, five demonstration pipelines and site-wide twin entry cards.

```image
{"src":"assets/images/studio-map.svg","alt":"AI Music Studio flow: 22 categories and 220 themes go through local multi-model generation, QA and a lyric gate, feeding the free asset library, the academy content and the Studio data site, with feedback returning to the next batch.","alt_en":"AI Music Studio flow: 22 categories and 220 themes go through local multi-model generation, QA and a lyric gate, feeding the free asset library, the academy content and the Studio data site, with feedback returning to the next batch.","caption":"Original diagram: one production run, three reusable outputs; this page records the delivered batch-01, while 210 remaining themes are still planned.","caption_en":"Original diagram: one production run, three reusable outputs; this page records the delivered batch-01, while 210 remaining themes are still planned.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Batch-01: 10 themes, 36 tracks, 10 MVs

| Item | Delivered | Notes |
|---|---|---|
| Themes | 10 published / 220 planned | 4 vocal and 6 instrumental themes; the other 210 are not produced yet |
| Model tracks | 36, all passing the 12 QA checks | Four-model pool called by theme type; Stable Audio is not run on vocal themes |
| Release status | 26 `open`, 10 `pending_review` | All 10 pending tracks are ACE Music V1 Flash INT8, preview only |
| Demo MVs | 10 made, 9 in the public bundle | Theme 19-01's score is pending, so its MV is pending too |
| Public picks | Every theme has a `public_best_pick` | MiniMax Music 3 six, ACE-Step 1.5 XL Turbo four; 19-01 fell through to MiniMax |
| Licences | All four models documented | ACE-Step 1.5 XL Turbo / MiniMax Music 3 / ACE Music V1 Flash INT8 / Stable Audio 3 Medium Base |
| Bundles | Three assets uploaded and verified | GitHub Release `studio-batch-01`: open MP3 ~109.0 MB, MV ~174.8 MB, records ~0.4 MB |

Public terms: free commercial use with conditions, AI-generated labelling recommended, exclusivity not guaranteed; per-model revenue thresholds, credits and serving terms are in [Licence and use](../license-and-use/) and the four model profiles.

## AI Academy column: from 4 to 19 articles

This round completed the P0 content and the main course body at `ai.midicn.com/studio/`:

- **Four model profiles**: [ACE-Step 1.5 XL Turbo](../models/model-ace-step-1-5-xl-turbo/), [MiniMax Music 3](../models/model-minimax-music-3/), [ACE Music V1 Flash INT8](../models/model-ace-music-v1-flash/) and [Stable Audio 3 Medium Base](../models/model-stable-audio-3-medium-base/).
- **Eight lessons**: from [00 choose a route](../learn/00-start-here/) to [07 a full MV](../learn/l07-make-a-mv/), each with one verifiable studio action.
- **Pipelines and fixes**: [the vocal-pop-48s pipeline](../pipelines/vocal-pop-48s/) names every model; [the MV subtitle-sync fix](../fixes/mv-lyric-sync/) records causes, verification and remaining boundaries.
- **Routing and links**: fixed the `ai.midicn.com/studio/` 404 (now redirects to the column index), added four original diagrams (model pool, learning path, workbench flow, local deployment) and generated `crosslinks.json` mapping models, themes and pipelines to Studio deep links.
- **Twin entries**: the main homepage and music directory now lead with an “AI music, two front doors” card — learn at the academy, make at the studio; the directory's “AI music & making” group also lists the Studio.

## Studio: workbench and data consistency

- **Workbench deep links**: `?model=<slug>` loads that model's highest-scoring open track (for ACE Music V1 Flash with no open tracks it explains why and links to the library and deploy page); `?pipeline=<id>` loads its theme and template; `?panel=model` jumps to step 04; unknown or `pending_review` assets get clear notices rather than bypassing locks.
- **Switching**: topic, score/visual channel and language-switch isolation and draft restore were fixed previously; this round adds validated pipeline and model deep links.
- **Data gates**: new `build_crosslinks.py`, `check_crosslinks.py` and `check_site_consistency.py` generate `crosslinks.json` during projection and verify four models, published themes, five pipelines and counts.
- **Docs**: stale “Release not uploaded yet” notes in `music-studio/README.md` now state `uploaded_release_verified` and the actual 231 projected JSON files.

## Still unfinished — stated plainly

- **Theme production**: only 10 of 220 planned themes are done (batch-01); the remaining 210 need further batches, each stopping for an acceptance report. Planned counts are not delivered counts.
- **Academy expansion**: P1 pipeline breakdowns, benchmark notes, more fixes and theme deep-dives remain; the P0 12 articles and eight lessons are complete.
- **Human listening**: proxy scores are automatic acoustic review, not a guarantee of taste or copyright safety; listen and check licences before release.
- **Literal shot-to-lyric visuals**: vocal MVs now guarantee pick, audio and subtitle sync; literal line-by-line visuals still need regenerated keyframes and shots.
- **Local Runner**: the stable local path is ComfyUI generation plus upload; a later “workbench + curated quantised models” installer remains a long-term plan and is not part of this release.

Future releases will append dates, changes and verifiable numbers here; for MV subtitle or asset-status issues, start with [the fix log](../fixes/mv-lyric-sync/) and [the S0–S6 workflow](../how-it-works/).

:::

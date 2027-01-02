---
id: "studio/updates"
site: "ai"
cat: "M"
title: "AI 音乐工坊更新记录：batch-01 发布与双站融合"
title_en: "AI Music Studio updates: batch-01 release and two-site integration"
summary: "36曲与十主题、开放素材、Release校验、模型图鉴与课程上线、全站入口。"
summary_en: "Batch-01's ten themes and 36 tracks, open assets and Release checks, model profiles, lessons, workbench fixes and site-wide entries."
level: core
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
updated: 2027-01-02
example_mode: "references"
example_basis: "发布数字、修复条数与站点状态来自 batch-01/summary.json、site-data/downloads.json、library.json、mvs.json、GitHub Release studio-batch-01 与 2026-12-31 工作台发布记录。"
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
content_type: article
---

::: zh
这份更新记录只写已经发生并可核验的事：数字来自 [studio.midicn.com](https://studio.midicn.com/) 的站点数据与 GitHub Release，未完成的部分明确标出。当前版本是 **Studio 站点上线后的首个稳定内容批次（batch-01）**，同步完成 4 模型图鉴、8 节入门课、5 条示范管线与全站双主场入口；2026-12-31 又上线了类桌面工作台 2.0 与本地 Runner 1.0.0。

```image
{"src":"assets/images/studio-map.svg","alt":"AI 音乐工坊流程图：22 类 220 主题经过本地多模型同题生成、QA 与歌词门禁，产出免费素材库、AI 学院内容与 Studio 工具站，运行反馈再回流下一批生产。","alt_en":"AI Music Studio flow: 22 categories and 220 themes go through local multi-model generation, QA and a lyric gate, feeding the free asset library, academy content and the Studio tools site, with feedback returning to the next batch.","caption":"自绘示意图：一次生产、三处复用；本页记录的是已交付的 batch-01，剩余 210 个主题仍在规划中。","caption_en":"Original diagram: one production run, three reusable outputs; this page covers the delivered batch-01, while 210 remaining themes are still planned.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## batch-01：10 个主题、36 首曲、10 支 MV

| 项目 | 已交付 | 说明 |
|---|---|---|
| 主题 | 10 个已发布 / 220 个规划 | 4 个人声主题、6 个器乐主题；其余 210 个主题尚未生产 |
| 模型级曲目 | 36 首全部通过 12 项 QA | 4 模型池按主题类型调用，人声主题不打分 Stable Audio |
| 公开状态 | 25 首 `open`，11 首 `pending_review` | 10 首为 ACE Music V1 Flash INT8（许可挂起，仅试听）；1 首为 4-01 ACE-Step 1.5 XL Turbo（2026-12-31 发现开头含非预期真人署名且漏唱 2 行，已撤下试听/导出） |
| 示范 MV | 10 支完成，9 支进入公开包 | 19-01 配乐为 pending，MV 同步挂起 |
| 公开首选 | 10 个主题均有 `public_best_pick` | MiniMax Music 3 获 6 个、ACE-Step 1.5 XL Turbo 4 个；19-01 由 MiniMax 顺延 |
| 许可 | 4 个模型全部登记 | ACE-Step 1.5 XL Turbo / MiniMax Music 3 / ACE Music V1 Flash INT8 / Stable Audio 3 Medium Base |
| 发布包 | 3 个资产包已上传并校验 | GitHub Release `studio-batch-01`：open MP3 约 102.7 MB（25 首）、MV 约 174.8 MB（9 支）、records 约 1.0 MB（625 条含逐文件 SHA-256） |

公开口径：允许免费商用（附条件）、建议标注 AI 生成、不保证独占版权；每个模型的具体营收门槛、署名与服务化条款见 [许可与使用](../license-and-use/) 与 4 篇模型图鉴。

## AI 学院专栏：从 4 篇扩到 19 篇

本次在 AI 学院 `ai.midicn.com/studio/` 补齐 P0 内容并完成课程主体：

- **4 篇模型图鉴**：[ACE-Step 1.5 XL Turbo](../models/model-ace-step-1-5-xl-turbo/)、[MiniMax Music 3](../models/model-minimax-music-3/)、[ACE Music V1 Flash INT8](../models/model-ace-music-v1-flash/)、[Stable Audio 3 Medium Base](../models/model-stable-audio-3-medium-base/)。
- **8 节入门课**：从 [00 先选路](../learn/00-start-here/) 到 [07 完整 MV](../learn/l07-make-a-mv/)，每课配一个可验证的工坊动作。
- **管线与修复**：[vocal-pop-48s 示范管线](../pipelines/vocal-pop-48s/) 逐槽写明具体模型；[人声 MV 字幕同步修复](../fixes/mv-lyric-sync/) 记录根因、验证与未覆盖边界。
- **路由与互链**：修复 `ai.midicn.com/studio/` 入口 404（现在跳转到专栏首页），新增 4 张原创示意图（模型池、学习路径、工作台流程、本地部署），并生成 `crosslinks.json` 把模型/主题/管线映射到 Studio 深链。
- **双站入口**：全站首页与音乐导航置顶“AI 音乐双主场”卡片：学 AI 音乐（学院）与做 AI 音乐（工坊）；导航站“AI 音乐 · 做音乐”分组新增 AI 工坊入口。

## Studio 工坊：工作台与数据口径更新

- **工作台深链**：`?model=<slug>` 自动载入该模型最高分开放曲目（ACE Music V1 Flash 无开放曲目时给出说明与素材库/部署入口）；`?pipeline=<id>` 载入主题并套用管线模板；`?panel=model` 直接跳到第 2 步“配乐画面”；未知或 `pending_review` 素材给出明确提示而不越权。
- **工作台切换**：主题、配乐/画面通道、语言切换的隔离与草稿恢复已在上一轮修复；本轮补充管线/模型深链的参数校验。
- **数据门禁**：新增 `build_crosslinks.py`、`check_crosslinks.py`、`check_site_consistency.py`，在投影阶段自动生成 `crosslinks.json` 并校验 4 模型、已发布主题、5 条管线与计数一致。
- **站点文档**：`music-studio/README.md` 中“Release 尚未上传”等过时描述已更新为 `uploaded_release_verified` 与 231 个投影 JSON 的实际状态。

## 2026-12-31：工作台 2.0（类桌面界面、三步流程、稳定播放与本地 Runner）

- **三步主流程**：工作台把主流程收为“1 选主题或示例 → 2 准备配乐与画面 → 3 预览并导出成片”，分镜与歌词字幕收进“可选调整”，默认分镜与字幕不改也能直接导出。
- **播放与切换稳定性**：重写播放时钟与画面同步（墙钟为准、漂移超过 0.35 秒校正，25 秒站点预览配乐自动循环）；修复主题切换后配乐不自动加载的问题；主题、配乐/画面通道与中英文切换会保留草稿。
- **本地素材持久化**：本地上传的配乐、画面与生成结果存入浏览器 IndexedDB（`midicn-studio-media-v1`），刷新后自动恢复，不再“刷新会丢”；清除浏览器数据前仍应导出工程 JSON 并保留原文件。
- **本地 Runner 1.0.0**：部署页提供 `midicn-studio-runner.py`（Python 3.9+，零第三方依赖，仅监听 `127.0.0.1:7790`）；工作台右侧“本地生成”面板可直接提交配乐或视频镜头任务，生成完成后自动填入当前工程并写入“最近生成”。支持 ACE-Step 1.5 XL Turbo、MiniMax Music 3、ACE Music V1 Flash INT8、Stable Audio 3 Medium Base 四个配乐模型，以及 Z-Image Turbo 关键帧 + LTX-2.5 22B Distilled NVFP4 图生视频。
- **通道与边界**：配乐与画面各有四条通道；第三方 API（BYOK）通道目前提供 Base URL、模型名、Key 的连接测试与结果上传，不代收费、不存 Key，真正生成仍在服务商处完成。`pending_review` 素材继续锁定，不可载入或导出。
- **文档与构建**：AI 学院 8 节入门课、示范管线、模型图鉴与本页同步改为三步工作台、Runner 直连与 IndexedDB 持久化口径；工作台 2.0 自构建 `20261231f` 上线，13 个验收套件与 38 项线上检查通过。

## 2026-12-31：生成台账审计与 4-01 ACE-Step 挂起

- **台账审计**：`music-studio/batches/batch-01/provenance-ledger.json` 与 `生成台账审计报告.md` 落地，10 主题 / 36 条曲目 / 36 组 recipe+workflow / 10 支 MV（115 镜、230 个工作流）逐文件 SHA-256 串联；记录包升级为 625 条、逐文件 SHA-256，并补齐提示词、QA、ASR、逐镜记录/工作流、教程工作流、许可快照、字体 OFL 与反馈台账。详见 [S0–S6 流程](../how-it-works/) 与 [许可与使用](../license-and-use/)。
- **4-01 ACE-Step 挂起**：全曲 ASR 复核发现 4-01 的 ACE-Step 1.5 XL Turbo 在 0–2 秒出现非预期真人署名“词曲 李宗盛”，且 24 行歌词仅匹配 22 行（漏第 1–2 行）。已将其由 `open` 改为 `pending_review`，写入 `release_hold`，删除公开试听与导出；其他 11 首人声全曲 ASR 未发现真人署名/词曲类异常。4-01 公开首选与 MV 配乐仍为 MiniMax Music 3（24/24），不受影响。
- **发布包重建**：open MP3 包由 26 首改为 **25 首**（约 102.7 MB）；MV 包 9 支（约 174.8 MB，补齐 `LICENSE.json`/`CREDITS.md`）；records 包 625 条（约 1.0 MB）。
- **许可口径修正**：新增 `models/visual-tools-registry.json`，登记 Z-Image Turbo（Apache-2.0）、LTX-2.5（LTX-2.x Community License，1000 万美元营收门槛）、faster-whisper-small（MIT）、FFmpeg 9.0.2（本地 GPLv3 工具）、Noto Serif/Sans SC（OFL 1.1）、mp4-muxer（MIT）；补齐 8 个视觉权重 SHA-256 与许可原文快照、字体 OFL 文本，10 支 MV 的 `license-card.md` 全部重写。公开口径改为“模型许可允许免费商用（附条件，非全部 OSI 开源）+ 建议标注 AI 生成 + 不保证独占版权 + 不承诺零法律风险”。
- **日志与反馈**：`logs/README.md` 说明 2026-12-29 初始轮次日志与最终重跑稿差异（最终以 recipe/workflow/QA/ASR/MV 记录与哈希为准）；`feedback/ledger.jsonl` 增至 8 条，`applied/` 一一对应，新增 007（4-01 挂起）与 008（台账哈希链与视觉许可）。

## 仍待完成，不藏着

- **主题生产**：220 个规划主题中只完成了 batch-01 的 10 个；剩余 210 个需要按批次继续生产（每批停下交验收报告），不能把规划数当作已交付数。
- **AI 专栏扩展**：P1 的剩余管线拆解、bench 实测、更多 fixes 与主题拆解列入后续批次；P0 12 篇与 8 节课程已齐。
- **人工听感**：代理分为自动声学评审，不是人工听感或版权保证；定稿与发行前请复听并核对许可。
- **画面逐镜直译**：人声 MV 已保证选曲/音轨/字幕同步；逐镜与歌词字面一一对应仍需重生成 keyframes/shots。
- **本地 Runner 与长期安装器**：本地直连工作台与 Runner 1.0.0 已上线，用户需自备 ComfyUI 与模型权重；更远期的“工作台 + 精选量化模型”一键安装器仍是长期计划，本版本未发布。

后续每批发布都会在这页追加日期、变更与可核验数字；发现 MV 字幕或素材状态问题，可先对照 [修复记录](../fixes/mv-lyric-sync/) 与 [S0–S6 流程](../how-it-works/)。
:::

::: en
This changelog states only what has happened and can be verified: numbers come from site data at [studio.midicn.com](https://studio.midicn.com/) and the GitHub Release, and unfinished parts are labelled. The current version is **the first stable content batch after the Studio site went live (batch-01)**, shipped together with four model profiles, eight lessons, five demonstration pipelines and site-wide twin entry cards.

```image
{"src":"assets/images/studio-map.svg","alt":"AI Music Studio flow: 22 categories and 220 themes go through local multi-model generation, QA and a lyric gate, feeding the free asset library, the academy content and the Studio tools site, with feedback returning to the next batch.","alt_en":"AI Music Studio flow: 22 categories and 220 themes go through local multi-model generation, QA and a lyric gate, feeding the free asset library, the academy content and the Studio tools site, with feedback returning to the next batch.","caption":"Original diagram: one production run, three reusable outputs; this page records the delivered batch-01, while 210 remaining themes are still planned.","caption_en":"Original diagram: one production run, three reusable outputs; this page records the delivered batch-01, while 210 remaining themes are still planned.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Batch-01: 10 themes, 36 tracks, 10 MVs

| Item | Delivered | Notes |
|---|---|---|
| Themes | 10 published / 220 planned | 4 vocal and 6 instrumental themes; the other 210 are not produced yet |
| Model tracks | 36, all passing the 12 QA checks | Four-model pool called by theme type; Stable Audio is not run on vocal themes |
| Release status | 25 `open`, 11 `pending_review` | 10 are ACE Music V1 Flash INT8 (licence hold, preview only); 1 is 4-01 ACE-Step 1.5 XL Turbo (held on 2026-12-31 after an unexpected real-person credit and two missed lyric lines were found; preview/export withdrawn) |
| Demo MVs | 10 made, 9 in the public bundle | Theme 19-01's score is pending, so its MV is pending too |
| Public picks | Every theme has a `public_best_pick` | MiniMax Music 3 six, ACE-Step 1.5 XL Turbo four; 19-01 fell through to MiniMax |
| Licences | All four models documented | ACE-Step 1.5 XL Turbo / MiniMax Music 3 / ACE Music V1 Flash INT8 / Stable Audio 3 Medium Base |
| Bundles | Three assets uploaded and verified | GitHub Release `studio-batch-01`: open MP3 ~102.7 MB (25 tracks), MV ~174.8 MB (9 MVs), records ~1.0 MB (625 entries with per-file SHA-256) |

Public terms: free commercial use with conditions, AI-generated labelling recommended, exclusivity not guaranteed; per-model revenue thresholds, credits and serving terms are in [Licence and use](../license-and-use/) and the four model profiles.

## AI Academy column: from 4 to 19 articles

This round completed the P0 content and the main course body at `ai.midicn.com/studio/`:

- **Four model profiles**: [ACE-Step 1.5 XL Turbo](../models/model-ace-step-1-5-xl-turbo/), [MiniMax Music 3](../models/model-minimax-music-3/), [ACE Music V1 Flash INT8](../models/model-ace-music-v1-flash/) and [Stable Audio 3 Medium Base](../models/model-stable-audio-3-medium-base/).
- **Eight lessons**: from [00 choose a route](../learn/00-start-here/) to [07 a full MV](../learn/l07-make-a-mv/), each with one verifiable studio action.
- **Pipelines and fixes**: [the vocal-pop-48s pipeline](../pipelines/vocal-pop-48s/) names every model; [the MV subtitle-sync fix](../fixes/mv-lyric-sync/) records causes, verification and remaining boundaries.
- **Routing and links**: fixed the `ai.midicn.com/studio/` 404 (now redirects to the column index), added four original diagrams (model pool, learning path, workbench flow, local deployment) and generated `crosslinks.json` mapping models, themes and pipelines to Studio deep links.
- **Twin entries**: the main homepage and music directory now lead with an “AI music, two front doors” card — learn at the academy, make at the studio; the directory's “AI music & making” group also lists the Studio.

## Studio: workbench and data consistency

- **Workbench deep links**: `?model=<slug>` loads that model's highest-scoring open track (for ACE Music V1 Flash with no open tracks it explains why and links to the library and deploy page); `?pipeline=<id>` loads its theme and template; `?panel=model` jumps to step 2, Score & visual; unknown or `pending_review` assets get clear notices rather than bypassing locks.
- **Switching**: topic, score/visual channel and language-switch isolation and draft restore were fixed previously; this round adds validated pipeline and model deep links.
- **Data gates**: new `build_crosslinks.py`, `check_crosslinks.py` and `check_site_consistency.py` generate `crosslinks.json` during projection and verify four models, published themes, five pipelines and counts.
- **Docs**: stale “Release not uploaded yet” notes in `music-studio/README.md` now state `uploaded_release_verified` and the actual 231 projected JSON files.

## 2026-12-31: Workbench 2.0 — desktop-like UI, three-step flow, stable playback and the local Runner

- **Three main steps**: the workbench now runs “1 pick a topic or demo → 2 prepare score and visual → 3 preview and export”, with shots and lyrics tucked under “Optional”; the pre-filled shots and subtitles can be exported without edits.
- **Playback and switching stability**: playback clock and picture sync were rewritten (wall clock is authoritative, drift over 0.35 s is corrected, 25 s site preview scores loop automatically); switching topics now auto-loads the score; topic, score/visual channels and language switches keep the draft.
- **Local media persistence**: uploaded score, visual and generation results are stored in browser IndexedDB (`midicn-studio-media-v1`) and restored after refresh, no longer lost on refresh; export the project JSON and keep originals before clearing browser data.
- **Local Runner 1.0.0**: the deploy page offers `midicn-studio-runner.py` (Python 3.9+, zero third-party dependencies, listens only on `127.0.0.1:7790`). The “Local generate” panel submits music or video jobs to your ComfyUI, then fills the current project and records them under “Recent generations”. Music supports ACE-Step 1.5 XL Turbo, MiniMax Music 3, ACE Music V1 Flash INT8 and Stable Audio 3 Medium Base; video uses Z-Image Turbo keyframes plus LTX-2.5 22B Distilled NVFP4 image-to-video.
- **Channels and boundaries**: score and visual each have four channels; the third-party API (BYOK) channel provides a Base URL / model / key connection test and result upload, charges nothing, stores no keys and leaves generation at the provider. `pending_review` assets stay locked and cannot be loaded or exported.
- **Docs and build**: the eight lessons, demo pipeline, model profiles and this page now describe the three-step workbench, Runner generation and IndexedDB persistence; Workbench 2.0 shipped from build `20261231f` with 13 acceptance suites and 38 live checks passing.

## 2026-12-31: Provenance audit and the 4-01 ACE-Step hold

- **Provenance audit**: `music-studio/batches/batch-01/provenance-ledger.json` and `生成台账审计报告.md` now chain all 10 themes / 36 tracks / 36 recipe+workflow pairs / 10 MVs (115 shots, 230 MV workflows) with per-file SHA-256. The records bundle grows to 625 entries with per-file SHA-256 and adds prompts, QA, ASR, per-shot records/workflows, tutorial workflows, licence snapshots, font OFL texts and the feedback ledger.
- **4-01 ACE-Step hold**: full-track ASR found an unexpected real-person credit “詞曲 李宗盛” at 0–2 s in 4-01 ACE-Step 1.5 XL Turbo, plus two missed lyric lines (22/24). It moved from `open` to `pending_review` with a `release_hold`, and its public preview/export were removed. The other 11 vocal tracks showed no real-person credit/songwriting attribution anomaly. Theme 4-01's public pick and MV score remain MiniMax Music 3 (24/24).
- **Rebuilt bundles**: open MP3 bundle is now **25 tracks** (~102.7 MB); MV bundle 9 MVs (~174.8 MB, with `LICENSE.json`/`CREDITS.md` added); records bundle 625 entries (~1.0 MB).
- **Licence wording**: `models/visual-tools-registry.json` registers Z-Image Turbo (Apache-2.0), LTX-2.5 (LTX-2.x Community License, US$10M revenue threshold), faster-whisper-small (MIT), FFmpeg 9.0.2 (local GPLv3 tool), Noto Serif/Sans SC (OFL 1.1) and mp4-muxer (MIT), with 8 visual weight SHA-256 values, licence snapshots and OFL texts; all 10 MV `license-card.md` files were rewritten. Public wording is now “free commercial use under conditions (not all OSI open source) + AI-generated label recommended + exclusivity not guaranteed + no zero-risk claim”.
- **Logs and feedback**: `logs/README.md` explains that the 2026-12-29 initial-pass logs differ from the final reruns (final evidence is recipe/workflow/QA/ASR/MV records plus hashes); `feedback/ledger.jsonl` has 8 entries with matching `applied/` files, adding 007 (4-01 hold) and 008 (ledger hash chain and visual licences).

## Still unfinished — stated plainly

- **Theme production**: only 10 of 220 planned themes are done (batch-01); the remaining 210 need further batches, each stopping for an acceptance report. Planned counts are not delivered counts.
- **Academy expansion**: P1 pipeline breakdowns, benchmark notes, more fixes and theme deep-dives remain; the P0 12 articles and eight lessons are complete.
- **Human listening**: proxy scores are automatic acoustic review, not a guarantee of taste or copyright safety; listen and check licences before release.
- **Literal shot-to-lyric visuals**: vocal MVs now guarantee pick, audio and subtitle sync; literal line-by-line visuals still need regenerated keyframes and shots.
- **Local Runner and installer**: direct local generation via Runner 1.0.0 is live, and users bring their own ComfyUI and weights; a later one-click “workbench + curated quantised models” installer remains a long-term plan and is not part of this release.

Future releases will append dates, changes and verifiable numbers here; for MV subtitle or asset-status issues, start with [the fix log](../fixes/mv-lyric-sync/) and [the S0–S6 workflow](../how-it-works/).
:::

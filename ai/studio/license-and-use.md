---
id: "studio/license-and-use"
site: "ai"
cat: "M"
title: "AI 音乐工坊：许可与使用边界"
title_en: "Studio Licences and Use Boundaries"
summary: "四个模型的许可卡、必填署名、营收门槛、服务化限制与下载状态"
summary_en: "Licence cards, required credits, revenue thresholds, service limits and download status for the studio's four local music models."
level: "core"
tags: ["AI音乐工坊", "模型许可", "商用", "署名", "知识产权"]
tags_en: ["ai music studio", "model licence", "commercial use", "attribution", "intellectual property"]
alias: ["工坊许可", "模型许可卡", "免费商用条件", "pending_review"]
order: 912
links: ["[[glossary:sync-license]]", "[[glossary:mastering]]"]
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/models/model-registry.json
  - https://huggingface.co/ACE-Music/acestep-v15-xl-turbo
  - https://huggingface.co/MiniMaxAI/MiniMax-Music3
  - https://huggingface.co/ACE-Music/ACE-Music-V1-Flash
  - https://huggingface.co/stabilityai/stable-audio-3-medium-base
updated: "2026-12-31"
example_mode: "references"
example_basis: "许可名称、条件、营收门槛与署名词来自 music-studio/models/model-registry.json、visual-tools-registry.json 及 licenses/ 目录内的官方许可快照（音频 2026-12-29 抓取、2026-12-30 核对；视觉/工具 2026-12-31 补齐）。"
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
---

::: zh

AI 音乐工坊只用本地模型，但“本地跑”不等于“随便用”。四个音频模型都可免费商用，但条款形态不同：只有 ACE-Step 1.5 XL Turbo 是无条件 MIT，其余三个是带署名、营收门槛或服务化条款的社区许可；画面与工具链同样不是全部开源（Z-Image Turbo 为 Apache-2.0，LTX-2.5 为有 1000 万美元营收门槛的社区许可，FFmpeg 为本地 GPLv3 工具）。本页把每条条件写成可执行的清单，既用于工坊自己的发布决策，也供你下载素材前后核对。**以下是工程向摘要，不构成法律意见；商用前请以官方许可原文和模型卡为准。** Studio 工具站的在线工作台与本地 Runner 现为 **Beta 测试版**，只提供浏览器工具与本地连接，不托管模型或生成服务；工具输出不保证不侵权、可版权或适合你的用途，完整条款见 Studio 页脚的「使用条款」「免责声明」「版权说明」。

```image
{"src":"assets/images/studio-license-matrix.svg","alt":"四个本地音乐模型的许可对照表：ACE-Step 1.5 XL Turbo 为 MIT；MiniMax Music 3、ACE Music V1 Flash INT8 与 Stable Audio 3 Medium Base 分别列出营收门槛、署名词和关键义务，以及 open 或 pending_review 状态。","alt_en":"Licence matrix for the four local music models: ACE-Step 1.5 XL Turbo is MIT; MiniMax Music 3, ACE Music V1 Flash INT8 and Stable Audio 3 Medium Base list revenue thresholds, required credits, key duties and open or pending_review status.","caption":"自绘示意图：四个模型的许可、营收门槛、署名与默认发布状态对照（2026-12-31 修订，4-01 ACE-Step 挂起）。","caption_en":"Original diagram: licences, revenue thresholds, credits and default release status for the four models (revised 2026-12-31; 4-01 ACE-Step held).","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 四张许可卡

### ACE-Step 1.5 XL Turbo（人声 + 器乐）

- **许可**：MIT License（模型卡标注 `license: mit`，Commercial-Ready）。
- **免费商用门槛**：无营收门槛、无条件允许商用，无服务化限制。
- **义务**：分发权重或衍生品时保留 MIT 版权与许可声明；建议标注 AI 生成；不保证独占版权。
- **工坊状态**：权重许可为 MIT；batch-01 共 10 首，其中 9 首 `open`，**4-01 的 1 首为 `pending_review`**（内容是 2026-12-31 全曲 ASR 发现 0–2 秒出现非预期真人署名“词曲 李宗盛”且漏唱第 1–2 行，已撤下公开试听/导出并写入 `release_hold`）。这是内容/发布门禁问题，不是 MIT 许可问题；它提醒我们：权重许可干净不等于模型输出自动安全。

### MiniMax Music 3（人声 + 器乐）

- **许可**：MiniMax-Music3 Community License。
- **免费商用门槛**：你及关联方年度总收入不超过 **2000 万美元**可免费商用；超过须事先取得 MiniMax 书面授权（联系 `api@minimax.io`）。
- **义务**：商用产品/服务界面须**显著展示 “MiniMax-Music3”**；向第三方提供可生成输出的产品或托管服务，须部署并维护防止违规使用的技术与管理保障措施；保留版权与许可声明，遵守 Exhibit A 可接受使用政策，不得侵犯第三方知识产权。
- **工坊状态**：`open`；使用其曲目时保留署名 “MiniMax-Music3”，派生内容如涉及对外服务需自行核对 §4 保障措施。

### ACE Music V1 Flash INT8（人声 + 器乐）

- **许可**：ACE Music v1 Flash Community License Agreement（TimeDomain, Inc.）。
- **免费商用门槛**：年收入首次超过 **50 万美元**，须在 30 天内书面通知 `support@acemusic.ai`，可继续运行 90 天，之后需另行取得书面授权。
- **服务化限制（重点）**：以“按提示词/歌词生成音乐或音频”为主要目的对外提供服务（API / SDK / 推理托管 / 音乐生成网站或应用），**无论收入多少均需另行书面授权**；例外包括主要目的非音乐生成的产品（游戏、视频编辑器、助手）、纯人工按单交付且无自助访问的制作服务、免费非营利研究演示。
- **义务**：任何对他人可用的产品/服务须展示 **“ACE Music”** 并链接 `https://acemusic.ai`（GUI、README、帮助信息或版本输出）；分发权重时附上 NOTICE 文本；不得用输出训练或蒸馏其他 AI 模型，不得模仿真实歌手声音；建议标注 AI 生成；不保证独占版权；单个音频输出无需加署名链接。
- **工坊状态**：`pending_review`。其输出通过 QA 与歌词门禁，可试听，但**默认不提供公开下载**——原因不是质量失败，而是许可含服务化、通知期限与 NOTICE 义务，需在对外发布前完成人工许可复核并确认下载包的使用边界。详见 [AI 生成内容与许可](../../licensing-ai-output/) 与 [许可地图](../../lab-l13-licence-map/)。

### Stable Audio 3 Medium Base（仅器乐）

- **许可**：Stability AI Community License Agreement。
- **免费商用门槛**：研究/非商用免费；个人及关联方合计年收入**低于 100 万美元**可免费商用；超过 100 万美元许可终止，须向 Stability AI 申请企业授权。
- **义务**：商用须在 `https://stability.ai/community-license` 注册；分发材料、衍生品或产品服务时附许可副本与 NOTICE，并在网站/界面/博客/文档显著展示 **“Powered by Stability AI”**；不得用模型或其输出创建或改进基础生成式 AI 模型；遵守可接受使用政策；建议标注 AI 生成；不保证独占版权。
- **工坊状态**：`open`（仅器乐主题，不用于人声曲目）。

## 画面、字幕与工具许可（2026-12-31 补齐）

| 模型 / 工具 | 用途 | 许可 | 免费商用口径与义务 | 证据 |
|---|---|---|---|---|
| **Z-Image Turbo**（NVFP4） | MV 关键帧（每镜 1 张） | Apache-2.0（OSI 开源） | 允许免费商用、修改、再分发；保留版权/许可/NOTICE；不得用商标暗示背书；建议成片标注 AI 生成 | `models/visual-tools-registry.json`、`models/licenses/z-image-turbo_*`、3 个权重 SHA-256 |
| **LTX-2.5 22B distilled NVFP4** | MV 图生视频镜头（i2v） | LTX-2.x Community License（非 OSI 开源） | 年营收 < 1000 万美元的实体可免费商用/生产；≥ 1000 万美元需付费商业许可；遵守 Attachment A；履行 AI 透明度/标注义务，不得移除或绕过水印/元数据/安全措施；输出由使用者负责 | `models/licenses/ltx-2.5_LICENSE-2_x.txt`、HF 元数据快照、5 个权重 SHA-256 |
| **faster-whisper-small** | 人声 ASR 歌词门禁与字幕对时 | MIT | 允许免费商用；保留版权与许可声明 | `models/licenses/faster-whisper-small_hf_metadata.json` |
| **FFmpeg 9.0.2 (essentials build)** | 成片合成、转码、响度测量 | GPL-3.0（本地工具构建） | 仅作为本地工具调用，不随站点或下载包分发二进制；工具许可不改变成片归属 | `models/licenses/ffmpeg-9.0.2-version.txt` |
| **Noto Serif SC / Noto Sans SC** | MV 字幕字体 | SIL OFL 1.1 | 可免费商用；分发字体文件时保留 OFL 原文；下载包仅含渲染进画面的字幕，不分发字体文件 | `core/fonts/OFL-NotoSansSC.txt`、`core/fonts/OFL-NotoSerifSC.txt` |
| **mp4-muxer 5.2.2** | 在线工作台浏览器端导出 MP4 | MIT | 仅工作台使用，不随成片包分发 | `models/visual-tools-registry.json` |

**口径修正**：对外不再说“我们所有模型全部开源、零风险”。准确表述是：`MIT` 仅 ACE-Step 1.5 XL Turbo；`Apache-2.0` 仅 Z-Image Turbo；MiniMax Music 3、ACE Music V1 Flash、Stable Audio 3 Medium Base、LTX-2.5 均为“开放权重 + 社区许可/附条件免费商用”。每支 MV 的 `mv/license-card.md` 已按上述许可重写并列出证据路径；每批记录包的 manifest 均记录逐文件 SHA-256。

## 用曲目时最常被忽略的四件事

1. **署名不是“可选项”而是许可条件**：商用 MiniMax 时写 “MiniMax-Music3”；ACE Music 写 “ACE Music” 并链接 acemusic.ai；Stable Audio 写 “Powered by Stability AI” 且商用需注册；ACE-Step 在分发权重/衍生品时保留 MIT 声明。
2. **营收门槛按“你及关联方年度总收入”算**：MiniMax 2000 万美元、ACE Music 50 万美元（触发通知与限期授权）、Stable Audio 100 万美元。达到门槛不会自动续期，需按各自流程取得授权或停止对应使用。
3. **做工具或服务与做单曲不同**：把模型做成在线生成网站、API 或可让人自助出歌的工具，ACE Music 明确要求另行书面授权；MiniMax 要求防违规保障措施；Stable Audio 有注册与营收门槛。个人用成品曲与运营一个生成平台是两种合规场景——这也是 Studio 在线工作台坚持“模型由用户自行接入、在用户本地运行”，只提供连接测试与本地 Runner 的原因之一。
4. **AI 声明与版权预期**：各模型均建议或要求遵守输出使用规则，但**不保证输出具备独占性或可版权性**；不同法域对纯 AI 生成内容的保护不同。公开发布时建议标注“AI 生成”，并避免模仿真实歌手、名人声音或未授权风格标识。延伸阅读：[署名与披露](../../attribution-and-disclosure/)。

## 为什么有 `pending_review`，它会怎样变化

`release_status` 有两档：

- **`open`**：许可摘要为免费商用（附条件），工坊已完成内部核对，曲目可进入公开试听与素材下载包，并随曲目附许可卡与署名说明。
- **`pending_review`**：曲目本身可能通过全部技术门禁，但许可、内容或使用边界仍需人工复核。batch-01 共 11 条：10 条 ACE Music V1 Flash INT8（许可/服务化复核挂起）+ 1 条 4-01 ACE-Step 1.5 XL Turbo（非预期真人署名 + 漏唱 2 行的内容/法律挂起，`release_hold`）。它们**不出现在公开下载包与工作台导出中**；除 4-01 ACE-Step 已同时撤下公开试听外，其余许可挂起曲目仅保留在试听/对比与教学中，不用于公开 MV；若某主题自动首选是 `pending_review` 且没有合格的 `open` 替代曲，公开首选留空。

状态不是永久标签：完成许可复核、确认署名与下载包边界后可改为 `open`，并同步重建 catalog、下载包与站点投影；若条款变化或无法满足条件，则保持挂起或移出公开库。状态变更记录在仓库与批次验收报告中，不静默切换。

## 与站内其他许可内容的衔接

- [AI 生成内容与许可](../../licensing-ai-output/)：讲 AI 生成内容的权利归属、平台条款与商用判断框架。
- [许可地图](../../lab-l13-licence-map/)：横向对照工具、模型、字体与素材的许可类型。
- [署名与披露](../../attribution-and-disclosure/)：给出可复制的署名模板与 AI 披露写法。
- [本地 AI 音乐模型横评（2026-12）](../../local-music-model-bench-2026-12/)：模型选型与实测表现；本页与[工坊首页](../)解释这些模型在素材库里的使用条件。

## 相关条目

进一步对照：[[glossary:sync-license]]、[[glossary:mastering]]。
:::

::: en

The AI Music Studio uses only local models, but “running locally” does not mean “use however you like”. All four audio models can be used commercially free of charge **under conditions**; only ACE-Step 1.5 XL Turbo is unconditional MIT, while the other three carry credit, revenue-threshold or service clauses; the visual/tool chain is not all open source either (Z-Image Turbo is Apache-2.0, LTX-2.5 is a community licence with a US$10 million revenue threshold, FFmpeg is a local GPLv3 tool). This page turns each condition into an actionable checklist for the studio's own release decisions and for checking before you use downloaded assets. **This is an engineering summary, not legal advice; read the official licence text and model card before commercial use.** The online workbench and local Runner on the Studio tools site are currently in **Beta**; they provide browser tooling and local connections only and host no models or generation service. Outputs are not warranted to be non-infringing, copyrightable or fit for your purpose; see the Studio footer links to Terms, Disclaimer and Copyright for the full terms.

```image
{"src":"assets/images/studio-license-matrix.svg","alt":"四个本地音乐模型的许可对照表：ACE-Step 1.5 XL Turbo 为 MIT；MiniMax Music 3、ACE Music V1 Flash INT8 与 Stable Audio 3 Medium Base 分别列出营收门槛、署名词和关键义务，以及 open 或 pending_review 状态。","alt_en":"Licence matrix for the four local music models: ACE-Step 1.5 XL Turbo is MIT; MiniMax Music 3, ACE Music V1 Flash INT8 and Stable Audio 3 Medium Base list revenue thresholds, required credits, key duties and open or pending_review status.","caption":"自绘示意图：四个模型的许可、营收门槛、署名与默认发布状态对照（2026-12-31 修订，4-01 ACE-Step 挂起）。","caption_en":"Original diagram: licences, revenue thresholds, credits and default release status for the four models (revised 2026-12-31; 4-01 ACE-Step held).","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Four licence cards

### ACE-Step 1.5 XL Turbo (vocal + instrumental)

- **Licence**: MIT License (model card states `license: mit`, Commercial-Ready).
- **Free commercial threshold**: no revenue threshold, unconditional commercial use, no service restriction.
- **Duties**: keep MIT copyright and licence notices when redistributing weights or derivatives; AI-generation disclosure recommended; exclusivity not guaranteed.
- **Studio status**: MIT for the weights; out of 10 batch-01 tracks, **9 are `open` and 1 (4-01) is `pending_review`** — a 2026-12-31 full-track ASR check found an unexpected real-person credit “詞曲 李宗盛” at 0–2 s plus two missed lyric lines, so it was withdrawn from public preview/export and recorded under `release_hold`. This is a content/release-gate hold, not an MIT licence issue; clean weights do not make every output automatically safe.

### MiniMax Music 3 (vocal + instrumental)

- **Licence**: MiniMax-Music3 Community License.
- **Free commercial threshold**: free commercial use while you and affiliates stay at or below **US$20 million** in annual gross revenue; above that requires prior written permission from MiniMax (`api@minimax.io`).
- **Duties**: prominently display **“MiniMax-Music3”** in commercial product/service interfaces; products or hosted services that let third parties generate output must deploy and maintain technical and management safeguards against misuse; retain copyright and licence notices, follow Exhibit A acceptable-use policy and do not infringe third-party IP.
- **Studio status**: `open`; keep the “MiniMax-Music3” credit and check §4 safeguards yourself if you turn derived output into an external service.

### ACE Music V1 Flash INT8 (vocal + instrumental)

- **Licence**: ACE Music v1 Flash Community License Agreement (TimeDomain, Inc.).
- **Free commercial threshold**: when annual revenue first exceeds **US$500,000**, give written notice to `support@acemusic.ai` within 30 days; you may continue for 90 days, after which a separate written licence is required.
- **Service restriction (key)**: providing an external service whose main purpose is generating music or audio from prompts/lyrics (API, SDK, inference hosting, music-generation site or app) **requires separate written permission regardless of revenue**. Exceptions include products whose main purpose is not music generation (games, video editors, assistants), purely manual made-to-order delivery without self-service, and free non-profit research demos.
- **Duties**: any product or service available to others must display **“ACE Music”** with a link to `https://acemusic.ai` (GUI, README, help or version output); include the NOTICE text when distributing weights; do not train or distil other AI models on outputs; do not imitate real singers; AI disclosure recommended; exclusivity not guaranteed; a single audio output does not need the credit link.
- **Studio status**: `pending_review`. Its outputs pass QA and the lyric gate and are listenable, but **are not offered for public download by default** — not because of quality failure, but because the licence includes service, notice-period and NOTICE duties that need a manual licence review and a confirmed download boundary before release. See [AI-generated content and licences](../../licensing-ai-output/) and the [licence map](../../lab-l13-licence-map/).

### Stable Audio 3 Medium Base (instrumental only)

- **Licence**: Stability AI Community License Agreement.
- **Free commercial threshold**: free for research/non-commercial use; free commercial use while you and affiliates together earn **under US$1 million** annually; above that the licence terminates and an enterprise licence is required.
- **Duties**: commercial use requires registration at `https://stability.ai/community-license`; attach the licence copy and NOTICE and prominently display **“Powered by Stability AI”** on sites/interfaces/blogs/docs when distributing materials, derivatives or products/services; do not use the model or its outputs to create or improve foundation generative AI models; follow the acceptable-use policy; AI disclosure recommended; exclusivity not guaranteed.
- **Studio status**: `open` (instrumental themes only, never vocal tracks).

## Visual, subtitle and tool licences (added 2026-12-31)

| Model / tool | Use | Licence | Free-commercial terms and duties | Evidence |
|---|---|---|---|---|
| **Z-Image Turbo** (NVFP4) | MV keyframes (one per shot) | Apache-2.0 (OSI open source) | Free commercial use, modification and redistribution; keep copyright/licence/NOTICE; no trademark endorsement; AI label recommended | `models/visual-tools-registry.json`, `models/licenses/z-image-turbo_*`, 3 weight SHA-256 values |
| **LTX-2.5 22B distilled NVFP4** | MV image-to-video shots | LTX-2.x Community License (not OSI) | Entities under US$10M annual revenue may use it commercially/production-free; at or above US$10M a paid commercial licence is required; follow Attachment A; meet AI transparency/labelling duties and do not remove or bypass watermarks/metadata/safety measures; outputs are the user's responsibility | `models/licenses/ltx-2.5_LICENSE-2_x.txt`, HF metadata snapshots, 5 weight SHA-256 values |
| **faster-whisper-small** | Vocal ASR lyric gate and subtitle timing | MIT | Free commercial use; keep copyright and licence notice | `models/licenses/faster-whisper-small_hf_metadata.json` |
| **FFmpeg 9.0.2 (essentials build)** | Final assembly, transcoding, loudness measurement | GPL-3.0 (local tool build) | Used as a local tool only; no binary is distributed with the site or bundles; its licence does not change output ownership | `models/licenses/ffmpeg-9.0.2-version.txt` |
| **Noto Serif SC / Noto Sans SC** | MV subtitle fonts | SIL OFL 1.1 | Free commercial use; keep the OFL text when distributing font files; bundles contain only rendered captions, not font files | `core/fonts/OFL-NotoSansSC.txt`, `core/fonts/OFL-NotoSerifSC.txt` |
| **mp4-muxer 5.2.2** | Browser-side MP4 export in the workbench | MIT | Workbench only; not distributed inside output bundles | `models/visual-tools-registry.json` |

**Wording correction**: we no longer say “all our models are open source and zero-risk”. Precisely: `MIT` applies only to ACE-Step 1.5 XL Turbo; `Apache-2.0` only to Z-Image Turbo; MiniMax Music 3, ACE Music V1 Flash, Stable Audio 3 Medium Base and LTX-2.5 are “open weights under community licences / conditional free commercial use”. Every MV's `mv/license-card.md` now names these licences and evidence paths, and each records bundle manifest lists a SHA-256 per file.

## Four things most often missed when using tracks

1. **Credit is a licence condition, not a courtesy**: commercial MiniMax use needs “MiniMax-Music3”; ACE Music needs “ACE Music” linked to acemusic.ai; Stable Audio needs “Powered by Stability AI” and commercial registration; ACE-Step keeps the MIT notice when redistributing weights or derivatives.
2. **Revenue thresholds count you and affiliates together**: US$20M for MiniMax, US$500k for ACE Music (triggering notice and time-limited permission), US$1M for Stable Audio. Crossing a threshold does not auto-renew; obtain permission through each process or stop that use.
3. **Building a tool or service differs from using a finished song**: making an online generation site, API or self-service song tool requires separate written permission for ACE Music; MiniMax requires safeguards; Stable Audio has registration and revenue thresholds. Using a finished track and running a generation platform are two compliance scenarios — one reason the Studio workbench keeps “users bring their own model, running locally”, offering only connection tests and the local Runner.
4. **AI disclosure and copyright expectations**: each model expects its output-use rules to be followed, but **exclusivity or copyrightability of outputs is not guaranteed**; jurisdictions differ on purely AI-generated content. Mark “AI-generated” on public releases and avoid imitating real singers, celebrity voices or unauthorised style marks. Further reading: [Attribution and disclosure](../../attribution-and-disclosure/).

## Why `pending_review` exists and how it changes

`release_status` has two levels:

- **`open`**: the licence summary allows free commercial use under conditions, the studio has completed its internal check, and the track can enter public listening and the asset download bundle with its licence card and credit note.
- **`pending_review`**: the track may pass all technical gates, but licence, content or use boundaries still need manual review. In batch-01 there are 11: 10 ACE Music V1 Flash INT8 tracks (licence/service review hold) plus 1 4-01 ACE-Step 1.5 XL Turbo track (content/legal hold under `release_hold`: unexpected real-person credit plus two missed lyric lines). They are excluded from the public download bundle and workbench export; the 4-01 ACE-Step track is also withdrawn from public preview, while the licence-held ACE Music tracks remain listenable for comparison and teaching only and are never used in a public MV. If a theme's automated pick is `pending_review` with no qualifying `open` alternative, the public pick stays empty.

The status is not permanent: after a licence review confirms credits and download-bundle boundaries it can become `open`, with catalog, bundles and site projection rebuilt together; if terms change or cannot be met, it stays held or leaves the public library. Status changes are recorded in the repository and batch acceptance report, never switched silently.

## Links to other licence content on the site

- [AI-generated content and licences](../../licensing-ai-output/): ownership, platform terms and a commercial-use framework for AI outputs.
- [Licence map](../../lab-l13-licence-map/): cross-tool, model, font and asset licence types side by side.
- [Attribution and disclosure](../../attribution-and-disclosure/): copyable credit templates and AI disclosure wording.
- [Local AI Music Model Benchmark (Dec 2026)](../../local-music-model-bench-2026-12/): model selection and measured performance; this page and the [studio home](../) explain how those models may be used in the asset library.

## Related entries

See also: [[glossary:sync-license]], [[glossary:mastering]].
:::
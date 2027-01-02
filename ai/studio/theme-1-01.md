---
id: "studio/theme-1-01"
site: "ai"
cat: "M"
title: "主题 1-01：甜系流行情歌·夏夜告白"
title_en: "Theme 1-01: Sweet Mandarin Pop — Summer Night Confession"
summary: "三个本地人声模型同题对比：听感代理分、歌词门禁、MV 与复现记录"
summary_en: "Three local vocal models on one sweet Mandarin pop brief: proxy scores, lyric gate, demo MV and reproduction notes."
level: core
tags: ["AI音乐工坊", "主题拆解", "华语流行", "同题对比", "人声"]
tags_en: ["ai music studio", "theme breakdown", "mandarin pop", "model comparison", "vocal"]
alias: ["1-01", "夏夜告白", "甜系流行情歌", "studio theme 1-01"]
order: 920
links: ["[[glossary:loudness-normalization]]", "[[glossary:true-peak]]", "[[glossary:mastering]]", "[[glossary:sync-license]]"]
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/themes/01-mandarin-pop/1-01/theme.json
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/themes/01-mandarin-pop/1-01/review/compare.json
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/themes/01-mandarin-pop/1-01/review/lyric-check.json
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/themes/01-mandarin-pop/1-01/mv/qa.json
updated: 2027-01-02
example_mode: "references"
example_basis: "全部数字、音频片段、视频预告与封面来自 music-studio/themes/01-mandarin-pop/1-01 及 previews/1-01；主数据来自 review/compare.json、review/best-pick.json、review/lyric-check.json、mv/qa.json 与 batch-01 summary（2026-12-30）。"
reviewed_on: 2026-12-30
next_review: 2027-06-28
freshness: current
source_level: B
content_type: article
---

::: zh
这是 AI 音乐工坊 batch-01 的第一个主题，也是“同题多模型对比”的标准样板：**一个甜系华语流行女声题面，三个本地人声模型用同一份歌词、同一组 BPM / 调性 / 时长 / seed 各生成一首**。结果不是“谁总分最高谁上”，而是先过 12 项客观 QA 与 100% 歌词门禁，再谈五维代理排名；最戏剧性的一幕是五维总分最高的 ACE-Step 1.5 XL Turbo 因漏唱两行被门禁拦下，最终由 MiniMax Music 3 成为自动首选与公开首选。

```image
{"src":"assets/video/studio/1-01/cover.jpg","alt":"主题 1-01《甜系流行情歌·夏夜告白》示范 MV 封面：夏日傍晚的城市街角、便利店暖光与粉蓝暮色。","alt_en":"Cover of the theme 1-01 demo MV for “Sweet Mandarin Pop — Summer Night Confession”: a summer dusk street corner, warm convenience-store light and a pink-blue sky.","caption":"主题 1-01 示范 MV 封面（由该主题分镜关键帧构成）。","caption_en":"Demo MV cover for theme 1-01, built from the theme's storyboard keyframes.","credit":"midicn · CC BY 4.0（AI 生成画面；配乐：MiniMax Music 3，按 MiniMax-Music3 Community License 使用）","credit_en":"midicn · CC BY 4.0 (AI-generated visual; music: MiniMax Music 3 under the MiniMax-Music3 Community License)","width":1280,"height":720,"loading":"lazy"}
```

## 1. 主题卡

| 字段 | 内容 |
|---|---|
| 主题 ID / 标题 | `1-01` · 甜系流行情歌·夏夜告白 |
| 类别 | 01 华语流行人声（`01-mandarin-pop`） |
| 形态与声部 | 完整人声歌曲，女声，普通话，一次性（非循环） |
| 规格 | 96 BPM · G major · 4/4 · 请求 150 秒 |
| seed | `2026122901` |
| 曲式 | Intro → Verse 1 → Pre-Chorus → Chorus → Verse 2 → Chorus → Bridge → Chorus → Outro |
| 七维标签 | 用途：成歌发歌 / 短视频；风格：流行 / 抒情；地域：华语 / 普通话；形态：完整人声歌曲；情绪：甜蜜 / 浪漫 / 治愈；画面：剧情叙事 / 城市街拍；规格：150 s / 2–3 min / 96 bpm / zh / 女声 |
| 歌词 | 原创 25 行，共 397 字；开篇四句：“晚风把蝉声 吹得很轻 / 你走在左边 影子靠得很近 / 便利店门口 汽水冒着冰 / 我数着路灯 不敢看你的眼睛” |
| 画面方向 | 夏夜城市告白：女孩下班穿过便利店与梧桐街灯，河堤与男孩相遇，烟花星光下告白；粉蓝暮色 + 暖橘霓虹 + 汽水色高光，清透青春胶片感 |
| 参与模型 | ACE-Step 1.5 XL Turbo、MiniMax Music 3、ACE Music V1 Flash INT8（人声主题 3 个；Stable Audio 3 Medium Base 仅器乐，不参与本主题） |

完整题面见仓库 `themes/01-mandarin-pop/1-01/theme.json` 与 `prompts/master.md`；该主题的 brief 明确要求“无说唱、无重失真、无摇滚吉他、无 EDM drop、无悲伤暗色调”。

## 2. 模型对比表

同题、同歌词、同 96 BPM / G major / 4/4 / 150 秒 / seed 2026122901。五维各 10 分，总 50；QA 为 12 项硬门禁；歌词为本地 ASR 逐行完整度（要求 100%）。

| 模型 | 贴合 | 编曲 | 人声/旋律 | 动态情绪 | 瑕疵控制 | 总分 | 客观 QA | 歌词门禁 | 生成耗时 | 母带 LUFS / 真峰值 | 发布状态 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ACE-Step 1.5 XL Turbo | 8.3 | 9.2 | 8.9 | 9.7 | 9.5 | **45.6** | PASS | **23/25 FAIL**（缺第 2、3 行，0.92） | 27.08 s | -16.0 / -4.4 dBTP | `open` |
| MiniMax Music 3 | 8.3 | 8.6 | 8.9 | 9.7 | 9.5 | **45.0** | PASS | **25/25 PASS**（1.00，token 0.98） | 177.68 s | -16.0 / -1.1 dBTP | `open` |
| ACE Music V1 Flash INT8 | 8.3 | 9.2 | 8.9 | 9.1 | 9.5 | **45.0** | PASS | **25/25 PASS**（1.00，token 0.966） | 42.18 s | -16.0 / -2.7 dBTP | `pending_review` |

三条曲目实际时长分别为 150.00 s、149.99 s、149.88 s，均落在请求 150 秒的合理范围；原生采样率分别为 48 kHz、44.1 kHz、48 kHz，母带统一到 48 kHz 立体声。耗时是单曲模型推理墙钟时间，不含母带、QA、ASR 与评审。

## 3. 听：三条 25 秒预览

以下均为对应曲目的 25 秒试听片段（96 kbps / 44.1 kHz 立体声 MP3，从曲目约 37.5 秒处截取，便于直接对比人声与编曲），完整母带与下载包的状态见第 6 节。三条预览使用同一母带后处理口径，方便横向听辨音色、咬字、编曲密度与混音取向；**代理分只是排序参考，建议戴耳机自行 A/B**。

**ACE-Step 1.5 XL Turbo（25 秒预览）**

```audio
{"src":"assets/audio/studio/1-01/ace-step-1-5-xl-turbo-preview.mp3","title":"1-01 预览 · ACE-Step 1.5 XL Turbo","title_en":"1-01 preview · ACE-Step 1.5 XL Turbo","credit":"midicn · 配乐模型 ACE-Step 1.5 XL Turbo（MIT License）","credit_en":"midicn · model ACE-Step 1.5 XL Turbo (MIT License)","caption":"五维 45.6 最高，但本地 ASR 检出第 2、3 行未唱，未通过歌词门禁；仅作试听对比，不参与公开首选与 MV。","caption_en":"Highest proxy total (45.6), but local ASR found lines 2 and 3 unsung; it fails the lyric gate and is not eligible as a public pick or MV soundtrack."}
```

**MiniMax Music 3（25 秒预览；本主题自动首选 & 公开首选）**

```audio
{"src":"assets/audio/studio/1-01/minimax-music-3-preview.mp3","title":"1-01 预览 · MiniMax Music 3","title_en":"1-01 preview · MiniMax Music 3","credit":"midicn · 配乐模型 MiniMax Music 3（MiniMax-Music3 Community License）","credit_en":"midicn · model MiniMax Music 3 (MiniMax-Music3 Community License)","caption":"五维 45.0，25/25 行歌词全部唱到，QA PASS 且许可状态 open；自动首选与公开首选一致。","caption_en":"Proxy total 45.0, all 25/25 lyric lines sung, QA PASS and open status; both the automated pick and the public pick."}
```

**ACE Music V1 Flash INT8（25 秒预览）**

```audio
{"src":"assets/audio/studio/1-01/ace-music-v1-flash-preview.mp3","title":"1-01 预览 · ACE Music V1 Flash INT8","title_en":"1-01 preview · ACE Music V1 Flash INT8","credit":"midicn · 配乐模型 ACE Music V1 Flash INT8（ACE Music v1 Flash Community License）","credit_en":"midicn · model ACE Music V1 Flash INT8 (ACE Music v1 Flash Community License)","caption":"五维 45.0、25/25 行歌词通过且 QA PASS，但输出默认 pending_review：可试听，不进公开下载包。","caption_en":"Proxy total 45.0, 25/25 lyric lines and QA PASS, but outputs default to pending_review: listen-only, excluded from the public download bundle."}
```

## 4. 自动首选与公开首选

- **自动首选 `best_pick`：MiniMax Music 3（45.0）**。排序先看硬门禁：ACE-Step 1.5 XL Turbo 总分 45.6，但歌词门禁 FAIL（23/25，缺第 2、3 行），按规则不参与首选；余下 MiniMax Music 3 与 ACE Music V1 Flash INT8 同为 45.0、均通过 QA 与歌词门禁，再按规则比较立体声宽度（0.451 vs 0.244），MiniMax 靠前。
- **公开首选 `public_best_pick`：MiniMax Music 3（45.0）**。它同时满足 `release_status=open`，因此自动首选与公开首选一致。若自动首选落在 `pending_review`，公开首选会顺延到下一个 `open` 且过门禁的曲目；若无人满足则留空。
- **怎么读这组结果**：ACE Music V1 Flash INT8 的速度最快（42.18 s）、编曲代理分与 ACE-Step 并列 9.2，但动态推进 9.1 略低且默认挂起；MiniMax 最慢（177.68 s）、编曲代理分 8.6 最低，却胜在歌词完整（token 覆盖率 0.98）与立体声宽度；ACE-Step 最快最省且总分最高，却在“把歌词唱全”这一关失分。**这正是工坊坚持先门禁后排名、且不把代理分当听感冠军的原因。**

## 5. 示范 MV（15 秒预告）

示范 MV 只使用公开首选 MiniMax Music 3 的母带音轨。成片规格：48.0 秒、12 镜 × 4 秒、1280×704、24 fps、H.264 + AAC 48 kHz 立体声；MV 音轨响度 -16.9 LUFS、真峰值 -1.8 dBTP，`mv/qa.json` 13 项检查全部 PASS。人声字幕由 `sync-lyrics` 对实际音轨做本地 ASR 逐句对时，共 8 句（13.96–44.95 秒），只显示 48 秒片段内真正唱到的行，片尾卡显示实际使用的配乐模型。

```video
{"src":"assets/video/studio/1-01/mv_teaser_15s.mp4","poster":"assets/video/studio/1-01/cover.jpg","title":"主题 1-01 示范 MV · 15 秒预告","title_en":"Theme 1-01 demo MV · 15-second teaser","credit":"midicn · CC BY 4.0；配乐 MiniMax Music 3（MiniMax-Music3 Community License）；画面由本地 Z-Image Turbo 与 LTX-2.5 生成","credit_en":"midicn · CC BY 4.0; music MiniMax Music 3 (MiniMax-Music3 Community License); visuals generated locally with Z-Image Turbo and LTX-2.5","width":1280,"height":704,"caption":"15 秒预告截取自 48 秒成片。画面沿用该主题既有分镜与关键帧，个别镜头与具体歌词句并非逐字对应；字幕已按实际演唱逐句对齐。完整 48 秒成片已过 QA，可在 studio.midicn.com 主题页与素材库试听/下载。","caption_en":"A 15-second teaser cut from the 48-second film. Visuals reuse the theme's existing storyboard and keyframes, so a few shots do not literally depict their lyric line; subtitles are timed to the actual vocal. The full 48-second film passes QA and can be streamed/downloaded on the theme page and asset library at studio.midicn.com."}
```

## 6. 素材下载与当前可用性

- **现在可用**：本页 3 条 25 秒预览 MP3（可在线播放或另存）与 15 秒 MV 预告；[Studio 主题页](https://studio.midicn.com/theme.html?id=1-01) 和 [素材库](https://studio.midicn.com/library.html)已上线，可试听 25 秒预览并从公开合集包下载完整曲目与 MV；完整 48 秒 MV、320 kbps 完整 MP3、母带 WAV、`raw.flac` 已通过 QA 并打包。
- **公开下载包**：batch-01 的 open 曲目 MP3 包、open MV 包与 records 包已上传到 GitHub Release（[studio-batch-01](https://github.com/midicn/ai-music-studio/releases/tag/studio-batch-01)），3 个资产均通过 SHA-256 与 Range 下载校验；线上素材库和主题页显示“已上传/可下载”，“下载 MP3”“下载 MV”按钮已指向 Release。
- **本主题哪些能公开下载**：`open` 的 ACE-Step 1.5 XL Turbo（虽然未过歌词门禁，仍可作模型对比素材试听/下载，但不作为首选或 MV）与 MiniMax Music 3（首选）；ACE Music V1 Flash INT8 为 `pending_review`，**只试听、不下载**。合集包已上线，每条曲目都会附带模型许可卡与必填署名说明。
- **许可速记**：ACE-Step 1.5 XL Turbo 为 MIT；MiniMax Music 3 商用界面须展示 “MiniMax-Music3”，年营收超 2000 万美元需事先书面授权；ACE Music V1 Flash INT8 年营收超 50 万美元须 30 天内书面通知，音乐生成服务化须单独书面授权且当前不开放下载。详见[许可与使用边界](../license-and-use/)。

## 7. 复现

本主题所有输入、提示词、权重文件、seed 与版本均可追溯，复现依赖本机 ComfyUI、本地模型权重与 `C:\comfyui-models\faster-whisper\small`：

```
$py = 'C:\comfyui\venv\Scripts\python.exe'
$ms = '<repo>\music-studio'
# S2–S3：同题生成 + 母带（三模型，seed 2026122901，96 BPM，G major，150 s，女声）
& $py "$ms\core\run_theme.py" --theme 1-01 --models ace-step-1-5-xl-turbo,minimax-music-3,ace-music-v1-flash --force
# S4：12 项 QA + 本地 ASR 歌词门禁 + 五维代理评审
& $py "$ms\core\review_theme.py" --theme 1-01 --force
# S5：按首位合格配乐生成 48 秒示范 MV（人声自动按实际音轨对时字幕）
& "$ms\core\mv_runner.ps1" -Themes '1-01'
```

- **题面文件**：`music-studio/themes/01-mandarin-pop/1-01/theme.json`、`lyrics/lyrics.txt`、`prompts/master.md`、`prompts/<model-slug>.txt`。
- **过程记录**：各模型 `models/<slug>/recipe.json`、`workflow.json`、`qa.json`；歌词逐行对齐 `review/lyric-check.json`；对比与首选 `review/compare.json`、`review/best-pick.json`；分镜、字幕与成片 QA 在 `mv/`。
- **注意**：直接照搬 seed 也不保证逐字节一致（显卡、驱动、ComfyUI 与模型文件版本都会影响采样）；复现时应以同一模型权重与同一 `recipe.json` 参数为准，并重新跑 QA 与歌词门禁确认结果。

## 8. 许可卡

| 模型 | 本主题中的角色 | 许可与义务要点 | 发布状态 |
|---|---|---|---|
| ACE-Step 1.5 XL Turbo | 对比曲目（未过歌词门禁） | **MIT License**；分发权重/衍生品保留 MIT 声明；无条件商用 | `open` |
| MiniMax Music 3 | 对比曲目 + 自动首选 + 公开首选 + MV 配乐 | **MiniMax-Music3 Community License**；商用界面显著展示 “MiniMax-Music3”；年营收超 2000 万美元需事先书面授权；对外托管/服务需防违规保障措施 | `open` |
| ACE Music V1 Flash INT8 | 对比曲目（试听，不下载） | **ACE Music v1 Flash Community License**；年营收超 50 万美元须 30 天内书面通知并限期授权；音乐生成服务化须单独书面授权；展示 “ACE Music” 并链接 https://acemusic.ai，分发权重附 NOTICE | `pending_review` |

本主题的歌词为原创，未使用现成歌曲、歌手名或版权旋律；曲目与封面/画面建议标注“AI 生成”，各模型许可均不保证输出独占版权。站内延伸阅读：[AI 生成内容与许可](../../licensing-ai-output/)、[许可地图](../../lab-l13-licence-map/)、[署名与披露](../../attribution-and-disclosure/)、[工坊流程与门禁](../how-it-works/)。

## 相关条目

进一步对照：[[glossary:loudness-normalization]]、[[glossary:true-peak]]、[[glossary:mastering]]、[[glossary:sync-license]]。
:::

::: en
Theme 1-01 is the first theme in the AI Music Studio's batch-01 and the standard sample of same-brief comparison: **one sweet Mandarin pop female-vocal brief, three local vocal models, each given the same lyrics and the same BPM, key, duration and seed**. The result is not “highest total wins”: every track first passes 12 objective QA checks and a 100% lyric gate, and only then enters the five-dimension proxy ranking. The twist is that ACE-Step 1.5 XL Turbo has the highest proxy total yet is blocked by the lyric gate for omitting two lines, leaving MiniMax Music 3 as both automated and public pick.

```image
{"src":"assets/video/studio/1-01/cover.jpg","alt":"主题 1-01《甜系流行情歌·夏夜告白》示范 MV 封面：夏日傍晚的城市街角、便利店暖光与粉蓝暮色。","alt_en":"Cover of the theme 1-01 demo MV for “Sweet Mandarin Pop — Summer Night Confession”: a summer dusk street corner, warm convenience-store light and a pink-blue sky.","caption":"主题 1-01 示范 MV 封面（由该主题分镜关键帧构成）。","caption_en":"Demo MV cover for theme 1-01, built from the theme's storyboard keyframes.","credit":"midicn · CC BY 4.0（AI 生成画面；配乐：MiniMax Music 3，按 MiniMax-Music3 Community License 使用）","credit_en":"midicn · CC BY 4.0 (AI-generated visual; music: MiniMax Music 3 under the MiniMax-Music3 Community License)","width":1280,"height":720,"loading":"lazy"}
```

## 1. Theme card

| Field | Value |
|---|---|
| Theme ID / title | `1-01` · Sweet Mandarin Pop — Summer Night Confession (甜系流行情歌·夏夜告白) |
| Category | 01 Mandarin Pop Vocals (`01-mandarin-pop`) |
| Form and voice | Full vocal song, female lead, Mandarin, one-off (non-loop) |
| Specification | 96 BPM · G major · 4/4 · 150 s requested |
| Seed | `2026122901` |
| Structure | Intro → Verse 1 → Pre-Chorus → Chorus → Verse 2 → Chorus → Bridge → Chorus → Outro |
| Seven-dimension tags | Purpose: release / short video; style: pop / ballad; region: Mandarin; form: full vocal song; mood: sweet / romantic / healing; visuals: narrative / city street; spec: 150 s / 2–3 min / 96 bpm / zh / female vocal |
| Lyrics | 25 original lines, 397 characters; opening four lines: “晚风把蝉声 吹得很轻 / 你走在左边 影子靠得很近 / 便利店门口 汽水冒着冰 / 我数着路灯 不敢看你的眼睛” |
| Visual direction | A summer-night city confession: the girl walks past a convenience store and plane-tree street lamps, meets the boy on the riverside, and confesses under fireworks; pink-blue dusk with warm orange neon and soda highlights, bright youth-film look |
| Models | ACE-Step 1.5 XL Turbo, MiniMax Music 3, ACE Music V1 Flash INT8 (three vocal models; Stable Audio 3 Medium Base is instrumental-only and does not enter this theme) |

The full brief lives in `themes/01-mandarin-pop/1-01/theme.json` and `prompts/master.md`; it explicitly asks for no rap, no heavy distortion, no rock guitars, no EDM drops and no sad or dark tone.

## 2. Model comparison

Same theme, lyrics, 96 BPM, G major, 4/4, 150 seconds and seed 2026122901. Five dimensions are scored out of 10 (50 total); QA is the 12-check hard gate; lyrics are local ASR line completeness requiring 100%.

| Model | Fit | Arrangement | Vocal/melody | Dynamics | Flaw control | Total | Objective QA | Lyric gate | Generation | Master LUFS / true peak | Release |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ACE-Step 1.5 XL Turbo | 8.3 | 9.2 | 8.9 | 9.7 | 9.5 | **45.6** | PASS | **23/25 FAIL** (lines 2 and 3 missing, 0.92) | 27.08 s | -16.0 / -4.4 dBTP | `open` |
| MiniMax Music 3 | 8.3 | 8.6 | 8.9 | 9.7 | 9.5 | **45.0** | PASS | **25/25 PASS** (1.00, token 0.98) | 177.68 s | -16.0 / -1.1 dBTP | `open` |
| ACE Music V1 Flash INT8 | 8.3 | 9.2 | 8.9 | 9.1 | 9.5 | **45.0** | PASS | **25/25 PASS** (1.00, token 0.966) | 42.18 s | -16.0 / -2.7 dBTP | `pending_review` |

Actual durations are 150.00 s, 149.99 s and 149.88 s, all within a sensible range of the requested 150 seconds. Native sample rates are 48 kHz, 44.1 kHz and 48 kHz; all masters are unified to 48 kHz stereo. Generation times are single-track model wall time and exclude mastering, QA, ASR and review.

## 3. Listen: three 25-second previews

These are 25-second excerpts (96 kbps / 44.1 kHz stereo MP3, cut from about 37.5 s into each track for direct comparison of vocal and arrangement). Full masters and bundle status are in section 6. All previews share the same mastering pipeline, so you can A/B timbre, diction, arrangement density and mix direction. **Proxy scores are a ranking reference, not a listening verdict — listen with headphones.**

**ACE-Step 1.5 XL Turbo (25-second preview)**

```audio
{"src":"assets/audio/studio/1-01/ace-step-1-5-xl-turbo-preview.mp3","title":"1-01 预览 · ACE-Step 1.5 XL Turbo","title_en":"1-01 preview · ACE-Step 1.5 XL Turbo","credit":"midicn · 配乐模型 ACE-Step 1.5 XL Turbo（MIT License）","credit_en":"midicn · model ACE-Step 1.5 XL Turbo (MIT License)","caption":"五维 45.6 最高，但本地 ASR 检出第 2、3 行未唱，未通过歌词门禁；仅作试听对比，不参与公开首选与 MV。","caption_en":"Highest proxy total (45.6), but local ASR found lines 2 and 3 unsung; it fails the lyric gate and is not eligible as a public pick or MV soundtrack."}
```

**MiniMax Music 3 (25-second preview; automated and public pick)**

```audio
{"src":"assets/audio/studio/1-01/minimax-music-3-preview.mp3","title":"1-01 预览 · MiniMax Music 3","title_en":"1-01 preview · MiniMax Music 3","credit":"midicn · 配乐模型 MiniMax Music 3（MiniMax-Music3 Community License）","credit_en":"midicn · model MiniMax Music 3 (MiniMax-Music3 Community License)","caption":"五维 45.0，25/25 行歌词全部唱到，QA PASS 且许可状态 open；自动首选与公开首选一致。","caption_en":"Proxy total 45.0, all 25/25 lyric lines sung, QA PASS and open status; both the automated pick and the public pick."}
```

**ACE Music V1 Flash INT8 (25-second preview)**

```audio
{"src":"assets/audio/studio/1-01/ace-music-v1-flash-preview.mp3","title":"1-01 预览 · ACE Music V1 Flash INT8","title_en":"1-01 preview · ACE Music V1 Flash INT8","credit":"midicn · 配乐模型 ACE Music V1 Flash INT8（ACE Music v1 Flash Community License）","credit_en":"midicn · model ACE Music V1 Flash INT8 (ACE Music v1 Flash Community License)","caption":"五维 45.0、25/25 行歌词通过且 QA PASS，但输出默认 pending_review：可试听，不进公开下载包。","caption_en":"Proxy total 45.0, 25/25 lyric lines and QA PASS, but outputs default to pending_review: listen-only, excluded from the public download bundle."}
```

## 4. Automated pick and public pick

- **Automated pick `best_pick`: MiniMax Music 3 (45.0)**. Ranking applies hard gates first: ACE-Step 1.5 XL Turbo scored 45.6 but failed the lyric gate (23/25, lines 2 and 3 missing) and is ineligible. MiniMax Music 3 and ACE Music V1 Flash INT8 both scored 45.0 and passed QA and the lyric gate; the tie-break on stereo width (0.451 vs 0.244) puts MiniMax ahead.
- **Public pick `public_best_pick`: MiniMax Music 3 (45.0)**. It also has `release_status=open`, so both picks agree. If the automated pick were `pending_review`, the public pick would move to the next gate-passing `open` track; if none exists, it stays empty.
- **How to read this**: ACE Music V1 Flash INT8 is fastest (42.18 s) and ties ACE-Step on arrangement proxy score (9.2), but dynamics is lower (9.1) and its outputs are held by default. MiniMax is slowest (177.68 s) with the lowest arrangement score (8.6), yet wins on complete lyrics (token coverage 0.98) and stereo width. ACE-Step is fastest and has the top total, but fails at “singing every line”. This is exactly why gates come before ranking and proxy scores are not a listening champion.

## 5. Demo MV (15-second teaser)

The demo MV uses only the public pick's MiniMax Music 3 master. Final specs: 48.0 s, 12 shots × 4 s, 1280×704, 24 fps, H.264 + AAC 48 kHz stereo; MV audio is -16.9 LUFS with -1.8 dBTP true peak, and all 13 checks in `mv/qa.json` pass. Vocal subtitles are timed to the actual audio by `sync-lyrics` with local ASR: 8 lines from 13.96 s to 44.95 s, showing only lines actually sung within the 48-second cut. The end card names the actual music model.

```video
{"src":"assets/video/studio/1-01/mv_teaser_15s.mp4","poster":"assets/video/studio/1-01/cover.jpg","title":"主题 1-01 示范 MV · 15 秒预告","title_en":"Theme 1-01 demo MV · 15-second teaser","credit":"midicn · CC BY 4.0；配乐 MiniMax Music 3（MiniMax-Music3 Community License）；画面由本地 Z-Image Turbo 与 LTX-2.5 生成","credit_en":"midicn · CC BY 4.0; music MiniMax Music 3 (MiniMax-Music3 Community License); visuals generated locally with Z-Image Turbo and LTX-2.5","width":1280,"height":704,"caption":"15 秒预告截取自 48 秒成片。画面沿用该主题既有分镜与关键帧，个别镜头与具体歌词句并非逐字对应；字幕已按实际演唱逐句对齐。完整 48 秒成片已过 QA，可在 studio.midicn.com 主题页与素材库试听/下载。","caption_en":"A 15-second teaser cut from the 48-second film. Visuals reuse the theme's existing storyboard and keyframes, so a few shots do not literally depict their lyric line; subtitles are timed to the actual vocal. The full 48-second film passes QA and can be streamed/downloaded on the theme page and asset library at studio.midicn.com."}
```

## 6. Assets and current availability

- **Available now**: the three 25-second preview MP3s on this page (play or save) and the 15-second MV teaser; the [Studio theme page](https://studio.midicn.com/theme.html?id=1-01) and [asset library](https://studio.midicn.com/library.html) are live, with 25-second previews and public bundle downloads for the full tracks and MV. The full 48-second MV, full 320 kbps MP3s, master WAVs and `raw.flac` files pass QA and are packaged.
- **Public bundles**: batch-01's open-track MP3 bundle, open MV bundle and records bundle are uploaded to GitHub Release ([studio-batch-01](https://github.com/midicn/ai-music-studio/releases/tag/studio-batch-01)); all three assets passed SHA-256 and Range download checks. The live library and theme pages show uploaded/downloadable status and their “Download MP3” / “Download MV” buttons point to the Release.
- **What is downloadable for this theme**: `open` ACE-Step 1.5 XL Turbo (it failed the lyric gate, so it remains a comparison asset for listening/download but is never a pick or MV soundtrack) and MiniMax Music 3 (the pick). ACE Music V1 Flash INT8 is `pending_review`: **listen-only, no download**. The bundles are live, each track shipping with a model licence card and required credit note.
- **Licence quick notes**: ACE-Step 1.5 XL Turbo is MIT; MiniMax Music 3 commercial interfaces must display “MiniMax-Music3” and annual revenue over US$20M needs prior written permission; ACE Music V1 Flash INT8 triggers a 30-day written notice above US$500k annual revenue, needs separate written permission for music-generation services, and is not downloadable for now. See [Licences and use boundaries](../license-and-use/).

## 7. Reproduce

All inputs, prompts, weight files, seeds and versions are traceable. Reproduction needs local ComfyUI, local model weights and `C:\comfyui-models\faster-whisper\small`:

```
$py = 'C:\comfyui\venv\Scripts\python.exe'
$ms = '<repo>\music-studio'
# S2–S3: same-brief generation + mastering (three models, seed 2026122901, 96 BPM, G major, 150 s, female vocal)
& $py "$ms\core\run_theme.py" --theme 1-01 --models ace-step-1-5-xl-turbo,minimax-music-3,ace-music-v1-flash --force
# S4: 12 QA checks + local ASR lyric gate + five-dimension proxy review
& $py "$ms\core\review_theme.py" --theme 1-01 --force
# S5: 48-second demo MV from the first qualifying soundtrack (vocal subtitles auto-synced to the actual audio)
& "$ms\core\mv_runner.ps1" -Themes '1-01'
```

- **Inputs**: `music-studio/themes/01-mandarin-pop/1-01/theme.json`, `lyrics/lyrics.txt`, `prompts/master.md` and `prompts/<model-slug>.txt`.
- **Records**: `models/<slug>/recipe.json`, `workflow.json`, `qa.json`; per-line lyric alignment in `review/lyric-check.json`; comparison and picks in `review/compare.json` and `review/best-pick.json`; storyboard, subtitles and MV QA under `mv/`.
- **Note**: repeating the seed does not guarantee bit-identical output (GPU, driver, ComfyUI and weight versions all affect sampling). Reproduce with the same weights and `recipe.json` parameters, then rerun QA and the lyric gate to confirm.

## 8. Licence card

| Model | Role in this theme | Licence and key duties | Release |
|---|---|---|---|
| ACE-Step 1.5 XL Turbo | Comparison track (failed lyric gate) | **MIT License**; keep the MIT notice when redistributing weights/derivatives; unconditional commercial use | `open` |
| MiniMax Music 3 | Comparison + automated pick + public pick + MV soundtrack | **MiniMax-Music3 Community License**; prominently display “MiniMax-Music3” in commercial interfaces; annual revenue over US$20M needs prior written permission; hosted services need safeguards against misuse | `open` |
| ACE Music V1 Flash INT8 | Comparison track (listen-only) | **ACE Music v1 Flash Community License**; revenue over US$500k triggers a 30-day written notice and a time-limited licence; music-generation services need separate written permission; display “ACE Music” linked to https://acemusic.ai and include NOTICE when distributing weights | `pending_review` |

The lyrics are original and use no existing song, artist name or copyrighted melody. Mark tracks, cover art and visuals as “AI-generated” where appropriate; none of the model licences guarantees exclusivity of output. Further reading: [AI-generated content and licences](../../licensing-ai-output/), [Licence map](../../lab-l13-licence-map/), [Attribution and disclosure](../../attribution-and-disclosure/), [Studio pipeline and gates](../how-it-works/).

## Related entries

See also: [[glossary:loudness-normalization]], [[glossary:true-peak]], [[glossary:mastering]], [[glossary:sync-license]].
:::

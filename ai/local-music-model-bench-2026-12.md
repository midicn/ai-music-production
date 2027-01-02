---
id: "local-music-model-bench-2026-12"
site: "ai"
cat: "A"
title: "本地 AI 音乐模型横评（2026-12）"
title_en: "Local AI Music Model Benchmark (Dec 2026)"
summary: "三个可免费商用的本地音乐引擎，用 10 首同词新歌比咬字、速度与许可门槛。"
summary_en: "Three locally run music engines with free-use terms, compared on ten same-lyric songs and two earlier rounds for lyric accuracy, speed and licence thresholds."
level: core
tags: ["本地模型", "模型横评", "ACE-Step", "ACE Music", "MiniMax Music 3", "ASR"]
tags_en: ["local models", "model benchmark", "ACE-Step", "ACE Music", "MiniMax Music 3", "ASR"]
alias: ["本地音乐模型横评", "本地 AI 音乐模型对比", "音乐模型实测榜", "三引擎横评"]
order: 284
links: ["[[glossary:mastering]]", "[[glossary:loudness-normalization]]", "[[glossary:sync-license]]"]
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/records/selection/music_instrumental_compare_4models.md
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/records/selection/music_vocal_compare_3models.md
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/02-model-selection.md
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/songs/01-shanfeng-mv/docs/03-music-yue2.md
updated: 2027-01-02
example_mode: "references"
example_basis: "本页以本机实跑记录为证据：三引擎 30 首的生成耗时、成曲时长与 ASR 逐句比对来自试听库的汇总记录（audition_summary.json）；器乐、人声与长歌对比来自公开仓库的选型记录。所有数字都注明口径与测试条件，不用听感印象代替测量。"
reviewed_on: 2026-12-29
next_review: 2027-06-27
freshness: current
source_level: B
content_type: article
---

::: zh
**2026-12-28 实测**：在同一台 RTX 5090 Laptop（24 GB）上，用三个可免费商用的本地音乐引擎——ACE-Step 1.5 XL Turbo、ACE Music V1 Flash、MiniMax Music 3——为 10 首原创中文叙事民谣各生成 1 版（同词、同风格提示，共 30 首），再用 ASR 逐句比对歌词，量出唱得准不准、开口早不早、一首要多久，并把许可门槛放进同一张表。先说结论：**零门槛首选 ACE-Step 1.5 XL Turbo；要更稳的咬字选 ACE Music V1 Flash；要平均句对率最高、110 秒上下的完整成曲且营收在 2000 万美元以内，选 MiniMax Music 3。**

## 先说结论

| 你的约束 | 选它 | 本轮 10 首实测依据 |
|---|---|---|
| 不想算营收门槛，还要最快 | **ACE-Step 1.5 XL Turbo**（MIT） | 24.4 s / 首；ASR 覆盖 0.930；零门槛、可再分发 |
| 过去 12 个月营收 < 50 万美元，咬字要更稳 | **ACE Music V1 Flash** | ASR 覆盖 0.967、带标记最少（3 / 10）、平均 7.43 s 开口 |
| 年营收 ≤ 2000 万美元，要平均 LCS 最高、成曲 100–120 秒 | **MiniMax Music 3** | 平均 LCS 0.868；但最慢（139.8 s / 首），7 / 10 首带 ASR 提示 |
| 只做 30 秒纯器乐 | **Stable Audio 3 Medium** | 2026-12-16 器乐轮 4 个模型之一；只做器乐，不唱人声 |
| 做 110 秒级完整长歌，且只做非商用 | **YuE2-3B INT8** | 案例 01 的母带出自它；CC BY-NC 4.0，公司商用需另获授权 |

```image
{"src":"assets/images/model-bench-3engines.svg","alt":"三个本地音乐引擎的 10 首同词实测对比卡：ACE-Step 1.5 XL Turbo、ACE Music V1 Flash 与 MiniMax Music 3 的 ASR 覆盖、平均 LCS、单首耗时、成曲时长与带标记曲目数。","alt_en":"Comparison card for three local music engines on ten same-lyric songs: ASR coverage, mean LCS, time per song, song length and flagged songs for ACE-Step 1.5 XL Turbo, ACE Music V1 Flash and MiniMax Music 3.","caption":"自绘示意图：2026-12-28 三引擎 10 首同词实测的覆盖、LCS、耗时与带标记对比。","caption_en":"Original diagram: coverage, LCS, runtime and flags for the three-engine, ten-song test of 28 Dec 2026.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 这次是怎么比的

- **同一批歌词**：10 首全新原创中文叙事民谣（每首 16–20 行，4 个和弦循环、口语化旋律），每首歌的词、曲式、和弦、BPM、人声设定与英文提示词三引擎完全一致；每个引擎各生成 1 版，共 30 首。
- **同一台机器**：RTX 5090 Laptop（24 GB）· 32 GB 内存 · Windows，ComfyUI 本地推理，不调用任何在线模型；生成参数与种子逐首留档（ACE-Step 8 步；ACE Music 15 步；MiniMax Music 3 30 步）。
- **同一把尺子**：本机 faster-whisper small（CPU int8）转写 320 kbps MP3，繁转简统一后按歌词逐句算字符级最长公共子序列（LCS）。`覆盖` 是 LCS ≥ 0.6 的句子占比，`平均 LCS` 是全部句子的均值，`开口` 是第一个汉字词开始的秒数，`带标记` 是带 late_start / tight_end 等 ASR 提示的曲目数。**ASR 只作筛子，不能替代人耳试听**：同音字、吞字造成的误差不影响 LCS ≥ 0.6 的判断。
- **重抽是常态**：初版 30 首里有 19 首命中筛子（覆盖偏低、末句被切、结构乱、开口过晚），逐首换种子重抽并适当放宽时长上限；终版 30 首中 29 首过筛，全部无 end_cut、无 last_line_weak、无 low_coverage。

## 三引擎实测数据

| 指标 | ACE-Step 1.5 XL Turbo | ACE Music V1 Flash | MiniMax Music 3 |
|---|---|---|---|
| 许可 | MIT | ACE Music v1 Flash Community License | MiniMax-Music3 Community License |
| 免费商用门槛 | 零门槛（再分发保留版权与许可声明） | 过去 12 个月营收（含关联方）< 50 万美元；公开产品显示 ACE Music 并链接 acemusic.ai；不得对外提供音乐生成服务 | 年营收（含关联方）≤ 2000 万美元；显著显示 MiniMax-Music3；公开传播标注 AI 生成；不得用于训练其他模型 |
| 单首平均生成 | 24.4 s | 36.8 s | 139.8 s |
| 平均成曲时长 | 125.8 s | 130.6 s | 112.8 s |
| ASR 平均覆盖 | 0.930 | **0.967** | 0.953 |
| 平均 LCS | 0.837 | 0.861 | **0.868** |
| 平均开口 | 8.18 s | **7.43 s** | 10.8 s |
| 带标记曲目 | 4 / 10 | **3 / 10** | 7 / 10 |
| 初版重抽曲目 | 6 | 7 | 6 |

### 逐首 ASR 覆盖

| 曲目 | ACE-Step 1.5 XL Turbo | ACE Music V1 Flash | MiniMax Music 3 |
|---|---|---|---|
| 01 | 1.000 | 0.944 | 0.889 |
| 02 | 0.900 | 0.950 | 0.850 |
| 03 | 0.812 | 0.938 | 0.938 |
| 04 | 0.950 | 1.000 | 1.000 |
| 05 | 0.950 | 1.000 | 0.950 |
| 06 | 0.950 | 1.000 | 1.000 |
| 07 | 0.950 | 0.950 | 0.950 |
| 08 | 0.900 | 1.000 | 0.950 |
| 09 | 0.950 | 0.950 | 1.000 |
| 10 | 0.941 | 0.941 | 1.000 |

## 更早的两轮横评（2026-12-16）

- **器乐轮（4 个模型）**：同一段提示词、同一 seed（20261220）、统一请求 30 秒纯器乐——MiniMax Music 3、ACE Music V1 Flash、Stable Audio 3 Medium、ACE-Step 1.5 XL Turbo。四条输出均约 30 秒，已检查时长、峰值与静音段，没有超过 2 秒的静音；人声模型都显式写了 no vocals。
- **人声轮（3 个模型）**：约 60 秒的悲伤抒情女声（72 BPM、A 小调），上表三家同词同提示各唱一版；三版 7 句歌词都被 ASR 判定完整唱出。听感记录：MiniMax Music 3 约 0:17 才进人声（偏慢热、气声柔）；ACE Music V1 Flash 约 0:15 进人声（推进规整、女声清晰靠前）；ACE-Step 1.5 XL Turbo 0 秒起唱、节奏更紧凑，结尾约 2 秒余音（原种子会花约 26 秒前奏，换成 20261222 后才在 60 秒内唱完）。
- 这两轮每格只有 1 首样本，只用来定候选、不定排名；能横向比较的数字以 12-28 的 10 首同词一轮为准。

## 长歌与器乐：还有两个本地模型

- **YuE2-3B INT8**：案例 01《山风跑过的地方》的母带出自它——111.44 秒、18 句歌词的一首完整中文民谣。同一首歌抽 3 个 seed 得 3 个候选，用同一套 ASR 指标筛稿：选中的 seed 20262001 平均 LCS 0.716、覆盖 0.833（15 / 18 句），另两个 seed 的覆盖只有 0.333 与 0.389。同一个模型不同 seed 差异很大，必须多 seed 抽卡加量化筛稿。许可为 CC BY-NC 4.0 加 Individual Creator Permission：个人非商用可免费，公司商用要单独授权，适合非商用作品。
- **Stable Audio 3 Medium**：只做纯器乐，是 2026-12-16 器乐轮的 4 个模型之一；许可为 Stability AI Community License（年营收 < 100 万美元可免费商用，商用需注册）。

## 怎么选：按约束走

1. **先看许可**：愿不愿意算营收门槛？愿意零门槛且可再分发，选 MIT 的 ACE-Step 1.5 XL Turbo；年营收 < 50 万美元看 ACE Music V1 Flash；≤ 2000 万美元看 MiniMax Music 3。
2. **再看硬约束**：要快（24.4 s / 首）选 ACE-Step；要更稳的咬字（覆盖 0.967、带标记 3 / 10）选 ACE Music；要平均 LCS 最高、112.8 秒成曲选 MiniMax Music 3。
3. **只做纯器乐**选 Stable Audio 3 Medium；**做完整长歌且非商用**选 YuE2-3B。
4. **把重抽算进成本**：初版 30 首里有 19 首需要重抽，终版 30 首仍有 14 首带 ASR 提示；时间是「单首生成 × 抽几次」。

## 数据来源与复现

- 三引擎 30 首同词实测（2026-12-28）：本机试听库 `mv2_music_love_folk_20261228` 的 `audition_summary.json`、`README.md` 与逐首 `records/asr_*.json`（本地记录，音频不公开）。
- 公开仓库 [local-ai-lyrics-song-music-mv-pipeline](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline)：器乐轮 `songs/01-shanfeng-mv/records/selection/music_instrumental_compare_4models.md`，人声轮 `.../music_vocal_compare_3models.md`，选型全过程 `.../docs/02-model-selection.md`，YuE2 抽卡与母带 `.../docs/03-music-yue2.md`。
- 站内延伸：[本地实战管线](../pipeline/index/)、[01《山风跑过的地方》管线全记录](../pipeline/01-shanfeng-mv/)、[模型横向对照](../ai-model-matrix/)、[音乐模型榜单与选型指南（2026-12）](../music-model-leaderboards-2026-12/)。
- 许可口径截至 2026-12-28，按各项目官方许可原文摘录；正式商用前请按官方最新原文复核，本页不构成法律意见。

## 相关条目

进一步对照：[[glossary:mastering]]、[[glossary:loudness-normalization]]、[[glossary:sync-license]]。
:::

::: en
**Measured 28 Dec 2026.** On one RTX 5090 Laptop (24 GB), three locally run music engines with free-use terms — ACE-Step 1.5 XL Turbo, ACE Music V1 Flash and MiniMax Music 3 — each produced one version of ten original Chinese narrative folk songs from the same lyrics and style prompts (30 songs in total). ASR then compared every line with the lyric sheet to measure how accurately each engine sings, how soon it starts and how long a song takes; licence thresholds sit in the same table. Verdict first: **pick ACE-Step 1.5 XL Turbo for zero threshold, ACE Music V1 Flash for steadier diction, and MiniMax Music 3 for the highest mean LCS with a full 110-second song and revenue within US$20 million.**

## Verdict first

| Your constraint | Pick | Evidence from this ten-song run |
|---|---|---|
| No revenue maths, and you want speed | **ACE-Step 1.5 XL Turbo** (MIT) | 24.4 s per song; ASR coverage 0.930; no threshold, redistributable |
| Revenue under US$500k in the last 12 months, steadier diction | **ACE Music V1 Flash** | ASR coverage 0.967, fewest flags (3 / 10), first word at 7.43 s on average |
| Revenue up to US$20M, highest mean LCS, 100–120 s songs | **MiniMax Music 3** | Mean LCS 0.868; slowest at 139.8 s per song, 7 / 10 songs flagged |
| 30-second instrumental only | **Stable Audio 3 Medium** | One of four models in the 16 Dec 2026 instrumental round; instrumental only |
| A full 110-second song, non-commercial only | **YuE2-3B INT8** | Sang the master of Case 01; CC BY-NC 4.0, companies need separate permission |

```image
{"src":"assets/images/model-bench-3engines-en.svg","alt":"Comparison card for three local music engines on ten same-lyric songs: ASR coverage, mean LCS, time per song, song length and flagged songs for ACE-Step 1.5 XL Turbo, ACE Music V1 Flash and MiniMax Music 3.","alt_en":"Comparison card for three local music engines on ten same-lyric songs: ASR coverage, mean LCS, time per song, song length and flagged songs for ACE-Step 1.5 XL Turbo, ACE Music V1 Flash and MiniMax Music 3.","caption":"Original diagram: coverage, LCS, runtime and flags for the three-engine, ten-song test of 28 Dec 2026.","caption_en":"Original diagram: coverage, LCS, runtime and flags for the three-engine, ten-song test of 28 Dec 2026.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## How the test was run

- **One lyric sheet.** Ten brand-new original Chinese narrative folk songs (16–20 lines each, a four-chord loop, conversational melody). Lyrics, structure, chords, BPM, vocal setting and English prompts were identical for all three engines; each engine produced one version per song, 30 songs in total.
- **One machine.** RTX 5090 Laptop (24 GB), 32 GB RAM, Windows, inference in ComfyUI, no online model. Generation parameters and seeds are logged per song (ACE-Step 8 steps; ACE Music 15 steps; MiniMax Music 3 30 steps).
- **One ruler.** Local faster-whisper small (CPU int8) transcribes the 320 kbps MP3; after traditional-to-simplified normalisation each line is compared with the lyrics by character-level longest common subsequence (LCS). `Coverage` is the share of lines with LCS ≥ 0.6, `mean LCS` averages all lines, `first word` is the second the first Chinese word starts, and `flagged` counts songs with ASR notes such as late_start or tight_end. **ASR is a screen, not a substitute for listening**; homophones and swallowed syllables do not change an LCS ≥ 0.6 verdict.
- **Rerolls are normal.** In the first pass 19 of 30 songs hit the screen (low coverage, cut final line, scrambled structure, late start), so seeds were changed and length caps relaxed song by song. The final set passed 29 of 30, with no end_cut, no last_line_weak and no low_coverage.

## Results: the three engines

| Metric | ACE-Step 1.5 XL Turbo | ACE Music V1 Flash | MiniMax Music 3 |
|---|---|---|---|
| Licence | MIT | ACE Music v1 Flash Community License | MiniMax-Music3 Community License |
| Free-use threshold | None (keep copyright and licence notices when redistributing) | Revenue (incl. affiliates) under US$500k in the last 12 months; show ACE Music and link acemusic.ai in public products; no music-generation service | Revenue (incl. affiliates) up to US$20M; display MiniMax-Music3; mark AI generation in public; no training other models |
| Mean time per song | 24.4 s | 36.8 s | 139.8 s |
| Mean song length | 125.8 s | 130.6 s | 112.8 s |
| Mean ASR coverage | 0.930 | **0.967** | 0.953 |
| Mean LCS | 0.837 | 0.861 | **0.868** |
| Mean first word | 8.18 s | **7.43 s** | 10.8 s |
| Flagged songs | 4 / 10 | **3 / 10** | 7 / 10 |
| Songs rerolled from the first pass | 6 | 7 | 6 |

### ASR coverage, song by song

| Song | ACE-Step 1.5 XL Turbo | ACE Music V1 Flash | MiniMax Music 3 |
|---|---|---|---|
| 01 | 1.000 | 0.944 | 0.889 |
| 02 | 0.900 | 0.950 | 0.850 |
| 03 | 0.812 | 0.938 | 0.938 |
| 04 | 0.950 | 1.000 | 1.000 |
| 05 | 0.950 | 1.000 | 0.950 |
| 06 | 0.950 | 1.000 | 1.000 |
| 07 | 0.950 | 0.950 | 0.950 |
| 08 | 0.900 | 1.000 | 0.950 |
| 09 | 0.950 | 0.950 | 1.000 |
| 10 | 0.941 | 0.941 | 1.000 |

## Earlier rounds (16 Dec 2026)

- **Instrumental round, four models.** One prompt, one seed (20261220), a 30-second instrumental request for MiniMax Music 3, ACE Music V1 Flash, Stable Audio 3 Medium and ACE-Step 1.5 XL Turbo. All four outputs are about 30 seconds; duration, peaks and silences were checked, with no silence longer than 2 seconds, and the vocal models were explicitly told no vocals.
- **Vocal round, three models.** A 60-second sad lyrical female ballad (72 BPM, A minor) sung by the same three engines from one lyric sheet and prompt; ASR found all seven lines sung through in all three. Listening notes: MiniMax Music 3 enters around 0:17 (slow-burn, breathy); ACE Music V1 Flash enters around 0:15 (steady build, clear forward vocal); ACE-Step 1.5 XL Turbo starts at 0 s, tighter rhythm, about 2 s of tail (its original seed spent some 26 s on an intro and was changed to 20261222 to fit the seven lines in 60 seconds).
- Each cell in these two rounds is a single song, so they pick candidates rather than rank them; use the ten-song run of 28 December for numbers.

## Long songs and instrumentals: two more local models

- **YuE2-3B INT8** sang the master of Case 01, Where the Mountain Wind Runs: one complete 111.44-second Chinese folk song with 18 lyric lines. Three seeds gave three candidates, screened with the same ASR metrics: the chosen seed 20262001 has mean LCS 0.716 and coverage 0.833 (15 of 18 lines), while the other two seeds reach only 0.333 and 0.389. The same model varies widely by seed, so draw several seeds and screen them quantitatively. Licence: CC BY-NC 4.0 plus an Individual Creator Permission, free for individuals' non-commercial use, separate permission for companies.
- **Stable Audio 3 Medium** makes instrumentals only and was one of the four models in the 16 Dec instrumental round; its Stability AI Community License is free for commercial use under US$1M revenue, with registration required.

## Choosing by constraint

1. **Check the licence first.** Willing to do revenue maths? For no threshold and redistribution rights pick MIT-licensed ACE-Step 1.5 XL Turbo; under US$500k revenue look at ACE Music V1 Flash; up to US$20M look at MiniMax Music 3.
2. **Then the hard constraint.** Speed (24.4 s per song): ACE-Step. Steadier diction (coverage 0.967, 3 / 10 flagged): ACE Music. Highest mean LCS and 112.8-second songs: MiniMax Music 3.
3. **Instrumental only:** Stable Audio 3 Medium. **A full-length non-commercial song:** YuE2-3B.
4. **Budget for rerolls.** 19 of 30 first-pass songs needed a reroll, and 14 of 30 final songs still carry ASR notes; cost is time per song times the number of draws.

## Sources and reproduction

- Three-engine, 30-song same-lyric run (28 Dec 2026): `audition_summary.json`, `README.md` and per-song `records/asr_*.json` of the local audition library `mv2_music_love_folk_20261228` (local record, audio not published).
- Public repository [local-ai-lyrics-song-music-mv-pipeline](https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline): instrumental round `songs/01-shanfeng-mv/records/selection/music_instrumental_compare_4models.md`, vocal round `.../music_vocal_compare_3models.md`, the whole selection `.../docs/02-model-selection.md`, YuE2 seeds and mastering `.../docs/03-music-yue2.md`.
- On this site: [Local Production Pipelines](../pipeline/index/), [Case 01, Where the Mountain Wind Runs](../pipeline/01-shanfeng-mv/), [Model comparison matrix](../ai-model-matrix/), [Music Model Leaderboards and Selection Guide (Dec 2026)](../music-model-leaderboards-2026-12/).
- Licence terms as recorded on 28 Dec 2026 from each project's official licence text; re-check the current official text before commercial use. This page is not legal advice.

## Related entries

See also: [[glossary:mastering]], [[glossary:loudness-normalization]], [[glossary:sync-license]].
:::

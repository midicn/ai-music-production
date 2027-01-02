---
id: "studio/learn/l07-make-a-mv"
site: "ai"
cat: "M"
title: "AI 音乐入门 07：从一首歌到一支完整 MV"
title_en: "AI Music 101, Lesson 07: from a track to a complete MV"
summary: "MV 规格、字幕按实际音轨对齐、画面边界与来源记录，以及三步导出成片。"
summary_en: "Batch-01 MV specs, subtitles aligned to the real vocal track, visual boundaries, provenance and the three-step 720p workbench export."
level: standard
tags: ["AI音乐工坊", "入门课程", "MV", "字幕", "来源记录"]
tags_en: ["ai music studio", "beginner course", "MV", "subtitles", "provenance"]
alias: ["完整 MV", "MV 制作", "L07"]
order: 937
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/README.md
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/batches/batch-01/%E9%AA%8C%E6%94%B6%E6%8A%A5%E5%91%8A.md
updated: 2027-01-02
example_mode: "references"
example_basis: "MV 规格、字幕同步、已修复问题与画面边界依据 music-studio/README.md 与 batches/batch-01/验收报告.md；工作台步骤依据 workbench/src/app.js（2026-12-31）。"
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
content_type: article
---

::: zh
一首歌通过 QA 与歌词门禁后，下一步才是 MV。工坊的 MV 不是“给整首歌配一段视频模型乱动的画面”，而是一条有明确规格、字幕对齐与来源记录的精剪示范：**先用 best-pick 配乐，再按画面分镜生成关键帧与镜头，最后合成字幕与声音**。

```image
{"src":"assets/images/studio-pipeline-gates.svg","alt":"S0–S6 流程中的 S5 最佳配 MV 与门禁关系：仅 best-pick 进入 MV，人声字幕按实际音轨对齐，片尾与响度有守卫。","alt_en":"The S0–S6 flow highlighting S5 MV for the best pick: only best-pick enters the MV, vocal subtitles align to the actual track, with ending and loudness guards.","caption":"自绘示意图：MV 只取通过门禁的 best-pick；人声字幕由实际音轨的本地 ASR 逐句对齐，不按每镜 4 秒硬排。","caption_en":"Original diagram: only a best-pick that passed the gates enters the MV; vocal subtitles come from local ASR timestamps of the actual track, not a fixed four seconds per shot.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## batch-01 的 MV 规格是什么

每主题 1 支示范精剪：1280×704、24 fps、H.264 yuv420p + AAC 320 kbps 48 kHz。多数主题 12 个镜头 × 4 秒 = 48 秒；18-01 源曲只有 30 秒，因此是 7 镜 × 4 秒 = 28 秒。音乐取 best-pick 的 `master.wav` 第 0 秒起的精华段，结尾 1.8 秒淡出，**不使用视频模型自带音频**；合成带截段响度守卫（静态增益回 -16 LUFS，真峰值超限叠加 alimiter 迭代）。

关键帧用 Z-Image Turbo；镜头用 LTX-2.5 22B distilled NVFP4 两阶段 i2v；字幕为 ASS，字体 Noto Serif/Sans SC；末 2.8 秒只显示片尾信息，避免字幕重叠。

## 人声字幕：按实际音轨对齐，不硬排

batch-01 修复过一个关键问题：早期人声 MV 选错配乐、字幕按每镜 4 秒硬排，导致“唱的和显示的不一致”。现在人声字幕走 `sync-lyrics`：直接使用 `lyric_check.py` 给出的本地 ASR 逐句时间轴（每行起止时间），写入 `storyboard.json → lyric_cues`，只显示 MV 片段内**真实唱到**的行。器乐主题才保留每镜的氛围字幕。

这也意味着：如果一首人声曲目没过歌词门禁，它不能建 MV；如果 MV 截取的是 48 秒片段的 0–28 秒，字幕只出现这段里唱到的行，不会把后面的歌词提前显示。字幕过多时，工作台会按片长 clamp 起止时间，避免越界。

## 画面边界：诚实说明“逐镜直译”还没做到

本轮修复的是**选曲、演唱音轨与字幕同步**；画面仍沿用 12/12/12/7 镜的 keyframes/shots，个别镜头与歌词句不是逐字直译。例如 4-01《走过的路》第 3 句对应镜头仍是弹吉他的青年，不完全是歌词字面场景。要让每个镜头与每句歌词严格一一对应，需要重新生成关键帧与镜头，而不是只改字幕。

另一个重要边界：**MV 发布状态跟随配乐**。如果配乐是 `pending_review`（如 19-01 的 ace-music-v1-flash），MV 同样标 `pending_review`，不进入公开 MV 下载包；该主题的公开首选回到 MiniMax Music 3 之后，公开包中的 9 支 MV 均为 open 配乐。

## 用在线工作台做一支自己的 720p 成片

工作台把主流程收成三步：**1 选主题或示例 → 2 准备配乐与画面 → 3 预览并导出成片**；分镜和歌词字幕默认已配好，需要微调时到左侧“可选调整”。工作台页面本身不托管推理；要生成新配乐或镜头，可在右侧“本地生成”面板通过 Runner 调用你电脑上的 ComfyUI（见第 04 课），也可以使用站点现成素材、本地上传或第三方 API 通道。

1. 打开 `https://studio.midicn.com/workbench/?theme=1-01` 或从素材库点“用作配乐”。
2. 第 1 步确认主题与时长；想改镜头数、每镜时长、场景描述或转场，点左侧“可选调整 → 分镜”。
3. 歌词字幕同样在“可选调整 → 歌词字幕”：只保留片长内的句子，检查字号、描边与安全边距；时间会被自动 clamp 在片长内。
4. 第 2 步“配乐画面”：配乐选站点 open 素材、上传自己的音频，或在右侧“本地生成”用本地模型生成并自动填入；画面可选站点 MV 预告、上传 MP4/图片、主题模板背景，或用 Runner 生成视频镜头。
5. 第 3 步“导出成片”：确认三项检查清单通过后，点“导出 720p MP4 视频”，浏览器会同时下载 MP4 与 `provenance.json`；展开“导出说明、来源记录与许可提示”可单独重导来源记录，点“导出工程 JSON”可另存项目文件。来源记录写入项目文件，便于日后回溯素材、模型与字幕来源。

## 本课动作：导出一支带来源记录的 30–48 秒成片

1. 选 1-01 或 4-01，使用该主题的公开首选配乐（open 状态）。
2. 画面先用主题 MV 预告或上传 4–6 张你自己的图；需要按音乐段落对齐镜头时，到“可选调整 → 分镜”改时长。
3. 到“可选调整 → 歌词字幕”写 4–8 句短句，声音与字幕逐句对听；如果上传的是自己唱的歌，**字幕必须按实际演唱顺序写**。
4. 第 3 步导出 MP4 后检查片头、副歌与片尾：有没有字幕重叠、黑帧、静音或响度突变。
5. 打开 MP4 同时下载的 `provenance.json`（或再导出项目 JSON 查看 `provenance`），确认每个素材都标了来源与许可状态。

发布的署名、AI 标注与 `pending_review` 红线见 [许可与使用](../../license-and-use/)；整条管线的规则见 [AI 音乐工坊的 S0–S6 流程](../../how-it-works/)。
:::

::: en
After a song passes QA and the lyric gate comes the MV. A studio MV is not “a video model moving over the whole song”; it is an edited demonstration with explicit specs, subtitle alignment and provenance: **use the best-pick score first, generate keyframes and shots from the storyboard, then composite subtitles and audio**.

```image
{"src":"assets/images/studio-pipeline-gates.svg","alt":"The S0–S6 flow highlighting S5 MV for the best pick: only best-pick enters the MV, vocal subtitles align to the actual track, with ending and loudness guards.","alt_en":"The S0–S6 flow highlighting S5 MV for the best pick: only best-pick enters the MV, vocal subtitles align to the actual track, with ending and loudness guards.","caption":"Original diagram: only a best-pick that passed the gates enters the MV; vocal subtitles come from local ASR timestamps of the actual track, not a fixed four seconds per shot.","caption_en":"Original diagram: only a best-pick that passed the gates enters the MV; vocal subtitles come from local ASR timestamps of the actual track, not a fixed four seconds per shot.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Batch-01 MV specifications

One demo edit per theme: 1280×704 at 24 fps, H.264 yuv420p + AAC 320 kbps 48 kHz. Most themes use 12 shots × 4 s = 48 s; theme 18-01 has a 30-second source so it uses 7 shots × 4 s = 28 s. Music takes the best-pick `master.wav` from second 0, with a 1.8-second fade-out and **no audio from the video model**; assembly has an excerpt loudness guard (static gain back to -16 LUFS, plus iterative alimiter if true peak is exceeded).

Keyframes use Z-Image Turbo; shots use LTX-2.5 22B distilled NVFP4 two-stage i2v; subtitles are ASS with Noto Serif/Sans SC; the last 2.8 seconds show end-card information only, preventing overlap.

## Vocal subtitles: aligned to the actual track, not fixed timings

Batch-01 fixed a key bug: early vocal MVs used the wrong score and laid subtitles at four seconds per shot, so what was sung and what was shown did not match. Vocal subtitles now go through `sync-lyrics`: they use the per-line local ASR timing from `lyric_check.py`, stored as `storyboard.json → lyric_cues`, and show only lines **actually sung** inside the MV excerpt. Instrumental themes keep per-shot mood captions.

That also means a vocal track that failed the lyric gate cannot build an MV, and a 28-second cut of a 48-second track only shows lines sung in that range rather than pulling later lyrics forward. When there are too many lines, the workbench clamps subtitle times to the timeline.

## Visual boundaries: honest about literal shot-to-lyric matching

This round fixed **track choice, singing audio and subtitle sync**. Visuals still use the original 12/12/12/7 keyframes/shots, and some shots are not literal illustrations of each lyric line. For example, line 3 of 4-01 (“The Road We Walked”) still shows a young man playing guitar rather than the exact literal scene. Matching every shot to every line requires regenerating keyframes and shots, not just editing subtitles.

A second boundary: **MV release status follows its score**. If the score is `pending_review` (theme 19-01 with ace-music-v1-flash), the MV is also `pending_review` and stays out of the public MV bundle; once that theme's public pick falls back to MiniMax Music 3, the nine MVs in the public bundle all use open scores.

## Making your own 720p clip in the online workbench

The workbench condenses the main flow into three steps — **1 pick a topic or demo → 2 prepare score and visual → 3 preview and export** — with shots and lyrics pre-filled under “Optional”. The page itself hosts no inference; to generate new music or shots, open “Local generate” on the right and let the Runner drive ComfyUI on your computer (see Lesson 04), or use ready site assets, local uploads or the third-party API channel.

1. Open `https://studio.midicn.com/workbench/?theme=1-01` or choose “use as score” in the library.
2. In step 1 confirm topic and duration; to change shot count, timing, scene text or transitions, open “Optional → Shots” on the left.
3. Lyrics live under “Optional → Lyrics”: keep only lines inside the duration and check font size, outline and safe margins; times are clamped to the timeline automatically.
4. In step 2 “Score & visual”: choose an open site asset, upload your own audio, or generate locally from “Local generate” and let it fill the score; for visual choose a site MV teaser, upload an MP4/image, use the themed template background, or generate a video shot with the Runner.
5. In step 3 “Export”: once the three-item checklist passes, click “Export 720p MP4” — the browser downloads both the MP4 and `provenance.json`; expand “Export notes, provenance & licence” to download provenance again, and click “Export project JSON” to save the project file. Provenance is written into the project file so assets, models and subtitles can be traced later.

## Lesson action: export a 30–48 second clip with provenance

1. Pick 1-01 or 4-01 and use its public best-pick score (open status).
2. Use the theme MV teaser or upload 4–6 of your own images; adjust timing in “Optional → Shots” to align shots with musical phrases.
3. In “Optional → Lyrics” write 4–8 short subtitle lines and check them against the audio; **if you upload your own sung track, the subtitle order must follow the actual performance**.
4. Export in step 3 and check the intro, chorus and ending for overlapping subtitles, black frames, silence or loudness jumps.
5. Open the `provenance.json` downloaded alongside the MP4 (or export the project JSON and inspect `provenance`) to confirm every asset records its source and licence status.

For credits, AI labelling and the `pending_review` red line see [Licence and use](../../license-and-use/); for all pipeline rules see [the S0–S6 workflow](../../how-it-works/).
:::

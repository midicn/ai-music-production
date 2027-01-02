---
id: "studio/fixes/mv-lyric-sync"
site: "ai"
cat: "M"
title: "修复记录：人声 MV 选曲漏唱与字幕不同步"
title_en: "Fix log: wrong vocal pick and out-of-sync MV subtitles"
summary: "4-01《走过的路》歌词不同步的根因、ASR 门禁、修复验证与未覆盖边界。"
summary_en: "Root cause, ASR gate, fix and verification behind the lyric mismatch in 4-01, plus the open shot-level boundary."
level: standard
tags: ["AI音乐工坊", "修复记录", "MV", "字幕同步", "歌词门禁"]
tags_en: ["ai music studio", "fix log", "MV", "subtitle sync", "lyric gate"]
alias: ["MV 歌词不同步", "走过的路 MV", "人声 MV 修复"]
order: 960
links: []
instances: []
sources:
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/README.md
  - https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline/blob/main/music-studio/batches/batch-01/%E9%AA%8C%E6%94%B6%E6%8A%A5%E5%91%8A.md
updated: 2027-01-02
example_mode: "references"
example_basis: "现象、根因与修复来自 music-studio/README.md 第 5 节、batch-01 验收报告与 feedback/ledger.jsonl（2026-12-30）。"
reviewed_on: 2026-12-30
next_review: 2027-06-28
freshness: current
source_level: B
content_type: article
---

::: zh
如果你在 4-01《走过的路》的旧版 MV 里觉得“唱的歌词和屏幕上的字幕对不上，甚至内容有差别”，那不是错觉。这是 batch-01 复核阶段发现并修掉的一类真实缺陷，也是为什么现在人声 MV 必须过歌词门禁、字幕必须按实际音轨对齐。

```image
{"src":"assets/images/studio-pipeline-gates.svg","alt":"S0–S6 管线与三道门：人声主题先过本地 ASR 歌词完整度门禁，未过门禁的版本不能成为 best-pick，也不能建 MV。","alt_en":"The S0–S6 pipeline and three gates: vocal themes must pass the local ASR lyric-completeness gate; failing versions cannot be best-pick or build an MV.","caption":"自绘示意图：歌词门禁位于评审与 MV 之前；它同时决定 best-pick 和字幕时间轴的来源。","caption_en":"Original diagram: the lyric gate sits before review and MV production; it decides both best-pick eligibility and the source of subtitle timings.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 问题现象：三处不一致

复核时发现人声主题 MV 存在三类叠加问题：① 有的版本**漏唱了歌词行**（模型跳过整句或吞词），但自动评分仍可能给它高分，于是它被选为 MV 配乐；② 字幕是分镜阶段手写的，按“每镜 4 秒”硬排，而不是按演唱实际发生的时间；③ 上述两点叠加后，观众看到的字幕顺序与实际听到的演唱顺序错位，甚至出现“字幕显示这句、音频在唱另一句”。用户感知为“歌、画面、歌词对不上”。

## 根因：没有把“唱对”设为前置硬门禁

旧流程在五维代理评审里会考虑人声频段等声学指标，但**没有逐行检查歌词是否真的被唱到**；best-pick 也未排除漏唱版本。同时 MV 字幕生成复用分镜字幕模版，假设每个镜头 4 秒对应一句歌词，而不是从真实音频提取逐句时间。两个假设（“唱全了”“每镜 4 秒正好一句”）都不成立，于是缺陷出现在成片里。

## 修复：门禁前移 + 字幕按音轨

**修复一：新增 `lyric_check.py` 本地 ASR 歌词完整度门禁。** 用 faster-whisper-small 对实际音轨做 30 秒分窗（5 秒重叠）转写，无声调拼音字符级模糊匹配 + 单调区间 DP 对齐 `lyrics/lyrics.txt` 每一行；全部行被唱到才 `gate_pass`，结果写入 `review/lyric-check.json`（每行起止时间、缺失行、ASR 文本）。人声主题的 best-pick 仅在 `gate_pass` 曲目中产生；如果无人通过，`best_model=None`，不回退到漏唱曲目。

**修复二：`sync-lyrics` 按实际音轨生成字幕。** `mv_worker.py` 的 `sync-lyrics` 直接读取 `lyric-check.json` 的逐行时间轴，写入 `storyboard.json → lyric_cues`，只显示 MV 片段内真实唱到的行；不再按每镜 4 秒硬排。器乐主题才保留每镜氛围字幕。

**修复三：MV 截段响度守卫与片尾不重叠。** 修完选曲与字幕后，重新合成时加入截段响度守卫（静态增益回 -16 LUFS，真峰值超限叠加 alimiter 迭代），并规定末 2.8 秒只显示片尾信息，避免字幕叠在片尾卡上。相关修复也回填到 `feedback/ledger.jsonl`（batch-01 共 6 条）。

## 怎么验证修复真的生效

- **自动门禁**：人声主题在 `review/lyric-check.json` 中全部行为 `gate_pass` 才能进 best-pick；4-01 的新版配乐与字幕来自同一音轨的歌词时间轴。
- **看 MV QA**：对照 `mv/qa.json` 中截段响度、片尾时间与字幕事件；确认没有字幕超出片长、没有片尾重叠。
- **人工抽查**：打开新版 4-01 MV，逐句对照“听到的演唱”与“屏幕字幕”顺序；如你看到旧缓存视频，请使用站点当前发布版本或重新下载 Release。
- **回归测试**：`check_catalog`、`test_studio_site` 与站点 JS 测试覆盖“pending_review 不可导出”“歌词门禁未过不能建 MV”等约束。

## 仍未覆盖的边界：画面并非逐句直译

这次修复的是**选曲、演唱音轨与字幕同步**。画面仍沿用原来的 12/12/12/7 镜 keyframes/shots，个别镜头与歌词句是氛围对应而非逐字直译（例如 4-01 第 3 句对应镜头仍是弹吉他青年）。如果你要求每个镜头都严格演出该句歌词的字面场景，需要重生成对应 keyframes 与 shots；这是下一轮可选的精细化方向，不应被误解为已全部完成。

下一步可读 [第 07 课：完整 MV](../../learn/l07-make-a-mv/) 了解现行字幕与画面规则，或 [更新记录](../../updates/) 查看本轮其他变更。
:::

::: en
If the old MV for theme 4-01 (“The Road We Walked”) felt as though the singing and the subtitles did not match — or even differed in content — that was not an illusion. It was a real class of defect found and fixed during batch-01 review, and the reason vocal MVs now must pass a lyric gate and take subtitle timings from the actual audio track.

```image
{"src":"assets/images/studio-pipeline-gates.svg","alt":"The S0–S6 pipeline and three gates: vocal themes must pass the local ASR lyric-completeness gate; failing versions cannot be best-pick or build an MV.","alt_en":"The S0–S6 pipeline and three gates: vocal themes must pass the local ASR lyric-completeness gate; failing versions cannot be best-pick or build an MV.","caption":"Original diagram: the lyric gate sits before review and MV production; it decides both best-pick eligibility and the source of subtitle timings.","caption_en":"Original diagram: the lyric gate sits before review and MV production; it decides both best-pick eligibility and the source of subtitle timings.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Symptoms: three layers of mismatch

Review found three overlapping issues in vocal MVs: (1) some versions **missed lyric lines** (the model skipped or swallowed whole lines) yet could still score high, so they were picked as the MV score; (2) subtitles were written during storyboarding and laid at four seconds per shot rather than when singing actually occurs; (3) together, the displayed subtitle order diverged from the sung order, sometimes showing one line while the audio sang another. Viewers experienced “song, visuals and lyrics do not match”.

## Root cause: “sung correctly” was not a hard gate

The old five-dimension proxy review considered vocal-band acoustics but **never checked line by line whether the lyrics were actually sung**, and best-pick did not exclude missed-line versions. Meanwhile MV subtitles reused the storyboard template, assuming one lyric line per four-second shot, instead of per-line timings extracted from real audio. Both assumptions — “all lines sung” and “one line per four-second shot” — are false, so defects reached final videos.

## Fix: move the gate forward and align subtitles to audio

**Fix 1: `lyric_check.py`, a local ASR lyric-completeness gate.** faster-whisper-small transcribes the actual track in 30-second windows with 5-second overlap; toneless pinyin characters are fuzzy-matched against each line of `lyrics/lyrics.txt` with a monotonic interval DP alignment. All lines must be sung to `gate_pass`, and results go to `review/lyric-check.json` (line timings, missing lines, ASR text). Best-pick for vocal themes is drawn only from `gate_pass` tracks; if none passes, `best_model=None` rather than falling back to a missed-line track.

**Fix 2: `sync-lyrics` builds subtitles from the actual audio.** `mv_worker.py sync-lyrics` reads per-line timings from `lyric-check.json`, writes `storyboard.json → lyric_cues`, and shows only lines actually sung inside the MV excerpt — no more fixed four-second slots. Instrumental themes keep per-shot mood captions.

**Fix 3: excerpt loudness guard and non-overlapping end card.** After re-compositing, an excerpt loudness guard brings static gain back to -16 LUFS with iterative alimiter if true peak is exceeded, and the last 2.8 seconds show end-card information only. These fixes were recorded in `feedback/ledger.jsonl` (six entries for batch-01).

## How the fix was verified

- **Automated gate**: every line of a vocal theme must be `gate_pass` in `review/lyric-check.json` before best-pick; the new 4-01 score and subtitles both derive from the same track's lyric timeline.
- **MV QA**: check excerpt loudness, end-card timing and subtitle events in `mv/qa.json`; confirm no subtitles exceed the duration and no end-card overlap.
- **Manual spot check**: open the new 4-01 MV and compare heard singing against displayed subtitle order line by line. If you still see the old cached video, use the currently published version or download the Release again.
- **Regression tests**: `check_catalog`, `test_studio_site` and site JS tests cover constraints such as “pending_review cannot be exported” and “failed lyric gate cannot build an MV”.

## Remaining boundary: visuals are not literal line-by-line illustrations

This fix covers **track choice, singing audio and subtitle sync**. Visuals still use the original 12/12/12/7 keyframes/shots, and some shots match a lyric's mood rather than its literal scene (for example, line 3 of 4-01 still shows a young guitarist). Making every shot literally perform its line requires regenerating keyframes and shots; that is an optional next refinement, not something already completed.

Next, read [Lesson 07: a full MV](../../learn/l07-make-a-mv/) for current subtitle and visual rules, or [Updates](../../updates/) for the rest of this round.
:::

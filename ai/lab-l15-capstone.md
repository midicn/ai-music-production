---
id: "lab-l15-capstone"
site: "ai"
cat: "COURSE"
title: "第 15 课 · 毕业项目：从 brief 到成品交付"
title_en: "Lesson 15 · Capstone: From Brief to Finished Delivery"
summary: "0–14 课连成一次交付：brief、选型、生成返修、DAW、母带与授权档案。"
summary_en: "Connect Lessons 0–14 into one delivery: brief, model choice, generation and revision, DAW, mastering and licence archive."
level: "page"
tags: ["课程", "毕业项目", "全流程", "交付", "验收"]
tags_en: ["course", "capstone", "end-to-end", "delivery", "acceptance"]
alias: ["AI 音乐实验室第 15 课", "毕业项目", "AI 音乐实战", "lab l15"]
order: 116
links: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://huggingface.co/stabilityai/stable-audio-open-1.0
  - https://www.itu.int/rec/R-REC-BS.1770/en
  - https://www.copyright.gov/ai/
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

这是整门课的收束，不再引入新工具。你要独立完成一个从需求到交付的项目，并把每一步的证据放进同一个档案：为什么选这个模型、生成过什么、改了什么、授权怎么核对、最终文件在哪里。**能交付、能复查、能向别人解释**，比「抽到一条好听的」更重要。

## 学习目标

- 独立把一个真实 brief 拆成阶段任务、时间表与验收门；
- 在本地/云端、模型、后期之间做出有记录的选择，并控制返修成本；
- 产出一套完整交付包：母带、伴奏/短切（按项目）、分轨、工程（如要求）、文档与授权档案；
- 按评分表自评并完成一次同题复核，能说明局限与下一步；
- 完成项目复盘，把有效的经验写回自己的模型登记与工作流。

## 前置条件

- 完成第 0–14 课（至少跑通第 1 课的本地模型或第 3 课的混合流程）；
- 可投入 4–10 小时（可拆成 3–7 天）；
- 已有项目目录模板、一个可运行模型/云端账号、DAW 和一个响度表。

## 一、从三个项目里选一个（或自定同等难度）

| 项目 | 时长与交付 | 必含难点 | 可接受模型路线 |
|---|---|---|---|
| A · 30 秒品牌广告曲 | 30s 主版 + 15s/6s 切条 + 无人声版 + 分轨 | 结构时间表、尾音、切条一致性、商用授权 | 本地/云端文生音乐 + DAW 补编曲 + 混音母带 |
| B · 60 秒游戏循环与分层 | 60s 无缝 loop + 至少 2 个分层（探索/战斗）+ 短音效 2 个 | 循环接缝、层间响度一致、可循环导出、引擎规格 | 文本/音效模型 + 切片/交叉淡化 + 分层响度校准 |
| C · 90 秒歌曲小样（有人声） | 90s 完整段落 + 主唱/伴奏 + 歌词表 + 署名披露 | 歌词发音、换气、可编辑导出、人声与伴奏平衡 | 歌曲生成模型 + 干声/分轨 + DAW 修音/编曲 + 母带 |

**建议**：第一次毕业项目选 A 或 B，控制变量少、容易完成全流程；选 C 时务必先做 10 秒副歌试唱，再决定是否继续投入，且确认声音/歌词/平台条款允许你的使用。

## 二、七个验收门：每一门留下证据

```image
{"src":"assets/images/lab-capstone-gates.svg","alt":"毕业项目从 G0 到 G6 的七个验收门，以及每一门需要留下的证据和 100 分评分构成。","alt_en":"Seven capstone gates from G0 to G6, with the evidence each gate requires and the 100-point rubric breakdown.","caption":"七道门串起一次完整交付：每过一门都留下可复查证据，最后用 G6 检查授权与交付包。","caption_en":"Seven gates frame one complete delivery: leave reviewable evidence at every gate, then use G6 to sign off licensing and the delivery pack.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| 门 | 对应课程 | 你要产出 | 通过标准（证据齐全才算过） |
|---|---|---|---|
| G0 需求与预审 | L03–L04、L13 | `BRIEF-v01.md`、素材分级表、初步许可预审 | 用途/时长/交付清晰；每项素材红黄绿；候选模型无明确红灯 |
| G1 环境与选型 | L01–L02、L10 | `ENVIRONMENT.md`、模型登记、候选短测与选型记录 | 环境可复现；至少 2 个候选同题 15 秒短测；P0 逐项判断 |
| G2 生成与筛选 | L05–L06 | `20-runs/` 原始输出、生成日志、候选评分表 | 记录提示/版本/参数/种子（若支持）；P0 通过；保留原始文件 |
| G3 修复与编曲 | L07–L08 | 分轨/修复记录、DAW 工程、对齐与补编曲版本 | 无未处理爆音/错拍；工程素材收集；轨道命名与版本清楚 |
| G4 混音与母带 | L09 | 混音打印、母带、切条/伴奏/分轨、交付规格表 | 单声道/手机/耳机通过；LUFS/dBTP 实测；文件规格与起止一致 |
| G5 复核与排障 | L11–L12 | 盲测/自评表（至少 2 个候选或 2 版）、`ISSUES.md` | 关键问题有处置；无未解决的技术阻断；听审记录具体到时间点 |
| G6 授权与交付 | L13–L14 | 授权登记表、署名/AI 披露页、交付包、签收/自检单 | 无红色未关闭；每层有来源与日期；交付包可打开且不含禁发内容 |

## 三、推荐节奏（7 天版，可按需压缩）

- **Day 1 · G0**：选定项目，写 brief、时间表、素材分级与许可预审；不确定的授权问题先查，不要边做边赌。
- **Day 2 · G1**：用最小示例确认环境；做 2–3 个候选的 15 秒同题短测，写选型与退出方案。
- **Day 3 · G2**：围绕通过的候选生成 4–8 条短片段；筛选出主方向；记录听感与时间点。
- **Day 4 · G3**：修复局部问题、分轨、进 DAW 对齐；补一轨 MIDI 或做至少一个段落变化；保留工程。
- **Day 5 · G4**：混音、母带、导出所有版本；做一次完整播放与设备检查。
- **Day 6 · G5**：盲评/对照、排障、修正；把关键取舍写进 `CHANGE-LOG.md`。
- **Day 7 · G6**：授权登记、署名披露、交付包终检；写复盘与下一步。

## 四、交付包结构（按你的项目裁剪，但要写清「不包含什么」）

```
midicn-capstone-<yourname>/
  00-brief/
    BRIEF-v01.md
    BRIEF-FINAL.md
    DATA-ROUTING.md
    MODEL-CHOICE.md
  10-models/
    MODEL-REGISTER.md
  20-runs/
    GEN-LOG.md
    BLIND-TEST/REPORT.md（如有）
    ISSUES.md
  30-edit/
    LYRICS-v01.md（歌曲项目）
    STEM-NOTES.md
    session/（DAW 工程 + SESSION-README.md）
  40-deliver/
    01-master/（主母带 + 切条/伴奏）
    02-stems/
    03-docs/
      DELIVERY-SHEET.md
      CREDITS-AI-DISCLOSURE.md
      LICENCE-REGISTER.md
      CHANGE-LOG.md
    README.md
```

`README.md` 用一段话说明：项目是什么、用了哪些模型/工具/版本、人工做了什么、哪些文件给谁用、哪些文件不包含（例如不含权重、不含未授权参考）。

## 五、评分表（100 分，80 分通过；红线一票否决）

| 维度 | 分值 | 评分要点 |
|---|---|---|
| 需求与可追溯 | 15 | brief 完整可执行；时间表与最终结构对得上；每次生成有记录 |
| 声音与结构 | 25 | 符合 brief 的用途/情绪/结构；无明显硬伤；段落有功能 |
| 后期与编曲 | 20 | DAW 对齐与剪辑干净；有实际编曲/修复贡献；不是把模型输出原样交差 |
| 技术交付 | 15 | 规格统一、无削波、响度/真峰值实测、单声道/多设备检查 |
| 授权与披露 | 15 | 六层登记完整、证据带日期；署名/AI 披露真实；无红色未关闭 |
| 复盘与可复现 | 10 | 能说清为什么选这个模型/路线；写清局限与下一步；别人能按档案复现 |

**一票否决（任一出现即不通过）**：

- 使用未授权真人声音/参考音频/歌词，或把非商用权重用于商业交付；
- 交付文件缺失、打不开、规格不一致，或使用压缩预览冒充母带；
- 伪造实测数据、来源、生成记录或把 AI 全包说成「全人工」；
- 明知授权不清仍交付或对外发布。

## 六、复盘：把一次项目变成长期能力

在 `40-deliver/README.md` 或单独 `RETROSPECTIVE.md` 写下：

1. 哪个模型/路线在本题胜出？哪一个被淘汰，原因是什么？
2. 哪一步花的时间最多？下次能提前避免什么（提示、选型、素材、后期）？
3. 哪条 brief 约束最后没做到？是能力边界、时间不够，还是验收标准写得不可测？
4. 授权上遇到哪些待确认问题？下次需要什么证据/替代模型？
5. 下次只用 3 个动作改进，不要写 20 条空话。

完成后，把有效的模型版本、耗时、显存与坑点回填到自己的 `MODEL-REGISTER.md` 和 `ISSUES.md`；下次直接复用，而不是从零试错。

## 本课验收

- [ ] 我完成了 G0–G6 七个门的证据文件，不只是一条音频；
- [ ] 我的最终交付通过第 4 课 P0 与第 9 课交付终检，至少完成一次同题/双版本复核；
- [ ] 我的 DAW 工程与交付包能脱离原环境打开或播放，规格与清单一致；
- [ ] 我的授权登记覆盖六层且无红色未关闭项，署名/AI 披露真实可查；
- [ ] 我的复盘写清了模型选择、时间分布、局限与三个下一步动作；
- [ ] 我没有伪造任何数据或来源，也没有越过授权红线交付。

恭喜你完成 AI 音乐实验室 16 课。回到[栏目目录](../lab-index/)可以按任何一课复习；想重新跑一遍本地环境，从[第 0 课](../lab-l00-start-here/)或[第 1 课](../lab-l01-first-local-model/)开始。

## 毕业项目的和声收束

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "progression", "key": "C4", "degrees": ["I", "IV", "V", "I"], "beat": 0.9, "label": "C 大调 I–IV–V–I 收束", "label_en": "C major I–IV–V–I cadence", "hint": "浏览器合成示意；用最清楚的正格收束作为项目终点参照，再检查成品是否真正回到主和弦。", "hint_en": "Browser-synthesised illustration; use a clear authentic cadence as the endpoint reference and check the final returns home."}
```

:::

::: en

This closes the course and introduces no new tools. You will finish one project independently from brief to delivery and keep the evidence in one archive: why this model, what was generated, what changed, how licences were checked and where the final files are. **Deliverable, reviewable and explainable** matters more than "got lucky with one good clip".

## Learning goals

- Break a real brief into staged tasks, a timeline and acceptance gates;
- Make recorded choices across local/cloud, models and post-production while controlling rework;
- Produce a complete delivery pack: master, instrumental/cutdowns as required, stems, session if required, documents and licence archive;
- Self-assess with the rubric and complete one same-brief review, stating limits and next steps;
- Run a retrospective and write useful lessons back into your model register and workflow.

## Prerequisites

- Lessons 0–14 complete (at minimum a working local model from Lesson 1 or hybrid flow from Lesson 3);
- 4–10 hours available (can span 3–7 days);
- Project folder template, a working model/cloud account, a DAW and a loudness meter.

## 1. Choose one of three projects (or an equivalent)

| Project | Length and deliverables | Key challenge | Acceptable route |
|---|---|---|---|
| A · 30-second brand ad cue | 30s main + 15s/6s cutdowns + instrumental + stems | Section timeline, tails, cutdown consistency, commercial licence | Local/cloud text-to-music + DAW arrangement + mix/master |
| B · 60-second game loop and layers | 60s seamless loop + at least 2 layers (explore/combat) + 2 short SFX | Loop seam, layer loudness consistency, loopable export, engine spec | Text/SFX models + slicing/crossfade + layer loudness calibration |
| C · 90-second song demo (vocals) | 90s complete sections + lead vocal/backing + lyric sheet + attribution | Diction, breaths, editable export, vocal/backing balance | Song model + dry/stems + DAW tuning/arrangement + master |

**Advice**: first-time capstones should pick A or B — fewer variables and full workflow completion. For C, audition a 10-second chorus before investing, and confirm voice/lyrics/platform terms permit your use.

## 2. Seven gates: evidence at every gate

```image
{"src":"assets/images/lab-capstone-gates-en.svg","alt":"Seven capstone gates from G0 to G6, with the evidence each gate requires and the 100-point rubric breakdown.","alt_en":"Seven capstone gates from G0 to G6, with the evidence each gate requires and the 100-point rubric breakdown.","caption":"Seven gates frame one complete delivery: leave reviewable evidence at every gate, then use G6 to sign off licensing and the delivery pack.","caption_en":"Seven gates frame one complete delivery: leave reviewable evidence at every gate, then use G6 to sign off licensing and the delivery pack.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| Gate | Lessons | Outputs | Pass criteria (evidence required) |
|---|---|---|---|
| G0 Brief and pre-check | L03–L04, L13 | `BRIEF-v01.md`, asset routing, initial licence pre-check | Use/length/deliverables clear; every asset red/yellow/green; no clear red on candidate models |
| G1 Environment and selection | L01–L02, L10 | `ENVIRONMENT.md`, model register, candidate trial and selection record | Environment reproducible; 2+ candidates tested on same 15s brief; P0 assessed |
| G2 Generation and selection | L05–L06 | `20-runs/` raw outputs, generation log, candidate scores | Prompt/version/settings/seed (if supported) recorded; P0 passes; originals kept |
| G3 Repair and arrangement | L07–L08 | Stem/repair notes, DAW session, aligned/arranged version | No untreated pops/mistimed beats; media collected; tracks named and versioned |
| G4 Mix and master | L09 | Mix print, master, cutdowns/instrumental/stems, delivery spec sheet | Mono/phone/headphone pass; measured LUFS/dBTP; specs and start/end consistent |
| G5 Review and troubleshooting | L11–L12 | Blind/self-review (2 candidates or 2 versions), `ISSUES.md` | Key issues handled; no open technical blocker; notes include timestamps |
| G6 Licensing and delivery | L13–L14 | Licence register, attribution/AI disclosure, delivery pack, sign-off/self-check | No open red; every layer has source and date; pack opens and contains nothing forbidden |

## 3. Suggested 7-day rhythm (compress as needed)

- **Day 1 · G0**: choose project; write brief, timeline, asset routing and licence pre-check. Resolve uncertain rights first, do not gamble while building.
- **Day 2 · G1**: confirm environment with minimal example; run 15s same-brief trials on 2–3 candidates; write selection and exit plan.
- **Day 3 · G2**: generate 4–8 short clips around the passing candidate; pick direction; record listening notes with timestamps.
- **Day 4 · G3**: repair local issues, separate stems, align in DAW; add a MIDI part or at least one section change; keep the session.
- **Day 5 · G4**: mix, master, export all versions; do a full playthrough and device checks.
- **Day 6 · G5**: blind/paired review, troubleshoot, fix; write key trade-offs in `CHANGE-LOG.md`.
- **Day 7 · G6**: licence register, attribution, delivery pack final check; write retrospective and next steps.

## 4. Delivery pack structure (trim by project, but state exclusions)

```
midicn-capstone-<yourname>/
  00-brief/
    BRIEF-v01.md
    BRIEF-FINAL.md
    DATA-ROUTING.md
    MODEL-CHOICE.md
  10-models/
    MODEL-REGISTER.md
  20-runs/
    GEN-LOG.md
    BLIND-TEST/REPORT.md (if used)
    ISSUES.md
  30-edit/
    LYRICS-v01.md (song projects)
    STEM-NOTES.md
    session/ (DAW session + SESSION-README.md)
  40-deliver/
    01-master/ (main master + cutdowns/instrumental)
    02-stems/
    03-docs/
      DELIVERY-SHEET.md
      CREDITS-AI-DISCLOSURE.md
      LICENCE-REGISTER.md
      CHANGE-LOG.md
    README.md
```

Use `README.md` to state in one paragraph: what the project is, models/tools/versions used, what humans did, which files are for whom, and what is excluded (e.g. no weights, no unauthorised references).

## 5. Rubric (100 points, 80 to pass; red lines veto)

| Dimension | Points | Criteria |
|---|---|---|
| Brief and traceability | 15 | Executable brief; timeline matches final structure; generation logs kept |
| Sound and structure | 25 | Fits use/mood/structure; no obvious flaws; sections have functions |
| Post and arrangement | 20 | Clean DAW alignment/editing; real arrangement/repair contribution; not raw model output |
| Technical delivery | 15 | Consistent specs, no clipping, measured loudness/true peak, mono/multi-device checks |
| Licensing and disclosure | 15 | Complete six-layer register with dated evidence; factual attribution/AI disclosure; no open red |
| Retrospective and reproducibility | 10 | Explains model/route choice; states limits/next steps; another person can reproduce from archive |

**Veto (any one fails the project)**:

- Unauthorised real voice/reference/lyrics, or non-commercial weights used in commercial delivery;
- Missing/unopenable deliverables, inconsistent specs, or lossy preview passed off as master;
- Fabricated measurements, sources or generation logs, or presenting AI-led work as "all human";
- Delivering or publishing while knowingly unclear on rights.

## 6. Retrospective: turn one project into lasting capability

Write in `40-deliver/README.md` or a separate `RETROSPECTIVE.md`:

1. Which model/route won on this brief? Which was eliminated and why?
2. Which step took most time? What can prevent that next time (prompt, selection, assets, post)?
3. Which brief constraint was missed — capability limit, time, or unmeasurable criteria?
4. Which licence questions remain? What evidence or alternative model is needed next time?
5. Pick only three actions for next time; do not write 20 vague promises.

Afterwards, write useful versions, timings, VRAM and pitfalls back into your `MODEL-REGISTER.md` and `ISSUES.md` so next time reuses evidence instead of starting over.

## Self-check

- [ ] I produced evidence for gates G0–G6, not just one audio file;
- [ ] Final delivery passes the Lesson 4 P0 and Lesson 9 delivery checks, with at least one paired/two-version review;
- [ ] My DAW session and pack open/play outside the original paths, with specs matching the sheet;
- [ ] My licence register covers six layers with no open red, and attribution/AI disclosure is factual;
- [ ] My retrospective explains model choice, time split, limits and three next actions;
- [ ] I fabricated no data/sources and delivered across no rights red line.

Congratulations on finishing all 16 lessons of AI Music Lab. Return to [the catalogue](../lab-index/) to review any lesson; to rerun the local setup, start from [Lesson 0](../lab-l00-start-here/) or [Lesson 1](../lab-l01-first-local-model/).

## Capstone harmonic closure

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "progression", "key": "C4", "degrees": ["I", "IV", "V", "I"], "beat": 0.9, "label": "C 大调 I–IV–V–I 收束", "label_en": "C major I–IV–V–I cadence", "hint": "浏览器合成示意；用最清楚的正格收束作为项目终点参照，再检查成品是否真正回到主和弦。", "hint_en": "Browser-synthesised illustration; use a clear authentic cadence as the endpoint reference and check the final returns home."}
```

:::

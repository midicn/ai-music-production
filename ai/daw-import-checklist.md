---
id: "daw-import-checklist"
site: "ai"
cat: "C"
level: standard
order: 202
tags: ["制作流程", "工作表"]
tags_en: ["production", "worksheet"]
alias: ["DAW导入检查单：让素材回到工程", "DAW Import Checklist"]
title: "DAW导入检查单：让素材回到工程"
title_en: "DAW Import Checklist"
summary: "区分混音、分轨、MIDI与工程文件，检查时间起点、速度处理和尾音。"
summary_en: "Distinguish mixes, stems, MIDI and projects, then check timing, tempo treatment and tails."
instances: []
sources:
  - https://www.ableton.com/en/manual/managing-files-and-sets/
  - https://www.ableton.com/en/live-manual/12/audio-clips-tempo-and-warping/
updated: 2027-01-02
example_mode: "references"
example_basis: "本页讲 DAW 导入与文件核验，证据来自官方手册和可复查的操作步骤；固定 MIDI 或合成试听无法证明生成服务输出的文件结构，也不能替代在 DAW 中逐项检查的结果。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
把 AI 生成或外部来源的音频放进 DAW，真正决定后续能否修改的，是拿到的是哪种文件，以及导入时有没有把起点、速度、音高和尾音处理对。下面按可核对的步骤走一遍。

## 一张图看懂导入流程

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 导入前与导入后的可执行步骤

先做六件事，每件事都留下可复查的记录：

1. 把原文件放进只读的源素材目录，所有编辑在工作副本上进行。
2. 各轨从约定位置导入，保留开头静音，不急着裁掉。
3. 先听未处理版本，再决定是否启用自动拉伸或 Warp。
4. 对照参考音或乐谱，记录工程转调与原文件音高是否一致。
5. 播放完整结尾，检查混响和延迟尾部是否被导出范围截断。
6. 收集外部依赖，在另一位置重开工程确认没有缺文件。

| 项目 | 操作 | 失败时的处理 |
|---|---|---|
| 保留原件 | 原文件放只读的源素材目录，工作副本另存 | 重新下载或取回备份 |
| 起点 | 所有轨从约定位置导入，保留开头静音 | 查清是否被独立裁切 |
| 速度与拉伸 | 先听未处理版本，再决定是否启用自动拉伸 | 撤销不必要的 Warp 或拉伸 |
| 音高 | 对照参考音或乐谱，记录是否转调 | 分清工程转调和原文件音高 |
| 尾音 | 播放完整结尾，检查混响和延迟尾部 | 扩大导出范围或补尾 |
| 收集工程 | 将依赖的外部文件纳入项目 | 在另一位置重开检查缺失项 |

## 常见故障定位

| 失败现象 | 常见原因 | 排查方法 |
|---|---|---|
| 起点对齐但仍慢半秒 | 文件被单独裁切，开头静音被删 | 回到原文件看波形起点，重新导入 |
| 加速后声音发金属感 | Warp 破坏瞬态与音高 | 撤销拉伸，改用少量节拍锚点或换候选 |
| 重开工程提示缺素材 | 文件仍指向临时下载地址 | 用收集工程功能把依赖复制进项目目录 |
| 结尾被切掉 | 导出范围太短，尾部混响未包含 | 扩大导出范围或单独补尾 |
| 分轨相加不等于混音 | 各轨有增益补偿或效果总线重复 | 记录增益偏移，按说明重新叠加 |

## 条目索引

[本站全部条目](../)
:::

::: en
When you bring AI-generated or externally sourced audio into a DAW, what determines whether you can still edit it is the kind of file you received and whether timing, tempo, pitch and tails were handled correctly on import. Follow the verifiable steps below.

## The import workflow at a glance

```image
{"src":"assets/images/mixing-ai-stems.svg","alt":"AI 分轨混音依次经过 Solo 检查、串音检查、增益整理、平衡、空间和母带，发现问题回到原始分轨，最后复核合奏、单声道、播放系统和文件规格。","alt_en":"AI stem mixing proceeds through solo checks, bleed assessment, gain staging, balance, space and mastering; issues return to the source stems before ensemble, mono, playback and file checks.","caption":"自绘示意图：先修源头再做母带，不用母带掩盖分轨或编辑错误。","caption_en":"Original diagram: repair source stems before mastering, and never use the master to conceal stem or editing errors.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Executable steps before and after import

Do six things first and keep a reviewable record for each:

1. Put originals in a read-only source folder; edit only on working copies.
2. Import all tracks at an agreed origin and keep leading silence instead of trimming it.
3. Audition the untreated version before deciding whether to enable time stretching or warping.
4. Compare against a reference tone or score and note whether the project transposition matches source pitch.
5. Play the complete ending and check whether reverb and delay tails were cut by the export range.
6. Collect external dependencies and reopen the project elsewhere to confirm nothing is missing.

| Check | Action | If it fails |
|---|---|---|
| Original | Keep source files and work on copies | Restore or download again |
| Start | Align tracks at the agreed origin, retaining leading silence | Check separate trimming |
| Tempo | Audition the untreated file before enabling time stretching | Undo unnecessary warping |
| Pitch | Compare with a reference or score | Separate project transposition from source pitch |
| Tail | Listen through the complete reverb and delay ending | Extend the export range |
| Dependencies | Collect external assets into the project | Reopen from another location |

## Worked case: an intro arrives half a second late

In a fictional teaching project, a fifteen-second intro sits about 0.5 seconds behind a picture marker. Compare the file origin with the marker before speeding anything up. Three branches, chosen by symptom:

| Observed symptom | Criterion | Action |
|---|---|---|
| Whole clip shifted about 0.5 s | Waveform start is offset, length unchanged | Move the clip; do not change tempo |
| Tempo drifts mid-clip | Start aligns, end slips progressively | Add a few meaningful beat anchors, then recheck transients and pitch |
| Form is unsuitable | Rearrangement still conflicts with picture meaning | Return to candidate selection instead of stretching |

After a local repair, listen from before the seam, preserve the ending and export to the agreed specification. Keep edited mixes separate from originals, with a reversible path. Close the generation service and reopen the local project to confirm assets do not rely on temporary download links.

## Troubleshooting

| Failure | Common cause | Diagnostic |
|---|---|---|
| Still late though start is aligned | File was trimmed separately and leading silence removed | Inspect the original waveform start and re-import |
| Metallic sound after speeding up | Warping damaged transients and pitch | Undo stretching, use a few anchors or choose another candidate |
| Missing assets on reopen | Files still point to temporary download links | Use Collect and Save to copy dependencies into the project folder |
| Ending cut off | Export range too short to contain the reverb tail | Extend the export range or add a separate tail |
| Stems do not sum to the mix | Per-track gain offsets or duplicated effect buses | Record gain offsets and recombine per the note |
:::

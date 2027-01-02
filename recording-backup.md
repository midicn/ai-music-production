---
id: recording-backup
site: prod
cat: A4
title: 录音备份
title_en: Recording Backup
summary: 只存在一块盘上的录音等于没录，备份要能独立还原
summary_en: A take that lives on one drive is not recorded. A backup must restore on its own.
level: standard
tags: [录音, 备份, 数据]
tags_en: [recording, backup, data]
alias: [备份, 多份备份, 数据安全, backup, redundancy, archive]
links:
  - "[[glossary:daw]]"
  - "[[glossary:stems]]"
instances:
  - giantmidi-004397 | 长篇钢琴 MIDI 文件，可作为文件清单与恢复练习的材料 | A long piano MIDI file for file-inventory and restoration exercises
  - mutopia-000180 | 器乐 MIDI 文件，文件时长不证明一次性现场录制 | An instrumental MIDI file; its duration does not establish a one-take recording
  - atepp-000841 | 奏鸣曲音符文件，可与项目说明一起练习归档 | Sonata-note data that can be archived with project notes
sources:
  - IASA TC-04, Guidelines in the Production and Preservation of Digital Audio Objects
  - AES Convention paper on audio archive redundancy and checksums
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题

一次录音只存在一块盘上，等于没有录。硬盘会坏，工程会误删，备份必须能在主盘消失后独立还原，而不是同一块盘上的另一个文件夹。

## 信号链

录音机写入工作盘，收工后复制到第二块盘，再留一份异地或云端。工程文件、音频、插件预设与录音日志要一起走，缺一项都可能还原不出来。

## 摆位与参数

采用三份副本、两种介质、一份异地。每份带日期与工程名，只增不改。当天收工前完成复制，并抽查一条轨能否播放；每月做一次完整还原演练。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","D4","E4","G4"],"label":"短句文件参照","label_en":"Short-phrase file reference","hint":"音符不能证明备份可靠。下载或导出后核对文件清单，并从独立副本实际打开，才是恢复测试。","hint_en":"Notes cannot establish backup reliability. Verify a file inventory after export and open an independent copy for a restoration test."}
```

## 听什么

恢复演练要从另一块盘或新目录开始，把原工作盘暂时移出搜索路径，确认工程不会悄悄引用原文件。核对 take 数量、起点、时长与离线媒体提示，再抽查播放。插件授权或旧版本无法恢复时，干声、分轨与最终参考混音能保留作品，但不能替代原始工程的编辑能力。

## 常见误解

- 备份就是复制文件夹 → 没做还原演练的备份只是猜测。
- RAID 可以代替备份 → 它防盘坏，不防误删。
- 云端自动同步就够了 → 同步也会把误删同步过去。

## 为什么这些判据成立

一次录音只存在一块盘上等于没有录，是因为硬盘会坏、工程会误删，而同一块盘上的另一个文件夹会跟主盘一起消失；备份必须能在主盘消失后独立还原。录音机写入工作盘、收工后复制到第二块盘、再留一份异地或云端，是为了让副本在物理与位置上分离。工程文件、音频、插件预设与录音日志要一起走，是因为缺一项都可能还原不出来。三份副本、两种介质、一份异地，是为了同时应对盘坏、误删与场地级事故。每份带日期与工程名、只增不改，是为了让不同时间点的状态都可回退。当天收工前完成复制并抽查一条轨能否播放，是因为越晚复制越容易丢失当天的 take；每月做一次完整还原演练，是因为没演练的备份只是猜测。恢复演练要从另一块盘或新目录开始、把原工作盘暂时移出搜索路径，是为了确认工程不会悄悄引用原文件，否则演练会给出假阳性。核对 take 数量、起点、时长与离线媒体提示再抽查播放，是因为缺文件往往不报错，而是静音或被替换。插件授权或旧版本无法恢复时，干声、分轨与最终参考混音能保留作品，但不能替代原始工程的编辑能力，所以它们不是完整备份的替代。音符或文件时长不能证明备份可靠，因为备份是否可靠要靠清单与独立打开来验证。

```image
{"src":"assets/images/prod-recording-backup.svg","alt":"录音备份的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Recording Backup: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先确认副本位置：起点是三份副本、两种介质、一份异地，确认至少一份不在主盘上。
2. 收工前复制：起点是当天收工前完成复制，并抽查一条轨能否播放。
3. 带齐四类文件：起点是让工程文件、音频、插件预设与录音日志一起走，不遗漏任何一项。
4. 命名与只增不改：起点是每份带日期与工程名，保留不同时间点的状态。
5. 做清单：起点是导出后核对文件清单，确认 take 数量、起点与时长，不用音符或文件时长代替清单。
6. 做独立还原：起点是从另一块盘或新目录打开，把原工作盘暂时移出搜索路径，确认工程不会悄悄引用原文件。
7. 抽查播放：起点是核对离线媒体提示后抽查一条轨，确认素材真的在响；回到本页 audiolab 想象从独立副本实际打开。
8. 固定演练节奏：起点是每月做一次完整还原演练，并记录结果，而不是只在出事时才找备份。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 主盘坏后副本也打不开 | 副本仍在同一块盘上 | 起点是确认三份副本、两种介质、一份异地 |
| 还原后缺少插件设置 | 插件预设没跟着走 | 起点是让工程文件、音频、预设与日志一起复制 |
| 演练看似成功但引用原文件 | 工作盘仍在搜索路径里 | 起点是把原工作盘暂时移出搜索路径再打开 |
| 分不清哪个时间点可回退 | 副本没有日期与工程名 | 起点是每份带日期与工程名，只增不改 |
| 备份很久没验证 | 没有固定演练节奏 | 起点是每月做一次完整还原演练 |
| 以为有干声与分轨就够了 | 把中间产物当成完整备份 | 起点是记住它们不能替代原始工程的编辑能力 |

## 相关条目

进一步对照：[[glossary:daw]]、[[glossary:stems]]。
:::

::: en
```image
{"src":"assets/images/prod-recording-backup-en.svg","alt":"录音备份的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Recording Backup: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

A take that exists on one drive is not recorded. Drives fail and projects get deleted, so a backup has to restore on its own after the main copy is gone, not sit in another folder on the same disk.

## Signal chain

The recorder writes to the working drive; after the session the files are copied to a second drive and one copy goes off-site or to the cloud. Project files, audio, plug-in presets and the session log travel together, because missing one of them can block the restore.

## Placement and settings

Use three copies, two kinds of media and one off-site. Label every copy with the date and project name, and only add, never overwrite. Finish the copy before leaving, spot-check that one track plays, and run a full restore test once a month.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","D4","E4","G4"],"label":"Short-phrase file reference","label_en":"Short-phrase file reference","hint":"Notes cannot establish backup reliability. Verify a file inventory after export and open an independent copy for a restoration test.","hint_en":"Notes cannot establish backup reliability. Verify a file inventory after export and open an independent copy for a restoration test."}
```

## What to listen for

Restore to another drive or a new directory, temporarily keeping the working drive outside the search path so the session cannot silently reference originals. Check take count, start positions, durations and missing-media warnings before spot playback. If plug-in licences or old versions cannot be restored, dry tracks, stems and a reference mix preserve sound, but not every editing capability of the original session.

## Common misconceptions

- A backup is a copied folder → without a restore test it is only a guess.
- RAID replaces backup → it survives a failed drive, not a deletion.
- Cloud sync is enough → sync also copies the mistake.

## Walkthrough

1. Confirm copy locations first: start with three copies, two kinds of media and one off-site, and confirm at least one is off the main drive.
2. Copy before leaving: start by finishing the copy before the end of the day and spot-checking that one track plays.
3. Carry all four file types: start by making sure project files, audio, plug-in presets and the session log travel together.
4. Name and only add: start with a date and project name on every copy so each point in time can be returned to.
5. Make an inventory: start by verifying a file inventory after export, including take count, start positions and durations, instead of relying on notes or duration.
6. Restore independently: start by opening from another drive or new directory with the working drive temporarily outside the search path, confirming the session cannot silently reference originals.
7. Spot-check playback: start by checking missing-media warnings and then playing a track to confirm the media actually sounds; return to the audiolab on this page and picture opening an independent copy.
8. Fix a test rhythm: start with one full restore test a month and record the result, rather than looking for a backup only when something fails.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| Copies fail after the main drive dies | Copies were on the same disk | Start with three copies, two media and one off-site |
| Plug-in settings missing after restore | Presets did not travel | Start by copying project files, audio, presets and log together |
| Test seems to pass but references originals | Working drive still on the search path | Start by removing it from the path before opening |
| No clear point to roll back to | Copies lack date and project name | Start by labelling each copy and only adding |
| Backup never verified | No fixed test rhythm | Start with one full restore test a month |
| Dry tracks mistaken for a full backup | Intermediate products treated as complete | Start by remembering they cannot replace the original session's editing capability |

## Exercises and acceptance criteria

Exercise one: verify a file inventory on giantmidi-004397 and then open an independent copy. Pass: you can say notes cannot establish backup reliability and that inventory plus an independent open is the test. Exercise two: check the relation between file duration and actual recording state on mutopia-000180. Pass: you can say duration does not establish a one-take recording and refuse to infer from appearance. Exercise three: archive note data with project notes on atepp-000841 and restore it. Pass: you can name the four file types, any of which missing can block the restore. Exercise four: run a restore with the working drive removed from the search path. Pass: you can say the session must not silently reference originals, and explain that RAID does not survive deletion and cloud sync copies mistakes too. Pass all four and you can treat recording backup as a checkable data decision.

## Related entries

See also: [[glossary:daw]], [[glossary:stems]].
:::

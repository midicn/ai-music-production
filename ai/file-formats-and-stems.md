---
id: "file-formats-and-stems"
site: "ai"
cat: "H"
title: "文件与分轨"
title_en: "Files and Stems"
summary: "交付包的目标不是给全，而是让对方能接着做"
summary_en: "A delivery package exists so someone else can continue the work."
level: standard
tags: ["分轨", "交付", "命名", "采样率"]
tags_en: ["stems", "delivery", "naming", "sample rate"]
order: 4
links: ["[[glossary:stems]]", "[[glossary:sample-rate]]", "[[glossary:bit-depth]]"]
instances: []
sources:
  - https://www.ableton.com/en/manual/managing-files-and-sets/
  - https://help.suno.com/
updated: 2027-01-02
example_mode: "references"
example_basis: "本页讲导出规格、分轨结构与交付命名，须以工具导出选项和实际文件清单核对；固定曲目试听无法证明是否提供独立声部或完整工程依赖。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
只交一个立体声混音，合作就到此为止，对方没法改贝斯，也没法替换一个音色。另一个极端是丢过去四十个未整理的文件，没有速度、没有起点、没有说明，接收的人要花半天重建工程。交付包的目标不是给全，而是让对方能在你的基础上继续工作。

## 一张图看懂交付包

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

按顺序做，每一步都对照接收方的需求：

1. 先问清对方要做什么：只播放、继续编辑，还是归档。
2. 导出一份完整混音，按要求留母带余量；若加了限制器，写进说明。
3. 按项目需要导出纯伴奏与清唱版本。
4. 按总线分组导出分轨：鼓、贝斯、和声乐器、主奏、人声、效果各一组。
5. 生成工具能导出 MIDI 的，附上 MIDI，让对方可以换音色。
6. 带混响或延迟的轨道给干声与湿声各一份，再写一份说明文件。

| 用途 | 导出什么 | 附带说明 |
|---|---|---|
| 只听 | 立体声成品，按平台响度规格 | 是否含限制器、峰值余量 |
| 再编辑 | 总线分轨与 MIDI、工程文件 | 速度、调性、采样率、插件版本 |
| 归档 | 无损文件与工程依赖 | 来源、生成日期、工具版本 |

## 常见故障定位

| 失败现象 | 常见原因 | 排查方法 |
|---|---|---|
| 分轨相加还原不出混音 | 各轨有增益补偿或效果总线重复 | 在说明里写出增益偏移，重新叠加验证 |
| 对方无法换音色 | 只给了音频，没有 MIDI | 检查工具是否支持 MIDI 导出，补交 |
| 文件命名含空格或非 ASCII | 跨平台脚本或模板失效 | 按 ASCII 无空格规则批量重命名 |
| 采样率被随意上采样 | 把 44.1 kHz 成品升到 96 kHz 冒充高清 | 保持工程原始采样率，不虚标 |
| 工程打开缺插件或素材 | 未收集依赖、未记录插件版本 | 打包依赖并写清版本，重开验证 |

## 相关条目

进一步对照：[[glossary:stems]]、[[glossary:sample-rate]]、[[glossary:bit-depth]]。
:::

::: en
A stereo mix alone ends the collaboration: nobody can change the bass or swap a sound. The opposite extreme is forty unlabelled files with no tempo, start point or notes, forcing the recipient to rebuild the session. A delivery package is not about sending everything but about letting someone continue from where you stopped.

## The delivery package at a glance

```image
{"src":"assets/images/stems-and-formats.svg","alt":"按只听、再编辑和归档三种用途，分别导出立体声成品、分轨与工程、无损文件并附来源记录，右侧列出交付前六项核对。","alt_en":"Listening, further editing and archiving lead to stereo masters, stems and sessions, or lossless files with source records; six pre-delivery checks are listed.","caption":"自绘示意图：先问对方要做什么，再决定导出什么。","caption_en":"Original diagram: ask what the recipient will do before deciding what to export.","width":1200,"height":720,"loading":"lazy"}
```

## Executable steps from export to package

Work in order and check each step against the recipient's needs:

1. Ask first what the recipient will do: playback only, further editing, or archiving.
2. Export a full mix with the requested mastering headroom; note any limiter in the readme.
3. Export instrumental and vocal-only versions where relevant.
4. Export stems grouped by bus: drums, bass, harmony, lead, vocals and effects.
5. Include MIDI where the tool exports it, so the recipient can change sounds.
6. Provide dry and wet versions of anything with reverb or delay, then add a readme.

| Use | Export | Accompanying note |
|---|---|---|
| Listen only | Stereo master to the platform loudness spec | Limiter status and peak headroom |
| Further editing | Bus stems plus MIDI and project file | Tempo, key, sample rate, plug-in versions |
| Archiving | Lossless files and project dependencies | Provenance, generation date, tool version |

## Worked case: a thirty-second ad package

In a fictional teaching project, a thirty-second ad cue goes to an outside editor. The package contains eight items, each specified:

| No. | File | Specification |
|---|---|---|
| 1 | Full mix | 24-bit WAV, 48 kHz, 1 dB peak headroom |
| 2 | Fifteen- and six-second cutdowns | Same spec, cuts aligned to picture markers |
| 3 | Instrumental | No vocals, for temporary dialogue |
| 4 | Bus stems | Six groups: drums, bass, harmony, lead, vocals, effects |
| 5 | Vocal dry and wet | One each, wet retaining the original reverb |
| 6 | MIDI | Two files, for sound replacement |
| 7 | Project file | Software version and plug-in list noted |
| 8 | Readme | Tempo, key, sample rate, bit depth, date, provenance |

Name files as project, track, version, stem, tempo and date in ASCII without spaces, with zero-padded versions, for example Brand_Intro_v03_Drums_120_20261128.wav. Keep stem names identical across versions so the recipient's template still works. Open the package once in the recipient's DAW and confirm track count, start point and sample rate.

## Troubleshooting

| Failure | Common cause | Diagnostic |
|---|---|---|
| Stems do not sum to the mix | Per-track gain offsets or duplicated effect buses | Document gain offsets and recombine to verify |
| Recipient cannot change sounds | Audio only, no MIDI | Check MIDI export support and supply it |
| Names contain spaces or non-ASCII | Cross-platform scripts or templates break | Batch-rename to ASCII, no spaces |
| Sample rate arbitrarily upsampled | A 44.1 kHz render raised to 96 kHz to look high-res | Keep the project rate and do not overstate |
| Project opens with missing plug-ins or assets | Dependencies not collected and versions not recorded | Bundle dependencies, list versions, reopen to verify |

### Related entries

See also: [[glossary:stems]], [[glossary:sample-rate]], [[glossary:bit-depth]].
:::

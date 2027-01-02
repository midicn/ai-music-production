---
id: "stem-naming"
site: "ai"
cat: "H"
title: "分轨命名规范"
title_en: "Stem Naming"
summary: "三套名字要能互相对上，而不是各自好看"
summary_en: "Three naming schemes have to map onto each other"
level: standard
tags: ["分轨", "命名", "交付", "DAW"]
tags_en: ["stems", "naming", "delivery", "DAW"]
alias: ["分轨命名", "文件命名", "stem naming"]
order: 175
links: ["[[glossary:stems]]", "[[glossary:stem-mastering]]", "[[glossary:sample-rate]]"]
instances: []
sources:
  - https://studiopartner.netflix.net/studio/branded-sound-mix-spec-and-best-practices
  - https://www.ableton.com/en/manual/managing-files-and-sets/
updated: 2027-01-02
example_mode: "references"
example_basis: "分轨命名属于交付与资产管理，具体规则须按接收方的声轨或章节文件要求核对；音乐播放不会显示文件名、起点、版本和元数据是否一致。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
客户发回压缩包，里面是「人声最终版2」「人声最终版2 改」「BASS final」，工程无法自动对轨。本页不提供曲目试听，判断依据是文件名、映射表、版本与元数据这些可核查的字段；播放音乐不会显示这些字段是否一致。

## 症状与位置

命名不是审美问题，是让文件在 DAW、平台和客户之间能被自动识别。问题通常出现在字段顺序、大小写、版本补零与特殊字符上，判断要落到「哪一套名字对不上」，而不是笼统说「乱」。三套名字要能互相对上，而不是各自好看。

## 为什么会这样

三套名字有三个目的：DAW 内按序号排，平台上传按曲名和版本排，客户交付按项目收。三套不必长得一样，但字段要能对上；映射关系写在交付说明里，比让所有人背同一套规则可靠。改名会打断工程引用、插件自动化与客户模板，所以改名之前先导出映射表、冻结版本，再动手。平台对长度和字符也有限制，上传前先试一个文件，别等批量失败。

## 上手操作

1. 先定三套名字的用途：DAW 内、平台上传、客户交付，各写一张字段顺序表。
2. 全部小写 ASCII，下划线分隔，不用空格；版本两位补零。
3. 速度与调性固定放在同一位置；同一项目跨版本只改版本号，不改字段顺序。
4. 分轨名与 DAW 轨道名保持一致，便于自动对轨。
5. 改名之前导出一张旧名到新名的 CSV，冻结版本之后再改。
6. 交付说明里附上映射表；客户有自己的命名规范时按客户的来，内部保留稳定名用映射对齐。
7. 平台有长度与字符限制时，先上传一个文件试规则，再批量上传。
8. 交付前按清单核对文件名、起点、版本与元数据，确保三套名字指向同一份素材。

## 图示：交付不是把文件发出去

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","width":1200,"height":720,"loading":"lazy","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0"}
```

命名属于图中的导出与清单阶段：命名含糊是四类退回条件之一，名字的作用是可查找，可理解还要靠交付说明。

## 常见故障定位

- 工程无法自动对轨：DAW 名字与分轨名字不一致，统一两者。
- 平台批量上传失败：字符或长度不符合限制，先上传一个文件试规则。
- 版本找不到：版本没补零或大小写混用，按两位补零统一。
- 改名后插件自动化丢失：没做映射就改，恢复备份并先导出 CSV。
- 客户看不懂文件名：映射表没写进交付说明，补上项目、版本、分轨的对应关系。
- 「伴奏」和「纯音乐」混用：术语没定义，在邮件里写清两者含义。
- 名字整齐但内容贴错：命名只解决可查找，必须逐条听一遍。

## 相关条目

进一步对照：[[glossary:stems]]、[[glossary:stem-mastering]]、[[glossary:sample-rate]]。
:::

::: en
A client returns a zip containing vocal_final2, vocal_final2 edit and BASS final, and the session cannot relink. This page offers no track audition; the evidence is checkable fields such as filenames, mapping tables, versions and metadata. Playing music never shows whether those fields agree.

## Symptom and location

Naming is not a matter of taste; it is what lets a DAW, a platform and a client identify the same file without asking. Faults usually sit in field order, case, version padding or special characters, so judge which scheme fails to line up rather than saying the names are messy. Three schemes have to map onto each other, not look good on their own.

## Why it happens

Three schemes serve three jobs: inside the DAW files sort by index, platform uploads sort by title and version, and the client files by project. They need not look identical, but their fields must correspond; a mapping in the delivery note is more reliable than making everyone memorise one scheme. Renaming breaks session references, plug-in automation and client templates, so export a map, freeze the version, then act. Platforms also limit length and characters, so test one upload before sending a batch.

## Walkthrough

1. Define the purpose of each scheme, DAW, platform and client, and write a field-order table for each.
2. Use lowercase ASCII and underscores, never spaces; pad versions to two digits.
3. Keep tempo and key in a fixed position; between versions change only the version number, never the field order.
4. Keep stem names identical to DAW track names so files relink automatically.
5. Before renaming, export a CSV mapping old names to new ones and freeze the version.
6. Attach the map to the delivery note; when a client has a house style, follow it and keep a stable internal name aligned through the map.
7. When a platform limits length or characters, upload one file to test the rule before a batch.
8. Check filename, start point, version and metadata against the delivery checklist so all three names point to the same material.

## Diagram: delivery means reproducibility

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","width":1200,"height":720,"loading":"lazy","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0"}
```

Naming sits at the export and manifest stage of that chain: ambiguous names are one of four return conditions, and while a name makes a file findable, the delivery note makes it understandable.

## Worked case: three schemes in one zip

One project uses three names in three places, and the fields must correspond. The table is a teaching example; actual rules follow the recipient's requirements.

| Context | Field order | Example | Avoid |
|---|---|---|---|
| Inside the DAW | index_role_source_version | 03_bass_di_v04 | bass2 alone |
| Platform upload | project_title_version_type | spring_ad_15s_v03_master | Chinese characters, spaces, brackets |
| Client delivery | project_title_version_stem_tempo_date | spring_ad_15s_v03_stems_120bpm_20261031 | Mixed case, unpadded versions |

One rule survives all three: lowercase ASCII, underscores, two-digit versions, fixed positions for tempo and key, only the version number changes between versions, and stem names match DAW tracks. Map before renaming and attach the map to the delivery note. If stems are swapped, terms are mixed or a platform rejects characters, naming cannot fix it; listen, define the terms in writing or test the rule early.

Record tool capability in three categories: official statements come from platform and host documentation, editorial tests come from comparisons reproduced on this machine, and editorial inferences are workflow suggestions only. Versions, prices, licences and privacy terms were checked on 2026-11-28; no permanent claim is made.

## Troubleshooting

- The session cannot relink: DAW and stem names differ; unify them.
- Batch upload fails: characters or length break the platform rule; test one file first.
- A version cannot be found: unpadded or mixed case; standardise to two digits.
- Plug-in automation is lost after renaming: no map was made; restore from backup and export a CSV first.
- The client cannot read the names: no map in the delivery note; add project, version and stem correspondence.
- Instrumental and backing track are used interchangeably: define both in writing.
- Tidy names but swapped content: naming only makes files findable; listen to every stem.

### Related entries

See also: [[glossary:stems]], [[glossary:stem-mastering]], [[glossary:sample-rate]].
:::

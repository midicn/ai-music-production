---
id: "work-deliver-client"
site: "ai"
cat: "K"
title: "给客户交付"
title_en: "Delivering to a Client"
summary: "交付是一份可核对的清单，不是一条 mp3"
summary_en: "Delivery is a checkable list of files, not a single mp3."
level: standard
tags: ["交付", "分轨", "命名", "授权"]
tags_en: ["delivery", "stems", "naming", "licensing"]
alias: ["给客户交付", "交付清单", "delivery", "文件交付"]
order: 12
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["交付", "文件管理", "母带检查"]
tool_verified: "2026-10-30"
links: ["[[glossary:stems]]", "[[glossary:true-peak]]", "[[glossary:lufs]]"]
instances: []
sources:
  - https://studiopartner.netflix.net/studio/branded-sound-mix-spec-and-best-practices
  - https://www.ableton.com/en/manual/managing-files-and-sets/
  - https://www.copyright.gov/register/pa-sr.html
updated: 2027-01-02
example_mode: "references"
example_basis: "客户交付需要逐项核对文件版本、工程可重开性与授权链；文件能播放不等于清单完整、分轨能重混或权利文件齐备，因此本页用可核查的清单和步骤作依据。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
## 需求长什么样

一首曲子做完，交付清单通常包括母版、伴奏、清唱、分轨，以及不同时长与不同响度的版本。每个文件要有命名规则、采样率与位深；合同里要写清修改轮次与交付日期。清单越具体，后面的争议越少。交付后还要留档，方便半年后回来要同一版。

## 工具与权利边界

导出在工程软件里完成，母带处理后检查真峰值。分轨从工程内部按总线导出，不用二次分离工具从成品里再拆一次；后者得到的不是原始分轨。噪声检查、响度报告与文件清单分别留证据。授权说明要写明用途、媒介、地区、期限与是否买断；平台条款不等于著作权转让书，清单也不构成法律保证。

## 上手操作

1. 把合同交付物抄成清单，逐行确认格式、数量与命名。
2. 统一采样率与位深，从同一工程导出母版与各分轨。
3. 核对分轨相加是否等于母版，单声道是否塌陷。
4. 补上伴奏、清唱与短版，测量响度与真峰值。
5. 填元数据与 credit，把授权文件与 readme 放进同一包。
6. 打包、生成校验值、上传，并在本地留一份不可改的归档。
7. 客户确认后记录版本号与修改轮次，后续每次改动另起版本。

## 图示：交付不是把文件发出去

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 分轨少了和声层，客户重混时补不回来：回到工程检查总线路由，确认导出时没有静音或旁路。
- 分轨相加与母版不一致：先查是否重复加了效果总线，再查位深与相位；不要靠整体增益硬凑。
- 命名混乱，客户分不清版本：按用途、版本、日期三段重命名，旧版另存，不覆盖。
- 响度按流媒体做，客户拿去广播：交付前核对合同中的媒介与响度口径，不同媒介分别出版。
- 授权文件没附，法务卡住：把授权书与 readme 放进同一目录，文件名与清单逐字一致。
- 交付后没有留档，旧版找不到：上传同时写本地归档，归档目录只读，不随工作工程改动。

## 相关条目

进一步对照：[[glossary:stems]]、[[glossary:true-peak]]、[[glossary:lufs]]。
:::

::: en
The client receives a set of files that can be checked, not a single mp3. The usual failure is not musical: a stem layer is missing, names are ambiguous, or the licence document was never attached, and the client discovers an unrecoverable session after payment. This page splits delivery into checklist, export, review and archive, with each stage independently acceptable.

## What the brief looks like

A finished track usually ships as a master, a backing, an a cappella, stems, and versions in different lengths and loudness targets. Every file needs a naming rule, sample rate and bit depth; the contract should state revision rounds and a delivery date. The more specific the list, the fewer disputes later. Archive the package too, because a request for the same version will arrive months later.

## Tools and rights boundaries

Export inside the production session, then master and check true peak. Stems come from session buses, not from running a separation tool on the finished mix: that output is not the original stem. Keep separate evidence for noise checks, loudness reports and the file list. State use, medium, territory, term and buyout status in the rights note. Platform terms are not a copyright assignment, and a checklist is not legal advice.

## Walkthrough

1. Copy the contracted deliverables into a list and confirm format, quantity and naming line by line.
2. Set one sample rate and bit depth, then export the master and stems from the same session.
3. Check that stems sum to the master and that mono does not collapse.
4. Add the backing, a cappella and shorter cuts; measure loudness and true peak.
5. Fill metadata and credits; place the rights note and readme inside the package.
6. Package, generate a checksum, upload, and keep an unchanged local archive.
7. After sign-off, record the version and revision round; every later change starts a new version.

## Diagram: delivery means reproducibility

```image
{"src":"assets/images/delivery-qc-flow.svg","alt":"交付流程从导出、命名、清单、复听到归档，下方列出缺分轨、命名含糊、无许可记录与复听不通过四类退回条件。","alt_en":"Delivery flows from export and naming through manifest, review and archive, with four return conditions listed.","caption":"自绘示意图：交付不是把文件发出去，而是让对方能复现。","caption_en":"Original diagram: delivery means reproducibility, not just sending files.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: one advertising cue

A client orders a thirty-second cue with a master, a backing, four stems, a fifteen-second cut, a rights note and one revision. The package contains nine files: master, backing, four stems, short cut, readme and rights note. Everything is exported at 48 kHz and 24 bit with names of the form project_version_use.wav. Stems sum to the master within 0.1 dB; the online version follows the placement loudness target with true peak no higher than -1 dBTP. The readme states that this revision changed only the drums. After sign-off the whole package and its checksum are archived, so a later request continues from the same version instead of restarting the search for files.

## Troubleshooting

- A harmony layer is missing and the client cannot remix: check bus routing in the session and confirm the export did not mute or bypass a track.
- Stems do not sum to the master: look for a duplicated effect bus, then check bit depth and phase; do not force a match with overall gain.
- Names are chaotic: rename by use, version and date; keep older versions separate and never overwrite.
- Loudness follows streaming rules for a broadcast placement: confirm the contracted medium before delivery and master separately for each medium.
- The rights note is missing: place it beside the readme, with file names matching the manifest exactly.
- No archive was kept: write a local archive at upload time and keep it read-only while the working session continues to change.

### Related entries

See also: [[glossary:stems]], [[glossary:true-peak]], [[glossary:lufs]].
:::

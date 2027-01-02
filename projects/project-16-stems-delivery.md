---
id: projects/project-16-stems-delivery
site: prod
cat: PROJECT
title: 项目 16：分轨与母带交付包
title_en: Project 16: Stem and master delivery package
summary: 整理一套规范的母带、分轨与工程归档包
summary_en: Assemble a standards-compliant package of master, stems and archived session.
level: page
tags: [项目, 实操, 验收]
tags_en: [project, practice, acceptance]
order: 1016
sources:
  - 站内方法条目：stems-delivery、delivery-checklist、file-naming-convention、collaboration-and-handoff、job-deliver-stems（2026-12-31 核对）。
  - 本页为站内项目练习规格，参数为起始参考值，不引用外部作品或受版权保护的素材。
updated: 2027-01-02
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
content_type: article
source_level: B
---

::: zh
## 项目目标

把一首 3 分钟歌曲整理成交付包：母带、12 条分轨、工程归档与哈希清单，第三人拿到即可接手混音。

## 制作步骤

1. 从混音工程导出 12 条分轨：鼓、贝斯、吉他、键盘、主唱、和声与效果返回等；每条从 0 秒开始，长度与母带一致。

2. 分轨统一保持 24 bit/48 kHz 与处理前状态，母带单独导出 24 bit/48 kHz；命名采用“曲名_版本_元素_日期”。

3. 用响度表核对母带综合响度与真峰值；单独检查每条分轨无削波，并在 README 写明总路由与未包含的处理。

4. 打包为 ZIP 并用 SHA-256 生成清单，解压到新目录验证所有文件可读、时长一致，再交付客户或上线。

## 交付与验收

**交付物**

- 母带 WAV、12 条分轨 WAV、README 与 SHA-256 清单。
- 一个可独立打开的工程归档。

**验收标准**

- 12 条分轨同时播放与母带电平差小于 0.5 dB，长度完全一致。
- 清单哈希全部匹配，README 足以让混音师复现总线设置。

## 关联阅读

方法依据与参数边界见站内条目：[stems delivery](../../stems-delivery/)、[delivery checklist](../../delivery-checklist/)、[file naming convention](../../file-naming-convention/)、[collaboration and handoff](../../collaboration-and-handoff/)、[job deliver stems](../../job-deliver-stems/)。本页是练习规格，不替代各条目对设备、版本与版权条件的说明；使用任何第三方采样或模型输出前，先确认其许可。
:::

::: en
## Project goal

Package a three-minute song as master, twelve stems, archived session and hash manifest so another engineer can take over.

## Production steps

1. Export twelve stems from the mix session (drums, bass, guitars, keys, lead vocal, backing vocals, FX returns, etc.), each starting at zero and matching the master length.

2. Keep stems pre-processed at 24-bit/48 kHz and export the master separately. Name files as song_version_element_date.

3. Check integrated loudness and true peak on the master, verify no stem clips, and document bus routing and excluded processing in a README.

4. Zip the package with a SHA-256 list, extract into a fresh folder and confirm every file opens and matches the master duration.

## Deliverables and acceptance

**Deliverables**

- Master WAV, twelve stem WAVs, README and SHA-256 list.
- A self-contained archived session.

**Acceptance criteria**

- All stems summed sit within 0.5 dB of the master and match its length exactly.
- Every hash matches and the README lets another engineer recreate the bus settings.

## Related reading

Method references and parameter boundaries: [stems delivery](../../stems-delivery/), [delivery checklist](../../delivery-checklist/), [file naming convention](../../file-naming-convention/), [collaboration and handoff](../../collaboration-and-handoff/), [job deliver stems](../../job-deliver-stems/). This page is a practice brief and does not replace each entry's notes on equipment, versions or licensing. Check the licence before using any third-party sample or model output.
:::

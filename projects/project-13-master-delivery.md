---
id: projects/project-13-master-delivery
site: prod
cat: PROJECT
title: 项目 13：单曲母带与多平台交付
title_en: Project 13: Single master and multi-platform delivery
summary: 把混音成品做成 24 bit 母带并导出各平台版本
summary_en: Turn a finished mix into a 24-bit master and platform-ready deliverables.
level: page
tags: [项目, 实操, 验收]
tags_en: [project, practice, acceptance]
order: 1013
sources:
  - 站内方法条目：mastering-chain-order、loudness-standards、platform-loudness-targets、ddp-delivery、dither-mastering（2026-12-31 核对）。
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

从一版混音出发，完成响度与真峰值检查，产出流媒体、Bandcamp 与 DDP 三个交付版本。

## 制作步骤

1. 先确认混音头寸：峰值在 -6 dBFS 左右且无削波；用响度表测整曲综合响度、短时最大值与真峰值。

2. 母带链从轻量均衡开始，再做 1–2 dB 的慢压缩，最后用限幅器把综合响度推到 -14 LUFS、真峰值不超过 -1 dBTP。

3. 流媒体版保留 24 bit WAV；Bandcamp 版导出 16 bit/44.1 kHz 并核对抖动设置；DDP 用相应工具生成并验证校验和。

4. 把所有交付文件按统一命名放进文件夹，并写一张交付清单：版本、格式、采样率、位深、响度与 SHA-256。

## 交付与验收

**交付物**

- 流媒体母带 WAV、Bandcamp 版 WAV 与 DDP 文件夹。
- 交付清单与三版 A/B 记录。

**验收标准**

- 三版都在响度与真峰值目标内，互听响度差不超过 0.5 LU。
- 文件命名一致，清单哈希与文件实测值一致。

## 关联阅读

方法依据与参数边界见站内条目：[mastering chain order](../../mastering-chain-order/)、[loudness standards](../../loudness-standards/)、[platform loudness targets](../../platform-loudness-targets/)、[ddp delivery](../../ddp-delivery/)、[dither mastering](../../dither-mastering/)。本页是练习规格，不替代各条目对设备、版本与版权条件的说明；使用任何第三方采样或模型输出前，先确认其许可。
:::

::: en
## Project goal

From one finished mix, verify loudness and true peak and produce streaming, Bandcamp and DDP deliverables.

## Production steps

1. Check the mix first: peaks near -6 dBFS, no clipping. Measure integrated loudness, short-term maximum and true peak.

2. Start the chain with gentle EQ, add 1–2 dB of slow compression, then limit to -14 LUFS integrated with true peak no higher than -1 dBTP.

3. Keep the streaming WAV at 24 bit; export Bandcamp at 16 bit/44.1 kHz with dither checked; build DDP with a proper tool and verify checksums.

4. Name every file consistently, put all versions in one folder, and write a delivery sheet: version, format, rate, bit depth, loudness and SHA-256.

## Deliverables and acceptance

**Deliverables**

- Streaming master WAV, Bandcamp WAV and a DDP folder.
- A delivery sheet and A/B notes for the three versions.

**Acceptance criteria**

- All three versions hit their loudness and true-peak targets and differ by under 0.5 LU.
- Filenames are consistent and listed hashes match the files.

## Related reading

Method references and parameter boundaries: [mastering chain order](../../mastering-chain-order/), [loudness standards](../../loudness-standards/), [platform loudness targets](../../platform-loudness-targets/), [ddp delivery](../../ddp-delivery/), [dither mastering](../../dither-mastering/). This page is a practice brief and does not replace each entry's notes on equipment, versions or licensing. Check the licence before using any third-party sample or model output.
:::

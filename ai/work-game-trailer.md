---
id: "work-game-trailer"
site: "ai"
cat: "K"
title: "做游戏预告片"
title_en: "Cut a Game Trailer"
summary: "先标 hit point 再写音乐，版本与授权一起交"
summary_en: "Mark the hit points before writing, and ship versions with the licence."
level: standard
tags: ["游戏预告片", "落点", "版本", "授权"]
tags_en: ["game trailer", "hit points", "versions", "licensing"]
alias: ["游戏预告片", "预告片配乐", "game trailer", "trailer cut"]
order: 263
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["预告片配乐", "版本裁切", "授权确认"]
tool_verified: "2026-10-31"
links: ["[[glossary:cue]]", "[[glossary:sync-license]]", "[[glossary:true-peak]]"]
instances: []
sources:
  - https://helpx.adobe.com/premiere/desktop/add-audio-effects/apply-audio-effects/remix-in-premiere.html
  - https://tech.ebu.ch/docs/r/r128s1.pdf
updated: 2027-01-02
example_mode: "references"
example_basis: "预告片必须把音乐切点与实际镜头和多长度版本逐一对齐，并按投放规格验收；脱离画面播放音乐无法证明剪辑命中、版本一致或响度合格，因此以可核查的流程与版本表为证据。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
游戏预告片的音乐不是独立作品，而是跟着镜头走的同步任务。先和剪辑师标出落点，再决定动机和段落；最后把主版、短版、竖版与授权说明一起交。若四个版本各自生成，速度差半拍，平台换版时就会露馅。本页按落点、素材、裁切、验收四步组织。

## 需求长什么样

一支片子的交付清单通常是九十秒主版，加六十、三十、十五秒裁切与一条竖版；每条配 48 kHz、24 bit 的混音与分轨，另附 hit point 表和一版不带 logo 音效的干净版。平台投放通常按 -14 LUFS、真峰值 -1 dBTP 做，展会或电视另做 -23 LUFS。授权要写明预告片、游戏本体、DLC、地区与投放期限；只写宣传片通常不够。

## 工具与权利边界

素材可以生成，但对画面、时间码与混音必须在编辑环境中完成；视频软件只用来核对镜头。清理生成素材自带的前奏和尾巴，统一各版本响度，按低、中、高与打击拆分发轨。授权范围要覆盖预告片、游戏本体与后续 DLC；平台条款不等于著作权转让书，本文的版本表不构成法律保证。

## 上手操作

1. 与剪辑师过一遍画面，标出 logo、角色亮相与发售日三个 hit point，以及必须静音的位置。
2. 按三段生成素材：建立段留一个动机与环境声，累积段加层不加旋律，爆发段让主题完整出现一次。
3. 在 DAW 里对时间码，把 riser 终点压到 hit 前一两帧，收尾留两秒混响。
4. 从同一工程裁出九十、六十、三十、十五秒版本，不重新生成。
5. 统一调性、速度与响度，补齐分轨、干净版和 hit point 表。
6. 逐版对照镜头检查落点误差，再按投放媒介测量响度与真峰值。
7. 打包时附上授权说明，写清版本、媒介、地区与期限。

## 图示：切点与响度按规格验收

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 整段都在响，logo 出现时已没有余量：在 hit 前留两拍动态空间，不要全程推满。
- riser 每次都是四小节上行，第二遍就能预测：换进入方式或缩短长度，保持同一动机。
- 生成素材尾巴拖进下一个镜头：在编辑环境里裁掉，再按时间码重新对齐。
- 四个版本各自生成，速度差半拍：从同一工程裁切，禁止逐版重新生成。
- 授权只写预告片，发售与 DLC 又重新谈：交付前核对合同中的使用范围与期限。
- 平台归一后 hit 变弱：控制爆发段与前段的相对电平，而不是只盯峰值。

## 相关条目

进一步对照：[[glossary:cue]]、[[glossary:sync-license]]、[[glossary:true-peak]]。
:::

::: en
Trailer music is not a standalone piece; it is a sync task that follows picture. Mark the hits with the editor before deciding on motif and structure, then ship the master, short cuts, vertical cut and rights note together. If each version is generated separately, a half-beat drift will show when a platform swaps them. This page organises the work into hits, material, cuts and acceptance.

## What ships with the cut

A typical package contains a ninety-second master, cuts at sixty, thirty and fifteen seconds, and one vertical version. Each comes with a 48 kHz, 24-bit mix and stems, a hit point sheet, and a clean version without the logo sound. Online placement is usually mastered to -14 LUFS with true peak at -1 dBTP; a festival or broadcast copy goes to -23 LUFS. The licence must name the trailer, the game, DLC, territory and term. Promo use on its own rarely covers a launch.

## Tools and rights boundaries

Material can be generated, but picture alignment, timecode and mixing belong in a production session; video software is for checking the edit. Remove the intro and tail that generation leaves attached, match loudness across versions, and split stems into low, mid, high and percussion. The licence must cover the trailer, the game and later DLC. Platform terms are not a copyright assignment, and this version sheet is not legal advice.

## Walkthrough

1. Sit with the editor and mark the logo, character reveal and release date as hit points, plus every place that must go silent.
2. Generate in three blocks: setup keeps one motif and ambience, build adds layers rather than melody, release states the theme in full once.
3. Align to timecode in the DAW, end the riser one or two frames before the hit, and leave two seconds of reverb on the tail.
4. Cut the ninety, sixty, thirty and fifteen-second versions from the same session; do not regenerate them.
5. Match key, tempo and loudness, then complete stems, the clean version and the hit point sheet.
6. Check hit alignment against picture version by version, then measure loudness and true peak for the intended medium.
7. Package with a rights note stating version, medium, territory and term.

## Diagram: edit points and loudness follow the spec

```image
{"src":"assets/images/ad-30s-timeline.svg","alt":"三十秒广告时间线标出前两秒钩子、口播避让、品牌落点和收尾，并说明十五秒与六秒剪版的切点；响度目标按客户和平台规格确定。","alt_en":"A thirty-second cue timeline marks the opening hook, narration space, brand hit and ending, with fifteen- and six-second cutdowns and client-specific loudness targets.","caption":"自绘示意图：切点与响度必须按具体投放规格验收。","caption_en":"Original diagram: edit points and loudness must be checked against the actual placement specification.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: four cuts from one ninety-second master

The master keeps three hits and one full theme. The sixty-second cut drops the first build but keeps the logo hit and theme; the thirty-second cut keeps release and tail; the fifteen-second vertical cut keeps only the logo hit. All four come from the same session, with matching tempo, key and loudness. Each hit lands within one frame of picture; silence is real silence, not ducked music; the release sits no more than 6 dB above the preceding section so platform normalisation does not weaken the hit. The package holds four mixes, stems, the hit point sheet, the clean version and a rights note covering the trailer, the game and DLC.

## Troubleshooting

- The whole cut is loud and the logo arrives with no headroom: leave two beats of dynamic space before the hit.
- The riser always climbs four bars and becomes predictable: change its entry or shorten it while keeping the motif.
- Generated tails drag into the next shot: trim in the editing session and re-align to timecode.
- Four versions are generated separately and drift half a beat: cut all of them from one session.
- The licence names only the trailer: confirm use scope and term before delivery, including launch and DLC.
- Platform normalisation weakens the hit: control the relative level of the release against the build rather than watching peak alone.

### Related entries

See also: [[glossary:cue]], [[glossary:sync-license]], [[glossary:true-peak]].
:::

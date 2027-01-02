---
id: "work-live-stream"
site: "ai"
cat: "K"
title: "直播配乐与音效"
title_en: "Music and SFX for Live Streams"
summary: "循环要能一直转，触发要短，版权要覆盖直播与回放"
summary_en: "Loops must run indefinitely, triggers stay short, and the licence must cover the feed and the replay."
level: standard
tags: ["直播", "循环", "触发", "版权"]
tags_en: ["live stream", "loops", "triggers", "licensing"]
alias: ["直播配乐", "直播音效", "stream music", "live stream audio"]
order: 266
tool_kind: "guide"
tool_vendor: "—"
tool_form: "案例"
tool_platforms: ["通用"]
tool_price: "不适用"
tool_jobs: ["直播音频", "循环制作", "音效触发"]
tool_verified: "2026-10-31"
links: ["[[glossary:sync-license]]", "[[glossary:music-copyright]]", "[[glossary:loudness-normalization]]"]
instances: []
sources:
  - https://legal.twitch.com/en/legal/music/20233107/
  - https://obsproject.com/kb/filters-guide
updated: 2027-01-02
example_mode: "references"
example_basis: "直播配乐涉及现场音源路由、闪避设置以及直播和回放两条许可线，必须在推流工程中测试；普通音乐播放不能证明路由正确或 VOD 使用权有效，因此本页以可核查的场景表与回放测试为证据。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
直播音频是一套状态，不是一串歌。开播等待、正题、游戏、休息与结束各有自己的循环、触发与音量。最容易翻车的地方不是旋律，而是循环接缝被听出来、触发音盖住主播第一句话，以及直播能放但回放被静音。本页按场景表、循环、触发、回放验收四步组织。

## 需求长什么样

交给主播的是三到五条六十秒以上的无缝循环、六到十个三秒内的触发音、两套场景预设、一份离线备份与授权说明。每个状态写清用哪条循环、哪些触发、主播说话时音乐降多少。直播与回放是两条授权线，平台会在 VOD 上做识别；直播时能放不等于回放能留。平台与地区的规则会变，核验日期要写进交付说明。

## 工具与权利边界

循环在制作环境里完成，生成工具只做底稿，分离工具只处理参考曲。推流软件负责场景、监听与闪避，触发音走独立轨道，离线备份放在本地。授权必须分别覆盖直播与回放，并写明地区与期限；平台条款不等于著作权转让书，场景表不构成法律保证。用个人订阅账号放歌，直播当时可能没事，回放被处理的风险仍要单列。

## 上手操作

1. 列场景表：等待、正题、游戏、休息、结束，各写循环、触发与闪避量。
2. 做循环：整小节、零交叉、连续二十遍无咔哒，中频留出人声空间。
3. 做触发音：单个不超过三秒，警报类单独一条轨道，与循环响度分开。
4. 在推流软件里建音频源，设置监听、压缩与闪避，按场景绑定循环与触发。
5. 准备离线备份，断网或软件重载后仍能恢复同一套状态。
6. 开播前用耳机与手机外放各听一遍，确认两种路径都清楚。
7. 录十分钟测试回放，检查静音、替换或响度跳变，再记录核验日期。

## 图示：先定位任务再比较工具

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 用个人订阅账号放歌，直播没事但回放被静音：按回放授权重新选素材，不要赌平台识别。
- 触发音太长，盖住主播第一句话：压到三秒内，并单独测一次说话与触发叠加。
- 循环接缝在安静段落特别明显：重做零交叉与尾音，必要时换更简单的铺底。
- 警报音比人声高很多，观众戴耳机被吓到：把警报放独立轨道并设上限，按耳机听感调。
- 网络断了没有离线备份，只剩麦克风：把场景预设与音频文件复制到本地，断网演练一次。
- 推流软件重载后场景丢失：导出场景配置，和音频包一起归档。

## 相关条目

进一步对照：[[glossary:sync-license]]、[[glossary:music-copyright]]、[[glossary:loudness-normalization]]。
:::

::: en
Stream audio is a set of states, not a playlist. Waiting, the main segment, gameplay, a break and the close each need their own loop, trigger and level. The usual failures are not musical: a seam is heard, a trigger covers the streamer's first sentence, or a track clears the live feed but is muted in the replay. This page organises the work into a scene table, loops, triggers and replay acceptance.

## What the brief looks like

The streamer receives three to five seamless loops of at least sixty seconds, six to ten triggers under three seconds, two scene presets, an offline backup and a rights note. Each state states its loop, triggers and the ducking amount under speech. Live and on-demand are separate rights; platforms scan VODs, so clearing a track for the broadcast does not keep it in the replay. Platform and regional rules change, so the verification date belongs in the delivery note.

## Tools and rights boundaries

Build loops in a production session; generation tools only sketch, and separation tools only process references. Streaming software handles scenes, monitoring and ducking; triggers sit on their own track with a local backup. The licence must cover live and on-demand separately, with territory and term. Platform terms are not a copyright assignment, and a scene table is not legal advice. A personal subscription may play live and still carry replay risk; treat that risk as a separate line.

## Walkthrough

1. Write the scene table: waiting, main, gameplay, break and close, with loop, trigger and ducking amount for each.
2. Build loops at whole bars and zero crossings, with no click over twenty passes and a mid-range hole for speech.
3. Keep each trigger under three seconds, put alerts on their own track, and set their level apart from loops.
4. Build audio sources in the streaming software with monitoring, compression and ducking, then bind loops and triggers to scenes.
5. Prepare an offline backup so a dropped connection or software reload restores the same states.
6. Before going live, listen once on headphones and once on a phone speaker.
7. Record a ten-minute test replay and check for muting, replacement or loudness jumps; record the verification date.

## Diagram: locate the task before comparing tools

```image
{"src":"assets/images/audio-task-map.svg","alt":"流程分为需求、生成、分离编辑、混音交付四段，权利核验贯穿全程，下方提示先用小样本验证再比较工具。","alt_en":"The workflow splits into brief, generation, separation and editing, mixing and delivery, with rights checks throughout and a small-sample test first.","caption":"自绘示意图：先定位任务，再比较工具。","caption_en":"Original diagram: locate the task before comparing tools.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: five scenes for one stream

Waiting uses a sparse loop with a welcome trigger at -26 LUFS. The main segment has no music or a very light bed, with a segment cue and 12 dB ducking under speech. Gameplay uses a mid-density loop with win and loss triggers under three seconds. Break uses one loop and no licensed songs. Close uses an outro loop, a thanks trigger and an eight-second fade. Loops survive twenty passes without a click; triggers sit 6 dB below the voice and alerts use their own track. Headphones and a phone speaker both sound clear, and a ten-minute test VOD shows no muting or replacement. The rights note names live and on-demand, territory, term and verification date.

## Troubleshooting

- A personal subscription plays live but the replay is muted: select material with replay rights rather than relying on detection.
- A trigger runs long and covers the first sentence: cut it under three seconds and test speech over trigger once.
- The seam is obvious in a quiet section: rebuild the zero crossing and tail, or use a simpler bed.
- An alert sits far above the voice: put it on its own track with a ceiling and check on headphones.
- The connection drops with no backup: copy scene presets and audio locally and rehearse a disconnection.
- Streaming software loses scenes after a reload: export the scene configuration and archive it with the audio package.

### Related entries

See also: [[glossary:sync-license]], [[glossary:music-copyright]], [[glossary:loudness-normalization]].
:::

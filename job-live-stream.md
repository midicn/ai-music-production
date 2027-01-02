---
id: job-live-stream
site: prod
cat: D
order: 523
title: 直播音频
title_en: Live Stream Audio
summary: 直播的人声、床与触发音，先保可懂，再谈气氛。
summary_en: Voice, beds and triggers for a live stream, with intelligibility before atmosphere.
level: standard
tags: [流程, 直播, 音频, 响度]
tags_en: [workflow, live stream, audio, loudness]
alias: [直播音频, 直播声音, 直播配乐, live stream audio]
links:
  - "[[glossary:loudness-normalization]]"
  - "[[glossary:headroom]]"
  - "[[instrument:polysynth]]"
instances:
  - oga-000089 | 一分多钟的循环曲，结构稳定，可参考直播长时段的循环床
  - oga-000088 | 二十四秒的循环，长度短，适合对照「床」与「过场」的差别
  - groove-000011 | 三分半的放克鼓型，可听长段落里怎样靠细微变化维持听感
  - oga-000283 | 四秒半的选单音，起音清楚，可作通知与切换提示
sources:
  - OBS Studio 官方文档 — Audio Mixer、Audio Filters 与 Audio Monitoring 三节。
  - Twitch Music Guidelines — 直播、回放与剪辑片段的音乐使用边界。
  - EBU R 128 — 响度与真峰值的测量口径。
tool_kind: guide
tool_vendor: —
tool_form: 流程
tool_platforms: [通用]
tool_price: 不适用
tool_jobs: [流程]
tool_verified: 2026-10-31
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="直播音频">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">直播音频</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">直播的人声、床与触发音，先保可懂，再谈气氛。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">先解决回路与延迟，再谈音乐</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">三套声音各管一件事</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">按场景搭一条信号链</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">上线前的检查</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">观众端的失败模式</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标：这是什么</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么这些判据成立</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤：怎么听出来</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败案例与排查：哪里容易错</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
## 先解决回路与延迟，再谈音乐

直播音频最常见的坏法不是音质差，是回授、延迟和双重监听。先画信号链：话筒进接口，游戏声与桌面声各走一路，音乐播放器单独一路，全部汇到 OBS 一类直播软件。监听只留一条路径，别让主播同时听声卡直监和软件监听，否则会出现梳状滤波。缓冲区先保稳定，再加插件；机器吃不消时，掉帧比音质更伤直播。

## 三套声音各管一件事

| 层 | 作用 | 处理 | 常见错误 |
|---|---|---|---|
| 人声 | 可懂度 | 高通 80–100 Hz，轻压缩，少量齿音控制 | 混响太多，字头糊 |
| 床 | 气氛与填空 | 比人声低 12–18 dB，侧链或手拉 | 一直满编，盖住说话 |
| 触发 | 通知、转场 | 短，峰值低于人声 | 连发，抢话 |

床是背景，不是主角。人声一进来，床要退；句间回来时不要抽气，侧链的释放留长一点。触发音只在对的地方响，别让打赏提示每隔十秒切一次气氛。

## 按场景搭一条信号链

给每一路起名字，推子前后保持一致。人声加高通、轻压缩和去齿音；音乐加限制器，防突然的峰值；游戏声单独控制，别和话筒一起进同一条压缩。做三个场景：聊天、游戏、休息，每个场景存一套音量，切换前先把音乐拉低再开麦。用手机外放试一次，听字头还在不在。音乐只用有授权的版本，否则回放和剪辑片段会被静音。把场景和信号链图留档，换机器时照图重搭。

## 上线前的检查

- 耳机里没有自己的延迟回声
- 说话时音乐退，句间回来不抽气
- 手机外放能听清每个字
- 通知音不盖过人声
- 游戏声与话筒不互相触发回授
- 直播与录制的电平一致
- 每路有名字，推子前后一致
- 断流重连后场景恢复默认

## 观众端的失败模式

人声太轻、音乐太满；混响像在浴室；手机外放只剩低频的轰；通知音连发；音乐版权导致回放静音；采样率不匹配，声音变调；双路监听造成梳状滤波；直播很响、录像很轻；过度压缩，笑声和喊声全被压平；用系统立体声混音把桌面所有提示音都播出去。

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C3","G3","C4","E4"],"label":"人声下面的四音铺底","label_en":"A four-note bed under a voice","hint":"先听铺底，再想人声进来时它该退多少","hint_en":"Hear the bed first, then decide how far it should drop when the voice enters"}
```

## 为什么这些判据成立

直播音频最常见的坏法不是音质差，是回授、延迟和双重监听：主播同时听声卡直监和软件监听，会出现梳状滤波。先画信号链，监听只留一条路径；缓冲区先保稳定再加插件，机器吃不消时掉帧比音质更伤直播。人声、床与触发音各管一件事：人声要可懂，高通 80–100 Hz、轻压缩、少量去齿音；床只做气氛与填空，比人声低 12–18 dB；触发音短、峰值低于人声。混响太多会糊字头；床一直满编会盖住说话；侧链释放留长一点，句间回来才不会抽气。音乐只用有授权的版本，否则回放和剪辑片段会被静音。

```image
{"src":"assets/images/prod-job-live-stream.svg","alt":"直播音频的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Live Stream Audio: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先画信号链：话筒进接口，游戏声与桌面声各走一路，音乐播放器单独一路，全部汇到直播软件。
2. 监听只留一条路径，缓冲区先保稳定再加插件，避免梳状滤波与掉帧。
3. 给每一路起名字，人声加高通 80–100 Hz、轻压缩与去齿音；音乐加限制器；游戏声单独控制。
4. 做聊天、游戏、休息三个场景，各存一套音量；切换前先把音乐拉低再开麦。
5. 床比人声低 12–18 dB，侧链释放留长；触发音只在真的节点响，峰值低于人声。
6. 听本页 audiolab 的四音铺底，先听铺底，再想人声进来时它该退多少；用手机外放确认字头。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 耳机里有延迟回声 | 双路监听 | 起点：只留一条监听路径 |
| 音乐盖住说话 | 床没退让 | 起点：低 12–18 dB，侧链释放留长 |
| 手机外放只剩轰 | 高通不足或混响太多 | 起点：人声高通 80–100 Hz，减混响 |
| 通知音连发 | 触发音没设节流 | 起点：只在真的节点触发 |
| 回放被静音 | 音乐无授权 | 起点：只用有授权的版本 |
| 直播响录像轻 | 电平不一致 | 起点：统一直播与录制电平 |

## 相关条目

进一步对照：[[glossary:loudness-normalization]]、[[glossary:headroom]]、[[instrument:polysynth]]。
:::

::: en
```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="Live Stream Audio">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">Live Stream Audio</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">Voice, beds and triggers for a live stream, with intelligibility before atmosphere.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Fix the loop and latency first</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Three layers, three jobs</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Building the chain by scene</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Pre-flight checks</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">How it fails at the viewer&#x27;s end</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Prerequisites and learning goals: what this is</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why these criteria hold</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps: how to hear it</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting: where it goes wrong</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
```image
{"src":"assets/images/prod-job-live-stream-en.svg","alt":"直播音频的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Live Stream Audio: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Fix the loop and latency first

The usual failure in live-stream audio is not poor tone but feedback, delay and double monitoring. Draw the signal chain: microphone into the interface, game and desktop audio on separate paths, music player on its own path, all summed in OBS or similar streaming software. Keep one monitoring route; if the host hears both direct monitoring and software monitoring, comb filtering follows. Favour a stable buffer before adding plug-ins. When the machine struggles, dropped frames hurt the stream more than tone does.

## Three layers, three jobs

| Layer | Job | Treatment | Common mistake |
|---|---|---|---|
| Voice | Intelligibility | High-pass at 80–100 Hz, light compression, some sibilance control | Too much reverb, blurred consonants |
| Bed | Atmosphere and fill | 12–18 dB under the voice, sidechain or manual rides | Always full, covering speech |
| Trigger | Alerts and transitions | Short, peak below the voice | Firing in bursts, talking over the host |

The bed is background, not a co-lead. It drops when the voice enters and returns without pumping; give the sidechain a longer release. Triggers belong at real moments, not every ten seconds when a donation arrives.

## Building the chain by scene

Name every path and keep pre-fader and post-fader consistent. Give the voice a high-pass, light compression and de-essing; put a limiter on the music against sudden peaks; control game audio separately instead of running it through the vocal compressor. Build three scenes, talk, game and break, save a level set for each, and pull the music down before opening the microphone. Check once on a phone speaker and see whether the consonants survive. Use only music you are licensed to use, or the replay and clips will be muted. Keep the scenes and a signal-chain diagram on file so a new machine can be rebuilt from it.

## Pre-flight checks

- No delayed echo of your own voice in the headphones
- Music drops under speech and returns without pumping
- Every word is clear on a phone speaker
- Alert sounds do not cover the voice
- Game audio and microphone do not set each other off
- Stream and recording levels match
- Every path is named and pre/post-fader settings agree
- Scenes return to default after a reconnect

## How it fails at the viewer's end

The voice is too quiet and the music too full. Reverb sounds like a bathroom. On a phone speaker only low-end rumble remains. Alerts fire in bursts. A music claim mutes the replay. A sample-rate mismatch bends the pitch. Double monitoring creates comb filtering. The stream is loud and the recording is quiet. Over-compression flattens laughter and shouts. System stereo mix sends every desktop notification to air.

## Walkthrough

1. Draw the chain: microphone into the interface, game and desktop audio on separate paths, music player on its own path, all summed in the streaming software.
2. Keep one monitoring route and favour a stable buffer before adding plug-ins, avoiding comb filtering and dropped frames.
3. Name every path; give the voice a high-pass at 80–100 Hz, light compression and de-essing, put a limiter on the music and control game audio separately.
4. Build three scenes, talk, game and break, with a saved level set for each, and pull the music down before opening the microphone.
5. Keep the bed 12–18 dB under the voice with a longer release, and fire triggers only at real moments with peaks below the voice.
6. Hear the audiolab's four-note bed: first the bed alone, then how far it should drop when the voice enters, and check the consonants on a phone speaker.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| Delayed echo in headphones | Double monitoring | Starting point: keep one monitoring route |
| Music covers speech | Bed not yielding | Starting point: 12–18 dB under and a longer release |
| Only rumble on a phone speaker | Weak high-pass or too much reverb | Starting point: voice high-pass at 80–100 Hz and less reverb |
| Alerts fire in bursts | No throttle on triggers | Starting point: trigger only at real moments |
| Replay muted | Unlicensed music | Starting point: use only licensed versions |
| Stream loud, recording quiet | Levels do not match | Starting point: align stream and recording levels |

## Exercises and acceptance criteria

Exercise one: draw your own signal chain with a name and pre/post-fader setting for every path. Pass: only one monitoring route. Exercise two: build talk, game and break scenes and save a level set for each. Pass: the music drops before the microphone opens on every switch. Exercise three: listen to a stretch on a phone speaker and write whether the consonants survive. Pass: every word is clear and the bed does not talk over you. Pass all three and you are reading stream audio as a checkable scene table.

## Related entries

See also: [[glossary:loudness-normalization]], [[glossary:headroom]], [[instrument:polysynth]].
:::

---
id: phaser
site: prod
cat: A7
title: 相位器
title_en: The Phaser
summary: 全通滤波器移动陷波，扫动比镶边更柔、更宽。
summary_en: All-pass stages move notches for a sweep that is softer and wider than flanging.
level: standard
tags: [效果器, 调制, 相位器, 全通滤波]
tags_en: [effects, modulation, phaser, all-pass]
alias: [相位器, 移相器, 全通滤波, phaser, phase shifter]
links:
  - "[[glossary:phase]]"
  - "[[glossary:modulation]]"
  - "[[instrument:polysynth]]"
instances:
  - oga-000057 | 太空铺底的和声长而稳定，慢速相位扫动容易听出层次
  - oga-000306 | 雪景音乐以稀疏长音为主，陷波移动不会被鼓点遮住
  - groove-000014 | 爵士放克鼓循环里的踩镲持续，能听出扫动经过高频的位置
sources:
  - Vadim Zavalishin, The Art of VA Filter Design.
  - Udo Zölzer, DAFX.
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
相位器与镶边都在扫动，但机制不同：它不靠延迟，而靠全通滤波器移动相位。这一节把级数、反馈与速率的听感讲清楚，说明为什么它的扫动更柔更宽，并用三种素材练耳。

## 是什么：这件事难在哪

相位器也做扫动，但它不靠延迟，而靠全通滤波器改变相位。听感比镶边更柔，陷波位置不按谐波排列。难点在于两种效果在耳里都像“扫过去的东西”，不拆开机制就只能靠名字记。相位器的陷波间隔不均匀，因此没有镶边那种金属梳子；认出这一点，比记住某个预设名字可靠。

## 为什么：它怎么工作

几级全通滤波器在特定频率产生相位移动，与原信号相加后形成陷波。LFO 扫过全通级的中心频率，陷波就上下移动。级数越多，陷波越多；反馈让陷波更深，也会带出类似共振的峰值。因为陷波间隔不均匀，相位器听起来不像镶边那样有明显的金属梳子。因果链是：全通级改变相位而不改变幅度，与原信号相加时某些频率相消形成陷波；中心频率被扫动，陷波随之移动。反馈加深相消，也会在陷波之间产生峰值；级数决定陷波密度，而不是单纯决定强弱。

## 做法与数值：数值怎么变成声音

4 级最温和，8–12 级更明显；rate 0.05–1 Hz 适合铺底，2 Hz 以上适合节奏素材。depth 控制扫动范围，feedback 20–50% 增加尖锐度。干湿各半时陷波最清楚，全湿会变成另一种音色。这些数值都是起点示例，适用于常见铺底与节奏素材；换到极稀疏或极密集的素材要重新试。干湿各半是起点示例，不是硬规则：它让原声与陷波同时可闻，所以最容易辨认；全湿则只剩处理后的声音，听感接近另一种音色。速率决定扫动快慢，深度决定扫多远，反馈决定边缘多尖，三者不要混为一谈。

```image
{"src":"assets/images/prod-phaser.svg","alt":"相位器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Phaser: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 在环境铺底上插入相位器，从 4 级、较低速率与较低反馈的起点示例开始。
2. 把 rate 设到 0.1 Hz 附近，听陷波从低频慢慢移到高频。
3. 逐步增加级数与反馈，记录陷波数量与尖锐度如何变化。
4. 换到节奏素材，用较高的速率起点试听，检查扫动是否跟得上节奏。
5. 与镶边对照：比较扫动宽度、速度与是否有金属梳状边缘。
6. 回到整段检查声像是否稳定，并记录最终设置适用的素材类型。

## 怎么听出来：耳朵要抓的点

在环境铺底上把 rate 设到 0.1 Hz，听陷波从低频慢慢移到高频，像一层雾在移动。换到爵士鼓循环，注意踩镲的声像是否随扫动漂移。再与镶边对比，相位器的扫动更宽、更慢，缺少梳状的金属边。0.1 Hz 是起点示例，场景换成节奏素材就要提高。听的时候先关掉效果记住原声，再打开慢扫，听第一个凹陷从哪里开始；然后只改反馈，听边缘是否变尖；最后与镶边对照，判断有没有金属梳状的音染。声像漂移要单独检查，因为相位器的作用机制并不以移动声像为目的。

```audiolab
{"type":"instrument","gm":"Pad 2 (warm)","synth":"bowed","phrase":["C4","E4","G4","B4","G4","E4"],"label":"温暖铺底的长和弦","label_en":"A warm sustained pad","hint":"先听干声，再想象四级全通缓慢扫过时陷波的位置","hint_en":"Hear it dry, then picture the notches of four all-pass stages sweeping slowly"}
```

## 常见故障定位

| 现象 | 可能原因 | 排查动作 | 通过标准 |
|---|---|---|---|
| 听起来像镶边 | 级数与反馈设置接近梳状滤波 | 减少级数与反馈，比较陷波间隔 | 扫动更宽更柔，无金属边 |
| 扫动快得让人晕 | 速率高于素材所需 | 回到铺底的低速起点 | 扫动能被听成运动而非抖动 |
| 陷波不明显 | 干湿比偏离起点 | 回到干湿各半附近再听 | 原声与陷波同时可闻 |
| 声像似乎在漂移 | 把镶边的判断套到相位器上 | 单独检查声像控制与左右相关性 | 声像保持稳定 |
| 每种素材都用同一预设 | 未根据素材重设速率 | 按铺底或节奏分别设起点 | 设置与素材类型对应 |

## 哪里容易错：容易弄错的

以为相位器会改变声像；以为级数越多越好；以为相位器与镶边是同一个效果。三条误解都来自只听结果不听机制。声像变化不是相位器的目的；级数增加的是陷波密度，不一定更好听；镶边靠延迟与梳状滤波，相位器靠全通与相位相消，机制不同，听感也不同。把“陷波间隔是否均匀”当作辨认线索，比记名字更可靠。

### 相关条目

进一步对照：[[glossary:phase]]、[[glossary:modulation]]、[[instrument:polysynth]]。
:::

::: en
A phaser and a flanger both sweep, but the mechanisms differ: a phaser moves phase with all-pass filters instead of a delay. This section explains stages, feedback and rate, why the sweep is softer and wider, and trains the ear with three kinds of material.

```image
{"src":"assets/images/prod-phaser-en.svg","alt":"相位器的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for The Phaser: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## What it is: what makes it hard

A phaser also sweeps, but it does not use a delay. It shifts phase with all-pass filters instead. The result is softer than flanging, and its notches are not spaced in a harmonic series. The difficulty is that both effects sound like something sweeping, so without separating mechanisms you can only remember names. A phaser's uneven notch spacing gives it no metallic comb, and recognising that is more reliable than recalling a preset name.

## Why: how it works

Several all-pass stages shift phase around a set of frequencies. Summing that path with the dry signal creates notches. An LFO sweeps the centre frequency, so the notches move. More stages mean more notches; feedback deepens them and adds resonant peaks. Because the spacing is uneven, a phaser lacks the metallic comb of a flanger. The chain is: all-pass stages change phase without changing level, and summing with the dry signal cancels certain frequencies into notches; sweeping the centre frequency moves them. Feedback deepens cancellation and creates peaks between notches; stages set notch density rather than simple strength.

## Method and settings: from numbers to sound

Four stages are the gentlest setting, while 8 to 12 are more obvious. A rate of 0.05 to 1 Hz suits pads, and above 2 Hz suits rhythmic material. Depth sets the sweep range, and feedback around 20 to 50 percent adds bite. An equal blend makes the notches clearest; fully wet becomes a different tone altogether. These numbers are starting examples for common pads and rhythm material; very sparse or very dense material needs re-testing. An equal blend is a starting example, not a hard rule: dry sound and notches are both audible, so notches are easiest to identify; fully wet leaves only the processed sound, close to another tone. Rate sets sweep speed, depth sets distance, feedback sets edge sharpness; keep the three apart.

## Actionable steps

1. Insert a phaser on an ambient pad, starting with four stages, a low rate and modest feedback.
2. Set rate near 0.1 Hz and hear the notch travel from low to high.
3. Increase stages and feedback gradually, noting how notch count and sharpness change.
4. Switch to rhythmic material, try a higher rate from the starting range and check whether the sweep follows the rhythm.
5. Compare with a flanger: width, speed and the presence of a metallic comb edge.
6. Return to the full section and check whether the stereo image stays stable, recording which material the settings suit.

## What the ear should catch

On an ambient pad, set the rate to 0.1 Hz and hear the notch travel from low to high like moving mist. On a jazz-funk loop, notice whether the hi-hat seems to drift as the sweep passes. Unlike a flanger, it moves wider and slower. That 0.1 Hz is a starting example and should rise for rhythm material. First bypass the effect and remember the dry sound, engage the slow sweep and hear where the first notch begins, then change only feedback to hear the edge sharpen, and finally compare with a flanger for metallic colouring. Check image drift separately, since moving stereo position is not what a phaser is for.

```audiolab
{"type": "instrument", "gm": "Pad 2 (warm)", "synth": "bowed", "phrase": ["C4", "E4", "G4", "B4", "G4", "E4"], "label": "A warm sustained pad", "label_en": "A warm sustained pad", "hint": "先听干声，再想象四级全通缓慢扫过时陷波的位置", "hint_en": "Hear it dry, then picture the notches of four all-pass stages sweeping slowly"}
```

## Troubleshooting

| Symptom | Likely cause | Check | Pass condition |
|---|---|---|---|
| Sounds like a flanger | Stages and feedback near comb-filter settings | Reduce both and compare notch spacing | Sweep is wider and softer with no metallic edge |
| Sweep makes you dizzy | Rate above what the material needs | Return to a low rate suited to pads | Sweep reads as motion, not flutter |
| Notches hard to hear | Wet/dry away from the starting point | Return near an equal blend | Dry sound and notches are both audible |
| Image seems to drift | Flanger judgement applied to a phaser | Check pan controls and left/right correlation alone | Stereo image stays stable |
| One preset for every material | Rate not re-set for the material | Set starting rates for pads and rhythm separately | Settings match the material type |

## Related entries

See also: [[glossary:phase]], [[glossary:modulation]], [[instrument:polysynth]].
:::

---
id: "stereo-and-width"
site: "ai"
cat: "D"
title: "声场与宽度"
title_en: "Stereo Field and Width"
summary: "宽度不等于深度，生成的混响撑开的声场要先过单声道这一关。"
summary_en: "Width is not depth, and a field widened by generated reverb has to survive the mono sum first."
level: standard
tags: ["声场", "宽度", "单声道", "相位"]
tags_en: ["stereo field", "width", "mono", "phase"]
alias: ["立体声", "宽度", "stereo width"]
order: 7
links: ["[[glossary:stereo-technique]]", "[[glossary:panning]]", "[[glossary:phase-check]]"]
instances: []
sources:
  - https://www.ableton.com/en/live-manual/12/live-audio-effect-reference/
  - https://www.ableton.com/en/live-manual/12/audio-clips-tempo-and-warping/
updated: 2027-01-02
example_mode: "references"
example_basis: "声场宽度涉及通道差异、极性与单声道求和，必须对同一音频做受控对照和相位测量；曲库音乐的宽窄听感不能证明某种扩宽算法在目标回放系统上兼容。"
reviewed_on: 2026-11-28
next_review: 2027-05-27
freshness: current
source_level: B
content_type: article
---

::: zh
AI 素材戴耳机时很宽，切到单声道，人声变薄、鼓组塌在中间、铺底少了一半。宽度是生成模型与混响最容易伪造的东西，也是最容易在手机、厨房音箱和俱乐部里消失的东西。本页不借某首成品的宽窄当证据，而是用通道差异、相位测量和固定素材的单声道对照来判断一个声场是否站得住。

## 问题：宽度最容易伪造，也最容易消失

听起来宽，常常只说明左右声道不一样，不说明声音有位置。生成模型习惯把整段铺开，甚至给低频也带上立体声残响；戴上耳机像有空间，两个音箱一并到中间就开始互相抵消。听众说不清哪里不对，只觉得声音薄。宽度问题不是音色问题，而是回放兼容问题：先把单声道做对，再谈宽。判断依据只能是对同一素材的受控测量与试听，不是任何一段现成音乐听起来的宽窄。

## 机制：深度、声像与相位去相关

真实的深度来自到达时间差、早期反射和高频吸收，声音有前后，也有明确位置。声像只负责左右，深度要靠电平与反射，两者不是一回事。伪造的宽度来自左右声道的相位去相关：两耳听是宽的，相加就抵消。低频波长长，左右不一致时抵消最明显，所以 120 Hz 以下通常应该居中，主唱与主奏也宜放在中间。中侧处理要克制：侧声道高频可以略提，中声道低频不要削，否则单声道会失去躯干。左右电平应当对称，主唱偏在一侧时，另一侧要有东西补回来，否则声场会歪。中频是否拥挤、混响尾巴是否铺满立体声，比宽度插件的量更重要。

## 上手操作

1. 备份：先保存原始立体声版本，所有宽度处理都要能回退。
2. 单声道通听：把工程切到单声道听完整首，记下变薄的段落。
3. 逐轨 solo：找出单声道下塌掉的轨，通常是被扩宽的铺底、pad 或带立体声残响的鼓组。
4. 查相位：看相关系数表，长期偏负或跳动的轨先查极性，再查左右延时。
5. 低频归中：把 120 Hz 以下的内容并到中间，检查底鼓与贝斯是否还稳。
6. 重做声像：用真实乐器的左右摆放和电平关系取得宽度，把插件当作补充而不是主力。
7. 中侧微调：只做小幅侧声道高频提升，避免削中声道低频，随时切单声道复核。
8. 跨设备复核：用一只音箱、手机和耳机各听一遍，宽度消失后仍清楚的才是真的。

## 图示：混音决策路径

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 常见故障定位

- 单声道一合就薄：先查左右去相关，把宽度收回，再查极性。
- 低频忽大忽小：120 Hz 以下左右不一致，并到中间重听。
- 宽度插件越强越糟：说明素材本身相位不稳，插件放大了问题；回退并修源头。
- 中侧处理后躯干消失：中声道低频被削太多，恢复并只动侧声道高频。
- 声场向左歪：检查左右电平和主奏位置，给另一侧补真实声部。
- 只在耳机里好：多数手机与蓝牙音箱是单声道或窄立体声，必须用单声道与单只音箱复核。
- 误把生成混响当空间：空间要先在单声道成立，参见[总线处理](../bus-processing-ai/)的顺序。

## 相关条目

进一步对照：[[glossary:stereo-technique]]、[[glossary:panning]]、[[glossary:phase-check]]。
:::

::: en
AI material sounds wide on headphones. Sum it to mono and the vocal thins, the drums collapse to the centre, and half the pad disappears. Width is the easiest thing for a generator or a reverb to fake, and the first thing to vanish on a phone, a kitchen speaker or a club system. This page never uses a finished track's apparent width as evidence; it uses channel differences, phase measurement and a controlled mono comparison on the same material to decide whether a field holds up.

## The problem: width is easy to fake and easy to lose

Sounding wide often means only that the left and right channels differ, not that sounds have a place. Generators tend to spread everything, even putting stereo reverb on the low end; it reads as space on headphones and cancels when the two speakers sum. Listeners cannot name the fault, they just hear a thin sound. Width is a playback-compatibility issue, not a tone issue: get mono right before asking for width. The only evidence is controlled measurement and listening on the same material, never how some existing song happens to sound.

## How it works: depth, pan and decorrelation

Real depth comes from arrival time, early reflections and high-frequency absorption, so sounds have a front-to-back position and a defined place. Panning only places a sound left or right; depth comes from level and reflection. Fake width comes from decorrelating the two channels: wide to the ears, cancelled in the sum. Long wavelengths cancel most easily, which is why everything below 120 Hz usually belongs in the centre, along with the lead vocal and soloist. Keep mid-side work small: a little lift in the side highs is fine, but cutting the mid lows costs the mono sum its body. Left and right levels should be symmetric; if the lead sits to one side, give the other side something to answer. Midrange crowding and reverb tails spread across the stereo field matter more than the amount of width plugin you use.

## Walkthrough

1. Back up: save the original stereo first so every width change can be undone.
2. Listen in mono: switch the project to mono, play the whole piece and note where it thins.
3. Solo tracks: find the parts that collapse, usually widened pads or drums with stereo reverb.
4. Check phase: a correlation meter leaning negative or jumping calls for a polarity check, then a left-right delay check.
5. Centre the lows: fold everything below 120 Hz to the centre and confirm kick and bass still hold.
6. Rebuild panning: get width from real instruments and level relationships, and treat plugins as a supplement.
7. Nudge mid-side: lift only side highs slightly, never cut mid lows, and recheck in mono as you go.
8. Verify across devices: listen on one speaker, a phone and headphones; what stays clear after width is gone is real.

## Diagram: the mixing decision map

```image
{"src":"assets/images/mix-decision-map.svg","alt":"混音决策依次经过增益结构、动态与空间、参考对齐与母带，下方列出响度未对齐、相位冲突和参考不同响度三类错误。","alt_en":"A mixing decision map moves through gain staging, dynamics and space, reference matching and mastering, with three common errors listed.","caption":"自绘示意图：先定位问题，再决定处理。","caption_en":"Original diagram: locate the problem before choosing a processor.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Worked case: a mono collapse

A thirty-second generated pad sounds wide on headphones; in mono the vocal thins and half the drums vanish. Solo the pad: the correlation meter sits negative through the chorus, so the channels were decorrelated; pulling its width back by about thirty percent restores the voice in mono. Check the drums next: the kick carries stereo reverb, so fold everything below 120 Hz to the centre and lower the tail, and the kit stands up again. Finally check left-right levels; the lead leans right, so move an acoustic guitar left to answer it and the field stops leaning.

| Stage | Measurement / action | Result |
|---|---|---|
| Pad solo | Correlation leans negative | Width reduced by thirty percent |
| Kick | Stereo reverb below 120 Hz | Centred, tail lowered |
| Lead | Slightly right | Guitar added on the left |
| Verification | Mono plus one speaker | Voice and drums stable |

If the same processing makes another mix worse in mono, the source is polarity or delay rather than width; go back to the phase meter instead of stacking more plugins.

## Troubleshooting

- Thin in mono: check decorrelation first, pull width back, then check polarity.
- Low end pumping: left and right disagree below 120 Hz; fold to the centre and listen again.
- More width makes it worse: the material is phase-unstable; undo and repair the source.
- Body disappears after mid-side: the mid lows were cut too hard; restore them and touch only side highs.
- The field leans left: check levels and the soloist's position, and add a real part on the other side.
- Good only on headphones: most phones and Bluetooth speakers are mono or narrow stereo, so verify in mono and on one speaker.
- Mistaking generated reverb for space: space must work in mono first; see the order in [bus processing](../bus-processing-ai/).

### Related entries

See also: [[glossary:stereo-technique]], [[glossary:panning]], [[glossary:phase-check]].
:::

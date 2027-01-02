---
id: expander-and-gate
site: prod
cat: A7
title: 扩展器与噪声门
title_en: Expanders and Gates
summary: 阈值以下如何按比率压低，保持与迟滞又解决了什么问题。
summary_en: How downward expansion and gating reduce level below a threshold, and why hold and hysteresis exist.
level: core
tags: [效果器, 动态, 噪声门, 听感]
tags_en: [effects, dynamics, gate, listening]
alias: [扩展器, 噪声门, 门限, 保持时间, expander, gate, noise gate]
links:
  - "[[glossary:compressor]]"
  - "[[glossary:sidechain]]"
  - "[[instrument:drum-kit]]"
instances:
  - groove-000007 | 摇滚鼓循环速度慢，门在镲片尾音上的切断更容易听清
  - groove-000000 | 放克鼓循环间隙短，适合观察保持时间如何防止门抖动
  - groove-000011 | 鼓与贝斯在同一循环里交替，门跟随底鼓开合时对比明显
sources:
  - Giannoulis, Massberg and Reiss, Digital Dynamic Range Compressor Design, JAES 2012.
  - Udo Zölzer, DAFX.
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 为什么会用到它

噪声门不是简单的静音开关。它和扩展器做的是同一件事，在阈值以下把增益压低，压多少、多快，决定了它是在修噪还是毁掉尾音。

把目标先说清：你想去掉的是恒定噪声底、串音，还是击打之间多余的房间声？这三种目标对阈值和释放的要求不同。若噪声底稳定且低于乐器很多，轻度扩展就能把它压下去而几乎不动乐器；若噪声与尾音电平接近，任何门都会同时切掉一部分尾音，这时该先改善录音或走线，而不是靠门。判断时先旁通听一遍，标出哪些声音是你要保留的自然衰减，哪些是从别的声部漏进来的内容；标不清就不要动门，否则很容易把音乐切碎。

## 工作方式

向下扩展按比率继续降低阈值以下的电平，2:1 表示每低 1 dB 再降 2 dB；噪声门把比率推到极限，变成开与关两态。保持时间让门在短促间隙里不关闭，迟滞给开启与关闭设不同阈值，避免抖动。侧链高通可以让低频不反复推开门。

把四个概念连起来看，门的行为就可预测了。比率决定阈值以下的斜率：轻扩展只把低于阈值的部分再压一点，门则几乎完全关掉。range 决定最多压多少，压到 −40 dB 已经接近静音。启动与释放决定门开关的快慢；保持时间让它在短间隙里不急着关，迟滞用两个不同阈值避免信号在阈值附近来回时反复开合。侧链高通滤掉触发路径里的低频，避免底鼓或空调的低频一次次把门推开。这些参数一起工作：只改一个而忽略其余，常常会把问题从一个位置移到另一个位置。文中给出的比例与时间都是起点，不是固定设置。

## 旋钮与耳朵

Range 设到 −40 dB 已接近静音；阈值贴着噪声底上方，启动 1–5 ms、释放 100–500 ms、保持 50–100 ms。门开得太快会有咔哒声，释放太短会把鼓的余音整段切掉。

设置顺序建议这样走：先把 range 设为接近静音的量，再找阈值。阈值从低往高调，直到击打之间稳定的噪声刚好被压下去，而乐器的自然尾音还没被切到；这一步要用耳朵，不要只看表。启动决定第一瞬间的开门速度：太快会在签名边缘产生咔哒声，太慢会吃掉起音。释放决定尾音能留多久：太短会把军鼓或镲片的余音整段切掉，太长会让噪声在间隙里一直开着。保持时间给短间隙留余地，迟滞让阈值附近不再抖动。侧链高通在鼓房间麦克风上尤其有用，能把低频能量排除在触发之外。所有数值是起点，最终按素材在旁通之间调出来。

## 耳朵要抓的点

在鼓房间麦克风上听门，先听到镲片尾音被整段收掉，再把保持加长，尾音会恢复一点自然。贝斯与鼓同录时，门会跟着底鼓开合。

对照时循环同一段：第一遍旁通，记住尾音自然衰减的长度；第二遍开门，听尾音是否在某一点突然消失；第三遍只加长保持，看尾音能否回到接近原来的长度。若在击打之间听到忽开忽关的抖动，说明阈值太贴近噪声或迟滞不够。若贝斯与鼓同录时门跟着底鼓开合，先查侧链高通是否已经滤掉低频，再查阈值。下面这段贝斯素材提供带尾音的参照，它不含门处理，也不能替你判断触发点；要核查必须在自己的音频上施加实际门处理并做旁通。

```audiolab
{"type":"instrument","gm":"Synth Bass 1","synth":"plucked","phrase":["E2","G2","A2","E3"],"label":"带尾音的贝斯","label_en":"Bass with tails","hint":"先听干声，再想门会在哪个位置切断","hint_en":"Hear it dry, then decide where a gate would cut"}
```

## 容易弄错的

以为门能无痕去噪，其实间隙里的环境声会突然消失；把门与压缩器当成相反的两件事，方向相反，却可能共用同一个检测器；忽略保持时间。

再补三条。第一，门改变的是增益而非录音内容，噪声与尾音电平接近时不可能只去掉其中之一，强行处理只会留下突兀的开关声。第二，门与压缩器方向相反但结构相近，某些实现共用检测与增益级，所以"一个上一个下"的说法过于简单，关键看检测器听什么、阈值设在哪。第三，保持时间不是可选装饰：短间隙里没有它，门会频繁开关，听起来像抖动。还有一个常见失误：把阈值设得过低，以为更安全，结果门几乎不动，噪声依旧；阈值要按噪声底和尾音的实际电平找，不能凭偏好。

```image
{"src":"assets/images/prod-expander-and-gate.svg","alt":"扩展器与噪声门的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Expanders and Gates: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

第一步，旁通听一遍，标出要保留的自然尾音与要去掉的噪声或串音，判断两者电平是否分得开。第二步，把 range 设到接近静音的量，作为起点。第三步，阈值从低往高调，直到间隙噪声被压住而尾音还没有被切。第四步，调启动：从毫秒级起点开始，避免咔哒声与起音损失。第五步，调释放：确保尾音能自然衰减完再关，不在中途截断。第六步，加入保持时间覆盖短间隙，并用迟滞避免阈值附近抖动；若低频反复触发，启用侧链高通。第七步，在鼓房间与贝斯同录的素材上分别做旁通对照，循环同一段落确认噪声被压、尾音仍在，再记录参数。

## 常见故障定位

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 镲片尾音整段消失 | 释放与保持时间 | 关得太早 | 延长释放或保持，重听同一段 |
| 间隙里环境声突然不见 | 阈值与 range | 门动作过深 | 减小 range 或抬高阈值 |
| 门频繁开合抖动 | 迟滞与阈值 | 阈值贴近噪声底 | 加大迟滞或抬高阈值 |
| 起音出现咔哒声 | 启动时间 | 开门太快 | 延长启动到毫秒级起点再试 |
| 底鼓反复推开门 | 侧链高通 | 低频进入触发路径 | 启用高通滤掉触发低频 |
| 噪声几乎没被压住 | 阈值位置 | 阈值设得过低 | 按噪声底重新找阈值 |
| 贝斯尾音被切碎 | 目标声与噪声电平接近 | 门无法区分两者 | 改善录音或串音，别靠门 |
| 处理前后差异说不清 | 对照方法 | 未循环同一段落 | 固定段落做旁通比较并记录参数 |

排查顺序建议固定为：目标是否可分、range、阈值、启动、释放、保持与迟滞、侧链高通。先在旁通下标出要保的尾音，再逐项引入处理。

## 相关条目

进一步对照：[[glossary:compressor]]、[[glossary:sidechain]]、[[instrument:drum-kit]]。
:::

::: en
```image
{"src":"assets/images/prod-expander-and-gate-en.svg","alt":"扩展器与噪声门的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Expanders and Gates: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Why reach for it

A gate is not a mute switch. It and the expander do one job, lowering gain below a threshold, and how far and how fast decide whether it cleans noise or ruins tails.

State the goal first: do you want to remove a steady noise floor, spill, or excess room sound between hits? Each asks for a different threshold and release. If the floor is stable and far below the instrument, gentle expansion can push it down while barely touching the part. If the noise is close in level to the tail, any gate will cut some of the tail too, and the fix belongs in recording or routing rather than in a gate. Bypass and listen first, marking which sounds are natural decay you must keep and which come from another part; until that is clear, do not touch the gate or you will cut the music into pieces.

## The working principle

Downward expansion keeps reducing level below the threshold by a ratio; at 2 to 1 every 1 dB lower becomes 2 dB lower. A gate pushes the ratio to its limit and becomes a two-state switch. Hold keeps it open through short gaps, and hysteresis sets different open and close thresholds to stop chatter. A high-pass in the sidechain keeps bass from reopening it.

The four ideas connect into a predictable model. Ratio sets the slope below the threshold: gentle expansion pushes it down a little, while a gate nearly closes it. Range sets the maximum reduction, and minus 40 dB is already close to silence. Attack and release set how quickly the gate moves; hold keeps it open through brief gaps, and hysteresis uses two thresholds to stop repeated switching when the signal hovers near one. A sidechain high-pass removes low frequencies from the trigger path so a kick or an air handler does not keep reopening the gate. These controls work together: changing one while ignoring the rest usually moves the problem somewhere else. The figures here are starting points, not fixed settings.

## Knobs and ears

A range of minus 40 dB is already near silence. Put the threshold just above the noise floor, with attack 1 to 5 ms, release 100 to 500 ms and hold 50 to 100 ms. Too fast an attack clicks; too short a release chops the decay of a drum.

A useful order: set range near silence first, then find the threshold. Move the threshold up from low until the steady noise between hits is pushed down while the natural tail is still intact; do this by ear, not from the meter. Attack controls how fast the gate opens on the first instant: too fast produces a click at the edge of a note, too slow eats the attack. Release controls how much tail remains before closing: too short chops a snare or cymbal decay, too long leaves the gate open through the gaps. Hold covers short gaps, and hysteresis stops chatter near the threshold. A sidechain high-pass is especially useful on drum room microphones because it keeps low-frequency energy out of the trigger. All figures are starting points; find the trigger point by ear against bypass.

## What the ear should catch

Gate a drum room microphone and hear the cymbal tail vanish all at once, then lengthen hold and hear some of it return. With bass and drums recorded together, the gate opens and closes with the kick.

Loop the same passage three times: bypassed, noting the natural decay; gated, listening for where the tail suddenly stops; then with hold lengthened, checking whether the tail returns close to its original length. If you hear chattering between hits, the threshold is too near the noise or hysteresis is too small. If a bass and drum recording makes the gate follow the kick, check the sidechain high-pass before raising the threshold further. The bass figure below supplies a tail reference with no gate processing and cannot choose a trigger point for you; to check, apply a real gate to your own audio and bypass it.

```audiolab
{"type": "instrument", "gm": "Synth Bass 1", "synth": "plucked", "phrase": ["E2", "G2", "A2", "E3"], "label": "Bass with tails", "label_en": "Bass with tails", "hint": "先听干声，再想门会在哪个位置切断", "hint_en": "Hear it dry, then decide where a gate would cut"}
```

## Actionable steps

First, listen bypassed and mark the natural tail you must keep and the noise or spill you want removed, judging whether their levels are separable. Second, set range near silence as a starting point. Third, bring the threshold up from low until the noise between hits is pushed down and the tail is still intact. Fourth, set attack from a millisecond starting point, avoiding clicks and lost attacks. Fifth, set release so the tail can decay fully before the gate closes rather than being chopped. Sixth, add hold to cover short gaps and use hysteresis to stop chatter; enable a sidechain high-pass if low frequencies keep triggering it. Seventh, compare bypassed and processed versions on drum room and bass-and-drum material, looping the same passage to confirm the noise is down and the tail remains, then record the settings.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Cymbal tail vanishes entirely | Release and hold | Gate closes too early | Lengthen release or hold and re-listen |
| Room tone disappears in gaps | Threshold and range | Gate acts too deeply | Reduce range or raise the threshold |
| Gate chatters | Hysteresis and threshold | Threshold sits near the noise floor | Increase hysteresis or raise the threshold |
| Click at the note's start | Attack time | Gate opens too fast | Lengthen attack from a millisecond starting point |
| Kick keeps reopening the gate | Sidechain high-pass | Low frequencies in the trigger path | Enable a high-pass on the trigger |
| Noise barely reduced | Threshold position | Threshold set too low | Find the threshold from the noise floor again |
| Bass tail chopped up | Tail and noise levels close | Gate cannot tell them apart | Improve recording or spill; do not rely on the gate |
| Difference hard to describe | Comparison method | Same passage not looped | Loop one passage bypassed and processed, noting settings |

Keep the order fixed: whether the goal is separable, range, threshold, attack, release, hold and hysteresis, sidechain high-pass. Mark the tail to preserve in bypass before adding processing.

## Exercises and acceptance

Exercise one: find where a drum room microphone's tail is cut. You pass when you can identify the tail change across bypass, gated and extended-hold versions and cite the loop of one passage.

Exercise two: create a chattering gate and fix it with hysteresis. You pass when you can explain why chatter happens near the threshold and what hysteresis changes.

Exercise three: make a kick repeatedly trigger a gate on bass and correct it with a sidechain high-pass. You pass when you can explain that the high-pass filters the trigger path, not the audio output.

Exercise four: decide whether a passage suits a gate at all. You pass when you can say whether noise and tail levels are separable and what to change when they are not.

After these, you should treat a gate as a tool with a cost rather than one-click denoising. If not, return to bypass and remark the tail you need to keep.

## Related entries

See also: [[glossary:compressor]], [[glossary:sidechain]], [[instrument:drum-kit]].
:::

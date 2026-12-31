---
id: flanger
site: prod
cat: A7
title: 镶边
title_en: Flanging
summary: 短延迟与反馈如何扫出一排梳状陷波，听感像喷气机掠过。
summary_en: How a short delay and feedback sweep a comb of notches, heard as a jet passing overhead.
level: core
tags: [效果器, 调制, 镶边, 梳状滤波]
tags_en: [effects, modulation, flanger, comb filtering]
alias: [镶边, 法兰, 梳状滤波, flanger, flange]
links:
  - "[[glossary:comb-filtering]]"
  - "[[glossary:modulation]]"
  - "[[instrument:electric-guitar]]"
instances:
  - groove-000000 | 放克鼓循环的闭镲短促，镶边扫过时金属色最容易被抓住
  - oga-000057 | 太空题材的铺底长音多，缓慢扫动会形成连续的呼啸
  - mutopia-000005 | 古典吉他分解和弦颗粒清楚，梳状陷波经过时音色会变空
sources:
  - Udo Zölzer, DAFX.
  - Curtis Roads, The Computer Music Tutorial, delay and comb filtering sections.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能分辨延迟、合唱与混响的大致听感，能在插件里找到延迟时间、LFO 速率、深度与反馈，也知道单声道合并可能暴露相位问题。不需要推导梳状滤波的公式，但要理解两个相同信号相加会相互干涉。读完你应该能回答四件事：镶边为什么来自很短的延迟；陷波间隔与延迟时间有什么关系；反馈为什么会让效果更尖；为什么总线上的镶边必须做单声道检查。更重要的是，你要能在闭镲与长音上做出"陷波扫过"的可核查对照，而不是把镶边与合唱混为一谈。文中的时间、速率与反馈是起点，实际听感要按素材调整。

## 要解决的事

镶边听起来像一束声音在中频扫过，带一点喷气机的呼啸。它来自一个很短的延迟，而不是混响或合唱。

先确认你想找的听感是什么：音色的中频像被一只手来回抹过，扫动的瞬间有一排频率被依次削掉，留下金属般的呼啸与轻微的空感。它不是空间感，也不是几个略微失谐的副本叠在一起。把它归错类，参数就会往错的方向调：想用混响参数调出镶边只会得到尾音，想用合唱参数调出镶边则会得到更宽但更软的运动。把"短延迟加扫动"这条立住，后面的旋钮就有意义了。

## 声音是怎么来的

输入与延迟 0.5–10 ms 的信号相加，产生梳状滤波，陷波间隔等于延迟时间的倒数。LFO 让延迟时间缓慢变化，陷波就上下扫动。反馈把输出送回延迟线，让陷波更深、更尖；有的电路让左右声道反向扫动，宽度更大。延迟长到 20 ms 以上、且不加深反馈时，听感更接近合唱。

把链条拆开：输入被复制一份，延迟一段很短的时间后与原信号相加，两个版本在某些频率上相消、在另一些上相加，于是频谱出现一排有规律的凹陷，像梳子。延迟越短，凹陷之间的间隔越宽；这个间隔由延迟时间决定，文中给出的 0.5–10 ms 是起点范围，不是唯一可用的窗口。LFO 让延迟时间慢慢变化，凹陷就沿频率上下扫，形成典型的呼啸。反馈把一部分输出送回延迟线，凹陷更深更尖，也更容易出现哨音。左右声道反向扫动能制造宽度，但代价是单声道合并时的抵消。延迟一旦长到 20 ms 以上且不加深反馈，两个副本不再紧密干涉，听感就滑向合唱。这些数值帮助理解机制，不保证某个插件的预设就是这种结果。

## 旋钮与耳朵

rate 0.1–2 Hz 适合缓慢扫过整段；depth 决定扫动范围；feedback 超过 60% 会明显啸叫。干湿各半最容易听出梳状结构。放在鼓组上，镲片会先出现金属色的扫动；放在持续和弦上，扫动更连贯。

这些是起点，不是刻在旋钮上的标准。rate 在 0.1–2 Hz 的起点区间，慢速适合整段铺陈，快速更像效果音；depth 决定延迟被推动的范围，范围越大扫过的频率越多，也越容易搅乱音高感。feedback 推到 60% 以上，凹陷会尖到像哨声，此时先确认这是不是你要的，再决定是否退回。干湿各半最便于听出梳状结构：全湿时凹陷被填满，全干时没有效果，中间位置最容易辨认。素材也影响判断：鼓组上镲片先带金属色，因为它的宽频能量让凹陷清晰；持续和弦上扫动更连贯，因为频率成分稳定、凹陷移动更容易被跟随。每次只改一个旋钮，并在旁通之间做电平匹配。

## 耳朵要抓的点

先听放克鼓循环的闭镲，打开镶边后注意每一击的尾音是否被拉出一条移动的金属带。再把反馈从 20% 推到 70%，听陷波变尖。最后做单声道检查，左右反相设置可能让中央声部变薄。

按这个顺序练：先在闭镲上确认每一下的尾音长度，再打开镶边听尾音是否被拉出一条移动的金属带；若听不出，把干湿比拉向各半，并放慢 LFO。然后只推反馈，从 20% 的起点到 70% 的起点，听凹陷从柔和变尖、再变哨。最后切到单声道：若中央声部突然变薄，说明宽度来自左右反相，而不是真实的声场信息。下面这段吉他素材适合听干声与想象扫动，但它没有效果链开关，也不能替你做单声道检查；这些对照要在实际效果器上完成。

```audiolab
{"type":"instrument","gm":"Electric Guitar (clean)","synth":"plucked","phrase":["E3","B3","E4","G4","B4","G4","E4"],"label":"清音吉他的和弦","label_en":"Clean guitar chords","hint":"先听干声，再想象短延迟扫过时那一排移动的陷波","hint_en":"Hear it dry, then picture the moving notches of a short delay sweep"}
```

## 容易弄错的

把镶边与合唱混为一谈；以为反馈越大越好；在总线上加镶边却不检查单声道兼容。

三条对应三个盲点。第一，镶边是短延迟的紧密干涉，合唱是较长延迟加轻微失谐的松散叠加，前者有一排明显的凹陷，后者更像加宽与合唱感；把两者当同一个效果，会调出既不尖也不宽的中间态。第二，反馈提高会加深并锐化凹陷，过量则变成哨音并可能自激，并不是越大越好。第三，宽度若来自左右反相扫动，单声道合并时会互相抵消，中央声部变薄；总线上的镶边尤其要在单声道下检查。还有一个失误：不匹配电平就旁通比较，把更响的湿声当成更强烈的效果；先匹配再判断。

```image
{"src":"assets/images/prod-flanger.svg","alt":"镶边的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Flanging: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，选一段含宽频能量的素材，例如闭镲或分解和弦，先旁通听清原始音色。第二步，把干湿比放在各半的起点，延迟时间放在 0.5–10 ms 的起点区间，确认能听到凹陷的存在。第三步，设置 LFO：速率从 0.1–2 Hz 的起点区间试，深度从小到大，让扫动覆盖你要的频率范围。第四步，只调反馈，从 20% 的起点往上推，记录凹陷变尖与出现哨音的位置，再退回可用范围。第五步，在鼓与持续和弦两类素材上各听一次，确认扫动在短音与长音上都能成立。第六步，若使用立体声反向扫动，切到单声道检查中央是否变薄，并据此决定宽度方式。第七步，匹配电平做旁通比较，记录速率、深度与反馈，确认效果来自梳状扫动而不是响度变化。

## 具体案例

库里的三条都是适合听梳状扫动的素材，不含镶边处理对照，所以要拿它们当可渲染的起点，在自己的系统里施加实际效果。

第一个场景对应放克鼓循环那条：闭镲短促，金属色最容易被抓住。做法是把循环渲染成音频，在干湿各半的起点下打开镶边，听每一击尾音是否被拉出移动金属带；若听不出，放慢速率并检查素材是否含足够高频。

第二个场景对应太空题材铺底那条：长音多，缓慢扫动会形成连续呼啸。做法是把速率放在 0.1–2 Hz 的起点区间，分别试快与慢两版，听呼啸是连续掠过还是间断跳动；再只推反馈，确认哨音出现的位置。

第三个场景对应古典吉他分解和弦那条：颗粒清楚，梳状陷波经过时音色会变空。做法是在单音与分解和弦之间切换，比较凹陷扫过时是音色变化还是音高感被搅乱；若和弦明显变空，降低深度或反馈再试。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 听不出扫动 | 干湿比与素材 | 全湿或高频不足 | 回到干湿各半，换含宽频的素材 |
| 出现哨音或自激 | 反馈量 | 反馈推得过高 | 从 20% 起点退回可用范围 |
| 像合唱而不像镶边 | 延迟时间 | 延迟过长 | 回到 0.5–10 ms 起点区间 |
| 扫动抖动不连续 | LFO 速率 | 速率过快 | 降到 0.1–2 Hz 起点区间重听 |
| 单声道下中央变薄 | 左右反相 | 宽度靠反相制造 | 改用非反相方式或减少深度 |
| 音高感被搅乱 | 深度 | 扫动范围过大 | 降低深度，只扫目标频段 |
| 镲片金属色过刺 | 高频能量与反馈 | 凹陷太尖 | 降低反馈或减轻高频量 |
| 效果好像只是更响 | 电平匹配 | 未匹配湿干电平 | 匹配输出后重做旁通 |

排查顺序建议固定为：素材是否有宽频能量、干湿比、延迟时间、速率与深度、反馈、单声道检查、电平匹配。先在闭镲上确认凹陷存在，再谈参数美化。

## 练习与验收标准

练习一：在闭镲上找出凹陷扫过的位置。验收标准是你能否在旁通与效果版之间指出那一瞬的金属带，并说明判断来自尾音而不是整体响度。

练习二：把反馈从 20% 推到 70% 的起点区间。验收标准是你能否说出凹陷从柔和变尖、再变哨的分界，并给出退回后的可用位置。

练习三：在长音上比较快与慢两种速率。验收标准是你能否区分连续呼啸与间断跳动，并说明速率如何影响扫过整段的方式。

练习四：开启立体声反向扫动后切单声道。验收标准是你能否说明中央变薄的原因，并给出不使用反相的替代做法。

完成这些后，你应该能把镶边当作可控的梳状扫动，而不是一个预设名字。做不到时，回到干湿各半与闭镲素材重新确认凹陷。

## 相关条目

进一步对照：[[glossary:comb-filtering]]、[[glossary:modulation]]、[[instrument:electric-guitar]]。
:::

::: en

```image
{"src":"assets/images/prod-flanger-en.svg","alt":"镶边的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Flanging: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

This assumes you can roughly tell delay, chorus and reverb apart, find delay time, LFO rate, depth and feedback controls on a plug-in, and know that mono summing can expose phase problems. You do not need comb-filter formulas first, but you should understand that summing a signal with a copy causes interference. By the end you should answer four questions: why flanging comes from a very short delay; how notch spacing relates to delay time; why feedback sharpens the effect; and why a flanged bus needs a mono check. More importantly, you should make a checkable comparison of notches sweeping across closed hats and sustained tones instead of confusing flanging with chorus. The times, rates and feedback values here are starting points; adjust the sound to the material.

## The problem to solve

Flanging sounds like a band of tone sweeping through the midrange with a jet-like whistle. It comes from a very short delay, not from reverb or chorus.

First identify the sound you are after: the midrange seems to be wiped back and forth by a hand, a row of frequencies is removed in turn during the sweep, leaving a metallic whistle and a slight hollowness. It is not a sense of space, nor a stack of slightly detuned copies. Misclassifying it sends the controls the wrong way: reverb parameters produce a tail, while chorus parameters produce a wider but softer motion. Establish that short delay plus sweep is the mechanism and the knobs start to make sense.

## Where the sound comes from

The input is summed with a copy delayed by 0.5 to 10 ms, creating comb filtering. Notch spacing equals the reciprocal of the delay time. An LFO moves the delay slowly, so the notches sweep. Feedback deepens and sharpens them; some circuits sweep the channels in opposite directions for width. Past about 20 ms with low feedback, the effect leans toward chorus.

Take the chain apart. The input is copied, delayed a very short time and added to the original; the two versions cancel at some frequencies and add at others, producing a regular row of dips like a comb. The shorter the delay, the wider the spacing between dips; the spacing follows the delay time, and the 0.5 to 10 ms range here is a starting window, not the only usable one. An LFO moves the delay slowly so the dips sweep up and down, creating the whistle. Feedback returns some output to the delay line, deepening and sharpening the dips and making whistling more likely. Opposite-direction channel sweeps create width at the cost of cancellation when summed to mono. Once the delay extends past about 20 ms without deep feedback, the copies no longer interfere tightly and the sound slides toward chorus. These figures aid understanding; they do not guarantee what a given preset does.

## Knobs and ears

A rate of 0.1 to 2 Hz suits a slow sweep across a section. Depth sets its range, and feedback above 60 percent whistles. An equal blend makes the comb clearest. On drums, cymbals take on a metallic sweep first; on sustained chords the motion is smoother.

These are starting points, not numbers carved into the control. A rate in the 0.1 to 2 Hz starting range: slow suits a whole section, fast feels more like an effect sound. Depth sets how far the delay moves; a larger range sweeps more frequencies and can disturb pitch sense. Feedback above 60 percent makes dips sharp enough to whistle, so decide whether that is wanted before committing. An equal dry and wet blend makes the comb easiest to hear: fully wet fills in the dips, fully dry removes the effect, and the middle position reveals it. Material matters too: cymbals show the metallic sweep first because their broadband energy makes the dips clear, while sustained chords move more smoothly because their frequency content is steady. Change one knob at a time and level-match around bypass.

## What the ear should catch

Play the closed hats of a funk loop, engage the flanger and hear whether each tail is pulled into a moving metallic band. Push feedback from 20 to 70 percent and listen to the notches sharpen. Then check in mono, because an inverted stereo setting can thin the centre.

Practise in this order: note the length of each closed-hat tail, engage flanging and listen for a moving metallic band on the tail; if it is not obvious, move the blend toward equal and slow the LFO. Then change only feedback, moving from a 20 percent starting point to a 70 percent one, hearing dips go from soft to sharp to whistling. Finally switch to mono: if the centre thins, the width came from channel inversion rather than real spatial information. The guitar figure below suits hearing dry sound and imagining the sweep, but it has no effect-chain switch and cannot do a mono check for you; do those comparisons on a real effect.

```audiolab
{"type": "instrument", "gm": "Electric Guitar (clean)", "synth": "plucked", "phrase": ["E3", "B3", "E4", "G4", "B4", "G4", "E4"], "label": "Clean guitar chords", "label_en": "Clean guitar chords", "hint": "先听干声，再想象短延迟扫过时那一排移动的陷波", "hint_en": "Hear it dry, then picture the moving notches of a short delay sweep"}
```

## Easy to get wrong

That flanging and chorus are the same effect; that more feedback is always better; that a flanged bus needs no mono check.

Each mistake hides a blind spot. Flanging is tight interference from a short delay, while chorus is a looser stacking of longer delays with slight detuning; the former has a clear row of dips, the latter a sense of width and blend. Confusing them produces a middle state that is neither sharp nor wide. More feedback deepens and sharpens dips, but excess turns into a whistle and possible self-oscillation, so more is not automatically better. Width from opposite-direction channel sweeps cancels in mono and thins the centre, which matters most on a bus. One more error: comparing bypass without matching level, so a louder wet signal seems stronger; match first, then judge.

## Executable steps

First, pick broadband material such as closed hats or arpeggios and listen bypassed to the original tone. Second, set the blend around equal and delay time in the 0.5 to 10 ms starting range, confirming that dips are audible. Third, set the LFO: try rate in the 0.1 to 2 Hz starting range and grow depth until the sweep covers the range you want. Fourth, change only feedback, moving up from a 20 percent starting point and noting where dips sharpen and where whistling appears, then retreat to a usable range. Fifth, listen on both drums and sustained chords to confirm the sweep works on short and long sounds. Sixth, if using opposite-direction stereo sweeps, check mono for a thinner centre and choose the width method accordingly. Seventh, level-match and bypass, recording rate, depth and feedback to confirm the effect came from comb sweeping rather than loudness.

## Concrete cases

The three library entries suit listening for comb sweeps and contain no flanging comparisons, so use them as renderable starting points and apply a real effect on your own system.

For the funk loop: the closed hats are short and the metallic colour easy to catch. Render the loop, engage flanging around an equal blend and listen for a moving metallic band on each tail; if it is not audible, slow the rate and check that the material has enough highs.

For the space-themed bed: long tones make a slow sweep into a continuous whistle. Try rate in the 0.1 to 2 Hz starting range with fast and slow versions, hearing whether the whistle sweeps continuously or jumps; then push feedback alone and note where it turns into a whistle.

For the classical guitar arpeggios: clear notes make a passing notch hollow out the tone. Switch between single notes and arpeggios and compare whether the sweep changes timbre or disturbs pitch sense; if the chords turn hollow, reduce depth or feedback.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| No sweep audible | Blend and material | Fully wet or not enough highs | Return to equal blend and use broader material |
| Whistling or self-oscillation | Feedback amount | Feedback pushed too high | Back off from the 20 percent starting range |
| Sounds like chorus, not flanging | Delay time | Delay too long | Return to the 0.5 to 10 ms starting range |
| Choppy sweep | LFO rate | Rate too fast | Drop into the 0.1 to 2 Hz starting range |
| Centre thins in mono | Channel inversion | Width built from inverted sweeps | Use a non-inverted method or reduce depth |
| Pitch sense disturbed | Depth | Sweep range too wide | Reduce depth and sweep a narrower region |
| Cymbals too metallic | High-frequency energy and feedback | Dips too sharp | Lower feedback or ease the highs |
| Effect only seems louder | Level matching | Wet and dry not matched | Match output and redo bypass |

Keep the order fixed: broadband energy in the material, blend, delay time, rate and depth, feedback, mono check, level matching. Confirm the dips exist on closed hats before beautifying parameters.

## Exercises and acceptance

Exercise one: find the moment a notch sweeps across closed hats. You pass when you can point to the metallic band between bypass and processed versions and cite the tail rather than overall loudness.

Exercise two: push feedback from a 20 percent to a 70 percent starting point. You pass when you can describe where dips move from soft to sharp to whistling and name a usable position after retreating.

Exercise three: compare fast and slow rates on a long tone. You pass when you can distinguish a continuous whistle from a jumping one and explain how rate changes the sweep across a section.

Exercise four: enable opposite-direction stereo sweeps and check mono. You pass when you can explain why the centre thins and give a non-inverted alternative.

After these, you should treat flanging as a controllable comb sweep rather than a preset name. If not, return to equal blend and closed hats to confirm the dips.

## Related entries

See also: [[glossary:comb-filtering]], [[glossary:modulation]], [[instrument:electric-guitar]].
:::

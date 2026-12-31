---
id: filter-types
site: prod
cat: A7
title: 滤波器的四种响应
title_en: Four Filter Responses
summary: 低通、高通、带通与陷波各让哪一段通过，斜率与 Q 如何改变听感。
summary_en: What low-pass, high-pass, band-pass and notch filters pass, and how slope and Q change what you hear.
level: core
tags: [效果器, 滤波器, 频率, 合成]
tags_en: [effects, filter, frequency, synthesis]
alias: [滤波器, 低通, 高通, 带通, 陷波, filter, low-pass, high-pass]
links:
  - "[[glossary:eq]]"
  - "[[instrument:organ]]"
  - "[[glossary:automation]]"
instances:
  - oga-000009 | 持续铺底的音符素材，可另渲染后施加实际滤波 | Sustained-note material for separate rendering and actual filtering
  - mutopia-001412 | 钢琴与弦乐的声部参照，没有扫动高通的对照版本 | Piano-and-string parts without a high-pass sweep comparison
  - groove-000010 | 鼓组编制参照，不能用原始 MIDI 代替滤波频响测量 | Drum instrumentation reference, not a substitute for filter-response measurement
sources:
  - "https://docs.scipy.org/doc/scipy/reference/signal.html"
  - Udo Zölzer, DAFX.
  - Sound On Sound, synthesizer filter primer.
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能听出声音变暗、变薄或只剩某一段频率，知道截止频率、斜率与 Q 大概指什么，也能在插件或合成器里找到这些旋钮。不需要推导传递函数，但要区分"削掉某一端"和"只留中间一段"。读完你应该能回答四件事：四种响应各自让哪一段通过；斜率与共振怎样改变听感；为什么高通抬得越高不等于越干净；为什么音符演示不能代替频响测量。更重要的是，你要能在宽频素材上做扫频对照，说出每一处变化发生在哪一端。文中的频率、斜率与 Q 值是起点，具体结果要按素材验证。

## 这件事难在哪

低通、高通、带通、陷波常被当成 EQ 的四种曲线，其实它们回答的是另一个问题，让哪一段通过。斜率与共振才是听感的主要来源。

EQ 通常是在已有频谱上做局部增减，滤波器则是决定允许哪一段通过，其余被逐步压低。两者在界面上长得像，目标却不同。难的地方在于：同样的截止频率，斜率不同，听感可以差很多；同样带通，Q 不同，可以从柔和变成电话音。把滤波器当成几条固定 EQ 曲线，会让你在调不出想要的结果时只换预设，而不是去看斜率与 Q。判断时先问"我要留哪一段、削哪一段"，再去选响应类型。

## 工作方式

低通、高通、带通和陷波分别保留低频、高频、中间频带或削弱一段频带。常见滤波器每增加一阶，远离过渡带的渐近斜率约增加 6 dB/倍频程；具体截止点定义和响应依类型而定，不能一律当作 −3 dB。Q 可表示共振或带宽的关系，但高 Q 是否自激取决于滤波器的电路或算法设计。

四种响应可以这样记：低通让截止点以下通过，高通让以上通过，带通只留中间一段，陷波只削掉很窄的一段。每增加一阶，过渡带之外的渐近斜率约增加 6 dB/倍频程，这是常见设计的起点，不是所有实现的精确承诺；截止点的定义也随类型变化，不能把每个截止都当作 −3 dB 点。Q 描述了共振或带宽：带通的 Q 越高，通过的频带越窄；陷波的 Q 越高，削掉的那条线越细。高 Q 是否会自激取决于电路或算法是否支持，不能把“高 Q 一定啸叫”当成规律。低通的声音变化最直观：斜率更陡时，过渡带附近衰减更快，相位与瞬态的代价也更明显；斜率较缓时听起来自然，但会漏进更多高频。理解这些，预设就只是起点。

## 旋钮与耳朵

24 dB 低通扫到 200 Hz 以下，鼓会失去敲击的实体；12 dB 更自然，但漏掉的高频更多。高通放在 80–120 Hz 能清掉隆隆声，再往上男声开始变薄。带通 Q 在 2–6 时像电话，陷波 Q 过 10 只咬住一条线，适合削掉共振或啸叫。

这些频率与 Q 是起点，不是通用阈值。把 24 dB 低通扫到 200 Hz 以下，鼓的敲击实体先消失，因为构成实体感的中低频被挡住；换成 12 dB，同样的截止听起来更自然，但高频漏得更多。高通放在 80–120 Hz 的起点区间，能清掉隆隆声而基本不伤低频乐器；继续往上推，男声的厚度先被拿掉。带通 Q 在 2–6 的起点区间会产生电话音，适合刻意做旧或窄频效果；陷波 Q 超过 10 时只咬住一条细线，适合定点削掉共振或啸叫，但 Q 太高时容易随音高移动而漏掉目标。每改一个参数都要扫过整个频段，而不是只听旋钮停在某个数字时的那一秒。

## 耳朵要抓的点

用含宽频能量的声音扫动截止频率：提高高通截止会先削掉低频，降低低通截止会先削掉高频。想处理高频嘶声，应试低通或有针对性的高频衰减，而不是把高通截止不断抬高。原有音符演示可听滤波音色变化，但不能代替显示频响曲线的测量。

练习要按"哪一端先消失"来听。用含宽频能量的素材扫高通，先听到低频退场，声音变薄；扫低通，先听到高频退场，声音变暗。想处理高频嘶声时，用低通或针对性的高频衰减才对路；把高通截止不断抬高只会削掉低频，嘶声还在。带通与陷波则要用扫频找中心：把陷波扫过啸叫点，听那条细线是否刚好咬住问题，而不是凭名字选预设。下面这段持续音适合熟悉滤波前后的音色，但它没有低通扫频控件，也不能显示频响曲线；真正核查响应要在实际滤波器上做扫频并配合测量。

```audiolab
{"type":"instrument","gm":"Synth Strings 1","synth":"bowed","phrase":["A3","C4","E4","A4"],"label":"持续音色参照","label_en":"Sustained timbre reference","hint":"先熟悉这段持续音的频谱感受；此播放器没有低通扫频控件，滤波对照应在实际滤波器上完成。","hint_en":"Become familiar with this sustained sound. This player has no low-pass sweep control; perform filtering comparisons with an actual filter."}
```

## 容易弄错的

把滤波器等同于 EQ；以为斜率越陡越干净，其实相位与瞬态要付代价；把共振当成温暖。

再补三条。第一，滤波器的目标是选择通过范围，不只是美化某段频率；把四种响应当成四条 EQ 曲线，会在需要只留窄带时选错工具。第二，斜率越陡并不一定越干净：陡峭的过渡带来更明显的相位与瞬态改变，在鼓与瞬态密集的素材上容易听出副作用。第三，共振不等于温暖：高 Q 的峰会强调某个频率并可能自激，温暖更多来自轻微饱和与频谱平衡，不是把共振推高。还有一个常见失误：把截止点一律理解成 −3 dB，实际定义依类型而变；做精确对照时要看实际响应，不要只看旋钮数字。

```image
{"src":"assets/images/prod-filter-types.svg","alt":"滤波器的四种响应的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Four Filter Responses: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，用宽频素材确认问题发生在哪一端，或是否只集中在某条窄线。第二步，按目标选响应：削低频用高通，削高频用低通，只留中间用带通，只削一条线用陷波。第三步，从起点频率开始扫动截止或中心，边扫边听哪一端先变化，找到与目标最接近的位置。第四步，选斜率：从 12 dB 或 24 dB 的起点试，比较自然度与漏掉的频率，同时留意瞬态与相位代价。第五步，调 Q：带通从 2–6 的起点试宽度，陷波从较窄的 Q 起试，确认咬住目标而不是一片。第六步，做旁通与电平匹配对照，听目标问题是否真的消失，而不是整体变小。第七步，在整段与全混音里复核，并把截止、斜率与 Q 记录下来，供下一轮对照。

## 具体案例

库里的三条都是素材参照，不含滤波频响对照，所以要拿它们当可渲染的材料，在自己的系统里施加真实滤波。

第一个场景对应持续铺底那条：它适合渲染后施加实际滤波。做法是用低通在 12 dB 与 24 dB 起点各扫一次，记录高频开始退场的位置，并比较哪一个斜率在保留铺底厚度的同时少了嘶声。

第二个场景对应钢琴与弦乐那条：声部连续，适合练习扫动高通。做法是把高通从低频慢慢推到 80–120 Hz 的起点区间，听钢琴底座什么时候开始变薄；若变薄提前发生，把截止退回，而不是接受"越高越干净"。

第三个场景对应鼓组编制那条：原始 MIDI 不能代替滤波频响测量。做法是把鼓渲染成音频，再对房间麦克风轨施加高通，逐次听镲片与底鼓是否各自保住；判断依据是渲染后的音频对照，不是谱面上的编制。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 高频嘶声还在 | 用的是高通还是低通 | 高通只削低频 | 改用低通或针对性高频衰减 |
| 声音变薄、失去底座 | 高通截止位置 | 推得过高 | 退回 80–120 Hz 起点附近重听 |
| 鼓失去敲击实体 | 低通截止位置 | 扫得过低 | 抬高截止或减轻斜率 |
| 声音像电话 | 带通 Q | Q 在 2–6 区间过窄 | 降低 Q 或改用搁架调整 |
| 啸叫没被削掉 | 陷波中心与 Q | 中心不准或太宽 | 扫频对准啸叫点并收窄 Q |
| 出现自激尖叫 | 高 Q 与设计 | 高 Q 在该实现中自激 | 降低 Q 或换用不自我激励的设计 |
| 瞬态变钝 | 斜率与相位 | 斜率过陡 | 改缓斜率并做旁通对照 |
| 对照结果说不清 | 是否做了电平匹配 | 只听到整体变小 | 匹配输出后重做扫频对照 |

排查顺序建议固定为：问题在哪一端、响应类型、截止中心、斜率、Q、旁通与电平匹配、全混音复核。先在宽频素材上确认哪一端先变化，再定参数。

## 练习与验收标准

练习一：用宽频素材分别扫高通与低通。验收标准是你能否指出哪一端先消失，并说明高频嘶声为什么不能靠高通解决。

练习二：对同一素材做 12 dB 与 24 dB 低通的对照。验收标准是你能否说出陡斜率漏掉的高频更少时付出了什么代价，并给出听感证据。

练习三：用陷波对准一条窄带共振。验收标准是你能否说明 Q 太低和太高各有什么问题，以及中心扫偏时听到什么。

练习四：为一段鼓素材决定高通截止。验收标准是你能否在 80–120 Hz 的起点区间找到不伤底座的位置，并说明判断来自渲染后的音频。

完成这些后，你应该能按"让哪一段通过"选滤波器，而不是照搬预设。做不到时，回到宽频扫频重新确认问题在哪一端。

## 相关条目

进一步对照：[[glossary:eq]]、[[instrument:organ]]、[[glossary:automation]]。
:::

::: en

```image
{"src":"assets/images/prod-filter-types-en.svg","alt":"滤波器的四种响应的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Four Filter Responses: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

This assumes you can hear a sound get darker, thinner or reduced to one band, know roughly what cutoff, slope and Q mean, and can find those controls on a plug-in or synthesiser. You do not need transfer functions first, but you should distinguish removing one end from keeping only a middle band. By the end you should answer four questions: what each of the four responses passes; how slope and resonance shape what you hear; why raising a high-pass cutoff is not the same as getting cleaner; and why a note demo cannot replace a response measurement. More importantly, you should sweep a broadband source and say which end changes first. The frequencies, slopes and Q values here are starting points; verify the result against your material.

## What makes it hard

Low-pass, high-pass, band-pass and notch are often treated as four EQ curves. They answer a different question, which part is allowed through, and slope and resonance shape the result.

EQ usually adds or subtracts locally from an existing spectrum; a filter decides which band may pass while the rest is progressively attenuated. They look alike on screen but pursue different goals. The difficulty is that the same cutoff with a different slope can sound very different, and the same band-pass with a different Q can range from soft to telephonic. Treating filters as four fixed EQ curves makes you swap presets instead of looking at slope and Q. Ask first which band you want to keep and which to remove, then choose the response.

## The working principle

Low-pass, high-pass, band-pass and notch filters retain lows, highs, a middle band, or attenuate a band respectively. For common designs, each order adds roughly 6 dB per octave of asymptotic slope away from the transition band. Cutoff definition and response depend on design and are not universally −3 dB. Q relates to resonance or bandwidth; high Q causes self-oscillation only in designs that support it.

The four are easy to keep apart: low-pass passes below the cutoff, high-pass above it, band-pass keeps only the middle, and notch removes one narrow band. Each added order increases the asymptotic slope by roughly 6 dB per octave for common designs, a starting point rather than a precise promise for every implementation, and the cutoff definition varies by design, so it is not always a −3 dB point. Q describes resonance or bandwidth: a higher-Q band-pass passes a narrower band, and a higher-Q notch cuts a finer line. Whether high Q self-oscillates depends on the circuit or algorithm; high Q does not always howl. A steeper low-pass attenuates faster past the transition but carries more phase and transient cost, while a gentler slope sounds more natural yet leaks more highs. Once this is clear, presets become starting points.

## Knobs and ears

Sweep a 24 dB low-pass below 200 Hz and a drum loses its body; 12 dB sounds more natural but leaks more highs. A high-pass at 80 to 120 Hz clears rumble, and higher up it thins a male voice. A band-pass around Q 2 to 6 sounds like a telephone; a notch above Q 10 bites one narrow line, useful on a resonance or a squeal.

These frequencies and Q values are starting points, not universal thresholds. Sweep a 24 dB low-pass below 200 Hz and a drum's sense of impact goes first, because the low-mid that carries it is blocked. At 12 dB the same cutoff sounds more natural but leaks more highs. A high-pass in the 80 to 120 Hz starting range clears rumble without much harm to low instruments; push it higher and a male voice loses thickness first. A band-pass at Q 2 to 6 gives a telephone-like sound, useful for deliberate colouring; a notch above Q 10 bites one fine line, good for a fixed resonance or squeal, though a target that moves in pitch can escape a very narrow notch. Sweep the whole range for every parameter instead of listening only to the moment the knob stops.

## What the ear should catch

Sweep a broadband sound: raising a high-pass cutoff removes low frequencies first, while lowering a low-pass cutoff removes highs first. To address high-frequency hiss, try a low-pass or targeted high-frequency attenuation rather than continually raising a high-pass cutoff. Note-based examples can illustrate a tonal change but do not replace a measured response curve.

Listen for which end goes first. Sweep a high-pass on broadband material and the lows retreat, thinning the sound; sweep a low-pass and the highs retreat, darkening it. For high-frequency hiss, a low-pass or targeted high-frequency attenuation is the right tool; raising a high-pass cutoff only removes lows and leaves the hiss. For band-pass and notch, sweep to find the centre: move the notch across a squeal and hear whether the fine line lands on the problem instead of choosing by preset name. The sustained figure below suits hearing timbre before and after filtering, but it has no low-pass sweep and shows no response curve; a real check means sweeping an actual filter, ideally with a measurement.

```audiolab
{"type":"instrument","gm":"Synth Strings 1","synth":"bowed","phrase":["A3","C4","E4","A4"],"label":"Sustained timbre reference","label_en":"Sustained timbre reference","hint":"Become familiar with this sustained sound. This player has no low-pass sweep control; perform filtering comparisons with an actual filter.","hint_en":"Become familiar with this sustained sound. This player has no low-pass sweep control; perform filtering comparisons with an actual filter."}
```

## Easy to get wrong

That a filter is just an EQ; that steeper is always cleaner, though phase and transients pay for it; that resonance equals warmth.

Three more. First, a filter's goal is to select a passing range, not merely flatter a band; treating four responses as four EQ curves makes you choose the wrong tool when you need to keep only a narrow band. Second, steeper is not automatically cleaner: a steep transition brings more phase and transient change, which is audible on drums and transient-heavy material. Third, resonance is not warmth: a high-Q peak emphasises one frequency and may self-oscillate, while warmth comes more from gentle saturation and spectral balance. A further mistake is treating every cutoff as a −3 dB point; definitions vary, so precise comparisons need an actual response view rather than the knob number.

## Actionable steps

First, use broadband material to decide whether the problem is at one end or on one narrow line. Second, choose the response: high-pass to remove lows, low-pass to remove highs, band-pass to keep the middle, notch to remove one line. Third, sweep the cutoff or centre from a starting frequency, listening for which end changes first and stopping where the problem best matches the goal. Fourth, choose slope by trying 12 dB and 24 dB starting points, comparing naturalness against leaked frequencies and noting transient and phase costs. Fifth, set Q, trying the 2 to 6 starting range for band-pass width and a narrow Q for notch, confirming that the target is bitten rather than a whole region. Sixth, bypass and level-match to check that the problem disappeared rather than the sound merely got smaller. Seventh, check the full passage and full mix, then record cutoff, slope and Q for the next round.

## A concrete case

The three library entries are material references without filter-response comparisons, so render them and apply real filtering on your own system.

For the sustained bed: it suits actual filtering after rendering. Sweep a low-pass at 12 dB and 24 dB starting points, note where the highs begin to retreat and compare which slope preserves the bed's weight with less hiss.

For the piano-and-string parts: the spectrum is continuous, which suits a high-pass sweep. Move the cutoff slowly into the 80 to 120 Hz starting range and hear when the piano's floor starts to thin; if it thins early, move the cutoff back instead of accepting that higher is cleaner.

For the drum instrumentation: raw MIDI cannot replace a filter-response measurement. Render the kit, apply a high-pass to the room microphone track and listen for whether cymbals and kick each survive; judge from the rendered comparison, not the notated instrumentation.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| High hiss remains | High-pass or low-pass used | High-pass only removes lows | Use a low-pass or targeted high-frequency attenuation |
| Sound thins and loses its floor | High-pass cutoff position | Pushed too high | Return to the 80 to 120 Hz starting range |
| Drum loses its impact | Low-pass cutoff position | Swept too low | Raise the cutoff or ease the slope |
| Sounds like a telephone | Band-pass Q | Q in the 2 to 6 range too narrow | Lower Q or use shelving instead |
| Squeal not removed | Notch centre and Q | Centre wrong or too wide | Sweep onto the squeal and narrow Q |
| Self-oscillating squeal | High Q and design | Q self-oscillates in this implementation | Lower Q or use a design that does not self-oscillate |
| Transients blunted | Slope and phase | Slope too steep | Ease the slope and redo bypass comparison |
| Comparison unclear | Level matching | Only heard overall level drop | Match output and repeat the sweep |

Keep the order fixed: which end the problem is on, response type, cutoff or centre, slope, Q, bypass and level matching, full mix. Establish which end changes first on broadband material before setting numbers.

## Exercises and acceptance

Exercise one: sweep a high-pass and a low-pass on broadband material. You pass when you can name which end disappears first and explain why high hiss cannot be fixed with a high-pass.

Exercise two: compare 12 dB and 24 dB low-pass on one source. You pass when you can say what the steeper slope costs while leaking fewer highs and support it with listening evidence.

Exercise three: notch out a narrow resonance. You pass when you can describe the problems of too low and too high Q and what you hear when the centre is off target.

Exercise four: choose a high-pass cutoff for a drum passage. You pass when you find a position in the 80 to 120 Hz starting range that preserves the floor and cite the rendered audio as evidence.

After these, you should choose a filter by which band may pass rather than by preset. If not, return to a broadband sweep and confirm which end changes first.

## Related entries

See also: [[glossary:eq]], [[instrument:organ]], [[glossary:automation]].
:::

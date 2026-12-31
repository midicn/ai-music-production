---
id: sample-rate-delivery
site: prod
cat: B5
order: 382
title: 交付采样率
title_en: Delivery Sample Rate
summary: 采样率跟接收方走，转换只做一次，不要放在限制器之后。
summary_en: Delivery rate follows the receiver; convert once, and never after the limiter.
level: core
tags: [采样率, 交付, 重采样, 真峰值]
tags_en: [sample rate, delivery, resampling, true peak]
alias: [交付采样率, 导出采样率, delivery sample rate]
links:
  - "[[glossary:sample-rate]]"
  - "[[glossary:true-peak]]"
  - "[[glossary:bit-depth]]"
  - "[[glossary:latency]]"
instances:
  - groove-001062 | 拉丁打击乐的镲与沙锤集中在高频，44.1 与 48 的差别先在这里显形（C1）
  - atepp-001115 | 肖邦第一叙事曲的钢琴泛音密集，转换后尾音的光泽会变（C1）
  - cyberhymnal-008729 | 管风琴赞美诗的低频与长混响，检验重采样有没有引入振铃（C1）
sources:
  - Audio Engineering Society, AES5-2018，专业音频应用的首选采样频率（标准）
  - ITU-R BS.1770-4，节目响度与真峰值测量（标准）
  - Avid Pro Tools Reference Guide，会话采样率与采样率转换的行为说明（产品文档）
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

这一篇假设你能导出不同采样率的音频文件、看懂文件属性里的采样率与位深，也能在交付前测一次真峰值。不需要先掌握采样定理，但要知道"更高采样率"不等于"更清楚"，采样率在交付环节首先是兼容性问题。读完你应该能说明：为什么 48 kHz 是兼容选择而非音质等级；为什么转换只做一次、且必须放在限制器之前；以及在镲片密集的打击乐与钢琴泛音上，靠什么对照判断转换有没有改变尾音光泽或引入振铃。

## 48 kHz 是兼容选择，不是音质等级

把一段 44.1 kHz 的成品转成 48 kHz，不会变得更清楚；它只是换了一个时基，方便视频工程接收。反过来，48 kHz 的素材要进 CD，也得回到 44.1。交付环节的采样率先看兼容，音质排在后面。

把采样率当作音质等级，会导致无意义的升频：把 44.1 转成 96 不会增加任何原始细节，只会让文件变大。交付时真正要回答的问题是"接收方能用什么"——视频工程要 48，CD 要 44.1，影视后期可能要 48 或 96。先问清楚再决定，比凭"越高越好"的直觉靠谱。音质在这一步不是不重要，而是它早已由录制与混音阶段决定：转换只能尽量少损失，不能凭空补回没有的细节。

## 接收方与采样率对照

| 接收方 | 采样率 | 备注 |
|---|---|---|
| 数字发行与流媒体 | 44.1 或 48 | 两者都收，按母带原样交，不必为平台改 |
| 视频、广告、广播 | 48 | 与画面同一时基，省一次转换 |
| CD 母版 | 44.1 | 配 16 位与抖动 |
| 影视后期 | 48 或 96 | 以对方工程为准，先问再转 |
| 游戏中间件 | 48 | 转换后复查循环点与响度 |
| 高解析发行 | 96 或 192 | 只在全程高采样率制作时有意义 |

这张表给出的是起点示例，不是不可更改的规定。数字发行与流媒体通常两者都收，按母带原样交即可；视频、广告与广播用 48，与画面同一时基，还能省掉一次转换；CD 母版要 44.1 并配 16 位与抖动；影视后期以对方工程为准，先问再转；游戏中间件用 48，转换后要复查循环点与响度；高解析发行只在全程高采样率制作时有意义。同一批交付里不要混用两种采样率，剪辑软件按文件自身速率解释，混着放会整体偏移，画面对不上。

## 转换只做一次，放在限制之前

重采样是滤波，会改变瞬态与高频相位；转两次就是滤两次，损失叠加。顺序也要注意：先转换采样率，再进限制器，最后测真峰值。反过来，在限制器之后转换，滤波过冲可能把原本 -1 dBTP 的文件推过 0。若只能转换成品，至少留 1 dB 余量，并在转换后重测。

顺序错误是这里最常见的坏法。限制器之后转换，滤波产生的过冲可能把原本 -1 dBTP 的文件推过 0，而交付方往往不会复测。正确顺序是"转换—限制—测真峰值"。这里的 1 dB 余量是起点示例，目的是给滤波过冲留空间；转换后必须重测，不能沿用转换前的数值。44.1 与 48 的比值不是整数，转换器要做非整数比重采样，质量差异比整数比更明显，所以选带抗混叠滤波的离线转换，不要拿实时预览的设置导出正式文件。

## 96 kHz 留在制作端

96 kHz 的用处是给变调、时间伸缩与非线性插件留余量，不是交付格式。文件体积翻倍，插件负担上升，接收方往往还要转回 48。只有全程 96 kHz 制作、且发行方明确要求时才交 96；否则在 96 制作、48 交付，高采样率工程留作存档。

把 96 kHz 留在制作端，是因为它的价值在处理余量而非回放。变调、时间伸缩与非线性插件在高采样率下更容易得到干净结果，但文件体积翻倍、插件负担上升，接收方往往还要转回 48。只有全程 96 kHz 制作且发行方明确要求时才交 96；更常见的做法是 96 制作、48 交付，把高采样率工程留作存档。把"制作采样率"和"交付采样率"分开考虑，这一节就没有矛盾了。

## 常见的坏法

- 只改文件头或扩展名，播放速度与音高跟着变
- 交付文件标着 48 kHz，内容其实是 44.1，导入后整轨偏移
- 限制器之后重采样，真峰值超标却没人复测
- 同一批文件混着 44.1 与 48，剪辑时对不齐
- 为"更清楚"把 44.1 升到 96，体积变大，细节没变

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C6","E6","G6","C7"],"label":"高音区的泛音","label_en":"Overtones high on the keyboard","hint":"先听高音的空气感，再想降采样时哪一层最先消失","hint_en":"Hear the air around the top notes, then decide which layer a lower rate removes first"}
```

这段高音区泛音提供听辨素材，没有进行任何转换。要核查交付转换，必须从同一高采样率源导出目标采样率相同的两版，匹配电平后盲听高音空气感与尾音光泽，并在限制器之后重新测量真峰值。只听这一条演示无法判断转换是否引入振铃，也无法替代对交付文件的实际测量。

```image
{"src":"assets/images/prod-sample-rate-delivery.svg","alt":"交付采样率的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Delivery Sample Rate: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 先向接收方确认交付采样率与位深，把答案写进交付清单，不凭"越高越好"决定。
2. 保持工程在制作采样率，交付前只转换一次，选带抗混叠滤波的离线设置。
3. 按"转换—限制—测真峰值"的顺序处理，若只能转换成品，先留约 1 dB 余量再转换。
4. 转换后重新测量真峰值，确认没有超过目标上限，不沿用转换前的数值。
5. 在同一批交付里统一采样率，检查每个文件的属性，避免混着 44.1 与 48。
6. 从同一高采样率源导出两版做盲听对照，确认高频空气感与尾音光泽符合预期。

## 具体案例

场景一：44.1 kHz 母带要交付给视频团队。可核查的做法是按对方要求转 48 kHz，只转一次，再测真峰值；不要先把 44.1 升到 96 再降到 48。

场景二：限制器之后才发现采样率不对。先在成品上留约 1 dB 余量再转换，转换后重测真峰值；若超标，退回限制器阶段重新处理，而不是直接交付。

场景三：一批文件导入剪辑软件后整体偏移。逐个检查文件属性，找出混在里面的另一种采样率，统一后重新交付。

## 失败案例与排查

| 听到的现象 | 先查什么 | 常见原因 | 可核查的修正 |
|---|---|---|---|
| 播放速度与音高变了 | 是否只改了文件头 | 改标签而非重采样 | 用正确流程重新转换 |
| 导入后整轨偏移 | 同批文件采样率是否一致 | 混用了 44.1 与 48 | 统一采样率后重新交付 |
| 真峰值超标 | 转换与限制的顺序 | 限制器之后才转换 | 改为转换在先，转换后复测 |
| 高音光泽变了 | 转换质量设置 | 非整数比转换质量差异 | 用离线高质量设置再导一版 |
| 体积变大但细节没变 | 是否做了无意义升频 | 把 44.1 升到 96 当升级 | 按接收方要求交付，不盲目升频 |

排查顺序建议为：先确认接收方要求，再确认转换次数，然后确认顺序与真峰值，最后才讨论质量设置。要求没问清时，后面的技术处理可能全是无用功。

## 练习与验收标准

练习一：为一份 44.1 kHz 母带写出三种接收方的交付设置。验收标准是你能说明采样率跟接收方走，而不是选一个"最高"的通用值。

练习二：做一次"转换—限制—测真峰值"的流程，再做一次反序流程作对照。验收标准是你能说明为什么限制器之后转换会破坏真峰值余量。

练习三：检查一批文件的采样率属性，并做一次盲听对照。验收标准是你能指出混用采样率造成的偏移，并说明高频差别来自实际转换而非演示素材。

完成这三步后，面对交付你应该先问清接收方，再只转换一次并复测。如果第一反应是把 44.1 升到 96 求"更清楚"，回到排查表从接收方要求重新走一遍。

## 相关条目

进一步对照：[[glossary:sample-rate]]、[[glossary:true-peak]]、[[glossary:bit-depth]]、[[glossary:latency]]。
:::

::: en

```image
{"src":"assets/images/prod-sample-rate-delivery-en.svg","alt":"交付采样率的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Delivery Sample Rate: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and goals

This assumes you can export audio at different sample rates, read sample rate and bit depth in a file's properties, and measure true peak before delivery. You do not need sampling theory, but you should know that a higher sample rate is not "clearer" and that at delivery it is first a compatibility question. By the end you should explain why 48 kHz is a compatibility choice rather than a quality grade, why conversion happens once and before the limiter, and what comparison on cymbal-heavy percussion and piano overtones tells you about changed tail sheen or introduced ringing.

## 48 kHz is a compatibility choice, not a quality grade

Converting a finished 44.1 kHz track to 48 kHz does not make it clearer; it changes the time base so a video project can accept it. Go the other way, and 48 kHz material headed for CD must return to 44.1. At delivery, sample rate is first a question of compatibility and only second a question of sound.

Treating sample rate as a quality grade leads to pointless upconversion: turning 44.1 into 96 adds no original detail and only enlarges the file. The real question at delivery is "what can the receiver use" — video wants 48, CD wants 44.1, film post may want 48 or 96. Asking first beats relying on the "higher is better" instinct. Sound quality is not unimportant here; it is already decided at recording and mixing. Conversion can only avoid losing more, not restore detail that was never there.

## Match the rate to the receiver

| Receiver | Rate | Note |
|---|---|---|
| Digital release and streaming | 44.1 or 48 | Both accepted; send the master as cut |
| Video, advertising, broadcast | 48 | Shares the picture time base and saves a conversion |
| CD master | 44.1 | With 16-bit depth and dither |
| Film post | 48 or 96 | Follow their session; ask before converting |
| Game middleware | 48 | Recheck loop points and loudness after conversion |
| High-resolution release | 96 or 192 | Meaningful only if made at that rate throughout |

This table gives starting examples, not immutable rules. Digital release and streaming usually accept either, so send the master as cut. Video, advertising and broadcast use 48, sharing the picture time base and saving a conversion. A CD master wants 44.1 with 16-bit depth and dither. Film post follows their session — ask before converting. Game middleware uses 48 and needs loop points and loudness rechecked after conversion. High-resolution release is meaningful only if the work was made at that rate throughout. Do not mix rates inside one delivery batch: editing software reads each file at its own rate, and a mixed batch drifts out of sync with picture.

## Convert once, before the limiter

Resampling is filtering, and it alters transients and high-frequency phase; two conversions filter twice and stack the loss. Order matters as well: convert the rate, then limit, then measure true peak. Convert after limiting and filter overshoot can push a file that sat at -1 dBTP past 0. If a finished file must be converted, leave at least 1 dB of margin and measure again afterwards.

Wrong order is the most common bad practice here. Converting after the limiter lets filter overshoot push a file at -1 dBTP past 0, and people often fail to measure again. The right order is convert, then limit, then measure true peak. The 1 dB margin is a starting example, meant to leave room for overshoot; measure again after conversion rather than reusing the pre-conversion figure. The ratio between 44.1 and 48 is not an integer, so the converter performs asynchronous resampling, where quality differences show more clearly than in integer ratios. Use an offline converter with an anti-aliasing filter rather than exporting with real-time preview settings.

## Keep 96 kHz in production

The point of 96 kHz is margin for pitch shifting, time stretching and nonlinear plugins, not a delivery format. Files double in size, plugins work harder, and the receiver often converts back to 48 anyway. Deliver 96 only when the whole project was made there and the publisher asks for it; otherwise work at 96, deliver at 48, and archive the high-rate session.

Keeping 96 kHz in production is about processing margin rather than playback. Pitch shifting, time stretching and nonlinear plugins behave better at higher rates, but files double in size, plugins work harder, and the receiver often converts back to 48. Deliver 96 only when the whole project was made there and the publisher explicitly asks; otherwise work at 96, deliver at 48 and archive the high-rate session. Separating production rate from delivery rate removes the apparent contradiction in this section.

## How it goes wrong

- Changing only the header or extension, so speed and pitch shift
- A file labelled 48 kHz that actually holds 44.1, drifting as soon as it is imported
- Resampling after the limiter, with no true-peak recheck
- A batch that mixes 44.1 and 48, impossible to align in the edit
- Upconverting 44.1 to 96 for supposed clarity, gaining size but no detail

```audiolab
{"type": "instrument", "gm": "Acoustic Grand Piano", "synth": "struck", "phrase": ["C6", "E6", "G6", "C7"], "label": "Overtones high on the keyboard", "label_en": "Overtones high on the keyboard", "hint": "先听高音的空气感，再想降采样时哪一层最先消失", "hint_en": "Hear the air around the top notes, then decide which layer a lower rate removes first"}
```

This high-register overtone passage supplies listening material; no conversion is performed. To check delivery conversion, export two versions at the same target rate from one high-rate source, match levels, listen blind to top-end air and tail sheen, and measure true peak again after the limiter. Listening to this demo alone cannot show whether a conversion introduced ringing, and it cannot replace measuring the delivered files.

## Actionable steps

1. Ask the receiver for delivery rate and bit depth first and write the answer into the delivery checklist; do not choose by "higher is better".
2. Keep the session at its production rate and convert only once at delivery with an offline anti-aliasing setting.
3. Process in the order convert, then limit, then measure true peak; if a finished file must be converted, leave about 1 dB of margin first.
4. Measure true peak again after conversion and confirm it is under the target ceiling; do not reuse the pre-conversion figure.
5. Use one rate across a delivery batch and check each file's properties to avoid mixing 44.1 and 48.
6. Export two versions from one high-rate source and listen blind to confirm top-end air and tail sheen meet expectations.

## A concrete case

Case one: a 44.1 kHz master going to a video team. A checkable approach is to convert to 48 kHz as requested, once, then measure true peak; do not go 44.1 to 96 and then down to 48.

Case two: the wrong rate is discovered after limiting. Leave about 1 dB of margin on the finished file before converting, measure true peak afterwards; if it exceeds the ceiling, return to the limiting stage rather than delivering.

Case three: a batch drifts after import. Check each file's properties, find the odd rate out, standardise and redeliver.

## Failure cases and checks

| What you hear | Check first | Common cause | Verifiable fix |
|---|---|---|---|
| Speed and pitch changed | Whether only the header changed | Relabelling instead of resampling | Regenerate with a proper conversion |
| A track drifts after import | Whether the batch mixes rates | 44.1 and 48 mixed | Standardise the rate and redeliver |
| True peak exceeds the ceiling | Order of conversion and limiting | Converting after the limiter | Convert first, then re-measure after conversion |
| Top-end sheen changed | Converter quality settings | Asynchronous conversion differences | Export again with high-quality offline settings |
| Size grew but detail did not | Whether pointless upconversion happened | Treating 44.1 to 96 as an upgrade | Deliver to the receiver's requirement, no blind upconversion |

Check the receiver's requirement first, then conversion count, then order and true peak, and only then quality settings. Until the requirement is clear, the technical work may be wasted effort.

## Exercises and acceptance

Exercise one: write delivery settings for a 44.1 kHz master for three different receivers. You pass when you can say the rate follows the receiver rather than picking one "highest" universal value.

Exercise two: run a convert-limit-measure flow and a reversed flow for comparison. You pass when you can explain why converting after the limiter eats the true-peak margin.

Exercise three: check a batch of files' rate properties and do a blind comparison. You pass when you can identify drift caused by mixed rates and say that top-end differences came from the actual conversion, not the demo material.

With these done, delivery should start by asking the receiver, then converting once and re-measuring. If your first move is to upconvert 44.1 to 96 for "clarity", go back to the check table and start from the receiver's requirement.

## Related entries

See also: [[glossary:sample-rate]], [[glossary:true-peak]], [[glossary:bit-depth]], [[glossary:latency]].
:::

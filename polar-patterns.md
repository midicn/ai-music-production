---
id: polar-patterns
site: prod
cat: A4
title: 指向性
title_en: Polar Patterns
summary: 指向性决定话筒对哪个方向敏感，也决定近讲效应与串音
summary_en: A microphone's polar pattern sets what it hears from each direction, and with it bleed and proximity effect.
level: standard
tags: [录音, 话筒, 指向性]
tags_en: [recording, microphone, polar pattern]
alias: [指向性, 拾音模式, 心形, 全指向, 8字形, polar pattern, cardioid]
links:
  - "[[glossary:polar-pattern]]"
  - "[[glossary:microphone]]"
  - "[[instrument:drum-kit]]"
instances:
  - m21-000602 | 合唱织体可帮助规划阵列与声部布局，指向性比较需实际话筒录音 | Choral texture can help plan arrays and part layout; polar-pattern comparison needs real mic recordings
  - openscore-000008 | 声乐素材可作练习曲目，近讲效应需在同一实际话筒改变距离后录制 | Vocal material supplies a practice piece; record one actual mic at different distances to test proximity effect
  - groove-000003 | 鼓组可作摆位练习的节奏参考，后方抑制需实际话筒及离轴声源验证 | Drums provide a rhythmic reference for placement; verify rear rejection with real microphones and off-axis sources
sources:
  - "https://pubs.shure.com/view/guide/KSM313/en-US.pdf"
  - "https://www.shure.com/en-US/insights/microphone-directionality-polar-pattern-basics"
  - Eargle, The Microphone Book, 3rd ed., directivity and proximity chapters
  - Olson, Acoustical Engineering, pressure-gradient microphone theory
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
## 问题

指向性是话筒对入射方向的响应，不等于声像位置。它影响目标声、串音与房间反射的比例，通常还随频率变化。选型和摆位时应查看具体型号的指向图，再验证实际空间中的结果。

## 信号链

指向图描述不同角度、频率下的灵敏度。理想心形在后方抑制最强，全指向在各方向响应接近；8字形的前后两瓣灵敏，左右侧面接近零点，前后输出极性相反。实际结构和频率响应因型号而异，可切换指向的话筒也不只有一种实现。

## 摆位与参数

先查目标型号的分频段指向图，把需要的声源对准合适方向，把不想收的声音尽量放在抑制方向。用8字形隔离旁边的声源时应利用侧面零点，不能把其后瓣当作隔离区。近讲效应、声源距离与房间反射要一起检查。

```audiolab
{"type":"instrument","drum":"38","synth":"perc","phrase":["38","42","36"],"label":"鼓点音色参照","label_en":"A drum-timbre reference","hint":"这里比较合成与采样音色；要测指向性，需用实际话筒固定距离、旋转声源角度并匹配录音增益。","hint_en":"This compares synthetic and sampled timbres. To test directionality, use a real mic at fixed distance, vary source angle and match recording gain."}
```

## 听什么

绕话筒走一圈拍手，听音量与音色如何变化；再靠近说话，听低频是否变厚。把心形转到 180 度，确认零点是否真的安静。

## 常见误解

- 理想零点不保证实际房间中完全安静，反射与分频段响应仍会影响收音
- 理想压力式全指向没有梯度式近讲效应，但仍可能受声场和结构影响
- 改变角度既可能改变电平，也可能改变音色
- 全指向、心形和8字形都需按具体型号与任务选择

## 为什么这些判据成立

指向性是话筒对入射方向的响应，不等于声像位置，因为它说的是话筒听哪里，而不是声音在立体声里放在哪里。它影响目标声、串音与房间反射的比例，并通常随频率变化，所以选型和摆位时要查看具体型号的指向图，再验证实际空间中的结果。理想心形在后方抑制最强、全指向各方向响应接近、8字形前后两瓣灵敏且左右侧面接近零点、前后输出极性相反，这些是理想模型；实际结构和频率响应因型号而异，可切换指向的话筒也不只有一种实现，所以理想零点不保证实际房间中完全安静，反射与分频段响应仍会影响收音。用8字形隔离旁边的声源时应利用侧面零点，不能把其后瓣当作隔离区，因为后瓣同样灵敏、只是极性相反。近讲效应、声源距离与房间反射要一起检查，是因为理想压力式全指向没有梯度式近讲效应，但仍可能受声场和结构影响；改变角度既可能改变电平，也可能改变音色。绕话筒走一圈拍手能同时听到音量与音色的变化，靠近说话能听低频变厚，把心形转到 180 度能确认零点是否真的安静，这三种检验分别对应方向响应、近讲效应与后向抑制。

```image
{"src":"assets/images/prod-polar-patterns.svg","alt":"指向性的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Polar Patterns: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

1. 先查具体型号的分频段指向图，起点是确认它在你关心的频段上的实际形状，而不是只记理想心形或8字形。
2. 对准目标声：起点是把需要的声源对准合适方向，把不想收的声音尽量放在抑制方向。
3. 用8字形做隔离时，起点是利用侧面零点；不要把它灵敏的后瓣当成隔离区。
4. 做拍手走圈：起点是绕话筒一整圈拍手，听音量与音色如何随角度变化，确认实际响应与指向图一致。
5. 测近讲效应：起点是在同一支实际话筒上改变距离录声乐，听低频是否变厚；理想压力式全指向没有梯度式近讲效应，但仍要检查声场与结构影响。
6. 验证后向抑制：起点是把心形转到 180 度，确认零点是否真的安静；理想零点不保证实际房间完全安静。
7. 匹配录音增益：起点是测方向性时固定距离、旋转声源角度并匹配增益，避免把电平差当成指向性差异。
8. 做最终选择：起点是按具体型号与任务在全指向、心形和8字形之间选，并用实际房间回听确认，而不是照搬理想图形。

## 常见故障定位

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 理想零点处仍有声音 | 反射与分频段响应影响 | 起点是查具体型号指向图，并在实际房间重测 |
| 把声像位置当成指向性 | 两个概念混淆 | 起点是分清话筒听哪里与声音放在哪里 |
| 8字形隔离失败 | 把后瓣当成隔离区 | 起点是改用侧面零点，并确认后瓣极性相反 |
| 靠近后低频过厚 | 近讲效应 | 起点是拉远距离重录，或换全指向再比较 |
| 改角度后音色变了 | 指向性随频率变化 | 起点是查分频段指向图，而不是只查单一频率 |
| 电平差被当成指向性差异 | 录音增益没有匹配 | 起点是固定距离、匹配增益后重测 |

## 相关条目

进一步对照：[[glossary:polar-pattern]]、[[glossary:microphone]]、[[instrument:drum-kit]]。
:::

::: en
```image
{"src":"assets/images/prod-polar-patterns-en.svg","alt":"指向性的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Polar Patterns: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Directivity describes response to arrival direction, not stereo position. It affects the balance of wanted sound, bleed and room reflections, and usually varies with frequency. Consult the actual model’s polar plots and verify the result in the room.

## Signal chain

Polar patterns describe sensitivity by angle and frequency. An ideal cardioid rejects most strongly behind, while an omni is similar around the capsule. A figure-eight has sensitive front and rear lobes, side nulls and opposite front/rear polarity. Actual structures and responses vary by model; switchable patterns have more than one implementation.

## Placement and settings

Consult frequency-specific polar plots for the actual model. Aim wanted sources at the appropriate direction and unwanted sound toward rejection. Use a figure-eight’s side nulls for isolation, not its sensitive rear lobe. Check proximity effect, distance and room reflections together.

```audiolab
{"type":"instrument","drum":"38","synth":"perc","phrase":["38","42","36"],"label":"A drum-timbre reference","label_en":"A drum-timbre reference","hint":"This compares synthetic and sampled timbres. To test directionality, use a real mic at fixed distance, vary source angle and match recording gain.","hint_en":"This compares synthetic and sampled timbres. To test directionality, use a real mic at fixed distance, vary source angle and match recording gain."}
```

## What to listen for

Walk a full circle around the microphone while clapping, and hear how level and tone change. Move in close and speak, listening for a thicker low end. Turn the cardioid to 180 degrees and check that the null is quiet.

## Common misconceptions

- An ideal null does not guarantee silence in a real room; reflections and frequency-dependent response still matter
- An ideal pressure omni lacks gradient proximity effect, while field and construction can still affect response
- Changing angle can alter both level and timbre
- Choose omni, cardioid or figure-eight for the exact model and task

## Walkthrough

1. Consult the actual model's frequency-specific polar plot, starting with the band you care about rather than a memorised ideal cardioid or figure-eight.
2. Aim the wanted source, starting with the appropriate direction and placing unwanted sound toward rejection.
3. When isolating with a figure-eight, start with its side nulls; do not treat the sensitive rear lobe as an isolation zone.
4. Do the clapping circle, starting by walking a full circle around the mic and hearing how level and tone change with angle, then compare with the plot.
5. Test proximity effect, starting by recording one actual mic at several distances on vocal material and hearing whether the low end thickens; an ideal pressure omni lacks the gradient effect but still needs checking.
6. Verify rear rejection, starting by turning the cardioid to 180 degrees and checking whether the null is really quiet; an ideal null does not guarantee silence in a real room.
7. Match recording gain, starting with a fixed distance, rotated source angle and matched gain so level differences are not read as pattern differences.
8. Make the final choice, starting with omni, cardioid or figure-eight for the exact model and task, then confirming in the actual room rather than copying an ideal shape.

## Troubleshooting

| Symptom | Likely cause | First check |
|---|---|---|
| Sound remains at the ideal null | Reflections and frequency-dependent response | Start by checking the actual model's plot and re-testing in the room |
| Stereo position mistaken for directivity | Two concepts confused | Start by separating where the mic listens from where sound is placed |
| Figure-eight isolation fails | Rear lobe treated as an isolation zone | Start by using the side null and remembering the rear polarity is opposite |
| Low end too thick close up | Proximity effect | Start by moving back and re-recording, or compare with an omni |
| Tone changes with angle | Pattern varies with frequency | Start by checking the frequency-specific plot rather than one frequency |
| Level difference read as pattern difference | Recording gain not matched | Start by fixing distance and matching gain before re-testing |

## Exercises and acceptance criteria

Exercise one: plan a choral array on m21-000602 and verify it with real microphone recordings. Pass: you can say why pattern comparison needs real recordings rather than an ideal plot. Exercise two: on openscore-000008, fix the mic and change only distance on vocal material. Pass: you can hear proximity effect and explain that an ideal pressure omni can still be affected by field and construction. Exercise three: on groove-000003, clap around the mic and then turn a cardioid to 180 degrees. Pass: you can separate direction response, proximity effect and rear rejection. Exercise four: isolate an adjacent source with a figure-eight. Pass: you can explain why the side null is used and the rear lobe is not, and confirm the front and rear outputs have opposite polarity. Pass all four and you can treat polar patterns as a checkable placement judgement.

## Related entries

See also: [[glossary:polar-pattern]], [[glossary:microphone]], [[instrument:drum-kit]].
:::

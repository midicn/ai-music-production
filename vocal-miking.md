---
id: vocal-miking
site: prod
cat: A4
order: 363
title: 人声拾音
title_en: Vocal Miking
summary: 齿音、爆破与房间声，多数能在摆位上解决，换话筒往往排在后面
summary_en: Most sibilance, plosive and room problems yield to placement before a new mic.
level: standard
tags: [人声, 拾音, 指向, 齿音, 房间]
tags_en: [vocals, miking, polar pattern, sibilance, room]
alias: [人声拾音, 人声录音, 唱歌录音, 话筒距离, vocal miking, vocal recording]
links:
  - "[[instrument:voice]]"
  - "[[glossary:polar-pattern]]"
  - "[[glossary:condenser-microphone]]"
  - "[[glossary:noise-floor]]"
instances:
  - openscore-000008 | 《魔王》在叙事与角色之间切换，从耳语到喊叫，距离与指向一变就听得出（C1）
  - openscore-000018 | 福雷的练声曲没有字词，气口与房间声成为主要信息（C1）
  - m21-000065 | 巴赫四部众赞歌，四声部同录，单支话筒的距离决定声部能否抱在一起（C1）
sources:
  - Huber & Runstein, Modern Recording Techniques, vocal tracking chapter
  - Bartlett, Practical Recording Techniques, vocal miking section
  - Shure, Microphone Techniques for Recording（厂商文档）
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 三个数先站住

人声话筒有几个能测出来的起点：嘴到网罩十五到二十五厘米，话筒高过嘴十到十五厘米，偏轴十到二十度。电容话筒按这组数起步；喊唱与说唱可以收到五到十厘米，代价是近讲效应把低频顶起来，需要在话放或均衡上收一点。防喷罩离网罩五厘米左右，贴着嘴唇放，气流照样打在振膜上。

## 按症状分诊

| 症状 | 先改 | 再改 |
|---|---|---|
| 齿音刺 | 抬高十到十五厘米，偏轴十到二十度 | 去齿音，换话筒 |
| 爆破音重 | 防喷罩离网罩五厘米，略偏轴 | 高通，剪辑补 |
| 房间声多 | 心形指向，歌手背后挂厚毯 | 吸音屏，另找房间 |
| 声音发闷 | 退后五厘米，查是否贴住网罩 | 换电容话筒 |
| 耳机漏音 | 压低伴奏，让歌手靠近 | 换封闭耳机 |

表格的顺序就是动手的顺序：摆位能解决的，不先动插件，更不先换话筒。

## 齿音与爆破

齿音集中在五到八千赫兹，是气流经过牙齿的瞬态。话筒抬高、偏轴，齿音先退一步，再去考虑去齿音插件；压过头，s 会变成 th，字头一起糊掉。爆破音是 p、b、t 那一口气，直接打在振膜上就是低频砰声，偏轴加防喷罩能压住大半。近讲效应在十厘米以内最明显，声音变厚、低频变多；要这种质感就留着，不要就在话放上切掉八十赫兹以下。

## 指向选的是房间

心形指向压的是背后，不是正面。卧室里两面平行的墙会把反射直接送回话筒，挂一条厚毯、放一块吸音屏，比换一支更贵的话筒有用。全指向收的是整个房间，只有房间本身好听时才值得用。耳机音量开大，节拍声会从耳罩缝里漏进人声轨，后期几乎拿不掉；把伴奏压低，让歌手靠近话筒唱。

## 什么时候该退后

古典、民歌、需要大动态的段落，近讲会把强弱压平。让歌手退到半米到一米，用房间声托住音色，动态才留得住。房间不好又非要远距离，只会把噪声和反射一起收进来；这时近一点、加一点混响，比追求自然更诚实。

```audiolab
{"type":"instrument","gm":"Voice Oohs","synth":"vocal","phrase":["A3","C4","E4","A4","G4","E4"],"label":"距离与气口","label_en":"Distance and breath","hint":"先听每个音的起音与元音，再想话筒退后二十厘米时气口与房间谁先出现","hint_en":"Hear each onset and vowel, then imagine breath versus room 20 cm farther back"}
```

## 读者前提与学习目标：这是什么

读这一节前，你只需要知道话筒离嘴越近，收进来的声音越干、低频越厚；也知道指向决定话筒主要听哪个方向。你不必先学声学，但要分清摆位与后期：齿音、爆破与房间声多数在摆位阶段就能解决，插件与换话筒排在后面。学完应能回答三件事：人声拾音是什么，为什么三个数字只是起点，以及怎么从症状反推先动哪一步。本页提到的厘米、赫兹与角度都是起点示例，用来建立第一次摆话筒的尺度；真正的判断要来自你听到的那一条人声。后面所有判据都围绕三条线：距离多远，偏轴多少，以及房间与耳机漏音有没有一起被收进来。

## 为什么这些判据成立

嘴到网罩十五到二十五厘米、话筒高过嘴十到十五厘米、偏轴十到二十度，这组数字之所以能当起点，是因为它同时避开了正对气流的爆破、贴住网罩的闷声与过多房间声。电容话筒按这组数起步；喊唱与说唱可以收到五到十厘米，代价是近讲效应把低频顶起来，要在话放或均衡上收一点。防喷罩离网罩五厘米左右、贴着嘴唇放，气流照样打在振膜上，所以位置比有没有防喷罩更关键。齿音集中在五到八千赫兹，是气流经过牙齿的瞬态；抬高、偏轴让齿音先退一步，再去考虑去齿音插件，压过头会让 s 变成 th、字头一起糊掉。爆破音是 p、b、t 那一口气，偏轴加防喷罩能压住大半。心形指向压的是背后，不是正面；卧室里两面平行的墙会把反射直接送回话筒，厚毯和吸音屏比更贵的话筒有用。全指向收整个房间，只有房间本身好听时才值得用。耳机音量开大，节拍声会从耳罩缝里漏进人声轨，后期几乎拿不掉。古典、民歌与大动态段落需要退到半米到一米，让房间托住音色；房间不好又非要远距离，只会把噪声和反射一起收进来。

```image
{"src":"assets/images/prod-vocal-miking.svg","alt":"人声拾音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Vocal Miking: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 先按三个数字摆位，起点是嘴到网罩十五到二十五厘米、高过嘴十到十五厘米、偏轴十到二十度。
2. 放防喷罩，起点是网罩外五厘米左右；确认它挡的是气流，而不是贴住嘴唇就完事。
3. 录一句带齿音与爆破的句子，起点是只听这两个问题有没有先被摆位压下去。
4. 若齿音仍刺，起点是再抬高十到十五厘米并加大偏轴，然后才考虑去齿音插件。
5. 若房间声多，起点是切心形指向、在歌手背后挂厚毯，再考虑吸音屏或换房间。
6. 若耳机漏音，起点是压低伴奏、让歌手靠近话筒，再考虑封闭耳机。
7. 若需要大动态，起点是退到半米到一米；房间不好时改为靠近并加一点混响。
8. 回到本页 audiolab，听起音与元音，再想象话筒退后二十厘米时气口与房间谁先出现；若你能说出先改哪一步，这套判据已经可用。

## 具体案例

示例一，《魔王》在叙事与角色之间切换，从耳语到喊叫：起点是用同一支话筒听距离变化，确认偏轴与防喷罩能在两种音量下都站住。示例二，福雷的练声曲没有字词：起点是听气口与房间声成为主要信息后，近距离是否把动态压平；必要时退后半米到一米。示例三，巴赫四部众赞歌四声部同录：起点是确认单支话筒的距离决定声部能否抱在一起，而不是靠后期把四条轨拼起来。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，厘米与赫兹都只是起点示例，结论要来自你自己的试录。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 齿音刺耳 | 话筒正对气流 | 起点是抬高十到十五厘米、偏轴十到二十度，再谈去齿音 |
| 爆破音砰砰 | 防喷罩贴住嘴唇或位置不对 | 起点是把防喷罩放到网罩外五厘米，略偏轴 |
| s 变成 th | 去齿音压过头 | 起点是减小处理量，先靠摆位解决 |
| 声音发闷 | 嘴贴住网罩或距离太近 | 起点是退后五厘米，检查是否顶住网罩 |
| 低频过厚 | 近讲效应 | 起点是确认要不要这种质感；不要时在话放切掉八十赫兹以下 |
| 房间声太多 | 心形背后与平行墙反射 | 起点是挂厚毯、加吸音屏，再考虑换房间 |
| 听到节拍声漏进人声 | 耳机漏音 | 起点是压低伴奏、让歌手靠近，再换封闭耳机 |
| 大动态被压平 | 近讲不适合该段落 | 起点是退到半米到一米，让房间托住音色 |

## 练习与验收标准

练习一：按三个数字摆好话筒并录一句带 s 与 p 的句子。验收：能听出摆位先解决了多少齿音与爆破。练习二：把防喷罩从贴嘴唇移到网罩外五厘米。验收：能说出为什么位置比有无防喷罩更关键。练习三：在同一房间分别用心形与全指向录同一句。验收：能指出房间反射的差别，并说明何时全指向值得用。练习四：用近讲与半米距离各录一段大动态句子。验收：能判断哪一段保住了强弱，并说明房间不好时该怎么办。四项全过，才说明你能把人声拾音当成按症状分诊的流程，而不是不断换话筒。

## 相关条目

进一步对照：[[instrument:voice]]、[[glossary:polar-pattern]]、[[glossary:condenser-microphone]]、[[glossary:noise-floor]]。
:::

::: en

```image
{"src":"assets/images/prod-vocal-miking-en.svg","alt":"人声拾音的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Vocal Miking: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Three numbers to start from

A vocal mic has a few measurable starting points: 15 to 25 cm from mouth to grille, 10 to 15 cm above the mouth, and 10 to 20 degrees off axis. A condenser works well from there. Shouting and rap can move in to 5 or 10 cm, at the cost of proximity effect lifting the low end, which needs a little control at the preamp or on the EQ. Keep the pop filter about 5 cm off the grille; pressed against the lips, the air still reaches the diaphragm.

## Sorting by symptom

| Symptom | Change first | Change later |
|---|---|---|
| Piercing sibilance | Raise 10–15 cm, angle 10–20 degrees | De-esser, different mic |
| Heavy plosives | Pop filter 5 cm off the grille, off axis | High-pass, edit the take |
| Too much room | Cardioid, blanket behind the singer | Booth panel, another room |
| Dull, boxy voice | Move back 5 cm, check grille contact | A condenser instead |
| Headphone bleed | Lower the backing, singer steps in | Closed-back headphones |

The order of the table is the order of the work: if placement can fix it, do not reach for a plugin, and do not change the microphone first.

## Sibilance and plosives

Sibilance lives around 5 to 8 kHz and comes from air passing the teeth. Raise the mic and angle it off axis and the sibilance steps back before you touch a de-esser. Push the reduction too far and "s" turns into "th" while the consonants smear. Plosives are the puff behind p, b and t; straight into the diaphragm it lands as a low thump, and an off-axis angle plus a pop filter removes most of it. Proximity effect is strongest inside 10 cm, thickening the voice and adding low end. Keep it if that is the sound; if not, roll off below 80 Hz at the preamp.

## The pattern chooses the room

Cardioid rejects what is behind the mic, not what is in front. In a bedroom, two parallel walls send reflections straight back into the capsule, and a heavy blanket or a booth panel does more than a more expensive microphone. Omni takes the whole room and only earns its place when the room is worth hearing. Loud headphones leak the click through the earcup gap into the vocal track, where it cannot be removed later; lower the backing and let the singer work closer.

## When to step back

Classical singing, folk and wide dynamic passages flatten under a close mic. Move the singer back half a metre to a metre and let the room carry the tone so the dynamics survive. A poor room plus a distant mic only collects more noise and reflection; moving in and adding a little reverb is the more honest choice.

## Prerequisites and learning goals: what this is

Before reading, you only need to know that the closer a mic sits to the mouth, the drier and thicker the sound becomes, and that a polar pattern decides which direction the mic mainly hears. You need no acoustics course, but you must separate placement from processing: most sibilance, plosive and room problems yield to placement before a plugin or a different microphone. By the end you should answer three questions: what vocal miking is, why the three numbers are only starting points, and how to work backwards from a symptom to the first move. The centimetre, hertz and angle figures here are starting examples for a first setup; the real judgement must come from the vocal you hear. Every criterion turns on three lines: how far the mic sits, how far it is angled off axis, and whether room and headphone bleed came in with the voice.

## Why these criteria hold

Fifteen to twenty-five centimetres from mouth to grille, ten to fifteen centimetres above the mouth and ten to twenty degrees off axis work as a starting point because they avoid a blast straight into the diaphragm, a boxy sound from touching the grille, and too much room at once. A condenser works from there. Shouting and rap can move in to five or ten centimetres, at the cost of proximity effect lifting the low end, which needs a little control at the preamp or EQ. A pop filter about five centimetres off the grille blocks air; pressed against the lips it still lets air reach the diaphragm, so position matters more than presence. Sibilance lives around five to eight kilohertz as air passes the teeth; raising and angling the mic makes it step back before a de-esser, and pushing reduction too far turns s into th and smears consonants. Plosives are the puff behind p, b and t, and off-axis placement plus a pop filter removes most of it. Cardioid rejects behind the mic, not in front; in a bedroom two parallel walls send reflections straight back, so a blanket or booth panel does more than a pricier mic. Omni takes the whole room and earns its place only when the room is worth hearing. Loud headphones leak the click through the earcup gap into the track, where it cannot be removed later. Classical singing, folk and wide dynamic passages need half a metre to a metre so the room carries the tone; a poor room at that distance only adds noise and reflection.

## Executable steps: how to hear it

1. Set up from the three numbers, starting with fifteen to twenty-five centimetres from mouth to grille, ten to fifteen above the mouth and ten to twenty degrees off axis.
2. Place the pop filter, starting about five centimetres off the grille; it must block air rather than simply touch the lips.
3. Record a line with sibilance and plosives, starting by listening to how much placement alone removed.
4. If sibilance still stings, start by raising another ten to fifteen centimetres and increasing the angle before reaching for a de-esser.
5. If the room is too present, start by choosing cardioid and hanging a thick blanket behind the singer, then consider a booth panel or another room.
6. If headphones bleed, start by lowering the backing and letting the singer work closer, then consider closed-back headphones.
7. If the passage needs wide dynamics, start by moving back half a metre to a metre; in a poor room, move in and add a little reverb instead.
8. Return to the audiolab on this page, hear each onset and vowel, then picture the mic twenty centimetres farther back. If you can say which move comes first, the criteria are working.

## A concrete case

Case one: "Erlkönig" switches between narration and characters, from whisper to shout. Start with one mic and hear whether offset and pop filter hold up at both levels. Case two: a Fauré vocalise without words. Start by hearing breath and room become the main information, and check whether a close mic flattens the dynamics; step back half a metre to a metre if needed. Case three: a four-part Bach chorale recorded together. Start by confirming that the single mic's distance decides whether the parts cohere, rather than building that coherence from four tracks later. All three are in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here, and centimetres and hertz are starting examples only. The conclusion must come from your own test take.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| Sibilance stings | The mic faces the airflow | Start by raising ten to fifteen centimetres and angling ten to twenty degrees |
| Plosives thump | The pop filter touches the lips or sits wrongly | Start by moving it about five centimetres off the grille and going slightly off axis |
| S turns into th | De-essing is overdone | Start by reducing the amount and fixing placement first |
| The voice sounds boxy | The mouth touches the grille or sits too close | Start by moving back five centimetres and checking contact |
| Low end is too thick | Proximity effect | Start by deciding whether it is wanted; if not, roll off below eighty hertz at the preamp |
| Too much room | Cardioid rear and parallel-wall reflections | Start with a thick blanket and a booth panel before changing rooms |
| The click is audible in the vocal | Headphone bleed | Start by lowering the backing and moving closer, then use closed-back headphones |
| Wide dynamics are flattened | A close mic suits neither the style nor the passage | Start by moving back half a metre to a metre and letting the room carry the tone |

## Exercises and acceptance criteria

Exercise one: set up from the three numbers and record a line containing s and p. Pass: you can hear how much placement alone removed. Exercise two: move the pop filter from the lips to about five centimetres off the grille. Pass: you can say why position matters more than presence. Exercise three: record the same line in cardioid and in omni in one room. Pass: you can describe the difference in room reflections and when omni is worth using. Exercise four: record a wide-dynamic line close and at half a metre. Pass: you can tell which keeps the dynamics and what to do when the room is poor. Pass all four and you can treat vocal miking as triage by symptom rather than an endless search for a different microphone.

## Related entries

See also: [[instrument:voice]], [[glossary:polar-pattern]], [[glossary:condenser-microphone]], [[glossary:noise-floor]].
:::

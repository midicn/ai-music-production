---
id: desk-reflections
site: prod
cat: A5
title: 桌面反射
title_en: Desk Reflections
summary: 桌面、调音台与屏幕的早期反射，会在中频挖出梳状凹陷。
summary_en: Early reflections from the desk, console and screen comb-filter the midrange before the room gets a say.
level: standard
tags: [桌面反射, 早期反射, 梳状滤波, 控制室, 摆位]
tags_en: [desk reflections, early reflections, comb filtering, control room, placement]
alias: [桌面反射, 调音台反射, 屏幕反射, desk bounce, console reflection]
order: 394
links:
  - "[[glossary:comb-filtering]]"
  - "[[glossary:nearfield-monitor]]"
  - "[[glossary:monitoring]]"
  - "[[instrument:digital-piano]]"
instances:
  - essen-000191 | 单声部民歌，只有一条人声线，桌面反射造成的中频凹陷最容易辨认（C1）
  - mutopia-000546 | 人声与钢琴，中频集中，适合比较不同台面高度下的鼻音（C1）
  - pdmx-000237 | 钢琴与贝斯的爵士，钢琴中低音区能听出台面反射的空洞（C1）
sources:
  - Everest, F. Alton，Master Handbook of Acoustics（McGraw-Hill）— 早期反射与梳状滤波
  - Newell, Philip，Recording Studio Design（Focal Press）— 控制室台面与调音台反射
  - Genelec，Monitor Setup Guide（厂商文档）— 桌面摆放与声学处理建议
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
人声在中频发闷、军鼓的边击像被压扁，把音箱换到桌子另一侧，问题跟着桌子走。桌面、调音台斜面、屏幕，再加上近处侧墙，是最容易被忽略的几处反射面，它们离耳朵太近，反射声几乎与直达声同时到达。

## 路径差只有几十厘米

反射声比直达声多走的路程决定第一个凹谷，频率约为声速除以两倍路径差。多走 0.2 米，谷落在 860 Hz 附近；多走 0.4 米，谷落到 430 Hz。路径越短，谷越靠中高频，正好压在人声与军鼓的敏感区。梳状滤波是一串等间距的谷，不是一条光滑的下降曲线。

## 四个面各改什么

| 反射面 | 典型路径差 | 首个凹谷 | 症状 | 处理 |
|---|---|---|---|---|
| 桌面 | 0.15–0.30 米 | 570–1140 Hz | 人声鼻音、木吉他发硬 | 倾斜或铺吸声垫 |
| 调音台斜面 | 0.10–0.25 米 | 690–1700 Hz | 中高频毛刺 | 减少平面、换角度 |
| 屏幕 | 0.20–0.35 米 | 490–860 Hz | 中央声像发虚 | 后移、降低、吸声 |
| 近侧墙 | 0.30–0.60 米 | 290–570 Hz | 宽度不自然 | 对称吸声或扩散 |

## 桌子怎么改

把音箱抬到支架上，让箱体前沿与桌面齐平或略高，减少桌面反射进入轴线的比例。桌面无法撤掉时，在音箱与听音位之间的桌面上铺吸声垫，正对反射点。调音台倾斜安装比平放好，屏幕后移并压低，让反射点落到头后方。所有改动保持左右对称，否则声像会偏。

## 别把反射当成音箱缺陷

同一对音箱在两张桌子上表现不同，说明问题在反射，不在单元。近场监听提高直达声比例，但桌面反射的路径差太小，近场消不掉。用均衡压掉那个谷往往无效，因为谷由时间差造成，不是频响不平。判断办法很简单：把音箱抬高三十厘米再听，凹陷移动或消失，就是桌面反射。

```audiolab
{"type":"instrument","gm":"Marimba","synth":"struck","phrase":["C4","D4","E4","G4"],"label":"中频凹陷听辨","label_en":"Hearing a midrange notch","hint":"播这四颗音，再把头低下去贴近桌面又抬起；某个音忽厚忽薄，说明反射路径在变。","hint_en":"Play these four notes, then drop your head toward the desk and raise it again; a note that thickens and thins marks the reflection path changing."}
```

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道声音会先从音箱直达耳朵，也会经桌面绕一下再到耳朵，两路声音相差的路程很短。你不必先学波动干涉的推导，但要分清三件事：路径差决定第一个凹谷，梳状滤波是一串凹谷，均衡处理不了时间差造成的谷。学完应该能回答三个问题：桌面反射是什么，为什么它偏偏落在中频，以及怎么用抬头与抬音箱把反射与音箱缺陷分开。下面的厘米与赫兹都只是起点和示例，用来建立路径差的尺度感，不是每间房的固定数值；真正的判断要在你自己的监听位上做。本节之后的所有判据都围绕三条线：反射来自哪一个面、路径差有多长、改动后凹谷是否移动。

## 为什么这些判据成立
反射声比直达声多走的路程决定第一个凹谷，频率约为声速除以两倍路径差；多走 0.2 米谷落在 860 Hz 附近、多走 0.4 米落到 430 Hz，都是起点示例。路径越短，谷越靠中高频，正好压在人声与军鼓的敏感区，这正是桌面反射比房间问题更烦人的原因。梳状滤波是一串等间距的谷，不是一条光滑的下降曲线，所以用一条均衡曲线去补它往往无效——谷由时间差造成，不是频响不平。四个反射面各有权衡：桌面与调音台斜面离得最近、路径差最小，屏幕影响中央声像，近侧墙影响宽度；处理都要保持左右对称，否则声像会偏。把音箱抬到支架上、让箱体前沿与桌面齐平或略高，是为了减少桌面反射进入轴线的比例；桌面撤不掉时铺吸声垫、调音台倾斜安装、屏幕后移压低，都是把反射点挪出听音轴线。同一对音箱在两张桌子上表现不同，说明问题在反射而不在单元；把音箱抬高三十厘米后凹陷移动或消失，就是最直接的验证。

```image
{"src":"assets/images/prod-desk-reflections.svg","alt":"桌面反射的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Desk Reflections: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先确认问题跟着桌子走：起点是把音箱移到桌子另一侧再听，若症状随着桌子变化，问题在反射而不在单元。
2. 在中央听音位拍手或播短音，起点是记住当前中频有没有鼻音或空洞感，并写下出现的位置。
3. 对照四个面：起点是分别判断桌面、调音台斜面、屏幕、近侧墙中哪一个路径差最短，再决定先改哪一个。
4. 把音箱抬到支架上，起点是让箱体前沿与桌面齐平或略高，听桌面反射进入轴线的比例有没有下降。
5. 桌面撤不掉时，起点是在音箱与听音位之间铺吸声垫并正对反射点；所有改动保持左右对称。
6. 把调音台倾斜安装、屏幕后移压低，起点是让反射点落到头后方，听中央声像是否更实。
7. 做一次验证：起点是把音箱抬高三十厘米再听，若凹陷移动或消失，就确认是桌面反射；不要先用均衡压谷。
8. 回到本页 audiolab，播四颗音再把头低下去贴近桌面又抬起；某个音忽厚忽薄，说明反射路径在变。

## 具体案例
示例一：单声部民歌只有一条人声线，桌面反射造成的中频凹陷最容易辨认；起点是只听那一条人声，比较抬头与低头时鼻音是否变化。示例二：人声与钢琴中频集中，适合比较不同台面高度下的鼻音；起点是只改台面高度这一个变量，别同时动音箱位置。示例三：钢琴与贝斯的爵士里，钢琴中低音区能听出台面反射的空洞；起点是单独听钢琴的中低音区，再听贝斯是否也受影响，以区分反射与音色。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的数值，厘米与赫兹都只是起点，结论要来自你自己的监听位测试。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 人声鼻音、木吉他发硬 | 桌面反射 | 起点是抬高音箱或铺吸声垫对准反射点 |
| 中高频毛刺 | 调音台斜面过平 | 起点是倾斜安装、减少平面 |
| 中央声像发虚 | 屏幕反射 | 起点是后移并降低屏幕，必要时吸声 |
| 宽度不自然 | 近侧墙反射 | 起点是对称吸声或扩散，不要只改一侧 |
| 用均衡压谷无效 | 谷由时间差造成 | 起点是改路径：抬高音箱或移开反射面 |
| 声像偏向一边 | 改动没有左右对称 | 起点是两侧做同样的处理 |
| 怀疑是音箱缺陷 | 没做抬高验证 | 起点是把音箱抬高三十厘米再听 |

## 练习与验收标准
练习一：在中央听音位播短音，分别记下抬头与低头时的中频变化。验收：能说清哪个音忽厚忽薄，并解释路径差在变。练习二：只用抬高音箱这一处改动，比较前后凹陷位置。验收：能说明凹陷移动证明是反射。练习三：对照四个面，写出各自症状与处理。验收：判断与排查表一致，且能说出保持对称的原因。练习四：用均衡与改路径两种方式处理同一个谷。验收：能说明为什么均衡压不掉时间差造成的谷。四项全过，才说明你能把桌面反射当成可核查的摆位问题。

## 相关条目

进一步对照：[[glossary:comb-filtering]]、[[glossary:nearfield-monitor]]、[[glossary:monitoring]]、[[instrument:digital-piano]]。
:::

::: en

A vocal sounds dull in the midrange and a snare rim click seems squashed; move the speakers to the other side of the desk and the problem follows the desk. The desktop, the console surface and the screen are the three reflectors people forget, and all three sit close enough that their reflections arrive almost with the direct sound.

```image
{"src":"assets/images/prod-desk-reflections-en.svg","alt":"桌面反射的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Desk Reflections: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## A path difference of centimetres

The extra distance the reflection travels sets the first notch, at roughly the speed of sound divided by twice that difference. An extra 0.2 m puts the notch near 860 Hz; 0.4 m brings it to 430 Hz. Shorter paths push the notch up into the region where voices and snares live. The result is a comb of evenly spaced notches, not a smooth roll-off.

## What each surface does

| Surface | Typical path difference | First notch | Symptom | Treatment |
|---|---|---|---|---|
| Desktop | 0.15–0.30 m | 570–1140 Hz | Nasal voice, hard acoustic guitar | Angle it or add a pad |
| Console top | 0.10–0.25 m | 690–1700 Hz | Midrange grit | Break up the flat area |
| Screen | 0.20–0.35 m | 490–860 Hz | Soft centre image | Move back and down |
| Near side wall | 0.30–0.60 m | 290–570 Hz | Unnatural width | Symmetrical absorption |

## Fixing the desk, not the speaker

Raise the monitors on stands so the front edge sits level with or slightly above the desktop, which keeps the desk reflection out of the listening axis. If the desk has to stay, lay an absorbent pad on the desk between speaker and listener, right on the reflection point. An angled console beats a flat one; push the screen back and lower it so its reflection lands behind your head. Keep every change symmetrical or the image will shift.

## A reflection is not a driver fault

When the same pair behaves differently on two desks, the desk is the variable. Nearfield monitoring raises the ratio of direct to reflected sound, but the desk path is so short that proximity does not remove it. EQ rarely helps, because the notch comes from a time difference rather than a tilted response. The quick test: lift the speakers thirty centimetres and listen again; if the dip moves or disappears, the desk caused it.

```audiolab
{"type":"instrument","gm":"Marimba","synth":"struck","phrase":["C4","D4","E4","G4"],"label":"Hearing a midrange notch","label_en":"Hearing a midrange notch","hint":"Play these four notes, then drop your head toward the desk and raise it again; a note that thickens and thins marks the reflection path changing.","hint_en":"Play these four notes, then drop your head toward the desk and raise it again; a note that thickens and thins marks the reflection path changing."}
```

## Prerequisites and learning goals: what this is
Before reading, you only need to know that sound reaches your ear directly from the speaker and also after bouncing off the desk, and that the two paths differ by a very short distance. You need no derivation of interference, but you must separate three things: path difference sets the first notch, a comb is a series of notches, and EQ cannot fix a notch caused by time. By the end you should answer three questions: what desk reflection is, why it lands in the midrange, and how raising your head or the speakers separates reflection from a speaker fault. The centimetres and hertz below are starting points and examples for a sense of path difference, not fixed values for every room; real judgement happens at your own listening position. Every criterion that follows turns on three lines: which surface reflects, how long the path difference is, and whether the notch moves after a change.

## Why these criteria hold
The extra distance a reflection travels sets the first notch at roughly the speed of sound divided by twice that difference; an extra 0.2 m putting it near 860 Hz and 0.4 m near 430 Hz are starting examples. Shorter paths push the notch into the midrange, exactly where voices and snares live, which is why desk reflection troubles more than the room. A comb is a series of evenly spaced notches, not a smooth roll-off, so a single EQ curve rarely fixes it — the notch comes from a time difference, not a tilted response. Each of the four surfaces trades something: desk and console sit closest with the shortest paths, the screen affects the centre image, the near side wall affects width; every change must stay symmetrical or the image shifts. Raising the monitors with the front edge level with or slightly above the desktop keeps the desk reflection out of the listening axis; when the desk cannot go, a pad at the reflection point, an angled console and a lowered, rearward screen all move the reflection off axis. When the same pair behaves differently on two desks, the desk is the variable. Lifting the speakers thirty centimetres and hearing the dip move or disappear is the most direct proof.

## Executable steps: how to hear it
1. First confirm the problem follows the desk: start by moving the speakers to the other side and listening again; if the symptom follows, the fault is reflection rather than the driver.
2. Clap or play short notes at the central listening position, starting by memorising whether the midrange is nasal or hollow and writing down where you heard it.
3. Compare the four surfaces: start by deciding which has the shortest path difference, then change that one first.
4. Raise the monitors on stands, starting with the front edge level with or slightly above the desktop, and hear whether the desk reflection's share of the axis drops.
5. If the desk cannot go, start by laying an absorbent pad between speaker and listener at the reflection point, keeping every change symmetrical.
6. Angle the console and push the screen back and down, starting so its reflection lands behind your head, and hear whether the centre image firms up.
7. Verify: start by lifting the speakers thirty centimetres and listening again; if the dip moves or disappears, desk reflection is confirmed. Do not use EQ first.
8. Return to the audiolab on this page, play four notes, then drop your head toward the desk and raise it again; a note that thickens and thins marks the path changing.

## A concrete case
Case one, a single-voice folk song with one vocal line, where the desk-reflection notch is easiest to hear: start by listening to that voice alone and compare nasal quality with your head up and down. Case two, voice and piano with a dense midrange, ideal for comparing nasal quality at different desk heights: start by changing only the desk height and not the speaker position at the same time. Case three, a jazz duo of piano and bass, where the piano's low-mid range reveals a hollow desk reflection: start by listening to the piano's low mids alone, then check whether the bass is affected too, to separate reflection from tone. All three are in this page's instance list and can be re-listened to in the library; no figures beyond what can be heard are given here, and the centimetres and hertz are starting points. The conclusion must come from your own listening position.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| Nasal voice, hard guitar | Desk reflection | Start by raising the speakers or placing a pad at the reflection point |
| Midrange grit | Console top too flat | Start by angling the console and breaking up the flat area |
| Soft centre image | Screen reflection | Start by moving the screen back and down, adding absorption if needed |
| Unnatural width | Near side-wall reflection | Start with symmetrical absorption or diffusion, not one side only |
| EQ does not remove the notch | Notch caused by time difference | Start by changing the path: raise speakers or move the reflector |
| Image shifts to one side | Changes not symmetrical | Start by applying the same treatment on both sides |
| Speaker blamed | No lift test done | Start by lifting the speakers thirty centimetres and listening again |

## Exercises and acceptance criteria
Exercise one: play short notes at the centre and note the midrange with your head up and down. Pass: you can say which note thickens and thins and explain the changing path. Exercise two: make one change only — raising the speakers — and compare the notch before and after. Pass: you can say a moving notch proves reflection. Exercise three: list each of the four surfaces with its symptom and treatment. Pass: your judgement matches the table and you can say why symmetry matters. Exercise four: treat one notch with EQ and then by changing the path. Pass: you can explain why EQ cannot remove a time-based notch. Pass all four and you can treat desk reflection as a checkable placement problem.

## Related entries

See also: [[glossary:comb-filtering]], [[glossary:nearfield-monitor]], [[glossary:monitoring]], [[instrument:digital-piano]].
:::

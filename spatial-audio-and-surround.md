---
id: spatial-audio-and-surround
site: prod
cat: A9
title: 空间音频与环绕声
title_en: Spatial Audio and Surround
summary: 环绕先决定听者站在哪，再决定声音放在哪。
summary_en: Surround first decides where the listener stands, then where each sound sits.
level: standard
tags: [配乐, 空间音频, 环绕声, 声床, 下混]
tags_en: [scoring, spatial audio, surround, beds, downmix]
alias: [空间音频, 环绕声, 沉浸声, spatial audio, surround sound]
links:
  - "[[glossary:stereo-technique]]"
  - "[[glossary:panning]]"
  - "[[glossary:phase]]"
  - "[[period:contemporary]]"
instances:
  - oga-000009 | 海浪声与弦乐、小号同场，环境声床与前景的分层很清楚
  - oga-000021 | 弦乐、竖琴与定音鼓拉开距离，可听洞穴混响怎样造深度
  - pdmx-000269 | 管弦乐各声部有明确座位，适合判断前后层次与厅堂感
sources:
  - Holman, Tomlinson，Sound for Film and Television（Focal Press）— 环绕声与下混章节核对，未引用
  - Rumsey, Francis，Spatial Audio（Focal Press）— 双耳渲染与距离感章节核对，未引用
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 难在哪
环绕声不是把乐器分到四周。它先要回答听者站在哪里，再决定每个声音放在哪一层，否则只是更宽的立体声。

## 为什么这样有效
影院与游戏常用声床加对象的结构。声床负责环境与音乐，对象负责需要定位的事件。五点一声道里，前置负责对白与主音乐，侧后置负责环境，低频通道只放二十到八十赫兹。双耳渲染用头相关传输函数，把声道折叠成两只耳朵。距离感来自直达与混响比、高频吸收与早期反射，而不是音量。

## 参数与取舍
对白与主旋律永远在前。环境声放后与顶，移动要平滑，避免跳过扬声器。低频通道不做主要低频，否则下混会失衡。做完必须检查立体声与单声道下混，确认深度与对白仍然成立。顶部声道用来做高度，不要拿来重复前排。

## 耳朵要抓的点
前后层次是否清楚，移动是否连续，下混后是否还有深度，对白是否被环境盖住。

```audiolab
{"type":"instrument","gm":"String Ensemble 1","synth":"bowed","phrase":["C3","G3","E4","B4","G4","C3"],"label":"跨越音区的弦乐","label_en":"Strings spanning the registers","hint":"先听高低音的距离，再想象同一素材放在前方与后方时远近怎样变化","hint_en":"Hear the distance between low and high notes, then imagine the same material placed front and rear"}
```

## 容易弄错的
以为声道越多越好。没有内容设计，更多声道只会更乱。环绕也不等于声音从后面来，后方的主要职责是环境与包围感。

## 读者前提与学习目标：这是什么
读这一节前，你只需要知道声音可以放在听者前方、后方与上方，不必先学矢量计算。你要先分清三件事：声床负责环境与音乐，对象负责需要定位的事件，下混是把多声道折回立体声或单声道的检查。学完应该能回答三个问题：环绕声为什么要先决定听者站在哪里；距离感为什么不能靠音量制造；以及怎样用一次下混检查深度和对白是否还成立。下面的二十到八十赫兹与五点一声道都是起点和示例，用来建立尺度感，不是固定配方；真正的判断要回到你自己的回听。本节之后的所有判据都围绕三条线：前后层次是否清楚、移动是否连续、下混后深度是否保住。

## 为什么这些判据成立
环绕声不是把乐器分到四周，它先要回答听者站在哪里，再决定每个声音放在哪一层，否则只是更宽的立体声；这说明定位是相对听者的，先定听者位置才有前后与高度可言。影院与游戏常用声床加对象的结构，是因为环境与音乐可以整体铺开，而需要定位的事件必须单独控制；把两者混在一起，环境会被对象牵着走。五点一声道里前置负责对白与主音乐，侧后置负责环境，低频通道只放二十到八十赫兹，这条分工保证了对白始终在最清楚的位置。低频通道不做主要低频，是因为下混时它会被折进其他声道，主要低频放在那里会让下混失衡。双耳渲染用头相关传输函数把声道折叠成两只耳朵，所以耳机上也能听到空间，但依赖的是头部相关线索而不是扬声器摆位。距离感来自直达与混响比、高频吸收与早期反射，而不是音量；只把声音调小，听者会判断为更远还是更轻并不可靠。对白与主旋律永远在前，环境声放后与顶，移动要平滑，避免跳过扬声器；顶部声道用来做高度，不要拿来重复前排，是因为高度线索一旦与前排重复，就会破坏前后层次。

```image
{"src":"assets/images/prod-spatial-audio-and-surround.svg","alt":"空间音频与环绕声的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Spatial Audio and Surround: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来
1. 先定听者位置，确认前置声道对准主要听音位，再决定每个声音放在哪一层。
2. 把环境与音乐铺成声床，把需要定位的事件单独设为对象，听两者是否互相牵制。
3. 把对白与主旋律放在前方，环境放后与顶，确认对白没有被盖住。
4. 让一个对象从前方平滑移动到后方，听它是否连续，有没有跳过扬声器。
5. 不在低频通道放主要低频，做一次立体声下混，确认低频没有失衡。
6. 再做一次单声道下混，确认深度与对白仍然成立。
7. 回到本页 audiolab，先听高低音的距离，再想象同一素材放在前方与后方时远近怎样变化。

## 具体案例
示例一：oga-000009 是海浪声与弦乐、小号同场，环境声床与前景的分层很清楚；先听海浪在哪一层，再听弦乐与小号是否始终在前。示例二：oga-000021 是弦乐、竖琴与定音鼓拉开距离，可听洞穴混响怎样造深度；注意深度来自混响与直达声的比例，不是把音量调小。示例三：pdmx-000269 是管弦乐各声部有明确座位，适合判断前后层次与厅堂感；听各声部的座位是否清楚，再想同一素材放到后方会怎样。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值，赫兹与声道数只是起点，结论必须来自你自己的回听。

## 失败案例与排查：哪里容易错
| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 以为声道越多越好 | 没有内容设计 | 先定声床与对象，再决定声道数 |
| 对白被环境盖住 | 对白没有留在前方 | 把对白与主旋律始终放在前 |
| 移动时声音跳过扬声器 | 对象位置跳变 | 让移动平滑连续，逐点回听 |
| 下混后低频失衡 | 主要低频放在低频通道 | 低频通道只放二十到八十赫兹，主要低频回前置 |
| 深度在下混后消失 | 前后层次只靠音量 | 改用直达混响比与早期反射造距离 |
| 顶部与前排重复 | 高度线索被复制 | 顶部只做高度，不重复前排 |

## 练习与验收标准
练习一：给一段素材分出声床与对象，说明各自放哪一层。验收：能说清分工，而不是把所有声音平均分到四周。练习二：做一个对象从前往后的平滑移动，检查是否跳过扬声器。验收：能听出移动连续，且对白始终在前。练习三：对同一段做立体声与单声道下混。验收：能确认深度与对白在下混后仍成立，低频没有失衡。三项全过，才算把环绕当成先定听者、再放声音的流程。

## 相关条目

进一步对照：[[glossary:stereo-technique]]、[[glossary:panning]]、[[glossary:phase]]、[[period:contemporary]]。
:::

::: en

```image
{"src":"assets/images/prod-spatial-audio-and-surround-en.svg","alt":"空间音频与环绕声的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Spatial Audio and Surround: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Where it gets hard
Surround is not about spreading instruments around the room. It first answers where the listener stands, then decides which layer each sound occupies; otherwise it is only wider stereo.

## Why it works
Film and games commonly use beds plus objects. Beds carry ambience and music; objects carry events that need a location. In 5.1, the front carries dialogue and main music, the sides and rear carry ambience, and the low-frequency channel takes only twenty to eighty hertz. Binaural rendering folds the channels into two ears with head-related transfer functions. Distance comes from the direct-to-reverb ratio, high-frequency absorption and early reflections, not from level.

## Settings and trade-offs
Dialogue and lead melody stay in front. Ambience goes to the rear and overhead, and movement must be smooth rather than jumping between speakers. Do not put the main bass in the LFE, or the downmix loses balance. Always check stereo and mono downmixes, confirming that depth and dialogue survive. Overhead channels create height; do not use them to duplicate the front.

## What the ear catches
Whether front-to-back layers are clear, whether movement is continuous, whether depth survives the downmix, and whether dialogue is covered by ambience.

```audiolab
{"type": "instrument", "gm": "String Ensemble 1", "synth": "bowed", "phrase": ["C3", "G3", "E4", "B4", "G4", "C3"], "label": "Strings spanning the registers", "label_en": "Strings spanning the registers", "hint": "先听高低音的距离，再想象同一素材放在前方与后方时远近怎样变化", "hint_en": "Hear the distance between low and high notes, then imagine the same material placed front and rear"}
```

## Common misconceptions
That more channels are better. Without content design, extra channels only add confusion. Surround also does not mean sound from behind; the rear exists mainly for ambience and envelopment.

## Prerequisites and learning goals: what this is
Before reading, you only need to know that a sound can sit in front of, behind and above the listener; no vector maths is required. Separate three things first: beds carry ambience and music, objects carry events that need a location, and a downmix folds multichannel audio back to stereo or mono as a check. By the end you should answer three questions: why surround first decides where the listener stands; why distance cannot be made with level; and how a downmix checks whether depth and dialogue survive. The twenty-to-eighty-hertz range and the 5.1 layout below are starting points and examples for a sense of scale, not fixed recipes; real judgement returns to your own listening. Every criterion that follows turns on three lines: whether front-to-back layers are clear, whether movement is continuous, and whether depth survives the downmix.

## Why these criteria hold
Surround is not about spreading instruments around the room; it first answers where the listener stands, then decides which layer each sound occupies, otherwise it is only wider stereo. Positioning is relative to the listener, so there is no front, back or height until that point is fixed. Film and games use beds plus objects because ambience and music can be laid out as a whole while events needing a location must be controlled separately; merging the two lets the ambience be dragged around by the objects. In 5.1 the front carries dialogue and main music, the sides and rear carry ambience, and the LFE takes only twenty to eighty hertz; this division keeps dialogue in the clearest position. The LFE does not carry the main bass because a downmix folds it into other channels, and putting the main bass there unbalances the result. Binaural rendering folds channels into two ears with head-related transfer functions, so headphones can carry space too, but through head-related cues rather than speaker placement. Distance comes from the direct-to-reverb ratio, high-frequency absorption and early reflections, not from level; simply lowering a sound leaves the listener unsure whether it is farther away or just quieter. Dialogue and lead melody stay in front, ambience goes to the rear and overhead, and movement must be smooth rather than jumping between speakers. Overhead channels create height and should not duplicate the front, because copying height cues into the front row destroys the front-to-back layers.

## Executable steps: how to hear it
1. Fix the listening position first, confirm the front channels aim at the main seat, then decide which layer each sound occupies.
2. Lay ambience and music as beds, set events needing a location as separate objects, and hear whether the two pull on each other.
3. Put dialogue and lead melody in front, ambience to the rear and overhead, and confirm dialogue is not covered.
4. Move one object smoothly from front to back and hear whether the movement is continuous or jumps between speakers.
5. Keep the main bass out of the LFE, make a stereo downmix, and confirm the low end is not unbalanced.
6. Make a mono downmix as well and confirm depth and dialogue still hold.
7. Return to the audiolab on this page, hear the distance between low and high notes, then imagine the same material placed front and rear.

## A concrete case
Case one, oga-000009: sea waves, strings and trumpet share the scene, with the ambient bed and the foreground clearly separated; hear which layer the waves occupy, then check that the strings and trumpet stay in front. Case two, oga-000021: strings, harp and timpani are spread out and the cave reverb shows how depth is made; note that depth comes from the ratio of reverb to direct sound, not from turning the level down. Case three, pdmx-000269: the orchestral sections have clear seats and suit judging front-to-back layers and hall sound; hear whether those seats are distinct, then imagine the same material placed behind you. All three are in this page's instance list and can be re-listened to in the library; no measurement beyond what can be heard is given, the hertz figure and channel count are starting points only, and the conclusion must come from your own listening.

## Failure cases and troubleshooting: where it goes wrong
| Symptom | Likely cause | First check |
|---|---|---|
| More channels assumed to be better | No content design | Define beds and objects first, then decide the channel count |
| Dialogue covered by ambience | Dialogue not kept in front | Keep dialogue and lead melody in the front at all times |
| Sound jumps between speakers during movement | Object position changes in steps | Make movement smooth and listen through it point by point |
| Low end unbalanced after downmix | Main bass placed in the LFE | Reserve twenty to eighty hertz for the LFE and return the main bass to the front |
| Depth disappears after downmix | Front-to-back layers made with level alone | Build distance with direct-to-reverb ratio and early reflections |
| Overhead duplicates the front | Height cues copied into the front row | Use overhead only for height, not to repeat the front |

## Exercises and acceptance criteria
Exercise one: divide a passage into beds and objects and say which layer each occupies. Pass: you can explain the division rather than spreading everything evenly around the room. Exercise two: move one object smoothly from front to back and check for speaker jumps. Pass: you can hear the movement as continuous and the dialogue as still in front. Exercise three: make stereo and mono downmixes of the same passage. Pass: you can confirm that depth and dialogue survive and the low end stays balanced. Pass all three and you have treated surround as a process that fixes the listener first and places sounds second.

## Related entries

See also: [[glossary:stereo-technique]], [[glossary:panning]], [[glossary:phase]], [[period:contemporary]].
:::

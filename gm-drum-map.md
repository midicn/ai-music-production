---
id: gm-drum-map
site: prod
cat: B1
title: GM 鼓映射
title_en: GM Drum Map
summary: 第 10 通道的每个键号对应一件打击乐器，与音色号无关。
summary_en: On channel 10 each key number is a percussion instrument, and the program number has no say.
level: standard
tags: [MIDI, GM, 鼓, 键号]
tags_en: [MIDI, GM, drums, key number]
alias: [GM 鼓表, 鼓映射, 鼓键号, drum map]
links:
  - "[[instrument:drum-kit]]"
  - "[[glossary:midi-protocol]]"
  - "[[glossary:velocity]]"
instances:
  - groove-000007 | 闭镲 42 出现 128 次，底鼓 36 与军鼓 38 清晰可数
  - groove-000000 | 除 42、36、38 外还用了 22 键，后者不在 GM 鼓表里
  - oga-000013 | 底鼓 36 有 164 次，踩镲 44 有 83 次，闭镲 42 有 54 次
sources:
  - "https://midi.org/general-midi"
  - 通用 MIDI 规范对打击通道与键号的映射（MMA 公开规范）。
  - 本库鼓轨的键号统计，由本地 SMF 解析脚本核对，数值随文件而定
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="GM 鼓映射">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">GM 鼓映射</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">第 10 通道的每个键号对应一件打击乐器，与音色号无关。</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">问题</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">协议或消息</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">参数与做法</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">听什么</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">常见误解</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">读者前提与学习目标：这是什么</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">为什么这些判据成立</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">可执行步骤：怎么听出来</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">具体案例</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">失败案例与排查：哪里容易错</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
在鼓通道上，键号就是乐器名。写旋律的习惯到了这里要换一套。

## 问题

鼓没有音高，键号差一个，军鼓可能变成通鼓；把鼓写到别的通道，整套节奏会变成钢琴。

## 协议或消息

GM 把第 10 通道固定为鼓组，键号 35 到 81 各对应一件打击乐器。36 底鼓、38 军鼓、42 闭镲、46 开镲、49 吊镲、51 叮叮镲、39 拍手、37 边击。音源收到 Note On 就触发采样，通常忽略 Note Off。键号 22 一类不在 GM 表内，只出现在某些硬件的私有映射里。CC4 常用来控制踩镲踏板。

## 参数与做法

在 GM 模式下用第 10 通道，并按键号核对映射，例如 36 底鼓、38 军鼓、42 闭镲、46 开镲。音名的八度标法因软件而异，所以交换时同时写键号。检查开镲是否被闭镲截断、长音是否响应 Note Off、力度是否切换音色层；这些行为取决于鼓音源实现，不能只凭一张 GM 表推断。

## 听什么

42 与 46 的差别在尾音长短；36 与 35 的低频厚度不同；错一个键号，节奏型会立刻含糊。

## 常见误解

鼓通道也能写旋律，只是音源会按鼓键解释。第 10 通道不是第十轨。Note Off 对鼓通常没有意义。

```audiolab
{"type":"instrument","drum":"36","phrase":["36","38","42","36","38","46"],"label":"GM 鼓键参照","label_en":"GM drum-key reference","hint":"核对 36、38、42、46 的击打顺序；音色和止音行为取决于播放器选用的鼓音源。","hint_en":"Check the attack order of keys 36, 38, 42 and 46. Timbre and choking behaviour depend on the selected drum instrument."}
```

## 读者前提与学习目标：这是什么

前提：你知道 MIDI 有通道与键号，也知道 Note On 带力度。学完要能回答：鼓通道为什么不能用旋律的习惯写，键号错一会发生什么，交换文件时必须同时写哪两项。下面的键号是 GM 标准映射；止音、力度层与开镲截断取决于具体实现，必须实测。读完你应当能在一段鼓 MIDI 上核对三件事：通道是否为十，键号是否落在标准表内，力度是否切换了音色层。

## 为什么这些判据成立

GM 把第十通道固定为鼓组，键号三十五到八十一各对应一件打击乐器。三十六是底鼓，三十八是军鼓，四十二是闭镲，四十六是开镲，四十九是吊镲，五十一是叮叮镲，三十九是拍手，三十七是边击。音源收到 Note On 就触发采样，通常忽略 Note Off，所以写旋律时习惯的时值控制在这里失效。键号二十二一类不在 GM 表内，只出现在某些硬件的私有映射里，跨音源必然错位。CC4 常用来控制踩镲踏板，但不是所有音源都实现。音名的八度标法因软件而异，交换时同时写键号才不会歧义。键号二十二这类私有映射，换音源前先查说明书。

```image
{"src":"assets/images/prod-gm-drum-map.svg","alt":"GM 鼓映射的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for GM Drum Map: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤：怎么听出来

1. 把鼓轨设为第十通道，确认音源处于 GM 模式；其他通道上的鼓键会被解释成旋律音色。
2. 按键号核对映射：三十六底鼓、三十八军鼓、四十二闭镲、四十六开镲；把键号写在谱边，不只写音名。
3. 在目标音源上试一遍，检查开镲是否被闭镲截断、长音是否响应 Note Off、力度是否切换音色层。
4. 对比四十二与四十六的尾音长短，对比三十六与三十五的低频厚度；错一个键号，节奏型立刻含糊。
5. 回到本页 audiolab，核对三十六、三十八、四十二、四十六的击打顺序，再判断音色和止音行为。

## 具体案例

示例一：库里一段鼓轨中闭镲四十二出现一百二十八次，底鼓三十六与军鼓三十八清晰可数；这说明标准映射在文件里被稳定使用。示例二：另一段鼓轨除四十二、三十六、三十八外还用了键二十二，后者不在 GM 鼓表里，只在私有映射里出现；换音源时这一件会消失或变成别的声音，排查起点是先把它映射到最近的标准键。示例三：一段音乐里底鼓三十六有一百六十四次，踩镲四十四有八十三次，闭镲四十二有五十四次；密度差异说明力度层与开闭镲分工在起作用，起点是核对每一层的力度阈值。三例都说明：鼓轨的可核查对象是通道、键号与力度层，不是音名。

## 失败案例与排查：哪里容易错

| 现象 | 可能原因 | 排查起点 |
|---|---|---|
| 整套节奏变成钢琴 | 鼓写在非十通道 | 起点：改到第十通道 |
| 军鼓变通鼓 | 键号差一 | 起点：对照三十六、三十八、四十二逐键核对 |
| 换音源后声音消失 | 用了表外国键号 | 起点：把私有键号映射到最近的标准键 |
| 开镲被闭镲截断 | 音源实现止音 | 起点：错开两者时值，或查音源设置 |
| 力度没有层次 | 音源未实现力度层 | 起点：在目标音源上重测阈值 |
| 音名对不上 | 八度标法因软件而异 | 起点：交换文件时同时写数值键号 |

## 练习与验收标准

练习一：写一条四小节鼓型，用三十六、三十八、四十二、四十六，并在谱边标数值键号。验收：四键顺序与本页 audiolab 一致。练习二：在两套音源上播放同一条鼓轨，列出行为差异。验收：至少指出止音与力度层各一项。练习三：拿到一条含键号二十二的鼓轨，写出迁移到 GM 的起点方案。验收：能说明为什么它不在标准表内。三项全过，你就能把鼓轨当作一张可核查的映射表。

## 相关条目

进一步对照：[[instrument:drum-kit]]、[[glossary:midi-protocol]]、[[glossary:velocity]]。
:::

::: en

```svg
<svg viewBox="0 0 920 664" xmlns="http://www.w3.org/2000/svg" data-kb-diagram="structure" role="img" aria-label="GM Drum Map">
  <rect x="0" y="0" width="920" height="664" rx="14" fill="#FFFDF6"/>
  <rect x="0" y="0" width="920" height="8" rx="4" fill="#9C7A3C"/>
  <text x="36" y="48" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="20" font-weight="700" fill="#2A2724">GM Drum Map</text>
  <text x="36" y="76" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="12" fill="#6E6A64">On channel 10 each key number is a percussion instrument, and the program number has no say.</text>
  <line x1="36" y1="118" x2="884" y2="118" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="127" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="150" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">01</text>
  <text x="84" y="150" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">The problem</text>
  <rect x="36" y="175" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="175" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="198" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">02</text>
  <text x="84" y="198" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Protocol or message</text>
  <rect x="36" y="223" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="223" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="246" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">03</text>
  <text x="84" y="246" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Settings and practice</text>
  <rect x="36" y="271" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="271" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="294" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">04</text>
  <text x="84" y="294" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">What to listen for</text>
  <rect x="36" y="319" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="319" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="342" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">05</text>
  <text x="84" y="342" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Common misunderstandings</text>
  <rect x="36" y="367" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="367" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="390" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">06</text>
  <text x="84" y="390" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Prerequisites and learning goals: what this is</text>
  <rect x="36" y="415" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="415" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="438" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">07</text>
  <text x="84" y="438" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Why these criteria hold</text>
  <rect x="36" y="463" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="463" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="486" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">08</text>
  <text x="84" y="486" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Executable steps: how to hear it</text>
  <rect x="36" y="511" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="511" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="534" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">09</text>
  <text x="84" y="534" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">A concrete case</text>
  <rect x="36" y="559" width="848" height="34" rx="8" fill="#FFFDF6" stroke="#E9DCC6" stroke-width="1"/>
  <rect x="36" y="559" width="34" height="34" rx="8" fill="#9C7A3C"/>
  <text x="53" y="582" text-anchor="middle" font-family="system-ui,sans-serif" font-size="13" font-weight="700" fill="#FFFDF6">10</text>
  <text x="84" y="582" font-family="system-ui,PingFang SC,Microsoft YaHei,sans-serif" font-size="14" fill="#2A2724">Failure cases and troubleshooting: where it goes wrong</text>
  <text x="36" y="648" font-family="system-ui,sans-serif" font-size="10" fill="#6E6A64">本篇结构示意 · 依据本页小节标题生成</text>
</svg>
```
On the drum channel, a key number is an instrument name. Habit from melodic writing has to change here.

```image
{"src":"assets/images/prod-gm-drum-map-en.svg","alt":"GM 鼓映射的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for GM Drum Map: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Drums have no pitch, so one key off turns a snare into a tom, and a drum part sent to another channel becomes a piano line.

## Protocol or message

GM fixes channel 10 as drums, with keys 35 to 81 mapped to percussion. 36 is kick, 38 snare, 42 closed hat, 46 open hat, 49 crash, 51 ride, 39 clap and 37 side stick. An instrument triggers its sample on Note On and usually ignores Note Off. Keys such as 22 sit outside the GM table and appear only in private hardware maps. CC4 often controls the hi-hat pedal.

## Settings and practice

In GM mode, use channel 10 and verify key numbers such as 36 kick, 38 snare, 42 closed hi-hat and 46 open hi-hat. Octave names differ between applications, so include numeric keys when exchanging files. Check hi-hat choking, response to Note Off and velocity layers on the actual drum instrument rather than inferring all behaviour from a GM map.

## What to listen for

Closed hat 42 and open hat 46 differ in tail length. Kick 36 and 35 differ in low-end weight. One wrong key makes a pattern muddy at once.

## Common misunderstandings

The drum channel can hold melody, but the instrument reads it as drum keys. Channel 10 is not the tenth track. Note Off rarely matters for drums.

```audiolab
{"type":"instrument","drum":"36","phrase":["36","38","42","36","38","46"],"label":"GM drum-key reference","label_en":"GM drum-key reference","hint":"Check the attack order of keys 36, 38, 42 and 46. Timbre and choking behaviour depend on the selected drum instrument.","hint_en":"Check the attack order of keys 36, 38, 42 and 46. Timbre and choking behaviour depend on the selected drum instrument."}
```

## Prerequisites and learning goals: what this is

You know MIDI has channels and key numbers, and that Note On carries velocity. By the end you should answer: why a drum channel cannot be written with melodic habits, what a one-key mistake does, and which two things must be written together when exchanging files. Key numbers below are the GM standard map; choking, velocity layers and open-hat cutting depend on the implementation and must be tested. You should finish able to check three things in a drum track: whether the channel is ten, whether key numbers sit inside the standard table, and whether velocity switches layers.

## Why these criteria hold

GM fixes channel 10 as drums, with keys 35 to 81 mapped to percussion. Key 36 is kick, 38 snare, 42 closed hat, 46 open hat, 49 crash, 51 ride, 39 clap and 37 side stick. An instrument triggers its sample on Note On and usually ignores Note Off, so the note-length control you use for melody stops working here. Keys such as 22 sit outside the GM table and appear only in private hardware maps, so they are certain to break across instruments. CC4 often controls the hi-hat pedal, but not every instrument implements it. Octave names for keys differ between applications, so numeric key numbers must travel with note names. Check the manual before switching instruments when a private key such as 22 is involved.

## Executable steps: how to hear it

1. Set the drum track to channel 10 and confirm the instrument is in GM mode; drum keys on other channels are read as melodic programs.
2. Verify the map by number: 36 kick, 38 snare, 42 closed hat, 46 open hat; write the numbers at the edge of the score, not just note names.
3. Test once on the target instrument: check whether the open hat is choked by the closed one, whether long notes respond to Note Off, and whether velocity switches layers.
4. Compare the tail of 42 with 46, and the low weight of 36 with 35; one wrong key makes a pattern muddy at once.
5. Return to the audiolab and check the attack order of 36, 38, 42 and 46 before judging timbre and choking behaviour.

## A concrete case

Case one, a drum track with closed hat 42 struck 128 times, where kick 36 and snare 38 are easy to count; the standard map is being used consistently. Case two, another track that uses key 22 in addition to 42, 36 and 38; key 22 is outside the GM table and exists only in a private map, so another instrument will lose it or turn it into something else, and the first check is to map it to the nearest standard key. Case three, a passage with kick 36 at 164 strikes, pedal hat 44 at 83 and closed hat 42 at 54; the density split shows velocity layers and open versus closed hats at work, and the starting point is to verify each layer's threshold. All three show that the checkable objects in a drum track are channel, key number and velocity layer, not note names.

## Failure cases and troubleshooting: where it goes wrong

| Symptom | Likely cause | First check |
|---|---|---|
| The pattern becomes piano | Drums written off channel 10 | Starting point: move to channel 10 |
| Snare becomes a tom | Key number off by one | Starting point: check 36, 38 and 42 key by key |
| Sound disappears on another instrument | Out-of-table key number used | Starting point: map the private key to the nearest standard key |
| Open hat cut off by closed hat | Instrument implements choking | Starting point: offset their durations or check the instrument settings |
| No velocity layers | Instrument does not implement them | Starting point: retest thresholds on the target instrument |
| Note names do not match | Octave naming differs between applications | Starting point: write numeric key numbers when exchanging files |

## Exercises and acceptance criteria

Exercise one: write a four-bar pattern using 36, 38, 42 and 46 with numeric keys at the edge of the score. Pass: the key order matches the audiolab. Exercise two: play the same drum track on two instruments and list behavioural differences. Pass: you name at least choking and velocity layers. Exercise three: take a track containing key 22 and write a starting plan to migrate it to GM. Pass: you can say why it is outside the standard table. Pass all three and you can read a drum track as a checkable map.

## Related entries

See also: [[instrument:drum-kit]], [[glossary:midi-protocol]], [[glossary:velocity]].
:::

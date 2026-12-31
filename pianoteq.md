---
id: pianoteq
site: prod
cat: C
title: Pianoteq 物理建模钢琴
title_en: Pianoteq
summary: 用模型算出来的钢琴，几十 MB、加载几乎瞬时，代价是 CPU 与近场真实感。
summary_en: A modelled piano that installs in tens of megabytes and loads instantly, paid for in CPU and close-mic realism.
level: core
tags: [钢琴, 物理建模, 虚拟乐器, 采样库]
tags_en: [piano, physical modelling, virtual instrument, sample library]
alias: [Pianoteq, Modartt, 建模钢琴, 物理建模钢琴]
order: 28
tool_kind: instrument
tool_vendor: Modartt
tool_form: 插件
tool_platforms: [macOS, Windows, Linux]
tool_price: 买断
tool_jobs: [编曲, 现场演出, 录音]
tool_verified: 2026-10-30
links:
  - "[[instrument:piano]]"
  - "[[instrument:digital-piano]]"
  - "[[glossary:velocity]]"
instances:
  - atepp-001114 | 肖邦叙事曲的 rubato 与大幅力度变化，是这类建模钢琴最常被拿来对照的独奏素材；这是该工具常见产出的参照（C1）
  - atepp-000195 | 德彪西《月光》的弱奏与踏板层次，用来检验模型的低力度响应；这是该工具常见产出的参照（C1）
  - atepp-000369 | 格里格夜曲的长句与半踏板，是判断共鸣与衰减是否自然的参照；这是该工具常见产出的参照（C1）
  - giantmidi-003263 | 萨蒂《裸体歌舞》的极弱与长持续音，最容易暴露模型在高频上的干净感；这是该工具常见产出的参照（C1）
sources:
  - 建模方式、版本分层与扩展乐器，对照厂商公开页面整理。
  - 授权与系统要求（厂商文档）。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
## 读者前提与学习目标

你需要一条 MIDI 钢琴轨、一个能调缓冲的宿主，以及一副能听清弱奏过渡的监听；不需要先懂物理建模，但要能弹出从很弱到很强的同一音。读完应当会做四件事：说清建模与采样在"弱奏跳层"上的差别；判断自己的项目要的是轻量还是近场质感；用一条起点流程完成"力度—踏板—CPU"三项验证；在表格里认出爆音、模型味、空间缺失与授权这几类失败并给出动作。写到的缓冲与参数都是起点：先把这条立住，才不会把"加载快"误当成"录音可用"。

## 能替你做完什么

给古典钢琴录音做替换或补录，不必找采样库。用 MIDI 重新演一遍旧录音，保留原来的速度与分句。给独奏钢琴 demo 做出可判断的演奏层次。给教学或排练做慢速版本，不改音高。用电钢、竖琴、钢片琴扩展音色做配器色彩。它也能给作曲者当练琴与试奏工具，录音前用它定速度与分句。它也常被用来给视频配乐里的钢琴做快速草稿。在低配笔记本上跑钢琴，不占采样盘。现场用独立版当轻量钢琴。

适用场景的判据：磁盘与内存紧张、需要反复试奏、或要连续控制力度而不跳层时，它的优势最大；成品要以近场录音质感取胜、或需要现成多麦克风位置时，采样库更直接。选型看的是"要模型的可控还是要采样的质感"，不是体积数字。

## 它怎么工作

物理建模：琴弦、琴槌、共鸣板、踏板各自是模型，按键时实时算出声，不读采样。模型按琴槌击弦的位置与速度计算，弱奏不会像采样那样跳层；不同琴型是同一引擎换参数与脉冲响应。参数改动随预设保存。参数可调琴槌硬度、弦长、共鸣、麦克风位置；踏板支持半踩。独立版与插件都能用，MIDI 响应细。

这套结构的关键在于"实时算"：音量与音色来自参数而不是采样层，所以力度过渡连续，但也意味着 CPU 是持续成本。把琴槌硬度与麦克风位置作为起点，先确认弱到强的过渡，再决定要不要动共鸣；半踏板是它与采样库分工最明显的地方，值得单独验证。

```image
{"src":"assets/images/prod-pianoteq.svg","alt":"Pianoteq 物理建模钢琴的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pianoteq: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

第一步，在 atepp-000195《月光》这类弱奏素材上，把力度从最弱到最强扫同一个音，起点不加混响，听过渡有没有台阶；这是建模最直接的验证。第二步，把琴槌硬度作为起点，往软和硬各动一点，听音头是变钝还是变亮；只动这一个参数。第三步，在 atepp-000369 这类长句上试半踏板，起点踩下一半，听尾音是否比全踩更短、比不踩更长。第四步，在 atepp-001114 这类大幅力度变化的叙事曲上做一次 rubato，起点保持原速框架，只推某一句的速度，听分句是否还自然。第五步，在 giantmidi-003263 这类极弱长音上听高频，起点用默认设置，听是否过于干净；再决定是否加一点空间。第六步，把缓冲作为起点从大往小调，边弹边听有没有爆音；找到稳定工作点。第七步，在独立版里存好现场预设，确认切换场景时音色不变。每步只改一处，改完回听一次。

## 具体案例

库里的四条都能作为核查参照，但都不是 Pianoteq 的工程文件。atepp-001114 是肖邦叙事曲，rubato 与力度变化都大：用它检验演奏层次，起点保持速度框架，只推一句，听分句是否还成立。atepp-000195 是德彪西《月光》，弱奏与踏板层次细：用它检验低力度响应，起点从最弱扫起，听过渡有没有台阶。atepp-000369 是格里格夜曲，长句与半踏板多：用它判断共鸣与衰减是否自然，起点踩下一半听尾音长度。giantmidi-003263 是萨蒂《裸体歌舞》，极弱与长持续音：用它暴露模型在高频上的干净感，起点不加混响，听是否过于干燥。这些曲目提供可听参照，不能替你判断自己机器的 CPU 余量。

## 怎么听出来

把验证集中在三个听点上。第一听过渡：同一个音从弱到强逐级弹，起点不加混响，听有没有突然变亮的台阶；有台阶说明力度跳层，要回查采样库路线。第二听尾音：用半踏板与全踏板各收一次句尾，起点保持力度不变，听尾音长度是否落在两者之间；半踏板不起作用就先查参数映射。第三听稳定：把缓冲从大往小调，起点边弹和弦边听有没有爆音；一出现爆音就退回上一档，别在现场冒险。三处都听清了，再判断要不要把它用在录音里。

## 哪里会坑你

第一，CPU：复音多、共鸣与半踏板开启时负载高，缓冲设小容易爆。第二，音色偏干净：近场细节与录音室采样钢琴不同，独奏对比会听出模型味。第三，房间里没有真实厅堂，要自己加混响；想要现成的近、中、远麦克风，得上 Standard 或 Pro。第四，扩展乐器另购，型号多，按项目挑。第五，授权绑定账户，转售与转让受限。第六，大版本升级收费，旧工程的参数要重调。第七，快速重复音与极端强奏的瞬态不如顶级采样库自然。第八，独立版的工程管理与 DAW 不同，现场要提前存好预设。

补充两条判断：先在一首短曲上确认力度过渡与缓冲稳定，再决定要不要做正式录音；如果成品要靠近场质感取胜，先与采样库做一次 A/B，再决定用哪一条路线。

## 失败案例与排查

下面几种情形在建模钢琴里最常见。左列是听到的或遇到的现象，中列是被忽略的环节，右列是可执行的核查动作。

| 症状 | 更可能的原因 | 下一步核查 |
|---|---|---|
| 弹和弦时出现爆音 | 缓冲设得过小 | 把缓冲退回上一档，重弹一次 |
| 弱奏到强奏有台阶 | 力度响应没调好或路线不合适 | 起点不加混响，只扫力度再听 |
| 听起来过于干净、像模型 | 近场细节不是模型的强项 | 与采样库做 A/B，再决定是否加空间 |
| 没有厅堂感 | 模型不含真实房间 | 自己加混响，或选带多麦克风的档位 |
| 半踏板不起作用 | 参数映射或控制设置不对 | 起点踩下一半，核对映射再听 |
| 快速重复音不自然 | 瞬态不如采样库 | 换演奏法或改用采样路线 |
| 换机器后音色变了 | 版本升级改了参数 | 核对版本，重调预设 |
| 现场切换场景后音色丢失 | 独立版预设没提前存 | 出门前存好预设并复核一次 |

## 换成什么

要采样钢琴的质感，换 Kontakt 钢琴库或 Keyscape；要舞台电钢，换 Nord 类硬件或 Arturia 的采样电钢；只要轻量运行，Stage 版够用。取舍判据：磁盘与内存紧张、要连续力度控制，留在建模路线；要近场录音质感，看采样库；要舞台电钢的手感，看硬件；只要轻量试奏，Stage 版足够。它常与混响、EQ 搭配，补空间与亮度。

## 先学三件事

先学麦克风与琴槌参数、半踏板、CPU 与缓冲设置。先在一段 8 小节的古典片段里对比，再读这里的钢琴、数码钢琴、力度三篇。把这三件事当成一条验证链：过渡连续、踏板可控、缓冲稳定，才算真正用起这件乐器。

## 练习与验收标准

验收看动作，不看说法。第一，能说清建模与采样在弱奏跳层上的差别。第二，能扫出一条无台阶的力度线。第三，能说明半踏板与全踏板的听感差别。第四，能找到不爆音的缓冲工作点。第五，能与采样库做一次 A/B 并说出各自适合什么。第六，能在表格八种情形里认出至少三种并给出动作。六项里做到五项，就可以把 Pianoteq 用进自己的编曲或现场；做不到的回到对应那一节。

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","B4","C5"],"label":"模型钢琴的一条短句","label_en":"A short line on the modelled piano","hint":"先听弱到强的过渡是否连续，再想采样库会在哪里断层","hint_en":"Hear whether the soft-to-loud transition is continuous, then ask where samples would step"}
```

## 相关条目

进一步对照：[[instrument:piano]]、[[instrument:digital-piano]]、[[glossary:velocity]]。
:::

::: en

```image
{"src":"assets/images/prod-pianoteq-en.svg","alt":"Pianoteq 物理建模钢琴的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Pianoteq: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Prerequisites and learning goals

You need a MIDI piano track, a host with adjustable buffer and monitors that reveal soft-to-loud transitions; you do not need physical modelling first, but you must be able to play the same note from very soft to very loud. By the end you should be able to say how modelling and sampling differ at soft-velocity steps; judge whether your project wants light weight or close-mic realism; run one starting workflow across dynamics, pedal and CPU; and recognise crackles, the modelled sound, missing space and licence failures in the table and name an action for each. Buffers and parameters below are starting points. Fix that idea first or "loads instantly" will keep being mistaken for "ready to record".

## What it finishes for you

Replace or patch a classical piano recording without hunting for a sample library. Give a solo piano demo playing levels that can be judged. Add electric piano, harp or celesta models as orchestral colour. It also works as a practice and audition instrument, setting tempo and phrasing before a recording. Run a piano on a modest laptop without a sample drive. Use the standalone build as a light live piano.

State the selection criterion: the advantage is greatest when disk and RAM are tight, when you need repeated auditioning, or when dynamics must stay continuous without layer steps; when the finished piece depends on close-mic recording texture or ready-made multi-microphone positions, a sample library is more direct. Choose between controllable modelling and sampled texture, not by the size number.

## How it works

Physical modelling: strings, hammers, soundboard and pedals are each a model, and sound is computed as keys are pressed rather than read from samples. The model calculates hammer position and velocity, so soft playing does not step between layers, and different piano models are the same engine with new parameters and impulse responses. Changes are saved with the preset. Hammer hardness, string length, resonance and microphone position are adjustable, and the pedal supports half-pedalling. Both standalone and plugin builds work, with fine MIDI response.

The key of this structure is "computed in real time": level and timbre come from parameters rather than sample layers, so the dynamic transition is continuous, but CPU is a standing cost. Take hammer hardness and microphone position as starting points, confirm the soft-to-loud transition first, then decide whether to touch resonance; half-pedalling is where the division from sample libraries is clearest, so check it on its own.

## Executable steps

First, on a soft passage like Debussy's Clair de lune in atepp-000195, sweep one note from softest to loudest with no reverb at a starting point and hear whether steps appear; this is the most direct check of modelling. Second, take hammer hardness as a starting point and move it slightly softer and harder, hearing whether the attack dulls or brightens; change only that parameter. Third, try half-pedalling on a long line like atepp-000369, pressing halfway as a starting point and hearing whether the tail is shorter than full pedal and longer than none. Fourth, take a rubato pass on a Ballade with wide dynamics like atepp-001114, keeping the original tempo frame as a starting point and pushing only one phrase. Fifth, listen to the top end on an extremely soft long tone like Satie's Gymnopédie in giantmidi-003263 with default settings and hear whether it sounds too clean before adding space. Sixth, move the buffer from large to small as a starting point while playing and listening for crackles, and find a stable working point. Seventh, save live presets in the standalone build and confirm the tone holds across scene changes. Change one thing at a time and play back after each.

## Concrete cases

All four references work as checks, but none is a Pianoteq project. atepp-001114 is a Chopin Ballade with wide rubato and dynamics: use it for playing levels, keeping the tempo frame and pushing one phrase to see whether the phrasing holds. atepp-000195 is Clair de lune with fine soft dynamics and pedalling: use it for low-velocity response, starting from the softest and hearing for steps. atepp-000369 is a Grieg nocturne with long lines and half-pedalling: use it to judge natural resonance and decay, pressing halfway and hearing the tail. giantmidi-003263 is Satie's Gymnopédie with extreme softness and long tones: use it to expose the model's clean top end with no reverb at a starting point. These tracks provide playable references; they cannot measure your own CPU headroom.

## What to listen for

Place the check at three listening points. First the transition: play one note from soft to loud in steps with no reverb at a starting point and hear whether a sudden brightening appears; a step means velocity is jumping and the sampling route needs another look. Second the tail: end a phrase once with half pedal and once with full pedal, holding dynamics at a starting point, and hear whether the half-pedal tail sits between full and none; if half-pedalling does nothing, check the parameter mapping. Third stability: move the buffer from large to small while playing chords at a starting point and listen for crackles; at the first crackle, step back and do not risk it live. Once all three are clear, decide whether this belongs in a recording.

## Limits and traps

CPU comes first: high polyphony with resonance and half-pedalling is expensive, and small buffers crackle. The tone is clean, and close detail differs from a studio sample piano, so a solo comparison reveals the model. There is no real hall in the box, so reverb must be added; ready-made close, mid and far microphones require Standard or Pro. Additional instruments are sold separately, and a full set is a large collection to manage. Licences are account-bound with restricted resale and transfer. Major upgrades are paid, and old project settings need re-dialling. Fast repeated notes and extreme fortissimos are less natural than a mature sample library. The standalone build manages sessions differently from a DAW, so live presets must be saved in advance. Two more: confirm continuous dynamics and a stable buffer on a short piece before a formal recording, and if the finished piece depends on close-mic texture, A/B against a sample library before choosing a route.

## Failure cases and troubleshooting

These are the detours most common with a modelled piano. The left column is what you hear or meet, the middle the overlooked link, the right an action you can take.

| Symptom | Likely overlooked cause | Next check |
|---|---|---|
| Chords crackle | Buffer is set too small | Step the buffer back and replay |
| Steps between soft and loud | Dynamic response is not set well, or the route is wrong | Sweep dynamics with no reverb at a starting point |
| Sounds too clean, like a model | Close detail is not the model's strength | A/B against a sample library, then decide whether to add space |
| No hall sound | The model contains no real room | Add reverb yourself or choose a tier with multiple microphones |
| Half-pedalling does nothing | Mapping or control setup is wrong | Press halfway at a starting point and verify the mapping |
| Fast repeated notes sound unnatural | Transients trail a sample library | Change articulation or switch to the sampling route |
| Tone changes on another machine | An upgrade changed parameters | Check versions and re-dial the preset |
| Live presets are lost after a scene change | Standalone presets were not saved | Save and verify presets before leaving |

## What to swap in

For sample-piano texture, use a Kontakt piano library or Keyscape; for a stage electric piano, a Nord-style instrument; for a light setup, the Stage edition is enough. The trade-off: when disk and RAM are tight and dynamics must stay continuous, stay with modelling; when close recording texture matters, look at a sample library; when stage feel matters, look at hardware; for light auditioning, Stage is enough. It pairs with reverb and EQ to add space and brightness.

## First three things

Learn microphone and hammer settings, half-pedalling, and CPU with buffer size. Then read the site's piano, digital piano, and velocity entries. Treat these three as one verification chain: continuous transition, controllable pedal and stable buffer.

## Practice and acceptance criteria

Judge actions, not claims. One: say how modelling and sampling differ at soft-velocity steps. Two: sweep a step-free dynamic line. Three: describe the audible difference between half and full pedal. Four: find a buffer point with no crackles. Five: A/B against a sample library and say what each suits. Six: recognise at least three of the eight situations in the table and give an action for each. Manage five of the six and Pianoteq is ready for arranging or live use; revisit the relevant section for the rest.

```audiolab
{"type":"instrument","gm":"Acoustic Grand Piano","synth":"struck","phrase":["C4","E4","G4","B4","C5"],"label":"模型钢琴的一条短句","label_en":"A short line on the modelled piano","hint":"先听弱到强的过渡是否连续，再想采样库会在哪里断层","hint_en":"Hear whether the soft-to-loud transition is continuous, then ask where samples would step"}
```

## Related entries

See also: [[instrument:piano]], [[instrument:digital-piano]], [[glossary:velocity]].
:::

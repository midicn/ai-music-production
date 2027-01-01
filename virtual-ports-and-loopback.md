---
id: virtual-ports-and-loopback
site: prod
cat: B1
title: 虚拟端口与回环
title_en: Virtual Ports and Loopback
summary: 虚拟端口在系统内造出 MIDI 线，回环把输出接回输入，方便软件互连。
summary_en: A virtual port is a MIDI cable inside the system, and a loopback returns an output to an input.
level: standard
tags: [MIDI, 虚拟端口, 回环, 路由]
tags_en: [MIDI, virtual port, loopback, routing]
alias: [虚拟 MIDI 端口, 回环, loopback, IAC]
links:
  - "[[glossary:midi-protocol]]"
  - "[[glossary:daw]]"
  - "[[instrument:software-synth]]"
instances:
  - pdmx-002317 | 16 个通道全满，30 条轨共用，第二个端口才有分流余地
  - pdmx-000143 | 31 条轨铺在 16 个通道上，端口元事件逐轨出现
  - pdmx-000799 | 43 条轨只用 15 个通道，合并时通道号最容易相撞
sources:
  - 操作系统虚拟 MIDI 端点与回环的通行做法（公开驱动文档）。
  - 端口元事件与多端口寻址的约定，参考SMF 规范。
updated: 2026-12-18
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
---

::: zh
两个软件都想当主机，或一台电脑要同时跑音序器与音源，物理接口就不够用。虚拟端口解决连线，回环解决自测。

## 问题

没有端口，软件之间只能靠导出文件传递。端口名选错，消息会进了另一个程序；回环接错，输出又回到自己，音符越积越多。

## 读者前提与学习目标

读这节前，你只要能在系统里看到 MIDI 端口列表，知道消息从一个软件发到另一个软件要经过一个名字；不必先写过驱动，也不必懂底层协议。读的时候建议先打开端口列表，把每一个名字对应到具体的软件，这样读到路由时可以直接对照。读完应做到四件事：说出虚拟端口与回环各自解决什么问题；判断端口名选错时消息会去哪里；在回环测试里确认一个音只回来一次；通道不够用时决定加端口，而不是继续压进 16 个通道。下面提到的通道数、端口数与轨数都是起点和示例，不是固定设置，换系统或换软件要重查。还要接受一个前提：每个端口仍只有 16 个通道，端口名才是路由地址，所以端口数不等于通道数。

## 协议或消息

虚拟端口是驱动在系统内注册的 MIDI 端点，一端出现在发送方，另一端出现在接收方。回环是把输出端直接接到输入端，消息原样返回。每个端口仍只有 16 个通道，端口名就是路由地址。合并会把多条流叠进一个端口，通道号相同的消息会相撞。

## 参数与做法

先建端口，再在两端选同一个名字。回环测试时发一个音，看是否只回来一次。多个软件共用时给端口加前缀。需要更多通道就加端口，不要把全部声部压进 16 个通道。关闭不用的端口，减少轮询。

```image
{"src":"assets/images/prod-virtual-ports-and-loopback.svg","alt":"虚拟端口与回环的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Virtual Ports and Loopback: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 可执行步骤

1. 在系统里建一个虚拟端口，确认它同时出现在发送方与接收方的端口列表里。
2. 在两端选同一个端口名，先发一个音，确认接收方收到，而且只收到一次。
3. 建一条回环，把自己的输出接回自己的输入，发一个音看它是否只回来一次。
4. 如果回来两次或越来越多，立刻断开回环，检查有没有自己接自己的重复路径。
5. 多个软件共用时给端口加前缀，按软件名区分，避免选错名字把消息送进别的程序。
6. 需要更多通道时加一个端口，而不是把全部声部压进原有的 16 个通道。
7. 合并多条流之前先核对各自的通道号，相同的号会相撞，必要时改号再合。
8. 最后关掉不用的端口以减少轮询，并重开工程确认路由设置还在。重开后先发一个音确认它只回来一次，再接回其他软件。

## 听什么

回环接错会形成消息风暴，音符越积越多。端口选错，推子会控制到另一条轨。

## 常见误解

虚拟端口不是插件。回环不是录音。端口数不等于通道数。

```audiolab
{"type":"instrument","gm":"Electric Piano 1","synth":"struck","phrase":["C4","E4","G4","B4"],"label":"两条线，两个世界","label_en":"Two lines, two worlds","hint":"听分层，再想它们本可以来自两个端口","hint_en":"Hear the layers and picture them arriving on two ports"}
```

## 具体案例

拿 pdmx-002317 做第一组对照：16 个通道全满，30 条轨共用，第二个端口才有分流余地；先把其中一部分轨迁到第二个端口，听分流后各轨是否还互相抢通道。每次只动一个设置，避免端口名、通道号和合并顺序一起变，导致听感变化无法归因。第二组用 pdmx-000143，31 条轨铺在 16 个通道上，端口元事件逐轨出现；跟着元事件逐轨看端口名，确认哪几条轨其实该走另一个端口。第三组用 pdmx-000799，43 条轨只用 15 个通道，合并时通道号最容易相撞；把两条流合进同一端口前先核对通道号，再听有没有音被顶掉。三首都列在本页实例里，可以在库中回听核查；这里不给任何超出听感的测量数值。

## 失败案例与排查

| 现象 | 可能原因 | 排查动作 |
|---|---|---|
| 消息进了另一个程序 | 端口名选错 | 在两端逐字核对端口名 |
| 音符越积越多 | 回环接成了自己接自己 | 断开重复路径，重发一个音确认只回一次 |
| 推子控制到另一条轨 | 通道号相撞 | 合并前改号，逐条核对通道 |
| 16 个通道不够用 | 把全部声部压进了一个端口 | 加端口分流，作为起点做法 |
| 接收方看不到端口 | 驱动没装或端口没建 | 先建端口，再在两端刷新列表 |
| 换系统后路由全丢 | 端口名依赖本机 | 记录端口前缀与映射，换机重配 |
| 关闭端口后软件报错 | 软件还指向已关的端口 | 先改指向，再关端口 |
| 合并后声音变薄 | 多条流互相覆盖 | 逐条单独听，再决定合并方式 |

## 练习与验收标准

练习一：建一个虚拟端口，在两端选同名后发一个音。验收标准是接收方只收到一次，而不是「大概收到了」。

练习二：做一条回环，故意接错一次再修好。验收标准是能描述音符越积越多时的听感，并说明怎么确认只剩一条返回路径。

练习三：用 pdmx-002317 的轨数试一次分流。验收标准是能说出第二个端口接了哪些轨，以及为什么不是继续挤在第一个端口。

练习四：用 pdmx-000799 做一次合并前的通道核对。验收标准是能找出相撞的通道号，并在改号后逐轨回听确认没有音被顶掉。

## 相关条目

进一步对照：[[glossary:midi-protocol]]、[[glossary:daw]]、[[instrument:software-synth]]。
:::

::: en
Two programs both want to be host, or a sequencer and a sound source share one computer. Virtual ports replace cables, and loopbacks make self-tests possible.

```image
{"src":"assets/images/prod-virtual-ports-and-loopback-en.svg","alt":"虚拟端口与回环的流程与核对点示意：按正文整理出 5 个环节，每步留下可复查的听感、参数或文件。","alt_en":"Workflow and checkpoint diagram for Virtual Ports and Loopback: 5 stages drawn from the article, with each stage leaving a checkable listening note, parameter or file.","caption":"自绘流程图：按正文的步骤整理，作为阅读与执行时的路线图。","caption_en":"Original diagram: stages drawn from the article as a reading and execution roadmap.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## The problem

Without ports, programs can only exchange files. A wrong port name sends messages into another application, while a miswired loopback returns the output to itself until notes pile up.

## Prerequisites and learning goals

You only need to see a MIDI port list on your system and to know that a message reaches another program through a name. You need not write a driver or understand the low-level protocol. By the end you should be able to do four things: say what a virtual port and a loopback each solve; work out where a message goes when the port name is wrong; confirm in a loopback test that one note returns once; and decide to add a port rather than squeeze everything into sixteen channels when channels run out. The channel, port and track counts below are starting points and examples, not fixed settings; recheck them on another system or program. Accept one premise too: each port still holds sixteen channels and the port name is the routing address, so port count is not channel count.

## Protocol or message

A virtual port is an endpoint registered by a driver, visible to a sender at one end and a receiver at the other. A loopback connects an output straight to an input, returning messages unchanged. Each port still holds sixteen channels, and the port name is the routing address. Merging stacks several streams into one port, where identical channel numbers collide.

## Settings and practice

Create the port first, then pick the same name at both ends. Send one note through a loopback and confirm it returns once. Prefix port names when several programs share them. Add a port when channels run out instead of squeezing every part into sixteen. Close unused ports to cut polling.

## Executable steps

1. Create a virtual port in the system and confirm it appears in both the sender's and the receiver's port lists.
2. Pick the same port name at both ends, send one note, and confirm the receiver gets it exactly once.
3. Create a loopback from your own output to your own input and send one note to see whether it returns once.
4. If it returns twice or keeps growing, disconnect the loopback immediately and look for a duplicate self-to-self path.
5. Prefix port names when several programs share them so a wrong choice does not send messages elsewhere.
6. Add a port when you need more channels instead of squeezing every part into the existing sixteen.
7. Before merging streams, check their channel numbers; identical numbers collide, so renumber where necessary.
8. Finally close unused ports to cut polling, and reopen the project to confirm the routing survived.

## What to listen for

A miswired loopback creates a message storm as notes pile up. A wrong port makes a fader move another track.

## Common misunderstandings

A virtual port is not a plug-in. A loopback is not a recording. Port count is not channel count.

```audiolab
{"type": "instrument", "gm": "Electric Piano 1", "synth": "struck", "phrase": ["C4", "E4", "G4", "B4"], "label": "Two lines, two worlds", "label_en": "Two lines, two worlds", "hint": "听分层，再想它们本可以来自两个端口", "hint_en": "Hear the layers and picture them arriving on two ports"}
```

## A concrete case

Use pdmx-002317 for the first comparison: all sixteen channels are full and thirty tracks share them, so a second port is the only room to split. Move some tracks to the second port and hear whether they still fight over channels. Next, pdmx-000143, with thirty-one tracks spread over sixteen channels and port meta-events appearing track by track; follow the meta-events to see which tracks really belong on another port. Third, pdmx-000799, with forty-three tracks on only fifteen channels, where merging makes channel numbers collide; check the numbers before merging two streams into one port and hear whether any note gets pushed off. All three are listed in this page's instances and can be re-listened to in the library; no measurement figures beyond what can be heard are given here.

## Failure cases and troubleshooting

| Symptom | Likely cause | Check |
|---|---|---|
| Messages reach another program | The port name is wrong | Check the name character by character at both ends |
| Notes pile up | The loopback feeds itself | Break the duplicate path and resend one note to confirm a single return |
| A fader moves another track | Channel numbers collided | Renumber before merging and check each track |
| Sixteen channels are not enough | Everything was squeezed into one port | Add a port to split the load as a starting point |
| The receiver cannot see the port | No driver or no port was created | Create the port first, then refresh both lists |
| Routing is lost on another system | Port names depend on the machine | Record prefixes and mappings and reconfigure after switching |
| A program errors after a port is closed | It still points at the closed port | Repoint it before closing |
| The merged sound is thinner | Streams overwrote each other | Listen to each alone, then decide how to merge |

## Exercises and acceptance criteria

Exercise one: create a virtual port, pick the same name at both ends, and send one note. The acceptance criterion is receiving it exactly once, not "roughly getting it".

Exercise two: make a loopback, miswire it on purpose, then fix it. The acceptance criterion is describing what piling-up notes sound like and how you confirmed there is only one return path.

Exercise three: try splitting the tracks of pdmx-002317 across ports. The acceptance criterion is naming which tracks went to the second port and why they were not left crowded on the first.

Exercise four: check channel numbers before merging pdmx-000799. The acceptance criterion is finding the colliding numbers and listening track by track after renumbering to confirm no note was pushed off.

## Related entries

See also: [[glossary:midi-protocol]], [[glossary:daw]], [[instrument:software-synth]].
:::

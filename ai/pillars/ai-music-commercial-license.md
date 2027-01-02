---
id: "pillars/ai-music-commercial-license"
site: "ai"
cat: "G"
title: "AI 音乐商用许可总览：四个本地模型的署名、营收门槛与交付清单"
title_en: "AI Music Commercial Licensing: Attribution, Revenue Thresholds and a Delivery Checklist for Four Local Models"
summary: "四个本地 AI 音乐模型的许可对比：署名、营收门槛与发布前核验清单。"
summary_en: "Licences of four local AI music models compared: attribution, revenue thresholds and a pre-release checklist."
level: "page"
tags:
  - "AI音乐"
  - "商用许可"
  - "版权"
  - "署名"
  - "合规"
tags_en:
  - "AI music"
  - "commercial licence"
  - "copyright"
  - "attribution"
  - "compliance"
alias:
  - "AI 音乐商用许可"
  - "AI 音乐版权"
  - "模型许可对比"
  - "AI music license"
  - "commercial use"
order: 1101
links:
  - "[[glossary:sync-license]]"
  - "[[glossary:music-copyright]]"
  - "[[glossary:royalty]]"
sources:
  - "https://huggingface.co/ACE-Music/acestep-v15-xl-turbo"
  - "https://huggingface.co/MiniMaxAI/MiniMax-Music3"
  - "https://huggingface.co/ACE-Music/ACE-Music-V1-Flash"
  - "https://huggingface.co/stabilityai/stable-audio-3-medium-base"
  - "https://github.com/midicn/local-ai-lyrics-song-music-mv-pipeline"
updated: 2027-01-02
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
content_type: article
---

::: zh
**先给结论：这四个本地模型都允许商用，但没有一个是“无条件、无限制、无需署名”的公有领域素材。** 它们分成三条路线：MIT 许可（ACE-Step 1.5 XL Turbo）、带营收门槛与界面署名要求的社区许可（MiniMax Music 3、ACE Music V1 Flash INT8、Stable Audio 3 Medium Base）。真正决定你能不能安全发布的，不是“能不能商用”这四个字，而是三件事：**你的年收入在哪一档、你的产品形态是不是对外提供音乐生成服务、你有没有把该写的署名写在用户看得见的地方**。

本文是编辑整理，不构成法律意见。许可条款会更新，正式交付前请以模型卡内的许可原文与快照哈希为准；midicn Studio 的逐模型许可卡与台账快照保存在开源仓 `local-ai-lyrics-song-music-mv-pipeline` 的 `music-studio/models/license-matrix.md` 与 `licenses/` 目录中。

## 一张表看懂四条许可路线

| 模型全名 | 许可名称 | 商用口径 | 关键门槛或义务 | 必须保留的署名 |
|---|---|---|---|---|
| ACE-Step 1.5 XL Turbo | MIT License | 无条件允许商用 | 分发权重或衍生品时保留版权与许可声明；建议标注 AI 生成 | 保留 MIT 声明，产品内不强制展示 |
| MiniMax Music 3 | MiniMax-Music3 Community License | 附条件允许商用 | 产品或服务界面显著展示模型名；年收入超过 2,000 万美元须事先书面授权；服务化须有防滥用措施 | 显著展示 “MiniMax-Music3” |
| ACE Music V1 Flash INT8 | ACE Music v1 Flash Community License Agreement | 附条件允许商用 | 年收入首次超过 50 万美元须 30 天内通知并按条款取得后续授权；对外音乐生成服务须另行书面授权；不得模仿真实歌手声音 | 展示 “ACE Music” 并链接 acemusic.ai |
| Stable Audio 3 Medium Base | Stability AI Community License | 附条件允许商用 | 年收入低于 100 万美元可免费商用；须在 stability.ai 注册；超过 100 万美元须企业授权；不得用输出去训练基础生成模型 | 显著展示 “Powered by Stability AI” 与 NOTICE |

这张表只是“一眼看懂”的索引。下面逐条解释它们对实际交付意味着什么，以及你不能忽略的边界条件。

## MIT 路线：ACE-Step 1.5 XL Turbo

ACE-Step 1.5 XL Turbo 的模型卡写明许可为 MIT，商业使用不设营收门槛，也没有附加的服务化限制。它最适合作为**快速试听、草稿迭代与批量同题对比**的起点：MIT 条款清晰，团队内部协作和对外交付时不需要额外申请，只要在分发模型权重或衍生模型时保留版权与许可声明即可。

但要注意两点。第一，**模型许可不等于输出自动获得独占版权**。AI 生成内容在不同法域和平台上的版权认定仍在变化，许可只说“作者允许你使用”，并不会替你保证“这段声音没有人跟你生成得几乎一样”。第二，**建议标注 AI 生成**。不标注通常不违反 MIT，但会在平台披露、客户合同和事实陈述上留下风险；把 AI 参与写进制作记录，比事后解释更省事。

## 社区许可：三种不同的条件，不要混为一谈

### MiniMax Music 3

MiniMax Music 3 允许商用，但把义务写得比较具体：如果你的产品、服务或界面向他人提供它生成的内容，须显著展示 “MiniMax-Music3”；你及关联方的年度总收入超过 2,000 万美元时，须事先取得书面授权；向第三方提供可生成输出的产品或托管服务，还要部署并维护防违规使用的技术与管理措施。换句话说，**个人或小团队做作品通常压力不大，真正需要提前评估的是“规模化对外提供生成服务”这件事**。

### ACE Music V1 Flash INT8

ACE Music V1 Flash INT8 的门槛是 50 万美元年收入：首次超过时须在 30 天内书面通知，并按条款在 90 天内完成后续授权安排。更需要注意的是服务化条款——如果产品以“按提示词或歌词生成音乐”为主要目的对外提供 API、SDK、推理托管或音乐生成网站，无论收入多少都要另行取得书面授权；但把生成能力嵌入游戏、视频编辑器或助手，以及纯人工按单交付成品且不开放自助生成，可能落入例外。许可还明确禁止模仿真实歌手声音和用输出训练其他模型。**同样叫“社区许可”，它的触发条件与 MiniMax 并不相同。**

### Stable Audio 3 Medium Base

Stable Audio 3 Medium Base 对个人和小型团队很友好：研究与非商用免费，个人及关联方合计年收入低于 100 万美元可免费商用，但须在 Stability AI 的社区许可页面注册；超过 100 万美元许可终止，要向企业团队申请授权。对外展示时须附许可副本与 NOTICE，并在网站、界面、博客或文档显著展示 “Powered by Stability AI”。它擅长器乐与氛围类素材，但做歌曲时仍要单独补足人声与歌词环节。

## 署名与披露怎么写

署名要写到“用户看得见”的位置，而不是只藏在仓库里。下面是可以直接改用的模板：

- **ACE-Step 1.5 XL Turbo**：在制作说明或说明文档写“本作品使用 ACE-Step 1.5 XL Turbo（MIT License）生成”；若随包分发权重，附 MIT 版权与许可声明。
- **MiniMax Music 3**：在发布页或产品界面的工具说明中写“音乐生成：MiniMax-Music3（MiniMax-Music3 Community License）”，不要只写在页脚的法律条款里。
- **ACE Music V1 Flash INT8**：写“Generated with ACE Music · https://acemusic.ai”，并附 NOTICE 文本；如果对外提供自助生成，先确认是否已取得服务化授权。
- **Stable Audio 3 Medium Base**：写“Powered by Stability AI”，附 Stability AI Community License 与 NOTICE；若把生成结果嵌入对外产品，确认年收入档位并完成注册。
- **AI 披露**：面向公众发布时建议加一句“本作品含 AI 生成内容，已由人工编辑、筛选与后期处理”。这不是把自己说得更“真”，而是把事实说清楚。

## 从生成到交付：发布前核验清单

1. **确认模型与版本**：记录模型全名、权重文件哈希、seed、BPM、调性、时长和当时使用的提示词；不要只写“用了某模型”。
2. **拉取许可快照**：保存模型卡许可原文、NOTICE 文件、抓取日期与 sha256；midicn Studio 的台账会在每批生产时保存快照，复现或交付时一并归档。
3. **对照收入档位**：Stable Audio 3 的 100 万美元、ACE Music 的 50 万美元、MiniMax 的 2,000 万美元是三条不同的线；团队要按“你及关联方合计年收入”确认，而不是只看个人。
4. **检查产品形态**：你是交付一首成品，还是让人输入提示词自助生成？两者的服务条款不同；ACE Music 对“音乐生成服务”的授权要求最严格。
5. **检查人声与肖像**：不得模仿真实歌手、名人或第三方的声音；不要用真人声线做“AI 翻唱”后声称已获授权。
6. **检查训练用途**：Stable Audio 3 与 ACE Music 的许可都限制用输出改进基础生成模型；不要把生成结果当作训练数据回灌。
7. **补齐可见署名**：把上节的署名模板放进发布页、视频简介或产品界面；同时保留 AI 生成披露与人工编辑说明。
8. **保留交付记录**：把许可快照、署名位置截图、生成参数和 QA 结果放进同一个交付档案；日后换人接手也能复核。

## 常见误区

- **“开源模型就是公共领域。”** 错。权重、代码、文本编码器可能分别适用不同许可；仓库代码是 Apache-2.0 不代表权重也是 Apache-2.0。
- **“能商用就等于能随便做网站。”** 错。ACE Music 和 MiniMax 对“对外提供生成服务”有额外条件，收入门槛与产品形态是两个独立判断。
- **“我在 README 里写了署名就够了。”** 对“界面显著展示”类要求往往不够。署名要放在普通用户不用打开 README 就能看到的位置。
- **“AI 生成的就没人拥有任何权利。”** 不能这么简化。你的编排、人工修改、剪辑与录制可能产生新的权利；是否受保护、能否排他，要看具体法域与材料贡献，不要向客户做绝对保证。

## 常见问题

### 我只是一名独立创作者，年收入不到 50 万美元，四个模型都能用来发作品吗？

通常可以按各自的许可条件使用：保留对应署名、附上许可声明、建议标注 AI 生成。但如果你做的是让陌生人输入提示词就能生成音乐的网站，ACE Music 仍然要求服务化授权，这与你的收入无关。

### 我可以把四款模型都用在同一首歌里，再按最严格的那一个署名吗？

不要自行“合并许可”。更稳妥的做法是逐轨记录哪个模型生成了哪个部分，按各自条件分别署名与保留声明；如果对外提供生成服务，先逐模型确认服务化条款，再决定是否上线。

### 商用许可能保证我的歌可以被平台收录或注册版权吗？

不能。模型许可解决的是“模型作者允许你使用”，不保证平台审核、第三方相似度投诉、商标或录音版权登记的结果。发布前按平台规则标注 AI 参与，保留生成记录，并根据你的使用方式咨询专业法律意见。

## 维护说明

本页核对日期为 2027-01-01，许可快照来自各模型卡与 midicn Studio 2026-12-29 抓取的文本；许可条款可能变化，引用前请打开来源链接复核。配套的[许可与使用边界](../../studio/license-and-use/)与[本地模型横评](../../local-music-model-bench-2026-12/)分别给出 Studio 的逐模型规则与实测对比。

### 关联条目

[[glossary:sync-license]]、[[glossary:music-copyright]]、[[glossary:royalty]]
:::

::: en
**Bottom line: all four local models allow commercial use, but none of them is unconditional, unlimited or attribution-free public-domain material.** They follow three routes: MIT (ACE-Step 1.5 XL Turbo) and conditional community licences (MiniMax Music 3, ACE Music V1 Flash INT8 and Stable Audio 3 Medium Base). What determines whether you can release safely is not the sentence “commercial use allowed”; it is three questions: **which revenue band you are in, whether your product is an external music-generation service, and whether the required attribution is visible where users can actually see it**.

This page is an editorial summary, not legal advice. Terms change; before delivery, check the licence text and snapshot hash stored in the open-source repository `local-ai-lyrics-song-music-mv-pipeline` under `music-studio/models/` and `music-studio/licenses/`.

## The four licence routes at a glance

| Model | Licence | Commercial use | Key threshold or duty | Required attribution |
|---|---|---|---|---|
| ACE-Step 1.5 XL Turbo | MIT License | Allowed without conditions | Keep copyright and licence notice when redistributing weights or derivatives | MIT notice; in-product attribution not mandatory |
| MiniMax Music 3 | MiniMax-Music3 Community License | Allowed with conditions | Display model name prominently; written permission above USD 20M annual revenue; safeguards for hosted services | “MiniMax-Music3” displayed prominently |
| ACE Music V1 Flash INT8 | ACE Music v1 Flash Community License | Allowed with conditions | Notify within 30 days after crossing USD 500K and arrange continued use; separate written licence for music-generation services; no real-singer voice imitation | Display “ACE Music” with a link to acemusic.ai |
| Stable Audio 3 Medium Base | Stability AI Community License | Allowed with conditions | Free commercial use below USD 1M annual revenue; register at stability.ai; enterprise licence above USD 1M; no training foundation models on outputs | “Powered by Stability AI” and the NOTICE text |

## MIT: ACE-Step 1.5 XL Turbo

ACE-Step 1.5 XL Turbo is released under MIT. Commercial use has no revenue threshold and no additional service restriction. It is a sensible starting point for fast drafts and batch comparisons: keep the copyright and licence notice when redistributing the weights or derivatives, and the licence is easy to explain to collaborators.

Two cautions remain. **A model licence is not an exclusivity guarantee**: it tells you the model author permits use, not that your output will never resemble someone else's generation. **Disclose AI involvement**: it is usually recommended rather than mandatory under MIT, but it prevents later disputes with clients and platforms.

## Community licences: three different sets of conditions

### MiniMax Music 3

MiniMax Music 3 permits commercial use subject to specific duties: display “MiniMax-Music3” prominently in products or services that expose generated output; obtain prior written permission when you and your affiliates exceed USD 20 million annual revenue; and deploy technical and management safeguards when offering a hosted generation service to third parties. For an individual track the burden is modest; for a scalable generation service, assess the terms before launch.

### ACE Music V1 Flash INT8

The revenue trigger is USD 500,000: notify within 30 days and secure continued authorisation within 90 days. More importantly, a product whose main purpose is generating music from prompts or lyrics — an API, SDK, hosted inference or music-generation site — requires a separate written licence regardless of revenue. Embedded use in games, video editors or assistants, pure human-delivered commission work without self-service generation, and free non-commercial research may fall under exceptions. The licence also forbids imitating real singers and training other models on outputs.

### Stable Audio 3 Medium Base

Free for research and non-commercial use; free commercial use for you and affiliates below USD 1 million annual revenue, with registration at stability.ai. Above that threshold the community licence terminates and an enterprise licence is required. Show “Powered by Stability AI”, include the licence copy and NOTICE. It is strongest for instrumental and atmospheric material; songs still need a separate vocal and lyric workflow.

## How to write the attribution

Put attribution where users can see it, not only in a repository:

- **ACE-Step 1.5 XL Turbo**: “Generated with ACE-Step 1.5 XL Turbo (MIT License)”; attach the MIT notice if weights are redistributed.
- **MiniMax Music 3**: “Music generation: MiniMax-Music3 (MiniMax-Music3 Community License)” on the release page or tool interface.
- **ACE Music V1 Flash INT8**: “Generated with ACE Music · https://acemusic.ai” plus the NOTICE text; confirm service licensing before offering self-service generation.
- **Stable Audio 3 Medium Base**: “Powered by Stability AI” plus the Stability AI Community License and NOTICE.
- **AI disclosure**: add a plain statement that the work contains AI-generated material edited and reviewed by a human.

## Pre-release checklist

1. Record the exact model name and version, weight hash, seed, BPM, key, duration, prompt and date.
2. Save the licence text, NOTICE files, retrieval date and sha256 in the release dossier.
3. Check the revenue band for you and your affiliates, not just the individual creator.
4. Check the product form: delivering a finished track is not the same as letting users generate their own.
5. Never imitate a real singer, celebrity or third-party voice.
6. Respect the no-training clauses of Stable Audio 3 and ACE Music.
7. Place the required attribution where it is visible, and keep screenshots in the dossier.
8. Archive the licence snapshot, attribution location, parameters and QA record together.

## Common misconceptions

- **“Open weights mean public domain.”** No. Code, weights and text encoders can carry different licences.
- **“Commercial use means I can launch any website.”** No. Hosted generation services have separate conditions.
- **“A line in the README is enough.”** Prominent-display clauses usually require visibility in the product interface.
- **“AI output has no rights at all.”** Human arrangement, editing and production may still matter; do not promise customers exclusivity.

## FAQ

### I am an independent creator earning under USD 500,000. Can I release music made with all four models?

Generally yes, subject to each licence's attribution, notice and disclosure duties. If you operate a self-service site where strangers generate music from prompts, ACE Music still requires a separate service licence regardless of revenue.

### Can I use several models in one song and rely on the strictest attribution?

Do not merge the licences by guesswork. Log which model produced each stem or layer, keep each licence notice, and review service obligations model by model before offering generation to third parties.

### Does a commercial licence guarantee platform acceptance or copyright registration?

No. It only records the model author's permission. Platform review, similarity claims, trademark and copyright registration depend on other rules and facts. Keep generation records and seek professional advice for high-risk uses.

## Maintenance note

Reviewed on 2027-01-01 against licence snapshots retrieved on 2026-12-29. Re-open the source links before relying on a clause. See also [Licence and use boundaries](../../studio/license-and-use/) and the [local model benchmark](../../local-music-model-bench-2026-12/).
:::

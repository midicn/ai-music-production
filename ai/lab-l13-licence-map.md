---
id: "lab-l13-licence-map"
site: "ai"
cat: "COURSE"
title: "第 13 课 · 授权地图：模型权重、训练数据、输出权属与平台条款"
title_en: "Lesson 13 · Licence Map: Model Weights, Training Data, Output Ownership and Platform Terms"
summary: "把「能不能用」拆成代码、权重、训练数据、平台条款、输入与输出六层逐项核对。"
summary_en: "Break 'can I use it' into six layers: code, weights, training data, platform terms, inputs and outputs, with a licence register."
level: "page"
tags: ["课程", "授权", "模型许可", "输出权属", "平台条款"]
tags_en: ["course", "licensing", "model licence", "output rights", "platform terms"]
alias: ["AI 音乐实验室第 13 课", "授权地图", "模型许可", "lab l13"]
order: 114
links: []
sources:
  - https://www.copyright.gov/ai/
  - https://creativecommons.org/licenses/
  - https://stability.ai/license
  - https://github.com/facebookresearch/audiocraft
  - https://github.com/facebookresearch/demucs
updated: "2026-12-17"
reviewed_on: 2026-12-17
next_review: 2027-06-15
freshness: current
source_level: B
---

::: zh

「这个模型能商用吗？」通常不能用一个「能」或「不能」回答。一个项目至少叠着六层权利：仓库代码、模型权重、训练数据、平台服务条款、你输入的素材、你生成的输出。任何一层没核对，商业交付都可能在中途出问题。这一课帮你把六层拆开、记录，并用一张表做出可复查的判断。

> 重要声明：本课是项目核对方法，不是法律意见，也不替代律师对你所在司法辖区和具体用途的判断。许可与条款会更新；文中例子以查阅日期为准，使用前必须回到官方原文核对。

## 学习目标

- 用六层框架拆解一个 AI 音乐项目的权利来源；
- 读懂代码许可、权重许可、平台条款中真正影响使用的条款；
- 区分「你可以使用模型」「你可以商用输出」「输出是否受版权保护」三个不同问题；
- 识别非商用权重、营收门槛、注册义务、署名/披露、再分发限制等红旗；
- 建立项目授权登记表，保存来源、版本、查阅日期与判断依据。

## 前置条件

- 完成第 2–3、10 课，已有一个真实项目与候选模型；
- 新建 `LICENSE-NOTES.md` 或 `licence-register.csv`；
- 准备一个待核对项目：包括模型/平台、参考素材、歌词、声音来源和计划用途（个人发布/广告/客户交付/SaaS）。

## 一、六层授权地图

```image
{"src":"assets/images/lab-licence-layers.svg","alt":"AI 音乐项目六层授权地图：代码、模型权重、训练数据、平台服务、输入素材、输出结果，以及每层要核对的问题。","alt_en":"Six-layer licence map for AI music projects — code, model weights, training data, platform service, inputs, outputs — with the question to check at each layer.","caption":"六层自上而下逐层核对：任何一层没有来源与结论，都先标黄或标红，而不是默认可商用。","caption_en":"Check the six layers from top to bottom: if a layer lacks a source and a conclusion, mark it yellow or red instead of assuming commercial use.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| 层 | 主要对象 | 谁给许可 | 会影响什么 | 常见误区 |
|---|---|---|---|---|
| 1. 代码 | 推理脚本、库、界面 | 代码仓库 LICENSE | 你能否使用、修改、分发软件 | 把代码 MIT/Apache 当成权重也能随便商用 |
| 2. 模型权重 | `.safetensors/.ckpt` 等权重 | 模型卡、`LICENSE_weights`、门控协议 | 你能否下载、运行、微调、再分发权重 | 以为「开源」等于无限制；忽略同一仓库不同 checkpoint |
| 3. 训练数据 | 模型学到的东西、数据说明 | 数据许可与法域规则，通常不直接给你 | 输出相似性、风格/声音风险、披露与合规 | 把「没被起诉」当「没风险」；忽略模型卡的数据说明 |
| 4. 平台服务 | 云端生成/托管/账号 | 服务条款、可接受使用政策、隐私政策 | 输入上传、输出使用、商用范围、数据留存、账号层级 | 用免费账号做商业项目；旧截图当新条款 |
| 5. 输入素材 | 歌词、参考音频、采样、真人声音 | 原权利人、授权合同、声音同意书 | 你能否把素材喂给模型、能否发布输出 | 「只参考一下」也上传；用未授权真人声音 |
| 6. 输出结果 | 生成的音频、分轨、工程 | 平台/模型许可 + 版权法 + 你的合同 | 你能否商用、署名、披露、再授权、维权 | 把「平台说归你」理解成「一定有版权、绝不侵权」 |

## 二、逐层怎么读

### 第 1 层：代码许可

- **MIT / Apache-2.0 / BSD**：通常允许商用、修改、分发，附带版权与许可声明；Apache-2.0 还含专利条款与变更说明义务。
- **GPL/AGPL**：分发修改版/网络服务时可能有开源义务；把模型权重和代码混在一起说时尤其容易混淆。
- **只写了仓库 LICENSE，没有权重说明**：不能自动推定权重也适用同一许可；去模型卡/权重页/README 找单独声明，找不到就列为待确认。

### 第 2 层：模型权重

逐项问：

1. **许可名称与版本**：MIT、Apache、CC BY-NC 4.0、CC BY-SA、自定义社区许可，还是「research only」？
2. **是否允许商业使用**：是 / 否 / 有条件（营收门槛、注册、单独企业许可）。
3. **是否允许修改与衍生**：量化、蒸馏、LoRA、合并权重是否算衍生？是否要求相同方式共享？
4. **是否允许再分发**：把权重放在产品、SDK、网盘、模型仓库前是否允许？是否要求附带许可与署名？
5. **使用限制**：禁止声音克隆、冒充、违法内容、特定行业用途等。

可查证示例（**查阅日期 2026-12-17，仅作阅读练习，使用前请回官方原文**）：

- **AudioCraft / MusicGen**：仓库文档写明代码 MIT；多个官方 MusicGen 权重标注 **CC BY-NC 4.0（非商业）**。这不代表所有模型或所有平台输出都一样，但用这些权重做商业项目时应高度谨慎，除非另行取得许可。
- **Stable Audio Open 1.0**：权重使用 **Stability AI Community License**；按该许可文本，研究与非商业免费，商业用途需注册，且主体年营收达到 100 万美元等因素会触发终止/需企业许可（具体以当前官方许可原文为准）。
- **ACE-Step v1**：官方模型页/仓库标注 **Apache-2.0**；不同后续版本可能采用不同许可，不能把 v1 的结论套到所有版本。
- **YuE 系**：不同版本、代码、权重与 README 的许可标注可能不同（如 Apache 代码、CC BY-NC 权重、创作者对输出的额外说明）。不要用「YuE 是开源」概括，逐版本看模型卡与 MODEL_LICENSE。
- **Demucs**：代码为 MIT；权重与训练数据（如 MUSDB 研究数据）的关系需单独核对，项目未给出普适商业豁免，不能只看代码许可下结论。

### 第 3 层：训练数据

- 模型卡是否披露数据来源？是否包含授权音乐、CC 素材、抓取数据或未说明来源？
- 训练数据合法性与输出侵权风险是两件事：即使数据许可清楚，输出仍可能因提示而高度相似于既有作品；即使数据未披露，也不自动等于输出违法。
- 对声音/风格克隆、在世艺术家模仿、未公开素材，应额外审查；不要把「模型开放权重」当成「可以复制任何歌手」。
- 高风险商业项目可要求供应商提供数据处理说明、赔偿/保险或选择更可解释的模型；无法确认时记录为未决风险。

### 第 4 层：平台条款

云端工具的条款通常约束：账号资格、输入许可（你允许平台处理上传内容）、输出使用（是否商用、是否需署名）、数据留存与审核、禁止内容、账号终止与争议解决。

- 看清你实际订阅的计划：Free / Pro / Team / Enterprise 的权利可能完全不同；
- 核对「商业用途」定义是否覆盖你的场景：广告、客户交付、内部企业使用、转售、SaaS、API 封装的限制不同；
- 记录条款链接、查阅日期、账号计划；平台更新后重新核对；
- 不要把「平台允许你商用输出」与「输出一定享有版权」混为一谈。

### 第 5 层：输入素材

- 歌词：自己写的保留原稿；他人歌词、诗词、采样需授权；
- 参考音频：上传前确认许可与平台是否允许用于 AI 处理；
- 真人声音：取得可证明的同意（范围、期限、地域、商业/非商业、是否可修改、是否可再授权），并遵守平台声音政策；
- 采样包/音色库：看 EULA 是否允许用于 AI 训练/生成/商业发行。

### 第 6 层：输出结果

输出常见三个独立问题：

1. **合同/条款上你能不能使用**：平台可能授予你广泛使用权，但受条款限制（如不得用于违法、不得声称为真人原创等）；
2. **版权法上输出是否受保护**：不同法域对纯 AI 生成、人类创作贡献的要求不同；人类做了选择、编排、歌词、编辑，可能影响保护范围，但没有通行统一的全球答案（参考美国版权局 AI 报告等官方资料，并咨询本地专业人士）；
3. **是否可能侵犯第三方权利**：输出可能与既有旋律/录音/声音相似，平台通常不保证不侵权；高曝光商业发布前做好相似度检查、保留生成记录。

## 三、把三个问题分开回答

| 问题 | 例子 | 去哪找答案 |
|---|---|---|
| 我能用这个模型吗？ | 本地运行/微调/再分发权重 | 代码 LICENSE + 权重许可 + 模型卡 |
| 我能把输出用于商业项目吗？ | 广告、客户交付、流媒体发行 | 权重/平台许可 + 输入授权 + 商业条款 |
| 输出能被我独占并阻止别人使用吗？ | 申请版权、发 DMCA、授权独家 | 适用法域版权规则 + 人类贡献 + 合同约定，需专业意见 |

**不要用第二个问题的答案回答第三个问题。**「平台说输出归你」通常不代表你能对相似输出主张独占。

## 四、授权登记表模板

在 `LICENSE-NOTES.md` 或表格中逐行登记：

| 字段 | 填写内容 |
|---|---|
| 项目/阶段 | 例如 `ad30 / vocal` |
| 层 | 代码 / 权重 / 数据 / 平台 / 输入素材 / 输出 |
| 名称与版本 | 模型名 + revision，平台 + 套餐，素材文件名 |
| 来源 URL | 官方仓库/模型页/条款页 |
| 许可名称 | MIT / Apache-2.0 / CC BY-NC 4.0 / 自定义… |
| 查阅日期 | `2026-12-17` |
| 商业使用 | 允许 / 禁止 / 有条件（写清条件） |
| 条件与义务 | 署名、注册、营收门槛、相同方式共享、披露… |
| 待确认问题 | 没有证据的点，不写「应该没问题」 |
| 结论 | 绿色可用 / 黄色需确认 / 红色停用 |
| 证据存放 | 链接 + 截图/PDF 内部存档路径（如允许） |
| 复核日期 | 下次检查或发布前 |

## 五、常见红旗与处理

- **只写「开源」没有具体许可**：按黄色处理，找官方 LICENSE / 模型卡；找不到则不用于商业交付。
- **权重 CC BY-NC / research only**：商业项目默认按红色处理，换可商用模型或取得书面许可。
- **自定义社区许可有营收门槛/注册义务**：确认主体营收口径、是否需注册、是否可向客户交付；必要时法务/合规确认。
- **只有云端没有导出许可**：检查平台条款是否允许客户使用、是否要求署名、是否限制转售；把输出下载为可归档文件。
- **平台条款与模型权重由不同主体提供**：两者可能同时适用，逐层满足，而不是二选一。
- **来源不明的参考/声音**：立即停用；技术修改不能治愈来源问题。

## 本课练习

选你当前项目，完成一张至少 6 行的授权登记表：代码、权重、训练数据说明、平台、输入素材、输出用途各一行；每行写出证据 URL、查阅日期、商业结论（绿/黄/红）与待确认问题。然后回答：如果明天要把这个项目交给客户商用，哪一行是最大风险？

## 本课验收

- [ ] 我能画出六层授权地图，并区分代码、权重、平台条款与输出权利；
- [ ] 我完成了项目授权登记表，每行有来源、版本、查阅日期与结论；
- [ ] 我能说出至少一个「代码开源但权重非商用」或「社区许可有条件」的实例；
- [ ] 我把「能商用输出」与「输出有版权/可独占」分开回答；
- [ ] 我标出了项目中的红色/黄色项，并写了替代方案或待确认问题；
- [ ] 我没有把课程例子当法律意见，也没有用「大家都这么用」替代官方条款。

下一课把授权判断落成商业与非商业项目可执行的流程：署名、AI 披露、客户合同条款、交付边界和变更管理。

返回[栏目目录](../lab-index/)；上一课：[第 12 课 · 失败修复手册](../lab-l12-failure-repair/)。

## 输出调性核对与证据记录

以下听辨件由浏览器实时合成，用于对照概念，不是模型输出或处理前后对比。

```audiolab
{"type": "scale", "notes": ["C4", "D4", "E4", "G4", "A4", "C5"], "label": "C 大调五声音阶", "label_en": "C major pentatonic", "hint": "浏览器合成示意；核对输出与输入调性是否一致，并把音高、参数与许可记录一起归档。", "hint_en": "Browser-synthesised illustration; verify output matches input key and archive pitch, settings and licence evidence."}
```

:::

::: en

"Can I use this model commercially?" rarely has a yes/no answer. A project stacks at least six rights layers: repository code, model weights, training data, platform terms, your input assets and your output. Missing any layer can break a commercial delivery halfway. This lesson separates the six layers, records them and turns them into an auditable decision.

> Important: this is a project verification method, not legal advice and not a substitute for a lawyer's view on your jurisdiction and use. Licences and terms change; examples are dated and must be rechecked against official texts.

## Learning goals

- Break an AI music project into six rights layers;
- Read the clauses in code licences, weight licences and platform terms that actually affect use;
- Separate "I may use the model", "I may commercialise outputs" and "outputs are protected by copyright";
- Spot red flags: non-commercial weights, revenue thresholds, registration duties, attribution/disclosure, redistribution limits;
- Build a licence register with source, version, check date and reasoning.

## Prerequisites

- Lessons 2–3 and 10 complete, with a real project and candidate models;
- Create `LICENSE-NOTES.md` or `licence-register.csv`;
- One project to audit: model/platform, references, lyrics, voice source and intended use (personal release / ad / client delivery / SaaS).

## 1. The six-layer licence map

```image
{"src":"assets/images/lab-licence-layers-en.svg","alt":"Six-layer licence map for AI music projects — code, model weights, training data, platform service, inputs, outputs — with the question to check at each layer.","alt_en":"Six-layer licence map for AI music projects — code, model weights, training data, platform service, inputs, outputs — with the question to check at each layer.","caption":"Check the six layers from top to bottom: if a layer lacks a source and a conclusion, mark it yellow or red instead of assuming commercial use.","caption_en":"Check the six layers from top to bottom: if a layer lacks a source and a conclusion, mark it yellow or red instead of assuming commercial use.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

| Layer | Object | Who grants it | What it affects | Common mistake |
|---|---|---|---|---|
| 1. Code | Inference scripts, libraries, UI | Repository LICENSE | Whether you may use, modify, distribute the software | Treating MIT/Apache code as permission for weights |
| 2. Weights | `.safetensors/.ckpt` etc. | Model card, `LICENSE_weights`, gated agreement | Download, run, fine-tune, redistribute weights | "Open source" means unlimited; ignoring checkpoints |
| 3. Training data | What the model learned, data notes | Data licences and law; usually not a direct grant to you | Output similarity, style/voice risk, disclosure | "Not sued yet" as no risk; ignoring model-card data notes |
| 4. Platform service | Cloud generation/hosting/account | Terms of service, acceptable use, privacy policy | Uploads, output use, commercial scope, retention, tier | Free account for commercial work; old screenshots as current terms |
| 5. Inputs | Lyrics, references, samples, real voices | Rights holders, contracts, voice consent | Whether you may feed them in and release outputs | "Only referencing" while uploading; unauthorised real voices |
| 6. Outputs | Generated audio, stems, session | Platform/model licences + copyright law + your contracts | Commercial use, attribution, disclosure, sublicensing, enforcement | Reading "platform says you own it" as "copyrighted and non-infringing" |

## 2. How to read each layer

### Layer 1: code licence

- **MIT / Apache-2.0 / BSD**: usually allow commercial use, modification and distribution with notices; Apache-2.0 adds patent terms and change notices.
- **GPL/AGPL**: may impose open-source duties when distributing modified versions or providing network services; easy to confuse with weights.
- **Repository LICENSE without weight terms**: do not assume weights share the code licence. Check model card/weight page/README for a separate statement; if none, mark unresolved.

### Layer 2: model weights

Ask:

1. **Licence name and version**: MIT, Apache, CC BY-NC 4.0, CC BY-SA, custom community licence, "research only"?
2. **Commercial use**: yes / no / conditional (revenue threshold, registration, separate enterprise licence)?
3. **Modification and derivatives**: are quantisation, distillation, LoRA and merged weights derivatives? Share-alike?
4. **Redistribution**: may you ship weights in a product, SDK, file share or model repo? Must you include licence/attribution?
5. **Use restrictions**: voice cloning, impersonation, illegal content, industry limits?

Verifiable examples (**checked 2026-12-17; reading practice only; verify official texts before use**):

- **AudioCraft / MusicGen**: repo docs state code is MIT; several official MusicGen weights are marked **CC BY-NC 4.0 (non-commercial)**. Not every model or platform output is the same, but treat commercial use of these weights with great caution unless separately licensed.
- **Stable Audio Open 1.0**: weights use the **Stability AI Community License**; per its text, research/non-commercial is free, commercial use requires registration, and annual revenue at or above USD 1,000,000 can terminate the grant/require an enterprise licence (follow the current official text).
- **ACE-Step v1**: official model page/repo marks **Apache-2.0**; later releases may use other licences; do not generalise v1 to every version.
- **YuE family**: licences differ across releases, code, weights and README notes (e.g. Apache code, CC BY-NC weights, creator permission statements for outputs). Never collapse it into "YuE is open source"; check each model card and MODEL_LICENSE.
- **Demucs**: code is MIT; weights and training data (e.g. MUSDB research data) require separate checking; the project gives no blanket commercial clearance, so do not decide from the code licence alone.

### Layer 3: training data

- Does the model card disclose data sources: licensed music, CC material, scraped data, or undisclosed?
- Data legality and output infringement risk are separate: even licensed data can yield an output highly similar to an existing work from a prompt; undisclosed data does not automatically make outputs unlawful.
- Scrutinise voice/style cloning, living-artist imitation and private material; open weights do not mean "copy any singer".
- For high-risk commercial work, ask vendors for data-processing information or indemnities, or choose more explainable models; record unresolved risk when you cannot confirm.

### Layer 4: platform terms

Cloud terms usually govern account eligibility, input licence (permission to process uploads), output use (commercial, attribution), retention and moderation, prohibited content, termination and disputes.

- Read your actual plan: Free / Pro / Team / Enterprise can differ completely;
- Check the definition of commercial use against your case: ads, client delivery, internal enterprise use, resale, SaaS, API wrapping;
- Record terms URL, check date and plan; recheck after platform updates;
- "Platform permits commercial output" is not "the output is copyrighted".

### Layer 5: input assets

- Lyrics: keep drafts of your own; others' lyrics, poetry and samples need permission;
- Reference audio: confirm licence and whether the platform allows AI processing before upload;
- Real voices: obtain provable consent (scope, term, territory, commercial/non-commercial, modification, sublicensing) and follow voice policies;
- Sample packs/sound libraries: check the EULA for AI training/generation/commercial release.

### Layer 6: outputs

Three separate questions:

1. **May you use it under contract/terms?** A platform may grant broad use subject to limits (no illegal use, no false claim of human authorship);
2. **Is it protected by copyright?** Jurisdictions differ on purely AI-generated works and required human authorship. Human selection, arrangement, lyrics and editing may affect protection, but there is no single global answer (see official resources such as the US Copyright Office AI report, and consult local professionals);
3. **Could it infringe third-party rights?** Outputs may resemble existing melodies, recordings or voices; platforms rarely guarantee non-infringement. Check similarity and keep generation records before high-exposure commercial release.

## 3. Answer three questions separately

| Question | Example | Where to look |
|---|---|---|
| May I use this model? | Run locally, fine-tune, redistribute weights | Code LICENSE + weight licence + model card |
| May I use outputs commercially? | Ads, client work, streaming release | Weight/platform licence + input rights + commercial terms |
| Can I own and enforce exclusivity in outputs? | Register copyright, DMCA, exclusive licence | Local copyright rules + human contribution + contracts; get professional advice |

**Do not answer question three with question two.** "The platform says outputs belong to you" usually does not give you exclusivity against similar outputs.

## 4. Licence register template

Log in `LICENSE-NOTES.md` or a table:

| Field | Content |
|---|---|
| Project/stage | e.g. `ad30 / vocal` |
| Layer | Code / weights / data / platform / input / output |
| Name and version | Model + revision, platform + plan, asset filename |
| Source URL | Official repo/model page/terms |
| Licence name | MIT / Apache-2.0 / CC BY-NC 4.0 / custom |
| Date checked | `2026-12-17` |
| Commercial use | Allowed / forbidden / conditional (state condition) |
| Conditions/duties | Attribution, registration, revenue threshold, share-alike, disclosure |
| Open questions | No evidence → do not write "probably fine" |
| Verdict | Green usable / Yellow confirm / Red stop |
| Evidence | Link + internal copy/screenshot/PDF path where allowed |
| Review date | Next check or before release |

## 5. Red flags and handling

- **"Open source" with no specific licence**: treat as yellow; find official LICENSE/model card; do not use for commercial delivery without it.
- **CC BY-NC / research-only weights**: treat as red for commercial projects; switch to a commercially usable model or get written permission.
- **Custom community licence with revenue threshold/registration**: confirm revenue definition, registration and client delivery; escalate to legal/compliance if needed.
- **Cloud-only with no export permission**: check whether clients may use outputs, attribution duties and resale limits; download archivable files.
- **Platform terms and weight licence come from different parties**: both may apply; satisfy each, not either/or.
- **Unknown references/voices**: stop immediately; technical edits do not cure provenance.

## Exercise

Audit your current project with at least six register rows: code, weights, training-data notes, platform, input assets and output use. Each row needs evidence URL, check date, commercial verdict (green/yellow/red) and open questions. Then answer: if you hand this project to a client for commercial use tomorrow, which row is the biggest risk?

## Self-check

- [ ] I can draw the six-layer map and separate code, weights, platform terms and output rights;
- [ ] I completed a register with source, version, check date and verdict for every row;
- [ ] I can name at least one "open code, non-commercial weights" or "conditional community licence" case;
- [ ] I answer "commercial output" and "copyright/exclusivity" separately;
- [ ] I marked red/yellow items and wrote an alternative or open question;
- [ ] I did not treat course examples as legal advice or "everyone does it" as official terms.

Next, turn licence judgements into commercial and non-commercial workflows: attribution, AI disclosure, client contract clauses, delivery boundaries and change management.

Back to [the catalogue](../lab-index/); previous: [Lesson 12 · Failure and Repair Handbook](../lab-l12-failure-repair/).

## Output key check and evidence

This listening example is synthesised live in the browser for illustration; it is not model output or a before/after comparison.

```audiolab
{"type": "scale", "notes": ["C4", "D4", "E4", "G4", "A4", "C5"], "label": "C 大调五声音阶", "label_en": "C major pentatonic", "hint": "浏览器合成示意；核对输出与输入调性是否一致，并把音高、参数与许可记录一起归档。", "hint_en": "Browser-synthesised illustration; verify output matches input key and archive pitch, settings and licence evidence."}
```

:::

---
id: "lab-model-selection"
site: "ai"
cat: "I"
title: "模型选型对照实验"
title_en: "Model Selection Lab"
summary: "同一任务协议下一次只换一个候选，用记录表而不是名字比较模型。"
summary_en: "Swap one candidate at a time under a fixed task protocol and compare models by records, not by names."
level: standard
tags: ["模型选型", "单变量", "对照", "实测", "硬门"]
tags_en: ["model selection", "one variable", "controlled test", "measurement", "hard gates"]
alias: ["选型对照实验", "模型对照实测", "model selection lab"]
order: 317
links: []
instances: []
sources:
  - https://github.com/facebookresearch/audiocraft
  - https://github.com/facebookresearch/demucs
  - https://elevenlabs.io/docs/api-reference/music/compose
updated: 2027-01-02
tool_verified: "2026-11-29"
example_mode: "references"
example_basis: "本页以固定任务协议、一次只换一个候选入口的对照流程为证据，记录硬门结果、真实导出与条款链接；浏览器合成音与示意路线图不构成模型能力证据。"
reviewed_on: 2026-11-29
next_review: 2027-05-28
freshness: current
source_level: B
content_type: article
---

::: zh
## 本页的证据边界

候选能力以当前官方文档、账号实测导出与条款链接为准，不来自宣传口号、示例截图或浏览器合成音。浏览器合成只解释流程，不是模型输出，不能证明某候选能做或不能做某事。路线图是示意，不是任何产品的当前功能清单；易变的功能、套餐与处理地区按核验日 2026-11-29 记录，过期重核。不同账号档位或地区不算同一个候选，必须分开记录。

## 图示：先分路线再比名字

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 输入与变量

固定输入写清七件事：交付物全文、提示全文、非提示参数、随机种子、导出格式、账号档位与使用地区、核验日。变量只有一个，即候选入口本身：以同一任务协议换一个模型或部署路线。基线 A0 记为候选甲；B1 只换成候选乙；B2 从 A0 另起换成候选丙，不在乙上叠加参数或提示改动。若某候选不支持某项输入，记为不适用并说明原因，不悄悄改输入去迁就它。

## 记录字段

每轮至少记十二项：轮次编号、候选标识与模型版本、账号档位与地区、输入校验值、种子、非提示参数、六项硬门逐项是或否或未知、导出文件校验值、结构是否符合交付物、可编辑性、权利与条款链接、核验日。能力数字只在官方资料可核查时填写并标注来源链接；填不出就留空并写未知，不用估计值填空。记录表与导出一起归档，别人应能只凭记录表重跑。

## 上手操作

第一步，写死任务协议与评分口径，例如二十秒器乐、固定提示、固定种子、固定导出格式。第二步，用候选甲建立 A0，按固定条件导出两到三次，记录波动范围。第三步，只换候选乙得到 B1，提示、参数、种子、地区逐字不变。第四步，按同样条件导出 B1 两到三次，先过六项硬门，再按评分口径记录。第五步，从 A0 另起 B2 换候选丙，不叠加。第六步，把每轮写成通过、不通过或不确定。第七步，归档任务协议、记录表与全部导出文件。

## 常见故障定位

第一种，两个候选用了不同提示却当成候选对照；排查是回到同一任务协议，只换候选。第二种，把产品名当能力，看到熟悉名字就打高分；排查是先过硬门再看名字，评论里只引用可核查来源。第三种，把浏览器合成音当成候选输出证据；排查是只用真实导出做记录。第四种，把未知权利项记成通过；排查是未知一律暂停，补条款链接后再评。第五种，忽略账号档位与地区差异；排查是把它们写进候选标识，不同档位分开记录。

## 通过线与验收

判定规则在实验前写死：六项硬门全部为是或明确不适用；结构项在重复运行中同向；权利与条款字段无未知；每个能力数字都能指到官方文档；没有用浏览器合成音充当输出证据。全部满足才记通过。验收时核对输入校验值、种子、提示版本、档位与地区是否逐字一致。硬门口径见[选型方法](../choosing-a-tool/)，横向维度见[模型横向对照](../ai-model-matrix/)。

## 练习与交付

选三个候选与一份固定任务协议，做 A0、B1、B2 三轮，每轮重复三次，填完整记录表并附来源链接。交付任务协议、候选标识清单、记录表、全部导出与一页结论。通过标准是他人能凭记录表重跑并得到同一组硬门结果，结论限定在本任务与核验日，未知项未被当成通过。
:::

::: en
## Evidence boundary of this page

Candidate capability rests on current official documentation, account-level export tests and terms links, not on slogans, example screenshots or browser-synthesised sound. Sound synthesised in the browser illustrates the procedure only; it is not model output and cannot prove a candidate can or cannot do something. The route diagram is illustrative and is not a current feature list for any product; volatile features, plans and processing regions are recorded against verification date 2026-11-29 and rechecked when it passes. Different account tiers or territories are not the same candidate and must be recorded separately.

## Diagram: choose a route before comparing names

```image
{"src":"assets/images/model-family-tree.svg","alt":"云端闭源、开放权重和本地部署三条路线按输入、控制、交付、成本、隐私和适用场景并列比较，底部提示易变事实须核验。","alt_en":"Closed cloud, open-weight and local routes are compared across input, control, delivery, cost, privacy and fit, with a reminder to verify volatile facts.","caption":"自绘示意图：选型先分路线，再比模型名字。","caption_en":"Original diagram: choose a route before comparing model names.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Input and variable

The fixed input records seven things: full brief, full prompt, non-prompt settings, random seed, export format, account tier with territory, and verification date. There is one variable: the candidate entry point itself, meaning one model or deployment route swapped under the same task protocol. Label the baseline A0 with candidate one, B1 with only candidate two swapped, and B2 started again from A0 with candidate three; never stack parameter or prompt changes on candidate two. If a candidate does not support an input, record it as not applicable with the reason rather than quietly changing the input to fit it.

## Fields to record

Each round records at least twelve items: run number, candidate identifier and model version, account tier and territory, input checksum, seed, non-prompt settings, six gates each as yes, no or unknown, export checksum, whether structure matched the brief, editability, rights and terms link, and verification date. A capability number is filled only when official material can be checked, with its source link; otherwise leave it blank and write unknown instead of an estimate. Archive the record table with the exports so another person can rerun from the table alone.

## Walkthrough

Step one, fix the task protocol and scoring rule, such as a twenty-second instrumental with a fixed prompt, fixed seed and fixed export format. Step two, build A0 with candidate one and export two or three times under fixed conditions to record the fluctuation range. Step three, swap only candidate two to produce B1, with prompt, settings, seed and territory identical. Step four, export B1 two or three times under the same conditions, clear the six gates first, then score. Step five, start B2 from A0 with candidate three rather than stacking. Step six, label each round pass, fail or uncertain. Step seven, archive the task protocol, record table and all exports.

## Troubleshooting

First, using different prompts for two candidates and calling it a candidate comparison; fix it by returning to one task protocol and swapping only the candidate. Second, treating a product name as capability and scoring a familiar name higher; fix it by clearing gates before considering names and citing only checkable sources in comments. Third, treating browser-synthesised sound as candidate output evidence; fix it by recording only real exports. Fourth, recording an unknown rights item as a pass; fix it by pausing on unknown until a terms link is added. Fifth, ignoring account tier and territory differences; fix it by writing them into the candidate identifier and recording each tier separately.

## Pass line and acceptance

Write the decision rule before the experiment: all six gates are yes or explicitly not applicable; structure items point the same way across repeated runs; the rights and terms field has no unknown; every capability number points to official documentation; and no browser-synthesised sound served as output evidence. Only when all hold is a round marked pass. At acceptance, check that input checksum, seed, prompt version, tier and territory match character by character. See the [selection method](../choosing-a-tool/) for gate definitions and the [model comparison matrix](../ai-model-matrix/) for comparison axes.

## Exercise and deliverable

Pick three candidates and one fixed task protocol, run A0, B1 and B2 three times each, fill the complete record table and attach source links. Deliver the task protocol, candidate identifier list, record table, all exports and a one-page conclusion. Pass when another person can rerun from the record table and obtain the same gate results, the conclusion is limited to this task and the verification date, and no unknown item was treated as a pass.
:::

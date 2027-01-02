---
id: "probabilistic-generation-basics"
site: "ai"
cat: "A"
title: "概率生成基础"
title_en: "Basics of Probabilistic Generation"
summary: "生成是采样而非固定输出；种子、参数与候选数决定分布和成本。"
summary_en: "Generation samples rather than returns a fixed result; seeds, settings and candidate counts shape the distribution and the cost."
level: standard
tags: ["概率生成", "种子", "候选", "返工", "成本"]
tags_en: ["probabilistic generation", "seed", "candidates", "rework", "cost"]
alias: ["随机性", "采样", "seed", "probabilistic generation"]
order: 280
links: []
instances: []
sources:
  - https://huggingface.co/docs/diffusers/en/using-diffusers/reusing_seeds
  - https://github.com/facebookresearch/audiocraft
  - https://stability.ai/guides/stable-audio-3-prompt-guide
updated: 2027-01-02
example_mode: "references"
example_basis: "本页解释采样、种子与候选数为何改变结果分布和总成本，需要按固定输入输出记录做对照；普通曲目只能显示一次结果，不能证明两次运行的差异来源，因此以可核查的实验步骤与成本记录为证据，不用曲目试听。"
reviewed_on: 2026-11-29
next_review: 2027-05-28
freshness: current
source_level: B
content_type: article
---

::: zh
同一个提示、同一组参数跑两次，得到两段不同的音乐，这不是故障，而是采样。理解概率生成不是为了背公式，而是为了把候选、种子、返工和成本放进同一张表：你能控制的不是某一次的输出，而是采样条件与筛选规则。

## 图示：随机性如何进入成本地图

```image
{"src":"assets/images/cost-map.svg","alt":"生成、订阅、积分、返工、人工、硬件、维护和风险八个成本桶汇总为单次可交付总成本，金额与积分分开记录并避免重复计算。","alt_en":"Generation, subscription, credits, rework, labour, hardware, maintenance and risk sum to the total cost per deliverable, with money and credits recorded separately and no double counting.","caption":"自绘示意图：先统一周期与单位，再把显性支出和隐性成本放在一张地图里。","caption_en":"Original diagram: align the time period and units, then map direct spending and hidden costs together.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## 上手操作

按顺序做，所有输入先冻结。

1. 固定基础条件：同一输入、模型版本、参数、时长、格式、输出目录和账号档位，写成一条实验记录。
2. 固定种子跑两次，检查在相同版本与环境下是否复现；若不一致，先查环境与参数，再谈模型。
3. 每次只改一个变量：先改种子，再改一个采样参数，最后改提示词中的一个词。不要同时改三处。
4. 为每条候选记录任务 ID、种子、参数、版本、耗时、费用或积分、导出规格、盲听结论和拒绝理由。
5. 保留未通过的候选与日志，按验收标准筛选，再用通过数计算单位成本，而不是用生成数。

## 关键变量：种子、参数与候选数

| 变量 | 控制什么 | 边界与误判 |
|---|---|---|
| 种子 | 固定条件下的随机起点，用于复现同一次采样 | 模型或环境变化后旧种子不可比；复现不等于跨版本波形一致 |
| 采样参数 | 控制输出离散程度，数值越高差异越大 | 只在一个变量实验中调整；参数名与取值范围按当前文档 |
| 候选数 | 提高命中一条可用结果的概率 | 成本随候选数线性增加；通过率不变时只是多买抽签次数 |
| 输入与提示 | 提供风格、结构、歌词等条件 | 条件不是精确事件指令，段落名不构成结构保证 |
| 模型版本 | 决定分布本身 | 升级后要重跑基线，旧记录只能作历史参照 |

把变量写进记录表，好处是失败时知道回到哪一步；没有记录，返工就只剩重复抽签。模型能力对照见[模型横向对照](../ai-model-matrix/)。

## 常见故障定位

| 症状 | 常见原因 | 排查与修正 |
|---|---|---|
| 同一固定种子两次结果不同 | 版本、设备、依赖或参数未真正冻结 | 逐项比对实验记录，固定环境后重跑；仍不一致则记为不可复现 |
| 换版本后用旧种子比较优劣 | 把种子当成跨版本恒定标识 | 以同一输入重建两边基线，记录版本与核验日后再比 |
| 成本账单远低于项目实际支出 | 只统计成功调用，漏掉失败、试听与修改 | 把生成、返工、人工、存储按同一周期汇总 |
| 多次生成仍未得到可用结果 | 用增加候选数代替修改输入或验收标准 | 停下批量，按变量表逐项排查，必要时改走人工路线 |

## 成本分布与预算闸门

概率生成把不确定性转成候选数，候选数再转成成本。可用交付物数等于生成数乘以通过率；单位成本等于总成本除以可用数。通过率没有实测时，用一小批样本估计，并把区间写进记录，不把单次命中当成稳定通过率。

设置三个闸门：试点闸门限定首批候选数与工时；单件闸门为每条成品设现金、积分和人工上限；停止闸门在达到预算上限且关键验收未过时暂停。金额与积分分账，不互相换算；易变的价格与额度按核验日 2026-11-29 记录，不写永久承诺。

## 相邻主题与互链

概率解释为什么需要筛选，[人机协作决策点](../human-in-the-loop-decisions/)说明人工应放在哪些环节；[AI 音乐能力边界](../ai-music-capability-boundary/)帮助判断随机采样是否适合该任务；[生成结果评估量表](../evaluation-rubric/)提供统一评分口径。把这几步连起来，候选才从抽签变成可管理的过程。
:::

::: en
Running the same prompt and settings twice and getting two different pieces is not a fault; it is sampling. Understanding probabilistic generation is less about formulae and more about putting candidates, seeds, rework and cost in one table: you control the sampling conditions and the screening rule, not any single output.

## Diagram: how randomness enters the cost map

```image
{"src":"assets/images/cost-map.svg","alt":"生成、订阅、积分、返工、人工、硬件、维护和风险八个成本桶汇总为单次可交付总成本，金额与积分分开记录并避免重复计算。","alt_en":"Generation, subscription, credits, rework, labour, hardware, maintenance and risk sum to the total cost per deliverable, with money and credits recorded separately and no double counting.","caption":"自绘示意图：先统一周期与单位，再把显性支出和隐性成本放在一张地图里。","caption_en":"Original diagram: align the time period and units, then map direct spending and hidden costs together.","credit":"midicn · CC BY 4.0","credit_en":"midicn · CC BY 4.0","width":1200,"height":720,"loading":"lazy"}
```

## Actionable steps: a controlled sampling experiment

Work in order and freeze the inputs first.

1. Fix the baseline: the same input, model version, settings, duration, format, output directory and account tier, written as one experiment record.
2. Run twice with a fixed seed and check whether the result reproduces under the same version and environment; if not, inspect the environment and settings before suspecting the model.
3. Change one variable at a time: first the seed, then one sampling setting, then one word of the prompt. Never change three at once.
4. For each candidate, record task ID, seed, settings, version, elapsed time, cost or credits, export specification, blind-listening verdict and rejection reason.
5. Keep rejected candidates and logs, screen against the acceptance criteria, and calculate unit cost from the number accepted, not the number generated.

## Key variables: seeds, settings and candidate count

| Variable | What it controls | Boundary and common mistake |
|---|---|---|
| Seed | The random starting point for reproduction under fixed conditions | Old seeds are not comparable after a model or environment change; reproduction is not cross-version identity |
| Sampling settings | How dispersed the output is; higher values give larger variation | Adjust only in one-variable experiments; names and ranges follow current documentation |
| Candidate count | The chance that one candidate is usable | Cost rises linearly with candidates; more draws do not improve an unchanged pass rate |
| Input and prompt | Style, structure, lyrics and other conditions | Conditions are not exact event commands; section names do not guarantee structure |
| Model version | The distribution itself | Rerun the baseline after an upgrade; old records serve only as history |

Writing variables into a record lets you return to the exact step when something fails; without records, rework is just repeated sampling. See the [model comparison matrix](../ai-model-matrix/) for capability comparisons.

## Failure case and troubleshooting

| Symptom | Common cause | Check and fix |
|---|---|---|
| A fixed seed gives different results twice | Version, device, dependency or setting was not actually frozen | Compare records item by item, fix the environment and rerun; if it persists, record it as non-reproducible |
| Old seeds used to compare across versions | Seed treated as a constant identifier across versions | Rebuild both baselines from the same input and record version and verification date first |
| The bill is far below actual project spending | Only successful calls counted, omitting failures, listening and revisions | Sum generation, rework, labour and storage over one period |
| Repeated runs still yield nothing usable | More candidates used in place of fixing the input or the acceptance criteria | Stop the batch, work through the variable table, and switch to a human route if needed |

## Cost distribution and budget gates

Probabilistic generation turns uncertainty into a candidate count, and the candidate count into cost. Accepted deliverables equal generated candidates times the pass rate; unit cost equals total cost divided by accepted deliverables. When the pass rate is unmeasured, estimate it from a small batch, record the range, and never promote a single hit into a stable rate.

Set three gates: a pilot gate limiting the first batch and its labour, a per-item gate setting cash, credit and labour ceilings for each deliverable, and a stop gate that pauses when the ceiling is reached with key acceptance unmet. Cash and credits stay in separate ledgers with no conversion. Volatile prices and allowances are recorded against verification date 2026-11-29, with no permanent promise.

## Related topics and cross-links

Probability explains why screening is needed; [human-in-the-loop decision points](../human-in-the-loop-decisions/) marks where people belong. [Capability boundaries of AI music](../ai-music-capability-boundary/) helps judge whether random sampling fits the task, and the [generation evaluation rubric](../evaluation-rubric/) supplies a common scoring basis. Link these steps together and candidates stop being a lottery.
:::

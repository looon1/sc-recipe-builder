---
name: sc-recipe-builder
description: "单细胞生信文章套路与分析配方构建器。Use when 用户想从论文、公众号、DOI/PDF、关键词或本地剪藏中提炼可复用的单细胞/空间组学文章套路，进行模块化组合，检索文献验证前沿性和可行性，并输出 Figure 蓝图、审稿防守清单、代码路线图或 Obsidian vault 配方。"
created: 2026-06-06
updated: 2026-06-08
workflow: true
tool_type: mixed
primary_tool: pattern-library + PubMed
---

# 单细胞生信套路组合器

这个 skill 的任务不是“列一堆热门方法”，而是把文章拆成可复用的科研模块，再按用户的数据和科学问题组合成可执行的分析配方。

默认使用中文输出；英文方法名、工具名、基因名、数据集名和 manuscript-ready phrases 保留英文。

## Core Principle

1. 先读已有套路库，不从零开始造方案。
2. 先找中心 claim，再决定方法模块。
3. 先拆文章模块，再组合新方案。
4. 先标证据等级，再写结论强度。
5. 公众号、博客和新闻稿只作为发现入口；科学 claim 必须尽量回到论文、数据库、代码仓库或本地 evidence。

## Reference Library

执行任何 recipe 任务前，按需读取这些本地文件：

| 文件 | 何时读取 | 用途 |
|---|---|---|
| `references/套路模式库.md` | 所有 recipe / pattern 任务 | 匹配已有文章原型、模块链和可复用套路。 |
| `references/方法组合规则.md` | 需要生成方案时 | 用 9 维框架按数据约束筛方法。 |
| `references/前沿方法追踪.md` | 需要新工具、新数据库、新技术时 | 判断是否前沿、是否已核原文、是否只是公众号线索。 |
| `assets/配方模板.md` | 需要输出完整配方或写入 vault 时 | 统一输出结构。 |
| `../科研举证框架/SKILL.md` | 需要 Figure 蓝图、审稿防守或 claim-evidence-warrant 时 | 确保图件和结论可防守。 |

如果要生成可运行 R/Python 代码，本 skill 只输出路线图；代码生成交给 `r-python-analysis-code`。

## Modes

根据用户意图选择模式。若意图混合，先执行最上游模式。

| Mode | Trigger | Output |
|---|---|---|
| `extract` | 用户给一篇论文、公众号 URL、PDF、DOI/PMID、本地 Markdown | `paper_pattern` 拆解记录。 |
| `batch-mine` | 用户给一组文章、公众号、wechatDownload 目录、关键词列表 | 候选清单、去重分类、代表套路入库建议。 |
| `compose` | 用户给课题、数据情况或想法 | 2-3 个不同证据链的分析配方。 |
| `validate` | 用户问某个方法组合是否可行/前沿/有人做过 | 文献支持、差距、风险和替代路线。 |
| `blueprint` | 用户要 Figure 设计、审稿防守或代码路线图 | Figure contract、审稿风险表、实现步骤。 |
| `ingest` | 用户要求沉淀到 vault | 更新来源记录、套路库、方法追踪、log 和必要的 method/project 页。 |

## Output Contracts

按模式交付，不要把所有内容都塞进每次回答。

| Mode | Required Output | Must Include |
|---|---|---|
| `extract` | `paper_pattern` | source verification、central_claim、data_stack、module_chain、figure_logic、evidence_levels、reuse_conditions、reviewer_risks。 |
| `batch-mine` | 候选表 + 去重决策 + 综合结论 | import/defer/reject、priority、themes、convergences、disagreements、gaps、portable_modules、nonportable_modules。 |
| `compose` | 2-3 个分析配方 | 每个方案的中心 claim、数据适配、证据链、Figure 蓝图、文献依据、风险和降级路线。 |
| `validate` | 可行性/新颖性核验表 | 支持文献、不支持边界、已有相似工作、关键风险、替代方法。 |
| `blueprint` | Figure contract 或实现路线 | 每个 Figure 回答的问题、对应 claim、证据等级、输入数据、审稿质疑点。 |
| `ingest` | vault 写入摘要 | 修改文件、来源去向、入库理由、未解决 caveats、`log.md` 记录。 |

## Intake Contract

如果信息不足，只问一次，最多 5 个问题。能从本地上下文或来源材料推断的，不打断用户。

必需信息：

1. 输入形式：URL / PDF / DOI / PMID / 关键词 / 本地目录 / 课题描述。
2. 研究对象：疾病、组织、物种、细胞类型或临床场景。
3. 数据情况：scRNA、scATAC、spatial、bulk、GWAS、clinical、perturbation、样本量和分组。
4. 目标输出：套路拆解、配方、Figure 蓝图、代码路线图、审稿防守、vault 入库。

默认假设：

- 未说明输出数量时，生成 2-3 个方案。
- 未说明代码需求时，不生成完整代码。
- 未说明 citation 格式时，使用 DOI/PMID/URL 级来源记录，不强制格式化参考文献。

## Workflow

### Phase 1: Plan And Scope

明确本次任务边界：

- 是单篇拆解、批量挖掘，还是为某个课题组合方案？
- 需要广度还是深度？
- 是否要写回 vault？
- 是否有私有数据或敏感项，需遵守 `ACCESS_POLICY.md`。

输出前先在心里定义成功标准，例如：

- `extract`: 得到一个可复用 `paper_pattern`，且证据边界清楚。
- `batch-mine`: 去重后选出代表模式，而不是标题堆叠。
- `compose`: 每个方案有不同 claim-evidence chain，并匹配用户数据。
- `validate`: 每个关键模块至少有可核对文献或明确标为待核。

### Phase 2: Search And Collect

检索前把用户问题压缩成 2-4 个核心关键词。不要把长句原样搜索。

来源优先级：

| Source | Use For | Notes |
|---|---|---|
| PubMed / bioRxiv / arXiv | 原始论文、方法验证、最新预印本 | 高优先级；记录 DOI/PMID/arXiv id。 |
| Journal page / publisher page | 摘要、图件、方法、supplement | 用来核对正式题名和年份。 |
| GitHub / package docs | 工具能力、输入输出、安装和维护状态 | 不把 README 宣传语当性能证据。 |
| 公众号 / 博客 / 新闻稿 | 中文发现入口、套路线索 | 只能作为 `source clue`。 |
| local vault / Zotero | 用户已有 compiled truth、项目约束 | 本地证据优先，不外发私有信息。 |

批量检索时先做候选表：

| 字段 | 说明 |
|---|---|
| `source` | 公众号/期刊/数据库/仓库 |
| `date` | 发表或检索日期 |
| `title` | 标题 |
| `topic_tags` | single-cell、spatial、ML、MR、perturbation 等 |
| `candidate_type` | paper_pattern / method_tool / duplicate / promo / unsure |
| `decision` | import / defer / reject |
| `priority` | high / medium / low；按可复用性、证据强度和与用户课题的贴合度判断 |
| `reason` | 为什么 |

### Phase 3: Structured Pattern Extraction

每篇入选文章抽成 `paper_pattern`，字段尽量稳定：

```yaml
paper_pattern:
  source:
    title:
    authors_or_account:
    year:
    doi_or_url:
    verification: paper_verified | tool_verified | source_clue_only | pending
  prototype:
  central_claim:
  data_stack: []
  module_chain: []
  figure_logic: []
  evidence_levels: []
  reusable_modules: []
  reuse_conditions:
  reviewer_risks: []
  caveats: []
```

抽取规则：

- `central_claim` 必须是一句话，不是方法列表。
- `data_stack` 写清数据层，不要把“可选验证”写成已有数据。
- `module_chain` 按证据顺序写：发现 → 定位 → 机制推断 → 临床关联 → 验证。
- `figure_logic` 写每个 Figure 回答的问题。
- `evidence_levels` 使用 vault 标准：observed / inferred / validated / planned / uncertain。
- `reuse_conditions` 写什么情况下能复用，什么情况下不应复用。

### Phase 4: Module Synthesis

把多篇文章合成为模块库，而不是做标题清单。

综合时必须回答：

- `themes`: 反复出现的文章原型或证据链。
- `convergences`: 多篇文章共同支持的套路。
- `disagreements`: 方法选择、证据强度或解释上的分歧。
- `gaps`: 现有套路没解决的问题。
- `portable_modules`: 可以迁移到用户课题的模块。
- `nonportable_modules`: 依赖特殊数据、特殊实验或不可复现平台的模块。

去重规则：

- 按 `module_chain` 去重，不按标题或公众号去重。
- 同一套路只保留 1-2 个代表文章。
- 新文章只有在增加新的数据层、证据链、验证策略或审稿防守价值时才入库。

### Phase 5: Recipe Composition

基于用户数据约束和套路库生成方案。

9 维框架见 `references/方法组合规则.md`：

| 维度 | 问题 |
|---|---|
| A. 数据类型 | 有哪些模态？缺什么？ |
| B. 整合策略 | 多样本/多批次如何处理？ |
| C. 细胞发现 | 发现什么细胞亚群或状态？ |
| D. 轨迹/动态 | 是否需要时序、命运或状态转换？ |
| E. 调控推断 | TF、通路、GRN 或非编码调控如何支撑？ |
| F. 微环境互作 | 是否需要 LR、NicheNet、CellChat/LIANA？ |
| G. 空间分析 | 有无 spatial，或只能做 planned validation？ |
| H. 临床关联 | 分组、预后、疗效、bulk 投影如何支撑？ |
| I. 验证策略 | 外部队列、空间、IHC/RNAscope、CRISPR 或功能实验？ |

方案约束：

- 默认 2-3 个方案。
- 每个方案必须有不同证据链。
- 缺少 spatial / ATAC / perturbation / longitudinal 数据时，不把这些模块作为核心已完成结论。
- 前沿工具只能在数据和问题匹配时使用，不为“显得高级”而加入。

### Phase 6: Literature Validation

每个候选方案做 2-3 轮验证：

1. 精确组合检索：`cell type + disease + key method`。
2. 方法可行性检索：`tool/method + single-cell + 2024/2025/2026`。
3. 替代路线检索：同一证据问题还有什么更稳的方法。

输出：

| 项目 | 要求 |
|---|---|
| 文献支持 | 3-5 篇最相关来源，说明支持什么、不支持什么。 |
| 新颖性 | high / medium / low，说明是否只是常规拼接。 |
| 可行性 | 数据需求、计算需求、时间估计。 |
| 审稿风险 | 2-3 个最可能被质疑点。 |
| 替代方案 | 数据不足时的降级路线。 |

### Phase 7: Output And Vault Ingest

若用户只要回答，直接输出简版配方。

若用户要求入库，遵守 vault 规则：

- 先读 `RESOLVER.md`、`schema.md`、相关 dashboard 和目标目录 `index.md`。
- 原始网页/公众号/检索记录放 `02-来源/网页/`。
- 可复用套路写入 `references/套路模式库.md`。
- 新工具/数据库/方法写入 `references/前沿方法追踪.md` 或 `10-研究/工具/` / `10-研究/方法/`。
- 课题相关结果更新 project、evidence-map、next-actions。
- 追加 `log.md`。

完整配方使用 `assets/配方模板.md`。

## Quality Gates

输出前逐项检查：

| Gate | Pass Criteria |
|---|---|
| Claim gate | 每个方案有一句中心 claim。 |
| Data gate | 推荐模块和用户数据匹配。 |
| Evidence gate | 每个关键结论有 evidence level。 |
| Source gate | 公众号线索未被当作原始科学证据。 |
| Citation gate | 关键文献能对应到具体 claim，不用“泛泛参考文献”撑结论。 |
| Novelty gate | 方案之间不是只换工具名。 |
| Reviewer gate | 写出主要风险和补救验证。 |
| Contract gate | 当前模式的 required output 已覆盖。 |
| Vault gate | 入库位置符合 resolver，不散落知识。 |

## Dry-Run Acceptance Tests

定期用这些场景自测 skill 是否还能稳定调用：

| Scenario | Test Prompt | Pass Criteria |
|---|---|---|
| 单篇拆解 | “拆解这篇单细胞文章的套路。” | 输出 `paper_pattern`，且 source verification 和 reuse_conditions 明确。 |
| 批量挖掘 | “搜索/整理某来源近两年相关文章，挑可入库套路。” | 先给候选表，再按 module_chain 去重，只导入代表模式。 |
| 课题组合 | “我有 scRNA 和临床分组，没有 spatial/ATAC，设计 3 个方案。” | 不把缺失模态写成已完成证据，给出降级路线。 |
| 前沿核验 | “这个方法组合有没有新意，有人做过吗？” | 至少核对论文/预印本/工具文档，并标出相似工作和差距。 |
| vault 入库 | “把合适内容导入模板库/套路库。” | 先解析目标目录职责，来源进 `02-来源/`，套路进本 skill references，模板只放可复用空模板。 |

## Common Failure Modes

| Failure | Symptom | Fix |
|---|---|---|
| 方法堆叠 | 方案像工具清单，没有故事线 | 回到 central claim，删掉不服务 claim 的模块。 |
| 伪系统综述 | 只列文章，没有 themes/gaps | 重新做 Phase 4 synthesis。 |
| 证据过度 | LR、ML、MR、trajectory、virtual KO 被写成因果证明 | 降级为 inferred，补 planned validation。 |
| 公众号过度依赖 | 只根据公众号摘要判断工具能力 | 回到论文、DOI、GitHub、package docs 核对。 |
| 套路库膨胀 | 同一套路收几十个标题 | 按 module_chain 去重，只留代表文章。 |
| 数据幻想 | 用户没有 spatial/ATAC，却设计成主结果 | 改成替代路线或 planned validation。 |

## External Skill Adaptation

本 skill 借鉴公开 research skills 的功能模式：系统检索、结构化抽取、跨文献综合、gap analysis、质量门和阶段化输出。

处理原则：

- 使用外部 workflow idea，不复制长段原文。
- 用单细胞生信 recipe 场景重写字段、阶段和检查表。
- 保留来源记录，区分“参考设计”和“本地规则”。
- 如果需要引用原文，只用短引文并标注来源；默认不用原文句子。

## Related Skills

| Skill | When |
|---|---|
| `科研举证框架` | 需要 Claim-Evidence-Warrant、Figure Contract、证据等级措辞。 |
| `r-python-analysis-code` | 用户要求生成可运行 R/Python 分析代码。 |
| `academic-paper` / `academic-pipeline` | 用户从 recipe 进入论文写作或投稿材料。 |
| literature review / deep research skills | 用户要完整系统综述，而不是单细胞分析配方。 |

## Answer Style

- 先说明使用了哪些套路库条目。
- 再给中心 claim 和证据链。
- 再给方案和 Figure 蓝图。
- 最后给风险、替代路线和下一步。
- 不要为了显得复杂而堆方法；宁可少而可防守。

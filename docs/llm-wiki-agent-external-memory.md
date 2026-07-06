---
title: "LLM-Wiki：通用业务知识库与 Agent 外部记忆落地方案"
source_title: "LLM-Wiki：把大型代码库逐步变成 Agent 外部记忆的落地方案"
source_url: "https://docs.google.com/document/d/1T8Mu3kpsHl1silfcRecyEO0oAse4AsHD9nxAkHty740"
created_time: "2026-07-06T05:28:34.957Z"
modified_time: "2026-07-06T08:59:18.192Z"
synced_at: "2026-07-06"
format: markdown
---

# LLM-Wiki：通用业务知识库与 Agent 外部记忆落地方案

## 一、目标

通过 LLM，将代码转化为全员可阅读、AI 可检索和可使用的知识库。

```text
原始资料
  → 文档解析 / 权限过滤 / 元数据补全 / 实体抽取
  → Business Graph
  → 模块化 Wiki
  → Agent 工具化读取
  → 问答 / 分析 / 培训 / SOP 执行 / 影响评估
  → 反写 Wiki
  → 持续演进
```

## 二、页面模型

### 推荐目录结构

```text
wiki/
├─ index.md                         全局入口：业务地图、模块导航、核心术语、跨模块流程
├─ glossary.md                      全局术语表：统一业务名词、别名和口径
├─ module-map/                      模块说明目录：集中说明模块职责、边界、上下游和协作关系
├─ modules/                         业务模块区：每个模块一套相同的知识结构
│  └─ product/                      示例模块：这里只展示一个 module
│     ├─ index.md                   模块首页：让人先看懂这个模块负责什么、不负责什么
│     ├─ concepts/                  概念说明：解释模块内的重要名词、状态、对象和边界
│     ├─ flows/                     流程说明：描述真实业务如何流转，包括正常路径和异常分支
│     └─ interfaces/                入口与接口：沉淀后台入口、页面入口、系统接口、表单和审批
├─ cross-module/                    跨模块区：只放无法归属单一模块的知识
│  ├─ flows/                        端到端流程，例如从销售签约到财务回款
│  └─ decisions/                    重要跨团队决策记录
└─ governance/                      治理区：保证知识库可信、可维护、可追溯
   ├─ review-policy.md              审核规则：哪些内容需要人工确认，谁来确认
   ├─ source-policy.md              来源规则：哪些资料可信，如何记录来源证据
   ├─ permission-policy.md          权限规则：哪些内容可见、哪些内容需要脱敏
   └─ error-book.md                 错误记录：沉淀错误、冲突、断链和修复状态
```

## 三、Business Graph

Business Graph 是业务知识库的事实底座。它不一定一开始就要做成复杂图数据库，但至少要有“实体、关系、来源、版本、权限”这四类能力。没有 Business Graph，Wiki 很容易变成一堆漂亮但不可验证的总结。

### 节点类型

Business Module、Concept、Rule、Workflow、Step、Role、Team、System、Document、Metric、Field、Report、Policy、Customer Segment、Product、Plan、Contract Template、SOP、Case、Decision、Change、Owner、Wiki Page。

### 关系类型

- `belongs_to`：概念、规则、流程属于哪个模块。
- `depends_on`：某个流程依赖另一个流程、系统或角色。
- `uses_rule`：流程使用某条规则。
- `defines_metric`：文档定义某个指标。
- `mentions_concept`：资料提到某个概念。
- `owned_by`：页面、规则或流程由谁负责。
- `approved_by`：规则或流程由谁审核。
- `supersedes`：新规则替代旧规则。
- `conflicts_with`：两个规则或口径存在冲突。
- `source_of`：资料是某个事实的来源。
- `documented_by`：实体被哪个 Wiki 页面解释。
- `visible_to`：知识对哪些角色可见。

### 第一版存储可以使用

- SQLite / PostgreSQL：存结构化实体、关系、来源。
- 全文检索：搜索标题、正文、术语、别名。
- 向量检索：作为语义召回补充。
- 对象存储：保存原始文档快照和附件。
- 权限表：控制不同角色可见范围。

## 四、第一批 Wiki 页面生成

第一批页面不追求覆盖全部资料，而是先生成稳定骨架，让 Agent 有明确导航。

### 优先生成

1. `wiki/index.md`：全局业务地图。
2. `wiki/glossary.md`：全局术语表。
3. `wiki/module-map/index.md`：模块关系与职责说明。
4. `wiki/modules/<module>/index.md`：核心业务模块首页。
5. `wiki/modules/<module>/concepts/*.md`：核心概念页。
6. `wiki/modules/<module>/flows/*.md`：核心流程页。
7. `wiki/modules/<module>/interfaces/*.md`：系统入口、接口、表单和审批入口说明。
8. `wiki/cross-module/flows/*.md`：关键跨模块流程。
9. `wiki/cross-module/decisions/*.md`：关键跨团队决策。

### 页面生成流程

```text
原始资料
  → 解析文本、表格、附件、元数据
  → 抽取模块、概念、流程、角色、系统、指标、入口和决策
  → 构建 Business Graph
  → 选择页面候选
  → 收集 source_refs
  → LLM 生成结构化 Markdown
  → 校验来源、权限、链接和冲突
  → 写入 wiki/modules/<module>/...
```

### 页面模板

```markdown
# 页面标题

## 页面类型
module_index / concept / flow / interface / decision / governance

## 所属模块

## 一句话说明

## 适用范围

## 核心内容

## 关键概念 / 流程 / 入口

## 相关角色

## 相关系统或入口

## 例外情况

## 相关页面

## 来源证据

## 未确认问题

## 可信度

## 更新时间
```

### 生成原则

1. 没有来源证据的内容不能写成确定事实。
2. 冲突内容不能自动合并，要标记冲突并等待确认。
3. 过期内容不能直接删除，要进入 `governance/error-book.md` 或跨模块决策记录。
4. 权限不足的内容不能进入公开页面。
5. 页面要短而清晰，复杂内容拆成相关页面。

## 五、Agent 工具接口

LLM-Wiki 要成为 Agent 的外部记忆，必须工具化。Agent 不能只靠向量召回一批片段，而要能搜索、阅读、跳转、验证和更新。

### Wiki 工具

- `wiki_search(query, module?, type?)`：搜索 Wiki 页面，支持按模块和页面类型过滤。
- `wiki_read(path)`：读取指定页面。
- `wiki_backlinks(path)`：查看反向链接。
- `wiki_neighbors(path)`：查看相关页面。
- `wiki_update(path, patch)`：更新页面。
- `wiki_create_stub(title, module, type)`：创建占位页。
- `evidence_check(path)`：检查页面事实是否有来源证据。
- `conflict_check(entity)`：检查规则、口径或流程是否存在冲突。
- `permission_check(user, path)`：检查访问权限。

### Source 工具

- `source_search(query)`：搜索原始资料。
- `source_read(source_id)`：读取原始资料。
- `source_lookup(ref)`：根据 `source_ref` 定位原文。
- `source_history(source_id)`：查看来源版本历史。
- `owner_lookup(entity)`：查找负责人或审核人。

### Agent 使用顺序

1. 先 `wiki_search(query, module?, type?)`。
2. 再 `wiki_read(path)`。
3. Wiki 不够时才 `source_search` / `source_read`。
4. 如果发现规则冲突，调用 `conflict_check`。
5. 如果结论需要引用，调用 `evidence_check`。
6. 如果发现 Wiki 缺失、过期或不清晰，调用 `wiki_update`。
7. 所有更新必须带 `source_refs`。

## 六、探索式补全

通用业务知识库不能一次性完整生成。更现实的方式是“问题驱动补全”：用户问一个问题，Agent 先查 Wiki，再查来源资料，得到结论后把可复用知识沉淀回 Wiki。

### 探索任务类型

1. 探索某个业务模块的职责和边界。
2. 探索某个概念的定义、别名和生命周期。
3. 探索某个业务流程的完整链路。
4. 探索某个系统入口、接口或审批入口的位置和使用方式。
5. 探索某个规则、指标或变更对其他模块的影响。
6. 探索某个跨团队决策的背景、影响范围和后续动作。

### 一次探索的标准流程

```text
输入问题
  → wiki_search
  → wiki_read
  → 判断证据是否充分
  → source_search
  → source_read
  → 抽取事实、流程、角色、时间、入口和影响范围
  → conflict_check
  → evidence_check
  → 生成回答
  → update_wiki
  → 写入 source_refs 和 unresolved_questions
```

示例任务：探索“客户退款在不同场景下如何处理”。

### Agent 应该执行

```python
wiki_search("退款流程", module="finance")
wiki_read("module-map/index.md")

wiki_read("modules/finance/flows/refund-handling.md")
wiki_read("modules/customer_service/flows/refund-request-handling.md")
source_search("退款 例外 补偿 审批")
source_read("source_id:refund-policy-v3")
source_read("source_id:customer-service-faq")
conflict_check("退款处理")
evidence_check("modules/finance/flows/refund-handling.md")
```

### 探索结束后可能更新

- `modules/finance/flows/refund-handling.md`
- `modules/customer_service/flows/refund-request-handling.md`
- `modules/product/concepts/refundable-product.md`
- `cross-module/flows/refund-handling-flow.md`
- `module-map/index.md`
- `glossary.md`

## 七、反写 Wiki

反写是外部记忆成立的关键。Agent 每次探索不能只回答用户，还要把新知识沉淀回 Wiki。否则知识库永远只是一个搜索入口，不会变成长期记忆。

### 反写原则

1. 只写有来源证据的结论。
2. 新增事实必须带 `source_refs`。
3. 不确定内容写入“未确认问题”。
4. 页面已存在则 patch，不重复创建。
5. 发现断链则创建 stub 或修正链接。
6. 发现旧内容过期则标记 `stale`，并写入 `governance/error-book.md` 或 `cross-module/decisions/`。
7. 涉及权限内容必须先做脱敏或限制可见范围。
8. 涉及规则冲突时，不自动裁决，先记录冲突。

### 反写格式示例

```yaml
page: modules/finance/flows/refund-handling.md
operation: patch
changes:
  - section: 例外情况
    action: append
    content:
      1. 已开票订单退款前需要先确认发票状态。
      2. 企业客户退款可能需要合同负责人确认。
      3. 超过标准期限的退款需要进入人工审批。
source_refs:
  - source_id: refund-policy-v3
    location: 第 4 节
  - source_id: customer-service-faq-2026
    location: 退款问题 / 企业客户
unresolved_questions:
  - 特殊行业客户的退款审批链路是否与普通企业客户一致。
```

## 八、增量更新

业务知识库必须跟随业务变化。业务变化不是只有文档更新，还包括制度调整、产品版本发布、流程改造、组织变更、系统入口变化、指标口径变化和历史决策修正。

### 触发条件

文档更新、规则生效、规则废弃、产品版本发布、组织负责人变更、指标口径调整、审批流调整、系统入口调整、重大客户案例复盘、会议决策确认。

### 增量更新流程

```text
change event
  → 定位 source_id
  → 解析变更内容
  → 找出 affected entities
  → 找出 affected modules
  → 找出 affected wiki pages
  → 局部重新生成或 patch
  → conflict_check
  → evidence_check
  → 更新 module-map、cross-module/decisions 或 governance/error-book.md
  → 写入修复记录
```

### 影响页面计算示例

修改“退款规则 v3”。

**直接影响：**

- `modules/finance/flows/refund-handling.md`
- `modules/finance/interfaces/refund-settlement-entry.md`
- `modules/customer_service/flows/refund-request-handling.md`

**间接影响：**

- `modules/product/concepts/refundable-product.md`
- `cross-module/flows/refund-handling-flow.md`
- `module-map/index.md`
- `glossary.md`

## 九、Error Book

Error Book 是质量保障机制，用来记录业务知识库中的错误、冲突、缺失和修复状态。它不是日志，而是知识库治理的一部分。

### 常见错误

1. `unsupported_claim`：无来源事实。
2. `stale_rule`：过期规则仍被当成当前规则。
3. `conflict_rule`：规则之间冲突。
4. `broken_source_ref`：来源失效。
5. `dangling_link`：页面链接不存在。
6. `duplicate_page`：重复页面。
7. `wrong_module_owner`：模块归属错误。
8. `ambiguous_concept`：概念歧义。
9. `permission_leak`：权限或敏感信息泄露。
10. `incomplete_flow`：流程缺少关键步骤。
11. `wrong_metric_definition`：指标口径错误。
12. `missing_owner`：规则或流程没有负责人。

### `error_book.yaml` 示例

```yaml
- id: E001
  type: stale_rule
  module: finance
  page: modules/finance/flows/refund-handling.md
  problem: 页面仍引用 2025 版退款规则，但 2026 版已经生效。
  source_refs:
    - source_id: refund-policy-v4
      location: 生效说明
  status: open

- id: E002
  type: conflict_rule
  module: customer_service
  page: modules/customer_service/flows/refund-request-handling.md
  problem: 客服退款处理流程中的处理时限与财务流程页不一致。
  related_pages:
    - modules/finance/flows/refund-handling.md
  status: open
```

### 修复流程

```text
发现错误
  → 写入 error_book
  → 定位来源证据
  → 判断是否能自动修复
  → 简单错误自动 patch
  → 复杂错误交给 Owner 审核
  → evidence_check
  → 关闭错误
```

## 十、权限与治理

通用业务知识库很容易接触客户信息、合同信息、财务信息和内部决策，所以权限设计必须前置。

### 权限原则

1. 原始资料权限不能被 Wiki 放大。
2. 页面权限必须继承来源中最高敏感级别。
3. 客户姓名、手机号、合同金额、身份证明等敏感信息默认脱敏。
4. Agent 回答时也要做 `permission_check`。
5. 没有权限时可以回答“存在相关资料，但当前无权查看”，不能绕过权限总结。
6. 跨模块页面要按最敏感来源确定权限。
7. 所有反写都要保留操作者和来源。

### 治理角色

- Owner：负责模块内容准确性。
- Reviewer：负责规则、SOP、指标口径审核。
- Maintainer：负责知识库结构、工具和索引。
- User：使用知识库问答和查询。
- Agent：执行检索、阅读、补全、校验和反写。

## 十一、MVP 路线

### 第 1 周：资料接入与模块划分

**目标：接入第一批核心资料，建立业务模块边界。**

**任务：**

1. 选择 3-5 个核心业务模块。
2. 接入正式文档、SOP、FAQ、指标口径、历史变更。
3. 抽取文档标题、作者、更新时间、权限、来源链接。
4. 建立 `source_refs`。
5. 生成人工可确认的模块清单。

**验收：**

能看到每个模块有哪些资料、哪些资料可信、哪些资料过期、哪些资料权限受限。

### 第 2 周：Business Graph

**目标：把资料解析成结构化实体和关系。**

**任务：**

1. 抽取概念、规则、流程、角色、系统、指标。
2. 建立 `belongs_to`、`uses_rule`、`depends_on`、`owned_by`、`source_of` 等关系。
3. 实现基础全文搜索。
4. 建立 `source_refs` 表。
5. 建立权限表。

**验收：**

输入一个概念，能找到定义、所属模块、来源资料和相关流程。

### 第 3 周：Wiki Compiler

**目标：按模块生成第一批 Wiki 页面。**

**任务：**

1. 生成 `wiki/index.md`。
2. 生成 `wiki/glossary.md`。
3. 为每个模块生成 `modules/<module>/index.md`。
4. 生成 `concepts/`、`flows/`、`interfaces/`，并补齐 `module-map/index.md` 中的模块职责与关系说明。
5. 写入 `source_refs`。
6. 建立模块内链接和跨模块链接。
7. 校验权限和来源。

**验收：**

打开模块首页能理解该模块的职责、规则、流程和关键资料来源。

### 第 4 周：Agent 工具层

**目标：让 Agent 能使用 Wiki 和原始来源。**

**任务：**

1. `wiki_search`
2. `wiki_read`
3. `wiki_backlinks`
4. `source_search`
5. `source_read`
6. `evidence_check`
7. `conflict_check`
8. `permission_check`

**验收：**

Agent 能先查 Wiki，再查来源资料，回答时带证据，不越权。

### 第 5 周：探索式补全

**目标：让 Agent 在真实问题中补全知识库。**

**任务：**

1. `explore_concept`
2. `explore_flow`
3. `explore_flow`
4. `explore_interface`
5. `explore_metric`
6. `update_wiki patch`
7. `unresolved_questions`

**验收：**

输入“某规则如何执行”“某流程怎么走”“某指标怎么算”，Agent 能回答并补全相关 Wiki 页面。

### 第 6 周：增量更新与 Error Book

**目标：让知识库跟随业务变化。**

**任务：**

1. 监听资料更新。
2. 计算受影响模块和页面。
3. 检测过期规则。
4. 检测规则冲突。
5. 检测断链和无来源事实。
6. 写入 `error_book`。
7. 支持简单自动修复。
8. 支持 Owner 审核。

**验收：**

资料更新后，相关页面能局部更新；过期和冲突内容能被发现；无证据内容不会进入正式页面。

## 十二、推荐目录结构

```text
business-wiki/
  ingestion/
    parse_documents.py
    parse_tables.py
    parse_metadata.py
    extract_permissions.py
  graph/
    schema.sql
    build_business_graph.py
    query_business_graph.py
  compiler/
    compile_index.py
    compile_module.py
    compile_concept.py
    compile_flow.py
    compile_interface.py
  agent_tools/
    wiki_search.py
    wiki_read.py
    wiki_update.py
    source_search.py
    source_read.py
    evidence_check.py
    conflict_check.py
    permission_check.py
  validator/
    check_links.py
    check_source_refs.py
    check_conflicts.py
    check_stale_content.py
    check_permissions.py
  prompts/
    compile_page.md
    explore_concept.md
    explore_flow.md
    update_wiki.md
  storage/
    business_graph.db
    source_refs.db
  wiki/
    index.md
    glossary.md
    module-map/
      index.md
    modules/
      product/
        index.md
        concepts/
        flows/
        interfaces/
      customer_service/
      operations/
      sales/
      finance/
      risk/
    cross-module/
      flows/
      decisions/
    governance/
      review-policy.md
      source-policy.md
      permission-policy.md
      error-book.md
```

### 目录职责表

| 目录 | 职责 | 主要内容 |
|---|---|---|
| `ingestion/` | 原始资料接入层 | 文档、表格、附件、元数据、权限信息的解析与标准化。 |
| `graph/` | Business Graph 构建层 | 实体、关系、来源、权限、版本的结构化存储与查询。 |
| `compiler/` | Wiki 页面生成层 | 根据图谱和来源证据生成 index、概念页、流程页、入口页。 |
| `agent_tools/` | Agent 工具层 | 提供搜索、阅读、更新、证据校验、冲突检查和权限检查能力。 |
| `validator/` | 质量校验层 | 检查断链、来源缺失、冲突、过期内容和权限泄露。 |
| `prompts/` | 提示词模板层 | 页面生成、探索补全、Wiki 更新等标准提示词。 |
| `storage/` | 本地存储层 | 保存图谱数据库、来源引用库、索引文件和中间结果。 |
| `wiki/` | 面向人和 Agent 的知识库 | 存放最终可阅读、可检索、可引用的业务知识。 |
| `wiki/module-map/` | 模块说明目录 | 统一维护模块职责、边界、上下游关系、输入输出和协作方式。 |
| `wiki/modules/` | 单模块知识目录 | 每个业务模块独立维护首页、概念、流程和系统入口。 |
| `wiki/cross-module/` | 跨模块知识目录 | 存放无法归属单一模块的端到端流程和跨团队决策。 |
| `wiki/governance/` | 知识库治理目录 | 存放审核规则、来源规则、权限规则和错误记录。 |

说明：`rules`、`data`、`sop`、`cases`、`changes` 不再作为固定目录。对应内容分别沉淀到 `concepts`、`flows`、`interfaces`、`cross-module/decisions` 或 `governance/error-book.md` 中，避免目录过细导致维护成本过高。

## 十三、验收指标

### 可用性

1. 新人能否在 30 分钟内理解某个业务模块。
2. 一线团队能否用知识库解决高频问题。
3. Agent 是否优先使用 `wiki_search` / `wiki_read`。
4. 同一问题第二次回答是否更快、更稳定。
5. 用户是否能从答案跳回原始来源。

### 准确性

1. 关键事实 `source_refs` 覆盖率大于 90%。
2. 无来源事实持续下降。
3. 过期规则数量持续下降。
4. 规则冲突能被发现并进入 Error Book。
5. 权限泄露数量为 0。

### 维护性

1. 新资料进入知识库的处理时间下降。
2. 规则更新后受影响页面能被定位。
3. 模块 Owner 能快速审核变更。
4. 重复页面和断链数量持续下降。

### 业务价值

1. 新人培训时间下降。
2. 客服/运营/销售等团队查询成本下降。
3. 规则解释和 SOP 执行更一致。
4. 需求变更影响分析更清晰。
5. 历史经验能被持续复用。

## 十四、一句话结论

不要把 LLM-Wiki 做成“文档问答系统”。

要把它做成企业业务的长期记忆系统。

原始资料是真实来源，Business Graph 是事实底座，模块化 Wiki 是可读知识网络，Error Book 是质量机制，Agent Tools 是使用入口。只有这几层结合起来，业务知识库才不是静态文档，而是 Agent 可以持续使用、持续修正、持续积累的外部记忆。

## 补充参考

- 关于 LLM-Wiki / Agent 外部记忆系统的 Business Graph、GraphRAG、Hybrid Search、Agent 工具层与反写安全规则，可以参考：https://docs.google.com/document/d/1979DOdyazQ9HAhaR93XjXEeZeynaIdpyICsEUjobu9U/edit?usp=drivesd
- 关于《从 RAG 到 Agent Memory：企业知识库的下一种形态》的理论基座、RAG 局限、Agent Memory 与组织记忆趋势，可以参考：[从 RAG 到 Agent Memory：企业知识库的下一种形态](https://docs.google.com/document/d/1eFI9atfwAolwyoT1xqUkUH61DtYAV1WRBKq6Fk705V0/edit?usp=drivesdk)

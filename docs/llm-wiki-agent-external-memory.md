---
title: 'LLM-Wiki：通用业务知识库与 Agent 外部记忆落地方案'
source_title: 'LLM-Wiki：把大型代码库逐步变成 Agent 外部记忆的落地方案'
source_url: 'https://docs.google.com/document/d/1T8Mu3kpsHl1silfcRecyEO0oAse4AsHD9nxAkHty740'
created_time: '2026-07-06T05:28:34.957Z'
modified_time: '2026-07-06T08:59:18.192Z'
synced_at: '2026-07-06'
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

Business Graph 是 LLM-Wiki 的事实索引层和治理中枢，而不是必须一开始就独立部署的图数据库。

它位于原始资料和模块化 Wiki 之间，负责把代码、接口文档、PRD、SOP、指标口径、会议纪要、变更记录等资料中的事实，整理成可验证、可追溯、可更新、可做影响分析的结构化网络。

```text
原始资料负责保存证据
Business Graph 负责组织事实
模块化 Wiki 负责面向人和 Agent 表达知识
Agent Tools 负责检索、校验、分析和反写
Error Book 负责记录错误、冲突、过期和修复状态
```

因此，Business Graph 的重点不是“有没有图数据库”，而是系统是否具备以下能力：

1. 能识别业务实体：模块、概念、规则、流程、接口、系统、角色、指标、页面和来源。
2. 能表达实体关系：属于谁、依赖谁、使用哪条规则、由谁负责、被哪个页面解释。
3. 能追溯来源证据：每个关键事实都能回到原始资料、具体位置、版本和更新时间。
4. 能处理变化：新规则替代旧规则，旧页面进入 stale 状态，冲突规则进入 conflict 状态。
5. 能继承权限：Wiki 页面和 Agent 回答不能放大原始资料权限。
6. 能支撑影响分析：从一个规则、接口、字段或系统变更出发，找出受影响模块、流程和页面。
7. 能支撑反写：Agent 更新 Wiki 时，不是只改 Markdown，而是同步更新事实、来源、状态和关系。

### 这一层能不能去掉

可以去掉复杂图数据库，但不建议去掉 Business Graph 这层能力。

如果只做 Demo，可以先用 Markdown frontmatter、source_refs、backlinks、全文检索和向量检索模拟一个轻量事实图谱。

```yaml
page_type: flow
module: finance
entities:
  - refund
  - invoice
  - approval
source_refs:
  - source_id: refund-policy-v3
    location: section-4
owner: finance_ops
confidence: medium
stale: false
permission_scope: internal
```

但是如果目标是企业级 Agent 外部记忆，Business Graph 不应该被删除。删除以后，LLM-Wiki 会退化成 Markdown + 向量检索的文档问答系统，后续会遇到这些问题：

| 缺失能力 | 后果 |
|---|---|
| 没有实体层 | 同一个业务概念在多个页面重复出现，难以统一口径。 |
| 没有关系层 | 无法分析上下游依赖、跨模块流程和变更影响。 |
| 没有来源层 | Agent 回答无法证明来自哪里，容易产生无来源事实。 |
| 没有版本层 | 旧规则和新规则混在一起，容易把过期规则当成当前规则。 |
| 没有权限层 | 私密资料可能被总结进公开 Wiki 或普通回答。 |
| 没有冲突层 | 指标口径、规则差异会被 LLM 自动揉成一个看似合理的错误结论。 |
| 没有 owner | 页面过期、冲突和缺失以后没人负责确认。 |

更准确的策略是：

```text
第一版可以不做图数据库。
第一版必须做实体、关系、来源、版本、权限、owner、confidence、stale、conflict。
```

### 和后续步骤的关系

Business Graph 不是孤立模块，它会贯穿 Wiki 生成、Agent 读取、探索补全、增量更新和治理闭环。

| 后续步骤 | Business Graph 的作用 |
|---|---|
| 第一批 Wiki 页面生成 | 决定生成哪些页面、页面归属哪个模块、每页引用哪些来源、链接哪些相关页面。 |
| `wiki_search` | 用实体、别名、模块、页面类型、关系邻居增强搜索。 |
| `wiki_neighbors` | 返回相关概念、规则、流程、接口、负责人和上下游页面。 |
| `evidence_check` | 检查页面里的关键事实是否有 source_refs。 |
| `conflict_check` | 检查同一规则、指标、流程是否存在冲突版本。 |
| `permission_check` | 根据来源权限、页面权限和用户角色判断是否可见。 |
| 影响分析 | 从规则、接口、字段、系统或页面出发，遍历受影响模块、流程和 Wiki 页面。 |
| 反写 Wiki | Agent 先更新结构化事实，再 patch 对应 Wiki 页面，避免只改自然语言。 |
| 增量更新 | 新资料进入后，定位 affected entities、affected modules 和 affected pages。 |
| Error Book | 把无来源事实、冲突、过期、断链、权限风险挂回对应实体和页面。 |

一句话：

```text
Wiki 是 Business Graph 的可读投影。
Agent Tools 是 Business Graph 的使用接口。
Error Book 是 Business Graph 的质量反馈。
反写 Wiki 是 Business Graph 的持续更新机制。
```

### 节点类型

第一版不要追求大而全，优先覆盖会影响问答、流程理解、规则执行和影响分析的节点。

| 节点类型 | 说明 |
|---|---|
| Business Module | 业务模块，例如 product、finance、customer_service。 |
| Concept | 业务概念，例如可退款商品、企业客户、订单状态。 |
| Rule | 业务规则，例如退款时限、审批条件、风控阈值。 |
| Workflow | 业务流程，例如退款处理流程、合同审批流程。 |
| Step | 流程步骤，例如提交申请、财务审核、退款打款。 |
| Role | 业务角色，例如客服、财务运营、合同负责人。 |
| Team | 组织团队，例如财务组、客服组、产品组。 |
| System | 业务系统，例如订单系统、审批系统、CRM。 |
| Interface | 页面入口、API、表单、审批入口。 |
| Metric | 指标，例如退款率、回款周期、转化率。 |
| Field | 数据字段，例如 order_status、refund_amount。 |
| Document | 原始资料，例如 PRD、SOP、FAQ、会议纪要。 |
| Policy | 制度或政策，例如财务政策、客户补偿政策。 |
| Decision | 跨团队决策，例如某次规则调整的结论。 |
| Change | 变更事件，例如规则生效、接口废弃、负责人变更。 |
| Owner | 负责人或审核人。 |
| Wiki Page | 最终生成的 Wiki 页面。 |

后续可以再扩展 Customer Segment、Product、Plan、Contract Template、SOP、Case、Report 等节点。

### 关系类型

第一版关系要少而稳定，优先支持页面生成、搜索增强、证据校验、权限校验和影响分析。

| 关系类型 | 说明 |
|---|---|
| `belongs_to` | 概念、规则、流程、接口属于哪个模块。 |
| `depends_on` | 某个流程、系统、接口依赖另一个实体。 |
| `uses_rule` | 流程或页面使用某条规则。 |
| `defines_metric` | 文档或规则定义某个指标口径。 |
| `mentions_concept` | 文档、页面或流程提到某个概念。 |
| `owned_by` | 页面、规则、流程、模块由谁负责。 |
| `approved_by` | 规则、流程、指标由谁审核。 |
| `supersedes` | 新规则、页面或决策替代旧版本。 |
| `conflicts_with` | 两个规则、指标或页面存在冲突。 |
| `source_of` | 原始资料是某个实体或事实的来源。 |
| `documented_by` | 实体被哪个 Wiki 页面解释。 |
| `visible_to` | 实体、来源或页面对哪些角色可见。 |
| `affects` | 某个变更影响某些模块、流程、系统或页面。 |

### 最小事实模型

Business Graph 的核心不是三元组，而是带治理属性的事实记录。每条事实都应该尽量包含 source_refs、version、permission、confidence 和 status。

```json
{
  'fact_id': 'fact_refund_enterprise_approval_v3',
  'subject': '企业客户退款流程',
  'predicate': 'uses_rule',
  'object': '企业客户退款审批规则 V3',
  'source_refs': [
    {
      'source_id': 'refund-policy-v3',
      'location': '第 4 节',
      'content_hash': 'sha256:...'
    }
  ],
  'version': 'v3',
  'valid_from': '2026-01-01',
  'valid_to': null,
  'permission_scope': 'finance_ops_only',
  'owner': 'finance_ops',
  'confidence': 0.86,
  'status': 'active'
}
```

状态建议统一为：

```text
active       当前有效
stale        疑似过期
conflict     存在冲突
draft        待确认
deprecated   已废弃但保留历史
restricted   权限受限
```

### 第一版存储方案

第一版建议使用 PostgreSQL 或 SQLite，不要急着引入复杂图数据库。

```text
SQLite / PostgreSQL：存实体、关系、来源、版本、权限、状态
全文检索：搜索标题、正文、术语、别名
向量检索：作为语义召回补充
对象存储：保存原始文档快照和附件
权限表：控制来源、页面、实体的可见范围
Markdown 文件：存最终 Wiki 页面
```

最小表结构可以这样设计：

```sql
CREATE TABLE entity (
  id TEXT PRIMARY KEY,
  type TEXT NOT NULL,
  name TEXT NOT NULL,
  aliases TEXT,
  module TEXT,
  owner TEXT,
  version TEXT,
  confidence REAL,
  status TEXT,
  valid_from TEXT,
  valid_to TEXT,
  created_at TEXT,
  updated_at TEXT
);

CREATE TABLE relation (
  id TEXT PRIMARY KEY,
  from_entity_id TEXT NOT NULL,
  relation_type TEXT NOT NULL,
  to_entity_id TEXT NOT NULL,
  source_ref_id TEXT,
  confidence REAL,
  status TEXT,
  created_at TEXT,
  updated_at TEXT
);

CREATE TABLE source_ref (
  id TEXT PRIMARY KEY,
  source_id TEXT NOT NULL,
  source_type TEXT,
  title TEXT,
  uri TEXT,
  location TEXT,
  content_hash TEXT,
  version TEXT,
  permission_scope TEXT,
  captured_at TEXT
);

CREATE TABLE wiki_page (
  path TEXT PRIMARY KEY,
  page_type TEXT,
  title TEXT,
  module TEXT,
  entity_ids TEXT,
  source_ref_ids TEXT,
  owner TEXT,
  confidence REAL,
  stale_status TEXT,
  permission_scope TEXT,
  updated_at TEXT
);
```

### 构建流程

Business Graph 的构建流程应该放在 Wiki 页面生成之前。

```text
文档解析
  → 提取正文、表格、标题、作者、更新时间、权限、来源链接
  → chunk 切分
  → 实体抽取：模块、概念、规则、流程、角色、系统、指标、入口、决策
  → 关系抽取：belongs_to、depends_on、uses_rule、owned_by、source_of
  → 实体消歧：退款 / refund / 退款处理 是否为同一概念
  → 来源绑定：每个关键事实绑定 source_refs
  → 权限继承：实体和页面继承最高敏感来源权限
  → 冲突检测：同一规则、指标、流程是否存在多个不一致版本
  → 版本判断：新规则是否 supersedes 旧规则
  → 写入 Business Graph
```

不要让 LLM 直接把所有资料总结成 Wiki。更稳的方式是：

```text
先抽事实
再建关系
再生成页面
最后做校验
```

### Wiki 生成如何使用 Business Graph

生成一个 Wiki 页面时，不应该只把相似 chunk 塞给 LLM，而应该从 Graph 组织上下文。

```text
选择页面主题
  → 找到主实体
  → 获取一跳邻居：所属模块、规则、流程、系统、角色、来源
  → 获取二跳邻居：上下游流程、相关页面、冲突规则、替代版本
  → 收集 source_refs
  → 做 permission_check
  → 做 conflict_check
  → 生成 Markdown
  → 写入 documented_by 关系
```

示例：生成 `modules/finance/flows/refund-handling.md`。

```text
Entity: 退款流程
  → belongs_to: finance, customer_service
  → uses_rule: 退款规则 V3
  → depends_on: 发票状态、审批系统、合同负责人
  → owned_by: 财务运营
  → conflicts_with: 旧退款 FAQ
  → source_of: refund-policy-v3, cs-faq-2026
  → documented_by: modules/finance/flows/refund-handling.md
```

这样生成的页面才不是普通总结，而是带证据、带结构、带边界的知识页面。

### Agent 工具如何使用 Business Graph

Agent 不应该只依赖向量召回，而应该按任务选择工具。

```text
事实问答：wiki_search → wiki_read → evidence_check
概念解释：entity_lookup → wiki_read → source_lookup
流程分析：flow_lookup → graph_neighbors → wiki_read
规则冲突：rule_lookup → conflict_check → owner_lookup
影响分析：entity_lookup → graph_traverse → affected_pages
权限判断：permission_check → wiki_read / restricted_response
反写更新：source_read → extract_facts → graph_update → wiki_update
```

建议增加这些 Graph 工具：

```python
entity_lookup(name, type=None, module=None)
graph_neighbors(entity_id, depth=1, relation_types=None)
graph_path(from_entity, to_entity)
impact_analysis(entity_id, change_type=None)
fact_sources(entity_id)
fact_history(entity_id)
conflict_check(entity_id)
stale_check(entity_id)
owner_lookup(entity_id)
```

### 实现路线

#### 阶段 1：轻量事实图谱

目标：不引入图数据库，先把事实治理能力跑通。

任务：

1. 建立 `entity`、`relation`、`source_ref`、`wiki_page` 四张表。
2. 为每个文档生成稳定 `source_id` 和 `content_hash`。
3. 抽取模块、概念、规则、流程、系统、角色、指标。
4. 建立 `belongs_to`、`uses_rule`、`depends_on`、`owned_by`、`source_of`、`documented_by`。
5. 每条关键事实必须带 source_refs。
6. Wiki 页面 frontmatter 写入 entity_ids、source_ref_ids、owner、permission_scope、confidence。
7. 实现 `entity_lookup`、`wiki_neighbors`、`evidence_check`、`permission_check`。

验收：

```text
输入一个业务概念，能找到定义、所属模块、来源资料、相关流程和对应 Wiki 页面。
输入一条规则，能找到使用它的流程、页面、负责人和来源证据。
```

#### 阶段 2：Graph 驱动 Wiki Compiler

目标：让页面生成不再依赖纯文本总结，而是由 Graph 组织上下文。

任务：

1. 根据 entity 类型自动选择页面模板。
2. 根据关系生成相关页面链接。
3. 根据 source_refs 生成来源证据区。
4. 根据 `conflicts_with` 生成未确认问题或冲突提示。
5. 根据 `supersedes` 和 valid_from / valid_to 标记新旧版本。
6. 根据权限生成公开版、内部版或受限版页面。
7. 生成页面后写回 `documented_by` 关系。

验收：

```text
页面不是孤立 Markdown，而能稳定链接到模块、概念、流程、规则、来源和负责人。
页面中的关键事实可以被 evidence_check 追溯。
```

#### 阶段 3：增量更新和影响分析

目标：让业务变化能驱动 Wiki 局部更新。

任务：

1. 监听文档变化、规则变化、接口变化、指标口径变化。
2. 对新旧 source 做 diff。
3. 识别 affected entities。
4. 通过关系找到 affected pages。
5. 对过期事实标记 stale，不直接删除。
6. 对替代关系写入 `supersedes`。
7. 对冲突关系写入 `conflicts_with`。
8. 简单变化自动 patch，复杂变化进入 Owner 审核。
9. 修复记录写入 Error Book。

验收：

```text
修改一条规则后，系统能列出直接影响页面、间接影响页面、需要人工确认的问题和建议 patch。
```

#### 阶段 4：图数据库增强

当关系查询明显变复杂后，再引入图数据库或图扩展。

可选路线：

1. PostgreSQL + pgvector + FTS：适合 MVP，部署简单。
2. PostgreSQL + Apache AGE：适合想保留 PostgreSQL，同时需要 openCypher 查询的场景。
3. Neo4j：适合强图查询、图可视化、Text-to-Cypher、复杂路径分析。
4. FalkorDB：适合需要高性能图查询和 GraphRAG 后端的场景。

不要为了架构完整而提前引入图数据库。只有当出现以下需求时再升级：

```text
跨 3 层以上关系的影响分析变多
需要频繁做路径查询和依赖分析
需要图可视化辅助人工治理
需要 Text-to-Cypher / GraphRAG 查询
关系规模超过关系表维护舒适区
```

### 可参考的开源项目

| 项目 | 可参考点 |
|---|---|
| Microsoft GraphRAG | 从非结构化文本抽取实体、关系、声明，并用于 Global / Local Search。 |
| Neo4j LLM Graph Builder | 从 PDF、文档、网页等资料构建知识图谱，并支持可视化和 Chat with Data。 |
| LlamaIndex PropertyGraphIndex | 在 RAG 框架中构建属性图谱，支持向量检索、图检索、Text-to-Cypher 和自定义检索器。 |
| Graphiti / Zep Graphiti | 面向 Agent Memory 的时间图谱，强调事实有效期、增量更新、来源追踪和历史事实保留。 |
| LightRAG | 轻量 GraphRAG、混合检索、多后端存储和 WebUI 形态。 |
| Apache AGE | 在 PostgreSQL 上增加图查询能力，适合从关系表平滑演进。 |
| FalkorDB | 面向知识图谱和 GraphRAG 的图数据库，可作为高性能图后端参考。 |

### 第一版落地建议

第一版不要把 Business Graph 做成一个庞大的知识图谱平台，而要把它做成“Wiki 编译器和 Agent 工具层的事实索引”。

推荐优先级：

```text
必须做：entity / relation / source_ref / wiki_page
必须做：source_refs、owner、permission_scope、confidence、status
必须做：evidence_check、conflict_check、permission_check、wiki_neighbors
可以延后：复杂图数据库、图算法、社区发现、图可视化
可以延后：自动裁决冲突、自动合并规则、全量组织级知识图谱
```

最终定位可以概括为：

```text
Business Graph 不是为了让知识库看起来更高级。
它是为了让 LLM-Wiki 从“文档总结系统”升级为“可验证、可追溯、可更新、可治理的 Agent 外部记忆系统”。
```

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
wiki_search('退款流程', module='finance')
wiki_read('module-map/index.md')

wiki_read('modules/finance/flows/refund-handling.md')
wiki_read('modules/customer_service/flows/refund-request-handling.md')
source_search('退款 例外 补偿 审批')
source_read('source_id:refund-policy-v3')
source_read('source_id:customer-service-faq')
conflict_check('退款处理')
evidence_check('modules/finance/flows/refund-handling.md')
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

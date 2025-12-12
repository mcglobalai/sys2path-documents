# CKG 评估框架测试计划

**版本**: v1.0.0  
**创建日期**: 2025-12-12  
**更新日期**: 2025-12-12  
**测试人员**: Sys2Path Team

## 1. 测试概述

本测试计划基于 CKG Evaluation Framework，验证 **Contextual Knowledge Graph (CKG) with Minimum Viable Graph (MVG)** 相比 **Simple RAG** 在多chunk推理任务中的优势。

**核心假设**: 随着回答问题所需的chunk数量增加，CKG+MVG应该优于Simple RAG，因为它能够发现和利用跨分散信息的实体-关系路径。

**测试范围**:
- 算法测试：GraphRAG vs CKG+MVG
- 功能测试：4个API工作流
- UI测试：交互流程

## 2. 测试策略

### 2.1 评估设计

**数据源**:
- **语料库**: Sys2path Chat History
- **理由**: 内部文档最小化LLM参数知识污染
- **规模**: 约20个sessions

**评估场景**:

| 场景 | Chunk数量 | 预期胜者 | 理由 |
|------|----------|---------|------|
| Single-Chunk | 1 | Simple RAG | 信息集中，embedding相似度足够 |
| Mid-Range | 5 | CKG+MVG | 需要跨chunk实体链接 |
| Multi-Hop | 10 | CKG+MVG | 跨分散信息的复杂推理 |

### 2.2 测试方法

**Step 1: Ground Truth QA生成**

对每个场景（1, 5, 10 chunks）:
1. 随机选择N个chunks
2. LLM生成问题（需要综合所有chunks才能回答）
3. LLM生成ground truth答案
4. 过滤无效QA对，每个场景保留5个有效QA对

**Step 2: 检索和答案生成**

对每个问题:
- **Simple RAG Pipeline**: Question → Embedding → Vector Search → LLM Answer
- **CKG+MVG Pipeline**: Question → Intent Analysis → Entity Retrieval → MVG → Context Assembly → LLM Answer

**Step 3: 答案评估**

使用LLM-as-Judge方法：
- 比较两个答案与ground truth的接近程度
- 评估维度：事实正确性、完整性、相关性
- 判断：A胜/B胜/平局

**Step 4: 指标分析**

- 主要指标：各场景的胜率
- 计算公式：`Win Rate (%) = (# of wins) / (# of total questions) × 100`

## 3. 测试用例

### 3.1 Single-Chunk场景（5个QA对）

**用例ID**: TC-001-001

**用例名称**: Single-Chunk问题测试

**前置条件**:
- 已构建CKG
- 已生成1个chunk的QA对

**测试步骤**:
1. 运行Simple RAG Pipeline
2. 运行CKG+MVG Pipeline
3. LLM-as-Judge评估
4. 记录结果

**预期结果**:
- Simple RAG胜率: 40-60%
- CKG+MVG胜率: 20-40%
- 平局率: 10-20%

**实际结果**: [待测试]

**状态**: [待执行]

---

### 3.2 Mid-Range场景（5个QA对）

**用例ID**: TC-002-001

**用例名称**: Mid-Range问题测试

**前置条件**:
- 已构建CKG
- 已生成5个chunks的QA对

**测试步骤**:
1. 运行Simple RAG Pipeline
2. 运行CKG+MVG Pipeline
3. LLM-as-Judge评估
4. 记录结果

**预期结果**:
- Simple RAG胜率: 20-40%
- CKG+MVG胜率: 50-70%
- 平局率: 10%

**实际结果**: [待测试]

**状态**: [待执行]

---

### 3.3 Multi-Hop场景（5个QA对）

**用例ID**: TC-003-001

**用例名称**: Multi-Hop问题测试

**前置条件**:
- 已构建CKG
- 已生成10个chunks的QA对

**测试步骤**:
1. 运行Simple RAG Pipeline
2. 运行CKG+MVG Pipeline
3. LLM-as-Judge评估
4. 记录结果

**预期结果**:
- Simple RAG胜率: 10-20%
- CKG+MVG胜率: 70-80%
- 平局率: 10%

**实际结果**: [待测试]

**状态**: [待执行]

---

### 3.4 API工作流测试

**用例ID**: TC-004-001

**用例名称**: 4个API完整工作流测试

**前置条件**:
- 后端服务运行正常
- 用户已登录
- CKG已构建

**测试步骤**:
1. 调用API 0: Select Relevant Entities
2. 调用API 1: Get MVG Data
3. 调用API 2: Generate Relationship JSON
4. 验证返回数据格式
5. 验证数据一致性

**预期结果**:
- 所有API调用成功
- 返回数据格式正确
- MVG数据一致（API 1和API 2基于相同MVG）

**实际结果**: [待测试]

**状态**: [待执行]

**实现状态**: 
- ✅ 后端：所有 API 已实现
- ❌ 前端：未实现调用逻辑

---

### 3.5 UI 交互流程测试

**用例ID**: TC-005-001

**用例名称**: Chat 交互流程测试

**前置条件**:
- 插件已安装
- 用户已登录

**测试步骤**:
1. 打开插件
2. 切换到 Chat 区域
3. 输入问题
4. 点击发送
5. 验证结果展示
6. 点击结果
7. 验证底部 Tag 展开
8. 切换底部 Tag（MVG/Chats/Smart Context）

**预期结果**:
- 所有交互正常
- 数据正确展示
- Tag 切换流畅

**实际结果**: [待测试]

**状态**: ❌ 未实现（需要先实现 Chat 区域和底部 Tag）

---

### 3.6 顶部 Tag 切换测试

**用例ID**: TC-006-001

**用例名称**: 顶部 Tag 切换测试

**前置条件**:
- 插件已安装
- 用户已登录

**测试步骤**:
1. 打开插件
2. 验证顶部是否有 Chat 和 Data Tag
3. 点击 Chat Tag，验证切换到 Chat 区域
4. 点击 Data Tag，验证切换到 Data 区域

**预期结果**:
- 顶部 Tag 正常显示
- Tag 切换流畅
- 内容正确切换

**实际结果**: [待测试]

**状态**: ❌ 未实现（需要先实现顶部 Tag）

---

### 3.7 底部 Tag 切换测试

**用例ID**: TC-007-001

**用例名称**: 底部 Tag 切换测试

**前置条件**:
- 插件已安装
- 用户已登录
- 已有 Chat 结果

**测试步骤**:
1. 在 Chat 区域输入问题并获得结果
2. 点击结果
3. 验证底部 Tag 展开
4. 切换 MVG/Chats/Smart Context Tag
5. 验证内容正确切换

**预期结果**:
- 底部 Tag 正常展开
- Tag 切换流畅
- 内容正确显示

**实际结果**: [待测试]

**状态**: ❌ 未实现（需要先实现底部 Tag 和 Chat 交互）

## 4. 测试环境

### 4.1 环境配置

- **后端**: FastAPI服务，PostgreSQL + Neo4j
- **前端**: Chrome扩展插件
- **LLM**: GPT-4或Claude Sonnet 4.5（用于评估）
- **数据**: Sys2path Chat History（约20个sessions）

### 4.2 测试数据

- **语料库**: Sys2path Chat History
- **QA对**: 15个（每个场景5个）
- **Ground Truth**: LLM生成，人工审核

## 5. 测试执行计划

### 5.1 Phase 1: 数据准备（3-5天）

- [ ] 收集Chat History数据
- [ ] 构建CKG
- [ ] 生成QA对（15个）

### 5.2 Phase 2: 系统实现（3-5天）

- [ ] 实现Simple RAG Pipeline
- [ ] 实现CKG+MVG Pipeline
- [ ] 实现LLM-as-Judge评估

### 5.3 Phase 3: 测试执行（2-3天）

- [ ] 运行所有测试用例
- [ ] 收集测试结果
- [ ] 分析数据

### 5.4 Phase 4: 报告生成（1-2天）

- [ ] 生成测试报告
- [ ] 分析结果
- [ ] 提出改进建议

## 6. 测试报告模板

### 6.1 测试结果汇总

| 场景 | QA对数 | Simple RAG胜率 | CKG+MVG胜率 | 平局率 |
|------|--------|---------------|-------------|--------|
| Single-Chunk | 5 | [结果] | [结果] | [结果] |
| Mid-Range | 5 | [结果] | [结果] | [结果] |
| Multi-Hop | 5 | [结果] | [结果] | [结果] |

### 6.2 详细结果

**场景**: Single-Chunk

| QA对ID | Simple RAG结果 | CKG+MVG结果 | 胜者 | 备注 |
|--------|----------------|-------------|------|------|
| QA-001 | [答案] | [答案] | [A/B/TIE] | [备注] |
| ... | ... | ... | ... | ... |

### 6.3 错误分析

- **Simple RAG失败案例**: 分析失败原因
- **CKG+MVG失败案例**: 分析失败原因
- **改进建议**: 基于错误分析提出改进

## 7. 成功标准

测试成功需满足：

1. ✅ **趋势验证**: 胜率随chunk数量增加从Simple RAG转向CKG+MVG
2. ✅ **统计显著性**: 差异显著（非51% vs 49%）
3. ✅ **无循环推理**: 方法不预设CKG的图结构
4. ✅ **公平比较**: 两个系统使用相同的token预算和LLM
5. ✅ **可执行洞察**: 结果清晰显示何时/为何MVG有帮助

## 8. 潜在问题和缓解措施

### 8.1 随机Chunks过于不相关

**问题**: 即使10个chunks，LLM也无法形成连贯问题

**缓解措施**:
- 增加采样尝试次数（如尝试20次）
- 或放宽为"半随机"：要求至少一个共享关键词
- 记录每个场景需要的尝试次数

### 8.2 LLM-as-Judge偏差

**问题**: Judge可能偏向更详细的答案或特定风格

**缓解措施**:
- 使用多个judge模型（GPT-4, Claude等）并比较
- 人工验证子集（如20%的评估）
- 在judge输出中包含"reasoning"字段以提高透明度

### 8.3 Token预算约束

**问题**: MVG可能需要更多tokens来表达图路径

**缓解措施**:
- 使用多个token预算测试（1k, 2k, 4k）
- 跨预算报告结果
- 考虑"token效率"：每1k tokens的质量

## 9. 相关文档

- [CKG评估框架](../../temp_input/CKG_Evaluation_Framework.md)
- [接口设计文档](../4-api-design/api-design-mvg-workflow-v1.0.md)
- [数据流转设计文档](../5-data-flow/data-flow-chat-interaction-v1.0.md)


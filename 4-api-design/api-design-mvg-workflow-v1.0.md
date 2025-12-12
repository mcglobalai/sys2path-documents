# MVG 工作流 API 接口设计文档

**版本**: v1.0.0  
**创建日期**: 2025-12-12  
**最后更新**: 2025-12-12

## 1. 接口概述

用户输入一个问题后，系统通过4个API的完整工作流返回以下结构化数据：
- **MVG可视化图 + Item List**: 知识图谱的可视化数据，包含节点、边和详细的chunk文本
- **Chat List**: 与问题最相关的session列表（按相关性排序）
- **Playbook (Structured JSON)**: 实体关系的结构化输出，包含摘要和路径

**完整工作流**:
```
Question → API 0 (Select Entities) → API 1 (MVG Data) + API 2 (Playbook) → Structured Output
```

## 2. 核心API接口

### 2.1 API 0: 选择相关实体

**Endpoint**: `POST /api/v1/entities/users/{user_id}/select-relevant`

**描述**: 从用户的CKG中选择与问题最相关的最小实体集合

**请求参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| user_id | string | 是 | 用户ID（路径参数） |
| question | string | 是 | 用户问题 |
| top_n_candidates | integer | 否 | 候选实体数量（默认: 100） |
| max_selected | integer | 否 | 最大选择数量（默认: 20） |
| session_ids | array[string] | 否 | 过滤特定sessions |

**请求示例**:
```json
{
  "question": "How does neural network training work?",
  "top_n_candidates": 100,
  "max_selected": 20,
  "session_ids": ["session_ml_001", "session_ml_002"]
}
```

**响应示例**:
```json
{
  "success": true,
  "message": "Selected 5 relevant entities",
  "question": "How does neural network training work?",
  "selected_entities": [
    "Neural Network",
    "Backpropagation",
    "Gradient Descent",
    "Loss Function",
    "Training Data"
  ],
  "num_candidates_considered": 100,
  "processing_time_seconds": 1.23
}
```

**代码位置**:
- API路由: `sys2path-dev/api/routes/entities.py:19-96`
- 核心函数: `RelevanceSelector.select_relevant_entities()`
- 位置: `sys2path-dev/src/reflect/relevance.py:36-78`

**工作流程**:
1. 加载用户CKG
2. 调用 `_get_top_entities()` - 按rank获取top N entities
3. 调用 `_llm_select_entities()` - LLM精选最小必要集合
4. 返回精选的entity names

---

### 2.2 API 1: 获取MVG可视化数据

**Endpoint**: `POST /api/v1/users/{user_id}/ckg/get-mvg-data-from-sessions`

**描述**: 构建MVG并返回可视化数据，包含节点、边、chunks和session相关性

**请求参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| user_id | string | 是 | 用户ID（路径参数） |
| session_ids | array[string] | 是 | 会话ID列表 |
| entity_names | array[string] | 否 | 实体名称列表（从API 0获得） |
| rank_threshold | float | 否 | 排名阈值（默认: 0.0） |
| expansion_depth | integer | 否 | 扩展深度（默认: 0） |
| max_entities | integer | 否 | 最大实体数（默认: 50） |
| include_shortest_paths | boolean | 否 | 包含最短路径（默认: false） |
| include_chunks | boolean | 否 | 包含chunks（默认: false） |
| include_session_relevance | boolean | 否 | 包含session相关性（默认: false） |
| session_relevance_method | string | 否 | 相关性计算方法: "frequency" / "weighted" / "centrality"（默认: "frequency"） |

**请求示例**:
```json
{
  "session_ids": ["session_ml_001", "session_ml_002"],
  "entity_names": ["Neural Network", "Backpropagation", "Gradient Descent"],
  "rank_threshold": 0.0,
  "expansion_depth": 0,
  "max_entities": 50,
  "include_shortest_paths": true,
  "include_chunks": true,
  "include_session_relevance": true,
  "session_relevance_method": "frequency"
}
```

**响应示例**:
```json
{
  "success": true,
  "nodes": [
    {
      "id": "entity_id",
      "label": "Neural Network",
      "value": 0.85,
      "title": "Neural Network\nRank: 0.85",
      "group": "ML Concept"
    }
  ],
  "edges": [
    {
      "from": "entity_id_1",
      "to": "entity_id_2",
      "label": "",
      "weight": 1,
      "chunks": ["chunk text 1", "chunk text 2"]
    }
  ],
  "stats": {
    "total_entities": 150,
    "filtered_entities": 10,
    "threshold": 0.0,
    "session_count": 2
  },
  "session_relevance": {
    "method": "frequency",
    "scores": {
      "session_ml_001": 0.85
    },
    "ranked_sessions": [
      {
        "session_id": "session_ml_001",
        "relevance_score": 0.85,
        "chunk_count": 15
      }
    ]
  }
}
```

**代码位置**:
- API路由: `sys2path-dev/api/main.py:697-947`
- 核心函数: `PathFinding.construct_mvg()` - `sys2path-dev/src/reflect/pathfinding.py:442-586`
- Session相关性: `MinimalViableGraph.calculate_session_relevance()` - `sys2path-dev/src/reflect/pathfinding.py:131-250`

**工作流程**:
1. 从session_ids获取entities（如果没提供entity_names）
2. 过滤和排序entities
3. 构建MVG（调用 `PathFinding.construct_mvg()`）
4. 生成nodes和edges
5. 添加chunks到edges
6. 计算session相关性（调用 `mvg.calculate_session_relevance()`）

**Session相关性计算方法**:
- **frequency**: 按chunk出现频率 `scores = {session_id: count / total_chunks}`
- **weighted**: 按entity rank加权，高rank的entity权重更大
- **centrality**: 按最短路径中心性，出现在更多最短路径中的session得分更高

---

### 2.3 API 2: 生成关系JSON（Playbook）

**Endpoint**: `POST /api/v1/entities/users/{user_id}/generate-relationship-json`

**描述**: 生成MVG实体关系的结构化JSON，包含摘要和路径

**请求参数**:

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| user_id | string | 是 | 用户ID（路径参数） |
| question | string | 是 | 用户问题 |
| entity_names | array[string] | 是 | 实体名称列表（从API 0获得） |
| session_ids | array[string] | 否 | 会话ID列表（可选） |
| max_pairs | integer | 否 | 最大关系对数（默认: null，不限制） |
| include_intent_ranking | boolean | 否 | 包含意图排名（默认: true） |
| intent_analysis | object | 否 | 意图分析结果（如果为null会自动生成） |

**请求示例**:
```json
{
  "question": "How does neural network training work?",
  "entity_names": ["Neural Network", "Backpropagation", "Gradient Descent"],
  "session_ids": ["session_ml_001"],
  "max_pairs": null,
  "include_intent_ranking": true,
  "intent_analysis": null
}
```

**响应示例**:
```json
{
  "success": true,
  "message": "Generated 3 relationships",
  "question": "How does neural network training work?",
  "entity_names": ["Neural Network", "Backpropagation", "Gradient Descent"],
  "relationship_json": {
    "Neural Network-Backpropagation": {
      "summary": "Backpropagation is the core training algorithm for neural networks...",
      "path": ["Neural Network", "Backpropagation"],
      "pair_ranking": 0.92,
      "relevance": {
        "right_questions": [0.85, 0.78],
        "action_items": [0.65]
      }
    },
    "Backpropagation-Gradient Descent": {
      "summary": "Gradient descent is the optimization method that backpropagation feeds into...",
      "path": ["Backpropagation", "Intermediate Entity", "Gradient Descent"],
      "pair_ranking": 0.88,
      "relevance": {
        "right_questions": [0.82, 0.71],
        "action_items": [0.70, 0.55]
      }
    }
  },
  "num_relationships": 3,
  "num_chunks": 15,
  "processing_time_seconds": 2.34
}
```

**代码位置**:
- API路由: `sys2path-dev/api/routes/entities.py:252-349`
- 核心函数: `MVGRelationshipJSON.generate_json()`
- 位置: `sys2path-dev/src/reflect/mvg_relationship_json.py:40-150`

**工作流程**:
1. 加载用户CKG
2. 构建MVG（调用 `PathFinding.construct_mvg()`）
3. 生成intent analysis（如果需要且未提供，调用 `QueryExpander.expand_query()`）
4. 生成关系JSON（调用 `MVGRelationshipJSON.generate_json()`）
   - 遍历MVG中的所有shortest_paths
   - 为每个entity pair调用LLM生成summary
   - 如果有intent_analysis，计算relevance scores

---

### 2.4 API 3: Session相关性列表（Chat List）

**描述**: 从API 1的响应中直接获取，无需单独调用

**数据来源**: API 1响应中的 `session_relevance.ranked_sessions` 字段

**数据结构**:
```json
{
  "session_relevance": {
    "method": "frequency",
    "scores": {
      "session_ml_001": 0.85,
      "session_ml_002": 0.65
    },
    "ranked_sessions": [
      {
        "session_id": "session_ml_001",
        "relevance_score": 0.85,
        "chunk_count": 15
      },
      {
        "session_id": "session_ml_002",
        "relevance_score": 0.65,
        "chunk_count": 8
      }
    ]
  }
}
```

**优点**: 已经按相关性排序，直接就是用户问题最相关的sessions

---

## 3. 完整工作流时序图

```mermaid
sequenceDiagram
    participant User as 用户
    participant Frontend as 前端插件
    participant API0 as API 0<br/>Select Entities
    participant API1 as API 1<br/>MVG Data
    participant API2 as API 2<br/>Playbook
    participant CKG as CKG服务

    User->>Frontend: 输入问题
    Frontend->>API0: POST /entities/select-relevant<br/>{question, session_ids}
    API0->>CKG: 加载CKG
    API0->>API0: _get_top_entities()<br/>按rank获取top N
    API0->>API0: _llm_select_entities()<br/>LLM精选集合
    API0-->>Frontend: 返回selected_entities

    Frontend->>API1: POST /ckg/get-mvg-data-from-sessions<br/>{session_ids, entity_names,<br/>include_session_relevance: true}
    API1->>CKG: 加载CKG
    API1->>API1: PathFinding.construct_mvg()<br/>构建MVG
    API1->>API1: calculate_session_relevance()<br/>计算session相关性
    API1-->>Frontend: 返回{nodes, edges,<br/>session_relevance}

    Frontend->>API2: POST /entities/generate-relationship-json<br/>{question, entity_names,<br/>include_intent_ranking: true}
    API2->>CKG: 加载CKG
    API2->>API2: PathFinding.construct_mvg()<br/>构建MVG
    API2->>API2: QueryExpander.expand_query()<br/>生成intent analysis
    API2->>API2: MVGRelationshipJSON.generate_json()<br/>生成关系JSON
    API2-->>Frontend: 返回relationship_json

    Frontend->>Frontend: 合并数据<br/>MVG可视化 + Chat List + Playbook
    Frontend->>User: 显示结构化结果
```

## 4. 数据流向

```
用户问题
  ↓
API 0: 选择相关实体
  ↓
API 1: 构建MVG + 计算Session相关性
  ↓
API 2: 生成关系JSON（Playbook）
  ↓
前端整合:
  - MVG可视化图: API 1 的 nodes + edges
  - Item详情: API 1 的 edges[].chunks
  - Chat List: API 1 的 session_relevance.ranked_sessions
  - Playbook: API 2 的 relationship_json
```

## 5. 关键设计要点

### 5.1 为什么需要session_ids？

虽然构建MVG本身只需要entity_names，但session_ids有以下作用：
- **模式A（无entity_names）**: 从chunks反向找entities
- **计算session_relevance**: 告诉用户这些知识来自哪些sessions
- **统计信息**: response中的`session_count`字段
- **追溯来源**: 前端可能需要知道数据来源

**API优化建议**: session_ids应该改为可选参数

### 5.2 Session相关性三种计算方法

| 方法 | 说明 | 适用场景 |
|------|------|----------|
| frequency | 简单频率统计，session出现的chunk数量占比 | 快速计算，适合大多数场景 |
| weighted | 按entity重要性加权，高rank的entity权重更大 | 需要突出重要实体 |
| centrality | 按路径中心性，出现在更多最短路径中的session得分更高 | 需要强调路径重要性 |

### 5.3 数据一致性保证

所有输出都基于同一个MVG构建，保证数据一致性：
- API 1和API 2都调用 `PathFinding.construct_mvg()`
- 使用相同的entity_names和question
- 确保MVG可视化、Chat List和Playbook基于同一知识图谱

## 6. 错误处理

### 6.1 常见错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|----------|
| 400 | 请求参数错误 | 检查请求参数格式和必填项 |
| 404 | 用户或资源不存在 | 检查user_id和session_ids |
| 500 | 服务器内部错误 | 检查CKG数据和服务状态 |

### 6.2 错误响应格式

```json
{
  "success": false,
  "error": "Error message",
  "detail": "Detailed error information"
}
```

## 7. 性能要求

- API 0响应时间: < 2秒（P95）
- API 1响应时间: < 5秒（P95）
- API 2响应时间: < 3秒（P95）
- 完整工作流总时间: < 10秒（P95）

## 8. 已知问题和改进建议

### 8.1 API 设计问题

#### 问题 1: session_ids 必填但应可选
**位置**: API 1 - `POST /api/v1/users/{user_id}/ckg/get-mvg-data-from-sessions`

**问题**: 当前 API 要求 `session_ids` 必须提供（`min_items=1`），但理论上如果有 `entity_names`，`session_ids` 应该可选

**影响**: 
- 限制了 API 的灵活性
- 增加了不必要的参数要求

**建议**: 
- 修改 API 验证逻辑，`session_ids` 改为可选
- 当只有 `entity_names` 时，直接构建 MVG
- 当有 `session_ids` 时，额外计算 `session_relevance`
- 两者都有时，两个功能都用

#### 问题 2: API 响应时间可能较长
**位置**: API 1 和 API 2

**问题**: MVG 构建和关系 JSON 生成可能耗时较长

**建议**:
- 实现异步处理机制
- 添加进度反馈
- 考虑缓存策略

### 8.2 前端集成问题

#### 问题 1: 前端未集成 Chat 工作流
**问题**: 4个 API 的后端已实现，但前端未调用

**建议**:
- 实现 Chat 输入组件
- 实现 4个 API 的调用逻辑
- 实现结果整合和展示

#### 问题 2: 缺少错误处理
**问题**: API 调用失败时的错误处理可能不完善

**建议**:
- 统一错误处理机制
- 提供友好的错误提示
- 实现重试机制

## 9. 相关文档

- [数据流转设计](../5-data-flow/data-flow-chat-interaction-v1.0.md)
- [用户故事文档](../2-user-stories/user-story-plugin-interaction-v1.0.md)
- [产品设计文档](../3-product-design/product-design-plugin-v1.0.md)
- [产品功能需求文档](../1-requirements/requirement-v1-freeze-sprint-v1.0.md)


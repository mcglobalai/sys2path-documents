# Chat 交互数据流转设计

**版本**: v1.0.0  
**创建日期**: 2025-12-12  
**更新日期**: 2025-12-12

## 1. 数据流转概述

用户通过Chat区域输入问题后，系统通过4个API的完整工作流，将用户问题转换为结构化的知识输出。数据流转的核心是：**Question → Entities → MVG → Structured Output**

**完整流程**:
1. 用户输入问题
2. API 0选择相关实体
3. API 1生成MVG可视化数据
4. API 2生成Playbook（关系JSON）
5. 前端整合并展示结构化结果

## 2. 数据模型

### 2.1 Entity模型

```json
{
  "entity_id": "string",
  "entity_name": "string",
  "absolute_rank": 0.85,
  "relative_rank": 0.72,
  "occurrences": ["chunk_id_1", "chunk_id_2"]
}
```

### 2.2 MVG数据结构

```json
{
  "nodes": [
    {
      "id": "entity_id",
      "label": "Entity Name",
      "value": 0.85,
      "title": "Entity Name\nRank: 0.85",
      "group": "Category"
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
  }
}
```

### 2.3 Relationship JSON结构（Playbook）

```json
{
  "entity_pair_key": {
    "summary": "Relationship summary text...",
    "path": ["Entity A", "Intermediate Entity", "Entity B"],
    "pair_ranking": 0.92,
    "relevance": {
      "right_questions": [0.85, 0.78],
      "action_items": [0.65]
    }
  }
}
```

### 2.4 Session Relevance结构

```json
{
  "method": "frequency",
  "scores": {
    "session_id": 0.85
  },
  "ranked_sessions": [
    {
      "session_id": "session_ml_001",
      "relevance_score": 0.85,
      "chunk_count": 15
    }
  ]
}
```

## 3. 数据流转流程

### 3.1 阶段1: 实体选择

**输入**: 用户问题 + 可选session_ids

**处理**:
1. 加载用户CKG
2. 如果提供session_ids，过滤相关chunks
3. 按absolute_rank排序，取top N candidates
4. LLM从candidates中精选最小必要集合

**输出**: 精选的entity names列表

**数据流**:
```
Question + Session IDs
  ↓
CKG加载
  ↓
Entity过滤（按session_ids，如有）
  ↓
Top N排序（按absolute_rank）
  ↓
LLM精选
  ↓
Selected Entities
```

### 3.2 阶段2: MVG构建

**输入**: session_ids + entity_names（从阶段1）

**处理**:
1. 加载用户CKG
2. 构建MVG（PathFinding.construct_mvg）
   - 找到entities之间的最短路径
   - 过滤和排序entities
   - 生成nodes和edges
3. 添加chunks到edges
4. 计算session相关性

**输出**: 
- nodes: 实体节点列表
- edges: 关系边列表（包含chunks）
- session_relevance: 相关会话列表

**数据流**:
```
Session IDs + Entity Names
  ↓
CKG加载
  ↓
MVG构建（最短路径算法）
  ↓
Nodes + Edges生成
  ↓
Chunks添加到Edges
  ↓
Session相关性计算
  ↓
MVG Data + Session Relevance
```

### 3.3 阶段3: Playbook生成

**输入**: question + entity_names（从阶段1）

**处理**:
1. 加载用户CKG
2. 构建MVG（与阶段2相同）
3. 生成intent analysis（如需要）
4. 生成关系JSON
   - 遍历MVG中的所有shortest_paths
   - 为每个entity pair调用LLM生成summary
   - 计算relevance scores（如有intent_analysis）

**输出**: relationship_json（结构化实体关系）

**数据流**:
```
Question + Entity Names
  ↓
CKG加载
  ↓
MVG构建
  ↓
Intent Analysis生成（可选）
  ↓
关系JSON生成（LLM生成summary）
  ↓
Relationship JSON
```

### 3.4 阶段4: 前端整合

**输入**: 
- API 1返回的MVG数据
- API 1返回的session_relevance
- API 2返回的relationship_json

**处理**:
1. 整合MVG可视化数据（nodes + edges）
2. 提取Item详情（edges[].chunks）
3. 提取Chat List（session_relevance.ranked_sessions）
4. 整合Playbook（relationship_json）

**输出**: 前端展示的结构化数据

**数据流**:
```
API 1 Response (MVG Data)
  ↓
API 1 Response (Session Relevance)
  ↓
API 2 Response (Relationship JSON)
  ↓
前端数据整合
  ↓
结构化展示:
  - MVG可视化图
  - Item详情
  - Chat List
  - Playbook
```

## 4. 时序图

```mermaid
sequenceDiagram
    participant U as 用户
    participant F as 前端
    participant A0 as API 0<br/>Select Entities
    participant A1 as API 1<br/>MVG Data
    participant A2 as API 2<br/>Playbook
    participant CKG as CKG服务

    U->>F: 输入问题
    F->>A0: POST /entities/select-relevant<br/>{question}
    A0->>CKG: 加载CKG
    A0->>A0: 实体过滤和排序
    A0->>A0: LLM精选实体
    A0-->>F: {selected_entities}

    par 并行调用
        F->>A1: POST /ckg/get-mvg-data-from-sessions<br/>{session_ids, entity_names}
        A1->>CKG: 加载CKG
        A1->>A1: 构建MVG
        A1->>A1: 计算Session相关性
        A1-->>F: {nodes, edges, session_relevance}
    and
        F->>A2: POST /entities/generate-relationship-json<br/>{question, entity_names}
        A2->>CKG: 加载CKG
        A2->>A2: 构建MVG
        A2->>A2: 生成Intent Analysis
        A2->>A2: 生成关系JSON
        A2-->>F: {relationship_json}
    end

    F->>F: 数据整合
    F->>U: 显示结构化结果
```

## 5. 数据一致性保证

### 5.1 MVG一致性

API 1和API 2都调用 `PathFinding.construct_mvg()`，使用相同的参数：
- 相同的entity_names
- 相同的question
- 相同的CKG数据

确保MVG可视化、Chat List和Playbook基于同一知识图谱。

### 5.2 数据同步

- API 1和API 2可以并行调用（都基于API 0的结果）
- 两个API都构建MVG，但用途不同：
  - API 1: 用于可视化展示
  - API 2: 用于生成结构化关系JSON

### 5.3 缓存策略

- API 0的结果（selected_entities）可以缓存，用于后续API调用
- API 1和API 2的MVG构建结果可以缓存（基于相同的entity_names和question）

## 6. 数据流转优化

### 6.1 并行调用

API 1和API 2可以并行调用，因为它们：
- 都基于API 0的结果（entity_names）
- 都构建MVG，但用途不同
- 互不依赖

### 6.2 增量更新

- 如果用户修改问题，只需重新调用API 0，然后并行调用API 1和API 2
- 如果只查看不同视图（MVG/Chats/Smart Context），无需重新调用API

### 6.3 数据压缩

- MVG数据可以压缩传输（特别是chunks）
- 前端可以按需加载chunks（点击edge时才加载）

## 7. 错误处理流程

### 7.1 API调用失败

```
API 0失败 → 无法继续，提示用户重试
API 1失败 → 显示错误，但可以显示API 2的结果（Playbook）
API 2失败 → 显示错误，但可以显示API 1的结果（MVG可视化）
```

### 7.2 数据缺失

- 如果selected_entities为空，提示用户问题无法匹配知识库
- 如果MVG为空，提示用户相关实体之间无连接
- 如果session_relevance为空，提示无相关会话

## 8. 数据流转优化建议

### 8.1 并行调用优化

**当前状态**: API 1 和 API 2 可以并行调用，但设计文档未明确说明

**建议**:
- 前端实现并行调用逻辑
- 使用 Promise.all() 同时调用 API 1 和 API 2
- 优化整体响应时间（从串行 ~8秒 优化到并行 ~5秒）

### 8.2 缓存策略

**当前状态**: 缺少 API 结果缓存

**建议**:
- 缓存 API 0 的结果（selected_entities），基于 question 的 hash
- 缓存 API 1 和 API 2 的结果，基于 entity_names 和 question 的组合
- 实现缓存失效机制（当 CKG 更新时）

### 8.3 增量更新

**当前状态**: 每次都需要完整调用所有 API

**建议**:
- 如果用户只修改问题，只需重新调用 API 0，然后并行调用 API 1 和 API 2
- 如果用户只切换视图（MVG/Chats/Smart Context），无需重新调用 API

### 8.4 数据压缩

**当前状态**: MVG 数据可能较大

**建议**:
- 压缩传输数据（特别是 chunks）
- 前端按需加载 chunks（点击 edge 时才加载）
- 实现分页加载大量数据

## 9. 相关文档

- [接口设计文档](../4-api-design/api-design-mvg-workflow-v1.0.md)
- [用户故事文档](../2-user-stories/user-story-plugin-interaction-v1.0.md)
- [产品设计文档](../3-product-design/product-design-plugin-v1.0.md)
- [产品功能需求文档](../1-requirements/requirement-v1-freeze-sprint-v1.0.md)


# Sys2Path Plugin 产品功能需求文档

**版本**: v1.0.0  
**创建日期**: 2025-12-12  
**更新日期**: 2025-12-12  
**作者**: Sys2Path Team

## 1. 需求背景

Sys2Path Plugin 是一个基于个人知识图谱的智能对话和知识管理 Chrome 扩展插件。本文档基于现有 API、数据流转设计和用户故事，反向总结产品需要实现的功能需求。

**核心价值**:
- 整合多平台 AI 对话记录，构建个人知识图谱
- 基于知识图谱提供结构化、可追溯的智能回答
- 可视化展示概念之间的关系和知识来源

## 2. 功能需求分类

### 2.1 用户管理功能

#### 2.1.1 用户注册和登录
**实现状态**: ✅ 已实现

**功能描述**: 用户注册账号、登录认证

**相关API**:
- `POST /api/v1/users/` - 用户注册
- `POST /api/v1/auth/login` - 用户登录

**前端实现**: `UserAuth.vue` 组件已实现登录/注册界面

**问题和建议**:
- 无

---

#### 2.1.2 访客模式
**实现状态**: ✅ 已实现

**功能描述**: 支持访客模式，功能受限但可查看

**前端实现**: `App.vue` 中已实现 `isGuest` 状态管理

**问题和建议**:
- 无

---

### 2.2 数据管理功能

#### 2.2.1 Conversation 自动导入
**实现状态**: ⚠️ 部分实现

**功能描述**: 自动检测并导入 ChatGPT、Claude、Grok、Gemini 的 Conversation

**实现情况**:
- ✅ 前端：`content.ts` 已实现页面内容提取
- ✅ 前端：`session-storage.ts` 已实现本地存储
- ⚠️ 前端：自动导入逻辑可能不完整

**问题和建议**:
- 需要验证各平台的自动导入是否正常工作
- 建议添加导入状态提示

---

#### 2.2.2 Conversation 手动保存
**实现状态**: ✅ 已实现

**功能描述**: 用户手动点击保存当前页面内容

**前端实现**: `content.ts` 中的 `extractReadableText()` 函数

**问题和建议**:
- 无

---

#### 2.2.3 Conversation List 展示（Data 区域）
**实现状态**: ⚠️ 部分实现

**功能描述**: 在 Data 区域显示所有保存的 Conversation

**实现情况**:
- ✅ 后端：`GET /api/v1/sessions/users/{user_id}/sessions` - 获取会话列表
- ✅ 前端：`IndexedSessionList.vue` 已实现会话列表展示
- ❌ 前端：缺少顶部 Data Tag 切换（当前只有 Overview 和 Indexed Chats Tab）

**相关API**:
- `GET /api/v1/sessions/users/{user_id}/sessions` - 获取会话列表
- `GET /api/v1/sessions/users/{user_id}/sessions/{session_id}` - 获取会话详情
- `DELETE /api/v1/sessions/users/{user_id}/sessions/{session_id}` - 删除会话

**问题和建议**:
- **问题**: 前端缺少 Data 区域（顶部 Chat/Data Tag 切换）
- **建议**: 实现顶部 Tag 切换，将 IndexedSessionList 整合到 Data 区域

---

#### 2.2.4 Conversation 同步
**实现状态**: ✅ 已实现

**功能描述**: 将本地 Conversation 同步到服务器，构建知识图谱

**相关API**:
- `POST /api/v1/sessions/users/{user_id}/sessions` - 创建会话
- `POST /api/v1/users/{user_id}/ckg/add-text` - 处理文本，构建CKG
- `POST /api/v1/users/{user_id}/ckg/calculate-rankings` - 计算实体排名

**工作流程**:
1. 创建 Session（status: captured）
2. 自动调用 add-text（status: processed）
3. 自动调用 calculate-rankings（status: synced）

**前端实现**: `IndexedSessionList.vue` 中的同步功能

**问题和建议**:
- 同步状态显示需要更清晰
- 建议添加同步进度提示

---

#### 2.2.5 Conversation 批量操作
**实现状态**: ✅ 已实现

**功能描述**: 支持批量选择和删除 Conversation

**前端实现**: `IndexedSessionList.vue` 中已实现批量选择

**问题和建议**:
- 无

---

### 2.3 Chat 交互功能

#### 2.3.1 Chat 区域 UI
**实现状态**: ❌ 未实现

**功能描述**: 顶部 Chat Tag，类似 ChatGPT 的对话界面

**需求**:
- 首次打开显示输入框和按钮
- 消息列表（用户消息 + 系统回复）
- 每条结果可点击

**问题和建议**:
- **问题**: 前端完全缺失 Chat 区域 UI
- **建议**: 
  - 实现顶部 Chat/Data Tag 切换
  - 实现 Chat 输入框和消息列表组件
  - 参考 ChatGPT 的交互设计

---

#### 2.3.2 Chat 交互工作流（4个API）
**实现状态**: ✅ 后端已实现，❌ 前端未集成

**功能描述**: 用户输入问题，系统返回结构化结果

**API 工作流**:
1. API 0: `POST /api/v1/entities/users/{user_id}/select-relevant` - 选择相关实体 ✅
2. API 1: `POST /api/v1/users/{user_id}/ckg/get-mvg-data-from-sessions` - 获取 MVG 数据 ✅
3. API 2: `POST /api/v1/entities/users/{user_id}/generate-relationship-json` - 生成 Playbook ✅
4. Session Relevance: 从 API 1 返回 ✅

**实现情况**:
- ✅ 后端：所有 API 已实现
- ❌ 前端：未实现 Chat 交互 UI，未调用这些 API

**问题和建议**:
- **问题**: 前端缺少 Chat 交互流程
- **建议**: 
  - 实现 Chat 输入组件
  - 实现 4个 API 的调用逻辑
  - 实现结果展示组件

---

#### 2.3.3 对话状态恢复
**实现状态**: ❌ 未实现

**功能描述**: 打开插件时自动恢复上次的聊天状态

**相关API**: 
- ❌ `GET /api/v1/users/{user_id}/conversations/latest` - 此 API 可能未实现

**问题和建议**:
- **问题**: 缺少对话状态管理 API
- **建议**: 
  - 后端实现对话状态存储和查询 API
  - 前端实现状态恢复逻辑

---

#### 2.3.4 历史 Chat 查询
**实现状态**: ❌ 未实现

**功能描述**: 查看历史 Chat 记录

**相关API**:
- ❌ `GET /api/v1/users/{user_id}/conversations` - 可能未实现
- ❌ `GET /api/v1/users/{user_id}/conversations/{conversation_id}` - 可能未实现

**问题和建议**:
- **问题**: 缺少对话历史管理功能
- **建议**: 
  - 后端实现对话历史存储和查询 API
  - 前端实现历史记录列表和详情查看

---

#### 2.3.5 Chat 关联数据查询
**实现状态**: ❌ 未实现

**功能描述**: 查看某个 Chat 关联的所有数据与信息

**相关API**:
- ❌ `GET /api/v1/users/{user_id}/conversations/{conversation_id}/related-data` - 未实现

**问题和建议**:
- **问题**: 缺少关联数据查询功能
- **建议**: 
  - 后端实现关联数据查询 API
  - 前端实现关联数据展示组件

---

### 2.4 MVG 可视化功能

#### 2.4.1 MVG 图谱可视化
**实现状态**: ✅ 已实现

**功能描述**: 展示知识图谱的可视化（节点和边）

**相关API**:
- `POST /api/v1/users/{user_id}/ckg/get-mvg-data-from-sessions` - 获取 MVG 数据 ✅
- `POST /api/v1/users/{user_id}/ckg/get-user-mvg-data` - 获取用户级 MVG ✅

**前端实现**: `MVGVisualization.vue` 组件已实现

**问题和建议**:
- 无

---

#### 2.4.2 Entity List 展示
**实现状态**: ✅ 已实现

**功能描述**: 显示所有实体及其 ranking

**前端实现**: `SimpleEntityTable.vue` 组件已实现

**问题和建议**:
- 无

---

#### 2.4.3 Item 详情查看
**实现状态**: ⚠️ 部分实现

**功能描述**: 点击边查看关联的 chunk 文本

**实现情况**:
- ✅ 后端：API 1 返回 `edges[].chunks` 字段
- ⚠️ 前端：可能需要增强交互

**问题和建议**:
- 建议优化 Item 详情的展示方式（弹窗或侧边栏）

---

#### 2.4.4 底部 MVG Tag
**实现状态**: ❌ 未实现

**功能描述**: 底部 Tag 切换，显示 MVG 可视化

**需求**:
- 点击 Chat 结果后，底部 MVG Tag 默认展开
- 显示知识图谱可视化
- 显示 Entity List

**问题和建议**:
- **问题**: 前端缺少底部 Tag 结构
- **建议**: 
  - 实现底部 Tag 组件（MVG/Chats/Smart Context）
  - 实现折叠/展开功能
  - 整合现有 MVG 可视化组件

---

### 2.5 相关会话列表功能

#### 2.5.1 Session Relevance 计算
**实现状态**: ✅ 已实现

**功能描述**: 计算与问题相关的会话列表

**相关API**:
- API 1 返回 `session_relevance.ranked_sessions` 字段 ✅

**实现情况**:
- ✅ 后端：`calculate_session_relevance()` 已实现
- ❌ 前端：未展示相关会话列表

**问题和建议**:
- **问题**: 前端缺少相关会话列表展示
- **建议**: 
  - 实现底部 Chats Tag 组件
  - 展示 `ranked_sessions` 数据
  - 支持点击查看会话详情

---

### 2.6 Smart Context 功能

#### 2.6.1 Intent Analysis
**实现状态**: ✅ 后端已实现，❌ 前端未展示

**功能描述**: 意图分析，生成 right questions 和 action items

**相关API**:
- `POST /api/v1/entities/users/{user_id}/expand-query` - 生成意图分析 ✅

**实现情况**:
- ✅ 后端：API 已实现
- ❌ 前端：未展示 Intent Analysis

**问题和建议**:
- **问题**: 前端缺少 Intent Analysis 展示
- **建议**: 实现 Smart Context Tag，展示意图分析结果

---

#### 2.6.2 Playbook 展示
**实现状态**: ✅ 后端已实现，❌ 前端未展示

**功能描述**: 展示实体关系结构化输出

**相关API**:
- `POST /api/v1/entities/users/{user_id}/generate-relationship-json` - 生成关系 JSON ✅

**实现情况**:
- ✅ 后端：API 已实现
- ❌ 前端：未展示 Playbook

**问题和建议**:
- **问题**: 前端缺少 Playbook 展示
- **建议**: 
  - 在 Smart Context Tag 中展示 relationship_json
  - 优化结构化数据的展示方式

---

#### 2.6.3 Smart Context 生成
**实现状态**: ✅ 已实现

**功能描述**: 生成智能上下文摘要

**相关API**:
- `POST /api/v1/entities/users/{user_id}/generate-smart-context` - 生成智能上下文 ✅

**问题和建议**:
- 前端需要集成此 API 的调用和展示

---

#### 2.6.4 底部 Smart Context Tag
**实现状态**: ❌ 未实现

**功能描述**: 底部 Tag 切换，显示结构化输出

**需求**:
- 显示 Intent Analysis
- 显示 Playbook
- 显示经验总结

**问题和建议**:
- **问题**: 前端缺少 Smart Context Tag
- **建议**: 实现底部 Smart Context Tag，整合所有结构化输出

---

### 2.7 知识图谱构建功能

#### 2.7.1 CKG 构建
**实现状态**: ✅ 已实现

**功能描述**: 从文本构建知识图谱（entities, chunks, edges）

**相关API**:
- `POST /api/v1/users/{user_id}/ckg/add-text` - 添加文本到 CKG ✅
- `POST /api/v1/users/{user_id}/ckg/calculate-rankings` - 计算实体排名 ✅
- `GET /api/v1/users/{user_id}/ckg/stats` - 获取 CKG 统计 ✅

**问题和建议**:
- 无

---

#### 2.7.2 MVG 构建
**实现状态**: ✅ 已实现

**功能描述**: 构建最小可行图谱

**相关API**:
- `POST /api/v1/users/{user_id}/ckg/get-mvg-data-from-sessions` - 构建 MVG ✅
- `POST /api/v1/mvgs/users/{user_id}/mvgs/generate-from-sessions` - 从会话生成 MVG ✅

**问题和建议**:
- 无

---

## 3. 功能实现状态汇总

### ✅ 已实现功能（后端 + 前端）

1. 用户注册/登录
2. 访客模式
3. Conversation 手动保存
4. Conversation 同步到服务器
5. Conversation 批量操作
6. CKG 构建
7. MVG 构建
8. MVG 图谱可视化
9. Entity List 展示
10. Session 管理（创建、列表、详情、删除）

### ⚠️ 部分实现功能

1. Conversation 自动导入（逻辑可能不完整）
2. Conversation List 展示（缺少 Data 区域 Tag）
3. Item 详情查看（需要优化交互）

### ❌ 未实现功能

1. **Chat 区域 UI**（顶部 Chat Tag）
2. **Chat 交互工作流**（4个 API 的前端集成）
3. **对话状态恢复**
4. **历史 Chat 查询**
5. **Chat 关联数据查询**
6. **底部 Tag 结构**（MVG/Chats/Smart Context）
7. **相关会话列表展示**
8. **Intent Analysis 展示**
9. **Playbook 展示**

## 4. 关键问题和工程建议

### 4.1 API 设计问题

#### 问题 1: session_ids 必填但应可选
**位置**: `POST /api/v1/users/{user_id}/ckg/get-mvg-data-from-sessions`

**问题**: 当前 API 要求 `session_ids` 必须提供（`min_items=1`），但理论上如果有 `entity_names`，`session_ids` 应该可选

**建议**: 
- 修改 API 验证逻辑，`session_ids` 改为可选
- 当只有 `entity_names` 时，直接构建 MVG
- 当有 `session_ids` 时，额外计算 `session_relevance`

#### 问题 2: 缺少对话历史管理 API
**问题**: 用户故事中需要的历史 Chat 查询 API 未实现

**建议**:
- 实现 `GET /api/v1/users/{user_id}/conversations` - 获取对话列表
- 实现 `GET /api/v1/users/{user_id}/conversations/{conversation_id}` - 获取对话详情
- 实现 `GET /api/v1/users/{user_id}/conversations/latest` - 获取最新对话状态
- 实现 `GET /api/v1/users/{user_id}/conversations/{conversation_id}/related-data` - 获取关联数据

### 4.2 前端 UI 缺失

#### 问题 1: 缺少顶部 Tag 切换
**问题**: 设计要求的 Chat/Data Tag 切换未实现，当前只有 Overview 和 Indexed Chats Tab

**建议**:
- 重构 `App.vue`，实现顶部 Tag 结构
- Chat Tag: 对话界面
- Data Tag: 整合 IndexedSessionList

#### 问题 2: 缺少底部 Tag 结构
**问题**: 设计要求的底部 Tag（MVG/Chats/Smart Context）未实现

**建议**:
- 实现底部 Tag 组件
- MVG Tag: 整合现有 MVGVisualization
- Chats Tag: 展示 session_relevance.ranked_sessions
- Smart Context Tag: 展示 Intent Analysis 和 Playbook

#### 问题 3: 缺少 Chat 交互 UI
**问题**: Chat 区域完全缺失

**建议**:
- 实现 Chat 输入组件
- 实现消息列表组件
- 实现 4个 API 的调用逻辑
- 实现结果展示和交互

### 4.3 数据流转优化

#### 建议 1: API 并行调用
**问题**: API 1 和 API 2 可以并行调用，但当前设计未明确

**建议**: 
- 前端实现并行调用逻辑
- 优化整体响应时间

#### 建议 2: 缓存策略
**问题**: 缺少 API 结果缓存

**建议**:
- 缓存 API 0 的结果（selected_entities）
- 缓存 API 1 和 API 2 的结果（基于相同的 entity_names 和 question）

### 4.4 性能优化

#### 建议 1: MVG 构建优化
**问题**: MVG 构建可能较慢

**建议**:
- 优化 PathFinding 算法
- 考虑异步处理和进度反馈

#### 建议 2: 前端数据加载优化
**问题**: 大量数据可能导致前端卡顿

**建议**:
- 实现虚拟滚动
- 实现分页加载
- 优化 MVG 可视化渲染

### 4.5 架构改进

#### 建议 1: 对话状态管理
**问题**: 缺少对话状态持久化

**建议**:
- 后端实现对话状态存储
- 前端实现状态恢复逻辑
- 支持多对话管理

#### 建议 2: 错误处理增强
**问题**: 错误处理可能不够完善

**建议**:
- 统一错误处理机制
- 提供友好的错误提示
- 实现重试机制

## 5. 验收标准

### 5.1 数据管理功能验收
- [ ] Data 区域正常显示 Conversation List
- [ ] 支持批量选择和操作
- [ ] 同步功能正常工作
- [ ] 同步状态清晰显示

### 5.2 Chat 交互功能验收
- [ ] Chat 区域 UI 完整实现
- [ ] 4个 API 工作流正常调用
- [ ] 结构化结果正确展示
- [ ] 结果可点击，底部 Tag 展开

### 5.3 MVG 可视化功能验收
- [ ] MVG 图谱正常显示
- [ ] Entity List 正常显示
- [ ] Item 详情可查看
- [ ] 底部 MVG Tag 正常工作

### 5.4 Smart Context 功能验收
- [ ] Intent Analysis 正常展示
- [ ] Playbook 正常展示
- [ ] Smart Context Tag 正常工作

## 6. 相关文档

- [项目进度计划文档](./project-sprint-plan-v1.0.md)
- [用户故事文档](../2-user-stories/user-story-plugin-interaction-v1.0.md)
- [产品设计文档](../3-product-design/product-design-plugin-v1.0.md)
- [接口设计文档](../4-api-design/api-design-mvg-workflow-v1.0.md)
- [数据流转设计文档](../5-data-flow/data-flow-chat-interaction-v1.0.md)

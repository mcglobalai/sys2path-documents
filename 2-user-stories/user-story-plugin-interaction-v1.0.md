# Plugin 交互用户故事

**版本**: v1.0.0  
**创建日期**: 2025-12-12  
**更新日期**: 2025-12-12  
**优先级**: 高

## 用户故事列表

### US-001: 用户打开插件（Chatbox Page）

**作为** 用户  
**我想要** 打开插件时自动恢复上次的聊天状态  
**以便于** 继续之前的对话

**验收标准**:
- [ ] 插件打开时自动从后端获取上次 chat 的状态
- [ ] 显示上次的 conversation id
- [ ] 显示上次的聊天历史（如有）

**实现状态**: ❌ 未实现

**API 调用**:
- ❌ `GET /api/v1/users/{user_id}/conversations/latest` - 此 API 未实现

**问题和建议**:
- 需要实现对话状态管理 API
- 需要实现前端状态恢复逻辑

---

### US-002: 用户查看 Conversation List（Data 区域）

**作为** 用户  
**我想要** 查看从各个平台保存的源内容列表  
**以便于** 管理我的知识库数据

**验收标准**:
- [ ] Data 区域显示所有保存的 Conversation
- [ ] 每条记录显示：标题、链接、时间、状态（本地/已同步）
- [ ] 支持批量选择
- [ ] 支持删除操作

**实现状态**: ⚠️ 部分实现

**实现情况**:
- ✅ 后端：`GET /api/v1/sessions/users/{user_id}/sessions` 已实现
- ✅ 前端：`IndexedSessionList.vue` 已实现列表展示
- ❌ 前端：缺少 Data 区域（顶部 Chat/Data Tag 切换）

**问题和建议**:
- 需要实现顶部 Data Tag，整合 IndexedSessionList

**数据导入规则**:
- 自动导入：用户查看 ChatGPT、Claude、Grok、Gemini 的 Conversation 时，自动导入到插件本地存储
- 手动导入：用户点击 "Save Current Page"，保存当前页面内容
- 数据更新：相同 conversation id 的内容会追加更新（Gemini）或重置（其他平台）

---

### US-003: 用户同步 Conversation（Data 区域）

**作为** 用户  
**我想要** 将本地 Conversation 同步到服务器  
**以便于** 构建我的知识图谱并用于 Chat 交互

**验收标准**:
- [ ] 用户可以选择一个或多个 Conversation 进行同步
- [ ] 同步后服务器处理数据，更新用户 CKG
- [ ] Conversation List 显示同步状态（已同步/未同步）

**实现状态**: ✅ 已实现

**API 调用**:
- ✅ `POST /api/v1/sessions/users/{user_id}/sessions` - 创建会话并同步
- ✅ `POST /api/v1/users/{user_id}/ckg/add-text` - 处理文本，构建CKG
- ✅ `POST /api/v1/users/{user_id}/ckg/calculate-rankings` - 计算实体排名

**问题和建议**:
- 同步状态显示需要更清晰
- 建议添加同步进度提示

---

### US-004: 用户发起 Chat（Chat 区域）

**作为** 用户  
**我想要** 通过 Chat 与系统交互，获得结构化回答  
**以便于** 基于我的知识库获得个性化答案

**验收标准**:
- [ ] Chat 区域首次打开显示输入框和按钮（类似 ChatGPT）
- [ ] 用户输入问题后，系统返回结构化结果
- [ ] 返回结果包含：MVG 可视化、Item List、Chat List、Playbook
- [ ] 每条结果可点击，点击后底部 Tag 展开显示相关内容

**实现状态**: ❌ 未实现

**实现情况**:
- ✅ 后端：所有 4个 API 已实现
- ❌ 前端：Chat 区域 UI 完全缺失
- ❌ 前端：未实现 4个 API 的调用逻辑

**问题和建议**:
- 需要实现 Chat 区域 UI（顶部 Chat Tag）
- 需要实现 4个 API 的调用和结果整合
- 需要实现底部 Tag 结构

**API 工作流**:
1. API 0: `POST /api/v1/entities/users/{user_id}/select-relevant` - 选择相关实体
2. API 1: `POST /api/v1/users/{user_id}/ckg/get-mvg-data-from-sessions` - 获取 MVG 数据
3. API 2: `POST /api/v1/entities/users/{user_id}/generate-relationship-json` - 生成 Playbook
4. Session Relevance: 从 API 1 返回的 `session_relevance` 字段获取 Chat List

**详细流程**:
- 用户输入问题 → 系统选择相关实体 → 构建 MVG → 生成可视化 → 生成 Playbook → 计算 Session 相关性 → 返回结构化结果

---

### US-005: 用户查看 MVG（底部 MVG Tag）

**作为** 用户  
**我想要** 查看回答对应的知识图谱可视化  
**以便于** 理解概念之间的关系

**验收标准**:
- [ ] 点击 Chat 结果后，底部 MVG Tag 默认展开
- [ ] 显示知识图谱可视化（节点和边）
- [ ] 显示 Entity List（带 ranking）
- [ ] 点击边可查看关联的 chunk 文本（Item 详情）

**实现状态**: ⚠️ 部分实现

**实现情况**:
- ✅ 后端：API 1 返回 `nodes` 和 `edges` 字段
- ✅ 前端：`MVGVisualization.vue` 已实现图谱可视化
- ✅ 前端：`SimpleEntityTable.vue` 已实现 Entity List
- ❌ 前端：缺少底部 MVG Tag 结构

**问题和建议**:
- 需要实现底部 Tag 结构
- 需要优化 Item 详情展示方式

---

### US-006: 用户查看相关会话（底部 Chats Tag）

**作为** 用户  
**我想要** 查看与当前回答相关的历史会话  
**以便于** 追溯知识来源

**验收标准**:
- [ ] 切换到底部 Chats Tag 显示相关会话列表
- [ ] 会话按相关性排序
- [ ] 显示会话标题、相关性分数、chunk 数量
- [ ] 可点击查看会话详情

**实现状态**: ❌ 未实现

**实现情况**:
- ✅ 后端：API 1 返回 `session_relevance.ranked_sessions` 字段
- ❌ 前端：未展示相关会话列表
- ❌ 前端：缺少底部 Chats Tag

**问题和建议**:
- 需要实现底部 Chats Tag
- 需要实现相关会话列表展示组件

---

### US-007: 用户查看 Smart Context（底部 Smart Context Tag）

**作为** 用户  
**我想要** 查看服务器端总结的 Intent、Playbook、经验总结  
**以便于** 获得结构化的知识洞察

**验收标准**:
- [ ] 切换到底部 Smart Context Tag 显示结构化内容
- [ ] 显示 Intent Analysis（意图分析）
- [ ] 显示 Playbook（实体关系结构化输出）
- [ ] 显示经验总结

**实现状态**: ❌ 未实现

**实现情况**:
- ✅ 后端：API 2 返回 `relationship_json` 字段
- ✅ 后端：`POST /api/v1/entities/users/{user_id}/expand-query` 已实现 Intent Analysis
- ❌ 前端：未展示 Smart Context
- ❌ 前端：缺少底部 Smart Context Tag

**问题和建议**:
- 需要实现底部 Smart Context Tag
- 需要实现 Intent Analysis 展示组件
- 需要实现 Playbook 展示组件

---

### US-008: 用户查询历史 Chat

**作为** 用户  
**我想要** 查看历史 Chat 记录  
**以便于** 回顾之前的对话

**验收标准**:
- [ ] 从后端获取历史 Chat List
- [ ] 前端显示 Chat 列表
- [ ] 可查看某个历史 Chat 的详细信息

**实现状态**: ❌ 未实现

**API 调用**:
- ❌ `GET /api/v1/users/{user_id}/conversations` - 此 API 未实现
- ❌ `GET /api/v1/users/{user_id}/conversations/{conversation_id}` - 此 API 未实现

**问题和建议**:
- 需要实现对话历史管理 API
- 需要实现前端历史记录列表和详情查看

---

### US-009: 用户查看 Chat 关联数据

**作为** 用户  
**我想要** 查看某个 Chat 关联的所有数据与信息  
**以便于** 全面了解该 Chat 的知识来源

**验收标准**:
- [ ] 显示 Chat 关联的 Extracted Data
- [ ] 显示相关的 Entities
- [ ] 显示相关的 Sessions

**实现状态**: ❌ 未实现

**API 调用**:
- ❌ `GET /api/v1/users/{user_id}/conversations/{conversation_id}/related-data` - 此 API 未实现

**问题和建议**:
- 需要实现关联数据查询 API
- 需要实现前端关联数据展示组件

---

## 用户画像

**主要用户**: 知识工作者、研究人员、开发者

**特征**:
- 使用多个 AI 平台（ChatGPT、Claude、Gemini 等）进行学习和工作
- 需要管理大量对话记录和知识
- 希望基于个人知识库获得个性化、结构化的回答
- 需要理解概念之间的关系和知识来源

## 相关文档

- [需求文档](../1-requirements/requirement-v1-freeze-sprint-v1.0.md)
- [产品设计文档](../3-product-design/product-design-plugin-v1.0.md)
- [接口设计文档](../4-api-design/api-design-mvg-workflow-v1.0.md)


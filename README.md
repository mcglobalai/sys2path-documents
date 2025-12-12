# Sys2Path 文档索引

> 本文档目录用于管理 Sys2Path 项目的标准化文档，支持敏捷开发迭代。

## 📚 文档结构

```
docs-v2.0/
├── README.md              # 本文档索引
├── CHANGELOG.md           # 版本变更日志
├── 1-requirements/        # 需求文档
├── 2-user-stories/        # 用户故事
├── 3-product-design/      # 产品设计
├── 4-api-design/          # 接口设计
├── 5-data-flow/           # 数据流转设计
├── 6-uiux-design/         # UI/UX 设计
└── 7-testing/             # 测试文档
```

## 📖 文档分类

### 1. 需求文档 (`1-requirements/`)
- [x] [Sys2Path Plugin 产品功能需求文档](./1-requirements/requirement-v1-freeze-sprint-v1.0.md) - v1.0.0
- [x] [Sys2Path 7-Day Freeze Sprint 项目进度计划](./1-requirements/project-sprint-plan-v1.0.md) - v1.0.0

### 2. 用户故事 (`2-user-stories/`)
- [x] [Plugin 交互用户故事](./2-user-stories/user-story-plugin-interaction-v1.0.md) - v1.0.0

### 3. 产品设计 (`3-product-design/`)
- [x] [Sys2Path Plugin v1.0 产品设计文档](./3-product-design/product-design-plugin-v1.0.md) - v1.0.0

### 4. 接口设计 (`4-api-design/`)
- [x] [MVG 工作流 API 接口设计文档](./4-api-design/api-design-mvg-workflow-v1.0.md) - v1.0.0

### 5. 数据流转设计 (`5-data-flow/`)
- [x] [Chat 交互数据流转设计](./5-data-flow/data-flow-chat-interaction-v1.0.md) - v1.0.0

### 6. UI/UX 设计 (`6-uiux-design/`)
- [x] [Plugin 侧边栏 UI/UX 设计文档](./6-uiux-design/uiux-design-plugin-sidebar-v1.0.md) - v1.0.0

### 7. 测试文档 (`7-testing/`)
- [x] [CKG 评估框架测试计划](./7-testing/test-plan-evaluation-framework-v1.0.md) - v1.0.0

## 🔄 文档更新记录

| 日期 | 文档类型 | 文档名称 | 版本 | 说明 |
|------|---------|---------|------|------|
| 2025-01-27 | 需求文档 | requirement-v1-freeze-sprint-v1.0.md | v1.0.0 | 初始版本，整合7-Day Freeze Sprint需求 |
| 2025-01-27 | 用户故事 | user-story-plugin-interaction-v1.0.md | v1.0.0 | 初始版本，基于早期UserStory设计 |
| 2025-01-27 | 产品设计 | product-design-plugin-v1.0.md | v1.0.0 | 初始版本，整合UI设计和功能需求 |
| 2025-01-27 | 接口设计 | api-design-mvg-workflow-v1.0.md | v1.0.0 | 初始版本，整合MVG APIs文档 |
| 2025-01-27 | 数据流转设计 | data-flow-chat-interaction-v1.0.md | v1.0.0 | 初始版本，Chat交互完整数据流 |
| 2025-01-27 | UI/UX设计 | uiux-design-plugin-sidebar-v1.0.md | v1.0.0 | 初始版本，VSCode风格Tag结构 |
| 2025-01-27 | 测试文档 | test-plan-evaluation-framework-v1.0.md | v1.0.0 | 初始版本，基于CKG评估框架 |
| 2025-12-12 | 需求文档 | requirement-v1-freeze-sprint-v1.0.md | v1.0.0 | 重构为产品功能需求，补充实现状态和问题建议 |
| 2025-12-12 | 需求文档 | project-sprint-plan-v1.0.md | v1.0.0 | 新增项目进度计划文档 |
| 2025-12-12 | 用户故事 | user-story-plugin-interaction-v1.0.md | v1.0.0 | 补充实现状态标注 |
| 2025-12-12 | 产品设计 | product-design-plugin-v1.0.md | v1.0.0 | 更新功能清单和实现状态 |
| 2025-12-12 | 接口设计 | api-design-mvg-workflow-v1.0.md | v1.0.0 | 补充问题和改进建议 |
| 2025-12-12 | 数据流转设计 | data-flow-chat-interaction-v1.0.md | v1.0.0 | 补充数据流转优化建议 |
| 2025-12-12 | UI/UX设计 | uiux-design-plugin-sidebar-v1.0.md | v1.0.0 | 补充实现状态和组件清单 |
| 2025-12-12 | 测试文档 | test-plan-evaluation-framework-v1.0.md | v1.0.0 | 更新测试用例状态 |

## 📝 文档模板

### 需求文档模板
- 文档标题和版本号
- 创建/更新日期
- 需求背景
- 功能需求
- 非功能需求
- 验收标准

### 用户故事模板
- 作为 [角色]
- 我想要 [功能]
- 以便于 [价值]
- 验收标准：
  - [ ] 标准1
  - [ ] 标准2

### 接口设计模板
- 接口概述
- 请求参数
- 响应格式
- 错误码
- 示例

## 🔗 相关链接

- [项目主 README](../README.md)
- [后端文档](../sys2path-dev/README.md)
- [前端文档](../sys2path-plugin/README.md)

---

**最后更新**: 2025-12-12


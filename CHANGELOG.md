# 变更日志

本文档记录 Sys2Path 项目的重要变更和版本更新。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [未发布]

### 新增
- 创建文档管理体系，建立 `docs-v2.0/` 目录结构
- 建立 `.cursorrules` 项目规范文件
- 初始化文档索引和变更日志

### 变更
- 为文档文件夹添加编号前缀，按项目管理顺序组织：
  - `1-requirements/` - 需求文档
  - `2-user-stories/` - 用户故事
  - `3-product-design/` - 产品设计
  - `4-api-design/` - 接口设计
  - `5-data-flow/` - 数据流转设计
  - `6-uiux-design/` - UI/UX 设计
  - `7-testing/` - 测试文档
- 同步更新 `.cursorrules` 和 `docs-v2.0/README.md` 中的文件夹引用

### 2025-01-27 文档生成

**新增文档**:
- `1-requirements/requirement-v1-freeze-sprint-v1.0.md` - Sys2Path v1.0 Freeze Sprint 需求文档
- `2-user-stories/user-story-plugin-interaction-v1.0.md` - Plugin 交互用户故事
- `3-product-design/product-design-plugin-v1.0.md` - Sys2Path Plugin v1.0 产品设计文档
- `4-api-design/api-design-mvg-workflow-v1.0.md` - MVG 工作流 API 接口设计文档
- `5-data-flow/data-flow-chat-interaction-v1.0.md` - Chat 交互数据流转设计
- `6-uiux-design/uiux-design-plugin-sidebar-v1.0.md` - Plugin 侧边栏 UI/UX 设计文档
- `7-testing/test-plan-evaluation-framework-v1.0.md` - CKG 评估框架测试计划

**文档特点**:
- 基于最新需求和现有实现
- 整合 temp_input 中的设计文档
- 准确、简洁，避免冗长内容
- 包含完整的API工作流和数据流转设计

### 2025-12-12 文档重构

**新增文档**:
- `1-requirements/project-sprint-plan-v1.0.md` - 项目进度计划文档（7-Day Freeze Sprint）

**重构文档**:
- `1-requirements/requirement-v1-freeze-sprint-v1.0.md` - 重构为产品功能需求文档
  - 提取项目进度要求到独立文档
  - 基于 API、数据流转、已有实现反向总结功能需求
  - 区分已实现、部分实现、未实现功能
  - 列出问题和工程建议

**更新文档**:
- 所有文档日期修正为 2025-12-12
- `2-user-stories/user-story-plugin-interaction-v1.0.md` - 补充实现状态
- `3-product-design/product-design-plugin-v1.0.md` - 更新功能清单和实现状态
- `4-api-design/api-design-mvg-workflow-v1.0.md` - 补充问题和建议
- `5-data-flow/data-flow-chat-interaction-v1.0.md` - 补充优化建议
- `6-uiux-design/uiux-design-plugin-sidebar-v1.0.md` - 标注实现状态
- `7-testing/test-plan-evaluation-framework-v1.0.md` - 更新测试用例状态

**关键发现**:
- 后端 API 基本完整（4个核心 API 已实现）
- 前端 UI 缺失关键功能（Chat 区域、底部 Tag）
- 需要实现对话历史管理 API
- 需要优化 API 设计（session_ids 应可选）

---

## 文档版本说明

- **v1.0.0**: 初始版本
- 后续版本将根据功能迭代进行更新

## 版本命名规则

- **主版本号**：重大架构变更或功能重构
- **次版本号**：新增功能或模块
- **修订号**：bug 修复或文档更新

---

**维护者**: Sys2Path Team  
**最后更新**: 2025-12-12


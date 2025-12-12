# Sys2Path 7-Day Freeze Sprint 项目进度计划

**版本**: v1.0.0  
**创建日期**: 2025-12-12  
**更新日期**: 2025-12-12  
**作者**: Sys2Path Team

## 1. 核心目标

冻结 Sys2Path v1.0 架构 + 最小可运行算法 + Plugin 端到端骨架，并建立 Narrative（发布前的叙事基础）。

**三条线必须同时完成**：
- 算法基础（CKG / Sys2Path Infra）
- 产品基础（Plugin Retrieval Pipeline）
- 叙事基础（System-2 Narrative）

## 2. 任务结构（4层）

```
Sys2Path 7-Day Freeze Sprint
│
├── 0. Foundation Layer（概念 + 架构）
├── 1. Algorithm Line（CKG/Sys2Path Infra）
├── 2. Product Line（Plugin/Reading/Memory）
└── 3. Narrative Line（启动前叙事）
```

## 3. Foundation Layer（架构基础）

**Owner**: S（主导）

**产出要求**：
- Sys2Path Architecture v1.0（冻结版）
- Entity v1（A/B 类型 + 明确定义）
- Relation Indexing v1（算法结构）
- Minimal Path Integral v1（可计算弱版本）
- 数据结构（entities / relations / weights / graph schema）

**时间要求**: Day 1 必须完成

## 4. Algorithm Line（算法基础）

**Owner**: 算法工程师 + Intern + S（关键逻辑）

**产出要求**：
- Entity Extraction Pipeline
- Relation Indexing（contextual & relative ranking）
- Minimal Path Integral（graph prune + weighted BFS）
- MVG 构建
- Baseline Evaluation（GraphRAG vs CKG）

**目标**: 跑通"输入 query → CKG Graph → MVG → 输出 structured prompt"

**时间要求**: Day 2-5

## 5. Product Line（产品基础）

**Owner**: 后端工程师 + S（PRD/UX） + Intern（辅助）

**产出要求**：
- Retrieval → Sys2Path → LLM 的完整端到端
- Plugin backend（API: extract, relations, MVG, output）
- Structural Reading（将长文档结构化）
- Memory Write/Read Pipeline（短、中、长期层）
- UI/UX 初稿（如何展示结构化推理输出）

**目标**: Plugin MVP 能够调用 Sys2Path 并给出差异化结构化输出

**时间要求**: Day 4-5

## 6. Narrative Line（叙事基础）

**Owner**: S（全部）

**产出要求**：
- 2025 大复盘：AI 进入 System-2
- 2026 大预测：Memory/Reasoning 爆发
- Sys2Path 技术叙事（system-2 memory layer）
- GitBook Skeleton（初版）
- VC Deck v0.5（架构+愿景+差异化）
- Pre-launch Twitter 线程（不提产品，只造势）

**目标**: 为 1 月 Soft Launch 做认知预热 + 建立 System-2 话语权

**时间要求**: Day 6

## 7. 7-Day Timeline

| 日期 | 任务 | 产出 |
|------|------|------|
| Day 1 | Freeze 架构 | Architecture v1.0, Entity v1, Relation Indexing v1, Path Integral v1, DB Schema |
| Day 2 | Entity + Relation Pipeline | Entity extraction, A/B 分类, Relation indexing API spec |
| Day 3 | Path Integral 初版 | Minimal path integral, Graph prune, MVG 构建, Structural Reading v1 |
| Day 4 | Product Integration | Retrieval → Sys2Path → LLM, Plugin backend endpoint, Memory I/O spec |
| Day 5 | Evaluation | GraphRAG baseline, CKG baseline, Case study (3-5个任务), 成本/速度分析 |
| Day 6 | Narrative | 2025 Summary, 2026 Prediction, System-2 Narrative, VC deck v0.5, GitBook skeleton |
| Day 7 | Freeze Review | Algorithm 验收, Product 验收, Narrative 验收, Sys2Path v1.0 冻结 |

## 8. 团队分工

### S（主导）
- Sys2Path Architecture
- Path integral 核心逻辑
- 产品方向 + PRD
- Narrative
- UI/UX 方向判断

### 算法工程师
- Relation Indexing
- Path Integral
- MVG
- Evaluation
- 关键 API

### 后端工程师
- Graph/Vector DB
- Plugin API backend
- Retrieval + Sys2Path glue

### Intern
- Entity extraction
- Structural reading
- Evaluation dataset
- 辅助构建 MVG pipeline

## 9. 核心原则

- 先冻结架构，再写代码
- 先结构化，再优化
- 先跑通路径，再追求效果
- 差异化必须可"看到" → 结构化输出
- 所有人同步三条线的进度
- 目标不是完美，而是"冻结 V1.0"

## 10. 验收标准

### 10.1 Algorithm Line 验收
- [ ] Entity Extraction Pipeline 可运行
- [ ] Relation Indexing 算法实现
- [ ] Path Integral 可计算
- [ ] MVG 构建成功
- [ ] 评估框架运行，有初步结果（GraphRAG vs CKG）

### 10.2 Product Line 验收
- [ ] Plugin backend API 可调用
- [ ] 端到端流程跑通（Retrieval → Sys2Path → LLM）
- [ ] UI/UX 初稿完成（Chat/Data 区域，底部 Tag）
- [ ] 结构化输出可展示（MVG 可视化、Playbook、Chat List）

### 10.3 Narrative Line 验收
- [ ] 2025 复盘文稿完成
- [ ] 2026 预测文稿完成
- [ ] System-2 技术叙事完成
- [ ] GitBook Skeleton 完成
- [ ] VC Deck v0.5 完成

### 10.4 整体验收
- [ ] 三条线（算法、产品、叙事）全部冻结
- [ ] Sys2Path v1.0 架构文档完成
- [ ] Holiday Build 工单生成（下一阶段）

## 11. 相关文档

- [产品功能需求文档](./requirement-v1-freeze-sprint-v1.0.md)
- [用户故事文档](../2-user-stories/user-story-plugin-interaction-v1.0.md)
- [产品设计文档](../3-product-design/product-design-plugin-v1.0.md)


# Changelog

所有 notable changes 都会记录在这个文件。

格式基于 [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)，
版本号遵循 [Semantic Versioning](https://semver.org/spec/v2.0.0.html)。

## [Unreleased]

### Planned
- [ ] Web UI 界面
- [ ] API 服务模式
- [ ] 自动化测试套件
- [ ] 评估知识库

---

## [1.1.0] - 2025-03-23

### Added
- ✅ 自评估能力：能够评估自身质量
- ✅ 结构化输出：JSON 格式评估报告
- ✅ 权重配置：支持不同场景的权重调整
- ✅ 基准数据：行业平均分数分布
- ✅ 完整示例：高分示例和改进案例

### Improved
- 所有 Skill 添加 input/output schema
- 所有 Skill 添加 verification 验证规则
- Verifiability 平均分数从 82.5 提升到 94.1 (+11.6)
- 整体平均分从 87.6 提升到 92.0 (+4.4)

---

## [1.0.0] - 2025-03-23

### Added
- 三层评估模型：输出质量 / 能力质量 / 验证能力
- 10 维度评分系统：Correctness, Robustness, Generalization, Efficiency, Composability, Verifiability, Observability, Reality Alignment
- 评分权重公式：可调整权重
- 评级标准：S/A/B/C/D 五级
- 五种评估方法：Golden Dataset, LLM-as-a-Judge, 断言验证, E2E 测试, 线上反馈
- 分类型评估策略：Extraction / Decision / Verification / Tool
- SkillOps 闭环：评估 → 分析 → 优化 → 重新评估
- 评估工作流：开发阶段 / CI/CD / 生产监控
- 10 个 Skill 评估实践

### Key Insights
- **核心金句**："没有评估体系的 Skill，是 Prompt；有评估体系的 Skill，才是软件资产。"

---

## [0.9.0] - 2025-03-22

### Added
- 项目初始化
- 基础 SKILL.md 定义
- 三层评估模型概念

---

## 版本说明

### 版本号规则

- **MAJOR**：不兼容的 API 修改
- **MINOR**：向下兼容的功能新增
- **PATCH**：向下兼容的问题修复

### 标签说明

- `Added`：新功能
- `Changed`：现有功能的变更
- `Deprecated`：即将移除的功能
- `Removed`：已移除的功能
- `Fixed`：问题修复
- `Security`：安全相关的修复

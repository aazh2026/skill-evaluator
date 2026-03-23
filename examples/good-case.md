# 高分 Skill 示例 (92/100)

## SKILL.md 内容

```yaml
---
name: code_analyzer
description: 分析代码复杂度、识别潜在问题、提供优化建议。适用于代码审查、重构前的分析、代码质量监控。

input_schema:
  code:
    type: string
    required: true
    description: 要分析的代码
  language:
    type: string
    required: true
    enum: ["javascript", "typescript", "python", "go", "rust"]
    description: 编程语言
  analysis_depth:
    type: string
    required: false
    default: "standard"
    enum: ["quick", "standard", "deep"]
    description: 分析深度

output_schema:
  summary:
    type: string
    description: 代码功能摘要
  complexity:
    type: object
    properties:
      time: { type: string, enum: ["O(1)", "O(n)", "O(n²)", "O(log n)", "O(n log n)"] }
      space: { type: string, enum: ["O(1)", "O(n)", "O(n²)"] }
      score: { type: integer, minimum: 1, maximum: 10 }
  issues:
    type: array
    items:
      type: object
      properties:
        line: { type: integer }
        severity: { type: string, enum: ["error", "warning", "info"] }
        message: { type: string }
        suggestion: { type: string }
  recommendations:
    type: array
    items: { type: string }

verification:
  - check: "output.complexity.score >= 1 and output.complexity.score <= 10"
    severity: error
  - check: "len(output.summary) > 0"
    severity: error
  - check: "all issue in output.issues has issue.line and issue.message"
    severity: error
  - check: "output.complexity.time in ['O(1)', 'O(n)', 'O(n²)', 'O(log n)', 'O(n log n)']"
    severity: error
  - check: "len(output.recommendations) <= 5"
    severity: warning

---

# 代码分析器

分析代码复杂度，识别潜在问题，提供优化建议。

## 执行步骤

1. **解析代码结构**
   - 识别函数、类、循环
   - 分析控制流
   - 统计代码行数

2. **计算复杂度**
   - 时间复杂度：基于循环嵌套和递归
   - 空间复杂度：基于数据结构和变量
   - 给出可读性评分 (1-10)

3. **检测问题**
   - 潜在 Bug
   - 性能瓶颈
   - 代码异味
   - 安全漏洞

4. **生成建议**
   - 按优先级排序
   - 提供具体改进代码
   - 解释为什么改进

## 输出示例

```json
{
  "summary": "实现了一个快速排序算法",
  "complexity": {
    "time": "O(n log n)",
    "space": "O(log n)",
    "score": 8
  },
  "issues": [
    {
      "line": 15,
      "severity": "warning",
      "message": "递归深度可能过大",
      "suggestion": "考虑使用尾递归优化"
    }
  ],
  "recommendations": [
    "添加输入验证",
    "考虑使用迭代实现避免栈溢出"
  ]
}
```

## 使用场景

- 代码审查前自动分析
- 重构决策支持
- 代码质量监控
- 学习复杂代码
```

## 评估亮点

### 1. 完整的 Schema 定义 (25分)

- ✅ input_schema: 3 个参数，类型完整
- ✅ output_schema: 4 个字段，嵌套结构清晰
- ✅ 枚举值限定，防止无效输入

### 2. 严格的验证规则 (25分)

- ✅ 5 条 verification 规则
- ✅ 包含 error 和 warning 级别
- ✅ 覆盖输出完整性和有效性

### 3. 清晰的执行逻辑 (20分)

- ✅ 4 个步骤，每个有明确产出
- ✅ 输入 → 处理 → 输出的完整链路
- ✅ 异常处理隐含在步骤中

### 4. 实用的输出示例 (15分)

- ✅ JSON 格式示例
- ✅ 展示所有输出字段
- ✅ 便于理解和验证

### 5. 明确的使用场景 (7分)

- ✅ 列出 4 个具体场景
- ✅ 帮助用户判断何时使用

## 可改进点

- 可添加 triggers 定义自动触发条件
- 可补充执行时间预估

## 总分：92/100 (S级)

| 维度 | 得分 | 说明 |
|------|------|------|
| Correctness | 95 | 逻辑清晰，可正确执行 |
| Completeness | 95 | schema 和验证完整 |
| Consistency | 90 | 输出格式稳定 |
| Robustness | 88 | 枚举限定输入范围 |
| Generalization | 90 | 支持多种语言 |
| Efficiency | 92 | 深度可选，灵活 |
| Composability | 95 | 输出标准化 JSON |
| **Verifiability** | **98** | **5条验证规则** |
| Observability | 90 | 步骤清晰 |
| Reality Alignment | 92 | 实际可用 |

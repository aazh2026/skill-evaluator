# 低分 Skill 示例 (58→82)

## 原始版本 (58/100)

```markdown
---
name: text_summarizer
description: 总结文本内容
---

# 文本总结器

把长文本变成短文本。

## 怎么用

给我一段文字，我给你总结。

## 例子

输入：很长的文章
输出：短摘要
```

### 问题分析

| 问题 | 严重程度 | 影响 |
|------|----------|------|
| 没有 input_schema | 🔴 严重 | 无法验证输入 |
| 没有 output_schema | 🔴 严重 | 无法验证输出 |
| 没有 verification | 🔴 严重 | 无法自动验证 |
| 描述太模糊 | 🟡 中等 | 不知道具体做什么 |
| 没有执行步骤 | 🟡 中等 | 逻辑不清晰 |
| 示例不具体 | 🟡 中等 | 无法参考 |

### 原始评分

```json
{
  "overall_score": 58,
  "grade": "C",
  "scores": {
    "correctness": 60,
    "completeness": 40,
    "consistency": 65,
    "robustness": 50,
    "generalization": 60,
    "efficiency": 70,
    "composability": 55,
    "verifiability": 30,
    "observability": 60,
    "reality_alignment": 65
  },
  "critical_issues": [
    "缺少 input_schema 定义",
    "缺少 output_schema 定义",
    "缺少 verification 验证规则",
    "执行步骤不明确"
  ]
}
```

---

## 改进后版本 (82/100)

```markdown
---
name: text_summarizer
description: 将长文本压缩为指定长度的摘要，保留核心信息。支持多种摘要风格（简洁/详细/要点）。适用于新闻摘要、文档概览、快速阅读。

input_schema:
  text:
    type: string
    required: true
    max_length: 10000
    description: 原始长文本
  max_length:
    type: integer
    required: false
    default: 200
    minimum: 50
    maximum: 1000
    description: 摘要最大字数
  style:
    type: string
    required: false
    default: "concise"
    enum: ["concise", "detailed", "bullet_points"]
    description: 摘要风格

output_schema:
  summary:
    type: string
    description: 生成的摘要
  original_length:
    type: integer
    description: 原文长度
  summary_length:
    type: integer
    description: 摘要长度
  compression_ratio:
    type: number
    description: 压缩比例
  key_points:
    type: array
    items: { type: string }
    description: 关键要点（bullet_points 风格时必填）

verification:
  - check: "len(output.summary) <= input.max_length"
    severity: error
  - check: "len(output.summary) > 0"
    severity: error
  - check: "output.compression_ratio > 0 and output.compression_ratio <= 1"
    severity: error
  - check: "if input.style == 'bullet_points' then len(output.key_points) > 0"
    severity: error

---

# 文本总结器

将长文本压缩为指定长度的摘要，保留核心信息。

## 执行步骤

1. **分析文本结构**
   - 识别主题句和关键段落
   - 提取实体和重要信息
   - 标记可省略的冗余内容

2. **生成摘要**
   - 根据 style 选择生成策略：
     - `concise`: 提取核心句子，连贯组织
     - `detailed`: 保留更多细节，段落式输出
     - `bullet_points`: 提取关键要点，列表输出
   - 确保长度不超过 max_length
   - 保持原文核心信息完整

3. **计算指标**
   - 原文长度
   - 摘要长度
   - 压缩比例
   - 关键要点列表（如适用）

4. **输出结果**
   - 按 output_schema 格式返回
   - 包含所有必填字段

## 输出示例

### concise 风格

输入：
```
text: "人工智能（AI）是计算机科学的一个分支，致力于创造能够执行通常需要人类智能的任务的机器。这些任务包括视觉识别、语言理解、决策制定等。AI 技术包括机器学习、深度学习、自然语言处理等。近年来，AI 在图像识别、语音识别、自动驾驶等领域取得了显著进展。"
max_length: 100
style: "concise"
```

输出：
```json
{
  "summary": "AI 是计算机科学分支，致力于创造能执行人类智能任务的机器，包括视觉识别、语言理解等，近年取得显著进展。",
  "original_length": 138,
  "summary_length": 58,
  "compression_ratio": 0.42,
  "key_points": []
}
```

### bullet_points 风格

输入：
```
text: "同上..."
max_length: 200
style: "bullet_points"
```

输出：
```json
{
  "summary": "• AI 是计算机科学分支\n• 执行人类智能任务\n• 包括机器学习、深度学习\n• 应用于图像/语音识别\n• 近年进展显著",
  "original_length": 138,
  "summary_length": 85,
  "compression_ratio": 0.62,
  "key_points": [
    "AI 是计算机科学分支",
    "执行人类智能任务",
    "包括机器学习、深度学习",
    "应用于图像/语音识别",
    "近年进展显著"
  ]
}
```

## 使用场景

- **新闻摘要**：快速浏览大量新闻
- **文档概览**：长文档快速了解核心内容
- **会议记录**：提取关键决策和 Action Items
- **论文阅读**：快速把握研究要点
```

### 改进点评分

```json
{
  "overall_score": 82,
  "grade": "A",
  "improvement": "+24 points",
  "scores": {
    "correctness": 85,
    "completeness": 88,
    "consistency": 85,
    "robustness": 80,
    "generalization": 82,
    "efficiency": 85,
    "composability": 80,
    "verifiability": 75,
    "observability": 85,
    "reality_alignment": 82
  }
}
```

---

## 改进对比

| 维度 | 原始 | 改进后 | 提升 |
|------|------|--------|------|
| Completeness | 40 | 88 | **+48** |
| Verifiability | 30 | 75 | **+45** |
| Correctness | 60 | 85 | +25 |
| Observability | 60 | 85 | +25 |
| Composability | 55 | 80 | +25 |

## 关键改进点

1. **添加完整 Schema** (+20分)
   - input_schema: 3 个参数，有限定条件
   - output_schema: 5 个字段，结构化输出

2. **添加验证规则** (+20分)
   - 4 条 verification 规则
   - 自动检查长度、比例等

3. **明确执行步骤** (+10分)
   - 4 个清晰的步骤
   - 分支逻辑明确

4. **补充具体示例** (+10分)
   - 两种风格的完整示例
   - 输入输出对照

5. **扩展使用场景** (+5分)
   - 4 个具体场景
   - 帮助用户判断

## 经验总结

> **低分 Skill 的共同特征：**
> - 描述模糊
> - 缺少 schema
> - 没有验证
> - 示例不具体

> **改进公式：**
> **清晰描述 + 完整 schema + 验证规则 + 具体示例 = 可用 Skill**

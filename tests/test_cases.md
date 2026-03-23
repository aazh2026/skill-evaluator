# 测试用例

## 结构验证测试

### Test 1: Schema 完整性检查

输入：
```yaml
---
name: test_skill
description: 测试技能
---
```

预期结果：
```json
{
  "pass": false,
  "issues": [
    "缺少 input_schema",
    "缺少 output_schema",
    "缺少 verification"
  ],
  "score": 40
}
```

---

### Test 2: 验证规则有效性

输入：
```yaml
verification:
  - check: "output.score > 0"
    severity: error
  - check: "invalid syntax {{"
    severity: error
```

预期结果：
```json
{
  "pass": false,
  "issues": [
    "验证规则语法错误: line 2"
  ]
}
```

---

### Test 3: 完整 Skill 验证

输入：
```yaml
---
name: calculator
description: 简单计算器

input_schema:
  a: { type: number, required: true }
  b: { type: number, required: true }
  op: { type: string, enum: ["+", "-", "*", "/"], required: true }

output_schema:
  result: { type: number }
  error: { type: string }

verification:
  - check: "if input.op == '/' then input.b != 0"
    severity: error
---
```

预期结果：
```json
{
  "pass": true,
  "score": 90,
  "checks": {
    "has_input_schema": true,
    "has_output_schema": true,
    "has_verification": true,
    "schema_valid": true,
    "verification_valid": true
  }
}
```

---

## 评分算法测试

### Test 4: 权重计算

输入：
```json
{
  "scores": {
    "correctness": 90,
    "robustness": 85,
    "generalization": 80,
    "efficiency": 75,
    "composability": 70,
    "verifiability": 95,
    "observability": 85,
    "reality_alignment": 80
  }
}
```

预期计算：
```
90*0.25 + 85*0.15 + 80*0.15 + 75*0.10 + 70*0.10 + 95*0.15 + 85*0.05 + 80*0.05
= 22.5 + 12.75 + 12 + 7.5 + 7 + 14.25 + 4.25 + 4
= 84.25 ≈ 84
```

预期等级：A

---

### Test 5: 边界情况

输入：
```json
{
  "scores": {
    "correctness": 59,  // 低于60
    "others": 90
  }
}
```

预期结果：
```json
{
  "overall_score": 78,
  "grade": "B",
  "warning": "correctness 低于60，不建议使用"
}
```

---

## 自评估测试

### Test 6: skill-evaluator 自评

运行 skill-evaluator 评估自身的 SKILL.md

预期结果：
```json
{
  "overall_score": >= 90,
  "self_consistent": true,
  "can_evaluate_itself": true
}
```

---

## 性能测试

### Test 7: 大文件处理

输入：5000 行的 SKILL.md

预期：
- 处理时间 < 5 秒
- 内存使用 < 100MB
- 不丢失关键信息

---

## 集成测试

### Test 8: 批量评估

输入：10 个不同 Skill

预期：
- 全部成功评估
- 输出有效 JSON
- 评分分布合理

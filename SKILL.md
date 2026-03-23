---
name: skill-evaluator
description: 系统性评估 Agent Skill 的质量、可靠性和可验证性。提供三层评估模型、评分算法和工程化评估流程，适用于 Skill 开发、选型和生产监控。
---

# Skill 评估器

工程化评估 Agent Skill，从"Prompt 好不好"到"可验证的软件能力"。

## 核心原则

> Skill ≠ Prompt，而是一个"可执行、可评估的能力单元"

标准 Skill 必须包含：
- `name`: 唯一标识
- `input_schema`: 输入规范
- `output_schema`: 输出规范
- `execution`: 执行逻辑
- `evaluation`: 评估配置

---

## 三层评估模型

### 第一层：输出质量 (Output Quality)

| 指标 | 说明 | 检查方法 |
|------|------|----------|
| **Correctness** | 结果是否正确 | Golden Dataset 对比 |
| **Completeness** | 是否缺字段/遗漏信息 | Schema 完整性检查 |
| **Consistency** | 多次运行是否一致 | 多次执行方差分析 |

### 第二层：能力质量 (Capability Quality)

| 指标 | 说明 | 检查方法 |
|------|------|----------|
| **Robustness** | 输入变化是否崩溃 | 边界测试、异常输入 |
| **Generalization** | 新数据是否有效 | 跨数据集验证 |
| **Efficiency** | Token/延迟/工具调用 | 性能基准测试 |
| **Composability** | 是否可被其他 Skill 使用 | 接口标准化检查 |

### 第三层：执行与验证能力 (Execution & Verification) 🔥

| 指标 | 说明 | 检查方法 |
|------|------|----------|
| **Verifiability** | 是否能自检/外部验证 | 断言执行 |
| **Reality Alignment** | 真实世界是否成立 | E2E 环境测试 |
| **Observability** | 过程是否可观测 | 步骤追踪 |
| **Runtime Performance** | 线上真实指标 | 生产监控 |

---

## 评分模型

### 标准权重公式

```
Skill Score = 
  0.25 × Correctness
+ 0.15 × Robustness
+ 0.15 × Generalization
+ 0.10 × Efficiency
+ 0.10 × Composability
+ 0.15 × Verifiability
+ 0.05 × Observability
+ 0.05 × Reality Alignment
```

**权重调整建议：**
- 关键业务 Skill：提高 Correctness 到 0.35
- 高频调用 Skill：提高 Efficiency 权重
- 复杂推理 Skill：提高 Verifiability 权重

### 评级标准

| 分数 | 评级 | 建议 |
|------|------|------|
| 90-100 | S | 生产就绪，可推广 |
| 80-89 | A | 小优化后可上线 |
| 70-79 | B | 需针对性改进 |
| 60-69 | C | 重大缺陷，不建议使用 |
| <60 | D | 需要重构 |

---

## 评估方法

### 方法1: Golden Dataset（基础能力）

```yaml
# test_cases.yaml
test_cases:
  - id: TC001
    input:
      code: "function add(a, b) { return a + b; }"
      language: "javascript"
    expected:
      summary: "Adds two numbers"
      complexity: "O(1)"
      issues: []
    
  - id: TC002
    input:
      code: "function sum(arr) { let total = 0; for(let i=0; i<arr.length; i++) { total += arr[i]; } return total; }"
      language: "javascript"
    expected:
      summary: "Sums array elements using loop"
      complexity: "O(n)"
      issues: ["can_use_reduce_instead"]
```

**执行：**
```bash
skill-eval run --skill=code_reviewer --dataset=test_cases.yaml
```

### 方法2: LLM-as-a-Judge（语义质量）

```yaml
# judge_config.yaml
criteria:
  - name: correctness
    weight: 0.4
    prompt: "评估输出是否正确完成用户请求 (0-5分)"
    
  - name: completeness
    weight: 0.3
    prompt: "检查是否遗漏必要信息 (0-5分)"
    
  - name: readability
    weight: 0.3
    prompt: "评估输出是否易读、结构清晰 (0-5分)"
```

**执行：**
```bash
skill-eval judge --skill=content_writer --config=judge_config.yaml
```

### 方法3: 断言验证 (Verification) 🔥

```yaml
# assertions.yaml
assertions:
  - name: has_required_fields
    check: "output.summary != null AND output.language != null"
    severity: error
    
  - name: complexity_valid
    check: "output.complexity in ['O(1)', 'O(n)', 'O(n²)', 'O(log n)']"
    severity: error
    
  - name: has_tests_if_complex
    check: "output.complexity == 'O(1)' OR len(output.test_cases) > 0"
    severity: warning
```

**执行：**
```bash
skill-eval verify --skill=code_analyzer --assertions=assertions.yaml
```

### 方法4: 环境执行测试 (E2E)

```yaml
# e2e_test.yaml
environment:
  type: playwright
  url: http://localhost:3000
  
steps:
  - action: skill_call
    skill: form_filler
    input: {...}
    
  - action: assert
    selector: "[data-testid='success-message']"
    exists: true
    
  - action: db_check
    query: "SELECT * FROM submissions WHERE id = {{output.submission_id}}"
    expect: count > 0
```

### 方法5: 线上反馈 (闭环)

```yaml
# production_metrics.yaml
metrics:
  - name: success_rate
    query: |
      SELECT 
        COUNT(*) FILTER (WHERE status = 'success') * 1.0 / COUNT(*)
      FROM skill_executions
      WHERE skill_name = '{{skill_name}}'
      AND timestamp > NOW() - INTERVAL '7 days'
      
  - name: human_override_rate
    query: |
      SELECT 
        COUNT(*) FILTER (WHERE human_edited = true) * 1.0 / COUNT(*)
      FROM skill_outputs
      WHERE skill_name = '{{skill_name}}'
```

---

## 分类型评估策略

### 提取类 Skill (Extraction)

```yaml
skill_type: extraction
evaluation:
  primary_metrics: [accuracy, completeness, f1_score]
  golden_dataset_required: true
  assertions: [schema_validation, required_fields]
```

### 决策类 Skill (Decision)

```yaml
skill_type: decision
evaluation:
  primary_metrics: [correctness, consistency, reasoning_quality]
  llm_judge: true
  cross_validation: true
```

### 验证类 Skill (Verification)

```yaml
skill_type: verification
evaluation:
  primary_metrics: [assertion_coverage, false_negative_rate]
  assertions: mandatory
  ground_truth_comparison: true
```

### 工具类 Skill (Tool)

```yaml
skill_type: tool
evaluation:
  primary_metrics: [success_rate, latency, error_handling]
  e2e_tests: true
  integration_tests: true
```

---

## 评估系统架构

```
┌─────────────────┐
│  Skill Registry │
│  (技能注册中心)  │
└────────┬────────┘
         │
┌────────▼──────────────────────────┐
│      Evaluation Engine            │
│  ┌──────────────┐ ┌─────────────┐ │
│  │ Dataset Test │ │ LLM Judge   │ │
│  └──────────────┘ └─────────────┘ │
│  ┌──────────────┐ ┌─────────────┐ │
│  │ Assertion    │ │ E2E Test    │ │
│  │ Check        │ │             │ │
│  └──────────────┘ └─────────────┘ │
└────────┬──────────────────────────┘
         │
┌────────▼──────────────────────────┐
│     Score DB / Leaderboard        │
│     (评分数据库/排行榜)            │
└────────┬──────────────────────────┘
         │
┌────────▼──────────────────────────┐
│      Agent Routing                │
│     (智能体路由决策)              │
└───────────────────────────────────┘
```

---

## SkillOps 闭环：评估 → 进化

```
┌─────────────┐
│  失败 Case   │
└──────┬──────┘
       │
┌──────▼──────┐
│  分析原因    │
│ (自动/人工)  │
└──────┬──────┘
       │
┌──────▼──────────┐
│ 补充数据/优化    │
│ Prompt/调整逻辑  │
└──────┬──────────┘
       │
┌──────▼──────────┐
│  重新评估        │
└──────┬──────────┘
       │
┌──────▼──────────┐
│ 分数提升 →       │
│ 替换版本/灰度    │
└─────────────────┘
```

### 自动优化触发条件

```yaml
auto_optimization:
  triggers:
    - metric: success_rate
      threshold: < 0.95
      action: alert_and_review
      
    - metric: assertion_failure_rate
      threshold: > 0.05
      action: auto_retry_with_logging
      
    - metric: human_override_rate
      threshold: > 0.10
      action: flag_for_retraining
```

---

## 评估工作流

### 1. 开发阶段评估

```bash
# 本地快速验证
skill-eval quick --skill=./my_skill --sample=10

# 完整评估
skill-eval full --skill=./my_skill --dataset=./tests
```

### 2. CI/CD 集成

```yaml
# .github/workflows/skill-eval.yml
name: Skill Evaluation
on: [push]
jobs:
  evaluate:
    steps:
      - uses: actions/checkout@v4
      - name: Run Skill Tests
        run: |
          skill-eval run --all --output=report.json
      - name: Check Score Threshold
        run: |
          skill-eval check --min-score=80 --report=report.json
```

### 3. 生产监控

```yaml
# production.yaml
monitoring:
  dashboard:
    - skill_score_trend
    - success_rate_by_skill
    - assertion_failure_heatmap
    - human_override_analysis
    
  alerts:
    - condition: skill_score < 80
      channel: slack
      severity: warning
      
    - condition: success_rate < 0.90
      channel: pagerduty
      severity: critical
```

---

## 常见误区检查清单

- [ ] **只看一次输出** → 应该统计多次运行的分布
- [ ] **只用 LLM 打分** → 需要结合断言和客观指标
- [ ] **没有验证机制** → 必须可自检或外部验证
- [ ] **没有线上数据** → 生产指标是最终评判标准
- [ ] **评估与优化脱节** → 建立闭环反馈机制
- [ ] **一刀切评估** → 不同类型 Skill 用不同策略

---

## 快速开始

### 评估现有 Skill

```bash
# 1. 安装评估器
pip install skill-evaluator

# 2. 创建评估配置
cat > eval_config.yaml << EOF
skill:
  path: ./my_skill
  
evaluation:
  methods: [dataset, assertion, llm_judge]
  dataset: ./test_cases.jsonl
  assertions: ./assertions.yaml
  
scoring:
  weights:
    correctness: 0.30
    robustness: 0.20
    verifiability: 0.20
    efficiency: 0.15
    observability: 0.15
EOF

# 3. 运行评估
skill-eval --config=eval_config.yaml --output=report.html
```

### 解读报告

```
Skill: api_documentation_generator
Overall Score: 87/100 (A级)

详细评分:
├── Correctness: 92/100 ✓
├── Robustness: 85/100 ✓
├── Generalization: 78/100 ⚠
├── Efficiency: 88/100 ✓
├── Composability: 90/100 ✓
├── Verifiability: 85/100 ✓
├── Observability: 95/100 ✓
└── Reality Alignment: 82/100 ✓

改进建议:
1. Generalization 偏低: 建议在更多样化的 API 类型上测试
2. 添加更多边界 case 到测试集（如复杂嵌套结构）
```

---

## 终极结论

> **Skill 评估的本质正在发生变化：**

**旧范式：** 评估 Skill = 看它说得对不对

**新范式：** 评估 Skill = 看它能否**可靠地完成可验证的任务**

**关键转变：**
- 从主观判断 → 客观指标
- 从单次测试 → 统计置信
- 从静态评估 → 动态监控
- 从人工审查 → 自动验证

---

## 一句话总结

> **没有评估体系的 Skill，是 Prompt；
> 有评估体系的 Skill，才是软件资产。**

---

## 参考资源

- Anthropic: Building effective agents
- OpenAI: Evals framework
- LangSmith: Tracing and evaluation
- Weights & Biases: LLM evaluation tools

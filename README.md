# Skill Evaluator

AI Agent Skill 标准化评估工具。基于三层评估模型（输出质量/能力质量/验证能力），为 Skill 提供量化评分和改进建议。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 核心能力

- **三层评估模型**：输出质量、能力质量、执行与验证能力
- **量化评分系统**：10 维度评分 + 可调整权重
- **结构化报告**：JSON 格式，便于集成和追踪
- **自评估能力**：能够评估自身质量

## 快速开始

### 作为 AI Skill 使用

将 `SKILL.md` 内容作为 system prompt，然后请求评估：

```
用户：请评估这个 Skill 的质量
[粘贴 SKILL.md 内容]

AI：{"summary": {...}, "scores": {...}, "recommendations": [...]}
```

### 评估示例

输入：
```markdown
---
name: code_reviewer
description: 代码审查 Skill
---
```

输出：
```json
{
  "skill_name": "code_reviewer",
  "overall_score": 87,
  "grade": "A",
  "scores": {
    "correctness": 90,
    "completeness": 85,
    "verifiability": 88
  },
  "recommendations": [
    "建议添加 input_schema 定义",
    "建议补充 verification 规则"
  ]
}
```

## 评估维度

| 维度 | 权重 | 说明 |
|------|------|------|
| Correctness | 0.25 | 结果是否正确 |
| Robustness | 0.15 | 输入变化是否崩溃 |
| Generalization | 0.15 | 新数据是否有效 |
| Efficiency | 0.10 | Token/延迟/工具调用 |
| Composability | 0.10 | 是否可被其他 Skill 使用 |
| **Verifiability** | 0.15 | 是否能自检/外部验证 |
| Observability | 0.05 | 过程是否可观测 |
| Reality Alignment | 0.05 | 真实世界是否成立 |

## 项目结构

```
skill-evaluator/
├── SKILL.md              # 核心评估逻辑（System Prompt）
├── README.md             # 项目说明
├── examples/             # 评估示例
│   ├── good-case.md      # 高分 Skill 示例
│   └── bad-case.md       # 低分 Skill 示例
├── tests/                # 测试用例
│   ├── test_scoring.py   # 评分算法测试
│   └── test_validation.py # 验证规则测试
├── benchmarks/           # 基准数据
│   ├── avg_scores.json   # 平均分数分布
│   └── top10_skills.json # 高分 Skill 特征
└── CHANGELOG.md          # 更新日志
```

## 使用方法

### 1. 评估单个 Skill

```python
# Python 示例
import json

system_prompt = open("SKILL.md").read()
skill_content = open("my_skill.md").read()

response = client.chat.completions.create(
    model="claude-3-5-sonnet",
    system=system_prompt,
    messages=[
        {"role": "user", "content": f"评估这个 Skill:\n{skill_content}"}
    ]
)

result = json.loads(response.choices[0].message.content)
print(f"Score: {result['overall_score']}/100")
```

### 2. 批量评估

```bash
# 评估目录下所有 Skill
for skill in ./skills/*.md; do
    echo "Evaluating $skill..."
    python evaluate.py --skill "$skill" --output "./reports/"
done
```

### 3. CI/CD 集成

```yaml
# .github/workflows/evaluate.yml
name: Skill Evaluation
on: [push]
jobs:
  evaluate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Evaluate Skills
        run: |
          python -m skill_evaluator.evaluate --all --min-score=80
```

## 评分标准

| 分数 | 等级 | 说明 |
|------|------|------|
| 90-100 | S | 生产就绪，可推广 |
| 80-89 | A | 小优化后可上线 |
| 70-79 | B | 需针对性改进 |
| 60-69 | C | 重大缺陷，不建议使用 |
| <60 | D | 需要重构 |

## 示例评估

### 高分案例（92/100）

见 [examples/good-case.md](examples/good-case.md)

特点：
- 完整的 input/output schema
- 明确的 verification 规则
- 可复用的输出格式

### 改进案例（65→85）

见 [examples/improvement-case.md](examples/improvement-case.md)

改进点：
- 添加 schema 定义
- 补充验证规则
- 优化执行步骤

## 开发计划

- [x] 三层评估模型
- [x] 量化评分系统
- [x] 自评估能力
- [ ] 自动化测试套件
- [ ] 评估知识库
- [ ] Web UI 界面
- [ ] API 服务

## 贡献

欢迎提交 Issue 和 PR！

## 许可证

MIT

## 相关资源

- [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents)
- [OpenAI: Evals framework](https://github.com/openai/evals)
- [LangSmith: Tracing and evaluation](https://docs.smith.langchain.com/)

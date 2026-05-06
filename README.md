# Logic Audit Skill

一个专业的逻辑审计工具，用于检测文本中的逻辑谬误、概念漂移和论证缺陷。

## 功能特点

1. **定义锁定**：在分析前锁定关键概念，防止概念漂移
2. **论证还原**：将文本还原为标准论证结构
3. **谬误检测**：识别10种常见逻辑谬误
4. **证据评估**：评估前提的证据质量
5. **审计报告**：输出结构化审计报告

## 使用方法

### 安装

```bash
# 通用安装（适用于所有平台）
git clone https://github.com/username/logic-audit-skill.git ~/.agents/skills/logic-audit-skill

# Claude Code
git clone https://github.com/username/logic-audit-skill.git ~/.claude/skills/logic-audit-skill

# VS Code Copilot
git clone https://github.com/username/logic-audit-skill.git .github/skills/logic-audit-skill
```

### 使用

激活skill后，输入要审计的文本：

```
/logic-audit-skill 审计下面这段论证：[你的文本]
/logic-audit-skill 帮我检查这个商业计划的逻辑：[你的文本]
```

## 审计流程

1. **定义锁定**：识别核心术语并锁定含义
2. **论证还原**：提取前提、隐含假设和结论
3. **谬误检测**：扫描常见逻辑谬误
4. **证据评估**：评估前提的证据质量
5. **报告生成**：输出标准化审计报告

## 审计评级

| 等级 | 标准 |
|------|------|
| A（优秀） | 论证结构完整，无高严重度谬误，证据充分 |
| B（良好） | 论证基本完整，存在少量低/中严重度问题 |
| C（及格） | 存在明显漏洞但核心论点可成立 |
| D（不及格） | 存在高严重度谬误或关键证据缺失 |
| F（严重缺陷） | 多处致命谬误，整体逻辑崩溃 |

## 支持的谬误类型

1. 诉诸情感（Ad Hominem）
2. 滑坡谬误（Slippery Slope）
3. 稻草人（Straw Man）
4. 循环论证（Circular）
5. 诉诸权威（Appeal to Authority）
6. 假二分法（False Dilemma）
7. 以偏概全（Hasty Generalization）
8. 因果倒置（Post Hoc）
9. 转移焦点（Red Herring）
10. 概念漂移（Equivocation）

## 特殊审计模式

- **商业方案审计**：针对商业计划/提案的专项审计
- **学术论文审计**：针对学术论文的专项审计
- **公共辩论审计**：针对公开辩论/社会评论的专项审计

## 开发信息

- **作者**：阳光小暖
- **版本**：1.0.0
- **许可证**：MIT
- **创建日期**：2026-05-06
- **最后审查**：2026-05-06

## 贡献

欢迎提交Issue和Pull Request！

## 许可证

MIT License
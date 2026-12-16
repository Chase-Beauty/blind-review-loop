# blind-review-loop

[English](./README.md) | 简体中文

一个**高性价比、高置信度的多轮零背景子智能体盲审与收敛迭代 Agent Skill**，适用于对任意文档（思考底稿、汇报材料、PRD、方案设计、商业计划、技术架构或长文）进行理解校验、压力测试与匿名复审打磨。

## 为什么做这个 Skill？

单模型自查容易陷入「作者视角盲区」，而朴素的多智能体盲审循环常踩中三个现实大坑：
1. **「没疑问 ≠ 读懂了」**：读者完全可以不提任何质疑，却把文档核心结论理解反了。
2. **过度迎合挑刺 + 用多数票裁决事实**：照单全收会磨平作者锐度，而机械按票数过半则可能淹没 1 位读者指出的真实事实硬伤。
3. **小样本不稳 vs 大样本烧 Token**：3 人团 `2/3` 通过近似抛硬币，但每轮开 5 个重推理模型、边改文边重绘大图、让读者写一堆用不上的 Minor 建议又极烧 Token。

`blind-review-loop`（`v1.1.0`）系统性解决这三个问题：
- **理解校验先于挑刺 + Blocking-Only 极简协议**：每位盲审读者先用一句话复述核心意图（理解跑偏即 Fail），随后**只输出 Blocking 阻塞问题**，彻底砍掉默认不改的 Minor 废话省 Token。
- **两段漏斗架构**：迭代期用 **3 位 `flash` 便宜模型**快速排雷 → 0 新增阻塞后进入**全新 5 人终审验收门（`≥ 4/5` 通过且意图复述准确）**；硬上限 3 轮，未达标诚实报告「未收敛」，绝不偷偷定稿。
- **多数不裁决事实 + 分层采纳规则**：Blocking 1 人有证据即修；事实争议独立核实不投票；改稿绝不引入新事实或歪曲原意；超范围苛求记入主智能体私有的轻量「已裁决跳过清单」，绝不塞给下一轮零背景新读者。
- **先文后图**：文字锁版后再一次性出图并用 `read_file` 肉眼验图。

## 目录结构

```text
blind-review-loop/
├── SKILL.md                              # 核心 Skill 指令文件（含 YAML frontmatter）
├── references/
│   ├── prompt-templates.md               # 意图复述 + Blocking-Only 极简 Prompt 模板
│   ├── guardrails-and-lessons.md         # 七条实战护栏、分层采纳规则与省 Token 原则
│   └── report-template.md                # 自检清单、审计总表、跳过清单与未收敛报告模板
├── examples/
│   └── walkthrough-strategy-memo.md      # 完整脱敏两段漏斗演练（v1.0 → v3.0）
├── CHANGELOG.md
├── LICENSE
├── README.md
└── README.zh-CN.md
```

## 安装方式

### 方式一：Skills CLI（推荐）
```bash
npx skills add Chase-Beauty/blind-review-loop
```

### 方式二：Antigravity 全局安装
```bash
git clone https://github.com/Chase-Beauty/blind-review-loop.git ~/.gemini/config/skills/blind-review-loop
```

### 方式三：项目级安装（`.agents/skills/`）
```bash
git clone https://github.com/Chase-Beauty/blind-review-loop.git .agents/skills/blind-review-loop
```

## 使用示例

在对话中直接调用即可：
- 「用 `blind-review-loop` 轻量省流档，帮我跑一轮 3 人 `flash` 意图校验与阻塞排雷。」
- 「用 `blind-review-loop` 标准平衡档，跑 3 人 `flash` 迭代漏斗 + 5 人全新终审（`≥ 4/5`）打磨这篇方案。」
- 「用 `blind-review-loop` 深度攻坚档，先 3 视角红队挑刺改出 2.0，再走两段漏斗终审定稿 3.0。」

## 开源协议

[MIT](./LICENSE)

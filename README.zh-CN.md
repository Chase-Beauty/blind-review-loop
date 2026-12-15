# blind-review-loop

[English](./README.md) | 简体中文

一个**高性价比、省 Token 的多轮零背景子智能体盲审与收敛迭代 Agent Skill**，适用于对任意文档（思考底稿、汇报材料、PRD、方案设计、商业计划、技术架构或长文）进行压力测试与匿名复审打磨。

## 为什么做这个 Skill？

单模型自查容易陷入「作者视角盲区」，而朴素的多智能体盲审循环又极易踩中两个现实大坑：
1. **过度迎合挑刺**：对子智能体的每条意见照单全收，导致文档沦为面面俱到的防御性公文，磨平了作者原有的锐度与亮点。
2. **Token 消耗失控**：每轮开 5 个重推理模型、边改文边重绘大图、放任子智能体回几千字客套话撑爆主对话上下文。

`blind-review-loop` 将实战教训沉淀为可复用工作流：
- **标准两阶段**：可选「对抗性专家红队排大雷（`v1.0 → v2.0`）」+ 核心「零背景纯路人/普通读者收敛循环（`v2.0 → v3.0`，严格过半无质疑即收敛定稿）」。
- **主编独立裁决（三桶过滤法）**：强制先将每轮质疑归类为 **【采纳修改】/【仅补说明】/【明确驳回】**，守住文档定位与作者原味。
- **五大省 Token 机制**：先文后图、三档成本模式（轻量省流 / 标准平衡 / 深度攻坚）+ 分层选模型（`flash` / `inherit`）、极简输出协议、局部 `edit_file` 与第 0 轮预自检，相比朴素跑法可省 **60%–80%** Token。

## 目录结构

```text
blind-review-loop/
├── SKILL.md                              # 核心 Skill 指令文件（含 YAML frontmatter）
├── references/
│   ├── prompt-templates.md               # 可直接复用的红队/路人极简 Prompt 模板
│   ├── guardrails-and-lessons.md         # 六条实战护栏与五大省 Token 原则
│   └── report-template.md                # 每轮自检清单与可审计进度表模板
├── examples/
│   └── walkthrough-strategy-memo.md      # 完整脱敏实战演练（v1.0 → v3.0）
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
- 「用 `blind-review-loop` 的轻量省流档，帮我盲审打磨这篇文档直到过半无质疑。」
- 「用 `blind-review-loop` 深度攻坚档，先红队挑刺改出 2.0，再跑零背景普通读者循环定稿 3.0。」

## 开源协议

[MIT](./LICENSE)

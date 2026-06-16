<div align="center">

# dify-goal-loop

**把 Dify 应用需求转成可直接复制的 /goal，驱动 Agent 跑完整「构建 → 验证 → 发布 → 分层测试 → 迭代」闭环的 Skill**

![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)
![Version](https://img.shields.io/badge/version-0.1.0-black)
![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange)
![Codex](https://img.shields.io/badge/Codex-compatible-blue)
![Dify](https://img.shields.io/badge/Dify-Chatflow%20%7C%20Workflow%20%7C%20Agent-9333ea)

**九要素 goal | 四层访谈对齐 | 11 个 references 知识库 | 覆盖 Chatflow / Workflow / Agent**

</div>

---

## 项目简介

`dify-goal-loop` 是一款 Dify 应用开发的 goal 生成 Skill。当业务方丢给你「帮我用 Dify 搭个 XX」的模糊需求时，让 Agent 直接动手往往烂尾、跑偏、token 烧爆——这个 Skill 先通过 2-3 轮对齐访谈帮你想清楚应用类型、节点链路、变量契约和红线，再产出一份九要素 `/goal`，驱动 AI 编程 Agent（Claude Code / Codex / Cursor）完成 Dify 应用的「DSL 草稿 → 单节点 debug → preview 跑通 → 发布 → API 端测 → 迭代」闭环。

Skill 本身**只生成 goal**，不搭建、不发布、不运行 Dify 应用。

**本 Skill 的目标是为不熟悉 goal 指令编写的同学快速起一个较高质量的基线，不代表用了 goal 就一劳永逸——还需要根据 `/goal` 在 Dify 平台上的实际运行情况持续优化。**

__兼容性广泛__：基于 agent-skills 标准，可在任何支持 Skill 的 Agent 中使用：

- Claude Code
- Codex（原生支持 /goal 命令）
- Cursor / OpenClaw / Gemini CLI 等（skills.sh 生态）

**在支持 goal 指令的 Agent 中，输入【/goal + 空格 + 本 skill 产出的 goal 内容】，回车，即可运行。**

---

## 核心特性

### 九要素 goal

在通用七要素（继承自 qiaomu-goal-meta-skill）基础上，为 Dify 补两个最容易出问题的要素。完整九要素：

| # | 要素 | 回答的问题 | 说明 |
|---|------|-----------|------|
| 1 | 目标结果 Outcome | 要搭什么 Dify 应用？ | 应用类型（Chatflow / Workflow / Agent / Chatbot）+ 节点链路 + 最终交付 |
| 2 | ⭐ 变量契约 Variable Contract | 变量怎么在节点间流转？ | `{{#node_id.var#}}` 引用、conversation/context 变量、Iteration 作用域——Dify 应用最大坑源 |
| 3 | ⭐ 错误处理 Error Handling | 节点失败了怎么办？ | LLM 超时 retry+fallback / Knowledge 空召回 / Tool 4xx / Iteration 单条隔离 / Agent 循环检测 |
| 4 | 验证 Verification | 怎么证明做成了？ | 三层：单节点 debug + preview 跑 + published API 端测，workflow run 200 OK 不算证据 |
| 5 | 约束 Constraints | 什么不能碰？ | Dify 红线：不硬编码 API key / 防 prompt 注入 / max_tokens 上限 / RAG 引用或拒答 / 成本上限 |
| 6 | 边界 Boundaries | 只能改哪里？ | 只动目标 Dify 应用 + 其依赖的 Knowledge/Tool，不碰其他应用 |
| 7 | 迭代策略 Iteration | 失败后怎么继续？ | 单节点 debug 先过 → preview → 改 DSL 重新导入重新发布；最多 3 轮 |
| 8 | 完成条件 Completion | 什么时候算完工？ | published API 端测全过 + 真实业务字段 + 引用真实 + 成本达标 |
| 9 | 暂停条件 Pause | 什么时候停下来问人？ | 生产 API key / 发布到生产 / 付费模型无预算 / 真实用户数据 / Tool 写外部系统 |

前 7 个继承自通用七要素，标 ⭐ 的「变量契约」和「错误处理」是 Dify 专属新增——因为这两块是 Dify 应用最容易出问题的地方（变量引用 stale、Iteration 输出聚合丢数据、单点失败拖垮整批、Agent 工具循环烧 token）。

### 四层访谈对齐

Dify 应用复杂（4 种应用类型 × 10+ 节点类型 × 变量作用域 × Knowledge / Tool），必须先对齐再生成（不默认一次性出 goal）：

1. 目标与交付
2. **应用类型 & 节点链路**（输入 → 处理 → 输出）
3. 具体服务确认（模型供应商 / Knowledge / Tool / 部署）
4. 红线（不能碰什么 + 成本上限 + 是否允许发布）

### 11 个 references 知识库

九要素详解、访谈框架、Dify 高频踩坑、设计规范、Code 节点片段、运维规范、分层测试方法论、Dify 最佳实践、环境管理——生成 goal 时自动参考，把踩过的坑预编进约束和迭代策略。

### Dify 专属踩坑预防

变量引用与作用域 / Iteration 输出聚合 / LLM 节点配置 / Knowledge Retrieval 召回 / Tool 集成 / IF-ELSE 分类 / Code 节点沙箱 / DSL 导入导出 / 发布与 API / 成本控制。

---

## 快速开始

### 前置要求

- 已安装 Claude Code / Codex / Cursor 等支持 Skill 的 Agent
- 一个 Dify 实例（Dify Cloud 或自建 Docker Compose）用于实际跑 goal

### 安装

```bash
# Claude Code
git clone https://github.com/Fengsh0923/dify-goal-loop.git ~/.claude/skills/dify-goal-loop

# Codex / Cursor / OpenClaw 等（skills.sh 生态）
npx skills add Fengsh0923/dify-goal-loop
```

### 使用

在 Agent 里说一句 Dify 需求，Skill 会先访谈对齐，再产出九要素 `/goal`：

```
帮我用 Dify 搭个客服机器人，能查订单还能基于产品手册回答售后问题
```

Agent 会先问你四层（目标 / 应用类型与节点链路 / 具体服务 / 红线），然后给出可直接复制的九要素 `/goal`，覆盖变量契约、错误处理、三层验证、成本上限等。

---

## 项目结构

```
dify-goal-loop/
├── SKILL.md                          # Skill 入口（访谈动线 + 九要素）
├── README.md
├── LICENSE                           # MIT
├── manifest.json
├── agents/interface.yaml             # 跨 agent 兼容声明
├── references/                       # 11 个知识库
│   ├── dify-9-elements.md            # 九要素详解
│   ├── goal-command-playbook.md      # 模板 + 示例 + 反模式
│   ├── interview-checklist.md        # 四层访谈
│   ├── default-goal-strategy.md      # 访谈优先 + 风险分类
│   ├── dify-pitfalls.md              # Dify 高频踩坑
│   ├── dify-design-patterns.md       # 节点设计模式（RAG / Agent / Iteration）
│   ├── dify-code-snippets.md         # Code 节点 Python/JS 片段
│   ├── dify-ops.md                   # 运维（API key、DSL、发布、观测）
│   ├── test-strategy.md              # 分层测试方法论
│   ├── dify-best-practices.md        # 应用类型选型 + Prompt 工程 + Knowledge 配置
│   └── env-context.md                # Dify Cloud vs 自建
├── scripts/
│   └── lint_goal_command.py          # 九要素检查 + Dify 危险词
└── assets/
```

## 工作原理

```
用户说一句 Dify 需求
    → 四层访谈对齐（目标 / 应用类型与节点链路 / 具体服务 / 红线）
    → 生成九要素 /goal（变量契约、错误处理、约束等自动填）
    → lint 把关（九要素齐全、无方括号占位符、无危险词）
    → AI 编程 Agent 按 /goal 跑闭环（DSL 草稿 → 单节点 debug → preview → 发布 → API 端测 → 迭代）
```

## Credits

- Forked from [n8n-goal-loop](https://github.com/buluslan/n8n-goal-loop)（Blue@新西楼.AI）— n8n 版的访谈优先 + 九要素结构
- 进一步 forked from [qiaomu-goal-meta-skill](https://github.com/joeseesun)（向阳乔木）— goal 契约结构与访谈优先理念
- Dify 平台：[langgenius/dify](https://github.com/langgenius/dify)

## 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

---

如果这个项目对您有帮助，请给一个 ⭐️

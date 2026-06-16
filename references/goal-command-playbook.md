# Dify Goal Command Playbook

## What This Skill Produces

A nine-element `/goal` command for a Dify application (Chatflow / Workflow / Agent / Chatbot). The command prefix stays `/goal` (not `/目标`). For Chinese users the body can be fully Chinese.

A normal prompt tells the agent what to do now. A goal defines a durable operating contract: the app type and node pipeline, how variables flow between nodes, how failures are handled, what must not change, where work may happen, how to iterate, when to stop, and when to pause.

## The Nine-Element Template

```text
/goal [Outcome: app type + node pipeline 输入→处理→输出 + deliverable].
变量契约：[node-to-node {{#node_id.var#}} references + key vars + scope rules].
错误处理：[failure strategy per node: LLM retry/fallback / Knowledge empty handling / Tool 4xx graceful / Iteration single-fail isolated].
验证：[single-node debug → preview run → published API test].
约束：[Dify red lines].
边界：[only the target app].
迭代策略：[single-node first; small sample then scale; re-import after DSL change; max 3 rounds].
完成条件：[published API test passes + real business values + cost within budget].
暂停条件：[real production keys / publish / paid model no budget / real user data / external write Tool].
```

Field-by-field (see `dify-9-elements.md` for full detail):

| Element | Answers | Good content |
|---|---|---|
| Outcome | What app, what deliverable? | App type + node pipeline (input→process→output) + final artifact |
| Variable Contract | How do vars reference? | `{{#node_id.var#}}` cross-node refs, conversation/context vars, Iteration scope |
| Error Handling | What if a node fails? | LLM retry/fallback, Knowledge empty → no-basis prompt, Tool structured error, Iteration isolated fail |
| Verification | How to prove it? | Single-node debug + preview run + published API test (real input/output) |
| Constraints | What must not change? | No hardcoded keys, no prompt injection, max_tokens ceiling, RAG cite-or-decline, cost cap |
| Boundaries | Where may it write? | Only the target app and its directly-required Knowledge/Tools |
| Iteration | How to recover? | Single-node first, re-import after DSL change, switch evidence after 2 same-error, max 3 rounds |
| Completion | When done? | Published API test passes + real values + grounded citations + cost within budget |
| Pause | When to stop and ask? | Production keys, publish, paid no-budget, real user data, external-write Tool |

## Strong Example — Build a RAG customer-service Chatflow

```text
推荐执行版（中文，可直接复制）

/goal 搭建 Dify Chatflow 客服应用：用户提问 → 意图分类（订单/产品/售后）→ Knowledge 检索（产品手册+FAQ）→ LLM 生成带引用回答，发布为内部 API 供微信客服后端调用。
变量契约：sys.query, sys.user_id 由 Start 输出 → Classifier 输出 class + confidence → Knowledge 输出 context (top_k=3, score≥0.5) → LLM system 引用 context 与 class，user 引用 sys.query → Answer 输出 text + citations。会话变量 intent_history 按 sys.user_id 隔离持久化。Iteration 内变量不外溢，仅聚合 result 字段。
错误处理：LLM 超时 60s → 重试 2 次 → fallback 到更便宜模型；Knowledge 空召回 → prompt 显式注明"无依据，不编造，请引导用户联系人工"；Classifier 低置信 → 默认走"售后"分支；任何 Tool 4xx → 结构化错误回 LLM 优雅回复。
验证：单节点 debug 每个节点通过 → preview 跑 5 条真实问题（含 1 条知识库外问题）trace 全绿 → published API 用 curl 验证（response 有 citations 且对应真实 chunk，知识库外问题回"暂无依据"，单轮 token < 2000）。
约束：API key 走 Dify Model Provider 配置不进 prompt；用户输入不拼接进 system prompt；max_tokens 设上限 800；RAG 必须引用片段或明示无依据；conversation 变量按 sys.user_id 隔离。
边界：只新建该 Chatflow，不改其他应用，不改共享知识库的 chunk 配置（只读取）。
迭代策略：单节点 debug 先过；preview 通过再发布；改 DSL 后重新导入 + 重新发布；同一错误连续 2 次切换证据样本；最多 3 轮。
完成条件：published API 端测全过（业务字段非空 + 引用对得上 + 知识库外问题不编造 + 单轮成本达标）。
暂停条件：需要生产模型 API key / 点发布到生产 / 用付费模型无预算上限 / 真实用户数据入库 / 接入会写外部系统的 Tool 时暂停。

默认选择理由：先用 sandbox key + 内部样本知识库验证 RAG 准确性与引用真实性，再决定是否发布生产。
```

## Strong Example — Debug a failing Iteration node

```text
/goal 定位 Iteration 节点单条失败后整批输出为空的根因：区分是单条 item 报错未捕获、聚合字段配置错误、还是子流程变量引用 stale。给出修复方案并重测。
验证：复现失败用例 → 看 Iteration trace 每条 item 的 input/output/error → 单独 debug 子流程节点 → 修复后 preview 跑通批量样本，确认成功条目聚合正确、失败条目标记为可读错误而非全静默。
约束：不改其他应用；不在 Code 节点里 raise（应 return 结构化错误对象）；保持 Iteration 子流程的变量作用域不外溢。
迭代策略：先单条 item 重现，再批量；同一错误连续 2 次后换证据来源（不同 input）。
完成条件：批量 10 条样本中失败条目被正确标记跳过、成功条目聚合输出对得上预期。
暂停条件：怀疑是 Dify 平台 bug 需升级版本时暂停。
```

## Strong Example — Build an Agent with Tools

```text
/goal 搭建 Dify Agent 应用作为内部数据查询助手：用户自然语言提问 → Agent 自主选 Tool（订单查询 / 库存查询 / 用户档案）→ 综合多 Tool 结果生成回答。
变量契约：sys.query → Agent strategy=Function Calling → 三个 Custom Tool 各有 OpenAPI schema 与鉴权 → Agent 整合 tool_responses 生成最终回答。
错误处理：Tool 4xx → Agent 看到结构化 error message 后向用户优雅说明；Tool 5xx → 重试 1 次后改用其他 Tool 或回退说明；同一 Tool 调用 3 次以上触发循环检测强制结束并提示联系人工；Agent 步数上限 5。
验证：每个 Tool 单独 debug 通过（输入 sample query 返回真实结构）→ preview 跑 5 个跨 Tool 综合问题 trace 工具调用顺序合理 → published API 测试响应时间 < 10s 且不出现工具循环。
约束：Tool 鉴权 token 走 Dify Credentials 不进 prompt；Agent system prompt 严禁包含真实业务数据示例（防泄漏）；max steps 5，max tokens per step 1500。
边界：只配置该 Agent 与其 3 个 Custom Tool，不改其他 Tool / 应用。
迭代策略：先各 Tool 单测 → 再组合 → 调 Agent system prompt 引导工具选择；最多 3 轮调优。
完成条件：5 个综合问题 100% 调用合理工具组合并返回真实业务数据，无循环。
暂停条件：Tool 需要写操作权限（创建订单 / 改用户档案）/ 发布到生产 / 接入真实生产数据库 → 暂停。
```

## Anti-Patterns — reject or revise

Weak:
```text
/goal 做个 Dify 客服机器人。
```

Why weak: no app type, no node pipeline, no deliverable, no variable contract, no test layering.

Better: state the app type, the pipeline (input→process→output), the deliverable, the variable contract, and layered verification (see the strong examples above).

Avoid:
- `workflow run 200 OK` as the only completion proof.
- `keep trying` or `until it looks good` as iteration.
- Missing variable contract or error handling.
- Hardcoding a specific vendor/brand instead of a generic category.
- Missing pause conditions for production keys, publish, paid models without budget, or external-write Tools.
- LLM nodes without explicit `max_tokens` ceiling.
- RAG without "cite or decline" rule.
- **Square brackets `[...]` to label nodes or stages** — lint treats `[...]` as an unresolved placeholder and rejects the goal. Describe nodes in plain text (e.g. `via the Knowledge Retrieval node`), never `[Knowledge Retrieval]`. The brackets in the template above are placeholders to fill and remove, not labels to keep.

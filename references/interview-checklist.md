# Dify Alignment Interview

Dify applications are complex (4 app types × 10+ node types × variable scoping × Knowledge / Tools), so align with the user before generating. Run a short, four-layer interview. Use numbered choices with defaults; the user should be able to reply `按默认` or `1B 2C`.

Skip a layer only if the user already stated it clearly. Never make the user fill out a long form.

## Layer 1 — Goal & Deliverable

- What problem does this Dify app solve?
- Who is the end user? (internal team / external customers / API consumer / public web users)
- What is the final artifact? (a chatbot URL / a callable Workflow API endpoint / an Agent that uses Tools / a published web app)
- Is a minimal first version acceptable, or must it be production-complete?

If vague, offer:
1. 交付物：A 内部 API 给业务系统调（默认） / B 公开 Web 应用 / C 嵌入网站的聊天窗 / D Webhook 触发的批处理

## Layer 2 — App Type & Node Pipeline (the core)

**App type** decides everything downstream — must confirm first.

- **Chatflow**：多轮对话 + 复杂分支（客服、咨询、多轮表单填写）
- **Workflow**：单次输入输出 + 多阶段处理（批量内容生成、数据 ETL、文档处理）
- **Agent**：LLM 自主调 Tool（数据查询助手、运维助手、研究助手）
- **Chatbot (Basic)**：单轮 LLM + 简单 prompt（FAQ、文案改写）

然后 **节点链路**：

- **Input**: where does data come from? (user message / API caller payload / scheduled trigger / file upload)
- **Processing**: 中间用哪些节点？(意图分类 / RAG 检索 / Tool 调用 / LLM 生成 / Code 处理 / Iteration 批量 / IF-ELSE 分支)
- **Output**: 结果去哪？(直接回用户 / 写回外部系统 / 返回 API caller / 触发下游 Webhook)

Ask these three explicitly — the node pipeline is the soul of the goal. If vague, offer generic-category choices:
1. 应用类型：A Chatflow / B Workflow / C Agent / D Chatbot
2. 处理方式：A RAG 知识问答 / B 多阶段 LLM 生成 / C Agent + Tool / D 纯 LLM 单轮 / E 多种混合
3. 输出去向：A 直接回用户 / B 返回 API caller / C 写回外部系统 / D 多个

## Layer 2b — 具体服务确认（通用类别确定后必问）

通用类别只是方向；**具体服务影响节点配置**（用哪个 Dify 内置/Custom Tool、怎么接凭证），必须确认，否则应用搭不出来。

- 模型供应商：OpenAI (GPT-4o / 4o-mini) / Anthropic (Claude) / Google (Gemini) / 国产（通义·文心·智谱 GLM / DeepSeek / Moonshot Kimi）/ 本地（Ollama / Xinference）
- 接入方式：Dify 内置 Model Provider / OpenAI 兼容接口 / 自建网关（如 one-api / litellm）
- 具体模型名：哪个型号（决定 max_tokens、context window、单价）
- 是否要 Knowledge：哪个知识库？（已存在 / 新建）；数据源？（PDF / Markdown / 网页 / Notion / 飞书 / 数据库）
- 是否要 Tool：内置 Tool（搜索、抓取、邮件…）/ Custom Tool（OpenAPI schema 接业务系统）/ Workflow 作为 Tool
- 输出去向是外部系统 → 哪个？（飞书 / 钉钉 / 企微 / Slack / Webhook / DB）

注意：这一层问的是「用户实际要用什么具体服务」，**不是 skill 预设品牌**。skill 内容（references/示例）保持通用，但访谈必须确认用户的具体选择——否则节点和凭证配不出来。

## Layer 3 — Selection (generic categories, never a brand)

- **Trigger**: user message (Chatflow/Chatbot) / API call (Workflow/Agent) / scheduled (外部调度 + API) / Webhook
- **Deployment**: Dify Cloud (SaaS) / self-hosted Dify (Docker Compose / k8s)
- **Scale hint**: small batch first, or high concurrency from day one?
- **Conversation persistence** (Chatflow only): 单次会话 / 跨会话记忆 (conversation 变量)

If self-hosted, note that model provider config and vector DB choice need explicit confirmation (Weaviate / Qdrant / Milvus / pgvector).

## Layer 4 — Red Lines

- What must not be touched? (production model API keys / shared knowledge bases / other apps / billing settings)
- Are real production credentials required, or can the first version use sandbox/sample keys?
- Token budget cap per run? Per day?
- Will real user data enter Knowledge? (GDPR / 公司数据合规)
- Is publish-to-production gated by human approval?

This layer decides the pause conditions.

## Interview Output Shape

After the interview, output the nine-element goal (see `goal-command-playbook.md`), then:

```text
默认选择理由：[one sentence on why these defaults are lowest-cost / safest / best-validate-core].

可选调整
1. [dimension]: A (default) / B / C
2. [dimension]: A (default) / B / C

你可以直接回复：按默认，或类似 1A 2C。
```

## Rules

- Keep the interview to 2-3 rounds. The goal is to reduce ambiguity, not exhaust the user.
- Auto-fill variable contract, error handling, constraints, verification, iteration, completion, pause from standard Dify best practice — do not ask about those.
- Ask only when the answer changes cost, risk, or direction.
- If the domain (e.g. a specific business API to integrate as a Custom Tool) is unfamiliar, generate a discovery-first outcome: "first read the API docs / OpenAPI schema, then build the Tool node."
- App type is the most consequential choice — if user is unsure, default to **Chatflow** for interactive use cases, **Workflow** for batch/single-shot use cases.

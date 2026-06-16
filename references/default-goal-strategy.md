# Dify Default Goal Strategy

## Interview-First (Dify adaptation)

Unlike a generic coding task, a Dify application is complex enough that **the skill aligns with the user first**, then generates. Do not emit a goal from a single vague line unless the user already states app type, node pipeline, and deliverable.

Reason: app type (Chatflow / Workflow / Agent / Chatbot), node pipeline, and deliverable are unique to the user and cannot be safely assumed. Getting them wrong wastes a full build-test cycle and may burn token budget on the wrong shape.

## Output Priority

For Chinese users, output in this order:

1. `推荐执行版（中文，可直接复制）` — the best nine-element `/goal`
2. `默认选择理由` — one concise sentence
3. `可选调整` — numbered choices with defaults
4. `你可以直接回复`
5. `Goal Draft (English-compatible)` — faithful mirror

Do not put a half-filled template before the recommended executable goal.

## Auto-Fill Rule

Auto-fill every element that has a standard Dify best practice:

- **Variable Contract**: derive from the node pipeline; apply standard scope rules (`{{#node_id.var#}}` form, Iteration scope, conversation variable persistence per `sys.user_id`).
- **Error Handling**: LLM 60s timeout + 2 retries + fallback model; Knowledge empty → "no basis" prompt; Tool 4xx structured-error to LLM; Iteration single-item failure logged, not aborted; max 3 retries; Agent step ceiling 5 + loop detection.
- **Verification**: 3 layers — single-node debug → workflow preview run → published API curl test.
- **Constraints**: Dify red lines (no hardcoded keys, no prompt injection, `max_tokens` ceiling, RAG cite-or-decline, cost ceiling per run, user-keyed conversation vars).
- **Boundaries / Iteration / Completion / Pause**: standard templates.

Ask the user only about: goal, app type, node pipeline, generic-category selection, and red lines.

## Risk Classification

- **Low risk**: local Dify Cloud sandbox / self-hosted dev instance, sample data, sandbox model keys, no published endpoint, no real user data.
- **Medium risk**: changes to an existing app (still in preview), shared knowledge bases used elsewhere, published endpoint with internal-only access, paid model with token budget.
- **High risk**: publish to production (live API), real production model keys, real user data ingested into Knowledge, Tools that write to external systems (send email, create order, post to social), paid model without budget cap, workspace-level config changes.

Behavior:
- Low risk: auto-fill and generate a copy-ready goal.
- Medium risk: auto-fill, add explicit boundaries and pause conditions.
- High risk: ask a numbered decision, or generate a goal that pauses before the risky action (e.g. build-and-preview-only until the user confirms publish).

## Vague Words

Do not ban vague direction words ("智能", "准确", "友好"). Translate them into iteration and verification.

Example:
```text
处理方式：RAG 检索 + LLM 生成「友好准确」的客服回答。
验证：用 5 条真实用户问题跑通 API，检查 (1) 引用片段确实存在于知识库 (2) 用户问知识库外的内容时回答"暂无依据"而非编造 (3) 单轮 token 成本 < 2000。
迭代策略：调 system prompt + score_threshold，最多 3 轮。
```

The vague words guide taste; verification proves whether the result is acceptable.

## Iteration Defaults

Bounded autonomy:
```text
迭代策略：先单节点 debug，再 preview 跑通端到端；改 DSL 后重新导入 + 重新发布；同一错误连续 2 次后换证据来源（不同样本/不同模型）；变量重命名后全 DSL 搜索 stale 引用；最多 3 轮。
```

Do not write `keep trying` or `until it works`.

## Completion Rule

Published API test pass is the only completion proof. `workflow run 200 OK` alone is not acceptable — a Dify run can return 200 with empty / fabricated / off-topic content. Required evidence:

- Real business fields populated with grounded values.
- RAG citations match actual retrieved chunks.
- Token cost per run within declared budget.
- For Agent: tool calls succeed end-to-end, no loop.

## Finalization Rule

After the user answers choices, output `最终可复制 /goal` and keep the response mostly to one code block. Do not repeat the full explanation unless asked.

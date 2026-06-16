# The Nine Elements of a Dify Goal

A Dify `/goal` has nine elements. The first seven are inherited from the qiaomu goal contract; **variable-contract** and **error-handling** are added because they are where Dify applications fail most often.

Each element is marked **[ask]** (must be confirmed with the user) or **[auto]** (filled by this skill from standard Dify best practice, the user only adjusts if wrong).

---

## 1. Outcome (目标结果)  — [ask]

What the Dify app must become, stated as a result, not an activity. For Dify this **must include the app type, the node pipeline, and the deliverable**.

Shape: `build a {Chatflow | Workflow | Agent | Chatbot} that [input] → [processing] → [output], delivering [artifact]`.

Ask the user:
- What problem does this app solve?
- Who is the end user? (internal team / external customers / API consumer)
- What is the final artifact? (a chatbot endpoint / a callable Workflow API / an Agent that uses tools / a published web app)

Example:
> 搭建一个 Chatflow 客服应用：用户提问 → 意图分类（订单/产品/售后）→ RAG 检索知识库 → LLM 生成回答（带引用），发布为内部 API 给微信客服调用。

---

## 2. Variable Contract (变量契约)  — [auto]

The contract for how variables flow between nodes: `{{#node_id.var_name#}}` references, conversation variables, context variables, and Iteration scope rules. This is the blood of a Dify app and the single largest source of bugs (variable not found, scope leak, Iteration aggregation loss).

Derive it from the node pipeline. Cover:
- **Node output variables**: each node's declared outputs and their types (string / number / array / object / file).
- **Cross-node references**: which downstream node references which upstream var via `{{#node_id.var#}}`. Names and IDs must be exact.
- **Conversation variables** (Chatflow only): which variables persist across turns; reset rules.
- **Context variable**: which Knowledge Retrieval node feeds the LLM `context`; if multiple, how merged.
- **Iteration scope**: vars inside Iteration are scoped to each iteration; only the declared output is aggregated out. Do not reference outer vars inside Iteration unless explicitly captured.
- **Critical rule**: every variable referenced in a prompt/condition must exist in the upstream output schema; renaming a node breaks all references.

Example:
> 变量契约：[Start] sys.query, sys.user_id → [Classifier] class (订单|产品|售后)+ confidence → [Knowledge] context (top_k=3, score≥0.5) → [LLM] system="基于 {{#knowledge.context#}} 回答，无依据则说不知道", user={{#start.sys.query#}} → [Answer] {{#llm.text#}} + citations。会话变量：user_intent_history 持久化。Iteration 内：单条 item 作用域，仅聚合 result 字段。

---

## 3. Error Handling (错误处理)  — [auto]

How fragile nodes behave on failure, so one bad call does not kill the whole run. Dify production apps must define this.

Default strategy:
- **LLM node**: timeout 60s + retry 2 times; on persistent failure → fallback LLM (cheaper model) or IF-ELSE branch returning a "暂时无法回答" message.
- **Knowledge Retrieval**: empty result → LLM prompt explicitly says "无召回内容，直接回答用户但不要编造事实".
- **Tool node**: 4xx → return structured error to LLM for graceful response; 5xx → retry then fallback; timeout → IF-ELSE alternative path.
- **Iteration**: single-item failure → log and continue; do not abort the whole batch; aggregate output marks failed items.
- **Code node**: try/except, return structured error object instead of raising.
- **Agent**: max iterations 5; on tool-call loop detection (same tool 3 times) → force end with "请联系人工".

Example:
> 错误处理：LLM 超时 60s → 重试 2 次 → fallback 到 gpt-4o-mini；Knowledge 空召回 → prompt 注明"无依据，不编造"；Tool 4xx → 结构化错误回 LLM 让其优雅回复；Iteration 单条失败 → 标记跳过，不中断整批；Agent 5 步上限 + 同 tool 3 次循环检测则强制结束。

---

## 4. Verification (验证)  — [auto]

Layered. Never accept `workflow run 200 OK` alone as proof.

Three layers (see `test-strategy.md`):
- **Single-node debug**: each node passes its own debug run with sample input; outputs match expected schema.
- **Workflow preview run**: end-to-end in preview mode with test input; trace shows every node executed, variable values correct at each step.
- **Published API test**: after publish, `curl` the production endpoint with real-shape input; response has real business values, citations grounded (for RAG), token cost within budget.

Published API pass is the only proof the app works for the business.

---

## 5. Constraints (约束)  — [auto]

What must not change, plus Dify red lines:
- Do not hardcode API keys / model provider keys / Tool auth tokens in prompts or Code nodes — use Dify credentials.
- Do not publish to production without explicit user confirmation.
- LLM nodes must set `max_tokens` ceiling — no unbounded generation.
- RAG answers must cite sources; if Knowledge returns empty, the LLM must say "no basis" rather than fabricate.
- Prompt-injection defense: user input rendered as data, not as instruction; if user can influence system prompt, escape `{{` `}}` and `#` chars.
- Tool calls must respect rate limits and platform ToS; no scraping behind auth walls.
- Cost ceiling per run (token / Tool calls) must be declared.
- Conversation variables must not leak across users (always key by `sys.user_id`).

---

## 6. Boundaries (边界)  — [auto]

Where the agent may write. Default: only the target Dify app's DSL and its directly-required Knowledge / Tools / Custom Tools. Do not modify other apps, shared knowledge bases used by other apps, or workspace settings.

---

## 7. Iteration Policy (迭代策略)  — [auto]

Bounded autonomy:
- Single-node debug first; only chain nodes after each works alone.
- Get one minimal path working in preview before publishing.
- After a DSL change, re-import + re-publish (Dify caches published version; preview vs production drift is a common pitfall).
- After variable rename / node rename, search the whole DSL for stale references before testing.
- On failure, check the pitfall library before retrying; switch evidence source after 2 consecutive same-error failures.
- Max 3 focused improvement rounds before reporting remaining risk.

Do not write `keep trying` or `until it works`.

---

## 8. Completion (完成条件 / Stop when)  — [auto]

Evidence-based, not feeling-based:
- Published API test passes (real-shape input → real business output).
- Business output fields have real values (not empty, not "I don't know" when knowledge is available).
- For RAG: citations match the actual Knowledge chunks retrieved.
- For Agent: tool calls succeed end-to-end, no loop detected.
- Token cost per run within the declared budget.
- Single-node debug and preview run both green, or the gap is explicitly reported.

---

## 9. Pause (暂停条件 / Pause if)  — [auto]

Stop and ask the user when any of these is required:
- Real production model-provider API key (paid OpenAI / Anthropic / etc.) needs to be added.
- Publish to production (Dify "Publish" button → live API).
- Paid model usage without a declared token budget cap.
- Real user data ingested into Knowledge.
- Tool integration that performs writes to external systems (send email, create order, post to social).
- Platform compliance judgment, copyrighted training material in Knowledge, unclear data ownership.
- Workspace-level setting changes (member, billing, model provider config).

---

## Ask vs Auto — summary

| Element | Who | Why |
|---------|-----|-----|
| Outcome | ask | unique to the user (problem, end user, app type) |
| Variable Contract | auto | derived from the pipeline + standard scope rules |
| Error Handling | auto | standard best practice per node type |
| Verification | auto | standard 3-layer methodology |
| Constraints | auto | standard Dify red lines |
| Boundaries | auto | standard |
| Iteration | auto | standard |
| Completion | auto | standard |
| Pause | auto | standard |

The interview stays short because only the Outcome (and the four interview layers that feed it) needs the user. Everything else is auto-filled from Dify best practice; the user adjusts only if a filled value is wrong.

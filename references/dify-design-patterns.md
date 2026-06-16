# Dify 节点设计模式

> 设计 Dify 应用节点链路与变量流时参考此规范——命名、模式、子流程拆分、变量作用域、错误处理。

---

## 1. 节点命名规范

**格式**：`<动作>_<对象>` 或 `<类型>_<语义>`，snake_case。

- 中文项目可用中文，但保持全局一致（不要中英混）。
- 同类型节点用相同前缀：`llm_classify` / `llm_answer` / `llm_refine`，`kb_manual` / `kb_faq`。
- 命名要自解释——看到名字即知职责，看不出来就改。

**示例**：

- `classify_intent`（Question Classifier）
- `retrieve_product_manual`（Knowledge Retrieval）
- `extract_order_id`（Parameter Extractor）
- `tool_query_order`（Custom Tool）
- `llm_compose_answer`（LLM 节点）
- `code_format_response`（Code 节点）
- `iter_batch_review`（Iteration 节点）

不要用 `LLM 1` / `Node Copy 2` / `测试节点` 这种空名。

---

## 2. 模式 A：RAG 客服 Chatbot（Chatflow）

**场景**：用户提问，按业务域分流，RAG 检索 + LLM 生成带引用回答，发布为内部 API 给 IM 后端调用。

```
Start (sys.query, sys.user_id, conversation.intent_history)
  ↓
classify_intent (Question Classifier)
  → 订单 / 产品 / 售后 / 其他
  ↓
IF-ELSE 分流
  ├─ 订单分支 → tool_query_order → llm_answer_order
  ├─ 产品分支 → kb_product_manual → llm_answer_product (system 引用 context)
  ├─ 售后分支 → kb_faq → llm_answer_aftersales
  └─ 其他分支 → llm_general_reply
  ↓
Variable Aggregator (合并分支输出)
  ↓
Answer (回复用户 + citations)
```

**变量契约**：
- `classify_intent` 输出 `category` (enum) + `confidence` (float)
- `kb_*` 输出 `context` (string) + `retrieved_chunks` (array)
- `llm_*` 输出 `text` + `citations`
- conversation 变量 `intent_history` 记录最近 N 轮意图，用于 Classifier 参考

**关键点**：
- Classifier 必须有 "其他" 兜底
- LLM system 中显式："基于 {{#kb.context#}} 回答；若 context 为空则说'暂无依据'。"
- conversation 变量按 conversation_id 隔离（业务侧用不同 user 字段保证不串）

---

## 3. 模式 B：内容生成流水线（Workflow）

**场景**：业务系统调 API，传入主题 / 关键词，返回结构化内容（公众号文章 / 营销文案 / 报告章节）。

```
Start (topic, keywords, target_audience)
  ↓
extract_outline (Parameter Extractor → object {sections: [...]})
  ↓
Iteration (over sections)
  └─ 子流程: llm_draft_section → llm_refine_section → code_validate_length
  ↓
Variable Aggregator (拼接所有 sections)
  ↓
llm_polish_overall (整篇风格统一 + 标题优化)
  ↓
code_format_markdown
  ↓
End (output: {title, body_md, sections, token_cost})
```

**变量契约**：
- `extract_outline.sections` 是 array of `{title, brief, target_length}`
- Iteration item: 每个 section；子流程末端输出 `{title, content, status, error?}`
- 末端 Aggregator 聚合所有成功 section
- `End` 输出固定结构供业务系统消费

**关键点**：
- Iteration 子流程必须捕获单 section 失败，不拖垮整批
- 整篇 polish 节点限制在 max_tokens 内（超长则不 polish，保留分章节版本）

---

## 4. 模式 C：Agent 工具调用助手（Agent）

**场景**：内部数据查询助手，用户自然语言问，Agent 自主选 Tool 调用业务系统 API，综合回答。

```
Agent App
  Strategy: Function Calling
  Tools:
    - tool_query_order (Custom Tool, OpenAPI)
    - tool_query_inventory
    - tool_query_user_profile
    - tool_search_kb (内置 search / Workflow as Tool)
  System Prompt:
    - 角色定义
    - Tool 使用准则（何时调哪个）
    - 拿到结果后整合输出格式
    - 防循环：调过的 Tool 不重复，5 步内必须结束
  Max Steps: 5
```

**变量契约**：
- Agent 内部维护 tool_call → tool_response 链
- 每个 Tool 必须返回统一结构 `{success, data, error}`
- Agent 最终输出整合后的自然语言 + 数据来源标注

**关键点**：
- 每个 Tool 单独 debug 通过再加进 Agent
- system prompt 中给 1-2 个调用范例（few-shot）
- 监控同一 Tool 连续调用次数，超 3 次触发循环检测

---

## 5. 模式 D：批量处理（Workflow + Iteration）

**场景**：定时触发，批量处理 N 条数据（评论分类、文档摘要、数据清洗）。

```
Start (batch_size, source_filter)
  ↓
code_fetch_batch (从外部拉数据 → array of items)
  ↓
Iteration (over items)
  └─ 子流程:
       ↓
       llm_classify (轻量模型先筛)
       ↓
       IF-ELSE (按分类分流)
       ├─ 高价值 → llm_deep_analyze (贵模型 refine)
       └─ 低价值 → 标记跳过
       ↓
       code_format_record (统一输出结构)
  ↓
Variable Aggregator (合并)
  ↓
code_stats (汇总统计)
  ↓
tool_write_back (写回外部系统)
  ↓
End (processed_count, failed_count, summary)
```

**变量契约**：
- Iteration 输入 `items` (array)，输出每条 `{id, category, result, status, error?}`
- 末端聚合按 status 分组统计

**关键点**：
- Iteration 子流程末端必有 `status` 字段供聚合区分
- 贵模型只跑高价值条目，成本可控
- tool_write_back 加 idempotency（同一 batch_id 重跑不重复写）

---

## 6. 模式 E：多模态（图片输入）

**场景**：用户上传图片 + 文字问题，Vision LLM 理解 + 结构化输出。

```
Start (sys.query, sys.files)
  ↓
LLM Vision (system: 视觉理解角色；user: query + files)
  ↓
Parameter Extractor (从 LLM 文本输出抽 structured object)
  ↓
IF-ELSE (按 extracted.type 分流)
  ├─ 商品识别 → tool_query_product_db → llm_answer
  └─ 文档识别 → llm_summarize → Answer
  ↓
Answer
```

**关键点**：
- Vision 模型必须支持 multimodal input（GPT-4o / Claude / Gemini Vision / Qwen-VL，需 workspace 配置支持）
- Parameter Extractor 用 JSON schema 强约束
- 多文件场景注意 token 成本

---

## 7. 长对话上下文管理

**场景**：客服 / 教练对话，跨多轮维护用户状态。

**conversation 变量设计**：
- `user_profile` (object): 用户偏好、画像
- `conversation_stage` (string): 当前对话阶段（greeting / discovery / closing）
- `recent_topics` (array, 最多 5 项): 最近聊过的话题，用于 Classifier 上下文
- `summary` (string): 超过 N 轮后由 LLM 压缩的历史摘要

**压缩策略**：
- 每 5 轮触发一次 LLM 压缩节点：把最早的对话压缩进 `summary`，移出原始历史。
- system prompt 引用 `summary` + `recent_topics` 而非全量历史。

**关键点**：
- conversation 变量按 conversation_id 隔离；业务侧严格按 "一个用户一段对话 = 一个 conversation_id" 管理
- 压缩节点失败有 fallback：保留原始历史不压缩，下一轮再试

---

## 8. 子流程拆分

何时把一段链路拆成子 Workflow（用 Workflow as Tool 引用）？

- 链路超 15 个节点
- 同一段逻辑被多个应用复用
- 子段是独立产品域（如"订单查询子流程"被客服 + 主动通知 + Agent 共用）

**拆分原则**：
- 子 Workflow 输入输出 schema 明确（像 API）
- 子 Workflow 独立可测
- 父 Workflow 用 Tool 节点引用子 Workflow（需 Dify 版本支持 Workflow as Tool，需验证）

---

## 9. 反模式

- ❌ 一个 LLM 节点既分类又回答又格式化 → 拆三个节点
- ❌ Iteration 内引用外部 Start 变量没显式传入 → 显式传 Iteration input
- ❌ 多个 Knowledge 节点都连 LLM context 字段 → Variable Aggregator 合并后再连
- ❌ Code 节点 raise 异常 → 永远 try/except 返回结构化错误
- ❌ Tool 节点无超时 → 设 10-15s
- ❌ IF-ELSE 无 default 分支 → 必须有兜底
- ❌ Agent 无 max_steps → 必须 ≤ 5
- ❌ conversation 变量复用同 conversation_id 跨用户 → 必须隔离
- ❌ 节点命名 `LLM 1` / `Code 2` → 改业务语义名

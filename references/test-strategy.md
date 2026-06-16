# Dify 应用分层测试方法论

> **用途**：Dify goal「验证」字段必读。强制使用三层测试，禁止用 `workflow run 200 OK` 作为完成证据。
> **铁律**：单节点 debug ≠ preview 跑通 ≠ published API 端测；published API 端测才是业务证据。

---

## 1. 测试分层铁律

| 测试层 | 目标 | 是否依赖真实数据 | 能否证明"业务可用" |
|------|------|------|------|
| 单节点 debug | 验证每个节点配置正确、输入输出 schema 对得上 | 低，可用 sample input | 不能 |
| preview run | 验证端到端节点链路在编辑器中跑通、trace 无异常 | 中，可用代表性测试集 | 部分（preview 与 published 版本可能漂移）|
| published API 端测 | 验证真实输入到真实输出的完整链路 | 高，真实业务输入 | 可以 |

三条原则：

1. 单节点 debug 通过，只说明「该节点配置基本可用」。
2. preview run 通过，只说明「编辑器版本端到端通了」——**不等于 published API 端测通**（Dify 缓存 published 版本，preview/published 漂移是常见坑）。
3. published API 端测通过，才说明「这套 Dify 应用对业务真的可用」。

`workflow run 200 OK` 不算证据——返回 200 也可能：response 字段为空 / LLM 输出与 prompt 无关 / RAG 引用对不上 / 实际取了错误的变量 / Agent 死循环吃完 token。

---

## 2. 单节点 debug

每个关键节点单独跑：

- **LLM 节点**：sample query → 看输出是否在 max_tokens 内、是否符合期望结构、是否引用了正确的上游变量。
- **Knowledge Retrieval 节点**：sample query → 看 top_k chunks 是否相关、score 分布是否合理、metadata 过滤是否生效。
- **Code 节点**：sample input → 看 output 结构是否符合下游期望、异常是否被捕获返回结构化 error 而非 raise。
- **Tool 节点**：sample params → 看鉴权是否成功、返回结构是否被下游正确解析。
- **IF-ELSE / Classifier**：边界样本各一条 → 看是否走对分支。
- **Iteration 节点**：3 条样本（含 1 条故意失败的）→ 看聚合输出对得上、失败条目正确标记跳过。

通过标准：每个节点的 debug trace 无 error，output 字段非空且符合预期 schema。

---

## 3. preview run（编辑器端到端）

把节点链路接起来在 Dify Studio 里 preview run：

- 用 5 条代表性输入（含至少 1 条"知识库外"问题、1 条边界场景）。
- 看 trace：每个节点都执行了、变量在节点间正确传递、没有 "variable not found" warning。
- 看最终输出：业务字段非空、不出现 "As an AI..." 兜底语、引用片段确实来自知识库。
- 单轮成本（token + 时长）记录下来作为基线。

通过标准：5 条样本 trace 全绿、业务输出合理、单轮成本在预算内。

不算证据的情况：preview 跑通 ≠ published 跑通（DSL 改动后必须重新发布；之前发布的 API 还在用旧版本）。

---

## 4. published API 端测

发布到 production endpoint 后用 curl / Postman / 业务调用方真实调：

```bash
# Workflow / Agent 类
curl -X POST 'https://<dify-host>/v1/workflows/run' \
  -H 'Authorization: Bearer <APP_API_KEY>' \
  -H 'Content-Type: application/json' \
  -d '{"inputs": {"question": "..."}, "response_mode": "blocking", "user": "test-user-001"}'

# Chatflow / Chatbot 类
curl -X POST 'https://<dify-host>/v1/chat-messages' \
  -H 'Authorization: Bearer <APP_API_KEY>' \
  -H 'Content-Type: application/json' \
  -d '{"inputs": {}, "query": "...", "response_mode": "blocking", "user": "test-user-001", "conversation_id": ""}'
```

检查项：

- response status 200 + body 有真实业务字段（非空、非"我不知道"、非"As an AI"）。
- 对于 RAG：响应中 metadata.retriever_resources 引用的 chunk 在知识库中真实存在，内容与回答呼应。
- 对于 Agent：metadata.agent_thoughts 显示调用的 Tool 与返回结构合理，无循环。
- token 用量（usage.total_tokens）在预算内。
- 多用户隔离：两个不同 `user` 字段下的 conversation 变量互不污染。
- 异常路径：故意构造无法回答的问题，看是否走"暂无依据"分支而非编造。

通过标准：5-10 条真实业务输入全部满足上述检查项。

---

## 5. 常见证据混淆

- **❌ workflow run 200 → 算通过**：返回 200 不等于业务输出对。必须看 outputs 字段内容。
- **❌ preview 跑通就发布**：preview 用的是当前编辑态，published 用的是上次发布的快照——必须重新发布后再测。
- **❌ 单节点 debug 全绿就 ship**：节点间变量引用错误在单节点 debug 看不出来，必须 preview run。
- **❌ "LLM 输出看起来合理" → 算通过**：要看是否引用了真实知识库 chunk；幻觉输出也可能"看起来合理"。
- **❌ "Agent 给了答案" → 算通过**：要看是否调了 Tool；可能 Agent 直接编造而非真的查了系统。

---

## 6. 异常先于结论

Dify 实例 / 平台异常时，先修平台，再谈应用：

- 数据库连接断 / vector DB 异常 → 先恢复，否则 Knowledge 召回测试都不准。
- Model Provider 配置失效 → 先重配，否则 LLM 节点报错与应用 bug 区分不开。
- DSL 导入版本不兼容 → 先升级 Dify 实例或降级 DSL，否则一切测试无意义。

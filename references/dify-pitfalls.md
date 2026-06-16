# Dify 应用开发避坑清单

> 生成 Dify goal 时对照避坑，把高频坑预置进 constraints / iteration。每张卡片按「症状 → 检查项 → 标准做法」组织。

---

## 类别 1：变量引用与作用域

### 1.1 `{{#node_id.var#}}` 节点重命名后 stale

- **症状**：DSL 跑时报 "Variable not found" 或 LLM prompt 中变量位置为空。
- **检查项**：是否改过节点名称 / 删过节点后，下游 prompt / IF-ELSE / Code 仍引用旧 node_id。
- **标准做法**：节点重命名前，全 DSL 搜索 `{{#<old_id>.` 与 `{{#<old_name>.`，全部替换后再保存。复杂改动用 DSL YAML 导出 → 文本搜索替换 → 重新导入。

### 1.2 Iteration 内节点引用外部变量失败

- **症状**：Iteration 子流程节点引用外层 Start 变量 `{{#start.x#}}` 时取不到值或行为不一致。
- **检查项**：是否在 Iteration 内直接引用了外部节点变量；是否依赖隐式作用域穿透。
- **标准做法**：要在 Iteration 内用的外部变量，先在 Iteration **输入参数**里显式传入；子流程内只引 Iteration 暴露的 item 变量 + 显式传入的参数。

### 1.3 conversation 变量跨用户串扰

- **症状**：用户 A 看到了用户 B 的历史 / 偏好。
- **检查项**：API 调用是否每次传了不同的 `user` 字段；conversation 变量是否在多用户场景下没按 user_id 隔离。
- **标准做法**：所有 `/chat-messages` 调用必须传业务唯一 `user`（如业务系统的 user_id）。conversation 变量天然按 conversation_id 隔离，前提是不同用户用不同 conversation_id；切勿在多用户复用同一个 conversation_id。

### 1.4 context 变量被覆盖

- **症状**：链路里多个 Knowledge Retrieval 节点，LLM 实际只引用了其中一个的内容。
- **检查项**：是否多个 Knowledge 节点都试图通过 `context` 字段喂给 LLM；后接的覆盖了前接的。
- **标准做法**：多知识库合并用 Variable Aggregator 节点显式合并为同一字符串变量，LLM 的 context 字段绑定该聚合变量；或用一个 Knowledge 节点接多知识库。

---

## 类别 2：Iteration 节点

### 2.1 单条失败拖垮整批

- **症状**：批处理 100 条，第 7 条 LLM 超时报错 → 整个 Iteration 报错退出，前 6 条结果丢失。
- **检查项**：Iteration 子流程内是否对易错节点（LLM / Tool / Code）做了错误处理；是否启用了 "error handling = continue"（如有该开关）。
- **标准做法**：Iteration 子流程末端加 IF-ELSE / Code 节点，把节点失败包装成结构化 `{status: "failed", error: "..."}` 输出；末端聚合时按 status 区分成功/失败。Code 节点内必须 try/catch，不要 raise。

### 2.2 输出聚合丢字段

- **症状**：Iteration 输出数组里的 item 只有部分字段，下游 LLM 引用时 null。
- **检查项**：Iteration 的输出变量映射是否声明了所有需要的字段；子流程末端节点输出 schema 是否完整。
- **标准做法**：Iteration 输出变量显式声明所需字段（如 `output: object` 含 result/status/raw）；子流程末端输出统一结构。

### 2.3 并发上限触发频控/超时

- **症状**：批量 100+ 条触发模型供应商频控（OpenAI 429）/ Knowledge 召回排队 / Tool 第三方限流。
- **检查项**：Iteration 是否并发跑（Dify 部分版本支持并发参数；需验证）；下游服务的 QPS 上限。
- **标准做法**：批量场景前置 Code 节点分批；高 QPS Tool 必须有 retry + 指数退避；超大批量考虑外部调度（cron 触发分批 Workflow）。

---

## 类别 3：LLM 节点

### 3.1 max_tokens 截断导致 JSON 残缺

- **症状**：要 LLM 输出 JSON，结果尾部被截断，下游 Parameter Extractor / Code 解析失败。
- **检查项**：LLM 节点 `max_tokens` 是否够 / prompt 是否要求过长输出 / 是否启用流式但下游不处理。
- **标准做法**：JSON 输出场景 max_tokens 至少给 2-3 倍预估长度；用 Parameter Extractor 节点（带 JSON schema 约束）而非自己 Code 解析；prompt 末尾留 "若输出过长，输出最重要部分"。

### 3.2 prompt 引用变量为空

- **症状**：LLM 输出空泛 / 不相关 / "我没收到上下文"。
- **检查项**：prompt 中 `{{#xxx.var#}}` 是否拼写正确 / 上游节点该轮是否真的输出了该变量 / Knowledge context 是否为空但 prompt 仍引用。
- **标准做法**：所有动态变量在 prompt 中显式标注空时处理（如 "若以下背景为空则说明缺数据，请回答'暂无依据'"）；preview run 看 trace 确认变量值。

### 3.3 流式与阻塞混用

- **症状**：Chatflow 应用前端等很久才出字 / API 客户端拿到的 response 不完整。
- **检查项**：API 调用 `response_mode` 是 `streaming` 还是 `blocking`；客户端是否正确处理 SSE。
- **标准做法**：用户感知场景用 `streaming` + 前端 SSE 渲染；后端集成场景用 `blocking`；不要混。

### 3.4 模型供应商未配置 / key 失效

- **症状**：节点报 "Model provider not configured" 或 "Authentication failed"。
- **检查项**：workspace 是否配了对应 provider；key 是否在 quota 内 / 是否过期；模型版本是否仍可用（如 OpenAI deprecate）。
- **标准做法**：workspace level 配主 + 备 provider；LLM 节点设 fallback model；监控配额。

---

## 类别 4：Knowledge Retrieval

### 4.1 score_threshold 设错召不到内容

- **症状**：明明知识库里有，召回结果为空。
- **检查项**：score_threshold 是否设太高（如 0.8）；embedding 模型是否换了但阈值没重新校准；query 太短/太宽泛。
- **标准做法**：起步 score_threshold 设 0.3-0.5；切换 embedding 模型必须重新校准（不同模型分数尺度不同）；query 过短场景前置 LLM 改写。

### 4.2 top_k 太小漏关键 chunk

- **症状**：召回了 3 个 chunk 但相关性最高的在第 5 位，回答不准。
- **检查项**：top_k 是否 ≤ 3；是否启用了 rerank 但未配置。
- **标准做法**：top_k 起步 5-10 + 启用 rerank 模型挑前 3；不要依赖单一 embedding 排序。

### 4.3 metadata 过滤失效

- **症状**：要求按 doc_type=manual 过滤，结果包含其他类型。
- **检查项**：知识库 chunk 是否真的有该 metadata；过滤语法是否正确（Dify 版本差异，需验证）；metadata 是否在索引时丢失。
- **标准做法**：metadata 设计阶段 lock-in；过滤前用知识库 UI 检查 chunk 是否带该字段；不确定就用单独的知识库而非 metadata 过滤。

### 4.4 多知识库混排

- **症状**：高优先级知识库（如官方手册）的 chunk 被低优先级（如社区 FAQ）压过。
- **检查项**：是否多个知识库混排，权重未配置。
- **标准做法**：高优先级单独知识库 + 启用 rerank；或两个 Knowledge 节点分别查 → Variable Aggregator 合并 → prompt 中说明优先级。

---

## 类别 5：Tool 节点

### 5.1 Custom Tool OpenAPI schema 错

- **症状**：Agent 调 Tool 报 "schema validation error" 或 LLM 无法选择该 Tool。
- **检查项**：OpenAPI YAML/JSON 是否合法；operationId / description 是否清晰；参数类型是否对。
- **标准做法**：用 OpenAPI 官方校验器先过；description 写清楚 Tool 用途（LLM 靠这个判断何时调）；参数加 enum / example 帮助 LLM。

### 5.2 鉴权头丢失或泄漏

- **症状**：Tool 调用 401 / 鉴权 token 在 prompt 中被 LLM "看到"。
- **检查项**：鉴权是否走 Dify Custom Tool 的 "Authorization" 配置而非塞 prompt；token 是否硬编码。
- **标准做法**：鉴权一律走 Custom Tool 凭证配置（API Key / Bearer / Basic），不写进 prompt 也不写进 OpenAPI schema 的 example。

### 5.3 Tool 超时无 fallback

- **症状**：Tool 慢调用拖垮整个对话响应；用户等 30s+。
- **检查项**：Tool 节点有无超时配置；超时后行为。
- **标准做法**：Tool 超时设 10-15s；超时返回结构化错误让 Agent 走 fallback；长任务用异步 + 轮询模式（Tool 返回 task_id，下次询问再查状态）。

### 5.4 Tool 返回结构破坏下游

- **症状**：Tool 返回非预期结构（如错误时返回 string，正常返回 object），下游 Code/LLM 解析报错。
- **检查项**：Tool 是否统一返回结构（如 `{success, data, error}`）。
- **标准做法**：Custom Tool 始终包一层统一返回结构；Code 节点严格按该结构解析。

---

## 类别 6：IF-ELSE / Question Classifier

### 6.1 分类边界模糊

- **症状**：Classifier 把 "我的订单还没到" 分到 "产品咨询" 而非 "售后"。
- **检查项**：每个分类的 description 是否清晰、互斥；是否给了 few-shot 例子。
- **标准做法**：每个分类 description 写 1-2 句典型场景 + 2-3 个例子；测试集覆盖边界样本；准确率低时换更强模型或加 Parameter Extractor 显式抽取意图。

### 6.2 回退分支缺失

- **症状**：用户问了一个不在任何分类里的问题，Workflow 停在 Classifier 节点。
- **检查项**：Classifier 是否有 "其他/默认" 分支。
- **标准做法**：始终配一个兜底分支接通用 LLM 回答 / 引导用户找人工。

### 6.3 IF-ELSE 条件类型不匹配

- **症状**：条件 `confidence > 0.8` 但实际不触发；变量是 string 而非 number。
- **检查项**：上游变量的实际类型 vs 条件期望的类型。
- **标准做法**：preview run 看 trace 中变量实际类型；用 Code 节点显式 cast；string 比较用 `equals` / `contains`，数值比较确保两边都是 number。

---

## 类别 7：Code 节点沙箱

### 7.1 依赖库受限

- **症状**：`import requests` / `import pandas` 报 ModuleNotFoundError。
- **检查项**：Dify Code 节点沙箱默认只允许部分标准库；具体白名单需查 Dify 文档版本（需验证）。
- **标准做法**：Code 节点只做数据形状变换 / JSON 解析 / 字符串处理；HTTP 调用走 HTTP Request 节点 / Tool 节点；复杂依赖前置到外部服务。

### 7.2 超时

- **症状**：Code 节点跑 30s+ 报超时。
- **检查项**：Code 是否做了重计算 / 大数据处理。
- **标准做法**：Code 限制在毫秒级；大计算外置；批量场景用 Iteration 拆分。

### 7.3 raise 替代 return

- **症状**：Code 抛异常导致整个 Workflow 失败而非走 error 分支。
- **检查项**：是否用 try/except 包裹 + 返回结构化错误。
- **标准做法**：所有 Code 节点统一：`try: ... except Exception as e: return {"status": "error", "message": str(e)}`，下游用 IF-ELSE 看 status 分流。

---

## 类别 8：DSL 导入导出

### 8.1 版本不兼容

- **症状**：从 Dify v0.x 导出的 DSL 导入到 v0.y 报 schema 错误。
- **检查项**：导出的 DSL 顶部 version 字段；目标实例 Dify 版本。
- **标准做法**：跨版本迁移先升级源实例到目标版本；或手工调整 DSL 顶部字段；不确定就在目标实例新建 + 手工搬节点。

### 8.2 依赖 Tool / Knowledge 未配置

- **症状**：导入后 Tool 节点报 "Tool not found"，Knowledge 节点报 "Dataset not found"。
- **检查项**：目标 workspace 是否配了对应 Custom Tool / 知识库。
- **标准做法**：DSL 导入清单需配套：先建 Knowledge + 灌数据 → 建 Custom Tool → 再导入 App DSL。

### 8.3 节点 ID 在导入后变化

- **症状**：自动化脚本依赖固定 node_id 引用，导入后引用全部失效。
- **检查项**：是否依赖外部脚本通过固定 ID 操作；导入是否重新分配了 ID。
- **标准做法**：外部脚本通过节点 name / type 查找而非固定 ID；或用 Console API 程序化建 App 保证 ID 可控（需验证）。

---

## 类别 9：发布与 API

### 9.1 发布版本与 preview 漂移

- **症状**：preview 跑通了，但生产 API 调用结果还是旧逻辑。
- **检查项**：是否点了 "Publish" 按钮；published version 是否是最新。
- **标准做法**：DSL 改动 → preview 跑通 → 显式点 Publish → 用 API 重测；CI/CD 场景用 Console API 自动发布（需验证版本支持）。

### 9.2 API key 管理混乱

- **症状**：多个 App 共用一个 key / key 泄漏后无法定位影响范围。
- **检查项**：每个 App 是否独立 key；key 是否进了 git。
- **标准做法**：每个 App 一个 key；key 走环境变量 / Secret Manager；定期 rotate。

### 9.3 conversation_id 复用污染历史

- **症状**：同一 conversation_id 跨场景复用，历史污染影响 LLM 回答。
- **检查项**：是否每个独立对话用了新的 conversation_id（首次传空 string，后续传 API 返回的 id）。
- **标准做法**：业务侧严格按"一个对话一个 conversation_id"管理；调试场景用 reset 接口或新开 conversation。

---

## 类别 10：成本控制

### 10.1 token 失控

- **症状**：单轮成本远超预算；月度账单暴涨。
- **检查项**：LLM 节点 max_tokens 是否设了上限；context 是否过长（Knowledge 召回太多 chunk）；conversation 历史是否一直累加。
- **标准做法**：每个 LLM 节点显式 max_tokens；Knowledge 用 rerank + top_k 控制；长对话定期压缩历史；workspace level 配 token 用量监控告警。

### 10.2 Iteration 放大成本

- **症状**：批量 1000 条每条都跑 LLM → 单跑 ¥X，1000 跑 ¥1000X。
- **检查项**：Iteration 内是否调了昂贵模型；是否可用便宜模型先筛后用贵模型 refine。
- **标准做法**：Iteration 内默认用便宜模型；Iteration 前置 Code/Classifier 过滤；大批量预估成本写进 goal 的成本上限。

### 10.3 Agent 工具死循环

- **症状**：Agent 反复调同一 Tool，token 烧到上限。
- **检查项**：Agent max steps 是否设了；Tool description 是否引导 LLM "拿到结果后停"。
- **标准做法**：Agent max steps ≤ 5；prompt 注明"调用 Tool 拿到结果后直接整合回复用户，不重复调用"；监控同一 Tool 连续调用次数，超 3 次强制结束。

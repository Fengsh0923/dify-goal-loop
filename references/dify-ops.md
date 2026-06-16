# Dify 应用运维参考

> 用途：Dify 应用 / 实例运维场景的参考（API key 管理、DSL 部署、版本切换、观测）。
> 生成 goal 时若涉及运维变更，应在 pause 条件预置人工确认点（备份完成 / 变更后验证）。

---

## 占位符约定

| 占位符 | 含义 |
|---|---|
| `${DIFY_HOST}` | Dify 实例 base url |
| `${APP_API_KEY}` | App 的 API key |
| `${CONSOLE_TOKEN}` | Console API 的登录 token（区别于 App key） |
| `${WORKSPACE_ID}` | workspace ID |
| `${APP_ID}` | App ID |
| `${KNOWLEDGE_ID}` | 知识库 ID |
| `${MODEL_PROVIDER}` | 模型供应商 |

goal 中所有上述字段用占位符，绝不写真实值。

---

## 1. API key 管理

### 1.1 App API key（用于业务调用）

每个 App 在 Dify Studio 的 "API Access" tab 生成。用法：

```bash
# Workflow / Agent
curl -X POST '${DIFY_HOST}/v1/workflows/run' \
  -H 'Authorization: Bearer ${APP_API_KEY}' \
  -H 'Content-Type: application/json' \
  -d '{...}'

# Chatflow / Chatbot
curl -X POST '${DIFY_HOST}/v1/chat-messages' \
  -H 'Authorization: Bearer ${APP_API_KEY}' \
  -H 'Content-Type: application/json' \
  -d '{...}'
```

规则：
- 一应用一 key；不要跨应用复用。
- key 进环境变量 / Secret Manager，不进 git。
- 定期 rotate（建议季度）。
- 怀疑泄漏立即 revoke + 生成新 key。

### 1.2 Console API token（管理类，需验证版本支持）

用于程序化建/改 App、知识库、Tool 等。需要登录后的 user token，非 App key。

```bash
# 登录拿 token
curl -X POST '${DIFY_HOST}/console/api/login' \
  -d '{"email": "...", "password": "..."}'
# → 拿 access_token
```

用 token 调 Console API 路径 `/console/api/...`，header `Authorization: Bearer <token>`。

注意：Console API 接口非公开 SDK 等级稳定，跨 Dify 版本可能变；自动化脚本必须锁定 Dify 版本测试。

### 1.3 Model Provider key

workspace 级配置（Settings → Model Provider）。最佳实践：
- 配主 + 备 provider（主 OpenAI，备国产 / Anthropic）。
- 不同 provider key 单独管理；任一失效不连坐。
- 配置变更后 sanity check：跑一个最小 LLM 节点确认可用。

---

## 2. DSL 导入 / 导出

### 2.1 手工

Dify Studio → App → 右上角菜单 → Export DSL → 得到 YAML 文件。
导入：Studio → Create App → Import from DSL → 上传。

### 2.2 自动化（CI/CD，需验证 Console API 支持）

```bash
# 导出
curl '${DIFY_HOST}/console/api/apps/${APP_ID}/export' \
  -H 'Authorization: Bearer ${CONSOLE_TOKEN}' \
  > app.yaml

# 导入到新 workspace
curl -X POST '${DIFY_HOST}/console/api/apps/import' \
  -H 'Authorization: Bearer ${CONSOLE_TOKEN}' \
  -F 'file=@app.yaml'
```

### 2.3 跨实例迁移清单

迁移前确认：
1. 源/目标 Dify 版本一致（不一致先升级或锁版本）
2. 目标 workspace 已配同名 Model Provider
3. 依赖 Knowledge 已建好 + 灌完数据
4. 依赖 Custom Tool 已配
5. 依赖外部 API（HTTP Request 节点）目标网络可达

迁移后必做：
1. 单节点 debug 每个 Knowledge / Tool / LLM 节点
2. preview run 跑 3 条样本
3. 发布到 production
4. published API curl 端测

---

## 3. 版本切换 / 回滚

Dify App 有 published version 概念（部分版本支持版本历史，需验证）。

### 3.1 发布

Studio → 顶部 "Publish" 按钮 → 当前编辑态变成 published；API 立即用新版本。

### 3.2 回滚

如 Dify 版本支持版本历史：Studio → Publish History → 选历史版本 → Restore。
如不支持：必须从 git 维护的 DSL 历史导入（强制要求 DSL 进 git）。

**强制规则**：所有 App DSL 都进 git；每次发布前 commit DSL + tag。

---

## 4. Knowledge 运维

### 4.1 新增文档

Studio → Knowledge → 选库 → Add Documents → 上传 / 同步。
处理状态：indexing → completed；indexing 失败需查文档格式 / token 上限。

### 4.2 重建索引（切换 embedding 模型）

切换 embedding 必须重建索引：
1. 备份原知识库（导出文档清单 + metadata）
2. 新建库（用新 embedding 模型）
3. 重新灌数据
4. 重新校准 score_threshold
5. 所有依赖该库的 App 切到新库 + 重测

不要直接改原库的 embedding 配置（部分版本不支持热切，可能数据丢失，需验证）。

### 4.3 删除文档

删了之后所有引用该 chunk 的 conversation 历史中的 citation 会指空。

---

## 5. 观测

### 5.1 内置 trace

每次 API 调用在 Studio → App → Logs 可看完整 trace（每节点输入输出 + token + 时长）。

### 5.2 外置（生产推荐）

接入：
- **Langfuse / Langsmith**：trace 落到独立平台，长期保留、分析。
- **自建 Prometheus + Loki/ELK**：metrics + logs；适合大规模生产。
- **API gateway 日志**：所有 `/v1/workflows/run` / `/v1/chat-messages` 调用记录用量、错误率。

关键指标：
- 调用量 QPS / RPM
- 单次 token 用量 p50/p95
- 失败率（按错误类型分）
- 单次时延 p50/p95
- conversation 数（Chatflow 类）

### 5.3 告警

- LLM provider 错误率 > 5% / 分钟 → 告警
- token 用量超日预算 80% → 告警
- 单次时延 > 30s → 告警
- API key 接近 quota → 告警

---

## 6. 备份与灾备

### 6.1 自建 Dify

- PostgreSQL：每日全量备份 + WAL 持续归档
- vector DB（Weaviate/Qdrant/Milvus）：定期 snapshot
- 上传的 Knowledge 原始文档：对象存储备份

### 6.2 Dify Cloud

- 依赖官方备份；用户侧最少需保留：所有 App DSL（git）+ Knowledge 原始文档（本地）+ Custom Tool 配置（git）

---

## 7. 常见运维任务对应 goal 中的 pause

| 任务 | 风险 | goal 中处理 |
|---|---|---|
| 升级 Dify 版本 | 不可逆 + 可能 App 不兼容 | pause + 备份 + 灰度 |
| 切换 embedding 模型 | 知识库需重建 | pause + 新建库迁移 |
| 切换 Model Provider | 模型行为可能变 | pause + 离线 A/B |
| 发布到生产 | 用户立即受影响 | pause + 用户确认 |
| 删除 App / Knowledge | 不可逆 | pause + 备份 DSL/文档 |
| 改 workspace 计费 / 成员 | 影响所有应用 | pause + 人工 |

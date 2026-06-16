# Environment Context for Dify Goals

## 用途

生成 Dify goal 的「环境上下文」字段时参考本文档。区分 Dify Cloud 与自建 Dify 两类部署环境，以及各自的接入方式差异，使 goal 中声明的环境信息通用、可移植、不绑定具体品牌或私有实例。

---

## 1. 两类部署环境

Dify 实例只有两种物理落点，goal 中必须二选一声明：

| 类别 | 含义 | 标识词 |
|---|---|---|
| **Dify Cloud（SaaS）** | 使用 dify.ai 官方托管服务，按 workspace 计费，模型供应商可用官方代付或自配 key。无 OS 级访问。 | `dify-cloud` |
| **自建 Dify（Self-Hosted）** | 自己部署的 Dify 实例（Docker Compose / k8s / 源码）。操作者有完整 OS / DB / vector DB 控制权。 | `dify-self-hosted` |

自建可再细分：

- `self-hosted-docker-compose`：官方推荐的开发/小规模生产部署，单机 Compose。
- `self-hosted-k8s`：k8s 部署，生产规模。
- `self-hosted-source`：源码运行，开发场景。

---

## 2. 接入方式

### 2.1 Dify Cloud

- 入口域名：`https://api.dify.ai` 或 workspace 自定义子域。
- 鉴权：每个 App 一个独立 `APP_API_KEY`，header `Authorization: Bearer <key>`。
- DSL 导入/导出：通过 Studio Web UI；自动化场景用 console API（需 user token，非 app key）。
- 模型 Provider：可用 Dify 代付（按 token 计费）或自配（用户自己的 OpenAI/Anthropic/etc key）。

### 2.2 自建 Dify

- 入口域名：取决于部署，常见 `http://localhost:80`（开发）或 `https://dify.<company>.com`（生产）。
- 鉴权：同样是 App API key + Authorization header；console API 需登录后的 user token。
- DSL 导入/导出：Studio Web UI 或直接操作 PostgreSQL `apps` 表（不推荐，容易破坏一致性）。
- 模型 Provider：必须自配（Dify 不代付）；可接 OpenAI、Anthropic、Google、本地 Ollama / Xinference、国产模型（通义/文心/智谱/DeepSeek/Moonshot）、或自建网关（one-api / litellm）。
- vector DB：Compose 默认 Weaviate；生产可换 Qdrant / Milvus / pgvector。
- 监控：Compose 默认无；生产建议接 Langfuse / Langsmith / 自建 Prometheus + ELK。

---

## 3. 环境差异对 goal 的影响

| 维度 | Cloud | Self-Hosted | goal 写法 |
|---|---|---|---|
| 模型 key 来源 | Dify 代付或自配 | 必须自配 | 「使用 workspace 已配置的 OpenAI provider」 |
| 数据合规 | 数据出境 | 可控 | 「Knowledge 中不含 PII / 合规字段」|
| 自定义 Tool 调用网络 | 走 Dify 出口 IP | 走自有出口 | 「Tool 目标可被实例网络访问」 |
| vector DB 性能调优 | 不可控 | 可控（Qdrant 调 HNSW 参数等） | self-hosted 才允许「调 vector DB 索引参数」 |
| Console API（管理类） | 受限于 SaaS 规则 | 完整可用 | 自动化 DSL 部署优先 self-hosted |
| 升级节奏 | Dify 推 | 自定 | self-hosted goal 加「锁定 Dify 版本 vX.Y」|

---

## 4. 占位符约定

goal 中环境相关字段统一用以下占位符，避免泄露实例信息：

| 占位符 | 含义 |
|---|---|
| `${DIFY_HOST}` | Dify 实例 base url（如 `https://api.dify.ai` 或 `https://dify.<company>.com`） |
| `${APP_API_KEY}` | 目标 App 的 API key |
| `${WORKSPACE_ID}` | workspace ID（console API 需要） |
| `${KNOWLEDGE_ID}` | 目标知识库 ID |
| `${MODEL_PROVIDER}` | 模型供应商标识（如 `openai` / `anthropic` / `tongyi`） |
| `${MODEL_NAME}` | 具体模型名（如 `gpt-4o-mini` / `claude-haiku-4-5`） |

goal 中**绝不直接写**真实 host、key、模型 key——所有敏感配置走 Dify Credentials / 环境变量。

---

## 5. 风险与暂停点

- **Cloud → 真实生产 key**：付费 token 烧速可能很快，goal 中必须有「单轮 / 单日预算上限 + 触发上限自动停」。
- **Self-hosted → 升级 Dify 版本**：DSL schema 可能变化，已有 App 可能不兼容；属于红线，goal 中 pause。
- **Self-hosted → 切换 vector DB**：Knowledge 需重新索引，召回阈值需重新校准；属于红线。
- **任意环境 → 共享知识库改 chunk 配置**：影响所有用该 KB 的 App；goal 中 pause。

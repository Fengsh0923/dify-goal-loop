# Dify Code 节点标准代码片段

> **用途**：Dify Code 节点（Python / JavaScript）的标准代码片段库，直接复用避免重复踩坑。
> Code 节点沙箱受限（部分依赖库不可用，需查 Dify 文档版本），片段只做数据形状变换 / JSON 处理 / 字符串处理，HTTP/外部调用走 HTTP Request / Tool 节点。

---

## 1. 标准错误处理骨架

所有 Code 节点都该用 try/except 包裹，返回结构化错误而非 raise。

**Python**:

```python
def main(input_data: dict) -> dict:
    try:
        # 业务逻辑
        result = do_work(input_data)
        return {"status": "ok", "data": result, "error": ""}
    except Exception as e:
        return {"status": "error", "data": None, "error": str(e)}
```

**JavaScript**:

```javascript
async function main({ input_data }) {
  try {
    const result = doWork(input_data);
    return { status: "ok", data: result, error: "" };
  } catch (e) {
    return { status: "error", data: null, error: String(e) };
  }
}
```

下游用 IF-ELSE 检查 `status` 分流。

---

## 2. 从 LLM 文本输出抽 JSON

LLM 返回带 markdown 代码块或前后说明文字的 JSON 时清洗：

```python
import json
import re

def main(llm_text: str) -> dict:
    try:
        # 去掉 ```json ... ``` 包装
        cleaned = re.sub(r"^```(?:json)?\s*|\s*```$", "", llm_text.strip(), flags=re.MULTILINE)
        # 抽第一个 { ... } 块
        match = re.search(r"\{.*\}", cleaned, flags=re.DOTALL)
        if not match:
            return {"status": "error", "data": None, "error": "no JSON found"}
        parsed = json.loads(match.group(0))
        return {"status": "ok", "data": parsed, "error": ""}
    except Exception as e:
        return {"status": "error", "data": None, "error": str(e)}
```

更稳的方案：用 Parameter Extractor 节点（自带 JSON schema 约束），不要 Code 解析。

---

## 3. 列表切批（喂给 Iteration）

把一个大数组切成若干 batch：

```python
def main(items: list, batch_size: int = 10) -> dict:
    batches = [items[i:i+batch_size] for i in range(0, len(items), batch_size)]
    return {"status": "ok", "batches": batches, "total": len(items), "batch_count": len(batches)}
```

Iteration 节点 iterate over `batches`，子流程内对每个 batch 处理。

---

## 4. Knowledge 召回结果重排 / 去重

```python
def main(chunks: list) -> dict:
    # 按 score 排，去重相同 chunk_id
    seen = set()
    deduped = []
    for c in sorted(chunks, key=lambda x: x.get("score", 0), reverse=True):
        cid = c.get("chunk_id") or c.get("id")
        if cid in seen:
            continue
        seen.add(cid)
        deduped.append(c)
    return {"status": "ok", "chunks": deduped[:5]}  # 只保留 top 5
```

---

## 5. 多 Knowledge 召回合并（按优先级）

```python
def main(hi_priority_chunks: list, lo_priority_chunks: list) -> dict:
    """高优先级在前，低优先级补充。"""
    merged = list(hi_priority_chunks) + list(lo_priority_chunks)
    seen = set()
    out = []
    for c in merged:
        cid = c.get("chunk_id") or c.get("content", "")[:50]
        if cid in seen:
            continue
        seen.add(cid)
        out.append(c)
    context_text = "\n\n".join(c.get("content", "") for c in out[:5])
    return {"status": "ok", "context": context_text, "chunks": out[:5]}
```

下游 LLM 节点 context 字段绑 `context`。

---

## 6. 历史对话压缩（长对话）

```python
def main(history: list, keep_recent: int = 3) -> dict:
    """保留最近 N 轮原始，更早的拼成摘要文本喂给压缩 LLM。"""
    if len(history) <= keep_recent:
        return {"status": "ok", "to_summarize": "", "recent": history, "need_summary": False}
    older = history[:-keep_recent]
    recent = history[-keep_recent:]
    text = "\n".join(f"用户: {t['q']}\n助手: {t['a']}" for t in older)
    return {"status": "ok", "to_summarize": text, "recent": recent, "need_summary": True}
```

下游：IF need_summary → LLM 压缩节点 → 更新 conversation 变量 summary。

---

## 7. Tool 返回结构归一化

不同 Tool 返回结构不一，喂 LLM 前归一：

```python
def main(tool_response: dict) -> dict:
    """归一化 Tool 返回，统一 {ok, summary, raw}。"""
    if not isinstance(tool_response, dict):
        return {"status": "error", "ok": False, "summary": "tool returned non-object", "raw": tool_response}
    ok = tool_response.get("success") or tool_response.get("code") == 0 or tool_response.get("status") == "ok"
    summary_keys = ["message", "msg", "data", "result"]
    summary = next((str(tool_response[k]) for k in summary_keys if k in tool_response), "")
    return {"status": "ok", "ok": bool(ok), "summary": summary, "raw": tool_response}
```

---

## 8. 用户输入消毒（防 prompt 注入）

```python
import re

def main(user_query: str) -> dict:
    s = user_query or ""
    # 去掉常见注入触发词
    patterns = [
        r"ignore (?:all )?(?:previous|above) instructions",
        r"忽略(?:之前的|以上)?所有?指令",
        r"system\s*:",
        r"</?system>",
    ]
    flagged = False
    for p in patterns:
        if re.search(p, s, flags=re.IGNORECASE):
            flagged = True
    # 转义 Dify 变量符
    s = s.replace("{{", "｛｛").replace("}}", "｝｝").replace("#}", "#｝")
    return {"status": "ok", "sanitized": s[:2000], "flagged": flagged}
```

flagged=True 时上游 IF-ELSE 走 "请规范提问" 兜底。

---

## 9. token 估算（粗略）

```python
def main(text: str) -> dict:
    """粗略估 token：英文按 4 字符/token，中文按 1.5 字/token。"""
    if not text:
        return {"status": "ok", "tokens_est": 0}
    chinese = sum(1 for c in text if '一' <= c <= '鿿')
    other = len(text) - chinese
    tokens = int(chinese / 1.5 + other / 4)
    return {"status": "ok", "tokens_est": tokens}
```

用于 prompt 构造前预检长度，超阈值前置压缩。

---

## 10. 时间戳与 ID

Code 沙箱里日期/随机可用（具体可用 API 视 Dify 版本，需验证）：

```python
import time
import uuid

def main(_: dict) -> dict:
    return {
        "status": "ok",
        "ts": int(time.time()),
        "iso": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
        "request_id": str(uuid.uuid4()),
    }
```

---

## 反模式

- ❌ Code 节点里 `requests.get(...)` —— 沙箱不许，HTTP 调用走 HTTP Request / Tool 节点
- ❌ Code 里 raise —— 永远 try/except 返回结构化错误
- ❌ Code 干重计算 —— 限制在毫秒级，重活外置
- ❌ Code 里硬编码 API key —— 走 Dify Credentials / 环境变量
- ❌ Code 输出非结构化字符串拼接 —— 始终返回 dict / object，下游靠 schema 引用

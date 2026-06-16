---
name: dify-goal-loop
description: Generate copy-ready /goal commands that drive an agent through the full build→validate→publish→layered-test→iterate loop for Dify applications (Chatflow / Workflow / Agent / Chatbot). Use when the user wants to build, modify, debug, or test a Dify app; needs a goal instruction or spec for Dify development; designs Dify node pipelines (LLM / Knowledge / Tool / IF-ELSE / Iteration / Code / Parameter Extractor); wants an automated dev-test closed loop; or asks for Dify app requirements, milestones, or acceptance criteria. Outputs a nine-element goal (outcome with node pipeline, variable contract, error handling, verification, constraints, boundaries, iteration, completion, pause) via a short alignment interview first. Chinese triggers: 搭建、修改、调试、测试 Dify 应用 / Chatflow / Workflow / Agent；生成 Dify goal 指令、目标指令；设计 Dify 节点链路与变量引用；Dify 开发与测试闭环；Dify 应用需求、里程碑、验收标准；RAG 应用、知识库问答、智能客服。
license: MIT
---

# Dify Goal Loop

Turn a Dify application need into a copy-ready `/goal` that drives an agent through a full closed loop: build → validate → publish → layered test → iterate.

This skill only generates the goal. It does not build, publish, or run the Dify app itself.

## Operating Mode

Dify applications are complex (four app types, ten+ node types, variable scoping, knowledge retrieval, tool integration). **Align with the user first via a short interview, then generate** — do not emit a goal from a single vague line (unless the user already states app type, node pipeline, and deliverable clearly).

Defaults:
- The user wants a paste-ready `/goal`, not a generic prompt.
- Keep the command prefix as `/goal` (not `/目标`).
- The first goal block must be the best recommended executable version, never a half-filled template — users copy the first block.
- For Chinese users: output the Chinese recommended version first, then an English-compatible mirror.
- Interview with numbered choices plus open questions. Never make the user fill out a long form.
- Ask only when the answer changes cost, risk, or direction. Auto-fill everything that has a standard Dify best practice (variable contract, error handling, Dify red-lines) — do not ask about those.
- Every Dify goal must separate single-node debug from end-to-end run testing. `workflow run 200 OK` is not proof the app works for the business.
- Generic categories only — never hardcode a specific vendor, brand, or the user's private project details.

## Workflow

1. Classify the task: build new app / modify existing / debug a failure / test & verify.
2. Run the alignment interview (see `references/interview-checklist.md`). Four layers:
   - Goal & deliverable — what problem, what final artifact, what end user.
   - App type & node pipeline — Chatflow / Workflow / Agent / Chatbot + input → processing → output.
   - Selection (generic categories) — model provider / knowledge source / tool integration / deployment.
   - Red lines — what must not be touched (cost ceiling / production data / publish to production).
3. Generate the nine-element goal (see `references/dify-9-elements.md` and `references/goal-command-playbook.md`).
4. Let the user confirm or adjust by replying with numbered choices (e.g. `按默认` or `1A 2C`).
5. Check the goal against `references/dify-pitfalls.md` so known traps are pre-empted.
6. For file deliverables, run `python3 scripts/lint_goal_command.py <file>` before calling the goal done.

## Output Contract

Nine elements (qiaomu seven + variable-contract + error-handling). See `references/dify-9-elements.md` for full detail.

```text
推荐执行版（中文，可直接复制）

/goal [Outcome: app type + node pipeline 输入→处理→输出 + deliverable].
变量契约：[node-to-node variable references {{#node_id.var#}} + key input/output vars + scope rules (Iteration 内外作用域, conversation 变量)].
错误处理：[failure strategy for key nodes: node-level retry / fallback LLM / IF-ELSE exception branch / Iteration 单条失败不拖整批].
验证：[single-node debug → workflow run (preview) → published API curl test (real input/output, workflow run success does not count)].
约束：[Dify red lines: no hardcoded API keys / no prompt injection vulnerability / token budget ceiling / RAG must cite source / no fabrication when retrieval fails].
边界：[only the target Dify app, no other apps / knowledge bases / tools].
迭代策略：[single-node debug first; small sample then scale; after DSL change re-import + re-publish; switch evidence after 2 consecutive same-error failures; max 3 rounds].
完成条件：[end-to-end API test passes + business outputs have real values + token cost within budget + RAG citations grounded].
暂停条件：[real production API keys / publish to production / paid model with no budget cap / real user data / instance anomaly].

默认选择理由：[one sentence].

可选调整
1. [dimension]: A (default) / B / C

你可以直接回复：按默认，或类似 1A 2C.

Goal Draft (English-compatible)
[faithful English mirror with the same nine elements]
```

## Quality Bar

A strong Dify goal:
- Outcome states the app type, the node pipeline (input → process → output), and the deliverable.
- Variable contract covers node-to-node `{{#node_id.var#}}` references, scope rules, and key fields.
- Error handling covers failure fallback for fragile nodes (LLM timeout, Tool 4xx/5xx, Knowledge empty result, Iteration single-item failure).
- Verification separates single-node debug from end-to-end run, with real business evidence.
- Constraints include Dify red lines (no hardcoded keys, no prompt injection, token budget, RAG grounding).
- Pause conditions cover real production keys, publish to production, paid models without budget cap, and real user data.

Reject or revise a goal that:
- Outcome says only "build a Dify app" with no app-type and no pipeline.
- Verification says only "test passes" with no layering.
- Missing variable contract or error handling.
- Uses `workflow run 200 OK` as completion proof.
- Hardcodes a specific vendor or brand instead of a generic category.

## Reference Files

- `references/goal-command-playbook.md` — nine-element template, Dify examples, anti-patterns.
- `references/interview-checklist.md` — the four-layer Dify alignment interview.
- `references/dify-9-elements.md` — full detail on each of the nine elements (incl. variable contract and error handling).
- `references/default-goal-strategy.md` — Dify defaults, risk classification, vague-word translation.
- `references/dify-pitfalls.md` — high-frequency Dify traps to pre-empt (load when building/debugging).
- `references/dify-design-patterns.md` — node naming, variable scoping, pipeline patterns (RAG, Agent, Iteration).
- `references/dify-best-practices.md` — app-type selection, prompt engineering, knowledge configuration, cost control.
- `references/dify-code-snippets.md` — common Code-node Python/JS snippets for Dify (parameter extraction, JSON shaping, RAG post-processing).
- `references/dify-ops.md` — API key management, DSL import/export, version switching, observability.
- `references/test-strategy.md` — layered testing methodology (single-node debug vs end-to-end).
- `references/env-context.md` — self-hosted vs cloud Dify context.

## Scripts

- `scripts/lint_goal_command.py` — checks the `/goal` has all nine elements, no placeholders, and flags Dify-dangerous phrasing (e.g. "直接发布到生产", "硬编码 API key", "无 token 上限").

---

Forked from `buluslan/n8n-goal-loop`, which forks `qiaomu-goal-meta-skill` by 向阳乔木 (https://github.com/joeseesun). Adapted for Dify application development (Chatflow / Workflow / Agent / Chatbot) with an alignment-first flow and nine-element structure. MIT license.

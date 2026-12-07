# OpenViking DSH Memory

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[21de2a6](https://github.com/volcengine/OpenViking/tree/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/dsh-memory-plugin)

<!-- BEGIN META -->
[![GitHub ★ 43,268](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43%2C268&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/volcengine/OpenViking) [![npm 30d 41,848](https://img.shields.io/static/v1?label=npm+30d&message=41%2C848&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@openviking/dsh-memory-plugin) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@openviking/dsh-memory-plugin)
<!-- END META -->

> **功能**：在 DSH 会话中接入 OpenViking 记忆召回、消息捕获、Skill 和 MCP。

> **亮点**：[Q01](#research-q01) 将会话运行和记忆阶段接在同一宿主上，保留事件来源和原有决定。

> **主要限制**：[Q02](#research-q02) workdir、有效 peer、共享 MCP 和模型路由需分别核对。历史工具的默认会话不是强制授权，服务端授权未独立验证。

**本文目录**

- [1 插件分析](#detail-section-1)
  - [1.1 用途与适用场景](#detail-section-2)
  - [1.2 能力、流程与成本](#detail-section-3)
  - [1.3 工程亮点](#detail-section-4)
  - [1.4 主要限制](#detail-section-5)
  - [1.5 使用建议](#detail-section-6)
  - [1.6 核查说明与分析版本](#detail-section-7)
- [2 未来设计假设（未验证）](#detail-section-8)
- [3 辅助信息](#detail-section-9)
- [4 研究问题与完整回答](#detail-section-10)
  - [Q01 · 恢复会话时宿主如何交给共享记忆流？](#detail-section-11)
  - [Q02 · 工作区身份与网络模型范围如何分开核验？](#detail-section-12)
  - [Q03 · 本地待发与服务端完成分别怎样确认？](#detail-section-13)
  - [Q04 · 何时比人工笔记更适合跨会话交接？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在多个 DSH 项目会话接续已有决策的维护者。

保存人工笔记并在会话开始手工提供相关资料。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 召回 | 将项目历史补入会话 | 核对来源 |
| 保存 | 排队和提交 | 以服务端回执为准 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 与记忆服务 | 必要 | 召回和保存 | 用人工笔记 |
| 模型与 MCP | 按配置 | 压缩及历史工具 | 只留人工回查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 验收 | 维护者分别核对两工作区 | 标记不混入 |
| 退出 | 人工查待发、服务端和历史 | 证据不明时停用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 部署 | 测试服务和模型 | 核对身份和权限 | 外部开销未知 |
| 维护 | 调用与索引存储 | 检查重放和来源 | 无用量对照 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 接续 | 宿主注入和回调 | 实际质量 |
| 可追踪 | 消息与提交在不同阶段 | 重启保留中间状态 |

> **思考**：[Q02](#research-q02) workdir、有效 peer、共享 MCP 和模型路由需分别核对。历史工具的默认会话不是强制授权，服务端授权未独立验证。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将会话运行和记忆阶段接在同一宿主上，保留事件来源和原有决定。

[Q02](#research-q02) 会话 flush、共享提交和真正持久化不是同一个信号。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) workdir、有效 peer、共享 MCP 和模型路由需分别核对。历史工具的默认会话不是强制授权，服务端授权未独立验证。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用双项目合成对照验证身份、回读和退出。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持分层接线和状态；版本运行、召回质量和退出未实测。

- 已检查：作者 README、包清单、源码路径 examples/agent-hook-plugin/lib/flow/commit.mjs、examples/dsh-memory-plugin/README.md、examples/dsh-memory-plugin/config.mjs、examples/dsh-memory-plugin/cordis.patch.yml、examples/dsh-memory-plugin/host.mjs、examples/dsh-memory-plugin/index.mjs、examples/dsh-memory-plugin/mcp.mjs、examples/dsh-memory-plugin/package.json 及固定范围 inventory；组件：examples/dsh-memory-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 examples/dsh-memory-plugin v1.0.1 和实际 vendored 的同仓共享实现。未调用网络、模型或执行包。
- 下一步：分别查注入文本、真实 provider 与已提交条目。

**分析版本**

- **仓库**：[volcengine/OpenViking](https://github.com/volcengine/OpenViking)
- **版本号**：1.0.1（[固定提交 21de2a6](https://github.com/volcengine/OpenViking/tree/21de2a6c086f889e648d41f6e5d62919151cfe14)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证并列展示工作区身份、待发和服务端确认，是否减少数据去向误判。

分别查注入文本、真实 provider 与已提交条目。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | example | 22 | 2084 | 1695 | 261 | — |
| .md | example | 3 | 323 | — | — | 4992 |

</details>

**活跃度**

[![Issue 未关闭 570](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=570&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 419](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=419&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 284](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=284&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多个 DSH 工作区交替工作时，怎样确认初始化、召回、持久化与退出分别对应正确项目？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 恢复会话时宿主如何交给共享记忆流？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

宿主把当前会话、工作目录和事件交给共享阶段执行函数。会话 pre-step 获得的结果通过插件消息合入已有决策，保留原宿主附加标志；信号取消可阻止结果注入。MCP 与 Skill 可一并关闭，捕获事件注册仍单独存在。人工重贴项目决策时上下文较明确，这里自动回接省复制，但需查正确会话和来源。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:25-38](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/dsh-memory-plugin/index.mjs#L25-L38)

按会话传递工作目录并登记待运行。

<details>
<summary>查看原文（14行）</summary>

```text
  // calls for one session in the order they were made.
  const inFlight = new Map();
  const run = (event, session, extra = {}) => {
    const cwd = session?.header?.cwd || process.cwd();
    const payload = { session_id: session?.id, cwd, subagent: session?.header?.origin === "subagent", ...extra };
    const pending = runStage(host, event, payload, { cfg: configFor(cwd) }).catch(error => {
      log(`${event} ${error instanceof Error ? error.message : String(error)}`);
      return {};
    });
    const list = inFlight.get(session?.id) || new Set();
    inFlight.set(session?.id, list.add(pending));
    pending.finally(() => { list.delete(pending); if (!list.size) inFlight.delete(session?.id); });
    return pending;
  };
```

</details>

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:70-90](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/dsh-memory-plugin/index.mjs#L70-L90)

发给宿主及等待当前会话任务。

<details>
<summary>查看原文（21行）</summary>

```text
    const decision = await next();
    if (unsupported || decision.kind !== "enter" || signal.aborted) return decision;
    const prompt = promptText(decision.messages);
    if (!prompt) return decision;
    const output = await run("agent/pre-step", agent.session, { prompt, agent, signal });
    const message = host.emit("agent/pre-step", output);
    // Keep the rest of the decision: goal-round-driver marks its entries with
    // `startsRequestSeries`, and rebuilding the object would drop that flag.
    return message && !signal.aborted ? { ...decision, messages: [...decision.messages, message] } : decision;
  }, { prepend: true });

  ctx.on("session/event", (session, event) => {
    if (unsupported) return;
    const kind = event?.type === "compaction/start" ? "compaction/start"
      : CAPTURED_EVENTS.has(event?.type) ? "session/event" : "";
    if (kind) run(kind, session, { event });
  });

  ctx.on("session/flush", async session => {
    await Promise.all(inFlight.get(session.id) || []);
  });
```

</details>

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:92-106](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/dsh-memory-plugin/index.mjs#L92-L106)

历史工具与可选 MCP/技能接线。

<details>
<summary>查看原文（15行）</summary>

```text
  const skipMemory = session => config.skipSubagentSessions && session?.header?.origin === "subagent";
  ctx.on("tools/pre-execute", guardVikingUri);
  ctx.on("tools/post-execute", noticeVikingUri);
  ctx.on("tools/execute", (exec, next) => (
    unsupported || skipMemory(exec.agent?.session) ? next() : fillHistorySession(ctx.tools, exec, next, ctx.sessions)
  ));

  // Mounted last, and deliberately not awaited: the bridge's apply blocks on
  // its first tools/list, so a server that accepts the connection but never
  // answers would otherwise hold up every registration above it.
  // The skills tell the model to call the MCP tools, so `mcpEnabled: false`
  // leaves both out, as on OpenCode and pi.
  if (config.mcpEnabled === false) return;
  mountOpenVikingMcp(ctx, config);
  mountOpenVikingSkills(ctx);
```

</details>

#### 缺口

- 未真实恢复和做压缩。
  **影响**：不能断言用户获得最近来源。
  **进一步探讨**：用两条合成会话检查现有消息。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工作区身份与网络模型范围如何分开核验？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

配置按工作目录与宿主配置推导有效身份。MCP 工具代理由每个会话共用，只有未给出或给出空白 session 的历史请求，且有当前 Agent 会话时，宿主才补入默认会话；已显式给出的有效参数按原样交给后续处理。该路径不强制把所有请求绑定到当前会话，也无法证明服务端授权或每项目独立连接。宿主能调用压缩函数处理已召回内容，输入的接收方取决于当前模型与服务配置。使用者可先校验项目级哨兵和实际端点归属。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/config.mjs:24-46](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/dsh-memory-plugin/config.mjs#L24-L46)

按 cwd、配置和显式宿主输入选择有效身份。

<details>
<summary>查看原文（23行）</summary>

```text
export function resolveConfig(input = {}, env = process.env, cwd = process.cwd()) {
  // ov.conf's `dsh` section is the legacy layer here as everywhere else, but
  // the cordis patch shares that slot; the host named this process's settings,
  // so it wins the overlap.
  const ovSection = loadCredentialFiles(env).ovFile.dsh;
  const config = buildPluginConfig("dsh", {
    env,
    cwd,
    legacy: { ...(ovSection && typeof ovSection === "object" ? ovSection : {}), ...input },
    version: PLUGIN_VERSION,
    hostInput: {
      peerId: input.peerId,
      account: input.account,
      user: input.user,
      apiKey: input.apiKey,
      baseUrl: input.endpoint,
      // The legacy knob layer this used to ride accepted both spellings.
      authMode: input.authMode || input.auth_mode,
    },
    deriveEffectivePeer: true,
  });

  return { ...config, peerId: config.effectivePeer.peerId };
```

</details>

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/mcp.mjs:21-46](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/dsh-memory-plugin/mcp.mjs#L21-L46)

共享代理只为缺省会话填入默认值，已给有效值继续原处理。

<details>
<summary>查看原文（26行）</summary>

```text
/**
 * `tools/execute` wrapper that defaults `session_history`'s `session` to the
 * calling agent's OpenViking session. The proxy is shared by every session and
 * the bridge forwards no caller identity, while DSH freezes call arguments, so
 * a call without `session` is answered here by running the bridged tool with it
 * added. A session the model passed is left alone.
 */
export async function fillHistorySession(tools, exec, next, sessions) {
  const args = exec.arguments && typeof exec.arguments === "object" ? exec.arguments : {};
  const given = args.session;
  const session = exec.agent?.session;
  if (
    exec.name !== SESSION_HISTORY_TOOL
    || session?.id == null
    || (given != null && (typeof given !== "string" || given.trim()))
  ) {
    return next();
  }
  const tool = tools.get(exec.name, exec.agent);
  if (!tool) return next();
  try {
    const value = await tool.execute({ ...args, session: historySessionIds(session, sessions) }, exec);
    return { isError: false, value, content: [] };
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error);
    return { isError: true, error: { message }, content: [{ type: "text", text: `Error: ${message}` }] };
```

</details>

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/host.mjs:86-104](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/dsh-memory-plugin/host.mjs#L86-L104)

宿主提供压缩与插件消息注入。

<details>
<summary>查看原文（19行）</summary>

```text
  },
  decode,
  // One host model call through the prompting agent's own LLM service.
  compress: (cfg, _log, ctx) => (ctx?.payload?.agent ? createRecallCompressor(ctx.payload.agent, cfg, ctx.payload.signal) : null),
  tool(payload) {
    return payload.tool ? { name: payload.tool.name, input: payload.tool.arguments } : null;
  },
  emit(event, output, payload = {}) {
    if (output.deny) return { kind: "deny", reason: output.deny };
    if (output.notice) {
      const uri = JSON.stringify(payload.tool?.arguments ?? "").match(/viking:\/\/[^\s"'`]*/)?.[0] || "a viking:// URI";
      return pluginMessage(output.notice, {
        form: "notice",
        summary: boundContextSummary(`OpenViking URI guard: shell command contains ${uri}`),
      });
    }
    if (!output.context) return null;
    return pluginMessage(output.context, { form: event === "agent/created" ? "instructions" : "recall" });
  },
```

</details>

#### 缺口

- 未复验身份与网络路由。
  **影响**：不能确认跨项目隔离、外发模型或日志归属。
  **进一步探讨**：用不含真实内容的两个环境做来源核对。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本地待发与服务端完成分别怎样确认？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

宿主 flush 等待当前会话登记的任务，不能据此推断服务器已经整理成长期记忆。共享 flow 标记一个回合是否已发送或进入本地队列，压缩/会话结束时触发提交；排队成功和服务端提交分别记录。发布前同步脚本复制源，实际安装包还需核对这套文件。任何停用动作是否清历史和待发内容均需在实际宿主另验。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:81-90](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/dsh-memory-plugin/index.mjs#L81-L90)

宿主 flush 与改动捕获。

<details>
<summary>查看原文（10行）</summary>

```text
  ctx.on("session/event", (session, event) => {
    if (unsupported) return;
    const kind = event?.type === "compaction/start" ? "compaction/start"
      : CAPTURED_EVENTS.has(event?.type) ? "session/event" : "";
    if (kind) run(kind, session, { event });
  });

  ctx.on("session/flush", async session => {
    await Promise.all(inFlight.get(session.id) || []);
  });
```

</details>

**依据 2 · 源码核查**：[examples/agent-hook-plugin/lib/flow/commit.mjs:33-58](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/agent-hook-plugin/lib/flow/commit.mjs#L33-L58)

区分已排队和已提交，更新策略。

<details>
<summary>查看原文（26行）</summary>

```text
 * After a capture that sent `sent` messages and settled `captured` of them:
 * commit at a boundary ("compact" or "end"), otherwise make sure the session
 * holds the policy. Returns the state fields that changed.
 */
export async function commitWhenDue(ctx, state, { boundary, sent, captured }) {
  const { cfg, fetchJSON, sessionId, log } = ctx;
  const next = { capturedSinceCommit: Number(state.capturedSinceCommit || 0) + captured };
  if (boundary) {
    if (next.capturedSinceCommit > 0 && (boundary !== "compact" || cfg.autoCommitOnCompact !== false)) {
      const committed = await commitAgentSession(fetchJSON, sessionId, log, COMMIT_BODY);
      if (committed.ok || committed.pendingQueued) next.capturedSinceCommit = 0;
      if (committed.ok) ctx.outcome.committed = true;
    }
    return next;
  }
  // The session exists once a message reached the server; a changed config
  // sends its policy again.
  const policy = sessionCommitPolicy(cfg);
  const key = JSON.stringify(policy);
  if (sent > 0 && state.commitPolicy !== key) {
    const result = await fetchJSON(`/api/v1/sessions/${encodeURIComponent(sessionId)}/config`, {
      method: "PATCH",
      body: JSON.stringify({ auto_commit_policy: policy }),
    });
    log("commit_policy", { ok: result.ok, status: result.status });
    if (result.ok) next.commitPolicy = key;
```

</details>

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/package.json:35-45](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/dsh-memory-plugin/package.json#L35-L45)

prepack 复制共享资源并运行具体检查。

<details>
<summary>查看原文（11行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "scripts": {
    "prepack": "node ../memory-plugin-shared/sync.mjs",
    "check": "for f in *.mjs scripts/*.mjs shared/*.mjs; do node --check \"$f\" || exit 1; done && npm run check:version",
    "check:version": "node --input-type=module -e \"import {readFileSync} from 'node:fs'; const {PLUGIN_VERSION} = await import('./config.mjs'); const v = JSON.parse(readFileSync('package.json','utf8')).version; if (PLUGIN_VERSION !== v) throw new Error('PLUGIN_VERSION ' + PLUGIN_VERSION + ' does not match package.json version ' + v);\"",
    "test": "node --test *.test.mjs",
    "prepublishOnly": "npm run prepack && npm run check && npm test"
```

</details>

#### 缺口

- 未运行断网积压和退出。
  **影响**：无法确认重启、服务端回收或重放的一致性。
  **进一步探讨**：在独立项目断开再恢复，分别读取远端和本地待发。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时比人工笔记更适合跨会话交接？

**研究主题**：采用判断、新假设与验证

#### 完整回答

以两个会话分别写入不敏感的唯一标记，比对直接笔记与插件召回的来源、误混入及晚到。故障时检查待发、压缩以及宿主回执，找不回原文时回到手工笔记。把有效工作区身份、最近提交回执和待发状态同时展示，能否提高归因仍需验证。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/config.mjs:29-46](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/dsh-memory-plugin/config.mjs#L29-L46)

提供有效身份作为测试判据。

<details>
<summary>查看原文（18行）</summary>

```text
  const config = buildPluginConfig("dsh", {
    env,
    cwd,
    legacy: { ...(ovSection && typeof ovSection === "object" ? ovSection : {}), ...input },
    version: PLUGIN_VERSION,
    hostInput: {
      peerId: input.peerId,
      account: input.account,
      user: input.user,
      apiKey: input.apiKey,
      baseUrl: input.endpoint,
      // The legacy knob layer this used to ride accepted both spellings.
      authMode: input.authMode || input.auth_mode,
    },
    deriveEffectivePeer: true,
  });

  return { ...config, peerId: config.effectivePeer.peerId };
```

</details>

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:70-90](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/dsh-memory-plugin/index.mjs#L70-L90)

有注入与 flush 边界。

<details>
<summary>查看原文（21行）</summary>

```text
    const decision = await next();
    if (unsupported || decision.kind !== "enter" || signal.aborted) return decision;
    const prompt = promptText(decision.messages);
    if (!prompt) return decision;
    const output = await run("agent/pre-step", agent.session, { prompt, agent, signal });
    const message = host.emit("agent/pre-step", output);
    // Keep the rest of the decision: goal-round-driver marks its entries with
    // `startsRequestSeries`, and rebuilding the object would drop that flag.
    return message && !signal.aborted ? { ...decision, messages: [...decision.messages, message] } : decision;
  }, { prepend: true });

  ctx.on("session/event", (session, event) => {
    if (unsupported) return;
    const kind = event?.type === "compaction/start" ? "compaction/start"
      : CAPTURED_EVENTS.has(event?.type) ? "session/event" : "";
    if (kind) run(kind, session, { event });
  });

  ctx.on("session/flush", async session => {
    await Promise.all(inFlight.get(session.id) || []);
  });
```

</details>

**依据 3 · 源码核查**：[examples/agent-hook-plugin/lib/flow/commit.mjs:37-46](https://github.com/volcengine/OpenViking/blob/21de2a6c086f889e648d41f6e5d62919151cfe14/examples/agent-hook-plugin/lib/flow/commit.mjs#L37-L46)

可为对账设计已提交判据。

<details>
<summary>查看原文（10行）</summary>

```text
export async function commitWhenDue(ctx, state, { boundary, sent, captured }) {
  const { cfg, fetchJSON, sessionId, log } = ctx;
  const next = { capturedSinceCommit: Number(state.capturedSinceCommit || 0) + captured };
  if (boundary) {
    if (next.capturedSinceCommit > 0 && (boundary !== "compact" || cfg.autoCommitOnCompact !== false)) {
      const committed = await commitAgentSession(fetchJSON, sessionId, log, COMMIT_BODY);
      if (committed.ok || committed.pendingQueued) next.capturedSinceCommit = 0;
      if (committed.ok) ctx.outcome.committed = true;
    }
    return next;
```

</details>

#### 缺口

- 没有工作区对照、真实索引查询和准确度。
  **影响**：现有采用只适用独立小样。
  **进一步探讨**：比对人工检索和插件回查耗时与错误。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

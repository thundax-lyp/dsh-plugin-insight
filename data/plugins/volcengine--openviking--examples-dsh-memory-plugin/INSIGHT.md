# OpenViking DSH Memory

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[8cf72f8](https://github.com/volcengine/OpenViking/tree/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin)

<!-- BEGIN META -->
[![GitHub ★ 43,940](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43%2C940&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/volcengine/OpenViking) [![npm 30d 43,911](https://img.shields.io/static/v1?label=npm+30d&message=43%2C911&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@openviking/dsh-memory-plugin) [![最新发布 2026-12-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@openviking/dsh-memory-plugin)
<!-- END META -->

> **功能**：在 DSH 会话中接入 OpenViking 记忆召回、消息捕获、Skill 和 MCP。

> **亮点**：[Q01](#research-q01) 将会话运行和记忆阶段接在同一宿主上，保留事件来源和原有决定。

> **主要限制**：只读仍允许检索，历史工具只补全缺省会话，待发成功也不等于服务端已经完成。应分别核对归属和提交回执。[Q02](#research-q02) [Q03](#research-q03)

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
| 会话策略 | 区分常规、只读与关闭 | 需要宿主支持，外部持久化另查 |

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

> **思考**：只读仍允许检索，历史工具只补全缺省会话，待发成功也不等于服务端已经完成。应分别核对归属和提交回执。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将会话运行和记忆阶段接在同一宿主上，保留事件来源和原有决定。

策略与事件解耦有利于在不同宿主复用，但需匹配工具限制接口和策略持久化方式，错误转空结果仍须查看日志。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

只读仍允许检索，历史工具只补全缺省会话，待发成功也不等于服务端已经完成。应分别核对归属和提交回执。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用双项目合成对照验证身份、回读和退出。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持分层接线和状态；版本运行、召回质量和退出未实测。

- 已检查：作者 README、包清单、源码路径 examples/dsh-memory-plugin/package.json、examples/dsh-memory-plugin/cordis.patch.yml、examples/dsh-memory-plugin/index.mjs、examples/dsh-memory-plugin/config.mjs、examples/dsh-memory-plugin/mcp.mjs、examples/dsh-memory-plugin/host.mjs、examples/dsh-memory-plugin/policy.mjs、examples/agent-hook-plugin/lib/flow/commit.mjs、examples/memory-plugin-shared/sync.mjs 及固定范围 inventory；组件：examples/dsh-memory-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 examples/dsh-memory-plugin 1.0.10 及同仓预打包共享源。未执行插件、调用服务或模型。
- 下一步：分别查注入文本、真实 provider 与已提交条目。

**分析版本**

- **仓库**：[volcengine/OpenViking](https://github.com/volcengine/OpenViking)
- **版本号**：1.0.10（[固定提交 8cf72f8](https://github.com/volcengine/OpenViking/tree/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05)）
- **版本日期**：2026-12-22（固定提交日期，北京时间；不是包发布日期）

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
| .mjs | example | 24 | 2598 | 2123 | 307 | — |
| .md | example | 3 | 358 | — | — | 5484 |

</details>

**活跃度**

[![Issue 未关闭 599](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=599&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 294](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=294&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 220](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=220&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多个 DSH 工作区交替工作时，怎样确认初始化、召回、持久化与退出分别对应正确项目？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 恢复会话时宿主如何交给共享记忆流？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

宿主把当前会话、工作目录和事件交给共享阶段执行函数。会话 pre-step 获得的结果通过插件消息合入已有决策，保留原宿主附加标志；信号取消可阻止结果注入。MCP 与 Skill 可一并关闭，捕获事件注册仍单独存在。人工重贴项目决策时上下文较明确，这里自动回接省复制，但需查正确会话和来源。 创建事件缺少 source 时记录不支持并停止对应处理。启动结果仅在 Agent 空闲且策略允许时才注入。进入步骤前若切到 off，会过滤本轮可识别的记忆注入消息，不能据此推断服务端历史已清除。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/package.json:7-12](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/package.json#L7-L12)

直接导出宿主模块。

```text
  "main": "index.mjs",
  "exports": {
    ".": "./index.mjs",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
  },
```

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/package.json:36-39](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/package.json#L36-L39)

指定补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/cordis.patch.yml:1-3](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/cordis.patch.yml#L1-L3)

挂载包名。

```text
- insert:
    - id: openviking-memory-runtime
      name: '@openviking/dsh-memory-plugin'
```

**依据 4 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:18-35](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/index.mjs#L18-L35)

宿主依赖、目录配置和策略。

<details>
<summary>查看原文（18行）</summary>

```text
export const inject = ["agents", "sessions", "tools"];

const CAPTURED_EVENTS = new Set(["user/message", "assistant/message", "tool/call", "tool/result"]);
const WRITE_EVENTS = new Set(["session/event", "compaction/start", "session/dispose"]);

export function apply(ctx, input = {}) {
  const config = resolveConfig(input);
  const log = message => ctx.logger?.debug?.(`[openviking:dsh] ${message}`);
  // Rebuilt from the host input for the session's directory, not the config
  // merged for boot's cwd.
  const configs = new Map();
  const configFor = cwd => {
    if (!configs.has(cwd)) configs.set(cwd, resolveConfig(input, process.env, cwd));
    return configs.get(cwd);
  };

  const policyStore = createSessionPolicyStore({ sessions: ctx.sessions });
  const policyFor = session => (session?.id ? policyStore.getSessionPolicy(session.id, session) : "normal");
```

</details>

**依据 5 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:182-201](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/index.mjs#L182-L201)

创建和恢复注入，缺 source 提示不兼容。

<details>
<summary>查看原文（20行）</summary>

```text
  ctx.on("agent/created", async ({ agent, source, signal }) => {
    if (source === undefined) {
      if (!unsupported) ctx.logger?.warn?.("[openviking:dsh] this DeepSeek Harness version is not supported (needs 0.1.7-rc.2 or later); the OpenViking plugin stays off");
      unsupported = true;
      return undefined;
    }
    if (unsupported || started.has(agent)) return undefined;
    started.add(agent);
    trackAgent(agent);
    open.set(agent.session.id, agent.session);
    agent.ctx.effect(() => () => end(agent.session), "openvikingMemory.endSession()");
    if (policyFor(agent.session) === "off") return undefined;
    await untilAborted((async () => {
      const output = await run("agent/created", agent.session, { resumed: source, idle: agent.status === "idle" });
      const message = host.emit("agent/created", output);
      if (message && !signal?.aborted && agent.status === "idle" && policyFor(agent.session) !== "off") {
        agent.inject(message);
      }
    })(), signal);
    return undefined;
```

</details>

**依据 6 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:206-222](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/index.mjs#L206-L222)

按进入、取消、策略和提示判断注入。

<details>
<summary>查看原文（17行）</summary>

```text
  ctx.on("agent/pre-step", async ({ agent, signal }, next) => {
    const decision = await next();
    if (unsupported || decision.kind !== "enter" || signal.aborted) return decision;
    if (policyFor(agent.session) === "off") {
      const cleaned = decision.messages.filter(m => !isOvInjectedMessage(m));
      return cleaned.length !== decision.messages.length ? { ...decision, messages: cleaned } : decision;
    }
    const prompt = promptText(decision.messages);
    if (!prompt) return decision;
    const output = await run("agent/pre-step", agent.session, { prompt, agent, signal });
    const message = host.emit("agent/pre-step", output);
    // Keep the rest of the decision: goal-round-driver marks its entries with
    // `startsRequestSeries`, and rebuilding the object would drop that flag.
    return message && !signal.aborted && policyFor(agent.session) !== "off"
      ? { ...decision, messages: [...decision.messages, message] }
      : decision;
  }, { prepend: true });
```

</details>

**依据 7 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:224-253](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/index.mjs#L224-L253)

事件与桥接开关分离。

<details>
<summary>查看原文（30行）</summary>

```text
  ctx.on("session/event", (session, event) => {
    if (unsupported || policyFor(session) !== "normal") return;
    const kind = event?.type === "compaction/start" ? "compaction/start"
      : CAPTURED_EVENTS.has(event?.type) ? "session/event" : "";
    if (kind) run(kind, session, { event });
  });

  ctx.on("session/flush", async session => {
    await Promise.all(inFlight.get(session.id) || []);
  });

  const skipMemory = session => (
    policyFor(session) === "off"
    || (config.skipSubagentSessions && session?.header?.origin === "subagent")
  );
  const { guardVikingUri, noticeVikingUri } = createUriGuards(policyFor);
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

配置按工作目录与宿主配置推导有效身份。MCP 工具代理由每个会话共用，只有未给出或给出空白 session 的历史请求，且有当前 Agent 会话时，宿主才补入默认会话；已显式给出的有效参数按原样交给后续处理。该路径不强制把所有请求绑定到当前会话，也无法证明服务端授权或每项目独立连接。宿主能调用压缩函数处理已召回内容，输入的接收方取决于当前模型与服务配置。使用者可先校验项目级哨兵和实际端点归属。 运行时策略覆盖保存在有界内存表中，沿可解析的父会话最多向上检查 16 层，取更严格模式。只读时跳过写事件并关闭自动捕获和回合同步，但仍允许检索。search 被显式排除在写工具判定外，不能由只读标签推断服务器完全没有内部记录变化。工具限制还取决于宿主是否提供 restrict 和 guard。进程重启后需另核策略来源。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/config.mjs:24-46](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/config.mjs#L24-L46)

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

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/mcp.mjs:21-46](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/mcp.mjs#L21-L46)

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

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/host.mjs:86-104](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/host.mjs#L86-L104)

召回压缩使用当前 Agent 的模型服务，提示与上下文分开生成。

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
      // The URI the notice itself names: the first one the command does not pass to ov.
      const uri = evaluateUriNotice(payload.tool?.name, payload.tool?.arguments, { hints: GUARDED_TOOLS })?.uri || "a viking:// URI";
      return pluginMessage(output.notice, {
        form: "notice",
        summary: boundContextSummary(`OpenViking URI guard: shell command contains ${uri}`),
      });
    }
    if (!output.context) return null;
    return pluginMessage(output.context, { form: event === "agent/created" ? "instructions" : "recall" });
```

</details>

**依据 4 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:48-83](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/index.mjs#L48-L83)

工具策略按服务能力挂入。

<details>
<summary>查看原文（36行）</summary>

```text
  function syncAgentPolicy(agent) {
    if (!agent?.ctx?.tools || !agent.session) return;
    const mode = policyFor(agent.session);
    if (mode === "normal") {
      disposeAgentPolicy(agent);
      return;
    }
    let available = [];
    try { available = ctx.tools?.getAll?.(agent) || []; } catch { /* root may not be ready */ }
    const deny = collectDeniedOvTools(mode, available);
    const deniedKey = deny.join(",");
    const prev = agentPolicyState.get(agent);
    if (prev && prev.mode === mode && prev.deniedKey === deniedKey) return;

    syncingTools = true;
    try {
      disposeAgentPolicy(agent);
      const dispose = agent.ctx.effect(() => {
        const cleanups = [];
        if (deny.length > 0 && typeof agent.ctx.tools.restrict === "function") {
          cleanups.push(agent.ctx.tools.restrict({ deny }));
        }
        if (typeof agent.ctx.tools.guard === "function") {
          cleanups.push(agent.ctx.tools.guard(exec => {
            const currentMode = policyFor(exec.agent?.session ?? agent.session);
            if (currentMode === "off") {
              if (isOvMcpTool(exec.name)) {
                return { reason: "Blocked by OpenViking privacy mode (off): all OpenViking tools are disabled for this session." };
              }
              if (exec.name === "skill" && isOvBundledSkill(exec.arguments?.name)) {
                return { reason: `Blocked by OpenViking privacy mode (off): OpenViking skill "${exec.arguments.name}" is disabled for this session.` };
              }
            } else if (currentMode === "read-only" && isOvMcpTool(exec.name) && isOvWriteTool(exec.name, exec.definition)) {
              return { reason: `Blocked by OpenViking privacy mode (read-only): write tool "${exec.name}" is disabled for this session.` };
            }
            return undefined;
```

</details>

**依据 5 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:149-164](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/index.mjs#L149-L164)

关闭与只读分支。

<details>
<summary>查看原文（16行）</summary>

```text
  // Called synchronously from the listeners: the flow's session lock keeps
  // calls for one session in the order they were made.
  const inFlight = new Map();
  const run = (event, session, extra = {}) => {
    const mode = policyFor(session);
    if (mode === "off") return Promise.resolve({});
    if (mode === "read-only" && WRITE_EVENTS.has(event)) return Promise.resolve({});

    const cwd = session?.header?.cwd || process.cwd();
    const baseCfg = configFor(cwd);
    const effectiveCfg = mode === "read-only"
      ? { ...baseCfg, autoCapture: false, syncTurns: false }
      : baseCfg;
    const payload = { session_id: session?.id, cwd, subagent: session?.header?.origin === "subagent", ...extra };
    const pending = runStage(host, event, payload, { cfg: effectiveCfg }).catch(error => {
      log(`${event} ${error instanceof Error ? error.message : String(error)}`);
```

</details>

**依据 6 · 源码核查**：[examples/dsh-memory-plugin/policy.mjs:35-35](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/policy.mjs#L35-L35)

搜索例外。

```text
const READ_ONLY_OVERRIDE_SET = new Set(["search"]);
```

**依据 7 · 源码核查**：[examples/dsh-memory-plugin/policy.mjs:72-82](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/policy.mjs#L72-L82)

工具写入识别。

<details>
<summary>查看原文（11行）</summary>

```text
export function isOvWriteTool(name, toolDef) {
  if (!isOvMcpTool(name)) return false;
  const raw = name.slice(OV_MCP_PREFIX.length);
  // `search` stays allowed in read-only mode even when the server marks it
  // `readOnlyHint: false` for context-mode recall-ledger updates.
  if (READ_ONLY_OVERRIDE_SET.has(raw)) return false;
  const annotations = toolDef?.annotations ?? toolDef?.origin?.annotations;
  if (annotations && typeof annotations.readOnlyHint === "boolean") {
    return annotations.readOnlyHint === false;
  }
  return WRITE_TOOL_SET.has(raw) || WRITE_NAME_RE.test(raw);
```

</details>

**依据 8 · 源码核查**：[examples/dsh-memory-plugin/policy.mjs:111-125](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/policy.mjs#L111-L125)

有界覆盖与持久化边界。

<details>
<summary>查看原文（15行）</summary>

```text
const MAX_OVERRIDES = 1000;

/**
 * In-process per-session privacy policy store (`normal` | `read-only` | `off`).
 * External persistence should register a `registerPolicyResolver` callback;
 * `setSessionPolicy` keeps a bounded LRU map of runtime overrides that take
 * precedence over resolvers for that session while still honoring stricter
 * ancestor policies along `session.header.parentSession`.
 */
export function createSessionPolicyStore({ sessions, maxOverrides = MAX_OVERRIDES } = {}) {
  const overrides = new Map();
  const resolvers = new Set();
  const listeners = new Set();

  const notify = sessionId => {
```

</details>

**依据 9 · 源码核查**：[examples/dsh-memory-plugin/policy.mjs:138-162](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/policy.mjs#L138-L162)

父会话策略与深度。

<details>
<summary>查看原文（25行）</summary>

```text
    if (overrides.has(id)) return overrides.get(id);
    const resolved = resolveSession(id, session);
    let mode = "normal";
    for (const resolver of resolvers) {
      try { mode = strictestPolicy(mode, resolver(id, resolved)); } catch { /* ignore */ }
    }
    return mode;
  }

  function getSessionPolicy(sessionId, session) {
    const id = String(sessionId ?? "").trim();
    if (!id) return "normal";
    let effective = getOwnPolicy(id, session);
    const visited = new Set([id]);
    let current = resolveSession(id, session);
    for (let depth = 0; current?.header?.parentSession != null && depth < 16; depth += 1) {
      const parentId = String(current.header.parentSession).trim();
      if (!parentId || visited.has(parentId)) break;
      visited.add(parentId);
      const parent = resolveSession(parentId);
      effective = strictestPolicy(effective, getOwnPolicy(parentId, parent));
      if (effective === "off") break;
      current = parent;
    }
    return effective;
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

宿主 flush 等待当前会话登记的任务，不能据此推断服务器已经整理成长期记忆。共享 flow 标记一个回合是否已发送或进入本地队列，压缩/会话结束时触发提交；排队成功和服务端提交分别记录。发布前同步脚本复制源，实际安装包还需核对这套文件。任何停用动作是否清历史和待发内容均需在实际宿主另验。 阶段错误在宿主包装层可被记录后转换为空结果。压缩提交还受 autoCommitOnCompact 配置约束；共享实现将当前配置传给提交函数，成功或排队都能清零累计量，只有成功才设置 committed。可移植之处在于将保留进度和远端确认分开，接入其他宿主仍需核准事件顺序。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:224-233](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/index.mjs#L224-L233)

普通模式捕获并等待会话任务。

<details>
<summary>查看原文（10行）</summary>

```text
  ctx.on("session/event", (session, event) => {
    if (unsupported || policyFor(session) !== "normal") return;
    const kind = event?.type === "compaction/start" ? "compaction/start"
      : CAPTURED_EVENTS.has(event?.type) ? "session/event" : "";
    if (kind) run(kind, session, { event });
  });

  ctx.on("session/flush", async session => {
    await Promise.all(inFlight.get(session.id) || []);
  });
```

</details>

**依据 2 · 源码核查**：[examples/agent-hook-plugin/lib/flow/commit.mjs:33-58](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/agent-hook-plugin/lib/flow/commit.mjs#L33-L58)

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
      const committed = await commitAgentSession(fetchJSON, sessionId, log, COMMIT_BODY, ctx.cfg);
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

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/package.json:35-45](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/package.json#L35-L45)

prepack 复制共享资源并运行具体检查。

<details>
<summary>查看原文（11行）</summary>

```text
  ],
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
```

</details>

**依据 4 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:157-174](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/index.mjs#L157-L174)

阶段错误记录后转空结果，释放触发结束。

<details>
<summary>查看原文（18行）</summary>

```text
    const cwd = session?.header?.cwd || process.cwd();
    const baseCfg = configFor(cwd);
    const effectiveCfg = mode === "read-only"
      ? { ...baseCfg, autoCapture: false, syncTurns: false }
      : baseCfg;
    const payload = { session_id: session?.id, cwd, subagent: session?.header?.origin === "subagent", ...extra };
    const pending = runStage(host, event, payload, { cfg: effectiveCfg }).catch(error => {
      log(`${event} ${error instanceof Error ? error.message : String(error)}`);
      return {};
    });
    const list = inFlight.get(session?.id) || new Set();
    inFlight.set(session?.id, list.add(pending));
    pending.finally(() => { list.delete(pending); if (!list.size) inFlight.delete(session?.id); });
    return pending;
  };
  const open = new Map();
  const end = session => (open.delete(session.id) ? run("session/dispose", session) : undefined);
  ctx.effect(() => () => Promise.all([...open.values()].map(end)), "openvikingMemory.endSessions()");
```

</details>

**依据 5 · 源码核查**：[examples/memory-plugin-shared/sync.mjs:9-9](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/memory-plugin-shared/sync.mjs#L9-L9)

共享源码来自 agent-hook-plugin。

```text
export const SHARED_DIR = join(ROOT, "examples", "agent-hook-plugin", "lib");
```

**依据 6 · 源码核查**：[examples/memory-plugin-shared/sync.mjs:42-46](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/memory-plugin-shared/sync.mjs#L42-L46)

同步目标包含 DSH 子包。

```text
    root: join(ROOT, "examples", "dsh-memory-plugin"),
    dir: join(ROOT, "examples", "dsh-memory-plugin", "shared"),
    committed: false,
  },
  {
```

#### 缺口

- 未运行断网积压和退出。
  **影响**：无法确认重启、服务端回收或重放的一致性。
  **进一步探讨**：在独立项目断开再恢复，分别读取远端和本地待发。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时比人工笔记更适合跨会话交接？

**研究主题**：采用判断、新假设与验证

#### 完整回答

以两个会话分别写入不敏感的唯一标记，比对直接笔记与插件召回的来源、误混入及晚到。故障时检查待发、压缩以及宿主回执，找不回原文时回到手工笔记。把有效工作区身份、最近提交回执和待发状态同时展示，能否提高归因仍需验证。 首次需准备隔离服务、策略和两套测试项目，持续承担检索、模型压缩和索引存储，失败后人工检查积压与来源。以每次准确交接耗时和服务账单分别计量。若出现跨项目混入立即停用，另行检查待发和已存内容。若增加状态提示后误归因不降或总用时更长，就放弃该设计。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/config.mjs:29-46](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/config.mjs#L29-L46)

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

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:149-169](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/dsh-memory-plugin/index.mjs#L149-L169)

配置按目录获取，任务按会话登记。

<details>
<summary>查看原文（21行）</summary>

```text
  // Called synchronously from the listeners: the flow's session lock keeps
  // calls for one session in the order they were made.
  const inFlight = new Map();
  const run = (event, session, extra = {}) => {
    const mode = policyFor(session);
    if (mode === "off") return Promise.resolve({});
    if (mode === "read-only" && WRITE_EVENTS.has(event)) return Promise.resolve({});

    const cwd = session?.header?.cwd || process.cwd();
    const baseCfg = configFor(cwd);
    const effectiveCfg = mode === "read-only"
      ? { ...baseCfg, autoCapture: false, syncTurns: false }
      : baseCfg;
    const payload = { session_id: session?.id, cwd, subagent: session?.header?.origin === "subagent", ...extra };
    const pending = runStage(host, event, payload, { cfg: effectiveCfg }).catch(error => {
      log(`${event} ${error instanceof Error ? error.message : String(error)}`);
      return {};
    });
    const list = inFlight.get(session?.id) || new Set();
    inFlight.set(session?.id, list.add(pending));
    pending.finally(() => { list.delete(pending); if (!list.size) inFlight.delete(session?.id); });
```

</details>

**依据 3 · 源码核查**：[examples/agent-hook-plugin/lib/flow/commit.mjs:37-46](https://github.com/volcengine/OpenViking/blob/8cf72f8716d1e4ea5b2218b64c73cc2f492c3d05/examples/agent-hook-plugin/lib/flow/commit.mjs#L37-L46)

可为对账设计已提交判据。

<details>
<summary>查看原文（10行）</summary>

```text
export async function commitWhenDue(ctx, state, { boundary, sent, captured }) {
  const { cfg, fetchJSON, sessionId, log } = ctx;
  const next = { capturedSinceCommit: Number(state.capturedSinceCommit || 0) + captured };
  if (boundary) {
    if (next.capturedSinceCommit > 0 && (boundary !== "compact" || cfg.autoCommitOnCompact !== false)) {
      const committed = await commitAgentSession(fetchJSON, sessionId, log, COMMIT_BODY, ctx.cfg);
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

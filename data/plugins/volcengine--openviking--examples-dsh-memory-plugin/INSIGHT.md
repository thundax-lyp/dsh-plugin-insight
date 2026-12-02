# OpenViking DSH Memory

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[351cfa8](https://github.com/volcengine/OpenViking/tree/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin)

<!-- BEGIN META -->
[![GitHub ★ 43,106](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43%2C106&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/volcengine/OpenViking) [![npm 30d 44,108](https://img.shields.io/static/v1?label=npm+30d&message=44%2C108&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@openviking/dsh-memory-plugin) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@openviking/dsh-memory-plugin)
<!-- END META -->

> **功能**：在 DeepSeek Harness 会话中接入 OpenViking 召回、消息捕获、Skill 和 MCP。

> **亮点**：在会话恢复和压缩后按条件提供历史线索，并通过既有宿主事件衔接 Profile、召回和历史工具。[Q01](#research-q01)

> **主要限制**：工作目录变化只说明有效 peer 可能不同。共享客户端和后台待发可能继续走旧连接或传输此前的积压，宿主模型还可能接收召回用于压缩。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 切换或压缩长会话后，宿主会怎样重新提供 Profile、召回和历史线索？](#detail-section-11)
  - [Q02 · 工作目录如何选择记忆身份，能否同时隔离实际网络连接？](#detail-section-12)
  - [Q03 · 召回、外部模型压缩和失败回落分别走哪里？](#detail-section-13)
  - [Q04 · 写入失败后的重放是否依赖重启，关闭新捕获后还会怎样？](#detail-section-14)
  - [Q05 · 怎样确定保留的决策真能帮助交接并知道何时退出？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望在同一项目多次开启 DSH 会话的维护者，可让工具提前提供保留的项目记忆和查证线索。

以项目笔记和手工搜索为直接对照，同时保留远端历史工具核对来处。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 步前召回 | 将相关记忆加入当前会话 | 需通过查询门槛和服务匹配 |
| 会话捕获 | 向 OpenViking 保存满足条件的事件 | 捕获开关和重放分别检查 |
| 历史查询 | 让模型回查恢复或压缩前的内容 | MCP 启用，核对绑定会话 |
| 宿主模型压缩 | 限制注入上下文量 | 可触发单独模型请求 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 宿主与公开包 | 必需 | 挂载事件与服务 | 无法进入处理链 |
| 支持相应检索路径的 OpenViking 服务 | 必需 | 保存和读取会话记忆 | 回退或缺少召回 |
| 宿主模型 | 压缩选项 | 压缩查询上下文 | 退回较短内容 |
| MCP 与技能依赖 | 特定流程 | 提供手动历史工具和 Skill | 只看自动步骤或改用手工检索 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 隔离 | 维护者设置测试项目和服务 | 身份与端点分别核实 |
| 写入与召回 | 核对发送、恢复及压缩 | 用唯一标记回到出处 |
| 退出 | 关闭新写入后复核积压 | 检查本地队列和远端读回 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 服务和可选模型资源 | 配置双端及核对隔离 | 金额和时间未测 |
| 持续 | 检索、存储和压缩模型请求 | 审阅召回与待发记录 | 计费和请求量须独立观察 |
| 失败恢复 | 积压与服务端存储保留资源 | 去重、读回、必要时停用 | 恢复时长未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 交接线索 | 压缩和恢复可以设置一次性历史指针 | 正确召回率与接手耗时 |
| 写入恢复 | 定时队列若服务健康可再次发送 | 远端自然恢复时间、重复和留存 |

> **思考**：工作目录变化只说明有效 peer 可能不同。共享客户端和后台待发可能继续走旧连接或传输此前的积压，宿主模型还可能接收召回用于压缩。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在会话恢复和压缩后按条件提供历史线索，并通过既有宿主事件衔接 Profile、召回和历史工具。[Q01](#research-q01)

启动用同一 WeakSet 约束重复事件，运行时初始化并发复用同一 Promise。把捕获暂停、后台重放以及远端删除看成独立状态。

<a id="detail-section-5"></a>

### 1.4 主要限制

工作目录变化只说明有效 peer 可能不同。共享客户端和后台待发可能继续走旧连接或传输此前的积压，宿主模型还可能接收召回用于压缩。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先验证测试服务的唯一标记和实际 provider。复核退出时的历史记录，不在真实项目上首次试验。若读不到出处或难以解释数据去向，回到手工项目笔记。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码覆盖宿主生命周期、召回和保存路径；效果、服务契约兼容及数据退出均待实际验证。

- 已检查：作者 README、包清单、源码路径 examples/dsh-memory-plugin/README.md、examples/dsh-memory-plugin/package.json、examples/dsh-memory-plugin/cordis.patch.yml、examples/memory-plugin-shared/sync.mjs、examples/dsh-memory-plugin/index.mjs、examples/dsh-memory-plugin/runtime.mjs、examples/dsh-memory-plugin/mcp.mjs、examples/dsh-memory-plugin/client.mjs、examples/dsh-memory-plugin/compressor.mjs、examples/memory-plugin-shared/lib/recall-core.mjs、examples/memory-plugin-shared/lib/pending-queue.mjs 及固定范围 inventory；组件：examples/dsh-memory-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只检查固定源码和生产映射，不执行插件、外部服务或宿主。
- 下一步：在隔离 DSH 中对照断网、恢复、压缩失败和停用后的远端读取，以唯一样例识别重复或越界。

**分析版本**

- **仓库**：[volcengine/OpenViking](https://github.com/volcengine/OpenViking)
- **版本号**：0.5.44（[固定提交 351cfa8](https://github.com/volcengine/OpenViking/tree/351cfa8480a74b00d52dbf9323d96594a4012869)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可比较直接向操作者展示最近召回来源及待发阶段，是否比现有日志和人工读回更能查证交接与退出。[Q05](#research-q05)

在隔离 DSH 中对照断网、恢复、压缩失败和停用后的远端读取，以唯一样例识别重复或越界。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | example | 31 | 4609 | 3933 | 332 | — |
| .md | example | 8 | 1228 | — | — | 12643 |

</details>

**活跃度**

[![Issue 未关闭 559](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=559&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 447](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=447&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 292](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=292&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 项目换会话或压缩后如何找回已保存的决策，使用者如何核对记忆读写、补发和模型出口？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 切换或压缩长会话后，宿主会怎样重新提供 Profile、召回和历史线索？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

对于反复交接相同项目的人，手工笔记和主动检索很稳妥，却要求首轮知道项目记忆在哪里。插件经主机启动事件初始化，在最终准入但尚未推进步骤时并行获取 Profile 与召回，向当前批次附加有内容的消息，并保留宿主其他决策字段。会话压缩成功和 resume 分支设置历史指针，下一次执行取出后清空，且仅在历史提示和捕获启用时生成。它并不自动把全部历史复制到提示；MCP 历史工具可以协助查证，未给 session 时按当前会话的历史 ID 补上。关闭 MCP 则不会挂载依赖这一组工具的 Skill，但上述事件已经登记。增量是把手工查记忆变成条件化的宿主注入，同时保留按需核查。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:37-95](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/index.mjs#L37-L95)

启动、最终准入、并行读和加入消息。

<details>
<summary>查看原文（59行）</summary>

```text
  // Per-agent startup: register the session's disposal commit, initialize the
  // OpenViking session, and inject the profile while the agent is still idle.
  // Runs at most once per agent, whichever DSH event reaches it.
  const started = new WeakSet();
  const startAgent = async (agent, signal, source) => {
    if (skipMemory(agent.session) || started.has(agent)) return false;
    started.add(agent);
    if (source === "resume") runtime.markHistoryPointer(agent.session, "resume");
    agent.ctx.effect(
      () => () => runtime.dispose(agent.session),
      "openvikingMemory.disposeSession()",
    );
    try {
      return await injectStartupProfile(agent, runtime, signal);
    } catch (error) {
      // A throw from a serial `agent/created` listener fails agent creation;
      // memory startup must never do that. pre-step retries profile delivery.
      runtime.log("startup_error", {
        error: error instanceof Error ? error.message : String(error),
      });
      return false;
    }
  };

  // DSH 0.1.7+ has no `agent/session-start`; startup is the serial
  // `agent/created` event with `{ agent, source, signal? }`, and AgentLoop holds
  // queued input until its listeners settle. DSH 0.1.0-rc.6 and 0.1.5 still
  // emit a composition-only `agent/created` with `{ agent }` only, followed by
  // `agent/session-start`, so a missing `source` leaves startup to that event.
  // The listener must resolve to undefined: any other value bails the serial
  // dispatch and skips the listeners registered after this one.
  ctx.on("agent/created", async ({ agent, source, signal }) => {
    if (source === undefined) return undefined;
    await untilAborted(startAgent(agent, signal, source), signal);
    return undefined;
  });
  ctx.on("agent/session-start", ({ agent, source }) => startAgent(agent, undefined, source));

  // prepend: downstream waterfall listeners run first, so this plugin sees
  // the final claimed batch and appends after every other contributor.
  // Profile + recall are independent after `next()`; run them concurrently so
  // the agent/pre-step waterfall (which currently gates user/message push in
  // dsh-agent-loop) spends less wall time (#4515).
  ctx.on("agent/pre-step", async ({ agent, messages, signal }, next) => {
    const decision = await next();
    if (skipMemory(agent.session)) return decision;
    if (decision.kind !== "enter" || signal.aborted) return decision;
    const [profile, recall] = await Promise.all([
      runtime.profileMessage(agent, decision.messages),
      runtime.recallMessage(agent, decision.messages, signal),
    ]);
    if (signal.aborted) return decision;
    const additions = [profile, recall, runtime.historyPointerMessage(agent, ctx.sessions)].filter(Boolean);
    // Keep the rest of the decision: goal-round-driver marks its entries with
    // `startsRequestSeries`, and rebuilding the object would drop that flag.
    return additions.length > 0
      ? { ...decision, messages: [...decision.messages, ...additions] }
      : decision;
  }, { prepend: true });
```

</details>

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:97-124](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/index.mjs#L97-L124)

压缩边界、工具包装和 MCP/Skill 成组挂载。

<details>
<summary>查看原文（28行）</summary>

```text
  ctx.on("session/event", (session, event) => {
    if (skipMemory(session)) return;
    runtime.capture(session, event);
    runtime.maybeCommit(session, event);
    if (event.type === "compaction/end" && !event.data?.error) {
      runtime.markHistoryPointer(session, "compact");
    }
  });

  ctx.on("session/flush", async session => {
    if (skipMemory(session)) return;
    await runtime.flush(session);
  });

  ctx.on("tools/pre-execute", guardVikingUri);
  ctx.on("tools/post-execute", noticeVikingUri);
  ctx.on("tools/execute", (exec, next) => (
    skipMemory(exec.agent?.session) ? next() : fillHistorySession(ctx.tools, exec, next, ctx.sessions)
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

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/runtime.mjs:169-183](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/runtime.mjs#L169-L183)

历史指针消费后清除，受捕获和配置约束。

<details>
<summary>查看原文（15行）</summary>

```text
  // A finished compaction or a resume leaves the session-history note for the
  // agent's next step.
  markHistoryPointer(session, event) {
    this.stateFor(session).historyPointer = event;
  }

  historyPointerMessage(agent, sessions) {
    const state = this.stateFor(agent.session);
    const event = state.historyPointer;
    if (!event) return null;
    state.historyPointer = null;
    if (!state.config.sessionHistoryPointer || !isCaptureEnabled(state.config)) return null;
    return pluginMessage(formatSessionHistoryPointer(historySessionIds(agent.session, sessions), { event }), {
      form: "session-history",
    });
```

</details>

**依据 4 · 源码核查**：[examples/dsh-memory-plugin/mcp.mjs:22-44](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/mcp.mjs#L22-L44)

只给缺参数的历史工具补充会话关联。

<details>
<summary>查看原文（23行）</summary>

```text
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
```

</details>

#### 缺口

- 未运行不同 DSH 版本的恢复及压缩
  **影响**：记忆是否实际进入模型上下文仍需逐回合核对
  **进一步探讨**：在临时项目给已核决策加唯一标记，对照新会话、压缩前后和关闭 MCP 的可见消息与工具。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 工作目录如何选择记忆身份，能否同时隔离实际网络连接？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

插件初始化时构建单个 OpenVikingClient。各会话首次取状态时从 header.cwd 或进程目录重建配置、派生有效 peer 和远端会话 ID；向客户端传入 peer 供逐请求动作使用。客户端本身的端点、身份设定和默认超时仍由其创建时配置决定。由此可用不同工作区产生不同 peer 和过滤条件，但工作区属性本身不能据此视为远端访问控制或网络目标隔离。尤其项目与用户身份、服务端鉴权和返回结果要独立核对。发布包依赖 prepack 收齐共享模块，直接使用源码路径需要生成这些文件，不能以未生成目录的内容推断发布件不可用。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:12-23](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/index.mjs#L12-L23)

进程创建单一客户端，另传按 cwd 重算配置函数。

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx, input = {}) {
  const config = resolveConfig(input);
  const client = new OpenVikingClient(config);
  const runtime = new OpenVikingRuntime(client, config, ctx.logger, cwd => (
    // Rebuild from the host input, not the config already merged for boot's cwd.
    // The shared loader preserves host/env precedence over workspace settings.
    resolveConfig(input, process.env, cwd)
  ));
  const skipMemory = session => (
    config.skipSubagentSessions && session?.header?.origin === "subagent"
  );
  ctx.provide("openvikingMemory", runtime);
```

</details>

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/runtime.mjs:38-68](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/runtime.mjs#L38-L68)

会话状态、配置、peer 和远端会话 ID 的绑定。

<details>
<summary>查看原文（31行）</summary>

```text
  stateFor(session) {
    let state = this.states.get(session.id);
    if (state) return state;
    const cwd = session.header?.cwd || process.cwd();
    const resolved = this.resolveSessionConfig?.(cwd);
    const peer = resolved?.effectivePeer ?? resolveEffectivePeerId({
      cfg: {
        peerId: this.config.explicitPeerId,
        peerSource: this.config.peerSource,
        workspacePeer: this.config.workspacePeer,
        harness: this.config.harness,
      },
      cwd,
    });
    state = {
      dshSessionId: String(session.id),
      ovSessionId: deriveDshSessionId(session.id),
      config: { ...this.config, ...resolved, peerId: peer.peerId, legacyPeerId: peer.legacyPeerId },
      ready: false,
      profileBlock: "",
      historyPointer: null,
      toolNames: new Map(),
      writes: Promise.resolve(),
      warnedFailures: new Set(),
      initializationRetryable: false,
      hasPendingWrites: false,
      pendingCreatedAt: 0,
      disposing: null,
    };
    this.states.set(session.id, state);
    return state;
```

</details>

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/client.mjs:3-24](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/client.mjs#L3-L24)

HTTP 客户端闭包配置及逐请求 peer。

<details>
<summary>查看原文（22行）</summary>

```text
export class OpenVikingClient {
  constructor(config) {
    this.config = config;
    this.connected = false;
    this.fetchJSON = createOvHttp(config, {
      defaultTimeoutMs: config.requestTimeoutMs,
      resolveActorPeerId: () => this.config.peerId,
    });
  }

  async healthResult() {
    const response = await this.fetchJSON("/health", {}, { timeoutMs: 5000 });
    this.connected = response.ok;
    return response;
  }

  async ensureSessionResult(sessionId, actorPeerId) {
    const response = await this.fetchJSON("/api/v1/sessions", {
      method: "POST",
      body: JSON.stringify({ session_id: sessionId }),
    }, { actorPeerId });
    return response;
```

</details>

**依据 4 · 作者声明**：[examples/dsh-memory-plugin/README.md:31-37](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/README.md#L31-L37)

作者说明链接源码与 prepack 的区别。

```text
`dsh plugin` forwards to pnpm inside the profile directory, so the bundle has to
be a real package. Linking a source checkout (`dsh plugin --profile web add
./examples/dsh-memory-plugin`) only works when that checkout has its own
`node_modules`, because Node resolves the bundle's dsh peers from the source
tree's realpath rather than from the profile.
It also needs `node examples/memory-plugin-shared/sync.mjs` run first: the
`shared/` modules the bundle imports are generated, not committed.
```

#### 缺口

- 实际授权和多端点行为无宿主观测
  **影响**：无法把工作目录当租户隔离
  **进一步探讨**：在受控服务用两项目做身份、端点、会话和返回结果的四列核对。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 召回、外部模型压缩和失败回落分别走哪里？

**研究主题**：功能与机制、效果与总成本、缺陷与关键质疑

#### 完整回答

满足长度和开关门槛后，runtime 调用 OpenViking 检索。client 或 auto 模式可创建宿主压缩回调，选宿主 provider 和指定或当前模型。压缩把召回输入交给该 provider 的一次流式模型调用，工具为空；超时用取消和 Promise.race 限制本地等待，不能由此保证模型端未处理、未计费或未保存。没有模型或压缩报错时，共享逻辑可以沿短上下文或格式化候选退回；返回明确空结果时不按原文补注。检索服务不支持优先接口时另有 Context、recall 与原始搜索回退。未经实际测量无法比较等待、服务和模型用量，保守试用应先查有效出口与内容最小化。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/runtime.mjs:137-166](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/runtime.mjs#L137-L166)

请求和压缩模式门槛及上下文注入。

<details>
<summary>查看原文（30行）</summary>

```text
  async recallMessage(agent, messages, signal) {
    const state = await this.initialize(agent);
    if (!state.ready || !isRecallEnabled(state.config)) return null;
    const query = promptText(messages);
    if (!query || query.length < state.config.minQueryLength) return null;
    if (signal?.aborted) return null;
    const runCompressor = ["client", "auto"].includes(state.config.recallRewrite)
      ? createRecallCompressor(agent, state.config, signal) : null;
    const cacheId = createHash("sha256").update(JSON.stringify([
      state.config.baseUrl, state.config.account, state.config.user, state.config.apiKey,
      state.config.peerId, state.ovSessionId, agent.options?.provider,
      state.config.recallCompressModel || agent.options?.model,
      state.config.recallCompressThinking,
    ])).digest("hex");
    const block = await buildRecallBlock(
      (path, init, options) => this.client.fetchJSON(path, init, options),
      state.config,
      query,
      {
        runCompressor,
        localCompressorAvailable: Boolean(runCompressor),
        digestCachePath: join(stateDir(), `dsh-recall-${cacheId}.json`),
        actorPeerId: state.config.peerId,
        legacyPeerId: state.config.legacyPeerId,
        sessionId: state.ovSessionId,
        excludeUris: state.config.recallExcludeUris,
        log: (stage, data) => this.log(stage, data),
      },
    );
    return block && !signal?.aborted ? pluginMessage(block, { form: "recall" }) : null;
```

</details>

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/compressor.mjs:5-23](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/compressor.mjs#L5-L23)

选模型与取消预算。

<details>
<summary>查看原文（19行）</summary>

```text
export function createRecallCompressor(agent, config, signal) {
  const llm = agent.ctx?.llm;
  const provider = agent.options?.provider;
  const model = config.recallCompressModel || agent.options?.model;
  if (!llm?.stream || !provider || !model) return null;

  return async prompt => {
    const controller = new AbortController();
    const abort = () => controller.abort(signal.reason);
    if (signal?.aborted) abort();
    else signal?.addEventListener("abort", abort, { once: true });
    const timer = setTimeout(
      () => controller.abort(new Error("Recall compression timed out")),
      config.recallCompressTimeoutMs,
    );
    let rejectAbort;
    const aborted = new Promise((_, reject) => {
      rejectAbort = () => reject(controller.signal.reason);
      controller.signal.addEventListener("abort", rejectAbort, { once: true });
```

</details>

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/compressor.mjs:26-54](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/compressor.mjs#L26-L54)

模型流请求携带压缩提示，空工具与超时分支。

<details>
<summary>查看原文（29行）</summary>

```text
    try {
      const generate = async () => {
        controller.signal.throwIfAborted();
        const output = new BlockAssembler();
        let stopped = false;
        for await (const chunk of llm.stream({
          provider,
          model,
          ...(config.recallCompressThinking ? { reasoningEffort: config.recallCompressThinking } : {}),
          messages: [pluginMessage(prompt)],
          tools: [],
          signal: controller.signal,
        })) {
          controller.signal.throwIfAborted();
          output.push(chunk);
          if (chunk.type === "finish") {
            if (chunk.reason.kind !== "stop") throw new Error(`Recall compression: ${chunk.reason.kind}`);
            stopped = true;
          }
        }
        if (!stopped) throw new Error("Recall compression ended without a successful finish");
        return output.blocks().filter(block => block.type === "text").map(block => block.text).join("\n");
      };
      // Bound the hook even if a provider fails to honor cancellation promptly.
      return await Promise.race([generate(), aborted]);
    } finally {
      clearTimeout(timer);
      signal?.removeEventListener("abort", abort);
      controller.signal.removeEventListener("abort", rejectAbort);
```

</details>

**依据 4 · 源码核查**：[examples/memory-plugin-shared/lib/recall-core.mjs:567-590](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/memory-plugin-shared/lib/recall-core.mjs#L567-L590)

压缩为空、成功及失败回落不同。

<details>
<summary>查看原文（24行）</summary>

```text
// Context, legacy recall, and raw retrieval share the same result policy.
// The host callback only runs its model; it never chooses a fallback or digest.
async function finalizeRecall(result, cfg, query, options, log, shortContext) {
  const selected = selectRecallContent(result);
  if (String(result.stats?.rewrite || "").toLowerCase() === "no_relevant") return "";
  const entries = (result.entries || []).map(normalizeContextEntry).filter((entry) => entry.uri);
  const rendered = String(result.rendered || "").trim();
  if (String(result.digest || "").trim() || !wantsLocalCompression(cfg, options)) return selected;
  const fallback = shortContext ?? (entries.length ? formatFallback(entries, cfg).rendered : rendered);
  const input = rendered || entries.map((entry) => `${entry.uri}\n${entry.text}`).join("\n");
  if (!input) return "";
  try {
    const compression = await compressRecallContext({
      query, rendered: input, shortContext: shortContext ?? (rendered || fallback),
      entries, cfg, runCompressor: options.runCompressor,
      cachePath: options.digestCachePath || stateFile("recall-digest.json"), now: Date.now(),
    });
    log("recall_local_compression", { status: compression.status });
    if (compression.status === "ok") return compression.context;
    if (compression.status === "empty") return "";
  } catch (err) {
    log("recall_local_compression_failed", { error: String(err?.message || err) });
  }
  return fallback;
```

</details>

**依据 5 · 源码核查**：[examples/memory-plugin-shared/lib/recall-core.mjs:706-730](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/memory-plugin-shared/lib/recall-core.mjs#L706-L730)

服务端召回路径不可用时尝试下一入口。

<details>
<summary>查看原文（25行）</summary>

```text
  // When Context is unavailable, fall back to /recall and then raw find.
  const serverBlock = await buildServerAssembledBlock(fetchJSON, cfg, trimmed, {
    ...options,
    actorPeerId,
    log,
  });
  if (serverBlock?.error) return { ...emptyRecall("request_rejected"), error: serverBlock.error };
  if (serverBlock !== null) {
    if (!serverBlock) return emptyRecall("no_results");
    // The server rendered one budgeted unit, so nothing here degraded to a
    // URI-only hint and the block's own estimate is what it cost.
    return {
      block: serverBlock,
      contentCount: 1,
      hintCount: 0,
      budgetUsed: estimateTokens(serverBlock),
      stage: "server_assembled",
    };
  }

  const recallLimit = Math.max(1, Number(cfg.recallLimit || DEFAULT_CONTEXT_LIMIT));
  const perSourceLimit = Math.max(recallLimit * 2, 8);
  const raw = await searchAllSources(fetchJSON, cfg, trimmed, perSourceLimit, { ...options, actorPeerId }, log);
  if (raw.length === 0) return emptyRecall("no_results");

```

</details>

#### 缺口

- 网络、计费与实际记录出界未验证
  **影响**：可能改变采用条件和允许内容
  **进一步探讨**：使用授权测试端点记录检索与模型请求，分正常、超时和压缩空结果对照。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 写入失败后的重放是否依赖重启，关闭新捕获后还会怎样？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

捕获开关阻止新的事件写入链。可重试的初始化或发送失败把记录进待发队列；恢复中的会话继续排队，压缩开始或轮次结束可能按条件提交远端会话。初始化时的 replay 依赖会话启用捕获。另有插件挂载时启动的单飞检查，发现待发先探健康，健康时从启动时的客户端重放并以队列重新生成会话状态；这条路径只看待发与健康，未读取当前会话捕获开关。因而已授权却失败的历史内容可能在不重启、也不新捕获的情形下重新发送。插件停用本身还是停止定时器，不能推导磁盘队列与远端副本被删除。把发送、远端提取和内容删除分别观察，保守做法是先核对积压及出口，再决定关闭如何影响既有记录。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:23-35](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/index.mjs#L23-L35)

挂载时直接启动，销毁时请求停止。

<details>
<summary>查看原文（13行）</summary>

```text
  ctx.provide("openvikingMemory", runtime);
  ctx.effect(
    () => () => runtime.disposeAll(),
    "openvikingMemory.disposeAll()",
  );
  // The pending-queue drainer is the in-process recovery path: without it a
  // single transient write failure latches capture/commit until the next dsh
  // restart. Started here so every session shares one single-flight drainer.
  runtime.startDrainer();
  ctx.effect(
    () => () => runtime.stopDrainer(),
    "openvikingMemory.stopDrainer()",
  );
```

</details>

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/runtime.mjs:103-111](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/runtime.mjs#L103-L111)

会话启动的重放受捕获影响。

```text
      return state;
    }
    state.warnedFailures.delete("ensure_session");
    // Replay is a write, so it stays behind the same toggle: a backlog queued
    // while capture was on waits for a session that still writes.
    if (isCaptureEnabled(state.config)) {
      await this.replayPendingQueue();
    }
    await this.refreshPendingState(state);
```

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/runtime.mjs:186-215](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/runtime.mjs#L186-L215)

发送、排队以及可重试条件。

<details>
<summary>查看原文（30行）</summary>

```text
  capture(session, event) {
    const state = this.stateFor(session);
    if (!isCaptureEnabled(state.config)) return;
    const payload = captureEvent(event, state.config, state.toolNames);
    if (!payload) return;
    this.enqueueWrite(state, async () => {
      if (state.hasPendingWrites) {
        await this.enqueuePendingMessage(state, payload);
        return;
      }
      if (!state.ready && !(await this.ensureState(state)).ready) {
        if (state.initializationRetryable) {
          await this.enqueuePendingMessage(state, payload);
        }
        return;
      }
      if (state.hasPendingWrites) {
        await this.enqueuePendingMessage(state, payload);
        return;
      }
      const response = await this.client.addMessage(
        state.ovSessionId,
        payload,
        state.config.peerId,
      );
      this.reportWriteResult(state, "capture", response, "/api/v1/sessions/{session_id}/messages");
      if (isRetryableFailure(response)) {
        await this.enqueuePendingMessage(state, payload);
      }
    });
```

</details>

**依据 4 · 源码核查**：[examples/dsh-memory-plugin/runtime.mjs:218-250](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/runtime.mjs#L218-L250)

提交边界及失败排队。

<details>
<summary>查看原文（33行）</summary>

```text
  maybeCommit(session, event) {
    // DSH appends compaction/start before it summarizes and rewrites history,
    // so commit there regardless of the threshold, like PreCompact elsewhere.
    const boundary = event.type === "compaction/start";
    if (event.type !== "turn/end" && !boundary) return;
    const state = this.stateFor(session);
    if (!isCaptureEnabled(state.config)) return;
    this.enqueueWrite(state, async () => {
      if (state.hasPendingWrites) return;
      if (!state.ready && !(await this.ensureState(state)).ready) return;
      if (!boundary) {
        const metadata = await this.client.getSession(
          state.ovSessionId,
          state.config.peerId,
        );
        if (Number(metadata?.pending_tokens || 0) < state.config.commitTokenThreshold) return;
      }
      const response = await this.client.commitSession(
        state.ovSessionId,
        state.config.peerId,
      );
      const stage = boundary ? "compaction_commit" : "commit";
      this.reportWriteResult(state, stage, response, "/api/v1/sessions/{session_id}/commit");
      this.log(stage, {
        sessionId: state.ovSessionId,
        ok: response.ok,
        trace_id: response.result?.trace_id || response.traceId,
        error: response.ok ? undefined : response.error?.message || response.error?.code,
      });
      if (isRetryableFailure(response)) {
        await this.enqueueFinalCommit(state, { keep_recent_count: 0 });
      }
    });
```

</details>

**依据 5 · 源码核查**：[examples/dsh-memory-plugin/runtime.mjs:419-468](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/runtime.mjs#L419-L468)

后台重试和停止定时器分支。

<details>
<summary>查看原文（50行）</summary>

```text
  async drainTick() {
    if (this.drainRunning) return;
    this.drainRunning = true;
    try {
      const pending = await listPending();
      if (pending.length > 0) {
        const health = await this.client.healthResult();
        if (!health.ok) {
          // Only the flip into the outage is logged, not every 60s probe.
          if (this.drainHealth !== false) {
            this.log("drain_health_down", { status: health.status || 0 });
          }
          this.drainHealth = false;
        } else {
          if (this.drainHealth === false) {
            this.log("drain_health_restored", {});
          }
          this.drainHealth = true;
          await this.replayPendingQueue({ consumeRetries: false });
        }
      }
      for (const state of this.states.values()) {
        await this.refreshPendingState(state);
      }
    } finally {
      this.drainRunning = false;
    }
  }

  /**
   * Start the background drainer. The interval is fixed per process; each tick
   * is single-flight, so a slow replay run never overlaps the next one.
   */
  startDrainer() {
    if (this.drainTimer) return this.drainTimer;
    const parsed = parseInt(process.env.OPENVIKING_PENDING_DRAIN_INTERVAL_MS || "", 10);
    const intervalMs = Number.isFinite(parsed) && parsed > 0 ? parsed : 60000;
    this.drainTimer = setInterval(() => {
      this.drainPromise = this.drainTick().catch(error => this.log("drain_error", {
        error: error instanceof Error ? error.message : String(error),
      }));
    }, intervalMs);
    this.drainTimer.unref?.();
    return this.drainTimer;
  }

  stopDrainer() {
    if (!this.drainTimer) return;
    clearInterval(this.drainTimer);
    this.drainTimer = null;
```

</details>

**依据 6 · 源码核查**：[examples/memory-plugin-shared/lib/pending-queue.mjs:368-390](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/memory-plugin-shared/lib/pending-queue.mjs#L368-L390)

共享队列定义不消耗瞬时失败重试额度的选项。

<details>
<summary>查看原文（23行）</summary>

```text
 * Replay pending entries. Call this during session-start when the server is
 * healthy. Each run processes at most OPENVIKING_PENDING_REPLAY_LIMIT items so
 * a just-recovered server is not hit with an unbounded replay burst.
 *
 * @param {Function} fetchJSON - the configured fetchJSON from makeFetchJSON
 * @param {Function} log - logger function
 * @param {object} [options]
 * @param {boolean} [options.consumeRetries=true] - when false, retryable
 *   failures release their claim instead of incrementing the retry count, so
 *   a background drainer can keep retrying a transient failure without
 *   burning the session-start retry budget. Exhausted and non-retryable
 *   entries are deleted exactly as in the default mode.
 * @returns {{ replayed: number, failed: number, skipped: number, deferred: number }}
 */
export async function replayPending(fetchJSON, log, options = {}) {
  const consumeRetries = options.consumeRetries !== false;
  const pending = await listPending();

  if (pending.length === 0) {
    return { replayed: 0, failed: 0, skipped: 0, deferred: 0 };
  }

  const replayLimit = getReplayLimit();
```

</details>

#### 缺口

- 已排队记录在停用、重启、永久拒绝和远端不同响应下的最终状态未验
  **影响**：无法从页面开关或健康响应判断所有数据已清理
  **进一步探讨**：用虚构会话及单独状态目录断续连接对照远端记录和本地待发。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样确定保留的决策真能帮助交接并知道何时退出？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

首次试用用仅有公开或虚构内容的独立工作区和服务端账户。和项目笔记加手动查找的基线对照，分别核对机制有没有让人更快找到正确决定、能否追溯原记录，以及关闭后有没有新的或重放的发送。持续使用成本包括服务、模型用量、检索预算、会话审阅和脱敏；失败时还需检查本地积压与服务端结果，不以日志中显示队列已清空替代内容验证。可试验把最近召回来源和分阶段未发状态放入操作者的可核实读回，比较其对错误追溯和退出耗时的影响。若无增益或引入新的隐私暴露，仍保留原始项目笔记，并退出自动写回。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/runtime.mjs:137-166](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/runtime.mjs#L137-L166)

召回可按来源、会话和模型选项区分。

<details>
<summary>查看原文（30行）</summary>

```text
  async recallMessage(agent, messages, signal) {
    const state = await this.initialize(agent);
    if (!state.ready || !isRecallEnabled(state.config)) return null;
    const query = promptText(messages);
    if (!query || query.length < state.config.minQueryLength) return null;
    if (signal?.aborted) return null;
    const runCompressor = ["client", "auto"].includes(state.config.recallRewrite)
      ? createRecallCompressor(agent, state.config, signal) : null;
    const cacheId = createHash("sha256").update(JSON.stringify([
      state.config.baseUrl, state.config.account, state.config.user, state.config.apiKey,
      state.config.peerId, state.ovSessionId, agent.options?.provider,
      state.config.recallCompressModel || agent.options?.model,
      state.config.recallCompressThinking,
    ])).digest("hex");
    const block = await buildRecallBlock(
      (path, init, options) => this.client.fetchJSON(path, init, options),
      state.config,
      query,
      {
        runCompressor,
        localCompressorAvailable: Boolean(runCompressor),
        digestCachePath: join(stateDir(), `dsh-recall-${cacheId}.json`),
        actorPeerId: state.config.peerId,
        legacyPeerId: state.config.legacyPeerId,
        sessionId: state.ovSessionId,
        excludeUris: state.config.recallExcludeUris,
        log: (stage, data) => this.log(stage, data),
      },
    );
    return block && !signal?.aborted ? pluginMessage(block, { form: "recall" }) : null;
```

</details>

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/runtime.mjs:381-395](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/runtime.mjs#L381-L395)

队列耗尽会切回直接发送，仅用状态日志表示。

<details>
<summary>查看原文（15行）</summary>

```text
  async refreshPendingState(state) {
    const wasPending = state.hasPendingWrites;
    const pending = (await listPending()).filter(
      item => item.entry?.sessionId === state.ovSessionId,
    );
    state.hasPendingWrites = pending.length > 0;
    state.pendingCreatedAt = pending.reduce(
      (latest, item) => Math.max(latest, Number(item.entry?.createdAt || 0)),
      state.pendingCreatedAt,
    );
    // Only the flip back to direct sends is logged: the recovery moment that
    // proves the drainer worked, once per outage.
    if (wasPending && !state.hasPendingWrites) {
      this.log("pending_cleared", { sessionId: state.ovSessionId });
    }
```

</details>

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/runtime.mjs:419-442](https://github.com/volcengine/OpenViking/blob/351cfa8480a74b00d52dbf9323d96594a4012869/examples/dsh-memory-plugin/runtime.mjs#L419-L442)

后台排空和再启动条件构成退出检查项。

<details>
<summary>查看原文（24行）</summary>

```text
  async drainTick() {
    if (this.drainRunning) return;
    this.drainRunning = true;
    try {
      const pending = await listPending();
      if (pending.length > 0) {
        const health = await this.client.healthResult();
        if (!health.ok) {
          // Only the flip into the outage is logged, not every 60s probe.
          if (this.drainHealth !== false) {
            this.log("drain_health_down", { status: health.status || 0 });
          }
          this.drainHealth = false;
        } else {
          if (this.drainHealth === false) {
            this.log("drain_health_restored", {});
          }
          this.drainHealth = true;
          await this.replayPendingQueue({ consumeRetries: false });
        }
      }
      for (const state of this.states.values()) {
        await this.refreshPendingState(state);
      }
```

</details>

#### 缺口

- 有效召回、误召及核对时间无同任务比较
  **影响**：试用条件无法推出常态上线
  **进一步探讨**：让两名维护者在相同任务中按固定出处卡片比对正确率和核对时间。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

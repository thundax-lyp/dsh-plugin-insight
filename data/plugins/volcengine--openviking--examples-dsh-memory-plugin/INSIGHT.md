# OpenViking Memory

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8e7f05f](https://github.com/volcengine/OpenViking/tree/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin)

<!-- BEGIN META -->
[![GitHub ★ 43,789](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43%2C789&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/volcengine/OpenViking) [![npm 30d 39,078](https://img.shields.io/static/v1?label=npm+30d&message=39%2C078&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@openviking/dsh-memory-plugin) [![最新发布 2026-12-16](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-16&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@openviking/dsh-memory-plugin)
<!-- END META -->

> **功能**：为 DSH 提供会话捕获、记忆召回及 OpenViking 工具接入。

> **亮点**：把召回放在模型进入步骤之前，保留其他插件的决策字段，减少手工复制摘要的环节。[Q01](#research-q01)

> **主要限制**：会话等待结束时，远端是否真的保存了决策？阶段异常可能只留下调试日志，切换只读也不会撤销旧记录。[Q02](#research-q02)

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
  - [Q01 · 哪些输入会产生可见召回？](#detail-section-11)
  - [Q02 · 只读和关闭能否替代清除？](#detail-section-12)
  - [Q03 · 怎样核对分发与退出成本？](#detail-section-13)
  - [Q04 · 如何检验交接凭据？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护者跨会话接手项目时可在提问中找回已有决策。[Q01](#research-q01)

仓库交接文件便于审定来源，需手动更新。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 自动召回 | 接续已有决策 | 需要可达服务和有效输入 |
| 会话捕获 | 传递事件 | 只读或关闭时受限 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 0.1.7-rc.2 起的兼容 0.x 与匹配 peer | 必需 | 提供会话服务 | 旧宿主可能停用 |
| Node ^22.19.0 或 ≥24 | 必需 | 执行适配器 | 新宿主可能要求 ≥24.9 |
| 支持用户别名的 OpenViking | 召回必需 | 存储和查询 | 无法核对历史 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 安装 | 管理员核对发行包与配置 | 检查共享模块齐全 |
| 加载 | 启动隔离服务和宿主 | 验证会话身份 |
| 核对 | 维护者在两个目录交叉提问 | 逐条比对回读 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 服务与存储 | 配置身份 | 价格未知 |
| 持续使用 | 请求与模型资源 | 审核来源 | 命中率未测 |
| 失败恢复 | 回读开销 | 检查待发历史 | 清理耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 召回 | 有条件追加上下文 | 准确性 |
| 捕获 | 等待会话任务 | 服务持久化 |

> **思考**：会话等待结束时，远端是否真的保存了决策？阶段异常可能只留下调试日志，切换只读也不会撤销旧记录。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把召回放在模型进入步骤之前，保留其他插件的决策字段，减少手工复制摘要的环节。[Q01](#research-q01)

目录缓存减少重复配置解析，缺目录时进程默认值可能不符预期。

<a id="detail-section-5"></a>

### 1.4 主要限制

会话等待结束时，远端是否真的保存了决策？阶段异常可能只留下调试日志，切换只读也不会撤销旧记录。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在双身份隔离环境使用合成记录，若来源混淆即关闭并按服务策略核查残留。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

事件适配有源码支持，交接正确率待测。

- 已检查：作者 README、包清单、源码路径 examples/dsh-memory-plugin/package.json、examples/dsh-memory-plugin/cordis.patch.yml、examples/dsh-memory-plugin/decode.mjs、examples/dsh-memory-plugin/host.mjs、examples/agent-hook-plugin/lib/flow/index.mjs、examples/agent-hook-plugin/lib/flow/prompt.mjs、examples/dsh-memory-plugin/index.mjs、examples/dsh-memory-plugin/README.md、examples/memory-plugin-shared/sync.mjs 及固定范围 inventory；组件：examples/dsh-memory-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅检查源码及共享上游，未验证实发包、服务和桌面端。
- 下一步：以只读切换和服务断线检验状态提示是否降低误判。

**分析版本**

- **仓库**：[volcengine/OpenViking](https://github.com/volcengine/OpenViking)
- **版本号**：1.0.8（[固定提交 8e7f05f](https://github.com/volcengine/OpenViking/tree/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可对照展示工作目录、缓存与服务回读，检验维护者能否更快辨认旧决策。[Q04](#research-q04)

以只读切换和服务断线检验状态提示是否降低误判。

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

[![Issue 未关闭 593](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=593&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 330](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=330&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 229](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=229&color=737b86&logo=github)](https://github.com/volcengine/OpenViking/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断多项目维护者能否在保留会话控制的条件下接续项目决策。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些输入会产生可见召回？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

反复在不同会话接手同一仓库的维护者，可在正常提问时带回之前的决策。相比手贴交接摘要，新增的是宿主在进入模型步骤前取最终消息批次，过滤工具与合成消息，从用户输入提取查询。共享逻辑按提示摘要复用已有块，或请求召回后与其他上下文合并。宿主只在有输出、未取消且策略仍允许时追加消息，保留原决策字段。纯工具批次不会经此路径查询。算法和服务来自上游，手写摘要在需要精确引用提交时仍更可控。合格交接应能在新会话找回正确决策并指向原记录，不能只看多了一段文本。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/package.json:36-40](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/package.json#L36-L40)

补丁入口。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
```

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/cordis.patch.yml:1-3](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/cordis.patch.yml#L1-L3)

运行时挂载。

```text
- insert:
    - id: openviking-memory-runtime
      name: '@openviking/dsh-memory-plugin'
```

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/decode.mjs:24-37](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/decode.mjs#L24-L37)

筛选输入。

<details>
<summary>查看原文（14行）</summary>

```text
function isUserInput(message) {
  if (!message || message.role !== "user") return false;
  if (message.source?.kind === "tool") return false;
  return !isSyntheticUserMessage(message);
}

export function promptText(messages) {
  return (messages || [])
    .filter(isUserInput)
    .map(message => extractTextFromPayload(message))
    .filter(Boolean)
    .join("\n\n")
    .trim();
}
```

</details>

**依据 4 · 源码核查**：[examples/dsh-memory-plugin/host.mjs:56-65](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/host.mjs#L56-L65)

事件映射至共享阶段。

<details>
<summary>查看原文（10行）</summary>

```text
  events: {
    "agent/created": "start",
    "agent/pre-step": "prompt",
    "session/event": "turnEnd",
    // DSH appends compaction/start before it summarizes and rewrites history.
    "compaction/start": "compactSoon",
    "session/dispose": "end",
    "tools/pre-execute": "toolCall",
  },
  budgets: { "session/dispose": 3000 },
```

</details>

**依据 5 · 源码核查**：[examples/agent-hook-plugin/lib/flow/index.mjs:130-142](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/agent-hook-plugin/lib/flow/index.mjs#L130-L142)

跳过条件及召回和捕获分流。

<details>
<summary>查看原文（13行）</summary>

```text
  const skip = read.skip
    || (cfg.enabled === false && "disabled")
    || (cfg.configured === false && "unconfigured")
    || (isBypassed(cfg, { sessionId: nativeId, cwd }) && "bypass")
    || (child && cfg.skipSubagentSessions && "subagent");
  let output = {};
  if (skip) {
    log("skip", { reason: skip });
    ctx.outcome.skip = skip;
  } else if (stage === "start") output = await sessionStart(ctx);
  else if (stage === "prompt") output = await promptSubmit(ctx);
  else if (stage === "compacted") output = await sessionCompacted(ctx);
  else output = await capture(ctx);
```

</details>

**依据 6 · 源码核查**：[examples/agent-hook-plugin/lib/flow/prompt.mjs:62-85](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/agent-hook-plugin/lib/flow/prompt.mjs#L62-L85)

缓存、检索与上下文组装。

<details>
<summary>查看原文（24行）</summary>

```text
    const recall = async () => {
      if (state.promptHash === promptHash && state.recallBlock) return state.recallBlock;
      const details = await recallDetailsForPrompt(ctx.fetchJSON, ctx.cfg, prompt, ctx.cwd, ctx.log, {
        sessionId: ctx.sessionId,
        peer: ctx.peer,
        strictPeerScope: counterpart || host.facts?.strictPeerScope,
        runCompressor: await host.compress?.(ctx.cfg, ctx.log, ctx),
      }).catch((error) => {
        logError("recall", error);
        return { block: "", stage: "error" };
      });
      ctx.outcome.recall = { ...details, block: undefined, latencyMs: Date.now() - now };
      return details.block || null;
    };
    const [profileBlocks, archive, recallBlock] = await Promise.all([
      profiles(),
      state.archivePending
        ? archiveBlock(ctx, Math.floor((Number(ctx.cfg.sessionStartMaxBytes) || 0) / 2), true).catch(() => "")
        : "",
      recall(),
    ]);
    parts.push(...profileBlocks);
    if (archive) parts.push(contextBlock("session-start", archive));
    if (recallBlock) parts.push(recallBlock);
```

</details>

**依据 7 · 源码核查**：[examples/dsh-memory-plugin/host.mjs:103-104](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/host.mjs#L103-L104)

输出变为插件消息。

```text
    if (!output.context) return null;
    return pluginMessage(output.context, { form: event === "agent/created" ? "instructions" : "recall" });
```

**依据 8 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:206-222](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/index.mjs#L206-L222)

追加前复核策略。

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

#### 缺口

- 相同问题命中缓存时能否及时反映新决策未测。
  **影响**：可能带回旧结论。
  **进一步探讨**：更新决策后重复同一问题，对照新旧会话结果。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 只读和关闭能否替代清除？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

只读保留查询，关闭会在步前移除本组件注入的消息。适配器按会话目录缓存配置，目录缺失退回进程目录，不能把项目名当成隔离证明。正常事件进入捕获，处置也有结束阶段。只读屏蔽写事件并禁用自动捕获和轮次同步，还会在宿主支持 guard 时检查工具策略。切换不会删除此前发出的记录。阶段异常被记入调试日志并转成空结果，flush 只等待当前会话的进行中任务，因而正常返回不能证明服务端已保存。复用这个按会话跟踪任务的做法时，必须另建服务确认标准。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:20-35](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/index.mjs#L20-L35)

写事件、缓存和默认策略。

<details>
<summary>查看原文（16行）</summary>

```text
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

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:70-84](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/index.mjs#L70-L84)

工具级策略检查。

<details>
<summary>查看原文（15行）</summary>

```text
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
          }));
```

</details>

**依据 3 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:152-174](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/index.mjs#L152-L174)

工作目录、只读限制、异常处理和处置。

<details>
<summary>查看原文（23行）</summary>

```text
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
    return pending;
  };
  const open = new Map();
  const end = session => (open.delete(session.id) ? run("session/dispose", session) : undefined);
  ctx.effect(() => () => Promise.all([...open.values()].map(end)), "openvikingMemory.endSessions()");
```

</details>

**依据 4 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:224-233](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/index.mjs#L224-L233)

捕获条件及等待集合。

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

**依据 5 · 作者声明**：[examples/dsh-memory-plugin/README.md:187-187](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/README.md#L187-L187)

作者说明既有记录保留。

```text
- Switching a session from `normal` to `read-only` or `off` mid-session takes effect immediately for all **subsequent** turns, tool calls, commits, and spawned child sessions. **It does not retroactively delete** messages already captured to the OpenViking server or already queued in `~/.openviking/pending/` prior to the switch.
```

#### 缺口

- 切换时在途请求与服务端最终内容未比对。
  **影响**：不能承诺切换立即清除。
  **进一步探讨**：在隔离服务记录切换前后的标记，分别检查本地待发和远端历史。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样核对分发与退出成本？

**研究主题**：效果与总成本、采用判断、依赖、兼容与流程

#### 完整回答

仅适合有可控服务的团队做合成试验。清单通过预打包同步引入共享实现，直接取子目录可能缺少文件。CLI 与桌面配置分开，宿主提供匹配的 peer；需确认 Node、服务可达及用户目录别名支持。管理员用两个独立身份和目录放入不同决策，维护者在新会话逐条对照服务记录。若串用或来源不清，立即关闭，停用对应配置的插件，核查待发与远端保留，再回到仓库交接文档。按一次正确接续分摊服务存储、模型与请求用量，单独记录配置、复核和清理时间。低频项目难摊薄服务维护。

#### 证据与依据

**依据 1 · 源码核查**：[examples/dsh-memory-plugin/package.json:41-42](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/package.json#L41-L42)

打包前同步。

```text
  "scripts": {
    "prepack": "node ../memory-plugin-shared/sync.mjs",
```

**依据 2 · 源码核查**：[examples/memory-plugin-shared/sync.mjs:8-18](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/memory-plugin-shared/sync.mjs#L8-L18)

共享源和传递依赖。

<details>
<summary>查看原文（11行）</summary>

```text
export const ROOT = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
export const SHARED_DIR = join(ROOT, "examples", "agent-hook-plugin", "lib");

// What a plugin ships equals what it imports, and neither side is written down.
// Hand-kept lists were the drift: a group named after one harness got spread
// into another's, and modules nobody imported ended up vendored into four
// directories while a module somebody did import went missing and became an
// ERR_MODULE_NOT_FOUND on the first hook of a fresh install. Each target below
// only says where its code lives, where its copies go, and whether the copies
// have to be committed; the file set is the transitive closure of what that
// code actually imports.
```

</details>

**依据 3 · 源码核查**：[examples/memory-plugin-shared/sync.mjs:42-45](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/memory-plugin-shared/sync.mjs#L42-L45)

子目录不提交同步副本。

```text
    root: join(ROOT, "examples", "dsh-memory-plugin"),
    dir: join(ROOT, "examples", "dsh-memory-plugin", "shared"),
    committed: false,
  },
```

**依据 4 · 作者声明**：[examples/dsh-memory-plugin/README.md:5-5](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/README.md#L5-L5)

服务别名要求。

```text
> **Requires an OpenViking server with `viking://~` home-alias support.** Recall targets the caller's own context space through `viking://~/memories` and `viking://~/skills`; the uid-less `viking://user/memories` shorthand is rejected by newer servers.
```

**依据 5 · 作者声明**：[examples/dsh-memory-plugin/README.md:40-42](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/README.md#L40-L42)

桌面安装和卸载独立。

```text
Desktop keeps its plugins in a reserved `desktop` profile under `${DSH_HOME:-$HOME/.dsh}/profiles/desktop`, separate from the CLI's profiles. The bundle runs there unchanged; only the way it gets installed differs.

- **Plugins page** (macOS and Windows, manual): Plugins → Add plugin → enter `@openviking/dsh-memory-plugin` → Install, then turn it on if its switch is off. The page does not ask for OpenViking credentials, so write `~/.openviking/ovcli.conf` yourself first. Uninstall from the same page. The page shows [`docs/DETAIL.md`](docs/DETAIL.md) ([`DETAIL.zh.md`](docs/DETAIL.zh.md) in Chinese) as the plugin's detail document, through `meta.detail` in `locale/*.json`.
```

**依据 6 · 作者声明**：[examples/dsh-memory-plugin/README.md:57-61](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/README.md#L57-L61)

运行时及宿主依赖。

```text
- `@deepseek-ai/dsh` `0.1.7-rc.2` or later, below `1.0.0` (see [DSH version compatibility](#dsh-version-compatibility))
- Node.js `^22.19.0` or `>=24` for the bundle itself. The host decides in practice: DSH `0.2.1-rc.2` and later need Node.js `>=24.9`, and Desktop ships its own runtime, so it needs no system Node.js.
- A reachable OpenViking server

The bundle has no runtime npm dependencies. Its message structures come from `createUserMessage` (`@deepseek-ai/dsh-llm`), its tool surface from `@deepseek-ai/dsh-mcp-client`, and its skill provider from `@deepseek-ai/dsh-skill-filesystem` — peerDependencies that DSH itself already installs. Keep those packages in the host installation rather than adding individual DSH core packages to the profile. DSH initializes profiles with `nodeLinker: hoisted` and `autoInstallPeers: false`, then makes the host packages available through its module fallback at boot. A missing-peer warning during `dsh plugin add` alone does not prove startup is broken.
```

#### 缺口

- 实发包内容、对接成本与服务保留期限未核验。
  **影响**：不建议引入真实项目记录。
  **进一步探讨**：核对安装包、服务政策和按月账单，与手工交接工时并列。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何检验交接凭据？

**研究主题**：新假设与验证

#### 完整回答

可试验在交接时分别显示实际目录、当前策略、缓存命中和服务端回读状态。相比单个同步成功提示，这可帮助区分旧召回、写入关闭与尚未确认三种情况。服务回读必须按当前身份独立取得，不能由插件完成等待推断。若团队已经逐次核对服务历史，新增面板可能只增加注意力负担。

#### 证据与依据

**依据 1 · 源码核查**：[examples/agent-hook-plugin/lib/flow/prompt.mjs:62-65](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/agent-hook-plugin/lib/flow/prompt.mjs#L62-L65)

缓存可绕过重新查询。

```text
    const recall = async () => {
      if (state.promptHash === promptHash && state.recallBlock) return state.recallBlock;
      const details = await recallDetailsForPrompt(ctx.fetchJSON, ctx.cfg, prompt, ctx.cwd, ctx.log, {
        sessionId: ctx.sessionId,
```

**依据 2 · 源码核查**：[examples/dsh-memory-plugin/index.mjs:231-233](https://github.com/volcengine/OpenViking/blob/8e7f05fa57a6fbc9020e4d8e9b5739aab1df9524/examples/dsh-memory-plugin/index.mjs#L231-L233)

等待没有回读。

```text
  ctx.on("session/flush", async session => {
    await Promise.all(inFlight.get(session.id) || []);
  });
```

#### 缺口

- 能否减少误判尚未知。
  **影响**：不作为既有功能推荐。
  **进一步探讨**：在缓存过期、切换只读和断线三种条件下盲评误判率与耗时，误判不降或泄露其他项目标识即停止。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

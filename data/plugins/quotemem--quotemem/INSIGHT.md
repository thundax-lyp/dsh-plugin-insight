# QuoteMem

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[1deda53](https://github.com/QuoteMem/QuoteMem/tree/1deda53e33714e8921268976e48ae34072495497)

<!-- BEGIN META -->
[![GitHub ★ 39](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=39&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/QuoteMem/QuoteMem) [![npm 30d 1,057](https://img.shields.io/static/v1?label=npm+30d&message=1%2C057&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/quotemem) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/quotemem)
<!-- END META -->

> **功能**：通过自动记忆、显式工具和技能为 DSH 会话提供长期记忆接入。

> **亮点**：将历史上下文插到用户问题之前，减少手工搬运。[Q01](#research-q01)

> **主要限制**：只改配置关闭捕获，手工写入仍可能隐藏，留下两头都不能保存的状态。[Q02](#research-q02)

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
  - [Q01 · 回忆和保存分别在何时触发？](#detail-section-11)
  - [Q02 · 关掉自动保存会恢复手工入口吗？](#detail-section-12)
  - [Q03 · 怎样核验接续成功？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：持续维护项目的人要在新会话找回前几轮决定。

手工维护交接说明并粘贴。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力|主要用途|使用条件与边界 |
| ---|---|--- |
| 自动回忆|注入历史上下文|依赖服务 |
| 捕获控制|协调自动和显式保存|配置可能分歧 |

#### 启动与依赖

| 依赖或条件|是否必需|用途|缺失或不满足时 |
| ---|---|---|--- |
| Node 与独立记忆服务|工具需要|提供持久化|宿主仍可启动 |
| 会话和模型服务|自动回忆需要|插入上下文|可能直接放行 |

#### 启动步骤

| 步骤|执行者与动作|成功判据或失败处理 |
| ---|---|--- |
| 准备|建立独立测试账户|只用虚构信息 |
| 加载|核对环境和工具列表|确认捕获模式一致 |
| 检查|跨会话查询后删除|重启后核对 |
| 退出|停用自动模块及工具桥|另行核实服务记录 |

#### 成本

| 阶段|现金与资源成本|人工与时间投入|已知条件与未知项 |
| ---|---|---|--- |
| 首次使用|独立服务费用未知|核对账户与授权|准备时间未知 |
| 持续使用|后台存储与上下文|核实记忆来源|每次价格未知 |
| 失败恢复|残留保存量未知|检查漏写并清理|删除效果未测 |

#### 效果

| 效果项|当前证据支持|尚不能确定 |
| ---|---|--- |
| 上下文接续|按会话插入返回内容|检索完整性未知 |

> **思考**：只改配置关闭捕获，手工写入仍可能隐藏，留下两头都不能保存的状态。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将历史上下文插到用户问题之前，减少手工搬运。[Q01](#research-q01)

串行队列隔离会话顺序，跨进程配置仍需统一。

<a id="detail-section-5"></a>

### 1.4 主要限制

只改配置关闭捕获，手工写入仍可能隐藏，留下两头都不能保存的状态。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察，仅用虚构记录核验保存和删除，未核清前沿用手写交接。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

开关分歧可由源码解释，真实持久化和提示效果未知。

- 已检查：作者 README、包清单、源码路径 package.json、integrations/dsh/index.cjs、integrations/dsh/cordis.patch.yml、integrations/dsh/automem.mjs、integrations/core/hooks.mjs、integrations/core/config.mjs、integrations/dsh/server.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：聚焦宿主接线，未核服务端记忆真实性。
- 下一步：分配置矩阵比较跨会话漏写率。

**分析版本**

- **仓库**：[QuoteMem/QuoteMem](https://github.com/QuoteMem/QuoteMem)
- **版本号**：0.6.5（[固定提交 1deda53](https://github.com/QuoteMem/QuoteMem/tree/1deda53e33714e8921268976e48ae34072495497)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同时展示两个进程的保存模式，可能减少错误判断。[Q03](#research-q03)

分配置矩阵比较跨会话漏写率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 31 | 10366 | — | — | 99550 |
| .mjs | example | 2 | 335 | 291 | 26 | — |
| .md | example | 1 | 170 | — | — | 1341 |
| .mjs | source | 235 | 104407 | 70419 | 28524 | — |
| .mjs | test | 47 | 24531 | 21210 | 2197 | — |
| .js | source | 114 | 91690 | 74004 | 12240 | — |
| .cjs | source | 1 | 30 | 20 | 8 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/QuoteMem/QuoteMem/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/QuoteMem/QuoteMem/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/QuoteMem/QuoteMem/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：跨会话接续时，自动记忆能否可靠替代显式保存？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 回忆和保存分别在何时触发？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

经常跨会话延续项目的人原本要自己粘贴历史说明。根包将自动模块与独立工具桥一起挂载。主步骤收到用户文本时，按会话串行调用记忆核心，有结果才在用户消息前插入上下文，超时或没有构造服务仍放行。启用捕获后，回合结束事件会送交回复处理，未完成也可能涉及用户发言，不能把中止当成未记录。核心会排队处理，实际可检索时间仍需查服务。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:5-9](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/package.json#L5-L9)

根包声明用途与入口。

```text
  "description": "Auditable long-term memory for agents: every memory keeps its exact source quote, updates are versioned, and forgetting is confirmed.",
  "main": "integrations/dsh/index.cjs",
  "exports": {
    ".": "./integrations/dsh/index.cjs",
    "./dsh": "./integrations/dsh/index.cjs",
```

**依据 2 · 源码核查**：[package.json:110-113](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/package.json#L110-L113)

补丁路径。

```text
  "dsh": {
    "bundle": {
      "patch": "./integrations/dsh/cordis.patch.yml"
    }
```

**依据 3 · 源码核查**：[integrations/dsh/index.cjs:16-19](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/index.cjs#L16-L19)

各模块路径。

```text
  patch: path.join(__dirname, 'cordis.patch.yml'),
  autoMemory: path.join(__dirname, 'automem.mjs'),
  mcpServer: path.join(__dirname, 'server.mjs'),
  skillsDir: path.join(__dirname, 'skills'),
```

**依据 4 · 源码核查**：[integrations/dsh/cordis.patch.yml:42-47](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/cordis.patch.yml#L42-L47)

自动挂载。

```text
    - id: quotemem-automem
      # Automatic memory, a native plugin: silent recall before a memory
      # question, silent capture every few turns and silent forget of a
      # "forget …" request. The path resolves beside this file in both the
      # npm package and a Git install.
      name: './automem.mjs'
```

**依据 5 · 源码核查**：[integrations/dsh/automem.mjs:320-332](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/automem.mjs#L320-L332)

串行调用与回退。

<details>
<summary>查看原文（13行）</summary>

```text
    // One DSH turn may take steering messages in later steps; each user batch
    // is its own recorded turn, and a re-run of the same step records nothing.
    const turn = Number.isInteger(payload?.turn) ? `${payload.turn}.${payload.step ?? 0}` : null;
    const work = serial(key, () => memory.prompt({ session: key, turn, text, time: Date.now() }));
    // A prompt may first wait for a queued forget before it recalls.
    const budget = Math.max(settings.recallTimeoutMs + memory.forgetWaitMs, settings.forgetTimeoutMs) + 2000;
    const result = await bounded(work, budget, [payload?.signal, life.signal], null);
    if (!result?.context) return decision;
    if (typeof host?.createUserMessage !== 'function') {
      const loaded = await bounded(hostReady, 1000, [payload?.signal], null);
      if (typeof loaded?.createUserMessage !== 'function') {
        log.warnOnce('no-llm', 'recall and forget notes are off: @deepseek-ai/dsh-llm could not be loaded');
        return decision;
```

</details>

**依据 6 · 源码核查**：[integrations/dsh/automem.mjs:338-351](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/automem.mjs#L338-L351)

上下文插入。

<details>
<summary>查看原文（14行）</summary>

```text
    const message = host.createUserMessage({
      content: [{ type: 'text', text: result.context }],
      source: { kind: 'plugin:quotemem', form: 'recall' },
    });
    const at = decision.messages.findIndex((m) => m?.source?.kind === 'user');
    return { ...decision, messages: [...decision.messages.slice(0, at), message, ...decision.messages.slice(at)] };
  }
  instance.preStep = preStep;

  ctx.on('agent/pre-step', async (payload, next) => {
    const decision = await next();
    try {
      return await preStep(payload, decision);
    } catch (error) {
```

</details>

**依据 7 · 源码核查**：[integrations/dsh/automem.mjs:419-436](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/automem.mjs#L419-L436)

结束与排除分支。

<details>
<summary>查看原文（18行）</summary>

```text
      s.reply = null;
      if (USER_TURN_ENDS.has(kind)) {
        // A turn the user stopped, or one that hit an error or the token
        // ceiling, still carries what the user said.
        serial(key, () => memory.reply({ session: key, text: reply, completed: kind === 'completed' })).catch(() => {});
      } else {
        // Blocked turns and the synthetic closers of crashed or forked logs
        // are not captured.
        serial(key, () => memory.update(memory.sessionId(key), (state) => { state.open = null; })).catch(() => {});
      }
      idleLater();
    }
  };

  if (settings.captureEvery > 0) {
    ctx.on('session/event', (session, event) => {
      try {
        onEvent(session, event);
```

</details>

**依据 8 · 源码核查**：[integrations/core/hooks.mjs:1176-1191](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/core/hooks.mjs#L1176-L1191)

更新与队列。

<details>
<summary>查看原文（16行）</summary>

```text
  async reply({ session, turn = null, text = null, time, completed = true, exact = false, transcript = null }) {
    try {
      const sessionId = this.sessionId(session);
      await this.update(sessionId, (state) => {
        // A reply that names a credential, whichever turn it ends (commit).
        if (typeof text === 'string' && namesSecret(text)) state.secretAt = Date.now();
        // An earlier turn superseded long enough ago is saved first.
        this.enqueue(this.commitDue(state));
        // An earlier turn still running beside the open one: only it is saved.
        const index = turn === null || turn === undefined ? -1 : runningOf(state).findIndex((t) => t.turn === String(turn));
        if (index >= 0) {
          this.supersede(state, index, transcript);
          this.enqueue(this.commitRunning(state, index, { reply: completed ? text : null, time, completed }));
          return;
        }
        if (!state.open) return;
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 关掉自动保存会恢复手工入口吗？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

只改配置行不保证恢复。补丁为工具桥传入自动标记，工具桥根据环境判断是否隐藏添加工具；自动模块另读配置。若只在配置中关掉收集，核心明确给出警告，而工具调用仍被挡住。应统一启动环境并核对实际工具清单。工具桥即使启动失败也不阻止宿主启动，因此能聊天也不证明记忆可用。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/cordis.patch.yml:3-14](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/cordis.patch.yml#L3-L14)

依赖 Node 与既有服务。

<details>
<summary>查看原文（12行）</summary>

```text
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: quotemem
        transport: stdio
        # Runs this bundle's server.mjs with `node` from PATH. The bundle entry
        # (index.cjs, installed in the profile directory, ctx.baseUrl) gives its path.
        # The server talks to a QuoteMem service that is already running
        # (`quotemem serve`) and reads QUOTEMEM_URL, QUOTEMEM_TOKEN_FILE and the
        # other QUOTEMEM_* variables from the environment DSH starts with; for a
        # service on this computer it reads the service's own token file.
        command: !!js process.env.QUOTEMEM_NODE || 'node'
        args: !!js "[process.env.QUOTEMEM_MCP_SERVER || process.getBuiltinModule('node:module').createRequire(new URL('package.json', ctx.baseUrl))('quotemem').mcpServer]"
```

</details>

**依据 2 · 源码核查**：[integrations/dsh/cordis.patch.yml:24-33](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/cordis.patch.yml#L24-L33)

环境和失败策略。

<details>
<summary>查看原文（10行）</summary>

```text
        env: !!js "Object.assign(Object.fromEntries(Object.entries(process.env).filter(([k, v]) => typeof v === 'string' && k.startsWith('QUOTEMEM_'))), { QUOTEMEM_AUTO: '1' })"
        cwd: !!js process.cwd()
        startupTimeoutMs: 15000
        # A memory write returns only after the memories are searchable; the
        # server's own budget is QUOTEMEM_TIMEOUT_MS (default 30 minutes).
        toolCallTimeoutMs: 1860000
        # The memory tools are optional: DSH still starts if they cannot.
        failOnStartupError: false
        reconnect:
          enabled: false
```

</details>

**依据 3 · 源码核查**：[integrations/core/config.mjs:219-225](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/core/config.mjs#L219-L225)

默认三轮及冲突警告。

```text
  const every = pick('captureEvery', 'QUOTEMEM_CAPTURE_EVERY');
  out.captureEvery = OFF.has(String(every ?? '').trim().toLowerCase()) ? 0 : integer(every, 3, 0, 1000);
  const envEvery = String(env.QUOTEMEM_CAPTURE_EVERY ?? '').trim().toLowerCase();
  if (out.captureEvery === 0 && !(OFF.has(envEvery))) {
    // The MCP server sees only the environment: it keeps quotemem_add hidden.
    out.warnings.push(`capture is off through the ${configName}, so quotemem_add stays hidden; set QUOTEMEM_CAPTURE_EVERY=off instead`);
  }
```

**依据 4 · 源码核查**：[integrations/dsh/server.mjs:184-185](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/server.mjs#L184-L185)

环境开关。

```text
  const every = (env.QUOTEMEM_CAPTURE_EVERY || '').trim().toLowerCase();
  const captureOff = ['0', 'off', 'false', 'no', 'none', 'disabled'].includes(every);
```

**依据 5 · 源码核查**：[integrations/dsh/server.mjs:199-199](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/server.mjs#L199-L199)

自动判断。

```text
    autoCapture: env.QUOTEMEM_AUTO === '1' && !captureOff,
```

**依据 6 · 源码核查**：[integrations/dsh/server.mjs:1392-1393](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/server.mjs#L1392-L1393)

隐藏添加工具。

```text
// does not see quotemem_add there (it would store every turn twice).
const AUTO_CAPTURED = new Set(settings.autoCapture ? ['quotemem_add'] : []);
```

**依据 7 · 源码核查**：[integrations/dsh/server.mjs:1447-1454](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/server.mjs#L1447-L1454)

调用受限。

```text
async function callTool(params, id) {
  const tool = TOOL_BY_NAME.get(params?.name);
  if (!tool) return rpcError(id, -32602, `Unknown tool: ${String(params?.name)}`);
  if (AUTO_CAPTURED.has(tool.name)) {
    log(`${tool.name} is off while automatic capture is on; start the agent with QUOTEMEM_CAPTURE_EVERY=off in the environment to bring it back (a plugin config setting does not reach this server).`);
    return {
      jsonrpc: '2.0',
      id,
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样核验接续成功？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

建议先观察。自动保留会话需要单独确认存储范围、授权和删除效果。可把自动模块与工具桥各自认定的保存模式并列显示，测试仅修改配置、仅改环境以及两者一致时，用虚构记录跨会话检索并检查重复或漏写。若模式提示未减少误判，就回到人工交接。

#### 证据与依据

**依据 1 · 源码核查**：[integrations/dsh/automem.mjs:419-427](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/dsh/automem.mjs#L419-L427)

不完整回合的处理。

```text
      s.reply = null;
      if (USER_TURN_ENDS.has(kind)) {
        // A turn the user stopped, or one that hit an error or the token
        // ceiling, still carries what the user said.
        serial(key, () => memory.reply({ session: key, text: reply, completed: kind === 'completed' })).catch(() => {});
      } else {
        // Blocked turns and the synthetic closers of crashed or forked logs
        // are not captured.
        serial(key, () => memory.update(memory.sessionId(key), (state) => { state.open = null; })).catch(() => {});
```

**依据 2 · 源码核查**：[integrations/core/config.mjs:219-225](https://github.com/QuoteMem/QuoteMem/blob/1deda53e33714e8921268976e48ae34072495497/integrations/core/config.mjs#L219-L225)

分歧可检测。

```text
  const every = pick('captureEvery', 'QUOTEMEM_CAPTURE_EVERY');
  out.captureEvery = OFF.has(String(every ?? '').trim().toLowerCase()) ? 0 : integer(every, 3, 0, 1000);
  const envEvery = String(env.QUOTEMEM_CAPTURE_EVERY ?? '').trim().toLowerCase();
  if (out.captureEvery === 0 && !(OFF.has(envEvery))) {
    // The MCP server sees only the environment: it keeps quotemem_add hidden.
    out.warnings.push(`capture is off through the ${configName}, so quotemem_add stays hidden; set QUOTEMEM_CAPTURE_EVERY=off instead`);
  }
```

#### 缺口

- 未验证服务端保存、回读和删除效果
  **影响**：不能把排队视为可恢复记录
  **进一步探讨**：在独立测试账户检查样例写入、检索、删除及重启后结果。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

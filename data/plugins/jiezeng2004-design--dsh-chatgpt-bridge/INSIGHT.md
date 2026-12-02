# DSH ChatGPT Bridge

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[9ad1844](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/tree/9ad1844f0532b00ba5b1bdb459046abe9ba9f679)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge) [![npm 30d 1,805](https://img.shields.io/static/v1?label=npm+30d&message=1%2C805&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chatgpt-bridge) [![最新发布 2026-09-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chatgpt-bridge)
<!-- END META -->

> **功能**：通过 MCP 连接外部客户端与本地 DeepSeek Harness 会话，提供控制与顾问模式。

> **亮点**：[Q01](#research-q01) 的外部提交与宿主会话分工保留 DSH 执行，[Q02](#research-q02) 的顾问工具限制文件读写和内部状态的职责。

> **主要限制**：[Q03](#research-q03) 的版本与管理状态不能代表实际可连接；[Q02](#research-q02) 的工作区可读性也不能当成文件的外发授权。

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
  - [Q01 · 外部控制界面怎样向自有 DSH 提交任务和取得状态？](#detail-section-11)
  - [Q02 · 控制器和顾问模式的权限分别在哪里？](#detail-section-12)
  - [Q03 · 发布版本、管理面与真正可运行的连接怎样对上？](#detail-section-13)
  - [Q04 · 何时值得用此桥替代复制提示和本机操作？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的操作者需要少复制一次提示并可在原宿主检查结果。

复制提示至本地 DSH 并从 Web 界面审查。桥可减少上下文搬运，但增加客户端、运行版本和管理连接。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Controller | 通过授权客户端交接宿主会话 | 任务完成和退出另需验证 |
| Advisor | 检查受限资料并提交计划与裁定 | 文件数据权限与内部任务状态分开 |
| 桥管理 | 查看连接及关闭本机传输 | 管理页不代表数据通路已建立 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 固定兼容 DSH 与 Agent 服务 | 必需 | 创建和维护会话 | 停止在本机查版本 |
| MCP 授权客户端 | 必需 | 读取获准数据或提交任务 | 不能使用外部入口 |
| 注册的隔离工作区 | 采取条件 | 界定任务与数据 | 保留原本机方案 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 操作者匹配版本并用合成工作区 | 从最小访问范围开始 |
| 核对 | 比对客户端和原 DSH 会话 | 确认接收和完成独立 |
| 退出 | 停止桥并检查两端状态 | 无真实结果则保留本机 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主及接入环境资源 | 确认版本与认证 | 实际费用未知 |
| 持续 | 宿主模型及连接资源 | 复核客户端与权限 | 运行开销未测 |
| 失败恢复 | 可能重新建立连接 | 手工确认多个阶段及停用 | 恢复时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话交接 | 外部调用进入对应宿主 Agent | 真实客户端使用效果 |
| 顾问模式 | 受限文件读取与任务状态 | 端到端协作正确性 |
| 退出 | 本机连接释放路径 | 远端和下游工作是否终止 |

> **思考**：[Q03](#research-q03) 的版本与管理状态不能代表实际可连接；[Q02](#research-q02) 的工作区可读性也不能当成文件的外发授权。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的外部提交与宿主会话分工保留 DSH 执行，[Q02](#research-q02) 的顾问工具限制文件读写和内部状态的职责。

[Q02](#research-q02) 说明工具模式不同，[Q03](#research-q03) 将管理面和运行数据面分开，并显式释放传输。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 的版本与管理状态不能代表实际可连接；[Q02](#research-q02) 的工作区可读性也不能当成文件的外发授权。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在自有隔离部署验证最小连接与退出。未确认授权和数据边界时维持原本机操作。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

验证了固定源码接线、模式与主要状态区别，真实 ChatGPT、MCP 连接和宿主均未执行。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、src/advisor/mcp-tools.ts、src/advisor/paths.ts、src/advisor/workspace-reader.ts、src/bridge.ts、src/http.ts、src/index.ts、src/mcp.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交下的宿主胶水、模式、授权、路径和退出。未用任何外部客户端、隧道服务、真实账户或目标代码。
- 下一步：分别核查版本、授权、会话终态和停用后的监听状态。

**分析版本**

- **仓库**：[jiezeng2004-design/dsh-chatgpt-bridge](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge)
- **版本号**：0.6.0（[固定提交 9ad1844](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/tree/9ad1844f0532b00ba5b1bdb459046abe9ba9f679)）
- **版本日期**：2026-11-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 的状态对照可用于判断是否少搬一次上下文。无法明确会话和退出时就保留本机流程。

分别核查版本、授权、会话终态和停用后的监听状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 1624 | — | — | 16305 |
| .js | source | 49 | 12906 | 11904 | 927 | — |
| .mjs | source | 9 | 1141 | 995 | 82 | — |
| .ts | source | 47 | 13294 | 11434 | 1005 | — |
| .mjs | test | 51 | 10167 | 9091 | 407 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已获授权的外部界面怎样与自有 DSH 会话交接，固定版本的控制器与顾问在哪些条件下可检查？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 外部控制界面怎样向自有 DSH 提交任务和取得状态？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已有自管 DSH 和获授权的客户端时，可从外部界面触发注册工作区的宿主 Agent，再用会话标识查看结果。相比复制提示到本地 DSH，增量在保持同一会话的输入和返回查询，模型和工具仍由 DSH 执行。固定 controller 的建立会话调用实际创建 Agent，关联工作区和改标题是单独尝试；提交消息调用 followup 后返回 accepted，只代表接收。取消已加载会话会调用 Agent 的取消操作，外部进程、工件及最终状态须独立核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:26-43](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/index.ts#L26-L43)

宿主解析配置并启动真实 Bridge，按模式创建 Advisor。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx: Context, config: BridgeConfigInput): void {
  const cfg: ResolvedBridgeConfig = resolveConfig(config, process.env as Record<string, string | undefined>);
  const log = createBridgeLogger({
    level: cfg.logLevel,
    dshHome: cfg.dshHome,
    stdioSafe: cfg.transport === 'stdio',
    cordis: {
      info: (message) => ctx.logger.info(message),
      warn: (message) => ctx.logger.warn(message),
      error: (message) => ctx.logger.error(message),
    },
  });

  const bridge = new Bridge(ctx, cfg, log);
  const advisor = cfg.mode === 'advisor' ? createAdvisorRuntime(cfg, log) : undefined;
  registerAdvisorAgentTools(ctx, advisor, bridge, log);
  bridge.start();

```

</details>

**依据 2 · 源码核查**：[src/mcp.ts:100-128](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/mcp.ts#L100-L128)

Advisor 注册单独工具集并返回，controller 继续注册建立会话工具。

<details>
<summary>查看原文（29行）</summary>

```text
        'List the workspaces DSH already registered/authorized. Sessions can only be created ' +
        'inside these. Arbitrary paths are never opened or auto-registered.',
      inputSchema: z.object({}),
    },
    safe(async () => bridge.listWorkspaces()),
  );

  if (mode === 'advisor') {
    registerAdvisorTools(server, bridge, cfg, log, advisor);
    return server;
  }

  server.registerTool(
    'dsh_create_session',
    {
      title: 'Create a DSH session',
      description:
        'Create a real DSH agent session bound to a registered workspace (id, canonical path, or ' +
        'title from dsh_list_workspaces). The agent starts immediately; if initial_message is ' +
        'given the first turn begins right away. Returns the stable session_id to continue later.',
      inputSchema: z.object({
        workspace: z.string().min(1).describe('Workspace id, path, or title from dsh_list_workspaces'),
        title: z.string().optional().describe('Optional display title for the session'),
        initial_message: z.string().optional().describe('Optional first message for the agent'),
      }),
    },
    safe(async (args: { workspace: string; title?: string; initial_message?: string }) =>
      bridge.createSession(args.workspace, args.title, args.initial_message)),
  );
```

</details>

**依据 3 · 源码核查**：[src/bridge.ts:670-709](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/bridge.ts#L670-L709)

注册路径构建宿主 Agent，关联工作区和标题另有错误分支。

<details>
<summary>查看原文（40行）</summary>

```text
    let agent: Agent;
    try {
      const handle = await this.ctx.agents.create({
        sessionId: SessionId(sessionId),
        agentOptions: this.agentOptions(),
        meta: {
          cwd: workspace.path,
          ...(composition.agentPreset === undefined ? {} : { agentPreset: composition.agentPreset }),
        },
        setup: composition.setup,
      });
      agent = handle.agent;
    } catch (error) {
      throw new BridgeError(
        'SESSION_CREATE_FAILED',
        `failed to create DSH session in workspace "${workspace.title}": ${redactText(error instanceof Error ? error.message : String(error))}`,
      );
    }
    this.adopt(sessionId);
    try {
      await workspace.attachSession(SessionId(sessionId));
    } catch (error) {
      this.log.warn(`session ${sessionId} could not attach to workspace ${workspace.id}: ${redactText(String(error))}`);
    }
    if (title !== undefined && title !== '') {
      try {
        this.ctx.sessionTitle?.rename(agent.session, title);
      } catch (error) {
        this.log.warn(`session ${sessionId} title rejected: ${redactText(String(error))}`);
      }
    }
    if (initialMessage !== undefined && initialMessage.trim() !== '') {
      agent.followup(
        createUserMessage({
          content: [{ type: 'text', text: initialMessage }],
          source: { kind: 'user' },
        }),
      );
    }
    return this.viewOf(agent);
```

</details>

**依据 4 · 源码核查**：[src/bridge.ts:712-731](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/bridge.ts#L712-L731)

提交消息进入活跃 Agent，结果中 accepted 或 canceled 为调用阶段状态。

<details>
<summary>查看原文（20行）</summary>

```text
  async sendMessage(sessionId: string, message: string): Promise<{ session_id: string; accepted: boolean }> {
    if (message.trim() === '') throw new BridgeError('EMPTY_MESSAGE', 'message must not be empty');
    this.adopt(sessionId);
    const agent = await this.ensureAgent(sessionId);
    agent.followup(
      createUserMessage({
        content: [{ type: 'text', text: message }],
        source: { kind: 'user' },
      }),
    );
    return { session_id: sessionId, accepted: true };
  }

  async cancelTask(sessionId: string): Promise<{ session_id: string; cancelled: boolean }> {
    const agent = this.ctx.agents.get(SessionId(sessionId));
    if (agent === undefined) {
      throw new BridgeError('SESSION_NOT_LIVE', `session ${sessionId} is not loaded; only live sessions can be cancelled`);
    }
    agent.cancel({ kind: 'user' });
    return { session_id: sessionId, cancelled: true };
```

</details>

#### 缺口

- 真实外部客户端和宿主状态转移未运行
  **影响**：创建、完成和退出效果仅为源码可见的机制
  **进一步探讨**：用本地测试客户端提交低风险合成任务，逐层核对会话、结果和停止

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 控制器和顾问模式的权限分别在哪里？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

两种模式在 MCP 工具注册时已经分流。顾问模式不注册 controller 的会话创建入口，可在获准工作区读取有限文件，再以内部任务接口提交计划或裁定。因此文件数据面是受限只读，任务状态本身仍有写入。工作区路径与敏感文件检查限制读取，但不应把可读内容直接等同于允许向外部传输，尤其是私有仓库。HTTP MCP 先授权再把请求交给会话传输，部署仍需核对受信客户端、数据范围及远程链路的授权。

#### 证据与依据

**依据 1 · 源码核查**：[src/mcp.ts:100-128](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/mcp.ts#L100-L128)

Advisor 注册单独工具集并返回，controller 继续注册建立会话工具。

<details>
<summary>查看原文（29行）</summary>

```text
        'List the workspaces DSH already registered/authorized. Sessions can only be created ' +
        'inside these. Arbitrary paths are never opened or auto-registered.',
      inputSchema: z.object({}),
    },
    safe(async () => bridge.listWorkspaces()),
  );

  if (mode === 'advisor') {
    registerAdvisorTools(server, bridge, cfg, log, advisor);
    return server;
  }

  server.registerTool(
    'dsh_create_session',
    {
      title: 'Create a DSH session',
      description:
        'Create a real DSH agent session bound to a registered workspace (id, canonical path, or ' +
        'title from dsh_list_workspaces). The agent starts immediately; if initial_message is ' +
        'given the first turn begins right away. Returns the stable session_id to continue later.',
      inputSchema: z.object({
        workspace: z.string().min(1).describe('Workspace id, path, or title from dsh_list_workspaces'),
        title: z.string().optional().describe('Optional display title for the session'),
        initial_message: z.string().optional().describe('Optional first message for the agent'),
      }),
    },
    safe(async (args: { workspace: string; title?: string; initial_message?: string }) =>
      bridge.createSession(args.workspace, args.title, args.initial_message)),
  );
```

</details>

**依据 2 · 源码核查**：[src/http.ts:116-135](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/http.ts#L116-L135)

HTTP MCP 在进入会话传输之前检查授权。

<details>
<summary>查看原文（20行）</summary>

```text
        if (path !== '/mcp') {
          sendJson(res, 404, { error: 'not-found' });
          return;
        }
        if (req.method !== 'POST' && req.method !== 'GET' && req.method !== 'DELETE') {
          sendJson(res, 405, { error: 'method-not-allowed' });
          return;
        }
        if (!authorize(req)) {
          log.warn('MCP request rejected: missing or invalid bearer token');
          sendJson(res, 401, { error: 'unauthorized' });
          return;
        }
        const sessionId = req.headers['mcp-session-id'];
        const existing = typeof sessionId === 'string' && sessionId !== '' ? sessions.get(sessionId) : undefined;
        if (existing !== undefined) {
          existing.lastActiveAt = Date.now();
          const parsedBody = req.method === 'POST' ? await readJsonBody(req) : undefined;
          await existing.transport.handleRequest(req, res, parsedBody);
          return;
```

</details>

**依据 3 · 源码核查**：[src/advisor/mcp-tools.ts:127-149](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/advisor/mcp-tools.ts#L127-L149)

顾问工具可提交计划和裁定，更新内部任务状态。

<details>
<summary>查看原文（23行）</summary>

```text
  server.registerTool('dsh_advisor_submit_plan', {
    description: 'Submit the initial bounded plan for DSH execution.' + loopDescription + warning,
    inputSchema: plan.extend({ task_id, iteration: z.number().int().min(1).max(Number.MAX_SAFE_INTEGER) }),
    annotations: mutationAnnotations,
  }, advisorSafe(async (args: z.infer<typeof plan> & { task_id: string; iteration: number }) => {
    const task = await store().submitPlan(args);
    return { task_id: task.task_id, state: task.state, iteration: task.iteration, checkpoint: task.checkpoint,
      continuation_required: true, next_tool_call: 'dsh_advisor_wait_request' };
  }));
  server.registerTool('dsh_advisor_submit_verdict', {
    description: 'Review execution: finish, block with a reason, or supply the next plan; the iteration limit blocks further plans.' + loopDescription + warning,
    inputSchema: z.object({ task_id, iteration: z.number().int().min(0).max(Number.MAX_SAFE_INTEGER),
      verdict: z.enum(['done', 'blocked', 'plan']), reason: statusText.optional(), plan: plan.optional() })
      .refine((args) => args.verdict !== 'blocked' || args.reason !== undefined, { message: 'Blocked verdict requires reason.' })
      .refine((args) => args.verdict !== 'plan' || args.plan !== undefined, { message: 'Plan verdict requires plan.' }),
    annotations: mutationAnnotations,
  }, advisorSafe(async (args: { task_id: string; iteration: number; verdict: 'done' | 'blocked' | 'plan';
    reason?: string; plan?: z.infer<typeof plan> }) => {
    const task = await store().submitVerdict(args);
    const terminal = ['DONE', 'BLOCKED', 'ERROR'].includes(task.state);
    return { task_id: task.task_id, workspace_id: task.workspace_id, state: task.state, iteration: task.iteration,
      max_iterations: task.max_iterations, checkpoint: task.checkpoint, updated_at: task.updated_at,
      ...(task.blocked_reason === undefined ? {} : { blocked_reason: task.blocked_reason }),
```

</details>

**依据 4 · 源码核查**：[src/advisor/workspace-reader.ts:36-58](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/advisor/workspace-reader.ts#L36-L58)

文件读取经工作区判断和普通文件限制，再读有限字节。

<details>
<summary>查看原文（23行）</summary>

```text
export async function readFile(root: string, options: { path: string; start_line?: number; max_lines?: number; max_bytes?: number }) {
  const checked = await workspacePath(root, options.path, await loadSensitiveMatcher(root));
  // Check regular-file status before opening, to avoid blocking on pipes/devices.
  const handle = checked.info?.isFile() || checked.info?.isSymbolicLink()
    ? (await stat(checked.canonical)).isFile() ? await open(checked.canonical, 'r') : undefined
    : undefined;
  if (!handle) advisorError('INVALID_PATH', 'Path must be a regular file.');
  let data: Buffer;
  try {
    const size = (await handle.stat()).size;
    if (size > 10 * 1024 * 1024) advisorError('FILE_TOO_LARGE', 'File exceeds the 10 MiB read limit.');
    // Sized from stat (plus one byte to detect growth); still bounded if a
    // concurrent writer grows the file after stat.
    data = Buffer.alloc(size + 1);
    let bytes = 0;
    while (bytes < data.length) {
      const read = await handle.read(data, bytes, data.length - bytes, bytes);
      if (!read.bytesRead) break;
      bytes += read.bytesRead;
    }
    if (bytes > size) advisorError('FILE_CHANGED', 'File grew while being read; retry.');
    data = data.subarray(0, bytes);
  } finally { await handle.close(); }
```

</details>

**依据 5 · 源码核查**：[src/advisor/paths.ts:18-43](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/advisor/paths.ts#L18-L43)

按注册工作区校验规范化后的实际路径和敏感匹配。

<details>
<summary>查看原文（26行）</summary>

```text
  const rel = input.replace(/\\/g, '/').split('/').filter((part) => part !== '' && part !== '.').join('/') || '.';
  if (isSensitivePath(rel, extra)) advisorError('SENSITIVE_PATH', 'Sensitive workspace path is not readable.');
  const absolute = resolve(root, rel);
  if (!isPathInsideWorkspace(absolute, root)) advisorError('PATH_OUTSIDE_WORKSPACE', 'Path escapes the registered workspace.');
  const realRoot = await realpath(root);
  let ancestor = absolute;
  let info;
  try { info = await lstat(absolute); } catch (error) {
    if ((error as NodeJS.ErrnoException).code !== 'ENOENT') advisorError('INVALID_PATH', 'Path cannot be inspected.');
  }
  // Resolve the nearest existing ancestor as well (deleted Git paths can still have linked parents).
  let canonical: string;
  for (;;) {
    try { canonical = await realpath(ancestor); break; } catch (error) {
      if ((error as NodeJS.ErrnoException).code !== 'ENOENT' || pathsEqual(ancestor, root)) {
        advisorError('INVALID_PATH', 'Path cannot be resolved.');
      }
      ancestor = dirname(ancestor);
    }
  }
  const target = resolve(canonical, relative(ancestor, absolute));
  if (!isPathInsideWorkspace(target, realRoot)) advisorError('PATH_OUTSIDE_WORKSPACE', 'Path escapes the registered workspace.');
  if (isSensitivePath(relative(realRoot, target).replace(/\\/g, '/'), extra)) {
    advisorError('SENSITIVE_PATH', 'Sensitive workspace path is not readable.');
  }
  return { absolute, canonical: target, relative: rel, info };
```

</details>

#### 缺口

- 真实客户端的权限、任务状态和数据可见性未核验
  **影响**：只能在无敏感数据的受控工作区评价
  **进一步探讨**：分别观察两模式的公开工具和内部状态，核对受信连接是否只见预期材料

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 发布版本、管理面与真正可运行的连接怎样对上？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

源码把管理 API 注入 Web 服务，MCP 协议有独立的 stdio 或 HTTP 传输。于是设置页可见不代表 MCP 已初始化，启动或关闭错误还能走日志分支。作者说明当前固定树和同版本号的已发布包针对不同宿主版本，并称顾问仅在工作树内；本轮只核对这份提交，实际安装要匹配具体来源。卸载 effect 关闭管理器、MCP 连接和顾问运行时，但不能由此宣称已结束部署外的隧道或远端客户端连接。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:60-87](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/index.ts#L60-L87)

宿主 Web 管理面与 MCP 数据面独立挂载。

<details>
<summary>查看原文（28行）</summary>

```text
  runtimeManager.activate();
  const managementApi = createManagementApi(runtimeManager, { dshHome: cfg.dshHome });
  ctx.inject(['webServer'], (webCtx) => {
    if (webCtx.webServer === undefined) return () => {};
    const disposeApi = managementApi.register(webCtx.webServer);
    return () => disposeApi();
  });

  const mcpServer = createMcpServer(bridge, cfg, log, advisor);
  let stdioTransport: StdioServerTransport | undefined;
  let stdioReady: Promise<void> | undefined;
  let httpReady: Promise<HttpServerHandle> | undefined;

  if (cfg.transport === 'stdio') {
    log.info('MCP stdio transport active — speak JSON-RPC on stdin/stdout');
    stdioTransport = new StdioServerTransport();
    stdioReady = mcpServer.connect(stdioTransport).catch((error) => {
      log.error(`stdio transport failed: ${error instanceof Error ? error.message : String(error)}`);
    });
  } else {
    httpReady = startHttpServer(
      () => createMcpServer(bridge, cfg, log, advisor),
      { host: cfg.host, port: cfg.port, authMode: cfg.authMode, authToken: cfg.authToken },
      log,
    );
    void httpReady.catch((error) => {
      log.error(`failed to start MCP HTTP server: ${error instanceof Error ? error.message : String(error)}`);
    });
```

</details>

**依据 2 · 源码核查**：[src/index.ts:90-133](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/index.ts#L90-L133)

卸载串联管理器、HTTP/stdio、MCP 及 Advisor 收尾。

<details>
<summary>查看原文（44行）</summary>

```text
  // Fiber-owned effect: Cordis awaits this disposer, so the MCP endpoint is
  // actually gone before the plugin row finishes unloading.
  ctx.effect(() => async () => {
    log.info('bridge shutting down: closing MCP server and transports');
    // v0.4.0: stop the plugin-owned tunnel-client (if any) before teardown so
    // DSH unload never leaves an orphan tunnel runtime.
    await runtimeManager.dispose();
    if (httpReady !== undefined) {
      try {
        const handle = await httpReady;
        try {
          await handle.close();
        } catch (error) {
          log.error(`http server close failed: ${error instanceof Error ? error.message : String(error)}`);
        }
      } catch {
        // start already logged; nothing listening
      }
    }
    if (stdioReady !== undefined) {
      try {
        await stdioReady;
      } catch {
        // connect already logged
      }
    }
    if (stdioTransport !== undefined) {
      try {
        await stdioTransport.close();
      } catch {
        // best-effort
      }
    }
    try {
      await mcpServer.close();
    } catch {
      // best-effort
    }
    try {
      await advisor?.close();
    } catch {
      // best-effort
    }
  });
```

</details>

**依据 3 · 作者声明**：[README.md:9-13](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/README.md#L9-L13)

作者区分发布包与本固定源码的宿主兼容层。

```text
`dsh-chatgpt-bridge` connects **ChatGPT Web → secure MCP tunnel → DeepSeek Harness (DSH)**. ChatGPT becomes the control surface; DSH keeps the agent loop, tools, skills, subagents, workflows, sandbox, approvals and workspace security model.

**The bridge connects the two sides. It does not replace DSH, modify DSH core, or route DSH model traffic through ChatGPT.**

Published **0.6.0** targets DSH **0.1.7-rc.2** exactly. The unpublished working tree now targets **0.2.0-rc.2**, with local tests and packed official CLI/Web/MCP acceptance passing on 2026-10-08. The package version has not been bumped or republished. See the [current compatibility evidence](docs/dsh-compatibility-2026-10-08.md) and [published-release evidence](docs/dsh-compatibility-2026-09-28.md). After a successful connection, ChatGPT should see **tool count = 23**.
```

**依据 4 · 作者声明**：[README.md:189-191](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/README.md#L189-L191)

作者说明顾问模式的发布和实测范围。

```text

Advisor mode reverses the roles: **DSH executes, ChatGPT plans and reviews**. ChatGPT gets read-only access to a registered workspace and a small task loop; it cannot create sessions, send messages, approve, edit files, run commands or commit. It is in the working tree only — not in any published release — and has not yet been tested against real ChatGPT or a real tunnel.

```

#### 缺口

- 发布包字节、宿主版本与真实安全连接均未验
  **影响**：用户不可混用两个版本的验证证据
  **进一步探讨**：确定安装来源并逐项查本地端点、工具集和卸载后状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得用此桥替代复制提示和本机操作？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有自管 DSH 与授权测试工作区的操作者可先观察连接和会话状态，不急于开放给第三方。首次需匹配宿主和桥的版本、核对授权范围，持续需维护宿主与客户端连接并检查工作区、任务状态，失败时要看本地会话与外部连接是否各自停止。用无敏感数据的单任务对比手工复制，若可明确线索与状态能减少重复对照则值得进一步观察；若客户端和宿主状态不同步，或退出后不能确认连接已关闭，就保留本机操作。

#### 证据与依据

**依据 1 · 源码核查**：[src/bridge.ts:712-731](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/bridge.ts#L712-L731)

提交消息进入活跃 Agent，结果中 accepted 或 canceled 为调用阶段状态。

<details>
<summary>查看原文（20行）</summary>

```text
  async sendMessage(sessionId: string, message: string): Promise<{ session_id: string; accepted: boolean }> {
    if (message.trim() === '') throw new BridgeError('EMPTY_MESSAGE', 'message must not be empty');
    this.adopt(sessionId);
    const agent = await this.ensureAgent(sessionId);
    agent.followup(
      createUserMessage({
        content: [{ type: 'text', text: message }],
        source: { kind: 'user' },
      }),
    );
    return { session_id: sessionId, accepted: true };
  }

  async cancelTask(sessionId: string): Promise<{ session_id: string; cancelled: boolean }> {
    const agent = this.ctx.agents.get(SessionId(sessionId));
    if (agent === undefined) {
      throw new BridgeError('SESSION_NOT_LIVE', `session ${sessionId} is not loaded; only live sessions can be cancelled`);
    }
    agent.cancel({ kind: 'user' });
    return { session_id: sessionId, cancelled: true };
```

</details>

**依据 2 · 源码核查**：[src/http.ts:116-135](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/http.ts#L116-L135)

HTTP MCP 在进入会话传输之前检查授权。

<details>
<summary>查看原文（20行）</summary>

```text
        if (path !== '/mcp') {
          sendJson(res, 404, { error: 'not-found' });
          return;
        }
        if (req.method !== 'POST' && req.method !== 'GET' && req.method !== 'DELETE') {
          sendJson(res, 405, { error: 'method-not-allowed' });
          return;
        }
        if (!authorize(req)) {
          log.warn('MCP request rejected: missing or invalid bearer token');
          sendJson(res, 401, { error: 'unauthorized' });
          return;
        }
        const sessionId = req.headers['mcp-session-id'];
        const existing = typeof sessionId === 'string' && sessionId !== '' ? sessions.get(sessionId) : undefined;
        if (existing !== undefined) {
          existing.lastActiveAt = Date.now();
          const parsedBody = req.method === 'POST' ? await readJsonBody(req) : undefined;
          await existing.transport.handleRequest(req, res, parsedBody);
          return;
```

</details>

**依据 3 · 作者声明**：[README.md:9-13](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/README.md#L9-L13)

作者区分发布包与本固定源码的宿主兼容层。

```text
`dsh-chatgpt-bridge` connects **ChatGPT Web → secure MCP tunnel → DeepSeek Harness (DSH)**. ChatGPT becomes the control surface; DSH keeps the agent loop, tools, skills, subagents, workflows, sandbox, approvals and workspace security model.

**The bridge connects the two sides. It does not replace DSH, modify DSH core, or route DSH model traffic through ChatGPT.**

Published **0.6.0** targets DSH **0.1.7-rc.2** exactly. The unpublished working tree now targets **0.2.0-rc.2**, with local tests and packed official CLI/Web/MCP acceptance passing on 2026-10-08. The package version has not been bumped or republished. See the [current compatibility evidence](docs/dsh-compatibility-2026-10-08.md) and [published-release evidence](docs/dsh-compatibility-2026-09-28.md). After a successful connection, ChatGPT should see **tool count = 23**.
```

**依据 4 · 源码核查**：[src/index.ts:90-107](https://github.com/jiezeng2004-design/dsh-chatgpt-bridge/blob/9ad1844f0532b00ba5b1bdb459046abe9ba9f679/src/index.ts#L90-L107)

停用本机连接和管理器是独立步骤。

<details>
<summary>查看原文（18行）</summary>

```text
  // Fiber-owned effect: Cordis awaits this disposer, so the MCP endpoint is
  // actually gone before the plugin row finishes unloading.
  ctx.effect(() => async () => {
    log.info('bridge shutting down: closing MCP server and transports');
    // v0.4.0: stop the plugin-owned tunnel-client (if any) before teardown so
    // DSH unload never leaves an orphan tunnel runtime.
    await runtimeManager.dispose();
    if (httpReady !== undefined) {
      try {
        const handle = await httpReady;
        try {
          await handle.close();
        } catch (error) {
          log.error(`http server close failed: ${error instanceof Error ? error.message : String(error)}`);
        }
      } catch {
        // start already logged; nothing listening
      }
```

</details>

#### 缺口

- 真实维护时间和远程托管成本未知
  **影响**：尚无实际节时或端到端安全数据
  **进一步探讨**：在隔离环境记录建立会话、返回状态和停用的人工步骤

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

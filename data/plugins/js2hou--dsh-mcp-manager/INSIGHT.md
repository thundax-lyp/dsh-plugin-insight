# DSH MCP Manager

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[6432c31](https://github.com/Js2Hou/dsh-mcp-manager/tree/6432c317cd80b6f380fd400ea255b2ff80a7b75b)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Js2Hou/dsh-mcp-manager) [![npm 30d 1,046](https://img.shields.io/static/v1?label=npm+30d&message=1%2C046&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@js2hou/dsh-mcp-manager) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@js2hou/dsh-mcp-manager)
<!-- END META -->

> **功能**：在 DeepSeek Harness 设置中管理、启停和探测 MCP 服务器。

> **亮点**：[Q01](#research-q01) 对照手工编辑，把已装条目与实际工具纳入一张管理界面，[Q02](#research-q02) 保留宿主加载边界。

> **主要限制**：[Q02](#research-q02) 的保存回执与挂载不同，[Q03](#research-q03) 的探测也无法代表常用连接或执行权限。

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
  - [Q01 · 管理员用界面管理已有 MCP，比直接编辑补丁多做成什么？](#detail-section-11)
  - [Q02 · 修改怎样从浏览器落盘，什么时候还要查 Loader？](#detail-section-12)
  - [Q03 · 探测成功对应哪次连接，如何判断可信？](#detail-section-13)
  - [Q04 · 何种部署适合试用，界面管理怎样证明能降低排障？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的用户在一个 profile 配置多个已授权 MCP，需要找出实际运行条目。

手动维护 Cordis 补丁并从 Loader 或其他客户端确认结果；界面把编辑、列表和探测放到同处，但启用仍由宿主完成。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 列服务 | 核对宿主任命和工具数 | 受 Loader 状态限制 |
| 编辑配置 | 持久化新增、启停、更新、删除 | 保存后需核对挂载 |
| 探测 | 验证单次连接能列工具 | 只限已授权受信配置 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Connection、Loader、Tools | 必需 | 管理状态、持久配置 | 无法注册或显示 |
| 设置槽与 Locale | Web 面板 | 展示表单 | 入口不可见 |
| 受信 MCP | 探测所需 | 连接和工具目录 | 探测失败或无可用工具 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选择 | 管理员用隔离 profile 和合成服务 | 备份原补丁 |
| 应用 | 通过表单写配置 | 同时核对补丁和 Loader |
| 确认 | 查看探测并检查一个获授权任务 | 无法确认则恢复配置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试服务和宿主资源 | 核对相容性及表单 | 暂无耗时 |
| 持续 | 探测单独建立连接 | 追踪补丁与工具注册 | 服务成本未知 |
| 失败恢复 | 可能重启或重建服务 | 恢复原补丁和核对进程 | 未知退出耗时 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 集中编辑 | 提供配置 CRUD 和状态面 | 相对于手工的节时 |
| 连接探测 | 单次列工具和错误回执 | 后续真实工具执行与资源回收 |

> **思考**：[Q02](#research-q02) 的保存回执与挂载不同，[Q03](#research-q03) 的探测也无法代表常用连接或执行权限。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 对照手工编辑，把已装条目与实际工具纳入一张管理界面，[Q02](#research-q02) 保留宿主加载边界。

[Q02](#research-q02) 的共享通道复用与 [Q03](#research-q03) 的独立探测便于区分状态，文件编辑需要留原件。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的保存回执与挂载不同，[Q03](#research-q03) 的探测也无法代表常用连接或执行权限。

<a id="detail-section-6"></a>

### 1.5 使用建议

按 [Q04](#research-q04) 在独立 profile 只比较测试条目，保存、Loader 和真实任务三项都核对后再部署。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已检查固定源码。宿主热加载、外部服务和退出效果待测。

- 已检查：作者 README、包清单、源码路径 package.json、src/client/index.tsx、src/index.ts、src/patch.ts、src/probe.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包和关键宿主及客户端源码，未启动任何 MCP 或宿主。
- 下一步：使用自有合成 MCP 检查挂载、运行、停用后回滚。

**分析版本**

- **仓库**：[Js2Hou/dsh-mcp-manager](https://github.com/Js2Hou/dsh-mcp-manager)
- **版本号**：0.1.7（[固定提交 6432c31](https://github.com/Js2Hou/dsh-mcp-manager/tree/6432c317cd80b6f380fd400ea255b2ff80a7b75b)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 试验分别展示三个状态，若不能更早识别失败便保留已有流程。

使用自有合成 MCP 检查挂载、运行、停用后回滚。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 1405 | 1366 | 127 | — |
| .md | source | 2 | 574 | — | — | 3044 |
| .mjs | source | 3 | 327 | 243 | 65 | — |
| .tsx | source | 3 | 842 | 707 | 71 | — |
| .ts | source | 10 | 1355 | 947 | 324 | — |
| .mjs | example | 1 | 74 | 64 | 7 | — |
| .mjs | test | 1 | 65 | 50 | 12 | — |
| .ts | test | 1 | 19 | 10 | 6 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/Js2Hou/dsh-mcp-manager/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：如何让一个本地 DSH profile 的 MCP 管理过程可复核，同时知道保存、挂载与单次探测的边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 管理员用界面管理已有 MCP，比直接编辑补丁多做成什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

在同一 DSH profile 管理多个已获授权 MCP 时，维护者需要把装配的条目、启动状态与工具数对应起来。界面从设置槽进入，列表用 Loader 和工具服务枚举运行态，同时区分由本地用户补丁持有的条目。新增、更新、启停和删除落盘，减少在编辑器与宿主状态页之间来回检查。UI 压缩操作流程，但本质仍是管理宿主 MCP 客户端的配置；宿主台账、写入成功和真实工具可用应分别核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:34-50](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/client/index.tsx#L34-L50)

浏览器设置槽实际挂载 MCP 管理面板。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(() => {
    injectPanelStyles()
    return () => { /* styles stay for the page lifetime */ }
  }, 'mcp-manager: styles')

  ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'mcp-manager: locale')

  const t = ctx.locale.bind(NS)

  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'mcp',
    order: SECTION_ORDER,
    label: () => t('nav'),
    inject: () => ({ ctx }),
  }, McpManagerSection))
```

</details>

**依据 2 · 源码核查**：[src/index.ts:151-165](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/index.ts#L151-L165)

列表读取补丁与运行条目。

<details>
<summary>查看原文（15行）</summary>

```text
async function dispatch(
  ctx: Context,
  patchFile: string,
  endpoint: McpEndpoint,
  payload: unknown,
): Promise<RpcResult<unknown>> {
  switch (endpoint) {
    case 'list': {
      const rows = readPatchList(patchFile)
      const servers: McpServerInfo[] = listMcpServers(ctx, (id) => isUserManaged(rows, id))
      return ok({ servers })
    }
    case 'patchInfo': {
      return ok({ patch: { path: patchFile, exists: existsSync(patchFile) } satisfies PatchInfo })
    }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:166-207](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/index.ts#L166-L207)

检查配置和重名后编辑用户补丁，回执表述修改动作。

<details>
<summary>查看原文（42行）</summary>

```text
    case 'add': {
      const { id, config } = payload as { id: string; config: McpServerConfig }
      const errors = validateMcpConfig(id, config)
      if (Object.keys(errors).length > 0) {
        return operationError('invalid-config', 'Invalid MCP server configuration', errors)
      }
      if (entryIdTaken(ctx, id)) {
        return operationError('duplicate-id', `Entry id "${id}" is already in use`)
      }
      if (serverNameTaken(ctx, config.serverName)) {
        return operationError(
          'duplicate-server-name',
          `serverName "${config.serverName}" is already used by another MCP server`,
        )
      }
      editPatchList(patchFile, (rows) => addMcpRow(rows, id, config))
      return ok({ added: id })
    }
    case 'remove': {
      const { id } = payload as { id: string }
      editPatchList(patchFile, (rows) => removeMcpRow(rows, id))
      return ok({ removed: id })
    }
    case 'setEnabled': {
      const { id, enabled } = payload as { id: string; enabled: boolean }
      editPatchList(patchFile, (rows) => setMcpEnabled(rows, id, enabled === true))
      return ok({ id, enabled: enabled === true })
    }
    case 'update': {
      const { id, config } = payload as { id: string; config: McpServerConfig }
      const errors = validateMcpConfig(id, config)
      if (Object.keys(errors).length > 0) {
        return operationError('invalid-config', 'Invalid MCP server configuration', errors)
      }
      if (serverNameTaken(ctx, config.serverName, id)) {
        return operationError(
          'duplicate-server-name',
          `serverName "${config.serverName}" is already used by another MCP server`,
        )
      }
      editPatchList(patchFile, (rows) => updateMcpConfig(rows, id, config))
      return ok({ updated: id })
```

</details>

#### 缺口

- 宿主加载回执和现场维护频次未测
  **影响**：无法量化手工和界面流程的差异
  **进一步探讨**：用一个私有测试 profile 比较编辑、观察挂载和完成一项授权调用的动作数

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 修改怎样从浏览器落盘，什么时候还要查 Loader？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

浏览器通过宿主 Connection 的共享 RPC 请求，宿主校验请求形态并分派。新增和改动先验证配置及重名；通过后写入用户补丁并立即回执。真正激活仍由 Loader 读取补丁和宿主运行时承担，源码中的文件 write 并未保证加载成功。写路径为同步读取后直接写文件，没有建立跨进程写入的一致性承诺；与另一编辑器并发修改或写到一半失败时，需要原补丁作退路。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:96-120](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/index.ts#L96-L120)

宿主在 Connection 共享通道注册管理 RPC，释放时撤下。

<details>
<summary>查看原文（25行）</summary>

```text
  ctx.inject(['connection'], (rpcCtx) => {
    rpcCtx.effect(() => {
      const dispose = rpcCtx.connection.fetch.register({
        path: `${RPC_CHANNEL}/${RPC_ENDPOINT_PREFIX}`,
        methods: ['POST'],
        fetch: async (request: Request): Promise<Response> => {
          const envelope = await readClientRequest(request)
          if (envelope === undefined) {
            return new Response('invalid client-request envelope', { status: 400 })
          }
          const action = envelope.action
          let result: RpcResult<unknown>
          try {
            result = typeof action === 'string'
              ? await dispatch(ctx, patchFile, action as McpEndpoint, envelope.data)
              : fail('unknown-endpoint', 'Missing action')
          } catch (error) {
            result = fail('internal', error instanceof Error ? error.message : String(error))
          }
          return Response.json({ type: 'server-response', rpcId: envelope.rpcId, result })
        },
      })
      return () => { void dispose() }
    }, 'mcp-manager: rpc channel')
  })
```

</details>

**依据 2 · 源码核查**：[src/index.ts:166-207](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/index.ts#L166-L207)

检查配置和重名后编辑用户补丁，回执表述修改动作。

<details>
<summary>查看原文（42行）</summary>

```text
    case 'add': {
      const { id, config } = payload as { id: string; config: McpServerConfig }
      const errors = validateMcpConfig(id, config)
      if (Object.keys(errors).length > 0) {
        return operationError('invalid-config', 'Invalid MCP server configuration', errors)
      }
      if (entryIdTaken(ctx, id)) {
        return operationError('duplicate-id', `Entry id "${id}" is already in use`)
      }
      if (serverNameTaken(ctx, config.serverName)) {
        return operationError(
          'duplicate-server-name',
          `serverName "${config.serverName}" is already used by another MCP server`,
        )
      }
      editPatchList(patchFile, (rows) => addMcpRow(rows, id, config))
      return ok({ added: id })
    }
    case 'remove': {
      const { id } = payload as { id: string }
      editPatchList(patchFile, (rows) => removeMcpRow(rows, id))
      return ok({ removed: id })
    }
    case 'setEnabled': {
      const { id, enabled } = payload as { id: string; enabled: boolean }
      editPatchList(patchFile, (rows) => setMcpEnabled(rows, id, enabled === true))
      return ok({ id, enabled: enabled === true })
    }
    case 'update': {
      const { id, config } = payload as { id: string; config: McpServerConfig }
      const errors = validateMcpConfig(id, config)
      if (Object.keys(errors).length > 0) {
        return operationError('invalid-config', 'Invalid MCP server configuration', errors)
      }
      if (serverNameTaken(ctx, config.serverName, id)) {
        return operationError(
          'duplicate-server-name',
          `serverName "${config.serverName}" is already used by another MCP server`,
        )
      }
      editPatchList(patchFile, (rows) => updateMcpConfig(rows, id, config))
      return ok({ updated: id })
```

</details>

**依据 3 · 源码核查**：[src/patch.ts:124-148](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/patch.ts#L124-L148)

编辑路径为读取补丁、变换、直接写入。

<details>
<summary>查看原文（25行）</summary>

```text
export function readPatchList(file: string): PatchRow[] {
  if (!existsSync(file)) return []
  const content = readFileSync(file, 'utf8')
  const trimmed = content.trim()
  if (trimmed === '') return []
  const parsed = yaml.load(content, { schema: ENTRY_LIST_SCHEMA })
  if (parsed === undefined || parsed === null) return []
  if (!Array.isArray(parsed)) throw new Error(`patch file ${file} must be a top-level array`)
  return parsed as PatchRow[]
}

/** Serialize and write the patch list, preserving `!!js` expressions. */
export function writePatchList(file: string, rows: PatchRow[]): void {
  const body = rows.length > 0 ? yaml.dump(rows, { schema: ENTRY_LIST_SCHEMA, lineWidth: 120 }) : '[]\n'
  writeFileSync(file, `${PATCH_HEADER}${body}`, 'utf8')
}

/** Apply an edit function and persist; returns the rows after the edit. */
export function editPatchList(
  file: string,
  edit: (rows: PatchRow[]) => PatchRow[],
): PatchRow[] {
  const next = edit(readPatchList(file))
  writePatchList(file, next)
  return next
```

</details>

#### 缺口

- 未核对目标宿主热加载和并发编辑
  **影响**：用户可能看到保存成功但未加载或另有冲突
  **进一步探讨**：在临时配置分别记录补丁字节差异和重启后的运行状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 探测成功对应哪次连接，如何判断可信？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

探测从 Loader 获取有效配置后构建独立 SDK 客户端，通过用户已选 stdio 或 HTTP 连接并列工具。它对连接和列工具分别限时，关闭错误被忽略，因此看到工具数只说明该次探测；宿主启动时机、长会话、工具操作和资源释放仍需另验。stdio 探测会真实启动配置中的受信程序，HTTP 会访问目标服务；只有已知来源和管理员授权的服务器值得测试，账户作用域由实际宿主与服务决定。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:209-227](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/index.ts#L209-L227)

以 Loader 的运行配置探测，而非检查表单。

<details>
<summary>查看原文（19行）</summary>

```text
    case 'probe': {
      const { id } = payload as { id: string }
      let config: McpServerConfig | undefined
      for (const entry of ctx.loader.entries()) {
        if (entry.options.group) continue
        if (normalizeEntryId(entry.id) === id) {
          // The probe must test the values the plugin actually runs with:
          // `entry.options.config` is the raw tree whose `!!js` nodes are
          // serialized, so interpolate before connecting.
          const raw = interpolateConfig(ctx, entry.options.config ?? {}) as Record<string, unknown>
          config = toServerConfig(raw)
          break
        }
      }
      if (config === undefined) {
        return fail('not-found', `No MCP server entry with id "${id}"`)
      }
      const result: McpProbeResult = await probeServer(config)
      return ok(result)
```

</details>

**依据 2 · 源码核查**：[src/probe.ts:50-76](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/probe.ts#L50-L76)

探测另建连接并列工具，最后关闭客户端。

<details>
<summary>查看原文（27行）</summary>

```text
  try {
    if (config.transport === 'stdio') {
      transport = new StdioClientTransport({
        command: config.command ?? '',
        args: config.args,
        env: { ...(config.env ?? {}) },
        cwd: config.cwd,
      })
    } else {
      transport = new StreamableHTTPClientTransport(
        new URL(config.url ?? ''),
        { requestInit: { headers: config.headers ?? {} } },
      )
    }
    await withTimeout(client.connect(transport))
    const tools = await withTimeout(client.listTools())
    const toolCount = Array.isArray(tools?.tools) ? tools.tools.length : 0
    return finish({ ok: true, toolCount })
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error)
    return finish({ ok: false, error: message })
  } finally {
    try {
      await client.close()
    } catch {
      /* probe already reported; ignore close noise */
    }
```

</details>

#### 缺口

- 真实服务超时清理和接入配置未验
  **影响**：探测成功不能作为安全或长时间可用凭据
  **进一步探讨**：仅在隔离 profile 使用随仓合成 MCP 夹具，对比挂载和探测状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何种部署适合试用，界面管理怎样证明能降低排障？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

已有多个受信 MCP 服务的本地管理员可在隔离 profile 首先导入一个无敏感配置的测试条目。首次成本是确认 Connection、Loader、工具和设置槽的兼容；持续需要审阅补丁和服务配置，失败后恢复原文件并交叉确认运行态。现金和人工耗时缺实测。可验证方向是将保存、宿主加载和探测分栏显示，和现有单次结果比较；若不能更早发现挂载失败，或导致明显多做检查，就用原配置流程。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:34-50](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/client/index.tsx#L34-L50)

浏览器设置槽实际挂载 MCP 管理面板。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(() => {
    injectPanelStyles()
    return () => { /* styles stay for the page lifetime */ }
  }, 'mcp-manager: styles')

  ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'mcp-manager: locale')

  const t = ctx.locale.bind(NS)

  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'mcp',
    order: SECTION_ORDER,
    label: () => t('nav'),
    inject: () => ({ ctx }),
  }, McpManagerSection))
```

</details>

**依据 2 · 源码核查**：[src/index.ts:166-207](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/index.ts#L166-L207)

检查配置和重名后编辑用户补丁，回执表述修改动作。

<details>
<summary>查看原文（42行）</summary>

```text
    case 'add': {
      const { id, config } = payload as { id: string; config: McpServerConfig }
      const errors = validateMcpConfig(id, config)
      if (Object.keys(errors).length > 0) {
        return operationError('invalid-config', 'Invalid MCP server configuration', errors)
      }
      if (entryIdTaken(ctx, id)) {
        return operationError('duplicate-id', `Entry id "${id}" is already in use`)
      }
      if (serverNameTaken(ctx, config.serverName)) {
        return operationError(
          'duplicate-server-name',
          `serverName "${config.serverName}" is already used by another MCP server`,
        )
      }
      editPatchList(patchFile, (rows) => addMcpRow(rows, id, config))
      return ok({ added: id })
    }
    case 'remove': {
      const { id } = payload as { id: string }
      editPatchList(patchFile, (rows) => removeMcpRow(rows, id))
      return ok({ removed: id })
    }
    case 'setEnabled': {
      const { id, enabled } = payload as { id: string; enabled: boolean }
      editPatchList(patchFile, (rows) => setMcpEnabled(rows, id, enabled === true))
      return ok({ id, enabled: enabled === true })
    }
    case 'update': {
      const { id, config } = payload as { id: string; config: McpServerConfig }
      const errors = validateMcpConfig(id, config)
      if (Object.keys(errors).length > 0) {
        return operationError('invalid-config', 'Invalid MCP server configuration', errors)
      }
      if (serverNameTaken(ctx, config.serverName, id)) {
        return operationError(
          'duplicate-server-name',
          `serverName "${config.serverName}" is already used by another MCP server`,
        )
      }
      editPatchList(patchFile, (rows) => updateMcpConfig(rows, id, config))
      return ok({ updated: id })
```

</details>

**依据 3 · 源码核查**：[src/patch.ts:124-148](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/patch.ts#L124-L148)

编辑路径为读取补丁、变换、直接写入。

<details>
<summary>查看原文（25行）</summary>

```text
export function readPatchList(file: string): PatchRow[] {
  if (!existsSync(file)) return []
  const content = readFileSync(file, 'utf8')
  const trimmed = content.trim()
  if (trimmed === '') return []
  const parsed = yaml.load(content, { schema: ENTRY_LIST_SCHEMA })
  if (parsed === undefined || parsed === null) return []
  if (!Array.isArray(parsed)) throw new Error(`patch file ${file} must be a top-level array`)
  return parsed as PatchRow[]
}

/** Serialize and write the patch list, preserving `!!js` expressions. */
export function writePatchList(file: string, rows: PatchRow[]): void {
  const body = rows.length > 0 ? yaml.dump(rows, { schema: ENTRY_LIST_SCHEMA, lineWidth: 120 }) : '[]\n'
  writeFileSync(file, `${PATCH_HEADER}${body}`, 'utf8')
}

/** Apply an edit function and persist; returns the rows after the edit. */
export function editPatchList(
  file: string,
  edit: (rows: PatchRow[]) => PatchRow[],
): PatchRow[] {
  const next = edit(readPatchList(file))
  writePatchList(file, next)
  return next
```

</details>

**依据 4 · 源码核查**：[src/probe.ts:50-76](https://github.com/Js2Hou/dsh-mcp-manager/blob/6432c317cd80b6f380fd400ea255b2ff80a7b75b/src/probe.ts#L50-L76)

探测另建连接并列工具，最后关闭客户端。

<details>
<summary>查看原文（27行）</summary>

```text
  try {
    if (config.transport === 'stdio') {
      transport = new StdioClientTransport({
        command: config.command ?? '',
        args: config.args,
        env: { ...(config.env ?? {}) },
        cwd: config.cwd,
      })
    } else {
      transport = new StreamableHTTPClientTransport(
        new URL(config.url ?? ''),
        { requestInit: { headers: config.headers ?? {} } },
      )
    }
    await withTimeout(client.connect(transport))
    const tools = await withTimeout(client.listTools())
    const toolCount = Array.isArray(tools?.tools) ? tools.tools.length : 0
    return finish({ ok: true, toolCount })
  } catch (error) {
    const message = error instanceof Error ? error.message : String(error)
    return finish({ ok: false, error: message })
  } finally {
    try {
      await client.close()
    } catch {
      /* probe already reported; ignore close noise */
    }
```

</details>

#### 缺口

- 当前显示流程的真实错误发现时间未知
  **影响**：有限试用以方便查验为目标，节省工时待测
  **进一步探讨**：用已知的停用和无工具场景核对三个状态是否可辨别

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

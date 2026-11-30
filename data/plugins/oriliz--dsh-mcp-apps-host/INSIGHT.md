# DSH MCP Apps Host

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[dbae84d](https://github.com/oriliz/dsh-mcp-apps-host/tree/dbae84d859c4a42a7a279289c8feed13dc36583b)

<!-- BEGIN META -->
[![GitHub ★ 214](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=214&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/oriliz/dsh-mcp-apps-host)
<!-- END META -->

> **功能**：把支持 MCP Apps 的工具结果显示为 DSH 对话内交互卡片，并在卡片与 MCP 服务间转发请求。

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 显示插件将保留的工具元数据转为会话内可交互页面，并能向晚加载的卡片重送结果。

> **主要限制**：[Q02](#research-q02) 的未解析引用会回落为普通工具行。[Q03](#research-q03) 的卡片动作与会话记录分开，实际宿主授权、作用会话和日志需要独立核对。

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
  - [Q01 · 交互卡片适合怎样的任务，怎样进入 DSH？](#detail-section-11)
  - [Q02 · 内联、引用及历史回放怎样落到一张卡片？](#detail-section-12)
  - [Q03 · 卡片、宿主和外部服务之间有哪些权限与可见边界？](#detail-section-13)
  - [Q04 · 维护和退出是否可控，如何估算一个合格任务？](#detail-section-14)
  - [Q05 · 卡片动作收据能提高用户可核验性吗？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：面向已维护可信 MCP Apps 服务且希望在 DSH 会话内查看并交互的使用者。

普通 MCP 文本结果或单独打开服务界面可完成相同查阅，后者需要人工记录选择及其对应结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 服务桥接 | 发现及调用工具 | 需可信且可用的服务，执行依赖宿主 |
| 卡片 | 展示含 HTML 的工具结果 | 仅引用且无法解析会退回普通工具行 |
| 结果回放 | 晚呈现时恢复工具状态 | 不证明上游仍处于原状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 工具、Web 服务及前端插槽 | 必需 | 注册宿主及展示 | 工具或卡片不能载入 |
| 受控且兼容的 MCP Apps 服务 | 必需 | 提供数据、工具及资源 | 保持惰性或退回文本 |
| 会话服务 | 交互操作需要 | 将卡片动作对应会话 | 提交动作可能无效果 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 核对环境 | 维护者固定宿主和可信测试实例 | 无法核对授权时保持惰性 |
| 测试只读结果 | 用户对照卡片和工具输出 | 引用未能解析则检查普通文本 |
| 验证退出 | 用户停用并核对服务和卡片 | 留存不一致则继续隔离排查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 自有服务与运行资源 | 对齐宿主、配置和权限 | 金额未知 |
| 持续 | 页面、工具和外部服务调用 | 复核回执和会话归属 | 次数和耗时未知 |
| 失败恢复 | 重新连接及可能重复调用 | 核对卸载、日志与文本替代 | 实际恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 页面内交互 | 结果元数据驱动工具视图 | 外部服务兼容 |
| 会话回放 | 初始化回送工具记录 | 历史重放效果和实时准确性 |
| 退出 | 宿主定义清理回调 | 实际关闭及日志留存 |

> **思考**：[Q02](#research-q02) 的未解析引用会回落为普通工具行。[Q03](#research-q03) 的卡片动作与会话记录分开，实际宿主授权、作用会话和日志需要独立核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01)、[Q02](#research-q02) 显示插件将保留的工具元数据转为会话内可交互页面，并能向晚加载的卡片重送结果。

[Q02](#research-q02) 中保留结果元数据及晚呈现回放符合可诊断性需求，[Q03](#research-q03) 中桥动作审计和宿主注册范围仍有差异。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的未解析引用会回落为普通工具行。[Q03](#research-q03) 的卡片动作与会话记录分开，实际宿主授权、作用会话和日志需要独立核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议保持观察，限定隔离环境中的可信只读服务。卡片与原结果不符或交互去向无法确认时，停用并恢复文本查阅。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持服务挂载、元数据映射、卡片通信和清理接线。外部服务、真实宿主权限及使用效果尚未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/client/index.ts、src/client/McpAppCard.tsx、README.md、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定源码与提交内构建产物。未安装或运行插件、宿主、脚本或外部服务，只记录机制与防御边界。
- 下一步：先固定宿主及可信服务，在隔离 profile 核对卡片、文本结果、历史回放与停用；只使用无敏感材料的任务。

**分析版本**

- **仓库**：[oriliz/dsh-mcp-apps-host](https://github.com/oriliz/dsh-mcp-apps-host)
- **版本号**：0.2.0（[固定提交 dbae84d](https://github.com/oriliz/dsh-mcp-apps-host/tree/dbae84d859c4a42a7a279289c8feed13dc36583b)）
- **版本日期**：2026-11-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 推导给用户可见动作附上来源、确认和结果的收据。是否改善核验与总成本尚须比较。

先固定宿主及可信服务，在隔离 profile 核对卡片、文本结果、历史回放与停用；只使用无敏感材料的任务。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 2 | 474 | 386 | 72 | — |
| .md | source | 2 | 351 | — | — | 3179 |
| .js | source | 5 | 2116 | 1745 | 387 | — |
| .ts | source | 3 | 853 | 615 | 169 | — |
| .tsx | source | 1 | 549 | 369 | 134 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/oriliz/dsh-mcp-apps-host/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/oriliz/dsh-mcp-apps-host/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/oriliz/dsh-mcp-apps-host/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对已受信任的 MCP 服务，DSH 卡片能否让用户完成同一交互任务，同时控制权限、上下文和退出边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 交互卡片适合怎样的任务，怎样进入 DSH？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合已有一台可信 MCP Apps 服务，需要在同一聊天中查看结果和少量交互的用户。例如在只读目录内筛选一组条目并让用户确认选项，合格结果应保留可复核的工具输出和选择来源。普通 MCP 文本同样能传结果，但用户要在对话和独立界面间手工搬运。

本包的补丁加载宿主，默认未配置时保持惰性。配置后按 stdio 或流式 HTTP 连接服务并注册其工具。客户端在已出现卡片元数据的工具结果上登记 Tool View；没有 Web 插槽或服务不声明可渲染结果时，不能形成该流程。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:28-41](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/package.json#L28-L41)

清单要求 Web 客户端及宿主组件。

<details>
<summary>查看原文（14行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-tool"
      ],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:12-14](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/cordis.patch.yml#L12-L14)

实际安装挂载。

```text
- insert:
    - id: mcp-apps-host
      name: '@deepseek-ai/dsh-mcp-apps-host'
```

**依据 3 · 源码核查**：[src/index.ts:599-619](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/index.ts#L599-L619)

缺配置不连接，齐全后启动连接和注册。

<details>
<summary>查看原文（21行）</summary>

```text
  } as unknown as Config
  // The installed bundle inserts this row with no config, so the plugin is
  // visible and configurable in Settings before it points at any server.
  // Stay dormant (and explain why) instead of failing activation.
  if (settings.serverName === '') {
    ctx.logger.info('mcp-apps-host: not configured — set `serverName` and `command` (stdio) or `url` (streamable-http) in Settings → Plugins, then restart this plugin')
    return
  }
  if (!SERVER_NAME_PATTERN.test(settings.serverName)) {
    throw new Error(`mcp-apps-host: serverName "${settings.serverName}" must match ${String(SERVER_NAME_PATTERN)}`)
  }
  if (settings.transport === 'stdio' && settings.command === '') {
    ctx.logger.warn(`mcp-apps-host(${settings.serverName}): transport is stdio but the command field is empty — set it in Settings → Plugins`)
    return
  }
  if (settings.transport === 'streamable-http' && settings.url === '') {
    ctx.logger.warn(`mcp-apps-host(${settings.serverName}): transport is streamable-http but the url field is empty — set it in Settings → Plugins`)
    return
  }

  const { client, registeredToolNames } = await connectAndRegister(ctx, settings)
```

</details>

**依据 4 · 源码核查**：[src/client/index.ts:74-79](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/client/index.ts#L74-L79)

从结果元数据映射到卡片插槽。

```text
    if (n.kind === 'tool-result') {
      const name = typeof n.call?.name === 'string' ? n.call.name : ''
      const meta = n.meta as { mcpApp?: unknown } | null | undefined
      if (name !== '' && meta?.mcpApp != null && !registered.has(name)) {
        registered.add(name)
        ctx.slots.register({ name: 'tool.call.toolview', key: name }, McpAppCard)
```

#### 缺口

- 真实宿主能力及作者示例未实际核对
  **影响**：无法证明安装即得到交互页面
  **进一步探讨**：在固定版本连接只读测试服务并核对文本和卡片的同一结果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 内联、引用及历史回放怎样落到一张卡片？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

模型侧调用送到指定 MCP 工具，服务返回错误时宿主抛出异常。正常结果保留结构数据及结果自身元数据。如果没有结果元数据，才检查工具定义所指资源，并尝试取得 HTML 后内联。客户端只对有内联内容的结果创建 iframe；仅剩引用会展示普通工具行。由此可见，定义中带引用并不确保所有结果都成卡，尤其是返回对象已经含其他元数据的路径。

卡片初始化时重送已有结果和工具输入，支持打开历史时恢复展示。回放是保存结果的表示，不构成重新确认上游状态。若需确认操作结果，应将卡片和对应工具结果分别对照。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:299-319](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/index.ts#L299-L319)

执行业务错误及结果元数据优先逻辑。

<details>
<summary>查看原文（21行）</summary>

```text
    async execute(args: unknown, exec: ToolExecution) {
      const argsObj = (typeof args === 'object' && args !== null ? args : {}) as Record<string, unknown>
      const result = await callTool(client, rawName, argsObj, exec.signal, toolCallTimeoutMs)

      // Normalize content to array
      const content = Array.isArray(result.content) ? result.content as JsonValue[] : [{ type: 'text' as const, text: typeof result.toolResult === 'string' ? result.toolResult : '(no output)' }]

      // MCP isError → throw so ToolRuntime produces an isError result
      if (result.isError === true) {
        throw new Error(extractText(content, rawName))
      }

      // Preserve _meta — this is the whole point of this plugin
      const value: McpAppsResult = {
        content,
        ...result.structuredContent !== undefined
          ? { structuredContent: result.structuredContent as JsonValue }
          : {},
      }
      if (result._meta !== undefined && typeof result._meta === 'object') {
        value._meta = result._meta as Record<string, unknown>
```

</details>

**依据 2 · 源码核查**：[src/index.ts:320-339](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/index.ts#L320-L339)

无结果元数据时才尝试解析工具定义资源。

<details>
<summary>查看原文（20行）</summary>

```text
      } else if (toolMeta !== undefined) {
        // Fallback: the tool result didn't carry _meta.ui, but the tool
        // definition does. Fetch the resource via resources/read to get
        // the inline HTML, then construct _meta.ui inline.
        const uiDef = (toolMeta as { ui?: Record<string, unknown> }).ui
        if (uiDef !== undefined) {
          const resourceUri = typeof uiDef.resourceUri === 'string' ? uiDef.resourceUri : undefined
          if (resourceUri !== undefined) {
            const resource = await readUiResource(client, resourceUri)
            if (resource !== undefined) {
              value._meta = {
                ui: {
                  resource: {
                    uri: resource.uri,
                    ...resource.mimeType !== undefined ? { mimeType: resource.mimeType } : {},
                    text: resource.text,
                  },
                  ...uiDef.csp !== undefined ? { csp: uiDef.csp } : {},
                },
              }
```

</details>

**依据 3 · 源码核查**：[src/client/McpAppCard.tsx:308-329](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/client/McpAppCard.tsx#L308-L329)

卡片初始化后回送工具输入及已有结果。

<details>
<summary>查看原文（22行）</summary>

```text
        if (isToolResult(currentBlock)) {
          // Prefer structuredContent (passed via presentationMeta as
          // meta.lastToolResult); fall back to the content text blocks.
          const meta = currentBlock.meta as { lastToolResult?: unknown } | undefined
          const lastToolResult = meta?.lastToolResult ?? currentBlock.content
          result.lastToolResult = lastToolResult
          result.sessionId = readSessionId(currentBlock)
          reply(result)
          // New-spec cards (e.g. UTP catalog v5) ignore lastToolResult in the
          // handshake reply and instead subscribe to push notifications
          // (ui/notifications/tool-input / tool-result). A card that mounts
          // after the tool already settled — session replay, injected preview
          // sessions — would otherwise stay on its empty fallback view (search
          // form). Replay the call into the iframe right after the reply;
          // FIFO postMessage delivery guarantees the handshake lands first and
          // the card registers its subscriptions before initialize resolves.
          const notify = (m: string, params: unknown): void => {
            iframeRef.current?.contentWindow?.postMessage({ jsonrpc: '2.0', method: m, params }, '*')
          }
          const name = currentBlock.call?.name ?? toolName
          notify('ui/notifications/tool-input', { name, arguments: parseToolArgs(currentBlock.call?.argsRaw) })
          const base = typeof lastToolResult === 'object' && !Array.isArray(lastToolResult)
```

</details>

**依据 4 · 源码核查**：[src/client/McpAppCard.tsx:518-538](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/client/McpAppCard.tsx#L518-L538)

没有内联内容返回普通工具行，有内容才渲染框架。

<details>
<summary>查看原文（21行）</summary>

```text
  // Inline form: extract HTML from resource.text
  const html = mcpApp.resource?.text
  if (!html) {
    // Referenced form (resourceUri) not yet implemented — log and render the
    // plain row so the tool result stays visible.
    if (mcpApp.resourceUri) {
      console.debug('[mcp-apps-host] referenced form not yet implemented:', mcpApp.resourceUri)
    }
    return <PlainToolRow toolName={toolName} block={block} />
  }

  const csp = buildCsp(mcpApp.csp)
  const srcDoc = `<!DOCTYPE html><html><head><meta charset="utf-8"><meta http-equiv="Content-Security-Policy" content="${csp}"><style>*{box-sizing:border-box;margin:0;padding:0}body{font-family:system-ui,-apple-system,sans-serif;padding:12px}</style></head><body>${html}</body></html>`

  return (
    <div style={{ width: '100%', marginTop: '8px' }}>
      <iframe
        ref={iframeRef}
        sandbox="allow-scripts allow-forms allow-popups"
        allow="clipboard-write"
        srcDoc={srcDoc}
```

</details>

#### 缺口

- 旧历史兼容和引用回退未运行验证
  **影响**：引用卡片可用性不能仅凭文档保证
  **进一步探讨**：对照结果带内联、定义带引用、仅剩引用的三个固定样本

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 卡片、宿主和外部服务之间有哪些权限与可见边界？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

客户端核对卡片窗口来源与消息格式，将内容装入 sandboxed iframe，按卡片声明生成内容策略。容器仍支持脚本、表单和弹出窗口。宿主从服务发现的工具名称列表核对转发权限，资源路径有专用前缀约束；列表记录在宿主实际注册前写入，注册异常会留错误日志但继续，因此不能简单把模型看到的工具表当作桥实际允许集合。

桥动作绕过模型工具事件流，内存记录不随会话持久化。卡片还能请求后续上下文及会话消息，使用者需核对此类操作在实际宿主是否被区分并获得许可。CSP、窗口来源和列表限制承担的是不同职责，不能共同推导出可以信任未知服务。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/McpAppCard.tsx:266-271](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/client/McpAppCard.tsx#L266-L271)

客户端检查窗口引用和 JSON-RPC 形式。

```text
    if (event.source !== iframeRef.current?.contentWindow) return
    // Only accept JSON-RPC messages
    const msg: unknown = event.data
    if (!msg || typeof msg !== 'object' || !('jsonrpc' in msg) || msg.jsonrpc !== '2.0') return

    const { id, method, params } = msg as { jsonrpc: string; id?: string | number; method?: string; params?: unknown }
```

**依据 2 · 源码核查**：[src/client/McpAppCard.tsx:529-538](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/client/McpAppCard.tsx#L529-L538)

卡片的内容策略及 iframe 能力边界。

<details>
<summary>查看原文（10行）</summary>

```text
  const csp = buildCsp(mcpApp.csp)
  const srcDoc = `<!DOCTYPE html><html><head><meta charset="utf-8"><meta http-equiv="Content-Security-Policy" content="${csp}"><style>*{box-sizing:border-box;margin:0;padding:0}body{font-family:system-ui,-apple-system,sans-serif;padding:12px}</style></head><body>${html}</body></html>`

  return (
    <div style={{ width: '100%', marginTop: '8px' }}>
      <iframe
        ref={iframeRef}
        sandbox="allow-scripts allow-forms allow-popups"
        allow="clipboard-write"
        srcDoc={srcDoc}
```

</details>

**依据 3 · 源码核查**：[src/index.ts:402-408](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/index.ts#L402-L408)

桥调用与工具事件流分开且其日志是内存缓冲。

```text
  // Debug ring buffer for this server's bridge exchanges. Bridge calls bypass the agent
  // pipeline (no tool/call events land in the session JSONL), so this buffer is the only
  // place they are visible. Same trust boundary as the bridge itself (localhost web server).
  // ponytail: in-memory only, lost on restart — promote to JSONL persistence if post-mortem
  // debugging across restarts is ever needed.
  const log: BridgeLogEntry[] = []
  const push = (e: BridgeLogEntry): void => { log.push(e); if (log.length > BRIDGE_LOG_CAP) log.shift() }
```

**依据 4 · 源码核查**：[src/index.ts:665-686](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/index.ts#L665-L686)

先记录发现名称再尝试宿主注册，注册失败继续。

<details>
<summary>查看原文（22行）</summary>

```text
  for (const tool of tools) {
    const publicName = publicToolName(config.serverName, tool.name)
    if (registeredToolNames.has(tool.name)) {
      throw new Error(`mcp-apps-host(${config.serverName}): server listed tool "${tool.name}" more than once`)
    }
    registeredToolNames.add(tool.name)
    const def = createDefinition(
      client,
      config.serverName,
      publicName,
      tool.name,
      tool.description ?? '',
      tool.inputSchema,
      supportedOutputSchema(tool.outputSchema),
      config.toolCallTimeoutMs,
      tool.toolMeta,
    )
    try {
      disposers.push(ctx.tools.register(def))
    } catch (error) {
      ctx.logger.error(`mcp-apps-host(${config.serverName}): tool registration failed for "${publicName}": ${String(error)}`)
    }
```

</details>

**依据 5 · 作者声明**：[README.md:11-16](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/README.md#L11-L16)

作者声明消息、上下文和审计范围。

```text
- **postMessage bridge** — `ui/initialize`, `tools/call`, `resources/read`, `ui/update-model-context`, `ui/message`
- **Result replay notifications** — after the `ui/initialize` reply the host posts `ui/notifications/tool-input` and `ui/notifications/tool-result` in FIFO order; new-spec cards ignore `lastToolResult` and subscribe to these notifications only, so late-mounting cards (replay / injected sessions) still restore the tool result
- **Session ID injection** — automatically injects `session_id` into card-initiated `tools/call`
- **Invisible context injection** — `ui/update-model-context` context injected as a plugin-sourced message via `agent.inject()`, classified as a collapsed context row (not a visible user message bubble)
- **HTTP bridge endpoint** — `/mcp-apps/<serverName>/bridge` for secure iframe-to-MCP-server proxying (CORS-enabled for sandboxed cards that fetch it directly)
- **Bridge debug log** — `GET /mcp-apps/<serverName>/debug` returns the last 64 bridge exchanges; bridge calls bypass the agent pipeline and never reach the session JSONL, so this endpoint is the only place card-initiated `tools/call`s are observable
```

#### 缺口

- 实际宿主的访问控制、用户确认和跨会话隔离未经验证
  **影响**：不能推荐不可信来源或对外开放配置
  **进一步探讨**：由管理员在受限环境核对卡片动作、预期会话和实际日志

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 维护和退出是否可控，如何估算一个合格任务？

**研究主题**：效果与总成本、依赖、兼容与流程、采用判断

#### 完整回答

一个服务实例要有稳定名字、可用的 stdio 命令或网络服务、Web 插槽和可定位的会话。维护包括观察注册失败、匹配宿主版本、排查引用卡片或服务响应，以及复核动作是否写入可审计记录。关闭插件时，路由和 MCP 连接有生命周期回调，工具提供注销回调。实际进程停止、网络状态或会话记录是否已一致，仍需宿主核对。

建议已有可信自有测试服务的维护者保持观察，先在隔离 profile 选择只读测试。任务费用包含服务资源、工具调用、页面加载、检查日志和重复排查。卡片无法给出实际结果、动作写入去向不明或关闭后连接还在时，回到普通文本 MCP 或独立界面。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:607-619](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/index.ts#L607-L619)

实例命名和传输条件。

<details>
<summary>查看原文（13行）</summary>

```text
  if (!SERVER_NAME_PATTERN.test(settings.serverName)) {
    throw new Error(`mcp-apps-host: serverName "${settings.serverName}" must match ${String(SERVER_NAME_PATTERN)}`)
  }
  if (settings.transport === 'stdio' && settings.command === '') {
    ctx.logger.warn(`mcp-apps-host(${settings.serverName}): transport is stdio but the command field is empty — set it in Settings → Plugins`)
    return
  }
  if (settings.transport === 'streamable-http' && settings.url === '') {
    ctx.logger.warn(`mcp-apps-host(${settings.serverName}): transport is streamable-http but the url field is empty — set it in Settings → Plugins`)
    return
  }

  const { client, registeredToolNames } = await connectAndRegister(ctx, settings)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:628-640](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/index.ts#L628-L640)

桥路由和连接挂到宿主生命周期。

<details>
<summary>查看原文（13行）</summary>

```text
  // Per-instance bridge route: /mcp-apps/<serverName>/bridge
  ctx.effect(() => ctx.webServer.register({
    kind: 'prefix',
    path: `/mcp-apps/${settings.serverName}`,
    handler: createBridgeHandler(conn, ctx),
  }), 'mcp-apps-host: HTTP bridge')

  // Cleanup: close the MCP client on disposal
  ctx.effect(() => {
    return () => {
      try { void client.close() } catch { /* transport already gone */ }
    }
  }, 'mcp-apps-host: connection cleanup')
```

</details>

**依据 3 · 源码核查**：[src/index.ts:691-698](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/index.ts#L691-L698)

已注册的宿主工具有卸载回调。

```text
  // Cleanup: unregister all tools on disposal
  ctx.effect(() => {
    return () => {
      for (const dispose of disposers) dispose()
    }
  }, 'mcp-apps-host: tool registrations')

  return { client, registeredToolNames }
```

#### 缺口

- 运行版本矩阵、兼容性及退出时长未知
  **影响**：无法支撑持续采用的成本判断
  **进一步探讨**：对指定宿主和服务核对启停、重新连接及每次任务投入

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 卡片动作收据能提高用户可核验性吗？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

一种待验证改进是给卡片发起的可见动作提供可区分的收据，记录来源、是否被明确确认和完成状态，并将用于模型上下文的动作与普通消息区分。比较相同受控任务的普通文本 MCP、现有卡片和附收据卡片，记录输入/结果识别正确率、错误确认次数、人工核查和实际任务成本。若收据不改善核查或导致用户反复确认，保留普通文本流程。这里的卡片优势是保留交互上下文的机制推断，没有真实业务成效。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/McpAppCard.tsx:308-325](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/client/McpAppCard.tsx#L308-L325)

回放已保留结构结果，可成为结果对应的基线。

<details>
<summary>查看原文（18行）</summary>

```text
        if (isToolResult(currentBlock)) {
          // Prefer structuredContent (passed via presentationMeta as
          // meta.lastToolResult); fall back to the content text blocks.
          const meta = currentBlock.meta as { lastToolResult?: unknown } | undefined
          const lastToolResult = meta?.lastToolResult ?? currentBlock.content
          result.lastToolResult = lastToolResult
          result.sessionId = readSessionId(currentBlock)
          reply(result)
          // New-spec cards (e.g. UTP catalog v5) ignore lastToolResult in the
          // handshake reply and instead subscribe to push notifications
          // (ui/notifications/tool-input / tool-result). A card that mounts
          // after the tool already settled — session replay, injected preview
          // sessions — would otherwise stay on its empty fallback view (search
          // form). Replay the call into the iframe right after the reply;
          // FIFO postMessage delivery guarantees the handshake lands first and
          // the card registers its subscriptions before initialize resolves.
          const notify = (m: string, params: unknown): void => {
            iframeRef.current?.contentWindow?.postMessage({ jsonrpc: '2.0', method: m, params }, '*')
```

</details>

**依据 2 · 源码核查**：[src/index.ts:402-408](https://github.com/oriliz/dsh-mcp-apps-host/blob/dbae84d859c4a42a7a279289c8feed13dc36583b/src/index.ts#L402-L408)

已有内存日志与会话记录的差异说明收据缺口。

```text
  // Debug ring buffer for this server's bridge exchanges. Bridge calls bypass the agent
  // pipeline (no tool/call events land in the session JSONL), so this buffer is the only
  // place they are visible. Same trust boundary as the bridge itself (localhost web server).
  // ponytail: in-memory only, lost on restart — promote to JSONL persistence if post-mortem
  // debugging across restarts is ever needed.
  const log: BridgeLogEntry[] = []
  const push = (e: BridgeLogEntry): void => { log.push(e); if (log.length > BRIDGE_LOG_CAP) log.shift() }
```

#### 缺口

- 没有用户实验与动作持久化实现
  **影响**：不能声称收据已上线或有效
  **进一步探讨**：用同一只读测试批次比较核查失败与人工开销

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

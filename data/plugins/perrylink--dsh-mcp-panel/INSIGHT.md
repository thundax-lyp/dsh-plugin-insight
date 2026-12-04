# dsh-mcp-panel

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[b4a9f62](https://github.com/PerryLink/dsh-mcp-panel/tree/b4a9f627998f8991c3682cbfd8413d16f0bfe710)

<!-- BEGIN META -->
[![GitHub ★ 100](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=100&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-mcp-panel) [![npm 30d 13,314](https://img.shields.io/static/v1?label=npm+30d&message=13%2C314&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-panel) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mcp-panel)
<!-- END META -->

> **功能**：在 DSH 插件页提供 MCP 服务状态、探测、工具试调用和 Profile 补丁预览与写入。

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 说明，控制台将宿主的连接诊断与工具试调用集中展示，并区分两个入口。

> **主要限制**：[Q02](#research-q02) 显示，写入验证失败可能已经修改配置；备份留存，不会自动恢复。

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
  - [Q01 · 新版在宿主哪里出现，能看见哪些状态？](#detail-section-11)
  - [Q02 · 表单保存如何落盘，验证失败是否恢复？](#detail-section-12)
  - [Q03 · 试调用和主动探测如何影响采用？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有多个 MCP 服务的 DSH 维护者可在插件页查看状态和试调用结果。

已有终端诊断、官方状态和手工配置可完成同样运维，使用面板主要减少跨入口查看。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 连接与工具状态 | 观察 MCP 服务 | 不确认实际工具效果 |
| Profile 操作 | 预览、确认并保存变更 | 备份保留，加载失败不自动回滚 |
| 工具试调用 | 验证授权工具的真实返回 | 受官方管线约束，仍会执行所选工具 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 官方 MCP 客户端 | 连接所需 | 正式服务桥接 | 检查原生状态 |
| 插件管理器和 Remote | Web 展示所需 | 加载页签与数据 | 比对命令和宿主 |
| 可写 Profile 与操作者确认 | 写入所需 | 保留备份并修改文件 | 保持只读 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核查 | 在隔离 Profile 进入 MCP 页签 | 状态与官方机制作对照 |
| 观察 | 只读取连接和注册信息 | 两处不一致则查宿主 |
| 退出 | 停止试调用并保留配置 | 终端可独立读回现有状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH 与样例 MCP | 兼容性核查 | 未测耗时 |
| 持续 | 可能另启探测进程 | 比较输出并确认 | 未测资源支出 |
| 失败恢复 | 备份和模型工具状态 | 检查实际文件和宿主 | 没有并发恢复证据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 连接排查 | 使用宿主官方状态 | 维护时间 |
| Profile 改动 | 确认、备份和回读 | 并发写一致性 |
| 试调用 | 走宿主管线 | 具体工具副作用 |

> **思考**：[Q02](#research-q02) 显示，写入验证失败可能已经修改配置；备份留存，不会自动恢复。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 说明，控制台将宿主的连接诊断与工具试调用集中展示，并区分两个入口。

插件将诊断、探测、写入和宿主试调用作为分别受限的动作，错误信息保留实际发生阶段。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 显示，写入验证失败可能已经修改配置；备份留存，不会自动恢复。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先在隔离 Profile 观察只读状态，核对工具与官方状态，不从诊断界面直接启动未知进程或写生产配置。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持新插件页签、状态接线和管理操作；未验证真实连接与配置恢复。

- 已检查：作者 README、包清单、源码路径 README.md、package.json、cordis.patch.yml、src/index.ts、src/client/index.ts、src/service.ts、src/write.ts、src/probe.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核对固定版本与旧稿，未执行插件、工具、服务或写生产配置。
- 下一步：使用固定宿主、样例服务和独立 Profile 对照连接、文件回读和真实调用结果。

**分析版本**

- **仓库**：[PerryLink/dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel)
- **版本号**：0.6.36（[固定提交 b4a9f62](https://github.com/PerryLink/dsh-mcp-panel/tree/b4a9f627998f8991c3682cbfd8413d16f0bfe710)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 提出分开返回连接、可列工具和真实调用结果，评估能否更快定位故障。

使用固定宿主、样例服务和独立 Profile 对照连接、文件回读和真实调用结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 19 | 3723 | — | — | 42478 |
| .mjs | source | 10 | 688 | 453 | 177 | — |
| .ts | source | 24 | 5766 | 3982 | 1494 | — |
| .tsx | source | 3 | 946 | 842 | 54 | — |
| .ts | test | 19 | 2700 | 2214 | 270 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/PerryLink/dsh-mcp-panel/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/PerryLink/dsh-mcp-panel/issues?q=is%3Aissue+created%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-mcp-panel/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T03%3A19%3A25.364Z..2026-12-04T03%3A19%3A25.364Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：MCP 控制台如何区分配置、连接、探测及工具效果，哪些改动能从错误中恢复？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 新版在宿主哪里出现，能看见哪些状态？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

管理 DSH 已有 MCP Server 的维护者，常需从注册表、Profile 和日志判断故障归因。一次合格核对是确认服务配置、实际连接事件和工具可见性，再定位故障。插件在宿主启动时挂面板服务，接收官方的状态事件，并从可选查询服务取当前信息；也在命令服务存在时登记只读入口。浏览器向 Remote 对接状态、预览和测试操作，本版本实际注册到插件管理器的 plugins.tab 槽位。换到新宿主时应看到该页签；旧宿主无法由入口名字自行推断兼容。管理能力仍来自原 MCP 客户端，面板让维护者在一个界面阅读信息，无法把快照当工具正常运行的凭据。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:86-126](https://github.com/PerryLink/dsh-mcp-panel/blob/b4a9f627998f8991c3682cbfd8413d16f0bfe710/src/index.ts#L86-L126)

初始化面板并接收官方 MCP 状态。

<details>
<summary>查看原文（41行）</summary>

```text
export async function apply(ctx: Context, config: Config): Promise<void> {
  const resolved = resolveConfig(config)

  // Service Provider — mounts McpPanelService and registers the /mcp command and the probe tool through their registries.
  // The service has injects, so its fiber activates asynchronously — await it
  // before reading the instance the command and probe closures capture.
  const catalog = mergeCatalog(DEFAULT_CATALOG, resolved.catalogEntries)
  await ctx.plugin(McpPanelService, {
    probeTimeoutMs: resolved.probeTimeoutMs,
    maxProbes: resolved.maxProbes,
    refreshIntervalMs: resolved.refreshIntervalMs,
    passiveProbeEnabled: resolved.passiveProbeEnabled,
    passiveProbeIntervalMs: resolved.passiveProbeIntervalMs,
    trialEnabled: resolved.trialEnabled,
    trialTimeoutMs: resolved.trialTimeoutMs,
    trialMaxResultChars: resolved.trialMaxResultChars,
    writeEnabled: resolved.writeEnabled,
    writeVerifyEnabled: resolved.writeVerifyEnabled,
    writeVerifyTimeoutMs: resolved.writeVerifyTimeoutMs,
    backupCount: resolved.backupCount,
    catalog,
  })
  // A02: mounting the service opens an await window inside `apply`. If this
  // fiber was disposed while it resolved, stop here — a listener or tool
  // registration now would either throw INACTIVE_EFFECT or leak into a dead
  // fiber (a remount runs this whole path again).
  if (ctx.fiber.uid === null) return
  const service = ctx.get('mcpPanel') as McpPanelService

  // Consumer — consumes the shipped mcp/status seam (live events + one-shot query seed) and feeds observations to the panel service.
  // Consume the shipped upstream seam: live events plus a one-shot query
  // seed from the (optional) status service when it is already mounted.
  ctx.on(MCP_STATUS_EVENT, (payload) => { service.observe(payload) })
  const query = ctx.get('mcpStatus') as McpStatusQuery | undefined
  if (query !== undefined) {
    for (const status of query.list()) service.observe(status)
  }

  // The /mcp command: only where a human-command registry is composed.
  ctx.inject(['commands'], (scope) => {
    scope.effect(() => scope.commands.register(mcpCommand(service, resolved.outputLanguage)), 'dsh-mcp-panel: /mcp command')
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:109-123](https://github.com/PerryLink/dsh-mcp-panel/blob/b4a9f627998f8991c3682cbfd8413d16f0bfe710/src/client/index.ts#L109-L123)

控制台 Remote 通过插件管理器页签出现。

<details>
<summary>查看原文（15行）</summary>

```text
      unwrap<ProbeStarted>(await scope.remote.mcpPanel.probe(serverName), 'probe')
    const previewPatch: McpPanelTabInjected['previewPatch'] = async (opJson) =>
      unwrap<PatchPreview>(await scope.remote.mcpPanel.previewPatch(opJson), 'previewPatch')
    const writePatch: McpPanelTabInjected['writePatch'] = async (opJson, confirmed) =>
      unwrap<PatchWriteResult>(await scope.remote.mcpPanel.writePatch(opJson, confirmed, currentSessionId(scope.get('sessions'))), 'writePatch')
    const callTool: McpPanelTabInjected['callTool'] = async (requestJson) =>
      unwrap<McpTrialResultWire>(await scope.remote.mcpPanel.callTool(requestJson, currentSessionId(scope.get('sessions'))), 'callTool')
    slots.inject('plugins.tab', () => slots.register({
      name: 'plugins.tab',
      id: 'mcp',
      order: 30,
      label: () => t('tab'),
      locale: NS,
      inject: (): McpPanelTabInjected => ({ status, probe, previewPatch, writePatch, callTool }),
    }, McpPanelTab))
```

</details>

#### 缺口

- 未做目标版本浏览器挂载、各种连接状态的真实验证
  **影响**：限定当前材料支持的采用范围
  **进一步探讨**：用测试 Profile 对照原生 MCP 状态、命令与 Web 页签

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 表单保存如何落盘，验证失败是否恢复？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

用户操作先检查写入开关和已知 Profile 路径，解析候选改动。有运行中 Agent 和可用审批服务时必须得到宿主批准；没有这个组合时依赖操作者在面板确认，不能把二者视作同一种授权。写入层保留备份并将片段加到配置，原文件只有空列表标记时去掉标记以容纳条目。实现读旧文本后重新写入全文件并检查包含新增片段，按内容追加的结果与原子事务不同。若后续加载器验证失败，错误说明片段已写且备份保留，源码路径未自动回滚。当前接线因此适合单维护者操作，不能以同一面板成功提示推断并发写无丢失或所有组件应用成功。

#### 证据与依据

**依据 1 · 源码核查**：[src/service.ts:407-455](https://github.com/PerryLink/dsh-mcp-panel/blob/b4a9f627998f8991c3682cbfd8413d16f0bfe710/src/service.ts#L407-L455)

写入开关、权限决策、追加与 loader 验证有独立步骤。

<details>
<summary>查看原文（49行）</summary>

```text
  async writePatch(opJson: string, confirmed: boolean, sessionId: string | undefined): Promise<PatchWriteResult> {
    if (!this.config.writeEnabled) {
      throw new Error('dsh-mcp-panel: profile writes are disabled (config.writeEnabled: false) — flip the kill switch or edit the file by hand')
    }
    const file = this.patchFile()
    if (file === null) {
      throw new Error('dsh-mcp-panel: the profile patch path is unknown (no ctx.baseUrl) — cannot write')
    }
    const resolution = this.resolveOp(opJson)
    if (!resolution.ok) throw this.issueError(resolution)
    const fragment = renderPatchFragment(resolution.op)

    const approval = this.ctx.get('approval') as ApprovalSeamFace | undefined
    const agents = this.ctx.get('agents') as McpAgentRegistryFace | undefined
    const agent = sessionId === undefined || sessionId === '' ? undefined : agents?.get(sessionId)
    let approvalPath: PatchWriteResult['approvalPath'] | null = null
    if (approval !== undefined && agent !== undefined && isAgentRunning(agent)) {
      const outcome = await approval.request({
        agent,
        toolName: 'mcp-panel/writePatch',
        reason: `append a dsh-mcp-panel operation (${resolution.op.kind}) to the profile patch layer`,
      })
      if (outcome === ALLOWED_ONCE) {
        approvalPath = 'harness-approval'
      } else if (outcome === 'rejected') {
        throw new Error('dsh-mcp-panel: the profile write was rejected')
      } else if (outcome === 'cancelled') {
        throw new Error('dsh-mcp-panel: approval for the profile write was cancelled')
      } else {
        throw new Error('dsh-mcp-panel: no approval channel is available for the profile write')
      }
    }
    if (approvalPath === null) {
      if (confirmed !== true) {
        throw new Error('dsh-mcp-panel: the profile write needs confirmation — review the fragment and confirm in the console')
      }
      approvalPath = 'interactive-confirmation'
    }

    const { backupPath, bytes } = await appendPatchFragment(file, fragment, this.config.backupCount)
    // Issue #27 hardening: the loader dialect previously skipped the emitted
    // `- set:` fragments silently. The web profile hot-reloads patch edits, so
    // verify the loader actually re-applied the operation before reporting
    // success; a skipped patch (wrong dialect, a row living in a layer this
    // file cannot target, or a name mismatch) reads as a failure with the
    // backup kept.
    if (this.config.writeVerifyEnabled) {
      await this.verifyWrite(resolution.op)
    }
```

</details>

**依据 2 · 源码核查**：[src/write.ts:60-97](https://github.com/PerryLink/dsh-mcp-panel/blob/b4a9f627998f8991c3682cbfd8413d16f0bfe710/src/write.ts#L60-L97)

保留备份接口后的副本拼装、普通写入、包含性回读。

<details>
<summary>查看原文（38行）</summary>

```text
  const bytes = await appendFragment(filePath, fragment)
  await pruneBackups(filePath, backupCount)
  return { backupPath, bytes }
}

/**
 * A patch layer that only contains an empty root list (`[]`) plus comments is
 * not a valid prefix for an appended operation: `[]` ends the YAML document.
 * Removing that one sentinel is the only rewrite this module performs; any
 * real row keeps the append-only guarantee.
 */
function stripEmptyRootList(content: string): string {
  const lines = content.split('\n')
  let emptyRoot = false
  for (const line of lines) {
    const trimmed = line.trim()
    if (trimmed === '' || trimmed.startsWith('#')) continue
    if (trimmed === '[]') { emptyRoot = true; continue }
    return content
  }
  if (!emptyRoot) return content
  return lines.filter(line => line.trim() !== '[]').join('\n')
}

/** Append one fragment with surrounding newlines, normalizing a trailing newline first. */
async function appendFragment(filePath: string, fragment: string): Promise<number> {
  const content = await readFile(filePath, 'utf8')
  const base = stripEmptyRootList(content)
  const normalized = base.endsWith('\n') ? base : `${base}\n`
  const block = normalized.endsWith('\n\n') || normalized === '' ? `${fragment}\n` : `\n${fragment}\n`
  await writeFile(filePath, `${normalized}${block}`, 'utf8')
  // Readback: the appended block must survive exactly as written — a partial
  // write would otherwise surface as a "written" success (issue #27 hardening).
  const after = await readFile(filePath, 'utf8')
  if (!after.includes(fragment)) {
    throw new Error('dsh-mcp-panel: the appended patch fragment could not be read back — the write is suspect; inspect the file before retrying')
  }
  return Buffer.byteLength(block, 'utf8')
```

</details>

**依据 3 · 源码核查**：[src/service.ts:575-585](https://github.com/PerryLink/dsh-mcp-panel/blob/b4a9f627998f8991c3682cbfd8413d16f0bfe710/src/service.ts#L575-L585)

超时错误明确已经写入且保留备份。

<details>
<summary>查看原文（11行）</summary>

```text
  private async verifyWrite(op: ResolvedPatchOp, budgetMs = this.config.writeVerifyTimeoutMs): Promise<void> {
    const deadline = Date.now() + budgetMs
    for (;;) {
      if (this.writeVerified(op)) return
      if (Date.now() >= deadline) {
        throw new Error(
          `dsh-mcp-panel: the fragment was appended (backup kept), but the loader did not apply it within ${budgetMs}ms — `
          + 'the row may live in a layer a profile patch cannot reach (e.g. inserted by $DSH_HOME/cordis.patch.yml), '
          + 'or the patch was skipped; inspect with dsh --profile web --dump-config',
        )
      }
```

</details>

#### 缺口

- 无并发写、进程退出与备份选择的现场验证
  **影响**：限定当前材料支持的采用范围
  **进一步探讨**：在仅含公开样例的配置副本核对完整文件、加载结果和恢复；不复用生产配置

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 试调用和主动探测如何影响采用？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本、采用判断、新假设与验证

#### 完整回答

诊断、试调用和真正管理配置是不同动作。对已接入 MCP 的试调用，通过官方工具 pipeline 调度，受其权限和审批约束，但选择的工具仍可能产生真实副作用。主动 STDIO 探测会额外启动配置的子进程并等待 initialize，超时或进程提前退出会报告失败，握手不代表工具结果正确。事前要读服务配置、确认工具范围和业务权限；常用只读任务是否值得改变工作方式，需记录人工诊断时间、修复后状态与实际工具结果。本轮能支持的是观察控制台，先在隔离配置和无副作用工具上阅读状态；出现宿主状态不符时回到现有终端诊断。可探索将“已连接”“可列工具”“实际执行已获可核对输出”分开回执，并说明是否启动了第二个进程；如果现有分层诊断已经同样快，新增提示不产生收益。

#### 证据与依据

**依据 1 · 源码核查**：[src/service.ts:466-493](https://github.com/PerryLink/dsh-mcp-panel/blob/b4a9f627998f8991c3682cbfd8413d16f0bfe710/src/service.ts#L466-L493)

官方 pipeline 的入口和启用、验证条件。

<details>
<summary>查看原文（28行）</summary>

```text
  /**
   * Run one `mcp__*` tool through the OFFICIAL pipeline
   * (`ctx.tools.execute`): pre-execute permission policy, approval asks,
   * guards, the tool body, and post-execute all apply exactly as for model
   * calls. Exported by `mcpPanel/callTool`; results are panel-only and never
   * enter model context.
   *
   * @param requestJson - JSON of `{ serverName, toolName, argsJson }`.
   * @param sessionId - optional current session for approval routing.
   * @returns the capped trial result.
   */
  async callTool(requestJson: string, sessionId: string | undefined): Promise<McpTrialResultWire> {
    if (!this.config.trialEnabled) {
      throw new Error('dsh-mcp-panel: the tool trial console is disabled (config.trialEnabled: false)')
    }
    let request: unknown
    try {
      request = JSON.parse(requestJson)
    } catch {
      throw new Error('dsh-mcp-panel: requestJson is not valid JSON')
    }
    const problem = validateTrialRequest(request)
    if (problem !== null) throw new Error(`dsh-mcp-panel: ${problem}`)
    return this.trialCaller.runTrialCall(
      this.ctx.tools,
      agentsOf(this.ctx),
      sessionId,
      request as McpTrialRequest,
```

</details>

**依据 2 · 源码核查**：[src/probe.ts:183-218](https://github.com/PerryLink/dsh-mcp-panel/blob/b4a9f627998f8991c3682cbfd8413d16f0bfe710/src/probe.ts#L183-L218)

主动监测会启动服务且只走握手阶段。

<details>
<summary>查看原文（36行）</summary>

```text
    timer = setTimeout(() => {
      if (!settled) finish({ status: 'failed', detail: `timeout after ${timeoutMs}ms or cancelled` })
    }, timeoutMs)
    try {
      child = spawn(target.command, [...target.args], {
        stdio: ['pipe', 'pipe', 'pipe'],
        env: { ...scrubbedParentEnv(), ...target.env },
        ...(target.cwd !== undefined && target.cwd !== '' ? { cwd: target.cwd } : {}),
        windowsHide: true,
      })
    } catch (error) {
      finish({ status: 'failed', detail: sanitizeError(error) })
      return
    }
    child.on('error', (error) => finish({ status: 'failed', detail: sanitizeError(error) }))
    child.on('exit', (code, signalName) => {
      if (!settled) {
        finish({ status: 'failed', detail: `process exited before initialize response (code ${code ?? 'null'}${signalName ? `, signal ${signalName}` : ''})` })
      }
    })
    child.stdout?.on('data', (chunk: Buffer) => {
      buffer += chunk.toString('utf8')
      let index: number
      while ((index = buffer.indexOf('\n')) !== -1) {
        const line = buffer.slice(0, index).trim()
        buffer = buffer.slice(index + 1)
        if (line === '') continue
        let message: { id?: unknown; result?: { serverInfo?: { name?: unknown; version?: unknown } } } | undefined
        try {
          message = JSON.parse(line) as typeof message
        } catch {
          continue
        }
        if (message !== null && typeof message === 'object' && message.id === 1 && message.result !== undefined) {
          const serverInfo = message.result.serverInfo ?? {}
          const name = typeof serverInfo.name === 'string' && serverInfo.name !== ''
```

</details>

**依据 3 · 源码核查**：[src/index.ts:115-133](https://github.com/PerryLink/dsh-mcp-panel/blob/b4a9f627998f8991c3682cbfd8413d16f0bfe710/src/index.ts#L115-L133)

状态与主动 Jobs 入口保持独立。

<details>
<summary>查看原文（19行）</summary>

```text
  // Consumer — consumes the shipped mcp/status seam (live events + one-shot query seed) and feeds observations to the panel service.
  // Consume the shipped upstream seam: live events plus a one-shot query
  // seed from the (optional) status service when it is already mounted.
  ctx.on(MCP_STATUS_EVENT, (payload) => { service.observe(payload) })
  const query = ctx.get('mcpStatus') as McpStatusQuery | undefined
  if (query !== undefined) {
    for (const status of query.list()) service.observe(status)
  }

  // The /mcp command: only where a human-command registry is composed.
  ctx.inject(['commands'], (scope) => {
    scope.effect(() => scope.commands.register(mcpCommand(service, resolved.outputLanguage)), 'dsh-mcp-panel: /mcp command')
  })

  // The jobs controller serves the panel probe action AND the optional tool.
  ctx.inject(['jobs'], (scope) => {
    scope.effect(() => scope.jobs.attachController('dsh-mcp-panel'), 'dsh-mcp-panel: jobs controller')
    if (resolved.probeEnabled) {
      scope.effect(() => scope.tools.register(mcpProbeTool(service, scope.jobs, resolved.probeTimeoutMs)), 'dsh-mcp-panel: probe tool')
```

</details>

#### 缺口

- 没有任务对照和配置副本恢复记录
  **影响**：限定当前材料支持的采用范围
  **进一步探讨**：只用本地模拟状态或授权测试工具比对握手、工具结果和实际配置差异

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

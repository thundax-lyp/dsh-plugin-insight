# DSH Univer Office

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[da5f324](https://github.com/dream-num/dsh-univer-office/tree/da5f3246e112d7f77be57760ac136c045d5f43ad)

<!-- BEGIN META -->
[![GitHub ★ 789](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=789&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dream-num/dsh-univer-office) [![npm 30d 62,159](https://img.shields.io/static/v1?label=npm+30d&message=62%2C159&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-univer-office) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-univer-office)
<!-- END META -->

> **功能**：在 DSH 中预览与编辑 Office 文档，借助 Univer 工作副本审阅助手改动并导出文件。

> **亮点**：[Q01](#research-q01) 的目标和草稿绑定，加上 [Q02](#research-q02) 的左右版本展示，让审阅者可以在原会话里识别候选并决定发布；工作树和比较渲染基础来自 Univer 的组件。

> **主要限制**：[Q02](#research-q02) 的过期刷新与合并请求分开，界面所见版本没有作为本次合并参数。[Q03](#research-q03) 的导出也有独立来源选择，交付前应核对真实版本和文件内容。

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
  - [Q01 · 模型怎样把修订留在当前会话可复核的工作副本？](#detail-section-11)
  - [Q02 · 差异窗格看到的版本与浏览器提交的合并是否共同绑定？](#detail-section-12)
  - [Q03 · 如何确保交出的文件来自预期工作表和版本？](#detail-section-13)
  - [Q04 · 怎样与手工副本对照，识别复核成本是否值得？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：负责复核重复工作簿任务的用户，要在交付前确认公式、结构和版本。

人工为同一原件另存副本，使用 Office 工具比对工作表后交付。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工作树管理 | 针对会话文件建立或管理可审阅草稿 | 编辑要求可写文件与草稿状态，合并和舍弃另有审批 |
| 文档操作 | 在显式 Unit 中执行修订 | 依赖宿主授权和可用网关 |
| 版本比较 | 并排核对草稿及另一版本 | 看到过期时刷新，不代表合并绑定所见版本 |
| 文件导出 | 从指定 Unit 取产物 | 确认主线或草稿来源，格式须重新验收 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 可用的 DSH Host 与匹配 Web Client | 必需 | 装载宿主及会话预览服务 | 回人工副本 |
| 会话授权及可写目标 | 改动和导出必需 | 可写草稿及导出目录 | 暂停插件操作，改用原应用读人工副本 |
| 隔离环境及合成副本 | 本次试用必要 | 限定脚本运行未知和旧文件迁移影响 | 勿在插件内打开旧版原件 |
| Univer 网关与比较渲染 SDK | 流程必需 | 解析工作树、比较和导出 | 保留原件，单独检查环境 |
| Chromium 系浏览器 | 截图或特定渲染操作需要 | 出图及测量 | 回原应用观察 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 审阅者复制一份有已知公式的表 | 保留原件及预计结果 |
| 编辑 | 助手在选定 Unit 工作树里改公式 | 跟踪工作树，缺少权限时停止 |
| 审阅与归档 | 审阅者刷新差异、确认合并，另存并重开 | 主线、导出及已知公式一致 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和本地网关资源 | 检查授权与样本 | 准备耗时未知 |
| 持续 | 模型、渲染与工件空间 | 复核差异、公式和导出 | 单次合格任务成本未知 |
| 恢复 | 副本和重试资源 | 回读主线，定位差异、恢复备份 | 冲突率与恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 审阅关联 | 草稿目标和查看器版本分明 | 并发时所见与所合是否始终一致 |
| 导出 | 从指定 Unit、工作树或主线交给转换器 | 公式、样式、结构保真 |

> **思考**：[Q02](#research-q02) 的过期刷新与合并请求分开，界面所见版本没有作为本次合并参数。[Q03](#research-q03) 的导出也有独立来源选择，交付前应核对真实版本和文件内容。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 的目标和草稿绑定，加上 [Q02](#research-q02) 的左右版本展示，让审阅者可以在原会话里识别候选并决定发布；工作树和比较渲染基础来自 Univer 的组件。

宿主入口分别装配 provider、路由、工具和 Skill。比较窗格适配层依赖固定发布的独立组件。比较过期、当前合并及导出分别返回状态，这些分层利于诊断，但尚缺连接各步骤的可读回执。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的过期刷新与合并请求分开，界面所见版本没有作为本次合并参数。[Q03](#research-q03) 的导出也有独立来源选择，交付前应核对真实版本和文件内容。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先对照含两张表的合成工作簿，单独记录草稿、合并回读和原应用打开结果。遇版本不一致或公式失真时使用保留的人工副本。只测试自己提供的无害脚本及隔离合成副本，旧版原件即便只读查询也不要用插件打开。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定源码的会话装配、授权、草稿、比较和导出路径。宿主兼容、对照收益和格式保真仍待实测。

- 已检查：作者 README、包清单、源码路径 src/client/index.tsx、src/host/tools/definitions/worktree.ts、src/host/tools/definitions/execute.ts、src/host/provider/gateway-univer-service.ts、src/host/provider/unit-content-operations.ts、src/host/adapters/unit-content/worker.ts、src/host/adapters/unit-content/protocol.ts、src/workers/unit-content/entry.ts、src/host/adapters/unit-content/runtime-pool.ts、src/shared/unit-content-session.ts、package.json、src/viewer-app/ui/app-view.tsx、src/viewer-app/core/create-collab-web-comparison-univer.ts、src/host/tools/plugin.ts、src/viewer-app/ui/app.tsx、src/gateway-app/collab-service.ts、src/host/tools/definitions/export.ts、src/host/service/workspace.ts、README.md、src/host/tools/definitions/inspect.ts、src/gateway-app/transport/http.ts、src/gateway-app/univerfile-manager.ts、src/gateway-app/gateway-file-runtime.ts、packages/univerfile-sqlite/src/open.ts、packages/univerfile-sqlite/src/upgrade/backup.ts、packages/univerfile-sqlite/src/upgrade/upgrade.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交抽读宿主、工作树、查看器和导出链路。没有执行目标代码，未验证外部协作 SDK 对文件与网络的限制，也未检查所有 Office 类型。
- 下一步：建议以已知公式和并发修改的合成样本验证比较、合并和导出。源码核查保留静态边界。

**分析版本**

- **仓库**：[dream-num/dsh-univer-office](https://github.com/dream-num/dsh-univer-office)
- **版本号**：0.6.3（[固定提交 da5f324](https://github.com/dream-num/dsh-univer-office/tree/da5f3246e112d7f77be57760ac136c045d5f43ad)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出将比较所见修订写入合并确认回执并在漂移时要求重审。用合成并发样本比较错交付和额外人工负担，当前属于待验证假设。

建议以已知公式和并发修改的合成样本验证比较、合并和导出。源码核查保留静态边界。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 45 | 3644 | — | — | 45884 |
| .mjs | source | 10 | 1150 | 974 | 113 | — |
| .ts | source | 362 | 34421 | 30225 | 1572 | — |
| .md | example | 2 | 62 | — | — | 553 |
| .ts | test | 37 | 9038 | 8228 | 349 | — |
| .tsx | source | 65 | 6951 | 6260 | 274 | — |
| .tsx | example | 1 | 174 | 171 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/dream-num/dsh-univer-office/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=11&color=737b86&logo=github)](https://github.com/dream-num/dsh-univer-office/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/dream-num/dsh-univer-office/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 内复核助手修订的工作簿时，工作副本、差异视图与导出能否提供人工文件副本缺少的可追踪交付？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 模型怎样把修订留在当前会话可复核的工作副本？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

核对公式和结构改动时，审阅者需要知道各处修改属于哪份副本；人工耗时及其占比未测。DSH 浏览器客户端注册会话预览卡，并可为工作树提供入口。助手先以会话权限解析可写文件并建立工作树，运行时还要求明确的工作树和 Unit 标识。宿主转发前，要求 Facade 代码正文和可读脚本文件二选一。服务取到代码后检查目标工作树仍为草稿，再交给执行器并使对应缓存失效。执行有单次本地 Node worker 与协作 worker 池两种路径，两路均把目标交给协作 SDK，在 write 模式执行，有变更再提交，返回修订号。已确认会话文件规则在工具入口决定允许的目标和脚本来源；本包的 worker 参数绑定工作树和 Unit，但不传递 DSH 会话文件策略。独立进程与工作树授权不能证明脚本运行时的文件、网络隔离，外部 SDK 的内部限制未核验。此路径把任务、目标和草稿串起来，适合在无敏感数据的隔离环境反复核对。对只改一个确定单元格的人，人工打开副本可能省去环境准备。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.tsx:42-64](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/client/index.tsx#L42-L64)

客户端登记对话定义与预览卡。

<details>
<summary>查看原文（23行）</summary>

```text
  const uiConversation = ctx.get('uiConversation') as { events: UiConversationEvents } | undefined
  if (uiConversation === undefined) {
    throw new Error('dsh-univer-office: active DSH Client exposes no uiConversation service')
  }
  // A reload on the same fiber must tolerate re-registering the definition.
  try {
    uiConversation.events.register(univerTurnDefinition)
  } catch (error) {
    if (!(error instanceof Error) || !error.message.includes('already registered')) throw error
  }
  ctx.effect(() => ctx.locale.register(UNIVER_LOCALE_NAMESPACE, { zh, en }), 'univer: dictionaries')
  ctx.effect(
    () =>
      ctx.slots.inject('conversation.chat.turnTail', () =>
        ctx.slots.register(
          {
            name: 'conversation.chat.turnTail',
            id: 'univer-turn-preview',
            locale: UNIVER_LOCALE_NAMESPACE,
            inject: () => ({ getViewerLocale, preferences })
          },
          PreviewCard
        )
```

</details>

**依据 2 · 源码核查**：[src/host/tools/definitions/worktree.ts:33-61](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/tools/definitions/worktree.ts#L33-L61)

以会话作用域解析目标，再创建或操作工作树。

<details>
<summary>查看原文（29行）</summary>

```text
    async execute(args, exec) {
      const scope = toolFileScope(ctx, exec)
      const target = await resolveWritableUniverPath(scope, args.file)
      if (args.action === 'create') {
        return stripGatewaySuccessEnvelope(
          await ctx.univer.worktree(
            {
              action: 'create',
              workspace: target.workspace,
              file: target.path,
              ...(args.name === undefined ? {} : { name: args.name })
            },
            exec.signal
          )
        )
      }
      if (args.worktreeId === undefined || args.worktreeId.length === 0) {
        throw new UniverError(
          `univer_worktree ${args.action} requires worktreeId.`,
          'INVALID_REQUEST'
        )
      }
      return stripGatewaySuccessEnvelope(
        await ctx.univer.worktree(
          {
            action: args.action,
            workspace: target.workspace,
            file: target.path,
            worktreeId: worktreeId(args.worktreeId)
```

</details>

**依据 3 · 源码核查**：[src/host/tools/definitions/execute.ts:38-50](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/tools/definitions/execute.ts#L38-L50)

显式传递文件、工作树和 Unit。

<details>
<summary>查看原文（13行）</summary>

```text
    async execute(args, exec) {
      const scope = toolFileScope(ctx, exec)
      const target = await resolveWritableUniverPath(scope, args.file)
      const source = await resolveExecutionCode(scope, args.code, args.codeFile)
      return ctx.univer.executeUnitContent(
        {
          workspace: target.workspace,
          file: target.path,
          ...source,
          worktreeId: worktreeId(args.worktreeId),
          unitId: unitId(args.unitId)
        },
        exec.signal
```

</details>

**依据 4 · 源码核查**：[src/host/tools/definitions/execute.ts:61-75](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/tools/definitions/execute.ts#L61-L75)

代码正文和可读文件二选一。

<details>
<summary>查看原文（15行）</summary>

```text
async function resolveExecutionCode(
  scope: FileScope,
  code: string | undefined,
  codeFile: string | undefined
): Promise<ExecutionSource> {
  const selectedCode = code?.trim() ? code : undefined
  const selectedCodeFile = codeFile?.trim() ? codeFile : undefined
  if (selectedCode !== undefined && selectedCodeFile === undefined) {
    return { code: selectedCode }
  }
  if (selectedCodeFile !== undefined && selectedCode === undefined) {
    const source = await resolveReadableFile(scope, selectedCodeFile)
    return { codeFile: source.path }
  }
  throw new UniverError('Provide exactly one of code or codeFile.', 'INVALID_EXECUTION_SOURCE')
```

</details>

**依据 5 · 源码核查**：[src/host/provider/gateway-univer-service.ts:282-312](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/provider/gateway-univer-service.ts#L282-L312)

草稿状态检查、实际执行调用与缓存失效。

<details>
<summary>查看原文（31行）</summary>

```text
  async executeUnitContent(
    request: ExecuteUnitContentRequest,
    signal?: AbortSignal
  ): Promise<UniverOperationResult> {
    await assertWritableFile(request.workspace, request.file)
    let code: string
    if ('code' in request) {
      code = request.code
    } else {
      await assertReadableFile(request.workspace, request.codeFile)
      try {
        code = await readFile(request.codeFile, { encoding: 'utf8', signal })
      } catch (cause) {
        signal?.throwIfAborted()
        throw new UniverError('Cannot read the requested codeFile.', 'CODE_FILE_READ_FAILED', {
          cause
        })
      }
    }
    const gateway = await this.requireGateway()
    await this.requireWorktreeStatus(gateway, request.file, request.worktreeId, 'draft')
    const result = await this.unitContent.execute(
      gateway,
      request.file,
      code,
      request.worktreeId,
      request.unitId,
      signal
    )
    this.invalidate(request.file, request.worktreeId)
    return result
```

</details>

**依据 6 · 源码核查**：[src/host/provider/unit-content-operations.ts:95-123](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/provider/unit-content-operations.ts#L95-L123)

根据配置调度单次 worker 或池化协作 runtime。

<details>
<summary>查看原文（29行）</summary>

```text
  async execute(
    gateway: string,
    file: string,
    code: string,
    worktreeId: string,
    unitId: string,
    signal?: AbortSignal
  ): Promise<UniverOperationResult> {
    const target = await this.resolveTarget(gateway, file, unitId, worktreeId)
    if (this.runtimes === undefined) {
      const result = await this.worker.run(
        { ...target, operation: 'execute', code, worktreeId },
        signal
      )
      return { ok: true, operation: 'execute', file, result }
    }
    const execution = await this.runtimes.use(target, signal, (session) =>
      executeUnitContent(session, code)
    )
    return {
      ok: true,
      operation: 'execute',
      file,
      result: {
        committed: execution.committed,
        filePath: target.filePath,
        ...(execution.revision === undefined ? {} : { revision: execution.revision }),
        unitId: target.unitId,
        value: execution.value,
```

</details>

**依据 7 · 源码核查**：[src/host/adapters/unit-content/worker.ts:13-20](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/adapters/unit-content/worker.ts#L13-L20)

单次路径由宿主启动本地 Node 子进程。

```text
  /** Run one request and return its JSON result. */
  async run(request: UnitContentWorkerRequest, signal?: AbortSignal): Promise<JsonValue> {
    signal?.throwIfAborted()
    const child = spawn(process.execPath, [UNIT_CONTENT_WORKER_ENTRY], {
      env: unitContentWorkerEnvironment(),
      stdio: ['pipe', 'pipe', 'pipe'],
      windowsHide: true
    })
```

**依据 8 · 源码核查**：[src/host/adapters/unit-content/protocol.ts:3-12](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/adapters/unit-content/protocol.ts#L3-L12)

单次 worker 目标有工作树和 Unit，无 DSH 会话策略字段。

<details>
<summary>查看原文（10行）</summary>

```text
/** Unit and collaboration scope passed to the package-local worker. */
export interface UnitContentWorkerTarget {
  readonly gatewayOrigin: string
  readonly commitTimeoutMs: number
  readonly fileKey: string
  readonly filePath: string
  readonly unitId: string
  readonly unitType: number
  readonly worktreeId?: string
}
```

</details>

**依据 9 · 源码核查**：[src/workers/unit-content/entry.ts:123-137](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/workers/unit-content/entry.ts#L123-L137)

单次路径取得协作 runtime 后调用实际执行器。

<details>
<summary>查看原文（15行）</summary>

```text
  const collaboration = await loadUnitContentRuntime(request)
  try {
    await pullUnitContent(collaboration)
    switch (request.operation) {
      case 'inspect':
        return await inspectUnitContent(collaboration, request.query)
      case 'execute': {
        const execution = await executeUnitContent(collaboration, request.code)
        return {
          committed: execution.committed,
          filePath: request.filePath,
          ...(execution.revision === undefined ? {} : { revision: execution.revision }),
          unitId: request.unitId,
          value: execution.value,
          worktreeId: request.worktreeId
```

</details>

**依据 10 · 源码核查**：[src/host/adapters/unit-content/runtime-pool.ts:32-59](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/adapters/unit-content/runtime-pool.ts#L32-L59)

池化路径使用 SDK 创建协作 worker 池、拉取和释放 lease。

<details>
<summary>查看原文（28行）</summary>

```text
  constructor(private readonly options: UnitContentRuntimePoolOptions) {
    this.pool = createUniverCollaborationRuntimePool<RuntimeInit>({
      entry: COLLABORATION_RUNTIME_WORKER_ENTRY,
      env: unitContentWorkerEnvironment(),
      openTimeoutMs: options.operationTimeoutMs,
      operationTimeoutMs: options.operationTimeoutMs,
      cache: { idleTtlMs: options.idleTtlMs, maxEntries: options.maxEntries }
    })
  }

  /** Run one operation on a current runtime for `target`. */
  async use<T>(
    target: UnitContentWorkerTarget,
    signal: AbortSignal | undefined,
    run: (session: UnitContentSession) => Promise<T>
  ): Promise<T> {
    try {
      const lease = await this.acquire(runtimeKey(target), runtimeInit(target), signal)
      try {
        const result = await this.abortable(lease, signal, async () => {
          await pullUnitContent(lease)
          return await run(lease)
        })
        await lease.release()
        return result
      } catch (error) {
        if (signal?.aborted === true) void this.track(lease.invalidate())
        else await lease.invalidate()
```

</details>

**依据 11 · 源码核查**：[src/host/adapters/unit-content/runtime-pool.ts:139-147](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/adapters/unit-content/runtime-pool.ts#L139-L147)

池化初始化传协作目标，没有 DSH 会话文件策略。

```text
function runtimeInit(target: UnitContentWorkerTarget): RuntimeInit {
  return {
    gatewayOrigin: target.gatewayOrigin,
    commitTimeoutMs: target.commitTimeoutMs,
    fileKey: target.fileKey,
    unitId: target.unitId,
    unitType: target.unitType,
    ...(target.worktreeId === undefined ? {} : { worktreeId: target.worktreeId })
  }
```

**依据 12 · 源码核查**：[src/shared/unit-content-session.ts:64-77](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/shared/unit-content-session.ts#L64-L77)

通过 SDK 准备 Facade 程序、在 write 模式执行并提交变更。

<details>
<summary>查看原文（14行）</summary>

```text
/** Run Facade code in write mode and commit whatever it changed. */
export async function executeUnitContent(
  session: UnitContentSession,
  code: string
): Promise<UnitContentExecution> {
  const program = prepareContentExecutionProgram({
    code,
    unitId: session.unitId,
    unitType: unitContentKind(session.unitType)
  })
  const execution = await session.execute({ code: program, mode: 'write' })
  const value = execution.value as JsonValue
  if (execution.mutations.length === 0) return { committed: false, value }
  return { committed: true, revision: await commitAll(session), value }
```

</details>

#### 缺口

- 尚未验证固定宿主的工具披露和 Client 预览能同时工作。
  **影响**：决定该工作流能否在读者环境中成立。
  **进一步探讨**：在隔离会话创建一个含已知公式的副本，核对工具出现、窗口预览和原文件状态。
- 未核第三方协作 SDK 的内部运行限制。
  **影响**：不能依赖该工具读写策略隔离脚本运行环境。
  **进一步探讨**：仅对自写的无害脚本和合成副本开展隔离环境验收。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 差异窗格看到的版本与浏览器提交的合并是否共同绑定？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

静态证据支持差异预览和合并控制，但两者的标识不融为同一承诺。当前查看器从独立依赖载入比较组件，将左右数据交给比较窗格，响应含修订号时才附上该侧版本，并提供只读渲染适配。快照标为过期时界面提供主动刷新。模型通过工作树工具合并或舍弃时，宿主返回询问用户的审批结果。界面合并按钮检查已有预览冲突并弹确认，实际请求携带工作树标识，没携带刚才所看版本。网关按工作树与合并锁处理，对删除冲突或服务异常有分支。因此服务冲突检查仍可能拒绝写入，但不能据按钮或并排展示推断编辑人同意的正是实际合入的版本。合并后先重新读取主线证据再交付。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:291-295](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/package.json#L291-L295)

独立比较组件固定在 1.0.0-rc.3。

```text
    "@univerjs/thread-comment-ui": "1.6.3",
    "@univerjs/ui": "1.6.3",
    "@univerkit/unit-comparison-viewer": "1.0.0-rc.3",
    "@vitejs/plugin-react": "6.1.0",
    "busboy": "^1.6.0",
```

**依据 2 · 源码核查**：[src/viewer-app/ui/app-view.tsx:1033-1062](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/viewer-app/ui/app-view.tsx#L1033-L1062)

左右版本和数据传入实际比较组件。

<details>
<summary>查看原文（30行）</summary>

```text
  if (data === undefined || snap.comparisonSession === undefined) {
    return <div className="min-h-0 flex-1" />
  }
  const session = snap.comparisonSession
  const comparison = {
    result: data.context,
    left: {
      label: session.left.label,
      ...(data.response.left.revision === undefined
        ? {}
        : { revision: data.response.left.revision }),
      unitData: data.leftUnitData ?? null
    },
    right: {
      label: session.right.label,
      ...(data.response.right.revision === undefined
        ? {}
        : { revision: data.response.right.revision }),
      unitData: data.rightUnitData ?? null
    }
  } as UnitComparisonViewerValue
  return (
    <UnitComparisonViewer
      key={`${comparison.result.comparisonId}:${comparison.result.unit.unitId}`}
      comparison={comparison}
      createUniver={createCollabWebComparisonUniver}
      leftHeaderControl={<ComparisonSourceSelect app={app} snap={snap} />}
      locale={sdkLocaleOf(snap.lang)}
      darkMode={snap.appearance === 'dark'}
    />
```

</details>

**依据 3 · 源码核查**：[src/viewer-app/core/create-collab-web-comparison-univer.ts:34-51](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/viewer-app/core/create-collab-web-comparison-univer.ts#L34-L51)

比较窗格创建渲染实例并阻止本地编辑命令。

<details>
<summary>查看原文（18行）</summary>

```text
    options.container.id ||= `comparison-pane-${Math.random().toString(36).slice(2)}`
    renderPreset.registerViewRendering(univer, {
      container: options.container.id,
      assetIoOwner: renderPreset.ViewAssetIoOwner.Local,
      license: renderPreset.TEST_LICENSE,
      workbenchChrome: 'hidden',
      sheetTableUI: { hideAnchor: true },
      unitType: toUniverInstanceType(options.unitType)
    })

    const injector = univer.__getInjector()
    if (!injector.has(CollaborationController)) {
      injector.add([
        CollaborationController,
        { useValue: { entityInit$: EMPTY } as unknown as CollaborationController }
      ])
    }
    blockLocalEditingCommands(injector.get(ICommandService))
```

</details>

**依据 4 · 源码核查**：[src/viewer-app/ui/app-view.tsx:904-916](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/viewer-app/ui/app-view.tsx#L904-L916)

过期状态触发刷新入口。

<details>
<summary>查看原文（13行）</summary>

```text
          {snap.comparisonMode && (
            <>
              {snap.comparisonData?.response.stale && (
                <Button
                  variant="outline"
                  size="sm"
                  className="h-auto min-h-8 max-w-full py-1.5 leading-4 whitespace-normal"
                  onClick={() => void app.refreshUnitComparison()}
                >
                  <RefreshCw />
                  <span className="min-w-0 wrap-anywhere">{t().topbar.refreshComparison}</span>
                </Button>
              )}
```

</details>

**依据 5 · 源码核查**：[src/host/tools/plugin.ts:136-146](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/tools/plugin.ts#L136-L146)

模型合并或舍弃的 pre-execute 审批。

<details>
<summary>查看原文（11行）</summary>

```text
  ctx.on('tools/pre-execute', (exec, next) => {
    if (exec.name !== 'univer_worktree' || !isRecord(exec.arguments)) return next()
    const action = exec.arguments.action
    if (action !== 'merge' && action !== 'discard') return next()
    return Promise.resolve({
      kind: 'ask',
      reason:
        action === 'merge'
          ? 'Merging publishes the selected Univer worktree into trunk.'
          : 'Discarding permanently removes the selected Univer worktree changes.'
    })
```

</details>

**依据 6 · 源码核查**：[src/viewer-app/ui/app.tsx:1463-1494](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/viewer-app/ui/app.tsx#L1463-L1494)

浏览器确认后按工作树合并，分开回读、冲突和异常。

<details>
<summary>查看原文（32行）</summary>

```text
  public async doMerge(worktreeId: string): Promise<void> {
    const worktree = this.worktrees.get(worktreeId)
    const ok = await confirmDialog({
      title: t().modal.mergeTitle,
      body: t().modal.mergeBody(escapeHtml(worktree?.name ?? worktreeId)),
      chips: this.actionUnitChips(worktreeId),
      confirmLabel: t().modal.mergeConfirm,
      icon: 'merge',
      tone: 'info'
    })
    if (!ok) {
      return
    }
    this.setBusy(true)
    try {
      const res = await this.control.merge(worktreeId)
      if (res.error.code !== 1) {
        throw new Error(res.error.message || 'Unknown gateway error')
      }
      if (res.ok) {
        toast(t().toast.merged)
        // Refresh trunk units (and worktree statuses) before returning home so the file list
        // reflects the merge even if the Univerfile WebSocket event has not arrived yet.
        await this.reloadAll()
        this.exitToHome()
      } else {
        await conflictDialog(res.failedUnit)
      }
    } catch (error) {
      toast(t().toast.mergeFailed(String(error)))
    } finally {
      this.setBusy(false)
```

</details>

**依据 7 · 源码核查**：[src/gateway-app/collab-service.ts:574-596](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/gateway-app/collab-service.ts#L574-L596)

网关串行协调并核对删除与主线版本的冲突。

<details>
<summary>查看原文（23行）</summary>

```text
  public merge(worktreeId: string): Promise<MergeOutcome> {
    return this._lock.run(`worktree:${worktreeId}`, () =>
      this._lock.run('merge', async () => {
        let worktree = requireWorktree(this.runtime, worktreeId)
        const deleted = this.runtime.worktreeAdapter.listDeletedUnits(worktreeId)
        const worktreeUnitIds = this.worktreeUnits(worktreeId).map((unit) => unit.unitId)
        const trunkById = new Map(this.listUnits().map((unit) => [unit.unitId, unit]))
        const deleteConflict = deleted.find((unit) => {
          const baseline = worktree.baseline[unit.unitId]
          const trunk = trunkById.get(unit.unitId)
          return (
            unit.deleteFromTrunk &&
            baseline !== undefined &&
            trunk !== undefined &&
            trunk.headRev > baseline
          )
        })
        if (deleteConflict) {
          return {
            ok: false,
            conflict: true,
            failedUnit: deleteConflict.unitId
          }
```

</details>

**依据 8 · 源码核查**：[src/gateway-app/collab-service.ts:626-651](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/gateway-app/collab-service.ts#L626-L651)

底层合并按工作树，冲突分支与后续删除分别处理。

<details>
<summary>查看原文（26行）</summary>

```text
        try {
          await this.runtime.worktreeService.mergeWorktree(
            { worktreeID: worktreeId },
            callOptions(worktree.agentId || 'local', {
              [UNIVERFILE_UNIT_METADATA_KEY]: {
                unitNames: mergedUnitNames
              }
            })
          )
        } catch (error) {
          return {
            ok: false,
            conflict: true,
            failedUnit: errorUnitId(error) ?? ''
          }
        }

        const trunkDeletes = deleted.filter((unit) => unit.deleteFromTrunk)
        if (trunkDeletes.length > 0) {
          await this.runtime.trunkService.deleteUnits(
            {
              unitIDs: trunkDeletes.map((unit) => unit.unitId),
              hardDelete: false
            },
            callOptions(worktree.agentId || 'local')
          )
```

</details>

#### 缺口

- 独立比较组件的发布包代码及宿主并发效果未核实。
  **影响**：无法证明过期提示总是及时，也不能判断复合操作中断后的恢复。
  **进一步探讨**：两人并发更新同一合成工作簿，记录预览版本、合并冲突、主线读回及重新打开结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何确保交出的文件来自预期工作表和版本？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、功能与机制

#### 完整回答

导出应当按可读来源文件、明确 Unit 和可写目标核对。工作树标识未传时从主线导出。CSV、TSV 的工作表或数据表选择是额外维度，不能把整个复合文档按一个结果验收。宿主先解析读写范围，服务再检查可读源与可写目标，将目标交给导出 worker。一个成功返回支持的仅是该调用产物。为防旧版本或格式丢失，应把预期工作树／主线与目标路径写在验收记录，并在原应用检查公式、格式和结构。只读检查会先要求用户能读该 .univer，再列出 Unit。网关首次打开旧格式时会触发文件升级，读取接口的权限条件不会让升级改为只读。升级先建立或复用经哈希核对的相邻备份，随后在候选文件上迁移、核验及复查原文件；确认后用重命名置换原文件，置换前失败会清理候选文件。早于 v2 的文件可能省略逻辑提交历史。验收只用隔离的合成副本，勿在插件中打开旧版原件，即使操作只打算查询。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/tools/definitions/export.ts:25-58](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/tools/definitions/export.ts#L25-L58)

要求 Unit，定义工作树与多表限定并解析文件权限。

<details>
<summary>查看原文（34行）</summary>

```text
      unitId: {
        type: 'string',
        required: true,
        description: 'Explicit Unit id from univer_status.'
      },
      worksheetId: {
        type: 'string',
        description:
          'Worksheet ID for CSV/TSV export from a Sheet Unit. Required when the workbook has multiple worksheets.'
      },
      tableId: {
        type: 'string',
        description:
          'Table ID for CSV/TSV export from a Base Unit. Required when the Base has multiple tables.'
      },
      worktreeId: { type: 'string', description: 'Optional worktree scope; omit to export trunk.' }
    },
    output: operationOutput,
    async execute(args, exec) {
      const scope = toolFileScope(ctx, exec)
      const [target, output] = await Promise.all([
        resolveReadableUniverPath(scope, args.file),
        resolveWritableOutput(scope, args.output)
      ])
      return ctx.univer.exportUnitContent(
        {
          workspace: target.workspace,
          file: target.path,
          output: output.path,
          ...(args.worksheetId === undefined ? {} : { worksheetId: args.worksheetId }),
          ...(args.tableId === undefined ? {} : { tableId: args.tableId }),
          unitId: unitId(args.unitId),
          ...(args.worktreeId === undefined ? {} : { worktreeId: worktreeId(args.worktreeId) })
        },
```

</details>

**依据 2 · 源码核查**：[src/host/service/workspace.ts:82-105](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/service/workspace.ts#L82-L105)

规范化真实路径后核对会话策略。

<details>
<summary>查看原文（24行）</summary>

```text
  const candidate = isAbsolute(value) ? resolve(value) : resolve(workspace, value)
  let canonical: string
  try {
    canonical = mustExist ? await realpath(candidate) : await canonicalizePotentialPath(candidate)
  } catch (error) {
    if (isPermissionError(error)) {
      throw new UniverError(
        'path cannot be accessed because permission was denied',
        'FILE_PERMISSION_DENIED',
        { cause: error }
      )
    }
    const message =
      mustExist && isMissingPathError(error) ? 'path does not exist' : 'path cannot be resolved'
    throw new UniverError(message, 'INVALID_FILE_PATH', { cause: error })
  }
  const authorized =
    typeof scope === 'string'
      ? workspacePath(workspace)
      : { cwd: workspacePath(workspace), policy: scope.policy }
  if (!allowed(authorized, canonical)) {
    throw new UniverError('Path is outside the session file permissions.', 'SESSION_SCOPE_DENIED')
  }
  return { workspace: authorized, path: canonical }
```

</details>

**依据 3 · 源码核查**：[src/host/provider/unit-content-operations.ts:130-151](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/provider/unit-content-operations.ts#L130-L151)

解析目标后调用实际导出 worker。

<details>
<summary>查看原文（22行）</summary>

```text
  async export(
    gateway: string,
    request: ExportUnitContentRequest,
    signal?: AbortSignal
  ): Promise<UniverOperationResult> {
    const target = await this.resolveTarget(
      gateway,
      request.file,
      request.unitId,
      request.worktreeId
    )
    const result = await this.worker.run(
      {
        ...target,
        operation: 'export',
        ...(request.worksheetId === undefined ? {} : { worksheetId: request.worksheetId }),
        ...(request.tableId === undefined ? {} : { tableId: request.tableId }),
        outputPath: resolveExportFile(request.output)
      },
      signal
    )
    return { ok: true, operation: 'export', file: request.file, result }
```

</details>

**依据 4 · 作者声明**：[README.md:185-190](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/README.md#L185-L190)

作者说明早期格式迁移和渲染依赖。

```text
Local paths are relative to the session working directory or absolute. With DSH's sandbox policy active, tools can read Host-readable inputs outside the workspace. In `workspace-write`, destinations must be under a DSH writable root (workspace, granted directories where supported, or platform temporary directories). `read-only` permits queries and inspection and blocks document edits, exports and screenshots. `danger-full-access` permits writes wherever the Host can write. For example, you can import a spreadsheet from a sibling directory into a draft in your workspace. Opening an interactive Viewer requires write access to the original. Hosts without the policy service retain workspace-only access.

- DeepSeek Harness and Node.js `>=22.19.0`.
- The file-tree preview needs no extra plugin: it registers a tab type on DSH's right sidebar and claims `dsh-resource://file/**` addresses ending in `.univer`. While `dsh-better-sidebar` (`^0.19.0`) is installed it takes over file addresses at the same priority with a broader pattern, so the preview is registered as one of its file viewers instead — both shapes are covered, and only one ever applies.
- Opening a legacy `.univer` file upgrades it in place to v3, even during a query in a read-only DSH session. The Host needs filesystem permission to create a backup beside the original and replace the file after migration and validation succeed. Failed upgrades leave the original unchanged. Opening the same unchanged file again reuses that backup instead of writing another copy.
- Screenshots, PDF printing, Slide layout checks, and SVG text measurement need a local Chromium-family browser. Chrome/Chromium and Microsoft Edge are detected automatically; set the `browserExecutablePath` option or the `UNIVER_RENDER_BROWSER` environment variable to point at a specific executable (for example Edge on Windows).
```

**依据 5 · 源码核查**：[src/host/tools/definitions/inspect.ts:52-63](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/tools/definitions/inspect.ts#L52-L63)

只读检查工具解析可读源及指定 Unit。

<details>
<summary>查看原文（12行）</summary>

```text
      const scope = toolFileScope(ctx, exec)
      const target = await resolveReadableUniverPath(scope, args.file)
      return ctx.univer.inspectUnitContent(
        {
          workspace: target.workspace,
          file: target.path,
          ...(args.elementIds === undefined ? {} : { elementIds: args.elementIds }),
          unitId: unitId(args.unitId),
          ...(args.range === undefined ? {} : { range: args.range }),
          ...(args.worktreeId === undefined ? {} : { worktreeId: worktreeId(args.worktreeId) })
        },
        exec.signal
```

</details>

**依据 6 · 源码核查**：[src/host/provider/unit-content-operations.ts:210-221](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/provider/unit-content-operations.ts#L210-L221)

检查与其他操作共享网关 Unit 清单解析。

<details>
<summary>查看原文（12行）</summary>

```text
  private async resolveTarget(
    gatewayOrigin: string,
    filePath: string,
    unitId: string | undefined,
    worktreeId: string | undefined
  ): Promise<UnitContentWorkerTarget> {
    const client = new GatewayClient(gatewayOrigin, this.gatewayRequestTimeoutMs)
    const listing =
      worktreeId === undefined
        ? await new GatewayFileApi(client).listUnits(filePath)
        : await new GatewayWorktreeApi(client).listUnits(filePath, worktreeId)
    const unit = selectUnit(mapUnits(listing), unitId)
```

</details>

**依据 7 · 源码核查**：[src/gateway-app/transport/http.ts:250-257](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/gateway-app/transport/http.ts#L250-L257)

查询处理前解析现有文件。

```text
    // Every other endpoint requires the univerfile to already exist (never creates).
    let univerfile: Univerfile
    try {
      univerfile = manager.resolveByKey(key)
    } catch (error) {
      sendUniverfileError(res, error)
      return
    }
```

**依据 8 · 源码核查**：[src/gateway-app/univerfile-manager.ts:80-93](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/gateway-app/univerfile-manager.ts#L80-L93)

首次打开现有文件进入新协作实例。

<details>
<summary>查看原文（14行）</summary>

```text
  /** Open an EXISTING univerfile; never creates. Throws `UniverfileNotFoundError` if the file is gone. */
  public openByPath(rawPath: string): Univerfile {
    const normalized = this._normalizeUniverfile(rawPath)
    this._evictIfDeleted(normalized)
    const existing = this._univerfiles.get(normalized)
    if (existing) {
      existing.lastAccessMs = Date.now()
      return existing.univerfile
    }
    if (!existsSync(normalized)) {
      throw new UniverfileNotFoundError(`univerfile not found: ${normalized}`)
    }
    return this._open(normalized, false)
  }
```

</details>

**依据 9 · 源码核查**：[src/gateway-app/univerfile-manager.ts:115-118](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/gateway-app/univerfile-manager.ts#L115-L118)

文件键解析转现有文件的打开流程。

```text
  /** Decode a `base64url(univerfile)` key, then open the existing univerfile. */
  public resolveByKey(key: string): Univerfile {
    return this.openByPath(this._decodeKey(key))
  }
```

**依据 10 · 源码核查**：[src/gateway-app/gateway-file-runtime.ts:63-70](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/gateway-app/gateway-file-runtime.ts#L63-L70)

Gateway 文件实例调用 openUniverfile。

```text
  public constructor(options: GatewayFileRuntimeOptions = {}) {
    const filename = options.dbPath ?? ':memory:'
    this._univerfile = openUniverfile(filename, { create: options.create === true })
    try {
      this.upgrade = this._univerfile.upgrade
      this.trunkAdapter = this._univerfile.trunk
      this.worktreeAdapter = this._univerfile.worktree
      this.historyAdapter = this._univerfile.history
```

**依据 11 · 源码核查**：[packages/univerfile-sqlite/src/open.ts:53-59](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/packages/univerfile-sqlite/src/open.ts#L53-L59)

打开既存文件前检测并执行升级。

```text
export function openUniverfile(path: string, options: OpenUniverfileOptions = {}): Univerfile {
  if (path === MEMORY || options.create === true) return create(path)
  if (!existsSync(path)) {
    throw new UniverfileError('FILE_NOT_FOUND', `.univer file not found: ${path}`)
  }
  return assemble(path, upgradeUniverfileSQLite(path), false)
}
```

**依据 12 · 源码核查**：[packages/univerfile-sqlite/src/upgrade/backup.ts:11-32](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/packages/univerfile-sqlite/src/upgrade/backup.ts#L11-L32)

复用或创建与原文件哈希一致的同目录备份。

<details>
<summary>查看原文（22行）</summary>

```text
export function createUniverfileBackup(
  filename: string,
  sourceFormat: 'v0' | 'v1' | 'v2'
): UniverfileBackup {
  try {
    const sourceHash = sha256(filename)
    const existing = findMatchingBackup(filename, sourceFormat, sourceHash)
    if (existing !== undefined) return existing
    const backupPath = join(
      dirname(filename),
      `${basename(filename)}.backup-${sourceFormat}-${Date.now()}-${randomUUID()}`
    )
    copyFileSync(filename, backupPath)
    const backupHash = sha256(backupPath)
    if (sourceHash !== backupHash) {
      throw new Error('backup hash does not match source hash')
    }
    return { path: backupPath, sha256: backupHash }
  } catch (error) {
    throw new UniverfileError('BACKUP_FAILED', `failed to back up ${filename}`, {
      cause: error
    })
```

</details>

**依据 13 · 源码核查**：[packages/univerfile-sqlite/src/upgrade/upgrade.ts:48-82](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/packages/univerfile-sqlite/src/upgrade/upgrade.ts#L48-L82)

迁移优先动候选副本，核验后置换原文件，旧格式历史与失败分支。

<details>
<summary>查看原文（35行）</summary>

```text
function upgradeLocked(filename: string): UniverfileUpgradeOutcome {
  const sourceFormat = detectUniverfileSQLiteFormat(filename)
  if (sourceFormat === 'v3') return { status: 'unchanged', format: 'v3' }
  const backup = createUniverfileBackup(filename, sourceFormat)
  const candidatePath = join(
    dirname(filename),
    `.${basename(filename)}.upgrade-${randomUUID()}.univer`
  )
  try {
    copyFileSync(backup.path, candidatePath)
    const preservedMergingWorktrees = migrateCandidate(candidatePath, sourceFormat)
    const verification = verifyV3Candidate(candidatePath)
    if (sha256(filename) !== backup.sha256) {
      throw new Error('source file changed while its upgrade candidate was prepared')
    }
    replaceCandidate(candidatePath, filename)
    return {
      status: 'upgraded',
      sourceFormat,
      targetFormat: 'v3',
      backupPath: backup.path,
      backupSha256: backup.sha256,
      omitted: sourceFormat === 'v2' ? [] : ['logical-commit-history'],
      preserved: { mergingWorktrees: preservedMergingWorktrees },
      warnings: [],
      verification
    }
  } catch (error) {
    if (existsSync(candidatePath)) unlinkSync(candidatePath)
    if (error instanceof UniverfileError) throw error
    throw new UniverfileError(
      'UPGRADE_FAILED',
      `failed to upgrade ${filename} from ${sourceFormat} to v3: ${error instanceof Error ? error.message : String(error)}`,
      { cause: error }
    )
```

</details>

#### 缺口

- 本轮未核跨 Office 版本的格式保真。
  **影响**：能打开文件仍可能丢掉条件格式、公式或隐藏表。
  **进一步探讨**：在已知输入的导出件中逐项读回公式、样式与工作表结构。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样与手工副本对照，识别复核成本是否值得？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先挑有两张表和可预判公式结果的低涉密样本，做同一任务两次。人工路径持有原件和另存副本，插件路径记录工作树、差异版本、合并结果与导出文件。首轮计环境及授权准备，持续阶段分记用户审阅时间与模型、渲染和存储，失败时计入回读、纠错与回到副本的时间。若同样资源下插件只减少切换界面，却增加结果核对或漏掉公式错误，就继续人工流程。可独立试一个待验证的改进，把比较结果与主线/工作树修订信息固定成合并确认回执，比较基准只用现有过期刷新加合并。遇到版本不一致时强制重新审阅，记录误合并和增加的确认成本。若两组错交付一样少，或额外确认拖慢大量本来正确的修订，假设就没有获得支持。

#### 证据与依据

**依据 1 · 源码核查**：[src/viewer-app/ui/app-view.tsx:904-916](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/viewer-app/ui/app-view.tsx#L904-L916)

现有比较过期刷新是对照机制。

<details>
<summary>查看原文（13行）</summary>

```text
          {snap.comparisonMode && (
            <>
              {snap.comparisonData?.response.stale && (
                <Button
                  variant="outline"
                  size="sm"
                  className="h-auto min-h-8 max-w-full py-1.5 leading-4 whitespace-normal"
                  onClick={() => void app.refreshUnitComparison()}
                >
                  <RefreshCw />
                  <span className="min-w-0 wrap-anywhere">{t().topbar.refreshComparison}</span>
                </Button>
              )}
```

</details>

**依据 2 · 源码核查**：[src/viewer-app/ui/app.tsx:1463-1494](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/viewer-app/ui/app.tsx#L1463-L1494)

当前合并从确认进入实际调用和回读。

<details>
<summary>查看原文（32行）</summary>

```text
  public async doMerge(worktreeId: string): Promise<void> {
    const worktree = this.worktrees.get(worktreeId)
    const ok = await confirmDialog({
      title: t().modal.mergeTitle,
      body: t().modal.mergeBody(escapeHtml(worktree?.name ?? worktreeId)),
      chips: this.actionUnitChips(worktreeId),
      confirmLabel: t().modal.mergeConfirm,
      icon: 'merge',
      tone: 'info'
    })
    if (!ok) {
      return
    }
    this.setBusy(true)
    try {
      const res = await this.control.merge(worktreeId)
      if (res.error.code !== 1) {
        throw new Error(res.error.message || 'Unknown gateway error')
      }
      if (res.ok) {
        toast(t().toast.merged)
        // Refresh trunk units (and worktree statuses) before returning home so the file list
        // reflects the merge even if the Univerfile WebSocket event has not arrived yet.
        await this.reloadAll()
        this.exitToHome()
      } else {
        await conflictDialog(res.failedUnit)
      }
    } catch (error) {
      toast(t().toast.mergeFailed(String(error)))
    } finally {
      this.setBusy(false)
```

</details>

**依据 3 · 源码核查**：[src/host/provider/unit-content-operations.ts:130-151](https://github.com/dream-num/dsh-univer-office/blob/da5f3246e112d7f77be57760ac136c045d5f43ad/src/host/provider/unit-content-operations.ts#L130-L151)

最终产物由独立导出任务产生。

<details>
<summary>查看原文（22行）</summary>

```text
  async export(
    gateway: string,
    request: ExportUnitContentRequest,
    signal?: AbortSignal
  ): Promise<UniverOperationResult> {
    const target = await this.resolveTarget(
      gateway,
      request.file,
      request.unitId,
      request.worktreeId
    )
    const result = await this.worker.run(
      {
        ...target,
        operation: 'export',
        ...(request.worksheetId === undefined ? {} : { worksheetId: request.worksheetId }),
        ...(request.tableId === undefined ? {} : { tableId: request.tableId }),
        outputPath: resolveExportFile(request.output)
      },
      signal
    )
    return { ok: true, operation: 'export', file: request.file, result }
```

</details>

#### 缺口

- 没有同题对照记录供估算人工时间、模型费用和合格率。
  **影响**：当前可评估试用范围，无法声称省时。
  **进一步探讨**：固定工作量、原应用、模型和验收表，分别采集两条路径并把错误样本计入。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

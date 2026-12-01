# DSH Univer Office

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[98966af](https://github.com/dream-num/dsh-univer-office/tree/98966af4524c0dda55e44b45a8efec173a10ee52)

<!-- BEGIN META -->
[![GitHub ★ 769](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=769&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dream-num/dsh-univer-office) [![npm 30d 70,855](https://img.shields.io/static/v1?label=npm+30d&message=70%2C855&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-univer-office) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-univer-office)
<!-- END META -->

> **功能**：在 DSH 中通过 Univer 预览文档、创建可审阅的工作副本，并导出 Office 文件。

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 将模型草稿、特定会话授权和宿主审阅串成路径。

> **主要限制**：[Q03](#research-q03) 文件有输出不能证明来于所审阅版本或格式完整。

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
  - [Q01 · 何时将普通 Excel 文件版本管理换成会话草稿？](#detail-section-11)
  - [Q02 · 模型调用审批、浏览器审阅和后端合并各自负责什么？](#detail-section-12)
  - [Q03 · 导出文件时为何要核对来源，打开即可算合格吗？](#detail-section-13)
  - [Q04 · 用什么判据比较插件和人工文件副本？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要检查模型修改工作簿的数据、公式和交付内容后再发布。

人工文件副本与外部表格工具可以核对相同工作。插件增加会话和工作树绑定。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工作树 | 在草稿编辑 | 合并前核审批 |
| 导出 | 输出指定 Unit | 核对来源及结果 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 Gateway | 必需 | 会话文档编辑 | 留原件 |
| 会话文件权限 | 必需 | 限制来源及目标 | 拒绝动作 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户建立合成工作簿 | 保留备份 |
| 核对 | 审阅并用原应用检查导出 | 验证实际公式和版本 |
| 退出 | 出现来源疑问回手工副本 | 不覆盖原件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地服务未知 | 核版本和权限 | 未实际加载 |
| 持续 | 模型与转换开销未知 | 检查差异 | 保真未测 |
| 失败 | 需要保留文件 | 核对主线和导出 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 草稿与发布 | 工作树与主线分开 | 冲突后恢复 |
| 文件导出 | 指定输出与 Unit | 格式保真 |

> **思考**：[Q03](#research-q03) 文件有输出不能证明来于所审阅版本或格式完整。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) [Q02](#research-q02) 将模型草稿、特定会话授权和宿主审阅串成路径。

批准工具动作和浏览器状态变更分别核对；导出结果需要原生应用复核。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 文件有输出不能证明来于所审阅版本或格式完整。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用隔离合成表对照正常副本和重开结果。来源不明回人工文件。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查源码分层与调用条件。实际兼容、权限行为、格式和收益未实测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/gateway-app/collab-service.ts、src/gateway-app/transport/http.ts、src/host/index.ts、src/host/service/workspace.ts、src/host/tools/definitions/export.ts、src/host/tools/definitions/worktree.ts、src/host/tools/plugin.ts、src/host/webServer/routes/worktree-action.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根宿主、会话文件权限、Gateway 及导出工具，未执行 SDK 或全量转换。
- 下一步：用已知工作表和合成冲突检查两侧状态和 Office 重开。未运行。

**分析版本**

- **仓库**：[dream-num/dsh-univer-office](https://github.com/dream-num/dsh-univer-office)
- **版本号**：0.6.2（[固定提交 98966af](https://github.com/dream-num/dsh-univer-office/tree/98966af4524c0dda55e44b45a8efec173a10ee52)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 检验并列显示工作树、合并和导出核验能否减少错误交付。

用已知工作表和合成冲突检查两侧状态和 Office 重开。未运行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 47 | 3783 | — | — | 46646 |
| .mjs | source | 10 | 1158 | 982 | 113 | — |
| .ts | source | 403 | 41019 | 36405 | 1683 | — |
| .tsx | source | 75 | 10665 | 9799 | 282 | — |
| .ts | test | 49 | 11468 | 10534 | 356 | — |
| .tsx | test | 4 | 521 | 481 | 3 | — |
| .md | example | 2 | 62 | — | — | 553 |
| .tsx | example | 1 | 174 | 171 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/dream-num/dsh-univer-office/issues?q=is%3Aissue+is%3Aopen) [![近30天关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/dream-num/dsh-univer-office/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)

暂未获取：近30天新建。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查文档工作树、批准和 Office 导出各自的作用。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 何时将普通 Excel 文件版本管理换成会话草稿？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

对反复核对公式、样式和数据的操作者，插件允许把 DSH 的助手编辑限定为有明确 file 和 worktreeId 的工作副本。根插件加载宿主 provider、Web、可选工具；模型新建或更改工作树时，工具先取会话文件权限，再选规范化可写目标。比较手工保存两份 Excel，增量是以宿主会话中的工作树状态追踪审阅；仍须复核文件和工作副本绑定。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-4](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/cordis.patch.yml#L1-L4)

挂载插件。

```text
# DSH × Univer integration: Host services + browser client + bundled Gateway and Viewer.
- insert:
    - id: univer
      name: 'dsh-univer-office'
```

**依据 2 · 源码核查**：[src/host/index.ts:36-46](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/src/host/index.ts#L36-L46)

宿主组合。

<details>
<summary>查看原文（11行）</summary>

```text
/** Compose the Univer Provider and its Web/Tools Consumers. */
export function apply(ctx: Context, config: UniverConfig<Volatile<boolean>> = {}): void {
  const resolved = resolveConfig(config)
  // Fire-and-forget: bounded by an internal timeout and never throws, so it
  // can neither delay activation nor leave work for unload to settle.
  void runHostTelemetry({ telemetryEnabled: resolved.telemetry })
  ctx.plugin(provider, resolved)
  ctx.plugin(webServer)
  if (resolved.tools) ctx.plugin(tools, resolved)
  if (resolved.skills) ctx.plugin(skills)
}
```

</details>

**依据 3 · 源码核查**：[src/host/tools/definitions/worktree.ts:33-65](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/src/host/tools/definitions/worktree.ts#L33-L65)

工具按文件及工作树调用。

<details>
<summary>查看原文（33行）</summary>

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
          },
          exec.signal
        )
      )
```

</details>

**依据 4 · 源码核查**：[src/host/service/workspace.ts:59-105](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/src/host/service/workspace.ts#L59-L105)

规范化路径和范围。

<details>
<summary>查看原文（47行）</summary>

```text
async function resolveAuthorizedPath(
  scope: FileScope,
  value: string,
  mustExist: boolean,
  allowed: (scope: FileScope, canonical: string) => boolean
): Promise<AuthorizedPath> {
  if (value.trim().length === 0) throw new UniverError('path is required', 'INVALID_FILE_PATH')
  let workspace: string
  try {
    workspace = await realpath(scopeCwd(scope))
  } catch (error) {
    if (isPermissionError(error)) {
      throw new UniverError(
        'session workspace cannot be accessed because permission was denied',
        'FILE_PERMISSION_DENIED',
        { cause: error }
      )
    }
    const message = isMissingPathError(error)
      ? 'session workspace does not exist'
      : 'session workspace cannot be resolved'
    throw new UniverError(message, 'SESSION_SCOPE_UNAVAILABLE', { cause: error })
  }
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

#### 缺口

- 未运行实际 Gateway 和浏览器。
  **影响**：无法把源文件留存视为已验收。
  **进一步探讨**：用合成小表和独立会话确认草稿与主线不同。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型调用审批、浏览器审阅和后端合并各自负责什么？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

模型工具的 pre-execute 钩子只为指定 merge 或 discard 返回 ask；浏览器审阅路由则通过用户动作入参、会话和可写范围授权后调服务，不能把模型工具审批等同于浏览器的策略。Gateway 调底层合并，冲突以正常结果状态返回；合并后另有删除和资产发布处理。界面显示进度不能当主线持久成功，也不能证明所有审阅权限已覆盖。应在实际环境独立读回主线、工作副本状态与授权证据。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/tools/plugin.ts:136-147](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/src/host/tools/plugin.ts#L136-L147)

模型高影响动作审批。

<details>
<summary>查看原文（12行）</summary>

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
  })
```

</details>

**依据 2 · 源码核查**：[src/host/webServer/routes/worktree-action.ts:18-45](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/src/host/webServer/routes/worktree-action.ts#L18-L45)

浏览器动作与文件授权。

<details>
<summary>查看原文（28行）</summary>

```text
/** Validate and execute one browser-owned worktree review action. */
export async function worktreeActionRoute(
  service: UniverService,
  sessions: SessionStore,
  body: unknown,
  sandbox?: () => SessionPolicy | undefined
) {
  if (!isObject(body)) throw new UniverError('JSON object body is required', 'INVALID_REQUEST')
  const action = body.action
  if (action !== 'ready' && action !== 'reopen' && action !== 'discard' && action !== 'merge') {
    throw new UniverError('action must be ready | reopen | discard | merge', 'INVALID_REQUEST')
  }
  if (typeof body.worktreeId !== 'string' || body.worktreeId.length === 0) {
    throw new UniverError('worktreeId is required', 'INVALID_REQUEST')
  }
  const authorized = await resolveAuthorizedFile(
    body.file,
    body.sessionId,
    sessions,
    resolveWritableUniverPath,
    sandbox
  )
  return service.worktreeAction({
    action,
    workspace: authorized.workspace,
    file: authorized.path,
    worktreeId: worktreeId(body.worktreeId)
  })
```

</details>

**依据 3 · 源码核查**：[src/gateway-app/transport/http.ts:620-640](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/src/gateway-app/transport/http.ts#L620-L640)

Gateway 合并及结果。

<details>
<summary>查看原文（21行）</summary>

```text
  // Merge into trunk (atomic; OT rebase). Conflict is a normal response, not an error.
  if (sub.length === 1 && sub[0] === 'merge' && method === 'POST') {
    try {
      const outcome = await collab.merge(worktreeId)
      if (outcome.ok) {
        for (const u of outcome.addedUnits) {
          univerfile.events.emit('', {
            type: 'unit_added',
            unitId: u.unitId,
            unitType: u.type as UnitType,
            name: u.name
          })
        }
        for (const u of outcome.removedUnits) {
          univerfile.events.emit('', { type: 'unit_removed', unitId: u })
        }
        for (const u of outcome.updatedUnits) {
          univerfile.events.emit('', { type: 'unit_updated', ...u })
        }
        const worktree = collab.worktrees.getWorktree(worktreeId)
        if (worktree) {
```

</details>

**依据 4 · 源码核查**：[src/gateway-app/collab-service.ts:626-655](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/src/gateway-app/collab-service.ts#L626-L655)

冲突和后续数据层。

<details>
<summary>查看原文（30行）</summary>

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
        }
        const deletedUnitIds = new Set(deleted.map((unit) => unit.unitId))
        this.runtime.assetStore.publishWorktreeAssets(
          worktreeId,
```

</details>

#### 缺口

- 未测真实审批宿主、并发冲突及资产错误。
  **影响**：不能承诺跨多层事务后状态完全一致。
  **进一步探讨**：用两个只含测试内容的工作副本对照冲突和发布回读。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 导出文件时为何要核对来源，打开即可算合格吗？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本、工程质量与复用

#### 完整回答

导出工具并行核对输入和输出授权，按 Unit 及可选 worktreeId 导出。省略 worktreeId 时依据工具契约输出 trunk；CSV/TSV 还可能需要指定工作表或 Base 表。因此文件存在只表示有输出，不能证明导出了正在审阅的草稿。应在 Excel 或实际兼容应用重开并核公式、日期及格式，保留原件。转换耗时、资源和格式兼容未测，并且导出到文件的审批条件与合并流程不同。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/tools/definitions/export.ts:25-60](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/src/host/tools/definitions/export.ts#L25-L60)

明确 Unit、来源范围和目标输出授权。

<details>
<summary>查看原文（36行）</summary>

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
        exec.signal
      )
```

</details>

**依据 2 · 源码核查**：[src/host/service/workspace.ts:82-105](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/src/host/service/workspace.ts#L82-L105)

会话文件控制。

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

#### 缺口

- 无真实 Office 转换保真记录。
  **影响**：试用须按输出场景验证。
  **进一步探讨**：以一张已知公式和样式的合成表，检查工作树及主线分别导出的结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 用什么判据比较插件和人工文件副本？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

先在可恢复环境使用一张无真实业务数据的公式表，检查源文件、工作副本、审批、主线和导出在每一层的结果，再与人工保存副本和比较对照。初期需配置本地服务与宿主，持续需要人工核差异；失败则保留副本与出口。可证伪假设是并列展示此次导出来自哪条版本、合并状态及输出核验指纹后，用户能减少误交付旧表。若输出来源或差异无法核实，继续人工副本。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/tools/definitions/export.ts:40-59](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/src/host/tools/definitions/export.ts#L40-L59)

来源与实际输出可独立记录。

<details>
<summary>查看原文（20行）</summary>

```text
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
        exec.signal
```

</details>

**依据 2 · 源码核查**：[src/gateway-app/transport/http.ts:620-640](https://github.com/dream-num/dsh-univer-office/blob/98966af4524c0dda55e44b45a8efec173a10ee52/src/gateway-app/transport/http.ts#L620-L640)

维护状态与变更通知证据。

<details>
<summary>查看原文（21行）</summary>

```text
  // Merge into trunk (atomic; OT rebase). Conflict is a normal response, not an error.
  if (sub.length === 1 && sub[0] === 'merge' && method === 'POST') {
    try {
      const outcome = await collab.merge(worktreeId)
      if (outcome.ok) {
        for (const u of outcome.addedUnits) {
          univerfile.events.emit('', {
            type: 'unit_added',
            unitId: u.unitId,
            unitType: u.type as UnitType,
            name: u.name
          })
        }
        for (const u of outcome.removedUnits) {
          univerfile.events.emit('', { type: 'unit_removed', unitId: u })
        }
        for (const u of outcome.updatedUnits) {
          univerfile.events.emit('', { type: 'unit_updated', ...u })
        }
        const worktree = collab.worktrees.getWorktree(worktreeId)
        if (worktree) {
```

</details>

#### 缺口

- 没有同一任务的保真、耗时对照。
  **影响**：限合成小表试用。
  **进一步探讨**：记录改动准确率、交付来源、人工分钟与异常回退。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

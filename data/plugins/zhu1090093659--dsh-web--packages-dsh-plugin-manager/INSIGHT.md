# DSH Plugin Manager

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[3b482bb](https://github.com/zhu1090093659/dsh-web/tree/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager)

<!-- BEGIN META -->
[![GitHub ★ 10,748](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C748&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 56,738](https://img.shields.io/static/v1?label=npm+30d&message=56%2C738&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-plugin-manager) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-plugin-manager)
<!-- END META -->

> **功能**：增强 DSH Web 插件管理页，集中检查版本、提交更新并查看批次状态和重启计划。

> **亮点**：[Q01](#research-q01) 保留原生入口并补充选项。[Q02](#research-q02) 提供统一的更新计划与逐条状态。

> **主要限制**：[Q02](#research-q02) 的批次完成可能包含失败，[Q03](#research-q03) 的已写入版本也不能当作已加载。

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
  - [Q01 · 用户怎样从原生管理页核对更新，宿主入口有何条件？](#detail-section-11)
  - [Q02 · 为何批量更新显示完成，仍要逐行核对结果？](#detail-section-12)
  - [Q03 · 写入版本、预检和重启后生效分别如何判断？](#detail-section-13)
  - [Q04 · 怎样比较集中更新和原生逐项处理，减少未知状态重试？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合维护多个本地 DSH 插件、需要核对目标和更新结果的开发者。

原生逐项处理更适合少量插件，集中更新可减少选择入口但仍要逐个核对结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 版本查询 | 查看当前和目标版本 | 看见版本不代表写入可用 |
| 批次状态 | 核对逐项结果 | 父批次完成可能有失败 |
| 重启计划 | 判断何时重新启动 | 执行及加载需独立回读 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH alpha.4 基线、原生插件页 | 必需 | 挂载入口和网关 | 可能只保留原生界面 |
| 有效 profile 与写入服务 | 更新需要 | 确认目标版本与写入 | 停在状态检查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 确认 | 用户检查 profile 与目标 | 无不明确目标 |
| 核对 | 读取每一条回执 | 区分拒绝或需要重启 |
| 复核 | 检查活动宿主版本 | 不明时暂停重试 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 测试 profile | 核对入口和写权限 | 时间未知 |
| 持续与恢复 | 下载、预检、重启 | 回读状态与版本 | 停机时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 批次管理 | 目标去重、逐项状态 | 实际节时 |
| 生效回查 | 预检与重启动作独立 | 各平台运行结果 |

> **思考**：[Q02](#research-q02) 的批次完成可能包含失败，[Q03](#research-q03) 的已写入版本也不能当作已加载。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 保留原生入口并补充选项。[Q02](#research-q02) 提供统一的更新计划与逐条状态。

[Q02](#research-q02) 保留子项错误，[Q03](#research-q03) 的计划读取与重启写操作不同。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的批次完成可能包含失败，[Q03](#research-q03) 的已写入版本也不能当作已加载。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 只在测试 profile 用少量易回退插件核对各阶段结果。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定源码，实际更新、重启及失败恢复未执行。

- 已检查：作者 README、包清单、源码路径 packages/dsh-plugin-manager/README.md、packages/dsh-plugin-manager/cordis.patch.yml、packages/dsh-plugin-manager/package.json、packages/dsh-plugin-manager/src/client/PluginUpdatePatch.tsx、packages/dsh-plugin-manager/src/client/index.ts、packages/dsh-plugin-manager/src/host/gateway.ts、packages/dsh-plugin-manager/src/host/routes.ts、packages/dsh-plugin-manager/src/index.ts、packages/dsh-plugin-manager/tsdown.config.ts 及固定范围 inventory；组件：packages/dsh-plugin-manager。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定子包及管理链路。未实际访问注册表、安装插件或重启。
- 下一步：在隔离 profile 对比逐项与集中更新，独立核对实际加载。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.23（[固定提交 3b482bb](https://github.com/zhu1090093659/dsh-web/tree/3b482bb4e36eb031fe10c9eb42c538298ee6cb18)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出把目标、落盘及重启后加载分开显示，比较是否能够减少误重试。

在隔离 profile 对比逐项与集中更新，独立核对实际加载。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 349 | — | — | 12323 |
| .ts | source | 31 | 5413 | 4654 | 327 | — |
| .tsx | source | 5 | 1276 | 1131 | 35 | — |
| .ts | test | 30 | 8092 | 6239 | 825 | — |
| .tsx | test | 5 | 1951 | 1392 | 242 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 85](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=85&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 86](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=86&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样查看目标插件版本、解释批量更新结果并判断是否已在活动宿主生效？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 用户怎样从原生管理页核对更新，宿主入口有何条件？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

需要维护多个本地插件的 DSH 用户可在原生插件页查看额外状态和更新选择，集中管理比逐项访问来源更省切换。独立组合行避开原生插件页身份，浏览器挂载工具栏与分组，Host 仅在识别到存在的启动 profile 后注册自己的管理网关。浏览器显示并不保证写入者可用。0.4.23 将 DSH 声明与 peer 更新至 alpha.4，Cordis 开发依赖为 alpha.3；稳定版或较早候选版需要独立核实。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/cordis.patch.yml:1-5](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/cordis.patch.yml#L1-L5)

profile 行使用独立 ID 和包名。

```text
# Loader ids are global and later-wins, so this package must not reuse the official ui-plugin-manager id.
# The row name must equal the package name so the official client module host mounts its browser half.
- insert:
    - id: ui-plugin-manager-update-check
      name: '@linxin666/dsh-client-ui-plugin-manager'
```

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/index.ts:30-53](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/src/index.ts#L30-L53)

解析绑定启动 profile 后才注册宿主管理路径。

<details>
<summary>查看原文（24行）</summary>

```text
function applyImpl(ctx: Context): void {
  // Gateway mode needs a resolved boot profile; otherwise the browser uses official channels.
  let facts
  const launched = launchedProfile(ctx)
  try {
    facts = resolveProfile(process.argv, process.env, launched)
  } catch (error) {
    console.error('[plugin-manager]', error instanceof Error ? error.message : String(error))
    return
  }
  if (!profileExists(facts.profileDir)) return

  const gateway = new CliGateway(facts, process.env, { nativeManager: () => officialManager(ctx) })
  const cliAvailable = (): boolean => findDshBinary() !== null
  // The installation manifest is the preferred version source because packaged Desktop may expose no CLI.
  const installAnchor = launchedInstallAnchor(launched)

  ctx.effect(() => {
    const disposers = makeGatewayRoutes({ facts, gateway, cliAvailable, installAnchor })
      .map(route => ctx.webServer.register(route))
    return () => {
      for (const dispose of disposers) dispose()
    }
  }, 'plugin-manager: gateway routes')
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin-manager/src/client/index.ts:339-365](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/src/client/index.ts#L339-L365)

挂载原生页工具栏及分组。

<details>
<summary>查看原文（27行）</summary>

```text
  // The page has no heading-adjacent slot, so mount into its heading and rebuild translate on locale changes.
  ctx.effect(() => {
    try {
      return mountPluginListToolbar({
        props: () => ({
          isLoopback: face.isLoopback,
          checkUpdates: face.checkUpdates,
          update: face.update,
          updateAll: face.updateAll,
          restartPlan: face.restartPlan,
          restart: face.restart,
          t: ctx.locale.bind(NS),
        }),
        subscribe: listener => ctx.locale.subscribe(listener),
      })
    } catch {
      return () => {}
    }
  }, 'plugin-manager: update toolbar')

  // The page has no list-end slot; keep the mounted copy fresh across locale and host changes.
  ctx.effect(() => {
    try {
      return mountBuiltinPluginGroup({
        props: () => ({
          remote: getRemoteSnapshot(),
          resolveText: text => ctx.locale.resolveText(text),
```

</details>

**依据 4 · 源码核查**：[packages/dsh-plugin-manager/package.json:45-60](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/package.json#L45-L60)

更新后的运行和开发依赖基线。

<details>
<summary>查看原文（16行）</summary>

```text
  "peerDependencies": {
    "@deepseek-ai/dsh": ">=0.2.3-alpha.4",
    "react": "^19.3.1"
  },
  "devDependencies": {
    "@deepseek-ai/cordis": "~4.2.0-alpha.3",
    "@deepseek-ai/dsh-api-session-controller": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-api-workspace-controller": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-connection": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-locale": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-ui-primitives": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-ui-renderer": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-ui-settings": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-ui-slots": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-client-ui-workspace": "^0.2.3-alpha.4",
    "@deepseek-ai/dsh-host-webserver": "^0.2.3-alpha.4",
```

</details>

#### 缺口

- 没有同版本真实 Web/桌面 profile 及原生页面接入实测。
  **影响**：不能据源码判断某部署的实际写入者。
  **进一步探讨**：在隔离 profile 查页面目标和实际启动环境。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为何批量更新显示完成，仍要逐行核对结果？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主先核实请求目标、去重、确定每条能否更新或迁移，再交给串行批次。被拒的行保留错误并跳过，其他逐项执行，父批次的完成仅表示循环结束。子项还分别保留目标、结果和重启需求。进度视图的轮询拒绝在当前版本被捕获，失败由独立更新请求承担；轮询停止或没读到结果不代表没有写入。应先回读对应 profile、版本和活动任务，再决定是否重试。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:311-357](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/src/host/routes.ts#L311-L357)

去重、前置拒绝和逐条计划。

<details>
<summary>查看原文（47行）</summary>

```text
  const updatesHandler = async (req: IncomingMessage, res: ServerResponse): Promise<void> => {
    const body = (await readJsonBody(req, { maxBytes: 64 * 1024, objectOnly: true }) ?? {}) as Record<string, unknown>
    const listed = body['ids']
    if (!Array.isArray(listed) || listed.length === 0) {
      writeJson(res, 400, { error: 'plugin-manager: updates needs a non-empty ids array' })
      return
    }
    if (listed.length > MAX_BATCH_UPDATES) {
      writeJson(res, 400, { error: `plugin-manager: updates accepts at most ${String(MAX_BATCH_UPDATES)} ids` })
      return
    }
    const targets: string[] = []
    for (const value of listed) {
      if (typeof value !== 'string' || value.trim() === '') {
        writeJson(res, 400, { error: 'plugin-manager: updates needs string ids' })
        return
      }
      const target = value.trim()
      const unsafe = unsafeSpecReason(target)
      if (unsafe !== undefined) {
        writeJson(res, 400, { error: unsafe })
        return
      }
      if (!targets.includes(target)) targets.push(target)
    }
    if (!deps.cliAvailable() && !gateway.usesNativeWriter()) {
      writeJson(res, 500, { error: 'plugin-manager: dsh CLI not found on PATH' })
      return
    }
    const entries = await gateway.withMutationLock(async () => {
      const plan: GatewayUpdateEntry[] = []
      for (const target of targets) {
        const row = await planUpdate(target)
        if ('error' in row) plan.push({ kind: 'refused', id: target, error: row.error })
        else if (row.kind === 'migrate') {
          plan.push({
            kind: 'migrate',
            id: target,
            targetId: row.targetId,
            targetVersion: row.targetVersion,
            targetSpec: row.targetSpec,
          })
        } else plan.push({ kind: 'apply', id: target, version: row.version })
      }
      return plan
    })
    writeJson(res, 200, gateway.updateAll(entries))
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/host/gateway.ts:857-901](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/src/host/gateway.ts#L857-L901)

子项可被拒绝或执行失败，父任务仍可结束。

<details>
<summary>查看原文（45行）</summary>

```text
  updateAll(entries: readonly GatewayUpdateEntry[]): { jobId: string } {
    const job: GatewayJob = {
      id: `job-${++this.counter}`,
      action: 'update-all',
      spec: '',
      phase: 'running',
      results: entries.map(entry => {
        if (entry.kind === 'refused') return { id: entry.id, phase: 'error', error: entry.error }
        const unsafe = entry.kind === 'migrate'
          ? unsafeSpecReason(entry.id) ?? unsafeSpecReason(entry.targetId) ?? unsafeSpecReason(entry.targetSpec)
          : unsafeSpecReason(`${entry.id}@${entry.version}`)
        if (unsafe !== undefined) return { id: entry.id, phase: 'error', error: unsafe }
        const targetVersion = entry.kind === 'migrate' ? entry.targetVersion : entry.version
        return { id: entry.id, targetVersion, phase: 'pending' }
      }),
    }
    this.jobs.set(job.id, job)
    this.enqueue(async () => {
      const native = this.nativeManager()
      const results = job.results ?? []
      for (const [index, entry] of entries.entries()) {
        const row = results[index]
        if (row === undefined || row.phase === 'error' || entry.kind === 'refused') continue
        job.current = entry.id
        row.phase = 'running'
        const child = entry.kind === 'migrate'
          ? this.newMigrationJob(entry.id, entry.targetId, entry.targetVersion, entry.targetSpec)
          : this.newUpdateJob(entry.id, entry.version)
        this.jobs.set(child.id, child)
        if (entry.kind === 'migrate') await this.settleMigrationJob(child)
        else await this.settleUpdateJob(child, native)
        if (child.phase === 'done') {
          row.phase = 'done'
          row.landed = child.plugin?.version ?? (entry.kind === 'migrate' ? entry.targetVersion : entry.version)
          if (child.restartRequired !== undefined && child.restartRequired.length > 0) row.restartRequired = true
        } else {
          row.phase = 'error'
          row.error = child.error ?? 'plugin-manager: 更新失败'
        }
      }
      job.current = undefined
      job.phase = 'done'
      this.retainFinished(job.id)
    })
    return { jobId: job.id }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin-manager/src/client/PluginUpdatePatch.tsx:122-143](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/src/client/PluginUpdatePatch.tsx#L122-L143)

轮询捕获失败并在离开阶段清理定时器。

<details>
<summary>查看原文（22行）</summary>

```text
  useEffect(() => {
    if (busy !== 'update') {
      setProgress({ kind: 'idle', stage: 'fetch' })
      return
    }
    let stopped = false
    let timer: ReturnType<typeof setTimeout> | undefined
    const tick = (delay: number): void => {
      timer = setTimeout(() => {
        void status().then(snapshot => {
          if (!stopped && snapshot !== undefined) {
            setProgress(snapshot)
            tick(400)
          }
        }).catch(() => { /* Polling owns no error row; the update request reports the failure. */ })
      }, delay)
    }
    tick(100)
    return () => {
      stopped = true
      if (timer !== undefined) clearTimeout(timer)
    }
```

</details>

#### 缺口

- 没有进度请求异常与实际更新竞态的实测。
  **影响**：面板没有完整回执时不能断言无副作用。
  **进一步探讨**：在离线样例分别核对成功、拒绝和轮询失败后版本。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 写入版本、预检和重启后生效分别如何判断？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

写入 profile 包和配置以后，CLI 路径会验证能否组合启动配置。预检不启动有效宿主，单项返回目标版本或已落地并不能代表活动进程已经加载。预检失败可能记录错误并据原因处置该项，应核对写入和预检的各自结果。本机管理范围和版本检查不能代替具体操作的用户授权。重启计划查询是只读，实际执行是单独提交，返回接受也不同于新进程回读。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/src/host/gateway.ts:1619-1639](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/src/host/gateway.ts#L1619-L1639)

CLI 启动预检和写入结果分开。

<details>
<summary>查看原文（21行）</summary>

```text
  // Boot preflight composes without binding a port; implicate the new plugin before rolling it back.
  private async verifyBoot(job: GatewayJob, before: CapturedState, after: CapturedState, conflicts: LayerChange[]): Promise<string | undefined> {
    const binary = this.binary()
    if (binary === null) return undefined
    const name = this.newDependency(before, after)
    const verifyOutput = createOutputCapture(MAX_OUTPUT_BYTES)
    const child = this.spawnCli(binary, ['--profile', this.facts.profileName, '--dump-config'])
    child.stdout?.on('data', (chunk: Buffer) => { capture(chunk, verifyOutput) })
    child.stderr?.on('data', (chunk: Buffer) => { capture(chunk, verifyOutput) })
    const code = await awaitCliExit(child, verifyOutput, 90_000)
    const dump = verifyOutput.read()
    if (code === 0) return dump
    const tail = dump.trim()
    if (name === undefined) {
      job.phase = 'error'
      job.error = tail === '' ? 'plugin-manager: boot preflight failed' : tail
      return undefined
    }
    const claimed = await this.claimedEntriesOf(name)
    const implicated = tail.includes(name) || claimed.some(id => tail.includes(id))
    if (implicated) {
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/host/gateway.ts:888-899](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/src/host/gateway.ts#L888-L899)

逐行记已落地版本与是否建议重启。

<details>
<summary>查看原文（12行）</summary>

```text
        if (child.phase === 'done') {
          row.phase = 'done'
          row.landed = child.plugin?.version ?? (entry.kind === 'migrate' ? entry.targetVersion : entry.version)
          if (child.restartRequired !== undefined && child.restartRequired.length > 0) row.restartRequired = true
        } else {
          row.phase = 'error'
          row.error = child.error ?? 'plugin-manager: 更新失败'
        }
      }
      job.current = undefined
      job.phase = 'done'
      this.retainFinished(job.id)
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:548-561](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/src/host/routes.ts#L548-L561)

查询重启计划与执行使用不同动作。

<details>
<summary>查看原文（14行）</summary>

```text
  // POST performs the planned restart; GET only reads the plan.
  const restartHandler = async (req: IncomingMessage, res: ServerResponse): Promise<void> => {
    const plan = planRestart((deps.restartFacts ?? liveRestartFacts)())
    // GET must stay side-effect free so prefetch or probing can never stop the host.
    if (req.method === 'GET' || req.method === 'HEAD') {
      writeJson(res, 200, { restart: { mode: plan.mode, ...plan.unit === undefined ? {} : { unit: plan.unit } } })
      return
    }
    if (req.method !== 'POST') {
      writeJson(res, 405, { error: 'plugin-manager: restart needs GET (plan) or POST (execute)' })
      return
    }
    const mode = performRestart(plan, deps.restartRuntime ?? {})
    writeJson(res, 202, { restart: { mode } })
```

</details>

#### 缺口

- 不同平台重启后活动加载路径没有独立证据。
  **影响**：不能把重启请求当作更新验收。
  **进一步探讨**：用隔离副本分别记录写入目录与新运行时报告。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样比较集中更新和原生逐项处理，减少未知状态重试？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

有一组相同且可回退的本地测试包时，用原生逐项更新与增强批次分别记录选择、被拒解释、实际目标版本、预检和重启后回读。依赖、预检和重启资源都要计入，失败后的回查和恢复人工未知。遇到实际目标或状态不明应暂停新批次并回读 profile。待验证设计是将持久逐行回执和目标集合关联，分开标出已写、预检和运行证据。若不能减少重跑或核查时间增加，则保留原生方式。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/src/host/gateway.ts:857-899](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/src/host/gateway.ts#L857-L899)

现有父与子项可以作为对照基本状态。

<details>
<summary>查看原文（43行）</summary>

```text
  updateAll(entries: readonly GatewayUpdateEntry[]): { jobId: string } {
    const job: GatewayJob = {
      id: `job-${++this.counter}`,
      action: 'update-all',
      spec: '',
      phase: 'running',
      results: entries.map(entry => {
        if (entry.kind === 'refused') return { id: entry.id, phase: 'error', error: entry.error }
        const unsafe = entry.kind === 'migrate'
          ? unsafeSpecReason(entry.id) ?? unsafeSpecReason(entry.targetId) ?? unsafeSpecReason(entry.targetSpec)
          : unsafeSpecReason(`${entry.id}@${entry.version}`)
        if (unsafe !== undefined) return { id: entry.id, phase: 'error', error: unsafe }
        const targetVersion = entry.kind === 'migrate' ? entry.targetVersion : entry.version
        return { id: entry.id, targetVersion, phase: 'pending' }
      }),
    }
    this.jobs.set(job.id, job)
    this.enqueue(async () => {
      const native = this.nativeManager()
      const results = job.results ?? []
      for (const [index, entry] of entries.entries()) {
        const row = results[index]
        if (row === undefined || row.phase === 'error' || entry.kind === 'refused') continue
        job.current = entry.id
        row.phase = 'running'
        const child = entry.kind === 'migrate'
          ? this.newMigrationJob(entry.id, entry.targetId, entry.targetVersion, entry.targetSpec)
          : this.newUpdateJob(entry.id, entry.version)
        this.jobs.set(child.id, child)
        if (entry.kind === 'migrate') await this.settleMigrationJob(child)
        else await this.settleUpdateJob(child, native)
        if (child.phase === 'done') {
          row.phase = 'done'
          row.landed = child.plugin?.version ?? (entry.kind === 'migrate' ? entry.targetVersion : entry.version)
          if (child.restartRequired !== undefined && child.restartRequired.length > 0) row.restartRequired = true
        } else {
          row.phase = 'error'
          row.error = child.error ?? 'plugin-manager: 更新失败'
        }
      }
      job.current = undefined
      job.phase = 'done'
      this.retainFinished(job.id)
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:548-561](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-plugin-manager/src/host/routes.ts#L548-L561)

启动计划反馈可独立采集。

<details>
<summary>查看原文（14行）</summary>

```text
  // POST performs the planned restart; GET only reads the plan.
  const restartHandler = async (req: IncomingMessage, res: ServerResponse): Promise<void> => {
    const plan = planRestart((deps.restartFacts ?? liveRestartFacts)())
    // GET must stay side-effect free so prefetch or probing can never stop the host.
    if (req.method === 'GET' || req.method === 'HEAD') {
      writeJson(res, 200, { restart: { mode: plan.mode, ...plan.unit === undefined ? {} : { unit: plan.unit } } })
      return
    }
    if (req.method !== 'POST') {
      writeJson(res, 405, { error: 'plugin-manager: restart needs GET (plan) or POST (execute)' })
      return
    }
    const mode = performRestart(plan, deps.restartRuntime ?? {})
    writeJson(res, 202, { restart: { mode } })
```

</details>

#### 缺口

- 无同工作量的实际延迟或误重试率。
  **影响**：只支持隔离环境试用。
  **进一步探讨**：用两个独立且等价的 profile 对照撤回及回查。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

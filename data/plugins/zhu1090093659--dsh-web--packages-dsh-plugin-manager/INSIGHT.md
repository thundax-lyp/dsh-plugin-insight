# DSH Plugin Manager

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5d92795](https://github.com/zhu1090093659/dsh-web/tree/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager)

<!-- BEGIN META -->
[![GitHub ★ 10,695](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C695&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 68,641](https://img.shields.io/static/v1?label=npm+30d&message=68%2C641&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-plugin-manager) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-client-ui-plugin-manager)
<!-- END META -->

> **功能**：在 DSH 的官方插件页集中检查插件版本及兼容范围，提供更新、状态回读和重启入口。

> **亮点**：[Q01](#research-q01) 统一入口。[Q02](#research-q02) 父任务和逐行状态分开可回读。

> **主要限制**：[Q02](#research-q02) 父 done 可包含失败。[Q03](#research-q03) 预检、落盘与实际加载须分别判断。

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
  - [Q01 · 维护多个 DSH 插件时，这个包如何接入原生管理页？](#detail-section-11)
  - [Q02 · 批量更新显示完成时，整个批次是不是都成功？](#detail-section-12)
  - [Q03 · 如何判断写入发生及更新真的已生效？](#detail-section-13)
  - [Q04 · 如何比较逐项更新与集中批次，并减少未知状态下的重跑？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有一组本机 DSH 插件需要更新的维护者想集中比较而保留逐行结果。

宿主原生点开每个插件逐项检查和升级。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 集中检查 | 定位候选更新 | 需要可用 profile |
| 状态 | 查逐行结果 | 父 done 不表示全通过 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 profile | 必要 | 加载管理界面 | 原生接管 |
| 对应 Host 写入者 | 更新所需 | 实际落盘 | 停止更新 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核对 | 列出目标及原版本 | 范围明确 |
| 回查 | 逐行确认重启前后 | 未知停止新批次 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 配置及包缓存 | 核对状态 | 未知 |
| 持续 | 注册表与安装资源 | 查逐行回执 | 费用未知 |
| 恢复 | 原环境 | 回查真实版本 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 集中管理 | 有明确逐行逻辑 | 节时和失败率 |
| 状态 | 有落地和重启信息 | 跨重启保持 |

> **思考**：[Q02](#research-q02) 父 done 可包含失败。[Q03](#research-q03) 预检、落盘与实际加载须分别判断。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 统一入口。[Q02](#research-q02) 父任务和逐行状态分开可回读。

按 profile 选择唯一写入者，批量重复利用单项作业。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 父 done 可包含失败。[Q03](#research-q03) 预检、落盘与实际加载须分别判断。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在可恢复本机 profile 先确认非关键包的逐行读回，失联先对账。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持接口、批次与写入者。真实宿主及升级未验证。

- 已检查：作者 README、包清单、源码路径 packages/dsh-plugin-manager/cordis.patch.yml、packages/dsh-plugin-manager/src/index.ts、packages/dsh-plugin-manager/src/client/index.ts、packages/dsh-plugin-manager/src/host/routes.ts、packages/dsh-plugin-manager/src/host/gateway.ts 及固定范围 inventory；组件：packages/dsh-plugin-manager。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只核查固定子包的正常安装维护和防护边界。
- 下一步：未运行目标安装、重启或发起访问。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.22（[固定提交 5d92795](https://github.com/zhu1090093659/dsh-web/tree/5d92795af3ffef7714680bd880df7459112c671b)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 将当前目标、逐行回执和最终加载状态持久绑定，可能降低失联后盲目重跑。

未运行目标安装、重启或发起访问。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 349 | — | — | 12323 |
| .ts | source | 31 | 8379 | 4655 | 3282 | — |
| .tsx | source | 5 | 1627 | 1131 | 386 | — |
| .ts | test | 30 | 8817 | 6238 | 1549 | — |
| .tsx | test | 5 | 2079 | 1392 | 370 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 105](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=105&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 107](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=107&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查插件版本查看、批量写入路径、逐行回执和失联条件。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 维护多个 DSH 插件时，这个包如何接入原生管理页？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

开发者可在官方插件页面查看额外的版本与当前运行环境，Host 有有效 profile 才安装 gateway。桌面 profile 和 CLI 仍由相应宿主写入者负责。相较逐项对照注册表的原生工作流，增量是统一显示版本和启动写入入口。合格结果需记录原 profile、目标版本及重新加载后的实际状态。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/cordis.patch.yml:18-20](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager/cordis.patch.yml#L18-L20)

挂载插件。

```text
- insert:
    - id: ui-plugin-manager-update-check
      name: '@linxin666/dsh-client-ui-plugin-manager'
```

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/index.ts:71-100](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager/src/index.ts#L71-L100)

解析有效 profile 并绑定对应 gateway。

<details>
<summary>查看原文（30行）</summary>

```text
function applyImpl(ctx: Context): void {
  // Gateway mode needs the boot profile; the launched profile the Host
  // publishes is authoritative when the launcher passed no flag and no
  // environment override (the packaged Desktop client). Without either fact
  // the official installer channels serve the browser half instead.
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
  // The running installation's own manifest is the version source the
  // compatibility gate prefers: it needs no CLI, which is the only way a
  // packaged Desktop host can answer at all (issue #1819). The anchor is read
  // from the same published profile facts the profile resolution already used.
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

**依据 3 · 源码核查**：[packages/dsh-plugin-manager/src/client/index.ts:514-529](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager/src/client/index.ts#L514-L529)

实际官方插件页插槽。

<details>
<summary>查看原文（16行）</summary>

```text
  // The official Plugins page declares this seat on its main-panel entry and
  // renders one section per contribution on each bundle / row / plugin page;
  // `inject` waits for that declaration, exactly like the family plugin cards
  // that register into `plugins.bundle.config`.
  ctx.slots.inject('plugins.detail.section', () => {
    try {
      return ctx.slots.register({
        name: 'plugins.detail.section',
        id: 'family-update-check',
        order: 30,
        locale: NS,
        inject: () => face,
      }, PluginUpdatePatch)
    } catch {
      return () => {}
    }
```

</details>

#### 缺口

- 不同渠道真实宿主可用性未测
  **影响**：不能确保每种桌面和 Web 启动参数都适配
  **进一步探讨**：用无真实写入的 profile 读版本与能力

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 批量更新显示完成时，整个批次是不是都成功？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

批量路径去重目标并逐条计划。被拒行记录自身原因，队列继续按单项写入。父任务循环结束后标 done，结果中仍可存在 error；需要重新启动时行级结果另有标记。状态按任务标识查询，未知任务不说明完全没有写入。界面应回读具体行、目标和实际加载。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:456-489](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager/src/host/routes.ts#L456-L489)

解析和计划逐行。

<details>
<summary>查看原文（34行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/host/gateway.ts:1490-1534](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager/src/host/gateway.ts#L1490-L1534)

逐行成功或失败及父任务结束。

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

**依据 3 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:524-536](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager/src/host/routes.ts#L524-L536)

状态查询与未知返回。

<details>
<summary>查看原文（13行）</summary>

```text
  const statusHandler = async (req: IncomingMessage, res: ServerResponse): Promise<void> => {
    const url = new URL(req.url ?? '/', 'http://localhost')
    const jobId = url.searchParams.get('job')
    if (jobId === null) {
      writeJson(res, 400, { error: 'plugin-manager: status needs a job id' })
      return
    }
    const job = gateway.status(jobId)
    if (job === undefined) {
      writeJson(res, 404, { error: 'plugin-manager: unknown job' })
      return
    }
    writeJson(res, 200, { job })
```

</details>

#### 缺口

- 未测断线或进程重启后的回执可见性
  **影响**：不能判断是否安全重试
  **进一步探讨**：以混合只读模拟对象验证拒绝与任务状态差别

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何判断写入发生及更新真的已生效？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

对应 profile 的写入者经过 Host 分支选择。CLI 路径还有启动预检，所以包落地与预检成功是不同步骤；必须查真实版本和重启结果。管理路由使用本地信任边界，授权仍由用户和宿主限定；不能将版本比较当作自动授权，也不要在远程开放。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/src/host/gateway.ts:1537-1553](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager/src/host/gateway.ts#L1537-L1553)

区分原生 manager 与 CLI。

<details>
<summary>查看原文（17行）</summary>

```text
  /**
   * Run one update job to settlement through whichever writer owns this profile.
   *
   * An application-owned profile takes the official in-process manager, which is
   * the only writer the CLI accepts there; every other runtime keeps the CLI,
   * whose reconciliation guards this gateway compensates for (see {@link runInner}).
   * @param job - the update job being settled.
   * @param native - the official manager, or undefined when the CLI is the writer.
   */
  private async settleUpdateJob(job: GatewayJob, native: NativePluginManager | undefined = this.nativeManager()): Promise<void> {
    try {
      if (native !== undefined) {
        await this.runNativeUpdate(job, native)
      } else {
        await this.runInner(job, ['plugin', '--profile', this.facts.profileName, 'add', job.spec], ADD_TIMEOUT_MS)
      }
    } catch (error) {
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/host/gateway.ts:2608-2634](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager/src/host/gateway.ts#L2608-L2634)

写入后的宿主预检。

<details>
<summary>查看原文（27行）</summary>

```text
   * Boot preflight after an install or update: compose the profile with the
   * CLI's `--dump-config` (resolves every entry without binding the port). A
   * failure that implicates the new plugin disables it so the next start
   * cannot fail; an unrelated failure is reported without touching anything.
   * The captured dump is returned on success so the update path can read the
   * composed entry set from the same probe (see {@link pruneOrphanOverrides}).
   * @returns the composed dump text, or undefined when the preflight did not
   *   produce one (no CLI on this runtime, or a failure the caller must read
   *   from `job`).
   */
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
```

</details>

**依据 3 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:271-287](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager/src/host/routes.ts#L271-L287)

本地访问门槛。

<details>
<summary>查看原文（17行）</summary>

```text
    return { hostVersion, compatible: compatibility.verdict === 'satisfied' }
  }

  /** Wrap a handler with the loopback fence and JSON error reporting. */
  const guard = (handler: (req: IncomingMessage, res: ServerResponse) => Promise<void>) =>
    async (req: IncomingMessage, res: ServerResponse): Promise<void> => {
      if (!isLoopbackRequest(req)) {
        writeJson(res, 403, { ok: false, error: 'forbidden: loopback-only' })
        return
      }
      try {
        await handler(req, res)
      } catch (error) {
        writeJson(res, 500, { error: messageOf(error) })
      }
    }

```

</details>

#### 缺口

- 未运行安装和重启
  **影响**：不能断言原版本可持续加载
  **进一步探讨**：用维护者批准的可重建 profile 核对升级前后及退出

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何比较逐项更新与集中批次，并减少未知状态下的重跑？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

用同一批虚构包和规则对照原生管理与集中流程，记录选择、被拒项解释和回读人工成本。假设将目标集合与持久逐行回执绑定可减少失联时误判和重复提交。若实际目标、版本或结果不明，停止新批次，核对本地 profile，回原生管理。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-plugin-manager/src/host/gateway.ts:1521-1534](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager/src/host/gateway.ts#L1521-L1534)

落地和重启的逐行信息。

<details>
<summary>查看原文（14行）</summary>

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
    })
    return { jobId: job.id }
```

</details>

**依据 2 · 源码核查**：[packages/dsh-plugin-manager/src/host/routes.ts:524-536](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-plugin-manager/src/host/routes.ts#L524-L536)

可回查边界。

<details>
<summary>查看原文（13行）</summary>

```text
  const statusHandler = async (req: IncomingMessage, res: ServerResponse): Promise<void> => {
    const url = new URL(req.url ?? '/', 'http://localhost')
    const jobId = url.searchParams.get('job')
    if (jobId === null) {
      writeJson(res, 400, { error: 'plugin-manager: status needs a job id' })
      return
    }
    const job = gateway.status(jobId)
    if (job === undefined) {
      writeJson(res, 404, { error: 'plugin-manager: unknown job' })
      return
    }
    writeJson(res, 200, { job })
```

</details>

#### 缺口

- 同任务节时和失败回收未测
  **影响**：没有推广收益依据
  **进一步探讨**：在模拟结果下测读回一致性，再征求授权

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

# DSH OPS

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[167f2c8](https://github.com/T-Auto/dsh-ops/tree/167f2c87bf80e19b85e3fac72ceaeec5659165a8)

<!-- BEGIN META -->
[![GitHub ★ 6,398](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C398&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/T-Auto/dsh-ops) [![npm 30d 202,089](https://img.shields.io/static/v1?label=npm+30d&message=202%2C089&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ops) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ops)
<!-- END META -->

> **功能**：提供原生文件工具、PTC 预设和当前作用域诊断。

> **亮点**：从代理实际作用域区分注册与准入，维护者可以先查可见性再决定是否调整配置。[Q01](#research-q01)

> **主要限制**：诊断就绪并不保证调用成功，磁盘报告也可能只覆盖部分目录。两种读数都要结合范围解释。[Q01](#research-q01) [Q02](#research-q02)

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
  - [Q01 · 同名工具为何未激活？](#detail-section-11)
  - [Q02 · 磁盘表能说明可清理多少吗？](#detail-section-12)
  - [Q03 · 新版预设和宿主限制如何影响退出？](#detail-section-13)
  - [Q04 · 如何验证诊断能否避免误判？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：管理多套预设的人员可检查某个代理能否看到配置的工具。[Q01](#research-q01)

静态清单适合核对安装项，不能直接表示当前步骤准入。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 代理诊断 | 判断工具准入 | 要求活动作用域 |
| 磁盘状态 | 查看资源分布 | 受扫描预算限制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ^24.22.3 或 ≥26.13.1 | 必需 | 加载包 | 超出声明 |
| DSH ≥0.3.0-alpha.1 且 ≤0.3.0 | 必需 | 提供代理 | 识别到越界会拒绝 |
| 可读工作目录 | 磁盘统计 | 资源计量 | 可能跳过 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员保存原默认项 | 建立副本 |
| 加载 | 分别打开两个预设 | 核对活动代理 |
| 诊断 | 对照可见工具与报告 | 差异未解释时停止变更 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 安装空间 | 配置版本 | 工时未测 |
| 持续使用 | 目录扫描与会话资源 | 核对作用域 | 用量未知 |
| 失败恢复 | 重新加载资源 | 恢复预设 | 时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 诊断 | 读取准入定义 | 实际调用结果 |
| 磁盘 | 按所有者报告 | 实际回收量 |

> **思考**：诊断就绪并不保证调用成功，磁盘报告也可能只覆盖部分目录。两种读数都要结合范围解释。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：从代理实际作用域区分注册与准入，维护者可以先查可见性再决定是否调整配置。[Q01](#research-q01)

延迟解析作用域，授权前复查代理是否仍在，避免无效登记持续存在。

<a id="detail-section-5"></a>

### 1.4 主要限制

诊断就绪并不保证调用成功，磁盘报告也可能只覆盖部分目录。两种读数都要结合范围解释。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅试用隔离预设的诊断，退出先恢复原默认项再开会话核验。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对诊断计算，交接效果待验。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/integration/diagnostics.ts、src/cli/disk.ts、src/disk/measure.ts、src/disk/status.ts、src/adapter/dsh/host-floor.ts、src/presets/ops-ptc/register.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未执行原生工具、切换系统终端或实际清理。
- 下一步：对照不同预设和截断目录记录归因错误。

**分析版本**

- **仓库**：[T-Auto/dsh-ops](https://github.com/T-Auto/dsh-ops)
- **版本号**：0.5.9（[固定提交 167f2c8](https://github.com/T-Auto/dsh-ops/tree/167f2c87bf80e19b85e3fac72ceaeec5659165a8)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可在排障交接单标出准入时点和截断状态，验证能否减少错误归因。[Q04](#research-q04)

对照不同预设和截断目录记录归因错误。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 209 | 33194 | — | — | 540028 |
| .mjs | source | 73 | 17450 | 12248 | 4323 | — |
| .mjs | example | 11 | 1831 | 1180 | 547 | — |
| .ts | source | 279 | 29609 | 21552 | 6910 | — |
| .tsx | source | 9 | 1261 | 1022 | 209 | — |
| .mjs | test | 347 | 60850 | 51662 | 6283 | — |
| .md | test | 1 | 121 | — | — | 1415 |
| .md | example | 1 | 19 | — | — | 100 |
| .mts | test | 1 | 15 | 11 | 4 | — |
| .ts | test | 10 | 467 | 362 | 89 | — |

</details>

**活跃度**

[![Issue 未关闭 75](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=75&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 157](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=157&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 150](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=150&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断维护者能否用作用域诊断解释同一 profile 中的工具差异。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 同名工具为何未激活？

**研究主题**：场景与需求、贡献与相对优势、功能与机制、工程质量与复用

#### 完整回答

维护多个预设时，文件在磁盘存在或工具已注册，都不能回答某个代理这一步能用什么。根包按模式接入诊断，诊断挂载把作用域解析推迟到需要时，按代理申请共享发布并再次确认覆盖范围，退出时撤销授权再释放。诊断没有活动代理就拒绝推断。注册表路径读取步骤快照，在快照不可得时走定义读取；旧接口按模型解析临时工具集并释放。外部提供方要与准入定义的输出对象匹配才会被判为活动。相比静态包清单，维护者能解释不同代理的可见性差异，但 ready 仍不保证工具实跑成功。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:149-156](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/package.json#L149-L156)

声明补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-api-gateway",
        "@deepseek-ai/dsh-client-ui-renderer",
```

**依据 2 · 源码核查**：[cordis.patch.yml:10-11](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/cordis.patch.yml#L10-L11)

插入根组件。

```text
    - id: dsh-ops
      name: dsh-ops
```

**依据 3 · 源码核查**：[src/index.ts:76-86](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/index.ts#L76-L86)

模式接线。

<details>
<summary>查看原文（11行）</summary>

```text
      const effective = resolveModeConfig(effectiveMode(state, config.global, typeof config.other.raw?.pwsh7Link === 'boolean' ? config.other.raw.pwsh7Link : companionVersion({ sweep: false }) !== undefined), mode)
      await host.plugin({ name: `dsh-ops/consumer-${mode}`, async apply(ctx: Context) {
        applyResolvedMode(ctx, effective, mode, { enabled: state.enabled,
          discovery: { ...config.discovery.config, enabled: config.discovery.enabled },
          dynamic: dynamicForMode(state, config.global) })
        // Built-in modes answer ops_status too (#753): the named diagnosis used
        // to exist only behind an external preset row. That covers ops-ptc: the
        // diagnosis is generic (visible tools, worker resolution, missing host
        // services) rather than tied to the first-round typed disclosure surface,
        // so the JSON-directory preset reports the same facts as the other rows.
        await mountModeDiagnostics(ctx, mode)
```

</details>

**依据 4 · 源码核查**：[src/integration/diagnostics.ts:150-151](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/integration/diagnostics.ts#L150-L151)

要求活动上下文。

```text
  if (!agent?.ctx) return STATUS_DENIED
  return diagnose(agent.ctx, agent)
```

**依据 5 · 源码核查**：[src/integration/diagnostics.ts:171-178](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/integration/diagnostics.ts#L171-L178)

延迟加载。

```text
    /** The host scope helpers plus this row's ownership join, loaded once on first use. */
    const scopes = (): Promise<Scopes> => joined ??= (async () => {
      const ready = loadScopes()
      const owned = await ownScopes(ctx, 'diagnostics', () => kick(), gate.allows)
      const { scopeOf, scopeChainOf } = await ready
      ownership = owned
      return { scopeOf, scopeChainOf, ownership: owned }
    })()
```

**依据 6 · 源码核查**：[src/integration/diagnostics.ts:232-239](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/integration/diagnostics.ts#L232-L239)

获取与授权间复查。

```text
        const lease = await acquire(agent.ctx, agent, publicToolName('status'), STATUS_CANONICAL)
        // Re-check after every await: a detach may have run while the lease was
        // resolving, and a lease nobody owns must never publish a tool.
        if (stopped || entries.get(agent) !== entry || !cover(agent)) { lease.dispose(); return }
        entry.lease = lease
        entry.revoke = lease.grant({ consumer: entry, agent, token: {}, entitled: true,
          dispatch: dispatchStatus,
          present: activation => activation.agent === agent && cover(agent) })
```

**依据 7 · 源码核查**：[src/integration/diagnostics.ts:217-219](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/integration/diagnostics.ts#L217-L219)

撤销顺序。

```text
      entries.delete(agent)
      try { entry.revoke?.() } catch (error) { ctx.logger.warn(`dsh-ops: diagnostics grant withdrawal failed: ${publicationError(error)}`) }
      try { entry.lease?.dispose() } catch (error) { ctx.logger.warn(`dsh-ops: diagnostics publication release failed: ${publicationError(error)}`) }
```

**依据 8 · 源码核查**：[src/integration/diagnostics.ts:47-62](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/integration/diagnostics.ts#L47-L62)

两种准入读取。

<details>
<summary>查看原文（16行）</summary>

```text
      const snapshot = buildToolStepSnapshot(tools, agent)
      const definitions = snapshot === undefined ? toolDefinitions(tools, agent) : toolDefinitions(tools, agent, snapshot)
      admitted = new Map(definitions.map(definition => [definition.name, definition]))
      names = [...admitted.keys()]
    } else {
      const signal = new AbortController().signal
      const modelSelection = agent.model?.current() ?? { provider: 'diagnostic', model: 'diagnostic' }
      if (typeof tools.resolve !== 'function' || typeof tools.definitions !== 'function') {
        throw new Error('Legacy tools admission API is unavailable')
      }
      const toolSet = await tools.resolve({ agent, modelSelection, signal })
      try {
        const definitions = tools.definitions(agent, toolSet)
        admitted = new Map(definitions.map(definition => [definition.name, definition]))
        names = [...admitted.keys()]
      } finally { toolSet.dispose() }
```

</details>

**依据 9 · 源码核查**：[src/integration/diagnostics.ts:110-118](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/integration/diagnostics.ts#L110-L118)

提供方和报告状态。

```text
  const external: Diagnostic['external'] = (config?.externalTools ?? []).map(name => {
    const provider = pool.find(row => row.capability.definition.name === name)
    let available = false
    try { available = Boolean(provider?.active && provider.capability.available?.(agent) !== false) } catch { /* unavailable */ }
    return { name, state: config!.externalDisabled.includes(name) ? 'disabled' : !provider || !available ? 'unavailable'
      : admitted.get(name)?.output === provider.capability.definition.output ? 'active' : pending?.has(provider.token) ? 'pending' : 'available' }
  })
  return { preset: presetOf(ctx, agent), state: !selected ? 'not-selected' : config?.enabled === false ? 'disabled' : issues.length ? 'degraded' : 'ready',
    tools: [...names].sort(), issues, external, ...await runtimeVersion(ctx) }
```

#### 缺口

- 真实预设差异与首次启动时序未测。
  **影响**：无法保证首次查询完整。
  **进一步探讨**：比较同配置两个代理的首步定义和报告。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 磁盘表能说明可清理多少吗？

**研究主题**：缺陷与关键质疑、效果与总成本

#### 完整回答

磁盘命令给的是测量范围内的资源表。入口只接受 status，根据配置和工作目录生成报告，JSON 分支输出结构化数据。子行从父级测量桶取值，已在父级计算的行不能再次累加。扫描预算触顶会标记截断，跳过计数和所有者应随字节一起看。即使完整统计，也不能把所有者名下的全部文件当作可删除空间。对于只关心单个目录的用户，系统属性页更直接。

#### 证据与依据

**依据 1 · 源码核查**：[src/cli/disk.ts:30-33](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/cli/disk.ts#L30-L33)

命令限制。

```text
  const action = options.action ?? 'status'
  if (action !== 'status') {
    console.error('dsh-ops disk: expected the status subcommand; usage: dsh-ops disk status [--json] [--config <file>]')
    return 2
```

**依据 2 · 源码核查**：[src/cli/disk.ts:43-49](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/cli/disk.ts#L43-L49)

生成报告。

```text
    const shells = resolveShells(config)
    const report = diskStatus({
      config: config.disk,
      ...(shells.bash.available ? { bashFile: shells.bash.file } : {}),
      ...(options.workspace === undefined ? {} : { workspace: options.workspace }),
    })
    if (options.json === true) process.stdout.write(JSON.stringify(report, null, 2) + '\n')
```

**依据 3 · 源码核查**：[src/disk/measure.ts:224-231](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/disk/measure.ts#L224-L231)

扫描上限。

```text
  for (const entry of entries.sort((left, right) => (left.name < right.name ? -1 : left.name > right.name ? 1 : 0))) {
    if (!match.test(entry.name)) continue
    if (visited >= maxEntries) {
      if (!result.truncated) noteSkip(result, { path: path.join(resolved, entry.name), reason: 'entry-budget', code: null }, skipLimit)
      result.truncated = true
      break
    }
    visited += 1
```

**依据 4 · 源码核查**：[src/disk/status.ts:158-173](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/disk/status.ts#L158-L173)

父桶与截断信息。

<details>
<summary>查看原文（16行）</summary>

```text
      const parent = measured.get(spec.nested.parent) ?? emptyMeasure()
      source = parent.buckets[spec.nested.bucket] ?? emptyMeasure()
      paths = targetsByResource.get(spec.nested.parent) ?? []
    } else {
      source = measured.get(spec.id) ?? emptyMeasure()
      paths = targetsByResource.get(spec.id) ?? []
    }
    const reclaim = spec.nested === undefined && spec.id === 'R8'
      ? bashIpcReclaim(ctx)
      : { reclaimableBytes: 0, blocked: spec.blocked ?? null }
    rows.push({
      id: spec.id, name: spec.name, category: spec.category, owner: spec.owner,
      action: spec.action, cleanupEntry: spec.cleanupEntry, description: spec.description,
      paths, samples: source.samples, bytes: source.bytes, files: source.files, count: source.count,
      ageMs: source.ageMs, reclaimableBytes: reclaim.reclaimableBytes, reclaimBlocked: reclaim.blocked,
      truncated: source.truncated, skippedCount: source.skippedCount, skipped: source.skipped,
```

</details>

**依据 5 · 源码核查**：[src/disk/status.ts:194-197](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/disk/status.ts#L194-L197)

嵌套行口径。

```text
    notes: [
      'read-only: disk status creates, deletes and renames nothing',
      'nested rows (R3, R4, R11) are counted inside their parent and excluded from totals',
      'host-owned R7 is reported only; this plugin never cleans another provider',
```

#### 缺口

- 真实目录跳过比例未知。
  **影响**：不估算回收量。
  **进一步探讨**：在临时目录与已知文件清单逐桶比对。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版预设和宿主限制如何影响退出？

**研究主题**：依赖、兼容与流程、采用判断、工程质量与复用、效果与总成本

#### 完整回答

建议已管理兼容 DSH 的人员在隔离配置中对照两种预设，保留原默认值，不运行诊断之外的工具。清单限定 Node 和 DSH，版本无法判明时检查会放行，不能当作兼容保证。根包会传入指令文件候选、角色后缀和压缩参数，因此只读诊断不意味着装配完全不影响预设。停用前切回可用默认项，之后确认新会话能启动，自动恢复失败可能只给警告。按一次能正确解释不可见原因的排障计量，分别记录扫描资源、会话调用费与人工回滚时间。偶发问题可直接看配置。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:282-285](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/package.json#L282-L285)

运行范围。

```text
  "engines": {
    "node": "^24.22.3 || >=26.13.1",
    "dsh": ">=0.3.0-alpha.1 <=0.3.0"
  }
```

**依据 2 · 源码核查**：[src/index.ts:38-39](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/index.ts#L38-L39)

根入口执行检查。

```text
  // cannot be proven below the floor, so it loads as before.
  await assertHostFloor(root)
```

**依据 3 · 源码核查**：[src/adapter/dsh/host-floor.ts:32-40](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/adapter/dsh/host-floor.ts#L32-L40)

未知版本与越界处理。

```text
/** Match DSH preflight, but never refuse a host whose version cannot be established. */
export async function assertHostFloor(ctx: Context): Promise<void> {
  const range = declaredHostRange()
  if (range === undefined) return
  const { runtimeVersion: version } = await runtimeVersion(ctx)
  if (semver.valid(version) === null) return
  if (!semver.satisfies(version, range, { includePrerelease: true })) {
    throw new Error(`The running host reports DSH ${version}, outside the supported range ${range} (package.json engines.dsh). The host may skip this bundle before activation. Use a compatible host or dsh-ops build.`)
  }
```

**依据 4 · 源码核查**：[src/index.ts:62-67](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/index.ts#L62-L67)

预设参数。

```text
  const preset = registerOpsPtcPreset(root, {}, {
    instructionFileCandidates: opsPtc.instructionFileCandidates,
    personaSuffix: opsPtc.personaSuffix,
    compactionThresholdRatio: opsPtc.compactionThresholdRatio,
    compactionRetries: opsPtc.compactionRetries,
  })
```

**依据 5 · 源码核查**：[src/presets/ops-ptc/register.ts:326-339](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/presets/ops-ptc/register.ts#L326-L339)

默认回退失败提示。

<details>
<summary>查看原文（14行）</summary>

```text
  const { ctx, registry } = served
  if (ctx === undefined || registry === undefined) return
  if (currentDefault(registry) !== PRESET_ID) return
  const fallback = hostDefaultOf(registry)
  if (fallback === undefined) {
    warn(options, ctx, 'dsh-ops: the profile still names the removed ops-ptc preset as its default; choose another default on the host settings page.')
    return
  }
  const failure = await writeSelectedDefault(ctx, fallback, served.settings)
  if (failure !== undefined) {
    warn(options, ctx, `dsh-ops: ${failure}; the profile still names the removed ops-ptc preset, so new sessions may fail to compose until another default is chosen.`)
    return
  }
  warn(options, ctx, `dsh-ops: restored the default agent preset to ${fallback}, because the ops-ptc preset was removed with this row.`)
```

</details>

#### 缺口

- 未验证停用后的默认配置和耗时。
  **影响**：不建议直接变更生产配置。
  **进一步探讨**：在副本上模拟缺少后备预设，核实新会话。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何验证诊断能否避免误判？

**研究主题**：新假设与验证

#### 完整回答

可把作用域、准入时点和磁盘统计范围并排放入诊断摘录，避免交接者把某次可见性当成全局状态，或把部分扫描当成完整占用。现有报告本来就含状态与截断字段，若用户已经读取 JSON，重新排列可能没有增量。

#### 证据与依据

**依据 1 · 源码核查**：[src/integration/diagnostics.ts:115-118](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/integration/diagnostics.ts#L115-L118)

状态来自准入。

```text
      : admitted.get(name)?.output === provider.capability.definition.output ? 'active' : pending?.has(provider.token) ? 'pending' : 'available' }
  })
  return { preset: presetOf(ctx, agent), state: !selected ? 'not-selected' : config?.enabled === false ? 'disabled' : issues.length ? 'degraded' : 'ready',
    tools: [...names].sort(), issues, external, ...await runtimeVersion(ctx) }
```

**依据 2 · 源码核查**：[src/disk/status.ts:169-173](https://github.com/T-Auto/dsh-ops/blob/167f2c87bf80e19b85e3fac72ceaeec5659165a8/src/disk/status.ts#L169-L173)

报告带测量限制。

```text
      id: spec.id, name: spec.name, category: spec.category, owner: spec.owner,
      action: spec.action, cleanupEntry: spec.cleanupEntry, description: spec.description,
      paths, samples: source.samples, bytes: source.bytes, files: source.files, count: source.count,
      ageMs: source.ageMs, reclaimableBytes: reclaim.reclaimableBytes, reclaimBlocked: reclaim.blocked,
      truncated: source.truncated, skippedCount: source.skippedCount, skipped: source.skipped,
```

#### 缺口

- 能否减少交接误读未测。
  **影响**：不计作已实现增益。
  **进一步探讨**：交叉分配不同代理和截断样本，对照原报告统计错误归因及用时；错误不降则放弃。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

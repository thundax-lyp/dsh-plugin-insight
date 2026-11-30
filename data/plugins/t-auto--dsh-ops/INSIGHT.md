# DSH 运维工具集

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[d465b75](https://github.com/T-Auto/dsh-ops/tree/d465b75fc9dbb02934077e4645fdbc3b9fa230f6)

<!-- BEGIN META -->
[![GitHub ★ 6,083](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C083&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/T-Auto/dsh-ops) [![npm 30d 229,610](https://img.shields.io/static/v1?label=npm+30d&message=229%2C610&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ops) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ops)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供多种运维工具模式、本机状态诊断，以及可选的只读侧栏。

> **亮点**：[Q01](#research-q01) 定位可配置宿主装配。[Q02](#research-q02) 确认资源所有权、跳过和非重复累计进入同一只读状态。

> **主要限制**：[Q02](#research-q02) 和 [Q03](#research-q03) 的测量有上限，且采集、缓存与只读盘点各有独立边界。实际平台权限无法从配置声明推断。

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
  - [Q01 · 这个组合怎样进入宿主，管理员何时需要它？](#detail-section-11)
  - [Q02 · 只读磁盘状态怎样按所有权列出用量？](#detail-section-12)
  - [Q03 · 默认与显式启用各带来什么数据和资源负担？](#detail-section-13)
  - [Q04 · 何时值得观察，怎样验证报告是否有助管理？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要核对 DSH profile 的工具和磁盘资源归属的管理员，可先观察本机只读诊断。

系统文件检查工具和宿主清单已经能观察占用及启用状态。插件增加配置相关分类和局部状态，仍应以管理制度确定启用和留存。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 条件与边界 |
|---|---|---|
| 磁盘状态 | 查看资源归属、部分用量和跳过 | 只读，受扫描上限 |
| 运维配置 | 明确profile 的启用模式 | 依目标宿主能力 |
| 可选采集 | 管理会话事件记录 | 须显式允许，保留需另核 |

**流程与依赖**

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
|---|---|---|
| 匹配的 DSH 宿主 | 插件入口必需 | 装运维模式 | 明确低于版本时拒载 |
| 本地访问许可 | 只读测量必需 | 计量资源 | 跳过并保留不完整 |
| 宿主可选面板服务 | 对应界面所需 | 提供诊断显示 | 可选行不可用 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
|---|---|---|
| 准备 | 核对独立测试 profile 与组件范围 | 无非预期权限 |
| 比对 | 用同一测试目录比较只读盘点 | 归属、数量和跳过含义能解释 |
| 退出 | 不继续启用未知组件 | 回到已核准系统工具 |

#### 成本

| 阶段 | 现金与资源 | 人工与时间 | 未知项 |
|---|---|---|
| 首次 | 宿主和制品磁盘开销 | 核对来源与模式 | 安装耗时未知 |
| 持续 | 本地扫描和结果缓存 | 审阅不完整、保留和工具范围 | 模型和时间收益未测 |
| 恢复 | 原 profile 与系统工具 | 排查残留状态 | 清理及迁移耗时未核 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 资源盘点 | 有固定归属、非重复汇总及截断标记 | 各真实主机结果准确度 |
| 配置理解 | 区分默认与显式开关 | 日常节省工时 |

> **思考**：[Q02](#research-q02) 和 [Q03](#research-q03) 的测量有上限，且采集、缓存与只读盘点各有独立边界。实际平台权限无法从配置声明推断。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 定位可配置宿主装配。[Q02](#research-q02) 确认资源所有权、跳过和非重复累计进入同一只读状态。

[Q02](#research-q02) 的嵌套状态体现归属与总量分离，[Q03](#research-q03) 对未读完、不可读和启用采集分别保留证据。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 和 [Q03](#research-q03) 的测量有上限，且采集、缓存与只读盘点各有独立边界。实际平台权限无法从配置声明推断。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 建议先核对只读状态；真实宿主与权限边界未确认时保持既有 profile。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码确认装配、磁盘归属报告和默认范围。实际执行权限、节时、用量及设计假设均未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/cli/disk.ts、src/disk/status.ts、src/disk/measure.ts、src/components/panel/index.ts、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只做防御性源码核查，覆盖根装配与本机只读诊断。原生命令执行、权限完整性、平台制品及效率未验证。
- 下一步：在具备权限的合成目录用既有只读工具对照状态、样本和截断，并核对未启用采集时的行为。

**分析版本**

- **仓库**：[T-Auto/dsh-ops](https://github.com/T-Auto/dsh-ops)
- **版本号**：0.5.7（[固定提交 d465b75](https://github.com/T-Auto/dsh-ops/tree/d465b75fc9dbb02934077e4645fdbc3b9fa230f6)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 的未验证设想是把范围、跳过原因与字节口径附到每个资源组，有助减少管理员误判。

在具备权限的合成目录用既有只读工具对照状态、样本和截断，并核对未启用采集时的行为。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 149 | 19383 | — | — | 291514 |
| .mjs | source | 73 | 17388 | 12227 | 4283 | — |
| .mjs | example | 11 | 1815 | 1167 | 544 | — |
| .ts | source | 261 | 25256 | 18613 | 5643 | — |
| .tsx | source | 5 | 781 | 634 | 129 | — |
| .mjs | test | 324 | 52894 | 45424 | 4909 | — |
| .md | example | 1 | 19 | — | — | 100 |
| .mts | test | 1 | 15 | 11 | 4 | — |
| .ts | test | 10 | 467 | 362 | 89 | — |

</details>

**活跃度**

[![Issue 未关闭 43](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=43&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 330](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=330&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 334](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=334&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 管理者怎样用源码可查的本地诊断确认工具配置与资源来源，避免把部分统计或默认状态当成权限和性能保证？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 这个组合怎样进入宿主，管理员何时需要它？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

管理员在多个 DSH profile 间切换时，需要核对工具是否按预期装配，以及本地缓存占用由谁管理。根包组合补丁载入同名入口，版本声明含多个系统，但作者区分各平台的宿主本机能力。入口先解析配置和核查宿主版本条件，再按行装配启用的模式、运维诊断和可选组件；客户端另通过发布模块接设置。相较手工查插件清单和磁盘，本研究确认的价值是把装配身份和具体诊断汇到同一插件。真实宿主版本未知时明确保留未知；包内自带平台资源也不等于实际运行。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:15-38](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/package.json#L15-L38)

平台清单、作者能力描述与宿主导出

<details>
<summary>查看原文（24行）</summary>

```text
  "os": [
    "win32",
    "linux",
    "darwin"
  ],
  "cpu": [
    "x64",
    "arm64"
  ],
  "description": "Native file and PTC tools for DSH on Windows x64, Linux x64 and macOS arm64/x64; Windows-only optional Bash payload and host PowerShell integration",
  "icon": "./docs/assets/icon.png",
  "keywords": [
    "dsh",
    "dsh-plugin",
    "deepseek-harness",
    "repository-tools"
  ],
  "license": "MIT",
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": {
      "default": "./lib/index.js"
    },
```

</details>

**依据 2 · 源码核查**：[package.json:142-163](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/package.json#L142-L163)

客户端和组合绑定

<details>
<summary>查看原文（22行）</summary>

```text
    "./client": {
      "default": "./lib/client.js"
    }
  },
  "bin": {
    "dsh-ops": "bin/dsh-ops.mjs"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-api-gateway",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-plugin-manager",
        "@deepseek-ai/dsh-client-ui-primitives"
      ],
      "platform": "web",
      "immediately": true
    }
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:9-12](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/cordis.patch.yml#L9-L12)

单组合行

```text
- insert:
    - id: dsh-ops
      name: dsh-ops
      config:
```

**依据 4 · 源码核查**：[src/index.ts:33-49](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/src/index.ts#L33-L49)

宿主版本与启用开关

<details>
<summary>查看原文（17行）</summary>

```text
export async function apply(root: Context, rawConfig: unknown): Promise<void> {
  const config = resolveMergedConfig(rawConfig)
  // Activation-time host support boundary (#701): an older host hears one named
  // diagnosis here instead of loading halfway and failing with TypeError scope
  // errors backstage and EXECUTOR_UNAVAILABLE in front. An unknown host version
  // cannot be proven below the floor, so it loads as before.
  await assertHostFloor(root)
  const host = root
  const mount = async (module: { apply(...args: unknown[]): unknown }, state: { enabled: boolean; raw?: Record<string, unknown>; config: unknown }, slice?: Record<string, unknown>): Promise<void> => {
    if (!state.enabled) return
    const payload = slice ?? state.raw ?? state.config
    if (state.raw === undefined && slice === undefined) {
      await host.plugin({ name: `dsh-ops/${moduleName(module)}`, apply: (ctx: Context) => { (module.apply as (ctx: Context, config: unknown) => void)(ctx, state.config) } })
      return
    }
    await host.plugin(module, payload)
  }
```

</details>

**依据 5 · 源码核查**：[src/index.ts:55-75](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/src/index.ts#L55-L75)

预设和分模式诊断装配

<details>
<summary>查看原文（21行）</summary>

```text
  // The ops-ptc preset is a runtime contribution, not a bundle row: registering it
  // through the host registry means disabling this row can never leave a profile's
  // selected preset dangling. It never blocks the rest of apply.
  const preset = registerOpsPtcPreset(root)
  beginMergedRow()
  try {
    // The browser half mounts its `opsSettings` remote; the legacy shell row used
    // to provide that seam, so the merged row owns it now.
    await host.plugin({ name: 'dsh-ops/runtime-settings',
      apply: (ctx: Context) => mountRuntimeSettings(ctx, { config: () => rawConfig, applyDefaultPreset: () => preset.applyDefault() }) })
    for (const mode of MODE_IDS) {
      const state = config[mode]
      const effective = resolveModeConfig(effectiveMode(state, config.global, typeof config.other.raw?.pwsh7Link === 'boolean' ? config.other.raw.pwsh7Link : companionVersion({ sweep: false }) !== undefined), mode)
      await host.plugin({ name: `dsh-ops/consumer-${mode}`, async apply(ctx: Context) {
        applyResolvedMode(ctx, effective, mode, { enabled: state.enabled,
          discovery: { ...config.discovery.config, enabled: config.discovery.enabled },
          dynamic: dynamicForMode(state, config.global) })
        // Built-in modes answer ops_status too (#753): the named diagnosis used
        // to exist only behind an external preset row.
        await mountModeDiagnostics(ctx, mode)
      } })
```

</details>

#### 缺口

- 未运行指定宿主、系统制品或设置面
  **影响**：没有依据说所有平台具有同一能力
  **进一步探讨**：在受管测试 profile 核对版本、显示模式与所有启用项

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 只读磁盘状态怎样按所有权列出用量？

**研究主题**：功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

本地磁盘命令仅接受状态动作，经同一配置读取测量结果，然后选择文本或 JSON 呈现。状态模块解析宿主目录、临时目录和工作区，按资源定义测量并输出所有者、类别、跳过、截断、可回收推断及阻断原因。嵌套桶复用父测量，汇总排除它们，避免重复相加。状态模块的保留配置只是已校验的报告契约，汇总与删除动作应区分。对比简单 du，这增加清楚的所有者边界及不完整标记，但分配结果取决于本轮命中的本地分类规则。

#### 证据与依据

**依据 1 · 源码核查**：[src/cli/disk.ts:29-55](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/src/cli/disk.ts#L29-L55)

仅提供状态报告、结构与失败返回

<details>
<summary>查看原文（27行）</summary>

```text
export function commandDisk(options: DiskCommandOptions = {}): number {
  const action = options.action ?? 'status'
  if (action !== 'status') {
    console.error('dsh-ops disk: expected the status subcommand; usage: dsh-ops disk status [--json] [--config <file>]')
    return 2
  }
  let config
  try {
    config = resolveConfig(readRowConfig(options.configFile))
  } catch (error) {
    console.error(errorMessage(error))
    return 1
  }
  try {
    const shells = resolveShells(config)
    const report = diskStatus({
      config: config.disk,
      ...(shells.bash.available ? { bashFile: shells.bash.file } : {}),
      ...(options.workspace === undefined ? {} : { workspace: options.workspace }),
    })
    if (options.json === true) process.stdout.write(JSON.stringify(report, null, 2) + '\n')
    else console.log(renderDiskStatus(report))
    return 0
  } catch (error) {
    console.error('dsh-ops disk: the status report could not be produced: ' + errorMessage(error))
    return 1
  }
```

</details>

**依据 2 · 源码核查**：[src/disk/status.ts:135-174](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/src/disk/status.ts#L135-L174)

解析状态范围和资源行

<details>
<summary>查看原文（40行）</summary>

```text
export function diskStatus(options: DiskStatusOptions = {}): DiskStatusReport {
  const now = options.now ?? Date.now
  const home = path.resolve(options.home ?? dshHome())
  const tempRoot = path.resolve(options.tempRoot ?? os.tmpdir())
  const workspace = path.resolve(options.workspace ?? process.cwd())
  const config = options.config ?? DEFAULT_DISK_CONFIG
  const platform = options.platform ?? process.platform
  const ctx: DiskContext = { home, tempRoot, workspace, platform, config, ...(options.bashFile === undefined ? {} : { bashFile: options.bashFile }) }
  const measured = new Map<string, Measure>()
  const targetsByResource = new Map<string, string[]>()
  const rows: DiskResourceReport[] = []
  for (const spec of RESOURCES) {
    if (spec.nested !== undefined) continue
    const targets = spec.resolve(ctx)
    const parts = targets.map((target) => measureTarget(target, { now, maxEntries: config.status.maxEntries }))
    const combined = parts.length === 1 ? parts[0]! : combineMeasures(parts)
    measured.set(spec.id, combined)
    targetsByResource.set(spec.id, targets.map((target) => target.path))
  }
  for (const spec of RESOURCES) {
    let source: Measure
    let paths: string[]
    if (spec.nested !== undefined) {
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
    })
```

</details>

**依据 3 · 源码核查**：[src/disk/status.ts:176-199](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/src/disk/status.ts#L176-L199)

非重复计数及报告边界

<details>
<summary>查看原文（24行）</summary>

```text
  const top = rows.filter((row) => RESOURCES.find((spec) => spec.id === row.id)?.nested === undefined)
  const byCategory: Record<string, number> = {}
  for (const category of CATEGORIES) byCategory[category] = 0
  for (const row of top) byCategory[row.category] = (byCategory[row.category] ?? 0) + row.bytes
  return {
    schema: DISK_STATUS_SCHEMA,
    generatedAt: new Date(now()).toISOString(),
    platform,
    home, tempRoot, workspace, config,
    resources: rows,
    totals: {
      resources: top.length,
      bytes: top.reduce((sum, row) => sum + row.bytes, 0),
      files: top.reduce((sum, row) => sum + row.files, 0),
      count: top.reduce((sum, row) => sum + row.count, 0),
      reclaimableBytes: top.reduce((sum, row) => sum + row.reclaimableBytes, 0),
      byCategory,
    },
    notes: [
      'read-only: disk status creates, deletes and renames nothing',
      'nested rows (R3, R4, R11) are counted inside their parent and excluded from totals',
      'host-owned R7 is reported only; this plugin never cleans another provider',
      'retention keys are a validated contract only; this release does not evict anything',
    ],
```

</details>

#### 缺口

- 未验证所有操作系统类别映射及实际块占用
  **影响**：不可把名义字节当完整回收量
  **进一步探讨**：使用虚构小目录及批准的只读统计工具逐项比对

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 默认与显式启用各带来什么数据和资源负担？

**研究主题**：缺陷与关键质疑、效果与总成本、工程质量与复用

#### 完整回答

磁盘扫描先核目录边界，报告跳过符号链接、不可读条目和访问上限。大目录可能部分计量，文件字号是报告逻辑大小。默认保留结果缓存的两个总预算为零，注释指默认巡检只回收没有数据的旧根；这与只读磁盘扫描互相独立。可选面板默认关闭，只有启用且允许采集，才向会话事件注册收集器，并受每字段字符和会话字节范围约束。开启采集前仍应查信息分级、保留和卸载后的本地文件；停止监听不会自行证明所有既有内容消失。作者的 token 和性能说法取决于具体任务、模型和宿主，未用作采用收益。

#### 证据与依据

**依据 1 · 源码核查**：[src/disk/measure.ts:93-135](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/src/disk/measure.ts#L93-L135)

路径限制、跳过与扫描上限

<details>
<summary>查看原文（43行）</summary>

```text
  const boundary = options.boundary
  const resolved = path.resolve(root)
  if (boundary !== undefined && !insideRoot(resolved, boundary)) {
    noteSkip(result, { path: resolved, reason: 'out-of-root', code: null }, skipLimit)
    return result
  }
  let info
  try {
    info = fs.lstatSync(resolved)
  } catch (error) {
    const code = errorCode(error)
    if (code !== 'ENOENT' && code !== 'ENOTDIR') noteSkip(result, { path: resolved, reason: 'unreadable', code }, skipLimit)
    return result
  }
  if (info.isSymbolicLink()) {
    noteSkip(result, { path: resolved, reason: 'symlink', code: null }, skipLimit)
    return result
  }
  if (!info.isDirectory()) {
    if (info.isFile()) {
      result.bytes = info.size
      result.files = 1
      result.count = 1
      result.ageMs = Math.max(0, now() - info.mtimeMs)
    } else noteSkip(result, { path: resolved, reason: 'unreadable', code: null }, skipLimit)
    return result
  }
  let visited = 0
  let oldest = info.mtimeMs
  const walk = (directory: string, depth: number): boolean => {
    let entries: fs.Dirent[]
    try {
      entries = fs.readdirSync(directory, { withFileTypes: true })
    } catch (error) {
      noteSkip(result, { path: directory, reason: 'unreadable', code: errorCode(error) }, skipLimit)
      return true
    }
    for (const entry of entries.sort((left, right) => (left.name < right.name ? -1 : left.name > right.name ? 1 : 0))) {
      if (visited >= maxEntries) {
        if (!result.truncated) noteSkip(result, { path: directory, reason: 'entry-budget', code: null }, skipLimit)
        result.truncated = true
        return false
      }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:61-83](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/cordis.patch.yml#L61-L83)

结果缓存、面板、TUI 与磁盘留存默认值

<details>
<summary>查看原文（23行）</summary>

```text
        # Result-cache retention. The aggregate budgets stay 0 (report only): the default sweep
        # only reclaims roots whose cache data is already gone. maxAgeMs is the idle grace that
        # protects another live host sharing the temp directory.
        resultCache:
          enabled: true
          maxRoots: 0
          maxTotalBytes: 0
          maxAgeMs: 3600000
          sweepEnabled: true
        panel:
          enabled: false
        tui:
          enabled: false
        # Read-only disk ownership reporting. The retention block is a validated
        # contract only: this release evicts nothing.
        disk:
          status:
            includeRepository: false
            maxEntries: 5000
          retention:
            enabled: false
            maxAgeDays: 0
            maxBytes: 0
```

</details>

**依据 3 · 源码核查**：[src/components/panel/index.ts:11-36](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/src/components/panel/index.ts#L11-L36)

采集许可、范围和注册释放

<details>
<summary>查看原文（26行）</summary>

```text
export const Config = settingsConfig(value => resolvePanelConfig(configObject(value)), {
  capture: editable('boolean', 'Capture when this row is enabled. Legacy false remains off until explicitly changed to true.'),
  textLimit: editable('number', 'Maximum characters retained per text field (64–100000).'),
  maxSessionBytes: editable('number', 'Maximum bytes per session document (65536–268435456).'),
})
function pluginVersion(): string | undefined {
  try {
    const value: unknown = JSON.parse(readFileSync(new URL('../../package.json', import.meta.url), 'utf8'))
    return value && typeof value === 'object' && 'version' in value && typeof value.version === 'string' ? value.version : undefined
  } catch { return undefined }
}
export function apply(ctx: Context, rawConfig: unknown): void {
  if (retiredLegacyRow(ctx, 'panel')) return
  const config = resolvePanelConfig(configObject(rawConfig))
  if (!config.capture) {
    ctx.logger.info('dsh-ops: legacy panel capture:false remains off. Set capture:true only when collection is wanted; the row switch stops collection.')
    return
  }
  const collector = createPanelCollector({
    config,
    report: (message: string) => ctx.logger.warn(message),
    meta: { pluginVersion: pluginVersion(), argv: process.argv.slice(2), platform: process.platform, node: process.version },
  })
  ctx.on('session/event', (session, event) => { collector.observe(session, event) })
  ctx.on('session/disposed', session => { void collector.close(session?.id) })
  ctx.effect(() => () => collector.stop(), 'dsh-ops: panel capture')
```

</details>

**依据 4 · 作者声明**：[README.md:23-31](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/README.md#L23-L31)

作者效率主张与模式范围

```text
以提高token效率为目的，提供新增的ops系列工具并隐藏部分官方工具为方案的插件，低改动面，低侵入性，与其他插件广泛兼容。

- 在windows平台下：
  - 提供bash工具并隐藏pwsh工具，均可配置。本插件包随插件包提供约100mb的niubash荷载，比300mb的git bash轻量60%，比1G的wsl轻量90%，并有约10%的性能与运行时间收益；同时可选使用本机gitbash或wsl
- 在windows，linux，mac下：
  - 提供一系列常驻高级工具，大约增加约1000token的系统提示词，可关闭。高级工具会使用 [Tranquillitatis-Lab/ops-ga](https://github.com/Tranquillitatis-Lab/ops-ga) ，以及其他方案进行持续优化，并跟进最新的模型进展
  - 提供缓存友好的动态工具加载框架，可以按需加载面向具体场景的高级专项工具，可关闭
  - 提供一个包含教师模型轨迹的预设，让AI学会单次调用多个工具以减少任务完成需要的轮数
- PTC SDK 目录包含 18 个 API：15 个文件/文档工具，加批处理、结果引用和加载器。
```

#### 缺口

- 制品、实际文本保留范围和各平台扫描成本未复核
  **影响**：默认关掉面板仍需确认缓存和权限，实际收益未知
  **进一步探讨**：仅用批准的测试目录验收配置、容量边界和卸载后的已有状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得观察，怎样验证报告是否有助管理？

**研究主题**：采用判断、新假设与验证

#### 完整回答

经常需核对 DSH 插件工具和缓存归属的管理员可先观察，并把比较限到只读状态。待宿主、来源和预设许可明确后，用可丢弃目录对照报告与既有系统查看器，确认字段能解释资源属于哪个组件。发现测量大量截断或未能解释数据范围就退回现有系统工具，保留现有 profile。待验证的改进是为每个所有者统计附可复查的采集范围、跳过原因和名义字节口径，突出部分结果。按同样的测试目录比较误判可归属的数据、复核耗时和遗漏。若没有减少误判或记录本身过度暴露文件名，停止采用该设计。

#### 证据与依据

**依据 1 · 源码核查**：[src/disk/status.ts:168-199](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/src/disk/status.ts#L168-L199)

可用于对照的类别、跳过及汇总

<details>
<summary>查看原文（32行）</summary>

```text
    rows.push({
      id: spec.id, name: spec.name, category: spec.category, owner: spec.owner,
      action: spec.action, cleanupEntry: spec.cleanupEntry, description: spec.description,
      paths, samples: source.samples, bytes: source.bytes, files: source.files, count: source.count,
      ageMs: source.ageMs, reclaimableBytes: reclaim.reclaimableBytes, reclaimBlocked: reclaim.blocked,
      truncated: source.truncated, skippedCount: source.skippedCount, skipped: source.skipped,
    })
  }
  const top = rows.filter((row) => RESOURCES.find((spec) => spec.id === row.id)?.nested === undefined)
  const byCategory: Record<string, number> = {}
  for (const category of CATEGORIES) byCategory[category] = 0
  for (const row of top) byCategory[row.category] = (byCategory[row.category] ?? 0) + row.bytes
  return {
    schema: DISK_STATUS_SCHEMA,
    generatedAt: new Date(now()).toISOString(),
    platform,
    home, tempRoot, workspace, config,
    resources: rows,
    totals: {
      resources: top.length,
      bytes: top.reduce((sum, row) => sum + row.bytes, 0),
      files: top.reduce((sum, row) => sum + row.files, 0),
      count: top.reduce((sum, row) => sum + row.count, 0),
      reclaimableBytes: top.reduce((sum, row) => sum + row.reclaimableBytes, 0),
      byCategory,
    },
    notes: [
      'read-only: disk status creates, deletes and renames nothing',
      'nested rows (R3, R4, R11) are counted inside their parent and excluded from totals',
      'host-owned R7 is reported only; this plugin never cleans another provider',
      'retention keys are a validated contract only; this release does not evict anything',
    ],
```

</details>

**依据 2 · 源码核查**：[src/disk/measure.ts:120-135](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/src/disk/measure.ts#L120-L135)

截断是明确的试验状态

<details>
<summary>查看原文（16行）</summary>

```text
  let visited = 0
  let oldest = info.mtimeMs
  const walk = (directory: string, depth: number): boolean => {
    let entries: fs.Dirent[]
    try {
      entries = fs.readdirSync(directory, { withFileTypes: true })
    } catch (error) {
      noteSkip(result, { path: directory, reason: 'unreadable', code: errorCode(error) }, skipLimit)
      return true
    }
    for (const entry of entries.sort((left, right) => (left.name < right.name ? -1 : left.name > right.name ? 1 : 0))) {
      if (visited >= maxEntries) {
        if (!result.truncated) noteSkip(result, { path: directory, reason: 'entry-budget', code: null }, skipLimit)
        result.truncated = true
        return false
      }
```

</details>

#### 缺口

- 缺实际管理员复核对照与工具权限证明
  **影响**：现有材料支持观察而非扩大启用
  **进一步探讨**：使用合成的本地占用目录验证读数和权限，维持默认停用采集

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

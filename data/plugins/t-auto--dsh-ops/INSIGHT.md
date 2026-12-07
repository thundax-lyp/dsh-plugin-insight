# dsh-ops

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[1caf4df](https://github.com/T-Auto/dsh-ops/tree/1caf4df2ab9d9afb6a67ff69c59770a60665ad21)

<!-- BEGIN META -->
[![GitHub ★ 6,153](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C153&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/T-Auto/dsh-ops) [![npm 30d 207,129](https://img.shields.io/static/v1?label=npm+30d&message=207%2C129&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ops) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ops)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供本机文件工具、可配置的工具模式和 PTC 预设，并提供作用域诊断与磁盘资源盘点。

> **亮点**：在各内建模式提供作用域内只读诊断，并将磁盘归属、跳过和父子统计整理为一致的状态输出。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：宿主服务不可用、预算截断和所有者范围都会收窄解释。状态输出足以指导下一步检查，执行和回收还要分别验证。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 管理员怎样区分已配、可见和能执行？](#detail-section-11)
  - [Q02 · 新预设注册和宿主根行生命周期如何划分？](#detail-section-12)
  - [Q03 · 磁盘状态的字节与可回收值如何解读？](#detail-section-13)
  - [Q04 · 谁适合做只读试用，何时退回宿主？](#detail-section-14)
  - [Q05 · 按资源归属显示缺口能否降低管理员误报？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：管理 DSH profile 的人员可先用本机只读状态查看工具可见性和磁盘资源归属。[Q01](#research-q01)

原生列表和配置能看模块与工具，文件管理器能查逻辑大小。附加价值在同一报告辨认实际作用域、路径归属、缺失与不重复累计。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工具作用域诊断 | 查看模式、服务与预期工具差异 | 依赖宿主 scope；表面可见不等同实际执行权限 |
| 磁盘资源盘点 | 识别本机路径归属和父子累计 | 报告可截断或跳过；命令不进行清理 |
| OPS PTC 预设登记 | 在匹配宿主中提供可选预设 | 缺注册器或片段时不可用；更改默认需独立动作 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配 DSH 与平台制品 | 宿主必需 | 装配工具和模式 | 校核声明、运行版本和服务状态 |
| 本地目录读权限 | 盘点必需 | 统计已知范围 | 跳过并区分缺省值 |
| 宿主预设注册与组件服务 | 相应操作才需 | 登记 OPS 预设 | 只诊断其他入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员打开隔离的本机 profile | 核对版本和配置归属 |
| 核对 | 管理员读工具和临时目录状态 | 明确工具实际存在、路径和覆盖 |
| 复查 | 管理员对照原生工具列表及文件管理器 | 不完整时保留现有设置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 版本和平台制品占用未知 | 核对宿主和来源 | 安装时间未测 |
| 持续 | 扫描和缓存可能占资源 | 解释预算和不完整样本 | 速度收益未知 |
| 失败恢复 | 额外维护资源未知 | 核对配置和原预设 | 不对未知归属项清理 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 工具诊断 | 按作用域给出缺失服务和运行条件 | 实际宿主的表现 |
| 磁盘归属 | 父子统计、跳过与截断明确 | 真实目录覆盖与准确率 |
| 预设装配 | 单行装配，注册和默认选择可区分 | 平台执行或吞吐收益 |

> **思考**：宿主服务不可用、预算截断和所有者范围都会收窄解释。状态输出足以指导下一步检查，执行和回收还要分别验证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在各内建模式提供作用域内只读诊断，并将磁盘归属、跳过和父子统计整理为一致的状态输出。[Q01](#research-q01) [Q03](#research-q03)

诊断拥有作用域并按激活清理，磁盘统计复用父桶并保留未覆盖原因，预设加载失败仅对该预设降级。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

宿主服务不可用、预算截断和所有者范围都会收窄解释。状态输出足以指导下一步检查，执行和回收还要分别验证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在你维护的隔离 profile 检查一份工具模式和一个临时目录。结果若不完整，先保留原配置，再用宿主和文件管理器核对；避免依据状态就启动执行或清理。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主、预设、读状态和磁盘统计边界。未验证真实兼容、工具执行、效率和各平台制品。

- 已检查：作者 README、包清单、源码路径 src/index.ts、src/integration/diagnostics.ts、src/adapter/dsh/host-floor.ts、src/presets/ops-ptc/register.ts、src/cli/disk.ts、src/disk/measure.ts、src/disk/status.ts、src/components/panel/index.ts、package.json、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对根装配、作用域诊断、预设生命周期、只读磁盘范围及采集开关。未运行原生 worker、执行工具、访问其他主机或验证平台制品。
- 下一步：用隔离目录、符号链接与不可读项核对逻辑大小及覆盖误报，再用受控 profile 对照工具状态和原默认回退。[Q04](#research-q04) [Q05](#research-q05)

**分析版本**

- **仓库**：[T-Auto/dsh-ops](https://github.com/T-Auto/dsh-ops)
- **版本号**：0.5.7（[固定提交 1caf4df](https://github.com/T-Auto/dsh-ops/tree/1caf4df2ab9d9afb6a67ff69c59770a60665ad21)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

试验将截断、父子累计和所有者与每项资源并排显示，检查能否减少重复累计及误判可回收。尚未验证。[Q05](#research-q05)

用隔离目录、符号链接与不可读项核对逻辑大小及覆盖误报，再用受控 profile 对照工具状态和原默认回退。[Q04](#research-q04) [Q05](#research-q05)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 149 | 19469 | — | — | 294426 |
| .mjs | source | 73 | 17388 | 12227 | 4283 | — |
| .mjs | example | 11 | 1815 | 1167 | 544 | — |
| .ts | source | 264 | 25714 | 18925 | 5779 | — |
| .tsx | source | 5 | 780 | 632 | 130 | — |
| .mjs | test | 327 | 53597 | 45912 | 5100 | — |
| .md | example | 1 | 19 | — | — | 100 |
| .mts | test | 1 | 15 | 11 | 4 | — |
| .ts | test | 10 | 467 | 362 | 89 | — |

</details>

**活跃度**

[![Issue 未关闭 52](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=52&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 167](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=167&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 174](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=174&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 管理员怎样分别核对工具作用域、预设装配和磁盘资源归属，识别可用与尚未验证的边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 管理员怎样区分已配、可见和能执行？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

面向管理多个 DSH profile 的管理员，代表性任务是理解当前 Agent 为什么没有出现预期工具，并知道下一步是查宿主服务、二进制还是运行模式。人工看 profile 配置能知道意图，但不能反映当前 Agent scope；运行一项工具则可能制造需要清理的结果。包将诊断接到作用域内，列示当前可见工具和缺失宿主服务等原因，根入口向内建模式同样装配诊断。注册及执行均核对当前 Agent 和作用域的归属；若诊断本身不能挂载，应回到宿主日志和配置排查。诊断的合格结果是区分实际可见、预计但缺失和无法得知原因，它不能证明任意执行权限或生产环境实际能运行。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:65-78](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/index.ts#L65-L78)

内建模式也装配命名诊断。

<details>
<summary>查看原文（14行）</summary>

```text
    for (const mode of MODE_IDS) {
      const state = config[mode]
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
      } })
```

</details>

**依据 2 · 源码核查**：[src/integration/diagnostics.ts:44-62](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/integration/diagnostics.ts#L44-L62)

有宿主服务、worker 和执行形态的分项状态。

<details>
<summary>查看原文（19行）</summary>

```text
  if (selected && config?.enabled !== false) {
    for (const service of ['tools', 'systemPrompt']) if (!ctx.get(service as 'tools')) issue('HOST_SERVICE_UNAVAILABLE', `Required host service ${service} is unavailable; enable it and reload the component.`)
    const builtins = Boolean(config ? config.files || config.presentation === 'native' && (config.native.allowedTools.length || config.native.alwaysLoaded.length)
      : mode && enabledModes(ctx).has(mode) && mode !== 'minimal')
    if (builtins) {
      try { resolveWorker(config?.core ?? enabledModes(ctx).get(mode!)!) }
      catch { issue('RUNTIME_UNAVAILABLE', 'Native worker resolution failed. Check binaryPath and the packaged runtime; official alternatives remain available.') }
    }
    if (builtins || config?.shell) for (const service of ['sandboxPolicy', 'subprocess']) if (!ctx.get(service as 'tools')) issue('HOST_SERVICE_UNAVAILABLE', `Execution service ${service} is unavailable; enable it and reload.`)
    if (config?.shell) {
      const shell = resolveShells(config.core)
      if (!shell.bash.available) issue('SHELL_UNAVAILABLE', 'Bash is unavailable. Check bashPath or provision the managed Bash payload.')
    }
    if (config) try {
      const assembly = await inspectPresentation(ctx.get('systemPrompt')!, agent)
      const ptc = assembly.tools.length === 1 && assembly.tools[0]?.name === 'run_code'
        && assembly.sections.some(section => section.name === 'tools:ptc-only' && section.text.trim())
      if (config.presentation === 'ptc' && (!ptc || !ctx.get('ptcRuntime'))) issue('PRESENTATION_MISMATCH', 'PTC requires an available runtime and authoritative run_code-only presentation; a preset name or recommendation is insufficient.')
      if (config.presentation === 'native' && ptc) issue('PRESENTATION_MISMATCH', 'Native tools are withdrawn in PTC-only presentation. Choose the typed PTC integration or restore Native presentation.')
```

</details>

**依据 3 · 源码核查**：[src/integration/diagnostics.ts:68-81](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/integration/diagnostics.ts#L68-L81)

区分预期可见与实际列表，缺失不推断为权限拒绝。

<details>
<summary>查看原文（14行）</summary>

```text
      // on-demand tier — is never a gap, while a genuinely missing first-round
      // name still is. Native expectations keep the resolved row contract.
      const ptc = config.presentation === 'ptc' && config.files
        ? disclosurePlan(config.ptc, config.residentTools, config.discovery) : undefined
      const expected = [
        ...(config.files && config.residentTools && !ptc ? config.residentNames : []),
        ...(ptc ? [...ptc.firstRound, ...(ptc.loader ? ['load_sdk' as const] : [])] : []),
        ...(config.shell ? ['bash'] : []),
        ...(config.presentation === 'native' && config.native.enabled ? ['discover_tools'] : []),
        ...(config.presentation === 'native' ? config.native.alwaysLoaded : []),
      ].map(publicToolName)
      const missing = expected.filter(name => !names.includes(name))
      if (missing.length) issue('PUBLICATION_UNAVAILABLE', `Configured tools are not visible in this scope: ${missing.join(', ')}. Check component lifecycle and host registration errors; this is not proof of permission denial.`)
    }
```

</details>

**依据 4 · 源码核查**：[src/integration/diagnostics.ts:98-124](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/integration/diagnostics.ts#L98-L124)

作用域注册及只读执行的再次核对。

<details>
<summary>查看原文（27行）</summary>

```text
export function mountDiagnostics(root: Context, gate: PublicationGate): void {
  root.inject(['tools'], async ctx => {
    const entries = new Map<Agent, { fiber: { dispose(): Promise<void> }; dispose?: () => void }>()
    let stopped = false
    const ownership = await ownScopes(ctx, 'diagnostics', () => { void reconcile() }, gate.allows)
    const reconcile = async () => {
      if (stopped) return
      for (const [agent, entry] of entries) if (!gate.allows(agent) || !ownership.owns(agent)) {
        entries.delete(agent); entry.dispose?.(); await entry.fiber.dispose()
      }
      for (const agent of ctx.get('agents')?.list?.() ?? []) await attach(agent)
    }
    const attach = async (agent: Agent) => {
      if (stopped || entries.has(agent) || !gate.allows(agent) || !ownership.owns(agent)) return
      const fiber = agent.ctx.plugin({ inject: ['tools'], apply(scoped) {
        const dispose = publicationRegistration(scoped, () => scoped.tools.register({ name: publicToolName('status'), description: 'Read current OPS scope publication diagnostics; performs no tool action or activation.',
          parameters: { type: 'object', properties: {}, additionalProperties: false },
          output: { schema: { type: 'object' }, render: (_args, value) => [{ type: 'text', text: JSON.stringify(value) }] },
          execute: async (_args, exec) => {
            if (stopped || exec.agent !== agent || !entries.has(agent) || !gate.allows(agent) || !ownership.owns(agent)) return { status: 'rejected', error: { code: 'POLICY_DENIED' } }
            return diagnose(ctx, agent)
          } }))
        const entry = entries.get(agent); if (entry) entry.dispose = dispose
      } })
      entries.set(agent, { fiber }); await fiber
    }
    ctx.on('agent/created', async ({ agent }) => { await attach(agent); return undefined })
```

</details>

#### 缺口

- 没有真实宿主的工具可见性和实际依赖状态对照。
  **影响**：不能把诊断结果当作操作授权或运行通过。
  **进一步探讨**：在自己的隔离 profile 使用只读状态对照宿主工具列表与启用项。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新预设注册和宿主根行生命周期如何划分？

**研究主题**：功能与机制、依赖、兼容与流程

#### 完整回答

同一 Cordis 行先解析配置并检查宿主版本，再挂载共享设置、内置模式与按需要启用的模块。版本检查只在版本可识别且低于下限时拒载；未知放行属于容错，不验证整段 semver 兼容范围。预设另由 agentPresets 注入异步加载官方解析器及片段，注册前剔除非该紧凑预设所需条目并要求 PTC executor。缺解析器、片段无定义或出现解析错误，会保留本组件主线而让该预设不可用。注册同一个激活只做一次，若注册返回时作用域已释放则解除注册。主动把该预设设为新会话默认及设置回读属于另一个操作；禁用行时若默认仍指向即将移除的预设才尝试恢复宿主默认。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:33-64](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/index.ts#L33-L64)

宿主边界与常规装配、独立运行设置。

<details>
<summary>查看原文（32行）</summary>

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
  // The retention sweep is process-wide (it scans the temp directory once per start-up and once
  // per shutdown), so its validated budget is installed here instead of inside each consumer.
  const retention = config.resultCache
  configureResultCacheGc(retention.enabled ? retention.config : undefined)
  root.effect(() => () => configureResultCacheGc(undefined), 'dsh-ops: result cache retention')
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
```

</details>

**依据 2 · 源码核查**：[src/adapter/dsh/host-floor.ts:89-96](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/adapter/dsh/host-floor.ts#L89-L96)

只比较明确低版本，未知不阻塞。

```text
export async function assertHostFloor(ctx: Context): Promise<void> {
  const floor = declaredHostFloor()
  if (floor === undefined) return
  const { runtimeVersion: version } = await runtimeVersion(ctx)
  if (version === 'unknown') return
  if (versionBelowFloor(version, floor)) {
    throw new Error(`This dsh-ops build requires DSH ${floor} or newer (package.json engines.dsh); the running host reports ${version}. Upgrade the host runtime instead of reloading this plugin: an older host loads it halfway at best, showing TypeError scope errors backstage and EXECUTOR_UNAVAILABLE in front.`)
  }
```

**依据 3 · 源码核查**：[src/presets/ops-ptc/register.ts:441-457](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/presets/ops-ptc/register.ts#L441-L457)

预设文件缺失和解析失败降级。

<details>
<summary>查看原文（17行）</summary>

```text
export async function readOpsPtcDefinition(options: RegistrationOptions, root: Context): Promise<PresetDefinition | undefined> {
  try {
    const load = options.load ?? await hostLoader(options)
    if (load === undefined) {
      warn(options, root, `dsh-ops: cannot resolve ${APP_BOOT} from this plugin or the running host; the ops-ptc preset stays unavailable.`)
      return undefined
    }
    const definition = definitionFromPatches(load(BIN_NAME, options.file ?? FRAGMENT_FILE))
    if (definition === undefined) {
      warn(options, root, `dsh-ops: preset fragment ${options.file ?? FRAGMENT_FILE} declares no ops-ptc preset; the preset stays unavailable.`)
      return undefined
    }
    return definition
  } catch (error) {
    warn(options, root, `dsh-ops: cannot read the ops-ptc preset fragment: ${errorText(error)}; the preset stays unavailable.`)
    return undefined
  }
```

</details>

**依据 4 · 源码核查**：[src/presets/ops-ptc/register.ts:479-502](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/presets/ops-ptc/register.ts#L479-L502)

注入去重与默认预设租约的生命周期。

<details>
<summary>查看原文（24行）</summary>

```text
  root.inject(['agentPresets'], ctx => {
    const registry = service<PresetRegistry>(ctx, 'agentPresets')
    if (registry === undefined || typeof registry.register !== 'function') return
    // One registration per injection: the same activation cannot register twice,
    // while a remount injects a fresh child and registers again.
    const activation: object = ctx.fiber ?? ctx
    if (registered.has(activation)) return
    registered.add(activation)
    const slot: Slot = { disposed: false }
    ctx.effect(() => () => {
      slot.disposed = true
      if (live.ctx === ctx) { live.ctx = undefined; live.registry = undefined }
      releaseRegistration(ctx, slot, options)
    }, 'dsh-ops: ops-ptc preset')
    void activate(ctx, registry, slot, options, live, served).catch(error => {
      warn(options, ctx, `dsh-ops: cannot register the ops-ptc agent preset: ${errorText(error)}; the preset stays unavailable.`)
    })
  })
  // The lease below is the row's own lifetime: the Loader reuses a row's fiber
  // across a config remount, so a remount never fires it. It fires when the row
  // is disabled or unloaded — the one moment the profile can be left naming a
  // preset that no longer exists (#928).
  root.effect(() => () => { void restoreLeftoverDefault(served, options) }, 'dsh-ops: ops-ptc preset default lease')
  return { applyDefault: () => applyDefaultPreset(live, options) }
```

</details>

**依据 5 · 源码核查**：[src/presets/ops-ptc/register.ts:515-529](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/presets/ops-ptc/register.ts#L515-L529)

注册要求执行器，释放时撤销成功登记。

<details>
<summary>查看原文（15行）</summary>

```text
  const definition = await readOpsPtcDefinition(options, ctx)
  if (definition === undefined || slot.disposed) return
  // The compact OPS PTC preset keeps only agent identity, instructions, time
  // context and the PTC executor; the JSON directory is the whole tool surface.
  const keep = new Set(['persona', 'agent-instructions', 'time-context', 'tool-executor-ptc'])
  const plugins = definition.plugins.filter(plugin => keep.has(plugin.id ?? ''))
  if (!plugins.some(plugin => plugin.id === 'tool-executor-ptc')) throw new Error('PTC executor is missing')
  // A failed registration leaves the default preset exactly as it was: this row
  // never points new sessions at a preset it could not register.
  const release = await registry.register({ ...definition, plugins })
  if (slot.disposed) {
    await release()
    return
  }
  slot.release = release
```

</details>

**依据 6 · 源码核查**：[src/presets/ops-ptc/register.ts:218-233](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/presets/ops-ptc/register.ts#L218-L233)

显式更新默认与读回结果。

<details>
<summary>查看原文（16行）</summary>

```text
async function applyDefaultPreset(live: LiveRegistration, options: RegistrationOptions): Promise<PresetDefaultAction> {
  const { ctx, registry } = live
  if (ctx === undefined || registry === undefined) {
    return { status: 'unavailable',
      message: 'the OPS (PTC) preset is not registered right now (the dsh-ops row is disabled or still starting), so the default preset was not changed' }
  }
  const before = currentDefault(registry)
  if (before === PRESET_ID) return { status: 'no-update', message: 'new sessions already default to OPS (PTC)', defaultPreset: before }
  const failure = await writeSelectedDefault(ctx, PRESET_ID)
  if (failure !== undefined) {
    warn(options, ctx, `dsh-ops: ${failure}.`)
    return { status: 'failed', message: failure }
  }
  const after = currentDefault(registry)
  if (after !== PRESET_ID) return { status: 'failed', message: `the host did not keep the new default (it reports ${after ?? 'no default'})` }
  return { status: 'applied', message: 'new sessions now default to OPS (PTC)', defaultPreset: after }
```

</details>

**依据 7 · 源码核查**：[src/presets/ops-ptc/register.ts:275-293](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/presets/ops-ptc/register.ts#L275-L293)

退出时仅处理指向自身的默认项。

<details>
<summary>查看原文（19行）</summary>

```text
 * remediation instead of guessing.
 * @param served - the last registration this row served.
 * @param options - test seams; production passes none.
 */
async function restoreLeftoverDefault(served: LiveRegistration, options: RegistrationOptions): Promise<void> {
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

- 未执行目标 profile 装配、旧宿主拒载或设为默认后的退出。
  **影响**：只能确认预设注册和默认更新各自的源码条件，不能推断实际 PTC 执行。
  **进一步探讨**：用测试 profile 分别记录注册、禁用以及原默认仍可用的结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 磁盘状态的字节与可回收值如何解读？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

CLI 磁盘状态解析配置后只生成状态报告。遍历明确目标时按 lstat 的文件大小计入字节，跳过符号链接、不可读项及预算不足的范围；这是逻辑字节读数而非实际占用块或整盘总量。资源父分类只扫描一次，子分类从桶读取，累加只取顶层以避免叠加。只有特定受管缓存提供可回收证据，其他资源的本次可回收值不能理解为无占用。根入口内结果缓存保留设置和面板采集另有生命周期；采集关闭提前返回，开启才监听会话事件，不能以只读状态命令推断后两条路径也不会写状态。旧快照的测量代码与本轮相同；新版本的预设注册变化不影响这套计量口径。

#### 证据与依据

**依据 1 · 源码核查**：[src/cli/disk.ts:29-54](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/cli/disk.ts#L29-L54)

该入口不接受其他动作，只读查询与渲染。

<details>
<summary>查看原文（26行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[src/disk/measure.ts:127-168](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/disk/measure.ts#L127-L168)

明确预算、软链、不可读项及逻辑字节口径。

<details>
<summary>查看原文（42行）</summary>

```text
      noteSkip(result, { path: directory, reason: 'unreadable', code: errorCode(error) }, skipLimit)
      return true
    }
    for (const entry of entries.sort((left, right) => (left.name < right.name ? -1 : left.name > right.name ? 1 : 0))) {
      if (visited >= maxEntries) {
        if (!result.truncated) noteSkip(result, { path: directory, reason: 'entry-budget', code: null }, skipLimit)
        result.truncated = true
        return false
      }
      visited += 1
      const child = path.join(directory, entry.name)
      if (!insideRoot(child, resolved)) {
        noteSkip(result, { path: child, reason: 'out-of-root', code: null }, skipLimit)
        continue
      }
      let childInfo
      try {
        childInfo = fs.lstatSync(child)
      } catch (error) {
        noteSkip(result, { path: child, reason: 'unreadable', code: errorCode(error) }, skipLimit)
        continue
      }
      if (childInfo.isSymbolicLink()) {
        noteSkip(result, { path: child, reason: 'symlink', code: null }, skipLimit)
        continue
      }
      if (childInfo.isFile()) {
        result.bytes += childInfo.size
        result.files += 1
        if (childInfo.mtimeMs < oldest) oldest = childInfo.mtimeMs
        continue
      }
      if (!childInfo.isDirectory()) {
        noteSkip(result, { path: child, reason: 'unreadable', code: null }, skipLimit)
        continue
      }
      if (childInfo.mtimeMs < oldest) oldest = childInfo.mtimeMs
      if (depth >= maxDepth) {
        noteSkip(result, { path: child, reason: 'depth-budget', code: null }, skipLimit)
        continue
      }
      if (!walk(child, depth + 1)) return false
```

</details>

**依据 3 · 源码核查**：[src/disk/status.ts:146-191](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/disk/status.ts#L146-L191)

子桶、跳过信息、顶层总量和单类回收证据。

<details>
<summary>查看原文（46行）</summary>

```text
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
```

</details>

**依据 4 · 源码核查**：[src/index.ts:50-54](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/index.ts#L50-L54)

结果缓存回收预算是独立于盘点的宿主设置。

```text
  // The retention sweep is process-wide (it scans the temp directory once per start-up and once
  // per shutdown), so its validated budget is installed here instead of inside each consumer.
  const retention = config.resultCache
  configureResultCacheGc(retention.enabled ? retention.config : undefined)
  root.effect(() => () => configureResultCacheGc(undefined), 'dsh-ops: result cache retention')
```

**依据 5 · 源码核查**：[src/components/panel/index.ts:22-36](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/components/panel/index.ts#L22-L36)

面板采集仅在启用时订阅并可停止。

<details>
<summary>查看原文（15行）</summary>

```text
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

#### 缺口

- 未实际核对目标平台中的目录归属及不可读样本。
  **影响**：真实机器上的不完整汇总不能作为清理凭据。
  **进一步探讨**：用隔离目录中已知文件尺寸、软链和不可读项，与状态输出人工清单对照。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 谁适合做只读试用，何时退回宿主？

**研究主题**：效果与总成本、采用判断

#### 完整回答

已经在维护 DSH profile 的开发者或管理员，可以用隔离环境核对一份模式配置和一份已知大小的临时目录。先确认实际宿主版本，再看工具作用域诊断与磁盘报告是否能解释权限缺失、资源父子关系及截断。若当前宿主不符合支持线、无法说明目录归属或报告不完整，就保留原 profile 并以原生列表和文件管理器核对。初始成本是环境、包与平台制品核对；持续成本是受限文件扫描、排查日志以及可能的缓存占用；恢复成本取决于是否曾独立启用采集、切换默认或引入额外制品。试用阶段始终保留原预设，不因说明中的 token 收益而启用其他执行能力。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:272-280](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/package.json#L272-L280)

包声明的实际 DSH 支持范围。

```text
    "react": "18.3.1",
    "react-dom": "18.3.1",
    "typescript": "6.0.3",
    "yaml": "^2.9.1"
  },
  "engines": {
    "node": "^22.19 || >=24",
    "dsh": ">=0.2.2-rc.1 <0.2.3-0 || 0.2.3-alpha.2"
  }
```

**依据 2 · 作者声明**：[README.md:23-31](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/README.md#L23-L31)

作者描述平台工具和效率目标，不能代替同条件运行。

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

**依据 3 · 作者声明**：[README.md:95-109](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/README.md#L95-L109)

作者区分 profile 状态、平台制品和可选只读侧栏。

<details>
<summary>查看原文（15行）</summary>

````text
npx --yes dsh-ops@latest status --profile desktop
npx --yes dsh-ops@latest uninstall --profile desktop
```

把 `desktop` 换成 `web` 或 `tui` 即可。也可在市场卸载，或执行官方 `dsh plugin --profile ... remove dsh-ops`。随包二进制由 profile 的包管理器管理；显式 provision 的副本不会随 npm 卸载，先查看 `dsh-ops bash-runtime status`，再用 `dsh-ops bash-runtime remove --dry-run` 预览、`remove --yes` 确认。不要误删系统 shell、其它 profile 或共享缓存。详见[二进制位置与更新清理](docs/升级与卸载.md#二进制位置与更新清理)。

旧版显式 provision 的 `<DSH_HOME>/dsh-ops/` 文件（provision 的 shell，以及早期版本可 provision 的 FastCtx 运行时）需单独清理：`npx --yes dsh-ops@latest uninstall --yes`。已移除的后台组件留下的 `~/.fastctx/` 状态默认不删；需要时显式加 `--purge-fastctx`。

组件 bundle 只插入一个 `dsh-ops` 行：其中按预设配置常驻、动态加载、Bash、文件替换与宿主 PowerShell 隐藏，并可通过 `presets` 显式接入自定义消费者。内置与外部预设共用装配流程。旧 `mode-*`、`discovery`、`compat`、`panel`、`tui` 及更早的 `shell`、`file`、`ptc`、`hide-official` 行覆盖须迁入单行；兼容开关已移除，改用各项隐藏开关。见[配置参考](docs/配置参考.md)。

原 `dsh-ops/background` 组件（FastCtx 后台任务）已移除。仍保留该行的 profile 照常加载：该行不发布任何工具，只记录一条警告，可直接删除。

## 可选 OPS 只读侧栏

在 dsh-TUI 中启用 `dsh-ops/tui` 行并重启，即可添加 OPS 侧栏；不抢焦点，不执行额外工具调用。没有 `tuiPanels` 的宿主仅让该可选行等待，不影响其它组件。见 [侧栏说明](docs/tui-panel.zh.md)。 聚焦后可用 `f` 筛选、`n`/`p` 本地翻页、`a` 确认跨会话提醒；只浏览有界保留元数据，不拉取结果分页。
````

</details>

**依据 4 · 源码核查**：[src/disk/status.ts:194-199](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/disk/status.ts#L194-L199)

只读报告和宿主管理资源边界。

```text
    notes: [
      'read-only: disk status creates, deletes and renames nothing',
      'nested rows (R3, R4, R11) are counted inside their parent and excluded from totals',
      'host-owned R7 is reported only; this plugin never cleans another provider',
      'retention keys are a validated contract only; this release does not evict anything',
    ],
```

#### 缺口

- 未运行真实宿主、平台 worker 或包发布物，没有扫描时长和维护收益数据。
  **影响**：不支持生产安装建议，也不能采信未经复测的模型成本收益。
  **进一步探讨**：以相同目录与配置分别记录手工核对和诊断所需的时间、遗漏及实际验证结果。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 按资源归属显示缺口能否降低管理员误报？

**研究主题**：新假设与验证

#### 完整回答

可试验为每个资源组归一显示所有者、逻辑字节口径、预算截断或跳过样本，以及它在父类总量中的计入关系。现有状态已保留分类、跳过和父子累加，假设增量是让同一判断依据在需要作决定的资源旁可读。用安全合成目录比较现有报告和改版，记录内嵌桶重复累计、把截断当完整和误判可回收的次数，并计时。若错误率没有下降或判读变慢并超过节省的复核时间，设计不成立。未实施该界面及对照。

#### 证据与依据

**依据 1 · 源码核查**：[src/disk/status.ts:165-192](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/disk/status.ts#L165-L192)

报告具备可用于对照的归属和嵌套统计字段。

<details>
<summary>查看原文（28行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[src/disk/measure.ts:127-156](https://github.com/T-Auto/dsh-ops/blob/1caf4df2ab9d9afb6a67ff69c59770a60665ad21/src/disk/measure.ts#L127-L156)

已存在可复现的遍历缺口分类。

<details>
<summary>查看原文（30行）</summary>

```text
      noteSkip(result, { path: directory, reason: 'unreadable', code: errorCode(error) }, skipLimit)
      return true
    }
    for (const entry of entries.sort((left, right) => (left.name < right.name ? -1 : left.name > right.name ? 1 : 0))) {
      if (visited >= maxEntries) {
        if (!result.truncated) noteSkip(result, { path: directory, reason: 'entry-budget', code: null }, skipLimit)
        result.truncated = true
        return false
      }
      visited += 1
      const child = path.join(directory, entry.name)
      if (!insideRoot(child, resolved)) {
        noteSkip(result, { path: child, reason: 'out-of-root', code: null }, skipLimit)
        continue
      }
      let childInfo
      try {
        childInfo = fs.lstatSync(child)
      } catch (error) {
        noteSkip(result, { path: child, reason: 'unreadable', code: errorCode(error) }, skipLimit)
        continue
      }
      if (childInfo.isSymbolicLink()) {
        noteSkip(result, { path: child, reason: 'symlink', code: null }, skipLimit)
        continue
      }
      if (childInfo.isFile()) {
        result.bytes += childInfo.size
        result.files += 1
        if (childInfo.mtimeMs < oldest) oldest = childInfo.mtimeMs
```

</details>

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

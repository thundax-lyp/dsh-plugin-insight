# dsh-ops

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[cf918fd](https://github.com/T-Auto/dsh-ops/tree/cf918fdebcc257ce77e09c0170d4c78740a92540)

<!-- BEGIN META -->
[![GitHub ★ 6,510](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=6%2C510&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/T-Auto/dsh-ops) [![npm 30d 148,476](https://img.shields.io/static/v1?label=npm+30d&message=148%2C476&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ops) [![最新发布 2026-12-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ops)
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

- 已检查：作者 README、包清单、源码路径 src/index.ts、src/integration/diagnostics.ts、package.json、cordis.patch.yml、tsconfig.json、scripts/lib/build/client.mjs、src/client/index.tsx、src/adapter/dsh/host-floor.ts、src/presets/ops-ptc/register.ts、src/cli/disk.ts、src/disk/measure.ts、src/disk/status.ts、src/components/panel/index.ts、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对根装配、作用域诊断、预设生命周期、只读磁盘范围及采集开关。未运行原生 worker、执行工具、访问其他主机或验证平台制品。
- 下一步：用隔离目录、符号链接与不可读项核对逻辑大小及覆盖误报，再用受控 profile 对照工具状态和原默认回退。[Q04](#research-q04) [Q05](#research-q05)

**分析版本**

- **仓库**：[T-Auto/dsh-ops](https://github.com/T-Auto/dsh-ops)
- **版本号**：0.5.11（[固定提交 cf918fd](https://github.com/T-Auto/dsh-ops/tree/cf918fdebcc257ce77e09c0170d4c78740a92540)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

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
| .md | source | 209 | 33247 | — | — | 540708 |
| .mjs | source | 74 | 17496 | 12324 | 4293 | — |
| .mjs | example | 11 | 1831 | 1180 | 547 | — |
| .ts | source | 280 | 30025 | 21928 | 6940 | — |
| .tsx | source | 10 | 1411 | 1165 | 208 | — |
| .mjs | test | 352 | 62121 | 52882 | 6282 | — |
| .md | test | 1 | 121 | — | — | 1415 |
| .md | example | 1 | 19 | — | — | 100 |
| .mts | test | 1 | 15 | 11 | 4 | — |
| .ts | test | 10 | 467 | 362 | 89 | — |

</details>

**活跃度**

[![Issue 未关闭 85](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=85&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 195](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=195&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 139](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=139&color=737b86&logo=github)](https://github.com/T-Auto/dsh-ops/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 管理员怎样分别核对工具作用域、预设装配和磁盘资源归属，识别可用与尚未验证的边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 管理员怎样区分已配、可见和能执行？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

面向管理多个 DSH profile 的管理员，代表性任务是理解当前 Agent 为什么没有出现预期工具，并知道下一步是查宿主服务、二进制还是运行模式。人工看 profile 配置能知道意图，但不能反映当前 Agent scope；运行一项工具则可能制造需要清理的结果。包将诊断接到作用域内，列示当前可见工具和缺失宿主服务等原因，根入口向内建模式同样装配诊断。注册及执行均核对当前 Agent 和作用域的归属；若诊断本身不能挂载，应回到宿主日志和配置排查。诊断的合格结果是区分实际可见、预计但缺失和无法得知原因，它不能证明任意执行权限或生产环境实际能运行。 有注册表的宿主从当前工具步骤快照取定义，兼容路径会解析并释放工具集。外部能力已存在也可能只是待选。祖先已覆盖时不重复申请诊断租约，异步取得后若已失去归属则释放。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:72-87](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/index.ts#L72-L87)

为各模式接入诊断。

<details>
<summary>查看原文（16行）</summary>

```text
    await host.plugin({ name: 'dsh-ops/runtime-settings',
      apply: (ctx: Context) => mountRuntimeSettings(ctx, { owner: root, config: () => rawConfig, applyDefaultPreset: () => preset.applyDefault() }) })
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

**依据 2 · 源码核查**：[src/integration/diagnostics.ts:39-64](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/integration/diagnostics.ts#L39-L64)

依据当前工具快照或旧接口取得定义并释放。

<details>
<summary>查看原文（26行）</summary>

```text
    const tools = getTools(ctx)
    if (!tools) throw new Error('Host tools service is unavailable')
    if (isAlpha3Tools(tools)) {
      // Admission on a registry host is the root's entry list for this scope — the
      // exact set `ToolStep.capture()` hands a model step — not the registered view:
      // a conditional registration (a replacement shadow, an unselected discovery
      // capability) is registered while unadmitted, and reading the registered view
      // here reported it as `active` in a scope that cannot call it.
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
    }
  } catch (error) { issue('ADMISSION_UNAVAILABLE', `Tool admission failed: ${String(error)}`) }
```

</details>

**依据 3 · 源码核查**：[src/integration/diagnostics.ts:65-81](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/integration/diagnostics.ts#L65-L81)

检查服务和本机制品。

<details>
<summary>查看原文（17行）</summary>

```text
  if (selected && config?.enabled !== false) {
    for (const service of ['tools', 'systemPrompt']) if (!ctx.get(service as 'tools')) issue('HOST_SERVICE_UNAVAILABLE', `Required host service ${service} is unavailable; enable it and reload the component.`)
    const builtins = Boolean(config ? config.files || config.presentation === 'native' && (config.native.allowedTools.length || config.native.alwaysLoaded.length)
      : mode && enabledModes(ctx).has(mode) && mode !== 'minimal')
    if (builtins) {
      try { resolveWorker(config?.core ?? enabledModes(ctx).get(mode!)!) }
      catch (error) {
        const reason = String((error as Error)?.message ?? error).replace(/\s*\n\s*/gu, ' ')
        issue('RUNTIME_UNAVAILABLE', `Native worker resolution failed: ${reason} Check binaryPath and the packaged runtime; official alternatives remain available.`)
      }
    }
    if (builtins || config?.shell) for (const service of ['sandboxPolicy', 'subprocess']) if (!ctx.get(service as 'tools')) issue('HOST_SERVICE_UNAVAILABLE', `Execution service ${service} is unavailable; enable it and reload.`)
    if (config?.shell) {
      const shell = resolveShells(config.core)
      if (!shell.bash.available) issue('SHELL_UNAVAILABLE', 'Bash is unavailable. Check bashPath or provision the managed Bash payload.')
    }
    if (config) try {
```

</details>

**依据 4 · 源码核查**：[src/integration/diagnostics.ts:101-119](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/integration/diagnostics.ts#L101-L119)

分别计算可见和外部能力状态。

<details>
<summary>查看原文（19行）</summary>

```text
        ...(config.presentation === 'native' ? config.native.alwaysLoaded : []),
      ].map(publicToolName)
      const missing = expected.filter(name => !names.includes(name))
      if (missing.length) issue('PUBLICATION_UNAVAILABLE', `Configured tools are not visible in this scope: ${missing.join(', ')}. Check component lifecycle and host registration errors; this is not proof of permission denial.`)
    }
  }
  // Readiness is evaluated from the current visible surface, never binary presence alone.
  const pending = pendingSelection(ctx, agent)
  const pool = providers(ctx, agent)
  const external: Diagnostic['external'] = (config?.externalTools ?? []).map(name => {
    const provider = pool.find(row => row.capability.definition.name === name)
    let available = false
    try { available = Boolean(provider?.active && provider.capability.available?.(agent) !== false) } catch { /* unavailable */ }
    return { name, state: config!.externalDisabled.includes(name) ? 'disabled' : !provider || !available ? 'unavailable'
      : admitted.get(name)?.output === provider.capability.definition.output ? 'active' : pending?.has(provider.token) ? 'pending' : 'available' }
  })
  return { preset: presetOf(ctx, agent), state: !selected ? 'not-selected' : config?.enabled === false ? 'disabled' : issues.length ? 'degraded' : 'ready',
    tools: [...names].sort(), issues, external, ...await runtimeVersion(ctx) }
}
```

</details>

**依据 5 · 源码核查**：[src/integration/diagnostics.ts:221-244](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/integration/diagnostics.ts#L221-L244)

避免祖先重复注册，在异步取得租约后复核归属。

<details>
<summary>查看原文（24行）</summary>

```text
    const attach = async (agent: Agent): Promise<void> => {
      if (stopped || entries.has(agent) || !agent.ctx) return
      const view = await scopes()
      if (stopped || entries.has(agent) || !cover(agent) || servedByAncestor(agent, view)) return
      // Install the entry before the first await. The old shape read the dispose
      // handle back out of this map from inside the registration callback, which
      // cannot see an entry written after the fiber was created — so its cleanup
      // was never reachable and the next row hit the duplicate-name check (#1098).
      const entry: Entry = {}
      entries.set(agent, entry)
      try {
        const lease = await acquire(agent.ctx, agent, publicToolName('status'), STATUS_CANONICAL)
        // Re-check after every await: a detach may have run while the lease was
        // resolving, and a lease nobody owns must never publish a tool.
        if (stopped || entries.get(agent) !== entry || !cover(agent)) { lease.dispose(); return }
        entry.lease = lease
        entry.revoke = lease.grant({ consumer: entry, agent, token: {}, entitled: true,
          dispatch: dispatchStatus,
          present: activation => activation.agent === agent && cover(agent) })
        await lease.ready()
      } catch (error) {
        if (entries.get(agent) === entry) detach(agent)
        ctx.logger.warn(`dsh-ops: diagnostics publication failed: ${publicationError(error)}`)
      }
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

根补丁只插入一行，服务端按合并配置先检查整个宿主版本范围，读不到清单范围或无法识别运行版本会放行，所以启动成功不能替代兼容核查。Web 配置和诊断挂入独立槽位。预设通过 agentPresets 服务异步注册，先适配宿主插件列表，再按可用行叠加指令文件、人格后缀和压缩参数。缺少目标行会告警，选项可能没有生效。读不到定义或作用域已经释放时不继续；注册晚于释放则立即注销。更改新会话默认值另需设置写入和回读。卸载时仅在仍指向该预设的条件下尝试恢复，用户另选的默认值应保留。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:34-38](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/package.json#L34-L38)

根导出。

```text
  "main": "lib/index.js",
  "exports": {
    ".": {
      "default": "./lib/index.js"
    },
```

**依据 2 · 源码核查**：[package.json:142-160](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/package.json#L142-L160)

客户端出口、依赖与补丁。

<details>
<summary>查看原文（19行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:9-12](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/cordis.patch.yml#L9-L12)

按包名插入。

```text
- insert:
    - id: dsh-ops
      name: dsh-ops
      config:
```

**依据 4 · 源码核查**：[tsconfig.json:2-6](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/tsconfig.json#L2-L6)

源目录映射。

```text
  "compilerOptions": {
    "rootDir": "src",
    "outDir": "lib",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
```

**依据 5 · 源码核查**：[scripts/lib/build/client.mjs:38-44](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/scripts/lib/build/client.mjs#L38-L44)

客户端构建读取编译入口。

```text
 * @param root - checkout root whose `lib/client/index.js` is the entry.
 * @returns the written byte length, or `undefined` when the entry is absent.
 * @throws when the source names an unsupported external or a dynamic import.
 */
export async function bundleClient(root) {
  const output = path.join(root, 'lib'), entry = 'client/index.js'
  if (!fs.existsSync(path.join(output, entry))) return undefined
```

**依据 6 · 源码核查**：[scripts/lib/build/client.mjs:74-78](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/scripts/lib/build/client.mjs#L74-L78)

发布 client.js。

```text
  collect(entry)
  const meta = await moduleMeta(root)
  const definitions = [...modules].map(([id, value]) => `${JSON.stringify(id)}:{imports:${JSON.stringify(value.imports)},run(module,exports,require){\n${value.compiled}\n}}`).join(',\n')
  const code = `window.__ModuleLoader__.load({id:"dsh-ops",factory:(require)=>{\nconst modules={${definitions}};\nconst cache=Object.create(null);\nfunction load(id){if(cache[id])return cache[id].exports;const entry=modules[id];if(!entry)throw new Error("Unknown OPS browser module: "+id);const module={exports:{}};cache[id]=module;entry.run(module,module.exports,request=>Object.hasOwn(entry.imports,request)?load(entry.imports[request]):require(request));return module.exports;}\nreturn load(${JSON.stringify(entry)});\n}${meta}});\n`
  fs.writeFileSync(path.join(output, 'client.js'), code)
```

**依据 7 · 源码核查**：[src/client/index.tsx:143-156](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/client/index.tsx#L143-L156)

配置和诊断槽位。

<details>
<summary>查看原文（14行）</summary>

```text
    yield ctx.slots.register({ name: 'plugins.row.config', key: `${ROW_ID}#${ROW_ID}`, locale: 'dshOps' },
      (props: SettingsProps) => props.view === 'summary'
        ? <>{props.t('rowSummary')}</>
        : <Configuration {...props} />)
  })
  // The status card reports the Host runtime; a row without runtime facts renders
  // nothing, and a disabled bundle or row renders nothing either. Configuration
  // stays on the row's own page, which is the one native slot that hands a page a
  // writable form for this row; the bundle page only carries this card.
  ctx.slots.inject('plugins.detail.section', function* () {
    yield ctx.slots.register({ name: 'plugins.detail.section', id: 'dsh-ops.diagnostics', order: 50, locale: 'dshOps' },
      Diagnostics)
    yield ctx.slots.register({ name: 'plugins.detail.section', id: 'dsh-ops.wizard', order: 60, locale: 'dshOps' },
      Wizard)
```

</details>

**依据 8 · 源码核查**：[src/index.ts:33-40](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/index.ts#L33-L40)

检查版本。

```text
export async function apply(root: Context, rawConfig: unknown): Promise<void> {
  const config = resolveMergedConfig(rawConfig)
  // Activation-time host support boundary (#701): an older host hears one named
  // diagnosis here instead of loading halfway and failing with TypeError scope
  // errors backstage and EXECUTOR_UNAVAILABLE in front. An unknown host version
  // cannot be proven below the floor, so it loads as before.
  await assertHostFloor(root)
  const host = root
```

**依据 9 · 源码核查**：[src/index.ts:61-73](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/index.ts#L61-L73)

传递预设配置，另有设置入口。

<details>
<summary>查看原文（13行）</summary>

```text
  const opsPtc = config['ops-ptc'].config
  const preset = registerOpsPtcPreset(root, {}, {
    instructionFileCandidates: opsPtc.instructionFileCandidates,
    personaSuffix: opsPtc.personaSuffix,
    compactionThresholdRatio: opsPtc.compactionThresholdRatio,
    compactionRetries: opsPtc.compactionRetries,
  })
  beginMergedRow()
  try {
    // The browser half mounts its `opsSettings` remote; the legacy shell row used
    // to provide that seam, so the merged row owns it now.
    await host.plugin({ name: 'dsh-ops/runtime-settings',
      apply: (ctx: Context) => mountRuntimeSettings(ctx, { owner: root, config: () => rawConfig, applyDefaultPreset: () => preset.applyDefault() }) })
```

</details>

**依据 10 · 源码核查**：[src/adapter/dsh/host-floor.ts:32-41](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/adapter/dsh/host-floor.ts#L32-L41)

按完整 semver 范围检查。

<details>
<summary>查看原文（10行）</summary>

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
}
```

</details>

**依据 11 · 源码核查**：[src/presets/ops-ptc/register.ts:613-635](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/presets/ops-ptc/register.ts#L613-L635)

注入和释放处理。

<details>
<summary>查看原文（23行）</summary>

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
    void activate(ctx, registry, slot, options, live, served, contribution).catch(error => {
      warn(options, ctx, `dsh-ops: cannot register the ops-ptc agent preset: ${errorText(error)}; the preset stays unavailable.`)
    })
  })
  // The lease below is the row's own lifetime: the Loader reuses a row's fiber
  // across a config remount, so a remount never fires it. It fires when the row
  // is disabled or unloaded — the one moment the profile can be left naming a
  // preset that no longer exists (#928).
  root.effect(() => () => { void restoreLeftoverDefault(served, options) }, 'dsh-ops: ops-ptc preset default lease')
```

</details>

**依据 12 · 源码核查**：[src/presets/ops-ptc/register.ts:714-750](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/presets/ops-ptc/register.ts#L714-L750)

适配、配置投影和异步撤销。

<details>
<summary>查看原文（37行）</summary>

```text
  const parsed = await readOpsPtcDefinition(options, ctx)
  if (parsed === undefined || slot.disposed) return
  // Adapt the alpha.3 plugin list before projecting it: a 0.2.2 / 0.2.3-alpha.2
  // host has no tool-registry-ptc and owns PTC through tool-executor-ptc (#1084).
  const definition = adaptPresetForHost(parsed, options.hostEntry)
  const kept = compactPresetPlugins(definition)
  const compactionRequested = contribution.compactionThresholdRatio !== undefined || contribution.compactionRetries !== undefined
  const candidates = contribution.instructionFileCandidates
  const plugins = withCompactionConfig(
    withPersonaSuffix(withInstructionCandidates(kept, candidates), contribution.personaSuffix),
    compactionRequested
      ? {
          ...(contribution.compactionThresholdRatio === undefined ? {} : { thresholdRatio: contribution.compactionThresholdRatio }),
          ...(contribution.compactionRetries === undefined ? {} : { compactionRetries: contribution.compactionRetries }),
        }
      : undefined,
  )
  if (candidates !== undefined && !kept.some(plugin => plugin.id === 'agent-instructions')) {
    warn(options, ctx, 'dsh-ops: the ops-ptc preset declares no agent-instructions row, so instructionFileCandidates had no row to apply to.')
  }
  if (contribution.personaSuffix !== undefined && !kept.some(plugin => plugin.id === 'persona')) {
    warn(options, ctx, 'dsh-ops: the ops-ptc preset declares no persona row, so personaSuffix had no row to apply to.')
  }
  if (compactionRequested && !hasCompactionBasicRow(kept)) {
    warn(options, ctx, 'dsh-ops: the ops-ptc preset declares no compaction-basic row, so compaction overrides had no row to apply to.')
  }
  // A failed registration leaves the default preset exactly as it was: this row
  // never points new sessions at a preset it could not register.
  const release = await registry.register({ ...definition, plugins })
  if (slot.disposed) {
    await release()
    return
  }
  slot.release = release
  // The operator action reads this: only a registered preset may be made the default.
  live.ctx = ctx
  live.registry = registry
```

</details>

**依据 13 · 源码核查**：[src/presets/ops-ptc/register.ts:267-280](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/presets/ops-ptc/register.ts#L267-L280)

默认设置回读。

<details>
<summary>查看原文（14行）</summary>

```text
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
}
```

</details>

**依据 14 · 源码核查**：[src/presets/ops-ptc/register.ts:325-340](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/presets/ops-ptc/register.ts#L325-L340)

恢复条件。

<details>
<summary>查看原文（16行）</summary>

```text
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
}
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

CLI 磁盘状态解析配置后只生成状态报告。遍历明确目标时按 lstat 的文件大小计入字节，跳过符号链接、不可读项及预算不足的范围；这是逻辑字节读数而非实际占用块或整盘总量。资源父分类只扫描一次，子分类从桶读取，累加只取顶层以避免叠加。只有特定受管缓存提供可回收证据，其他资源的本次可回收值不能理解为无占用。根入口内结果缓存保留设置和面板采集另有生命周期；采集关闭提前返回，开启才监听会话事件，不能以只读状态命令推断后两条路径也不会写状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/cli/disk.ts:29-54](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/cli/disk.ts#L29-L54)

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

**依据 2 · 源码核查**：[src/disk/measure.ts:127-168](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/disk/measure.ts#L127-L168)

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

**依据 3 · 源码核查**：[src/disk/status.ts:146-191](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/disk/status.ts#L146-L191)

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

**依据 4 · 源码核查**：[src/index.ts:50-54](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/index.ts#L50-L54)

结果缓存回收预算是独立于盘点的宿主设置。

```text
  // The retention sweep is process-wide (it scans the temp directory once per start-up and once
  // per shutdown), so its validated budget is installed here instead of inside each consumer.
  const retention = config.resultCache
  configureResultCacheGc(retention.enabled ? retention.config : undefined)
  root.effect(() => () => configureResultCacheGc(undefined), 'dsh-ops: result cache retention')
```

**依据 5 · 源码核查**：[src/components/panel/index.ts:22-36](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/components/panel/index.ts#L22-L36)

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

已经在维护 DSH profile 的开发者或管理员，可以用隔离环境核对一份模式配置和一份已知大小的临时目录。先确认实际宿主版本，再看工具作用域诊断与磁盘报告是否能解释权限缺失、资源父子关系及截断。若当前宿主不符合支持线、无法说明目录归属或报告不完整，就保留原 profile 并以原生列表和文件管理器核对。初始成本是环境、包与平台制品核对；持续成本是受限文件扫描、排查日志以及可能的缓存占用；恢复成本取决于是否曾独立启用采集、切换默认或引入额外制品。试用阶段始终保留原预设，不因说明中的 token 收益而启用其他执行能力。 当前包要求 Node ^24.22.3 或 >=26.13.1，DSH 范围为 >=0.2.3-0 且 <0.3.0-0，或 >=0.3.0-0 且 <0.3.1-0。本研究装配所用 Node 24.19.0 不满足目标插件自身要求。每次排查按定位正确率、管理员分钟数和本地存储开销分别比较，现金费用未知。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:282-285](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/package.json#L282-L285)

运行时声明覆盖分段 DSH 和 Node 版本。

```text
  "engines": {
    "node": "^24.22.3 || >=26.13.1",
    "dsh": ">=0.2.3-0 <0.3.0-0 || >=0.3.0-0 <0.3.1-0"
  }
```

**依据 2 · 作者声明**：[README.md:23-31](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/README.md#L23-L31)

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

**依据 3 · 作者声明**：[README.md:95-109](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/README.md#L95-L109)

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

**依据 4 · 源码核查**：[src/disk/status.ts:194-199](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/disk/status.ts#L194-L199)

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

**依据 1 · 源码核查**：[src/disk/status.ts:165-192](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/disk/status.ts#L165-L192)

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

**依据 2 · 源码核查**：[src/disk/measure.ts:127-156](https://github.com/T-Auto/dsh-ops/blob/cf918fdebcc257ce77e09c0170d4c78740a92540/src/disk/measure.ts#L127-L156)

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

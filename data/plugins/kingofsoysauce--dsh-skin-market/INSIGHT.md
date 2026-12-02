# DSH Skin Market

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[932b9d2](https://github.com/kingOfSoySauce/dsh-skin-market/tree/932b9d2fa8fae2c8bda912d50a745e90aa18726b)

<!-- BEGIN META -->
[![GitHub ★ 347](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=347&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kingOfSoySauce/dsh-skin-market) [![npm 30d 17,027](https://img.shields.io/static/v1?label=npm+30d&message=17%2C027&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skin-market) [![最新发布 2026-11-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skin-market)
<!-- END META -->

> **功能**：在 DSH 设置内寻找皮肤、锁定来源，并检查安装和运行中启停。

> **亮点**：[Q01](#research-q01) 精确目标与来源守卫，宿主内复核运行状态。

> **主要限制**：[Q03](#research-q03) 修复是否落到共享 HOME 或其他 profile？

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
  - [Q01 · 市场如何把找皮肤变成可核对的目标？](#detail-section-11)
  - [Q02 · 管理器回执如何区别落盘、加载和未知？](#detail-section-12)
  - [Q03 · 共享覆盖批量修复如何保持一致？](#detail-section-13)
  - [Q04 · 市场自更新与皮肤更新分别如何确定目标？](#detail-section-14)
  - [Q05 · 怎样判断市场降低了误操作与返工？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 反复尝试已审阅皮肤并恢复默认界面。

查仓库版本并手工安装、启用或禁用。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 目录与安装 | 确定目标并交宿主 | 核对精确来源 |
| 共享修复 | 处理配置覆盖 | 确认 HOME 作用范围 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主设置及 profile | 是 | 正确注册和操作 | 回手工路径 |
| 可核对安装源 | 是 | 确定精确包目标 | 暂停试用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 在测试 profile 选择已审包 | 版本与来源一致 |
| 撤回 | 停用并核对重启 | 原状态复现 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 安装 | 外部包和本机资源 | 复核来源与兼容 | 实测未知 |
| 更新 | 需要宿主与包来源 | 确认和退出 | 共享影响须核 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 准确性 | 明确 profile 与精确来源 | 实际误装率 |
| 启停 | 状态可区分 | 真实恢复时间 |

> **思考**：[Q03](#research-q03) 修复是否落到共享 HOME 或其他 profile？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 精确目标与来源守卫，宿主内复核运行状态。

来源、配置层、回执与运行态分别处理。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 修复是否落到共享 HOME 或其他 profile？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 用测试 profile 观察已审包。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持，实际宿主安装和恢复未验。

- 已检查：作者 README、包清单、源码路径 package.json、src/client/index.ts、src/configuration-override.ts、src/index.ts、src/install-policy.ts、src/managed-update.ts、src/official-desktop.ts、src/self-update.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的普通授权皮肤流程。
- 下一步：仅固定源码。

**分析版本**

- **仓库**：[kingOfSoySauce/dsh-skin-market](https://github.com/kingOfSoySauce/dsh-skin-market)
- **版本号**：0.1.85（[固定提交 932b9d2](https://github.com/kingOfSoySauce/dsh-skin-market/tree/932b9d2fa8fae2c8bda912d50a745e90aa18726b)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 运行收据可减少未确认时重复操作。

仅固定源码。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | source | 69 | 17480 | 15331 | 1090 | — |
| .md | source | 9 | 16765 | — | — | 149649 |
| .js | source | 50 | 13972 | 13197 | 803 | — |
| .mjs | source | 27 | 4579 | 3697 | 600 | — |
| .tsx | source | 5 | 5056 | 4595 | 199 | — |
| .ts | test | 87 | 21552 | 19519 | 566 | — |
| .tsx | test | 15 | 6436 | 6023 | 92 | — |
| .ts | example | 4 | 134 | 81 | 33 | — |
| .tsx | example | 1 | 128 | 109 | 10 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/kingOfSoySauce/dsh-skin-market/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/kingOfSoySauce/dsh-skin-market/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/kingOfSoySauce/dsh-skin-market/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照正式 76ac3c85ea878554c0831cf9f6df1dc9a75f6f73 Q01–Q05 与 932b9d2fa8fae2c8bda912d50a745e90aa18726b，检查目标、回执、共享、更新、退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 市场如何把找皮肤变成可核对的目标？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

设置页把查找和管理汇到当前 DSH 配置。官方 Desktop 优先宿主 profileContext 路径，缺路径用明确 desktop 配置，普通 Web 另行解析。新增安装策略可解析精确版本、提交和 npm 完整性，规则不匹配回退到原目标。新提交不会继承旧审阅目标的构建批准。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:87-114](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/index.ts#L87-L114)

Desktop 与普通 Web profile 路由分开

<details>
<summary>查看原文（28行）</summary>

```text
    const officialDesktop = desktopProfiles === undefined && (configuredProfile?.toLowerCase() === 'desktop'
      || (configuredProfile === undefined && launchedProfile?.toLowerCase() === 'desktop'))
    // Official Electron Desktop owns its profile through profileContext and
    // pluginManager; its CLI rejects `--profile desktop`. Resolve this branch
    // before the ordinary CLI fallback so actions mutate the visible profile.
    if (officialDesktop) {
      const profile = 'desktop'
      // An official Desktop generation may not expose profileContext.dir until
      // after startup. Never fall back to the Web profile in that case: the
      // canonical Desktop directory is the explicit profile name's directory.
      const profileDir = contextDir !== '' ? contextDir : resolveProfileDir(profile)
      const runner = officialDesktopRunner(() => (readService('pluginManager') as OfficialPluginManagerLike | undefined), runtime, hostContext as unknown as OfficialManagementEvents, {
        profileDir,
        packageManager: () => hostPnpmInvocationOf(profileContext),
      })
      host.effect(
        () => mountRoutes(host, { profile, profileDir, runner, hostKind: 'desktop', runtime, agents: undefined, connection, configurationOverride }),
        'dsh-skin-market: official Desktop routes',
      )
      return
    }
    if (desktopProfiles === undefined) {
      const profile = configuredProfile ?? launchedProfile ?? 'web'
      const profileDir = configuredProfile === undefined && contextDir !== '' ? contextDir : resolveProfileDir(profile)
      const appExit = readService('appExit') as ((code: number) => void) | undefined
      const restart = appExit === undefined ? undefined : createCliRestartScheduler(appExit)
      host.effect(() => mountRoutes(host, { profile, profileDir, runner: createPluginCliRunner(registryPlan), hostKind: 'dsh', runtime, restart, agents, connection, configurationOverride }), 'dsh-skin-market: routes')
      return
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:188-200](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/client/index.ts#L188-L200)

宿主设置页登记市场

<details>
<summary>查看原文（13行）</summary>

```text
  const clientRuntime = createClientSkinRuntime(ctx.loader, ctx)
  const desktopPluginPanel = createDesktopPluginPanel(ctx)
  ctx.effect(() => () => desktopPluginPanel.dispose?.(), 'dsh-skin-market: native install tracking')
  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section', id: 'skin-market', order: 45, label: () => t('nav.market'), locale: namespace, inject: () => ({ t: hostT }),
  }, () => h(SkinMarketSection, { t, clientRuntime, desktopPluginPanel, layout: 'fill' })))
  // The settings shell falls back to a gear when the section does not also own
  // the nav icon slot. Same id and order keep the icon paired with the section;
  // the injection stays dormant on hosts without that slot. The host renders
  // the component inside the nav button, so it must paint with currentColor.
  ctx.slots.inject('settings.section.icon', () => ctx.slots.register({
    name: 'settings.section.icon', id: 'skin-market', order: 45,
  }, (props?: MarketMarkProps) => h(MarketMark, props)))
```

</details>

**依据 3 · 源码核查**：[src/install-policy.ts:40-86](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/install-policy.ts#L40-L86)

解析精确来源且不沿用旧版本构建批准

<details>
<summary>查看原文（47行）</summary>

```text
export function resolveSkinInstallPolicy(skin: SkinEntry, policy: InstallPolicy): InstallPolicyResolution {
  if (policy.package !== skin.package) return { reason: 'package-mismatch' }
  if ((skin.install.companions?.length ?? 0) > 0) return { reason: 'companions' }
  const resolved = policy.resolved
  if (parseVersion(resolved.version) === null) return { reason: 'invalid-version' }
  if (!/^[0-9a-f]{40}$/i.test(resolved.commit)) return { reason: 'invalid-commit' }
  if (policy.range !== undefined && !satisfiesVersionRange(resolved.version, policy.range)) {
    return { reason: 'range-mismatch' }
  }
  const repository = repositorySlug(skin.repo)
  if (repository === null) return { reason: 'invalid-repository' }
  const commit = resolved.commit.toLowerCase()

  let npm: NpmInstallSource | undefined = skin.install.npm
  if (policy.mode === 'npm') {
    if (npm === undefined) return { reason: 'missing-npm-source' }
    if (resolved.integrity === undefined) return { reason: 'missing-integrity' }
    npm = {
      name: skin.package,
      version: resolved.version,
      integrity: resolved.integrity,
      repository: npm.repository,
      gitHead: commit,
    }
  } else if (npm !== undefined) {
    // A GitHub policy cannot re-sign an npm tarball we have no observation for.
    return { reason: 'github-policy-with-npm-source' }
  }

  let desktop: DesktopInstallCapability | undefined = skin.install.desktop
  if (desktop?.mode === 'managed') {
    if (policy.mode !== 'npm' || resolved.integrity === undefined) return { reason: 'managed-requires-npm' }
    desktop = { ...desktop, packageVersion: resolved.version, integrity: resolved.integrity }
  }

  const sameReviewedTarget = commit === skin.install.commit.toLowerCase()
  const install: SkinEntry['install'] = {
    target: githubInstallTarget(repository, commit, skin.subpath),
    version: resolved.version,
    commit,
    ...(npm === undefined ? {} : { npm }),
    ...(desktop === undefined ? {} : { desktop }),
    // A build-approval key that names the old reviewed commit must not be
    // silently reused for a different tree; dropping it makes the host ask.
    ...(skin.install.allowBuild === undefined || !sameReviewedTarget ? {} : { allowBuild: skin.install.allowBuild }),
  }
  return { skin: { ...skin, install }, policy }
```

</details>

#### 缺口

- 未执行安装或验证产物来源
  **影响**：不能判断目录每个项目均可运行
  **进一步探讨**：用审过的一个准确版本验证当前及来源

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 管理器回执如何区别落盘、加载和未知？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

官方结果仍包含已应用、需重启、覆盖、失败与取消。拿不到确认时保留 unknown 及可用请求 ID，普通安装恢复不能据此重复变更。客户端按包的运行状态与同步情况探测实际启停；无法探测时不能认定已经显示和退出。

#### 证据与依据

**依据 1 · 源码核查**：[src/official-desktop.ts:220-229](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/official-desktop.ts#L220-L229)

未知回执不重复更改

<details>
<summary>查看原文（10行）</summary>

```text
function unknownResult(error: unknown, requestId?: string, cancellationStatus?: string): CommandResult {
  // Keep carrier diagnostics structured: generic pnpm recovery must not repeat an unconfirmed mutation.
  return {
    exitCode: 1, stdout: '', stderr: '官方管理结果未确认；请刷新状态后核对，不能自动重复操作', timedOut: false, aborted: false,
    management: {
      application: 'unknown', indeterminate: true, ...(requestId === undefined ? {} : { requestId }),
      error: { code: 'result-unconfirmed', diagnostic: error instanceof Error ? error.message : String(error) },
      ...(cancellationStatus === undefined ? {} : { cancellationStatus }),
    },
  }
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:53-77](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/client/index.ts#L53-L77)

逐包查运行中加载和同步状态

<details>
<summary>查看原文（25行）</summary>

```text
export function probeClientSkinSelection(runtime: ClientSkinRuntime, expected: readonly ClientSkinExpectation[]): ClientSkinSelectionStatus {
  const targets = new Map<string, boolean>()
  for (const target of expected) {
    if (targets.has(target.package) && targets.get(target.package) !== target.active) return { status: 'unavailable', package: target.package, activity: 'unknown' }
    targets.set(target.package, target.active)
  }
  let syncing: boolean | undefined
  try { syncing = runtime.probeSyncing?.() } catch { /* An older host cannot confirm graph settlement. */ }
  if (syncing === true) return { status: 'switching', activity: 'loading' }
  const unresolved = [...targets].flatMap(([packageName, active]) => {
    let activity: ClientSkinActivity
    try { activity = runtime.probeActive?.(packageName) ?? 'unknown' } catch { activity = 'unknown' }
    if (active ? activity === 'active' : activity === 'disabled' || activity === 'missing') {
      // Entries leave the roster before their fibers finish disposing. Only
      // the graph's settled snapshot confirms that an absent old skin is gone.
      if (!active && syncing !== false) return [{ package: packageName, activity: 'unknown' as const }]
      return []
    }
    return [{ package: packageName, activity }]
  })
  const unavailable = unresolved.find(item => item.activity === 'failed' || item.activity === 'unknown')
  if (unavailable !== undefined) return { status: 'unavailable', ...unavailable }
  const switching = unresolved.find(item => item.activity === 'loading' || item.activity === 'pending')
  if (switching !== undefined) return { status: 'switching', ...switching }
  const pending = unresolved[0]
```

</details>

#### 缺口

- 无真实宿主重启回执
  **影响**：回执与视觉恢复不能互推
  **进一步探讨**：在目标宿主记录目录、回执、重启后主题

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 共享覆盖批量修复如何保持一致？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

HOME 共享层与 profile 存在独立作用范围。新版批次从同一快照检查目标，有一个阻断停止整批；写前重建并比对上下文，回滚不覆盖之后的改动。即使只试在一个 profile，涉及 HOME 时仍需在确认前核共享影响。

#### 证据与依据

**依据 1 · 源码核查**：[src/configuration-override.ts:337-350](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/configuration-override.ts#L337-L350)

一个共享覆盖目标受阻即阻断批次

<details>
<summary>查看原文（14行）</summary>

```text
/** Inspect every target from one source snapshot. A blocked target blocks the whole batch. */
export function inspectConfigurationOverrides(options: ConfigurationOverrideOptions, targets: readonly ConfigurationOverrideTarget[]): ConfigurationOverrideBatchPlan {
  try {
    const result = prepareBatch(options, targets)
    return 'plan' in result ? result.plan : result
  } catch (error) {
    const failure = error instanceof ConfigurationOverrideError ? error : undefined
    return {
      status: 'blocked', changes: [],
      reason: failure?.message ?? REASONS.unavailable,
      reasonKey: failure === undefined ? REASON_KEYS.unavailable : REASON_KEYS[failure.code],
    }
  }
}
```

</details>

**依据 2 · 源码核查**：[src/configuration-override.ts:420-433](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/configuration-override.ts#L420-L433)

确认摘要重查，回滚保护后续更改

<details>
<summary>查看原文（14行）</summary>

```text
export function applyConfigurationOverrides(options: ConfigurationOverrideOptions, targets: readonly ConfigurationOverrideTarget[], context: string): { plan: ConfigurationOverrideBatchPlan; receipt: ConfigurationOverrideReceipt } {
  const prepared = prepareBatch(options, targets)
  if (!('plan' in prepared) || prepared.plan.context !== context || !/^[a-f0-9]{64}$/.test(context)) throw new ConfigurationOverrideError('changed')
  return applyPrepared(prepared)
}

/** Refuses to overwrite any changes made after this repair. Backups remain available locally. */
export function rollbackConfigurationOverride(receipt: ConfigurationOverrideReceipt): void {
  const state = receipts.get(receipt)
  if (state === undefined || state.rolledBack) throw new ConfigurationOverrideError('changed')
  unchanged(state.backup)
  unchanged(state.after)
  save(state.after, state.before.contents)
  state.rolledBack = true
```

</details>

**依据 3 · 源码核查**：[src/index.ts:87-114](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/index.ts#L87-L114)

Desktop 与普通 Web profile 路由分开

<details>
<summary>查看原文（28行）</summary>

```text
    const officialDesktop = desktopProfiles === undefined && (configuredProfile?.toLowerCase() === 'desktop'
      || (configuredProfile === undefined && launchedProfile?.toLowerCase() === 'desktop'))
    // Official Electron Desktop owns its profile through profileContext and
    // pluginManager; its CLI rejects `--profile desktop`. Resolve this branch
    // before the ordinary CLI fallback so actions mutate the visible profile.
    if (officialDesktop) {
      const profile = 'desktop'
      // An official Desktop generation may not expose profileContext.dir until
      // after startup. Never fall back to the Web profile in that case: the
      // canonical Desktop directory is the explicit profile name's directory.
      const profileDir = contextDir !== '' ? contextDir : resolveProfileDir(profile)
      const runner = officialDesktopRunner(() => (readService('pluginManager') as OfficialPluginManagerLike | undefined), runtime, hostContext as unknown as OfficialManagementEvents, {
        profileDir,
        packageManager: () => hostPnpmInvocationOf(profileContext),
      })
      host.effect(
        () => mountRoutes(host, { profile, profileDir, runner, hostKind: 'desktop', runtime, agents: undefined, connection, configurationOverride }),
        'dsh-skin-market: official Desktop routes',
      )
      return
    }
    if (desktopProfiles === undefined) {
      const profile = configuredProfile ?? launchedProfile ?? 'web'
      const profileDir = configuredProfile === undefined && contextDir !== '' ? contextDir : resolveProfileDir(profile)
      const appExit = readService('appExit') as ((code: number) => void) | undefined
      const restart = appExit === undefined ? undefined : createCliRestartScheduler(appExit)
      host.effect(() => mountRoutes(host, { profile, profileDir, runner: createPluginCliRunner(registryPlan), hostKind: 'dsh', runtime, restart, agents, connection, configurationOverride }), 'dsh-skin-market: routes')
      return
```

</details>

#### 缺口

- 未验共享 HOME 下的多 profile 恢复
  **影响**：预期作用域仍需核对
  **进一步探讨**：准备独立 HOME 测试样本对照一次配置及后写保护

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 市场自更新与皮肤更新分别如何确定目标？

**研究主题**：功能与机制、依赖、兼容与流程、效果与总成本

#### 完整回答

市场自身更新如遇明确重复安装拒绝，且宿主提供包管理器与精确版本，源码走同一 profile 的原地更换，避免中途卸掉市场。受管理的第三方皮肤有独立更新目标解析，要求已保存来源匹配及版本严格较新。未能确认官方结果时，应先恢复可观测状态。依赖修复和版本产物落盘都仍需核对运行中加载。

#### 证据与依据

**依据 1 · 源码核查**：[src/self-update.ts:600-628](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/self-update.ts#L600-L628)

自更新只在特定结果和先决条件下选择原地更换

<details>
<summary>查看原文（29行）</summary>

```text
          const managed = lastResult.management
          const manualSpec = targetRelease === undefined ? MARKET_NPM_PACKAGE : `${MARKET_NPM_PACKAGE}@${targetRelease.version}`
          // HMR Desktop refuses installBundle for a dependency that already
          // exists, and the only managed update is remove-then-install.
          // Removing this package unloads the module that would run the
          // install, so the replacement never lands and the profile is left
          // without the market. Overlay the new build with the host's own
          // pnpm instead: `pnpm add` on an existing dependency replaces it in
          // place, so this code stays loaded and can report the result.
          if (managed?.application === 'failed' && managed.error?.code === 'already-installed') {
            if (runner.hostPnpm === undefined || targetRelease === undefined) {
              throw new Error(`当前 DSH 拒绝覆盖已安装的皮肤市场，也没有提供宿主 pnpm；市场没有被卸载。请完全退出 DSH，在 profile 目录执行 pnpm add ${manualSpec}，然后重新启动。`)
            }
            logEvent('info', 'market-update-overlay', '宿主拒绝重复安装，改用宿主 pnpm 就地覆盖新版本，不卸载市场', operation.id)
            // pnpm 11 reads only the first matching exact-version rule, so a
            // duplicated row would silently ignore a valid exemption. Merge
            // them before the overlay reads the profile policy.
            repairReleaseAgeExcludes(profileDir)
            overlaidInPlace = true
            await runPnpmWithRecovery(['add', `${MARKET_NPM_PACKAGE}@${targetRelease.version}`, '--reporter=ndjson'], {
              profileDir,
              attempt: async (attemptArgs, attemptOptions) => {
                lastResult = await runner.hostPnpm!(attemptArgs, {
                  signal: controller.signal,
                  env: { pnpm_config_fetch_timeout: String(PNPM_FETCH_TIMEOUT_MS), ...attemptOptions?.env },
                  onStdout: report,
                  onStderr: report,
                })
                return lastResult
```

</details>

**依据 2 · 源码核查**：[src/managed-update.ts:25-49](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/managed-update.ts#L25-L49)

已安装皮肤更新目标要求新版同源

<details>
<summary>查看原文（25行）</summary>

```text
/**
 * The official `pluginManager.updateBundle` target for an installed skin, or undefined when the
 * saved spec is a form the Host cannot replace in place: a local path or link, a registry alias,
 * an unpinned or foreign Git copy, an unreviewed npm source, or no strictly newer semver version.
 * The caller still decides whether the installed package is a bundle and whether the operation
 * may run; this helper only reads catalog metadata and the profile's saved spec.
 * @param skin - the catalog entry, with its resolved `install` fields.
 * @param currentSpec - the profile's saved dependency spec for the package.
 * @param installedVersion - the installed package manifest version.
 */
export function managedUpdateTarget(skin: SkinEntry, currentSpec: string | undefined, installedVersion: string | null | undefined): ManagedUpdateTarget | undefined {
  if (currentSpec === undefined || currentSpec === '') return undefined
  const version = newerVersion(skin.install.version, installedVersion)
  if (version === undefined) return undefined
  // A Git copy updates only to another commit of the reviewed repository directory.
  if (parseGithubTarget(currentSpec) !== null) {
    if (!githubArtifactSourceMatches(skin, currentSpec)) return undefined
    if (parseGithubTarget(skin.install.target) === null) return undefined
    return { kind: 'git', version, spec: skin.install.target }
  }
  // A registry copy updates only through the reviewed npm source under the package's own name.
  if (isNpmDependencySpec(currentSpec, skin.package) && skin.install.npm !== undefined && reviewedNpmSourceError(skin) === null) {
    return { kind: 'registry', version }
  }
  return undefined
```

</details>

**依据 3 · 源码核查**：[src/official-desktop.ts:220-229](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/official-desktop.ts#L220-L229)

未知回执不重复更改

<details>
<summary>查看原文（10行）</summary>

```text
function unknownResult(error: unknown, requestId?: string, cancellationStatus?: string): CommandResult {
  // Keep carrier diagnostics structured: generic pnpm recovery must not repeat an unconfirmed mutation.
  return {
    exitCode: 1, stdout: '', stderr: '官方管理结果未确认；请刷新状态后核对，不能自动重复操作', timedOut: false, aborted: false,
    management: {
      application: 'unknown', indeterminate: true, ...(requestId === undefined ? {} : { requestId }),
      error: { code: 'result-unconfirmed', diagnostic: error instanceof Error ? error.message : String(error) },
      ...(cancellationStatus === undefined ? {} : { cancellationStatus }),
    },
  }
```

</details>

**依据 4 · 源码核查**：[src/client/index.ts:53-77](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/client/index.ts#L53-L77)

逐包查运行中加载和同步状态

<details>
<summary>查看原文（25行）</summary>

```text
export function probeClientSkinSelection(runtime: ClientSkinRuntime, expected: readonly ClientSkinExpectation[]): ClientSkinSelectionStatus {
  const targets = new Map<string, boolean>()
  for (const target of expected) {
    if (targets.has(target.package) && targets.get(target.package) !== target.active) return { status: 'unavailable', package: target.package, activity: 'unknown' }
    targets.set(target.package, target.active)
  }
  let syncing: boolean | undefined
  try { syncing = runtime.probeSyncing?.() } catch { /* An older host cannot confirm graph settlement. */ }
  if (syncing === true) return { status: 'switching', activity: 'loading' }
  const unresolved = [...targets].flatMap(([packageName, active]) => {
    let activity: ClientSkinActivity
    try { activity = runtime.probeActive?.(packageName) ?? 'unknown' } catch { activity = 'unknown' }
    if (active ? activity === 'active' : activity === 'disabled' || activity === 'missing') {
      // Entries leave the roster before their fibers finish disposing. Only
      // the graph's settled snapshot confirms that an absent old skin is gone.
      if (!active && syncing !== false) return [{ package: packageName, activity: 'unknown' as const }]
      return []
    }
    return [{ package: packageName, activity }]
  })
  const unavailable = unresolved.find(item => item.activity === 'failed' || item.activity === 'unknown')
  if (unavailable !== undefined) return { status: 'unavailable', ...unavailable }
  const switching = unresolved.find(item => item.activity === 'loading' || item.activity === 'pending')
  if (switching !== undefined) return { status: 'switching', ...switching }
  const pending = unresolved[0]
```

</details>

#### 缺口

- 无中断更新或宿主重启验收
  **影响**：无法核对台账和新代码加载一致性
  **进一步探讨**：在测试 profile 验证自更新与单包更新的独立收据

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样判断市场降低了误操作与返工？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

常换皮肤且能审核来源的用户可在独立 profile 比照手工核对和市场收据。比较选定版本、加载后可用性、重启与停用恢复的操作次数。发生来源不一致、结果未决或出现共享覆盖时暂停，并用原主题复核当前界面。

#### 证据与依据

**依据 1 · 源码核查**：[src/install-policy.ts:40-86](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/install-policy.ts#L40-L86)

解析精确来源且不沿用旧版本构建批准

<details>
<summary>查看原文（47行）</summary>

```text
export function resolveSkinInstallPolicy(skin: SkinEntry, policy: InstallPolicy): InstallPolicyResolution {
  if (policy.package !== skin.package) return { reason: 'package-mismatch' }
  if ((skin.install.companions?.length ?? 0) > 0) return { reason: 'companions' }
  const resolved = policy.resolved
  if (parseVersion(resolved.version) === null) return { reason: 'invalid-version' }
  if (!/^[0-9a-f]{40}$/i.test(resolved.commit)) return { reason: 'invalid-commit' }
  if (policy.range !== undefined && !satisfiesVersionRange(resolved.version, policy.range)) {
    return { reason: 'range-mismatch' }
  }
  const repository = repositorySlug(skin.repo)
  if (repository === null) return { reason: 'invalid-repository' }
  const commit = resolved.commit.toLowerCase()

  let npm: NpmInstallSource | undefined = skin.install.npm
  if (policy.mode === 'npm') {
    if (npm === undefined) return { reason: 'missing-npm-source' }
    if (resolved.integrity === undefined) return { reason: 'missing-integrity' }
    npm = {
      name: skin.package,
      version: resolved.version,
      integrity: resolved.integrity,
      repository: npm.repository,
      gitHead: commit,
    }
  } else if (npm !== undefined) {
    // A GitHub policy cannot re-sign an npm tarball we have no observation for.
    return { reason: 'github-policy-with-npm-source' }
  }

  let desktop: DesktopInstallCapability | undefined = skin.install.desktop
  if (desktop?.mode === 'managed') {
    if (policy.mode !== 'npm' || resolved.integrity === undefined) return { reason: 'managed-requires-npm' }
    desktop = { ...desktop, packageVersion: resolved.version, integrity: resolved.integrity }
  }

  const sameReviewedTarget = commit === skin.install.commit.toLowerCase()
  const install: SkinEntry['install'] = {
    target: githubInstallTarget(repository, commit, skin.subpath),
    version: resolved.version,
    commit,
    ...(npm === undefined ? {} : { npm }),
    ...(desktop === undefined ? {} : { desktop }),
    // A build-approval key that names the old reviewed commit must not be
    // silently reused for a different tree; dropping it makes the host ask.
    ...(skin.install.allowBuild === undefined || !sameReviewedTarget ? {} : { allowBuild: skin.install.allowBuild }),
  }
  return { skin: { ...skin, install }, policy }
```

</details>

**依据 2 · 源码核查**：[src/official-desktop.ts:220-229](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/official-desktop.ts#L220-L229)

未知回执不重复更改

<details>
<summary>查看原文（10行）</summary>

```text
function unknownResult(error: unknown, requestId?: string, cancellationStatus?: string): CommandResult {
  // Keep carrier diagnostics structured: generic pnpm recovery must not repeat an unconfirmed mutation.
  return {
    exitCode: 1, stdout: '', stderr: '官方管理结果未确认；请刷新状态后核对，不能自动重复操作', timedOut: false, aborted: false,
    management: {
      application: 'unknown', indeterminate: true, ...(requestId === undefined ? {} : { requestId }),
      error: { code: 'result-unconfirmed', diagnostic: error instanceof Error ? error.message : String(error) },
      ...(cancellationStatus === undefined ? {} : { cancellationStatus }),
    },
  }
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:53-77](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/client/index.ts#L53-L77)

逐包查运行中加载和同步状态

<details>
<summary>查看原文（25行）</summary>

```text
export function probeClientSkinSelection(runtime: ClientSkinRuntime, expected: readonly ClientSkinExpectation[]): ClientSkinSelectionStatus {
  const targets = new Map<string, boolean>()
  for (const target of expected) {
    if (targets.has(target.package) && targets.get(target.package) !== target.active) return { status: 'unavailable', package: target.package, activity: 'unknown' }
    targets.set(target.package, target.active)
  }
  let syncing: boolean | undefined
  try { syncing = runtime.probeSyncing?.() } catch { /* An older host cannot confirm graph settlement. */ }
  if (syncing === true) return { status: 'switching', activity: 'loading' }
  const unresolved = [...targets].flatMap(([packageName, active]) => {
    let activity: ClientSkinActivity
    try { activity = runtime.probeActive?.(packageName) ?? 'unknown' } catch { activity = 'unknown' }
    if (active ? activity === 'active' : activity === 'disabled' || activity === 'missing') {
      // Entries leave the roster before their fibers finish disposing. Only
      // the graph's settled snapshot confirms that an absent old skin is gone.
      if (!active && syncing !== false) return [{ package: packageName, activity: 'unknown' as const }]
      return []
    }
    return [{ package: packageName, activity }]
  })
  const unavailable = unresolved.find(item => item.activity === 'failed' || item.activity === 'unknown')
  if (unavailable !== undefined) return { status: 'unavailable', ...unavailable }
  const switching = unresolved.find(item => item.activity === 'loading' || item.activity === 'pending')
  if (switching !== undefined) return { status: 'switching', ...switching }
  const pending = unresolved[0]
```

</details>

**依据 4 · 源码核查**：[src/configuration-override.ts:420-433](https://github.com/kingOfSoySauce/dsh-skin-market/blob/932b9d2fa8fae2c8bda912d50a745e90aa18726b/src/configuration-override.ts#L420-L433)

确认摘要重查，回滚保护后续更改

<details>
<summary>查看原文（14行）</summary>

```text
export function applyConfigurationOverrides(options: ConfigurationOverrideOptions, targets: readonly ConfigurationOverrideTarget[], context: string): { plan: ConfigurationOverrideBatchPlan; receipt: ConfigurationOverrideReceipt } {
  const prepared = prepareBatch(options, targets)
  if (!('plan' in prepared) || prepared.plan.context !== context || !/^[a-f0-9]{64}$/.test(context)) throw new ConfigurationOverrideError('changed')
  return applyPrepared(prepared)
}

/** Refuses to overwrite any changes made after this repair. Backups remain available locally. */
export function rollbackConfigurationOverride(receipt: ConfigurationOverrideReceipt): void {
  const state = receipts.get(receipt)
  if (state === undefined || state.rolledBack) throw new ConfigurationOverrideError('changed')
  unchanged(state.backup)
  unchanged(state.after)
  save(state.after, state.before.contents)
  state.rolledBack = true
```

</details>

#### 缺口

- 缺完成率或实际节省时间数据
  **影响**：不能给团队迁移结论
  **进一步探讨**：固定一个已审阅版本实际走两条路并记录退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

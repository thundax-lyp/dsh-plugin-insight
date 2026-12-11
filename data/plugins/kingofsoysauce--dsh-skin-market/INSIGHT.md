# DSH Skin Market

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[5d11888](https://github.com/kingOfSoySauce/dsh-skin-market/tree/5d11888d986bf873cc331a3ef4dce36bc373af1a)

<!-- BEGIN META -->
[![GitHub ★ 358](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=358&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kingOfSoySauce/dsh-skin-market) [![npm 30d 15,197](https://img.shields.io/static/v1?label=npm+30d&message=15%2C197&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skin-market) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-skin-market)
<!-- END META -->

> **功能**：在 DeepSeek Harness 设置内浏览皮肤，检查安装目标，并管理皮肤的启停、更新与配置。

> **亮点**：目录选择、来源确认和运行回执位于同一设置入口，减少手工查找包后再跨界面核对的步骤。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：共享 HOME 的修复会影响其他 profile；原生管理器未知或待重启时，保存选择并不能证明皮肤已正确加载。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 哪个目标会被拿去安装或更新？](#detail-section-11)
  - [Q02 · 落盘和加载怎样向用户分别回执？](#detail-section-12)
  - [Q03 · 共享覆盖何时可修复，影响范围是谁？](#detail-section-13)
  - [Q04 · 什么任务有采用增量，怎样验证误操作减少？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有自己 DSH profile 的用户反复试验皮肤，并需要能恢复到原界面。[Q01](#research-q01)

直接按仓库说明安装精确包，随后在官方插件页检查当前外观和禁用结果。[Q04](#research-q04)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 目录与目标检查 | 选一个来源、版本可追溯的皮肤 | 目录声明不能代替构件审计 |
| 操作回执 | 核对安装、选择与运行状态 | 等待或重启时需看实际 Host |
| 覆盖修复 | 经用户确认调整共享开关 | 可信 HOME 与覆盖检查通过才可执行 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容的 DSH 客户端及 Web Server、Loader | 是 | 提供市场和管理接线 | 市场组件无法使用 |
| 网络、允许的包及下载安装权限 | 安装时 | 获取精确构件 | 停止修改并保留旧配置 |
| 可信 HOME 与已知覆盖层 | 仅自动修复 | 定位共享 patch | 拒绝自动修复 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选包 | 用户在隔离配置核对目录项和来源 | 锁定包与版本 |
| 启用 | 工作台提交启用后核对状态 | 已保存或待重启分别处理 |
| 退出 | 用户在市场或官方插件页停用 | 查看真实外观并保留原配置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 目录访问及构件下载 | 阅读来源和兼容性 | 首装用时未知 |
| 持续 | Host 与包存储 | 核对跟踪和重启 | 更新和回退频次未知 |
| 失败恢复 | 保留测试 HOME 或备份 | 核对真实启停并恢复 | 共享层改变须额外审查 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 确定目标 | 固定版本、提交与来源校验 | 实际供应链及全量兼容 |
| 操作反馈 | 区分已落盘、等待及重启 | 真实宿主误重试是否减少 |

> **思考**：共享 HOME 的修复会影响其他 profile；原生管理器未知或待重启时，保存选择并不能证明皮肤已正确加载。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：目录选择、来源确认和运行回执位于同一设置入口，减少手工查找包后再跨界面核对的步骤。[Q01](#research-q01) [Q02](#research-q02)

按操作跟踪原生回执与回退状态；用待重启显式保留不确定性，共享配置回滚拒绝覆盖后续外部改动。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

共享 HOME 的修复会影响其他 profile；原生管理器未知或待重启时，保存选择并不能证明皮肤已正确加载。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在独立 HOME 试一个你原本就会核查的皮肤。官方页和市场状态冲突时先停，恢复原配置再继续。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定提交及上次研究提交未见核心实现文件变化。本次复核了市场源码与目录策略变化，仍无完整宿主或真实安装测试。

- 已检查：作者 README、包清单、源码路径 src/install-policy.ts、src/lifecycle.ts、src/configuration-override.ts、src/self-update.ts、src/routes.ts、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定目录及构件策略、回执与共享覆盖逻辑。皮肤包逐件审计和真实宿主回归不在本轮核查内。
- 下一步：同一隔离 DSH HOME 记录装前、落盘、加载、重启和退出的实际状态，再对照不同入口。[Q04](#research-q04)

**分析版本**

- **仓库**：[kingOfSoySauce/dsh-skin-market](https://github.com/kingOfSoySauce/dsh-skin-market)
- **版本号**：0.1.85（[固定提交 5d11888](https://github.com/kingOfSoySauce/dsh-skin-market/tree/5d11888d986bf873cc331a3ef4dce36bc373af1a)）
- **版本日期**：2026-12-11（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证：将精确构件和待重启动作做成可交接回执，或可减少重复发起安装；用同包重试次数和回退结果证伪。[Q04](#research-q04)

同一隔离 DSH HOME 记录装前、落盘、加载、重启和退出的实际状态，再对照不同入口。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .ts | source | 69 | 17480 | 15331 | 1090 | — |
| .md | source | 9 | 17067 | — | — | 152549 |
| .js | source | 50 | 13972 | 13197 | 803 | — |
| .mjs | source | 27 | 4579 | 3697 | 600 | — |
| .tsx | source | 5 | 5056 | 4595 | 199 | — |
| .ts | test | 87 | 21552 | 19519 | 566 | — |
| .tsx | test | 15 | 6436 | 6023 | 92 | — |
| .ts | example | 4 | 134 | 81 | 33 | — |
| .tsx | example | 1 | 128 | 109 | 10 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/kingOfSoySauce/dsh-skin-market/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/kingOfSoySauce/dsh-skin-market/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)

暂未获取：近30天关闭。

统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH Web 和桌面用户能否用市场试用可追溯的外观包，并确认安装、落盘启用和实际生效？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪个目标会被拿去安装或更新？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合反复试皮肤且要回到既有 DSH 配置的使用者，相比手工找包、改 profile 和核定来源，市场能把目录行关联到具体版本、提交与完整性数据。固定提交中的安装政策只有包名匹配、无伴随件、版本范围、提交格式及来源约束均适用才将审阅项切换到新观察到的构件。npm 来源还须声明完整性，旧 commit 的构建批准不随新 commit 继承。无效政策保留原审阅安装字段。这个约束保存安装对象，不能证明构件内容可信或宿主一定兼容。

皮肤更新调用对应的托管更新路径或安装路径，随后核对当前安装版本与预设来源，不匹配则走失败处理。市场升级使用自身的 npm 发布目标和构件验证，下载结束后仍可能待重启；这和刷新皮肤目录是不同操作。本轮固定仓在上次研究后主要替换目录、站点及安装政策数据，核心实现文件在比较两棵提交树时未变化。新目录项仍要按来源约束逐条适用，未逐件核验全目录包。

#### 证据与依据

**依据 1 · 源码核查**：[src/install-policy.ts:40-66](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/install-policy.ts#L40-L66)

限制消费的版本范围、提交与 npm 完整性。

<details>
<summary>查看原文（27行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[src/install-policy.ts:69-92](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/install-policy.ts#L69-L92)

目标变化时不沿用先前构建许可，失败政策保留旧审阅目标。

<details>
<summary>查看原文（24行）</summary>

```text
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
}

/**
 * Apply every valid release observation. Invalid or inapplicable policies are
 * skipped one by one, so a bad observation can never take the whole catalog
 * (or an individual entry) down; callers keep the reviewed v1 fallback.
```

</details>

**依据 3 · 源码核查**：[src/lifecycle.ts:3072-3092](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/lifecycle.ts#L3072-L3092)

皮肤更新后重验目标与版本。

<details>
<summary>查看原文（21行）</summary>

```text
      if (prefetched === undefined) this.update(operation, 'resolving')
      let installationStarted = false
      try {
        if (this.hostKind !== 'desktop') await this.syncPnpmMetadata(operation, '正在清理旧的兼容适配')
        if (this.hostKind !== 'desktop' && readDependencies(this.options.profileDir)[skin.package] !== originalSpec) throw new MarketMessageError('更新来源在安装准备期间发生变化，请刷新后重试', 'failure.updateSourceChangedProblem')
        if (prefetched === undefined) this.update(operation, 'downloading')
        installationStarted = true
        const managed = operation.kind === 'update' ? this.managedUpdateTargetFor(skin) : undefined
        const appliedByHost = managed === undefined ? false : await this.managedUpdateSkin(skin, operation, managed)
        if (!appliedByHost) await this.installPackage(skin, operation, previousState, target, prefetched)
        skin = this.adoptInstalledLoaderRowId(skin, operation)
        await this.applyCompatibility(skin, operation)
        this.update(operation, 'validating')
        const validation = validateInstalledSkin(this.options.profileDir, skin, { allowArtifactRisk: true, hostKind: this.hostKind })
        if (!validation.ok) throw new Error(validation.reason)
        this.assertReplacementArtifact(this.options.profileDir, skin, operation)
        if (validation.version !== skin.install.version || !reviewedInstalledSpecMatches(this.options.profileDir, skin, readDependencies(this.options.profileDir)[skin.package], { allowArtifactRisk: true, hostKind: this.hostKind })) {
          throw new Error(`installed package did not change to the reviewed source/version ${skin.install.target}`)
        }
        if (operation.kind === 'migrate' && readDependencies(this.options.profileDir)[skin.package] !== skin.install.npm?.version) {
          throw new Error('npm 换源后未保存精确版本，已停止并恢复原有安装')
```

</details>

**依据 4 · 源码核查**：[src/self-update.ts:671-696](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/self-update.ts#L671-L696)

市场自身安装目标再验证，报告已安装和待重启。

<details>
<summary>查看原文（26行）</summary>

```text
      // Resolve this version online. `--prefer-offline` would reuse a stale
      // packument that still lacks the latest we just read from npm.
      setOperation(operation, { phase: 'downloading', message: '正在下载皮肤市场更新包', messageKey: 'common.marketOperationDownloading' })
      mutationStarted = true
      await run(['add', `${MARKET_NPM_PACKAGE}@${targetRelease.version}`, '--reporter=ndjson'])
      const materialized = validateNpmArtifact(profileDir, { name: MARKET_NPM_PACKAGE, ...targetRelease })
      if (!materialized.ok || materialized.version === undefined) {
        throw new Error(`市场更新未通过构件校验，不能确认更新成功：${materialized.reason ?? '未物化预期版本或可加载入口'}`)
      }
      // A managed transaction that completed remains authoritative even when
      // cancellation arrived too late. Web cancellation still restores its
      // frozen pre-operation state before returning a cancelled result.
      if (controller.signal.aborted && !managerOwned) throw new Error('更新已取消')
      installedVersion = materialized.version
      restartRequired = true
      const options = releaseOptions.length > 0 ? releaseOptions : [targetRelease]
      const choice = releaseChoice(options)
      cached = { checkedAt: Date.now(), status: choice.status, options }
      selectedRelease = choice.release
      // A failed installBundle refusal is not this update's outcome; the
      // overlay replaced the package instead.
      const appliedByManager = overlaidInPlace ? undefined : lastResult?.management?.application
      setOperation(operation, {
        phase: 'done',
        ...(appliedByManager === undefined ? {} : { application: appliedByManager }),
        restartRequired: true,
```

</details>

#### 缺口

- 本轮新增目录中的皮肤没有逐个安装
  **影响**：目录扩充不能推定兼容范围扩大
  **进一步探讨**：任选一个声明来源完整的新增条目核对 profile 与实际加载状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 落盘和加载怎样向用户分别回执？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

提交变更后按 operation ID 查询对象。原生管理器返回 indeterminate 时，生命周期改为 waiting 并留住未知状态，不能把提交当成功；任何一次管理动作要求重启，后续 applied 回执也不会清除先前的重启要求。兼容路径可以在确认选择已保存的情况下明确告诉用户目标未加载，须手动重启。

选择回滚处理的是本次文件快照或原生组件状态，等待中的操作不贸然回滚；原生组件身份变化会报错并提示到官方插件页核对。无热更新条件下恢复选择仍可能等待重启，错误出现后要确认实际在用外观，再决定是否重试。相比只看安装命令退出码，此设计能向用户呈现实际下一步，但没有同版本 Host 的超时和恢复执行证据。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.ts:339-365](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/routes.ts#L339-L365)

操作查询、重试语义与找不到 ID 的明确分支。

<details>
<summary>查看原文（27行）</summary>

```text
    register({ kind: 'prefix', path: '/dsh-skin-market/operations', handler: async (request, response) => {
      const parts = new URL(request.url ?? '/', 'http://localhost').pathname.split('/').filter(Boolean)
      const cancelling = parts.at(-1) === 'cancel'
      const retrying = parts.at(-1) === 'retry'
      const id = cancelling || retrying ? parts.at(-2) ?? '' : parts.at(-1) ?? ''
      if (cancelling || retrying) {
        if (!method(request, response, 'POST')) return
        if (!matchesOrigin(request)) return sendError(response, 403, 'same-origin request required')
        try {
          if (cancelling) return sendJson(response, 202, lifecycle.cancel(id))
          if (updaterBusy() !== undefined) return sendError(response, 409, updaterBusy())
          const { action, acknowledgeCompatibility, compatibilityContext, artifactContext, configurationContext } = await readOperationRetry(request)
          if (updaterBusy() !== undefined) return sendError(response, 409, updaterBusy())
          const retried = configurationContext !== undefined
            ? lifecycle.retry(id, action, acknowledgeCompatibility, compatibilityContext, artifactContext, configurationContext)
            : artifactContext !== undefined
              ? lifecycle.retry(id, action, acknowledgeCompatibility, compatibilityContext, artifactContext)
              : lifecycle.retry(id, action, acknowledgeCompatibility, compatibilityContext)
          return sendJson(response, 202, { operationId: retried.id })
        } catch (error) {
          return sendError(response, 409, error)
        }
      }
      if (!method(request, response, 'GET')) return
      const operation = lifecycle.operations.get(id)
      if (operation === undefined) return sendError(response, 404, 'operation not found')
      sendJson(response, 200, operation)
```

</details>

**依据 2 · 源码核查**：[src/lifecycle.ts:730-745](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/lifecycle.ts#L730-L745)

indeterminate、覆盖和 restart-required 状态不同。

<details>
<summary>查看原文（16行）</summary>

```text
  private acceptManagement(result: CommandResult, operation?: Operation, subject?: SkinEntry): void {
    const managed = result.management
    if (managed?.indeterminate === true) {
      this.unresolvedManager = true
      if (operation !== undefined) this.update(operation, 'waiting', this.waitingReason, this.unresolvedManager ? 'common.operationResultUnknown' : 'common.operationResultPending')
      throw new Error(this.waitingReason)
    }
    if (managed?.application !== undefined && operation !== undefined) {
      // A selection change can involve several native calls. A later applied
      // toggle does not make an earlier restart requirement disappear.
      if (managed.application !== 'applied' || operation.application !== 'restart-required') operation.application = managed.application
      if (managed.application === 'restart-required') operation.restartRequired = true
      if (managed.pendingBuilds !== undefined) this.pendingBuildKeys.set(operation.id, managed.pendingBuilds)
    }
    if (result.exitCode !== 0 || managed?.application === 'overridden') {
      throw new ManagedOperationError(result, officialOperationFailure(result)?.message || result.stderr || result.stdout || '官方插件管理操作未完成', subject?.id)
```

</details>

**依据 3 · 源码核查**：[src/lifecycle.ts:2732-2762](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/lifecycle.ts#L2732-L2762)

恢复选择与恢复运行态的差异，恢复失败要求人工核对。

<details>
<summary>查看原文（31行）</summary>

```text
  private async rollbackSelection(previous: PersistedMarketState, snapshot: { manifest: FileSnapshot; patch: FileSnapshot }): Promise<void> {
    if (this.disposed || this.waitingReason !== undefined) return
    const operation = this.profileLockOwner === null ? undefined : this.operations.get(this.profileLockOwner)
    try {
      if (this.management === undefined) {
        restoreManifest(this.options.profileDir, snapshot.manifest)
        restoreFile(profilePatchFile(this.options.profileDir), snapshot.patch)
      }
      if (this.management !== undefined && operation !== undefined) {
        await this.restoreNativeBundles(operation, false)
        for (const { skin, enabled } of this.componentUndo.get(operation.id)?.values() ?? []) {
          const manifest = packageManifest(this.options.profileDir, skin.package)
          const bundled = (manifest?.dsh as { bundle?: unknown } | undefined)?.bundle !== undefined
          const component = await this.officialComponent(skin, bundled)
          if (component === undefined) throw new Error('回退时皮肤主组件身份已变化，请在官方插件页核对状态')
          if (component.enabled !== enabled) this.acceptManagement(await this.awaitLifecycle(this.management.setPluginEnabled(component.entryId, enabled)), operation, skin)
        }
        await this.restoreNativeBundles(operation)
      }
      writeMarketState(this.options.profileDir, previous)
      if (this.management === undefined) await this.replayLocked(false)
      if (this.management !== undefined && operation?.restartRequired === true) {
        // Rollback restores the saved selection, but a native no-HMR result
        // cannot confirm that the currently loaded appearance was restored.
        const restored = readMarketState(this.options.profileDir)
        for (const skinId of new Set([...this.enabledSkinIds(restored), operation.skinId])) this.recordRestart(restored, skinId, true)
        writeMarketState(this.options.profileDir, restored)
      }
    } catch (error) {
      if (operation !== undefined && this.waitingReason === undefined) this.recoveryErrors.set(operation.id, '原有启停选择恢复未完成，请先核对实际状态后再操作')
      throw error
```

</details>

**依据 4 · 源码核查**：[src/lifecycle.ts:2822-2828](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/lifecycle.ts#L2822-L2828)

已保存但不加载的具体提示。

```text
    operation.application = 'restart-required'
    operation.restartRequired = true
    this.recordRestart(next, skin.id, true)
    writeMarketState(this.options.profileDir, next)
    writeOperationMessage(operation, `启停选择已保存，目标当前未加载；请手动重启 Desktop App\n${diagnostic}`, 'common.operationSelectionSavedRestartDesktop', { diagnostic })
    logEvent('warn', 'selection-saved-restart-required', diagnostic, operation.id)
    return true
```

#### 缺口

- 官方桌面和 Web 的实际回执顺序未验证
  **影响**：不能承诺关闭后立即回到默认外观
  **进一步探讨**：在隔离 profile 比较已保存、已启用、可视外观和异常恢复

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 共享覆盖何时可修复，影响范围是谁？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

使用已信任的宿主配置位置，目标是 DSH HOME 内共享 patch。现有运行环境提供未知或非空覆盖、HOME 不可信或共享 patch 等于当前 profile patch 时会阻止自动修复。可修组合先从一个原始快照检查全部目标，合并变动到内存后将目标、文件位置、目录身份和原内容纳入确认摘要，同 HOME 其他 profile 可能看到该修改。

应用时重新建计划并比较摘要，匹配才单次替换并留备份。回滚前重验备份文件和当前版本，拒绝覆盖修复以后的外部编辑。相比手改多个副本，精确识别共享层降低漏项，但使用者仍要确认所有共享 HOME 使用者接受一致设置。使用自己新建 HOME 的测试实例能把这种影响限制在试验里。

#### 证据与依据

**依据 1 · 源码核查**：[src/configuration-override.ts:227-236](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/configuration-override.ts#L227-L236)

信任来源、启动覆盖与路径重合门槛。

<details>
<summary>查看原文（10行）</summary>

```text
function trustedSource(options: ConfigurationOverrideOptions): SourceResult {
  if (options.overlays !== undefined && (!Array.isArray(options.overlays) || options.overlays.length > 0)) return { status: 'blocked', reason: '当前宿主含启动覆盖，无法只通过共享配置确认修复结果。', reasonKey: 'failure.configHostOverlays' }
  if (typeof options.home !== 'string' || options.home.trim() === '' || !isAbsolute(options.home)) return { status: 'blocked', reason: '宿主未提供可信的共享配置位置。', reasonKey: 'failure.configHomeUntrusted' }
  const home = resolve(options.home)
  const file = join(home, 'cordis.patch.yml')
  if (options.patchPath !== undefined && resolve(options.patchPath) === file) return { status: 'blocked', reason: '宿主的共享配置与当前配置位置重合，无法确认配置层级。', reasonKey: 'failure.configPathOverlap' }
  try { return readSource(file, home) } catch (error) {
    if ((error as NodeJS.ErrnoException).code === 'ENOENT') {
      try { homeIdentity(home) } catch { throw new ConfigurationOverrideError('unavailable') }
      return { status: 'none', file, reason: '共享配置中未找到目标开关覆盖。' }
```

</details>

**依据 2 · 源码核查**：[src/configuration-override.ts:307-319](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/configuration-override.ts#L307-L319)

批量修复锁定单一快照及共享影响。

<details>
<summary>查看原文（13行）</summary>

```text
  if (changes.length === 0) return { status: 'none', changes: [], reason: '共享配置没有阻止本次操作的组件开关覆盖。' }
  // All targets were inspected against the original snapshot. Combine edits in memory only;
  // no disk changes or intermediate backups occur until the whole batch is approved.
  let contents = source.contents
  for (const change of changes) {
    const target = canonical.find(target => target.skinId === change.skinId)!
    const result = prepareTarget(options, target, { ...source, contents })
    if (!('plan' in result)) throw new ConfigurationOverrideError('unsafe')
    contents = result.contents
  }
  const context = createHash('sha256').update(JSON.stringify({ targets: canonical, file: source.file,
    patchPath: options.patchPath, homeIdentity: source.homeIdentity, identity: source.identity.value, contents: source.contents })).digest('hex')
  return { source, contents, plan: { status: 'repairable', context, changes, reason: '可一次移除本次操作涉及的共享开关覆盖；同一 DSH home 下的所有配置共用这些设置。' } }
```

</details>

**依据 3 · 源码核查**：[src/configuration-override.ts:419-433](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/configuration-override.ts#L419-L433)

确认摘要、回滚时拒绝覆盖并发编辑。

<details>
<summary>查看原文（15行）</summary>

```text
/** Apply all approved removals in one atomic replacement, with one backup and receipt. */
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

- 实际托管宿主何时提供可验证 HOME 与 overlays 未测
  **影响**：无法给定统一自动修复可用列表
  **进一步探讨**：面对被拒绝的配置保留原状，在官方插件页检查真实设置层级

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么任务有采用增量，怎样验证误操作减少？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

对同一个隔离 DSH HOME 反复试验来源清楚的皮肤，市场将搜索、选目标、检查运行状态和停用串在一个设置页。经常手工核对 commit 的操作者可以少在终端、目录和设置之间切换一次，但仍要看包来源、构建许可和硬件或版本差异。网络和包下载发生在安装时，重启和按需恢复会占用人工时间，未验证具体开销。出错时停止重复发安装请求，通过官方插件页确认已安装和已启用项，需要共享修复先停下核对不同 profile 的设置。

待验证：把精确构件、当前加载与待重启动作做成可复制短回执，可能减少任务交接时另一人重新安装。拿同一受信皮肤，对照现有市场按钮与独立外部回执，在一台只用于此任务的 DSH 上统计误重试、复核操作次数和用户能否恢复默认外观。若错误率不降低或回执经常过时，沿用现有状态页。这个设想没有用来提高对已实现功能的评分。

#### 证据与依据

**依据 1 · 源码核查**：[src/routes.ts:258-274](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/routes.ts#L258-L274)

市场状态接口返回管理、安装环境及组件列表。

<details>
<summary>查看原文（17行）</summary>

```text
    register({ kind: 'exact', path: '/dsh-skin-market/state', handler: async (request, response) => {
      if (!method(request, response, 'GET')) return
      try {
        const profileBusy = lifecycle.waitingReason ?? updaterBusy()
        const profileBusyFields = profileBusy === undefined ? {} : routeMessageFields(profileBusy)
        sendJson(response, 200, {
          hostKind,
          installEnvironment: getInstallEnvironment(options.profile, profileDir),
          selectionPlanAvailable: options.runner.management !== undefined,
          management: options.runner.management === undefined ? undefined : { official: true, installRequiresRestart: options.runner.management.installRequiresRestart, capabilities: options.runner.management.capabilities() },
          profileBusy,
          ...(profileBusyFields.messageKey === undefined ? {} : { profileBusyKey: profileBusyFields.messageKey }),
          ...(profileBusyFields.messageParams === undefined ? {} : { profileBusyParams: profileBusyFields.messageParams }),
          runtime: options.runtime,
          skins: await lifecycle.runtimeStates(),
          installedClientPlugins: installedClientPlugins(profileDir, lifecycle.catalog),
          operation: lifecycle.currentOperation(),
```

</details>

**依据 2 · 源码核查**：[src/lifecycle.ts:730-745](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/lifecycle.ts#L730-L745)

结果未知和待重启的直接证据。

<details>
<summary>查看原文（16行）</summary>

```text
  private acceptManagement(result: CommandResult, operation?: Operation, subject?: SkinEntry): void {
    const managed = result.management
    if (managed?.indeterminate === true) {
      this.unresolvedManager = true
      if (operation !== undefined) this.update(operation, 'waiting', this.waitingReason, this.unresolvedManager ? 'common.operationResultUnknown' : 'common.operationResultPending')
      throw new Error(this.waitingReason)
    }
    if (managed?.application !== undefined && operation !== undefined) {
      // A selection change can involve several native calls. A later applied
      // toggle does not make an earlier restart requirement disappear.
      if (managed.application !== 'applied' || operation.application !== 'restart-required') operation.application = managed.application
      if (managed.application === 'restart-required') operation.restartRequired = true
      if (managed.pendingBuilds !== undefined) this.pendingBuildKeys.set(operation.id, managed.pendingBuilds)
    }
    if (result.exitCode !== 0 || managed?.application === 'overridden') {
      throw new ManagedOperationError(result, officialOperationFailure(result)?.message || result.stderr || result.stdout || '官方插件管理操作未完成', subject?.id)
```

</details>

**依据 3 · 源码核查**：[src/lifecycle.ts:2732-2762](https://github.com/kingOfSoySauce/dsh-skin-market/blob/5d11888d986bf873cc331a3ef4dce36bc373af1a/src/lifecycle.ts#L2732-L2762)

回退过程及不得视为运行态恢复的证据。

<details>
<summary>查看原文（31行）</summary>

```text
  private async rollbackSelection(previous: PersistedMarketState, snapshot: { manifest: FileSnapshot; patch: FileSnapshot }): Promise<void> {
    if (this.disposed || this.waitingReason !== undefined) return
    const operation = this.profileLockOwner === null ? undefined : this.operations.get(this.profileLockOwner)
    try {
      if (this.management === undefined) {
        restoreManifest(this.options.profileDir, snapshot.manifest)
        restoreFile(profilePatchFile(this.options.profileDir), snapshot.patch)
      }
      if (this.management !== undefined && operation !== undefined) {
        await this.restoreNativeBundles(operation, false)
        for (const { skin, enabled } of this.componentUndo.get(operation.id)?.values() ?? []) {
          const manifest = packageManifest(this.options.profileDir, skin.package)
          const bundled = (manifest?.dsh as { bundle?: unknown } | undefined)?.bundle !== undefined
          const component = await this.officialComponent(skin, bundled)
          if (component === undefined) throw new Error('回退时皮肤主组件身份已变化，请在官方插件页核对状态')
          if (component.enabled !== enabled) this.acceptManagement(await this.awaitLifecycle(this.management.setPluginEnabled(component.entryId, enabled)), operation, skin)
        }
        await this.restoreNativeBundles(operation)
      }
      writeMarketState(this.options.profileDir, previous)
      if (this.management === undefined) await this.replayLocked(false)
      if (this.management !== undefined && operation?.restartRequired === true) {
        // Rollback restores the saved selection, but a native no-HMR result
        // cannot confirm that the currently loaded appearance was restored.
        const restored = readMarketState(this.options.profileDir)
        for (const skinId of new Set([...this.enabledSkinIds(restored), operation.skinId])) this.recordRestart(restored, skinId, true)
        writeMarketState(this.options.profileDir, restored)
      }
    } catch (error) {
      if (operation !== undefined && this.waitingReason === undefined) this.recoveryErrors.set(operation.id, '原有启停选择恢复未完成，请先核对实际状态后再操作')
      throw error
```

</details>

#### 缺口

- 无对照任务或宿主完整执行结果
  **影响**：无法判断节时、误操作改善或持续采用必要性
  **进一步探讨**：独立计数首次成本、常态使用和恢复步骤，核对实际界面状态

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

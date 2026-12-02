# DSH Git Worktree 会话目标

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7763b3f](https://github.com/wloops/dsh-git-worktree/tree/7763b3fd95c8215f91446ec46d7a76431652c3f3)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wloops/dsh-git-worktree) [![npm 30d 3,715](https://img.shields.io/static/v1?label=npm+30d&message=3%2C715&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-git-worktree) [![最新发布 2026-11-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-git-worktree)
<!-- END META -->

> **功能**：为 DSH 会话提供独立 Git 目标状态和审阅连接。

> **亮点**：为 DSH 会话提供独立 Git 目标状态和审阅连接。 [Q01](#research-q01)

> **主要限制**：仅移除定时器不能证明自动清理已完成。[Q02](#research-q02)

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
  - [Q01 · 管理会话目标能带来什么？](#detail-section-11)
  - [Q02 · 目标、启动恢复和定时清理分别怎么发生？](#detail-section-12)
  - [Q03 · 怎样验证隔离回执并退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要核会话对应 Git 目标的维护者

手工维护已存在目录和会话对应关系。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 目标状态 | 会话、隔离目标和审阅关系 | 依赖宿主及 Git |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与匹配的 Git 工作区 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH 与匹配的 Git 工作区 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 为 DSH 会话提供独立 Git 目标状态和审阅连接。 | 实际收益未测 |

> **思考**：仅移除定时器不能证明自动清理已完成。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：为 DSH 会话提供独立 Git 目标状态和审阅连接。 [Q01](#research-q01)

插件构建持久化 JSON 注册表和 Git 执行端，按需创建隔离目标，并把模块接到命令、会话上下文和客户端控制面。启动时尝试恢复已登记状态，另有定时维护；错误只记录。插件退场会撤回监听及定时器。

<a id="detail-section-5"></a>

### 1.4 主要限制

仅移除定时器不能证明自动清理已完成。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

需要核多个会话 Git 根的维护者，可在已有临时工作区先试只读查看。相比手工记路径，组件能从宿主管理目标、审阅和恢复状态。若仓库、文件或退出状态无法核对，就回原 Git 工作流。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/session-checkout-module.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：对照原已存在的临时工作区查会话 ID、Git 根和可见差异。先只做审阅，保留数据和原目录。若状态与实际仓库不同，撤挂试用插件再核记录目录与当前会话；已创建或保留的目录须独立确认。

**分析版本**

- **仓库**：[wloops/dsh-git-worktree](https://github.com/wloops/dsh-git-worktree)
- **版本号**：0.12.6（[固定提交 7763b3f](https://github.com/wloops/dsh-git-worktree/tree/7763b3fd95c8215f91446ec46d7a76431652c3f3)）
- **版本日期**：2026-11-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

记录启停前后目标、磁盘及会话回执。[Q03](#research-q03)

对照原已存在的临时工作区查会话 ID、Git 根和可见差异。先只做审阅，保留数据和原目录。若状态与实际仓库不同，撤挂试用插件再核记录目录与当前会话；已创建或保留的目录须独立确认。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 22 | 2927 | — | — | 50847 |
| .mjs | source | 13 | 1664 | 1488 | 77 | — |
| .ts | source | 61 | 20119 | 18517 | 651 | — |
| .tsx | source | 20 | 3803 | 3509 | 86 | — |
| .ts | test | 50 | 11973 | 10963 | 100 | — |
| .tsx | test | 15 | 4808 | 4365 | 26 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/wloops/dsh-git-worktree/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/wloops/dsh-git-worktree/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/wloops/dsh-git-worktree/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：为 DSH 会话提供独立 Git 目标状态和审阅连接。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 管理会话目标能带来什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

Dsh 用户可从原会话查看绑定的 Git 工作区目标，由宿主登记隔离目录和审查服务。相对手工记会话路径，有统一状态入口；一个已登记目标仍须核实际仓库和文件边界。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:228-256](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/index.ts#L228-L256)

宿主工作区注册、目标和审查连接。

<details>
<summary>查看原文（29行）</summary>

```text
  const lookup = createDshLookupPort(ctx)
  const projectSkills = new ProjectSkillStore(join(stateDir, 'project-skills'))
  const git = createDshGitPort(ctx, { hooksPath, projectSkills, gitTimeoutMs: config.gitTimeoutMs, worktreeAddTimeoutMs: config.worktreeAddTimeoutMs })
  const files = createNodeFilesPort()
  const registry = new AtomicJsonCheckoutRegistry(join(stateDir, 'managed-checkouts.json'))
  mountProjectSkillProvider(ctx, registry)
  const module = createSessionCheckoutModule({
    lookup,
    git,
    files,
    registry,
    applyEngine: createSessionCheckoutApplyEngine({ projectSkills }),
    managedCheckoutsRoot: stateDir,
    createCheckoutId: randomUUID,
  })

  const deferred = mountDeferredWorktree(ctx, async agent => {
    const launch = await module.createDeferredTarget(agent.id)
    return launch.managedRoot
  })
  const workspaceClientFlavor = resolveWorkspaceClientFlavor(ctx)
  new WorktreeConsoleService(ctx, createWorktreeConsoleControlPlane({
    module,
    lookup,
    files,
    registry,
    git,
    reviewDiff: createGitWorktreeReviewDiffReader(projectSkills),
  }), deferred, workspaceClientFlavor)
```

</details>

#### 缺口

- 目标与真实 Git 状态未运行
  **影响**：错误位置会增加审查和恢复成本
  **进一步探讨**：只读用既有临时库核会话与仓库

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 目标、启动恢复和定时清理分别怎么发生？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

延后目标通过绑定锁进入模块。若已有持久绑定则检查现有目标，缺绑定才进入隔离创建。创建先核项目目录属于对应 Git 根，并拒绝使用身份不明的既有目录。成功后登记规范化后的目录和 Git 身份，把状态写为 ready，再返回目标检查。失败时发现有效的部分 checkout 或无法清理的残留，就保留恢复所需记录并报告；对跨 ref 与索引的中断，恢复也保留日志和交付物，让明确的恢复路径确认。到期维护只选择已保留、已安排且确实到期的记录，单项超时或失败记日志并继续。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:221-242](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/index.ts#L221-L242)

状态目录、注册表和实际 Git 接线。

<details>
<summary>查看原文（22行）</summary>

```text
export async function apply(ctx: Context, config: { stateDir?: string } & GitTimeoutOptions = {}): Promise<void> {
  validateGitTimeouts(config)
  const stateDir = resolveStateDir(config)
  mkdirSync(stateDir, { recursive: true })
  const hooksPath = join(stateDir, 'disabled-git-hooks')
  mkdirSync(hooksPath, { recursive: true })

  const lookup = createDshLookupPort(ctx)
  const projectSkills = new ProjectSkillStore(join(stateDir, 'project-skills'))
  const git = createDshGitPort(ctx, { hooksPath, projectSkills, gitTimeoutMs: config.gitTimeoutMs, worktreeAddTimeoutMs: config.worktreeAddTimeoutMs })
  const files = createNodeFilesPort()
  const registry = new AtomicJsonCheckoutRegistry(join(stateDir, 'managed-checkouts.json'))
  mountProjectSkillProvider(ctx, registry)
  const module = createSessionCheckoutModule({
    lookup,
    git,
    files,
    registry,
    applyEngine: createSessionCheckoutApplyEngine({ projectSkills }),
    managedCheckoutsRoot: stateDir,
    createCheckoutId: randomUUID,
  })
```

</details>

**依据 2 · 源码核查**：[src/index.ts:244-260](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/index.ts#L244-L260)

按需目标与宿主工具。

<details>
<summary>查看原文（17行）</summary>

```text
  const deferred = mountDeferredWorktree(ctx, async agent => {
    const launch = await module.createDeferredTarget(agent.id)
    return launch.managedRoot
  })
  const workspaceClientFlavor = resolveWorkspaceClientFlavor(ctx)
  new WorktreeConsoleService(ctx, createWorktreeConsoleControlPlane({
    module,
    lookup,
    files,
    registry,
    git,
    reviewDiff: createGitWorktreeReviewDiffReader(projectSkills),
  }), deferred, workspaceClientFlavor)

  registerTools(ctx, module)
  registerWorktreeCommand(ctx, module)
  registerSessionTargetContext(ctx, module)
```

</details>

**依据 3 · 源码核查**：[src/index.ts:268-284](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/index.ts#L268-L284)

定时与退出。

<details>
<summary>查看原文（17行）</summary>

```text
  // Startup recovery plus periodic expiry of retained worktrees. cordis's
  // typed Events map omits the runtime 'ready' event; the events service's
  // loose runtime signature covers it.
  const reconcileOnReady = ctx.events.on('ready', () => {
    void module.reconcile().catch((error) => {
      console.warn('[dsh-git-worktree] reconcile failed:', error)
    })
  })
  const retentionTimer = setInterval(() => {
    void module.cleanupExpiredRetained().catch((error) => {
      console.warn('[dsh-git-worktree] retained worktree maintenance failed:', error)
    })
  }, RETENTION_MAINTENANCE_INTERVAL_MS)
  retentionTimer.unref?.()
  ctx.effect(() => () => {
    reconcileOnReady()
    clearInterval(retentionTimer)
```

</details>

**依据 4 · 源码核查**：[src/session-checkout-module.ts:4173-4196](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/session-checkout-module.ts#L4173-L4196)

绑定锁、重用与实际目标检查。

<details>
<summary>查看原文（24行）</summary>

```text
    createDeferredTarget: sessionId => withBindingLock(async () => {
      const previous = getPersistedBinding(sessionId)
      if (previous?.target.kind === 'local') {
        const registry = dependencies.registry.read()
        delete registry.sessionBindings[sessionId]
        registry.revision += 1
        dependencies.registry.write(registry)
      }
      try {
        // An existing owner is reused, never implicitly advanced after delivery.
        const existing = getPersistedBinding(sessionId)
        const target = existing ? await inspectTarget(sessionId, true)
          : await bindTarget(sessionId, { kind: 'isolated' })
        const binding = getPersistedBinding(sessionId)
        const record = binding?.target.kind === 'isolated'
          ? dependencies.registry.read().managedCheckouts[binding.target.checkoutId] : undefined
        if (record?.ownerSessionId === sessionId && record.phase === 'discarded' && record.delivery.state === 'delivered') {
          // The model may discuss delivery and invoke beginNextIteration; the
          // existing runtime context forbids edits until that transition succeeds.
          return { targetSessionId: sessionId, target }
        }
        if (!record || record.ownerSessionId !== sessionId
          || !['ready', 'retained', 'finalized'].includes(target.checkout.phase)
          || !['ready', 'retained', 'finalized'].includes(record.phase) || !dependencies.files.exists(record.managedRoot)) {
```

</details>

**依据 5 · 源码核查**：[src/session-checkout-module.ts:4017-4033](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/session-checkout-module.ts#L4017-L4033)

目录身份与仓库归属核对。

<details>
<summary>查看原文（17行）</summary>

```text
      const managedGitRoot = pathCandidates
        .map(candidate => usingSibling ? candidate.siblingRoot : candidate.fallbackRoot)
        .find(candidate => !dependencies.files.exists(candidate))
      if (managedGitRoot === undefined) {
        if (usingSibling) {
          return bindTarget(sessionId, choice, createAttempt + 1, requestStartedAt, sourceSessionId)
        }
        throw new SessionCheckoutError(
          'checkout_mismatch',
          hostMessage('allWorktreeCheckoutIdentityPathsAlreadyExistUnknownDirectories'),
        )
      }
      const projectRelativePath = relative(localGitRoot, localRoot)
      if (projectRelativePath.startsWith('..') || isAbsolute(projectRelativePath)) {
        throw new SessionCheckoutError('checkout_mismatch', hostMessage('theProjectRootIsNotInsideItsGitCheckout'))
      }
      const managedRoot = join(managedGitRoot, projectRelativePath)
```

</details>

**依据 6 · 源码核查**：[src/session-checkout-module.ts:4086-4099](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/session-checkout-module.ts#L4086-L4099)

登记 ready 和 Git 身份。

<details>
<summary>查看原文（14行）</summary>

```text
        const readyRegistry = dependencies.registry.read()
        const readyRecord: ManagedCheckoutRecord = {
          ...record,
          managedRoot: canonicalManagedRoot,
          managedGitRoot: canonicalManagedGitRoot,
          gitDir: created.gitDir,
          phase: 'ready',
          journal: null,
          revision: record.revision + 1,
        }
        readyRegistry.managedCheckouts[checkoutId] = readyRecord
        readyRegistry.revision += 1
        dependencies.registry.write(readyRegistry)
        return inspectIsolated(binding)
```

</details>

**依据 7 · 源码核查**：[src/session-checkout-module.ts:4100-4128](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/session-checkout-module.ts#L4100-L4128)

部分 checkout 与不明残留保留恢复状态。

<details>
<summary>查看原文（29行）</summary>

```text
      } catch (error) {
        finishFailedCreation(sessionId, checkoutId, error, replacedDeliveredBinding)
        let partialCheckout: GitCheckoutSnapshot | null = null
        try {
          // 仓库内布局下，残余目录会被 git 识别为上层主仓库 checkout；
          // 有效 worktree 必须带 .git 文件（git worktree add 创建），否则视为残余。
          if (dependencies.files.exists(join(managedGitRoot, '.git'))) {
            partialCheckout = await dependencies.git.inspect(managedRoot)
          }
        } catch {
          partialCheckout = null
        }
        if (partialCheckout) {
          markRecoveryRequired(record)
          throw error
        }

        let residueRemoved = false
        try {
          residueRemoved = dependencies.files.removeEmptyDirectoryTree(managedGitRoot)
        } catch {
          residueRemoved = false
        }
        if (!residueRemoved) {
          markRecoveryRequired(record)
          throw new SessionCheckoutError(
            'recovery_required',
            hostMessage('worktreeCreationFailedAndTheRemainingDirectoryContainsUnknown'),
          )
```

</details>

**依据 8 · 源码核查**：[src/session-checkout-module.ts:1056-1067](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/session-checkout-module.ts#L1056-L1067)

恢复不把单个 ref 当作交付已完成。

<details>
<summary>查看原文（12行）</summary>

```text
      if (
        current.phase === 'mutating'
        && (current.journal?.operation === 'finalize_preview' || current.journal?.operation === 'finish')
        && (current.journal.step === 'updating_ref' || current.journal.step === 'replacing_index')
      ) {
        // HEAD/ref alone cannot prove that the adjacent index replacement and working-tree preservation completed.
        // Preserve delivery, receipt, retained artifacts and journal until an explicit recovery path can verify all facts.
        record = {
          ...current,
          phase: 'recovery_required',
          revision: current.revision + 1,
        }
```

</details>

**依据 9 · 源码核查**：[src/session-checkout-module.ts:3686-3704](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/session-checkout-module.ts#L3686-L3704)

到期筛选和失败继续维护。

<details>
<summary>查看原文（19行）</summary>

```text
  async function cleanupExpiredRetained(now = Date.now()): Promise<string[]> {
    const expired = Object.values(dependencies.registry.read().managedCheckouts).filter((record) => (
      record.phase === 'retained'
      && record.delivery.state === 'retained'
      && record.delivery.cleanup === 'scheduled'
      && record.delivery.expiresAt !== null
      && record.delivery.expiresAt <= now
    ))
    const cleaned: string[] = []
    for (const record of expired) {
      try {
        // 到期保留清理同样受收敛超时保护，避免单个占用记录卡住后续启动。
        const result = await withCleanupTimeout(record.checkoutId, () => cleanupFinalized(record))
        if (result?.cleaned) cleaned.push(record.checkoutId)
      } catch (error) {
        console.warn(`[session-checkout] expired retained Worktree cleanup skipped: ${error instanceof Error ? error.message : String(error)}`)
      }
    }
    return cleaned
```

</details>

#### 缺口

- 重启后前后状态及在途请求未测
  **影响**：仅移除定时器不能证明自动清理已完成
  **进一步探讨**：在离线替身中核 recover 与 cleanup 分别出现的回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验证隔离回执并退出？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

对照原已存在的临时工作区查会话 ID、Git 根和可见差异。先只做审阅，保留数据和原目录。若状态与实际仓库不同，撤挂试用插件再核记录目录与当前会话；已创建或保留的目录须独立确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:268-284](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/index.ts#L268-L284)

可停止新的维护调度。

<details>
<summary>查看原文（17行）</summary>

```text
  // Startup recovery plus periodic expiry of retained worktrees. cordis's
  // typed Events map omits the runtime 'ready' event; the events service's
  // loose runtime signature covers it.
  const reconcileOnReady = ctx.events.on('ready', () => {
    void module.reconcile().catch((error) => {
      console.warn('[dsh-git-worktree] reconcile failed:', error)
    })
  })
  const retentionTimer = setInterval(() => {
    void module.cleanupExpiredRetained().catch((error) => {
      console.warn('[dsh-git-worktree] retained worktree maintenance failed:', error)
    })
  }, RETENTION_MAINTENANCE_INTERVAL_MS)
  retentionTimer.unref?.()
  ctx.effect(() => () => {
    reconcileOnReady()
    clearInterval(retentionTimer)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:249-260](https://github.com/wloops/dsh-git-worktree/blob/7763b3fd95c8215f91446ec46d7a76431652c3f3/src/index.ts#L249-L260)

控制面与原始 Git 审查。

<details>
<summary>查看原文（12行）</summary>

```text
  new WorktreeConsoleService(ctx, createWorktreeConsoleControlPlane({
    module,
    lookup,
    files,
    registry,
    git,
    reviewDiff: createGitWorktreeReviewDiffReader(projectSkills),
  }), deferred, workspaceClientFlavor)

  registerTools(ctx, module)
  registerWorktreeCommand(ctx, module)
  registerSessionTargetContext(ctx, module)
```

</details>

#### 缺口

- 旧状态留存及资源花费未测
  **影响**：退出仍可能保留目录和复核工作
  **进一步探讨**：记录启停前后目标、磁盘及会话回执

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

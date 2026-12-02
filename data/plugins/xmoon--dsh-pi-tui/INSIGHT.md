# DSH Pi TUI

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[d21d8ed](https://github.com/XMoon/dsh-pi-tui/tree/d21d8ede79afbe70c1aeb849829552684748c93a)

<!-- BEGIN META -->
[![GitHub ★ 25](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=25&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/XMoon/dsh-pi-tui) [![npm 30d 3,641](https://img.shields.io/static/v1?label=npm+30d&message=3%2C641&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmoon76/dsh-pi-tui) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xmoon76/dsh-pi-tui)
<!-- END META -->

> **功能**：在终端使用 DeepSeek Harness 会话，区分直接运行与独立客户端退出。

> **亮点**：让工作区下的继续会话与当前操作状态能在终端一起确认，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：退出终端与中止宿主工作是不同状态。未知和换会话都阻止把取消结果写成已停止，见 [Q03](#research-q03)。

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
  - [Q01 · 终端入口怎样复用已有宿主会话？](#detail-section-11)
  - [Q02 · 继续会话如何限制在当前工作区？](#detail-section-12)
  - [Q03 · 离开终端和停止会话如何区分？](#detail-section-13)
  - [Q04 · 怎样试用才能知道接续是否更省事？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：终端开发者重新进入一个正在处理的 DSH 工作区，继续原任务或只离开界面。

使用已有 DSH Web 或默认终端入口，在列表中手工选会话和核对状态。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 继续 | 匹配工作区中的主会话 | 需要有效成员证据 | 
 | 退出 | 终端关闭与任务停止 | 状态未确认时提示 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | Node 24.9+、相容 DSH 及其中的 Host 服务 | 基础 | 挂载终端和会话 | 组件无法正常启动 | 
 | TTY 与受控会话 | 终端试用 | 显示并接续原任务 | 保留原入口 | 
 | 独立 Host 与客户端合成 | Daemon 模式 | 远端工作和退出管理 | 需要独立确认 Host 状态 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 列出指定工作区和当前会话 | 知道期望 ID | 
 | 继续 | 以终端观察选中会话和任务 | 必须仍为预期工作区 | 
 | 离开 | 任选只离开界面或确认停止 | 回宿主查看实际工作状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 新版宿主与终端 | 核对运行方式 | 兼容与接入未知 | 
 | 持续 | 原宿主或 daemon 资源 | 核对工作区和任务状态 | 控制范围依已验证环境 | 
 | 退出 | 保留原 Web 和快照 | 另核独立宿主与任务 | 不能以窗口关闭推定停止 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 终端继续 | 选择属于工作区的主会话 | 实际迁移或误选率 | 
 | 退出 | 终端离开与任务停止分支 | 真实 daemon 生命周期 |

> **思考**：退出终端与中止宿主工作是不同状态。未知和换会话都阻止把取消结果写成已停止，见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：让工作区下的继续会话与当前操作状态能在终端一起确认，见 [Q01](#research-q01)、[Q02](#research-q02)。

区分终端、会话和 Host 的所有权。工作区恢复和异常分支可在源码独立对照。

<a id="detail-section-5"></a>

### 1.4 主要限制

退出终端与中止宿主工作是不同状态。未知和换会话都阻止把取消结果写成已停止，见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先在独立测试工作区使用现有会话验证继续并按需退出。[Q04](#research-q04) 若宿主或任务状态仍不清楚，回原入口核对。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查根挂载、运行选择、工作区继续与退出控制。没有实际终端或独立 Host 验收。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/app/bootstrap.ts、src/app/bootstrap/exit-intent.ts、src/app/bootstrap/runtime-selection.ts、src/app/bootstrap/session-launch-intent.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 bundle 的终端会话、运行组合和退场，不研究全插件集合或网络操作。
- 下一步：获授权的真实宿主做同一工作区继续、切会话后旧选择、普通退出与停止确认。

**分析版本**

- **仓库**：[XMoon/dsh-pi-tui](https://github.com/XMoon/dsh-pi-tui)
- **版本号**：0.5.9（[固定提交 d21d8ed](https://github.com/XMoon/dsh-pi-tui/tree/d21d8ede79afbe70c1aeb849829552684748c93a)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

对比 Web 手工选取和终端的受约束恢复，在同一批自有任务上观察误选、取消确认和重新接续，见 [Q04](#research-q04)。

获授权的真实宿主做同一工作区继续、切会话后旧选择、普通退出与停止确认。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 50 | 40171 | — | — | 388205 |
| .ts | source | 857 | 420194 | 275129 | 123965 | — |
| .ts | example | 9 | 1284 | 886 | 294 | — |
| .md | example | 4 | 136 | — | — | 1126 |
| .ts | test | 1071 | 738120 | 620073 | 77189 | — |
| .cjs | example | 2 | 97 | 90 | 4 | — |
| .mjs | source | 231 | 114466 | 90052 | 19178 | — |
| .mts | source | 38 | 13005 | 10407 | 1942 | — |
| .mjs | example | 14 | 7628 | 6293 | 1044 | — |
| .mjs | test | 103 | 53076 | 45715 | 4961 | — |

</details>

**活跃度**

[![Issue 未关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/XMoon/dsh-pi-tui/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 36](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=36&color=737b86&logo=github)](https://github.com/XMoon/dsh-pi-tui/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 33](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=33&color=737b86&logo=github)](https://github.com/XMoon/dsh-pi-tui/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：终端操作者能否回到原工作区会话，同时明确离开终端是否停止任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 终端入口怎样复用已有宿主会话？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

根 bundle 组合启动、终端应用和相关 Host 服务。固定入口走应用运行选择，直接组合构建直接适配，独立客户端传入预组装 runtime；没有该 runtime 时的非直接组合拒绝而不是暗建新宿主。对已有 DSH 开发者，价值在终端继续既有任务，非新业务执行权限。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:174-197](https://github.com/XMoon/dsh-pi-tui/blob/d21d8ede79afbe70c1aeb849829552684748c93a/cordis.patch.yml#L174-L197)

终端应用实际注入。

<details>
<summary>查看原文（24行）</summary>

```text
    - id: tui-app
      name: '@xmoon76/dsh-pi-tui'
      # `workspaceRegistry` is injected, not merely looked up: D2.4 Direct fork
      # must observe the official workspace membership, and Cordis must have
      # finished the registry's one-time history bootstrap before the surface
      # can fork. The row below is this bundle's own, so the dependency is
      # self-contained and a profile that disables it fails loud instead of
      # silently forking without workspace inheritance.
      # `pluginManager` is injected for the P1-A Plugin Manager surface: the
      # dsh-base layer already mounts it (disabled only without a profile),
      # so this is an explicit lifecycle ordering dependency, never a second
      # package-manager row.
      # `piTuiPerformanceReady` is the bundle's own Host projection gate: the
      # surface must not mount without its performance authority, so a profile
      # that disables the `pi-tui-performance-host` row fails loudly here
      # instead of silently falling back to a Client-side estimate.
      # `deepseekAccount` and `webServer` are the DeepSeek Account authority and
      # its browser callback listener: the surface must not mount before both
      # are published, otherwise the Account page could start a sign-in the
      # Host cannot complete.
      inject: [tuiStartup, piTuiExtensions, authorization, workspaceRegistry, pluginManager, jobController, piTuiPerformanceReady, deepseekAccount, webServer]
      disabled: !!js "ctx.get('tuiDaemonStartup') !== undefined"
      config:
        sessionId: ''
```

</details>

**依据 2 · 源码核查**：[src/index.ts:208-214](https://github.com/XMoon/dsh-pi-tui/blob/d21d8ede79afbe70c1aeb849829552684748c93a/src/index.ts#L208-L214)

根运行入口。

```text
 * wire the surface to the agent, and subscribe to the session firehose.
 * @param ctx - plugin context carrying core services.
 * @param config - validated config with the optional resumed session id.
 */
export function apply(ctx: Context, config: Config): void {
  applyRunner(ctx, config)
}
```

**依据 3 · 源码核查**：[src/app/bootstrap/runtime-selection.ts:36-56](https://github.com/XMoon/dsh-pi-tui/blob/d21d8ede79afbe70c1aeb849829552684748c93a/src/app/bootstrap/runtime-selection.ts#L36-L56)

运行模式选择和拒绝。

<details>
<summary>查看原文（21行）</summary>

```text
export async function selectApplicationRuntime(
  selection: ApplicationRuntimeSelection,
): Promise<SelectedApplicationRuntime> {
  if (selection.preselected !== undefined) return selection.preselected
  if (selection.kind !== 'direct') {
    // Fail closed: the only Remote composition that exists is the internal
    // split Client's pre-assembled core. Building the retired M3 in-process
    // aggregate here would create a second production Host graph.
    throw new Error(
      'tui-runner: no pre-assembled Remote application runtime was provided; '
      + 'the in-process Remote composition is test-only',
    )
  }
  const direct = selection.createDirect()
  return {
    kind: 'direct',
    backend: direct.backend,
    owners: direct.owners,
    retirement: direct.retirement,
    disposeTransport: async (): Promise<void> => {},
  }
```

</details>

#### 缺口

- 真实 TTY 和不同宿主未验
  **影响**：终端可用性仍待确认
  **进一步探讨**：用隔离会话核对启动和已有任务

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 继续会话如何限制在当前工作区？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

启动先等工作区预检，必须得到确认的 WorkspaceId。自动候选另做活性验证；如果异步结果回来时工作区 revision 已变则旧结果失效。继续策略保留官方列表顺序，只选当前成员中的首个主会话，子代理不算。没有合适会话时以原入口人工确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/app/bootstrap.ts:1624-1662](https://github.com/XMoon/dsh-pi-tui/blob/d21d8ede79afbe70c1aeb849829552684748c93a/src/app/bootstrap.ts#L1624-L1662)

工作区确认和代际复核。

<details>
<summary>查看原文（39行）</summary>

```text
      // `awaitWorkspacePreflight()` only waits for work that already started;
      // `-c` owns the ONE preflight that resolves an already-authorized launch
      // proposal through the existing Host Workspace lifecycle.
      await sessionRuntime.preflightWorkspace()
      if (lifecycleController.signal.aborted) return 'aborted'
      const workspace = workspaceNextIntent.snapshot()
      if (workspace.intent?.kind !== 'workspace-id' || workspace.status !== 'confirmed') {
        return {
          kind: 'stop',
          notice: { text: 'Cannot continue: the Host workspace is not confirmed for this launch', kind: 'info' },
        }
      }
      const workspaceId = workspace.intent.workspaceId
      const capturedRevision = workspace.revision
      const autoProvenance = workspace.provenance === 'auto'
      const autoProofCurrent = async (): Promise<boolean> =>
        !autoProvenance || (autoWorkspaceRevalidate !== undefined && await autoWorkspaceRevalidate(lifecycleController.signal) === true)
      const launchProofNotice = (): { readonly kind: 'stop'; readonly notice: { readonly text: string; readonly kind: 'info' } } => ({
        kind: 'stop',
        notice: { text: 'Cannot continue: the verified local workspace changed — choose a Host workspace', kind: 'info' },
      })
      const proofCurrent = await autoProofCurrent()
      // The proof is async: abort or a newer Workspace revision always wins
      // over a late result, including a late false that would otherwise publish
      // a stale "choose a workspace" notice against a replaced launch.
      if (lifecycleController.signal.aborted) return 'aborted'
      if (!workspaceIntentStillCurrent(capturedRevision, workspaceId)) return { kind: 'superseded' }
      if (!proofCurrent) return launchProofNotice()
      // ONE official membership baseline, released exactly once. A stream that
      // ends/fails before its baseline, or a baseline without the confirmed
      // WorkspaceId, is NOT an empty membership.
      let baseline: readonly SessionWorkspaceFact[] | undefined
      let facts: WorkspaceFactsHandle | undefined
      try {
        // The handle stays OPEN across the roster read. Its generation token is
        // the proof that the membership baseline and the roster came from the
        // same Remote Connection generation; a replacement in between makes the
        // paired decision unusable instead of stitching old membership onto a
        // new roster.
```

</details>

**依据 2 · 源码核查**：[src/app/bootstrap/session-launch-intent.ts:31-43](https://github.com/XMoon/dsh-pi-tui/blob/d21d8ede79afbe70c1aeb849829552684748c93a/src/app/bootstrap/session-launch-intent.ts#L31-L43)

工作区成员内选择。

<details>
<summary>查看原文（13行）</summary>

```text
/**
 * The `-c` choice: the FIRST row of the official main roster that is a
 * non-subagent member of the confirmed Host Workspace. The roster order is
 * kept verbatim (the Host already orders newest-first); this function never
 * re-sorts and never falls back to a different Workspace.
 */
export function chooseContinueSession(
  rows: readonly LaunchSessionRow[],
  workspaceSessionIds: readonly string[],
): string | undefined {
  const members = new Set(workspaceSessionIds)
  return rows.find(row => row.origin !== 'subagent' && members.has(row.id))?.id
}
```

</details>

#### 缺口

- 真实成员和排序错误路径未验
  **影响**：可能不便恢复任务
  **进一步探讨**：双工作区做同一静态列表核对

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 离开终端和停止会话如何区分？

**研究主题**：缺陷与关键质疑

#### 完整回答

退出动作先读取当前后端和会话状态，有打开的决定时不重复叠加。普通 Direct 退出或 daemon 客户端分离不会通过该分支管理 Host。明确 Stop 要对捕获活会话发起，完成前后都核对身份；只有收到停止结果才推进，会话变化或不确定状态按未证实处理；客户端自有 shell 需另核。特殊 Host 停止选择还需独立条件。

#### 证据与依据

**依据 1 · 源码核查**：[src/app/bootstrap/exit-intent.ts:663-699](https://github.com/XMoon/dsh-pi-tui/blob/d21d8ede79afbe70c1aeb849829552684748c93a/src/app/bootstrap/exit-intent.ts#L663-L699)

确切会话停止及未知分支。

<details>
<summary>查看原文（37行）</summary>

```text
  const runStop = async (
    identity: CapturedChoice,
    epoch: number,
    controller: AbortController,
  ): Promise<void> => {
    const live = identity.live
    if (live === undefined) throw new Error('a daemon Stop requires a captured live Session')
    open = exitChoiceStopping(select, dismiss)
    presenter()?.update(open)
    // The Stopping presentation is SYNCHRONOUS: a higher-priority Host modal
    // may withdraw the choice from inside that very update (dismiss/dispose),
    // which aborts this controller. The Stop may only leave with the choice
    // that dispatched it still open, this wait still current and un-aborted,
    // and the captured identity unchanged — otherwise zero Cancel, zero commit.
    if (disposed || open === undefined || stopWait !== controller || controller.signal.aborted) return
    if (!identityCurrent(identity)) return
    const outcome = await deps.stopCurrentWork(live, controller.signal)
    // The choice (or the whole coordinator) was withdrawn while waiting: its
    // abort/settlement owns the state now, and no exit may be committed.
    if (disposed || stopWait !== controller) return
    stopWait = undefined
    if (outcome.kind === 'stopped') {
      // The idle proof is bound to the exact generation; the commit re-checks
      // the captured identity and the operation epoch after the close-time
      // focus callbacks.
      if (!identityCurrent(identity)) {
        settleUnconfirmed('The captured session is no longer current.')
        return
      }
      // The Agent idle proof does not prove a Client-owned shell finished; the
      // stopped line is withheld while a shell is still running.
      const workStopped = !deps.facts.capture().shellRunning
      if (interceptHostStopConfirm(identity, deps.facts.capture(), workStopped, epoch)) return
      commitAfterClose(identity, workStopped, epoch)
      return
    }
    settleUnconfirmed(outcome.detail)
```

</details>

**依据 2 · 源码核查**：[src/app/bootstrap/exit-intent.ts:702-729](https://github.com/XMoon/dsh-pi-tui/blob/d21d8ede79afbe70c1aeb849829552684748c93a/src/app/bootstrap/exit-intent.ts#L702-L729)

常规退出与特殊条件。

<details>
<summary>查看原文（28行）</summary>

```text
  const request = (entry: ExitIntentEntry): void => {
    if (disposed) return
    // One choice at a time: a repeated exit key/slash while the choice (or the
    // Stop wait) owns the decision must never stack a second window or send a
    // second cancel.
    if (open !== undefined) return
    const facts = deps.facts.capture()
    const backend = deps.facts.currentBackend()
    const decision = classifyExitIntent({
      currentBackend: backend,
      sessionPresence: facts.scope.sessionId === undefined ? 'none' : 'live',
      activity: facts.activity,
      entry,
    })
    switch (decision) {
      case 'direct-exit':
      case 'client-detach': {
        // M6 UX PR2: the ONE post-decision confirm. Only a daemon Client that
        // earned the transient daemon→direct conversion intent is asked about
        // the old Host, and only after a FRESH authoritative Backend read
        // confirms it; every ordinary exit/detach commits directly and never
        // stops a Host. A Direct exit always commits directly.
        if (backend === 'daemon' && deps.facts.hostStopIntentCurrent()) {
          verifyThenOpenHostStop(facts, backend, false)
          return
        }
        deps.commit({ workStopped: false })
        return
```

</details>

#### 缺口

- 真实 daemon 退出与任务延续未验证
  **影响**：不能以界面关闭替代任务验收
  **进一步探讨**：用获授权测试任务分别确认退出与停止

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用才能知道接续是否更省事？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

需要匹配 Node、DSH 和终端服务。在已有备用入口的工作区，用两个彼此可区分的测试会话比较手工查找和自动继续，记录错误选取、真实活动状态与退出后的任务。缺依赖、无法证明工作区或退出后任务无法确认时保留原 UI。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:104-113](https://github.com/XMoon/dsh-pi-tui/blob/d21d8ede79afbe70c1aeb849829552684748c93a/package.json#L104-L113)

bundle 组合。

<details>
<summary>查看原文（10行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": [
        "./cordis.patch.yml",
        "./generated/web-access/cordis.patch.yml",
        "./generated/dsh-presets/standard.patch.yml",
        "./generated/dsh-presets/ptc.patch.yml",
        "./generated/dsh-presets/minimal.patch.yml",
        "./generated/dsh-presets/cordis.patch.yml"
      ]
```

</details>

**依据 2 · 源码核查**：[package.json:342-344](https://github.com/XMoon/dsh-pi-tui/blob/d21d8ede79afbe70c1aeb849829552684748c93a/package.json#L342-L344)

声明的 Node 与 DSH 要求。

```text
  "engines": {
    "node": ">=24.9.0",
    "dsh": ">=0.2.2-rc.3"
```

**依据 3 · 源码核查**：[src/app/bootstrap.ts:278-283](https://github.com/XMoon/dsh-pi-tui/blob/d21d8ede79afbe70c1aeb849829552684748c93a/src/app/bootstrap.ts#L278-L283)

缺权威设置服务明确失败。

```text
function canonicalPreferenceRefs(ctx: Context): TuiConfigRefs {
  const refs = ctx.get('piTuiPreferences') as TuiConfigRefs | undefined
  if (refs === undefined) {
    throw new Error('tui-runner: the canonical "piTuiPreferences" service is missing from the Direct composition')
  }
  return refs
```

**依据 4 · 源码核查**：[src/app/bootstrap/exit-intent.ts:702-729](https://github.com/XMoon/dsh-pi-tui/blob/d21d8ede79afbe70c1aeb849829552684748c93a/src/app/bootstrap/exit-intent.ts#L702-L729)

退出对照。

<details>
<summary>查看原文（28行）</summary>

```text
  const request = (entry: ExitIntentEntry): void => {
    if (disposed) return
    // One choice at a time: a repeated exit key/slash while the choice (or the
    // Stop wait) owns the decision must never stack a second window or send a
    // second cancel.
    if (open !== undefined) return
    const facts = deps.facts.capture()
    const backend = deps.facts.currentBackend()
    const decision = classifyExitIntent({
      currentBackend: backend,
      sessionPresence: facts.scope.sessionId === undefined ? 'none' : 'live',
      activity: facts.activity,
      entry,
    })
    switch (decision) {
      case 'direct-exit':
      case 'client-detach': {
        // M6 UX PR2: the ONE post-decision confirm. Only a daemon Client that
        // earned the transient daemon→direct conversion intent is asked about
        // the old Host, and only after a FRESH authoritative Backend read
        // confirms it; every ordinary exit/detach commits directly and never
        // stops a Host. A Direct exit always commits directly.
        if (backend === 'daemon' && deps.facts.hostStopIntentCurrent()) {
          verifyThenOpenHostStop(facts, backend, false)
          return
        }
        deps.commit({ workStopped: false })
        return
```

</details>

#### 缺口

- 真实工具、成本和退出未验
  **影响**：只支持受控试用
  **进一步探讨**：记录手工与自动选择、实际任务状态

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

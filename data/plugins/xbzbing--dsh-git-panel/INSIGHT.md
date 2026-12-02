# DSH Git Panel

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[3bd2d49](https://github.com/xbzbing/dsh-git-panel/tree/3bd2d4977002b7084c310fa262804dbb31cd6e0b)

<!-- BEGIN META -->
[![GitHub ★ 65](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=65&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xbzbing/dsh-git-panel) [![npm 30d 9,775](https://img.shields.io/static/v1?label=npm+30d&message=9%2C775&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xbzbing/dsh-git-panel) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@xbzbing/dsh-git-panel)
<!-- END META -->

> **功能**：在 DSH 审阅仓库变化与操作回执。

> **亮点**：在 DSH 审阅仓库变化与操作回执。 [Q01](#research-q01)

> **主要限制**：确认计数可能和实际状态不同。[Q02](#research-q02)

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
  - [Q01 · Git Panel 能解决哪些审阅步骤？](#detail-section-11)
  - [Q02 · 全量操作如何限定范围，报错后哪些已有变化？](#detail-section-12)
  - [Q03 · 怎样留退路并验证预览漂移？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：想在 DSH 会话旁审阅 Git 变化的维护者

在独立 Git 查看器核工作区。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Git 面板 | 差异、状态与回执 | 需要当前工作区和 Git |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web、Git 与可信工作区 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH Web、Git 与可信工作区 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 在 DSH 审阅仓库变化与操作回执。 | 实际收益未测 |

> **思考**：确认计数可能和实际状态不同。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在 DSH 审阅仓库变化与操作回执。 [Q01](#research-q01)

界面提交全量意图，宿主重新取状态并筛工作区侧。状态失真时拒绝；暂存项未全部进入目标。未跟踪项操作早于后续受跟踪操作，部份失败时已有项目可能被移除，回执会分别报告。预览和实际目标取样时间仍不同。

<a id="detail-section-5"></a>

### 1.4 主要限制

确认计数可能和实际状态不同。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

需要在 DSH 核多个 Git 变化的维护者，可先对照只读状态。相比单独切出查看器，面板把文件差异和回执留在工作区。若预览、Git 状态或仓库范围对不上，就回原 Git 工具。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/host/index.ts、src/client/ChangesTab.tsx、src/host/actions.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：先在临时工作区只读查看差异，拿两次 git 状态模拟并发更改。保留原文件和索引，发现范围漂移或部分失败就暂停，从备份及实际状态核对。可用快照版本或确定目标列表让二次验证有真实对照。

**分析版本**

- **仓库**：[xbzbing/dsh-git-panel](https://github.com/xbzbing/dsh-git-panel)
- **版本号**：1.17.3（[固定提交 3bd2d49](https://github.com/xbzbing/dsh-git-panel/tree/3bd2d4977002b7084c310fa262804dbb31cd6e0b)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

登记原件和前后工作区差异，评估快照假设。[Q03](#research-q03)

先在临时工作区只读查看差异，拿两次 git 状态模拟并发更改。保留原文件和索引，发现范围漂移或部分失败就暂停，从备份及实际状态核对。可用快照版本或确定目标列表让二次验证有真实对照。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 90 | 4620 | — | — | 117676 |
| .mjs | source | 3 | 401 | 268 | 116 | — |
| .tsx | source | 57 | 15823 | 11255 | 3842 | — |
| .ts | source | 166 | 33715 | 22955 | 9163 | — |
| .mjs | test | 169 | 52632 | 43274 | 6406 | — |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/xbzbing/dsh-git-panel/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 审阅仓库变化与操作回执。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · Git Panel 能解决哪些审阅步骤？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

维护者可从 DSH 展示范围审阅变化并作选择, 新版宿主在挂载时遇已占用的服务保留现有实例。适合先查只读差异和暂存状态；视图和仓库真实内容需可互证。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-12](https://github.com/xbzbing/dsh-git-panel/blob/3bd2d4977002b7084c310fa262804dbb31cd6e0b/cordis.patch.yml#L1-L12)

实际宿主及客户端。

<details>
<summary>查看原文（12行）</summary>

```text
# dsh-git-panel bundle patch: insert the host half as one cordis row.
# The package's dsh.bundle.patch points here; the row's host half
# (lib/host/index.js) loads as a plain cordis plugin, and the dsh.client
# metadata composes the browser half (lib/client.js).
- insert:
    - id: git-panel
      name: '@xbzbing/dsh-git-panel'
      config:
        timeoutMs: 8000
        maxBytes: 4194304
        maxChanges: 1000
        refreshIntervalMs: 30000
```

</details>

**依据 2 · 源码核查**：[src/host/index.ts:325-344](https://github.com/xbzbing/dsh-git-panel/blob/3bd2d4977002b7084c310fa262804dbb31cd6e0b/src/host/index.ts#L325-L344)

新版服务重复挂载保护。

<details>
<summary>查看原文（20行）</summary>

```text
function apply(ctx: Context, config: unknown): void {
  // Non-strict on purpose: the question is whether the key is taken, not
  // whether its provider is active. A sibling fiber that registered the
  // service moments ago is still in state 1 (loading) while it applies, and a
  // provider restart reloads every dependent in the same batch — a strict
  // lookup returns undefined in both windows, the next `provide` then throws
  // "already registered".
  if (ctx.get(SERVICE_KEY, false) !== undefined) {
    ctx.logger.warn('%s: %s is already registered; this mount leaves the existing service in place', PLUGIN_NAME, SERVICE_KEY)
    return
  }
  new GitPanelService(ctx, config)
}

export default {
  name: PLUGIN_NAME,
  inject: GitPanelService.inject,
  Config: GitPanelService.Config,
  apply,
}
```

</details>

**依据 3 · 源码核查**：[src/client/ChangesTab.tsx:1184-1203](https://github.com/xbzbing/dsh-git-panel/blob/3bd2d4977002b7084c310fa262804dbb31cd6e0b/src/client/ChangesTab.tsx#L1184-L1203)

把未跟踪和暂存分别展示。

<details>
<summary>查看原文（20行）</summary>

```text
    discardAllOpen
      ? renderConfirmModal({
        title: t('changes.discardAllTitle'),
        body: t('changes.discardAllBody', { count: snapshot.stats.modified + snapshot.stats.untracked }),
        extra: (() => {
          const notes: JSX.Element[] = []
          if (snapshot.stats.untracked > 0) {
            notes.push(h('div', { key: 'untracked', className: 'gp-modal__confirmtext' }, t('changes.discardAllUntracked', { count: snapshot.stats.untracked })))
          }
          if (snapshot.stats.staged > 0) {
            notes.push(h('div', { key: 'staged', className: 'gp-modal__confirmtext' }, t('changes.discardAllStaged', { count: snapshot.stats.staged })))
          }
          return notes.length > 0 ? h('div', { key: 'notes' }, notes) : null
        })(),
        confirmLabel: t('changes.discard'),
        danger: true,
        error,
        confirmBusy: busy,
        busyLabel: t('changes.discarding'),
        onConfirm: () => void discardAllConfirmed(),
```

</details>

#### 缺口

- 多仓与 UI 一致性未运行
  **影响**：可能读错当前 Git 仓
  **进一步探讨**：按两个临时库核当前变化与索引

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 全量操作如何限定范围，报错后哪些已有变化？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

界面提交全量意图，宿主重新取状态并筛工作区侧。状态失真时拒绝；暂存项未全部进入目标。未跟踪项操作早于后续受跟踪操作，部份失败时已有项目可能被移除，回执会分别报告。预览和实际目标取样时间仍不同。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/ChangesTab.tsx:667-672](https://github.com/xbzbing/dsh-git-panel/blob/3bd2d4977002b7084c310fa262804dbb31cd6e0b/src/client/ChangesTab.tsx#L667-L672)

意图来自 UI。

```text
  // "Discard all" (confirmed): one host-side action — it re-resolves the full
  // change set itself, so it stays correct even while the list is truncated.
  const discardAllConfirmed = async (): Promise<void> => {
    const ok = await run({ kind: 'discard-all' })
    if (ok) setDiscardAllOpen(false)
  }
```

**依据 2 · 源码核查**：[src/host/actions.ts:884-905](https://github.com/xbzbing/dsh-git-panel/blob/3bd2d4977002b7084c310fa262804dbb31cd6e0b/src/host/actions.ts#L884-L905)

重扫、分界与拒绝。

<details>
<summary>查看原文（22行）</summary>

```text
  if (request.action.kind === 'discard-all') {
    const status = await runCommand(deps.run, ['git', 'status', '--porcelain=v1', '-z', '--untracked-files=all'], root, 'discard-all-status', deps.signal)
    if ('failure' in status) return { ok: false, error: { code: 'git-unavailable', message: status.failure instanceof Error ? status.failure.message : String(status.failure) } }
    if (status.run.cancelled) return { ok: false, error: { code: 'cancelled' } }
    if (status.run.timedOut) return { ok: false, error: { code: 'timeout' } }
    if (status.run.exitCode !== 0) {
      const failure = classifyActionFailure(status.run.stdout, status.run.stderr, status.run.exitCode ?? -1)
      return { ok: false, error: failure }
    }
    if (status.run.stdoutLossy) {
      return { ok: false, error: { code: 'status-lossy', message: 'status output was clipped; refusing to discard an incomplete change set' } }
    }
    const all = parseStatus(status.run.stdout)
    // Working-tree side only: staged-only entries are out of scope (same
    // contract as the picked batch), so `:w` picks are the whole target set.
    const paths = [...new Set(all.filter((c) => !c.staged).map((c) => c.path))].sort()
    if (paths.length === 0) {
      const snapshot = await snapshotForSession(deps, config, request.sessionId, { repo: request.repo })
      if (!snapshot.ok) return { ok: false, error: { code: 'git-error', message: 'snapshot after action failed' } }
      return { ok: true, snapshot: snapshot.value, output: '' }
    }
    request = { ...request, action: { kind: 'discard', paths } }
```

</details>

**依据 3 · 源码核查**：[src/host/actions.ts:1184-1203](https://github.com/xbzbing/dsh-git-panel/blob/3bd2d4977002b7084c310fa262804dbb31cd6e0b/src/host/actions.ts#L1184-L1203)

嵌套仓或部分失败的回执。

<details>
<summary>查看原文（20行）</summary>

```text
    if (await looksLikeRepository(deps, target)) {
      const code = removedCount === 0 ? 'nested-repo' : 'nested-repo-partial'
      const detail = removedCount === 0 ? '' : `; ${removedCount} path(s) already removed`
      return { ok: false, result: { ok: false, error: { code, message: `repository directory: ${path}${detail}` } } }
    }
    try {
      await deps.fs.remove(target)
      removedCount += 1
    } catch (e) {
      failures.push(`${path}: ${e instanceof Error ? e.message : String(e)}`)
    }
  }
  if (failures.length > 0) {
    // Named shortfalls: which paths failed, and that the tracked half of the
    // request never ran because the untracked deletions are attempted first.
    const skipped = tracked.length > 0 ? `; ${tracked.length} tracked path(s) not restored` : ''
    return {
      ok: false,
      result: { ok: false, error: { code: 'git-error', message: `could not discard ${failures.length} path(s): ${failures.join('; ')}${skipped}` } },
    }
```

</details>

#### 缺口

- 确认前后二次状态漂移未运行
  **影响**：确认计数可能和实际状态不同
  **进一步探讨**：只读比较交互前后工作区列表和索引

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样留退路并验证预览漂移？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先在临时工作区只读查看差异，拿两次 git 状态模拟并发更改。保留原文件和索引，发现范围漂移或部分失败就暂停，从备份及实际状态核对。可用快照版本或确定目标列表让二次验证有真实对照。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/ChangesTab.tsx:1184-1203](https://github.com/xbzbing/dsh-git-panel/blob/3bd2d4977002b7084c310fa262804dbb31cd6e0b/src/client/ChangesTab.tsx#L1184-L1203)

预览告知内容和确认。

<details>
<summary>查看原文（20行）</summary>

```text
    discardAllOpen
      ? renderConfirmModal({
        title: t('changes.discardAllTitle'),
        body: t('changes.discardAllBody', { count: snapshot.stats.modified + snapshot.stats.untracked }),
        extra: (() => {
          const notes: JSX.Element[] = []
          if (snapshot.stats.untracked > 0) {
            notes.push(h('div', { key: 'untracked', className: 'gp-modal__confirmtext' }, t('changes.discardAllUntracked', { count: snapshot.stats.untracked })))
          }
          if (snapshot.stats.staged > 0) {
            notes.push(h('div', { key: 'staged', className: 'gp-modal__confirmtext' }, t('changes.discardAllStaged', { count: snapshot.stats.staged })))
          }
          return notes.length > 0 ? h('div', { key: 'notes' }, notes) : null
        })(),
        confirmLabel: t('changes.discard'),
        danger: true,
        error,
        confirmBusy: busy,
        busyLabel: t('changes.discarding'),
        onConfirm: () => void discardAllConfirmed(),
```

</details>

**依据 2 · 源码核查**：[src/host/actions.ts:893-905](https://github.com/xbzbing/dsh-git-panel/blob/3bd2d4977002b7084c310fa262804dbb31cd6e0b/src/host/actions.ts#L893-L905)

后续实际范围自行重取。

<details>
<summary>查看原文（13行）</summary>

```text
    if (status.run.stdoutLossy) {
      return { ok: false, error: { code: 'status-lossy', message: 'status output was clipped; refusing to discard an incomplete change set' } }
    }
    const all = parseStatus(status.run.stdout)
    // Working-tree side only: staged-only entries are out of scope (same
    // contract as the picked batch), so `:w` picks are the whole target set.
    const paths = [...new Set(all.filter((c) => !c.staged).map((c) => c.path))].sort()
    if (paths.length === 0) {
      const snapshot = await snapshotForSession(deps, config, request.sessionId, { repo: request.repo })
      if (!snapshot.ok) return { ok: false, error: { code: 'git-error', message: 'snapshot after action failed' } }
      return { ok: true, snapshot: snapshot.value, output: '' }
    }
    request = { ...request, action: { kind: 'discard', paths } }
```

</details>

#### 缺口

- 回退结果未实测
  **影响**：未跟踪数据未必能从 Git 找回
  **进一步探讨**：登记原件和前后工作区差异，评估快照假设

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

# dsh-mnemon

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[09a0e78](https://github.com/omdsh-dev/dsh-mnemon/tree/09a0e78106160c5b3bb26f2da195622ab8ceb0fb)

<!-- BEGIN META -->
[![GitHub ★ 1,208](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C208&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-mnemon) [![npm 30d 153,454](https://img.shields.io/static/v1?label=npm+30d&message=153%2C454&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mnemon) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mnemon)
<!-- END META -->

> **功能**：为 DSH 提供分层记忆、回复旁写入回执、回合快照和独立的项目记忆配置。

> **亮点**：代码层把有出处的跨会话记忆和保存动作接到 DSH 回合。当前提交补足关闭弹窗后回读仍在运行的写入结果。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：页面生命周期之外的回执可达性、工作区和远程 Provider 双重作用域均需在独立项目试用中核对。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 关闭“存入记忆”后，任务回执如何回来？](#detail-section-11)
  - [Q02 · 会话首回合快照影响哪些后续读取？](#detail-section-12)
  - [Q03 · 两个工作区怎样获得各自的存储根与路由？](#detail-section-13)
  - [Q04 · 自动备份和当前版本诊断会带来哪些维护条件？](#detail-section-14)
  - [Q05 · 怎样判断回执与分层记忆比人工项目笔记更适合交接？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：频繁切换会话并交接同一项目的人可保存有复用价值的回复，在后续对话查回明确来源。[Q01](#research-q01) [Q05](#research-q05)

手工维护项目笔记并在新会话按需补入。结构稳定或仅需少量项目数据时，人工路径只需核对文件和提交。[Q05](#research-q05)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 回复旁保存 | 管理先前回答中可复用的信息 | 自动需要任务 Agent，组件内可重显回执 |
| 分层记忆 | 跨会话查找项目事实 | 配置工作区范围、快照策略和 Provider |
| 自动备份 | 周期推送已启用的仓库 | 需有明确远端和写权限 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容的 DSH 和 Node | 必需 | 装配 Host | 无法加载包 |
| 任务 Agent | 自动保存需要 | 判断写入目标并返回结果 | 用明确允许的直写位置 |
| Git 和第三方 Provider | 对应功能需要 | 外部备份和存储 | 可选择本地范围 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选范围 | 用户选择两个独立测试工作区 | 状态可查实际根 |
| 保存 | 用户在回复旁触发自动或指定写入 | 核对错误、等待或写入状态 |
| 复读 | 用户新开会话问虚构决定 | 引用正确，可查目标处记录 |
| 核对 | 用户与人工笔记对照 | 记录时间和项目命中 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | Node、DSH、测试空间 | 选择作用域和服务 | 未测配置时长 |
| 持续 | 任务 Agent 词元、Provider 和磁盘 | 核对回执与引用 | 未测调用成本 |
| 退出 | 检视备份或本地文件 | 核对误写和恢复 | 实际恢复时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 回执自动恢复 | 组件内 refs 保留处理状态 | 重载后查询 |
| 跨会话读写 | 回合快照、Provider 和工作区路由 | 历史正确性和减少人力 |
| 恢复 | 自动 Git 调度状态和关闭路径 | 备份恢复时长 |

> **思考**：页面生命周期之外的回执可达性、工作区和远程 Provider 双重作用域均需在独立项目试用中核对。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：代码层把有出处的跨会话记忆和保存动作接到 DSH 回合。当前提交补足关闭弹窗后回读仍在运行的写入结果。[Q01](#research-q01) [Q02](#research-q02)

区分弹窗生命周期、写入完成、快照冻结、工作区图键及远端备份状态。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

页面生命周期之外的回执可达性、工作区和远程 Provider 双重作用域均需在独立项目试用中核对。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

以独立空间做两条不同虚构决定作为验收，回执与实际目标都需可查。保留人工笔记作为退出方案。[Q01](#research-q01) [Q03](#research-q03) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核实安装接线、回执修复和作用域分支。未执行 DSH、Provider 或 Git 恢复试验。

- 已检查：作者 README、包清单、源码路径 .changeset/save-action-agent-receipt.md、.github/release-notes/v0.5.62.md、cordis.patch.yml、package.json、src/client/MnemonSaveAction.tsx、src/host/auto-backup.ts、src/host/lifecycle.ts、src/host/memory-snapshot.ts、src/host/plugin.ts、src/host/runtime.ts、src/host/storage-scope.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核对 0.5.62 标签版本语义和固定提交里的待发修补，范围为 DSH Host、Web 保存交互和本组件内 Provider 接口。
- 下一步：固定提交静态源码与已有正式档案对比。未执行插件或目标 DSH，也未对外写入。

**分析版本**

- **仓库**：[omdsh-dev/dsh-mnemon](https://github.com/omdsh-dev/dsh-mnemon)
- **版本号**：0.5.62（[固定提交 09a0e78](https://github.com/omdsh-dev/dsh-mnemon/tree/09a0e78106160c5b3bb26f2da195622ab8ceb0fb)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

假设可追踪回执配合工作区范围核验能降低跨会话交接的查找时间；对照笔记发生串项目、误报成功或耗时无收益时否决。[Q05](#research-q05)

固定提交静态源码与已有正式档案对比。未执行插件或目标 DSH，也未对外写入。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 155 | 12849 | — | — | 278915 |
| .mjs | source | 22 | 4207 | 3971 | 44 | — |
| .ts | source | 351 | 57617 | 53675 | 114 | — |
| .ts | test | 121 | 55718 | 50622 | 1306 | — |
| .tsx | source | 78 | 16168 | 15135 | 8 | — |
| .tsx | test | 21 | 17035 | 15328 | 440 | — |
| .mjs | example | 31 | 3482 | 3280 | 72 | — |
| .cjs | example | 1 | 18 | 17 | 0 | — |
| .ts | example | 19 | 1898 | 1764 | 50 | — |
| .tsx | example | 2 | 182 | 169 | 4 | — |
| .mjs | test | 7 | 2216 | 1971 | 110 | — |
| .md | example | 4 | 40 | — | — | 217 |

</details>

**活跃度**

[![Issue 未关闭 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=27&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-mnemon/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 83](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=83&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-mnemon/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 80](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=80&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-mnemon/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对 DSH 会话中的记忆写入能否在关闭弹窗后回读，且确认跨会话读取、工作区范围与备份的约束。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 关闭“存入记忆”后，任务回执如何回来？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

主要场景是项目交接前保存一条值得复用的回复。DSH 装配的 Host 登记工具与设置，Web 在回复旁提供入口。自动选择将内容和消息标识交给 supervise，指定位置走直接写入。当前版本在组件实例内用 inFlightRef 记录在途任务，同时阻止重复提交。任务结束时，打开状态立即显示结果，关闭状态把成功或错误交给 unseenRef，下次打开消费。关闭按钮只收起窗口，Promise 可以继续。若消息组件卸载、页面重载或客户端断线，此组件内回执的持久可达性仍要另外验证。该变化来自当前提交的变更集，不能归为已发出的 0.5.62 npm 修复。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:29-44](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/cordis.patch.yml#L29-L44)

服务端 bundle 启用记忆

<details>
<summary>查看原文（16行）</summary>

```text
        })()
      config:
        - id: mnemon
          # Core/Host and default settings. Sources own their independent Entries.
          name: dsh-mnemon
          config:
            routingGuidance: true
            lifecycleEnabled: true
            recallMode: guided
            writebackMode: guided
            idleReviewMs: 30000
            tabEnabled: true
            writeEnabled: true
            remoteAccess: read-only
            timeoutMs: 10000
            defaultRecallLimit: 10
```

</details>

**依据 2 · 源码核查**：[src/client/MnemonSaveAction.tsx:170-208](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/client/MnemonSaveAction.tsx#L170-L208)

关闭及重开保留在途任务和未读结果

<details>
<summary>查看原文（39行）</summary>

```text
  const openRef = useRef(open)
  const prevOpenRef = useRef(open)
  const requestVersionRef = useRef(0)
  if (prevOpenRef.current !== open) {
    prevOpenRef.current = open
    requestVersionRef.current += 1
  }
  openRef.current = open
  const inFlightRef = useRef<{ content: string; destination: SaveDestination } | undefined>(undefined)
  const unseenRef = useRef<SaveOutcome | undefined>(undefined)

  const closePanel = (): void => {
    requestVersionRef.current += 1
    openRef.current = false
    onOpenChange(false)
  }

  useEffect(() => {
    if (!open) {
      setWriteEnabled(undefined)
      setTaskAgent(undefined)
      setStatus(undefined)
      setChosen(undefined)
      setCandidate(undefined)
      setTruncated(false)
      setMissing(false)
      setSubmitting(inFlightRef.current !== undefined)
      setOutcome(null)
      setUsage(undefined)
      return
    }
    const requestVersion = ++requestVersionRef.current
    let alive = true
    setSubmitting(inFlightRef.current !== undefined)
    const unseen = unseenRef.current
    unseenRef.current = undefined
    const restored = unseen ?? inFlightRef.current
    if (restored !== undefined) setChosen(restored.destination)
    if (unseen !== undefined) setOutcome(unseen)
```

</details>

**依据 3 · 源码核查**：[src/client/MnemonSaveAction.tsx:255-282](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/client/MnemonSaveAction.tsx#L255-L282)

自动与直接写入分流，完成时按打开状态送回执

<details>
<summary>查看原文（28行）</summary>

```text
  const answered = outcome !== null && outcome.error === undefined && outcome.content === content && outcome.destination === destination
  const placeReady = runtimeTarget === undefined || usage !== undefined
  const canSubmit = content !== '' && !submitting && writeEnabled === true && selected !== undefined && selected.disabled !== true
    && placeReady && placeNote?.blocked !== true && !answered

  const submit = (): void => {
    if (!canSubmit || inFlightRef.current !== undefined) return
    const target = destination
    inFlightRef.current = { content, destination: target }
    setSubmitting(true)
    setOutcome(null)
    const client = new MnemonClient(connection, sessionId)
    const written: Promise<Omit<SaveOutcome, 'content' | 'destination'>> = target === 'agent'
      ? client.supervise(content, messageId).then(result => ({ action: result.action, summary: result.summary, unembedded: (result.unembedded ?? []).length > 0 }))
      : saveDirectly(client, target, selected?.label ?? target, content, t)
    void written
      .then(result => ({ content, destination: target, ...result, ...embeddingManagement(settingsScope.getSnapshot()) }),
        (reason: unknown) => ({ content, destination: target, error: message(reason) }))
      .then((result: SaveOutcome) => {
        inFlightRef.current = undefined
        if (openRef.current) {
          setOutcome(result)
          setSubmitting(false)
        } else {
          unseenRef.current = result
        }
        if (isRuntimePlace(target) && result.error === undefined) setUsage(undefined)
      })
```

</details>

**依据 4 · 源码核查**：[src/client/MnemonSaveAction.tsx:296-311](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/client/MnemonSaveAction.tsx#L296-L311)

在途底部关闭操作与重复提交门控

<details>
<summary>查看原文（16行）</summary>

```text
  return (
    <Modal
      open={open}
      onClose={closePanel}
      title={t('saveAction.title')}
      closeLabel={t('saveAction.close')}
      description={t(direct ? 'saveAction.hintDirect' : 'saveAction.hint')}
      className={css.modal as string}
      contentClassName={css.modalContent as string}
      footer={(
        <>
          <Button variant="outline" className={css.modalAction} onClick={closePanel}>
            {submitting || outcome !== null ? t('saveAction.close') : t('common.cancel')}
          </Button>
          <Button variant="primary" className={css.modalAction} disabled={!canSubmit} onClick={submit}>
            {direct ? (submitting ? t('saveAction.saving') : t('saveAction.save')) : (submitting ? t('saveAction.submitting') : t('saveAction.submit'))}
```

</details>

**依据 5 · 源码核查**：[.changeset/save-action-agent-receipt.md:1-7](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/.changeset/save-action-agent-receipt.md#L1-L7)

待发布的补丁变更说明

```text
---
"dsh-mnemon": patch
---

Keep the Task Agent receipt or error when the Save to memory dialog is closed and reopened during an Auto save, and keep the footer button enabled as Close while a save is running so it matches the modal close button.

在“存入记忆”对话框执行自动选择（任务 Agent）保存期间关闭并重新打开对话框时，保留任务 Agent 的回执或错误提示，并在保存进行中将底部按钮保持为可用的“关闭”，与弹窗右上角关闭按钮行为一致。
```

#### 缺口

- 页面 reload 后回执是否仍可上查。
  **影响**：用户可能无法确认刚提交的写入。
  **进一步探讨**：在同一回复测试关闭再打开，并另测卸载后按消息或任务查回执。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话首回合快照影响哪些后续读取？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

分层来源通过当前回合视图聚合。生命周期根据配置把 session-start 转换成快照 freeze。冻结分支只在仍有当前内容、已有快照、无 checkpoint 且所有快照的 boundary 和 branchVisibility 一致时沿用。变化后的 checkpoint、换边界及 BM25 召回仍通过各自条件计算。因此一次快照冻结只能说明相同边界下的快照复用，回合检索、其他视图和持久写入还要分别核对。当前源保留这条旧限制。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/lifecycle.ts:547-554](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/host/lifecycle.ts#L547-L554)

根据配置选冻结策略

```text
  private planSnapshot(options: MemorySnapshotOptions): ReturnType<typeof prepareMemorySnapshot> {
    const presentation = options.recall?.view.view
    const view = presentation ?? this.memoryTurn?.current?.context.view
    const wake = this.config.lifecycleEnabled && !this.memoryTurn?.excluded ? this.memoryWake(presentation) : undefined
    const ranges = wake === undefined ? undefined : runtimeSnapshotRanges(wake)
    const refresh = this.config.runtimeMemory.snapshotRefresh
    return prepareMemorySnapshot(this.agent.session, wake?.text, wake === undefined ? undefined : memorySnapshotState(view, refresh, this.agent),
      { ...options, readOnlyPtc: readOnlyPtcMemory(this.agent), freeze: refresh === 'session-start', ...(ranges === undefined ? {} : { runtimeRanges: ranges }) })
```

**依据 2 · 源码核查**：[src/host/memory-snapshot.ts:157-182](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/host/memory-snapshot.ts#L157-L182)

冻结、边界、保留预算及 BM25 路径

<details>
<summary>查看原文（26行）</summary>

```text
  const latest = snapshots.at(-1)
  const freeze = options.freeze === true
  const frozen = freeze && options.checkpoint !== true && current !== undefined
    && state?.branchVisibility !== undefined && snapshots.length > 0
    && snapshots.every(snapshot => snapshot.state?.boundary === state.boundary
      && snapshot.state?.branchVisibility === state.branchVisibility)
  const appendOnly = options.deferRetirement === true && state?.branchVisibility !== undefined
    && (options.runtimeRanges?.length ?? 0) > 0 && snapshots.every(snapshot =>
      snapshot.state?.branchVisibility === state.branchVisibility && (snapshot.runtimeRanges?.length ?? 0) > 0)
  const compatible = state !== undefined && snapshots.every(snapshot => snapshot.state?.boundary === state.boundary
    && (!freeze || snapshot.state.branchVisibility === state.branchVisibility)
    && (appendOnly || retainsSnapshotEntries(snapshot.state.entries, state.entries)))
  const unchanged = current !== undefined && latest?.text === current
  const count = snapshots.length + (unchanged ? 0 : 1)
  const withinBudget = appendOnly || (count <= MAX_SNAPSHOTS && (count <= 1
    || snapshots.reduce((total, snapshot) => total + Buffer.byteLength(snapshot.text, 'utf8'), 0)
      + (unchanged || current === undefined ? 0 : Buffer.byteLength(current, 'utf8')) <= MAX_SNAPSHOT_BYTES))
  const retained = current === undefined ? []
    : frozen ? snapshots
    : options.checkpoint === true ? unchanged && state !== undefined && latest?.state?.boundary === state.boundary
      && (!freeze || latest.state.branchVisibility === state.branchVisibility)
      && retainsSnapshotEntries(latest.state.entries, state.entries) ? [latest] : []
    : compatible && withinBudget ? snapshots
    : state === undefined && unchanged ? [latest!] : []
  const recall = prepareBm25Recall(recalls, options.recall?.view, options.recall?.query, options.recall?.checkpoint === true)
  const stale = [...snapshots.filter(snapshot => !retained.includes(snapshot)).map(snapshot => snapshot.seq), ...retiredMessages, ...recall.retire]
```

</details>

#### 缺口

- 对旧事实修改后，各种回合视图的实测刷新时点。
  **影响**：用户可能看到过期的偏好。
  **进一步探讨**：写入更正再同会话重试，标注快照和召回各自的可见时点。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 两个工作区怎样获得各自的存储根与路由？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

Host 可以从会话得到工作区或使用显式工作区注册记录。工作区类型的存储 scope 会从对应路径选择运行图。workspaces 模式用 canonicalWorkspacePath 作为图缓存键，其他模式使用 resolve。配置选择可能指向同一个当前运行图，外部 Provider 还拥有自己的远端配置及存储，因此工作区图拆分只能作为其中一层。试用时记录每个空间的实际作用域、目录和 Provider，再拿两个不同的虚构事实检查读写。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/runtime.ts:295-318](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/host/runtime.ts#L295-L318)

显式工作区与会话推导的路由入口

<details>
<summary>查看原文（24行）</summary>

```text
  forWorkspaceId(workspaceId: string): MnemonRuntimeGraph {
    this.assertOpen()
    const workspace = this.requireWorkspace(workspaceId)
    return isWorkspaceStorageScope(this.current.config.storageScope) ? this.forWorkspacePath(workspace.path) : this.current
  }

  route(request: { workspaceId?: string; sessionId?: string }): {
    graph: MnemonRuntimeGraph
    selectedWorkspace?: HostWorkspace
    effectiveWorkspace?: HostWorkspace
    selectedRoot: string
    effectiveRoot: string
    aligned: boolean
    liveSession: boolean
    participation: WorkspaceMemoryParticipation
  } {
    this.assertOpen()
    const effectiveAgent = this.agent(request.sessionId)
    const effectiveWorkspace = effectiveAgent === undefined
      ? this.workspaceForSession(request.sessionId)
      : this.workspaceForPath(effectiveAgent.session.header?.cwd)
    const selectedWorkspace = request.workspaceId === undefined || request.workspaceId.trim() === ''
      ? effectiveWorkspace
      : this.requireWorkspace(request.workspaceId)
```

</details>

**依据 2 · 源码核查**：[src/host/runtime.ts:339-353](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/host/runtime.ts#L339-L353)

工作区图缓存键及准入检查

<details>
<summary>查看原文（15行）</summary>

```text
  private forWorkspacePath(workspaceRoot: string): MnemonRuntimeGraph {
    const key = this.current.config.storageScope === 'workspaces' ? canonicalWorkspacePath(resolve(workspaceRoot)) : resolve(workspaceRoot)
    let graph = this.workspaceGraphs.get(key)
    if (graph === undefined) {
      graph = createRuntimeGraph(this.current.config, key, this.extensions, this.current.allowLinkedSkillUpdates)
      this.applyGitHubAuth(graph)
      this.applyAutoBackup(graph)
      this.rediscoverProviders(graph)
      this.workspaceGraphs.set(key, graph)
    }
    return graph
  }

  private rediscoverProviders(graph: MnemonRuntimeGraph): void {
    if (this.workspaceParticipation(graph.workspaceRoot).excluded) return
```

</details>

**依据 3 · 源码核查**：[src/host/storage-scope.ts:202-224](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/host/storage-scope.ts#L202-L224)

实际根和各 scope 可由状态查阅

<details>
<summary>查看原文（23行）</summary>

```text

  catalog(workspaceRoot?: string): StorageScopeCatalog {
    const activeRoot = canonical(this.runner.effectiveDataDir())
    const global = globalRoot()
    const workspace = workspaceRoot === undefined || workspaceRoot.trim() === '' ? undefined : join(canonical(workspaceRoot), '.mnemon')
    const configuredDataDir = this.config.dataDir === undefined ? undefined : canonical(this.config.dataDir)
    const activeKind: StorageScopeKind = this.config.storageScope
    const custom = configuredDataDir !== undefined && configuredDataDir !== global && configuredDataDir !== workspace ? configuredDataDir : undefined
    const workspaces = workspace === undefined ? undefined : createStorageRoot({ ...this.config, storageScope: 'workspaces' }, workspaceRoot).effectiveDataDir()
    const split: SplitRoots = {
      ...(this.config.runtimeUserScope === 'global' ? { userRoot: global } : {}),
      ...(this.config.documentsScope === 'global' ? { documentsRoot: global } : {}),
      ...(this.config.memorySpacesScope === 'global' ? { memorySpacesRoot: global } : {}),
    }
    return {
      activeKind,
      activeRoot,
      scopes: [
        inspect('global', activeKind === 'global' ? activeRoot : global, activeRoot),
        inspect('workspace', activeKind === 'workspace' ? activeRoot : workspace, activeRoot, activeKind === 'workspace' ? split : undefined),
        inspect('custom', activeKind === 'custom' ? activeRoot : custom, activeRoot, activeKind === 'custom' ? split : undefined),
        inspect('workspaces', activeKind === 'workspaces' ? activeRoot : workspaces, activeRoot, activeKind === 'workspaces' ? split : undefined),
      ].map(scope => ({ ...scope, active: scope.kind === activeKind })),
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:57-70](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/cordis.patch.yml#L57-L70)

默认组合含独立来源与可选 Provider 子项

<details>
<summary>查看原文（14行）</summary>

```text
        - id: mnemon-source-runtime
          name: dsh-mnemon-source-runtime
        - id: mnemon-source-documents
          name: dsh-mnemon-source-documents
        - id: mnemon-source-memory-spaces
          name: dsh-mnemon-source-memory-spaces
          config:
            # Every default Provider is an
            # explicit child. A custom parent composition may choose a subset.
            providers:
              - use: dsh-mnemon-provider-mnemon-native
                instanceId: mnemon-native
              - use: dsh-mnemon-provider-openviking
                instanceId: openviking
```

</details>

#### 缺口

- 不同项目是否实际复用了远端集合或显式共享根。
  **影响**：项目记忆可能跨范围返回。
  **进一步探讨**：用两份不含真实项目资料的空间做交叉查询。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 自动备份和当前版本诊断会带来哪些维护条件？

**研究主题**：效果与总成本、依赖、兼容与流程、工程质量与复用

#### 完整回答

调度器读取同步配置，按已持久化的运行时间和本次进程尝试时间计算下一次，启用且有仓库和写权限才向 Git 发起备份。状态分别记录 commit、pushed 与错误。仍需把备份仓库及实际推送记录与状态对照。0.5.62 发布说明另外记载工作语言即时更新与 Native CLI 异常诊断；Host 的 locale 更新事件重新登记命令，这只解释命令语言变化。Native CLI 诊断以发布记录为线索，未做启动故障验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/auto-backup.ts:55-90](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/host/auto-backup.ts#L55-L90)

同步配置及跨重启排期依据

<details>
<summary>查看原文（36行）</summary>

```text
  private readSettings(): { minutes: number; hasRepository: boolean } {
    if (!this.runtime.config.syncEnabled) return { minutes: 0, hasRepository: false }
    try {
      const settings = this.runtime.sync.settings().read()
      return { minutes: settings.autoBackupMinutes, hasRepository: settings.repoUrl !== undefined }
    } catch {
      return { minutes: 0, hasRepository: false }
    }
  }

  private persistedLastRunAt(nowMs: number): number | undefined {
    const last = this.runtime.sync.lastRun()
    if (last === undefined) return undefined
    const at = Date.parse(last.at)
    return Number.isFinite(at) && at <= nowMs ? at : undefined
  }

  private schedule(): void {
    if (this.stopped || this.running || this.timer !== undefined) return
    const { minutes, hasRepository } = this.readSettings()
    if (minutes <= 0) {
      this.nextRunAt = undefined
      return
    }
    const nowMs = this.now().getTime()
    const intervalMs = minutes * MINUTE_MS
    const persisted = hasRepository ? this.persistedLastRunAt(nowMs) : undefined
    const baseline = this.lastAttemptAt !== undefined && this.lastAttemptAt <= nowMs
      ? persisted === undefined ? this.lastAttemptAt : Math.max(persisted, this.lastAttemptAt)
      : persisted ?? nowMs
    const waitMs = Math.max(0, baseline + intervalMs - nowMs)
    this.nextRunAt = nowMs + waitMs
    this.timer = setTimeout(() => {
      this.timer = undefined
      void this.run()
    }, waitMs)
```

</details>

**依据 2 · 源码核查**：[src/host/auto-backup.ts:103-123](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/host/auto-backup.ts#L103-L123)

可写才推送，并分别报告 commit 和 pushed

<details>
<summary>查看原文（21行）</summary>

```text
  private async run(): Promise<void> {
    if (this.stopped || this.running) return
    const sync = this.runtime.sync
    this.running = true
    const controller = new AbortController()
    this.controller = controller
    try {
      const settings = sync.settings().read()
      if (settings.repoUrl === undefined) {
        this.lastError = undefined
        this.lastFailure = undefined
      } else if (!this.runtime.config.writeEnabled) {
        this.lastError = 'dsh-mnemon is configured read-only'
        this.lastFailure = undefined
      } else {
        const result = await sync.push({ signal: controller.signal })
        this.lastAt = this.now().toISOString()
        this.lastCommit = result.commit
        this.lastPushed = result.pushed
        this.lastError = result.pushed ? undefined : result.committed ? result.reason : undefined
        this.lastFailure = this.lastError === undefined ? undefined : result.failure
```

</details>

**依据 3 · 源码核查**：[src/host/plugin.ts:180-193](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/host/plugin.ts#L180-L193)

配置语言变化时重登记命令

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.effect(() => {
    const fallback = Intl.DateTimeFormat().resolvedOptions().locale.toLowerCase()
    let dispose = registerCommands(ctx.commands, runtime, coordinator, language ?? fallback)
    const stop = ctx.on('settings/document-updated', (namespace: string) => {
      if (namespace !== 'locale') return
      const previous = language ?? fallback
      language = resolveClientLanguage(ctx.settings)
      const next = language ?? fallback
      if (isChinese(previous) === isChinese(next)) return
      dispose()
      dispose = registerCommands(ctx.commands, runtime, coordinator, next)
    })
    return () => { stop(); dispose() }
  }, 'dsh-mnemon: localized /mnemon command')
```

</details>

**依据 4 · 作者声明**：[.github/release-notes/v0.5.62.md:3-12](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/.github/release-notes/v0.5.62.md#L3-L12)

版本说明中的语言与 Native CLI 诊断

<details>
<summary>查看原文（10行）</summary>

```text
### English

- Changing the DSH profile language updates `/mnemon` help and replies immediately. The command uses Chinese for Chinese preferences and English for other languages. In automatic mode it uses the Host locale. New skill suggestions and draft instructions follow an explicit language preference. In automatic mode they follow the conversation or task. Skill names and evaluation tasks retain their original requirements. [#785](https://github.com/omdsh-dev/dsh-mnemon/pull/785)
- When the Mnemon Native CLI crashes or exits with an error and no output, Memory Spaces checks whether the executable can start. The diagnostic includes its path, the version when available, the Windows crash code or POSIX signal when present, and guidance for selecting or updating the CLI. The Starter pins `dsh-mnemon-source-memory-spaces@0.5.38`. [#784](https://github.com/omdsh-dev/dsh-mnemon/pull/784)

### 简体中文

- 修改 DSH 配置中的语言偏好后，`/mnemon` 的帮助和回复立即切换。中文偏好显示中文，其他语言显示英文，自动模式使用宿主语言。新生成的技能建议与草稿说明采用明确选择的语言，自动模式下沿用对话或任务语言。技能标识和回测任务指定的输出要求保持原样。 [#785](https://github.com/omdsh-dev/dsh-mnemon/pull/785)
- Mnemon Native CLI 崩溃或异常退出且没有输出时，记忆空间会检查该程序能否启动。报错会列出实际调用的路径、可识别的版本、可用的 Windows 崩溃码或 POSIX 终止信号，并提示如何选择或更新 CLI。Starter 固定使用 `dsh-mnemon-source-memory-spaces@0.5.38`。 [#784](https://github.com/omdsh-dev/dsh-mnemon/pull/784)

```

</details>

#### 缺口

- 独立备份仓库的恢复和 CLI 异常诊断结果。
  **影响**：难以知道跨重启恢复时长与各平台可诊断范围。
  **进一步探讨**：单独核对备份恢复和目标宿主的 CLI 错误回显。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样判断回执与分层记忆比人工项目笔记更适合交接？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

比较人工维护项目笔记与工作区配置隔离后的 Mnemon。在两个项目各放唯一虚构决定，验证人工和插件发起的写入结果，测试关闭再开和会话重启，并在两个项目分别询问当前事实。记录引用准确率、异项目返回、待确认状态和人工核对耗时。假设在能追认写入目的地且两个空间范围清晰时，插件减少重复找资料；出现错误工作区命中、将 pending 误当已写入或人工耗时没有下降时，假设即不成立。现有基础静态足以支持试点，投入还受 Task Agent 调用和 Provider 成本影响。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/MnemonSaveAction.tsx:92-113](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/client/MnemonSaveAction.tsx#L92-L113)

直接写入区分重复、待确认和最终状态

<details>
<summary>查看原文（22行）</summary>

```text
async function saveDirectly(client: MnemonClient, destination: Exclude<SaveDestination, 'agent'>, place: string, content: string, t: Translate): Promise<{ action: string; note: SaveNote; unembedded?: boolean }> {
  const source = placeSource(await client.sourceManagementCatalog(), isRuntimePlace(destination) ? 'runtime' : 'memory-spaces')
  if (source === undefined) throw new Error(t('saveAction.unavailable'))
  if (isRuntimePlace(destination)) {
    const input = { action: 'add', target: destination === 'runtime:user' ? 'user' : 'memory', content }
    const written = source.assistance?.includes('mutate') === true
      ? await client.assistSource(source.sourceInstanceKey, 'mutate', input, source.revision, true)
      : await client.mutateSourceManagement(source.sourceInstanceKey, 'mutate', input, source.revision, true)
    const result = written.value as { message?: string; entryCount?: number; maintenance?: unknown }
    if (result.message?.startsWith('Entry already exists') === true) return { action: 'skipped', note: { key: 'saveAction.saved.duplicate' } }
    return { action: 'added', note: { key: result.maintenance === undefined ? 'saveAction.saved.runtime' : 'saveAction.saved.runtimeMaintained', params: { count: result.entryCount }, place: RUNTIME_PLACES[destination] } }
  }
  const result = (await client.mutateSourceManagement(source.sourceInstanceKey, 'remember',
    { content, memoryBodyId: destination.slice('space:'.length), source: 'user' }, source.revision, true)).value as { action?: unknown; embedded?: unknown }
  const answered = typeof result.action === 'string' ? result.action : 'stored'
  const action = answered === 'queued' ? 'accepted' : answered
  const outcome = writeOutcome(action)
  const key: MnemonKey = outcome === 'skipped' ? 'saveAction.saved.duplicate'
    : outcome === 'pending' ? 'saveAction.saved.spacePending'
      : outcome === 'written' || outcome === 'updated' ? 'saveAction.saved.space' : 'saveAction.saved.spaceOther'
  return { action, note: { key, params: { space: place, action: answered } }, ...(result.embedded === false ? { unembedded: true } : {}) }
}
```

</details>

**依据 2 · 源码核查**：[src/client/MnemonSaveAction.tsx:273-290](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/client/MnemonSaveAction.tsx#L273-L290)

下一次打开与视图跳转可用于验收

<details>
<summary>查看原文（18行）</summary>

```text
      .then((result: SaveOutcome) => {
        inFlightRef.current = undefined
        if (openRef.current) {
          setOutcome(result)
          setSubmitting(false)
        } else {
          unseenRef.current = result
        }
        if (isRuntimePlace(target) && result.error === undefined) setUsage(undefined)
      })
  }

  const viewMemory = (): void => {
    const runtime = outcome !== null && isRuntimePlace(outcome.destination)
    closePanel()
    dispatchMnemonAnchor({ page: runtime ? 'runtime/entries' : 'memory-spaces/content',
      ...(runtime ? { seed: outcome.content.replace(/\s+/gu, ' ') } : {}),
      ...(sessionId === undefined ? {} : { sessionId }) })
```

</details>

**依据 3 · 源码核查**：[src/host/runtime.ts:339-351](https://github.com/omdsh-dev/dsh-mnemon/blob/09a0e78106160c5b3bb26f2da195622ab8ceb0fb/src/host/runtime.ts#L339-L351)

实际工作区运行图可做范围核对

<details>
<summary>查看原文（13行）</summary>

```text
  private forWorkspacePath(workspaceRoot: string): MnemonRuntimeGraph {
    const key = this.current.config.storageScope === 'workspaces' ? canonicalWorkspacePath(resolve(workspaceRoot)) : resolve(workspaceRoot)
    let graph = this.workspaceGraphs.get(key)
    if (graph === undefined) {
      graph = createRuntimeGraph(this.current.config, key, this.extensions, this.current.allowLinkedSkillUpdates)
      this.applyGitHubAuth(graph)
      this.applyAutoBackup(graph)
      this.rediscoverProviders(graph)
      this.workspaceGraphs.set(key, graph)
    }
    return graph
  }

```

</details>

#### 缺口

- 跨会话正确率、词元费用和人工节省均未实测。
  **影响**：无法决定多项目长期推广是否合算。
  **进一步探讨**：用相同交接题组与可比较的时间记录运行试验。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

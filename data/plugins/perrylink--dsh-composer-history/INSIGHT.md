# DSH Composer History

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6d865ee](https://github.com/PerryLink/dsh-composer-history/tree/6d865ee06658cc686981ba477fabafad46060e2d)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/PerryLink/dsh-composer-history) [![npm 30d 3,870](https://img.shields.io/static/v1?label=npm+30d&message=3%2C870&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-composer-history) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-composer-history)
<!-- END META -->

> **功能**：让 DSH 网页输入框召回旧输入，同时保护未完成的草稿与光标。

> **亮点**：[Q01](#research-q01) 直接召回、恢复草稿，减少输入上下文切换

> **主要限制**：[Q02](#research-q02) 同源浏览器持久资料和真实快捷键冲突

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
  - [Q01 · 复用旧输入会覆盖未写完的草稿吗？](#detail-section-11)
  - [Q02 · 浏览器保存和备份有哪些范围？](#detail-section-12)
  - [Q03 · 什么任务值得采用，如何退回普通草稿？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 复用多行提示又保留当前草稿

翻旧会话并手工复制文本

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 召回、恢复草稿与备份 | 仅插件的浏览器草稿和浏览器存储范围 |
| 事件监听 | 会话投影捕获已发输入 | 仅插件的浏览器草稿和浏览器存储范围 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 网页会话输入接口 | 是 | 挂载网页输入和会话订阅 | 手工复制旧提示 |
| 浏览器持久存储 | 持久召回需要 | 保存有界条目 | 仅依赖当前上下文和普通输入框 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用现有多行输入和普通 IME 测试对照手工复制 | 与旧路径结果一致 |
| 退出 | 以临时浏览器配置对照复用和退出，再恢复原输入路径 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 一份公开多行模板与独立浏览器配置 | 环境核对和对照 | 实际投入未测 |
| 退出 | 导出授权条目，停用后检查历史副本 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 直接召回、恢复草稿，减少输入上下文切换 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 同源浏览器持久资料和真实快捷键冲突

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 直接召回、恢复草稿，减少输入上下文切换

浏览器召回状态机配合宿主单一草稿写入接口

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 同源浏览器持久资料和真实快捷键冲突

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 以临时浏览器配置对照复用和退出，再恢复原输入路径

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 package.json、src/client/backup.ts、src/client/history-store.ts、src/client/index.ts、src/client/recall.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[PerryLink/dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)
- **版本号**：0.8.19（[固定提交 6d865ee](https://github.com/PerryLink/dsh-composer-history/tree/6d865ee06658cc686981ba477fabafad46060e2d)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 频繁编辑相似多行提示能减少切屏和重贴

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 3658 | — | — | 42668 |
| .mjs | source | 6 | 384 | 270 | 88 | — |
| .ts | source | 25 | 4128 | 2518 | 1312 | — |
| .ts | test | 26 | 3485 | 2922 | 199 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-composer-history/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-composer-history/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/PerryLink/dsh-composer-history/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 6d865ee06658cc686981ba477fabafad46060e2d，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 复用旧输入会覆盖未写完的草稿吗？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

召回状态机保留第一次进入时的草稿和光标，退出浏览时按设置恢复。键盘效果写入宿主普通草稿，用户可先编辑，再正常发送。对频繁复用提示的人可以少跳旧会话和复制粘贴。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/recall.ts:279-350](https://github.com/PerryLink/dsh-composer-history/blob/6d865ee06658cc686981ba477fabafad46060e2d/src/client/recall.ts#L279-L350)

双向召回及草稿光标恢复

<details>
<summary>查看原文（72行）</summary>

```text
      const text = history[index]
      if (text === undefined) return { kind: 'pass' }
      this.state = { kind: 'browsing', index, savedDraft: frame.draft, savedCaret: frame.caret, history }
      return { kind: 'fill', text }
    }
    if (history.length === 0) {
      this.state = { kind: 'idle' }
      return { kind: 'pass' }
    }
    const index = Math.min(state.index, history.length - 1)
    if (index <= 0) {
      // Oldest entry: intercept without mutation so the textarea neither
      // scrolls nor attempts a caret move beyond the draft.
      this.state = { ...state, index, history }
      return { kind: 'hold' }
    }
    const next = index - 1
    const text = history[next]
    if (text === undefined) return { kind: 'pass' }
    this.state = { ...state, index: next, history }
    return { kind: 'fill', text }
  }

  /**
   * ↓: IDLE always passes (plain caret movement). While browsing an eligible
   * ↓ walks one entry newer; at the newest entry it restores the stashed
   * draft (and caret, when restoreCaret) and returns to IDLE.
   * @param frame - key facts plus the fresh history extraction.
   * @returns the effect to apply.
   */
  down(frame: RecallKeyFrame): RecallEffect {
    if (!interceptionGate(frame, this.options)) return { kind: 'pass' }
    const state = this.state
    if (state.kind === 'idle') return { kind: 'pass' }
    const history = frame.history
    if (history.length === 0) {
      this.state = { kind: 'idle' }
      return { kind: 'pass' }
    }
    if (!frame.downEdge) return { kind: 'pass' }
    const index = Math.min(state.index, history.length - 1)
    if (index < history.length - 1) {
      const next = index + 1
      const text = history[next]
      if (text === undefined) return { kind: 'pass' }
      this.state = { ...state, index: next, history }
      return { kind: 'fill', text }
    }
    this.state = { kind: 'idle' }
    return this.options.restoreCaret
      ? { kind: 'restore', text: state.savedDraft, caret: state.savedCaret }
      : { kind: 'restore', text: state.savedDraft }
  }

  /**
   * Esc: while browsing and restoreOnEscape is on, restore the stashed draft
   * (and caret) and return to IDLE, consuming the key. Every other Esc —
   * including while the menu or a popup owns it — passes untouched.
   * @param frame - key facts.
   * @returns the effect to apply.
   */
  escape(frame: RecallKeyFrame): RecallEffect {
    if (!this.options.restoreOnEscape) return { kind: 'pass' }
    if (!interceptionGate(frame, this.options)) return { kind: 'pass' }
    const state = this.state
    if (state.kind === 'idle') return { kind: 'pass' }
    this.state = { kind: 'idle' }
    return this.options.restoreCaret
      ? { kind: 'restore', text: state.savedDraft, caret: state.savedCaret }
      : { kind: 'restore', text: state.savedDraft }
  }
}
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:502-521](https://github.com/PerryLink/dsh-composer-history/blob/6d865ee06658cc686981ba477fabafad46060e2d/src/client/index.ts#L502-L521)

效果只写到宿主草稿入口

<details>
<summary>查看原文（20行）</summary>

```text
        if (commands !== undefined && commands.popupFor(actx).state.getSnapshot().open) return true
      }
      // Service missing (or popup controller unresolvable): approximate the
      // open menu with the live trigger token under the caret.
      return triggers === undefined && hasActiveTriggerToken(composerText(composer), composerCaret(composer) ?? 0)
    },

    setDraft: (_composer, text) => {
      const actx = currentActx()
      if (actx === undefined) return
      ctx.conversation.input.for(actx).setDraft(text)
    },

    openSearch: (composer, history) => {
      if (overlay === undefined) return
      searchAnchor = composer
      // Structured entries: compaction summaries badge amber (highlight),
      // snippets and templates show their name and fill on pick.
      const entries: Array<string | SearchEntry> = []
      for (const text of history) {
```

</details>

#### 缺口

- 真实软换行和输入法冲突
  **影响**：决定长提示的操作稳定性
  **进一步探讨**：用现有多行输入和普通 IME 测试对照手工复制

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 浏览器保存和备份有哪些范围？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

插件订阅会话投影，把选取的已发输入写入有界浏览器存储。版本化备份仅由用户动作发起，导入验证版本与数据形状；下载或复制会形成新的数据副本。卸载监听清理和持久条目处置分属不同操作。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:587-655](https://github.com/PerryLink/dsh-composer-history/blob/6d865ee06658cc686981ba477fabafad46060e2d/src/client/index.ts#L587-L655)

保存投影的已发条目、切换和监听释放

<details>
<summary>查看原文（69行）</summary>

```text
  // switches; both subscriptions are disposer-returning registrations. The
  // length/last-seq guard skips extraction while only assistant deltas are
  // streaming (snapshot updates arrive per delta; user-message growth is the
  // only change that can add persisted entries).
  let lastSync = { length: -1, seq: -1 }
  const syncPersisted = (nodes: readonly ConversationNode[]): void => {
    if (!options.persistHistory || storage === undefined) return
    const last = nodes[nodes.length - 1]
    const seq = typeof last?.seq === 'number' ? last.seq : -1
    if (nodes.length === lastSync.length && seq === lastSync.seq) return
    lastSync = { length: nodes.length, seq }
    const added = appendEntries(storage, STORE_KEY, extractPersist(nodes), options.maxPersisted)
    // Reuse insights: every newly committed user message lands one usage
    // record so the hint can report "used M times across N sessions".
    if (options.enableInsights) {
      for (const text of added) noteUsage(storage, text, currentSessionId() ?? '')
    }
  }

  let disposeSessionSub: (() => void) | undefined
  let activeSource: ChatTargetSource | undefined
  const reconcileSession = (): void => {
    const id = currentSessionIdOf(sessions.list)
    const source = id === undefined ? undefined : chatSourceFor(uiConversation, id)
    if (source === activeSource) return
    disposeSessionSub?.()
    disposeSessionSub = undefined
    activeSource = source
    notice?.dispose()
    if (source === undefined || id === undefined) return

    lastSync = { length: -1, seq: -1 }
    const feed = sessions.binding?.(id)?.eventSource
    // Activation can synchronously publish a cached Chat view, or publish an
    // empty view before history arrives. Neither is a new checkpoint. Only
    // announce a marker whose own event was appended during this subscription.
    const initialRevision = feed?.getSnapshot().revision
    let lastCompactionSeq: number | undefined
    disposeSessionSub = source.subscribe(() => {
      const nodes = chatNodes(source)
      syncPersisted(nodes)
      if (!options.showCompactionNotice || notice === undefined || initialRevision === undefined) return
      const window = feed?.getSnapshot()
      if (!window || window.revision <= initialRevision || window.change.kind !== 'append') return
      const appended = window.change.entries
      if (!appended.some(entry => entry.event.type === 'user/message')) return
      const info = compactionAfter(nodes, lastCompactionSeq)
      if (!info || !appended.some(entry => entry.event.seq === info.seq)) return
      lastCompactionSeq = info.seq
      notice.show(info)
    })
    const nodes = chatNodes(source)
    lastCompactionSeq = latestCompactionSeq(nodes)
    syncPersisted(nodes)
  }
  const disposeListSub = sessions.list.subscribe(reconcileSession)
  reconcileSession()

  return () => {
    disposeListSub()
    disposeSessionSub?.()
    window.removeEventListener('keydown', windowKeydown, true)
    window.removeEventListener('input', windowInput, false)
    handle?.dispose()
    handle = undefined
    overlay?.dispose()
    notice?.dispose()
    mirror?.dispose()
    transient?.dispose()
```

</details>

**依据 2 · 源码核查**：[src/client/history-store.ts:40-88](https://github.com/PerryLink/dsh-composer-history/blob/6d865ee06658cc686981ba477fabafad46060e2d/src/client/history-store.ts#L40-L88)

本地条目读写、去重和上限

<details>
<summary>查看原文（49行）</summary>

```text
export function loadEntries(storage: StorageLike, key: string): string[] {
  const raw = storage.getItem(key)
  if (raw === null) return []
  let parsed: unknown
  try {
    parsed = JSON.parse(raw)
  } catch {
    // Corrupt payload: reset to empty rather than erroring on recall.
    return []
  }
  if (!isStoredShape(parsed)) return []
  return parsed.entries.filter(entry => typeof entry === 'string' && entry.trim() !== '')
}

/**
 * Persist entries (replace the payload wholesale).
 * @param storage - writable storage.
 * @param key - storage key.
 * @param entries - entries to store, oldest first.
 */
export function saveEntries(storage: StorageLike, key: string, entries: readonly string[]): void {
  const payload: StoredShape = { v: STORE_VERSION, entries: [...entries] }
  storage.setItem(key, JSON.stringify(payload))
}

/**
 * Append new entries to the persisted store: exact-text dedupe against the
 * stored entries (new occurrences keep their stored position), then trim to
 * the newest `cap` (0 = unlimited) and write once. Nothing is written when
 * nothing was added.
 * @param storage - readable and writable storage.
 * @param key - storage key.
 * @param texts - candidate entries in oldest-first order.
 * @param cap - maximum stored entries, newest kept; 0 means unlimited.
 * @returns the entries actually added, in order.
 */
export function appendEntries(storage: StorageLike, key: string, texts: readonly string[], cap: number): string[] {
  const existing = loadEntries(storage, key)
  const seen = new Set(existing)
  const added: string[] = []
  for (const text of texts) {
    if (text.trim() === '' || seen.has(text)) continue
    seen.add(text)
    added.push(text)
    existing.push(text)
  }
  if (added.length === 0) return added
  saveEntries(storage, key, cap > 0 ? existing.slice(-cap) : existing)
  return added
```

</details>

**依据 3 · 源码核查**：[src/client/backup.ts:78-134](https://github.com/PerryLink/dsh-composer-history/blob/6d865ee06658cc686981ba477fabafad46060e2d/src/client/backup.ts#L78-L134)

导入版本及数据类型校验

<details>
<summary>查看原文（57行）</summary>

```text
 * Migrate and validate a parsed (but still unknown) backup value into a
 * {@link BackupEnvelope} at {@link BACKUP_SCHEMA_VERSION}. Unknown newer
 * versions and versions too old to migrate both throw (fail-closed).
 * @param value - the parsed JSON value.
 * @returns the migrated, validated envelope.
 * @throws on a foreign shape, an unknown version, or malformed data.
 */
export function migrateBackup(value: unknown): BackupEnvelope {
  if (typeof value !== 'object' || value === null) {
    throw new Error('backup import must be a JSON object')
  }
  const record = value as Record<string, unknown>
  const version = record['schemaVersion']
  if (typeof version !== 'number' || !Number.isInteger(version)) {
    throw new Error('backup import schemaVersion must be an integer')
  }
  if (version > BACKUP_SCHEMA_VERSION) {
    throw new Error(`backup import schemaVersion ${version} is newer than the supported ${BACKUP_SCHEMA_VERSION}`)
  }
  let data: unknown = record['data']
  for (let current = version; current < BACKUP_SCHEMA_VERSION; current++) {
    const step = MIGRATIONS[current]
    if (step === undefined) {
      throw new Error(`backup import schemaVersion ${current} is too old to migrate (current ${BACKUP_SCHEMA_VERSION})`)
    }
    data = step(data)
  }
  const exportedAt = typeof record['exportedAt'] === 'number' ? record['exportedAt'] : 0
  return { schemaVersion: BACKUP_SCHEMA_VERSION, exportedAt, data: validateBackupData(data) }
}

/** Validate the `data` object and every record it carries; throw on the first violation. */
function validateBackupData(value: unknown): BackupData {
  if (typeof value !== 'object' || value === null) {
    throw new Error('backup import data must be a JSON object')
  }
  const record = value as Record<string, unknown>
  if (!Array.isArray(record['history'])) throw new Error('backup import data.history must be an array')
  const history = record['history'] as unknown[]
  for (const entry of history) {
    if (typeof entry !== 'string') throw new Error('backup import data.history must contain only strings')
  }
  if (!Array.isArray(record['snippets'])) throw new Error('backup import data.snippets must be an array')
  const snippets = record['snippets'] as unknown[]
  for (const item of snippets) {
    if (!isSnippetRecord(item)) throw new Error('backup import data.snippets contains malformed records')
  }
  if (!Array.isArray(record['templates'])) throw new Error('backup import data.templates must be an array')
  const templates = record['templates'] as unknown[]
  for (const item of templates) {
    if (!isTemplateRecord(item)) throw new Error('backup import data.templates contains malformed records')
  }
  if (!Array.isArray(record['insights'])) throw new Error('backup import data.insights must be an array')
  const insights = record['insights'] as unknown[]
  for (const item of insights) {
    if (!isUsageRecord(item)) throw new Error('backup import data.insights contains malformed records')
  }
```

</details>

**依据 4 · 源码核查**：[src/client/index.ts:394-418](https://github.com/PerryLink/dsh-composer-history/blob/6d865ee06658cc686981ba477fabafad46060e2d/src/client/index.ts#L394-L418)

用户显式下载或复制备份

<details>
<summary>查看原文（25行）</summary>

```text
  /** Unified backup export: one explicit click downloads the versioned JSON document. */
  const exportBackup = (): void => {
    if (storage === undefined || typeof document === 'undefined') return
    const json = exportBackupJson(storage)
    const blob = new Blob([json], { type: 'application/json' })
    const url = URL.createObjectURL(blob)
    const anchor = document.createElement('a')
    anchor.href = url
    anchor.download = `dsh-composer-history-${new Date().toISOString().slice(0, 10)}.json`
    anchor.click()
    URL.revokeObjectURL(url)
  }

  /** Copy the backup JSON to the clipboard (an explicit user action, no network). */
  const copyBackup = (): void => {
    if (storage === undefined || typeof navigator === 'undefined') return
    const clipboard: Clipboard | undefined = navigator.clipboard
    if (clipboard === undefined) {
      transient?.show('clipboard unavailable: use "Export JSON" to download the file instead', 'error')
      return
    }
    void clipboard.writeText(exportBackupJson(storage)).then(
      () => transient?.show('backup JSON copied to clipboard'),
      (error: unknown) => transient?.show(`clipboard write failed: ${error instanceof Error ? error.message : String(error)}`, 'error'),
    )
```

</details>

#### 缺口

- 同源浏览器配置与共享设备的可见范围
  **影响**：会影响哪些长期文本可保留
  **进一步探讨**：用公开测试消息核对不同配置的存储范围和退出残留

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么任务值得采用，如何退回普通草稿？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议反复编辑和发送多行模板的 DSH 网页用户先观察。相较从旧聊天手工复制，它能在编辑框内召回文本且暂存当前光标与草稿。若与已用快捷键冲突或共享浏览器不适合留历史，导出获准保留的条目，停止使用并回到普通草稿，单独处理浏览器留存。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/recall.ts:279-350](https://github.com/PerryLink/dsh-composer-history/blob/6d865ee06658cc686981ba477fabafad46060e2d/src/client/recall.ts#L279-L350)

双向召回及草稿光标恢复

<details>
<summary>查看原文（72行）</summary>

```text
      const text = history[index]
      if (text === undefined) return { kind: 'pass' }
      this.state = { kind: 'browsing', index, savedDraft: frame.draft, savedCaret: frame.caret, history }
      return { kind: 'fill', text }
    }
    if (history.length === 0) {
      this.state = { kind: 'idle' }
      return { kind: 'pass' }
    }
    const index = Math.min(state.index, history.length - 1)
    if (index <= 0) {
      // Oldest entry: intercept without mutation so the textarea neither
      // scrolls nor attempts a caret move beyond the draft.
      this.state = { ...state, index, history }
      return { kind: 'hold' }
    }
    const next = index - 1
    const text = history[next]
    if (text === undefined) return { kind: 'pass' }
    this.state = { ...state, index: next, history }
    return { kind: 'fill', text }
  }

  /**
   * ↓: IDLE always passes (plain caret movement). While browsing an eligible
   * ↓ walks one entry newer; at the newest entry it restores the stashed
   * draft (and caret, when restoreCaret) and returns to IDLE.
   * @param frame - key facts plus the fresh history extraction.
   * @returns the effect to apply.
   */
  down(frame: RecallKeyFrame): RecallEffect {
    if (!interceptionGate(frame, this.options)) return { kind: 'pass' }
    const state = this.state
    if (state.kind === 'idle') return { kind: 'pass' }
    const history = frame.history
    if (history.length === 0) {
      this.state = { kind: 'idle' }
      return { kind: 'pass' }
    }
    if (!frame.downEdge) return { kind: 'pass' }
    const index = Math.min(state.index, history.length - 1)
    if (index < history.length - 1) {
      const next = index + 1
      const text = history[next]
      if (text === undefined) return { kind: 'pass' }
      this.state = { ...state, index: next, history }
      return { kind: 'fill', text }
    }
    this.state = { kind: 'idle' }
    return this.options.restoreCaret
      ? { kind: 'restore', text: state.savedDraft, caret: state.savedCaret }
      : { kind: 'restore', text: state.savedDraft }
  }

  /**
   * Esc: while browsing and restoreOnEscape is on, restore the stashed draft
   * (and caret) and return to IDLE, consuming the key. Every other Esc —
   * including while the menu or a popup owns it — passes untouched.
   * @param frame - key facts.
   * @returns the effect to apply.
   */
  escape(frame: RecallKeyFrame): RecallEffect {
    if (!this.options.restoreOnEscape) return { kind: 'pass' }
    if (!interceptionGate(frame, this.options)) return { kind: 'pass' }
    const state = this.state
    if (state.kind === 'idle') return { kind: 'pass' }
    this.state = { kind: 'idle' }
    return this.options.restoreCaret
      ? { kind: 'restore', text: state.savedDraft, caret: state.savedCaret }
      : { kind: 'restore', text: state.savedDraft }
  }
}
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:502-521](https://github.com/PerryLink/dsh-composer-history/blob/6d865ee06658cc686981ba477fabafad46060e2d/src/client/index.ts#L502-L521)

效果只写到宿主草稿入口

<details>
<summary>查看原文（20行）</summary>

```text
        if (commands !== undefined && commands.popupFor(actx).state.getSnapshot().open) return true
      }
      // Service missing (or popup controller unresolvable): approximate the
      // open menu with the live trigger token under the caret.
      return triggers === undefined && hasActiveTriggerToken(composerText(composer), composerCaret(composer) ?? 0)
    },

    setDraft: (_composer, text) => {
      const actx = currentActx()
      if (actx === undefined) return
      ctx.conversation.input.for(actx).setDraft(text)
    },

    openSearch: (composer, history) => {
      if (overlay === undefined) return
      searchAnchor = composer
      // Structured entries: compaction summaries badge amber (highlight),
      // snippets and templates show their name and fill on pick.
      const entries: Array<string | SearchEntry> = []
      for (const text of history) {
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:587-655](https://github.com/PerryLink/dsh-composer-history/blob/6d865ee06658cc686981ba477fabafad46060e2d/src/client/index.ts#L587-L655)

保存投影的已发条目、切换和监听释放

<details>
<summary>查看原文（69行）</summary>

```text
  // switches; both subscriptions are disposer-returning registrations. The
  // length/last-seq guard skips extraction while only assistant deltas are
  // streaming (snapshot updates arrive per delta; user-message growth is the
  // only change that can add persisted entries).
  let lastSync = { length: -1, seq: -1 }
  const syncPersisted = (nodes: readonly ConversationNode[]): void => {
    if (!options.persistHistory || storage === undefined) return
    const last = nodes[nodes.length - 1]
    const seq = typeof last?.seq === 'number' ? last.seq : -1
    if (nodes.length === lastSync.length && seq === lastSync.seq) return
    lastSync = { length: nodes.length, seq }
    const added = appendEntries(storage, STORE_KEY, extractPersist(nodes), options.maxPersisted)
    // Reuse insights: every newly committed user message lands one usage
    // record so the hint can report "used M times across N sessions".
    if (options.enableInsights) {
      for (const text of added) noteUsage(storage, text, currentSessionId() ?? '')
    }
  }

  let disposeSessionSub: (() => void) | undefined
  let activeSource: ChatTargetSource | undefined
  const reconcileSession = (): void => {
    const id = currentSessionIdOf(sessions.list)
    const source = id === undefined ? undefined : chatSourceFor(uiConversation, id)
    if (source === activeSource) return
    disposeSessionSub?.()
    disposeSessionSub = undefined
    activeSource = source
    notice?.dispose()
    if (source === undefined || id === undefined) return

    lastSync = { length: -1, seq: -1 }
    const feed = sessions.binding?.(id)?.eventSource
    // Activation can synchronously publish a cached Chat view, or publish an
    // empty view before history arrives. Neither is a new checkpoint. Only
    // announce a marker whose own event was appended during this subscription.
    const initialRevision = feed?.getSnapshot().revision
    let lastCompactionSeq: number | undefined
    disposeSessionSub = source.subscribe(() => {
      const nodes = chatNodes(source)
      syncPersisted(nodes)
      if (!options.showCompactionNotice || notice === undefined || initialRevision === undefined) return
      const window = feed?.getSnapshot()
      if (!window || window.revision <= initialRevision || window.change.kind !== 'append') return
      const appended = window.change.entries
      if (!appended.some(entry => entry.event.type === 'user/message')) return
      const info = compactionAfter(nodes, lastCompactionSeq)
      if (!info || !appended.some(entry => entry.event.seq === info.seq)) return
      lastCompactionSeq = info.seq
      notice.show(info)
    })
    const nodes = chatNodes(source)
    lastCompactionSeq = latestCompactionSeq(nodes)
    syncPersisted(nodes)
  }
  const disposeListSub = sessions.list.subscribe(reconcileSession)
  reconcileSession()

  return () => {
    disposeListSub()
    disposeSessionSub?.()
    window.removeEventListener('keydown', windowKeydown, true)
    window.removeEventListener('input', windowInput, false)
    handle?.dispose()
    handle = undefined
    overlay?.dispose()
    notice?.dispose()
    mirror?.dispose()
    transient?.dispose()
```

</details>

**依据 4 · 源码核查**：[src/client/index.ts:394-418](https://github.com/PerryLink/dsh-composer-history/blob/6d865ee06658cc686981ba477fabafad46060e2d/src/client/index.ts#L394-L418)

用户显式下载或复制备份

<details>
<summary>查看原文（25行）</summary>

```text
  /** Unified backup export: one explicit click downloads the versioned JSON document. */
  const exportBackup = (): void => {
    if (storage === undefined || typeof document === 'undefined') return
    const json = exportBackupJson(storage)
    const blob = new Blob([json], { type: 'application/json' })
    const url = URL.createObjectURL(blob)
    const anchor = document.createElement('a')
    anchor.href = url
    anchor.download = `dsh-composer-history-${new Date().toISOString().slice(0, 10)}.json`
    anchor.click()
    URL.revokeObjectURL(url)
  }

  /** Copy the backup JSON to the clipboard (an explicit user action, no network). */
  const copyBackup = (): void => {
    if (storage === undefined || typeof navigator === 'undefined') return
    const clipboard: Clipboard | undefined = navigator.clipboard
    if (clipboard === undefined) {
      transient?.show('clipboard unavailable: use "Export JSON" to download the file instead', 'error')
      return
    }
    void clipboard.writeText(exportBackupJson(storage)).then(
      () => transient?.show('backup JSON copied to clipboard'),
      (error: unknown) => transient?.show(`clipboard write failed: ${error instanceof Error ? error.message : String(error)}`, 'error'),
    )
```

</details>

#### 缺口

- 真实重用次数与浏览器资料清理
  **影响**：决定收益及共享部署成本
  **进一步探讨**：以临时浏览器配置对照复用和退出，再恢复原输入路径

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

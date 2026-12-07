# DSH W Archive Manager

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

源码版本：[6eb321a](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/tree/6eb321a73301dac0a49a062edf2939114bd003d1/dsh-w-archive-manager)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem)
<!-- END META -->

> **功能**：管理 DSH 已归档会话，支持恢复、待删除处理及按 30 天保留策略清理。

> **亮点**：[Q01](#research-q01) 明确展示恢复与定期收尾状态，并复用原宿主会话标识。

> **主要限制**：[Q02](#research-q02) 待删除与日志已清后收尾不同，缺旧证据的会话无法自动重建。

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
  - [Q01 · 归档面板如何提供恢复入口？](#detail-section-11)
  - [Q02 · 待删、中断和升级如何落盘？](#detail-section-12)
  - [Q03 · 存储与保留策略对采用有什么成本？](#detail-section-13)
  - [Q04 · 怎样判断值不值得纳入会话管理？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望检查历史会话仍可恢复的团队。

保留官方归档及本地备份，人工管理会话生命周期。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 恢复 | 重现历史会话入口 | 待删会话会拒绝 |
| 保留 | 按时清理合成档案 | 重视备份 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 宿主与持久化 | 必要 | 归档和日志状态读取 | 维持原归档 |
| 经核对备份 | 验证永久清理需用 | 能恢复样例 | 不执行清理 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 恢复 | 核对已有归档项 | 原会话可访问 |
| 对账 | 使用合成档案查看日志和标记 | 失败保留备份 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 开始 | 测试宿主和存储 | 备份与恢复验证 | 用时未知 |
| 维护 | 持久化与归档容量 | 复核到期策略 | 跨版本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 归档恢复 | 独立方法和状态 | 真实界面 |
| 清理收尾 | 墓碑与存在性核对 | 中断条件下状态 |

> **思考**：[Q02](#research-q02) 待删除与日志已清后收尾不同，缺旧证据的会话无法自动重建。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 明确展示恢复与定期收尾状态，并复用原宿主会话标识。

[Q02](#research-q02) 忙状态、日志存在检查与墓碑收尾组成恢复边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 待删除与日志已清后收尾不同，缺旧证据的会话无法自动重建。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 使用可丢测试档案验收恢复和到期。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源支持队列及墓碑区分，未执行任何删除。

- 已检查：作者 README、包清单、源码路径 dsh-w-archive-manager/README.md、dsh-w-archive-manager/archive-core.js、dsh-w-archive-manager/cordis.patch.yml、dsh-w-archive-manager/index.js、dsh-w-archive-manager/package.json 及固定范围 inventory；组件：dsh-w-archive-manager。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定归档管理子包 v0.2.0；只核查本地源码，未连接或删除实际会话。
- 下一步：核对目标存储支持、备份及恢复日志。

**分析版本**

- **仓库**：[wzxaaaa/dsh-w-plugin-ecosystem](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem)
- **版本号**：0.2.0（[固定提交 6eb321a](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/tree/6eb321a73301dac0a49a062edf2939114bd003d1)）
- **版本日期**：2026-10-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 把对账时间与标记来源显示给管理员，验证可否减少误清误判。

核对目标存储支持、备份及恢复日志。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 4 | 975 | 907 | 0 | — |
| .md | source | 1 | 45 | — | — | 744 |
| .mjs | test | 3 | 134 | 119 | 0 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-07），可前往 [GitHub Issues](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：需要恢复已归档会话时，怎样查明它还能恢复、等待永久删除，还是只剩待清理的元数据？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 归档面板如何提供恢复入口？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

插件读取宿主归档 ID，补齐缺时间的 sidecar 条目并生成列表；恢复移除归档标记及该管理条目，已有待删除标志则拒绝恢复。相比手工查找标记，使用者能按实际会话 ID 辨认对象与状态。列表调用会整理状态，因此即使只打开列表也应理解到期逻辑。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-w-archive-manager/archive-core.js:48-63](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/blob/6eb321a73301dac0a49a062edf2939114bd003d1/dsh-w-archive-manager/archive-core.js#L48-L63)

到期资格与归档集合同步。

<details>
<summary>查看原文（16行）</summary>

```text
export function isDue(entry, now = Date.now(), retentionMs = RETENTION_MS) {
  return entry.deleteRequestedAt !== undefined || now - entry.archivedAt >= retentionMs
}

export function reconcileEntries(state, archivedIds, now = Date.now()) {
  const archived = new Set(archivedIds)
  const entries = {}
  for (const id of archived) {
    if (state.tombstones[id] !== undefined) continue
    entries[id] = state.entries[id] ?? { archivedAt: now }
  }
  for (const [id, entry] of Object.entries(state.entries)) {
    if (entry.deleteRequestedAt === undefined || state.tombstones[id] !== undefined) continue
    entries[id] = entry
  }
  return { ...state, entries }
```

</details>

**依据 2 · 源码核查**：[dsh-w-archive-manager/index.js:353-373](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/blob/6eb321a73301dac0a49a062edf2939114bd003d1/dsh-w-archive-manager/index.js#L353-L373)

列出会话及串行恢复。

<details>
<summary>查看原文（21行）</summary>

```text
    listArchived() {
      return this.serialize(async () => {
        const state = await this.reconcile(await this._statePromise, Date.now())
        await this.saveState(state)
        return { retentionDays: RETENTION_DAYS, items: publicItems(state) }
      })
    }

    restore(sessionId) {
      if (typeof sessionId !== 'string' || sessionId.length === 0) return Promise.reject(new Error('sessionId is required'))
      return this.serialize(async () => {
        let state = await this.reconcile(await this._statePromise, Date.now())
        const entry = state.entries[sessionId]
        if (entry === undefined) throw new Error(`archived session "${sessionId}" was not found`)
        if (entry.deleteRequestedAt !== undefined) throw new Error('this session is already pending permanent deletion')
        await this.removeArchivedIds([sessionId])
        const entries = { ...state.entries }
        delete entries[sessionId]
        state = { ...state, entries }
        await this.saveState(state)
        return { restored: true, sessionId }
```

</details>

#### 缺口

- 未确认实际界面与工作区排序。
  **影响**：无法从宿主结果判断 UI 定位。
  **进一步探讨**：在隔离会话先归档再恢复。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 待删、中断和升级如何落盘？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

忙会话仍留待处理。执行先查存储，确认日志不再存在后清理派生状态并记录墓碑；重启时读取墓碑、核对真实存储和归档 ID 再收尾。旧状态可依据本地条目补回丢失标记；两侧记录同时丢失时不能据标题补猜。处理超时应看数据位置和标记，而非反复提交删除。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-w-archive-manager/index.js:296-332](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/blob/6eb321a73301dac0a49a062edf2939114bd003d1/dsh-w-archive-manager/index.js#L296-L332)

实际删除与收尾重试逻辑。

<details>
<summary>查看原文（37行）</summary>

```text
    async purge(state, sessionId, headers, now) {
      if (this.persistenceBusy(sessionId)) return { state, status: 'scheduled' }
      const header = await this.storedHeader(sessionId, headers)
      if (header !== undefined) await this.deletePersistence(header)
      if (await this.persistenceContains(sessionId)) {
        throw new Error(`session "${sessionId}" still exists after the deletion attempt`)
      }
      await this.cleanDerivedState(sessionId)
      return { state: markPurged(state, sessionId, now), status: 'deleted' }
    }

    async recoverTombstones(state, headers) {
      const finalized = []
      for (const sessionId of Object.keys(state.tombstones)) {
        if (this.persistenceBusy(sessionId)) continue
        const header = await this.storedHeader(sessionId, headers)
        if (header !== undefined) await this.deletePersistence(header)
        if (await this.persistenceContains(sessionId)) continue
        await this.cleanDerivedState(sessionId)
        finalized.push(sessionId)
      }
      if (finalized.length > 0) {
        await this.removeArchivedIds(finalized)
        state = clearTombstones(state, finalized)
      }
      return state
    }

    async reconcile(state, now) {
      const headers = await this.listHeaders()
      let archivedIds = [...this.ctx.workspaceRegistry.archivedSessionIds]
      const legacyIds = legacyRecoveryIds(state, archivedIds)
      if (legacyIds.length > 0) archivedIds = await this.addArchivedIds(legacyIds)
      state = completeLegacyRecovery(state)
      state = await this.recoverTombstones(state, headers)
      archivedIds = [...this.ctx.workspaceRegistry.archivedSessionIds]
      state = reconcileEntries(state, archivedIds, now)
```

</details>

**依据 2 · 源码核查**：[dsh-w-archive-manager/archive-core.js:66-73](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/blob/6eb321a73301dac0a49a062edf2939114bd003d1/dsh-w-archive-manager/archive-core.js#L66-L73)

按旧条目恢复缺失的归档 ID。

```text
export function legacyRecoveryIds(state, archivedIds) {
  if (state.legacyRecoveryCompleted) return []
  const archived = new Set(archivedIds)
  return Object.keys(state.entries).filter(id => !archived.has(id))
}

export function completeLegacyRecovery(state) {
  return state.legacyRecoveryCompleted ? state : { ...state, legacyRecoveryCompleted: true }
```

**依据 3 · 作者声明**：[dsh-w-archive-manager/README.md:21-27](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/blob/6eb321a73301dac0a49a062edf2939114bd003d1/dsh-w-archive-manager/README.md#L21-L27)

维护者说明旧状态信息限制。

```text
## 数据与兼容性

官方归档集合目前只保存 Session ID，不保存归档时间，也没有公开的恢复或会话删除 API。本插件在当前 profile 目录保存 `.dsh-w-archive-manager.json`，只记录归档时间、待删除请求和安全收尾标记；会话正文仍由 Harness 官方持久化层管理。v2 状态会把删除过程分为“已请求”和“已清理日志、待收尾”两个可重试阶段，进程中断后由下一次启动或定时维护继续执行。

恢复沿用官方归档集合，不改变 Workspace 中原有的 Session 排序。删除前会同时检查旧版 coordinator 与新版 tracker，避免中断 Agent 或与持久化写入链竞争。插件不会因为一次列表缺失就擅自移除官方归档 ID；遇到未知持久化结构或不安全路径会保留队列并报错，等待兼容升级。

如果旧版已经同时清空了官方 `archivedSessionIds` 和插件 sidecar 中的 `entries/tombstones`，本地就不再有足够证据区分“曾经归档失败的对话”和普通对话。v0.2.0 会自动修复仍有任一侧证据的记录，但不会凭标题、日期或文件位置猜测后删除普通对话。
```

#### 缺口

- 未模拟强退与持久化故障。
  **影响**：无法承诺中断时已经保存墓碑。
  **进一步探讨**：备份合成档案并验证中断后对账。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 存储与保留策略对采用有什么成本？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

源码的保留常量是30天，到期进入同一永久删除链。作者说明兼容 JSONL 和部分 SQLite，并严格依赖宿主内部接口；未知结构拒绝删除是目标，实际实现必须按宿主版本验收。首试应只用可丢测试会话，重要档案先建立独立备份。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-w-archive-manager/archive-core.js:1-3](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/blob/6eb321a73301dac0a49a062edf2939114bd003d1/dsh-w-archive-manager/archive-core.js#L1-L3)

30天保留常量。

```text
export const RETENTION_DAYS = 30
export const RETENTION_MS = RETENTION_DAYS * 24 * 60 * 60 * 1000
export const STATE_VERSION = 2
```

**依据 2 · 源码核查**：[dsh-w-archive-manager/index.js:324-341](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/blob/6eb321a73301dac0a49a062edf2939114bd003d1/dsh-w-archive-manager/index.js#L324-L341)

整理状态时找出到期条目。

<details>
<summary>查看原文（18行）</summary>

```text
    async reconcile(state, now) {
      const headers = await this.listHeaders()
      let archivedIds = [...this.ctx.workspaceRegistry.archivedSessionIds]
      const legacyIds = legacyRecoveryIds(state, archivedIds)
      if (legacyIds.length > 0) archivedIds = await this.addArchivedIds(legacyIds)
      state = completeLegacyRecovery(state)
      state = await this.recoverTombstones(state, headers)
      archivedIds = [...this.ctx.workspaceRegistry.archivedSessionIds]
      state = reconcileEntries(state, archivedIds, now)
      const dueIds = Object.entries(state.entries)
        .filter(([, entry]) => isDue(entry, now))
        .map(([sessionId]) => sessionId)
      for (const sessionId of dueIds) state = markDeleteRequested(state, sessionId, now)
      if (dueIds.length > 0) await this.saveState(state)
      for (const [sessionId, entry] of Object.entries(state.entries)) {
        if (!isDue(entry, now)) continue
        const result = await this.purge(state, sessionId, headers, now)
        state = result.state
```

</details>

**依据 3 · 作者声明**：[dsh-w-archive-manager/README.md:15-25](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/blob/6eb321a73301dac0a49a062edf2939114bd003d1/dsh-w-archive-manager/README.md#L15-L25)

作者说明持久化后端依赖。

<details>
<summary>查看原文（11行）</summary>

```text
- 同时兼容旧版 `SessionHeader[]` 和新版 `SessionPersistenceSnapshot[]` 会话列表；
- 插件升级时自动迁移 v1 状态，重新挂回被旧版兼容故障误清的归档标记，并续跑待删除记录；
- 新版 JSONL 删除会清理完整的会话目录（包含多代日志和锁文件），不是只删当前代文件；
- 支持当前默认 JSONL 持久化后端，并对旧版 SQLite 后端保留受保护适配；
- 源码内部接口发生不兼容变化时拒绝删除并保留数据。

## 数据与兼容性

官方归档集合目前只保存 Session ID，不保存归档时间，也没有公开的恢复或会话删除 API。本插件在当前 profile 目录保存 `.dsh-w-archive-manager.json`，只记录归档时间、待删除请求和安全收尾标记；会话正文仍由 Harness 官方持久化层管理。v2 状态会把删除过程分为“已请求”和“已清理日志、待收尾”两个可重试阶段，进程中断后由下一次启动或定时维护继续执行。

恢复沿用官方归档集合，不改变 Workspace 中原有的 Session 排序。删除前会同时检查旧版 coordinator 与新版 tracker，避免中断 Agent 或与持久化写入链竞争。插件不会因为一次列表缺失就擅自移除官方归档 ID；遇到未知持久化结构或不安全路径会保留队列并报错，等待兼容升级。
```

</details>

#### 缺口

- 没有跨版本真实对照。
  **影响**：不能确认每种后端在升级后都安全。
  **进一步探讨**：只在支持后端核对时限和重启。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断值不值得纳入会话管理？

**研究主题**：采用判断、新假设与验证

#### 完整回答

有归档治理需求的团队可先用三条测试会话分别观察恢复、仍忙的排队、到期后核对。若状态与持久化或备份不一致，保持现有归档并停用自动路径。可验证在列表显示最后一次成功对账和标记来源是否减少误认。

#### 证据与依据

**依据 1 · 源码核查**：[dsh-w-archive-manager/index.js:307-320](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/blob/6eb321a73301dac0a49a062edf2939114bd003d1/dsh-w-archive-manager/index.js#L307-L320)

墓碑对账区分待确认状态。

<details>
<summary>查看原文（14行）</summary>

```text
    async recoverTombstones(state, headers) {
      const finalized = []
      for (const sessionId of Object.keys(state.tombstones)) {
        if (this.persistenceBusy(sessionId)) continue
        const header = await this.storedHeader(sessionId, headers)
        if (header !== undefined) await this.deletePersistence(header)
        if (await this.persistenceContains(sessionId)) continue
        await this.cleanDerivedState(sessionId)
        finalized.push(sessionId)
      }
      if (finalized.length > 0) {
        await this.removeArchivedIds(finalized)
        state = clearTombstones(state, finalized)
      }
```

</details>

**依据 2 · 源码核查**：[dsh-w-archive-manager/index.js:353-373](https://github.com/wzxaaaa/dsh-w-plugin-ecosystem/blob/6eb321a73301dac0a49a062edf2939114bd003d1/dsh-w-archive-manager/index.js#L353-L373)

列表与恢复结果可逐项核验。

<details>
<summary>查看原文（21行）</summary>

```text
    listArchived() {
      return this.serialize(async () => {
        const state = await this.reconcile(await this._statePromise, Date.now())
        await this.saveState(state)
        return { retentionDays: RETENTION_DAYS, items: publicItems(state) }
      })
    }

    restore(sessionId) {
      if (typeof sessionId !== 'string' || sessionId.length === 0) return Promise.reject(new Error('sessionId is required'))
      return this.serialize(async () => {
        let state = await this.reconcile(await this._statePromise, Date.now())
        const entry = state.entries[sessionId]
        if (entry === undefined) throw new Error(`archived session "${sessionId}" was not found`)
        if (entry.deleteRequestedAt !== undefined) throw new Error('this session is already pending permanent deletion')
        await this.removeArchivedIds([sessionId])
        const entries = { ...state.entries }
        delete entries[sessionId]
        state = { ...state, entries }
        await this.saveState(state)
        return { restored: true, sessionId }
```

</details>

#### 缺口

- 未测长期持久化和真实事故。
  **影响**：采用建议只适用隔离验证。
  **进一步探讨**：记录剩余日志、列表和备份恢复情况。

[返回分类](../../views/categories/OFFICE-OPERATIONS.md) · [返回首页](../../../README.md)

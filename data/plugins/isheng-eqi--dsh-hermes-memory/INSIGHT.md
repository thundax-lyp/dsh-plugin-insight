# DSH Hermes Memory

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6987dbd](https://github.com/isheng-eqi/dsh-hermes-memory/tree/6987dbd9fb4181df9c9f3a16ebaf347b5907070e)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/isheng-eqi/dsh-hermes-memory) [![npm 30d 2,243](https://img.shields.io/static/v1?label=npm+30d&message=2%2C243&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hermes-memory) [![最新发布 2026-11-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-hermes-memory)
<!-- END META -->

> **功能**：持久保存长期事实，供 DSH 新会话使用，并提供审阅与人工确认。

> **亮点**：[Q01](#research-q01) 无需重输已核实的跨会话事实

> **主要限制**：[Q02](#research-q02) 写入审核、快照和数据去向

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
  - [Q01 · 长期事实怎样跨 DSH 会话起作用？](#detail-section-11)
  - [Q02 · 写入审核、后台模型和数据范围的责任如何分配？](#detail-section-12)
  - [Q03 · 怎样试用和退出而不带走不需要的资料？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 重复输入长期偏好和稳定事实

手工提示或笔记

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 管理长期事实 | 会话快照、主模型与后台路由、长期资料治理 |
| 后台 | 可选审阅 | 会话快照、主模型与后台路由、长期资料治理 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 会话、工具和存储 | 是 | 写入与读取快照 | 继续手工管理长效偏好 |
| 宿主模型路由 | 后台审阅时 | 审阅会话中的事实 | 保持后台审阅停用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 选用不敏感且稳定的偏好对比两个独立会话 | 与旧路径结果一致 |
| 退出 | 在独立测试库用普通条目核对导出范围及卸载后的宿主状态 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 测试会话和普通偏好样本 | 环境核对和对照 | 实际投入未测 |
| 退出 | 审查导出、停用写入与审阅、核对持久资料 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 无需重输已核实的跨会话事实 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 写入审核、快照和数据去向

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 无需重输已核实的跨会话事实

模型工具写条目，后续会话读快照，可选后台审阅

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 写入审核、快照和数据去向

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 在独立测试库用普通条目核对导出范围及卸载后的宿主状态

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 host.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[isheng-eqi/dsh-hermes-memory](https://github.com/isheng-eqi/dsh-hermes-memory)
- **版本号**：2.1.0（[固定提交 6987dbd](https://github.com/isheng-eqi/dsh-hermes-memory/tree/6987dbd9fb4181df9c9f3a16ebaf347b5907070e)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 高频而稳定的事实减少重复说明，但要维护误记与模型数据边界

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 15 | 1401 | — | — | 30828 |
| .js | source | 10 | 5495 | 4895 | 457 | — |
| .mjs | source | 6 | 568 | 527 | 25 | — |
| .mjs | test | 20 | 4670 | 4380 | 59 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/isheng-eqi/dsh-hermes-memory/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=9&color=737b86&logo=github)](https://github.com/isheng-eqi/dsh-hermes-memory/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/isheng-eqi/dsh-hermes-memory/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 6987dbd9fb4181df9c9f3a16ebaf347b5907070e，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 长期事实怎样跨 DSH 会话起作用？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

记忆工具为长期事实提供记忆库。会话启动时将持久条目组装成上下文快照，当前会话使用该次快照，库中新变化由后续会话取得。对一般个人偏好，原有方法是重贴提示或维护外部笔记。

#### 证据与依据

**依据 1 · 源码核查**：[host.js:1677-1714](https://github.com/isheng-eqi/dsh-hermes-memory/blob/6987dbd9fb4181df9c9f3a16ebaf347b5907070e/host.js#L1677-L1714)

新会话展开记忆快照并明确生效时点

<details>
<summary>查看原文（38行）</summary>

```text
  }
  function isOurMessage(event, marker) {
    if (!event || event.type !== 'user/message') return false
    const source = event.data && event.data.source
    if (!isOurSource(source)) return false
    const blocks = event.data.content
    if (!Array.isArray(blocks)) return false
    return blocks.some((b) => b && b.type === 'text' && typeof b.text === 'string' && b.text.includes(marker))
  }
  function renderMemoryBlock(bank) {
    const entries = entriesOf(bank)
    if (entries.length === 0) return ''
    const header = `${HEADERS[bank]} [${usageLine(bank)}]`
    const promptEntries = entries.map(entry => CONTENT_GUARD && scanMemoryContent(entry)
      ? '[Memory entry withheld by the content guard; review it in the memory panel.]' : entry)
    const content = escapeFrame(renderEntries(promptEntries))
    return `${RULER}\n${header}\n${RULER}\n${content}`
  }
  function renderSnapshotMessage() {
    const blocks = ENABLED_BANKS.map(renderMemoryBlock).filter((b) => b !== '')
    if (blocks.length === 0) blocks.push('Both persistent memory banks are empty at session start.')
    return [
      SYSTEM_REMINDER_OPEN,
      MARKER_SNAPSHOT,
      'Persistent memory, maintained with the `memory` tool. It was captured when this session started and does not change mid-session; entries persist across sessions.',
      MEMORY_GUIDANCE,
      '',
      blocks.join('\n\n'),
      SYSTEM_REMINDER_CLOSE,
    ].join('\n')
  }
  let messageCounter = 0
  function makeMessage(text) {
    messageCounter += 1
    return {
      id: `hermes-memory-${messageCounter}-${Date.now().toString(36)}`,
      role: 'user',
      content: [{ type: 'text', text }],
```

</details>

**依据 2 · 源码核查**：[host.js:1487-1525](https://github.com/isheng-eqi/dsh-hermes-memory/blob/6987dbd9fb4181df9c9f3a16ebaf347b5907070e/host.js#L1487-L1525)

写工具及人工确认提交路径

<details>
<summary>查看原文（39行）</summary>

```text
  const memoryCall = async (args, provenance = {}, signal) => {
    const normalized = normalizeMemoryCall(args, ENABLED_BANKS)
    if (!normalized.success) return consolidationFailure(failures, MAX_CONSOLIDATION_FAILURES, args.target || 'memory', normalized, (provenance.source === 'background-review' ? provenance.sessionId + ':review:' + provenance.turn : provenance.sessionId) || 'anon')
    return await applyBatch(normalized.target, normalized.operations, (provenance.source === 'background-review' ? provenance.sessionId + ':review:' + provenance.turn : provenance.sessionId) || 'anon', {
      background: provenance.source === 'background-review', provenance, signal,
    })
  }
  const pendingAction = (args, provenance = {}) => enqueue(async () => {
    await ensureRuntime()
    if (args.action === 'list') {
      const records = pendingRecords().filter(record => provenance.source === 'owner-ui' || ENABLED_BANKS.includes(record.target))
      return { success: true, pending: cloneJson(records), pendingCount: records.length }
    }
    if (!['approve', 'discard'].includes(args.action) || typeof args.id !== 'string') return { success: false, error: 'Specify list, approve, or discard; changes require a proposal id.' }
    const record = runtime.data.pending[args.id]
    if (!record) return { success: false, error: 'Pending proposal not found' }
    if (args.action === 'discard') {
      if (!['pending', 'applying', 'interrupted'].includes(record.status)) return { success: false, error: 'Proposal is already resolved: ' + record.status }
      const data = cloneJson(runtime.data)
      data.pending[args.id].status = 'discarded'; data.pending[args.id].finishedAt = new Date().toISOString()
      await saveRuntime(data)
      return { success: true, id: args.id, status: 'discarded' }
    }
    if (record.status !== 'pending') return { success: false, error: 'Proposal cannot be reapplied: ' + record.status }
    const out = await commitBatch(record.target, record.operations, provenance.sessionId || 'approval', { approvalId: args.id, pins: record.pins })
    const data = cloneJson(runtime.data)
    data.pending[args.id].status = out.success ? 'approved' : 'pending'
    data.pending[args.id].lastResult = out.error || null
    data.pending[args.id].approvedBy = provenance
    if (out.success) data.pending[args.id].finishedAt = new Date().toISOString()
    await saveRuntime(data)
    return { ...out, pendingId: args.id }
  })
  if (ENABLED_BANKS.length) ctx.effect(() => registerTool(
    'memory', createMemoryToolDescription(ENABLED_BANKS), createMemoryToolParameters(ENABLED_BANKS), renderWriteResult,
    (args, exec) => memoryCall(args, { source: 'main-model', sessionId: sessionIdOf(exec) }, exec.signal),
  ))
  ctx.effect(() => registerTool('memory_pending',
    'List durable memory proposals awaiting the owner. Approval and discard are available only through the authenticated memory panel.',
```

</details>

#### 缺口

- 真实任务收益及误记频率
  **影响**：跨会话误记会持续增加纠正成本
  **进一步探讨**：选用不敏感且稳定的偏好对比两个独立会话

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 写入审核、后台模型和数据范围的责任如何分配？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

前台模型可请求写入。固定写入逻辑含一类待确认分支，人工确认经原始操作和记忆条目约束后提交；已有检测以启发式为主。可选后台审阅使用已捕获的会话配置请求模型，卸载结束监听并中止在途审阅。数据处理受实际模型路由及其留存 policy 约束。

#### 证据与依据

**依据 1 · 源码核查**：[host.js:1385-1427](https://github.com/isheng-eqi/dsh-hermes-memory/blob/6987dbd9fb4181df9c9f3a16ebaf347b5907070e/host.js#L1385-L1427)

写入遇防护条件创建待确认记录

<details>
<summary>查看原文（43行）</summary>

```text
    }
    const updated = new Map(before)
    for (const task of tasks) {
      if (task.kind === 'del') updated.delete(task.key)
      else updated.set(task.key, task.record)
    }
    if (options.approvalId && JSON.stringify(pins) !== JSON.stringify(options.pins)) {
      return { success: false, target: bank, error: 'Pending proposal is stale: its whole matched entry changed' }
    }
    if (options.signal?.aborted) throw new Error('Memory write was cancelled')
    const stage = !options.owner && !options.approvalId && (config.writeApproval === true || options.background && operations.some(op => op.action !== 'add'))
    if (tasks.length && stage) {
      await ensureRuntime()
      if (options.signal?.aborted) throw new Error('Memory write was cancelled')
      const data = cloneJson(runtime.data)
      const id = 'proposal-' + Date.now().toString(36) + '-' + Math.random().toString(36).slice(2, 10)
      data.pending[id] = { id, target: bank, operations: cloneJson(operations), pins,
        provenance: options.provenance || { source: 'main-model', sessionId }, status: 'pending', createdAt: new Date().toISOString() }
      await saveRuntime(data)
      return { success: true, pending: true, pendingId: id, target: bank, message: 'Proposal saved for explicit approval; memory is unchanged.', usage: usageLine(bank), entryCount: entriesOf(bank).length }
    }
    if (options.signal?.aborted) throw new Error('Memory write was cancelled')
    if (options.approvalId) {
      const data = cloneJson(runtime.data)
      data.pending[options.approvalId].status = 'applying'
      await saveRuntime(data)
    }
    if (tasks.length > 0) {
      const tables = Object.fromEntries(BANKS.map(name => [name, Object.fromEntries(name === bank ? updated : store.tables[name])]))
      try {
        const seqHighWater = { ...store.seq, [bank]: seqCounter.next - 1 }
        await store.unit.setGlobal({ format: 2, tables, seqHighWater })
      } catch (error) {
        // A rejected publication may already have committed, even on host-json.
        // Quarantine this plugin cache until a fresh instance reads the truth.
        rememberStorageError(error, true)
        throw error
      }
      store.tables[bank] = updated
    }
    store.seq[bank] = seqCounter.next - 1

    failures.delete(sessionId)
```

</details>

**依据 2 · 源码核查**：[host.js:1487-1525](https://github.com/isheng-eqi/dsh-hermes-memory/blob/6987dbd9fb4181df9c9f3a16ebaf347b5907070e/host.js#L1487-L1525)

写工具及人工确认提交路径

<details>
<summary>查看原文（39行）</summary>

```text
  const memoryCall = async (args, provenance = {}, signal) => {
    const normalized = normalizeMemoryCall(args, ENABLED_BANKS)
    if (!normalized.success) return consolidationFailure(failures, MAX_CONSOLIDATION_FAILURES, args.target || 'memory', normalized, (provenance.source === 'background-review' ? provenance.sessionId + ':review:' + provenance.turn : provenance.sessionId) || 'anon')
    return await applyBatch(normalized.target, normalized.operations, (provenance.source === 'background-review' ? provenance.sessionId + ':review:' + provenance.turn : provenance.sessionId) || 'anon', {
      background: provenance.source === 'background-review', provenance, signal,
    })
  }
  const pendingAction = (args, provenance = {}) => enqueue(async () => {
    await ensureRuntime()
    if (args.action === 'list') {
      const records = pendingRecords().filter(record => provenance.source === 'owner-ui' || ENABLED_BANKS.includes(record.target))
      return { success: true, pending: cloneJson(records), pendingCount: records.length }
    }
    if (!['approve', 'discard'].includes(args.action) || typeof args.id !== 'string') return { success: false, error: 'Specify list, approve, or discard; changes require a proposal id.' }
    const record = runtime.data.pending[args.id]
    if (!record) return { success: false, error: 'Pending proposal not found' }
    if (args.action === 'discard') {
      if (!['pending', 'applying', 'interrupted'].includes(record.status)) return { success: false, error: 'Proposal is already resolved: ' + record.status }
      const data = cloneJson(runtime.data)
      data.pending[args.id].status = 'discarded'; data.pending[args.id].finishedAt = new Date().toISOString()
      await saveRuntime(data)
      return { success: true, id: args.id, status: 'discarded' }
    }
    if (record.status !== 'pending') return { success: false, error: 'Proposal cannot be reapplied: ' + record.status }
    const out = await commitBatch(record.target, record.operations, provenance.sessionId || 'approval', { approvalId: args.id, pins: record.pins })
    const data = cloneJson(runtime.data)
    data.pending[args.id].status = out.success ? 'approved' : 'pending'
    data.pending[args.id].lastResult = out.error || null
    data.pending[args.id].approvedBy = provenance
    if (out.success) data.pending[args.id].finishedAt = new Date().toISOString()
    await saveRuntime(data)
    return { ...out, pendingId: args.id }
  })
  if (ENABLED_BANKS.length) ctx.effect(() => registerTool(
    'memory', createMemoryToolDescription(ENABLED_BANKS), createMemoryToolParameters(ENABLED_BANKS), renderWriteResult,
    (args, exec) => memoryCall(args, { source: 'main-model', sessionId: sessionIdOf(exec) }, exec.signal),
  ))
  ctx.effect(() => registerTool('memory_pending',
    'List durable memory proposals awaiting the owner. Approval and discard are available only through the authenticated memory panel.',
```

</details>

**依据 3 · 源码核查**：[host.js:716-763](https://github.com/isheng-eqi/dsh-hermes-memory/blob/6987dbd9fb4181df9c9f3a16ebaf347b5907070e/host.js#L716-L763)

可选后台审阅调用并清理

<details>
<summary>查看原文（48行）</summary>

```text
      const sessions = ctx.get('sessions')
      let flushError
      if (typeof sessions?.flush === 'function') {
        try { captured.provenance.durable = await sessions.flush(session) }
        catch (error) { flushError = error }
      }
      const claimed = await claimReview(sessionId, turn, captured.provenance)
      if (!claimed) return
      if (flushError) {
        last = { status: 'failed', error: 'Session flush failed: ' + String(flushError.message || flushError) }
        await finishReview(sessionId, turn, last)
        return
      }
      const llm = ctx.get('llm')
      if (!llm || typeof llm.prepareCall !== 'function' || !captured.config) {
        last = { status: 'unavailable', error: !llm ? 'LLM service is unavailable' : 'Parent model configuration is unavailable' }
        await finishReview(sessionId, turn, last)
        return
      }
      const stopTimeout = ctx.timeout(() => controller.abort(new Error('Memory review timed out')), settings.timeoutMs)
      try {
        if (disposed) controller.abort(new Error('Memory plugin is disposed'))
        const result = await runReview({
          llm, config: captured.config, messages: captured.messages, system: system(), tools,
          executeMemory: args => executeMemory(args, captured.provenance, controller.signal), readMemory,
          signal: controller.signal, maxIterations: settings.maxIterations, sessionId,
        })
        const usage = result.usage && Object.keys(result.usage).length ? result.usage : undefined
        last = { status: controller.signal.aborted ? 'interrupted' : result.status, error: result.error ? String(result.error.message || result.error) : null,
          ...(usage ? { usage } : {}), ...(Number.isSafeInteger(result.toolCalls) ? { toolCalls: result.toolCalls } : {}) }
        await finishReview(sessionId, turn, { ...result, status: last.status, error: last.error })
      } catch (error) {
        last = { status: controller.signal.aborted ? 'interrupted' : 'failed', error: String(error.message || error) }
        await finishReview(sessionId, turn, last)
      } finally { stopTimeout() }
    }).catch(error => { last = { status: 'failed', error: String(error.message || error) } }).finally(() => {
      active.delete(sessionId); tasks.delete(task)
    })
    tasks.add(task)
  }
  const off = ctx.on('session/event', observe)
  return {
    status: () => ({ ...last, ...(active.size ? { status: 'running', error: null } : {}), enabled: settings.enabled, interval: settings.interval, active: active.size }),
    async drain() { await Promise.allSettled([...tasks]) },
    async dispose() {
      disposed = true
      if (typeof off === 'function') off()
      for (const controller of active.values()) controller.abort(new Error('Memory plugin is disposed'))
```

</details>

#### 缺口

- 宿主授权、审阅数据留存与正常拒绝
  **影响**：决定个人资料是否适用
  **进一步探讨**：在测试配置用普通样例检查待审核条目和数据权限

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样试用和退出而不带走不需要的资料？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议经常重复讲同一组非敏感事实的个人 DSH 用户观察。相较手贴提示，新会话从持久库读取固定快照，维护入口支持导出。若开始记下短期或私人信息，核对并导出需要保留的条目，关闭插件或后台审阅，回到手工笔记。

#### 证据与依据

**依据 1 · 源码核查**：[host.js:1677-1714](https://github.com/isheng-eqi/dsh-hermes-memory/blob/6987dbd9fb4181df9c9f3a16ebaf347b5907070e/host.js#L1677-L1714)

新会话展开记忆快照并明确生效时点

<details>
<summary>查看原文（38行）</summary>

```text
  }
  function isOurMessage(event, marker) {
    if (!event || event.type !== 'user/message') return false
    const source = event.data && event.data.source
    if (!isOurSource(source)) return false
    const blocks = event.data.content
    if (!Array.isArray(blocks)) return false
    return blocks.some((b) => b && b.type === 'text' && typeof b.text === 'string' && b.text.includes(marker))
  }
  function renderMemoryBlock(bank) {
    const entries = entriesOf(bank)
    if (entries.length === 0) return ''
    const header = `${HEADERS[bank]} [${usageLine(bank)}]`
    const promptEntries = entries.map(entry => CONTENT_GUARD && scanMemoryContent(entry)
      ? '[Memory entry withheld by the content guard; review it in the memory panel.]' : entry)
    const content = escapeFrame(renderEntries(promptEntries))
    return `${RULER}\n${header}\n${RULER}\n${content}`
  }
  function renderSnapshotMessage() {
    const blocks = ENABLED_BANKS.map(renderMemoryBlock).filter((b) => b !== '')
    if (blocks.length === 0) blocks.push('Both persistent memory banks are empty at session start.')
    return [
      SYSTEM_REMINDER_OPEN,
      MARKER_SNAPSHOT,
      'Persistent memory, maintained with the `memory` tool. It was captured when this session started and does not change mid-session; entries persist across sessions.',
      MEMORY_GUIDANCE,
      '',
      blocks.join('\n\n'),
      SYSTEM_REMINDER_CLOSE,
    ].join('\n')
  }
  let messageCounter = 0
  function makeMessage(text) {
    messageCounter += 1
    return {
      id: `hermes-memory-${messageCounter}-${Date.now().toString(36)}`,
      role: 'user',
      content: [{ type: 'text', text }],
```

</details>

**依据 2 · 源码核查**：[host.js:1487-1525](https://github.com/isheng-eqi/dsh-hermes-memory/blob/6987dbd9fb4181df9c9f3a16ebaf347b5907070e/host.js#L1487-L1525)

写工具及人工确认提交路径

<details>
<summary>查看原文（39行）</summary>

```text
  const memoryCall = async (args, provenance = {}, signal) => {
    const normalized = normalizeMemoryCall(args, ENABLED_BANKS)
    if (!normalized.success) return consolidationFailure(failures, MAX_CONSOLIDATION_FAILURES, args.target || 'memory', normalized, (provenance.source === 'background-review' ? provenance.sessionId + ':review:' + provenance.turn : provenance.sessionId) || 'anon')
    return await applyBatch(normalized.target, normalized.operations, (provenance.source === 'background-review' ? provenance.sessionId + ':review:' + provenance.turn : provenance.sessionId) || 'anon', {
      background: provenance.source === 'background-review', provenance, signal,
    })
  }
  const pendingAction = (args, provenance = {}) => enqueue(async () => {
    await ensureRuntime()
    if (args.action === 'list') {
      const records = pendingRecords().filter(record => provenance.source === 'owner-ui' || ENABLED_BANKS.includes(record.target))
      return { success: true, pending: cloneJson(records), pendingCount: records.length }
    }
    if (!['approve', 'discard'].includes(args.action) || typeof args.id !== 'string') return { success: false, error: 'Specify list, approve, or discard; changes require a proposal id.' }
    const record = runtime.data.pending[args.id]
    if (!record) return { success: false, error: 'Pending proposal not found' }
    if (args.action === 'discard') {
      if (!['pending', 'applying', 'interrupted'].includes(record.status)) return { success: false, error: 'Proposal is already resolved: ' + record.status }
      const data = cloneJson(runtime.data)
      data.pending[args.id].status = 'discarded'; data.pending[args.id].finishedAt = new Date().toISOString()
      await saveRuntime(data)
      return { success: true, id: args.id, status: 'discarded' }
    }
    if (record.status !== 'pending') return { success: false, error: 'Proposal cannot be reapplied: ' + record.status }
    const out = await commitBatch(record.target, record.operations, provenance.sessionId || 'approval', { approvalId: args.id, pins: record.pins })
    const data = cloneJson(runtime.data)
    data.pending[args.id].status = out.success ? 'approved' : 'pending'
    data.pending[args.id].lastResult = out.error || null
    data.pending[args.id].approvedBy = provenance
    if (out.success) data.pending[args.id].finishedAt = new Date().toISOString()
    await saveRuntime(data)
    return { ...out, pendingId: args.id }
  })
  if (ENABLED_BANKS.length) ctx.effect(() => registerTool(
    'memory', createMemoryToolDescription(ENABLED_BANKS), createMemoryToolParameters(ENABLED_BANKS), renderWriteResult,
    (args, exec) => memoryCall(args, { source: 'main-model', sessionId: sessionIdOf(exec) }, exec.signal),
  ))
  ctx.effect(() => registerTool('memory_pending',
    'List durable memory proposals awaiting the owner. Approval and discard are available only through the authenticated memory panel.',
```

</details>

**依据 3 · 源码核查**：[host.js:1531-1549](https://github.com/isheng-eqi/dsh-hermes-memory/blob/6987dbd9fb4181df9c9f3a16ebaf347b5907070e/host.js#L1531-L1549)

维护端导出和压缩入口

<details>
<summary>查看原文（19行）</summary>

```text
  // Maintenance is owner-only; no model tool can compact or export hidden banks.
  const maintenance = args => enqueue(async () => {
    await ensureReady()
    if (runtime.unknown) throw runtimeReloadError()
    if (args.action === 'export') {
      // A read-only backup must not recover/rewrite in-flight evidence on GET.
      const unit = runtime.unit || await storageBackend().kv.open({ name: 'hermes_memory_runtime', version: 1, tables: [], hasGlobal: true })
      try { return createMemoryExport(await store.unit.loadAll(), await unit.loadAll(), { createdAt: new Date().toISOString() }) }
      finally { if (unit !== runtime.unit) await unit.close() }
    }
    if (args.action === 'compact') {
      await ensureRuntime()
      await store.unit.loadAll()
      await runtime.unit.loadAll()
      const result = compactRuntime(runtime.data, { before: args.before, maxDetailed: args.maxDetailed })
      if (result.summary.changed) await saveRuntime(result.data)
      return { success: true, ...result.summary }
    }
    throw new Error('Specify export or compact')
```

</details>

#### 缺口

- 导出读取兼容、卸载后存储生命周期
  **影响**：影响资料治理与回退
  **进一步探讨**：在独立测试库用普通条目核对导出范围及卸载后的宿主状态

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

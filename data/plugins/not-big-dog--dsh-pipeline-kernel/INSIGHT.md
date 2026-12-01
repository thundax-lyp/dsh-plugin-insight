# DSH Pipeline Kernel

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[b9506a8](https://github.com/not-big-dog/DSH-pipeline-kernel/tree/b9506a8ca5c847230db1bdc85c47c0091ab8871f)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/not-big-dog/DSH-pipeline-kernel)
<!-- END META -->

> **功能**：将 DSH 角色工作流落入持久任务、人工门控、产物和巡检。

> **亮点**：[Q01](#research-q01) 用持久迁移管任务，[Q02](#research-q02) 分开处理放行、继续与返工上限。

> **主要限制**：[Q03](#research-q03) 缓解重放，但数据库、唤醒和产物仍需端到端验证。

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
  - [Q01 · 任务状态和启动入口如何建立？](#detail-section-11)
  - [Q02 · 完成、返工和人工门如何选路？](#detail-section-12)
  - [Q03 · 待路由任务如何避免重复后继？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要跨多个 DSH 角色接手并核查交付的协作小组。

人工维护任务表并通过会话交接文件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 任务板 | 分配和认领 | 从已认领到已完成 |
| 路由 | 推进或阻塞 | 人工门控通知主管 |
| 巡检 | 提示长时间静止 | 最终恢复待测 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 存储域及工具 | 必要 | 持久化和调度 | 启动不可用 |
| 角色会话及主管 | 实际交付必要 | 收任务和门控 | 等待恢复或人工处理 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 建板 | 登记两角色 | 检查队列与目标 |
| 推送 | 认领完成 | 检查后继或人工门 |
| 恢复 | 审查待路由任务 | 核对各任务最多一次后继 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | DSH 及模型 | 配置角色及目录 | 无工时数据 |
| 持续 | 模型和存储资源 | 检查卡住阶段 | 耗用未测 |
| 恢复 | 原会话可继续 | 人工补交 | 积压未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 结构化交接 | 源码有状态和自动门控 | 丢单率未测 |
| 状态恢复 | 保留标记和锁 | 跨重启和多进程边界未测 |

> **思考**：[Q03](#research-q03) 缓解重放，但数据库、唤醒和产物仍需端到端验证。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 用持久迁移管任务，[Q02](#research-q02) 分开处理放行、继续与返工上限。

内置宿主工具、命令和可选 Web；进程内去重锁不能直接外推到多实例。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 缓解重放，但数据库、唤醒和产物仍需端到端验证。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 先试两角色和一个人工门控，逐单核对待路由状态。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

[Q01](#research-q01) 用持久迁移管任务，[Q02](#research-q02) 分开处理放行、继续与返工上限。 只读固定原件，未运行宿主。

- 已检查：作者 README、包清单、源码路径 lib/index.js、lib/pipeline.js、lib/watchdog.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包，涉及任务、路由和恢复语义。
- 下一步：只读固定原件，未运行宿主。

**分析版本**

- **仓库**：[not-big-dog/DSH-pipeline-kernel](https://github.com/not-big-dog/DSH-pipeline-kernel)
- **版本号**：0.9.0（[固定提交 b9506a8](https://github.com/not-big-dog/DSH-pipeline-kernel/tree/b9506a8ca5c847230db1bdc85c47c0091ab8871f)）
- **版本日期**：2026-08-25（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 用影子流程对比人工交接丢单与重复单。

只读固定原件，未运行宿主。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 17 | 4491 | — | — | 51380 |
| .js | source | 22 | 5299 | 4429 | 722 | — |
| .ts | source | 3 | 386 | 322 | 41 | — |
| .tsx | source | 2 | 795 | 705 | 63 | — |
| .js | test | 15 | 1465 | 1223 | 150 | — |

</details>

**活跃度**

[![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/not-big-dog/DSH-pipeline-kernel/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/not-big-dog/DSH-pipeline-kernel/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：查明一次角色交接如何从落库转为后继，并评估重试和人工审批边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 任务状态和启动入口如何建立？

**研究主题**：功能与机制、场景与需求、依赖、兼容与流程、工程质量与复用

#### 完整回答

需要跨角色处理同一条工作任务的维护者可以使用工具入口登记、认领及回填结果。插件装入工具后，在需要状态时打开存储域。认领只允许 open 转 claimed，完成只允许 claimed 转 done，状态检查在表更新闭包内。完成同时记录结果、时间与待路由标记，磁盘任务文件在更新之后另行写入。因此文件与任务表的状态可能在观察时间不同，不应用文档存在性代替实际认领、完成和后继。与手工在 issue 写交接相比，插件显式保留状态条件；单人短任务未必需要新增存储及角色配置。合格结果是可追溯的任务 ID、状态和产物，且重复认领拒绝。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:38-61](https://github.com/not-big-dog/DSH-pipeline-kernel/blob/b9506a8ca5c847230db1bdc85c47c0091ab8871f/lib/index.js#L38-L61)

存储域和工具生命周期。

<details>
<summary>查看原文（24行）</summary>

```text
export function apply(ctx, config) {
  // 域打开是异步的——lazy init（首次工具调用时 await），照 task-relay 模式
  let domainPromise = null
  const getDomain = () => {
    if (!domainPromise) {
      domainPromise = ctx.storageDomain.open(kernelDomain).then((domain) => {
        ctx.effect(() => () => domain.close())
        return domain
      }).catch((err) => {
        // 域打开失败：工具调用时才会暴露（lazy）
        throw err
      })
    }
    return domainPromise
  }

  // 注册内核工具（同步执行；disposer 收集进 effect）
  const tools = registerTools({ getDomain, config, ctx })
  const disposers = []
  for (const tool of tools) disposers.push(ctx.tools.register(tool))
  // ⚠️ cordis ctx.effect(fn)：fn 立即执行，返回值才是卸载 disposer——必须 return
  ctx.effect(() => () => {
    for (const d of disposers) d()
  })
```

</details>

**依据 2 · 源码核查**：[lib/pipeline.js:335-372](https://github.com/not-big-dog/DSH-pipeline-kernel/blob/b9506a8ca5c847230db1bdc85c47c0091ab8871f/lib/pipeline.js#L335-L372)

检查状态转移，并先保存待路由。

<details>
<summary>查看原文（38行）</summary>

```text
async function transition({ domain, config, taskId, from, to, patch }) {
  let next
  try {
    next = await domain.table('tasks').update(taskId, (cur) => {
      if (cur.status !== from) {
        throw new KernelError('BAD_STATE', `状态 ${cur.status} 不能执行 ${from}→${to}`, { taskId, from, to })
      }
      const p = typeof patch === 'function' ? patch(cur) : patch
      return { ...cur, status: to, updatedAt: Date.now(), ...p }
    })
  } catch (err) {
    if (err instanceof KernelError) throw err
    if (err?.code === 'missing-key' || /missing-key/.test(String(err?.message ?? err))) {
      throw new KernelError('MISSING_KEY', `任务 ${taskId} 不存在`, { taskId })
    }
    throw err
  }
  writeTaskFile({ domain, config }, next)
  return next
}

/** 认领：open→claimed。 */
export async function claimTask({ domain, config, taskId, claimedBy }) {
  return transition({ domain, config, taskId, from: 'open', to: 'claimed', patch: { claimedBy } })
}

/** 完成：claimed→done（result 带产物路径 + 审查 route 标记）。
 * 审查 P1-1：提交时打 `routing:pending` 标记——autoRoute 完成（任何正常结局）后清除；
 * 进程在 done 与 autoRoute 之间崩溃 → 标记残留 → reconcileZombies 扫描补投。 */
export async function doneTask({ domain, config, taskId, result }) {
  return transition({
    domain, config, taskId, from: 'claimed', to: 'done',
    patch: (cur) => ({
      result,
      doneAt: Date.now(),
      tags: cur.tags.includes('routing:pending') ? cur.tags : [...cur.tags, 'routing:pending'],
    }),
  })
```

</details>

#### 缺口

- 状态变更和派生文件并行效果未运行
  **影响**：文件可晚于任务域
  **进一步探讨**：检查两面一致性

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 完成、返工和人工门如何选路？

**研究主题**：功能与机制、贡献与相对优势

#### 完整回答

返工分支按尝试次数增加，达到阈值会尝试在原记录打 blocked 标记并唤醒主管。标记写失败只记录日志，界面或 returned blocked 不必然代表可持久回读。正常完成若匹配人工门先唤醒主管，不自动投下一角色；无门且下游明确时才按链路投递。归档与异常也可能进入主管通知。这里的人工门是路由分支，不能将一次通知当作真人批准，也不能替代下游工具审批。用可弃样本分别构造正常下一步、需主管及多次返工三个场景，核对真实下游数量、原任务状态和主管接收。

#### 证据与依据

**依据 1 · 源码核查**：[lib/pipeline.js:595-637](https://github.com/not-big-dog/DSH-pipeline-kernel/blob/b9506a8ca5c847230db1bdc85c47c0091ab8871f/lib/pipeline.js#L595-L637)

返工阈值和人工门分支。

<details>
<summary>查看原文（43行）</summary>

```text
  if (rework && route && route !== 'fluke' && route !== 'archive') {
    const attempt = attemptOf(record.tags) + 1
    // B-12 修复：三振自动检查——rework 达阈值 → 打 blocked + 唤主管，不再继续投
    const strikeOut = def?.strikeOut ?? 3
    if (attempt >= strikeOut) {
      try {
        await domain.table('tasks').update(record.id, (cur) => ({
          ...cur,
          tags: cur.tags.includes('blocked') ? cur.tags : [...cur.tags, 'blocked'],
          updatedAt: Date.now(),
        }))
      } catch (err) {
        // P2-7：blocked 标签落库失败留日志
        ctx.logger?.warn?.('[pipeline-kernel] blocked 标签落库失败：' + String(err))
      }
      const wake = wakeSupervisor({
        ctx, domain, config, record, kind: 'exception',
        extra: `已达三振（attempt ${attempt}/${strikeOut}），已标 blocked——建议升级人工或换方向重设计`,
      })
      return { routed: 'blocked', attempt, strikeOut, wake }
    }
    const routed = await pushNext(routeRole, attempt, '·返工', 'rework')
    return { routed: 'auto', ...routed }
  }

  // 完成（非返工）
  if (!rework) {
    // 门控环节：目标角色有 gate → 主管人工确认
    if (gated) {
      const wake = wakeSupervisor({ ctx, domain, config, record, kind: 'gate' })
      return { routed: 'gate', wake }
    }
    // 有明确下一环 route → 自动投
    if (route && route !== 'archive' && route !== 'fluke') {
      const routed = await pushNext(routeRole, attemptOf(record.tags), '', 'done')
      return { routed: 'auto', ...routed }
    }
  }

  // 归档/例外 → 主管
  const kind = route === 'fluke' ? 'exception' : 'archive'
  const wake = wakeSupervisor({ ctx, domain, config, record, kind })
  return { routed: 'supervisor', wake }
```

</details>

#### 缺口

- 实际主管会话是否收通知未知
  **影响**：门控未等于批准
  **进一步探讨**：核查主管界面与处置记录

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 待路由任务如何避免重复后继？

**研究主题**：缺陷与关键质疑、新假设与验证、采用判断、效果与总成本

#### 完整回答

完成时保存待路由，异常时尽力保存错误并留待恢复。相同 routeKey 在创建锁内优先检查，已存在则返回旧后继；不同键的活跃链槽另外做查重。巡检会触发待处理恢复扫描，但并没有提供跨独立进程事务保证，任务创建和外部接收亦是不同结果。首次需配置角色和存储域；持续需核对事项与来源，故障后仍需人工确认是否已投递，实际资源与耗时未知。建议仅在可弃单链路先比较人工 issue 交接，并在完成写入后打断再恢复，核原任务、后继 ID、实际接收和批准各只发生预期次数。若出现双投、无状态但已经执行或无法回查，就停止自动路由并用原记录对账。

#### 证据与依据

**依据 1 · 源码核查**：[lib/pipeline.js:251-286](https://github.com/not-big-dog/DSH-pipeline-kernel/blob/b9506a8ca5c847230db1bdc85c47c0091ab8871f/lib/pipeline.js#L251-L286)

进程内锁保护键和活跃链槽。

<details>
<summary>查看原文（36行）</summary>

```text
export async function createTask({ domain, config, input }) {
  // 审查 §四-2 修复：B-7 的 scan+put 读改写整体串行化——并发双 push 同槽必有一方看到对方记录 → DUPLICATE_SLOT，
  // 不再依赖"scan 与 put 之间恰好无 await 交错"的单线程侥幸。
  return withLock(() => doCreateTask({ domain, config, input }))
}

/** createTask 临界区本体（锁内执行）。 */
async function doCreateTask({ domain, config, input }) {
  const { title, description = '', priority = 'normal', tags = [], source, routeKey = null } = input
  const role = targetRole(tags)
  if (role !== undefined && !isSafeRole(role)) {
    throw new KernelError('BAD_ROLE', `非法 target 角色名 "${role}"（仅允许字母数字_-，防路径穿越）`)
  }
  if (typeof title !== 'string' || title.length === 0 || title.length > 200) {
    throw new KernelError('BAD_INPUT', 'title 必填且 ≤200 字符')
  }
  if (description.length > 4000) {
    throw new KernelError('BAD_INPUT', 'description ≤4000 字符')
  }
  // 自动路由幂等：必须先于 B-7 查重执行。
  // 同一 routeKey 的第二次提交应返回既有后继，而不是被 B-7 误判为重复失败。
  // 该检查位于 withLock 临界区内，覆盖正常路由与并发 reconcile 的交错。
  if (routeKey) {
    const existed = [...domain.table('tasks').entries()].find(([, t]) => t.routeKey === routeKey)?.[1]
    if (existed) return existed
  }
  // B-7 查重：同链槽活跃任务已存在 → 拒绝（返工新 attempt 时旧任务已 done，不冲突）
  const chainTask = tagValue(tags, 'task:')
  if (chainTask && role) {
    for (const [, t] of domain.table('tasks').entries()) {
      if (t.status !== 'open' && t.status !== 'claimed') continue
      if (tagValue(t.tags, 'task:') !== chainTask) continue
      if (targetRole(t.tags) !== role) continue
      throw new KernelError(
        'DUPLICATE_SLOT',
        `链槽 ${chainTask}→${role} 已有活跃任务 ${t.id}（open/claimed），禁止重复投递（B-7 去重）`,
```

</details>

**依据 2 · 源码核查**：[lib/pipeline.js:471-500](https://github.com/not-big-dog/DSH-pipeline-kernel/blob/b9506a8ca5c847230db1bdc85c47c0091ab8871f/lib/pipeline.js#L471-L500)

区分路由失败与正常处理。

<details>
<summary>查看原文（30行）</summary>

```text
export async function autoRoute({ domain, config, ctx, record }) {
  let out
  try {
    out = await routeOnce({ domain, config, ctx, record })
  } catch (err) {
    const msg = String(err?.message ?? err)
    try {
      await domain.table('tasks').update(record.id, (cur) => ({
        ...cur,
        tags: cur.tags.includes('route:failed') ? cur.tags : [...cur.tags, 'route:failed'],
        routeError: msg,
        updatedAt: Date.now(),
      }))
    } catch (err2) {
      // P2-7：标签落库失败不再静默——留日志痕迹
      ctx.logger?.warn?.('[pipeline-kernel] route:failed 标签落库失败：' + String(err2))
    }
    const wake = wakeSupervisor({
      ctx, domain, config, record,
      kind: 'exception',
      extra: `自动路由失败：${msg}`,
    })
    return { routed: 'failed', error: msg, wake }
  }
  // 任何正常结局（auto/gate/supervisor/blocked/chain-mismatch）都视为已处理：清除 routing:pending
  try {
    await domain.table('tasks').update(record.id, (cur) =>
      cur.tags.includes('routing:pending')
        ? { ...cur, tags: cur.tags.filter((t) => t !== 'routing:pending'), updatedAt: Date.now() }
        : cur)
```

</details>

**依据 3 · 源码核查**：[lib/watchdog.js:30-49](https://github.com/not-big-dog/DSH-pipeline-kernel/blob/b9506a8ca5c847230db1bdc85c47c0091ab8871f/lib/watchdog.js#L30-L49)

巡检触发恢复扫描。

<details>
<summary>查看原文（20行）</summary>

```text
  let ticking = false
  const tick = async () => {
    if (ticking) return
    ticking = true
    try {
      const domain = await getDomain()
      const tasks = domain.table('tasks')
      const registry = domain.table('registry')
      const now = Date.now()
      // P1-1：僵尸任务自愈（done 无后继）+ P2-6：孤儿注册行清理（各自内部容错）
      try {
        await reconcileZombies({ domain, config, ctx })
      } catch (err) {
        ctx.logger?.warn?.('[pipeline-kernel] watchdog 僵尸自愈失败：' + String(err))
      }
      try {
        await cleanupRegistry({ domain, config })
      } catch (err) {
        ctx.logger?.warn?.('[pipeline-kernel] watchdog 孤儿注册清理失败：' + String(err))
      }
```

</details>

#### 缺口

- 真实故障恢复未运行
  **影响**：没有跨进程一致性证据
  **进一步探讨**：用有界任务模拟宿主重启

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

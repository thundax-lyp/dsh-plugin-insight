# DSH Studio

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c384cb6](https://github.com/marsken88/dsh-studio/tree/c384cb68e6cb11c69216416ba89d349a4f089795)

<!-- BEGIN META -->
[![GitHub ★ 41](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=41&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/marsken88/dsh-studio) [![npm 30d 47,773](https://img.shields.io/static/v1?label=npm+30d&message=47%2C773&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@marsken/dsh-studio) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@marsken/dsh-studio)
<!-- END META -->

> **功能**：用看板管理角色任务，按前置状态和负责人分发给会话。

> **亮点**：把在办量计入轮转份额，同时排除前置未完成的卡。[Q01](#research-q01)

> **主要限制**：投递方式不能证明结论回填，前置引用缺失也会阻塞。[Q02](#research-q02)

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
  - [Q01 · 前置任务和并发怎样影响派发？](#detail-section-11)
  - [Q02 · 进入队列能证明接单吗？](#detail-section-12)
  - [Q03 · 怎样验证排序带来的改善？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：多位专家合作且任务有前后顺序的团队。[Q01](#research-q01)

人工逐张转派需要反复核对谁有空。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 排队 | 过滤前置 | 缺失也等待 |
| 派单 | 交给会话 | 回填另验 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 宿主 | 必需 | 运行调度 | 无法派单 |
| 专家和模型 | 必需 | 处理任务 | 无执行者 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员分配负责人 | 查前置 |
| 派单 | 观察队列 | 核实收到 |
| 验收 | 查结论与产物 | 异常停派 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主资源 | 整理依赖 | 卡数相关 |
| 持续使用 | 模型请求 | 检查回填 | 用量未知 |
| 失败恢复 | 可能重做 | 核实会话 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 排序 | 轮转份额 | 完成速度 |
| 交接 | 要求回填 | 产物质量 |

> **思考**：投递方式不能证明结论回填，前置引用缺失也会阻塞。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把在办量计入轮转份额，同时排除前置未完成的卡。[Q01](#research-q01)

投递说明与任务正文分别进入会话。

<a id="detail-section-5"></a>

### 1.4 主要限制

投递方式不能证明结论回填，前置引用缺失也会阻塞。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先测试依赖与独立任务混排。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持上述流程，实际效果和投入尚待验证。

- 已检查：作者 README、包清单、源码路径 index.js、src/host/dispatcher.js、src/host/dispatch-order.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅对当前版本作静态分析。
- 下一步：按合格产物统计首单等待和总工时。

**分析版本**

- **仓库**：[marsken88/dsh-studio](https://github.com/marsken88/dsh-studio)
- **版本号**：0.25.6（[固定提交 c384cb6](https://github.com/marsken88/dsh-studio/tree/c384cb68e6cb11c69216416ba89d349a4f089795)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同时核对首单等待和回填情况或能识别无效调度。[Q03](#research-q03)

按合格产物统计首单等待和总工时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 104 | 18040 | — | — | 339089 |
| .js | source | 162 | 45164 | 37598 | 5792 | — |
| .mjs | source | 87 | 13352 | 10941 | 1761 | — |
| .mjs | test | 122 | 16548 | 14047 | 1310 | — |
| .cjs | source | 1 | 8 | 8 | 0 | — |
| .tsx | source | 42 | 6447 | 4803 | 1197 | — |
| .ts | source | 5 | 236 | 142 | 68 | — |
| .jsx | source | 5 | 668 | 519 | 100 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/marsken88/dsh-studio/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 52](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=52&color=737b86&logo=github)](https://github.com/marsken88/dsh-studio/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 51](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=51&color=737b86&logo=github)](https://github.com/marsken88/dsh-studio/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：如何把有关联的任务卡交给多位专家？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 前置任务和并发怎样影响派发？

**研究主题**：场景与需求、依赖、兼容与流程、贡献与相对优势、功能与机制

#### 完整回答

同一专家积压多张卡时，管理员可把依赖和负责人写在看板上。宿主注册工具并建立调度器。队列先跳过找不到前置或前置未完成的卡，再排除无人负责的卡，按负责人轮转，并把各自正在做的任务计入份额。分配的是卡数，耗时不同仍会造成等待。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:2541-2541](https://github.com/marsken88/dsh-studio/blob/c384cb68e6cb11c69216416ba89d349a4f089795/index.js#L2541-L2541)

注册工具。

```text
  const disposeTools = registerTools(ctx, store)
```

**依据 2 · 源码核查**：[index.js:2636-2636](https://github.com/marsken88/dsh-studio/blob/c384cb68e6cb11c69216416ba89d349a4f089795/index.js#L2636-L2636)

调度器。

```text
    dispatcher = new Dispatcher(dispatcherCtx, store)
```

**依据 3 · 源码核查**：[src/host/dispatcher.js:15-15](https://github.com/marsken88/dsh-studio/blob/c384cb68e6cb11c69216416ba89d349a4f089795/src/host/dispatcher.js#L15-L15)

引用计划函数。

```text
import { planDispatch } from './dispatch-order.js'
```

**依据 4 · 源码核查**：[src/host/dispatch-order.js:40-49](https://github.com/marsken88/dsh-studio/blob/c384cb68e6cb11c69216416ba89d349a4f089795/src/host/dispatch-order.js#L40-L49)

前置判断。

<details>
<summary>查看原文（10行）</summary>

```text
export function waitingFor(task, byId) {
  const deps = Array.isArray(task?.dependsOn) ? task.dependsOn : []
  if (deps.length === 0) return []
  const lookup = byId instanceof Map ? byId : new Map((Array.isArray(byId) ? byId : []).map(item => [String(item?.id ?? ''), item]))
  const waiting = []
  for (const id of deps) {
    const dep = lookup.get(String(id))
    if (dep === undefined || String(dep.status ?? '') !== 'done') waiting.push(String(id))
  }
  return waiting
```

</details>

**依据 5 · 源码核查**：[src/host/dispatch-order.js:145-156](https://github.com/marsken88/dsh-studio/blob/c384cb68e6cb11c69216416ba89d349a4f089795/src/host/dispatch-order.js#L145-L156)

过滤等待项。

<details>
<summary>查看原文（12行）</summary>

```text
export function dispatchQueue(holder, tasks) {
  const byId = new Map((Array.isArray(tasks) ? tasks : []).map(item => [String(item?.id ?? ''), item]))
  const ready = []
  for (const task of orderedTasks(tasks)) {
    const waiting = waitingFor(task, byId)
    if (waiting.length > 0) {
      noteWaiting(holder, task, waiting)
      continue
    }
    ready.push(task)
  }
  return ready
```

</details>

**依据 6 · 源码核查**：[src/host/dispatch-order.js:85-99](https://github.com/marsken88/dsh-studio/blob/c384cb68e6cb11c69216416ba89d349a4f089795/src/host/dispatch-order.js#L85-L99)

轮转。

<details>
<summary>查看原文（15行）</summary>

```text
  const rest = order.filter(agent => agent !== '')
  const tail = order.filter(agent => agent === '')
  const out = []
  for (let round = 0; ; round += 1) {
    let pushed = false
    for (const agent of [...rest, ...tail]) {
      const bucket = groups.get(agent)
      if (bucket.length > round) {
        out.push(bucket[round])
        pushed = true
      }
    }
    if (!pushed) break
  }
  return out
```

</details>

**依据 7 · 源码核查**：[src/host/dispatch-order.js:111-137](https://github.com/marsken88/dsh-studio/blob/c384cb68e6cb11c69216416ba89d349a4f089795/src/host/dispatch-order.js#L111-L137)

份额计算。

<details>
<summary>查看原文（27行）</summary>

```text
    return String(owner?.expert?.id ?? owner?.team?.id ?? '')
  }
  const queue = dispatchQueue(holder, tasks).filter(task => agentOf(task) !== '')
  const live = new Map()
  for (const info of running?.values?.() ?? []) {
    const id = String(info?.expert ?? '')
    if (id !== '') live.set(id, (live.get(id) ?? 0) + 1)
  }
  const people = new Set([...queue.map(agentOf), ...live.keys()].filter(id => id !== ''))
  const share = agentShare(limit, people.size)
  const budget = new Map()
  const out = []
  for (const task of balanceByAgent(queue, agentOf)) {
    const agent = agentOf(task)
    const used = (budget.get(agent) ?? 0) + (live.get(agent) ?? 0)
    if (used >= share) continue
    budget.set(agent, (budget.get(agent) ?? 0) + 1)
    out.push(task)
  }
  return out
}

/** 每位专家这一轮最多同时在跑几张：并发槽位按「有活的专家数」均分，至少 1 张。 */
export function agentShare(limit, agentCount) {
  const slots = Math.max(1, Math.trunc(Number(limit) || 1))
  const people = Math.max(1, Math.trunc(Number(agentCount) || 1))
  return Math.max(1, Math.ceil(slots / people))
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 进入队列能证明接单吗？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

调度器在交付前尝试压缩会话，失败仍可能继续。它先注入要求记录结论和更新卡片的说明，再把任务正文作为后续消息送入会话，返回的是投递方式。看板上应另查结论、状态和实际产物。缺失的前置卡需要人工修复引用，等待日志一次仅列前几个编号。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/dispatcher.js:1724-1742](https://github.com/marsken88/dsh-studio/blob/c384cb68e6cb11c69216416ba89d349a4f089795/src/host/dispatcher.js#L1724-L1742)

两段投递与返回。

<details>
<summary>查看原文（19行）</summary>

```text
  async deliver(agent, sessionId, text) {
    const stamp = Date.now()
    /* 开新一轮前先过上下文闸门：resume 回来的老会话可能一进来就已经 90%+。 */
    await compactTight(dispatcherDeps(this), agent, undefined).catch(() => {})
    agent.inject({
      id: `studio:${sessionId}:${stamp}:frame`,
      role: 'user',
      content: [{ type: 'text', text: '【需求&任务工作空间派单】下面是看板发来的工作指令。完成后必须调用 studio_task_comment 记录结论，并调用 studio_task_update 把卡片推进到下一列。' }],
      source: { kind: 'user' },
    })
    agent.followup({
      id: `studio:${sessionId}:${stamp}:body`,
      role: 'user',
      content: [{ type: 'text', text }],
      source: { kind: 'user' },
    })
    this.deliveryVia = 'followup'
    return 'followup'
  }
```

</details>

**依据 2 · 源码核查**：[src/host/dispatch-order.js:45-56](https://github.com/marsken88/dsh-studio/blob/c384cb68e6cb11c69216416ba89d349a4f089795/src/host/dispatch-order.js#L45-L56)

缺失和日志范围。

<details>
<summary>查看原文（12行）</summary>

```text
  for (const id of deps) {
    const dep = lookup.get(String(id))
    if (dep === undefined || String(dep.status ?? '') !== 'done') waiting.push(String(id))
  }
  return waiting
}

/** 给人看的一句话（写进派单日志，说明为什么这一轮没派它）。 */
export function waitingNote(task, waiting) {
  if (waiting.length === 0) return ''
  const name = task?.code || task?.id || '卡'
  return `${name} 等前置卡完成：${waiting.slice(0, 3).join('、')}`
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样验证排序带来的改善？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用两位专家、一个前置关系和一张独立卡试排，核对每位首次收到任务的时间以及最终产物。与手工逐张转交比较等待时间、模型调用和漏回填数。若只改善分配顺序却增加返工，暂停自动派单，逐一确认活跃会话后改为人工交接。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/dispatch-order.js:119-130](https://github.com/marsken88/dsh-studio/blob/c384cb68e6cb11c69216416ba89d349a4f089795/src/host/dispatch-order.js#L119-L130)

在办计入。

<details>
<summary>查看原文（12行）</summary>

```text
  const people = new Set([...queue.map(agentOf), ...live.keys()].filter(id => id !== ''))
  const share = agentShare(limit, people.size)
  const budget = new Map()
  const out = []
  for (const task of balanceByAgent(queue, agentOf)) {
    const agent = agentOf(task)
    const used = (budget.get(agent) ?? 0) + (live.get(agent) ?? 0)
    if (used >= share) continue
    budget.set(agent, (budget.get(agent) ?? 0) + 1)
    out.push(task)
  }
  return out
```

</details>

**依据 2 · 源码核查**：[src/host/dispatcher.js:1731-1741](https://github.com/marsken88/dsh-studio/blob/c384cb68e6cb11c69216416ba89d349a4f089795/src/host/dispatcher.js#L1731-L1741)

回填依赖后续动作。

<details>
<summary>查看原文（11行）</summary>

```text
      content: [{ type: 'text', text: '【需求&任务工作空间派单】下面是看板发来的工作指令。完成后必须调用 studio_task_comment 记录结论，并调用 studio_task_update 把卡片推进到下一列。' }],
      source: { kind: 'user' },
    })
    agent.followup({
      id: `studio:${sessionId}:${stamp}:body`,
      role: 'user',
      content: [{ type: 'text', text }],
      source: { kind: 'user' },
    })
    this.deliveryVia = 'followup'
    return 'followup'
```

</details>

#### 缺口

- 没有真实任务耗时。
  **影响**：无法推断吞吐改善。
  **进一步探讨**：按合格产物统计首单等待和总工时。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

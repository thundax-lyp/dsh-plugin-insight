# DSH UI Usage Billing

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[440edd1](https://github.com/kenz1117/dsh-ui-usage-billing/tree/440edd16acb3c7d62b57f6062c06ac58bd4f1348)

<!-- BEGIN META -->
[![GitHub ★ 110](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=110&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/kenz1117/dsh-ui-usage-billing) [![npm 30d 15,568](https://img.shields.io/static/v1?label=npm+30d&message=15%2C568&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing)
<!-- END META -->

> **功能**：聚合 DSH 会话用量和估算费用，并可按低谷时段提交用户显式入队的任务。

> **亮点**：相对单独查日志和价表，插件集中展示模型用量及估算成本。新版队列增加来源会话续跑与新建会话的降级条件。见 [Q01](#research-q01) 与 [Q02](#research-q02)。

> **主要限制**：估算与实际收款之间存在口径差。队列对到期、租约中断以及已提交任务保持可核对状态；人工重提仍需先确认原会话。见 [Q01](#research-q01) 与 [Q03](#research-q03)。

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
  - [Q01 · 模型用量和费率怎样折成费用，何时只能用估算对账？](#detail-section-11)
  - [Q02 · 低谷任务怎样领取、续跑以及处理中断？](#detail-section-12)
  - [Q03 · 先只读试用后，哪些成本和退出条件还由用户承担？](#detail-section-13)
  - [Q04 · 操作号能否让网络中断后的入队结果更容易核对？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：定期按模型和日期对账的人可从日志聚合结果抽查用量，并按来源寻找不一致。见 [Q01](#research-q01)。

直接读宿主会话日志和供应商实际账单，以独立价表核对估算，按需手工在官方低谷时段发起会话。此前固定版本 7780c5462fb7ce4822cd0bfa6d422f50e0c6215b 已有账单聚合、快照与可选队列。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 仪表盘 | 聚合用量与费用估算 | 需核对真实账单 |
| 任务队列 | 用户显式提交后等待调度 | 依赖会话控制和授权，未运行验收 |
| 模型工具 | 主动查聚合值 | 默认关闭 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 会话持久化 | 聚合需要 | 原始用量事件 | 只核对已有快照并确认时间 |
| 宿主会话控制 | 队列需要 | 任务提交和结果 | 保持队列关闭 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 构建隔离 profile 和合成会话 | 记录已知 token 与模型 |
| 核对 | 对照同日、同模型数据和费率 | 区分实时结果和缓存结果 |
| 退出 | 停用和撤销待处理任务 | 已入宿主的任务去原会话核对 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 初次 | 宿主运行和本地账本 | 准备合成日志与已知价表 | 时间未测 |
| 持续 | 来源和定价请求 | 复核动态价格 | 实际费用未知 |
| 恢复 | 队列及会话记录 | 回读宿主结果 | 无法用停止面板代替结果核对 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 按模型用量 | 可定位累加逻辑 | 真实日志与价格偏差 |
| 低谷调度 | 有领取和降级代码 | 排队完成率、幂等及费用变化 |

> **思考**：估算与实际收款之间存在口径差。队列对到期、租约中断以及已提交任务保持可核对状态；人工重提仍需先确认原会话。见 [Q01](#research-q01) 与 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：相对单独查日志和价表，插件集中展示模型用量及估算成本。新版队列增加来源会话续跑与新建会话的降级条件。见 [Q01](#research-q01) 与 [Q02](#research-q02)。

聚合和队列职责分离，可按宿主能力启用队列。快照回落及租约的进一步验证见 [Q01](#research-q01) 与 [Q02](#research-q02)。

<a id="detail-section-5"></a>

### 1.4 主要限制

估算与实际收款之间存在口径差。队列对到期、租约中断以及已提交任务保持可核对状态；人工重提仍需先确认原会话。见 [Q01](#research-q01) 与 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

需要定期按日和模型核对 DSH 用量的个人用户，可以在隔离 profile 只查看一组合成会话的估算。相对手工读持久日志和价表，面板集中展示归属、计价和快照回退，但价格缺失或历史快照需要单独确认。若来源或费率与原始记录对不上，就停用面板并回到原会话日志和供应商实际账单；已有队列任务则先独立核对宿主会话结果。 见 [Q03](#research-q03)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持用量估算入口和队列的有条件接线。没有运行宿主、模型调用或计费验证。

- 已检查：作者 README、包清单、源码路径 package.json、src/aggregate.ts、src/index.ts、README.md、src/task-queue.ts、src/routes/task-queue.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码抽读对账、隐私和队列接线，未测所有适配器、外部费率或宿主事件。
- 下一步：隔离环境比较人工已知的合成使用量和面板结果，分别识别带价格、没有价格以及快照陈旧。队列只使用惰性模拟会话核对异常中断和手工重提。

**分析版本**

- **仓库**：[kenz1117/dsh-ui-usage-billing](https://github.com/kenz1117/dsh-ui-usage-billing)
- **版本号**：1.8.14（[固定提交 440edd1](https://github.com/kenz1117/dsh-ui-usage-billing/tree/440edd16acb3c7d62b57f6062c06ac58bd4f1348)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可为队列提交回执增加独立的用户操作号与宿主回执对照，比较中断后的人工核对正确率。若同一操作仍可形成多个任务，或阻止有意提交两项相同任务，则否证。见 [Q04](#research-q04)。

隔离环境比较人工已知的合成使用量和面板结果，分别识别带价格、没有价格以及快照陈旧。队列只使用惰性模拟会话核对异常中断和手工重提。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 18 | 4914 | — | — | 118436 |
| .js | source | 3 | 13015 | 11223 | 1968 | — |
| .ts | source | 91 | 21991 | 15255 | 5652 | — |
| .mjs | source | 5 | 1216 | 843 | 299 | — |
| .tsx | source | 16 | 8892 | 7563 | 1184 | — |
| .ts | test | 70 | 13469 | 10737 | 1666 | — |
| .tsx | test | 44 | 7446 | 5957 | 853 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/kenz1117/dsh-ui-usage-billing/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：新版 Usage Billing 如何用本地用量证据帮助核对估算账单，加入会话续跑后建议停在哪个试用边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 模型用量和费率怎样折成费用，何时只能用估算对账？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

此前固定版已经按会话事件归属模型并支持价表估算与快照回退。新版本依旧将合成事件的 token 分项先折入用量，再以实际调用时刻和计价条件累加成本；已计价项目、订阅路径、未核实渠道不能直接按展示的单价推断实收。路由接入聚合器、持久快照与最近成功的内存文档，新面板布局也共用这些口径。核对异常账单应先验证数据来源和快照时间，再对真实供应商账单。

#### 证据与依据

**依据 1 · 源码核查**：[src/aggregate.ts:327-357](https://github.com/kenz1117/dsh-ui-usage-billing/blob/440edd16acb3c7d62b57f6062c06ac58bd4f1348/src/aggregate.ts#L327-L357)

归集 token 时分别处理确定成本、渠道和价表。

<details>
<summary>查看原文（31行）</summary>

```text
export function foldUsage(acc: ModelUsage, usage: TokenUsage, key: string, subscription: boolean, timeMs: number, official = false, pricedCost?: number, unverifiedChannel = false): void {
  const cacheHit = usage.cacheReadTokens ?? 0
  const cacheWrite = usage.cacheWriteTokens ?? 0
  const cacheMiss = usage.inputTokens + cacheWrite
  acc.calls += 1
  acc.input += usage.inputTokens + cacheHit + cacheWrite
  acc.output += usage.outputTokens
  acc.reasoning += usage.reasoningTokens ?? 0
  acc.cacheHit += cacheHit
  acc.cacheMiss += cacheMiss
  // 显式缓存写入是 cacheMiss 的子集，仅部分厂商单独报告；无该维度的调用不写字段。
  if (cacheWrite > 0) acc.cacheWrite = (acc.cacheWrite ?? 0) + cacheWrite
  // 官方/三方分桶：官方直连调用数与其费用分别累加；三方=总量-官方。
  if (official) acc.officialCalls += 1
  // 订阅套餐不计费；未定价的模型（目录与 models.dev 补充条目都没有）记 0。
  // 费用按本次调用增量累加（计价是线性的）：同一桶内混入订阅/未知调用时，
  // 后面免费调用不再把整个桶的 cost 覆盖成 0。时段按本次调用的实际时刻精确判定。
  if (pricedCost !== undefined) {
    acc.cost += pricedCost
    if (official) acc.officialCost += pricedCost
    return
  }
  if (!subscription && !unverifiedChannel && isPriced(key)) {
    const thisCost = computeCostAt(modelOf(key), {
      input: cacheHit + cacheMiss,
      cacheHit,
      cacheMiss,
      cacheWrite,
      output: usage.outputTokens,
    }, timeMs)
    acc.cost += thisCost
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1410-1422](https://github.com/kenz1117/dsh-ui-usage-billing/blob/440edd16acb3c7d62b57f6062c06ac58bd4f1348/src/index.ts#L1410-L1422)

挂载响应并接入两类快照。

<details>
<summary>查看原文（13行）</summary>

```text
  registerUsageStatsRoute(ctx, {
    trustedHosts,
    aggregator,
    config,
    candidates,
    persistSnapshot,
    readSnapshot,
    packageVersion: PACKAGE_VERSION,
    responseBudgetMs: RESPONSE_BUDGET_MS,
    // 超预算时的第一回落：内存里最近一次**已完成**的聚合文档（比落盘快照新——
    // 落盘受 5 分钟节流约束，内存文档只落后一个聚合周期）。
    lastDoc: () => aggregator.lastDocOf() as unknown as Record<string, unknown> | undefined,
  })
```

</details>

**依据 3 · 作者声明**：[README.md:60-86](https://github.com/kenz1117/dsh-ui-usage-billing/blob/440edd16acb3c7d62b57f6062c06ac58bd4f1348/README.md#L60-L86)

作者列出新版统一区段、分时和队列。

<details>
<summary>查看原文（27行）</summary>

```text
## 📊 仪表盘

### 侧栏与即时反馈

- **触发卡**：今日 / 本周 / 本月主数字、近 7 天趋势与当日水位；支持完整卡片、紧凑图标、完全隐藏，悬停可看速览。速览中的按量模型与订阅模型跟随触发卡的统计范围，默认看今天（此前固定看本月）。按量模型按仪表盘显示的费用排名，包含自定义单价；订阅模型按调用数排名。多个通道或部分用量来源不明时，卡片不推测余额。若只能确认一个订阅通道，会显示该通道的额度，并标注仍有用量来源不明。
- **与其它插件共存**：侧栏底部入口被多个插件同时占用时，触发卡自动收成 36×36 图标钮（不占满整行、不挤走邻居），悬停仍出速览、点击照常打开仪表盘；邻居卸载后自动还原成完整卡片。
- **费用条与提醒**：常驻本轮 / 会话费用，按当前模型显示峰谷和订阅额度预警；切档与会话完成可发系统通知。
- **快捷键**：宿主「设置 → 快捷键」可绑定「打开用量计费仪表盘」，默认 `⌘⇧D`（Windows / Linux `Ctrl+Shift+D`），可改绑或清空；侧栏隐藏后也能一键打开面板。

![侧边栏触发卡：今日消耗金额、涨跌徽章与迷你趋势](screenshots/sidebar.png)

### 八个分区，共享统一口径

概览 / 队列 / 账单 / 用量 / 趋势 / 智能体 / 费率 / 设置。Hero 与 KPI 支持今天、近 7 天、本周、本月、累计和自定义日期；趋势、热力图、预算、费率与全文搜索设置都使用同一份真实账本。

![概览：按所选范围显示的 Hero、本年 / 今日 / 本月预计、KPI 与用量热力图](screenshots/overview.png)

<details>
<summary><strong>队列、智能体与设置细节</strong></summary>

- **队列**：显示峰谷倒计时和待执行 / 执行中 / 需核对 / 已完成任务；JSON 单批最多 50 条，任一无效则整批不写入。文件锁与租约避免同一 `DSH_HOME` 多实例重复提交。开启设置里的「任务在来源会话继续」后，从会话入队的任务到点优先在该会话内续跑（保留上下文与工作区分组），卡片上会**事前**显示「计划在会话 X 继续」并可一键跳转；来源会话已删除 / 正在使用 / 已归档时回退为新建会话，卡片注明原因。新建的会话落在其所属工作区下，不再是侧栏里没有分组的孤立会话。
- **智能体**：按委派关系还原父对话 → 子智能体树，每行同时给出自身费用与包含全部后代的链合计。
- **设置**：全文搜索、全局与按模型预算、峰谷提醒、自定义单价、原生设置页和插件信息卡；侧栏隐藏后可从宿主设置恢复。

</details>

### 独立峰谷时段
```

</details>

#### 缺口

- 没有同版供应商账单样本
  **影响**：无法确认估价偏差范围
  **进一步探讨**：用合成日志对照明确费率，再以授权账单核对

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 低谷任务怎样领取、续跑以及处理中断？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

旧版队列已经有写入与时段调度。本轮源码将同一队列项以拥有者和租约领取，在可能开启的来源会话续跑与创建新会话间选择；续跑沿用现有模型，新建路径重新确认候选并通过宿主选择模型。提交前再次确认处于低谷且租约仍允许请求，随后只接收相应请求回执。停机造成已提交结果不确定时，等待租约超时标成失败待核对，需回原会话核对，不按队列异常判断模型未执行。

#### 证据与依据

**依据 1 · 源码核查**：[src/task-queue.ts:349-373](https://github.com/kenz1117/dsh-ui-usage-billing/blob/440edd16acb3c7d62b57f6062c06ac58bd4f1348/src/task-queue.ts#L349-L373)

领取、恢复和不确定终态。

<details>
<summary>查看原文（25行）</summary>

```text
  private async claimNext(): Promise<StoredTask | undefined> {
    let claimed: StoredTask | undefined
    await this.update(tasks => {
      const task = tasks.find(candidate => candidate.status === 'queued')
      if (task === undefined) return
      const next: StoredTask = {
        ...task, status: 'starting', owner: this.ownerId,
        leaseUntil: this.now() + LEASE_MS, startedAt: this.now(), error: undefined,
      }
      claimed = next
      tasks[tasks.indexOf(task)] = next
    })
    return claimed
  }

  private async recoverExpired(): Promise<void> {
    await this.update(tasks => {
      for (let i = 0; i < tasks.length; i += 1) {
        const task = tasks[i]!
        if ((task.status !== 'starting' && task.status !== 'running') || (task.leaseUntil ?? 0) > this.now()) continue
        tasks[i] = {
          ...task, status: 'failed', finishedAt: this.now(), owner: undefined, leaseUntil: undefined,
          error: 'execution result is unconfirmed after the queue owner stopped; review the Session before retrying',
        }
      }
```

</details>

**依据 2 · 源码核查**：[src/task-queue.ts:399-446](https://github.com/kenz1117/dsh-ui-usage-billing/blob/440edd16acb3c7d62b57f6062c06ac58bd4f1348/src/task-queue.ts#L399-L446)

新版续跑、新建降级、提交时再次核对限时、匹配结果。

<details>
<summary>查看原文（48行）</summary>

```text
      // issue #118：先问来源会话能不能续跑。不能就降级为新建会话，并把原因写进
      // 任务（卡片上看得见为什么没有回到原会话）。
      const reuse = await this.resolveSourceSession(claimed, controller)
      let sessionId: SessionId
      if (reuse.ok) {
        sessionId = reuse.sessionId as SessionId
      } else {
        if (reuse.reason !== undefined) {
          if (!await this.patch(claimed.id, { fallbackReason: reuse.reason })) return
        }
        // 任务模型的执行期复检只对「我们自己建会话并选模型」的路径有意义：复用
        // 路径沿用来源会话当前模型，不由我们决定。
        // Enqueue-time validation is not enough: a queued route/model can be
        // removed or reconfigured before the next off-peak window.
        const { models: availableModels } = await this.modelOptions(controller, true)
        if (!availableModels.some(model => model.provider === claimed.provider && model.id === claimed.model)) {
          throw new TaskQueueError('the selected official DeepSeek model is no longer available', 409)
        }
        sessionId = (await this.createGroupedSession(controller, claimed.cwd)).sessionId
      }
      // create()/selectModel() can outlive our lease. A recovered task belongs
      // to recovery now; the old owner must not continue on to Prompt.
      // 复用成功时清掉上一次尝试留下的降级原因。
      const sessionPatch: { sessionId?: string | undefined; fallbackReason?: string | undefined } = { sessionId }
      if (reuse.ok) sessionPatch.fallbackReason = undefined
      if (!await this.patch(claimed.id, sessionPatch)) return
      if (!reuse.ok) {
        // 只有新建会话才切模型：复用路径不动来源会话的模型——selectModel 会改用户
        // 的全局默认模型，还在用户自己的会话日志里留下 model/selection 事件。
        await controller.selectModel({ sessionId, provider: claimed.provider, model: claimed.model })
      }
      if (tierAt(this.now()) !== 'offPeak') {
        await this.requeue(claimed.id)
        return
      }
      // Fence and renew immediately before admission. After this call begins we
      // never cancel/replay the turn, even if the lease is subsequently lost.
      if (!await this.patch(claimed.id, { leaseUntil: this.now() + LEASE_MS })) return
      const frames = controller.follow({ address: { kind: 'session', sessionId } }, this.taskAbort.signal)
      const requestId = this.createId() as SessionPromptRequest['requestId']
      await controller.prompt({
        requestId, sessionId, mode: 'queue', content: [{ type: 'text', text: claimed.prompt }],
        // The host requires a signal, but queue shutdown must not cancel an
        // admitted Prompt. This controller is deliberately never aborted.
      }, new AbortController().signal)
      await this.patch(claimed.id, { status: 'running', leaseUntil: this.now() + LEASE_MS })
      const outcome = await this.watch(frames, String(requestId))
      if (outcome !== undefined) await this.finish(claimed.id, outcome.status, outcome.error)
```

</details>

#### 缺口

- 未并发运行两个同配置宿主
  **影响**：不能承诺恰好一次与无孤儿会话
  **进一步探讨**：以模拟宿主比较中断前后宿主接纳数和列表状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 先只读试用后，哪些成本和退出条件还由用户承担？

**研究主题**：采用判断、依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

只读对账需要宿主用量事件，算实际支出仍需核对官方账单和费率来源。队列通过可选服务探测，缺宿主控制能力不阻塞价表，写入口另有来源检查。启用任务后出现不确定结果要到宿主回读，停用调度器也不能据此取消已接纳对话。持久日志、队列 Prompt 和余额凭据涉及不同状态和权限，故试用应使用隔离环境和合成数据，把队列保持无任务；退出前手工核对任何历史任务。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:937-989](https://github.com/kenz1117/dsh-ui-usage-billing/blob/440edd16acb3c7d62b57f6062c06ac58bd4f1348/src/index.ts#L937-L989)

实际能力探测、队列注册和停止。

<details>
<summary>查看原文（53行）</summary>

```text
  // 低谷任务队列（issue #106，新宿主能力预览）：sessionController 是可选能力，
  // 一律 ctx.get 特性探测，不进 inject——老宿主照常启动，面板明确显示不可用。
  // 文件锁 + owner lease 防止同一 DSH_HOME 的多个实例重复提交同一任务。
  const taskQueue = new TaskQueueEngine({
    filePath: config.taskQueuePath ?? join(dshHome, '.dsh-usage-task-queue.json'),
    getController: () => {
      try {
        return ctx.get('sessionController') as TaskQueueControllerFace | undefined
      } catch {
        return undefined
      }
    },
    getWorkspaces: () => {
      try {
        const registry = ctx.get('workspaceRegistry') as {
          list?: () => readonly { path: string; title: string }[]
        } | undefined
        return (registry?.list?.() ?? [])
          .filter(workspace => typeof workspace.path === 'string' && workspace.path !== '')
          .map(workspace => ({ path: workspace.path, title: workspace.title || workspace.path }))
      } catch {
        return []
      }
    },
    // issue #118：工作区上下文（可选能力，同为 ctx.get 探测，不进 inject）。它给
    // 两件事：新建会话时按工作区归组（宿主只认「account slot + canonical cwd
    // 严格相等」，所以这里也必须严格相等），以及来源会话的归档判定。
    getWorkspaceContext: () => {
      try {
        const registry = ctx.get('workspaceRegistry') as {
          archivedSessionIds?: readonly string[]
          list?: () => readonly { id?: unknown; path?: string }[]
        } | undefined
        if (registry === undefined) return undefined
        const byPath = new Map<string, string>()
        for (const workspace of registry.list?.() ?? []) {
          if (typeof workspace.path === 'string' && workspace.path !== '' && typeof workspace.id === 'string') {
            byPath.set(workspace.path, workspace.id)
          }
        }
        const archivedSessionIds = registry.archivedSessionIds ?? []
        return {
          archivedSessionIds,
          workspaceIdOfPath: (path: string) => byPath.get(path),
        }
      } catch {
        return undefined
      }
    },
  })
  registerTaskQueueRoute(ctx, { trustedHosts, engine: taskQueue })
  taskQueue.start()
  ctx.effect(() => () => { taskQueue.stop() }, 'usage-billing: task queue scheduler')
```

</details>

**依据 2 · 源码核查**：[src/routes/task-queue.ts:23-50](https://github.com/kenz1117/dsh-ui-usage-billing/blob/440edd16acb3c7d62b57f6062c06ac58bd4f1348/src/routes/task-queue.ts#L23-L50)

读写共享接口与来源边界。

<details>
<summary>查看原文（28行）</summary>

```text
export function registerTaskQueueRoute(ctx: Context, deps: TaskQueueRouteDeps): void {
  ctx.effect(() => ctx.webServer.register({
    kind: 'exact',
    path: '/api/billing/task-queue',
    ...ANONYMOUS_ROUTE_AUTH,
    handler: async (req: IncomingMessage, res: ServerResponse) => {
      if (!guardLoopback(req, res, deps.trustedHosts)) return
      if (req.method !== 'GET' && req.method !== 'POST') {
        send(res, 405, { error: 'method not allowed' })
        return
      }
      if (req.method === 'POST') {
        if (!isLoopbackOrigin(req.headers.origin, deps.trustedHosts)) {
          send(res, 403, { error: 'forbidden: loopback only' })
          return
        }
        if (!(req.headers['content-type'] ?? '').toLowerCase().includes('application/json')) {
          send(res, 415, { error: 'unsupported content-type' })
          return
        }
      }
      try {
        if (req.method === 'GET') {
          const refresh = new URL(req.url ?? '', 'http://127.0.0.1').searchParams.get('refresh') === '1'
          send(res, 200, await deps.engine.snapshot(refresh))
          return
        }
        const chunks: Buffer[] = []
```

</details>

**依据 3 · 作者声明**：[README.md:264-277](https://github.com/kenz1117/dsh-ui-usage-billing/blob/440edd16acb3c7d62b57f6062c06ac58bd4f1348/README.md#L264-L277)

作者记录持久位置和 Prompt 数据。

<details>
<summary>查看原文（14行）</summary>

```text
## ⚙️ 配置

| 字段                      | 默认                                   | 说明                                                                                                           |
| ----------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `statsPath`             | 未设置                                  | 回退统计文件 `.dsh-usage-stats.json` 的绝对路径（`sessionPersistence` 不可用时生效）                                            |
| `ledgerPath`            | `<harness home>/.dsh-usage-ledger.json` | 独立持久用量账本的绝对路径；只保存折叠后的统计（不保存消息正文或会话标题），永久删除会话不会删除已记录的费用与 token。**默认根跟随宿主 harness home**（`DSH_HOME` 环境变量优先，回退 `~/.dsh`），自定义 `DSH_HOME` 的多套隔离环境互不污染（issue #52）                           |
| `taskQueuePath`         | `<harness home>/.dsh-usage-task-queue.json` | 低谷任务队列的绝对路径；包含用户显式提交的 Prompt、工作区、模型与执行状态，原子写入且权限为 0600，备份为 `.bak`。多套 `DSH_HOME` 的队列互不共享 |
| `balanceApiKeyEnv`      | `DEEPSEEK_API_KEY`                   | DeepSeek 余额查询的凭据引用；仅在 llm-pi-ai 未配置 deepseek 的 `apiKeyEnv` 时兜底使用                                             |
| `subscriptionProviders` | 内置订阅通道清单（含 `tencent-token-plan`） | 订阅制（coding / token 套餐）provider id 列表，照常统计 token、费用记 0；与订阅卡识别口径对齐。**注意是「替换」默认清单，不是追加**——自定义时要把默认项一并写全，否则被移出的订阅通道会被拉回按量计费 |
| `routeAliases`          | 未设置                                  | 历史路由别名（旧 provider 路由名 → 当前路由名）：改名/删除过的路由，其历史用量原落「未知路由」桶且订阅/官方判定失效；配置后按目标路由归位。例：`{ "deepseek-official": "tencent", "tencent-cloud": "tencent" }` |
| `modelKeyAliases`       | 未设置                                  | 用户自定义模型别名（真实日志 model id → 计费目录键，值须为 `MODEL_CATALOG` 既有 key）：目录外新模型无需等发版，配一条别名即完成识别与计价。例：`{ "hy4-preview": "hunyuan" }` |
| `monthlyBudget`         | 未设置                                  | 月度预算默认金额（人民币元）；随 usage-stats 下发，作为仪表盘预算条的初始金额（用户在界面上的设置优先并本地持久化）                                             |
| `lowBalanceThreshold`   | `50`                                 | 余额不足告警阈值（人民币元）；随 usage-stats 下发，任一厂商余额折算人民币低于此值时每天提醒一次                                                       |
| `subscriptionPlans`     | 自动识别                                 | 订阅额度适配器白名单（`{ provider, baseUrl?, region? }`）；缺省时自动从 `llm-pi-ai` 设置识别所有订阅类 provider（有额度 API 的查额度，无 API 的仅标识） |
```

</details>

#### 缺口

- 未运行代理环境及外部端点
  **影响**：不能把配置约束当部署验收
  **进一步探讨**：仅以隔离 profile 验证入队关闭、用量读取和退出

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 操作号能否让网络中断后的入队结果更容易核对？

**研究主题**：新假设与验证

#### 完整回答

此前留下的入队幂等假设仍影响恢复。需要比较两次含相同文字但意图不同的操作，与失去回执后对同次操作的重试。可对照客户端操作号、队列项和宿主会话回执分别比较误重提和合法重复提交。若无法区分这两类重复，或结果未降低核对错误，则拒绝采用。

#### 证据与依据

**依据 1 · 源码核查**：[src/task-queue.ts:219-244](https://github.com/kenz1117/dsh-ui-usage-billing/blob/440edd16acb3c7d62b57f6062c06ac58bd4f1348/src/task-queue.ts#L219-L244)

队列接纳与每项校验是操作号假设的对照路径。

<details>
<summary>查看原文（26行）</summary>

```text
    await this.enqueueMany([input])
  }

  /** Validate the whole batch before one locked append: no partially admitted import. */
  async enqueueMany(inputs: readonly TaskQueueInput[]): Promise<void> {
    const controller = usableController(this.options.getController())
    if (controller === undefined) throw new TaskQueueError('this host does not provide Session task control', 409)
    if (!Array.isArray(inputs) || inputs.length === 0) throw new TaskQueueError('at least one task is required')
    if (inputs.length > MAX_QUEUED) throw new TaskQueueError('too many active queue items', 409)
    const workspaces = this.options.getWorkspaces()
    const { models } = await this.modelOptions(controller, true)
    const validated = inputs.map((input, index) => {
      try {
        if (input === null || typeof input !== 'object' || Array.isArray(input)) {
          throw new TaskQueueError('task must be a JSON object')
        }
        const { prompt, cwd, provider, model } = input
        if (typeof prompt !== 'string' || prompt.trim() === '') throw new TaskQueueError('prompt is required')
        if (prompt.length > MAX_PROMPT_LENGTH) throw new TaskQueueError('prompt is too long')
        if (typeof cwd !== 'string' || !isAbsolute(cwd)) throw new TaskQueueError('a valid workspace is required')
        if (!workspaces.some(workspace => workspace.path === cwd)) {
          throw new TaskQueueError('workspace is no longer available', 409)
        }
        if (typeof provider !== 'string' || typeof model !== 'string') throw new TaskQueueError('model is required')
        if (!models.some(candidate => candidate.provider === provider && candidate.id === model)) {
          throw new TaskQueueError('select an available DeepSeek time-of-day model', 409)
```

</details>

**依据 2 · 源码核查**：[src/task-queue.ts:434-446](https://github.com/kenz1117/dsh-ui-usage-billing/blob/440edd16acb3c7d62b57f6062c06ac58bd4f1348/src/task-queue.ts#L434-L446)

实际宿主请求与其回执形成另一层对照。

<details>
<summary>查看原文（13行）</summary>

```text
      // Fence and renew immediately before admission. After this call begins we
      // never cancel/replay the turn, even if the lease is subsequently lost.
      if (!await this.patch(claimed.id, { leaseUntil: this.now() + LEASE_MS })) return
      const frames = controller.follow({ address: { kind: 'session', sessionId } }, this.taskAbort.signal)
      const requestId = this.createId() as SessionPromptRequest['requestId']
      await controller.prompt({
        requestId, sessionId, mode: 'queue', content: [{ type: 'text', text: claimed.prompt }],
        // The host requires a signal, but queue shutdown must not cancel an
        // admitted Prompt. This controller is deliberately never aborted.
      }, new AbortController().signal)
      await this.patch(claimed.id, { status: 'running', leaseUntil: this.now() + LEASE_MS })
      const outcome = await this.watch(frames, String(requestId))
      if (outcome !== undefined) await this.finish(claimed.id, outcome.status, outcome.error)
```

</details>

#### 缺口

- 操作号假设未执行
  **影响**：不构成已具备端到端幂等
  **进一步探讨**：用惰性模拟宿主匹配队列和宿主终态

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

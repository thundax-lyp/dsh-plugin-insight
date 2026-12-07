# Auto Checkpoint

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c27d125](https://github.com/walksls/dsh-degeneration-kit/tree/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/auto-checkpoint)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/walksls/dsh-degeneration-kit)
<!-- END META -->

> **功能**：Cordis Host 监听会话和 Agent 生命周期，根据压力发检查点提示，核对文件并管理会话交接。

> **亮点**：在长任务的合成工作区，超过压力后模型收到落档请求；轮停时核对新鲜且非空文件后进入交接或只落档。[Q01](#research-q01)

> **主要限制**：parked 或 handoff-pending 检查自动步骤和真实人工输入，另放行收束落档但保持停放。[Q02](#research-q02)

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
  - [Q01 · 如何从重复的手工交棒形成可核验的运行状态？](#detail-section-11)
  - [Q02 · 交棒后旧会话何时允许继续？](#detail-section-12)
  - [Q03 · 何时比人工写交接更合适？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长时间维护同一仓库的开发者反复在上下文压力或换会话时保留最近进度。

人员手工写交接文件、停止旧会话，再打开新会话读取并核对 git 状态。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 事件监听 | 检查点触发和停放 | 兼容宿主与可隔离工作区 |
| Host 路由 | 状态与运行配置 | Web 服务可用 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Cordis Host 监听会话和 Agent 生命周期，根据压力发检查点提示，核对文件并管理会话交接。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 人员手工写交接文件、停止旧会话，再打开新会话读取并核对 git 状态。 | 确认原状态 |
| 检查代表路径 | 长任务维护者可先在合成工程使用只落档样本。 | 检查点大小和 mtime 校验回查。 |
| 对照和恢复 | 以同一合成任务对照手写与插件只落档，再验证停放。 | 不能从新鲜非空文件推算交付完整。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 隔离 profile 与假仓库 | 准备阈值及路径 | 部署时间未测 |
| 持续 | 可能额外模型用量 | 抽查落档质量 | 频度和开销未知 |
| 恢复 | 人工交接 | 确认前后会话状态 | 异常恢复未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 在长任务的合成工作区，超过压力后模型收到落档请求；轮停时核对新鲜且非空文件后进入交接或只落档。 | 不能从新鲜非空文件推算交付完整。 |
| 假设目标 | 未验证假设：只落档后人工比对，可减少长任务中找不到最近文件的情况。 | 没有交接耗时、写入质量和并发失误率测量。 |

> **思考**：parked 或 handoff-pending 检查自动步骤和真实人工输入，另放行收束落档但保持停放。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在长任务的合成工作区，超过压力后模型收到落档请求；轮停时核对新鲜且非空文件后进入交接或只落档。[Q01](#research-q01)

park 与限定放行的判断。 parked 或 handoff-pending 检查自动步骤和真实人工输入，另放行收束落档但保持停放。

<a id="detail-section-5"></a>

### 1.4 主要限制

parked 或 handoff-pending 检查自动步骤和真实人工输入，另放行收束落档但保持停放。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

长任务维护者可先在合成工程使用只落档样本。相比手写流程，它会给出落档阶段和新鲜度判断。遇到缺文件或状态不明时停自动接力，按人工步骤交班。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 auto-checkpoint/cordis.patch.yml、auto-checkpoint/index.js 及固定范围 inventory；组件：auto-checkpoint。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 auto-checkpoint 子目录。未经 Host、模型及两会话接力执行。
- 下一步：以同一合成任务对照手写与插件只落档，再验证停放。

**分析版本**

- **仓库**：[walksls/dsh-degeneration-kit](https://github.com/walksls/dsh-degeneration-kit)
- **版本号**：0.1.0（[固定提交 c27d125](https://github.com/walksls/dsh-degeneration-kit/tree/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：只落档后人工比对，可减少长任务中找不到最近文件的情况。[Q03](#research-q03)

以同一合成任务对照手写与插件只落档，再验证停放。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 1 | 4722 | 2824 | 1743 | — |
| .md | source | 2 | 505 | — | — | 5701 |
| .js | test | 3 | 509 | 389 | 80 | — |
| .mjs | test | 17 | 3930 | 2864 | 745 | — |
| .md | test | 1 | 224 | — | — | 2974 |

</details>

**活跃度**

[![Issue 未关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/walksls/dsh-degeneration-kit/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/walksls/dsh-degeneration-kit/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/walksls/dsh-degeneration-kit/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：长会话接力如何识别当前检查点并避免两个会话重复继续？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何从重复的手工交棒形成可核验的运行状态？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

在长任务的合成工作区，超过压力后模型收到落档请求；轮停时核对新鲜且非空文件后进入交接或只落档。固定补丁默认预设自动新会话，最小验收先用只落档：同一会话记录不覆旧文件，过期文件不被当成本轮，新会话交接另测。与人工对照文件内容、最后写入与会话继续状态。

#### 证据与依据

**依据 1 · 源码核查**：[auto-checkpoint/cordis.patch.yml:1-9](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/auto-checkpoint/cordis.patch.yml#L1-L9)

组件在 Cordis 挂载并指定活动阈值和会话专属落档。

```text
- insert:
    - id: auto-checkpoint
      name: dsh-auto-checkpoint
      config:
        triggerTokens: 300000
        # {{session}} 会替换成会话短 id：接力链上每一棒写自己的文件，
        # 不会覆盖上一棒的检查点（checkpoint-9b1a8732.md、checkpoint-4c201fa3.md…）。
        checkpointPath: 'checkpoint-{{session}}.md'
        autoNewSession: true
```

**依据 2 · 源码核查**：[auto-checkpoint/index.js:3126-3159](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/auto-checkpoint/index.js#L3126-L3159)

介入 pre-step，已停放时不启自动续写。

<details>
<summary>查看原文（34行）</summary>

```text
  ctx.on('agent/pre-step', async ({ agent, step, signal, messages }, next) => {
    const decision = await next()
    if (decision.kind === 'reject' || signal.aborted) return decision
    const st = stateFor(agent.id)

    // Parked / handoff-pending: reject automatic continuation steps (step > 1)
    // and every automatic injection, but always let a genuine human message
    // through (step 1 of a turn) — the checkpoint handoff must never freeze the
    // chat. Only that human message promotes the session to 'resumed': free
    // use, no more automatic checkpointing until the user re-arms it.
    //
    // Why the human test is load-bearing: a session-scoped goal makes the
    // goal-round-driver queue one `<goal_round>` per quiescence. Reading that
    // injected round as "the user is back" promoted a handed-off session to
    // 'resumed' and let it keep working beside its own successor — observed in
    // the wild as 20 minutes of concurrent edits in the same workspace, which
    // the user had to stop by hand.
    if (st.phase === 'parked' || st.phase === 'handoff-pending') {
      // ── 落档催办免疫 park 门（2026-10-11 加，用户拍板）──
      // 见 `claimsPrecompactNudge` 的注释：它不会造成"两个会话并发改同一个项目"，
      // 收益是"压缩前把细节落到文件里"（不落档就压 ⇒ 那段上下文只剩摘要）。
      // ⚠️ 放行它**不解 park**（只有真人消息才解）—— 写完落档，会话仍待在交棒状态。
      const precompactNudge = claimsPrecompactNudge(messages)
      if (!precompactNudge && (step > 1 || !claimedHumanMessage(messages))) {
        return { kind: 'reject' }
      }
      if (!precompactNudge && st.phase === 'parked') {
        await setPhase(st, 'resumed')
        st.confirmedPath = null
        st.reminderStep = step
        ctx.logger.info(`[auto-checkpoint] human message resumed parked session ${agent.id}`)
      }
      return decision
    }
```

</details>

**依据 3 · 源码核查**：[auto-checkpoint/index.js:3591-3614](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/auto-checkpoint/index.js#L3591-L3614)

轮末处理新鲜检查点和是否开启交接。

<details>
<summary>查看原文（24行）</summary>

```text
    const st = stateFor(agent.id)
    // 🛑 用户拍板（2026-10-11）：落档/检查点里出现交棒意图 ⇒ **只提醒用户、不自动开**。
    //    每回合结束顺带看一眼（15 分钟节流），命中会置标记、由下一个 pre-step 注入提醒。
    void detectHandoffIntent(agent, st, 'checkpoint').catch(() => {})
    if (st.phase !== 'requested') {
      if (!QUARANTINED.has(st.phase)) await autoNotifyIfDone(agent).catch(() => {})
      return
    }
    // Freshness-guarded: a stale file left by the previous session must not
    // trigger a hand-off (see `freshCheckpointSize`).
    const size = await freshCheckpointSize(agent, st)
    if (size <= 0) return
    st.confirmedPath = checkpointAbspath(agent)
    ctx.logger.info(`[auto-checkpoint] checkpoint file confirmed at turn close: ${st.confirmedPath} (${size} bytes)`)
    if (runtime.autoNewSession) {
      await setPhase(st, 'handoff-pending')
      void handoff(agent, st, st.confirmedPath).catch((error) => {
        ctx.logger.error(`[auto-checkpoint] handoff crashed: ${error instanceof Error ? error.message : String(error)}`)
      })
    } else {
      await setPhase(st, 'checkpoint-only')
      ctx.logger.info('[auto-checkpoint] checkpoint only (autoNewSession=false); session continues')
    }
  })
```

</details>

**依据 4 · 源码核查**：[auto-checkpoint/index.js:1517-1536](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/auto-checkpoint/index.js#L1517-L1536)

检查点大小和 mtime 校验回查。

<details>
<summary>查看原文（20行）</summary>

```text
  async function freshCheckpointSize(agent, st) {
    try {
      const abs = checkpointAbspath(agent)
      const s = await stat(abs)
      if (!(s.size > 0)) return 0
      const askedAt = st && Number.isFinite(st.askedAtMs) ? st.askedAtMs : null
      if (askedAt === null) return s.size
      const mtimeMs = typeof s.mtimeMs === 'number' ? s.mtimeMs : s.mtime.getTime()
      if (mtimeMs + MTIME_SLACK_MS < askedAt) {
        ctx.logger.warn(
          `[auto-checkpoint] checkpoint looks STALE: ${abs} (mtime ` +
            `${new Date(mtimeMs).toISOString()} < asked ${new Date(askedAt).toISOString()}); ` +
            `treating as NOT written and re-reminding instead of handing off`,
        )
        return 0
      }
      return s.size
    } catch {
      return 0
    }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 交棒后旧会话何时允许继续？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

parked 或 handoff-pending 检查自动步骤和真实人工输入，另放行收束落档但保持停放。轮末检测到文本有交接意图时只提醒，和自动阈值路径区分。配置关闭自动新会话后仍按文件新鲜度确认。文件检验不能证明交接内容正确，原会话继续状态仍须确认。

#### 证据与依据

**依据 1 · 源码核查**：[auto-checkpoint/index.js:3126-3159](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/auto-checkpoint/index.js#L3126-L3159)

park 与限定放行的判断。

<details>
<summary>查看原文（34行）</summary>

```text
  ctx.on('agent/pre-step', async ({ agent, step, signal, messages }, next) => {
    const decision = await next()
    if (decision.kind === 'reject' || signal.aborted) return decision
    const st = stateFor(agent.id)

    // Parked / handoff-pending: reject automatic continuation steps (step > 1)
    // and every automatic injection, but always let a genuine human message
    // through (step 1 of a turn) — the checkpoint handoff must never freeze the
    // chat. Only that human message promotes the session to 'resumed': free
    // use, no more automatic checkpointing until the user re-arms it.
    //
    // Why the human test is load-bearing: a session-scoped goal makes the
    // goal-round-driver queue one `<goal_round>` per quiescence. Reading that
    // injected round as "the user is back" promoted a handed-off session to
    // 'resumed' and let it keep working beside its own successor — observed in
    // the wild as 20 minutes of concurrent edits in the same workspace, which
    // the user had to stop by hand.
    if (st.phase === 'parked' || st.phase === 'handoff-pending') {
      // ── 落档催办免疫 park 门（2026-10-11 加，用户拍板）──
      // 见 `claimsPrecompactNudge` 的注释：它不会造成"两个会话并发改同一个项目"，
      // 收益是"压缩前把细节落到文件里"（不落档就压 ⇒ 那段上下文只剩摘要）。
      // ⚠️ 放行它**不解 park**（只有真人消息才解）—— 写完落档，会话仍待在交棒状态。
      const precompactNudge = claimsPrecompactNudge(messages)
      if (!precompactNudge && (step > 1 || !claimedHumanMessage(messages))) {
        return { kind: 'reject' }
      }
      if (!precompactNudge && st.phase === 'parked') {
        await setPhase(st, 'resumed')
        st.confirmedPath = null
        st.reminderStep = step
        ctx.logger.info(`[auto-checkpoint] human message resumed parked session ${agent.id}`)
      }
      return decision
    }
```

</details>

**依据 2 · 源码核查**：[auto-checkpoint/index.js:3591-3614](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/auto-checkpoint/index.js#L3591-L3614)

文本意图提醒和运行期自动交接分开。

<details>
<summary>查看原文（24行）</summary>

```text
    const st = stateFor(agent.id)
    // 🛑 用户拍板（2026-10-11）：落档/检查点里出现交棒意图 ⇒ **只提醒用户、不自动开**。
    //    每回合结束顺带看一眼（15 分钟节流），命中会置标记、由下一个 pre-step 注入提醒。
    void detectHandoffIntent(agent, st, 'checkpoint').catch(() => {})
    if (st.phase !== 'requested') {
      if (!QUARANTINED.has(st.phase)) await autoNotifyIfDone(agent).catch(() => {})
      return
    }
    // Freshness-guarded: a stale file left by the previous session must not
    // trigger a hand-off (see `freshCheckpointSize`).
    const size = await freshCheckpointSize(agent, st)
    if (size <= 0) return
    st.confirmedPath = checkpointAbspath(agent)
    ctx.logger.info(`[auto-checkpoint] checkpoint file confirmed at turn close: ${st.confirmedPath} (${size} bytes)`)
    if (runtime.autoNewSession) {
      await setPhase(st, 'handoff-pending')
      void handoff(agent, st, st.confirmedPath).catch((error) => {
        ctx.logger.error(`[auto-checkpoint] handoff crashed: ${error instanceof Error ? error.message : String(error)}`)
      })
    } else {
      await setPhase(st, 'checkpoint-only')
      ctx.logger.info('[auto-checkpoint] checkpoint only (autoNewSession=false); session continues')
    }
  })
```

</details>

#### 缺口

- 异常中断后旧与新会话的实际恢复顺序未演练。
  **影响**：可能出现有文件却没有正确接力上下文的情况。
  **进一步探讨**：用可弃工作区验证旧文件、空文件和写完后突然停止。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时比人工写交接更合适？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：只落档后人工比对，可减少长任务中找不到最近文件的情况。首次需隔离 profile、阈值及合成项目；持续要读文件质量、模型写入用量、提示频次；失败退手工交接并确认旧任务停止。成本、误发和新鲜度接受率均待测。

#### 证据与依据

**依据 1 · 源码核查**：[auto-checkpoint/index.js:3591-3614](https://github.com/walksls/dsh-degeneration-kit/blob/c27d1254a81058bc2a70ed76bfc501f7bf50f0f4/auto-checkpoint/index.js#L3591-L3614)

轮末处理新鲜检查点和是否开启交接。

<details>
<summary>查看原文（24行）</summary>

```text
    const st = stateFor(agent.id)
    // 🛑 用户拍板（2026-10-11）：落档/检查点里出现交棒意图 ⇒ **只提醒用户、不自动开**。
    //    每回合结束顺带看一眼（15 分钟节流），命中会置标记、由下一个 pre-step 注入提醒。
    void detectHandoffIntent(agent, st, 'checkpoint').catch(() => {})
    if (st.phase !== 'requested') {
      if (!QUARANTINED.has(st.phase)) await autoNotifyIfDone(agent).catch(() => {})
      return
    }
    // Freshness-guarded: a stale file left by the previous session must not
    // trigger a hand-off (see `freshCheckpointSize`).
    const size = await freshCheckpointSize(agent, st)
    if (size <= 0) return
    st.confirmedPath = checkpointAbspath(agent)
    ctx.logger.info(`[auto-checkpoint] checkpoint file confirmed at turn close: ${st.confirmedPath} (${size} bytes)`)
    if (runtime.autoNewSession) {
      await setPhase(st, 'handoff-pending')
      void handoff(agent, st, st.confirmedPath).catch((error) => {
        ctx.logger.error(`[auto-checkpoint] handoff crashed: ${error instanceof Error ? error.message : String(error)}`)
      })
    } else {
      await setPhase(st, 'checkpoint-only')
      ctx.logger.info('[auto-checkpoint] checkpoint only (autoNewSession=false); session continues')
    }
  })
```

</details>

#### 缺口

- 没有交接耗时、写入质量和并发失误率测量。
  **影响**：不能从新鲜非空文件推算交付完整。
  **进一步探讨**：以同一合成任务对照手写与插件只落档，再验证停放。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

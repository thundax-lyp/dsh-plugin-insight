# DSH Automation

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8a9f195](https://github.com/MichengAI/dsh-automation/tree/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0)

<!-- BEGIN META -->
[![GitHub ★ 44](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=44&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MichengAI/dsh-automation) [![npm 30d 37,696](https://img.shields.io/static/v1?label=npm+30d&message=37%2C696&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-automation) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@michengai/dsh-automation)
<!-- END META -->

> **功能**：在独立 DSH 会话中按计划执行和管理重复编码任务。

> **亮点**：[Q01](#research-q01) 把重复启动和运行记录连接，也允许保留一个专用会话；[Q02](#research-q02) 保留每次运行标识并可解释跳过。

> **主要限制**：[Q02](#research-q02) 的失败记录不保证未执行，[Q03](#research-q03) 的超时也不能保证状态已经收敛。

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
  - [Q01 · 新版适合将哪类手工任务转为独立计划，什么时候复用会话？](#detail-section-11)
  - [Q02 · 重叠、取消和重启后的排队有哪些变化？](#detail-section-12)
  - [Q03 · 新版如何约束管理工具、无人值守权限和停止？](#detail-section-13)
  - [Q04 · 怎样用合成任务判断计划可核对且不值得误重试？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的维护者定期需要可审阅的报告，愿意在受控工作区确认实际结果。

手动在聊天设置工作区、模型与提示，并比对结果。计划插件保存配置、计算到期和跟踪会话，但产物仍需验证。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 计划与运行 | 周期性提交任务 | 只在宿主就绪及已确认范围内 |
| 专用会话 | 每次创建或受控复用 | 复用同定义串行，须核对归属 |
| 结果和退出 | 查看台账并停止计划 | 退出与真实成果分别检查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 兼容宿主 | 必需 | 提供会话、模型、权限和工作区 | 保持手工流程 |
| 注册工作区、预设与模型 | 执行所需 | 确定计划任务上下文 | 创建或执行失败 |
| Web 客户端 | 图形管理 | 显示设置及台账 | 使用可用宿主管理入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 在隔离目录选合成只读任务 | 已确认预设与实际范围 |
| 运行 | 观察定时任务、会话和输出 | 按真实产物验收 |
| 退出 | 暂停并核对运行状态 | 状态不确定则人工排查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容宿主和模型 | 配置任务、范围和权限 | 工时未知 |
| 持续 | 可能增加模型调用与日志 | 检查历史与漂移 | 真实费用未知 |
| 失败恢复 | 可能重新计算报告 | 核对状态、文件和旧会话 | 恢复时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 计划执行 | 到期计算和对应会话 | 长期排期稳定性 |
| 恢复台账 | 保留准入队列和宿主中断 | 外部副作用状态 |
| 复用 | 有串行和会话重新绑定 | 真实长期上下文收益 |

> **思考**：[Q02](#research-q02) 的失败记录不保证未执行，[Q03](#research-q03) 的超时也不能保证状态已经收敛。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把重复启动和运行记录连接，也允许保留一个专用会话；[Q02](#research-q02) 保留每次运行标识并可解释跳过。

[Q02](#research-q02) 为命中、跳过和重启保留不同状态；[Q03](#research-q03) 分开运行隔离与宿主权限。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的失败记录不保证未执行，[Q03](#research-q03) 的超时也不能保证状态已经收敛。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 仅用低风险隔离任务核对结果，出现无法解释的状态时暂停并退回手工。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码已核查；宿主兼容、状态恢复及工作结果仍待对照。

- 已检查：作者 README、包清单、源码路径 package.json、src/executor.ts、src/index.ts、src/service.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件挂载、计划、会话绑定、权限及宿主配置分支的源码核查。
- 下一步：在隔离环境对照本机报告的成功、暂停、中断和重启，不假定底层外部行为。

**分析版本**

- **仓库**：[MichengAI/dsh-automation](https://github.com/MichengAI/dsh-automation)
- **版本号**：1.1.4（[固定提交 8a9f195](https://github.com/MichengAI/dsh-automation/tree/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 比较同任务实际产物、重复与恢复工时；若不容易解释状态或漏跑，保留手工。

在隔离环境对照本机报告的成功、暂停、中断和重启，不假定底层外部行为。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 3359 | — | — | 45185 |
| .js | source | 2 | 29959 | 27523 | 2653 | — |
| .mjs | source | 4 | 453 | 421 | 11 | — |
| .ts | source | 47 | 11137 | 10169 | 352 | — |
| .tsx | source | 9 | 2831 | 2656 | 48 | — |
| .ts | test | 40 | 10752 | 9737 | 180 | — |
| .mjs | test | 7 | 977 | 923 | 19 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/MichengAI/dsh-automation/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/MichengAI/dsh-automation/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/MichengAI/dsh-automation/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以最后成功提交 fa23c5f7d0549d3d4c32a8653092889c3d06978a 为基线，复核新版 1.1.4 的会话复用、调度与退出机制能否让自有 DSH 的重复工作更可核对？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 新版适合将哪类手工任务转为独立计划，什么时候复用会话？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

对固定工作区重复生成可人工审阅的报告，插件把配置、运行和宿主会话关联起来，相比每次重选目录和说明减少重复设置。fresh 每次分配新会话，reuse 先看已有活跃 Agent 或可恢复的会话，否则分配新标识；执行器又检查已知工作目录与预设不匹配时改用新会话。复用会累积上下文，逻辑运行记录仍各自留存，不能用相同会话证明重复产生了同一合格文件。无默认 Agent 时，新版在能够从来源继承或明确选预设时仍可创建；宿主名册明确为空会拒绝。

#### 证据与依据

**依据 1 · 源码核查**：[src/executor.ts:263-278](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/executor.ts#L263-L278)

独立会话使用已选模型与预设并应用宿主权限。

<details>
<summary>查看原文（16行）</summary>

```text
          // 初始路由（含 reasoningEffort）完全通过 AgentOptions 传递并在请求头中生效。
          agentOptions: {
            provider: selection.provider,
            model: selection.model,
            ...(selection.reasoningEffort === undefined ? {} : { reasoningEffort: selection.reasoningEffort }),
          },
          setup: async (agentCtx: Context, createdAgent?: SetupAgent) => {
            if (ctx.agentPresets === undefined) throw new Error('Host 未提供 agentPresets 服务。')
            await ctx.agentPresets.mount(agentCtx, target.agentPreset)
            installModelSelection(agentCtx)
            if (createdAgent === undefined) throw new Error('automation setup has no scoped Agent')
            const agent = createdAgent
            applyUnattendedPermission(ctx.permissionPresets, agent.session, target.permissionPreset)
          },
        }))
        liveAgent = handle.agent
```

</details>

**依据 2 · 源码核查**：[src/service.ts:1472-1505](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/service.ts#L1472-L1505)

复用模式尝试活跃会话或恢复记录，条件不符则分配新会话。

<details>
<summary>查看原文（34行）</summary>

```text
    const startedAt = toIso();
    let sessionId: string;
    let reusedAgent: any | undefined;
    let resumeSession = false;
    if (
      definition.sessionMode === "reuse" &&
      typeof definition.activeSessionId === "string" &&
      definition.activeSessionId.trim() !== ""
    ) {
      reusedAgent = await this.resolveReusableAgent(
        definition.workspaceId,
        definition.cwd,
        definition.agentPreset,
        definition.activeSessionId,
      );
      if (reusedAgent !== undefined) {
        sessionId = definition.activeSessionId;
      } else if (
        await this.canResumeSession(
          definition.workspaceId,
          definition.cwd,
          definition.agentPreset,
          definition.activeSessionId,
          definition.activeSessionPreset,
        )
      ) {
        sessionId = definition.activeSessionId;
        resumeSession = true;
      } else {
        sessionId = `${AUTOMATION_SESSION_PREFIX}${randomUUID()}`;
      }
    } else {
      sessionId = `${AUTOMATION_SESSION_PREFIX}${randomUUID()}`;
    }
```

</details>

**依据 3 · 源码核查**：[src/executor.ts:282-306](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/executor.ts#L282-L306)

复用执行前二次核对工作目录及预设。

<details>
<summary>查看原文（25行）</summary>

```text
    // 跨工作区逃逸与预设不匹配防御：若复用的会话 cwd 或预设与当前任务目标不一致，必须拒绝复用并自愈新建
    if (isReused && liveAgent !== undefined) {
      const sessionCwd =
        liveAgent?.session?.header?.cwd ??
        liveAgent?.session?.meta?.cwd ??
        liveAgent?.meta?.cwd
      const sessionPreset =
        liveAgent?.session?.header?.agentPreset ??
        liveAgent?.session?.meta?.agentPreset ??
        liveAgent?.meta?.agentPreset
      const isCwdMismatched = sessionCwd !== undefined && sessionCwd !== target.cwd
      const isPresetMismatched =
        sessionPreset !== undefined &&
        target.agentPreset !== undefined &&
        sessionPreset !== target.agentPreset

      if (isCwdMismatched || isPresetMismatched) {
        if (handle !== undefined) {
          await handle.dispose().catch(() => {})
          handle = undefined
        }
        sessionId = SessionId(`${AUTOMATION_SESSION_PREFIX}${randomUUID()}`)
        isReused = false
        liveAgent = undefined
        handle = await ctx.agents.withoutInitiator(() => ctx.agents.create({
```

</details>

**依据 4 · 源码核查**：[src/service.ts:477-483](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/service.ts#L477-L483)

名册为空或没有可用默认时明确返回创建错误。

```text
      const roster = await this.readAgentPresetRoster();
      if (roster.status === "empty") {
        throw new AutomationRequestError("宿主未声明任何 Agent 预设，无法创建定时任务。");
      }
      const target = await this.resolveCreateTarget(scope, request);
      if (request.agentPreset === undefined && target.agentPreset === "") {
        throw new AutomationRequestError("宿主未设置默认 Agent 预设，请显式指定 agent_preset。");
```

**依据 5 · 源码核查**：[src/service.ts:1042-1057](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/service.ts#L1042-L1057)

从来源会话继承工作区、预设和未显式选择的模型。

<details>
<summary>查看原文（16行）</summary>

```text
    } else {
      const resolved = await this.resolveScope(scope);
      workspaceId = resolved.workspace.id;
      cwd = resolved.workspace.path;
      agentPreset =
        this.ctx.agentPresets?.composedPreset(resolved.agent.ctx) ??
        resolved.agent.session.header.agentPreset ??
        agentPreset;
      consultedSession = true;
      if (omitted) {
        const sessionPair = completeSelection(resolved.agent.session.requestHeader()?.config);
        if (sessionPair !== null) {
          provider = sessionPair.provider;
          model = sessionPair.model;
        }
      }
```

</details>

**依据 6 · 源码核查**：[src/executor.ts:399-426](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/executor.ts#L399-L426)

给 Agent 带运行标识的消息，等空闲、刷新会话，再归纳执行回执。

<details>
<summary>查看原文（28行）</summary>

```text
    const firstSeq = liveAgent.session.seq
    watched = watchSessionEvents(ctx, liveAgent.session, firstSeq)
    liveAgent.followup(createUserMessage({
      content: [{ type: 'text', text: run.promptSnapshot }],
      source: {
        kind: 'automation',
        automationId: definition.id,
        runId: run.id,
        scheduledFor: run.scheduledFor,
      },
    }))

    const turnIdle = liveAgent.whenIdle()
    await Promise.race([turnIdle, deadline, cancellation])
    removeCancellationListener()
    if ((timedOut || aborted) && !await settlesWithin(turnIdle, cancelConvergenceTimeoutMs)) {
      return {
        sessionId: String(sessionId),
        status: aborted ? 'cancelled' : 'failed',
        error: {
          code: 'cancel_convergence_timeout',
          message: '自动化取消后未能在安全时限内停止。',
        },
      }
    }
    if (timeout !== undefined) clearTimeout(timeout)
    await ctx.sessions.flush(liveAgent.session)
    const outcome = summarizeCollectedRun(watched.events, liveAgent.session, firstSeq)
```

</details>

#### 缺口

- 真实宿主新旧兼容及长期复用结果未运行
  **影响**：不能依据有会话或回执承诺报告已完成
  **进一步探讨**：以自有合成资料对比 fresh/reuse 的文件结果、会话归属和清理

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 重叠、取消和重启后的排队有哪些变化？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

时钟在可用 Loader 完成后启动，拒绝时留日志。对最新到期时刻，已有同定义计划或同运行 ID 则跳过创建；超过补跑窗口或达到单定义并发数则明确记 skipped。复用模式在入队和领取都限制同一定义一条，多定义在同目录仍不共享此上限。创建运行前可把候选复用会话先写回定义，执行收尾才能确定有效会话，有条件撤回错误绑定。重启只将 running 改为失败并标宿主中断，已准入 queued 留给新的调度泵，不再按这次重启的补跑窗口过滤。失败状态不说明之前数据未产生，也不证明旧操作已撤销。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:214-223](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/index.ts#L214-L223)

Loader 就绪才启动时钟。

<details>
<summary>查看原文（10行）</summary>

```text
      removeRpc = registerAutomationRpc(ctx, service)

      const loader = ctx.get('loader') as { await(): Promise<void> } | undefined
      if (loader === undefined) service.start()
      else {
        void loader.await().then(() => {
          if (alive) service.start()
        }, (error: unknown) => {
          if (alive) ctx.logger.warn(`dsh-automation: Loader did not settle; clock remains stopped: ${String(error)}`)
        })
```

</details>

**依据 2 · 源码核查**：[src/service.ts:1192-1222](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/service.ts#L1192-L1222)

按定义和计划时间去重，复用限制一条并发，重叠或过期登记跳过。

<details>
<summary>查看原文（31行）</summary>

```text
    if (
      related.some(
        (run) =>
          run.trigger === "schedule" && run.scheduledFor === scheduledFor,
      )
    )
      return;
    const candidate = createScheduledRun(definition, scheduledFor);
    if (this.runs.get(candidate.id) !== undefined) return;
    const limit = definition.sessionMode === "reuse" ? 1 : (definition.maxConcurrentRuns ?? 1);
    const overlapping = related.filter(
      (run) => run.status === "queued" || run.status === "running",
    ).length >= limit;
    const age = Date.parse(now) - Date.parse(scheduledFor);
    if (overlapping || age > this.config.misfireGraceMs) {
      const reason = overlapping
        ? { code: "overlap", message: "已达到该自动化的并发上限，本次已跳过。" }
        : {
            code: "misfire",
            message: "Host 恢复时已超出补跑窗口，本次已跳过。",
          };
      await this.runs.put(candidate.id, {
        ...candidate,
        status: "skipped",
        finishedAt: now,
        error: reason,
      });
      await this.pruneWorkspaceHistory(candidate.targetSnapshot.workspaceId);
      return;
    }
    await this.runs.put(candidate.id, candidate);
```

</details>

**依据 3 · 源码核查**：[src/service.ts:1225-1248](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/service.ts#L1225-L1248)

按定义分别统计执行槽位并依计划时间领取。

<details>
<summary>查看原文（24行）</summary>

```text
  private async startQueuedRuns(): Promise<void> {
    if (this.stopping) return;
    const activeCounts = new Map<string, number>();
    for (const id of this.active.keys()) {
      const automationId = this.runs.get(id)?.automationId;
      if (automationId !== undefined) activeCounts.set(automationId, (activeCounts.get(automationId) ?? 0) + 1);
    }
    const candidates = [...this.runs.entries()]
      .map(([, run]) => run)
      .filter((run) => run.status === "queued" && !this.active.has(run.id))
      .sort(
        (left, right) =>
          Date.parse(left.scheduledFor) - Date.parse(right.scheduledFor),
      );
    const queued: AutomationRun[] = [];
    for (const run of candidates) {
      const count = activeCounts.get(run.automationId) ?? 0;
      const def = this.definitions.get(run.automationId);
      const limit = def?.sessionMode === "reuse" ? 1 : (def?.maxConcurrentRuns ?? 1);
      if (count >= limit) continue;
      activeCounts.set(run.automationId, count + 1);
      queued.push(run);
    }
    for (const run of queued) this.startRun(run);
```

</details>

**依据 4 · 源码核查**：[src/service.ts:1507-1541](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/service.ts#L1507-L1541)

运行状态和复用会话先存，再交执行器。

<details>
<summary>查看原文（35行）</summary>

```text
    const running: AutomationRun = {
      ...run,
      status: "running",
      startedAt,
      sessionId,
    };
    await this.runs.put(run.id, running);
    const previousActiveSessionId = definition.activeSessionId;
    const previousActiveSessionPreset = definition.activeSessionPreset;
    let didEarlyBind = false;
    if (definition.sessionMode === "reuse") {
      const latestDef = this.definitions.get(definition.id);
      if (
        latestDef !== undefined &&
        (latestDef.activeSessionId !== sessionId ||
          latestDef.activeSessionPreset !== definition.agentPreset)
      ) {
        const updatedDef = bindDefinitionSession(
          latestDef,
          sessionId,
          definition.agentPreset,
          toIso(),
        );
        await this.definitions.put(latestDef.id, updatedDef);
        didEarlyBind = true;
      }
      await this.adoptSession(sessionId).catch(() => undefined);
    }
    const completion = await executeAutomationRun(this.ctx, definition, run, {
      runTimeoutMs: this.config.runTimeoutMs,
      sessionId,
      signal,
      reusedAgent,
      resumeSession,
    });
```

</details>

**依据 5 · 源码核查**：[src/service.ts:1556-1580](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/service.ts#L1556-L1580)

用有效结果重新归属或尝试撤回早期绑定。

<details>
<summary>查看原文（25行）</summary>

```text
    if (effectiveSessionId !== undefined) {
      await this.adoptSession(effectiveSessionId).catch(() => undefined);
      if (definition.sessionMode === "reuse") {
        const latestDef = this.definitions.get(definition.id);
        if (
          latestDef !== undefined &&
          (latestDef.activeSessionId !== effectiveSessionId ||
            latestDef.activeSessionPreset !== definition.agentPreset)
        ) {
          const updatedDef = bindDefinitionSession(
            latestDef,
            effectiveSessionId,
            definition.agentPreset,
            toIso(),
          );
          await this.definitions.put(latestDef.id, updatedDef);
        }
      }
    } else if (didEarlyBind) {
      const latestDef = this.definitions.get(definition.id);
      if (latestDef !== undefined && latestDef.activeSessionId === sessionId) {
        const revertedDef = bindDefinitionSession(
          latestDef,
          previousActiveSessionId ?? null,
          previousActiveSessionPreset,
```

</details>

**依据 6 · 源码核查**：[src/service.ts:1686-1702](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/service.ts#L1686-L1702)

重启将 running 记为宿主中断，已 queued 继续按调度处理。

<details>
<summary>查看原文（17行）</summary>

```text
  private async recoverInterruptedRuns(): Promise<void> {
    const finishedAt = toIso();
    for (const [id, run] of this.runs.entries()) {
      // queued 已在上次进程完成准入，启动后的调度泵会继续领取且不再应用 misfireGraceMs；
      // 只有 running 代表宿主中断了执行。
      if (run.status !== "running") continue;
      await this.runs.put(id, {
        ...run,
        status: "failed",
        finishedAt,
        error: {
          code: "host_interrupted",
          message: "DSH Host 在本次运行到达终态前停止。",
        },
        unread: true,
      });
    }
```

</details>

#### 缺口

- 同目录跨定义及外部副作用状态无运行验证
  **影响**：运行记录只能表明宿主阶段，不能直接用于安全重跑
  **进一步探讨**：在隔离目录观察两个本机只读任务及受控重启后的台账

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新版如何约束管理工具、无人值守权限和停止？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

工具注册排除插件拥有的执行会话，再用宿主 roots 或来源及委派深度排除子代理、旁路会话，减少计划自我扩展。交互管理工具的追加确认只对已注册会话实际为 ask 且管理操作可变更计划时使用，纯暂停不走追加确认。执行会话先选宿主预设，再改为无人值守审批策略；复用时重新套用权限与模型。真正能做什么由宿主沙箱和预设决定，配置审批不代表有更多权限。超时和关闭都用取消信号，再有界等待 Agent 收敛。记录 cancel_convergence_timeout 时要单独核对任务是否还有未确认工作，不能假定当前会话空闲。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:175-187](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/index.ts#L175-L187)

不为自动化自身会话和非根会话登记管理工具。

<details>
<summary>查看原文（13行）</summary>

```text
    try {
      const mountTools = (agent: any): void => {
        if (!alive || agentTools.has(agent)
          || service.ownsSession(String(agent.id), agent.session)) return
        if (!isRootAgent(ctx, agent)) return
        const dispose = agent.ctx.effect(
          () => registerAutomationTools(service, agent),
          'dsh-automation: management tools',
        )
        agentTools.set(agent, dispose)
      }
      for (const agent of listLiveAgents(ctx)) mountTools(agent)
      stopCreated = ctx.on('agent/created', ({ agent }: any) => { mountTools(agent) })
```

</details>

**依据 2 · 源码核查**：[src/index.ts:99-125](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/index.ts#L99-L125)

采用宿主会话元数据过滤非根来源。

<details>
<summary>查看原文（27行）</summary>

```text
export function isRootAgent(ctx: Context, agent: any): boolean {
  const agents = ctx.agents as { roots?(): readonly any[] } | undefined
  if (typeof agents?.roots === 'function') {
    return agents.roots().includes(agent)
  }
  const header = agent?.session?.header as {
    readonly origin?: unknown
    readonly delegationDepth?: unknown
  } | undefined
  // 真实宿主仅对子代理/旁路会话等非根会话写入 origin；判空可同时拦截后续扩展的后台来源枚举。
  if (header?.origin !== undefined) return false
  if (typeof header?.delegationDepth === 'number' && header.delegationDepth > 0) return false
  if (typeof agent?.options?.subagentDepth === 'number' && agent.options.subagentDepth > 0) return false

  let subagents: { rootOf?(caller: unknown): unknown } | undefined
  try {
    subagents = ctx.get('subagents') as { rootOf?(caller: unknown): unknown } | undefined
  } catch {
    subagents = undefined
  }
  if (typeof subagents?.rootOf === 'function') {
    try {
      // 保留 subagents 服务实例的 this 上下文，避免 Cordis traceable 代理丢失接收者。
      if (subagents.rootOf(agent) !== agent) return false
    } catch {
      return false
    }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:59-70](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/index.ts#L59-L70)

仅 ask 策略、有变更的相应操作追加人工确认。

<details>
<summary>查看原文（12行）</summary>

```text
export function needsHumanApproval(
  exec: { readonly name: string; readonly arguments?: unknown; readonly signal: AbortSignal },
  isMountedAgent: boolean,
  policy?: SessionApprovalPolicy,
): boolean {
  if (!isMountedAgent || exec.signal.aborted || !MUTATING_TOOLS.has(exec.name)) return false
  if (policy !== 'ask') return false
  if (exec.name !== 'automation_update') return true
  const args = typeof exec.arguments === 'object' && exec.arguments !== null
    ? exec.arguments as Record<string, unknown>
    : {}
  return !(args.status === 'paused' && Object.keys(args).every(key => key === 'id' || key === 'status'))
```

</details>

**依据 4 · 源码核查**：[src/executor.ts:79-87](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/executor.ts#L79-L87)

执行会话使用宿主预设并覆盖审批行为。

```text
/** 先应用官方预设的完整语义，再让无人值守审批 fail-closed。 */
export function applyUnattendedPermission(
  presets: PermissionPresetService,
  session: unknown,
  permission: AutomationDefinition['permissionPreset'],
): void {
  presets.set(session, permission)
  setApprovalPolicy(session, 'never')
}
```

**依据 5 · 源码核查**：[src/executor.ts:328-336](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/executor.ts#L328-L336)

复用时重新套用宿主预设及模型。

```text
    // 复用会话必须始终重新应用当前任务定义的权限预设、fail-closed 审批策略与模型选择
    if (isReused) {
      if (ctx.permissionPresets !== undefined && liveAgent?.session !== undefined) {
        applyUnattendedPermission(ctx.permissionPresets, liveAgent.session, target.permissionPreset)
      }
      if (typeof liveAgent?.model?.select === 'function') {
        liveAgent.model.select(selection)
      }
    }
```

**依据 6 · 源码核查**：[src/executor.ts:340-373](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/executor.ts#L340-L373)

超时或释放会取消 Agent，等待未收敛返回独立错误。

<details>
<summary>查看原文（34行）</summary>

```text
    const deadline = new Promise<void>((resolve) => {
      timeout = setTimeout(() => {
        timedOut = true
        liveAgent?.cancel({ kind: 'hook', reason: 'automation run timeout' })
        resolve()
      }, config.runTimeoutMs)
    })
    const cancellation = new Promise<void>((resolve) => {
      if (config.signal === undefined) return
      const cancel = () => {
        aborted = true
        liveAgent?.cancel({ kind: 'hook', reason: 'automation service disposed' })
        resolve()
      }
      if (config.signal.aborted) cancel()
      else {
        config.signal.addEventListener('abort', cancel, { once: true })
        removeCancellationListener = () => { config.signal?.removeEventListener('abort', cancel) }
      }
    })

    // 等待初始空闲状态（受到超时与取消监听器保护，防止忙碌会话永久挂起）
    const initialIdle = liveAgent.whenIdle()
    await Promise.race([initialIdle, deadline, cancellation])
    if (timedOut || aborted) {
      removeCancellationListener()
      if (!await settlesWithin(initialIdle, cancelConvergenceTimeoutMs)) {
        return {
          sessionId: String(sessionId),
          status: aborted ? 'cancelled' : 'failed',
          error: {
            code: 'cancel_convergence_timeout',
            message: '自动化取消后未能在安全时限内停止。',
          },
```

</details>

**依据 7 · 源码核查**：[src/executor.ts:411-425](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/executor.ts#L411-L425)

本轮等待取消收敛需要独立确认。

<details>
<summary>查看原文（15行）</summary>

```text
    const turnIdle = liveAgent.whenIdle()
    await Promise.race([turnIdle, deadline, cancellation])
    removeCancellationListener()
    if ((timedOut || aborted) && !await settlesWithin(turnIdle, cancelConvergenceTimeoutMs)) {
      return {
        sessionId: String(sessionId),
        status: aborted ? 'cancelled' : 'failed',
        error: {
          code: 'cancel_convergence_timeout',
          message: '自动化取消后未能在安全时限内停止。',
        },
      }
    }
    if (timeout !== undefined) clearTimeout(timeout)
    await ctx.sessions.flush(liveAgent.session)
```

</details>

#### 缺口

- 目标版本下预设、取消与长时间状态影响未运行
  **影响**：不能将任务获准、执行成功和退出视作同一结果
  **进一步探讨**：仅以自有临时目录和无副作用测试核对权限、终态、收尾

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样用合成任务判断计划可核对且不值得误重试？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有受控 DSH 的管理员可观察一次只读取样本文档的定时报告任务，保留手动方式。首次选注册工作区、模型和适用预设；持续要检查时钟、历史和上下文累积；发生失败或超时则比对运行记录、真实会话及工作产物后再决策。可用两组可逆、隔离配置对照 fresh/reuse 和手工计划，并在代表性状态模拟宿主停止。若重启后不能解释实际工作或出现不可见重复，暂停计划回手动执行。如果仅配置任务和自动触发成功，没有按既定标准验收报告，也不能宣称工作量降低。

#### 证据与依据

**依据 1 · 源码核查**：[src/service.ts:1472-1505](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/service.ts#L1472-L1505)

复用模式尝试活跃会话或恢复记录，条件不符则分配新会话。

<details>
<summary>查看原文（34行）</summary>

```text
    const startedAt = toIso();
    let sessionId: string;
    let reusedAgent: any | undefined;
    let resumeSession = false;
    if (
      definition.sessionMode === "reuse" &&
      typeof definition.activeSessionId === "string" &&
      definition.activeSessionId.trim() !== ""
    ) {
      reusedAgent = await this.resolveReusableAgent(
        definition.workspaceId,
        definition.cwd,
        definition.agentPreset,
        definition.activeSessionId,
      );
      if (reusedAgent !== undefined) {
        sessionId = definition.activeSessionId;
      } else if (
        await this.canResumeSession(
          definition.workspaceId,
          definition.cwd,
          definition.agentPreset,
          definition.activeSessionId,
          definition.activeSessionPreset,
        )
      ) {
        sessionId = definition.activeSessionId;
        resumeSession = true;
      } else {
        sessionId = `${AUTOMATION_SESSION_PREFIX}${randomUUID()}`;
      }
    } else {
      sessionId = `${AUTOMATION_SESSION_PREFIX}${randomUUID()}`;
    }
```

</details>

**依据 2 · 源码核查**：[src/service.ts:1192-1222](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/service.ts#L1192-L1222)

按定义和计划时间去重，复用限制一条并发，重叠或过期登记跳过。

<details>
<summary>查看原文（31行）</summary>

```text
    if (
      related.some(
        (run) =>
          run.trigger === "schedule" && run.scheduledFor === scheduledFor,
      )
    )
      return;
    const candidate = createScheduledRun(definition, scheduledFor);
    if (this.runs.get(candidate.id) !== undefined) return;
    const limit = definition.sessionMode === "reuse" ? 1 : (definition.maxConcurrentRuns ?? 1);
    const overlapping = related.filter(
      (run) => run.status === "queued" || run.status === "running",
    ).length >= limit;
    const age = Date.parse(now) - Date.parse(scheduledFor);
    if (overlapping || age > this.config.misfireGraceMs) {
      const reason = overlapping
        ? { code: "overlap", message: "已达到该自动化的并发上限，本次已跳过。" }
        : {
            code: "misfire",
            message: "Host 恢复时已超出补跑窗口，本次已跳过。",
          };
      await this.runs.put(candidate.id, {
        ...candidate,
        status: "skipped",
        finishedAt: now,
        error: reason,
      });
      await this.pruneWorkspaceHistory(candidate.targetSnapshot.workspaceId);
      return;
    }
    await this.runs.put(candidate.id, candidate);
```

</details>

**依据 3 · 源码核查**：[src/service.ts:1686-1702](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/service.ts#L1686-L1702)

重启将 running 记为宿主中断，已 queued 继续按调度处理。

<details>
<summary>查看原文（17行）</summary>

```text
  private async recoverInterruptedRuns(): Promise<void> {
    const finishedAt = toIso();
    for (const [id, run] of this.runs.entries()) {
      // queued 已在上次进程完成准入，启动后的调度泵会继续领取且不再应用 misfireGraceMs；
      // 只有 running 代表宿主中断了执行。
      if (run.status !== "running") continue;
      await this.runs.put(id, {
        ...run,
        status: "failed",
        finishedAt,
        error: {
          code: "host_interrupted",
          message: "DSH Host 在本次运行到达终态前停止。",
        },
        unread: true,
      });
    }
```

</details>

**依据 4 · 源码核查**：[src/executor.ts:399-426](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/src/executor.ts#L399-L426)

给 Agent 带运行标识的消息，等空闲、刷新会话，再归纳执行回执。

<details>
<summary>查看原文（28行）</summary>

```text
    const firstSeq = liveAgent.session.seq
    watched = watchSessionEvents(ctx, liveAgent.session, firstSeq)
    liveAgent.followup(createUserMessage({
      content: [{ type: 'text', text: run.promptSnapshot }],
      source: {
        kind: 'automation',
        automationId: definition.id,
        runId: run.id,
        scheduledFor: run.scheduledFor,
      },
    }))

    const turnIdle = liveAgent.whenIdle()
    await Promise.race([turnIdle, deadline, cancellation])
    removeCancellationListener()
    if ((timedOut || aborted) && !await settlesWithin(turnIdle, cancelConvergenceTimeoutMs)) {
      return {
        sessionId: String(sessionId),
        status: aborted ? 'cancelled' : 'failed',
        error: {
          code: 'cancel_convergence_timeout',
          message: '自动化取消后未能在安全时限内停止。',
        },
      }
    }
    if (timeout !== undefined) clearTimeout(timeout)
    await ctx.sessions.flush(liveAgent.session)
    const outcome = summarizeCollectedRun(watched.events, liveAgent.session, firstSeq)
```

</details>

**依据 5 · 源码核查**：[package.json:53-55](https://github.com/MichengAI/dsh-automation/blob/8a9f195e85919ad2b1a4f44f9bc73a90ffc056d0/package.json#L53-L55)

固定包的宿主版本范围。

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.2.2-rc.1 <0.3.0-0"
```

#### 缺口

- 真实排期、人工维护及模型费用未知
  **影响**：不能证明自动运行对总体工作有净益
  **进一步探讨**：记录两种会话模式的检查步骤、状态输出和人工回退用时

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

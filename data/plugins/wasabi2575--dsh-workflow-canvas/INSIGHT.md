# DSH Workflow Canvas

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[b549d11](https://github.com/Wasabi2575/dsh-workflow-canvas/tree/b549d1138460f3800a2b97c81a6b012e4d36c18d)

<!-- BEGIN META -->
[![GitHub ★ 49](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=49&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Wasabi2575/dsh-workflow-canvas) [![npm 30d 12,212](https://img.shields.io/static/v1?label=npm+30d&message=12%2C212&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-workflow-canvas) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-workflow-canvas)
<!-- END META -->

> **功能**：在 DSH 侧栏编辑工作流图，调度并行子代理、条件分支、有限重试，并通过主会话接收结果。

> **亮点**：在模型与子代理仍由宿主执行的情况下，留存依赖、并行结果、条件和局部重跑边界。[Q01](#research-q01)[Q02](#research-q02)

> **主要限制**：停止返回和后台收尾分开，画布可保存但暂停中的执行缺少磁盘续跑状态。[Q03](#research-q03)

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
  - [Q01 · 侧栏工作流怎样从编排进入真实 DSH 执行？](#detail-section-11)
  - [Q02 · 局部重跑和条件回路怎样限制重复工作？](#detail-section-12)
  - [Q03 · 停止或宿主重启后保留哪些状态？](#detail-section-13)
  - [Q04 · 哪类可观测回执可以证明画布比人工分派更有用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已经在同一 DSH 会话重复派发资料核对的人，可以为两路只读工作定好依赖并汇总。

直接用 DSH 子代理并人工保留分派、已得结果和需要补查的问题。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 编排与查看 | 维护可复用图 | 依赖 DSH Web 侧栏 |
| 节点执行 | 受限并行、判断与 Lead 交接 | 需要真实子代理服务和有界模型权限 |
| 恢复与停止 | 局部重跑、保留回执并向后台请求中止 | 需核对子代理终态，无跨重启续跑证明 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配 DSH tools/subagents/sessions | 必需 | 真实任务调度 | 无法运行工具 |
| 可用模型 | 必需 | 执行只读核对 | 节点失败或重试 |
| DSH_PROFILE_DIR | 本地状态需要 | 保留画布、预设和子会话引用 | 无磁盘状态 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户布置两个只读节点和主会话合并 | 用同一公开参考限制范围 |
| 检查 | 比对证据、失败与复用 | 空结果不能当成功核对 |
| 退出 | 检查子会话和前台回执 | 必要时按原生方式完成人工交接 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 兼容宿主与模型服务 | 制作图与验收规则 | 耗时未知 |
| 持续 | 并行请求、缓存和可能重试 | 维护依赖和核对回执 | 真实用量未测 |
| 退出 | 保留需查的子会话 | 核对子代理停止 | 终态等待未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 依赖调度 | 并发和先决条件可追踪 | 速度或真实成功率 |
| 复用与纠偏 | 可选择失败和依赖重跑 | 旧参考变化后的结果可信度 |

> **思考**：停止返回和后台收尾分开，画布可保存但暂停中的执行缺少磁盘续跑状态。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在模型与子代理仍由宿主执行的情况下，留存依赖、并行结果、条件和局部重跑边界。[Q01](#research-q01)[Q02](#research-q02)

分开内存执行状态与画布持久存储，归并失败、空结果和复用信息。重启需要重新判断未完成的上下文。

<a id="detail-section-5"></a>

### 1.4 主要限制

停止返回和后台收尾分开，画布可保存但暂停中的执行缺少磁盘续跑状态。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

从独立 profile 的两路只读资料核对开始，明确最终合并是谁负责；查看原生子会话直到状态一致。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持调度、分支和同进程恢复判断，宿主兼容、停止延迟、长期效果暂未验收。

- 已检查：作者 README、包清单、源码路径 index.js、lib/tools.js、lib/executor.js、README.md、lib/spawn.js、lib/store.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Canvas 的普通只读分派、条件回路、Lead 和中止。没有运行目标插件、模型或网络工作流。
- 下一步：对相同公开参考比较人工分派与画布，检验局部失败、Lead 暂停和停止状态。

**分析版本**

- **仓库**：[Wasabi2575/dsh-workflow-canvas](https://github.com/Wasabi2575/dsh-workflow-canvas)
- **版本号**：1.7.5（[固定提交 b549d11](https://github.com/Wasabi2575/dsh-workflow-canvas/tree/b549d1138460f3800a2b97c81a6b012e4d36c18d)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

给复用回执附上对应输入版本和失效原因，可能减少误用旧证据。[Q04](#research-q04)

对相同公开参考比较人工分派与画布，检验局部失败、Lead 暂停和停止状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 874 | — | — | 18123 |
| .js | source | 26 | 26647 | 24947 | 1084 | — |
| .mjs | source | 2 | 465 | 417 | 23 | — |
| .mjs | test | 6 | 7449 | 6683 | 289 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-11），可前往 [GitHub Issues](https://github.com/Wasabi2575/dsh-workflow-canvas/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 使用者能否用画布复用两路只读资料核对与合并流程，识别失败节点并只重跑需要的分支？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 侧栏工作流怎样从编排进入真实 DSH 执行？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

反复用同一会话手派两路资料核对并汇总的人，可以先布置节点和依赖，使用宿主工具在原会话运行；人工分派也能完成同样任务，但通常需要手动保留哪路结果已完成和何时进行汇总。固定代码把运行工具装入 tools、subagents 和 sessions 服务，执行器只选择依赖已完成、未执行且不是 Lead 的节点，可在并发上限内同时发起。模型和子代理用宿主服务。

Lead 是当前主会话的交接点。调度返回 need-lead 和上游结果，主会话做完对应工作再带 leadResult 继续，并非独立的人类审批闸。已经保存的画布能减少重复编排，仍要检查上游结果和最终是否合格。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:250-259](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/index.js#L250-L259)

Host 接到真实工具注册。

<details>
<summary>查看原文（10行）</summary>

```text
        }), 'workflow-canvas: stop command');
      } catch (_e) {
        /* command registry unavailable */
      }
    });

    registerCanvasTools(ctx);
  } catch (_e) {
    /* never fail the plugin load because of the bridge */
  }
```

</details>

**依据 2 · 源码核查**：[lib/tools.js:478-496](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/tools.js#L478-L496)

执行工具依赖三项运行服务。

<details>
<summary>查看原文（19行）</summary>

```text
    ctx.inject(['tools', 'subagents', 'sessions'], (scope) => {
      try {
        scope.effect(() => scope.tools.register({
          name: 'canvas_workflow',
          description: 'Run, resume (leadResult), retry, or cancel the enabled workflow canvas.',
          parameters: {
            type: 'object',
            properties: {
              leadResult: { type: 'string', description: 'Resume paused Lead.' },
              task: { type: 'string', description: 'Override entry task.' },
              cancel: { type: 'boolean' },
              reset: { type: 'boolean' },
              retryFailed: { type: 'boolean', description: 'Reuse ok cache; re-run failed/stopped.' },
              fromNodes: { type: 'array', items: { type: 'string' } },
              clearMemory: { type: 'boolean' },
              maxParallel: { type: 'integer', minimum: 1, maximum: 8 },
            },
            additionalProperties: false,
          },
```

</details>

**依据 3 · 源码核查**：[lib/executor.js:702-728](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/executor.js#L702-L728)

依赖完成、无重复运行、并发控制。

<details>
<summary>查看原文（27行）</summary>

```text
  const launchReadyAgents = () => {
    if (isAborted() || haltedReason || inFlight.size >= MAX_PARALLEL) return;
    const candidates = runnable.filter((n) => n.kind !== 'lead'
      && !state.done.has(n.id)
      && !inFlight.has(n.id)
      && depsOf(n).every((id) => state.done.has(id)));
    let launched = 0;
    for (const node of candidates) {
      if (isAborted() || haltedReason || inFlight.size >= MAX_PARALLEL) break;
      const fb = state.loopFeedback[node.id] || null;
      const warmChildId = (fb && state.loopWarmChild[node.id]) ? state.loopWarmChild[node.id] : '';
      const loopCtx = fb ? { feedback: fb, warmChildId } : undefined;
      if (fb) delete state.loopFeedback[node.id];
      const launchAt = Date.now();
      const prevStat = state.nodeStats[node.id];
      state.nodeStats[node.id] = {
        id: node.id,
        label: node.label || node.id,
        kind: node.kind || 'agent',
        status: 'running',
        startedAt: launchAt,
        endedAt: null,
        durationMs: prevStat && typeof prevStat.durationMs === 'number' ? prevStat.durationMs : 0,
        runs: (prevStat && typeof prevStat.runs === 'number' ? prevStat.runs : 0) + 1,
        model: formatModelLabel(node.provider, node.model) || (prevStat && prevStat.model) || '',
        fallbackUsed: Boolean(prevStat && prevStat.fallbackUsed),
        sessionContinued: Boolean(prevStat && prevStat.sessionContinued),
```

</details>

**依据 4 · 源码核查**：[lib/executor.js:1268-1295](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/executor.js#L1268-L1295)

Lead 暂停回执与主会话接续。

<details>
<summary>查看原文（28行）</summary>

```text
      state.waitingLead = {
        id: leadNode.id,
        label: leadNode.label,
        role: leadNode.role || leadNode.label,
        ...(leadFbSummary ? { loopFeedback: leadFbSummary } : {}),
      };
      emitRunState('need-lead', state.waitingLead);
      return {
        status: 'need-lead',
        node: {
          label: leadNode.label,
          role: leadNode.role || leadNode.label,
          needs: depsOf(leadNode).map((id) => byId.get(id).label),
          ...(mergedLeadRefs ? { refs: mergedLeadRefs } : {}),
          ...(leadFbSummary ? { loopFeedback: leadFbSummary } : {}),
        },
        results: state.results,
        labels: state.labels,
        failed: Object.values(state.failed),
        emptyOutputs: Object.values(state.emptyOutputs),
        decisions: Object.values(state.decisions),
        branchSkipped: branchSkippedList(),
        ...(loopMeta.length ? { loops: buildLoopProgressList() } : {}),
        ...(state.loopExhausted.length ? { loopExhausted: state.loopExhausted } : {}),
        sessions: leadSessions,
        hint: (fallbackNotice ? fallbackNotice + ' ' : '')
          + '这一步由你（Lead 本体）完成。完成后再次调用本工具，把结果放进 leadResult 继续；若需取消本次流程可传 cancel: true，若需从头重跑可传 reset: true。',
      };
```

</details>

**依据 5 · 作者声明**：[README.md:12-15](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/README.md#L12-L15)

作者把独立分支并行和侧栏作为用途。

```text
- **Real parallelism**: Independent nodes run concurrently (default 4, configurable 1–8 under `⋯`), and newly unblocked downstream nodes start the instant their inputs finish.
- **Conditional branching & controlled retry loops**: Drop a **Condition** node anywhere to route downstream (`✓ Yes` / `✕ No` or multi-way `switch/case`), or wire a branch back upstream (or right-click selected nodes → **`↺ Create loop`**) for bounded feedback-driven retries that circuit-break to Lead when exhausted.
- **Human-in-the-loop**: Drop a **Lead** card anywhere in the flow to pause automatically for your decision before continuing.
- **Zero black box**: Click any subagent card to open its live chat transcript and inspect its exact output.
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 局部重跑和条件回路怎样限制重复工作？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

显式局部重跑先从失败、空结果或指定节点选出无效种子，沿前向边删除依赖节点的结果和相关分支决定；未受影响的完成节点仍可复用。条件选到控制回边时以回边次数和全局次数共同限制重试，并会清理回路成员状态，产生可报告的轮次。这个规则减少不必要的重复模型调用，但若真实外部输入不在计划快照的判断内，复用的结果可能陈旧。

传输类错误的自动退避重试在此路径限定只读 minimal 和 condition；仍要区分设置的节点级重跑、回路和其他模型错误处理。写入类任务已经发生的变化不能由图中的重试、剪枝或标记滚回。

#### 证据与依据

**依据 1 · 源码核查**：[lib/executor.js:414-449](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/executor.js#L414-L449)

按依赖清除相关缓存和选择。

<details>
<summary>查看原文（36行）</summary>

```text
      // Build forward adjacency to invalidate seed nodes and all their downstream dependents.
      const fwd = new Map();
      for (const e of forwardEdgesOf(plan.edges || [])) {
        if (!e || !e.from || !e.to) continue;
        if (!fwd.has(e.from)) fwd.set(e.from, []);
        fwd.get(e.from).push(e.to);
      }
      const seeds = new Set();
      if (wantRetryFailed) {
        for (const id of Object.keys(state.failed)) seeds.add(id);
        for (const id of Object.keys(state.emptyOutputs)) seeds.add(id);
      }
      for (const id of resolvedFromIds) seeds.add(id);
      const invalid = new Set(seeds);
      const q = Array.from(seeds);
      for (let i = 0; i < q.length; i += 1) {
        for (const next of fwd.get(q[i]) || []) {
          if (!invalid.has(next)) { invalid.add(next); q.push(next); }
        }
      }
      for (const id of invalid) {
        state.done.delete(id);
        state.pruned.delete(id);
        delete state.results[id];
        delete state.labels[id];
        delete state.failed[id];
        delete state.emptyOutputs[id];
        delete state.decisions[id];
        delete state.nodeStats[id];
      }
      for (const e of plan.edges || []) {
        if (e && invalid.has(e.from)) state.blockedEdges.delete(edgeKey(e));
      }
      state.fallbackLinks = state.fallbackLinks.filter((fl) => !invalid.has(fl.from) && !invalid.has(fl.to));
      reusedIds = Array.from(state.done).filter((id) => !state.pruned.has(id));
      state.reusedIds = reusedIds;
```

</details>

**依据 2 · 源码核查**：[lib/executor.js:954-978](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/executor.js#L954-L978)

匹配分支且在限额内才进入回路。

<details>
<summary>查看原文（25行）</summary>

```text
        const matchedSet = new Set(matchedIds);
        const outEdges = (plan.edges || []).filter((e) => e && e.from === node.id);
        const matchedEdges = outEdges.filter((e) => {
          const edgeBranch = normalizeBranch(e.branch) || branches[0].id;
          return matchedSet.has(edgeBranch);
        });
        const matchedLoopEdges = matchedEdges.filter((e) => isLoopEdge(e));
        const matchedForwardEdges = matchedEdges.filter((e) => !isLoopEdge(e));

        if (matchedLoopEdges.length > 0) {
          // Loop priority: when a condition matches a controlled loop back-edge,
          // execute the retry reset (if within bounds) instead of advancing forward branches.
          const le = matchedLoopEdges[0];
          const leKey = edgeKey(le);
          const maxIter = normalizeMaxIterations(le.maxIterations);
          const used = state.loopCounts[leKey] || 0;
          const members = loopMemberIds(runnable, plan.edges, le);
          if (!state.loopHistory[leKey]) state.loopHistory[leKey] = [];
          state.loopHistory[leKey].push({
            round: used + 1,
            reason: reason || '未达预期',
            sourceLabel: node.label,
            targetLabel: labelOf.get(le.to) || le.to,
          });
          if (used < maxIter && state.totalLoops < MAX_GLOBAL_LOOPS && members.size > 0) {
```

</details>

**依据 3 · 源码核查**：[lib/executor.js:988-1005](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/executor.js#L988-L1005)

回路会员的结果和状态被重新置待处理。

<details>
<summary>查看原文（18行）</summary>

```text
            const nextRetry = used + 1;
            state.loopCounts[leKey] = nextRetry;
            state.totalLoops += 1;
            for (const mid of members) {
              state.done.delete(mid);
              state.pruned.delete(mid);
              delete state.results[mid];
              delete state.failed[mid];
              delete state.emptyOutputs[mid];
              delete state.decisions[mid];
              state.nodeAttempts[mid] = { retry: nextRetry, max: maxIter };
              // Preserve cumulative durationMs and runs across loop rounds while marking pending for the next launch.
              if (state.nodeStats[mid]) {
                state.nodeStats[mid] = { ...state.nodeStats[mid], status: 'pending', startedAt: null, endedAt: null };
              }
            }
            for (const e of plan.edges || []) {
              if (e && members.has(e.from)) state.blockedEdges.delete(edgeKey(e));
```

</details>

**依据 4 · 源码核查**：[lib/spawn.js:333-349](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/spawn.js#L333-L349)

这条自动退避只给特定只读节点。

<details>
<summary>查看原文（17行）</summary>

```text
  // Safe single transient-error backoff retry strictly for read-only nodes (`minimal` / `condition`)
  // on post-start transient failures (429/502/503/504/timeout). Never auto-retry writable standard
  // agents (which may have side effects) or `activation-failed` (which feeds the circuit breaker).
  const isReadOnly = node.kind === 'condition' || node.preset === 'minimal';
  let transientRetried = false;
  if (!first.ok && isReadOnly && first.reason !== 'activation-failed' && first.reason !== 'aborted' && isTransientFailure(first)) {
    transientRetried = true;
    const retryDelayMs = typeof plan.__transientDelayMs === 'number' ? plan.__transientDelayMs : 600;
    await delayWithSignal(retryDelayMs, signal);
    if (signal && signal.aborted) {
      return { ok: false, empty: false, reason: 'aborted', text: '已取消', childId: first.childId || '', modelUsed: primaryModel, fallbackUsed: false, sessionContinued: false };
    }
    const transientRetry = await spawnOnce(scope, plan, node, results, parent, signal, droppedReasoning ? { dropReasoning: true } : undefined, undefined, sid, failedMap, prunedSet, loopCtx, activeRec);
    if (signal && signal.aborted) return transientRetry;
    if (transientRetry.ok || transientRetry.errorDetail || !first.errorDetail) {
      first = transientRetry;
    }
```

</details>

#### 缺口

- 未做相同文件与宿主的局部重跑观察。
  **影响**：缓存保留的结果仍需人工核对适用范围。
  **进一步探讨**：用确定性只读参考制造一项普通失败，比较全量与局部重跑输出。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 停止或宿主重启后保留哪些状态？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

停止时会中止本地运行控制器并逐个向已跟踪子代理发出宿主中断；针对整个子代理树的收尾采用尽力方式，代码明确不等其完成再返回。因此停止回执是已请求与局部状态处理，不等同于所有后代已退出。遇到熔断，先停发新作业、等已启动的同批收尾后再保存摘要和失败列表。

本地 Store 只保存画布、子会话 ID 和预设，持久化失败可忽略；未看到正在等待 Lead 的执行状态存入该文件。尝试在宿主重启后传入旧 Lead 结果会由无可恢复状态分支拒绝。首次要核对宿主服务并设置图及并发，持续成本是子代理模型资源、失败核查和缓存失效，按任务时长未测。

#### 证据与依据

**依据 1 · 源码核查**：[lib/executor.js:47-87](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/executor.js#L47-L87)

中断下游并异步发起宿主清理，不保证收尾结束。

<details>
<summary>查看原文（41行）</summary>

```text
export function abortSessionRun(scope, sessionId, rootAgent, opts) {
  const sid = sessionId !== undefined && sessionId !== null ? String(sessionId) : '';
  if (!sid) return { stopped: false, wasRunning: false, wasWaiting: false };
  const allowCancelRoot = !(opts && opts.cancelRootTurn === false);

  const active = activeRunBySession.get(sid);
  const wasRunning = Boolean(active);
  const childIds = active && active.childIds ? Array.from(active.childIds) : [];
  if (active) {
    try { active.ctrl.abort('user-stop'); } catch (_e) { /* ignore */ }
    activeRunBySession.delete(sid);
  }

  // Interrupt every tracked live child immediately via DSH's native subagents.interrupt API.
  const subagents = resolveService(scope, 'subagents');
  if (subagents && typeof subagents.interrupt === 'function') {
    for (const cid of childIds) {
      try { subagents.interrupt(cid, { kind: 'user' }); } catch (_e) { /* best-effort */ }
    }
  }

  // Resolve the exact root Agent (from command invocation or `scope.agents.get(sid)`)
  // to drain the entire descendant subagent tree and cancel any active root turn.
  let targetAgent = rootAgent || null;
  if (!targetAgent) {
    const agentsSvc = resolveService(scope, 'agents');
    if (agentsSvc && typeof agentsSvc.get === 'function') {
      try { targetAgent = agentsSvc.get(sid) || null; } catch (_e) { targetAgent = null; }
    }
  }
  if (targetAgent) {
    if (subagents && typeof subagents.drainDescendants === 'function') {
      try {
        // Fire-and-forget teardown so `/canvas-stop` returns immediately to the UI even if a remote provider stalls.
        Promise.resolve(subagents.drainDescendants([targetAgent])).catch(() => {});
      } catch (_e) { /* best-effort */ }
    }
    const agentActive = targetAgent.status === 'running' || Boolean(targetAgent.running);
    if (allowCancelRoot && (wasRunning || agentActive) && typeof targetAgent.cancel === 'function') {
      try { targetAgent.cancel({ kind: 'user' }, { keepInbox: true }); } catch (_e) { /* best-effort */ }
    }
```

</details>

**依据 2 · 源码核查**：[lib/executor.js:794-818](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/executor.js#L794-L818)

熔断后等待同批已启动节点收尾。

<details>
<summary>查看原文（25行）</summary>

```text
    }
    // On circuit-break halt, stop launching new downstream waves immediately,
    // but let already in-flight siblings settle so no orphan promises or partial
    // results are dropped before returning the halted report.
    if (haltedReason && inFlight.size === 0) {
      state.endedAt = Date.now();
      state.haltedReason = haltedReason;
      snapshotLastRun(true);
      emitRunState('halted', null, haltedReason);
      if (sid && runBySession.get(sid) === state) runBySession.delete(sid);
      saveStore();
      return {
        status: 'halted',
        error: haltedReason + '（放开权限后可调用 canvas_workflow({ retryFailed: true }) 只重跑失败与未完成节点）',
        results: state.results,
        labels: state.labels,
        failed: Object.values(state.failed),
        emptyOutputs: Object.values(state.emptyOutputs),
        decisions: Object.values(state.decisions),
        branchSkipped: branchSkippedList(),
        ...(loopMeta.length ? { loops: buildLoopProgressList() } : {}),
        ...(state.loopExhausted.length ? { loopExhausted: state.loopExhausted } : {}),
        reused,
        skipped,
      };
```

</details>

**依据 3 · 源码核查**：[lib/store.js:40-94](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/store.js#L40-L94)

持久文件字段和 best-effort 分支。

<details>
<summary>查看原文（55行）</summary>

```text
function storePath() {
  const home = process.env.DSH_PROFILE_DIR;
  if (!home) return undefined;
  return join(home, '.workflow-canvas-state.json');
}

export function loadStore() {
  const path = storePath();
  if (!path) return;
  try {
    const raw = readFileSync(path, 'utf8');
    const doc = JSON.parse(raw);
    if (doc && doc.canvas && typeof doc.canvas === 'object') {
      for (const [sid, payload] of Object.entries(doc.canvas)) {
        touchMapLRU(canvasBySession, sid, payload, MAX_STORED_SESSIONS);
      }
    }
    if (doc && doc.children && typeof doc.children === 'object') {
      for (const [node, child] of Object.entries(doc.children)) {
        touchMapLRU(childByNode, node, child, MAX_CHILD_SLOTS);
      }
    }
    if (doc && doc.presets && typeof doc.presets === 'object') {
      const cleanPresets = sanitizePresetCatalog(doc.presets);
      presetsByName.clear();
      for (const [name, preset] of Object.entries(cleanPresets)) {
        touchMapLRU(presetsByName, name, preset, MAX_STORED_PRESETS);
      }
    }
    lastSavedStorePath = path;
    lastSavedStoreJson = raw;
  } catch (_e) {
    /* no store yet, or unreadable: start clean */
  }
}

export function saveStore() {
  const path = storePath();
  if (!path) return;
  try {
    pruneMapLRU(canvasBySession, MAX_STORED_SESSIONS);
    pruneMapLRU(childByNode, MAX_CHILD_SLOTS);
    pruneMapLRU(presetsByName, MAX_STORED_PRESETS);
    const json = JSON.stringify({
      canvas: Object.fromEntries(canvasBySession),
      children: Object.fromEntries(childByNode),
      presets: Object.fromEntries(presetsByName),
    });
    if (path === lastSavedStorePath && json === lastSavedStoreJson) return;
    writeFileAtomic(path, json);
    lastSavedStorePath = path;
    lastSavedStoreJson = json;
  } catch (_e) {
    /* persistence is best-effort */
  }
```

</details>

**依据 4 · 源码核查**：[lib/executor.js:475-487](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/executor.js#L475-L487)

Lead 恢复绑定同计划，旧恢复请求可能被拒绝。

<details>
<summary>查看原文（13行）</summary>

```text
  if (!wantPartial && state && state.waitingLead && state.sig !== sig) {
    const rec = reconcilePausedLeadState(state.effectivePlan, { enabled: true, plan }, state);
    if (rec.preserved) {
      state = rec.state;
      if (sid) runBySession.set(sid, state);
    }
  }

  const resumedPausedLead = Boolean(!wantPartial && opts.reset !== true && state && state.waitingLead && state.sig === sig);
  if (typeof opts.leadResult === 'string' && !resumedPausedLead) {
    return {
      error: '当前会话没有可恢复的暂停中 Lead 步骤（可能画布上游/总任务/全局参考已变更、暂停已取消或宿主已重启）。请去掉 leadResult 后重新调用 canvas_workflow 从头执行。',
    };
```

</details>

#### 缺口

- 没有真实宿主的节点退出及重启检查。
  **影响**：当前不能说画布提供可靠跨进程续跑。
  **进一步探讨**：在无副作用任务验证中止后子代理终态、重新打开画布与先前暂停状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪类可观测回执可以证明画布比人工分派更有用？

**研究主题**：新假设与验证、采用判断

#### 完整回答

本轮建议在隔离配置试同一项两路只读核对，要求两支都能回看自己的证据、Lead 合并稿明确哪些结果复用及哪些仍需补查；一支无结果或上下文已经变化时回到原生子会话，并手工复核结论。较长、有写入权限和依赖外部服务的流程需要更严格的停止和恢复验收。

可以检验给被复用节点显示输入版本和失效原因的方案。当前引擎报告被复用节点，但重新判断的依据主要在计划状态和依赖失效。对照同一组资料，故意更换一项公开参考或使一项返回空结果，比较人工分派、现有画布和带来源回执方案的无效复用频率、质量和等待时间。如果只增加阅读负担或不能解释缓存即不采用建议。

#### 证据与依据

**依据 1 · 源码核查**：[lib/executor.js:414-449](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/executor.js#L414-L449)

现有失效逻辑与已复用 ID 输出。

<details>
<summary>查看原文（36行）</summary>

```text
      // Build forward adjacency to invalidate seed nodes and all their downstream dependents.
      const fwd = new Map();
      for (const e of forwardEdgesOf(plan.edges || [])) {
        if (!e || !e.from || !e.to) continue;
        if (!fwd.has(e.from)) fwd.set(e.from, []);
        fwd.get(e.from).push(e.to);
      }
      const seeds = new Set();
      if (wantRetryFailed) {
        for (const id of Object.keys(state.failed)) seeds.add(id);
        for (const id of Object.keys(state.emptyOutputs)) seeds.add(id);
      }
      for (const id of resolvedFromIds) seeds.add(id);
      const invalid = new Set(seeds);
      const q = Array.from(seeds);
      for (let i = 0; i < q.length; i += 1) {
        for (const next of fwd.get(q[i]) || []) {
          if (!invalid.has(next)) { invalid.add(next); q.push(next); }
        }
      }
      for (const id of invalid) {
        state.done.delete(id);
        state.pruned.delete(id);
        delete state.results[id];
        delete state.labels[id];
        delete state.failed[id];
        delete state.emptyOutputs[id];
        delete state.decisions[id];
        delete state.nodeStats[id];
      }
      for (const e of plan.edges || []) {
        if (e && invalid.has(e.from)) state.blockedEdges.delete(edgeKey(e));
      }
      state.fallbackLinks = state.fallbackLinks.filter((fl) => !invalid.has(fl.from) && !invalid.has(fl.to));
      reusedIds = Array.from(state.done).filter((id) => !state.pruned.has(id));
      state.reusedIds = reusedIds;
```

</details>

**依据 2 · 源码核查**：[lib/tools.js:628-648](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/tools.js#L628-L648)

面向主会话报告复用和汇总交接。

<details>
<summary>查看原文（21行）</summary>

```text
              if (v.status === 'done') {
                const skip = Array.isArray(v.skipped) && v.skipped.length
                  ? '\n\n已跳过（未连线）：' + v.skipped.join('、')
                  : '';
                const reusedNote = Array.isArray(v.reused) && v.reused.length
                  ? '\n\n已复用上次成功缓存（未重复消耗）：' + v.reused.join('、')
                  : '';
                if (v.finalLead) {
                  const fl = v.finalLead;
                  const refsBlock = Array.isArray(fl.refs) && fl.refs.length
                    ? '\n参考资料 / 约束：\n' + fl.refs.map((r) => '- ' + r).join('\n')
                    : '';
                  const handed = Array.isArray(v.sessions) ? v.sessions.filter((s) => s && s.childId) : [];
                  const handover = handed.length
                    ? '\n\n可用会话（session 连线）：' + handed.map((s) => s.label + ' → ' + s.childId).join('；')
                      + '\n如需局部追问或返工，可直接给对应子代理发消息。'
                    : '';
                  return [{
                    type: 'text',
                    text: '所有子代理已完成，现在进入终审 Lead 步骤「' + fl.label + '」：' + fl.role
                      + '\n需要用到：' + ((fl.needs && fl.needs.length) ? fl.needs.join('、') : '（无上游）')
```

</details>

**依据 3 · 源码核查**：[lib/executor.js:820-847](https://github.com/Wasabi2575/dsh-workflow-canvas/blob/b549d1138460f3800a2b97c81a6b012e4d36c18d/lib/executor.js#L820-L847)

正常完成仍携带失败、空结果和分支清单。

<details>
<summary>查看原文（28行）</summary>

```text
    const remaining = runnable.filter((n) => !state.done.has(n.id));
    if (!remaining.length) {
      state.endedAt = Date.now();
      snapshotLastRun(false);
      emitRunState('done', null);
      if (sid && runBySession.get(sid) === state) runBySession.delete(sid);
      saveStore();
      return {
        status: 'done',
        results: state.results,
        labels: state.labels,
        failed: Object.values(state.failed),
        emptyOutputs: Object.values(state.emptyOutputs),
        decisions: Object.values(state.decisions),
        branchSkipped: branchSkippedList(),
        ...(loopMeta.length ? { loops: buildLoopProgressList() } : {}),
        ...(state.loopExhausted.length ? { loopExhausted: state.loopExhausted } : {}),
        reused,
        skipped,
      };
    }

    launchReadyAgents();

    if (inFlight.size > 0) {
      const raceHit = await Promise.race([...inFlight.values(), abortPromise]);
      if ((raceHit && raceHit.__aborted) || isAborted()) {
        return finishAborted();
```

</details>

#### 缺口

- 未知使用者是否经常误读复用，以及本机同任务的工时与模型用量。
  **影响**：增量设计没有实测收益。
  **进一步探讨**：用同一只读任务、相同模型和合格证据标准计时和复核。

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

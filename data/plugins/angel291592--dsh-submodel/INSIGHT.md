# DSH Submodel

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[598b299](https://github.com/angel291592/dsh-submodel/tree/598b299cbbc490d339a9bd7a0760847a23672a3e)

<!-- BEGIN META -->
[![GitHub ★ 55](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=55&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/angel291592/dsh-submodel) [![npm 30d 2,818](https://img.shields.io/static/v1?label=npm+30d&message=2%2C818&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-submodel) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-submodel)
<!-- END META -->

> **功能**：给 DSH 官方子代理加模型选择与受限故障转接。

> **亮点**：将执行和专家等路由配置应用到官方子代理请求，未回执时分开处理。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：监测阈值、宿主回执和实际供应商费用不同，重试也会额外调用。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 谁获得模型委派，如何择路？](#detail-section-11)
  - [Q02 · 失败何时可以进入备选模型？](#detail-section-12)
  - [Q03 · 何时试用，何时回原生？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：将独立可核验的任务委派给模型，并核对主会话与子代理开销。

在 DSH 主会话完成或手工挑子代理模型。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 任务委派 | 为主会话选择执行模型 | 宿主官方子代理可用 |
| 故障观察 | 检查子任务状态 | 不保证真实停止 |
| 备选 | 合格报错后改用备选模型 | 需预算与权限条件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与官方子代理 | 委派所需 | 执行任务 | 使用主会话 |
| 已配置模型 | 指定路由所需 | 选择执行者 | 使用宿主控制或报错 |
| 检测回执 | 重试所需 | 判断是否继续 | 人工核对 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者固定任务和模型 | 确认主及子配置 |
| 对照 | 执行同一公开摘要 | 比对路由、质量与成本 |
| 退出 | 检查回执及状态 | 无法确认则回原生 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 合适宿主和模型 | 定义能力和核对回执 | 耗时未知 |
| 持续 | 模型与重试 | 确认准确性 | 未测净收益 |
| 退出 | 保留原生选择 | 查看任务是否终止 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 选模 | 按配置解析路由 | 自动收益 |
| 失败处理 | 终态与配置判断 | 实际恢复 |
| 节省 | 可将独立工作交给另一模型 | 净费用 |

> **思考**：监测阈值、宿主回执和实际供应商费用不同，重试也会额外调用。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将执行和专家等路由配置应用到官方子代理请求，未回执时分开处理。[Q01](#research-q01) [Q02](#research-q02)

宿主保留真实执行，转接前重新确认授权与配置。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

监测阈值、宿主回执和实际供应商费用不同，重试也会额外调用。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

对照无副作用公开摘要，在实际回执上判断成本和质量。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认固定源的路由、调用及监视，未运行模型和宿主。

- 已检查：作者 README、包清单、源码路径 lib/index.js、lib/delegation.js、lib/policy.js、lib/watchdog.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的主流程、路由与看门狗；仅静态，未覆盖所有模型及团队。
- 下一步：同公开样例比较主会话、原生子代理与插件路由。

**分析版本**

- **仓库**：[angel291592/dsh-submodel](https://github.com/angel291592/dsh-submodel)
- **版本号**：1.0.2（[固定提交 598b299](https://github.com/angel291592/dsh-submodel/tree/598b299cbbc490d339a9bd7a0760847a23672a3e)）
- **版本日期**：2026-12-09（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

围绕可核对任务配置路由可能省模型工作，但必须测准确与总成本。[Q03](#research-q03)

同公开样例比较主会话、原生子代理与插件路由。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 1659 | — | — | 24794 |
| .js | source | 8 | 3167 | 2459 | 511 | — |
| .mjs | source | 1 | 748 | 648 | 54 | — |
| .mjs | test | 2 | 3254 | 2980 | 182 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/angel291592/dsh-submodel/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/angel291592/dsh-submodel/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/angel291592/dsh-submodel/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对模型路由、失败和采用条件。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁获得模型委派，如何择路？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

经常在 DSH 把可核对工作分出去的人，通常手工选择子代理和模型。插件仅为主会话注册插件委派工具，检查调用身份后把请求转给宿主官方工具。显式路由须给出完整 provider 与 model；未指定时根据主路由模式继承或选择配置好的执行模型。缺执行模型时明确失败。能力组是配置选择，源码没有证明自动按账单最低或自动识别工作难度。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:287-305](https://github.com/angel291592/dsh-submodel/blob/598b299cbbc490d339a9bd7a0760847a23672a3e/lib/index.js#L287-L305)

主会话挂委派和配置入口。

<details>
<summary>查看原文（19行）</summary>

```text
        // ④ 只有顶层注册统一委派入口（子代不再有委派能力）。
        if (callerRole === 'root') {
          const watchdog = installWatchdog({ ctx, parent: agent, config, nativeDefinition, modelGroups: snapshot.modelGroups });
          if (watchdog) disposers.push(watchdog.dispose);
          disposers.push(tools.register(createDelegateTool({
            ctx: agent.ctx,
            nativeDefinition,
            executor: snapshot.executor,
            experts: snapshot.experts,
            modelGroups: snapshot.modelGroups,
            economyRoutes: snapshot.economyRoutes,
            watchdog,
            logger: ctx.logger,
          })));
          if (autoConfigure) {
            disposers.push(tools.register(createSetupTool({ ctx, config, logger: ctx.logger }), {
              when: () => !executorConfigured(config),
            }));
          }
```

</details>

**依据 2 · 源码核查**：[lib/delegation.js:215-252](https://github.com/angel291592/dsh-submodel/blob/598b299cbbc490d339a9bd7a0760847a23672a3e/lib/delegation.js#L215-L252)

身份、路由与真正转给宿主。

<details>
<summary>查看原文（38行）</summary>

```text
    async execute(args, exec) {
      const caller = resolveCallerRole(exec);
      if (!caller.ok) throw new Error('This delegation needs an active main conversation.');
      if (caller.role !== 'root') throw new Error('Only the main conversation can delegate work.');

      const accepted = caller.header?.config ?? caller.agent.options ?? {};
      const route = {
        provider: typeof accepted.provider === 'string' ? accepted.provider : '',
        model: typeof accepted.model === 'string' ? accepted.model : '',
      };
      const mode = modeForRoute(route, routingPolicy);
      const resolved = resolveDelegationArgs(args, mode, executor, modelGroups);
      if (!resolved.ok) {
        throw new Error(classifyExplicitRoute(args).kind === 'invalid'
          ? 'To select a model, provide both its provider and model.'
          : 'Choose an execution model in the plugin settings or run the setup tool.');
      }

      const childRoute = resolved.applied === 'inherit' ? route : resolved.args;
      const childKey = routeKey(childRoute);
      const explicitExpert = resolved.applied === 'explicit' && experts.some(expert => routeKey(expert) === childKey);
      const isExecutor = modelGroups ? modelGroups.executors.some(model => routeKey(model) === childKey)
        : childKey === routeKey(executor);
      const tier = explicitExpert ? 'expert' : isExecutor ? 'executor' : undefined;
      let ticket;
      try { ticket = watchdog?.begin(resolved.args, childRoute, tier, exec); }
      catch { logger?.warn?.('dsh-submodel: monitoring could not start'); }
      let receipt;
      try {
        const nested = buildNestedCall(exec, ticket?.args ?? resolved.args);
        let batch;
        try { batch = await ctx.tools.execute(nested); }
        catch {
          throw new Error('Delegation could not start. Check the subagent panel before trying again.');
        }
        const inner = resultOfNestedCall(batch, nested.calls[0].id);
        if (inner === undefined) {
          throw new Error('Delegation returned no confirmation. Check the subagent panel before trying again.');
```

</details>

**依据 3 · 源码核查**：[lib/policy.js:236-265](https://github.com/angel291592/dsh-submodel/blob/598b299cbbc490d339a9bd7a0760847a23672a3e/lib/policy.js#L236-L265)

显式路由、继承、执行模型。

<details>
<summary>查看原文（30行）</summary>

```text
export function resolveDelegationArgs(args, mode, executor, modelGroups) {
  const route = classifyExplicitRoute(args);
  if (route.kind === 'invalid') return { ok: false, reason: route.reason };
  // 派生新对象：原 exec/arguments 由 tools runtime 冻结，改不得。
  const next = { ...args };
  if (isEffortMarker(next.reasoning_effort)) delete next.reasoning_effort;
  if (route.kind === 'pair') {
    const configured = configuredRowEffort(modelGroups, route);
    if (configured !== undefined &&
        (next.reasoning_effort === undefined || next.reasoning_effort === null || next.reasoning_effort === '')) {
      next.reasoning_effort = configured;
    }
    return { ok: true, args: next, applied: 'explicit' };
  }
  if (mode !== MODE_BOSS) {
    return { ok: true, args: next, applied: 'inherit' };
  }
  if (executor === undefined || executor === null || !executor.provider || !executor.model) {
    return { ok: false, reason: 'boss-mode delegation has no configured executor route (config.executor.provider/model is required)' };
  }
  next.provider = executor.provider;
  next.model = executor.model;
  if (next.reasoning_effort === undefined || next.reasoning_effort === null || next.reasoning_effort === '') {
    // Empty in the stored executor means the selected model's own default.
    const effort = executor.reasoningEffort ?? 'max';
    if (effort === '') delete next.reasoning_effort;
    else next.reasoning_effort = effort;
  }
  return { ok: true, args: next, applied: 'executor' };
}
```

</details>

#### 缺口

- 未在宿主观察各组合和模型。
  **影响**：无法预先承诺质量或费用。
  **进一步探讨**：在隔离会话对照实际路由、回执与交付。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 失败何时可以进入备选模型？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

发起成功有宿主回执，缺回执时提示先检查面板。看门狗重试要求处于相应模式、当前级别允许、重试次数与累计量仍在阈内；它复核当前路由组、工具身份及宿主允许模型。重试在接受且终止的记录并符合相应条件时才安排。预算是程序检查和干预线，不能当作供应商结算硬上限。自动重试不应重放已存在外部副作用的任务。

#### 证据与依据

**依据 1 · 源码核查**：[lib/delegation.js:239-252](https://github.com/angel291592/dsh-submodel/blob/598b299cbbc490d339a9bd7a0760847a23672a3e/lib/delegation.js#L239-L252)

缺启动或回执需要核对。

<details>
<summary>查看原文（14行）</summary>

```text
      let ticket;
      try { ticket = watchdog?.begin(resolved.args, childRoute, tier, exec); }
      catch { logger?.warn?.('dsh-submodel: monitoring could not start'); }
      let receipt;
      try {
        const nested = buildNestedCall(exec, ticket?.args ?? resolved.args);
        let batch;
        try { batch = await ctx.tools.execute(nested); }
        catch {
          throw new Error('Delegation could not start. Check the subagent panel before trying again.');
        }
        const inner = resultOfNestedCall(batch, nested.calls[0].id);
        if (inner === undefined) {
          throw new Error('Delegation returned no confirmation. Check the subagent panel before trying again.');
```

</details>

**依据 2 · 源码核查**：[lib/watchdog.js:370-387](https://github.com/angel291592/dsh-submodel/blob/598b299cbbc490d339a9bd7a0760847a23672a3e/lib/watchdog.js#L370-L387)

复核执行配置及预算。

<details>
<summary>查看原文（18行）</summary>

```text
  function validRetry(job, candidate) {
    if (!valid(job) || job.budgetReached) return false;
    const active = readWatchdog(config);
    if (active.mode !== 'retry' || !active.tiers.includes(job.tier) || job.used > active.maxRetries ||
        job.total >= active.warnTokens) return false;
    const currentGroups = readModelGroups(config);
    if (job.grouped) {
      if (!sameGroupOrder(modelGroups, currentGroups, job.tier)) return false;
    } else {
      const currentChain = (readLive(config, 'fallbacks') ?? []).find(row => samePair(row.primary, job.initial))?.alternatives;
      if (currentGroups || candidate.provider !== job.initial.provider || !samePair(currentChain?.[job.used - 1], candidate)) return false;
    }
    if (ctx.tools.executable?.('subagent', parent) !== nativeDefinition || !routeRecorded(candidate)) return false;
    try {
      const host = ctx.get('settings')?.describe().find(row => row.ns === HOST_SELECTION_ENTRY_ID)?.value;
      return host?.enabled === true && host.allowedModels.some(row => samePair(row, candidate));
    } catch { return false; }
  }
```

</details>

**依据 3 · 源码核查**：[lib/watchdog.js:434-458](https://github.com/angel291592/dsh-submodel/blob/598b299cbbc490d339a9bd7a0760847a23672a3e/lib/watchdog.js#L434-L458)

基于终止状态决定是否继续。

<details>
<summary>查看原文（25行）</summary>

```text
  function settle(attempt) {
    if (!attempt.accepted || !attempt.ended || attempt.status === 'terminal') return;
    attempt.status = 'terminal';
    const job = attempt.job;
    const candidate = job.candidates[job.used];
    if (!valid(job) || !matchesEnd(attempt) || job.policy.mode !== 'retry' || job.budgetReached ||
        job.used >= job.policy.maxRetries || !candidate) {
      clear(job);
      return;
    }
    job.total += attempt.usage;
    if (!Number.isSafeInteger(job.total) || job.total >= job.policy.warnTokens) {
      clear(job);
      return;
    }
    job.used++;
    dropAttempt(attempt);
    // Keep only the prior generation id during the async decision.
    job.previous = attempt;
    released.set(attempt.id, attempt);
    attempt.releaseTimer = clock.setTimeout(() => clear(job), LIMITS.release);
    void retry(job, attempt, candidate).finally(() => {
      if (job.previous === attempt) job.previous = undefined;
      dropAttempt(attempt);
    });
```

</details>

#### 缺口

- 未运行真实超时、失败和费用累计。
  **影响**：运行可能残留状态或产生额外调用。
  **进一步探讨**：用无副作用模拟任务核对失败与停止。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时试用，何时回原生？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

维护者可在隔离项目用可独立核对的公开资料摘要作对照，不做文件和外部变更。与主模型手工执行或原生子代理选择比较最终准确性、人工复核、调用数量和实际费用。需要宿主支持并准备有效模型配置。若无法追到实际路由、成本超过收益或模型输出不合格，直接用宿主模型选择或主会话。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:24-39](https://github.com/angel291592/dsh-submodel/blob/598b299cbbc490d339a9bd7a0760847a23672a3e/package.json#L24-L39)

实际宿主门槛。

<details>
<summary>查看原文（16行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "immediately": true,
      "inject": ["@deepseek-ai/dsh-client-ui-plugin-manager"]
    }
  },
  "engines": {
    "dsh": ">=0.2.2-rc.5"
  },
  "peerDependencies": {
    "@deepseek-ai/schemastery": ">=3.18.4 <4.0.0"
  },
```

</details>

**依据 2 · 源码核查**：[lib/index.js:308-320](https://github.com/angel291592/dsh-submodel/blob/598b299cbbc490d339a9bd7a0760847a23672a3e/lib/index.js#L308-L320)

未启用宿主模型选择时策略段分支。

<details>
<summary>查看原文（13行）</summary>

```text
        textResolvers.set(agent, (resolved, toolSet) => {
          const visibleTools = toolSet === undefined ? [] : [
            'list_agents', 'send_message', 'wait_agent', 'interrupt_agent', 'list_subagent_models',
          ].filter(name => ctx.tools.get(name, agent, toolSet) !== undefined);
          const renderContext = { ...snapshot, visibleTools };
          if (callerRole === 'child') return routingTextFor('child', undefined, renderContext);
          if (ctx.tools.get(toolName, agent, toolSet) === undefined) {
            if (!informedNoModelSelection.has(agent)) {
              informedNoModelSelection.add(agent);
              ctx.logger.info(
                'dsh-submodel: 本会话未启用官方 subagent 模型选择，策略段不渲染；请在设置中启用 subagent-model-selection',
              );
            }
```

</details>

**依据 3 · 源码核查**：[lib/policy.js:236-265](https://github.com/angel291592/dsh-submodel/blob/598b299cbbc490d339a9bd7a0760847a23672a3e/lib/policy.js#L236-L265)

路由选择能单独测。

<details>
<summary>查看原文（30行）</summary>

```text
export function resolveDelegationArgs(args, mode, executor, modelGroups) {
  const route = classifyExplicitRoute(args);
  if (route.kind === 'invalid') return { ok: false, reason: route.reason };
  // 派生新对象：原 exec/arguments 由 tools runtime 冻结，改不得。
  const next = { ...args };
  if (isEffortMarker(next.reasoning_effort)) delete next.reasoning_effort;
  if (route.kind === 'pair') {
    const configured = configuredRowEffort(modelGroups, route);
    if (configured !== undefined &&
        (next.reasoning_effort === undefined || next.reasoning_effort === null || next.reasoning_effort === '')) {
      next.reasoning_effort = configured;
    }
    return { ok: true, args: next, applied: 'explicit' };
  }
  if (mode !== MODE_BOSS) {
    return { ok: true, args: next, applied: 'inherit' };
  }
  if (executor === undefined || executor === null || !executor.provider || !executor.model) {
    return { ok: false, reason: 'boss-mode delegation has no configured executor route (config.executor.provider/model is required)' };
  }
  next.provider = executor.provider;
  next.model = executor.model;
  if (next.reasoning_effort === undefined || next.reasoning_effort === null || next.reasoning_effort === '') {
    // Empty in the stored executor means the selected model's own default.
    const effort = executor.reasoningEffort ?? 'max';
    if (effort === '') delete next.reasoning_effort;
    else next.reasoning_effort = effort;
  }
  return { ok: true, args: next, applied: 'executor' };
}
```

</details>

#### 缺口

- 未测质量、费用和采用规模。
  **影响**：不能承诺比主会话便宜。
  **进一步探讨**：在几份公开样本比较准确率和调用费用。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

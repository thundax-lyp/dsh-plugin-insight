# DSH Custom Tool

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[7cb9564](https://github.com/omdsh-dev/dsh-custom-tool/tree/7cb95649dca9b380c9a30af96bdbef87a76a2259)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/omdsh-dev/dsh-custom-tool)
<!-- END META -->

> **功能**：为经审查的自有函数提供 DSH 注册、工作区保存与受控执行。

> **亮点**：[Q01](#research-q01) 把普通函数作为可管的会话工具。

> **主要限制**：[Q02](#research-q02) 审批和持久化的实际范围如何验证？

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
  - [Q01 · 插件为自有工具开发提供什么？](#detail-section-11)
  - [Q02 · 持久化、审批和运行限制在哪一层？](#detail-section-12)
  - [Q03 · 什么条件可以观察，如何退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 将常用无副作用的小型函数复用。

手工函数调用或编写独立插件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型工具 | 创建和调用经审查函数 | 正常授权与已审查函数 |
| 界面 | 工具配置 | 正常授权与已审查函数 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 设置与工具注册 | 是 | 挂载函数 | 回手工 |
| 已审查无副作用工具 | 是 | 限制试用风险 | 停止执行 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 在独立环境用无副作用的输入转换比对 | 与旧路径结果一致 |
| 退出 | 对照一个无副作用任务和卸载 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | worker 与本机模型 | 环境核对和对照 | 实际投入未测 |
| 退出 | 全局或工作区定义 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 把普通函数作为可管的会话工具。 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 审批和持久化的实际范围如何验证？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把普通函数作为可管的会话工具。

设置和模型创建通道独立，按作用域登记并在 worker 执行。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 审批和持久化的实际范围如何验证？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 对照一个无副作用任务和卸载

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/executor.ts、src/index.ts、src/model-tools.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[omdsh-dev/dsh-custom-tool](https://github.com/omdsh-dev/dsh-custom-tool)
- **版本号**：0.1.2（[固定提交 7cb9564](https://github.com/omdsh-dev/dsh-custom-tool/tree/7cb95649dca9b380c9a30af96bdbef87a76a2259)）
- **版本日期**：2026-08-16（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 小型函数复用可以减少人工切换。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 269 | — | — | 3218 |
| .js | source | 9 | 164426 | 81450 | 69982 | — |
| .mjs | source | 5 | 177 | 126 | 35 | — |
| .ts | source | 27 | 2170 | 1590 | 443 | — |
| .tsx | source | 6 | 501 | 414 | 42 | — |
| .ts | test | 12 | 1040 | 898 | 10 | — |
| .tsx | test | 1 | 75 | 66 | 4 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-custom-tool/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-custom-tool/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/omdsh-dev/dsh-custom-tool/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 7cb95649dca9b380c9a30af96bdbef87a76a2259，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件为自有工具开发提供什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

用户可将自有的普通数据转换函数存为 DSH 工具，经宿主注册后在对应会话使用。插件监听设置和会话事件更新注册。相较编写完整外部插件，增量是较小的工具生命周期与设置入口。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:34-45](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/package.json#L34-L45)

根 bundle 与 Web 服务

<details>
<summary>查看原文（12行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-slots"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:4-6](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/cordis.patch.yml#L4-L6)

固定挂载根工具包

```text
- insert:
    - id: dsh-custom-tool
      name: dsh-custom-tool
```

**依据 3 · 源码核查**：[src/index.ts:26-49](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/src/index.ts#L26-L49)

实际注册、修改同步与退出

<details>
<summary>查看原文（24行）</summary>

```text
export function apply(ctx: Context, config: CustomToolConfig): void {
  const scope = registerCustomToolsSettings(ctx, config)
  const registry = new CustomToolRegistry(ctx, config)
  registerModelTools(ctx, scope, config, registry)
  ctx.systemPrompt.section({ name: 'custom-tools:guidance', order: 400, text: PROMPT_SECTION_TEXT })
  ctx.effect(() => {
    const stop = scope.watch(next => { registry.reconcile(next.tools) })
    registry.reconcile(scope.get().tools)
    // Workspace-location tools ride each matching agent's own scope: register
    // them when an agent appears and sweep when one leaves (the agent's fiber
    // cleans its scoped registrations; the sweep drops the stale bookkeeping).
    const onCreated = ctx.on('agent/created', (payload) => {
      registry.registerAgent(payload.agent as never)
    })
    const onDisposed = ctx.on('agent/disposed', (payload) => {
      registry.registerAgent(payload.agent as never)
    })
    return () => {
      onCreated()
      onDisposed()
      stop()
      registry.clear()
    }
  }, 'dsh-custom-tool: live tool registry')
```

</details>

**依据 4 · 源码核查**：[src/model-tools.ts:176-194](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/src/model-tools.ts#L176-L194)

区分全局和工作区保存

<details>
<summary>查看原文（19行）</summary>

```text
      }
      validateTool(tool, config)

      if (location === 'global') {
        await authorizeGlobalCreation(ctx, tool, exec.rootCallId, exec.signal)
        const next = existing === undefined
          ? [...globalTools, tool]
          : globalTools.map(entry => entry.name === tool.name ? tool : entry)
        await scope.update({ tools: next })
        return { name: tool.name, replaced: existing !== undefined, location, total: next.length, enabled: tool.enabled }
      }

      const store = registry.currentWorkspaceTools()
      const next = existing === undefined
        ? [...store, tool]
        : store.map(entry => entry.name === tool.name ? tool : entry)
      const root = registry.writeCurrentWorkspaceTools(next)
      registry.reconcileWorkspace(root)
      return { name: tool.name, replaced: existing !== undefined, location, total: next.length, enabled: tool.enabled }
```

</details>

#### 缺口

- 未验宿主工具实际调用
  **影响**：兼容性与时效未知
  **进一步探讨**：在独立环境用无副作用的输入转换比对

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 持久化、审批和运行限制在哪一层？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

模型请求写全局工具需当前会话且一次明确批准；缺审批拒绝。工作区保存进入另一路径。工具执行由独立 worker 接收有限环境并有资源上限，取消和超时会终止 worker；代码执行隔离仍需独立验收，运行限制也不撤回已发生副作用。

#### 证据与依据

**依据 1 · 源码核查**：[src/model-tools.ts:39-60](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/src/model-tools.ts#L39-L60)

模型发起的全局创建要求一次审批

<details>
<summary>查看原文（22行）</summary>

```text
async function authorizeGlobalCreation(
  ctx: Context,
  tool: CustomTool,
  callId: unknown,
  signal: AbortSignal | undefined,
): Promise<void> {
  const agents = ctx.get('agents') as AgentsLike | undefined
  const approval = ctx.get('approval') as ApprovalLike | undefined
  const agent = agents?.currentInitiator()
  if (agent === undefined || approval === undefined) {
    throw new Error('creating a global custom tool requires an active session with approval support; the request fails closed')
  }
  const outcome = await approval.request({
    agent,
    toolName: 'custom_tool_create',
    callId,
    reason: 'The model requests creating the GLOBAL custom tool "' + tool.name + '" (scope ' + tool.scope + ', location global). It becomes available in every workspace and persists until removed.',
    signal,
  })
  if (outcome !== 'allowed-once') {
    throw new Error('the user did not authorize creating the global custom tool "' + tool.name + '" (approval outcome: ' + outcome + '); tell the user it was declined')
  }
```

</details>

**依据 2 · 源码核查**：[src/model-tools.ts:176-194](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/src/model-tools.ts#L176-L194)

区分全局和工作区保存

<details>
<summary>查看原文（19行）</summary>

```text
      }
      validateTool(tool, config)

      if (location === 'global') {
        await authorizeGlobalCreation(ctx, tool, exec.rootCallId, exec.signal)
        const next = existing === undefined
          ? [...globalTools, tool]
          : globalTools.map(entry => entry.name === tool.name ? tool : entry)
        await scope.update({ tools: next })
        return { name: tool.name, replaced: existing !== undefined, location, total: next.length, enabled: tool.enabled }
      }

      const store = registry.currentWorkspaceTools()
      const next = existing === undefined
        ? [...store, tool]
        : store.map(entry => entry.name === tool.name ? tool : entry)
      const root = registry.writeCurrentWorkspaceTools(next)
      registry.reconcileWorkspace(root)
      return { name: tool.name, replaced: existing !== undefined, location, total: next.length, enabled: tool.enabled }
```

</details>

**依据 3 · 源码核查**：[src/executor.ts:83-101](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/src/executor.ts#L83-L101)

独立 worker 及运行限额

<details>
<summary>查看原文（19行）</summary>

```text
export function runToolCode(code: string, args: unknown, options: RunToolCodeOptions): Promise<unknown> {
  return new Promise((resolve, reject) => {
    let settled = false
    const worker = new Worker(WORKER_URL, {
      workerData: {
        code,
        args,
        env: options.env,
        allowNetwork: options.allowNetwork,
        scope: options.scope,
        workspaceRoot: options.workspaceRoot ?? null,
        syncTimeoutMs: options.timeoutMs,
      },
      resourceLimits: { maxOldGenerationSizeMb: options.memoryLimitMb },
      // Do not inherit DSH credentials or NODE_OPTIONS into model-authored
      // code. The tool receives its documented `env` object separately.
      env: {},
      execArgv: workerExecArgv(options),
    })
```

</details>

**依据 4 · 源码核查**：[src/executor.ts:102-133](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/src/executor.ts#L102-L133)

超时、取消与结果回收

<details>
<summary>查看原文（32行）</summary>

```text
    const finish = (callback: () => void): void => {
      if (settled) return
      settled = true
      clearTimeout(timer)
      options.signal?.removeEventListener('abort', onAbort)
      callback()
    }
    const timer = setTimeout(() => {
      finish(() => {
        void worker.terminate()
        reject(new ToolTimeoutError(options.timeoutMs))
      })
    }, options.timeoutMs)
    const onAbort = (): void => {
      finish(() => {
        void worker.terminate()
        reject(new ToolCodeError('custom tool execution aborted'))
      })
    }
    if (options.signal !== undefined) {
      if (options.signal.aborted) onAbort()
      else options.signal.addEventListener('abort', onAbort, { once: true })
    }
    worker.on('message', (message: unknown) => {
      finish(() => {
        void worker.terminate()
        if (typeof message !== 'object' || message === null || !('ok' in message)) {
          reject(new ToolCodeError('custom tool worker sent a malformed message'))
          return
        }
        const result = message as { ok: boolean; value?: unknown; error?: { name: string; message: string; stack?: string } }
        if (result.ok) resolve(result.value)
```

</details>

#### 缺口

- 无真实权限和运行隔离验证
  **影响**：不可当任意来源代码的信任隔离
  **进一步探讨**：仅执行经审查且无副作用的自有代码

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么条件可以观察，如何退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

重复使用自有纯计算的人可在独立工作区观察。相较复制粘贴，它把函数挂为可再用会话工具并提供取消。出现作用域扩大、审批不符或退出仍可见时停止，删除测试定义并回原人工流程。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:26-49](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/src/index.ts#L26-L49)

实际注册、修改同步与退出

<details>
<summary>查看原文（24行）</summary>

```text
export function apply(ctx: Context, config: CustomToolConfig): void {
  const scope = registerCustomToolsSettings(ctx, config)
  const registry = new CustomToolRegistry(ctx, config)
  registerModelTools(ctx, scope, config, registry)
  ctx.systemPrompt.section({ name: 'custom-tools:guidance', order: 400, text: PROMPT_SECTION_TEXT })
  ctx.effect(() => {
    const stop = scope.watch(next => { registry.reconcile(next.tools) })
    registry.reconcile(scope.get().tools)
    // Workspace-location tools ride each matching agent's own scope: register
    // them when an agent appears and sweep when one leaves (the agent's fiber
    // cleans its scoped registrations; the sweep drops the stale bookkeeping).
    const onCreated = ctx.on('agent/created', (payload) => {
      registry.registerAgent(payload.agent as never)
    })
    const onDisposed = ctx.on('agent/disposed', (payload) => {
      registry.registerAgent(payload.agent as never)
    })
    return () => {
      onCreated()
      onDisposed()
      stop()
      registry.clear()
    }
  }, 'dsh-custom-tool: live tool registry')
```

</details>

**依据 2 · 源码核查**：[src/model-tools.ts:39-60](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/src/model-tools.ts#L39-L60)

模型发起的全局创建要求一次审批

<details>
<summary>查看原文（22行）</summary>

```text
async function authorizeGlobalCreation(
  ctx: Context,
  tool: CustomTool,
  callId: unknown,
  signal: AbortSignal | undefined,
): Promise<void> {
  const agents = ctx.get('agents') as AgentsLike | undefined
  const approval = ctx.get('approval') as ApprovalLike | undefined
  const agent = agents?.currentInitiator()
  if (agent === undefined || approval === undefined) {
    throw new Error('creating a global custom tool requires an active session with approval support; the request fails closed')
  }
  const outcome = await approval.request({
    agent,
    toolName: 'custom_tool_create',
    callId,
    reason: 'The model requests creating the GLOBAL custom tool "' + tool.name + '" (scope ' + tool.scope + ', location global). It becomes available in every workspace and persists until removed.',
    signal,
  })
  if (outcome !== 'allowed-once') {
    throw new Error('the user did not authorize creating the global custom tool "' + tool.name + '" (approval outcome: ' + outcome + '); tell the user it was declined')
  }
```

</details>

**依据 3 · 源码核查**：[src/model-tools.ts:176-194](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/src/model-tools.ts#L176-L194)

区分全局和工作区保存

<details>
<summary>查看原文（19行）</summary>

```text
      }
      validateTool(tool, config)

      if (location === 'global') {
        await authorizeGlobalCreation(ctx, tool, exec.rootCallId, exec.signal)
        const next = existing === undefined
          ? [...globalTools, tool]
          : globalTools.map(entry => entry.name === tool.name ? tool : entry)
        await scope.update({ tools: next })
        return { name: tool.name, replaced: existing !== undefined, location, total: next.length, enabled: tool.enabled }
      }

      const store = registry.currentWorkspaceTools()
      const next = existing === undefined
        ? [...store, tool]
        : store.map(entry => entry.name === tool.name ? tool : entry)
      const root = registry.writeCurrentWorkspaceTools(next)
      registry.reconcileWorkspace(root)
      return { name: tool.name, replaced: existing !== undefined, location, total: next.length, enabled: tool.enabled }
```

</details>

**依据 4 · 源码核查**：[src/executor.ts:102-133](https://github.com/omdsh-dev/dsh-custom-tool/blob/7cb95649dca9b380c9a30af96bdbef87a76a2259/src/executor.ts#L102-L133)

超时、取消与结果回收

<details>
<summary>查看原文（32行）</summary>

```text
    const finish = (callback: () => void): void => {
      if (settled) return
      settled = true
      clearTimeout(timer)
      options.signal?.removeEventListener('abort', onAbort)
      callback()
    }
    const timer = setTimeout(() => {
      finish(() => {
        void worker.terminate()
        reject(new ToolTimeoutError(options.timeoutMs))
      })
    }, options.timeoutMs)
    const onAbort = (): void => {
      finish(() => {
        void worker.terminate()
        reject(new ToolCodeError('custom tool execution aborted'))
      })
    }
    if (options.signal !== undefined) {
      if (options.signal.aborted) onAbort()
      else options.signal.addEventListener('abort', onAbort, { once: true })
    }
    worker.on('message', (message: unknown) => {
      finish(() => {
        void worker.terminate()
        if (typeof message !== 'object' || message === null || !('ok' in message)) {
          reject(new ToolCodeError('custom tool worker sent a malformed message'))
          return
        }
        const result = message as { ok: boolean; value?: unknown; error?: { name: string; message: string; stack?: string } }
        if (result.ok) resolve(result.value)
```

</details>

#### 缺口

- 无实际工时与失败恢复数据
  **影响**：长期治理未知
  **进一步探讨**：对照一个无副作用任务和卸载

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

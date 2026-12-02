# DSH Product Subagents

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8bb41f0](https://github.com/shaokeyibb/dsh-plugin-product-subagents/tree/8bb41f090c4471cc752c65d6aa34a8095aa5a22b)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shaokeyibb/dsh-plugin-product-subagents) [![npm 30d 931](https://img.shields.io/static/v1?label=npm+30d&message=931&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-product-subagents) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-product-subagents)
<!-- END META -->

> **功能**：把已接入的外部产品执行路径挂到 DSH 子代理上。

> **亮点**：把已接入的外部产品执行路径挂到 DSH 子代理上。 [Q01](#research-q01)

> **主要限制**：尽力清理不能证明外部会话已结束。[Q02](#research-q02)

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
  - [Q01 · 怎样从宿主交给已接入外部代理？](#detail-section-11)
  - [Q02 · 运行失败和续接怎样回收？](#detail-section-12)
  - [Q03 · 怎样降低外部交接试用成本？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望把明确任务交给已有授权外部代理的 DSH 维护者

单独打开外部产品手动复制任务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 委派 | 执行明确任务并接返回 | 依赖受信的外部产品 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 子代理和已授权外部产品 | 必需 | 加载固定接线 | 回原工作流 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 隔离输入与宿主配置 | 对照目标与结果 |
| 退出 | 撤试用配置 | 核回原流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | DSH 子代理和已授权外部产品 | 宿主、操作及恢复复核 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 增量 | 把已接入的外部产品执行路径挂到 DSH 子代理上。 | 实际收益未测 |

> **思考**：尽力清理不能证明外部会话已结束。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把已接入的外部产品执行路径挂到 DSH 子代理上。 [Q01](#research-q01)

桥创建后再提交，失败则尽力释放远端，回执返回输出和停止原因。子任务完成后可以安排空闲清理，卸载时清定时器并尝试释放所有仍绑定会话。

<a id="detail-section-5"></a>

### 1.4 主要限制

尽力清理不能证明外部会话已结束。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

维护已授权外部代理的 DSH 团队可试一个无敏感子任务。相比复制到外部会话，宿主可发任务并收停止理由。若远端范围或终态不能核实，就回原产品手工处理。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、lib/tools/product-delegate.js、lib/tools/product-submit.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：用一个局部、无敏感的小任务核输入、结果和结束，不依赖外部远端可撤回其已有动作。若任务范围、产物或停止不清楚，就先停插件并回原产品。

**分析版本**

- **仓库**：[shaokeyibb/dsh-plugin-product-subagents](https://github.com/shaokeyibb/dsh-plugin-product-subagents)
- **版本号**：0.4.2（[固定提交 8bb41f0](https://github.com/shaokeyibb/dsh-plugin-product-subagents/tree/8bb41f090c4471cc752c65d6aa34a8095aa5a22b)）
- **版本日期**：2026-11-28（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比手工提交的人时与最终授权状态。[Q03](#research-q03)

用一个局部、无敏感的小任务核输入、结果和结束，不依赖外部远端可撤回其已有动作。若任务范围、产物或停止不清楚，就先停插件并回原产品。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 9 | 687 | — | — | 4908 |
| .js | source | 22 | 1877 | 1403 | 391 | — |
| .mjs | source | 2 | 329 | 242 | 62 | — |
| .js | test | 12 | 605 | 515 | 32 | — |

</details>

**活跃度**

[![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/shaokeyibb/dsh-plugin-product-subagents/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/shaokeyibb/dsh-plugin-product-subagents/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：把已接入的外部产品执行路径挂到 DSH 子代理上。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样从宿主交给已接入外部代理？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

宿主先探测产品可用性，只为标为 registered 的产品构建桥，随后逐个调用子代理服务的 registerProvider。所选产品不在已挂载集合时，委派入口报不可用。这样用户能在宿主选择已接入的外部产品执行任务；宿主登记与用户授权或真实可调用性仍需核。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:103-116](https://github.com/shaokeyibb/dsh-plugin-product-subagents/blob/8bb41f090c4471cc752c65d6aa34a8095aa5a22b/lib/index.js#L103-L116)

命名空间和上下文标志

<details>
<summary>查看原文（14行）</summary>

```text
  // Registrations are namespaced into ids this plugin owns so they never
  // collide with the official `@deepseek-ai/dsh-subagent-*` provider ids — a
  // duplicate name fails `registerProvider`, and that failure takes the whole
  // profile's plugin tree down at boot, not just this plugin.
  const namespace = cfg.providerNamespace !== undefined ? cfg.providerNamespace : DEFAULT_PROVIDER_NAMESPACE
  const runtimeName = (key) => runtimeProviderName(key, namespace)

  // ── providers (only for detected, registered products) ────────────────────
  for (const [providerName, bridge] of Object.entries(bridges)) {
    const provider = {
      name: runtimeName(providerName),
      inheritsParentContext: false,
      // The harness rejects a start-time feature unless the provider
      // advertises it (`assertCapabilities`). Every key of
```

</details>

**依据 2 · 源码核查**：[lib/index.js:42-50](https://github.com/shaokeyibb/dsh-plugin-product-subagents/blob/8bb41f090c4471cc752c65d6aa34a8095aa5a22b/lib/index.js#L42-L50)

可用产品才创建桥。

```text
export function apply(ctx, config = {}) {
  const cfg = validateConfig(config)
  const providers = buildProviders(cfg)
  const availability = detectAvailability(providers)
  const bridges = Object.fromEntries(
    Object.entries(providers)
      .filter(([name]) => availability[name].registered)
      .map(([name, def]) => [name, createBridgeFor(def)]),
  )
```

**依据 3 · 源码核查**：[lib/index.js:173-180](https://github.com/shaokeyibb/dsh-plugin-product-subagents/blob/8bb41f090c4471cc752c65d6aa34a8095aa5a22b/lib/index.js#L173-L180)

真实调用 registerProvider。

```text
      },
    }
    ctx.subagents.registerProvider(provider)
  }

  // ── shared tool dependencies ────────────────────────────────────────────────
  const roles = createRoleLibrary(cfg.rolesDir || defaultRolesDir())
  const availableProviders = Object.keys(bridges)
```

**依据 4 · 源码核查**：[lib/tools/product-delegate.js:62-68](https://github.com/shaokeyibb/dsh-plugin-product-subagents/blob/8bb41f090c4471cc752c65d6aa34a8095aa5a22b/lib/tools/product-delegate.js#L62-L68)

产品不可用的拒绝分支。

```text
      if (!role) throw new Error(`product_delegate: unknown role "${args.role}" and no general fallback`)
      const provider = args.provider || role.provider
      if (!provider) throw new Error(`product_delegate: no provider — pass provider or set it on role "${role.id}"`)
      const detected = availability[provider]
      if (!detected || !detected.registered) {
        throw new Error(`product agent "${provider}" is not available${detected ? `: ${detected.reason}` : ''}`)
      }
```

#### 缺口

- 外部产品发现和授权未运行
  **影响**：存在产品目录不代表外部权限
  **进一步探讨**：用单个授权替身核输入和上下文

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 运行失败和续接怎样回收？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

快速续接会取消空闲清理并复用已有绑定。绑定失效时尝试按持久化登记或会话标记找到原产品，在对应桥重新连接；没有可用桥就返回恢复失败。再次提交实际调用绑定桥，末尾记住能取得的远端身份。只有重新连接且本次提交结束才能说续接成功，等待与释放是独立状态。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:134-154](https://github.com/shaokeyibb/dsh-plugin-product-subagents/blob/8bb41f090c4471cc752c65d6aa34a8095aa5a22b/lib/index.js#L134-L154)

远端创建、提交和错误清理

<details>
<summary>查看原文（21行）</summary>

```text
      async start(request) {
        const cwd = parentCwd(request.parent)
        const task = taskText(request)
        const remote = await bridge.create(cwd)
        try {
          const out = await bridge.submit(remote, task, request.signal, cwd, request.productSettings)
          const id = `${providerName}-${Date.now().toString(36)}-${++seq}`
          return {
            id,
            localAgent: undefined,
            result: Promise.resolve({
              output: [{ type: 'text', text: out.text }],
              stopReason: out.stopReason,
            }),
            async dispose() {
              await bridge.dispose(remote).catch(() => {})
            },
          }
        } catch (error) {
          await bridge.dispose(remote).catch(() => {})
          throw error
```

</details>

**依据 2 · 源码核查**：[lib/index.js:199-220](https://github.com/shaokeyibb/dsh-plugin-product-subagents/blob/8bb41f090c4471cc752c65d6aa34a8095aa5a22b/lib/index.js#L199-L220)

空闲延迟及卸载

<details>
<summary>查看原文（22行）</summary>

```text
  // ── idle disposal: settle → schedule release (reuse cancels it) ────────────
  // The event is emitted per continuable Activation epoch, i.e. after every
  // completed turn of a leaf child. Scheduling (not immediate) disposal keeps
  // fast send_message continuation on the same remote session, while children
  // that stay idle for `idleTimeoutMs` release their processes/sessions.
  ctx.on('subagent/end', (info) => {
    if (info && info.id) {
      if (bindings.has(info.id)) scheduleDispose(info.id)
      if (!managedActivations) state.activeChildren = Math.max(0, state.activeChildren - 1)
    }
  })

  // ── plugin teardown: dispose every live remote session ─────────────────────
  ctx.effect(() => {
    return () => {
      for (const timer of disposeTimers.values()) clearTimeout(timer)
      disposeTimers.clear()
      for (const record of bindings.values()) {
        record.bridge.dispose(record.remote).catch(() => {})
      }
      bindings.clear()
    }
```

</details>

**依据 3 · 源码核查**：[lib/tools/product-submit.js:29-50](https://github.com/shaokeyibb/dsh-plugin-product-subagents/blob/8bb41f090c4471cc752c65d6aa34a8095aa5a22b/lib/tools/product-submit.js#L29-L50)

已有绑定和失效后的重连或拒绝。

<details>
<summary>查看原文（22行）</summary>

```text
      // This child is being used again — cancel any pending idle disposal so a
      // fast continuation never pays a reconnect.
      cancelDispose(childSessionId)
      let record = bindings.get(childSessionId)
      if (!record) {
        // The binding is gone (idle disposal or restart). Recovery order:
        // 1) the durable registry (reliable — written when the remote id was
        //    first known), 2) the child's own session log (marker fallback).
        const cwd = (agent.session.header && agent.session.header.cwd) || process.cwd()
        const persisted = registry.get(childSessionId)
        const recovered = persisted?.remoteId && bridges[persisted.product]
          ? { product: persisted.product, sessionId: persisted.remoteId }
          : recoverRemoteSessionId(agent.session)
        const bridge = recovered ? bridges[recovered.product] : undefined
        if (!bridge) throw new Error('product_submit: no remote product session is bound to this agent (recovery failed)')
        const remote = await bridge.reconnect(recovered.sessionId, cwd)
        record = {
          product: recovered.product, bridge, remote,
          settings: persisted?.settings ?? (managedActivations ? { permissionMode: 'readonly' } : undefined),
          allowDelegation: persisted?.allowDelegation,
        }
        bindings.set(childSessionId, record)
```

</details>

**依据 4 · 源码核查**：[lib/tools/product-submit.js:52-64](https://github.com/shaokeyibb/dsh-plugin-product-subagents/blob/8bb41f090c4471cc752c65d6aa34a8095aa5a22b/lib/tools/product-submit.js#L52-L64)

再次提交及记录可用的远端身份。

<details>
<summary>查看原文（13行）</summary>

```text
      const cwd = (agent.session.header && agent.session.header.cwd) || process.cwd()
      try {
        const out = await record.bridge.submit(record.remote, args.task, exec.signal, cwd, record.settings)
        const remoteId = record.remote.sessionId || record.remote.threadId
        const marker = remoteId ? `${MARKER}${record.product}:${remoteId}` : ''
        const text = marker ? `${out.text}\n${marker}` : out.text
        return { text }
      } finally {
        // Persist the remote id whenever it becomes known (after a successful
        // submit, or after the claude bridge recovered it from disk on a
        // failed/interrupted submit).
        persistRemote(childSessionId, record, cwd)
      }
```

</details>

#### 缺口

- 释放回执未运行
  **影响**：尽力清理不能证明外部会话已结束
  **进一步探讨**：观察替身的成功、失败和卸载计数

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样降低外部交接试用成本？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

用一个局部、无敏感的小任务核输入、结果和结束，不依赖外部远端可撤回其已有动作。若任务范围、产物或停止不清楚，就先停插件并回原产品。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:211-220](https://github.com/shaokeyibb/dsh-plugin-product-subagents/blob/8bb41f090c4471cc752c65d6aa34a8095aa5a22b/lib/index.js#L211-L220)

插件卸载时尝试停止远端

<details>
<summary>查看原文（10行）</summary>

```text
  // ── plugin teardown: dispose every live remote session ─────────────────────
  ctx.effect(() => {
    return () => {
      for (const timer of disposeTimers.values()) clearTimeout(timer)
      disposeTimers.clear()
      for (const record of bindings.values()) {
        record.bridge.dispose(record.remote).catch(() => {})
      }
      bindings.clear()
    }
```

</details>

#### 缺口

- 权限、数据留存与费用未测
  **影响**：停用后可能仍需在供应商处理
  **进一步探讨**：比手工提交的人时与最终授权状态

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

# PTC Plus

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a45af39](https://github.com/muyuanjin/dsh-ptc-plus/tree/a45af39c89f1b37c075aed792bade62cad4d1f39)

<!-- BEGIN META -->
[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/muyuanjin/dsh-ptc-plus) [![npm 30d 3,869](https://img.shields.io/static/v1?label=npm+30d&message=3%2C869&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ptc-plus) [![最新发布 2026-11-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-ptc-plus)
<!-- END META -->

> **功能**：面向 DeepSeek Harness PTC 模式提供绑定会话的交互式运行空间。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 表明其在宿主原生执行上增加会话衔接与负责人代际。

> **主要限制**：[Q02](#research-q02) 运行形态切换可能使旧状态失效，不能保证自动迁移。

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
  - [Q01 · 与宿主原生执行相比，插件增加什么？](#detail-section-11)
  - [Q02 · 改变运行配置时能否继续使用旧状态？](#detail-section-12)
  - [Q03 · 安装、退出与日常复核需要付出什么？](#detail-section-13)
  - [Q04 · 什么任务能检验状态复用的价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要在多轮会话重用中间计算状态的开发者，可以通过该插件把操作归到同一个宿主运行空间。补丁分别装配原始服务隔离、桥接提供方和根模块。桥接发布的声明仍以原始提供方能力为来源，包括是否保留状态。它增加了会话状态组织与宿主能力衔接，不会凭注册额外提供操作系统级隔离。合格结果需要当前会话实际见到预期中间状态。

使用宿主原生 PTC 后手工在会话中记录可回查的中间值。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话执行衔接 | 在宿主内组织状态 | 需要原生执行服务 |
| 配置生命周期 | 调整并清理执行对象 | 区别于真实恢复 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH PTC 服务 | 必需 | 提供执行能力 | 能力不可用时不能延续状态 |
| 匹配宿主及配置 | 必需 | 装配独立作用域 | 需核对版本接线 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 初始化 | 管理员在测试会话核对 provider | 未就绪停止 |
| 核对会话 | 使用无副作用计算核对状态 | 更换负责方后重新确认 |
| 退出 | 回原宿主运行方式 | 查看有无残留状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 初始 | 宿主与运行环境 | 版本和权限复核 | 未测 |
| 持续 | 运行时与会话状态 | 核对状态来源 | 未测 |
| 恢复 | 运行时重建 | 恢复原方式 | 未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话状态衔接 | 绑定分代执行方 | 实际稳定性未测 |
| 配置替换 | 存在明确失效与清理 | 耗时和残留未知 |

> **思考**：[Q02](#research-q02) 运行形态切换可能使旧状态失效，不能保证自动迁移。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 表明其在宿主原生执行上增加会话衔接与负责人代际。

[Q02](#research-q02) 分代检查与串行重新配置清楚，外部执行终态仍须核实。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 运行形态切换可能使旧状态失效，不能保证自动迁移。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先观察完全可弃的无副作用计算。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持上述接线。运行结果、采用效果与假设仍待验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、internal/execution-provider-owner.js、index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定提交中所列源码、宿主补丁及包清单。
- 下一步：仅检查固定源码。未执行目标插件、真实宿主或外部请求。比较两份只保留虚构数字的会话，分别用宿主现有路径和插件分两步完成同一可手算的计算。假设同时显示执行负责方和状态代际能减少复查时的误读。记录正确中间值、配置变更后的状态及人时。若无法核对代际或执行范围，回原宿主方式，保留中间值人工核对。

**分析版本**

- **仓库**：[muyuanjin/dsh-ptc-plus](https://github.com/muyuanjin/dsh-ptc-plus)
- **版本号**：0.5.8（[固定提交 a45af39](https://github.com/muyuanjin/dsh-ptc-plus/tree/a45af39c89f1b37c075aed792bade62cad4d1f39)）
- **版本日期**：2026-11-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 将执行负责方与状态代际并列展示，可能减少误复用。

仅检查固定源码。未执行目标插件、真实宿主或外部请求。比较两份只保留虚构数字的会话，分别用宿主现有路径和插件分两步完成同一可手算的计算。假设同时显示执行负责方和状态代际能减少复查时的误读。记录正确中间值、配置变更后的状态及人时。若无法核对代际或执行范围，回原宿主方式，保留中间值人工核对。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 95 | 8552 | — | — | 271772 |
| .cjs | source | 7 | 45640 | 42615 | 3526 | — |
| .md | example | 3 | 32 | — | — | 136 |
| .js | example | 42 | 1467 | 811 | 509 | — |
| .js | source | 174 | 50661 | 43287 | 5467 | — |
| .mjs | source | 52 | 16900 | 15346 | 989 | — |
| .js | test | 269 | 98656 | 89985 | 3423 | — |
| .mjs | example | 8 | 115 | 97 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/muyuanjin/dsh-ptc-plus/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/muyuanjin/dsh-ptc-plus/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/muyuanjin/dsh-ptc-plus/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH 用户能否在同一会话连续开展无副作用的数据计算，并在运行方式变更后正确识别状态的归属。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 与宿主原生执行相比，插件增加什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

需要在多轮会话重用中间计算状态的开发者，可以通过该插件把操作归到同一个宿主运行空间。补丁分别装配原始服务隔离、桥接提供方和根模块。桥接发布的声明仍以原始提供方能力为来源，包括是否保留状态。它增加了会话状态组织与宿主能力衔接，不会凭注册额外提供操作系统级隔离。合格结果需要当前会话实际见到预期中间状态。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:5-13](https://github.com/muyuanjin/dsh-ptc-plus/blob/a45af39c89f1b37c075aed792bade62cad4d1f39/package.json#L5-L13)

根模块与执行 provider 使用不同出口。

```text
  "description": "A session-bound agent-native REPL for DeepSeek Harness PTC mode.",
  "type": "module",
  "main": "./index.js",
  "exports": {
    ".": "./index.js",
    "./execution-provider": "./internal/execution-provider-owner.js",
    "./client": "./client.cjs",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json"
```

**依据 2 · 源码核查**：[cordis.patch.yml:1-16](https://github.com/muyuanjin/dsh-ptc-plus/blob/a45af39c89f1b37c075aed792bade62cad4d1f39/cordis.patch.yml#L1-L16)

补丁分开装配原服务与两个入口。

<details>
<summary>查看原文（16行）</summary>

```text
- id: ptc-runtime
  isolate:
    ptcRuntime: ptc-plus-original

- insert:
    - id: ptc-plus-execution
      name: dsh-ptc-plus/execution-provider
      intercept:
        loader:
          await: false
      config:
        originalEntryId: ptc-runtime
        serviceName: ptcRuntime
        isolation: ptc-plus-original
    - id: ptc-plus
      name: dsh-ptc-plus
```

</details>

**依据 3 · 源码核查**：[internal/execution-provider-owner.js:66-81](https://github.com/muyuanjin/dsh-ptc-plus/blob/a45af39c89f1b37c075aed792bade62cad4d1f39/internal/execution-provider-owner.js#L66-L81)

委托服务暴露原提供方执行属性。

<details>
<summary>查看原文（16行）</summary>

```text
  const publish = () => {
    const resolutions = new WeakMap()
    const ownerOriginals = new WeakMap()
    const isOwner = owner => owner !== null && (typeof owner === 'object' || typeof owner === 'function')
    const delegate = {
      get language() { return readOriginal().language },
      get isolation() { return readOriginal().isolation },
      get programFormat() { return readOriginal().programFormat ?? 'function-body' },
      // This composition isolates state owners and forwards every run to the
      // original provider, so the original's retention declaration is the
      // truthful answer. A host plugin that reads it must not see a stateful
      // environment reported as stateless.
      get retainsState() { return providerRetainsState(readOriginal()) },
      get executionInstructions() { return readOriginal().executionInstructions },
      get sandboxMode() { return readOriginal().sandboxMode },
      get timeout() { return readOriginal().timeout },
```

</details>

#### 缺口

- 未在同版本宿主验证实际状态
  **影响**：无法确认宿主版本间是否有一致效果
  **进一步探讨**：用已授权的单一临时会话运行无副作用计算

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 改变运行配置时能否继续使用旧状态？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

委托解析将返回对象绑定到当时的原提供方及代际，已不可用代际的运行请求明确报错。配置控制器区分运行形态变化和普通重新配置。形态变化将旧对象置于退出状态并清理后以新形态启动；普通变更则在串行过渡中重配当前对象。界面上的配置变化本身不说明已经迁移数据，出现失效必须在原始会话核对。

#### 证据与依据

**依据 1 · 源码核查**：[internal/execution-provider-owner.js:99-110](https://github.com/muyuanjin/dsh-ptc-plus/blob/a45af39c89f1b37c075aed792bade62cad4d1f39/internal/execution-provider-owner.js#L99-L110)

解析后绑定代际并检查是否失效。

<details>
<summary>查看原文（12行）</summary>

```text
      resolve(request) {
        const original = readOriginal()
        const spec = serviceName === EXECUTION_SEAM_SERVICE ? original.resolve(request) : request
        if (spec !== null && typeof spec === 'object') {
          resolutions.set(spec, { original, generation })
        }
        return spec
      },
      run(spec) {
        const resolved = resolutions.get(spec)
        if (resolved?.generation?.active === false) throw new Error('ptc-plus: resolved spec belongs to an unavailable original generation')
        const original = resolved?.original ?? readOriginal()
```

</details>

**依据 2 · 源码核查**：[index.js:930-964](https://github.com/muyuanjin/dsh-ptc-plus/blob/a45af39c89f1b37c075aed792bade62cad4d1f39/index.js#L930-L964)

入口根据状态分别重启运行形态或调整当前对象。

<details>
<summary>查看原文（35行）</summary>

```text
      if (disposed) return Promise.resolve({ status: 'superseded' })
      if (activating !== undefined) {
        cancelActivation(activating)
        const cleanup = disposeRetainedRuntimes()
        return beginActivation(nextConfig, generation, cleanup)
      }
      if (committed === undefined) {
        const cleanup = retained.size === 0 ? undefined : disposeRetainedRuntimes()
        return beginActivation(nextConfig, generation, cleanup)
      }
      if (committed.retiring) {
        const current = committed
        void disposeRuntime(current)
        const cleanup = disposeRetainedRuntimes().then(() => {
          if (committed === current) committed = undefined
        })
        return beginActivation(nextConfig, generation, cleanup)
      }
      const current = committed
      if (current.shape !== executionShape(nextConfig)) {
        // Ownership changes are installation changes: dispose the live kernels
        // and install the other shape, so no committed cell can mix the two
        // execution contracts or extend state the new owner cannot see.
        current.retiring = true
        void disposeRuntime(current)
        const cleanup = disposeRetainedRuntimes()
        return beginActivation(nextConfig, generation, cleanup)
      }
      if (!nextConfig.cordisToolsEnabled) current.runtime.cancelCordisActivation()
      return enqueueTransition(async () => {
        if (disposed || committed !== current) return { status: 'superseded' }
        await current.runtime.reconfigure(nextConfig)
        current.config = nextConfig
        current.generation = generation
        return { status: 'applied' }
```

</details>

#### 缺口

- 未观测有进行中操作的切换
  **影响**：无法保证所有状态在故障后可读
  **进一步探讨**：对可弃会话比较正常切换与中断后的状态读回

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 安装、退出与日常复核需要付出什么？

**研究主题**：依赖、兼容与流程、效果与总成本、工程质量与复用

#### 完整回答

包声明宿主及 Node 范围。执行服务释放会等登记注销及子作用域释放，拒绝时汇总错误并记录。如此可把退出错误与普通结束区分，外部文件或已经执行的动作仍需独立核查。首次开销为匹配版本和设置，持续需要检查执行来源及状态，失败则需回原宿主能力和重新读原材料。运行资源与操作耗时均未测。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:44-47](https://github.com/muyuanjin/dsh-ptc-plus/blob/a45af39c89f1b37c075aed792bade62cad4d1f39/package.json#L44-L47)

声明环境兼容条件。

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0",
    "dsh": ">=0.2.1-0 <0.2.3"
  },
```

**依据 2 · 源码核查**：[internal/execution-provider-owner.js:45-64](https://github.com/muyuanjin/dsh-ptc-plus/blob/a45af39c89f1b37c075aed792bade62cad4d1f39/internal/execution-provider-owner.js#L45-L64)

释放等待并报告异常。

<details>
<summary>查看原文（20行）</summary>

```text
    live = undefined
    entry.seam.retire()
    const unregistration = entry.unregister?.()
    const disposal = Promise.allSettled([unregistration, entry.disposeChild?.()]).then(results => {
      const failures = results.filter(result => result.status === 'rejected').map(result => result.reason)
      if (failures.length > 0) throw new AggregateError(failures, 'ptc-plus: execution provider disposal failed')
    })
    pending.add(disposal)
    disposal.then(() => pending.delete(disposal), error => {
      pending.delete(disposal)
      ctx.logger.warn(error)
    })
    return disposal
  }
  const suspend = () => {
    suspended = true
    const disposal = release()
    const previous = watcher
    watcher = undefined
    return Promise.all([disposal, previous?.dispose()])
```

</details>

**依据 3 · 源码核查**：[index.js:1000-1006](https://github.com/muyuanjin/dsh-ptc-plus/blob/a45af39c89f1b37c075aed792bade62cad4d1f39/index.js#L1000-L1006)

宿主生命周期登记清理。

```text
      )
      return operation
    },
  }
  ctx.effect(() => async () => controller.dispose(), 'ptc-plus runtime lifecycle')

  const handbackOwners = Object.fromEntries(['sessions', 'sessionPersistence', 'sessionQuery'].map(name => [name, ctx.get(name)]))
```

#### 缺口

- 未确认退出时既有动作是否收敛
  **影响**：卸载状态不能作为执行结果
  **进一步探讨**：以可弃配置验证作用域释放及宿主正常使用

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么任务能检验状态复用的价值？

**研究主题**：新假设与验证、采用判断

#### 完整回答

比较两份只保留虚构数字的会话，分别用宿主现有路径和插件分两步完成同一可手算的计算。假设同时显示执行负责方和状态代际能减少复查时的误读。记录正确中间值、配置变更后的状态及人时。若无法核对代际或执行范围，回原宿主方式，保留中间值人工核对。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:948-964](https://github.com/muyuanjin/dsh-ptc-plus/blob/a45af39c89f1b37c075aed792bade62cad4d1f39/index.js#L948-L964)

形态变化与普通重配支持构造对照。

<details>
<summary>查看原文（17行）</summary>

```text
      const current = committed
      if (current.shape !== executionShape(nextConfig)) {
        // Ownership changes are installation changes: dispose the live kernels
        // and install the other shape, so no committed cell can mix the two
        // execution contracts or extend state the new owner cannot see.
        current.retiring = true
        void disposeRuntime(current)
        const cleanup = disposeRetainedRuntimes()
        return beginActivation(nextConfig, generation, cleanup)
      }
      if (!nextConfig.cordisToolsEnabled) current.runtime.cancelCordisActivation()
      return enqueueTransition(async () => {
        if (disposed || committed !== current) return { status: 'superseded' }
        await current.runtime.reconfigure(nextConfig)
        current.config = nextConfig
        current.generation = generation
        return { status: 'applied' }
```

</details>

#### 缺口

- 提示机制尚未验证
  **影响**：无法确认是否减少误把旧状态当新结果
  **进一步探讨**：量化两个路径的错认和重复核查

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

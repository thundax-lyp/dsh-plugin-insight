# DSH Connect Doubao

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[0b00975](https://github.com/Wahwayhale/dsh-connect-doubao/tree/0b009753d961d0dc86976ed1d060cf32e3797337)

<!-- BEGIN META -->
[![GitHub ★ 57](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=57&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Wahwayhale/dsh-connect-doubao) [![npm 30d 11,071](https://img.shields.io/static/v1?label=npm+30d&message=11%2C071&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-doubao) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-doubao)
<!-- END META -->

> **功能**：将外部模型候选与倍率、额度、统计配置接进 DSH。

> **亮点**：模型目录、设置与会话选择由研判过的 Host 和 Web 入口接入。[Q01](#research-q01)

> **主要限制**：外部授权失效、额度未知及 Web 缺失分开判断，实际条款和费用待确认。[Q02](#research-q02)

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
  - [Q01 · 在 DSH 里勾选豆包选项会改变哪些决定？](#detail-section-11)
  - [Q02 · 失去外部服务授权或 Web 服务不可用时，插件还能给用户什么状态？](#detail-section-12)
  - [Q03 · 什么时候值得让它替代原有提供方？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：DSH 用户希望在普通文字会话看见模型选择和用量信息。

继续用已有受支持提供方；必要时在服务原界面确认获准模型和用量。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型适配 | 登记可配置提供方及目录 | 兼容 Host 与获准上游 |
| 界面 | 设置和会话倍率 | 对应 Web 插槽与 Host 路由 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH LLM 与兼容 Node | 是 | Host 适配 | 无法装配模型 |
| webServer 与客户端插槽 | 界面所需 | 额度和模型标签 | 仅核宿主 |
| 外部服务授权 | 真实请求所需 | 上游模型 | 请求无效时回原提供方 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 装配确认 | 使用离线替身核对模型提供方 | 选择结果可观察 |
| 比较 | 检查缺授权、额度为空和模型可用的差异 | 回执不得混淆 |
| 退路 | 恢复原提供方并卸载临时配置 | 无外部调用 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 隔离兼容 DSH | 准备中性返回 | 初装时间未测 |
| 持续 | 可能占用外部额度 | 复核模型菜单和倍率 | 真实支出未核 |
| 恢复 | 回原提供方 | 确认退出和配置恢复 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 模型配置可见 | Host 注册与客户端标签 | 采用收益未验证 |
| 失败识别 | 源码有 401 及独立 Web 注入 | 未实测 UI 一致性 |

> **思考**：外部授权失效、额度未知及 Web 缺失分开判断，实际条款和费用待确认。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：模型目录、设置与会话选择由研判过的 Host 和 Web 入口接入。[Q01](#research-q01)

Host 设置命名空间取加载条目，Web 路由等待依赖可用后挂载并统一释放。

<a id="detail-section-5"></a>

### 1.4 主要限制

外部授权失效、额度未知及 Web 缺失分开判断，实际条款和费用待确认。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只做离线验证，使用真实服务前需确认授权与数据处理条件。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持 Host、模型注册及 Web 能力。真实服务与授权未核验。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/client/index.ts、src/doubao-shim.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态固定源码；无账号登录、凭据操作、真实模型请求、计费或图像测试。
- 下一步：对照正常、无授权、额度未知的替身回执，确认释放和退路。

**分析版本**

- **仓库**：[Wahwayhale/dsh-connect-doubao](https://github.com/Wahwayhale/dsh-connect-doubao)
- **版本号**：0.8.3（[固定提交 0b00975](https://github.com/Wahwayhale/dsh-connect-doubao/tree/0b009753d961d0dc86976ed1d060cf32e3797337)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：减少普通文字任务中查模型和额度的切换。[Q03](#research-q03)

对照正常、无授权、额度未知的替身回执，确认释放和退路。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 6 | 1836 | — | — | 25513 |
| .mjs | source | 42 | 2916 | 2226 | 437 | — |
| .js | source | 1 | 290 | 219 | 49 | — |
| .ts | source | 28 | 12927 | 8430 | 3811 | — |
| .tsx | source | 2 | 1457 | 1129 | 258 | — |
| .ts | test | 33 | 6360 | 5327 | 513 | — |

</details>

**活跃度**

[![Issue 未关闭 32](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=32&color=737b86&logo=github)](https://github.com/Wahwayhale/dsh-connect-doubao/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 29](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=29&color=737b86&logo=github)](https://github.com/Wahwayhale/dsh-connect-doubao/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Wahwayhale/dsh-connect-doubao/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有授权的 DSH 用户能否判断豆包模型是否可用、所选模型是否确实生效，以及何时回到原提供方？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在 DSH 里勾选豆包选项会改变哪些决定？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已具备外部服务合法授权且重复切换模型的 DSH 用户，原先通过既有受支持提供方执行短文本任务，在原服务查可用型号与额度。这里的 Host LLM 目录按用户勾选过滤，Web 标签展示倍率，达到的验收结果应是所选条目与宿主实际路由一致，而且授权不可用时不会误显示可用。模型目录、请求路由和图片技能彼此独立；本题代表普通文字，安全验证依赖隔离替身。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:63-82](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/package.json#L63-L82)

Cordis 补丁、Web 客户端和宿主依赖。

<details>
<summary>查看原文（20行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-settings-plugins",
        "@deepseek-ai/dsh-client-locale"
      ],
      "platform": "web"
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": ">=4.0.1-rc.1 <5.0.0 || >=4.0.2 <5.0.0",
    "@deepseek-ai/dsh-host-webserver": ">=0.1.7-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-llm": ">=0.1.7-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-llm-pi-ai": ">=0.1.7-rc.1 <0.3.0-0",
    "@deepseek-ai/schemastery": ">=3.18.1-rc.1 <4.0.0 || >=3.18.2 <4.0.0",
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:4-6](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/cordis.patch.yml#L4-L6)

挂载同名插件。

```text
- insert:
    - id: dsh-connect-doubao
      name: dsh-connect-doubao
```

**依据 3 · 源码核查**：[src/index.ts:278-298](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/src/index.ts#L278-L298)

注册模型适配器、配置目录和释放句柄。

<details>
<summary>查看原文（21行）</summary>

```text
    // Register the adapter first: an empty INITIAL registration is invalid
    // (`INVALID_ADAPTER`), whereas releasing a landed one is always legal.
    adapterRelease = ctx.llm.registerAdapter([DOUBAO_PROVIDER], adapter)
    directoryRelease = ctx.llm.registerConfigurableProviders([
      {
        provider: DOUBAO_PROVIDER,
        displayName: DOUBAO_PROVIDER_DISPLAY_NAME,
        settingsNs,
        settingsPath: [],
        declared: false,
      },
    ])

    ctx.effect(() => () => {
      disposed = true
      adapterRelease?.()
      directoryRelease?.()
      discoveryRelease?.()
      void shim?.close()
      shim = undefined
    })
```

</details>

**依据 4 · 源码核查**：[src/client/index.ts:127-128](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/src/client/index.ts#L127-L128)

实际登记两个插件配置卡位置。

```text
    registerCard('plugins.bundle.config', 'dsh-connect-doubao')
    registerCard('plugins.row.config', 'dsh-connect-doubao#dsh-connect-doubao')
```

**依据 5 · 源码核查**：[src/index.ts:310-324](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/src/index.ts#L310-L324)

筛选发现请求并区分目录、路由与生图入口。

<details>
<summary>查看原文（15行）</summary>

```text
    // Model discovery publishes the catalog, filtered by the user's ticked
    // entries. The list itself comes from live HTTP + the CLIENT'S OWN CACHE
    // (see doubao-discovery.ts), so a model Doubao ships appears here without
    // a plugin release; the static catalog is only the fallback.
    //
    // The checklist decides which entries exist in DSH's model picker. Routing
    // is a separate axis: the picked entry travels as `model_item_key`, and
    // `input_skill` (生图) is a third axis on top of that.
    try {
      discoveryRelease = ctx.llm.registerModelDiscovery(settingsNs, async (request) => {
        if (request.provider !== undefined && request.provider !== DOUBAO_PROVIDER) return []
        const catalog = await refreshDiscovery()
        return enabledModelsOf(effectiveIds(current), catalog).map(model => ({
          id: model.id,
          name: model.name,
```

</details>

**依据 6 · 源码核查**：[src/client/index.ts:207-228](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/src/client/index.ts#L207-L228)

注册模型标签旁的倍率显示。

<details>
<summary>查看原文（22行）</summary>

```text
    const registerModelRateLabel = (): void => {
      try {
        ctx.slots.inject('conversation.input.model.label' as never, () => (ctx.slots as unknown as {
          register(
            options: {
              name: string
              priority: number
              inject: () => Pick<ModelLabelSlotProps, 't' | 'resolveText'>
            },
            component: unknown,
          ): () => void
        }).register({
          name: 'conversation.input.model.label',
          priority: 30,
          inject: () => resolveHostText === undefined
            ? { t }
            : { t, resolveText: resolveHostText },
        }, DoubaoModelOptionLabel))
      } catch (error: unknown) {
        console.error('[dsh-connect-doubao] conversation.input.model.label failed to register:', error)
      }
    }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 失去外部服务授权或 Web 服务不可用时，插件还能给用户什么状态？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

模型实际请求依赖上游账户授权。会话无效分支返回 401；本地兼容入口另限制 Host、Origin 与调用授权，仍需要用户独立确认上游条款和数据处理条件。Web 额度、目录与统计由 webServer 服务接入，宿主缺 Web 服务时不能用页面有无来证明模型是否已注册。卸载释放模型适配、目录、发现回调和本地连接资源。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:278-298](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/src/index.ts#L278-L298)

Host 注册及生命周期。

<details>
<summary>查看原文（21行）</summary>

```text
    // Register the adapter first: an empty INITIAL registration is invalid
    // (`INVALID_ADAPTER`), whereas releasing a landed one is always legal.
    adapterRelease = ctx.llm.registerAdapter([DOUBAO_PROVIDER], adapter)
    directoryRelease = ctx.llm.registerConfigurableProviders([
      {
        provider: DOUBAO_PROVIDER,
        displayName: DOUBAO_PROVIDER_DISPLAY_NAME,
        settingsNs,
        settingsPath: [],
        declared: false,
      },
    ])

    ctx.effect(() => () => {
      disposed = true
      adapterRelease?.()
      directoryRelease?.()
      discoveryRelease?.()
      void shim?.close()
      shim = undefined
    })
```

</details>

**依据 2 · 源码核查**：[src/index.ts:446-455](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/src/index.ts#L446-L455)

等 webServer 注入后挂载额度和目录。

<details>
<summary>查看原文（10行）</summary>

```text
    // Read-only routes. `webServer` can mount after this row (and on Desktop may
    // never mount), so wait reactively instead of sampling ctx.get() once.
    ctx.inject(['webServer'], (webCtx) => {
      try {
        const disposeQuota = registerDoubaoQuotaRoute(webCtx)
        const disposeCatalog = registerDoubaoCatalogRoute(webCtx, {
          modelsProvider: liveModels,
          refreshModels: async () => { await refreshDiscovery({ force: true }) },
          onRefreshed: notifyAdapters,
        })
```

</details>

**依据 3 · 源码核查**：[src/index.ts:489-502](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/src/index.ts#L489-L502)

注册并释放统计等 Web 路由。

<details>
<summary>查看原文（14行）</summary>

```text
        const disposeStats = registerDoubaoStatsRoute(webCtx, {
          read: () => shim?.stats() ?? stats.snapshot(0),
          reset: () => { shim?.resetStats(); if (shim === undefined) stats.reset() },
        })
        ctx.effect(() => () => {
          disposeQuota()
          disposeCatalog()
          disposeSave()
          disposeAuth()
          disposeStats()
        })
      } catch (error: unknown) {
        ctx.logger.error('dsh-connect-doubao: web route registration failed', error)
      }
```

</details>

**依据 4 · 源码核查**：[src/doubao-shim.ts:1195-1199](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/src/doubao-shim.ts#L1195-L1199)

无有效会话的失败返回。

```text
      const credentials = resolveCredentials()
      if (!credentials.ok) {
        writeOpenAIError(res, 401, 'session_dead', credentials.reason ?? 'Doubao is not signed in')
        return
      }
```

#### 缺口

- 外部授权条款、可用时段与真实额度扣减未核。
  **影响**：本地设置存在或测不到额度均不能确认可用和费用。
  **进一步探讨**：只用隔离替身覆盖授权失效和额度不可用，核对 UI 回执。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么时候值得让它替代原有提供方？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

未验证假设：将可用模型和倍率显示在 DSH，可减少重复查信息。首次检查是 DSH 版本、模型目录、权限和替身设置；持续包括外部模型规格和额度变化；故障时退出临时配置，回原提供方并复核面板。以替身测试正常、未授权、额度缺失三种状态，记录可用识别准确率、重复切换时间和恢复时间。成本、真实扣费和失败率均无测量。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:207-228](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/src/client/index.ts#L207-L228)

输入栏模型标签扩展。

<details>
<summary>查看原文（22行）</summary>

```text
    const registerModelRateLabel = (): void => {
      try {
        ctx.slots.inject('conversation.input.model.label' as never, () => (ctx.slots as unknown as {
          register(
            options: {
              name: string
              priority: number
              inject: () => Pick<ModelLabelSlotProps, 't' | 'resolveText'>
            },
            component: unknown,
          ): () => void
        }).register({
          name: 'conversation.input.model.label',
          priority: 30,
          inject: () => resolveHostText === undefined
            ? { t }
            : { t, resolveText: resolveHostText },
        }, DoubaoModelOptionLabel))
      } catch (error: unknown) {
        console.error('[dsh-connect-doubao] conversation.input.model.label failed to register:', error)
      }
    }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:310-324](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/src/index.ts#L310-L324)

目录候选与实际路由分轴。

<details>
<summary>查看原文（15行）</summary>

```text
    // Model discovery publishes the catalog, filtered by the user's ticked
    // entries. The list itself comes from live HTTP + the CLIENT'S OWN CACHE
    // (see doubao-discovery.ts), so a model Doubao ships appears here without
    // a plugin release; the static catalog is only the fallback.
    //
    // The checklist decides which entries exist in DSH's model picker. Routing
    // is a separate axis: the picked entry travels as `model_item_key`, and
    // `input_skill` (生图) is a third axis on top of that.
    try {
      discoveryRelease = ctx.llm.registerModelDiscovery(settingsNs, async (request) => {
        if (request.provider !== undefined && request.provider !== DOUBAO_PROVIDER) return []
        const catalog = await refreshDiscovery()
        return enabledModelsOf(effectiveIds(current), catalog).map(model => ({
          id: model.id,
          name: model.name,
```

</details>

**依据 3 · 源码核查**：[package.json:75-83](https://github.com/Wahwayhale/dsh-connect-doubao/blob/0b009753d961d0dc86976ed1d060cf32e3797337/package.json#L75-L83)

宿主依赖区间。

```text
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": ">=4.0.1-rc.1 <5.0.0 || >=4.0.2 <5.0.0",
    "@deepseek-ai/dsh-host-webserver": ">=0.1.7-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-llm": ">=0.1.7-rc.1 <0.3.0-0",
    "@deepseek-ai/dsh-llm-pi-ai": ">=0.1.7-rc.1 <0.3.0-0",
    "@deepseek-ai/schemastery": ">=3.18.1-rc.1 <4.0.0 || >=3.18.2 <4.0.0",
    "@earendil-works/pi-ai": ">=0.85.0 <0.88.0"
```

#### 缺口

- 尚未确认普通文字、小工具与其他模型功能有相同可用性。
  **影响**：静态发现与 UI 不足以证明任务完成或成本改善。
  **进一步探讨**：以固定短文本、工具及图片占位作离线分支测试，真实采用取决于上游许可。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

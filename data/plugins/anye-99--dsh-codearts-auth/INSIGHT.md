# CodeArts Auth

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[6866587](https://github.com/anye-99/dsh-codearts-auth/tree/686658793c982cd0e1baedbcfa10a396ce5d1a09)

<!-- BEGIN META -->
[![GitHub ★ 27](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=27&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/anye-99/dsh-codearts-auth) [![npm 30d 2,575](https://img.shields.io/static/v1?label=npm+30d&message=2%2C575&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codearts-auth) [![最新发布 2026-11-09](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-09&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codearts-auth)
<!-- END META -->

> **功能**：插件注册 DSH Host 模型适配，并以 Jet Hub Web 设置经 connection 管理目录。

> **亮点**：用户原先分别检查提供方管理界面和 DSH 模型选择器。[Q01](#research-q01)

> **主要限制**：固定 CodeArts listModels 在无合格已登录账号时返回空，并在授权门控通过后才请求远端目录。[Q02](#research-q02)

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
  - [Q01 · 重复整理模型时哪一层改变？](#detail-section-11)
  - [Q02 · 目录可见性与请求权限有哪些不同？](#detail-section-12)
  - [Q03 · 何时足以试用 DSH 内的目录管理？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已经有受授权服务的 DSH 用户反复管理模型选择与暂不使用的条目。

原先在现有受支持的提供方管理授权和查看可用型号，再从 DSH 选已准许模型。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 列表和模型选项管理 | 兼容 DSH 客户端 |
| Host 路由 | 连接适配器管理 | 有效 Host 服务及独立授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | 插件注册 DSH Host 模型适配，并以 Jet Hub Web 设置经 connection 管理目录。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 原先在现有受支持的提供方管理授权和查看可用型号，再从 DSH 选已准许模型。 | 确认原状态 |
| 检查代表路径 | 有获准模型服务的用户可先核对合成目录。 | 返回管理的候选集合。 |
| 对照和恢复 | 在无真实凭据条件检查管理列表、候选过滤和拒绝状态。 | 不能推断账户切换能力、成本或许可。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 隔离 Host 和合成授权状态 | 核管理和选择 | 无计时 |
| 持续 | 上游接口和目录兼容 | 核对授权及可见性 | 开销未测 |
| 恢复 | 回原提供方 | 复查权限状态 | 失败耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 用户原先分别检查提供方管理界面和 DSH 模型选择器。 | 不能推断账户切换能力、成本或许可。 |
| 假设目标 | 未验证假设：统一管理视图可缩短确认模型选项的时间。 | 无真实供应方使用、计量或失效恢复样本。 |

> **思考**：固定 CodeArts listModels 在无合格已登录账号时返回空，并在授权门控通过后才请求远端目录。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：用户原先分别检查提供方管理界面和 DSH 模型选择器。[Q01](#research-q01)

目录门控、过滤、文本模型输出。 固定 CodeArts listModels 在无合格已登录账号时返回空，并在授权门控通过后才请求远端目录。

<a id="detail-section-5"></a>

### 1.4 主要限制

固定 CodeArts listModels 在无合格已登录账号时返回空，并在授权门控通过后才请求远端目录。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

有获准模型服务的用户可先核对合成目录。相比在多个界面查看，Jet Hub 可在 DSH 内对照管理列表。授权或者兼容有疑问时停用测试并回原提供方。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/llm-adapter.ts、src/jet-hub-rpc.ts、plugin-src/client/index.js、plugin-src/client/build.mjs、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅固定源码和合法授权入口；无外部账号、数据、凭据或访问。
- 下一步：在无真实凭据条件检查管理列表、候选过滤和拒绝状态。

**分析版本**

- **仓库**：[anye-99/dsh-codearts-auth](https://github.com/anye-99/dsh-codearts-auth)
- **版本号**：0.1.0（[固定提交 6866587](https://github.com/anye-99/dsh-codearts-auth/tree/686658793c982cd0e1baedbcfa10a396ce5d1a09)）
- **版本日期**：2026-10-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：统一管理视图可缩短确认模型选项的时间。[Q03](#research-q03)

在无真实凭据条件检查管理列表、候选过滤和拒绝状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 8 | 14771 | — | — | 192428 |
| .js | source | 17 | 7493 | 4130 | 3057 | — |
| .mjs | source | 4 | 238 | 154 | 64 | — |
| .ts | source | 142 | 72141 | 39075 | 29467 | — |
| .ts | test | 233 | 72637 | 52719 | 13729 | — |
| .md | test | 1 | 289 | — | — | 5122 |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/anye-99/dsh-codearts-auth/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/anye-99/dsh-codearts-auth/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/anye-99/dsh-codearts-auth/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 用户如何区分本地可见目录、管理全量列表和有权运行的模型？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 重复整理模型时哪一层改变？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

用户原先分别检查提供方管理界面和 DSH 模型选择器。Jet Hub 从 Host 获得管理目录，而 DSH 对话选择器使用适配器的可见性门控。合格结果是同一份合成目录在有、无授权时正确进入选择器，并可从管理页复核仍被隐藏的条目。未核网络、续期、账户切换及正式请求。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:3-5](https://github.com/anye-99/dsh-codearts-auth/blob/686658793c982cd0e1baedbcfa10a396ce5d1a09/cordis.patch.yml#L3-L5)

插入真实认证适配 Host。

```text
- insert:
    - id: codearts-auth
      name: 'dsh-codearts-auth'
```

**依据 2 · 源码核查**：[src/llm-adapter.ts:1887-1893](https://github.com/anye-99/dsh-codearts-auth/blob/686658793c982cd0e1baedbcfa10a396ce5d1a09/src/llm-adapter.ts#L1887-L1893)

DSH LLM CodeArts 注册。

```text
export function registerCodeArtsLlm(ctx: Context, options: CodeArtsAdapterOptions): CodeArtsAdapter {
  const adapter = new CodeArtsAdapter(options)
  registerAdapterIdempotent(ctx.llm, [PROVIDER], adapter)
  // 返回实例：Jet Hub「显示列表」需要 `listAllModels()`（不受黑名单影响、
  // 带最终展示名）。`ctx.llm` 不透传自定义方法，须由调用方持有引用。
  return adapter
}
```

**依据 3 · 源码核查**：[src/jet-hub-rpc.ts:1100-1107](https://github.com/anye-99/dsh-codearts-auth/blob/686658793c982cd0e1baedbcfa10a396ce5d1a09/src/jet-hub-rpc.ts#L1100-L1107)

DSH connection 注入管理桥。

```text
): void {
  ctx.inject(['connection'], (connectionCtx) => {
    registerJetHubEndpoints(
      connectionCtx as Context, pool, codearts, buddy, workbuddy, lobsterai,
      qoder, qoderCn, trae, cline, loomy, raccoon, minimax, teleagent, zcode, stepcode, antigravity, modelAdapters,
      autoCheckin,
    )
  })
```

**依据 4 · 源码核查**：[plugin-src/client/index.js:14-29](https://github.com/anye-99/dsh-codearts-auth/blob/686658793c982cd0e1baedbcfa10a396ce5d1a09/plugin-src/client/index.js#L14-L29)

真实 Jet Hub 设置插槽及 RPC 调用。

<details>
<summary>查看原文（16行）</summary>

```text
export function apply(ctx) {
  ctx.effect(() => installJetHubStyles(), 'jet-hub: install styles')

  const rpcCall = async (endpoint, payload, signal) => {
    const raw = await callManagementRpc(ctx.connection, JET_HUB_RPC_CHANNEL, endpoint, payload, signal)
    return unwrapRpcResult(raw)
  }

  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'jet-hub',
    order: 50,
    label: () => 'Jet Hub',
    inject: () => ({ rpcCall }),
  }, JetHubPage))
}
```

</details>

**依据 5 · 源码核查**：[plugin-src/client/build.mjs:6-12](https://github.com/anye-99/dsh-codearts-auth/blob/686658793c982cd0e1baedbcfa10a396ce5d1a09/plugin-src/client/build.mjs#L6-L12)

Web 入口打包输出。

```text
const sourceDirectory = dirname(fileURLToPath(import.meta.url));
const packageRoot = resolve(sourceDirectory, '../..');
const outputPath = resolve(packageRoot, 'lib/client/jet-hub.js');
const loaderId = 'dsh-codearts-auth';

const result = await build({
  entryPoints: [resolve(sourceDirectory, 'index.js')],
```

**依据 6 · 源码核查**：[src/llm-adapter.ts:829-835](https://github.com/anye-99/dsh-codearts-auth/blob/686658793c982cd0e1baedbcfa10a396ce5d1a09/src/llm-adapter.ts#L829-L835)

返回管理的候选集合。

```text
  listAllModels(): readonly { id: string; name: string }[] {
    const source = this.remoteModels ?? DEFAULT_MODELS.map((id) => ({ id, name: id }))
    // 与 listModels 保持同一套「可见性」过滤（VL 多模态不参与），
    // 唯一区别是不套用户黑名单。
    return source
      .filter((m) => !/-VL-/i.test(m.id) && !/-VL$/i.test(m.id))
      .map((m) => ({ id: m.id, name: m.name }))
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 目录可见性与请求权限有哪些不同？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

固定 CodeArts listModels 在无合格已登录账号时返回空，并在授权门控通过后才请求远端目录。用户隐藏项目只影响选择目录，不能作为撤销请求权限的证据。README 有单凭据例外的旧说法，与当前实现注释和门控冲突，采用当前代码；受支持授权方式需独立确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/llm-adapter.ts:838-864](https://github.com/anye-99/dsh-codearts-auth/blob/686658793c982cd0e1baedbcfa10a396ce5d1a09/src/llm-adapter.ts#L838-L864)

目录门控、过滤、文本模型输出。

<details>
<summary>查看原文（27行）</summary>

```text
  async listModels(_provider: string): Promise<readonly LlmModelInfo[]> {
    // ⚠️ 没有任何已登录账号时返回空数组 → DSH 的 `buildModelCatalog` 把整个
    // provider 分组隐藏（它显式 `.filter(group => group.models.length > 0)`）。
    // ⚠️ 必须返回 `[]` 而**不能抛错**（抛错会被归入 catalog 的 `failures`，
    // 界面上反而多出一条 provider 报错）。
    //
    // ⚠️ **CodeArts 不再有单凭据例外**：早期它额外把固定 ref
    // `CODEARTS_ACCESS_TOKEN` 计入判据（单凭据模式），该模式已随
    // `credentialRef` 回退解析一并移除 —— 六个 provider 现在判据完全一致，
    // 都只看账号池。
    //
    // ⚠️ 门控放在 `ensureRemoteModels()` **之前**：没有已登录账号时连远端目录都
    // 不必拉。
    if (!await providerCatalogVisible(this.options.accountPool, PROVIDER)) return []
    // 必须 await：ensureRemoteModels 是异步的，早期实现用 `void` 丢弃 Promise，
    // 冷缓存时远端目录尚未落地就走静态兜底表，模型选择器会短暂显示错误的
    // 模型集合（Jet Hub 的模型开关也据此渲染，会造成"关掉的模型又冒出来"）。
    await this.ensureRemoteModels()
    const visible = this.listAllModels()
    // 用户在 Jet Hub 关闭的模型（黑名单制：不在表里即默认打开）。
    // 只影响此处对外播报的模型目录，不改变 resolveModel/stream 的路由能力
    // ——与 DSH 对 listModels 的约定一致（目录是建议性的，缺省不构成拒绝）。
    const disabled = this.options.accountPool?.disabledModelsFor(PROVIDER)
    const listed = disabled === undefined || disabled.size === 0
      ? visible
      : visible.filter((m) => !disabled.has(m.id))
    return listed.map((m) => ({ provider: PROVIDER, id: m.id, name: m.name, inputModalities: ['text'] as const }))
```

</details>

**依据 2 · 作者声明**：[README.md:782-802](https://github.com/anye-99/dsh-codearts-auth/blob/686658793c982cd0e1baedbcfa10a396ce5d1a09/README.md#L782-L802)

作者说明中仍有单凭据例外，与固定实现冲突。

<details>
<summary>查看原文（21行）</summary>

```text
### 没有已登录账号就不显示该 provider（目录门控）

**需求**：若某供应商没有已登录的账号，就不显示该供应商的所有模型 —— 这样对
大多数用户来说模型选择选项卡臃肿的问题能改善很多。

**机制**：DSH 的 `buildModelCatalog` 显式 `.filter(group => group.models.length > 0)`
（注释 *"successful non-empty provider groups"*），所以适配器 `listModels`
返回**空数组**即可让整个 provider 分组从模型选择器消失 —— **无需任何前端改动**。

- **判据是「凭据能否解析」**，不是「有没有账号条目」：登出（`logout()`）只清凭据、
  保留条目，若只看条目则登出后模型仍会显示，门控形同虚设。
- **不看 `enabled`**：停用只影响自动选号，与「是否已登录」无关。把所有账号停用的
  用户仍能看到模型（与「续期只看 `refreshable`」是同一条约定）。
- ⚠️ **CodeArts 是唯一保留单凭据模式的 provider**：它额外把
  `CODEARTS_ACCESS_TOKEN` 计入判据，只用单凭据登录的老用户不会受影响。
  其余五个 provider 只看账号池。
- ⚠️ **返回空数组而非抛错**：抛错会被归入 catalog 的 `failures`，界面反而多出
  一条 provider 报错。
- ⚠️ **不影响路由**：`routableProviders` 单独生成（不经该 filter），已持久化的
  模型仍可正常收发 —— 与黑名单同一契约。
- ⚠️ **门控只作用于对话框目录**；Jet Hub 的「显示列表」（`listAllModels`）仍列出
```

</details>

#### 缺口

- 外部服务正式授权兼容与真实请求限制未验证。
  **影响**：即使目录展示成功也不能认定可用或已获得授权。
  **进一步探讨**：使用一个隔离替身供应方，仅测试可见管理列表和拒绝分支。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时足以试用 DSH 内的目录管理？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：统一管理视图可缩短确认模型选项的时间。首次需兼容 Host、合成授权态和目录；持续核对资料更新与适配，而故障时退出并回现有受支持提供方。记录初次设置、重复查看与恢复耗时，无真实费用估计。

#### 证据与依据

**依据 1 · 源码核查**：[plugin-src/client/index.js:14-29](https://github.com/anye-99/dsh-codearts-auth/blob/686658793c982cd0e1baedbcfa10a396ce5d1a09/plugin-src/client/index.js#L14-L29)

设置页与管理接口真实接入。

<details>
<summary>查看原文（16行）</summary>

```text
export function apply(ctx) {
  ctx.effect(() => installJetHubStyles(), 'jet-hub: install styles')

  const rpcCall = async (endpoint, payload, signal) => {
    const raw = await callManagementRpc(ctx.connection, JET_HUB_RPC_CHANNEL, endpoint, payload, signal)
    return unwrapRpcResult(raw)
  }

  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'jet-hub',
    order: 50,
    label: () => 'Jet Hub',
    inject: () => ({ rpcCall }),
  }, JetHubPage))
}
```

</details>

**依据 2 · 源码核查**：[src/llm-adapter.ts:849-864](https://github.com/anye-99/dsh-codearts-auth/blob/686658793c982cd0e1baedbcfa10a396ce5d1a09/src/llm-adapter.ts#L849-L864)

授权门控及显示过滤分开。

<details>
<summary>查看原文（16行）</summary>

```text
    // ⚠️ 门控放在 `ensureRemoteModels()` **之前**：没有已登录账号时连远端目录都
    // 不必拉。
    if (!await providerCatalogVisible(this.options.accountPool, PROVIDER)) return []
    // 必须 await：ensureRemoteModels 是异步的，早期实现用 `void` 丢弃 Promise，
    // 冷缓存时远端目录尚未落地就走静态兜底表，模型选择器会短暂显示错误的
    // 模型集合（Jet Hub 的模型开关也据此渲染，会造成"关掉的模型又冒出来"）。
    await this.ensureRemoteModels()
    const visible = this.listAllModels()
    // 用户在 Jet Hub 关闭的模型（黑名单制：不在表里即默认打开）。
    // 只影响此处对外播报的模型目录，不改变 resolveModel/stream 的路由能力
    // ——与 DSH 对 listModels 的约定一致（目录是建议性的，缺省不构成拒绝）。
    const disabled = this.options.accountPool?.disabledModelsFor(PROVIDER)
    const listed = disabled === undefined || disabled.size === 0
      ? visible
      : visible.filter((m) => !disabled.has(m.id))
    return listed.map((m) => ({ provider: PROVIDER, id: m.id, name: m.name, inputModalities: ['text'] as const }))
```

</details>

#### 缺口

- 无真实供应方使用、计量或失效恢复样本。
  **影响**：不能推断账户切换能力、成本或许可。
  **进一步探讨**：在无真实凭据条件检查管理列表、候选过滤和拒绝状态。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

# Google One

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[1f43528](https://github.com/KouzakiUmi/dsh-google-one/tree/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1)

<!-- BEGIN META -->
[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KouzakiUmi/dsh-google-one) [![npm 30d 1,982](https://img.shields.io/static/v1?label=npm+30d&message=1%2C982&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-google-one) [![最新发布 2026-12-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-google-one)
<!-- END META -->

> **功能**：将 Google 模型、Colab 工具和官方 Antigravity CLI 子代理分别接入 DSH。

> **亮点**：多个不同责任的 Google 服务可从同一宿主开启并保留独立装配边界。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：实际身份、配额、费用与 CLI 执行分别由对应服务决定，需要逐项核对。[Q02](#research-q02) [Q04](#research-q04)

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
  - [Q01 · 这个包提供哪几类 DSH 能力？](#detail-section-11)
  - [Q02 · AI Studio 与 Vertex 何时可被 DSH 选择？](#detail-section-12)
  - [Q03 · Colab 和 Antigravity 在哪里运行？](#detail-section-13)
  - [Q04 · 面板反馈怎样核账和识别尚未验证的功能？](#detail-section-14)
  - [Q05 · 何时值得把 Google 工作流搬到 DSH？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 Google 授权且在 DSH 工作的人可逐项接入所需服务。[Q01](#research-q01)

独立使用现有 Google 模型界面、Notebook 工具和 Agent CLI。[Q05](#research-q05)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 条件 |
| --- | --- | --- |
| AI Studio 和 Vertex | 提供模型 | 各自授权和项目 |
| Colab | Notebook 工具 | 需本地 CLI / subprocess 与运行时 |
| Antigravity | 接官方 CLI 子代理 | 仅单用户配置，默认关闭 |

**流程与依赖**

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 匹配宿主和 Node | 需要 | 装配 bundle | 无法注册 |
| 对应 Google 账号授权 | 需要 | 调用自己的服务 | 会被拒绝 |
| CLI 与宿主子进程等 | 可选能力需要 | Notebook 或子代理 | 不启用对应组件 |

| 步骤 | 执行者与动作 | 成功判据 |
| --- | --- | --- |
| 选择 | 用户只启用一个模型服务 | 配额归属明确 |
| 调用 | 用户发送无敏感标记文本 | 返回与预期服务匹配 |
| 恢复 | 用户停用并回查账单 | 状态和费用可解释 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 首次 | 宿主和 Google 项目 | 配置版本与身份 | 耗时未测 |
| 持续 | 各自项目 API 或运行时费用 | 核对多个计量来源 | 无实账 |
| 退出 | 独立入口可保留 | 验证关闭及授权状态 | 恢复时长未知 |

| 效果项 | 当前证据支持 | 尚待确定 |
| --- | --- | --- |
| 模型 | 可分别注册 | 实际授权 |
| 委派 | 独占配置和接线 | 接受与停止 |
| Notebook | 宿主工具入口 | 真实运行与费用 |

> **思考**：实际身份、配额、费用与 CLI 执行分别由对应服务决定，需要逐项核对。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：多个不同责任的 Google 服务可从同一宿主开启并保留独立装配边界。[Q01](#research-q01) [Q03](#research-q03)

校验四项独立装配、远端归属和释放逻辑。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

实际身份、配额、费用与 CLI 执行分别由对应服务决定，需要逐项核对。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

先做单一已授权模型，不同能力共享与回退出口分别验收。[Q03](#research-q03) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核实各个注册入口及启用条件，未使用云服务。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/aistudio/index.ts、src/antigravity/index.ts、src/colab/index.ts、src/index.ts、src/vertex/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 Google One 根包组合和运行期注册位置。
- 下一步：静态读取固定源码和作者声明，未发生认证、付费或外部执行。

**分析版本**

- **仓库**：[KouzakiUmi/dsh-google-one](https://github.com/KouzakiUmi/dsh-google-one)
- **版本号**：0.3.0（[固定提交 1f43528](https://github.com/KouzakiUmi/dsh-google-one/tree/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1)）
- **版本日期**：2026-12-05（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

假设模型和工具在宿主内可减少独立切换且保留正确归属，费用或退出不可回查时否决。[Q05](#research-q05)

静态读取固定源码和作者声明，未发生认证、付费或外部执行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 11 | 1641 | — | — | 59690 |
| .cjs | source | 1 | 345 | 322 | 13 | — |
| .mjs | source | 8 | 472 | 431 | 22 | — |
| .ts | source | 59 | 8354 | 7043 | 742 | — |
| .js | source | 4 | 2391 | 2184 | 147 | — |
| .ts | test | 38 | 6075 | 5531 | 273 | — |
| .mjs | test | 1 | 48 | 45 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/KouzakiUmi/dsh-google-one/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=13&color=737b86&logo=github)](https://github.com/KouzakiUmi/dsh-google-one/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=13&color=737b86&logo=github)](https://github.com/KouzakiUmi/dsh-google-one/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：区分 Google 模型、Colab 与官方 CLI 子代理在 DSH 内的入口、运行身份及可验收边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 这个包提供哪几类 DSH 能力？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

已经使用 Google 开发服务的用户可在 DSH 分别选择 Gemini 模型、Colab 或官方 Agent 委派。固定 Cordis 组合装配根和四个附属入口，根负责设置和远程配置接线，模型调用由 AI Studio 与 Vertex 各自注册。Colab 和 Antigravity 行默认关闭。相比单独切换若干终端，宿主提供可发现入口，但须逐项开通和验收。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:9-26](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/cordis.patch.yml#L9-L26)

根及四个组件的宿主组合

<details>
<summary>查看原文（18行）</summary>

```text
- insert:
    - id: google-one
      name: dsh-google-one
      inject: [llm]
    - id: google-one-aistudio
      name: dsh-google-one/aistudio
      inject: [llm, antigravityAistudioSettings]
    - id: google-one-vertex
      name: dsh-google-one/vertex
      inject: [llm, subprocess, antigravityVertexSettings]
    - id: google-one-colab
      name: dsh-google-one/colab
      disabled: true
      inject: [tools, subprocess]
    - id: google-one-antigravity
      name: dsh-google-one/antigravity
      disabled: true
      inject: [subagents, subprocess]
```

</details>

**依据 2 · 源码核查**：[src/index.ts:62-75](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/src/index.ts#L62-L75)

Host 提供配置总线与清理

<details>
<summary>查看原文（14行）</summary>

```text
  })
  const unprovideAistudio = ctx.provide('antigravityAistudioSettings', aistudioBus)
  const unsubscribeAistudio = ctx.on('loader/volatile-update', (paths) => {
    const modelsChanged = paths.some(([key]) => key === 'modelOverrides')
    if (modelsChanged || paths.some(([key]) => key === 'aistudioEnabled' || key === 'aistudioCredentialRef')) aistudioBus.notify(modelsChanged)
  })

  // ------------------------------------------------------------- Vertex AI
  const disposeVertexSettings = provideVertexSettings(ctx, config)

  // cordis 4.x 的规范 dispose 挂点：generator effect，卸载时逆序执行。
  ctx.effect(function* () {
    yield () => { disposeVertexSettings(); unsubscribeAistudio(); unprovideAistudio() }
  }, 'google-one 生命周期清理')
```

</details>

**依据 3 · 作者声明**：[README.md:41-47](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/README.md#L41-L47)

作者列出的用户入口

```text
|---|---|---|
| **Google AI Studio** | 设置 → AI Studio | Gemini API key；此 Host 的用量和限流单独显示，项目总量见 AI Studio 看板 |
| **Vertex AI** | Google One 设置 → Vertex AI | 保存项目、区域和凭据来源，通过所选身份访问发布商模型 |
| **Google Colab** | 插件 → Google Colab | 预先配置 ADC 的官方 CLI 可列出会话和 Compute Units。选定命名运行时后，可以执行 Python、脚本或 Notebook，传输文件，创建、重启及停止运行时。[Colab 指南](docs/colab.md) |
| **Antigravity 子代理** | 设置 → Google One → Antigravity ACP | 使用独占用户的官方 CLI 登录。父对话可委派任务或请求刷新订阅额度。支持独立工具与 OAR 委派。 |

AI Studio 与 Vertex AI 可以同时开启。Antigravity 和 Colab 各有独立的组件开关，默认均关闭。
```

#### 缺口

- 固定版目标宿主是否完整显示和运行。
  **影响**：不能将一个 provider 的成功推广到整包。
  **进一步探讨**：保持其他关闭，逐项启用和回退。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · AI Studio 与 Vertex 何时可被 DSH 选择？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

AI Studio 和 Vertex 分别读设置并用 enabled 控制 adapter 的注册生命周期。AI Studio 使用宿主凭据引用读取选择的 key；Vertex 用配置的 project、region 与对应 ADC 或服务账号。宿主继续持有 Agent 循环和宿主工具执行。启用之后还要以实际模型目录和该凭据所属项目的接受状态为准。

#### 证据与依据

**依据 1 · 源码核查**：[src/aistudio/index.ts:102-113](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/src/aistudio/index.ts#L102-L113)

AI Studio adapter 与启用关系

<details>
<summary>查看原文（12行）</summary>

```text
  const syncRegistration = (enabled: boolean): void => {
    const want = enabled && ctx.llm !== undefined
    if (want && registration === undefined) {
      registration = ctx.llm.registerAdapter([AISTUDIO_PROVIDER_ID], adapter)
      ctx.logger?.info?.('antigravity-aistudio: AI Studio 路由已注册')
    } else if (!want && registration !== undefined) {
      registration()
      registration = undefined
      ctx.logger?.info?.('antigravity-aistudio: AI Studio 路由已注销')
    }
  }

```

</details>

**依据 2 · 源码核查**：[src/vertex/index.ts:107-121](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/src/vertex/index.ts#L107-L121)

Vertex 可单独登记、停止和通知

<details>
<summary>查看原文（15行）</summary>

```text
  let unregister: (() => void) | undefined
  const refresh = () => {
    const current = operationScope()
    if (lastScope !== current) {
      lastScope = current
      inspection.abort()
      inspection = new AbortController()
    }
    adapter.syncScope()
    if (settings.enabled() && unregister === undefined) unregister = ctx.llm.registerAdapter([VERTEX_PROVIDER_ID], adapter)
    else if (!settings.enabled() && unregister !== undefined) { const remove = unregister; unregister = undefined; remove() }
    else if (unregister !== undefined) notify(ctx)
  }

  ctx.effect(function* () {
```

</details>

**依据 3 · 作者声明**：[README.md:63-73](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/README.md#L63-L73)

作者对身份、配额和宿主分工的说明

<details>
<summary>查看原文（11行）</summary>

```text
AI Studio 与 Vertex AI 两条 HTTP 路由共用 `proxyUrl` / `proxyBypass`。它们分别使用 Gemini API key 所属项目和 Vertex AI 项目的配额与计费。委派给 Antigravity 的任务使用官方 CLI 当前登录身份的权益。

## 使用前，先知道这些边界

| 边界 | 当前行为 |
|---|---|
| 工具与权限 | Gemini API 对话的工具由 DSH 校验和执行。Antigravity 使用官方 Agent 自身的工具与权限规则；CLI 发出的单次授权请求交给 DSH 用户处理。 |
| 凭据材料 | AI Studio key 经宿主 `credentials` 接缝按引用名解析，不进设置明文 / 日志 / URL；Vertex 服务账号密钥只存路径，密钥内容不进设置 / 日志，token 只留在内存。 |
| 模型参数 | AI Studio 与 Vertex AI 走标准 `generationConfig`；逐模型默认值经 `modelOverrides` 配置，单次会话请求传入的值优先。 |
| 数据可信度 | 缓存、失败、缺字段和未知分别标记；用量是上游返回的快照数据，不是计费数据。 |
| 版本与测试 | 宽 peer 范围是安装条件，不是全部 Core / 平台版本实机兼容证明；隔离测试不替代真实账号与 GUI 验收。 |
```

</details>

#### 缺口

- 真实项目的新鉴权和模型选择未运行。
  **影响**：上游模型目录或访问可能不符合 UI 启用状态。
  **进一步探讨**：已有项目采用单一明确身份，独立核对只读调用。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · Colab 和 Antigravity 在哪里运行？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

Colab 组件依赖 tools 与 subprocess，通过工具向用户已设置的运行环境发起操作。Antigravity 依赖 subagents 与 subprocess，只有配置确认单用户才登记 provider；任务交给现有官方 CLI，其具体推理与动作交由该执行实体。单用户配置字段是装配门槛，不能代替验证部署确实只有一个人。适合先看是否满足身份和权限，再考虑单个普通本机任务。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:19-26](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/cordis.patch.yml#L19-L26)

两个子组件默认关闭及宿主服务

```text
    - id: google-one-colab
      name: dsh-google-one/colab
      disabled: true
      inject: [tools, subprocess]
    - id: google-one-antigravity
      name: dsh-google-one/antigravity
      disabled: true
      inject: [subagents, subprocess]
```

**依据 2 · 源码核查**：[src/colab/index.ts:206-216](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/src/colab/index.ts#L206-L216)

真实登记 Colab 工具

<details>
<summary>查看原文（11行）</summary>

```text
export function apply(ctx: Context, config: Config) {
  const tools = createTools(config, {
    runner: createCliRunner(ctx.subprocess), approval: () => ctx.get('approval'), attachments: () => ctx.get('attachments'),
    onCleanupFailure: () => ctx.logger('colab').warn('Could not remove a private Colab working directory.'),
  })
  ctx.effect(function* () {
    yield ctx.tools.register(tools.usage)
    yield ctx.tools.register(tools.execute)
    for (const tool of tools.additional) yield ctx.tools.register(tool)
    yield () => tools.dispose()
  }, 'Colab tool lifecycle')
```

</details>

**依据 3 · 源码核查**：[src/antigravity/index.ts:11-34](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/src/antigravity/index.ts#L11-L34)

独占用户开关、CLI 子组件和注册

<details>
<summary>查看原文（24行）</summary>

```text
export const Config = Schema.object({
  executable: Schema.string().default('').description('Absolute path to the official agy executable. Leave empty for automatic discovery and installation.'),
  singleUser: Schema.boolean().default(false).description('This DSH installation and its Antigravity CLI account are exclusively available to a single person.'),
  standaloneTool: Schema.boolean().default(true).description('Expose subagent_antigravity as a separate delegation tool. The provider remains available to OAR when this is off.'),
})
export type Config = ReturnType<typeof Config>

export function apply(ctx: Context, config: Config) {
  if (config.singleUser !== true) return
  const component = createAntigravityProvider(config, {
    subprocess: ctx.subprocess,
    resolveExecutable: resolveAgyExecutable,
    principalKind: () => ctx.invocation?.peer.principal.kind,
    approval: () => ctx.get('approval'),
  })
  ctx.effect(function* () {
    yield () => component.dispose()
    yield ctx.subagents.registerProvider(component.provider)
  }, 'Antigravity subagent lifecycle')
  ctx.inject(['tools'], async scope => {
    mountUsageTool(scope, config)
    if (config.standaloneTool !== false) {
      const { mountDelegationTool } = await import('./delegation-tool.js')
      if (scope.fiber.uid !== null) mountDelegationTool(scope)
```

</details>

**依据 4 · 作者声明**：[README.md:65-73](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/README.md#L65-L73)

作者对权限与测试的边界

```text
## 使用前，先知道这些边界

| 边界 | 当前行为 |
|---|---|
| 工具与权限 | Gemini API 对话的工具由 DSH 校验和执行。Antigravity 使用官方 Agent 自身的工具与权限规则；CLI 发出的单次授权请求交给 DSH 用户处理。 |
| 凭据材料 | AI Studio key 经宿主 `credentials` 接缝按引用名解析，不进设置明文 / 日志 / URL；Vertex 服务账号密钥只存路径，密钥内容不进设置 / 日志，token 只留在内存。 |
| 模型参数 | AI Studio 与 Vertex AI 走标准 `generationConfig`；逐模型默认值经 `modelOverrides` 配置，单次会话请求传入的值优先。 |
| 数据可信度 | 缓存、失败、缺字段和未知分别标记；用量是上游返回的快照数据，不是计费数据。 |
| 版本与测试 | 宽 peer 范围是安装条件，不是全部 Core / 平台版本实机兼容证明；隔离测试不替代真实账号与 GUI 验收。 |
```

#### 缺口

- 目标部署的账号、OS 使用者与 DSH 前端是否同一人。
  **影响**：无法仅凭配置支持共享使用。
  **进一步探讨**：不打开功能的前提下，先核对真实登录与宿主使用范围。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 面板反馈怎样核账和识别尚未验证的功能？

**研究主题**：效果与总成本、缺陷与关键质疑、工程质量与复用

#### 完整回答

AI Studio 和 Vertex 分别使用该账号的项目配额；面板数据为快照，账单与额度须在官方项目侧核对。Colab 计算或 Antigravity 权限各有不同前置。作者清楚说明设置 UI 曾使用被模拟的宿主，当前鉴权和已登录任务仍有验证范围缺口，不能按版本区间推断每个组合都已接受。可从每一项的退出条件与真实回执开始试验。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:63-86](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/README.md#L63-L86)

作者界定配额、计费与验证范围

<details>
<summary>查看原文（24行）</summary>

```text
AI Studio 与 Vertex AI 两条 HTTP 路由共用 `proxyUrl` / `proxyBypass`。它们分别使用 Gemini API key 所属项目和 Vertex AI 项目的配额与计费。委派给 Antigravity 的任务使用官方 CLI 当前登录身份的权益。

## 使用前，先知道这些边界

| 边界 | 当前行为 |
|---|---|
| 工具与权限 | Gemini API 对话的工具由 DSH 校验和执行。Antigravity 使用官方 Agent 自身的工具与权限规则；CLI 发出的单次授权请求交给 DSH 用户处理。 |
| 凭据材料 | AI Studio key 经宿主 `credentials` 接缝按引用名解析，不进设置明文 / 日志 / URL；Vertex 服务账号密钥只存路径，密钥内容不进设置 / 日志，token 只留在内存。 |
| 模型参数 | AI Studio 与 Vertex AI 走标准 `generationConfig`；逐模型默认值经 `modelOverrides` 配置，单次会话请求传入的值优先。 |
| 数据可信度 | 缓存、失败、缺字段和未知分别标记；用量是上游返回的快照数据，不是计费数据。 |
| 版本与测试 | 宽 peer 范围是安装条件，不是全部 Core / 平台版本实机兼容证明；隔离测试不替代真实账号与 GUI 验收。 |

## 兼容性与验证范围

| 项目 | 当前声明 / 证据 |
|---|---|
| Node.js | `>=22.19` |
| 当前源码的 DSH Core peer 范围 | `>=0.2.2-rc.1 <0.2.2-rc.3 \|\| >=0.2.2-rc.5 <0.2.3-0 \|\| >=0.2.3-alpha.3 <0.2.4-0`；运行期使用宿主的 LLM、子进程、Typert、附件和凭据模块 |
| Cordis peer 范围 | `~4.1.0 \|\| ~4.2.0-alpha.2` |
| 开发契约基准 | DSH Core **0.2.3-alpha.3**、Cordis **4.2.0-alpha.2**（DSH NEXT 2.0.25-next 内置） |
| 上游协议 | AI Studio `generativelanguage.googleapis.com/v1beta`、Vertex AI `aiplatform.googleapis.com` REST v1。Antigravity 委派使用本机 `agy acp` 的 ACP v1 stdio 接口，手动查询订阅额度使用 CLI 1.5.22+ 的 `agy usage --json`。 |
| 验证范围 | 设置页和控件由真实 React 组件配合模拟宿主验证。新鉴权方式尚待真实云账号逐一验收，Colab 的账号余额、付费 VM 与实际执行也待验证。Antigravity 已实测官方 CLI 安装和未登录响应，已登录任务与桌面审批仍待验收。[开发与验证](docs/development.md) · [AI Studio 早期上游实测](docs/aistudio-provider-design.md#11-真实-key-探针核实结论2026-11-27) |

插件复用宿主的核心模块，不私装固定的旧版本。附件和凭据**服务**仍按功能使用：没有附件服务时可文本聊天，没有凭据服务时 AI Studio 无法读取 API key。[完整声明与验证方法](docs/development.md)
```

</details>

**依据 2 · 源码核查**：[src/aistudio/index.ts:126-150](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/src/aistudio/index.ts#L126-L150)

关闭状态与注册变更

<details>
<summary>查看原文（25行）</summary>

```text
    })
    let lastRef = bus.credentialRef()
    const unsubscribe = bus.subscribe(() => {
      const ref = bus.credentialRef()
      if (ref !== lastRef) { lastRef = ref; ++credentialRevision; adapter.invalidateOperations() }
      if (!bus.enabled()) adapter.invalidateOperations()
      const before = registration
      try {
        syncRegistration(bus.enabled())
        if (registration === before) notifyModels()
      } catch { ctx.logger?.warn?.('antigravity-aistudio: 路由注册失败') }
    })
    yield () => {
      unsubscribe()
      offCredential()
      ++credentialRevision
      credentialChanges.delete(bindingChanged)
      adapter.dispose()
      try { registration?.() } finally {
        registration = undefined
        void fetch.close().catch(() => ctx.logger?.warn?.('antigravity-aistudio: 代理连接回收失败'))
      }
    }
    syncRegistration(bus.enabled())
  }, 'antigravity-aistudio 路由生命周期清理')
```

</details>

**依据 3 · 源码核查**：[src/vertex/index.ts:116-135](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/src/vertex/index.ts#L116-L135)

注销和监听资源清理

<details>
<summary>查看原文（20行）</summary>

```text
    if (settings.enabled() && unregister === undefined) unregister = ctx.llm.registerAdapter([VERTEX_PROVIDER_ID], adapter)
    else if (!settings.enabled() && unregister !== undefined) { const remove = unregister; unregister = undefined; remove() }
    else if (unregister !== undefined) notify(ctx)
  }

  ctx.effect(function* () {
    const unsubscribe = settings.subscribe(() => {
      try { refresh() } catch { ctx.logger?.warn?.('antigravity-vertex-ai: 路由刷新失败') }
    })
    yield () => {
      inspection.abort()
      adapter.dispose()
      unsubscribe()
      try { unregister?.() } finally {
        unregister = undefined
        void fetch.close().catch(() => ctx.logger?.warn?.('antigravity-vertex-ai: 代理连接回收失败'))
      }
    }
    refresh()
  }, 'Vertex AI 路由生命周期')
```

</details>

#### 缺口

- 实际的费用、停止和恢复时间都缺固定运行证据。
  **影响**：无法按 UI 估计月成本或稳定性。
  **进一步探讨**：用单模型样本回查所属项目、用量，并验证可停。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何时值得把 Google 工作流搬到 DSH？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

在已获访问的一个项目中，用同一小任务比较原有 Google 客户端和 DSH 适配器。先选一个 provider，保持额外执行功能关闭，记录调用使用的项目、结果、失败和退出，随后再分开检验权限边界。假设统一入口可减少人工转抄但保留项目身份和可回查计量；若这些丢失或变得难排错则保留原入口。

#### 证据与依据

**依据 1 · 源码核查**：[src/aistudio/index.ts:102-113](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/src/aistudio/index.ts#L102-L113)

可作为单模型接线验收基准

<details>
<summary>查看原文（12行）</summary>

```text
  const syncRegistration = (enabled: boolean): void => {
    const want = enabled && ctx.llm !== undefined
    if (want && registration === undefined) {
      registration = ctx.llm.registerAdapter([AISTUDIO_PROVIDER_ID], adapter)
      ctx.logger?.info?.('antigravity-aistudio: AI Studio 路由已注册')
    } else if (!want && registration !== undefined) {
      registration()
      registration = undefined
      ctx.logger?.info?.('antigravity-aistudio: AI Studio 路由已注销')
    }
  }

```

</details>

**依据 2 · 源码核查**：[src/vertex/index.ts:107-121](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/src/vertex/index.ts#L107-L121)

独立切换 provider

<details>
<summary>查看原文（15行）</summary>

```text
  let unregister: (() => void) | undefined
  const refresh = () => {
    const current = operationScope()
    if (lastScope !== current) {
      lastScope = current
      inspection.abort()
      inspection = new AbortController()
    }
    adapter.syncScope()
    if (settings.enabled() && unregister === undefined) unregister = ctx.llm.registerAdapter([VERTEX_PROVIDER_ID], adapter)
    else if (!settings.enabled() && unregister !== undefined) { const remove = unregister; unregister = undefined; remove() }
    else if (unregister !== undefined) notify(ctx)
  }

  ctx.effect(function* () {
```

</details>

**依据 3 · 作者声明**：[README.md:77-86](https://github.com/KouzakiUmi/dsh-google-one/blob/1f43528d85e2d9f79b8e9112fb80bbcad3b202a1/README.md#L77-L86)

作者列明正式接受缺口

<details>
<summary>查看原文（10行）</summary>

```text
| 项目 | 当前声明 / 证据 |
|---|---|
| Node.js | `>=22.19` |
| 当前源码的 DSH Core peer 范围 | `>=0.2.2-rc.1 <0.2.2-rc.3 \|\| >=0.2.2-rc.5 <0.2.3-0 \|\| >=0.2.3-alpha.3 <0.2.4-0`；运行期使用宿主的 LLM、子进程、Typert、附件和凭据模块 |
| Cordis peer 范围 | `~4.1.0 \|\| ~4.2.0-alpha.2` |
| 开发契约基准 | DSH Core **0.2.3-alpha.3**、Cordis **4.2.0-alpha.2**（DSH NEXT 2.0.25-next 内置） |
| 上游协议 | AI Studio `generativelanguage.googleapis.com/v1beta`、Vertex AI `aiplatform.googleapis.com` REST v1。Antigravity 委派使用本机 `agy acp` 的 ACP v1 stdio 接口，手动查询订阅额度使用 CLI 1.5.22+ 的 `agy usage --json`。 |
| 验证范围 | 设置页和控件由真实 React 组件配合模拟宿主验证。新鉴权方式尚待真实云账号逐一验收，Colab 的账号余额、付费 VM 与实际执行也待验证。Antigravity 已实测官方 CLI 安装和未登录响应，已登录任务与桌面审批仍待验收。[开发与验证](docs/development.md) · [AI Studio 早期上游实测](docs/aistudio-provider-design.md#11-真实-key-探针核实结论2026-11-27) |

插件复用宿主的核心模块，不私装固定的旧版本。附件和凭据**服务**仍按功能使用：没有附件服务时可文本聊天，没有凭据服务时 AI Studio 无法读取 API key。[完整声明与验证方法](docs/development.md)
```

</details>

#### 缺口

- 无同版本真实项目的人工成本对照。
  **影响**：暂不建议同时启用全部能力。
  **进一步探讨**：同一模型和测试任务分别执行现用路径和新路径。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

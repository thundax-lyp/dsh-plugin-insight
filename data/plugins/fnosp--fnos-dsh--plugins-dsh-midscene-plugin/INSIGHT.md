# Midscene Bridge

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8f08854](https://github.com/FNOSP/fnos-dsh/tree/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin)

<!-- BEGIN META -->
[![GitHub ★ 132](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=132&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FNOSP/fnos-dsh) [![npm 30d 3,028](https://img.shields.io/static/v1?label=npm+30d&message=3%2C028&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-midscene) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-midscene)
<!-- END META -->

> **功能**：让 Midscene 的受控界面测试通过本地桥复用 DSH 模型，支持职责选模与图像请求。

> **亮点**：[Q01](#research-q01) 共享宿主模型管理，[Q02](#research-q02) 依据自动化职责选择或继承适用模型。

> **主要限制**：[Q03](#research-q03) 说明信任范围落在单一可信本机环境及实际选定 provider。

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
  - [Q01 · 宿主怎样开闭桥并供给 Midscene？](#detail-section-11)
  - [Q02 · 各职责怎样选择模型并处理图片？](#detail-section-12)
  - [Q03 · 本机接入和凭据边界是什么？](#detail-section-13)
  - [Q04 · 怎样衡量对受控 UI 回归的价值？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已用 DSH 管理模型的开发者想让 Midscene 在自有应用的测试环境复用模型。

在独立测试环境为 Midscene 单独配置同一模型提供方，测量相同断言的安装和运行成本。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 桥接 | 复用 DSH 配置模型 | 限可信本机环境 |
| 选模 | 按职责配置与回退 | 视觉任务需识图模型及附件 |
| 设置 | 展示配置与支持诊断 | 依赖宿主设置和 Web 服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 固定兼容 DSH 与 LLM | 必需 | 加载桥与调度模型 | 服务无法接入 |
| 视觉模型和附件服务 | 图像任务必需 | 处理截图 | 图像请求明确失败 |
| Midscene 运行环境 | 执行界面测试需要 | 操作测试场景 | 仅剩模型桥功能 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 开发者选可用测试 model | 归因与预设一致 |
| 核对 | 在自有合成页面跑相同断言 | 逐项验证最终状态 |
| 退出 | 停止隔离 profile 或回人工 | 不要使用带个人数据截图 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和模型配置 | 隔离、模型核对 | 耗时未测 |
| 运行 | 截图及模型 tokens | 确认路由与测试结果 | 费用未测 |
| 恢复 | 本地配置和日志 | 更新或切换设置 | 兼容成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 配置复用 | 模型层提供统一目录 | 接入到底省多少时间 |
| 可诊断 | 型号与错误能返回 | 运行中的诊断一致性 |
| 图片 | 有附件和能力校验 | 实际跨平台界面结果 |

> **思考**：[Q03](#research-q03) 说明信任范围落在单一可信本机环境及实际选定 provider。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 共享宿主模型管理，[Q02](#research-q02) 依据自动化职责选择或继承适用模型。

桥与设置、技能分开装载，模型目录共同刷新，推理流使用可取消控制。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 说明信任范围落在单一可信本机环境及实际选定 provider。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 给出主机可控和合成页面的本地对照。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码和构建入口，未构建、启动或运行目标，也未验收各平台界面。

- 已检查：作者 README、包清单、源码路径 plugins/dsh-midscene-plugin/cordis.patch.yml、plugins/dsh-midscene-plugin/package.json、plugins/dsh-midscene-plugin/src/host/bridge-server.ts、plugins/dsh-midscene-plugin/src/host/convert.ts、plugins/dsh-midscene-plugin/src/host/model-choice.ts、plugins/dsh-midscene-plugin/src/index.ts、plugins/dsh-midscene-plugin/tsdown.config.ts 及固定范围 inventory；组件：plugins/dsh-midscene-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 plugins/dsh-midscene-plugin 的 Host、模型桥、构建和可选 Web/Skill 接线。任务范围限于授权测试。
- 下一步：建议用孤立宿主、占位配置和合成页面，核对端口生命周期、模型归因及同样测试断言。

**分析版本**

- **仓库**：[FNOSP/fnos-dsh](https://github.com/FNOSP/fnos-dsh)
- **版本号**：8.3.35（[固定提交 8f08854](https://github.com/FNOSP/fnos-dsh/tree/8f0885437d5184993d66299ee391c22029c222d1)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 复用配置可能降低受控界面测试接入时间，附带本机路由、截图和模型归因排查成本。

建议用孤立宿主、占位配置和合成页面，核对端口生命周期、模型归因及同样测试断言。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 24 | 5172 | — | — | 47917 |
| .ts | source | 26 | 4273 | 2603 | 1448 | — |
| .tsx | source | 2 | 437 | 301 | 104 | — |
| .ts | test | 14 | 3046 | 2443 | 395 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/FNOSP/fnos-dsh/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=7&color=737b86&logo=github)](https://github.com/FNOSP/fnos-dsh/issues?q=is%3Aissue+created%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z) [![近30天关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/FNOSP/fnos-dsh/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-09T02%3A26%3A15.955Z..2026-12-09T02%3A26%3A15.955Z)



统计日期：2026-12-09。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：Midscene 的界面回归怎样分享宿主模型，并核对回环与数据边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 宿主怎样开闭桥并供给 Midscene？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

本插件为使用 Midscene 做自有界面回归的人复用已配置的 DSH 模型。Cordis 挂载独立软件包，构建配置将 Host 和浏览器模块分开。宿主注入 llm 并创建回环服务，在 effect 卸载时停止；端口跳号可尝试写回设置。启动失败进宿主日志。设置页面、Skill 和附件支持有各自依赖，其中附件缺失只影响带图像的请求。客户端设置是桥的配置表面，Midscene 侧负责界面驱动，桥只转换模型请求。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-midscene-plugin/cordis.patch.yml:8-10](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/cordis.patch.yml#L8-L10)

独立挂载。

```text
- insert:
    - id: dsh-midscene
      name: '@tnnevol/dsh-midscene'
```

**依据 2 · 源码核查**：[plugins/dsh-midscene-plugin/tsdown.config.ts:69-92](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/tsdown.config.ts#L69-L92)

宿主构建入口。

<details>
<summary>查看原文（24行）</summary>

```text
  {
    entry: { index: 'src/index.ts' },
    outDir: 'lib',
    format: ['esm'],
    platform: 'node',
    target: 'es2024',
    fixedExtension: false,
    dts: true,
    clean: true,
    define: {
      __DSH_MIDSCENE_VERSION__: JSON.stringify(PACKAGE_VERSION),
    },
    deps: {
      // 官方包由宿主提供：内联会复制一份宿主实现并让服务解析路径分叉。
      // schemastery 必须外置：内联会把它的类型带进 d.ts 推导链，声明文件
      // 生成会报 “inferred type cannot be named without a reference to …”。
      neverBundle: [
        '@deepseek-ai/cordis',
        '@deepseek-ai/dsh-host-webserver',
        '@deepseek-ai/dsh-llm',
        '@deepseek-ai/dsh-settings',
        '@deepseek-ai/dsh-skill',
        '@deepseek-ai/schemastery',
      ],
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-midscene-plugin/tsdown.config.ts:95-107](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/tsdown.config.ts#L95-L107)

浏览器模块入口。

<details>
<summary>查看原文（13行）</summary>

```text
  {
    // 浏览器半侧：插件详情页的接入设置区块。独立产物、独立外置表——客户端模块
    // 图与宿主模块图不共享，混在一个 entry 里会让宿主依赖被拖进浏览器包。
    entry: { client: 'src/client/index.tsx' },
    outDir: 'lib',
    format: 'cjs',
    platform: 'browser',
    dts: false,
    // 与宿主半侧共用 lib 目录但不清空（clean: true 会删掉刚产出的 index.js）。
    clean: false,
    deps: {
      ...dshSemiClientDeps.deps,
      neverBundle: [...CLIENT_EXTERNALS],
```

</details>

**依据 4 · 源码核查**：[plugins/dsh-midscene-plugin/src/index.ts:133-190](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/index.ts#L133-L190)

依赖到桥、生命周期和目录更新。

<details>
<summary>查看原文（58行）</summary>

```text
  // 附件服务：`profile` 未挂载时缺席（图片请求会得到明确错误而不是崩溃）。
  const attachments = (): AttachmentStore | undefined =>
    ctx.get('attachments') as AttachmentStore | undefined

  // 「跟随 DSH 当前模型」的读取面：`agentDefaultModel` 是设置页模型选择器所写的
  // 服务，缺席时（精简 profile）回落 undefined，此时桥走兜底逻辑。
  const sessionModel: SessionModelReader = {
    current: () => {
      const service = ctx.get('agentDefaultModel') as { currentSelection?: () => { provider?: string, model?: string } } | undefined
      const selection = service?.currentSelection?.()
      if (selection?.provider === undefined || selection.model === undefined) return undefined
      return `${selection.provider}/${selection.model}`
    },
  }

  const bridge = new BridgeServer({
    llm: ctx.llm,
    attachments: attachments(),
    config: effective,
    sessionModel,
    log,
  })

  ctx.effect(() => {
    void bridge.start().then(
      actualPort => {
        // 端口被占用而自动跳号时把**实际**端口写回配置：这样重启后首选端口就是
        // 可用的那个，不会每次都重新扫描；用户重新拉 .env 也能拿到一致的地址。
        if (actualPort === undefined || actualPort === live.port) return
        ctx.inject(['settings'], (scoped) => {
          const settings = scoped.settings as unknown as {
            update: (ns: string, patch: object) => Promise<void>
          }
          void settings.update(MIDSCENE_SETTINGS_NAMESPACE, { port: actualPort }).then(
            () => { log(`已将实际端口 ${actualPort} 写回插件配置`) },
            (error: unknown) => { log(`写回实际端口失败：${String(error)}（本次运行仍使用 ${actualPort}）`) },
          )
        })
      },
      (error: unknown) => {
        // 启动失败必须让用户看见原因（整段端口被占用是最常见的一种）：记 error 级
        // 日志。不 rethrow——effect 回调是同步的，抛出会变成未处理的拒绝；日志是
        // 用户在 DSH 启动输出里能看到的位置。
        logger.error(`[midscene] ${error instanceof Error ? error.message : String(error)}`)
      },
    )
    // 释放时等 stop 完成（端口真正释放后才返回），否则 HMR 后新实例会撞上
    // 尚未释放的端口。
    return async () => { await bridge.stop() }
  }, 'dsh-midscene: loopback OpenAI bridge')

  // 目录缓存跟随提供方变化：新装提供方插件、配置新自定义端点后目录即时更新。
  ctx.effect(() => {
    const refresh = (): void => {
      bridge.catalog.invalidate()
      log('检测到提供方变化，模型目录缓存已失效')
    }
    return ctx.on('llm/adapters-updated', refresh)
```

</details>

**依据 5 · 源码核查**：[plugins/dsh-midscene-plugin/src/index.ts:222-243](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/index.ts#L222-L243)

设置与技能接线。

<details>
<summary>查看原文（22行）</summary>

```text
      // 「当前会实际使用的模型」：家族由它推导，设置页也用它说明「正在用哪个模型」。
      // 复用桥的同一套决策（chooseModel），保证设置页显示与真实调用一致。
      resolveModel: async () => await bridge.resolveModel(),
      // 各职责的模型决策结果：设置页的 Tabs 与接入配置预览都据此渲染。
      resolveSlots: async () => await bridge.resolveSlots(),
      update: async patch => { await settings.update(MIDSCENE_SETTINGS_NAMESPACE, patch) },
      log,
    })
    log('已注册接入设置端点')
  })

  // 技能内置分发：注册表缺席（精简 profile）时跳过，不影响桥。
  ctx.effect(() => {
    const skills = ctx.get('skills')
    if (skills === undefined) {
      log('技能注册表不可用，跳过内置技能分发')
      return () => {}
    }
    const dispose = registerBundledSkills(skills as never)
    log('已注册内置 Midscene 浏览器自动化技能')
    return dispose
  }, 'dsh-midscene: bundled skills')
```

</details>

#### 缺口

- 未安装或构建目标包
  **影响**：无法断言分发构件与运行中的桥状态
  **进一步探讨**：仅在隔离授权宿主未来核对插件就绪与卸载

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 各职责怎样选择模型并处理图片？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

默认职责用已存在的显式配置；没有可用指定时选能识图的宿主当前模型，接着取首个视觉模型。没有视觉模型时可回落到首个目录项，带图像的请求仍会报能力错误。定位、规划、页面理解可以各用专用配置，未配置时继承默认；目录缺项时回退并记录。桥将允许的内嵌图片存成宿主附件，为选定 provider 生成消息，可返回聚合或流式响应。请求中止和等待超时通过 AbortController 传递，实际费用与提供方中止语义需另验。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-midscene-plugin/src/host/model-choice.ts:59-95](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/host/model-choice.ts#L59-L95)

默认选择次序。

<details>
<summary>查看原文（37行）</summary>

```text
export function chooseModel(
  snapshot: ModelCatalogSnapshot,
  configured: string,
  session: SessionModelReader,
): ModelChoice | undefined {
  if (snapshot.entries.length === 0) return undefined
  const byId = new Map(snapshot.entries.map(entry => [entry.id, entry]))
  const skippedConfigured: string[] = []

  // 1) 用户显式指定：存在着就用它。
  if (configured.trim() !== '') {
    const entry = byId.get(configured)
    if (entry !== undefined) return { entry, source: 'configured', skippedConfigured }
    // 配了但目录里没有（提供方被卸载或模型改名）：如实登记，让设置页能提示，
    // 而不是静默改用别的模型。
    skippedConfigured.push(configured)
  }

  // 2) 跟随 DSH 当前模型选择——但**只在它具备图片能力时**。
  //
  //    会话模型是用户为日常对话选的，不一定是给 Midscene 用的；选到纯文本模型时
  //    Midscene 无法工作（它靠截图理解页面）。这种情况跳过并落到下面的兜底，比让用户
  //    对着「模型不支持图片」的错误自己排查更省事——毕竟用户并没有为 Midscene 指定过模型。
  const current = session.current()
  const currentEntry = current === undefined ? undefined : byId.get(current)
  if (currentEntry !== undefined && currentEntry.vision === true) {
    return { entry: currentEntry, source: 'session', skippedConfigured }
  }
  if (currentEntry !== undefined) skippedConfigured.push(currentEntry.id)

  // 3) 兜底：目录里第一个具备图片能力的模型。会话模型不可用（无视觉能力或未选择）时
  //    走这里——Midscene 必须有识图模型才能工作。
  const vision = snapshot.entries.find(entry => entry.vision === true)
  if (vision !== undefined) return { entry: vision, source: 'fallback', skippedConfigured }

  // 目录里连一个图片模型都没有：退回第一个，让能力门控如实报错。
  return { entry: snapshot.entries[0]!, source: 'fallback', skippedConfigured }
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-midscene-plugin/src/host/model-choice.ts:156-190](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/host/model-choice.ts#L156-L190)

职责的独立配置及继承。

<details>
<summary>查看原文（35行）</summary>

```text
export function resolveIntentModels(
  snapshot: ModelCatalogSnapshot,
  config: IntentModelConfig,
  session: SessionModelReader,
): Record<MidsceneIntent, IntentModelChoice> {
  const defaultChoice = chooseModel(snapshot, config.model, session)
  const defaultModelId = defaultChoice?.entry.id
  const defaultFamily = resolveFamily(defaultModelId ?? config.family).family

  const slots = {} as Record<MidsceneIntent, IntentModelChoice>
  slots.default = {
    intent: 'default',
    modelId: defaultModelId,
    family: defaultFamily,
    dedicated: false,
    source: defaultChoice?.source ?? 'fallback',
    skippedConfigured: defaultChoice?.skippedConfigured ?? [],
  }

  for (const intent of DEDICATED_INTENTS) {
    const configured = (config[INTENT_CONFIG_FIELD[intent]] ?? '').trim()
    // 未配置：沿用默认职责（不写专用变量组，上游自己会回落）。
    if (configured === '') {
      slots[intent] = {
        intent,
        modelId: defaultModelId,
        family: defaultFamily,
        dedicated: false,
        source: 'inherited',
        skippedConfigured: [],
      }
      continue
    }
    const entry = snapshot.entries.find(candidate => candidate.id === configured)
    // 配了但目录里没有：回落默认职责并如实登记，不静默改选别的模型。
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-midscene-plugin/src/host/convert.ts:134-171](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/host/convert.ts#L134-L171)

图片能力、格式和附件校验。

<details>
<summary>查看原文（38行）</summary>

```text
    if (isImagePart(part)) {
      const url = part.image_url?.url
      if (typeof url !== 'string') {
        throw new RequestConversionError(`messages[${index}]: image_url.url must be a string`, 400, 'invalid_request_error')
      }
      if (!context.supportsImage) {
        throw new RequestConversionError(
          `messages[${index}]: the selected model does not accept image input; choose a model with "vision": true from /v1/models`,
          400,
          'invalid_request_error',
        )
      }
      const parsed = parseDataUri(url)
      if (parsed === undefined) {
        throw new RequestConversionError(
          `messages[${index}]: image_url.url must be a base64 data URI of type png/jpeg/webp/gif`,
          400,
          'invalid_request_error',
        )
      }
      pendingImages.push(parsed)
    }
  }

  if (pendingImages.length > 0) {
    if (context.attachments === undefined) {
      throw new RequestConversionError(
        'image input requires the DSH attachment service, which is unavailable in this profile',
        503,
        'service_unavailable',
      )
    }
    const refs = await context.attachments.saveImages(
      pendingImages.map(image => ({ data: image.data, mediaType: image.mediaType })),
    )
    // 图片块按原顺序追加：OpenAI 客户端把图片放在哪一段就落在哪一段之后，
    // 顺序对视觉理解有影响（先图后文与先文后图会得到不同回答）。
    for (const ref of refs) blocks.push({ type: 'image', attachment: ref })
```

</details>

**依据 4 · 源码核查**：[plugins/dsh-midscene-plugin/src/host/bridge-server.ts:679-704](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/host/bridge-server.ts#L679-L704)

中止、模型调用和缓冲。

<details>
<summary>查看原文（26行）</summary>

```text
    const wantsStream = body.stream === true
    const id = `chatcmpl-${Math.random().toString(36).slice(2, 12)}`
    const created = Math.floor(Date.now() / 1000)
    if (this.deps.config.logRequests) {
      this.deps.log(`请求 ${attribution}（${wantsStream ? 'stream' : 'buffered'}，${converted.messages.length} 条消息${supportsImage ? '' : '，无图片能力'}）`)
    }

    const controller = new AbortController()
    // 客户端断开时中止上游调用：否则模型会继续生成、按提供方计费。
    response.on('close', () => { controller.abort() })
    const timeoutMs = this.deps.config.requestTimeoutMs
    const timer = timeoutMs > 0 ? setTimeout(() => controller.abort(), timeoutMs) : undefined
    // 提供方按会话路由/缓存时依赖 sessionId（如 opencode 的 x-opencode-session 头）；
    // 不支持的提供方会忽略它，因此对所有提供方都安全。
    const stream = this.deps.llm.stream({
      ...options,
      sessionId: this.#sessionId,
      signal: controller.signal,
    })

    try {
      if (!wantsStream) {
        const answer = await aggregateStream(stream)
        if (answer.failure !== undefined) {
          // 提供方在流内报告失败：以标准错误格式返回，而不是一个空回答。
          sendError(
```

</details>

#### 缺口

- 未运行不同模型或截图样本
  **影响**：没有可比较的兼容或费用证据
  **进一步探讨**：使用合成截图与预设模型核对实际选择和错误可见性

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 本机接入和凭据边界是什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

服务绑定回环。桥有推理请求密钥，首次会通过宿主设置尽力持久化，失败使用进程临时值。源码也提供用于本机初始化、无需预先持有桥密钥的配置读取，故同机持有回环访问能力的应用处于信任范围。应将本地接入视为单一可信环境中的配置便利，不能作为同机多用户的授权隔离。模型 provider 的凭据由 DSH 模型层使用，截图内容会交给所选 provider，数据是否出机要按该 provider 确认。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-midscene-plugin/src/host/bridge-server.ts:365-373](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/host/bridge-server.ts#L365-L373)

回环监听由宿主桥拥有。

```text
      }
      const onListening = (): void => {
        server.removeListener('error', onError)
        resolve(server)
      }
      server.once('error', onError)
      server.once('listening', onListening)
      server.listen(port, BRIDGE_HOST)
    })
```

**依据 2 · 源码核查**：[plugins/dsh-midscene-plugin/src/host/bridge-server.ts:402-415](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/host/bridge-server.ts#L402-L415)

推理密钥检查。

<details>
<summary>查看原文（14行）</summary>

```text
  #authorized(request: IncomingMessage): boolean {
    const expected = this.deps.config.apiKey
    const header = request.headers.authorization
    const bearer = typeof header === 'string' && header.startsWith('Bearer ') ? header.slice(7) : undefined
    const apiKey = request.headers['x-api-key']
    const provided = bearer ?? (typeof apiKey === 'string' ? apiKey : undefined)
    // 定长比较：避免按字符提前返回造成的时序差异。
    if (provided === undefined || provided.length !== expected.length) return false
    let diff = 0
    for (let index = 0; index < expected.length; index += 1) {
      diff |= expected.charCodeAt(index) ^ provided.charCodeAt(index)
    }
    return diff === 0
  }
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-midscene-plugin/src/host/bridge-server.ts:425-429](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/host/bridge-server.ts#L425-L429)

源码说明本机可见与密钥意图。

```text
    try {
      // 接入密钥校验：桥只绑回环，但同一台机器上的其它进程也能访问回环端口；
      // 密钥把「本机任意进程」与「持有配置的 Midscene」区分开。
      //
      // **密钥守住的是「推理」**（会消耗提供方额度的那次调用），只读的发现类端点
```

**依据 4 · 源码核查**：[plugins/dsh-midscene-plugin/src/index.ts:198-209](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/index.ts#L198-L209)

持久化失败退回临时密钥。

<details>
<summary>查看原文（12行）</summary>

```text
  ctx.inject(['webServer', 'settings'], (scoped) => {
    const settings = scoped.settings as unknown as {
      update: (ns: string, patch: object, expectedRevision?: number) => Promise<void>
    }
    // registerMidsceneSettingsRoutes 自己用 ctx.effect 托管两个路由的释放。
    // 首次安装：把兜底密钥写回配置，之后重启保持同一把（否则已复制到 .env 的用户会 401）。
    if (live.apiKey.length === 0) {
      void settings.update(MIDSCENE_SETTINGS_NAMESPACE, { apiKey: apiKey() }).then(
        () => { log('已生成并保存接入密钥（可在插件设置页查看或重新生成）') },
        (error: unknown) => { log(`保存接入密钥失败：${String(error)}（本次运行使用临时密钥）`) },
      )
    }
```

</details>

**依据 5 · 源码核查**：[plugins/dsh-midscene-plugin/src/host/bridge-server.ts:693-700](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/host/bridge-server.ts#L693-L700)

进入 Host LLM 的 provider 调用。

```text
    const stream = this.deps.llm.stream({
      ...options,
      sessionId: this.#sessionId,
      signal: controller.signal,
    })

    try {
      if (!wantsStream) {
```

#### 缺口

- 未进行本机隔离和数据流验收
  **影响**：不能判断具体宿主 profile 的多用户保护及远程提供方数据路径
  **进一步探讨**：在没有真实凭据的隔离环境核查访问权限与日志，使用合成画面

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样衡量对受控 UI 回归的价值？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

已使用 DSH 模型的开发者可比较在专用测试 profile 复用模型与为 Midscene 单独配置测试提供方。使用无个人信息的本地合成页面、相同模型和固定导航断言，记录首次配置时间、各职责实际模型、响应时延、令牌用量和失败报告。待验证假设是共享模型可少维护一份 provider 配置，同时增加本机桥和截图转换依赖。截图落到非预设提供方或不能辨别模型归因时结束，回到人工方案。静态证据不证明各平台执行成功。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-midscene-plugin/package.json:54-66](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/package.json#L54-L66)

宿主版本和既有检查入口。

<details>
<summary>查看原文（13行）</summary>

```text
  "engines": {
    "node": ">=24.9.0",
    "dsh": "0.2.2-rc.5"
  },
  "scripts": {
    "build": "tsdown",
    "dev": "tsdown --watch",
    "typecheck": "tsc -p tsconfig.json",
    "check": "pnpm run typecheck && pnpm run test",
    "prepublishOnly": "pnpm run check",
    "publish:next": "pnpm publish --tag next --access public",
    "test": "vitest run --config vitest.config.ts",
    "test:e2e": "midscene-test --config tests/e2e/midscene.config.ts",
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-midscene-plugin/src/index.ts:210-226](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/index.ts#L210-L226)

模型与专用职责 的共同观测面。

<details>
<summary>查看原文（17行）</summary>

```text
    registerMidsceneSettingsRoutes(scoped as unknown as Context, {
      readConfig: () => effective,
      // 复用桥的目录缓存：设置界面的下拉与 /v1/models 同源，不会出现「界面上有、
      // 桥上查不到」的不一致；提供方变化时缓存失效逻辑也只需要维护一处。
      listModels: async () => {
        const snapshot = await bridge.catalog.get()
        return snapshot.entries.map(entry => ({
          id: entry.id,
          vision: entry.vision === true,
          ...entry.name === undefined ? {} : { name: entry.name },
        }))
      },
      // 「当前会实际使用的模型」：家族由它推导，设置页也用它说明「正在用哪个模型」。
      // 复用桥的同一套决策（chooseModel），保证设置页显示与真实调用一致。
      resolveModel: async () => await bridge.resolveModel(),
      // 各职责的模型决策结果：设置页的 Tabs 与接入配置预览都据此渲染。
      resolveSlots: async () => await bridge.resolveSlots(),
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-midscene-plugin/src/host/bridge-server.ts:679-704](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-midscene-plugin/src/host/bridge-server.ts#L679-L704)

可观察请求路径和终止。

<details>
<summary>查看原文（26行）</summary>

```text
    const wantsStream = body.stream === true
    const id = `chatcmpl-${Math.random().toString(36).slice(2, 12)}`
    const created = Math.floor(Date.now() / 1000)
    if (this.deps.config.logRequests) {
      this.deps.log(`请求 ${attribution}（${wantsStream ? 'stream' : 'buffered'}，${converted.messages.length} 条消息${supportsImage ? '' : '，无图片能力'}）`)
    }

    const controller = new AbortController()
    // 客户端断开时中止上游调用：否则模型会继续生成、按提供方计费。
    response.on('close', () => { controller.abort() })
    const timeoutMs = this.deps.config.requestTimeoutMs
    const timer = timeoutMs > 0 ? setTimeout(() => controller.abort(), timeoutMs) : undefined
    // 提供方按会话路由/缓存时依赖 sessionId（如 opencode 的 x-opencode-session 头）；
    // 不支持的提供方会忽略它，因此对所有提供方都安全。
    const stream = this.deps.llm.stream({
      ...options,
      sessionId: this.#sessionId,
      signal: controller.signal,
    })

    try {
      if (!wantsStream) {
        const answer = await aggregateStream(stream)
        if (answer.failure !== undefined) {
          // 提供方在流内报告失败：以标准错误格式返回，而不是一个空回答。
          sendError(
```

</details>

#### 缺口

- 没有实际 UI 和模型账单
  **影响**：不能估算收益或断言跨平台兼容
  **进一步探讨**：固定参数并记录人工设置和合成测试差异

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

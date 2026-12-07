# DSH CodeArts Connect

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[25768f5](https://github.com/elegant01/dsh-codearts/tree/25768f5db5a6e21f8c6176b46459e73080aa013f)

<!-- BEGIN META -->
[![GitHub ★ 32](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=32&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/elegant01/dsh-codearts) [![npm 30d 12,283](https://img.shields.io/static/v1?label=npm+30d&message=12%2C283&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codearts) [![最新发布 2026-12-04](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-04&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codearts)
<!-- END META -->

> **功能**：在 DSH 装配 CodeArts 模型适配器、模型目录和本机状态界面。

> **亮点**：把模型选择和本机用量入口留在 DSH，减少已有双客户端的切换步骤。[Q01](#research-q01) [Q04](#research-q04)

> **主要限制**：可用模型由授权与兼容情况共同决定；本机用量和取消状态无法确认官方配额。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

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
  - [Q01 · 已有账号的使用者在 DSH 中会得到什么？](#detail-section-11)
  - [Q02 · 出现空模型或兼容错误时如何定位？](#detail-section-12)
  - [Q03 · 等待、满载和停止状态如何理解？](#detail-section-13)
  - [Q04 · 本机计量与凭证边界如何核查？](#detail-section-14)
  - [Q05 · 怎样决定模型接入能否替代切换客户端？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 CodeArts 授权且在 DSH 完成日常任务的人，可让同一宿主访问自己的模型。[Q01](#research-q01)

在官方客户端选同模型并手工附带文本结果。[Q05](#research-q05)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型适配器 | 在 DSH 选择获授权模型 | 需实际兼容与合法授权 |
| 启动和用量状态 | 检查本机接线及活动 | 官方配额应独立核验 |
| Web 设置 | 统一宿主入口 | 需合适的本机上下文 |

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH 和 pi-ai | 需要 | 接模型适配器 | 无法登记或对话失败 |
| 已授权 CodeArts | 需要 | 从上游选择模型 | 模型可能不可见 |
| Web 插槽 | 界面需要 | 显示设置与状态 | 通过宿主配置排查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 装配 | 用户检查固定插件及宿主 | 模型目录可见 |
| 试答 | 用户单模型单账号问一个文本问题 | 完成并核对官方状态 |
| 回退 | 用户复用原官方客户端 | 不依赖本机计量做账 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 接入 | 依赖已有授权 | 核对版本和目录 | 时长未知 |
| 持续 | 官方账号实际用量 | 核对失败和状态 | 本机数据不代表额度 |
| 退出 | 保留原官方入口 | 复查本机配置 | 恢复时间未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 模型调用 | 登记适配器和目录 | 目标宿主可用性 |
| 回执 | 本地启动和等待状态 | 实际停止尾部 |
| 计量 | 本机累计记录 | 上游结算 |

> **思考**：可用模型由授权与兼容情况共同决定；本机用量和取消状态无法确认官方配额。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把模型选择和本机用量入口留在 DSH，减少已有双客户端的切换步骤。[Q01](#research-q01) [Q04](#research-q04)

拆开目录登记、附件/兼容、运行等待和计量验收。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

可用模型由授权与兼容情况共同决定；本机用量和取消状态无法确认官方配额。[Q02](#research-q02) [Q03](#research-q03) [Q04](#research-q04)

<a id="detail-section-6"></a>

### 1.5 使用建议

选一个官方允许的模型做单账号试点，复查官方用量并保持退出路径。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认安装入口与失败分支，未调用宿主或外部模型。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/client/index.tsx、src/index.ts、src/loopback.ts、src/queue.ts、src/web-status.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的宿主模型接入、单账号状态和本地计量。
- 下一步：只查固定源码和可能失败的状态分支，未执行工具、未接触凭据。

**分析版本**

- **仓库**：[elegant01/dsh-codearts](https://github.com/elegant01/dsh-codearts)
- **版本号**：1.4.18（[固定提交 25768f5](https://github.com/elegant01/dsh-codearts/tree/25768f5db5a6e21f8c6176b46459e73080aa013f)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

获得版本与账号正常验证后，比对同题能否减少操作切换时间；若维护与错误抵消节省即可推翻。[Q05](#research-q05)

只查固定源码和可能失败的状态分支，未执行工具、未接触凭据。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 7 | 1703 | — | — | 24816 |
| .mjs | source | 12 | 1446 | 1107 | 251 | — |
| .ts | source | 35 | 14235 | 9678 | 3735 | — |
| .tsx | source | 4 | 3867 | 3137 | 614 | — |
| .ts | test | 30 | 8882 | 7288 | 700 | — |

</details>

**活跃度**

[![Issue 未关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/elegant01/dsh-codearts/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 21](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=21&color=737b86&logo=github)](https://github.com/elegant01/dsh-codearts/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=17&color=737b86&logo=github)](https://github.com/elegant01/dsh-codearts/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有授权的 CodeArts 用户能否在 DSH 的现有对话选择模型并辨认失败与本机用量？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已有账号的使用者在 DSH 中会得到什么？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

根 npm 包装配名为 llm-codearts 的组件。Host 实际向 llm 注册适配器及可配置目录，Web 槽位增加设置和状态。使用者原需切换到 CodeArts 客户端，再把结果带回 DSH；插件设计为在宿主中选择已有权限的模型，不改变当前 profile 默认项。注册成功仍需核对可用目录、真实授权和一次输出。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:66-80](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/package.json#L66-L80)

声明 DSH bundle 和 web 注入

<details>
<summary>查看原文（15行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-settings-plugins",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-session",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-locale"
      ],
      "external": [
        "@deepseek-ai/dsh-client-ui-primitives"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-6](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/cordis.patch.yml#L1-L6)

装配且保留当前默认模型

```text
# Register the CodeArts provider without changing the profile's current
# default model. The plugin uses the embedded Huawei Cloud OAuth2 login
# (PKCE + DPoP) or a pasted token; no separate CLI is required.
- insert:
    - id: llm-codearts
      name: dsh-codearts
```

**依据 3 · 源码核查**：[src/index.ts:1106-1126](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/index.ts#L1106-L1126)

真实注册模型适配器及目录

<details>
<summary>查看原文（21行）</summary>

```text
      const codearts = createCodeArtsAdapter({
        shim,
        catalog,
        enabledModels,
        retryPolicy: current().retryPolicy,
        resolveAttachments: () => ctx.get('attachments'),
      })

      let releaseAdapter: (() => void) | undefined
      let releaseDirectory: (() => void) | undefined
      try {
        releaseAdapter = ctx.llm.registerAdapter([CODEARTS_PROVIDER], codearts.adapter)
        releaseDirectory = ctx.llm.registerConfigurableProviders([{
          provider: CODEARTS_PROVIDER,
          displayName: 'CodeArts',
          settingsNs: settingsCompatNamespace(ctx),
          settingsPath: [],
          declared: false,
        }])
        startup.registered = true
        writeDebugLog?.('bootstrap: provider registered')
```

</details>

**依据 4 · 源码核查**：[src/client/index.tsx:105-128](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/client/index.tsx#L105-L128)

设置和对话槽位

<details>
<summary>查看原文（24行）</summary>

```text
    ctx.slots.inject('plugins.bundle.config', () => ctx.slots.register({
      name: 'plugins.bundle.config',
      key: 'dsh-codearts',
      locale: namespace,
    }, () => <CodeArtsPluginCard t={t} />))

    // 积分条挂在输入框工具行、权限控制右边（conversation.input.left，宿主契约原文
    // 「Compact controls at the left of the composer tool row」）。
    //
    // 原先整条都挂在输入框下方的 conversation.composer.dock：那里还挤着宿主自己的
    // tok/s、缓存命中、上下文圆环，模型名一长（DeepSeek-V4.1-Flash-20261017）整条就
    // 压不住。现在拆成两个实例：积分进工具行，Provider / 模型 / 倍率 / 排队留在原处。
    // 模型名和倍率在工具行右侧本来就有 pill，搬过去只会重复占宽。
    ctx.slots.inject('conversation.input.left', () => ctx.slots.register({
      name: 'conversation.input.left',
      id: 'codearts-credits-bar',
      order: 20,
      locale: namespace,
      inject: () => ({ t, zone: 'bar' as const, onOpenSettings: openSettings }),
    }, CodeArtsCreditDock))

    ctx.slots.inject('conversation.composer.dock', () => ctx.slots.register({
      name: 'conversation.composer.dock',
      id: 'codearts-credits',
```

</details>

#### 缺口

- 同版本与目标宿主最小对话未运行。
  **影响**：能确定接线，不能确定目标模型可用。
  **进一步探讨**：在自己的单账号权限内测试模型列表与一个文本问题。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 出现空模型或兼容错误时如何定位？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

Host 等本地兼容层就绪后检测 pi-ai 兼容，并登记 adapter 和可配置目录。异常出现时保留 startup.error；成对注册未完成则释放已完成的注册。源码还将目录为空及 shim 启动失败作为不同状态。宿主有 provider 不能推出模型一定列出，模型可见也不能推出所有输出结构受支持。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1100-1112](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/index.ts#L1100-L1112)

探测兼容和创建 adapter

<details>
<summary>查看原文（13行）</summary>

```text
      startup.stage = 'register'
      // 版本不兼容时每条消息都会死在出网之前，所以要在这里说明白（卡片上也显示）。
      // probe 只读模块、毫秒级，不挡注册。
      const incompatible = await probePiAiCompat()
      if (incompatible !== undefined) ctx.logger.error(`dsh-codearts: ${incompatible}`)
      writeDebugLog?.(`bootstrap: shim ready, registering provider (catalog=${catalog.current().length})`)
      const codearts = createCodeArtsAdapter({
        shim,
        catalog,
        enabledModels,
        retryPolicy: current().retryPolicy,
        resolveAttachments: () => ctx.get('attachments'),
      })
```

</details>

**依据 2 · 源码核查**：[src/index.ts:1114-1135](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/index.ts#L1114-L1135)

成对登记及局部失败清理

<details>
<summary>查看原文（22行）</summary>

```text
      let releaseAdapter: (() => void) | undefined
      let releaseDirectory: (() => void) | undefined
      try {
        releaseAdapter = ctx.llm.registerAdapter([CODEARTS_PROVIDER], codearts.adapter)
        releaseDirectory = ctx.llm.registerConfigurableProviders([{
          provider: CODEARTS_PROVIDER,
          displayName: 'CodeArts',
          settingsNs: settingsCompatNamespace(ctx),
          settingsPath: [],
          declared: false,
        }])
        startup.registered = true
        writeDebugLog?.('bootstrap: provider registered')
      } catch (error: unknown) {
        startup.error = error instanceof Error ? error.message : String(error)
        throw error
      } finally {
        if (releaseAdapter === undefined || releaseDirectory === undefined) {
          releaseAdapter?.()
          releaseDirectory?.()
        }
      }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:1150-1165](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/index.ts#L1150-L1165)

空目录和本地层启动失败的诊断

<details>
<summary>查看原文（16行）</summary>

```text
      // 拿不到模型时不会报错）。有货的这一轮由 discover 自己打 debug。
      if (catalog.current().length === 0) {
        ctx.logger.warn(
          'dsh-codearts: CodeArts provider registered with an empty model catalog; '
            + 'models stay unavailable until discovery succeeds',
        )
      }
      startup.stage = 'ready'
      writeDebugLog?.(`bootstrap: ready (catalog=${catalog.current().length})`)
      if (!stopped) scheduleDiscovery(nextDiscoveryDelay())
    })
  const settled = bootstrap.catch((error: unknown) => {
    startup.error = error instanceof Error ? error.message : String(error)
    ctx.logger.error('dsh-codearts: loopback shim failed to start; provider not registered', error)
  })
  // 外层兜底：shim 启动或 probe 自己卡住时，不能无限期拖住 profile 加载。
```

</details>

#### 缺口

- 各宿主候选版本与模型结构的搭配未核验。
  **影响**：影响工具结果、图片和长流等场景。
  **进一步探讨**：先验收单模型文本，再只测确实需要的能力。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 等待、满载和停止状态如何理解？

**研究主题**：缺陷与关键质疑、功能与机制、工程质量与复用

#### 完整回答

该版本对上游等待过程提供本地状态分支，兼有上游排队、满队列以及本地中止。源码观察只支持适配器呈现的本地状态，取消后的上游请求是否已释放要回验。以单一已授权账号为范围，按官方分配的容量和速率管理请求；队列提示并不能代表额外额度。

#### 证据与依据

**依据 1 · 源码核查**：[src/queue.ts:104-114](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/queue.ts#L104-L114)

处理请求并监听本地中止

<details>
<summary>查看原文（11行）</summary>

```text
    signal?: AbortSignal,
    /** 覆盖这次探测的时长（「一直等到轮到」开关会传几分钟）。 */
    budgetMs: number = this.maxWaitMs,
  ): Promise<CodeArtsQueueOutcome> {
    if (chatId === '') return { kind: 'working' }
    if (signal?.aborted === true) return { kind: 'aborted' }

    const controller = new AbortController()
    const onAbort = (): void => controller.abort()
    signal?.addEventListener('abort', onAbort, { once: true })
    this.controllers.add(controller)
```

</details>

**依据 2 · 源码核查**：[src/queue.ts:130-159](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/queue.ts#L130-L159)

轮询等待分支、超时和清理

<details>
<summary>查看原文（30行）</summary>

```text
        if (controller.signal.aborted) return { kind: 'aborted' }
        let status: CodeArtsQueueStatus
        try {
          status = await this.query(credential, chatId, model, controller.signal)
          errors = 0
        } catch (error: unknown) {
          if (controller.signal.aborted) return { kind: 'aborted' }
          errors += 1
          if (errors >= this.maxErrors) {
            return { kind: 'error', message: `查询上游排队状态连续失败 ${errors} 次：${errorText(error)}` }
          }
          await this.pause(controller.signal)
          continue
        }
        entry.status = status.status
        entry.position = status.queuePosition
        entry.length = status.queueLength
        entry.message = status.message
        entry.updatedAt = this.now()
        const verdict = verdictOf(status)
        if (verdict !== undefined) return verdict
        // 探够了就把结果交出去：请求照发，位置只用来提示。
        if (this.now() >= deadlineAt) {
          return { kind: 'queued', position: status.queuePosition, length: status.queueLength, message: status.message }
        }
        await this.pause(controller.signal, Math.min(this.intervalMs, deadlineAt - this.now()))
      }
    } finally {
      this.controllers.delete(controller)
      signal?.removeEventListener('abort', onAbort)
```

</details>

**依据 3 · 源码核查**：[src/queue.ts:201-208](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/queue.ts#L201-L208)

可执行与队列已满状态

```text
 * `working` = 轮到；`queue_full` = 队列已满，上游建议换模型；其余（waiting 等）继续。
 * 空状态且位置为 0 说明这个模型根本没排队（如 GLM），直接放行。
 */
function verdictOf(status: CodeArtsQueueStatus): CodeArtsQueueOutcome | undefined {
  const text = status.status.trim().toLowerCase()
  if (text === 'working') return { kind: 'working' }
  if (text === 'queue_full') return { kind: 'queue_full', message: status.message }
  if (text === '' && status.queuePosition === 0 && status.queueLength === 0) return { kind: 'working' }
```

#### 缺口

- 本地取消后上游是否仍产生用量。
  **影响**：状态无法作为官方额度依据。
  **进一步探讨**：单账号测一次正常结束与取消，并查官方账单或记录。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 本机计量与凭证边界如何核查？

**研究主题**：效果与总成本、缺陷与关键质疑、工程质量与复用

#### 完整回答

Web 状态包含本机计量，不应推算账号剩余额度。源码的本地路由对浏览器请求检查来源和地址，作用是约束凭证设置面，仍需用户自己确认部署及宿主信任边界。输入真正项目数据前，在本机只用无敏感内容逐步检查请求、错误及记录；使用者只以官方用量或账单作为账号额度依据。

#### 证据与依据

**依据 1 · 源码核查**：[src/web-status.ts:945-954](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/web-status.ts#L945-L954)

本地用量诊断为 ledger

<details>
<summary>查看原文（10行）</summary>

```text
    })
    if (!provider.registered) hints.add('provider-not-registered')
  }

  checks.push({
    id: 'usage',
    ok: deps.usage !== undefined,
    detail: deps.usage === undefined ? 'tracker not wired' : 'local ledger',
  })
  if (deps.usage === undefined) hints.add('usage-missing')
```

</details>

**依据 2 · 源码核查**：[src/web-status.ts:1642-1665](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/web-status.ts#L1642-L1665)

限制本地路由并回传用量数据

<details>
<summary>查看原文（24行）</summary>

```text
    if (!loopbackRequest(req)) {
      json(res, 403, { error: 'request-not-trusted' })
      return
    }
    json(res, 200, { queue: deps.queue?.() ?? [] })
  }
}

/** GET /api/codearts/debug — 最近出站请求的形状摘要（只有 role 名与计数）。 */
function debugHandler(deps: CodeArtsStatusRouteOptions) {
  return async (req: IncomingMessage, res: ServerResponse): Promise<void> => {
    if (req.method !== 'GET') {
      json(res, 405, { error: 'method not allowed' })
      return
    }
    if (!loopbackRequest(req)) {
      json(res, 403, { error: 'request-not-trusted' })
      return
    }
    json(res, 200, {
      requests: deps.recentRequests?.() ?? [],
      usages: deps.recentUsages?.() ?? [],
    })
  }
```

</details>

**依据 3 · 源码核查**：[src/loopback.ts:76-99](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/loopback.ts#L76-L99)

浏览器来源和请求身份检查

<details>
<summary>查看原文（24行）</summary>

```text

/**
 * A browser-sent Origin (present header) must be loopback. Non-browser
 * clients (the plugin's own fetch calls) send no Origin at all and pass.
 */
export function originIsLoopback(origin: string | undefined): boolean {
  if (origin === undefined || origin.trim() === '') return true
  try {
    const { hostname } = new URL(origin)
    return LOOPBACK_HOSTS.has(hostname) || hostname === '::1'
  } catch {
    return false
  }
}

/**
 * 浏览器 Origin 必须是回环或**与连接本机地址同源**（web-status 路由用）。
 * 缺 Origin 的非浏览器客户端照旧放行；跨站页面的 Origin 对不上本机地址，
 * 依旧被拦下。
 */
export function originIsTrusted(origin: string | undefined, localAddress?: string): boolean {
  if (origin === undefined || origin.trim() === '') return true
  if (localAddress === undefined || localAddress.trim() === '') return originIsLoopback(origin)
  try {
```

</details>

**依据 4 · 源码核查**：[README.md:57-61](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/README.md#L57-L61)

作者说明本机统计与官方数据的范围

```text

`usage` 读的是插件自己的账本（`$DSH_HOME/.codearts-usage.json`，按天保留 60 天）——
**不是账号额度**：CodeArts 没有额度接口，官方明细在
`codearts.huaweicloud.com/portal/settings/personal-usage`，卡片上也有这个链接。

```

#### 缺口

- 目标安装的凭证持久化和 Web 暴露边界未实测。
  **影响**：不宜直接迁移到共享宿主。
  **进一步探讨**：按目标环境独立验证本机配置，仅用获授权测试账号。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样决定模型接入能否替代切换客户端？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

已有 CodeArts 权限的人可对相同文本任务分别使用官方客户端和 DSH 模型，并核对任务完成、人工切换次数、官方计量、错误及恢复。假设宿主模型目录和单账号排队提示可减少担任手工中转的时间；如果模型不可见、结果不可复查或接入维护频率抵消节省，就保留官方路径。当前只能建议小试单个模型。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1114-1135](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/index.ts#L1114-L1135)

已注册适配器及配置入口的有效范围

<details>
<summary>查看原文（22行）</summary>

```text
      let releaseAdapter: (() => void) | undefined
      let releaseDirectory: (() => void) | undefined
      try {
        releaseAdapter = ctx.llm.registerAdapter([CODEARTS_PROVIDER], codearts.adapter)
        releaseDirectory = ctx.llm.registerConfigurableProviders([{
          provider: CODEARTS_PROVIDER,
          displayName: 'CodeArts',
          settingsNs: settingsCompatNamespace(ctx),
          settingsPath: [],
          declared: false,
        }])
        startup.registered = true
        writeDebugLog?.('bootstrap: provider registered')
      } catch (error: unknown) {
        startup.error = error instanceof Error ? error.message : String(error)
        throw error
      } finally {
        if (releaseAdapter === undefined || releaseDirectory === undefined) {
          releaseAdapter?.()
          releaseDirectory?.()
        }
      }
```

</details>

**依据 2 · 源码核查**：[src/client/index.tsx:105-128](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/src/client/index.tsx#L105-L128)

可回查设置界面

<details>
<summary>查看原文（24行）</summary>

```text
    ctx.slots.inject('plugins.bundle.config', () => ctx.slots.register({
      name: 'plugins.bundle.config',
      key: 'dsh-codearts',
      locale: namespace,
    }, () => <CodeArtsPluginCard t={t} />))

    // 积分条挂在输入框工具行、权限控制右边（conversation.input.left，宿主契约原文
    // 「Compact controls at the left of the composer tool row」）。
    //
    // 原先整条都挂在输入框下方的 conversation.composer.dock：那里还挤着宿主自己的
    // tok/s、缓存命中、上下文圆环，模型名一长（DeepSeek-V4.1-Flash-20261017）整条就
    // 压不住。现在拆成两个实例：积分进工具行，Provider / 模型 / 倍率 / 排队留在原处。
    // 模型名和倍率在工具行右侧本来就有 pill，搬过去只会重复占宽。
    ctx.slots.inject('conversation.input.left', () => ctx.slots.register({
      name: 'conversation.input.left',
      id: 'codearts-credits-bar',
      order: 20,
      locale: namespace,
      inject: () => ({ t, zone: 'bar' as const, onOpenSettings: openSettings }),
    }, CodeArtsCreditDock))

    ctx.slots.inject('conversation.composer.dock', () => ctx.slots.register({
      name: 'conversation.composer.dock',
      id: 'codearts-credits',
```

</details>

**依据 3 · 源码核查**：[README.md:55-61](https://github.com/elegant01/dsh-codearts/blob/25768f5db5a6e21f8c6176b46459e73080aa013f/README.md#L55-L61)

本地与正式费用、额度的区别

```text
`models` 是排查「模型选择器里怎么没有某个模型」的第一手段：它打印上游真实返回的清单
（内置 / 限时福利 / agent-center 三路合并），而不是插件里那份手维护的种子清单。

`usage` 读的是插件自己的账本（`$DSH_HOME/.codearts-usage.json`，按天保留 60 天）——
**不是账号额度**：CodeArts 没有额度接口，官方明细在
`codearts.huaweicloud.com/portal/settings/personal-usage`，卡片上也有这个链接。

```

#### 缺口

- 缺一组目标宿主和官方客户端的同题记录。
  **影响**：尚不能证明接入降低总耗时。
  **进一步探讨**：验证一个已授权模型并记录失败恢复或回退。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

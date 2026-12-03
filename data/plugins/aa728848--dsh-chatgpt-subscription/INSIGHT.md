# DSH ChatGPT Subscription

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[3ad2d17](https://github.com/Aa728848/dsh-chatgpt-subscription/tree/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48)

<!-- BEGIN META -->
[![GitHub ★ 109](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=109&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Aa728848/dsh-chatgpt-subscription) [![npm 30d 28,075](https://img.shields.io/static/v1?label=npm+30d&message=28%2C075&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eddyskywalker/dsh-chatgpt-subscription) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@eddyskywalker/dsh-chatgpt-subscription)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中接入多种模型服务，集中管理账号、模型和配额，并提供进展与工作流扩展。

> **亮点**：[Q01](#research-q01) 通过线路自己的模型目录、端点和设置共享宿主选择入口。[Q02](#research-q02) 将请求错误与账号状态、流并发进行联动。

> **主要限制**：[Q03](#research-q03) 的平台存储和单账号退出差异加重维护，[Q04](#research-q04) 还需核对装入的运行时扩展和兼容范围。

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
  - [Q01 · 统一入口如何区分 ChatGPT 订阅与新独立 API 线路？](#detail-section-11)
  - [Q02 · Codex 的模型目录与账号并发、401/429 如何传播到用户？](#detail-section-12)
  - [Q03 · 身份有效期、存储与停用为何需要分别核对？](#detail-section-13)
  - [Q04 · 新增运行时扩展如何影响试用，隔离一个线路的验证能回答什么？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有多种可合法使用的服务账号的 DSH 操作者，希望在同一处管理模型选择、认证和调用状态。

在 DSH 中使用独立的 API 配置或按供应商切换客户端仍是低负担选择；多账号和多端点才有集中管理的必要。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Codex 账号适配 | 匹配模型目录并管理账户状态 | 依上游授权和有效配额 |
| ChatGPT API 适配 | 按账户端点发送 Responses 请求 | 端点特性和费用须单独确认 |
| 凭据管理 | 选择本地存储方式及账号登出 | 各系统后端和线路退出不同 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 一致 DSH 与 Node | 宿主必需 | 源包和客户端装载 | 先核对 package 和 peer |
| 合法服务授权 | 单线路必需 | 认证和费用结算 | 停在原服务 |
| 系统密钥环或宿主凭据库 | 依存储模式 | 保存本机凭据 | 验证密钥环或数据目录权限 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确认范围 | 操作者选择一个获准账户和兼容宿主 | 知道将启用的模块及退出方式 |
| 验证请求 | 核对当前账号、端点和模型响应 | 服务返回可读错误或合格结果 |
| 退出核对 | 分别检查禁用、本机凭据和服务方授权 | 按自己的授权要求逐一复核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 账号与部署具体成本未知 | 核对许可、宿主、代理和存储 | 取决于线路 |
| 持续 | 各供应商用量计费 | 维护模型目录与账户状态 | 净成本未知 |
| 失败恢复 | 重试资源与回退部署 | 分别清理或再授权 | 一次登出不覆盖其他账号 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 多线路入口 | 根包注册独立适配器和设置 | 所有线路稳定可用 |
| 故障与配额 | Codex 认证刷新与限流状态 | 真实请求改善幅度 |
| 退出 | Codex 清理目标账号或单存储 | 其他线路和上游撤权 |

> **思考**：[Q03](#research-q03) 的平台存储和单账号退出差异加重维护，[Q04](#research-q04) 还需核对装入的运行时扩展和兼容范围。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 通过线路自己的模型目录、端点和设置共享宿主选择入口。[Q02](#research-q02) 将请求错误与账号状态、流并发进行联动。

[Q02](#research-q02) 将一次目录与流协议绑定。[Q03](#research-q03) 的登出动作按账号作用，需要独立确认是否还有其它存储。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 的平台存储和单账号退出差异加重维护，[Q04](#research-q04) 还需核对装入的运行时扩展和兼容范围。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 只对已获授权的单一路线核对身份、模型和单项退出。出现端点归属或费用不明时恢复原配置。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持两条代表线路的接线和状态管理，外部服务授权、费用与运行结果仍需独立对照。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、docs/CHANGELOG.md、docs/configuration.md、package.json、src/host/providers/chatgpt-api/adapter.ts、src/host/providers/chatgpt-api/mapper.ts、src/host/providers/codex-chatgpt/adapter.ts、src/host/providers/codex-chatgpt/oauth-service.ts、src/host/providers/codex-chatgpt/responses-client.ts、src/index.ts、tsdown.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查根包、Codex 账号池及新 ChatGPT API 的代表性能力和运行时装配，未执行目标、其他线路或专项预设。
- 下一步：在隔离 profile 试用普通许可证覆盖的服务，只以非敏感样本核对一个端点、错误提示、使用账户和停用状态。

**分析版本**

- **仓库**：[Aa728848/dsh-chatgpt-subscription](https://github.com/Aa728848/dsh-chatgpt-subscription)
- **版本号**：1.3.1（[固定提交 3ad2d17](https://github.com/Aa728848/dsh-chatgpt-subscription/tree/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 建议对一条许可线路的配置、费用和退出进行成套对照，再判断独立管理是否降低接入负担。

在隔离 profile 试用普通许可证覆盖的服务，只以非敏感样本核对一个端点、错误提示、使用账户和停用状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 96 | 18427 | — | — | 421586 |
| .mjs | source | 2 | 382 | 298 | 48 | — |
| .ts | source | 805 | 252798 | 174744 | 62822 | — |
| .tsx | source | 93 | 24789 | 20046 | 3551 | — |
| .tsx | test | 71 | 17326 | 13979 | 1898 | — |
| .ts | test | 489 | 146849 | 119404 | 15296 | — |
| .mjs | example | 1 | 75 | 65 | 0 | — |
| .js | source | 1 | 1102 | 857 | 136 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/Aa728848/dsh-chatgpt-subscription/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：根包统一线路后，哪些帐号和模型切换真的可由 DSH 控制，兼容、授权、费用与工作流启用有什么条件？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 统一入口如何区分 ChatGPT 订阅与新独立 API 线路？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

目标是已有多类可授权模型服务的 DSH 用户，在同一模型选择和设置面管理账号及路由。包补丁装入主条目与独立进展条目，主入口注册 Codex 模型适配器，并为新 API 线路单独建模型设置、账号池、目录管理、适配器和路线。响应调用根据该账号配置的 Base URL 定位端点，新线路还把可识别的工具调用结果装成 function_call_output。端点拒绝服务器侧压缩可进入兼容降级，能否支持具体服务特性还取决于端点。订阅授权和 API key 在调用、额度和账单上属于不同线路；不能凭选择页显示模型就判断某账号同时具备两套能力。

如果目标只有一个已被 DSH 原生支持的 API，分别维护该配置就能满足多数需求；该包的增量在于集中入口、多账户机制和线路规则。范围大时也需要逐条核对账号、期限、代理、上下文与权限，无法由一条 ChatGPT 调用外推其他线路。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:51-56](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/README.md#L51-L56)

作者给出多账号以及扩展功能的范围。

```text
## 主要能力

- **多账号池与独立代理**：支持顺序耗尽、轮流、固定当前三种轮换策略，遇到限流自动冷却切换；每条线路可单独配置系统代理、自定义代理或直连。
- **跨平台凭据存储**：默认使用系统加密密钥环（Windows DPAPI / macOS Keychain / Linux Secret Service），无桌面环境的服务器可切换为 DSH 凭据库。
- **扩展工具与界面**：内置生图/视频工具、进展更新面板、Mermaid 图表渲染、额度看板卡片，以及随包提供的 `dispatch` 调度预设。
- **三语支持**：设置页与宿主提示完整支持简体中文、English、Русский。
```

**依据 2 · 源码核查**：[cordis.patch.yml:4-11](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/cordis.patch.yml#L4-L11)

实际装配两个包入口。

```text
- insert:
    - id: dsh-chatgpt-subscription
      name: '@eddyskywalker/dsh-chatgpt-subscription'
    # 第二个组件：「进展更新」。同包多行 = 两个独立的 loader 条目，管理页各有一
    # 个开关；浏览器半边仍只有一份 bundle（`dsh.client` 按包声明），所以它自己
    # 探测这一行的路由在不在，不在就不注册面板与设置分区。
    - id: dsh-chatgpt-subscription-progress-updates
      name: '@eddyskywalker/dsh-chatgpt-subscription/progress-updates'
```

**依据 3 · 源码核查**：[src/index.ts:2096-2116](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/src/index.ts#L2096-L2116)

API 路线使用独立账户池、目录和服务端接线。

<details>
<summary>查看原文（21行）</summary>

```text
    const chatgptApiSettings = new ChatGptApiSettingsStore()
    const chatgptApiPool = new ChatGptApiAccountPool()
    const chatgptApiCacheStats = new ChatGptApiCacheStats()
    const chatgptApiCatalog = new ChatGptApiCatalogManager(chatgptApiPool, chatgptApiSettings, {
      fetchFn: proxyFetchFor(CHATGPT_API_PROVIDER_ID),
      onChanged: () => ctx.emit?.('llm/adapters-updated'),
    })
    const chatgptApiAdapter = new ChatGptApiAdapter(chatgptApiPool, chatgptApiSettings, chatgptApiCatalog, {
      fetchFn: modelFetch[CHATGPT_API_PROVIDER_ID],
      attachments: ctx.attachments,
      cacheStats: chatgptApiCacheStats,
    })
    const chatgptApiClaim = claimProviderRoute(ctx, {
      providerId: CHATGPT_API_PROVIDER_ID, label: CHATGPT_API_PROVIDER_NAME, adapter: chatgptApiAdapter,
    })
    const disposeChatGptApiRoutes = registerChatGptApiRoutes(ctx, chatgptApiPool, chatgptApiSettings, chatgptApiCatalog, {
      serving: () => chatgptApiClaim.serving(),
      conflict: () => chatgptApiClaim.conflict(),
      fetchFn: proxyFetchFor(CHATGPT_API_PROVIDER_ID),
      cacheStats: chatgptApiCacheStats,
    })
```

</details>

**依据 4 · 源码核查**：[src/index.ts:3069-3076](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/src/index.ts#L3069-L3076)

主路径挂载 Codex 适配器。

```text
    // 裸 fetch 在这里连不上 npm 源；一键安装走宿主的 pluginManager（pnpm），
    // 服务不可用时路由自己降级为「只给命令」。
    const disposeUpdateRoutes = registerUpdateRoutes(ctx, { fetchFn: proxyFetch })
    const disposeAdapter = ctx.llm.registerAdapter([PROVIDER_ID], adapter)
    // Registration-time gate: volatile permits the settings write, but the live
    // reference is read exactly once and no `{ when }` is added. The tool table is a
    // Kimi prefix-cache input, so it changes only with a plugin reload. Default-on
    // preserves every existing deployment's declarations byte-for-byte.
```

**依据 5 · 源码核查**：[src/host/providers/chatgpt-api/adapter.ts:250-281](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/src/host/providers/chatgpt-api/adapter.ts#L250-L281)

API 调用按账号端点建请求且有服务器压缩降级条件。

<details>
<summary>查看原文（32行）</summary>

```text
    credentials: ChatGptApiPoolAccount['credentials'],
    cacheKey: string | undefined,
    signal: AbortSignal,
    _account: ChatGptApiPoolAccount,
  ): Promise<Response> {
    const send = async (serverCompaction: boolean): Promise<StreamFailure> => {
      const body = buildChatGptApiRequest(options, images, {
        entry, settings: { ...settings, serverCompaction }, ...(cacheKey === undefined ? {} : { promptCacheKey: cacheKey }),
      })
      const response = await this.fetchFn(credentials.baseUrl.replace(/\/+$/, '') + CHATGPT_API_RESPONSES_PATH, {
        method: 'POST',
        headers: buildChatGptApiHeaders(credentials.apiKey, true),
        body: JSON.stringify(body),
        signal,
      }).catch((error: unknown) => {
        if (signal.aborted) throw new LlmError('ChatGPT API request was aborted.', 'ABORTED')
        throw new LlmError('ChatGPT API request failed: ' + chatGptApiSafeDetail(error, credentials.apiKey), 'TRANSPORT')
      })
      if (response.ok) return { response, body: '' }
      return { response, body: await response.text().catch(() => '') }
    }
    const compactionScope = credentials.baseUrl + '\n' + entry.id
    const compactionEnabled = settings.serverCompaction && !serverCompactionRejected.has(compactionScope)
    let result = await send(compactionEnabled)
    if (!result.response.ok && result.response.status === 400 && compactionEnabled && isCompactionUnsupported(result.body)) {
      serverCompactionRejected.add(compactionScope)
      result = await send(false)
    }
    if (!result.response.ok) {
      const error = classifyChatGptApiResponse(result.response, credentials.apiKey, result.body) as ClassifiedError
      error.chatgptApiBody = result.body
      if (isHttpContextOverflow(result.response.status, chatGptApiErrorDetail(result.response.status, result.body, credentials.apiKey))) {
```

</details>

**依据 6 · 源码核查**：[src/host/providers/chatgpt-api/mapper.ts:161-176](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/src/host/providers/chatgpt-api/mapper.ts#L161-L176)

工具结果在已知调用上写入 Responses 格式。

<details>
<summary>查看原文（16行）</summary>

```text
  for (let index = leadingEnd; index < options.messages.length; index += 1) {
    const message = options.messages[index]!
    if (latestCompaction !== null && index < latestCompaction && message.role !== 'developer') continue
    if (message.role === 'system' || message.role === 'developer') {
      const text = extractSystemText(message.content) || textOf(message.content)
      if (text !== '') input.push({ type: 'message', role: 'developer', content: [{ type: 'input_text', text }] })
      continue
    }
    const toolResult = message.content.find(block => block.type === 'tool-result')
    if (toolResult?.type === 'tool-result') {
      const callId = String(toolResult.toolCallId)
      const output = textOf(toolResult.content)
      if (knownCalls.has(callId)) input.push({ type: 'function_call_output', call_id: callId, output })
      else input.push({ role: 'user', content: [{ type: 'input_text', text: 'Tool result for unavailable call ' + callId + ':\n' + output }] })
      continue
    }
```

</details>

#### 缺口

- 真实服务的账单、上游压缩与模型实际可用性未调用
  **影响**：不能把目录或兼容分支当作上线结果
  **进一步探讨**：用获准小样分别复核两条线路的模型、响应和实际费用

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · Codex 的模型目录与账号并发、401/429 如何传播到用户？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

prepareCall 读取一次目录快照并让模型解析、协议能力和流解析使用对应目录；直接 stream 路径使用现有缓存。调用账号池先取本轮可用项，把账号加入已尝试集并获取该账号的并发槽。请求返回 401 时尝试刷新一次，刷新失败可把账号标为认证失败并尝试下一可用账号；出现 429 时取消响应体、按上游 Retry-After 或默认时间冷却并释放槽，无备用账号时返回明确限流。成功流要到流消费结束才释放；响应头返回不能视作任务完成。这个实现将目录与一次请求的能力判断绑定，针对可用账号进行失败处理，至少能回答为何一个凭据问题可能表现成另一个账号承接。其边界仍由服务商授权、额度和请求是否等价决定；不应将轮换当作绕过服务条件的设计目标。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/providers/codex-chatgpt/adapter.ts:73-98](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/src/host/providers/codex-chatgpt/adapter.ts#L73-L98)

固定一次目录读取，直接流以缓存为参照。

<details>
<summary>查看原文（26行）</summary>

```text
  private async catalog(signal?: AbortSignal): Promise<readonly CodexCatalogEntry[] | undefined> {
    if (this.loadCatalog === undefined) return undefined
    return this.loadCatalog({ signal }).catch(() => undefined)
  }

  async prepareCall(provider: string, model: string, signal?: AbortSignal): Promise<PreparedAdapterCall> {
    // ONE listing for this call, bound to it. The model the picker shows and
    // the protocol the request speaks have to come from the same listing: a
    // fallback model resolved against a listing the request never saw is a
    // request whose shape was decided by a catalog that is no longer current.
    const catalog = await this.catalog(signal)
    return {
      model: resolveCodexModel(model, this.preferences, catalog),
      // The resolver takes the model, because a 404 fallback moves the request
      // to another one that may speak another protocol.
      // Follow the session's effort here, before the mapper builds the body.
      stream: (options) => this.client.stream(this.effortMemory.follow(options), (id) => resolveCodexWireCapabilities(id, catalog)),
    }
  }

  stream(options: GenerateOptions): AsyncIterable<StreamChunk> {
    // The direct path cannot bind a listing to the call, so it uses the one
    // already held: no network call on the hot path, and the live listing
    // still outranks the shipped table.
    return this.client.stream(this.effortMemory.follow(options), (id) => resolveCodexWireCapabilities(id, getCachedCatalog()))
  }
```

</details>

**依据 2 · 源码核查**：[src/host/providers/codex-chatgpt/responses-client.ts:423-462](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/src/host/providers/codex-chatgpt/responses-client.ts#L423-L462)

账号并发持有与单次认证刷新。

<details>
<summary>查看原文（40行）</summary>

```text
  private async sendWithPool(
    payload: Record<string, unknown>,
    sessionId: string,
    turnKey: string,
    signal?: AbortSignal,
    useResponsesLite: boolean = false,
  ): Promise<{ response: Response; release: () => void }> {
    const pool = this.accountPool!
    const tried = new Set<string>()
    while (true) {
      const selected = await pool.getEffectiveAccount(tried, this.fetchFn)
      const account = selected.account
      let credentials = selected.credentials
      tried.add(account.id)
      // One slot per in-flight request on this account. A subagent fan-out is what
      // reaches a plan's concurrency bound, so the cap is held here, before the
      // request goes out, and released when the turn ends rather than when the
      // headers arrive: a stream still running is still work the account is doing.
      const release = await chatGPTConcurrency().acquire(account.id, signal)
      let held = true
      const free = (): void => {
        if (!held) return
        held = false
        release()
      }
      try {
        let response = await this.request(payload, credentials, sessionId, turnKey, signal, useResponsesLite)
        if (response.status === 401) {
          await response.body?.cancel().catch(() => undefined)
          try {
            credentials = await pool.refreshAccountNow(account.id)
            response = await this.request(payload, credentials, sessionId, turnKey, signal, useResponsesLite)
          } catch (error) {
            await pool.markAuthFailed(
              account.id,
              error instanceof Error ? error.message : 'ChatGPT sign-in expired.',
            ).catch(() => undefined)
            free()
            if (await pool.hasAnotherAvailableAccount(tried)) continue
            throw new LlmError('ChatGPT sign-in has expired. Sign in again.', 'AUTH', { status: 401, cause: error })
```

</details>

**依据 3 · 源码核查**：[src/host/providers/codex-chatgpt/responses-client.ts:463-489](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/src/host/providers/codex-chatgpt/responses-client.ts#L463-L489)

限流与成功流的释放时机。

<details>
<summary>查看原文（27行）</summary>

```text
          }
        }
        if (response.status === 429) {
          const after = retryAfterMs(response.headers)
          await response.body?.cancel().catch(() => undefined)
          // Generic 429 cannot distinguish concurrency from RPM/TPM/quota.
          // Honour cooldown without inventing a persistent concurrency limit.
          await pool.markCooldown(account.id, after ?? DEFAULT_POOL_COOLDOWN_MS, 'Codex 429').catch(() => undefined)
          free()
          if (await pool.hasAnotherAvailableAccount(tried)) continue
          throw new LlmError('Codex rate limit reached.', 'RATE_LIMIT', {
            status: 429,
            ...(after === undefined ? {} : { providerRetryAfterMs: after }),
          })
        }
        if (!response.ok) {
          const error = await responseError(response)
          free()
          throw error
        }
        this.rememberTurnState(response, turnKey, credentials)
        // The body is still streaming, so the slot stays held; the turn releases
        // it once this stream ends.
        return { response, release: free }
      } catch (error) {
        free()
        throw error
```

</details>

#### 缺口

- 真实长流、取消和账号切换复现缺失
  **影响**：无法给出成功率、缓存复用比例或相同任务质量
  **进一步探讨**：在供应商允许的测试环境核对短样、错误提示和实际使用账户

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 身份有效期、存储与停用为何需要分别核对？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

包清单声明 Node >=22.19.0、DSH >=0.2.1-alpha.5 且低于 0.2.4-0，与仓库 README 的旧宽范围不完全一致，试用版本应以当前包清单、实际 peer 和使用入口确认。默认多账号池作者说明依赖系统密钥环，Windows、macOS 与 Linux 的后端不同；切换到 DSH 凭据库时作者明确该存储不加密，实际保护依赖权限以及宿主部署。受采用者管理的 API key、订阅授权以及服务状态缓存也应区分。

Codex 登出可取消进行中的登录；使用账号池时删除指定或当前账号，其他账号不会被同一次操作全部登出；无账号池时清理该存储，失败会报错。仅卸载 Web 扩展或插件不能推出本地凭据已全部清空，也不能推出供应方授权改变。接入成本包括账号及权限复核、代理与宿主版本，实际现金取决于各线路，重新认证、清理授权和撤回配置承担持续维护成本。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:27-33](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/package.json#L27-L33)

当前 Node 与 DSH 版本声明。

```text
  "type": "module",
  "engines": {
    "node": ">=22.19.0",
    "dsh": ">=0.2.1-alpha.5 <0.2.4-0"
  },
  "publishConfig": {
    "access": "public"
```

**依据 2 · 作者声明**：[README.md:58-66](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/README.md#L58-L66)

旧描述的宿主范围更宽且不同。

````text
## 安装

需要 Node.js ≥ 22.19 与 `@deepseek-ai/dsh` `0.1.2-alpha.5` – `0.2.2-rc.3`。

```sh
dsh plugin --profile web add @eddyskywalker/dsh-chatgpt-subscription
```

也可在 DSH Web 侧边栏的 **Plugins** 页面直接搜索并安装 `@eddyskywalker/dsh-chatgpt-subscription`。安装预发布版请追加 `@alpha`。
````

**依据 3 · 作者声明**：[docs/configuration.md:160-172](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/docs/configuration.md#L160-L172)

作者说明加密后端、凭据库和基于存储类型的清理。

<details>
<summary>查看原文（13行）</summary>

```text
| 模式 | 存储介质 | 静态加密 | 适用环境 |
| --- | --- | --- | --- |
| `keyring`（默认） | Windows：CurrentUser DPAPI（`*.dpapi`）<br>macOS：登录钥匙串（Keychain）<br>Linux：Secret Service（`libsecret` / `secret-tool`） | **是** | 个人桌面工作站（Windows / macOS / 带解锁桌面钥匙环的 Linux） |
| `credentials` | `$DSH_HOME/.credentials.yaml`（经 DSH `dsh-credentials-local` 管理，键格式 `dsh-chatgpt-subscription/pool-<sha256>`） | **否**（POSIX 强制 `0600`，Windows 依赖用户目录 ACL） | **无头 Linux 服务器**、容器、SSH 远程部署（无需安装 `gnome-keyring`） |

**设计约束**：
- **不设 `auto` 自动切换**：避免钥匙环锁定时静默切换到另一处存储，造成用户误以为“已登录账号全部丢失”；
- **不做跨存储自动搬迁**：在「设置 → 订阅服务 → ChatGPT → 账号存储位置」切换后端后立刻写入 `<dshHome>/storages/dsh-chatgpt-subscription-pool-storage.json` 并即时重解析全部号池，原后端中的账号原封不动保留在原处，切回即可恢复；
- **单凭据文件清理位置**（若卸载前未点击注销需手工清理）：
  - Windows：`%DSH_HOME%\storages\`（默认 `%USERPROFILE%\.dsh\storages\`）下的 `dsh-chatgpt-subscription\oauth.dpapi` 及各线路 `*.dpapi`；
  - macOS：登录钥匙串条目（如 `security delete-generic-password -s dsh-chatgpt-subscription -a oauth`）；
  - Linux：`$DSH_HOME/storages/`（默认 `~/.dsh/storages/`）下的 `0600` 凭据文件或 Secret Service 对应条目。

```

</details>

**依据 4 · 源码核查**：[src/host/providers/codex-chatgpt/oauth-service.ts:357-382](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/src/host/providers/codex-chatgpt/oauth-service.ts#L357-L382)

登出范围及错误与独立账号池的实际实现。

<details>
<summary>查看原文（26行）</summary>

```text
   * Sign out.
   *
   * @param accountId - pooled account to remove; omit to remove the account
   *   that would serve the next request (the pool promotes another one), which
   *   is what a single "sign out" button means to a pool user.
   */
  async logout(accountId?: string): Promise<void> {
    if (this.activeLogin !== null) {
      this.cancelActive(new OAuthServiceError('login-cancelled', 'ChatGPT sign-in was cancelled.'), 'cancelled')
    }
    if (this.pool !== null) {
      const data = await this.pool.read().catch(() => null)
      const target = accountId
        ?? data?.activeAccountId
        ?? data?.accounts.find((account) => account.isPrimary)?.id
      if (target !== undefined) await this.pool.deleteAccount(target)
      this.lastLoginError = undefined
      this.logger.info('[dsh-chatgpt-subscription] OAuth credentials cleared')
      return
    }
    await this.store.clear().catch(() => {
      throw new OAuthServiceError('storage-failed', 'Secure credentials could not be deleted.')
    })
    this.credentialRevision += 1
    this.lastLoginError = undefined
    this.logger.info('[dsh-chatgpt-subscription] OAuth credentials cleared')
```

</details>

#### 缺口

- 其他供应商各存储的登出和删除是否等价未知
  **影响**：影响多线路部署的退出及剩余秘密范围
  **进一步探讨**：只对已经启用且有独立授权的线路逐一核对账户移除和宿主停用后状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 新增运行时扩展如何影响试用，隔离一个线路的验证能回答什么？

**研究主题**：采用判断、功能与机制、新假设与验证

#### 完整回答

当前根包同时包含供应线路、独立进展组件和运行期工具守卫。宿主入口实际登记会话派工守卫和只读账本组件，运行时开关可在执行时读取；这已经超出更换一个模型端点的范围。变更记录另记多线路模型能力、压缩开关和预设更替，不依赖这类扩展的用户仍需核对真正启用的条目和默认设置。没有实际运行验证时建议先观察，不将作者的全线路及附加能力视为同版本有效。

可检验的设计假设是把某一合法线路的模型管理、凭据位置与退出记录集中成可独立验证的配置单位，与当前组合入口做小样对照。先记录安装前配置，限定一个已授权账号和一个非敏感任务，核对模型通过哪个端点、实际计费归属和停用后的账户状态。若现有设置已能分清上述路径，或独立管理增加配置工作却没有减少错选和恢复步骤，则无需扩展。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:1113-1130](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/src/index.ts#L1113-L1130)

运行时守卫和账本的装配是实际接线。

<details>
<summary>查看原文（18行）</summary>

```text
  // 调度执行守卫：执行期拦截子代理越权调用主控专用工具，以及等待子代理期间的纯
  // sleep 空等。它只走 `ctx.tools.guard()` 这一条接缝，不碰工具声明面，Kimi Code
  // 的前缀缓存零漂移。开关是 volatile 的，每次执行都重读活引用，因此设置保存后
  // 下一步就生效，既不重挂这一行，也不重挂插件行。
  ctx.effect(() => installDispatchExecutionGuard(ctx, {
    enabled: () => resolveDispatchExecutionGuardEnabled(pluginConfig),
  }), 'dsh-chatgpt-subscription: dispatch execution guard')

  // 调度账本：执行期守卫（防重 + 所有权）+ 只读查询工具。开关复用
  // dispatchExecutionGuard，不新增设置项；工具一次性注册，守卫只走
  // ctx.tools.guard()，两者都不碰工具声明面。
  ctx.effect(() => installDispatchLedger(ctx, {
    enabled: () => resolveDispatchExecutionGuardEnabled(pluginConfig),
    sessions: () => ctx.get('sessions') as DispatchLedgerSessions | undefined,
    // 提示词修订号：对 preset 的**稳定序列化文本**取摘要。装配时算一次，
    // 值只进工具结果与守卫校验——不进 system prompt，前缀缓存零漂移。
    promptRef: promptRefDescriptor(canonicalPromptSourceText(DISPATCH_PRESET)).ref,
  }), 'dsh-chatgpt-subscription: dispatch ledger')
```

</details>

**依据 2 · 作者声明**：[docs/CHANGELOG.md:5-17](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/docs/CHANGELOG.md#L5-L17)

作者记录模型能力和压缩开关变化，不能直接视为运行效果。

<details>
<summary>查看原文（13行）</summary>

```text
## 1.3.1 - 2026-12-03

- **[qoder / deepseek-v41-flash] 修正 Qoder 的 V4.1 Flash 识别**：Qoder 的 DeepSeek-Flash 实际是 DeepSeek-V4.1-Flash-1017，现在会正确启用对应优化与思考示范。
- **[模型能力] 校正多线路模型参数**：修正 Qoder、OpenCode Zen 的思考档位与窗口，补齐 Qwen Token Plan 的视频输入支持，修正 Claude API 的 1M 别名能力继承、ChatGPT API 的公共接口窗口及音频模型过滤。
- **[kimi-code / claude / claude-api] 修正「全部任务完成后压缩」的触发关系**：现在只有同时勾选「本轮结束后压缩」才会在整批任务结束后压缩一次并自动关闭；只勾本轮项时仍在正常轮末压缩。

## 1.3.0 - 2026-12-02

- **[progress-updates] 修复压缩阈值无法逐字输入**：输入期间不再每次按键都写回并触发 K/M 格式化，改为失焦或 Enter 时解析提交一次；`0`、`100K`、`1M` 等写法保持可用。
- **[codemode] 文件工具参数误发时自动恢复**：把 `edit`、`write`、`read` 等文件工具的参数直接发给 `code_run` 时，自动包装成对应工具调用，减少参数错误导致的整轮失败。
- **[qoder] 每日额度耗尽提示修正**：上游返回错误码 110 时按额度耗尽处理，不再误报为其他错误。
- **[reverse] 修复同 Cell 多 Worker 抢同一 claim 卡死**：`frontier` 现在隐藏仍被有效 claim 的动作，返回 `ready`/`blocked`/`empty`、可领取数量与持有人；`CLAIM_CONFLICT` 明确要求换动作或停止，不再等待租约到期。逆向 preset 同步改为按可领取 action 而不是 Cell 决定并发，新 Cell 的单个 `plan` 动作不再被并行 Worker 争抢。
- **[reverse] 原子领工与收尾门禁**：新增 `claim` 的 `next` 操作，在同一把 store 锁内选择并 claim 未领取动作，消除 `frontier` 与 `claim` 之间的竞态；`frontierView` 返回不受展示上限截断的 `available`，并按动作 ID 统计 claim。`finish settle` 拒绝仍有效的 claim，watchdog 报告 claim 年龄并在 10 分钟后请求交接。
```

</details>

**依据 3 · 源码核查**：[src/host/providers/chatgpt-api/adapter.ts:250-281](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/src/host/providers/chatgpt-api/adapter.ts#L250-L281)

账号端点在调用时实际参与。

<details>
<summary>查看原文（32行）</summary>

```text
    credentials: ChatGptApiPoolAccount['credentials'],
    cacheKey: string | undefined,
    signal: AbortSignal,
    _account: ChatGptApiPoolAccount,
  ): Promise<Response> {
    const send = async (serverCompaction: boolean): Promise<StreamFailure> => {
      const body = buildChatGptApiRequest(options, images, {
        entry, settings: { ...settings, serverCompaction }, ...(cacheKey === undefined ? {} : { promptCacheKey: cacheKey }),
      })
      const response = await this.fetchFn(credentials.baseUrl.replace(/\/+$/, '') + CHATGPT_API_RESPONSES_PATH, {
        method: 'POST',
        headers: buildChatGptApiHeaders(credentials.apiKey, true),
        body: JSON.stringify(body),
        signal,
      }).catch((error: unknown) => {
        if (signal.aborted) throw new LlmError('ChatGPT API request was aborted.', 'ABORTED')
        throw new LlmError('ChatGPT API request failed: ' + chatGptApiSafeDetail(error, credentials.apiKey), 'TRANSPORT')
      })
      if (response.ok) return { response, body: '' }
      return { response, body: await response.text().catch(() => '') }
    }
    const compactionScope = credentials.baseUrl + '\n' + entry.id
    const compactionEnabled = settings.serverCompaction && !serverCompactionRejected.has(compactionScope)
    let result = await send(compactionEnabled)
    if (!result.response.ok && result.response.status === 400 && compactionEnabled && isCompactionUnsupported(result.body)) {
      serverCompactionRejected.add(compactionScope)
      result = await send(false)
    }
    if (!result.response.ok) {
      const error = classifyChatGptApiResponse(result.response, credentials.apiKey, result.body) as ClassifiedError
      error.chatgptApiBody = result.body
      if (isHttpContextOverflow(result.response.status, chatGptApiErrorDetail(result.response.status, result.body, credentials.apiKey))) {
```

</details>

**依据 4 · 源码核查**：[src/host/providers/codex-chatgpt/oauth-service.ts:357-382](https://github.com/Aa728848/dsh-chatgpt-subscription/blob/3ad2d17dce708b3b7e50029ad8c5b8d6dba4af48/src/host/providers/codex-chatgpt/oauth-service.ts#L357-L382)

退出动作可按账号核对。

<details>
<summary>查看原文（26行）</summary>

```text
   * Sign out.
   *
   * @param accountId - pooled account to remove; omit to remove the account
   *   that would serve the next request (the pool promotes another one), which
   *   is what a single "sign out" button means to a pool user.
   */
  async logout(accountId?: string): Promise<void> {
    if (this.activeLogin !== null) {
      this.cancelActive(new OAuthServiceError('login-cancelled', 'ChatGPT sign-in was cancelled.'), 'cancelled')
    }
    if (this.pool !== null) {
      const data = await this.pool.read().catch(() => null)
      const target = accountId
        ?? data?.activeAccountId
        ?? data?.accounts.find((account) => account.isPrimary)?.id
      if (target !== undefined) await this.pool.deleteAccount(target)
      this.lastLoginError = undefined
      this.logger.info('[dsh-chatgpt-subscription] OAuth credentials cleared')
      return
    }
    await this.store.clear().catch(() => {
      throw new OAuthServiceError('storage-failed', 'Secure credentials could not be deleted.')
    })
    this.credentialRevision += 1
    this.lastLoginError = undefined
    this.logger.info('[dsh-chatgpt-subscription] OAuth credentials cleared')
```

</details>

#### 缺口

- 全套扩展、其他线路及真实 host 安装未验证
  **影响**：仍不能给常态部署建议或量化节省
  **进一步探讨**：限定一条许可线路核对模型请求、资金和变更回滚

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

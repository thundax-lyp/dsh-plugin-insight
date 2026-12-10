# DSH 插件订阅服务

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[295c11e](https://github.com/V1ki/dsh-plugin-subscriptions/tree/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808)

<!-- BEGIN META -->
[![GitHub ★ 668](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=668&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/V1ki/dsh-plugin-subscriptions) [![npm 30d 20,211](https://img.shields.io/static/v1?label=npm+30d&message=20%2C211&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-subscriptions) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-plugin-subscriptions)
<!-- END META -->

> **功能**：在 DSH 管理多家订阅服务的登录、账户模型及部分用量，并提供选模与账户范围设置。

> **亮点**：宿主提供统一账号与模型入口，新 Google AI Ultra 走独立适配器；图文请求与历史用量保持不同处理边界。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：未出流不能证明服务端未运行。新 Google 线路未进入用量看板，本地统计只适合查看已跟踪范围。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 这版新增的 Google 线路具体提供什么？](#detail-section-11)
  - [Q02 · 文本和图像为什么需要不同的失败规则？](#detail-section-12)
  - [Q03 · 额度和用量看板能否当作账单？](#detail-section-13)
  - [Q04 · 登录和账号设置如何保护使用者的选择？](#detail-section-14)
  - [Q05 · 怎样试用并验证资料接收和账单？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有供应商授权的 DSH 用户可在同一设置里核对一个线路的账户、模型和用量覆盖。

分别使用供应商客户端与独立模型入口，由操作者在多个页面手工核对账号和额度。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 订阅适配器 | 用已配置账号选模型 | 需要对应授权 |
| 账号范围设置 | 控制独立模型入口及池参与 | 两者语义独立 |
| 部分用量视图 | 核查 DSH 内模型消耗 | 不含 Google AI Ultra 和 Copilot |
| 文本及图像请求处理 | 避免直接混合不同请求产物 | 服务端状态和收费仍需核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与 LLM 服务 | 必需 | 加载 provider | 无宿主模型 |
| 对应线路的授权与网络 | 必需 | 完成实际任务 | 退回原供应商入口 |
| 会话查询与持久能力 | 旧会话补扫需要 | 历史用量 | 不能假定已补齐 |
| Web 插槽 | 管理界面需要 | 查看设置及看板 | 相关界面可能未挂载 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 操作者核对一条线路和账户范围 | 模型身份可识别 |
| 使用 | 在同等文本任务观察出流和记账 | 结果与账号、费用可追 |
| 回退 | 关闭试用入口并核对上游授权 | 回到原模型任务流程 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 订阅与宿主 | 核对授权、账户与模型 | 配置时长未知 |
| 持续 | 按供应商实际账单 | 核对路由和用量来源 | 无统一成本 |
| 恢复 | 有可能已产生请求 | 区分账户、回执和账单 | 未核实整个退出过程 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 统一接入 | 模型与账户配置 | 实际节时 |
| 请求处理 | 文本和图像的失败边界 | 正常完成率与计费 |
| 本地用量 | 覆盖部分提供商与会话 | 真实全渠道账单 |

> **思考**：未出流不能证明服务端未运行。新 Google 线路未进入用量看板，本地统计只适合查看已跟踪范围。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：宿主提供统一账号与模型入口，新 Google AI Ultra 走独立适配器；图文请求与历史用量保持不同处理边界。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

宿主账户偏好与目录、文本流、图像及本地统计分层；有用量记录也未必代表已经送达账号内容。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

未出流不能证明服务端未运行。新 Google 线路未进入用量看板，本地统计只适合查看已跟踪范围。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察单条账号线路的接收者、模型与原账单。费用或授权仍未知时退出试用。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核实 Google AI Ultra 接线、图文边界及本地看板覆盖，未独立验证上游账户、账单与宿主运行。

- 已检查：作者 README、包清单、源码路径 src/auth/store.ts、src/index.ts、src/providers/google-ai-ultra.ts、src/translate/google-ai-ultra.ts、docs/providers.zh.md、src/providers/pool.ts、src/providers/image-pool.ts、src/usage/constants.ts、src/usage/usage-dashboard.ts、README.zh.md、src/client/ProviderAccountManager.tsx、src/providers/account-preferences.ts、src/client/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包、Google AI Ultra 新线路与共享图文池和代表性使用记录。未运行真实账户、实际宿主或核查服务商政策。
- 下一步：以最小权限账户和普通文本样例核对实际模型、出流、提供商账单和卸载或撤权边界。

**分析版本**

- **仓库**：[V1ki/dsh-plugin-subscriptions](https://github.com/V1ki/dsh-plugin-subscriptions)
- **版本号**：0.10.0（[固定提交 295c11e](https://github.com/V1ki/dsh-plugin-subscriptions/tree/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808)）
- **版本日期**：2026-12-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在确认请求前并列展示资料接收对象和统计范围，可能减少同名模型造成的错选；以实际账单、账户识别与核对人工做对照。[Q05](#research-q05)

以最小权限账户和普通文本样例核对实际模型、出流、提供商账单和卸载或撤权边界。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 18 | 1754 | — | — | 31157 |
| .mjs | source | 1 | 315 | 259 | 54 | — |
| .ts | source | 84 | 28170 | 20708 | 5882 | — |
| .tsx | source | 22 | 6532 | 5591 | 623 | — |
| .tsx | test | 6 | 259 | 247 | 2 | — |
| .mjs | test | 7 | 1376 | 1333 | 38 | — |
| .ts | test | 78 | 19906 | 17477 | 1184 | — |
| .ts | example | 1 | 235 | 234 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/V1ki/dsh-plugin-subscriptions/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 22](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=22&color=737b86&logo=github)](https://github.com/V1ki/dsh-plugin-subscriptions/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 28](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=28&color=737b86&logo=github)](https://github.com/V1ki/dsh-plugin-subscriptions/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：原有订阅用户如何理解 0.10.0 的登录线路、图文请求边界和用量口径，并选一条有权使用的线路核对？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 这版新增的 Google 线路具体提供什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

固定版本的根包依然提供 DSH 订阅设置、模型与账户接入。新的内置 provider 列表包含 Google AI Ultra，旧 Antigravity 专用适配与输出图片文档在本轮对照中已移除，不能继承成新线路已实现的行为。Google AI Ultra 使用固定 Gemini 目录，通过宿主账户管理与适配器登记；会话请求时取实际账户，发送由会话输入翻译的流式交互。模型表示列出文本与图像输入，不能据此认定支持图像生成、旧输出结构或实时额度查询。源码请求将 store 设为 false，但这不足以证明供应商所有外部数据治理结论。与分别打开各家客户端相比，它能在一个宿主设置中完成线路选择和模型设置；采用前仍要核对供应商给该账户的请求权限、资料范围和计费。

#### 证据与依据

**依据 1 · 源码核查**：[src/auth/store.ts:25-29](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/auth/store.ts#L25-L29)

固定支持的 provider 枚举，包括 Google AI Ultra。

```text
/** Provider routes this plugin can serve. */
export type ProviderId = 'codex' | 'claude' | 'grok' | 'copilot' | 'google-ai-ultra'

/** Every provider route, in display order. */
export const PROVIDER_IDS: readonly ProviderId[] = ['codex', 'claude', 'grok', 'copilot', 'google-ai-ultra']
```

**依据 2 · 源码核查**：[src/index.ts:1094-1116](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/index.ts#L1094-L1116)

新线路具体建立所属账号管理器、适配器及目录注册。

<details>
<summary>查看原文（23行）</summary>

```text
      case 'google-ai-ultra': {
        const tokens = new AccountTokenManager<GoogleAiUltraSession>({
          provider,
          displayName: 'Google AI Ultra (7-day sign-in window)',
          makeOptions: () => ({
            preemptMs: GOOGLE_AI_ULTRA_PREEMPT_MS,
            refresh: session => refreshGoogleAiUltra(session, googleCredentials),
            isPermanent: isGoogleAiUltraPermanentRefreshError,
          }),
          onAccountRemoved: account => {
            googleCooldowns.clear(account)
            authChanged(provider, account)
          },
        })
        accountTokens.set(provider, tokens as AccountTokenManager<StoredSession>)
        const adapter = new GoogleAiUltraAdapter({
          models: catalog[provider], streamIdleTimeoutMs, tokens, resolveAttachments, cooldowns: googleCooldowns,
          ...(config.googleAiUltra?.baseURL === undefined ? {} : { baseURL: config.googleAiUltra.baseURL }),
          defaultEffortOf: model => defaultEffortOf(provider, model),
        })
        adapters.set(provider, adapter)
        handles.set(provider, register(provider, adapter))
        break
```

</details>

**依据 3 · 源码核查**：[src/providers/google-ai-ultra.ts:63-99](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/providers/google-ai-ultra.ts#L63-L99)

固定目录和登录前置，区分输入模态与缺凭据。

<details>
<summary>查看原文（37行）</summary>

```text
  override listModels(provider: string): Promise<readonly LlmModelInfo[]> { return this.listOwnModels(provider) }

  async listOwnModels(provider: string): Promise<readonly LlmModelInfo[]> {
    return this.options.models.map(({ id, name }) => ({ provider, id, name: name ?? id }))
  }

  clearAccountCatalog(): void {
    // The catalog is fixed. Sign-in transitions clear quota cooldowns independently.
  }

  override resolveModel(provider: string, model: string): Promise<LlmResolvedModelInfo> {
    return this.resolveOwnModel(provider, model)
  }

  async resolveOwnModel(provider: string, model: string): Promise<LlmResolvedModelInfo> {
    const entry = this.options.models.find(item => item.id === model)
    if (!entry) throw new LlmError('Unknown Google AI Ultra model: ' + model, 'NO_ADAPTER')
    const profile = googleThinkingProfile(model)
    const reasoning = mergeReasoning(this.options.defaultEffortOf?.(model), profile && {
      efforts: profile.levels.map(level => ({ id: ReasoningEffortId(level), name: effortDisplayName(level) })),
      defaultEffort: ReasoningEffortId(profile.defaultLevel),
    })
    return {
      provider, id: model, name: entry.name ?? model,
      inputModalities: entry.inputModalities ?? ['text', 'image'],
      context: { contextWindow: entry.contextWindow ?? GOOGLE_AI_ULTRA_CONTEXT_WINDOW },
      defaultMaxTokens: Math.min(entry.maxTokens ?? SINGLE_REQUEST_OUTPUT_CAP, SINGLE_REQUEST_OUTPUT_CAP),
      ...(reasoning ? { reasoning } : {}),
    }
  }

  override async *stream(options: GenerateOptions): AsyncIterable<StreamChunk> {
    const account = await this.options.tokens.defaultAccount()
    if (account === undefined) {
      throw new LlmError('Sign in to Google AI Ultra in Settings → Subscriptions.', 'MISSING_CREDENTIAL')
    }
    yield* this.streamAccount(options, account)
```

</details>

**依据 4 · 源码核查**：[src/translate/google-ai-ultra.ts:151-165](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/translate/google-ai-ultra.ts#L151-L165)

请求实际携带格式化输入与流设置。

<details>
<summary>查看原文（15行）</summary>

```text
) {
  const { input, systemInstruction } = buildInput(messages, options.provider, options.model, options.system)
  const tools = options.tools?.map(tool => ({
    type: 'function', name: tool.name, description: tool.description.toWellFormed(),
    parameters: googleToolParameters(tool.parameters),
  }))
  return {
    model: bareGoogleModel(options.model),
    store: false,
    stream: true,
    input,
    ...(systemInstruction ? { system_instruction: systemInstruction } : {}),
    ...(tools?.length ? { tools } : {}),
    generation_config: {
      max_output_tokens: Math.min(options.maxTokens ?? maxTokens, maxTokens, SINGLE_REQUEST_OUTPUT_CAP),
```

</details>

**依据 5 · 作者声明**：[docs/providers.zh.md:143-145](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/docs/providers.zh.md#L143-L145)

作者列出请求协议及无额度查询接口的范围。

```text
- **登录与刷新**使用 PKCE、OIDC nonce 和每账号独立的 ES256 DPoP 密钥。回调侦听 `127.0.0.1` 的随机端口，路径为 `/oauth2callback`，最多等待 10 分钟。手动完成时粘贴完整回调 URL。访问令牌会提前 5 分钟刷新。Google 授权的默认有效期为 7 天，过期后需重新登录。
- **推理**使用 `POST /v1beta/interactions:createPerUserQuota`。每次请求发送完整的类型化对话步骤，始终设置 `store: false`。支持用户和工具结果中的图片、函数工具，以及同账号同模型的思考签名回放。请求最多生成 65,536 个输出 token。
- **额度**由同一账号的全部模型共享。插件没有额度查询入口。服务端返回至少 5 分钟的重置等待时间时，插件在该账号下的所有模型上执行冷却。账号池可切换至其他账号。
```

#### 缺口

- 实际账户可用性、已付费权益及服务方数据政策未独立核验
  **影响**：不能将新增入口当作授权或正式兼容承诺
  **进一步探讨**：以本人有权的账户核查供应商规则及一条非敏感文本请求

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 文本和图像为什么需要不同的失败规则？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

文本池先观察首个非用量的流块；初始只有用量记录并返回失败时，还可以按故障分类判断替代。已有首个有效内容则直接交给宿主，一旦确认出流就把后续错误留给调用方，不能无条件拼接另一成员。新 Google 线路同样跟踪是否已出流，只在出流前允许有界的认证刷新或暂时问题重试，遇到提前结束且未看到完成事件时返回错误。这个边界表示用户是否看到内容，不能用来判断服务商有没有计算或收费。

图像请求的响应与图像是否已经生成不总能同时观察。当前图像池在确定的拒绝分支才允许复选，网络中断或服务器错误保留给调用者，避免因为结果未知再生成一件资产。图像的健康状态按图像用途另记，不能直接当文本路线状态。正确的恢复动作是先核对任务与账号服务端状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/providers/pool.ts:270-303](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/providers/pool.ts#L270-L303)

区分用量、结束与首个内容，按失败分类决定。

<details>
<summary>查看原文（34行）</summary>

```text
    for (const member of candidates) {
      options.signal?.throwIfAborted()
      const adapter = this.options.adapters[member.provider]
      if (adapter === undefined) continue
      tried += 1
      const iterator = streamAccountWithReplay(
        adapter, { ...options, provider: member.provider }, member.account, member.model, this.options.onRequestEnd,
      )[Symbol.asyncIterator]()
      let first: IteratorResult<StreamChunk>
      const leadingUsage: StreamChunk[] = []
      try {
        first = await iterator.next()
        // Usage is metadata, not delivered model content. Empty completions
        // commonly send usage before their terminal failure.
        while (!first.done && first.value.type === 'usage') {
          leadingUsage.push(first.value)
          first = await iterator.next()
        }
        if (first.done === true) {
          throw new LlmError(`${memberLabel(member)} returned an empty stream`, EMPTY_RESPONSE_CODE)
        }
        if (first.value.type === 'finish' && first.value.reason.kind === 'error') {
          const failure = first.value.reason.failure
          throw llmErrorFromFailure(failure)
        }
      } catch (error: unknown) {
        try { await iterator.return?.() } catch { /* preserve the attempt failure */ }
        options.signal?.throwIfAborted()
        const classification = classifyPoolFailure(error, member.provider)
        if (classification.action === 'throw') throw error
        if ('cooldownMs' in classification) {
          this.options.health.markUnavailable(
            classification.scope === 'account'
              ? accountKey(member.provider, member.account)
```

</details>

**依据 2 · 源码核查**：[src/providers/pool.ts:323-338](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/providers/pool.ts#L323-L338)

已经打开正常流后转交宿主并负责停止迭代器。

<details>
<summary>查看原文（16行）</summary>

```text
      this.remember(options.model, options.sessionId, member)
      // Past the first content chunk there is no clean attempt boundary: whatever
      // the member does next (including failing) reaches the caller as-is.
      // The finally closes the member stream when the CALLER walks away
      // early (break / .return()) — manual iteration does not propagate
      // closure the way `yield*` would, and a half-consumed member stream
      // must not linger holding its connection.
      try {
        yield* leadingUsage
        yield first.value
        for (let next = await iterator.next(); next.done !== true; next = await iterator.next()) {
          yield next.value
        }
      } finally {
        try {
          await iterator.return?.()
```

</details>

**依据 3 · 源码核查**：[src/providers/google-ai-ultra.ts:136-176](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/providers/google-ai-ultra.ts#L136-L176)

新线路按已出流状态限制有界重试。

<details>
<summary>查看原文（41行）</summary>

```text
          for await (const frame of parseSse(response.body, () => watchdog.pulse())) {
            if (frame.data.trim() === '[DONE]') continue
            let payload: unknown
            try { payload = JSON.parse(frame.data) } catch {
              if (frame.event === 'error') throw new GoogleRequestError(classifyGoogleAiUltraError(undefined, frame.data, response.headers))
              throw new LlmError('Google AI Ultra returned a malformed stream event', 'TRANSPORT')
            }
            for (const chunk of stream.push(payload, frame.event)) {
              emitted = true
              yield chunk
            }
            if (stream.completed) return
          }
          signal.throwIfAborted()
          throw new LlmError('Google stream ended before interaction.completed', 'TRANSPORT')
        } catch (error) {
          signal.throwIfAborted()
          if (!(error instanceof GoogleRequestError)) throw error
          const { decision } = error
          this.cooldowns.record(key, decision)
          // A response that has begun streaming cannot be replayed safely.
          if (!emitted) {
            if (decision.kind === 'unauthorized' && !didRefresh) {
              didRefresh = true
              session = await withAbortSignal(() => tokens.session(key, true), signal)
              continue
            }
            let ms: number | undefined
            if (decision.kind === 'rate_limited' && rpmRetries < 2) {
              rpmRetries++
              ms = (decision.waitSeconds ?? 15) * 1000 + Math.random() * 2000
            } else if (decision.kind === 'transient' && transientRetries < 2) {
              ms = 2000 * 2 ** transientRetries++
            }
            if (ms !== undefined) {
              watchdog.pause()
              await (this.options.delay ?? ((wait, abort) => sleep(wait, undefined, { signal: abort })))(ms, signal)
              continue
            }
          }
          throw googleAiUltraLlmError(decision)
```

</details>

**依据 4 · 源码核查**：[src/providers/image-pool.ts:53-88](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/providers/image-pool.ts#L53-L88)

确定认证、授权、额度拒绝与模糊输错由不同分支处理。

<details>
<summary>查看原文（36行）</summary>

```text
      try {
        let session = await tokens.session(account)
        signal.throwIfAborted()
        let response = await send(session)
        // Only a definitive unauthorized rejection permits retrying this account.
        if (response.status === 401) {
          await response.body?.cancel()
          session = await tokens.session(account, true)
          signal.throwIfAborted()
          response = await send(session)
        }
        signal.throwIfAborted()
        if (response.ok) {
          if (pooling && owner !== undefined) {
            let affinity = this.sticky.get(owner)
            if (affinity === undefined) { affinity = new Map(); this.sticky.set(owner, affinity) }
            affinity.set(provider, account)
          }
          return response
        }
        // Images can be produced despite timeouts/server failures. Switch only on
        // explicit auth/quota/entitlement rejection, never ambiguous transport/5xx.
        failure = await httpLlmError(response, 'image_generate', { rateLimitReset })
        if (![401, 402, 403, 404, 429].includes(response.status)) throw failure
      } catch (error) {
        signal.throwIfAborted()
        if (!(error instanceof LlmError) || ![ACCOUNT_SUSPENDED_CODE, 'AUTH', 'INVALID_CREDENTIAL', 'MISSING_CREDENTIAL', 'RATE_LIMIT', 'HTTP_402', 'HTTP_404'].includes(error.code)) throw error
        failure = error
      }
      if (!pooling) throw failure
      const delay = failure.failure.providerRetryAfterMs ?? (failure.code === 'RATE_LIMIT'
        ? DEFAULT_QUOTA_COOLDOWN_MS
        : [ACCOUNT_SUSPENDED_CODE, 'AUTH', 'INVALID_CREDENTIAL', 'MISSING_CREDENTIAL'].includes(failure.code) ? AUTH_COOLDOWN_MS : TRANSIENT_COOLDOWN_MS)
      this.health.markUnavailable(key, delay, failure.code)
      this.options.onWarn?.(`image pool ${provider}: account ${members.indexOf(account) + 1}/${members.length} rejected (${failure.code}); checking remaining accounts`)
      lastError = failure
```

</details>

#### 缺口

- 上游是否计费及同条件故障恢复未运行
  **影响**：不能将插件的重试边界视作服务端未执行
  **进一步探讨**：用低额度授权测试账户核对完整响应与账单

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 额度和用量看板能否当作账单？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

当前本地统计覆盖 Codex、Claude、Grok，配置了 Copilot 或新 Google AI Ultra 并不会让它们的统计自动进入聚合。插件需要宿主同时提供会话查询和持久化相关能力才启动旧记录补扫；新记录也可以从运行结束的事件进入用量存储。计算看板不会主动触发上游额度查询。历史会话聚合的记录如果不知账号，只在全部账号视图纳入，避免误归到选中的个人账号。由此，这个视图能辅助判断 DSH 内的用量组成与趋势，不能填补未接入的提供商、宿主之外的使用和账单价目。遇到数字差异先看跟踪覆盖和账号过滤，再去原服务核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/usage/constants.ts:10-19](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/usage/constants.ts#L10-L19)

提供商固定排除与未分类窗口处理。

<details>
<summary>查看原文（10行）</summary>

```text
/** Subscription routes with usage statistics: Codex, Claude, and Grok. */
export type TrackedProvider = Exclude<ProviderId, 'copilot' | 'google-ai-ultra'>

/** Providers whose usage is tracked; the one list every provider check uses. */
export const USAGE_TRACKED_PROVIDERS: readonly TrackedProvider[] = PROVIDER_IDS.filter(
  (provider): provider is TrackedProvider => provider !== 'copilot' && provider !== 'google-ai-ultra',
)

/** Window kinds the view can show; `unclassified` stays hidden until its observed length classifies it. */
export type WindowKind = '5h' | 'weekly' | 'monthly' | 'unclassified'
```

</details>

**依据 2 · 源码核查**：[src/index.ts:887-896](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/index.ts#L887-L896)

旧会话补扫的宿主条件；查看不触发提供商请求。

<details>
<summary>查看原文（10行）</summary>

```text
  ctx.inject(['sessionQuery', 'sessionPersistence'], queryCtx => {
    queryCtx.effect(
      () => preTracking.attach(queryCtx.get('sessionQuery') as HostSessionQuery),
      'dsh-plugin-subscriptions: earlier usage history scan',
    )
  })
  // Usage inspection does not fetch quota or make provider requests.
  const usageService = new UsageService({ store: usageStore, preTracking })
  ctx.effect(() => () => { usageService.dispose() }, 'dsh-plugin-subscriptions: usage service')
  const onRequestEnd = (end: RequestEnd): void => { usageStore.recordRequest(end) }
```

</details>

**依据 3 · 源码核查**：[src/usage/usage-dashboard.ts:601-609](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/usage/usage-dashboard.ts#L601-L609)

未归属账号的旧日记录只在全部账号纳入。

```text
  for (const p of matchedProviders) {
    for (const acct of p.accounts) {
      if (filterAccount !== 'all' && acct.key !== filterAccount) continue
      for (const [date, models] of Object.entries(acct.days)) accumulate(p.provider, acct.key, date, models)
    }
    // The before-tracking days belong to no account: only the "all accounts" view can show them.
    if (filterAccount === 'all') {
      for (const [date, models] of Object.entries(p.preTrackingDays)) accumulate(p.provider, undefined, date, models)
    }
```

**依据 4 · 作者声明**：[README.zh.md:43-54](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/README.zh.md#L43-L54)

作者说明覆盖和 DSH 历史汇总的显示范围。

<details>
<summary>查看原文（12行）</summary>

```text
![订阅用量胶囊展开后显示所有服务商与账号](https://raw.githubusercontent.com/V1ki/dsh-plugin-subscriptions/main/docs/images/usage-badge.png)

点击 DSH 左侧边栏的 **订阅** 进入统一的 **用量**（默认）与 **设置** 标签页（无侧边栏的旧版宿主、以及隐藏了侧边栏入口的浏览器，可用 **设置 → 订阅 → 打开用量看板** 进入）。**用量看板**跨 **Codex**、**Claude** 和 **Grok** 聚合记录输入、输出（推理 token 已包含在输出中，不重复计数）、缓存读取与缓存写入 token（Copilot 和 Google AI Ultra 暂不纳入统计），支持按服务商、账号（含已退出历史账号）及时间范围（`7 天`、`30 天`、`90 天`、`全部`）筛选：

- **总览与趋势** —— KPI 汇总卡片、**26 周 UTC 日历热力图**（点击任意日期下钻查看模型与服务商明细）、每日 Token 堆叠柱状趋势图，以及 **按模型 / 按服务商** 分布视图。
- **额度周期统计** —— 双轴组合图同屏对比每个 5 小时 / 每周周期的 Token 消耗与额度利用率百分比，附带进行中周期快捷胶囊与行内详情卡。

![侧边栏订阅用量看板：KPI 汇总、26 周日历热力图、每日趋势与用量分布](https://raw.githubusercontent.com/V1ki/dsh-plugin-subscriptions/main/docs/images/usage-dashboard.png)

![额度周期统计双轴组合图：周期 Token 用量与额度消耗百分比对比](https://raw.githubusercontent.com/V1ki/dsh-plugin-subscriptions/main/docs/images/usage-quota-cycles.png)

启用统计之前的 DSH 会话用量，会在首次扫描时按事件时间汇总为各服务商的 UTC 逐日数据，仅在 **全部账号** 视图计入。汇总计数与周期元数据保存在本地 `~/.dsh/plugins/subscriptions/usage/`（权限 `0600`），绝不保存提示词、凭据或逐请求日志。**清空历史**可清空单个或全部服务商的插件本地统计，不影响会话、账号或实时额度。详见 [用量追踪与看板](docs/usage-tracking.zh.md)。
```

</details>

#### 缺口

- 真实账单与历史覆盖没有逐项对账
  **影响**：聚合数字只能用于已知范围的趋势观察
  **进一步探讨**：对同一账户、同一时间窗的宿主记录与账单做抽查

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 登录和账号设置如何保护使用者的选择？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

从设置页可以为账号命名，选择是否参与池、是否保留独立模型入口，以及参与的模型范围。宿主通过账户偏好适配器接入目录及请求，不应仅凭能看到模型就判断已经获得供应商授权。固定源码还将 OAuth 客户端密钥的配置回读与普通配置分开，浏览器读到的状态只说明密钥是否配置，而不给出秘密本身。会话凭据原始对象落在本地宿主存储，临时文件写入以后按所有者权限替换；这是本地文件访问措施，不能写成端到端加密或系统密钥环保护。因此跨账户试用应核对参与池的范围、数据归属与失效后的退出，和供应商本身的撤销动作分开。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/ProviderAccountManager.tsx:234-273](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/client/ProviderAccountManager.tsx#L234-L273)

各账号的独立入口与池范围是实际 UI 暴露配置。

<details>
<summary>查看原文（40行）</summary>

```text
        {catalog.accounts.map(account => {
          const preferences = changes[account.key] ?? catalog.settings.accounts?.[account.key] ?? {}
          const selected = accountPoolSelection(preferences, account.models)
          const models = accountModelRows(account, preferences).sort((a, b) =>
            b.name.localeCompare(a.name, undefined, { sensitivity: 'base', numeric: true }) || b.id.localeCompare(a.id))
          return <div key={account.key} role="tabpanel" id={`${tabIdPrefix}-panel-${accountId(account.key)}`}
            aria-labelledby={`${tabIdPrefix}-tab-${accountId(account.key)}`} hidden={activeAccount !== account.key} tabIndex={0}>
          <fieldset style={{ ...stack, border, borderRadius: 'var(--dsw-radius-lg, 12px)', padding: 14, margin: 0 }}>
            <legend style={{ padding: '0 6px', overflowWrap: 'anywhere', maxWidth: '100%' }}>{account.label}</legend>
            {account.unavailable && <p className="dsh-subscription-hint">{t('accountsCatalogUnavailable')}</p>}
            <label style={{ ...stack, gap: 6 }}>
              <span className="dsh-subscription-label">{t('accountsAlias')}</span>
              <input value={preferences.alias ?? ''} placeholder={account.label}
                onChange={event => {
                  const next = { ...preferences }
                  if (event.target.value.trim()) next.alias = event.target.value
                  else delete next.alias
                  edit(account.key, next)
                }} />
            </label>
            <label><input type="checkbox" checked={preferences.poolEnabled !== false}
              onChange={event => edit(account.key, { ...preferences, poolEnabled: event.target.checked })} /> {t('accountsPoolEnabled')}</label>
            <label><input type="checkbox" checked={preferences.independentEntry === true}
              onChange={event => edit(account.key, { ...preferences, independentEntry: event.target.checked })} /> {t('accountsIndependent')}</label>
            <p className="dsh-subscription-hint">{t('accountsIndependentHint')}</p>
            <details>
              <summary style={{ cursor: 'pointer', fontSize: 13 }}>{t('accountsModels')} · {preferences.poolModels === undefined
                ? t('accountsModelsAll') : t('accountsModelsCount', { count: selected.size })}</summary>
              <div style={{ ...stack, marginTop: 12 }}>
                <p className="dsh-subscription-hint">{t('accountsModelsHint')}</p>
                <label><input type="checkbox" checked={preferences.poolModels === undefined} onChange={event => {
                  const next = { ...preferences }
                  if (event.target.checked) delete next.poolModels
                  else next.poolModels = account.models.map(model => model.id)
                  edit(account.key, next)
                }} /> {t('accountsModelsAutomatic')}</label>
                <div style={actions}>
                  <button type="button" onClick={() => edit(account.key, { ...preferences, poolModels: models.map(model => model.id) })}>{t('modelsSelectAll')}</button>
                  <button type="button" onClick={() => edit(account.key, { ...preferences, poolModels: [] })}>{t('modelsSelectNone')}</button>
                </div>
```

</details>

**依据 2 · 源码核查**：[src/providers/account-preferences.ts:62-80](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/providers/account-preferences.ts#L62-L80)

实际执行中区分独立和入池账号选择。

<details>
<summary>查看原文（19行）</summary>

```text
    return await withAbortSignal(async () => this.options.adapter.lastKnownOwnModels?.(this.options.provider, account), signal) ?? []
  }
  private async requireAccount(account: string, model: string, independent: boolean, signal?: AbortSignal): Promise<void> {
    const accounts = await withAbortSignal(this.options.accounts, signal)
    const preferences = this.preference(account)
    if (!accounts.some(entry => entry.key === account)
      || (independent ? preferences?.independentEntry !== true
        : !accountAllowsPool(preferences, model))) {
      throw new LlmError(`Account route unavailable: ${this.options.provider}/${account}/${model}`, 'NO_ADAPTER')
    }
    const models = await this.models(account, signal)
    if (!models.some(entry => entry.id === model)
      || (independent ? this.preference(account)?.independentEntry !== true : !accountAllowsPool(this.preference(account), model))) {
      throw new LlmError(`Account route unavailable: ${this.options.provider}/${account}/${model}`, 'NO_ADAPTER')
    }
  }
  private async fallback(model: string, signal?: AbortSignal): Promise<string> {
    for (const { key } of await withAbortSignal(this.options.accounts, signal)) {
      try { await this.requireAccount(key, model, false, signal); return key } catch { signal?.throwIfAborted() }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:899-914](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/index.ts#L899-L914)

浏览器配置读回省略密钥并只显示是否设置。

<details>
<summary>查看原文（16行）</summary>

```text
  const safePreferences = (provider: ProviderId) => {
    const { oauthClientSecret: _secret, ...settings } = preferences.get(provider)
    return settings
  }
  const googleOAuth = () => {
    const settings = preferences.get('google-ai-ultra')
    const { oauthClientId, oauthClientSecret } = settings
    const view = { ...(oauthClientId ? { oauthClientId } : {}), oauthClientSecretSet: Boolean(oauthClientSecret) }
    try {
      const { source } = resolveGoogleAiUltraCredentials(settings, config.googleAiUltra)
      return { ...view, oauthConfigured: true, oauthSource: source }
    } catch (error) {
      return { ...view, oauthConfigured: false, oauthError: redactGoogleAiUltraOAuthError(error instanceof Error ? error.message : String(error)) }
    }
  }

```

</details>

**依据 4 · 源码核查**：[src/auth/store.ts:434-447](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/auth/store.ts#L434-L447)

本地 JSON 写入的权限与原子替换。

<details>
<summary>查看原文（14行）</summary>

```text
/** Persist the whole store atomically with owner-only permissions. */
async function writeStore(store: SessionMap, path: string): Promise<void> {
  await mkdir(dirname(path), { recursive: true })
  const tmp = `${path}.tmp-${process.pid}-${Math.random().toString(36).slice(2)}`
  try {
    await writeFile(tmp, JSON.stringify(store, null, 2), { mode: 0o600 })
    // An existing destination keeps its old mode through rename on some
    // filesystems; enforce 0600 on the source before the swap.
    await chmod(tmp, 0o600)
    await rename(tmp, path)
  } catch (error) {
    await rm(tmp, { force: true })
    throw error
  }
```

</details>

#### 缺口

- 各系统权限和授权退出未验收
  **影响**：不能保证现场备份、残留或服务方撤权
  **进一步探讨**：用最小权限的测试账户验证持久化及上游撤权

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样试用并验证资料接收和账单？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

试用一条明确获准的接口，用一段非敏感的固定文本做同等任务，先在原入口记录期望模型、账单与结果，再在 DSH 中以独立账号重复。这会暴露模型路由名、实际账户、用量统计与服务端实账是否一致。若当前模型不存在、实际资料接收者或发生的费用无法定位，就关闭试用入口并回原办法；现有额外线路或自动切换仅在获得相应授权并验证额外代价后才评估。Google AI Ultra 用量缺口意味着不能用它来验证看板可替代账单。

可检验的设计假设是在确认请求前显示预计接收对象和当前统计覆盖范围，会减少同名模型被误认为同一供应商账户的情况。用固定短任务对照显示前后，比较误选比例、从账单回溯的时间及是否过度暴露账户细节。若用户依然无法确认数据归属或误选没有降低，则不能用这个界面增量支撑试用收益。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:128-150](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/client/index.ts#L128-L150)

查看设置与用量的连续入口。

<details>
<summary>查看原文（23行）</summary>

```text
  ctx.slots.inject('settings.section', () => ctx.slots.register({
    name: 'settings.section',
    id: 'subscriptions',
    order: 90,
    // A thunk re-evaluated per read, so the nav label follows the active locale.
    label: () => t('nav'),
    inject: injected,
  }, SubscriptionsSection))
  // Wait for the optional host slot; older hosts keep their default icon.
  ctx.slots.inject('settings.section.icon', () => ctx.slots.register({
    name: 'settings.section.icon', id: 'subscriptions',
  }, SubscriptionNavIcon))

  // The unified Subscriptions page (Top Tabs: Usage & Settings) keeps its
  // `main` registration unconditional so Settings → Subscriptions can open it
  // even while the sidebar launcher is hidden. The page stays dormant on
  // older hosts that do not declare the slot.
  const pageInjected = (): SubscriptionsPageInjected => ({ rpc: connection.rpc, t })
  ctx.slots.inject('main', () => ctx.slots.register({
    name: 'main',
    key: SUBSCRIPTIONS_PANEL_ID,
    inject: pageInjected,
  }, SubscriptionsPage))
```

</details>

**依据 2 · 源码核查**：[src/providers/google-ai-ultra.ts:94-107](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/providers/google-ai-ultra.ts#L94-L107)

实际执行取账号并检查对应状态。

<details>
<summary>查看原文（14行）</summary>

```text
  override async *stream(options: GenerateOptions): AsyncIterable<StreamChunk> {
    const account = await this.options.tokens.defaultAccount()
    if (account === undefined) {
      throw new LlmError('Sign in to Google AI Ultra in Settings → Subscriptions.', 'MISSING_CREDENTIAL')
    }
    yield* this.streamAccount(options, account)
  }

  async *streamAccount(options: GenerateOptions, account: string): AsyncIterable<StreamChunk> {
    const key = await this.options.tokens.resolveAccount(account)
    const active = this.cooldowns.active(key)
    if (active) throw googleAiUltraLlmError(active)
    const info = await this.resolveOwnModel(options.provider, options.model)
    const watchdog = idleWatchdog(options.signal, this.options.streamIdleTimeoutMs)
```

</details>

**依据 3 · 源码核查**：[src/usage/constants.ts:10-16](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/usage/constants.ts#L10-L16)

新线路被排除在本地统计，形成现场对账边界。

```text
/** Subscription routes with usage statistics: Codex, Claude, and Grok. */
export type TrackedProvider = Exclude<ProviderId, 'copilot' | 'google-ai-ultra'>

/** Providers whose usage is tracked; the one list every provider check uses. */
export const USAGE_TRACKED_PROVIDERS: readonly TrackedProvider[] = PROVIDER_IDS.filter(
  (provider): provider is TrackedProvider => provider !== 'copilot' && provider !== 'google-ai-ultra',
)
```

**依据 4 · 源码核查**：[src/providers/pool.ts:323-338](https://github.com/V1ki/dsh-plugin-subscriptions/blob/295c11e5e5f659417df1dc7f2fe2d6d30f5cd808/src/providers/pool.ts#L323-L338)

已有输出时仍要收束当前请求而不重做。

<details>
<summary>查看原文（16行）</summary>

```text
      this.remember(options.model, options.sessionId, member)
      // Past the first content chunk there is no clean attempt boundary: whatever
      // the member does next (including failing) reaches the caller as-is.
      // The finally closes the member stream when the CALLER walks away
      // early (break / .return()) — manual iteration does not propagate
      // closure the way `yield*` would, and a half-consumed member stream
      // must not linger holding its connection.
      try {
        yield* leadingUsage
        yield first.value
        for (let next = await iterator.next(); next.done !== true; next = await iterator.next()) {
          yield next.value
        }
      } finally {
        try {
          await iterator.return?.()
```

</details>

#### 缺口

- 同等任务的操作成本与错误资料发送未评估
  **影响**：不能宣称节时、可靠性或费用优势
  **进一步探讨**：用一个非敏任务对照接收账户、数据范围和实际用量

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

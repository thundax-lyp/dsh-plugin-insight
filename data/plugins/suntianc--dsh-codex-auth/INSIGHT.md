# dsh-codex-auth

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[6604d27](https://github.com/suntianc/dsh-codex-auth/tree/6604d271a47a1cdf4d70b31c08af2e673ae536ba)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/suntianc/dsh-codex-auth) [![npm 30d 1,414](https://img.shields.io/static/v1?label=npm+30d&message=1%2C414&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-auth) [![最新发布 2026-09-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-09-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-codex-auth)
<!-- END META -->

> **功能**：把 Codex 登录状态、模型接口、网页搜索和图像生成接入 DeepSeek Harness 的组合包。

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 显示，组合包将模型路由、Web 搜索和会话图像保留在 DSH 的服务链内，并对压缩额外保留可移植的回退表述。

> **主要限制**：[Q02](#research-q02) 显示，实际能力依赖受限的预发行宿主版本与非官方上游通道；适配器已注册不能证明账号、额度或服务有效。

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
  - [Q01 · 组合包把模型、搜索、图片接在哪些入口？](#detail-section-11)
  - [Q02 · 登录态协调、宿主兼容和上游失败如何限制采用？](#detail-section-12)
  - [Q03 · 可移植／原生检查点和图像持久化实际交付了什么？](#detail-section-13)
  - [Q04 · 如何判断观察而非直接使用，后续如何验证？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望在 DSH 会话内连贯使用模型、查找来源并保留图片的人，可以据此观察多能力接线。[Q01](#research-q01)

已有正式模型或搜索接入时可继续使用；需要 Codex 本身的能力时也可在正式客户端完成相应任务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型适配器 | 将 Codex 模型接入 DSH 会话 | 依赖兼容宿主版本与有效上游权限 |
| 网页搜索供应商 | 通过 DSH 搜索链路获取结果 | 有启用配置、有效资格且服务能响应 |
| 图片生成和目录 | 将经校验的图片保存到会话附件 | 依赖资格、参考范围与附件服务，允许部分结果 |
| 双检查点 | 在可移植摘要之上增加供应商检查点 | 实验能力，兼容或缩小检查失败时保留原摘要 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 同版 DSH 预发行图和匹配 Node.js | 是 | 加载组合和宿主能力 | 对比固定兼容列表，检查替代接入 |
| 有效且授权的上游能力 | 真实请求所需 | 模型、搜索及图片服务 | 返回本地错误或停止，费用权限待核对 |
| 宿主附件与工作区服务 | 图片工具所需 | 校验参考图与保留产物 | 观察附件结果，不把请求范围计作产物 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核查 | 开发者固定宿主依赖图与组合配置 | 可定位三条入口及其启停范围 |
| 观察 | 对无账户夹具检查成功与错误返回 | 记录路由、状态及输出格式 |
| 验收产物 | 分开核对查找结果、摘要与合成附件 | 部分输出列出已保存图和失败项 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试宿主环境、模型与依赖 | 固定预发行图及默认路由 | 账户行情和权限未知 |
| 持续 | 模型、搜索或合成请求、附件存储 | 观察状态变化和单项失败 | 实际费用和性能未测 |
| 失败恢复 | 重新请求或回到受支持接入 | 核对替换宿主行为和历史附件 | 不推断退出删除数据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话内串接三种能力 | 三条实际加载与注册链路 | 上游持续供应和账户权益 |
| 图片部分交付 | 校验保存和警告逐件记录 | 重开及维护后的真实可用性 |
| 双检查点 | Portable 先建立，Native 有兼容检查 | 是否节省额度或保持相同回复质量 |

> **思考**：[Q02](#research-q02) 显示，实际能力依赖受限的预发行宿主版本与非官方上游通道；适配器已注册不能证明账号、额度或服务有效。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 显示，组合包将模型路由、Web 搜索和会话图像保留在 DSH 的服务链内，并对压缩额外保留可移植的回退表述。

账户状态、宿主 LLM 路由、搜索与按 Agent 出现的图片工具分别校验，预发行兼容要求与上下文回退都可从代码定位。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 显示，实际能力依赖受限的预发行宿主版本与非官方上游通道；适配器已注册不能证明账号、额度或服务有效。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用无账户夹具观察编排与错误语义。需要持续正式模型或搜索时，维持已有受支持接入。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持多能力接线及若干恢复检查；账户、上游服务、输出体验和配置安全未做运行验收。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、cordis.patch.yml、src/index.ts、src/search.ts、src/image.ts、src/codex-auth-service.ts、src/loopback-rpc.ts、src/runtime-compatibility.ts、src/compaction.ts、src/native-compaction.ts、src/native-checkpoint-replay.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅固定源码，不读取真实登录态，不发起上游请求，不执行目标插件或真实账户授权。
- 下一步：在同一无账户夹具分别核对无凭据、搜索上游失败、附件部分保存与检查点模型变更，以及不同层状态的可查性。

**分析版本**

- **仓库**：[suntianc/dsh-codex-auth](https://github.com/suntianc/dsh-codex-auth)
- **版本号**：0.3.4-rc.2（[固定提交 6604d27](https://github.com/suntianc/dsh-codex-auth/tree/6604d271a47a1cdf4d70b31c08af2e673ae536ba)）
- **版本日期**：2026-10-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出把宿主已加载、能力本地就绪与上游结果分开呈现，并用无账户的受控错误夹具检验是否减少误判。

在同一无账户夹具分别核对无凭据、搜索上游失败、附件部分保存与检查点模型变更，以及不同层状态的可查性。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 21 | 3060 | — | — | 44993 |
| .mjs | source | 5 | 449 | 425 | 9 | — |
| .ts | source | 34 | 7418 | 6279 | 647 | — |
| .tsx | source | 4 | 1140 | 1042 | 25 | — |
| .ts | test | 26 | 10233 | 9379 | 98 | — |
| .tsx | test | 4 | 540 | 486 | 10 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/suntianc/dsh-codex-auth/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：当开发者把既有 Codex 会话能力接入 DSH，本组件在模型、搜索与图片各自的宿主链路中提供哪些有效增量，关键权限和兼容前提由谁保障？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 组合包把模型、搜索、图片接在哪些入口？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

目标用户是已有 DSH 环境、平时另开 Codex 或配置不同供应商工具的开发者。代表任务是让模型在同一会话处理公开样例，需要搜索时保留来源，需要图片时能重新找到附件。直接在 Codex 完成任务，或选择 DSH 中受支持的模型适配器与搜索供应商，也能满足主要动作；本包增量是共用宿主认证服务后，把既有能力接进 DSH 的当前会话和相同附件系统，而不需要用户手工搬运每段结果。
 
根补丁按三个宿主加载行分别启动主模型适配器、搜索和图片。包默认在 Web profile 指定 Codex 搜索 Provider；它将路由交到 DSH 的供应商机制，只有启用、凭据有效、上游响应有效时发生搜索。本包注册的是模型路由和工具接线，不是自行实现模型或搜索引擎。图片能力采用 Agent 级注册，读取资格后依据最新代次决定是否挂载，设置、请求和会话状态改变会触发更新。由此，配置里看到这三项不代表每个 Agent 都能看到工具，也不代表其他账户或宿主版本有同样权益。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:1-14](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/cordis.patch.yml#L1-L14)

组合包默认设置搜索路由，并分三行挂载主能力。

<details>
<summary>查看原文（14行）</summary>

```text
# One installable Codex Capability Bundle with independently enabled Host rows.
# Select Codex globally rather than relying on single-provider auto-selection;
# a later user profile patch can still override this deployment choice.
- id: web
  config:
    searchProvider: codex

- insert:
    - id: llm-codex-auth
      name: 'dsh-codex-auth'
    - id: codex-search
      name: 'dsh-codex-auth/search'
    - id: codex-image
      name: 'dsh-codex-auth/image'
```

</details>

**依据 2 · 源码核查**：[src/index.ts:125-141](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/index.ts#L125-L141)

宿主调用 registerAdapter 挂载模型路由。

<details>
<summary>查看原文（17行）</summary>

```text
    const adapter = new CodexAuthAdapter(ctx, {
      auth: service,
      authJsonPath,
      credentialRef: credentialReference,
      refreshLeadMs: config.refreshLeadMs,
      fetchImpl: fetch,
      displayName: config.displayName,
      settings: () => currentSettings(),
      transport: config.transport,
      websocketConnectTimeoutMs: config.websocketConnectTimeoutMs,
      timeoutMs: config.timeoutMs,
    })
    const registration = ctx.llm.registerAdapter([CODEX_ROUTE], adapter)
    announceModelPolicyChange = () => {
      adapter.replaceRouteGeneration()
      registration.replace([CODEX_ROUTE])
    }
```

</details>

**依据 3 · 源码核查**：[src/search.ts:176-204](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/search.ts#L176-L204)

供给全局搜索入口与发起方模型选择。

<details>
<summary>查看原文（29行）</summary>

```text
/** Cordis plugin name for the independent Search row. */
export const name = 'codex-search'
export const inject = ['web', 'codexAuth']

/** Register the Global Codex Search Provider with independently live settings. */
export function apply(ctx: Context, config: Config): void {
  const auth = ctx.get('codexAuth') as CodexAuthService | undefined
  if (auth === undefined) throw new Error('codex-search: shared codexAuth service is unavailable')
  const current = (): CodexSearchSettings => searchSettings(config)
  ctx.inject(['settings'], settingsCtx => {
    settingsCtx.effect(() => settingsCtx.settings.configure({ auto: false }, ctx.fiber))
  })
  ctx.web.registerSearchProvider(new CodexSearchProvider({
    auth,
    settings: () => current(),
    fetchImpl: fetch,
    requestId: () => String(ctx.get('agents')?.currentInitiator()?.id ?? randomUUID()),
    initiatingModel: () => initiatingCodexModel(ctx),
  }))
}

function initiatingCodexModel(ctx: Context): string | undefined {
  const agent = ctx.get('agents')?.currentInitiator()
  if (agent === undefined) return undefined
  const config = agent.session.requestHeader()?.config
  const provider = config?.provider ?? agent.options.provider
  const model = config?.model ?? agent.options.model
  return provider === CODEX_ROUTE && typeof model === 'string' && model.length > 0 ? model : undefined
}
```

</details>

**依据 4 · 源码核查**：[src/image.ts:876-925](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/image.ts#L876-L925)

图片按 Agent 资格注册，在请求和释放事件中重算。

<details>
<summary>查看原文（50行）</summary>

```text
  const refreshAgent = async (agent: Agent, route?: LlmCallConfig): Promise<void> => {
    if (disposed) return
    const generation = (generations.get(agent) ?? 0) + 1
    generations.set(agent, generation)
    const eligible = await isAgentEligible(ctx, auth, current(), agent, route)
    if (disposed || generations.get(agent) !== generation) return
    const registered = registrations.get(agent)
    if (!eligible) {
      registered?.()
      registrations.delete(agent)
      return
    }
    if (registered !== undefined) return
    const disposers = definitions.map(definition => agent.ctx.tools.register(definition))
    registrations.set(agent, () => { for (const dispose of disposers.reverse()) dispose() })
  }
  const refreshAll = (): void => {
    if (disposed) return
    for (const agent of ctx.agents.list()) void refreshAgent(agent)
  }

  ctx.effect(() => () => {
    disposed = true
    for (const dispose of registrations.values()) dispose()
    registrations.clear()
    generations.clear()
  }, 'codex-image: scoped tool cleanup')

  ctx.inject(['settings'], settingsCtx => {
    settingsCtx.effect(() => settingsCtx.settings.configure({ auto: false }, ctx.fiber))
  })
  ctx.on('loader/volatile-update', refreshAll)
  ctx.on('agent/created', ({ agent }) => { void refreshAgent(agent) })
  ctx.on('agent/request', async ({ agent }, next) => {
    const route = await next()
    await refreshAgent(agent, route)
    return route
  })
  ctx.on('agent/disposed', ({ agent }) => {
    generations.delete(agent)
    registrations.get(agent)?.()
    registrations.delete(agent)
  })
  ctx.on('llm/adapters-updated', refreshAll)
  ctx.on('session/event', (session, event) => {
    if (event.type !== 'request/header') return
    const agent = ctx.agents.get(session.id)
    if (agent !== undefined) void refreshAgent(agent)
  })
  ctx.effect(() => auth.watchStatus(refreshAll), 'codex-image: auth eligibility')
```

</details>

#### 缺口

- 缺少同任务受控对照和真实用户证据
  **影响**：不知道跨应用搬运时间减少多少，也没有实际服务权益证据
  **进一步探讨**：用同一公开样例和本地模拟回复比较消息、搜索来源、附件查找和人工核对

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 登录态协调、宿主兼容和上游失败如何限制采用？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本

#### 完整回答

认证服务运行于宿主，短期内存缓存需要 token 有效、缓存未过时和登录态文件仍是同一版本。没有可用缓存时，多个进程内请求共享正在解析的任务。刷新回写前重新读取文件并比较同一凭据来源，检测到已更换的状态会放弃旧写；实际写入后读回确认。状态界面读取的是不含 token 的状态视图。这降低进程内竞态与过期读的风险；不能由此推断不同进程、账户变更及异常退出都不会让共享登录态改变。
 
服务为浏览器账户控制注册只在显式回环绑定的处理器，无 Web 服务器的交互命令路径另由本地组合决定。这个回环办法按宿主部署开启，并非每个请求单独认证的证据。依赖图只接受两套完整且同版的预发行 DSH 组合，不能用几个模块各自落在版本范围推断兼容。搜索的限速会给错误而非绕过，部分服务异常有限重试，超大响应和非 JSON 结果拒绝。作者将所用上游渠道标为非官方、可能变更，关键部署不能以当前源码固定外部可用性。没有同版本上游调用结果、额度与费用依据。

#### 证据与依据

**依据 1 · 源码核查**：[src/codex-auth-service.ts:194-230](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/codex-auth-service.ts#L194-L230)

凭据缓存与并发等待按文件版本边界协调。

<details>
<summary>查看原文（37行）</summary>

```text
  async credential(signal?: AbortSignal): Promise<CodexCredential | undefined> {
    throwIfAborted(signal)
    if (this.disposed) return undefined
    const cached = this.cachedCredential
    if (cached !== undefined) {
      const fresh = await this.cachedCredentialFresh(cached)
      if (this.disposed) return undefined
      if (fresh) return cached.credential
    }
    let flight = this.credentialFlight
    if (flight === undefined) {
      flight = this.resolveCredential(this.lifecycleAbort.signal).finally(() => {
        if (this.credentialFlight === flight) this.credentialFlight = undefined
      })
      this.credentialFlight = flight
    }
    return waitForCredential(flight, signal, this.lifecycleAbort.signal)
  }

  /**
   * Whether a cached credential may still be served: the token must remain
   * comfortably valid, the entry must be younger than the cache ceiling, and
   * the auth file must not have changed under it (a `codex login` re-run or
   * another process's refresh). The file check is one stat — no read, no lock.
   */
  private async cachedCredentialFresh(cached: CachedCredential): Promise<boolean> {
    const leadMs = this.options.refreshLeadMs ?? DEFAULT_REFRESH_LEAD_MS
    if (cached.accessTokenExpiresAt !== undefined && cached.accessTokenExpiresAt - Date.now() < leadMs) {
      return false
    }
    if (Date.now() - cached.cachedAt >= CREDENTIAL_CACHE_MAX_AGE_MS) return false
    try {
      const current = await readAuthFileVersion(this.options.authJsonPath)
      return current !== undefined && sameAuthFileVersion(current, cached.fileVersion)
    } catch {
      return false
    }
```

</details>

**依据 2 · 源码核查**：[src/codex-auth-service.ts:233-247](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/codex-auth-service.ts#L233-L247)

账户状态读取只返回状态视图。

<details>
<summary>查看原文（15行）</summary>

```text
  /** Describe the current login state without exposing any token material. */
  async status(): Promise<CodexAuthStatusView> {
    if (this.lastStatus !== undefined && Date.now() - this.statusReadAt < STATUS_CACHE_TTL_MS) {
      return this.lastStatus
    }
    let file: CodexAuthFile | undefined
    try {
      file = await readAuthFile(this.options.authJsonPath)
    } catch (error) {
      if (!this.disposed) this.warnCredentialFailure('status could not read the Codex Login State', error)
    }
    const status = statusFromFile(file, this.available, this.codexVersion, this.options.credentialRef)
    if (this.disposed) return status
    this.statusReadAt = Date.now()
    return this.publishStatus(status)
```

</details>

**依据 3 · 源码核查**：[src/codex-auth-service.ts:398-430](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/codex-auth-service.ts#L398-L430)

重新读取、比较来源、原子写入并核对结果。

<details>
<summary>查看原文（33行）</summary>

```text
    signal?: AbortSignal,
  ): Promise<CodexAuthSnapshot | undefined> {
    if (isAborted(signal)) return undefined
    const current = await readAuthSnapshot(this.options.authJsonPath)
    if (isAborted(signal) || current === undefined) return undefined
    const leadMs = this.options.refreshLeadMs ?? DEFAULT_REFRESH_LEAD_MS
    if (!needsRefresh(authState(current.file), leadMs) && !refreshTooOld(current.file, MAX_REFRESH_AGE_MS)) {
      return current
    }
    if (!sameRefreshLineage(previous, current.file, reply)) {
      this.publishStatus(statusFromFile(current.file, this.available, this.codexVersion, this.options.credentialRef))
      return undefined
    }
    if (!await this.commitAuthFile(mergeRefreshed(current.file, reply), signal)) return undefined
    if (isAborted(signal)) return undefined
    const persisted = await readAuthSnapshot(this.options.authJsonPath)
    if (persisted === undefined
      || needsRefresh(authState(persisted.file), leadMs)
      || refreshTooOld(persisted.file, MAX_REFRESH_AGE_MS)) return undefined
    return persisted
  }

  /** Commit one non-cancellable atomic write while keeping teardown joined. */
  private async commitAuthFile(file: CodexAuthFile, signal?: AbortSignal): Promise<boolean> {
    if (isAborted(signal)) return false
    const writer = this.options.authFileWriter ?? writeAuthFile
    const commit = Promise.resolve().then(() => writer(this.options.authJsonPath, file))
    this.commitFlights.add(commit)
    try {
      await commit
      return !isAborted(signal)
    } finally {
      this.commitFlights.delete(commit)
```

</details>

**依据 4 · 源码核查**：[src/loopback-rpc.ts:25-45](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/loopback-rpc.ts#L25-L45)

区别 Web RPC 与本地组合的命令入口策略。

<details>
<summary>查看原文（21行）</summary>

```text
export function loopbackMode(webServerHost: string | undefined): LoopbackRpcMode {
  return webServerHost === '127.0.0.1' ? 'enabled' : 'blocked'
}

/** Command-entry denial shown when the Host exposes the commands seam beyond loopback. */
export const ACCOUNT_COMMAND_DENIED_MESSAGE = 'Codex account commands require a local DSH Host (no WebServer or 127.0.0.1-bound)'

/**
 * Decide slash-command activation for one Host composition. The account
 * command is the local-terminal login entry point: a composition with no
 * WebServer can only dispatch through local UI adapters, and a loopback-bound
 * WebServer is the same machine, so both are enabled. Any other WebServer bind
 * exposes the shared commands seam to remote callers, and DSH 0.1.2-alpha.5
 * command invocations carry no caller/carrier authority with which to exempt
 * the local terminal, so those compositions fail closed for every caller.
 *
 * This is a Host activation policy, not a per-request source check.
 */
export function commandAccountMode(webServer: { readonly host?: string } | undefined): LoopbackRpcMode {
  if (webServer === undefined) return 'enabled'
  return loopbackMode(webServer.host)
```

</details>

**依据 5 · 源码核查**：[src/runtime-compatibility.ts:1-15](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/runtime-compatibility.ts#L1-L15)

两套版本图必须各自内部一致。

<details>
<summary>查看原文（15行）</summary>

```text
/** Each supported DSH graph is verified independently; mixed graphs are never accepted. */
export const SUPPORTED_DSH_RUNTIMES: readonly string[] = Object.freeze([
  '0.2.1-rc.1',
  '0.2.1-rc.2',
])

/** Only the two observed prereleases; future RCs and stable releases need their own verification. */
export const SUPPORTED_DSH_PEER_RANGE = '0.2.1-rc.1 || 0.2.1-rc.2'

export function isSupportedDshGraph(versions: readonly string[]): boolean {
  const version = versions[0]
  return version !== undefined
    && SUPPORTED_DSH_RUNTIMES.includes(version)
    && versions.every(candidate => candidate === version)
}
```

</details>

**依据 6 · 源码核查**：[src/search.ts:146-170](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/search.ts#L146-L170)

限流错误、不成功响应和体积及解码保护。

<details>
<summary>查看原文（25行）</summary>

```text
      if (response.status === 429) {
        throw new WebError('Codex Web Search was rate-limited; retry later', 'CODEX_SEARCH_RATE_LIMIT')
      }
      if (response.status >= 500 && response.status <= 599 && attempt < MAX_SEARCH_ATTEMPTS) {
        await cancelBody(response)
        await abortableDelay(retryBaseDelayMs * 2 ** (attempt - 1), signal, 'CODEX_SEARCH_CANCELLED')
        continue
      }
      if (!response.ok) {
        await cancelBody(response)
        throw new WebError(
          `Codex Web Search returned HTTP ${response.status}`,
          'CODEX_SEARCH_UPSTREAM',
        )
      }

      const text = await readBoundedResponseText(response, MAX_SEARCH_RESPONSE_BYTES, signal, {
        tooLarge: () => new WebError('Codex Web Search response exceeded the safe size limit', 'CODEX_SEARCH_RESPONSE_TOO_LARGE'),
        cancelled: () => new WebError('Codex Web Search was cancelled', 'CODEX_SEARCH_CANCELLED'),
      })
      try {
        return JSON.parse(text) as unknown
      } catch {
        throw new WebError('Codex Web Search returned an invalid JSON envelope', 'CODEX_SEARCH_RESPONSE')
      }
```

</details>

**依据 7 · 作者声明**：[README.md:24-27](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/README.md#L24-L27)

作者明确第三方渠道不可依赖作生产接口。

```text
> **⚠️ Unofficial channel — personal development only.** The private,
> account-gated `chatgpt.com/backend-api` surface is unsupported, revocable, and
> may be rate-limited or changed without notice. Do not rely on it for
> production workloads.
```

#### 缺口

- 多进程竞争与真实权限、外部接口均未实测
  **影响**：不能结论说可稳定供给或符合任意部署的隔离要求
  **进一步探讨**：只用合成状态对照版本变动、非回环配置与无响应时的宿主错误

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 可移植／原生检查点和图像持久化实际交付了什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

实验性压缩先完成宿主 Basic 的 Portable 摘要，再尝试构建该供应商的 Native 检查点。阶段对象和输入不一致、不合资格、熔断打开或普通上游错误时不产生 Native；有 Native 结果还要通过严格缩小检查，才将两种表示保存到同一摘要产物。回放侧按路由、账户标识摘要、模型、适配器代次和兼容摘要核对，只选择 Native 或 Portable 的一个表示。可移植摘要是兼容退路，绝不应从状态码推断模型响应质量或节约账户额度；在取消等路径错误要另看。
 
图片工具区分生成与编辑。会话已有图像凭图像标识从当前会话映射查找；工作区引用由宿主文件服务核对归属、格式及大小后纳入受限附件流程，随后才作为参考输入送到外部合成服务。返回件逐个验证与保存，个别保存失败或尺寸不符产生警告，只要仍有合格附件可返回部分结果，全部失败才报无有效图。因此一批图片实际成功数应按附件和警告核验，而不是按请求件数或 HTTP 返回码。未检验浏览器回看、归档和卸载之后的持久化结果。

#### 证据与依据

**依据 1 · 源码核查**：[src/compaction.ts:336-369](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/compaction.ts#L336-L369)

始终先取 Portable，Native 还需通过缩小检查。

<details>
<summary>查看原文（34行）</summary>

```text
  protected override summarize(
    input: PortableSummarizationInput,
    agent: Agent,
    signal?: AbortSignal,
  ): Promise<PortableSummaryResult> {
    const compactionId = currentCompactionId(agent)
    if (compactionId !== undefined) {
      codexNativeCompactionCoordinator.noteCompactionId(compactionId)
    }
    return codexNativeCompactionCoordinator.withPortableCapture(
      input.messages,
      signal,
      currentExplicitReasoningEffort(agent),
      async () => {
        const portable = await super.summarize(input, agent, signal)
        const native = await codexNativeCompactionCoordinator.createCheckpoint(
          input.messages,
          portable.provider,
          portable.model,
          signal,
        )
        if (native === undefined) return portable
        const summary = [...portable.summary, native]
        if (!dualSummaryClearlyShrinks(
          input,
          summary,
          message => this.ctx.tokenMeter.estimateMessage(message),
        )) {
          codexNativeCompactionCoordinator.noteStrictShrink(portable.model)
          return portable
        }
        return { ...portable, summary }
      },
    )
```

</details>

**依据 2 · 源码核查**：[src/native-compaction.ts:418-450](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/native-compaction.ts#L418-L450)

阶段与资格检查以及断路器失败退路。

<details>
<summary>查看原文（33行）</summary>

```text
    const operation = this.storage.getStore()
    const phase = operation?.phase
    if (operation === undefined || phase === undefined || phase.input !== input) return undefined
    const operationSignal = signal ?? phase.signal ?? operation.callerSignal
    operationSignal.throwIfAborted()
    let lease: NativeCompactionBreakerLease | undefined
    let startedAt: number | undefined
    try {
      const eligible = eligibleCapture(operation, phase, portableProvider, portableModel)
      if (eligible === undefined) {
        emitDiagnostic(operation, portableModel, {
          event: 'eligibility',
          eligibility: 'ineligible',
        })
        return undefined
      }
      emitDiagnostic(operation, portableModel, {
        event: 'eligibility',
        eligibility: 'eligible',
      })
      const accountHash = hashCodexAccountIdentity(eligible.credential.accountId)
      lease = nativeCompactionBreaker.acquire(nativeCompactionBreakerKey(
        accountHash,
        portableModel,
        codexResponsesUrl(eligible.providerRequest.baseUrl),
      ))
      if (lease === undefined) {
        emitDiagnostic(operation, portableModel, {
          event: 'fallback',
          breakerState: 'open',
          reason: 'circuit-open',
        })
        return undefined
```

</details>

**依据 3 · 源码核查**：[src/native-checkpoint-replay.ts:240-265](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/native-checkpoint-replay.ts#L240-L265)

选择一个表示，核对模型、账户与兼容摘要。

<details>
<summary>查看原文（26行）</summary>

```text
    const usedNative = this.isCompatible(scope, payload, entry.checkpoint)
    return {
      usedNative,
      items: usedNative
        ? entry.checkpoint.replacementItems.map(item => structuredClone(item))
        : [portableUserItem(entry.portableText)],
    }
  }

  private isCompatible(
    scope: ReplayScope,
    payload: Record<string, unknown>,
    checkpoint: CodexNativeCheckpointV1,
  ): boolean {
    if (scope.generation !== this.generation
      || scope.provider !== CODEX_ROUTE
      || checkpoint.provenance.provider !== scope.provider
      || scope.accountHash === undefined
      || checkpoint.provenance.accountHash !== scope.accountHash) return false
    const input = compatibilityInput(scope, scope.accountHash, payload)
    if (input === undefined || checkpoint.provenance.model !== input.model) return false
    try {
      return checkpoint.compatibilityDigest === codexNativeCheckpointCompatibilityDigest(input)
    } catch {
      return false
    }
```

</details>

**依据 4 · 源码核查**：[src/image.ts:340-392](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/image.ts#L340-L392)

参考图像按当前会话或工作区及大小条件读取。

<details>
<summary>查看原文（53行）</summary>

```text
  if (references.length === 0) return []
  const limits = options.attachments.imageLimits
  if (references.length > limits.maxImagesPerMessage) {
    throw new ImageCapabilityError('Reference Images exceed the deployment image-count limit', 'IMAGE_REFERENCE_LIMIT')
  }
  const agent = requireAgent(exec)
  const authorized = new Map(collectSessionImages(agent).map(item => [item.handle, item.attachment]))
  const resolved: Array<{ stored: StoredImageAttachment }> = []
  let totalBytes = 0
  const accept = (stored: StoredImageAttachment): void => {
    if (totalBytes + stored.ref.bytes > limits.maxMessageImageBytes) {
      throw new ImageCapabilityError('Reference Images exceed the deployment total-byte limit', 'IMAGE_REFERENCE_LIMIT')
    }
    totalBytes += stored.ref.bytes
    resolved.push({ stored })
  }
  for (const reference of references) {
    if (reference.kind === 'session') {
      const attachment = authorized.get(reference.handle)
      if (attachment === undefined) {
        throw new ImageCapabilityError(
          `Image Handle ${JSON.stringify(reference.handle)} is not authorized by this session`,
          'IMAGE_REFERENCE_NOT_AUTHORIZED',
        )
      }
      const stored = await options.attachments.readImage(attachment, exec.signal)
      accept(stored)
      continue
    }
    if (/^https?:\/\//iu.test(reference.path)) {
      throw new ImageCapabilityError('HTTP(S) reference images are not supported; use a session handle or workspace path', 'IMAGE_REFERENCE_INVALID')
    }
    const cwd = agent.session.header.cwd
    if (typeof cwd !== 'string' || cwd.length === 0) {
      throw new ImageCapabilityError('A workspace reference requires an active workspace', 'IMAGE_WORKSPACE_REQUIRED')
    }
    const root = await options.fs.resolve(cwd, { cwd, signal: exec.signal })
    const target = await options.fs.resolve(reference.path, { cwd, signal: exec.signal })
    if (!options.fs.contains(root, target)) {
      throw new ImageCapabilityError('The reference image must stay inside the active workspace', 'IMAGE_REFERENCE_OUTSIDE_WORKSPACE')
    }
    const data = await options.fs.readBytes(target, exec.signal, options.attachments.imageLimits.maxImageBytes)
    const mediaType = detectImageMediaType(data)
    if (mediaType === undefined || !options.attachments.imageLimits.mediaTypes.includes(mediaType)) {
      throw new ImageCapabilityError('The workspace reference is not a supported raster image', 'IMAGE_REFERENCE_INVALID')
    }
    const input: SaveImageAttachment = { data, mediaType, name: basename(reference.path) }
    await options.attachments.validateImage(input)
    if (totalBytes + data.byteLength > limits.maxMessageImageBytes) {
      throw new ImageCapabilityError('Reference Images exceed the deployment total-byte limit', 'IMAGE_REFERENCE_LIMIT')
    }
    const ref = await options.attachments.saveImage(input)
    accept({ ref, data })
```

</details>

**依据 5 · 源码核查**：[src/image.ts:249-272](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/image.ts#L249-L272)

生成图逐个保存、记录警告，可能部分成功。

<details>
<summary>查看原文（24行）</summary>

```text
  const envelope = await dispatchImageRequest(options, endpoint, body, credential, exec)
  const { created, candidates, warnings } = await validateImageEnvelope(
    options,
    envelope,
    args.n,
    references.length,
    references.reduce((total, reference) => total + reference.stored.ref.bytes, 0),
  )
  const images: CanonicalImageItem[] = []
  for (const candidate of candidates) {
    try {
      const attachment = await options.attachments.saveImage(candidate.input)
      images.push({ handle: imageHandle(attachment), attachment, origin: 'generated' })
      const actualSize = `${String(attachment.width)}x${String(attachment.height)}`
      if (args.size !== 'auto' && actualSize !== args.size) {
        warnings.push({ index: candidate.index, code: 'IMAGE_SIZE_MISMATCH', message: `Requested ${args.size}; the backend returned ${actualSize}.` })
      }
    } catch {
      warnings.push({ index: candidate.index, code: 'IMAGE_STORAGE_FAILED', message: 'The validated image could not be stored durably.' })
    }
  }
  if (images.length === 0) {
    throw new ImageCapabilityError('No valid generated image remained after validation', 'IMAGE_RESPONSE_EMPTY')
  }
```

</details>

#### 缺口

- 缺少不同模型的摘要质量与附件重开观测
  **影响**：持久化语义可定位，但不能确认实际回看、数据最小化或成本收益
  **进一步探讨**：在固定宿主用合成附件和合成状态覆盖生成、失败、过大和模型变更

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何判断观察而非直接使用，后续如何验证？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

当前适合做技术观察。能维护 DSH 预发行环境的开发人员，可以先检查同版本入口能否在本地模拟服务下选择正确模型、报出搜索失败、保存合成图片，辅以一组无账户、无真实凭据的界面状态夹具。首次核对宿主整套版本、浏览器绑定与默认搜索 Provider。使用期间需人工辨认限流、无权限、消息上下文回退和部分附件成功；排查成本包括复现版本图和恢复原配置。上游资格、服务稳定性、内容去向和费用均需用户的适用授权与更可靠依据。若主需求只是获取稳定模型、正式搜索或例行生成，无需让核心任务依赖这个实验渠道。
 
一个可证伪的改进是提供按能力分别显示的状态卡，让“已加载”“本地准备好”“上游返回合格结果”分别呈现，默认不把界面状态解释成真实额度。可用合成输入注入预期的缺版本、上游超时和单个附件保存失败；若新状态比现有独立错误不更快指向责任层或造成更多无效查询，则收益不成立。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-11](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/package.json#L1-L11)

声明单包版本和 Node.js 条件。

<details>
<summary>查看原文（11行）</summary>

```text
{
  "name": "dsh-codex-auth",
  "description": "One DeepSeek Harness Codex capability bundle for ChatGPT login, LLM access, Web Search, and durable Image Creation",
  "version": "0.3.4-rc.2",
  "type": "module",
  "packageManager": "pnpm@11.7.0",
  "engines": {
    "node": "^22.19.0 || >=24.0.0"
  },
  "publishConfig": {
    "access": "public"
```

</details>

**依据 2 · 源码核查**：[src/index.ts:143-157](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/index.ts#L143-L157)

连接设置与 Web account RPC 依据真实绑定启用。

<details>
<summary>查看原文（15行）</summary>

```text
  ctx.inject(['settings'], settingsCtx => {
    settingsCtx.effect(() => settingsCtx.settings.configure({ auto: false }, ctx.fiber))
  })
  ctx.on('loader/volatile-update', announceModelPolicyChange)
  ctx.inject(['connection'], connectionCtx => {
    const webServer = connectionCtx.get('webServer')
    accountMode = commandAccountMode(webServer)
    const guard = createLoopbackRpcGuard(
      webServer?.host,
      (endpoint, payload, signal) => handleCodexAuthRpc(service, endpoint, payload, signal),
    )
    if (guard.mode === 'blocked') {
      connectionCtx.logger.warn('llm-codex-auth: account RPC is disabled because the WebServer is not loopback-bound')
    }
    return registerAccountRoutes(connectionCtx.connection, CODEX_AUTH_RPC_NAMESPACE, ['status', 'usage', 'login'], guard.handler)
```

</details>

**依据 3 · 源码核查**：[src/search.ts:146-170](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/search.ts#L146-L170)

可观察上游错误类型与限制。

<details>
<summary>查看原文（25行）</summary>

```text
      if (response.status === 429) {
        throw new WebError('Codex Web Search was rate-limited; retry later', 'CODEX_SEARCH_RATE_LIMIT')
      }
      if (response.status >= 500 && response.status <= 599 && attempt < MAX_SEARCH_ATTEMPTS) {
        await cancelBody(response)
        await abortableDelay(retryBaseDelayMs * 2 ** (attempt - 1), signal, 'CODEX_SEARCH_CANCELLED')
        continue
      }
      if (!response.ok) {
        await cancelBody(response)
        throw new WebError(
          `Codex Web Search returned HTTP ${response.status}`,
          'CODEX_SEARCH_UPSTREAM',
        )
      }

      const text = await readBoundedResponseText(response, MAX_SEARCH_RESPONSE_BYTES, signal, {
        tooLarge: () => new WebError('Codex Web Search response exceeded the safe size limit', 'CODEX_SEARCH_RESPONSE_TOO_LARGE'),
        cancelled: () => new WebError('Codex Web Search was cancelled', 'CODEX_SEARCH_CANCELLED'),
      })
      try {
        return JSON.parse(text) as unknown
      } catch {
        throw new WebError('Codex Web Search returned an invalid JSON envelope', 'CODEX_SEARCH_RESPONSE')
      }
```

</details>

**依据 4 · 源码核查**：[src/image.ts:257-272](https://github.com/suntianc/dsh-codex-auth/blob/6604d271a47a1cdf4d70b31c08af2e673ae536ba/src/image.ts#L257-L272)

图片部分成功形成观测样例。

<details>
<summary>查看原文（16行）</summary>

```text
  const images: CanonicalImageItem[] = []
  for (const candidate of candidates) {
    try {
      const attachment = await options.attachments.saveImage(candidate.input)
      images.push({ handle: imageHandle(attachment), attachment, origin: 'generated' })
      const actualSize = `${String(attachment.width)}x${String(attachment.height)}`
      if (args.size !== 'auto' && actualSize !== args.size) {
        warnings.push({ index: candidate.index, code: 'IMAGE_SIZE_MISMATCH', message: `Requested ${args.size}; the backend returned ${actualSize}.` })
      }
    } catch {
      warnings.push({ index: candidate.index, code: 'IMAGE_STORAGE_FAILED', message: 'The validated image could not be stored durably.' })
    }
  }
  if (images.length === 0) {
    throw new ImageCapabilityError('No valid generated image remained after validation', 'IMAGE_RESPONSE_EMPTY')
  }
```

</details>

#### 缺口

- 可观测性改进及有效对照均未实施
  **影响**：无法认定会减少误诊或人工成本
  **进一步探讨**：在同一无账户夹具中比对现有错误与分层状态定位时间

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

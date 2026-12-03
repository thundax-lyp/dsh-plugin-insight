# DSH Kiro

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[c9a397f](https://github.com/dat-lequoc/dsh-kiro/tree/c9a397fe567fe3406be7b0e3e7ee060335193e74)

<!-- BEGIN META -->
[![GitHub ★ 20](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=20&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dat-lequoc/dsh-kiro)
<!-- END META -->

> **功能**：把 Kiro 模型供应线路接入 DeepSeek Harness，统一管理账号、模型选项和用量显示。

> **亮点**：[Q01](#research-q01) 将模型发现和账号配置放进宿主工作流，[Q02](#research-q02) 区分自管和独立凭据范围。

> **主要限制**：[Q02](#research-q02) 退出插件自管账号仍可能回落到独立缓存，[Q03](#research-q03) 的 Token 显示可能是近似估算。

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
  - [Q01 · 哪个主入口使 Kiro 模型出现在 DSH，并怎样提供目录？](#detail-section-11)
  - [Q02 · 点击移除或退出后，为什么模型请求仍可能看到别的账号？](#detail-section-12)
  - [Q03 · 显示的 Token、缓存和模型能力能否直接用来估算账单？](#detail-section-13)
  - [Q04 · 何时可以观察，如何使账号或模型状态不容易被混淆？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已获服务许可、希望在原生 DSH 工作流中管理 Kiro 模型和账号的用户。

使用独立的现有 Kiro 客户端或原生 DSH 模型也可工作；集中可减少界面切换但引入兼容及授权判断。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 目录与选择 | 管理 Kiro 模型可见性 | 目录回退不等于权限 |
| 自管账号 | 维护活动凭据和注销 | 可回落独立本机缓存 |
| 用量转换 | 向 DSH 提供上游计数 | 无精确值时只是估算 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 Node 与 DSH | 必需 | 宿主和 Web 设置 | 本轮未验证不在声明范围部署 |
| 有明确服务许可的账户 | 必需 | 完成请求及认证 | 保留原有工具 |
| 宿主附件读取 | 图片功能才需要 | 向上游送适配的图像 | 只在文本模式核查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核身份 | 用户确认许可及单独 profile | 账号来源和范围明确 |
| 核目录 | 宿主加载获准模型 | 出现回退时复核真实可用性 |
| 核计量 | 运营者查使用记录并测试停用 | 显示来源和授权理解无歧义 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 服务与本机宿主资源 | 核配合方式与许可 | 费率未知 |
| 持续 | 套餐及用量收支 | 监视目录、状态与计量 | 估算非账单 |
| 失败恢复 | 可能需重新认证 | 切回客户端，核本机与上游 | 外部缓存生命周期独立 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 模型选择 | 真实宿主登记、目录更新与回退 | 具体线路许可和当前服务状态 |
| 账号管理 | 自管优先和作用范围 | 云端撤销并发 |
| 计量呈现 | 精确优先、缺时估算 | 实际账单与预估偏差 |

> **思考**：[Q02](#research-q02) 退出插件自管账号仍可能回落到独立缓存，[Q03](#research-q03) 的 Token 显示可能是近似估算。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将模型发现和账号配置放进宿主工作流，[Q02](#research-q02) 区分自管和独立凭据范围。

[Q01](#research-q01) 的模型选择和配置校验有明确失败回退。[Q02](#research-q02) 的目录优先级区分本机数据所有权。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 退出插件自管账号仍可能回落到独立缓存，[Q03](#research-q03) 的 Token 显示可能是近似估算。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先核许可和目录来源，再比较用量；任何账号或资费不清都回原客户端。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持适配器接线和有边界的账号管理。账号许可、模型可用性及真实费用均未独立验收。

- 已检查：作者 README、包清单、源码路径 README.zh.md、cordis.patch.yml、package.json、src/auth.ts、src/index.ts、src/translate.ts、src/web.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：只看固定适配、账户、本机权限、目录和计量；未登录外部服务或核实供应商许可。
- 下一步：适用条件得到确认后用隔离 profile 对照最小纯文本样本和运行配置。

**分析版本**

- **仓库**：[dat-lequoc/dsh-kiro](https://github.com/dat-lequoc/dsh-kiro)
- **版本号**：0.1.20（[固定提交 c9a397f](https://github.com/dat-lequoc/dsh-kiro/tree/c9a397fe567fe3406be7b0e3e7ee060335193e74)）
- **版本日期**：2026-10-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 建议将来源、能力及计量可靠性明确显示，测试是否减少误用和排查。

适用条件得到确认后用隔离 profile 对照最小纯文本样本和运行配置。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 186 | 173 | 0 | — |
| .cjs | source | 1 | 1185 | 1047 | 79 | — |
| .js | source | 2 | 5036 | 4014 | 1026 | — |
| .md | source | 4 | 719 | — | — | 9164 |
| .ts | source | 20 | 6953 | 5062 | 1528 | — |
| .ts | test | 34 | 6694 | 5742 | 515 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-03），可前往 [GitHub Issues](https://github.com/dat-lequoc/dsh-kiro/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：具备服务许可的个人能否在 DSH 中区分 Kiro 可选择模型、当前账号和真实费用，使用前需核对哪些条件？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪个主入口使 Kiro 模型出现在 DSH，并怎样提供目录？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

面向在 DSH 查看和使用获准账号的个人用户。补丁装入 llm-kiro，主入口创建已管理的凭据、模型和用量服务，向宿主登记可配置供应线路和适配器并绑定 Web API。模型发现成功时合并目录并联接本机启用项；请求异常时日志给出告警并返回配置中的目录，因此能看到模型不保证账号当前允许使用该模型。配置热重载后以最新合法配置处理新请求；不合法的一次更新保留最后一次能解析的配置，操作者需看日志确认设置确实生效。相比在原生 DSH 和 Kiro 界面来回切换，此包把模型与账户状态融入一个宿主，服务权限仍由服务方限定。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:14-16](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/cordis.patch.yml#L14-L16)

包的主条目。

```text
- insert:
    - id: llm-kiro
      name: dsh-kiro
```

**依据 2 · 源码核查**：[src/index.ts:409-432](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/index.ts#L409-L432)

设置热更新保留上一份合法配置。

<details>
<summary>查看原文（24行）</summary>

```text
export function apply(ctx: Context, config: Config): void {
  ctx.inject(['settings'], (child) => { child.effect(() => child.settings.configure({ auto: false }, ctx.fiber)) })
  let lastRaw: Options | undefined
  let lastGood: ResolvedKiroOptions | undefined
  const options = (): ResolvedKiroOptions => {
    const raw = plainOptions(config)
    if (raw === lastRaw && lastGood !== undefined) return lastGood
    try {
      const next = resolveAdapterOptions(raw)
      lastRaw = raw
      lastGood = next
      return next
    } catch (error) {
      // Static composition resolves before anything registers, so this branch
      // only sees a live settings snapshot failing a beyond-schema bound:
      // keep serving the last good facts and say so once per bad snapshot.
      if (lastGood === undefined) throw error
      lastRaw = raw
      ctx.logger.error('llm-kiro: keeping the last good configuration after an invalid settings section')
      ctx.logger.error(error)
      return lastGood
    }
  }
  options()
```

</details>

**依据 3 · 源码核查**：[src/index.ts:452-480](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/index.ts#L452-L480)

真实模型发现、回退及附件依赖。

<details>
<summary>查看原文（29行）</summary>

```text
  const discovery = new KiroModelDiscovery({ resolveToken: tokenResolver })
  const modelSettings = new FileModelSettingsStore()
  const usage = new KiroUsageService({ resolveToken: tokenResolver })
  const adapter = new KiroAdapter({
    options,
    resolveToken: tokenResolver,
    discoverModels: async (connection, signal) => {
      try {
        const models = await discovery.list(connection, signal)
        await modelSettings.mergeCatalog(models)
        return models
      } catch (error: unknown) {
        ctx.logger.warn('dsh-kiro: live model discovery failed; using the configured catalog')
        ctx.logger.warn(error)
        return connection.models
      }
    },
    currentModels: connection => discovery.current(connection),
    selectModels: models => modelSettings.enabledModels(models),
    // Read lazily: image bytes live in the attachment service, and a profile
    // that mounts none should simply have no images rather than fail to load.
    // The request-image encoder arrived after the first attachment release, so
    // the capability is checked rather than assumed — an older harness then
    // reports images as unsupported instead of failing inside the adapter.
    resolveAttachments: () => {
      const store = ctx.get('attachments') as AttachmentStore | undefined
      return typeof store?.readImageRequest === 'function' ? store : undefined
    },
  })
```

</details>

**依据 4 · 源码核查**：[src/index.ts:481-506](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/index.ts#L481-L506)

宿主适配器与 Web 管理注册。

<details>
<summary>查看原文（26行）</summary>

```text
  ctx.llm.registerConfigurableProviders([
    { provider: PROVIDER, displayName: 'Kiro', settingsNs: NS, settingsPath: [] },
  ])
  // Route effects bind to this apply fiber via the stable `ctx` reference,
  // even when a swap runs inside the scoped settings callback below.
  const registration = ctx.llm.registerAdapter([PROVIDER], adapter)
  let registeredPolicy = options().retryPolicy
  const ensureRegistrationFacts = (): void => {
    const policy = options().retryPolicy
    if (deepEqualJson(policy, registeredPolicy)) return
    // The registry captures the retry policy at registration, so it is the one
    // fact per-request resolution cannot refresh. `replace` re-reads it in one
    // synchronous registry section, with no window where the route is absent.
    registration.replace([PROVIDER])
    registeredPolicy = policy
  }

  ctx.on('loader/volatile-update', ensureRegistrationFacts)
  registerWebApi(ctx, {
    managedDirectory,
    options,
    discovery,
    modelSettings,
    usage,
    resolveToken: tokenResolver,
  })
```

</details>

#### 缺口

- 当前可授权的账号和模型以及 hosted 使用许可未独立验证
  **影响**：不能承诺其中某个商业模型可用
  **进一步探讨**：先核服务方对该账号、客户端和调用方式的明确许可

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 点击移除或退出后，为什么模型请求仍可能看到别的账号？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

主入口依序解析插件自管目录及本机 Kiro IDE/CLI 缓存，只允许自管目录刷新写回。某目录奠定 accounts 文档后以该文档为权威，不回头从同目录旧通配文件恢复已经退出的账号；空记录或缺少凭据可进入下一目录，非缺失认证错误会暴露而不是被下一个账号掩盖。Web 登出终止当前登录流程、删除插件自管凭据并清模型与用量缓存；移除一个账号则更新该目录的当前选择和同步文件，再向近端显示新状态。即使所有自管账号被删除，插件仍可能读取独立 Kiro 缓存；停用插件和从服务方撤销授权也属于不同操作。真要停用线路，应优先切回不加载该适配器的 profile 并在许可的系统中独立核对上游授权与本机状态。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:434-451](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/index.ts#L434-L451)

自管凭据和另一目录顺序不同，刷新只写自管目录。

<details>
<summary>查看原文（18行）</summary>

```text
  const managedDirectory = credentialDirectory()
  const tokenResolver = (connection: KiroConnectionOptions, signal: AbortSignal) =>
    resolveTokenFromDirectories([
      managedDirectory,
      kiroCredentialDirectory(),
    ], {
      expiryBufferMs: connection.tokenExpiryBufferMs,
      fetchJson: (url, body) => postJson(url, body, connection.proxyUrl, signal),
      fetchForm: (url, body) => postForm(url, body, connection.proxyUrl, signal),
      ...connection.profileArn === undefined
        ? { resolveProfileArn: (accessToken, region, authMethod) => discoverKiroProfileArn(
          connection,
          { accessToken, region, authMethod, expiresAt: Date.now() + 60_000 },
          signal,
        ) }
        : {},
      writableDirectories: [managedDirectory],
    })
```

</details>

**依据 2 · 源码核查**：[src/auth.ts:450-487](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/auth.ts#L450-L487)

已写文档的优先级、认证错误和缺失回退。

<details>
<summary>查看原文（38行）</summary>

```text
export async function resolveTokenFromDirectories(
  directories: readonly string[],
  options: DirectoryTokenSourceOptions,
): Promise<KiroToken> {
  const unique = [...new Set(directories)]
  const writable = new Set(options.writableDirectories ?? [])
  const { writableDirectories: _writableDirectories, ...resolveOptions } = options
  let lastMissing: unknown
  for (const cacheDir of unique) {
    const store = new KiroAccountStore(cacheDir)
    // A written document is authoritative for its directory: an installation
    // whose accounts were all signed out must not silently fall back to the
    // single-file credential it migrated from.
    if (await store.exists()) {
      try {
        // The document is authoritative for what to read, but it does not make
        // every directory writable: a rotated credential is only written back
        // where this caller owns the directory, exactly as `persistRefresh` was.
        return await resolveStoredAccount(store, resolveOptions, undefined, writable.has(cacheDir))
      } catch (error: unknown) {
        if ((error as { code?: unknown }).code !== 'MISSING_CREDENTIAL') throw error
        lastMissing = error
        continue
      }
    }
    try {
      return await resolveToken({
        ...resolveOptions,
        cacheDir,
        persistRefresh: writable.has(cacheDir),
      })
    } catch (error: unknown) {
      if ((error as { code?: unknown }).code !== 'MISSING_CREDENTIAL') throw error
      lastMissing = error
    }
  }
  if (lastMissing !== undefined) throw lastMissing
  throw new LlmError('No Kiro credential sources were configured', 'MISSING_CREDENTIAL')
```

</details>

**依据 3 · 源码核查**：[src/web.ts:551-559](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/web.ts#L551-L559)

登出只处理 managedDirectory 及相关插件缓存。

```text
            if (path === 'logout' && request.method === 'POST') {
              loginController?.abort('Kiro logout')
              login = undefined
              await deleteDeviceCredentials(dependencies.managedDirectory)
              dependencies.discovery.clear()
              dependencies.usage.clear()
              emitUpdated()
              sendJson(response, 200, { ok: true, value: await status() })
              return
```

**依据 4 · 源码核查**：[src/web.ts:596-620](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/web.ts#L596-L620)

激活与移除更新目录版本和缓存。

<details>
<summary>查看原文（25行）</summary>

```text
              const revision = optionalRevision(body.revision)
              await accountStore().activate(accountId, revision)
              await syncManagedCredentialFile(dependencies.managedDirectory)
              dependencies.discovery.clear()
              dependencies.usage.clear()
              emitUpdated()
              sendJson(response, 200, { ok: true, value: await status() })
              return
            }
            if (path === 'accounts/remove' && request.method === 'POST') {
              const body = await readJson(request)
              const accountId = requiredText(body.accountId, 'account id')
              const replacementId = optionalText(body.replacementId)
              const revision = optionalRevision(body.revision)
              const removed = await accountStore().remove(accountId, {
                ...replacementId === undefined ? {} : { replacementId },
                ...revision === undefined ? {} : { expectedRevision: revision },
              })
              await dropRegistration(dependencies.managedDirectory, removed.credential)
              await syncManagedCredentialFile(dependencies.managedDirectory)
              dependencies.discovery.clear()
              dependencies.usage.clear()
              emitUpdated()
              sendJson(response, 200, { ok: true, value: await status() })
              return
```

</details>

**依据 5 · 作者声明**：[README.zh.md:88-106](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/README.zh.md#L88-L106)

作者解释本地账户和原 Kiro 缓存关系。

<details>
<summary>查看原文（19行）</summary>

```text
内置登录只写入 `$DSH_HOME/storages/kiro-auth`（通常为 `~/.dsh/storages/kiro-auth`），token 与设备注册文件权限为 `0600`。**退出**只删除这些由插件管理的文件。

自管设备流程凭据（Builder ID、Google、GitHub 与 IDC）通过对应 region 的 AWS OIDC 刷新；单独导入的 refresh token 通过 Kiro desktop auth 服务刷新；Microsoft external-IdP 只允许向受信任的 Microsoft 登录域提交 refresh token。轮换后的自管 refresh token 与发现到的 profile ARN 会原子写回。API key 作为长期凭据使用，并发送 Kiro 要求的 `TokenType: API_KEY`。

若自管凭据不存在，适配器会读取 Kiro IDE/CLI 的 `~/.aws/sso/cache/kiro-auth-token.json` 及其引用的 client-registration 文件，不会删除或覆盖 Kiro 自己的凭据；Kiro 自有凭据刷新后只保存在内存中。

凭据优先级：

1. dsh-kiro 自管凭据
2. Kiro IDE/CLI SSO 缓存

### 多账号

插件会保存你添加的每一个登录，请求使用其中的**当前账号**。账号保存在 `$DSH_HOME/storages/kiro-auth/accounts.json`：单个原子写入、仅本人可读的文档，包含全部凭据与当前选择。

- **添加账号**会保存新凭据并切换为当前账号，与以往登录的语义一致；新增不会覆盖已有账号，若要重新认证某一行请用 **重新登录**，此时不会改变当前选择。
- 每行显示名称、认证方式、region 与凭据状态（*可用*、*下次使用时刷新*、*需要登录*），并提供 **使用**（切换为当前账号）、**重新登录**（只重新认证该账号）与 **移除**。
- 移除当前账号时，若还有其他账号，选择会自动交给另一个已保存账号。**退出所有账号**会删除全部账号及其设备注册；Kiro IDE/CLI 回退不受影响，在没有自管账号时仍然生效。
- 该选择对整个凭据存储生效、跨会话保持。已开始的请求继续使用它开始时捕获的账号；刷新 token 不会覆盖刷新期间完成的登录。
```

</details>

#### 缺口

- 真实刷新及停用后请求认证未验证
  **影响**：静态读取发现不能断言服务端是否还接受授权
  **进一步探讨**：用独立的许可测试账号检查自管目录和宿主停用结果

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 显示的 Token、缓存和模型能力能否直接用来估算账单？

**研究主题**：功能与机制、缺陷与关键质疑、效果与总成本

#### 完整回答

上游带精确 tokenUsage 时，翻译器把计数喂给宿主；缺精确值时，用上游窗口使用百分比乘上下文容量并对输出字符数做估算。缓存字段只有真实由上游提供时才有，不能读显示零来判定无缓存；账号 credits 是套餐层数据，也不能与单次请求 Token 混算。此区别同时影响阈值，如工具代码积累很多时，过早或过晚压缩都可能影响结果。模型图像能力也依目录及宿主附件服务：入口只在宿主有实际读取图像请求方法时提供读取器，固定 README 的通用限制和更具体的模型能力描述存在不一致。仅在获准模型上做一次实际能力核对，再决定使用图像或只开纯文本。接入有账号、订阅、自管凭据存储以及日后切换成本；真实消费依服务方记录。

#### 证据与依据

**依据 1 · 源码核查**：[src/translate.ts:524-545](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/translate.ts#L524-L545)

记录精确用量与百分比。

<details>
<summary>查看原文（22行）</summary>

```text
        usage = tokenUsageOf(event.tokenUsage) ?? usage
        // The terminal event repeats the percentage; keep it as a fallback for
        // the routes that send this event but no token buckets.
        const percentage = event.tokenUsage?.contextUsagePercentage
        if (typeof percentage === 'number' && Number.isFinite(percentage)) {
          contextPercentage = percentage
        }
        if (typeof event.stopReason === 'string' && event.stopReason.length > 0) {
          stopReason = event.stopReason
          stopDetails = event.stopDetails
        }
        break
      }
      case 'contextUsageEvent': {
        const event = parsePayload<WireContextUsageEvent>(frame)
        // The one usage signal every observed route does send. Last value wins:
        // it describes the request as finally priced by the service.
        if (typeof event.contextUsagePercentage === 'number'
          && Number.isFinite(event.contextUsagePercentage)) {
          contextPercentage = event.contextUsagePercentage
        }
        break
```

</details>

**依据 2 · 源码核查**：[src/translate.ts:574-588](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/translate.ts#L574-L588)

结束时优先精确值，否则估算。

<details>
<summary>查看原文（15行）</summary>

```text
  // response: the loop needs something to act on, and the attempt is repeatable.
  const settled: FinishReason = order.length === 0
    && (reason.kind === 'stop' || reason.kind === 'tool-calls')
    ? {
      kind: 'error',
      failure: {
        message: 'Kiro returned a completed response with no content',
        code: EMPTY_RESPONSE_CODE,
      },
    }
    : reason
  const priced = usage
    ?? contextUsageTokens(contextPercentage, contextWindow, outputCharacters)
  if (priced !== undefined) yield { type: 'usage', usage: priced }
  yield { type: 'finish', reason: settled }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:469-479](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/index.ts#L469-L479)

模型选择与附件服务能力门槛。

<details>
<summary>查看原文（11行）</summary>

```text
    currentModels: connection => discovery.current(connection),
    selectModels: models => modelSettings.enabledModels(models),
    // Read lazily: image bytes live in the attachment service, and a profile
    // that mounts none should simply have no images rather than fail to load.
    // The request-image encoder arrived after the first attachment release, so
    // the capability is checked rather than assumed — an older harness then
    // reports images as unsupported instead of failing inside the adapter.
    resolveAttachments: () => {
      const store = ctx.get('attachments') as AttachmentStore | undefined
      return typeof store?.readImageRequest === 'function' ? store : undefined
    },
```

</details>

**依据 4 · 作者声明**：[README.zh.md:205-219](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/README.zh.md#L205-L219)

作者记录精确、估算和 credits 不能混用的边界。

<details>
<summary>查看原文（15行）</summary>

```text
### Token 统计

存在两种信号，适配器优先使用精确的那一种。

当 `metadataEvent` 携带 `tokenUsage` 时，其计数直接映射为 DSH 原生 token usage：未缓存输入、输出、缓存读取与缓存写入，不估算、不重复计数。`totalTokens` 仅用于在某些路由只上报总数而缺少未缓存输入时反推该项。

Kiro 并非在所有路由上都发送 `tokenUsage`——本账号的所有实测请求都没有收到。但它在每次请求都会发送 `contextUsageEvent`，而 wire schema 也把 `contextUsagePercentage` 视为 token 统计的一部分；因此在没有精确计数时，适配器会用该百分比乘以模型公布的上下文窗口来定价。这不只影响展示：DSH 的 token meter 需要以上游用量为锚点，缺失时只能整段用本地启发式估算，压缩阈值会随之漂移。两个参考实现都以相同方式、出于相同原因转换该百分比。

需要明确的是：输入侧是上游自己给出的「窗口占用」测量值，精度取决于上游上报的精度，并非单次请求的精确计数；输出侧完全没有上游信号，由本次流式输出的字符数换算。缓存分项绝不会凭空生成，只有 Kiro 上报时才会出现。

缓存分项只在 Kiro 上报时才出现，而实测中没有任何路由会上报——因此 DSH 显示 `Cache hit 0%`，其含义是「未上报」而不是「没有命中缓存」。缓存确实在发生：同一长前缀的重复请求消耗 0.0417 credits，而首次为 0.0787，降低 47%。Kiro 在服务端按前缀做缓存，因此多轮循环中重发历史本身就能受益；它只是不发送 `cacheReadInputTokens`，而适配器不会凭空造出该值。

服务模型在 `UserInputMessage`、`AssistantResponseMessage` 以及 `Tool` 联合类型中都声明了 `cachePoint: {type: 'default'}`；实测发送会被接受，但没有任何影响：带与不带的冷/热请求 credits 消耗在 17 位有效数字上完全一致。该实验保留在 `tests/live-cache.spec.ts`，以便随时复测而非靠推断。

设置页中的账号 credits 使用量属于套餐层面的独立数据，绝不会换算为单次请求的 token 数。
```

</details>

**依据 5 · 作者声明**：[README.zh.md:309-314](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/README.zh.md#L309-L314)

作者文档还带有图片和其他参数不支持的旧说明。

```text
## 已知限制

- 图片输入目前以 `UNSUPPORTED_CONTENT` 拒绝。
- `temperature`、`topP` 与 stop 序列在 Kiro 的 `generateAssistantResponse` 请求中没有可用位置，会被忽略。
- 工具名必须匹配 `^[A-Za-z][A-Za-z0-9_]{0,63}$`。
- 不支持 SOCKS 代理。
```

#### 缺口

- 套餐边界、目录能力和估值误差均未真实验证
  **影响**：影响可用性与花费，不适合按估算做预算承诺
  **进一步探讨**：用一个明确获准的文本小样核宿主显示和实际账目

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时可以观察，如何使账号或模型状态不容易被混淆？

**研究主题**：采用判断、新假设与验证

#### 完整回答

已有适合的服务账号、并且确认此宿主接入方式受准许者，可先在隔离 profile 观察模型名单、账号来源、用量和关闭动作，再用非敏感文本测试。设置页提供的模型项或账号状态不能决定服务方许可。出现目录回退、服务未授权、缓存继续被读取或计量对不上时，保留原 Kiro 客户端，全程留意真实账户状态。一个可检验的增量是让可选模型和用量细项有已验证、来自配置、按窗口估算的可视标记，并在退出给出正在使用的凭据来源。通过对相同账号的缺目录与缺精确用量两个故障样本观察误选和净排查步骤；如果现有提示已经能区分，就不用增加新的界面。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:458-469](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/index.ts#L458-L469)

目录失败保留配置值。

<details>
<summary>查看原文（12行）</summary>

```text
    discoverModels: async (connection, signal) => {
      try {
        const models = await discovery.list(connection, signal)
        await modelSettings.mergeCatalog(models)
        return models
      } catch (error: unknown) {
        ctx.logger.warn('dsh-kiro: live model discovery failed; using the configured catalog')
        ctx.logger.warn(error)
        return connection.models
      }
    },
    currentModels: connection => discovery.current(connection),
```

</details>

**依据 2 · 源码核查**：[src/auth.ts:450-487](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/auth.ts#L450-L487)

消失的自管账号可导致不同来源。

<details>
<summary>查看原文（38行）</summary>

```text
export async function resolveTokenFromDirectories(
  directories: readonly string[],
  options: DirectoryTokenSourceOptions,
): Promise<KiroToken> {
  const unique = [...new Set(directories)]
  const writable = new Set(options.writableDirectories ?? [])
  const { writableDirectories: _writableDirectories, ...resolveOptions } = options
  let lastMissing: unknown
  for (const cacheDir of unique) {
    const store = new KiroAccountStore(cacheDir)
    // A written document is authoritative for its directory: an installation
    // whose accounts were all signed out must not silently fall back to the
    // single-file credential it migrated from.
    if (await store.exists()) {
      try {
        // The document is authoritative for what to read, but it does not make
        // every directory writable: a rotated credential is only written back
        // where this caller owns the directory, exactly as `persistRefresh` was.
        return await resolveStoredAccount(store, resolveOptions, undefined, writable.has(cacheDir))
      } catch (error: unknown) {
        if ((error as { code?: unknown }).code !== 'MISSING_CREDENTIAL') throw error
        lastMissing = error
        continue
      }
    }
    try {
      return await resolveToken({
        ...resolveOptions,
        cacheDir,
        persistRefresh: writable.has(cacheDir),
      })
    } catch (error: unknown) {
      if ((error as { code?: unknown }).code !== 'MISSING_CREDENTIAL') throw error
      lastMissing = error
    }
  }
  if (lastMissing !== undefined) throw lastMissing
  throw new LlmError('No Kiro credential sources were configured', 'MISSING_CREDENTIAL')
```

</details>

**依据 3 · 源码核查**：[src/translate.ts:574-588](https://github.com/dat-lequoc/dsh-kiro/blob/c9a397fe567fe3406be7b0e3e7ee060335193e74/src/translate.ts#L574-L588)

用量精确和回退需分别表达。

<details>
<summary>查看原文（15行）</summary>

```text
  // response: the loop needs something to act on, and the attempt is repeatable.
  const settled: FinishReason = order.length === 0
    && (reason.kind === 'stop' || reason.kind === 'tool-calls')
    ? {
      kind: 'error',
      failure: {
        message: 'Kiro returned a completed response with no content',
        code: EMPTY_RESPONSE_CODE,
      },
    }
    : reason
  const priced = usage
    ?? contextUsageTokens(contextPercentage, contextWindow, outputCharacters)
  if (priced !== undefined) yield { type: 'usage', usage: priced }
  yield { type: 'finish', reason: settled }
```

</details>

#### 缺口

- 尚无现实故障和认知误差对照
  **影响**：当前只给观察建议
  **进一步探讨**：由持有许可凭据者在无敏感输入的小样中记录显示状态与实际发生

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

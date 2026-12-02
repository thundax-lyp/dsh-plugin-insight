# DSH Codex Auth

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[024d318](https://github.com/FNOSP/fnos-dsh/tree/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin)

<!-- BEGIN META -->
[![GitHub ★ 127](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=127&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FNOSP/fnos-dsh) [![npm 30d 14,891](https://img.shields.io/static/v1?label=npm+30d&message=14%2C891&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-codex-auth) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-codex-auth)
<!-- END META -->

> **功能**：在 DSH 设置管理已授权的 Codex 登录，并同步宿主模型所需授权状态。

> **亮点**：[Q01](#research-q01) 界面登录、状态同步及新增本地化。

> **主要限制**：[Q02](#research-q02) 登出是否覆盖所有本地状态及服务侧授权？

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
  - [Q01 · 正常授权账号在 DSH 中使用模型有哪些新增和延续？](#detail-section-11)
  - [Q02 · 授权、凭据镜像和退出如何区分？](#detail-section-12)
  - [Q03 · 什么情况下试用，怎样判断退出有效？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 使用 DSH 模型页连接已获授权的 Codex 账号。

手工维护宿主模型凭据与目录。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 授权管理 | 注册和退出账号 | 须有用户授权 |
| 状态同步 | 宿主模型使用 | 拆除时核本地和服务授权 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host、pi-ai 与凭据服务 | 是 | 模型目录和真实调用 | 回原服务 |
| 已授权账户 | 是 | 合规登录和治理 | 停用插件 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核对 | 操作者检查登录和无敏请求 | 双方状态一致 |
| 退出 | 核宿主及上游授权 | 回原配置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 接入 | 账号与模型额度 | 登录和实测 | 费用未核实 |
| 退出 | 双层本地状态 | 撤销和复核 | 反代未验 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 状态 | 静态镜像及显示 | 实际一致性 |
| 退出 | 两层清理 | 服务侧撤权 |

> **思考**：[Q02](#research-q02) 登出是否覆盖所有本地状态及服务侧授权？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 界面登录、状态同步及新增本地化。

授权、主模型路径与附加工厂分别核对。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 登出是否覆盖所有本地状态及服务侧授权？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 仅观察正常授权流程。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，实际登录、请求与退出未验。

- 已检查：作者 README、包清单、源码路径 plugins/dsh-codex-auth-plugin/compatibility.json、plugins/dsh-codex-auth-plugin/cordis.patch.yml、plugins/dsh-codex-auth-plugin/package.json、plugins/dsh-codex-auth-plugin/src/client/index.tsx、plugins/dsh-codex-auth-plugin/src/host/adapter.ts、plugins/dsh-codex-auth-plugin/src/host/auth-routes.ts、plugins/dsh-codex-auth-plugin/src/host/store.ts、plugins/dsh-codex-auth-plugin/src/index.ts、plugins/dsh-codex-auth-plugin/src/host/credential-mirror.ts 及固定范围 inventory；组件：plugins/dsh-codex-auth-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：独立子包及其正常授权宿主链。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[FNOSP/fnos-dsh](https://github.com/FNOSP/fnos-dsh)
- **版本号**：8.3.32（[固定提交 024d318](https://github.com/FNOSP/fnos-dsh/tree/024d318405be23ee6cd5ab1ba4c2295b82c0546b)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 设置内管理可能减少手工配置切换。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 22 | — | — | 199 |
| .tsx | source | 4 | 1001 | 769 | 167 | — |
| .ts | source | 30 | 2920 | 2147 | 570 | — |
| .ts | test | 22 | 2060 | 1463 | 375 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/FNOSP/fnos-dsh/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/FNOSP/fnos-dsh/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=13&color=737b86&logo=github)](https://github.com/FNOSP/fnos-dsh/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以正式旧稿 4058feee0fa16d34e123f917978abe47c205f830 的 Q01–Q05 对照固定 024d318405be23ee6cd5ab1ba4c2295b82c0546b，核对本地化和附加适配兼容更新、原授权调用路径及退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 正常授权账号在 DSH 中使用模型有哪些新增和延续？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

子包仍把 OAuth 与账户状态纳入 DSH 设置。新增德、法等七种界面字典。附加适配工厂补齐宿主新版本的单请求图像数量规则；采用的是注释所述的宿主默认值，未确认上游实际承载。主装配仍接宿主 pi-ai，不能把这个附加工厂的限制或图像能力当作主路径已验收。 授权解析成功并得到有效授权结果时，镜像写入宿主凭据引用。主补丁的模型 provider 使用此引用，身份显示或发现目录仍不能代替一次真实模型请求。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-codex-auth-plugin/package.json:70-89](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/package.json#L70-L89)

子包独立 bundle 和 Web 注入

<details>
<summary>查看原文（20行）</summary>

```text
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-api-remotes",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-model-selection",
        "@deepseek-ai/dsh-client-ui-plugin-manager",
        "@deepseek-ai/dsh-client-ui-primitives",
        "@deepseek-ai/dsh-client-ui-renderer",
        "@deepseek-ai/dsh-client-ui-session",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-settings-plugins",
        "@deepseek-ai/dsh-client-locale"
      ],
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-codex-auth-plugin/cordis.patch.yml:1-7](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/cordis.patch.yml#L1-L7)

装配登录插件并说明宿主镜像

```text
- insert:
    - id: dsh-codex-auth
      name: '@tnnevol/dsh-codex-auth'

# Use the official pi-ai settings family so the DSH Models page renders the
# provider's credential status and its standard model-catalog editor. The
# access token is mirrored to this reference by the plugin after OAuth login.
```

**依据 3 · 源码核查**：[plugins/dsh-codex-auth-plugin/src/client/index.tsx:61-70](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/src/client/index.tsx#L61-L70)

七种新增语言字典

<details>
<summary>查看原文（10行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(() => installSemiDshTheme(), 'dsh-codex-auth-plugin: Semi DSH theme')
  const namespace = 'settings.dsh-codex-auth'
  ctx.effect(() => ctx.locale.register(namespace, { zh, en }), 'dsh-codex-auth-plugin: locale')
  ctx.effect(() => ensurePluginLanguages(ctx), 'dsh-codex-auth-plugin: language pack')
  ctx.effect(
    () => registerPluginDictionaries(ctx, namespace, { de, es, fr, it, ja, ko, ru }),
    'dsh-codex-auth-plugin: locale dictionaries',
  )
  const t = ctx.locale.bind(namespace) as CodexAuthSectionProps['t']
```

</details>

**依据 4 · 源码核查**：[plugins/dsh-codex-auth-plugin/src/host/adapter.ts:57-69](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/src/host/adapter.ts#L57-L69)

附加工厂补图像输入数量字段

<details>
<summary>查看原文（13行）</summary>

```text
  const provider = openaiCodexProvider()
  const profiles = new Map<string, ResolvedPiAiProviderProfile>([[CODEX_PROVIDER, {
    provider: CODEX_PROVIDER,
    displayName: 'OpenAI Codex',
    streamIdleTimeoutMs: CODEX_STREAM_IDLE_TIMEOUT_MS,
    maxRequestImageBytes: CODEX_MAX_REQUEST_IMAGE_BYTES,
    maxRequestImages: CODEX_MAX_REQUEST_IMAGES,
    imageOffloadCountQuantum: CODEX_IMAGE_OFFLOAD_COUNT_QUANTUM,
    requestImagePixelBudget: CODEX_REQUEST_IMAGE_PIXEL_BUDGET,
    requestImageMaxBytes: CODEX_REQUEST_IMAGE_MAX_BYTES,
    retryPolicy: resolveRetryPolicy(undefined, 'dsh-codex-auth-plugin retryPolicy'),
    configuredMaxTokens: new Map(),
    piProvider: requestProvider(provider),
```

</details>

**依据 5 · 源码核查**：[plugins/dsh-codex-auth-plugin/cordis.patch.yml:26-43](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/cordis.patch.yml#L26-L43)

主路由仍用宿主 pi-ai provider

<details>
<summary>查看原文（18行）</summary>

```text
- id: llm-pi-ai
  config:
    providers:
      openai-codex:
        displayName: OpenAI Codex
        apiKeyEnv: OPENAI_CODEX_AUTH_TOKEN
        models:
          - id: gpt-6-astra
            name: GPT-6-Astra
            contextWindow: 272000
            maxTokens: 128000
            input: [text, image]
            reasoningEfforts:
              minimal: low
              low: low
              medium: medium
              high: high
              xhigh: xhigh
```

</details>

**依据 6 · 源码核查**：[plugins/dsh-codex-auth-plugin/src/host/credential-mirror.ts:52-60](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/src/host/credential-mirror.ts#L52-L60)

解析授权结果，写入或清除宿主引用

```text
  private async syncNow(): Promise<void> {
    const resolved = await this.models.getAuth(CODEX_PROVIDER)
    const accessToken = resolved?.auth.apiKey
    if (accessToken !== undefined && accessToken.length > 0) {
      await this.credentials.set(CODEX_API_KEY_REF, accessToken)
      return
    }
    await this.credentials.unset(CODEX_API_KEY_REF)
  }
```

#### 缺口

- 无操作及上游合成响应验收
  **影响**：不能据界面或工厂配置推断真实推理能力
  **进一步探讨**：在获授权的测试配置做无敏请求并验证图像声明

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 授权、凭据镜像和退出如何区分？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

本机 OAuth 状态仍写入受限的 JSON，存储修改在锁内进行。插件向宿主模型凭据服务同步授权结果，启动后设定定时同步；登出尝试取消在途登录并清两处本地状态。来源约束有助写入保护，但反向代理的宿主身份及服务侧许可撤回还需分别核实。 同步合并在途操作，底层授权解析得到非空结果才写宿主凭据服务，没有结果即清除。显式清除先等待在途同步后删除宿主引用；异常仍由调用链处理，需要运行验收确认两处最终一致。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-codex-auth-plugin/src/index.ts:54-69](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/src/index.ts#L54-L69)

宿主同步节奏及登记路由

<details>
<summary>查看原文（16行）</summary>

```text
export function apply(ctx: Context): void {
  const store = new CodexCredentialStore()
  const mirror = new CodexCredentialMirror(ctx.credentials, store)
  const syncMirror = (): void => {
    void mirror.sync().catch(error => {
      ctx.logger.warn('dsh-codex-auth: failed to synchronize the Codex credential with dsh', error)
    })
  }
  ctx.effect(() => {
    syncMirror()
    const timer = setInterval(syncMirror, 60_000)
    return () => { clearInterval(timer) }
  }, 'dsh-codex-auth: credential mirror')
  registerCodexAuthRoutes(ctx, store, mirror)
  registerCodexModelRefreshRoute(ctx, store, { update: (ns, patch) => ctx.settings.update(ns, patch) })
  registerCodexGlobalModelRoute(ctx, ctx.agentDefaultModel, ctx.llm)
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-codex-auth-plugin/src/host/store.ts:123-139](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/src/host/store.ts#L123-L139)

锁与所有者权限的原子存储

<details>
<summary>查看原文（17行）</summary>

```text
    return withFileLock(this.filename, async () => {
      const current = await this.readCurrent()
      const candidate = await fn(current)
      if (candidate === undefined) return current
      const document = parseDocument(JSON.stringify({ version: AUTH_FORMAT_VERSION, credential: candidate }), this.filename)
      await writeFileAtomic(this.filename, `${JSON.stringify(document, null, 2)}\n`, {
        mode: 0o600,
        dirMode: 0o700,
      })
      return structuredClone(document.credential)
    })
  }

  async delete(providerId: string): Promise<void> {
    if (providerId !== CODEX_PROVIDER) return
    await mkdir(dirname(this.filename), { recursive: true, mode: 0o700 })
    await withFileLock(this.filename, () => rm(this.filename, { force: true }))
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-codex-auth-plugin/src/host/auth-routes.ts:115-120](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/src/host/auth-routes.ts#L115-L120)

取消在途授权和两层注销

```text
  async signOut(): Promise<void> {
    await this.cancel()
    await logoutCodex(this.store)
    await this.mirror?.clear()
    this.state = { status: 'signed-out' }
  }
```

**依据 4 · 源码核查**：[plugins/dsh-codex-auth-plugin/src/host/auth-routes.ts:275-282](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/src/host/auth-routes.ts#L275-L282)

管理写入来源保护

```text
/** Protect mutating routes while allowing the NAS app's loopback proxy. */
export function trustedRequest(req: IncomingMessage): boolean {
  const fetchSite = header(req, 'sec-fetch-site')?.trim().toLowerCase()
  if (fetchSite === 'cross-site') return false
  const origin = header(req, 'origin')
  if (origin !== undefined) return requestOrigin(req) === normalizeOrigin(origin)
  return localPeer(req)
}
```

**依据 5 · 源码核查**：[plugins/dsh-codex-auth-plugin/cordis.patch.yml:26-43](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/cordis.patch.yml#L26-L43)

主路由仍用宿主 pi-ai provider

<details>
<summary>查看原文（18行）</summary>

```text
- id: llm-pi-ai
  config:
    providers:
      openai-codex:
        displayName: OpenAI Codex
        apiKeyEnv: OPENAI_CODEX_AUTH_TOKEN
        models:
          - id: gpt-6-astra
            name: GPT-6-Astra
            contextWindow: 272000
            maxTokens: 128000
            input: [text, image]
            reasoningEfforts:
              minimal: low
              low: low
              medium: medium
              high: high
              xhigh: xhigh
```

</details>

**依据 6 · 源码核查**：[plugins/dsh-codex-auth-plugin/src/host/credential-mirror.ts:34-60](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/src/host/credential-mirror.ts#L34-L60)

合并同步、显式删除及空结果处理

<details>
<summary>查看原文（27行）</summary>

```text
  /** Refresh OAuth when needed, then update the generic dsh credential seam. */
  async sync(): Promise<void> {
    if (this.operation !== undefined) return this.operation
    const operation = this.syncNow()
    this.operation = operation
    try {
      await operation
    } finally {
      if (this.operation === operation) this.operation = undefined
    }
  }

  /** Remove the mirrored token after the plugin-owned account signs out. */
  async clear(): Promise<void> {
    await this.operation?.catch(() => undefined)
    await this.credentials.unset(CODEX_API_KEY_REF)
  }

  private async syncNow(): Promise<void> {
    const resolved = await this.models.getAuth(CODEX_PROVIDER)
    const accessToken = resolved?.auth.apiKey
    if (accessToken !== undefined && accessToken.length > 0) {
      await this.credentials.set(CODEX_API_KEY_REF, accessToken)
      return
    }
    await this.credentials.unset(CODEX_API_KEY_REF)
  }
```

</details>

#### 缺口

- 未验反代、并发退出及持久文件实际权限
  **影响**：无法确认删除本地状态后服务侧授权也结束
  **进一步探讨**：仅在授权的测试账户确认本地状态和远端撤权范围

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 什么情况下试用，怎样判断退出有效？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

已有正常授权且能从官方入口撤销访问的 DSH 管理者可观察设置内连接。相较手工模型配置，插件登记登录状态并维护宿主凭据镜像。出现账号和请求不一致、能力声明与实际不符或退出残留时停止，恢复原模型设置，并核对宿主引用及服务侧授权。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-codex-auth-plugin/src/index.ts:54-69](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/src/index.ts#L54-L69)

宿主同步节奏及登记路由

<details>
<summary>查看原文（16行）</summary>

```text
export function apply(ctx: Context): void {
  const store = new CodexCredentialStore()
  const mirror = new CodexCredentialMirror(ctx.credentials, store)
  const syncMirror = (): void => {
    void mirror.sync().catch(error => {
      ctx.logger.warn('dsh-codex-auth: failed to synchronize the Codex credential with dsh', error)
    })
  }
  ctx.effect(() => {
    syncMirror()
    const timer = setInterval(syncMirror, 60_000)
    return () => { clearInterval(timer) }
  }, 'dsh-codex-auth: credential mirror')
  registerCodexAuthRoutes(ctx, store, mirror)
  registerCodexModelRefreshRoute(ctx, store, { update: (ns, patch) => ctx.settings.update(ns, patch) })
  registerCodexGlobalModelRoute(ctx, ctx.agentDefaultModel, ctx.llm)
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-codex-auth-plugin/src/host/auth-routes.ts:115-120](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/src/host/auth-routes.ts#L115-L120)

取消在途授权和两层注销

```text
  async signOut(): Promise<void> {
    await this.cancel()
    await logoutCodex(this.store)
    await this.mirror?.clear()
    this.state = { status: 'signed-out' }
  }
```

**依据 3 · 源码核查**：[plugins/dsh-codex-auth-plugin/compatibility.json:2-15](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/compatibility.json#L2-L15)

RC.5 兼容声明

<details>
<summary>查看原文（14行）</summary>

```text
  "schemaVersion": 1,
  "engines": {
    "node": ">=24.9.0"
  },
  "dshPluginApi": {
    "version": "0.2.2-rc.5",
    "packages": [
      "@deepseek-ai/dsh-agent-default-model",
      "@deepseek-ai/dsh-api-remotes",
      "@deepseek-ai/dsh-api-session-controller",
      "@deepseek-ai/dsh-atomic-write",
      "@deepseek-ai/dsh-attachment",
      "@deepseek-ai/dsh-client-connection",
      "@deepseek-ai/dsh-client-locale",
```

</details>

**依据 4 · 源码核查**：[plugins/dsh-codex-auth-plugin/cordis.patch.yml:26-43](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-codex-auth-plugin/cordis.patch.yml#L26-L43)

主路由仍用宿主 pi-ai provider

<details>
<summary>查看原文（18行）</summary>

```text
- id: llm-pi-ai
  config:
    providers:
      openai-codex:
        displayName: OpenAI Codex
        apiKeyEnv: OPENAI_CODEX_AUTH_TOKEN
        models:
          - id: gpt-6-astra
            name: GPT-6-Astra
            contextWindow: 272000
            maxTokens: 128000
            input: [text, image]
            reasoningEfforts:
              minimal: low
              low: low
              medium: medium
              high: high
              xhigh: xhigh
```

</details>

#### 缺口

- 无真实登录、费用或刷新恢复数据
  **影响**：对长期生产收益和版本兼容只能保留未知
  **进一步探讨**：用隔离 profile 记录同任务的状态、请求和退出

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

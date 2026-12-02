# DeepSeek Harness Auth

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[ac44b10](https://github.com/taichuy/deepseek-harness-auth/tree/ac44b1081de6603dbfb6628a9df61f798d9e644d)

<!-- BEGIN META -->
[![GitHub ★ 28](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=28&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/taichuy/deepseek-harness-auth) [![npm 30d 1,236](https://img.shields.io/static/v1?label=npm+30d&message=1%2C236&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-harness-auth) [![最新发布 2026-10-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/deepseek-harness-auth)
<!-- END META -->

> **功能**：为 DeepSeek Harness Web 提供本地账号登录、会话管理和认证代理。

> **亮点**：[Q01](#research-q01) 将本地账号代理接到宿主 Web，[Q02](#research-q02) 追到拒绝、会话及提供方修订。

> **主要限制**：[Q03](#research-q03) 的会话撤销在新请求上生效，不能用退出界面断言原有长连接回收。 [Q02](#research-q02) 的白名单放行也可管理白名单，需把网络范围视为安全设置权限。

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
  - [Q01 · 给单一 DSH Web 实例加本地账号入口，插件负责哪些工作？](#detail-section-11)
  - [Q02 · 登录、拒绝和会话更新怎样接成一条路径？](#detail-section-12)
  - [Q03 · 登出与停用对已有连接是否具有相同作用？](#detail-section-13)
  - [Q04 · 哪些条件满足后才值得替代现有认证层？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的自管管理员需要让授权操作者经同一登录入口使用已有实例。

独立反向代理加认证服务，或保持仅本机可达。插件把 DSH 界面与登录设置组合，但网络、TLS 和原数据权限仍要独立维护。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 登录 | 批准用户连接 | 需初始化账户和正确部署 |
| 代理 | 保护实例公开入口 | 上游仅在本机，按实际网络验收 |
| 登出 | 撤销浏览器会话 | 已建立长连接需另查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 已有 DSH Web | 必需 | 承载用户应用 | 代理没有合法上游 |
| 本机账户状态 | 密码方式必需 | 验证授权用户 | 不发行会话 |
| HTTPS 和可信代理配置 | 远程环境所需 | 保护浏览器连接 | 继续使用现有认证路径 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员配置可回退的隔离环境 | 确认上游仅本机可达 |
| 验证 | 检查授权登录、退出与长连接行为 | 观察边界与预期一致 |
| 恢复 | 出现异常退回已有网关 | 复核监听及访问结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试实例、网络和 TLS | 配置账户与代理 | 人工成本未知 |
| 持续 | 运行代理和核查日志 | 更新权限与维护账户 | 资源开销未量化 |
| 失败恢复 | 切换服务可能影响可用 | 恢复原入口并复查连接 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 访问入口 | 代理检查浏览器会话 | 实际部署覆盖全部流量 |
| 会话失效 | 后续查验考虑 TTL 和修订号 | 已打开连接即时撤销 |
| 运维 | 有账户面板与代理停用 | 长期排障耗时 |

> **思考**：[Q03](#research-q03) 的会话撤销在新请求上生效，不能用退出界面断言原有长连接回收。 [Q02](#research-q02) 的白名单放行也可管理白名单，需把网络范围视为安全设置权限。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将本地账号代理接到宿主 Web，[Q02](#research-q02) 追到拒绝、会话及提供方修订。

[Q02](#research-q02) 的凭据与会话分层支持单独维护，[Q03](#research-q03) 保留了连接在生命周期内各自负责的判定。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 的会话撤销在新请求上生效，不能用退出界面断言原有长连接回收。 [Q02](#research-q02) 的白名单放行也可管理白名单，需把网络范围视为安全设置权限。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先验收隔离环境的允许、拒绝和回收，不确认边界就保留自有代理。 [Q04](#research-q04) 要把获准网段纳入安全设置权限核查，改密由账号会话和现有密码另行控制。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态确认认证组件、请求入口和连接处置。目标网络、TLS 以及真实访问结果未验证。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/center.ts、src/password.ts、src/proxy.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件、密码及认证中心和代理源码与分发配置，未运行或连接目标。
- 下一步：以自有无业务数据测试环境验证代理边界、浏览器登录、注销及禁用后监听。

**分析版本**

- **仓库**：[taichuy/deepseek-harness-auth](https://github.com/taichuy/deepseek-harness-auth)
- **版本号**：0.4.2（[固定提交 ac44b10](https://github.com/taichuy/deepseek-harness-auth/tree/ac44b1081de6603dbfb6628a9df61f798d9e644d)）
- **版本日期**：2026-10-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出部署前呈现监听和回收状态，若排查时间未减少或增加维护负担即退出。

以自有无业务数据测试环境验证代理边界、浏览器登录、注销及禁用后监听。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 308 | — | — | 3314 |
| .mjs | source | 1 | 3 | 2 | 0 | — |
| .ts | source | 11 | 1624 | 1362 | 149 | — |
| .tsx | source | 1 | 211 | 198 | 0 | — |
| .ts | test | 7 | 686 | 603 | 21 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/taichuy/deepseek-harness-auth/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：单一自管 DSH Web 实例的浏览器登录怎样接入，哪些观察足以证明访问边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 给单一 DSH Web 实例加本地账号入口，插件负责哪些工作？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已有一个自管 DSH Web 实例、只想让授权操作者远程登录的管理员，可以由插件组合一个可见登录页、密码提供方和代理。在宿主上游设为本机监听后，代理负责检查进入的请求并交给原界面服务，相比单独维护反代和密码应用，多了和 DSH 一起配置、登录及退出的入口。目标是守住一个实例的入口，源码没有给出多租户数据隔离。绑定检查与监听失败均是可辨别的启动状态，不能把任意地址响应当作这个版本的代理已就绪。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:28-50](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/cordis.patch.yml#L28-L50)

补丁分别装配认证中心、密码提供方和代理。

<details>
<summary>查看原文（23行）</summary>

```text
- insert:
    - id: auth-center
      name: deepseek-harness-auth/center
      config:
        maxAttempts: !!js Number(process.env.DSH_AUTH_MAX_ATTEMPTS ?? 6)
        lockSeconds: !!js Number(process.env.DSH_AUTH_LOCK_SECONDS ?? 30)
        sessionTtlSeconds: !!js Number(process.env.DSH_AUTH_SESSION_TTL_SECONDS ?? 86400)
        captchaMode: !!js process.env.DSH_AUTH_CAPTCHA_MODE ?? 'off'
        captchaAfterFailures: !!js Number(process.env.DSH_AUTH_CAPTCHA_AFTER_FAILURES ?? 3)

    - id: auth-password
      name: deepseek-harness-auth/password
      config:
        stateDir: !!js process.env.DSH_AUTH_STATE_DIR

    - id: auth-proxy
      name: deepseek-harness-auth
      config:
        host: !!js process.env.DSH_AUTH_HOST ?? '0.0.0.0'
        port: !!js Number(process.env.DSH_AUTH_PORT ?? 3080)
        publicBaseUrl: !!js process.env.DSH_AUTH_PUBLIC_URL
        secureCookie: !!js process.env.DSH_AUTH_SECURE_COOKIE === 'true'
        trustedProxies: !!js (process.env.DSH_AUTH_TRUSTED_PROXIES ?? '').split(',').map(value => value.trim()).filter(Boolean)
```

</details>

**依据 2 · 源码核查**：[src/proxy.ts:323-337](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L323-L337)

代理 mount 检查内部 Web 仅监听本机地址并校验公用地址格式。

<details>
<summary>查看原文（15行）</summary>

```text
export async function apply(ctx: Context, config: Config): Promise<void> {
  if (ctx.webServer.host !== '127.0.0.1') {
    abortStartup(`the upstream Harness webserver must bind 127.0.0.1 but is on ${ctx.webServer.host}; a public upstream would bypass authentication`)
  }
  const trustedProxies = config.trustedProxies.map(normalizeIpRule)
  let publicBaseUrl: string | undefined
  if (config.publicBaseUrl !== undefined && config.publicBaseUrl !== '') {
    let parsed: URL
    try {
      parsed = new URL(config.publicBaseUrl)
    } catch {
      abortStartup(`publicBaseUrl is not a valid URL: ${config.publicBaseUrl}`)
    }
    if (parsed.protocol !== 'http:' && parsed.protocol !== 'https:') abortStartup(`publicBaseUrl must use http or https, received ${parsed.protocol}`)
    publicBaseUrl = parsed.href.replace(/\/$/, '')
```

</details>

**依据 3 · 源码核查**：[src/proxy.ts:552-577](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L552-L577)

监听冲突中止；停用时关闭监听、HTTP 连接和升级 socket。

<details>
<summary>查看原文（26行）</summary>

```text
  await new Promise<void>((resolve, reject) => {
    server.once('error', reject)
    server.listen(config.port, config.host, () => {
      server.off('error', reject)
      resolve()
    })
  }).catch((error: unknown) => {
    const address = `${config.host}:${String(config.port)}`
    // A held port is the common case by far: the profile is usually restarted
    // while an older `dsh web` still owns the public listener, and the old
    // process keeps answering, so the new one must not look like it started.
    const held = (error as { code?: unknown } | null)?.code === 'EADDRINUSE'
    abortStartup(held
      ? `cannot listen on ${address}: address already in use — stop the process holding it (an older \`dsh web\` is the usual cause) or set DSH_AUTH_PORT`
      : `cannot listen on ${address}: ${error instanceof Error ? error.message : String(error)}`)
  })
  const address = server.address()
  const port = typeof address === 'object' && address !== null ? address.port : config.port
  ctx.provide('authProxy', { host: config.host, port, ...(publicBaseUrl !== undefined && { publicBaseUrl }) })
  console.log(`dsh auth: ${publicBaseUrl ?? `http://127.0.0.1:${String(port)}`}`)
  ctx.effect(() => async () => {
    const closed = new Promise<void>(resolve => server.close(() => resolve()))
    server.closeAllConnections()
    for (const socket of upgradedSockets) socket.destroy()
    await closed
  }, 'auth-proxy: public listener')
```

</details>

#### 缺口

- 宿主和网络的实际绑定未验证
  **影响**：安全边界依赖于真实部署拓扑
  **进一步探讨**：隔离环境核对代理和宿主的侦听范围以及明确的拒绝与可用状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 登录、拒绝和会话更新怎样接成一条路径？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

密码提供方连接本机状态，未初始化时无法验证账号。中心按地址及用户维度跟踪尝试，按策略校验验证码与临时锁定，验证成功发行带到期时间和凭据版本的随机会话。下次 HTTP 请求按会话当前有效性和部署者授权的网络范围检查，页面导向登录，其他请求可拒绝。配置改变导致提供方版本变化后，旧会话不能通过下一次验证；本地账号生命周期与宿主应用数据独立。 管理权限也按两条路径处分。对支持白名单的提供方，有效账号会话与命中已授权 IP/CIDR 的访问者均可替换白名单，中心分别选择建立账号会话或作出网络放行决定的提供方。改密则必须有有效账号会话，并由本地密码提供方验证当前密码。已授权网络范围由此可以影响后续访问策略，应按安全设置管理边界纳入权限审阅。

#### 证据与依据

**依据 1 · 源码核查**：[src/password.ts:20-37](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/password.ts#L20-L37)

本地提供方从状态读取初始化及密码判断。

<details>
<summary>查看原文（18行）</summary>

```text
/** Auth Center required for provider registration. */
export const inject = ['authCenter']

/** Mount the built-in local username/password provider. */
export function apply(ctx: Context, config: Config): void {
  const store = new AuthStateStore(config.stateDir)
  const provider: AuthProvider = {
    id: 'password',
    initialized: async () => await store.read() !== undefined,
    revision: async () => (await store.read())?.revision ?? 0,
    bypasses: async (clientIp) => (await store.read())?.whitelist.some(rule => ipMatches(clientIp, rule)) ?? false,
    authenticate: async (credentials) => {
      const state = await store.read()
      if (state === undefined) return undefined
      const passwordMatches = await verifyPassword(state, credentials.password)
      if (credentials.username !== state.username || !passwordMatches) return undefined
      return { username: state.username, provider: 'password' }
    },
```

</details>

**依据 2 · 源码核查**：[src/center.ts:124-173](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/center.ts#L124-L173)

归并失败计数、检查验证码并发行会话。

<details>
<summary>查看原文（50行）</summary>

```text
  async login(request: LoginRequest): Promise<LoginResult> {
    this.prune()
    const provider = this.providers.get(request.provider)
    if (provider === undefined || !await provider.initialized()) return { status: 'uninitialized' }
    const key = this.failureKey(request.provider, request.clientIp, request.username)
    const ipKey = this.ipFailureKey(request.provider, request.clientIp)
    const now = Date.now()
    let failure = this.failures.get(key)
    let ipFailure = this.failures.get(ipKey)
    if (failure !== undefined && failure.lockedUntil !== 0 && failure.lockedUntil <= now) {
      this.failures.delete(key)
      failure = undefined
    }
    if (ipFailure !== undefined && ipFailure.lockedUntil !== 0 && ipFailure.lockedUntil <= now) {
      this.failures.delete(ipKey)
      ipFailure = undefined
    }
    const lockedUntil = Math.max(failure?.lockedUntil ?? 0, ipFailure?.lockedUntil ?? 0)
    if (lockedUntil > now) {
      return { status: 'locked', retryAfterSeconds: Math.max(1, Math.ceil((lockedUntil - now) / 1000)) }
    }
    const captchaMode = await this.providerCaptchaMode(provider)
    const captchaRequired = this.captchaRequired(request.provider, request.clientIp, request.username, captchaMode)
    if (captchaRequired && !this.consumeCaptcha(request.captchaId, request.captchaAnswer)) return { status: 'captcha-required' }
    const principal = await provider.authenticate({ username: request.username, password: request.password })
    if (principal === undefined) {
      const attempts = (failure?.attempts ?? 0) + 1
      const ipAttempts = (ipFailure?.attempts ?? 0) + 1
      const nextLockedUntil = Math.max(attempts, ipAttempts) >= this.config.maxAttempts ? now + this.config.lockSeconds * 1000 : 0
      this.failures.delete(key)
      this.failures.set(key, { attempts, lockedUntil: nextLockedUntil, touchedAt: now })
      this.failures.delete(ipKey)
      this.failures.set(ipKey, { attempts: ipAttempts, lockedUntil: nextLockedUntil, touchedAt: now })
      this.enforceBound(this.failures, MAX_TRACKED_FAILURES)
      return {
        status: 'invalid',
        captchaRequired: captchaMode === 'always'
          || (captchaMode === 'after-failures' && attempts >= this.config.captchaAfterFailures),
      }
    }
    this.failures.delete(key)
    this.failures.delete(ipKey)
    const token = randomBytes(32).toString('base64url')
    this.sessions.set(token, {
      principal,
      providerRevision: await provider.revision(),
      expiresAt: now + this.config.sessionTtlSeconds * 1000,
    })
    this.enforceBound(this.sessions, MAX_SESSIONS)
    return { status: 'ok', token }
```

</details>

**依据 3 · 源码核查**：[src/center.ts:176-192](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/center.ts#L176-L192)

会话校验到期时间与提供方版本，退出删除该浏览器会话。

<details>
<summary>查看原文（17行）</summary>

```text
  /** Resolve a valid session and revoke stale provider revisions. */
  async session(token: string | undefined): Promise<AuthPrincipal | undefined> {
    if (token === undefined) return undefined
    const session = this.sessions.get(token)
    if (session === undefined) return undefined
    const provider = this.providers.get(session.principal.provider)
    if (session.expiresAt <= Date.now() || provider === undefined || await provider.revision() !== session.providerRevision) {
      this.sessions.delete(token)
      return undefined
    }
    return session.principal
  }

  /** Revoke one browser session token. */
  logout(token: string | undefined): void {
    if (token !== undefined) this.sessions.delete(token)
  }
```

</details>

**依据 4 · 源码核查**：[src/proxy.ts:420-436](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L420-L436)

新 HTTP 请求需有效会话或已配置的授权网络范围，拒绝时区分页面与 API。

<details>
<summary>查看原文（17行）</summary>

```text
      const sessionToken = requestCookies.get(SESSION_COOKIE)
      if (req.method === 'POST' && url.pathname === '/auth/logout') {
        ctx.authCenter.logout(sessionToken)
        const clear = cookie(SESSION_COOKIE, '', { secure: config.secureCookie, maxAge: 0 })
        if (req.headers['x-dsh-auth-request'] === '1') writeJson(res, 204, undefined, { 'set-cookie': clear })
        else redirect(res, '/auth/login', { 'set-cookie': clear })
        return
      }
      const principal = await ctx.authCenter.session(sessionToken)
      const bypassed = await ctx.authCenter.bypasses(sourceIp)
      if (principal === undefined && !bypassed) {
        if (req.method === 'GET' && (req.headers.accept ?? '').includes('text/html')) redirect(res, '/auth/login')
        else {
          writeJson(res, 401, { error: 'authentication required' })
        }
        return
      }
```

</details>

**依据 5 · 源码核查**：[src/proxy.ts:473-482](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L473-L482)

白名单更新委托认证中心，成功时清除本次会话。

<details>
<summary>查看原文（10行）</summary>

```text
        try {
          const updated = await ctx.authCenter.replaceIpWhitelist(principal, sourceIp, body.rules as string[])
          if (updated === undefined) {
            writeJson(res, 409, { error: 'the active authentication provider does not expose an IP whitelist' })
            return
          }
          ctx.authCenter.logout(sessionToken)
          writeJson(res, 200, { whitelistProvider: updated.provider, whitelist: updated.rules }, {
            'set-cookie': cookie(SESSION_COOKIE, '', { secure: config.secureCookie, maxAge: 0 }),
          })
```

</details>

**依据 6 · 源码核查**：[src/center.ts:217-230](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/center.ts#L217-L230)

认证会话选用所属提供方；仅由网络放行时选用同意放行的提供方。

<details>
<summary>查看原文（14行）</summary>

```text
  /** Replace the whitelist through the provider that authorized this request. */
  async replaceIpWhitelist(principal: AuthPrincipal | undefined, clientIp: string, rules: string[]): Promise<{ provider: string; rules: string[] } | undefined> {
    if (principal !== undefined) {
      const provider = this.providers.get(principal.provider)
      const updated = await provider?.replaceIpWhitelist?.(rules, principal)
      return updated === undefined ? undefined : { provider: principal.provider, rules: updated }
    }
    for (const provider of this.providers.values()) {
      if (provider.replaceIpWhitelist !== undefined && await provider.bypasses(clientIp)) {
        const updated = await provider.replaceIpWhitelist(rules)
        if (updated !== undefined) return { provider: provider.id, rules: updated }
      }
    }
    return undefined
```

</details>

**依据 7 · 源码核查**：[src/proxy.ts:493-509](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L493-L509)

改密要求已有账号会话，处理旧密码不符和提供方不支持的结果。

<details>
<summary>查看原文（17行）</summary>

```text
        if (principal === undefined) {
          writeJson(res, 403, { error: 'password changes require an authenticated account session' })
          return
        }
        const body = await readJson(req)
        if (typeof body.currentPassword !== 'string' || typeof body.newPassword !== 'string' || body.newPassword.length === 0) {
          writeJson(res, 422, { error: 'currentPassword and a non-empty newPassword are required' })
          return
        }
        const result = await ctx.authCenter.changePassword(principal, body.currentPassword, body.newPassword)
        if (result === 'invalid-current') {
          writeJson(res, 403, { error: 'current password is invalid' })
          return
        }
        if (result === 'unsupported') {
          writeJson(res, 409, { error: 'this authentication provider does not support password changes' })
          return
```

</details>

**依据 8 · 源码核查**：[src/password.ts:38-46](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/password.ts#L38-L46)

本地密码提供方验证当前密码及账号身份后才替换。

```text
    changePassword: async (principal, currentPassword, newPassword) => {
      if (principal.provider !== 'password') return 'unsupported'
      const state = await store.read()
      if (state === undefined || principal.username !== state.username || !await verifyPassword(state, currentPassword)) {
        return 'invalid-current'
      }
      validatePassword(newPassword)
      await store.reset(state.username, newPassword)
      return 'ok'
```

#### 缺口

- 实际部署的账户角色、代理来源和受信网段未核查
  **影响**：不能从登录可用推断已授权网段仅具有界面访问权限
  **进一步探讨**：在自有隔离实例核对普通访问、白名单修改和改密的授权差异

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 登出与停用对已有连接是否具有相同作用？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

显式退出会使后续会话查询失效并让浏览器清理会话状态。WebSocket 在升级时检查会话，只在该入口看到授权判定；跟踪已升级连接的关闭动作出现在代理停用。这支持新 HTTP 和新升级重新判定，不能据此保证已打开的长连接在退出或改密后立即断开。传输层加密亦由部署提供。操作人员要将浏览器退出、应用内会话和后端进程停用分开检查。

#### 证据与依据

**依据 1 · 源码核查**：[src/center.ts:176-192](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/center.ts#L176-L192)

会话校验到期时间与提供方版本，退出删除该浏览器会话。

<details>
<summary>查看原文（17行）</summary>

```text
  /** Resolve a valid session and revoke stale provider revisions. */
  async session(token: string | undefined): Promise<AuthPrincipal | undefined> {
    if (token === undefined) return undefined
    const session = this.sessions.get(token)
    if (session === undefined) return undefined
    const provider = this.providers.get(session.principal.provider)
    if (session.expiresAt <= Date.now() || provider === undefined || await provider.revision() !== session.providerRevision) {
      this.sessions.delete(token)
      return undefined
    }
    return session.principal
  }

  /** Revoke one browser session token. */
  logout(token: string | undefined): void {
    if (token !== undefined) this.sessions.delete(token)
  }
```

</details>

**依据 2 · 源码核查**：[src/proxy.ts:420-436](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L420-L436)

新 HTTP 请求需有效会话或已配置的授权网络范围，拒绝时区分页面与 API。

<details>
<summary>查看原文（17行）</summary>

```text
      const sessionToken = requestCookies.get(SESSION_COOKIE)
      if (req.method === 'POST' && url.pathname === '/auth/logout') {
        ctx.authCenter.logout(sessionToken)
        const clear = cookie(SESSION_COOKIE, '', { secure: config.secureCookie, maxAge: 0 })
        if (req.headers['x-dsh-auth-request'] === '1') writeJson(res, 204, undefined, { 'set-cookie': clear })
        else redirect(res, '/auth/login', { 'set-cookie': clear })
        return
      }
      const principal = await ctx.authCenter.session(sessionToken)
      const bypassed = await ctx.authCenter.bypasses(sourceIp)
      if (principal === undefined && !bypassed) {
        if (req.method === 'GET' && (req.headers.accept ?? '').includes('text/html')) redirect(res, '/auth/login')
        else {
          writeJson(res, 401, { error: 'authentication required' })
        }
        return
      }
```

</details>

**依据 3 · 源码核查**：[src/proxy.ts:528-543](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L528-L543)

WebSocket 在升级握手时检查会话并跟踪连接生命。

<details>
<summary>查看原文（16行）</summary>

```text
  const upgradedSockets = new Set<Duplex>()

  server.on('upgrade', (req, socket, head) => {
    upgradedSockets.add(socket)
    socket.once('close', () => upgradedSockets.delete(socket))
    socket.on('error', () => socket.destroy())
    void (async () => {
      const sourceIp = clientIp(req, trustedProxies)
      const token = cookies(req).get(SESSION_COOKIE)
      if (!await ctx.authCenter.bypasses(sourceIp) && await ctx.authCenter.session(token) === undefined) {
        rejectUpgrade(socket)
        return
      }
      proxyUpgrade(req, socket, head, ctx.webServer.port, sourceIp, upgradedSockets)
    })().catch(() => rejectUpgrade(socket, 400, 'Bad Request'))
  })
```

</details>

**依据 4 · 源码核查**：[src/proxy.ts:552-577](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L552-L577)

监听冲突中止；停用时关闭监听、HTTP 连接和升级 socket。

<details>
<summary>查看原文（26行）</summary>

```text
  await new Promise<void>((resolve, reject) => {
    server.once('error', reject)
    server.listen(config.port, config.host, () => {
      server.off('error', reject)
      resolve()
    })
  }).catch((error: unknown) => {
    const address = `${config.host}:${String(config.port)}`
    // A held port is the common case by far: the profile is usually restarted
    // while an older `dsh web` still owns the public listener, and the old
    // process keeps answering, so the new one must not look like it started.
    const held = (error as { code?: unknown } | null)?.code === 'EADDRINUSE'
    abortStartup(held
      ? `cannot listen on ${address}: address already in use — stop the process holding it (an older \`dsh web\` is the usual cause) or set DSH_AUTH_PORT`
      : `cannot listen on ${address}: ${error instanceof Error ? error.message : String(error)}`)
  })
  const address = server.address()
  const port = typeof address === 'object' && address !== null ? address.port : config.port
  ctx.provide('authProxy', { host: config.host, port, ...(publicBaseUrl !== undefined && { publicBaseUrl }) })
  console.log(`dsh auth: ${publicBaseUrl ?? `http://127.0.0.1:${String(port)}`}`)
  ctx.effect(() => async () => {
    const closed = new Promise<void>(resolve => server.close(() => resolve()))
    server.closeAllConnections()
    for (const socket of upgradedSockets) socket.destroy()
    await closed
  }, 'auth-proxy: public listener')
```

</details>

**依据 5 · 作者声明**：[README.md:21-27](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/README.md#L21-L27)

作者说明会话、退出及 TLS 的配置责任。

```text
- 浏览器仅持有 HttpOnly、SameSite=Strict 的随机会话 token；账号、密码或白名单修改会撤销旧会话。
- Web 客户端在侧边栏底部提供退出登录，在设置中提供“账号与安全”页面；账号会话和白名单放行的访问者都可以管理 IP/CIDR 白名单，修改密码仍必须先验证当前密码。
- “账号与安全”页面可以把验证码设为关闭、登录失败后开启或每次登录开启；Web 保存的策略会持久化并覆盖 `DSH_AUTH_CAPTCHA_MODE` 默认值。
- 登录页会读取同一浏览器最近一次已认证 Harness 页面保存的安全主题快照，复用 `--dsw-*` 配色和页面背景。新浏览器首次访问尚无快照时使用随系统明暗变化的 Harness 风格默认主题。
- 公网浏览器明确确认过 Harness 的同一版“内测声明”后，客户端会按完整声明文案在同源 `localStorage` 中记住确认；刷新或重新登录不再重复打扰，声明文案变化时仍会重新展示。
- 代理只接受 loopback Harness 上游，并把通过认证的上游 Host 与 Origin 改写为 loopback authority，使 Harness 的本机敏感 RPC 在认证后可用。
- HTTP 与 HTTPS 都可以使用。插件不会强制 TLS；`secureCookie` 由部署者选择。
```

#### 缺口

- 预存连接退出后是否有效以及反代的真实配置未验证
  **影响**：不能据此承诺即刻强制断连
  **进一步探讨**：在自有隔离部署固定一个测试浏览器比较退出前后新请求和旧连接状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 哪些条件满足后才值得替代现有认证层？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

需要为单一自管实例补本地账号体验的管理员可先观察，保持现有访问控制直到替换边界均已验证。首次须在私有环境建立账号、TLS 和受信代理配置，持续要管理凭据、锁定及升级，失败要恢复原访问路径并核对是否还暴露内部监听。默认密码政策交给拥有者，不能据此主张企业审计或分角色授权。待验证方案是让管理员能在更新前看到监听和会话边界检查结果，若它未能更快识别错误或让已有安全设置更难维护，就保留独立网关。 准备部署时还要确认所有授权 IP/CIDR 范围都适合影响安全设置。固定实现允许该范围内的访问者管理白名单，改密另需账号会话并验证当前密码。若现有流程要求仅管理员变更白名单，该产品在现有配置下不满足这一隔离条件，应保留外部认证层。

#### 证据与依据

**依据 1 · 源码核查**：[src/proxy.ts:323-337](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L323-L337)

代理 mount 检查内部 Web 仅监听本机地址并校验公用地址格式。

<details>
<summary>查看原文（15行）</summary>

```text
export async function apply(ctx: Context, config: Config): Promise<void> {
  if (ctx.webServer.host !== '127.0.0.1') {
    abortStartup(`the upstream Harness webserver must bind 127.0.0.1 but is on ${ctx.webServer.host}; a public upstream would bypass authentication`)
  }
  const trustedProxies = config.trustedProxies.map(normalizeIpRule)
  let publicBaseUrl: string | undefined
  if (config.publicBaseUrl !== undefined && config.publicBaseUrl !== '') {
    let parsed: URL
    try {
      parsed = new URL(config.publicBaseUrl)
    } catch {
      abortStartup(`publicBaseUrl is not a valid URL: ${config.publicBaseUrl}`)
    }
    if (parsed.protocol !== 'http:' && parsed.protocol !== 'https:') abortStartup(`publicBaseUrl must use http or https, received ${parsed.protocol}`)
    publicBaseUrl = parsed.href.replace(/\/$/, '')
```

</details>

**依据 2 · 源码核查**：[src/proxy.ts:552-577](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L552-L577)

监听冲突中止；停用时关闭监听、HTTP 连接和升级 socket。

<details>
<summary>查看原文（26行）</summary>

```text
  await new Promise<void>((resolve, reject) => {
    server.once('error', reject)
    server.listen(config.port, config.host, () => {
      server.off('error', reject)
      resolve()
    })
  }).catch((error: unknown) => {
    const address = `${config.host}:${String(config.port)}`
    // A held port is the common case by far: the profile is usually restarted
    // while an older `dsh web` still owns the public listener, and the old
    // process keeps answering, so the new one must not look like it started.
    const held = (error as { code?: unknown } | null)?.code === 'EADDRINUSE'
    abortStartup(held
      ? `cannot listen on ${address}: address already in use — stop the process holding it (an older \`dsh web\` is the usual cause) or set DSH_AUTH_PORT`
      : `cannot listen on ${address}: ${error instanceof Error ? error.message : String(error)}`)
  })
  const address = server.address()
  const port = typeof address === 'object' && address !== null ? address.port : config.port
  ctx.provide('authProxy', { host: config.host, port, ...(publicBaseUrl !== undefined && { publicBaseUrl }) })
  console.log(`dsh auth: ${publicBaseUrl ?? `http://127.0.0.1:${String(port)}`}`)
  ctx.effect(() => async () => {
    const closed = new Promise<void>(resolve => server.close(() => resolve()))
    server.closeAllConnections()
    for (const socket of upgradedSockets) socket.destroy()
    await closed
  }, 'auth-proxy: public listener')
```

</details>

**依据 3 · 作者声明**：[README.md:14-23](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/README.md#L14-L23)

作者说明密码政策和账户维护边界。

<details>
<summary>查看原文（10行）</summary>

```text
- 未初始化账号时公共代理保持 fail-closed，不生成默认账号或随机密码。
- 密码由本机拥有者手动设置；除了不能为空，不强制长度、复杂度或必须排除用户名。
- 默认白名单为空，因此本机和远程地址都必须登录；可用 CLI 添加 IP 或 CIDR。
- 认证 Bundle 固定使用 Harness 的应用内 `browse` 目录选择器，远程浏览器选择服务器工作区时不会在宿主桌面弹出 Zenity/KDialog。未安装本 Bundle 的 DSH profile 仍使用 Harness 原有的自动选择策略。
- 密码使用 Node.js `scrypt` 保存，状态目录权限为 `0700`，状态文件为 `0600`。
- 默认连续失败 6 次锁定 30 秒，同时按“IP + 用户名”和全局 IP 计数。
- 支持关闭验证码、始终验证、失败后验证；验证码短期有效且只能使用一次。
- 浏览器仅持有 HttpOnly、SameSite=Strict 的随机会话 token；账号、密码或白名单修改会撤销旧会话。
- Web 客户端在侧边栏底部提供退出登录，在设置中提供“账号与安全”页面；账号会话和白名单放行的访问者都可以管理 IP/CIDR 白名单，修改密码仍必须先验证当前密码。
- “账号与安全”页面可以把验证码设为关闭、登录失败后开启或每次登录开启；Web 保存的策略会持久化并覆盖 `DSH_AUTH_CAPTCHA_MODE` 默认值。
```

</details>

**依据 4 · 源码核查**：[src/proxy.ts:473-482](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L473-L482)

白名单更新委托认证中心，成功时清除本次会话。

<details>
<summary>查看原文（10行）</summary>

```text
        try {
          const updated = await ctx.authCenter.replaceIpWhitelist(principal, sourceIp, body.rules as string[])
          if (updated === undefined) {
            writeJson(res, 409, { error: 'the active authentication provider does not expose an IP whitelist' })
            return
          }
          ctx.authCenter.logout(sessionToken)
          writeJson(res, 200, { whitelistProvider: updated.provider, whitelist: updated.rules }, {
            'set-cookie': cookie(SESSION_COOKIE, '', { secure: config.secureCookie, maxAge: 0 }),
          })
```

</details>

**依据 5 · 源码核查**：[src/center.ts:217-230](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/center.ts#L217-L230)

认证会话选用所属提供方；仅由网络放行时选用同意放行的提供方。

<details>
<summary>查看原文（14行）</summary>

```text
  /** Replace the whitelist through the provider that authorized this request. */
  async replaceIpWhitelist(principal: AuthPrincipal | undefined, clientIp: string, rules: string[]): Promise<{ provider: string; rules: string[] } | undefined> {
    if (principal !== undefined) {
      const provider = this.providers.get(principal.provider)
      const updated = await provider?.replaceIpWhitelist?.(rules, principal)
      return updated === undefined ? undefined : { provider: principal.provider, rules: updated }
    }
    for (const provider of this.providers.values()) {
      if (provider.replaceIpWhitelist !== undefined && await provider.bypasses(clientIp)) {
        const updated = await provider.replaceIpWhitelist(rules)
        if (updated !== undefined) return { provider: provider.id, rules: updated }
      }
    }
    return undefined
```

</details>

**依据 6 · 源码核查**：[src/proxy.ts:493-509](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/proxy.ts#L493-L509)

改密要求已有账号会话，处理旧密码不符和提供方不支持的结果。

<details>
<summary>查看原文（17行）</summary>

```text
        if (principal === undefined) {
          writeJson(res, 403, { error: 'password changes require an authenticated account session' })
          return
        }
        const body = await readJson(req)
        if (typeof body.currentPassword !== 'string' || typeof body.newPassword !== 'string' || body.newPassword.length === 0) {
          writeJson(res, 422, { error: 'currentPassword and a non-empty newPassword are required' })
          return
        }
        const result = await ctx.authCenter.changePassword(principal, body.currentPassword, body.newPassword)
        if (result === 'invalid-current') {
          writeJson(res, 403, { error: 'current password is invalid' })
          return
        }
        if (result === 'unsupported') {
          writeJson(res, 409, { error: 'this authentication provider does not support password changes' })
          return
```

</details>

**依据 7 · 源码核查**：[src/password.ts:38-46](https://github.com/taichuy/deepseek-harness-auth/blob/ac44b1081de6603dbfb6628a9df61f798d9e644d/src/password.ts#L38-L46)

本地密码提供方验证当前密码及账号身份后才替换。

```text
    changePassword: async (principal, currentPassword, newPassword) => {
      if (principal.provider !== 'password') return 'unsupported'
      const state = await store.read()
      if (state === undefined || principal.username !== state.username || !await verifyPassword(state, currentPassword)) {
        return 'invalid-current'
      }
      validatePassword(newPassword)
      await store.reset(state.username, newPassword)
      return 'ok'
```

#### 缺口

- 真实维护工时、网络和长连接回收未知
  **影响**：源码说明能力边界但不足以直接替换线上网关
  **进一步探讨**：在自有测试环境核对授权网段的管理范围、改密条件、拒绝、撤销和停用监听

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

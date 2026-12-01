# dsh-login

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[5bd294f](https://github.com/islibaodong/dsh-login/tree/5bd294f13497ea7098d49862c8912654f3f1502a)

<!-- BEGIN META -->
[![GitHub ★ 34](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=34&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/islibaodong/dsh-login) [![npm 30d 4,977](https://img.shields.io/static/v1?label=npm+30d&message=4%2C977&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@islibaodong/dsh-login) [![最新发布 2026-11-23](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-23&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@islibaodong/dsh-login)
<!-- END META -->

> **功能**：为 DeepSeek Harness Web 提供多用户登录、账户管理与按角色控制的界面和会话访问。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 把可撤销的用户身份、宿主连接和会话可见性接入同一 Web 目标，支持跨会话关注归属。

> **主要限制**：[Q02](#research-q02) 依赖接线管理会话归属，并无独立系统身份和宿主级资源隔离证明。[Q03](#research-q03) 不能据源码承诺公开多租户部署。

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
  - [Q01 · 可信团队共同访问一个 DSH Web 宿主时，登录和撤销如何走正常流程？](#detail-section-11)
  - [Q02 · 网页、宿主桥与会话所有权是怎样配合的？](#detail-section-12)
  - [Q03 · 选择这种同宿主访问控制时，最低验证和退出成本是什么？](#detail-section-13)
  - [Q04 · 用统一的角色验收和配置绑定能否减少宿主升级导致的权限判定漂移？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：想让少数可信成员各自使用同一私有 DSH Web 的自托管团队。

网关统一登录仅限制入口，独立的宿主实例还会隔离进程及配置。插件增加同一宿主内的用户归属，保障范围随受支持入口变化。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 独立账户 | 为团队成员分配角色 | 依宿主凭据服务 |
| 会话与撤销 | 登录、登出和账户变更 | 适用路径依实际接线 |
| 会话归属 | 收窄支持的会话结果 | 需特定版本核验 |

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 兼容的 DSH Web、凭据和连接服务 | 是 | 登录、持久化和宿主授权 | 回原宿主配置 |
| 隔离测试环境及有效管理员 | 试验需要 | 验证角色与退出 | 不进入日用部署 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 上线前 | 操作者备份并固定宿主与 profile | 保留独立环境 |
| 验证 | 两个授权账号检查登录、会话归属、退出 | 出现未知时回滚 |
| 退出 | 恢复原 profile 和撤销测试会话 | 复查正式入口与账号状态 |

| 阶段 | 现金与资源成本 | 人工投入 | 已知与未知 |
| --- | --- | --- | --- |
| 初用 | 测试宿主资源未知 | 核兼容、账号与网络 | 未实测 |
| 持续 | 备份及宿主资源未知 | 角色、升级、退出检查 | 升级维护频次未知 |
| 退出 | 恢复原配置 | 确认撤销与原网关 | 跨版本恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 多账号 | 验证、角色、撤销 | 所有连接及竞态 |
| 会话归属 | 受支持路径过滤 | 外围插件与运行资源隔离 |

> **思考**：[Q02](#research-q02) 依赖接线管理会话归属，并无独立系统身份和宿主级资源隔离证明。[Q03](#research-q03) 不能据源码承诺公开多租户部署。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 把可撤销的用户身份、宿主连接和会话可见性接入同一 Web 目标，支持跨会话关注归属。

Web 生命周期接到宿主事件，用户会话和宿主 Peer 单独关联。仍需按具体版本验证角色和退出。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 依赖接线管理会话归属，并无独立系统身份和宿主级资源隔离证明。[Q03](#research-q03) 不能据源码承诺公开多租户部署。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 仅用私有隔离配置观察并核对常规角色动作。无法证明入口与版本匹配时保持原部署。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持账户认证、正常角色和会话归属的接线。部署验收和长期隔离未实证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/users.ts、src/login-api.ts、src/session.ts、src/admin-api.ts、src/index.ts、src/web-auth.ts、src/dispatch-guard.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码级核查正常授权、会话撤销和归属边界。未执行联网、角色或实际宿主验证。
- 下一步：在私有测试机固定版本，分别观测普通用户、管理员的授权正常流程，再检查退出与配置恢复。

**分析版本**

- **仓库**：[islibaodong/dsh-login](https://github.com/islibaodong/dsh-login)
- **版本号**：0.3.21（[固定提交 5bd294f](https://github.com/islibaodong/dsh-login/tree/5bd294f13497ea7098d49862c8912654f3f1502a)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 将宿主版本、角色和实际允许行为绑定为验收资料，测试升级后配置变更是否导致权限判断变化。

在私有测试机固定版本，分别观测普通用户、管理员的授权正常流程，再检查退出与配置恢复。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 43 | 12057 | — | — | 126169 |
| .mjs | source | 4 | 180 | 130 | 36 | — |
| .ts | source | 30 | 5940 | 3520 | 2111 | — |
| .js | source | 1 | 969 | 828 | 94 | — |
| .ts | test | 26 | 5260 | 4329 | 495 | — |
| .mjs | test | 2 | 193 | 160 | 21 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/islibaodong/dsh-login/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/islibaodong/dsh-login/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/islibaodong/dsh-login/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断同一自托管 DSH Web 的可信团队能否为访问和会话归属增加可核对边界，核查正常登录、管理、授权和恢复。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 可信团队共同访问一个 DSH Web 宿主时，登录和撤销如何走正常流程？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

宿主操作者可以为团队成员创建各自的账号，区别于共同使用宿主入口凭据。宿主凭据服务保存带盐密码散列；正常登录通过验证后生成时限会话 Cookie。会话按令牌和到期时间读取，退出可以撤销，管理员改密码或停用账号另有批量撤销。首次设置只在空账号库开放并创建管理员，部署验收应确认已初始化且可恢复管理员。合格结果是两名受控用户各有有效身份，撤销后观察不到受保护内容。尚不能据源码保证拥堵或重启后所有连接同步失效。

#### 证据与依据

**依据 1 · 源码核查**：[src/users.ts:19-25](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/users.ts#L19-L25)

带盐哈希及比较。

```text
function hashPassword(password: string, saltHex: string): string {
  return scryptSync(password, Buffer.from(saltHex, 'hex'), KEY_LEN).toString('hex')
}

function constantTimeEqualHex(a: string, b: string): boolean {
  if (a.length !== b.length) return false
  return timingSafeEqual(Buffer.from(a, 'hex'), Buffer.from(b, 'hex'))
```

**依据 2 · 源码核查**：[src/users.ts:49-71](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/users.ts#L49-L71)

主机凭据服务持久化与停用账号验证。

<details>
<summary>查看原文（23行）</summary>

```text
  async create(username: string, password: string, isAdmin: boolean): Promise<UserRecord> {
    if (!USERNAME_PATTERN.test(username)) throw new Error('invalid username')
    if (password.length === 0) throw new Error('password must not be empty')
    const records = await this.list()
    if (records.some(u => u.username === username)) throw new Error(`user "${username}" already exists`)
    const salt = randomBytes(16).toString('hex')
    const record: UserRecord = {
      username, salt, hash: hashPassword(password, salt),
      isAdmin: records.length === 0 ? true : isAdmin,
      createdAt: Date.now(),
    }
    await this.credentials.set(this.ref, JSON.stringify([...records, record]))
    return record
  }

  async verify(username: string, password: string): Promise<UserRecord | undefined> {
    const record = (await this.list()).find(u => u.username === username)
    if (record === undefined) return undefined
    // Disabled accounts fail closed with the same generic miss as unknown
    // users — no signal that the account exists.
    if (record.disabled === true) return undefined
    return constantTimeEqualHex(hashPassword(password, record.salt), record.hash) ? record : undefined
  }
```

</details>

**依据 3 · 源码核查**：[src/login-api.ts:61-83](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/login-api.ts#L61-L83)

验证成功后生成会话凭证。

<details>
<summary>查看原文（23行）</summary>

```text
export function createLoginHandler(deps: LoginDeps): WebRoute['handler'] {
  return async (req: IncomingMessage, res: ServerResponse) => {
    const creds = await parseCredentials(req)
    if (creds === null) {
      sendJson(res, 400, { error: 'bad request' })
      return
    }
    if (await deps.users.isEmpty()) {
      sendJson(res, 500, { error: 'no users configured' })
      return
    }
    const record = await deps.users.verify(creds.username, creds.password)
    if (record === undefined) {
      sendJson(res, 401, { error: 'invalid credentials' })
      return
    }
    // Best-effort audit stamp (shown in 设置-用户管理): never fail a
    // verified login over it.
    await deps.users.touchLastLogin(record.username).catch(() => {})
    const session = deps.store.create(record.username, record.isAdmin)
    if (deps.autoTrust === true && deps.hosts !== undefined) learnRequestHost(req, deps.hosts)
    res.setHeader('Set-Cookie', buildCookieHeader(session.token, deps.sessionTtl))
    sendJson(res, 200, { ok: true })
```

</details>

**依据 4 · 源码核查**：[src/session.ts:42-83](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/session.ts#L42-L83)

随机会话、过期和撤销。

<details>
<summary>查看原文（42行）</summary>

```text
  /** Generate a 32-byte random token for `user` with its admin flag. */
  create(user: string, isAdmin: boolean): Session {
    const token = randomBytes(32).toString('hex')
    const createdAt = Date.now()
    const session: Session = { token, user, isAdmin, createdAt, expiresAt: createdAt + this.ttlSeconds * 1000 }
    this.store.set(token, session)
    this.scheduleSave()
    return session
  }

  /** Return the live session for a token, or undefined. */
  verify(token: string): Session | undefined {
    if (token.length === 0) return undefined
    const session = this.store.get(token)
    if (session === undefined) return undefined
    if (Date.now() > session.expiresAt) {
      this.store.delete(token)
      this.scheduleSave()
      return undefined
    }
    return session
  }

  /** Remove a session. Revoking an unknown token is a no-op. */
  revoke(token: string): void {
    if (this.store.delete(token)) this.scheduleSave()
  }

  /**
   * Revoke every live session belonging to `user` (user removal or password
   * change). Returns the number of sessions removed.
   */
  revokeAllFor(user: string): number {
    let removed = 0
    for (const [token, session] of this.store) {
      if (session.user === user) {
        this.store.delete(token)
        removed++
      }
    }
    if (removed > 0) this.scheduleSave()
    return removed
```

</details>

**依据 5 · 源码核查**：[src/admin-api.ts:145-155](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/admin-api.ts#L145-L155)

管理操作后撤销对应会话。

<details>
<summary>查看原文（11行）</summary>

```text
    try {
      await deps.users.setPassword(username, password)
    } catch (err) {
      const message = err instanceof Error ? err.message : ''
      if (message.includes('unknown user')) return sendJson(res, 404, { error: 'unknown user' })
      return sendJson(res, 400, { error: 'bad request' })
    }
    // A password change must force re-login with the new password: revoke
    // the user's live cookie sessions so old cookies stop working.
    deps.store.revokeAllFor(username)
    return sendJson(res, 200, { ok: true })
```

</details>

#### 缺口

- 未测有效上游连接在账号变动后多快失效。
  **影响**：不能依赖一次浏览器退出推断全部访问已结束。
  **进一步探讨**：在隔离宿主用两个已授权临时用户核对常规退出及重启。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 网页、宿主桥与会话所有权是怎样配合的？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

插件通过 Web fallback 和根请求钩子接管所需页面，再在宿主连接认证作用域用已核验会话创建带用户标识的 Peer。该 Peer 的宿主身份与插件内部普通成员角色由不同层表达，实际权限依赖插件继续对桥和资源归属施加检查。会话和工作区的可见性过滤适用于该接线管理的结果；并不等价于每人拥有独立宿主进程、执行用户、文件系统或凭据沙箱，也不证明其他插件路由都使用相同权限判断。相比只加登录提示，已识别的优势是把身份与所支持的 API 及会话结果相连，边界则随宿主版本和安装组合变化。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:252-278](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/index.ts#L252-L278)

页面生命周期和连接认证注册。

<details>
<summary>查看原文（27行）</summary>

```text
  ctx.effect(
    () => registerGatewayFallback(ctx.webServer as unknown as FallbackHost, gatewayHandler, store, identity),
    'dsh-login: gateway fallback',
  )

  // DSH 0.2.3-alpha.2 keeps the core exact `/` route added in alpha.1
  // (remote-connection's browser pairing page) in front of the fallback seat,
  // so a named route — not the wall — owns the bare root. `webserver/request`
  // is a waterfall emitted before named-route dispatch, which lets the same
  // gateway handler answer `/` (login wall or rendered index) while every
  // other path keeps its existing route/fallback handling.
  ctx.effect(
    () => ctx.on('webserver/request', createRootRouteListener(gatewayHandler)),
    'dsh-login: root route hook',
  )

  // The alpha.1 connection seam: /api carriers admit through
  // `connection.authentication`, so dsh-login registers a provider that maps
  // a live dsh_session cookie to its own tagged owner Peer. Registered lazily
  // (the connection service may load after this plugin). On rc.5 connections
  // there is no `authentication` registry and this is a no-op; the admit
  // shadow below keeps covering that line.
  ctx.inject(['connection', 'connection.authentication'], (fork) => {
    fork.effect(
      () => identity.register(fork.connection as unknown as ConnectionLike),
      'dsh-login: connection authentication provider',
    )
```

</details>

**依据 2 · 源码核查**：[src/web-auth.ts:140-171](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/web-auth.ts#L140-L171)

已核验会话得到带标识的宿主身份。

<details>
<summary>查看原文（32行）</summary>

```text
  function peerForSession(token: string, user: PeerUser): PeerScopeLike | undefined {
    const existing = peers.get(token)
    if (existing !== undefined) return existing
    const service = connection()
    if (typeof service?.createPeer !== 'function') return undefined
    if (peers.size >= PEER_CACHE_LIMIT) {
      const oldest = peers.keys().next()
      if (!oldest.done) {
        const evicted = peers.get(oldest.value)
        peers.delete(oldest.value)
        if (evicted !== undefined) void evicted.dispose().catch(() => {})
      }
    }
    const peer = service.createPeer({ principal: { kind: 'owner' } })
    tagPeer(peer, user)
    peers.set(token, peer)
    return peer
  }

  function authenticate(headers: HeaderSource | undefined): PeerScopeLike | undefined {
    const session = sessionFromHeaders(headers, store)
    if (session === undefined) return undefined
    return peerForSession(session.token, session.user)
  }

  function register(service: ConnectionLike): () => void {
    const authentication = service.authentication
    if (authentication === undefined) return () => {}
    const off = authentication.register({ authenticate: (request) => authenticate(request.headers) })
    return () => {
      void off().catch(() => {})
    }
```

</details>

**依据 3 · 源码核查**：[src/dispatch-guard.ts:423-450](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/dispatch-guard.ts#L423-L450)

普通用户工作区可见项和会话列表按归属收窄。

<details>
<summary>查看原文（28行）</summary>

```text
  const ownsWorkspace = (item: Record<string, unknown>, owned: ReadonlySet<string>): boolean => {
    const workspaceId = item.workspaceId
    if (typeof workspaceId !== 'string' || workspaceId === '') return false
    if (deps.ownership.lookup(workspaceId) === user.username) return true
    for (const sessionId of stringList(item.sessionIds)) {
      if (owned.has(sessionId)) return true
    }
    return false
  }

  const narrowItem = (item: Record<string, unknown>, owned: ReadonlySet<string>): Record<string, unknown> => ({
    ...item,
    sessionIds: stringList(item.sessionIds).filter(sessionId => owned.has(sessionId)),
  })

  const filteredBaseline = (owned: ReadonlySet<string>): WorkspaceFollowFrameLike => {
    const ids = order.length > 0 ? order : [...model.keys()]
    const items: Record<string, unknown>[] = []
    for (const id of ids) {
      const item = model.get(id)
      if (item !== undefined && ownsWorkspace(item, owned)) items.push(narrowItem(item, owned))
    }
    return {
      type: 'replace',
      value: {
        items,
        archivedSessionIds: archived.filter(sessionId => owned.has(sessionId)),
        pinnedSessionIds: pinned.filter(sessionId => owned.has(sessionId)),
```

</details>

**依据 4 · 源码核查**：[src/index.ts:281-305](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/index.ts#L281-L305)

桥作为独立配置与宿主连接观察。

<details>
<summary>查看原文（25行）</summary>

```text
  // DSH ≥ 0.1.6-alpha.2: the native connection row fires `connection/request`
  // on its shared /api route before bridging. dsh-login registers a wall
  // (default on, config.apiBridgeAuth) so /api requires a live dsh-login
  // session — logout/expiry actually revokes the bridge even though the
  // process-wide browser-auth cookie persists. `global: true` keeps the
  // listener firing regardless of any context filter at the emit site; on
  // DSH < 0.1.6-alpha.2 the event never fires and this is a harmless no-op.
  if (config.apiBridgeAuth) {
    // Diagnostics for a stale allow-list: a denial of a method this build does
    // not know about means upstream renamed something (the issue #4 failure
    // mode). Warn once per method so a rename is visible in the host log
    // instead of only in the user's browser console.
    const reported = new Set<string>()
    const reportUnknownMethod = (method: string, username: string): void => {
      if (reported.has(method)) return
      reported.add(method)
      const message = `dsh-login: /api/${method} was denied for '${username}' but is not part of the DSH ${WIRE_SURFACE_DSH_VERSION} wire surface this build knows — upstream may have renamed it; refresh src/api-filter.ts (node scripts/dump-wire-surface.mjs)`
      const logger = (ctx as unknown as { logger?: { warn?: (msg: string) => void } }).logger
      if (typeof logger?.warn === 'function') logger.warn(message)
      else console.warn(message)
    }
    // Owned-set resolution for response filtering: best-effort probe over the
    // sidecar closure plus the caller's live session list. A failed probe
    // degrades to sidecar-only filtering (or none when the sidecar is empty).
    const ownedProvider = (username: string) => probeOwnedSessionIds(username, ownership, createHostSessionSource(ctx))
```

</details>

#### 缺口

- 未独立核对所有接口、实时路由、第三方插件和宿主版本。
  **影响**：缺证范围不能作为多租户安全承诺。
  **进一步探讨**：用批准的私有部署对照两个账号和管理员的正常可见性与允许操作。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 选择这种同宿主访问控制时，最低验证和退出成本是什么？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

操作者需要相容的 DSH Web、凭据服务和可恢复的独占测试 profile，安装会改变前端入口的归属。先在私有环境初始化管理员，仅为测试账号配置最少权限；核对浏览器登录、页面访问、会话归属和注销，该验证不能用作者兼容说明替代。保留凭据存储和 profile 备份，退出时撤销测试账号与会话并恢复原宿主前端配置。首次涉及部署和正常权限验收，持续需跟踪宿主换代、代理和账户生命周期；现有代码无法给现金、性能或维护时数。用于彼此不信任的组织前，独立宿主仍是不同级别的运行隔离。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:24-48](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/package.json#L24-L48)

Node 与宿主依赖范围声明。

<details>
<summary>查看原文（25行）</summary>

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0"
  },
  "license": "MIT",
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-locale"
      ],
      "platform": "web",
      "immediately": true
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.1-rc.1 || ~4.0.5-alpha.1 || ~4.0.6-alpha.1 || ~4.1.0 || ~4.2.0-alpha.1 || ~4.2.0-alpha.2",
    "@deepseek-ai/dsh-client-connection": ">=0.1.5-alpha.1 <0.2.0-0 || >=0.1.6-alpha.1 <0.2.0-0 || >=0.1.7-alpha.2 <0.2.0-0 || >=0.2.0-rc.2 <0.3.0-0 || >=0.2.1-alpha.1 <0.3.0-0 || >=0.2.2-alpha.2 <0.3.0-0 || >=0.2.3-alpha.1 <0.3.0-0",
    "@deepseek-ai/dsh-credentials": ">=0.1.5-alpha.1 <0.2.0-0 || >=0.1.6-alpha.1 <0.2.0-0 || >=0.1.7-alpha.2 <0.2.0-0 || >=0.2.0-rc.2 <0.3.0-0 || >=0.2.1-alpha.1 <0.3.0-0 || >=0.2.2-alpha.2 <0.3.0-0 || >=0.2.3-alpha.1 <0.3.0-0",
    "@deepseek-ai/dsh-host-frontend-static": ">=0.1.5-alpha.1 <0.2.0-0 || >=0.1.6-alpha.1 <0.2.0-0 || >=0.1.7-alpha.2 <0.2.0-0 || >=0.2.0-rc.2 <0.3.0-0 || >=0.2.1-alpha.1 <0.3.0-0 || >=0.2.2-alpha.2 <0.3.0-0 || >=0.2.3-alpha.1 <0.3.0-0",
    "@deepseek-ai/dsh-host-webserver": ">=0.1.5-alpha.1 <0.2.0-0 || >=0.1.6-alpha.1 <0.2.0-0 || >=0.1.7-alpha.2 <0.2.0-0 || >=0.2.0-rc.2 <0.3.0-0 || >=0.2.1-alpha.1 <0.3.0-0 || >=0.2.2-alpha.2 <0.3.0-0 || >=0.2.3-alpha.1 <0.3.0-0",
    "@deepseek-ai/dsh-settings": ">=0.1.5-alpha.1 <0.2.0-0 || >=0.1.6-alpha.1 <0.2.0-0 || >=0.1.7-alpha.2 <0.2.0-0 || >=0.2.0-rc.2 <0.3.0-0 || >=0.2.1-alpha.1 <0.3.0-0 || >=0.2.2-alpha.2 <0.3.0-0 || >=0.2.3-alpha.1 <0.3.0-0",
    "@deepseek-ai/dsh-web-frontend": ">=0.1.5-alpha.1 <0.2.0-0 || >=0.1.6-alpha.1 <0.2.0-0 || >=0.1.7-alpha.2 <0.2.0-0 || >=0.2.0-rc.2 <0.3.0-0 || >=0.2.1-alpha.1 <0.3.0-0 || >=0.2.2-alpha.2 <0.3.0-0 || >=0.2.3-alpha.1 <0.3.0-0",
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:29-42](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/cordis.patch.yml#L29-L42)

挂载组成和原前端 runtime 状态变化。

<details>
<summary>查看原文（14行）</summary>

```text
- insert:
    - id: dsh-login
      name: '@islibaodong/dsh-login'
      config:
        password: DSH_LOGIN_PASSWORD
        # distIndex: '' resolves @deepseek-ai/dsh-web-frontend/dist automatically.
        sessionTtl: 604800
        takeOverWebRuntime: true
        enabled: true

# The web-runtime row's fallback claim conflicts with dsh-login's gateway;
# dsh-login re-provides webRuntime, so disabling it is safe.
- id: web-runtime
  disabled: true
```

</details>

**依据 3 · 源码核查**：[src/index.ts:206-237](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/index.ts#L206-L237)

正式登录和管理员入口实际接线。

<details>
<summary>查看原文（32行）</summary>

```text
  const identity = createWebIdentity(ctx, store)
  const gatewayHandler = createGatewayHandler(ctx, gatewayConfig, store, identity)

  ctx.effect(() => ctx.webServer.register(loginPageRoute), 'dsh-login: /login')
  ctx.effect(() => ctx.webServer.register({
    kind: 'exact',
    path: '/api/auth/setup',
    auth: 'anonymous',
    handler: createSetupHandler(loginDeps),
  }), 'dsh-login: /api/auth/setup')
  ctx.effect(() => ctx.webServer.register({
    kind: 'exact',
    path: '/api/auth/login',
    auth: 'anonymous',
    handler: createLoginHandler(loginDeps),
  }), 'dsh-login: /api/auth/login')
  ctx.effect(() => ctx.webServer.register({
    kind: 'exact',
    path: '/api/auth/logout',
    auth: 'anonymous',
    handler: createLogoutHandler(store),
  }), 'dsh-login: /api/auth/logout')
  // Link-friendly logout: same revocation, but answers with a redirect so
  // plain <a href="/logout"> entries (e.g. the admin page topbar) work.
  ctx.effect(() => ctx.webServer.register({
    kind: 'exact',
    path: '/logout',
    auth: 'anonymous',
    handler: createLogoutRedirectHandler(store),
  }), 'dsh-login: /logout')
  for (const route of createAdminRoutes({ users, store, hosts, defaultWorkspaceSetting, remoteWebUiSetting, sidebarSetting, remoteWebUiCompat, onRemoteWebUiApply: (enabled) => applyWithRetry(remoteWebUiCompat, enabled, config.remoteWebUiPublicBaseUrl, 3, 50) })) {
    ctx.effect(() => ctx.webServer.register({ ...route, auth: 'anonymous' }), `dsh-login: ${route.path}`)
```

</details>

#### 缺口

- 没有真实私有部署与恢复时长。
  **影响**：只能作为值得观察的机制，无法承诺共享环境安全。
  **进一步探讨**：用隔离主机和两份测试账号验证常规登录、权限、撤销与恢复。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 用统一的角色验收和配置绑定能否减少宿主升级导致的权限判定漂移？

**研究主题**：新假设与验证、工程质量与复用

#### 完整回答

可提出待验证设计，在部署验收中记录宿主版本、插件版本、受支持的入口和角色矩阵。以两名有授权的普通成员和一名测试管理员逐步观察其正常访问、合法资源归属和退出，再升级同一临时宿主做对照。若稳定记录不能预测实际角色结果或维护成本仍高，就只将其作为人工升级清单。此想法不改变产品已有实现。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:268-292](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/index.ts#L268-L292)

宿主事件和桥受版本及选项影响。

<details>
<summary>查看原文（25行）</summary>

```text
  // The alpha.1 connection seam: /api carriers admit through
  // `connection.authentication`, so dsh-login registers a provider that maps
  // a live dsh_session cookie to its own tagged owner Peer. Registered lazily
  // (the connection service may load after this plugin). On rc.5 connections
  // there is no `authentication` registry and this is a no-op; the admit
  // shadow below keeps covering that line.
  ctx.inject(['connection', 'connection.authentication'], (fork) => {
    fork.effect(
      () => identity.register(fork.connection as unknown as ConnectionLike),
      'dsh-login: connection authentication provider',
    )
  })

  // DSH ≥ 0.1.6-alpha.2: the native connection row fires `connection/request`
  // on its shared /api route before bridging. dsh-login registers a wall
  // (default on, config.apiBridgeAuth) so /api requires a live dsh-login
  // session — logout/expiry actually revokes the bridge even though the
  // process-wide browser-auth cookie persists. `global: true` keeps the
  // listener firing regardless of any context filter at the emit site; on
  // DSH < 0.1.6-alpha.2 the event never fires and this is a harmless no-op.
  if (config.apiBridgeAuth) {
    // Diagnostics for a stale allow-list: a denial of a method this build does
    // not know about means upstream renamed something (the issue #4 failure
    // mode). Warn once per method so a rename is visible in the host log
    // instead of only in the user's browser console.
```

</details>

**依据 2 · 源码核查**：[src/web-auth.ts:159-171](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/web-auth.ts#L159-L171)

授权作用域与正常连接绑定。

<details>
<summary>查看原文（13行）</summary>

```text
  function authenticate(headers: HeaderSource | undefined): PeerScopeLike | undefined {
    const session = sessionFromHeaders(headers, store)
    if (session === undefined) return undefined
    return peerForSession(session.token, session.user)
  }

  function register(service: ConnectionLike): () => void {
    const authentication = service.authentication
    if (authentication === undefined) return () => {}
    const off = authentication.register({ authenticate: (request) => authenticate(request.headers) })
    return () => {
      void off().catch(() => {})
    }
```

</details>

**依据 3 · 源码核查**：[src/session.ts:65-83](https://github.com/islibaodong/dsh-login/blob/5bd294f13497ea7098d49862c8912654f3f1502a/src/session.ts#L65-L83)

撤销行为可作为验收基线。

<details>
<summary>查看原文（19行）</summary>

```text
  /** Remove a session. Revoking an unknown token is a no-op. */
  revoke(token: string): void {
    if (this.store.delete(token)) this.scheduleSave()
  }

  /**
   * Revoke every live session belonging to `user` (user removal or password
   * change). Returns the number of sessions removed.
   */
  revokeAllFor(user: string): number {
    let removed = 0
    for (const [token, session] of this.store) {
      if (session.user === user) {
        this.store.delete(token)
        removed++
      }
    }
    if (removed > 0) this.scheduleSave()
    return removed
```

</details>

#### 缺口

- 统一版本和角色验收没有独立实现及效果数据。
  **影响**：不能将采用建议提升为生产保证。
  **进一步探讨**：在同一临时环境对照升级前后及恢复结果。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

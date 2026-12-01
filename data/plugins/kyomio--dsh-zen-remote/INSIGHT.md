# dsh-zen-remote

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[93448d5](https://github.com/KyoMio/dsh-zen-remote/tree/93448d584751d67dbc53c50d860e00ba79a15a09)

<!-- BEGIN META -->
[![GitHub ★ 31](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=31&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/KyoMio/dsh-zen-remote) [![npm 30d 9,303](https://img.shields.io/static/v1?label=npm+30d&message=9%2C303&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zen-remote) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-zen-remote)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供跨设备会话共享、移动界面、远程连接及插件面板桥接。

> **亮点**：[Q01](#research-q01) 将真实会话和共享控件接在同一宿主。[Q03](#research-q03) 桥接协商能给不匹配提供可解释状态。

> **主要限制**：[Q02](#research-q02) 共享策略、宿主认证和实际进程权限是不同边界。源代码不能证明所有长流撤销和多用户隔离。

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
  - [Q01 · 如何接回同一个 DSH 会话而不是在第二设备另开会话？](#detail-section-11)
  - [Q02 · 会话共享与 Host 管理权限分别在哪层判定？](#detail-section-12)
  - [Q03 · 转发第三方插件面板时怎样避免把声明当作授权？](#detail-section-13)
  - [Q04 · 怎样验证第二设备接回有实际增量？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要从受信第二设备查看原项目任务的开发者希望保留相同会话。合格结果是来源与授权可核对。

原 Host 本地查看，或通过既有受保护网络和浏览器访问原界面。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 共享会话 | 从第二设备核对原任务 | 按角色和会话授权 |
| 桥接面板 | 保留兼容插件的面板数据 | 版本、摘要和同意门槛 |
| 管理设置 | 管控共享进程 | 要通过宿主准入 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 和支持的宿主服务 | 必需 | 加载远程入口 | 留在 Host 本地 |
| 受信设备及可达网络 | 远程所需 | 读取原会话 | 停止连接 |
| 对端声明匹配 | 桥接所需 | 访问相应面板 | 退化或离线 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户确认隔离 Host 和第二设备 | 共享范围明确 |
| 回读 | 用户对照原会话及目标 | 只看到允许的会话 |
| 退出 | 用户回 Host 核对撤销 | 对不上时停止远程访问 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | Host、设备及网络 | 核对角色和权限 | 工时未知 |
| 持续 | 链路、可能的中继资源 | 复核会话和撤销 | 价格未知 |
| 恢复 | 重新连接资源 | 由 Host 核对实际状态 | 时间未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 会话接回 | 有角色连线与共享状态 | 双端实时一致性 |
| 面板协作 | 有声明一致性与同意 | 真实数据范围与兼容 |

> **思考**：[Q02](#research-q02) 共享策略、宿主认证和实际进程权限是不同边界。源代码不能证明所有长流撤销和多用户隔离。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将真实会话和共享控件接在同一宿主。[Q03](#research-q03) 桥接协商能给不匹配提供可解释状态。

划分角色、宿主连接准入及桥接同意，错误状态能解释部分兼容问题。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 共享策略、宿主认证和实际进程权限是不同边界。源代码不能证明所有长流撤销和多用户隔离。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先从非特权的隔离 Host 合成会话试读。出现未共享会话可见或撤销不确定时停止连接。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持角色挂载、共享状态和桥接条件。真实网络、授权撤销及终端隔离仍待核实。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/config.ts、src/index.ts、src/client/index.tsx、src/share-store.ts、README.md、src/plugin-bridge.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根 Host、共享、客户端控件和桥接。仅核对正常授权边界。
- 下一步：只读固定源码和作者说明。未安装、配对或建立远程连接。

**分析版本**

- **仓库**：[KyoMio/dsh-zen-remote](https://github.com/KyoMio/dsh-zen-remote)
- **版本号**：2.5.8（[固定提交 93448d5](https://github.com/KyoMio/dsh-zen-remote/tree/93448d584751d67dbc53c50d860e00ba79a15a09)）
- **版本日期**：2026-11-29（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 比较共享状态收敛与原入口，检验是否减少回查和权限确认人工。

只读固定源码和作者说明。未安装、配对或建立远程连接。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 19 | 3967 | — | — | 95692 |
| .mjs | source | 14 | 2021 | 1602 | 280 | — |
| .js | source | 87 | 70941 | 57308 | 13615 | — |
| .ts | source | 190 | 88931 | 67880 | 16117 | — |
| .tsx | source | 38 | 19022 | 16289 | 1848 | — |
| .mjs | test | 26 | 25043 | 21127 | 2204 | — |
| .cjs | source | 1 | 1575 | 1071 | 473 | — |
| .cjs | test | 95 | 79044 | 67264 | 7103 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/KyoMio/dsh-zen-remote/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/KyoMio/dsh-zen-remote/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/KyoMio/dsh-zen-remote/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断开发者能否在受信第二设备读取原 DSH 会话，并核对角色、会话共享及扩展面板转发范围。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何接回同一个 DSH 会话而不是在第二设备另开会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

用户离开原电脑工作时需要在第二设备复核已运行的任务和会话。根 bundle 注册宿主与 Web 客户端；Host 提供网关和推送，纯客户端建立配对连接，peer 按角色同时承担服务和连接。客户端将共享控制接到原设置与会话入口。与既有受保护网络加浏览器相比，增量是把共享状态和原会话界面组合。合格结果须确认设备、Host、会话和接回状态都匹配。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:13-18](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/cordis.patch.yml#L13-L18)

根宿主加载。

```text
- insert:
    # 界面半边（浏览器端 app 外壳，经 package.json 的 dsh.client 发现）
    # + host 侧路由（附件上传 / 客户端配置 / 分享导出）
    # + 按角色加载的网关与推送子插件。
    - id: dsh-zen-remote
      name: dsh-zen-remote
```

**依据 2 · 源码核查**：[src/config.ts:543-567](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/config.ts#L543-L567)

角色缺省及服务和拨号的判定。

<details>
<summary>查看原文（25行）</summary>

```text
export function resolveRole(row: unknown): 'host' | 'client' | 'peer' {
  const value = unwrapVolatile((row as { role?: unknown } | null | undefined)?.role)
  if (value === 'client') return 'client'
  if (value === 'peer') return 'peer'
  return 'host'
}

/**
 * Whether the role serves remote access to OTHER machines: host and peer do
 * (the gateway, relay and push halves mount), a pure client does not. The
 * role-gate the wiring reads INSTEAD of a `=== 'host'` compare, so a peer
 * deploy gets the serving halves without every call site growing a third
 * branch (MS Phase 2 wires it through).
 */
export function servesRole(role: 'host' | 'client' | 'peer'): boolean {
  return role !== 'client'
}

/**
 * Whether the role dials OUT to paired servers: client and peer do (the
 * relay client / pool), a pure host has nothing to dial. {@link servesRole}'s
 * counterpart.
 */
export function connectsRole(role: 'host' | 'client' | 'peer'): boolean {
  return role !== 'host'
```

</details>

**依据 3 · 源码核查**：[src/index.ts:949-960](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/index.ts#L949-L960)

实际装载网关与推送。

<details>
<summary>查看原文（12行）</summary>

```text
    Object.defineProperty(gatewayConfig, 'gatewayEvent', { value: gatewayEvent, enumerable: false })
    Object.defineProperty(gatewayConfig, 'onGatewayPort', {
      value: (p: unknown) => {
        if (typeof p === 'number' && Number.isInteger(p) && p >= 1 && p <= 65535) liveGatewayPort = p
      },
      enumerable: false,
    })
    ctx.plugin(gateway, gatewayConfig)
    ctx.plugin(push, effective.values)
    // The shared-session table backing the relay's access control. The relay
    // route consumes it below; the activity tracker and idle sweeper (T22c)
    // keep its "quiet for idleHours → close" promise. The settings surface is
```

</details>

**依据 4 · 源码核查**：[src/index.ts:1648-1663](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/index.ts#L1648-L1663)

连接角色建立配对服务器连接池。

<details>
<summary>查看原文（16行）</summary>

```text
  if (connectsRole(effective.values.role)) {
    // Sub-client half (T16, T23a; MS-5 pool rewiring): the paired-servers
    // connection pool instead of the single row-driven client. The row's
    // serverUrl/deviceToken survive only as the LEGACY source — read once
    // here so an old single-server row migrates into
    // `zen-remote-state.json`'s paired list (state-store's migration keeps
    // the list's other entries); from then on the pool's paired list is the
    // single truth, edited by the client routes' claim/unpair.
    const row = config as Record<string, unknown>
    // (`home` is hoisted to apply() level — the pool's state file and the
    // CLI IPC socket share the same directory.)
    // MS-3/MS-5: the intercept handle is created inside the typertGateway
    // inject below, but the POOL's state callbacks (created first) forward
    // to it — the closure is fine (the callbacks fire after apply() returned
    // or not at all); the declaration just moved up so the wiring reads
    // top-down.
```

</details>

**依据 5 · 源码核查**：[src/client/index.tsx:118-135](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/client/index.tsx#L118-L135)

设置及共享控件挂载。

<details>
<summary>查看原文（18行）</summary>

```text
  registerSettingsPage(ctx, SettingsSection)

  // GW-10 网关配置引导「让手机连上来」：同样在桌面门之前注册——桌面端 App
  // 正是主服务端，wizard 恰好是它最有用的入口。部件自身三重门控：subject
  // 过滤（kind === 'row' && pkg.name === 'dsh-zen-remote'）、保存角色检查
  // （client 角色不渲染）、viaGateway 时全部操作禁用。样式全部作用在组件
  // 自身的 data 属性下，≥1024px 的其他页面逐像素不受影响。
  registerGatewayWizard(ctx, GatewayWizard)

  // T33b 会话共享的三个入口里前两个（标题行远程图标、会话右键菜单项）：
  // 同样必须在桌面门之前注册——桌面端 App 就是主服务端，图标和菜单恰好
  // 住在它的标题行与会话菜单里。部件自身按数据降级：shares 路由 404
  // （子客户端部署没有这条路由）时渲染为空；手机外壳下样式表把
  // header.actions 全量隐藏（styles/header.css.ts），图标也就不订阅
  // （subscribeIfNotPhoneShell）——订阅是轮询的燃料，不订阅就不发
  // admin/shares 请求。设置页的共享列表在 SettingsSection 内部，随设置
  // 页已在门之前。
  registerRemoteShareUi(ctx, RemoteHeaderIcon, RemoteShareMenuItem)
```

</details>

#### 缺口

- 未验证实际双设备接回
  **影响**：不能确认载体、会话和状态同一性
  **进一步探讨**：用空白隔离会话对照原 Host 显示和第二设备视图

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 会话共享与 Host 管理权限分别在哪层判定？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

共享记录按会话维护，闲置扫描跳过忙态并取消过期共享；另有依据祖先确定可达范围的路径，需要把子会话也纳入授权清点。管理请求委托宿主现行连接服务，产生拒绝时原样返回；若有主体资料还要求 owner。能在 Web 界面显示共享并不证明全部协议或服务已执行同一边界。作者描述的终端和文件预览使用服务机的 OS 用户身份，这需要在目标部署核查。

#### 证据与依据

**依据 1 · 源码核查**：[src/share-store.ts:236-245](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/share-store.ts#L236-L245)

可达关系可追祖先。

<details>
<summary>查看原文（10行）</summary>

```text
          return false
        }
        if (parent === undefined || !isValidId(parent)) return false
        if (seen.has(parent)) return false
        seen.add(parent)
        if (sessions.has(parent)) return true
        current = parent
      }
      return false
    },
```

</details>

**依据 2 · 源码核查**：[src/share-store.ts:247-275](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/share-store.ts#L247-L275)

忙态和闲置撤销。

<details>
<summary>查看原文（29行）</summary>

```text
    touch(sessionId) {
      const row = isValidId(sessionId) ? sessions.get(sessionId) : undefined
      if (row === undefined) return
      const t = now()
      row.lastActivityAt = t
      flushActivity(sessionId, t)
    },

    setBusy(sessionId, busy) {
      const row = isValidId(sessionId) ? sessions.get(sessionId) : undefined
      if (row === undefined || row.busy === busy) return
      row.busy = busy
      if (!busy) {
        const t = now()
        row.lastActivityAt = t
        flushActivity(sessionId, t)
      }
    },

    sweep() {
      const t = now()
      const idleMs = idleHours * HOUR_MS
      const expired: string[] = []
      for (const [id, row] of sessions) {
        if (!row.busy && t - row.lastActivityAt >= idleMs) expired.push(id)
      }
      expired.sort()
      for (const id of expired) store.unshare(id, 'idle')
      return expired
```

</details>

**依据 3 · 源码核查**：[src/index.ts:596-608](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/index.ts#L596-L608)

管理准入委托宿主且核对 owner。

<details>
<summary>查看原文（13行）</summary>

```text
export function createAdmitFn(routeCtx: Context): (req: IncomingMessage) => AdminAdmission {
  let subFiberAdmit: ((req: IncomingMessage) => AdminAdmission) | undefined
  routeCtx.inject(['connection.authentication'], (authCtx) => {
    subFiberAdmit = (req) => authCtx.connection.admit(req)
    authCtx.effect(() => () => { subFiberAdmit = undefined })
  })
  return (req) => {
    const admission = subFiberAdmit ? subFiberAdmit(req) : routeCtx.connection.admit(req)
    if ('rejection' in admission) return admission
    const principal = (admission.peer as { principal?: { kind?: unknown } } | null | undefined)?.principal
    if (principal !== undefined && principal.kind !== 'owner') return { rejection: 403 }
    return admission
  }
```

</details>

**依据 4 · 作者声明**：[README.md:389-391](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/README.md#L389-L391)

作者描述的身份与宿主版本边界。

```text
- **End-to-end encrypted peer mesh &amp; TOFU identity pinning**: peer-to-peer session traffic uses ephemeral **X25519 + AES-256-GCM** ciphers (forward-secret, bound to Ed25519 signatures); the relay gateway sees only 28-byte routing headers and holds no decryption keys. Each node derives a self-certifying `nodeId` from its public key and pins peers locally (`pinnedPeers`): even a gateway-side credential reset stays blocked (`mismatch`) until explicitly trusted on each peer machine.
- **Trusted client &amp; strict session isolation**: paired desktop clients/peers run remote terminals and file previews as the serving machine's OS user, while unshared sessions are filtered and refused at the relay layer. In LAN mode (`0.0.0.0`), the gateway's private-IP wall rejects unproxied public internet IPs (`403 public-direct-forbidden`), and admin/wizard mutations stay loopback-only.
- **Version tolerance**: both sides must run the same `dsh-zen-remote` version; DSH host versions may differ (interface fingerprints are compared at handshake and degrade only mismatched panels).
```

#### 缺口

- 未覆盖多用户竞争与撤销后长流是否全部关闭
  **影响**：不能用于真实敏感会话或广域部署结论
  **进一步探讨**：从 Host 回读仅两份合成会话，确认受信设备只见明确共享范围

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 转发第三方插件面板时怎样避免把声明当作授权？

**研究主题**：工程质量与复用、功能与机制、效果与总成本

#### 完整回答

根 Host 向其他插件提供声明注册表。比较函数先检查在线和对端支持，再核对本地与远端版本和声明摘要；若声明中含服务器范围路由且对端没有同意，则返回 consent-off。它使不匹配可被解释，并为扩展能力保留离线状态。不过声明同意是桥接按范围启用的一环，不能推断第三方各路由风险或数据处理均已验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:736-749](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/index.ts#L736-L749)

注册表受 Host 生命周期管理。

<details>
<summary>查看原文（14行）</summary>

```text
  const registry = createBridgeRegistry({
    warn: (text) => { logWarn('dsh-zen-remote plugin bridge: %s', text) },
  })
  bridgeRegistry = registry
  try {
    const service: ZenRemoteService = {
      bridge: (declaration: BridgeDeclaration) => registry.register(declaration),
    }
    ctx.provide('zenRemote', service)
  } catch (error) {
    logWarn('dsh-zen-remote: cannot provide the "zenRemote" service: %s', message(error))
  }
  ctx.effect(() => () => {
    if (bridgeRegistry === registry) bridgeRegistry = undefined
```

</details>

**依据 2 · 源码核查**：[src/plugin-bridge.ts:537-557](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/plugin-bridge.ts#L537-L557)

匹配、离线与服务器范围同意判断。

<details>
<summary>查看原文（21行）</summary>

```text
export function compareBridges(
  local: NormalizedDeclaration[],
  server: Record<string, ServerPluginEntry> | undefined,
  online: boolean,
): BridgeStatus[] {
  return local.map((declaration): BridgeStatus => {
    const localStatus: BridgeStatus = { plugin: declaration.plugin, bridged: false, localVersion: declaration.version }
    if (!online) return { ...localStatus, reason: 'offline' }
    if (server === undefined) return { ...localStatus, reason: 'server-too-old' }
    const entry: unknown = server[declaration.plugin]
    if (typeof entry !== 'object' || entry === null) return { ...localStatus, reason: 'not-on-server' }
    const record = entry as Partial<ServerPluginEntry>
    const serverVersion = typeof record.version === 'string' ? record.version : undefined
    if (serverVersion !== declaration.version) return { ...localStatus, reason: 'version-mismatch', serverVersion }
    if (record.digest !== declaration.digest) return { ...localStatus, reason: 'declaration-mismatch', serverVersion }
    const hasServerScopeRoute = declaration.routes.some((route) => route.scope === 'server')
    if (hasServerScopeRoute && record.serverScopeConsent !== true) {
      return { ...localStatus, reason: 'consent-off', serverVersion }
    }
    return { plugin: declaration.plugin, bridged: true, localVersion: declaration.version, serverVersion }
  })
```

</details>

#### 缺口

- 未运行第三方插件桥接
  **影响**：不能确定所有面板都能优雅退化或最小外发
  **进一步探讨**：在隔离会话针对一项无敏感数据的面板测试关闭状态和版本不一致

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证第二设备接回有实际增量？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

先保留现有安全入口，在独立非特权 Host 和第二设备比较同一合成会话的共享、查看、撤销和恢复。待验证假设是同一 UI 能减少核对目标和开关的步骤。记录身份确认、会话匹配、回连时间、撤销后读回及整个过程的人工工时，额外网关或设备费用单独记录。若未共享状态无法核对、连接退出不确定或不必要能力暴露，则使用原 Host 本地入口。

#### 证据与依据

**依据 1 · 源码核查**：[src/share-store.ts:266-282](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/share-store.ts#L266-L282)

共享自动关闭的条件。

<details>
<summary>查看原文（17行）</summary>

```text
    sweep() {
      const t = now()
      const idleMs = idleHours * HOUR_MS
      const expired: string[] = []
      for (const [id, row] of sessions) {
        if (!row.busy && t - row.lastActivityAt >= idleMs) expired.push(id)
      }
      expired.sort()
      for (const id of expired) store.unshare(id, 'idle')
      return expired
    },

    remainingMs(sessionId) {
      const row = isValidId(sessionId) ? sessions.get(sessionId) : undefined
      if (row === undefined) return undefined
      if (row.busy) return Infinity
      return Math.max(0, row.lastActivityAt + idleHours * HOUR_MS - now())
```

</details>

**依据 2 · 源码核查**：[src/client/index.tsx:127-135](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/client/index.tsx#L127-L135)

用户可见共享入口。

```text
  // T33b 会话共享的三个入口里前两个（标题行远程图标、会话右键菜单项）：
  // 同样必须在桌面门之前注册——桌面端 App 就是主服务端，图标和菜单恰好
  // 住在它的标题行与会话菜单里。部件自身按数据降级：shares 路由 404
  // （子客户端部署没有这条路由）时渲染为空；手机外壳下样式表把
  // header.actions 全量隐藏（styles/header.css.ts），图标也就不订阅
  // （subscribeIfNotPhoneShell）——订阅是轮询的燃料，不订阅就不发
  // admin/shares 请求。设置页的共享列表在 SettingsSection 内部，随设置
  // 页已在门之前。
  registerRemoteShareUi(ctx, RemoteHeaderIcon, RemoteShareMenuItem)
```

**依据 3 · 源码核查**：[src/plugin-bridge.ts:543-555](https://github.com/KyoMio/dsh-zen-remote/blob/93448d584751d67dbc53c50d860e00ba79a15a09/src/plugin-bridge.ts#L543-L555)

可见的不匹配和无授权状态。

<details>
<summary>查看原文（13行）</summary>

```text
    const localStatus: BridgeStatus = { plugin: declaration.plugin, bridged: false, localVersion: declaration.version }
    if (!online) return { ...localStatus, reason: 'offline' }
    if (server === undefined) return { ...localStatus, reason: 'server-too-old' }
    const entry: unknown = server[declaration.plugin]
    if (typeof entry !== 'object' || entry === null) return { ...localStatus, reason: 'not-on-server' }
    const record = entry as Partial<ServerPluginEntry>
    const serverVersion = typeof record.version === 'string' ? record.version : undefined
    if (serverVersion !== declaration.version) return { ...localStatus, reason: 'version-mismatch', serverVersion }
    if (record.digest !== declaration.digest) return { ...localStatus, reason: 'declaration-mismatch', serverVersion }
    const hasServerScopeRoute = declaration.routes.some((route) => route.scope === 'server')
    if (hasServerScopeRoute && record.serverScopeConsent !== true) {
      return { ...localStatus, reason: 'consent-off', serverVersion }
    }
```

</details>

#### 缺口

- 无真实双设备及时延成本数据
  **影响**：目前只能支持隔离试用
  **进一步探讨**：分别测查看、撤销和掉线后的回退耗时

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

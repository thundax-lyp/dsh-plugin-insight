# DSH Mobile

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[b20172b](https://github.com/saya-ch/dsh-mobile/tree/b20172b4e55dee9470f507c1db5f1e0bb3e6e539)

<!-- BEGIN META -->
[![GitHub ★ 1,029](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C029&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/saya-ch/dsh-mobile) [![npm 30d 35,277](https://img.shields.io/static/v1?label=npm+30d&message=35%2C277&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile)
<!-- END META -->

> **功能**：让已配对的手机访问原 DSH 会话，提供独立的设备撤销和通知。

> **亮点**：[Q01](#research-q01) 手机配对和网关管理，新增可独立启停的辅助 Skill。

> **主要限制**：[Q02](#research-q02) 撤销和断线如何影响正在运行的事务？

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
  - [Q01 · 手机访问同一 DSH 会话的新增和延续有哪些？](#detail-section-11)
  - [Q02 · 撤销、断线及推送属于哪些不同状态？](#detail-section-12)
  - [Q03 · 采用哪项小任务、怎样确认退出？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 电脑和手机之间查看同一会话。

在原电脑使用 DSH 或访问既有可信网页。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 配对 | 访问原会话 | 受信网络和主机 |
| 撤销 | 终止相关网关连接 | 已完成上游动作单独确认 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 与可信网络 | 是 | 原会话与移动端连接 | 回电脑 |
| 受控手机 | 是 | 配对和撤销验证 | 停止接入 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 同机在线看已知会话 | 内容与身份正确 |
| 退出 | 撤销并回电脑核对 | 旧设备无法继续访问 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 网络与主机 | 配对和权限核对 | 费用未测 |
| 退出 | 在途操作与设备记录 | 复核状态 | 未运行 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 接续 | 访问原会话 | 可用率 |
| 撤销 | 终止网关传输 | 上游实际状态 |

> **思考**：[Q02](#research-q02) 撤销和断线如何影响正在运行的事务？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 手机配对和网关管理，新增可独立启停的辅助 Skill。

分开宿主、配对、传输和通知。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 撤销和断线如何影响正在运行的事务？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 一机一会话的授权观察。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实手机、网络与撤销未验。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、packages/mobile-skill/index.mjs、src/access.ts、src/gateway.ts、src/mobile-push/service.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的普通授权移动访问。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[saya-ch/dsh-mobile](https://github.com/saya-ch/dsh-mobile)
- **版本号**：0.9.6（[固定提交 b20172b](https://github.com/saya-ch/dsh-mobile/tree/b20172b4e55dee9470f507c1db5f1e0bb3e6e539)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 状态反馈可降低用户误重发。

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 72 | 10265 | — | — | 235873 |
| .mjs | source | 95 | 24317 | 21627 | 1874 | — |
| .ts | source | 154 | 55973 | 47290 | 6358 | — |
| .ts | test | 230 | 59580 | 52812 | 3625 | — |
| .mjs | example | 1 | 99 | 70 | 26 | — |
| .mjs | test | 3 | 273 | 232 | 31 | — |

</details>

**活跃度**

[![Issue 未关闭 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=11&color=737b86&logo=github)](https://github.com/saya-ch/dsh-mobile/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 53](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=53&color=737b86&logo=github)](https://github.com/saya-ch/dsh-mobile/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 53](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=53&color=737b86&logo=github)](https://github.com/saya-ch/dsh-mobile/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：正式旧 cc3c638db4d3fd1464da595043cd60388ac6f0ea Q01–Q04 对照固定 b20172b4e55dee9470f507c1db5f1e0bb3e6e539；复核配对、撤销、有限重试和新辅助入口。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 手机访问同一 DSH 会话的新增和延续有哪些？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

同机操作员可让可信手机进入测试会话。宿主配对在绑定前复检状态；新增 Skill 单独依赖宿主技能服务，提供管理说明，与网关启停分开。平台可选传输包和远端连通性不能用发布目录推断实际可达。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:110-123](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/package.json#L110-L123)

根包 bundle 和 Web 依赖

<details>
<summary>查看原文（14行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-connection",
        "@deepseek-ai/dsh-client-ui-sidebar",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-ui-workspace"
      ],
      "immediately": true
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:9-23](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/cordis.patch.yml#L9-L23)

宿主网关装配和本地默认

<details>
<summary>查看原文（15行）</summary>

```text
- insert:
    - id: mobile-access
      name: dsh-mobile
      inject: [webServer, connection]
      config:
        setupFile: !!js dshHomePath('mobile-access/setup.json')
        stateFile: !!js dshHomePath('mobile-access/devices.json')
        controlFile: !!js dshHomePath('mobile-access/control.json')
        customCssFile: !!js dshHomePath('mobile-access/mobile.css')
        customScriptFile: !!js dshHomePath('mobile-access/mobile.js')
        initiallyEnabled: false
        listenHost: 127.0.0.1
        listenPort: 3443
        allowedCidrs: [127.0.0.0/8]
        tls:
```

</details>

**依据 3 · 源码核查**：[src/access.ts:320-333](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/src/access.ts#L320-L333)

配对初步校验和串行复检

<details>
<summary>查看原文（14行）</summary>

```text
  async pair(sourceKey: string, token: string, label?: string): Promise<PairingResult> {
    this.requireInitialized()
    const initialNow = this.now()
    const initialWindow = this.pairingWindow
    // Reject unknown guesses before the serialized mutation queue. A candidate
    // is checked again inside it because another pairing or opening can replace
    // the one-time window while this request waits.
    if (token.length > 512 || initialWindow === undefined || initialWindow.expiresAt <= initialNow
      || !matchesDigest(token, initialWindow.digest)) {
      this.rejectPairingAttempt(sourceKey, initialNow)
    }
    if (this.pairPending) throw new AccessError(429, 'rate_limited')
    this.pairPending = true
    try {
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:37-42](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/cordis.patch.yml#L37-L42)

新增管理文档 Skill 独立装配

```text
    # state lives and what must be left to the user. `inject: [skills]` keeps the row
    # waiting instead of failing when a deployment has no skill service, and its own
    # switch lets the user drop the documentation without touching the gateway.
    - id: dsh-mobile-skill
      name: dsh-mobile/mobile-skill
      inject: [skills]
```

**依据 5 · 源码核查**：[packages/mobile-skill/index.mjs:68-70](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/packages/mobile-skill/index.mjs#L68-L70)

只注册技能 provider

```text
export function apply(ctx) {
  return ctx.skills.registerProvider(() => provider)
}
```

#### 缺口

- 无手机或实际通道连接
  **影响**：新分发不等同真机覆盖
  **进一步探讨**：可信网络对照同一条无敏会话消息

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 撤销、断线及推送属于哪些不同状态？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

撤销删除设备记录并清该设备短会话，网关按会话终止请求与两端套接字。只有特定可重放的无请求体读取能重试，已送到上游的改动仍可能完成。推送代码返回入队状态及期限，终端收到、锁屏可见与内容是否合规分别确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/access.ts:451-465](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/src/access.ts#L451-L465)

撤销持久设备并取消活动会话

<details>
<summary>查看原文（15行）</summary>

```text
  async revokeDevice(deviceId: string): Promise<boolean> {
    this.requireInitialized()
    return this.exclusive(async () => {
      const next = this.devices.filter(device => device.id !== deviceId)
      if (next.length === this.devices.length) return false
      await this.store.save(this.snapshot(next))
      this.devices = next
      try {
        for (const [key, session] of this.sessions) {
          if (session.deviceId === deviceId) this.removeSession(key, 'revoked')
        }
      } finally {
        this.emitDevicesRemoved([deviceId], 'revoked')
      }
      return true
```

</details>

**依据 2 · 源码核查**：[src/gateway.ts:4249-4259](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/src/gateway.ts#L4249-L4259)

关闭在途 HTTP 与 WebSocket

<details>
<summary>查看原文（11行）</summary>

```text
  private abortSessionResources(sessionKey: string): void {
    for (const request of this.activeRequests.values()) {
      if (request.sessionKey === sessionKey) request.abort()
    }
    for (const socket of this.activeWebSockets.values()) {
      if (socket.sessionKey === sessionKey) {
        socket.client.destroy()
        socket.upstream.destroy()
      }
    }
  }
```

</details>

**依据 3 · 源码核查**：[src/gateway.ts:4073-4092](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/src/gateway.ts#L4073-L4092)

仅特定无请求体读取适用重试

<details>
<summary>查看原文（20行）</summary>

```text
    // Draining a bodyless GET once keeps its IncomingMessage out of retry pipelines.
    if (replayable) request.resume()
    try {
      const attempts = replayable ? MOBILE_BOOT_UPSTREAM_ATTEMPTS : 1
      for (let attempt = 1; attempt <= attempts; attempt++) {
        operation.signal.throwIfAborted()
        try {
          await this.proxyHttpOnce(request, response, holder, operation.signal, replayable, documentView, bodyOverride)
          return
        } catch (error) {
          if (operation.signal.aborted || response.destroyed) return
          if (response.headersSent) {
            response.destroy()
            return
          }
          if (error instanceof HttpError || !isTransientUpstreamError(error)) {
            throw error instanceof HttpError ? error : new HttpError(502, 'upstream_unavailable')
          }
          if (attempt === attempts) throw new HttpError(502, 'upstream_unavailable')
          await waitForAbortableDelay(MOBILE_BOOT_RETRY_DELAY_MS * attempt, operation.signal)
```

</details>

**依据 4 · 源码核查**：[src/mobile-push/service.ts:24-30](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/src/mobile-push/service.ts#L24-L30)

宿主调用返回入队状态

```text
   * @param input - Session, text, optional category and optional expiry.
   * @returns The number of newly queued recipient deliveries and the applied expiry.
   */
  async notify(input: PushCustomNotification): Promise<PushCustomNotificationResult> {
    return await this.send(input)
  }
}
```

#### 缺口

- 无中断、上游及实际推送验收
  **影响**：旧请求及终端结果可能未知
  **进一步探讨**：部分失败先回电脑检查状态，不能按无回执重发

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 采用哪项小任务、怎样确认退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

需要换设备继续查看同一对话的人可在独立配置观察。相较手工把内容转手机，配对网关让手机直接访问原会话并提供设备撤销。身份不符、断线结果未知或已撤设备仍能访问时停用，回电脑端确认真实状态并检查过去操作。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:9-23](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/cordis.patch.yml#L9-L23)

宿主网关装配和本地默认

<details>
<summary>查看原文（15行）</summary>

```text
- insert:
    - id: mobile-access
      name: dsh-mobile
      inject: [webServer, connection]
      config:
        setupFile: !!js dshHomePath('mobile-access/setup.json')
        stateFile: !!js dshHomePath('mobile-access/devices.json')
        controlFile: !!js dshHomePath('mobile-access/control.json')
        customCssFile: !!js dshHomePath('mobile-access/mobile.css')
        customScriptFile: !!js dshHomePath('mobile-access/mobile.js')
        initiallyEnabled: false
        listenHost: 127.0.0.1
        listenPort: 3443
        allowedCidrs: [127.0.0.0/8]
        tls:
```

</details>

**依据 2 · 源码核查**：[src/access.ts:320-333](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/src/access.ts#L320-L333)

配对初步校验和串行复检

<details>
<summary>查看原文（14行）</summary>

```text
  async pair(sourceKey: string, token: string, label?: string): Promise<PairingResult> {
    this.requireInitialized()
    const initialNow = this.now()
    const initialWindow = this.pairingWindow
    // Reject unknown guesses before the serialized mutation queue. A candidate
    // is checked again inside it because another pairing or opening can replace
    // the one-time window while this request waits.
    if (token.length > 512 || initialWindow === undefined || initialWindow.expiresAt <= initialNow
      || !matchesDigest(token, initialWindow.digest)) {
      this.rejectPairingAttempt(sourceKey, initialNow)
    }
    if (this.pairPending) throw new AccessError(429, 'rate_limited')
    this.pairPending = true
    try {
```

</details>

**依据 3 · 源码核查**：[src/access.ts:451-465](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/src/access.ts#L451-L465)

撤销持久设备并取消活动会话

<details>
<summary>查看原文（15行）</summary>

```text
  async revokeDevice(deviceId: string): Promise<boolean> {
    this.requireInitialized()
    return this.exclusive(async () => {
      const next = this.devices.filter(device => device.id !== deviceId)
      if (next.length === this.devices.length) return false
      await this.store.save(this.snapshot(next))
      this.devices = next
      try {
        for (const [key, session] of this.sessions) {
          if (session.deviceId === deviceId) this.removeSession(key, 'revoked')
        }
      } finally {
        this.emitDevicesRemoved([deviceId], 'revoked')
      }
      return true
```

</details>

**依据 4 · 源码核查**：[src/gateway.ts:4249-4259](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/src/gateway.ts#L4249-L4259)

关闭在途 HTTP 与 WebSocket

<details>
<summary>查看原文（11行）</summary>

```text
  private abortSessionResources(sessionKey: string): void {
    for (const request of this.activeRequests.values()) {
      if (request.sessionKey === sessionKey) request.abort()
    }
    for (const socket of this.activeWebSockets.values()) {
      if (socket.sessionKey === sessionKey) {
        socket.client.destroy()
        socket.upstream.destroy()
      }
    }
  }
```

</details>

**依据 5 · 源码核查**：[src/mobile-push/service.ts:24-30](https://github.com/saya-ch/dsh-mobile/blob/b20172b4e55dee9470f507c1db5f1e0bb3e6e539/src/mobile-push/service.ts#L24-L30)

宿主调用返回入队状态

```text
   * @param input - Session, text, optional category and optional expiry.
   * @returns The number of newly queued recipient deliveries and the applied expiry.
   */
  async notify(input: PushCustomNotification): Promise<PushCustomNotificationResult> {
    return await this.send(input)
  }
}
```

#### 缺口

- 未测跨平台可用性、网络成本和推出后状态
  **影响**：无法判断长期运行成本
  **进一步探讨**：可信网络下一机一会话试验并核设备撤销

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

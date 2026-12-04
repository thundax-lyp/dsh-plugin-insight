# dsh-chatgpt-sub

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[a914db8](https://github.com/songoao25/dsh-chatgpt-sub/tree/a914db82de83779913847957117bfc6aabd9f371)

<!-- BEGIN META -->
[![GitHub ★ 54](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=54&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/songoao25/dsh-chatgpt-sub) [![npm 30d 15,116](https://img.shields.io/static/v1?label=npm+30d&message=15%2C116&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chatgpt-sub) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-chatgpt-sub)
<!-- END META -->

> **功能**：在 DeepSeek Harness 设置中管理 ChatGPT 账户连接、宿主模型路由的状态和解除绑定。

> **亮点**：把宿主模型选择、账号状态和退出操作放到一个可查入口。见 [Q01](#research-q01) 和 [Q02](#research-q02)。

> **主要限制**：整体离开需要分别撤回外部授权和回读多项本地状态，现有代码不证明一次性恢复。见 [Q03](#research-q03)。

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
  - [Q01 · 用户为何会评估此第三方账号桥接？](#detail-section-11)
  - [Q02 · 模型设置、续期与路由冲突分别由谁负责？](#detail-section-12)
  - [Q03 · 解绑完成、回退与更新 ownership 怎样分别核对？](#detail-section-13)
  - [Q04 · 分阶段状态能否更准确地识别半绑定或半解绑？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 DSH 和独立账号的开发者可先观察此桥接器如何接入两端状态，见 [Q01](#research-q01)。

对照是直接用官方客户端，或保留已受核验的宿主模型配置。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 状态管理 | 查看路由、绑定和解绑状态 | 实际可用性须按各侧核对 |
| 路由配置 | 注册本插件受控路由 | 发现非自有路由时拒绝改写 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 设置和连接服务 | 是 | 模型和管理接缝 | 路由无法建立 |
| 适用的账号服务 | 潜在真实接入条件 | 提供认证及模型使用 | 本轮只静态观察 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 读材料 | 核对固定宿主版本与代码 | 只观察，不登录真实账号 |
| 辨状态 | 分别查看授权、路由和更新范围 | 不把 UI 单个状态作实测 |
| 退出 | 证据不足继续用原工具 | 不修改真实账号及默认模型 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 潜在账号与宿主 | 独立核对适用和退出 | 实际未知 |
| 持续 | 上游资源与宿主更新 | 核对续期和版本冲突 | 费用未知 |
| 失败 | 配置和授权范围 | 恢复状态需分段核对 | 无耗时实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 宿主状态 | 有模型路由所有权判断 | 真实账号准入 |
| 退出 | 显示解绑结果及各操作分支 | 外部撤回及本地清理一致性 |

> **思考**：整体离开需要分别撤回外部授权和回读多项本地状态，现有代码不证明一次性恢复。见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把宿主模型选择、账号状态和退出操作放到一个可查入口。见 [Q01](#research-q01) 和 [Q02](#research-q02)。

路由占用与宿主准备有不同失败原因，自更新读安装声明并区分固定源和精确版本。

<a id="detail-section-5"></a>

### 1.4 主要限制

整体离开需要分别撤回外部授权和回读多项本地状态，现有代码不证明一次性恢复。见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

目前只阅读固定接线和撤回边界。没有独立上游、宿主和退出证据时不绑定真实账号，继续沿用原工具。见 [Q03](#research-q03)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持状态管理与路由，未连接真实服务、运行宿主或核实上游允许范围。

- 已检查：作者 README、包清单、源码路径 package.json、README.md、lib/index.js、src/install-owner.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅核对固定第三方包的实际设置、状态和退出边界，不操作真实 OAuth 或账号。
- 下一步：有独立授权时用脱敏合成状态对照路由冲突、局部失败和退出，仅统计结果验证，不操作真实凭据。

**分析版本**

- **仓库**：[songoao25/dsh-chatgpt-sub](https://github.com/songoao25/dsh-chatgpt-sub)
- **版本号**：0.11.5（[固定提交 a914db8](https://github.com/songoao25/dsh-chatgpt-sub/tree/a914db82de83779913847957117bfc6aabd9f371)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

通过只用合成状态比较分阶段回执能否降低半绑定误认。见 [Q04](#research-q04)。

有独立授权时用脱敏合成状态对照路由冲突、局部失败和退出，仅统计结果验证，不操作真实凭据。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 13 | 937 | — | — | 13243 |
| .js | source | 23 | 10309 | 8789 | 1106 | — |
| .mjs | source | 2 | 283 | 198 | 61 | — |
| .mjs | test | 21 | 4272 | 3427 | 668 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-04），可前往 [GitHub Issues](https://github.com/songoao25/dsh-chatgpt-sub/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定版账户适配器如何管理授权接入、续期、路由和退出，哪些状态无法从界面直接确认？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 用户为何会评估此第三方账号桥接？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

已使用 DSH 且有自己合法账号的开发者，可能希望在原生会话里保持同一工作路径。区别于直接使用官方产品或分别配置宿主模型接口，此插件将授权状态和模型目录展示在 DSH。新版本有明确的设置写入与路由冲突处理。在宿主里出现模型名字不是使用资格确认，当前不建议接入真实账号，只有在获确认的账号适用、真实宿主和可撤回授权边界都明确以后才能考虑。旧稿 0.6.5 指出的路由和账号生命周期风险仍须逐项核查。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:13-23](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/README.md#L13-L23)

作者的账号、模型目录和入口主张，未独立确认当前资格。

<details>
<summary>查看原文（11行）</summary>

```text
A DeepSeek Harness plugin that connects your ChatGPT account through OpenAI's official **Sign in with ChatGPT** flow (ChatGPT plan usage for open-source clients) and lets you use the models available to that account inside DSH.

You need an eligible **ChatGPT Plus or Pro** account and must allow this app to use your plan during sign-in. Free, Team, Enterprise and Edu plans are not part of OpenAI's current preview. If you distribute this plugin in a paid or remotely hosted product, apply through OpenAI's [interest form](https://openai.com/form/sign-in-with-chatgpt-interest/); open-source and locally hosted use follows the automatic path described in [OpenAI's SIWC documentation](https://developers.openai.com/siwc/token-sharing-open-source).

## What it does

Sign in from the plugin page, then select a model under the **ChatGPT** provider. The plugin keeps the sign-in alive, shows the account and expiry, and offers **Sign in again / Unbind**.

Models come from the signed-in account's own catalog, so the picker reflects what that plan can actually use. The first sign-in registers this installation as an agent named **DSH ChatGPT 订阅**; you can review or revoke it in ChatGPT **Settings → Connections** (or **Settings → Usage** for per-app limits).

The companion [Bottom Info Bar](https://github.com/songoao25/dsh-bottom-info-bar) reads this plugin's account registration and, when a Codex login file exists on the machine, queries the Codex usage endpoint for 5-hour / weekly / monthly windows. If no Codex login exists, it shows the connected account, plan and expiry and links to ChatGPT's usage page. Per-app weekly limits are managed by the user in ChatGPT settings, not by this plugin.
```

</details>

**依据 2 · 源码核查**：[lib/index.js:519-547](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/lib/index.js#L519-L547)

实际设置依赖、占用判定和初次写入。

<details>
<summary>查看原文（29行）</summary>

```text
    async function ensureRoute(flag, models) {
      const service = settings()
      if (!settingsServiceReady(service)) {
        return { ok: false, owned: false, code: 'route.dsh-not-ready', message: 'DSH 还没准备好，稍后会自动再试一次' }
      }
      if (!proxy) return { ok: false, owned: false, code: 'route.proxy', message: '本地 ChatGPT 通道没起来，请重启 DSH 再试' }
      try {
        const current = readSettingsSection(service, 'llm-pi-ai')
        const providers = current && typeof current === 'object' && current.providers && typeof current.providers === 'object' ? current.providers : {}
        const existing = providers[PROVIDER_ID]
        if (existing && existing.apiKeyEnv !== TOKEN_REF) {
          return { ok: false, owned: false, code: 'route.occupied', message: MSG_ROUTE_CONFLICT }
        }
        const value = routeValue(proxy.baseUrl, models, existing?.models || [], flag.models || [])
        // pi-ai 只在 provider 声明 supportsStrictMode 时，才会把 strict
        // 标志写进发往订阅线路的工具定义。没声明时标志被省略，可选参数的
        // 工具会被上游塞进多余的空字符串参数。默认声明支持；用户自己在
        // 设置里写过的值优先。compat 不是对象时当作没写过，不许让一次损坏
        // 的设置把整个路由写坏。
        const existingCompat = existing && existing.compat && typeof existing.compat === 'object' && !Array.isArray(existing.compat)
          ? existing.compat
          : {}
        value.compat = { supportsStrictMode: true, ...existingCompat }
        if (!existing || JSON.stringify(existing) !== JSON.stringify(value)) {
          await service.mutate('llm-pi-ai', [{ op: 'set', path: ['providers', PROVIDER_ID], value: value }])
        }
        return { ok: true, owned: true }
      } catch (err) {
        return { ok: false, owned: false, code: 'route.create-failed', message: 'ChatGPT 通道没建起来，稍后会自动再试一次' }
```

</details>

#### 缺口

- 没有固定版真实运行或适用账号确认
  **影响**：不从插件作者主张推出认证或服务授权
  **进一步探讨**：只用静态材料和合成测试设计核对路由状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 模型设置、续期与路由冲突分别由谁负责？

**研究主题**：功能与机制、工程质量与复用、依赖、兼容与流程

#### 完整回答

路由需要宿主设置服务和已启动的本地桥，不可用时返回不同原因。若同 ID 路由存在且不带本插件预期的关联标志，就拒绝替换。准备写入默认补充能力标志，但保留用户已配置的对象字段。续期在支持凭据记录接口的宿主中走修改回调，不需刷新便不改；终止类与临时失败分开。较早宿主另走文件分支，不能把新记录接口的语义或串行处理推断为所有版本一致。Web 请求经过连接服务，存在旧检查时保留。以上都不验证真实模型和凭据在不同进程之间的相互隔离。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:519-547](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/lib/index.js#L519-L547)

发现既存非自有路由即拒绝，设置实际写入。

<details>
<summary>查看原文（29行）</summary>

```text
    async function ensureRoute(flag, models) {
      const service = settings()
      if (!settingsServiceReady(service)) {
        return { ok: false, owned: false, code: 'route.dsh-not-ready', message: 'DSH 还没准备好，稍后会自动再试一次' }
      }
      if (!proxy) return { ok: false, owned: false, code: 'route.proxy', message: '本地 ChatGPT 通道没起来，请重启 DSH 再试' }
      try {
        const current = readSettingsSection(service, 'llm-pi-ai')
        const providers = current && typeof current === 'object' && current.providers && typeof current.providers === 'object' ? current.providers : {}
        const existing = providers[PROVIDER_ID]
        if (existing && existing.apiKeyEnv !== TOKEN_REF) {
          return { ok: false, owned: false, code: 'route.occupied', message: MSG_ROUTE_CONFLICT }
        }
        const value = routeValue(proxy.baseUrl, models, existing?.models || [], flag.models || [])
        // pi-ai 只在 provider 声明 supportsStrictMode 时，才会把 strict
        // 标志写进发往订阅线路的工具定义。没声明时标志被省略，可选参数的
        // 工具会被上游塞进多余的空字符串参数。默认声明支持；用户自己在
        // 设置里写过的值优先。compat 不是对象时当作没写过，不许让一次损坏
        // 的设置把整个路由写坏。
        const existingCompat = existing && existing.compat && typeof existing.compat === 'object' && !Array.isArray(existing.compat)
          ? existing.compat
          : {}
        value.compat = { supportsStrictMode: true, ...existingCompat }
        if (!existing || JSON.stringify(existing) !== JSON.stringify(value)) {
          await service.mutate('llm-pi-ai', [{ op: 'set', path: ['providers', PROVIDER_ID], value: value }])
        }
        return { ok: true, owned: true }
      } catch (err) {
        return { ok: false, owned: false, code: 'route.create-failed', message: 'ChatGPT 通道没建起来，稍后会自动再试一次' }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:645-659](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/lib/index.js#L645-L659)

凭据记录分支有状态、刷新与终止条件。

<details>
<summary>查看原文（15行）</summary>

```text
    async function refreshSession() {
      const service = credentials()
      const now = Date.now()
      let outcome = null
      if (hasRecordApi()) {
        try {
          await service.modifyRecord(SESSION_KEY, async function (record) {
            const current = parseSession(record)
            if (!current) { outcome = { ok: false, code: 'no-session' }; return undefined }
            if (!needsRefresh(current, now)) { outcome = { ok: true, session: current, unchanged: true }; return undefined }
            if (!current.refreshToken) { outcome = { ok: false, code: 'no-refresh', terminal: true }; return undefined }
            const result = await refreshTokens({ clientId: current.clientId, refreshToken: current.refreshToken }, AbortSignal.timeout(20000))
            if (!result.ok) {
              outcome = { ok: false, code: result.error || ('http-' + result.status), terminal: terminalRefreshError(result.error), failure: result.failure || null }
              return undefined
```

</details>

**依据 3 · 源码核查**：[lib/index.js:677-702](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/lib/index.js#L677-L702)

旧宿主存在独立文件分支。

<details>
<summary>查看原文（26行）</summary>

```text
            outcome = { ok: true, session: next }
            return sessionToRecord(next)
          })
        } catch (err) {
          outcome = { ok: false, code: 'exception', terminal: false }
        }
        return outcome
      }

      const current = readSessionFile()
      if (!current) return { ok: false, code: 'no-session' }
      if (!needsRefresh(current, now)) return { ok: true, session: current, unchanged: true }
      if (!current.refreshToken) return { ok: false, code: 'no-refresh', terminal: true }
      const result = await refreshTokens({ clientId: current.clientId, refreshToken: current.refreshToken }, AbortSignal.timeout(20000))
      if (!result.ok) return { ok: false, code: result.error || ('http-' + result.status), terminal: terminalRefreshError(result.error), failure: result.failure || null }
      const next = Object.assign({}, current, {
        accessToken: result.tokens.accessToken,
        refreshToken: result.tokens.refreshToken || current.refreshToken,
        idToken: result.tokens.idToken || current.idToken,
        expiresAt: now + result.tokens.expiresIn * 1000,
        earliestRefreshAt: result.tokens.earliestRefreshAt,
        scopes: result.tokens.scopes.length > 0 ? result.tokens.scopes : current.scopes,
        savedAt: new Date(now).toISOString(),
      })
      writeSessionFile(next)
      return { ok: true, session: next }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:1289-1305](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/lib/index.js#L1289-L1305)

兼容新旧宿主请求准入接口。

<details>
<summary>查看原文（17行）</summary>

```text
    ctx.inject(['connection', 'webServer'], function (webCtx) {
      webCtx.effect(function () {
        try {
          const dispose = webCtx.webServer.register({
            kind: 'prefix',
            path: ROUTE_PREFIX,
            handler: async function (req, res) {
              try {
                // DSH 0.2.3 起 Connection 重构移除了 requestRejection：路由改由注册时的 auth 声明
                // 负责准入（默认 required，未认证请求在框架层被拦），插件这段手工检查在新宿主上
                // 已冗余。无守卫直调不存在的方法会抛 TypeError、被下方 catch 统一转成 500，
                // 设置页全部路由随之失效（与 dsh-bottom-info-bar Issue #313 同根因，它已在
                // v1.27.3 用同款守卫修复）。因此：宿主仍提供 requestRejection 时照旧调用；
                // 不存在时跳过手工检查，准入交给框架默认策略。
                const rejection = typeof webCtx.connection.requestRejection === 'function'
                  ? webCtx.connection.requestRejection(req)
                  : undefined
```

</details>

#### 缺口

- 真实宿主与多进程续期未测
  **影响**：无法断言所有位置的数据所有权及并行操作效果
  **进一步探讨**：用合成记录设计冲突及临时故障对照，分别验不同宿主接口

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 解绑完成、回退与更新 ownership 怎样分别核对？

**研究主题**：缺陷与关键质疑、效果与总成本、采用判断

#### 完整回答

解绑先尝试外部撤回，再处理本地路由、默认模型、凭据和会话，之后才写不绑定的状态。该流程不是一项跨服务与本机状态的整体事务；任何中途异常都应独立核对结果，不因为有最终解绑提示而自动推断外部授权消失。新版明确识别声明了固定源、精确版本或非默认标签的上级包管理器，不应让自更新争抢这些安装；找不到上级声明默认自更新仍允许。复核时明确只做静态观察，或仅在单独获得授权后用隔离目录与合成账号复查，真实账户、维护工时和恢复副作用均没有本轮证据。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1169-1203](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/lib/index.js#L1169-L1203)

解绑是有顺序的多项操作与统一异常出口。

<details>
<summary>查看原文（35行）</summary>

```text
    async function unbindRpc() {
      if (oauthInFlight) return { ok: false, error: { kind: 'in-flight', code: 'unbind.in-flight', message: '授权还在进行中，请先完成或等它超时' } }
      try {
        const flag = readBindFlag()
        const session = await readSession()
        if (session && session.refreshToken && session.clientId) {
          await revokeRefreshToken({ clientId: session.clientId, refreshToken: session.refreshToken }, AbortSignal.timeout(10000))
        }
        await removeOwnedRoute(flag)
        await restoreDefaultModel(flag)
        await clearToken()
        await deleteSession()
        writeBindFlag({
          bound: false,
          clientId: flag.clientId,
          hostId: flag.hostId,
          email: flag.email,
          plan: flag.plan,
          routeOwned: false,
          credentialManaged: false,
        })
        state.ok = false
        state.lastSyncAt = Date.now()
        state.expiresAt = null
        state.routeConfigured = false
        migrationNotice = null
        defaultModelWarning = null
        state.error = { kind: 'unbound', code: 'unbind.done', message: '已经解除绑定' }
        tokenInjected = null
        // 模型缓存属于刚解掉的这段绑定：不清掉的话，下一段绑定在拉模型
        // 失败时会拿上一个账号的模型列表兜底，张冠李戴。
        modelsCache = []
        return { ok: true, bound: false }
      } catch (err) {
        return { ok: false, error: { kind: 'exception', code: 'unbind.exception', message: '解绑失败，请重试' } }
```

</details>

**依据 2 · 源码核查**：[src/install-owner.js:34-57](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/src/install-owner.js#L34-L57)

从包目录寻找上级依赖声明。

<details>
<summary>查看原文（24行）</summary>

```text
export function readDependencySpec(packageDir, packageName, maxDepth) {
  if (typeof packageDir !== 'string' || packageDir === '' || typeof packageName !== 'string') return null
  const limit = Number.isInteger(maxDepth) && maxDepth > 0 ? maxDepth : 8
  let dir = packageDir
  for (let depth = 0; depth < limit; depth += 1) {
    const manifest = join(dir, 'package.json')
    if (existsSync(manifest)) {
      let json = null
      try { json = JSON.parse(readFileSync(manifest, 'utf8')) } catch (err) { json = null }
      if (json && typeof json === 'object') {
        for (const field of MANIFEST_FIELDS) {
          const table = json[field]
          const spec = table && typeof table === 'object' ? table[packageName] : undefined
          if (typeof spec === 'string' && spec.trim() !== '') {
            return { spec: spec.trim(), manifest: manifest, field: field }
          }
        }
      }
    }
    const parent = dirname(dir)
    if (parent === dir) break
    dir = parent
  }
  return null
```

</details>

**依据 3 · 源码核查**：[src/install-owner.js:65-83](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/src/install-owner.js#L65-L83)

是否允许自更新取决于解析的安装所有者及声明。

<details>
<summary>查看原文（19行）</summary>

```text
export function describeInstallOwner(packageDir, packageName, options) {
  const config = options || {}
  const dep = readDependencySpec(packageDir, packageName, config.maxDepth)
  if (!dep) {
    return { owner: 'unknown', selfUpdateAllowed: true, spec: null, manifest: null, field: null }
  }
  const spec = dep.spec
  let reason = null
  if (PINNED_SOURCE_PREFIXES.some(function (prefix) { return spec.startsWith(prefix) })) reason = 'pinned-source'
  else if (EXACT_VERSION.test(spec)) reason = 'pinned-version'
  else if (spec !== 'latest' && DIST_TAG.test(spec) && !RANGE_LIKE.test(spec)) reason = 'pinned-tag'
  return {
    owner: reason ? 'package-manager' : 'self',
    selfUpdateAllowed: !reason,
    reason: reason,
    spec: spec,
    manifest: dep.manifest,
    field: dep.field,
  }
```

</details>

**依据 4 · 作者声明**：[README.md:47-57](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/README.md#L47-L57)

作者说明重启和解绑入口，不能作为已完成撤回的证明。

<details>
<summary>查看原文（11行）</summary>

```text
Then **restart DSH**. Refreshing the page is not enough. In the desktop app, use **Plugins → Add plugin**; its profile is managed by the app and cannot be installed into through the CLI.

Local installs, Windows guidance, updating and troubleshooting: [docs/INSTALL.md](docs/INSTALL.md).

## Settings

Open **Plugins → ChatGPT Subscription** and choose **Connect ChatGPT account**. Complete authorization in the browser and allow **use ChatGPT plan**; when the page shows **Connected**, select a ChatGPT model in the conversation model picker. Allow DSH pop-ups if the authorization page does not open.

The browser confirms success only after the plugin has validated the sign-in and connected it to DSH. If plan usage is declined, the binding is not saved; run it again and allow it. If that fails, return to the plugin page for the error; do not share sign-in files or authorization URLs.

**Sign in again** renews the binding. **Unbind** revokes the refresh token and disconnects the account from this plugin. An existing Codex CLI sign-in is not adopted by the plugin.
```

</details>

#### 缺口

- 无端到端解绑或固定包更新对照
  **影响**：不能证明混合状态总能自行恢复
  **进一步探讨**：如获授权，分别验证路由、默认选择、账号状态与固定包元信息，不使用真实凭据

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 分阶段状态能否更准确地识别半绑定或半解绑？

**研究主题**：新假设与验证

#### 完整回答

可在本地用非真实账户的样件分别注入路由占用与本地清理失败，并比较现有显示和分开列授权、模型路由、当前设置、自更新所有者及撤回状态。若提示无法辨别真实状态、额外记载敏感内容或增加清理难度，则不推进。这样可以验证减少误判的假设，而不是改造上游授权。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:524-545](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/lib/index.js#L524-L545)

路由已有可识别的分阶段结果。

<details>
<summary>查看原文（22行）</summary>

```text
      if (!proxy) return { ok: false, owned: false, code: 'route.proxy', message: '本地 ChatGPT 通道没起来，请重启 DSH 再试' }
      try {
        const current = readSettingsSection(service, 'llm-pi-ai')
        const providers = current && typeof current === 'object' && current.providers && typeof current.providers === 'object' ? current.providers : {}
        const existing = providers[PROVIDER_ID]
        if (existing && existing.apiKeyEnv !== TOKEN_REF) {
          return { ok: false, owned: false, code: 'route.occupied', message: MSG_ROUTE_CONFLICT }
        }
        const value = routeValue(proxy.baseUrl, models, existing?.models || [], flag.models || [])
        // pi-ai 只在 provider 声明 supportsStrictMode 时，才会把 strict
        // 标志写进发往订阅线路的工具定义。没声明时标志被省略，可选参数的
        // 工具会被上游塞进多余的空字符串参数。默认声明支持；用户自己在
        // 设置里写过的值优先。compat 不是对象时当作没写过，不许让一次损坏
        // 的设置把整个路由写坏。
        const existingCompat = existing && existing.compat && typeof existing.compat === 'object' && !Array.isArray(existing.compat)
          ? existing.compat
          : {}
        value.compat = { supportsStrictMode: true, ...existingCompat }
        if (!existing || JSON.stringify(existing) !== JSON.stringify(value)) {
          await service.mutate('llm-pi-ai', [{ op: 'set', path: ['providers', PROVIDER_ID], value: value }])
        }
        return { ok: true, owned: true }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:1174-1203](https://github.com/songoao25/dsh-chatgpt-sub/blob/a914db82de83779913847957117bfc6aabd9f371/lib/index.js#L1174-L1203)

解绑不同阶段有独立效果。

<details>
<summary>查看原文（30行）</summary>

```text
        if (session && session.refreshToken && session.clientId) {
          await revokeRefreshToken({ clientId: session.clientId, refreshToken: session.refreshToken }, AbortSignal.timeout(10000))
        }
        await removeOwnedRoute(flag)
        await restoreDefaultModel(flag)
        await clearToken()
        await deleteSession()
        writeBindFlag({
          bound: false,
          clientId: flag.clientId,
          hostId: flag.hostId,
          email: flag.email,
          plan: flag.plan,
          routeOwned: false,
          credentialManaged: false,
        })
        state.ok = false
        state.lastSyncAt = Date.now()
        state.expiresAt = null
        state.routeConfigured = false
        migrationNotice = null
        defaultModelWarning = null
        state.error = { kind: 'unbound', code: 'unbind.done', message: '已经解除绑定' }
        tokenInjected = null
        // 模型缓存属于刚解掉的这段绑定：不清掉的话，下一段绑定在拉模型
        // 失败时会拿上一个账号的模型列表兜底，张冠李戴。
        modelsCache = []
        return { ok: true, bound: false }
      } catch (err) {
        return { ok: false, error: { kind: 'exception', code: 'unbind.exception', message: '解绑失败，请重试' } }
```

</details>

#### 缺口

- 未建立该状态回执和合成对照
  **影响**：不计入已实现价值
  **进一步探讨**：只对脱敏合成状态比较操作员误判和处理时间

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

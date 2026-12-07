# DSH DeepSeek Chat

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[18479cb](https://github.com/xingxingbk-git/dsh-deepseek-chat/tree/18479cb60773673cc5ac3a8efdbaa2570aef5502)

<!-- BEGIN META -->
[![GitHub ★ 44](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=44&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xingxingbk-git/dsh-deepseek-chat) [![npm 30d 8,168](https://img.shields.io/static/v1?label=npm+30d&message=8%2C168&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deepseek-chat) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-deepseek-chat)
<!-- END META -->

> **功能**：Cordis Host 注册 Typert 协议，DSH Web 客户端登记模式、内容面板与 Desktop Browser 外壳。

> **亮点**：给有合法使用权的桌面用户增加两种模式之间的同窗口切换；用原 Harness 面板和独立浏览器作比较。[Q01](#research-q01)

> **主要限制**：Typert 与 credentials 属 Host 依赖，Host 从 profile 上下文派生自己的作用域；旧账户依赖仅为迁移。[Q02](#research-q02)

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
  - [Q01 · 桌面用户反复在 Harness 与网页对话切换时，实际交付什么？](#detail-section-11)
  - [Q02 · Host profile、网页会话与原导航如何划界？](#detail-section-12)
  - [Q03 · 何时值得改用同窗口切换？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要反复在开发任务与自有 DeepSeek 网页对话间切换的桌面用户，通常另开浏览器再切回原面板。

同一个 Harness 原面板与单独使用的网页浏览器是对照组。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 导航与网页外壳 | 声明的 Desktop 浏览器能力 |
| Host 路由 | profile 会话状态 | Typert 和宿主凭据服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| 目标版本 DSH 与插件入口 | 是 | Cordis Host 注册 Typert 协议，DSH Web 客户端登记模式、内容面板与 Desktop Browser 外壳。 | 用原路径 |
| 隔离测试资料 | 验证需要 | 约束观察与变更范围 | 保持观察结论为待证 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 确定基准 | 同一个 Harness 原面板与单独使用的网页浏览器是对照组。 | 确认原状态 |
| 检查代表路径 | 反复切换原面板和网页资料的用户可用隔离环境测试合成页面。 | 显式记录原面板并在装配失败时恢复。 |
| 对照和恢复 | 用合成面板和假网页做三种故障分支，测原面板回归率及耗时。 | 缺少真实切换测量，团队采用节省无从证实。 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 准备 | 隔离环境及合成资料 | 核对版本和条件 | 本轮无运行 |
| 使用 | 资源用量待测 | 反复切换原面板和网页资料的用户可用隔离环境测试合成页面。 | 首次装载耗时、持续兼容维护和恢复时间均未知。 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 现有能力 | 给有合法使用权的桌面用户增加两种模式之间的同窗口切换；用原 Harness 面板和独立浏览器作比较。 | 缺少真实切换测量，团队采用节省无从证实。 |
| 假设目标 | 未验证假设：反复切换面板时，保持原 Harness 面板可降低找回上下文的耗时。 | 首次装载耗时、持续兼容维护和恢复时间均未知。 |

> **思考**：Typert 与 credentials 属 Host 依赖，Host 从 profile 上下文派生自己的作用域；旧账户依赖仅为迁移。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：给有合法使用权的桌面用户增加两种模式之间的同窗口切换；用原 Harness 面板和独立浏览器作比较。[Q01](#research-q01)

Host 以 profile 为作用域，外部账户相关状态用途独立。 Typert 与 credentials 属 Host 依赖，Host 从 profile 上下文派生自己的作用域；旧账户依赖仅为迁移。

<a id="detail-section-5"></a>

### 1.4 主要限制

Typert 与 credentials 属 Host 依赖，Host 从 profile 上下文派生自己的作用域；旧账户依赖仅为迁移。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

反复切换原面板和网页资料的用户可用隔离环境测试合成页面。对比常规独立浏览器，可核对原工作面板是否恢复。遇到兼容提示或授权条件不明时停用并回原浏览方式。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认固定源码中的接线、处理条件和范围，实际运行及采用效果未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/index.ts、src/server.ts、src/client.ts、src/core/mode.ts、src/web-surface.tsx 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码，只检查合法授权前提、模拟状态和桌面退路。未操作外部服务、账户或凭据。
- 下一步：用合成面板和假网页做三种故障分支，测原面板回归率及耗时。

**分析版本**

- **仓库**：[xingxingbk-git/dsh-deepseek-chat](https://github.com/xingxingbk-git/dsh-deepseek-chat)
- **版本号**：0.2.33（[固定提交 18479cb](https://github.com/xingxingbk-git/dsh-deepseek-chat/tree/18479cb60773673cc5ac3a8efdbaa2570aef5502)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

未验证假设：反复切换面板时，保持原 Harness 面板可降低找回上下文的耗时。[Q03](#research-q03)

用合成面板和假网页做三种故障分支，测原面板回归率及耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 5502 | — | — | 251795 |
| .js | source | 2 | 26741 | 26244 | 877 | — |
| .tsx | source | 4 | 2224 | 2013 | 157 | — |
| .mjs | source | 34 | 2073 | 1873 | 152 | — |
| .ts | source | 34 | 4633 | 4045 | 467 | — |
| .ts | test | 16 | 2784 | 2615 | 113 | — |
| .js | test | 16 | 2810 | 2664 | 117 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/xingxingbk-git/dsh-deepseek-chat/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/xingxingbk-git/dsh-deepseek-chat/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/xingxingbk-git/dsh-deepseek-chat/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：能否在 DSH 原面板与独立网页工作区之间切换，并可靠恢复原导航和工作状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 桌面用户反复在 Harness 与网页对话切换时，实际交付什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

给有合法使用权的桌面用户增加两种模式之间的同窗口切换；用原 Harness 面板和独立浏览器作比较。进入时保存原面板，Web 装载失败回原面板。验收时反复进入再退出，以回到同一 Harness 面板与网页状态相互独立作为条件；模式切换与网页账户授权分开确认。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:3-5](https://github.com/xingxingbk-git/dsh-deepseek-chat/blob/18479cb60773673cc5ac3a8efdbaa2570aef5502/cordis.patch.yml#L3-L5)

Cordis 挂载真实 Host 模块。

```text
- insert:
    - id: deepseek-chat
      name: dsh-deepseek-chat
```

**依据 2 · 源码核查**：[src/index.ts:9-16](https://github.com/xingxingbk-git/dsh-deepseek-chat/blob/18479cb60773673cc5ac3a8efdbaa2570aef5502/src/index.ts#L9-L16)

依赖 Typert 与 credentials，实例化控制器。

```text
export const name = 'dsh-deepseek-chat'

/** Host-half entry. Browser UI is declared separately by the `dsh.client` manifest. */
export const inject = ['typert', 'credentials']

export function apply(ctx: Context): void { new DshChatController(ctx)
  ctx.inject(['settings'], child => { child.effect(() => child.settings.configure({ auto: false }, ctx.fiber)) })
}
```

**依据 3 · 源码核查**：[src/server.ts:23-44](https://github.com/xingxingbk-git/dsh-deepseek-chat/blob/18479cb60773673cc5ac3a8efdbaa2570aef5502/src/server.ts#L23-L44)

Host 注册远程协议与 profile 生命周期。

<details>
<summary>查看原文（22行）</summary>

```text
  constructor(ctx: Context) {
    super(ctx, 'dshDeepseekChat')
    // Public launcher-owned metadata, never a Client-selected path or an account login.
    const profile: unknown = ctx.get('profileContext')
    const dir = profile !== null && typeof profile === 'object' && 'dir' in profile
      ? profile.dir : undefined
    const profileId = typeof dir === 'string' && dir.length <= 16_384 && isAbsolute(dir)
      && !dir.includes('\0')
      ? `${WEBSITE_PROFILE_PREFIX}${createHash('sha256').update(resolve(dir), 'utf8').digest('hex')}`
      : null
    this.authority = new AuthorizationAuthority(profileId)
    this.websiteSessions = new WebsiteSessionStore(ctx.credentials, this.authority, profileId,
      (metadata, signal) => this.legacyAccountId(metadata, signal))
    ctx.typert.register(DSH_CHAT_HOST_CONTRIBUTION)
    // An optional public identity can locate this plugin's one old account-keyed grant.
    // Neither DSH sign-out nor an expired DSH grant changes CHAT availability.
    ctx.inject(['deepseekAccount'], child => {
      const account = child.deepseekAccount
      this.legacyAccount = account
      child.effect(() => () => { if (this.legacyAccount === account) this.legacyAccount = undefined })
    })
    ctx.effect(() => () => { this.authority.dispose() }, 'dsh-deepseek-chat profile session lifetime')
```

</details>

**依据 4 · 源码核查**：[src/client.ts:765-782](https://github.com/xingxingbk-git/dsh-deepseek-chat/blob/18479cb60773673cc5ac3a8efdbaa2570aef5502/src/client.ts#L765-L782)

Web 插入主区、本地网页外壳和兼容提示。

<details>
<summary>查看原文（18行）</summary>

```text
    languageObserver?.observe(document.documentElement, {attributes:true,attributeFilter:['lang']})
    if (languageObserver) syncLanguage()
    ctx.slots.inject('main', () => ctx.slots.register({ name: 'main', key: CHAT_PANEL, inject: () => ({ bridge }) }, DshChatChatPanel))
    ctx.slots.inject('sidebar.brand.name', () => ctx.slots.register({ name: 'sidebar.brand.name', priority: -100, inject: () => ({ bridge }) }, DshChatBrandName))
    // Official 0.2.2-rc.3 extension point: the shipped new-session button is
    // wrapped by this HOC slot, so CHAT can keep using it without DOM scraping.
    // The 0.2.2-rc.1 type bundle predates this slot; the runtime contract is
    // checked by DSH itself (hoc slots only exist on 0.2.2-rc.3+).
    ;(ctx.slots as unknown as { inject(name: string, callback: () => () => void): void })
      .inject('sidebar.session.action', () => (
        (ctx.slots as unknown as { register(options: Record<string, unknown>, component: unknown): () => void })
          .register({ name: 'sidebar.session.action', id: 'dsh-deepseek-chat.new-session-action', order: 0, inject: () => ({ bridge }) }, DshChatNewSessionAction)
      ))
    ctx.slots.inject('shell.overlay', () => [
      ctx.slots.register({ name: 'shell.overlay', id: 'dsh-deepseek-chat.website', order: 90, inject: () => ({ bridge, nativeBrowser }) }, DshChatWebSurface),
      ctx.slots.register({ name: 'shell.overlay', id: 'dsh-deepseek-chat.compatibility-toast', order: 95, inject: () => ({ bridge }) }, DshChatCompatibilityToast),
    ])
    const stopMode = mode.subscribe(publish)
```

</details>

**依据 5 · 源码核查**：[src/core/mode.ts:68-95](https://github.com/xingxingbk-git/dsh-deepseek-chat/blob/18479cb60773673cc5ac3a8efdbaa2570aef5502/src/core/mode.ts#L68-L95)

显式记录原面板并在装配失败时恢复。

<details>
<summary>查看原文（28行）</summary>

```text
  select(mode: Mode): boolean {
    if (this.disposed) return false
    if (mode === 'harness') {
      this.leave(true)
      return true
    }
    if (!this.canEnter()) return false
    if (this.state.mode === 'chat') return true
    return this.enter(this.port.readPanel())
  }

  private enter(originalPanel: string | null): boolean {
    this.originalPanel = originalPanel === CHAT_PANEL ? null : originalPanel
    this.transitioning = true
    try {
      this.unmountChat = this.port.mountChatNavigation()
      this.state = { ...this.state, mode: 'chat', error: null }
      this.port.selectPanel(CHAT_PANEL)
      this.publish()
      return true
    } catch (error) {
      this.cleanupNavigation()
      this.state = { ...this.state, mode: 'harness', error: 'CHAT 界面加载失败，已恢复 Harness。' }
      try { this.port.selectPanel(this.originalPanel) } catch { /* Original panel may have unloaded. */ }
      this.publish()
      return false
    } finally {
      this.transitioning = false
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · Host profile、网页会话与原导航如何划界？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

Typert 与 credentials 属 Host 依赖，Host 从 profile 上下文派生自己的作用域；旧账户依赖仅为迁移。Desktop 页面需要明确浏览器能力，打开能力缺失要走兼容提示，网页授权由用户在受支持服务完成。模式控制器在 Host 代次变更时取消旧工作；返回原面板失败时回 Harness 对话区。

#### 证据与依据

**依据 1 · 源码核查**：[src/server.ts:23-44](https://github.com/xingxingbk-git/dsh-deepseek-chat/blob/18479cb60773673cc5ac3a8efdbaa2570aef5502/src/server.ts#L23-L44)

Host 以 profile 为作用域，外部账户相关状态用途独立。

<details>
<summary>查看原文（22行）</summary>

```text
  constructor(ctx: Context) {
    super(ctx, 'dshDeepseekChat')
    // Public launcher-owned metadata, never a Client-selected path or an account login.
    const profile: unknown = ctx.get('profileContext')
    const dir = profile !== null && typeof profile === 'object' && 'dir' in profile
      ? profile.dir : undefined
    const profileId = typeof dir === 'string' && dir.length <= 16_384 && isAbsolute(dir)
      && !dir.includes('\0')
      ? `${WEBSITE_PROFILE_PREFIX}${createHash('sha256').update(resolve(dir), 'utf8').digest('hex')}`
      : null
    this.authority = new AuthorizationAuthority(profileId)
    this.websiteSessions = new WebsiteSessionStore(ctx.credentials, this.authority, profileId,
      (metadata, signal) => this.legacyAccountId(metadata, signal))
    ctx.typert.register(DSH_CHAT_HOST_CONTRIBUTION)
    // An optional public identity can locate this plugin's one old account-keyed grant.
    // Neither DSH sign-out nor an expired DSH grant changes CHAT availability.
    ctx.inject(['deepseekAccount'], child => {
      const account = child.deepseekAccount
      this.legacyAccount = account
      child.effect(() => () => { if (this.legacyAccount === account) this.legacyAccount = undefined })
    })
    ctx.effect(() => () => { this.authority.dispose() }, 'dsh-deepseek-chat profile session lifetime')
```

</details>

**依据 2 · 源码核查**：[src/web-surface.tsx:79-87](https://github.com/xingxingbk-git/dsh-deepseek-chat/blob/18479cb60773673cc5ac3a8efdbaa2570aef5502/src/web-surface.tsx#L79-L87)

显式检测 Desktop Browser 能力。

```text
/** Read only the product's documented origin-scoped Browser capability. */
export function getDesktopBrowserBridge(): DesktopBrowserBridge | undefined {
  const carrier = (globalThis as typeof globalThis & {
    readonly dshDesktop?: { readonly protocolVersion?: number; readonly browser?: DesktopBrowserBridge }
  }).dshDesktop
  const browser = carrier?.protocolVersion === 1 ? carrier.browser : undefined
  return browser !== undefined && typeof browser.acquire === 'function' && typeof browser.release === 'function'
    && typeof browser.onOpenRequested === 'function' ? browser : undefined
}
```

**依据 3 · 源码核查**：[src/core/mode.ts:55-65](https://github.com/xingxingbk-git/dsh-deepseek-chat/blob/18479cb60773673cc5ac3a8efdbaa2570aef5502/src/core/mode.ts#L55-L65)

授权代次改变时取消旧工作。

<details>
<summary>查看原文（11行）</summary>

```text
  updateAuthorization(authorization: ModeAuthorization): void {
    if (this.disposed) return
    const prior = this.state.authorization
    const continuous = authorization.status === 'authorized'
      && prior.status === 'authorized'
      && authorization.accountId === prior.accountId
      && authorization.epoch === prior.epoch
    // A replaced Host generation invalidates its work, without leaving the selected mode.
    if (!continuous && prior.accountId) this.port.cancelAccount(prior.accountId)
    this.state = { ...this.state, authorization }
    this.publish()
```

</details>

**依据 4 · 源码核查**：[src/core/mode.ts:123-138](https://github.com/xingxingbk-git/dsh-deepseek-chat/blob/18479cb60773673cc5ac3a8efdbaa2570aef5502/src/core/mode.ts#L123-L138)

恢复原面板并清理导航。

<details>
<summary>查看原文（16行）</summary>

```text
  private leave(restore: boolean): void {
    if (this.state.mode !== 'chat') return
    this.transitioning = true
    this.state = { ...this.state, mode: 'harness' }
    // Recover the original panel while our own panel still exists. Do not
    // rewrite rightbar visibility/width/tab/fullscreen or a Harness Session.
    try {
      if (restore) this.port.selectPanel(this.originalPanel)
    } catch {
      this.state = { ...this.state, error: '原面板已被移除，已返回 Harness 对话区。' }
      this.port.selectPanel(null)
    } finally {
      this.cleanupNavigation()
      this.transitioning = false
      this.publish()
    }
```

</details>

#### 缺口

- 外部网页实际登录、持久性和目标 Desktop 兼容仍未验证。
  **影响**：无法仅从本地模式入口断言网站状态或原面板恢复。
  **进一步探讨**：用模拟导航、过期状态和能力缺失对照复现退路。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时值得改用同窗口切换？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

未验证假设：反复切换面板时，保持原 Harness 面板可降低找回上下文的耗时。首次需确认 Desktop Browser 版本与 profile；持续需观察网页变化影响和桌面更新，失败需返回原面板，原面板不存在时回 Harness 对话区，再用独立浏览器。离线替身比较每次回归原面板的时间与错误率，区分首次准备、重复切换和故障恢复；均未实测，无需真实账户参与。

#### 证据与依据

**依据 1 · 源码核查**：[src/core/mode.ts:123-138](https://github.com/xingxingbk-git/dsh-deepseek-chat/blob/18479cb60773673cc5ac3a8efdbaa2570aef5502/src/core/mode.ts#L123-L138)

有明确退路的面板恢复策略。

<details>
<summary>查看原文（16行）</summary>

```text
  private leave(restore: boolean): void {
    if (this.state.mode !== 'chat') return
    this.transitioning = true
    this.state = { ...this.state, mode: 'harness' }
    // Recover the original panel while our own panel still exists. Do not
    // rewrite rightbar visibility/width/tab/fullscreen or a Harness Session.
    try {
      if (restore) this.port.selectPanel(this.originalPanel)
    } catch {
      this.state = { ...this.state, error: '原面板已被移除，已返回 Harness 对话区。' }
      this.port.selectPanel(null)
    } finally {
      this.cleanupNavigation()
      this.transitioning = false
      this.publish()
    }
```

</details>

**依据 2 · 源码核查**：[src/web-surface.tsx:79-87](https://github.com/xingxingbk-git/dsh-deepseek-chat/blob/18479cb60773673cc5ac3a8efdbaa2570aef5502/src/web-surface.tsx#L79-L87)

可对照无原生能力分支。

```text
/** Read only the product's documented origin-scoped Browser capability. */
export function getDesktopBrowserBridge(): DesktopBrowserBridge | undefined {
  const carrier = (globalThis as typeof globalThis & {
    readonly dshDesktop?: { readonly protocolVersion?: number; readonly browser?: DesktopBrowserBridge }
  }).dshDesktop
  const browser = carrier?.protocolVersion === 1 ? carrier.browser : undefined
  return browser !== undefined && typeof browser.acquire === 'function' && typeof browser.release === 'function'
    && typeof browser.onOpenRequested === 'function' ? browser : undefined
}
```

#### 缺口

- 首次装载耗时、持续兼容维护和恢复时间均未知。
  **影响**：缺少真实切换测量，团队采用节省无从证实。
  **进一步探讨**：用合成面板和假网页做三种故障分支，测原面板回归率及耗时。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

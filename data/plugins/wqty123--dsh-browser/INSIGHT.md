# dsh-builtin-browser

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[014205d](https://github.com/wqty123/dsh-browser/tree/014205dd44c654284b1e9a8ae3e60da8d1ccd73b)

<!-- BEGIN META -->
[![GitHub ★ 218](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=218&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/wqty123/dsh-browser) [![npm 30d 34,363](https://img.shields.io/static/v1?label=npm+30d&message=34%2C363&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-builtin-browser) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-builtin-browser)
<!-- END META -->

> **功能**：在 DSH 对话中提供浏览器导航、页面操作、网页引用、人工接手和可选远程观看。

> **亮点**：把浏览器接手和引用组织到当前 DSH 会话，记录引用属主和来源，在载体不满足条件时返回解释。[Q01](#research-q01)

> **主要限制**：画面虽走认证和逐帧开关仍可能暴露已登录页面。密码库有不同的密钥保护档位，坏补丁规格跳过也不代表特定宿主可用。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 相对于手工浏览与复制，当前对话中如何实际完成导航、保存证据和人工接手？](#detail-section-11)
  - [Q02 · 远程只读画面、浏览载体和凭据保管在什么权限范围内？](#detail-section-12)
  - [Q03 · 1.2.1 的规格与打包修复解决什么，宿主兼容和载体切换怎样回退？](#detail-section-13)
  - [Q04 · 最小试用的权限和验收是什么，哪些共享提示尚值得验证？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合在 DSH 中反复访问公开网页并把选区作为可回查依据、遇到不合格操作需要人工接手的用户。

手工操作独立浏览器，自己保存页面引用、归属与结果，再复制进当前任务。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 工具与载体 | 执行页面浏览与交互 | 依赖宿主和指定可用载体 |
| 引用 | 将保存的页面片段加入属主草稿 | 需要引用对象和可用适配器 |
| 人工接手 | 接管同一会话浏览 | 必须有可见且已连接的目标 |
| 远程观看 | 检查会话当前画面 | 需配对、同源且主动开启，画面可能敏感 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与可用浏览器载体 | 核心 | 运行浏览工具与界面 | 按明确原因排查，回到普通浏览器 |
| Web server、配对和同源请求 | 远程观看需要 | 授权帧与会话列表 | 拒绝或不注册 |
| 适合的桌面与 OS 密钥能力 | 本地凭据按需 | 保护凭据和接手环境 | 复核实际后端或保持禁用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户用隔离 profile 选择载体 | 验证实际使用组件及来源 |
| 2 | 用户在公开页面测试导航、接手与引用 | 检查所有结果都归正确会话 |
| 3 | 用户验证关闭和撤销 | 关闭后确认有关画面、标签及授权状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 运行时、缓存及磁盘 | 准备隔离载体与宿主 | 实际准备时间未测 |
| 持续 | 浏览进程、网页缓存与预览带宽 | 核实来源和接手范围 | 占用与权限因环境而异 |
| 恢复 | 进程重启或载体准备 | 回读退出和资料状态 | 未运行验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 任务接手 | 按属主选择实际可用载体 | 真实并发、多端兼容 |
| 引用回查 | 归属、内容摘要与证据入草稿 | 页面改版及准确性 |
| 远程观看 | 单帧和逐请求设置检查 | 不同用户访问边界 |

> **思考**：画面虽走认证和逐帧开关仍可能暴露已登录页面。密码库有不同的密钥保护档位，坏补丁规格跳过也不代表特定宿主可用。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把浏览器接手和引用组织到当前 DSH 会话，记录引用属主和来源，在载体不满足条件时返回解释。[Q01](#research-q01)

工具与载体分开注册，坏规格按项跳过，打包对空文件设前置检查；接管前按当前实际载体复查。[Q01](#research-q01) [Q03](#research-q03) 凭据系统辅助命令抢先关闭输入时由运行器按进程结果或输入错误结算。[Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

画面虽走认证和逐帧开关仍可能暴露已登录页面。密码库有不同的密钥保护档位，坏补丁规格跳过也不代表特定宿主可用。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先对照两个隔离会话的公开资料、浏览器归属与引用，验证停用再考虑查看。误接手、共享或落点无法核实则退回独立浏览器。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持载体选择、起始挂载、引用插入、观看和规格容错；未运行宿主、浏览器及包发布流程。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、CHANGELOG.md、src/tool-browser/index.ts、src/browser-electron/entry.ts、src/browser-electron/preview-route.ts、src/browser-reference/service-operations.ts、src/browser-reference/store.ts、src/browser-electron/credential-vault-route.ts、src/host/credential-vault.ts、dsh-host-patch/spec-load.mjs、scripts/pack.mjs、src/host/process-runner.ts、tests/process-runner.test.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码包括工具、provider、引用、观看、凭据保护形态及打包恢复；其它站点、桌面宿主补丁、实际安装与退出未运行。
- 下一步：选择公开页面和脱敏测试号，复查跨会话引用、指定载体缺失、观看关停与版本兼容。[Q04](#research-q04)

**分析版本**

- **仓库**：[wqty123/dsh-browser](https://github.com/wqty123/dsh-browser)
- **版本号**：1.2.1（[固定提交 014205d](https://github.com/wqty123/dsh-browser/tree/014205dd44c654284b1e9a8ae3e60da8d1ccd73b)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

共享前并列会话、当前载体及到期状态，引用处说明源页和保存内容的关系，可能降低误开与误归因。[Q04](#research-q04)

选择公开页面和脱敏测试号，复查跨会话引用、指定载体缺失、观看关停与版本兼容。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 64 | 8714 | 7493 | 954 | — |
| .md | source | 39 | 5949 | — | — | 106878 |
| .js | source | 1 | 1427 | 1022 | 377 | — |
| .cjs | source | 3 | 375 | 327 | 35 | — |
| .ts | test | 36 | 5569 | 4906 | 342 | — |
| .ts | source | 266 | 59512 | 44874 | 11663 | — |
| .tsx | test | 9 | 2342 | 2183 | 53 | — |
| .tsx | source | 11 | 1846 | 1599 | 148 | — |
| .mjs | test | 288 | 45800 | 39883 | 3941 | — |
| .mjs | example | 15 | 1458 | 1275 | 133 | — |
| .md | example | 3 | 43 | — | — | 391 |
| .cjs | example | 5 | 533 | 524 | 10 | — |
| .ts | example | 3 | 121 | 116 | 1 | — |
| .js | example | 1 | 121 | 116 | 0 | — |
| .tsx | example | 1 | 26 | 25 | 1 | — |
| .cjs | test | 1 | 41 | 39 | 2 | — |
| .mts | source | 1 | 20 | 19 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/wqty123/dsh-browser/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 45](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=45&color=737b86&logo=github)](https://github.com/wqty123/dsh-browser/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 43](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=43&color=737b86&logo=github)](https://github.com/wqty123/dsh-browser/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：浏览怎样留在正确 DSH 会话并形成可回查材料，载体、权限及坏包条件何时会阻断它？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 相对于手工浏览与复制，当前对话中如何实际完成导航、保存证据和人工接手？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

需要在对话中浏览多页并把依据送回任务的人，可由宿主实际注册工具及 browser provider。工具状态为每个 apply 建立，载体接管目标从当前 provider 按 owner 取得，并重新检查连接状态；显式选 Chrome 或 Edge 不会在找不到客户端时悄悄转成另一套侧栏，主流程仍可报告缺少载体。无可用可见窗口时，自动化浏览还可能可用，但人工接手需要换到可见会话并确认其标签。

与手动复制相比，新增引用路径先查保存的引用对象，再从该对象获取 owner 会话，找不到资料、适配器或属主就不插入；适配器拒绝也有独立状态。引用仓库存有摘要来验证对象所绑来源和内容，用户可以用已保存条目回查，即便网页之后改动，在终稿中也应区分原始页面当下与旧摘录。当前源码能支持这种任务交接机制，不能由此推断网站选择、内容提取及双人接手均可靠。

#### 证据与依据

**依据 1 · 源码核查**：[src/tool-browser/index.ts:96-110](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/tool-browser/index.ts#L96-L110)

工具状态按应用上下文创建。

<details>
<summary>查看原文（15行）</summary>

```text
export function apply(ctx: Context, config: Config = {}): void {
  const timeoutMs = config.timeoutMs ?? TOOL_DEFAULT_TIMEOUT_MS
  const surface = config.surface ?? 'core'
  const maxWaitMs = maxWaitFor(timeoutMs)
  const maxFillFields = MAX_FILL_FIELDS
  // Per-context state: sessions, in-flight opens, and the restriction are
  // scoped to THIS plugin apply, so parallel contexts never share sessions
  // or leak restrictions into each other.
  const state = createState()
  const takeovers = new BrowserTakeovers()
  installTakeovers(ctx, takeovers)
  liveStates.add(state)
  ctx.effect(() => () => { liveStates.delete(state) })
  // Re-apply resets the restriction: an omitted allowedActions lifts it.
  state.configRestrictedTo = config.allowedActions !== undefined ? [...config.allowedActions] : undefined
```

</details>

**依据 2 · 源码核查**：[src/tool-browser/index.ts:166-174](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/tool-browser/index.ts#L166-L174)

实际工具注册与冲突反馈。

```text
  const registerCatalogTool = (name: string): void => {
    const definition = catalog.get(name)
    if (definition === undefined || registrations.has(name)) return
    try {
      const dispose = ctx.tools.register(definition as unknown as ReturnType<typeof defineTool>)
      registrations.set(name, typeof dispose === 'function' ? dispose as () => void : () => {})
      registrationSignatures.set(name, projectionKey(name))
    } catch (error) {
      registrationWarning(name, error)
```

**依据 3 · 源码核查**：[src/browser-electron/entry.ts:389-413](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-electron/entry.ts#L389-L413)

注册载体，接手目标按 owner 和当前载体可用性选择。

<details>
<summary>查看原文（25行）</summary>

```text
    carrierHistory.push({ reason: note, at: Date.now() })
    if (carrierHistory.length > 8) carrierHistory.shift()
    const previous = adoptedCarrier
    try {
      unregister()
      unregister = ctx.browser.registerBrowserProvider(trackProvider(createProvider(host)))
      adoptedCarrier = host
      unregisterTakeover()
      if (isPreferredCarrier(host)) {
        const provider = referenceProvider!
        unregisterTakeover = registerCarrierTakeover(ctx.browser, owner => provider.takeoverTargets(owner).map(target => ({
          ...target, connected: () => adoptedCarrier === host && host.connectedView(target.tabId),
        })))
        void host.refreshStatus()
      } else if (host instanceof SystemBrowserViewHost) {
        const provider = referenceProvider!
        unregisterTakeover = registerCarrierTakeover(ctx.browser, owner => provider.takeoverTargets(owner).map(target => ({
          ...target, connected: () => adoptedCarrier === host && host.connectedView(target.tabId),
          // A headless session is alive but has no window to hand over. Saying why beats falling back:
          // a silent sidebar tab made the person act on an unrelated page (issue #103), and a bare
          // "no target" made the caller retry a takeover that cannot succeed (issue #115).
          unavailableReason: () => adoptedCarrier === host && host.headlessView(target.tabId)
            ? 'Browser takeover needs a visible window, but this Chrome/Edge session is running headless. Launch it with a window (browser.headless = windowed) and retry.'
            : undefined,
        })), { exclusive: false })
```

</details>

**依据 4 · 源码核查**：[src/browser-electron/entry.ts:519-534](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-electron/entry.ts#L519-L534)

显式浏览器和侧栏选择分流。

<details>
<summary>查看原文（16行）</summary>

```text
  // Naming a browser is a decision about which one to use, so it also decides whether the
  // desktop sidebar may take over. Skipping discovery for an explicit choice is what makes
  // that choice real — otherwise a user who picked Chrome would silently get the sidebar,
  // and a user who picked a browser that is not installed would never see the explanation
  // written for exactly that case, because the sidebar would quietly replace it.
  if (channel !== 'chrome' && channel !== 'edge') {
    if (config.viewHost !== undefined) {
      if (adoptedCarrier !== config.viewHost) adopt(config.viewHost as ElectronBrowserViewHost, 'using the composition-provided sidebar carrier', choice)
    } else if (!(adoptedCarrier instanceof SidebarOnlyHost)) adopt(requiredSidebar(), 'using only the selected DSH sidebar', choice)
    return
  }
    const detected = detectBrowser(channel)
    if (detected === undefined) {
        const missing = new MissingSystemBrowserHost(channel, searchSummary(channel))
        adopt(settings.get().browser.systemProfile === 'user' ? new PreferredBrowserViewHost(channel, missing) : missing,
          `the selected ${channel} is not installed — commands will explain how to fix it`)
```

</details>

**依据 5 · 源码核查**：[src/browser-reference/service-operations.ts:8-22](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-reference/service-operations.ts#L8-L22)

引用按保存的属主会话应用到草稿。

<details>
<summary>查看原文（15行）</summary>

```text
export async function insertReferenceIntoDraft(
  store: ReferenceStore,
  adapter: BrowserReferenceDraftAdapter | undefined,
  referenceId: string,
): Promise<{ readonly ok: boolean; readonly reason?: string }> {
  const reference = store.get(referenceId)
  if (reference === undefined) return { ok: false, reason: 'reference-not-found' }
  if (adapter === undefined) return { ok: false, reason: 'draft-adapter-unavailable' }
  const sessionId = reference.owner.sessionId
  if (sessionId === undefined || sessionId === '') return { ok: false, reason: 'reference-has-no-session' }
  try {
    const result = await adapter.insertReference(reference, { sessionId, focus: false })
    return result.applied ? { ok: true } : { ok: false, reason: result.reason ?? 'draft-adapter-refused' }
  } catch (error) {
    return { ok: false, reason: String(error instanceof Error ? error.message : error) }
```

</details>

**依据 6 · 源码核查**：[src/browser-reference/store.ts:51-55](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-reference/store.ts#L51-L55)

摘要范围含属主、来源和部件。

```text
 */
export function manifestHashOf(reference: Omit<BrowserReference, 'manifestHash'> | BrowserReference): string {
  const { version, provider, referenceId, owner, provenance, source, parts } = reference
  return createHash('sha256').update(canonicalJson({ version, provider, referenceId, owner, provenance, source, parts })).digest('hex')
}
```

#### 缺口

- 未在真实宿主对照两个并发会话、引用页改版及不可见载体
  **影响**：无法量化跨会话误用和人工确认成本
  **进一步探讨**：以双会话公开资料测试对话归属、接手与源状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 远程只读画面、浏览载体和凭据保管在什么权限范围内？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

远程观看设置是宿主侧开关，只有 Web server 与 browser 同时注入时才注册会话列表和逐帧路由。两条都用宿主 auth required 并接配对包装；逐帧处理再校验同源、开关及会话存在。不共享时返回拒绝，画面不可用返回可重试的暂停状态，成功图片避免缓存。列表只提供 ID，而只读图像仍可能包含登录内容，不能把只看图等同于低敏感或细粒度访问控制；本轮没有验证各个已配对客户端能看哪些会话。

单独的凭据保管库路由有同源与本地直连约束，列表只呈现元数据和保护级别，填充需要界面发起的用户动作，并在库内按当前来源匹配。保护级别可以是操作系统保管服务，也可以回退普通主密钥文件，密文值在两种情况下都有但强度边界不同。区分同源/配对、工作区 owner 和实际网站来源这几层资料，现场用户仍要查到自己的载体与保护类型再允许真实登录。

操作系统辅助命令的退出码与活动浏览器载体是两个核验面，当前修订的错误处理作用于前者，即便浏览导航正常也要单独核实凭据接下来实际存在哪一类后端。

#### 证据与依据

**依据 1 · 源码核查**：[src/browser-electron/entry.ts:587-618](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-electron/entry.ts#L587-L618)

来源列表和帧在宿主启用配对认证注册。

<details>
<summary>查看原文（32行）</summary>

```text
  function installPreviewRoute(ctx: Context, settings: SettingsStore): void {
    const injectPreview = (ctx as unknown as {
      inject?: (deps: readonly string[], callback: (host: WebServerHost) => void) => void
    }).inject
    if (typeof injectPreview !== 'function') return
    try {
      injectPreview(['webServer', 'browser'], (host) => {
        if (process.versions.electron === undefined) {
          host.effect(() => registerWebPanelManualNavigation())
        }
        const browser = (ctx as unknown as { browser?: PreviewBrowser }).browser
        if (browser === undefined) return
        host.effect(() => host.webServer.register({
          kind: 'exact',
          path: PREVIEW_ROUTE,
          auth: 'required',
          handler: paired(ctx, (request, response) => handlePreviewFrame(request, response, settings, browser)),
        }, 'dsh-builtin-browser: live view frame'))
        // The Web sidebar's iframe has no handle into a cross-origin guest, so the guest is served
  // through this prefix instead: same origin, readable, injectable. See guest-route.ts.
  installSurfaceCoordinationRoutes(host, ctx, { settings, adoptedCarrier: () => adoptedCarrier })
  // The guest proxy is registered by the root line (see src/web-guest.ts): on web the Electron line can be disabled.
  // The list the panel needs before it can build a frame URL at all: session ids only.
        host.effect(() => host.webServer.register({
          kind: 'exact',
          path: PREVIEW_SESSIONS_ROUTE,
          auth: 'required',
          handler: paired(ctx, (request, response) => handlePreviewSessions(request, response, settings, browser)),
        }, 'dsh-builtin-browser: live view sessions'))      })
    } catch {
      // No web server on this surface: watching is simply unavailable, and nothing else changes.
    }
```

</details>

**依据 2 · 源码核查**：[src/browser-electron/preview-route.ts:72-94](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-electron/preview-route.ts#L72-L94)

仅返回可看的会话 ID，开关关闭返回空。

<details>
<summary>查看原文（23行）</summary>

```text
export async function handlePreviewSessions(
  request: IncomingMessage,
  response: ServerResponse,
  settings: PreviewSettings,
  browser: PreviewBrowser,
): Promise<void> {
  if (request.method !== 'GET') {
    replyJson(response, 405, { error: 'method-not-allowed' })
    return
  }
  if (!sameOrigin(request)) {
    replyJson(response, 403, { error: 'not-same-origin' })
    return
  }
  if (settings.get().remoteView.enabled !== true) {
    // An empty list rather than a refusal: the panel asks this before it knows whether sharing is
    // on, and "nothing to watch" is the honest answer to give a client that is not allowed to watch.
    replyJson(response, 200, { enabled: false, sessions: [] })
    return
  }
  const sessions = browser.watchableSessions?.() ?? []
  replyJson(response, 200, { enabled: true, sessions: [...sessions] })
}
```

</details>

**依据 3 · 源码核查**：[src/browser-electron/preview-route.ts:109-143](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-electron/preview-route.ts#L109-L143)

逐请求检查目标、同源和设置。

<details>
<summary>查看原文（35行）</summary>

```text
export async function handlePreviewFrame(
  request: IncomingMessage,
  response: ServerResponse,
  settings: PreviewSettings,
  browser: PreviewBrowser,
): Promise<void> {
  if (request.method !== 'GET') {
    replyJson(response, 405, { error: 'method-not-allowed' })
    return
  }
  // The host's own pages only. A live browser frame can contain a CAPTCHA or logged-in content, so
  // the endpoint is not something a cross-origin page may pull even with the switch on.
  if (!sameOrigin(request)) {
    replyJson(response, 403, { error: 'not-same-origin' })
    return
  }
  // The host's consent, checked per request rather than cached: switching sharing off must take
  // effect on the next frame, not on the next restart.
  if (settings.get().remoteView.enabled !== true) {
    replyJson(response, 403, { error: 'remote-view-disabled' })
    return
  }
  const url = new URL(request.url ?? '/', URL_PARSE_BASE)
  const session = url.searchParams.get('session') ?? ''
  if (session === '') {
    replyJson(response, 400, { error: 'session-required' })
    return
  }
  // A session the plugin did not hand out is not a session. This is the only identifier a caller
  // may supply; no carrier handle, view id, port or CDP target is accepted anywhere.
  if (!browser.exists(session)) {
    replyJson(response, 404, { error: 'no-such-session' })
    return
  }
  try {
```

</details>

**依据 4 · 源码核查**：[src/browser-electron/preview-route.ts:154-177](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-electron/preview-route.ts#L154-L177)

时效、缓存和暂停状态。

<details>
<summary>查看原文（24行）</summary>

```text
    if (bytes.length === 0) {
      replyJson(response, 503, { error: 'preview-unavailable', retryable: true })
      return
    }
    response.writeHead(200, {
      'content-type': mime,
      'content-length': bytes.length,
      // A frame is a moment, never a cached answer: replaying the last one would show the viewer a
      // picture that claims to be live.
      'cache-control': 'no-store, private',
      'x-content-type-options': 'nosniff',
      'cross-origin-resource-policy': 'same-origin',
      'x-captured-at': String(Date.now()),
    })
    response.end(bytes)
  } catch (error) {
    // BROWSER_PREVIEW_UNAVAILABLE is the expected "cannot draw this right now" (hidden or minimized
    // window, capture timeout). Anything else is still a refusal to serve an image, and the viewer
    // treats both the same way: show paused, do not retry in a tight loop.
    const code = (error as BrowserError)?.code
    replyJson(response, 503, {
      error: code === 'BROWSER_PREVIEW_UNAVAILABLE' ? 'preview-unavailable' : 'capture-failed',
      retryable: true,
    })
```

</details>

**依据 5 · 源码核查**：[src/browser-electron/credential-vault-route.ts:74-99](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-electron/credential-vault-route.ts#L74-L99)

凭据接口同时要求同源与本地直连。

<details>
<summary>查看原文（26行）</summary>

```text
  request: IncomingMessage,
  response: ServerResponse,
  openVault: () => Promise<CredentialVault> = () => openCredentialVault(),
): Promise<void> {
  const method = request.method ?? 'GET'
  if (!sameOrigin(request, method !== 'GET') || !isDirectLoopback(request)) {
    reply(response, 403, { ok: false, error: 'cross-origin request refused' })
    return
  }
  try {
    const vault = await openVault()
    if (method === 'GET') {
      const url = new URL(request.url ?? '/', URL_PARSE_BASE)
      const origin = url.searchParams.get('origin') ?? undefined
      reply(response, 200, { ok: true, credentials: vault.list(origin), protection: vault.protection() })
      return
    }
    if (method !== 'POST') {
      response.writeHead(405, { allow: 'GET, POST' })
      response.end()
      return
    }

    const body = await readJsonBody<CredentialActionBody>(request, 16 * 1024)
    if (['add', 'update', 'remove'].includes(String(body.action)) && !chromeReferer(request)) {
      reply(response, 403, { ok: false, error: 'credential changes require the browser chrome' })
```

</details>

**依据 6 · 源码核查**：[src/host/credential-vault.ts:480-502](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/host/credential-vault.ts#L480-L502)

实际暴露的保管密钥级别与文件退化。

<details>
<summary>查看原文（23行）</summary>

```text
  protection(): VaultProtectionInfo {
    const protector = this.currentProtector()
    const descriptions = {
      'windows-dpapi': ['Windows DPAPI', 'os-user'],
      'macos-keychain': ['macOS Keychain', 'os-login'],
      'linux-secret-service': ['Linux Secret Service', 'os-login'],
      'electron-safe-storage': ['Electron safeStorage', 'os-login'],
      'file-key': ['Owner-only key file', 'file-only'],
    } as const
    const [displayName, securityLevel] = descriptions[protector.kind]
    return {
      backend: protector.kind,
      displayName,
      securityLevel,
      available: true,
      migrationRecommended: protector.kind === 'file-key',
      ...(protector.kind === 'file-key' && this.#protectionFallbackReason !== undefined ? { reason: this.#protectionFallbackReason } : {}),
      file: this.#file,
      ...(protector.kind === 'file-key' ? {
        keyFile: this.#keyFile,
        warning: 'Passwords are encrypted, but the master key is an owner-only file rather than an OS keychain item.',
      } : {}),
    }
```

</details>

**依据 7 · 源码核查**：[src/host/credential-vault.ts:602-610](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/host/credential-vault.ts#L602-L610)

选择身份证和当前网站来源均需匹配。

```text
  async use(id: string, originInput: string): Promise<{ id: string; origin: string; username: string; password: string }> {
    return await withSharedFileLock(this.#file, () => {
      this.reload()
      const origin = canonicalOrigin(originInput)
      const index = this.#entries.findIndex(entry => entry.id === id)
      if (index < 0) throw new Error('credential not found')
      const entry = this.#entries[index]
      if (entry.origin !== origin) throw new Error('credential origin does not match the current page')
      const password = decryptSecret(this.#key, entry.secret)
```

#### 缺口

- 未跑配对撤销、多个用户或操作系统保管后端
  **影响**：不能确认隔离、撤销时效或密码填充行为
  **进一步探讨**：使用非真实凭据及多测试连接，核对误选会话和削弱保护时的提示

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 1.2.1 的规格与打包修复解决什么，宿主兼容和载体切换怎样回退？

**研究主题**：工程质量与复用、效果与总成本、功能与机制

#### 完整回答

作者把 1.2.0 某些发布规格截断描述为模块加载就失败，手中的 1.2.1 固定源码改成逐项读取，对缺失、空字节、无效压缩、解析错误返回 undefined。集合只有合法读取的项进入，其余历史规格不会在加载期一起炸掉，但缺那个规格的特定宿主补丁仍可能不可用。打包前扫描工作树中的发布暂存目标，见空文件直接报错；这减少同类坏包出货，仍不能当成当前 npm 包已安装或补丁与目标二进制相符的证明。

用户显式选独立 Electron 会后台准备运行时，进度与就绪管理可触发刷新，下载并未由包安装静默启动。默认侧栏走明确的侧栏要求，显式浏览器找不到有自己的报告。较早的 provider 切换来迟时按选择代次清理过期载体，返回 UI 也要重验当前 provider 是否接手目标。首次开销包括运行时、Profile 和可选宿主适配，持续开销是浏览进程和观看帧，故障时花在检查绑定、重试、退出和回读，数值未测。

固定提交 014205d 相对直接父提交 18c172e 新增了短时辅助进程的公共运行器。它先给子进程标准输入注册错误监听，再写输入并结束管道；输入端提前关闭产生的 EPIPE 被识别，判决延至子进程关闭时。退出码为零返回收集的标准输出，非零带有标签、退出码和截短的标准错误，其他输入错误仍优先拒绝，spawn 自身报错也直接拒绝。这不会保证子进程实际上消费了输入，只让上层收到结果或可分类失败而不是未处理的标准输入异常。经过调用点核查，当前新增运行器服务于凭据库的 Windows PowerShell 保护和 Linux Secret Service 查询、保存，并未替换所有浏览器载体进程。操作系统保护初始化有诊断与退路，此处修复不能当作所有载体启动故障消失，仍应回读实际保护类型；作者测试覆盖短子进程的正常输入与提前非零退出，本轮未执行。

#### 证据与依据

**依据 1 · 源码核查**：[CHANGELOG.md:5-11](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/CHANGELOG.md#L5-L11)

发布方描述故障与测试，未作独立运行事实。

```text
## 1.2.1（2026-12-01）— 修复 npm 1.2.0 的宿主补丁规格 0 字节

- **1.2.0 的发布包里 5 个 alpha3 宿主补丁规格是 0 字节**（`v023-alpha3-revision1/2/3/4/6.json.gz`）。`apply.mjs` 在模块加载期 `gunzipSync` 它们，抛 `Z_BUF_ERROR`，`browser-electron` 的 fiber 因此从未激活，载体整体失效，任何浏览器工具都报 `no browser provider is registered`（issue #188）。
- **规格加载改为容错**：新增 `dsh-host-patch/spec-load.mjs`，逐个读取规格；缺失、空文件、损坏的 gzip 都被跳过，只丢那一条修订，载体照常启动。
- **出包前拒绝空文件**：`scripts/pack.mjs` 现在会扫描暂存树，任何 0 字节文件都会让打包失败并列出路径——同类的截断不会再进到 npm。
- **`.gitattributes` 给 `*.gz` 标注 `binary`**，避免文本归一化把二进制规格当成文本处理。
- 回归测试：`tests/host-patch-spec-load.test.mjs`（含"某个修订 0 字节时 `apply.mjs` 仍能 import"）、`tests/pack-consumer-paths.test.mjs`（空文件被报出）。
```

**依据 2 · 源码核查**：[dsh-host-patch/spec-load.mjs:20-43](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/dsh-host-patch/spec-load.mjs#L20-L43)

损坏或缺失规格的实际跳过行为。

<details>
<summary>查看原文（24行）</summary>

```text
export function readSpec(url, options = {}) {
  try {
    const bytes = fs.readFileSync(url)
    if (bytes.length === 0) return undefined
    const text = options.gzip === true ? gunzipSync(bytes).toString('utf8') : bytes.toString('utf8')
    const parsed = JSON.parse(text)
    return options.extra === undefined ? parsed : Object.assign(parsed, options.extra)
  } catch { return undefined }
}

/**
 * Read a list of specs, dropping the ones that could not be read.
 * @param urls - files to read, in order.
 * @param options - shared options for {@link readSpec}.
 * @returns the readable specs, in the order given.
 */
export function readSpecs(urls, options = {}) {
  const specs = []
  for (const url of urls) {
    const spec = readSpec(url, options)
    if (spec !== undefined) specs.push(spec)
  }
  return specs
}
```

</details>

**依据 3 · 源码核查**：[scripts/pack.mjs:132-142](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/scripts/pack.mjs#L132-L142)

暂存树打包前拒绝空文件。

<details>
<summary>查看原文（11行）</summary>

```text
  const staging = mkdtempSync(join(tmpdir(), 'dsh-browser-pack-'))
  try {
    copyCheckout(ROOT, staging)
    const manifest = JSON.parse(readFileSync(join(ROOT, 'package.json'), 'utf8'))
    const { manifest: staged } = stagePublishManifest(manifest)
    writeFileSync(join(staging, 'package.json'), `${JSON.stringify(staged, null, 2)}\n`, 'utf8')
    const missing = missingConsumerPaths(staging)
    if (missing.length > 0) throw new Error(`staged package is missing ${missing.join(', ')}`)
    const empty = zeroByteFiles(staging)
    if (empty.length > 0) throw new Error(`staged package contains empty files: ${empty.join(', ')}`)
    const packed = spawnSync(process.platform === 'win32' ? 'npm.cmd' : 'npm', ['pack', '--json'], { cwd: staging, encoding: 'utf8', shell: process.platform === 'win32' })
```

</details>

**依据 4 · 源码核查**：[src/browser-electron/entry.ts:380-395](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-electron/entry.ts#L380-L395)

迟到选择的过期清理及 provider 换绑。

<details>
<summary>查看原文（16行）</summary>

```text
  const adopt = (host: ElectronBrowserViewHost, note: string, choice = carrierChoice): void => {
    if (disposed || choice !== carrierChoice) {
      try { host.dispose?.() } catch { /* a stale result must not escape its retry */ }
      return
    }
    // This guard used to make the FIRST choice final, disposing anything that arrived later. That
    // is right against two carriers racing in, and exactly wrong for a user changing the setting:
    // `chooseCarrier` runs again on purpose, and a refusal here is indistinguishable from the
    // write having done nothing. The previous carrier is now released by the replacement instead.
    carrierHistory.push({ reason: note, at: Date.now() })
    if (carrierHistory.length > 8) carrierHistory.shift()
    const previous = adoptedCarrier
    try {
      unregister()
      unregister = ctx.browser.registerBrowserProvider(trackProvider(createProvider(host)))
      adoptedCarrier = host
```

</details>

**依据 5 · 源码核查**：[src/browser-electron/entry.ts:490-516](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-electron/entry.ts#L490-L516)

运行时准备在用户显式选择，异步记录进度。

<details>
<summary>查看原文（27行）</summary>

```text
  const channel = settings.get().browser.channel
  if (channel === 'electron') {
    const profileRoot = join(dshHome(), BROWSER_PROFILE_DIR)
    adoptLegacyProfileRoot(profileRoot)
    const persist = settings.get().cookies.persist
    const ephemeralDir = persist ? undefined : join(profileRoot, ephemeralProfileName('electron', randomUUID()))
    if (!persist && ephemeralDir !== undefined) {
      sweepAbandonedEphemeralProfiles(profileRoot, 'electron')
      claimEphemeralProfile(ephemeralDir)
    }
    // Selecting the standalone carrier is the user's explicit opt-in to the one-time runtime
    // download. Start it here rather than inside package installation: install-time scripts are
    // blocked by pnpm and must never decide whether the plugin itself installs (issue #41), but
    // merely registering the carrier must not leave the runtime forever unprepared either (issue
    // #106). The attempt is shared per process and never blocks carrier registration; readiness
    // reports its progress and the panel's prepare button remains the explicit retry path.
    void provisionElectronInBackground(
      message => ctx.logger?.info?.(`dsh-builtin-browser: ${message}`),
    ).then(result => {
      if (result.status === 'ready' || result.status === 'present') {
        notifyCompatibilityFactsChanged()
        if (adoptedCarrier instanceof RemoteElectronViewHost) adoptedCarrier.refreshAvailability()
      }
    })
    ;(globalThis as unknown as Record<string, unknown>).__dshBrowserCarrier = 'standalone-electron'
    adopt(new RemoteElectronViewHost(defaultHostMainPath(), undefined, undefined, ephemeralDir),
      `will drive the standalone Electron browser window (on-demand runtime${persist ? '' : ', ephemeral profile'})`, choice)
```

</details>

**依据 6 · 源码核查**：[src/host/process-runner.ts:10-38](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/host/process-runner.ts#L10-L38)

延迟处理提前关闭，区分其他输入错误、spawn 与 close。

<details>
<summary>查看原文（29行）</summary>

```text
export function runProcess(command: string, args: readonly string[], input: Buffer, options: ProcessRunnerOptions = {}): Promise<Buffer> {
  return new Promise((resolve, reject) => {
    const child = spawn(command, [...args], {
      stdio: ['pipe', 'pipe', 'pipe'],
      windowsHide: options.windowsHide === true,
    })
    const stdout: Buffer[] = []
    const stderr: Buffer[] = []
    let inputError: Error | undefined
    child.stdout.on('data', chunk => stdout.push(Buffer.from(chunk)))
    child.stderr.on('data', chunk => stderr.push(Buffer.from(chunk)))
    child.stdin.on('error', error => {
      if ((error as NodeJS.ErrnoException).code !== 'EPIPE') inputError ??= error
    })
    child.on('error', reject)
    child.on('close', code => {
      if (inputError !== undefined) {
        reject(inputError)
        return
      }
      if (code === 0) {
        resolve(Buffer.concat(stdout))
        return
      }
      const detail = Buffer.concat(stderr).toString('utf8').slice(0, options.stderrLimit ?? 200)
      reject(new Error(`${options.label ?? command} exited with ${code}: ${detail}`))
    })
    child.stdin.end(input)
  })
```

</details>

**依据 7 · 源码核查**：[src/host/credential-vault.ts:80-85](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/host/credential-vault.ts#L80-L85)

Windows 凭据保护辅助进程接入。

```text
function powerShell(script: string, input: Buffer): Promise<Buffer> {
  return runProcess('powershell.exe', ['-NoLogo', '-NoProfile', '-NonInteractive', '-Command', script], input, {
    windowsHide: true,
    label: 'powershell',
    stderrLimit: 200,
  })
```

**依据 8 · 源码核查**：[src/host/credential-vault.ts:96-105](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/host/credential-vault.ts#L96-L105)

实际调用与 Linux Secret Service 辅助进程。

<details>
<summary>查看原文（10行）</summary>

```text
  const output = await powerShell(script, Buffer.from(data.toString('base64'), 'utf8'))
  return Buffer.from(output.toString('utf8').trim(), 'base64')
}

function runSecretTool(args: readonly string[], input?: string): Promise<Buffer> {
  return runProcess('secret-tool', args, Buffer.from(input === undefined ? '' : input + '\n', 'utf8'), {
    label: 'secret-tool',
    stderrLimit: 160,
  })
}
```

</details>

**依据 9 · 源码核查**：[src/host/credential-vault.ts:202-229](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/host/credential-vault.ts#L202-L229)

操作系统保护策略失败产生诊断，可退至其他保护。

<details>
<summary>查看原文（28行）</summary>

```text
function protectionError(error: unknown): string {
  return error instanceof Error ? error.message.slice(0, 200) : String(error).slice(0, 200)
}

async function protectWithOperatingSystem(key: Buffer, failures: string[] = []): Promise<KeyEnvelope | undefined> {
  if (process.platform === 'win32') {
    try {
      const protectedKey = await windowsDpapi(key, true)
      return { kind: 'windows-dpapi', data: protectedKey.toString('base64') }
    } catch (error) { failures.push(`Windows DPAPI: ${protectionError(error)}`); return undefined }
  }
  if (process.platform === 'linux') {
    try { return await linuxSecretServiceProtect(key) } catch (error) { failures.push(`Linux Secret Service: ${protectionError(error)}`) }
  }
  try { return await safeStorageProtect(key) } catch (error) { failures.push(`Electron safeStorage: ${protectionError(error)}`); return undefined }
}

async function protectMasterKey(key: Buffer, keyFile: string, preference: KeyProtectionPreference = 'auto', overwriteFileKey = false, diagnostics: KeyProtectionDiagnostics = {}): Promise<KeyEnvelope> {
  if (preference !== 'file-key') {
    const failures: string[] = []
    const protectedKey = await protectWithOperatingSystem(key, failures)
    if (protectedKey !== undefined) return protectedKey
    if (preference === 'os-required') throw new Error('no OS keychain backend is available for the credential vault')
    diagnostics.osFailure = failures.length === 0 ? 'no OS keychain backend is available for the credential vault' : failures.join('; ')
  }
  return writeFileKey(key, keyFile, overwriteFileKey)
}

```

</details>

**依据 10 · 作者声明**：[tests/process-runner.test.mjs:5-19](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/tests/process-runner.test.mjs#L5-L19)

作者测试的正常输入回执和提前退出覆盖，本轮未运行。

<details>
<summary>查看原文（15行）</summary>

```text
test('a helper process receives stdin and returns stdout', async () => {
  const output = await runProcess(process.execPath, [
    '-e',
    'let input = ""; process.stdin.on("data", chunk => input += chunk); process.stdin.on("end", () => process.stdout.write(String(input.length)))',
  ], Buffer.from('abc'))
  assert.equal(output.toString('utf8'), '3')
})

test('an early-closed stdin pipe is reported through the process result rather than as an unhandled EPIPE', async () => {
  const input = Buffer.alloc(1024 * 1024, 'x')
  await assert.rejects(
    runProcess(process.execPath, ['-e', 'process.exit(1)'], input, { label: 'fixture-child' }),
    error => error.code !== 'EPIPE' && /fixture-child exited with 1/u.test(error.message),
  )
})
```

</details>

#### 缺口

- 未实际打包安装 1.2.1 并加载各平台宿主
  **影响**：无法证明每个目标构建都兼容及停止后无残留
  **进一步探讨**：在经授权的各目标构建上读回安装与退出状态，使用对应规格而非版本号推断
- 缺两类操作系统辅助进程的提前关闭、缺失和用户拒绝的真实时间线
  **影响**：不能保证保护后端正常且持久化后可解密
  **进一步探讨**：用空库与非真实凭据复查操作系统后端缺失或失败时的最终保护类型、上层错误与重新打开状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 最小试用的权限和验收是什么，哪些共享提示尚值得验证？

**研究主题**：采用判断、新假设与验证

#### 完整回答

先在隔离 DSH Profile 用不登录的公开页面核对一次工具导航、人工接手和引用回查。记录操作属于哪一会话，确认退出后需要的浏览状态是否按预期处理。默认先关远程观看、不保存密码，也不要求改动主用的桌面宿主。需要分享才在只含测试资料的会话核配对、切换和撤销；若看到其它会话、无法定位旧摘录或载体禁用后仍可访问，应关闭并继续用人工浏览和显式引用。

设计假设是共享之前显示本次明确选定的会话、当前载体、观看到期与包含登录内容的可能性，发送引用之前标注当前源是否还能打开，并能保留已保存文本。当前已有逐帧开关预约和引用属主、摘要，可对照不同会话中是否真正少出现误开画面或过度信任旧引用。若额外文字增多而错误数不降，不值得为此扩大共享范围。

若确需用凭据，先用非真实样例检查操作系统辅助服务不可用时的错误、文件后端与重新读取结果，浏览成功不能代替凭据保护检查。

#### 证据与依据

**依据 1 · 源码核查**：[src/browser-electron/preview-route.ts:125-144](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-electron/preview-route.ts#L125-L144)

逐帧拒绝、会话和权限开关是设计基线。

<details>
<summary>查看原文（20行）</summary>

```text
  // The host's consent, checked per request rather than cached: switching sharing off must take
  // effect on the next frame, not on the next restart.
  if (settings.get().remoteView.enabled !== true) {
    replyJson(response, 403, { error: 'remote-view-disabled' })
    return
  }
  const url = new URL(request.url ?? '/', URL_PARSE_BASE)
  const session = url.searchParams.get('session') ?? ''
  if (session === '') {
    replyJson(response, 400, { error: 'session-required' })
    return
  }
  // A session the plugin did not hand out is not a session. This is the only identifier a caller
  // may supply; no carrier handle, view id, port or CDP target is accepted anywhere.
  if (!browser.exists(session)) {
    replyJson(response, 404, { error: 'no-such-session' })
    return
  }
  try {
    const frame = await browser.capturePassive(session)
```

</details>

**依据 2 · 源码核查**：[src/browser-reference/service-operations.ts:13-22](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-reference/service-operations.ts#L13-L22)

引用携带会话属主且保存后可能拒绝加入草稿。

<details>
<summary>查看原文（10行）</summary>

```text
  const reference = store.get(referenceId)
  if (reference === undefined) return { ok: false, reason: 'reference-not-found' }
  if (adapter === undefined) return { ok: false, reason: 'draft-adapter-unavailable' }
  const sessionId = reference.owner.sessionId
  if (sessionId === undefined || sessionId === '') return { ok: false, reason: 'reference-has-no-session' }
  try {
    const result = await adapter.insertReference(reference, { sessionId, focus: false })
    return result.applied ? { ok: true } : { ok: false, reason: result.reason ?? 'draft-adapter-refused' }
  } catch (error) {
    return { ok: false, reason: String(error instanceof Error ? error.message : error) }
```

</details>

**依据 3 · 源码核查**：[src/browser-electron/entry.ts:404-413](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/browser-electron/entry.ts#L404-L413)

有窗口才可人工接手的情况可供验收。

<details>
<summary>查看原文（10行）</summary>

```text
        const provider = referenceProvider!
        unregisterTakeover = registerCarrierTakeover(ctx.browser, owner => provider.takeoverTargets(owner).map(target => ({
          ...target, connected: () => adoptedCarrier === host && host.connectedView(target.tabId),
          // A headless session is alive but has no window to hand over. Saying why beats falling back:
          // a silent sidebar tab made the person act on an unrelated page (issue #103), and a bare
          // "no target" made the caller retry a takeover that cannot succeed (issue #115).
          unavailableReason: () => adoptedCarrier === host && host.headlessView(target.tabId)
            ? 'Browser takeover needs a visible window, but this Chrome/Edge session is running headless. Launch it with a window (browser.headless = windowed) and retry.'
            : undefined,
        })), { exclusive: false })
```

</details>

**依据 4 · 源码核查**：[src/host/credential-vault.ts:480-502](https://github.com/wqty123/dsh-browser/blob/014205dd44c654284b1e9a8ae3e60da8d1ccd73b/src/host/credential-vault.ts#L480-L502)

界面可读取后端和文件回退说明。

<details>
<summary>查看原文（23行）</summary>

```text
  protection(): VaultProtectionInfo {
    const protector = this.currentProtector()
    const descriptions = {
      'windows-dpapi': ['Windows DPAPI', 'os-user'],
      'macos-keychain': ['macOS Keychain', 'os-login'],
      'linux-secret-service': ['Linux Secret Service', 'os-login'],
      'electron-safe-storage': ['Electron safeStorage', 'os-login'],
      'file-key': ['Owner-only key file', 'file-only'],
    } as const
    const [displayName, securityLevel] = descriptions[protector.kind]
    return {
      backend: protector.kind,
      displayName,
      securityLevel,
      available: true,
      migrationRecommended: protector.kind === 'file-key',
      ...(protector.kind === 'file-key' && this.#protectionFallbackReason !== undefined ? { reason: this.#protectionFallbackReason } : {}),
      file: this.#file,
      ...(protector.kind === 'file-key' ? {
        keyFile: this.#keyFile,
        warning: 'Passwords are encrypted, but the master key is an owner-only file rather than an OS keychain item.',
      } : {}),
    }
```

</details>

#### 缺口

- 未验证提示改变可分享操作的错误率
  **影响**：不支持将其算成已有安全能力
  **进一步探讨**：用不含个人数据的双会话，盲比同样的分享和撤销及过时导航用例

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

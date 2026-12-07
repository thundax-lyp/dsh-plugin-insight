# dsh-browser-cdp

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5b387e3](https://github.com/drscrewdriver/dsh-browser-cdp/tree/5b387e3db919491bc19a65df891bacf536605c2a)

<!-- BEGIN META -->
[![GitHub ★ 64](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=64&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/drscrewdriver/dsh-browser-cdp) [![npm 30d 255,022](https://img.shields.io/static/v1?label=npm+30d&message=255%2C022&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-browser-cdp) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-browser-cdp)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中连接浏览器后端，提供结构化网页操作工具和可查看、接手 Agent 页面操作的观察窗口。

> **亮点**：把 Agent 页面的画面与人工输入接到同一 DSH 观察窗，并把模型工具可见性与面板路由解耦。识别浏览任务进度与区分工具未注册是两项可核查的收益。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：观察窗能打开，并不足以确认模型工具存在或画面指向正确标签。旧宿主的兼容授权判据力度不同，外部评审的停止结果也需与页面事实独立核对。[Q02](#research-q02) [Q03](#research-q03) [Q06](#research-q06)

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
  - [Q01 · 观察入口对测试网页交接增加了什么？](#detail-section-11)
  - [Q02 · 为什么插件处于启用状态仍可能没有工具？](#detail-section-12)
  - [Q03 · 何时可以信任观察窗显示的是预期页面？](#detail-section-13)
  - [Q04 · 跨插件渲染、进程状态和诊断如何区分？](#detail-section-14)
  - [Q05 · 谁适合试用，完整的成本与退出动作是什么？](#detail-section-15)
  - [Q06 · 如何验证目标绑定和停止回执是否减少误判？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：测试人员可以在 DSH 观察一个已授权的测试页面，核对 Agent 的目标与操作结果，再决定是否接手。[Q01](#research-q01)

普通浏览器已能打开页面，独立自动化也能回传截图；同宿主的增量在并列获取操作与人工观察入口。工具描述缩减只在支持相应会话筛选的宿主成立。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话浏览工具 | 发起与观察获准的网页操作 | 使用合适后端；会话可见性依赖宿主支持 |
| 观察窗口 | 查看当前 Agent 页面的画面并人工接手 | Web 客户端与可用 worker；面板标题不代替目标确认 |
| 进程和服务诊断 | 核对进程槽、提供状态及退出 | 服务存在不代表页面成功，临时槽与个人实例需区分 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 支持包入口的 DSH 与 Node 22+ | 是 | 加载宿主工具与插件 | 核对实际 host 能力和包声明 |
| Web 客户端和观察路由 | 观察窗必需 | 回传帧与人工输入 | 工具可能独立可用 |
| 适配浏览后端与已授权的测试页 | 是 | 执行页面读取和人工接管 | 暂停并改用普通浏览器 |
| 外部评审配置 | 可选 | 辅助判断状态 | 人工对照页面事实 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 测试人员选临时浏览实例和获准的测试页 | 识别标题和目标 |
| 加载 | 宿主加载工具和观察面 | 检查帮助工具与观察窗分别生效 |
| 核对 | 测试人员切换两个有不同标题的测试标签 | 观察目标和画面均对应预期 |
| 退出 | 测试人员结束观察并回收临时槽 | 核对实例退出，异常时保留失败状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主与浏览器资源未计量 | 安装匹配版本及目标核对 | 实际准备时间未知 |
| 持续 | 浏览进程、帧回放与可选评审 | 核对并处理接管 | 资源占用和评审费用未测 |
| 失败恢复 | 可能需要重启临时进程 | 按工具与画面分开排查 | 恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 可观察性 | 面板获取带目标标识的画面并转发输入 | 实际错页率和接手节时 |
| 工具注册 | 支持 when 的宿主依据会话活动过滤工具 | 目标宿主中节省多少上下文 |
| 运行状态 | 独立服务、槽视图和提供结果便于诊断 | 版本和平台上结果一致性 |

> **思考**：观察窗能打开，并不足以确认模型工具存在或画面指向正确标签。旧宿主的兼容授权判据力度不同，外部评审的停止结果也需与页面事实独立核对。[Q02](#research-q02) [Q03](#research-q03) [Q06](#research-q06)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把 Agent 页面的画面与人工输入接到同一 DSH 观察窗，并把模型工具可见性与面板路由解耦。识别浏览任务进度与区分工具未注册是两项可核查的收益。[Q01](#research-q01) [Q02](#research-q02)

工具注册使用宿主成员调用并记录成功计数，观察 HTTP 路由独立安装。服务提供回执能区分缺少接口和装配失败，但仍须核对时刻、进程和消费方实际状态。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-5"></a>

### 1.4 主要限制

观察窗能打开，并不足以确认模型工具存在或画面指向正确标签。旧宿主的兼容授权判据力度不同，外部评审的停止结果也需与页面事实独立核对。[Q02](#research-q02) [Q03](#research-q03) [Q06](#research-q06)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用临时浏览实例打开一张已获准的本地测试页，核对帮助工具与观察窗，然后做两张不同标题页面的目标核对。对不上目标或退出不了时暂停，把验收交回普通浏览器。[Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持双端挂载、会话工具过滤、帧与输入和维护服务。具体宿主下的实时性、授权模式及后端兼容留待核验。

- 已检查：作者 README、包清单、源码路径 src/client/index.ts、src/cast-server.ts、CHANGELOG.md、src/index.ts、src/toolGate.ts、README.md、src/browser-fetch.ts、src/quick-search-service.ts、src/fonts.ts、src/channel-ladder.ts、package.json、src/jev/judge.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定版本的包与双端接线、代表性帧路由、会话门控、维护服务及评审停止结果；未运行插件或目标站点、未登录、未调用评审服务，未逐项验证附加后端。
- 下一步：使用本地合成目标和预置状态做错页、空帧及停止结果对照；不使用个人登录环境。固定宿主后分别记录工具发现、面板目标、失败原因和退出证据。[Q06](#research-q06)

**分析版本**

- **仓库**：[drscrewdriver/dsh-browser-cdp](https://github.com/drscrewdriver/dsh-browser-cdp)
- **版本号**：1.27.4（[固定提交 5b387e3](https://github.com/drscrewdriver/dsh-browser-cdp/tree/5b387e3db919491bc19a65df891bacf536605c2a)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可试验显示预期标签、最新帧目标、操作结果和评审停止原因，检验是否降低错页接手和完成误判。该设计尚未验证。[Q06](#research-q06)

使用本地合成目标和预置状态做错页、空帧及停止结果对照；不使用个人登录环境。固定宿主后分别记录工具发现、面板目标、失败原因和退出证据。[Q06](#research-q06)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 24 | 15324 | 11389 | 3509 | — |
| .md | source | 46 | 9804 | — | — | 151021 |
| .js | source | 14 | 73140 | 62720 | 10535 | — |
| .ts | source | 102 | 42902 | 30141 | 10857 | — |
| .tsx | source | 1 | 369 | 288 | 62 | — |
| .mjs | test | 2 | 221 | 159 | 44 | — |
| .ts | test | 170 | 25976 | 20784 | 3236 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-browser-cdp/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 15](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=15&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-browser-cdp/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 14](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=14&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-browser-cdp/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：隔离测试网页的操作者如何在 DSH 内核对 Agent 的当前标签、接手交互，并分别验证工具与观察面的状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 观察入口对测试网页交接增加了什么？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

在需要人工介入的网页验收或样稿检查中，测试人员可以在 DSH 同屏看到 Agent 当前浏览目标，保持对测试步骤的观察，然后接手该页面。合格结果是观察面所指的标签与获准测试页一致，人工操作后页面有可核对结果。手动浏览器和独立的浏览工具已经能查看与操作网页；此处主要增量是把 Agent 端回传的画面和人工输入放进同一宿主。客户端存在 betterSidebar 时注册标签，不存在时走浮动观察窗，且可在服务出现后切换。当前标签描述和图标用于让用户识别入口，组件契约也明确它不接管任意聊天网页链接。帧携带目标标识，面板输入经宿主送到 worker；界面挂载成功、帧到达和测试任务成功三者应分别核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:2046-2065](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/client/index.ts#L2046-L2065)

说明侧栏和浮窗双入口是实接线。

<details>
<summary>查看原文（20行）</summary>

```text
		var betterSidebarService: any
		try { betterSidebarService = typeof ctx.get === 'function' ? ctx.get('betterSidebar') : undefined } catch (e) { betterSidebarService = undefined }
		if (betterSidebarService !== undefined) {
			ctx.effect(() => mountSidebarTab(ctx, betterSidebarService), 'dsh-browser-cdp sidebar tab')
		} else {
			var disposeFloating: any = null
			ctx.effect(() => {
				disposeFloating = mountFloatingWatch(ctx)
				return function () { if (disposeFloating) { var d = disposeFloating; disposeFloating = null; d() } }
			}, 'dsh-browser-cdp watch panel')
			if (typeof ctx.inject === 'function') {
				ctx.inject(['betterSidebar'], function (sidebarCtx: any) {
					var svc: any
					try { svc = typeof sidebarCtx.get === 'function' ? sidebarCtx.get('betterSidebar') : sidebarCtx.betterSidebar } catch (e) { svc = undefined }
					if (!svc) return
					if (disposeFloating) { var d2 = disposeFloating; disposeFloating = null; d2() }
					sidebarCtx.effect(function () { return mountSidebarTab(sidebarCtx, svc) }, 'dsh-browser-cdp sidebar tab')
				})
			}
		}
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:6003-6023](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/client/index.ts#L6003-L6023)

侧栏描述与图标加入描述符，组件是观察窗。

<details>
<summary>查看原文（21行）</summary>

```text
			var disposeTab = betterSidebar.registerTab({
				id: 'dsh-browser-cdp:watch',
				title: function () { return wt('title') },
				// 引导页卡片两样都不能缺：宿主契约里 descriptor 没有 icon 就画占位方块，
				// 没有 description 就只剩标题（同屏其它卡都是图标 + 一行说明）。
				description: function () { return wt('tabDesc') },
				icon: function (size: any) {
					var s = size || 16
					return React.createElement('span', {
						style: { display: 'inline-flex', width: s + 'px', height: s + 'px', alignItems: 'center', justifyContent: 'center' },
						dangerouslySetInnerHTML: { __html: ICON_TAB_BROWSER(s) },
					})
				},
				order: 70,
				single: true,
				// No urlTarget: this tab is a live screencast of the AGENT
				// browser, not a renderer for arbitrary URLs. Claiming http(s)
				// links here stole every chat link from the built-in browser
				// tab and dead-ended on the empty state (issue #48).
				component: EgoBrowserTab,
			})
```

</details>

**依据 3 · 源码核查**：[src/cast-server.ts:1272-1302](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/cast-server.ts#L1272-L1302)

帧有明确目标和序号，输入走 worker 代理。

<details>
<summary>查看原文（31行）</summary>

```text
      if (body === null) {
        res.statusCode = 204
        res.end()
        return
      }
      res.writeHead(200, {
        'content-type': contentType,
        'content-length': body.length,
        'cache-control': 'no-store',
        'x-cli-frame-seq': seq,
        'x-cli-frame-target': servedTarget,
      })
      res.end(body)
    },
  })

  // POST /api/bcdp/input — forward a watch-panel pointer/wheel intention to the
  // real agent page. Coordinates are already in browser CSS pixels (the panel
  // maps them). The web shell passes the raw body through to the worker.
  const disposeInput = server.register({
    kind: 'exact',
    path: EGO_INPUT_ROUTE,
    handler: async (reqRaw: unknown, resRaw: unknown) => {
      const req = reqRaw as IncomingMessage
      const res = resRaw as ServerResponse
      const port = await ensureWorker()
      if (port === null) return sendJson(res, 400, { ok: false, error: 'no live agent browser' })
      const body = await readJsonBody(req).catch(() => ({}) as Record<string, unknown>)
      const result = await proxyPost(port, '/api/input', body)
      if (!result) return sendJson(res, 502, { ok: false, error: 'input worker unavailable' })
      return sendJson(res, result.status, result.body)
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:1-17](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/CHANGELOG.md#L1-L17)

作者报告引导卡变更和其验证口径，本轮未重跑。

<details>
<summary>查看原文（17行）</summary>

```text
## 1.27.4 (2026-12-06)

> 预发布 `1.27.4-rc.2` 同内容转正式（0.2.2-rc.5 农场格无头实机断言通过），此为其正式版。修复正文与 rc 阶梯说明见下方 rc.2 节。

- 实机：引导页「CDP 浏览器」卡 `[class*="cardIcon"]` 内有真实 SVG（16px、currentColor），`[class*="cardDesc"]` 出现「实时观察 agent 浏览器画面（bcdp_* 工具）」一行 —— 图标与副标题两样都到位。

## 1.27.4-rc.2 (2026-12-06)

> 预发布：内容与后续正式版一致，先行验证侧栏引导卡面。

**修复：侧栏引导页的「CDP 浏览器」卡没有图标、也没有一行说明。**

- 根因：宿主引导卡直接消费 better-sidebar descriptor 的 `icon` / `description` 字段（契约见宿主 `packages/client/ui-sidebar-right/src/client/tab-registry.ts` 的 `SidebarRightGuideEntry`：缺 `icon` 就画占位方块，缺 `description` 就只剩标题）。本插件 `mountSidebarTab()` 一直只写了 `id`/`title`/`order`/`single`/`component`。
- 修复：descriptor 补 `icon: function (size)`（内联 SVG 经 `dangerouslySetInnerHTML`，currentColor 单线）与 `description: function () { return wt('tabDesc') }`。
- 图标：新增 `ICON_TAB_BROWSER(size)` 工厂，与设置分节图标 `ICON_SECTION_BROWSER` 同一母题（浏览器窗口 + 光标），两处差别都是必需的——尺寸由宿主请求（BS 的 `descriptorIcon` 转发 `props.size`），mask id 另起 `dsh-cdp-tab-cut`（`<mask id>` 是文档级的，复用会让两个入口共用同一份定义）。
- 词条：`tabDesc` 落 `src/client/locales.ts`（字典文件）而非 `index.ts` 的 `watchZh`——本仓 locale 守卫对 `index.ts` 做 C-ui 硬编码棘轮，新中文写在那里会抬高基线；经 `Object.assign` 并入后 `wt()` 取词路径不变。
- 验证：`npm run typecheck` exit 0；`npm test` 全绿（新增 `tests/sidebar-tab-descriptor.test.ts` 三条契约断言）；`npm run build` 成功。
```

</details>

#### 缺口

- 缺少同一测试人员用独立浏览器和 DSH 观察窗进行同一任务的实测。
  **影响**：无法确认具体减少多少切换或接管耗时。
  **进一步探讨**：用两个可区分的本地测试标签、相同操作步骤和次序做对照。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 为什么插件处于启用状态仍可能没有工具？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

源码把 HTTP 层与工具装配分开，因而观察路由可用时仍可能没有模型工具。宿主绑定支持工具注册 when 条件时，插件一次性注册，逐次用条件判断模型可见性。根会话的常驻项为 bcdp_help，其调用记录活动并只推进当前 sessionId；子代理默认空白名单，即使显式放行仍需通过能力与配置条件，装配期没有 agent 则允许检查注册面。旧宿主检测不到 when 时注册不传该条件，源码不支持把新版的逐会话行为外推到老宿主。注册以前丢掉宿主方法上下文会影响全部工具；当前直接成员调用并保留成功计数。工具可见性不是对浏览器连接或其他宿主入口的权限证明，在缺 host 机制或判断异常的情况下尤其不能依赖这一层当安全隔离。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:3257-3273](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/index.ts#L3257-L3273)

HTTP 服务注入与工具门控分开。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx: EgoContext, config: RawConfig = {}): void {
  installScopeProbe(ctx)
  // ── HTTP 面先注册，与门控/工具面解耦 ──────────────────────────────────
  // 隔离只发生在**工具注入面**。面板与设置页经回环 server 访问 /api/bcdp/*
  // 与 /bcdp/api/*，这些路由必须与门控无关地注册：组件装配失败时绝不能让
  // Electron 渲染端拿到 404（面板空白、设置页读不到，同一个根因）。
  // 回调可能在挂载完成前就触发（服务已可用），所以先排队、下方装配完成后补装。
  let installHttpSurface: ((wctx: EgoContext) => void) | null = null
  const pendingHttpCtx: EgoContext[] = []
  try {
    ctx.inject?.(['webServer'], (wctx) => {
      if (installHttpSurface) installHttpSurface(wctx)
      else pendingHttpCtx.push(wctx)
    })
  } catch (error) {
    ctx.logger?.warn?.(`dsh-browser-cdp: webServer inject unavailable: ${(error as Error)?.message ?? error}`)
  }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:3470-3492](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/index.ts#L3470-L3492)

when 条件按本会话读取，活动与闲置清理具有会话粒度。

<details>
<summary>查看原文（23行）</summary>

```text
  /** 宿主的 when 谓词工厂；不支持 when 的宿主返回 undefined（注册时不传第二参）。 */
  const whenFor = (name: string) =>
    hostWhen
      ? (c: { agent?: GateAgent }) => gateAllows(c?.agent, name, gateState, gatePolicy())
      : undefined

  /**
   * 一次活动脉冲：只推进**该会话**的解锁深度。没有 sessionId 的调用（全局 / 后台）
   * 不改变任何会话的深度——否则一次全局调用会把所有人一起解锁。
   */
  const pulseActivity = (sessionId?: string): void => {
    pulseSession(gateState, sessionId)
  }
  // markEgoToolCall 带着 sessionId 触发活动监听器。
  {
    const offActivity = onEgoActivity(pulseActivity)
    ctx.effect?.(() => offActivity)
  }

  /** idle 回收：逐会话清掉超时的解锁，其它会话不受影响（以前是全局清空）。 */
  const sealAfterReap = (): void => {
    pruneSessions(gateState, Math.max(1, cfg.idleTimeoutMin) * 60_000)
  }
```

</details>

**依据 3 · 源码核查**：[src/toolGate.ts:107-143](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/toolGate.ts#L107-L143)

根入口、子代理、能力和异常路径。

<details>
<summary>查看原文（37行）</summary>

```text
export function gateAllows(
  agent: GateAgent | undefined,
  tool: string,
  state: GateState,
  p: GatePolicy,
): boolean {
  try {
    // ① 装配期 / 全局视图：不是会话，就不该被会话规则判死。
    if (agent == null) return true
    const child = depthOf(agent) > 0
    // ② 子代理：注入面白名单，默认空 = 零工具（入口也不给）。
    //    白名单放行的是**已开放的分级**，不是「无视开关的全量」——分级闸仍然
    //    叠在后面，否则子代理能拿到用户明明关掉的批。
    if (child && !allowListed(p.subagentAllow, tool)) return false
    // ③ 根会话的常驻入口。
    if (!child && bareToolName(tool) === bareToolName(ALLOW_ENTRY)) return true
    // ④ 分级闸（core 不参与开关/kind 收窄）。它先于 always/depth：
    //    开关与通道能力是硬锁，注入模式与解锁深度都不能绕过。
    const tier = tierOfTool(tool)
    if (tier !== 'core') {
      if (!p.tierOpen(tool)) return false
      if (!p.kindSupports(tool)) return false
      if (tier === 'judge' && !p.judgeConfigured) return false
    }
    // ⑤ 白名单放行的子代理：白名单即「完全解锁」，不看会话深度。
    if (child) return true
    // ⑥ always：历史行为，不分批、不看深度。
    if (p.injection === 'always') return true
    // ⑦ 会话深度闸：只读**本会话**，绝不跨会话取最大。
    const depth = state.sessions.get(sessionKeyOf(agent))?.depth ?? 0
    if (depth <= 0) return false
    if (tier === 'core') return true
    const rank = BATCH_ORDER.indexOf(batchOfTool(tool))
    if (rank >= 0) return rank < depth
    return true
  } catch {
    return true
```

</details>

**依据 4 · 源码核查**：[src/toolGate.ts:185-197](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/toolGate.ts#L185-L197)

旧宿主检测是能力探测，非兼容性证明。

<details>
<summary>查看原文（13行）</summary>

```text
/**
 * 宿主是否支持 `when`（ToolRegistrationOptions）。两种判据取并：
 *  - `tools.resolve` 存在（step 时激活解析器与 `when` 同批引入）；
 *  - `register` 声明了两个形参（`register(def, options)`；注意带默认值的参数
 *    不计入 `Function.length`，所以这只是辅助判据）。
 * 判不出 = false → 调用方退化到实例级并**明确 warn**，绝不静默。
 */
export function hostSupportsWhen(tools: unknown): boolean {
  const t = tools as { register?: (...a: never[]) => unknown; resolve?: unknown } | undefined
  if (t == null || typeof t.register !== 'function') return false
  if (typeof t.resolve === 'function') return true
  return t.register.length >= 2
}
```

</details>

**依据 5 · 源码核查**：[src/index.ts:3548-3559](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/index.ts#L3548-L3559)

成员方式注册，计数与卸载钩子。

<details>
<summary>查看原文（12行）</summary>

```text
    const when = whenFor(name)
    // Must be a MEMBER call: ToolsService.register() closes over `this` (it ends in
    // `this.layers.effect(...)`), and cordis only re-binds `this` for a member call
    // (`createShadowMethod` Proxy). Detaching it (`const r = ctx.tools.register`)
    // throws `Cannot read properties of undefined (reading 'layers')` on the first
    // tool, the assembly try/catch swallows it, and every bcdp_* tool — including the
    // resident bcdp_help — silently disappears (issue #25).
    const dispose = ctx.tools.register(registered, when ? { when } : undefined)
    registeredOk += 1
    lastRegisteredName = name
    // Cordis lifecycle: unregister the tool when the plugin unmounts.
    ctx.effect?.(() => dispose)
```

</details>

**依据 6 · 源码核查**：[src/index.ts:6481-6489](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/index.ts#L6481-L6489)

常驻帮助的实际会话脉冲。

```text
      execute: async (args: Record<string, unknown>, exec: ToolExec) => {
        // 常驻入口：调用即 pulse，推进解锁批次（幂等）；help 本身零副作用。
        tiers.pulse(callingSessionId(exec))
        // 运行态：模型第一步就要知道“在哪条通道 / 哪个空间 / 工具面铺开到哪”。
        const surface = tiers.surface()
        const backend = resolveEffectiveLink(cfg.links, cfg.activeTargetId)?.link.kind ?? 'none'
        const space = cfg.activeSpace
        const injection = `mode=${cfg.toolInjection} live=${surface.live.length} sealed=${surface.sealed.length}`
        const runtime = `backend=${backend} · space=${space} · ${injection}`
```

#### 缺口

- 未在所用 DSH 版本重放冷根会话、子代理和旧宿主的工具列表。
  **影响**：无法证明各宿主版本的过滤与注册顺序一致，也不能引用作者的字符或测试结果作独立测量。
  **进一步探讨**：在已授权的隔离 DSH 版本上核对首次 tool schema 和两个会话的可见性。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时可以信任观察窗显示的是预期页面？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

正常使用应同时确认浏览器实例、标签和预期操作结果。HTTP 层在宿主提供 connection.requestRejection 时委托宿主判定，并保留拒绝状态；旧接口缺失或调用异常时回退至兼容判据。兼容判据仅识别符合模式的 Cookie 存在，不能与宿主真实会话校验等量看待；因此试用限本人隔离实例和授权页面，独立核对部署的信任模式。帧返回带目标标识与序号，空帧走无内容状态；交互又要求浏览器 worker 已可用，否则明确返回错误。切换标签或后端后如果观察目标、标题与实际浏览器不一致，应停手并回到普通浏览器核对。旧稿关于信任委托的不同强度与帧目标核查仍成立，不因引导卡样式修复而解除。

#### 证据与依据

**依据 1 · 源码核查**：[src/cast-server.ts:1067-1086](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/cast-server.ts#L1067-L1086)

源文件区分真实宿主校验与旧兼容存在性校验。

<details>
<summary>查看原文（20行）</summary>

```text
  // The verdict belongs to the HOST, not to a cookie shape guess (issue #21).
  // A deployment may replace the host's BrowserAuth owner — the trusted-network
  // stub never mints `dsh-auth-*` cookies at all — while keeping the same
  // Host/Origin fence. Asking `connection.requestRejection` keeps this plugin
  // agreeing with whatever authority is actually installed, instead of
  // contradicting it with a 401 nobody can satisfy. It is also stricter than
  // the cookie test it replaces: the host VERIFIES the cookie instead of only
  // noticing that one is present.
  //
  // Fallback for engines older than that service surface: the host issues a
  // `dsh-auth-<processKey>` cookie that is HttpOnly AND SameSite=Strict, so a
  // cross-site page (CSRF drive-by) never carries it and requiring its mere
  // presence still closes the remote surface. That is a carry-over, not a
  // substitute — it cannot tell a forged cookie from a real session — which is
  // exactly why the host service is preferred whenever it exists.
  const legacyTrusted = (req: IncomingMessage): boolean =>
    /(?:^|;\s*)dsh-auth-[^=]+=/.test(String(req.headers.cookie ?? ''))
  // Resolved lazily, not once at init: the connection plugin may mount after
  // this one, and a load-order snapshot would then freeze the legacy path in
  // place forever. `ctx.get` answers undefined until the service exists.
```

</details>

**依据 2 · 源码核查**：[src/cast-server.ts:1098-1131](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/cast-server.ts#L1098-L1131)

宿主拒绝或兼容回退发生在本插件路由包装。

<details>
<summary>查看原文（34行）</summary>

```text
  /** 401/403 when the request may not reach this plugin's routes, else undefined. */
  const rejectionOf = (req: IncomingMessage): 401 | 403 | undefined => {
    const trust = hostTrust()
    if (trust !== undefined) {
      try {
        return trust.requestRejection({ headers: req.headers })
      } catch {
        // A fence that throws is not a licence to open up: fall through to the
        // cookie carry-over, which still refuses a cross-site caller.
      }
    }
    return legacyTrusted(req) ? undefined : 401
  }
  const guardHandler = (handler: NonNullable<RegisterRouteOptions['handler']>) =>
    async (req: unknown, resRaw: unknown) => {
      const res = resRaw as ServerResponse
      const rejection = rejectionOf(req as IncomingMessage)
      if (rejection !== undefined) {
        res.statusCode = rejection
        res.setHeader('Content-Type', 'application/json; charset=utf-8')
        res.end(rejection === 403 ? '{"ok":false,"error":"forbidden"}' : '{"ok":false,"error":"unauthorized"}')
        return
      }
      return handler(req, res)
    }
  // Scope the guard to THIS plugin's registrations only: never patch the host
  // webServer singleton in place — other plugins' routes registered through the
  // same service instance must keep their own (unguarded) semantics.
  const rawRegister = rawServer.register.bind(rawServer) as (opts: RegisterRouteOptions) => () => void
  const server = Object.assign(Object.create(Object.getPrototypeOf(rawServer)), rawServer, {
    register: (opts: RegisterRouteOptions) => rawRegister({
      ...opts,
      handler: opts.handler ? guardHandler(opts.handler) : opts.handler,
    }),
```

</details>

**依据 3 · 源码核查**：[src/cast-server.ts:1272-1302](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/cast-server.ts#L1272-L1302)

有帧、无帧与输入 worker 不可用为不同情况。

<details>
<summary>查看原文（31行）</summary>

```text
      if (body === null) {
        res.statusCode = 204
        res.end()
        return
      }
      res.writeHead(200, {
        'content-type': contentType,
        'content-length': body.length,
        'cache-control': 'no-store',
        'x-cli-frame-seq': seq,
        'x-cli-frame-target': servedTarget,
      })
      res.end(body)
    },
  })

  // POST /api/bcdp/input — forward a watch-panel pointer/wheel intention to the
  // real agent page. Coordinates are already in browser CSS pixels (the panel
  // maps them). The web shell passes the raw body through to the worker.
  const disposeInput = server.register({
    kind: 'exact',
    path: EGO_INPUT_ROUTE,
    handler: async (reqRaw: unknown, resRaw: unknown) => {
      const req = reqRaw as IncomingMessage
      const res = resRaw as ServerResponse
      const port = await ensureWorker()
      if (port === null) return sendJson(res, 400, { ok: false, error: 'no live agent browser' })
      const body = await readJsonBody(req).catch(() => ({}) as Record<string, unknown>)
      const result = await proxyPost(port, '/api/input', body)
      if (!result) return sendJson(res, 502, { ok: false, error: 'input worker unavailable' })
      return sendJson(res, result.status, result.body)
```

</details>

**依据 4 · 作者声明**：[README.md:16-18](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/README.md#L16-L18)

作者说明非 CDP 观察主要由轮询承担，未复测刷新周期。

```text
> 看得见的 Agent 浏览器（CDP 接入），同时驱动 egolite / Tabbit / Chrome / Edge / Brave / Lightpanda。常驻只有 `bcdp_help`（504 字符，零副作用入口 + 运行态查询），其余 34 个 `bcdp_*` 工具按活动批次解锁——不碰浏览器的会话不缴 schema token 税（相对全量实测 −98.1%；相对 1.5.0 的 4,978 字符基线为 −89.9%）。实时观察窗支持直接点击/滚动/中文输入，点选元素以 `@"picks/*.json"` 引用投进输入框，人机验证提醒；非 CDP 通道（ego CLI / Tabbit CLI）以 3s 轮询同步画面。宿主 `>=0.1.7-rc.1 <0.3.0-0`（窗口 era，production）；下行 `0.1.0-rc.2 ~ 0.1.5-rc.3` 走命令式 installSection / 模块级注册 + describe/mutate 桥与 gen-1 齿轮（experimental，待逐线 farm 实测）。
>
> Visible agent browser for DSH over CDP, also driving egolite / Tabbit / Chrome / Edge / Brave / Lightpanda. Only `bcdp_help` stays resident (504 chars, a zero-side-effect entry that also reports live state); the other 34 context-optimized `bcdp_*` tools unlock per activity batch, so non-browser sessions pay no schema tax (−98.1% vs the full surface; −89.9% vs the 1.5.0 4,978-char baseline). Realtime watch panel with direct click/scroll/IME, element picks quoted into the composer as `@"picks/*.json"`, human-verification notices; non-CDP channels (ego CLI / Tabbit CLI) sync frames by 3s polling. Host `>=0.1.7-rc.1 <0.3.0-0` (window era, production); the down-line `0.1.0-rc.2 ~ 0.1.5-rc.3` uses imperative installSection / module-level registration + describe/mutate bridge and a Gen-1 gear (experimental, pending per-line farm).
```

#### 缺口

- 目标部署、反向代理及所选后端的实际信任与目标切换表现未经核验。
  **影响**：兼容模式下的远程部署或接入个人浏览器，不能由本轮证明边界可靠。
  **进一步探讨**：仅在隔离配置使用两个标题不同的测试页，核对切换后的画面、目标和宿主授权模式。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 跨插件渲染、进程状态和诊断如何区分？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

宿主提供 browser-fetch 与 browser-quick-search 两个服务。前者围绕页面渲染产出并在退出时清理临时标签及连接；后者管理临时进程池，pool 仅列活动槽，slot 可以表达 stopped，也可调用维护动作。有了提供状态文件，可以区分缺少 provide API、服务提供失败与成功登记；已安装形态下落盘，用时间、进程号及版本佐证本次启动，仍须看消费方是否能取得服务。空池、缺服务和网页读失败有不同含义。字体设置源码区分默认目录、明确关闭、显式路径和用户参数优先，说明读到 DOM 与截图文字可见也需分别验收。通道阶梯文本是诊断说明，非每个引擎自动回退；函数将 API 引擎排除，不能把该图表当跨后端已经等价的行为。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:4847-4874](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/index.ts#L4847-L4874)

记录服务提供结果及安装形态限制。

<details>
<summary>查看原文（28行）</summary>

```text
  const provideOutcome = { provideApi: 'missing', provided: [] as string[], failed: [] as string[] }
  const recordProvide = (name: string, factory: () => unknown) => {
    try {
      const value = factory()
      const provide = (ctx as unknown as { provide?: (name: string, value: unknown) => () => void }).provide
      provideOutcome.provideApi = typeof provide === 'function' ? 'function' : 'missing'
      if (typeof provide === 'function') {
        provide(name, value)
        provideOutcome.provided.push(name)
      }
    } catch (error) {
      provideOutcome.failed.push(name)
      ctx.logger?.warn?.(`dsh-browser-cdp: ${name} service not provided (${String((error as Error)?.message ?? error)})`)
    }
  }
  const writeActivationReport = () => {
    try {
      // 只描述**已安装实例**：从仓库/测试目录（src 或本地 lib）加载时不落盘，否则跑一次
      // 单测就会把真机的 activation.json 刷成「provideApi=missing / provided=[]」的假证据。
      // 已安装形态一定在 node_modules 下（npm 直装与 pnpm .pnpm store 两种布局都满足）。
      if (!fileURLToPath(import.meta.url).split(/[\\/]/).includes('node_modules')) return
      const dir = resolveEgoStateDir(process.env)
      mkdirSync(dir, { recursive: true })
      const file = join(dir, 'activation.json')
      let version: string | null = null
      try {
        version = (JSON.parse(readFileSync(fileURLToPath(new URL('../package.json', import.meta.url)), 'utf8')) as { version?: string }).version ?? null
      } catch { /* version 只是佐证，读不到就留 null */ }
```

</details>

**依据 2 · 源码核查**：[src/index.ts:4887-4902](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/index.ts#L4887-L4902)

失败只记日志，两个服务分别提供。

<details>
<summary>查看原文（16行）</summary>

```text
      } catch (error) {
        // tmp 残留会立刻污染 <egoStateDir>（probe 会把它当噪声），失败即清
        try { rmSync(tmp, { force: true }) } catch { /* ignore */ }
        throw error
      }
    } catch (error) {
      // 落盘失败只 warn：浏览器能力优先于判定件（spec §8）
      ctx.logger?.warn?.(`dsh-browser-cdp: activation report not written (${String((error as Error)?.message ?? error)})`)
    }
  }
  recordProvide(BROWSER_FETCH_SERVICE_NAME, createBrowserFetchService)
  // quick-search 实例池的宿主面（1.20.0-rc.12 / task_1B.5）：doctor 问状态、面板按钮切有头/收摊。
  // 与 browser-fetch **分开提供**：抓一页是消费方权限，管进程是运维面，混一起会被顺手杀窗口。
  // 构造是零成本的（纯装配，不起进程、不读盘），真正的动作都在方法被调用时。
  recordProvide(QUICK_SEARCH_SERVICE_NAME, createQuickSearchService)
  writeActivationReport()
```

</details>

**依据 3 · 源码核查**：[src/browser-fetch.ts:416-438](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/browser-fetch.ts#L416-L438)

页面结果与临时标签、连接清理。

<details>
<summary>查看原文（23行）</summary>

```text
      const html = typeof payload?.html === 'string'
        ? payload.html
        : typeof payload === 'string' ? payload : ''
      const humanCheck = {
        detected: payload?.hc?.detected === true,
        kind: typeof payload?.hc?.kind === 'string' ? payload.hc.kind : null,
      }
      if (!html) return err('nav-failed', 'rendered page produced empty DOM')
      const truncated = Buffer.byteLength(html, 'utf8') > byteCap
      return {
        ok: true,
        finalUrl: settledUrl ?? docUrl ?? req.url,
        statusCode,
        html: truncated ? clipUtf8(html, byteCap) : html,
        truncated,
        humanCheck,
      }
    } catch (error) {
      return err('nav-failed', error instanceof Error ? error.message : String(error))
    } finally {
      if (conn) {
        if (targetId) { try { await conn.client.call('Target.closeTarget', { targetId }, undefined, 3000) } catch { /* tab may be gone */ } }
        try { conn.close() } catch { /* ignore */ }
```

</details>

**依据 4 · 源码核查**：[src/quick-search-service.ts:64-90](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/quick-search-service.ts#L64-L90)

区分活动池和 stopped 槽及构造生命周期。

<details>
<summary>查看原文（27行）</summary>

```text
export interface QuickSearchService {
  readonly name: typeof QUICK_SEARCH_SERVICE_NAME
  readonly version: typeof QUICK_SEARCH_SERVICE_VERSION
  /** 池视图：只列在跑的槽；`running` = 是否有任一槽在跑。 */
  pool(): QuickSearchPoolStatus
  /** 单槽视图，**含 `'stopped'`**；槽从没起过也返回 `{running:false, state:'stopped'}`。 */
  slot(slotKey?: ChromeSlotKey): Promise<QuickSearchSlotStatus>
  /** 无头 → 有头（同一 profile），供面板上的「我要自己过验证码」按钮。 */
  escalate(slotKey?: ChromeSlotKey): Promise<QuickSearchEscalation>
  /** 有头 → 无头（同一 profile），供面板上的「收摊」按钮；已无头则幂等。 */
  revert(slotKey?: ChromeSlotKey): Promise<QuickSearchRevert>
  /** 记一次成功（面板一般不用；doctor / 冒烟用例可以拿它模拟「N 次成功」）。 */
  noteSuccess(slotKey?: ChromeSlotKey): Promise<QuickSearchRevert>
  /** 关掉某槽（缺省 `'direct'`，与 1.18.0 兼容）。 */
  shutdown(slotKey?: ChromeSlotKey): Promise<void>
  /** 关掉所有槽 + 磁盘孤儿。 */
  shutdownAll(): Promise<void>
  /** 回落阈值（面板要显示「还差几次收摊」）。 */
  readonly revertAfterSuccesses: number
}

/**
 * 造一个服务实例。纯装配，不碰文件、不起进程——真正的动作发生在方法被调用时，
 * 这样 `apply()` 里 provide 一个是零成本的（DSH 里插件频繁挂载/卸载）。
 */
export function createQuickSearchService(options: QuickSearchServiceOptions = {}): QuickSearchService {
  const dir = options.stateDir
```

</details>

**依据 5 · 源码核查**：[src/fonts.ts:100-119](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/fonts.ts#L100-L119)

字体目录四种解析行为。

<details>
<summary>查看原文（20行）</summary>

```text
export function resolveObscuraFontPlan(value: string | undefined, input: FontProbe, extraArgs?: string): ObscuraFontPlan {
  const raw = (value ?? 'auto').trim()
  if (hasUserFontDir(extraArgs)) {
    return { value: raw, state: 'explicit', dirs: [], fromExtraArgs: true }
  }
  if (raw === '' || raw.toLowerCase() === 'off') {
    return { value: raw, state: 'off', dirs: [], fromExtraArgs: false }
  }
  if (raw.toLowerCase() === 'auto') {
    const dirs = defaultFontDirs(input)
    return { value: raw, state: dirs.length === 0 ? 'unresolved' : 'auto', dirs, fromExtraArgs: false }
  }
  return { value: raw, state: 'explicit', dirs: [cleanDir(raw)], fromExtraArgs: false }
}

/** Flat argv tail: `['--font-dir', dir, '--font-dir', dir2, ...]` (empty for off/unresolved/user-pinned). */
export function obscuraFontArgv(plan: ObscuraFontPlan): string[] {
  const out: string[] = []
  for (const dir of plan.dirs) out.push('--font-dir', dir)
  return out
```

</details>

**依据 6 · 源码核查**：[src/channel-ladder.ts:32-45](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/channel-ladder.ts#L32-L45)

引擎分类与计划函数；不证明实际调用统一循阶。

<details>
<summary>查看原文（14行）</summary>

```text
/** `*_browser` = on the ladder. Everything else (google, keyed APIs) = off it. */
export function engineClass(engine: string): LadderEngineClass {
  return engine.trim().toLowerCase().endsWith('_browser') ? 'browser' : 'api'
}

/**
 * Tier numbers the engine may use, in order. API engines get `[]` (no tiers, no
 * fallback); `google_browser` gets [1,3,4,5] — tier 2 skipped, see findings F.
 */
export function tierPlan(engine: string): number[] {
  if (engineClass(engine) === 'api') return []
  return engine.trim().toLowerCase() === 'google_browser'
    ? [1, 3, 4, 5]
    : CHANNEL_LADDER.map((tier) => tier.n)
```

</details>

#### 缺口

- 未运行实际跨插件消费方、托管浏览器或字体截图验收。
  **影响**：固定源码只覆盖声明和主要实现分支，不能证实出厂依赖与所有后端一致。
  **进一步探讨**：分别用空池、服务未装配和本地渲染测试样例核对三个独立结果。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 谁适合试用，完整的成本与退出动作是什么？

**研究主题**：效果与总成本、采用判断

#### 完整回答

可控用法是让具备 DSH 的 QA 或开发者，用临时浏览实例观察一个已授权测试页，核对工具存在和面板是否与浏览器标题一致，再比较用户接手的便利。先不配置外部评审和个人会话。初始化成本是宿主版本、浏览器后端和授权接线，持续成本包括浏览器进程、画面编码或轮询，以及用户核对与人工接管时间。连了外部评审还要考虑发送的状态材料、服务时延和可能的费用。失败时停止当前观察并释放临时浏览槽，记录目标与失败层；若面板指向另一页、连接来源无法确认或临时浏览实例无法退出，退回普通浏览器。包声明的范围较宽，早期宿主在 README 标实验，作者的验证宣称只有特定版本，本轮没有执行。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:42-69](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/package.json#L42-L69)

包界定 DSH 范围并区分声明的适配状态。

<details>
<summary>查看原文（28行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.1.0-rc.2 <0.3.0-0"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-locale"
      ]
    },
    "compatibility": {
      "dshReleases": {
        "0.1.0-rc.8": "experimental",
        "0.1.1-rc.2": "experimental",
        "0.1.2-rc.1": "experimental",
        "0.1.5-rc.3": "experimental",
        "0.1.7-rc.1": "compatible",
        "0.1.7-rc.2": "compatible",
        "0.2.0-rc.1": "compatible",
        "0.2.0-rc.2": "compatible",
        "0.2.1-rc.1": "compatible",
        "0.2.1-rc.2": "compatible",
        "0.2.1-rc.3": "compatible",
        "0.2.1-rc.4": "compatible",
        "0.2.1-rc.5 || 0.2.2-rc.1": "compatible"
```

</details>

**依据 2 · 源码核查**：[package.json:144-147](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/package.json#L144-L147)

Node 和 DSH 引擎声明。

```text
  "engines": {
    "node": ">=22",
    "dsh": ">=0.1.0-rc.2 <0.3.0-0"
  },
```

**依据 3 · 作者声明**：[README.md:25-33](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/README.md#L25-L33)

作者解释推荐宿主版本和可选侧栏。

```text
### 版本兼容矩阵

| 依赖 | 最低版本 | 推荐版本 | 说明 |
|---|---|---|---|
| **DSH** (DeepSeek Harness) | `0.1.7-rc.1` | `>=0.1.7-rc.1 <0.3.0-0`（窗口 era） | engines 与全部 dsh peer 同串（单侧 rc 下界 + pre-release 排他上界的窗口）：`>=0.1.7-rc.1 <0.3.0-0`，`<0.3.0-0` 确保排除 0.3.0 线及其 rc；宿主对插件 API 向后兼容（0.2.0 的 composer/`forkSession` 为签名扩展，插件仅作调用方，免改）。声明式设置面自 0.1.7 引入（Config `.volatile()` 字段自动生成设置表单），0.2.0/0.2.1 延续该形态。DSH `0.1.2-rc.1` ~ `0.1.5-rc.3` 请使用 **0.17.x** 版本线，0.1.0-rc.x / 0.1.1-rc.x 请使用 v0.8.0 及更早版本 |
| **dsh-better-sidebar** | `0.12.2`（可选） | `≥ 0.17.1` | 未安装时自动回退浮动观察球；`< 0.12.2` 可运行但外部链接拦截（`urlTarget`）静默降级 |
| **Node.js** | `22` | — | harness 环境自带 |

**DSH 全版本适配说明**：本版本（**1.2.1 起**；1.2.2 起追加 0.2.1-rc.2，1.7.10/1.7.11 起追加 0.2.2-rc.1）面向 DSH `>=0.1.0-rc.2 <0.3.0-0`（有界区间，声明面唯一串）：相对 0.1.7 线（v0.17.x）**零代码改动**，纯依赖/元数据换代——0.2.0 宿主对插件 API 向后兼容，本插件经 `ctx.get('conversation').input` 门面投递选区（不调 `submit()`、不 override），不在 0.2.0 变更影响面内。声明式设置面自 0.1.7 引入：插件不再注册任何设置节（`ctx.settings` 注册类 API 已被宿主删除），改为在 Config schema 上以 `.volatile()` 标记可配置字段，由宿主设置页自动生成表单；volatile 字段变更通过 `loader/volatile-update` 事件热生效，无需重载插件。核心宿主 API（`defineTool`、`ctx.tools.register`、`ctx.subprocess.spawn`、`ctx.webServer.register`、`ctx.inject`、`ModuleLoader` CJS factory、`cordis.patch.yml`）沿用 0.1.2 以来形态。DSH `0.1.2-rc.1` ~ `0.1.5-rc.3` 请使用 **0.17.x** 版本线。
```

**依据 4 · 源码核查**：[src/quick-search-service.ts:67-82](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/quick-search-service.ts#L67-L82)

可分别观察与释放临时槽。

<details>
<summary>查看原文（16行）</summary>

```text
  /** 池视图：只列在跑的槽；`running` = 是否有任一槽在跑。 */
  pool(): QuickSearchPoolStatus
  /** 单槽视图，**含 `'stopped'`**；槽从没起过也返回 `{running:false, state:'stopped'}`。 */
  slot(slotKey?: ChromeSlotKey): Promise<QuickSearchSlotStatus>
  /** 无头 → 有头（同一 profile），供面板上的「我要自己过验证码」按钮。 */
  escalate(slotKey?: ChromeSlotKey): Promise<QuickSearchEscalation>
  /** 有头 → 无头（同一 profile），供面板上的「收摊」按钮；已无头则幂等。 */
  revert(slotKey?: ChromeSlotKey): Promise<QuickSearchRevert>
  /** 记一次成功（面板一般不用；doctor / 冒烟用例可以拿它模拟「N 次成功」）。 */
  noteSuccess(slotKey?: ChromeSlotKey): Promise<QuickSearchRevert>
  /** 关掉某槽（缺省 `'direct'`，与 1.18.0 兼容）。 */
  shutdown(slotKey?: ChromeSlotKey): Promise<void>
  /** 关掉所有槽 + 磁盘孤儿。 */
  shutdownAll(): Promise<void>
  /** 回落阈值（面板要显示「还差几次收摊」）。 */
  readonly revertAfterSuccesses: number
```

</details>

**依据 5 · 源码核查**：[src/jev/judge.ts:147-169](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/jev/judge.ts#L147-L169)

评审外部连接有配置与本地校验依赖。

<details>
<summary>查看原文（23行）</summary>

```text
  available(): { ok: boolean; reason: string } {
    if (this.config.baseUrl.trim() === '') return { ok: false, reason: `${this.name}-no-base-url` }
    if (this.config.apiKey.trim() === '') {
      // The whole reason this check exists: laya-api has no anonymous branch, so
      // sending anyway guarantees a 401 and burns a round trip to learn nothing.
      return { ok: false, reason: `${this.name}-no-api-key` }
    }
    if (this.config.model.trim() === '') return { ok: false, reason: `${this.name}-no-model` }
    return { ok: true, reason: '' }
  }

  async decide(req: JudgeRequest, deps: JudgeDeps): Promise<JudgeResponse> {
    const started = deps.now()
    const issues = validateQuestions(req.questions)
    const fatal = issues.filter((issue) => issue.code !== 'choice-criteria-over-limit')
    if (fatal.length > 0) {
      // Reject locally. A 422 says "bad request" and reads to a human as "the
      // model refused", which is the most expensive kind of false signal.
      return refuse(this.name, started, deps.now(), fatal.map((issue) => `${issue.code}:${issue.questionId}`))
    }

    const body = buildSystemOneRequest(req.state, req.questions, this.config.model)
    const url = `${this.config.baseUrl.replace(/\/+$/, '')}/v1/systemone`
```

</details>

#### 缺口

- 没有目标宿主和后端的安装耗时、渲染负载、失败恢复时间或外部费用数据。
  **影响**：不能确认长期开启的成本回报。
  **进一步探讨**：按每个合格测试页面分别记录初始配置、人工接手、机器资源及异常复原时间。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 如何验证目标绑定和停止回执是否减少误判？

**研究主题**：新假设与验证

#### 完整回答

可试验把用户预期目标、观察窗帧目标和最后一次操作结果并列成一份接管回执，并把外部评审停止原因单列。当前插件已经给出帧目标，也报告评审步骤、降级和剩余预算，但预算用完、评审返回 done 和网页实际符合要求是不同事件。仅在合成页和不含个人信息的状态材料上做验证，分组比较现有观察方式与回执方式识别错标、画面落后和评审提前停止的能力；若回执无法降低错误接管，或额外确认耗时超过减少的复核时间，应撤回方案。这个设计与对照都尚未实施。

#### 证据与依据

**依据 1 · 源码核查**：[src/cast-server.ts:1272-1284](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/cast-server.ts#L1272-L1284)

有可复用的帧序号和目标标识。

<details>
<summary>查看原文（13行）</summary>

```text
      if (body === null) {
        res.statusCode = 204
        res.end()
        return
      }
      res.writeHead(200, {
        'content-type': contentType,
        'content-length': body.length,
        'cache-control': 'no-store',
        'x-cli-frame-seq': seq,
        'x-cli-frame-target': servedTarget,
      })
      res.end(body)
```

</details>

**依据 2 · 源码核查**：[src/index.ts:7405-7421](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/index.ts#L7405-L7421)

报告停止、预算及缺少成功条件的提示。

<details>
<summary>查看原文（17行）</summary>

```text

        const lines: string[] = [
          `status     : ${result.status.toUpperCase()}${result.exhaustedKind === undefined ? '' : ` (${result.exhaustedKind})`}`,
          `reason     : ${result.reason}`,
          `steps      : ${result.steps.length}  elapsed=${Date.now() - started}ms  degraded=${result.degraded}`,
          `remaining  : steps=${result.remaining.steps} judge=${result.remaining.judge} captures=${result.remaining.captures} wall=${result.remaining.wallMs}ms`,
        ]
        if (effects.lastError() !== '') lines.push(`lastError  : ${effects.lastError()}`)
        if (intent.successCriteria.length === 0 && result.status === 'done') {
          lines.push('', 'WARNING: this run reported `done` with NO successCriteria, so the claim could only be checked against the goal text. Add criteria for a trustworthy verdict.')
        }
        lines.push('', '── steps ──')
        if (result.steps.length === 0) lines.push('(none)')
        for (const step of result.steps) {
          lines.push(
            `${String(step.index).padStart(3)}. ${step.control.padEnd(20)} n=${String(step.n).padStart(3)} ${step.action.padEnd(7)} ${step.ok ? 'ok  ' : 'FAIL'} ${step.provider}${step.degraded ? '*' : ' '} ${step.note}`,
          )
```

</details>

**依据 3 · 源码核查**：[src/jev/judge.ts:158-181](https://github.com/drscrewdriver/dsh-browser-cdp/blob/5b387e3db919491bc19a65df891bacf536605c2a/src/jev/judge.ts#L158-L181)

评审构建状态请求，说明数据边界需要另验。

<details>
<summary>查看原文（24行）</summary>

```text
  async decide(req: JudgeRequest, deps: JudgeDeps): Promise<JudgeResponse> {
    const started = deps.now()
    const issues = validateQuestions(req.questions)
    const fatal = issues.filter((issue) => issue.code !== 'choice-criteria-over-limit')
    if (fatal.length > 0) {
      // Reject locally. A 422 says "bad request" and reads to a human as "the
      // model refused", which is the most expensive kind of false signal.
      return refuse(this.name, started, deps.now(), fatal.map((issue) => `${issue.code}:${issue.questionId}`))
    }

    const body = buildSystemOneRequest(req.state, req.questions, this.config.model)
    const url = `${this.config.baseUrl.replace(/\/+$/, '')}/v1/systemone`
    const controller = new AbortController()
    const timer = setTimeout(() => controller.abort(), this.config.timeoutMs)
    try {
      const response = await deps.fetch(url, {
        method: 'POST',
        headers: {
          'content-type': 'application/json',
          // Always sent. For jev this is the user's key; for laya it is the
          // shared local key. An empty one was already caught by available().
          authorization: `Bearer ${this.config.apiKey}`,
        },
        body: JSON.stringify(body),
```

</details>

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

# DSH Browser CDP

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[29ad28b](https://github.com/drscrewdriver/dsh-browser-cdp/tree/29ad28b2ca974728424b1c9133ce45ccee5c630f)

<!-- BEGIN META -->
[![GitHub ★ 51](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=51&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/drscrewdriver/dsh-browser-cdp) [![npm 30d 130,503](https://img.shields.io/static/v1?label=npm+30d&message=130%2C503&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-browser-cdp) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-browser-cdp)
<!-- END META -->

> **功能**：在 DSH 会话中接入浏览器操作工具和实时观察面板，可连接多种浏览后端。

> **亮点**：[Q01](#research-q01) 让人工在同一宿主观察浏览目标和操作状态。[Q03](#research-q03) 将渲染读取与进程池接口分开，使维护方可单独核对进程状态。

> **主要限制**：[Q02](#research-q02) 当前宿主信任委托与兼容路径的强度不同，浏览目标及远程部署仍需独立核对。[Q04](#research-q04) 评审停止回执不证明页面符合任务。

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
  - [Q01 · 如何从 DSH 发起浏览并核对正在观察的是同一个标签页？](#detail-section-11)
  - [Q02 · 新版 Web 防护是否仍完全依赖插件自己的兼容检查？](#detail-section-12)
  - [Q03 · 状态面从抓取服务独立出来之后有什么增量和限制？](#detail-section-13)
  - [Q04 · 用什么判据决定是否从人工观察切换到插件，评审结论如何复核？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要检查测试网站的开发者希望观察代理的实际标签并在目标错误时接手。合格结果是面板目标和测试页一致且操作可复核。

手工打开测试页面、截图和确认，再将结论传回 DSH。若步骤很少，用户直接操作的准备成本可能更低。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 浏览工具 | 在会话中操作授权测试页 | 依赖浏览后端和有效目标 |
| 观察面板 | 核对标签状态或人工接手 | 依赖 Web 和宿主信任服务 |
| 池状态服务 | 核对浏览实例 | 由有权维护者使用，隔离未验收 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 与 Node >=22 | 必需 | 加载宿主工具 | 无法确认可用 |
| Web Server、浏览后端 | 面板所需 | 提供实际观察 | 界面缺失或能力降级 |
| 评审服务 | 可选 | 辅助判断页面状态 | 使用人工判断 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | 用户选空白配置与本地测试页 | 无真实账号资料 |
| 观察 | 用户核对目标 ID、标题和画面 | 匹配后才继续 |
| 退出 | 用户关闭观察连接 | 状态不明时退回手工 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 浏览器进程、可选扩展 | 配置与核对 | 真实耗时未知 |
| 持续使用 | 画面编码、进程及可选外部评审 | 人工确认页面 | 执行量和费用未知 |
| 失败恢复 | 释放或重建临时实例 | 人工回查页面与状态 | 恢复耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 人工接手 | 有工具及观察入口 | 实际切换准确率 |
| 进程可见性 | 分开读取活动与停止状态 | 跨环境一致性 |
| 状态评审 | 有停止理由与预算反馈 | 外部效果与误判率 |

> **思考**：[Q02](#research-q02) 当前宿主信任委托与兼容路径的强度不同，浏览目标及远程部署仍需独立核对。[Q04](#research-q04) 评审停止回执不证明页面符合任务。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 让人工在同一宿主观察浏览目标和操作状态。[Q03](#research-q03) 将渲染读取与进程池接口分开，使维护方可单独核对进程状态。

生命周期注册和进程状态与浏览读取分开，支持用空池状态测试接口，按设置刷新观察目标。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 当前宿主信任委托与兼容路径的强度不同，浏览目标及远程部署仍需独立核对。[Q04](#research-q04) 评审停止回执不证明页面符合任务。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 只在空白配置和授权合成测试网页上试查可观察性，先关外部评审。目标或来源拿不准时断开连接，退回普通浏览器。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主接线、信任委托和进程池状态接口。跨会话隔离、出站范围与实际效果待验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/client/index.ts、src/gateway.ts、src/cast-server.ts、src/browser-fetch.ts、src/quick-search-service.ts、tests/host-smoke.test.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：源码核查限双端加载、目标与信任路径、独立进程池服务和评审边界。未逐一执行附加后端。
- 下一步：仅检查固定源码、已提交清单和覆盖断言。未发起浏览会话、测试运行或远程调用。

**分析版本**

- **仓库**：[drscrewdriver/dsh-browser-cdp](https://github.com/drscrewdriver/dsh-browser-cdp)
- **版本号**：1.20.0-rc.12（[固定提交 29ad28b](https://github.com/drscrewdriver/dsh-browser-cdp/tree/29ad28b2ca974728424b1c9133ce45ccee5c630f)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 将实际标题和目标 ID 加入用户验收，并限制对外评审数据类别，可能减少错页或误判，需测时间成本。

仅检查固定源码、已提交清单和覆盖断言。未发起浏览会话、测试运行或远程调用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 23 | 15115 | 11218 | 3478 | — |
| .md | source | 42 | 10287 | — | — | 177497 |
| .js | source | 12 | 42506 | 37056 | 5504 | — |
| .ts | source | 92 | 39340 | 27842 | 9712 | — |
| .tsx | source | 1 | 369 | 288 | 62 | — |
| .mjs | test | 2 | 221 | 159 | 44 | — |
| .ts | test | 132 | 21939 | 17696 | 2574 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-browser-cdp/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 11](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=11&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-browser-cdp/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=12&color=737b86&logo=github)](https://github.com/drscrewdriver/dsh-browser-cdp/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断开发者能否用 DSH 浏览工具观察可接手的测试页面，并核查新版认证委托、进程池接口和评审边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何从 DSH 发起浏览并核对正在观察的是同一个标签页？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

开发者在 DSH 中检查临时测试页面时，需要让人工看到代理正在操作的页面，发现目标不对就接手。根入口实际注册浏览工具；Web 客户端的侧栏注册展示代理浏览器的实时画面，不接管任意聊天链接。宿主刷新选定的 CDP 目标，根据就绪结果切换地址，发生变化时请求回收旧画面 worker。相比手工截图与另开浏览器，可以在任务上下文中观察操作，但多个会话与目标状态必须核对。可选每会话工具限制依赖宿主接口，接口缺失会退化，因此工具可见性不能当作实际会话隔离证明。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:5-13](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/package.json#L5-L13)

根、skill 和浏览器导出。

```text
  "type": "module",
  "main": "./lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./skill": "./lib/skill/index.js",
    "./client": "./lib/client.js",
    "./locale/*.json": "./locale/*.json",
    "./dsh-plugin.json": "./dsh-plugin.json",
    "./package.json": "./package.json"
```

**依据 2 · 源码核查**：[cordis.patch.yml:15-21](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/cordis.patch.yml#L15-L21)

DSH 加载根模块和随包 skill。

```text
- insert:
    - id: dsh-browser-cdp
      name: "dsh-browser-cdp"
    # 随包 skill（bcdp-browser：流程/铁律/配方 + /bcdp-browser 手动加载）与系统
    # 提示段。子路径行合法；只有 client 行必须用裸包名（见上方注释）。
    - id: dsh-browser-cdp-skill
      name: "dsh-browser-cdp/skill"
```

**依据 3 · 源码核查**：[src/index.ts:3009-3013](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/index.ts#L3009-L3013)

注册宿主浏览工具。

```text
  registerEgoStatus(ctx, cfg, reg, tierView)
  registerAuthFlush(ctx, cfg, reg)
  registerLoginImport(ctx, cfg, reg)
  registerActionTools(ctx, cfg, reg)
  registerHelpAndDoctor(ctx, cfg, reg, tierView)
```

**依据 4 · 源码核查**：[src/client/index.ts:5791-5809](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/client/index.ts#L5791-L5809)

侧栏注册用户可观察的代理标签。

<details>
<summary>查看原文（19行）</summary>

```text
		// ── mountSidebarTab: register the CDP browser bridge watch tab ────────────────
		function mountSidebarTab(ctx: any, betterSidebar: any) {
			if (!betterSidebar) return function () {}
			// Inject Tab CSS once (cleaned up on dispose)
			var styleEl = document.createElement('style')
			styleEl.textContent = TAB_CSS
			document.head.appendChild(styleEl)

			var disposeTab = betterSidebar.registerTab({
				id: 'dsh-browser-cdp:watch',
				title: function () { return wt('title') },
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

**依据 5 · 源码核查**：[src/gateway.ts:203-234](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/gateway.ts#L203-L234)

目标刷新和画面 worker 回收。

<details>
<summary>查看原文（32行）</summary>

```text
            const attach = cfg.cdpMode === 'local'
              ? await refreshLocalProbe({ cache: defaultAttachCache, timeoutMs: cfg.cdpProbeTimeoutMs })
              : await refreshAttach({
                  targets: cfg.links,
                  activeTargetId: cfg.activeTargetId,
                  mode: cfg.cdpMode,
                  timeoutMs: cfg.cdpProbeTimeoutMs,
                  cache: defaultAttachCache,
                  // R7 — same wiring as triggerCdpRefresh(): a local ego CLI link
                  // is probed through the host subprocess service.
                  cliIo: createSubprocessCliIo(ctx.subprocess),
                  sdkPath: fileURLToPath(new URL('../runtime/ego-browser/dist/out/index.js', import.meta.url)),
                  bundledCli: fileURLToPath(new URL('../runtime/ego-linux/bin/ego-browser.mjs', import.meta.url)),
                  // Lightpanda backend — managed-serve extra args for `lightpanda` rows.
                  lightpandaArgs: cfg.lightpandaArgs,
                  // Same cold-start gate as triggerCdpRefresh(): leaving this
                  // undefined let an undefined value mean "cold start allowed",
                  // so a panel refresh could pop a browser window that a settings
                  // change would not. Both paths must read the same switch.
                  cliProbeColdStart: cfg.allowProbeColdStart === true,
                  tabbitProbe: (link) => {
                    const cli = resolveTabbitCli(link.cliPath)
                    return cli.found
                      ? { ok: true, cliPath: cli.cliPath }
                      : { ok: false, cliPath: cli.cliPath, code: 'tabbit-cli-missing', message: cli.error }
                  },
                })
            const ws = attach.status === 'ready' && attach.wsUrl !== '' ? attach.wsUrl : null
            if (setAttachEndpoint(ws, attach.status === 'ready' ? attach.engine ?? 'unknown' : null)) {
              void recycleWorker('cdp manual refresh').catch(() => null)
            }
            writeJson(res, 200, envelopeOk({ attach }))
```

</details>

**依据 6 · 源码核查**：[src/index.ts:2897-2933](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/index.ts#L2897-L2933)

会话工具限制依赖宿主实现。

<details>
<summary>查看原文（37行）</summary>

```text
  /**
   * Apply per-session restrict to hide globally-registered tools that exceed
   * the calling agent's own depth. Best-effort: silently no-ops when the host
   * does not expose agent-scoped restriction (plugin fiber is not an agent scope).
   */
  const tryRestrictSession = (sessionId: string | undefined): void => {
    if (!cfg.sessionScopedPulse || !sessionId) return
    // Attempt via ctx.tools.restrict (host API).
    try {
      const depth = sessionDepth.get(sessionId) ?? 0
      const allowed = new Set<string>()
      // core always visible
      for (const n of TIER_MEMBERS.core) allowed.add(n)
      // Build a session-local policy: this session's own depth/active
      const pol: TierPolicy = {
        injection: cfg.toolInjection,
        toolBrowse: cfg.toolBrowse,
        toolExtended: cfg.toolExtended,
        toolEscape: cfg.toolEscape,
        toolJudge: cfg.toolJudge,
        judgeConfigured: judgeConfigured({ jevKey: cfg.jevKey, layaKey: cfg.layaKey }),
        active: depth > 0,
        batchDepth: depth,
        backendKind: backendKindOf(resolveEffectiveLink(cfg.links, cfg.activeTargetId)?.link?.kind),
      }
      // Only restrict among tools that are ALREADY globally registered;
      // the filter hides those this session hasn't earned.
      for (const name of tiers.surface().live) {
        if (toolAllowed(name, pol)) allowed.add(name)
      }
      const restrictFn = (ctx.tools as unknown as Record<string, unknown>).restrict
      if (typeof restrictFn === 'function') {
        (restrictFn as (f: { allow: string[] }) => void)({ allow: [...allowed] })
      }
    } catch {
      // Restrict unavailable from plugin fiber scope; degrade silently.
    }
```

</details>

#### 缺口

- 同宿主多会话的观察目标与控制是否准确未知
  **影响**：决定能否将面板作为可靠的人工接手入口
  **进一步探讨**：在两个隔离的合成页面上比较选定目标 ID、标题、截图和人工操作后的状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版 Web 防护是否仍完全依赖插件自己的兼容检查？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

画面服务器会向宿主连接服务询问认证拒绝结果，优先复用宿主真正采用的信任方式。宿主尚未提供服务或其判定失败时，代码进入旧版兼容分支，兼容分支不能作为认证已验证的依据。这个包装只作用于插件自身注册，不替换整个宿主服务器。设置网关另有请求方法、来源和内容类型检查，不能把这些形状检查当作用户身份。供其他插件抓取的服务在导航前判断目标并限定额外请求头，源码可确认入口限制，不能由此覆盖全部连接状态、后续请求、页面内容或远程部署。

#### 证据与依据

**依据 1 · 源码核查**：[src/cast-server.ts:1098-1125](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/cast-server.ts#L1098-L1125)

宿主拒绝结果由插件路由应用，未决走兼容判断。

<details>
<summary>查看原文（28行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[src/gateway.ts:137-158](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/gateway.ts#L137-L158)

方法、来源和内容类型门槛。

<details>
<summary>查看原文（22行）</summary>

```text
        if (req.method !== 'POST') {
          writeJson(res, 405, envelopeError('method-not-allowed', 'POST only'))
          return
        }
        const origin = req.headers.origin
        if (origin) {
          let originHost: string
          try {
            originHost = new URL(origin).host
          } catch {
            writeJson(res, 400, envelopeError('invalid-origin', 'invalid Origin header'))
            return
          }
          if (!req.headers.host || originHost !== req.headers.host) {
            writeJson(res, 403, envelopeError('origin-not-allowed', 'same-origin requests only'))
            return
          }
        }
        if (!String(req.headers['content-type'] || '').toLowerCase().startsWith('application/json')) {
          writeJson(res, 415, envelopeError('content-type-not-supported', 'application/json required'))
          return
        }
```

</details>

**依据 3 · 源码核查**：[src/browser-fetch.ts:381-400](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/browser-fetch.ts#L381-L400)

初始目标与头部筛选。

<details>
<summary>查看原文（20行）</summary>

```text
    async fetchRenderedHtml(req, signal) {
      const t0 = Date.now()
      let urlObj: URL
      try {
        urlObj = new URL(String(req?.url ?? ''))
      } catch {
        return err('bad-request', `invalid url: ${String(req?.url).slice(0, 120)}`)
      }
      const blocked = await blockedTargetReason(urlObj)
      if (blocked !== '') return err('blocked-target', blocked)
      const byteCap = Math.min(Math.max(Number(req.maxBytes) || DEFAULT_MAX_BYTES, 1024), MAX_BYTES_LIMIT)
      const budgetMs = Math.min(Math.max(Number(req.timeoutMs) || DEFAULT_TIMEOUT_MS, 1000), 60000)

      // 1.17.0: whitelist extra headers. cookie is refused HERE — before any
      // endpoint resolve / target creation — so nothing can leak into the
      // shared login context even on a half-open connection.
      const headerWhitelist = ['referer', 'user-agent', 'accept-language']
      for (const key of Object.keys(req.headers ?? {})) {
        if (key.toLowerCase() === 'cookie') return err('bad-request', 'headers.cookie is refused: the transport never writes login-state')
        if (!headerWhitelist.includes(key.toLowerCase())) delete (req.headers as Record<string, string>)[key]
```

</details>

#### 缺口

- 不同宿主和部署下认证状态、隔离及出站范围未验收
  **影响**：不宜让试用接触真实登录浏览器或敏感页面
  **进一步探讨**：由宿主维护者通过隔离环境检查正当身份的准入和安全策略的拒绝回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 状态面从抓取服务独立出来之后有什么增量和限制？

**研究主题**：贡献与相对优势、功能与机制、工程质量与复用、效果与总成本

#### 完整回答

新版根入口分别提供渲染读取服务与临时浏览器进程池服务。池服务的构造只绑定方法，不在挂载时创建浏览器；它提供活动实例摘要和单实例状态，供维护者判断空池与停止，并将进程维护动作分开。这个接口分离有助于使用方明确最小依赖，但没有在此处逐个判断调用者权限。源码测试检查两服务实际向宿主上下文注册，没证明真实多用户权限隔离、重启后的进程健康或资源成本。异常路径应保留状态，避免让前台窗口是否出现成为唯一线索。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:4244-4263](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/index.ts#L4244-L4263)

独立提供两个接口并分别处理异常。

<details>
<summary>查看原文（20行）</summary>

```text
  try {
    const browserFetch = createBrowserFetchService()
    const provide = (ctx as unknown as { provide?: (name: string, value: unknown) => () => void }).provide
    if (typeof provide === 'function') {
      provide(BROWSER_FETCH_SERVICE_NAME, browserFetch)
    }
  } catch (error) {
    ctx.logger?.warn?.(`dsh-browser-cdp: browser-fetch service not provided (${String((error as Error)?.message ?? error)})`)
  }
  // quick-search 实例池的宿主面（1.20.0-rc.12 / task_1B.5）：doctor 问状态、面板按钮切有头/收摊。
  // 与 browser-fetch **分开提供**：抓一页是消费方权限，管进程是运维面，混一起会被顺手杀窗口。
  // 构造是零成本的（纯装配，不起进程、不读盘），真正的动作都在方法被调用时。
  try {
    const quickSearch = createQuickSearchService()
    const provide = (ctx as unknown as { provide?: (name: string, value: unknown) => () => void }).provide
    if (typeof provide === 'function') {
      provide(QUICK_SEARCH_SERVICE_NAME, quickSearch)
    }
  } catch (error) {
    ctx.logger?.warn?.(`dsh-browser-cdp: quick-search service not provided (${String((error as Error)?.message ?? error)})`)
```

</details>

**依据 2 · 源码核查**：[src/quick-search-service.ts:64-83](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/quick-search-service.ts#L64-L83)

池状态与维护方法的契约。

<details>
<summary>查看原文（20行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[src/quick-search-service.ts:85-111](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/quick-search-service.ts#L85-L111)

方法式装配和缺省槽位。

<details>
<summary>查看原文（27行）</summary>

```text
/**
 * 造一个服务实例。纯装配，不碰文件、不起进程——真正的动作发生在方法被调用时，
 * 这样 `apply()` 里 provide 一个是零成本的（DSH 里插件频繁挂载/卸载）。
 */
export function createQuickSearchService(options: QuickSearchServiceOptions = {}): QuickSearchService {
  const dir = options.stateDir
  const revertAfter = Math.max(1, Math.floor(options.revertAfter ?? DEFAULT_REVERT_AFTER_SUCCESSES))
  /** 只在真给了值时才带上可选字段（`exactOptionalPropertyTypes` 下传 `undefined` 不等价于缺省）。 */
  const restartOptions = (): { keepAliveMs?: number; chromePath?: string; timeoutMs?: number } => ({
    ...(options.keepAliveMs !== undefined ? { keepAliveMs: options.keepAliveMs } : {}),
    ...(options.chromePath !== undefined ? { chromePath: options.chromePath } : {}),
    ...(options.timeoutMs !== undefined ? { timeoutMs: options.timeoutMs } : {}),
  })

  return {
    name: QUICK_SEARCH_SERVICE_NAME,
    version: QUICK_SEARCH_SERVICE_VERSION,
    revertAfterSuccesses: revertAfter,
    pool: () => quickSearchChromeStatus(dir),
    slot: (slotKey) => quickSearchSlotStatus(dir, slotKey ?? 'direct'),
    escalate: (slotKey) => escalateQuickSearchChromeToHeaded(dir, slotKey ?? 'direct', restartOptions()),
    revert: (slotKey) => revertQuickSearchChromeToHeadless(dir, slotKey ?? 'direct', restartOptions()),
    noteSuccess: (slotKey) => noteQuickSearchSuccess(dir, slotKey ?? 'direct', { ...restartOptions(), revertAfter }),
    shutdown: (slotKey) => shutdownQuickSearchChrome(dir, slotKey ?? 'direct'),
    shutdownAll: () => shutdownAllQuickSearchChrome(dir),
  }
}
```

</details>

**依据 4 · 源码核查**：[tests/host-smoke.test.ts:73-86](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/tests/host-smoke.test.ts#L73-L86)

源码测试断言宿主注册与空池，未运行。

<details>
<summary>查看原文（14行）</summary>

```text
  it('apply() 向宿主 provide 两个跨插件服务：browser-fetch + browser-quick-search', () => {
    const { ctx, provides } = makeHost()
    apply(ctx as never, {})

    // 抓一页：消费方（union-search）用
    expect(provides.has('browser-fetch')).toBe(true)
    const fetchSvc = provides.get('browser-fetch') as { fetchRenderedHtml?: unknown }
    expect(typeof fetchSvc.fetchRenderedHtml).toBe('function')

    // 管进程池：doctor / 设置面板用（rc.12 / task_1B.5）
    const qs = provides.get('browser-quick-search') as {
      name?: string
      version?: number
      pool?: unknown
```

</details>

#### 缺口

- 长会话进程退出、重启和权限委托成本未知
  **影响**：可能影响个人试用以外的部署
  **进一步探讨**：用隔离宿主检查空池、运行和停用状态的一致性，并记录实际资源与恢复时间

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 用什么判据决定是否从人工观察切换到插件，评审结论如何复核？

**研究主题**：新假设与验证、采用判断、效果与总成本、缺陷与关键质疑

#### 完整回答

先在空白浏览空间比较同一授权测试页的手工查看与宿主面板。任务以一致的页面标题、目标 ID、观察者所见文案和人工可接手为验收；记录延迟、CPU、核对时间和清理耗时。可选评审代码会先捕获页面状态，再在预算内执行评审循环；输出含停止理由及剩余预算，缺明确判据时也可能给出完成提示。它不代替独立页面事实，图像送往外部评审前还需要核查发送范围。待验证假设是拟定明确页面判据并限制评审材料后，减少目标误判而不过度增加处理时间。试用只用合成页面，预先停用外部评审；状态冲突或非预期数据传输时退出，回普通浏览器。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:6409-6428](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/index.ts#L6409-L6428)

评审入口读取目标和捕获状态。

<details>
<summary>查看原文（20行）</summary>

```text
          pendingViewport = cfg
        const blocked = attachGate()
        if (blocked !== '') return { ok: false, text: blocked }
        const goal = str(args.goal, '')
        if (goal === '') return { ok: false, text: 'bcdp_jev_ask: goal is required' }

        const judge = judgeCfg()
        const runtime = judgeRuntimeOf()
        const effects = effectsOf(runtime)
        let frame: Frame
        try {
          frame = (await effects.capture()).frame
        } catch (error) {
          return { ok: false, text: `capture failed: ${error instanceof Error ? error.message : String(error)}` }
        }

        const maxCandidates = num(args.maxCandidates, judge.chunkSize)
        const asked = str(args.round, 'control')
        const roundKind = asked === 'chapter' || asked === 'pick' ? asked : 'control'
        const chapterKey = str(args.chapter, '')
```

</details>

**依据 2 · 源码核查**：[src/index.ts:6625-6651](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/index.ts#L6625-L6651)

预算与停止报告，缺判据的完成提示有限。

<details>
<summary>查看原文（27行）</summary>

```text
        const result = await runLoop({
          intent,
          effects,
          budgets: {
            ...DEFAULT_BUDGETS,
            steps: num(args.stepBudget, judge.stepBudget),
            wallMs: num(args.wallMs, judge.wallMs),
          },
          pipe: {
            chunkSize: judge.chunkSize,
            maxImageBytes: judge.maxImageBytes,
            historyLimit: judge.historyLimit,
            archiveImageBudget: judge.archiveImage ? 1 : 0,
            model: judge.jevModel,
          },
        })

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
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:5799-5809](https://github.com/drscrewdriver/dsh-browser-cdp/blob/29ad28b2ca974728424b1c9133ce45ccee5c630f/src/client/index.ts#L5799-L5809)

面板的实际观察对象。

<details>
<summary>查看原文（11行）</summary>

```text
			var disposeTab = betterSidebar.registerTab({
				id: 'dsh-browser-cdp:watch',
				title: function () { return wt('title') },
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

#### 缺口

- 无真实同页对照或外部评审数据流验证
  **影响**：采用只适合本地空白场景的小规模试用
  **进一步探讨**：先复核目标与面板，再分别记录人工操作及停止状态

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

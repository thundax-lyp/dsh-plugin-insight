# DSH Mobile

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[1144e6b](https://github.com/lehhair/dsh-mobile/tree/1144e6b98419010588cb01a207dfb1b33035ca9f)

<!-- BEGIN META -->
[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lehhair/dsh-mobile)
<!-- END META -->

> **功能**：在窄屏把原有 Web 侧栏和会话区组织成可横向切换的两页。

> **亮点**：保留原会话组件，通过移动分页和选择会话后回到聊天减少界面往返，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：布局依赖宿主 DOM，且键盘调整依赖浏览器能否提供有效视口数据，见 [Q03](#research-q03)。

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
  - [Q01 · 窄屏为何需要新的选会话路径？](#detail-section-11)
  - [Q02 · 横向滚动怎样稳定在两页？](#detail-section-12)
  - [Q03 · 键盘遮挡与清理路径有哪些边界？](#detail-section-13)
  - [Q04 · 何时值得试用或继续原布局？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：经已有 DSH 访问方式进入 Web，用单手在窄屏选会话并继续输入。

同一个 DSH Web 的原布局及侧栏操作。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 分页 | 在侧栏和会话之间切换 | 宿主 DOM 与宽度限定 | 
 | 键盘 | 按变化视口调整可用区 | 需要正确的浏览器视口事件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 匹配的 DSH Web layout 与 session-controller | 必需 | 宿主布局与会话状态 | 客户端功能不可用 | 
 | 触屏浏览器及变动视口 | 试用 | 触控和键盘回缩 | 键盘行为可能不一致 | 
 | 可构建或已有发布产物 | 安装 | 呈递客户端 | 包为 private，分发需核对 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 打开 | 已有测试 DSH Web | 能看原会话 | 
 | 切换 | 滑到侧栏选择另一个会话 | 返回聊天且面板位置稳定 | 
 | 恢复 | 移除测试配置并重载 | 回到原布局 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 匹配 Web 和可部署包 | 确认版本或构建 | 私有清单和本机依赖待解决 | 
 | 持续 | 手机浏览器 | 宿主更新后复查 DOM | 测试时间未知 | 
 | 退出 | 原 Web | 验证 DOM 与视口恢复 | 真实设备未实测 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 切换 | 横向过渡以及回聊天 | 真实单手收益 | 
 | 输入 | 根据可视视口写键盘样式变量 | 系统键盘兼容 | 
 | 清理 | 解绑并恢复部分 DOM 状态 | 主机完整卸载结果 |

> **思考**：布局依赖宿主 DOM，且键盘调整依赖浏览器能否提供有效视口数据，见 [Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：保留原会话组件，通过移动分页和选择会话后回到聊天减少界面往返，见 [Q01](#research-q01)、[Q02](#research-q02)。

将布局适配放在客户端控制器。宿主会话选择和视口监听可独立定位。

<a id="detail-section-5"></a>

### 1.4 主要限制

布局依赖宿主 DOM，且键盘调整依赖浏览器能否提供有效视口数据，见 [Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察可用分发。[Q04](#research-q04) 具有可撤销测试环境时再用窄屏选会话、输入和退出对照原页面。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认客户端挂载与重定位。真实手机、辅助技术和宿主版本未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/client/controller.ts、src/client/index.ts、src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：根包、实际客户端、窄屏位置、键盘、清理和分发边界。
- 下一步：用获授权 DSH 设备核对移动布局、键盘、切换及禁用。

**分析版本**

- **仓库**：[lehhair/dsh-mobile](https://github.com/lehhair/dsh-mobile)
- **版本号**：0.1.6（[固定提交 1144e6b](https://github.com/lehhair/dsh-mobile/tree/1144e6b98419010588cb01a207dfb1b33035ca9f)）
- **版本日期**：2026-09-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在真实触屏对比原布局和插件的选会话到输入耗时及遮挡事件，见 [Q04](#research-q04)。

用获授权 DSH 设备核对移动布局、键盘、切换及禁用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 83 | — | — | 1294 |
| .ts | source | 5 | 956 | 620 | 276 | — |
| .ts | test | 4 | 903 | 696 | 174 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/lehhair/dsh-mobile/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：手机上反复切换已有 DSH 会话时，分页是否让选择与输入更顺畅？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 窄屏为何需要新的选会话路径？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

浏览同一 DSH Web 时，操作者可选侧栏会话并让分页返回聊天。客户端订阅当前会话，只有 current 真正换了才调用回聊天，标题与运行状态微调不会触发。替代方法是用原 Web 的侧栏。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:33-59](https://github.com/lehhair/dsh-mobile/blob/1144e6b98419010588cb01a207dfb1b33035ca9f/src/client/index.ts#L33-L59)

实际运行订阅和返回。

<details>
<summary>查看原文（27行）</summary>

```text
export const inject = ['layout', 'sessions']

/**
 * Install the mobile surfaces: the DOM controller (one effect). A
 * current-session change (a session picked from the sidebar page, or a new
 * session started) returns the pager to the chat page — list updates that
 * do not move `current` (running flags, titles) leave it alone.
 * @param ctx - Client root context.
 */
export function apply(ctx: ClientContext): void {
  ctx.effect(() => {
    const controller = new MobileController({
      toggleSidebar: () => ctx.layout.toggleSidebar(),
    })
    controller.mount()
    let lastCurrent = ctx.sessions.list.getSnapshot().current
    const off = ctx.sessions.list.subscribe(() => {
      const next = ctx.sessions.list.getSnapshot().current
      if (next === lastCurrent) return
      lastCurrent = next
      controller.returnToChat()
    })
    return () => {
      off()
      controller.dispose()
    }
  }, 'dsh-mobile: DOM controller')
```

</details>

**依据 2 · 源码核查**：[package.json:31-41](https://github.com/lehhair/dsh-mobile/blob/1144e6b98419010588cb01a207dfb1b33035ca9f/package.json#L31-L41)

Web 和宿主服务。

<details>
<summary>查看原文（11行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-api-session-controller"
      ],
      "platform": "web"
    }
```

</details>

#### 缺口

- 真实触屏是否省手势未知
  **影响**：收益待对照
  **进一步探讨**：记录一次真实设备的导航步骤

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 横向滚动怎样稳定在两页？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

控制器在窄屏响应滚动，先更新翻转与页状态，再启动停止计时。停稳后按当前滑动位置判断最近整页，补齐偏移。宽屏不进入这条逻辑。视图仍是原 Web 会话，适用范围依宿主能否匹配 DOM。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/controller.ts:230-252](https://github.com/lehhair/dsh-mobile/blob/1144e6b98419010588cb01a207dfb1b33035ca9f/src/client/controller.ts#L230-L252)

应用媒体查询及监听。

<details>
<summary>查看原文（23行）</summary>

```text
  mount(): void {
    if (this.#mounted) return
    this.#mounted = true
    const html = document.documentElement
    this.#html = html
    html.dataset.dshMobile = ''

    this.#installViewportMeta()

    this.#mql = window.matchMedia(MOBILE_BREAKPOINT)
    this.#mql.addEventListener('change', this.#onBreakpointChange)

    // Keyboard inset: the visual viewport shrinks when the OS keyboard
    // opens; the composer seat pads itself by the difference (rAF-throttled
    // — the resize fires every frame of the keyboard animation).
    const vv = window.visualViewport
    vv?.addEventListener('resize', this.#requestKeyboard)
    vv?.addEventListener('scroll', this.#requestKeyboard)

    // Keep the active page in place when the viewport width changes within
    // a breakpoint side (rotation / split-screen reflows the page tracks).
    this.#lastInnerWidth = window.innerWidth
    window.addEventListener('resize', this.#onWindowResize)
```

</details>

**依据 2 · 源码核查**：[src/client/controller.ts:494-539](https://github.com/lehhair/dsh-mobile/blob/1144e6b98419010588cb01a207dfb1b33035ca9f/src/client/controller.ts#L494-L539)

翻页、滚动定格。

<details>
<summary>查看原文（46行）</summary>

```text
  /** Live pager driver: PiUI's 3D flip vars follow the scroll, and once the
   *  scroll settles the pager re-snaps to the nearest whole page (a
   *  short-of-page stop is nudged). The state is deliberately NOT synced —
   *  the sidebar stays expanded (always rendered), so a swipe merely parks
   *  the pager; the sidebar column never re-renders. */
  readonly #onPagerScroll = (): void => {
    const frame = findFrame()
    const mobile = this.#mql?.matches ?? false
    if (frame === null || !mobile) return
    this.#updateFlipVars(frame)
    this.#mirrorPage(frame)
    if (this.#settleTimer !== null) window.clearTimeout(this.#settleTimer)
    this.#settleTimer = window.setTimeout(() => {
      this.#settleTimer = null
      this.#settlePager()
    }, SCROLL_SETTLE_MS)
  }

  /** PiUI's flip: progress -1 (sidebar page) … 0 (chat page); the chat card
   *  rotates about the edge toward the swipe side and shrinks, so on the
   *  sidebar page it sinks away leaving only a sliver visible. */
  readonly #updateFlipVars = (frame: HTMLElement): void => {
    const chatLeft = chatPageLeft(frame)
    if (chatLeft <= 0) return
    const progress = Math.max(-1, Math.min(1, (frame.scrollLeft - chatLeft) / chatLeft))
    const abs = Math.abs(progress)
    const right = Math.max(0, progress)
    frame.style.setProperty('--dshm-rotate', `${progress * 10}deg`)
    frame.style.setProperty('--dshm-scale', `${1 - abs * 0.06}`)
    frame.style.setProperty('--dshm-offset-x', `${right * right * -48}px`)
    frame.style.setProperty('--dshm-origin-x', `${50 - progress * 50}%`)
  }

  readonly #settlePager = (): void => {
    const frame = findFrame()
    const mobile = this.#mql?.matches ?? false
    if (frame === null || !mobile) return
    const chatLeft = chatPageLeft(frame)
    if (chatLeft <= 0) return
    const left = frame.scrollLeft
    const nearest: MobilePage = left < chatLeft / 2 ? 'sidebar' : 'chat'
    const target = nearest === 'sidebar' ? 0 : chatLeft
    if (Math.abs(left - target) > 4) {
      frame.scrollTo({ left: target, behavior: 'smooth' })
    }
    this.#mirrorPage(frame)
```

</details>

#### 缺口

- 宿主更新后 DOM 匹配未经验证
  **影响**：页状态可能漂移或无效
  **进一步探讨**：对照旋转、滚动和回聊天

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 键盘遮挡与清理路径有哪些边界？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

客户端以 visualViewport 与窗口高度差形成输入区补偿，缺失视口变化时无法推断实际遮挡。退出时解除观察器、各类监听和定时器，并恢复或移除自己管理的 viewport 元素。实际浏览器及辅助功能兼容待验。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/controller.ts:306-356](https://github.com/lehhair/dsh-mobile/blob/1144e6b98419010588cb01a207dfb1b33035ca9f/src/client/controller.ts#L306-L356)

清理监听与回收视口。

<details>
<summary>查看原文（51行）</summary>

```text
  dispose(): void {
    if (!this.#mounted || this.#disposed) return
    this.#disposed = true
    this.#mounted = false
    this.#frameObserver?.disconnect()
    this.#frameObserver = null
    this.#rootObserver?.disconnect()
    this.#rootObserver = null
    this.#composerObserver?.disconnect()
    this.#composerObserver = null
    this.#marqueeRO?.disconnect()
    this.#marqueeRO = null
    // Leave the model label as the stock ellipsis render (no marquee trail).
    if (this.#marqueeLabel !== null) {
      const label = this.#marqueeLabel
      label.removeAttribute('data-dshm-marquee')
      label.style.removeProperty('--dshm-marquee-duration')
      const runner = label.firstElementChild
      if (runner !== null && runner.hasAttribute('data-dshm-marquee-runner')) {
        // Unwrap keeping the FIRST item's text (the original nodes — the
        // second item is the seamless-loop clone).
        const original = runner.firstElementChild?.firstChild ?? null
        runner.remove()
        if (original !== null) label.append(original)
      }
    }
    this.#marqueeLabel = null
    this.#mql?.removeEventListener('change', this.#onBreakpointChange)
    this.#mql = null
    window.removeEventListener('resize', this.#onWindowResize)
    window.visualViewport?.removeEventListener('resize', this.#requestKeyboard)
    window.visualViewport?.removeEventListener('scroll', this.#requestKeyboard)
    document.removeEventListener('click', this.#onDocClickCapture, true)
    document.removeEventListener('pointerdown', this.#onPointerDownCapture, true)
    document.removeEventListener('focusin', this.#onFocusInCapture, true)
    document.removeEventListener('keydown', this.#onComposerKeyDown, true)
    for (const timer of [this.#keyboardFrame, this.#mountFrame, this.#resizeTimer, this.#settleTimer, this.#marqueeFrame, this.#returnTimer]) {
      if (timer !== null) (timer === this.#keyboardFrame || timer === this.#mountFrame || timer === this.#marqueeFrame ? cancelAnimationFrame : window.clearTimeout)(timer)
    }
    this.#keyboardFrame = null
    this.#mountFrame = null
    this.#resizeTimer = null
    this.#settleTimer = null
    this.#marqueeFrame = null
    this.#returnTimer = null
    const frame = findFrame()
    if (frame !== null) frame.removeEventListener('scroll', this.#onPagerScroll)
    if (this.#viewportMeta !== null) {
      if (this.#viewportOriginal !== null) this.#viewportMeta.content = this.#viewportOriginal
      else this.#viewportMeta.remove()
      this.#viewportMeta = null
```

</details>

**依据 2 · 源码核查**：[src/client/controller.ts:621-636](https://github.com/lehhair/dsh-mobile/blob/1144e6b98419010588cb01a207dfb1b33035ca9f/src/client/controller.ts#L621-L636)

可视视口和键盘变量。

<details>
<summary>查看原文（16行）</summary>

```text
  readonly #requestKeyboard = (): void => {
    if (this.#keyboardFrame !== null) return
    this.#keyboardFrame = requestAnimationFrame(() => {
      this.#keyboardFrame = null
      this.#updateKeyboardInset()
    })
  }

  readonly #updateKeyboardInset = (): void => {
    const html = this.#html
    if (html === null) return
    const vv = window.visualViewport
    const inset = vv !== null && vv.height < window.innerHeight
      ? Math.max(0, window.innerHeight - vv.height - vv.offsetTop)
      : 0
    html.style.setProperty('--dshm-keyboard-inset', `${inset}px`)
```

</details>

#### 缺口

- 移动系统和输入法未测
  **影响**：键盘可能盖住输入
  **进一步探讨**：在可退回桌面的环境验证键盘与退出

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 何时值得试用或继续原布局？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

清单 private 且开发依赖有本地链接，不能直接假设 npm 可安装。已有可信产物的维护者可在独立 Web 配置比较原布局和插件，从选会话到输入第一条消息的耗时及遮挡次数。关闭后检查原布局能否恢复。缺部署产物、宿主服务或设备复测就保持观察。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-16](https://github.com/lehhair/dsh-mobile/blob/1144e6b98419010588cb01a207dfb1b33035ca9f/package.json#L2-L16)

私有包和客户端导出。

<details>
<summary>查看原文（15行）</summary>

```text
  "name": "@dsh-external/dsh-mobile",
  "description": "DSH mobile-friendly web UI plugin (PiUI chat-pager mode): on narrow screens the stock three-column frame becomes a horizontal scroll-snap pager — sidebar | chat — with the chat column rendered completely untouched as a flush rounded card with a PiUI-style 3D flip; swipe or the top-left button flips pages, a settle re-snap always lands on a whole page, and the sidebar page shares the chat background. Safe-area + virtual-keyboard insets, touch-sized controls, hidden scrollbars on coarse pointers. Pure client-side adaptation over the stock frame — zero core changes, works on official dsh 0.1.2+ distributions.",
  "version": "0.1.6",
  "private": true,
  "type": "module",
  "main": "lib/index.js",
  "types": "lib/index.d.ts",
  "exports": {
    ".": {
      "types": "./lib/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": "./lib/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
```

</details>

**依据 2 · 源码核查**：[package.json:32-55](https://github.com/lehhair/dsh-mobile/blob/1144e6b98419010588cb01a207dfb1b33035ca9f/package.json#L32-L55)

加载服务和本地开发依赖。

<details>
<summary>查看原文（24行）</summary>

```text
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-layout",
        "@deepseek-ai/dsh-api-session-controller"
      ],
      "platform": "web"
    }
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-client-ui-primitives": "*",
    "@deepseek-ai/dsh-client-ui-slots": "*",
    "cordis": "^4.0.0-rc.7",
    "react": "^18.2.0"
  },
  "devDependencies": {
    "@deepseek-ai/dsh-api-session-controller": "link:../dsh2026/deepseek-harness/packages/api/session-controller",
    "@deepseek-ai/dsh-client-locale": "link:../dsh2026/deepseek-harness/packages/client/locale",
    "@deepseek-ai/dsh-client-test-runtime": "link:../dsh2026/deepseek-harness/packages/test-support/client-runtime",
    "@deepseek-ai/dsh-client-ui-layout": "link:../dsh2026/deepseek-harness/packages/client/ui-layout",
    "@deepseek-ai/dsh-client-ui-primitives": "link:../dsh2026/deepseek-harness/packages/client/ui-primitives",
    "@deepseek-ai/dsh-client-ui-renderer": "link:../dsh2026/deepseek-harness/packages/client/ui-renderer",
```

</details>

**依据 3 · 源码核查**：[src/client/index.ts:42-59](https://github.com/lehhair/dsh-mobile/blob/1144e6b98419010588cb01a207dfb1b33035ca9f/src/client/index.ts#L42-L59)

与宿主作用域解绑。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx: ClientContext): void {
  ctx.effect(() => {
    const controller = new MobileController({
      toggleSidebar: () => ctx.layout.toggleSidebar(),
    })
    controller.mount()
    let lastCurrent = ctx.sessions.list.getSnapshot().current
    const off = ctx.sessions.list.subscribe(() => {
      const next = ctx.sessions.list.getSnapshot().current
      if (next === lastCurrent) return
      lastCurrent = next
      controller.returnToChat()
    })
    return () => {
      off()
      controller.dispose()
    }
  }, 'dsh-mobile: DOM controller')
```

</details>

#### 缺口

- 安装路径和真实设备结果未知
  **影响**：仅看源码无法支持部署
  **进一步探讨**：准备可撤销测试配置再比较

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

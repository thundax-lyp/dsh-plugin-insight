# Maid Atelier

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[357279e](https://github.com/Small-tailqwq/dsh-deep-whale/tree/357279e884af4e18992fc831dd161da6258b299d/maid-atelier)

<!-- BEGIN META -->
[![GitHub ★ 3,163](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C163&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Small-tailqwq/dsh-deep-whale) [![npm 30d 50,771](https://img.shields.io/static/v1?label=npm+30d&message=50%2C771&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@smalltailqwq/dsh-client-ui-skin-maid-atelier) [![最新发布 2026-11-27](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-27&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@smalltailqwq/dsh-client-ui-skin-maid-atelier)
<!-- END META -->

> **功能**：在 DSH Web 替换视觉风格，适配宿主窄屏侧栏与聊天中的嵌入表面。

> **亮点**：[Q01](#research-q01) 窄屏抽屉几何跟随宿主，扩宽具备尺寸限制的嵌入内容。

> **主要限制**：[Q03](#research-q03) 目标宿主卸载能否清理样式及监听？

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
  - [Q01 · 改版如何改变窄屏切会话和读取回复？](#detail-section-11)
  - [Q02 · 宿主抽屉、设置溢出和输入区如何协作？](#detail-section-12)
  - [Q03 · 资源、宿主版本与退出边界如何？](#detail-section-13)
  - [Q04 · 是否值得采用，如何建立对照与退出条件？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 窄屏切会话并浏览包含嵌入内容的回复。

宿主默认界面和上一份固定版皮肤研究。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 宿主抽屉协作 | 切会话与关闭抽屉 | 宿主提供标记、宽度和槽位 |
| Markdown 宽度 | 显示含嵌入布局的回复 | 当前选择器和浏览器样式契约 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 布局及 Cordis | 是 | 客户端装配并读取宿主槽位 | 皮肤行为可能脱离目标结构 |
| 皮肤资源清单 | 是 | 加载宿主允许的插画 | 资源缺失时表现待确认 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 比较 | 测试用户在默认和皮肤复做侧栏切换与嵌入回复 | 交互与显示均可用 |
| 退出 | 禁用皮肤后检查宿主恢复 | 异常则恢复测试配置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 图像和客户端资源 | 安装、浏览器和宿主验证 | 未测资源开销 |
| 维护 | 未见单独服务 | 宿主升级复核 | 兼容投入未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 窄屏导航 | 宿主抽屉标记进入自动收起 | 真实点击改善 |
| 嵌入阅读 | 尺寸 containment 后扩宽 | 流式响应中的性能和覆盖 |

> **思考**：[Q03](#research-q03) 目标宿主卸载能否清理样式及监听？

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 窄屏抽屉几何跟随宿主，扩宽具备尺寸限制的嵌入内容。

宿主状态检测、事件所有权与资源清理分别验证。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 目标宿主卸载能否清理样式及监听？

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 测试配置观察主题与窄屏任务。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码核查及测试静读，执行未验收。

- 已检查：作者 README、包清单、源码路径 maid-atelier/cordis.patch.yml、maid-atelier/lib/index.js、maid-atelier/package.json、maid-atelier/src/client/composer-phase.ts、maid-atelier/src/client/index.ts、maid-atelier/src/client/markdown-width.ts、maid-atelier/src/client/mobile-drawer.ts、maid-atelier/src/client/settings-navigation.ts、maid-atelier/tests/host-drawer.spec.ts 及固定范围 inventory；组件：maid-atelier。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅 maid-atelier 子目录；未据此评价同仓皮肤。
- 下一步：仅固定源码及静态测试断言，未运行目标代码。

**分析版本**

- **仓库**：[Small-tailqwq/dsh-deep-whale](https://github.com/Small-tailqwq/dsh-deep-whale)
- **版本号**：0.2.0-alpha.1（[固定提交 357279e](https://github.com/Small-tailqwq/dsh-deep-whale/tree/357279e884af4e18992fc831dd161da6258b299d)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 窄屏真实任务与嵌入宽度可能更稳定。

仅固定源码及静态测试断言，未运行目标代码。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 5 | 93 | — | — | 1820 |
| .js | source | 2 | 3928 | 3555 | 449 | — |
| .ts | source | 30 | 4209 | 3309 | 586 | — |
| .ts | test | 18 | 6980 | 5846 | 502 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/Small-tailqwq/dsh-deep-whale/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 17](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=17&color=737b86&logo=github)](https://github.com/Small-tailqwq/dsh-deep-whale/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 18](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=18&color=737b86&logo=github)](https://github.com/Small-tailqwq/dsh-deep-whale/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照正式原稿 811fa53b 的旧 Q01–Q04 与固定 357279e8 的 maid-atelier 子树，核对窄屏使用、布局机制、释放成本和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 改版如何改变窄屏切会话和读取回复？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

窄屏 Web 用户侧栏切换后，当前皮肤根据宿主抽屉状态选择是否关闭。CSS 静态断言规定几何与滚动交宿主，只改 Web 开关样式和皮肤叠层，并避免叠层吞掉抽屉点击。新增 Markdown 宽度逻辑只在候选嵌入表面实际具备 size containment 时扩宽消息气泡，常规短回复继续紧凑。旧稿记录的 macOS 非抽屉底色是上一轮增量，当前也有宿主抽屉兼容修订，实际手势和视觉收益待验证。

#### 证据与依据

**依据 1 · 源码核查**：[maid-atelier/tests/host-drawer.spec.ts:41-77](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/tests/host-drawer.spec.ts#L41-L77)

静态断言侧栏几何交宿主、Web 开关与叠层

<details>
<summary>查看原文（37行）</summary>

```text
  it('leaves the drawer geometry to the host', () => {
    // The retired phone-navigation modes rebuilt the collapsed column as a
    // corner button or a top bar; the host's drawer hides and inerts that
    // column, so no skin rule may restyle the frame or the column per mode.
    expect(CSS).not.toContain('data-maid-nav-mode')
    expect(CSS).not.toMatch(/\[data-slot='root'\] > div\[class\*='frame'\][^{]*\{[^}]*display: flex/)
    // The manifest asks for `standalone` like the host's, so the browser keeps
    // the status bar and no column has to pad the top inset itself.
    expect(CSS).not.toMatch(/\[data-sidebar-drawer\] > \[class\*='sidebarCol'\] \{[^}]*padding-top/)
    const pageIcons = readFileSync(resolve(process.cwd(), 'src/client/page-icons.ts'), 'utf8')
    expect(pageIcons).toContain("display: 'standalone'")
  })

  it('dresses only the web drawer opener and publishes its clearance', () => {
    const frame = declarations("html:not([data-platform]) body[data-dsh-maid-atelier]\n  [id='root'] > div[data-slot='root'] > div[class*='frame'][data-sidebar-drawer]")
    expect(frame).toContain('--dsh-frame-leading-clearance: 64px')
    const opener = declarations("html:not([data-platform]) body[data-dsh-maid-atelier]\n  div[class*='frame'][data-sidebar-drawer] [data-shell-leading] button")
    expect(opener).toMatch(/width: 44px;\s*height: 44px;/)
    // Desktop seats (macOS traffic-light row) keep the native opener untouched.
    expect(CSS).not.toContain('data-sidebar-opener')
  })

  it('leaves the session list scroll handoff to the host', () => {
    expect(CSS).not.toMatch(/\[class\*='listArea'\][^{]*\{[^}]*overflow-y: auto/)
  })

  it('keeps the shell overlay layer above the skin chrome and below the open drawer', () => {
    // The host stacks the drawer mask (70) and column (71) over the overlay
    // layer; a full-frame overlay entry must not swallow drawer taps (#253).
    const overlay = declarations('body[data-dsh-maid-atelier] [data-shell-overlay]')
    const z = Number(/z-index: (\d+);/.exec(overlay)?.[1])
    const tiers = [...CSS.matchAll(/^body\[data-dsh-maid-atelier\][^{]*\{[^}]*?z-index: (\d+);/gm)]
      .map(match => Number(match[1]))
    // Above the header (21), leading seat (22) and fullscreen / Cordis panels (40).
    expect(z).toBeGreaterThan(40)
    expect(z).toBeLessThan(70)
    expect(Math.max(...tiers.filter(tier => tier !== z && tier < 100))).toBeLessThan(z)
```

</details>

**依据 2 · 源码核查**：[maid-atelier/src/client/mobile-drawer.ts:61-76](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/mobile-drawer.ts#L61-L76)

以宿主标记、折叠状态及列宽判定

<details>
<summary>查看原文（16行）</summary>

```text
  const drawerOpen = (): boolean => doc.querySelector(DRAWER_FRAME_SELECTOR) !== null
    && doc.querySelector('div[data-sidebar-collapsed]') === null
    && (doc.querySelector(SIDEBAR_COLUMN_SELECTOR)?.getBoundingClientRect().width ?? 0) > 0

  const closeDrawer = (): void => {
    if (!drawerOpen()) return
    doc.querySelector(SIDEBAR_COLUMN_SELECTOR)
      ?.querySelector<HTMLElement>("button[class*='toggle']")
      ?.click()
  }

  /** Gestures that keep the drawer open: its own chrome, a popup, a drag handle. */
  const ownsGesture = (target: Element): boolean => target.closest(SIDEBAR_COLUMN_SELECTOR) !== null
    || target.closest(ROW_AFFORDANCE_SELECTOR) !== null
    || target.closest(DRAG_HANDLE_SELECTOR) !== null
    || doc.querySelector(OPEN_POPUP_SELECTOR) !== null
```

</details>

**依据 3 · 源码核查**：[maid-atelier/src/client/markdown-width.ts:52-67](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/markdown-width.ts#L52-L67)

计算样式只匹配会移除内在宽度的 containment

<details>
<summary>查看原文（16行）</summary>

```text
/** Only size containment drops intrinsic width: `scroll-state` containers and
 * `contain: content` keep it, while `contain: strict` implies size. */
function hasSizeContainment(element: Element): boolean {
  const view = element.ownerDocument.defaultView
  if (view === null) return false
  const style = view.getComputedStyle(element)
  return hasToken(style.getPropertyValue('container-type'), SIZE_CONTAINER_TYPES)
    || hasToken(style.getPropertyValue('contain'), SIZE_CONTAIN_VALUES)
}

function hasSizeContainedElement(root: Element, includeRoot: boolean): boolean {
  if (includeRoot && !isCompactElement(root) && hasSizeContainment(root)) return true
  for (const element of root.querySelectorAll('*')) {
    if (!isCompactElement(element) && hasSizeContainment(element)) return true
  }
  return false
```

</details>

**依据 4 · 源码核查**：[maid-atelier/src/client/markdown-width.ts:118-152](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/markdown-width.ts#L118-L152)

判定宽度并合批，每轮扫描维护租约

<details>
<summary>查看原文（35行）</summary>

```text
  const scan = (root: HTMLElement): void => {
    if (!root.isConnected || !root.matches(MARKDOWN_SELECTOR)) {
      write(root, false)
      watchWidth(root, false)
      return
    }
    const wide = hasSizeContainedElement(root, false)
    write(root, wide)
    watchWidth(root, !wide && hasCandidateElement(root, false))
  }

  const flushPending = (): void => {
    scheduled = undefined
    const roots = [...pendingRoots]
    pendingRoots.clear()
    roots.forEach(scan)
  }

  const scheduleFlush = (): void => {
    if (scheduled !== undefined) return
    if (typeof requestAnimationFrame === 'function') {
      scheduledWithAnimationFrame = true
      scheduled = requestAnimationFrame(flushPending)
    } else {
      scheduledWithAnimationFrame = false
      scheduled = setTimeout(flushPending, 0) as unknown as number
    }
  }

  const cancelFlush = (): void => {
    if (scheduled === undefined) return
    if (scheduledWithAnimationFrame) cancelAnimationFrame(scheduled)
    else clearTimeout(scheduled)
    scheduled = undefined
    pendingRoots.clear()
```

</details>

#### 缺口

- 无目标宿主人机操作记录
  **影响**：不能确认窄屏命中率或长回复流畅度
  **进一步探讨**：同一宿主对照默认与皮肤，在窄屏切会话与加载嵌入式回复

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 宿主抽屉、设置溢出和输入区如何协作？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

旧稿的固定宽度门槛已换成宿主抽屉标记、无折叠标记且列宽为正。弹层与拖柄优先，内置会话操作保留，普通会话和新建会话由宿主处理再收起。设置列表仍按剩余滚动高度大于 1 显示提示，恢复时检查属性依旧由皮肤写入。输入区阶段优先从归属主会话拿；启用嵌入输入区时才读嵌入内容阶段。布局依赖宿主 DOM 标记、槽位和样式结构。

#### 证据与依据

**依据 1 · 源码核查**：[maid-atelier/src/client/mobile-drawer.ts:61-76](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/mobile-drawer.ts#L61-L76)

以宿主标记、折叠状态及列宽判定

<details>
<summary>查看原文（16行）</summary>

```text
  const drawerOpen = (): boolean => doc.querySelector(DRAWER_FRAME_SELECTOR) !== null
    && doc.querySelector('div[data-sidebar-collapsed]') === null
    && (doc.querySelector(SIDEBAR_COLUMN_SELECTOR)?.getBoundingClientRect().width ?? 0) > 0

  const closeDrawer = (): void => {
    if (!drawerOpen()) return
    doc.querySelector(SIDEBAR_COLUMN_SELECTOR)
      ?.querySelector<HTMLElement>("button[class*='toggle']")
      ?.click()
  }

  /** Gestures that keep the drawer open: its own chrome, a popup, a drag handle. */
  const ownsGesture = (target: Element): boolean => target.closest(SIDEBAR_COLUMN_SELECTOR) !== null
    || target.closest(ROW_AFFORDANCE_SELECTOR) !== null
    || target.closest(DRAG_HANDLE_SELECTOR) !== null
    || doc.querySelector(OPEN_POPUP_SELECTOR) !== null
```

</details>

**依据 2 · 源码核查**：[maid-atelier/src/client/mobile-drawer.ts:130-161](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/mobile-drawer.ts#L130-L161)

等宿主选中会话后关抽屉，内嵌按钮排除并清理监听

<details>
<summary>查看原文（32行）</summary>

```text
    // drawer is already closed by now, so this is a no-op.
    if (drawerOpen() && dismissOutside(target)) return

    // Row-internal affordances (overflow menu, inline rename, popovers) own the
    // gesture and keep the drawer open.
    if (target.closest(ROW_AFFORDANCE_SELECTOR) !== null) return
    const row = target.closest(SESSION_ROW_SELECTOR)
    const newSession = target.closest<HTMLElement>("button[class*='newSession']")
    if (row === null && newSession === null) return
    if (target.closest(SIDEBAR_COLUMN_SELECTOR) === null) return
    // A row carries a nested "Session actions" control that has no aria-haspopup,
    // so it is recognised structurally instead.
    const control = target.closest('button, [role="button"], a')
    if (control !== null && row !== null && control !== row && row.contains(control)) return
    if (!drawerOpen() || pendingFrame !== null) return
    // Let the host apply the selection first, then close the overlay.
    pendingFrame = view.requestAnimationFrame(() => {
      pendingFrame = null
      closeDrawer()
    })
  }

  doc.addEventListener('pointerdown', onPointerDown, true)
  doc.addEventListener('pointercancel', onPointerCancel, true)
  doc.addEventListener('mousedown', onMouseDown, true)
  doc.addEventListener('click', onClick, true)
  return () => {
    doc.removeEventListener('pointerdown', onPointerDown, true)
    doc.removeEventListener('pointercancel', onPointerCancel, true)
    doc.removeEventListener('mousedown', onMouseDown, true)
    doc.removeEventListener('click', onClick, true)
    if (pendingFrame !== null) view.cancelAnimationFrame(pendingFrame)
```

</details>

**依据 3 · 源码核查**：[maid-atelier/src/client/settings-navigation.ts:43-79](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/settings-navigation.ts#L43-L79)

设置溢出提示以及条件恢复

<details>
<summary>查看原文（37行）</summary>

```text
  const update = (): void => {
    if (!active || nav === null || list === null) return
    const more = list.scrollHeight - list.clientHeight - Math.max(0, list.scrollTop) > 1
    writtenMore = more ? '' : null
    if (nav.getAttribute(MORE_ATTRIBUTE) === writtenMore) return
    if (writtenMore === null) nav.removeAttribute(MORE_ATTRIBUTE)
    else nav.setAttribute(MORE_ATTRIBUTE, writtenMore)
  }

  const detach = (): void => {
    resizeObserver?.disconnect()
    resizeObserver = undefined
    list?.removeEventListener('scroll', update)
    if (nav !== null && nav.getAttribute(MORE_ATTRIBUTE) === writtenMore) {
      if (originalMore === null) nav.removeAttribute(MORE_ATTRIBUTE)
      else nav.setAttribute(MORE_ATTRIBUTE, originalMore)
    }
    nav = null
    list = null
  }

  const synchronize = (): void => {
    if (!active) return
    const nextNav = body.querySelector<HTMLElement>(NAV_SELECTOR)
    const nextList = nextNav?.querySelector<HTMLElement>(':scope > :last-child') ?? null
    if (nav !== nextNav || list !== nextList) {
      detach()
      nav = nextNav
      list = nextList
      originalMore = nav?.getAttribute(MORE_ATTRIBUTE) ?? null
      writtenMore = originalMore
      if (list !== null) {
        try {
          list.addEventListener('scroll', update, { passive: true })
          if (typeof ResizeObserver !== 'undefined') {
            resizeObserver = new ResizeObserver(update)
            resizeObserver.observe(list)
```

</details>

**依据 4 · 源码核查**：[maid-atelier/src/client/composer-phase.ts:34-49](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/composer-phase.ts#L34-L49)

主会话与显式启用的嵌入会话分开读阶段

<details>
<summary>查看原文（16行）</summary>

```text
function embeddedEnabled(element: Element): boolean {
  return element.ownerDocument.documentElement.getAttribute(EMBEDDED_ATTRIBUTE) === 'on'
}

/** 'hero' | 'active' | 'settling' for a composer the visibility modes may drive. */
export function conversationPhaseOf(element: Element): string | undefined {
  const root = phaseRootOf(element)
  if (root !== null) return root.dataset.phase
  if (!embeddedEnabled(element)) return undefined
  return contentRootOf(element)?.dataset.contentPhase
}

/** True when `element` is the root whose phase attribute decides its seats. */
export function isConversationPhaseRoot(element: Element): boolean {
  return phaseRootOf(element) === element || contentRootOf(element) === element
}
```

</details>

#### 缺口

- 真实浏览器与宿主各套 DOM 未运行
  **影响**：宿主结构变化可能影响自动关闭和宽度处理
  **进一步探讨**：用目标 Web 以及对应 macOS 测试配置检查宽度、主会话和嵌入会话

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 资源、宿主版本与退出边界如何？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

子包提供 Host 与 Web client 出口，补丁装配自身，客户端注入宿主布局。清单列出 Cordis ^4.0.1 和 DSH >=0.2.3-alpha.2 <0.2.4-0 的 peer 范围，DSH 条目被标为 optional。宿主资源路由只允许清单内符合命名约束的资源。卸载释放布局租约和临时标记，新增宽度处理也取消待执行任务、观察及属性租约。固定源码可以定位退出路径，仍需核查真机卸载及其他皮肤、素材许可和发布件来源。

#### 证据与依据

**依据 1 · 源码核查**：[maid-atelier/package.json:5-22](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/package.json#L5-L22)

版本、包入口、客户端注入与补丁

<details>
<summary>查看原文（18行）</summary>

```text
  "version": "0.2.0-alpha.1",
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./skin.json": "./skin.json",
    "./locale/*.json": "./locale/*.json",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": ["@deepseek-ai/dsh-client-ui-layout"],
      "platform": "web"
    }
```

</details>

**依据 2 · 源码核查**：[maid-atelier/cordis.patch.yml:5-7](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/cordis.patch.yml#L5-L7)

真实装配 Maid Atelier 子包

```text
- insert:
    - id: ui-skin-maid-atelier
      name: '@smalltailqwq/dsh-client-ui-skin-maid-atelier'
```

**依据 3 · 源码核查**：[maid-atelier/package.json:38-49](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/package.json#L38-L49)

发布配置及 Cordis 与 DSH peer 范围

<details>
<summary>查看原文（12行）</summary>

```text
  "publishConfig": {
    "access": "public",
    "registry": "https://registry.npmjs.org/"
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.1",
    "@deepseek-ai/dsh": ">=0.2.3-alpha.2 <0.2.4-0"
  },
  "peerDependenciesMeta": {
    "@deepseek-ai/dsh": {
      "optional": true
    }
```

</details>

**依据 4 · 源码核查**：[maid-atelier/lib/index.js:15-29](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/lib/index.js#L15-L29)

资源路由核验允许清单及文件名

<details>
<summary>查看原文（15行）</summary>

```text
					return;
				}
				const pathname = new URL(req.url ?? "/", "http://localhost").pathname;
				const file = pathname.slice(prefix.length + 1);
				if (!pathname.startsWith(`${prefix}/`) || !allowed.has(file) || !/^[a-f0-9]{64}\.(png|webp)$/.test(file)) {
					res.writeHead(404).end();
					return;
				}
				let bytes;
				try {
					bytes = await readFile(new URL(file, directory));
				} catch (error) {
					if (error.code !== "ENOENT") throw error;
					res.writeHead(404).end();
					return;
```

</details>

**依据 5 · 源码核查**：[maid-atelier/src/client/index.ts:596-625](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/index.ts#L596-L625)

清理阶段、绘制、属性租约和观察器

<details>
<summary>查看原文（30行）</summary>

```text
  ctx.effect(() => () => {
    delete body.dataset.dshMaidAtelier
    delete body.dataset.maidComposerMotion
    delete body.dataset.maidSidebarCompact
    delete body.dataset.maidSidebarSize
    for (const [attribute, value] of previousProjectedStates) {
      if (value === null) body.removeAttribute(attribute)
      else body.setAttribute(attribute, value)
    }
    disposeMaidComposerCapsule()
    disposeMaidComposerScroll()
    disposeMaidTableCards()
    disposeMaidMarkdownWidth()
    if (composerMotionTimer !== undefined) clearTimeout(composerMotionTimer)
    if (viewportResizeTimer !== undefined) clearTimeout(viewportResizeTimer)
    if (handleViewportResize !== undefined) window.removeEventListener('resize', handleViewportResize)
    layoutResizeLease.release()
    lowPowerLease.release()
    foreignShellLease.release()
    if (railSearchFocusFrame !== undefined) cancelAnimationFrame(railSearchFocusFrame)
    if (recoverRailSearchFocus !== undefined) {
      document.removeEventListener('click', recoverRailSearchFocus)
    }
    observer?.disconnect()
    clearSidebarCarriers()
    taggedSettingsOverlay?.removeAttribute(SETTINGS_OVERLAY_ATTRIBUTE)
    taggedSettingsOverlay = null
    themeColorObserver?.disconnect()
    if (titlebarOverlay !== undefined && syncTitlebarHeight !== undefined) {
      titlebarOverlay.removeEventListener('geometrychange', syncTitlebarHeight)
```

</details>

**依据 6 · 源码核查**：[maid-atelier/src/client/markdown-width.ts:239-254](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/markdown-width.ts#L239-L254)

异常与卸载清走宽度观察及属性

<details>
<summary>查看原文（16行）</summary>

```text
  } catch (error) {
    cancelFlush()
    observer?.disconnect()
    releaseWatches()
    for (const root of [...wideRoots]) write(root, false)
    throw error
  }

  return {
    dispose(): void {
      cancelFlush()
      observer?.disconnect()
      releaseWatches()
      for (const root of [...wideRoots]) write(root, false)
      wideRoots.clear()
    },
```

</details>

#### 缺口

- 未做真实启停与分发、授权验证
  **影响**：不能把源码可释放性视为宿主卸载成功
  **进一步探讨**：测试配置安装后重复卸载，检查资源与菜单、临时 DOM 标记及恢复效果

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 是否值得采用，如何建立对照与退出条件？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

偏好这套视觉且常在窄屏切会话的用户可观察该插件。用宿主默认界面作为对照，再测试收起、弹层操作、不同回复类型的宽度和撤回。依赖宿主维护窗口，测试和后续兼容成本比图像资源更值得量；若选中失败、弹层误关、布局退化或退出残留，恢复默认界面。源码未提供时延、用户效率、真实恢复或跨版本证据。

#### 证据与依据

**依据 1 · 源码核查**：[maid-atelier/tests/host-drawer.spec.ts:41-77](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/tests/host-drawer.spec.ts#L41-L77)

静态断言侧栏几何交宿主、Web 开关与叠层

<details>
<summary>查看原文（37行）</summary>

```text
  it('leaves the drawer geometry to the host', () => {
    // The retired phone-navigation modes rebuilt the collapsed column as a
    // corner button or a top bar; the host's drawer hides and inerts that
    // column, so no skin rule may restyle the frame or the column per mode.
    expect(CSS).not.toContain('data-maid-nav-mode')
    expect(CSS).not.toMatch(/\[data-slot='root'\] > div\[class\*='frame'\][^{]*\{[^}]*display: flex/)
    // The manifest asks for `standalone` like the host's, so the browser keeps
    // the status bar and no column has to pad the top inset itself.
    expect(CSS).not.toMatch(/\[data-sidebar-drawer\] > \[class\*='sidebarCol'\] \{[^}]*padding-top/)
    const pageIcons = readFileSync(resolve(process.cwd(), 'src/client/page-icons.ts'), 'utf8')
    expect(pageIcons).toContain("display: 'standalone'")
  })

  it('dresses only the web drawer opener and publishes its clearance', () => {
    const frame = declarations("html:not([data-platform]) body[data-dsh-maid-atelier]\n  [id='root'] > div[data-slot='root'] > div[class*='frame'][data-sidebar-drawer]")
    expect(frame).toContain('--dsh-frame-leading-clearance: 64px')
    const opener = declarations("html:not([data-platform]) body[data-dsh-maid-atelier]\n  div[class*='frame'][data-sidebar-drawer] [data-shell-leading] button")
    expect(opener).toMatch(/width: 44px;\s*height: 44px;/)
    // Desktop seats (macOS traffic-light row) keep the native opener untouched.
    expect(CSS).not.toContain('data-sidebar-opener')
  })

  it('leaves the session list scroll handoff to the host', () => {
    expect(CSS).not.toMatch(/\[class\*='listArea'\][^{]*\{[^}]*overflow-y: auto/)
  })

  it('keeps the shell overlay layer above the skin chrome and below the open drawer', () => {
    // The host stacks the drawer mask (70) and column (71) over the overlay
    // layer; a full-frame overlay entry must not swallow drawer taps (#253).
    const overlay = declarations('body[data-dsh-maid-atelier] [data-shell-overlay]')
    const z = Number(/z-index: (\d+);/.exec(overlay)?.[1])
    const tiers = [...CSS.matchAll(/^body\[data-dsh-maid-atelier\][^{]*\{[^}]*?z-index: (\d+);/gm)]
      .map(match => Number(match[1]))
    // Above the header (21), leading seat (22) and fullscreen / Cordis panels (40).
    expect(z).toBeGreaterThan(40)
    expect(z).toBeLessThan(70)
    expect(Math.max(...tiers.filter(tier => tier !== z && tier < 100))).toBeLessThan(z)
```

</details>

**依据 2 · 源码核查**：[maid-atelier/src/client/mobile-drawer.ts:130-161](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/mobile-drawer.ts#L130-L161)

等宿主选中会话后关抽屉，内嵌按钮排除并清理监听

<details>
<summary>查看原文（32行）</summary>

```text
    // drawer is already closed by now, so this is a no-op.
    if (drawerOpen() && dismissOutside(target)) return

    // Row-internal affordances (overflow menu, inline rename, popovers) own the
    // gesture and keep the drawer open.
    if (target.closest(ROW_AFFORDANCE_SELECTOR) !== null) return
    const row = target.closest(SESSION_ROW_SELECTOR)
    const newSession = target.closest<HTMLElement>("button[class*='newSession']")
    if (row === null && newSession === null) return
    if (target.closest(SIDEBAR_COLUMN_SELECTOR) === null) return
    // A row carries a nested "Session actions" control that has no aria-haspopup,
    // so it is recognised structurally instead.
    const control = target.closest('button, [role="button"], a')
    if (control !== null && row !== null && control !== row && row.contains(control)) return
    if (!drawerOpen() || pendingFrame !== null) return
    // Let the host apply the selection first, then close the overlay.
    pendingFrame = view.requestAnimationFrame(() => {
      pendingFrame = null
      closeDrawer()
    })
  }

  doc.addEventListener('pointerdown', onPointerDown, true)
  doc.addEventListener('pointercancel', onPointerCancel, true)
  doc.addEventListener('mousedown', onMouseDown, true)
  doc.addEventListener('click', onClick, true)
  return () => {
    doc.removeEventListener('pointerdown', onPointerDown, true)
    doc.removeEventListener('pointercancel', onPointerCancel, true)
    doc.removeEventListener('mousedown', onMouseDown, true)
    doc.removeEventListener('click', onClick, true)
    if (pendingFrame !== null) view.cancelAnimationFrame(pendingFrame)
```

</details>

**依据 3 · 源码核查**：[maid-atelier/src/client/markdown-width.ts:118-152](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/markdown-width.ts#L118-L152)

判定宽度并合批，每轮扫描维护租约

<details>
<summary>查看原文（35行）</summary>

```text
  const scan = (root: HTMLElement): void => {
    if (!root.isConnected || !root.matches(MARKDOWN_SELECTOR)) {
      write(root, false)
      watchWidth(root, false)
      return
    }
    const wide = hasSizeContainedElement(root, false)
    write(root, wide)
    watchWidth(root, !wide && hasCandidateElement(root, false))
  }

  const flushPending = (): void => {
    scheduled = undefined
    const roots = [...pendingRoots]
    pendingRoots.clear()
    roots.forEach(scan)
  }

  const scheduleFlush = (): void => {
    if (scheduled !== undefined) return
    if (typeof requestAnimationFrame === 'function') {
      scheduledWithAnimationFrame = true
      scheduled = requestAnimationFrame(flushPending)
    } else {
      scheduledWithAnimationFrame = false
      scheduled = setTimeout(flushPending, 0) as unknown as number
    }
  }

  const cancelFlush = (): void => {
    if (scheduled === undefined) return
    if (scheduledWithAnimationFrame) cancelAnimationFrame(scheduled)
    else clearTimeout(scheduled)
    scheduled = undefined
    pendingRoots.clear()
```

</details>

**依据 4 · 源码核查**：[maid-atelier/src/client/index.ts:596-625](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/index.ts#L596-L625)

清理阶段、绘制、属性租约和观察器

<details>
<summary>查看原文（30行）</summary>

```text
  ctx.effect(() => () => {
    delete body.dataset.dshMaidAtelier
    delete body.dataset.maidComposerMotion
    delete body.dataset.maidSidebarCompact
    delete body.dataset.maidSidebarSize
    for (const [attribute, value] of previousProjectedStates) {
      if (value === null) body.removeAttribute(attribute)
      else body.setAttribute(attribute, value)
    }
    disposeMaidComposerCapsule()
    disposeMaidComposerScroll()
    disposeMaidTableCards()
    disposeMaidMarkdownWidth()
    if (composerMotionTimer !== undefined) clearTimeout(composerMotionTimer)
    if (viewportResizeTimer !== undefined) clearTimeout(viewportResizeTimer)
    if (handleViewportResize !== undefined) window.removeEventListener('resize', handleViewportResize)
    layoutResizeLease.release()
    lowPowerLease.release()
    foreignShellLease.release()
    if (railSearchFocusFrame !== undefined) cancelAnimationFrame(railSearchFocusFrame)
    if (recoverRailSearchFocus !== undefined) {
      document.removeEventListener('click', recoverRailSearchFocus)
    }
    observer?.disconnect()
    clearSidebarCarriers()
    taggedSettingsOverlay?.removeAttribute(SETTINGS_OVERLAY_ATTRIBUTE)
    taggedSettingsOverlay = null
    themeColorObserver?.disconnect()
    if (titlebarOverlay !== undefined && syncTitlebarHeight !== undefined) {
      titlebarOverlay.removeEventListener('geometrychange', syncTitlebarHeight)
```

</details>

**依据 5 · 源码核查**：[maid-atelier/src/client/markdown-width.ts:239-254](https://github.com/Small-tailqwq/dsh-deep-whale/blob/357279e884af4e18992fc831dd161da6258b299d/maid-atelier/src/client/markdown-width.ts#L239-L254)

异常与卸载清走宽度观察及属性

<details>
<summary>查看原文（16行）</summary>

```text
  } catch (error) {
    cancelFlush()
    observer?.disconnect()
    releaseWatches()
    for (const root of [...wideRoots]) write(root, false)
    throw error
  }

  return {
    dispose(): void {
      cancelFlush()
      observer?.disconnect()
      releaseWatches()
      for (const root of [...wideRoots]) write(root, false)
      wideRoots.clear()
    },
```

</details>

#### 缺口

- 无任务完成时间或性能预算数据
  **影响**：视觉偏好不可外推到团队效率
  **进一步探讨**：以相同设备和会话对照，记录误触、宽度异常及退出残留

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

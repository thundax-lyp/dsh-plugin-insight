# 博丽神社 DSH Web 皮肤

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[74ff7d0](https://github.com/xiake595/touhou-hakurei/tree/74ff7d05cd86425502176399c60ea7dbcad5333f)

<!-- BEGIN META -->
[![GitHub ★ 24](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=24&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/xiake595/touhou-hakurei)
<!-- END META -->

> **功能**：皮肤装饰背景、窗口和侧栏，并随侧栏宽度调整。

> **亮点**：皮肤装饰背景、窗口和侧栏，并随侧栏宽度调整。 [Q01](#research-q01)

> **主要限制**：不同宿主和其他皮肤切换未测。[Q02](#research-q02)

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
  - [Q01 · 个性化改哪些元素？](#detail-section-11)
  - [Q02 · 挂载与清理怎样和原皮肤配合？](#detail-section-12)
  - [Q03 · 怎样判断长期可用性？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望自选 DSH Web 外观的用户

使用原生皮肤和系统主题。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| Web 主题 | 背景与布局 | 依赖宿主的 Web 表面 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web | 必需 | 挂载扩展 | 回原皮肤 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 对照 | 切换皮肤并核输入导航 | 核对之前和之后的实际结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 现有宿主资源 | 装配、复核与退出 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 效果 | 固定接线可核 | 独立成效未测 |

> **思考**：不同宿主和其他皮肤切换未测。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：皮肤装饰背景、窗口和侧栏，并随侧栏宽度调整。 [Q01](#research-q01)

组件先记录标题、旧 CSS 属性并追踪自有节点、观察器、定时器。侧栏宽度决定紧凑形态。切换顺序和宿主节点结构若不同，仍须现场验证，还原范围以插件实际跟踪的修改为限。

<a id="detail-section-5"></a>

### 1.4 主要限制

不同宿主和其他皮肤切换未测。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

若可读性、布局或主题恢复异常，就撤试用皮肤并切回原外观。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查。宿主与用户收益未执行。

- 已检查：作者 README、包清单、源码路径 package.json、src/client/index.ts、cordis.patch.yml 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件及对应 DSH 入口。
- 下一步：先保留原主题截图，核窄栏、工作区、输入区、设置和键盘操作。撤回后再核原主题和标题。若资源或维护成本超过个性化收益就退原生皮肤。

**分析版本**

- **仓库**：[xiake595/touhou-hakurei](https://github.com/xiake595/touhou-hakurei)
- **版本号**：0.1.0（[固定提交 74ff7d0](https://github.com/xiake595/touhou-hakurei/tree/74ff7d05cd86425502176399c60ea7dbcad5333f)）
- **版本日期**：2026-09-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较启用前后的截图、键盘可达与内存。[Q03](#research-q03)

先保留原主题截图，核窄栏、工作区、输入区、设置和键盘操作。撤回后再核原主题和标题。若资源或维护成本超过个性化收益就退原生皮肤。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 523 | 468 | 77 | — |
| .md | source | 1 | 105 | — | — | 985 |
| .ts | source | 8 | 651 | 519 | 91 | — |
| .cjs | source | 3 | 1153 | 1036 | 132 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/xiake595/touhou-hakurei/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/xiake595/touhou-hakurei/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/xiake595/touhou-hakurei/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对博丽神社 DSH Web 皮肤的固定入口、可验证工作流及采用成本。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 个性化改哪些元素？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

角色背景和侧栏角装饰是独立节点，不承担业务状态。用户可选完整外观，实际仍要核新建会话、输入、设置和高频操作。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:67-96](https://github.com/xiake595/touhou-hakurei/blob/74ff7d05cd86425502176399c60ea7dbcad5333f/src/client/index.ts#L67-L96)

背景与侧栏角装饰。

<details>
<summary>查看原文（30行）</summary>

```text
function createCharacterStage(): HTMLDivElement {
  const stage = document.createElement('div')
  stage.dataset.skinChrome = 'character-stage'
  stage.dataset.skinOwner = SKIN_OWNER
  stage.setAttribute('aria-hidden', 'true')

  const left = document.createElement('img')
  left.dataset.hakureiCharacter = 'left'
  left.alt = ''
  left.src = HAKUREI_CHAR_LEFT

  const right = document.createElement('img')
  right.dataset.hakureiCharacter = 'right'
  right.alt = ''
  right.src = HAKUREI_CHAR_RIGHT

  stage.append(left, right)
  return stage
}

function createSidebarCorners(): HTMLDivElement {
  const corners = document.createElement('div')
  corners.dataset.skinChrome = 'sidebar-corners'
  corners.dataset.skinOwner = SKIN_OWNER
  corners.setAttribute('aria-hidden', 'true')
  for (const position of ['top-left', 'top-right', 'bottom-right', 'bottom-left']) {
    const corner = document.createElement('span')
    corner.dataset.skinCorner = position
    corners.append(corner)
  }
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:105-115](https://github.com/xiake595/touhou-hakurei/blob/74ff7d05cd86425502176399c60ea7dbcad5333f/src/client/index.ts#L105-L115)

标题栏装饰。

<details>
<summary>查看原文（11行）</summary>

```text
function decorateTitlebarBrand(ownedNodes: Set<Element>): void {
  const titlebar = document.querySelector<HTMLElement>("[class*='titlebar']")
  if (!titlebar) return
  if (titlebar.querySelector("[data-skin-chrome='titlebar-brand']")) return
  const brand = document.createElement('span')
  brand.dataset.skinChrome = 'titlebar-brand'
  brand.dataset.skinOwner = SKIN_OWNER
  brand.setAttribute('aria-hidden', 'true')
  brand.innerHTML = HAKUREI_TITLEBAR_BRAND
  ownedNodes.add(brand)
  titlebar.prepend(brand)
```

</details>

#### 缺口

- 可读性及审美收益未测
  **影响**：背景可能影响识别
  **进一步探讨**：对照原皮肤的高频页面和键盘导航

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 挂载与清理怎样和原皮肤配合？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

组件先记录标题、旧 CSS 属性并追踪自有节点、观察器、定时器。侧栏宽度决定紧凑形态。切换顺序和宿主节点结构若不同，仍须现场验证，还原范围以插件实际跟踪的修改为限。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:224-256](https://github.com/xiake595/touhou-hakurei/blob/74ff7d05cd86425502176399c60ea7dbcad5333f/src/client/index.ts#L224-L256)

原状态快照及清理回调。

<details>
<summary>查看原文（33行）</summary>

```text
export function apply(ctx: Context): void {
  const body = document.body
  const originalTitle = document.title
  const previous = new Map<string, string>()
  for (const property of BACKDROP_PROPERTIES) {
    previous.set(property, body.style.getPropertyValue(property))
  }

  const ownedNodes = new Set<Element>()
  const decoratedElements = new Set<HTMLElement>()
  let themeColorMeta: HTMLMetaElement | null = null
  let previousThemeColor: string | undefined
  let themeColorObserver: MutationObserver | undefined
  let observedSidebar: HTMLElement | undefined
  let resizeObserver: ResizeObserver | undefined
  let composerPhase: 'hero' | 'active' | undefined
  let composerMotionTimer: ReturnType<typeof setTimeout> | undefined
  let settingsBackdropFrame: HTMLDivElement | undefined
  let observer: MutationObserver | undefined
  let titlebarOverlay: WindowControlsOverlay | undefined
  let syncTitlebarHeight: (() => void) | undefined

  ctx.effect(() => () => {
    delete body.dataset.dshHakurei
    delete body.dataset.hakureiComposerMotion
    delete body.dataset.hakureiSidebarCompact
    delete body.dataset.hakureiSidebarSize
    if (composerMotionTimer !== undefined) clearTimeout(composerMotionTimer)
    observer?.disconnect()
    themeColorObserver?.disconnect()
    if (titlebarOverlay !== undefined && syncTitlebarHeight !== undefined) {
      titlebarOverlay.removeEventListener('geometrychange', syncTitlebarHeight)
    }
```

</details>

**依据 2 · 源码核查**：[src/client/index.ts:375-411](https://github.com/xiake595/touhou-hakurei/blob/74ff7d05cd86425502176399c60ea7dbcad5333f/src/client/index.ts#L375-L411)

宽度分支及观察器。

<details>
<summary>查看原文（37行）</summary>

```text
  const applySidebarWidth = (width: number): void => {
    if (width <= 0) return
    const roundPx = (value: number): string => `${Math.round(value * 100) / 100}px`
    widthRule.style.setProperty('--hakurei-sidebar-width', roundPx(width))
    widthRule.style.setProperty('--hakurei-sidebar-swag-height', roundPx(Math.min(94, Math.max(54, width * 0.2575))))
    widthRule.style.setProperty('--hakurei-sidebar-mascot-width', roundPx(Math.min(320, width * 0.82)))
    body.dataset.hakureiSidebarSize = width <= 120 ? 'rail' : width <= 220 ? 'narrow' : 'wide'
    if (width <= 104) body.dataset.hakureiSidebarCompact = ''
    else delete body.dataset.hakureiSidebarCompact
  }

  const clearSidebarWidth = (): void => {
    widthRule.style.setProperty('--hakurei-sidebar-width', '0px')
    widthRule.style.setProperty('--hakurei-sidebar-swag-height', '54px')
    widthRule.style.setProperty('--hakurei-sidebar-mascot-width', '0px')
    body.dataset.hakureiSidebarSize = 'rail'
    body.dataset.hakureiSidebarCompact = ''
  }

  const ensureSidebarObserved = (): void => {
    const sidebar = document.querySelector<HTMLElement>(SIDEBAR_COLUMN_SELECTOR)
    if (!resizeObserver || sidebar === observedSidebar) return
    if (!sidebar) {
      if (observedSidebar) resizeObserver.unobserve(observedSidebar)
      observedSidebar = undefined
      return
    }
    if (observedSidebar) resizeObserver.unobserve(observedSidebar)
    observedSidebar = sidebar
    resizeObserver.observe(sidebar)
  }

  if (typeof ResizeObserver !== 'undefined') {
    resizeObserver = new ResizeObserver((entries) => {
      const entry = entries.at(-1)
      if (entry) applySidebarWidth(entry.contentRect.width)
    })
```

</details>

#### 缺口

- 不同宿主和其他皮肤切换未测
  **影响**：选择器变动可能影响侧栏
  **进一步探讨**：切换并核原有 DOM 属性与状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 怎样判断长期可用性？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先保留原主题截图，核窄栏、工作区、输入区、设置和键盘操作。撤回后再核原主题和标题。若资源或维护成本超过个性化收益就退原生皮肤。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:5-7](https://github.com/xiake595/touhou-hakurei/blob/74ff7d05cd86425502176399c60ea7dbcad5333f/cordis.patch.yml#L5-L7)

独立挂载可撤。

```text
- insert:
    - id: ui-skin-hakurei
      name: '@dsh-external/dsh-client-ui-skin-hakurei-shrine'
```

**依据 2 · 源码核查**：[src/client/index.ts:246-256](https://github.com/xiake595/touhou-hakurei/blob/74ff7d05cd86425502176399c60ea7dbcad5333f/src/client/index.ts#L246-L256)

清理部分监听。

<details>
<summary>查看原文（11行）</summary>

```text
  ctx.effect(() => () => {
    delete body.dataset.dshHakurei
    delete body.dataset.hakureiComposerMotion
    delete body.dataset.hakureiSidebarCompact
    delete body.dataset.hakureiSidebarSize
    if (composerMotionTimer !== undefined) clearTimeout(composerMotionTimer)
    observer?.disconnect()
    themeColorObserver?.disconnect()
    if (titlebarOverlay !== undefined && syncTitlebarHeight !== undefined) {
      titlebarOverlay.removeEventListener('geometrychange', syncTitlebarHeight)
    }
```

</details>

#### 缺口

- 浏览器资源开销未量化
  **影响**：外观变化会带来渲染和验证成本
  **进一步探讨**：比较启用前后的截图、键盘可达与内存

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

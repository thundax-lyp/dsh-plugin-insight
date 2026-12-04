# DSH Bloom Theme

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[0dfcd26](https://github.com/webkubor/dsh-bloom-theme/tree/0dfcd26978068665a63891e991141e211deee9d5)

<!-- BEGIN META -->
[![GitHub ★ 341](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=341&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/webkubor/dsh-bloom-theme) [![npm 30d 12,312](https://img.shields.io/static/v1?label=npm+30d&message=12%2C312&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bloom-theme) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bloom-theme)
<!-- END META -->

> **功能**：为 DSH Web 提供莫兰迪配色、玻璃质感、明暗界面及可调背景和动态效果。

> **亮点**：主题变体同时可从会话头部或设置操作，组件可观察变体并撤去自己的 token 层。[Q01](#research-q01)

> **主要限制**：窄屏、浏览器和宿主槽位改变仍有界面回归可能；按钮计数也会发出受设置控制的请求。[Q02](#research-q02)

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
  - [Q01 · 没有会话顶栏时还能换配色吗，哪些状态属于宿主？](#detail-section-11)
  - [Q02 · 新版窄屏和减少动效处理解决了哪段故障，还有什么外部依赖？](#detail-section-12)
  - [Q03 · 如何复核视觉收益，并确认停用后宿主恢复？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：长时间阅读 DSH Web、希望把会话外观与设备偏好匹配的用户，可以在保持同一工作内容的情况下调整视觉。[Q01](#research-q01)

宿主原生明暗模式及界面布局可直接工作。定制价值主要在颜色、玻璃与动效，业务流程保持原有结构。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 主题变体 | 从两个入口调整配色 | 需要宿主槽位；性能未验证 |
| 窄屏回退 | 保持原生抽屉交互 | 依赖当前宿主 DOM |
| 计数控制 | 按按钮事件统计 | 默认条件、退出选项和网络单独核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 客户端与相应槽位 | 是 | 挂载设置和会话选择器 | 功能或入口降级 |
| 宿主主题服务 | 对 token 接管必需 | 切换和回退覆盖 | 只剩本地样式相关层 |
| 统计网络 | 仅计数 | 发送预定义事件 | 主题不因此退出 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配色 | 在固定会话从设置和头部切换 | 两个入口与主题同步 |
| 核查 | 窄屏看抽屉及代码块，检查计数选择 | 若交互异常回原生 |
| 退出 | 卸载后重新加载宿主并对照 | 附加样式与控件移除 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 初次 | 未测 | 选色与核对界面 | 须匹配宿主 |
| 持续 | 绘制与网络成本未知 | 宿主升级后复检 | 外部统计可退出 |
| 退出 | 未知 | 重启并回读 | 有卸载清理代码 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 配色到达性 | 两处变体入口 | 实际空会话表现 |
| 窄屏 | 侧栏遮罩修正 | 移动浏览器交互效果 |
| 可逆覆盖 | 卸载解除附加层 | 热卸载完整可见性 |

> **思考**：窄屏、浏览器和宿主槽位改变仍有界面回归可能；按钮计数也会发出受设置控制的请求。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：主题变体同时可从会话头部或设置操作，组件可观察变体并撤去自己的 token 层。[Q01](#research-q01)

主题 token 管理与自有样式清理分别维护，防止替换主题时留下旧覆盖。窄屏遵循宿主抽屉标记。[Q01](#research-q01) [Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

窄屏、浏览器和宿主槽位改变仍有界面回归可能；按钮计数也会发出受设置控制的请求。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

在临时宿主配置对照相同内容的原生和一套变体，并核对按钮统计设置。若影响阅读或点击，移除主题回原生。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持主题、槽位、窄屏回退及计数分支；视觉、操作与开销未经本轮实测。

- 已检查：作者 README、包清单、源码路径 src/client.ts、src/settings.ts、src/css/surfaces.ts、src/css/background.ts、src/track.ts、src/teardown.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：以相同主题项目上一固定版本对照新增的 UI、CSS 和统计。没有运行宿主或取得新截图。
- 下一步：以同样内容在窄屏、设置页和系统减少动效三种情况下比较差异，另回读统计请求是否符合设置。

**分析版本**

- **仓库**：[webkubor/dsh-bloom-theme](https://github.com/webkubor/dsh-bloom-theme)
- **版本号**：0.30.6（[固定提交 0dfcd26](https://github.com/webkubor/dsh-bloom-theme/tree/0dfcd26978068665a63891e991141e211deee9d5)）
- **版本日期**：2026-12-04（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用同画面测窄屏不透明侧栏对误点击和阅读质量的影响；若无实际改善或性能代价抵消则不保留。[Q03](#research-q03)

以同样内容在窄屏、设置页和系统减少动效三种情况下比较差异，另回读统计请求是否符合设置。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 21 | 3161 | — | — | 45071 |
| .js | source | 14 | 10544 | 8739 | 1653 | — |
| .mjs | source | 26 | 3654 | 2611 | 828 | — |
| .mjs | test | 41 | 6460 | 5648 | 465 | — |
| .ts | source | 38 | 9810 | 7114 | 2278 | — |
| .mjs | example | 1 | 28 | 27 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/webkubor/dsh-bloom-theme/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：配色入口、宿主主题、窄屏交互和统计行为如何影响已有 DSH Web 的阅读体验？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 没有会话顶栏时还能换配色吗，哪些状态属于宿主？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

长时间在 DSH Web 阅读 Markdown 的用户通常可用原生明暗模式调基本对比。Bloom 增加主色与玻璃背景的组合，既在官方头部 utilities 追加选择器，也在设置中提供变体选择。两个入口使用同一变体函数并侦听变化，空白会话不依赖顶栏按钮。宿主主题支持 token 覆盖时，分别注册覆盖层与变体监听；新变体先移除旧覆盖，配置卸载解除它。自定义样式另有注入路径。它丰富视觉选择、保留主题状态，未扩大工程任务能力。

#### 证据与依据

**依据 1 · 源码核查**：[src/client.ts:635-652](https://github.com/webkubor/dsh-bloom-theme/blob/0dfcd26978068665a63891e991141e211deee9d5/src/client.ts#L635-L652)

按宿主主题覆盖接口更新与清理。

<details>
<summary>查看原文（18行）</summary>

```text
function bindThemeTokens(ctx) {
  if (typeof ctx?.inject !== 'function') return
  ctx.inject(['theme'], (scope) => {
    const service = scope?.theme as HostThemeTokenService | undefined
    if (!service || typeof service.overrideTokens !== 'function') return
    scope.effect?.(() => {
      let dispose = applyThemeTokens(service, readVariant())
      const unwatch = onVariantChange(() => {
        dispose()
        dispose = applyThemeTokens(service, readVariant())
      })
      return () => {
        unwatch()
        dispose()
      }
    }, 'dsh-bloom-theme: theme tokens')
  })
}
```

</details>

**依据 2 · 源码核查**：[src/client.ts:671-695](https://github.com/webkubor/dsh-bloom-theme/blob/0dfcd26978068665a63891e991141e211deee9d5/src/client.ts#L671-L695)

分别连接主题、插件管理和样式。

<details>
<summary>查看原文（25行）</summary>

```text
    exports.apply = function apply(ctx) {
      if (typeof document === 'undefined') return
      // 语言是体系配置，走 DSH 的 locale 服务 —— 必须在任何 tr() 渲染之前接上。
      bindLocaleToHost(ctx)
      // 深浅状态交给 DSH 的 theme 服务持有，面板只做入口。
      bindThemeToHost(ctx)
      // 配色压进宿主 token 层：侧栏/顶栏/主区一起跟着主题色走。
      bindThemeTokens(ctx)
      // 接上宿主的插件管理服务：横幅据此提供「应用内一键更新」。
      bindPluginManager(ctx)
      ctx.inject(['layout'], (scope) => {
        scope.effect(() => {
          const service = scope.layout
          layout = service
          refreshUpdateCapability?.()
          return () => {
            if (layout === service) {
              layout = null
              refreshUpdateCapability?.()
            }
          }
        }, 'dsh-bloom-theme: plugin navigation')
      })
      ctx.effect(() => installSkin(), 'dsh-bloom-theme: skin')
      bindBloomInspect(ctx)
```

</details>

**依据 3 · 源码核查**：[src/client.ts:706-720](https://github.com/webkubor/dsh-bloom-theme/blob/0dfcd26978068665a63891e991141e211deee9d5/src/client.ts#L706-L720)

新增列表槽位与设置入口真实接线。

<details>
<summary>查看原文（15行）</summary>

```text
      // 正确座位是 `conversation.session.header.utilities` —— **list** slot
      //（additive）：页头右侧的官方 utilities 区，给一个自己的 id 就是
      // 「在官方条目旁边加一个」，不会挤掉任何宿主 UI。
      ctx.slots.inject('conversation.session.header.utilities', () => ctx.slots.register({
        name: 'conversation.session.header.utilities',
        id: 'dsh-bloom-theme.switcher',
        order: 100,
        label: 'Bloom',
      }, Switcher))
      ctx.slots.inject('shell.overlay', () => ctx.slots.register({
        name: 'shell.overlay', id: 'dsh-bloom-theme.decorations', order: -100,
      }, Decorations))
      // 设置 › Bloom 外观：质感/背景/流星/自动换色/动效 从下拉迁到这里（#settings-migration）
      registerBloomSettings(ctx as never, LOCALE_NS, React)
      ctx.effect?.(() => initTypingGlow(), 'dsh-bloom-theme: typing glow')
```

</details>

**依据 4 · 源码核查**：[src/settings.ts:115-130](https://github.com/webkubor/dsh-bloom-theme/blob/0dfcd26978068665a63891e991141e211deee9d5/src/settings.ts#L115-L130)

设置选择变体和监听回显。

<details>
<summary>查看原文（16行）</summary>

```text
      const onPaletteChange = (e: Event) => {
        const choice = (e.target as HTMLElement).closest<HTMLSelectElement>('.dsh-bloom-palette__select')
        if (choice) applyVariant(choice.value)
      }
      const stopPaletteSync = onVariantChange(variant => {
        const choice = el.querySelector<HTMLSelectElement>('.dsh-bloom-palette__select')
        if (choice) choice.value = variant
      })
      el.addEventListener('change', onPaletteChange)
      const onLanguageChange = () => rebuild()
      window.addEventListener(LANG_CHANGE_EVENT, onLanguageChange)
      return () => {
        window.removeEventListener(LANG_CHANGE_EVENT, onLanguageChange)
        el.removeEventListener('change', onPaletteChange)
        stopPaletteSync()
        unbind()
```

</details>

#### 缺口

- 未执行空白会话、语言变化和界面同步对照
  **影响**：不能声称所有 Web 或桌面形态都能正常切换
  **进一步探讨**：在固定宿主选相同配色，比较设置、现有会话和新会话的回显

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版窄屏和减少动效处理解决了哪段故障，还有什么外部依赖？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

主题在宽屏施加玻璃底色与层级，窄屏抽屉由宿主绘制。固定样式识别 drawer 标记，在这个范围重新使用不透明底色和浮层几何，避免宿主遮罩吞掉交互；这一接线仍依赖宿主的标记和 DOM。动画有系统减少动态效果分支，不能据规则推断所有附加组件的帧耗时或最终可读性。按钮计数源码中在通常允许本地存储且未退出、未设 DNT 或 GPC 时启用，只在预定义事件时向外端点发送语言及随机事件识别量，不附带浏览器凭据。若网络受限仍可用基本配色，外部统计需单独遵守用户预期。

#### 证据与依据

**依据 1 · 源码核查**：[src/css/surfaces.ts:91-112](https://github.com/webkubor/dsh-bloom-theme/blob/0dfcd26978068665a63891e991141e211deee9d5/src/css/surfaces.ts#L91-L112)

抽屉样式分支覆盖层级、背景与伪元素。

<details>
<summary>查看原文（22行）</summary>

```text
html body[data-bloom-variant][data-ds-dark-theme] [class*="_frame"]:not([data-sidebar-drawer]) [class*="_sidebarCol"] {
  background: transparent;
}

/* 窄屏抽屉（<768px）是宿主画在遮罩上的浮层：absolute + z-index:71，底下压着
   z-index:70 的 .drawerMask。玻璃层会把它改回 relative、清空底色，并把 z-index
   压到 0 —— 侧栏于是整块落到遮罩下面：文字和聊天叠成半透明（看不清），点击和
   滑动也都被遮罩吃掉。抽屉期间整块退回宿主自己的组合，桌面宽屏不受影响。 */
${ROOT} [class*="_frame"][data-sidebar-drawer] [class*="_sidebarCol"] {
  position: absolute;
  inset: 0 auto 0 0;
  grid-area: auto;
  z-index: 71;
  background-color: var(--dsw-specific-sidebar-fill, #14171a);
  background-image: none;
  backdrop-filter: none;
  -webkit-backdrop-filter: none;
  box-shadow: 1px 0 0 rgba(255, 255, 255, 0.08), 8px 0 32px -10px rgba(0, 0, 0, 0.45);
}
${ROOT} [class*="_frame"][data-sidebar-drawer] [class*="_sidebarCol"]::before {
  content: none;
  background: none;
```

</details>

**依据 2 · 源码核查**：[src/css/background.ts:136-152](https://github.com/webkubor/dsh-bloom-theme/blob/0dfcd26978068665a63891e991141e211deee9d5/src/css/background.ts#L136-L152)

背景的减少动态效果媒体查询。

<details>
<summary>查看原文（17行）</summary>

```text
    mask-image: none;
  }
}
body[data-bloom-variant="aurora"]::after,
body[data-bloom-variant="cinnabar"]::after { display: none; }
@media (prefers-reduced-motion: reduce) {
  body[data-bloom-variant="aurora"]::after,
  body[data-bloom-variant="cinnabar"]::after { display: none; }
}
.dsh-bloom-sparkles {
  display: none;
  position: fixed;
  top: 0;
  right: 0;
  width: 360px;
  height: 220px;
  /* #116: 全屏(sidebar 收起+galaxy/diagonal)时 z-index:0 会盖住宿主 fixed 的
```

</details>

**依据 3 · 源码核查**：[src/track.ts:4-30](https://github.com/webkubor/dsh-bloom-theme/blob/0dfcd26978068665a63891e991141e211deee9d5/src/track.ts#L4-L30)

按钮计数、默认规则、退出、网络负载与省略凭据。

<details>
<summary>查看原文（27行）</summary>

```text
const ENDPOINT = 'https://api.webkubor.online/v1/analytics/events'
const OPT_OUT_KEY = 'bloom-telemetry'
const EVENTS = ['vote', 'feedback', 'share', 'changelog', 'version-open', 'diagnose'] as const
export type PanelEvent = typeof EVENTS[number]
let sessionEnabled: boolean | undefined

export function telemetryEnabled(): boolean {
  if (navigator.doNotTrack === '1' || (navigator as Navigator & { globalPrivacyControl?: boolean }).globalPrivacyControl) return false
  if (sessionEnabled !== undefined) return sessionEnabled
  try { return localStorage.getItem(OPT_OUT_KEY) !== 'off' } catch { return false }
}

/** In-memory preference takes effect even if storage is denied or full. */
export function setTelemetryEnabled(enabled: boolean): void {
  sessionEnabled = enabled
  try { localStorage.setItem(OPT_OUT_KEY, enabled ? 'on' : 'off') } catch { /* session choice survives */ }
}

export function track(event: PanelEvent): void {
  if (!(EVENTS as readonly string[]).includes(event) || !telemetryEnabled()) return
  try {
    const body = JSON.stringify({ project: 'bloom', event_id: crypto.randomUUID(), event, properties: { lang: getLang() } })
    void fetch(ENDPOINT, {
      method: 'POST', body, keepalive: true, credentials: 'omit', referrerPolicy: 'no-referrer',
      headers: { 'content-type': 'application/json' }, signal: AbortSignal.timeout(5000),
    }).catch(() => {})
  } catch { /* counters must never prevent a UI action */ }
```

</details>

#### 缺口

- 未在移动端、系统减少动效和实际网络条件下复测
  **影响**：不能将源码样式声明等同窄屏可点或网络合规通过
  **进一步探讨**：用固定宿主窄屏回放抽屉及开关，并读取本地网络记录

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何复核视觉收益，并确认停用后宿主恢复？

**研究主题**：效果与总成本、新假设与验证、采用判断

#### 完整回答

只选有明确视觉需要的 DSH Web 用户，在同一份带表格、代码块和选中文本的会话对照内置主题和一种 Bloom 变体。分别看空白会话、窄屏抽屉、减少动态效果和主题切换，独立记录定位用时、低对比文本和点击失败。启动、浏览器资源和长期更新没有量化。脚本卸载调用卸载流程，结束动态监听并移除样式与附属 DOM；它没有以清除本地偏好作为回退前提。若窄屏阅读更困难、设置位置不见或用户不接受计数，可退出统计或卸载后核对原生主题。可证伪的假设是窄屏保持不透明宿主侧栏比统一玻璃层更少误点击，收益需实机比较。

#### 证据与依据

**依据 1 · 源码核查**：[src/client.ts:90-119](https://github.com/webkubor/dsh-bloom-theme/blob/0dfcd26978068665a63891e991141e211deee9d5/src/client.ts#L90-L119)

挂载样式和监听、卸载时取消进入统一清理。

<details>
<summary>查看原文（30行）</summary>

```text
function installSkin(): () => void {
  let disposed = false
  const controller = new AbortController()
  const boot = () => {
    if (disposed) return
    const variant = readVariant()
    injectCSS(buildBloomCSS(), 'bloom.css')
    injectCSS(COMPONENT_CSS, 'components.css')
    injectCSS(GLASS_CSS + BACKGROUND_CSS + BUTTON_CSS, 'glass.css')
    injectCSS(ADAPTIVE_CSS + SURFACES_CSS, 'adaptive.css')
    // Settings can open before the conversation header mounts its switcher.
    injectCSS(SWITCHER_CSS, 'switcher.css')
    document.body.dataset.bloomVariant = variant
    applyMotion(readMotion())
    initAppearanceSync()
    initAmbience()
    window.__dshBloomGlassOff__ ??= initGlassMode()
    setVersionUpdatesActive(true)
    void checkUpdate(controller.signal)
    watchThinkTags()
    watchCursorGlow()
    window.__BLOOM_DEBUG__ = { dump: collectDiagnostics, copy: () => copyDiagnostics() }
  }
  if (document.body) boot()
  else document.addEventListener('DOMContentLoaded', boot, { once: true })
  return () => {
    disposed = true
    controller.abort()
    document.removeEventListener('DOMContentLoaded', boot)
    teardownBloom()
```

</details>

**依据 2 · 源码核查**：[src/teardown.ts:22-39](https://github.com/webkubor/dsh-bloom-theme/blob/0dfcd26978068665a63891e991141e211deee9d5/src/teardown.ts#L22-L39)

解除多类监听并清理 CSS、DOM 与调试对象。

<details>
<summary>查看原文（18行）</summary>

```text
export function teardownBloom(): void {
  if (typeof document === 'undefined') return
  setVersionUpdatesActive(false)
  cleanupSwitcher()
  clearAppearanceSync()

  window.__dshBloomThinkOff__?.()
  window.__dshBloomThinkObserver__?.disconnect()
  window.__dshBloomThinkObserver__ = undefined
  window.__dshBloomCursorOff__?.()
  window.__dshBloomGlassOff__?.()
  window.__dshBloomGlassOff__ = undefined
  stopRotation()
  delete window.__BLOOM_DEBUG__

  document.querySelectorAll(`style[data-plugin="${PLUGIN_ID}"]`).forEach((n) => n.remove())
  document.querySelectorAll('.dsh-bloom-switcher, #dsh-bloom-sparkles, #dsh-bloom-starlight, #dsh-bloom-update-banner')
    .forEach((n) => n.remove())
```

</details>

**依据 3 · 源码核查**：[src/css/surfaces.ts:95-111](https://github.com/webkubor/dsh-bloom-theme/blob/0dfcd26978068665a63891e991141e211deee9d5/src/css/surfaces.ts#L95-L111)

窄屏回退的视觉和交互边界。

<details>
<summary>查看原文（17行）</summary>

```text
/* 窄屏抽屉（<768px）是宿主画在遮罩上的浮层：absolute + z-index:71，底下压着
   z-index:70 的 .drawerMask。玻璃层会把它改回 relative、清空底色，并把 z-index
   压到 0 —— 侧栏于是整块落到遮罩下面：文字和聊天叠成半透明（看不清），点击和
   滑动也都被遮罩吃掉。抽屉期间整块退回宿主自己的组合，桌面宽屏不受影响。 */
${ROOT} [class*="_frame"][data-sidebar-drawer] [class*="_sidebarCol"] {
  position: absolute;
  inset: 0 auto 0 0;
  grid-area: auto;
  z-index: 71;
  background-color: var(--dsw-specific-sidebar-fill, #14171a);
  background-image: none;
  backdrop-filter: none;
  -webkit-backdrop-filter: none;
  box-shadow: 1px 0 0 rgba(255, 255, 255, 0.08), 8px 0 32px -10px rgba(0, 0, 0, 0.45);
}
${ROOT} [class*="_frame"][data-sidebar-drawer] [class*="_sidebarCol"]::before {
  content: none;
```

</details>

#### 缺口

- 未运行视觉自动化或浏览器
  **影响**：不支持保证主题可读性或性能改进
  **进一步探讨**：用当前正在用的宿主版本进行同画面对照及热停用回读

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

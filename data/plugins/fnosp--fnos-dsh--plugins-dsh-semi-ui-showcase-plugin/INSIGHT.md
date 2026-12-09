# DSH Semi UI Showcase

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[8f08854](https://github.com/FNOSP/fnos-dsh/tree/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin)

<!-- BEGIN META -->
[![GitHub ★ 132](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=132&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FNOSP/fnos-dsh) [![npm 30d 2,903](https://img.shields.io/static/v1?label=npm+30d&message=2%2C903&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-semi-ui-showcase) [![最新发布 2026-12-02](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-02&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-semi-ui-showcase)
<!-- END META -->

> **功能**：在 DSH Web 会话头提供共享 Semi Design 组件和宿主主题的交互总览。

> **亮点**：组件示例可在同一 DSH Web 宿主主题下切换检查。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：改动写入宿主主题，示例状态与业务插件真实状态需各自验收。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 总览从哪个宿主入口打开？](#detail-section-11)
  - [Q02 · 返回、路由和主题会留下什么状态？](#detail-section-12)
  - [Q03 · 哪些是实际共享组件，哪些只是演示？](#detail-section-13)
  - [Q04 · 怎样用总览做低成本回归？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者需在宿主环境核对主题、共享组件与浮层。

逐个打开使用共享组件的真实插件页面并手动反复切换主题。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 组件总览 | 检查共享组件 | Web profile |
| 主题切换 | 查看实际宿主的明暗效果 | 会写入宿主主题 |
| 账号组件演示 | 人工检查交互与状态 | 只使用本地示例 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 0.2.2-rc.5 Web / Node 24.9+ | 必需 | 运行时加载 | 实际兼容待核 |
| 宿主槽位、主题、React | 必需 | 渲染与状态 | 入口或页面可能失效 |
| 共享 Semi UI | 构建使用 | 组件与主题契约 | 无法验证相同组件表现 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 进入 | 点会话头总览 | 可显示组件页 |
| 核对 | 切换主题与组件 | 记录返回和浮层 |
| 退出 | 恢复主题并关总览 | 宿主偏好与路由正确 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地 Web profile | 核对宿主版本 | 未测耗时 |
| 持续 | 手工视觉检查 | 覆盖代表场景 | 缺真实构建数据 |
| 恢复 | 宿主主题设置 | 恢复偏好 | 生产环境待核 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 集中检查 | 同一宿主的共享组件示例 | 真实视觉与效率 |
| 主题联动 | 直接转发给宿主 | 持久化与刷新后表现 |

> **思考**：改动写入宿主主题，示例状态与业务插件真实状态需各自验收。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：组件示例可在同一 DSH Web 宿主主题下切换检查。[Q01](#research-q01) [Q02](#research-q02)

组件路由与宿主主题独立订阅，模块卸载移除路由与主题的监听。

<a id="detail-section-5"></a>

### 1.4 主要限制

改动写入宿主主题，示例状态与业务插件真实状态需各自验收。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

组件维护者可以用指定 Web profile 做检查，记录主题偏好并在结束后恢复。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认宿主入口、主题联动与本地示例；未执行构建或实际 Web。

- 已检查：作者 README、包清单、源码路径 plugins/dsh-semi-ui-showcase-plugin/README.md、plugins/dsh-semi-ui-showcase-plugin/cordis.patch.yml、plugins/dsh-semi-ui-showcase-plugin/package.json、plugins/dsh-semi-ui-showcase-plugin/src/client/ShowcasePage.tsx、plugins/dsh-semi-ui-showcase-plugin/src/client/index.tsx、plugins/dsh-semi-ui-showcase-plugin/src/client/route.ts、plugins/dsh-semi-ui-showcase-plugin/src/client/showcase/CodeBuddySection.tsx、plugins/dsh-semi-ui-showcase-plugin/src/index.ts、plugins/dsh-semi-ui-showcase-plugin/tests/theme-preview.spec.ts、plugins/dsh-semi-ui-showcase-plugin/tsdown.config.ts 及固定范围 inventory；组件：plugins/dsh-semi-ui-showcase-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定浏览器端槽位、导航、共享依赖和主题。
- 下一步：在指定宿主验证返回、主题、浮层和代表性组件。

**分析版本**

- **仓库**：[FNOSP/fnos-dsh](https://github.com/FNOSP/fnos-dsh)
- **版本号**：8.3.35（[固定提交 8f08854](https://github.com/FNOSP/fnos-dsh/tree/8f0885437d5184993d66299ee391c22029c222d1)）
- **版本日期**：2026-12-03（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用相同组件和验收项对照集中总览与真实页面逐个检查的耗时和覆盖。[Q04](#research-q04)

在指定宿主验证返回、主题、浮层和代表性组件。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 21 | — | — | 164 |
| .tsx | source | 18 | 2033 | 1925 | 56 | — |
| .ts | source | 11 | 582 | 506 | 16 | — |
| .ts | test | 2 | 394 | 348 | 4 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-09），可前往 [GitHub Issues](https://github.com/FNOSP/fnos-dsh/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：设计系统的组件总览能否成为 DSH Web 主题和交互回归入口？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 总览从哪个宿主入口打开？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

组件开发者可从 DSH 会话头进入演示，不用自行搭建脱离宿主的主题页。固定补丁挂载包，Node 侧入口保留空 apply，浏览器端安装共享主题并向会话头与 shell overlay 注册按钮和页面。页面仅在路由处于指定状态时渲染，运行能力属于 Web 客户端。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/cordis.patch.yml:1-3](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/cordis.patch.yml#L1-L3)

补丁挂载本包。

```text
- insert:
    - id: dsh-semi-ui-showcase
      name: '@tnnevol/dsh-semi-ui-showcase'
```

**依据 2 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/src/index.ts:1-8](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/src/index.ts#L1-L8)

空的 Node 宿主入口。

```text
/** Browser-only DSH bundle host entry. */
import type { Context } from '@deepseek-ai/cordis'

export const name = '@tnnevol/dsh-semi-ui-showcase'

export const inject: [] = []

export function apply(_ctx: Context): void {}
```

**依据 3 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/src/client/index.tsx:14-40](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/src/client/index.tsx#L14-L40)

共享主题、会话头和浮层。

<details>
<summary>查看原文（27行）</summary>

```text
export const name = 'dsh-semi-ui-showcase-plugin-client'
export const inject = ['slots', 'theme']

export function apply(ctx: ClientContext): void {
  const route = new ShowcaseRouteController()
  const theme = new ShowcaseThemeController(ctx.theme.getTheme(), preference => { ctx.theme.setTheme(preference) })
  ctx.effect(() => installSemiDshTheme(), 'dsh-semi-ui-showcase: shared theme')
  ctx.effect(() => route.install(), 'dsh-semi-ui-showcase: hash route')
  ctx.effect(() => {
    const offThemeChange = ctx.on('theme/change', snapshot => { theme.sync(snapshot) })
    return () => {
      offThemeChange()
      theme.dispose()
    }
  }, 'dsh-semi-ui-showcase: theme preview state')
  ctx.slots.inject('conversation.session.header.utilities', () => ctx.slots.register({
    name: 'conversation.session.header.utilities',
    id: 'dsh-semi-ui-showcase',
    order: 100,
    inject: () => ({ route }),
  }, SemiUiHeaderAction))
  ctx.slots.inject('shell.overlay', () => ctx.slots.register({
    name: 'shell.overlay',
    id: 'dsh-semi-ui-showcase',
    order: 100,
    inject: () => ({ route, theme }),
  }, ShowcasePage))
```

</details>

#### 缺口

- 未验证目标 Web profile 实际挂载
  **影响**：主题或槽位版本变化可能使入口不可见
  **进一步探讨**：检查指定版本的头部按钮和浮层进入

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 返回、路由和主题会留下什么状态？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

组件各自拥有 hash，控制器打开时记住原 hash，返回会恢复它；外部直链打开时原路径默认为首页。浏览器后退、前进及 hash 改动触发同步，卸载会移除监听并在总览激活时复位到首页。主题按钮根据当前实际配色在明暗之间切换，调用宿主主题服务，测试源码还覆盖系统主题选项和订阅。切换会影响宿主偏好，离开路由的代码没有恢复主题。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/src/client/route.ts:60-68](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/src/client/route.ts#L60-L68)

直链和默认返回位置。

```text
export class ShowcaseRouteController {
  private readonly listeners = new Set<() => void>()
  private active = false
  private snapshot: ShowcaseRouteSnapshot = { active: false, component: 'button' }
  private previousHash = '#/'

  constructor(private readonly browser: Pick<Window, 'location' | 'history' | 'addEventListener' | 'removeEventListener'> = window) {
    this.active = isShowcaseHash(browser.location.hash)
    this.snapshot = { active: this.active, component: getComponentRoute(browser.location.hash) }
```

**依据 2 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/src/client/route.ts:90-124](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/src/client/route.ts#L90-L124)

打开、选择、返回和退出。

<details>
<summary>查看原文（35行）</summary>

```text
  open(component: ShowcaseComponentRoute = 'button'): void {
    if (!this.active) this.previousHash = this.browser.location.hash || '#/'
    this.browser.location.hash = SEMI_UI_COMPONENT_HASHES[component]
    this.sync()
  }

  select(component: ShowcaseComponentRoute): void {
    if (!this.active) {
      this.open(component)
      return
    }
    this.browser.location.hash = SEMI_UI_COMPONENT_HASHES[component]
    this.sync()
  }

  close(): void {
    this.browser.location.hash = this.previousHash
    this.sync()
  }

  install(): () => void {
    this.browser.addEventListener('hashchange', this.sync)
    this.browser.addEventListener('popstate', this.sync)
    this.sync()
    return () => {
      if (this.active) {
        this.browser.location.hash = '#/'
        this.active = false
        this.snapshot = { active: false, component: 'button' }
      }
      this.browser.removeEventListener('hashchange', this.sync)
      this.browser.removeEventListener('popstate', this.sync)
      this.listeners.clear()
    }
  }
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/src/client/ShowcasePage.tsx:73-103](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/src/client/ShowcasePage.tsx#L73-L103)

页面订阅和明暗按钮。

<details>
<summary>查看原文（31行）</summary>

```text
export function ShowcasePage({ route, theme }: ShowcasePageProps): ReactNode {
  const snapshot = useSyncExternalStore(route.subscribe, route.getSnapshot, route.getSnapshot)
  const themeSnapshot = useSyncExternalStore(theme.subscribe, theme.getSnapshot, theme.getSnapshot)
  if (!snapshot.active) return null

  const activeComponent = componentByRoute[snapshot.component]
  const nextTheme = themeSnapshot.active.colorScheme === 'dark' ? 'light' : 'dark'
  const themeToggleLabel = nextTheme === 'light' ? '切换到亮色模式' : '切换到暗色模式'
  const ThemeIcon = nextTheme === 'light' ? DshIconSun : DshIconMoon
  const Section = activeComponent === 'CodeBuddy 多账户'
    ? CodeBuddySection
    : activeComponent === 'Collapse 折叠面板'
      ? undefined
      : sectionByComponent[activeComponent]

  return (
    <DshLayout className={page} data-dsh-semi-ui-showcase>
      <DshLayout.Header className={topbar}>
        <div className="dsh-semi-showcase-brand-wrap">
          <DshIconButton type="tertiary" theme="borderless" aria-label="返回" icon={<DshIconArrowLeft />} onClick={() => { route.close() }} />
          <div className={brand}>DSH Semi UI</div>
        </div>
        <nav className={topnav} aria-label="总览导航">
          <button type="button" className={topnavItem} onClick={() => { route.select('button') }}>组件</button>
        </nav>
        <div className="dsh-semi-showcase-theme-actions">
          <DshTooltip content={themeToggleLabel} trigger="hover">
            <DshIconButton type="tertiary" theme="light" aria-label={themeToggleLabel} icon={<ThemeIcon />} onClick={() => { theme.setPreference(nextTheme) }} />
          </DshTooltip>
        </div>
      </DshLayout.Header>
```

</details>

**依据 4 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/src/client/index.tsx:17-28](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/src/client/index.tsx#L17-L28)

把切换提交给 DSH 并订阅。

<details>
<summary>查看原文（12行）</summary>

```text
export function apply(ctx: ClientContext): void {
  const route = new ShowcaseRouteController()
  const theme = new ShowcaseThemeController(ctx.theme.getTheme(), preference => { ctx.theme.setTheme(preference) })
  ctx.effect(() => installSemiDshTheme(), 'dsh-semi-ui-showcase: shared theme')
  ctx.effect(() => route.install(), 'dsh-semi-ui-showcase: hash route')
  ctx.effect(() => {
    const offThemeChange = ctx.on('theme/change', snapshot => { theme.sync(snapshot) })
    return () => {
      offThemeChange()
      theme.dispose()
    }
  }, 'dsh-semi-ui-showcase: theme preview state')
```

</details>

**依据 5 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/tests/theme-preview.spec.ts:7-27](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/tests/theme-preview.spec.ts#L7-L27)

订阅和主题转发用例源文件。

<details>
<summary>查看原文（21行）</summary>

```text
describe('Semi UI showcase theme preview', () => {
  it('exposes the three DSH theme preferences', () => {
    expect(THEME_OPTIONS.map(option => option.id)).toEqual(['light', 'dark', 'system'])
  })

  it('updates subscribers when DSH publishes a new theme snapshot', () => {
    const controller = new ShowcaseThemeController(snapshot('system'), vi.fn())
    const listener = vi.fn()
    controller.subscribe(listener)
    const next = snapshot('dark')
    controller.sync(next)
    expect(controller.getSnapshot()).toBe(next)
    expect(listener).toHaveBeenCalledTimes(1)
  })

  it('forwards a selection to the DSH theme runtime', () => {
    const update = vi.fn()
    const controller = new ShowcaseThemeController(snapshot('system'), update)
    controller.setPreference('light')
    expect(update).toHaveBeenCalledWith('light')
  })
```

</details>

#### 缺口

- 未观察宿主历史栈和主题持久化
  **影响**：可能影响返回路径和用户偏好
  **进一步探讨**：在三种主题下检查直接访问、返回及刷新

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪些是实际共享组件，哪些只是演示？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

构建通过共享包的客户端依赖配置和宿主 loader 交付，React 与特定宿主模块留给宿主解析。CodeBuddy 多账户页使用 React 本地示例账号以及模拟界面状态，示例登录提示不会完成真实认证。组件展示可用来核对已有共享样式和状态，真实账号或生产页面仍需在各插件中验收。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/package.json:48-74](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/package.json#L48-L74)

Web 注入和兼容版本。

<details>
<summary>查看原文（27行）</summary>

```text
  "engines": {
    "node": ">=24.9.0",
    "dsh": "0.2.2-rc.5"
  },
  "scripts": {
    "build": "tsdown",
    "dev": "tsdown --watch",
    "typecheck": "tsc -p tsconfig.json",
    "check": "pnpm run typecheck && pnpm run test",
    "prepublishOnly": "pnpm run check",
    "publish:next": "pnpm publish --tag next --access public",
    "test": "vitest run --config vitest.config.ts"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-theme",
        "@deepseek-ai/dsh-client-ui-conversation",
        "@deepseek-ai/dsh-client-ui-layout"
      ],
      "platform": "web",
      "immediately": true
    }
  },
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/tsdown.config.ts:43-67](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/tsdown.config.ts#L43-L67)

共享依赖、外置模块和宿主加载包装。

<details>
<summary>查看原文（25行）</summary>

```text
  {
    entry: { client: 'src/client/index.tsx' },
    outDir: 'lib',
    format: 'cjs',
    platform: 'browser',
    dts: false,
    clean: false,
    deps: {
      ...dshSemiClientDeps.deps,
      neverBundle: [
        'react', 'react/jsx-runtime', 'react-dom', 'react-dom/client',
        '@deepseek-ai/cordis',
        '@deepseek-ai/dsh-client-ui-slots',
      ],
    },
    alias: dshSemiClientDeps.alias,
    css: { inject: true, minify: true },
    onSuccess: inlineClientStyles,
    define: { 'process.env.NODE_ENV': JSON.stringify(process.env.NODE_ENV ?? 'production') },
    outputOptions: {
      entryFileNames: 'client.js',
      banner: `window.__ModuleLoader__.load({ id: ${JSON.stringify(PLUGIN_ID)}, factory: (require) => {`,
      footer: 'return module.exports; } });',
      intro: 'var module = { exports: {} }; var exports = module.exports;',
    },
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/src/client/showcase/CodeBuddySection.tsx:23-58](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/src/client/showcase/CodeBuddySection.tsx#L23-L58)

本地演示数据与提交提示。

<details>
<summary>查看原文（36行）</summary>

```text
/** 与 CodeBuddySection 账号管理区同结构的演示账号。 */
type DemoAccount = { id: string, name: string, uid: string, tag: string, uid2?: string, enterprise?: string }

export function CodeBuddySection(): ReactNode {
  const [userAccounts, setUserAccounts] = useState<DemoAccount[]>([
    { id: 'u-01', name: '主账号', uid: '9584b7fb-14ef-4ada-af99-b5eb10ecaf2e', tag: '当前', uid2: '10086' },
    { id: 'u-02', name: '体验账号', uid: '3f2a9c81-7c55-4e21-9a30-8d1b2c4d5e6f', tag: '备用', enterprise: '示例科技（深圳）有限公司' },
    { id: 'u-03', name: '涨涨涨', uid: 'c81e728d-9d54-4b21-b9a6-0b1d3a5f7e89', tag: '备用', uid2: '10010' },
  ])
  // Which state variant the 多状态展示 grid renders: loading / empty /
  // signed-out / error are static fixtures; normal edits the shared roster.
  const [cbDemoState, setCbDemoState] = useState<'roster' | 'loading' | 'empty' | 'signed-out' | 'error'>('roster')
  // 添加账号表单 state.
  const [cbFormOpen, setCbFormOpen] = useState(false)
  const [cbFormNickname, setCbFormNickname] = useState('')
  const [cbFormEnterprise, setCbFormEnterprise] = useState(false)
  // 危险操作确认 demo state: the pending-removal account id.
  const [cbRemoveTarget, setCbRemoveTarget] = useState<string | undefined>(undefined)
  // 账号掉线 demo state: ids of accounts whose refresh credential expired.
  const [cbExpiredIds, setCbExpiredIds] = useState<string[]>([])
  // Re-login flow state: which expired account is being re-authenticated.
  const [cbReloginTarget, setCbReloginTarget] = useState<string | undefined>(undefined)
  // 添加账号弹框的提交动作：抽出为命名回调，避免 JSX 属性里多层嵌套括号。
  // 复制登录链接由 Typography.Text 的 copyable 内置能力承担（图标跟随标题、
  // 自动反馈复制成功），不再需要自建剪贴板回调。
  const cbSubmitAccount = (): void => {
    setCbFormOpen(false)
    setCbDemoState('roster')
    setUserAccounts(items => [...items, {
      id: `u-${String(items.length + 1).padStart(2, '0')}`,
      name: cbFormNickname.trim().length > 0 ? cbFormNickname.trim() : `新账号 ${items.length + 1}`,
      uid: `新增-${items.length + 1}`,
      tag: '当前',
      ...(cbFormEnterprise ? { enterprise: '示例科技（深圳）有限公司' } : {}),
    }].map((item, index, all) => index === all.length - 1 ? item : { ...item, tag: '备用' }))
    DshToast.success({ content: '演示：登录成功后该账号会成为当前账号' })
```

</details>

#### 缺口

- 未渲染实际浮层与样式
  **影响**：无法推出各生产插件有相同布局或可访问性
  **进一步探讨**：对照真实页面的焦点、遮挡和交互状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样用总览做低成本回归？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

该入口适合维护共享 Semi UI 的开发者快速复查代表性组件。用指定 Web profile，选输入、覆盖层和表示空/错误状态的页面，在浅色、深色和系统偏好分别记录对照结果；人工落地的步骤和真实页面复核仍是成本。若出现主题残留或导航异常，恢复原宿主偏好并卸载演示。

#### 证据与依据

**依据 1 · 作者声明**：[plugins/dsh-semi-ui-showcase-plugin/README.md:5-19](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/README.md#L5-L19)

作者范围和安装条件。

<details>
<summary>查看原文（15行）</summary>

````text
## 安装

插件发布在 npm，要求 DSH `0.2.2-rc.5` 。安装命令：

```sh
dsh plugin --profile web add @tnnevol/dsh-semi-ui-showcase@8.3.35
```

装完重启 Web profile 即可。

## 功能

- 在任意会话头部右侧点 `Semi UI` 文本按钮，进入组件总览页
- 覆盖按钮、图标、下拉、级联、树、弹窗、进度、加载和提示等组件
- 检查浅色、深色和系统三种主题下的组件状态和浮层表现
````

</details>

**依据 2 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/src/client/route.ts:105-123](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/src/client/route.ts#L105-L123)

关闭与卸载退路。

<details>
<summary>查看原文（19行）</summary>

```text
  close(): void {
    this.browser.location.hash = this.previousHash
    this.sync()
  }

  install(): () => void {
    this.browser.addEventListener('hashchange', this.sync)
    this.browser.addEventListener('popstate', this.sync)
    this.sync()
    return () => {
      if (this.active) {
        this.browser.location.hash = '#/'
        this.active = false
        this.snapshot = { active: false, component: 'button' }
      }
      this.browser.removeEventListener('hashchange', this.sync)
      this.browser.removeEventListener('popstate', this.sync)
      this.listeners.clear()
    }
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-semi-ui-showcase-plugin/tsdown.config.ts:7-29](https://github.com/FNOSP/fnos-dsh/blob/8f0885437d5184993d66299ee391c22029c222d1/plugins/dsh-semi-ui-showcase-plugin/tsdown.config.ts#L7-L29)

重复加载样式时的去重与错误处理。

<details>
<summary>查看原文（23行）</summary>

```text
async function inlineClientStyles(config: { cwd: string }): Promise<void> {
  const clientPath = join(config.cwd, 'lib', 'client.js')
  const stylePath = join(config.cwd, 'lib', 'style.css')
  try {
    const [client, styles] = await Promise.all([readFile(clientPath, 'utf8'), readFile(stylePath, 'utf8')])
    const statement = "import './style.css';\n"
    if (!client.startsWith(statement)) return
    /* 注入样式时去重：同一插件重复加载不再堆出多份相同 CSS。 */
    const loader = [
      '(() => {',
      "  if (typeof document === 'undefined') return;",
      '  const ID = ' + JSON.stringify('dsh-plugin-style-dsh-semi-ui-showcase-plugin') + ';',
      '  const existing = document.getElementById(ID);',
      '  if (existing !== null) { existing.textContent = ' + JSON.stringify(styles) + '; return; }',
      "  const style = document.createElement('style');",
      '  style.id = ID;',
      '  style.textContent = ' + JSON.stringify(styles) + ';',
      '  document.head.append(style);',
      '})();',
      '',
    ].join('\n')
    await writeFile(clientPath, client.replace(statement, loader), 'utf8')
  } catch {}
```

</details>

#### 缺口

- 缺少在目标宿主的视觉回归和时长对照
  **影响**：不能判断覆盖率和实际维护节省
  **进一步探讨**：与逐个生产场景的用时、焦点和覆盖结果对照

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

# DSH Web All

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[6babea6](https://github.com/zhu1090093659/dsh-web/tree/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all)

<!-- BEGIN META -->
[![GitHub ★ 10,839](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C839&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 44,895](https://img.shields.io/static/v1?label=npm+30d&message=44%2C895&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-web-all) [![最新发布 2026-12-12](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-12&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-web-all)
<!-- END META -->

> **功能**：聚合装配 DSH 网页插件，提供响应式布局及旧配置兼容层。

> **亮点**：看板与提供方按顺序列入同一补丁，默认关闭的成员也能事先查到。[Q01](#research-q01)

> **主要限制**：健康接口能正常返回并列出故障，空列表仍不能证明直挂成员的操作成功。[Q02](#research-q02)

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
  - [Q01 · 看板及扩展怎样装配？](#detail-section-11)
  - [Q02 · 旧入口报告哪些故障？](#detail-section-12)
  - [Q03 · 窄屏适配何时生效，移除能恢复什么？](#detail-section-13)
  - [Q04 · 怎样比较整包装配和单装？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护多套看板环境时，可集中核对主插件和扩展顺序。[Q01](#research-q01)

单装可缩小故障范围，但要自行维护插件组合。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 成员装配 | 配置看板与扩展 | 需核实依赖 |
| 窄屏处理 | 会话切换后折叠 | 依赖宿主结构 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 网页宿主 | 必需 | 加载和渲染 | 低于声明范围未核实 |
| 成员包 | 对应能力必需 | 注册扩展 | 部分入口缺失 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者备份配置 | 记录依赖版本 |
| 装载 | 检查真实成员 | 确认开关 |
| 验收 | 重开看板核对测试卡 | 失败恢复原配置 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 多包存储 | 核实组合 | 规模未知 |
| 持续使用 | 更新流量 | 检查页面 | 工时未知 |
| 失败恢复 | 重装资源 | 还原入口 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 组合装配 | 声明顺序 | 实际就绪 |
| 移动布局 | 延迟折叠 | 设备兼容性 |

> **思考**：健康接口能正常返回并列出故障，空列表仍不能证明直挂成员的操作成功。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：看板与提供方按顺序列入同一补丁，默认关闭的成员也能事先查到。[Q01](#research-q01)

样式和监听可随生命周期清理，页面标识仍需要检查。

<a id="detail-section-5"></a>

### 1.4 主要限制

健康接口能正常返回并列出故障，空列表仍不能证明直挂成员的操作成功。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先对照实际成员创建并读回测试卡，再检查退出后的页面。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

配置及兼容处理有源码支持，实际部署和节时未测。

- 已检查：作者 README、包清单、源码路径 packages/dsh-web-all/aggregate.yml、packages/dsh-web-all/cordis.patch.yml、packages/dsh-web-all/package.json、packages/dsh-web-all/src/index.ts、packages/dsh-web-all/src/shell.ts、packages/dsh-web-all/src/client/index.ts 及固定范围 inventory；组件：packages/dsh-web-all。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅聚合包及其兼容层，未验证独立服务。
- 下一步：按故障类型比较定位耗时。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.28（[固定提交 6babea6](https://github.com/zhu1090093659/dsh-web/tree/6babea6685462ca39c027301b76653606607f39e)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可对照带版本和任务读回的清单，检验能否减少故障误判。[Q04](#research-q04)

按故障类型比较定位耗时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 280 | — | — | 5655 |
| .ts | source | 8 | 976 | 683 | 242 | — |
| .ts | test | 10 | 1896 | 1491 | 231 | — |
| .ts | example | 4 | 34 | 22 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 60](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=60&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=61&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：安装 DSH Web 聚合包后，如何确认成员就绪与窄屏适配？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 看板及扩展怎样装配？

**研究主题**：功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

聚合清单把看板排在 GitHub 和团队扩展之前，生成补丁按此顺序分别指向真实包。比手动逐包添加多了一份可审阅的装配顺序。补丁也明确关闭 SSH 和技能浏览行，安装依赖不表示这些入口启用。

包声明 DSH 至少 0.3.0-rc.3。本地看板使用工作区引用，外部皮肤等指定版本；部署时仍要核实解析结果和用户覆盖。即使看板先出现，也不能从顺序推断外部提供方已完成登记。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/aggregate.yml:1-13](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/aggregate.yml#L1-L13)

基础能力与提供方顺序。

<details>
<summary>查看原文（13行）</summary>

```text
patchFrom:
  - ../dsh-web-settings
  - ../dsh-plugin-manager
  - ../dsh-market
  - ../dsh-task-board
  # dsh-task-board-github 必须紧跟看板之后：它是看板的外部提供方扩展
  # （GitHub Issues 同步），聚合展开的行序就是浏览器半区与宿主半区的装载
  # 顺序，扩展向看板的提供方席位登记之前看板必须先就位。
  - ../dsh-task-board-github
  # dsh-task-board-team 是看板的第二个外部提供方（团队协作 / team-hub），同样
  # 必须排在 `../dsh-task-board` 之后：它向看板的提供方席位与能力面登记，装载顺序
  # 反了只是多等一次服务，但两份清单保持「提供方紧跟看板」的同一读法。
  - ../dsh-task-board-team
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:28-41](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/cordis.patch.yml#L28-L41)

生成行直接引用成员。

<details>
<summary>查看原文（14行）</summary>

```text
# from ../dsh-task-board
- insert:
    - id: web-ui-task-board
      name: '@linxin666/dsh-client-ui-task-board'

# from ../dsh-task-board-github
- insert:
    - id: web-ui-task-board-github
      name: '@linxin666/dsh-client-ui-task-board-github'

# from ../dsh-task-board-team
- insert:
    - id: web-ui-task-board-team
      name: '@linxin666/dsh-client-ui-task-board-team'
```

</details>

**依据 3 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:109-114](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/cordis.patch.yml#L109-L114)

默认关闭。

```text
# inactive by default (opt-in rows): these ship disabled; each is enabled per row in the
# plugin manager, whose enable writes a user-layer "disabled: false" override that wins.
- id: web-ui-ssh
  disabled: true
- id: web-ui-skill-explorer
  disabled: true
```

**依据 4 · 源码核查**：[packages/dsh-web-all/package.json:107-117](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/package.json#L107-L117)

兼容声明。

<details>
<summary>查看原文（11行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.3.0-rc.3"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [],
      "platform": "web"
    }
```

</details>

**依据 5 · 源码核查**：[packages/dsh-web-all/package.json:162-169](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/package.json#L162-L169)

工作区依赖。

```text
  "dependencies": {
    "@linxin666/dsh-client-ui-plugin-manager": "workspace:*",
    "@linxin666/dsh-client-ui-market": "workspace:*",
    "@linxin666/dsh-client-ui-task-board": "workspace:*",
    "@linxin666/dsh-client-ui-task-board-github": "workspace:*",
    "@linxin666/dsh-client-ui-task-board-team": "workspace:*",
    "@linxin666/dsh-agents": "workspace:*",
    "@linxin666/dsh-remote-bridge": "workspace:*",
```

**依据 6 · 源码核查**：[packages/dsh-web-all/package.json:182-185](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/package.json#L182-L185)

外部版本。

```text
    "@linxin666/dsh-client-ui-community-plugins": "0.4.28",
    "@linxin666/dsh-client-ui-preset-center": "0.4.28",
    "@linxin666/dsh-client-ui-skin-center": "0.4.28",
    "@linxin666/dsh-pet": "0.4.28"
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 旧入口报告哪些故障？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

服务端入口转交兼容外壳。它会维护健康路由，缺少配置时可直接返回。旧式动态成员若导入失败、导出形状不符或启动异常，会按阶段登记；可观察的嵌套实例还有延迟失败处理。健康响应中 ok 和降级列表同时返回，应分别阅读。直接挂载的看板没有经过这条动态导入链，因此空列表不足以证明能保存任务。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/src/index.ts:2-9](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/index.ts#L2-L9)

转交入口。

```text
import { apply as shellApply } from './shell.ts'
import type { ShellConfigInput } from './shell.ts'

export const inject = [] as const

export function apply(ctx: Context, config: ShellConfigInput): Promise<void> {
  return shellApply(ctx, config)
}
```

**依据 2 · 源码核查**：[packages/dsh-web-all/src/shell.ts:77-81](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/shell.ts#L77-L81)

返回降级列表。

```text
        return
      }
      res.writeHead(200, { 'content-type': 'application/json', 'cache-control': 'no-store' })
      res.end(JSON.stringify({ ok: true, degraded: listDegraded() }))
    },
```

**依据 3 · 源码核查**：[packages/dsh-web-all/src/shell.ts:219-235](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/shell.ts#L219-L235)

注册与空配置分支。

<details>
<summary>查看原文（17行）</summary>

```text
export async function apply(ctx: Context, config: ShellConfigInput): Promise<void> {
  holdHealthRoutes(ctx)
  let mounted: MountedFamily | undefined
  let tail: Promise<void> = Promise.resolve()

  const sync = async (): Promise<void> => {
    const raw = liveRowConfig(config)
    const row = isRowConfig(raw) ? raw : undefined
    if (row === undefined) {
      if (raw === undefined) return
      recordDegraded('(no plugin)', 'shape', new Error(`shell row config is not a mapping (row config: ${describeConfig(raw)}); the entry mounted empty`))
      return
    }
    const spec = row.plugin
    if (typeof spec !== 'string' || spec === '') {
      if (isOverrideShape(row)) return
      recordDegraded('(no plugin)', 'shape', new Error(`shell row config is missing the "plugin" package name (row config: ${describeConfig(row)}); the entry mounted empty`))
```

</details>

**依据 4 · 源码核查**：[packages/dsh-web-all/src/shell.ts:252-273](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/shell.ts#L252-L273)

动态导入与异常分类。

<details>
<summary>查看原文（22行）</summary>

```text
    let mod: unknown
    try {
      mod = await import(  spec)
    } catch (error) {
      recordDegraded(spec, 'import', error)
      return
    }
    const plugin = (mod as { default?: unknown; apply?: unknown })?.default ?? mod
    if (typeof plugin !== 'function' && !(typeof plugin === 'object' && plugin !== null && typeof (plugin as { apply?: unknown }).apply === 'function')) {
      recordDegraded(spec, 'shape', new Error(`module has no usable plugin shape (expected a function or { apply })`))
      return
    }
    try {
      const fiber = ctx.plugin(plugin as Parameters<Context['plugin']>[0], family)
      mounted = { spec, config: family, dispose: fiber.dispose, fiber: watchable(fiber) }
      void Promise.resolve(fiber).then(
        () => {},
        error => recordDegraded(spec, 'start', error),
      )
    } catch (error) {
      recordDegraded(spec, 'start', error)
    }
```

</details>

**依据 5 · 源码核查**：[packages/dsh-web-all/src/shell.ts:283-289](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/shell.ts#L283-L289)

观察嵌套状态。

```text
  ctx.on('loader/volatile-update', () => { void schedule() })
  ctx.on('internal/status', (fiber: unknown) => {
    const current = mounted
    if (current?.fiber === undefined || !isNestedFiber(current.fiber, fiber)) return
    recordDeferredStartFailure(current.spec, current.fiber)
  })
  await schedule()
```

**依据 6 · 源码核查**：[packages/dsh-web-all/src/shell.ts:215-217](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/shell.ts#L215-L217)

记录异步失败。

```text
function recordDeferredStartFailure(spec: string, fiber: NestedFiber): void {
  void fiber.await().catch(error => recordDegraded(spec, 'start', error))
}
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 窄屏适配何时生效，移除能恢复什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

网页端复用或插入样式，并根据页面列结构给框架加标识。窄屏点击匹配的会话行后，下一帧仍未折叠才尝试触发按钮。Windows 标题栏及原生移动导航有排除条件。这样能避免对已处理布局重复操作，但类名和按钮结构变化会影响匹配。注销时移除样式、监听和订阅，所示清理代码没有逐个还原先前标注的属性。切回单装时应重载页面验证。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:365-373](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/client/index.ts#L365-L373)

样式复用。

```text
function ensureResponsiveStyle(): HTMLStyleElement {
  const existing = document.querySelector<HTMLStyleElement>('style[data-dsh-compat="responsive"]')
  if (existing !== null) return existing
  const style = document.createElement('style')
  style.dataset.dshCompat = 'responsive'
  style.textContent = RESPONSIVE_CSS
  document.head.appendChild(style)
  return style
}
```

**依据 2 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:465-482](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/client/index.ts#L465-L482)

设置页面属性。

<details>
<summary>查看原文（18行）</summary>

```text
function applyShims(): boolean {
  let changed = false
  for (const [selector, attribute] of COLUMN_SHIMS) {
    const el = document.querySelector(selector)
    const eq = attribute.indexOf('=')
    const name = attribute.slice(0, eq)
    const value = attribute.slice(eq + 1).replace(/^"|"$/g, '')
    if (el !== null && el.getAttribute(name) !== value) {
      el.setAttribute(name, value)
      changed = true
    }
  }
  const frame = document.querySelector('[class*="sidebarCol"]')?.parentElement ?? null
  if (frame !== null && frame.getAttribute('data-dsh-frame') !== '') {
    frame.setAttribute('data-dsh-frame', '')
    changed = true
  }
  if (frame !== null) changed = stampSemanticParts(frame) || changed
```

</details>

**依据 3 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:419-427](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/client/index.ts#L419-L427)

排除条件。

```text
    if (!(target instanceof Element)) return
    // Mirror the official drawer eligibility (ui-layout AppFrame: viewport < 768
    // && !windowsTitlebar). The Windows desktop shell keeps the three-column
    // layout at every width, so the compat drawer must never fold it (#2054).
    if (document.documentElement.hasAttribute('data-windows-titlebar')) return
    if (typeof window.matchMedia !== 'function' || !window.matchMedia('(max-width: 767.98px)').matches) return
    const sidebar = frame.querySelector<HTMLElement>('[data-pane="sidebar"]')
    if (sidebar !== null && sidebar.closest('[data-mobile-nav]') !== null) return
    const toggle = frame.querySelector<HTMLElement>('[data-dsh-responsive-part="sidebar-toggle"]')
```

**依据 4 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:440-460](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/client/index.ts#L440-L460)

点击和取消。

<details>
<summary>查看原文（21行）</summary>

```text
    const sessionRow = target.closest('[class*="sessionRow"]')
    if (sessionRow === null && target.closest('[class*="projectRow"]') !== null) {
      const actions = target.closest('[class*="rowActions"]')
      if (actions === null) return
      const buttons = actions.querySelectorAll('button')
      if (target.closest('button') !== buttons[buttons.length - 1]) return
    }
    if (sessionRow === null && target.closest('[data-dsh-part="sidebar-entry"]') === null && target.closest('[role="treeitem"]') === null) return
    if (raf !== 0) cancelAnimationFrame(raf)
    raf = requestAnimationFrame(() => {
      raf = 0
      if (!frame.hasAttribute('data-sidebar-collapsed')) {
        toggle?.click()
      }
    })
  }
  frame.addEventListener('click', onClick, true)
  return () => {
    frame.removeEventListener('click', onClick, true)
    if (raf !== 0) cancelAnimationFrame(raf)
  }
```

</details>

**依据 5 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:531-560](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/client/index.ts#L531-L560)

重绑定与清理。

<details>
<summary>查看原文（30行）</summary>

```text
export function apply(ctx: Context): void {
  ctx.effect(() => {
    const responsiveStyle = ensureResponsiveStyle()
    const bootShield = installBootShield()
    applyShims()
    let removeMobileDismiss = (): void => {}
    let dismissFrame: HTMLElement | null = null
    let resolvedFrame: HTMLElement | null = null
    const ensureMobileDismiss = (): void => {
      if (resolvedFrame !== null && !resolvedFrame.isConnected) resolvedFrame = null
      const frame = resolvedFrame ?? document.querySelector<HTMLElement>('[data-dsh-frame]')
      resolvedFrame = frame
      if (frame === null) return
      bootShield.dismiss()
      if (frame === dismissFrame) return
      removeMobileDismiss()
      removeMobileDismiss = installMobileSidebarDismiss(frame)
      dismissFrame = frame
    }
    ensureMobileDismiss()
    const unsubscribeBody = subscribeBodyInvalidations(() => {
      applyShims()
      ensureMobileDismiss()
    })
    return () => {
      unsubscribeBody()
      bootShield.remove()
      responsiveStyle.remove()
      removeMobileDismiss()
    }
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样比较整包装配和单装？

**研究主题**：场景与需求、采用判断、效果与总成本、新假设与验证

#### 完整回答

需要同时部署设置与看板的维护者，可在独立配置中检查实际包版本、成员启动和任务读回。只用一项时单装更容易排查。初次要核对解析结果，之后要复核宿主升级和窄屏行为，退出时恢复原配置并检查页面。可试验将成员版本、就绪和一次读回并列，与只看健康列表相比，统计错误归因和每次恢复的时间。若未减少误判或记录更费时，保留手工验收表。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:28-41](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/cordis.patch.yml#L28-L41)

独立成员需分别核对。

<details>
<summary>查看原文（14行）</summary>

```text
# from ../dsh-task-board
- insert:
    - id: web-ui-task-board
      name: '@linxin666/dsh-client-ui-task-board'

# from ../dsh-task-board-github
- insert:
    - id: web-ui-task-board-github
      name: '@linxin666/dsh-client-ui-task-board-github'

# from ../dsh-task-board-team
- insert:
    - id: web-ui-task-board-team
      name: '@linxin666/dsh-client-ui-task-board-team'
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-all/src/shell.ts:80-80](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/shell.ts#L80-L80)

健康输出的粒度。

```text
      res.end(JSON.stringify({ ok: true, degraded: listDegraded() }))
```

#### 缺口

- 缺少同版多环境验收。
  **影响**：无法量化部署节时。
  **进一步探讨**：按通过一次创建与读回的环境记录总工时。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

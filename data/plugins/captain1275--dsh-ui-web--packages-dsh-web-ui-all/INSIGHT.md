# DSH Web UI All

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[d6efc23](https://github.com/CAPTAIN1275/dsh-ui-web/tree/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all)

<!-- BEGIN META -->
[![GitHub ★ 43](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=43&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/CAPTAIN1275/dsh-ui-web) [![npm 30d 595](https://img.shields.io/static/v1?label=npm+30d&message=595&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@captain1275/dsh-web-ui-all) [![最新发布 2026-10-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@captain1275/dsh-web-ui-all)
<!-- END META -->

> **功能**：组合设置、看板、统计和皮肤等网页组件，提供旧布局兼容处理。

> **亮点**：同一清单区分依赖和直接挂载，便于核查整包范围。[Q01](#research-q01)

> **主要限制**：只改类名可能没有触发重标，退出也需检查页面残留。[Q02](#research-q02)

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
  - [Q01 · 哪些组件会被直接挂载？](#detail-section-11)
  - [Q02 · 重绘后旧布局如何识别页面？](#detail-section-12)
  - [Q03 · 如何验证整包值得保留？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要批量部署一组网页组件的维护者。[Q01](#research-q01)

逐个配置需要自行安排设置和扩展顺序。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 整装 | 按清单挂载 | 须检查实际版本 |
| 布局 | 补写列属性 | 依赖类名 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH ≥0.2.0-rc.2 | 必需 | 挂载 | 低版未确认 |
| 成员包 | 相应功能需要 | 提供页面 | 入口可能缺失 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 备份原配置 | 复查成员 |
| 检查 | 切换会话 | 确认三列 |
| 恢复 | 还原并刷新 | 检查残留 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 多包空间 | 核对依赖 | 大小未知 |
| 持续使用 | 重绘开销 | 升级检查 | 频率未知 |
| 失败恢复 | 重载资源 | 单装排查 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 装配 | 分开清单 | 版本兼容 |
| 重标 | 节点观察 | 实际流畅度 |

> **思考**：只改类名可能没有触发重标，退出也需检查页面残留。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一清单区分依赖和直接挂载，便于核查整包范围。[Q01](#research-q01)

观察子树节点变化后重写兼容标识。

<a id="detail-section-5"></a>

### 1.4 主要限制

只改类名可能没有触发重标，退出也需检查页面残留。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

先核对挂载清单再测试页面重绘。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持上述流程，实际效果和投入尚待验证。

- 已检查：作者 README、包清单、源码路径 packages/dsh-web-ui-all/aggregate.yml、packages/dsh-web-ui-all/cordis.patch.yml、packages/dsh-web-ui-all/package.json、packages/dsh-web-ui-all/src/index.ts、packages/dsh-web-ui-all/src/client/index.ts 及固定范围 inventory；组件：packages/dsh-web-ui-all。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅对当前版本作静态分析。
- 下一步：记录每次升级后恢复可用布局和功能的工时。

**分析版本**

- **仓库**：[CAPTAIN1275/dsh-ui-web](https://github.com/CAPTAIN1275/dsh-ui-web)
- **版本号**：0.4.0（[固定提交 d6efc23](https://github.com/CAPTAIN1275/dsh-ui-web/tree/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f)）
- **版本日期**：2026-11-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把布局和成员操作分开验收或能缩短排查时间。[Q03](#research-q03)

记录每次升级后恢复可用布局和功能的工时。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 82 | 61 | 21 | — |
| .ts | source | 3 | 106 | 50 | 48 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/CAPTAIN1275/dsh-ui-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/CAPTAIN1275/dsh-ui-web/issues?q=is%3Aissue+created%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/CAPTAIN1275/dsh-ui-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T12%3A21%3A53.800Z..2026-12-17T12%3A21%3A53.800Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：安装整包后如何判断旧皮肤和成员都在工作？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 哪些组件会被直接挂载？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制、贡献与相对优势

#### 完整回答

为网页工作台同时配置看板和皮肤时，维护者可以按一份补丁核对成员。清单分开维护依赖与插入行，自身兼容层在前，随后是设置、面板和看板。SSH 也有直接插入行，皮肤经过中心展开；完整统计虽列为依赖，却未列在直接汇总的来源中。宿主入口本身为空，需要核对每个成员实际可用性和版本。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-ui-all/aggregate.yml:9-32](https://github.com/CAPTAIN1275/dsh-ui-web/blob/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all/aggregate.yml#L9-L32)

两份清单。

<details>
<summary>查看原文（24行）</summary>

```text
patchFrom:
  - ../dsh-web-ui-settings
  - ../dsh-aionui-panel
  - ../dsh-task-board
  - ../dsh-git-graph
  - ../dsh-pet
  - ../dsh-live-stats
  - ../dsh-usage-dashboard
  - ../dsh-ssh
  - ../dsh-skins
self:
  - ui-web-ui-compat
deps:
  - ../dsh-aionui-panel
  - ../dsh-task-board
  - ../dsh-git-graph
  - ../dsh-pet
  - ../dsh-live-stats
  - ../dsh-usage-dashboard
  - ../dsh-ssh
  - ../dsh-web-ui-settings
  - ../dsh-full-stats
  - ../dsh-skins
  - ../skins/aurora
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-ui-all/cordis.patch.yml:5-23](https://github.com/CAPTAIN1275/dsh-ui-web/blob/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all/cordis.patch.yml#L5-L23)

加载顺序。

<details>
<summary>查看原文（19行）</summary>

```text
# from self
- insert:
    - id: ui-web-ui-compat
      name: '@captain1275/dsh-web-ui-all'

# from ../dsh-web-ui-settings
- insert:
    - id: ui-web-ui-settings
      name: '@captain1275/dsh-client-ui-web-ui-settings'

# from ../dsh-aionui-panel
- insert:
    - id: ui-dsh-aionui-panel
      name: '@captain1275/dsh-client-ui-aionui-panel'

# from ../dsh-task-board
- insert:
    - id: ui-task-board
      name: '@captain1275/dsh-client-ui-task-board'
```

</details>

**依据 3 · 源码核查**：[packages/dsh-web-ui-all/cordis.patch.yml:45-53](https://github.com/CAPTAIN1275/dsh-ui-web/blob/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all/cordis.patch.yml#L45-L53)

SSH 和皮肤中心。

```text
# from ../dsh-ssh
- insert:
    - id: ssh
      name: '@captain1275/dsh-ssh'

# from ../skins/skin-center (via ../dsh-skins)
- insert:
    - id: ui-skin-center
      name: '@captain1275/dsh-client-ui-skin-center'
```

**依据 4 · 源码核查**：[packages/dsh-web-ui-all/package.json:12-21](https://github.com/CAPTAIN1275/dsh-ui-web/blob/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all/package.json#L12-L21)

宿主版本及客户端。

<details>
<summary>查看原文（10行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.2.0-rc.2"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [],
      "platform": "web"
```

</details>

**依据 5 · 源码核查**：[packages/dsh-web-ui-all/package.json:26-36](https://github.com/CAPTAIN1275/dsh-ui-web/blob/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all/package.json#L26-L36)

本地依赖。

<details>
<summary>查看原文（11行）</summary>

```text
    "@captain1275/dsh-client-ui-aionui-panel": "workspace:*",
    "@captain1275/dsh-client-ui-task-board": "workspace:*",
    "@captain1275/dsh-client-ui-git-graph": "workspace:*",
    "@captain1275/dsh-pet": "workspace:*",
    "@captain1275/dsh-live-stats": "workspace:*",
    "@captain1275/dsh-usage-dashboard": "workspace:*",
    "@captain1275/dsh-ssh": "workspace:*",
    "@captain1275/dsh-client-ui-web-ui-settings": "workspace:*",
    "@captain1275/dsh-full-stats": "workspace:*",
    "@captain1275/dsh-skins": "workspace:*",
    "@captain1275/dsh-client-ui-skin-aurora": "workspace:*"
```

</details>

**依据 6 · 源码核查**：[packages/dsh-web-ui-all/src/index.ts:10-14](https://github.com/CAPTAIN1275/dsh-ui-web/blob/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all/src/index.ts#L10-L14)

空宿主入口。

```text
/** Required services: none. */
export const inject = [] as const

/** Host plugin body: nothing to do. */
export function apply(_ctx: Context): void {}
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 重绘后旧布局如何识别页面？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

客户端匹配侧栏、会话和详情列的类名片段，给匹配的首个元素写旧属性，并标记侧栏父节点。子节点变化会重新运行，单独改变类名不在监听范围内。另有旧浏览器 UUID 兼容处理。退出只断开观察器，没有逐个恢复已写属性或全局补充，检查回退应重载页面。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-ui-all/src/client/index.ts:19-42](https://github.com/CAPTAIN1275/dsh-ui-web/blob/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all/src/client/index.ts#L19-L42)

选择器与首个匹配。

<details>
<summary>查看原文（24行）</summary>

```text
/** Column shims: element selector → attribute to stamp. */
const COLUMN_SHIMS: ReadonlyArray<readonly [selector: string, attribute: string]> = [
  ['[class*="sidebarCol"]', 'data-pane="sidebar"'],
  ['[class*="centerCol"]', 'data-pane="conversation"'],
  ['[class*="detailsCol"]', 'data-pane="details"'],
]

/** Stamp one attribute of the form `name="value"` onto an element, if found. */
function stamp(el: Element | null, attribute: string): void {
  if (el === null) return
  const eq = attribute.indexOf('=')
  const name = attribute.slice(0, eq)
  const value = attribute.slice(eq + 1).replace(/^"|"$/g, '')
  el.setAttribute(name, value)
}

/** One pass over the current DOM. */
function applyShims(): void {
  for (const [selector, attribute] of COLUMN_SHIMS) {
    stamp(document.querySelector(selector), attribute)
  }
  // The frame is the grid item that parents the sidebar column.
  stamp(document.querySelector('[class*="sidebarCol"]')?.parentElement ?? null, 'data-dsh-frame=""')
}
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-ui-all/src/client/index.ts:49-63](https://github.com/CAPTAIN1275/dsh-ui-web/blob/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all/src/client/index.ts#L49-L63)

兼容处理。

<details>
<summary>查看原文（15行）</summary>

```text
function polyfillRandomUUID(): void {
  try {
    const c = globalThis.crypto as { randomUUID?: () => string; getRandomValues?: (a: Uint8Array) => Uint8Array }
    if (c !== undefined && typeof c.randomUUID === 'function') return
    const uuid = (): string => {
      const bytes = new Uint8Array(16)
      if (typeof c?.getRandomValues === 'function') c.getRandomValues(bytes)
      else for (let i = 0; i < 16; i++) bytes[i] = Math.floor(Math.random() * 256)
      bytes[6] = (bytes[6]! & 0x0f) | 0x40
      bytes[8] = (bytes[8]! & 0x3f) | 0x80
      const hex = Array.from(bytes, (b) => b.toString(16).padStart(2, '0'))
      return `${hex.slice(0, 4).join('')}-${hex.slice(4, 6).join('')}-${hex.slice(6, 8).join('')}-${hex.slice(8, 10).join('')}-${hex.slice(10, 16).join('')}`
    }
    if (c !== undefined) c.randomUUID = uuid
  } catch { /* crypto 不可用时跳过（浏览器自身会报错） */ }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-web-ui-all/src/client/index.ts:73-83](https://github.com/CAPTAIN1275/dsh-ui-web/blob/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all/src/client/index.ts#L73-L83)

观察范围与清理。

<details>
<summary>查看原文（11行）</summary>

```text
export function apply(ctx: Context): void {
  polyfillRandomUUID()
  ctx.effect(() => {
    applyShims()
    // The shell renders after boot settlement and React can re-create the
    // columns on re-render; re-stamp on any DOM mutation. Idempotent: writes
    // only the same attribute values, so this never fights React.
    const observer = new MutationObserver(applyShims)
    observer.observe(document.body, { childList: true, subtree: true })
    return () => { observer.disconnect() }
  })
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 如何验证整包值得保留？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

先用独立配置确认确实需要所列成员，再切换会话、折叠侧栏并重新打开看板。分开记录设置卡出现、布局正确和任务读回，比较整装与单装在宿主更新后的排查用时。若故障增多或存在不需要的成员，恢复原配置并重载。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-ui-all/cordis.patch.yml:10-23](https://github.com/CAPTAIN1275/dsh-ui-web/blob/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all/cordis.patch.yml#L10-L23)

可独立核实的入口。

<details>
<summary>查看原文（14行）</summary>

```text
# from ../dsh-web-ui-settings
- insert:
    - id: ui-web-ui-settings
      name: '@captain1275/dsh-client-ui-web-ui-settings'

# from ../dsh-aionui-panel
- insert:
    - id: ui-dsh-aionui-panel
      name: '@captain1275/dsh-client-ui-aionui-panel'

# from ../dsh-task-board
- insert:
    - id: ui-task-board
      name: '@captain1275/dsh-client-ui-task-board'
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-ui-all/src/client/index.ts:73-83](https://github.com/CAPTAIN1275/dsh-ui-web/blob/d6efc23ec4bfc3fe8616f7c5d14103d69a4f5a5f/packages/dsh-web-ui-all/src/client/index.ts#L73-L83)

重绘边界。

<details>
<summary>查看原文（11行）</summary>

```text
export function apply(ctx: Context): void {
  polyfillRandomUUID()
  ctx.effect(() => {
    applyShims()
    // The shell renders after boot settlement and React can re-create the
    // columns on re-render; re-stamp on any DOM mutation. Idempotent: writes
    // only the same attribute values, so this never fights React.
    const observer = new MutationObserver(applyShims)
    observer.observe(document.body, { childList: true, subtree: true })
    return () => { observer.disconnect() }
  })
```

</details>

#### 缺口

- 没有实机重绘记录。
  **影响**：无法预测兼容维护量。
  **进一步探讨**：记录每次升级后恢复可用布局和功能的工时。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

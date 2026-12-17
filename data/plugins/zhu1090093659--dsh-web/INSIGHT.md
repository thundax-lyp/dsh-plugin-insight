# DSH Web

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[6babea6](https://github.com/zhu1090093659/dsh-web/tree/6babea6685462ca39c027301b76653606607f39e)

<!-- BEGIN META -->
[![GitHub ★ 10,839](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C839&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web)
<!-- END META -->

> **功能**：通过组合补丁装配 DSH 网页兼容层、设置、市场和任务看板等插件。

> **亮点**：配置行同时列出组件来源与默认停用项，维护者可先统一核查再分别验收。[Q01](#research-q01)

> **主要限制**：兼容层没有报错也无法证明看板已保存数据。功能包需要自己的结果回执。[Q03](#research-q03)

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
  - [Q01 · 固定仓库能确定哪些插件与版本？](#detail-section-11)
  - [Q02 · 页面适配如何呈现和卸载？](#detail-section-12)
  - [Q03 · 兼容外壳的降级记录能代表全套状态吗？](#detail-section-13)
  - [Q04 · 如何在多个环境对照装配收益？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：为多套 DSH 测试环境准备相同网页入口时，可从一份清单开始核对。[Q04](#research-q04)

单独安装可以缩小依赖与回滚范围，但需要逐项维护入口。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 组合配置 | 核对多包入口 | 实际版本需另查 |
| 网页兼容 | 适配移动侧栏 | 依赖页面结构 |
| 外壳记录 | 定位动态加载失败 | 不覆盖全部业务结果 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 网页宿主 | 必需 | 加载配置层 | 聚合包声明至少 0.3.0-rc.3 |
| 功能包解析 | 对应功能必需 | 提供实际能力 | 缺包时不能按清单推断可用 |
| 页面结构匹配 | 移动适配必需 | 定位框架 | 可能无法自动折叠 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 保存原配置和版本 | 另建测试副本 |
| 装配 | 对照生效配置行 | 查明默认停用项 |
| 操作 | 切换窄屏会话并保存测试任务 | 分别核对布局和任务 |
| 验收 | 重开后读回 | 失败切回原环境 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 下载和磁盘资源 | 记录解析结果 | 规模未测 |
| 持续使用 | 多包更新流量 | 核对页面兼容 | 维护时间未知 |
| 失败恢复 | 重新装配资源 | 恢复版本和配置 | 业务数据另核 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 环境准备 | 集中列出入口 | 实际节时 |
| 移动适配 | 按条件折叠侧栏 | 目标设备兼容性 |

> **思考**：兼容层没有报错也无法证明看板已保存数据。功能包需要自己的结果回执。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：配置行同时列出组件来源与默认停用项，维护者可先统一核查再分别验收。[Q01](#research-q01)

串行安排外壳更新可减少重叠操作，但旧模块卸载和新模块启动之间仍需恢复方案。

<a id="detail-section-5"></a>

### 1.4 主要限制

兼容层没有报错也无法证明看板已保存数据。功能包需要自己的结果回执。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

固定测试副本的解析版本后再比较界面与任务读回。若只需单项功能，先核对独立包。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已确认组合清单及兼容层实现，实际解析结果和排障节时未测。

- 已检查：作者 README、包清单、源码路径 package.json、packages/dsh-web-all/cordis.patch.yml、packages/dsh-web-all/package.json、packages/dsh-web-all/src/client/index.ts、packages/dsh-web-all/src/index.ts、packages/dsh-web-all/src/shell.ts、packages/dsh-web-all/src/degraded.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：根组合及网页兼容层，未逐一验证功能包、发布制品和真实设备。
- 下一步：用默认关闭、版本差异与保存失败样例对照诊断准确率。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.28（[固定提交 6babea6](https://github.com/zhu1090093659/dsh-web/tree/6babea6685462ca39c027301b76653606607f39e)）
- **版本日期**：2026-12-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可比较版本、配置和任务结果并列显示后，维护者能否更快找到故障所在。[Q04](#research-q04)

用默认关闭、版本差异与保存失败样例对照诊断准确率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 325 | 28828 | — | — | 589036 |
| .tsx | source | 118 | 26518 | 23687 | 1022 | — |
| .ts | source | 652 | 130866 | 106419 | 12506 | — |
| .js | source | 21 | 6510 | 5470 | 746 | — |
| .mjs | source | 63 | 15773 | 12331 | 2301 | — |
| .ts | test | 506 | 120972 | 95113 | 13833 | — |
| .tsx | test | 94 | 24145 | 18733 | 2365 | — |
| .md | example | 1 | 48 | — | — | 297 |
| .ts | example | 4 | 34 | 22 | 9 | — |
| .mjs | test | 47 | 11832 | 9450 | 1596 | — |
| .cjs | source | 3 | 444 | 322 | 119 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 60](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=60&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=61&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护多个 DSH 网页环境时，组合入口能否替代逐项安装与核验？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 固定仓库能确定哪些插件与版本？

**研究主题**：功能与机制、依赖、兼容与流程、贡献与相对优势

#### 完整回答

根包标记为私有，提供补丁路径并以兼容范围引用聚合包。生成补丁把兼容层、设置、市场、看板等插入不同配置行，指向实际包名。SSH 和技能浏览行另有默认停用设置。比逐个找包方便的是维护者可以审阅统一清单和初始开关，业务能力仍来自独立插件。

聚合包声明宿主下限及网页平台。本地看板等使用工作区引用，外部皮肤等则指定确切版本。根清单的兼容范围与工作区引用都不能代替目标机的实际解析记录。复制同一份 Git 清单仍要比较包版本、用户覆盖和生效行，尤其不能从看见一行就推断已启用。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-18](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/package.json#L2-L18)

根包及依赖范围。

<details>
<summary>查看原文（17行）</summary>

```text
  "name": "dsh-web",
  "version": "0.4.28",
  "private": true,
  "description": "DeepSeek Harness Web GUI 插件全家桶。皮肤、宠物与社区插件索引已拆分为独立仓库（dsh-skins / dsh-pet / dsh-community-plugins），本仓通过 npm 包内置它们。",
  "dsh": {
    "bundle": {
      "patch": "./packages/dsh-web-all/cordis.patch.yml"
    }
  },
  "files": [
    "package.json",
    "packages/dsh-web-all/cordis.patch.yml",
    "locale"
  ],
  "dependencies": {
    "@linxin666/dsh-web-all": "^0.4.28"
  },
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:8-31](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/cordis.patch.yml#L8-L31)

独立配置行直接引用功能包。

<details>
<summary>查看原文（24行）</summary>

```text
# from self
- insert:
    - id: web-ui-compat
      name: '@linxin666/dsh-web-all'

# from ../dsh-web-settings
- insert:
    - id: web-ui-settings
      name: '@linxin666/dsh-client-ui-web-ui-settings'

# from ../dsh-plugin-manager
- insert:
    - id: web-ui-plugin-manager
      name: '@linxin666/dsh-client-ui-plugin-manager'

# from ../dsh-market
- insert:
    - id: web-ui-market
      name: '@linxin666/dsh-client-ui-market'

# from ../dsh-task-board
- insert:
    - id: web-ui-task-board
      name: '@linxin666/dsh-client-ui-task-board'
```

</details>

**依据 3 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:109-121](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/cordis.patch.yml#L109-L121)

默认停用和外部插件行。

<details>
<summary>查看原文（13行）</summary>

```text
# inactive by default (opt-in rows): these ship disabled; each is enabled per row in the
# plugin manager, whose enable writes a user-layer "disabled: false" override that wins.
- id: web-ui-ssh
  disabled: true
- id: web-ui-skill-explorer
  disabled: true

# external bundle: @linxin666/dsh-client-ui-community-plugins

# from external bundle @linxin666/dsh-client-ui-community-plugins (insert row web-ui-community-plugins)
- insert:
    - id: web-ui-community-plugins
      name: '@linxin666/dsh-client-ui-community-plugins'
```

</details>

**依据 4 · 源码核查**：[packages/dsh-web-all/package.json:107-117](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/package.json#L107-L117)

宿主下限和网页声明。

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

本地引用。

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

**依据 6 · 源码核查**：[packages/dsh-web-all/package.json:179-185](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/package.json#L179-L185)

固定外部依赖。

```text
    "@linxin666/dsh-i18n": "workspace:*",
    "@linxin666/dsh-client-ui-diagrams": "workspace:*",
    "@linxin666/dsh-client-ui-browser-view": "workspace:*",
    "@linxin666/dsh-client-ui-community-plugins": "0.4.28",
    "@linxin666/dsh-client-ui-preset-center": "0.4.28",
    "@linxin666/dsh-client-ui-skin-center": "0.4.28",
    "@linxin666/dsh-pet": "0.4.28"
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 页面适配如何呈现和卸载？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

客户端在生命周期内加响应式样式，对页面做适配并寻找宿主框架。页面变动会重新检查框架，若已有框架断开则重新定位。窄屏点击侧栏会按会话行、树节点等特征筛选，再到下一帧检查是否仍展开，必要时触发折叠按钮。这个延迟能让原生操作先处理。

带 Windows 标题栏、已有移动导航或不匹配媒体条件时，该分支会跳过。宿主更改类名或按钮结构也可能使目标不匹配。卸载回调撤销订阅、样式与点击监听，不能据此认为所有插件的数据或页面改写都会一并恢复。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:531-560](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/client/index.ts#L531-L560)

页面重绑定与卸载回调。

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

**依据 2 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:419-427](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/client/index.ts#L419-L427)

限制目标平台和页面类型。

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

**依据 3 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:440-460](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/client/index.ts#L440-L460)

筛选、延迟折叠和解除监听。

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

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 兼容外壳的降级记录能代表全套状态吗？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

根补丁直接挂载的业务包与兼容外壳动态载入的模块要分别观察。聚合包服务端入口转交外壳，旧子路径也可复用同一实现。若没有行配置，外壳可直接结束；确实提供了插件名时才有动态导入、形态检查和启动记录。导入失败、模块结构不符、启动拒绝均有不同标记。

更换模块时先尝试卸载旧模块，再导入新的。若后者失败，这条路径没有自动装回前者的步骤。降级表按插件名保存，无法由空表推断直接挂载的看板成功保存任务。恢复时应切回已知可用的版本组合，独立读回测试任务。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/package.json:22-28](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/package.json#L22-L28)

旧子路径指向共用外壳。

```text
    "./market": "./lib/shells/shell.js",
    "./pet": "./lib/shells/shell.js",
    "./session-archive": "./lib/shells/shell.js",
    "./settings": "./lib/shells/shell.js",
    "./ssh": "./lib/shells/shell.js",
    "./task-board": "./lib/shells/shell.js",
    "./usage": "./lib/shells/shell.js",
```

**依据 2 · 源码核查**：[packages/dsh-web-all/src/index.ts:2-9](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/index.ts#L2-L9)

主入口转交外壳。

```text
import { apply as shellApply } from './shell.ts'
import type { ShellConfigInput } from './shell.ts'

export const inject = [] as const

export function apply(ctx: Context, config: ShellConfigInput): Promise<void> {
  return shellApply(ctx, config)
}
```

**依据 3 · 源码核查**：[packages/dsh-web-all/src/shell.ts:226-242](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/shell.ts#L226-L242)

空配置、无效配置和退役项。

<details>
<summary>查看原文（17行）</summary>

```text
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
      return
    }
    if (RETIRED_PLUGINS.has(spec)) {
      return
    }
    const family = familyConfigOf(row)
    if (mounted !== undefined && mounted.spec === spec && sameFamilyConfig(mounted.config, family)) return
```

</details>

**依据 4 · 源码核查**：[packages/dsh-web-all/src/shell.ts:243-273](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/shell.ts#L243-L273)

先卸载再导入及失败分类。

<details>
<summary>查看原文（31行）</summary>

```text
    if (mounted !== undefined) {
      const previous = mounted
      mounted = undefined
      try {
        await previous.dispose?.()
      } catch (error) {
        console.warn('[dsh-web-all] unmounting the previous family plugin failed:', error)
      }
    }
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

**依据 5 · 源码核查**：[packages/dsh-web-all/src/degraded.ts:20-31](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/degraded.ts#L20-L31)

按插件名记录和读取。

<details>
<summary>查看原文（12行）</summary>

```text
export function recordDegraded(plugin: string, stage: DegradedRecord['stage'], error: unknown): void {
  const message = error instanceof Error ? error.stack ?? error.message : String(error)
  console.error(`[dsh-web-all] plugin degraded (${stage}): ${plugin}\n${message}`)
  shellState().degraded.set(plugin, { plugin, stage, message, reason: failureReason(error), at: new Date().toISOString() })
}

export function clearDegraded(plugin: string): void {
  shellState().degraded.delete(plugin)
}

export function listDegraded(): DegradedRecord[] {
  return [...shellState().degraded.values()]
```

</details>

**依据 6 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:28-31](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/cordis.patch.yml#L28-L31)

看板直接引用独立包。

```text
# from ../dsh-task-board
- insert:
    - id: web-ui-task-board
      name: '@linxin666/dsh-client-ui-task-board'
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何在多个环境对照装配收益？

**研究主题**：场景与需求、效果与总成本、采用判断、新假设与验证

#### 完整回答

需要给多套测试环境配置相同网页入口的维护者，反复逐项安装时容易漏装或忽略默认开关。单独需要看板的人更适合只核查该包。组合试用要保留原配置和依赖记录，另建副本，对照设置入口、默认停用项、移动侧栏及一条可丢弃任务的保存读回。任一关键项无法定位就回到原环境。

可把实际解析版本、配置行状态和任务回执并排列出，与只看降级列表的方式比较。用版本差异、默认停用和保存失败三种样例，按正确定位故障的次数、耗时和额外维护量评价。若误判没有减少或记录成本抵消收益，应继续用独立核查表。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:109-114](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/cordis.patch.yml#L109-L114)

默认关闭样例。

```text
# inactive by default (opt-in rows): these ship disabled; each is enabled per row in the
# plugin manager, whose enable writes a user-layer "disabled: false" override that wins.
- id: web-ui-ssh
  disabled: true
- id: web-ui-skill-explorer
  disabled: true
```

**依据 2 · 源码核查**：[packages/dsh-web-all/src/shell.ts:254-272](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/src/shell.ts#L254-L272)

导入和启动诊断的范围。

<details>
<summary>查看原文（19行）</summary>

```text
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
```

</details>

**依据 3 · 源码核查**：[packages/dsh-web-all/package.json:162-169](https://github.com/zhu1090093659/dsh-web/blob/6babea6685462ca39c027301b76653606607f39e/packages/dsh-web-all/package.json#L162-L169)

多包解析负担。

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

#### 缺口

- 缺少同版多环境部署和任务读回结果。
  **影响**：无法判断是否比单装省时。
  **进一步探讨**：按每套通过完整检查的环境统计安装、复核和恢复时间。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

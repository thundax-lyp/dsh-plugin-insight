# DSH Web All

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[3b482bb](https://github.com/zhu1090093659/dsh-web/tree/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all)

<!-- BEGIN META -->
[![GitHub ★ 10,748](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C748&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 58,192](https://img.shields.io/static/v1?label=npm+30d&message=58%2C192&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-web-all) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-web-all)
<!-- END META -->

> **功能**：为 DSH Web 聚合安装多种功能插件，并提供自己的布局兼容与旧入口兼容层。

> **亮点**：[Q01](#research-q01) 将成员依赖与 profile 挂载统一声明，[Q03](#research-q03) 提供自身响应式兼容。

> **主要限制**：[Q02](#research-q02) 的旧壳降级无法覆盖独立挂载成员，[Q01](#research-q01) 的依赖安装也无法证明实际可用。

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
  - [Q01 · 聚合安装后由谁加载成员，哪些能力仍需单独核查？](#detail-section-11)
  - [Q02 · 兼容壳能解释所有成员的故障吗？](#detail-section-12)
  - [Q03 · 浏览器自身做什么，哪些资源与管理成本仍存在？](#detail-section-13)
  - [Q04 · 什么时候聚合比逐个安装更值得，如何核查？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合需要在多个 DSH profile 维持相同 Web 功能集合的维护者。

逐个安装可以精确约束成员，但维护者需逐一核对依赖与行配置。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 聚合挂载 | 为 profile 声明同一组成员 | 成员独立加载，需逐个核查 |
| 旧行兼容 | 解析仍支持或已退役的入口 | 直接加载成员不受壳保护 |
| Web 布局兼容 | 处理移动布局和观察器 | 依赖宿主框架标记 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| alpha.4 基线 DSH Web | 必需 | 解析并挂载成员 | 不能据包安装推定加载 |
| 可回退的隔离 profile | 试用需要 | 核对多成员和退出 | 使用独立配置 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 核查 | 确定所需成员与兼容 | 清单和目标 profile 对应 |
| 回读 | 独立检查各所需行和一次操作 | 可确认成员实际生效 |
| 退出 | 核对关闭结果 | 必需功能不符时回退 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 多成员包与测试副本 | 检查依赖和行 | 空间和时间未知 |
| 持续与恢复 | 缓存及成员运行资源 | 逐行核对失败、禁用与清理 | 恢复时长未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 统一装配 | 成员行和依赖集中 | 节省的配置及维护工时 |
| 自身兼容层 | 观察器与响应式逻辑 | 多客户端实际体验 |

> **思考**：[Q02](#research-q02) 的旧壳降级无法覆盖独立挂载成员，[Q01](#research-q01) 的依赖安装也无法证明实际可用。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将成员依赖与 profile 挂载统一声明，[Q03](#research-q03) 提供自身响应式兼容。

[Q02](#research-q02) 的旧行降级和真实成员直接加载有明确分界，不把配置成功等同运行。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的旧壳降级无法覆盖独立挂载成员，[Q01](#research-q01) 的依赖安装也无法证明实际可用。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在独立 profile 选定所需成员，逐项核对运行与退出。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持聚合和兼容边界。未验证实际多成员部署、宿主响应式行为或清理。

- 已检查：作者 README、包清单、源码路径 packages/dsh-web-all/README.md、packages/dsh-web-all/aggregate.yml、packages/dsh-web-all/cordis.patch.yml、packages/dsh-web-all/package.json、packages/dsh-web-all/src/client/body-mutations.ts、packages/dsh-web-all/src/client/index.ts、packages/dsh-web-all/src/shell.ts 及固定范围 inventory；组件：packages/dsh-web-all。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：聚合子包清单、产物与自身兼容，成员业务功能只用于核对组合依赖，未实际运行。
- 下一步：独立 profile 比较同成员配置，同时回读启用与退出后的状态。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.23（[固定提交 3b482bb](https://github.com/zhu1090093659/dsh-web/tree/3b482bb4e36eb031fe10c9eb42c538298ee6cb18)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出按依赖、加载与退出逐项展示证据，以实测误诊和恢复耗时验证。

独立 profile 比较同成员配置，同时回读启用与退出后的状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 279 | — | — | 5624 |
| .js | source | 16 | 12693 | 10934 | 1897 | — |
| .ts | source | 9 | 1068 | 764 | 248 | — |
| .ts | test | 10 | 1876 | 1479 | 224 | — |
| .ts | example | 4 | 34 | 22 | 9 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 85](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=85&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 86](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=86&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：怎样确定一个 DSH Web 聚合包安装、挂载了什么，哪些故障能在聚合层得到解释？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 聚合安装后由谁加载成员，哪些能力仍需单独核查？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

希望多个 profile 有一致工具布局的管理员可从聚合包获得共同清单。清单将补丁成员和依赖分别列出，生成补丁用命名空间作为行 ID，以真实包名挂载成员。自己有兼容壳和客户端布局。SSH 和 Skill Explorer 有默认禁用配置；已安装、已挂载、控件可用和已启用是不同阶段。相较逐个安装，减少重复配置，不能由安装成功推定任何一个成员实际出现在该 profile。0.4.23 的 DSH 声明改为 alpha.4，四个外部成员依赖也一起提高，须按当前组合复核实际版本。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/aggregate.yml:1-55](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/aggregate.yml#L1-L55)

补丁来源、聚合自身和依赖分别列出。

<details>
<summary>查看原文（55行）</summary>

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
  - ../dsh-agents
  - ../dsh-remote-bridge
  # dsh-task-board-remote 紧跟远程桥：它的宿主半区把看板的 board.v1 能力面绑到桥的
  # remoteBridge 扩展缝上，还要拿到看板插件（dsh-task-board）的 taskBoard 服务。
  # 两条接缝先就位更稳——行自身会等这两个服务，先挂载只是少一次等待，不是硬依赖，
  # 所以不往前挪。
  # 行 id 派生为 web-ui-task-board-remote、行 name 就是真实包名（#1901 之后家族行直挂
  # 真实包），与官方行名册和独立安装行 id（task-board-remote）都不相交，因此不需要
  # familyIds 覆盖。
  - ../dsh-task-board-remote
  - ../dsh-ssh
  - ../dsh-task-board-ssh
  - ../dsh-liangshen
  - ../dsh-skill-explorer
  - ../dsh-usage
  - ../dsh-session-archive
  - ../dsh-win-bash
  - ../dsh-i18n
  - ../dsh-diagrams
  - ../dsh-browser-view
self:
  - web-ui-compat
deps:
  - ../dsh-plugin-manager
  - ../dsh-market
  - ../dsh-task-board
  - ../dsh-task-board-github
  - ../dsh-task-board-team
  - ../dsh-agents
  - ../dsh-remote-bridge
  - ../dsh-task-board-remote
  - ../dsh-ssh
  - ../dsh-task-board-ssh
  - ../dsh-liangshen
  - ../dsh-skill-explorer
  - ../dsh-usage
  - ../dsh-session-archive
  - ../dsh-win-bash
  - ../dsh-web-settings
  - ../dsh-i18n
  - ../dsh-diagrams
  - ../dsh-browser-view
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:4-21](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/cordis.patch.yml#L4-L21)

家族行以真实名称加载，聚合自身也有入口。

<details>
<summary>查看原文（18行）</summary>

```text
# Rows are namespaced web-ui-* so the bundle can coexist with standalone installs.
# Family rows mount the real plugin package: the loader then serves that package's
# own browser half, and one family switch is one loader switch.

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
```

</details>

**依据 3 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:109-114](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/cordis.patch.yml#L109-L114)

明确保留成员的独立禁用状态。

```text
# inactive by default (opt-in rows): these ship disabled; each is enabled per row in the
# plugin manager, whose enable writes a user-layer "disabled: false" override that wins.
- id: web-ui-ssh
  disabled: true
- id: web-ui-skill-explorer
  disabled: true
```

**依据 4 · 源码核查**：[packages/dsh-web-all/package.json:107-127](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/package.json#L107-L127)

当前 DSH 最低版本和 peer。

<details>
<summary>查看原文（21行）</summary>

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.2.3-alpha.4"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [],
      "platform": "web"
    }
  },
  "scripts": {
    "build": "tsdown",
    "test": "vitest run",
    "prepare": "tsdown",
    "typecheck": "tsgo --noEmit",
    "watch": "tsdown --watch"
  },
  "peerDependencies": {
    "@deepseek-ai/dsh": ">=0.2.3-alpha.4"
```

</details>

**依据 5 · 源码核查**：[packages/dsh-web-all/package.json:182-185](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/package.json#L182-L185)

四个外部成员依赖更新到 0.4.23。

```text
    "@linxin666/dsh-client-ui-community-plugins": "^0.4.23",
    "@linxin666/dsh-client-ui-preset-center": "^0.4.23",
    "@linxin666/dsh-client-ui-skin-center": "^0.4.23",
    "@linxin666/dsh-pet": "^0.4.23"
```

#### 缺口

- 未验证不同包管理器布置的最终可解析成员。
  **影响**：不能将依赖清单当实际 profile 名册。
  **进一步探讨**：隔离 profile 核对监听结果、行状态及所需成员。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 兼容壳能解释所有成员的故障吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

旧行可通过兼容壳尝试加载具体模块。壳区分形状异常、导入失败、启动拒绝及已经退役的旧入口，并保存对应降级信息。配置变化时会处理旧实例释放，再加载新配置。实际生成的成员行直接加载独立包，不能把壳的诊断和失败处理自动外推到这些行。对已退役入口，只能以声明和实际导出明确仍可保留哪些旧配置；见到该包被安装不等于已恢复退役功能。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/src/shell.ts:219-273](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/src/shell.ts#L219-L273)

壳使用实际配置，分开退役、import、shape 和启动错误。

<details>
<summary>查看原文（55行）</summary>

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
      return
    }
    if (RETIRED_PLUGINS.has(spec)) {
      return
    }
    const family = familyConfigOf(row)
    if (mounted !== undefined && mounted.spec === spec && sameFamilyConfig(mounted.config, family)) return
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

**依据 2 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:4-21](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/cordis.patch.yml#L4-L21)

实际家族行直接挂独立模块。

<details>
<summary>查看原文（18行）</summary>

```text
# Rows are namespaced web-ui-* so the bundle can coexist with standalone installs.
# Family rows mount the real plugin package: the loader then serves that package's
# own browser half, and one family switch is one loader switch.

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
```

</details>

#### 缺口

- 没有现场成员故障、重载和清理的观测。
  **影响**：不能保证整个组合故障隔离。
  **进一步探讨**：用可丢弃 profile 分别核对旧兼容行和直接成员的失败报告。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 浏览器自身做什么，哪些资源与管理成本仍存在？

**研究主题**：功能与机制、工程质量与复用、效果与总成本

#### 完整回答

聚合自身 Web 入口装配响应式样式、启动遮挡处理与移动侧栏行为。它复用仍连接的 frame，元素断开才重新查找，订阅共享的 DOM 失效信号；卸载解除监听、移除样式和遮挡。共享观察器有监听者要记录时才保存变更内容，没有订阅者时回收。此逻辑并不实现任何成员的看板或工具。聚合安装节约初始配置次数，但还需关注相互依赖、额外功能暴露和启用状态；浏览器性能收益和磁盘资源占用未知。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:527-557](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/src/client/index.ts#L527-L557)

自身兼容层的挂载、frame 查找及释放。

<details>
<summary>查看原文（31行）</summary>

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
  })
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-all/src/client/body-mutations.ts:69-94](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/src/client/body-mutations.ts#L69-L94)

观察器按订阅者需求保留记录并在最后解除。

<details>
<summary>查看原文（26行）</summary>

```text
    created.observer = new MutationObserver((records) => {
      if (needsRecords(subscribers)) {
        for (const record of records) created.pending.push(record)
      }
      schedule()
    })
    created.observer.observe(document.body ?? document.documentElement, { childList: true, subtree: true })
    registry[HUB_KEY] = created
    hub = created
  }
  const active = hub
  active.subscribers.add(subscriber)
  let subscribed = true
  return () => {
    if (!subscribed) return
    subscribed = false
    active.subscribers.delete(subscriber)
    if (!needsRecords(active.subscribers)) active.pending = []
    if (active.subscribers.size === 0 && registry[HUB_KEY] === active) {
      active.observer.disconnect()
      if (active.frame !== undefined && typeof cancelAnimationFrame === 'function') cancelAnimationFrame(active.frame)
      active.frame = undefined
      active.pending = []
      active.scheduled = false
      delete registry[HUB_KEY]
    }
```

</details>

#### 缺口

- 没有不同客户端和成员数量下的 CPU、内存及失效结果。
  **影响**：不能量化开销或提速。
  **进一步探讨**：在同宿主比较同一成员数量的页面建立与退出状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候聚合比逐个安装更值得，如何核查？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

适合多个可回退 profile 都需要同一类 Web 功能的维护者。先用一套明确功能集合对照独立安装与聚合，分别记录安装、加载、配置可用和关闭后的状态。仅需一个成员时，独立安装通常有更小范围。遇到任一必需成员不可用或关闭后仍有活跃配置，回到已知独立配置。待验证的是将依赖版本、成员行、实际控件及禁用回读并列能否减少误将依赖存在判为功能就绪。若没有降低误判，或反而增加维护时间，就保留当前工具。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:109-114](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/cordis.patch.yml#L109-L114)

启用边界可参与试用对照。

```text
# inactive by default (opt-in rows): these ship disabled; each is enabled per row in the
# plugin manager, whose enable writes a user-layer "disabled: false" override that wins.
- id: web-ui-ssh
  disabled: true
- id: web-ui-skill-explorer
  disabled: true
```

**依据 2 · 源码核查**：[packages/dsh-web-all/src/shell.ts:243-273](https://github.com/zhu1090093659/dsh-web/blob/3b482bb4e36eb031fe10c9eb42c538298ee6cb18/packages/dsh-web-all/src/shell.ts#L243-L273)

兼容壳释放和启动有独立证据，不替代成员实测。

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

#### 缺口

- 没有跨环境同成员集合的人工和失败恢复对照。
  **影响**：不能量化采用收益。
  **进一步探讨**：用独立测试 profile 对照安装、单一成员操作、禁用及回读。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

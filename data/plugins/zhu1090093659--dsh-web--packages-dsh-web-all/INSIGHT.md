# DSH Web All

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[5d92795](https://github.com/zhu1090093659/dsh-web/tree/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-web-all)

<!-- BEGIN META -->
[![GitHub ★ 10,695](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C695&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 78,957](https://img.shields.io/static/v1?label=npm+30d&message=78%2C957&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-web-all) [![最新发布 2026-11-24](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-24&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-web-all)
<!-- END META -->

> **功能**：为 DSH Web 聚合安装家族扩展，同时提供公共界面兼容层。

> **亮点**：[Q01](#research-q01) 统一描述成员名称和启动顺序。[Q03](#research-q03) 根兼容层单独负责公共布局。

> **主要限制**：[Q02](#research-q02) 成员直挂缺少旧壳的降级，且宿主实际版本与 DOM 界面需核对。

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
  - [Q01 · 一个聚合包如何组织数个 DSH Web 扩展？](#detail-section-11)
  - [Q02 · 成员问题是否都能通过兼容壳降级？](#detail-section-12)
  - [Q03 · 浏览器兼容层自己承担哪些工作？](#detail-section-13)
  - [Q04 · 怎样判断聚合比逐个安装更容易维护？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护相同一组 Web 扩展的 DSH 管理者希望减少重复组合配置。

按 profile 单独选择和安装所需的成员。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 聚合配置 | 组合所需成员 | 各成员要独立验收 |
| 兼容层 | 适配布局 | 依赖宿主 DOM |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主加载与解析 | 必要 | 加载成员 | 退回单包 |
| Web 布局 | 界面所需 | 应用兼容 | 原生显示 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 固定同一 profile 的成员 | 能回退 |
| 验证 | 核查代表成员 | 异常恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 依赖资源 | 对比所需成员 | 工时未知 |
| 持续 | 资源与配置 | 核查版本 | 费用未测 |
| 恢复 | 原配置 | 重查残留行 | 耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 聚合 | 实际生成行 | 安装收益 |
| 布局 | 源码有适配 | 真实兼容 |

> **思考**：[Q02](#research-q02) 成员直挂缺少旧壳的降级，且宿主实际版本与 DOM 界面需核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 统一描述成员名称和启动顺序。[Q03](#research-q03) 根兼容层单独负责公共布局。

稳定行 ID 和成员独立入口；公共 DOM 处置在 effect 中清理。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 成员直挂缺少旧壳的降级，且宿主实际版本与 DOM 界面需核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先试一个可恢复 profile 并检查代表成员。异常先回原配置再比较独立包。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持组合和 DOM 接线，宿主成员运行及效果仍未验证。

- 已检查：作者 README、包清单、源码路径 packages/dsh-web-all/aggregate.yml、packages/dsh-web-all/cordis.patch.yml、packages/dsh-web-all/src/index.ts、packages/dsh-web-all/src/shell.ts、packages/dsh-web-all/src/client/index.ts 及固定范围 inventory；组件：packages/dsh-web-all。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定聚合包、生成补丁与兼容层，不代替所有成员的研究。
- 下一步：没有安装或运行成员。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.22（[固定提交 5d92795](https://github.com/zhu1090093659/dsh-web/tree/5d92795af3ffef7714680bd880df7459112c671b)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 启用前预览成员与预期接口，比较是否减少误诊。

没有安装或运行成员。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 279 | — | — | 5624 |
| .js | source | 13 | 10406 | 8832 | 1684 | — |
| .ts | source | 9 | 1430 | 763 | 611 | — |
| .ts | test | 10 | 2256 | 1479 | 608 | — |
| .ts | example | 4 | 52 | 22 | 27 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天关闭 107](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=107&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)

暂未获取：近30天新建。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：区分聚合安装、成员启用、兼容壳和实际界面，核查升级与退出。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 一个聚合包如何组织数个 DSH Web 扩展？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

管理员想在多个 profile 维护相同布局与工具。清单把依赖与补丁来源分别描述，补丁为自身与各成员生成命名空间行，成员通过自身入口加载。较手工重复配置，实际增量是共享清单和默认挂载顺序。安装依赖并不证明宿主找得到顶层成员或控件已挂载，合格结果需各所需行显示就绪并能单独禁用。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/aggregate.yml:1-25](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-web-all/aggregate.yml#L1-L25)

文档定义依赖、成员行和顺序。

<details>
<summary>查看原文（25行）</summary>

```text
# 聚合包清单：patchFrom 的包其 cordis.patch.yml insert 行会被汇总进本包 patch
# deps 的包进 package.json dependencies（workspace:*）：children 作为 dependencies
# 安装，DSH loader 从 profile 顶层解析 patch 行；严格（isolated）布局需在
# profile 配 hoist（nodeLinker: hoisted 或 public-hoist-pattern，见根 README）
# dsh-skins 的 patch 行只有 skin-center，汇总后展开为 web-ui-skin-center
# 所有子插件行 id 统一加 web-ui- 命名空间（生成器剥掉子包 ui- 前缀后加 web-ui-），
# 与独立包安装共存，不再触发 loader duplicate entry id
# self: 聚合包自身也作为插件加载（compat shim 的 host/client 已并入本包，
# 不再需要独立的 dsh-web-compat npm 包 —— npm 对新包名收费）
# 顺序注意：ui-web-ui-settings 排在最前（self 之后），先声明
# web-ui.plugin.item 子槽位，其余插件的设置卡再注入（slots.inject 声明感知，
# 但更早的声明让设置组在任何卡片之前就位，避免观感上的注册顺序歧义）。
# remote-web-ui 已整包删除（由官方 dsh-client-remote-connection 与 dsh-remote-bridge
# 分别承接浏览器配对与隧道/中继栈），此前「远程通道排在 pet 之前，非 loopback 页面
# 先装好配对门控」的顺序约束随之失效。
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
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-all/cordis.patch.yml:8-31](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-web-all/cordis.patch.yml#L8-L31)

实际生成的独立包挂载。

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

#### 缺口

- 未比对发布或锁解析
  **影响**：宿主可能装了依赖但没有激活成员
  **进一步探讨**：先核清单和 profile 有效行再试

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 成员问题是否都能通过兼容壳降级？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主自身进入兼容壳；旧配置按实际包名解析并判定形状，退役登记可以挂空。当前生成补丁直接挂真实独立成员，它们不经过这条壳的降级。聚合清单注明已移除消息编辑且没有旧壳，残留行应按真实配置管理。认为聚合会统一吸收子插件异常没有源码依据。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/src/index.ts:15-21](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-web-all/src/index.ts#L15-L21)

聚合自身入口。

```text
/** Required services: none — the shell must activate before anything else. */
export const inject = [] as const

/** Host plugin body: mount the configured real plugin behind the shell boundary. */
export function apply(ctx: Context, config: ShellConfigInput): Promise<void> {
  return shellApply(ctx, config)
}
```

**依据 2 · 源码核查**：[packages/dsh-web-all/src/shell.ts:379-411](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-web-all/src/shell.ts#L379-L411)

旧壳形状与退役判断。

<details>
<summary>查看原文（33行）</summary>

```text
  /** Mount the real plugin the current row config names, replacing any previous mount. */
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
      // Two legitimate shapes land here and must mount QUIETLY (no degraded
      // record, no throw — an async apply's rejection escapes the loader
      // lifecycle as an unhandled rejection and the host's fail-loud guard
      // kills the whole process):
      // - the SELF row (web-ui-compat): no config at all (undefined or {}).
      //   The compat shim's host half has no host behavior; its browser half
      //   rides the package's ./client face.
      // - a USER bare-row override (`- id: <row>` + `config:` in a patch
      //   layer): patch overrides REPLACE the row config wholesale, so a
      //   hand-written tuning that drops the `plugin` key leaves this row
      //   with nothing to mount. Silence is the documented behavior for that
      //   shape; anything else still lands in the ledger for visibility.
      if (isOverrideShape(row)) return
      recordDegraded('(no plugin)', 'shape', new Error(`shell row config is missing the "plugin" package name (row config: ${describeConfig(row)}); the entry mounted empty`))
      return
    }
    if (RETIRED_PLUGINS.has(spec)) {
      // Stale row from an older profile whose plugin has been retired. Mount empty quietly.
      return
    }
    const family = familyConfigOf(row)
    if (mounted !== undefined && mounted.spec === spec && sameFamilyConfig(mounted.config, family)) return
```

</details>

**依据 3 · 源码核查**：[packages/dsh-web-all/aggregate.yml:63-72](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-web-all/aggregate.yml#L63-L72)

移除项和平台条件。

<details>
<summary>查看原文（10行）</summary>

```text
  - ../dsh-liangshen
  - ../dsh-skill-explorer
  - ../dsh-usage
  - ../dsh-session-archive
  # dsh-message-edit 已彻底移除（包目录删除，消息编辑并重发不再提供）：聚合不再挂载它
  # 的行、也不再依赖它；它没有 tombstones 子路径与 shell-metadata 展示资源，因此不留
  # 退役空壳，老 profile 里残留的行名在 import 阶段硬报错。
  # dsh-win-bash 是 host-only 包（无 src/client/）：win_bash 的可用性只跟随平台与随包
  # 载荷，与是否启用梁神预设无关，注册在 apply 内同步完成。
  - ../dsh-win-bash
```

</details>

#### 缺口

- 未知真实宿主在成员异常时的反馈
  **影响**：升级可能留旧行或部分失败
  **进一步探讨**：对照测试 profile 中单成员禁用和缺项状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 浏览器兼容层自己承担哪些工作？

**研究主题**：工程质量与复用、功能与机制、效果与总成本

#### 完整回答

浏览器入口装配响应式样式、启动遮挡与移动侧栏关闭，当前家族浏览器能力由各行加载。新代码在 frame 元素仍挂载时复用它，失联再查询，统一在 DOM 失效回调调整布局；处置时解除监听与样式。性能好处仍只是可解释路径，实际变化与 Host 标记有关。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:560-603](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-web-all/src/client/index.ts#L560-L603)

公共兼容层、frame 复用与注销。

<details>
<summary>查看原文（44行）</summary>

```text
export function apply(ctx: Context): void {
  // This half is the compat layer only. Every family plugin mounts through its
  // own loader row and brings its own browser half, so nothing is imported or
  // mounted here: the bundle used to carry an inlined copy of all 13 family
  // clients, which made the page download and evaluate 2.9 MB before any
  // family surface could render (issue #1901).
  ctx.effect(() => {
    const responsiveStyle = ensureResponsiveStyle()
    const bootShield = installBootShield()
    applyShims()
    let removeMobileDismiss = (): void => {}
    let dismissFrame: HTMLElement | null = null
    let resolvedFrame: HTMLElement | null = null
    const ensureMobileDismiss = (): void => {
      // The frame element is stable for the page lifetime; re-query only when
      // the cached one is gone. A document.querySelector per mutation batch
      // was paid for every streaming commit even though the answer never
      // changed.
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
    // The shell renders after boot settlement and React can re-create the
    // columns on re-render. The hub already coalesces callbacks per frame;
    // scheduling another frame here would delay hooks and leave work alive
    // after this effect is disposed. Attribute writes remain idempotent.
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

#### 缺口

- 没有本次长会话性能测量
  **影响**：不能把少查询外推到更快的业务响应
  **进一步探讨**：在固定宿主对照重复更新与窄屏操作

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断聚合比逐个安装更容易维护？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

在临时 profile 中按同一所需成员做聚合和单包对照，记录解析、启用和一次可观察操作，分别记录设置人工、资源与失败恢复。假设把依赖安装、加载行、接口可用和退出结果放进用户可见预览可减少误诊；出现处置后残留或关键成员不可用时恢复原配置。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-web-all/aggregate.yml:1-18](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-web-all/aggregate.yml#L1-L18)

形成可对照清单。

<details>
<summary>查看原文（18行）</summary>

```text
# 聚合包清单：patchFrom 的包其 cordis.patch.yml insert 行会被汇总进本包 patch
# deps 的包进 package.json dependencies（workspace:*）：children 作为 dependencies
# 安装，DSH loader 从 profile 顶层解析 patch 行；严格（isolated）布局需在
# profile 配 hoist（nodeLinker: hoisted 或 public-hoist-pattern，见根 README）
# dsh-skins 的 patch 行只有 skin-center，汇总后展开为 web-ui-skin-center
# 所有子插件行 id 统一加 web-ui- 命名空间（生成器剥掉子包 ui- 前缀后加 web-ui-），
# 与独立包安装共存，不再触发 loader duplicate entry id
# self: 聚合包自身也作为插件加载（compat shim 的 host/client 已并入本包，
# 不再需要独立的 dsh-web-compat npm 包 —— npm 对新包名收费）
# 顺序注意：ui-web-ui-settings 排在最前（self 之后），先声明
# web-ui.plugin.item 子槽位，其余插件的设置卡再注入（slots.inject 声明感知，
# 但更早的声明让设置组在任何卡片之前就位，避免观感上的注册顺序歧义）。
# remote-web-ui 已整包删除（由官方 dsh-client-remote-connection 与 dsh-remote-bridge
# 分别承接浏览器配对与隧道/中继栈），此前「远程通道排在 pet 之前，非 loopback 页面
# 先装好配对门控」的顺序约束随之失效。
patchFrom:
  - ../dsh-web-settings
  - ../dsh-plugin-manager
```

</details>

**依据 2 · 源码核查**：[packages/dsh-web-all/src/client/index.ts:593-603](https://github.com/zhu1090093659/dsh-web/blob/5d92795af3ffef7714680bd880df7459112c671b/packages/dsh-web-all/src/client/index.ts#L593-L603)

浏览器兼容层可见的清理边界。

<details>
<summary>查看原文（11行）</summary>

```text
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

#### 缺口

- 未测真实成员矩阵或净维护成本
  **影响**：不适合把聚合视为全量验收
  **进一步探讨**：单 profile 回读成员、接口和退出

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

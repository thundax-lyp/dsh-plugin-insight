# Mineradio

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[4e91b66](https://github.com/dhicoc/dsh-theme-mineradio/tree/4e91b6664dea2a640f22cf0fe89639001207e97b)

<!-- BEGIN META -->
[![GitHub ★ 22](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=22&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dhicoc/dsh-theme-mineradio) [![npm 30d 2,400](https://img.shields.io/static/v1?label=npm+30d&message=2%2C400&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-theme-mineradio) [![最新发布 2026-11-14](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-14&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-theme-mineradio)
<!-- END META -->

> **功能**：在 DSH 网页增加一套可调背景和动效，并与宿主外观设置同步。

> **亮点**：[Q01](#research-q01) 提供更多可调资源和视觉效果

> **主要限制**：[Q02](#research-q02) 浏览器资源、可读与性能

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
  - [Q01 · 频繁使用 DSH 网页的人能调什么？](#detail-section-11)
  - [Q02 · 资源权限和停用的具体边界是什么？](#detail-section-12)
  - [Q03 · 谁可以观察，何时回默认主题？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 个人调整常用 DSH 网页外观

DSH 默认皮肤和明暗设置

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 可调主题和背景 | 外观贡献为主，真实帧率未验 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 网页 | 是 | 外观设置插槽 | 使用默认主题 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 用同一普通会话在默认和主题下观察可读性 | 与旧路径结果一致 |
| 退出 | 测试相同长对话的可读性与退出 | 原流程可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | 测试主题可读和流畅度 | 环境核对和对照 | 实际投入未测 |
| 退出 | 关闭效果并核浏览器偏好 | 恢复及核对 | 实际耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 实际增量 | 提供更多可调资源和视觉效果 | 任务收益及频率 |
| 退出 | 源码路径可查 | 实测恢复成本 |

> **思考**：[Q02](#research-q02) 浏览器资源、可读与性能

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 提供更多可调资源和视觉效果

设置插槽、主题效果及浏览器偏好

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 浏览器资源、可读与性能

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q03](#research-q03) 测试相同长对话的可读性与退出

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码核查，真实宿主及用户任务未验。

- 已检查：作者 README、包清单、源码路径 package.json、src/client/index.ts、src/client/theme-layer.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件的正常授权使用。
- 下一步：仅固定源码静读。

**分析版本**

- **仓库**：[dhicoc/dsh-theme-mineradio](https://github.com/dhicoc/dsh-theme-mineradio)
- **版本号**：3.0.6（[固定提交 4e91b66](https://github.com/dhicoc/dsh-theme-mineradio/tree/4e91b6664dea2a640f22cf0fe89639001207e97b)）
- **版本日期**：2026-11-14（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q03](#research-q03) 非默认外观偏好强的个人可能愿意使用

仅固定源码静读。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 15 | 1049 | — | — | 20201 |
| .mjs | source | 4 | 415 | 342 | 49 | — |
| .js | source | 3 | 165 | 144 | 5 | — |
| .ts | source | 29 | 7542 | 5547 | 1465 | — |
| .tsx | source | 3 | 859 | 629 | 207 | — |
| .mjs | test | 9 | 809 | 768 | 44 | — |
| .md | example | 1 | 3 | — | — | 41 |
| .ts | test | 1 | 64 | 45 | 13 | — |

</details>

**活跃度**

[![近30天新建 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=1&color=737b86&logo=github)](https://github.com/dhicoc/dsh-theme-mineradio/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/dhicoc/dsh-theme-mineradio/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：初次研究固定 4e91b6664dea2a640f22cf0fe89639001207e97b，核对任务增量、采用边界和回退。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 频繁使用 DSH 网页的人能调什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

插件在宿主设置提供总开关和外观调节，两处界面同步同一设置状态。相较默认主题，它加入可配背景和视觉效果；贡献主要是外观偏好。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:123-131](https://github.com/dhicoc/dsh-theme-mineradio/blob/4e91b6664dea2a640f22cf0fe89639001207e97b/src/client/index.ts#L123-L131)

两处设置跟随同一视觉状态

```text
  const sync = (): void => {
    const next = payload()
    pluginBound?.sync(next, revision)
    appearanceBound?.sync(next, revision)
    revision += 1
  }
  // The Appearance switch flips the brightness knob's half-range; re-sync
  // both stores so the row re-renders with the new range.
  ctx.effect(() => ctx.on('theme/change', () => { sync() }), 'ui-mineradio: appearance scheme sync')
```

**依据 2 · 源码核查**：[src/client/index.ts:275-293](https://github.com/dhicoc/dsh-theme-mineradio/blob/4e91b6664dea2a640f22cf0fe89639001207e97b/src/client/index.ts#L275-L293)

设置两处实际插槽

<details>
<summary>查看原文（19行）</summary>

```text
  ctx.slots.inject('settings.plugins.tab', () => ctx.slots.register({
    name: 'settings.plugins.tab',
    id: 'mineradio',
    order: 20,
    label: 'Mineradio',
    store: pluginStore,
    locale: NS,
    inject: pluginInjected,
  }, MineradioPluginCard))

  // Glass knobs row in the General section, directly under Appearance (10).
  ctx.slots.inject('settings.general.item', () => ctx.slots.register({
    name: 'settings.general.item',
    id: 'mineradio',
    order: 11,
    store: appearanceStore,
    locale: NS,
    inject: appearanceInjected,
  }, MineradioAppearanceRow))
```

</details>

**依据 3 · 源码核查**：[src/client/theme-layer.ts:1143-1156](https://github.com/dhicoc/dsh-theme-mineradio/blob/4e91b6664dea2a640f22cf0fe89639001207e97b/src/client/theme-layer.ts#L1143-L1156)

视觉效果开关

<details>
<summary>查看原文（14行）</summary>

```text
  setEnabled(value: boolean): void {
    if (value === this.enabled) return
    this.enabled = value
    writeEnabled(value)
    this.sync()
  }

  /** Set the rendering mode ('mica' or 'compat'). */
  setMode(value: 'mica' | 'compat'): void {
    if (value === this.settings.mode) return
    this.settings.mode = value
    writeMode(value)
    if (this.enabled) { this.applySettings(); this.applyTokens() }
  }
```

</details>

#### 缺口

- 目标宿主版本的可用与性能
  **影响**：影响外观收益
  **进一步探讨**：用同一普通会话在默认和主题下观察可读性

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 资源权限和停用的具体边界是什么？

**研究主题**：工程质量与复用、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

固定实现读取已选视频前查询当前读取权限，浏览器本地偏好有独立生命周期，并包含旧偏好迁移。停用清理视觉和音频效果，持久偏好是否残留或重载是否恢复仍需浏览器核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/theme-layer.ts:1863-1884](https://github.com/dhicoc/dsh-theme-mineradio/blob/4e91b6664dea2a640f22cf0fe89639001207e97b/src/client/theme-layer.ts#L1863-L1884)

卸载释放渲染及音频效果

<details>
<summary>查看原文（22行）</summary>

```text
    // theme leaves no residue behind.
    this.censusHandle?.dispose()
    this.censusHandle = undefined
    this.spotlightDisposer?.()
    this.spotlightDisposer = undefined
    this.starRiverHandle?.dispose()
    this.starRiverHandle = undefined
    this.cinemaDrift?.dispose()
    this.cinemaDrift = undefined
    this.dispersion?.dispose()
    this.dispersion = undefined
    this.specularParallaxDisposer?.()
    this.specularParallaxDisposer = undefined
    this.whaleHandle?.dispose()
    this.whaleHandle = undefined
    this.meshHandle?.dispose()
    this.meshHandle = undefined
    this.audioHandle?.dispose()
    this.audioHandle = undefined
    this.stationDisposer?.()
    this.stationDisposer = undefined
    this.stationOffset = 0
```

</details>

**依据 2 · 源码核查**：[src/client/theme-layer.ts:1525-1533](https://github.com/dhicoc/dsh-theme-mineradio/blob/4e91b6664dea2a640f22cf0fe89639001207e97b/src/client/theme-layer.ts#L1525-L1533)

已有视频的读取权限检查

```text
              if (this.settings.wallpaper !== wallpaper) return // stale load
              try {
                // The browser remembers the file authorization; only a live
                // grant lets us re-read the original file automatically.
                const permission = await handle.queryPermission({ mode: 'read' })
                if (permission !== 'granted') return // re-authorize on 选择视频 click
                const file = await handle.getFile()
                const url = URL.createObjectURL(file)
                if (this.videoObjectUrl !== undefined) URL.revokeObjectURL(this.videoObjectUrl)
```

**依据 3 · 源码核查**：[src/client/theme-layer.ts:1143-1156](https://github.com/dhicoc/dsh-theme-mineradio/blob/4e91b6664dea2a640f22cf0fe89639001207e97b/src/client/theme-layer.ts#L1143-L1156)

视觉效果开关

<details>
<summary>查看原文（14行）</summary>

```text
  setEnabled(value: boolean): void {
    if (value === this.enabled) return
    this.enabled = value
    writeEnabled(value)
    this.sync()
  }

  /** Set the rendering mode ('mica' or 'compat'). */
  setMode(value: 'mica' | 'compat'): void {
    if (value === this.settings.mode) return
    this.settings.mode = value
    writeMode(value)
    if (this.enabled) { this.applySettings(); this.applyTokens() }
  }
```

</details>

**依据 4 · 源码核查**：[src/client/theme-layer.ts:1039-1054](https://github.com/dhicoc/dsh-theme-mineradio/blob/4e91b6664dea2a640f22cf0fe89639001207e97b/src/client/theme-layer.ts#L1039-L1054)

偏好迁移和浏览器状态

<details>
<summary>查看原文（16行）</summary>

```text
  /** Re-read every knob from localStorage into memory. */
  private reloadSettings(): void {
    try {
      // One-shot cleanup: knobs from reverted iterations never shipped.
      localStorage.removeItem('dsh.ui-mineradio.tilt')
      localStorage.removeItem('dsh.ui-mineradio.lens')
      localStorage.removeItem('dsh.ui-mineradio.fluidTone')
      // One-shot decoration migration: the Mineradio rework ships the star
      // river as the particle stage, so stale whale/critters/mesh = on
      // preferences from the Aqua era are dropped once and re-defaulted.
      if (localStorage.getItem('dsh.ui-mineradio.decor.v2') === null) {
        localStorage.removeItem(WHALE_KEY)
        localStorage.removeItem(CRITTERS_KEY)
        localStorage.removeItem(MESH_KEY)
        localStorage.setItem('dsh.ui-mineradio.decor.v2', '1')
      }
```

</details>

#### 缺口

- 浏览器兼容、帧时和资源处理边界
  **影响**：影响低性能设备与可访问性
  **进一步探讨**：用获授权的公开媒体核视觉停用和资源释放

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 谁可以观察，何时回默认主题？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议希望定制 DSH 外观的个人先观察。相较默认主题，两处设置可同步调节背景和视觉效果。若长会话出现可读性下降、交互卡顿或外部媒体权限不符合预期，关闭效果并用宿主默认主题继续。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.ts:123-131](https://github.com/dhicoc/dsh-theme-mineradio/blob/4e91b6664dea2a640f22cf0fe89639001207e97b/src/client/index.ts#L123-L131)

两处设置跟随同一视觉状态

```text
  const sync = (): void => {
    const next = payload()
    pluginBound?.sync(next, revision)
    appearanceBound?.sync(next, revision)
    revision += 1
  }
  // The Appearance switch flips the brightness knob's half-range; re-sync
  // both stores so the row re-renders with the new range.
  ctx.effect(() => ctx.on('theme/change', () => { sync() }), 'ui-mineradio: appearance scheme sync')
```

**依据 2 · 源码核查**：[src/client/index.ts:275-293](https://github.com/dhicoc/dsh-theme-mineradio/blob/4e91b6664dea2a640f22cf0fe89639001207e97b/src/client/index.ts#L275-L293)

设置两处实际插槽

<details>
<summary>查看原文（19行）</summary>

```text
  ctx.slots.inject('settings.plugins.tab', () => ctx.slots.register({
    name: 'settings.plugins.tab',
    id: 'mineradio',
    order: 20,
    label: 'Mineradio',
    store: pluginStore,
    locale: NS,
    inject: pluginInjected,
  }, MineradioPluginCard))

  // Glass knobs row in the General section, directly under Appearance (10).
  ctx.slots.inject('settings.general.item', () => ctx.slots.register({
    name: 'settings.general.item',
    id: 'mineradio',
    order: 11,
    store: appearanceStore,
    locale: NS,
    inject: appearanceInjected,
  }, MineradioAppearanceRow))
```

</details>

**依据 3 · 源码核查**：[src/client/theme-layer.ts:1863-1884](https://github.com/dhicoc/dsh-theme-mineradio/blob/4e91b6664dea2a640f22cf0fe89639001207e97b/src/client/theme-layer.ts#L1863-L1884)

卸载释放渲染及音频效果

<details>
<summary>查看原文（22行）</summary>

```text
    // theme leaves no residue behind.
    this.censusHandle?.dispose()
    this.censusHandle = undefined
    this.spotlightDisposer?.()
    this.spotlightDisposer = undefined
    this.starRiverHandle?.dispose()
    this.starRiverHandle = undefined
    this.cinemaDrift?.dispose()
    this.cinemaDrift = undefined
    this.dispersion?.dispose()
    this.dispersion = undefined
    this.specularParallaxDisposer?.()
    this.specularParallaxDisposer = undefined
    this.whaleHandle?.dispose()
    this.whaleHandle = undefined
    this.meshHandle?.dispose()
    this.meshHandle = undefined
    this.audioHandle?.dispose()
    this.audioHandle = undefined
    this.stationDisposer?.()
    this.stationDisposer = undefined
    this.stationOffset = 0
```

</details>

#### 缺口

- 长时间帧率和主题清理后状态
  **影响**：决定是否日常开启
  **进一步探讨**：测试相同长对话的可读性与退出

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

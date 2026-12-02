# DSH Official Homepage Theme

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[5c35e0c](https://github.com/JohnnyTing/dsh-official-homepage-theme/tree/5c35e0c93511a2e6006772997e2caad190ff51e7)

<!-- BEGIN META -->
[![GitHub ★ 23](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=23&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/JohnnyTing/dsh-official-homepage-theme) [![npm 30d 3,009](https://img.shields.io/static/v1?label=npm+30d&message=3%2C009&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-official-homepage-theme) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-official-homepage-theme)
<!-- END META -->

> **功能**：为 DSH Web 加载可配置的主题配色、背景和指针效果。

> **亮点**：客户端装载样式及背景，建立指针设置表单并挂入通用设置。它同时覆盖根与 body 色板变量，影响范围包括相关页面样式。 见 [Q01](#research-q01)。

> **主要限制**：启动读取 prefers-reduced-motion 来选择对应逻辑。主题切换事件仍重新应用插件的色板和覆盖值。读取浏览器减动态设置不能单独证明所有效果或性能均满足使用需求。 见 [Q02](#research-q02)。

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
  - [Q01 · 装载后给用户增加什么界面动作？](#detail-section-11)
  - [Q02 · 原主题和减少动态效果设置如何参与？](#detail-section-12)
  - [Q03 · 卸载时如何处理已有界面？](#detail-section-13)
  - [Q04 · 怎样检查外观收益和退出代价？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：偏好主题的用户调整 Web 界面的展示效果

使用 DSH 自带主题设置

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 界面 | Web 调色、背景与指针效果。 | 共存未知 | 
 | 事件监听 | 主题切换后重设调色。 | 共存未知 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 宿主与相关资源 | 必需 | 兼容 DSH Web、插槽与浏览器图形支持 | 回使用 DSH 自带主题设置 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 选择任务 | 偏好主题的用户调整 Web 界面的展示效果 | 固定插件载入 | 
 | 对照 | 用同一页面逐项对照颜色、动态和停用状态 | 保留人工路径 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 兼容 DSH Web、插槽与浏览器图形支持 | 验收入口 | 实际时间未知 | 
 | 持续 | 启动读取 prefers-reduced-motion 来选择对应逻辑。主题切换事件仍重新应用插件的色板和覆盖值。读取浏览器减动态设置不能单独证明所有效果或性能均满足使用需求。 | 观察实际收益 | 耗时待测 | 
 | 退出 | 使用 DSH 自带主题设置 | 核对现场状态 | 可独立走人工 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 主要任务 | 客户端修改样式并把指针调节接入设置 | 运行性能未测 |

> **思考**：启动读取 prefers-reduced-motion 来选择对应逻辑。主题切换事件仍重新应用插件的色板和覆盖值。读取浏览器减动态设置不能单独证明所有效果或性能均满足使用需求。 见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：客户端装载样式及背景，建立指针设置表单并挂入通用设置。它同时覆盖根与 body 色板变量，影响范围包括相关页面样式。 见 [Q01](#research-q01)。

客户端销毁控制器、表单和背景并移除样式，再恢复安装时保存的颜色变量和 palette。其他主题同时写同一变量时的顺序未验。 见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

启动读取 prefers-reduced-motion 来选择对应逻辑。主题切换事件仍重新应用插件的色板和覆盖值。读取浏览器减动态设置不能单独证明所有效果或性能均满足使用需求。 见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

想调整 DSH Web 外观的用户可观察插件的指针设置。比宿主主题多独立配置指针和动效。若影响无障碍、页面性能或与其他主题冲突，恢复宿主主题。 见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定源码中的入口、行为与限制，实际运行待验证。

- 已检查：作者 README、包清单、源码路径 src/client/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定选中根包；限报告列出的能力。
- 下一步：用同一页面逐项对照颜色、动态和停用状态

**分析版本**

- **仓库**：[JohnnyTing/dsh-official-homepage-theme](https://github.com/JohnnyTing/dsh-official-homepage-theme)
- **版本号**：1.0.13（[固定提交 5c35e0c](https://github.com/JohnnyTing/dsh-official-homepage-theme/tree/5c35e0c93511a2e6006772997e2caad190ff51e7)）
- **版本日期**：2026-11-17（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用同一页面逐项对照颜色、动态和停用状态 见 [Q04](#research-q04)。

用同一页面逐项对照颜色、动态和停用状态

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 15 | 4600 | 4123 | 92 | — |
| .md | source | 2 | 158 | — | — | 664 |
| .mjs | source | 2 | 107 | 92 | 0 | — |
| .mjs | test | 8 | 889 | 789 | 7 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/JohnnyTing/dsh-official-homepage-theme/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：偏好主题的用户调整 Web 界面的展示效果能否通过固定入口完成该任务？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 装载后给用户增加什么界面动作？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

客户端装载样式及背景，建立指针设置表单并挂入通用设置。它同时覆盖根与 body 色板变量，影响范围包括相关页面样式。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.js:206-225](https://github.com/JohnnyTing/dsh-official-homepage-theme/blob/5c35e0c93511a2e6006772997e2caad190ff51e7/src/client/index.js#L206-L225)

两层样式覆盖。

<details>
<summary>查看原文（20行）</summary>

```text
function installTokenOverrides() {
  const targets = [document.documentElement, document.body]
  const previous = new Map()
  const applyTokens = () => {
    for (const target of targets) {
      for (const [name, value] of Object.entries(OFFICIAL_HARNESS_TOKENS)) {
        const key = `${target === document.body ? 'body' : 'root'}:${name}`
        if (!previous.has(key)) {
          previous.set(key, {
            target,
            name,
            value: target.style.getPropertyValue(name),
            priority: target.style.getPropertyPriority(name)
          })
        }
        target.style.setProperty(name, value)
      }
    }
  }

```

</details>

**依据 2 · 源码核查**：[src/client/index.js:235-260](https://github.com/JohnnyTing/dsh-official-homepage-theme/blob/5c35e0c93511a2e6006772997e2caad190ff51e7/src/client/index.js#L235-L260)

客户端真实装载与设置。

<details>
<summary>查看原文（26行）</summary>

```text
export function apply(ctx) {
  if (!isBrowser()) return

  ctx.effect(() => {
    const style = installStyle()
    const stopBackground = installBackgroundLayer()
    const palette = installDarkPaletteLock()
    const tokens = installTokenOverrides()
    const form = createHostSettingsForm(ctx, PLUGIN_ID)
    const pointer = createSettingsController(form)
    const stopPointerEffects = installPointerEffects(pointer)
    document.documentElement.setAttribute('data-dsh-harness-official-theme', '')
    /* The presenter rewrites the body palette attribute on every theme change;
       re-assert the replica's palette after it settled for this revision. */
    ctx.on('theme/change', () => {
      queueMicrotask(() => {
        palette.applyPalette()
        tokens.applyTokens()
      })
    })
    ctx.slots.inject('settings.general.item', () => ctx.slots.register({
      name: 'settings.general.item',
      id: 'harness-official-pointer-effects',
      order: 18,
      inject: () => ({ pointer })
    }, OfficialPointerRow))
```

</details>

#### 缺口

- 实际宿主主题兼容未知
  **影响**：宿主自带主题
  **进一步探讨**：对照设置所控的效果

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 原主题和减少动态效果设置如何参与？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

启动读取 prefers-reduced-motion 来选择对应逻辑。主题切换事件仍重新应用插件的色板和覆盖值。读取浏览器减动态设置不能单独证明所有效果或性能均满足使用需求。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.js:80-107](https://github.com/JohnnyTing/dsh-official-homepage-theme/blob/5c35e0c93511a2e6006772997e2caad190ff51e7/src/client/index.js#L80-L107)

效果初始化和减动态设置。

<details>
<summary>查看原文（28行）</summary>

```text
function installPointerEffects(settings) {
  const root = document.documentElement
  const reducedMotion = window.matchMedia?.('(prefers-reduced-motion: reduce)').matches === true
  const interactionSources = createOfficialInteractionSources(reducedMotion)
  const field = createOfficialPointerField(reducedMotion, interactionSources)
  const fish = createOfficialFishSchool(reducedMotion, interactionSources)
  const grid = createOfficialElasticGrid(reducedMotion, interactionSources)

  const applySettings = () => {
    const value = settings.get().value
    root.toggleAttribute('data-dsh-harness-official-pointer-disabled', !value.enabled)
    root.style.setProperty('--dsh-harness-official-intensity', String(value.intensity))
    field.setIntensity(value.intensity)
    field.setEnabled(value.enabled)
    fish.setEnabled(value.fishEnabled)
    grid.setEnabled(value.gridEnabled)
  }

  applySettings()
  const unsubscribe = settings.subscribe(applySettings)
  return () => {
    unsubscribe()
    field.destroy()
    grid.destroy()
    fish.destroy()
    interactionSources.destroy()
    root.style.removeProperty('--dsh-harness-official-intensity')
    root.removeAttribute('data-dsh-harness-official-pointer-disabled')
```

</details>

**依据 2 · 源码核查**：[src/client/index.js:246-253](https://github.com/JohnnyTing/dsh-official-homepage-theme/blob/5c35e0c93511a2e6006772997e2caad190ff51e7/src/client/index.js#L246-L253)

宿主主题切换事件。

```text
    document.documentElement.setAttribute('data-dsh-harness-official-theme', '')
    /* The presenter rewrites the body palette attribute on every theme change;
       re-assert the replica's palette after it settled for this revision. */
    ctx.on('theme/change', () => {
      queueMicrotask(() => {
        palette.applyPalette()
        tokens.applyTokens()
      })
```

#### 缺口

- 无障碍效果与资源消耗未知
  **影响**：保留原主题
  **进一步探讨**：按不同减动态设置检查表现

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 卸载时如何处理已有界面？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

客户端销毁控制器、表单和背景并移除样式，再恢复安装时保存的颜色变量和 palette。其他主题同时写同一变量时的顺序未验。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.js:206-232](https://github.com/JohnnyTing/dsh-official-homepage-theme/blob/5c35e0c93511a2e6006772997e2caad190ff51e7/src/client/index.js#L206-L232)

保存及恢复值。

<details>
<summary>查看原文（27行）</summary>

```text
function installTokenOverrides() {
  const targets = [document.documentElement, document.body]
  const previous = new Map()
  const applyTokens = () => {
    for (const target of targets) {
      for (const [name, value] of Object.entries(OFFICIAL_HARNESS_TOKENS)) {
        const key = `${target === document.body ? 'body' : 'root'}:${name}`
        if (!previous.has(key)) {
          previous.set(key, {
            target,
            name,
            value: target.style.getPropertyValue(name),
            priority: target.style.getPropertyPriority(name)
          })
        }
        target.style.setProperty(name, value)
      }
    }
  }

  applyTokens()
  return {
    applyTokens,
    restore: () => {
      for (const value of previous.values()) value.target.style.setProperty(value.name, value.value, value.priority)
    }
  }
```

</details>

**依据 2 · 源码核查**：[src/client/index.js:262-270](https://github.com/JohnnyTing/dsh-official-homepage-theme/blob/5c35e0c93511a2e6006772997e2caad190ff51e7/src/client/index.js#L262-L270)

销毁顺序。

```text
    return () => {
      stopPointerEffects()
      pointer.destroy()
      form.destroy()
      stopBackground()
      style?.remove()
      tokens.restore()
      palette.restore()
      document.documentElement.removeAttribute('data-dsh-harness-official-theme')
```

#### 缺口

- 共存未知
  **影响**：回宿主自带主题
  **进一步探讨**：对照启用和禁用后的实际颜色

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样检查外观收益和退出代价？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在单独的 Web profile 对照宿主自带主题，记录效果是否和偏好一致、无障碍及滚动、停用后界面颜色是否恢复。看到明显性能影响或主题冲突即回原主题。

#### 证据与依据

**依据 1 · 源码核查**：[src/client/index.js:80-107](https://github.com/JohnnyTing/dsh-official-homepage-theme/blob/5c35e0c93511a2e6006772997e2caad190ff51e7/src/client/index.js#L80-L107)

动态内容。

<details>
<summary>查看原文（28行）</summary>

```text
function installPointerEffects(settings) {
  const root = document.documentElement
  const reducedMotion = window.matchMedia?.('(prefers-reduced-motion: reduce)').matches === true
  const interactionSources = createOfficialInteractionSources(reducedMotion)
  const field = createOfficialPointerField(reducedMotion, interactionSources)
  const fish = createOfficialFishSchool(reducedMotion, interactionSources)
  const grid = createOfficialElasticGrid(reducedMotion, interactionSources)

  const applySettings = () => {
    const value = settings.get().value
    root.toggleAttribute('data-dsh-harness-official-pointer-disabled', !value.enabled)
    root.style.setProperty('--dsh-harness-official-intensity', String(value.intensity))
    field.setIntensity(value.intensity)
    field.setEnabled(value.enabled)
    fish.setEnabled(value.fishEnabled)
    grid.setEnabled(value.gridEnabled)
  }

  applySettings()
  const unsubscribe = settings.subscribe(applySettings)
  return () => {
    unsubscribe()
    field.destroy()
    grid.destroy()
    fish.destroy()
    interactionSources.destroy()
    root.style.removeProperty('--dsh-harness-official-intensity')
    root.removeAttribute('data-dsh-harness-official-pointer-disabled')
```

</details>

**依据 2 · 源码核查**：[src/client/index.js:262-270](https://github.com/JohnnyTing/dsh-official-homepage-theme/blob/5c35e0c93511a2e6006772997e2caad190ff51e7/src/client/index.js#L262-L270)

退场动作。

```text
    return () => {
      stopPointerEffects()
      pointer.destroy()
      form.destroy()
      stopBackground()
      style?.remove()
      tokens.restore()
      palette.restore()
      document.documentElement.removeAttribute('data-dsh-harness-official-theme')
```

#### 缺口

- 运行性能未测
  **影响**：回宿主主题
  **进一步探讨**：用同一页面逐项对照颜色、动态和停用状态

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

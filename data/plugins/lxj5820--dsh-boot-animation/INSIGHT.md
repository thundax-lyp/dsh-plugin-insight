# DSH Boot Animation

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6c2ef4b](https://github.com/lxj5820/dsh-boot-animation/tree/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71)

<!-- BEGIN META -->
[![GitHub ★ 378](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=378&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/lxj5820/dsh-boot-animation) [![npm 30d 8,524](https://img.shields.io/static/v1?label=npm+30d&message=8%2C524&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-boot-animation) [![最新发布 2026-11-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-boot-animation)
<!-- END META -->

> **功能**：为 DSH Web 启动和闲置界面提供分别可控的媒体覆盖。

> **亮点**：同一宿主内可分别开启两套视觉体验，见 [Q01](#research-q01)。

> **主要限制**：屏保新增进行中会话检测，但依赖页面标记，作用于显示前判断，见 [Q02](#research-q02)。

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
  - [Q01 · 怎样从 DSH 加载页切到可用界面？](#detail-section-11)
  - [Q02 · 屏保何时避免盖住工作？](#detail-section-12)
  - [Q03 · 旧动效值会怎样影响新配置？](#detail-section-13)
  - [Q04 · 如何衡量外观收益和持续影响？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：偏好个性化界面的 DSH Web 用户经常开关工作界面。

继续使用 DSH 原生加载页和系统屏保。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 提前注入 | 启动装饰与闲置媒体 | 平台和宿主标记条件 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH webServer 及 Web 客户端 | 必需 | 提前注入及启动通知 | 回原生 | 
 | Chromium 和可解码的有权使用素材 | 验证 | 媒体呈现 | 不用该素材 | 
 | 系统闲置读数 | 可选 | 增强触发 | 依赖焦点 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 加载 | 独立 profile 用自有素材 | 观察启动交接 | 
 | 浏览 | 检查闲置、正在生成与手动结束 | 观察覆盖层不干扰 | 
 | 退出 | 关闭两个开关并刷新 | 核对原生界面 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 确认宿主版本与素材许可 | 用户负责 | 时间未知 | 
 | 持续 | 媒体和状态轮询 | 用户检查渲染代价 | 耗时未知 | 
 | 退出 | 停用并回宿主设定 | 检查残留定时器、媒体和进程 | 现场未验 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 覆盖层 | 两套视觉效果可分别核对 | 显示效果和耗时未知 |

> **思考**：屏保新增进行中会话检测，但依赖页面标记，作用于显示前判断，见 [Q02](#research-q02)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：同一宿主内可分别开启两套视觉体验，见 [Q01](#research-q01)。

旧值只保留解析接受，回正常指针样式，见 [Q03](#research-q03)。

<a id="detail-section-5"></a>

### 1.4 主要限制

屏保新增进行中会话检测，但依赖页面标记，作用于显示前判断，见 [Q02](#research-q02)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察独立配置，若干扰工作或恢复不可核验回原生页，见 [Q04](#research-q04)。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认两套脚本生命周期和配置兼容路径，现场行为待验。

- 已检查：作者 README、包清单、源码路径 entry.js、src/client.js、src/screensaver.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包及 Web 覆盖行为。
- 下一步：用自有素材逐项核对进度、手动退出、独立开关与卸载。

**分析版本**

- **仓库**：[lxj5820/dsh-boot-animation](https://github.com/lxj5820/dsh-boot-animation)
- **版本号**：0.3.0（[固定提交 6c2ef4b](https://github.com/lxj5820/dsh-boot-animation/tree/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71)）
- **版本日期**：2026-11-11（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较原生界面和两开关在工作进行中、减动态及退出的观察结果，见 [Q04](#research-q04)。

用自有素材逐项核对进度、手动退出、独立开关与卸载。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 1153 | — | — | 23183 |
| .mjs | source | 6 | 2178 | 1355 | 625 | — |
| .js | source | 8 | 11645 | 5911 | 5192 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/lxj5820/dsh-boot-animation/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=3&color=737b86&logo=github)](https://github.com/lxj5820/dsh-boot-animation/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/lxj5820/dsh-boot-animation/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：用户能否分别调整启动与闲置视觉，并在需要时可靠交还界面？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 怎样从 DSH 加载页切到可用界面？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

宿主在页面装配前注入配置、渲染器及屏保，启动总开关只约束启动脚本。客户端先通知自身就绪，再装可选设置。启动覆盖消失代表插件交还界面，不保证其他工具已可用。

#### 证据与依据

**依据 1 · 源码核查**：[entry.js:1595-1629](https://github.com/lxj5820/dsh-boot-animation/blob/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71/entry.js#L1595-L1629)

宿主提前装配。

<details>
<summary>查看原文（35行）</summary>

```text
  ctx.on('webserver/index-inject', (table) => {
    trace('index-inject: listener fired')
    let settings
    try {
      settings = currentSettings()
    } catch (error) {
      trace(`index-inject: currentSettings THREW — ${error && error.message}`)
      throw error
    }
    trace(`index-inject: boot animation enabled = ${settings.enabled}`)
    trace(`index-inject: screensaver enabled = ${settings.screensaverEnabled}`)

    // `enabled` governs the BOOT ANIMATION ONLY, and this row set is built so that
    // switching it off cannot take the screensaver down with it.
    //
    // It used to `return` here, before any row was pushed, so a user who switched the
    // boot animation off also lost the screensaver's injected script: the card kept
    // showing its screensaver section, still let them tick 启用屏保, and still reported
    // 已开启, while nothing on the page had ever installed the layer. The two modules
    // have separate lifetimes and separate switches (see AGENTS.md, "Two modules, two
    // lifetimes"), so they are gated separately now: the config row, the renderers row
    // and the screensaver row are pushed UNCONDITIONALLY, and only the boot screen's
    // own row is behind `enabled`. The CFG row carries both sets of fields, so pushing
    // it while the boot animation is off has no side effect — the script that would
    // read the boot fields is the one that is not injected.
    //
    // The ORDER is load-bearing and unchanged: CFG first because it is plain data,
    // renderers second because both scripts build their media through the factory, and
    // the screensaver third because it depends on the two rows above it. Dropping or
    // reordering a row here is the silent-failure shape this file keeps warning about:
    // a script that never runs looks exactly like a feature the user never asked for.

    // Four rows, in this order. The renderers come BEFORE the two screens because the
    // screens build their media through them and would otherwise have to wait for a
    // separate load; the config comes before all three because it is plain data.
```

</details>

**依据 2 · 源码核查**：[src/client.js:2221-2248](https://github.com/lxj5820/dsh-boot-animation/blob/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71/src/client.js#L2221-L2248)

客户端就绪和可选设置。

<details>
<summary>查看原文（28行）</summary>

```text
exports.apply = function apply(ctx) {
  // 1. Priority one, and it must not be able to fail for any other reason.
  try {
    const overlay = globalThis[OVERLAY]
    // A missing overlay means the Host half contributed nothing (for example a
    // static deployment whose boot payload carries no injection), in which case
    // the kernel boot page is the only screen and there is nothing to hand over.
    if (overlay !== undefined && typeof overlay.clientReady === 'function') {
      overlay.clientReady()
    }
  } catch (error) {
    // Never break the client roster over a decorative overlay.
    console.warn('boot-animation: client half failed', error)
  }

  // 2. Optional, and reached with the dynamic `ctx.inject` rather than `ctx.get`
  //    or a declared `inject`; see the module header for both reasons.
  try {
    let React = null
    try {
      React = require('react')
    } catch (error) {
      React = null
    }
    if (React === null || typeof React.createElement !== 'function') return
    if (ctx === undefined || ctx === null || typeof ctx.inject !== 'function') return

    ctx.inject(['slots', 'locale', 'configForms'], (owner) => {
```

</details>

#### 缺口

- 未测试浏览器的加载和素材失败
  **影响**：保留宿主原生页
  **进一步探讨**：对照一次普通开机及人工退出

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 屏保何时避免盖住工作？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

显示条件先排除禁用、已主动屏退、启动层、持续隐藏页和当前正在生成的会话，再按系统闲置或失焦判断。会话判断依赖宿主 DOM，变化后可能失去识别。主动预览不同于正常出现，已显示层的退让条件也不同。

#### 证据与依据

**依据 1 · 源码核查**：[src/screensaver.js:509-561](https://github.com/lxj5820/dsh-boot-animation/blob/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71/src/screensaver.js#L509-L561)

显示前的状态判断。

<details>
<summary>查看原文（53行）</summary>

```text
function chatTurnRunning() {
  try {
    return document.querySelector('[data-chat-running]:not([data-holding])') !== null
  } catch {
    return false
  }
}

/** Whether either idle condition has been met. */
function shouldShow() {
  // THE LIVE `screensaverEnabled`, not the install-time snapshot. The layer is installed
  // unconditionally now (see `installScreensaver` for why), so this line is the ONLY thing that
  // decides whether it appears — and it is asked on every tick, which is what makes the switch
  // take effect the moment it is saved instead of after a reload the desktop shell cannot offer.
  if (!saverEnabled()) return false
  // A dismissal holds until the machine is seen to be in use again. Without this the
  // layer reappears about two seconds after the user dismisses it — on the reading the
  // poll was already holding, which still said "idle" — and getting rid of it takes a
  // second click. See `dismissedUntilActive`.
  if (dismissedUntilActive) return false
  // The boot overlay owns the screen until it hands over. A screensaver that covered
  // it would be the boot animation's own failure mode reproduced by a different
  // feature: the user would never see the animation they configured, and the hand-off
  // would happen underneath a layer they did not ask for. The overlay removes itself
  // when it is done, so this clears by itself a few seconds later.
  if (globalThis.__DSH_BOOT_ANIM__ !== undefined && globalThis.__DSH_BOOT_ANIM__.el?.parentNode) {
    return false
  }
  // A window nobody can see should not be covered. This is the half of "is anybody
  // looking" that the page CAN answer — but only once the answer has PERSISTED, because
  // in the Electron shell `visibilityState` flickers while the window is plainly on
  // screen. Believing each flip showed and hid the layer in turn, and the screen strobed.
  //
  // The other half is not answerable and is NOT attempted: a window merely COVERED by
  // another window still reports 'visible', because that is an operating-system fact the
  // renderer cannot see.
  if (hiddenFor() >= HIDDEN_GRACE_MS) return false
  // A Turn that is still running holds the screen for the user: the page is showing work in
  // progress and will show the answer at the end. Both idle halves below would otherwise cover
  // exactly that moment — the OS counter sees "nobody touched the keyboard" while the user
  // reads, and the focus flag sees "another window is foreground" while the Turn keeps
  // generating. Neither reading is the absence this feature is for.
  if (chatTurnRunning()) return false
  // The OS half. Only a reading counts: 'starting' means the probe has not answered
  // yet, and 'unavailable' means it never will, so neither may be read as "idle".
  //
  // The threshold is resolved live, per check, for the same reason as the switch above: 闲置时长
  // is one of the fields the card promises is already in effect.
  if (idleStatus === 'ok' && lastIdleMs !== null && lastIdleMs >= idleThresholdMs()) return true
  // The focus half. Always available, and the only half on a platform without an OS
  // idle counter.
  if (blurredFor() >= idleThresholdMs()) return true
  return false
```

</details>

**依据 2 · 源码核查**：[src/screensaver.js:2139-2168](https://github.com/lxj5820/dsh-boot-animation/blob/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71/src/screensaver.js#L2139-L2168)

已显示时的退让与预览。

<details>
<summary>查看原文（30行）</summary>

```text
function tick() {
  if (disposed) return
  pollSystemIdle()
  if (shouldShow()) {
    if (!visible) show()
    return
  }
  // The layer is up and the idle reading has dropped. That does NOT mean "dismiss it".
  //
  // The rule this feature is built on is that MOVEMENT IS NOT DISMISSAL: the user asked
  // for a screensaver that survives a nudged mouse, so that reading a long page does not
  // clear the screen. The idle counter drops to zero the moment the mouse moves, so
  // treating "no longer idle" as a dismissal silently deleted that rule — and it did it
  // WITHOUT the break effect, because this path passes `false`. The visible symptom was
  // exactly that: the screensaver vanished on a mouse move, with no tear, which reads as
  // "the effect is broken" rather than as "the dismissal rule was inverted".
  //
  // So a shown layer stays up until something actually dismisses it: a click, a key, or
  // the window having been hidden for long enough to believe. The last of those is
  // decided here rather than on the event, because acting on the event is what made the
  // screen strobe.
  if (!visible) return
  // A PREVIEW is not subject to the automatic stand-downs, and this is the bug the user
  // reported as "the preview dismisses itself". The poll runs every couple of seconds, so a
  // preview raised while the boot overlay was still finishing would be taken down by this
  // very line — before the user had seen anything, and with no effect. A preview is a
  // deliberate, momentary act by somebody who is demonstrably present: it ends when THEY end
  // it, with a click or a key.
  if (previewing) return
  if (shouldYieldToOverlay() || hiddenFor() >= HIDDEN_GRACE_MS) hide(false)
```

</details>

#### 缺口

- 环境及标记兼容未知
  **影响**：不把页面效果当系统锁屏
  **进一步探讨**：用无敏对话且任务仍进行时对照出现逻辑

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 旧动效值会怎样影响新配置？

**研究主题**：依赖、兼容与流程、工程质量与复用

#### 完整回答

旧 lens 留在 schema 允许读取，支持的效果数组已移除它；实际读取回到默认。不同版本宿主和媒体格式仍需独立核验；系统闲置探测属可选增强。

#### 证据与依据

**依据 1 · 源码核查**：[entry.js:330-350](https://github.com/lxj5820/dsh-boot-animation/blob/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71/entry.js#L330-L350)

实际效果枚举。

<details>
<summary>查看原文（21行）</summary>

```text
 * src/screensaver.js. This list is the single place a new effect has to be registered — the
 * schema, the validated reader and the card all read it.
 */
const BREAK_STYLES = ['random', 'particles', 'fall', 'glitch']

/**
 * The accepted `screensaverPointerEffect` values.
 *
 * `none` first: it is the default, and the card shows them in this order. `random` picks per
 * appearance. The other two name implementations in src/screensaver.js, and this list is the one
 * place a new one has to be registered.
 *
 * `lens` (菱形涟漪) is GONE, by request, and it was REMOVED rather than hidden. It was the one
 * effect that never came out right — it displaced a disc of the picture and measured as a large,
 * evenly-lit smear over real artwork. Keeping the implementation behind a removed picker is exactly
 * what let a stale profile value keep drawing it while the card offered no way to turn it off.
 */
const POINTER_EFFECTS = ['none', 'random', 'ripples', 'attract']

/**
 * Whether the resolved schemastery can mark a Config field live-editable.
```

</details>

**依据 2 · 源码核查**：[entry.js:440-474](https://github.com/lxj5820/dsh-boot-animation/blob/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71/entry.js#L440-L474)

配置兼容。

<details>
<summary>查看原文（35行）</summary>

```text
  screensaverBreakEffect: live(z.boolean().default(DEFAULT_SETTINGS.screensaverBreakEffect)),
  // Which exit effect plays. An enum, not a string, so an unknown value is rejected by the
  // schema rather than reaching the screensaver and silently disabling the exit.
  screensaverBreakStyle: live(z.union([
    z.const('random').description('随机'),
    z.const('particles').description('粒子消散'),
    z.const('fall').description('重力下坠'),
    z.const('glitch').description('Glitch 宽带位移'),
  ]).default(DEFAULT_SETTINGS.screensaverBreakStyle)),
  // Whether the screensaver shows the "click or press any key" line.
  //
  // It exists because movement does NOT dismiss the layer, which looks like a freeze unless
  // something says otherwise — so it defaults ON. Turning it off is a deliberate choice by
  // somebody who knows the gesture, and the click still works exactly the same.
  screensaverHint: live(z.boolean().default(DEFAULT_SETTINGS.screensaverHint)),
  // Which pointer-reactive decoration follows the mouse while the screensaver is up. An enum for
  // the same reason as the exit style: an unknown value must be rejected here rather than reaching
  // the screensaver and silently drawing nothing.
  screensaverPointerEffect: live(z.union([
    z.const('none').description('不显示'),
    z.const('random').description('随机'),
    z.const('ripples').description('水波涟漪'),
    z.const('attract').description('星屑吸附'),
    // 菱形涟漪 is RETIRED, but the name stays in the schema on purpose. schemastery's
    // `.default()` only covers `undefined`: a stored `lens` that is missing from this union makes
    // `union()` THROW, and the throw rejects that profile's whole config document instead of
    // falling back. `lens` is absent from POINTER_EFFECTS below, so `readField` normalises it to
    // `none` and nothing ever draws it — the schema only has to keep ACCEPTING the old value.
    z.const('lens').description('菱形涟漪（已停用，仅为旧 profile 保留解析兼容）'),
  ]).default(DEFAULT_SETTINGS.screensaverPointerEffect)),
  disabledScreensaver: live(z.array(z.string()).default([])),
  // Whether the screensaver's media may make a sound. OFF by default: this layer covers the
  // screen while nobody is looking, so a soundtrack would play to an empty room.
  screensaverSound: live(z.boolean().default(DEFAULT_SETTINGS.screensaverSound)),
  // How loud the screensaver plays, 0..1. Bounded at the top rather than allowing 1.5: the
```

</details>

**依据 3 · 源码核查**：[entry.js:1035-1068](https://github.com/lxj5820/dsh-boot-animation/blob/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71/entry.js#L1035-L1068)

读取和退路。

<details>
<summary>查看原文（34行）</summary>

```text
          ? screensaverIdleMs
          : DEFAULT_SETTINGS.screensaverIdleMs,
        screensaverBreakEffect: typeof screensaverBreakEffect === 'boolean'
          ? screensaverBreakEffect
          : DEFAULT_SETTINGS.screensaverBreakEffect,
        // Validated against the four known names. An unknown value falls back to `random`
        // rather than reaching the screensaver, where it would have to be handled anyway.
        screensaverBreakStyle: BREAK_STYLES.includes(screensaverBreakStyle)
          ? screensaverBreakStyle
          : DEFAULT_SETTINGS.screensaverBreakStyle,
        screensaverHint: typeof screensaverHint === 'boolean'
          ? screensaverHint
          : DEFAULT_SETTINGS.screensaverHint,
        screensaverPointerEffect: POINTER_EFFECTS.includes(screensaverPointerEffect)
          ? screensaverPointerEffect
          : DEFAULT_SETTINGS.screensaverPointerEffect,
        screensaverSound: typeof screensaverSound === 'boolean'
          ? screensaverSound
          : DEFAULT_SETTINGS.screensaverSound,
        // Clamped rather than merely type-checked: a stored value outside 0..1 would be clamped
        // by the element anyway, and passing it through would make the slider disagree with what
        // is actually heard.
        screensaverVolume: typeof screensaverVolume === 'number' && isFinite(screensaverVolume)
          ? Math.min(1, Math.max(0, screensaverVolume))
          : DEFAULT_SETTINGS.screensaverVolume,
        // Clamped like the volume: a stored value outside the schema's range would be rejected by
        // the element's own timer or, worse, fire every frame.
        screensaverRotateMs: typeof screensaverRotateMs === 'number' && isFinite(screensaverRotateMs)
          ? Math.min(600000, Math.max(0, Math.round(screensaverRotateMs)))
          : DEFAULT_SETTINGS.screensaverRotateMs,
        disabledScreensaver: Array.isArray(disabledScreensaver) ? disabledScreensaver : [],
      }
    } catch (error) {
      ctx.logger?.warn?.('boot-animation: settings unreadable, using defaults', error)
```

</details>

**依据 4 · 源码核查**：[entry.js:1405-1416](https://github.com/lxj5820/dsh-boot-animation/blob/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71/entry.js#L1405-L1416)

宿主探测生命周期。

<details>
<summary>查看原文（12行）</summary>

```text
  ctx.effect(() => {
    const probe = createIdleProbe({ logger: ctx.logger })
    // The child is a resource: it is killed when this fiber unloads rather than left
    // to outlive the plugin.
    ctx.effect(() => () => probe.dispose(), 'boot-animation: idle probe')

    ctx.effect(() => server.register({
      kind: 'exact',
      // Named `system-idle.json` rather than `idle.json` on purpose: this package
      // once had an `idle.json` that was the retired idle POOL's manifest, and a
      // route that reuses that name would be read as the pool by anyone who
      // remembers it. This is a different thing — the OS idle counter — so it gets a
```

</details>

#### 缺口

- 旧配置及现场解码未知
  **影响**：原生设置可回退
  **进一步探讨**：用已有无敏配置检查迁移后外观

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何衡量外观收益和持续影响？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先只配置启动，再独立看屏保打开时的会话与退出。关闭屏保仍有安装时状态报告。插件清理函数覆盖定时器、监听、媒体及颜色；宿主是否执行清理需要实测。结果异常就关闭开关并刷新，必要时停用本层配置。

#### 证据与依据

**依据 1 · 源码核查**：[entry.js:1607-1629](https://github.com/lxj5820/dsh-boot-animation/blob/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71/entry.js#L1607-L1629)

两套开关条件。

<details>
<summary>查看原文（23行）</summary>

```text
    // `enabled` governs the BOOT ANIMATION ONLY, and this row set is built so that
    // switching it off cannot take the screensaver down with it.
    //
    // It used to `return` here, before any row was pushed, so a user who switched the
    // boot animation off also lost the screensaver's injected script: the card kept
    // showing its screensaver section, still let them tick 启用屏保, and still reported
    // 已开启, while nothing on the page had ever installed the layer. The two modules
    // have separate lifetimes and separate switches (see AGENTS.md, "Two modules, two
    // lifetimes"), so they are gated separately now: the config row, the renderers row
    // and the screensaver row are pushed UNCONDITIONALLY, and only the boot screen's
    // own row is behind `enabled`. The CFG row carries both sets of fields, so pushing
    // it while the boot animation is off has no side effect — the script that would
    // read the boot fields is the one that is not injected.
    //
    // The ORDER is load-bearing and unchanged: CFG first because it is plain data,
    // renderers second because both scripts build their media through the factory, and
    // the screensaver third because it depends on the two rows above it. Dropping or
    // reordering a row here is the silent-failure shape this file keeps warning about:
    // a script that never runs looks exactly like a feature the user never asked for.

    // Four rows, in this order. The renderers come BEFORE the two screens because the
    // screens build their media through them and would otherwise have to wait for a
    // separate load; the config comes before all three because it is plain data.
```

</details>

**依据 2 · 源码核查**：[src/screensaver.js:2449-2491](https://github.com/lxj5820/dsh-boot-animation/blob/6c2ef4b1d5ca4b791323d247fea5b7f6e272cc71/src/screensaver.js#L2449-L2491)

状态报告及清理。

<details>
<summary>查看原文（43行）</summary>

```text
  timer = setInterval(tick, CHECK_MS)
  tick()

  // The state report runs UNCONDITIONALLY, and that is the point of it.
  //
  // The desktop app has no console and no address bar, so the `?dshbootdiag=1` gate below
  // is unreachable for the person who actually has the problem. Reporting to the Host
  // instead means the answer can be read from outside, with nothing asked of the user.
  // It runs even when the screensaver is switched off, because "switched off" is one of
  // the states worth being able to see.
  //
  // Its disposer is KEPT and spliced into the one below: the handle used to be dropped, so an
  // unload left this interval POSTing the state of a layer that no longer existed.
  const stopReporting = startStateReporting()

  // `?dshbootdiag=1` additionally turns on an on-screen readout, in the same spirit as
  // the boot screen's. Kept for the case where somebody IS at a browser with a console:
  // the hint line is what a screenshot of a working screensaver shows, and the console
  // line survives the layer being hidden.
  if (globalThis.location?.search?.indexOf('dshbootdiag=1') >= 0) {
    startSaverDiagnostics()
  }

  return () => {
    disposed = true
    if (timer !== null) clearInterval(timer)
    timer = null
    // Every timer this module owns is cleared here, so "the plugin is unloaded" means no
    // interval survives it — the tick, the rotation (via `releaseMedia`'s path and the
    // explicit stop below) and the state report.
    stopReporting()
    stopRotation()
    for (const off of listeners.splice(0, listeners.length)) off()
    releaseMedia()
    // The caption colours must be put back even on unload: left overridden, the window's
    // buttons would keep the screensaver's colour after the plugin is gone, which reads as
    // the window itself being broken.
    setCaptionHidden(false)
    if (pieces.style?.parentNode) pieces.style.remove()
    if (root?.parentNode) root.remove()
    root = null
    pieces = []
    visible = false
```

</details>

#### 缺口

- 设备成本、卸载和媒体许可需核对
  **影响**：原生页及系统功能
  **进一步探讨**：记录接入、闲置显现、资源和退场

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

# dsh-boot-suite

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[83645b8](https://github.com/LeeRolling/dsh-boot-suite/tree/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd)

<!-- BEGIN META -->
[![GitHub ★ 200](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=200&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LeeRolling/dsh-boot-suite) [![npm 30d 44,085](https://img.shields.io/static/v1?label=npm+30d&message=44%2C085&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-boot-suite) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-boot-suite)
<!-- END META -->

> **功能**：为 DSH 提供可配置的启动动画、声音、转场和聊天背景，支持导入图片及视频。

> **亮点**：[Q01](#research-q01) 证实一包集成首屏和背景，两个配置仍独立。[Q02](#research-q02) 的主题重判和收尾条件使外观设置具备可退出的工程基础。

> **主要限制**：[Q03](#research-q03) 显示两类管理入口对连接权限缺失的处理不同，Windows 更新回执亦不代表新版本已应用。常用环境采用前须分别核对。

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
  - [Q01 · 外观定制怎样介入首屏并把聊天操作权交还用户？](#detail-section-11)
  - [Q02 · 主题背景和第三方启动模板分别受到什么限制？](#detail-section-12)
  - [Q03 · 宿主权限缺失和更新失败时哪些边界仍成立？](#detail-section-13)
  - [Q04 · 个人试用应承担哪些成本，怎样验证可退出方案？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有本机 DSH 的个人用户想让冷启动和聊天背景各自可配置，[Q01](#research-q01) 的成功判据是跳过后仍可使用聊天。

原生主题可调整进入界面后的视觉，单独开屏脚本或手改 CSS 则要分别维护。插件形成可配置的两段体验但增加宿主钩子和媒体运行负担。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 首屏动画 | 定制进入聊天前的播放 | 依赖宿主注入，跳过后应恢复输入 |
| 聊天背景 | 选图、视频或主题样式 | 宿主 DOM 和主题决定对比度 |
| 设置面板 | 调整与退出外观 | 需要浏览器设置插槽 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主 Web 服务与连接服务 | 宿主半侧必需 | 注册首屏和壁纸 | 管理权限表现须重核 |
| Web 设置插槽和 DOM | 界面能力所需 | 挂载设置页与壁纸 | 插槽无入口或客户端自举停止 |
| Windows PowerShell | 仅 Windows 更新 | 启动替换脚本 | 更新链不能关联首屏播放成功 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户建隔离配置并选择自制素材 | 保留原主题与配置 |
| 加载 | 宿主挂载首屏与背景 | 首屏能交回输入与滚动 |
| 检查 | 用户切换主题并清除背景 | 恢复原对比度；异常时撤下插件 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本机媒体载入，现金成本未知 | 隔离配置和素材兼容核对 | 启动延时无实测 |
| 持续 | 静态图和循环视频资源开销不同 | 随主题和宿主升级复核 | 视频帧负担无实测 |
| 失败恢复 | 配置和素材备份空间未知 | 关闭外观、还原设定并重核权限 | 安装器副作用或回滚耗时未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 首屏复位 | 存在停止音频与恢复滚动逻辑 | 不同宿主黑屏恢复情况 |
| 背景与对比度 | 主题和素材状态驱动背景与校正 | 长期文字可读性及实际开销 |
| 外观采用 | 同一载具组合两个设置入口 | 真实用户节时与愿意持续使用的比例 |

> **思考**：[Q03](#research-q03) 显示两类管理入口对连接权限缺失的处理不同，Windows 更新回执亦不代表新版本已应用。常用环境采用前须分别核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 证实一包集成首屏和背景，两个配置仍独立。[Q02](#research-q02) 的主题重判和收尾条件使外观设置具备可退出的工程基础。

分开配置降低迁移耦合，宿主合并入口隔离壁纸同步失败；[Q01](#research-q01) 的首屏清理明确了多个副作用的释放点，[Q03](#research-q03) 的认证差异需要统一策略。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 显示两类管理入口对连接权限缺失的处理不同，Windows 更新回执亦不代表新版本已应用。常用环境采用前须分别核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

在隔离 profile 中先只试自制素材和默认主题恢复，[Q04](#research-q04) 所列输入、滚动与设定复位都通过后再考虑保留。壁纸服务或更新行为仍不明时可直接恢复原生主题。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

同一固定源码的机制复核。真实宿主、Windows 更新和可读性未知，未来方案未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/client.js、lib/host-startup.js、lib/host-wallpaper.js、lib/index.js、lib/splash.js、package.json、tools/update-apply.ps1 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：本轮核查固定版本根包的挂载、首屏收尾、壁纸客户端、连接决策和更新链。该版本等于最后一次完成研究所用提交，目录候选缺席仍按覆盖未知处理。
- 下一步：已检查源码与固定材料。未执行目标代码。需分别核对桌面首屏、壁纸管理授权和 Windows 更新三个结果。

**分析版本**

- **仓库**：[LeeRolling/dsh-boot-suite](https://github.com/LeeRolling/dsh-boot-suite)
- **版本号**：2.16.13（[固定提交 83645b8](https://github.com/LeeRolling/dsh-boot-suite/tree/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd)）
- **版本日期**：2026-11-13（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出以轻量默认外观和可观测退路换取更短冷启动。通过同机交替比较，若出现输入还原失败或持续维护负担，则推翻。

已检查源码与固定材料。未执行目标代码。需分别核对桌面首屏、壁纸管理授权和 Windows 更新三个结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 104 | 12028 | — | — | 183071 |
| .tsx | source | 19 | 1404 | 1242 | 86 | — |
| .ts | source | 4 | 216 | 165 | 17 | — |
| .mjs | source | 11 | 1590 | 1277 | 200 | — |
| .js | source | 18 | 13937 | 11933 | 1644 | — |
| .mjs | test | 16 | 5528 | 4771 | 446 | — |

</details>

**活跃度**

[![Issue 未关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/LeeRolling/dsh-boot-suite/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/LeeRolling/dsh-boot-suite/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/LeeRolling/dsh-boot-suite/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定版 Boot Suite 能否为个人 DSH 提供可跳过的启动体验与可读聊天背景，现有宿主和更新边界如何影响采用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 外观定制怎样介入首屏并把聊天操作权交还用户？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

这套插件适合想在冷启动看定制动画、进入对话后长期保留背景的个人用户。原生主题主要改变已加载页面的外观；同一包把首屏注入和持久背景接到两个独立配置入口。宿主先给壁纸半侧机会，捕获其同步装配错误后继续启动侧，再通过 Web 服务插入首屏运行时。首屏结束函数失效旧定时任务、停止音频、释放资源并恢复文档滚动，保持可继续输入的设计目标。常规收尾路径和异常注入失败要分别确认，不能将壁纸异常隔离推广到所有首屏错误。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:11-26](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/index.js#L11-L26)

宿主声明 Web 服务和连接服务；壁纸出错时记录并继续装配首屏。

<details>
<summary>查看原文（16行）</summary>

```text
import * as startup from './host-startup.js'
import wallpaperPlugin from './host-wallpaper.js'

const name = 'dsh-boot-suite'
const inject = ['webServer', 'connection']

function apply(ctx) {
  /* 壁纸半侧"绝不抛异常"：壁纸坏了只能是没有壁纸，绝不能影响 DSH 启动。 */
  try {
    wallpaperPlugin.apply(ctx)
  } catch (err) {
    try {
      ctx.logger?.warn?.('[dsh-boot-suite] 聊天壁纸半侧启动失败，已跳过：' + String((err && err.message) || err))
    } catch (e2) { /* 日志失败不影响加载 */ }
  }
  startup.apply(ctx)
```

</details>

**依据 2 · 源码核查**：[lib/host-startup.js:1269-1287](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/host-startup.js#L1269-L1287)

优先在注入到 webServer 的上下文订阅，只有宿主不提供该能力时回退。

<details>
<summary>查看原文（19行）</summary>

```text
     ctx.inject(['webServer'], webCtx => webCtx.on(...))。只有宿主根本不提供 inject
     时才回退 ctx.on；不能在 inject 回调尚未执行时同步订阅 ctx.on，否则同一事件
     会被两个监听器处理，生成两个互相覆盖的启动根节点。 */
  let rowsSubscribed = false
  if (typeof ctx.inject === 'function') {
    try {
      ctx.inject(['webServer'], (webCtx) => {
        if (!webCtx || typeof webCtx.on !== 'function') { diag('webCtx 没有 on'); return }
        const off = webCtx.on('webserver/index-inject', contributeRows)
        rowsSubscribed = true
        diag('rows 订阅成功')
        if (typeof off === 'function') disposers.push(off)
      })
    } catch (err) { diag('ctx.inject 订阅失败: ' + String((err && err.message) || err)) }
  } else {
    if (typeof ctx.on === 'function') {
      try {
        const off = ctx.on('webserver/index-inject', contributeRows)
        rowsSubscribed = true
```

</details>

**依据 3 · 源码核查**：[lib/splash.js:3938-3968](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/splash.js#L3938-L3968)

结束时释放媒体和计时器，清除页面滚动锁。

<details>
<summary>查看原文（31行）</summary>

```text
  function finish() {
    bgm.stop()
    if (iframeCleanup) { try { var cleanIframe = iframeCleanup; iframeCleanup = null; cleanIframe() } catch (eIframe) { /* noop */ } }
    if (finished) return
    diagRun('finish videos=' + videoCount())
    finished = true
    invalidateRun()   /* 取消体系：本次播放的延时任务全部作废 */
    /* v2.12.0：转场覆盖层兜底清理。transOut 的「揭开」阶段要保留覆盖层，
       此时 transPreserve=true，由 transPlayReveal 负责移除。 */
    if (!transPreserve) { try { transCleanup() } catch (eTrans) { /* 忽略 */ } }
    audio.bedStop()   /* 本地补丁：通道常开，到这里才关 */
    releaseAll()
    stopHex()
    voice.stop()
    if (clockTimer) { clearInterval(clockTimer); clockTimer = null }
    try {
      if (C.mode === 'session') window.sessionStorage.setItem('dsh-startup-screen:shown', '1')
      if (C.mode === 'daily') {
        window.localStorage.setItem('dsh-startup-screen:day', new Date().toISOString().slice(0, 10))
      }
    } catch (err) { /* 隐私模式下不可写，忽略 */ }
    /* 解锁：Host 注入的关键样式用 html.dsu-lock 锁滚动，这里必须一并摘掉，
       否则揭幕后主界面会永远滚不动。 */
    /* 标题栏还回去：移除探针样式会让 DSH 重新测量一次，恢复它自己的颜色 */
    try {
      var capStyle = document.getElementById('dsh-startup-caption')
      if (capStyle && capStyle.parentNode) capStyle.parentNode.removeChild(capStyle)
    } catch (e3) { /* noop */ }
    document.documentElement.classList.remove('dsu-lock')
    document.documentElement.style.overflow = ''
    if (document.body) document.body.style.overflow = ''
```

</details>

#### 缺口

- 目标桌面宿主的首屏注入顺序及失败恢复结果未知
  **影响**：无法承诺用户一定能退出异常首屏
  **进一步探讨**：在隔离 profile 对默认模板、跳过和素材缺失分别观察输入恢复

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 主题背景和第三方启动模板分别受到什么限制？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

壁纸浏览器侧先判断主题，再挂载底图与横幅；有图像或视频时才开始对比度校正，未取得可用媒体则停止校正。设置入口经宿主的 slots 注册，浏览器部分依赖 DOM；没有相应槽位时设置入口跳过，不能因包可安装就假定全套设置可用。首屏按模板信任状态选择 iframe 权限。用户模板的 sandbox 只含 allow-scripts，不配置 allow-same-origin，能力会话无法取得时也保留该限制。运行时先核对消息来自当前 iframe；沙盒模板只能用完成或跳过事件触发收尾，受信内置模板才进入音乐和配音事件分支。主题变量变化、浏览器媒体限制和用户素材质量依然能改变可读性，实际浅色、深色和动态视频帧应分别检查。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:2949-2974](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/client.js#L2949-L2974)

按主题切换 CSS 类后挂载底图及横幅，素材有效时开启对比度校正。

<details>
<summary>查看原文（26行）</summary>

```text
    function setThemeClass(dark) {
      var next = dark ? 'dsh-cw-dark' : 'dsh-cw-light'
      if (themeClass === next) return
      document.documentElement.classList.remove('dsh-cw-dark', 'dsh-cw-light')
      document.documentElement.classList.add(next)
      themeClass = next
    }

    function applyNow(cfg) {
      current = cfg
      var dark = looksDark()
      setThemeClass(dark)
      /* v2.13.17：黑白（原版素材）模式 → 关掉主题色纱，保留原画面 */
      try { document.documentElement.classList.toggle('dsh-cw-mono', cfg.colorMode === 'mono') } catch (e) { /* 忽略 */ }
      log('套用壁纸', { image: cfg.__image, theme: dark ? 'dark' : 'light' })
      injectCss(cfg)
      mountBg(cfg)            /* 最底：聊天底图（用户自己定的那张，可选）*/
      mountBanner(cfg)        /* 其上：铺满窗口的大字（可选）*/
      /* v2.13.5：先按主题给个初值避免闪一下，再按壁纸实际亮度校正 */
      if (cfg.__imageOk || cfg.__videoOk) {
        setBgClass(dark ? 'dark' : 'light')
        setTxtMode(dark ? 'dark' : 'light')
        startContrast()
      } else {
        stopContrast()
      }
```

</details>

**依据 2 · 源码核查**：[lib/splash.js:1999-2018](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/splash.js#L1999-L2018)

模板的信任分类决定 sandbox，能力握手失败仍强制启用 allow-scripts 沙盒。

<details>
<summary>查看原文（20行）</summary>

```text
    return sessionP.then(function (ts) {
      var sandboxed = false
      var frameSrc = ''
      if (ts && ts.ok === true && ts.token) {
        sandboxed = ts.untrusted === true
        frameSrc = '/dsh-startup/template-frame/' + encodeURIComponent(ts.token) + '/' + entry + (C.bigfishForceEgg ? '?egg=1' : '')
      } else {
        /* F-04：能力会话失败时绝不能再退回“同源且无 sandbox”的旧地址——
           那会让用户模板拿到 DSH 同源权限。回退也强制 sandbox，宁可动画能力受限也不放行同源。 */
        diagRun('frame-session failed; fallback template-file (sandboxed)')
        sandboxed = true
        frameSrc = '/dsh-startup/template-file/' + encodeURIComponent(tpl.id) + '/' + entry + (C.bigfishForceEgg ? '?egg=1' : '')
      }
      var wrap = document.createElement('div')
      wrap.setAttribute('data-dsh-iframe-template', tpl.id)
      wrap.style.cssText = 'position:fixed;inset:0;z-index:2147483647;background:#000;overflow:hidden'
      var frame = document.createElement('iframe')
      frame.setAttribute('allow', 'autoplay; fullscreen')
      frame.setAttribute('allowfullscreen', 'true')
      if (sandboxed) frame.setAttribute('sandbox', 'allow-scripts')
```

</details>

**依据 3 · 源码核查**：[lib/splash.js:2027-2037](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/splash.js#L2027-L2037)

消息源需为当前 iframe；沙盒只接受结束和跳过，内置模板可发音频事件。

<details>
<summary>查看原文（11行）</summary>

```text
      function finishOnce() { if (settle) { var fn2 = settle; settle = null; fn2() } }
      function onMessage(e) {
        /* F-03：只接受来自本 iframe 的消息（sandbox 时 origin 为 "null"，只能靠 source 校验） */
        if (!e || e.source !== frame.contentWindow) return
        var d = e.data
        if (d && typeof d === 'object' && (d.type === 'dsh-startup-done' || d.type === 'dsh-startup-skip')) finishOnce()
        /* 第三方 sandbox 模板只允许结束/跳过，不允许控 BGM/配音（内置受信模板才可） */
        if (sandboxed) return
        if (d && typeof d === 'object' && d.type === 'dsh-startup-voice') bgm.duck(d.on === true)
        if (d && typeof d === 'object' && d.type === 'dsh-startup-bgm') { if (d.on === false) bgm.cut(); else bgm.restart() }
      }
```

</details>

**依据 4 · 源码核查**：[lib/client.js:3081-3107](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/client.js#L3081-L3107)

设置入口依赖 slots，壁纸启动还设 DOM 就绪兜底。

<details>
<summary>查看原文（27行）</summary>

```text
    function apply(ctx) {
      /* 设置页入口：与「启动动画」并列的「聊天背景」（order 27）。 */
      try {
        if (ctx && ctx.slots && typeof ctx.slots.inject === 'function') {
          ctx.slots.inject('settings.section', function () {
            return ctx.slots.register(
              { name: 'settings.section', id: 'chat-wallpaper', order: 27, label: '聊天背景' },
              function () { return cwH(WallpaperPanel, {}) }
            )
          })
          wdiag('settings.section 已注册（聊天背景）')
        } else {
          wdiag('没有 ctx.slots，设置页入口跳过')
        }
      } catch (e) { wdiag('设置节注册失败: ' + String((e && e.message) || e)) }

      if (typeof document === 'undefined') { wdiag('没有 document，放弃自举'); return }
      wdiag('apply: readyState=' + document.readyState)
      if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', boot, { once: true })
        /* 保险：DOMContentLoaded 万一在 apply 之前就烧掉了（客户端模块晚于它加载），
           监听器永远不触发，壁纸就整块死掉。2 秒后自己补一次。 */
        setTimeout(function () {
          try { if (!booted) { wdiag('DOMContentLoaded 没等到，强制自举'); boot() } } catch (e) { /* noop */ }
        }, 2000)
      } else {
        boot()
```

</details>

#### 缺口

- 宿主不同主题的 CSS 优先级和实际视频帧对比未测
  **影响**：代码中的主题判断不等于聊天字号或语音控制可用
  **进一步探讨**：用同一测试对话在浅色、深色、纯色底图和短视频逐项检查

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 宿主权限缺失和更新失败时哪些边界仍成立？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

启动管理和壁纸管理的权限失败策略存在差异。前者在连接服务缺失或错误时进入默认拒绝，静态客户端素材由单独分支登记；后者在连接服务未给出有效决定时会继续正常处理。宿主是否在更外层拒绝请求需要由部署者单独确认，不应把壁纸插件当作独立访问围栏。Windows 更新回执仅表示发起进程。脚本意图先由 Get-FileHash 或 .NET 后备方法计算 SHA-256，再备份启动配置和旧包目录，安装失败时尽力分别恢复，目录恢复有自身异常分支，配置恢复也未覆盖安装器产生的所有 profile 副作用。摘要函数前的注释标记存在语法风险，摘要计算、安装及回滚路径均未经过 Windows 实测。两项顾虑都应影响采用，即使同次启动能成功。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host-startup.js:363-381](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/host-startup.js#L363-L381)

连接服务缺失或异常交由启动侧默认拒绝规则。

<details>
<summary>查看原文（19行）</summary>

```text
    let failure = null
    try {
      const conn = (typeof ctx.get === 'function' ? ctx.get('connection') : undefined) || ctx.connection
      if (!conn || typeof conn.requestRejection !== 'function') {
        failure = new Error('connection guard unavailable')
      } else {
        code = conn.requestRejection(req)
      }
    } catch (err) {
      failure = err
    }
    if (failure) diag('trust guard fail-closed (' + String((failure && failure.message) || failure) + ') url=' + String((req && req.url) || ''))
    const decision = guardDecision(failure ? null : code, failure)
    if (!decision.reject) return false
    try {
      res.statusCode = decision.status
      res.setHeader('Content-Type', 'application/json; charset=utf-8')
      res.setHeader('Cache-Control', 'no-store')
      res.end(JSON.stringify({ ok: false, error: decision.reason || 'request rejected' }))
```

</details>

**依据 2 · 源码核查**：[lib/host-wallpaper.js:728-742](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/host-wallpaper.js#L728-L742)

壁纸侧对连接健康存在独立假设；未取得拒绝决定时调用正常处理器。

<details>
<summary>查看原文（15行）</summary>

```text
    function rejected(req, res) {
      try {
        const conn = (typeof ctx.get === 'function' ? ctx.get('connection') : undefined) || ctx.connection
        if (!conn || typeof conn.requestRejection !== 'function') return false
        const code = conn.requestRejection(req)
        if (!code) return false
        res.statusCode = code
        res.end()
        return true
      } catch { return false }
    }
    function registerRoute(route) {
      const ws = resolveWebServer(ctx)
      const handler = route.handler
      ws.register(Object.assign({}, route, { handler: (req, res) => (rejected(req, res) ? undefined : handler(req, res)) }))
```

</details>

**依据 3 · 源码核查**：[lib/host-startup.js:2071-2079](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/host-startup.js#L2071-L2079)

HTTP 成功回执发生在子进程启动请求之后，安装和回滚结论另需核验。

```text
        const child = spawn('cmd.exe', ['/c', cmdFile], { detached: true, stdio: 'ignore', windowsHide: false })
        child.on('error', (eC) => blog('launch error: ' + String((eC && eC.message) || eC)))
        child.unref()
        blog('launched pid=' + (child.pid || '?'))
        diag('update-apply launched updater window v' + version)
        sendJson(res, 200, { ok: true, version, started: true, manualClose: true })
      } catch (err) {
        diag('update-apply failed ' + String((err && err.message) || err))
        sendJson(res, 200, { ok: false, error: String((err && err.message) || err) })
```

**依据 4 · 源码核查**：[tools/update-apply.ps1:37-52](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/tools/update-apply.ps1#L37-L52)

摘要计算有 PowerShell 命令和 .NET 后备两路，前置说明使用了不符合 PowerShell 注释语法的标记。

<details>
<summary>查看原文（16行）</summary>

```text
function Fail($m) { throw $m }

/* Get-FileHash 在部分 CI/精简 PowerShell 环境里不存在（模块被裁掉），
   这里用 .NET SHA256 兜底，避免更新器 dry-run 在 CI 里整段失败。 */
function Get-Sha256([string]$Path) {
  try { return (Get-FileHash -Path $Path -Algorithm SHA256).Hash.ToLower() } catch { }
  $sha = $null; $fs = $null
  try {
    $sha = [System.Security.Cryptography.SHA256]::Create()
    $fs = [System.IO.File]::OpenRead($Path)
    $bytes = $sha.ComputeHash($fs)
    return ([System.BitConverter]::ToString($bytes) -replace '-', '').ToLower()
  } finally {
    if ($fs) { $fs.Dispose() }
    if ($sha) { $sha.Dispose() }
  }
```

</details>

**依据 5 · 源码核查**：[tools/update-apply.ps1:123-136](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/tools/update-apply.ps1#L123-L136)

更新退出后备份启动配置，安装包先解到临时目录。

<details>
<summary>查看原文（14行）</summary>

```text
  Log '已检测到 DSH 退出，开始安装…'

  Log '备份配置…'
  $bk = Join-Path $work 'backup'
  New-Item -ItemType Directory -Force -Path $bk | Out-Null
  if (Test-Path $Config) { Copy-Item $Config (Join-Path $bk 'dsh-startup.json') -Force }

  Log '解压新版本到临时目录…'
  if (Test-Path $pkgNew) { Remove-Item $pkgNew -Recurse -Force -ErrorAction SilentlyContinue }
  New-Item -ItemType Directory -Force -Path $pkgNew | Out-Null
  try {
    Expand-Archive -Path $Zip -DestinationPath $pkgNew -Force -ErrorAction Stop
  } catch {
    Fail ('解压失败（安装包可能损坏）：' + $_.Exception.Message)
```

</details>

**依据 6 · 源码核查**：[tools/update-apply.ps1:183-206](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/tools/update-apply.ps1#L183-L206)

失败后分别尽力恢复旧目录和启动配置，跟踪失败或继续重启。

<details>
<summary>查看原文（24行）</summary>

```text
} catch {
  Log ('更新失败：' + $_.Exception.Message)

  try {
    if ($hadOld -and (Test-Path $pkgOld)) {
      if (Test-Path $pkg) { Remove-Item $pkg -Recurse -Force -ErrorAction SilentlyContinue }
      Move-Item $pkgOld $pkg -Force
      Log '已恢复旧版本目录。'
    }
  } catch { Log ('恢复旧版本目录失败：' + $_.Exception.Message) }

  try {
    $bk = Join-Path $work 'backup'
    if (Test-Path (Join-Path $bk 'dsh-startup.json')) { Copy-Item (Join-Path $bk 'dsh-startup.json') $Config -Force }
    Log '配置已恢复。'
  } catch {}

  if (-not $DryRun) {
    Log '旧版插件应仍可用，正在重新打开 DSH…'
    if (Test-Path $Exe) { Start-Process -FilePath $Exe }
    Log ('请把「更新日志」文件发给作者：' + $log)
    Start-Sleep -Seconds 30
  }
  exit 1
```

</details>

#### 缺口

- 目标宿主外层权限及 Windows 固定脚本的解析与回滚未验证
  **影响**：管理界面的可用性和回执都不能单独证明受限或更新成功
  **进一步探讨**：在隔离环境对合成素材检查拒绝边界并只解析更新脚本，再单独核验恢复

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 个人试用应承担哪些成本，怎样验证可退出方案？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

当前更适合观察，不宜直接修改常用桌面配置。已有本机 DSH 的个人用户可先用隔离配置和自制短素材看正常播放、手工跳过、背景清除能否返回同一条可输入的聊天。插件把两个设置入口放到同一安装面，减少自行拼装启动脚本和 CSS 的必要；启动时间、解码负担、更新恢复劳动仍未知。首次要确认 webServer、连接服务、settings 插槽和宿主版本，持续还要复核主题、素材和升级。退出时先恢复原主题和独立配置，避免同时动业务对话。未验证假设是用轻量默认模式搭配明确失效退回，可在保留个性化的同时降低等待与维护。对照只开原生主题，若同一设备多轮冷启动无法稳定恢复输入或外观配置残留需要经常修复，则应推翻这一假设。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:11-26](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/index.js#L11-L26)

宿主声明 Web 服务和连接服务；壁纸出错时记录并继续装配首屏。

<details>
<summary>查看原文（16行）</summary>

```text
import * as startup from './host-startup.js'
import wallpaperPlugin from './host-wallpaper.js'

const name = 'dsh-boot-suite'
const inject = ['webServer', 'connection']

function apply(ctx) {
  /* 壁纸半侧"绝不抛异常"：壁纸坏了只能是没有壁纸，绝不能影响 DSH 启动。 */
  try {
    wallpaperPlugin.apply(ctx)
  } catch (err) {
    try {
      ctx.logger?.warn?.('[dsh-boot-suite] 聊天壁纸半侧启动失败，已跳过：' + String((err && err.message) || err))
    } catch (e2) { /* 日志失败不影响加载 */ }
  }
  startup.apply(ctx)
```

</details>

**依据 2 · 源码核查**：[lib/splash.js:3938-3968](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/splash.js#L3938-L3968)

结束时释放媒体和计时器，清除页面滚动锁。

<details>
<summary>查看原文（31行）</summary>

```text
  function finish() {
    bgm.stop()
    if (iframeCleanup) { try { var cleanIframe = iframeCleanup; iframeCleanup = null; cleanIframe() } catch (eIframe) { /* noop */ } }
    if (finished) return
    diagRun('finish videos=' + videoCount())
    finished = true
    invalidateRun()   /* 取消体系：本次播放的延时任务全部作废 */
    /* v2.12.0：转场覆盖层兜底清理。transOut 的「揭开」阶段要保留覆盖层，
       此时 transPreserve=true，由 transPlayReveal 负责移除。 */
    if (!transPreserve) { try { transCleanup() } catch (eTrans) { /* 忽略 */ } }
    audio.bedStop()   /* 本地补丁：通道常开，到这里才关 */
    releaseAll()
    stopHex()
    voice.stop()
    if (clockTimer) { clearInterval(clockTimer); clockTimer = null }
    try {
      if (C.mode === 'session') window.sessionStorage.setItem('dsh-startup-screen:shown', '1')
      if (C.mode === 'daily') {
        window.localStorage.setItem('dsh-startup-screen:day', new Date().toISOString().slice(0, 10))
      }
    } catch (err) { /* 隐私模式下不可写，忽略 */ }
    /* 解锁：Host 注入的关键样式用 html.dsu-lock 锁滚动，这里必须一并摘掉，
       否则揭幕后主界面会永远滚不动。 */
    /* 标题栏还回去：移除探针样式会让 DSH 重新测量一次，恢复它自己的颜色 */
    try {
      var capStyle = document.getElementById('dsh-startup-caption')
      if (capStyle && capStyle.parentNode) capStyle.parentNode.removeChild(capStyle)
    } catch (e3) { /* noop */ }
    document.documentElement.classList.remove('dsu-lock')
    document.documentElement.style.overflow = ''
    if (document.body) document.body.style.overflow = ''
```

</details>

**依据 3 · 源码核查**：[lib/client.js:3081-3107](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/client.js#L3081-L3107)

设置入口依赖 slots，壁纸启动还设 DOM 就绪兜底。

<details>
<summary>查看原文（27行）</summary>

```text
    function apply(ctx) {
      /* 设置页入口：与「启动动画」并列的「聊天背景」（order 27）。 */
      try {
        if (ctx && ctx.slots && typeof ctx.slots.inject === 'function') {
          ctx.slots.inject('settings.section', function () {
            return ctx.slots.register(
              { name: 'settings.section', id: 'chat-wallpaper', order: 27, label: '聊天背景' },
              function () { return cwH(WallpaperPanel, {}) }
            )
          })
          wdiag('settings.section 已注册（聊天背景）')
        } else {
          wdiag('没有 ctx.slots，设置页入口跳过')
        }
      } catch (e) { wdiag('设置节注册失败: ' + String((e && e.message) || e)) }

      if (typeof document === 'undefined') { wdiag('没有 document，放弃自举'); return }
      wdiag('apply: readyState=' + document.readyState)
      if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', boot, { once: true })
        /* 保险：DOMContentLoaded 万一在 apply 之前就烧掉了（客户端模块晚于它加载），
           监听器永远不触发，壁纸就整块死掉。2 秒后自己补一次。 */
        setTimeout(function () {
          try { if (!booted) { wdiag('DOMContentLoaded 没等到，强制自举'); boot() } } catch (e) { /* noop */ }
        }, 2000)
      } else {
        boot()
```

</details>

**依据 4 · 源码核查**：[lib/host-startup.js:2071-2079](https://github.com/LeeRolling/dsh-boot-suite/blob/83645b8aa9e5b9d8f964dc6e29b4c66dc40f8ddd/lib/host-startup.js#L2071-L2079)

HTTP 成功回执发生在子进程启动请求之后，安装和回滚结论另需核验。

```text
        const child = spawn('cmd.exe', ['/c', cmdFile], { detached: true, stdio: 'ignore', windowsHide: false })
        child.on('error', (eC) => blog('launch error: ' + String((eC && eC.message) || eC)))
        child.unref()
        blog('launched pid=' + (child.pid || '?'))
        diag('update-apply launched updater window v' + version)
        sendJson(res, 200, { ok: true, version, started: true, manualClose: true })
      } catch (err) {
        diag('update-apply failed ' + String((err && err.message) || err))
        sendJson(res, 200, { ok: false, error: String((err && err.message) || err) })
```

#### 缺口

- 同机启动到可输入时间和回退耗时无测量
  **影响**：无法估计外观收益是否值得额外冷启动与排障
  **进一步探讨**：在测试 profile 交叉比较默认主题和插件，并记录从启动到满足同一输入判据的分布

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

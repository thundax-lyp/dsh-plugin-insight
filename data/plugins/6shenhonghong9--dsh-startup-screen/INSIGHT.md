# DSH 启动屏

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[872ae01](https://github.com/6shenhonghong9/dsh-startup-screen/tree/872ae017ff2183d195495b26111b61f518f7b420)

<!-- BEGIN META -->
[![GitHub ★ 910](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=910&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/6shenhonghong9/dsh-startup-screen)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供可配置的启动动画、交互文案、语音与音效，并在设置页管理播放。

> **亮点**：[Q01](#research-q01) 开场样式、声音与身份文案可在宿主设置中调整。[Q02](#research-q02) 本版给直接子节点的浮层增加模糊排除和启动标记，便于组合展示。

> **主要限制**：[Q02](#research-q02) 浮层管理器返回的注销句柄会被后续初始化清空。启动标记仍会移除，管理器层是否残留取决于组合实现，尚未实测。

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
  - [Q01 · 为什么使用者会在 DSH 启动时选择这个界面，动画与宿主如何接线？](#detail-section-11)
  - [Q02 · 1.3.1 的第三方浮层协调在初始化与关闭时会发生什么？](#detail-section-12)
  - [Q03 · 视觉、音频和等待异常时，退出路径与宿主权限是什么？](#detail-section-13)
  - [Q04 · 什么人值得先观察这版，安装与退出成本来自哪里？](#detail-section-14)
  - [Q05 · 怎样证实浮层的退出约定有助于避免启动动画结束后仍遮挡？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望在个人 DSH profile 用名称、主题和声音作为开场的用户，可据设置控制播放与跳过，确认结束后仍能进入宿主界面。

宿主原样启动适合重视直接进入工作区的用户。只想欣赏一次开场时，独立预览可避免改变日常 profile。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 启动层 | 在进入界面前播放可调过渡 | 按会话或日期，需宿主素材路由 |
| 交互与跳过 | 推进播放或恢复宿主 | 允许跳过时显示按钮和 Escape 分支 |
| 主题与声音 | 为个人开场设置文字与素材 | 声音受浏览器策略和引擎条件 |
| 浮层协作 | 避免部分第三方层被额外模糊 | 限所检查的直接子节点；管理器注销句柄有缺口 |
| Windows 标题栏过渡 | 尝试在播放期隐藏窗口控制外观 | 需兼容桌面 preload，实际恢复未核 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH profile 和 WebServer | 是 | 注册素材、配置与 index | 无可用 WebServer 时不挂载路由，自举不保证有素材 |
| 浏览器允许音频与独立语音 | 只在使用相应声音时 | 播放本地素材或合成语音 | 条件不合时声音表现不同 |
| Windows 桌面标记及 preload 配合 | 仅标题栏 | 向宿主传递探针颜色变化 | 其它宿主不走此分支 |
| 兼容浮层管理器 | 仅管理器生命周期集成 | 同步启动层登记 | 缺管理器只有 body 标记；已存在时注销句柄有风险 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 观察 | 在临时 profile 用非敏感文案查看开场 | 确认显示与退出入口，点击及键盘都能继续 |
| 回读 | 揭幕后查看滚动、浮层和宿主操作 | 若有残留或按钮异常先关开场 |
| 退出 | 在当前 profile 禁用播放或移除包 | 重启后应进入原工作区并复核窗口状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 构建及安装资源未知 | 核实际 profile 与画面设置 | 适用宿主版本未运行 |
| 持续 | 启动展示、合成与动画资源未知 | 确认交互和解除遮罩 | 可配置会话频率以及跳过，实际耗时未测 |
| 失败恢复 | 未知 | 关开场或移除后复核界面 | 管理器可能依实现额外回收 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 个性化显示 | 固定配置控制启动画面与文案 | 用户是否觉得开场改善体验 |
| 退出宿主 | 按条件撤遮罩、释放滚动、尝试恢复标题栏 | 实际 Windows preload、键盘和读屏结果 |
| 浮层协调 | 标记和过滤已经接上，注销句柄覆盖可由执行顺序确认 | 实际第三方管理器是否有补偿回收 |

> **思考**：[Q02](#research-q02) 浮层管理器返回的注销句柄会被后续初始化清空。启动标记仍会移除，管理器层是否残留取决于组合实现，尚未实测。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 开场样式、声音与身份文案可在宿主设置中调整。[Q02](#research-q02) 本版给直接子节点的浮层增加模糊排除和启动标记，便于组合展示。

[Q02](#research-q02) 用启动期标记和选择性过滤降低模糊对部分叠层的影响；测试仍需覆盖实际执行顺序和注销次数。[Q03](#research-q03) 设计将首屏未启动和运行中停滞分别处理。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 浮层管理器返回的注销句柄会被后续初始化清空。启动标记仍会移除，管理器层是否残留取决于组合实现，尚未实测。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 保持观察。先在临时 profile 留着允许跳过并使用非敏感文案，在一次启动后看宿主界面和其它浮层是否恢复。有范围外的遮挡或交互异常时把开场关闭。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主开场、部分性能保护和可调设置。本版确认浮层注销句柄被覆盖，真实界面影响及候选测试方向尚待验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、lib/client.js、lib/splash.js、test/smoke-splash.mjs、lib/splash.css、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核固定版本的 DSH 宿主注入、客户端自举、配置、浮层、Windows 适配和相关测试源码。未执行插件、媒体播放、浏览器或 Electron。
- 下一步：[Q05](#research-q05) 在隔离环境记录管理器登记和注销次数、根节点和运行标记时间，再核对实际其他浮层和可滚动状态。对照场景包括正常揭幕、跳过、重播和加载失败。

**分析版本**

- **仓库**：[6shenhonghong9/dsh-startup-screen](https://github.com/6shenhonghong9/dsh-startup-screen)
- **版本号**：1.3.1（[固定提交 872ae01](https://github.com/6shenhonghong9/dsh-startup-screen/tree/872ae017ff2183d195495b26111b61f518f7b420)）
- **版本日期**：2026-11-18（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 在正常揭幕、跳过、销毁和重播各自核对成对调用，可检验浮层管理器是否实际收到注销通知。

[Q05](#research-q05) 在隔离环境记录管理器登记和注销次数、根节点和运行标记时间，再核对实际其他浮层和可滚动状态。对照场景包括正常揭幕、跳过、重播和加载失败。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 655 | — | — | 6433 |
| .js | source | 3 | 3079 | 2593 | 386 | — |
| .mjs | test | 4 | 1535 | 1301 | 112 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/6shenhonghong9/dsh-startup-screen/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/6shenhonghong9/dsh-startup-screen/issues?q=is%3Aissue+created%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/6shenhonghong9/dsh-startup-screen/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T01%3A53%3A02.131Z..2026-12-10T01%3A53%3A02.131Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：想在 DSH 里使用个性化开场的用户，从初次显示到揭幕和退出有哪些可确认结果，1.3.1 新增的浮层约定能否正确解除？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 为什么使用者会在 DSH 启动时选择这个界面，动画与宿主如何接线？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合在个人 DSH profile 想用自定品牌、声音与称呼作为启动过渡的用户。相对宿主原样启动，插件把素材和展示偏好放在设置区，并能按会话或日期限制播放。合格开场要能离开动画进入既有工作界面，且配置不冒充宿主的实际状态。身份资料与权限文案来自本地配置，按钮与键盘只推进时间线，宿主的账户、登录或权限不会因点击这一步而改变。

根包从 Cordis 附加到 profile。Host 检测 WebServer 的路由与 tapIndex 服务，把关键遮罩、配置及延迟脚本加入首页。Web Client 同时注册「启动动画」槽；当 index 没被接管时尝试取得配置，从同一 Host 路由加载样式和运行时。整个 WebServer 缺失时 Host 早退，客户端仍尝试自举但无法从自己的代码提供素材。这条路径的合理结果是留在原宿主，不能据自举函数存在认定无 HTTP 的 IPC 页面能播放。Host 用完成时的存储标记判断重复，客户端自举则在两项资源 load 后就写标记，因此「这次标记已播」也可能只说明资源已载入。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:14-20](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/package.json#L14-L20)

根包与客户端入口。

```text
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./package.json": "./package.json"
  },
```

**依据 2 · 源码核查**：[package.json:51-60](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/package.json#L51-L60)

DSH bundle 与 Web 设置依赖。

<details>
<summary>查看原文（10行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-ui-settings"
      ],
      "platform": "web"
    }
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:10-12](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/cordis.patch.yml#L10-L12)

挂载实际根包。

```text
- insert:
    - id: dsh-startup-screen
      name: dsh-startup-screen
```

**依据 4 · 源码核查**：[lib/index.js:228-241](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/index.js#L228-L241)

缺少载体时不注册 Host 路由。

<details>
<summary>查看原文（14行）</summary>

```text
function apply(ctx) {
  const disposers = []
  const webServer = resolveWebServer(ctx)

  /** 没有可注册路由的 HTTP 载体：桌面端若走 IPC 下发前端就是这种形态。
      什么都不注册（plugin 仍然 APPLIED，不报错），页面由客户端半侧自举。 */
  if (!hasRoutes(webServer)) {
    try {
      ctx.logger?.warn?.(
        '[' + NS + '] 当前 profile 没有可用的 webServer（桌面端可能用 file:// + IPC 下发前端）；' +
        'Host 半侧跳过路由与首屏注入，改由浏览器半侧自举启动界面。'
      )
    } catch (err) { /* 日志失败不影响加载 */ }
    return
```

</details>

**依据 5 · 源码核查**：[lib/index.js:381-398](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/index.js#L381-L398)

正常 index 插入资源和启动根节点。

<details>
<summary>查看原文（18行）</summary>

```text
  disposers.push(webServer.tapIndex((html) => {
    if (!html || html.includes(ROUTE_BASE + '/splash.js')) return html
    const cfg = readConfig()
    const head =
      '<link rel="stylesheet" href="' + ROUTE_BASE + '/splash.css">' +
      '<style id="dsh-startup-critical">' + CRITICAL_CSS + '</style>'
    const body =
      '<div id="dsh-startup-root" class="dsu-root dsu-boot"></div>' +
      '<script>window.__DSH_STARTUP_BOOT__="index";window.__DSH_STARTUP_VERSION__=' + safeJson(PLUGIN_VERSION) + ';window.__DSH_STARTUP__=' + safeJson(cfg) + ';' + BOOTSTRAP_JS + '</script>' +
      '<script defer src="' + ROUTE_BASE + '/splash.js"></script>'

    let out = html
    if (out.includes('</head>')) out = out.replace('</head>', head + '</head>')
    else out = head + out
    if (out.includes('<body>')) out = out.replace('<body>', '<body>' + body)
    else if (out.includes('</body>')) out = out.replace('</body>', body + '</body>')
    else out = out + body
    return out
```

</details>

**依据 6 · 源码核查**：[lib/client.js:793-816](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/client.js#L793-L816)

客户端自举使用相同样式/脚本路由及失败释放。

<details>
<summary>查看原文（24行）</summary>

```text
      loadCss(BOOT_ROUTE + '/splash.css', function (err) {
        if (err) { guard(err); return }
        cssReady = true
        guard(null)
      })

      /* 配置先落 window：splash.js 载入时直接读它 */
      window.__DSH_STARTUP__ = cfg || {}
      try {
        delete window.__DSH_STARTUP_LOADED__
      } catch (e) { window.__DSH_STARTUP_LOADED__ = undefined }
      loadScript(BOOT_ROUTE + '/splash.js?t=' + Date.now(), function (err) {
        if (err) { guard(err); return }
        scriptReady = true
        guard(null)
      })

      /* 自愈：样式与脚本都拿到了、这个标记还在，就说明动画没接管，放行 */
      setTimeout(function () {
        try {
          var r = document.getElementById('dsh-startup-root')
          if (r && r.className && r.className.indexOf('dsu-boot') !== -1) release(false)
        } catch (e) { /* 兜底不再抛 */ }
      }, 9000)
```

</details>

**依据 7 · 源码核查**：[lib/client.js:819-846](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/client.js#L819-L846)

配置读取、标记和去重的自举逻辑。

<details>
<summary>查看原文（28行）</summary>

```text
    function selfBoot() {
      try {
        if (typeof window === 'undefined' || typeof document === 'undefined') return
        if (!document.body) return
        if (window.__DSH_STARTUP_BOOT__) return          /* 已被 Host 或本侧接管 */
        if (window.__DSH_STARTUP__) return               /* 配置已在页面上：Host 注入过 */
        if (document.getElementById('dsh-startup-root')) return
        /* 已经出过错的地方不要再扑一次 */
        if (window.__DSH_STARTUP_FAILED__ === true) return
        markBooted()
        fetch(API, { headers: { Accept: 'application/json' } })
          .then(function (r) { return r.json() })
          .then(function (j) { return j && j.ok === true ? j.config : null })
          .catch(function () { return null })
          .then(function (cfg) {
            cfg = cfg || { enabled: true, mode: 'session', speed: 1 }
            if (cfg.enabled === false) return
            var today = new Date().toISOString().slice(0, 10)
            if (cfg.mode === 'session' && readFlag('sessionStorage', 'dsh-startup-screen:shown') === '1') return
            if (cfg.mode === 'daily' && readFlag('localStorage', 'dsh-startup-screen:day') === today) return
            /* 回填判定标记：放到「样式与脚本都拿到之后」再写（与 Host 侧 finish() 语义一致）。
               自举失败时不留标记，这一整个会话还能再试。 */
            return injectRoot(cfg, function () {
              if (cfg.mode === 'session') writeFlag('sessionStorage', 'dsh-startup-screen:shown', '1')
              if (cfg.mode === 'daily') writeFlag('localStorage', 'dsh-startup-screen:day', today)
            })
          })
          .catch(function () { /* 自举失败就算了，页面本来就是好的 */ })
```

</details>

**依据 8 · 源码核查**：[lib/client.js:851-862](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/client.js#L851-L862)

实际注册 DSH 设置槽。

<details>
<summary>查看原文（12行）</summary>

```text
    var inject = ['slots']

    function apply(ctx) {
      /* 桌面端兜底：Host 的 index 注入不生效时，由这里自举启动界面。
         正常 web 流程下 __DSH_STARTUP__/__DSH_STARTUP_BOOT__ 已就位，本调用直接返回。 */
      selfBoot()
      ctx.slots.inject('settings.section', function () {
        return ctx.slots.register(
          { name: 'settings.section', id: 'startup-screen', order: 26, label: '启动动画' },
          function () { return h(Panel, {}) }
        )
      })
```

</details>

**依据 9 · 源码核查**：[lib/splash.js:1621-1642](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L1621-L1642)

所谓身份与权限由配置写入展示节点。

<details>
<summary>查看原文（22行）</summary>

```text
  function showAction(step) {
    ui.btnZh.textContent = step.btnZh
    ui.btnEn.textContent = step.btnEn
    ui.card.hidden = step.action !== 'confirm'
    if (step.action === 'confirm') {
      ui.card.innerHTML = ''
      /* 纯中文标签 + 数字/名称，去掉英文双写与主机行，别堆信息 */
      var rows = [
        ['身份名称', C.identity, true],
        ['身份编号', C.identityId, false],
        ['权限等级', C.accessLevel, false]
      ]
      rows.forEach(function (r) {
        var row = el('div', 'dsu-card-row')
        row.appendChild(el('span', null, r[0]))
        row.appendChild(el('b', r[2] ? 'dsu-zhname' : null, r[1]))
        ui.card.appendChild(row)
      })
    }
    ui.hint.innerHTML = '按 <kbd>Enter</kbd> / <kbd>Space</kbd>，或点击按钮继续'
    ui.action.classList.add('dsu-in')
    ui.btn.classList.add('dsu-pulse')
```

</details>

**依据 10 · 源码核查**：[lib/splash.js:1720-1748](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L1720-L1748)

Host 时间线正常完成时写已播标记并退出。

<details>
<summary>查看原文（29行）</summary>

```text
  function finish() {
    if (finished) return
    finished = true
    window.__DSH_STARTUP_FINISHED__ = true
    disarmStall()
    /* 揭幕即还原桌面端标题栏（root 被移除时 MutationObserver 还会再兜一次） */
    chromeSync.show()
    try { restoreAppBackdrop() } catch (e) { /* noop */ }
    endStartupExposure()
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
    document.documentElement.classList.remove('dsu-lock')
    document.documentElement.style.overflow = ''
    if (document.body) document.body.style.overflow = ''
    root.classList.remove('dsu-boot')
    root.classList.add('dsu-gone')
    setTimeout(function () {
      if (root && root.parentNode) root.parentNode.removeChild(root)
      try { window.dispatchEvent(new CustomEvent('dsh-startup:done')) } catch (err) { /* noop */ }
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 1.3.1 的第三方浮层协调在初始化与关闭时会发生什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

新版在液态玻璃的应用模糊循环里跳过被约定标记的页面浮层，也跳过固定定位且 z-index 低于启动层的节点。只遍历 body 直接子节点，无法感知所有嵌套叠层。它还在启动时给 body 写运行标记，若浮层管理器已就位则登记自身遮罩，期望在正常结束或重播销毁时移除标记并调用注销函数。

固定源码的执行顺序存在可确认遗漏。第 564 行在根节点准备后立即执行 beginStartupExposure。函数声明提升意味着它可运行，变量声明也已提升但尚未执行初始化，所以管理器若返回注销函数，会先在第 614 行存入 unregisterMask。紧接着顶层执行到第 607 行的初始化赋值会把句柄覆盖成 null。正常 finish 和 dispose 仍可移除 body 标记，但这条路径不再调用管理器返回的注销函数。是否出现残留、能否被管理器另外回收要看管理器实现和真实组合。新增测试在读取源码后作模式匹配，只核对调用、条件和函数是否出现，没检查执行顺序或登记与注销的数量。该缺陷不外推到从未加载管理器的宿主。

#### 证据与依据

**依据 1 · 源码核查**：[lib/splash.js:555-565](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L555-L565)

根节点准备后先调用 beginStartupExposure。

<details>
<summary>查看原文（11行）</summary>

```text
  /* ── DOM 搭建 ─────────────────────────────────────────────────────────── */
  var root = document.getElementById(ROOT_ID)
  if (!root) {
    root = el('div')
    root.id = ROOT_ID
    root.className = 'dsu-root'
    document.body.appendChild(root)
  }
  root.classList.toggle('dsu-dark', C.theme === 'dark')
  beginStartupExposure()
  var backdropOn = false
```

</details>

**依据 2 · 源码核查**：[lib/splash.js:571-600](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L571-L600)

浮层检测只在应用根节点循环中检查选定的直接子节点。

<details>
<summary>查看原文（30行）</summary>

```text
  /* 液态玻璃：只让「背景层」（底板 / 黑幕）半透明 + 磨砂，
     文字、线条、鲸鱼标识、读数这些主体素材保持实心 —— 所以稿面还在，只是透出了背后的界面。 */
  var blurredNodes = []
  /** 是否第三方浮层：约定标记 data-dsh-overlay，或 fixed 且层级低于启动界面。 */
  function isForeignOverlay(node) {
    try {
      if (node.hasAttribute && node.hasAttribute('data-dsh-overlay')) return true
      var cs = window.getComputedStyle(node)
      if (cs && cs.position === 'fixed') {
        var z = parseInt(cs.zIndex, 10)
        if (!isNaN(z) && z < 2147483000) return true
      }
    } catch (e) { /* noop */ }
    return false
  }

  /** 兜底：backdrop-filter 不可用时，直接模糊应用本体（除自己的根节点与第三方浮层）。 */
  function blurAppBackdrop(px) {
    try {
      if (!document.body || !document.body.children) return
      for (var i = 0; i < document.body.children.length; i++) {
        var node = document.body.children[i]
        if (!node || !node.style || node.id === ROOT_ID) continue
        /* 启动界面只处理应用本体：第三方浮层（鲸鱼挂件、播报条等）不糊、也不改写它的 filter，
           否则 !important 自保与 inline 覆盖会互相打架，状态不可预测。 */
        if (isForeignOverlay(node)) continue
        blurredNodes.push({ node: node, filter: node.style.filter || '' })
        node.style.transition = 'filter 420ms ease'
        node.style.filter = px > 0 ? 'blur(' + px + 'px)' : ''
      }
```

</details>

**依据 3 · 源码核查**：[lib/splash.js:603-625](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L603-L625)

登记返回注销函数，但变量初始化文本位于调用之后。

<details>
<summary>查看原文（23行）</summary>

```text
  /* 启动期对外契约：
     1) body[data-dsh-startup-running] —— 第三方只需一条 CSS 就能自己隐身；
     2) window.dshwRegisterMask(root) —— 浮层管理器据此把启动界面算进「当前最高可见层」。
     两者都在实例创建时登记、收尾时撤销，幂等且不抛。 */
  var unregisterMask = null
  function beginStartupExposure() {
    try {
      if (document.body) document.body.setAttribute('data-dsh-startup-running', '')
    } catch (e) { /* noop */ }
    try {
      if (typeof window.dshwRegisterMask === 'function' && !unregisterMask) {
        unregisterMask = window.dshwRegisterMask(root)
      }
    } catch (e) { unregisterMask = null }
  }
  function endStartupExposure() {
    try {
      if (document.body) document.body.removeAttribute('data-dsh-startup-running')
    } catch (e) { /* noop */ }
    try {
      if (typeof unregisterMask === 'function') unregisterMask()
    } catch (e) { /* noop */ }
    unregisterMask = null
```

</details>

**依据 4 · 源码核查**：[lib/splash.js:423-447](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L423-L447)

销毁路径调用收尾并去遮罩。

<details>
<summary>查看原文（25行）</summary>

```text
  /** 拆掉当前实例：停时间线、清定时器、停语音、解滚动锁、摘根节点。replay 前必须先调它。 */
  function dispose() {
    finished = true
    disarmStall()
    try { restoreAppBackdrop() } catch (e) { /* noop */ }
    endStartupExposure()
    try { releaseAll() } catch (e) { /* noop */ }
    try { stopHex() } catch (e) { /* noop */ }
    if (clockTimer) { clearInterval(clockTimer); clockTimer = null }
    try { voice.stop() } catch (e) { /* noop */ }
    try {
      document.documentElement.classList.remove('dsu-lock')
      document.documentElement.style.overflow = ''
      if (document.body) document.body.style.overflow = ''
    } catch (e) { /* noop */ }
    try {
      var r = document.getElementById(ROOT_ID)
      if (r && r.parentNode) r.parentNode.removeChild(r)
    } catch (e) { /* noop */ }
    /* 把"这一轮的状态"也清干净：新实例要重新置位 RUNNING，
       否则它自己的 9 秒兜底会因为 RUNNING 还是 true 而永远不生效 */
    try {
      window.__DSH_STARTUP_RUNNING__ = false
      window.__DSH_STARTUP_FINISHED__ = false
    } catch (e) { /* noop */ }
```

</details>

**依据 5 · 源码核查**：[lib/splash.js:1720-1748](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L1720-L1748)

正常结束调用收尾，然后延迟移除根节点。

<details>
<summary>查看原文（29行）</summary>

```text
  function finish() {
    if (finished) return
    finished = true
    window.__DSH_STARTUP_FINISHED__ = true
    disarmStall()
    /* 揭幕即还原桌面端标题栏（root 被移除时 MutationObserver 还会再兜一次） */
    chromeSync.show()
    try { restoreAppBackdrop() } catch (e) { /* noop */ }
    endStartupExposure()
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
    document.documentElement.classList.remove('dsu-lock')
    document.documentElement.style.overflow = ''
    if (document.body) document.body.style.overflow = ''
    root.classList.remove('dsu-boot')
    root.classList.add('dsu-gone')
    setTimeout(function () {
      if (root && root.parentNode) root.parentNode.removeChild(root)
      try { window.dispatchEvent(new CustomEvent('dsh-startup:done')) } catch (err) { /* noop */ }
```

</details>

**依据 6 · 源码核查**：[test/smoke-splash.mjs:575-599](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/test/smoke-splash.mjs#L575-L599)

此次新增断言为源码正则扫描。

<details>
<summary>查看原文（25行）</summary>

```text
{
  const css = fs.readFileSync(fileURLToPath(new URL('../lib/splash.css', import.meta.url)), 'utf8')
  const src = fs.readFileSync(BUNDLE, 'utf8')

  /* contain:paint 会把根节点变成 backdrop 根，backdrop-filter 只能采自己内部 → 表现是「只透不糊」 */
  const cssNoComment = css.replace(/\/\*[\s\S]*?\*\//g, '')
  check('CSS 不再有 contain: paint', !/contain:\s*layout\s+paint/.test(cssNoComment), (cssNoComment.match(/contain:[^;]*/g) || []).join(' | '))
  check('仍然保留 layout style 收敛', /contain:\s*layout style/.test(css))

  /* 兜底：内核不支持 backdrop-filter 时，直接模糊应用本体 */
  check('有 blurAppBackdrop 兜底', /function blurAppBackdrop\(/.test(src))
  check('背景模糊直接作用于应用本体，且上限 60（超过就成纯色）', /blurAppBackdrop\(Math\.min\(60, backdropBlur\)\)/.test(src))
  check('揭幕会还原应用本体的 filter', /function finish\(\)[\s\S]{0,400}restoreAppBackdrop\(\)/.test(src))
  check('dispose 也会还原', /function dispose\(\)[\s\S]{0,300}restoreAppBackdrop\(\)/.test(src))

  /* 第三方浮层：不糊、不改写 filter，并对外暴露配合点 */
  check('有 isForeignOverlay 判定', /function isForeignOverlay\(node\)/.test(src))
  check('支持 data-dsh-overlay 约定标记', /data-dsh-overlay/.test(src))
  check('fixed 且层级低于启动界面的按浮层处理', /position === 'fixed'/.test(src) && /z < 2147483000/.test(src))
  check('模糊循环里跳过第三方浮层', /if \(isForeignOverlay\(node\)\) continue/.test(src))
  check('启动期给 body 打标记', /setAttribute\('data-dsh-startup-running'/.test(src))
  check('收尾移除启动期标记', /removeAttribute\('data-dsh-startup-running'/.test(src))
  check('向浮层管理器登记启动界面', /window\.dshwRegisterMask\(root\)/.test(src))
  check('收尾注销登记', /typeof unregisterMask === 'function'\) unregisterMask\(\)/.test(src))
  check('创建时登记、finish 与 dispose 各撤销一次', /beginStartupExposure\(\)/.test(src) && (src.match(/endStartupExposure\(\)/g) || []).length >= 3)
```

</details>

#### 缺口

- 未运行真正的浮层管理器，未观察其屏蔽或回收行为。
  **影响**：只能确认注销函数没有调用，不能确认哪类实际浮层在屏幕上异常。
  **进一步探讨**：在管理器已存在以及晚加载两组环境记录登记、注销、根节点与运行标记。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 视觉、音频和等待异常时，退出路径与宿主权限是什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

注入页面的九秒兜底只在时间线未成功启动时拆掉遮罩。运行后的停滞看门狗每段上弦，十五秒没有推进可调用 finish；等按键或按钮时主动撤下看门狗，所以两个数值都不是整段动画的最长等待。跳过只在 allowSkip 时挂上按钮和 Escape。音频优先尝试素材，失败转语音合成，实际声音还受用户手势与宿主引擎限制。减少动态效果的 CSS 只对几个装饰动画生效，时间线与焦点恢复未有整套证据。

Windows 外观处理使用 UA 与协议／根属性判定，在运行时修改能被 preload 读取的颜色探针和 CSS 变量。它先保存变量，恢复时清理探针内联颜色并触发宿主更新；注册重试和六十秒恢复定时器并不能保证 Electron 实际应用了标题栏修改或在主线程停住时准点执行。配置 GET/POST 依赖 DSH connection.requestRejection，连接缺方法或方法抛错时，此包装仍继续处理请求；不能从动画字样或此路由包装看到独立的认证保证。配置及身份文案需保留非敏感内容。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:194-202](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/index.js#L194-L202)

九秒条件检查的是时间线未启动。

```text
const BOOTSTRAP_JS = `(function(){try{
var c=window.__DSH_STARTUP__||{};
var root=document.getElementById('dsh-startup-root');
var off=!c.enabled;
if(!off&&c.mode==='session'&&sessionStorage.getItem('dsh-startup-screen:shown')==='1')off=true;
if(!off&&c.mode==='daily'&&localStorage.getItem('dsh-startup-screen:day')===new Date().toISOString().slice(0,10))off=true;
if(off){window.__DSH_STARTUP_SKIP__=true;if(root&&root.parentNode)root.parentNode.removeChild(root);}
else{document.documentElement.classList.add('dsu-lock');/* 兜底：连 splash.js 都没跑起来（404/被拦/语法错）时，9 秒后无条件放行，绝不锁黑屏。判据是「时间线有没有开始跑」而不是类名 —— dsu-boot 在 run() 之前就被摘掉，按类名判等于永不生效 */setTimeout(function(){try{if(window.__DSH_STARTUP_RUNNING__===true)return;var r=document.getElementById('dsh-startup-root');if(r&&r.parentNode)r.parentNode.removeChild(r);document.documentElement.classList.remove('dsu-lock');if(document.body)document.body.style.overflow='';window.__DSH_STARTUP_FAILED__=true;}catch(e){}},9000);}
}catch(e){} })()`
```

**依据 2 · 源码核查**：[lib/splash.js:406-420](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L406-L420)

停滞计时与 finish 的关系。

<details>
<summary>查看原文（15行）</summary>

```text
  /* 停滞看门狗：任意一幕卡住（音频不 resolve / 音频设备切换 / 音频上下文被挂起）都要放行。
     每推进一幕重新上弦；等用户操作时 disarm，不把正在犹豫的人踢出去。 */
  var STALL_MS = 15000
  var stallTimer = null
  function disarmStall() {
    if (stallTimer) { clearTimeout(stallTimer); stallTimer = null }
  }
  function armStall() {
    disarmStall()
    stallTimer = setTimeout(function () {
      if (finished || stale()) return
      window.__DSH_STARTUP_STALLED__ = true
      try { console.warn('[dsh-startup-screen] 时间线停滞超过 ' + STALL_MS + 'ms，强制揭幕') } catch (e) { /* noop */ }
      finish()
    }, STALL_MS)
```

</details>

**依据 3 · 源码核查**：[lib/splash.js:919-947](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L919-L947)

等待交互时撤停滞看门狗，结束后重启。

<details>
<summary>查看原文（29行）</summary>

```text
  function waitAction() {
    return new Promise(function (resolve) {
      if (skipped || !C.requireInteraction) return resolve()
      /* 等用户操作期间不上弦：正在犹豫的人不该被看门狗踢出去 */
      disarmStall()
      var done = false
      function fin() {
        if (done) return
        done = true
        cleanup()
        armStall()
        resolve()
      }
      function onKey(e) {
        if (e.key === 'Enter' || e.key === ' ' || e.key === 'Spacebar') { e.preventDefault(); fin() }
      }
      function onClick(e) { e.preventDefault(); fin() }
      function cleanup() {
        ui.btn.removeEventListener('click', onClick)
        ui.action.removeEventListener('click', onClick)
        document.removeEventListener('keydown', onKey)
        var i = waiters.indexOf(fin)
        if (i >= 0) waiters.splice(i, 1)
      }
      ui.btn.addEventListener('click', onClick)
      ui.action.addEventListener('click', onClick)
      document.addEventListener('keydown', onKey)
      waiters.push(fin)
    })
```

</details>

**依据 4 · 源码核查**：[lib/splash.js:1752-1766](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L1752-L1766)

跳过只绑定在开关启用时。

<details>
<summary>查看原文（15行）</summary>

```text
  function requestSkip() {
    if (skipped || finished) return
    skipped = true
    releaseAll()
    finish()
  }

  if (C.allowSkip && ui.skip) {
    ui.skip.hidden = false
    ui.skip.addEventListener('click', function (e) { e.stopPropagation(); requestSkip() })
    document.addEventListener('keydown', function (e) {
      if (e.key === 'Escape') requestSkip()
    })
  } else if (ui.skip) {
    ui.skip.hidden = true
```

</details>

**依据 5 · 源码核查**：[lib/splash.js:1323-1338](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L1323-L1338)

素材语音转合成语音。

<details>
<summary>查看原文（16行）</summary>

```text
      line: function (en, zh, asset) {
        /* 有真声素材就优先用素材（音色就是你给的那个）；拿不到再回落 TTS */
        if (asset && C.voice && C.voiceSource !== 'tts' && !finished) {
          return audio.ensureAsset(asset).then(function (ok) {
            if (!ok || finished) return 0
            if (C.voiceCue !== false) audio.cue()
            return audio.playAssetAndWait(asset, 0.85).then(function (ms) {
              if (ms > 0) setMeter(true)
              return ms
            })
          }).then(function (ms) {
            if (ms > 0) { saidOnce = true; return ms }
            return ttsLine(en, zh)
          })
        }
        return ttsLine(en, zh)
```

</details>

**依据 6 · 源码核查**：[lib/splash.css:1102-1107](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.css#L1102-L1107)

系统减少动态效果只关部分 CSS 装饰。

```text
/* 无障碍：尊重系统"减少动态效果" */
@media (prefers-reduced-motion: reduce) {
  #dsh-startup-root .dsu-ret-rot-a,
  #dsh-startup-root .dsu-ret-rot-b { animation: none; }
  #dsh-startup-root .dsu-scanline.dsu-go { animation: none; }
}
```

**依据 7 · 源码核查**：[lib/splash.js:224-245](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L224-L245)

OS 与宿主形态限制、标题栏恢复计时。

<details>
<summary>查看原文（22行）</summary>

```text
    var VARS = ['--dsw-specific-sidebar-fill', '--dsw-alias-label-primary']
    var MAX_HOLD_MS = 60000          /* 硬上限：万一动画卡住，别把按钮永久藏住 */
    var rootEl = document.documentElement
    var state = { applied: false, probe: null, settledHits: 0 }
    var savedVars = {}
    var retryTimers = []
    var keepAlive = null
    var holdTimer = null

    function isDesktopWin() {
      try {
        var nav = (typeof window !== 'undefined' && window.navigator) ||
          (typeof navigator !== 'undefined' ? navigator : null)
        if (!nav || !/Win/.test(nav.userAgent || '')) return false
        /* 判据不只认协议字符串：桌面端还会在文档上打 data-windows-titlebar 标记，
           任一个命中即认为是 Windows 桌面端，避免协议改名后整段静默失效 */
        var loc = (typeof window !== 'undefined' && window.location) ||
          (typeof location !== 'undefined' ? location : null)
        if (loc && loc.protocol === 'dsh-app:') return true
        var de = document.documentElement
        return !!(de && de.hasAttribute && de.hasAttribute('data-windows-titlebar'))
      } catch (e) { return false }
```

</details>

**依据 8 · 源码核查**：[lib/splash.js:318-347](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L318-L347)

保存原值、尝试透明化和恢复计时器。

<details>
<summary>查看原文（30行）</summary>

```text
    function hide() {
      if (!isDesktopWin()) return
      try {
        if (!state.applied) {
          state.applied = true
          state.settledHits = 0
          for (var i = 0; i < VARS.length; i++) savedVars[VARS[i]] = rootEl.style.getPropertyValue(VARS[i])
          state.probe = findProbe()
          /* 万一动画卡住不揭幕，到点强制还原，绝不把三个按钮永久藏住 */
          holdTimer = setTimeout(show, MAX_HOLD_MS)
        }
        apply()
        /* defer 注入路径下 splash.js 可能早于 preload 装探针：补打几次 */
        for (var r = 0; r < retryTimers.length; r++) clearTimeout(retryTimers[r])
        retryTimers = []
        var delays = [140, 520, 1400]
        for (var d = 0; d < delays.length; d++) retryTimers.push(setTimeout(apply, delays[d]))
        /* 自愈：应用挂载过程中若它自己重发（主题就绪）也拉回透明；
           已经连续两次确认透明就收手，别一直空打 IPC */
        if (!keepAlive) {
          keepAlive = setInterval(function () {
            if (!state.applied) return
            if (settled()) {
              if (++state.settledHits >= 2) { clearInterval(keepAlive); keepAlive = null }
              return
            }
            state.settledHits = 0
            apply()
          }, 600)
        }
```

</details>

**依据 9 · 源码核查**：[lib/splash.js:351-370](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L351-L370)

restore 清理探针样式并触发宿主更新。

<details>
<summary>查看原文（20行）</summary>

```text
    function show() {
      if (!state.applied) return
      state.applied = false
      try {
        stopTimers()
        var probe = state.probe
        if (probe) {
          probe.style.removeProperty('background-color')
          probe.style.removeProperty('color')
        }
        if (rootEl) {
          for (var k = 0; k < VARS.length; k++) {
            if (savedVars[VARS[k]]) rootEl.style.setProperty(VARS[k], savedVars[VARS[k]])
            else rootEl.style.removeProperty(VARS[k])
          }
        }
        poke()
        state.probe = null
        state.settledHits = 0
      } catch (e) { /* 兜底不再抛 */ }
```

</details>

**依据 10 · 源码核查**：[lib/index.js:244-267](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/index.js#L244-L267)

配置路由依赖宿主鉴权，兼容失败时包装层继续。

<details>
<summary>查看原文（24行）</summary>

```text
  /** 浏览器信任栅栏：自定义路由必须过一遍，否则可被任意网页读写。 */
  function rejected(req, res) {
    try {
      const conn = (typeof ctx.get === 'function' ? ctx.get('connection') : undefined) || ctx.connection
      if (!conn || typeof conn.requestRejection !== 'function') return false
      const code = conn.requestRejection(req)
      if (code === undefined || code === null || code === false) return false
      res.statusCode = typeof code === 'number' ? code : 403
      res.end()
      return true
    } catch (err) {
      return false
    }
  }

  function registerRoute(route) {
    const inner = route && route.handler
    const wrapped = Object.assign({}, route, {
      handler: async (req, res) => {
        if (rejected(req, res)) return
        return inner(req, res)
      }
    })
    return webServer.register(wrapped)
```

</details>

**依据 11 · 源码核查**：[lib/index.js:344-374](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/index.js#L344-L374)

配置读、写与复位的实际入口。

<details>
<summary>查看原文（31行）</summary>

```text
  disposers.push(registerRoute({
    kind: 'exact',
    path: ROUTE_BASE + '/config',
    handler: async (req, res) => {
      const method = (req.method || 'GET').toUpperCase()
      if (method === 'GET') {
        sendJson(res, 200, { ok: true, version: PLUGIN_VERSION, config: readConfig(), defaults: DEFAULTS, file: CONFIG_FILE })
        return
      }
      if (method !== 'POST') {
        sendJson(res, 405, { ok: false, error: 'method not allowed' })
        return
      }
      const text = await readBody(req)
      let payload = {}
      try {
        payload = text ? JSON.parse(text) : {}
      } catch (err) {
        sendJson(res, 400, { ok: false, error: 'invalid json' })
        return
      }
      try {
        if (payload && payload.action === 'reset') {
          const cfgNow = writeConfig(DEFAULTS)
          sendJson(res, 200, { ok: true, version: PLUGIN_VERSION, config: cfgNow, defaults: DEFAULTS })
          return
        }
        const current = readConfig()
        const patch = payload && typeof payload.patch === 'object' && payload.patch ? payload.patch : payload
        const cfgNow = writeConfig({ ...current, ...patch })
        sendJson(res, 200, { ok: true, version: PLUGIN_VERSION, config: cfgNow, defaults: DEFAULTS })
```

</details>

#### 缺口

- 未运行 Windows 原生容器、键盘/读屏或音频拒绝场景。
  **影响**：无法断言按钮一定恢复、焦点可操作或关音效果覆盖所有分支。
  **进一步探讨**：在隔离 profile 核对开场、键盘、权限阻止、关闭及关闭后的滚动和标题栏。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么人值得先观察这版，安装与退出成本来自哪里？

**研究主题**：效果与总成本、采用判断

#### 完整回答

适合关注个性化开场的个人用户先看静态预览及一条来源可回查的启动流程。默认要求交互并允许跳过。如果只希望尽快到达工作界面，2 条确认动作与逐步播放是额外负担，进入时间和机器资源没有测量数据。窗体覆盖和旧浮层叠放是否适合当前组合，需要看管理器存在与否以及注销结果。基于确定的句柄遗漏，搭配浮层管理器的 profile 目前以观察为宜。

首次需在合适的 profile 安装并核对宿主版本、声音权限、显示模式和退路。持续多出启动时间、音频与合成资源；未见能换算成现金或人工节省的数据。作者明确将包内部分音视频归于第三方并表明开源许可范围，无法用项目许可证替素材再分发作依据。观察时保持跳过可用，先用无敏感身份文案的临时 profile。若 reveal 后其他浮层不恢复、滚动不能操作或必须通过禁用才能继续，就停止该录入流程，从设置关闭或在对应 profile 移除插件，重新核对原宿主界面。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:37-48](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/index.js#L37-L48)

默认交互、跳过、会话模式和声音。

<details>
<summary>查看原文（12行）</summary>

```text
/** 默认配置：字段与 lib/splash.js 的 DEFAULTS 一一对应。 */
const DEFAULTS = {
  enabled: true,
  mode: 'session',            // always | session | daily
  theme: 'light',             // light | dark
  speed: 1,
  requireInteraction: true,
  allowSkip: true,
  sound: true,                // 界面音效（WebAudio 合成，无音频文件）
  soundVolume: 0.5,
  voice: true,                // 女声播报（Web Speech API）
  voiceLang: 'en',            // en | zh | both
```

</details>

**依据 2 · 作者声明**：[README.md:91-102](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/README.md#L91-L102)

作者的宿主/Node 要求及卸载入口。

<details>
<summary>查看原文（12行）</summary>

````text
### 环境要求

| 项 | 要求 |
|---|---|
| 平台 | DSH **web** profile / DSH **desktop** profile（标题栏透明仅 Windows 桌面端） |
| Node | **>= 20** |
| 依赖 | 无（不需要 `npm install`） |

### 卸载

```bash
dsh plugin --profile web remove dsh-startup-screen
````

</details>

**依据 3 · 作者声明**：[README.md:174-190](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/README.md#L174-L190)

作者对第三方素材和许可范围的陈述。

<details>
<summary>查看原文（17行）</summary>

```text
## 免责声明

**一、仅供学习交流。** 本项目为个人学习与娱乐性质的开源插件，不用于任何商业目的。

**二、第三方素材权利。** 本项目的视觉风格参考自动画作品，音频素材（人声与音效）
取自第三方视频，相关权利均归原权利人所有。本项目不对上述风格与素材主张任何权利，
亦未获得任何形式的授权或背书。

**三、二次创作风险自担。** 任何人基于本项目进行修改、改编、翻译、再分发等二次创作，
由此产生的侵权、纠纷或任何法律责任，均由该行为人自行承担，与本项目作者无关。

**四、商业使用风险自担。** 本项目**未授权任何商业用途**。若将本项目或其衍生作品
用于商业行为（包括但不限于售卖、付费分发、商业产品集成、商业宣传、商业演示），
由此引发的知识产权纠纷与全部法律责任，由使用者自行承担，作者不承担任何责任。

**五、许可范围。** 本项目的开源许可仅覆盖作者原创的代码与文案，
**不覆盖**上述第三方风格与素材。使用者在再利用第三方内容时，应自行取得相应授权。
```

</details>

**依据 4 · 源码核查**：[lib/splash.js:1720-1748](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L1720-L1748)

正常揭幕的退出动作。

<details>
<summary>查看原文（29行）</summary>

```text
  function finish() {
    if (finished) return
    finished = true
    window.__DSH_STARTUP_FINISHED__ = true
    disarmStall()
    /* 揭幕即还原桌面端标题栏（root 被移除时 MutationObserver 还会再兜一次） */
    chromeSync.show()
    try { restoreAppBackdrop() } catch (e) { /* noop */ }
    endStartupExposure()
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
    document.documentElement.classList.remove('dsu-lock')
    document.documentElement.style.overflow = ''
    if (document.body) document.body.style.overflow = ''
    root.classList.remove('dsu-boot')
    root.classList.add('dsu-gone')
    setTimeout(function () {
      if (root && root.parentNode) root.parentNode.removeChild(root)
      try { window.dispatchEvent(new CustomEvent('dsh-startup:done')) } catch (err) { /* noop */ }
```

</details>

**依据 5 · 源码核查**：[lib/splash.js:603-625](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L603-L625)

组合安装依赖管理器而出现注销边界。

<details>
<summary>查看原文（23行）</summary>

```text
  /* 启动期对外契约：
     1) body[data-dsh-startup-running] —— 第三方只需一条 CSS 就能自己隐身；
     2) window.dshwRegisterMask(root) —— 浮层管理器据此把启动界面算进「当前最高可见层」。
     两者都在实例创建时登记、收尾时撤销，幂等且不抛。 */
  var unregisterMask = null
  function beginStartupExposure() {
    try {
      if (document.body) document.body.setAttribute('data-dsh-startup-running', '')
    } catch (e) { /* noop */ }
    try {
      if (typeof window.dshwRegisterMask === 'function' && !unregisterMask) {
        unregisterMask = window.dshwRegisterMask(root)
      }
    } catch (e) { unregisterMask = null }
  }
  function endStartupExposure() {
    try {
      if (document.body) document.body.removeAttribute('data-dsh-startup-running')
    } catch (e) { /* noop */ }
    try {
      if (typeof unregisterMask === 'function') unregisterMask()
    } catch (e) { /* noop */ }
    unregisterMask = null
```

</details>

#### 缺口

- 没有实测启动时长、机器资源、实际素材授权或个人体验。
  **影响**：采用判断只能针对明确范围的观察，无法从源码替代使用者体验。
  **进一步探讨**：用临时 profile 比较原样启动与播放，记录可达主界面时间与退出操作。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样证实浮层的退出约定有助于避免启动动画结束后仍遮挡？

**研究主题**：新假设与验证、采用判断

#### 完整回答

待验证方向是让启动实例持有一份明确的浮层登记句柄，并让正常结束、跳过或重播销毁都可核对到同一次注销。相对只对源码字符串做断言，运行时的测试管理器应记录所有登记和注销次数，以及 body 标记与根节点状态。只用玩具遮罩即可比较当前版本与假设实现，另外安排管理器未加载和加载较迟两组，观察其它浮层是否可重新按自身条件显示。

若一次成功登记没有唯一注销，或连续重播独立注册导致旧遮罩仍留在管理器，约定未成立。若管理器能在自身生命周期主动清理，仍需明确这条退路是否随用户组合存在。此假设只针对接线可靠性，不能借测试示例证明全宿主画面顺畅或控制按钮可用。

#### 证据与依据

**依据 1 · 源码核查**：[lib/splash.js:555-565](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L555-L565)

初始化注册的早期调用点。

<details>
<summary>查看原文（11行）</summary>

```text
  /* ── DOM 搭建 ─────────────────────────────────────────────────────────── */
  var root = document.getElementById(ROOT_ID)
  if (!root) {
    root = el('div')
    root.id = ROOT_ID
    root.className = 'dsu-root'
    document.body.appendChild(root)
  }
  root.classList.toggle('dsu-dark', C.theme === 'dark')
  beginStartupExposure()
  var backdropOn = false
```

</details>

**依据 2 · 源码核查**：[lib/splash.js:603-625](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L603-L625)

句柄与标记可作为动态观察指标。

<details>
<summary>查看原文（23行）</summary>

```text
  /* 启动期对外契约：
     1) body[data-dsh-startup-running] —— 第三方只需一条 CSS 就能自己隐身；
     2) window.dshwRegisterMask(root) —— 浮层管理器据此把启动界面算进「当前最高可见层」。
     两者都在实例创建时登记、收尾时撤销，幂等且不抛。 */
  var unregisterMask = null
  function beginStartupExposure() {
    try {
      if (document.body) document.body.setAttribute('data-dsh-startup-running', '')
    } catch (e) { /* noop */ }
    try {
      if (typeof window.dshwRegisterMask === 'function' && !unregisterMask) {
        unregisterMask = window.dshwRegisterMask(root)
      }
    } catch (e) { unregisterMask = null }
  }
  function endStartupExposure() {
    try {
      if (document.body) document.body.removeAttribute('data-dsh-startup-running')
    } catch (e) { /* noop */ }
    try {
      if (typeof unregisterMask === 'function') unregisterMask()
    } catch (e) { /* noop */ }
    unregisterMask = null
```

</details>

**依据 3 · 源码核查**：[lib/splash.js:423-448](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/lib/splash.js#L423-L448)

重播销毁清理入口。

<details>
<summary>查看原文（26行）</summary>

```text
  /** 拆掉当前实例：停时间线、清定时器、停语音、解滚动锁、摘根节点。replay 前必须先调它。 */
  function dispose() {
    finished = true
    disarmStall()
    try { restoreAppBackdrop() } catch (e) { /* noop */ }
    endStartupExposure()
    try { releaseAll() } catch (e) { /* noop */ }
    try { stopHex() } catch (e) { /* noop */ }
    if (clockTimer) { clearInterval(clockTimer); clockTimer = null }
    try { voice.stop() } catch (e) { /* noop */ }
    try {
      document.documentElement.classList.remove('dsu-lock')
      document.documentElement.style.overflow = ''
      if (document.body) document.body.style.overflow = ''
    } catch (e) { /* noop */ }
    try {
      var r = document.getElementById(ROOT_ID)
      if (r && r.parentNode) r.parentNode.removeChild(r)
    } catch (e) { /* noop */ }
    /* 把"这一轮的状态"也清干净：新实例要重新置位 RUNNING，
       否则它自己的 9 秒兜底会因为 RUNNING 还是 true 而永远不生效 */
    try {
      window.__DSH_STARTUP_RUNNING__ = false
      window.__DSH_STARTUP_FINISHED__ = false
    } catch (e) { /* noop */ }
  }
```

</details>

**依据 4 · 源码核查**：[test/smoke-splash.mjs:590-599](https://github.com/6shenhonghong9/dsh-startup-screen/blob/872ae017ff2183d195495b26111b61f518f7b420/test/smoke-splash.mjs#L590-L599)

现有新增断言用于对照方法。

<details>
<summary>查看原文（10行）</summary>

```text
  /* 第三方浮层：不糊、不改写 filter，并对外暴露配合点 */
  check('有 isForeignOverlay 判定', /function isForeignOverlay\(node\)/.test(src))
  check('支持 data-dsh-overlay 约定标记', /data-dsh-overlay/.test(src))
  check('fixed 且层级低于启动界面的按浮层处理', /position === 'fixed'/.test(src) && /z < 2147483000/.test(src))
  check('模糊循环里跳过第三方浮层', /if \(isForeignOverlay\(node\)\) continue/.test(src))
  check('启动期给 body 打标记', /setAttribute\('data-dsh-startup-running'/.test(src))
  check('收尾移除启动期标记', /removeAttribute\('data-dsh-startup-running'/.test(src))
  check('向浮层管理器登记启动界面', /window\.dshwRegisterMask\(root\)/.test(src))
  check('收尾注销登记', /typeof unregisterMask === 'function'\) unregisterMask\(\)/.test(src))
  check('创建时登记、finish 与 dispose 各撤销一次', /beginStartupExposure\(\)/.test(src) && (src.match(/endStartupExposure\(\)/g) || []).length >= 3)
```

</details>

#### 缺口

- 该动态对照未执行。
  **影响**：尚无真实组合兼容或次数证据。
  **进一步探讨**：以独立 fake manager 捕获每个生命周期的调用顺序，再在固定宿主复核。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

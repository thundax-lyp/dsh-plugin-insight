# DSH Boot Suite

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[5aa5cde](https://github.com/LeeRolling/dsh-boot-suite/tree/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9)

<!-- BEGIN META -->
[![GitHub ★ 212](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=212&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/LeeRolling/dsh-boot-suite) [![npm 30d 38,121](https://img.shields.io/static/v1?label=npm+30d&message=38%2C121&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-boot-suite) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-boot-suite)
<!-- END META -->

> **功能**：为 DSH 增加首屏动画与聊天壁纸，可在设置中配置。

> **亮点**：新增运行阶段止损，收窄主题观察并改进权限确认交互。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：计时器能否执行依赖事件循环，授权和主题效果都与宿主版本及其他插件有关。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 开机卡住时何时归还键鼠？](#detail-section-11)
  - [Q02 · 壁纸主题和其他外观插件如何并存？](#detail-section-12)
  - [Q03 · 新旧宿主如何处理插件路由，更新退出还有什么边界？](#detail-section-13)
  - [Q04 · 如何试用且能回到原生外观？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：想定制启动及聊天外观的用户希望仍能及时操作原生宿主。

使用 DSH 原生外观和立即可操作的首屏。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 片头 | 呈现定制素材 | 宿主及事件循环可运行 |
| 主题壁纸 | 个性化对话窗口 | 主题与其他插件可能影响 |
| 运行保护 | 条件满足时恢复交互 | 硬失效仍需核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 与浏览器 | 必需 | 首屏及设置 | 回原生外观 |
| 宿主授权服务 | 动态路由需要 | 读写受保护配置 | 检查宿主版本和失败状态 |
| 本地或已核对模板 | 对应外观需要 | 显示素材 | 不启用该模板 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 配置 | 使用者在隔离环境启用单项 | 首屏可点击 |
| 共存 | 切换深浅和打开其他外观 | 无持续卡顿 |
| 退出 | 停用并核对原生外观 | 原生界面正常 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 测试 profile 和素材 | 核对版本 | 安装未测 |
| 持续 | 视频或主题渲染资源 | 检查交互和可读性 | 资源用量未知 |
| 退出 | 保留原设置 | 检查更新、清理及恢复 | 实际未验证 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 外观 | 可配置启动及壁纸 | 个人审美与长期使用 |
| 交互 | 两类启动保护 | 组合和全部故障覆盖 |
| 共存 | 主题观察缩小 | 各模板和宿主实效 |

> **思考**：计时器能否执行依赖事件循环，授权和主题效果都与宿主版本及其他插件有关。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：新增运行阶段止损，收窄主题观察并改进权限确认交互。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

启动于不同阶段设定结束时点，主题观察只接相关属性，路由按宿主授权能力注册。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

计时器能否执行依赖事件循环，授权和主题效果都与宿主版本及其他插件有关。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

从隔离配置的单张壁纸和首屏交互开始。分别检查共存及停用。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认 2.16.13 到 2.16.18 的源码差异，实际浏览器、安装和回退未运行。

- 已检查：作者 README、包清单、源码路径 lib/splash.css、lib/splash.js、lib/client.js、CHANGELOG.md、lib/host-startup.js、lib/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的启动界面、主题和启动宿主授权，更新与真实兼容仅静态支持。未运行。
- 下一步：在独立环境对照原生界面，测单模板和共存、停用及至少一次启动异常。

**分析版本**

- **仓库**：[LeeRolling/dsh-boot-suite](https://github.com/LeeRolling/dsh-boot-suite)
- **版本号**：2.16.18（[固定提交 5aa5cde](https://github.com/LeeRolling/dsh-boot-suite/tree/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

限制主题副作用和实际可交互时间有望降低外观定制开销，须做组合对照。[Q04](#research-q04)

在独立环境对照原生界面，测单模板和共存、停用及至少一次启动异常。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 110 | 12689 | — | — | 194551 |
| .tsx | source | 19 | 1404 | 1242 | 86 | — |
| .ts | source | 4 | 216 | 165 | 17 | — |
| .mjs | source | 11 | 1590 | 1277 | 200 | — |
| .js | source | 18 | 14153 | 12088 | 1709 | — |
| .mjs | test | 17 | 5810 | 5006 | 475 | — |

</details>

**活跃度**

[![Issue 未关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/LeeRolling/dsh-boot-suite/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=5&color=737b86&logo=github)](https://github.com/LeeRolling/dsh-boot-suite/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/LeeRolling/dsh-boot-suite/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断固定更新的界面保护、插件共存及采用边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 开机卡住时何时归还键鼠？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

桌面使用者可以自定义首屏，但原生聊天须及时可操作。固定新版把黑幕改为透传鼠标，等待确认以捕获阶段监听 Enter 和空格。脚本入口 9 秒兜底覆盖早期未准备，运行阶段另设较大上限，至少 120 秒并随模板步数增长，到期执行结束或最小清理。计时器需要事件循环可运行；不能据上限推断任意冻结都能自动解除。与原生界面相比提供主题定制，也增加等待和兼容性成本。

#### 证据与依据

**依据 1 · 源码核查**：[lib/splash.css:160-170](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/splash.css#L160-L170)

黑幕层透传鼠标。

<details>
<summary>查看原文（11行）</summary>

```text
.dsu-black {
  position: absolute;
  inset: 0;
  background: #000;
  display: grid;
  place-items: center;
  z-index: 40;
  opacity: 1;
  /* 黑幕只负责遮画面，不参与交互；淡出到透明后也不许挡住下面的按钮 */
  pointer-events: none;
}
```

</details>

**依据 2 · 源码核查**：[lib/splash.js:586-601](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/splash.js#L586-L601)

早期加载计时路径。

<details>
<summary>查看原文（16行）</summary>

```text
  }

  /* 最后一道保险：无论前面哪一步抛异常，都不许把用户留在黑幕里 */
  setTimeout(function () {
    try {
      var r = document.getElementById(ROOT_ID)
      if (r && r.classList && r.classList.contains('dsu-boot')) {
        if (r.parentNode) r.parentNode.removeChild(r)
        document.documentElement.classList.remove('dsu-lock')
        if (document.body) document.body.style.overflow = ''
        window.__DSH_STARTUP_FAILED__ = true
        if (hardStopTimer) { clearTimeout(hardStopTimer); hardStopTimer = null }
      }
    } catch (e) { /* 兜底本身不许再抛 */ }
  }, 9000)

```

</details>

**依据 3 · 源码核查**：[lib/splash.js:917-939](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/splash.js#L917-L939)

运行阶段止损与结束异常降级。

<details>
<summary>查看原文（23行）</summary>

```text
  /* ── 硬止损（最后一道保险）─────────────────────────────────────────────
     9 秒那条只负责“splash.js 根本没跑起来”；一旦脚本开始跑，它会把
     dsu-boot 摘掉，所以启动后卡死那条旧兜底就失效了。这里单独挂一条
     与模板步数相关的上限：正常动画（默认约 16 秒）绝不会被误伤；真遇到
     未捕获的卡死，也最多等这么久就强制揭幕，不把用户永久锁在黑屏里。 */
  var HARD_STOP_MS = Math.max(120000, STEPS.length * 8000 + 30000)
  var hardStopTimer = null
  function hardStop() {
    hardStopTimer = null
    if (finished) return
    try {
      window.__DSH_STARTUP_FAILED__ = true
      diagRun('watchdog hard-stop after ' + HARD_STOP_MS + 'ms')
      finish()
    } catch (eHS) {
      /* finish 本身再出问题，就直接做最小限度的放行，绝不再抛 */
      try {
        if (root && root.parentNode) root.parentNode.removeChild(root)
        document.documentElement.classList.remove('dsu-lock')
        if (document.body) document.body.style.overflow = ''
      } catch (eHS2) { /* noop */ }
    }
  }
```

</details>

**依据 4 · 源码核查**：[lib/splash.js:1017-1044](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/splash.js#L1017-L1044)

捕获确认键并清除监听。

<details>
<summary>查看原文（28行）</summary>

```text
  function waitAction() {
    return new Promise(function (resolve) {
      if (skipped || !C.requireInteraction) return resolve()
      var done = false
      function fin() {
        if (done) return
        done = true
        cleanup()
        resolve()
      }
      function onKey(e) {
        if (e.key === 'Enter' || e.key === ' ' || e.key === 'Spacebar') { e.preventDefault(); fin() }
      }
      function onClick(e) { e.preventDefault(); fin() }
      function cleanup() {
        ui.btn.removeEventListener('click', onClick)
        ui.action.removeEventListener('click', onClick)
        document.removeEventListener('keydown', onKey, true)
        var i = waiters.indexOf(fin)
        if (i >= 0) waiters.splice(i, 1)
      }
      ui.btn.addEventListener('click', onClick)
      ui.action.addEventListener('click', onClick)
      /* 捕获阶段：DSH 的输入框/外壳有时会在冒泡到 document 前 stopPropagation，
         挂在冒泡阶段会收不到 Enter/Space，用户就会卡在“等待确认” */
      document.addEventListener('keydown', onKey, true)
      waiters.push(fin)
    })
```

</details>

**依据 5 · 源码核查**：[lib/splash.js:4073-4081](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/splash.js#L4073-L4081)

设置锁后启动运行阶段计时。

```text
  /* 锁滚动，动画期间不露出下面的应用 */
  document.documentElement.classList.add('dsu-lock')
  document.documentElement.style.overflow = 'hidden'
  if (document.body) document.body.style.overflow = 'hidden'
  setProgress(0.05)
  root.classList.remove('dsu-boot')
  /* 启动后的硬止损：与“脚本没跑起来”的 9 秒兜底分开，避免误伤正常长动画 */
  hardStopTimer = setTimeout(hardStop, HARD_STOP_MS)

```

#### 缺口

- 未验证真实桌面覆盖可否点击及最慢耗时。
  **影响**：某些挂起需要手动关闭。
  **进一步探讨**：在独立配置用本地素材验证点击、确认键和失效恢复。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 壁纸主题和其他外观插件如何并存？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

新版壁纸观察者只监听和主题相关属性，并在所需深浅主题未变时提前返回。真正的主题切换更新 class 与对比度。这样减少其他插件频繁改写 style 引发的回调；作者称特定组合曾形成循环，本轮未重现。导入的第三方 iframe 继续使用无同源权限的 sandbox；内置模板与其不同，属于不同信任输入。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:3088-3106](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/client.js#L3088-L3106)

主题属性过滤与按实际变化更新。

<details>
<summary>查看原文（19行）</summary>

```text
    /** 主题变化时只换主题 class（换纱换色）。观察者**只改 class**，绝不挂载/重挂任何层。 */
    function watchTheme(cfg) {
      if (observer || typeof MutationObserver === 'undefined') return
      observer = new MutationObserver(function () {
        if (!current) return
        var dark = looksDark()
        var want = dark ? 'dsh-cw-dark' : 'dsh-cw-light'
        /* v2.16.18：主题没变就直接 return。别在这里写 head/style 或扫全页，
           否则每次任意属性变化都会吵醒别的插件的全局观察者（同开卡死根因）。 */
        if (themeClass === want) return
        log('主题切换 →', dark ? '深色纱' : '白纱')
        setThemeClass(dark)
        /* 外观变了文字 token 也变；壁纸亮度和文字模式可能得跟着重算一次 */
        refreshContrast()
      })
      /* 只盯真正能表示外观的属性；style 等高频写入一律忽略。 */
      observer.observe(document.documentElement, { attributes: true, attributeFilter: ['class', 'data-ds-theme-source', 'data-ds-dark-theme'] })
      if (document.body) observer.observe(document.body, { attributes: true, attributeFilter: ['class', 'data-ds-dark-theme'] })
    }
```

</details>

**依据 2 · 源码核查**：[lib/splash.js:2038-2066](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/splash.js#L2038-L2066)

模板信任分类及回退仍 sandbox。

<details>
<summary>查看原文（29行）</summary>

```text
       - 用户目录里的模板（untrusted）→ sandbox（无 allow-same-origin），拿不到 DSH Cookie/同源数据
       - 插件自带模板（trusted）→ 不加 sandbox，保留原来的同源注入（样式/Esc/焦点）
       - token 申请失败时退回旧的 template-file 同源地址，避免插件故障时开机动画卡死 */
    var sessionP = fetch(DSU_ROUTE + '/frame-session', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ id: tpl.id })
    }).then(function (r) { return r.json() }).catch(function () { return { ok: false } })
    return sessionP.then(function (ts) {
      var sandboxed = false
      var frameSrc = ''
      if (ts && ts.ok === true && ts.token) {
        sandboxed = ts.untrusted === true
        frameSrc = DSU_ROUTE + '/template-frame/' + encodeURIComponent(ts.token) + '/' + entry + (C.bigfishForceEgg ? '?egg=1' : '')
      } else {
        /* F-04：能力会话失败时绝不能再退回“同源且无 sandbox”的旧地址——
           那会让用户模板拿到 DSH 同源权限。回退也强制 sandbox，宁可动画能力受限也不放行同源。 */
        diagRun('frame-session failed; fallback template-file (sandboxed)')
        sandboxed = true
        frameSrc = DSU_ROUTE + '/template-file/' + encodeURIComponent(tpl.id) + '/' + entry + (C.bigfishForceEgg ? '?egg=1' : '')
      }
      var wrap = document.createElement('div')
      wrap.setAttribute('data-dsh-iframe-template', tpl.id)
      wrap.style.cssText = 'position:fixed;inset:0;z-index:2147483647;background:#000;overflow:hidden'
      var frame = document.createElement('iframe')
      frame.setAttribute('allow', 'autoplay; fullscreen')
      frame.setAttribute('allowfullscreen', 'true')
      if (sandboxed) frame.setAttribute('sandbox', 'allow-scripts')
      frame.style.cssText = 'position:absolute;inset:0;width:100%;height:100%;border:0;background:#000;display:block'
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:1-7](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/CHANGELOG.md#L1-L7)

作者宣称修复组合反馈循环。

```text
## [2.16.18] — 2026-11-30

- 修复：与 dsh-any-background 0.5.1 同开时启动卡死。根因是主题观察者监听 html/body 的任意属性：第三方插件每次写 :root 的 style 都会触发 syncCaptionProbe 往 head 塞一个空 style；any-background 的全局 head 观察者又把这次 childList 变成一次全量 pass，继续写 :root，形成每秒数百次的死循环。现在只在主题真正变化时重测窗口按钮色，观察范围收窄到 class / data-ds-theme-source / data-ds-dark-theme。
- 回归：smoke-wallpaper-apply 新增 E2，断言「非主题属性变化不创建 style、不调 caption sync」，同时断言主题切换仍会触发一次。
- 版本 2.16.18，构建号 cw-84。

## [2.16.17] — 2026-11-28
```

#### 缺口

- 真实外观插件组合与资源波动未测。
  **影响**：主题仍可能在不同宿主有不一致表现。
  **进一步探讨**：对照单独及共存启动，再切浅深主题。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 新旧宿主如何处理插件路由，更新退出还有什么边界？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

当 connection 含 admit 且不再有旧 requestRejection，新版启动半侧用宿主 WebServer 授权：需要权限的动态路由标 required，明确分类的静态路由标 anonymous。旧宿主仍对动态路径保留旧信任检查，缺席时失败；该分支针对启动半侧，不能推断壁纸及所有宿主服务的权限一致。历史版本保留更新校验与回退，在新版发布说明中只有脚本兼容调整，当前未重跑。

#### 证据与依据

**依据 1 · 源码核查**：[lib/host-startup.js:367-403](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/host-startup.js#L367-L403)

根据宿主 API 能力选择授权，旧动态路径拒绝。

<details>
<summary>查看原文（37行）</summary>

```text
  /* DSH 0.2.3 起，connection 服务去掉了 requestRejection，改由 WebServer 的
     webserver/authorize 统一做 Host/Origin 与认证检查；插件路由通过 route.auth
     声明 anonymous / required 即可，不能再手写 requestRejection 栅栏。
     旧版 DSH（0.2.2 及以前）仍然只有 requestRejection，继续走原来的 fail-closed 包装。
     测试机 0.2.2-rc.3 + 运行时 0.2.3-alpha.2 就是“没有 requestRejection、有 admit”的组合，
     旧代码把缺 API 当成栅栏故障，导致 config/配音/第二幕视频全部 403。 */
  const connection = resolveConnection(ctx)
  const platformAuth = !!connection &&
    typeof connection.requestRejection !== 'function' &&
    typeof connection.admit === 'function'
  if (platformAuth) diag('trust guard delegated to webserver/authorize (0.2.3+ route auth)')

  /** 浏览器信任栅栏：仅旧版 DSH 使用。自定义路由必须过一遍，否则可被任意网页读写。
      fail-closed：栅栏自身出错、或宿主没有 connection 服务时一律拒绝，绝不“放行兜底”。 */
  function rejected(req, res) {
    let code = null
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
    } catch (err) { /* 响应对象已坏就放弃 */ }
    return true
```

</details>

**依据 2 · 源码核查**：[lib/host-startup.js:406-432](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/host-startup.js#L406-L432)

静态和动态注册路径。

<details>
<summary>查看原文（27行）</summary>

```text
  function registerRoute(route) {
    const inner = route && route.handler
    /* 0.2.3+：授权已下沉到 WebServer。动态路由显式 required；splash.js/css、
       音效等静态资源显式 anonymous（仍会过 Host/Origin 信任检查）。 */
    if (platformAuth) {
      const clean = Object.assign({}, route)
      const isStatic = clean.guard === false
      delete clean.guard
      clean.auth = isStatic ? 'anonymous' : 'required'
      return webServer.register(clean)
    }
    /* 旧版 DSH：静态资源（splash.js/css、音效）不碰用户数据，不挂信任栅栏：
       桌面端 0.2.2 的 connection 服务不可用时，栅栏 fail-closed 会把
       script 请求一起拒掉，表现为 failed to load /dsh-startup/splash.js。 */
    if (route && route.guard === false) {
      const clean = Object.assign({}, route)
      delete clean.guard
      return webServer.register(clean)
    }
    const wrapped = Object.assign({}, route, {
      handler: async (req, res) => {
        if (rejected(req, res)) return
        return inner(req, res)
      }
    })
    return webServer.register(wrapped)
  }
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:21-40](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/CHANGELOG.md#L21-L40)

作者记录新版授权和旧 PowerShell 更新脚本调整。

<details>
<summary>查看原文（20行）</summary>

```text

## [2.16.15] — 2026-11-24

- 修复（阻断）：DSH 0.2.3 起 connection 服务移除 requestRejection，旧信任栅栏把“缺 API”当成故障 fail-closed，导致设置页读配置 403、片头配音 403、第二幕视频 403 黑屏。现在检测到 0.2.3+ 时不再手写栅栏，改由 WebServer 的 webserver/authorize 授权：动态路由 auth:'required'，splash.js/css/音效等静态资源 auth:'anonymous'；Host/Origin 检查仍由平台执行。旧版 DSH 继续走原 requestRejection 路径。
- 修复：更新器 PowerShell 注释误用 C 风格 /* ... */，Windows PowerShell 5.1 报 CommandNotFoundException；改为 # 注释，DryRun 的 stderr 增加回归断言（smoke-update-dryrun.mjs）。
- 2.16.14 候选包在独立测试机复测未通过（第 3、10 项失败），该候选包与测试 MD 作废，未发布 GitHub Release / npm。
- 版本 2.16.15，构建号 cw-81。

## [2.16.14] — 2026-11-24（未发布）

- 性能：聊天区/侧栏/标题栏的对比度刷新不再每 1.5 秒对整棵子树重加 class；侧栏/标题栏根节点找到后缓存，元素断开才重找，连续未找到时 3 秒内不重复全页扫描（#11）。
- 性能：开机动画两幕播放期间暂停聊天壁纸的对比度扫描，片头结束后补一次，减少片头掉帧。
- 聊天背景文字阴影默认关闭；开启时只保留单层轻微阴影，去掉 10px 大模糊层（#11）。
- 更新器 `-DryRun` 只做校验，不修改文件、不等待退出、不启动 DSH；SHA-256 计算在旧 PowerShell 下用 .NET 兜底；打包前清理 package.json BOM。
- 本版未包含 #10（fnOS 子路径）与 #8/#9。
- 版本 2.16.14，构建号 cw-80。

## [2.16.13] — 2026-11-12

- 修复 2.16.12 的版本兜底常量未同步（FALLBACK_VERSION 仍是 2.16.11），CI 版本一致性测试失败；同步到 2.16.13。
```

</details>

#### 缺口

- 未实际运行新旧宿主或更新。
  **影响**：仍可能遇到插件部署或回退失败。
  **进一步探讨**：在独立 profile 先查静态资源和授权界面，再演练停用。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何试用且能回到原生外观？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

适合明确想定制启动或背景的个人用户。先在独立 profile 用一张本地图片，逐项试壁纸和短片头，记录可操作首屏所需时间、按键或按钮失败和深浅主题变化。再单独验证与现有外观插件共存及退出后的原生启动。与原生外观比较，若降低可读性、阻挡交互或退出成本高，则停用该增强。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:17-27](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/index.js#L17-L27)

壁纸与动画各自的启动入口。

<details>
<summary>查看原文（11行）</summary>

```text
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
}
```

</details>

**依据 2 · 源码核查**：[lib/client.js:3088-3106](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/client.js#L3088-L3106)

观测主题变化的实际边界。

<details>
<summary>查看原文（19行）</summary>

```text
    /** 主题变化时只换主题 class（换纱换色）。观察者**只改 class**，绝不挂载/重挂任何层。 */
    function watchTheme(cfg) {
      if (observer || typeof MutationObserver === 'undefined') return
      observer = new MutationObserver(function () {
        if (!current) return
        var dark = looksDark()
        var want = dark ? 'dsh-cw-dark' : 'dsh-cw-light'
        /* v2.16.18：主题没变就直接 return。别在这里写 head/style 或扫全页，
           否则每次任意属性变化都会吵醒别的插件的全局观察者（同开卡死根因）。 */
        if (themeClass === want) return
        log('主题切换 →', dark ? '深色纱' : '白纱')
        setThemeClass(dark)
        /* 外观变了文字 token 也变；壁纸亮度和文字模式可能得跟着重算一次 */
        refreshContrast()
      })
      /* 只盯真正能表示外观的属性；style 等高频写入一律忽略。 */
      observer.observe(document.documentElement, { attributes: true, attributeFilter: ['class', 'data-ds-theme-source', 'data-ds-dark-theme'] })
      if (document.body) observer.observe(document.body, { attributes: true, attributeFilter: ['class', 'data-ds-dark-theme'] })
    }
```

</details>

**依据 3 · 源码核查**：[lib/splash.js:917-939](https://github.com/LeeRolling/dsh-boot-suite/blob/5aa5cde893e7abc0fe4e38fde6eeb176da580cb9/lib/splash.js#L917-L939)

停止条件与最小清理。

<details>
<summary>查看原文（23行）</summary>

```text
  /* ── 硬止损（最后一道保险）─────────────────────────────────────────────
     9 秒那条只负责“splash.js 根本没跑起来”；一旦脚本开始跑，它会把
     dsu-boot 摘掉，所以启动后卡死那条旧兜底就失效了。这里单独挂一条
     与模板步数相关的上限：正常动画（默认约 16 秒）绝不会被误伤；真遇到
     未捕获的卡死，也最多等这么久就强制揭幕，不把用户永久锁在黑屏里。 */
  var HARD_STOP_MS = Math.max(120000, STEPS.length * 8000 + 30000)
  var hardStopTimer = null
  function hardStop() {
    hardStopTimer = null
    if (finished) return
    try {
      window.__DSH_STARTUP_FAILED__ = true
      diagRun('watchdog hard-stop after ' + HARD_STOP_MS + 'ms')
      finish()
    } catch (eHS) {
      /* finish 本身再出问题，就直接做最小限度的放行，绝不再抛 */
      try {
        if (root && root.parentNode) root.parentNode.removeChild(root)
        document.documentElement.classList.remove('dsu-lock')
        if (document.body) document.body.style.overflow = ''
      } catch (eHS2) { /* noop */ }
    }
  }
```

</details>

#### 缺口

- 无实测首次可交互时间及 CPU 代价。
  **影响**：个人感受和宿主配置可能使收益为负。
  **进一步探讨**：隔离配置对照原生启动、失败与停用各一轮。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

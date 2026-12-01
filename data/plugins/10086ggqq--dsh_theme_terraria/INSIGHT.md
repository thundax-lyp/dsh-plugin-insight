# DSH Terraria 主题

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[27f64d5](https://github.com/10086ggqq/dsh_theme_terraria/tree/27f64d5c86ef150390c4c937c3850534dede36e6)

<!-- BEGIN META -->
[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/10086ggqq/dsh_theme_terraria) [![npm 30d 459](https://img.shields.io/static/v1?label=npm+30d&message=459&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-theme-terraria) [![最新发布 2026-10-18](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-18&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-theme-terraria)
<!-- END META -->

> **功能**：为 DSH 提供 Terraria 风格的浏览器前端与桌面注入皮肤、像素字体和交互反馈。

> **亮点**：[Q01](#research-q01) 同一 bundle 覆盖浏览器和桌面两种机制。[Q02](#research-q02) 桌面有主题页预检与保留官方界面的分支。

> **主要限制**：[Q02](#research-q02) 浏览器依赖宿主内部解析器，升级后可能失效。[Q03](#research-q03) 分发与可用性仍须实际核对。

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
  - [Q01 · 安装主题以后，浏览器与桌面分别如何得到界面？](#detail-section-11)
  - [Q02 · 资源预检失败或宿主升级后怎样回退？](#detail-section-12)
  - [Q03 · 资源与可访问性可以从源码确认到什么程度？](#detail-section-13)
  - [Q04 · 值不值得用全套主题替代官方前端？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：DSH 个人用户希望切换像素主题，同时保留原会话和常用操作。

原 DSH 界面与主题配置。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 浏览器前端 | 切换主题界面 | 依赖官方内部入口 |
| 桌面注入 | 叠加皮肤与预检 | 取决于宿主注入服务 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH WebApp | 必需 | 替换浏览前端 | 无法确认挂载 |
| 宿主索引注入 | 桌面需要 | 注入皮肤脚本 | 维持原界面 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 确认 | 用户选择临时 profile | 原界面可回退 |
| 回读 | 用户对照基础动作 | 有差异则切回原界面 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次 | 主题资源和宿主 | 核对版本 | 工时未知 |
| 持续 | 渲染与资源加载 | 检查键盘和视觉 | 资源未测 |
| 恢复 | 原 profile | 切回旧界面 | 时长待查 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 外观 | 两套加载路径 | 实际视觉与可访问性 |
| 恢复 | 桌面预检失败走保留分支 | 浏览器实际切回 |

> **思考**：[Q02](#research-q02) 浏览器依赖宿主内部解析器，升级后可能失效。[Q03](#research-q03) 分发与可用性仍须实际核对。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 同一 bundle 覆盖浏览器和桌面两种机制。[Q02](#research-q02) 桌面有主题页预检与保留官方界面的分支。

桌面预检与浏览器替换的恢复边界不同，需按实际分支判断。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 浏览器依赖宿主内部解析器，升级后可能失效。[Q03](#research-q03) 分发与可用性仍须实际核对。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先观察固定版本及回退路径，只在临时 profile 收集用户交互证据。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持两端接线和预检。视觉、各项操作和兼容未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、index.js、skin/terraria.js、package.json、README.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：读根模块、页面预检和资源范围，保留视觉与素材授权问题。
- 下一步：未使用目标代码、界面或任何游戏素材。

**分析版本**

- **仓库**：[10086ggqq/dsh_theme_terraria](https://github.com/10086ggqq/dsh_theme_terraria)
- **版本号**：0.2.8（[固定提交 27f64d5](https://github.com/10086ggqq/dsh_theme_terraria/tree/27f64d5c86ef150390c4c937c3850534dede36e6)）
- **版本日期**：2026-10-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 同条件比较原界面与主题，验证能否保持全部基础操作。

未使用目标代码、界面或任何游戏素材。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 676 | 393 | 246 | — |
| .md | source | 2 | 836 | — | — | 15171 |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-01），可前往 [GitHub Issues](https://github.com/10086ggqq/dsh_theme_terraria/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查浏览器和桌面两种主题路径，判断兼容、恢复、可用性及采用成本。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 安装主题以后，浏览器与桌面分别如何得到界面？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

喜欢像素风的个人 DSH 用户可通过同一个 bundle改变外观。补丁禁用 stock web-runtime 并挂主题模块。浏览器路径载入官方 WebApp 模块并使其内部解析器指向主题 HTML；桌面路径通过索引注入样式和脚本。相对逐项调原界面 CSS，多了完整替换与桌面皮肤两个入口。合格结果不仅是有新外观，还需保留会话、设置和关键操作。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:25-36](https://github.com/10086ggqq/dsh_theme_terraria/blob/27f64d5c86ef150390c4c937c3850534dede36e6/cordis.patch.yml#L25-L36)

替换 runtime 行并沿用宿主启动字段。

<details>
<summary>查看原文（12行）</summary>

```text
- id: web-runtime
  disabled: true

- insert:
    - id: terraria-theme
      name: dsh-theme-terraria
      inject: [webStartup]
      config:
        openBrowser: !!js ctx.webStartup.openBrowser
        printUrl: true
        surfaceContext: true
        trustedHosts: !!js ctx.webStartup.trustedHosts
```

</details>

**依据 2 · 源码核查**：[index.js:408-425](https://github.com/10086ggqq/dsh_theme_terraria/blob/27f64d5c86ef150390c4c937c3850534dede36e6/index.js#L408-L425)

注入样式、配置和脚本。

<details>
<summary>查看原文（18行）</summary>

```text
function injectionRows(ctx) {
  const rows = []
  if (skinEnabled()) {
    try {
      rows.push({ kind: 'style', text: readFileSync(SKIN_STYLESHEET, 'utf8') })
    } catch (error) {
      warnOnce(ctx, 'css', `dsh-theme-terraria: cannot read ${SKIN_STYLESHEET}: ${String(error)}`)
    }
  }
  rows.push({
    kind: 'global',
    name: '__TERRARIA_THEME__',
    value: { themeUrl: `${ASSET_ROUTE}/${THEME_ALIAS}`, takeover: standaloneEnabled() },
  })
  /* 登录角色不再走索引注入：注入值在应用启动时就固定了，而账号状态是随时会
     变的。页面改为按需 GET `/terraria/account`（见 ACCOUNT_ALIAS）。 */
  rows.push({ kind: 'script-src', placement: 'body', src: `${ASSET_ROUTE}/${SKIN_SCRIPT}` })
  return rows
```

</details>

**依据 3 · 源码核查**：[index.js:443-471](https://github.com/10086ggqq/dsh_theme_terraria/blob/27f64d5c86ef150390c4c937c3850534dede36e6/index.js#L443-L471)

资源、索引和官方 Host 入口接线。

<details>
<summary>查看原文（29行）</summary>

```text
export async function apply(ctx, config) {
  // 账号状态：后台刷新 + 定时重算，注入行只读快照（同步渲染不能等待）。
  refreshAccountStatus(ctx, true)
  watchAccountStatus(ctx)
  // 注入层：资源路由（含主题页别名）+ 索引注入行。放在委托之前，任何一侧失败都不影响另一侧。
  ctx.inject(['webServer'], (webCtx) => {
    webCtx.effect(
      () => webCtx.webServer.register({ kind: 'prefix', path: ASSET_ROUTE, handler: (req, res) => serveAsset(req, res, webCtx) }),
      'terraria-theme: theme assets',
    )
    webCtx.effect(
      () => webCtx.on('webserver/index-inject', (table) => {
        // 每次渲染都顺手催一次刷新：两次页面载入之间换了登录状态，也能在本次注入里反映。
        refreshAccountStatus(ctx)
        table.push(...injectionRows(webCtx))
      }),
      'terraria-theme: index injection',
    )
  })

  const entry = resolveWebAppEntry(ctx)
  // Import through an absolute file URL so the peer loads regardless of where
  // this theme package physically sits.
  const WebApp = await import(pathToFileURL(entry).href)
  if (typeof WebApp.internals?.resolveDistIndex !== 'function') {
    throw new Error('dsh-theme-terraria: @deepseek-ai/dsh-web-app does not expose internals.resolveDistIndex; the theme needs a dsh version providing it')
  }
  WebApp.internals.resolveDistIndex = () => THEME_DIST_INDEX
  ctx.plugin(WebApp, config)
```

</details>

#### 缺口

- 两种界面的真实渲染及原生功能未测
  **影响**：不能把浏览器结果外推桌面
  **进一步探讨**：以临时 profile 比较原界面和两种主题路径的同一合成会话

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 资源预检失败或宿主升级后怎样回退？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

桌面注入脚本先读取本地偏好和主题页面，响应不可用或不符合预期时保留官方界面与已注入皮肤，并显示返回提示。浏览器路径则要求官方包暴露特定内部接口；缺接口时会报错，不能从桌面预检推出整个 Host 自动回退。版本未确认先保留原 profile，并在确认恢复后再扩大使用。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:463-471](https://github.com/10086ggqq/dsh_theme_terraria/blob/27f64d5c86ef150390c4c937c3850534dede36e6/index.js#L463-L471)

依赖官方内部 dist 解析器。

```text
  const entry = resolveWebAppEntry(ctx)
  // Import through an absolute file URL so the peer loads regardless of where
  // this theme package physically sits.
  const WebApp = await import(pathToFileURL(entry).href)
  if (typeof WebApp.internals?.resolveDistIndex !== 'function') {
    throw new Error('dsh-theme-terraria: @deepseek-ai/dsh-web-app does not expose internals.resolveDistIndex; the theme needs a dsh version providing it')
  }
  WebApp.internals.resolveDistIndex = () => THEME_DIST_INDEX
  ctx.plugin(WebApp, config)
```

**依据 2 · 源码核查**：[skin/terraria.js:151-178](https://github.com/10086ggqq/dsh_theme_terraria/blob/27f64d5c86ef150390c4c937c3850534dede36e6/skin/terraria.js#L151-L178)

预检与保留原界面分支。

<details>
<summary>查看原文（28行）</summary>

```text
  async function takeover() {
    if (takeoverDisabled()) {
      note({ step: 'disabled', reason: CONFIG.takeover === false ? 'host-env' : 'localStorage' })
      showChip('已切回官方界面 · 点击重新进入泰拉瑞亚主题（Alt+T）')
      return false
    }
    let html
    try {
      const response = await fetch(THEME_URL, { cache: 'no-store' })
      if (!response.ok) throw new Error(`HTTP ${String(response.status)}`)
      const type = response.headers.get('content-type') ?? ''
      if (!type.includes('text/html')) throw new Error(`content-type ${type}`)
      html = await response.text()
    } catch (error) {
      note({ step: 'precheck', ok: false, error: String(error) })
      console.warn('terraria: 主题页不可用，保留官方界面 + 像素皮肤', error)
      showChip('主题页不可用（详见 localStorage["terraria.inject"]）· 点击重试')
      return false
    }
    if (!html.includes('id="screen-title"')) {
      note({ step: 'precheck', ok: false, error: 'marker-missing', bytes: html.length })
      console.warn('terraria: 主题页内容不符合预期，保留官方界面 + 像素皮肤')
      showChip('主题页内容不符合预期 · 点击重试')
      return false
    }
    note({ step: 'navigate', ok: true, bytes: html.length })
    location.replace(themeHref())
    return true
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:21-30](https://github.com/10086ggqq/dsh_theme_terraria/blob/27f64d5c86ef150390c4c937c3850534dede36e6/cordis.patch.yml#L21-L30)

作者声明的 bundle 移除回复路径。

<details>
<summary>查看原文（10行）</summary>

```text
#
# Remove this bundle from the profile to fall back to the stock frontend
# everywhere.

- id: web-runtime
  disabled: true

- insert:
    - id: terraria-theme
      name: dsh-theme-terraria
```

</details>

#### 缺口

- 移除后官方页面和设置是否恢复未运行
  **影响**：升级失败可能中断 Web 入口
  **进一步探讨**：在隔离环境比较切换前后进程回执和旧会话可见性

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 资源与可访问性可以从源码确认到什么程度？

**研究主题**：缺陷与关键质疑、工程质量与复用、效果与总成本、依赖、兼容与流程

#### 完整回答

服务从指定目录解析文件，做路径规范化、根前缀和实体类型检查。包清单列出 Web 与 skin 路径，但这些声明不证明分发内容完整、资源版权或网络部署安全。作者列出听觉开关、表单和容错举措，仍需用真实界面核对；像素风、动效、音频有维护与使用成本。这里只研究主题接线，不归纳游戏素材或复制视觉。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:310-324](https://github.com/10086ggqq/dsh_theme_terraria/blob/27f64d5c86ef150390c4c937c3850534dede36e6/index.js#L310-L324)

资源路径筛选。

<details>
<summary>查看原文（15行）</summary>

```text
function resolveAsset(name) {
  if (name === '' || name.includes('\0')) return undefined
  const normalized = name.replaceAll('\\', '/')
  if (normalized.split('/').includes('..')) return undefined
  for (const root of ASSET_ROOTS) {
    const target = resolve(root, normalized)
    // 根目录来自 new URL('./x/', import.meta.url)，一律带尾部分隔符。
    if (!target.startsWith(root)) continue
    try {
      if (statSync(target).isFile()) return target
    } catch {
      /* 这个根目录里没有：继续下一个 */
    }
  }
  return undefined
```

</details>

**依据 2 · 源码核查**：[package.json:13-18](https://github.com/10086ggqq/dsh_theme_terraria/blob/27f64d5c86ef150390c4c937c3850534dede36e6/package.json#L13-L18)

发布文件范围。

```text
  "files": [
    "index.js",
    "cordis.patch.yml",
    "web",
    "skin"
  ],
```

**依据 3 · 作者声明**：[README.md:338-343](https://github.com/10086ggqq/dsh_theme_terraria/blob/27f64d5c86ef150390c4c937c3850534dede36e6/README.md#L338-L343)

作者声明的听觉与交互护栏。

```text
### 可访问性护栏

- **对比度**：全部正文为深底浅字（`#f4f3e6` 级别羊皮纸白 on `#2e3692` 深蓝），关键操作（发送/保存）用金色按钮强调；
- **听觉可关**：音效系统整体开关，不强制听觉反馈；
- **审批护栏**：工具默认手动确认——危险操作弹出审批石板需要人点头，自动允许是显式 opt-in 且按钮上带「谨慎使用」警告；
- **容错降级**：IndexedDB 不可用时视频壁纸静默退回静态壁纸；WebSocket 断线自动重连并明确告知状态；所有 RPC 失败都有 toast 提示而非静默吞错。
```

#### 缺口

- 可访问性与素材使用授权未独立核对
  **影响**：不能据源码验收视觉、声音与分发
  **进一步探讨**：先检查目标使用范围，再由授权用户用键盘和静音设置回读关键操作

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 值不值得用全套主题替代官方前端？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

可用同一合成会话、同一宿主版本比较原界面和主题：完成模型切换、发消息、启停声音以及回退，量化可见状态、键盘完成率、实际恢复时间和人工操作。待验证假设是全套视觉能增加用户喜好，但可能因版本变化使某些入口无法使用。若固有窗口或键盘操作不可核对，应保留官方前端。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:28-35](https://github.com/10086ggqq/dsh_theme_terraria/blob/27f64d5c86ef150390c4c937c3850534dede36e6/package.json#L28-L35)

声明所需宿主 Web 包。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  },
  "peerDependencies": {
    "@deepseek-ai/dsh-web-app": ">=0.1.0-rc.5"
  },
```

**依据 2 · 源码核查**：[skin/terraria.js:151-178](https://github.com/10086ggqq/dsh_theme_terraria/blob/27f64d5c86ef150390c4c937c3850534dede36e6/skin/terraria.js#L151-L178)

预检和切回入口。

<details>
<summary>查看原文（28行）</summary>

```text
  async function takeover() {
    if (takeoverDisabled()) {
      note({ step: 'disabled', reason: CONFIG.takeover === false ? 'host-env' : 'localStorage' })
      showChip('已切回官方界面 · 点击重新进入泰拉瑞亚主题（Alt+T）')
      return false
    }
    let html
    try {
      const response = await fetch(THEME_URL, { cache: 'no-store' })
      if (!response.ok) throw new Error(`HTTP ${String(response.status)}`)
      const type = response.headers.get('content-type') ?? ''
      if (!type.includes('text/html')) throw new Error(`content-type ${type}`)
      html = await response.text()
    } catch (error) {
      note({ step: 'precheck', ok: false, error: String(error) })
      console.warn('terraria: 主题页不可用，保留官方界面 + 像素皮肤', error)
      showChip('主题页不可用（详见 localStorage["terraria.inject"]）· 点击重试')
      return false
    }
    if (!html.includes('id="screen-title"')) {
      note({ step: 'precheck', ok: false, error: 'marker-missing', bytes: html.length })
      console.warn('terraria: 主题页内容不符合预期，保留官方界面 + 像素皮肤')
      showChip('主题页内容不符合预期 · 点击重试')
      return false
    }
    note({ step: 'navigate', ok: true, bytes: html.length })
    location.replace(themeHref())
    return true
```

</details>

#### 缺口

- 无本次视觉与流程实测
  **影响**：不能判断真实体验或兼容
  **进一步探讨**：先用非生产配置核对退出及原功能

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

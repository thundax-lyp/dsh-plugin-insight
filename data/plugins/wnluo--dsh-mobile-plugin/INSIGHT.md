# DSH 移动端插件

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[aa65d3c](https://github.com/WNLUO/dsh-mobile-plugin/tree/aa65d3c2a38d3f742240da6908f2d344f5d31d40)

<!-- BEGIN META -->
[![GitHub ★ 475](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=475&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WNLUO/dsh-mobile-plugin) [![npm 30d 485,479](https://img.shields.io/static/v1?label=npm+30d&message=485%2C479&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile-plugin) [![最新发布 2026-11-28](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-28&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile-plugin)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供手机配对、会话接续和多线路连接，并在电脑上管理线路与设备授权。

> **亮点**：[Q01](#research-q01) 确认宿主保留原会话，手机侧通过独立动作接口接续。[Q03](#research-q03) 显示消息 ID 贯穿发送与宿主历史，最近设备动作还有单独的成功记账。

> **主要限制**：[Q02](#research-q02) 的管理面依赖外层访问边界。[Q04](#research-q04) 表明二维码勾选和关闭局域网发现分别改变票据预览和广播范围，管理员仍须核对实际监听和远端路径。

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
  - [Q01 · 插件怎样把手机接到桌面原会话？](#detail-section-11)
  - [Q02 · 移动 API 与管理面各由什么保护？](#detail-section-12)
  - [Q03 · 手机重试时如何知道已送达，怎样解释最近活动？](#detail-section-13)
  - [Q04 · 选线、发现和隧道换代的变化如何影响成本？](#detail-section-14)
  - [Q05 · 何时应试、何时停止，如何降低故障中的盲重试？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有 DSH 桌面会话、经常离开电脑的操作者，可通过已配对手机接续非敏感消息，再到桌面核对同一条记录。

手机浏览器打开桌面页面或等待回到电脑也能处理同一任务。手机专用接口增加配对后操作和回执查询，前提是部署与接收方均获授权。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 设备配对与权限 | 允许手机在指定范围操作 | 需管理员核对管理面与网络边界 |
| 会话接续与回查 | 发送并核对同一消息 ID | 回查窗口有界，跨重启去重未确认 |
| 线路发现与选择 | 在已批准的线路上建立连接 | 二维码内容、广播及实际监听分别受控 |
| 设备撤销 | 取消授权和尝试关闭已有流 | 远端撤销结果须独立核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 webServer | 桌面入口必需 | 注册宿主和移动 API | 缺服务时入口等待 |
| 支持移动协议的客户端和设备许可 | 手机操作必需 | 配对和授权 | 认证或权限失败时拒绝 |
| 会话网关 | 发送和历史必需 | 连接原会话 | 路由可见仍可能无法发送 |
| 可信管理面与预先允许的网络路径 | 部署必需 | 限制配置、配对和控制 | 边界无法确认时暂停使用 |
| 外部中转或隧道 | 按线路选择 | 跨网络连接 | 凭据、可达与运营方条件均需确认 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核对 | 管理员确认固定宿主、手机包和网络边界 | 仅授权操作者能够管理 |
| 连接 | 操作者使用批准的线路配对手机 | 权限与测试任务相符 |
| 验收 | 手机发送公开样例并在桌面回查 | 同一消息进入历史，失败则回到桌面核对 |
| 退出 | 撤销手机并分别检查活动流和线路 | 仍可接入则暂停新增入口 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主、手机及线路成本依环境 | 核验包、管理面、权限与配对 | 配置用时未知 |
| 持续使用 | 模型、网络及隧道按所选服务 | 维护线路、凭据和版本 | 量化成本未知 |
| 失败恢复 | 可能重复调用或占用测试资源 | 核查会话收件和换代状态 | 耗时与重试频率未知 |
| 退出 | 既有宿主仍提供桌面操作 | 分线路撤销并验证断流 | 中转状态须另查 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 接续桌面消息 | 通过宿主会话提交与按 ID 回查 | 实际办结率及跨重启重复情况 |
| 查看设备最近动作 | 符合条件的成功动作写入设备记录 | 实际客户端对状态的理解 |
| 调整发现与候选地址 | 二维码内容与广播为独立选项 | 实际远端可达和部署范围 |
| 撤销 | 本地与中转分开处理 | 真实旧连接何时全部退出 |

> **思考**：[Q02](#research-q02) 的管理面依赖外层访问边界。[Q04](#research-q04) 表明二维码勾选和关闭局域网发现分别改变票据预览和广播范围，管理员仍须核对实际监听和远端路径。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 确认宿主保留原会话，手机侧通过独立动作接口接续。[Q03](#research-q03) 显示消息 ID 贯穿发送与宿主历史，最近设备动作还有单独的成功记账。

[Q01](#research-q01) 的常驻路由调度降低实现换代时同时注册的冲突。[Q03](#research-q03) 用消息 ID 保持重投与回查的关联。 [Q04](#research-q04) 把广播开关、临时兜底和命名隧道拆开，状态各有不同来源。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的管理面依赖外层访问边界。[Q04](#research-q04) 表明二维码勾选和关闭局域网发现分别改变票据预览和广播范围，管理员仍须核对实际监听和远端路径。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 建议先核定控制面的访问边界。在隔离工作区内验收一条公开消息和一次设备撤销。状态不明、重复或仍可访问时停用手机线路，回到桌面。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持插件挂载、按设备授权、会话回查和配置项的机制判断。跨网可达、真实断流恢复和未验证状态设计的效果仍需分别确认。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、lib/index.js、lib/impl.js、README.md、lib/routes/mobile-api.js、lib/mobile/guarded.js、lib/http/routing.js、lib/mobile/session-send.js、lib/mobile/session-delivery.js、lib/mobile/activity.cjs、React/src/components/PairingCard.tsx、lib/relay/config-store.js、lib/sidecar-facade-worker.cjs、lib/cloudflared/wiring.cjs、lib/cloudflared-named/wiring.cjs、lib/routes/control-plane.js、lib/client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定根插件及题内材料。独立客户端、远端运营方、实际安装包、全部新增路由、宿主外层认证与密码学未完成验收。
- 下一步：在隔离的授权环境进行公开样例往返、宿主重载、历史回查和渠道逐一撤销。以重新连接能否被拒及历史确切状态为验收证据。

**分析版本**

- **仓库**：[WNLUO/dsh-mobile-plugin](https://github.com/WNLUO/dsh-mobile-plugin)
- **版本号**：0.5.145（[固定提交 aa65d3c](https://github.com/WNLUO/dsh-mobile-plugin/tree/aa65d3c2a38d3f742240da6908f2d344f5d31d40)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 的未验证设想，是把接收、可回查、旧流关闭和远端撤销回执拆成独立状态，在失败后显式指向待确认的一项。

在隔离的授权环境进行公开样例往返、宿主重载、历史回查和渠道逐一撤销。以重新连接能否被拒及历史确切状态为验收证据。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 44 | 4557 | — | — | 83789 |
| .js | source | 234 | 66483 | 44881 | 17865 | — |
| .mjs | source | 21 | 4471 | 3340 | 815 | — |
| .cjs | source | 128 | 26678 | 19194 | 6024 | — |
| .cjs | test | 379 | 95280 | 77735 | 10835 | — |
| .tsx | source | 51 | 10986 | 8568 | 1887 | — |
| .ts | source | 39 | 14574 | 12864 | 1417 | — |
| .mjs | test | 2 | 563 | 453 | 68 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 36](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=36&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+created%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z) [![近30天关闭 36](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=36&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-10-31T07%3A40%3A10.738Z..2026-11-30T07%3A40%3A10.738Z)



统计日期：2026-11-30。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：哪些经授权的桌面会话任务可以交给手机，如何证明操作已提交、权限可收回，以及升级后连接仍满足边界？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 插件怎样把手机接到桌面原会话？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

使用 DSH 电脑会话的操作者可通过配对手机继续处理同一会话，代表性结果是宿主历史出现同一条手机消息。组合补丁按包名插入根包，入口依赖 webServer。常驻入口把服务器注册交给运行时调度，再由实现代注册移动端路由。这里保存的是宿主接线和换代分发，消息正文仍由宿主会话 API 持有。对照手机直接访问桌面网页，专用移动端为会话操作提供单独的授权和回复核对入口，但需要实际支持移动协议的客户端与能提供会话 RPC 的宿主。独立无头启动只作为包内另一入口保留。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:19-21](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/cordis.patch.yml#L19-L21)

固定补丁插入根包

```text
- insert:
    - id: dsh-mobile
      name: 'dsh-mobile-plugin'
```

**依据 2 · 源码核查**：[package.json:7-20](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/package.json#L7-L20)

宿主版本声明与根、客户端导出

<details>
<summary>查看原文（14行）</summary>

```text
  "engines": {
    "dsh": ">=0.2.0-0"
  },
  "type": "module",
  "main": "lib/index.js",
  "bin": {
    "dsh-mobile-plugin": "host.js",
    "dsh-mobile-plugin-pair": "lib/cli/pair.cjs"
  },
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./locale/*.json": "./locale/*.json",
    "./package.json": "./package.json"
```

</details>

**依据 3 · 源码核查**：[lib/index.js:165-176](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/index.js#L165-L176)

服务器路由委托给常驻派发

<details>
<summary>查看原文（12行）</summary>

```text
  ctx.effect(() => {
    const server = ctx.webServer
    const outer = server?.register
    const outerUpgrade = server?.registerUpgrade
    if (typeof outer !== 'function') return () => {}
    // 把真实服务器交给运行时做蓝绿分发：代注册的路由登记进分发表、由稳定分派器转发，换代时
    // 原子切换、不产生路由空窗、也不会撞 duplicate route。外壳自己的路由（非装载期）直挂。
    runtime.installDispatch(server, outer, outerUpgrade)
    const wrapper = function register(route) {
      return runtime.registerRoute(route, outer, this)
    }
    server.register = wrapper
```

</details>

**依据 4 · 源码核查**：[lib/impl.js:813-826](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/impl.js#L813-L826)

实现代向移动路由注入运行依赖

<details>
<summary>查看原文（14行）</summary>

```text
  mount('移动端路由', () => registerMobileRoutes({
    registerRoute,
    // 同一份诊断的第二个出口（总控转达的「请自检」）：拿到实例就接到上面那个取值器上。
    bindRelayControl: (handlers) => { relayDiagnosticsOf = handlers && typeof handlers.diagnostics === 'function' ? handlers.diagnostics : null },
    remoteComputers,
    // 直连隧道：已配对的手机走这条拿到自己的入口地址，不用重新扫码。
    tailcat,
    // 点对点隧道：会合那一步（手机报上候选、这里把它拉起来并回自己的候选）。
    p2p,
    // Cloudflare 兜底隧道：`/status` 心跳里那一格取的就是它的 `status()`（与面板
    // `/api/relay/status` 同一个取值器）。少了这一格，手机永远按「没有这条线路」画。
    cloudflare,
    // Cloudflare 命名隧道：与上面那格并列，面板/心跳都能取到（见 wiring.cjs）。
    cloudflareNamed,
```

</details>

**依据 5 · 作者声明**：[README.md:91-95](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/README.md#L91-L95)

作者描述桌面安装和手机配对

```text
装好手机 App 只是第一步，插件装在这边才算接通。

在 DeepSeek Harness 的 **设置 → 插件** 里搜索并安装 `dsh-mobile-plugin` 进行安装，然后打开 **设置 → 移动端 → 打开配置页面** 做配对。配对二维码、当前监听地址和中转状态都在那一页，手机上的所有功能都从这页开始。插件会自动更新，通常更新后不用重启 DeepSeek Harness。

想在没有屏幕的服务器上跑，见 [无头部署与配置接口](docs/headless-deploy.md)，本机接口、移动 API 和会话清理的说明都在那里。
```

#### 缺口

- 未验证固定手机安装包及 DSH 宿主组合
  **影响**：不能从桌面注册推断手机实用性
  **进一步探讨**：在隔离的测试 profile 核对同一会话的预期消息和退出

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 移动 API 与管理面各由什么保护？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

受守卫的移动路由先校验设备授权，再检查对应动作权限，未登记动作默认拒绝；已经绑定设备密钥的会话另受协议约束。管理面的路由包装按已知转发身份与声明方法作过滤。固定版仍需部署层提供访问边界，该包装本身没有统一的可信网络或来源验证。源码另设更强的本机界面判断，但不能据存在一个辅助函数推断全管理面都使用它。访问手机接口和使用管理面是两组不同的授权主张。应结合实际宿主和反向代理配置核对入口可达范围，在边界未核定前暂停跨网络采用。

#### 证据与依据

**依据 1 · 源码核查**：[lib/routes/mobile-api.js:291-302](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/routes/mobile-api.js#L291-L302)

移动动作经授权守卫注册

<details>
<summary>查看原文（12行）</summary>

```text
   */
  const anonymousRoute = (route) => (route && route.auth === undefined ? { ...route, auth: 'anonymous' } : route)
  const registerRoute = (route) => registerRouteRaw(anonymousRoute(route && typeof route.handler === 'function' ? { ...route, handler: withTraffic(route.handler) } : route))
  const registerUpgradeRoute = typeof registerUpgradeRouteRaw === 'function'
    ? (route) => registerUpgradeRouteRaw(anonymousRoute(route))
    : registerUpgradeRouteRaw
  const currentRelayUrl = () => {
    const tunnel = getSidecarSnapshot?.()?.tunnel
    return state.enabled && tunnel?.state === 'connected' ? tunnel.relayUrl || tunnel.route?.url || null : null
  }
  const route = (path, handler) => registerRoute({ kind: 'exact', path, handler: guarded(activity.withInteractionNote(path, handler)) })
  // 只能 POST 的写路由：路由注册器不分方法，若不挡，GET 带查询串也能进写 handler
```

</details>

**依据 2 · 源码核查**：[lib/mobile/guarded.js:43-75](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/mobile/guarded.js#L43-L75)

设备授权、未分类动作和权限拒绝

<details>
<summary>查看原文（33行）</summary>

```text
    // `authorized` 的两种返回值都认：布尔（老调用方/测试）与带 reason 的对象（宿主用，
    // 这样才能区分「被踢了」与「没带 token」）。
    const outcome = authorized(req)
    const passed = outcome === true || (outcome && typeof outcome === 'object' && outcome.ok === true)
    if (!passed) {
      const reason = outcome && typeof outcome === 'object' ? outcome.reason : 'unauthorized'
      if (reason === 'revoked') return sendJson(res, 401, { ok: false, error: { code: 'device-revoked', message: '这台设备已被解除绑定，请重新扫码' } })
      if (reason === 'expired') return sendJson(res, 401, { ok: false, error: { code: 'device-expired', message: '这台设备的授权已过期，请重新扫码' } })
      return sendJson(res, 401, { ok: false, error: { code: 'unauthorized', message: '缺少或无效的移动 token' } })
    }
    // 鉴权结果里的凭据记录挂到请求上：流那条路要按设备登记（吊销时主动断流，§3.3），
    // 而设备 id 只在这条记录里。挂在 req 上而不是再查一次库，是因为这一条请求上已经查过了。
    if (outcome && typeof outcome === 'object' && outcome.record) req.__dshRecord = outcome.record
    if (note) {
      // 记账本身绝不能影响请求结果：它坏了也只是面板少一个确认。
      try { note() } catch { /* 忽略 */ }
    }

    // 按设备权限子集校验本条路由（见 lib/mobile/permissions.js）。位置定死在「已鉴权、
    // 已挂 record」之后、「解封」之前：越权能直接回**明文 403**，客户端不必解信封就能读懂；
    // 而 401（没登录/被踢/过期）与 403（登录了但缺这一位）必须是两种处置，不能混。
    // BASE 路由 resolve 回 null、老凭据 / 无记录 has 恒真，都自然放行。
    if (resolvePermission) {
      const need = resolvePermission(req.url || req.originalUrl || '', req.method)
      if (need === 'unknown') {
        // 没分类的路由 fail-closed：宁可这条功能报错，也别给它开一个静默的全权口子。
        return sendJson(res, 403, { ok: false, error: { code: 'permission-unclassified', message: '这条接口没有登记所需权限，暂不放行' } })
      }
      if (need && (!hasPermission || !hasPermission(req.__dshRecord, need))) {
        const granted = req.__dshRecord && Array.isArray(req.__dshRecord.permissions) ? req.__dshRecord.permissions.slice() : null
        return sendJson(res, 403, {
          ok: false,
          error: { code: 'permission-denied', message: '这台手机没有这个操作的权限，请到电脑端的插件里把权限提上来', required: need, granted },
```

</details>

**依据 3 · 源码核查**：[lib/mobile/guarded.js:85-106](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/mobile/guarded.js#L85-L106)

绑定设备的协议要求及封包处理

<details>
<summary>查看原文（22行）</summary>

```text
    // 老 App 的凭据里没有 `deviceKey`，不受这一条影响。
    const authRecord = req.__dshRecord
    if (envelope && authRecord && authRecord.deviceKey && !isProto2(req)) {
      return sendJson(res, 400, { ok: false, error: { code: 'e2ee-required', message: '这条会话是加密的，请用信封重发' } })
    }
    // 协议 v2：只有带 `X-Dsh-Proto: 2` 的请求才走信封。老客户端没有这个头，一字不改地照旧。
    let sealed = null
    if (envelope && isProto2(req)) {
      let rawBody
      try {
        rawBody = await envelope.readBody(req)
      } catch {
        return sendJson(res, 413, { ok: false, error: { code: 'e2ee-bad-envelope', message: '请求体过大' } })
      }
      const opened = openRequest(req, { keyFor: envelope.keyFor }, rawBody)
      if (!opened.ok) {
        // 错误响应永远明文（§8.3(11)）：App 要先读懂它才谈得上重发或校准时钟。
        if (opened.extra) sendJson(res, opened.status, { ok: false, error: { code: opened.code, ...opened.extra } })
        else sendJson(res, opened.status, { ok: false, error: { code: opened.code } })
        return
      }
      sealed = opened
```

</details>

**依据 4 · 源码核查**：[lib/http/routing.js:95-119](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/http/routing.js#L95-L119)

可信本机界面判断与通用控制面包装分开

<details>
<summary>查看原文（25行）</summary>

```text
  const host = headers.host
  if (typeof host !== 'string' || !host) return false
  try {
    const hostname = new URL(`http://${host}`).hostname.toLowerCase().replace(/^\[|\]$/g, '')
    return hostname === 'localhost' || acceptsAddress(hostname)
  } catch {
    return false
  }
}

const trustedLocalUi = (req) => trustedNetworkUi(req, isLoopbackAddress)
const trustedLocalNetworkUi = (req) => trustedNetworkUi(req, isLocalNetworkAddress)

// `method` 可以是单个方法名，也可以是方法名数组（同一个路径上挂 GET+POST）。
// 单方法时的 405 文案保持不变。
const localOnly = (method, handler) => async (req, res) => {
  if (remoteRelayRequest(req)) return sendJson(res, 403, { ok: false, error: { code: 'local_only', message: '控制面仅允许本机访问' } })
  const allowed = Array.isArray(method) ? method : [method]
  const actual = String(req.method || 'GET').toUpperCase()
  if (!allowed.includes(actual)) {
    const label = Array.isArray(method) ? method.join(' / ') : method
    return sendJson(res, 405, { ok: false, error: { code: 'method-not-allowed', message: `仅支持 ${label}` } })
  }
  return handler(req, res)
}
```

</details>

#### 缺口

- 外层身份认证、代理转发与真实主机网络隔离未知
  **影响**：不能宣称管理面仅本机可用
  **进一步探讨**：由管理员核对宿主安全配置并在隔离网络验证未授权客户端被拒

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 手机重试时如何知道已送达，怎样解释最近活动？

**研究主题**：功能与机制、贡献与相对优势、工程质量与复用

#### 完整回答

普通发送可以把客户端消息 ID 映射成宿主请求 ID，并通过会话级去重缓存提交。选择命令分支时则通过宿主命令注册表执行。送达接口读取最近 200 条历史并匹配同一客户端 ID，会话不存在与读取失败分别返回错误。已接受的回复、历史可回读、模型完成三者不能相互代替。新版最近动作只对已登记的实际交互路由按成功响应记账，重复消息在对应设备和会话的最近 ID 一致时不刷新，记录交互出错也不会改变正常请求。看见最近动作可辅助排障，但不等于持续在线、消息持久化或者跨重启恰好一次。

#### 证据与依据

**依据 1 · 源码核查**：[lib/mobile/session-send.js:83-111](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/mobile/session-send.js#L83-L111)

命令派发和会话请求 ID 去重分别处理

<details>
<summary>查看原文（29行）</summary>

```text
async function executeCommand(ctx, sessionId, line) {
  // 走 host-bridge/transport.js 的 invoke：Peer 身份与「服务/方法不存在」的收敛都在
  // 那里。这里只把「网关没组合」翻成 {missing}，让调用方回退普通消息。
  const called = await invoke(ctx, 'commands', 'execute', { agentId: sessionId, line, submittedAttachments: [] });
  if (called.error) {
    return called.error.code === GATEWAY_UNAVAILABLE.code ? { missing: true } : { error: called.error };
  }
  return { execution: called.value };
}

/**
 * POST /api/mobile/v1/session/send（token）
 * 请求体：{sessionId, content:[{type:'text',text} | {type:'image',mediaType,data(base64),name?}], mode?:'queue'|'steer',
 *        modelSelection?:{provider,model,reasoningEffort?}}
 * `modelSelection` 是本次发送要用的模型（App 侧选模型不再单独发切换请求）；提交 prompt 之前先
 * 落到会话上。恰为单个文本块且以 / 开头时派发为 slash 命令（commands.execute，不发给模型，也不应用模型）；
 * 其余原样透传给 harness 的 session.prompt（图片块需模型支持，不支持时错误原样返回）。
 */
function promptOnce(ctx, clientMessageId, payload) {
  const rpcId = mobilePromptRpcId(clientMessageId);
  // 把这一发认回去的身份一起送进宿主的 prompt 请求（`request.requestId`，见
  // host-bridge/endpoints.js）。宿主要是不认识它，user 消息的 `source.rpcId` 就是那个
  // 端点自己生成的 `mobile-prompt-<uuid>` —— App 那边 `clientMessageId` 永远对不上，
  // 只能靠「同文本 + 同图数」猜着认领乐观行（实时帧里的图一旦漏读，张数对不上就彻底认领不了）。
  const request = clientMessageId ? { ...payload, requestId: rpcId } : payload;
  if (!clientMessageId) return callSessions(ctx, 'prompt', request, rpcId);
  // 同一个 clientMessageId 在本会话里只承诺一次：内核重试、以及隔了几分钟用户手点的
  // 那次，都拿同一份结果（口径见 session-cache 的 `promptOnceFor`）。
  return promptOnceFor(ctx, `${payload.sessionId}:${clientMessageId}`, () => callSessions(ctx, 'prompt', request, rpcId));
```

</details>

**依据 2 · 源码核查**：[lib/mobile/session-delivery.js:31-31](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/mobile/session-delivery.js#L31-L31)

回查有 200 条窗口

```text
const DELIVERY_HISTORY_WINDOW = 200;
```

**依据 3 · 源码核查**：[lib/mobile/session-delivery.js:49-69](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/mobile/session-delivery.js#L49-L69)

区分读取失败、会话不存在和按 ID 命中

<details>
<summary>查看原文（21行）</summary>

```text
  const signal = requestSignal(res);
  const { value, error } = unwrap(await callSessions(ctx, 'history', { sessionId, maxMessages: DELIVERY_HISTORY_WINDOW }, 'mobile', signal));
  if (signal.aborted) return;
  if (error) {
    const missing = error.code === 'session-not-found';
    return sendJson(res, missing ? 404 : 502, {
      ok: false,
      error: {
        code: typeof error.code === 'string' ? error.code : 'host-call-failed',
        message: typeof error.message === 'string' && error.message ? error.message : '读取会话历史失败',
      },
    });
  }
  const events = (value && Array.isArray(value.events)) ? value.events : [];
  const messages = deriveMessages(events);
  const hit = messages.find((message) => message.clientMessageId === clientMessageId);
  sendJson(res, 200, {
    ok: true,
    delivered: Boolean(hit),
    ...(hit && typeof hit.seq === 'number' ? { seq: hit.seq } : {}),
  });
```

</details>

**依据 4 · 源码核查**：[lib/mobile/activity.cjs:43-66](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/mobile/activity.cjs#L43-L66)

设备和会话级最近消息 ID 用于记账去重

<details>
<summary>查看原文（24行）</summary>

```text
/**
 * 记一次真实操作。成功与否由调用方（路由包装层）判，这里只管去重与落账。
 * 发消息沿用 clientMessageId 去重：离线重投拿到同一条回执时不刷新。
 */
function noteInteraction(record, action, options = {}) {
  if (![...INTERACTION_ACTIONS.values()].includes(action)) return false
  const credentials = provider && provider.credentials
  if (!credentials || typeof credentials.noteInteraction !== 'function') return false
  const deviceId = String(record && record.deviceId || '').trim()
  if (!deviceId) return false
  const clientMessageId = action === 'message' && typeof options.clientMessageId === 'string'
    ? options.clientMessageId.trim() : ''
  // 与会话侧那张幂等表同一把键：按会话 + clientMessageId，再加 deviceId 隔离。
  const sessionKey = `${deviceId}\u0000${typeof options.sessionId === 'string' ? options.sessionId.trim() : ''}`
  if (clientMessageId && messageIds.get(sessionKey) === clientMessageId) return false
  let ok = false
  try {
    ok = credentials.noteInteraction(record) === true
  } catch { /* 记账不影响这次请求 */ }
  if (ok && clientMessageId) {
    if (messageIds.size >= MAX_MESSAGE_IDS) messageIds.delete(messageIds.keys().next().value)
    messageIds.set(sessionKey, clientMessageId)
  }
  return ok
```

</details>

**依据 5 · 源码核查**：[lib/mobile/activity.cjs:73-97](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/mobile/activity.cjs#L73-L97)

登记动作按成功响应记账

<details>
<summary>查看原文（25行）</summary>

```text
function withInteractionNote(path, handler) {
  const action = INTERACTION_ACTIONS.get(path)
  if (!action || typeof handler !== 'function') return handler
  return async (ctx, req, res) => {
    const originalEnd = res && typeof res.end === 'function' ? res.end.bind(res) : null
    let wrappedEnd = null
    if (originalEnd) {
      const wrapped = (chunk, ...rest) => {
        if (res.end === wrappedEnd) res.end = originalEnd
        try {
          const status = Number(res.statusCode) || 200
          let ok = status >= 200 && status < 300
          if (ok && (typeof chunk === 'string' || Buffer.isBuffer(chunk))) {
            const text = Buffer.isBuffer(chunk) ? chunk.toString('utf8') : chunk
            try {
              const payload = JSON.parse(text)
              if (payload && typeof payload === 'object' && payload.ok === false) ok = false
            } catch { /* 文件字节不是 JSON，按状态码算成功 */ }
          }
          if (ok) noteInteraction(req && req.__dshRecord, action, {
            clientMessageId: req && req.body && req.body.clientMessageId,
            sessionId: req && req.body && req.body.sessionId,
          })
        } catch { /* 记账不影响请求 */ }
        return originalEnd(chunk, ...rest)
```

</details>

#### 缺口

- 未测重启、中途断流和长历史下的重复及漏写
  **影响**：窄窗口及内存缓存可能使回查结果不完整
  **进一步探讨**：使用模拟宿主在响应丢失及进程重启后比较同一 ID 的历史记录

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 选线、发现和隧道换代的变化如何影响成本？

**研究主题**：效果与总成本、工程质量与复用

#### 完整回答

主面板放大二维码时默认选全，勾选只改变这次预览，不修改线路或作废已有票据。局域网发现由单独布尔值控制，关闭广播不等于关闭已开启的局域网监听。自动 Cloudflare 兜底初始化读取当前可用线路和运行状态，并在许可条件满足时拉起或矫正本地转发端口，配置变化再次判断；这说明换代恢复路径存在，但不能证明任意网络下连上边缘。命名隧道由另一个装配层管理，重新配置时保存自有账号制品所需的元数据和凭据，再重配运行器。采用者同时承担发现暴露、运营方信任、凭据维护和出错诊断负担，不能把二维码精简或固定域名当作授权减少。

#### 证据与依据

**依据 1 · 源码核查**：[React/src/components/PairingCard.tsx:129-152](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/React/src/components/PairingCard.tsx#L129-L152)

勾选仅改变本次二维码预览，默认选全

<details>
<summary>查看原文（24行）</summary>

```text
  const [qrZoom, setQrZoom] = React.useState(false)
  /**
   * 放大弹窗左侧那列勾选：只决定这一张预览码带什么，不写配置、不作废票据。
   * 上层那张 `parentPairing` 原样留着；勾过之后用单独取回的那张画图，关窗即丢。
   */
  const [qrInclude, setQrInclude] = React.useState<PairingQrKey[]>([...PAIRING_QR_KEYS])
  const [zoomPairing, setZoomPairing] = React.useState<PairingInfo | null>(null)
  const [qrLoading, setQrLoading] = React.useState(false)
  const fetchSeq = React.useRef(0)
  const pairing = zoomPairing ?? parentPairing
  /**
   * 配对成功那一刻宿主同时换码、写绑定成功时间。面板这边的表现原本是三步：
   * status 里的新码一上来，`qrCurrent` 先变 false —— 弹窗里的二维码被清空；Console 重取
   * 新码回来又把它画出来；`usePairingCompletion` 的 effect 最后才关窗。用户看到的就是
   * 「码消失 → 冒出新码 → 才关窗」。把关窗判定提到渲染期：开弹窗时记下当时的绑定时间，
   * 只要它变大，弹窗当次渲染就关闭，二维码来不及闪。effect 那条路保留做状态兜底。
   */
  const [zoomBaseline, setZoomBaseline] = React.useState<number | undefined>(status.lastPairingAt)
  const openQrZoom = () => {
    setZoomBaseline(status.lastPairingAt)
    // 勾选不记住：每次打开都回到全选，图也就用上层那张（全选的码逐字一致）。
    setQrInclude([...PAIRING_QR_KEYS])
    setZoomPairing(null)
    setQrZoom(true)
```

</details>

**依据 2 · 源码核查**：[lib/relay/config-store.js:47-51](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/relay/config-store.js#L47-L51)

局域网发现默认开启

```text
  lanEnabled: z.boolean().default(true),
  // Bonjour 广播的单独开关，默认开；关掉只停发布，不动局域网监听与配对。
  lanDiscoveryEnabled: z.boolean().default(true),
  lanPort: z.number().step(1).min(1024).max(65535).default(51887),
  // 外部穿透软件的固定目标由用户声明；插件内配置的穿透另外自动锁定。
```

**依据 3 · 源码核查**：[lib/sidecar-facade-worker.cjs:370-376](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/sidecar-facade-worker.cjs#L370-L376)

是否广播独立于监听范围

```text
/**
 * Bonjour 广播要不要发布。入口关着当然不发布；发现开关只有显式 false 才算关，
 * 老配置没这一格、坏值都按开（老行为）。这一位只管发布，不管局域网监听与地址候选。
 */
function discoveryPublishingOf(c) {
  return Boolean(c.lanEnabled) && c.lanDiscoveryEnabled !== false
}
```

**依据 4 · 源码核查**：[lib/cloudflared/wiring.cjs:139-162](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/cloudflared/wiring.cjs#L139-L162)

换代初始化、回退收敛和端口同步

<details>
<summary>查看原文（24行）</summary>

```text
  const reconcile = async (initial = false) => {
    if (!runner.shouldAutoStart()) return runner.status();
    const policy = state.ipVersionPolicy || 'auto';
    if (lastIpVersionPolicy !== null && policy !== lastIpVersionPolicy && typeof runner.restartForPolicy === 'function') {
      const now = status();
      if (now.running || now.starting) await runner.restartForPolicy();
    }
    lastIpVersionPolicy = policy;
    if (!hasGate) return runner.status();
    if (shouldFallback()) {
      if (!fallbackOn) { await rememberManual(); fallbackOn = true; }
      const now = status();
      if (!now.running && !now.starting) await start({ userInitiated: false });
      // 判定落地后纠偏落点：隧道可能在回环判定出来之前就按 lanPort 起了，此时专属入口已就绪，
      // 但进程仍指着被遮蔽的旧端口。syncLocalPort 幂等，端口没变就不会真重启。
      else if (now.running) await syncLocalPort();
    } else if (fallbackOn) {
      fallbackOn = false;
      await stop({ userInitiated: false });
    } else if (initial && !routeAvailable() && runner.shouldAutoStart()) {
      const now = status();
      if (!now.running && !now.starting) await start({ userInitiated: false });
    } else if (!initial) {
      await restoreManual();
```

</details>

**依据 5 · 源码核查**：[lib/cloudflared/wiring.cjs:181-195](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/cloudflared/wiring.cjs#L181-L195)

退回时撤销陈旧地址并监视配置

<details>
<summary>查看原文（15行）</summary>

```text
  // 先撤掉，等这轮真连上边缘再由地址监听写回来。重启 DSH / 插件热重载都走这里。
  if (typeof state.cloudflareUrl === 'string' && state.cloudflareUrl && !status().running) void clearAddress();
  // 自动启动：注入了判据时按兜底条件起，没注入时沿用「用户没显式关掉就拉起」。
  // 卸载时杀进程并还原手填地址，但不写关闭标记，供下次恢复。
  if (!(host && host.runner)) {
    mount('cloudflare 隧道进程', () => ctx.effect(() => {
      if (hasGate) void reconcile(true).catch(error => warn('自动判定 Cloudflare 兜底失败：%s', error && error.message ? error.message : error));
      else if (runner.shouldAutoStart()) Promise.resolve(runner.start({ userInitiated: false })).catch((error) => warn('自动启动 Cloudflare 隧道失败：%s', error && error.message ? error.message : error));
      return () => { void runner.dispose(); void restoreManual(); };
    }, `${name}: cloudflare runner`));
  }
  // 线路状态变了重新判一次：别的线路接上就停兜底并还原；它断了而回环又被遮蔽就补起。
  if (hasGate && typeof settings.watch === 'function') {
    mount('cloudflare 兜底判定', () => ctx.effect(() => settings.watch(() => {
      void reconcile().catch(error => warn('重新判定 Cloudflare 兜底失败：%s', error && error.message ? error.message : error));
```

</details>

**依据 6 · 源码核查**：[lib/cloudflared-named/wiring.cjs:74-96](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/cloudflared-named/wiring.cjs#L74-L96)

命名隧道配置另行持久化并重配

<details>
<summary>查看原文（23行）</summary>

```text
  async function configure(input = {}) {
    const mode = input.mode === 'token' ? 'token' : 'api';
    const localPort = Number(input.localPort) || Number(portOf()) || 0;
    const result = mode === 'api'
      ? await provision.provisionWithApi({ ...input, localPort })
      : provision.provisionWithToken({ ...input, localPort });

    // 先停旧进程（避免两条命名隧道并存），再落新凭据与标识，再起。
    runner.stop();
    provision.writeMeta({
      mode: result.mode,
      hostname: result.hostname,
      url: result.url,
      localPort: result.localPort,
      tunnelId: result.id || '',
    }, root);
    provision.writeCredentials({
      ...result.credentials,
      tunnelToken: result.tunnelToken || (result.credentials && result.credentials.tunnelToken) || '',
      tunnelId: result.id || '',
    }, root);
    await runner.reconfigure();
    return status();
```

</details>

#### 缺口

- 远端可达性、运营方服务费用与换代耗时未知
  **影响**：不能据状态页保证不中断或低成本
  **进一步探讨**：先比较隔离局域网与一条已批准的线路，并经重载记录真正可达时间

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何时应试、何时停止，如何降低故障中的盲重试？

**研究主题**：采用判断、新假设与验证

#### 完整回答

已有桌面工作区并反复离开电脑的操作者可以关注移动接续的潜力。先核定管理面只对授权人可用，再用不含敏感数据的会话验证发送、历史命中及撤销。单设备撤销主动尝试断开已有流。全部撤销分别处理本地凭据、配对轮换和向中转发出的撤销，远端不可达时仍做本地清理，须分别核对。采用判断为观察，直到实际权限与退出边界可证实。待验证的设计是让手机分开显示宿主接收、历史持久、已有流关闭和远端撤销回执。可在模拟宿主与中转中制造断线、重启和撤销确认丢失，对比重复发送、漏报及安全退回桌面的耗时。若状态越多越难区分或仍显示未获确认的成功，应撤回设计。

#### 证据与依据

**依据 1 · 源码核查**：[lib/routes/control-plane.js:1406-1415](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/routes/control-plane.js#L1406-L1415)

单设备撤销与尽力断开已开流

<details>
<summary>查看原文（10行）</summary>

```text
  registerRoute({ kind: 'exact', path: '/api/relay/devices/revoke', handler: localOnly('POST', async (req, res) => {
    const body = await readJson(req)
    const deviceId = body && typeof body.deviceId === 'string' ? body.deviceId.trim() : ''
    if (!deviceId) return sendJson(res, 400, { ok: false, error: { code: 'bad-request', message: '缺少 deviceId' } })
    const revoked = credentials.revokeDevice(state.instanceId, deviceId)
    // 已建立的流主动收掉：否则被踢的设备还能继续收消息直到它自己重连。
    let closed = 0
    try { closed = typeof dropDeviceStreams === 'function' ? dropDeviceStreams(deviceId, res) : 0 } catch { /* 尽力 */ }
    return sendJson(res, 200, { ok: true, revoked, closed })
  }) })
```

</details>

**依据 2 · 源码核查**：[lib/routes/control-plane.js:1429-1444](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/routes/control-plane.js#L1429-L1444)

远端撤销可失败，本地处理和分项回执继续

<details>
<summary>查看原文（16行）</summary>

```text
    let revoked = 0
    try {
      const result = await getSidecar().request('/revoke-all', 'POST', undefined, 20_000)
      revoked = Number(result && result.revoked) || 0
    } catch { /* 中转不可达时仍继续吊销本机凭据与密钥 */ }
    const localRevoked = credentials.revokeAllByInstance(state.instanceId)
    state.lanSecret = randomBytes(32).toString('hex')
    // 恢复全部授权也要把二维码那枚票据一起换掉（`core.rotatePairing` 一次换码换票）：
    // 只换 pairingCode 的话，截图里那张旧二维码的票据仍能配出新设备。
    core.rotatePairing(state)
    core.saveState(state)
    await syncSidecar().catch(() => undefined)
    for (const deviceId of deviceIds) dropDeviceStreams(deviceId, res)
    dropAllDeviceStreams(res)
    sendJson(res, 200, { ok: true, revoked: revoked + localRevoked, revokedRelay: revoked, revokedLocal: localRevoked, ...status() })
  }) })
```

</details>

**依据 3 · 源码核查**：[lib/mobile/session-delivery.js:49-69](https://github.com/WNLUO/dsh-mobile-plugin/blob/aa65d3c2a38d3f742240da6908f2d344f5d31d40/lib/mobile/session-delivery.js#L49-L69)

送达状态单独查询并按消息 ID 判定

<details>
<summary>查看原文（21行）</summary>

```text
  const signal = requestSignal(res);
  const { value, error } = unwrap(await callSessions(ctx, 'history', { sessionId, maxMessages: DELIVERY_HISTORY_WINDOW }, 'mobile', signal));
  if (signal.aborted) return;
  if (error) {
    const missing = error.code === 'session-not-found';
    return sendJson(res, missing ? 404 : 502, {
      ok: false,
      error: {
        code: typeof error.code === 'string' ? error.code : 'host-call-failed',
        message: typeof error.message === 'string' && error.message ? error.message : '读取会话历史失败',
      },
    });
  }
  const events = (value && Array.isArray(value.events)) ? value.events : [];
  const messages = deriveMessages(events);
  const hit = messages.find((message) => message.clientMessageId === clientMessageId);
  sendJson(res, 200, {
    ok: true,
    delivered: Boolean(hit),
    ...(hit && typeof hit.seq === 'number' ? { seq: hit.seq } : {}),
  });
```

</details>

#### 缺口

- 真实手机在撤销后残留流、其他线路接入和故障恢复均未核定
  **影响**：退出的范围尚不清楚
  **进一步探讨**：隔离主机分线路验证断流及旧设备重复连接被拒，失败即改用桌面

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

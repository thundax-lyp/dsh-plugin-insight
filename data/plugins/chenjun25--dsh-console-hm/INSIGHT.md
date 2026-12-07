# DSH 控制台

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[98b13b0](https://github.com/ChenJun25/dsh-console-hm/tree/98b13b09ccaab7e850769bd12133610942121526)

<!-- BEGIN META -->
[![GitHub ★ 30](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=30&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ChenJun25/dsh-console-hm) [![npm 30d 17,015](https://img.shields.io/static/v1?label=npm+30d&message=17%2C015&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-console-hm) [![最新发布 2026-12-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-console-hm)
<!-- END META -->

> **功能**：在 DSH 电脑端提供鸿蒙客户端连接和宿主状态面板，可分别观察手机活动及 DSH 会话服务健康。

> **亮点**：[Q01](#research-q01) 把手机活动与宿主健康集中到同一电脑端面板，便于排查两层连接。

> **主要限制**：[Q02](#research-q02) 最近设备活动、宿主健康与原会话收到有效回执是三个判据。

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
  - [Q01 · 手机和电脑通过插件怎样衔接？](#detail-section-11)
  - [Q02 · 手机活动和 DSH 探测各能证明什么？](#detail-section-12)
  - [Q03 · 最低部署成本与持续依赖在哪里？](#detail-section-13)
  - [Q04 · 怎样衡量能否节省离开电脑后的恢复时间？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望在离开电脑时检查自有 DSH 会话的鸿蒙用户。

使用原 DSH 客户端回到本人会话，并手工核对电脑是否可用。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 面板 | 显示设备和宿主状态 | 受宿主 Connection 约束 |
| 移动连接 | 作者声明配套 App | 真实版本未实测 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH Connection | 电脑端必要 | 状态面板 | 回到普通 DSH |
| 本人鸿蒙设备及授权网络 | 实际连接必要 | 显示和回读会话 | 在电脑端处理 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 检查状态 | 使用者核对两端现况 | 确认主机与手机分别可见 |
| 试会话 | 在本人环境回读独立回执 | 失败保留电脑端操作 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初次 | 现有设备与网络 | 安装和核对本机服务 | 耗时未测 |
| 持续 | 可选外部接入成本未验证 | 维护连接凭据和重读 | 可靠性未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 分层诊断 | 手机活动和宿主健康 | 会话恢复成功率 |

> **思考**：[Q02](#research-q02) 最近设备活动、宿主健康与原会话收到有效回执是三个判据。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把手机活动与宿主健康集中到同一电脑端面板，便于排查两层连接。

[Q02](#research-q02) 状态测量依赖最近活动和宿主服务，逐项确认而非合并。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 最近设备活动、宿主健康与原会话收到有效回执是三个判据。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在受控网络对照同一无敏感会话及重启后的实际回执。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持主机接线和状态计算，手机端及重连未经验证。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、lib/index.js、lib/lan-server.mjs、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包 v0.8.2 的电脑端面板、状态语义和已授权配对边界。未验证鸿蒙商店客户端、远程服务、公共访问或实际会话指令。
- 下一步：从本人电脑核对设备身份、会话身份、确认回执和封闭环境。

**分析版本**

- **仓库**：[ChenJun25/dsh-console-hm](https://github.com/ChenJun25/dsh-console-hm)
- **版本号**：0.8.2（[固定提交 98b13b0](https://github.com/ChenJun25/dsh-console-hm/tree/98b13b09ccaab7e850769bd12133610942121526)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证在状态旁显示最近成功会话和时间，能否减少错误恢复操作。

从本人电脑核对设备身份、会话身份、确认回执和封闭环境。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 287 | — | — | 2947 |
| .mjs | source | 25 | 14657 | 12890 | 37 | — |
| .js | source | 3 | 11972 | 10820 | 13 | — |
| .mjs | test | 84 | 17840 | 15835 | 198 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/ChenJun25/dsh-console-hm/issues?q=is%3Aissue+is%3Aopen) [![近30天关闭 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=4&color=737b86&logo=github)](https://github.com/ChenJun25/dsh-console-hm/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)

暂未获取：近30天新建。

统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 用户在本人掌控的设备间连接鸿蒙端时，怎样区分面板加载、手机近况和原会话确实可用？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 手机和电脑通过插件怎样衔接？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

固定发布包仅包括电脑侧入口、控制台网页和宿主数据路由。作者说明在本人电脑展示短期资料，由独立鸿蒙 App 发起配对。面板状态通过 DSH 的 Connection 收集；宿主不提供相应服务时会保留界面而无数据。相比单独开启普通 DSH 页面，这套方式为专用客户端加了设备连接和主机状态的反馈。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:11-29](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/package.json#L11-L29)

声明电脑端主入口、前端和 bundle。

<details>
<summary>查看原文（19行）</summary>

```text
  "type": "module",
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./client": "./lib/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-settings"
      ]
    }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:7161-7189](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/lib/index.js#L7161-L7189)

注册面板数据，缺宿主服务时返回失败。

<details>
<summary>查看原文（29行）</summary>

```text
  function registerRoutes(conn) {
    if (!conn || !conn.fetch || typeof conn.fetch.register !== 'function') {
      say('warn', '拿不到 connection.fetch —— 面板会显示但没数据')
      say('warn', 'ctx 实际有哪些键: ' + Object.keys(ctx || {}).join(','))
      say('warn', 'ctx.get 存在吗: ' + typeof (ctx && ctx.get))
      say('warn', 'ctx.get("connection") = ' + (ctx && typeof ctx.get === 'function' ? String(ctx.get('connection')) : 'ctx.get 不可用'))
      say('warn', '检查 DSH 版本，Connection 服务是新的才带 fetch 注册表')
      return false
    }
    let count = 0
    log('拿到 connection.fetch，开始注册 ' + STATE_PATH + ' 等 6 条路由')

    if (registerOne(conn, {
      path: STATE_PATH,
      methods: ['GET'],
      requestBody: 'buffered',
      fetch: async (request) => {
        try {

          let light = false
          try {
            light = new URL(request.url).searchParams.get('light') === '1'
          } catch (e) {  }
          return json(200, await lan.panelData(!light))
        } catch (e) {
          return json(500, { ok: false, error: err(e) })
        }
      }
    }, '面板数据')) count += 1
```

</details>

**依据 3 · 作者声明**：[README.md:10-13](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/README.md#L10-L13)

作者说明手机 App 不随本仓交付。

```text
## 配套 App：鸿蒙「DSH控制台」

本插件是电脑这一侧，手机端要装鸿蒙 App **「DSH控制台」** 配合使用。
App 只在**应用商店**下载，本仓不提供安装包。
```

**依据 4 · 作者声明**：[README.md:19-25](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/README.md#L19-L25)

作者说明配对及两类状态。

```text
| 能力 | 说明 |
|---|---|
| 扫码配对 | 面板出二维码，手机 App「扫一扫」直接连上。二维码里是**一次性票据**，5 分钟过期、兑换即焚，长期访问码不进二维码 |
| 6 位码配对 | 面板出 6 位数字，App 里输进去就行，手机自己找同一网络里的电脑，不用填 IP。码 15 分钟有效，用掉即作废 |
| 异地配对 | DSH 装在云服务器 / 手机和电脑不在同一 WiFi 时，打开「异地配对」开关，面板给出 6 位**异地配对码**，App 输进去也能连 |
| 公网访问 | 开通公网访问服务后，手机在蜂窝网也能连回这台电脑（隧道由插件自己拉，不用另装东西） |
| 状态灯 | 顶部主卡两盏：手机连没连、这台电脑的 DSH 会话服务通不通，互不干扰 |
```

#### 缺口

- 未接触真实鸿蒙 App。
  **影响**：无法验证版本组合下配对可完成。
  **进一步探讨**：在两个自有设备的隔离环境核对状态和实际会话。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 手机活动和 DSH 探测各能证明什么？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

电脑端以手机最近活动或设备表内最近活动判断手机在线，另用独立的 dshOk 表示 DSH 会话宿主状态。短时失联不一定立刻反映，状态正常仍应发起一次经授权的无敏感内容会话并确认结果。作者把访问凭据视为实际控制权，安装后宜只在本人受控网络与设备上验收。

#### 证据与依据

**依据 1 · 源码核查**：[lib/lan-server.mjs:2292-2298](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/lib/lan-server.mjs#L2292-L2298)

手机和设备最近活动窗口。

```text
    const now = Date.now()
    const roster = rosterCounts()
    const phoneFresh = phoneLastSeen > 0 && (now - phoneLastSeen) < PHONE_TTL

    const deviceFresh = roster.devices.some(
      (d) => (now - (Number(d.lastSeen) || 0)) < DEVICE_ONLINE_TTL
    )
```

**依据 2 · 源码核查**：[lib/lan-server.mjs:2302-2306](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/lib/lan-server.mjs#L2302-L2306)

另外报告 DSH 健康和异常文本。

```text
      ok: true,
      name: info.name || info.host,
      host: info.host,
      dshOk: info.dshOk,
      dshError: info.dshError,
```

**依据 3 · 源码核查**：[lib/lan-server.mjs:2322-2324](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/lib/lan-server.mjs#L2322-L2324)

手机近况取不同活动来源之一。

```text
      })(),
      phoneLastSeen: phoneLastSeen,
      phoneOnline: phoneFresh || deviceFresh,
```

**依据 4 · 作者声明**：[README.md:228-235](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/README.md#L228-L235)

作者说明短期凭据和持有效凭据拥有控制权。

```text
- 二维码和 6 位码都在**这台电脑的屏幕上**，看得到就等于能配对 —— 别在共享场合开面板
- **没有网页版配对页**：`/`、`/pair`、`/web`、`/pet` 一律 403，配对只走手机 App
- 二维码里是**一次性票据**，截屏也没用（5 分钟过期、用一次即焚）
- 6 位码 / 异地配对码都是**一次性的**：换成访问码立刻作废
- `/sessions`、`/cmd`、`/attachment` 这些能操控 DSH 的路由**必须**带访问码
- 访问码每次进程重启会变，二维码和 6 位码里都带着它，所以自动跟着更新
- 公网来源（带转发头）默认**只能**走带访问码的路由，且要会员有效；免鉴权的配对页默认一律拒绝
- 同一个网络里拿到访问码的人可以操控这台电脑，**访问码别外传**
```

#### 缺口

- 未测试配对过期、重启和失去网络。
  **影响**：不可用状态不一定立刻更新，在线也不能证明原会话正确。
  **进一步探讨**：以会话身份和回执独立核对健康显示。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 最低部署成本与持续依赖在哪里？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

电脑需接线兼容的 DSH Connection，手机需另取得鸿蒙 App。局域网监听失败会降低配对可用性；作者还声明公共访问涉及独立网络服务及外部软件，固定代码阅读不足以验证授权、账单或运行安全。首先只核对本机和受控网络入口。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:7161-7171](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/lib/index.js#L7161-L7171)

没有 fetch 注册服务时面板无数据。

<details>
<summary>查看原文（11行）</summary>

```text
  function registerRoutes(conn) {
    if (!conn || !conn.fetch || typeof conn.fetch.register !== 'function') {
      say('warn', '拿不到 connection.fetch —— 面板会显示但没数据')
      say('warn', 'ctx 实际有哪些键: ' + Object.keys(ctx || {}).join(','))
      say('warn', 'ctx.get 存在吗: ' + typeof (ctx && ctx.get))
      say('warn', 'ctx.get("connection") = ' + (ctx && typeof ctx.get === 'function' ? String(ctx.get('connection')) : 'ctx.get 不可用'))
      say('warn', '检查 DSH 版本，Connection 服务是新的才带 fetch 注册表')
      return false
    }
    let count = 0
    log('拿到 connection.fetch，开始注册 ' + STATE_PATH + ' 等 6 条路由')
```

</details>

**依据 2 · 源码核查**：[lib/index.js:3759-3775](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/lib/index.js#L3759-L3775)

连接、隧道和手机活动的独立字段。

<details>
<summary>查看原文（17行）</summary>

```text
      const ts = tunnelStatus()
      tp = String((ts && ts.phase) || '')
      tr = ts && ts.ready === true
    } catch (e) { tp = ''; tr = false }

    let rsum = null
    try { rsum = (lan && typeof lan.rosterSummary === 'function') ? lan.rosterSummary() : null } catch (e) { rsum = null }
    const pairedAt = Number(rsum && rsum.pairedAt) || 0
    const phoneSeenAt = Number(rsum && rsum.phoneSeenAt) || 0
    return {
      pluginVersion: PLUGIN_VERSION,
      lanPort: port,
      lanBindError: port > 0 ? '' : '局域网端口没绑上，手机 App 连不上',
      tunnelPhase: tp,
      tunnelReady: tr,
      pairedAt: pairedAt,
      phoneSeenAt: phoneSeenAt
```

</details>

**依据 3 · 作者声明**：[README.md:158-164](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/README.md#L158-L164)

作者说明可选独立公共接入依赖。

```text
## 公网访问与隧道

- 公网访问靠 **frpc** 这个独立可执行文件。需要时插件**自动下载**到 `~/.dsh/frp`
  （Windows 下是 `frpc.exe`），下载后先对 size、再对 sha256，**任何一项不符一律不落盘**。
- 下载失败（没网 / 取不到清单 / 校验不过）时，「公网访问」卡下面会**直接显示原因**。
  也可以自己把 frpc 丢进 `~/.dsh/frp` 手动解决 —— 用户手放的 frpc 永远优先，插件不会覆盖。
- **没开通公网访问服务的用户完全不受影响**：不下载、不启动，面板上也不会多出东西。
```

#### 缺口

- 未核实客户端供应和服务成本。
  **影响**：不能估算长期手机、网络和维护投入。
  **进一步探讨**：先测受控局域网可用性，确认重启恢复。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样衡量能否节省离开电脑后的恢复时间？

**研究主题**：采用判断、新假设与验证

#### 完整回答

用一条无敏感内容的自有会话，比较普通 DSH 操作和已授权专用客户端的定位、发送、回读和重连。检查客户端显示的会话确实对应电脑反馈；连接失败时回到原电脑，不把状态灯当作恢复标记。可验证增加最近确认时刻和当前会话身份是否减少误判断。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:3764-3775](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/lib/index.js#L3764-L3775)

设备活动摘要可用于诊断。

<details>
<summary>查看原文（12行）</summary>

```text
    let rsum = null
    try { rsum = (lan && typeof lan.rosterSummary === 'function') ? lan.rosterSummary() : null } catch (e) { rsum = null }
    const pairedAt = Number(rsum && rsum.pairedAt) || 0
    const phoneSeenAt = Number(rsum && rsum.phoneSeenAt) || 0
    return {
      pluginVersion: PLUGIN_VERSION,
      lanPort: port,
      lanBindError: port > 0 ? '' : '局域网端口没绑上，手机 App 连不上',
      tunnelPhase: tp,
      tunnelReady: tr,
      pairedAt: pairedAt,
      phoneSeenAt: phoneSeenAt
```

</details>

**依据 2 · 源码核查**：[lib/index.js:7173-7189](https://github.com/ChenJun25/dsh-console-hm/blob/98b13b09ccaab7e850769bd12133610942121526/lib/index.js#L7173-L7189)

Connection 提供状态以核对显示。

<details>
<summary>查看原文（17行）</summary>

```text
    if (registerOne(conn, {
      path: STATE_PATH,
      methods: ['GET'],
      requestBody: 'buffered',
      fetch: async (request) => {
        try {

          let light = false
          try {
            light = new URL(request.url).searchParams.get('light') === '1'
          } catch (e) {  }
          return json(200, await lan.panelData(!light))
        } catch (e) {
          return json(500, { ok: false, error: err(e) })
        }
      }
    }, '面板数据')) count += 1
```

</details>

#### 缺口

- 无会话成功率、长时稳定性和恢复时间。
  **影响**：可采用范围限于受控对照。
  **进一步探讨**：记录连接、会话回执和重启后的恢复结果。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

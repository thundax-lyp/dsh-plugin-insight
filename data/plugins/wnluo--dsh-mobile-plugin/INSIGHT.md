# DSH 移动端插件

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[9810b7b](https://github.com/WNLUO/dsh-mobile-plugin/tree/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937)

<!-- BEGIN META -->
[![GitHub ★ 727](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=727&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WNLUO/dsh-mobile-plugin) [![npm 30d 11,057,053](https://img.shields.io/static/v1?label=npm+30d&message=11%2C057%2C053&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile-plugin) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile-plugin)
<!-- END META -->

> **功能**：为 DSH 桌面宿主提供移动 API 和传输入口，供配对手机接续会话、查看进度及操作工作区。

> **亮点**：[Q01](#research-q01) 说明手机复用原宿主会话，移动入口可在同一任务上继续操作。[Q03](#research-q03) 的消息回查和按轮步骤为离开桌面后的续聊提供独立状态。

> **主要限制**：[Q02](#research-q02) 的设备授权、管理面与中转各有边界，统一的退出结果要在具体部署回查。[Q04](#research-q04) 表明线路适配增加候选，实际公网可达和恢复仍受部署条件影响。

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
  - [Q01 · 离开电脑后，手机怎样接续桌面已有会话？](#detail-section-11)
  - [Q02 · 移动授权、设备撤销与运维边界各由什么负责？](#detail-section-12)
  - [Q03 · 重复点击发送后，何时可以确认送达？按轮步骤如何辅助判断？](#detail-section-13)
  - [Q04 · 线路选择、自检和助手下载会改变什么维护成本？](#detail-section-14)
  - [Q05 · 哪些观察足以支持下一步采用，如何降低故障中的盲重试？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合已经有 DSH 桌面会话、离开电脑后仍需接续任务并核查进展的操作者。

直接在手机打开已有 DSH 网页也可操作原会话；专用客户端以配对和分段状态为入口，需要额外维护设备与线路。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 手机配对与设备管理 | 授权测试设备并撤销 | 核对宿主、已有连接与中转结果 |
| 会话接续与历史回读 | 在手机继续桌面原会话 | 需要宿主可调用，近期回查有窗口 |
| 轮次步骤查看 | 分段读取过程摘要 | 游标和历史窗口影响可读范围 |
| 线路配置与自检 | 查看当前可尝试的接入途径 | 自检成功不能推出跨网可达 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 宿主及 webServer | 必需 | 载入移动入口 | 无法挂载 |
| 宿主会话服务 | 继续原会话时 | 读取历史和提交消息 | 只能检查有限状态，不能续聊 |
| 匹配手机端和设备授权 | 手机访问时 | 接续会话和接受动作授权 | 无法读取或执行相关操作 |
| 局域网或已选远端线路 | 有网络传输时 | 把移动连接带到宿主 | 需检查监听、自检与线路各自状态 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 配对准备 | 操作者检查宿主、管理面和线路 | 能说明设备和运维边界 |
| 接续 | 手机打开原会话并发测试消息 | 在宿主历史查到相同消息 |
| 回查及退出 | 通过桌面撤销测试设备并核对状态 | 按本地、连接与中转分别核对结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 兼容设备、网络与可选服务 | 配对并验证宿主和权限 | 实际时间与线路费用未知 |
| 持续使用 | 宿主常驻、网络流量和助手进程 | 更新、管理设备和排查状态 | 未测资源占用及连接质量 |
| 失败恢复 | 可能需要重连、助手恢复与日志留存 | 核对消息和退出回执 | 没有现场恢复耗时数据 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 接续原会话 | 手机向宿主已有会话提交并可回查近期消息 | 运营环境中的互操作和读回成功率 |
| 分段诊断 | 线路自检、投递历史和设备退出有相应信号 | 正常和异常网络下能否减少盲重试 |

> **思考**：[Q02](#research-q02) 的设备授权、管理面与中转各有边界，统一的退出结果要在具体部署回查。[Q04](#research-q04) 表明线路适配增加候选，实际公网可达和恢复仍受部署条件影响。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 说明手机复用原宿主会话，移动入口可在同一任务上继续操作。[Q03](#research-q03) 的消息回查和按轮步骤为离开桌面后的续聊提供独立状态。

[Q03](#research-q03) 的回读与轮次步骤将不同状态分别暴露，避免把消息接收等同于模型完成。[Q04](#research-q04) 的下载超时和摘要检查用于区分取得失败与内容校验失败。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的设备授权、管理面与中转各有边界，统一的退出结果要在具体部署回查。[Q04](#research-q04) 表明线路适配增加候选，实际公网可达和恢复仍受部署条件影响。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 先用无敏感内容的桌面会话验证手机续聊与设备撤销。管理边界或撤销结果无法确认时，停止跨网使用并回桌面。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对固定提交的移动入口、宿主会话连接、分段状态和线路辅助逻辑。实际宿主接入、长周期连通性和退出结果仍需核实。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、lib/client.js、lib/impl.js、lib/index.js、lib/mobile/guarded.js、lib/mobile/paired-devices.js、lib/mobile/session-delivery.js、lib/mobile/session-send.js、lib/mobile/turn-step-pages.js、lib/relay/lan-network.cjs、lib/relay/pairing-check.cjs、lib/routes/control-plane.js、lib/shared/binary-download.cjs、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查 0.5.165 固定根包宿主、主要会话、管理及连接链。未复核附属移动应用商店制品、远程电脑全功能及扩展、语音各分支。
- 下一步：独立宿主和测试手机记录一次追问、历史核对、取消或断线恢复和撤销结果；远端线路与宿主运行状态分开核对。

**分析版本**

- **仓库**：[WNLUO/dsh-mobile-plugin](https://github.com/WNLUO/dsh-mobile-plugin)
- **版本号**：0.5.165（[固定提交 9810b7b](https://github.com/WNLUO/dsh-mobile-plugin/tree/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出分别呈现接收、历史可回读、设备流关闭与远端撤销回执，可能减少误重试。若状态更多仍不能减少误判或恢复时间，该设想不成立。

独立宿主和测试手机记录一次追问、历史核对、取消或断线恢复和撤销结果；远端线路与宿主运行状态分开核对。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 44 | 4582 | — | — | 84758 |
| .js | source | 238 | 67664 | 45633 | 18235 | — |
| .mjs | source | 23 | 4651 | 3476 | 846 | — |
| .cjs | source | 130 | 27668 | 19863 | 6318 | — |
| .cjs | test | 385 | 98469 | 80351 | 11265 | — |
| .tsx | source | 51 | 10723 | 8319 | 1895 | — |
| .ts | source | 40 | 14861 | 13100 | 1467 | — |
| .mjs | test | 2 | 563 | 453 | 68 | — |

</details>

**活跃度**

[![Issue 未关闭 5](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=5&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 54](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=54&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 50](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=50&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：操作员离开桌面后，如何确认手机接续到原会话，以及接入、投递和退出状态可以复核？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 离开电脑后，手机怎样接续桌面已有会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

有长任务且离开电脑时仍需回复、查看进展的 DSH 操作者，可以让已配对手机接续宿主原会话。合格结果是手机可见同一会话，用户提交的测试消息能在桌面原历史找到。桌面网页本已有该会话，集成的增量是移动端协议、设备入口和面向手机的状态投影，省去在手机上切回桌面布局。它需要安装兼容手机端，也要求原宿主继续运行；不适用于希望用手机自行承担模型和工作区进程的人。

profile 补丁按包名加载，稳定宿主外壳注入 webServer、保有传输服务并启动业务实现代。实现代装配移动业务和面板管理两类入口，发送仍穿过宿主会话服务。包声明的 Web 客户端在桌面端注册移动设置，独立命令行宿主也是另一种入口。移动端按轮读取步骤摘要，数据来自当前内存投影或历史事件，并受分页窗口约束。用于续聊和分段看进度的调用链已经接线，切换网络时客户端的恢复体验仍需实测。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:11-20](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/package.json#L11-L20)

同包导出宿主、客户端和独立启动命令。

<details>
<summary>查看原文（10行）</summary>

```text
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

**依据 2 · 源码核查**：[cordis.patch.yml:19-21](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/cordis.patch.yml#L19-L21)

将根包挂入桌面 profile。

```text
- insert:
    - id: dsh-mobile
      name: 'dsh-mobile-plugin'
```

**依据 3 · 源码核查**：[lib/index.js:42-56](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/index.js#L42-L56)

宿主入口实际注入 webServer 并安装稳定传输服务。

<details>
<summary>查看原文（15行）</summary>

```text
export const name = 'dsh-mobile-plugin'
// 外壳同样只等 `webServer`：它不读 `sessions`，多注一个只是多一种「整行 pending」的理由。
export const inject = ['webServer']

/**
 * 装载当前代，并把「查 / 装 / 换代码」这套动作暴露成服务。
 *
 * 对照 `lib/impl.js` 的 `apply`：那边注册真正的移动 API，这里注册「装载它」。两份 effect
 * 各自归属自己那层 fiber —— 外壳被卸载时，代的 fiber 作为子节点一起 dispose。
 */
export function apply(ctx) {
  const runtime = createRuntime()
  // 传输进程（sidecar / FRP / 总控上报）由稳定外壳持有，跨代存活；细节在 shell/transport-host.js。
  installTransportHosts(ctx)
  const deviceOta = createDeviceOta({ installed: installedVersion, runtime })
```

</details>

**依据 4 · 源码核查**：[lib/impl.js:817-835](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/impl.js#L817-L835)

独立装配远程桌面入口和移动业务路由，各自获得所需宿主依赖。

<details>
<summary>查看原文（19行）</summary>

```text
  const remoteComputers = mount('远程电脑', () => mountRemoteComputers({ ctx, state, credentials, registerRoute, lanPortInUse: advertisedLanPort, tailcat, p2p, lanAvailable: effectiveLanEnabled, onBindingsChanged: syncLanBindings, onInvite: requestLanForInvite, log: warn }))

  // 移动端路由表在 lib/routes/mobile-api.js：那里是一张可以对着 App 侧 apiPaths.ts
  // 核对的「路径 → handler」表，不用在 1000 行装配代码里翻。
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
    // 预览是 WebSocket 升级路由，走的是 webServer 的另一套名字空间；与 registerRoute
```

</details>

**依据 5 · 源码核查**：[lib/mobile/session-send.js:101-111](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/mobile/session-send.js#L101-L111)

普通消息经宿主会话 RPC 提交，复用原会话标识。

<details>
<summary>查看原文（11行）</summary>

```text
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

**依据 6 · 作者声明**：[README.md:103-118](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/README.md#L103-L118)

作者给出实际离席接续任务及桌面网页替代途径。

<details>
<summary>查看原文（16行）</summary>

```text

## 为什么做这个

DeepSeek Harness 跑在电脑上，但我不是一直坐在电脑前。出门、在别的房间、躺床上，想知道刚才那个任务跑到哪一步了，或者它正卡在一个要我点的审批上，只能走回去。

这个插件的出发点就这么窄：不是把整个 DeepSeek Harness 塞进手机屏幕，而是让人离开电脑之后，还能看见、还能接着聊、还能把该点的那一下点掉。

所以有两条线是硬的。一条是网络：不要求公网 IP、不要在路由器上开端口、不要为了用一次去配 DDNS，插件从内网主动往外出，手机顺着回来。另一条是能力：手机上只开需要的那几个口子，能看会话、能审批、能传文件、能改点配置，但不把 shell 和任意文件写入递到手机上 —— 手机丢了或者被人捡到，损失是可估的。

## 和别的方案比

**用手机浏览器开 DeepSeek Harness 的网页**：不用装东西，但每次都得记住地址，界面按桌面尺寸排，在手机上要靠缩放拖拽；没有推送，离开页面就什么都不知道；审批那种要点准的东西最难用。

**远程桌面**：本质还是操作那块屏幕，手机只是个显示器。网络断了就是黑屏，小屏上做任何事都要先放大。

**各家 AI 助手的手机 App**：那些跑在厂商的服务器上，会话、文件和额度都在别人那儿。这里连的是你自己电脑上那个 DeepSeek Harness，模型是你配的，文件在你硬盘上。
```

</details>

#### 缺口

- 未取得对应移动端版本与桌面 DSH 的实际互操作数据。
  **影响**：页面接线及协议可解释，具体版本乃至推送和恢复效果仍未知。
  **进一步探讨**：在隔离会话记录客户端、宿主和插件版本并回查原桌面消息。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 移动授权、设备撤销与运维边界各由什么负责？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

普通移动会话操作进入设备守卫，先核对凭据，再核对所请求动作的权限。设备凭据可单独撤销，收掉已有流是尽力操作，应看关闭结果而不能用撤销条数推断流都已结束。集体撤销还涉及中转与本地各自状态，结果应分别回查，尤其是发生故障时。仅把某条线路从配对码的展示中移除不能替代旧设备撤销。

桌面设置和运维入口拥有不同职责，不能用普通移动设备的权限检查证明整个部署的管理面已隔离。实际可达边界取决于宿主配置、网络入口与代理部署；跨网启用前应能说明授权用户、允许路径和已撤销会话的退出结果。凭据 store 的可用性、线路权限及宿主服务兼容是本功能的具体使用条件。

#### 证据与依据

**依据 1 · 源码核查**：[lib/mobile/guarded.js:61-82](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/mobile/guarded.js#L61-L82)

已验证凭据的设备还必须具备本动作的授权；未知权限项拒绝。

<details>
<summary>查看原文（22行）</summary>

```text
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
        })
      }
    }

    // **被动降级要被发现，不能悄悄变明文**（§8.3(7) 的 `e2ee-required`）。
    //
    // 判据：这枚凭据的记录里有 `deviceKey`（说明它当初是按协议 v2 配的），而这条请求没带
```

</details>

**依据 2 · 源码核查**：[lib/mobile/paired-devices.js:149-174](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/mobile/paired-devices.js#L149-L174)

本地撤销后尝试关闭对应流，撤销与关闭数量分开返回。

<details>
<summary>查看原文（26行）</summary>

```text
async function handlePairedDevicesRevoke(req, res, deps) {
  const instanceId = String((deps && deps.instanceId) || '');
  const store = deps && deps.store;
  if (!store || typeof store.revokeDevice !== 'function') {
    return sendJson(res, 503, { ok: false, error: { code: 'unavailable', message: '凭据库不可用' } });
  }
  // 协议 v2 的 body 由守卫解好后放在 req.body；明文老会话的 body 还挂在流上，现读。
  const body = req.body && typeof req.body === 'object'
    ? req.body
    : ((await readJsonBody(req, 16 * 1024)) || {});
  const deviceId = normalizeDeviceId(body.deviceId);
  if (!deviceId) {
    return sendJson(res, 400, { ok: false, error: { code: 'bad-request', message: '需要 { deviceId }' } });
  }
  let revoked = 0;
  try {
    revoked = store.revokeDevice(instanceId, deviceId);
  } catch (error) {
    return sendJson(res, 500, { ok: false, error: { code: 'internal', message: String(error && error.message ? error.message : error) } });
  }
  let closed = 0;
  try {
    closed = typeof deps.dropDeviceStreams === 'function' ? deps.dropDeviceStreams(deviceId, res) : 0;
  } catch { /* 尽力：断流失败不影响吊销已经落地 */ }
  return sendJson(res, 200, { ok: true, revoked, closed });
}
```

</details>

**依据 3 · 源码核查**：[lib/routes/control-plane.js:1436-1455](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/routes/control-plane.js#L1436-L1455)

批量撤销分别处理本地及中转，并清理已有连接。

<details>
<summary>查看原文（20行）</summary>

```text
  registerRoute({ kind: 'exact', path: '/api/relay/revoke-all', handler: localOnly('POST', async (_req, res) => {
    const deviceIds = [...new Set((credentials.listDevices?.(state.instanceId) || []).map(device => device.deviceId).filter(Boolean))]
    // 清除所有授权 = 中转清空本实例全部设备授权 + 本机吊销局域网设备凭据 +
    // 轮换 lanSecret/配对码。三处都要做：只清中转的话，同网设备仍能用旧的
    // `dshc_` 凭据直连宿主，而移动端的「撤销全部授权」正是在要求它们全部失效。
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
```

</details>

**依据 4 · 源码核查**：[lib/impl.js:666-684](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/impl.js#L666-L684)

管理面由独立的装配路径注册，配置、运行状态与控制依赖由宿主注入。

<details>
<summary>查看原文（19行）</summary>

```text
  mount('控制面路由', () => registerControlPlaneRoutes({
    registerRoute,
    // 更新的机制住在外壳（`lib/index.js`）里，代这边只把它开成本机接口。取不到就如实报
    // 不可用（`lib/impl.js` 被单独挂载时就是这样）。
    getPluginRuntime: () => (typeof ctx.get === 'function' ? ctx.get('dshMobilePluginRuntime') : null),
    localOnly, trustedLocalUi,
    readJson,
    sendJson,
    // 面板页（lib/panel/index.html）整页吐给浏览器用；与控制面其它响应一样按注入传，不在这里 require，路由表才保持「只依赖注入项」。
    sendHtml,
    htmlEtag,
    state,
    sidecarToken,
    status,
    settings,
    syncSidecar,
    reconnectTunnel,
    // ⚠️ 必须传取值器：sidecar 会被自重启整体替换，传实例就是一份永远指向旧 facade 的快照。
    getSidecar: sidecarLifecycle.getSidecar,
```

</details>

#### 缺口

- 没有部署态管理网络边界和不同中转下已连接设备的撤销回执。
  **影响**：现有材料可以核查设计，不能支持跨网可长期采用。
  **进一步探讨**：用独立宿主经正常控制台配对测试设备，记录权限、撤销和实际会话退出结果。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 重复点击发送后，何时可以确认送达？按轮步骤如何辅助判断？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

手机原发送标识会映射成宿主请求标识。普通消息按会话和发送标识共用一次 prompt 的结果，命令另用各自的键空间。回复表示服务接受或返回了结果，送达查询则从近期有限历史寻找该手机消息。历史找到可以支持该消息在原会话可回查；找不到可能是窗口外或宿主读取失败，不能直接当作应当新发一条。模型是否完成应另查轮状态。当前代码能支持同会话重试收敛的判断，不能据此保证跨重启恰好一次。

新版按轮步骤查询区分正在运行的步骤投影和从历史恢复的摘要，分页游标用于匹配稳定步骤标识。查不到游标时报错，窗口也可能截断；该摘要可辅助解释手机所见进展，但不是原始完整事件流。活动记录则是辅助运维信号，不能替代宿主历史或模型完成回执。

#### 证据与依据

**依据 1 · 源码核查**：[lib/mobile/session-send.js:101-112](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/mobile/session-send.js#L101-L112)

稳定请求标识进入宿主 RPC，普通发送以会话和客户端标识去重。

<details>
<summary>查看原文（12行）</summary>

```text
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
}
```

</details>

**依据 2 · 源码核查**：[lib/mobile/session-send.js:160-175](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/mobile/session-send.js#L160-L175)

命令投递采用独立去重键。

<details>
<summary>查看原文（16行）</summary>

```text
  // ── Slash 命令派发 ─────────────────────────────────────────────
  // 已知命令：注册表执行（command/run + command/done 随事件流回传），响应标注 handledAs 供
  // 客户端跳过「乐观 pending 气泡 + running 态」；未知命令/语法不符（execute 返回 undefined）
  // 与网关未组合时回退普通消息（对齐桌面 miss 落入默认 sink，`/foo` 仍按文本发送）。
  const singleText = singleTextOf(content);
  if (singleText !== null && singleText.trim().startsWith('/')) {
    const line = singleText.trim();
    const clientMessageId = typeof body.clientMessageId === 'string' ? body.clientMessageId : '';
    // 命令同样按 clientMessageId 去重：传输内核换通道重投同一次发送时，命令绝不能执行第二遍。
    // 口径与普通消息的 promptOnceFor 一致 —— 只有真正派发成功才留下去重记录；未知命令 / 网关
    // 未组合 / 派发失败都释放，允许重投真的再试一次。
    const runCommand = () => executeCommand(ctx, body.sessionId, line).then((outcome) => ({ outcome, result: { ok: outcome.execution !== undefined } }));
    const dispatched = clientMessageId ? await promptOnceFor(ctx, `${body.sessionId}:command:${clientMessageId}`, runCommand) : await runCommand();
    const outcome = dispatched.outcome;
    if (outcome.error) {
      const failure = outcome.error.failure
```

</details>

**依据 3 · 源码核查**：[lib/mobile/session-delivery.js:31-72](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/mobile/session-delivery.js#L31-L72)

近期历史的匹配窗口有限，历史读取错误和未命中语义不同。

<details>
<summary>查看原文（42行）</summary>

```text
const DELIVERY_HISTORY_WINDOW = 200;
/** 两个参数的长度上限（与 `clientMessageId` 的生成形状同一个量级）。 */
const PARAM_MAX = 200;

/**
 * GET /api/mobile/v1/session/delivery?sessionId=…&clientMessageId=…（token）
 * → { ok, delivered, seq? }
 *
 * 宿主没有这条会话（被删 / 换了机器）时回 404：那是「查不到」，不是「没送到」——
 * App 据此把发件箱里那条标成失败，而不是永远重试。
 */
async function handleSessionDelivery(ctx, req, res) {
  const url = new URL(req.url, 'http://x');
  const sessionId = (url.searchParams.get('sessionId') || '').trim();
  const clientMessageId = (url.searchParams.get('clientMessageId') || '').trim();
  if (!sessionId || !clientMessageId || sessionId.length > PARAM_MAX || clientMessageId.length > PARAM_MAX) {
    return sendJson(res, 400, { ok: false, error: { code: 'bad-request', message: '需要 { sessionId, clientMessageId }' } });
  }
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
}

module.exports = { handleSessionDelivery, DELIVERY_HISTORY_WINDOW };
```

</details>

**依据 4 · 源码核查**：[lib/mobile/turn-step-pages.js:197-231](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/mobile/turn-step-pages.js#L197-L231)

当前或历史的步骤摘要按游标生成，有明确截断判断。

<details>
<summary>查看原文（35行）</summary>

```text
async function fetchTurnSteps(ctx, { sessionId, turn, cursor, limit, address, signal }) {
  let steps;
  let truncated = false;
  const liveTurn = liveStepsTurnOf(ctx, sessionId);
  if (liveTurn === turn) {
    steps = liveStepsOf(ctx, sessionId).map((entry) => publicStep(entry.step));
  } else {
    const loaded = await loadTurnEvents(ctx, sessionId, turn, address, signal);
    if (!loaded.found) return null;
    truncated = loaded.truncated;
    steps = stepsFromEvents(loaded.events, turn)
      // 与 history-derive 的 collectSteps 同口径：问一次就落成问答气泡，不算过程步。
      .filter((entry) => !(entry.step && entry.step.name === 'ask_user_question'))
      .map((entry) => publicStep(entry.step));
  }

  const count = steps.length;
  let end = count;
  if (cursor !== null && cursor !== undefined) {
    const parsed = parseCursor(cursor);
    if (!parsed) throw Object.assign(new Error('游标无效'), { code: 'bad-request' });
    const at = steps.findIndex((step) => sameIdentity(step, parsed));
    if (at < 0) throw Object.assign(new Error('游标无效'), { code: 'bad-request' });
    end = at;
  }
  const start = Math.max(0, end - limit);
  const page = steps.slice(start, end);
  const body = {
    steps: page,
    hasMore: page.length > 0 && (start > 0 || truncated),
    count,
    bytes: JSON.stringify(page).length,
  };
  if (page.length > 0) body.nextCursor = stepIdentity(page[0]);
  return body;
```

</details>

#### 缺口

- 没有断线换线和服务重启组合下的重试结果。
  **影响**：不能外推两个版本的跨重启送达保证。
  **进一步探讨**：用不含敏感内容的同一测试消息进行正常的客户端恢复和历史回查。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 线路选择、自检和助手下载会改变什么维护成本？

**研究主题**：效果与总成本、工程质量与复用

#### 完整回答

局域网地址还是手机优先候选；版本增加可接受的网络接口筛选规则，并在手机候选组按地址去重追加本机公网 IPv4 选项。候选地址可公布只说明代码选中它，设备、路由、防火墙或业务监听依旧会影响可达性。本机配对自检按目标选择直连检测方式，避免把适合本地的候选只按系统代理路径理解。发现广播、实际监听、配对候选与远端线路的状态分别查验，界面其中一项成功不能代替另外几项。已有的稳定外壳把传输进程所有权和可换代业务分开，减少单次业务更新时完全重新建立连接的需求；仍需关注助手与外壳版本条件和失败清理。

一次性配置包括移动端、宿主和线路，持续投入包括助手进程、设备管理、连接流量和人为排障。新版共用助手下载能在部分文件匹配时续传、超时时给出失败并在存在预期摘要时验证，避免把坏内容继续当作可用更新。摘要能检查字节与预期的一致性，预期值和发行来源的信任仍需管理。作者所述自检改善、本地线路质量和公网带宽费用均没有本次部署或测量依据。

#### 证据与依据

**依据 1 · 源码核查**：[lib/relay/lan-network.cjs:412-439](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/relay/lan-network.cjs#L412-L439)

官方线路上报口径和手机侧公网候选补充相互区分。

<details>
<summary>查看原文（28行）</summary>

```text
function advertisedCandidates(port, interfaces = os.networkInterfaces(), opts = {}) {
  try {
    const lan = lanCandidates(port, interfaces, opts)
    if (lan.length > 0) return lan
    return publicCandidates(port, interfaces)
  } catch {
    return []
  }
}

/**
 * 手机侧候选末尾补一条**本机真实公网 IPv4** 兜底（反馈 2832）：Windows 移动热点 / ICS 的
 * 虚拟网卡常挂 192.168.137.1，是机器上唯一的 LAN 候选；真网卡直挂公网的用户，二维码里就只有
 * 这一条从手机侧拨不通的死地址，公网 IPv4 被「有私网就只给私网」压住。
 *
 * 热点网卡是合法局域网（手机连电脑热点、macOS 互联网共享 bridge100/ap*），**不按名字滤掉**；
 * 改为在手机侧合并点补公网兜底，LAN 仍排在最前、保住同 Wi-Fi 的快路径。
 *
 * 只追加、不替换，而且**不动 `advertisedCandidates`**：后者还被总控上报当成 kind:'lan'，
 * 把公网地址塞进去会让它被误标成局域网。按 url 去重，已经在那份清单里的公网地址不重复加。
 */
function withPublicIpv4Fallback(list, port, interfaces = os.networkInterfaces()) {
  const rest = Array.isArray(list) ? list : []
  let publicList = []
  try { publicList = publicCandidates(port, interfaces) } catch { /* 枚举异常：原样退回 */ }
  const seen = new Set(rest.filter(Boolean).map((item) => item.url))
  const fallback = publicList.filter((item) => item && item.url && !seen.has(item.url))
  return fallback.length ? [...rest, ...fallback] : rest
```

</details>

**依据 2 · 源码核查**：[lib/relay/pairing-check.cjs:175-195](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/relay/pairing-check.cjs#L175-L195)

按目标可用条件判定并选择相应自检方式。

<details>
<summary>查看原文（21行）</summary>

```text
async function probeTarget(target, timeoutMs, local) {
  if (target.transport === 'tcp') {
    const url = new URL(target.url);
    const port = Number(url.port);
    if (!url.hostname || !Number.isInteger(port) || port <= 0) return { ...target, local, ok: false, error: 'bad-target' };
    return { ...target, local, ...(await probeTcp(url.hostname, port, timeoutMs)) };
  }
  if (!/^https?:\/\//i.test(target.url)) return { ...target, local, ok: false, error: 'bad-target' };
  // 拨自己的地址直连，不走全局 fetch：它在环境代理下会把本地目标也送进代理。
  // 外部线路照旧用 fetch，现有口径不变；local 由 pairingCheck 用已有判据算好，这里不另分类。
  const probed = local
    ? await probeHttpDirect(target.url, timeoutMs)
    : await probeHttp(target.url, timeoutMs);
  return { ...target, local, ...probed };
}

/**
 * 汇总：能不能去扫码。
 *
 * @param {Array<{local: boolean, ok: boolean}>} results
 */
```

</details>

**依据 3 · 源码核查**：[lib/index.js:52-68](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/index.js#L52-L68)

传输进程由稳定外壳持有，更新有连接同意状态机。

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx) {
  const runtime = createRuntime()
  // 传输进程（sidecar / FRP / 总控上报）由稳定外壳持有，跨代存活；细节在 shell/transport-host.js。
  installTransportHosts(ctx)
  const deviceOta = createDeviceOta({ installed: installedVersion, runtime })
  // 跑着的外壳的指纹。它必须在**启动时**算：之后盘上那份可能已经被市场换掉了。
  const runningShellHash = updater.shellFingerprint(path.dirname(path.dirname(fileURLToPath(import.meta.url))))
  const updateState = {
    checking: false,
    lastCheckedAt: null,
    lastError: null,
    result: null,
    lastApply: null,
    appliedAt: null,
  }
  // 「有手机连着就先问一声」的状态机：自动更新 tick 用它决定装还是先停。
  const updateConsent = createUpdateConsent()
```

</details>

**依据 4 · 源码核查**：[lib/shared/binary-download.cjs:76-104](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/shared/binary-download.cjs#L76-L104)

下载处理等待时限和已有字节计数的恢复条件。

<details>
<summary>查看原文（29行）</summary>

```text
  const armIdle = () => {
    if (!controller) return;
    clearTimeoutImpl(idleTimer);
    idleTimer = setTimeoutImpl(() => { timedOut = true; controller.abort(); }, idleMs);
  };
  if (controller) {
    armIdle();
    hardTimer = setTimeoutImpl(() => { timedOut = true; controller.abort(); }, hardMs);
  }
  try {
    const resume = partialBytes > 0 && sizeOf(targetPath) === partialBytes;
    const init = controller ? { signal: controller.signal } : {};
    if (resume) init.headers = { Range: `bytes=${partialBytes}-` };
    const response = await doFetch(url, init);
    if (!response) throw new Error('无响应');
    const status = statusOf(response);
    let append = false;
    if (resume) {
      if (status === 206) {
        const range = headerOf(response.headers, 'content-range');
        const match = /^bytes\s+(\d+)-/.exec(range.trim());
        append = Boolean(match && Number(match[1]) === partialBytes);
      } else if (status === 200) {
        append = false; // 服务端忽略 Range：从头重写，不拼字节。
      } else {
        throw new Error(`HTTP ${status}`);
      }
    } else if (!(status >= 200 && status < 300)) {
      throw new Error(`HTTP ${status}`);
```

</details>

**依据 5 · 源码核查**：[lib/shared/binary-download.cjs:136-158](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/shared/binary-download.cjs#L136-L158)

超时、摘要不符与成功分开处理。

<details>
<summary>查看原文（23行）</summary>

```text
    }
    if (timedOut) {
      return {
        ok: false,
        code: 'download-failed',
        message: `本源 ${Math.max(1, Math.round(idleMs / 1000))} 秒内没下完（本机时限，不是连不上）`,
        partialBytes: written,
        timedOut: true,
      };
    }
    const got = hash.digest('hex');
    if (expectedSha256 && got !== expectedSha256) {
      try { fs.rmSync(targetPath, { force: true }); } catch { /* 半截坏字节也不留 */ }
      return {
        ok: false,
        code: 'checksum',
        message: `下载内容的 sha256 与预期不一致（预期 ${expectedSha256}，实际 ${got}）`,
        partialBytes: 0,
        timedOut: false,
      };
    }
    return { ok: true, path: targetPath, bytes: written, sha256: got };
  } catch (error) {
```

</details>

#### 缺口

- 缺少在各操作系统、代理和局域网／中转条件下的连通率、耗时及运维投入。
  **影响**：无法量化可用窗口或成本收益。
  **进一步探讨**：记录直接访问、已授权的移动线路和故障回退三种正常操作的投入与状态。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 哪些观察足以支持下一步采用，如何降低故障中的盲重试？

**研究主题**：采用判断、新假设与验证

#### 完整回答

已有 DSH 主机、反复离开桌面又需要续聊的人适合关注该插件。源码足以解释一条普通消息怎样回到原会话并显示部分进度。设备、管理网络及中转退出条件仍依赖部署；只有这些条件可解释且测试能够回查消息及确认撤销，才值得进一步扩大使用范围。若测试不能确认旧设备已经退出，应停止跨网接入，回到可信桌面会话。

待验证的改进是把宿主接收、历史回读、预期关闭的设备流及远端撤销分别显示。依据是现有设计已返回不同阶段的信号，只是它们不能互相推出。可在独立测试会话以同一手机和宿主条件比较现有提示与分段回执，记录重复动作数、错误当作成功的次数和回桌面的耗时；若重复或误判没有减少，或额外状态让操作者更难判断下一步，就不支持假设。

#### 证据与依据

**依据 1 · 源码核查**：[lib/mobile/session-delivery.js:42-72](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/mobile/session-delivery.js#L42-L72)

历史回读信号与提交成功语义不同，可用于分段确认。

<details>
<summary>查看原文（31行）</summary>

```text
async function handleSessionDelivery(ctx, req, res) {
  const url = new URL(req.url, 'http://x');
  const sessionId = (url.searchParams.get('sessionId') || '').trim();
  const clientMessageId = (url.searchParams.get('clientMessageId') || '').trim();
  if (!sessionId || !clientMessageId || sessionId.length > PARAM_MAX || clientMessageId.length > PARAM_MAX) {
    return sendJson(res, 400, { ok: false, error: { code: 'bad-request', message: '需要 { sessionId, clientMessageId }' } });
  }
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
}

module.exports = { handleSessionDelivery, DELIVERY_HISTORY_WINDOW };
```

</details>

**依据 2 · 源码核查**：[lib/routes/control-plane.js:1436-1455](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/lib/routes/control-plane.js#L1436-L1455)

撤销回执区分本地与中转来源，可用于事后核对。

<details>
<summary>查看原文（20行）</summary>

```text
  registerRoute({ kind: 'exact', path: '/api/relay/revoke-all', handler: localOnly('POST', async (_req, res) => {
    const deviceIds = [...new Set((credentials.listDevices?.(state.instanceId) || []).map(device => device.deviceId).filter(Boolean))]
    // 清除所有授权 = 中转清空本实例全部设备授权 + 本机吊销局域网设备凭据 +
    // 轮换 lanSecret/配对码。三处都要做：只清中转的话，同网设备仍能用旧的
    // `dshc_` 凭据直连宿主，而移动端的「撤销全部授权」正是在要求它们全部失效。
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
```

</details>

**依据 3 · 作者声明**：[README.md:103-118](https://github.com/WNLUO/dsh-mobile-plugin/blob/9810b7bb3d7cbf4e2714e5c2213ca1227cb45937/README.md#L103-L118)

作者关于离席任务的例子支持目标人群，未提供采用或故障率测量。

<details>
<summary>查看原文（16行）</summary>

```text

## 为什么做这个

DeepSeek Harness 跑在电脑上，但我不是一直坐在电脑前。出门、在别的房间、躺床上，想知道刚才那个任务跑到哪一步了，或者它正卡在一个要我点的审批上，只能走回去。

这个插件的出发点就这么窄：不是把整个 DeepSeek Harness 塞进手机屏幕，而是让人离开电脑之后，还能看见、还能接着聊、还能把该点的那一下点掉。

所以有两条线是硬的。一条是网络：不要求公网 IP、不要在路由器上开端口、不要为了用一次去配 DDNS，插件从内网主动往外出，手机顺着回来。另一条是能力：手机上只开需要的那几个口子，能看会话、能审批、能传文件、能改点配置，但不把 shell 和任意文件写入递到手机上 —— 手机丢了或者被人捡到，损失是可估的。

## 和别的方案比

**用手机浏览器开 DeepSeek Harness 的网页**：不用装东西，但每次都得记住地址，界面按桌面尺寸排，在手机上要靠缩放拖拽；没有推送，离开页面就什么都不知道；审批那种要点准的东西最难用。

**远程桌面**：本质还是操作那块屏幕，手机只是个显示器。网络断了就是黑屏，小屏上做任何事都要先放大。

**各家 AI 助手的手机 App**：那些跑在厂商的服务器上，会话、文件和额度都在别人那儿。这里连的是你自己电脑上那个 DeepSeek Harness，模型是你配的，文件在你硬盘上。
```

</details>

#### 缺口

- 没有用户对照实验和现场撤销数据。
  **影响**：无法证明新提示会减少误操作。
  **进一步探讨**：限定测试会话与测试设备，用同一故障条件对照两种提示。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

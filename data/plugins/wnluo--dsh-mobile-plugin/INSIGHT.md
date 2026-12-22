# DSH 移动端插件

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[7a62384](https://github.com/WNLUO/dsh-mobile-plugin/tree/7a623847742a112a3035195dc4bba22d7ff3df60)

<!-- BEGIN META -->
[![GitHub ★ 1,062](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C062&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/WNLUO/dsh-mobile-plugin) [![npm 30d 11,830,514](https://img.shields.io/static/v1?label=npm+30d&message=11%2C830%2C514&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile-plugin) [![最新发布 2026-12-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile-plugin)
<!-- END META -->

> **功能**：为 DSH 手机应用提供移动 API、会话查看和中转客户端。

> **亮点**：按父会话取子任务缩小了手机核对范围，宿主收据还能补足历史写入前的空档。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：空列表未必代表无任务。更新等待会到期，且送达与执行结果需分别核验。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 离桌后如何核对同一任务的子会话？](#detail-section-11)
  - [Q02 · 断连后怎样区分已受理、已完成与已撤销？](#detail-section-12)
  - [Q03 · 在线时插件更新一定会等用户同意吗？](#detail-section-13)
  - [Q04 · 把运行版本和收据并排展示能减少误重发吗？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要离桌跟踪多项子任务的维护者可用手机查同一父会话。[Q01](#research-q01)

回桌面直接查历史省去配对和线路维护，但需等待返回。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 设备管理 | 配对及撤销 | 需回查活动连接 |
| 团队查看 | 按父会话查看子任务 | 空投影有歧义 |
| 投递查询 | 核实宿主收件 | 历史和收据有限 |
| 更新等待 | 在线时暂缓切换 | 存在截止时间 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与网页服务 | 必需 | 托管移动接口 | 无法接入 |
| 手机与可达线路 | 必需 | 跨设备读写 | 回到桌面 |
| 凭据库 | 撤销必需 | 管理设备 | 无法完成注销 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 维护者配对测试手机 | 比对目标父会话 |
| 观察 | 使用者发送无副作用提示 | 核对桌面历史与序号 |
| 退出 | 管理员撤销测试设备 | 复查连接并停止测试线路 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 手机和网络投入未知 | 准备宿主与测试账号 | 需可达线路 |
| 持续 | 流量和模型费用待测 | 核实看板与收件 | 更新可能打断 |
| 恢复 | 重连费用未知 | 检查版本和重复消息 | 旧收据会过期 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 离桌查看 | 按父会话筛选 | 手机显示完整性 |
| 消息确认 | 回查两类记录 | 任务完成和节时 |

> **思考**：空列表未必代表无任务。更新等待会到期，且送达与执行结果需分别核验。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：按父会话取子任务缩小了手机核对范围，宿主收据还能补足历史写入前的空档。[Q01](#research-q01) [Q02](#research-q02)

传输与实现生命周期分开，复用前提是运行版本和设备连接可观察。[Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

空列表未必代表无任务。更新等待会到期，且送达与执行结果需分别核验。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

仅观察。用测试设备对齐父会话和收据，状态不一致就暂停重发，撤销设备并回桌面核查。[Q02](#research-q02) [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码覆盖桌面入口、设备撤销、子任务、送达与自动更新。未执行插件或测试手机。 并列显示运行版本和受理状态可能减少误发，若漏发增加则放弃。[Q04](#research-q04)

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、lib/impl.js、lib/client.js、lib/routes/mobile-api.js、lib/mobile/sessions.js、lib/mobile/session-send.js、lib/mobile/delivery-receipts.js、lib/mobile/session-delivery.js、lib/mobile/paired-devices.js、lib/shell/auto-updater.js、lib/shell/update-consent.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码覆盖桌面入口、设备撤销、子任务、送达与自动更新。未执行插件或测试手机。
- 下一步：模拟断连后核对单次投递与活动连接。

**分析版本**

- **仓库**：[WNLUO/dsh-mobile-plugin](https://github.com/WNLUO/dsh-mobile-plugin)
- **版本号**：0.5.209（[固定提交 7a62384](https://github.com/WNLUO/dsh-mobile-plugin/tree/7a623847742a112a3035195dc4bba22d7ff3df60)）
- **版本日期**：2026-12-21（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

并列显示运行版本和受理状态可能减少误发，若漏发增加则放弃。[Q04](#research-q04)

模拟断连后核对单次投递与活动连接。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 50 | 5504 | — | — | 107265 |
| .js | source | 267 | 75307 | 51715 | 19345 | — |
| .mjs | source | 28 | 5668 | 4264 | 1021 | — |
| .cjs | source | 142 | 32185 | 23114 | 7421 | — |
| .cjs | test | 452 | 120745 | 99075 | 13179 | — |
| .ts | source | 43 | 16198 | 14202 | 1633 | — |
| .tsx | source | 55 | 14083 | 11182 | 2282 | — |
| .mjs | test | 3 | 644 | 515 | 81 | — |

</details>

**活跃度**

[![Issue 未关闭 12](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=12&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 85](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=85&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 77](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=77&color=737b86&logo=github)](https://github.com/WNLUO/dsh-mobile-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：移动会话如何在断连和插件更新时可核对地继续？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 离桌后如何核对同一任务的子会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

需要跟踪多名子代理的维护者，离桌前可在设置中准备移动连接。补丁挂载桌面外壳，宿主提供 webServer，外壳安装分派器并启动实现，移动路由接入配对批准与凭据服务。手机按父会话查询团队，服务端筛出来源为子代理且父标识匹配的行，叠加设备视图后返回。相比等回电脑再翻全量会话，手机只需读取一组任务。但首次生成投影失败时可能成功返回空列表，不能认定团队已结束。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:2-20](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/package.json#L2-L20)

作者说明与双端导出

<details>
<summary>查看原文（19行）</summary>

```text
  "name": "dsh-mobile-plugin",
  "version": "0.5.209",
  "description": "Mobile API (/api/mobile/v1) and relay client for the DSH mobile app — desktop profile build (dsh 0.2.x / 0.3.x, peers resolved by the host)",
  "license": "MIT",
  "icon": "./icon.png",
  "engines": {
    "dsh": ">=0.2.0-0 || ^0.3.0-0"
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

**依据 2 · 源码核查**：[cordis.patch.yml:18-21](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/cordis.patch.yml#L18-L21)

桌面挂载

```text
# 无头宿主的挂载点。
- insert:
    - id: dsh-mobile
      name: 'dsh-mobile-plugin'
```

**依据 3 · 源码核查**：[lib/index.js:160-167](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/index.js#L160-L167)

注册依赖及缺失分支

```text
  // 分派器归外壳；只有实现代拿到的 webServer 包装参与 staging，不改宿主的共享方法。
  ctx.effect(() => {
    const server = ctx.webServer
    const outer = server?.register
    const outerUpgrade = server?.registerUpgrade
    if (typeof outer !== 'function') return () => {}
    runtime.installDispatch(server, outer, outerUpgrade)
    return () => runtime.detach()
```

**依据 4 · 源码核查**：[lib/index.js:220-225](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/index.js#L220-L225)

启动实现

```text
  runtime
    .start(ctx, { log })
    .then(() => {
      log('info', 'dsh-mobile-plugin: 已装载 %s（来源 %s）', runtime.status().version, runtime.status().source)
      // 每 2 分钟让已落盘的正式版接管 OTA，并补上「盘上比运行中新」的那次换代（补换代不
      // 受开关管：它不下载任何东西）；自动安装由开关控制，开着就不等正在跑的对话。
```

**依据 5 · 源码核查**：[lib/impl.js:875-889](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/impl.js#L875-L889)

接入移动路由

<details>
<summary>查看原文（15行）</summary>

```text
  mount('移动端路由', () => registerMobileRoutes({
    registerRoute,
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
    // 一样必须包在 ctx.effect 里，否则插件重载时重复注册会直接抛错。
    registerUpgradeRoute: (route) => mountRoute(route, true),
```

</details>

**依据 6 · 源码核查**：[lib/client.js:3155-3166](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/client.js#L3155-L3166)

网页设置入口

<details>
<summary>查看原文（12行）</summary>

```text
        ctx.slots.inject('settings.section', () => ctx.slots.register({
          name: 'settings.section',
          id: 'mobile',
          order: 20,
          label: () => t('nav'),
          locale: NS,
          inject: () => ({ t }),
        }, MobileSettingsSection));
        // 侧边栏底部那颗手机图标：它是设置那一项的快捷方式，进的是同一个页面。走外壳给插件
        // 留的动作位注册（`name` 与 `inject()` 的路径必须是同一个槽名，改一处不报错、只是
        // 静默挂不上）；展开态再自己插进设置那一行，细节见 `MobileWebEntry` 上面那段注释。
        ctx.slots.inject(FOOTER_SLOT, () => ctx.slots.register({
```

</details>

**依据 7 · 源码核查**：[lib/routes/mobile-api.js:905-914](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/routes/mobile-api.js#L905-L914)

设备配对依赖

<details>
<summary>查看原文（10行）</summary>

```text
  const pairHandler = pairing.createPairHandler({
    state,
    core,
    credentials: credentialsEntry(),
    pairingApproval,
    // 配对响应顺手把宿主当前的直连候选带回去（与 `/connection-info` 同一份取值）：
    // 手输公网地址配对时没有二维码，这是手机拿到内网地址的唯一机会。
    lanCandidates: safeLanCandidates,
    ipv6Candidates: safeIpv6Candidates,
    lanPort: lanPortInUse,
```

</details>

**依据 8 · 源码核查**：[lib/routes/mobile-api.js:1027-1029](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/routes/mobile-api.js#L1027-L1029)

子会话路由

```text
  // 一条会话直接派出去的子会话（侧栏清单不再带子会话行，团队看板按父会话取这一份）。
  route('/api/mobile/v1/session/children', sessions.handleSessionChildren)
  route('/api/mobile/v1/session/messages', sessions.handleMessages)
```

**依据 9 · 源码核查**：[lib/mobile/sessions.js:257-273](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/mobile/sessions.js#L257-L273)

父子筛选与空投影

<details>
<summary>查看原文（17行）</summary>

```text
async function handleSessionChildren(ctx, req, res) {
  const sessionId = (new URL(req.url, 'http://x').searchParams.get('sessionId') || '').trim();
  if (!sessionId) return sendJson(res, 400, { ok: false, error: { code: 'bad-request', message: '缺少 sessionId' } });
  const deviceKey = canonicalDeviceKey(req);
  const projection = sessionListProjectionOf(ctx);
  if (!Array.isArray(projection.rows)) {
    try {
      await buildSessionsResponse(ctx, deviceKey);
    } catch { /* 下面按空列表回，别把一次宿主抖动变成错误弹窗 */ }
  }
  const children = (projection.rows || []).filter((row) => row && row.base
    && row.base.origin === 'subagent' && row.base.parentSessionId === sessionId);
  const { rows } = applyDeviceOverlay(ctx, deviceKey, children);
  // 不要预览：看板只用标题 / 运行态 / 上一轮结果，为它读历史是白花。
  const { body } = bodyFromRows(rows, null, Date.now());
  sendJson(res, 200, { ok: true, items: body.items, generatedAt: body.generatedAt });
}
```

</details>

#### 缺口

- 未核对手机实际渲染。
  **影响**：空看板可能误导用户。
  **进一步探讨**：对照桌面已知的子会话标识和状态。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 断连后怎样区分已受理、已完成与已撤销？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

普通提示按会话与客户端消息标识进入防重函数。回查既看内存和未过期的落盘收据，也查近期历史，任一命中即可报告送达；只有历史匹配才可能带序号。这可以覆盖受理后历史尚未更新的间隔，但无法证明任务完成。收据写失败不会改变发送结果，过期后若历史窗口也未命中，不能据此盲发。设备退出另有路径，先撤销凭据，再尝试关闭流、撤销票据和通知。关闭数与撤销数分别返回，凭据库不可用时直接报错。

#### 证据与依据

**依据 1 · 源码核查**：[lib/mobile/session-send.js:104-111](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/mobile/session-send.js#L104-L111)

提示投递键与回执回调

```text
  // 端点自己生成的 `mobile-prompt-<uuid>` —— App 那边 `clientMessageId` 永远对不上，
  // 只能靠「同文本 + 同图数」猜着认领乐观行（实时帧里的图一旦漏读，张数对不上就彻底认领不了）。
  const request = clientMessageId ? { ...payload, requestId: rpcId } : payload;
  if (!clientMessageId) return callSessions(ctx, 'prompt', request, rpcId);
  // 同一个 clientMessageId 在本会话里只承诺一次：内核重试、以及隔了几分钟用户手点的
  // 那次，都拿同一份结果（口径见 session-cache 的 `promptOnceFor`）。
  return promptOnceFor(ctx, `${payload.sessionId}:${clientMessageId}`, () => callSessions(ctx, 'prompt', request, rpcId), rememberHostAccepted);
}
```

**依据 2 · 源码核查**：[lib/routes/mobile-api.js:1065-1067](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/routes/mobile-api.js#L1065-L1067)

投递查询挂载

```text
  // 会话正文）。只读、只看最近一窗，见 mobile/session-delivery.js。
  route('/api/mobile/v1/session/delivery', sessionDelivery.handleSessionDelivery)
  // 正文水位探针：App 进对话前先问一句「这条会话的正文到哪个水位了」，跟本地缓存水位
```

**依据 3 · 源码核查**：[lib/mobile/delivery-receipts.js:60-82](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/mobile/delivery-receipts.js#L60-L82)

写失败和读取过期处理

<details>
<summary>查看原文（23行）</summary>

```text
    entries[key] = { acceptedAt: at };
    saveReceipts(file, entries);
  } catch {
    /* 第三道防线写不进去，不改变这次发送的结果 */
  }
}

/**
 * 回查用：这一投递身份是不是已经被宿主收下过（按 ctx 看内存表 + 看盘）。
 *
 * 内存表只认拿到成功信封的那一条（`accepted`），还在飞的不算 —— 那种时候把手机端的发件箱
 * 划掉，请求一失败就真丢了。盘上的回执是同一件事的持久副本，插件重启后靠它接手。
 * 文件坏 / 不存在 / 过期都当没收到，绝不抛给回查路由。
 */
function wasHostAccepted(ctx, key, at = Date.now()) {
  try {
    const record = sendIdempotencyStateOf(ctx).get(key);
    if (record && record.accepted === true) return true;
    const entry = readReceipts(deliveryReceiptFile())[key];
    return Boolean(entry && typeof entry === 'object' && Number.isFinite(entry.acceptedAt) && entry.acceptedAt > at - DELIVERY_RECEIPT_TTL_MS);
  } catch {
    return false;
  }
```

</details>

**依据 4 · 源码核查**：[lib/mobile/session-delivery.js:45-67](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/mobile/session-delivery.js#L45-L67)

回执与历史合并

<details>
<summary>查看原文（23行）</summary>

```text
  const signal = requestSignal(res);
  // 持久回执补上「宿主收下了、user/message 还没写出」那一段；内存表由查询函数一并看。
  const accepted = wasHostAccepted(ctx, `${sessionId}:${clientMessageId}`);
  const { value, error } = unwrap(await callSessions(ctx, 'history', { sessionId, maxMessages: DELIVERY_HISTORY_WINDOW }, 'mobile', signal));
  if (signal.aborted) return;
  if (!accepted && error) {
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
    delivered: Boolean(hit) || accepted,
    ...(hit && typeof hit.seq === 'number' ? { seq: hit.seq } : {}),
  });
```

</details>

**依据 5 · 源码核查**：[lib/routes/mobile-api.js:1270-1279](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/routes/mobile-api.js#L1270-L1279)

设备列表及撤销接线

<details>
<summary>查看原文（10行）</summary>

```text
  route('/api/mobile/v1/paired-devices', (ctx, req, res) => pairedDevices.handlePairedDevices(req, res, {
    store: credentials,
    instanceId: state.instanceId || '',
  }))
  route('/api/mobile/v1/paired-devices/revoke', (ctx, req, res) => pairedDevices.handlePairedDevicesRevoke(req, res, {
    store: credentials,
    instanceId: state.instanceId || '',
    dropDeviceStreams: typeof dropDeviceStreams === 'function' ? dropDeviceStreams : undefined,
    ticketStore: transferTickets,
  }))
```

</details>

**依据 6 · 源码核查**：[lib/mobile/paired-devices.js:167-198](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/mobile/paired-devices.js#L167-L198)

凭据、连接与异步通知各自处理

<details>
<summary>查看原文（32行）</summary>

```text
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
  // 票随设备一起作废：它还攥在手里的券不删，被撤销的设备照样能把新手机配进来。
  // 撤券失败不挡吊销回执 —— 本地凭据已经没了，下一张券它本来就领不到。
  try {
    if (deps.ticketStore && typeof deps.ticketStore.revokeIssuedBy === 'function') {
      deps.ticketStore.revokeIssuedBy(instanceId, deviceId);
    }
  } catch { /* 尽力：撤券失败不影响吊销已经落地 */ }
  // 回包之后再撤推送登记：总控可达性不该拖慢一次已经落地的本地吊销。
  afterResponse(res, () => revokePushedNotifications(deviceId).catch(() => false));
  return sendJson(res, 200, { ok: true, revoked, closed });
```

</details>

#### 缺口

- 没有断网重连和退出后的设备实测。
  **影响**：无法保证只执行一次或所有连接同时退出。
  **进一步探讨**：用无副作用测试消息核对桌面记录、序号和注销后的连接状态。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 在线时插件更新一定会等用户同意吗？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

不会无限等待。外壳将传输进程与可替换实现分开，以复用连接基础。自动检查把多路连接数转成活跃标记，检测失败回落到未活跃。对可更新版本，有活跃连接时可暂缓，达到等待截止后仍允许更新。更新成功或异常都尝试恢复暂停的线路。维护者需区分传输进程存活、运行版本变化和消息送达；即使自检可用也需单独确认手机能访问，公网中转的费用和维护量取决于部署。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:52-58](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/index.js#L52-L58)

外壳管理传输进程

```text
export function apply(ctx) {
  const runtime = createRuntime()
  // 传输进程（sidecar / FRP / 总控上报）由稳定外壳持有，跨代存活；细节在 shell/transport-host.js。
  installTransportHosts(ctx)
  const deviceOta = createDeviceOta({ installed: installedVersion, runtime })
  // 跑着的外壳的指纹。它必须在**启动时**算：之后盘上那份可能已经被市场换掉了。
  const runningShellHash = updater.shellFingerprint(path.dirname(path.dirname(fileURLToPath(import.meta.url))))
```

**依据 2 · 源码核查**：[lib/index.js:131-144](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/index.js#L131-L144)

更新后恢复及错误处理

<details>
<summary>查看原文（14行）</summary>

```text
  async function applyUpdate(options = {}) {
    const { force = false, auto = false } = options
    // 真要装了：之前记的「待确认 / 推迟」就作废了（手动允许、或自动兜底都走到这儿）。
    updateConsent.clear()
    try {
      const result = await updater.performUpdate({ runtime, base, hostService, updateState, force, auto, log, beforeInstall: snapshotRunning, runningShellHash })
      // 换代成功后也补一次恢复：这条线路若因指纹未变而沿用了被暂停的旧 door，需要拉回来；
      // 真重建了/正在跑则 status.running 为真、resume 自动跳过。没换过去也把旧的拉回。
      await tailcatGate.resume()
      return result
    } catch (error) {
      await tailcatGate.resume()
      throw error
    }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:151-158](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/index.js#L151-L158)

读取连接数与缺失回落

```text
  const autoUpdater = createAutoUpdater({
    consent: updateConsent,
    check,
    applyUpdate,
    log,
    runningVersion: () => { try { return runtime.status()?.version ?? null } catch { return null } },
    activeMuxConnections: () => { try { const h = hostService('dshMobileTransportMux'); return h && typeof h.activeMuxConnections === 'number' ? h.activeMuxConnections : 0 } catch { return 0 } },
  })
```

**依据 4 · 源码核查**：[lib/shell/auto-updater.js:14-44](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/shell/auto-updater.js#L14-L44)

自动检查与等待决策

<details>
<summary>查看原文（31行）</summary>

```text
export function createAutoUpdater({ consent, check, applyUpdate, log = () => {}, runningVersion = () => null, activeMuxConnections = () => 0 }) {
  const appActive = () => {
    try {
      return Number(activeMuxConnections()) > 0;
    } catch {
      return false;
    }
  };

  /**
   * 自动更新的一拍：查到有没有新版，再按「有没有手机连着 / 有没有推迟」决定装还是先停。
   *
   * 有人连着就停住等确认（最多 10 分钟，见 `shell/update-consent.js`）；没人用照旧直接装。
   * 手动更新（手机上点「更新」）不走这条，直接 `applyUpdate`。
   */
  async function tick() {
    const result = await check();
    const decision = consent.evaluate({
      runningVersion: (() => { try { return runningVersion(); } catch { return null; } })(),
      latestVersion: result?.latestVersion ?? null,
      updateAvailable: result?.updateAvailable === true,
      appActive: appActive(),
    });
    if (decision.action !== 'update') {
      if (decision.action === 'hold') {
        log('info', 'dsh-mobile-plugin: 有手机正连着，插件更新先等用户确认（%s）', decision.status.pendingVersion ?? '');
      }
      return null;
    }
    return applyUpdate({ auto: true });
  }
```

</details>

**依据 5 · 源码核查**：[lib/shell/update-consent.js:56-73](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/shell/update-consent.js#L56-L73)

无人连接和等待过期的行为

<details>
<summary>查看原文（18行）</summary>

```text
    if (snoozeUntil) snoozeUntil = 0; // 推迟到点了，作废

    // 没人在用：照旧直接装。
    if (!appActive) {
      clearPending();
      return { action: 'update', status: status() };
    }

    // 有人连着：进入等待。换了目标版本就重排一次窗口（绝不先更旧的再更新的）。
    if (!pending || pending.version !== latestVersion) {
      pending = { version: latestVersion, since: t, deadline: t + windowMs };
    }
    // 等过上限还没人理：当他不在，直接装。
    if (t >= pending.deadline) {
      return { action: 'update', status: status() };
    }
    return { action: 'hold', status: status() };
  }
```

</details>

#### 缺口

- 未测更新期间连接连续性。
  **影响**：不能保证无人值守任务没有中断。
  **进一步探讨**：在测试时段记录更新前后运行版本、连接状态和消息收据。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 把运行版本和收据并排展示能减少误重发吗？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

建议观察。版本切换和会话历史刷新彼此独立，用户可能把暂时空白当成发送失败。可在同样的模拟断连任务中，对照仅提示重连、并列展示版本与受理状态、回桌面手工核查三种办法，比较每次正确接续所需工时、流量、重复消息及遗漏。若误重发未降或漏发增加，则放弃这一界面方案。少量偶发任务直接回电脑核对更省事。

#### 证据与依据

**依据 1 · 源码核查**：[lib/mobile/session-delivery.js:60-67](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/mobile/session-delivery.js#L60-L67)

已送达未必有序号

```text
  const events = (value && Array.isArray(value.events)) ? value.events : [];
  const messages = deriveMessages(events);
  const hit = messages.find((message) => message.clientMessageId === clientMessageId);
  sendJson(res, 200, {
    ok: true,
    delivered: Boolean(hit) || accepted,
    ...(hit && typeof hit.seq === 'number' ? { seq: hit.seq } : {}),
  });
```

**依据 2 · 源码核查**：[lib/index.js:214-225](https://github.com/WNLUO/dsh-mobile-plugin/blob/7a623847742a112a3035195dc4bba22d7ff3df60/lib/index.js#L214-L225)

更新等待状态与运行版本可分开读取

<details>
<summary>查看原文（12行）</summary>

```text
    /** 「过一会儿」：按分钟推迟插件更新；手机在更新页点「以后再说」时调用。 */
    deferUpdate: minutes => updateConsent.snooze(minutes),
    /** 现在在等哪一版 / 推迟到什么时候（面板与手机诊断用）。 */
    consentStatus: () => updateConsent.status(),
  })

  runtime
    .start(ctx, { log })
    .then(() => {
      log('info', 'dsh-mobile-plugin: 已装载 %s（来源 %s）', runtime.status().version, runtime.status().source)
      // 每 2 分钟让已落盘的正式版接管 OTA，并补上「盘上比运行中新」的那次换代（补换代不
      // 受开关管：它不下载任何东西）；自动安装由开关控制，开着就不等正在跑的对话。
```

</details>

#### 缺口

- 缺少跨设备工作频率和网络支出。
  **影响**：无法判断投入是否可摊薄。
  **进一步探讨**：记录配对、故障恢复和设备注销所需时间及服务账单。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

# DSH Pocket

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[8953775](https://github.com/shaobeichen/dsh-pocket/tree/89537756bb0c4c45f52da43676afcee09b8d783d)

<!-- BEGIN META -->
[![GitHub ★ 3,223](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C223&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shaobeichen/dsh-pocket) [![npm 30d 26,668](https://img.shields.io/static/v1?label=npm+30d&message=26%2C668&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pocket) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pocket)
<!-- END META -->

> **功能**：用手机浏览器在局域网或经可选隧道访问电脑上的同一 DSH Web。

> **亮点**：用手机直接查看宿主同一会话，降低临时切回电脑的摩擦，见 [Q01](#research-q01)。

> **主要限制**：入口认证与 DSH 的实际权限需分别核对，重启还可能恢复留有标记的公网隧道，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 手机能否查看电脑上的同一个任务？](#detail-section-11)
  - [Q02 · 入口认证与宿主授权的关系是什么？](#detail-section-12)
  - [Q03 · 断线自动恢复和主动关闭怎样区分？](#detail-section-13)
  - [Q04 · 什么小范围试用能看清恢复和退出成本？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已在电脑端启动一次开发任务，需要从手机核对原会话状态、回到电脑继续。

留在电脑端查看同一会话，或通过已有批准的远程桌面查看。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 手机查看 | 读取既有宿主会话 | 依宿主权限 | 
 | 实时同步 | 连接同一 Web | 断链和延迟待验证 | 
 | 公网 | 可选转发 | 外部依赖及手动停止 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | Node >=22 与兼容 DSH Web | 启动 | 获取 Web 端口及能力 | 插件不能提供接入 | 
 | 独立测试 profile 及受控局域网 | 试用 | 核对同一会话与入口授权 | 继续电脑端方式 | 
 | cloudflared 及网络 | 仅外网 | 公网隧道 | 仅局域网路径可用 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 建立隔离的测试会话与宿主 | 核对局域网设置并保持公网关闭 | 
 | 查看 | 手机读取无敏感会话，电脑比对 | 同一任务状态可见 | 
 | 退出 | 关入口并验证手机无法继续 | 重启后再次核对状态 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 独立 profile 和可信局域网 | 核对宿主版本与访问设置 | 时间和兼容性未测 | 
 | 持续 | 若开公网则有第三方隧道依赖 | 管理权限、设备与重连 | 公网试用暂缓 | 
 | 退出 | 保留电脑端访问 | 验证公网恢复标记与已连接终端 | 运行时清退未测 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 接续会话 | 同一上游 DSH | 移动端全部能力与延迟 | 
 | 认证 | 分层保护及路由拒绝 | 账户、租户权限 | 
 | 恢复 | 有限重建且可手动停止 | 真实链路故障覆盖 |

> **思考**：入口认证与 DSH 的实际权限需分别核对，重启还可能恢复留有标记的公网隧道，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：用手机直接查看宿主同一会话，降低临时切回电脑的摩擦，见 [Q01](#research-q01)。

新版把 WebSocket 心跳与公网隧道恢复分别管理；维护状态应分别观察。

<a id="detail-section-5"></a>

### 1.4 主要限制

入口认证与 DSH 的实际权限需分别核对，重启还可能恢复留有标记的公网隧道，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

仅在隔离局域网用无敏感会话验证手机查看和停止。[Q04](#research-q04) 公网、共享账户或权限边界不清楚时回到电脑端。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查当前代理、宿主接线、网络恢复和关闭。未启动局域网代理、公网隧道或手机。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/index.js、lib/proxy.mjs、lib/service.mjs、lib/settings.mjs、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：读固定根挂载、宿主认证、防御判断、退避、恢复标记和移动接续。
- 下一步：在获授权测试 profile 验证登录、重启、手动关闭和断线重连。

**分析版本**

- **仓库**：[shaobeichen/dsh-pocket](https://github.com/shaobeichen/dsh-pocket)
- **版本号**：2.13.2（[固定提交 8953775](https://github.com/shaobeichen/dsh-pocket/tree/89537756bb0c4c45f52da43676afcee09b8d783d)）
- **版本日期**：2026-11-22（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同时记录链路断开、入口恢复与人工登录所需时间，区分稳定性改进与权限隔离，见 [Q04](#research-q04)。

在获授权测试 profile 验证登录、重启、手动关闭和断线重连。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .cjs | source | 1 | 17 | 17 | 0 | — |
| .mjs | source | 10 | 3575 | 2321 | 1161 | — |
| .md | source | 5 | 1115 | — | — | 17616 |
| .js | source | 6 | 4384 | 3530 | 773 | — |
| .jsx | source | 1 | 742 | 594 | 118 | — |
| .ts | source | 3 | 1225 | 709 | 459 | — |
| .tsx | source | 5 | 866 | 617 | 199 | — |
| .js | test | 27 | 6484 | 5348 | 679 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-02），可前往 [GitHub Issues](https://github.com/shaobeichen/dsh-pocket/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：维护者可否在受控局域网接续一个已有会话，并验证访问范围和退出状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 手机能否查看电脑上的同一个任务？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

入口读取已有 DSH Web 端口，代理转发实时连接到上游；因此适合需要短时间从手机核对手头开发任务的操作者。源码支持复用宿主的一条接续链。同一会话实际显示、发送能力与移动端各部件兼容要在隔离账号核对。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:258-264](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/index.js#L258-L264)

读取宿主 Web 端口。

```text
export function apply(ctx, config = {}, internals = {}) {
  const logger = ctx.logger?.(name) ?? console;
  const dshPort = internals.dshPort ?? ctx.webServer?.port;
  if (!dshPort) {
    logger.error('dsh-pocket: webServer port unavailable — cannot start proxy | 拿不到 dsh web 端口，无法启动代理');
    return () => {};
  }
```

**依据 2 · 源码核查**：[lib/index.js:405-411](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/index.js#L405-L411)

代理自动启动。

```text
  // 代理随插件自动启动（局域网二维码开箱即用，零配置）
  void service.startProxy().then((proxy) => {
    logger.info('dsh-pocket: proxy ready on :%d | 局域网代理已就绪', proxy.port);
    // 自动恢复上次开启的公网隧道（DSH 重启后 cloudflared 子进程被杀，issue #11）
    void service.restoreTunnelIfNeeded?.().catch(() => {});
  }).catch((err) => {
    logger.error('dsh-pocket: proxy start failed | 代理启动失败: %s', err?.message ?? err);
```

**依据 3 · 源码核查**：[lib/proxy.mjs:1212-1235](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/proxy.mjs#L1212-L1235)

实时连接转发和连接维护。

<details>
<summary>查看原文（24行）</summary>

```text
    const headers = loopbackAuthority({ ...req.headers }, upstream);
    const proxyReq = httpRequest({
      // 同样清掉历史遗留的 dsh-desktop-* 参数（issue #75）
      host: upstream.host, port: upstream.port, method: req.method, path: stripDesktopMarkers(req.url), headers, agent: false,
    });
    proxyReq.on('upgrade', (proxyRes, proxySocket, proxyHead) => {
      socket.write('HTTP/1.1 101 Switching Protocols\r\n');
      // 原样回传上游的 upgrade 头（Sec-WebSocket-Accept 等）
      const raw = [];
      for (const [k, v] of Object.entries(proxyRes.headers)) {
        raw.push(`${k}: ${Array.isArray(v) ? v.join(', ') : v}`);
      }
      socket.write(`${raw.join('\r\n')}\r\n\r\n`);
      if (proxyHead?.length) socket.write(proxyHead);
      // pipe 必须 end:false：默认 end:true 会在对端 FIN 时抢先 end() 对端 socket
      // （优雅 FIN），此时 teardown 的 destroy() 已无法强制关闭对方——上游只收
      // 到 FIN 进入 half-open 永不关闭（PR #56）。半关闭统一交给下面的 'end'
      // 监听 → teardown destroy（RST 强制关闭双方）。
      socket.pipe(proxySocket, { end: false });
      proxySocket.pipe(socket, { end: false });
      // 心跳注入（PR #41）：保活 + 静默断链检测（见 attachWebSocketHeartbeat）
      if (heartbeat !== false) attachWebSocketHeartbeat(socket, heartbeat ?? {});
      // 任一端断开都要清理另一端（避免上游残留僵尸连接占用 dsh 连接槽）。
      // 上游侧必须 resetAndDestroy（发 RST）：destroy() 只发干净 FIN，而上游
```

</details>

#### 缺口

- 未运行真实手机
  **影响**：无法判断延迟与状态一致性
  **进一步探讨**：用一个无敏感会话比较双方看到的状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 入口认证与宿主授权的关系是什么？

**研究主题**：功能与机制、缺陷与关键质疑

#### 完整回答

局域网入口及 PIN 默认开启；公网默认使用独立 PIN 规则。插件进程为入口会话分配独立随机密钥。新代理实现让不同登录渠道共享失败限速并在实时连接鉴权失败时拒绝连接。该保护在代理一层，宿主浏览器授权和应用能看到的数据范围仍应实际核对。旧稿的同屏授权范围不能理解成只读或租户隔离。

#### 证据与依据

**依据 1 · 源码核查**：[lib/settings.mjs:42-65](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/settings.mjs#L42-L65)

局域网访问及认证默认都是开启。

<details>
<summary>查看原文（24行）</summary>

```text
/** 局域网访问总开关：默认开启（文件缺失/损坏都视为开启）。 */
export function lanEnabled() {
  return readSettings().lanEnabled !== false;
}

/** 设置局域网访问总开关，返回新状态（持久化）。 */
export function setLanEnabled(on) {
  const s = readSettings();
  s.lanEnabled = !!on;
  writeSettings(s);
  return s.lanEnabled;
}

/** 局域网访问密码开关：默认开启（文件缺失/损坏都视为开启）。 */
export function lanAuthEnabled() {
  return readSettings().lanAuthEnabled !== false;
}

/** 设置局域网访问密码开关，返回新状态（持久化）。 */
export function setLanAuthEnabled(on) {
  const s = readSettings();
  s.lanAuthEnabled = !!on;
  writeSettings(s);
  return s.lanAuthEnabled;
```

</details>

**依据 2 · 源码核查**：[lib/index.js:326-343](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/index.js#L326-L343)

按入口分流、进程会话和上游认证依赖。

<details>
<summary>查看原文（18行）</summary>

```text
    // 访问密码（issue #13 + #18 + #24 + #33 + #66）：公网永远要密码（默认每次开启变新，
    // 用户自定义后不再轮换）；局域网按开关（默认开启；关闭后局域网扫码直连）。
    // 公网的判定是 fail closed：除了 loopback/私网 Host，一切陌生域名（含自建
    // 命名隧道的固定域名）都按公网处理、强制公网密码。
    auth: {
      // sessionKey：进程级随机密钥——登录 cookie 绑定它（会话保持，issue #33）：
      // dsh web 重启/更新后 sessionKey 变化 → 手机需重新输入
      sessionKey: randomBytes(16).toString('hex'),
      getToken: (host) => tokenForHost(host),
      getCredentialKind: (host) => credentialKindForHost(host),
      isProtected: (host) => {
        if (isLanOverrideHost(host)) return lanAuthEnabled();
        return classifyHost(host) === 'public' ? true : lanAuthEnabled();
      },
    },
    // dsh web 浏览器会话启动 token（issue #77）：新版 dsh（>= 0.1.2-alpha.1）要求根路径
    // 带一次 `?token=` 换 cookie，否则 /api 与 WebSocket 全 401。token 每次进程启动都变，
    // 所以每次请求实时从 connection 服务取；老版本没有这个方法 → 返回空，行为不变。
```

</details>

**依据 3 · 源码核查**：[lib/proxy.mjs:921-933](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/proxy.mjs#L921-L933)

认证尝试锁定时拒绝。

<details>
<summary>查看原文（13行）</summary>

```text
          if (rl.locked) {
            if (isHtmlRequest(req)) {
              res.writeHead(200, { 'content-type': 'text/html; charset=utf-8', 'cache-control': 'no-store' });
              res.end(loginPageHtml('locked', isPublic, rl.retryAfter, credentialKind));
            } else {
              res.writeHead(429, {
                'content-type': 'application/json',
                'cache-control': 'no-store',
                'retry-after': String(rl.retryAfter),
              });
              res.end('{"error":"too-many-attempts"}');
            }
            return;
```

</details>

**依据 4 · 源码核查**：[lib/proxy.mjs:1200-1209](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/proxy.mjs#L1200-L1209)

实时连接认证失败时拒绝。

<details>
<summary>查看原文（10行）</summary>

```text
      const wsAuth = authCheck(req, acceptedTokens, auth.sessionKey ?? null);
      if (token && !wsAuth.ok) {
        if (wsGuess) {
          limiter?.record(wsIp);
          log?.(`dsh-pocket: bad ws ?token= from ${wsIp} | WS 密码错误 IP: ${wsIp}`);
        }
        socket.write('HTTP/1.1 401 Unauthorized\r\nConnection: close\r\n\r\n');
        socket.destroy();
        return;
      }
```

</details>

#### 缺口

- 宿主权限粒度和不同网络拓扑未验证
  **影响**：无法确认部署的实际可见性
  **进一步探讨**：只在独立 profile 核对允许的登录和应拒绝的访问

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 断线自动恢复和主动关闭怎样区分？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

新版隧道健康管理使用有限重建和退避，只有持续健康或手动开启才清预算。主动关闭使旧重建代失效、取消退避与隧道，默认异步清自动恢复标记。普通重启与显式关闭不同，启动时发现标记会重试公网。WebSocket 心跳另管浏览器连接，其重连也不证明公网隧道、权限和出口稳定。

#### 证据与依据

**依据 1 · 源码核查**：[lib/service.mjs:404-432](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/service.mjs#L404-L432)

有限重建、累计预算和代际取消。

<details>
<summary>查看原文（29行）</summary>

```text
      tunnelHealth.consecutiveFailures = 0;
      // 预算跨「自愈事件」累计：快速隧道每次重建都会换地址/轮换密码，若隧道能启动但很快
      // 又失效（或 /ready 永远不健康），不能每轮都重置——否则等于无限重建。只有隧道连续
      // 健康运行 healthStableMs（默认 10 分钟）或用户手动重新开启，才清零预算。
      while (restartAttempt < healthMaxRestarts) {
        restartAttempt += 1;
        const backoff = healthRestartBackoffMs[Math.min(restartAttempt - 1, healthRestartBackoffMs.length - 1)] ?? 0;
        logWarn('dsh-pocket: tunnel unhealthy (%s) — rebuilding in %dms (attempt %d/%d) | 隧道失联，%dms 后自动重建（第 %d/%d 次）',
          reason, backoff, restartAttempt, healthMaxRestarts, backoff, restartAttempt, healthMaxRestarts);
        if (backoff > 0) await cancellableSleep(backoff);
        if (cancelled()) return undefined; // 等待期间用户停止/手动重开
        try {
          // 注意：这里不走公开的 startTunnel()（那是用户手动开启，会重置预算），
          // 只做「代理就绪 + 拉起隧道」，保留累计预算。
          await api.startProxy();
          if (cancelled()) return undefined;
          const url = await api.ensureTunnel();
          if (cancelled()) return undefined;
          tunnelHealth.restarts += 1;
          tunnelHealth.readyConnections = null;
          resetHealthCounters();
          logInfo('dsh-pocket: tunnel auto-rebuilt | 隧道已自动重建（公网地址：%s）', url ?? '');
          return url;
        } catch (err) {
          if (cancelled()) return undefined; // stopTunnel 中断启动：不算失败、不再重试
          tunnelHealth.lastError = err?.message ?? String(err);
          logWarn('dsh-pocket: tunnel rebuild failed (attempt %d/%d): %s | 隧道自动重建失败（第 %d/%d 次）：%s',
            restartAttempt, healthMaxRestarts, tunnelHealth.lastError,
            restartAttempt, healthMaxRestarts, tunnelHealth.lastError);
```

</details>

**依据 2 · 源码核查**：[lib/service.mjs:674-705](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/service.mjs#L674-L705)

主动关闭和启动恢复分别处理。

<details>
<summary>查看原文（32行）</summary>

```text
    stopTunnel({ keepAutoMarker = false } = {}) {
      tunnelWanted = false; // 先置意图：正在等待退避的重建循环会据此退出
      restartGeneration += 1; // 作废旧自愈 loop（退避中/启动中都要立即失效）
      interruptRestartSleep();
      healthWarm = false;
      killTunnelProcess();
      tunnelState.phase = 'idle';
      tunnelState.detail = '';
      tunnelState.startedAt = null;
      tunnelHealth.readyConnections = null;
      resetHealthCounters();
      resetRestartBudget();
      if (!keepAutoMarker) void clearAutoTunnel(); // 手动关闭后不再自动恢复
    },

    /** 启动时自动恢复上次开启的公网隧道（DSH 重启后 cloudflared 子进程被杀，issue #11）。 */
    async restoreTunnelIfNeeded() {
      logInfo('dsh-pocket: auto-restore check | 自动恢复检查：读取上次隧道状态');
      if (!autoStatePath || tunnel || tunnelPromise) return;
      let has = false;
      try {
        const raw = await readFile(autoStatePath, 'utf8');
        has = /"at"\s*:/.test(raw);
      } catch { return; } // 无标记 → 不恢复
      if (!has) return;
      logInfo('dsh-pocket: auto-restore: marker found, starting tunnel | 发现上次开启标记，尝试自动恢复');
      try {
        await api.startTunnel();
        logInfo('dsh-pocket: public tunnel auto-restored | 已自动恢复公网隧道');
      } catch (err) {
        // 恢复失败保留标记（下次启动再试）；网络问题见 README 排障
        logWarn('dsh-pocket: tunnel auto-restore failed | 自动恢复隧道失败: %s', err?.message ?? err);
```

</details>

**依据 3 · 源码核查**：[lib/proxy.mjs:764-796](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/proxy.mjs#L764-L796)

实时心跳及连接清理。

<details>
<summary>查看原文（33行）</summary>

```text
export function attachWebSocketHeartbeat(socket, { intervalMs = 30_000, missLimit = 8 } = {}) {
  let misses = 0;
  let stopped = false;
  const onInbound = () => { misses = 0; };
  const timer = setInterval(() => {
    if (stopped) return;
    // issue #221：先发 Ping 再计数。旧实现在本轮探测发出前就按「上一轮没回」
    // 自增，计数与「是否真的探测过」脱钩；且默认 2 个周期（60s）就把手机切
    // 会话 / 切前后台造成的正常空闲判成死链，用户看到反复「重新连接中」。
    if (!socket.destroyed) {
      try { socket.write(WS_PING_FRAME); } catch { /* 忽略 */ }
    }
    // 只保活、永不主动断的逃生阀（长空闲场景）
    if (missLimit <= 0) return;
    misses += 1;
    if (misses >= missLimit) {
      // 连续多个周期没有任何入站流量（连 Pong 都没有）→ 静默断链，断开让客户端重连
      socket.destroy();
      return;
    }
  }, intervalMs);
  timer.unref?.();
  socket.on('data', onInbound);
  const cleanup = () => {
    if (stopped) return;
    stopped = true;
    clearInterval(timer);
    socket.off('data', onInbound);
    socket.off('close', cleanup);
    socket.off('error', cleanup);
  };
  socket.on('close', cleanup);
  socket.on('error', cleanup);
```

</details>

#### 缺口

- 真实代理、隧道和重启未执行
  **影响**：设置 UI 不等于实际链路已关闭
  **进一步探讨**：在授权隔离环境验证显式停止后重启和链路状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么小范围试用能看清恢复和退出成本？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断、新假设与验证

#### 完整回答

选择受控局域网、独立测试 profile 和无敏感会话。保持公网关闭、局域网认证开启，验证手机能看到指定任务，然后关闭访问并核对旧设备是否仍连接。测试独立记下手机重连耗时、电脑端状态和入口是否恢复。无需为局域网同时部署公网隧道；无法证明诊断路径下的关闭时继续电脑端。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:41-45](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/package.json#L41-L45)

Cordis 及 Node 要求。

```text
  "peerDependencies": {
    "@deepseek-ai/cordis": "^4.0.1"
  },
  "engines": {
    "node": ">=22"
```

**依据 2 · 源码核查**：[lib/settings.mjs:42-65](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/settings.mjs#L42-L65)

局域网和认证能分别选择。

<details>
<summary>查看原文（24行）</summary>

```text
/** 局域网访问总开关：默认开启（文件缺失/损坏都视为开启）。 */
export function lanEnabled() {
  return readSettings().lanEnabled !== false;
}

/** 设置局域网访问总开关，返回新状态（持久化）。 */
export function setLanEnabled(on) {
  const s = readSettings();
  s.lanEnabled = !!on;
  writeSettings(s);
  return s.lanEnabled;
}

/** 局域网访问密码开关：默认开启（文件缺失/损坏都视为开启）。 */
export function lanAuthEnabled() {
  return readSettings().lanAuthEnabled !== false;
}

/** 设置局域网访问密码开关，返回新状态（持久化）。 */
export function setLanAuthEnabled(on) {
  const s = readSettings();
  s.lanAuthEnabled = !!on;
  writeSettings(s);
  return s.lanAuthEnabled;
```

</details>

**依据 3 · 源码核查**：[lib/index.js:367-405](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/index.js#L367-L405)

宿主配置入口与代理挂载。

<details>
<summary>查看原文（39行）</summary>

```text
  });

  const disposers = [];
  const disposeRpc = installPocketRpc(ctx, {
    service,
    desktop: isDesktop,
    getToken: () => getAccessToken(),
    getLanToken: () => getLanToken(),
    refreshLanToken: () => refreshLanToken(),
    getLanAuthEnabled: () => lanAuthEnabled(),
    setLanAuthEnabled: (on) => setLanAuthEnabled(on),
    getLanEnabled: () => lanEnabled(),
    setLanEnabled: (on) => setLanEnabled(on),
    getMobileRightbarEnabled: () => mobileRightbarEnabled(),
    setMobileRightbarEnabled: (on) => setMobileRightbarEnabled(on),
    getLanIpOverride: () => lanIpOverride(),
    setLanIpOverride: (ip) => setLanIpOverride(ip),
    getPinCustom: (which) => pinCustom(which),
    setCustomPin: (which, value) => setCustomPin(which, value),
    // 命名隧道配置（issue #66）：RPC 只回显脱敏视图（token 只写不读）
    getTunnelConfig: () => ({ mode: tunnelMode(), hostname: tunnelHostname(), tokenSet: tunnelToken().length > 0 }),
    // 恢复出厂设置：清空设置文件 + 重设随机密码（RPC 层已先停掉公网隧道）
    resetPocket: () => resetPocketState(),
    setTunnelConfig: ({ mode, hostname, token } = {}) => {
      const m = mode === undefined ? tunnelMode() : mode;
      if (m !== 'quick' && m !== 'named') throw new Error('未知隧道模式 | unknown tunnel mode');
      setTunnelMode(m);
      if (hostname !== undefined) setTunnelHostname(hostname);
      if (token !== undefined) setTunnelToken(token);
      return { mode: tunnelMode(), hostname: tunnelHostname(), tokenSet: tunnelToken().length > 0 };
    },
    runUpdate: internals.runUpdate ?? { currentVersion, perform: performUpdate, loadedVersion: () => loadedVersion },
    restart: internals.restart ?? (() => pocketRestart(service)),
    restartNotice: internals.restartNotice ?? consumeRestartNotice,
    log: logger,
  });
  disposers.push(disposeRpc);

  // 代理随插件自动启动（局域网二维码开箱即用，零配置）
```

</details>

**依据 4 · 源码核查**：[lib/service.mjs:674-705](https://github.com/shaobeichen/dsh-pocket/blob/89537756bb0c4c45f52da43676afcee09b8d783d/lib/service.mjs#L674-L705)

实际退出与恢复分支。

<details>
<summary>查看原文（32行）</summary>

```text
    stopTunnel({ keepAutoMarker = false } = {}) {
      tunnelWanted = false; // 先置意图：正在等待退避的重建循环会据此退出
      restartGeneration += 1; // 作废旧自愈 loop（退避中/启动中都要立即失效）
      interruptRestartSleep();
      healthWarm = false;
      killTunnelProcess();
      tunnelState.phase = 'idle';
      tunnelState.detail = '';
      tunnelState.startedAt = null;
      tunnelHealth.readyConnections = null;
      resetHealthCounters();
      resetRestartBudget();
      if (!keepAutoMarker) void clearAutoTunnel(); // 手动关闭后不再自动恢复
    },

    /** 启动时自动恢复上次开启的公网隧道（DSH 重启后 cloudflared 子进程被杀，issue #11）。 */
    async restoreTunnelIfNeeded() {
      logInfo('dsh-pocket: auto-restore check | 自动恢复检查：读取上次隧道状态');
      if (!autoStatePath || tunnel || tunnelPromise) return;
      let has = false;
      try {
        const raw = await readFile(autoStatePath, 'utf8');
        has = /"at"\s*:/.test(raw);
      } catch { return; } // 无标记 → 不恢复
      if (!has) return;
      logInfo('dsh-pocket: auto-restore: marker found, starting tunnel | 发现上次开启标记，尝试自动恢复');
      try {
        await api.startTunnel();
        logInfo('dsh-pocket: public tunnel auto-restored | 已自动恢复公网隧道');
      } catch (err) {
        // 恢复失败保留标记（下次启动再试）；网络问题见 README 排障
        logWarn('dsh-pocket: tunnel auto-restore failed | 自动恢复隧道失败: %s', err?.message ?? err);
```

</details>

#### 缺口

- 实际手机授权和出口成本未知
  **影响**：仅推荐受控局域网有限使用
  **进一步探讨**：用无敏感会话验证能访问和停止两条路径

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

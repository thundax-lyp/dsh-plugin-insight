# DSH Pocket

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[8c194da](https://github.com/shaobeichen/dsh-pocket/tree/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098)

<!-- BEGIN META -->
[![GitHub ★ 3,260](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=3%2C260&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/shaobeichen/dsh-pocket) [![npm 30d 24,677](https://img.shields.io/static/v1?label=npm+30d&message=24%2C677&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pocket) [![最新发布 2026-11-22](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-22&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-pocket)
<!-- END META -->

> **功能**：在手机上查看和继续电脑宿主的 DSH 会话，提供移动交互和连接管理。

> **亮点**：移动界面保留宿主会话路径，同时改善键盘输入和重连状态。[Q01](#research-q01) [Q03](#research-q03)

> **主要限制**：设备、宿主授权和主动停用需分别验证。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 手机为什么显示同一宿主会话？](#detail-section-11)
  - [Q02 · 入口身份与宿主授权怎样保持独立？](#detail-section-12)
  - [Q03 · 断线与手动停止各有何终态？](#detail-section-13)
  - [Q04 · 什么条件下值得使用？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：有已运行 DSH 任务的人员可从自己控制的手机观察进展。[Q01](#research-q01)

留在电脑的 DSH 界面或人工看一次通知。[Q04](#research-q04)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 移动界面 | 访问原会话 | 浏览器与键盘行为 |
| 认证 | 维护连接前置 | 按实际授权 |
| 关停 | 停止代理公开访问相关机制 | 需确认真实退出 |

**流程与依赖**

| 条件 | 是否必需 | 用途 | 缺失时 |
| --- | --- | --- | --- |
| DSH 与两端设备 | 是 | 显示原会话 | 无法访问 |
| 经过核对的私有连接 | 是 | 跨设备流量 | 只用电脑 |

| 阶段 | 动作 | 判据 |
| --- | --- | --- |
| 访问 | 用合成会话检查两端 | 身份一致 |
| 恢复 | 检查普通断线恢复 | 状态可解释 |
| 退出 | 用户关闭并回电脑 | 实际访问停止 |

**效果与成本**

| 阶段 | 资源 | 人工 | 未知 |
| --- | --- | --- | --- |
| 首次 | 设备与受控连接 | 检查授权 | 时长未测 |
| 持续 | 流量与电量 | 处理断线 | 未量化 |
| 退出 | 保留电脑界面 | 确认访问已经关闭 | 未验 |

| 效果 | 已有 | 待验 |
| --- | --- | --- |
| 跨设备 | 原宿主代理 | 一致进展 |
| 恢复 | 区别静默和关闭 | 实际误断 |
| 退出 | 终止意图 | 访问撤销 |

> **思考**：设备、宿主授权和主动停用需分别验证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：移动界面保留宿主会话路径，同时改善键盘输入和重连状态。[Q01](#research-q01) [Q03](#research-q03)

分开手机端、代理、宿主鉴权与退出。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

设备、宿主授权和主动停用需分别验证。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

从合成会话验证移动交互，确认关闭访问后再决定保留。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

定版源支持移动入口、认证路径和恢复机制，未启动远端服务。

- 已检查：作者 README、包清单、源码路径 CHANGELOG.md、client/mobile/composer-enter.ts、cordis.patch.yml、lib/index.js、lib/proxy.mjs、lib/service.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包的移动守卫、授权状态和恢复资源。
- 下一步：只读固定源码和上一正式版本，未建立网络服务。

**分析版本**

- **仓库**：[shaobeichen/dsh-pocket](https://github.com/shaobeichen/dsh-pocket)
- **版本号**：2.13.3（[固定提交 8c194da](https://github.com/shaobeichen/dsh-pocket/tree/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

保留明确权限和退出时，手机可减少回电脑检查；若用户或停止不可查就采用原入口。[Q04](#research-q04)

只读固定源码和上一正式版本，未建立网络服务。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .cjs | source | 1 | 17 | 17 | 0 | — |
| .mjs | source | 10 | 3790 | 2437 | 1261 | — |
| .md | source | 5 | 1126 | — | — | 17946 |
| .js | source | 6 | 4629 | 3725 | 820 | — |
| .jsx | source | 1 | 766 | 608 | 130 | — |
| .ts | source | 4 | 1399 | 805 | 530 | — |
| .tsx | source | 5 | 882 | 629 | 204 | — |
| .js | test | 29 | 7144 | 5898 | 760 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/shaobeichen/dsh-pocket/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 33](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=33&color=737b86&logo=github)](https://github.com/shaobeichen/dsh-pocket/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 52](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=52&color=737b86&logo=github)](https://github.com/shaobeichen/dsh-pocket/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：同一 DSH 会话通过手机入口连接、凭据校验和停止后，能否得到准确可控状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 手机为什么显示同一宿主会话？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

常要短暂离开电脑、但需要查看已在 DSH 内运行任务的用户，可从手机看同一个宿主会话。根包装配宿主代理和移动交互，代理续接原始 DSH 事件连接。新版为符合条件的手机软键盘 Enter 保留换行，原生的候选确认仍走宿主逻辑。对比手工通知，能够接着查看原进度，但远程设备不成为新的运行实体。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:3-5](https://github.com/shaobeichen/dsh-pocket/blob/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098/cordis.patch.yml#L3-L5)

真实宿主装配

```text
- insert:
    - id: dsh-pocket
      name: dsh-pocket
```

**依据 2 · 源码核查**：[lib/proxy.mjs:1322-1328](https://github.com/shaobeichen/dsh-pocket/blob/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098/lib/proxy.mjs#L1322-L1328)

原宿主 WS 透传入口

```text
  // WebSocket upgrade（DSH 的 /api/events.mux + events.host 流式通道）原样透传
  server.on('upgrade', (req, socket, head) => {
    // 与 HTTP 侧同一套判定（issue #90）：否则伪造 Host 的 WS 握手仍可绕过局域网开关
    const host = policyHost(req, String(req.headers.host ?? ''));
    const isPublic = classifyHost(host) === 'public';
    // 局域网访问关闭：拦截经局域网 Host 的 WS 握手（公网/loopback 放行——issue #66 fail closed）
    if (!isPublic && !isLoopbackHost(host) && !lanAccessEnabled()) {
```

**依据 3 · 源码核查**：[client/mobile/composer-enter.ts:134-149](https://github.com/shaobeichen/dsh-pocket/blob/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098/client/mobile/composer-enter.ts#L134-L149)

移动输入守卫

<details>
<summary>查看原文（16行）</summary>

```text
export function installComposerEnterGuard(options: ComposerEnterGuardOptions = {}): () => void {
  const softKeyboard = options.isSoftKeyboard ?? isSoftKeyboardDevice
  const hasHighlightedMenu = options.hasHighlightedMenu
    ?? ((input: Element) => findVisibleHighlightedListbox(input) !== null)
  const onKeyDown = (event: KeyboardEvent): void => {
    if (!softKeyboard()) return
    if (!isComposerEnter(event)) return
    const target = event.target
    const input = target instanceof Element ? target.closest(COMPOSER_INPUT_SELECTOR) : null
    if (!(input instanceof Element)) return
    // 有高亮的 / 或 @ 候选：Enter 是菜单挑选（宿主只挑选、不发送），放行原事件。
    if (hasHighlightedMenu(input)) return
    claimShiftEnter(event)
  }
  window.addEventListener('keydown', onKeyDown, true)
  return () => {
```

</details>

#### 缺口

- 同一持续任务中真实手机是否保有一致进展。
  **影响**：声音、输入法或长连接兼容不能由入口推出。
  **进一步探讨**：已授权本地测试设备核对一段合成任务。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 入口身份与宿主授权怎样保持独立？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

手机对 Pocket 入口的认证与主持会话的凭据状态均需满足，不能因拿到入口地址就认为具有宿主权限。当前装配在需要时从宿主取得短期入口信息，状态日志不写明文；受保护入口的 WS 在配置不完整时会拒绝转发。源码说明分层接线，不能作为共享主机或公网使用的授权证明。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:451-461](https://github.com/shaobeichen/dsh-pocket/blob/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098/lib/index.js#L451-L461)

宿主授权状态及仅记状态日志

<details>
<summary>查看原文（11行）</summary>

```text
    // dsh web 浏览器会话启动 token：优先取 webserver/entry-url 事件缓存的新版 token，
    // 取不到再回退老版本 dsh 的 connection.authenticatedUrl（issue #77 / #239）。
    // 状态变化时打一行日志（只报长度，不报明文），便于确认按需取 token 是否成功。
    launchToken: () => {
      const token = launchTokenResolver.getToken();
      const state = token ? `ready(len=${token.length})` : 'empty';
      if (state !== loggedLaunchTokenState) {
        loggedLaunchTokenState = state;
        logger.info('dsh-pocket: launch token %s | 启动 token 状态：%s', state === 'empty' ? 'unavailable' : 'acquired', state);
      }
      return token;
```

</details>

**依据 2 · 源码核查**：[lib/proxy.mjs:1335-1345](https://github.com/shaobeichen/dsh-pocket/blob/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098/lib/proxy.mjs#L1335-L1345)

认证前置缺失时拒绝 WS

<details>
<summary>查看原文（11行）</summary>

```text
      const wsProtected = isProtectedHost(host, auth.isProtected);
      const token = wsProtected ? (auth.getToken?.(host) ?? null) : null;
      // fail closed（issue #242-3，与 HTTP 侧同语义）：受保护 Host 拿不到 token 时
      // 拒绝握手，绝不静默放行。
      if (wsProtected && !token) {
        log?.('dsh-pocket: protected host has no access token configured — rejecting WS upgrade | 受保护入口缺少访问密码，WS 握手已拒绝');
        // 带 auth-misconfigured 标记（与 HTTP 侧 503 JSON 一致），便于排障时区分
        // 「配置坏了」和「密码不对」。
        socket.write('HTTP/1.1 503 Service Unavailable\r\nX-Dsh-Pocket-Auth: auth-misconfigured\r\nConnection: close\r\n\r\n');
        socket.destroy();
        return;
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:1-11](https://github.com/shaobeichen/dsh-pocket/blob/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098/CHANGELOG.md#L1-L11)

作者声明新版关闭与授权修复

<details>
<summary>查看原文（11行）</summary>

```text
## [2.13.3](https://github.com/shaobeichen/dsh-pocket/compare/v2.13.2...v2.13.3) (2026-12-06)


### Bug Fixes

* [#242](https://github.com/shaobeichen/dsh-pocket/issues/242) 安全收口 + [#240](https://github.com/shaobeichen/dsh-pocket/issues/240)/[#243](https://github.com/shaobeichen/dsh-pocket/issues/243)/[#251](https://github.com/shaobeichen/dsh-pocket/issues/251)/[#254](https://github.com/shaobeichen/dsh-pocket/issues/254)/[#255](https://github.com/shaobeichen/dsh-pocket/issues/255) 修复 ([5e5c6d8](https://github.com/shaobeichen/dsh-pocket/commit/5e5c6d8217d394f1a59acb41eff28cddaec4bb3f)), closes [#242-1](https://github.com/shaobeichen/dsh-pocket/issues/242-1) [#242-3](https://github.com/shaobeichen/dsh-pocket/issues/242-3) [#242-4](https://github.com/shaobeichen/dsh-pocket/issues/242-4) [#242-5](https://github.com/shaobeichen/dsh-pocket/issues/242-5) [#242-2](https://github.com/shaobeichen/dsh-pocket/issues/242-2)
* **launch-token:** 按需向宿主请求 entry-url 取启动 token，按 authority 精确算会话 cookie 名 ([#241](https://github.com/shaobeichen/dsh-pocket/issues/241)) ([a776942](https://github.com/shaobeichen/dsh-pocket/commit/a776942ea146ff0aee65fd476786dc05206ef93b)), closes [#185](https://github.com/shaobeichen/dsh-pocket/issues/185)
* **mobile:** 软键盘 Enter 只换行，不再直接发送 ([#244](https://github.com/shaobeichen/dsh-pocket/issues/244)) ([aece8cd](https://github.com/shaobeichen/dsh-pocket/commit/aece8cdfe166533278800e1f2c4517a98e8bc3d9))
* **proxy:** WS 心跳改纯被动，不再向透传字节流注入 Ping 帧 ([#249](https://github.com/shaobeichen/dsh-pocket/issues/249)) ([c1d7a3e](https://github.com/shaobeichen/dsh-pocket/commit/c1d7a3e55a10e04cd8a4051df9fb19884cf49b0d))
* 全面评审收尾——hop-by-hop 崩溃、隧道卸载竞态、fail-closed 补全 ([080b64e](https://github.com/shaobeichen/dsh-pocket/commit/080b64eec19d57fa04a6f725b8d24abb43021212)), closes [#254](https://github.com/shaobeichen/dsh-pocket/issues/254) [#241](https://github.com/shaobeichen/dsh-pocket/issues/241) [105/#255](https://github.com/shaobeichen/dsh-pocket/issues/255)

```

</details>

#### 缺口

- 远端来源、设备身份及注销能否真正撤销访问。
  **影响**：不能把默认保护当成公共部署已验安全。
  **进一步探讨**：只采用已批准的私有试验环境，核对用户退出和停用。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 断线与手动停止各有何终态？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

代理心跳只观察流量，静默达阈值时让客户端重连，清理计时器；它不会向上游应用层添加帧。手动停止先清运行意图再使旧重建代失效，取消等待并结束进程。卸载后不会触发自动恢复。两种状态边界更清楚，但正常长时无事件也可能掉线，退出需要回读实际进程与不可访问状态。

#### 证据与依据

**依据 1 · 源码核查**：[lib/proxy.mjs:857-885](https://github.com/shaobeichen/dsh-pocket/blob/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098/lib/proxy.mjs#L857-L885)

被动心跳与释放

<details>
<summary>查看原文（29行）</summary>

```text
export function attachWebSocketHeartbeat(socket, { intervalMs = 30_000, missLimit = 8 } = {}) {
  // TCP 层保活兜底：只发 TCP keepalive 探测，不向应用层字节流追加任何数据
  try { socket.setKeepAlive?.(true, 30_000); } catch { /* 忽略 */ }
  let misses = 0;
  let stopped = false;
  const onInbound = () => { misses = 0; };
  const timer = setInterval(() => {
    if (stopped) return;
    // 只观测、永不主动断的逃生阀（长空闲场景）
    if (missLimit <= 0) return;
    misses += 1;
    if (misses >= missLimit) {
      // 连续多个周期没有任何入站流量 → 静默断链，断开让客户端重连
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

**依据 2 · 源码核查**：[lib/service.mjs:695-714](https://github.com/shaobeichen/dsh-pocket/blob/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098/lib/service.mjs#L695-L714)

停止、失效和卸载防复起

<details>
<summary>查看原文（20行）</summary>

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
      if (disposed) return; // issue #254：已卸载的服务不再拉起隧道
      logInfo('dsh-pocket: auto-restore check | 自动恢复检查：读取上次隧道状态');
      if (!autoStatePath || tunnel || tunnelPromise) return;
```

</details>

#### 缺口

- 长空闲误断、正在重启时停止及多端状态未运行。
  **影响**：持续可用与彻底退出需实证。
  **进一步探讨**：在已有受保护私有部署中查正常重连和主动停用。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么条件下值得使用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

先在自己控制的私有设备中对比看电脑与手机继续同一合成任务。记录状态更新、意外提交、断线恢复和确认退出，各自作为成功指标。假设可减少回到电脑次数且没有扩大访问面；若需要担心活动任务、持续意外提交或关闭后仍能访问，保留电脑端，勿将远程设置直接推广。

#### 证据与依据

**依据 1 · 源码核查**：[client/mobile/composer-enter.ts:134-149](https://github.com/shaobeichen/dsh-pocket/blob/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098/client/mobile/composer-enter.ts#L134-L149)

可对照的移动输入边界

<details>
<summary>查看原文（16行）</summary>

```text
export function installComposerEnterGuard(options: ComposerEnterGuardOptions = {}): () => void {
  const softKeyboard = options.isSoftKeyboard ?? isSoftKeyboardDevice
  const hasHighlightedMenu = options.hasHighlightedMenu
    ?? ((input: Element) => findVisibleHighlightedListbox(input) !== null)
  const onKeyDown = (event: KeyboardEvent): void => {
    if (!softKeyboard()) return
    if (!isComposerEnter(event)) return
    const target = event.target
    const input = target instanceof Element ? target.closest(COMPOSER_INPUT_SELECTOR) : null
    if (!(input instanceof Element)) return
    // 有高亮的 / 或 @ 候选：Enter 是菜单挑选（宿主只挑选、不发送），放行原事件。
    if (hasHighlightedMenu(input)) return
    claimShiftEnter(event)
  }
  window.addEventListener('keydown', onKeyDown, true)
  return () => {
```

</details>

**依据 2 · 源码核查**：[lib/service.mjs:695-714](https://github.com/shaobeichen/dsh-pocket/blob/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098/lib/service.mjs#L695-L714)

可对照的停止行为

<details>
<summary>查看原文（20行）</summary>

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
      if (disposed) return; // issue #254：已卸载的服务不再拉起隧道
      logInfo('dsh-pocket: auto-restore check | 自动恢复检查：读取上次隧道状态');
      if (!autoStatePath || tunnel || tunnelPromise) return;
```

</details>

**依据 3 · 源码核查**：[lib/proxy.mjs:857-885](https://github.com/shaobeichen/dsh-pocket/blob/8c194da666b1e2497cc6d1b69f7bb5f06fcf4098/lib/proxy.mjs#L857-L885)

可测恢复等待

<details>
<summary>查看原文（29行）</summary>

```text
export function attachWebSocketHeartbeat(socket, { intervalMs = 30_000, missLimit = 8 } = {}) {
  // TCP 层保活兜底：只发 TCP keepalive 探测，不向应用层字节流追加任何数据
  try { socket.setKeepAlive?.(true, 30_000); } catch { /* 忽略 */ }
  let misses = 0;
  let stopped = false;
  const onInbound = () => { misses = 0; };
  const timer = setInterval(() => {
    if (stopped) return;
    // 只观测、永不主动断的逃生阀（长空闲场景）
    if (missLimit <= 0) return;
    misses += 1;
    if (misses >= missLimit) {
      // 连续多个周期没有任何入站流量 → 静默断链，断开让客户端重连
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

- 实际日常收益、维护时间和流量用量。
  **影响**：不能提前证明远程方式更省。
  **进一步探讨**：记录同一合成任务的等待、操作和停用结果。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

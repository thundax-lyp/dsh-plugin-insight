# Orbis DSH Remote

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[f8c7dba](https://github.com/icodesign/orbis/tree/f8c7dbadbf772fe6aa37aa41814d6acfae5061ad/packages/orbis-remote-dsh)

<!-- BEGIN META -->
[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/icodesign/orbis) [![npm 30d 1,386](https://img.shields.io/static/v1?label=npm+30d&message=1%2C386&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@orbisapp/remote-dsh) [![最新发布 2026-10-07](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-07&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@orbisapp/remote-dsh)
<!-- END META -->

> **功能**：将 Orbis 的自有设备连接、会话读取与 DSH Web 宿主对接。

> **亮点**：[Q01](#research-q01) 会话内容继续以 DSH 的持久化和观察为来源。

> **主要限制**：[Q02](#research-q02) 远端断线或读完不代表正在进行的任务已结束。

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
  - [Q01 · 远程端如何读取宿主的会话？](#detail-section-11)
  - [Q02 · 设备断开是否结束 DSH 执行？](#detail-section-12)
  - [Q03 · 兼容和部署要核对哪些依赖？](#detail-section-13)
  - [Q04 · 怎样与直接回到电脑做接续对照？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：希望用自有设备接续本地 DSH 会话的人。

回到原设备读取 DSH 或手工同步摘要。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 远程观察 | 读取同一宿主会话 | 受信自有设备 |
| 断开 | 回收网络连接 | 不会据此停止会话 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| 兼容 DSH 与受信自有设备 | 必要 | 回读同一会话 | 使用电脑端 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 观察 | 对照同一会话两端状态 | 原记录一致 |
| 重接 | 连接恢复后检查最新事件 | 失败回电脑 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 初始 | 测试设备和网络 | 复查授权及身份 | 时间未测 |
| 持续 | 端点和宿主保留 | 确认连接与事件 | 成本未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 接续 | 真实会话观察接口 | 连接恢复时长 |

> **思考**：[Q02](#research-q02) 远端断线或读完不代表正在进行的任务已结束。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 会话内容继续以 DSH 的持久化和观察为来源。

[Q02](#research-q02) 网络租约、观察租约与运行任务生命周期不同。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 远端断线或读完不代表正在进行的任务已结束。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 限于授权的非敏感会话与受控网络。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持接线和回读，未启动任何设备。

- 已检查：作者 README、包清单、源码路径 packages/orbis-remote-dsh/README.md、packages/orbis-remote-dsh/cordis.patch.yml、packages/orbis-remote-dsh/package.json、packages/orbis-remote-dsh/src/host/orbis-remote-dsh-host.ts、packages/orbis-remote-dsh/src/plugin/dsh-plugin.ts、packages/orbis-remote-dsh/src/plugin/dsh-session-reader.ts 及固定范围 inventory；组件：packages/orbis-remote-dsh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 packages/orbis-remote-dsh 的宿主、观察接口和本机状态。未配对、启动监听或控制远程目标。
- 下一步：核对实际会话身份、接续和保留状态。

**分析版本**

- **仓库**：[icodesign/orbis](https://github.com/icodesign/orbis)
- **版本号**：0.5.1（[固定提交 f8c7dba](https://github.com/icodesign/orbis/tree/f8c7dbadbf772fe6aa37aa41814d6acfae5061ad)）
- **版本日期**：2026-10-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 验证同时显示连接与持久化事件是否减少误判。

核对实际会话身份、接续和保留状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 4 | 614 | — | — | 4632 |
| .ts | source | 45 | 14175 | 12804 | 394 | — |
| .ts | test | 27 | 8409 | 7841 | 67 | — |
| .tsx | source | 2 | 847 | 796 | 3 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/icodesign/orbis/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/icodesign/orbis/issues?q=is%3Aissue+created%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/icodesign/orbis/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T06%3A43%3A32.995Z..2026-12-07T06%3A43%3A32.995Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在本人设备上恢复正在运行的 DSH 会话时，怎样核对会话身份、冷读与断线后的状态？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 远程端如何读取宿主的会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

作者说明本人设备完成验证后进入同一套 Orbis 协议。读取实现按 DSH 会话 ID 观察实时或已保存状态，列表来自宿主持久化。相比拷贝一份历史文件，自有设备可以读到同一会话的原状态，需核对具体工作区与身份。

#### 证据与依据

**依据 1 · 作者声明**：[packages/orbis-remote-dsh/README.md:8-23](https://github.com/icodesign/orbis/blob/f8c7dbadbf772fe6aa37aa41814d6acfae5061ad/packages/orbis-remote-dsh/README.md#L8-L23)

作者说明配对和会话协议。

<details>
<summary>查看原文（16行）</summary>

```text
The bundle adds **Settings → Plugins → Orbis** to DSH Web. It owns pairing, trusted
devices, DSH-registered workspace access, and the dedicated Orbis listener.
It attaches each accepted transport connection to `OrbisRemoteDshHost`; v2
methods become reachable only after the peer completes the `orbis.hello`
handshake. The host advertises the canonical v2 protocol rather than legacy
`dsh.*` methods or raw DSH events:

- `orbis.models.list`, `orbis.sessions.list`, `orbis.sessions.create`,
  `orbis.sessions.sync`, `orbis.sessions.entries`,
  `orbis.sessions.prompt`, `orbis.sessions.update`, and `orbis.sessions.cancel`;
- replayable terminal `entry.appended` events with host-assigned cursors,
  transient deltas, and ordered session-state updates;
- DSH `sessionPersistence` for catalog identity and `sessionQuery.observeSession`
  for consistent live/cold history and native projection state, with the node state storing only host identity, cursor indexes,
  and idempotency claims. There is no host transcript copy, ACK journal, or
  retention overlay.
```

</details>

**依据 2 · 源码核查**：[packages/orbis-remote-dsh/src/plugin/dsh-session-reader.ts:19-44](https://github.com/icodesign/orbis/blob/f8c7dbadbf772fe6aa37aa41814d6acfae5061ad/packages/orbis-remote-dsh/src/plugin/dsh-session-reader.ts#L19-L44)

会话观察和持久化列表。

<details>
<summary>查看原文（26行）</summary>

```text
  persistence: Context["sessionPersistence"],
): DshSessionReader {
  return {
    async inspect(id, signal) {
      const observation = await query.observeSession(SessionId(String(id)), { signal });
      try {
        return {
          meta: observation.header,
          events: observation.events,
          projections: projectionValues(observation),
        };
      } finally {
        observation[Symbol.dispose]();
      }
    },
    async projections(id, signal) {
      const observation = await query.observeSession(SessionId(String(id)), { signal });
      try {
        return projectionValues(observation);
      } finally {
        observation[Symbol.dispose]();
      }
    },
    async list(signal) {
      return (await persistence.list({ signal })).map(({ header }) => header);
    },
```

</details>

#### 缺口

- 未连接真实设备。
  **影响**：无法验证会话目录正确映射。
  **进一步探讨**：对照两条自有合成会话。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 设备断开是否结束 DSH 执行？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

远端接入绑定已经过验证的连接，连接关闭时移除递送，并不按断开事件停止 DSH。会话观察完成后释放租约，只有查转录内容时才物化。使用者要另查主任务是否还在执行、历史是否能重接，以及自己有没有明确取消。

#### 证据与依据

**依据 1 · 源码核查**：[packages/orbis-remote-dsh/src/host/orbis-remote-dsh-host.ts:118-138](https://github.com/icodesign/orbis/blob/f8c7dbadbf772fe6aa37aa41814d6acfae5061ad/packages/orbis-remote-dsh/src/host/orbis-remote-dsh-host.ts#L118-L138)

连接 detach 和任务继续分开。

<details>
<summary>查看原文（21行）</summary>

```text
  /**
   * Attaches one already authenticated connection. Detaching it only removes
   * transport delivery; it never stops DSH.
   */
  attach(connection: OrbisRemoteDshHostConnection): () => void {
    this.assertOpen();
    const detachTransport = this.transport.attach(connection);
    let detachClose: (() => void) | undefined;
    const detach = once(() => {
      detachClose?.();
      detachTransport();
      this.detachments.delete(detach);
    });
    detachClose = connection.onClose(detach);
    this.detachments.add(detach);
    return detach;
  }

  /** Development tooling uses the same live-subscriber boundary as interactive ownership. */
  isSessionSubscribed(nativeSessionId: string): boolean {
    return this.availableSessionIds.has(nativeSessionId);
```

</details>

**依据 2 · 源码核查**：[packages/orbis-remote-dsh/src/plugin/dsh-session-reader.ts:21-42](https://github.com/icodesign/orbis/blob/f8c7dbadbf772fe6aa37aa41814d6acfae5061ad/packages/orbis-remote-dsh/src/plugin/dsh-session-reader.ts#L21-L42)

使用并释放观察结果。

<details>
<summary>查看原文（22行）</summary>

```text
  return {
    async inspect(id, signal) {
      const observation = await query.observeSession(SessionId(String(id)), { signal });
      try {
        return {
          meta: observation.header,
          events: observation.events,
          projections: projectionValues(observation),
        };
      } finally {
        observation[Symbol.dispose]();
      }
    },
    async projections(id, signal) {
      const observation = await query.observeSession(SessionId(String(id)), { signal });
      try {
        return projectionValues(observation);
      } finally {
        observation[Symbol.dispose]();
      }
    },
    async list(signal) {
```

</details>

#### 缺口

- 未断网或终止进程。
  **影响**：不保证回放不重不漏。
  **进一步探讨**：在本人设备分别观察关闭和重新读取。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 兼容和部署要核对哪些依赖？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

服务启动失败先清理相关监听和记录器，随后错误回传；注册路由要等服务启动。管理员需要核对宿主支持、受信设备与本地网络许可；不能从设置按钮可见承诺远端可访问。只用受控网络、自有设备和明确的测试会话。

#### 证据与依据

**依据 1 · 源码核查**：[packages/orbis-remote-dsh/src/plugin/dsh-plugin.ts:542-563](https://github.com/icodesign/orbis/blob/f8c7dbadbf772fe6aa37aa41814d6acfae5061ad/packages/orbis-remote-dsh/src/plugin/dsh-plugin.ts#L542-L563)

启动异常清理及成功后注册。

<details>
<summary>查看原文（22行）</summary>

```text
  try {
    await service.start();
  } catch (error) {
    removeRawEventListener?.();
    await rawEventRecorder?.dispose();
    throw error;
  }

  context.effect(async () => {
    const disposeRoute = context.webServer.register(
      createOrbisHttpRoute(service, {
        diagnostics,
        recorder: rawEventRecorder,
        replayer: rawEventReplayer,
      }),
    );
    void service.connectIfAvailable().catch(() => undefined);
    return async () => {
      disposeRoute();
      try {
        await rawEventReplayer?.dispose();
        await service.dispose();
```

</details>

**依据 2 · 作者声明**：[packages/orbis-remote-dsh/README.md:33-47](https://github.com/icodesign/orbis/blob/f8c7dbadbf772fe6aa37aa41814d6acfae5061ad/packages/orbis-remote-dsh/README.md#L33-L47)

作者声明受限网络范围。

<details>
<summary>查看原文（15行）</summary>

```text
The initial release supports two automatically discovered connection paths:

- **LAN:** private IPv4 addresses are discovered automatically on the standalone
  WebSocket listener (default port `47000`).
- **Tailnet:** Tailscale-style CGNAT IPv4 addresses are discovered automatically
  on that same listener.

Both paths carry the same authenticated encrypted protocol. Pairing uses one
available address. After authenticating the host, the encrypted welcome
publishes the current LAN and Tailnet addresses.

Direct `ws://` invitations are restricted to private/LAN, loopback, `.local`,
or Tailscale-style CGNAT addresses. A public direct endpoint must use WSS; the
bundle does not expose DSH Web as a remote endpoint and does not perform NAT
traversal.
```

</details>

#### 缺口

- 未核实验网络和宿主兼容。
  **影响**：无法确定正常恢复时间。
  **进一步探讨**：用独立 profile 测宿主可见状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样与直接回到电脑做接续对照？

**研究主题**：采用判断、新假设与验证

#### 完整回答

在两端只读同一条自有会话，记录最新事件和重新连接后看到的状态，和电脑本地回读对齐。内容、身份或恢复不一致便保持电脑端处理。可验证将最近持久化回执与连接提示并列能否减少误判断。

#### 证据与依据

**依据 1 · 源码核查**：[packages/orbis-remote-dsh/src/plugin/dsh-session-reader.ts:19-44](https://github.com/icodesign/orbis/blob/f8c7dbadbf772fe6aa37aa41814d6acfae5061ad/packages/orbis-remote-dsh/src/plugin/dsh-session-reader.ts#L19-L44)

可作为真实会话对照端。

<details>
<summary>查看原文（26行）</summary>

```text
  persistence: Context["sessionPersistence"],
): DshSessionReader {
  return {
    async inspect(id, signal) {
      const observation = await query.observeSession(SessionId(String(id)), { signal });
      try {
        return {
          meta: observation.header,
          events: observation.events,
          projections: projectionValues(observation),
        };
      } finally {
        observation[Symbol.dispose]();
      }
    },
    async projections(id, signal) {
      const observation = await query.observeSession(SessionId(String(id)), { signal });
      try {
        return projectionValues(observation);
      } finally {
        observation[Symbol.dispose]();
      }
    },
    async list(signal) {
      return (await persistence.list({ signal })).map(({ header }) => header);
    },
```

</details>

**依据 2 · 源码核查**：[packages/orbis-remote-dsh/src/host/orbis-remote-dsh-host.ts:122-133](https://github.com/icodesign/orbis/blob/f8c7dbadbf772fe6aa37aa41814d6acfae5061ad/packages/orbis-remote-dsh/src/host/orbis-remote-dsh-host.ts#L122-L133)

独立连接回收。

<details>
<summary>查看原文（12行）</summary>

```text
  attach(connection: OrbisRemoteDshHostConnection): () => void {
    this.assertOpen();
    const detachTransport = this.transport.attach(connection);
    let detachClose: (() => void) | undefined;
    const detach = once(() => {
      detachClose?.();
      detachTransport();
      this.detachments.delete(detach);
    });
    detachClose = connection.onClose(detach);
    this.detachments.add(detach);
    return detach;
```

</details>

#### 缺口

- 无实际移动回读和长期恢复指标。
  **影响**：只支持受控试验。
  **进一步探讨**：记录两端同一会话准确率和耗时。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

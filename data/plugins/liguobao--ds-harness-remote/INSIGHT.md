# ds-harness-remote

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[e164de9](https://github.com/liguobao/ds-harness-remote/tree/e164de9a015194b350ed5781f5f1b75d3aac6950)

<!-- BEGIN META -->
[![GitHub ★ 4,279](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C279&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liguobao/ds-harness-remote) [![npm 30d 145,217](https://img.shields.io/static/v1?label=npm+30d&message=145%2C217&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/ds-harness-remote) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/ds-harness-remote)
<!-- END META -->

> **功能**：让受信设备从 Web 或移动端接回 DeepSeek Harness 及其他后端的会话和工作区。

> **亮点**：按 Host、后端、工作区和会话绑定读取，校验 scoped ACP 会话的真实目录。[Q01](#research-q01) 分块读在双方支持时核对传输边界，断线审批保留及写入未知结果各有明确处理。[Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：设备受信并不能替代实际 Host 权限和终端控制。已提交无回执仍可能执行，找不到状态时先从 Host 核对。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 第二设备如何确认原 Host 和会话？](#detail-section-11)
  - [Q02 · 远程读写仍有哪些边界？](#detail-section-12)
  - [Q03 · 断线后审批与写入结果能怎样处理？](#detail-section-13)
  - [Q04 · 该入口与宿主、时间和成本如何关联？](#detail-section-14)
  - [Q05 · 何时试用，怎样验证结果未知的回退？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：离开原电脑的 DSH 用户，可在已授权设备上核对原 Host 的会话及工作区状态。[Q01](#research-q01)

现有浏览器和人工宿主核验也能读到原会话。集成增加一条跨设备、按会话归属的入口，仍需 Host 为权威。[Q01](#research-q01)

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 授权设备连接 | 从第二设备关联 Host | 需要相同信任身份 |
| 会话和工作区读取 | 核对原任务状态 | 历史可能落后，依据 Host 回读 |
| 断线审批收敛 | 恢复面向用户的未决状态 | 仅有界保留 |
| 分块文件读取 | 支持较大内容的远程读取 | 双方协议支持且受大小限制 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Host 网关和连接服务 | 需要 | 提供会话、文件和控制服务 | 等待或拒绝 |
| 授权设备及可达信令 | 需要 | 绑定 Host 和设备身份 | 不能远程接入 |
| 有效 Host 权限和只读测试配置 | 试用需要 | 限定测试范围 | 不宜验证写入 |
| 后端能力及工作区身份 | 相应功能需要 | 读取正确会话和材料 | 拒绝或无该能力 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 设隔离 Host | 维护者核对权限和关闭写入能力 | 只读取授权工件 |
| 接入第二设备 | 用户确认信任与工作区 | 同一 Host 和会话 |
| 核对断线恢复 | 用户回读会话及状态 | 不把历史、当前或未知相混 |
| 退出 | 维护者撤销测试连接 | 从 Host 侧验证已撤销 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | Host、客户端与网络费用未知 | 准备两设备、信任和权限 | 目标宿主能力有差异 |
| 持续使用 | 信令、媒体传输与工作区读取未知 | 核对新鲜度与任务归属 | 断线可能需要回本地核查 |
| 失败恢复 | 额外回连和读取开销未知 | 回查 Host 及已提交动作 | 不宜依靠再次派发收敛 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 归属 | 设备、后端及工作区绑定 | 所有载体均正常回读 |
| 断线审批 | 保留部分并有拒绝边界 | 实际频率与接回成功率 |
| 文件读写状态 | 分块读验证和未知回执 | 跨进程执行次数与成本 |

> **思考**：设备受信并不能替代实际 Host 权限和终端控制。已提交无回执仍可能执行，找不到状态时先从 Host 核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：按 Host、后端、工作区和会话绑定读取，校验 scoped ACP 会话的真实目录。[Q01](#research-q01) 分块读在双方支持时核对传输边界，断线审批保留及写入未知结果各有明确处理。[Q02](#research-q02) [Q03](#research-q03)

能力协商和分块长度检查保护读取流程，旅程中的设备身份、会话和 Host 真实状态分别处理。回执不明时保留可查线索，避免将缺回执解释为无执行。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

设备受信并不能替代实际 Host 权限和终端控制。已提交无回执仍可能执行，找不到状态时先从 Host 核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

在两台授权设备和低权限测试 Host 之间只读核对合成会话。先确认实际能力及工作区身份，并验证连接撤销和未知回执。失败时从本地 Host 查记录再决定后续。[Q02](#research-q02) [Q03](#research-q03) [Q05](#research-q05)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持设备、会话、数据和回执边界。真实网络、权限和生产采用效果仍待验证。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、packages/plugin/src/server-connection.ts、packages/plugin/src/remote-session-tools.ts、packages/plugin/src/acp/gateway.ts、packages/plugin/src/config.ts、packages/plugin/src/terminal-policy.ts、scripts/install.sh、packages/plugin/src/remote-typert-gateway.ts、packages/plugin/src/codex/domain.ts、packages/plugin/src/remote-file-upload.ts、packages/plugin/src/index.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查固定根包中的 DSH Host、有关后端会话、传输与回执。未运行远程服务、真实宿主、真实设备或写入。
- 下一步：在隔离环境比较授权只读调用、断线回查及撤除；基线以 Host 本地记录为准。

**分析版本**

- **仓库**：[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)
- **版本号**：0.6.10（[固定提交 e164de9](https://github.com/liguobao/ds-harness-remote/tree/e164de9a015194b350ed5781f5f1b75d3aac6950)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

待验证在同一视图里显示原 Host、操作阶段和可核对结果，能减少断线后的错误重试。按 [Q05](#research-q05) 对照实际回执及误判，若无改善继续采用本机核查。

在隔离环境比较授权只读调用、断线回查及撤除；基线以 Host 本地记录为准。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 68 | 10053 | — | — | 163741 |
| .tsx | source | 96 | 52862 | 49778 | 1063 | — |
| .ts | source | 414 | 133233 | 119610 | 5941 | — |
| .cjs | source | 1 | 170 | 167 | 0 | — |
| .js | source | 14 | 1626 | 1431 | 99 | — |
| .ts | test | 256 | 105921 | 97544 | 2447 | — |
| .mjs | source | 19 | 2405 | 2114 | 134 | — |
| .md | example | 2 | 71 | — | — | 505 |
| .mjs | test | 2 | 464 | 440 | 0 | — |
| .mjs | example | 1 | 56 | 54 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=27&color=737b86&logo=github)](https://github.com/liguobao/ds-harness-remote/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 174](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=174&color=737b86&logo=github)](https://github.com/liguobao/ds-harness-remote/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 189](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=189&color=737b86&logo=github)](https://github.com/liguobao/ds-harness-remote/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：授权第二设备能否辨明原 DSH Host 的会话和材料，并在权限变化、断线或不完整回执后安全地回到宿主？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 第二设备如何确认原 Host 和会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

离开电脑的开发者可从获授权的第二设备查询同一宿主的会话和工作区。根 bundle 默认挂载 browser/Desktop Host；连接端验证角色和设备身份，在已有信任绑定下，密钥发生变化只有同一成员且显式允许才更新，然后会话密钥协商绑定设备与连接。会话工具为后端、Host、工作区和 session 提供不同查询入口，ACP 路径读取后还核对 Host 目录获得的可信 cwd；与客户端声称的工作区不一致返回拒绝。与已有专用网络接入和手工找会话相比，集成增量是统一定位的授权入口。实际还要核对源 Host、更新时间和后端，历史回读不能作为当前运行状态。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:7-18](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/cordis.patch.yml#L7-L18)

根 bundle 的 browser/Desktop Host 装配

<details>
<summary>查看原文（12行）</summary>

```text
- insert:
    - id: ds-harness-remote
      name: ds-harness-remote
      inject:
        - webServer
      config:
        enabled: true
        role: host
        serverUrl: https://dsh.r2049.cn
        codex:
          enabled: true
          binary: codex
```

</details>

**依据 2 · 源码核查**：[packages/plugin/src/server-connection.ts:743-791](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/server-connection.ts#L743-L791)

已验设备及公钥连续性参与宿主握手

<details>
<summary>查看原文（49行）</summary>

```text
      this.sendControl('connect.rejected', { connectionId: payload.connectionId })
      this.logger.warn('connection rejected by peer identity validation', {
        clientDeviceId: shortId(payload.clientDeviceId),
      })
      return
    }
    const existing = this.identities.trustedPeer(descriptor.deviceId)
    const stalePin = existing !== undefined && existing.publicKey !== descriptor.identityKey
    // A stale pin means the peer re-authorized with the account and obtained a new
    // identity key. descriptor.identityKey has already been validated against the
    // account directory above, so rotating the pin for the same membership is safe
    // when the operator opts in via config.rotatePinnedPeerKey.
    const rotateStalePin = stalePin
      && this.config.rotatePinnedPeerKey
      && existing.membershipId === descriptor.membershipId
    if (stalePin && !rotateStalePin) {
      this.sendControl('connect.rejected', { connectionId: payload.connectionId })
      this.logger.warn('connection rejected by pinned peer identity', {
        clientDeviceId: shortId(payload.clientDeviceId),
      })
      return
    }
    if (rotateStalePin) {
      this.logger.warn('rotating pinned peer identity for same-membership device', {
        clientDeviceId: shortId(payload.clientDeviceId),
      })
    }
    const peer = existing !== undefined && !stalePin
      && existing.membershipId === descriptor.membershipId
      && existing.name === descriptor.name
      && existing.platform === descriptor.platform
      ? existing
      : await this.identities.trustPeer({
          deviceId: descriptor.deviceId,
          name: descriptor.name,
          platform: descriptor.platform,
          publicKey: descriptor.identityKey,
          membershipId: descriptor.membershipId,
        })
    if (this.socket !== sourceSocket) return
    const previous = this.tunnels.get(payload.connectionId)
    previous?.noise.destroy()
    const noise = new NoiseIkSession({
      role: 'responder',
      localPrivateKey: this.identity.privateKey,
      localPublicKey: this.identity.publicKey,
      remotePublicKey: peer.publicKey,
      prologue: createNoisePrologue(payload.connectionId, this.identity.deviceId, peer.deviceId),
    })
```

</details>

**依据 3 · 源码核查**：[packages/plugin/src/remote-session-tools.ts:164-196](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/remote-session-tools.ts#L164-L196)

会话列表和读取在后端之间做不同路径绑定

<details>
<summary>查看原文（33行）</summary>

```text
      case 'remote_list_sessions': {
        const args = sessionToolInputs[operation].parse(input)
        if (args.backend !== 'harness') return this.connect(args.hostId, signal, async (remote, active) => {
          const workspace = await RemoteAcpToolWorkspace.open(remote, args, active)
          return { ...target(args), ...await workspace.list(args.offset, args.limit) }
        })
        return this.onHost(args, signal, async (gateway, active) => {
          const rows = await this.catalog(gateway, args, active)
          const sorted = rows.sort((a, b) => b.updatedAt - a.updatedAt || a.sessionId.localeCompare(b.sessionId))
          const items = sorted.slice(args.offset, args.offset + args.limit).map(summary)
          return { ...target(args), sessions: items,
            nextOffset: args.offset + items.length < sorted.length ? args.offset + items.length : null }
        })
      }
      case 'remote_read_session': {
        const args = sessionToolInputs[operation].parse(input)
        if (args.backend !== 'harness') return this.connect(args.hostId, signal, async (remote, active) => {
          const workspace = await RemoteAcpToolWorkspace.open(remote, args, active)
          const page = await workspace.read(args.sessionId, args.maxMessages, args.cursor?.beforeSeq)
          const records = historyRecords({ hasMore: page.hasMore, records: page.events.map(value => {
            const row = record(value)
            return row.type === 'event' || row.type === 'chunks' ? row : { type: 'event', event: row }
          }) })
          if (args.cursor && records.some(row => Number(record(row.event).seq) >= args.cursor!.beforeSeq)) fail('INVALID_HISTORY_PAGE')
          const throughSeq = args.cursor?.throughSeq ?? record(records.at(-1)?.event).seq ?? -1
          return { ...target(args), sessionId: args.sessionId, status: await workspace.status(args.sessionId),
            ...boundedHistory(records, page.hasMore, throughSeq) }
        })
        return this.onHost(args, signal, async (gateway, active) => {
          const row = await this.requireSession(gateway, args, active)
          const page = args.cursor === undefined
            ? await first(gateway, 'session/follow', { request: { address: address(args.sessionId), maxMessages: args.maxMessages } }, active)
            : record(await gateway.invoke({ namespace: 'session', method: 'page', args: { request: {
```

</details>

**依据 4 · 源码核查**：[packages/plugin/src/acp/gateway.ts:533-549](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/acp/gateway.ts#L533-L549)

Host 目录工作区不匹配则拒绝

<details>
<summary>查看原文（17行）</summary>

```text
    const scoped = typeof call.params.workspacePath === 'string'
    if (scoped) {
      const { backend, workspacePath, sessionId } = call.params
      if (typeof backend !== 'string') throw new RpcError('INVALID_MESSAGE', 'A scoped session requires its backend.')
      const nativeId = call.method === 'dsh/sessionHistory' ? this.resolveHistoryTarget(call.params).conversationId : String(sessionId)
      const trusted = await this.catalogSessionCwd(backend, nativeId)
      assertCurrent()
      if (trusted !== workspacePath) throw new RpcError('ACP_WORKSPACE_UNAVAILABLE', 'The session does not belong to this workspace.')
      // These are Remote routing constraints, never adapter parameters.
      delete call.params.workspacePath
      if (call.method === 'dsh/sessionStatus') {
        const pending = [...this.approvals.values()].some(item => item.backend === backend && item.sessionId === nativeId)
        return { status: pending ? 'needs_user_input' : this.hasTurnInFlight(nativeId) ? 'running' : 'idle' }
      }
      if (call.method === 'session/cancel' && (this.sessionBackends.get(nativeId) !== backend || !this.hasTurnInFlight(nativeId))) {
        throw new RpcError('ACP_WORKSPACE_UNAVAILABLE', 'The session backend is unavailable.')
      }
```

</details>

#### 缺口

- 本轮没有同版本两台设备与多个目标会话的实测。
  **影响**：不能利用静态身份检查推断所有会话归属都可回读。
  **进一步探讨**：用隔离 Host 和合成会话核对两端看到的工作区、会话 ID、状态与更新时间。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 远程读写仍有哪些边界？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

终端通道先核对宿主端开关，再用设备归属和操作关联检查；Agent 工具审批与终端的实际系统权限必须分别判断。源码的托管 Linux 安装明确为高权限服务执行，即便本机 Web 监听范围有限也不会改变宿主进程身份。新版文件读取先询问协议能力，支持时可读分块响应，验证总字节、块序和单块大小，并在结束清理传输记录。它强化的是传输完整性与资源边界，不会改变相同用户能否看某个工作区文件的判据。使用者应按实际 Host 账户和有效开关确定允许读写范围，隔离试用只做已授权的只读任务。

#### 证据与依据

**依据 1 · 源码核查**：[packages/plugin/src/config.ts:233-240](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/config.ts#L233-L240)

终端和远程工具均需核对有效开关

```text
    ...(serverUrl === undefined ? {} : { serverUrl }),
    httpServerAllowlist,
    deviceName: parsed.deviceName ?? env.DSH_REMOTE_DEVICE_NAME ?? hostname(),
    hostControl: { enabled: parsed.hostControl?.enabled ?? true },
    terminal: { enabled: parsed.terminal?.enabled ?? (env.DSH_REMOTE_TERMINAL_ENABLED === undefined || env.DSH_REMOTE_TERMINAL_ENABLED === 'true') },
    remoteTools: { enabled: parsed.remoteTools?.enabled ?? true },
    sidebar: { entry: parsed.sidebar?.entry === 'compact' ? 'compact' : 'standard' },
    loopback: { ports: [...new Set(parsed.loopback?.ports ?? [])] },
```

**依据 2 · 源码核查**：[packages/plugin/src/terminal-policy.ts:30-62](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/terminal-policy.ts#L30-L62)

宿主以设备和操作关联约束终端

<details>
<summary>查看原文（33行）</summary>

```text
  check(endpoint: string, payload: unknown): { key?: string; created?: boolean; claim?: object } {
    if (!(typeof this.enabled === 'function' ? this.enabled() : this.enabled)) throw new RpcError('TERMINAL_DISABLED',
      'Remote terminal is disabled on this Host. Enable Remote terminal in the Host Remote settings; the switch saves and applies immediately. / 远程终端未开启，请在 Host 的 Remote 设置中开启「远程终端」，开关切换后立即保存并生效。')
    if (endpoint === 'terminal/watch') {
      rosterPayload.parse(payload)
      return {}
    }
    for (const [key, attachment] of this.attachments) if (this.owners.get(key) !== this.deviceId || this.claims.get(key) !== attachment.claim) this.attachments.delete(key)
    const args = z.object({ args: z.record(z.string(), z.unknown()) }).strict().parse(payload).args
    const rawSessionId = args.agentId ?? args.sessionId
    const sessionId = id.parse(rawSessionId)
    // CodeX sessions are deliberately opaque keys here. Their thread/cwd
    // authority is resolved by the CodeX Host domain, never by Harness lookup.
    const codexSession = parseCodexSessionId(sessionId)
    void codexSession
    if (endpoint === 'terminal/environment' || endpoint === 'terminal/shells' || endpoint === 'terminal/list') return {}
    const request = endpoint === 'terminal/create' ? z.object({ id }).passthrough().parse(args.request) : undefined
    const terminalId = id.parse(request?.id ?? args.id)
    const key = `${sessionId}/${terminalId}`
    if (endpoint === 'terminal/create') {
      if (this.owners.has(key) && this.owners.get(key) !== this.deviceId) this.deny()
      if (!this.owners.has(key) && this.owners.size >= 256) throw new RpcError('RATE_LIMITED', 'Too many retained remote terminals.')
      const created = !this.owners.has(key)
      this.owners.set(key, this.deviceId)
      if (created || !this.claims.has(key)) this.claims.set(key, {})
      return { key, created, claim: this.claims.get(key) }
    }
    if (this.owners.get(key) !== this.deviceId) this.deny()
    if (endpoint === 'terminal/follow') this.attachments.set(key, { id: id.parse(args.attachmentId), claim: this.claims.get(key) })
    if (endpoint === 'terminal/write' || endpoint === 'terminal/resize') {
      if (this.attachments.get(key)?.id !== id.parse(args.attachmentId)) this.deny()
    }
    return { key, claim: this.claims.get(key) }
```

</details>

**依据 3 · 源码核查**：[scripts/install.sh:33-42](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/scripts/install.sh#L33-L42)

作者托管模式对实际服务身份的说明

<details>
<summary>查看原文（10行）</summary>

```text
if [[ "$os" = Linux ]]; then
  autostart=${DSH_REMOTE_AUTOSTART:-1}
  [[ "$autostart" = 0 || "$autostart" = 1 ]] || fail 'DSH_REMOTE_AUTOSTART must be 0 or 1.'
  [[ "${DSH_SERVICE_USER:-root}" = root ]] || fail 'Only DSH_SERVICE_USER=root is supported; nonroot ownership must be configured manually.'
  if [[ "$autostart" = 1 ]]; then
    command -v systemctl >/dev/null || fail 'systemctl is required; containers may set DSH_REMOTE_AUTOSTART=0.'
    systemctl show-environment >/dev/null 2>&1 || fail 'A running systemd system manager is required; containers may set DSH_REMOTE_AUTOSTART=0.'
    say 'WARNING: the managed service runs as root. Remote Host tools and terminals have root privileges. Web binds only to 127.0.0.1.'
  fi
fi
```

</details>

**依据 4 · 源码核查**：[packages/plugin/src/remote-typert-gateway.ts:534-572](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/remote-typert-gateway.ts#L534-L572)

能力协商、有界二进制读取并释放传输

<details>
<summary>查看原文（39行）</summary>

```text
  private async supportsBinaryWorkspaceReads(signal: AbortSignal): Promise<boolean> {
    if (this.binaryWorkspaceReads === undefined) {
      const description = await this.client.rpc<unknown>('harness.transport.describe', {}, signal)
      this.binaryWorkspaceReads = isRecord(description) && Array.isArray(description.capabilities)
        && description.capabilities.includes(BINARY_WORKSPACE_READ_CAPABILITY)
    }
    return this.binaryWorkspaceReads
  }

  private async readBinaryWorkspaceFile(payload: unknown, signal: AbortSignal): Promise<unknown> {
    const descriptor = await this.client.rpc<unknown>('workspace.read.binary.open', { payload }, signal)
    if (isRecord(descriptor) && descriptor.kind === 'inline') return descriptor.response
    if (!isRecord(descriptor) || typeof descriptor.transferId !== 'string'
      || !/^[0-9a-f]{8}(?:-[0-9a-f]{4}){3}-[0-9a-f]{12}$/i.test(descriptor.transferId)) {
      throw new Error('Invalid binary workspace transfer descriptor.')
    }
    const { transferId, totalBytes, totalChunks, metadata } = descriptor
    try {
      if (descriptor.kind !== 'chunked' || !isRecord(metadata) || 'data' in metadata
        || typeof totalBytes !== 'number' || !Number.isSafeInteger(totalBytes) || totalBytes < 1
        || totalBytes > MAX_COMPLETE_WORKSPACE_READ_BYTES
        || totalChunks !== Math.ceil(totalBytes / HARNESS_API_TRANSFER_CHUNK_BYTES)) {
        throw new Error('Invalid binary workspace transfer descriptor.')
      }
      const data = new Uint8Array(totalBytes)
      for (let index = 0; index < totalChunks; index += 1) {
        const offset = index * HARNESS_API_TRANSFER_CHUNK_BYTES
        const chunk = await this.client.rpc<unknown>('workspace.read.binary.chunk', { transferId, index }, signal)
        if (!isRecord(chunk) || chunk.kind !== 'workspace.binary.chunk'
          || chunk.transferId !== transferId || chunk.index !== index || !(chunk.data instanceof Uint8Array)
          || chunk.data.byteLength !== Math.min(HARNESS_API_TRANSFER_CHUNK_BYTES, totalBytes - offset)) {
          throw new Error('Invalid binary workspace transfer chunk.')
        }
        data.set(chunk.data, offset)
      }
      return { ok: true, value: { ...metadata, data } }
    } finally {
      await this.client.rpc('harness.remote.transfer.close', { transferId }).catch(() => undefined)
    }
```

</details>

#### 缺口

- 目标环境的最小权限和跨设备撤销尚未验收。
  **影响**：传输保护和 Host 身份验证都不能替代操作权限评估。
  **进一步探讨**：在低权限试用 Host 检查禁用终端及远程工具后的实际能力清单，再对照只读回执。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 断线后审批与写入结果能怎样处理？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

Codex 的断线回调按配置和剩余预算决定是否临时保留、脱离原连接并设置到期，未保留的审批通过拒绝处理。ACP 还有类型与预算约束，连接恢复后只允许在独占所有权条件满足时重新绑定，并可回放有界缓存帧。传输重连和业务写入分别结算：文件上传在提交阶段失败返回 unknown；工作区创建以操作标识和输入指纹关联进行中回执，可将已派发但后续注册未确认的结果标为 unknown。这类回执只帮助操作者区分已拒绝、已接受与归属未知。若 Host 已写入但客户端未获回执，应先回读真实 Host 状态；重新连接不能据此自动重放写入。

#### 证据与依据

**依据 1 · 源码核查**：[packages/plugin/src/codex/domain.ts:791-812](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/codex/domain.ts#L791-L812)

隔离审批的保留、到期和拒绝路径

<details>
<summary>查看原文（22行）</summary>

```text
    const appServer = this.appServer
    const pending = [...this.approvals.entries()].filter(([, approval]) => approval.ownerConnectionId === connectionId)
    const toDecline: PendingApproval[] = []
    for (const [handle, approval] of pending) {
      if (this.detachedApprovalGraceMs > 0 && this.detachedApprovalBudget.tryAcquire(codexDetachedBudgetKey(handle))) {
        const detachedExpiresAt = Date.now() + this.detachedApprovalGraceMs
        approval.ownerConnectionId = null
        approval.detachedExpiresAt = detachedExpiresAt
        approval.expiresAt = detachedExpiresAt
        this.attention?.onInteractionDetached(codexApprovalItemId(handle), detachedExpiresAt)
      } else {
        this.deleteApproval(handle)
        this.attention?.onInteractionResolved(codexApprovalItemId(handle))
        toDecline.push(approval)
      }
    }
    this.scheduleApprovalExpiry()
    for (const approval of toDecline) {
      await appServer?.respond(approval.upstreamId, { decision: 'decline' }).catch(() => undefined)
      if (!threadIds.has(approval.threadId)) void this.threadLifecycle.retry(approval.threadId)
    }
    await Promise.allSettled([...threadIds].map(threadId => this.releaseThread(threadId)))
```

</details>

**依据 2 · 源码核查**：[packages/plugin/src/acp/gateway.ts:1607-1628](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/acp/gateway.ts#L1607-L1628)

ACP 保留审批另经类型和预算约束

<details>
<summary>查看原文（22行）</summary>

```text
      if (owner === connectionId) this.sessionOwners.delete(sessionId)
    }
    for (const [handle, approval] of [...this.approvals.entries()]) {
      if (approval.ownerConnectionId !== connectionId) continue
      if (this.detachedApprovalGraceMs > 0
        && DETACHED_ACP_APPROVAL_METHODS.has(approval.method)
        && this.detachedApprovalBudget.tryAcquire(acpDetachedBudgetKey(approval.backend, handle))) {
        const detachedExpiresAt = Date.now() + this.detachedApprovalGraceMs
        approval.ownerConnectionId = null
        approval.detachedExpiresAt = detachedExpiresAt
        approval.expiresAt = detachedExpiresAt
        this.attention?.onInteractionDetached(acpApprovalItemId(approval.backend, handle), detachedExpiresAt)
      } else {
        this.deleteApproval(handle)
        this.attention?.onInteractionResolved(acpApprovalItemId(approval.backend, handle))
        void approval.client.respondError(approval.upstreamId, -32800, 'Remote peer disconnected.').catch(() => undefined)
      }
    }
    this.scheduleApprovalExpiry()
  }

  /** Synthesize live pending approvals on stream re-open without polluting `recentFrames`. */
```

</details>

**依据 3 · 源码核查**：[packages/plugin/src/acp/gateway.ts:1719-1735](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/acp/gateway.ts#L1719-L1735)

重连占用检查和缓冲帧回放

<details>
<summary>查看原文（17行）</summary>

```text
  private claimSession(connectionId: string, sessionId: string): void {
    const owner = this.sessionOwners.get(sessionId)
    if (owner === undefined) {
      this.sessionOwners.set(sessionId, connectionId)
      return
    }
    if (owner !== connectionId) {
      throw new RpcError('CURSOR_SESSION_OWNED', 'Another Remote connection owns this session.')
    }
  }

  /** Replay frames buffered while no healthy peer could receive them. */
  async replayBufferedFrames(connectionId: string, sessionId: string): Promise<void> {
    const peer = this.peers.get(connectionId)
    if (peer === undefined) return
    this.pruneFrameBuffer(sessionId)
    const buffered = this.recentFrames.get(sessionId) ?? []
```

</details>

**依据 4 · 源码核查**：[packages/plugin/src/remote-file-upload.ts:105-116](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/remote-file-upload.ts#L105-L116)

提交后拿不到结果时返回 unknown

<details>
<summary>查看原文（12行）</summary>

```text
    if (!(await Promise.all(pending)).every(Boolean)) throw new Error('UPLOAD_CHUNK_FAILED')
    await beforeCommit?.()
    check()
    committing = true
    const result = z.object({ name: z.string().min(1), path: z.string().min(1), bytes: z.literal(totalBytes) })
      .parse(await call('workspace.upload.commit', scope))
    return { status: 'accepted', ...result }
  } catch {
    await Promise.all(pending)
    if (remoteOpened) await client.rpc('workspace.upload.abort', scope, AbortSignal.timeout(5_000)).catch(() => undefined)
    return { status: committing ? 'unknown' : 'rejected' }
  }
```

</details>

**依据 5 · 源码核查**：[packages/plugin/src/remote-session-tools.ts:246-270](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/remote-session-tools.ts#L246-L270)

工作区注册阶段可能在既有写入后失败并保留回执状态

<details>
<summary>查看原文（25行）</summary>

```text
          receipt.path = path
          receipt.created = json!.created as boolean
          const registered = record(await gateway.invoke({ namespace: 'workspace', method: 'create',
            args: { request: { path } }, signal: active }))
          const row = record(registered.workspace)
          if (typeof row.workspaceId !== 'string' || row.workspaceId.length === 0) fail('WORKTREE_REGISTER_FAILED')
          return { workspaceId: row.workspaceId, path, created: json!.created as boolean }
        })).then(created => Object.assign(receipt, created, { status: 'accepted' as const }), error => {
          if (!sent) {
            if (this.ledger.get(args.operationId) === entry) this.ledger.delete(args.operationId)
            receipt.status = 'rejected'
            receipt.reason = error instanceof RemoteSessionToolError ? error.message : 'REMOTE_PREFLIGHT_FAILED'
            return receipt
          }
          const remoteCode = error instanceof Error && 'code' in error && typeof error.code === 'string' ? error.code : undefined
          // After a validated path is returned, registration errors cannot undo Git creation.
          const preDispatchRejected = receipt.path === undefined && (remoteCode === 'FEATURE_NOT_SUPPORTED'
            || remoteCode === 'INVALID_MESSAGE' || remoteCode === 'WORKSPACE_NOT_FOUND')
          receipt.status = knownRejected || preDispatchRejected ? 'rejected' : 'unknown'
          receipt.reason = receipt.status === 'unknown' ? 'Inspect the returned path and remote workspaces before retrying.'
            : error instanceof RemoteSessionToolError ? error.message : remoteCode ?? 'WORKTREE_CREATE_FAILED'
          return receipt
        })
        this.ledger.set(args.operationId, entry)
        return entry.pending
```

</details>

#### 缺口

- 未实测进程重启、连接切换与执行超时组合。
  **影响**：回执保留范围无法用于承诺跨进程恰好执行一次。
  **进一步探讨**：用授权不含敏感信息的测试工件核对断连时 Host 状态和回执，确认不盲重提。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 该入口与宿主、时间和成本如何关联？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

启动时需要 DSH 的设置、Web 网关和连接服务。Host 未就绪时走等待控制入口；载体重新换接时，未结束的读端消费者可继续等到其拥有的信号撤销，但这段逻辑没有自动重新打开流或重放操作。客户端会话状态和只读工作区元信息应与 Host 的实际数据比对。首次成本包含 Host 安装、设备信任、鉴别工作区和权限配置；持续还会消耗信令、终端或文件流量及人工检查，费用没有实测。失败恢复应先从本地 Host 核查是否存在副作用并检查设备或权限变更，不依赖远程 UI 的状态字样做结论。

#### 证据与依据

**依据 1 · 源码核查**：[packages/plugin/src/index.ts:125-145](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/index.ts#L125-L145)

宿主设置代际检查与等待 Host 载体

<details>
<summary>查看原文（21行）</summary>

```text
  ctx.inject(['settings'], (settingsContext) => {
    const settings = settingsContext.settings
    if (isLegacySettingsProvider(settings)) return
    settingsContext.effect(() => settings.configure({ auto: false }, ctx.fiber))
  })
  // The default entry uses the browser/Desktop Host connection service.
  // The separate dsh-TUI entry starts through applyTuiHost.
  const activateWhenCarrierReady = async (runtimeContext: Context): Promise<void> => {
    const gateway = runtimeContext.get('typertGateway') as TypertGatewayLike
    const connection = runtimeContext.get('connection') as HostConnectionHandle | undefined
    let disposePendingControl: (() => Promise<void>) | undefined
    const installPendingControl = async (): Promise<void> => {
      if (connection === undefined || disposePendingControl !== undefined) return
      let identityDirectory = new IdentityStore().directory
      let storageError: unknown
      try {
        identityDirectory = await prepareDefaultIdentityDirectory()
      } catch (error) {
        storageError = error
      }
      if (!isFiberActive(runtimeContext)) return
```

</details>

**依据 2 · 源码核查**：[packages/plugin/src/remote-typert-gateway.ts:523-531](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/remote-typert-gateway.ts#L523-L531)

丢链时等待载体更换，不重开流或重放操作

```text
  private async deferDisconnect(error: unknown, disconnected: boolean, signal: AbortSignal): Promise<void> {
    if (!this.deferStreamDisconnect || !disconnected || signal.aborted) return
    // Host business/permission failures remain terminal, even if a transport
    // close races them. Only the actual onClose path may defer a failure;
    // queue overflow uses TRANSPORT_CLOSED too but must not hang forever.
    if (isRecord(error) && error.isDSHRemoteError === true) return
    // Keep the native consumer alive until its carrier is replaced (or the
    // page/selection is disposed). Do not reopen streams or replay RPCs here.
    await new Promise<void>(resolve => signal.addEventListener('abort', () => resolve(), { once: true }))
```

**依据 3 · 源码核查**：[packages/plugin/src/remote-session-tools.ts:178-196](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/remote-session-tools.ts#L178-L196)

会话状态和历史页分别读取

<details>
<summary>查看原文（19行）</summary>

```text
      case 'remote_read_session': {
        const args = sessionToolInputs[operation].parse(input)
        if (args.backend !== 'harness') return this.connect(args.hostId, signal, async (remote, active) => {
          const workspace = await RemoteAcpToolWorkspace.open(remote, args, active)
          const page = await workspace.read(args.sessionId, args.maxMessages, args.cursor?.beforeSeq)
          const records = historyRecords({ hasMore: page.hasMore, records: page.events.map(value => {
            const row = record(value)
            return row.type === 'event' || row.type === 'chunks' ? row : { type: 'event', event: row }
          }) })
          if (args.cursor && records.some(row => Number(record(row.event).seq) >= args.cursor!.beforeSeq)) fail('INVALID_HISTORY_PAGE')
          const throughSeq = args.cursor?.throughSeq ?? record(records.at(-1)?.event).seq ?? -1
          return { ...target(args), sessionId: args.sessionId, status: await workspace.status(args.sessionId),
            ...boundedHistory(records, page.hasMore, throughSeq) }
        })
        return this.onHost(args, signal, async (gateway, active) => {
          const row = await this.requireSession(gateway, args, active)
          const page = args.cursor === undefined
            ? await first(gateway, 'session/follow', { request: { address: address(args.sessionId), maxMessages: args.maxMessages } }, active)
            : record(await gateway.invoke({ namespace: 'session', method: 'page', args: { request: {
```

</details>

#### 缺口

- 两个设备的实际时延、额外配置时间和费用未测。
  **影响**：不能由存在重连逻辑推算接回效率。
  **进一步探讨**：选择两台测试设备和同一小文件，分别量只读打开、断开后接回与人工确认成本。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 何时试用，怎样验证结果未知的回退？

**研究主题**：采用判断、新假设与验证

#### 完整回答

建议观察适合远离原设备而需要查看进行中 DSH 会话的开发者。试用仅在两台已授权设备和低权限 Host 上进行，只读检查会话、工作区和更新状态；已有浏览器或人工回查作为基线。待验证假设是把会话归属、回执阶段和 Host 可回读的目标放到同一状态面，能减少用户误以为失败就重新派发的次数。对照过程中记录能否区分未发送、已接受和未知，若仍无从知道是否执行或撤除权限后仍有入口，则停止试用，用本地宿主记录确认进展。

#### 证据与依据

**依据 1 · 源码核查**：[packages/plugin/src/remote-file-upload.ts:106-115](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/remote-file-upload.ts#L106-L115)

明确区分提交成功与不明状态

<details>
<summary>查看原文（10行）</summary>

```text
    await beforeCommit?.()
    check()
    committing = true
    const result = z.object({ name: z.string().min(1), path: z.string().min(1), bytes: z.literal(totalBytes) })
      .parse(await call('workspace.upload.commit', scope))
    return { status: 'accepted', ...result }
  } catch {
    await Promise.all(pending)
    if (remoteOpened) await client.rpc('workspace.upload.abort', scope, AbortSignal.timeout(5_000)).catch(() => undefined)
    return { status: committing ? 'unknown' : 'rejected' }
```

</details>

**依据 2 · 源码核查**：[packages/plugin/src/remote-session-tools.ts:253-270](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/remote-session-tools.ts#L253-L270)

远端已派发后可能保留 unknown 及核对线索

<details>
<summary>查看原文（18行）</summary>

```text
        })).then(created => Object.assign(receipt, created, { status: 'accepted' as const }), error => {
          if (!sent) {
            if (this.ledger.get(args.operationId) === entry) this.ledger.delete(args.operationId)
            receipt.status = 'rejected'
            receipt.reason = error instanceof RemoteSessionToolError ? error.message : 'REMOTE_PREFLIGHT_FAILED'
            return receipt
          }
          const remoteCode = error instanceof Error && 'code' in error && typeof error.code === 'string' ? error.code : undefined
          // After a validated path is returned, registration errors cannot undo Git creation.
          const preDispatchRejected = receipt.path === undefined && (remoteCode === 'FEATURE_NOT_SUPPORTED'
            || remoteCode === 'INVALID_MESSAGE' || remoteCode === 'WORKSPACE_NOT_FOUND')
          receipt.status = knownRejected || preDispatchRejected ? 'rejected' : 'unknown'
          receipt.reason = receipt.status === 'unknown' ? 'Inspect the returned path and remote workspaces before retrying.'
            : error instanceof RemoteSessionToolError ? error.message : remoteCode ?? 'WORKTREE_CREATE_FAILED'
          return receipt
        })
        this.ledger.set(args.operationId, entry)
        return entry.pending
```

</details>

**依据 3 · 源码核查**：[packages/plugin/src/acp/gateway.ts:533-549](https://github.com/liguobao/ds-harness-remote/blob/e164de9a015194b350ed5781f5f1b75d3aac6950/packages/plugin/src/acp/gateway.ts#L533-L549)

后端及工作区验证为状态面提供归属证据

<details>
<summary>查看原文（17行）</summary>

```text
    const scoped = typeof call.params.workspacePath === 'string'
    if (scoped) {
      const { backend, workspacePath, sessionId } = call.params
      if (typeof backend !== 'string') throw new RpcError('INVALID_MESSAGE', 'A scoped session requires its backend.')
      const nativeId = call.method === 'dsh/sessionHistory' ? this.resolveHistoryTarget(call.params).conversationId : String(sessionId)
      const trusted = await this.catalogSessionCwd(backend, nativeId)
      assertCurrent()
      if (trusted !== workspacePath) throw new RpcError('ACP_WORKSPACE_UNAVAILABLE', 'The session does not belong to this workspace.')
      // These are Remote routing constraints, never adapter parameters.
      delete call.params.workspacePath
      if (call.method === 'dsh/sessionStatus') {
        const pending = [...this.approvals.values()].some(item => item.backend === backend && item.sessionId === nativeId)
        return { status: pending ? 'needs_user_input' : this.hasTurnInFlight(nativeId) ? 'running' : 'idle' }
      }
      if (call.method === 'session/cancel' && (this.sessionBackends.get(nativeId) !== backend || !this.hasTurnInFlight(nativeId))) {
        throw new RpcError('ACP_WORKSPACE_UNAVAILABLE', 'The session backend is unavailable.')
      }
```

</details>

#### 缺口

- 没有真实的用户误重试及退出时间对照。
  **影响**：不宜升级为生产远控推荐。
  **进一步探讨**：同一合成任务比较独立入口、回执查证、断线和撤销的误判与耗时。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

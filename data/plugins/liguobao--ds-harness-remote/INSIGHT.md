# DS Harness Remote

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[0c26f22](https://github.com/liguobao/ds-harness-remote/tree/0c26f22d005788679edc2108905dbcf453345b19)

<!-- BEGIN META -->
[![GitHub ★ 4,062](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=4%2C062&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liguobao/ds-harness-remote) [![npm 30d 129,327](https://img.shields.io/static/v1?label=npm+30d&message=129%2C327&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/ds-harness-remote) [![最新发布 2026-11-25](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-25&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/ds-harness-remote)
<!-- END META -->

> **功能**：让受信设备从 Web、桌面或移动端接入原 DSH 宿主的会话、工作区与终端。

> **亮点**：[Q01](#research-q01) 把设备身份和原 Host 会话接在同一入口。[Q03](#research-q03) 使短暂断线时部分审批仍可恢复，上传状态可按运行内凭据核对。

> **主要限制**：[Q02](#research-q02) 设备受信后仍受实际 Host 权限支配，托管部署可能运行于高权限。[Q03](#research-q03) 无回执不能证明远端未执行。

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
  - [Q01 · 如何从第二设备回到原 DSH 会话并确认归属？](#detail-section-11)
  - [Q02 · 设备受信后，终端和工具仍受哪些权限限制？](#detail-section-12)
  - [Q03 · 短暂断线后，原审批和写入回执分别如何处理？](#detail-section-13)
  - [Q04 · 怎样试用才能衡量跨设备接回，又防止结果未知时重复操作？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：远离原电脑的开发者在第二设备查看测试会话和工作区，合格结果是与权威 Host 对应并清楚区分当前和缓存信息。

已有安全网络和浏览器可以访问原 Host。插件在相同会话上增加设备绑定、状态收件箱和 Host 控制面。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 远程会话 | 在第二设备查看原 Host | 已授权设备，历史响应可能有缓存 |
| 终端 | 有权限时交互 | Host 开关与进程身份独立，首轮关闭 |
| 待审批状态 | 回连核对待办 | 部分后端和预算有条件支持 |
| 写入回执 | 回查部分操作状态 | 无本地回执时核对 Host 实际状态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 与在线 Host | 必需 | 挂载载体和业务接线 | 返回本地查看 |
| 已授权的第二设备 | 远程所需 | 确认身份与会话 | 停止连接 |
| 低权限与独立 profile | 受控试用所需 | 限定操作影响 | 不开启远程写入能力 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 准备 | Host 操作者核对低权限和开关 | 确认终端与工具已禁用 |
| 回读 | 第二设备核对合成会话 | 会话、工作区与本地一致 |
| 退出 | Host 操作者撤销测试设备 | 实际结果不明时从本地查证 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 低权限宿主、第二设备与网络 | 核对配对和作用范围 | 工时未知 |
| 持续使用 | 链路及宿主持久连接 | 复核撤销与状态 | 费用未知 |
| 失败恢复 | 载体重连与重新读取 | 回 Host 复核真实动作 | 恢复耗时和重复风险未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| 跨设备接回 | 原生载体和会话历史 | 断线恢复速度与一致性 |
| 审批继续 | 部分审批可限时保留 | 真实争用与过期表现 |
| 写入回读 | 部分操作有运行内状态 | 跨进程完整性和收益 |

> **思考**：[Q02](#research-q02) 设备受信后仍受实际 Host 权限支配，托管部署可能运行于高权限。[Q03](#research-q03) 无回执不能证明远端未执行。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把设备身份和原 Host 会话接在同一入口。[Q03](#research-q03) 使短暂断线时部分审批仍可恢复，上传状态可按运行内凭据核对。

设备授权、终端附件、审批预算和写入回执有不同边界。运行内回执不自动跨重启延续。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 设备受信后仍受实际 Host 权限支配，托管部署可能运行于高权限。[Q03](#research-q03) 无回执不能证明远端未执行。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 仅在低权限独立 Host 显式关闭终端及工具后试查非敏感会话。远端结果未知时回 Host 核对，不能确认时停止。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持宿主载体、设备归属、审批暂留与部分操作状态。双设备、撤销效果及弱网收益尚未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、packages/plugin/src/index.ts、packages/plugin/src/server-connection.ts、packages/plugin/src/remote-typert-gateway.ts、packages/plugin/src/config.ts、packages/plugin/src/terminal-policy.ts、scripts/install.sh、packages/plugin/src/codex/domain.ts、packages/plugin/src/acp/gateway.ts、packages/app-core/src/screens/attention-inbox-sheet.tsx、packages/plugin/src/remote-session-tools.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根模块、设备身份、终端、短期审批和上传凭据源码。没有逐一核查所有客户端和后端。
- 下一步：检查已提交固定源码与宿主入口，没有运行、联网或建立远程连接。

**分析版本**

- **仓库**：[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)
- **版本号**：0.6.9（[固定提交 0c26f22](https://github.com/liguobao/ds-harness-remote/tree/0c26f22d005788679edc2108905dbcf453345b19)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 给有副作用的请求提供 Host 可回读的阶段与清晰的停止提示，可能减少断线后的重复操作。

检查已提交固定源码与宿主入口，没有运行、联网或建立远程连接。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 69 | 10225 | — | — | 159302 |
| .tsx | source | 93 | 49429 | 46560 | 946 | — |
| .ts | source | 397 | 125609 | 112888 | 5525 | — |
| .js | source | 14 | 1766 | 1576 | 94 | — |
| .ts | test | 269 | 105981 | 97154 | 2549 | — |
| .mjs | source | 19 | 1524 | 1260 | 146 | — |
| .ts | example | 2 | 665 | 613 | 14 | — |
| .md | example | 2 | 61 | — | — | 355 |
| .mjs | test | 1 | 88 | 85 | 0 | — |
| .mjs | example | 1 | 56 | 54 | 2 | — |

</details>

**活跃度**

Issue 活跃度数据暂未获取（查询日期：2026-12-01），可前往 [GitHub Issues](https://github.com/liguobao/ds-harness-remote/issues) 查看。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查远端设备如何读取同一 DSH 会话，识别 Host 权限、审批暂留与写入结果未知的边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 如何从第二设备回到原 DSH 会话并确认归属？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

远离电脑的开发者需要核对原工作区的变更或待审批。根包 Web/桌面入口通过 DSH bundle 挂载，Host 在可用网关支持载体时启动，否则安装等候控制入口。连接端验证设备的角色、身份和已有信任绑定，身份不匹配会拒绝；密钥变化的接受另受显式策略约束。相对仅经已有 VPN 用浏览器访问，增量是受信设备入口与原宿主会话关联。可用于受控查看，但读取内容可能来自历史回退，要用原 Host 的会话、工作区和更新时间复核。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:26-40](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/package.json#L26-L40)

宿主与 Web 客户端导出。

<details>
<summary>查看原文（15行）</summary>

```text
  "main": "./index.js",
  "bin": {
    "ds-harness-remote": "./packages/plugin/bin/ds-harness-remote.js"
  },
  "types": "./packages/plugin/public.d.ts",
  "exports": {
    ".": {
      "types": "./packages/plugin/public.d.ts",
      "import": "./index.js",
      "default": "./index.js"
    },
    "./client": "./packages/plugin/dist/client.github.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./locale/*.json": "./locale/*.json",
    "./package.json": "./package.json",
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:7-14](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/cordis.patch.yml#L7-L14)

配置根模块为 Host。

```text
- insert:
    - id: ds-harness-remote
      name: ds-harness-remote
      inject:
        - webServer
      config:
        enabled: true
        role: host
```

**依据 3 · 源码核查**：[index.js:1-1](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/index.js#L1-L1)

入口重导出 Host 实现。

```text
export * from './packages/plugin/dist/index.js'
```

**依据 4 · 源码核查**：[packages/plugin/src/index.ts:183-195](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/index.ts#L183-L195)

载体可用时启动，另一分支等待。

<details>
<summary>查看原文（13行）</summary>

```text
    const startActiveRuntime = async (activeContext: Context): Promise<void> => {
      await disposePendingControl?.()
      disposePendingControl = undefined
      await activate(activeContext, readConfig, entryId)
    }
    if (new TypertGatewaySwitch(gateway).supportsCarrier()) {
      return startActiveRuntime(runtimeContext)
    }
    await installPendingControl()
  }

  ctx.inject(['settings', 'connection', 'typertGateway'], activateWhenCarrierReady)
}
```

</details>

**依据 5 · 源码核查**：[packages/plugin/src/server-connection.ts:739-762](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/server-connection.ts#L739-L762)

设备描述与既有信任键检查。

<details>
<summary>查看原文（24行）</summary>

```text
    if (this.socket !== sourceSocket) return
    if (descriptor.role !== 'client' || descriptor.deviceId !== payload.clientDeviceId
      || descriptor.identityKey !== payload.clientIdentityKey) {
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
```

</details>

**依据 6 · 源码核查**：[packages/plugin/src/remote-typert-gateway.ts:77-103](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/remote-typert-gateway.ts#L77-L103)

读取历史有缓存与失败时回退。

<details>
<summary>查看原文（27行）</summary>

```text
    if (endpoint === 'session/page' || endpoint === 'session/history' || endpoint === 'session/projections') {
      const sessionId = extractSessionIdFromGatewayPayload(payload)
      if (sessionId !== undefined) {
        const key = canonicalUnaryHistoryKey(endpoint, payload)
        const cached = this.historyCache.getUnary(this.client, sessionId, key)
          ?? (endpoint === 'session/page' ? this.historyCache.slicePageFromSnapshot(this.client, sessionId, payload) : undefined)
        if (cached !== undefined) return { ok: true, value: cached }
        return await this.historyCache.runSingleFlightUnary<TypertRpcResult>(
          this.client,
          sessionId,
          key,
          signal,
          async sharedSignal => {
            const readEpoch = this.historyCache.beginReadEpoch()
            try {
              const result = await this.dispatchRemote(endpoint, payload, sharedSignal)
              if (result.ok) {
                this.historyCache.setUnary(this.client, sessionId, key, result.value, readEpoch)
              }
              return result
            } catch (error) {
              if (!sharedSignal.aborted && !(isRecord(error) && error.isDSHRemoteError === true)) {
                const fallback = this.historyCache.getFallbackUnary(sessionId, endpoint, key, payload)
                if (fallback !== undefined) return { ok: true, value: fallback }
              }
              throw error
            }
```

</details>

#### 缺口

- 双设备联机的新鲜度、配对和撤销未实测
  **影响**：决定远程查看是否可作为权威状态
  **进一步探讨**：在隔离 Host 对照受信设备和本地记录，核对撤销后不能开新连接

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 设备受信后，终端和工具仍受哪些权限限制？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

终端 Host 路径先检查开关，再根据 Host 保存的设备归属、会话和终端标识限制操作；输入和调整窗口还关联到当前 attachment。包默认允许远程终端与远程工具，须逐项核对当前设置和有效状态。Linux 受管安装将服务身份设为 root，即使本机 Web 只监听回环也不降低远程终端的执行身份。设备认证和终端归属不能替代宿主进程最小权限，也不说明会话 Agent 的审批能力等同于终端安全控制。

#### 证据与依据

**依据 1 · 源码核查**：[packages/plugin/src/config.ts:230-242](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/config.ts#L230-L242)

默认具备 Host 控制、终端和远程工具。

<details>
<summary>查看原文（13行）</summary>

```text
  return {
    enabled: parsed.enabled ?? true,
    role: parsed.role ?? 'host',
    ...(serverUrl === undefined ? {} : { serverUrl }),
    httpServerAllowlist,
    deviceName: parsed.deviceName ?? env.DSH_REMOTE_DEVICE_NAME ?? hostname(),
    hostControl: { enabled: parsed.hostControl?.enabled ?? true },
    terminal: { enabled: parsed.terminal?.enabled ?? (env.DSH_REMOTE_TERMINAL_ENABLED === undefined || env.DSH_REMOTE_TERMINAL_ENABLED === 'true') },
    remoteTools: { enabled: parsed.remoteTools?.enabled ?? true },
    sidebar: { entry: parsed.sidebar?.entry === 'compact' ? 'compact' : 'standard' },
    loopback: { ports: [...new Set(parsed.loopback?.ports ?? [])] },
    forceRelay: parsed.forceRelay ?? false,
    detachedApprovalGraceSec: clampDetachedApprovalGraceSec(parsed.detachedApprovalGraceSec),
```

</details>

**依据 2 · 源码核查**：[packages/plugin/src/terminal-policy.ts:30-62](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/terminal-policy.ts#L30-L62)

终端开关、设备归属和 attachment 检查。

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

**依据 3 · 源码核查**：[scripts/install.sh:215-220](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/scripts/install.sh#L215-L220)

受管 Linux 服务的运行身份与回环监听。

```text
  // WorkingDirectory is a single raw path, not an ExecStart-style quoted word.
  // Reject paths the unit parser would trim or treat as line continuation.
  if(home.trim() !== home || /[\\\x00-\x1f\x7f]/.test(home)) abort('Unsupported service working directory');
  const workingDirectory = home.replace(/%/g, '%%');
  const contents = [marker,'[Unit]','Description=DeepSeek Harness Remote Host','After=network-online.target','Wants=network-online.target','[Service]','Type=simple','User=root',`WorkingDirectory=${workingDirectory}`,...Object.entries(env).map(([key,value])=>`Environment=${quote(key+'='+value)}`),`ExecStart=${[command,'--profile',profile,'--no-open','--host','127.0.0.1'].map(x=>quote(x,true)).join(' ')}`,'Restart=on-failure','RestartSec=5','StandardOutput=null','StandardError=null','[Install]','WantedBy=multi-user.target',''].join('\n');
  fs.mkdirSync(systemdDir, {recursive:true});
```

#### 缺口

- 真实宿主进程与各种客户端权限有效状态未验收
  **影响**：误信 UI 开关可能扩大访问范围
  **进一步探讨**：只在低权限隔离 Host 核对终端和工具已禁用，从本地查看生效配置

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 短暂断线后，原审批和写入回执分别如何处理？

**研究主题**：功能与机制、贡献与相对优势、工程质量与复用、缺陷与关键质疑

#### 完整回答

Codex 断开时只在配置允许且取得预算的情况下临时保留待审批并标记到期，其余请求走拒绝。ACP 再检查审批类型，预算或类型不合适时结束原请求。客户端收件箱区分待审批、待回答与已完成未读等状态。断线保留审批和重试写入是两件事。上传路径在当前运行内以操作标识和指纹记录回执，重复同输入复用进行中的结果。进入上传后失败时返回 unknown，账本查不到也不能说明远端没执行。客户端网关的延迟断线处理维持消费者等待载体更换，不在这段回放 RPC。

#### 证据与依据

**依据 1 · 源码核查**：[packages/plugin/src/codex/domain.ts:683-703](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/codex/domain.ts#L683-L703)

有预算才保留待审批，否则拒绝。

<details>
<summary>查看原文（21行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[packages/plugin/src/acp/gateway.ts:1366-1382](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/acp/gateway.ts#L1366-L1382)

ACP 另按审批类型限制暂留。

<details>
<summary>查看原文（17行）</summary>

```text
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
```

</details>

**依据 3 · 源码核查**：[packages/app-core/src/screens/attention-inbox-sheet.tsx:412-430](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/app-core/src/screens/attention-inbox-sheet.tsx#L412-L430)

客户端投影审批与完成未读状态。

<details>
<summary>查看原文（19行）</summary>

```text
  const digestBreakdown = useMemo(() => {
    if (!activeOverview || isConnectedHostView) return []
    const chips: Array<{ key: string; label: string; count: number; tone: AttentionToneTokens }> = []
    if (activeOverview.pendingApprovals > 0) {
      chips.push({ key: 'approval', label: strings.attention.statusApproval, count: activeOverview.pendingApprovals, tone: palette.approval })
    }
    if (activeOverview.pendingQuestions > 0) {
      chips.push({ key: 'question', label: strings.attention.statusQuestion, count: activeOverview.pendingQuestions, tone: palette.question })
    }
    if (activeOverview.runningSessions > 0) {
      chips.push({ key: 'running', label: strings.attention.statusRunning, count: activeOverview.runningSessions, tone: palette.running })
    }
    if (activeOverview.completedUnread > 0) {
      chips.push({
        key: 'completed',
        label: activeOverview.hasFailedSignal ? strings.attention.statusFailed : strings.attention.statusCompleted,
        count: activeOverview.completedUnread,
        tone: activeOverview.hasFailedSignal ? palette.failed : palette.completed,
      })
```

</details>

**依据 4 · 源码核查**：[packages/plugin/src/remote-session-tools.ts:89-119](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/remote-session-tools.ts#L89-L119)

上传标识、去重、已进入后的未知回执。

<details>
<summary>查看原文（31行）</summary>

```text
  private async execute(operation: SessionToolOperation, input: unknown, signal: AbortSignal): Promise<unknown> {
    switch (operation) {
      case 'remote_upload_file': {
        const args = sessionToolInputs[operation].parse(input)
        const fingerprint = createHash('sha256').update(JSON.stringify([operation, args])).digest('hex')
        const old = this.ledger.get(args.operationId)
        if (old) {
          if (old.fingerprint !== fingerprint) fail('OPERATION_ID_CONFLICT')
          return old.pending
        }
        if (this.ledger.size >= 1024) fail('OPERATION_LIMIT')
        const generation = this.generation
        const receipt: Receipt = { ...target(args), sessionId: args.sessionId, operationId: args.operationId, status: 'pending' }
        let uploaderEntered = false
        const pending = Promise.resolve().then(() => this.connect(args.hostId, signal, async (remote, active) => {
          const gateway = new RemoteTypertGateway(remote.client)
          if (!remote.features.remoteGateway) fail('HARNESS_SESSIONS_UNAVAILABLE')
          await this.requireSession(gateway, args, active)
          const name = args.name ?? basename(args.localPath)
          sessionToolInputs.remote_upload_file.parse({ ...args, name })
          uploaderEntered = true
          return uploadRemoteFile(remote.client, args.sessionId, args.localPath, name, active, () => {
            if (generation !== this.generation) fail('REMOTE_AUTHORITY_CHANGED')
          }, remote.features)
        })).then(result => Object.assign(receipt, result), () => {
          // Before the uploader is entered, no upload RPC can have been sent.
          // Once entered, cleanup/transport failures may hide a publication.
          receipt.status = uploaderEntered ? 'unknown' : 'rejected'
          return receipt
        })
        this.ledger.set(args.operationId, { fingerprint, receipt, pending })
```

</details>

**依据 5 · 源码核查**：[packages/plugin/src/remote-session-tools.ts:132-135](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/remote-session-tools.ts#L132-L135)

无回执明确提示先查远端实际状态。

```text
      case 'remote_get_operation': {
        const args = sessionToolInputs[operation].parse(input)
        return this.ledger.get(args.operationId)?.receipt ?? { operationId: args.operationId, status: 'not_found',
          warning: 'No receipt in this runtime. This does not prove the operation was not executed. Inspect the remote session before sending again.' }
```

**依据 6 · 源码核查**：[packages/plugin/src/remote-typert-gateway.ts:514-522](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/remote-typert-gateway.ts#L514-L522)

断线等待条件及此处不回放。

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

#### 缺口

- 跨进程重启、撤销和有竞争的审批归属未测
  **影响**：不能保证所有业务动作恰好一次或始终可恢复
  **进一步探讨**：仅以合成记录核对断线前后审批归属、到期与实际动作计数

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用才能衡量跨设备接回，又防止结果未知时重复操作？

**研究主题**：新假设与验证、效果与总成本、采用判断

#### 完整回答

保留 Host 本地核验入口，在低权限独立环境用两台授权设备查看同一合成会话。先关闭工具和终端，只对照只读历史、原生收件箱和断线状态。比较同一任务下既有浏览器访问与 Remote 的读取路径，记录工作区匹配、历史新鲜度、回连时间、额外配置和人工核对成本。待验证假设是给每种有副作用的请求一个由 Host 回读的阶段和凭据提示，可减少断线后人为递交两次。若无法确认配置生效、连接撤销效果或回执归属，就从 Host 侧结束测试且查看真实记录，不盲重试。

#### 证据与依据

**依据 1 · 源码核查**：[packages/plugin/src/remote-session-tools.ts:112-135](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/remote-session-tools.ts#L112-L135)

有副作用结果的状态核对原则。

<details>
<summary>查看原文（24行）</summary>

```text
          }, remote.features)
        })).then(result => Object.assign(receipt, result), () => {
          // Before the uploader is entered, no upload RPC can have been sent.
          // Once entered, cleanup/transport failures may hide a publication.
          receipt.status = uploaderEntered ? 'unknown' : 'rejected'
          return receipt
        })
        this.ledger.set(args.operationId, { fingerprint, receipt, pending })
        return pending
      }
      case 'remote_download_file': {
        const args = sessionToolInputs[operation].parse(input)
        const generation = this.generation
        return this.onHost(args, signal, async (gateway, active) => {
          await this.requireSession(gateway, args, active)
          return downloadRemoteFile(gateway, args.sessionId, args.path, active, () => {
            if (generation !== this.generation) fail('REMOTE_AUTHORITY_CHANGED')
          })
        })
      }
      case 'remote_get_operation': {
        const args = sessionToolInputs[operation].parse(input)
        return this.ledger.get(args.operationId)?.receipt ?? { operationId: args.operationId, status: 'not_found',
          warning: 'No receipt in this runtime. This does not prove the operation was not executed. Inspect the remote session before sending again.' }
```

</details>

**依据 2 · 源码核查**：[packages/plugin/src/terminal-policy.ts:30-44](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/terminal-policy.ts#L30-L44)

先核可实际拒绝的终端开关。

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[packages/plugin/src/remote-typert-gateway.ts:77-103](https://github.com/liguobao/ds-harness-remote/blob/0c26f22d005788679edc2108905dbcf453345b19/packages/plugin/src/remote-typert-gateway.ts#L77-L103)

历史读取存在缓存回退。

<details>
<summary>查看原文（27行）</summary>

```text
    if (endpoint === 'session/page' || endpoint === 'session/history' || endpoint === 'session/projections') {
      const sessionId = extractSessionIdFromGatewayPayload(payload)
      if (sessionId !== undefined) {
        const key = canonicalUnaryHistoryKey(endpoint, payload)
        const cached = this.historyCache.getUnary(this.client, sessionId, key)
          ?? (endpoint === 'session/page' ? this.historyCache.slicePageFromSnapshot(this.client, sessionId, payload) : undefined)
        if (cached !== undefined) return { ok: true, value: cached }
        return await this.historyCache.runSingleFlightUnary<TypertRpcResult>(
          this.client,
          sessionId,
          key,
          signal,
          async sharedSignal => {
            const readEpoch = this.historyCache.beginReadEpoch()
            try {
              const result = await this.dispatchRemote(endpoint, payload, sharedSignal)
              if (result.ok) {
                this.historyCache.setUnary(this.client, sessionId, key, result.value, readEpoch)
              }
              return result
            } catch (error) {
              if (!sharedSignal.aborted && !(isRecord(error) && error.isDSHRemoteError === true)) {
                const fallback = this.historyCache.getFallbackUnary(sessionId, endpoint, key, payload)
                if (fallback !== undefined) return { ok: true, value: fallback }
              }
              throw error
            }
```

</details>

#### 缺口

- 无双设备、网络丢包和人工成本数据
  **影响**：不能断言提高接回效率或线上可用性
  **进一步探讨**：记录同一组虚构会话在固定 Host 的只读成功率、回连时间和人工对照开销

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

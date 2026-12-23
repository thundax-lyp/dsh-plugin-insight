# DeepSeek Harness Remote

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[c4bfb15](https://github.com/liguobao/ds-harness-remote/tree/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1)

<!-- BEGIN META -->
[![GitHub ★ 5,018](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=5%2C018&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/liguobao/ds-harness-remote) [![npm 30d 144,457](https://img.shields.io/static/v1?label=npm+30d&message=144%2C457&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/ds-harness-remote) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/ds-harness-remote)
<!-- END META -->

> **功能**：从桌面或移动客户端继续查看原机上的开发会话，支持共享模型和按操作标识查询上传回执。

> **亮点**：把工作区核验、模型来源转换和操作查询放进跨设备工作流。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：重放状态按来源处理，正文仍需获准传输。查无回执也可能已执行，须回原机核对。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 手机能连到开发机，是否就能确认当前工作区？](#detail-section-11)
  - [Q02 · 借用另一台机器的模型时，哪些历史信息会跟过去？](#detail-section-12)
  - [Q03 · 文件发送后断开，重复提交是否安全？](#detail-section-13)
  - [Q04 · 什么时候值得从本机查看切换到远端？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：开发者离开工位后需要核对远端工作区和任务进展，尤其要判断文件是否已经发出。

回到开发机查看结果无需额外链路，但无法在外及时核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 控制路由 | 接入桌面宿主 | 依赖服务在线 |
| 文件工具 | 按操作查询 | 记录限当前实例 |
| 界面 | 原机项目入口 | 支持范围按客户端核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 桌面主机和对应后端 | 必需 | 保持项目可用 | 无法继续任务 |
| 受信设备和网络 | 必需 | 连接控制端 | 改回本机 |
| 自建 TURN | 可选 | 辅助中继 | 该路径不可用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户选择受控主机 | 确认项目可远程处理 |
| 定位 | 核对后端和目录 | 变化则停止 |
| 发送 | 上传样本并记录操作标识 | 检查返回状态 |
| 核查 | 对照原机附件 | 状态未知时避免重发 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 部署 | 在线设备及中继费用未知 | 配置授权和连接 | 耗时未测 |
| 使用 | 带宽、模型费用随使用变化 | 核对目标与内容 | 延迟未知 |
| 恢复 | 回机核查成本未知 | 检查授权与附件 | 耗时依环境 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 目录 | 有真实路径复查 | 各后端覆盖程度 |
| 上传 | 能区分拒绝与结果不明 | 中断时实际发布结果 |

> **思考**：重放状态按来源处理，正文仍需获准传输。查无回执也可能已执行，须回原机核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把工作区核验、模型来源转换和操作查询放进跨设备工作流。[Q01](#research-q01) [Q02](#research-q02) [Q03](#research-q03)

上传账本仅代表当前实例，模型上下文转换也只在匹配目标时延续。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

重放状态按来源处理，正文仍需获准传输。查无回执也可能已执行，须回原机核对。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

限受控主机与非敏感项目先试。失去授权或回执不明时停止远程提交并回原机查验。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查目录、消息投影和上传状态，未实测跨端通信。

- 已检查：作者 README、包清单、源码路径 README.md、packages/plugin/src/index.ts、packages/plugin/src/acp/gateway.ts、cordis.patch.yml、packages/plugin/src/model-share/adapter.ts、packages/plugin/src/model-share/replay-source.ts、packages/plugin/src/model-share/host.ts、packages/plugin/src/remote-session-tools.ts、packages/plugin/src/server-connection.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查桌面入口、ACP 目录、共享模型与上传回执，未验证加密实现或移动端兼容性。
- 下一步：用已知目录和样本文件比对客户端显示、主机接收记录及操作状态。

**分析版本**

- **仓库**：[liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote)
- **版本号**：0.6.12（[固定提交 c4bfb15](https://github.com/liguobao/ds-harness-remote/tree/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1)）
- **版本日期**：2026-12-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

在上传回执旁列出主机、会话和最后确认阶段，比较断线后的误重发次数。[Q04](#research-q04)

用已知目录和样本文件比对客户端显示、主机接收记录及操作状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 71 | 11554 | — | — | 201791 |
| .tsx | source | 144 | 53619 | 50350 | 1141 | — |
| .ts | source | 592 | 200934 | 181276 | 8677 | — |
| .cjs | source | 1 | 204 | 200 | 0 | — |
| .js | source | 14 | 1977 | 1728 | 131 | — |
| .ts | test | 354 | 171947 | 157719 | 4272 | — |
| .mjs | source | 21 | 2708 | 2005 | 551 | — |
| .js | example | 1 | 32 | 29 | 0 | — |
| .md | example | 3 | 110 | — | — | 1224 |
| .mjs | test | 2 | 495 | 470 | 0 | — |
| .mjs | example | 1 | 56 | 54 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 50](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=50&color=737b86&logo=github)](https://github.com/liguobao/ds-harness-remote/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 174](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=174&color=737b86&logo=github)](https://github.com/liguobao/ds-harness-remote/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 147](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=147&color=737b86&logo=github)](https://github.com/liguobao/ds-harness-remote/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：离开开发机后，如何确认会话、模型上下文和文件操作仍指向原主机？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 手机能连到开发机，是否就能确认当前工作区？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

离开工位的开发者可以从移动端查看原机上的任务。根补丁挂入桌面宿主，插件读当前配置，切换控制路由时先释放旧注册。需保持原机、对应后端和网络可用。以 ACP 的目录校验为例，拿到会话后还要比对后端，解析绝对路径并确认目录存在，再核对异步操作期间记录是否变化。目录变化会中止这条路径，不能用连接成功代替工作区确认。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:45-51](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/README.md#L45-L51)

作者列出客户端与连接方式

```text
- Access your local Harness instance remotely from the web, a PC, or a mobile device: DSH first, with Codex, Cursor, and Antigravity support too.
- DeepSeek Harness Desktop is ready to use after installation, with its native interface and no separate desktop conversation UI.
- Create workspaces, configure models, and switch conversation models with the same smooth workflow as local use.
- **[Cross-device model sharing](docs/model-sharing.md)** — Use models shared by a remote host over an end-to-end encrypted connection. Your Agent runs locally, and your conversation stays on your device. Share once, use everywhere.
- No public listening port or public IP is required on the Harness Host. Connect from anywhere with internet access over a bidirectional end-to-end encrypted channel.
- Prefer P2P connections, use TURN relay nodes worldwide, and fall back to multiple Server Relays when needed.
- Access workspace files, read-only previews, remote terminals, and authorized local development-service previews through the native Harness sidebar.
```

**依据 2 · 源码核查**：[packages/plugin/src/index.ts:126-135](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/index.ts#L126-L135)

入口定位配置

<details>
<summary>查看原文（10行）</summary>

```text
export function apply(ctx: Context, entry: EntryConfig | ConfigShape | undefined = undefined): void {
  ctx.inject(['webServer'], observeWebRoutes)
  const readConfig = (): ConfigInput => readEntryConfig(entry)
  const entryId = locateEntryId(ctx)
  // rc.1 (DSH-0.1.7-RC1-04): the settings-namespace registry is gone. The
  // plugin declares its editable fields as the entry's volatile Cordis Config
  // (config.ts) and only records its page policy here (`auto: false` — the
  // plugin ships its own card); values persist in the active profile's
  // `cordis.patch.yml` under this entry id.
  //
```

</details>

**依据 3 · 源码核查**：[packages/plugin/src/index.ts:845-858](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/index.ts#L845-L858)

释放后重注册

<details>
<summary>查看原文（14行）</summary>

```text
    transition = transition.then(async () => {
      const previous = disposeRoute
      disposeRoute = undefined
      if (previous !== undefined) {
        try {
          await previous()
        } catch (error) {
          onError?.(error)
        }
      }
      if (disposed) return
      disposeRoute = controlRuntime.register(connection, nextWebServer)
    }).catch(error => {
      onError?.(error)
```

</details>

**依据 4 · 源码核查**：[packages/plugin/src/acp/gateway.ts:3158-3182](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/acp/gateway.ts#L3158-L3182)

目录及会话复核

<details>
<summary>查看原文（25行）</summary>

```text
    if (!this.sessionCwds.has(sessionId)) await this.refreshCatalogSessionsCoalesced(backend)
    assertCurrent()
    const session = this.sessionCwds.get(sessionId)
    if (!session || session.backend !== backend) throw new RpcError('ACP_WORKSPACE_UNAVAILABLE', 'The ACP session has no trusted workspace.')
    const canonical = await this.requireExistingDirectory(session.cwd)
    assertCurrent()
    const current = this.sessionCwds.get(sessionId)
    if (canonical !== session.cwd || current?.backend !== backend || current.cwd !== canonical) {
      throw new RpcError('ACP_WORKSPACE_UNAVAILABLE', 'The ACP session workspace authority changed.')
    }
    return canonical
  }

  private async requireExistingDirectory(path: string): Promise<string> {
    if (!isAbsolute(path)) {
      throw new RpcError('CURSOR_PATH_NOT_ALLOWED', 'The Cursor working directory must be an absolute path.')
    }
    try {
      const canonical = await realpath(path)
      const info = await stat(canonical)
      if (!info.isDirectory()) {
        throw new RpcError('CURSOR_PATH_NOT_ALLOWED', 'The Cursor working directory must be an existing directory.')
      }
      return canonical
    } catch (error) {
```

</details>

**依据 5 · 源码核查**：[cordis.patch.yml:7-13](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/cordis.patch.yml#L7-L13)

宿主注入网页服务

```text
- insert:
    - id: ds-harness-remote
      name: ds-harness-remote
      inject:
        - webServer
      config:
        enabled: true
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 借用另一台机器的模型时，哪些历史信息会跟过去？

**研究主题**：工程质量与复用、功能与机制、缺陷与关键质疑

#### 完整回答

借用方把消息按目标主机投影。对识别到的助手消息，远程路由能按目标主机解开时恢复提供方和模型名称，并保留该来源的重放状态。其他主机或本地来源若带重放状态，则移除该字段。接收端兼顾旧消息，只有本机标识存在且路由匹配才恢复来源。这里处理的是适配器上下文，移除一个字段并未移除对话正文。使用前仍需确认消息允许交给该主机处理。

#### 证据与依据

**依据 1 · 源码核查**：[packages/plugin/src/model-share/adapter.ts:510-521](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/model-share/adapter.ts#L510-L521)

发起端传目标主机

<details>
<summary>查看原文（12行）</summary>

```text
      if (aborted || signal?.aborted === true) {
        if (hadRetainedImages) void requestClose()
        yield { type: 'finish', reason: { kind: 'aborted', failure: { code: 'ABORTED', message: 'The call was cancelled by the borrower.' } } }
        return
      }
      const projectedMessages = projectBorrowerMessagesForHost(messages, transport.hostId)
      await transport.open({
        modelId: route,
        streamId,
        messages: projectedMessages,
        ...(options.system === undefined ? {} : { system: options.system }),
        ...(options.tools === undefined ? {} : { tools: options.tools as unknown[] }),
```

</details>

**依据 2 · 源码核查**：[packages/plugin/src/model-share/replay-source.ts:103-146](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/model-share/replay-source.ts#L103-L146)

分类复制消息

<details>
<summary>查看原文（44行）</summary>

```text
export function projectBorrowerMessagesForHost(
  messages: unknown[],
  targetHostId: string,
): unknown[] {
  let rewritten: unknown[] | undefined
  for (const [index, message] of messages.entries()) {
    const hit = asAssistantModelSource(message)
    if (hit === undefined) {
      rewritten?.push(message)
      continue
    }
    const { message: record, source } = hit
    if (source.provider !== REMOTE_HOST_PROVIDER_ID) {
      if (source.replayState !== undefined) {
        rewritten ??= messages.slice(0, index)
        rewritten.push({ ...record, source: stripReplayState(source) })
      } else {
        rewritten?.push(message)
      }
      continue
    }

    const unwrapped = unwrapHostPrefixedRoute(source.model, targetHostId)

    if (unwrapped !== undefined) {
      rewritten ??= messages.slice(0, index)
      rewritten.push({
        ...record,
        source: {
          ...source,
          provider: unwrapped.provider,
          model: unwrapped.model,
        },
      })
      continue
    }

    if (source.replayState !== undefined) {
      rewritten ??= messages.slice(0, index)
      rewritten.push({ ...record, source: stripReplayState(source) })
      continue
    }

    rewritten?.push(message)
```

</details>

**依据 3 · 源码核查**：[packages/plugin/src/model-share/host.ts:629-638](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/model-share/host.ts#L629-L638)

主机恢复旧来源

<details>
<summary>查看原文（10行）</summary>

```text

  private async pump(active: ActiveStream, provider: string, model: string, request: OpenRequest): Promise<void> {
    try {
      const requestAttachments = this.buildRequestAttachments(active)
      const messages = restoreLegacyBorrowedSources(request.messages, this.localHostId)
      const options: Record<string, unknown> = {
        provider,
        model,
        messages,
        ...(request.system === undefined ? {} : { system: request.system }),
```

</details>

**依据 4 · 源码核查**：[packages/plugin/src/model-share/replay-source.ts:163-192](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/model-share/replay-source.ts#L163-L192)

按本机标识匹配

<details>
<summary>查看原文（30行）</summary>

```text
export function restoreLegacyBorrowedSources(
  messages: unknown[],
  localHostId?: string,
): unknown[] {
  if (localHostId === undefined || localHostId === '') return messages
  let rewritten: unknown[] | undefined
  for (const [index, message] of messages.entries()) {
    const hit = asAssistantModelSource(message)
    if (hit === undefined || hit.source.provider !== REMOTE_HOST_PROVIDER_ID) {
      rewritten?.push(message)
      continue
    }
    const { message: record, source } = hit
    const restored = unwrapHostPrefixedRoute(source.model, localHostId)

    if (restored !== undefined) {
      rewritten ??= messages.slice(0, index)
      rewritten.push({
        ...record,
        source: {
          ...source,
          provider: restored.provider,
          model: restored.model,
        },
      })
    } else {
      rewritten?.push(message)
    }
  }
  return rewritten ?? messages
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 文件发送后断开，重复提交是否安全？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

上传工具按操作标识查账，并核对参数指纹。同标识同参数复用已有结果，指纹不同则报冲突。确认远端支持和目标会话后才进入上传。此前失败记作拒绝，此后失败可能已经发布文件，因此记作未知。查询找不到记录只说明当前运行实例没有回执。此时应从原机会话确认附件和结果，再决定是否需要重新发送。账本达到 1024 条时会拒绝新的操作编号。上传和下载都检查授权代次变化，但下载走独立分支，不能假定它有同样的回执查询。

#### 证据与依据

**依据 1 · 源码核查**：[packages/plugin/src/remote-session-tools.ts:162-183](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/remote-session-tools.ts#L162-L183)

复用、冲突及目标检查

<details>
<summary>查看原文（22行）</summary>

```text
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
```

</details>

**依据 2 · 源码核查**：[packages/plugin/src/remote-session-tools.ts:184-202](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/remote-session-tools.ts#L184-L202)

进入上传前后分别处理

<details>
<summary>查看原文（19行）</summary>

```text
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
```

</details>

**依据 3 · 源码核查**：[packages/plugin/src/remote-session-tools.ts:203-207](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/remote-session-tools.ts#L203-L207)

无记录提示

```text
      case 'remote_get_operation': {
        const args = sessionToolInputs[operation].parse(input)
        return this.ledger.get(args.operationId)?.receipt ?? { operationId: args.operationId, status: 'not_found',
          warning: 'No receipt in this runtime. This does not prove the operation was not executed. Inspect the remote session before sending again.' }
      }
```

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候值得从本机查看切换到远端？

**研究主题**：采用判断、效果与总成本、贡献与相对优势、新假设与验证

#### 完整回答

对需频繁离开工位的人，保留原机工作区和操作查询可以免去在移动端另建项目。代价是主机持续在线、维护设备授权和协调服务，自建 TURN 还需额外部署。设备撤销与普通掉线有不同处理，授权失效应停止并回本机复核。建议在回执旁显示主机、会话和最后确认阶段，以模拟断线的无敏感样例比较误重发次数。若同样需要回机核查且次数未减少，保留原流程。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:117-117](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/README.md#L117-L117)

作者说明自建条件

```text
For self-hosting, use the repository's [minimal Server](apps/server/README.md). The current version includes WebRTC LAN/P2P/TURN coordination (TURN requires your own coturn deployment) and an encrypted Relay Server, but does not provide the full hosted Remote Web experience.
```

**依据 2 · 源码核查**：[packages/plugin/src/server-connection.ts:794-821](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/server-connection.ts#L794-L821)

撤销与普通断开

<details>
<summary>查看原文（28行）</summary>

```text
      if (payload.code === 'DEVICE_REVOKED') {
        this.terminalError = payload.code
        if (this.forceCloseSocket) this.forceCloseSocket(4004, 'device revoked')
        else this.socket?.close(4004, 'device revoked')
      } else if (payload.connectionId !== undefined) {
        await this.dropTunnel(payload.connectionId, payload.code, {
          closedBy: 'server',
          retryable: payload.retryable,
        })
        const fields = {
          code: safeControlLogCode(payload.code),
          connectionId: shortId(payload.connectionId),
          retryable: payload.retryable,
        }
        // Retryable closes also cover ordinary Client disconnects, so they stay
        // at info. Debug hid the Server-side origin that shares the
        // CONNECTION_FAILED fallback code with local channel failures.
        if (payload.retryable) this.logger.info('server closed a remote connection', fields)
        else this.logger.warn('server closed a remote connection', fields)
      } else if (payload.code === 'AUTH_INVALID' || payload.code === 'TOKEN_EXPIRED') {
        this.logger.warn('server returned a control error', { code: safeControlLogCode(payload.code), retryable: payload.retryable })
        if (this.forceCloseSocket) this.forceCloseSocket(4002, payload.code)
        else this.socket?.close(4002, payload.code)
      } else if (payload.code === 'UNSUPPORTED_VERSION') {
        this.terminalError = payload.code
        this.logger.warn('server returned a control error', { code: safeControlLogCode(payload.code), retryable: payload.retryable })
        if (this.forceCloseSocket) this.forceCloseSocket(4011, 'unsupported version')
        else this.socket?.close(4011, 'unsupported version')
```

</details>

**依据 3 · 源码核查**：[packages/plugin/src/remote-session-tools.ts:203-207](https://github.com/liguobao/ds-harness-remote/blob/c4bfb151bcfe3ea075e0aae2e262f5acdf64c1c1/packages/plugin/src/remote-session-tools.ts#L203-L207)

核验依赖本机记录

```text
      case 'remote_get_operation': {
        const args = sessionToolInputs[operation].parse(input)
        return this.ledger.get(args.operationId)?.receipt ?? { operationId: args.operationId, status: 'not_found',
          warning: 'No receipt in this runtime. This does not prove the operation was not executed. Inspect the remote session before sending again.' }
      }
```

#### 缺口

- 未观察跨设备断线恢复
  **影响**：不能保证传输连续或避免重复
  **进一步探讨**：对照原机文件列表及操作回执

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

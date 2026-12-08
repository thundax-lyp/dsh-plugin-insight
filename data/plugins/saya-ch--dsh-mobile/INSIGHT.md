# DSH Mobile

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[39cecc3](https://github.com/saya-ch/dsh-mobile/tree/39cecc3d60aa6c8b0aa43828a893398cbb493d63)

<!-- BEGIN META -->
[![GitHub ★ 1,068](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C068&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/saya-ch/dsh-mobile) [![npm 30d 36,887](https://img.shields.io/static/v1?label=npm+30d&message=36%2C887&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-mobile)
<!-- END META -->

> **功能**：为 DeepSeek Harness 提供局域网与远程访问、设备配对和移动界面。

> **亮点**：[Q01](#research-q01) 把设备配对应用于原 DSH 会话，[Q02](#research-q02) 给设备凭证持久撤销及连接回收。

> **主要限制**：[Q02](#research-q02) 网关连接停止与上游任务不同，[Q03](#research-q03) 通知排队不能代替实际结果。仅在可核状态时采用。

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
  - [Q01 · 手机配对如何获得对原会话的持续访问？](#detail-section-11)
  - [Q02 · 撤销或设备文件损坏后有哪些状态要核查？](#detail-section-12)
  - [Q03 · 通知和远程组件报错为什么不能替代直接打开会话？](#detail-section-13)
  - [Q04 · 在可信网中试哪些动作，如何评估是否省去桌面往返？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：偶尔须离开电脑仍要查原会话的 DSH 用户，希望不用重新搬运上下文。

从电脑上完整使用原会话，换设备时手工转发文本和结果。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 配对和访问 | 从手机看原 DSH 会话 | 要求可信网络与正确 Host |
| 设备撤销 | 关闭设备会话与相关资源 | 上游工作需独立核对 |
| 通知及诊断 | 可选提醒与连接检查 | 通知不代替实际到达或任务终态 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH Host、上游 Web 与可信局域网 | 必需 | 访问原会话 | 回电脑查看 |
| 受控手机与设备状态文件 | 配对必需 | 绑定和撤销 | 停止接入并重新检查设备 |
| 系统通知与远程组件 | 可选 | 增设提醒与其它网络入口 | 小规模试用维持关闭 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 选无敏对话和可信网络 | 确认电脑端原会话 |
| 接续 | 用受控手机配对并查看同一会话 | 无法对应身份时关闭 |
| 退出 | 撤销后核旧设备与电脑端任务 | 仍有访问或不明状态时停止 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 现有宿主和局域网 | 核设备、兼容及权限 | 配置耗时未知 |
| 持续 | 网络与状态存储 | 看回执并管理各设备 | 费用未知 |
| 退出 | 必要的备份 | 检查旧设备和已发起任务 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 原会话接续 | 有上游连接与配对状态 | 可用率与移动端行为 |
| 撤销和提醒 | 独立连接回收和推送状态 | 在途任务及用户实际收件 |

> **思考**：[Q02](#research-q02) 网关连接停止与上游任务不同，[Q03](#research-q03) 通知排队不能代替实际结果。仅在可核状态时采用。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把设备配对应用于原 DSH 会话，[Q02](#research-q02) 给设备凭证持久撤销及连接回收。

设备状态写入与会话回收有明确顺序，异常隔离保留原件。升级、推送及网络组件诊断各自有完成态。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 网关连接停止与上游任务不同，[Q03](#research-q03) 通知排队不能代替实际结果。仅在可核状态时采用。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 仅在可信局域网用无敏会话试读。不要用通知或连接状态代替独立核对上游工作。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认网关、设备与通知独立状态。未验收实际 App、可达性和远程服务。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/plugin.ts、src/access.ts、src/gateway.ts、src/storage.ts、src/durable-state.ts、src/mobile-push/service.ts、src/mobile-push/sender.ts、src/mobile-push/delivery.ts、src/frp-component.ts、src/release-update.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根的 Host 配对、持久设备状态、网关回收、推送和代表性诊断；未逐项验证 App 交互与远程通道。
- 下一步：未执行目标插件。建议同一授权小样本分别检查手机浏览、撤销及桌面原状态。

**分析版本**

- **仓库**：[saya-ch/dsh-mobile](https://github.com/saya-ch/dsh-mobile)
- **版本号**：0.9.13（[固定提交 39cecc3](https://github.com/saya-ch/dsh-mobile/tree/39cecc3d60aa6c8b0aa43828a893398cbb493d63)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 将撤销、连接及上游结果作为同一回执的三项状态，待测能否减少断线后的重复操作。

未执行目标插件。建议同一授权小样本分别检查手机浏览、撤销及桌面原状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 73 | 11121 | — | — | 253167 |
| .js | source | 1 | 49 | 42 | 4 | — |
| .mjs | source | 99 | 26022 | 23144 | 1997 | — |
| .ts | source | 162 | 59257 | 49439 | 7397 | — |
| .ts | test | 249 | 66680 | 58534 | 4596 | — |
| .mjs | example | 1 | 99 | 70 | 26 | — |
| .mjs | test | 3 | 273 | 232 | 31 | — |

</details>

**活跃度**

[![Issue 未关闭 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=19&color=737b86&logo=github)](https://github.com/saya-ch/dsh-mobile/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 49](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=49&color=737b86&logo=github)](https://github.com/saya-ch/dsh-mobile/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 49](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=49&color=737b86&logo=github)](https://github.com/saya-ch/dsh-mobile/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：从可信局域网中的手机临时接续 DSH 会话时，配对、撤销、断线和通知的实际完成判据分别是什么？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 手机配对如何获得对原会话的持续访问？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

需要短暂离开电脑、仍想看原 DSH 会话的人不必中途复制提示和结果。Host 从当前上游 Web 服务确定来源、创建本机网关和设备状态存储，网关继承实际 Host 的会话功能。配对窗口只消费一次，服务在并发控制内复核有效期，创建独立设备和会话记录，只持久化设备凭证摘要。换设备接续成立以可信网络及正确上游为前提。独立问题卡布局与文档 Skill 可随 bundle 挂载，但它们不会自行打开访问通道或给额外设备资格。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:9-24](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/cordis.patch.yml#L9-L24)

网关默认初始关闭及宿主注入。

<details>
<summary>查看原文（16行）</summary>

```text
- insert:
    - id: mobile-access
      name: dsh-mobile
      inject: [webServer, connection]
      config:
        setupFile: !!js dshHomePath('mobile-access/setup.json')
        stateFile: !!js dshHomePath('mobile-access/devices.json')
        controlFile: !!js dshHomePath('mobile-access/control.json')
        customCssFile: !!js dshHomePath('mobile-access/mobile.css')
        customScriptFile: !!js dshHomePath('mobile-access/mobile.js')
        initiallyEnabled: false
        listenHost: 127.0.0.1
        listenPort: 3443
        allowedCidrs: [127.0.0.0/8]
        tls:
          mode: disabled
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:33-42](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/cordis.patch.yml#L33-L42)

独立的布局与文档组合。

<details>
<summary>查看原文（10行）</summary>

```text
    - id: dsh-ui-fixes
      name: ./packages/question-fixes/lib/index.mjs

    # Documentation only: registers one skill describing the access channels, where their
    # state lives and what must be left to the user. `inject: [skills]` keeps the row
    # waiting instead of failing when a deployment has no skill service, and its own
    # switch lets the user drop the documentation without touching the gateway.
    - id: dsh-mobile-skill
      name: dsh-mobile/mobile-skill
      inject: [skills]
```

</details>

**依据 3 · 源码核查**：[src/plugin.ts:1010-1032](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/plugin.ts#L1010-L1032)

宿主为活动上游创建真实网关及设备库。

<details>
<summary>查看原文（23行）</summary>

```text
  const startGateway = async (candidateConfig: PluginConfig): Promise<MobileAccessRuntime> => {
    const resolved = withInstallationIdentity(parseGatewayConfig({
      ...candidateConfig,
      upstreamOrigin: template.upstreamOrigin.origin,
    }, activeUpstreamOrigin), frpIdentity, candidateConfig.instanceId !== undefined)
    const candidate = new MobileAccessGateway(
      resolved,
      new JsonDeviceStore(resolved.stateFile, resolved.maxDevices, logger),
      mobileAccess,
      upstreamLoginUrl,
      webSocketPaths,
      blockedUpgradePaths,
      (source, code) => { logger.warn('%s discovery degraded while DSH remains available: %s', source, code) },
      clientModulePreferences,
      entry => { logger.warn('auth failure %s', JSON.stringify(entry)) },
      entry => { logger.warn('http failure %s', JSON.stringify(entry)) },
      entry => { logger.info('upstream auth %s', JSON.stringify(entry)) },
      entry => { logger.warn('slow api %s', JSON.stringify(entry)) },
      pushGatewayFacade,
    )
    await candidate.start()
    lanGateway = candidate
    const removeTaskSink = taskEventHub.add(candidate)
```

</details>

**依据 4 · 源码核查**：[src/access.ts:337-359](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/access.ts#L337-L359)

配对窗口在并发锁内重新检查并消费。

<details>
<summary>查看原文（23行）</summary>

```text
  async pair(sourceKey: string, token: string, label?: string, client?: string): Promise<PairingResult> {
    this.requireInitialized()
    const initialNow = this.now()
    const initialWindow = this.pairingWindow
    // Reject unknown guesses before the serialized mutation queue. A candidate
    // is checked again inside it because another pairing or opening can replace
    // the one-time window while this request waits.
    if (token.length > 512 || initialWindow === undefined || initialWindow.expiresAt <= initialNow
      || !matchesDigest(token, initialWindow.digest)) {
      this.rejectPairingAttempt(sourceKey, initialNow)
    }
    if (this.pairPending) throw new AccessError(429, 'rate_limited')
    this.pairPending = true
    try {
      return await this.exclusive(async () => {
        const now = this.now()
        const window = this.pairingWindow
        if (window === undefined || window.expiresAt <= now || !matchesDigest(token, window.digest)) {
          if (window !== undefined && window.expiresAt <= now) this.pairingWindow = undefined
          this.rejectPairingAttempt(sourceKey, now)
        }
        this.pairingWindow = undefined
        const active = this.devices.filter(device => device.revokedAt === undefined && device.expiresAt > now)
```

</details>

**依据 5 · 源码核查**：[src/access.ts:364-378](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/access.ts#L364-L378)

带标签与到期，保存设备后再创建会话。

<details>
<summary>查看原文（15行）</summary>

```text
        const device: StoredDevice = Object.freeze({
          id: deviceId,
          label: normalizeLabel(label, deviceId, client),
          ...(client === undefined ? {} : { client }),
          tokenDigest: digestHex(deviceToken),
          createdAt: now,
          expiresAt: now + this.options.deviceTtlMs,
          lastSeenAt: now,
          ...(this.options.pairingInstanceId === undefined ? {} : { nativeInstanceId: this.options.pairingInstanceId }),
        })
        const retained = this.devices.filter(candidate => candidate.revokedAt === undefined && candidate.expiresAt > now)
        const next = [...retained, device]
        await this.store.save(this.snapshot(next))
        this.devices = next
        const session = this.createSession(device, now)
```

</details>

#### 缺口

- 移动端和上游 DSH 的固定版本未运行。
  **影响**：不能保证当前手机可复用原对话页面。
  **进一步探讨**：在可信网络用合成会话核对设备状态和桌面同一历史。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 撤销或设备文件损坏后有哪些状态要核查？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

撤销先持久化移除设备，随后终止该设备上的会话，网关让撤销通知先入流，再回收所属连接和客户端偏好。清理推送与偏好有自己的失败告警；网关关闭连接并不证明上游已经开始的任务被取消。设备库写入先限制临时文件、刷盘再替换，尽可能刷目录。遇坏 JSON 先保留限制权限的隔离副本，然后退到空设备集合，要求重新配对；若保留坏文件的过程失败，则拒绝启动。此流程把损坏和未授权区分开，但没有证明任意系统的断电恢复、全部并发和所有设备都正确。

#### 证据与依据

**依据 1 · 源码核查**：[src/access.ts:470-485](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/access.ts#L470-L485)

先持久撤销后逐会话终止并广播。

<details>
<summary>查看原文（16行）</summary>

```text
  async revokeDevice(deviceId: string): Promise<boolean> {
    this.requireInitialized()
    return this.exclusive(async () => {
      const next = this.devices.filter(device => device.id !== deviceId)
      if (next.length === this.devices.length) return false
      await this.store.save(this.snapshot(next))
      this.devices = next
      try {
        for (const [key, session] of this.sessions) {
          if (session.deviceId === deviceId) this.removeSession(key, 'revoked')
        }
      } finally {
        this.emitDevicesRemoved([deviceId], 'revoked')
      }
      return true
    })
```

</details>

**依据 2 · 源码核查**：[src/gateway.ts:1624-1651](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/gateway.ts#L1624-L1651)

会话连接和设备推送清理属于各自步骤。

<details>
<summary>查看原文（28行）</summary>

```text
      const invalidate = this.pushGateway?.invalidateDevices
      if (invalidate === undefined) return
      const mutation = Promise.resolve().then(() => invalidate(config.stateFile, ids))
        .catch(() => { process.emitWarning('Unable to remove revoked device notification state', { code: 'DSH_MOBILE_PUSH_REVOKE_FAILED' }) })
      this.pushDeviceRevocations.add(mutation)
      void mutation.finally(() => this.pushDeviceRevocations.delete(mutation))
    })
    this.removeSessionListener = this.access.onSessionEnded((authorization, reason) => {
      for (const view of this.mobileDocumentViews.values()) {
        if (view.sessionKey === authorization.sessionKey) this.removeMobileDocumentView(view)
      }
      if (reason === 'revoked') {
        const cleanup = this.clientModulePreferences.removeDevice(authorization.deviceId)
          .catch(() => { process.emitWarning('Unable to remove revoked device client preferences', { code: 'DSH_MOBILE_PREFERENCE_CLEANUP_FAILED' }) })
        this.clientModuleRevocations.add(cleanup)
        void cleanup.finally(() => this.clientModuleRevocations.delete(cleanup))
        if (!this.pendingDeviceRevocations.has(authorization.deviceId)) {
          this.pendingDeviceRevocations.add(authorization.deviceId)
          this.broadcastDeviceRevoked(authorization.deviceId)
        }
        // Let the final SSE frame enter the socket before revocation closes
        // the session-owned stream and WebSockets.
        setImmediate(() => {
          this.abortSessionResources(authorization.sessionKey)
          this.pendingDeviceRevocations.delete(authorization.deviceId)
        })
      } else {
        this.abortSessionResources(authorization.sessionKey)
```

</details>

**依据 3 · 源码核查**：[src/storage.ts:159-186](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/storage.ts#L159-L186)

设备状态损坏隔离后起为空，隔离失败阻断。

<details>
<summary>查看原文（28行）</summary>

```text
      const quarantined = `${this.file}.corrupt-${randomBytes(6).toString('hex')}`
      try {
        // Restricted before it is moved: if this fails, the file is still at its own path and nothing
        // has been lost. Doing it after the rename would mean a failed restriction leaves the state gone and
        // a world-readable copy behind.
        await restrictPrivateFile(this.file)
        await rename(this.file, quarantined)
      } catch (quarantineError) {
        // Quarantining is what makes starting safe. If it fails, refuse to start rather than run on a
        // state nobody can explain.
        throw new Error('device state is not valid JSON and could not be quarantined', {
          cause: new AggregateError([error, quarantineError], 'device state quarantine failed'),
        })
      }
      const detail = `device state was not valid JSON and has been moved to ${quarantined}; every paired device must pair again`
      process.emitWarning(detail, { code: 'DSH_MOBILE_DEVICE_STATE_CORRUPT' })
      // The Node warning goes to stderr, which the plugin's own log never sees; the reporter is what
      // actually reaches the person reading dsh-mobile.log.
      this.reporter?.warn('%s', detail)
      // Written back so a second load sees the same answer instead of the ENOENT branch, and so the next
      // start does not quarantine the same state again.
      const empty: DeviceSnapshot = Object.freeze({ version: 1, devices: Object.freeze([]) })
      try {
        await this.save(empty)
      } catch (writeError) {
        this.reporter?.warn('%s', `the quarantined device state could not be rewritten: ${String(writeError)}`)
      }
      return empty
```

</details>

**依据 4 · 源码核查**：[src/storage.ts:191-204](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/storage.ts#L191-L204)

实际设备文件保存进入持久刷盘路径。

<details>
<summary>查看原文（14行）</summary>

```text
  async save(snapshot: DeviceSnapshot): Promise<void> {
    const validated = snapshotForSave(snapshot, this.maximumDevices)
    const directory = dirname(this.file)
    await mkdir(directory, { recursive: true, mode: 0o700 })
    try {
      const current = await lstat(this.file)
      if (!current.isFile() || current.isSymbolicLink()) throw new Error('device state target must remain a regular file')
    } catch (error) {
      if ((error as NodeJS.ErrnoException).code !== 'ENOENT') throw error
    }
    // Durable write: the temporary file is restricted and flushed before the rename publishes it, so an
    // unclean shutdown cannot leave a zero-filled state file behind. See `writePrivateStateDurably`.
    await writePrivateStateDurably(this.file, `${JSON.stringify(validated)}\n`, restrictPrivateFile)
  }
```

</details>

**依据 5 · 源码核查**：[src/durable-state.ts:61-90](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/durable-state.ts#L61-L90)

限制、刷新、替换和临时文件清理。

<details>
<summary>查看原文（30行）</summary>

```text
export async function writePrivateStateDurably(
  file: string,
  contents: string,
  restrict: (temporary: string) => Promise<void>,
): Promise<{ readonly directorySynced: boolean }> {
  const directory = dirname(file)
  const temporary = join(directory, `.${basename(file)}.${randomBytes(12).toString('hex')}.tmp`)
  try {
    await writeFile(temporary, contents, { encoding: 'utf8', flag: 'wx', mode: 0o600 })
    await restrict(temporary)
    // Flush the data before the rename publishes it. Without this the rename can land while the content
    // is still cached, which is exactly the zero-filled file this guards against.
    const handle = await open(temporary, 'r+')
    try {
      await handle.sync()
    } finally {
      await handle.close()
    }
    await rename(temporary, file)
    return { directorySynced: await syncDirectory(directory) }
  } catch (error) {
    try {
      await rm(temporary, { force: true })
    } catch (cleanupError) {
      throw new AggregateError(
        [error, cleanupError],
        `${basename(file)}: the write failed and its temporary file could not be removed`,
      )
    }
    throw error
```

</details>

#### 缺口

- 真实断线和上游在途任务、各操作系统持久性未测。
  **影响**：不能承诺撤销即撤回工作。
  **进一步探讨**：在授权合成会话撤销后，用电脑独立核上游任务与设备连接，保留原件。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 通知和远程组件报错为什么不能替代直接打开会话？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

通知请求排队仅说明插件形成候选给已启用的 Web Push 订户。发送端分别识别提供方接受、订阅失效或受限，工作队列只在自身捕获的订阅版本处理结果，重试有次数和时效限制。接收端能否显示仍与浏览器权限及系统状态有关，不能用通知取代原会话读回。远程连接组件不同：特定归档读取拒绝有明确分类，升级后读回活动 profile 安装版本，仍需重启；这些状态有助定位问题，不能据诊断要求调整安全软件、打开远程入口或证明当前环境的连通性。

#### 证据与依据

**依据 1 · 源码核查**：[src/mobile-push/service.ts:22-28](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/mobile-push/service.ts#L22-L28)

服务回执是通知排队数量和期限。

```text
  /**
   * Queue a notification for enabled web-push recipients.
   * @param input - Session, text, optional category and optional expiry.
   * @returns The number of newly queued recipient deliveries and the applied expiry.
   */
  async notify(input: PushCustomNotification): Promise<PushCustomNotificationResult> {
    return await this.send(input)
```

**依据 2 · 源码核查**：[src/mobile-push/sender.ts:102-111](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/mobile-push/sender.ts#L102-L111)

发送端识别接受、失效、暂停与限流。

<details>
<summary>查看原文（10行）</summary>

```text
function safeStatus(statusCode: number, retryAfter: number | undefined, ttlSeconds: number): PushSendResult {
  if (statusCode >= 200 && statusCode < 300) return { kind: 'accepted' }
  if (statusCode === 404 || statusCode === 410) return { kind: 'gone' }
  if (statusCode === 401 || statusCode === 403) return { kind: 'suspended' }
  if (statusCode === 429) {
    if (retryAfter !== undefined && retryAfter > ttlSeconds * 1000) return { kind: 'permanent' }
    return retryAfter === undefined ? { kind: 'retry' } : { kind: 'retry', retryAfterMs: retryAfter }
  }
  if (statusCode >= 500 && statusCode < 600) return { kind: 'retry' }
  return { kind: 'permanent' }
```

</details>

**依据 3 · 源码核查**：[src/mobile-push/delivery.ts:623-638](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/mobile-push/delivery.ts#L623-L638)

记队列回执及仅对应订阅版本收敛，重试受限。

<details>
<summary>查看原文（16行）</summary>

```text
        const receipt: PushReceipt = { sourceId: intent.source.sourceId, key: intent.key, recipientGeneration: intent.recipientGeneration, expiresAt: intent.source.expiresAt }
        const receipts = duplicate ? clean.receipts : [...rows, ...sameScope.slice(-(MAX_RECEIPTS_PER_SCOPE - 1)), receipt]
        return { ...clean, pending: clean.pending.filter(row => row.id !== intent.id), receipts }
      })
      return
    }
    if (result.kind === 'gone' || result.kind === 'suspended') {
      await this.#registry.settleRecipient(intent.key, intent.recipientGeneration, result.kind)
      await this.#removeIntent(intent)
      return
    }
    if (result.kind === 'permanent') { await this.#removeIntent(intent); return }
    if (result.kind !== 'retry') { await this.#removeIntent(intent); return }
    const attempt = intent.attempts + 1
    const remainingMs = intent.source.expiresAt - this.#now()
    if (attempt >= MAX_ATTEMPTS || remainingMs <= 0) { await this.#removeIntent(intent); return }
```

</details>

**依据 4 · 源码核查**：[src/frp-component.ts:232-235](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/frp-component.ts#L232-L235)

归档被拒和归档不可读分开报告。

```text
    const exitCode = String((error as NodeJS.ErrnoException).code)
    if (exitCode !== '1' && exitCode !== '2') throw error
    if (await archiveIsRefused(archive)) throw new Error('frp_archive_blocked', { cause: error })
    throw new Error('frp_archive_unreadable', { cause: error })
```

**依据 5 · 源码核查**：[src/release-update.ts:635-654](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/release-update.ts#L635-L654)

安装后回读目标版本，提示需要重启。

<details>
<summary>查看原文（20行）</summary>

```text
  private async updateOnce(): Promise<PluginUpdateResult> {
    const profileDirectory = this.profileDirectory
    if (profileDirectory === undefined) throw new Error('plugin_update_unsupported')
    const status = await this.status(true)
    if (!status.updateSupported) throw new Error('plugin_update_unsupported')
    if (!status.updateAvailable || status.latestVersion === undefined) throw new Error('plugin_update_unavailable')
    this.phase = 'installing'
    try {
      await this.runner(profileDirectory, status.latestVersion)
      this.phase = 'verifying'
      const installed = await this.installedVersionReader(profileDirectory)
      // Say what was expected and what is there: a bare code is exactly what made
      // this failure useless to the person who saw it.
      if (installed !== status.latestVersion) {
        throw new Error(
          `plugin_update_failed: the profile reports ${installed ?? 'no version'} after installing ${status.latestVersion}`,
        )
      }
      this.cache = undefined
      return Object.freeze({ installedVersion: installed, restartRequired: true })
```

</details>

#### 缺口

- 未测试 Android/PWA、第三方推送或远程路线。
  **影响**：不能确认实际到达率、代理和系统限制。
  **进一步探讨**：只观察局域网会话，通知与远程保持关闭。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 在可信网中试哪些动作，如何评估是否省去桌面往返？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

一份无敏感对话可用于对照电脑原页面与手机临时接续。先记录经授权设备与会话，再打开手机查看同一内容；退出后核对旧设备已不能进入，电脑检查原任务真实状态。分别计网络配置、授权与排障以及短时活动失败的重复操作。可以验证将设备撤销、网络连接关闭和上游任务三项状态并列为一个可读的时点记录，帮助用户在断连后不误发重复任务。若人工重复检查次数不减少，或需要跨网权限才能获得同样信息，维持原电脑流程。

#### 证据与依据

**依据 1 · 源码核查**：[src/access.ts:470-485](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/access.ts#L470-L485)

持久撤销和传输层事件可成为对照。

<details>
<summary>查看原文（16行）</summary>

```text
  async revokeDevice(deviceId: string): Promise<boolean> {
    this.requireInitialized()
    return this.exclusive(async () => {
      const next = this.devices.filter(device => device.id !== deviceId)
      if (next.length === this.devices.length) return false
      await this.store.save(this.snapshot(next))
      this.devices = next
      try {
        for (const [key, session] of this.sessions) {
          if (session.deviceId === deviceId) this.removeSession(key, 'revoked')
        }
      } finally {
        this.emitDevicesRemoved([deviceId], 'revoked')
      }
      return true
    })
```

</details>

**依据 2 · 源码核查**：[src/gateway.ts:1631-1651](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/gateway.ts#L1631-L1651)

要分别核撤销影响的局部传输。

<details>
<summary>查看原文（21行）</summary>

```text
    this.removeSessionListener = this.access.onSessionEnded((authorization, reason) => {
      for (const view of this.mobileDocumentViews.values()) {
        if (view.sessionKey === authorization.sessionKey) this.removeMobileDocumentView(view)
      }
      if (reason === 'revoked') {
        const cleanup = this.clientModulePreferences.removeDevice(authorization.deviceId)
          .catch(() => { process.emitWarning('Unable to remove revoked device client preferences', { code: 'DSH_MOBILE_PREFERENCE_CLEANUP_FAILED' }) })
        this.clientModuleRevocations.add(cleanup)
        void cleanup.finally(() => this.clientModuleRevocations.delete(cleanup))
        if (!this.pendingDeviceRevocations.has(authorization.deviceId)) {
          this.pendingDeviceRevocations.add(authorization.deviceId)
          this.broadcastDeviceRevoked(authorization.deviceId)
        }
        // Let the final SSE frame enter the socket before revocation closes
        // the session-owned stream and WebSockets.
        setImmediate(() => {
          this.abortSessionResources(authorization.sessionKey)
          this.pendingDeviceRevocations.delete(authorization.deviceId)
        })
      } else {
        this.abortSessionResources(authorization.sessionKey)
```

</details>

**依据 3 · 源码核查**：[src/mobile-push/service.ts:22-28](https://github.com/saya-ch/dsh-mobile/blob/39cecc3d60aa6c8b0aa43828a893398cbb493d63/src/mobile-push/service.ts#L22-L28)

通知不能成为合格主任务完成依据。

```text
  /**
   * Queue a notification for enabled web-push recipients.
   * @param input - Session, text, optional category and optional expiry.
   * @returns The number of newly queued recipient deliveries and the applied expiry.
   */
  async notify(input: PushCustomNotification): Promise<PushCustomNotificationResult> {
    return await this.send(input)
```

#### 缺口

- 未测配置成本、断连恢复和对照时间。
  **影响**：不能断言在所有环境值得采用。
  **进一步探讨**：在隔离可信局域网对照一次无敏感任务并记停止判据。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

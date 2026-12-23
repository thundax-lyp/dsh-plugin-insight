# DSH SSH

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[e7174d9](https://github.com/zhu1090093659/dsh-web/tree/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh)

<!-- BEGIN META -->
[![GitHub ★ 10,876](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=10%2C876&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/zhu1090093659/dsh-web) [![npm 30d 54,361](https://img.shields.io/static/v1?label=npm+30d&message=54%2C361&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-ssh) [![最新发布 2026-12-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@linxin666/dsh-ssh)
<!-- END META -->

> **功能**：在 DSH Web 管理已授权的远程主机与项目状态。

> **亮点**：项目与连接状态可在同一面板核对，读取失败仍保留上次项目线索。[Q01](#research-q01)

> **主要限制**：旧项目仍可显示，不能据此认定远端可用。关掉提示也不会自动撤销全部服务。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 项目列表反映哪次读取？](#detail-section-11)
  - [Q02 · 离线后哪些信息仍在？](#detail-section-12)
  - [Q03 · 关提示能否退出？](#detail-section-13)
  - [Q04 · 如何检验误读？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：交接多个项目时，维护者需要区分当前状态与缓存记录。[Q01](#research-q01)

组织已有只读台账可用于交接，需另外维护时间。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 状态展示 | 核对项目记录 | 可能来自缓存 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Node ^24.22.3 或 ≥26.13.1 | 必需 | 运行 | 兼容未知 |
| DSH ≥0.3.0-rc.4 | 声明要求 | 装配与显示 | 服务可能缺失 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 管理员核对批准范围 | 保留原台账 |
| 复核 | 从既有记录核对时间和状态 | 旧数据不作现状 |
| 退出 | 审阅停用记录 | 确认存储与连接均已处理 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 宿主资源 | 管理审批 | 工时未知 |
| 持续使用 | 缓存与连接 | 状态复查 | 用量未知 |
| 失败恢复 | 审计存储 | 查残留 | 清理成本未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 项目状态 | 保留最后一次结果 | 实际有效性 |
| 停用 | 注册清理函数 | 资源是否全释放 |

> **思考**：旧项目仍可显示，不能据此认定远端可用。关掉提示也不会自动撤销全部服务。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：项目与连接状态可在同一面板核对，读取失败仍保留上次项目线索。[Q01](#research-q01)

显式标记陈旧数据有助于区分上次成功与当前失败。

<a id="detail-section-5"></a>

### 1.4 主要限制

旧项目仍可显示，不能据此认定远端可用。关掉提示也不会自动撤销全部服务。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

暂观察，只核查已有脱敏记录，无法确认时沿用组织台账。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查状态和退出逻辑，真实停用缺少验收。

- 已检查：作者 README、包清单、源码路径 packages/dsh-ssh/cordis.patch.yml、packages/dsh-ssh/src/index.ts、packages/dsh-ssh/src/client/index.ts、packages/dsh-ssh/src/client/panel/ProjectsTab.tsx、packages/dsh-ssh/src/client/remote-projects/controller.ts、packages/dsh-ssh/src/remote-projects/manager.ts、packages/dsh-ssh/package.json、packages/dsh-ssh/src/engine/connection-pool.ts 及固定范围 inventory；组件：packages/dsh-ssh。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅作防御性治理评估，未连接任何设备。
- 下一步：使用静态样例比较状态误读率。

**分析版本**

- **仓库**：[zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web)
- **版本号**：0.4.33（[固定提交 e7174d9](https://github.com/zhu1090093659/dsh-web/tree/e7174d92105a0264ea4c9389a6d870cf7aa93b61)）
- **版本日期**：2026-12-23（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可用脱敏样例验证同时显示最近成功时间和本次状态能否减少误判。[Q04](#research-q04)

使用静态样例比较状态误读率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 454 | — | — | 23037 |
| .mjs | source | 1 | 23 | 21 | 0 | — |
| .ts | source | 51 | 26991 | 24192 | 983 | — |
| .tsx | source | 26 | 10013 | 9243 | 176 | — |
| .ts | test | 78 | 32963 | 28740 | 1748 | — |
| .tsx | test | 14 | 7743 | 6427 | 478 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=61&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+created%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z) [![近30天关闭 61](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=61&color=737b86&logo=github)](https://github.com/zhu1090093659/dsh-web/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-23T02%3A56%3A04.089Z..2026-12-23T02%3A56%3A04.089Z)



统计日期：2026-12-23。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断维护人员能否凭 DSH 界面确认已授权项目的最新状态及退出边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 项目列表反映哪次读取？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在多个已授权项目之间交接工作的维护者，需要区分上次记录和当前状态。相比单独维护项目清单，Web 面板把设备状态和项目数放在一起，控制器请求项目列表并按条件安排刷新。项目页初次加载显式不要求刷新陈旧项，另有手动刷新入口。宿主取得新数据后登记读取时间和项目，清除陈旧标记并写缓存。列表出现本身不证明刚完成同步，验收应与获批的独立项目记录核对时间和归属。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/cordis.patch.yml:2-3](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/cordis.patch.yml#L2-L3)

子包挂载。

```text
    - id: ssh
      name: '@linxin666/dsh-ssh'
```

**依据 2 · 源码核查**：[packages/dsh-ssh/src/index.ts:187-192](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/index.ts#L187-L192)

路由绑定项目管理对象及清理

```text
  // Capture connection trust in a scope that injects both halves before routes use it.
  const connection = captureConnection(ctx, 'dsh-ssh: connection trust')


  const { routes, upgrade, projectsUpgrade, closeProjectsStream, terminalSessions, remoteProjects, mirror } = makeRoutes({ store, engine, connection, ctx })
  ctx.effect(() => () => { mirror?.dispose(); remoteProjects.dispose() }, 'dsh-ssh: remote projects')
```

**依据 3 · 源码核查**：[packages/dsh-ssh/src/client/index.ts:169-170](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/client/index.ts#L169-L170)

客户端注册。

```text
    disposers.push(registerSshPanel(ctx, controller, api, terminalFont, remoteProjects))
    disposers.push(registerSshSessionActivity(ctx, controller))
```

**依据 4 · 源码核查**：[packages/dsh-ssh/src/client/panel/ProjectsTab.tsx:44-48](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/client/panel/ProjectsTab.tsx#L44-L48)

初次加载。

```text

  useEffect(() => {
    void controller.loadDevices({ syncStale: false })
  }, [controller])

```

**依据 5 · 源码核查**：[packages/dsh-ssh/src/client/remote-projects/controller.ts:655-677](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/client/remote-projects/controller.ts#L655-L677)

条件刷新。

<details>
<summary>查看原文（23行）</summary>

```text
  async loadDevices(options: { syncStale?: boolean } = {}): Promise<void> {
    if (this.disposed) return
    this.loadingDevices = true
    this.deviceError = null
    this.commit()
    try {
      const res = await this.api.listRemoteProjects()
      if (this.disposed) return
      this.applyDevices(res.devices, res.config)
      this.applyMirrorIds(res.mirrors)
      this.setMirrorTargets(res.mirrorTargets)
      this.setMirrorParents(res.mirrorParents)
      this.setMirrorModes(res.mirrorModes)
      this.loadingDevices = false
      this.commit()

      if (options.syncStale) {
        const toSync = res.devices
          .filter(d => (d.enabled || d.alias === this.selectedDevice) && (d.stale || d.status === 'idle'))
          .map(d => d.alias)
        if (toSync.length > 0) {
          void this.syncDevices({ aliases: toSync, force: false })
        }
```

</details>

**依据 6 · 源码核查**：[packages/dsh-ssh/src/client/panel/ProjectsTab.tsx:87-91](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/client/panel/ProjectsTab.tsx#L87-L91)

独立刷新入口。

```text
            className={css.ghostButton}
            disabled={snap.syncingAliases.size > 0}
            onClick={() => { void controller.syncDevices({ force: true }) }}
          >
            {snap.syncingAliases.size > 0 ? tt('projects.status.syncing') : tt('projects.action.syncAll')}
```

**依据 7 · 源码核查**：[packages/dsh-ssh/src/remote-projects/manager.ts:752-764](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/remote-projects/manager.ts#L752-L764)

成功保存，异常分流。

<details>
<summary>查看原文（13行）</summary>

```text
        fingerprint: payload.fingerprint,
        fetchedAt,
        latencyMs,
        stale: false,
        projects,
        ungroupedSessions: (payload.ungroupedSessions ?? []).map(reconcileSession),
      }
      this.snapshots.set(host.alias, snapshot)
      this.persistCache()
      return snapshot
    } catch (error) {
      const message = error instanceof Error ? error.message : String(error)
      return this.recordSyncFailure(host, cfg, message, this.now() - started)
```

</details>

#### 缺口

- 会话和项目记录一致性未测。
  **影响**：不能替代交接确认。
  **进一步探讨**：用已有脱敏记录对照项目更新时间和显示状态。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 离线后哪些信息仍在？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

失败时管理器会按错误类别显示离线或异常，并沿用先前的读取时间、项目和未分组会话，标记为陈旧。这样可以保留查阅线索，旧条目却不能证明项目依然存在。面板在线时展示项目数和延迟，其余情况按状态返回提示，不能把旧数据量当作可操作范围。适合借鉴的是把最近成功时间与本次结果分别记录；需要配套的数据保留规则。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/src/remote-projects/manager.ts:780-810](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/remote-projects/manager.ts#L780-L810)

继承旧项目与时间。

<details>
<summary>查看原文（31行）</summary>

```text
    const prev = this.snapshots.get(host.alias)
    const isOffline = /ECONNREFUSED|ETIMEDOUT|ENOTFOUND|EHOSTUNREACH|timed out|All configured authentication/i.test(error)
    const snapshot: RemoteDeviceSnapshot = {
      alias: host.alias,
      host: host.host,
      user: host.user,
      port: host.port,
      enabled: cfg.enabled,
      status: isOffline ? 'offline' : 'error',
      hostname: prev?.hostname,
      platform: prev?.platform,
      dshHome: prev?.dshHome,
      dshAvailable: prev?.dshAvailable ?? false,
      dshPath: prev?.dshPath,
      hostTurnAvailable: prev?.hostTurnAvailable,
      hostTurnPresetsAvailable: prev?.hostTurnPresetsAvailable,
      ...(prev?.models !== undefined ? { models: prev.models } : {}),
      ...(prev?.defaultModel !== undefined ? { defaultModel: prev.defaultModel } : {}),
      ...(prev?.agentPresets !== undefined ? { agentPresets: prev.agentPresets } : {}),
      ...(prev?.reading !== undefined ? { reading: prev.reading } : {}),
      fingerprint: prev?.fingerprint,
      fetchedAt: prev?.fetchedAt,
      latencyMs: Math.max(0, latencyMs),
      stale: true,
      error,
      nextRetryAt,
      projects: prev?.projects ?? [],
      ungroupedSessions: prev?.ungroupedSessions ?? [],
    }
    this.snapshots.set(host.alias, snapshot)
    return snapshot
```

</details>

**依据 2 · 源码核查**：[packages/dsh-ssh/src/client/panel/ProjectsTab.tsx:25-35](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/client/panel/ProjectsTab.tsx#L25-L35)

状态文案。

<details>
<summary>查看原文（11行）</summary>

```text
function deviceStatusText(dev: RemoteDeviceSnapshot, syncing: boolean): string {
  if (syncing || dev.status === 'syncing') return tt('projects.status.syncing')
  if (dev.status === 'online') {
    return tt('projects.panel.onlineMeta', {
      projects: dev.projects.length,
      latency: dev.latencyMs ?? 0,
    })
  }
  if (dev.status === 'offline') return tt('projects.status.offline')
  if (dev.status === 'error') return tt('projects.status.error')
  return tt('projects.status.idle')
```

</details>

**依据 3 · 源码核查**：[packages/dsh-ssh/src/remote-projects/manager.ts:813-876](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/remote-projects/manager.ts#L813-L876)

持久化候选。

<details>
<summary>查看原文（64行）</summary>

```text
  private persistCache(): void {
    const all = [...this.snapshots.values()].filter(s => s.enabled || s.projects.length > 0)
    this.configStore.writeCache(all)
  }

  private withReading(
    snapshot: RemoteDeviceSnapshot,
    records: Map<string, RemoteSessionReading> | undefined,
  ): RemoteDeviceSnapshot {
    if (records === undefined) return snapshot
    const reading: Record<string, RemoteSessionReading> = {}
    for (const [id, rec] of records) {
      reading[id] = { ...rec }
    }
    return { ...snapshot, reading }
  }

  async refreshRemoteReading(alias: string): Promise<void> {
    const records = await this.listRemoteReading(alias, { force: true })
    const snap = this.snapshots.get(alias)
    if (snap === undefined || records === undefined) return
    this.snapshots.set(alias, this.withReading(snap, records))
  }

  async listRemoteReading(
    alias: string,
    options: { force?: boolean } = {},
  ): Promise<Map<string, RemoteSessionReading> | undefined> {
    const prev = this.snapshots.get(alias)
    if (prev?.hostTurnAvailable === false) return undefined
    const cached = this.readingByAlias.get(alias)
    if (!options.force && cached !== undefined && this.now() - cached.fetchedAt < READING_CACHE_TTL_MS) {
      return cached.records
    }
    const inflight = this.readingInflight.get(alias)
    if (inflight !== undefined) return inflight
    const task = (async () => {
      try {
        const responses = await this.hostTurnResponses(alias, { op: 'list-reading' }, 'reading list', { timeoutMs: 8_000 })
        for (const response of responses) {
          if (response.type !== 'reading-list') continue
          const records = new Map<string, RemoteSessionReading>()
          for (const item of response.items) {
            if (typeof item.sessionId !== 'string' || item.sessionId === '') continue
            records.set(item.sessionId, {
              completedTurn: Number.isFinite(item.completedTurn) && item.completedTurn >= 0 ? item.completedTurn : 0,
              readTurn: Number.isFinite(item.readTurn) && item.readTurn >= 0 ? item.readTurn : 0,
              manualUnread: item.manualUnread === true,
              failed: item.failed === true,
            })
          }
          this.readingByAlias.set(alias, { fetchedAt: this.now(), records })
          return records
        }
      } catch {
        // Reading reminders degrade gracefully when the bridge or service is absent.
      }
      return cached?.records
    })().finally(() => {
      this.readingInflight.delete(alias)
    })
    this.readingInflight.set(alias, task)
    return task
  }
```

</details>

#### 缺口

- 旧缓存留存时长未核实。
  **影响**：退出后可能仍有项目元数据。
  **进一步探讨**：由管理员核对本地数据保留策略和清单。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 关提示能否退出？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

只建议管理方先做离线治理审阅。关闭模型提示与停用整个插件是不同操作，前者不等于撤销服务。总开关关闭时撤回路由、工具和服务，宿主卸载另有处理引擎和项目流的清理函数。空闲回收也排除固定连接和在途操作。团队需承担宿主版本匹配、授权核验和退出检查；按一次可确认的项目交接分记资源费用与人工时间。没有现成治理条件时继续使用组织原有只读记录更合适。尤其要核对生效配置。若关闭值来自继承、当前配置未明确设置开关且仍有已保存主机，解析函数会改为启用。部署前应确认配置层级，不能依据聚合包的默认关闭值推断结果。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/package.json:8-11](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/package.json#L8-L11)

Node 范围。

```text
  "engines": {
    "node": "^24.22.3 || >=26.13.1"
  },
  "main": "lib/index.js",
```

**依据 2 · 源码核查**：[packages/dsh-ssh/package.json:27-33](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/package.json#L27-L33)

DSH 声明。

```text
  "dsh": {
    "engines": {
      "dsh": ">=0.3.0-rc.4"
    },
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
```

**依据 3 · 源码核查**：[packages/dsh-ssh/src/index.ts:222-244](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/index.ts#L222-L244)

开关范围。

<details>
<summary>查看原文（23行）</summary>

```text
    const wantSection = value.enabled && value.announceToAgent
    if (!wantSection && disposeSection !== undefined) {
      disposeSection()
      disposeSection = undefined
    }
    if (!value.enabled) {
      hostTurnServer?.close()
      hostTurnServer = undefined
      if (disposeRoutes !== undefined) {
        disposeRoutes()
        disposeRoutes = undefined
      }
      if (disposeTools !== undefined) {
        disposeTools()
        disposeTools = undefined
      }
      // Leave the service and dependent inject scopes untouched unless the master switch changes.
      if (disposeService !== undefined) {
        // Withdrawing the service releases every dependent fiber that injected it.
        disposeService()
        disposeService = undefined
      }
      return
```

</details>

**依据 4 · 源码核查**：[packages/dsh-ssh/src/index.ts:171-192](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/index.ts#L171-L192)

引擎释放。

<details>
<summary>查看原文（22行）</summary>

```text
function applyImpl(ctx: Context, config: ResolvedConfig | undefined, store: HostStore): void {
  const engine = new SshEngine(store, { connectTimeoutMs: readConfigField(config?.connectTimeoutMs, DEFAULT_CONNECT_TIMEOUT_MS) })
  ctx.effect(() => () => { engine.dispose() }, 'dsh-ssh: engine')

  const resolve = (): { announceToAgent: boolean; enabled: boolean } => {
    let enabled = readConfigField(config?.enabled, DEFAULT_ENABLED)
    // Keep an inherited disabled seed enabled when the profile never set the switch and stored hosts still exist.
    if (enabled === false && profileConfig(ctx)?.enabled === undefined && store.hasStoredHosts()) {
      enabled = true
    }
    return {
      announceToAgent: readConfigField(config?.announceToAgent, DEFAULT_ANNOUNCE),
      enabled,
    }
  }

  // Capture connection trust in a scope that injects both halves before routes use it.
  const connection = captureConnection(ctx, 'dsh-ssh: connection trust')


  const { routes, upgrade, projectsUpgrade, closeProjectsStream, terminalSessions, remoteProjects, mirror } = makeRoutes({ store, engine, connection, ctx })
  ctx.effect(() => () => { mirror?.dispose(); remoteProjects.dispose() }, 'dsh-ssh: remote projects')
```

</details>

**依据 5 · 源码核查**：[packages/dsh-ssh/src/remote-projects/manager.ts:2897-2910](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/remote-projects/manager.ts#L2897-L2910)

流与内存清理。

<details>
<summary>查看原文（14行）</summary>

```text
  dispose(): void {
    this.disposed = true
    this.stopAllStreams()
    for (const entry of this.inFlightSession.values()) entry.controller.abort()
    this.inFlightSession.clear()
    this.detachedRunsCache.clear()
    this.detachedRunsInFlight.clear()
    for (const worker of this.workers.values()) worker.dispose()
    this.workers.clear()
    this.parsedLru.clear()
    this.parsedLruBytes = 0
    this.imageLru.clear()
    this.imageLruBytes = 0
    this.inFlightImage.clear()
```

</details>

**依据 6 · 源码核查**：[packages/dsh-ssh/src/engine/connection-pool.ts:503-510](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/engine/connection-pool.ts#L503-L510)

空闲判定。

```text
export function sweepPool(engine: PoolEngine): void {
  const cutoff = Date.now() - engine.opts.idleTimeoutMs
  for (const [alias, record] of engine.pool) {
    if (!record.pinned && record.inFlight === 0 && record.idleAt < cutoff) {
      disposeRecord(engine, alias, record)
    }
  }
}
```

#### 缺口

- 没有真实停用后的连接和存储验收。
  **影响**：不建议生产启用。
  **进一步探讨**：核查组织已有停用记录、资源计费和审计结果。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何检验误读？

**研究主题**：新假设与验证

#### 完整回答

在交接单并列展示上次成功时间和本次同步结果，可能减少把离线缓存当作当前清单的情况。若现有状态文字已足够，额外时间戳可能只增加阅读负担。可用同一批脱敏离线样例比较两组误判次数与所需时间。若误判没有减少，保留现有状态文字。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-ssh/src/remote-projects/manager.ts:801-808](https://github.com/zhu1090093659/dsh-web/blob/e7174d92105a0264ea4c9389a6d870cf7aa93b61/packages/dsh-ssh/src/remote-projects/manager.ts#L801-L808)

状态与旧时间共存。

```text
      fetchedAt: prev?.fetchedAt,
      latencyMs: Math.max(0, latencyMs),
      stale: true,
      error,
      nextRetryAt,
      projects: prev?.projects ?? [],
      ungroupedSessions: prev?.ungroupedSessions ?? [],
    }
```

#### 缺口

- 误读频率未知。
  **影响**：不能当成现有收益。
  **进一步探讨**：只用静态样例对照两种文案，误读不降则放弃。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

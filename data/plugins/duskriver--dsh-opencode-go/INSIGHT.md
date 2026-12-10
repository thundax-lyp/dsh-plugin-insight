# OpenCode Go

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[81606e5](https://github.com/Duskriver/dsh-opencode-go/tree/81606e5d9978241e94cfc64e2e1d45ca0e0295fc)

<!-- BEGIN META -->
[![GitHub ★ 419](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=419&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Duskriver/dsh-opencode-go) [![npm 30d 16,329](https://img.shields.io/static/v1?label=npm+30d&message=16%2C329&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-go) [![最新发布 2026-12-03](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-03&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-opencode-go)
<!-- END META -->

> **功能**：在 DSH 接入已授权的 OpenCode Go 与可选 Free，查看额度和官方用量。

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 使模型入口、额度视图和官方用量在宿主内可追查。

> **主要限制**：[Q02](#research-q02) 的会话身份依赖宿主语义，[Q03](#research-q03) 的数据仅覆盖官方网关，不能由面板确认支出实时性。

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
  - [Q01 · 双频道和原生控制台对用户改变什么？](#detail-section-11)
  - [Q02 · 新版如何区分本地子代理与普通会话？](#detail-section-12)
  - [Q03 · 原生用量是否换了结算数据源？](#detail-section-13)
  - [Q04 · 怎样验证升级后面板、请求和账务一致？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有服务访问权，想从 DSH 选择模型并按账号核对用量。

从上游入口调用或用现有通用适配器，再对照上游控制台。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 模型入口 | 按渠道选择模型 | 需正确配置与服务授权 |
| 用量 | 查看官方网关历史 | 非官方网关拒绝此查询 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 用途 | 缺失时 |
| --- | --- | --- |
| 匹配 DSH 和模型服务 | 装配 Go、Free 与控制台 | 入口能力因宿主不同 |
| 已有合法授权 | 实际请求和官方费用 | 上游拒绝或未知 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 配置 | 选明确获授权的 Go 模型 | 可确认 ID |
| 查账 | 对照请求与官方数据 | 区分无数据与零支出 |
| 退出 | 停用后检查原有模型 | 其他供应商仍可用 |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 初设 | 模型服务和配置 | 实际宿主差异 |
| 持续 | 真实模型使用与日志 | 账务延迟和人工核证 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 双渠道 | 各自宿主注册 | 实际目录与权限 |
| 用量 | 官方网关 CSV 和作用域 | 跨渠道费用未知 |

> **思考**：[Q02](#research-q02) 的会话身份依赖宿主语义，[Q03](#research-q03) 的数据仅覆盖官方网关，不能由面板确认支出实时性。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 和 [Q03](#research-q03) 使模型入口、额度视图和官方用量在宿主内可追查。

[Q02](#research-q02) 用宿主投影确认本地身份，[Q03](#research-q03) 将状态按作用域独立。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的会话身份依赖宿主语义，[Q03](#research-q03) 的数据仅覆盖官方网关，不能由面板确认支出实时性。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 继续在授权范围先验收一个普通模型，账务口径不明时使用上游回执。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

0.6.2 的实际路由、会话和新用量面板源码已定位；真实授权、端侧及账务未实测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/index.ts、src/client/SidebarQuota.tsx、CHANGELOG.md、src/subagent-routing.ts、src/analytics.ts、src/dsh-go-usage.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：与最后成功源码 9c241db57b8ef2d55bfd7506ee5e3fdee7f1f798 对照。未安装、登录、联系上游、访问账号或执行目标代码。
- 下一步：先用合成身份、用量数据和无账号界面，再用受控已授权配置核对。

**分析版本**

- **仓库**：[Duskriver/dsh-opencode-go](https://github.com/Duskriver/dsh-opencode-go)
- **版本号**：0.6.2（[固定提交 81606e5](https://github.com/Duskriver/dsh-opencode-go/tree/81606e5d9978241e94cfc64e2e1d45ca0e0295fc)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 提出将请求真实身份和账务收敛信息放入共同回执，记录误判率。

先用合成身份、用量数据和无账号界面，再用受控已授权配置核对。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 2087 | — | — | 44867 |
| .js | source | 10 | 60576 | 55680 | 4948 | — |
| .mjs | source | 8 | 782 | 604 | 142 | — |
| .ts | source | 40 | 15699 | 13145 | 1661 | — |
| .tsx | source | 18 | 6925 | 6039 | 643 | — |
| .tsx | test | 13 | 9576 | 8404 | 505 | — |
| .ts | test | 30 | 12244 | 11039 | 467 | — |
| .mjs | test | 1 | 11 | 10 | 1 | — |

</details>

**活跃度**

[![Issue 未关闭 6](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=6&color=737b86&logo=github)](https://github.com/Duskriver/dsh-opencode-go/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 37](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=37&color=737b86&logo=github)](https://github.com/Duskriver/dsh-opencode-go/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 41](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=41&color=737b86&logo=github)](https://github.com/Duskriver/dsh-opencode-go/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：对照 0.6.2 的双路由、原生用量面板和本地会话身份变化。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 双频道和原生控制台对用户改变什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

上次的 Go 与 Free 独立注册和撤销仍有明确源码。0.6.1 新增原生 Go 用量面板并增强原生控制台，作者记录了四页签、不同宿主组件可选降级和无账号空态。0.6.2 在 Web 停靠态将菜单传送到 document.body，关闭返回时避免滚动。入口、面板数据和上游模型可用性需分别验证。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:299-326](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/src/index.ts#L299-L326)

双路由注册与释放。

<details>
<summary>查看原文（28行）</summary>

```text
      const active = current().enabled && (source === 'free' ? current().freeEnabled : configured)
      if (active && !handle) {
        try {
          const next = ctx.llm.registerAdapter([id], source === 'go' ? adapter : freeAdapter)
          if (source === 'go') registration = next
          else freeRegistration = next
          ctx.logger.info(`llm-opencode-go: route "${id}" registered as ${source === 'go' ? DISPLAY_NAME : FREE_DISPLAY_NAME}`)
        } catch (error) { ctx.logger.error(`llm-opencode-go: not registering the "${id}" route (${String(error)})`) }
      } else if (!active && handle) {
        handle()
        if (source === 'go') registration = undefined
        else freeRegistration = undefined
      }
    }
  }
  /**
   * Register or withdraw only the Free route. It must not touch the Go route:
   * Go's presence waits for asynchronous credential checks and re-running the
   * whole route decision here would make pickers flap on every sync.
   */
  const syncFreeRoute = (): void => {
    const active = current().enabled && current().freeEnabled
    if (active && !freeRegistration) {
      try {
        freeRegistration = ctx.llm.registerAdapter([FREE_PROVIDER_ID], freeAdapter)
        ctx.logger.info(`llm-opencode-go: route "${FREE_PROVIDER_ID}" registered as ${FREE_DISPLAY_NAME}`)
      } catch (error) { ctx.logger.error(`llm-opencode-go: not registering the "${FREE_PROVIDER_ID}" route (${String(error)})`) }
    } else if (!active && freeRegistration) {
```

</details>

**依据 2 · 源码核查**：[src/client/SidebarQuota.tsx:359-376](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/src/client/SidebarQuota.tsx#L359-L376)

返回焦点和视口菜单。

<details>
<summary>查看原文（18行）</summary>

```text
  }}>
    <span className={css.sidebarAccountGroup} data-split={following ? undefined : ''}>
      <button type="button" className={`${css.sidebarBadge} ${css.sidebarAccountButton}`} ref={trigger}
        aria-label={`${t('sidebarChooseAccount')}: ${accountName}`} aria-expanded={open} aria-controls={open ? id : undefined}
        title={accountName} onClick={toggle}>
        <span className={css.sidebarBadgeText}>{accountName}</span>
        {following ? <span className={css.sidebarBadgeTag}>{t('accountSessionMain')}</span> : null}
        <ChevronDown />
      </button>
      {!following && onReturnToMain ? <button type="button" className={css.sidebarReturn}
        aria-label={t('sidebarReturnToMain')} title={t('sidebarReturnToMain')}
        onClick={() => { setOpen(false); onReturnToMain(); trigger.current?.focus({ preventScroll: true }) }}>
        <ReturnIcon />
      </button> : null}
    </span>
    {fixed && menuContent !== null && typeof document !== 'undefined'
      ? createPortal(menuContent, document.body)
      : menuContent}
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:6-26](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/CHANGELOG.md#L6-L26)

原生面板增强及桌面修复。

<details>
<summary>查看原文（21行）</summary>

```text
## [0.6.2] - 2026-12-08

### Fixed

- 修复停靠态侧栏额度看板打开账号切换器时，宿主侧栏被横向滚动、整栏内容左移的问题：账号菜单改为 portal 到视口并使用固定定位，聚焦搜索框或关闭菜单时不再滚动侧栏。
- 修复「设置 → OpenCode Go → 外观」在窄窗口下「自动（默认）」被压缩截断的问题：选项文案缩短为「自动」/「Auto」。

### Changed

- 重新生成 `lib/` 与 0.6.2 发布包。

## [0.6.1] - 2026-12-08

### Added

- 原生控制台接入 DSH Go v2 主题色消费：`card: 'tinted'` 摘要卡、`spans` 账号/套餐强调、`segmented` 渠道与统计控件、`metric.trend` 迷你趋势、`emptyState` 空态、`tag` 账号状态和 `accordion` 账号操作分组；缺少新组件时逐项回退，老 App 仍按 v1 摘要运行。
- 用量面板新增 2×2 `grid` KPI、Tokens / 请求 / 花费趋势线、`card: 'surface'` 趋势与排行分区；`go-usage` 支持无账号 `emptyState` 直达账号面板。
- 控制台 / 账号 / 用量面板的瞬时状态按 `sessionId` 与全局作用域隔离；切换会话、关闭最后一个订阅者不会互相串味。
- DSH Go 原生控制台扩展到 4 个页签：额度 / 账号 / 分配 / 模型。额度页支持预览任意账号的三档额度而不切号；账号页支持重命名、替换 Key、上移/下移、删除和按账号设置套餐；分配页支持「自动为子智能体分配」、默认号排除、参与账号多选与一键勾选；模型页增加 Go / Free 渠道筛选和倍率提示。
- 新增独立原生「Go 用量」面板：今日 / 7 天 / 30 天 / 90 天范围，请求、Tokens、缓存命中率与实际花费，每日趋势图、模型排行和 CSV 复制（超过 8000 字时提示改用网页版）。
- 新增原生入口：`composer.tools` 的「账号」「用量」，`session.actions` 的「Go 账号」「Go 用量」，以及 `chat.panel` / `plugin` / `session.tab` 面板位置。老 App 会忽略未知位置，胶囊、额度条和 `features` 面板继续可用。
```

</details>

#### 缺口

- 未实测 DSH Web 或原生桌面
  **影响**：窄窗行为与可用模型需实际确认
  **进一步探讨**：用官方授权账号与无账号模式对照界面。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版如何区分本地子代理与普通会话？

**研究主题**：依赖、兼容与流程、功能与机制、缺陷与关键质疑

#### 完整回答

宿主仍读取所选账号相关凭据及清理已移除会话。0.6.0 新加默认关闭的本地子代理分配；代码只记启动时有 subagent 来源的活会话，在请求边界核对父会话、宿主投影或旧版所有权。宿主有会话投影时会检查子会话自有事件，普通 fork 或无能力的宿主不应被识别为该路径。已有输出、正用量或取消时仍以避免重放为边界，此处只核查已有授权范围内的会话归属，服务配额由提供方决定。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:120-149](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/src/index.ts#L120-L149)

凭据读取及会话事件。

<details>
<summary>查看原文（30行）</summary>

```text
  const resolveApiKey = async (config: OpencodeGoConfig = current()): Promise<string | undefined> => {
    // Compare through accountRefOf so a stray empty string keeps the default
    // reference's semantics instead of matching nothing.
    const ref = accountRefOf(config)
    if (!accountsOf(config).some(account => account.apiKeyEnv === ref)) {
      throw new LlmError('OpenCode Go has no selected account', 'MISSING_CREDENTIAL')
    }
    const credentials = ctx.get('credentials')
    const hit = credentials !== undefined
      ? (await credentials.resolve(credentialRef(ref)))?.value
      // Without the seam the environment is the whole credential plane.
      : launchEnvironmentOf(ctx).get(ref)?.value
    if (hit !== undefined && hit.length > 0) return assertUsableApiKey(hit, name, ref)
    throw new LlmError(
      `llm-opencode-go: no credential; the profile resolves ${ref}, which is not set — store ${ref} through the`
      + ' credentials service or export it',
      'MISSING_CREDENTIAL',
    )
  }
  registerGoRemotes(ctx)
  const goAccountHealth = new GoAccountHealth()
  const accountManager = new GoAccountManager(current, ctx.logger, goAccountHealth)
  const subagents = routeSubagentSteps(ctx)
  ctx.on('api-session/removed', sessionId => accountManager.removeSession(String(sessionId)))
  ctx.plugin(GoAccountsService, { manager: accountManager })
  ctx.inject(['settings', 'credentials'], ready => {
    ready.effect(() => accountManager.connect(ready.settings, ready.credentials))
    // Fence edits made outside the manager so a stale fallback cannot settle after A -> C -> A.
    ready.on('settings/document-updated', ns => { if (ns === PROFILE_ENTRY_ID) accountManager.settingsChanged() })
  })
```

</details>

**依据 2 · 源码核查**：[src/subagent-routing.ts:104-149](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/src/subagent-routing.ts#L104-L149)

核对子代理身份和真实请求。

<details>
<summary>查看原文（46行）</summary>

```text
  const isLocal = (agent: Agent): boolean => {
    const { parentSession } = agent.session.header
    const agents = ctx.get('agents')
    if (!parentSession || parentSession === agent.id || typeof agents?.get !== 'function' || agents.get(agent.id) !== agent) return false
    const parent = agents.get(parentSession)
    if (!parent) return false

    // DSH 0.2.2 creates its descriptor during setup. An ordinary fork can
    // inherit it, so the projection must point to the child's own event. When
    // the host exposes the projection contract it is authoritative; only a
    // host without it falls back to the older ownership predicate.
    const projections = ctx.get('sessionProjections') as SubagentProjectionReader | undefined
    if (typeof projections?.snapshot === 'function') {
      try {
        const identity = projections.snapshot(agent.session, ['subagent']).values?.subagent
        const seq = identity?.seq
        return identity?.mode === 'continuable' && typeof seq === 'number' && Number.isSafeInteger(seq) && seq >= 0
          && typeof agent.session.isOwnSeq === 'function' && agent.session.isOwnSeq(seq as OwnSequence)
      } catch { return false }
    }
    if (typeof agents.isOwnedBy === 'function') {
      try { return agents.isOwnedBy(agent.id, parent) } catch { return false }
    }
    return false
  }

  ctx.on('agent/created', ({ agent, source, signal }) => {
    if (source === 'startup' && !signal?.aborted && agent?.id && agent.session?.header?.origin === 'subagent') {
      // Recheck at the request boundary so a projection that materializes
      // after publication can still participate.
      fresh.set(agent.id, agent)
    }
    return undefined
  })
  ctx.on('agent/disposed', ({ agent }) => {
    if (fresh.get(agent.id) === agent) fresh.delete(agent.id)
  })
  ctx.on('api-session/removed', sessionId => { fresh.delete(sessionId) })
  if (onGoStep) ctx.on('agent/request', async (step, next) => {
    const request = await next()
    // Titles and compaction call the LLM without this model-step hook. On
    // 0.2.1 an outer waterfall listener can still change the proposed route.
    // Register only the verified local-subagent model step; account selection
    // happens synchronously at dispatch, where the pool is read.
    if (request.provider === PROVIDER_ID && !step.signal.aborted
      && fresh.get(step.agent.id) === step.agent && isLocal(step.agent)) onGoStep(step)
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:55-69](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/CHANGELOG.md#L55-L69)

作者说明默认行为、旧分支和重放界限。

<details>
<summary>查看原文（15行）</summary>

```text
## [0.6.0] - 2026-12-08

### Added

- Web 账号设置增加默认关闭的「自动为子智能体分配账号」。新启动、尚未绑定的本地子智能体首次调用 Go 时按参与账号的列表顺序轮转。可逐条勾选参与账号并排除当前默认号。两项开关分别控制开工分配和失败回退（#140）。
- 引入 7 档整数语义字号 Token（`--go-fs-2xs` … `--go-fs-2xl`），全站 210 处字号统一消费 Token，清除所有小于 11px 与半像素档位。
- 控制台、概览、关于、用量页与历史弹窗的布局断点全面改为容器查询：窄分栏面板与 Host 限制为 380px 的弹窗现在会正确折行，不再横向溢出。
- 「用量」页沿用概览页的卡片语言；外观页的实景预览从单选网格中抽离为独立预览条，5 个样式卡改为自适应排布。

### Changed

- 自动分配的会话只在参与池内回退，普通和手动绑定会话仍可使用专用备用号。Go 在每次发送前检查当前凭据与冷却状态，授权账号全部冷却时由宿主退避。同一把 Key 按一份容量处理。
- 瞬时限流只临时借用备用号。额度或凭据失败时由成功接手的备用号成为会话主号，已有输出、正用量或取消的请求停止换号重放。
- 宿主通过 0.2.1-rc.5 的所有权或 0.2.2-rc.5 的会话身份投影识别本地新子智能体。普通 fork、外部委派、辅助调用和跨进程恢复沿用原路由。首版配置入口为 Web，DSH Go 原生控制台适配列入第二阶段。
- 控制台 Tab 统一为 2 字节奏（`用量` / `高级`），页面副标题精简为「官方网关控制台 / Official gateway console」，用量看板标题统一。
```

</details>

#### 缺口

- 未跑实际普通 fork、子代理和取消
  **影响**：不能据此断言分配总准确或请求只被处理一次
  **进一步探讨**：用合成会话身份做对照，并核取消时的上游请求数。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 原生用量是否换了结算数据源？

**研究主题**：工程质量与复用、功能与机制、效果与总成本

#### 完整回答

保留上次结论，数据来自官方网关使用历史，适配器拒绝非官方网关；账号、凭据或连接变化会清缓存并取消旧请求。CSV 金额仍以整数 cost_micro_cents 为准。新增原生面板按会话作用域分别缓存短期界面状态，同一作用域的最后订阅者离开清理；CSV 复制超过 8000 字时显示提示。增加现有数据的展示渠道，不能证明账单实时、覆盖其他渠道或费用降低。

#### 证据与依据

**依据 1 · 源码核查**：[src/analytics.ts:117-137](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/src/analytics.ts#L117-L137)

官方 CSV 按整数聚合。

<details>
<summary>查看原文（21行）</summary>

```text
    // Trailing gateway-only columns cannot be addressed by the official header;
    // align the row to the header instead of failing the export. A row shorter
    // than the header is still fatal: its required totals would silently shrink.
    const aligned = fields.length > header.length ? fields.slice(0, header.length) : fields
    if (aligned.length !== header.length) return invalidCsv()
    const get = (column: typeof CSV_COLUMNS[number]): string => aligned[columns[column]]
    const day = get('day'), provider = get('provider'), model = get('model')
    if (!validReleaseDate(day) || !provider.trim() || !model.trim() || provider.length > 1024 || model.length > 1024
      || /[\u0000-\u001f\u007f]/.test(provider + model)) return invalidCsv()
    const totals: BigTotals = {
      requests: exactInteger(get('requests')), inputTokens: exactInteger(get('input_tokens')),
      outputTokens: exactInteger(get('output_tokens')), cacheReadTokens: exactInteger(get('cache_read_tokens')),
      cacheWrite5mTokens: exactInteger(get('cache_write_5m_tokens')), cacheWrite1hTokens: exactInteger(get('cache_write_1h_tokens')),
      cacheWriteTokens: 0n, tokens: 0n, costMicroCents: exactInteger(get('cost_micro_cents')),
    }
    totals.cacheWriteTokens = totals.cacheWrite5mTokens + totals.cacheWrite1hTokens
    totals.tokens = totals.inputTokens + totals.outputTokens + totals.cacheReadTokens + totals.cacheWriteTokens
    // cost_usd is display-only precision: the billed amount is the exact
    // cost_micro_cents integer above. Its formatting varies by export, so never
    // reject an otherwise usable history over it.
    return { fields: aligned, day, provider, model, totals }
```

</details>

**依据 2 · 源码核查**：[src/analytics.ts:243-262](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/src/analytics.ts#L243-L262)

账号状态变动和非官方网关限制。

<details>
<summary>查看原文（20行）</summary>

```text
  private forget(identity: Identity): void {
    this.identities.delete(identity.accountRef)
    for (const [key, data] of this.cache) if (data.source === identity.source) this.cache.delete(key)
    for (const pending of this.active) if (pending.source === identity.source) pending.controller.abort(this.cancelled(pending.source))
    for (const [key, pending] of this.pending) if (pending.source === identity.source) this.pending.delete(key)
  }

  private network(): { baseURL: string; proxyURL: string } {
    let baseURL: string
    try {
      const url = new URL(this.options.baseURL())
      if (url.origin !== CONSOLE_ORIGIN || url.username || url.password || url.search || url.hash) throw new Error()
      baseURL = url.href
    } catch {
      throw this.failure('unsupported-gateway', 'Official usage history is only available with the official OpenCode gateway', false)
    }
    let proxyURL: string
    try { proxyURL = assertProxyURL(this.options.proxyURL?.()) }
    catch { throw this.failure('invalid-proxy', 'The OpenCode proxy address is invalid', false) }
    return { baseURL, proxyURL }
```

</details>

**依据 3 · 源码核查**：[src/dsh-go-usage.ts:470-502](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/src/dsh-go-usage.ts#L470-L502)

导出长度门槛、作用域和清理。

<details>
<summary>查看原文（33行）</summary>

```text
          result: async () => {
            try {
              const result = await analytics.exportCsv({ accountRef: selected.apiKeyEnv, range })
              return result.csv.length <= 8_000
                ? { copy: result.csv, toast: t.usageExported }
                : { toast: t.usageTooLarge }
            } catch (error: unknown) {
              return { toast: errorText(error, locale) }
            }
          },
        }
      },
    }

    const data = (scope: unknown, emit: (data: UsageData) => void, caps?: Caps): (() => void) => {
      const normalized: Scope = isScope(scope) ? scope : {}
      const locale = language(caps?.locale)
      const key = scopeKey(normalized)
      const first = ![...listeners].some(listener => scopeKey(listener.scope) === key)
      const listener: Listener = { scope: normalized, emit, locale }
      listeners.add(listener)
      if (first) states.set(key, freshState())
      const state = stateFor(normalized)
      try { emit(build(normalized, locale)) } catch { /* one failed snapshot must not break the subscription */ }
      const selected = selectedAccount(normalized)
      if (selected) void load(selected.apiKeyEnv, state.range)
      return () => {
        listeners.delete(listener)
        if (![...listeners].some(entry => scopeKey(entry.scope) === key)) states.delete(key)
      }
    }

    bridge.panel('go-usage', { view, data, actions })
```

</details>

#### 缺口

- 没有实测用户历史准确和账单延迟
  **影响**：不能据日汇总推断单次入账
  **进一步探讨**：用固定 CSV 和已有授权短时对账。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证升级后面板、请求和账务一致？

**研究主题**：采用判断、新假设与验证、效果与总成本

#### 完整回答

先用有权使用的一条 Go 配置，保留已知 ID、时间范围和账务来源。对照 Web 和原生面板的同一账号及无账号视图，再核普通会话与本地子代理是否归属预期，最后退出或禁用验证原有供应商仍有效。可验证假设是同一回执并列已解析身份、选中渠道、终止原因和账务确认日期能减少误判。对照合成取消、非支持网关、缺数据与支持范围，未降低查错时间则保留原生回执。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:139-149](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/src/index.ts#L139-L149)

会话、设置与账号生命周期。

<details>
<summary>查看原文（11行）</summary>

```text
  registerGoRemotes(ctx)
  const goAccountHealth = new GoAccountHealth()
  const accountManager = new GoAccountManager(current, ctx.logger, goAccountHealth)
  const subagents = routeSubagentSteps(ctx)
  ctx.on('api-session/removed', sessionId => accountManager.removeSession(String(sessionId)))
  ctx.plugin(GoAccountsService, { manager: accountManager })
  ctx.inject(['settings', 'credentials'], ready => {
    ready.effect(() => accountManager.connect(ready.settings, ready.credentials))
    // Fence edits made outside the manager so a stale fallback cannot settle after A -> C -> A.
    ready.on('settings/document-updated', ns => { if (ns === PROFILE_ENTRY_ID) accountManager.settingsChanged() })
  })
```

</details>

**依据 2 · 源码核查**：[src/dsh-go-usage.ts:484-502](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/src/dsh-go-usage.ts#L484-L502)

会话范围数据。

<details>
<summary>查看原文（19行）</summary>

```text
    const data = (scope: unknown, emit: (data: UsageData) => void, caps?: Caps): (() => void) => {
      const normalized: Scope = isScope(scope) ? scope : {}
      const locale = language(caps?.locale)
      const key = scopeKey(normalized)
      const first = ![...listeners].some(listener => scopeKey(listener.scope) === key)
      const listener: Listener = { scope: normalized, emit, locale }
      listeners.add(listener)
      if (first) states.set(key, freshState())
      const state = stateFor(normalized)
      try { emit(build(normalized, locale)) } catch { /* one failed snapshot must not break the subscription */ }
      const selected = selectedAccount(normalized)
      if (selected) void load(selected.apiKeyEnv, state.range)
      return () => {
        listeners.delete(listener)
        if (![...listeners].some(entry => scopeKey(entry.scope) === key)) states.delete(key)
      }
    }

    bridge.panel('go-usage', { view, data, actions })
```

</details>

**依据 3 · 源码核查**：[src/client/SidebarQuota.tsx:367-376](https://github.com/Duskriver/dsh-opencode-go/blob/81606e5d9978241e94cfc64e2e1d45ca0e0295fc/src/client/SidebarQuota.tsx#L367-L376)

退出预览及菜单。

<details>
<summary>查看原文（10行）</summary>

```text
      </button>
      {!following && onReturnToMain ? <button type="button" className={css.sidebarReturn}
        aria-label={t('sidebarReturnToMain')} title={t('sidebarReturnToMain')}
        onClick={() => { setOpen(false); onReturnToMain(); trigger.current?.focus({ preventScroll: true }) }}>
        <ReturnIcon />
      </button> : null}
    </span>
    {fixed && menuContent !== null && typeof document !== 'undefined'
      ? createPortal(menuContent, document.body)
      : menuContent}
```

</details>

#### 缺口

- 未实测独立账号、账务或跨客户端行为
  **影响**：实际退出和错误回执需运行校验
  **进一步探讨**：用固定样本和短请求检查来源、日期、退出状态。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

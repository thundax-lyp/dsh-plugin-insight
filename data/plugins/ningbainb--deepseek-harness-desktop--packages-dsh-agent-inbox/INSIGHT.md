# DSH Agent Inbox

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[3a0ff05](https://github.com/ningbainb/deepseek-harness-desktop/tree/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox)

<!-- BEGIN META -->
[![GitHub ★ 1,001](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=1%2C001&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/ningbainb/deepseek-harness-desktop)
<!-- END META -->

> **功能**：在社区桌面版集中查看跨会话审批和工作区 Git 变更，并返回原会话。

> **亮点**：收件箱把多个会话的待办集中起来，并在作答后等待宿主记录相同决定，便于区分已提交与已确认。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：桌面列表隐藏参数正文，待办消失也不能证明执行成功。工作区差异无法单独归到某条审批。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 普通 DSH 启用插件后就能看到所有审批吗？](#detail-section-11)
  - [Q02 · 点过批准后，为什么仍要核对原会话？](#detail-section-12)
  - [Q03 · 能用收件箱里的 Git 差异证明某次审批改了哪些文件吗？](#detail-section-13)
  - [Q04 · 什么时候适合只把收件箱用于分流？](#detail-section-14)
  - [Q05 · 明确区分已作答与已确认能减少误判吗？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同时跟进多个智能体时，用户可先在侧栏找出等待审批的会话，再返回原任务核对细节。

逐一回到原会话能保留完整语境，代价是需要先找出正在等待的会话。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 收件列表 | 定位多个会话请求 | 受可访问范围限制 |
| 审批确认 | 核对宿主日志 | 等待可能超时 |
| Git 预览 | 查看当前差异 | 大输出可能截断 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 桌面收件箱能力 | 桌面路由必需 | 挂载本地接口 | 仅工作台时无此路由 |
| 用户作用域及审批服务 | 必需 | 过滤会话并确认决定 | 无法核实请求 |
| 本机 Git | 变更视图需要 | 查询差异 | 标明不可用 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户确认桌面入口 | 保留原会话 |
| 加载 | 宿主注册待办 | 核对可访问范围 |
| 分流 | 用户按工具名进入原会话 | 核实完整参数 |
| 验收 | 回查宿主决定 | 超时先核实结果 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 安装资源费用未知 | 核实桌面服务 | 时间未测 |
| 持续使用 | 订阅和 Git 进程开销未测 | 逐项核对参数 | 收益依并发量 |
| 失败恢复 | 重新查询成本未知 | 查原会话和日志 | 耗时未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 待办定位 | 可按会话过滤 | 遗漏和误批率 |
| 差异查看 | 受限读取工作区 | 具体任务归因 |

> **思考**：桌面列表隐藏参数正文，待办消失也不能证明执行成功。工作区差异无法单独归到某条审批。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：收件箱把多个会话的待办集中起来，并在作答后等待宿主记录相同决定，便于区分已提交与已确认。[Q01](#research-q01) [Q02](#research-q02)

用请求对象与会话审计记录关联决定，避免把先收到的答复直接展示为宿主已确认。移植依赖对应的审批日志和用户作用域。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

桌面列表隐藏参数正文，待办消失也不能证明执行成功。工作区差异无法单独归到某条审批。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先把面板用于定位，回到原会话核对完整参数后再决定。回执超时或请求难以区分时继续使用原审批入口。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

确认路径和 Git 读取范围已核查，跨端交互及误判率未测。

- 已检查：作者 README、包清单、源码路径 packages/dsh-agent-inbox/README.zh.md、packages/dsh-agent-inbox/package.json、packages/dsh-agent-inbox/cordis.patch.yml、packages/dsh-agent-inbox/src/index.ts、packages/dsh-agent-inbox/src/client/Panel.tsx、packages/dsh-agent-inbox/src/host/approval-claims.ts、packages/dsh-agent-inbox/src/host/git.ts 及固定范围 inventory；组件：packages/dsh-agent-inbox。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查收件箱子包，未验证移动端、其他答复入口和真实 Git 工作区。
- 下一步：对照无副作用任务的待办变化、宿主审批日志和原会话结果，另验大仓库的截断反馈。

**分析版本**

- **仓库**：[ningbainb/deepseek-harness-desktop](https://github.com/ningbainb/deepseek-harness-desktop)
- **版本号**：0.1.0（[固定提交 3a0ff05](https://github.com/ningbainb/deepseek-harness-desktop/tree/3a0ff05ebaca254fcae6a4b908cef37036de8ee0)）
- **版本日期**：2026-12-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

保留未确认状态和原会话入口，检验回执迟到时是否减少误判与重复操作。[Q05](#research-q05)

对照无副作用任务的待办变化、宿主审批日志和原会话结果，另验大仓库的截断反馈。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 58 | — | — | 485 |
| .ts | source | 14 | 859 | 797 | 32 | — |
| .tsx | source | 3 | 947 | 884 | 20 | — |
| .ts | test | 4 | 502 | 479 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=10&color=737b86&logo=github)](https://github.com/ningbainb/deepseek-harness-desktop/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/ningbainb/deepseek-harness-desktop/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/ningbainb/deepseek-harness-desktop/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：能否依据跨会话收件箱作出可核对的审批决定？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 普通 DSH 启用插件后就能看到所有审批吗？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

同时等待多个智能体结果的人需要知道哪个会话在等待人工决定，随后回到原任务核实操作对象。逐个查看会话能保留上下文，但检查多个等待状态需要反复切换。插件提供侧栏入口和打开原会话的动作，特定桌面页面另加任务动态入口。宿主必须提供审批、会话、工作区、用户作用域和 Web 服务。两个桌面能力标志都不成立时直接返回，只有工作台能力也不注册本地收件箱 HTTP 路由。

即使有入口，请求不在当前会话列表、待办数量已到 500 或无法匹配审批记录时，也会交给其他处理者。列表按会话访问范围过滤。因此面板适合快速定位，不能把空列表当作全局无待办的证明。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-agent-inbox/README.zh.md:5-15](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/README.zh.md#L5-L15)

作者描述社区桌面版用途

<details>
<summary>查看原文（11行）</summary>

```text
## 能力

集中查看跨会话审批和工作区 Git 变更。

## 安装

在 DeepSeek Harness 社区桌面版中打开此内置功能。

## 配置

通过侧边栏入口查看请求和变更。在插件设置中调整提醒偏好。
```

</details>

**依据 2 · 源码核查**：[packages/dsh-agent-inbox/package.json:21-32](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/package.json#L21-L32)

声明客户端和补丁

<details>
<summary>查看原文（12行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-settings",
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-workspace",
        "@deepseek-ai/dsh-api-session-controller",
        "@deepseek-ai/dsh-client-ui-sidebar"
```

</details>

**依据 3 · 源码核查**：[packages/dsh-agent-inbox/cordis.patch.yml:1-3](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/cordis.patch.yml#L1-L3)

挂载子包

```text
- insert:
    - id: agent-inbox
      name: '@ningbainb/dsh-agent-inbox'
```

**依据 4 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:20-21](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L20-L21)

服务依赖

```text
export const inject = ['approval', 'sessions', 'workspaceRegistry', 'userScope', 'webServer']
const route = '/api/dsh-agent-inbox'
```

**依据 5 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:31-34](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L31-L34)

两个能力开关

```text
export function apply(ctx: Context) {
  const desktopRoutes = ctx.get('desktopAgentInbox') === true
  if (!desktopRoutes && ctx.get('desktopWorkbench') !== true) return
  const getEnvironment = () => (ctx.get('desktopPrivacyShield') as { childEnvironment(): NodeJS.ProcessEnv } | undefined)?.childEnvironment()
```

**依据 6 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:77-81](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L77-L81)

提供工作台服务

```text
  ctx.provide('agentWorkbench', { ...activity.service, approvals: claims.service })
  ctx.on('session/event', claims.journal)
  ctx.on('session/event', activity.observe)
  ctx.on('session/created', activity.restore)
  ctx.on('workbench/task-changed', activity.changed)
```

**依据 7 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:91-97](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L91-L97)

请求进入条件

```text
  ctx.on('approval/request', async (request, next) => {
    const session = request.agent.session
    if (!ctx.sessions.list().includes(session) || pending.size >= 500 || !claims.service.canReview(request)) return next()
    // The public waterfall carries the agent and call ID but no audit ID.
    // Give each answerer invocation its own identity, including concurrent asks for one call.
    const id = randomUUID()
    const item: ApprovalItem = { id, sessionId: session.id, toolName: request.toolName, waitingSince: Date.now() }
```

**依据 8 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:141-143](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L141-L143)

桌面路由开关

```text
  if (!desktopRoutes) return
  let gitBusy = false
  const handler: WebRoute['handler'] = async (request, response, peer) => {
```

**依据 9 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:173-180](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L173-L180)

按会话过滤

```text
      } else if (url.pathname === route + '/pending-changes' && request.method === 'GET') {
        const visible = () => {
          const items = Array.from(pending.values(), entry => entry.item).filter(item => allowedSession(item.sessionId))
          const cursor = createHash('sha256').update(JSON.stringify(items.map(item => item.id))).digest('base64url')
          return { items, cursor }
        }
        const initial = visible()
        if (initial.cursor !== url.searchParams.get('cursor')) { send(200, initial); return }
```

**依据 10 · 源码核查**：[packages/dsh-agent-inbox/src/client/Panel.tsx:600-614](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/client/Panel.tsx#L600-L614)

桌面入口和原会话跳转

<details>
<summary>查看原文（15行）</summary>

```text
export function apply(ctx: Context) {
  ctx.effect(() => ctx.locale.register('agent-inbox', { zh, en }))
  if (typeof window !== 'undefined' && window.location.protocol === 'dsh-runtime:' && window.location.hostname === 'app') {
    ctx.slots.inject('conversation.session.header.actions', () => ctx.slots.register({
      name: 'conversation.session.header.actions', id: 'agent-workbench-activity', locale: 'agent-inbox',
    }, ({ t }: Locale) => <button type="button" className={css.activityEntry} data-workbench-activity
      title={t('activity')} aria-label={t('activity')} onClick={() => window.dispatchEvent(new Event('dsh:workbench:open'))}><InboxIcon size={16} /></button>))
  }
  ctx.slots.inject('sidebar.footer.action', () => ctx.slots.register({
    name: 'sidebar.footer.action', id: 'agent-inbox', locale: 'agent-inbox',
    inject: () => ({
      openSession: (id: string) => { void ctx.uiWorkspace.openSession(id as SessionId) },
      sessionTitle: (id: string) => (ctx.sessions as unknown as ISessions).list.getSnapshot().byId[id as SessionId]?.title ?? id,
    }),
  }, Inbox))
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 点过批准后，为什么仍要核对原会话？

**研究主题**：贡献与相对优势、功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

桌面面板展示会话、工具名及可取得的参数数量，完整内容被隐藏。桌面路由核对本地用户和请求条件后，提交一次允许或拒绝，不强制要求参数详情。工作台服务的设备流程则先取得完整参数及设备关联的五分钟复核标识，再提交同一标识。参数从最近 500 个事件中查找，缺少匹配调用时不能依赖这一路复核。不能将这两套条件互换，也未验证具体手机客户端是否接通。

审计匹配使用会话中的工具名、调用标识与原因，多项同时匹配时放弃。首次决定会通知监听者并移除待办，但确认环节还要比对宿主记录的实际结果。最长等三秒后无匹配回执会返回未确认，桌面接口可能给出 409。并发时这能区分先作答和已获确认，但待办消失不证明执行成功，冲突也不能直接当作拒绝。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-agent-inbox/src/client/Panel.tsx:526-546](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/client/Panel.tsx#L526-L546)

遮蔽内容、返回原会话和提交

<details>
<summary>查看原文（21行）</summary>

```text
              <div className={css.approvalHeading}>
                <h3 id={headingId}>{session && session !== item.sessionId ? session : t('untitledSession')}</h3>
                {selected && <span className={css.selectedRequest}>{t('selectedRequest')}</span>}
                <WaitLabel t={t} waitingSince={item.waitingSince} />
              </div>
              <div className={css.approvalMeta}>
                <code id={headingId + '-tool'} className={css.toolPill}>{item.toolName}</code>
                <span className={css.previewNote}>
                  {t('redacted')}{item.argumentCount === undefined ? '' : ` · ${item.argumentCount} ${t('argsSuffix')}`}
                </span>
              </div>
              <div className={css.decision}>
                <button type="button" className={css.ghostBtn} onClick={() => showSession(item.sessionId)}>{t('session')}</button>
                <div className={css.actions}>
                  {(['rejected', 'allowed-once'] as const).map(value => <button type="button" key={value}
                    aria-describedby={headingId + ' ' + headingId + '-tool'}
                    className={value === 'rejected' ? css.danger : css.primary} disabled={busy || refreshing} onClick={() => void run(async () => {
                      await request('decision', { id: item.id, value })
                      pendingCursor.current = undefined
                      approvalRevision.current++
                      setItems(current => current.filter(row => row.id !== item.id))
```

</details>

**依据 2 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:148-157](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L148-L157)

桌面访问条件

<details>
<summary>查看原文（10行）</summary>

```text
    const scope = ctx.userScope.desktopScope()
    const current = ctx.userScope.currentScope()
    const address = request.socket?.remoteAddress
    if (!scope || current?.source !== 'desktop' || current.principalId !== scope.principalId
      || (address !== undefined && !['127.0.0.1', '::1', '::ffff:127.0.0.1'].includes(address))
      || peer?.principal.kind !== 'owner' || request.headers['x-dsh-agent-inbox'] !== '1'
      || request.headers['sec-fetch-site'] === 'cross-site') {
      send(403, { error: 'forbidden' })
      return
    }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:53-75](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L53-L75)

两种详情条件与设备复核

<details>
<summary>查看原文（23行）</summary>

```text
  const settle = (id: string, decision: 'rejected' | 'allowed-once', requireDetails: boolean) => {
    const entry = lookup(id)
    if (!entry || (requireDetails && entry.args === undefined)) return false
    if (!claims.service.claim(entry.request, decision)) return false
    return claims.service.confirm(entry.request, decision)
  }
  const activity = createActivity({
    board: () => ctx.get('workbenchBoard') as BoardActivitySource | undefined,
    pending: () => Array.from(pending.values(), entry => entry.item),
    access,
    detail(id) {
      const entry = lookup(id)
      const device = ctx.userScope.currentScope()?.deviceId
      if (entry?.args === undefined || !device) return
      const reviewId = randomUUID()
      entry.reviews.set(device, { token: reviewId, expires: Date.now() + 300000 })
      return { sessionId: entry.item.sessionId, toolName: entry.item.toolName, arguments: entry.args, reviewId }
    },
    decide(id, decision, reviewId) {
      const device = ctx.userScope.currentScope()?.deviceId
      const review = device && lookup(id)?.reviews.get(device)
      return !!review && review.expires > Date.now() && review.token === reviewId && settle(id, decision, true)
    },
```

</details>

**依据 4 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:99-109](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L99-L109)

回查参数范围

<details>
<summary>查看原文（11行）</summary>

```text
    if (request.callId !== undefined) {
      const start = Math.max(0, session.seq - 500)
      for (let seq = session.seq - 1; seq >= start; seq--) {
        const candidate = session.eventAt(seq as SessionSeq)
        if (candidate?.type === 'tool/call' && candidate.data.callId === request.callId) {
          item.argumentCount = argumentCount(candidate.data.arguments)
          if (candidate.data.name === request.toolName && item.argumentCount !== undefined) args = candidate.data.arguments
          break
        }
      }
    }
```

</details>

**依据 5 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:197-208](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L197-L208)

桌面决定与返回

<details>
<summary>查看原文（12行）</summary>

```text
      } else if (url.pathname === route + '/decision' && request.method === 'POST') {
        const id = request.headers['x-dsh-approval-id']
        const decision = request.headers['x-dsh-approval-decision']
        if (typeof id !== 'string' || (decision !== 'allowed-once' && decision !== 'rejected')) {
          send(400, { error: 'invalid-decision' })
          return
        }
        if (!await settle(id, decision, false)) {
          send(409, { error: 'approval-unavailable' })
          return
        }
        send(200, { accepted: true })
```

</details>

**依据 6 · 源码核查**：[packages/dsh-agent-inbox/src/host/approval-claims.ts:44-57](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/host/approval-claims.ts#L44-L57)

匹配不唯一时放弃

<details>
<summary>查看原文（14行）</summary>

```text
  function resolve(request: object): Claim | undefined {
    const req = request as Partial<ApprovalRequestEvent>
    const session = req.agent?.session
    if (!session || typeof req.toolName !== 'string') return
    const matches = Array.from(journals.get(session)?.values() ?? []).filter(({ facts }) =>
      facts.toolName === req.toolName && facts.callId === req.callId && facts.reason === req.reason)
    if (matches.length > 1) return
    const audit = matches[0]
    const previous = claims.get(request)
    if (previous && (!audit || previous.audit === audit)) return previous
    if (audit?.claim) return
    const claim: Claim = { listeners: new Set(), ...(audit && { audit }) }
    claims.set(request, claim)
    if (audit) audit.claim = claim
```

</details>

**依据 7 · 源码核查**：[packages/dsh-agent-inbox/src/host/approval-claims.ts:19-41](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/host/approval-claims.ts#L19-L41)

首次作答与宿主日志

<details>
<summary>查看原文（23行）</summary>

```text
  function complete(claim: Claim, outcome: ApprovalOutcome) {
    if (claim.decision !== undefined) return false
    claim.decision = outcome
    for (const listener of claim.listeners) {
      try { listener(outcome) } catch { /* Other registered surfaces must still close. */ }
    }
    claim.listeners.clear()
    return true
  }
  function journal(session: Session, event: SessionEvent) {
    if (event.type === 'approval/asked') {
      let asks = journals.get(session)
      if (!asks) { asks = new Map(); journals.set(session, asks) }
      asks.set(event.data.id, { facts: event.data })
    } else if (event.type === 'approval/decided') {
      const asks = journals.get(session)
      const ask = asks?.get(event.data.id)
      asks?.delete(event.data.id)
      if (ask) {
        ask.outcome = event.data.outcome
        if (ask.claim) complete(ask.claim, event.data.outcome)
        for (const receipt of ask.receipts ?? []) receipt(event.data.outcome)
      }
```

</details>

**依据 8 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:110-117](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L110-L117)

决定通知移除待办

```text
    let answer!: (decision: ApprovalOutcome) => void
    const decision = new Promise<ApprovalOutcome>(resolve => { answer = resolve })
    const finish = claims.completion(request)
    pending.set(id, { item, request, finish, args, reviews: new Map() })
    const stop = claims.service.observe(request, outcome => {
      if (pending.delete(id)) pendingChanged(item.sessionId)
      answer(outcome)
    })
```

**依据 9 · 源码核查**：[packages/dsh-agent-inbox/src/host/approval-claims.ts:61-80](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/host/approval-claims.ts#L61-L80)

核对实际决定并限制等待

<details>
<summary>查看原文（20行）</summary>

```text
    canReview: (request: object) => !!resolve(request)?.audit,
    claim(request: object, decision: 'allowed-once' | 'rejected') {
      const entry = resolve(request)
      return !!entry?.audit && !(request as ApprovalRequestEvent).signal?.aborted && complete(entry, decision)
    },
    async confirm(request: object, decision: 'allowed-once' | 'rejected') {
      const entry = claims.get(request)
      const audit = entry?.audit
      if (!audit || entry.decision !== decision) return false
      if (audit.outcome !== undefined) return audit.outcome === decision
      const receipts = audit.receipts ??= new Set()
      return new Promise<boolean>(resolve => {
        const done = (outcome?: ApprovalOutcome) => {
          clearTimeout(timer)
          receipts.delete(done)
          resolve(outcome === decision)
        }
        const timer = setTimeout(done, 3000).unref()
        receipts.add(done)
      })
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 能用收件箱里的 Git 差异证明某次审批改了哪些文件吗？

**研究主题**：缺陷与关键质疑、功能与机制、工程质量与复用

#### 完整回答

变更路径按可访问工作区枚举，每次最多二十个，预览按工作区和文件路径请求。结果来自当前 Git 状态，没有以审批标识划分修改。多个会话共用同一目录时，未提交的人工操作也可能出现。文件清单只返回前 500 项，其中未跟踪文件还只为前 100 项尝试统计行数。

另一个 Git 查询仍忙时接口可以拒绝新请求。外部命令有时间和缓冲限制，工作区读取失败可返回空文件列表并标为不可用，预览超限也可能只返回截断标记。要追查具体任务，应保留操作前基线，对照原会话及完整差异。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:209-231](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L209-L231)

工作区过滤、忙碌和分页

<details>
<summary>查看原文（23行）</summary>

```text
      } else if (request.method === 'GET' && [route + '/changes', route + '/diff'].includes(url.pathname)) {
        if (gitBusy) { send(429, { error: 'git-busy' }); return }
        gitBusy = true
        try {
          const workspaces = ctx.workspaceRegistry.list().filter(workspace => {
            const workspaceId = asWorkspaceId(workspace.id)
            return workspaceId !== undefined && ctx.userScope.canAccess(scope, { kind: 'workspace', workspaceId }).allowed
          })
          if (url.pathname.endsWith('/diff')) {
            const workspace = workspaces.find(item => item.id === url.searchParams.get('workspaceId'))
            const result = workspace && await preview(workspace.path, url.searchParams.get('path') ?? '', getEnvironment())
            send(result ? 200 : 404, result ?? { error: 'diff-unavailable' })
            return
          }
          const offset = Number(url.searchParams.get('offset') ?? 0)
          if (!Number.isSafeInteger(offset) || offset < 0) { send(400, { error: 'invalid-offset' }); return }
          const result: WorkspaceChanges[] = []
          for (const { id, title, path } of workspaces.slice(offset, offset + 20)) {
            const state = await changes(path, getEnvironment()).catch(() => ({ files: [], unavailable: true }))
            result.push({ id, title, ...state })
          }
          send(200, { workspaces: result, nextOffset: offset + 20 < workspaces.length ? offset + 20 : undefined })
        } finally { gitBusy = false }
```

</details>

**依据 2 · 源码核查**：[packages/dsh-agent-inbox/src/host/git.ts:9-18](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/host/git.ts#L9-L18)

命令限制

<details>
<summary>查看原文（10行）</summary>

```text
async function git(cwd: string, parent: NodeJS.ProcessEnv, args: string[], allowDifferent = false, config: string[] = []): Promise<string> {
  const env = Object.fromEntries(Object.entries(parent).filter(([key]) => !key.toUpperCase().startsWith('GIT_')))
  return new Promise((resolve, reject) => {
    execFile('git', ['--no-pager', '--literal-pathspecs', '-c', 'core.fsmonitor=false', ...config, ...args], {
      cwd, env: { ...env, GIT_OPTIONAL_LOCKS: '0', GIT_TERMINAL_PROMPT: '0' },
      windowsHide: true, shell: false, maxBuffer: limit, timeout: 8000,
    }, (error, stdout) => {
      if (!error || (allowDifferent && error.code === 1)) resolve(stdout)
      else reject(error)
    })
```

</details>

**依据 3 · 源码核查**：[packages/dsh-agent-inbox/src/host/git.ts:59-70](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/host/git.ts#L59-L70)

工作区状态和截断

<details>
<summary>查看原文（12行）</summary>

```text
  const [config, rawPrefix] = await Promise.all([filterOverrides(cwd, parent), git(cwd, parent, ['rev-parse', '--show-prefix'])])
  const prefix = rawPrefix.replace(/\r?\n$/, '')
  const status = await git(cwd, parent, ['status', '--porcelain=v1', '-z', '--no-renames', '--untracked-files=all', '--ignore-submodules=all', '--', path], false, config)
  const files = parseStatus(status).filter(file => file.path.startsWith(prefix))
    .map(file => ({ ...file, path: file.path.slice(prefix.length) }))
  return { files, config }
}

export async function changes(cwd: string, parent = safeChildEnvironment()): Promise<{ files: Change[]; truncated: boolean }> {
  const { files, config } = await workspaceStatus(cwd, '.', parent)
  const counts = new Map<string, { added?: number; removed?: number }>()
  let truncated = files.length > 500
```

</details>

**依据 4 · 源码核查**：[packages/dsh-agent-inbox/src/host/git.ts:84-90](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/host/git.ts#L84-L90)

可见范围与未跟踪文件统计

```text
  const visible = files.slice(0, 500)
  const untracked = visible.filter(file => file.status === '??')
  for (const file of untracked.slice(0, 100)) {
    const added = await untrackedLineCount(cwd, file.path).catch(() => undefined)
    if (added !== undefined) counts.set(file.path, { added, removed: 0 })
  }
  return { files: visible.map(file => ({ ...file, ...counts.get(file.path) })), truncated }
```

**依据 5 · 源码核查**：[packages/dsh-agent-inbox/src/host/git.ts:106-116](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/host/git.ts#L106-L116)

差异基准与超限分支

<details>
<summary>查看原文（11行）</summary>

```text
    if (file.status === '??') {
      const empty = process.platform === 'win32' ? 'NUL' : '/dev/null'
      return { text: await git(cwd, parent, ['diff', ...diffOptions, '--no-index', '--', empty, absolute], true, config), truncated: false }
    }
    const diff = (view: string[]) => git(cwd, parent, ['diff', ...diffOptions, '--relative', ...view, '--', path], false, config)
    const hasHead = await git(cwd, parent, ['rev-parse', '--verify', 'HEAD']).then(() => true, () => false)
    const text = hasHead ? await diff(['HEAD']) : (await Promise.all([diff(['--cached']), diff([])])).join('')
    return { text: text.slice(0, limit), truncated: text.length > limit }
  } catch (error) {
    if ((error as NodeJS.ErrnoException).code === 'ERR_CHILD_PROCESS_STDIO_MAXBUFFER') return { text: '', truncated: true }
    throw error
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候适合只把收件箱用于分流？

**研究主题**：采用判断、效果与总成本

#### 完整回答

多会话桌面用户可先用无副作用的测试请求确认侧栏与原会话一一对应。日常先按等待时间和工具名找出需关注的会话，涉及文件修改或外部动作时回到原处查完整参数。即使能在面板直接操作，也不建议仅凭参数个数作决定。首次需核对桌面安装与作用域，持续会有等待订阅及本机 Git 读取成本。退出插件会清理待办和监听，不能替代查询已经提交的决定。若经常遇到同名请求或缺失回执，沿用原流程。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:133-139](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L133-L139)

退出时清理

```text
  ctx.effect(() => () => {
    for (const { finish } of pending.values()) finish('unavailable')
    pending.clear()
    activity.dispose()
    for (const listener of pendingListeners) listener(undefined)
    pendingListeners.clear()
  })
```

**依据 2 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:179-193](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L179-L193)

订阅数量和等待

<details>
<summary>查看原文（15行）</summary>

```text
        const initial = visible()
        if (initial.cursor !== url.searchParams.get('cursor')) { send(200, initial); return }
        if (pendingListeners.size >= 32) { send(429, { error: 'too-many-subscribers' }); return }
        let finish!: () => void
        const updated = new Promise<void>(resolve => { finish = resolve })
        const onPending = (id: string | undefined) => { if (id === undefined || allowedSession(id)) finish() }
        pendingListeners.add(onPending)
        response.once('close', finish)
        const timer = setTimeout(finish, 25000).unref()
        try {
          await updated
          if (!response.destroyed) {
            const next = visible()
            send(200, next.cursor === initial.cursor ? null : next)
          }
```

</details>

**依据 3 · 源码核查**：[packages/dsh-agent-inbox/src/client/Panel.tsx:537-545](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/client/Panel.tsx#L537-L545)

可选跳转或提交

```text
              <div className={css.decision}>
                <button type="button" className={css.ghostBtn} onClick={() => showSession(item.sessionId)}>{t('session')}</button>
                <div className={css.actions}>
                  {(['rejected', 'allowed-once'] as const).map(value => <button type="button" key={value}
                    aria-describedby={headingId + ' ' + headingId + '-tool'}
                    className={value === 'rejected' ? css.danger : css.primary} disabled={busy || refreshing} onClick={() => void run(async () => {
                      await request('decision', { id: item.id, value })
                      pendingCursor.current = undefined
                      approvalRevision.current++
```

#### 缺口

- 实际节省的切换时间与 Git 负担未知
  **影响**：不支持全量替换原有审批流程
  **进一步探讨**：记录同批任务定位、核对参数及回查决定的时间和错误数

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 明确区分已作答与已确认能减少误判吗？

**研究主题**：新假设与验证、贡献与相对优势

#### 完整回答

本地决定和宿主日志回执之间存在等待窗口。可试验在待办消失后保留一行未确认记录，附原会话入口，直到收到一致回执。若用户本就回到会话核对，提示可能只增加信息量。用正常、延迟和不同终端先作答三类模拟事件，比较现有界面与新提示下误判成功次数、重复操作和查证时长。若误判未降或查证明显变慢，放弃常驻记录。

#### 证据与依据

**依据 1 · 源码核查**：[packages/dsh-agent-inbox/src/index.ts:113-117](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/index.ts#L113-L117)

本地作答释放待办

```text
    pending.set(id, { item, request, finish, args, reviews: new Map() })
    const stop = claims.service.observe(request, outcome => {
      if (pending.delete(id)) pendingChanged(item.sessionId)
      answer(outcome)
    })
```

**依据 2 · 源码核查**：[packages/dsh-agent-inbox/src/host/approval-claims.ts:66-80](https://github.com/ningbainb/deepseek-harness-desktop/blob/3a0ff05ebaca254fcae6a4b908cef37036de8ee0/packages/dsh-agent-inbox/src/host/approval-claims.ts#L66-L80)

回执可能稍后到达

<details>
<summary>查看原文（15行）</summary>

```text
    async confirm(request: object, decision: 'allowed-once' | 'rejected') {
      const entry = claims.get(request)
      const audit = entry?.audit
      if (!audit || entry.decision !== decision) return false
      if (audit.outcome !== undefined) return audit.outcome === decision
      const receipts = audit.receipts ??= new Set()
      return new Promise<boolean>(resolve => {
        const done = (outcome?: ApprovalOutcome) => {
          clearTimeout(timer)
          receipts.delete(done)
          resolve(outcome === decision)
        }
        const timer = setTimeout(done, 3000).unref()
        receipts.add(done)
      })
```

</details>

#### 缺口

- 提示能否改善人工判断未知
  **影响**：不能宣称已减少误批
  **进一步探讨**：分开比较回执延迟与其他终端先作答的结果

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

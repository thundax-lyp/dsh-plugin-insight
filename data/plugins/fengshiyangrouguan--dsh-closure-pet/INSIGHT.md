# 可露希尔桌宠

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[6a8b77f](https://github.com/fengshiyangrouguan/dsh-closure-pet/tree/6a8b77ff4918c0fb8df500d87fe138cd02687f31)

<!-- BEGIN META -->
[![GitHub ★ 42](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=42&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/fengshiyangrouguan/dsh-closure-pet) [![最新发布 2026-12-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-closure-pet)
<!-- END META -->

> **功能**：为 DSH 提供可露希尔桌宠、会话和审核提醒，以及余额、估算花费和自定义台词。

> **亮点**：将原生会话和账户信号整理成同一处轻量提醒，审批仍由会话本身承担。[Q01](#research-q01)

> **主要限制**：本地花费按固化价目估算，未知模型会使用默认费率；从余额上涨推断的充值也无法确认真实付款。[Q02](#research-q02)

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
  - [Q01 · 桌宠可以从原对话中拿到哪些状态？](#detail-section-11)
  - [Q02 · 屏幕上的余额和花费是否能用于对账？](#detail-section-12)
  - [Q03 · 个人使用和退出的条件是什么？](#detail-section-13)
  - [Q04 · 区分账单、账户同步状态和本地估算是否能减少误解？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：个人 DSH 使用者希望在本机桌面随手看到任务、审批和账户提醒，不反复切回当前会话。

在原生会话看审批与任务状态，以账户官方入口确认余额、费用与支付。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 桌宠提示 | 查看轮次结束与等待状态 | 完整回执和审核操作在宿主会话 |
| 余额与估算 | 提醒账户状态及本地估算支出 | 未登录或费率未知时不能据此结算 |
| 个性设置 | 配置台词和显示方式 | 配置与本地统计同文件保留 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web、连接、客户端插槽 | 显示必需 | 挂载桌宠和读状态 | 启动或功能缺失 |
| 宿主账号服务及有效账户 | 余额必需 | 读取钱包 | 状态标陈旧或未登录 |
| 随包资源授权 | 个人使用与分发按各自要求核对 | 素材显示 | 权利不足时不使用或分发 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 启动 | 在本机测试配置加载 | 出现桌宠及原生设置入口 |
| 观察 | 核对等待、结束和余额 | 状态不同就回原生会话核对 |
| 退出 | 停用桌宠并按需处理数据 | 原生会话可继续 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 显示资源与兼容宿主 | 核对素材和试用条件 | 配置耗时未知 |
| 持续 | 轮询、动画与声音资源 | 维护价目理解并控制提示 | 资源成本未测 |
| 退出 | 本地统计和设置文件 | 按保留目的处理 | 无自动清理 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 任务提醒 | 接收宿主事件并挂载提示 | 真实提醒命中率 |
| 余额与估算 | 不同状态分别发布 | 官方账单差异 |

> **思考**：本地花费按固化价目估算，未知模型会使用默认费率；从余额上涨推断的充值也无法确认真实付款。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将原生会话和账户信号整理成同一处轻量提醒，审批仍由会话本身承担。[Q01](#research-q01)

源状态、渲染和本地持久化独立，账户失败不会阻止会话事件。固定默认价需单独标明估算边界。

<a id="detail-section-5"></a>

### 1.4 主要限制

本地花费按固化价目估算，未知模型会使用默认费率；从余额上涨推断的充值也无法确认真实付款。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只把桌宠用于状态提示。金额和审核信息需要原生入口确认，先在本地隔离配置对照一次。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态确认客户端入口、事件与本地统计，账户实测、计费准确度与渲染占用尚未核验。

- 已检查：作者 README、包清单、源码路径 lib/index.js、assets/src/client-entry.js、lib/events.js、lib/routes.js、README.md、lib/store.js、lib/billing.js、NOTICE.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定安装、会话和余额路径、费用估算与本地设置。未执行目标或追查全部媒体、硬件来源。
- 下一步：用本地短任务和可核来源对照消息提醒、余额异常与普通退出。

**分析版本**

- **仓库**：[fengshiyangrouguan/dsh-closure-pet](https://github.com/fengshiyangrouguan/dsh-closure-pet)
- **版本号**：3.2.0（[固定提交 6a8b77f](https://github.com/fengshiyangrouguan/dsh-closure-pet/tree/6a8b77ff4918c0fb8df500d87fe138cd02687f31)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

同时解释账户同步状态、估算来源和最近成功时间，可能降低将提醒当作官方账单的误读。[Q04](#research-q04)

用本地短任务和可核来源对照消息提醒、余额异常与普通退出。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 33 | 10960 | 10001 | 505 | — |
| .md | source | 3 | 892 | — | — | 8061 |
| .mjs | test | 15 | 1470 | 1299 | 37 | — |
| .mjs | source | 1 | 18 | 14 | 2 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/fengshiyangrouguan/dsh-closure-pet/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/fengshiyangrouguan/dsh-closure-pet/issues?q=is%3Aissue+created%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/fengshiyangrouguan/dsh-closure-pet/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-11T01%3A54%3A28.794Z..2026-12-11T01%3A54%3A28.794Z)



统计日期：2026-12-11。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：一个人在本机 DSH 工作时，桌宠能把哪些状态及时带到视线里，哪些支出和审核信息要回原生界面确认？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 桌宠可以从原对话中拿到哪些状态？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在同一台机器使用 DSH 的人可让桌宠显示工作中的提示，避免每次都返回对话找等待和完成状态。客户端实际注册 shell.overlay 和 settings.section，Host 初始化存储、事件和路由。收到 turn/end 后写入序列号、理由和时间；授权提醒有独立跟踪，状态扩展对前端暴露待处理集合。它提供旁路提醒，用户仍回原生会话看完整理由和授权结果。动画和提示并不改变执行器的结果。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:24-47](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/index.js#L24-L47)

Host 实际装入状态、事件和 HTTP 路由。

<details>
<summary>查看原文（24行）</summary>

```text
export const name = PLUGIN_NAME

/** 路由与源校验需要 webServer，桌面 Helper 的站点地址需要 connection。 */
export const inject = ['webServer', 'connection']

/** Host 半侧插件主体：服务就绪后注册路由与事件。 */
export function apply(root) {
  const pkg = JSON.parse(fs.readFileSync(path.join(PACKAGE_ROOT, 'package.json'), 'utf8'))
  const dshHome = process.env.DSH_HOME || path.join(os.homedir(), '.dsh')
  const store = createStore({ dshHome })
  store.loadConfig()

  // 事件订阅挂在 root 上，插件卸载时由 root 上下文统一释放。
  registerEvents(root, store)

  // inject 已保证 webServer / connection 就绪，这里直接注册，不再绕 root.inject。
  createRoutes({
    ctx: root,
    store,
    packageRoot: PACKAGE_ROOT,
    assetRoot: ASSET_ROOT,
    pluginName: PLUGIN_NAME,
    version: pkg.version,
  })
```

</details>

**依据 2 · 源码核查**：[assets/src/client-entry.js:43-66](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/assets/src/client-entry.js#L43-L66)

注册会话环境中的桌宠层和设置入口。

<details>
<summary>查看原文（24行）</summary>

```text
    const SettingsSection = makeSettingsSection(React)

    return {
      inject: ['slots'],
      apply(ctx) {
        getPendingInteractions = function () {
          var uiSession = typeof ctx.get === 'function' ? ctx.get('uiSession') : ctx.uiSession
          return uiSession?.pendingInteractions?.getSnapshot()
        }
        ctx.slots.inject('shell.overlay', function () {
          return ctx.slots.register({
            name: 'shell.overlay',
            id: 'dsh-closure-pet',
            order: 100,
          }, PetLayer)
        })
        ctx.slots.inject('settings.section', function () {
          return ctx.slots.register({
            name: 'settings.section',
            id: 'dsh-closure-pet',
            order: 50,
            label: '可露希尔桌宠',
          }, SettingsSection)
        })
```

</details>

**依据 3 · 源码核查**：[lib/events.js:13-45](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/events.js#L13-L45)

实际读取轮次结束和带用量的助手消息。

<details>
<summary>查看原文（33行）</summary>

```text
export function registerEvents(root, store) {
  const { runtime, bump, setWork, noteSpend } = store
  const approvals = createApprovalTracker(root, store)

  // 会话事件：assistant/message 带 usage → 计一笔花费；turn/end → 结束通知
  try {
    root.on('session/event', (session, event) => {
      try {
        if (!event) return
        approvals.onSessionEvent(session, event)
        if (event.type === 'turn/end') {
          const d = event.data || {}
          const reason = d.reason || {}
          runtime.turnEndSeq++
          runtime.turnEnd = {
            seq: runtime.turnEndSeq,
            kind: String(reason.kind || 'completed'),
            turn: typeof d.turn === 'number' ? d.turn : null,
            at: Date.now(),
          }
          bump()
          return
        }
        if (event.type !== 'assistant/message') return
        const d = event.data || {}
        const usage = d.usage
        if (!usage) return
        const model = d.message && d.message.source && d.message.source.model
        const provider = d.message && d.message.source && d.message.source.provider
        noteSpend(costOf(usage, model, event.time || Date.now()), tokenCount(usage), d.turn,
          { provider, model })
      } catch (err) { /* 计费失败不影响宿主 */ }
    })
```

</details>

**依据 4 · 源码核查**：[lib/routes.js:160-176](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/routes.js#L160-L176)

状态读出包含审批、轮次和余额。

<details>
<summary>查看原文（17行）</summary>

```text
        periodHolidays: Object.keys(HOLIDAY_VALLEY),
        holidaysOutdated: holidaysOutdated(),
        work: { mode: runtime.workMode, since: runtime.workSince },
        tools: { ...runtime.tools },
        errors: { ...runtime.errors },
        pendingApprovals: [...runtime.pendingApprovals.values()],
        turnEnd: { seq: runtime.turnEndSeq, ...(runtime.turnEnd || {}) },
        topUpSeq: runtime.topUpSeq,
        topUpAt: runtime.topUpAt,
        agentRunning: runtime.agentRunning,
        balance: runtime.balance,
        spend: {
          day: runtime.spend.day,
          today: Number(runtime.spend.today.toFixed(6)),
          tokensToday: runtime.spend.tokensToday,
          turn: runtime.spend.turn,
          turnAmount: Number(runtime.spend.turnAmount.toFixed(6)),
```

</details>

**依据 5 · 作者声明**：[README.md:80-82](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/README.md#L80-L82)

作者区分简要提醒和原生会话详情。

```text
* **事件与通知联动**：监听 `agent/assistant-stream`、`tools/result`、`agent/error`、`agent/status`、`session/event`（`assistant/message` 计费、`turn/end` 结束）及每 60 秒一次的账户余额轮询。事件可绑定单段或多段视频（均匀随机抽取），并携带 `notice` 实例动态组装文案与气泡。
* **待审核提醒**：DSH 发出授权请求时，气泡显示「正在等待博士审核」、对应的工作区和会话，以及一行操作摘要。文件操作以文件名显示，完整授权内容可在会话中查看。提醒在请求结束后收起。有多项时，气泡显示待处理数量，从最早的一项开始提示。关闭气泡时也会关闭该提醒。
* **开屏检定**：拿到 `/state` 后默认延迟 5 秒（可通过 `localStorage['dshcl-startup-delay']` 调整）执行一次峰谷检定，走常规事件管线触发 `peak_time` 或 `valley_time`，若余额偏低则将 `lowBalance`（优先级 20，纯文本通知）排入队列提示。
```

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 屏幕上的余额和花费是否能用于对账？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

两种数字来源不同。余额从宿主账户服务读取，异常、未登录、返回未就绪或无钱包时会带相应的状态，不能把过去读数理解为本次余额。读取正常时按选定货币加普通与赠金钱包，低余额判定带有迟滞，短时间波动较少产生往返提醒。所谓充值提示来自涨幅或低位恢复，不能据此确认真实付款。

花费从助手消息用量按本地模型价目、峰谷时段和三类 token 估算，然后按模型/提供商和日累计。未知模型会落到预设费率，固定代码没有以官方账单纠正该估算；缺用量消息被略过，同时多个会话可能共用轮次推进中的本地状态。适合用这些数字作提醒，报销和核算仍应使用正式账单。

#### 证据与依据

**依据 1 · 源码核查**：[lib/store.js:176-223](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/store.js#L176-L223)

账户服务状态、钱包与货币处理。

<details>
<summary>查看原文（48行）</summary>

```text
      runtime.balance = {
        ok: false, stale: true, low: false, total: null, recharge: null, bonus: null,
        currency: 'CNY', fetchedAt: Date.now(), reason: 'no-account-service',
      }
      return
    }
    let result = null
    try {
      result = await account.getBalance({
        version: String(process.env.DSH_CLIENT_VERSION || process.env.DSH_VERSION || '') || 'unknown',
        locale: 'zh_CN',
        timezoneOffsetSeconds: -new Date().getTimezoneOffset() * 60,
      })
    } catch (err) {
      runtime.balance = {
        ...(runtime.balance || {}), ok: false, stale: true, fetchedAt: Date.now(),
        reason: 'getBalance error: ' + String((err && err.message) || err).slice(0, 120),
      }
      return
    }
    if (!result) {
      // 未登录：保留上一次的 low（不清零），只标记 signedOut
      runtime.balance = {
        ok: false, stale: false, low: !!runtime.lastLow, total: null, recharge: null, bonus: null,
        currency: 'CNY', fetchedAt: Date.now(), signedOut: true,
      }
      return
    }
    if (result.status !== 'ready') {
      runtime.balance = {
        ...(runtime.balance || {}), ok: false, stale: true, fetchedAt: Date.now(), reason: 'status=' + String(result.status),
      }
      return
    }

    const normal = Array.isArray(result.value) ? result.value : []
    const bonus = Array.isArray(result.bonusWallets) ? result.bonusWallets : []
    const all = normal.concat(bonus).filter((w) => w && numOr(w.balance) !== null)
    if (all.length === 0) {
      runtime.balance = {
        ...(runtime.balance || {}), ok: false, stale: true, fetchedAt: Date.now(), reason: 'no-wallets',
      }
      return
    }
    const currency = String((all.find((w) => String(w.currency) === 'CNY') || all[0]).currency || 'CNY')
    const recharge = walletSum(normal, currency)
    const bonusSum = walletSum(bonus, currency)
    const total = Number((recharge + bonusSum).toFixed(6))
```

</details>

**依据 2 · 源码核查**：[lib/store.js:225-249](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/store.js#L225-L249)

低余额与恢复信号依据当前及历史读数。

<details>
<summary>查看原文（25行）</summary>

```text
    runtime.balancePolls++
    // 低余额判定：进入用单次读数（`< T` 立即算低），退出用迟滞（`>= T*1.2`）。
    // ⚠️ 不能用"连续 2 次才算低"：插件重载后 streak 归零，第一次读数会被判成
    //    low=false，前端就会误弹一次"余额恢复"。
    // 低余额阈值来自设置页；默认 10 元，退出带 1.2 倍滞回防抖。
    const threshold = Number(runtime.settings && runtime.settings.lowThreshold)
    const lowThreshold = Number.isFinite(threshold) && threshold >= 0 ? threshold : 10
    const prevLow = !!runtime.lastLow
    const low = prevLow ? total < lowThreshold * LOW_EXIT_RATIO : total < lowThreshold
    runtime.lastLow = low

    // 充值成功：相对上次读数上涨超过阈值；或从"不足"恢复
    const recovered = runtime.lastTotal !== null && (total - runtime.lastTotal) >= TOPUP_DELTA
    const recoveredFromLow = prevLow && !low
    if (recovered || recoveredFromLow) {
      runtime.topUpSeq++
      runtime.topUpAt = Date.now()
      bump()
    }
    runtime.lastTotal = total

    runtime.balance = {
      ok: true, stale: false, low,
      total, recharge: Number(recharge.toFixed(6)), bonus: Number(bonusSum.toFixed(6)),
      currency, fetchedAt: Date.now(),
```

</details>

**依据 3 · 源码核查**：[lib/billing.js:15-39](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/billing.js#L15-L39)

模型未命中使用固定默认价，按事件用量估算。

<details>
<summary>查看原文（25行）</summary>

```text
export const DEFAULT_PRICE = { hit: [0.02, 0.04], miss: [1, 2], out: [4, 8] }

export function priceFor(model) {
  const m = String(model || '').toLowerCase()
  for (const key of Object.keys(PRICES).sort((a, b) => b.length - a.length)) {
    if (m.indexOf(key) !== -1) return PRICES[key]
  }
  return DEFAULT_PRICE
}

/** 一条 assistant/message 的 token 总量（cache 计入输入侧）。 */
export function tokenCount(usage) {
  return (Number(usage.inputTokens) || 0)
    + (Number(usage.cacheReadTokens) || 0)
    + (Number(usage.outputTokens) || 0)
}

/** 一条 assistant/message 的花费（元）。价目按事件发生时刻的峰谷档取。 */
export function costOf(usage, model, ts) {
  const price = priceFor(model)
  const off = computePeriod(ts) === 'peak' ? 1 : 0
  const cache = Number(usage.cacheReadTokens) || 0
  const input = Number(usage.inputTokens) || 0
  const output = Number(usage.outputTokens) || 0
  return (cache / 1e6) * price.hit[off] + (input / 1e6) * price.miss[off] + (output / 1e6) * price.out[off]
```

</details>

**依据 4 · 源码核查**：[lib/events.js:36-45](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/events.js#L36-L45)

缺 usage 的消息不会进入估算。

<details>
<summary>查看原文（10行）</summary>

```text
        if (event.type !== 'assistant/message') return
        const d = event.data || {}
        const usage = d.usage
        if (!usage) return
        const model = d.message && d.message.source && d.message.source.model
        const provider = d.message && d.message.source && d.message.source.provider
        noteSpend(costOf(usage, model, event.time || Date.now()), tokenCount(usage), d.turn,
          { provider, model })
      } catch (err) { /* 计费失败不影响宿主 */ }
    })
```

</details>

**依据 5 · 源码核查**：[lib/store.js:66-103](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/store.js#L66-L103)

日与轮次累计及提供商/模型拆分。

<details>
<summary>查看原文（38行）</summary>

```text
  function noteSpend(cost, tokens, turn, source) {
    const sp = runtime.spend
    const day = bjDayKey()
    if (sp.day !== day) {
      sp.day = day
      sp.today = 0
      sp.tokensToday = 0
      sp.bySource = {}
    }
    if (typeof turn === 'number' && turn !== sp.turn) {
      if (sp.turn !== null) {
        sp.lastTurn = {
          turn: sp.turn,
          amount: Number(sp.turnAmount.toFixed(6)),
          tokens: sp.turnTokens,
        }
      }
      sp.turn = turn
      sp.turnAmount = 0
      sp.turnTokens = 0
    }
    sp.today += cost
    sp.tokensToday += tokens
    sp.turnAmount += cost
    sp.turnTokens += tokens
    // 使用源（provider + model）按当日累计，供气泡脚注显示
    try {
      const provider = String((source && source.provider) || '').trim() || '未知'
      const model = String((source && source.model) || '').trim() || '未知'
      if (!sp.bySource || typeof sp.bySource !== 'object') sp.bySource = {}
      const key = provider + '\u0000' + model
      let rec = sp.bySource[key]
      if (!rec) rec = sp.bySource[key] = { provider, model, cost: 0, tokens: 0 }
      rec.cost += cost
      rec.tokens += tokens
    } catch (err) { /* 使用源统计失败不影响总额 */ }
    bump()
    scheduleSave()
```

</details>

#### 缺口

- 没有本地估算与官方账单同任务的对照。
  **影响**：无法量化差异或判断是否适用于该账户、模型与时段。
  **进一步探讨**：核对一个已知模型的相同时间与用量账单，并记录缺用量情况。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 个人使用和退出的条件是什么？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

适用已有匹配 DSH 的个人本机 profile，先在非共享工作环境试用无敏感信息的短任务。插件依赖宿主 Web 和连接服务；路由有请求来源检查，宿主支持时再结合其连接判定，不能以读取路由推断其他用户环境已隔离。设置和使用统计写入 DSH_HOME 下的一个文件，停用卸载不等价于清空记录。失败时回到原生会话查看审批和状态，正常卸载后按个人保留需求处理配置。

首次完整试用还涉及资源来源及声音选择。随仓说明区分代码 MIT 和游戏来源的角色情景及音效，不能用代码许可证替代素材许可；团队分发需要核实权利。视频与声音渲染、轮询和提示干扰可能改变持续使用负担，暂无量化。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:24-47](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/index.js#L24-L47)

宿主入口与本地数据位置。

<details>
<summary>查看原文（24行）</summary>

```text
export const name = PLUGIN_NAME

/** 路由与源校验需要 webServer，桌面 Helper 的站点地址需要 connection。 */
export const inject = ['webServer', 'connection']

/** Host 半侧插件主体：服务就绪后注册路由与事件。 */
export function apply(root) {
  const pkg = JSON.parse(fs.readFileSync(path.join(PACKAGE_ROOT, 'package.json'), 'utf8'))
  const dshHome = process.env.DSH_HOME || path.join(os.homedir(), '.dsh')
  const store = createStore({ dshHome })
  store.loadConfig()

  // 事件订阅挂在 root 上，插件卸载时由 root 上下文统一释放。
  registerEvents(root, store)

  // inject 已保证 webServer / connection 就绪，这里直接注册，不再绕 root.inject。
  createRoutes({
    ctx: root,
    store,
    packageRoot: PACKAGE_ROOT,
    assetRoot: ASSET_ROOT,
    pluginName: PLUGIN_NAME,
    version: pkg.version,
  })
```

</details>

**依据 2 · 源码核查**：[lib/store.js:110-132](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/store.js#L110-L132)

设置和花费作为同一 JSON 的内容延迟保存。

<details>
<summary>查看原文（23行）</summary>

```text
  function configPayload() {
    return { version: SCHEMA_VERSION, settings: runtime.settings, spend: runtime.spend }
  }

  async function writeConfigNow() {
    if (configSaving) return
    configSaving = true
    try {
      await fs.mkdir(dshHome, { recursive: true })
      const tmp = configPath + '.tmp'
      await fs.writeFile(tmp, JSON.stringify(configPayload(), null, 2), 'utf8')
      await fs.rename(tmp, configPath)
    } catch (err) {
      console.warn('[closure-pet] 写配置失败：' + String((err && err.message) || err))
    } finally {
      configSaving = false
    }
  }

  function scheduleSave() {
    if (configSaveTimer) return
    configSaveTimer = setTimeout(() => { configSaveTimer = null; writeConfigNow() }, 1500)
  }
```

</details>

**依据 3 · 源码核查**：[lib/routes.js:53-97](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/routes.js#L53-L97)

来源检查以及缺少宿主判定的回退分支。

<details>
<summary>查看原文（45行）</summary>

```text
  const hostFence = (() => {
    try {
      const conn = typeof ctx.get === 'function' ? ctx.get('connection') : ctx.connection
      return conn && typeof conn.requestRejection === 'function' ? conn : null
    } catch (err) { return null }
  })()

  /** 返回 true 表示已拒绝并结束响应。 */
  function reject(req, res) {
    const deny = (code) => {
      try { res.statusCode = code; res.end() } catch (err) { /* 已断开 */ }
      return true
    }
    try {
      const headers = req.headers || {}
      // 插件自带的轻量校验：跨站标记、Origin 与 Host 不同源一律拒。
      if (String(headers['sec-fetch-site'] || '').toLowerCase() === 'cross-site') return deny(403)
      const origin = headers.origin
      if (typeof origin === 'string' && origin && origin !== 'null') {
        let originUrl = null
        try { originUrl = new URL(origin) } catch (err) { return deny(403) }
        if (originUrl.host.toLowerCase() !== String(headers.host || '').toLowerCase()) return deny(403)
      }
      if (!hostFence) {
        // 没有宿主栅栏时，只服务回环 Host（正常客户端与 curl 都满足）。
        let hostUrl = null
        try { hostUrl = new URL('http://' + String(headers.host || '')) } catch (err) { return deny(403) }
        if (!isLoopbackHostname(hostUrl.hostname)) return deny(403)
        return false
      }
      const code = hostFence.requestRejection(req)
      if (code === undefined || code === null || code === false) return false
      return deny(typeof code === 'number' ? code : 403)
    } catch (err) {
      return deny(403) // 校验器自己出错 → fail closed
    }
  }

  function register(route) {
    const inner = route.handler
    const wrapped = { ...route, handler: async (req, res) => {
      if (reject(req, res)) return
      try {
        return await inner(req, res)
      } catch (err) {
```

</details>

**依据 4 · 作者声明**：[NOTICE.md:3-15](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/NOTICE.md#L3-L15)

作者声明代码与素材授权范围不同。

<details>
<summary>查看原文（13行）</summary>

```text
本插件的**代码**可按 MIT 许可证使用；其余资源来源不同，分发前请逐项确认。
本 NOTICE 不授予你对任何第三方素材的权利。

## 角色形象与动画

- 角色形象基于《明日方舟》游戏截图二次创作（可露希尔），角色形象权利归原权利人
- `assets/video/` 与角色形象**不在 MIT 授权范围内**：仅限个人本机娱乐使用；再分发前请自行确认你拥有相应权利。
- 本项目不声称对角色形象本身拥有权利；若权利方提出异议，请停止使用并删除相关文件。

## 音效

- `assets/audio/*.ogg` 借用自游戏内音效，相关权利归原权利人所有，**不在 MIT 授权范围内**。
  仅限个人本机娱乐使用；再分发前请自行确认权利。
```

</details>

**依据 5 · 作者声明**：[NOTICE.md:23-27](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/NOTICE.md#L23-L27)

作者指出本地文件及卸载不自动清理。

```text
## 设置与数据文件

运行后会在 `$DSH_HOME/.dshcl.json` 写入设置与当日花费统计
（`settings` / `spend`）。该文件仅保存在本地，插件不收集、不上传任何数据。
卸载插件时可手动删除该文件；不删也不会影响 DSH 其他功能，插件本身不自动清理。
```

#### 缺口

- 未实际测量浏览器开销、桌面渲染与退出后残留。
  **影响**：无法判断高频使用时的占用及可逆细节。
  **进一步探讨**：在本地测试 profile 记录启停、余额不可用和响应开销。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 区分账单、账户同步状态和本地估算是否能减少误解？

**研究主题**：新假设与验证

#### 完整回答

余额失败状态和本地估算本来来自不同对象，使用者可能因同一桌宠表面而混同。可以验证把来源和最近成功时间显式显示，并在发生未知模型回退或余额陈旧时专门标记。这样的变化不需要替换宿主执行器，只需要保留各分支已有的来源信息与未知条件。

对比本机观察者在模型未知、余额获取失败和低位恢复三种条件下对支出与付款的解释是否正确，记录是否还会用提醒当作账单。若提示不能减少误解或对确认结果增加更多开销，则无需上升为默认设计。

#### 证据与依据

**依据 1 · 源码核查**：[lib/routes.js:160-196](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/routes.js#L160-L196)

余额和估算分别由不同字段对客户端发布。

<details>
<summary>查看原文（37行）</summary>

```text
        periodHolidays: Object.keys(HOLIDAY_VALLEY),
        holidaysOutdated: holidaysOutdated(),
        work: { mode: runtime.workMode, since: runtime.workSince },
        tools: { ...runtime.tools },
        errors: { ...runtime.errors },
        pendingApprovals: [...runtime.pendingApprovals.values()],
        turnEnd: { seq: runtime.turnEndSeq, ...(runtime.turnEnd || {}) },
        topUpSeq: runtime.topUpSeq,
        topUpAt: runtime.topUpAt,
        agentRunning: runtime.agentRunning,
        balance: runtime.balance,
        spend: {
          day: runtime.spend.day,
          today: Number(runtime.spend.today.toFixed(6)),
          tokensToday: runtime.spend.tokensToday,
          turn: runtime.spend.turn,
          turnAmount: Number(runtime.spend.turnAmount.toFixed(6)),
          turnTokens: runtime.spend.turnTokens,
          lastTurn: runtime.spend.lastTurn,
          // 使用源拆分（当日累计，按花费降序；前端只取前几条）
          sources: Object.keys(runtime.spend.bySource || {})
            .map((k) => {
              const r = runtime.spend.bySource[k] || {}
              return {
                provider: String(r.provider || '未知'),
                model: String(r.model || '未知'),
                cost: Number(Number(r.cost || 0).toFixed(6)),
                tokens: Number(r.tokens) || 0,
              }
            })
            .filter((r) => r.cost > 0)
            .sort((a, b) => b.cost - a.cost)
            .slice(0, 8),
        },
        config: { lowThreshold: Number(runtime.settings.lowThreshold) || 10 },
      }
      send(res, 200, 'application/json; charset=utf-8', JSON.stringify(payload))
```

</details>

**依据 2 · 源码核查**：[lib/billing.js:15-23](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/billing.js#L15-L23)

默认费率回退是需要解释的来源。

```text
export const DEFAULT_PRICE = { hit: [0.02, 0.04], miss: [1, 2], out: [4, 8] }

export function priceFor(model) {
  const m = String(model || '').toLowerCase()
  for (const key of Object.keys(PRICES).sort((a, b) => b.length - a.length)) {
    if (m.indexOf(key) !== -1) return PRICES[key]
  }
  return DEFAULT_PRICE
}
```

**依据 3 · 源码核查**：[lib/store.js:184-208](https://github.com/fengshiyangrouguan/dsh-closure-pet/blob/6a8b77ff4918c0fb8df500d87fe138cd02687f31/lib/store.js#L184-L208)

读取失败、未登录和不就绪已有状态分支。

<details>
<summary>查看原文（25行）</summary>

```text
      result = await account.getBalance({
        version: String(process.env.DSH_CLIENT_VERSION || process.env.DSH_VERSION || '') || 'unknown',
        locale: 'zh_CN',
        timezoneOffsetSeconds: -new Date().getTimezoneOffset() * 60,
      })
    } catch (err) {
      runtime.balance = {
        ...(runtime.balance || {}), ok: false, stale: true, fetchedAt: Date.now(),
        reason: 'getBalance error: ' + String((err && err.message) || err).slice(0, 120),
      }
      return
    }
    if (!result) {
      // 未登录：保留上一次的 low（不清零），只标记 signedOut
      runtime.balance = {
        ok: false, stale: false, low: !!runtime.lastLow, total: null, recharge: null, bonus: null,
        currency: 'CNY', fetchedAt: Date.now(), signedOut: true,
      }
      return
    }
    if (result.status !== 'ready') {
      runtime.balance = {
        ...(runtime.balance || {}), ok: false, stale: true, fetchedAt: Date.now(), reason: 'status=' + String(result.status),
      }
      return
```

</details>

#### 缺口

- 缺少用户识别数字来源的观察。
  **影响**：是否值得增加提示仍属假设。
  **进一步探讨**：同一状态比较现有显示与带来源标记的显示。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

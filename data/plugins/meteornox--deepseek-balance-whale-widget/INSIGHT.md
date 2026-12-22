# DSH 小鲸鱼记账挂件

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[eba73e9](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/tree/eba73e9bab96179bab2fa500319a7642218eb21d)

<!-- BEGIN META -->
[![GitHub ★ 7,704](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C704&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget) [![npm 30d 147,325](https://img.shields.io/static/v1?label=npm+30d&message=147%2C325&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-whale-widget) [![最新发布 2026-12-15](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-15&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-whale-widget)
<!-- END META -->

> **功能**：在 DSH 界面以小鲸鱼气泡展示余额、今日已用和可自定义内容。

> **亮点**：相较手抄首尾数字，分本记录保留余额增加、下降和调整依据，便于定位需要复核的区间。当轮气泡把近期事件估价带回对话页。[Q05](#research-q05)[Q02](#research-q02)

> **主要限制**：同时段的两个独立账户可能被取大而漏算，余额可见也不保证写账成功。最近结果缺少会话标识，并发下可能错配。[Q05](#research-q05)[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 在对话页看到的余额和当日用量来自哪里？](#detail-section-11)
  - [Q02 · 同日换过密钥时，几个账本怎样汇总？](#detail-section-12)
  - [Q03 · 接口有余额却无法校正时要检查什么？](#detail-section-13)
  - [Q04 · 什么时候应放弃合并数字，改看逐账户明细？](#detail-section-14)
  - [Q05 · 气泡里的当轮金额来自哪条会话，为什么不能当成账户扣款？](#detail-section-15)
  - [Q06 · 只用一个账户时，常驻提示值得试用吗？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：频繁切换任务的人可以在对话页查看最近余额。[Q01](#research-q01)

直接查看供应商明细更适合偶发核验。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 余额显示 | 查看最近账户状态 | 缓存可能过期 |
| 日内账本 | 区分余额变化方向 | 区间可能不完整 |
| 校正 | 录入调整 | 需要核对原始明细 |
| 当轮提示 | 显示近期用量估价 | 并发可能错配 |
| 交互预警 | 余额及预算气泡 | 不能保证零余额提醒 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主网页与凭据服务 | 必需 | 加载接口 | 脚本存在也可能无数据 |
| 供应商查询 | 刷新必需 | 获取余额 | 旧缓存可能继续显示 |
| 可写数据目录 | 记账必需 | 保存采样 | 记录不完整 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户确认账户与币种 | 匹配供应商记录 |
| 读取 | 用户核对窗口与刷新状态 | 缺口单列 |
| 退出 | 用户停用挂件并保留账本 | 恢复原始明细核对 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 安装和存储量未知 | 确认账户 | 需服务可用 |
| 持续 | 刷新流量未知 | 逐本核对 | 重叠口径影响结果 |
| 恢复 | 备份占用未知 | 查对记录并复核校正 | 原始样本可能缺失 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 页面查询 | 提供来源提示 | 刷新及时性 |
| 分本汇总 | 按窗口合并 | 独立账户重叠的准确度 |

> **思考**：同时段的两个独立账户可能被取大而漏算，余额可见也不保证写账成功。最近结果缺少会话标识，并发下可能错配。[Q05](#research-q05)[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：相较手抄首尾数字，分本记录保留余额增加、下降和调整依据，便于定位需要复核的区间。当轮气泡把近期事件估价带回对话页。[Q05](#research-q05)[Q02](#research-q02)

账本计算与文件写入分开，便于用固定样本复算。修订号保护旧校正，无法补全缺失采样。[Q02](#research-q02)

<a id="detail-section-5"></a>

### 1.4 主要限制

同时段的两个独立账户可能被取大而漏算，余额可见也不保证写账成功。最近结果缺少会话标识，并发下可能错配。[Q05](#research-q05)[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

个人单账户串行会话可试用余额与当轮提示。先核实刷新标签和价格，再逐轮对照；若同时运行子任务、充值、错配或写入失败就关闭提示并回查原始账目。多账户汇总仍只观察。[Q03](#research-q03) [Q05](#research-q05) [Q06](#research-q06)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

核查网页注入、余额路由、账本、校正、会话估价和交互提醒源码，未查询真实账户。 先确认共享余额关系再汇总或能减少误读，若错误未降则放弃。[Q04](#research-q04)

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、assets/whale-widget.js、lib/accounting.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查网页注入、余额路由、账本、校正、会话估价和交互提醒源码，未查询真实账户。
- 下一步：用脱敏快照对照跨日、换密钥和并行账户。

**分析版本**

- **仓库**：[MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget)
- **版本号**：0.4.3（[固定提交 eba73e9](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/tree/eba73e9bab96179bab2fa500319a7642218eb21d)）
- **版本日期**：2026-12-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

先确认共享余额关系再汇总或能减少误读，若错误未降则放弃。[Q04](#research-q04)

用脱敏快照对照跨日、换密钥和并行账户。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 2 | 27306 | 26052 | 1259 | — |
| .md | source | 4 | 832 | — | — | 20477 |
| .mjs | source | 5 | 1346 | 1117 | 152 | — |

</details>

**活跃度**

[![Issue 未关闭 135](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=135&color=737b86&logo=github)](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 16](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=16&color=737b86&logo=github)](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/issues?q=is%3Aissue+created%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z) [![近30天关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-22T03%3A19%3A54.695Z..2026-12-22T03%3A19%3A54.695Z)



统计日期：2026-12-22。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多会话用户能否依据小鲸鱼提供的余额和今日使用额判断增量消耗？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 在对话页看到的余额和当日用量来自哪里？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

频繁切换任务的 DSH 用户可在网页查看最近余额，减少切到供应商后台抄数。补丁加载根模块，由宿主插入挂件脚本；桌面端监听结构化注入，网页另有 HTML 插入路径。余额路由调用宿主查询，API 路径带凭据请求供应商，成功后按账户标记、币种、采样时间记录。页面读取用量及来源，缓存过期回退会附未刷新提示。合格结果须能对齐同一账户和时间区间；这里得到的差额不能直接归给当前对话。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:12-20](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/package.json#L12-L20)

宿主入口与资源

```text
  "type": "module",
  "main": "lib/index.js",
  "icon": "./icon.png",
  "files": [
    "lib",
    "assets",
    "icon.png",
    "cordis.patch.yml",
    "README.md",
```

**依据 2 · 源码核查**：[cordis.patch.yml:13-15](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/cordis.patch.yml#L13-L15)

补丁实际挂载

```text
- insert:
    - id: dsh-whale-widget
      name: dsh-whale-widget
```

**依据 3 · 源码核查**：[lib/index.js:763-780](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L763-L780)

桌面监听与服务注入

<details>
<summary>查看原文（18行）</summary>

```text
    const rowDisposers = []
    root.effect(() => () => { for (const d of rowDisposers) { try { d() } catch (err) {} } })
    // ① 结构化注入行：桌面端唯一能生效的通道（web 形态另有 tapIndex，两条并存、各自去重）
    rowDisposers.push(root.on('webserver/index-inject', (table) => {
      try {
        if (!Array.isArray(table)) return
        for (const row of table) {
          if (!row) continue
          if (row.kind === 'script-src' && row.src === '/dsh-whale/widget.js') return // 旧版本推过 → 不重复
          if (row.kind === 'script' && typeof row.text === 'string'
            && row.text.indexOf('/dsh-whale/widget.js') >= 0) return
        }
        table.push({ kind: 'script', placement: 'body', text: DESKTOP_WIDGET_ROW_TEXT })
      } catch (err) {}
    }))

    // ② 其余逻辑：等齐三个服务后再跑（等价于原来的对象级 inject，但不再挡住 ①）
    root.inject(['webServer', 'credentials', 'connection'], (ctx) => {
```

</details>

**依据 4 · 源码核查**：[lib/index.js:4953-4968](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L4953-L4968)

脚本路由和网页注入

<details>
<summary>查看原文（16行）</summary>

```text
      path: '/dsh-whale/widget.js',
      handler: (req, res) => {
        res.writeHead(200, {
          'Content-Type': 'application/javascript; charset=utf-8',
          'Cache-Control': 'no-store',
        })
        res.end(loadWidgetJs())
      },
    }))

    disposers.push(ctx.webServer.tapIndex((html) => {
      if (html.indexOf('/dsh-whale/widget.js') !== -1) return html
      const tag = '<script defer src="/dsh-whale/widget.js"></script>'
      if (html.indexOf('</body>') !== -1) return html.replace('</body>', tag + '</body>')
      return html + tag
    }))
```

</details>

**依据 5 · 源码核查**：[lib/index.js:3648-3655](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L3648-L3655)

余额请求入口

```text
      path: '/dsh-whale/balance.json',
      handler: async (req, res) => {
        const t0 = Date.now()
        try {
          const refresh = new URL(req.url || '/', 'http://localhost').searchParams.get('refresh') === '1'
          const payload = await getBalance(refresh)
          // v793：给「关于/自检」面板留一条最近的取数结果（只记状态与耗时，不记任何凭据）
          try {
```

**依据 6 · 源码核查**：[lib/index.js:1370-1386](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L1370-L1386)

API 凭据查询

<details>
<summary>查看原文（17行）</summary>

```text
      const apiFail = await fetchApiKeyBalance(cred)
      if (apiFail.ok) return apiFail
      // v781：key 路**任何**失败都再试一次账号路（401/结构异常/超时都算）
      void credErr
      return await accountFallback(apiFail)
    }

    // API key 路（原 fetchBalance 的主体，v781 抽出来以便"失败后回退账号路"）
    async function fetchApiKeyBalance(cred) {
      let lastErr = null
      for (let attempt = 0; attempt < 2; attempt++) {
        let res
        try {
          res = await fetch(BALANCE_URL, {
            headers: { Authorization: 'Bearer ' + cred.value },
            signal: AbortSignal.timeout(8000),
          })
```

</details>

**依据 7 · 源码核查**：[lib/index.js:3201-3218](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L3201-L3218)

采样与缓存回退

<details>
<summary>查看原文（18行）</summary>

```text
            let ledgerError = ''
            try {
              recordLedgerUsage(payload.totalBalance, payload.currency, payload.accountTag, Date.parse(payload.updatedAt))
            } catch (err) {
              ledgerError = String((err && err.message) || err).slice(0, 160)
            }
            let visible
            try {
              visible = publicBalance(payload) // 读账本算今日已用/近 7 天
            } catch (err) {
              throw err // 账本读不出来（结构损坏等）→ 交给最外层 .catch，报 ok:false 并保留原记录
            }
            balanceCache = { at: Date.now(), payload } // 先缓存：之后即使记账失败，余额也继续显示
            return ledgerError ? { ...visible, ledgerError } : visible
          }
          if (payload.transient && balanceCache) {
            return { ...publicBalance(balanceCache.payload), stale: true, error: payload.error }
          }
```

</details>

**依据 8 · 源码核查**：[assets/whale-widget.js:19247-19257](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/assets/whale-widget.js#L19247-L19257)

挂件读取来源和陈旧标记

<details>
<summary>查看原文（11行）</summary>

```text
        state.currency = nc
        state.message = ''
        balanceRetryLeft = 2
        state.todayUsage = data.todayUsage !== undefined ? data.todayUsage : null
        state.todayUsageCurrency = data.todayUsageCurrency || data.currency || 'CNY'
        // v781：赠金 / 充值余额（宿主两条路都下发；缺失给 null ⇒ 模块显示 —）
        state.bonusBalance = isFinite(Number(data.bonusBalance)) ? Number(data.bonusBalance) : null
        state.rechargeBalance = isFinite(Number(data.rechargeBalance)) ? Number(data.rechargeBalance) : null
        state.usageLabel = data.usageLabel || '本地估算'
        if (data.stale) state.usageLabel += ' · 余额未刷新'
        state.isPeak = !!data.isPeak
```

</details>

#### 缺口

- 未与同账户服务端明细比对。
  **影响**：无法确认时效与金额一致。
  **进一步探讨**：用脱敏明细对照时间戳、币种和显示来源。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 同日换过密钥时，几个账本怎样汇总？

**研究主题**：缺陷与关键质疑、工程质量与复用

#### 完整回答

余额按账户范围和币种分本，以北京时间分日，首次样本建立起点。后续下降和增加分开累计，忽略旧时间样本。发生余额增加时可要求复核，校正以期初加到账再扣其他扣项和期末，旧修订号会被拒绝。同币种历史本只与当前本比较窗口，重叠取较大值，不重叠则加总。这适合同一余额被两个密钥重复观察的情形。若两个独立账户同时发生支出，取大值会遗漏一部分；若两个历史本相互重叠但均早于当前本，也可能重复累加。时间关系无法独立证明账户归属。

#### 证据与依据

**依据 1 · 源码核查**：[lib/accounting.mjs:145-180](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L145-L180)

账户、日期、起点与采样方向

<details>
<summary>查看原文（36行）</summary>

```text
export function observeBalance(ledger, snapshot) {
  const at = Number(snapshot.at ?? Date.now())
  const day = beijingDay(at)
  const units = moneyUnits(snapshot.balance)
  const currency = String(snapshot.currency || 'CNY').toUpperCase()
  if (!/^[A-Z]{3}$/.test(currency)) throw new Error('余额币种无效')
  const scope = String(snapshot.scope || 'default')
  if (!/^[a-zA-Z0-9_-]{1,80}$/.test(scope)) throw new Error('账户标识无效')
  const context = scope + '-' + currency
  let a = ledger.accounting
  if (!a || a.version !== ACCOUNTING_VERSION) {
    // Legacy totals have no trustworthy recharge metadata. Preserve them for
    // reference; begin a new explicitly timed observation window.
    a = ledger.accounting = {
      version: ACCOUNTING_VERSION, active: context, books: {}, migratedAt: at,
      legacyHistory: { ...(ledger.history || {}) },
    }
  }
  a.books ||= {}
  let book = a.books[context]
  if (!book) book = a.books[context] = { currency, days: {} }
  // Ignore duplicate/out-of-order samples, including a late sample from yesterday.
  if (book.lastAt != null && at <= book.lastAt) return balanceSummary(ledger, ledger.date)
  a.active = context
  let row = book.days[day]
  if (!row) {
    row = book.days[day] = {
      day, firstAt: at, lastAt: at, openingUnits: units, lastUnits: units,
      debitUnits: 0, creditUnits: 0, revision: 0, correction: null,
    }
  } else {
    const delta = row.lastUnits - units
    if (delta > 0) row.debitUnits += delta
    if (delta < 0) row.creditUnits -= delta
    row.lastUnits = units
    row.lastAt = at
```

</details>

**依据 2 · 源码核查**：[lib/accounting.mjs:123-140](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L123-L140)

待核对和修订标记

<details>
<summary>查看原文（18行）</summary>

```text
export function balanceSummary(ledger, day = beijingDay()) {
  const book = currentBook(ledger)
  const row = book && book.days && book.days[day]
  if (!row) return null
  const correction = row.correction
  const needsReview = row.creditUnits > (correction ? correction.creditUnits : 0)
  const source = needsReview ? 'balance-needs-review' : correction ? 'balance-corrected' : 'balance-observed'
  return {
    day, amount: preciseMoney(observedAmount(row)), currency: book.currency, source,
    label: needsReview ? '已观测消费 · 待核对余额调整' : correction ? '已校正消费' : '已观测消费',
    firstObservedAt: row.firstAt, lastObservedAt: row.lastAt,
    openingBalance: row.openingUnits / SCALE, currentBalance: row.lastUnits / SCALE,
    observedDecrease: row.debitUnits / SCALE, observedIncrease: row.creditUnits / SCALE,
    needsReview, revision: revisionOf(ledger, row),
    ...partialDayInfo(day, row),
    credits: correction ? correction.creditsUnits / SCALE : null,
    otherDebits: correction ? correction.otherDebitsUnits / SCALE : null,
    correctedAt: correction ? correction.at : null,
```

</details>

**依据 3 · 源码核查**：[lib/accounting.mjs:207-232](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L207-L232)

修订冲突和调整公式

<details>
<summary>查看原文（26行）</summary>

```text
export function reconcileBalance(ledger, input, now = Date.now()) {
  const day = String(input.day || '')
  if (!/^\d{4}-\d{2}-\d{2}$/.test(day)) throw new Error('请选择有效的记账日期')
  const book = currentBook(ledger)
  const row = book && book.days && book.days[day]
  if (!row) throw new Error('这一天没有余额观测记录，无法校正')
  if (input.revision !== revisionOf(ledger, row)) {
    const err = new Error('余额或校正记录已更新，请重新打开校正窗口后核对金额')
    err.status = 409
    throw err
  }
  if (input.action !== 'reset' && input.confirmed !== true) throw new Error('请先确认已核对本统计区间的全部余额调整')
  let correction = null
  if (input.action !== 'reset') {
    const creditsUnits = adjustmentUnits(input.credits, true)
    const otherDebitsUnits = adjustmentUnits(input.otherDebits)
    const amountUnits = row.openingUnits + creditsUnits - otherDebitsUnits - row.lastUnits
    if (!Number.isSafeInteger(amountUnits) || amountUnits < 0) {
      throw new Error('校正后消费为负或超出范围，请核对统计起点与累计到账金额')
    }
    correction = {
      at: Number(now), creditsUnits, otherDebitsUnits, amountUnits,
      debitUnits: row.debitUnits, creditUnits: row.creditUnits,
    }
  }
  row.correctionLog ||= []
```

</details>

**依据 4 · 源码核查**：[lib/accounting.mjs:259-286](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L259-L286)

逐本比较同一当前窗口

<details>
<summary>查看原文（28行）</summary>

```text
  const hasWin = Number.isFinite(from) && Number.isFinite(to)
  let extra = 0
  let overlapMax = 0
  let mergedFrom = hasWin ? from : null
  let mergedTo = hasWin ? to : null
  let mergedCount = 0
  let overlapCount = 0
  for (const b of otherSame) {
    const bf = Number(b.firstObservedAt)
    const bt = Number(b.lastObservedAt)
    const bHasWin = Number.isFinite(bf) && Number.isFinite(bt)
    const overlaps = (hasWin && bHasWin) ? (Math.min(to, bt) > Math.max(from, bf)) : true
    if (overlaps) {
      overlapCount++
      if (Number(b.amount) > overlapMax) overlapMax = Number(b.amount)
    } else {
      mergedCount++
      extra = addMoney(extra, b.amount)
      if (mergedFrom === null || (Number.isFinite(bf) && bf < mergedFrom)) mergedFrom = bf
      if (mergedTo === null || (Number.isFinite(bt) && bt > mergedTo)) mergedTo = bt
    }
  }
  const base = Math.max(Number(observed.amount) || 0, overlapMax)
  const amount = addMoney(base, extra)
  const bits = []
  if (mergedCount) bits.push('另有 ' + mergedCount + ' 个历史记账本已并入（换过 API key，观测时段不重叠）· +' + extra.toFixed(2))
  if (overlapCount) bits.push(overlapCount + ' 个记账本与当前本时段重叠，按较大者计（' + overlapMax.toFixed(2) + '）以免同一账户重复计')
  return { amount, extra, from: mergedFrom, to: mergedTo, hint: bits.join('；') }
```

</details>

**依据 5 · 源码核查**：[lib/accounting.mjs:289-310](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L289-L310)

币种筛选和汇总窗口

<details>
<summary>查看原文（22行）</summary>

```text
export function daySummary(ledger, day) {
  const observed = balanceSummary(ledger, day)
  const estimate = eventEstimate(ledger, day)
  const books = bookBreakdown(ledger, day)
  const others = books.filter(b => !b.active)
  // 同币种才谈"合计"；不同币种只列明本数
  const otherSame = others.filter(b => !observed || b.currency === observed.currency)
  const common = { eventEstimate: estimate, eventCurrency: 'CNY', bookBreakdown: books, bookCount: books.length }
  if (observed) {
    if (!otherSame.length) return { ...observed, ...common }
    // v886：时段不重叠的历史本**并入**当天金额（见 mergeBookSpend 的说明）
    const merged = mergeBookSpend(observed, otherSame)
    const tail = others.length > otherSame.length ? '（另有其它币种 ' + (others.length - otherSame.length) + ' 本未计入）' : ''
    // ⚠️ 不要把金额拼进 label：`label` 会被前端直接当"今日已用"的**前缀**显示
    //    （「<label> <金额>」），塞第二个数字会读成两个数。另给 historyHint 供面板/悬停提示用。
    return {
      ...observed, ...common,
      amount: merged.amount,
      otherBookAmount: merged.extra,
      historyHint: merged.hint + tail,
      // 观测窗按**所有并入的账本**合并：否则"当前本只有一小段"会被误标成 partialDay
      ...partialDayInfo(day, { firstAt: merged.from, lastAt: merged.to }),
```

</details>

#### 缺口

- 实际多密钥映射与采样密度未知。
  **影响**：不能把合并额直接当作完整费用。
  **进一步探讨**：用已知归属的重叠和错开时间样本逐本复算。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 接口有余额却无法校正时要检查什么？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

挂件脚本可先注入，服务逻辑还需 webServer、credentials 和 connection。余额查询成功后本地写入仍可能失败，若旧账可读，可同时返回余额和记账错误；账本不可读走错误路径。当天校正前会强制刷新，过期或失败时拒绝保存。用户需要保留原始明细和本地账本，先检查网络、存储与统计窗口，再决定是否确认调整。偶尔查余额时直接查看供应商页面省去轮询和本地维护。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:775-780](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L775-L780)

脚本和服务生命周期不同

```text
        table.push({ kind: 'script', placement: 'body', text: DESKTOP_WIDGET_ROW_TEXT })
      } catch (err) {}
    }))

    // ② 其余逻辑：等齐三个服务后再跑（等价于原来的对象级 inject，但不再挡住 ①）
    root.inject(['webServer', 'credentials', 'connection'], (ctx) => {
```

**依据 2 · 源码核查**：[lib/index.js:3158-3164](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L3158-L3164)

账本写失败抛错

```text
    function recordLedgerUsage(currentBalance, currency, scope, at) {
      const led = readUsageLedger()
      observeBalance(led, { balance: currentBalance, currency, scope, at })
      pruneLedgerUsage(led)
      if (!writeUsageLedger(led)) throw new Error('账本保存失败，请检查 DSH 数据目录写入权限')
      return led
    }
```

**依据 3 · 源码核查**：[lib/index.js:3201-3218](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L3201-L3218)

余额、账本与缓存失败分别处理

<details>
<summary>查看原文（18行）</summary>

```text
            let ledgerError = ''
            try {
              recordLedgerUsage(payload.totalBalance, payload.currency, payload.accountTag, Date.parse(payload.updatedAt))
            } catch (err) {
              ledgerError = String((err && err.message) || err).slice(0, 160)
            }
            let visible
            try {
              visible = publicBalance(payload) // 读账本算今日已用/近 7 天
            } catch (err) {
              throw err // 账本读不出来（结构损坏等）→ 交给最外层 .catch，报 ok:false 并保留原记录
            }
            balanceCache = { at: Date.now(), payload } // 先缓存：之后即使记账失败，余额也继续显示
            return ledgerError ? { ...visible, ledgerError } : visible
          }
          if (payload.transient && balanceCache) {
            return { ...publicBalance(balanceCache.payload), stale: true, error: payload.error }
          }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:4090-4104](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L4090-L4104)

校正需新鲜数据并落盘

<details>
<summary>查看原文（15行）</summary>

```text
            if (input.day === todayKey()) {
              const fresh = await getBalance(true)
              if (!fresh.ok || fresh.stale) {
                res.writeHead(503, JSON_HEADERS)
                res.end(JSON.stringify({ ok: false, error: '暂时无法刷新余额，请稍后再保存校正' }))
                return
              }
            }
            const led = readUsageLedger()
            const summary = reconcileBalance(led, input)
            if (!writeUsageLedger(led)) throw new Error('校正保存失败，请检查 DSH 数据目录写入权限')
            balanceCache = null
            res.writeHead(200, JSON_HEADERS)
            res.end(JSON.stringify({ ok: true, summary }))
            return
```

</details>

**依据 5 · 源码核查**：[lib/accounting.mjs:52-62](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L52-L62)

日内覆盖起止

<details>
<summary>查看原文（11行）</summary>

```text
export function partialDayInfo(day, row, now = Date.now()) {
  const start = Date.parse(String(day) + 'T00:00:00+08:00')
  const partialDay = partialDayOf(day, row, now)
  const first = Number(row && row.firstAt)
  const last = Number(row && row.lastAt)
  return {
    partialDay,
    // 给界面用：从几点才开始有观测（缺口在起点）/ 那天几点之后就没再观测（缺口在末尾）
    observedFromMs: Number.isFinite(first) ? first : null,
    observedToMs: Number.isFinite(last) ? last : null,
    leadingGapMs: Number.isFinite(first) && Number.isFinite(start) ? Math.max(0, first - start) : null,
```

</details>

#### 缺口

- 未测刷新负载与故障恢复时间。
  **影响**：人工核对可能抵消切页节省。
  **进一步探讨**：记录刷新次数、账本异常和恢复工时。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 什么时候应放弃合并数字，改看逐账户明细？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

对归属未核清的多账户汇总建议只观察。窗口重叠不能确认归属，因而可以在合并前要求用户标明哪些密钥共享余额，未确认时只展示分本明细。用同一批脱敏账目对照当前汇总、人工核对和分组展示，记录每次正确解释的时间、遗漏和重复金额。若分组未减少错误或耗时超过人工核对，就放弃。未刷新、覆盖不全或归属冲突时立即回到供应商明细。

#### 证据与依据

**依据 1 · 源码核查**：[lib/accounting.mjs:270-282](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L270-L282)

窗口取大与加总

<details>
<summary>查看原文（13行）</summary>

```text
    const overlaps = (hasWin && bHasWin) ? (Math.min(to, bt) > Math.max(from, bf)) : true
    if (overlaps) {
      overlapCount++
      if (Number(b.amount) > overlapMax) overlapMax = Number(b.amount)
    } else {
      mergedCount++
      extra = addMoney(extra, b.amount)
      if (mergedFrom === null || (Number.isFinite(bf) && bf < mergedFrom)) mergedFrom = bf
      if (mergedTo === null || (Number.isFinite(bt) && bt > mergedTo)) mergedTo = bt
    }
  }
  const base = Math.max(Number(observed.amount) || 0, overlapMax)
  const amount = addMoney(base, extra)
```

</details>

**依据 2 · 源码核查**：[lib/accounting.mjs:295-308](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L295-L308)

分本明细仍可用

<details>
<summary>查看原文（14行）</summary>

```text
  const otherSame = others.filter(b => !observed || b.currency === observed.currency)
  const common = { eventEstimate: estimate, eventCurrency: 'CNY', bookBreakdown: books, bookCount: books.length }
  if (observed) {
    if (!otherSame.length) return { ...observed, ...common }
    // v886：时段不重叠的历史本**并入**当天金额（见 mergeBookSpend 的说明）
    const merged = mergeBookSpend(observed, otherSame)
    const tail = others.length > otherSame.length ? '（另有其它币种 ' + (others.length - otherSame.length) + ' 本未计入）' : ''
    // ⚠️ 不要把金额拼进 label：`label` 会被前端直接当"今日已用"的**前缀**显示
    //    （「<label> <金额>」），塞第二个数字会读成两个数。另给 historyHint 供面板/悬停提示用。
    return {
      ...observed, ...common,
      amount: merged.amount,
      otherBookAmount: merged.extra,
      historyHint: merged.hint + tail,
```

</details>

#### 缺口

- 没有真实多账户使用反馈。
  **影响**：判断收益只能限定为假设。
  **进一步探讨**：先对照单账户双密钥与独立双账户两组样本。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 气泡里的当轮金额来自哪条会话，为什么不能当成账户扣款？

**研究主题**：功能与机制、贡献与相对优势、缺陷与关键质疑

#### 完整回答

宿主按会话收集助手消息中的用量，区分缓存、输入和输出，结合模型价格和时段估算。轮次结束时在有聚合且估价或搜索费用为正时结算，记下分模型事件并单列搜索费用。这与账户余额差额来自不同数据源。挂件每秒查一次最近结果，只在序号向前时播放提示并尝试展示金额。静音子代理仍可能覆盖最近结果而不推进序号，返回字段也没有会话标识。若两个任务在一次轮询间隔内完成，画面不能保证逐条呈现或对应前台会话。单账号也需要限定为单会话串行、无并发子任务，才适合把它当近期活动提示。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:1187-1196](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L1187-L1196)

按会话分发事件

<details>
<summary>查看原文（10行）</summary>

```text
    // 监听所有会话的追加事件；按会话 id 分桶，turn/end 时结算该会话本轮
    disposers.push(ctx.on('session/event', (session, event) => {
      const sid = session && session.id ? session.id : 'default'
      handleSessionEvent(sid, event)
      notePendingEvent(sid, event, session)
    }))
    // 会话销毁时清理残留聚合，避免内存泄漏
    disposers.push(ctx.on('session/disposed', (session) => {
      if (session && session.id) turnAggs.delete(session.id)
    }))
```

</details>

**依据 2 · 源码核查**：[lib/index.js:995-1015](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L995-L1015)

助手用量归桶及轮末处理

<details>
<summary>查看原文（21行）</summary>

```text
      try {
        const type = event && event.type
        const d = event && event.data
        if (!d || typeof d !== 'object') return
        if (type === 'turn/end') {
          finalizeTurn(sessionId)
          return
        }
        if (type !== 'assistant/message') return
        const turn = Number(d.turn)
        const usage = d.usage
        if (!usage || typeof usage !== 'object' || !isFinite(turn)) return
        let agg = turnAggs.get(sessionId)
        if (!agg || agg.turn !== turn) {
          if (agg) finalizeTurn(sessionId)
          agg = { turn, cost: 0, tokens: 0, byModel: {}, byModelTokens: {}, lastTs: Date.now() }
          turnAggs.set(sessionId, agg)
        }
        const input = Number(usage.inputTokens) || 0
        const cache = Number(usage.cacheReadTokens) || 0
        const output = Number(usage.outputTokens) || 0
```

</details>

**依据 3 · 源码核查**：[lib/index.js:1019-1037](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L1019-L1037)

按模型、时段和缓存估价

<details>
<summary>查看原文（19行）</summary>

```text
        const outputBilled = output // DSH outputTokens already includes reasoningTokens.
        const toks = input + cache + outputBilled
        agg.tokens += toks
        // 定价换算（CNY/百万 token；缓存命中=输入价，其余按各自档位），并按模型拆分
        const model = d.message && d.message.source ? d.message.source.model : ''
        // 每轮结算前刷新一次自定义单价（10 秒节流），让自定义 API 模型用用户填的价格计费
        try { refreshCustomPrices() } catch (err) {}
        const p = priceFor(model)
        const off = isPeakTime(Math.floor(Date.now() / 1000)) ? 1 : 0
        let costMsg = (cache / 1e6) * p.hit[off] + (input / 1e6) * p.miss[off] + (outputBilled / 1e6) * p.out[off]
        // 自定义单价若按美元填写，按用户填的汇率换算成人民币（账本统一按 CNY 记账）
        try {
          const meta = customPriceMetaFor(model)
          if (meta && meta.cur === 'USD' && Number(meta.rate) > 0) costMsg = costMsg * Number(meta.rate)
        } catch (err) {}
        agg.cost = addMoney(agg.cost, costMsg)
        if (model) {
          agg.byModel[model] = addMoney(agg.byModel[model] || 0, costMsg)
          agg.byModelTokens[model] = (agg.byModelTokens[model] || 0) + toks
```

</details>

**依据 4 · 源码核查**：[lib/index.js:960-989](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L960-L989)

子代理静音、最近结果与分项记账

<details>
<summary>查看原文（30行）</summary>

```text
    function finalizeTurn(sessionId) {
      const agg = turnAggs.get(sessionId)
      const searchFee = takeSearchFee(sessionId)
      if (agg && (agg.cost > 0 || searchFee > 0)) {
        // v862/v862b：子智能体的会话**照常记账**（金额与用量事件都写），
        //   只在「子智能体完成时不提示」开着时跳过 lastTurnSeq ⇒ 前端不会因为它响提示音。
        const isSub = subagentSessions.has(String(sessionId || '')) && subagentMuteOn()
        lastTurn = { turn: agg.turn, amount: addMoney(agg.cost, searchFee), tokens: agg.tokens, ts: agg.lastTs, searchFee }
        if (!isSub) {
          lastTurnSeq++
          writeTurnSeq(lastTurnSeq)
        }
        // 按模型拆分写入用量事件(模型明细的唯一来源)
        const byModel = agg.byModel || {}
        const byModelTokens = agg.byModelTokens || {}
        const modelNames = Object.keys(byModel)
        if (modelNames.length) {
          for (const mname of modelNames) {
            appendUsageEvent({ ts: agg.lastTs, model: mname, cost: byModel[mname], tokens: byModelTokens[mname] || 0 })
            // 自定义模型：按 matchIds 归属到注册表里的模型（余额差不可用时作为该模型的今日已用兜底）
            apiAttributeEvent(mname, byModel[mname], byModelTokens[mname] || 0)
          }
        } else {
          appendUsageEvent({ ts: agg.lastTs, model: '未知', cost: agg.cost, tokens: agg.tokens })
        }
        // 网页搜索/抓取费用**单列一条**用量事件：它没有模型归属，单列后
        //   · 面板「模型明细」里能看到这一行（口径透明）；
        //   · 今日已用 / 7 天 / 全部记录的合计自然包含它。
        if (searchFee > 0) appendUsageEvent({ ts: agg.lastTs, model: '网页搜索/抓取', cost: searchFee, tokens: 0 })
      }
```

</details>

**依据 5 · 源码核查**：[lib/index.js:3681-3688](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L3681-L3688)

最近结果缺少会话标识

```text
      path: '/dsh-whale/last-turn.json',
      handler: (req, res) => {
        // 返回最近一轮已完成的对话消耗；seq 递增供前端判断「新的一轮」
        const payload = lastTurn
          ? { ok: true, seq: lastTurnSeq, turn: lastTurn.turn, amount: lastTurn.amount, tokens: lastTurn.tokens, ts: lastTurn.ts }
          : { ok: true, seq: 0, turn: null, amount: null, tokens: null, ts: null }
        res.writeHead(200, JSON_HEADERS)
        res.end(JSON.stringify(payload))
```

**依据 6 · 源码核查**：[assets/whale-widget.js:22281-22296](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/assets/whale-widget.js#L22281-L22296)

首次对齐和提示

<details>
<summary>查看原文（16行）</summary>

```text
function pollLastTurn() {
  try {
    fetch(LAST_TURN_URL, { cache: 'no-store' })
      .then(function (r) { return r.json() })
      .then(function (d) {
        if (!d || !d.ok || typeof d.seq !== 'number') return
        if (!lastCostAligned) {
          // 首次拿到数据：以本地记忆的 seq 为基准，只弹比它更新的轮次
          lastCostAligned = true
          if (d.seq > lastCostSeq) {
            lastCostSeq = d.seq
            try { localStorage.setItem('dshw-last-seq', String(lastCostSeq)) } catch (err) {}
            playTaskEndSound()
            if (d.turn !== null && d.amount !== null) {
              showCostBubble(Number(d.amount))
            }
```

</details>

**依据 7 · 源码核查**：[assets/whale-widget.js:22304-22316](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/assets/whale-widget.js#L22304-L22316)

轮询序号的消费条件

<details>
<summary>查看原文（13行）</summary>

```text
        if (d.seq > lastCostSeq) {
          lastCostSeq = d.seq
          try { localStorage.setItem('dshw-last-seq', String(lastCostSeq)) } catch (err) {}
          playTaskEndSound()
          if (d.turn !== null && d.amount !== null) {
            showCostBubble(Number(d.amount))
          }
        }
      })
      .catch(function () {})
  } catch (err) {}
}
setInterval(function () { pollLastTurn(); pollWaitState() }, 1000)
```

</details>

**依据 8 · 源码核查**：[assets/whale-widget.js:18770-18782](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/assets/whale-widget.js#L18770-L18782)

开关检查与气泡队列

<details>
<summary>查看原文（13行）</summary>

```text
function showCostBubble(amount) {
  if (!bubbleOn || !turnCostOn) return
  // v778：②区「冒泡提示」勾选框（events.turnCost.bubbleOn）以前**只写不读** —— 取消勾选照样弹。
  //   同类问题（"控件有值、没有消费方"）与本次修的音量滑块同源，一并接上：
  //   缺省（未设置/旧数据）= 照常冒泡，只有**显式**取消勾选才不弹 ⇒ 老用户行为不变。
  try {
    var tcCfg = soundEventCfg('turnCost') || {}
    if (tcCfg.bubbleOn === false) return
  } catch (err) {}
  // 进入系统泡泡队列(等级3):若同批有预警/预算,则排在它们之后展示
  // v851：带上"每轮消耗提示"自己的框（空 = 跟随保底）
  whaleSysPush({ kind: 'cost', amount: amount, frameId: sysFrameIdOf('cost'), rank: 3 })
}
```

</details>

#### 缺口

- 未验证各模型价格、宿主用量字段和提示顺序。
  **影响**：当轮估价不能作为实际交易记录。
  **进一步探讨**：在单会话中逐轮记录用量、时段、序号和气泡，再用双会话对照归属。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 只用一个账户时，常驻提示值得试用吗？

**研究主题**：场景与需求、采用判断、效果与总成本

#### 完整回答

可以限于个人单账户、单会话串行任务试用，把最近余额和当轮估价当作少切后台的提示。余额刷新会检查预警，开启后只有正余额且不高于阈值才触发该低余额分支，恢复到阈值之上会重置。日用量预算另由金额条件判断。点击可收起费用、预警或等待提示，普通气泡能推进序列，收起提示不代表已经处理宿主任务。这比每轮主动切页更便于观察，但不是强制预算控制。先对照刷新时间和单轮用量，再开提示，记录错配、遗漏和核对工时。若有共享用量、充值抵消、陈旧数据或提示错位，应关闭气泡并回供应商明细复核。

#### 证据与依据

**依据 1 · 源码核查**：[assets/whale-widget.js:19238-19239](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/assets/whale-widget.js#L19238-L19239)

手动刷新入口

```text
  fetch(BALANCE_URL + (manual ? '?refresh=1' : ''), { cache: 'no-store', signal: ctrl ? ctrl.signal : undefined })
    .then(function (r) { return r.json() })
```

**依据 2 · 源码核查**：[assets/whale-widget.js:19255-19266](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/assets/whale-widget.js#L19255-L19266)

来源标签和预警调用

<details>
<summary>查看原文（12行）</summary>

```text
        state.usageLabel = data.usageLabel || '本地估算'
        if (data.stale) state.usageLabel += ' · 余额未刷新'
        state.isPeak = !!data.isPeak
  // v790（用户要求）：菜单底部那行版本小字（宿主下发 versionLabel；老宿主没有就退回 version）
  // v794：宿主现在**成功失败都带** versionLabel ⇒ 余额失败也不会让版号空着
  setVersionLabel(data.versionLabel || data.version)
        state.peakNextChangeAt = isFinite(Number(data.peakNextChangeAt)) ? Number(data.peakNextChangeAt) : null
        state.peakHolidays = Array.isArray(data.peakHolidays) ? data.peakHolidays : null
        checkUsageAlerts(nb, state.todayUsage)
        if (changed && !currencyChanged) {
          if (!manual) {
            showBubble()
```

</details>

**依据 3 · 源码核查**：[assets/whale-widget.js:6839-6858](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/assets/whale-widget.js#L6839-L6858)

正余额门槛、重置及预算分支

<details>
<summary>查看原文（20行）</summary>

```text
function checkUsageAlerts(balance, todayUsage) {
  try {
    if (!usageSet) return
    var a = usageSet.alert
    if (a && a.on) {
      var below = Number(a.below)
      if (isFinite(below) && typeof balance === 'number' && balance > 0 && balance <= below) {
        if (!usageAlertBelowFired) {
          usageAlertBelowFired = true
          showUsagePopup('余额预警', usageRemindLinesOf(a, true), below, null, 2, a)
        }
      } else if (typeof balance === 'number' && balance > below) {
        usageAlertBelowFired = false
      }
    }
    var b = usageSet.budget
    if (b && b.on) {
      var amt = Number(b.amount)
      if (isFinite(amt) && amt > 0 && typeof todayUsage === 'number' && todayUsage >= amt) {
        var key = usageTodayKeyStr() + ':' + String(amt)
```

</details>

**依据 4 · 源码核查**：[assets/whale-widget.js:18735-18747](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/assets/whale-widget.js#L18735-L18747)

点击处理不同提示

<details>
<summary>查看原文（13行）</summary>

```text
function bubbleNext() {
  try {
    if (!bubbleShown) return
    if (bubbleScene && bubbleScene.kind === 'cost') { hideCostBubble(); return }
    if (bubbleScene && bubbleScene.kind === 'alert') { hideUsageAlertBubble(); return }
    // v777：等待交互泡泡**可以点掉**（用户反馈「无法点击关闭」）。原来的实现在这里是 `return`
    //（设计意图是"别让误点把'正在等待你回答'收掉"），但真机上用户就是想把它点掉 ⇒ 改成：
    // 点泡泡 = 收起，并记住"这条挂起已被点掉"，pollWaitState 不再自动弹回（回答/批准或下一次新挂起照常）。
    if (bubbleScene && bubbleScene.kind === 'wait') { dismissWaitBubble(); return }
    // v761（#161 C5）曾在此处"等待交互泡泡点它不关"（必须等被回答/批准）——
    // v777 按用户反馈改成"可点关"，语义与实现见上面的 dismissWaitBubble()；这里不再拦截。
    if (bubbleRoundOn && bubbleSeqIdx < bubbleSeq.length) { bubbleShowSeqNext(); return }
    hideBubble()
```

</details>

**依据 5 · 源码核查**：[assets/whale-widget.js:19455-19459](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/assets/whale-widget.js#L19455-L19459)

关闭当轮提示时收起气泡

```text
  turnCostOn = !!v
  turnCostToggle.checked = turnCostOn
  turnCostCloseInput.disabled = !turnCostOn
  saveConfig()
  if (!turnCostOn) hideCostBubble()
```

#### 缺口

- 没有实际用户切页次数或漏报数据。
  **影响**：只支持可撤销试用，不足以依赖提醒设限。
  **进一步探讨**：比较开关前后切页次数和每次核验耗时，逐轮对照已知事件。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

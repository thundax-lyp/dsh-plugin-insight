# DeepSeek 余额小鲸鱼

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[eba73e9](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/tree/eba73e9bab96179bab2fa500319a7642218eb21d)

<!-- BEGIN META -->
[![GitHub ★ 7,668](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=7%2C668&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget) [![npm 30d 169,889](https://img.shields.io/static/v1?label=npm+30d&message=169%2C889&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-whale-widget) [![最新发布 2026-10-11](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-10-11&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-whale-widget)
<!-- END META -->

> **功能**：在 DSH 页面显示账户余额、今日已用和轮次消耗提示，支持调整观测账本。

> **亮点**：把余额和调整提示带入页面，单独观测到的充值能被标出供复核。[Q02](#research-q02)

> **主要限制**：采样间充值可能抵消费用，同币种账本的窗口合并也无法判断实际资金归属。[Q03](#research-q03)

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
  - [Q01 · 页面有余额是否表示账本同步成功？](#detail-section-11)
  - [Q02 · 按日记账怎样处理同一期间的充值与扣费？](#detail-section-12)
  - [Q03 · 换账户后合计能覆盖多少消费？](#detail-section-13)
  - [Q04 · 如何检验提示是否减少误读？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH 长时间工作时，可随手查看余额变化和轮次提示。[Q04](#research-q04)

直接查看平台流水可以核对具体交易，但需要离开工作界面。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 余额挂件 | 随时查看变化 | 可能显示缓存 |
| 日账校正 | 纳入已核对的调整 | 需要外部流水 |
| 轮次提示 | 提醒任务结束时的金额 | 未验证归属 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 网页及连接服务 | 必需 | 脚本和路由 | 页面可加载但查询失败 |
| 余额查询权限 | 内置查询必需 | 获取金额 | 结果可能过期 |
| 可写数据目录 | 连续观测必需 | 保存账本 | 余额与已用量可能不同步 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 确认单一账户和币种 | 保留独立流水 |
| 加载 | 在测试页面检查挂件 | 核对刷新时间 |
| 试读 | 对照余额和新增观测 | 写入失败暂停引用 |
| 验收 | 逐项核对充值与重叠 | 无法解释时回查平台 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次使用 | 查询与存储资源 | 检查宿主环境 | 接口费用未核实 |
| 持续使用 | 刷新和账本占用 | 核对充值 | 请求量未测 |
| 失败恢复 | 重新查询资源 | 比对原始流水 | 空档可能不可还原 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 查看余额 | 支持旧缓存提示 | 实时准确性 |
| 日汇总 | 按窗口合并 | 混合交易归属 |

> **思考**：采样间充值可能抵消费用，同币种账本的窗口合并也无法判断实际资金归属。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把余额和调整提示带入页面，单独观测到的充值能被标出供复核。[Q02](#research-q02)

缓存与账本隔离让查询成功时仍能显示余额，但前端应同时提醒持久化状态，便于区分两种失败。

<a id="detail-section-5"></a>

### 1.4 主要限制

采样间充值可能抵消费用，同币种账本的窗口合并也无法判断实际资金归属。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先在单账户下对照一个完整观察日。若出现旧余额或写账异常，停止采用汇总数字，保留平台流水。[Q01](#research-q01)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

余额展示和校正逻辑有源码依据。实际误差及新增提示效果未测。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、assets/whale-widget.js、lib/accounting.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查内置账户查询、账本、页面和轮次提示入口。未核查所有供应商、轮次定价或实际到账。
- 下一步：用固定交易表分别测试采样中断、混合交易和换账窗口。

**分析版本**

- **仓库**：[MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget)
- **版本号**：0.4.3（[固定提交 eba73e9](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/tree/eba73e9bab96179bab2fa500319a7642218eb21d)）
- **版本日期**：2026-12-15（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可在汇总旁标出最长空档和待核对账本数，检验读者能否更准确地区分观察值与流水。[Q04](#research-q04)

用固定交易表分别测试采样中断、混合交易和换账窗口。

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

[![Issue 未关闭 133](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=133&color=737b86&logo=github)](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 19](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=19&color=737b86&logo=github)](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/issues?q=is%3Aissue+created%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z) [![近30天关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-17T10%3A54%3A07.468Z..2026-12-17T10%3A54%3A07.468Z)



统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：挂件的今日已用能在多大程度上解释账户变化？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 页面有余额是否表示账本同步成功？

**研究主题**：功能与机制、依赖、兼容与流程、工程质量与复用

#### 完整回答

挂件先登记桌面页面的脚本注入，再等待网页、凭据与连接服务。网页还通过首页插入脚本标签。脚本能出现和余额接口已可用是两件事。内置查询从宿主取得凭据，解析返回的余额项。前端手动刷新会要求刷新，但服务端仍可复用正在进行的请求。

服务端把记账和显示分开。写账失败而旧账仍能读取时，响应可同时包含新余额、旧统计和写账错误。若读取也失败则走错误分支。暂时取数失败时可返回旧缓存，前端为这种情况加未刷新提示。这里的成功渲染分支并未同时核对写账错误，所以看到数字后仍要检查账本。模块还尝试改变 Node 的默认地址解析顺序，接入共享宿主前要评估同进程影响。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:31-34](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/package.json#L31-L34)

声明补丁。

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
```

**依据 2 · 源码核查**：[cordis.patch.yml:13-15](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/cordis.patch.yml#L13-L15)

挂载根组件。

```text
- insert:
    - id: dsh-whale-widget
      name: dsh-whale-widget
```

**依据 3 · 源码核查**：[lib/index.js:16-16](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L16-L16)

设置默认解析顺序。

```text
try { dns.setDefaultResultOrder('ipv4first') } catch (err) {}
```

**依据 4 · 源码核查**：[lib/index.js:766-780](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L766-L780)

先注册注入后等待服务。

<details>
<summary>查看原文（15行）</summary>

```text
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

**依据 5 · 源码核查**：[lib/index.js:4951-4968](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L4951-L4968)

网页资源与首页标签。

<details>
<summary>查看原文（18行）</summary>

```text
          disposers.push(registerRoute({
      kind: 'exact',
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

**依据 6 · 源码核查**：[lib/index.js:1354-1359](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L1354-L1359)

通过宿主解析凭据。

```text
      for (let attempt = 0; attempt < 2; attempt++) {
        try {
          cred = await ctx.credentials.resolve('DEEPSEEK_API_KEY')
          credErr = null
          break
        } catch (err) {
```

**依据 7 · 源码核查**：[lib/index.js:1398-1411](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L1398-L1411)

检查接口结构。

<details>
<summary>查看原文（14行）</summary>

```text
        let data
        try {
          data = await res.json()
        } catch (err) {
          return { ok: false, code: 'PARSE', error: '余额接口返回不是合法 JSON' }
        }
        const info = pickBalanceInfo(data && data.balance_infos)
        if (!info || info.total_balance === undefined || !Number.isFinite(Number(info.total_balance))) {
          return { ok: false, code: 'SHAPE', error: '余额接口返回结构异常' }
        }
        const numOr = (x) => { const n = Number(x); return Number.isFinite(n) ? n : null }
        return {
          ok: true,
          totalBalance: Number(info.total_balance),
```

</details>

**依据 8 · 源码核查**：[lib/index.js:3648-3653](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L3648-L3653)

刷新参数进入余额处理。

```text
      path: '/dsh-whale/balance.json',
      handler: async (req, res) => {
        const t0 = Date.now()
        try {
          const refresh = new URL(req.url || '/', 'http://localhost').searchParams.get('refresh') === '1'
          const payload = await getBalance(refresh)
```

**依据 9 · 源码核查**：[lib/index.js:3186-3194](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L3186-L3194)

缓存与并发复用。

```text
    function getBalance(force = false) {
      const now = Date.now()
      if (!force && balanceCache && now - balanceCache.at < BALANCE_TTL_MS) {
        return Promise.resolve(publicBalance(balanceCache.payload))
      }
      if (balanceInFlight) return balanceInFlight
      balanceInFlight = fetchBalance()
        .then((payload) => {
          if (payload.ok) {
```

**依据 10 · 源码核查**：[lib/index.js:3201-3224](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L3201-L3224)

区分读写失败与旧缓存。

<details>
<summary>查看原文（24行）</summary>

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
          return publicBalance(payload)
        })
        .catch((err) => ({
          ok: false, code: 'ERROR',
          error: '余额服务异常: ' + String((err && err.message) || err).slice(0, 200),
        }))
```

</details>

**依据 11 · 源码核查**：[assets/whale-widget.js:19238-19256](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/assets/whale-widget.js#L19238-L19256)

界面读取余额、日用量及过期提示。

<details>
<summary>查看原文（19行）</summary>

```text
  fetch(BALANCE_URL + (manual ? '?refresh=1' : ''), { cache: 'no-store', signal: ctrl ? ctrl.signal : undefined })
    .then(function (r) { return r.json() })
    .then(function (data) {
      if (data && data.ok) {
        var nb = Number(data.totalBalance)
        var nc = String(data.currency || 'CNY')
        var changed = state.balance !== null && (nb !== state.balance || nc !== state.currency)
        var currencyChanged = state.currency !== null && nc !== state.currency
        state.balance = nb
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
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 按日记账怎样处理同一期间的充值与扣费？

**研究主题**：功能与机制、缺陷与关键质疑、贡献与相对优势

#### 完整回答

金额按一亿倍取整并检查范围，按账户标识和币种分账。每本账忽略时间未递增的观测，新的一天先建立起点，随后分别累计下降与上升。相较只用开盘余额减去现值，这能保留单独观测到的充值，并在新增上升后提示核对。

假设余额从 100 到 95，中途先充 10 再用 15，与只用 5 的两个端点相同。若没有中间样本，累计下降只能看到 5，也不会因这次隐藏的充值触发上升提示。手工校正要求当日记录和匹配的修订号，非重置还要确认调整。用起点加到账、减其他扣减和期末余额，保存后清缓存。该计算仍依赖用户另查完整流水。

#### 证据与依据

**依据 1 · 源码核查**：[lib/accounting.mjs:4-10](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L4-L10)

整数金额单位。

```text
const SCALE = 100000000

export function moneyUnits(value) {
  const n = Number(value)
  const units = Math.round(n * SCALE)
  if (!Number.isFinite(n) || !Number.isSafeInteger(units)) throw new Error('金额无效或超出可记账范围')
  return units
```

**依据 2 · 源码核查**：[lib/index.js:3158-3163](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L3158-L3163)

观测与写入。

```text
    function recordLedgerUsage(currentBalance, currency, scope, at) {
      const led = readUsageLedger()
      observeBalance(led, { balance: currentBalance, currency, scope, at })
      pruneLedgerUsage(led)
      if (!writeUsageLedger(led)) throw new Error('账本保存失败，请检查 DSH 数据目录写入权限')
      return led
```

**依据 3 · 源码核查**：[lib/accounting.mjs:149-153](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L149-L153)

账本键。

```text
  const currency = String(snapshot.currency || 'CNY').toUpperCase()
  if (!/^[A-Z]{3}$/.test(currency)) throw new Error('余额币种无效')
  const scope = String(snapshot.scope || 'default')
  if (!/^[a-zA-Z0-9_-]{1,80}$/.test(scope)) throw new Error('账户标识无效')
  const context = scope + '-' + currency
```

**依据 4 · 源码核查**：[lib/accounting.mjs:165-182](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L165-L182)

时间过滤、起点与差额。

<details>
<summary>查看原文（18行）</summary>

```text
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
  }
  book.lastAt = at
```

</details>

**依据 5 · 源码核查**：[lib/accounting.mjs:113-116](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L113-L116)

校正后的新增下降。

```text
function observedAmount(day) {
  const c = day.correction
  return (c ? c.amountUnits + day.debitUnits - c.debitUnits : day.debitUnits) / SCALE
}
```

**依据 6 · 源码核查**：[lib/accounting.mjs:123-135](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L123-L135)

待核对标签。

<details>
<summary>查看原文（13行）</summary>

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
```

</details>

**依据 7 · 源码核查**：[lib/accounting.mjs:207-226](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L207-L226)

校正检查与公式。

<details>
<summary>查看原文（20行）</summary>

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
```

</details>

**依据 8 · 源码核查**：[lib/index.js:4098-4104](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L4098-L4104)

持久化后清除缓存。

```text
            const led = readUsageLedger()
            const summary = reconcileBalance(led, input)
            if (!writeUsageLedger(led)) throw new Error('校正保存失败，请检查 DSH 数据目录写入权限')
            balanceCache = null
            res.writeHead(200, JSON_HEADERS)
            res.end(JSON.stringify({ ok: true, summary }))
            return
```

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 换账户后合计能覆盖多少消费？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

活动账本有记录时，日汇总挑出同币种历史账本。与活动窗口有正长度重叠的历史量参与取最大值，其余累加。这样可降低一次换凭据造成的重复统计，但比较基准是活动窗口。假设活动记录在下午，两个上午历史窗口彼此重叠，它们仍可分别进入加和；若它们来自同一资金来源，可能多算。反过来，独立账户同时花费而取最大值又可能少算。

合并后按最早和最晚观测判断日边界缺口，当日还没结束时不检查尾部。即使首尾齐全，中间离线仍可能遗漏充值和消费。余额接口同时给出日汇总金额和当前账本校正信息，核验时要先分清两者范围。

#### 证据与依据

**依据 1 · 源码核查**：[lib/accounting.mjs:289-311](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L289-L311)

活动记录存在时的合并与首尾重算。

<details>
<summary>查看原文（23行）</summary>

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
    }
```

</details>

**依据 2 · 源码核查**：[lib/accounting.mjs:262-282](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L262-L282)

逐项和原窗口比较，重叠取最大，其余加和。

<details>
<summary>查看原文（21行）</summary>

```text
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
```

</details>

**依据 3 · 源码核查**：[lib/accounting.mjs:39-50](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L39-L50)

按东八区首尾判断。

<details>
<summary>查看原文（12行）</summary>

```text
function partialDayOf(day, row, now) {
  try {
    const start = Date.parse(String(day) + 'T00:00:00+08:00')
    if (!Number.isFinite(start)) return true
    const end = start + 86400000
    const first = Number(row && row.firstAt)
    const last = Number(row && row.lastAt)
    if (!Number.isFinite(first) || !Number.isFinite(last)) return true
    const beforeGap = first - start
    const afterGap = Number(now) >= end ? (end - last) : 0
    return beforeGap > PARTIAL_GAP_MS || afterGap > PARTIAL_GAP_MS
  } catch (err) { return true }
```

</details>

**依据 4 · 源码核查**：[lib/index.js:3170-3183](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L3170-L3183)

汇总与当前账本分开返回。

<details>
<summary>查看原文（14行）</summary>

```text
    function publicBalance(payload) {
      const { accountTag, ...visible } = payload
      const led = readUsageLedger()
      const summary = daySummary(led, todayKey())
      const nowSec = Math.floor(Date.now() / 1000)
      return {
        ...visible, version: '0.4.3', versionLabel: VERSION_LABEL, isPeak: isPeakTime(nowSec),
        // 峰谷切换点与节假日清单：前端倒计时要与宿主同源（否则法定节假日会算错切换点）
        peakNextChangeAt: nextPeakChangeAt(nowSec),
        peakHolidays: HOLIDAY_VALLEY_LIST,
        todayUsage: summary.amount, todayUsageCurrency: summary.currency,
        usageSource: summary.source, usageLabel: summary.label, usageMode: 'ledger',
        accounting: balanceSummary(led, todayKey()),
      }
```

</details>

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何检验提示是否减少误读？

**研究主题**：场景与需求、采用判断、新假设与验证、效果与总成本

#### 完整回答

适合在 DSH 中频繁切换任务、只想留意余额变化的人。每轮提示按序号决定是否弹出，不能据此证明扣款唯一归属于该轮。共享账户或需要按项目报销的团队应回到正式流水，不能拿挂件直接分摊。首次要确认账户和数据目录，日常有请求、保存和核对负担，发生异常还需重建观测区间。

可试验加入最长采样空档和未确认账本数量。将充值抵消、同币种重叠、跨日离线的固定样例分别交给现有标签和附加提示的读者，统计把估算当完整流水的次数与每次核对耗时。若误读没有减少或额外提示使核验更慢，保留简单标签并改用流水比对。

#### 证据与依据

**依据 1 · 源码核查**：[assets/whale-widget.js:22304-22311](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/assets/whale-widget.js#L22304-L22311)

新序号触发轮次提示。

```text
        if (d.seq > lastCostSeq) {
          lastCostSeq = d.seq
          try { localStorage.setItem('dshw-last-seq', String(lastCostSeq)) } catch (err) {}
          playTaskEndSound()
          if (d.turn !== null && d.amount !== null) {
            showCostBubble(Number(d.amount))
          }
        }
```

**依据 2 · 源码核查**：[lib/accounting.mjs:39-49](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/accounting.mjs#L39-L49)

现有首尾判据缺少内部间隔。

<details>
<summary>查看原文（11行）</summary>

```text
function partialDayOf(day, row, now) {
  try {
    const start = Date.parse(String(day) + 'T00:00:00+08:00')
    if (!Number.isFinite(start)) return true
    const end = start + 86400000
    const first = Number(row && row.firstAt)
    const last = Number(row && row.lastAt)
    if (!Number.isFinite(first) || !Number.isFinite(last)) return true
    const beforeGap = first - start
    const afterGap = Number(now) >= end ? (end - last) : 0
    return beforeGap > PARTIAL_GAP_MS || afterGap > PARTIAL_GAP_MS
```

</details>

**依据 3 · 源码核查**：[lib/index.js:3160-3163](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget/blob/eba73e9bab96179bab2fa500319a7642218eb21d/lib/index.js#L3160-L3163)

账本写权限要求。

```text
      observeBalance(led, { balance: currentBalance, currency, scope, at })
      pruneLedgerUsage(led)
      if (!writeUsageLedger(led)) throw new Error('账本保存失败，请检查 DSH 数据目录写入权限')
      return led
```

#### 缺口

- 缺少多账户与离线条件下的独立流水对照。
  **影响**：无法确认误差分布或省下的核对时间。
  **进一步探讨**：按同币种、重叠范围、充值时点分组比较。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

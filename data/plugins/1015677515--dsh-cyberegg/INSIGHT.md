# 赛博鸡蛋查询

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[7b5dbb1](https://github.com/1015677515/dsh-cyberegg/tree/7b5dbb16e624aa4a38389f40c83968715d5e0fc3)

<!-- BEGIN META -->
[![GitHub ★ 44](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=44&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/1015677515/dsh-cyberegg) [![npm 30d 5,015](https://img.shields.io/static/v1?label=npm+30d&message=5%2C015&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cyberegg) [![最新发布 2026-12-08](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-08&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-cyberegg)
<!-- END META -->

> **功能**：在 DSH 侧栏汇总多平台额度与每日领取状态，部分平台支持手动签到并回读余额。

> **亮点**：在同一页面区分余额与百分比，并给手动操作增加前后读数对照。[Q02](#research-q02) [Q03](#research-q03)

> **主要限制**：绿色可能只代表部分账号已办，回读差值也未必完全来自本次操作。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 经常切换多个额度页面的人，打开面板就能看到实时余额吗？](#detail-section-11)
  - [Q02 · 一行变绿是否代表该平台所有账号都收到积分？](#detail-section-12)
  - [Q03 · 手动操作后如何避免重复处理？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同时使用多家平台的人需要知道哪些账号今天仍待核对。

逐个平台查询可以直接查看官方明细，来回切换次数较多。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 界面 | 汇总额度 | 需核对账号 |
| Host 路由 | 辅助查询和存储 | 应确认诊断留存 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 网页服务与侧栏 | 必需 | 挂载页面 | 无法完整展示 |
| 相应平台已有接入 | 按平台需要 | 读取状态 | 回原平台核验 |
| 本机客户端 | 部分平台 | 打开应用 | 需用户另行操作 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 打开 | 确认目标账号 | 核对刷新时间 |
| 查看 | 分清积分和百分比 | 逐个查未确认项 |
| 复核 | 用户按需操作后查明细 | 结果未知勿重复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 接入 | 依赖组件费用未知 | 确认接入和留存 | 耗时未测 |
| 查看 | 刷新流量未知 | 核对陈旧状态 | 受间隔影响 |
| 异常 | 重复请求成本未知 | 回平台核查 | 结算延迟未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 汇总 | 可区分未知和已办 | 各平台实际准确度 |
| 回读 | 可比较前后余额 | 增量来源 |

> **思考**：绿色可能只代表部分账号已办，回读差值也未必完全来自本次操作。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在同一页面区分余额与百分比，并给手动操作增加前后读数对照。[Q02](#research-q02) [Q03](#research-q03)

刷新受折叠和间隔影响，操作回读有时间上限，陈旧信息需要人工判断。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

绿色可能只代表部分账号已办，回读差值也未必完全来自本次操作。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先只查看自有账号，若状态冲突或诊断留存不明，改回平台明细核对。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核对界面和回读代码，未登录平台或发起签到。

- 已检查：作者 README、包清单、源码路径 README.md、index.js、client.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：限面板汇总及手动操作的结果处理，不评价平台奖励规则。
- 下一步：以脱敏多账号样例逐个核对读数来源和待确认数量。

**分析版本**

- **仓库**：[1015677515/dsh-cyberegg](https://github.com/1015677515/dsh-cyberegg)
- **版本号**：0.1.8（[固定提交 7b5dbb1](https://github.com/1015677515/dsh-cyberegg/tree/7b5dbb16e624aa4a38389f40c83968715d5e0fc3)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

按账号标明判定来源和时间，检查误判与重复操作是否减少。[Q03](#research-q03)

以脱敏多账号样例逐个核对读数来源和待确认数量。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 2 | 367 | — | — | 9357 |
| .js | source | 2 | 3705 | 2877 | 752 | — |
| .mjs | test | 1 | 110 | 82 | 15 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/1015677515/dsh-cyberegg/issues?q=is%3Aissue+is%3Aopen)

暂未获取：近30天新建、近30天关闭。

统计日期：2026-12-17。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：跨平台查看每日额度时，哪些标志能支持已到账判断？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 经常切换多个额度页面的人，打开面板就能看到实时余额吗？

**研究主题**：场景与需求、依赖、兼容与流程、功能与机制

#### 完整回答

客户端把图标和主页面分别注册到侧栏和主区域，宿主在网页服务可用时挂载查询、存储与启动等路由。各平台还需已有的可用接入。定时器每分钟检查一次，跳过间隔为零、隐藏、折叠和没有时间戳的条目。读数可能停在上次刷新，使用前应逐行查看状态。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:13-25](https://github.com/1015677515/dsh-cyberegg/blob/7b5dbb16e624aa4a38389f40c83968715d5e0fc3/README.md#L13-L25)

作者说明查询与各类动作

<details>
<summary>查看原文（13行）</summary>

```text
装进 DeepSeek Harness 之后，侧栏多一个图标，点开是一张表：每行一个平台，显示**剩余积分 / 今天签到没有 / 一个手动签到按钮**。豆包那行是例外：它没有「签到」这回事，行尾按钮是「**打开豆包**」，点了会启动本机豆包客户端（签到在那边做）。

它**不自己发明数字**。每个平台的数值都读自该平台已有的插件或本机 App 自己写下的记录——所以面板上的数和你打开那个 App 看到的数应该一致。

### 明确边界（请先读这段）

| 它做 | 它不做 |
|---|---|
| 读各平台已经存好的余额与签到状态 | ❌ 不弹任何登录/授权界面 |
| 你点「签到」时，调该平台已经存在的签到接口 | ❌ 不自动签到（自动签到交给各插件自己的功能） |
| 展示签到前后余额变化，只有真的涨了才算成功 | ❌ 不保存、不转发任何 token / cookie |
| 记录你自己设的刷新间隔、排序、折叠、隐藏 | ❌ 不改上游账号的任何设置 |
| 豆包行：只读额度；按钮**启动本机豆包客户端**（签到在客户端里做） | ❌ 不代签豆包、不碰豆包对话 |
```

</details>

**依据 2 · 源码核查**：[index.js:594-610](https://github.com/1015677515/dsh-cyberegg/blob/7b5dbb16e624aa4a38389f40c83968715d5e0fc3/index.js#L594-L610)

宿主服务及清理

<details>
<summary>查看原文（17行）</summary>

```text
export function apply(ctx) {
  ctx.inject(['webServer'], (host) => {
    const server = host.webServer || (host.get && host.get('webServer'))
    if (!server) return
    host.effect(() => {
      const offLingxi = server.register({ kind: 'exact', path: ROUTE, handler })
      const offMobileclaw = server.register({ kind: 'exact', path: MC_ROUTE, handler: mobileclawHandler })
      const offMascot = server.register({ kind: 'exact', path: MASCOT_ROUTE, handler: mascotHandler })
      const offStore = server.register({ kind: 'exact', path: STORE_ROUTE, handler: storeHandler })
      const offLaunch = server.register({ kind: 'exact', path: LAUNCH_ROUTE, handler: launchHandler })
      return () => {
        offLingxi()
        offMobileclaw()
        offMascot()
        offStore()
        offLaunch()
      }
```

</details>

**依据 3 · 源码核查**：[client.js:3071-3087](https://github.com/1015677515/dsh-cyberegg/blob/7b5dbb16e624aa4a38389f40c83968715d5e0fc3/client.js#L3071-L3087)

界面入口

<details>
<summary>查看原文（17行）</summary>

```text
      ctx.slots.inject('sidebar.panellist', () =>
        ctx.slots.register({
          name: 'sidebar.panellist',
          id: PANEL_ID,
          order: 60,
          label: () => t('tabLabel'),
          locale: namespace,
        }, PanelIcon),
      )
      ctx.slots.inject('main', () =>
        ctx.slots.register({
          name: 'main',
          key: PANEL_ID,
          locale: namespace,
          inject: () => ({ t, backToConversation }),
        }, DashboardPage),
      )
```

</details>

**依据 4 · 源码核查**：[client.js:2745-2758](https://github.com/1015677515/dsh-cyberegg/blob/7b5dbb16e624aa4a38389f40c83968715d5e0fc3/client.js#L2745-L2758)

定时检查条件

<details>
<summary>查看原文（14行）</summary>

```text
      useEffect(() => {
        const timer = setInterval(() => {
          for (const id of order) {
            const gap = intervalOf(id)
            if (gap === 0) continue
            if (prefs.hidden[id] === true) continue
            if (prefs.collapsed[id] === true) continue
            const state = platforms[id]
            if (!state.at) continue
            if (Date.now() - state.at >= gap) refresh(id)
          }
        }, 60000)
        return () => clearInterval(timer)
      }, [order, platforms, intervalOf, refresh, prefs.collapsed, prefs.hidden])
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 一行变绿是否代表该平台所有账号都收到积分？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

在非错误和加载状态下，只要一个活跃账号被判已办就可能显示绿色。余额正增量、当日发放时间、已领取记录和平台确认都可能满足条件。顶部按账号计算，排除部分无需每日领取的类别，并单独处理证据不足的情况。只给窗口剩余百分比的条目用文字显示，不应把不同平台的数字总和解释为可互换额度。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:687-699](https://github.com/1015677515/dsh-cyberegg/blob/7b5dbb16e624aa4a38389f40c83968715d5e0fc3/client.js#L687-L699)

已办的多种来源

<details>
<summary>查看原文（13行）</summary>

```text
    function isRowDone(row, seed, ledger, history, auto) {
      const move = dailyMoveOf(history, seed.id, ledger, row.accountId)
      if (typeof move.delta === 'number' && move.delta > 0) return true
      // Evidence 1b: the daily pack itself says it was handed out today. This is
      // the only source that works on the first run of a fresh install, after the
      // baseline was wiped, or when the claim happened on the vendor's website.
      if (typeof row.dailyGrantedMs === 'number' && dayKeyOf(row.dailyGrantedMs) === todayKey()) return true
      const local = ledgerEntryOf(ledger, seed.id, row.accountId)
      if (local && local.outcome === 'already-claimed') return true
      if (row.statusKnown && row.checkedIn === true) return true
      if (providerCheckOf(seed, auto) === true) return true
      return false
    }
```

</details>

**依据 2 · 源码核查**：[client.js:2351-2375](https://github.com/1015677515/dsh-cyberegg/blob/7b5dbb16e624aa4a38389f40c83968715d5e0fc3/client.js#L2351-L2375)

摘要与圆点判据

<details>
<summary>查看原文（25行）</summary>

```text
      // 有些来源只给「窗口剩余百分比」，没有积分绝对值（豆包）。那一行不显示积分，
      // 直接把摘要摆进 pill；百分比一旦参与顶部合计就是一个假数字。
      const quotaSummary = activeAccounts.length === 1 && typeof activeAccounts[0].quotaText === 'string'
        ? activeAccounts[0].quotaText
        : undefined
      const checked = activeAccounts.filter(isDone).length
      const statusKnown = activeAccounts.some((row) =>
        row.statusKnown
        || Boolean(ledgerOf(row.accountId))
        || ((seed.claim === 'auto' || seed.claim === 'link') && typeof row.dailyRemaining === 'number')
      ) || providerChecked !== null
      const pending = seed.refreshHourUtc8 ? qoderBeforeRefresh(seed) : false
      // 绿点 = 「今天确实进账了」，不再要求 `statusKnown`。
      //
      // 原来的条件是 `statusKnown && checked === 全部账号`：一个平台只要上游不给
      // 「今天签没签」的布尔值（豆包、Raccoon 的部分场景），statusKnown 就是 false，
      // 圆点永远是黄的——哪怕余额刚涨过。`checked` 本身走的是 `isRowDone`，它认的是
      // 「余额真的增加了」或「上游明确说已签」，而余额比较已经用
      // `min(昨天 total, 今天 first)` 做基线，跨日过期冲抵新到账那种情况不会再判成 0。
      // 所以这里只需要看有没有账号被判定为「今天已办」。
      const dotColor =
        state.status === 'error' ? 'var(--dsw-alias-state-error-primary)'
        : state.status === 'loading' ? 'var(--dsw-alias-state-idle-primary)'
        : checked > 0 ? 'var(--dsw-alias-state-success-primary)'
        : 'var(--dsw-alias-state-warn-primary)'
```

</details>

**依据 3 · 源码核查**：[client.js:2766-2787](https://github.com/1015677515/dsh-cyberegg/blob/7b5dbb16e624aa4a38389f40c83968715d5e0fc3/client.js#L2766-L2787)

汇总口径

<details>
<summary>查看原文（22行）</summary>

```text
        for (const id of order) {
          if (prefs.hidden[id] === true) continue
          const state = platforms[id]
          if (!state || state.status === 'idle') continue
          const seed = PLATFORM_SEED.find((entry) => entry.id === id)
          if (!seed) continue
          // Everything that owes something today counts in the denominator —
          // manual buttons, web-page claims and automatic grants alike. Only
          // "nothing to claim" (`none`) and one-off rewards (`once`) stay out.
          // Leaving `auto` and `link` out was why the header could read 8/8 while
          // nine rows were on screen and Raccoon had not arrived.
          const counts = seed.claim !== 'once' && seed.claim !== 'none' && seed.claim !== 'app'
          for (const row of state.accounts || []) {
            if (typeof row.credit === 'number') credit += row.credit
            if (!counts || row.active === false) continue
            claimable++
            if (isRowDone(row, seed, ledger, history, auto)) {
              already++
            } else if (hasEvidenceOf(row, seed, ledger, history, auto)) {
              // Only a row we actually looked at can be called "not arrived".
              // A row with no evidence is 待确认, and listing it here would say
              // "missing" about something never observed.
```

</details>

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 手动操作后如何避免重复处理？

**研究主题**：采用判断、效果与总成本、贡献与相对优势、新假设与验证、缺陷与关键质疑

#### 完整回答

面板能省去逐个平台找入口，但手动签到会发出实际请求。它先读取余额，根据即时结果决定是否在有限时间内回读。回读差值可能混入消费和其他发放，不能确认时应回平台核对。部分原始回应还会截取后提交宿主用于诊断，使用前要确认留存范围。建议按账号标出证据来源与时间，对比只看圆点时的误判和重复点击次数。

#### 证据与依据

**依据 1 · 源码核查**：[client.js:2131-2148](https://github.com/1015677515/dsh-cyberegg/blob/7b5dbb16e624aa4a38389f40c83968715d5e0fc3/client.js#L2131-L2148)

读取、操作与诊断留存

<details>
<summary>查看原文（18行）</summary>

```text
      const claim = useCallback(async (id, account) => {
        const seed = PLATFORM_SEED.find((entry) => entry.id === id)
        if (!seed) return
        setPlatforms((current) => ({ ...current, [id]: { ...current[id], claiming: true, notice: '' } }))
        try {
          // Evidence, not trust: read the balance, claim, then keep re-reading
          // until the balance actually increases or the window closes. Only a
          // real increase proves the check-in — an "ok" reply from the claim
          // route alone does not, and a single guessed sleep either misses a
          // slow settlement or wastes the user's time waiting for a fast one.
          const beforeRead = await refresh(id, false, true)
          const before = creditOf(beforeRead, account)
          const result = await claimPlatform(seed, account)
          if (result && result.raw !== undefined && result.raw !== null) {
            try {
              persistToHost({ raw: { [id + ':claim']: JSON.stringify(result.raw).slice(0, 4000) } })
            } catch { /* diagnosis only */ }
          }
```

</details>

**依据 2 · 源码核查**：[client.js:2154-2168](https://github.com/1015677515/dsh-cyberegg/blob/7b5dbb16e624aa4a38389f40c83968715d5e0fc3/client.js#L2154-L2168)

有条件等待和比较

<details>
<summary>查看原文（15行）</summary>

```text
          const immediateOutcome = (result.rows && result.rows[0] && result.rows[0].kind) || 'unknown'
          const worthWaiting = immediateOutcome === 'claimed' || immediateOutcome === 'unknown'
          let after
          let delta
          if (worthWaiting) {
            const settleBy = Date.now() + CLAIM_SETTLE_TOTAL_MS
            while (Date.now() < settleBy) {
              await new Promise((resolve) => setTimeout(resolve, CLAIM_SETTLE_STEP_MS))
              const read = await refresh(id, false, true)
              after = creditOf(read, account)
              if (before === undefined || after === undefined) { delta = undefined; continue }
              delta = after - before
              if (delta > 0) break
            }
          }
```

</details>

**依据 3 · 作者声明**：[README.md:21-25](https://github.com/1015677515/dsh-cyberegg/blob/7b5dbb16e624aa4a38389f40c83968715d5e0fc3/README.md#L21-L25)

作者区分签到与启动客户端

```text
| 读各平台已经存好的余额与签到状态 | ❌ 不弹任何登录/授权界面 |
| 你点「签到」时，调该平台已经存在的签到接口 | ❌ 不自动签到（自动签到交给各插件自己的功能） |
| 展示签到前后余额变化，只有真的涨了才算成功 | ❌ 不保存、不转发任何 token / cookie |
| 记录你自己设的刷新间隔、排序、折叠、隐藏 | ❌ 不改上游账号的任何设置 |
| 豆包行：只读额度；按钮**启动本机豆包客户端**（签到在客户端里做） | ❌ 不代签豆包、不碰豆包对话 |
```

#### 缺口

- 未连接实际平台验证延迟和留存
  **影响**：不能保证准确或及时
  **进一步探讨**：以脱敏样例对照平台历史记录

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

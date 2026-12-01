# Bottom Info Bar

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[8c2136c](https://github.com/songoao25/dsh-bottom-info-bar/tree/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5)

<!-- BEGIN META -->
[![GitHub ★ 65](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=65&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/songoao25/dsh-bottom-info-bar) [![npm 30d 64,123](https://img.shields.io/static/v1?label=npm+30d&message=64%2C123&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bottom-info-bar) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bottom-info-bar)
<!-- END META -->

> **功能**：在 DSH 输入框下显示模型、提供商余额或额度及本地消费记录。

> **亮点**：[Q01](#research-q01) 将账户与模型入口集中。[Q02](#research-q02) 账本维护提供历史视图并处理部分并发。

> **主要限制**：[Q02](#research-q02) 本地记录覆盖不等于官方历史。[Q03](#research-q03) 自更新与读取不是同一权限。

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
  - [Q01 · 为何用户需在输入框旁看模型和账户信息？](#detail-section-11)
  - [Q02 · 账本并发改动究竟改善什么？](#detail-section-12)
  - [Q03 · 读取状态是否等于所有操作只读？](#detail-section-13)
  - [Q04 · 怎样衡量减少查账摩擦同时避免误读？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：频繁切换模型的人想确认下一次调用前的额度、价格和已记录用量。

使用宿主原生 usage 与提供商官方余额或账单。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 输入框条 | 查当前账户 | 核对来源单位 |
| 账本 | 区间用量 | 仅插件记录覆盖 |
| 自更新 | 管理版本 | 试查前核对开关 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与 Web | 必要 | 加载插件 | 用原生 |
| 现有账户或合成记录 | 相应显示 | 验证数字 | 用官方来源 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核对 | 比对同账户、单位与版本 | 对应再用 |
| 退出 | 关闭更新和信息栏 | 回官方页 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 配置和存储 | 核查数据 | 工时未知 |
| 持续 | 账户查询与账本读写 | 逐项核账 | 费用未知 |
| 恢复 | 原生和官方资料 | 诊断差异 | 未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 信息集中 | 入口与数据类型存在 | 人工节省 |
| 账本 | 有并发处理 | 完整性和稳定性待测 |

> **思考**：[Q02](#research-q02) 本地记录覆盖不等于官方历史。[Q03](#research-q03) 自更新与读取不是同一权限。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将账户与模型入口集中。[Q02](#research-q02) 账本维护提供历史视图并处理部分并发。

区分读写 SQLite 连接及迁移诊断，按 Host 与配置能力退化。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 本地记录覆盖不等于官方历史。[Q03](#research-q03) 自更新与读取不是同一权限。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 在临时 profile 先关闭自动更新，核对来源、单位和时间，出错回官方账单。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码支持 Host、UI 和账本更新，真实账务、移动端及恢复未测。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、src/host.js、src/client-bundle.js、README.md、src/ledger-store.js、src/self-update.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根包，覆盖账户显示、代表性账本更新与权限。
- 下一步：未安装、更新或发起账户请求。

**分析版本**

- **仓库**：[songoao25/dsh-bottom-info-bar](https://github.com/songoao25/dsh-bottom-info-bar)
- **版本号**：1.30.4（[固定提交 8c2136c](https://github.com/songoao25/dsh-bottom-info-bar/tree/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5)）
- **版本日期**：2026-11-30（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 用显式的来源和计数起点标识比较是否减少误读。

未安装、更新或发起账户请求。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 15 | 1382 | — | — | 17116 |
| .js | source | 27 | 43631 | 36944 | 5882 | — |
| .mjs | source | 4 | 1105 | 901 | 163 | — |
| .cjs | test | 26 | 8780 | 7541 | 899 | — |
| .mjs | test | 42 | 9240 | 7503 | 1298 | — |
| .js | test | 1 | 56 | 48 | 5 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/songoao25/dsh-bottom-info-bar/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=8&color=737b86&logo=github)](https://github.com/songoao25/dsh-bottom-info-bar/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/songoao25/dsh-bottom-info-bar/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH 输入框的账户和账本数据显示，区分实时资料、记录历史和自更新。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 为何用户需在输入框旁看模型和账户信息？

**研究主题**：场景与需求、功能与机制、贡献与相对优势、依赖、兼容与流程

#### 完整回答

经常切换模型的人希望在下一次调用前核对来源和消耗。根包在 Host 注册连接路由，客户端把信息栏插入 composer 并增加插件设置。作者说明账户显示按余额、订阅或云账单取一种解释；本地聚合是另一种资料。相比打开数个原生页面，入口集中可读，前提是同一会话、账户、币种和更新时间能对应。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:13-15](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/cordis.patch.yml#L13-L15)

根模块挂载。

```text
- insert:
    - id: bottom-info-bar
      name: 'dsh-bottom-info-bar'
```

**依据 2 · 源码核查**：[src/host.js:5637-5650](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/src/host.js#L5637-L5650)

Host 提供信息接口。

<details>
<summary>查看原文（14行）</summary>

```text
    ctx.inject(['connection', 'webServer'], function (webCtx) {
      webCtx.effect(function () {
        const dispose = webCtx.webServer.register({
          kind: 'prefix',
          path: ROUTE_PREFIX,
          handler: async function (req, res) {
            let method = '';
            try {
              const rejection = typeof webCtx.connection.requestRejection === 'function'
                ? webCtx.connection.requestRejection(req)
                : undefined;
              if (rejection !== undefined) {
                respond(res, rejection, { error: rejection === 401 ? 'authentication required' : 'request rejected' });
                return;
```

</details>

**依据 3 · 源码核查**：[src/client-bundle.js:4545-4556](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/src/client-bundle.js#L4545-L4556)

输入框和配置槽。

<details>
<summary>查看原文（12行）</summary>

```text
    slots.inject('conversation.composer.dock', function () {
      applyMode();
      return function () { if (occupantDispose) occupantDispose(); };
    });

    // 插件配置页与信息栏同一 bundle/生命周期；样式在插件页打开时复用。
    ctx.effect(function () {
      return bibSetInstallStyles();
    }, 'dsh-bottom-info-bar: plugin config styles');
    // Bundle 自己的配置页，键为本 bundle 的包名。卸载时随 slots.inject 一起撤销。
    slots.inject('plugins.bundle.config', function () {
      return slots.register(
```

</details>

**依据 4 · 作者声明**：[README.md:22-32](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/README.md#L22-L32)

作者说明余额、账单和 Go 形态。

<details>
<summary>查看原文（11行）</summary>

```text
## What it shows

The bar follows the active session and picks one of three readings per provider (mutually exclusive, nothing to switch by hand): **balance** shows the real balance from the provider's own API, **subscription quota** shows each quota window's remaining allowance with its reset countdown (an exhausted window stays visible at 0% instead of disappearing, flagged low), and **cloud billing** shows this month's real spend from the official billing API. On top of that come four spend tallies — this session, today, last 30 days, all time — plus extras such as time and custom text. All four come from the plugin's own ledger, which **starts counting when the plugin first runs**: calls made before that (or before you cleared the ledger) are not included, and hovering the spend writes out the exact start of the count. For the authoritative figure for a whole session, use the provider's own balance or bill. In balance mode, hovering the balance expands it into topped-up and granted balances, so gifted credit is never conflated with the money you paid in.

On **DSH 0.2.2 with the native activity/usage buttons**, the native line sits on top and the plugin's account information on the line below. Clicking any plugin field still switches between **Full** and **Compact** with the same height/fade animation: Full shows the native line, Compact collapses it. The native buttons keep their own click behavior and open Harness's details dialogs. Each of the two native buttons can be hidden separately from the plugin's settings page. The context ring keeps its existing details and plugin settings.

On **older hosts**, clicking the bar still switches between **Full** and **Compact**: Full keeps the legacy statistics row, Compact collapses it. Plugin fields remain identical in both modes. Compatibility is detected from the host's live extension entries, rather than a version string.

## DSH Go

Since v1.25.0, the bar and its settings page also adapt to **DSH Go**, the touch host for DeepSeek Harness — same package, no separate build, detected from the host's live layout signals rather than a version string. On the Go surface the account row becomes a card matched to the composer's material, the whole bar is a single touch target, and the details the desktop shows as hover tooltips open as an expandable details card instead, because touch has no hover. Wide Go windows gain two extra spend columns: today and the last 30 days.
```

</details>

#### 缺口

- 真实账户和移动端未验收
  **影响**：不能以 UI 名称断言数据准确
  **进一步探讨**：用已知 mock 余额核对会话归属与刷新

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 账本并发改动究竟改善什么？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

本地账本用 SQLite。写连接在打开后设置忙等待及日志方式；当前导出另起只读连接，并新增忙等待以减轻写端持锁时立即失败。它提高等待机会，不证明不会锁住或读取一定完整。归档迁移缺原摘要时有警告并保留原件。用户必须区分本地记录覆盖和提供商实际扣款，不能把本地累计当成历史官方账单。

#### 证据与依据

**依据 1 · 源码核查**：[src/ledger-store.js:159-174](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/src/ledger-store.js#L159-L174)

写连接与 SQLite 模式。

<details>
<summary>查看原文（16行）</summary>

```text
  const db = new DatabaseSync(file)
  const statements = new Map()
  const sql = text => { let s = statements.get(text); if (!s) { s = db.prepare(text); statements.set(text, s) } return s }
  const get = (text, ...args) => sql(text).get(...args)
  const run = (text, ...args) => sql(text).run(...args)
  function transaction(fn) { db.exec('BEGIN IMMEDIATE'); try { const value = fn(); db.exec('COMMIT'); return value } catch (err) { db.exec('ROLLBACK'); throw err } }
  function permissions() { for (const name of [file, file + '-wal', file + '-shm']) { if (existsSync(name)) chmodSync(name, 0o600) } }
  try {
    db.exec('PRAGMA busy_timeout=5000');
    if (get('PRAGMA user_version').user_version > 1) throw problem('This ledger needs a newer plugin version; no data has been changed.')
    db.exec(`PRAGMA busy_timeout=5000; PRAGMA cache_size=-8192; PRAGMA temp_store=FILE;
      PRAGMA journal_mode=WAL; PRAGMA synchronous=FULL; PRAGMA wal_autocheckpoint=256;
      CREATE TABLE IF NOT EXISTS meta(key TEXT PRIMARY KEY,value TEXT NOT NULL);
      CREATE TABLE IF NOT EXISTS records(seq INTEGER PRIMARY KEY,id TEXT NOT NULL UNIQUE,ts REAL NOT NULL,account TEXT NOT NULL,currency TEXT NOT NULL,cost REAL,offpeak REAL,folded INTEGER NOT NULL,payload TEXT NOT NULL);
      CREATE INDEX IF NOT EXISTS records_time ON records(ts);
      CREATE INDEX IF NOT EXISTS records_pending ON records(cost,seq);
```

</details>

**依据 2 · 源码核查**：[src/ledger-store.js:228-241](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/src/ledger-store.js#L228-L241)

归档缺摘要时警告。

<details>
<summary>查看原文（14行）</summary>

```text
      try {
        walkJsonFile(path, p => p.length === 1 && ['version', 'foldedUpTo'].includes(p[0]), (p, v) => { info[p[0]] = v }, '{', (p, c) => { if (p.length === 1 && ['foldedDayBuckets', 'foldedSessions', 'foldedAccountTotals'].includes(p[0])) info[p[0]] = c === '{' })
        if (info.version === 1 && info.foldedDayBuckets && info.foldedSessions && info.foldedAccountTotals && (info.foldedUpTo == null || (Number.isFinite(info.foldedUpTo) && info.foldedUpTo >= 0 && info.foldedUpTo <= Date.now() + DAY))) { summary = path; boundary = info.foldedUpTo; break }
      } catch (err) { if (!(err instanceof SyntaxError) && err.code !== 'BIB_LEDGER_INVALID_JSON') throw err }
    }
    if (summary) {
      walkJsonFile(summary, p => p.length === 2 && ['foldedDayBuckets', 'foldedSessions', 'foldedAccountTotals'].includes(p[0]), (p, v) => {
        if (p[0] === 'foldedDayBuckets') for (const [account, currencies] of Object.entries(v || {})) for (const [currency, b] of Object.entries(currencies || {})) addDay(p[1], hooks.safeKey(account), hooks.safeKey(currency), b)
        else if (p[0] === 'foldedSessions' && v && typeof v === 'object') addSession(hooks.safeKey(p[1]), { ...v, account: v.account == null ? '' : v.account })
        else if (p[0] === 'foldedAccountTotals') addAccount(hooks.safeKey(p[1]), Number(v) || 0)
      })
    } else if (existsSync(archive) && readdirSync(archive).some(name => name.endsWith('.jsonl'))) {
      warning = 'Archived records exist but the legacy spend summary is unavailable. Original files in usage-archive have been preserved.'
    }
```

</details>

**依据 3 · 源码核查**：[src/ledger-store.js:328-333](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/src/ledger-store.js#L328-L333)

导出读连接等待锁。

```text
      const reader = new DatabaseSync(file, { readOnly: true })
      try {
        // 导出读连接也须设 busy_timeout：写端事务/checkpoint 瞬间持锁时，
        // 默认超时为 0 会立刻报 database is locked（与测试夹具同根因）。
        reader.exec('PRAGMA busy_timeout=5000; PRAGMA cache_size=-2048; PRAGMA temp_store=FILE; BEGIN')
        const recordCount = reader.prepare('SELECT COUNT(*) n FROM records').get().n
```

#### 缺口

- 无本次并发写读和金额对照
  **影响**：不能保证导出与官方账单一致
  **进一步探讨**：用无资金的合成账本比较并发与清除后的读回

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 读取状态是否等于所有操作只读？

**研究主题**：缺陷与关键质疑、工程质量与复用、依赖、兼容与流程

#### 完整回答

Web 路由在宿主支持时请求连接拒绝判定，接口缺失则依赖框架的默认策略。自更新模块有缺省启用状态；Host 在模块未开启时只返回只读状态。用户应先核对实际更新模式与宿主鉴权，不因账单卡片看起来只读就默认允许更改。定价和核账涉及不同权威。

#### 证据与依据

**依据 1 · 源码核查**：[src/host.js:5634-5657](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/src/host.js#L5634-L5657)

连接准入的兼容分支。

<details>
<summary>查看原文（24行）</summary>

```text
    // 已冗余。无守卫直调不存在的方法会抛 TypeError、被下方 catch 统一转成 500，
    // 全部 RPC（含设置页 getFieldConfig）随之失效（Issue #313）。因此：宿主仍提供
    // requestRejection 时照旧调用；不存在时跳过手工检查，准入交给框架默认策略。
    ctx.inject(['connection', 'webServer'], function (webCtx) {
      webCtx.effect(function () {
        const dispose = webCtx.webServer.register({
          kind: 'prefix',
          path: ROUTE_PREFIX,
          handler: async function (req, res) {
            let method = '';
            try {
              const rejection = typeof webCtx.connection.requestRejection === 'function'
                ? webCtx.connection.requestRejection(req)
                : undefined;
              if (rejection !== undefined) {
                respond(res, rejection, { error: rejection === 401 ? 'authentication required' : 'request rejected' });
                return;
              }
              const url = new URL(req.url || '/', 'http://localhost');
              const path = url.pathname;
              if (!path.startsWith(ROUTE_PREFIX + '/')) {
                respond(res, 404, { error: 'not found' });
                return;
              }
```

</details>

**依据 2 · 源码核查**：[src/self-update.js:388-401](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/src/self-update.js#L388-L401)

更新状态缺省与持久配置。

<details>
<summary>查看原文（14行）</summary>

```text
  let state = { autoUpdate: true, pendingVersion: null, holdVersion: null, updatedAt: null, lastError: null, lastCheckAt: null }
  // 并发去重按动作分槽：检查是纯读、安装是写，两者语义不同，不能共用一个在途 promise ——
  // 共用会让「检查在跑时来的安装请求」变成什么都不做的空转（拿到的是检查的结果）。
  const inFlight = { check: null, install: null }

  function loadState() {
    try {
      const parsed = JSON.parse(readFileSync(stateFile, 'utf8'))
      if (parsed && typeof parsed === 'object') {
        state = {
          autoUpdate: parsed.autoUpdate !== false,
          pendingVersion: typeof parsed.pendingVersion === 'string' ? parsed.pendingVersion : null,
          holdVersion: typeof parsed.holdVersion === 'string' ? parsed.holdVersion : null,
          updatedAt: typeof parsed.updatedAt === 'number' ? parsed.updatedAt : null,
```

</details>

**依据 3 · 源码核查**：[src/host.js:2259-2266](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/src/host.js#L2259-L2266)

关闭后只读状态。

```text
    // 自更新被禁用（测试隔离或用户显式关闭）时，RPC 仍要给出结构完整的只读状态，绝不让 UI 崩。
    function selfUpdateState() {
      if (selfUpdater) return selfUpdater.getState()
      const current = packageVersion()
      return {
        autoUpdate: false, pendingVersion: null, updatedAt: null, lastError: null, lastCheckAt: null,
        runningVersion: current, diskVersion: current, updated: false, disabled: true, lastErrorKind: null,
      }
```

#### 缺口

- 未运行更新及验证 Host 部署
  **影响**：实际工具权限与退出仍待查
  **进一步探讨**：单独隔离校验版本模式与 Host 访问策略

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样衡量减少查账摩擦同时避免误读？

**研究主题**：新假设与验证、采用判断、效果与总成本

#### 完整回答

先用不产生付费请求的临时配置，在同一已有授权账户记录官方页面、本地账本和显示条的日期、单位、金额。假设展示来源和统计起点能减少误把估算当官方扣款。比较缺历史数据、币种不同、连接不可达三组，记录人工核对和时间；关自动更新、保持原出口，误读或来源不明时回官方。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:22-28](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/README.md#L22-L28)

作者说明计数起点与数据类型。

```text
## What it shows

The bar follows the active session and picks one of three readings per provider (mutually exclusive, nothing to switch by hand): **balance** shows the real balance from the provider's own API, **subscription quota** shows each quota window's remaining allowance with its reset countdown (an exhausted window stays visible at 0% instead of disappearing, flagged low), and **cloud billing** shows this month's real spend from the official billing API. On top of that come four spend tallies — this session, today, last 30 days, all time — plus extras such as time and custom text. All four come from the plugin's own ledger, which **starts counting when the plugin first runs**: calls made before that (or before you cleared the ledger) are not included, and hovering the spend writes out the exact start of the count. For the authoritative figure for a whole session, use the provider's own balance or bill. In balance mode, hovering the balance expands it into topped-up and granted balances, so gifted credit is never conflated with the money you paid in.

On **DSH 0.2.2 with the native activity/usage buttons**, the native line sits on top and the plugin's account information on the line below. Clicking any plugin field still switches between **Full** and **Compact** with the same height/fade animation: Full shows the native line, Compact collapses it. The native buttons keep their own click behavior and open Harness's details dialogs. Each of the two native buttons can be hidden separately from the plugin's settings page. The context ring keeps its existing details and plugin settings.

On **older hosts**, clicking the bar still switches between **Full** and **Compact**: Full keeps the legacy statistics row, Compact collapses it. Plugin fields remain identical in both modes. Compatibility is detected from the host's live extension entries, rather than a version string.
```

**依据 2 · 源码核查**：[src/ledger-store.js:228-241](https://github.com/songoao25/dsh-bottom-info-bar/blob/8c2136c56cc2581ee2842a1946dc1bd23e58d1d5/src/ledger-store.js#L228-L241)

缺历史摘要的可见情况。

<details>
<summary>查看原文（14行）</summary>

```text
      try {
        walkJsonFile(path, p => p.length === 1 && ['version', 'foldedUpTo'].includes(p[0]), (p, v) => { info[p[0]] = v }, '{', (p, c) => { if (p.length === 1 && ['foldedDayBuckets', 'foldedSessions', 'foldedAccountTotals'].includes(p[0])) info[p[0]] = c === '{' })
        if (info.version === 1 && info.foldedDayBuckets && info.foldedSessions && info.foldedAccountTotals && (info.foldedUpTo == null || (Number.isFinite(info.foldedUpTo) && info.foldedUpTo >= 0 && info.foldedUpTo <= Date.now() + DAY))) { summary = path; boundary = info.foldedUpTo; break }
      } catch (err) { if (!(err instanceof SyntaxError) && err.code !== 'BIB_LEDGER_INVALID_JSON') throw err }
    }
    if (summary) {
      walkJsonFile(summary, p => p.length === 2 && ['foldedDayBuckets', 'foldedSessions', 'foldedAccountTotals'].includes(p[0]), (p, v) => {
        if (p[0] === 'foldedDayBuckets') for (const [account, currencies] of Object.entries(v || {})) for (const [currency, b] of Object.entries(currencies || {})) addDay(p[1], hooks.safeKey(account), hooks.safeKey(currency), b)
        else if (p[0] === 'foldedSessions' && v && typeof v === 'object') addSession(hooks.safeKey(p[1]), { ...v, account: v.account == null ? '' : v.account })
        else if (p[0] === 'foldedAccountTotals') addAccount(hooks.safeKey(p[1]), Number(v) || 0)
      })
    } else if (existsSync(archive) && readdirSync(archive).some(name => name.endsWith('.jsonl'))) {
      warning = 'Archived records exist but the legacy spend summary is unavailable. Original files in usage-archive have been preserved.'
    }
```

</details>

#### 缺口

- 无真实收益、价格或稳定性结果
  **影响**：只建议低范围试查
  **进一步探讨**：核对官方账单、记录id和显示起点

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

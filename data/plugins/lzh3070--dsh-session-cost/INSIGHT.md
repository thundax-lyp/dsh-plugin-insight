# DSH Session Cost

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[986c34e](https://github.com/Lzh3070/dsh-session-cost/tree/986c34e1445ca5012d32e2d9d02768c5cb0cb12c)

<!-- BEGIN META -->
[![GitHub ★ 21](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=21&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Lzh3070/dsh-session-cost) [![npm 30d 1,564](https://img.shields.io/static/v1?label=npm+30d&message=1%2C564&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@phynez_1103/dsh-session-cost) [![最新发布 2026-08-20](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-08-20&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@phynez_1103/dsh-session-cost)
<!-- END META -->

> **功能**：在 DSH Web 输入框旁显示当前会话的 DeepSeek 用量估价，并列出今日本地累计和账号余额。

> **亮点**：把历史会话用量按事件时间及型号套入分段价格，对当前会话保留缓存命中、未命中输入和输出口径。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：缺日志和没有支出可能都显示为零，价格表未匹配时会回退通配档；账户余额来自配置账号而非已经核实的当前会话结算归属。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 谁会从输入框旁的现价估算受益？](#detail-section-11)
  - [Q02 · 逐条估值的取价、回放和缺失项会怎样影响金额？](#detail-section-12)
  - [Q03 · 余额查询和今日汇总分别读什么，缺一个时如何解释？](#detail-section-13)
  - [Q04 · 怎样判断是否值得采用，以及如何区分估值和漏记？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在 DSH Web 重复运行 DeepSeek 工程会话的开发者希望就地看一轮调用的大致消耗，再决定是否需要对账。[Q01](#research-q01)

供应商账单可覆盖账号实际结算，宿主日志可核对单次 usage。插件把两种常用观察放在同一界面，但两者作用域不同。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 会话估价 | 查看 DeepSeek 当前会话日志成本 | 未知型号可走通配价，缺失并不意味着零支出 |
| 今日统计 | 显示本机 DSH 当天汇总 | 仅覆盖可列举和可读的日志 |
| 余额 | 查看配置账号的远端余额 | 凭证、网络、响应结构均有依赖 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| Typert、DSH Web 客户端槽位 | 是 | 挂载服务和徽标 | 无界面能力 |
| 可读取的会话日志 | 对会话估算必需 | 提取 usage 和时间 | 可能返回零或部分值 |
| 已有 DeepSeek 凭证和网络 | 仅余额 | 远端查询 | 余额为空 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 选会话 | 使用已有 DeepSeek 样本核对宿主记录 | 模型、时间和 usage 可定位 |
| 对账 | 逐项比较徽标覆盖和供应商明细 | 发现不符保留原因而不以徽标作账务 |
| 退出 | 停用后回原有用量和账单工具 | 检查槽位及轮询已退出 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次研究 | 未测 | 检验日志和价格版本 | 无独立收费信息 |
| 持续使用 | 全量重放与余额请求开销未测 | 核对价格变化和币种 | 账户缓存减重复请求 |
| 恢复 | 未测 | 查日志或官方账单 | 缺数据时需单独辨别 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话费用读数 | 逐条历史估算 | 真实结算差额 |
| 今日累计 | 本机已识别事件 | 缺失或外部渠道 |
| 余额 | 配置凭证的远端返回 | 与所有会话属于同一账号 |

> **思考**：缺日志和没有支出可能都显示为零，价格表未匹配时会回退通配档；账户余额来自配置账号而非已经核实的当前会话结算归属。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：把历史会话用量按事件时间及型号套入分段价格，对当前会话保留缓存命中、未命中输入和输出口径。[Q01](#research-q01) [Q02](#research-q02)

版本缓存减少稳定日志在前端轮询时被重复解包。今日汇总走另一条可跳过不可读记录的回放路径，不能与账户余额互相校验完整性。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

缺日志和没有支出可能都显示为零，价格表未匹配时会回退通配档；账户余额来自配置账号而非已经核实的当前会话结算归属。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

先用供应商账单与一段已有会话核对。只把金额当用量线索，异常时回官方明细，不据此做报销或预算限额。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持日志计价与宿主侧余额查询机制。表价时效、真实账单对照及大日志开销未核实。

- 已检查：作者 README、包清单、源码路径 lib/client.js、lib/index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：未独立核验政策价格、结算字段、包运行、余额调用及网络权限；未执行任何目标代码。
- 下一步：取已授权的少量账单证据，仅对齐同模型、时段与 connector，记录遗漏和通配使用频率。

**分析版本**

- **仓库**：[Lzh3070/dsh-session-cost](https://github.com/Lzh3070/dsh-session-cost)
- **版本号**：0.1.1（[固定提交 986c34e](https://github.com/Lzh3070/dsh-session-cost/tree/986c34e1445ca5012d32e2d9d02768c5cb0cb12c)）
- **版本日期**：2026-08-20（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

可验证的改进是显式展示价格版本、通配命中和跳过的日志数，看看能否减少把缺失或估价误报成账单的情况。[Q04](#research-q04)

取已授权的少量账单证据，仅对齐同模型、时段与 connector，记录遗漏和通配使用频率。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 3 | 1195 | 998 | 136 | — |
| .md | source | 2 | 192 | — | — | 1544 |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Lzh3070/dsh-session-cost/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/Lzh3070/dsh-session-cost/issues?q=is%3Aissue+created%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Lzh3070/dsh-session-cost/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-04T02%3A02%3A20.740Z..2026-12-04T02%3A02%3A20.740Z)



统计日期：2026-12-04。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：固定插件提供的会话估值、今日汇总与账户余额分别来自哪里，什么情况下适合只作观察？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 谁会从输入框旁的现价估算受益？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

反复运行 DeepSeek 会话并需要了解某一任务消耗的开发者，可以在同一输入框旁看到该会话用量估值。供应商总账单或控制台可查整个账号；本地日志需自己切出会话和日期。插件借 Web 槽位调用 Typert 当前会话与账户方法，每五秒更新会话，每分钟更新账户。模型席位可确认非 DeepSeek 时徽标隐藏；查询不可用时，曾出现的 DeepSeek 计价记录可作为显示回退，不能因此推断当前模型。任务合格结果是明确数字所覆盖的会话、已记录事件和价格版本。

#### 证据与依据

**依据 1 · 源码核查**：[lib/client.js:212-235](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/client.js#L212-L235)

挂载轮询；换会话清空旧数据并刷新；卸载结束定时。

<details>
<summary>查看原文（24行）</summary>

```text
      CostChip.prototype.componentDidMount = function () {
        var self = this;
        this.fetchCost();
        this.fetchAccount();
        this.costTimer = setInterval(function () { self.fetchCost(); }, COST_POLL_MS);
        this.accountTimer = setInterval(function () { self.fetchAccount(); }, ACCOUNT_POLL_MS);
        window.addEventListener('scroll', this.onReposition, true);
        window.addEventListener('resize', this.onReposition);
      };
      CostChip.prototype.componentWillUnmount = function () {
        this.alive = false;
        if (this.costTimer !== null) clearInterval(this.costTimer);
        if (this.accountTimer !== null) clearInterval(this.accountTimer);
        if (this.openTimer !== null) clearTimeout(this.openTimer);
        if (this.closeTimer !== null) clearTimeout(this.closeTimer);
        window.removeEventListener('scroll', this.onReposition, true);
        window.removeEventListener('resize', this.onReposition);
      };
      CostChip.prototype.componentDidUpdate = function (prevProps) {
        if (prevProps.sessionId !== this.props.sessionId) {
          this.setState({ gated: null, data: null });
          this.fetchCost();
          this.fetchAccount();
        }
```

</details>

**依据 2 · 源码核查**：[lib/client.js:238-262](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/client.js#L238-L262)

以当前模型为先；未知时回退历史计价。

<details>
<summary>查看原文（25行）</summary>

```text
      /**
       * Model gate: the chip only shows when the CURRENT model is confirmed to
       * be a DeepSeek model. The seat selection (sessions.models RPC) is the
       * authority; if it is unavailable, the gate falls back to evidence of
       * DeepSeek usage in the session (supported && calls > 0). Unknown → hidden.
       * Runs on every poll so a model switch takes effect within one interval.
       */
      CostChip.prototype.fetchCost = function () {
        var self = this;
        Promise.all([
          Promise.resolve().then(function () { return self.props.load(); }),
          Promise.resolve().then(function () { return self.props.getCurrentModel(); }),
        ]).then(function (results) {
          if (!self.alive) return;
          var rec = results[0];
          var current = results[1];
          var seatDeepseek = isDeepseekSelection(current);
          var gate = seatDeepseek === null
            ? (rec !== null && rec.supported === true && rec.calls > 0)
            : seatDeepseek;
          self.setState({ data: rec, err: null, gated: gate === true });
        }).catch(function (error) {
          if (!self.alive) return;
          self.setState({ err: error && error.message ? error.message : String(error), gated: false });
        });
```

</details>

**依据 3 · 源码核查**：[lib/client.js:493-530](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/client.js#L493-L530)

输入框槽位和三个 RPC 的接线。

<details>
<summary>查看原文（38行）</summary>

```text
        return ctx.slots.register({
          name: 'conversation.input.right',
          id: 'session-cost',
          order: 10,
          label: function () { return t('nav'); },
          locale: NS,
          inject: function (sessionId) {
            var sid = sessionId === void 0 || sessionId === null ? null : String(sessionId);
            return {
              sessionId: sid,
              load: function () {
                if (sid === null) return Promise.resolve({ cost: 0, costUsd: 0, calls: 0, inputTokens: 0, cacheReadTokens: 0, outputTokens: 0, model: null, supported: true, buckets: { input: { tokens: 0, cost: 0 }, cacheRead: { tokens: 0, cost: 0 }, output: { tokens: 0, cost: 0 } }, at: 0 });
                return callRemote('sessionCost', [sid]).then(function (result) {
                  if (!result.ok) {
                    throw new Error((result.error && result.error.message) || 'sessionCost failed');
                  }
                  return result.value;
                });
              },
              loadAccount: function () {
                return callRemote('accountSummary', []).then(function (result) {
                  if (!result.ok) {
                    throw new Error((result.error && result.error.message) || 'accountSummary failed');
                  }
                  return result.value;
                });
              },
              getCurrentModel: function () {
                if (sid === null || connection === void 0 || connection === null
                  || connection.api === void 0 || connection.api.sessions === void 0
                  || typeof connection.api.sessions.models !== 'function') {
                  return Promise.resolve(null);
                }
                return connection.api.sessions.models({ sessionId: sid }).then(function (response) {
                  var result = response && response.result;
                  if (result === void 0 || result === null || !result.ok) return null;
                  return result.value && result.value.current ? result.value.current : null;
                }).catch(function () { return null; });
```

</details>

#### 缺口

- 未测提示是否真改变操作或预算纪律
  **影响**：不能量化节省或预算收益
  **进一步探讨**：在相同会话与用量材料上对比查账和徽标定位时间

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 逐条估值的取价、回放和缺失项会怎样影响金额？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

宿主以日志 revision 复用会话结果，对短间隔的变化也可能先返回旧缓存。重新读取时跳过无效行和非 assistant/message 事件，再由 usage 和 DeepSeek 模型名前缀限定覆盖。取价按事件时间与北京时间窗口查表，优先寻找明确型号所在的适用版本；未知 DeepSeek 型号会落入通配档。有记录但没有时间戳时会话计价可使用当前时刻，今日汇总却只计有数值时间戳的消息。取价常量需要随上游政策更新，本轮未将其中单价作为现行价格核实。缺少日志、读失败和确实无调用可以返回同类空记录；看见零不能直接确认没花钱。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:145-206](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/index.js#L145-L206)

命名价格和通配回退、峰谷窗口、三种 token 项计价公式。

<details>
<summary>查看原文（62行）</summary>

```text
function priceFor(model, table) {
  return table[model] ?? table['*'] ?? ZERO_UNIT
}

function mergeUnit(base, over) {
  return {
    cny: { ...base.cny, ...(over?.cny ?? {}) },
    usd: { ...base.usd, ...(over?.usd ?? {}) },
  }
}

/**
 * The unit price for one model at one timestamp (dual currency).
 * @param model - model name (falls back to the `*` entry).
 * @param timeMs - message timestamp (epoch ms).
 * @returns `{ cny, usd, mode }` where mode is 'flat' | 'peak' | 'offPeak'.
 */
export function priceAt(model, timeMs, opts) {
  const { timezone = DEFAULT_TIMEZONE, peakWindows = DEFAULT_PEAK_WINDOWS, policies = OFFICIAL_PRICING_POLICIES } = opts ?? {}
  const peak = isPeak(timeMs, timezone, peakWindows)
  const applicable = policies.filter((policy) => timeMs >= Date.parse(policy.since))
  const scope = applicable.length > 0 ? applicable : [policies[0]]
  let winner
  let named = false
  let baseTable
  for (let index = scope.length - 1; index >= 0; index--) {
    const policy = scope[index]
    const table = policy.peak !== void 0 && policy.offPeak !== void 0
      ? (peak ? policy.peak : policy.offPeak)
      : policy.prices
    if (table[model] !== void 0) {
      winner = policy
      named = true
      baseTable = table
      break
    }
  }
  if (winner === void 0) {
    winner = scope[scope.length - 1]
    baseTable = winner.peak !== void 0 && winner.offPeak !== void 0
      ? (peak ? winner.peak : winner.offPeak)
      : winner.prices
  }
  const unit = named
    ? priceFor(model, baseTable)
    : mergeUnit(priceFor(model, baseTable), void 0)
  return {
    cny: unit.cny,
    usd: unit.usd,
    mode: winner.peak !== void 0 && winner.offPeak !== void 0 ? (peak ? 'peak' : 'offPeak') : 'flat',
    policy: { since: winner.since, label: winner.label },
  }
}

/** Price one usage sample with one unit price (dual currency). */
export function costOf(usage, unit) {
  const inputTokens = usage.inputTokens ?? 0
  const cacheReadTokens = usage.cacheReadTokens ?? 0
  const outputTokens = usage.outputTokens ?? 0
  const cost = (inputTokens * unit.cny.input + cacheReadTokens * unit.cny.cacheRead + outputTokens * unit.cny.output) / 1e6
  const costUsd = (inputTokens * unit.usd.input + cacheReadTokens * unit.usd.cacheRead + outputTokens * unit.usd.output) / 1e6
  return { inputTokens, cacheReadTokens, outputTokens, cost, costUsd }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:262-286](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/index.js#L262-L286)

无 usage 与非 DeepSeek 项跳过，缺时间用当前时间。

<details>
<summary>查看原文（25行）</summary>

```text
function priceEventInto(record, event) {
  const data = event.data
  const usage = data?.usage
  if (usage === void 0 || usage === null) return false
  if (typeof usage.outputTokens !== 'number' && typeof usage.inputTokens !== 'number') return false
  const source = data.message?.source
  const model = typeof source?.model === 'string' ? source.model : 'unknown'
  if (!isDeepseekModel(model)) return false
  record.model = model
  record.supported = true
  const unit = priceAt(model, event.time ?? Date.now())
  const sample = costOf(usage, unit)
  record.calls += 1
  record.cost += sample.cost
  record.costUsd += sample.costUsd
  record.inputTokens += sample.inputTokens
  record.cacheReadTokens += sample.cacheReadTokens
  record.outputTokens += sample.outputTokens
  record.buckets.input.tokens += sample.inputTokens
  record.buckets.input.cost += (sample.inputTokens * unit.cny.input) / 1e6
  record.buckets.cacheRead.tokens += sample.cacheReadTokens
  record.buckets.cacheRead.cost += (sample.cacheReadTokens * unit.cny.cacheRead) / 1e6
  record.buckets.output.tokens += sample.outputTokens
  record.buckets.output.cost += (sample.outputTokens * unit.cny.output) / 1e6
  return true
```

</details>

**依据 3 · 源码核查**：[lib/index.js:455-495](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/index.js#L455-L495)

读取 revision 与原始日志，复用及缺失/解析失败处理。

<details>
<summary>查看原文（41行）</summary>

```text
  async sessionCost(sessionId, signal) {
    const persistence = this.resolvePersistence()
    const record = emptyCostRecord()
    record.at = Date.now()
    if (persistence === void 0 || typeof persistence.readRaw !== 'function' || typeof persistence.readStoredRevision !== 'function') return record
    let revision
    try {
      revision = await persistence.readStoredRevision(sessionId)
    } catch {
      return record
    }
    if (revision === void 0) return record
    const cached = this.logCache.get(sessionId)
    if (cached !== void 0 && (cached.revision === revision || Date.now() - cached.at < REPLAY_MIN_INTERVAL_MS)) {
      return cached.record
    }
    let raw
    try {
      raw = await persistence.readRaw(sessionId)
    } catch {
      return record
    }
    if (raw === void 0 || raw === null || typeof raw.content !== 'string') return record
    for (const line of raw.content.split('\n')) {
      if (line === '') continue
      let event
      try {
        event = JSON.parse(line)
      } catch {
        continue
      }
      if (event === null || typeof event !== 'object' || event.type !== 'assistant/message') continue
      try {
        priceEventInto(record, event)
      } catch {
        // one malformed message must not fail the whole replay
      }
    }
    record.at = Date.now()
    this.logCache.set(sessionId, { revision, at: record.at, record })
    return record
```

</details>

**依据 4 · 源码核查**：[lib/index.js:548-563](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/index.js#L548-L563)

今日汇总另要求有数值时间且落在起点之后。

<details>
<summary>查看原文（16行）</summary>

```text
            if (raw === void 0 || raw === null || typeof raw.content !== 'string') continue
            for (const line of raw.content.split('\n')) {
              if (line === '') continue
              let event
              try {
                event = JSON.parse(line)
              } catch {
                continue
              }
              if (event === null || typeof event !== 'object' || event.type !== 'assistant/message') continue
              if (typeof event.time !== 'number' || event.time < dayStart) continue
              try {
                priceEventInto(todayRecord, event)
              } catch {
                // one malformed message must not fail the whole replay
              }
```

</details>

#### 缺口

- 真实优惠、代理渠道、日志覆盖和不同 usage 字段语义未核验
  **影响**：不能把本地估算当结算或所有请求计数
  **进一步探讨**：用固定小样本对照供应商明细，只比较可定位的一组请求

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 余额查询和今日汇总分别读什么，缺一个时如何解释？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本

#### 完整回答

今日项遍历宿主枚举的会话，按北京时间当天记录计算，只表示本机 DSH 可读范围。读取失败会跳过记录或保留初始值；缓存 TTL 只减重复调用，不减少每次缓存失效时可能发生的全量回放。余额则是宿主凭证服务取得已有 DeepSeek 密钥后请求官方余额端点，取第一条余额字段作为数值；接口失败、凭证缺失或响应不符合预期时保留 null。余额按配置凭证的账号返回，分账户、币种和代理路由可能与本次会话不同。固定清单依赖 Typert、凭证和 Web 槽位服务，账务使用要另用供应商明细。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:19-40](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/package.json#L19-L40)

声明宿主和 Web 运行依赖。

<details>
<summary>查看原文（22行）</summary>

```text
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-runtime",
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-slots"
      ]
    }
  },
  "peerDependencies": {
    "@deepseek-ai/cordis": "*",
    "@deepseek-ai/dsh-typert-protocol": "*",
    "@deepseek-ai/dsh-credentials": "*",
    "@deepseek-ai/dsh-client-runtime": "*",
    "@deepseek-ai/dsh-client-locale": "*",
    "@deepseek-ai/dsh-client-ui-slots": "*",
    "react": "*",
    "react-dom": "*"
```

</details>

**依据 2 · 源码核查**：[lib/index.js:505-512](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/index.js#L505-L512)

账户缓存只按 TTL 复用。

```text
  async accountSummary(signal) {
    const now = Date.now()
    if (this.accountCache !== null && now - this.accountCache.at < ACCOUNT_CACHE_TTL_MS) {
      return this.accountCache.value
    }
    const value = await this.computeAccountSummary()
    this.accountCache = { at: Date.now(), value }
    return value
```

**依据 3 · 源码核查**：[lib/index.js:516-548](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/index.js#L516-L548)

遍历宿主会话并读取原始日志。

<details>
<summary>查看原文（33行）</summary>

```text
  async computeAccountSummary() {
    const out = { todayCost: 0, todayCalls: 0, balance: null, at: Date.now() }
    const dayStart = startOfTodayBeijing()

    // Today (DSH): replay every session log and price messages with a
    // timestamp on or after Beijing midnight today.
    const sessionQuery = this.resolveSessionQuery()
    const persistence = this.resolvePersistence()
    if (sessionQuery !== void 0 && typeof sessionQuery.listSessions === 'function'
      && persistence !== void 0 && typeof persistence.readRaw === 'function') {
      const todayRecord = emptyCostRecord()
      try {
        const sessions = await sessionQuery.listSessions()
        if (Array.isArray(sessions)) {
          for (const session of sessions) {
            // listSessions returns `{ header: { id }, live, persisted }` records —
            // the id lives on `header.id`, with a plain-string fallback.
            let id
            if (typeof session === 'string') {
              id = session
            } else if (session !== null && typeof session === 'object') {
              id = (session.header !== null && typeof session.header === 'object' && typeof session.header.id === 'string')
                ? session.header.id
                : (typeof session.id === 'string' ? session.id : void 0)
            }
            if (typeof id !== 'string' || id.length === 0) continue
            let raw
            try {
              raw = await persistence.readRaw(id)
            } catch {
              continue
            }
            if (raw === void 0 || raw === null || typeof raw.content !== 'string') continue
```

</details>

**依据 4 · 源码核查**：[lib/index.js:574-602](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/index.js#L574-L602)

宿主凭证、端点请求、首个余额的数值转换和缺失回退。

<details>
<summary>查看原文（29行）</summary>

```text
    // Account balance via the DSH-stored DEEPSEEK_API_KEY.
    const credentials = this.resolveCredentials()
    if (credentials !== void 0 && typeof credentials.resolve === 'function') {
      try {
        const hit = await credentials.resolve(API_KEY_REF)
        const key = hit !== void 0 && hit !== null && typeof hit.value === 'string' ? hit.value : void 0
        if (typeof key === 'string' && key.length > 0) {
          const response = await fetch(BALANCE_URL, {
            headers: {
              Authorization: `Bearer ${key}`,
              Accept: 'application/json',
            },
            signal: AbortSignal.timeout(10000),
          })
          if (response.ok) {
            const body = await response.json()
            const total = body !== null && typeof body === 'object' && Array.isArray(body.balance_infos)
              ? Number(body.balance_infos[0]?.total_balance)
              : NaN
            if (Number.isFinite(total)) out.balance = total
          }
        }
      } catch {
        // balance stays null on any failure
      }
    }

    out.at = Date.now()
    return out
```

</details>

#### 缺口

- 多账户语义和大日志扫描开销未测
  **影响**：今日与余额不能组成可对账的监管总额
  **进一步探讨**：以既有账号的获准样本核对币种、会话归属与耗时；不扩大凭证权限

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样判断是否值得采用，以及如何区分估值和漏记？

**研究主题**：采用判断、新假设与验证

#### 完整回答

适合现有 DeepSeek 配置、只要快速看消耗大概分布的人观察。先核对一组无敏感内容的现有会话，确保历史事件数、模型与真实输出可关联，然后拿供应商账单核对。不宜用于预算锁定、报销或余额决策；显示异常时可恢复宿主原入口，由官方明细核算。不需要启用余额时，也应了解客户端挂载会主动请求账户摘要。可验证的改进是将价格版本、命名/通配回退和缺失记录计数一起展示，在日志含坏行、代理型号和跨午夜的样本中，比较用户把缺失或估价误报成精确金额的次数。若错误判断未降低或长期扫描成本过高，则停用这个额外读法。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:162-196](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/index.js#L162-L196)

估算保留价格版本，但固定输出用于账务仍有限。

<details>
<summary>查看原文（35行）</summary>

```text
export function priceAt(model, timeMs, opts) {
  const { timezone = DEFAULT_TIMEZONE, peakWindows = DEFAULT_PEAK_WINDOWS, policies = OFFICIAL_PRICING_POLICIES } = opts ?? {}
  const peak = isPeak(timeMs, timezone, peakWindows)
  const applicable = policies.filter((policy) => timeMs >= Date.parse(policy.since))
  const scope = applicable.length > 0 ? applicable : [policies[0]]
  let winner
  let named = false
  let baseTable
  for (let index = scope.length - 1; index >= 0; index--) {
    const policy = scope[index]
    const table = policy.peak !== void 0 && policy.offPeak !== void 0
      ? (peak ? policy.peak : policy.offPeak)
      : policy.prices
    if (table[model] !== void 0) {
      winner = policy
      named = true
      baseTable = table
      break
    }
  }
  if (winner === void 0) {
    winner = scope[scope.length - 1]
    baseTable = winner.peak !== void 0 && winner.offPeak !== void 0
      ? (peak ? winner.peak : winner.offPeak)
      : winner.prices
  }
  const unit = named
    ? priceFor(model, baseTable)
    : mergeUnit(priceFor(model, baseTable), void 0)
  return {
    cny: unit.cny,
    usd: unit.usd,
    mode: winner.peak !== void 0 && winner.offPeak !== void 0 ? (peak ? 'peak' : 'offPeak') : 'flat',
    policy: { since: winner.since, label: winner.label },
  }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:455-495](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/index.js#L455-L495)

缺失/解析失败会导致部分覆盖。

<details>
<summary>查看原文（41行）</summary>

```text
  async sessionCost(sessionId, signal) {
    const persistence = this.resolvePersistence()
    const record = emptyCostRecord()
    record.at = Date.now()
    if (persistence === void 0 || typeof persistence.readRaw !== 'function' || typeof persistence.readStoredRevision !== 'function') return record
    let revision
    try {
      revision = await persistence.readStoredRevision(sessionId)
    } catch {
      return record
    }
    if (revision === void 0) return record
    const cached = this.logCache.get(sessionId)
    if (cached !== void 0 && (cached.revision === revision || Date.now() - cached.at < REPLAY_MIN_INTERVAL_MS)) {
      return cached.record
    }
    let raw
    try {
      raw = await persistence.readRaw(sessionId)
    } catch {
      return record
    }
    if (raw === void 0 || raw === null || typeof raw.content !== 'string') return record
    for (const line of raw.content.split('\n')) {
      if (line === '') continue
      let event
      try {
        event = JSON.parse(line)
      } catch {
        continue
      }
      if (event === null || typeof event !== 'object' || event.type !== 'assistant/message') continue
      try {
        priceEventInto(record, event)
      } catch {
        // one malformed message must not fail the whole replay
      }
    }
    record.at = Date.now()
    this.logCache.set(sessionId, { revision, at: record.at, record })
    return record
```

</details>

**依据 3 · 源码核查**：[lib/client.js:212-228](https://github.com/Lzh3070/dsh-session-cost/blob/986c34e1445ca5012d32e2d9d02768c5cb0cb12c/lib/client.js#L212-L228)

组件自动触发账户读取，卸载清理自身轮询。

<details>
<summary>查看原文（17行）</summary>

```text
      CostChip.prototype.componentDidMount = function () {
        var self = this;
        this.fetchCost();
        this.fetchAccount();
        this.costTimer = setInterval(function () { self.fetchCost(); }, COST_POLL_MS);
        this.accountTimer = setInterval(function () { self.fetchAccount(); }, ACCOUNT_POLL_MS);
        window.addEventListener('scroll', this.onReposition, true);
        window.addEventListener('resize', this.onReposition);
      };
      CostChip.prototype.componentWillUnmount = function () {
        this.alive = false;
        if (this.costTimer !== null) clearInterval(this.costTimer);
        if (this.accountTimer !== null) clearInterval(this.accountTimer);
        if (this.openTimer !== null) clearTimeout(this.openTimer);
        if (this.closeTimer !== null) clearTimeout(this.closeTimer);
        window.removeEventListener('scroll', this.onReposition, true);
        window.removeEventListener('resize', this.onReposition);
```

</details>

#### 缺口

- 没有执行宿主对照和真实账务检验
  **影响**：只能作观测线索，不能替代官方结算
  **进一步探讨**：比对已知调用的明细、账单和日志，并记录被跳过的项

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

# DSH Bottom Info Bar

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[dd80366](https://github.com/songoao25/dsh-bottom-info-bar/tree/dd803669710f8afd1b50da5f39ca5576b5aa90eb/plugin)

<!-- BEGIN META -->
[![GitHub ★ 65](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=65&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/songoao25/dsh-bottom-info-bar) [![npm 30d 64,123](https://img.shields.io/static/v1?label=npm+30d&message=64%2C123&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bottom-info-bar) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-bottom-info-bar)
<!-- END META -->

> **功能**：在 DSH 输入区和移动面板显示模型、余额、订阅额度、会话用量及花费。

> **亮点**：将供应商额度与会话账本汇总放到模型输入区，并在新增原生界面按会话显示同一摘要。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：本地价表在有值时优先，缺 usage 的请求不会入账。原生额度依赖宿主和登录来源，包更新和凭据需独立审查。[Q01](#research-q01) [Q03](#research-q03)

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
  - [Q01 · 今日、会话与累计用量如何成为底栏读数，与供应商账单有何出入？](#detail-section-11)
  - [Q02 · 原生侧栏与 Codex 订阅查询有哪些授权、宿主和会话条件？](#detail-section-12)
  - [Q03 · 账本、宿主 RPC 与更新流程会承担哪些权限和恢复成本？](#detail-section-13)
  - [Q04 · 试用时怎么防止把底栏直接当作账单，什么额外体验值得检验？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合使用多个模型账户并希望在 DSH 输入区看会话用量、余额和费用的人。

分别看宿主流用量与供应商官方账单，手工核对会话归属与币种。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 底栏显示 | 在当前输入区核对余额与模型 | 依赖宿主以及实际授权 |
| 本地账本 | 会话用量和花费比较 | 未定价及缺 usage 不自动补齐 |
| 原生面板 | 在移动宿主中按会话看信息 | 存在 dshGo.panel 时才注册 |
| 设置与导出 | 管理授权、账本和更新 | 核对权限及宿主版本 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 流、授权与定时服务 | 核心 | 观察 usage、查余额及落盘 | 入口或数据不全，查看日志与上游明细 |
| dshGo 面板与宿主授权 | 原生和订阅按需 | 面板与额度 | 面板不注册或用其它可用渠道 |
| 已知价目与原始币种 | 费用估算 | 对账展示 | 保留未计价或退回原币种 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 1 | 用户隔离 Profile 核授权和更新开关 | 不填不可披露的真实密钥 |
| 2 | 用户处理模拟任务并核导出 | 使用同源金额、币种及时间对照 |
| 3 | 用户停用或退出后回查 | 检查账本留存及后台请求 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 本地账本和宿主 | 核授权和计价设置 | 耗时未知 |
| 持续 | 刷新源、账本与调试空间 | 核算账单差异和更新 | 开销、刷新频次的影响未测 |
| 退出 | 导出或留存账本 | 检查更新回退和权限 | 未执行宿主退出 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 会话用量 | 对流去重后记录，请求失败独立报告 | 跨供应商计量准确性 |
| 额度与底栏 | 会话范围和查询路径存在 | 真实账户及宿主可用性 |

> **思考**：本地价表在有值时优先，缺 usage 的请求不会入账。原生额度依赖宿主和登录来源，包更新和凭据需独立审查。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：将供应商额度与会话账本汇总放到模型输入区，并在新增原生界面按会话显示同一摘要。[Q01](#research-q01) [Q02](#research-q02)

流 usage 仅写最后一次，原生面板区分会话，客户端换算和原币账本分层。更新实际有下载前后检查，但仍需环境回读。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-5"></a>

### 1.4 主要限制

本地价表在有值时优先，缺 usage 的请求不会入账。原生额度依赖宿主和登录来源，包更新和凭据需独立审查。[Q01](#research-q01) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

用隔离配置和模拟来源先对照原币种导出、模型流和供应商数字，权限或费用无法核实时退回官方明细。[Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持浏览器和原生面板接线、账本与额度查询；没有外部供应商对账或真实宿主运行证据。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/host.js、src/client-bundle.js、src/native.js、src/self-update.js、lib/index.js 及固定范围 inventory；组件：plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定 plugin 是四个 Git 符号链接，统计只覆盖该固定子目录；独立记录链接证据，再核同提交仓库根常规文件。未执行目标或验证安装支持。
- 下一步：对照缺用量、冲突价格、账户币种、无授权及关闭开关后的真实回执。[Q04](#research-q04)

**分析版本**

- **仓库**：[songoao25/dsh-bottom-info-bar](https://github.com/songoao25/dsh-bottom-info-bar)
- **版本号**：1.31.0（[固定提交 dd80366](https://github.com/songoao25/dsh-bottom-info-bar/tree/dd803669710f8afd1b50da5f39ca5576b5aa90eb)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

并列估算、来源与官方金额并标出未计价和漏报边界，可能减少把显示换算当真实账单的错误。[Q04](#research-q04)

对照缺用量、冲突价格、账户币种、无授权及关闭开关后的真实回执。[Q04](#research-q04)

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/songoao25/dsh-bottom-info-bar/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=9&color=737b86&logo=github)](https://github.com/songoao25/dsh-bottom-info-bar/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 9](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=9&color=737b86&logo=github)](https://github.com/songoao25/dsh-bottom-info-bar/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：多个模型和账户切换时底栏怎样提供可核对用量和估算，哪些账单、授权和宿主条件限制可靠性？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 今日、会话与累计用量如何成为底栏读数，与供应商账单有何出入？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在多账户、多模型任务中，底栏把当前模型、余额和用量放进同一个输入界面，避免每次手工切到供应商面板查当前任务。插件监听模型流，保留最近一次 usage 快照，正常或中断结束时尝试写一次；没有 token 用量时直接跳过，流获取失败会原样上抛。写日志失败只记录账本错误，因此上游输出可成功而本地用量不齐。

写账时若有已知的 DeepSeek 账户余额币种，按该币种参与选价；没有快照就退回模型价目币种。同一次请求同时带价格表可算结果与供应商 cost 时，实际上使用本地 billed，供应商数字仅在 billed 无值才用；这和邻近注释表达的顺序不一致。无两种价格才标未计价。今天金额按北京时间和当前账户、原始币种查整日桶，近 30 天单独补截止日的细目。用户选统一显示货币时客户端以固定参考表换算，导出依据仍是原始币种；因此显示值、账本估算、上游真实余额和账单需要逐项核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/host.js:4762-4793](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/host.js#L4762-L4793)

当前账户币种、估算与供应商金额的真实选择顺序。

<details>
<summary>查看原文（32行）</summary>

```text
      // change merely because the plugin's reference price table is updated.
      // 第二阶段（issue #317）：DeepSeek 账户结算币种跟余额快照走——美元账户的调用
      // 按官方美元价目计价（deepseek-usd: 作用域），人民币账户沿用人民币价目；
      // 快照未就绪（启动初期）或该 provider 无余额概念时回退既有行为（模型价目币种），绝不猜测。
      // 余额键走 balanceProviderKey（deepseek-official 与 deepseek 共用 deepseek 余额），
      // 不直接拿 provider 当键。
      const balanceKey = balanceProviderKey(rec.provider);
      const balanceSnap = balanceKey ? balances[balanceKey] : null;
      const accountCurrency = balanceSnap && balanceSnap.data
        && (balanceSnap.data.currency === 'USD' || balanceSnap.data.currency === 'CNY')
        ? balanceSnap.data.currency : null;
      const billed = costOf(rec, false, accountCurrency);
      // ① 聚合商在 usage 中直接给出的真实金额（如 OpenRouter 的 usage.cost）——
      //    官方报出的钱优先级最高，聚合商场景从此免维护静态价目表；
      // ② 价目表换算（当前各家官方单价）；③ 都没有 → unpriced 待启动回填。
      const reportedCost = parseFiniteNonNegativeAmount(u.cost);
      if (billed == null && reportedCost != null) {
        rec.cost = reportedCost;
        rec.currency = Object.hasOwn(PROVIDER_REPORTED_CURRENCY, rec.provider)
          ? PROVIDER_REPORTED_CURRENCY[rec.provider]
          : modelCurrency(rec.provider, rec.model, accountCurrency);
        rec.pricingStatus = 'priced';
        rec.pricingVersion = 'provider-reported-' + packageVersion();
      } else if (billed != null) {
        rec.currency = modelCurrency(rec.provider, rec.model, accountCurrency);
        rec.cost = billed;
        rec.pricingStatus = 'priced';
        rec.pricingVersion = 'builtin-' + packageVersion();
      } else {
        rec.pricingStatus = 'unpriced';
        rec.pricingVersion = null;
        // 诊断：理论上本插件任一实例的 PRICING 均应同步；若此处为 false 说明存在多副本或键名不匹配。
```

</details>

**依据 2 · 源码核查**：[src/host.js:4803-4849](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/host.js#L4803-L4849)

持久写错误、usage 选择与一次提交。

<details>
<summary>查看原文（47行）</summary>

```text
      const writeError = await appendUsageJournal(rec);
      if (writeError) {
        ledgerError = writeError;
        console.warn('[dsh-bottom-info-bar] 记账日志追加失败', writeError.message);
        return false;
      }
      perfCounters.recordUsageCount += 1;
      if (ledger && !ledger.warning) ledgerError = null;
      return true;
    }

    ctx.on('llm/stream', async function* (options, next) {
      try {
        activeUsageStreams += 1;
        let stream;
        try {
          stream = await next();
        } catch (err) {
          console.warn('[dsh-bottom-info-bar] llm/stream 获取失败，本次不记账', String((err && err.message) || err));
          throw err; // 保持错误向上传播：不把上游失败消化成空流（仅跳过记账逻辑）
        }
        let latestUsage = null;
        let sawFinish = false;
        let committed = false;
        async function commitUsage(status) {
          if (committed || !hasUsageTokens(latestUsage)) return;
          committed = true;
          try { await recordUsage(options, latestUsage, status); } catch (err) {
            ledgerError = { kind: 'journal-failed', message: String((err && err.message) || err), at: Date.now() };
            console.warn('[dsh-bottom-info-bar] 本次账单未保存', ledgerError.message);
          }
        }
        try {
          for await (const chunk of stream) {
            if (chunk && chunk.type === 'usage' && chunk.usage) {
              // DSH usage chunks are treated as snapshots.  Keep the last one
              // and commit it once when this model response finishes.
              latestUsage = Object.assign({}, chunk.usage);
            }
            if (chunk && chunk.type === 'finish') sawFinish = true;
            yield chunk;
          }
        } catch (err) {
          await commitUsage('interrupted');
          throw err;
        } finally {
          await commitUsage(sawFinish ? 'completed' : 'interrupted');
```

</details>

**依据 3 · 源码核查**：[src/host.js:5044-5089](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/host.js#L5044-L5089)

日账与跨日截止按账户与币种查询。

<details>
<summary>查看原文（46行）</summary>

```text
    // ---------- 今日花费（北京时间当日累计，v1.6 账户 + 币种双条件过滤） ----------
    // v1.9：直接读当日桶 O(1)（桶在记账时即含全部记录，含 unpriced 的 token，cost 只算 priced）
    async function todaySpend(nowMs, selection) {
      const sel = selection || modelSelection();
      if (!selectionIsResolved(sel)) return null;
      const activeAccount = accountForProvider(sel.provider);
      const key = beijingDayKey(nowMs);
      const cur = activeCurrency(sel);
      if (!cur) return null;
      const bucket = await (await requireLedger()).daySum(activeAccount, cur, key, beijingDayKey(beijingDayStartMs(key) + MS_PER_DAY));
      return Math.round(bucket.cost * 1000) / 1000;
    }

    // ---------- 本月/近30天花费（v1.6 账户 + 币种双条件过滤） ----------
    async function monthSpend(nowMs, selection) {
      const sel = selection || modelSelection();
      if (!selectionIsResolved(sel)) return null;
      const activeAccount = accountForProvider(sel.provider);
      const d = new Date(nowMs + BEIJING_OFFSET_MS);
      const key = d.getUTCFullYear() + '-' + String(d.getUTCMonth() + 1).padStart(2, '0');
      const cur = activeCurrency(sel);
      if (!cur) return null;
      const accountKey = accountBucketKey(activeAccount);
      const currencyKey = safeMapKey(cur);
      let total = 0;
      total = (await (await requireLedger()).daySum(activeAccount, cur, key + '-01', key + '-99')).cost;
      return Math.round(total * 1000) / 1000;
    }
    async function last30dSpend(nowMs, selection) {
      const sel = selection || modelSelection();
      if (!selectionIsResolved(sel)) return null;
      const activeAccount = accountForProvider(sel.provider);
      const cutoff = nowMs - 30 * MS_PER_DAY;
      const cutoffDay = beijingDayKey(cutoff);
      const cur = activeCurrency(sel);
      if (!cur) return null;
      const accountKey = accountBucketKey(activeAccount);
      const currencyKey = safeMapKey(cur);
      let total = 0;
      total = (await (await requireLedger()).daySum(activeAccount, cur, beijingDayKey(beijingDayStartMs(cutoffDay) + MS_PER_DAY))).cost;
      // 截止日是半天：桶是整日聚合，不能整读，在明细上逐条过滤保持等价
      await scanDetailRange(beijingDayStartMs(cutoffDay), beijingDayStartMs(cutoffDay) + MS_PER_DAY, function (r) {
        if (r.ts < cutoff) return;
        if (activeAccount !== null && recordAccount(r) !== activeAccount) return;
        if (recordCurrency(r) !== cur) return;
        const c = costOf(r, false);
```

</details>

**依据 4 · 源码核查**：[src/client-bundle.js:330-358](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/client-bundle.js#L330-L358)

参考换算与未识别币种不转换。

<details>
<summary>查看原文（29行）</summary>

```text
// v1.28：显示货币（displayCurrency，issue #317）。'auto' = 历史行为（默认）：每笔金额
// 按其原生计费币种显示，不换算；选定一种货币后，全部金额按 DISPLAY_CURRENCY_META
// 的内置近似汇率换算显示（非实时汇率），换算过的金额前面带 ~（与「部分未计价 ≈」
// 同一套「界面不冒充精确值」的标记语言）。账本与导出永远保留原生币种。
// 契约：宿主缺字段 / 给出非法值时一律回退 'auto'，任何输入都不得抛错（老宿主 = 老行为）。
const DISPLAY_CURRENCIES = ['auto', 'USD', 'CNY', 'EUR', 'GBP', 'JPY', 'HKD', 'KRW'];
const DEFAULT_DISPLAY_CURRENCY = 'auto';
function normalizeDisplayCurrency(value) {
  return DISPLAY_CURRENCIES.indexOf(value) !== -1 ? value : DEFAULT_DISPLAY_CURRENCY;
}
// 信息栏渲染期读取当前显示货币（模块级配置，随 fieldConfigVersion 触发重渲染）
function activeDisplayCurrency() {
  return normalizeDisplayCurrency(fieldConfig.displayCurrency);
}
// 金额落屏前的唯一换算口（显示层共用）：把原生币种金额换成当前显示货币。
// 返回 { currency, value, converted }。target='auto'、目标与原生相同、
// 币种未知或数值非有限时一律不换算（converted=false），绝不抛错。
function convertDisplayMoney(currency, value) {
  const meta = (typeof DISPLAY_CURRENCY_META === 'object' && DISPLAY_CURRENCY_META !== null)
    ? DISPLAY_CURRENCY_META : {};
  const n = typeof value === 'number' && isFinite(value) ? value : 0;
  const targetCode = activeDisplayCurrency();
  if (targetCode === 'auto' || targetCode === currency) return { currency: currency, value: n, converted: false };
  const from = meta[currency];
  const to = meta[targetCode];
  if (!from || !to || !from.perUsd || !to.perUsd) return { currency: currency, value: n, converted: false };
  const usd = currency === 'USD' ? n : n / from.perUsd;
  const out = targetCode === 'USD' ? usd : usd * to.perUsd;
  if (!isFinite(out)) return { currency: currency, value: n, converted: false };
```

</details>

#### 缺口

- 未取得真实 provider 与本地账本在同一请求上的对账记录
  **影响**：无法证明显示金额或漏记比例
  **进一步探讨**：用带费用冲突、无 usage 和币种切换的无敏感样例核对导出和账单

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 原生侧栏与 Codex 订阅查询有哪些授权、宿主和会话条件？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

Web 客户端已经挂输入区，移动端的独立原生面板还需要 dshGo.panel 服务。清单声明面板可出现在会话标签、对话面板和功能入口；没有服务便不注册。宿主把 usage、余额和订阅现有函数交给面板。会话指定 scope 时缓存没命中便异步补齐，不能拿最后一次其他会话结果填充；只有无会话范围时才使用最后一次快照。

Codex 额度实际先走宿主 appAuth；不成功再试桌面服务、宿主已有订阅会话、历史本地文件。各来源不保证拿到相同的字段，套餐或有效期也不一定有窗口用量。成功分支会遮蔽早先失败，只有都无成功才会优先显示 appAuth 的错误。有出站接口和本地登录记录的宿主不能把这一页当作纯本地显示，访问条件、哪些用户登录及实际授权范围必须自行证实。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:65-89](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/package.json#L65-L89)

移动端面板声明。

<details>
<summary>查看原文（25行）</summary>

```text
  "dshGo": {
    "v": 1,
    "minApp": "1.0.9",
    "title": {
      "zh": "底部信息栏",
      "en": "Bottom info bar"
    },
    "icon": "wallet",
    "contributes": {
      "panels": [
        {
          "id": "info-panel",
          "title": {
            "zh": "底部信息栏",
            "en": "Bottom info bar"
          },
          "icon": "wallet",
          "placement": [
            "chat.panel",
            "session.tab",
            "features"
          ]
        }
      ]
    }
```

</details>

**依据 2 · 源码核查**：[src/host.js:2958-2977](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/host.js#L2958-L2977)

appAuth 动态注入与缺服务回退。

<details>
<summary>查看原文（20行）</summary>

```text
    // appAuth 是可选服务：用 ctx.inject 声明式获取（服务缺席时回调不触发、不抛错；
    // 严禁裸写 ctx.appAuth —— cordis 4 的 Context 是 Proxy，读未声明属性会抛 without inject），
    // 再用 ctx.get 兜底探测一次（inject 回调可能晚于 apply 才触发）。
    let appAuthService = null
    try {
      if (typeof ctx.inject === 'function') {
        ctx.inject(['appAuth'], function (authCtx) {
          const service = authCtx.appAuth
          appAuthService = service && typeof service.usage === 'function' ? service : null
          return function () { appAuthService = null }
        })
      }
    } catch (err) { /* 老宿主没有动态 inject：只走下面的 ctx.get 兜底 */ }

    function appAuthServiceForQuota() {
      if (appAuthService) return appAuthService
      try {
        if (typeof ctx.get === 'function') {
          const service = ctx.get('appAuth')
          if (service && typeof service.usage === 'function') return service
```

</details>

**依据 3 · 源码核查**：[src/host.js:3125-3141](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/host.js#L3125-L3141)

真实额度查询分支。

<details>
<summary>查看原文（17行）</summary>

```text
    async function fetchCodexUsage() {
      // ① appAuth 优先：拿到额度窗口就用它（DSH Go 的唯一可用通道）
      const viaAppAuth = await fetchCodexUsageViaAppAuth();
      if (viaAppAuth && viaAppAuth.data) return viaAppAuth;
      // ② Codex 后端额度：桌面端唯一能拿到窗口百分比的通道
      const viaWham = await fetchCodexUsageFromWham();
      if (viaWham && viaWham.data) return viaWham;
      // ③ 新版 dsh-chatgpt-sub 的 SIWC 会话（没有 Codex 文件也能显示套餐与有效期）
      const fromSession = await fetchCodexUsageFromSession();
      if (fromSession && fromSession.data) return fromSession;
      // ③ 旧版桌面文件通道：取到数据就用文件的数据，不被 appAuth 的失败状态遮住
      const fromFile = fetchCodexUsageFromFile();
      if (fromFile && fromFile.data) return fromFile;
      // ③ 两条都失败：appAuth 存在时返回它的明确原因（「去 DSH App 授权」等），
      //    否则保持桌面原有的 no-key 文案，行为与旧版完全一致。
      if (viaAppAuth && viaAppAuth.error) return viaAppAuth;
      return fromFile;
```

</details>

**依据 4 · 源码核查**：[src/host.js:5721-5732](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/host.js#L5721-L5732)

基础摘要和余额等能力接入原生模块。

<details>
<summary>查看原文（12行）</summary>

```text
    registerNative(ctx, {
      getUsageSummary,
      currentSessionSummary,
      activeBalanceSummary,
      refreshBalanceForNative,
      getSubscriptionSnapshotRpc,
      getBillingSnapshotRpc,
      detectBillingMode,
      modelSelection,
      selectionIsResolved,
      fieldSettings,
    });
```

</details>

**依据 5 · 源码核查**：[src/native.js:336-360](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/native.js#L336-L360)

会话缓存和小面板字段。

<details>
<summary>查看原文（25行）</summary>

```text
  function view(scope, caps) {
    const locale = caps && caps.locale ? caps.locale : ''
    const exact = cache.get(keyOf(scope))
    // A scope-less panel may fall back to the latest poll; a panel for a specific
    // conversation must never show another conversation's numbers.
    const snap = exact || (scope && scope.sessionId ? null : last)
    if (!exact && scope && scope.sessionId) load(scope, false).catch(function () {})
    const chat = chatLabel(locale)
    const labels = {
      provider: tr(locale, 'field.anchorGroup.label', 'Provider & model'),
      mode: tr(locale, 'ui.mode', 'Mode'),
      updated: String(locale).startsWith('zh') ? '更新时间' : 'Updated',
      refresh: tr(locale, 'ui.refresh', 'Refresh'),
      title: tr(locale, 'meta.title', 'Bottom Info Bar'),
    }
    const money = function (m) { return m ? moneyText(m.currency, m.value, fieldSettings && fieldSettings.displayCurrency) : '—' }
    const metrics = []
    if (snap && snap.mode === 'subscription' && snap.windows.length > 0) {
      snap.windows.slice(0, 3).forEach(function (w) {
        metrics.push({ label: windowLabel(locale, w.key), value: percent(w.value) })
      })
      while (metrics.length < 3) {
        if (metrics.length === 1) metrics.push({ label: chat, value: money(snap.session) })
        else metrics.push({ label: plainLabel(locale, 'ui.today'), value: money(snap.today) })
      }
```

</details>

**依据 6 · 源码核查**：[src/native.js:390-403](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/native.js#L390-L403)

实际宿主面板及刷新挂载。

<details>
<summary>查看原文（14行）</summary>

```text
  ctx.inject(['dshGo'], function (goCtx) {
    if (!goCtx || !goCtx.dshGo || typeof goCtx.dshGo.panel !== 'function') return
    goCtx.dshGo.panel('info-panel', {
      view: view,
      actions: {
        refresh: function (event) {
          const scope = event && event.scope && event.scope.sessionId
            ? event.scope
            : { sessionId: recentSession() }
          load(scope, true).catch(function () {})
          return { refresh: true }
        },
      },
    })
```

</details>

#### 缺口

- 没有 Android 和 Desktop 对相同模拟订阅的读数与过期测试
  **影响**：不能保证失败时回执解释同一种授权状态
  **进一步探讨**：在隔离宿主以空授权和模拟不同来源响应核对稳定状态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 账本、宿主 RPC 与更新流程会承担哪些权限和恢复成本？

**研究主题**：工程质量与复用、效果与总成本、缺陷与关键质疑

#### 完整回答

RPC 挂在连接和 Web server 服务出现后。旧宿主提供 requestRejection 时调用它并传播拒绝，新宿主缺该接口时插件沿用宿主默认注册策略，当前源码并未在这处提供独立角色控制。下载账本用 GET，改变状态的操作要求 POST，并限制请求体，再按名称调用实际方法。禁用或卸载不代表账本被清空，代码只关闭写入资源，清除需要设置操作。需要对照实际出站、会话读者和重启后的状态。

自更新引擎初始和缺失配置都默认打开，检查过后仍会记上次检查时间，和是否实际替换分开。替换先取得包、验证负载并再次检查自动安装条件，之后写包和备份；自动关闭或设置页占用会跳过实际安装。不能仅凭主版本显示说明磁盘未换包，需要看 pending 状态及重新装载后的版本。从接线看，取价和刷新所需后台服务、账本持续增长及用户对授权和更新的复核都是需要承担的成本，未实测网络流量或实时报价。

#### 证据与依据

**依据 1 · 源码核查**：[src/host.js:5632-5665](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/host.js#L5632-L5665)

兼容宿主旧接口和默认注册策略，导出端点单独处理。

<details>
<summary>查看原文（34行）</summary>

```text
    // DSH 0.2.3 起 Connection 重构移除了 requestRejection：路由改由注册时的 auth 声明
    // 负责准入（默认 required，未认证请求在框架层被拦），插件这段手工检查在新宿主上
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
              method = decodeURIComponent(path.slice(ROUTE_PREFIX.length + 1));
              if (method === 'downloadUsageRecords') {
                if (req.method !== 'GET') { respond(res, 405, { error: 'downloads require GET' }); return; }
                await streamUsageExport(req, res, url.searchParams.get('format'));
                return;
              }
              const fn = Object.hasOwn(ROUTES, method) ? ROUTES[method] : null;
              if (typeof fn !== 'function') {
```

</details>

**依据 2 · 源码核查**：[src/host.js:5669-5695](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/host.js#L5669-L5695)

POST 约束、请求上限与错误行为。

<details>
<summary>查看原文（27行）</summary>

```text
              if (Object.hasOwn(MUTATING, method) && req.method !== 'POST') {
                respond(res, 405, { error: 'mutating methods require POST' });
                return;
              }
              let args = {};
              if (req.method === 'POST' || req.method === 'PUT') {
                const raw = await readBody(req, 64 * 1024);
                if (raw.length > 0) {
                  try { args = JSON.parse(raw); } catch (e) { respond(res, 400, { error: 'invalid JSON body' }); return; }
                }
              }
              const result = await fn(args);
              respond(res, 200, result);
            } catch (err) {
              const status = (err && err.status) || 500;
              // 500 属未预期错误，必须留痕：否则线上只剩 "internal error"，无从排查
              // （Issue #67 正是因此难以定位）。只记录方法名、错误信息与堆栈——本接口会接触
              // 凭据，严禁把请求体或凭据内容写进日志。
              if (status === 500) {
                console.warn('[dsh-bottom-info-bar] RPC ' + (method || 'unknown') + ' failed: ' + String((err && err.stack) || err));
              }
              if (res.headersSent) { res.destroy(err); return; }
              respond(res, status, { error: status === 500 ? 'internal error' : String((err && err.message) || err) });
            }
          },
        });
        return function () { dispose(); };
```

</details>

**依据 3 · 源码核查**：[src/host.js:5734-5744](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/host.js#L5734-L5744)

定时刷新和卸载留存。

<details>
<summary>查看原文（11行）</summary>

```text
    refreshAllBalances();
    refreshActiveSubscriptions(); // 惰性：无客户端请求过订阅源则不发起网络请求
    refreshActiveBilling(); // v1.7：账单型同样惰性
    refreshActiveModelCatalog(); // M5：启动即拉一次 DSH 目录名（llm 缺失时静默回退，绝不崩溃）
    ctx.interval(refreshAllBalances, 60000);
    ctx.interval(refreshActiveSubscriptions, 60000);
    ctx.interval(refreshActiveBilling, 60000); // v1.7

    // Every bill is already durable. Disposal closes storage; only an explicit settings action clears data.
    // 清理函数是异步的：账本在 worker 线程里，先冲刷并关闭 worker 再放行宿主卸载/退出。
    return async function () {
```

</details>

**依据 4 · 源码核查**：[src/self-update.js:384-406](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/self-update.js#L384-L406)

自动更新默认值及持久状态。

<details>
<summary>查看原文（23行）</summary>

```text
  const autoInstallAllowed = typeof config.autoInstallAllowed === 'function' ? config.autoInstallAllowed : () => true

  // holdVersion：用户回滚过的版本。回滚是「新版有问题」时的逃生门，若重启后 8 秒的自动检查又把它
  // 装回来，等于逃生门自己会关上。因此回滚后只暂缓「正好等于该版本」的更新，更高版本照常进行。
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
          lastError: typeof parsed.lastError === 'string' ? parsed.lastError : null,
          lastCheckAt: typeof parsed.lastCheckAt === 'number' ? parsed.lastCheckAt : null,
        }
      }
    } catch { /* 首次运行或文件损坏：用默认值 */ }
```

</details>

**依据 5 · 源码核查**：[src/self-update.js:489-510](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/self-update.js#L489-L510)

完整性验证、包替换和检查状态。

<details>
<summary>查看原文（22行）</summary>

```text
  async function performUpdate(target, manual) {
    const tarball = await downloadTarball(target.version)
    const files = extractPackageFiles(tarball)
    verifyPayload(files, { integrity: target.integrity, version: target.version, tarball })
    // 用户打开设置页后，即使启动时的自动下载已经开始，也不得在当前页面替换插件文件。
    if (!manual && !autoInstallAllowed()) return false
    const result = applyPayload(files, { packageDir, backupDir: join(backupRoot, target.version), log })
    pruneBackups()
    return !!result
  }

  async function runOnce(options) {
    const manual = !!(options && options.manual)
    const force = !!(options && options.force)
    // 2026-09-26：「看一眼」与「装上去」必须是两个动作。
    // 用户点「检查更新」只是想确认有没有新版，而本引擎从前的 runOnce 只有一条路 —— 检查、下载、
    // 替换一气做完，于是「检查更新」按钮等于「立即安装」（用户原话：「点了一下就直接装好了」）。
    // mode:'check' 在确认远端确实更高之后立刻返回：不下载、不替换、不碰备份、不记 lastError
    // （除非这次检查本身失败），因此它对磁盘是纯读的。
    const checkOnly = !!(options && options.mode === 'check')
    const latest = await fetchLatestRelease()
    state.lastCheckAt = now()
```

</details>

**依据 6 · 源码核查**：[src/self-update.js:552-571](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/self-update.js#L552-L571)

自动停用、设置访问和成功后的状态转移。

<details>
<summary>查看原文（20行）</summary>

```text
    if (!state.autoUpdate && !manual) {
      saveState()
      return Object.assign({}, state, { latest: latest.version, skipped: 'auto-disabled' })
    }
    if (!manual && !autoInstallAllowed()) {
      saveState()
      return Object.assign({}, state, { latest: latest.version, skipped: 'page-visited' })
    }
    try {
      if (!await performUpdate(latest, manual)) {
        saveState()
        return Object.assign({}, state, { latest: latest.version, skipped: 'page-visited' })
      }
      state.pendingVersion = latest.version
      // 装上了一个「不等于暂缓版本」的新版：暂缓自动解除（回滚过的那个旧版本已被越过）
      state.holdVersion = null
      state.updatedAt = now()
      state.lastError = null
      saveState()
      appendLog({ event: 'updated', version: latest.version })
```

</details>

#### 缺口

- 未执行授权矩阵和更新回滚
  **影响**：不能证明处理失败时已正确撤回包或撤销权限
  **进一步探讨**：在独立 Profile 核对无需真实密钥的响应、检查/安装区分和停用后留存

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 试用时怎么防止把底栏直接当作账单，什么额外体验值得检验？

**研究主题**：采用判断、新假设与验证

#### 完整回答

优先用已能手工对账且不会产生真实费用的模拟来源，隔离配置，先核自动更新开关与首次出站，再对照有/无 usage、账户币种与订阅不可用三种状态。比较底栏、原币种导出和供应商明细。面对无法查明的权限、未知账本差异或失效订阅，不让该面板决定支付和报销，退回供应商记录并保留现状。

假设在输入区把估算、供应商确认数与价格日期明确并列，再标出没有 usage 或价格的缺口，可减少把近似值当官方账单。实际写入目前选单一金额，不能把未来并列说成当前能力。可让同一个模拟请求产生不同价格，在两种界面下观察用户是否正确解释差异；若只增加文字却不降低误认或没有可回溯的源数，就放弃方案。

#### 证据与依据

**依据 1 · 源码核查**：[src/host.js:4773-4791](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/host.js#L4773-L4791)

写入只选择其中一种金额及来源标记。

<details>
<summary>查看原文（19行）</summary>

```text
      const billed = costOf(rec, false, accountCurrency);
      // ① 聚合商在 usage 中直接给出的真实金额（如 OpenRouter 的 usage.cost）——
      //    官方报出的钱优先级最高，聚合商场景从此免维护静态价目表；
      // ② 价目表换算（当前各家官方单价）；③ 都没有 → unpriced 待启动回填。
      const reportedCost = parseFiniteNonNegativeAmount(u.cost);
      if (billed == null && reportedCost != null) {
        rec.cost = reportedCost;
        rec.currency = Object.hasOwn(PROVIDER_REPORTED_CURRENCY, rec.provider)
          ? PROVIDER_REPORTED_CURRENCY[rec.provider]
          : modelCurrency(rec.provider, rec.model, accountCurrency);
        rec.pricingStatus = 'priced';
        rec.pricingVersion = 'provider-reported-' + packageVersion();
      } else if (billed != null) {
        rec.currency = modelCurrency(rec.provider, rec.model, accountCurrency);
        rec.cost = billed;
        rec.pricingStatus = 'priced';
        rec.pricingVersion = 'builtin-' + packageVersion();
      } else {
        rec.pricingStatus = 'unpriced';
```

</details>

**依据 2 · 源码核查**：[src/client-bundle.js:330-338](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/client-bundle.js#L330-L338)

已有近似换算提示，可作为对照。

```text
// v1.28：显示货币（displayCurrency，issue #317）。'auto' = 历史行为（默认）：每笔金额
// 按其原生计费币种显示，不换算；选定一种货币后，全部金额按 DISPLAY_CURRENCY_META
// 的内置近似汇率换算显示（非实时汇率），换算过的金额前面带 ~（与「部分未计价 ≈」
// 同一套「界面不冒充精确值」的标记语言）。账本与导出永远保留原生币种。
// 契约：宿主缺字段 / 给出非法值时一律回退 'auto'，任何输入都不得抛错（老宿主 = 老行为）。
const DISPLAY_CURRENCIES = ['auto', 'USD', 'CNY', 'EUR', 'GBP', 'JPY', 'HKD', 'KRW'];
const DEFAULT_DISPLAY_CURRENCY = 'auto';
function normalizeDisplayCurrency(value) {
  return DISPLAY_CURRENCIES.indexOf(value) !== -1 ? value : DEFAULT_DISPLAY_CURRENCY;
```

**依据 3 · 源码核查**：[src/host.js:4824-4833](https://github.com/songoao25/dsh-bottom-info-bar/blob/dd803669710f8afd1b50da5f39ca5576b5aa90eb/src/host.js#L4824-L4833)

无 usage 导致写入缺口。

<details>
<summary>查看原文（10行）</summary>

```text
        let latestUsage = null;
        let sawFinish = false;
        let committed = false;
        async function commitUsage(status) {
          if (committed || !hasUsageTokens(latestUsage)) return;
          committed = true;
          try { await recordUsage(options, latestUsage, status); } catch (err) {
            ledgerError = { kind: 'journal-failed', message: String((err && err.message) || err), at: Date.now() };
            console.warn('[dsh-bottom-info-bar] 本次账单未保存', ledgerError.message);
          }
```

</details>

#### 缺口

- 未验证分列估算及官方金额会改变判断
  **影响**：不能把设想算作已实现对账能力
  **进一步探讨**：用一致模拟样本盲比对账错误和耗时

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

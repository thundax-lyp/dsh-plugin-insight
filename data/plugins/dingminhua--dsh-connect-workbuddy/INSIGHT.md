# DSH Connect WorkBuddy

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4695720](https://github.com/dingminhua/dsh-connect-workbuddy/tree/46957205dda09b30a3a93a736e953ea6951f72de)

<!-- BEGIN META -->
[![GitHub ★ 2,164](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C164&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dingminhua/dsh-connect-workbuddy) [![npm 30d 150,435](https://img.shields.io/static/v1?label=npm+30d&message=150%2C435&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-workbuddy) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-workbuddy)
<!-- END META -->

> **功能**：把本机登录的国内版和国际版 WorkBuddy 模型接入 DSH，提供账号池、模型目录和积分视图。

> **亮点**：[Q01](#research-q01) 将两区 WorkBuddy 模型目录接进同一套 DSH 会话工具。[Q04](#research-q04) 在媒体流中分别处理凭据移动与已提交任务，保留后续核对入口。

> **主要限制**：[Q02](#research-q02) 和 [Q03](#research-q03) 的流输出边界控制的是客户端看到的响应，[Q04](#research-q04) 的媒体状态另须核对提交和实际积分。不能由一次会话输出推断只请求或结算一次。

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
  - [Q01 · 已登录 WorkBuddy 的 DSH 用户如何在会话切到两区模型？](#detail-section-11)
  - [Q02 · 新排序如何保住正在服务的账号，流重试何时不该发生？](#detail-section-12)
  - [Q03 · 可以把适配后的请求和返回当作原始 WorkBuddy 记录吗？](#detail-section-13)
  - [Q04 · 媒体重试为什么按提交阶段区分，管理接口结果可以当作结算吗？](#detail-section-14)
  - [Q05 · 新增加的搜索开关会影响本轮模型还是整个 profile，关闭时怎样恢复？](#detail-section-15)
  - [Q06 · 怎样判断适配收益足够，何时只观察？](#detail-section-16)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已获准使用 WorkBuddy 的 DSH 开发者希望在当前会话选择两区模型并观察账号和积分状态。

以官方 WorkBuddy 客户端和原有 DSH 搜索为参照。适配增加会话内切换能力，实际搜索、模型与结算仍需由服务端记录核查。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 两区模型目录 | 在 DSH 会话选择 WorkBuddy 模型 | 对应区域账号与宿主 llm 服务 |
| 流式响应和账号池 | 处理可用性与有限失败 | 宿主可见结果不构成账单 |
| 可选媒体 | 生图或提交视频任务 | 独立授权，按任务和扣费对照 |
| 可选搜索 | 在 profile 使用 WorkBuddy 搜索 | 开关影响宿主设置，需核对实际恢复 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH llm、Node 与区域会话 | 模型必需 | 装载两区模型 | 暂停模型调用 |
| 合法可用 WorkBuddy 账号 | 上游请求必需 | 访问模型和目录 | 不把目录显示当调用通过 |
| 媒体与搜索独立开关 | 特定操作必需 | 登记工具或接管搜索 | 继续原入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 核对 | 管理员确认环境、权限与模型区域 | 使用获准独立 profile |
| 复核 | 用户记录本次任务预期区域、原始输出和积分 | 可同时回查请求、结果、账单 |
| 退出 | 用户关闭独立功能并回官方 | 确认实际 provider 恢复 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 号和宿主成本未测 | 核对版本授权与区域 | 目录不证明可用 |
| 持续 | 多次上游调用可能分别结算 | 核对账单、结果和记录 | 频率未知 |
| 恢复 | 重复提交与媒体轮询成本未测 | 替代客户端或退出开关 | 状态需单独确认 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 模型衔接 | DSH 可登记两区目录 | 实际账户与服务可用率 |
| 媒体恢复 | 受限换号与提交后流程 | 实测账单和失败范围 |
| 搜索配置 | 默认关闭和接管恢复分支 | 并发改设置是否恢复 |

> **思考**：[Q02](#research-q02) 和 [Q03](#research-q03) 的流输出边界控制的是客户端看到的响应，[Q04](#research-q04) 的媒体状态另须核对提交和实际积分。不能由一次会话输出推断只请求或结算一次。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 将两区 WorkBuddy 模型目录接进同一套 DSH 会话工具。[Q04](#research-q04) 在媒体流中分别处理凭据移动与已提交任务，保留后续核对入口。

两个目录独立装配，媒体提交和后续轮询标识不同状态，搜索配置另外管理。故障审计要按服务、账号、提交状态区分。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 和 [Q03](#research-q03) 的流输出边界控制的是客户端看到的响应，[Q04](#research-q04) 的媒体状态另须核对提交和实际积分。不能由一次会话输出推断只请求或结算一次。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q06](#research-q06) 当前关注已获授权账号在 DSH 中的模型选择和费用归属。需要精确账务、原始消息或稳定退出时先沿用官方客户端。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已核查固定版本的模型适配、账号池、响应边界、可选媒体和搜索接管。真实账号、匿名凭据方案和账单均未验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/account-pool.ts、src/image-tool.ts、src/index.ts、src/shim.ts、src/video-tool.ts、src/web-status.ts、tsdown.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根组件源码，核查两区宿主挂载、账号排序、输出恢复、媒体及可选搜索。未全面审计新增长任务、奖励、原生桥和兼容矩阵。
- 下一步：未来在获准环境用同一公开任务对照原客户端，分开记录上游调用、用户结果和积分账单，未实际执行。

**分析版本**

- **仓库**：[dingminhua/dsh-connect-workbuddy](https://github.com/dingminhua/dsh-connect-workbuddy)
- **版本号**：5.35.1（[固定提交 4695720](https://github.com/dingminhua/dsh-connect-workbuddy/tree/46957205dda09b30a3a93a736e953ea6951f72de)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q06](#research-q06) 提议把匿名账号、上游尝试、输出提交和账单证据连接，用于识别重复提交。仍需真实对账验证。

未来在获准环境用同一公开任务对照原客户端，分开记录上游调用、用户结果和积分账单，未实际执行。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 71 | 27422 | — | — | 625837 |
| .mjs | source | 24 | 5817 | 4115 | 1311 | — |
| .cjs | source | 1 | 140 | 95 | 34 | — |
| .ts | source | 99 | 60406 | 27755 | 30231 | — |
| .tsx | source | 17 | 14118 | 7520 | 6323 | — |
| .ts | test | 201 | 62363 | 42560 | 15073 | — |
| .tsx | test | 51 | 15048 | 9598 | 4426 | — |
| .mjs | example | 1 | 15 | 14 | 0 | — |

</details>

**活跃度**

[![近30天新建 124](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=124&color=737b86&logo=github)](https://github.com/dingminhua/dsh-connect-workbuddy/issues?q=is%3Aissue+created%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z) [![近30天关闭 128](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=128&color=737b86&logo=github)](https://github.com/dingminhua/dsh-connect-workbuddy/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T04%3A48%3A20.777Z..2026-12-01T04%3A48%3A20.777Z)

暂未获取：Issue 未关闭。

统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查 DSH 中 WorkBuddy 两区模型、媒体与搜索能否在明确凭据、失败和结算边界内使用。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已登录 WorkBuddy 的 DSH 用户如何在会话切到两区模型？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

根包导出宿主入口及浏览器设置模块，Cordis 补丁只插入插件。构建明确区分 Node index/bin 和 Web client。宿主各为国内、国际登记一个 llm adapter，同时把两项放在可配置目录。区域关闭在注册后撤下该区路由，因此卡片可见、目录加载、模型可请求是不同环节。相对在官方 WorkBuddy 客户端继续任务，新增的是 DSH 会话内的模型选择和 DSH 工具环境，账号和模型服务仍依赖 WorkBuddy。合格条件是选中预期区域及模型，并取得可解释的输出，而不单看模型名称出现在下拉框。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:18-35](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/package.json#L18-L35)

Node 版本及入口导出。

<details>
<summary>查看原文（18行）</summary>

```text
  "engines": {
    "node": "^22.19.0 || >=24.0.0"
  },
  "main": "lib/index.js",
  "types": "lib/index.d.ts",
  "bin": {
    "dsh-connect-workbuddy": "lib/bin.js"
  },
  "icon": "icons/dsh-connect-workbuddy-128.png",
  "exports": {
    ".": {
      "types": "./lib/index.d.ts",
      "default": "./lib/index.js"
    },
    "./client": "./lib/client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./locale/*.json": "./locale/*.json",
    "./package.json": "./package.json"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-6](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/cordis.patch.yml#L1-L6)

根组件的宿主挂载。

```text
# Register the WorkBuddy provider without changing the profile's default
# model. The plugin reuses the WorkBuddy desktop app's sign-in; no separate
# OAuth flow is started.
- insert:
    - id: dsh-connect-workbuddy
      name: dsh-connect-workbuddy
```

**依据 3 · 源码核查**：[tsdown.config.ts:50-62](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/tsdown.config.ts#L50-L62)

宿主打包。

<details>
<summary>查看原文（13行）</summary>

```text
export default [
  {
    entry: {
      index: 'src/index.ts',
      bin: 'src/bin.ts',
    },
    outDir: 'lib',
    format: ['esm'],
    platform: 'node',
    target: 'es2024',
    fixedExtension: false,
    dts: true,
    clean: true,
```

</details>

**依据 4 · 源码核查**：[tsdown.config.ts:94-100](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/tsdown.config.ts#L94-L100)

浏览器独立打包。

```text
  {
    entry: { client: 'src/client/index.tsx' },
    outDir: 'lib',
    format: ['cjs'],
    platform: 'browser',
    dts: false,
    clean: false,
```

**依据 5 · 源码核查**：[src/index.ts:5394-5420](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/index.ts#L5394-L5420)

两区适配器与可配置目录登记。

<details>
<summary>查看原文（27行）</summary>

```text
        let releaseAdapterCn: (() => void) | undefined
        let releaseAdapterGlobal: (() => void) | undefined
        let releaseDirectory: (() => void) | undefined
        try {
          // Always register the route first: an empty INITIAL registration is
          // invalid (`INVALID_ADAPTER`), while `replace([])` on a live one is
          // explicitly legal. `syncRegionRegistration` below then withdraws the
          // route for a region the user has switched off, in the same synchronous
          // section, so nothing observes the transient route.
          releaseAdapterCn = registration.cn.adapter = ctx.llm.registerAdapter([WORKBUDDY_PROVIDER], adapters.cn.adapter)
          releaseAdapterGlobal = registration.global.adapter = ctx.llm.registerAdapter([WORKBUDDY_GLOBAL_PROVIDER], adapters.global.adapter)
          releaseDirectory = registration.cn.directory = ctx.llm.registerConfigurableProviders([
            {
              provider: WORKBUDDY_PROVIDER,
              displayName: WORKBUDDY_PROVIDER_DISPLAY_NAMES.cn,
              settingsNs,
              settingsPath: [],
              declared: false,
            },
            {
              provider: WORKBUDDY_GLOBAL_PROVIDER,
              displayName: WORKBUDDY_PROVIDER_DISPLAY_NAMES.global,
              settingsNs,
              settingsPath: [],
              declared: false,
            },
          ])
```

</details>

#### 缺口

- 未安装固定 npm 发布物或使用实际账号。
  **影响**：目录与调用接线有源码依据，真实宿主能否发现及调用仍未知。
  **进一步探讨**：用获准账号和隔离 profile 检查区域、模型、实际请求和开关退出。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新排序如何保住正在服务的账号，流重试何时不该发生？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用、效果与总成本

#### 完整回答

排序先区分可用性，随后区分临期与人工顺序，在两边均临期时比较最早失效日期。若日期和前面排序条件相同，可保留当前服务账号，然后才继续余额等键。它解决的是临期打平时余额变化导致的反复切换；不同到期时刻和已不可用账号有各自规则，不是一律固定账号。聊天 shim 的普通跨账号重发入口针对尚未输出的失败，一旦流已经交给宿主，重放会把两段结果拼接。另有一种例外是仅回了待处理标记且尚未交付时启动的恢复，首段可被丢弃并换成新流。无论宿主最终显示几段，上游请求仍可能多次出现，积分和外部执行须另核。

#### 证据与依据

**依据 1 · 源码核查**：[src/account-pool.ts:610-667](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/account-pool.ts#L610-L667)

可用、临期、人工顺序、同期限留任及余额优先级。

<details>
<summary>查看原文（58行）</summary>

```text
  rows.sort((left, right) => {
    if (left._usable !== right._usable) return left._usable ? -1 : 1
    // Among two EXCLUDED accounts: whichever recovers soonest goes first, then
    // the richer one (issue #240).
    //
    // This only ever orders rows that cannot serve — `pickAccount` and the
    // failover loop skip every `excludedBy !== undefined` row before reading
    // its position — so it changes the TABLE, not who is billed. That is the
    // honest scope: the reporter's "prefer the account with the shortest
    // remaining cooldown" cannot mean "bill it", because a cooling account
    // refuses by definition. What it can mean is that the account about to come
    // back is the one at the top of the list, saying so, instead of being
    // buried wherever the credit keys left it.
    //
    // Above `_order` deliberately: a manual rank on a row that cannot serve
    // conveys nothing, and the user's complaint is precisely that they had to
    // hand-sort to get a sensible order. Usable rows are unaffected — both
    // sides carry `Infinity` there and the branch never runs.
    if (!left._usable && !right._usable && left._recoversAt !== right._recoversAt) {
      return left._recoversAt - right._recoversAt
    }
    // Expiring credits before anything else among usable accounts (issue #70).
    if (left._atRisk !== right._atRisk) return left._atRisk ? -1 : 1
    // The user's manual order, only among accounts equal on usability & the
    // at-risk flag — see the doc note about why expiry still outranks it.
    if (left._order !== right._order) return left._order - right._order
    // Both at risk: whichever lapses FIRST goes first.
    if (left._atRisk && right._atRisk && left._expiring !== right._expiring) {
      return left._expiring - right._expiring
    }
    // Both at risk, SAME instant: keep the account that is already serving
    // (issue #347).
    //
    // The next key compares how much is at risk, and the pool itself moves that
    // number: whoever serves spends points, so two accounts whose deadlines tie
    // take turns being "the one with more at risk" and the pool flips on every
    // refresh — measured at one switch per 5-minute window for a day, and it
    // keeps going until both allowances are drained. Since spending either half
    // of the tie loses exactly the same credits, the balance comparison serves
    // no purpose here at all, while each switch costs a full re-prefill of the
    // conversation on an upstream whose prefix cache is per account.
    //
    // Scoped to `_atRisk` on BOTH sides on purpose: when only one side lapses,
    // the branch above already decided, and when neither does, nothing is being
    // lost to a deadline and "who is serving" is not this rule's to override —
    // swapping assets between two healthy accounts is not a loss.
    if (left._atRisk && right._atRisk && left._incumbent !== right._incumbent) {
      return left._incumbent ? -1 : 1
    }
    // Same expiry (or neither at risk): the larger amount at stake wins, which
    // for accounts with nothing expiring falls through to total credits.
    if (left._expiringAmount !== right._expiringAmount) {
      return right._expiringAmount - left._expiringAmount
    }
    if (left.score !== right.score) return right.score - left.score
    if (left._tokenExpiresAtMs !== right._tokenExpiresAtMs) {
      return right._tokenExpiresAtMs - left._tokenExpiresAtMs
    }
```

</details>

**依据 2 · 源码核查**：[src/shim.ts:1908-1918](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/shim.ts#L1908-L1918)

普通换号只面向流输出前失败。

<details>
<summary>查看原文（11行）</summary>

```text
    // Retry the SAME prepared body against the pool's other usable accounts,
    // in the plugin's order, until one serves it or none is left.
    //
    // Only failures raised BEFORE the stream starts reach this loop: `!ok`
    // means the upstream answered non-2xx, so not one byte has been written to
    // the client and a retry cannot splice two responses together. A stream
    // that dies MID-flight (the `body.on('error')` path below) is deliberately
    // not retried — the client already received a partial answer, and
    // replaying it would duplicate output the model may already have acted on.
    // The first attempt always uses the store's own resolution, so a token
    // refresh still happens exactly once, before any retry.
```

</details>

**依据 3 · 源码核查**：[src/shim.ts:2634-2668](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/shim.ts#L2634-L2668)

仅缓冲未交付时允许恢复并丢弃第一段。

<details>
<summary>查看原文（35行）</summary>

```text
    // The one outcome that can only be recognised AFTER the stream: the turn
    // wrote markup and nothing else, so there was never any answer to show.
    // Retrying is safe here for exactly one reason — nothing has been written,
    // because a turn that is still only markup is still being held. That is why
    // the hold exists, and why an ordinary answer never pays for it.
    if (gate !== undefined && !writer.delivered && writer.residueSeen && !controller.signal.aborted) {
      logger?.warn('dsh-connect-workbuddy: the turn produced DSML markup only; retrying it once')
      const retryTried = [...triedAccountIds, workbuddyAccountId(credential)]
      let retryCredential = credential
      for (;;) {
        const attempt = await client.chatStream(retryCredential, prepared, controller.signal, sessionConversationId)
        if (attempt.ok) {
          // The first attempt's held bytes are dropped, not shown: showing them
          // and then the retry would be the two-answers-spliced-together failure
          // the failover loop refuses to risk.
          writer.discard()
          const retried = new RecoveryStream(res, gate, logger)
          await retried.consume(attempt.response.body)
          retried.finish()
          reportFailures()
          return
        }
        recordAttempt(retryCredential, attempt)
        if (!isFailoverWorthy(attempt.kind) || failoverAccount === undefined) break
        if (controller.signal.aborted) break
        const next = await failoverAccount(retryTried).catch(() => undefined)
        if (next === undefined) break
        if (retryTried.includes(workbuddyAccountId(next))) break
        retryTried.push(workbuddyAccountId(next))
        retryCredential = next
      }
      // Nobody could be made to answer: fall back to showing what actually
      // arrived, which is the honest outcome and loses no text.
      logger?.warn('dsh-connect-workbuddy: markup-only retry did not start; showing the original text')
    }
```

</details>

#### 缺口

- 未测打平时的切换频率、缓存和账单变化。
  **影响**：更少换号是代码趋向，无法由可见最终答复推断单次提交或成本。
  **进一步探讨**：用获准录制环境分别观察打平、临期不同、首字节前失败和中途断流。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 可以把适配后的请求和返回当作原始 WorkBuddy 记录吗？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

不应以会话展示代替原记录。该 shim 在请求提交前可能按已有状态选择经处理的正文，错误恢复也可能重新提交经过改变的请求；账号选择本身与正文处理是不同环节。跨供应商历史中的思考块还存在单独的适配路径。响应侧，只有未交付且出现残留标记时才可重新取流，成功后丢弃旧缓冲，重试没有启动则回到实际收到的内容。由此能核查输出可见性的保护意图，但业务内容、原始字节、工具事件或上游结算都应从独立运行原件核对。需要逐字留档时采用能保存原始记录的既有客户端流程。

#### 证据与依据

**依据 1 · 源码核查**：[src/shim.ts:1931-1937](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/shim.ts#L1931-L1937)

请求可能走已处理的正文。

```text
    const startPerturbed = channelPerturbation === 'always' || channelNeedsPerturbation
    const preferred = startPerturbed
      ? perturbChannelFingerprints(prepared, channelPerturbation === 'always') ?? prepared
      : prepared
    let result = await client.chatStream(credential, preferred, controller.signal, sessionConversationId)
    // A refused PERTURBED body means the rule changed under us: fall back to the
    // plain ladder and let it rediscover what works. Without this the plugin
```

**依据 2 · 源码核查**：[src/index.ts:5380-5387](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/index.ts#L5380-L5387)

跨 provider 思考块处理有日志。

```text
                // otherwise count, and the user may be looking for the reason
                // their transcript lost the other provider's working notes.
                ctx.logger.warn(
                  `dsh-connect-workbuddy: dropped ${blocks.length} cross-provider thinking block(s) `
                  + 'before a WorkBuddy request (provider switch); see issue #163',
                )
              }
            },
```

**依据 3 · 源码核查**：[src/shim.ts:2634-2668](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/shim.ts#L2634-L2668)

只在未交付的特定返回中取新流，处理失败仍可回到旧内容。

<details>
<summary>查看原文（35行）</summary>

```text
    // The one outcome that can only be recognised AFTER the stream: the turn
    // wrote markup and nothing else, so there was never any answer to show.
    // Retrying is safe here for exactly one reason — nothing has been written,
    // because a turn that is still only markup is still being held. That is why
    // the hold exists, and why an ordinary answer never pays for it.
    if (gate !== undefined && !writer.delivered && writer.residueSeen && !controller.signal.aborted) {
      logger?.warn('dsh-connect-workbuddy: the turn produced DSML markup only; retrying it once')
      const retryTried = [...triedAccountIds, workbuddyAccountId(credential)]
      let retryCredential = credential
      for (;;) {
        const attempt = await client.chatStream(retryCredential, prepared, controller.signal, sessionConversationId)
        if (attempt.ok) {
          // The first attempt's held bytes are dropped, not shown: showing them
          // and then the retry would be the two-answers-spliced-together failure
          // the failover loop refuses to risk.
          writer.discard()
          const retried = new RecoveryStream(res, gate, logger)
          await retried.consume(attempt.response.body)
          retried.finish()
          reportFailures()
          return
        }
        recordAttempt(retryCredential, attempt)
        if (!isFailoverWorthy(attempt.kind) || failoverAccount === undefined) break
        if (controller.signal.aborted) break
        const next = await failoverAccount(retryTried).catch(() => undefined)
        if (next === undefined) break
        if (retryTried.includes(workbuddyAccountId(next))) break
        retryTried.push(workbuddyAccountId(next))
        retryCredential = next
      }
      // Nobody could be made to answer: fall back to showing what actually
      // arrived, which is the honest outcome and loses no text.
      logger?.warn('dsh-connect-workbuddy: markup-only retry did not start; showing the original text')
    }
```

</details>

#### 缺口

- 未核对真实流中的工具事件是否与改写前逐项等价。
  **影响**：不宜在需要字节保真、工具副作用严格回执的环境采用。
  **进一步探讨**：用不会触发业务操作的合成记录比较源快照、显示与调用审计。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 媒体重试为什么按提交阶段区分，管理接口结果可以当作结算吗？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、效果与总成本、工程质量与复用

#### 完整回答

生图和生视频分别按当次配置与已授权区域选凭据，新版先走账号池选择。工具层仅把额度耗尽与限流类失败交给账号切换，宿主记录失败并排除已试账号；其他错误返回。视频如果已取得任务 ID，后续继续用提交成功时的凭据轮询及下载，避免为一个待查任务重新提交。各媒体工具仍是明确启用后才交给模型调用，并无由代码证明的实际单次账单。管理状态由宿主路由按 HTTP 方法和本地检查放行，部分读取兼容主机版本的匿名声明，其含义不能扩展到共享代理部署。请求三阶段结果和积分显示需与服务端账单分别核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2881-2921](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/index.ts#L2881-L2921)

媒体逐区开关、池选、错误记录与已试账号。

<details>
<summary>查看原文（41行）</summary>

```text
  const toolCredential = (optIn: ToolOptIn) => async (): Promise<WorkBuddyCredential | undefined> => {
    const live = current()
    for (const region of REGION_KEYS) {
      if (!regionEnabled(live, region)) continue
      if (regionStateOf(live, region)[optIn] !== true) continue
      // ISSUE #351: 媒体工具取凭据前和聊天请求一样按池排序选号。这样只发
      // 生图/生视频、从不发聊天的 profile 也会得到池选中的账号，而不是
      // 一直退回桌面 App 当前登录的那个（可能是 0 积分账号）。
      await applyPoolSelection(region).catch(() => undefined)
      try { return await stacks[region].store.resolve() } catch { continue }
    }
    return undefined
  }

  /**
   * ISSUE #351: 媒体工具在「额度耗尽 / 限流」后换下一个池内账号。
   *
   * 先把这次失败写回账号池（这样下一次选号会避开它，和聊天路径同一套测量），
   * 再从池里挑一个没试过的账号。返回 undefined 表示没得换，工具就把原错误
   * 抛给用户。只由媒体工具的 deps 调用，不改聊天路径。
   */
  const mediaFailover = (optIn: ToolOptIn) => async (
    failed: WorkBuddyCredential,
    code: string,
    triedUids: readonly string[] = [],
  ): Promise<WorkBuddyCredential | undefined> => {
    const region = regionOf(failed.domain)
    if (!regionEnabled(current(), region) || regionStateOf(current(), region)[optIn] !== true) {
      return undefined
    }
    const status = code === 'OUT_OF_CREDIT' ? 400 : 429
    const kind: UpstreamErrorKind = code === 'OUT_OF_CREDIT' ? 'hard_credit' : 'soft_rate'
    // message 带上可识别的 code，让 recordAccountFailure → outcomeOfFailure 判对
    // （out-of-credit / rate-limited），不要落进 failed/unavailable。
    const message = code === 'OUT_OF_CREDIT'
      ? 'code 14018: 额度用尽，请购买加量包'
      : 'HTTP 429: soft rate limit'
    await recordAccountFailure(region, failed.uid, { status, kind, message })
    // 传全部已试过的账号，避免两个都额度耗尽时 A→B→A 无限轮换。
    return failoverAccountFor(region, triedUids)
  }
```

</details>

**依据 2 · 源码核查**：[src/image-tool.ts:473-505](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/image-tool.ts#L473-L505)

生图错误限定及调用重试。

<details>
<summary>查看原文（33行）</summary>

```text
 * 那是请求本身的问题，换个账号不会更好。
 */
function failoverCodeOf(error: unknown): string | undefined {
  if (!(error instanceof WorkBuddyImageError)) return undefined
  return error.code === 'OUT_OF_CREDIT' || error.code === 'RATE_LIMIT'
    ? error.code
    : undefined
}

/**
 * 用池内账号重试一次真正花钱的调用（issue #351）。
 *
 * 只包 generateImage / editImage：目录读取、参数准备不依赖账号额度，不必重做。
 * `resolveNextCredential` 由宿主提供，内部负责写回池测量、跳过试过的账号；工具
 * 只拿下一个凭据。缺席（老宿主/单测）时退化成单次调用，行为完全不变。
 */
async function withAccountFailover<T>(
  credential: WorkBuddyCredential,
  run: (credential: WorkBuddyCredential) => Promise<T>,
  deps: ImageToolDeps,
): Promise<T> {
  let current = credential
  const tried: string[] = []
  for (;;) {
    try {
      return await run(current)
    } catch (error: unknown) {
      const code = failoverCodeOf(error)
      if (code === undefined || deps.resolveNextCredential === undefined) throw error
      tried.push(current.uid)
      const next = await deps.resolveNextCredential(current, code, tried)
      if (next === undefined || tried.includes(next.uid)) throw error
      current = next
```

</details>

**依据 3 · 源码核查**：[src/video-tool.ts:344-370](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/video-tool.ts#L344-L370)

视频仅提交阶段走受限换号。

<details>
<summary>查看原文（27行）</summary>

```text
function failoverCodeOf(error: unknown): string | undefined {
  if (!(error instanceof WorkBuddyVideoError)) return undefined
  return error.code === 'OUT_OF_CREDIT' || error.code === 'RATE_LIMIT'
    ? error.code
    : undefined
}

/** 提交阶段用池内账号重试（issue #351）；`resolveNextCredential` 缺席时退化成单次。 */
async function withSubmitFailover<T>(
  credential: WorkBuddyCredential,
  run: (credential: WorkBuddyCredential) => Promise<T>,
  deps: VideoToolDeps,
): Promise<T> {
  let current = credential
  const tried: string[] = []
  for (;;) {
    try {
      return await run(current)
    } catch (error: unknown) {
      const code = failoverCodeOf(error)
      if (code === undefined || deps.resolveNextCredential === undefined) throw error
      tried.push(current.uid)
      const next = await deps.resolveNextCredential(current, code, tried)
      if (next === undefined || tried.includes(next.uid)) throw error
      current = next
    }
  }
```

</details>

**依据 4 · 源码核查**：[src/video-tool.ts:746-760](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/video-tool.ts#L746-L760)

任务交付后沿提交凭据处理。

<details>
<summary>查看原文（15行）</summary>

```text
        // 真正的请求从这里开始——置位 sent，此后任何失败都算花钱、进冷却。
        sent = true
        // 提交阶段额度耗尽 / 限流时换池内下一个账号重试（#351）；轮询/下载
        // 阶段失败不换（任务已建、钱已花）。换号与写池由宿主的
        // resolveNextCredential 负责；提交成功后后续步骤一律用最终那个凭据。
        const billingCredential = await withSubmitFailover(credential, async submitCredential => {
          return { credential: submitCredential, submission: await deps.submitVideo(submitCredential, request, signal) }
        }, deps)
        const outcome = await deps.pollVideoTask(billingCredential.credential, billingCredential.submission.taskId, signal)
        const paths: string[] = []
        for (const url of outcome.videos) {
          const local = await deps.downloadVideo(billingCredential.credential, url, signal)
          paths.push(pathToFileURL(local).href)
        }
        const mode = imageInput === undefined ? 'text-to-video' : 'image-to-video'
```

</details>

**依据 5 · 源码核查**：[src/web-status.ts:1974-2007](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/web-status.ts#L1974-L2007)

路由兼容声明、方法和本地请求检查。

<details>
<summary>查看原文（34行）</summary>

```text
        /**
         * Route admission, introduced by `@deepseek-ai/dsh-host-webserver`
         * 0.2.3-alpha.1 and defaulted to `required` there.
         *
         * ISSUE #294. Before 0.2.3 the host had NO admission layer at all, so
         * every loopback route was reachable by the host's in-process `fetch`
         * (which carries no browser session cookie). From 0.2.3 the same
         * in-process read is 401 unless the route declares `auth: 'anonymous'`.
         * The two read routes the host consumes (`usage`, `account-credits`)
         * still do their OWN loopback check in this skeleton, so declaring
         * anonymous there states an existing fact rather than widening access.
         *
         * OPTIONAL and untyped here on purpose: our installed peer can be 0.2.2
         * (whose `WebRoute` has no `auth`), and a 0.2.2 host ignores the extra
         * key at runtime. Passing it through one place keeps every call site
         * version-neutral — no cast, no conditional, no peer bump.
         */
        auth?: 'anonymous',
      },
      run: (req: IncomingMessage, res: ServerResponse) => Promise<void> | void,
    ): void {
      route({
        kind: 'exact',
        path: spec.path,
        ...spec.auth === undefined ? {} : { auth: spec.auth },
        handler: async (req: IncomingMessage, res: ServerResponse) => {
          if (req.method !== spec.method) return json(res, 405, { error: 'method not allowed' })
          if (!requireLoopback(req, res, deps)) return
          if (spec.ready !== undefined && !spec.ready(res)) return
          try {
            await run(req, res)
          } catch (error: unknown) {
            json(res, 500, { error: safeMessage(error) })
          }
```

</details>

#### 缺口

- 未获取媒体账号的真实扣费或代理权限结果。
  **影响**：局部失败码可以解释分支，不能证明所有失败都没有扣费或路由适合共享环境。
  **进一步探讨**：用预算受限的批准测试账号同时记录提交 ID、响应和账单。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 新增加的搜索开关会影响本轮模型还是整个 profile，关闭时怎样恢复？

**研究主题**：功能与机制、依赖、兼容与流程、缺陷与关键质疑

#### 完整回答

搜索开关带来独立的 WorkBuddy 搜索 provider。先按调用的模型提供方确定首选区域，找不到当前区已登录账号时尝试其他启用区；这与媒体工具自身的逐区授权判定不是一回事。启用开关并成功登记以后可编辑宿主 web.searchProvider，所以实际影响是该 profile 的搜索选择，不能假设只影响当前会话。关闭时注销 provider 并尝试恢复旧设置，若进程中断遗留自己的配置、下次启动开关为关可清理。该恢复还有异步失败路径，会记日志。建议关注必须固定搜索区域或要求退出后立即恢复的场景。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2972-2995](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/index.ts#L2972-L2995)

独立 provider 及优先区失败后的其他启用区路径。

<details>
<summary>查看原文（24行）</summary>

```text
    let web: { registerSearchProvider(provider: ReturnType<typeof createWorkBuddySearchProvider>): () => void } | undefined
    let disposeSearch: (() => void) | undefined
    /** 接管前的 host 设置快照，只记录一次，用于精确恢复。 */
    let savedHostSetting: { user?: Record<string, unknown>, base?: Record<string, unknown> } | undefined
    /** 防止两个 inject 回调并发时重复接管。 */
    let takeoverInFlight = false
    const provider = createWorkBuddySearchProvider({
      resolveCredential: async (llmProvider?: string): Promise<WorkBuddyCredential> => {
        const live = current()
        // `workbuddy-global` → global；`workbuddy` → cn；未指定时按 REGION_KEYS
        // 顺序取第一个已启用且有账号的区。
        const preferred: WorkBuddyRegion | undefined =
          llmProvider === WORKBUDDY_GLOBAL_PROVIDER ? 'global'
            : llmProvider === WORKBUDDY_PROVIDER ? 'cn'
              : undefined
        const order: readonly WorkBuddyRegion[] = preferred === undefined
          ? REGION_KEYS
          : [preferred, ...REGION_KEYS.filter(region => region !== preferred)]
        for (const region of order) {
          if (!regionEnabled(live, region)) continue
          try { return await stacks[region].store.resolve() } catch { continue }
        }
        throw new Error('dsh-connect-workbuddy: no signed-in WorkBuddy account is available for web search')
      },
```

</details>

**依据 2 · 源码核查**：[src/index.ts:3064-3084](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/index.ts#L3064-L3084)

恢复保存的设置或清理遗留配置。

<details>
<summary>查看原文（21行）</summary>

```text
    /** 关掉开关 / 卸载时恢复宿主原来的搜索提供方。 */
    const restoreHostProvider = async (): Promise<void> => {
      const settings = asWebSettings()
      if (settings === undefined) return
      try {
        if (hostProviderTakenOver) {
          await applyProviderSetting(settings, restorePlan(savedHostSetting, WORKBUDDY_SEARCH_PROVIDER_ID))
        } else {
          // 启动自愈：上一轮进程退出时 dispose 没跑，宿主可能仍指向我们的 id
          // （mutate 已落盘）。开关当前是关的，就主动 unset 收回。
          const entry = webEntry(settings)
          const currentValue = entry?.user?.[SEARCH_PROVIDER_PATH[0]]
          if (currentValue === WORKBUDDY_SEARCH_PROVIDER_ID) {
            await applyProviderSetting(settings, { kind: 'unset' })
          }
        }
        hostProviderTakenOver = false
        savedHostSetting = undefined
      } catch (error: unknown) {
        ctx.logger.warn('dsh-connect-workbuddy: could not restore web.searchProvider after disabling WorkBuddy search', error)
      }
```

</details>

**依据 3 · 源码核查**：[src/index.ts:3086-3114](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/index.ts#L3086-L3114)

开关、注册、注销与触发恢复。

<details>
<summary>查看原文（29行）</summary>

```text
    const syncSearch = (): void => {
      searchGeneration += 1
      const generation = searchGeneration
      const wanted = unwrapVolatile(current().webSearch)?.enabled === true
      if (wanted) {
        if (disposeSearch === undefined && web !== undefined) {
          try {
            disposeSearch = web.registerSearchProvider(provider)
          } catch (error: unknown) {
            ctx.logger.warn('dsh-connect-workbuddy: could not register the WorkBuddy search provider', error)
          }
        }
        if (!hostProviderTakenOver) void takeOverHostProvider(generation)
        return
      }
      if (disposeSearch !== undefined) {
        disposeSearch()
        disposeSearch = undefined
      }
      // 关掉时恢复 / 启动自愈，无论 provider 是否已注册（settings 可能后到）。
      void restoreHostProvider()
    }
    ctx.inject(['web'], (webCtx) => {
      web = (webCtx as unknown as { web?: typeof web }).web
      if (web === undefined) return
      syncSearch()
      webCtx.effect(() => () => {
        disposeSearch?.()
        disposeSearch = undefined
```

</details>

#### 缺口

- 未运行真实 profile 的并行改设置或中断重启。
  **影响**：代码表明有恢复路径，但不能承诺所有时序都回到原 provider。
  **进一步探讨**：在可丢弃 profile 记录切换前后实际 provider 和设置版本。

<a id="research-q06"></a>

<a id="detail-section-16"></a>

### Q06 · 怎样判断适配收益足够，何时只观察？

**研究主题**：采用判断、新假设与验证、效果与总成本、贡献与相对优势

#### 完整回答

继续观察适用于已获准在 DSH 使用 WorkBuddy、又需要保留其模型选择的团队。先用同一公开任务比较官方客户端和 DSH 工作流，逐项核对模型及区域、完成结果和是否发生重发。媒体和 Web 搜索在样本之外保持关闭，必要时再用明确授权的预算和单独 profile 分别验证。假设是把去身份化账号、首段是否已向宿主交付、是否存在第二次上游调用和账单确认写在一条记录，能帮操作员分辨一次答案与重复提交；若该记录漏掉已发生的上游提交，或不能与同一账单条目对齐，就拒绝规模化采用。相较直接用官方客户端，适配可能减少切换界面，但排障、权限与记录也可能抵消时间收益。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:5394-5420](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/index.ts#L5394-L5420)

两个模型目录可作为同任务对照。

<details>
<summary>查看原文（27行）</summary>

```text
        let releaseAdapterCn: (() => void) | undefined
        let releaseAdapterGlobal: (() => void) | undefined
        let releaseDirectory: (() => void) | undefined
        try {
          // Always register the route first: an empty INITIAL registration is
          // invalid (`INVALID_ADAPTER`), while `replace([])` on a live one is
          // explicitly legal. `syncRegionRegistration` below then withdraws the
          // route for a region the user has switched off, in the same synchronous
          // section, so nothing observes the transient route.
          releaseAdapterCn = registration.cn.adapter = ctx.llm.registerAdapter([WORKBUDDY_PROVIDER], adapters.cn.adapter)
          releaseAdapterGlobal = registration.global.adapter = ctx.llm.registerAdapter([WORKBUDDY_GLOBAL_PROVIDER], adapters.global.adapter)
          releaseDirectory = registration.cn.directory = ctx.llm.registerConfigurableProviders([
            {
              provider: WORKBUDDY_PROVIDER,
              displayName: WORKBUDDY_PROVIDER_DISPLAY_NAMES.cn,
              settingsNs,
              settingsPath: [],
              declared: false,
            },
            {
              provider: WORKBUDDY_GLOBAL_PROVIDER,
              displayName: WORKBUDDY_PROVIDER_DISPLAY_NAMES.global,
              settingsNs,
              settingsPath: [],
              declared: false,
            },
          ])
```

</details>

**依据 2 · 源码核查**：[src/shim.ts:2639-2663](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/shim.ts#L2639-L2663)

宿主单份返回可能跨多次尝试。

<details>
<summary>查看原文（25行）</summary>

```text
    if (gate !== undefined && !writer.delivered && writer.residueSeen && !controller.signal.aborted) {
      logger?.warn('dsh-connect-workbuddy: the turn produced DSML markup only; retrying it once')
      const retryTried = [...triedAccountIds, workbuddyAccountId(credential)]
      let retryCredential = credential
      for (;;) {
        const attempt = await client.chatStream(retryCredential, prepared, controller.signal, sessionConversationId)
        if (attempt.ok) {
          // The first attempt's held bytes are dropped, not shown: showing them
          // and then the retry would be the two-answers-spliced-together failure
          // the failover loop refuses to risk.
          writer.discard()
          const retried = new RecoveryStream(res, gate, logger)
          await retried.consume(attempt.response.body)
          retried.finish()
          reportFailures()
          return
        }
        recordAttempt(retryCredential, attempt)
        if (!isFailoverWorthy(attempt.kind) || failoverAccount === undefined) break
        if (controller.signal.aborted) break
        const next = await failoverAccount(retryTried).catch(() => undefined)
        if (next === undefined) break
        if (retryTried.includes(workbuddyAccountId(next))) break
        retryTried.push(workbuddyAccountId(next))
        retryCredential = next
```

</details>

**依据 3 · 源码核查**：[src/video-tool.ts:746-760](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/video-tool.ts#L746-L760)

媒体有独立提交任务及后续状态。

<details>
<summary>查看原文（15行）</summary>

```text
        // 真正的请求从这里开始——置位 sent，此后任何失败都算花钱、进冷却。
        sent = true
        // 提交阶段额度耗尽 / 限流时换池内下一个账号重试（#351）；轮询/下载
        // 阶段失败不换（任务已建、钱已花）。换号与写池由宿主的
        // resolveNextCredential 负责；提交成功后后续步骤一律用最终那个凭据。
        const billingCredential = await withSubmitFailover(credential, async submitCredential => {
          return { credential: submitCredential, submission: await deps.submitVideo(submitCredential, request, signal) }
        }, deps)
        const outcome = await deps.pollVideoTask(billingCredential.credential, billingCredential.submission.taskId, signal)
        const paths: string[] = []
        for (const url of outcome.videos) {
          const local = await deps.downloadVideo(billingCredential.credential, url, signal)
          paths.push(pathToFileURL(local).href)
        }
        const mode = imageInput === undefined ? 'text-to-video' : 'image-to-video'
```

</details>

**依据 4 · 源码核查**：[src/index.ts:3086-3114](https://github.com/dingminhua/dsh-connect-workbuddy/blob/46957205dda09b30a3a93a736e953ea6951f72de/src/index.ts#L3086-L3114)

Web 搜索有另外的 profile 状态。

<details>
<summary>查看原文（29行）</summary>

```text
    const syncSearch = (): void => {
      searchGeneration += 1
      const generation = searchGeneration
      const wanted = unwrapVolatile(current().webSearch)?.enabled === true
      if (wanted) {
        if (disposeSearch === undefined && web !== undefined) {
          try {
            disposeSearch = web.registerSearchProvider(provider)
          } catch (error: unknown) {
            ctx.logger.warn('dsh-connect-workbuddy: could not register the WorkBuddy search provider', error)
          }
        }
        if (!hostProviderTakenOver) void takeOverHostProvider(generation)
        return
      }
      if (disposeSearch !== undefined) {
        disposeSearch()
        disposeSearch = undefined
      }
      // 关掉时恢复 / 启动自愈，无论 provider 是否已注册（settings 可能后到）。
      void restoreHostProvider()
    }
    ctx.inject(['web'], (webCtx) => {
      web = (webCtx as unknown as { web?: typeof web }).web
      if (web === undefined) return
      syncSearch()
      webCtx.effect(() => () => {
        disposeSearch?.()
        disposeSearch = undefined
```

</details>

#### 缺口

- 没有同条件真实任务、失败恢复和积分对账。
  **影响**：目前适合观察机制，无法支持敏感内容、付费媒体或正式工作流推荐。
  **进一步探讨**：先获授权，再测每个合格任务的实际请求次数、人工总时和结算。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

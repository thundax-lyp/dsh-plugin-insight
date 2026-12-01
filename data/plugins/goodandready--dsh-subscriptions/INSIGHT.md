# dsh-subscriptions

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[fc5f3fe](https://github.com/GooDAnDReaDY/dsh-subscriptions/tree/fc5f3fe51582b1b46d92de2d677b8809faccc35e)

<!-- BEGIN META -->
[![GitHub ★ 29](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=29&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/GooDAnDReaDY/dsh-subscriptions) [![npm 30d 21,643](https://img.shields.io/static/v1?label=npm+30d&message=21%2C643&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@goodandready/dsh-subscriptions) [![最新发布 2026-11-21](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-21&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@goodandready/dsh-subscriptions)
<!-- END META -->

> **功能**：在 DSH 集中显示已连接订阅账号的模型、配额和运行状态，并提供进程内服务。

> **亮点**：[Q01](#research-q01) 要判断哪个已授权订阅还适合普通开发任务的使用者，可从一个面板看账号状态。 槽位和时间集中可能减少页面切换，未测供应商状态一致率或总复核工时。

> **主要限制**：[Q02](#research-q02) 未用供应商账单或不同消耗曲线复查估算与提醒。 [Q04](#research-q04) 必须以当次外部状态或真实产物单独回查。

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
  - [Q01 · 面板的状态从哪里来？](#detail-section-11)
  - [Q02 · 估算续航和账号可用性等于真实计费吗？](#detail-section-12)
  - [Q03 · 单账号试用的依赖及退出是什么？](#detail-section-13)
  - [Q04 · 面板能否减少状态排查时间？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：维护者希望在一个 DSH 配置中核对获授权账号的连接与用量，无需多次切换服务界面。

官方客户端或供应商控制台可核实时限与真实计费，集中视图可作为面板对照。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

| 能力 | 作用 |
| --- | --- |
| 模型和宿主服务 | 加载已授权账户的模型适配器。 |
| 状态面板 | 投影授权账号的状态和配额。 |

**流程与依赖**

| 依赖 | 用途 | 失败时 |
| --- | --- | --- |
| 已许可的账号及供应商模式 | 建立受支持服务 | 回官方工具 |
| 兼容 DSH、网络 | 加载适配器和视图 | 禁用集成 |

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 连接 | 临时 profile 加已授权账号 | 状态与官方一致 |
| 查看 | 对照同一窗口的配额状态 | 记录更新时间和差异 |
| 退出 | 断开并确认宿主移除 | 恢复官方方式 |

**效果与成本**

| 阶段 | 资源和人工 | 未知 |
| --- | --- | --- |
| 初用 | 登录、授权、对应供应商核查 | 配置时长 |
| 运行 | 状态刷新和健康巡查 | 用量和实际收费 |
| 退出 | 检查本地账号状态和移除 | 清理时长 |

| 效果 | 机制 | 未知 |
| --- | --- | --- |
| 订阅可视化 | 按槽位计算窗口和剩余 | 时效 |
| 集中状态 | 宿主模型适配接线 | 兼容覆盖 |

> **思考**：[Q02](#research-q02) 未用供应商账单或不同消耗曲线复查估算与提醒。 [Q04](#research-q04) 必须以当次外部状态或真实产物单独回查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 要判断哪个已授权订阅还适合普通开发任务的使用者，可从一个面板看账号状态。 槽位和时间集中可能减少页面切换，未测供应商状态一致率或总复核工时。

[Q01](#research-q01) [Q04](#research-q04) 运行期间若入口、来源或报告不全，优先诊断可见状态与实际证明的差别。没有同账号同时间的实测对照。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 未用供应商账单或不同消耗曲线复查估算与提醒。 [Q04](#research-q04) 必须以当次外部状态或真实产物单独回查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先在一个已授权账号上只观察已经公开或允许查看的状态，不新增外部通知。以官方账户页为结论基准，遇到空缺、突然变化或授权不清晰就退出。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码与研究边界已核对。实际宿主运行、收益和目标环境兼容性待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、lib/index.js、lib/accounts-view.js、README.zh.md 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态源码。未运行凭据生命周期和状态请求。
- 下一步：未运行目标代码、真实宿主或外部服务。对照真实状态、读数来源和人工定位时间，保留失败情形。

**分析版本**

- **仓库**：[GooDAnDReaDY/dsh-subscriptions](https://github.com/GooDAnDReaDY/dsh-subscriptions)
- **版本号**：0.9.6（[固定提交 fc5f3fe](https://github.com/GooDAnDReaDY/dsh-subscriptions/tree/fc5f3fe51582b1b46d92de2d677b8809faccc35e)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 待验证假设是并列供应商确认时间、是否有来源数据和内部估算的标记可以减少误判。设置缺额度数据、近期用量突变、恢复路径三组对照，记录分类准确性和人工复核耗时。如果面板的空缺让用户反复误认为可用、通知范围不能核准，或实际更难核对，就只看原页面。

未运行目标代码、真实宿主或外部服务。对照真实状态、读数来源和人工定位时间，保留失败情形。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .mjs | source | 1 | 335 | 316 | 7 | — |
| .md | source | 4 | 3595 | — | — | 36056 |
| .js | source | 164 | 33987 | 29854 | 2324 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/GooDAnDReaDY/dsh-subscriptions/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=8&color=737b86&logo=github)](https://github.com/GooDAnDReaDY/dsh-subscriptions/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 8](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=8&color=737b86&logo=github)](https://github.com/GooDAnDReaDY/dsh-subscriptions/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核对用户对自有、已授权账号的订阅状态可见性、配额含义与失效边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 面板的状态从哪里来？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

要判断哪个已授权订阅还适合普通开发任务的使用者，可从一个面板看账号状态。宿主先注册适配器生命周期，再将账号存储、更新状态、模型调度和视图服务接通；视图逐个处理当前槽位，从存储取账号描述，有专门的账号补充路径，并把该槽位的活动与排队观测合到一处。缺队列统计时界面使用空计数，存储 Blob 读取也是尽力而为。因此面板能减少在多个账号页面间切换，但空计数和可见槽位不能独立证明供应商已经就绪，更不能以显示账号替代实际授权及服务端配额。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:398-411](https://github.com/GooDAnDReaDY/dsh-subscriptions/blob/fc5f3fe51582b1b46d92de2d677b8809faccc35e/lib/index.js#L398-L411)

适配器接入宿主生命周期。

<details>
<summary>查看原文（14行）</summary>

```text
    syncOllama,
    stripLegacySlots,
    ollamaFallback: ollamaFallbackStream,
    concurrencyQueue,
  })
  const { syncAdapter, reconcileSlots, refreshModels, cascadeFallbackStream } = adapterManager
  adapterManager.registerAdapterLifecycle()

  const subscriptions = createSubscriptionsService({
    live,
    listAccounts: (provider) => store.listAccounts(provider),
    loadBlob: (ref) => store.loadBlob(ref),
    ensureFresh: (provider, blob, ref) => store.ensureFresh(provider, blob, ref),
    vendorConfig: (provider) => vendorConfig(provider, live()),
```

</details>

**依据 2 · 源码核查**：[lib/accounts-view.js:77-92](https://github.com/GooDAnDReaDY/dsh-subscriptions/blob/fc5f3fe51582b1b46d92de2d677b8809faccc35e/lib/accounts-view.js#L77-L92)

从槽位投影状态。

<details>
<summary>查看原文（16行）</summary>

```text
export async function createAccountsView({ live, store, fetch, pmL, pmE, concurrencyQueue = defaultConcurrencyQueue, history = null }) {
  const out = []
  const qStats = (concurrencyQueue && typeof concurrencyQueue.stats === 'function') ? concurrencyQueue.stats() : null
  const now = Date.now()
  for (const slot of normalizeSlots(live().slots)) {
    const rawInfo = await store.describeRef(slot.ref)
    const info = await enrichAntigravityAccount(slot, rawInfo, store, fetch)
    const effectiveResetAt = computeEffectiveResetAt(info, slot.provider)
    const resetCountdown = effectiveResetAt ? formatRollingCountdown(effectiveResetAt, 'en') : ''
    const slotQ = (qStats && qStats.byKey && qStats.byKey[slot.ref]) || { active: 0, queued: 0 }

    let blob = null
    try { blob = await store.loadBlob(slot.ref) } catch (err) { ignoreError("accounts-view.js: best effort", err) }

    // #556: Capability matrix
    const capabilities = inspectAccountCapabilities(slot.provider, blob, info)
```

</details>

**依据 3 · 源码核查**：[lib/accounts-view.js:110-114](https://github.com/GooDAnDReaDY/dsh-subscriptions/blob/fc5f3fe51582b1b46d92de2d677b8809faccc35e/lib/accounts-view.js#L110-L114)

从历史用量估计续航。

```text
    // #559: Quota pacing runway
    const remPct = info.quota?.remainingPercent != null
      ? Number(info.quota.remainingPercent)
      : (info.usagePercent != null ? Math.max(0, 100 - Number(info.usagePercent)) : null)
    const runway = calculatePacingRunway(remPct, info.pacePerHour, effectiveResetAt, now)
```

#### 缺口

- 账号状态与队列只能证明插件采集面，未实测服务端授权及同步。
  **影响**：不能将源码观察升级为实际运行或收益。
  **进一步探讨**：核对批准账户的槽位、原页面状态和显示时间。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 估算续航和账号可用性等于真实计费吗？

**研究主题**：工程质量与复用、缺陷与关键质疑

#### 完整回答

视图先计算有效重置时间，再从剩余比例、近期消耗速度和时间估算续航。若没有明确剩余比例，代码可用已使用百分比推导；若两者都没有则传未知。另一路根据账号记录推导付款状态，逾期或失败分支可尝试通知配置的 webhook。账户状态提示、用量推算、账单分别使用不同资料；没有测到异常不意味着付款成功，阶段性消耗也可能令续航偏离。用供应商原页面独立验收时间、单位和实际额度。此处不研究突破服务限制、切换来绕过计量或自动执行写入。

#### 证据与依据

**依据 1 · 源码核查**：[lib/accounts-view.js:77-86](https://github.com/GooDAnDReaDY/dsh-subscriptions/blob/fc5f3fe51582b1b46d92de2d677b8809faccc35e/lib/accounts-view.js#L77-L86)

账号视图记录可计算的重置时间。

<details>
<summary>查看原文（10行）</summary>

```text
export async function createAccountsView({ live, store, fetch, pmL, pmE, concurrencyQueue = defaultConcurrencyQueue, history = null }) {
  const out = []
  const qStats = (concurrencyQueue && typeof concurrencyQueue.stats === 'function') ? concurrencyQueue.stats() : null
  const now = Date.now()
  for (const slot of normalizeSlots(live().slots)) {
    const rawInfo = await store.describeRef(slot.ref)
    const info = await enrichAntigravityAccount(slot, rawInfo, store, fetch)
    const effectiveResetAt = computeEffectiveResetAt(info, slot.provider)
    const resetCountdown = effectiveResetAt ? formatRollingCountdown(effectiveResetAt, 'en') : ''
    const slotQ = (qStats && qStats.byKey && qStats.byKey[slot.ref]) || { active: 0, queued: 0 }
```

</details>

**依据 2 · 源码核查**：[lib/accounts-view.js:110-114](https://github.com/GooDAnDReaDY/dsh-subscriptions/blob/fc5f3fe51582b1b46d92de2d677b8809faccc35e/lib/accounts-view.js#L110-L114)

从使用率估剩余。

```text
    // #559: Quota pacing runway
    const remPct = info.quota?.remainingPercent != null
      ? Number(info.quota.remainingPercent)
      : (info.usagePercent != null ? Math.max(0, 100 - Number(info.usagePercent)) : null)
    const runway = calculatePacingRunway(remPct, info.pacePerHour, effectiveResetAt, now)
```

**依据 3 · 源码核查**：[README.zh.md:158-176](https://github.com/GooDAnDReaDY/dsh-subscriptions/blob/fc5f3fe51582b1b46d92de2d677b8809faccc35e/README.zh.md#L158-L176)

作者描述诊断和数据展示边界。

<details>
<summary>查看原文（19行）</summary>

```text
### 诊断、健康与遥测

* **鉴权诊断器** — 解析服务商鉴权与连接错误（Cloudflare `403` / 地区限制、令牌过期、会话失效、模型权限不足、配额耗尽），并在账号卡片给出结论与可执行建议。
* **按需探测** — 单一接口 `POST /dsh-subscriptions/probe?mode=check|ping|smoke` 回答三个问题：`check` 刷新凭据、返回配额并解除自动冷却或隔离；`ping` 测量延迟；`smoke` 自动挑选已连接账号。成功 `check` 不会动用手动暂停，因为那是操作者的决定。
* **分步诊断向导** — 检查凭据、网络与代理可达性、令牌新鲜度、模型目录可达性的清单，全程无付费推理，并完整遮蔽密钥。
* **限流与配额告警** — 可配置阈值（`alertThresholds`）在账号进入隔离、恢复、越过配额阈值时发出应用内提醒，并可选择推送 webhook。
* **实时状态栏** — 卡片顶部显示宿主可达性与延迟、已连接账号数、池大小。
* **会话遥测面板** — 请求数、成功率、平均延迟与最近活动，另有带上下文窗口与能力标签的精简模型目录。
* **最近错误检查器** — 内存中有界的脱敏错误缓冲，界面与诊断报告都能查看。
* **决策追踪** — 每次账号选择、轮换步骤、失败原因与级联回退都在发生时记录，而非事后推导，并暴露在遥测与诊断报告中。
* **匿名诊断报告** — 一键生成报告（插件与运行时版本、系统、各供应商健康计数、HTTP 状态聚合、带原因与耗时的最近失败、非敏感配置），可直接粘贴进 issue。令牌、邮箱、凭据名与代理地址一律排除，并有测试强制。
* **指标接口** — 便于抓取的摘要，给更愿意观察而非点击的人。
* **非阻塞历史** — 落盘经过异步防抖，高吞吐流式不会阻塞事件循环。

---

### 凭据、隐私与代理

* **零令牌泄漏** — OAuth 令牌绝不通过 HTTP 返回，也不在界面渲染。卡片只收到脱敏名称、连接健康与配额条。
```

</details>

**依据 4 · 源码核查**：[lib/accounts-view.js:93-109](https://github.com/GooDAnDReaDY/dsh-subscriptions/blob/fc5f3fe51582b1b46d92de2d677b8809faccc35e/lib/accounts-view.js#L93-L109)

付款/逾期提示与 webhook 分支是另一路。

<details>
<summary>查看原文（17行）</summary>

```text

    // #558: Billing cycle & payment status
    const billing = extractBillingInfo(blob, slot, now)
    if (billing.paymentFailed || billing.isOverdue) {
      try {
        notifyBillingAlert({
          ref: slot.ref,
          provider: slot.provider,
          status: billing.status,
          renewsAt: billing.renewsAt,
          webhookUrl: live()?.webhookUrl,
          fetchImpl: fetch,
          nowMs: now,
        })
      } catch (err) { ignoreError("accounts-view.js: best-effort alert", err) }
    }

```

</details>

#### 缺口

- 未用供应商账单或不同消耗曲线复查估算与提醒。
  **影响**：不能将源码观察升级为实际运行或收益。
  **进一步探讨**：用公开合成的空缺、逾期状态及重置资料核对视图与记录。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 单账号试用的依赖及退出是什么？

**研究主题**：依赖、兼容与流程、效果与总成本、采用判断

#### 完整回答

首次先核 DSH 版本、插件挂载、单个已授权账号及只读观察权限，把账户配置、外部通知开关及真实服务分别检查。持续需要复核账号来源、重置时间与原页面差异，异常后还需独立查看供应商记录，避免闲置浏览或账号切换被当作额度事实。现金成本可能来自供应商订阅与后续上游模型调用，不能由所见比例或折算数推导；设定维护、人工回查与异常恢复工时均无对照。退出时停用面板相关设置，回供应商自己的状态页及原生 DSH 使用，不以界面隐藏作为外发全部停止的证据。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:3-8](https://github.com/GooDAnDReaDY/dsh-subscriptions/blob/fc5f3fe51582b1b46d92de2d677b8809faccc35e/cordis.patch.yml#L3-L8)

根包挂载。

```text
# `name` must stay the full npm package name: the client-modules registry
# resolves the browser bundle by the loader entry name.
- insert:
    - id: dsh-subscriptions
      name: '@goodandready/dsh-subscriptions'
      config: {}
```

**依据 2 · 源码核查**：[README.zh.md:257-271](https://github.com/GooDAnDReaDY/dsh-subscriptions/blob/fc5f3fe51582b1b46d92de2d677b8809faccc35e/README.zh.md#L257-L271)

作者说明安装和设置界面。

<details>
<summary>查看原文（15行）</summary>

````text
## 📦 安装指南

```bash
dsh plugin --profile web add @goodandready/dsh-subscriptions
```

> [!IMPORTANT]
> 安装后重启 DSH Web UI（`systemctl --user restart dsh-web`），打开 **设置 → 插件 → 插件设置 → Subscriptions** 绑定账号。

---

## ⚙️ 配置参考（`settings.yaml`）

> [!TIP]
> **卡片与 YAML 的分工。** 您大概率会改的东西——账号槽位、`autoLoopback`、`privacyMask`、配额组件、到期提醒、fast mode、详略程度、Ollama 回退、按供应商的工具白名单、传输计时以及冷却和探测间隔——都能在卡片中编辑（**设置 → 插件 → 插件设置 → Subscriptions**）。`settings.yaml` 只保留协议身份（OAuth client id、redirect URI、基础 URL 覆盖）与密钥。
````

</details>

#### 缺口

- 无实际宿主配置、退出、外发与持续维护工时结果。
  **影响**：不能将源码观察升级为实际运行或收益。
  **进一步探讨**：先关闭不需要的外部通知，测一个获授权账号，并检查停止后的宿主和外部状态。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 面板能否减少状态排查时间？

**研究主题**：新假设与验证

#### 完整回答

选单个获授权账号，比较原状态页与面板对同一时刻剩余额度及重置时间的判断，用固定间隔重复读取，不需要并发消耗配额。待验证假设是并列供应商确认时间、是否有来源数据和内部估算的标记可以减少误判。设置缺额度数据、近期用量突变、恢复路径三组对照，记录分类准确性和人工复核耗时。如果面板的空缺让用户反复误认为可用、通知范围不能核准，或实际更难核对，就只看原页面。

#### 证据与依据

**依据 1 · 源码核查**：[lib/accounts-view.js:77-86](https://github.com/GooDAnDReaDY/dsh-subscriptions/blob/fc5f3fe51582b1b46d92de2d677b8809faccc35e/lib/accounts-view.js#L77-L86)

实现投影，可按账号与时间对照。

<details>
<summary>查看原文（10行）</summary>

```text
export async function createAccountsView({ live, store, fetch, pmL, pmE, concurrencyQueue = defaultConcurrencyQueue, history = null }) {
  const out = []
  const qStats = (concurrencyQueue && typeof concurrencyQueue.stats === 'function') ? concurrencyQueue.stats() : null
  const now = Date.now()
  for (const slot of normalizeSlots(live().slots)) {
    const rawInfo = await store.describeRef(slot.ref)
    const info = await enrichAntigravityAccount(slot, rawInfo, store, fetch)
    const effectiveResetAt = computeEffectiveResetAt(info, slot.provider)
    const resetCountdown = effectiveResetAt ? formatRollingCountdown(effectiveResetAt, 'en') : ''
    const slotQ = (qStats && qStats.byKey && qStats.byKey[slot.ref]) || { active: 0, queued: 0 }
```

</details>

#### 缺口

- 没有同账号同时间的实测对照。
  **影响**：不能将源码观察升级为实际运行或收益。
  **进一步探讨**：对照真实状态、读数来源和人工定位时间，保留失败情形。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

# DSH Connect Trae

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[4364ee6](https://github.com/dingminhua/dsh-connect-trae/tree/4364ee6ea77feeca9a0894cd52681c8926215640)

<!-- BEGIN META -->
[![GitHub ★ 304](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=304&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dingminhua/dsh-connect-trae) [![npm 30d 27,135](https://img.shields.io/static/v1?label=npm+30d&message=27%2C135&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-trae) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-trae)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中接入 Trae 模型目录、对话和账号管理。

> **亮点**：[Q01](#research-q01) 保留宿主工具和会话，[Q02](#research-q02) 的不可达标记减少将目录误读为可用的可能。

> **主要限制**：[Q02](#research-q02) 的目录不是授权，[Q03](#research-q03) 的流失败、账单和外部行为均需分别查。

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
  - [Q01 · 已获 Trae 授权的开发者为何在 DSH 复用模型？](#detail-section-11)
  - [Q02 · 新版模型卡、租户目录和图片字段分别能证明什么？](#detail-section-12)
  - [Q03 · 请求前失败、流中断和费用归属怎样区分？](#detail-section-13)
  - [Q04 · 现有哪些机制帮助操作者决定停止？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的用户已有明确授权，希望用现有宿主取少量测试资料并总结。

在两个客户端间传递说明、材料和结果；桥接多出同一宿主会话，外部模型与授权仍由其服务负责。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型适配 | 在 DSH 选择并调用 | 取决于上游授权 |
| 模型目录 | 查看模型及通道信息 | 可见不保证可用 |
| 状态诊断 | 识别失败原因和流完成 | 费用及结果另查 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容 DSH 和 LLM 服务 | 必需 | 注册模型和宿主工具 | 无法接线 |
| 有效授权及网络 | 必需 | 联系对应模型服务 | 不尝试任务 |
| 浏览器设置槽 | 管理途径 | 显示模型状态 | 通过现有客户端核查 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户确认授权和范围 | 仅合成资料 |
| 观察 | 用受控任务检查完整消息与状态 | 结果、状态与使用记录匹配 |
| 退出 | 遇到拒绝或费用未知改回原入口 | 不自动再次尝试 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主和网络 | 核对账户许可 | 费用未知 |
| 持续 | 外部模型调用 | 检查目录及授权状态 | 用量未知 |
| 失败恢复 | 可能有部分用量 | 查看结果和计费 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 同会话任务 | provider 在宿主接线 | 真实兼容与准确度 |
| 模型状态 | 有当前通道提示 | 真正上游对账户的可用性 |
| 异常区分 | 流前与流中处理不同 | 真实账单与结算 |

> **思考**：[Q02](#research-q02) 的目录不是授权，[Q03](#research-q03) 的流失败、账单和外部行为均需分别查。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 保留宿主工具和会话，[Q02](#research-q02) 的不可达标记减少将目录误读为可用的可能。

[Q02](#research-q02) 保留目录与执行区别，[Q03](#research-q03) 分开尝试预算与流结果。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的目录不是授权，[Q03](#research-q03) 的流失败、账单和外部行为均需分别查。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 限在明确授权的隔离示例，无法核对权限或费用时沿用原客户端。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

已检查固定宿主适配、目录和流。真实权益、宿主及费用未验。

- 已检查：作者 README、包清单、源码路径 CHANGELOG.md、cordis.patch.yml、package.json、src/adapter.ts、src/catalog.ts、src/client/TraeUsageCard.tsx、src/index.ts、src/shim.ts、src/solo-bridge.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定源码的装配、模型状态和授权前提，未执行目标、不接触凭据或外部服务。
- 下一步：使用同批任务的已有官方授权测试路径，核对完整输出、退出和实际使用记录。

**分析版本**

- **仓库**：[dingminhua/dsh-connect-trae](https://github.com/dingminhua/dsh-connect-trae)
- **版本号**：4.19.6（[固定提交 4364ee6](https://github.com/dingminhua/dsh-connect-trae/tree/4364ee6ea77feeca9a0894cd52681c8926215640)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 比较有无状态标签的目录误认，若未减少误判就采用原流程。

使用同批任务的已有官方授权测试路径，核对完整输出、退出和实际使用记录。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 122 | 21218 | — | — | 342948 |
| .js | source | 1 | 21 | 17 | 2 | — |
| .mjs | source | 26 | 3609 | 2601 | 859 | — |
| .ts | source | 79 | 24257 | 12155 | 11136 | — |
| .tsx | source | 16 | 9509 | 5644 | 3720 | — |
| .ts | test | 80 | 18975 | 13938 | 3746 | — |
| .tsx | test | 39 | 11540 | 7462 | 2966 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/dingminhua/dsh-connect-trae/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=27&color=737b86&logo=github)](https://github.com/dingminhua/dsh-connect-trae/issues?q=is%3Aissue+created%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z) [![近30天关闭 27](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=27&color=737b86&logo=github)](https://github.com/dingminhua/dsh-connect-trae/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T03%3A14%3A18.784Z..2026-12-02T03%3A14%3A18.784Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：以 a80b77c2fca56c18c1ea59629a74372303a5c7d5 为基线，复核 4.19.6 的 Trae 目录提示、工具结果和采用边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已获 Trae 授权的开发者为何在 DSH 复用模型？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

已有独立 Trae 使用资格且获准由 DSH 发送项目测试材料的人，可在现有 DSH 对话选择模型并由宿主提供受控本地工具。原先在两个应用间反复传递文本和工具结果，适配器让工具定义、消息和结果留在同一会话的调度链。宿主注册独立 provider，按面板启用和模型目录更新选择；未打开面板时不继续提供发现结果。连接能否用于特定账户仍依赖上游授权，不能从注册成功反推工具实际使用或稳定性。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:2521-2551](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/index.ts#L2521-L2551)

宿主注册真实模型适配与目录发现，停用面板不再发现模型。

<details>
<summary>查看原文（31行）</summary>

```text
        stack.invalidateAdapter = () => {
          trae.invalidate()
          // The adapter rebuild and the host's catalog view are two sides of
          // the same refresh: `invalidate()` makes the NEXT read service the new
          // rows, and this tells the picker there is a reason to read at all.
          announceCatalog(panel)
        }
        // Always register the route first: an empty INITIAL registration is
        // invalid (`INVALID_ADAPTER`), while `replace([])` on a live one is
        // explicitly legal. `syncRegionRegistration` below then withdraws the
        // route for a panel the user has switched off, in the same synchronous
        // section, so nothing observes the transient route.
        registration[panel].adapters.push({ provider, handle: ctx.llm.registerAdapter([provider], trae.adapter) })
      }
      ctx.llm.registerModelDiscovery(settingsNs, async (request, signal) => {
        const panel = panelOfProvider(request.provider ?? '')
        if (panel === undefined) return []
        // A switched-off panel advertises nothing: its route is withdrawn, so
        // this is defence in depth against a stale model-picker refresh.
        if (!regionEnabled(current(), panel)) return []
        // Discovery must advertise the same image capability as the live
        // adapter catalog. The upstream flag is deliberately ignored; only the
        // user's explicit `imageModelIds` selection is authoritative.
        //
        // DSH 0.1.2 moved discovery cancellation from `request.signal` onto
        // the callback's second argument; 0.1.1 hosts still pass it on the
        // request object, so read both.
        const cancellation = signal ?? (request as { signal?: AbortSignal }).signal
        const next = applyImageSelection(
          await stacks[panel].discoverModels(cancellation),
          imageSet(current(), panel),
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-4](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/cordis.patch.yml#L1-L4)

挂载真实根包，不主动替换默认模型。

```text
# Register the Trae provider without changing the profile's default model.
- insert:
    - id: dsh-connect-trae
      name: dsh-connect-trae
```

**依据 3 · 源码核查**：[src/solo-bridge.ts:281-300](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/solo-bridge.ts#L281-L300)

桥处理上游未完成的工具数据并可报告中断。

<details>
<summary>查看原文（20行）</summary>

```text
function reportTruncatedToolCall(
  decided: { reason: string, defect: ToolCallDefect | undefined },
  upstreamReason: string | undefined,
  drafts: ReadonlyMap<number, ToolCallDraft>,
  model: string,
  log?: (message: string, detail?: unknown) => void,
): void {
  if (drafts.size === 0 || decided.reason !== 'length') return
  const cause = upstreamReason === undefined
    ? 'the stream ended without a done event'
    : `the upstream reported finish_reason "${upstreamReason}"`
  const consequence = decided.defect === undefined
    ? 'the turn ends on the output limit'
    : 'the incomplete call is dropped instead of failing the turn'
  log?.(`dsh-connect-trae: ${cause} while a tool call was still open; reporting length so ${consequence}`, {
    model,
    finishReason: decided.reason,
    upstreamFinishReason: upstreamReason ?? null,
    ...decided.defect === undefined ? {} : { defect: decided.defect },
    calls: describeToolCallDrafts(drafts),
```

</details>

#### 缺口

- 真正外部授权、模型效果与单轮工具是否完整没有验证
  **影响**：只支持机制结论，不说明任何用户可接入
  **进一步探讨**：若已有明确许可，以无业务数据的任务核对完整工具、结果及模型总结

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版模型卡、租户目录和图片字段分别能证明什么？

**研究主题**：功能与机制、缺陷与关键质疑、工程质量与复用

#### 完整回答

企业条目仍按聊天用途、来源和名称筛选；租户可配置行进入目录不等于当前传输可调用。当前版本会把未匹配上游通道的已有行标记并显示为当前通道不支持，保留可见行以容纳不同账户的情况，避免把展示当作承诺。旧稿的企业条目和 4001 上游拒绝属于目录与传输两个层次，不能由卡片刷新消除。适配器为不同宿主版本声明图片限制字段和请求预算，属于宿主组装契约；真实图片能否由该模型接受仍需确认。

#### 证据与依据

**依据 1 · 源码核查**：[src/catalog.ts:362-381](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/catalog.ts#L362-L381)

目录提升要求聊天分类和明确来源、名称。

<details>
<summary>查看原文（20行）</summary>

```text
export function isPromotableWireModel(model: TraeWireModel): boolean {
  if (model.usage !== 'chat_completion') return false
  // `config_source: 2` is a model the tenant's enterprise console configures.
  if (model.configSource !== 1 && model.configSource !== 2) return false
  const name = model.name.trim()
  if (name === '' || name === '-') return false
  // Tenant-configured rows use the config_name as their display name.
  if (model.configSource === 2) return true
  // The name is the config's OWN id: upstream published no display name for
  // it, and the wire client falls back to the id in that case. Measured: the
  // codename configs `sagitta` and `aquila` are published with the placeholder
  // `-` by some functions and with nothing at all by others, so their "name"
  // is just the id — a codename the user cannot act on, offered under a name
  // that says nothing about what the model is.
  if (name === model.id.trim()) return false
  // A bare identifier (`search_agent_qwen_fast`) is a config name wearing a
  // display-name hat, not a model name: it carries an underscore and no
  // space, which is how every upstream tool config spells itself.
  if (!name.includes(' ') && name.includes('_')) return false
  return true
```

</details>

**依据 2 · 源码核查**：[src/catalog.ts:617-624](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/catalog.ts#L617-L624)

上游名册无匹配时保留条目并标记当前通道不可达。

```text
      ...wireModel !== undefined && wireModel.id !== '' && wireModel.id !== model.id ? { wireConfigName: wireModel.id } : {},
      ...wireFunction === undefined ? {} : { wireFunction },
      // No wire match at all: the bridge has no `config_name` upstream will
      // accept, so the row is advertised but flagged (issue #108/#109). A row
      // matched only by display name is NOT flagged — that is a rename, and the
      // bridge rewrites the name correctly.
      ...wireModel === undefined ? { unreachable: true } : {},
    })
```

**依据 3 · 源码核查**：[src/client/TraeUsageCard.tsx:2461-2464](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/client/TraeUsageCard.tsx#L2461-L2464)

管理页呈现当前通道不支持与独立探测状态。

```text
                                  {model.unreachable === true
                                    ? <span className="dsm-trae-model-unreachable" title={t('row.modelUnreachableHint')}>{t('row.modelUnreachable')}</span>
                                    : null}
                                  {probeBadge(probeByRegion[activeRegion][model.id], t)}
```

**依据 4 · 源码核查**：[src/adapter.ts:173-185](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/adapter.ts#L173-L185)

宿主跨版本的图片预算字段在接口层分别声明。

<details>
<summary>查看原文（13行）</summary>

```text
const REQUEST_IMAGE_BUDGETS = {
  maxRequestImageBytes: 20_971_520,
  requestImagePixelBudget: 4_194_304,
  // 0.2.2 and earlier: the resolved profile's per-image cap.
  requestImageMaxBytes: 1_048_576,
  // 0.2.3 and later: the same cap, under its new resolved-profile name.
  maxImageBytes: 1_048_576,
  maxRequestImages: 50,
  imageOffloadCountQuantum: 10,
  // 0.2.3 and later: required divisor of the aggregate byte budget. Largest
  // value keeping the equal share above 1 MiB on a 20 MiB route.
  requestImageBudgetCount: 14,
} as const
```

</details>

#### 缺口

- 目标企业网关、账户档位和图片支持未运行
  **影响**：不能从标记或字段推断上游权限、能力或计费
  **进一步探讨**：用已有官方授权的测试账户对照卡片可见、真实可用和所选模型是否支持图片

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 请求前失败、流中断和费用归属怎样区分？

**研究主题**：依赖、兼容与流程、缺陷与关键质疑、工程质量与复用

#### 完整回答

本机桥的运行范围不代表数据只留本机，模型会接收获准任务文本和宿主提供的受控数据。个人和企业路线需要分别确认授权和账单；同一路线初始失败按有限规则处置，取得流以后不回到同一个尝试循环。中途发生可识别的账号状态错误时新版可报告给池，再为当前流给出错误或结束，不会把已有部分结果自动补成完整运行。网络错误短码用于定位失败而非表示配额或权限变化。尝试次数、上游实际处理次数和账单需独立核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/shim.ts:209-215](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/shim.ts#L209-L215)

本机连接监听在回环地址。

```text
  })
  const ready = new Promise<void>((resolve, reject) => {
    server.once('listening', resolve)
    server.once('error', reject)
  })
  server.listen(0, '127.0.0.1')

```

**依据 2 · 源码核查**：[src/shim.ts:249-278](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/shim.ts#L249-L278)

已取得流与流前可重试错误分支不同，池尝试有上限。

<details>
<summary>查看原文（30行）</summary>

```text
    let client: TraeUpstreamClient = route.client
    let accountId = pool === undefined ? undefined : await pool.prepare().catch(() => undefined)
    const tried: string[] = []
    for (let attempt = 0; ; attempt += 1) {
      const result = await client.chatStream(raw, signal)
      if (result.ok) {
        // The account is carried out with the stream because a failure can still
        // arrive AFTER this point (issue #85) and the pool has to hear about it
        // too — otherwise a throttled account that answers 200 and then fails
        // stays "healthy" and is picked again on the very next request.
        return {
          kind: 'stream',
          response: result.response,
          ...accountId === undefined ? {} : { accountId },
          ...pool === undefined ? {} : { pool },
        }
      }
      const retryable = pool !== undefined && !signal.aborted && FAILOVER_KINDS.has(result.kind)
      // Only account-scoped failures are recorded: a bad model id is not evidence
      // that the account cannot serve, and writing it would exclude the account
      // from the pool permanently over one typo.
      if (retryable && accountId !== undefined) await pool.failed(accountId, result.kind, result.message).catch(() => {})
      const failed = { kind: 'failed' as const, status: STATUS_BY_KIND[result.kind], code: result.kind, message: result.message }
      if (!retryable) return failed
      if (accountId !== undefined) tried.push(accountId)
      // A spent attempt budget and an empty pool end the request the same way, so
      // the pool is asked once, at the end, whether it can explain the shortfall
      // (`undefined` when it has nothing to add — e.g. accounts remain, this
      // request simply ran out of tries).
      const next = attempt + 1 >= MAX_POOL_ATTEMPTS ? undefined : await pool.next(tried).catch(() => undefined)
```

</details>

**依据 3 · 源码核查**：[src/shim.ts:368-384](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/shim.ts#L368-L384)

中途失败可记录账号状态，向当次下游结束或报告错误，不在此重放。

<details>
<summary>查看原文（17行）</summary>

```text
              if (
                FAILOVER_KINDS.has(error.kind)
                && result.accountId !== undefined
                && result.pool !== undefined
              ) {
                void result.pool.failed(result.accountId, error.kind, error.message).catch(() => {})
              }
              // The frame itself is pointless once the client is gone, and writing
              // to a destroyed response is at best a no-op — so close quietly then.
              if (controller.signal.aborted) {
                if (!res.writableEnded) res.end()
                return
              }
              writeStreamError(res, error)
              return
            }
            res.end()
```

</details>

**依据 4 · 作者声明**：[CHANGELOG.md:30-40](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/CHANGELOG.md#L30-L40)

作者报告传输错误短码改进及其边界。

<details>
<summary>查看原文（11行）</summary>

```text
## 4.19.5 (2026-11-30)

### Fixes

#### 传输层失败保留 error.cause 短码，502 消息不再同形（issue #107）

**症状。** Node 的 `fetch`（undici）不管底层是 DNS 失败、连接被拒、连接重置还是代理掐断，抛的都是同一个 `TypeError: fetch failed`，真正原因挂在 `error.cause`。三处传输 catch 用 `String(error)` 把它丢了，用户拿到的 502 全是同一句 `transport error: TypeError: fetch failed`，无法定位。报告者实测同一网关、只改 DNS 结果顺序：默认 AAAA 优先时 `ECONNRESET`，ipv4first 时 HTTP 200——cause 里明明写着 `ECONNRESET`，却被吞掉。

**改法。** 新增 `src/fetch-error.ts` 的 `describeFetchError()`：沿一层 `error.cause` 取短码拼在 `fetch failed` 后面（有 `code` 取 `code`，否则退化到 cause 的构造器名），只拼短码不拼整段原因（卡片理由行有 72 字上限，长文本会被截断反而更难读）。接入三处传输 catch：`src/solo.ts:487`（SOLO 对话）、`src/solo-bridge.ts:665`（SSE 流读取）、`src/raw-upstream.ts:102`（Raw Chat v2）。

**兼容边界（都没碰）。** 保留 `transport error: ` 前缀且 `[CODE]` 拼在 `fetch failed` 之后，所以 pi-ai 按 `transport error` 判可重试、`/transport error:.*fetch failed/iu` 的判别、`classifyTraeFailure`、`raw-capability` 与 `model-probe` 的 `status === 0`、账号池按 kind 分类的逻辑全部不变。只改报错文本，不动 kind / status。IPv6 不可达属于环境问题，没有在插件里设 `dns.setDefaultResultOrder("ipv4first")`（进程级副作用），受影响用户自行用 Node 的 `--dns-result-order=ipv4first`。
```

</details>

#### 缺口

- 真实账单、跨渠道权限和断流时处理结果未知
  **影响**：不能用重试和失败标签推断消费或可用性
  **进一步探讨**：先核对当前授权和官方使用记录，无法确认归属就继续原客户端

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 现有哪些机制帮助操作者决定停止？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

需要在同一 DSH 会话读少量获准材料的用户，仅在正常授权和账单明确时观察。首次确认兼容宿主和上游用途许可，持续核对模型目录、网络和账户变化，失败要确认是否已丢内容或产生费用。新增的当前通道标记可提前避免缺少路由的尝试，但不能替代每次调用结果确认。可比较在标签加入前后，是否更少将目录行误记为可运行以及是否仍能正确追溯失败。出现模型拒绝、计费主体不清或结果流不完整时，退回原 Trae 或已核准的 DSH 模型。

#### 证据与依据

**依据 1 · 源码核查**：[src/catalog.ts:617-624](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/catalog.ts#L617-L624)

上游名册无匹配时保留条目并标记当前通道不可达。

```text
      ...wireModel !== undefined && wireModel.id !== '' && wireModel.id !== model.id ? { wireConfigName: wireModel.id } : {},
      ...wireFunction === undefined ? {} : { wireFunction },
      // No wire match at all: the bridge has no `config_name` upstream will
      // accept, so the row is advertised but flagged (issue #108/#109). A row
      // matched only by display name is NOT flagged — that is a rename, and the
      // bridge rewrites the name correctly.
      ...wireModel === undefined ? { unreachable: true } : {},
    })
```

**依据 2 · 源码核查**：[src/client/TraeUsageCard.tsx:2461-2464](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/client/TraeUsageCard.tsx#L2461-L2464)

管理页呈现当前通道不支持与独立探测状态。

```text
                                  {model.unreachable === true
                                    ? <span className="dsm-trae-model-unreachable" title={t('row.modelUnreachableHint')}>{t('row.modelUnreachable')}</span>
                                    : null}
                                  {probeBadge(probeByRegion[activeRegion][model.id], t)}
```

**依据 3 · 源码核查**：[src/shim.ts:368-384](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/shim.ts#L368-L384)

中途失败可记录账号状态，向当次下游结束或报告错误，不在此重放。

<details>
<summary>查看原文（17行）</summary>

```text
              if (
                FAILOVER_KINDS.has(error.kind)
                && result.accountId !== undefined
                && result.pool !== undefined
              ) {
                void result.pool.failed(result.accountId, error.kind, error.message).catch(() => {})
              }
              // The frame itself is pointless once the client is gone, and writing
              // to a destroyed response is at best a no-op — so close quietly then.
              if (controller.signal.aborted) {
                if (!res.writableEnded) res.end()
                return
              }
              writeStreamError(res, error)
              return
            }
            res.end()
```

</details>

**依据 4 · 源码核查**：[src/adapter.ts:173-185](https://github.com/dingminhua/dsh-connect-trae/blob/4364ee6ea77feeca9a0894cd52681c8926215640/src/adapter.ts#L173-L185)

宿主跨版本的图片预算字段在接口层分别声明。

<details>
<summary>查看原文（13行）</summary>

```text
const REQUEST_IMAGE_BUDGETS = {
  maxRequestImageBytes: 20_971_520,
  requestImagePixelBudget: 4_194_304,
  // 0.2.2 and earlier: the resolved profile's per-image cap.
  requestImageMaxBytes: 1_048_576,
  // 0.2.3 and later: the same cap, under its new resolved-profile name.
  maxImageBytes: 1_048_576,
  maxRequestImages: 50,
  imageOffloadCountQuantum: 10,
  // 0.2.3 and later: required divisor of the aggregate byte budget. Largest
  // value keeping the equal share above 1 MiB on a 20 MiB route.
  requestImageBudgetCount: 14,
} as const
```

</details>

#### 缺口

- 实际设置、维护时间、失败结算和结果效果均未知
  **影响**：目前不足支持在日常工作区直接采用
  **进一步探讨**：在无私有信息的获准任务中仅核对标识、完整工具结果和费用记录

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

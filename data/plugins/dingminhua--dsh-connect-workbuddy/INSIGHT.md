# DSH Connect WorkBuddy

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[41efc69](https://github.com/dingminhua/dsh-connect-workbuddy/tree/41efc697c8e367d34755c2def4de9c9d69408cdb)

<!-- BEGIN META -->
[![GitHub ★ 2,322](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C322&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/dingminhua/dsh-connect-workbuddy) [![npm 30d 149,835](https://img.shields.io/static/v1?label=npm+30d&message=149%2C835&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-workbuddy) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-connect-workbuddy)
<!-- END META -->

> **功能**：在 DSH 中接入 WorkBuddy 模型、提供区域和模型设置，以及可选的媒体生成与搜索能力。

> **亮点**：[Q01](#research-q01) 显示宿主可在原会话选择已配置模型。[Q03](#research-q03) 的媒体链把素材检查、任务提交和已提交后的查询分开回传信息。

> **主要限制**：[Q02](#research-q02) 的隐私声明不能证明上游如何使用内容。[Q03](#research-q03) 的请求返回也不能取代正式账单，轮询失败仍可能已扣费。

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
  - [Q01 · 已获授权的 DSH 用户怎样在同一会话选择 WorkBuddy 模型？](#detail-section-11)
  - [Q02 · 本地数据授权和流失败怎样影响采用判断？](#detail-section-12)
  - [Q03 · 媒体请求怎样区分素材检查、提交受理和可能扣费后的轮询？](#detail-section-13)
  - [Q04 · 搜索开关和目录倍率刷新会影响谁，退出要核对什么？](#detail-section-14)
  - [Q05 · 如何判断在 DSH 接入该服务是否值得继续？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：适合有 WorkBuddy 使用权限且希望在 DSH 内维持开发上下文和工作流的用户。

直接使用 WorkBuddy 官方客户端可以获取原服务输出，也更便于核查原客户端状态；在 DSH 内接入会增加适配和配置层。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
|---|---|---|
| 模型接入 | 在 DSH 会话内选择 WorkBuddy 路由 | 要有正式权限及兼容宿主 |
| 媒体生成 | 校验素材并追踪已提交任务 | 显式启用，账单独立核对 |
| 搜索接入 | 通过可选 provider 提供搜索 | 可能影响 profile，关闭后核对恢复 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
|---|---|---|---|
| DSH 的 llm 与 settings | 必需 | 注册模型和设置 | 无法接入会话 |
| 获授权账号与可用区域 | 请求服务必需 | 使用对应模型 | 访问失败，核对官方客户端 |
| 媒体或搜索的明确配置 | 对应功能启用时 | 提交有特定费用或 profile 影响的操作 | 保持关闭或退回官方路径 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
|---|---|---|
| 核对 | 用户确认许可、区域和模型 | 各项可证实 |
| 对照 | 用公开任务比较官方客户端与 DSH | 记录请求结果和退出状态 |
| 收尾 | 核对用量及宿主设置 | 不可回查时退出适配 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
|---|---|---|---|
| 首次使用 | 已授权账号和环境 | 验明模型、区域、授权 | 实际耗时未知 |
| 持续使用 | 模型请求及可选媒体费用 | 核对目录、用量和设置 | 不同模型和区域费用未测 |
| 失败恢复 | 保留任务且核对实际扣费 | 排查失败或恢复设置 | 需要外部正式状态 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
|---|---|---|
| DSH 内选模型 | 两区宿主注册及模型目录 | 各环境服务可用性 |
| 核对提交 | 视频查询保留任务上下文 | 真实结算和完成效果 |
| 退出附加搜索 | 注销并尝试恢复宿主设置 | 各情形下的最终恢复 |

> **思考**：[Q02](#research-q02) 的隐私声明不能证明上游如何使用内容。[Q03](#research-q03) 的请求返回也不能取代正式账单，轮询失败仍可能已扣费。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 显示宿主可在原会话选择已配置模型。[Q03](#research-q03) 的媒体链把素材检查、任务提交和已提交后的查询分开回传信息。

[Q03](#research-q03) 的校验和轮询明确给出阶段性失败。[Q04](#research-q04) 通过代数识别设置切换竞态并补偿恢复，错误仍需回读确认。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的隐私声明不能证明上游如何使用内容。[Q03](#research-q03) 的请求返回也不能取代正式账单，轮询失败仍可能已扣费。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 先用普通公开文本核对两区模型及结果，保持媒体和搜索关闭。授权或账单无法独立查回时回到官方客户端。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码确认宿主注册、请求处理与恢复路径；服务授权、数据处理、地区可用和费用仍需正式核对。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/adapter.ts、src/client/index.tsx、src/index.ts、src/multiplier-schedule.ts、src/private-data.ts、src/shim.ts、src/upstream.ts、src/video-gen.ts、src/video-tool.ts、tsdown.config.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定版本宿主及客户端入口、模型注册、隐私声明、媒体与搜索主要分支。没有实际调用、账号登录、计费操作或外部授权验证。
- 下一步：在经许可的隔离 profile，比较官方客户端和同模型 DSH 的公开任务，分别核对结果和实际费用。

**分析版本**

- **仓库**：[dingminhua/dsh-connect-workbuddy](https://github.com/dingminhua/dsh-connect-workbuddy)
- **版本号**：5.38.3（[固定提交 41efc69](https://github.com/dingminhua/dsh-connect-workbuddy/tree/41efc697c8e367d34755c2def4de9c9d69408cdb)）
- **版本日期**：2026-12-06（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出将交付状态、上游任务与账单分别回查验证，检验能否减少把暂时未取回当成未提交。

在经许可的隔离 profile，比较官方客户端和同模型 DSH 的公开任务，分别核对结果和实际费用。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 89 | 27859 | — | — | 622509 |
| .mjs | source | 24 | 5817 | 4115 | 1311 | — |
| .cjs | source | 1 | 140 | 95 | 34 | — |
| .ts | source | 103 | 63424 | 29115 | 31792 | — |
| .tsx | source | 17 | 14457 | 7727 | 6463 | — |
| .ts | test | 217 | 65646 | 44871 | 15763 | — |
| .tsx | test | 53 | 15345 | 9825 | 4476 | — |
| .mjs | example | 1 | 15 | 14 | 0 | — |

</details>

**活跃度**

[![Issue 未关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/dingminhua/dsh-connect-workbuddy/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 123](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=123&color=737b86&logo=github)](https://github.com/dingminhua/dsh-connect-workbuddy/issues?q=is%3Aissue+created%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z) [![近30天关闭 123](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=123&color=737b86&logo=github)](https://github.com/dingminhua/dsh-connect-workbuddy/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-07T02%3A09%3A08.030Z..2026-12-07T02%3A09%3A08.030Z)



统计日期：2026-12-07。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已获准使用 WorkBuddy 的 DSH 用户怎样核对模型路由、数据授权、媒体任务和调用结果？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 已获授权的 DSH 用户怎样在同一会话选择 WorkBuddy 模型？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已经使用 WorkBuddy、同时用 DSH 管理开发上下文与工具的操作者，可从 DSH 会话选择已配置区域的模型。合格结果应可核对区域、实际模型请求和生成结果。直接打开官方客户端已经能使用模型；该插件把选择和生成带到原 DSH 会话，可减少切换上下文。用户若需要原始客户端记录或仅偶尔对话，适配产生的额外层未必有采用价值。

根包经 profile 注册，构建时分别从宿主源码和浏览器设置源码产生导出入口。宿主实际向 LLM 注册两区适配器及可配置目录，关闭区域会撤下路由；目录显示、选中模型和收到可用输出分别核对。适配器会处理模型上下文再转发流，用户看到的会话展示不能当作上游原始记录。授权、模型可用及出现的账号状态仍由 WorkBuddy 及实际宿主决定。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:21-35](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/package.json#L21-L35)

根、客户端及独立命令入口各自绑定。

<details>
<summary>查看原文（15行）</summary>

```text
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

**依据 2 · 源码核查**：[cordis.patch.yml:4-6](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/cordis.patch.yml#L4-L6)

profile 插入 WorkBuddy 插件。

```text
- insert:
    - id: dsh-connect-workbuddy
      name: dsh-connect-workbuddy
```

**依据 3 · 源码核查**：[src/index.ts:5842-5864](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/index.ts#L5842-L5864)

两区适配器和供应商目录实际接入宿主 LLM。

<details>
<summary>查看原文（23行）</summary>

```text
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

**依据 4 · 源码核查**：[src/adapter.ts:1372-1388](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/adapter.ts#L1372-L1388)

适配流在出站前对上下文执行转换。

<details>
<summary>查看原文（17行）</summary>

```text
      ...api,
      stream: (model, context, options) =>
        api.stream(model, transcript<Parameters<typeof api.stream>[1]>(prepare(context, model.id)), options),
      streamSimple: (model, context, options) =>
        api.streamSimple(
          model,
          transcript<Parameters<typeof api.streamSimple>[1]>(prepare(context, model.id)),
          options,
        ),
    }
  }
  return {
    ...api,
    stream: (model, context, options) =>
      api.stream(model, transcript<Parameters<typeof api.stream>[1]>(prepare(context, model.id)), options),
    streamSimple: (model, context, options) =>
      api.streamSimple(
```

</details>

#### 缺口

- 未在本次研究核对活动账号和实际模型输出。
  **影响**：目录或宿主接线不能用于证明实际服务可调用。
  **进一步探讨**：在已授权用户环境用公开文本核查区域、模型与输出。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 本地数据授权和流失败怎样影响采用判断？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

新版会读取本地的模型优化偏好并映射为出站隐私声明。设置缺失或无法识别时，源码缺省表达不授权模型改进；还有覆盖取值与短期缓存，配置改变未必每条请求即时反映。该声明说明适配器表达的用户偏好，不能证明上游如何存储或使用内容。即使设置合理，是否允许使用该非官方集成仍须依据账号及组织要求核实。

请求会话内容进入外部服务，重试和处理过的流不保证与原官方记录逐字一致。已交付流应与尚未交付的失败分开；仅在仍未交付、特定中间状态下恢复，避免在宿主可见结果后拼接两份响应。新版还区分边缘拒绝和明确业务凭据拒绝，应由用户根据正式账号的状态与服务方信息判断；临时状态不能直接当作永久注销。

#### 证据与依据

**依据 1 · 源码核查**：[src/private-data.ts:44-61](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/private-data.ts#L44-L61)

解析本地授权字段，只有显式同意才表示允许改进。

<details>
<summary>查看原文（18行）</summary>

```text
export function parseModelOptimizationEnabled(text: string): boolean | undefined {
  let doc: unknown
  try {
    doc = JSON.parse(text)
  } catch {
    return undefined
  }
  if (typeof doc !== 'object' || doc === null) return undefined
  const gate = (doc as { enableModelOptimization?: unknown }).enableModelOptimization
  if (typeof gate !== 'object' || gate === null) return undefined
  const enabled = (gate as { enabled?: unknown }).enabled
  return typeof enabled === 'boolean' ? enabled : undefined
}

/** 开关 → 头值，唯一一处语义映射。`true`（显式同意）→ `'false'`，其余 → `'true'`。 */
export function privateDataValueFor(enabled: boolean | undefined): PrivateDataValue {
  return enabled === true ? 'false' : 'true'
}
```

</details>

**依据 2 · 源码核查**：[src/private-data.ts:80-97](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/private-data.ts#L80-L97)

覆盖、短期缓存及不可读时缺省处理。

<details>
<summary>查看原文（18行）</summary>

```text
export function privateDataValue(pinned?: string): PrivateDataValue {
  if (pinned === 'true' || pinned === 'false') return pinned
  const now = Date.now()
  if (cached !== undefined && now - cached.at < PRIVATE_DATA_CACHE_MS) return cached.value
  let value = parsePrivateDataOverride(process.env[PRIVATE_DATA_ENV])
  if (value === undefined) {
    let enabled: boolean | undefined
    try {
      enabled = parseModelOptimizationEnabled(readFileSync(settingsFilePath(), 'utf8'))
    } catch {
      // 不存在 / 非 UTF-8 / 无权限，都是"读不到"，落到 fail-closed。
      enabled = undefined
    }
    value = privateDataValueFor(enabled)
  }
  cached = { at: now, value }
  return value
}
```

</details>

**依据 3 · 源码核查**：[src/shim.ts:2687-2701](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/shim.ts#L2687-L2701)

恢复判断要求尚未交付且具有中间状态信号。

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 4 · 源码核查**：[src/upstream.ts:5376-5387](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/upstream.ts#L5376-L5387)

将网关类失败保留为上游错误，避免误将某类边缘返回直接定性为凭据注销。

<details>
<summary>查看原文（12行）</summary>

```text
      // the byte-identical page. Filing it as WorkBuddyCredentialRejectedError
      // benched the account permanently on the JSON routes (credits/check-in)
      // while the chat probe filed the very same page as a transient
      // `gateway_auth` failure. Carry the raw body through WorkBuddyUpstreamError
      // so `outcomeOfFailure` classifies it identically on EVERY route. A real
      // revocation is a business JSON `12153` on the REFRESH hop — never HTML.
      throw new WorkBuddyUpstreamError(
        response.status,
        text,
        `workbuddy upstream gateway auth rejection (http ${response.status}): refused at the edge before the business API;`
        + ' this page carries no account or parameter verdict and must not be read as a credential revocation.',
        provenance,
```

</details>

#### 缺口

- 没有上游是否执行隐私声明及部署合规的独立证据。
  **影响**：固定源码只能确认插件表达意图，不能支持敏感数据使用。
  **进一步探讨**：由账号所有者核对服务条款与正式客户端设置，先用公开内容对照。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 媒体请求怎样区分素材检查、提交受理和可能扣费后的轮询？

**研究主题**：功能与机制、工程质量与复用、效果与总成本

#### 完整回答

视频工具接受首尾帧及参考素材，按模型目录检查类别限额、混用和依赖条件，超限给出错误而非静默删素材。需要显式启用媒体工具并按区域满足账号及模型条件。提交成功有任务 ID，随后用提交对应身份轮询及下载；轮询网络或上游瞬时故障在总预算内有限重试，业务拒绝和主动取消不走该路径。失败信息可能带已提交任务 ID，便于向服务端查回，不能据一次轮询失败判断没有扣费或重新提交即可。

工具回执区分本次响应具备费用字段与只能看额度面板的情况。媒体生成的总成本应核对服务端账单、素材传输和人工检查时间，不能依据显示字段断言结算完整。

#### 证据与依据

**依据 1 · 源码核查**：[src/video-gen.ts:439-474](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/video-gen.ts#L439-L474)

依据模型目录检查素材种类、数量与首尾帧约束。

<details>
<summary>查看原文（36行）</summary>

```text
export function validateVideoReferences(
  request: WorkBuddyVideoRequest,
  config?: WorkBuddyVideoModelConfig | undefined,
): void {
  const images = referenceCount(request.referenceImages)
  const videos = referenceCount(request.referenceVideos)
  const audios = referenceCount(request.referenceAudios)
  const total = images + videos + audios
  const model = request.model
  const fail = (message: string): never => {
    throw new WorkBuddyVideoError(`workbuddy video: ${message}`, 'INVALID_ARGS')
  }
  const checkCount = (label: string, count: number, max: number | undefined): void => {
    if (count === 0) return
    const limit = max ?? 0
    if (limit <= 0) fail(`模型 ${model} 在目录里没有声明支持参考${label}（收到 ${count} 个）。`)
    if (count > limit) fail(`模型 ${model} 最多收 ${limit} 个参考${label}，收到 ${count} 个；不会静默丢掉多出的那几个。`)
  }
  checkCount('图', images, config?.maxReferenceImages)
  checkCount('视频', videos, config?.maxReferenceVideos)
  checkCount('音频', audios, config?.maxReferenceAudios)
  if (config?.maxReferenceMaterials !== undefined && total > config.maxReferenceMaterials) {
    fail(`模型 ${model} 的参考素材合计最多 ${config.maxReferenceMaterials} 个，收到 ${total} 个。`)
  }
  if ([images, videos, audios].filter(count => count > 0).length > 1 && config?.allowMixedReferenceMaterials !== true) {
    fail(`模型 ${model} 不允许混用参考图、参考视频、参考音频。`)
  }
  const hasFirst = request.image !== undefined
  const hasLast = request.lastImage !== undefined
  if (hasFirst && config?.supportsFirstFrame === false) fail(`模型 ${model} 不支持首帧。`)
  if (hasLast && config?.supportsFirstLastFrame === false) fail(`模型 ${model} 不支持尾帧。`)
  if (hasLast && !hasFirst && config?.lastFrameRequiresFirstFrame === true) {
    fail(`模型 ${model} 给尾帧时必须同时给首帧（image）。`)
  }
  if ((hasFirst || hasLast) && total > 0 && config?.framesExclusiveWithReferenceMaterials === true) {
    fail(`模型 ${model} 的首尾帧与参考素材不能同时给：要锁住画面用 image / last_image，要锁住主体外观用 reference_images。`)
```

</details>

**依据 2 · 源码核查**：[src/video-tool.ts:899-926](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/video-tool.ts#L899-L926)

提交取得任务后用同一身份继续查询及下载，费用字段缺失时指向额度面板。

<details>
<summary>查看原文（28行）</summary>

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
        const mode = hasVisualInput ? 'image-to-video' : 'text-to-video'
        const value: Record<string, unknown> = {
          videos: paths,
          mode,
          model: model.id,
          prompt,
          seconds: resolved.seconds,
          resolution: resolved.resolution ?? '',
          hint:
            `这段视频来自 WorkBuddy（模型 ${model.id}，${mode === 'image-to-video' ? '图生视频' : '文生视频'}）。`
            + '按次扣积分，单价随区域与模型不同'
            + (outcome.credit === undefined
              ? '（本次响应没带扣费字段，以额度面板为准）。'
              : `；本次实际扣费 ${outcome.credit} 积分。`)
```

</details>

**依据 3 · 源码核查**：[src/upstream.ts:6741-6772](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/upstream.ts#L6741-L6772)

轮询只针对瞬时失败限量续查，取消和业务拒绝终止并带任务上下文。

<details>
<summary>查看原文（32行）</summary>

```text
        // 调用方取消优先于任何传输错误：不能把用户的 abort 包装成 UPSTREAM
        // 让工具层误判成账号故障进冷却（issue #369）。
        if (combined.aborted) {
          throw new WorkBuddyVideoError(`workbuddy video: 轮询被取消或超时（task ${taskId}）。`, 'POLL_TIMEOUT')
        }
        // 轮询中的瞬时错误也算"已经花钱"的真实失败（任务已经提交）——但一次
        // 网络抖动就丢单、且错误不带 task id 是无法接受的（issue #369）。明确的
        // 业务拒绝（AUTH / RATE_LIMIT / NO_ROUTE / TASK_FAILED / POLL_TIMEOUT 等）
        // 不重试；只有传输错误与 5xx / 残缺响应（UPSTREAM）在预算内有限退避重试。
        const transient = error instanceof WorkBuddyVideoError
          ? error.code === 'UPSTREAM'
          : true
        const backoff = VIDEO_POLL_TRANSIENT_BACKOFF_MS[transientFailures]
        if (transient && !combined.aborted && backoff !== undefined
          && Date.now() - startedAt + backoff <= VIDEO_POLL_TIMEOUT_MS) {
          transientFailures += 1
          await sleepForPoll(backoff, combined, taskId)
          continue
        }
        if (error instanceof WorkBuddyVideoError) {
          // 业务拒绝（AUTH/RATE_LIMIT/NO_ROUTE/TASK_FAILED…）不带 task id 时补上，
          // 让调用方任何失败都能凭 id 查任务（issue #369）。
          if (error.code === 'UPSTREAM' || error.message.includes(`task ${taskId}`)) throw error
          throw new WorkBuddyVideoError(
            `workbuddy video: 轮询失败（task ${taskId}）：${error.message}。任务已提交，可能已扣费。`,
            error.code,
          )
        }
        throw new WorkBuddyVideoError(
          `workbuddy video: 轮询请求失败（task ${taskId}）：${error instanceof Error ? error.message : String(error)}。任务已提交，可能已扣费，请凭 task id 查询。`,
          'UPSTREAM',
        )
```

</details>

#### 缺口

- 没有同版本不同区域媒体的实际提交、轮询和账单原件。
  **影响**：不能判断某次轮询失败的实付金额或输出成功率。
  **进一步探讨**：只有经费用授权时，以独立低风险样例并与官方账单逐项对照。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 搜索开关和目录倍率刷新会影响谁，退出要核对什么？

**研究主题**：效果与总成本、依赖、兼容与流程、工程质量与复用

#### 完整回答

搜索开关不仅影响当前会话，它注册可选搜索 provider，并可能改动现有 profile 的搜索设置。关闭时注销 provider 并尝试恢复此前设置，启动时也可清理遗留自有值。设置调用异步且可能失败，需再次读取 profile 的实际搜索配置，不能由按钮状态推定恢复成功。

目录倍率的后台调度会受上游限制与人工配置周期约束。常规下一次启动在等待后加抖动，服务端明确限流时在本地预算约束下继续等。这个状态可用来解释信息陈旧，不能证明面板价格等于账单。初次使用者要核对两区模型、插件设置及宿主权限，之后要负责更新和查故障；媒体、搜索和普通文本的授权及成本须独立看。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:3185-3222](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/index.ts#L3185-L3222)

写入搜索设置并保留旧值，存在开关竞争补偿与恢复错误。

<details>
<summary>查看原文（38行）</summary>

```text
        savedHostSetting = {
          ...entry.user === undefined ? {} : { user: entry.user },
          ...entry.base === undefined ? {} : { base: entry.base },
        }
        const applied = await applyProviderSetting(settings, takeoverPlan(WORKBUDDY_SEARCH_PROVIDER_ID))
        if (generation !== searchGeneration) {
          // 在途期间开关被关掉：刚写进去的值要撤销，不能留下失效 id。
          if (applied) await applyProviderSetting(settings, restorePlan(savedHostSetting, WORKBUDDY_SEARCH_PROVIDER_ID))
          return
        }
        if (applied) hostProviderTakenOver = true
      } catch (error: unknown) {
        ctx.logger.warn('dsh-connect-workbuddy: could not point web.searchProvider at the WorkBuddy search provider; select it manually in the host web-search settings', error)
      } finally {
        takeoverInFlight = false
      }
    }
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

**依据 2 · 源码核查**：[src/index.ts:3224-3245](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/index.ts#L3224-L3245)

搜索启用注册 provider，关闭撤出并触发恢复。

<details>
<summary>查看原文（22行）</summary>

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
```

</details>

**依据 3 · 源码核查**：[src/multiplier-schedule.ts:290-304](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/multiplier-schedule.ts#L290-L304)

限制暂停及按周期带抖动的调度分别处理。

<details>
<summary>查看原文（15行）</summary>

```text
export function nextMultiplierRefreshDelayMs(
  state: MultiplierRefreshState,
  hours: unknown,
  nowMs: number,
  random: () => number = Math.random,
): number {
  const interval = multiplierRefreshIntervalMs(hours)
  if (state.rateLimitedUntilMs !== undefined && state.rateLimitedUntilMs > nowMs) {
    return state.rateLimitedUntilMs - nowMs
  }
  if (state.lastAttemptAtMs === undefined) return 0
  const wait = settledWaitMs(state, interval, nowMs)
  const remaining = Math.min(wait, Math.max(0, state.lastAttemptAtMs + wait - nowMs))
  return remaining + multiplierJitterMs(wait, random)
}
```

</details>

#### 缺口

- 缺少关闭后各宿主版本搜索回读及目录刷新有效率。
  **影响**：不能保证所有环境退出即恢复或倍率保持新鲜。
  **进一步探讨**：在独立 profile 对允许使用的搜索设置执行只读前后对照。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 如何判断在 DSH 接入该服务是否值得继续？

**研究主题**：采用判断、新假设与验证

#### 完整回答

有既定 WorkBuddy 使用权限且需要在 DSH 保持工具上下文的团队适合观察。先用同一公开任务比较官方客户端与插件路径的模型、实际结果、耗时和可验证用量。测试样本之外保持媒体和可选搜索关闭。若无法核清数据授权、恢复后的宿主设置或费用，应回到可直接保存官方记录的路径。

可验证的改进是把模型路由、是否已经交付可见结果，以及已生成媒体任务与账单确认分段记录。现有实现已经区分流交付状态和任务提交后续查阶段，因此不必让用户靠一条成功或失败提示猜测。用同一组授权样例对照能否对齐任务和账单、避免误重试。若精简记录仍无法对应真正的账单，或显著增加操作时间而未降低误判，则不支持该改进。

#### 证据与依据

**依据 1 · 源码核查**：[src/shim.ts:2687-2701](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/shim.ts#L2687-L2701)

已交付与恢复前状态可作记录边界。

<details>
<summary>查看原文（15行）</summary>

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
```

</details>

**依据 2 · 源码核查**：[src/video-tool.ts:904-926](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/video-tool.ts#L904-L926)

提交、轮询与显示费用分别提供证据。

<details>
<summary>查看原文（23行）</summary>

```text
        const billingCredential = await withSubmitFailover(credential, async submitCredential => {
          return { credential: submitCredential, submission: await deps.submitVideo(submitCredential, request, signal) }
        }, deps)
        const outcome = await deps.pollVideoTask(billingCredential.credential, billingCredential.submission.taskId, signal)
        const paths: string[] = []
        for (const url of outcome.videos) {
          const local = await deps.downloadVideo(billingCredential.credential, url, signal)
          paths.push(pathToFileURL(local).href)
        }
        const mode = hasVisualInput ? 'image-to-video' : 'text-to-video'
        const value: Record<string, unknown> = {
          videos: paths,
          mode,
          model: model.id,
          prompt,
          seconds: resolved.seconds,
          resolution: resolved.resolution ?? '',
          hint:
            `这段视频来自 WorkBuddy（模型 ${model.id}，${mode === 'image-to-video' ? '图生视频' : '文生视频'}）。`
            + '按次扣积分，单价随区域与模型不同'
            + (outcome.credit === undefined
              ? '（本次响应没带扣费字段，以额度面板为准）。'
              : `；本次实际扣费 ${outcome.credit} 积分。`)
```

</details>

**依据 3 · 源码核查**：[src/index.ts:3239-3245](https://github.com/dingminhua/dsh-connect-workbuddy/blob/41efc697c8e367d34755c2def4de9c9d69408cdb/src/index.ts#L3239-L3245)

退出后仍有设置恢复步骤需要核对。

```text
      if (disposeSearch !== undefined) {
        disposeSearch()
        disposeSearch = undefined
      }
      // 关掉时恢复 / 启动自愈，无论 provider 是否已注册（settings 可能后到）。
      void restoreHostProvider()
    }
```

#### 缺口

- 没有官方客户端和 DSH 路径的等价任务及真实消耗对照。
  **影响**：无法确认采用净收益。
  **进一步探讨**：统一任务、模型及权限，核对结果、用时和退出后状态。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

# DSH Failover Search

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

源码版本：[024d318](https://github.com/FNOSP/fnos-dsh/tree/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin)

<!-- BEGIN META -->
[![GitHub ★ 127](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=127&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/FNOSP/fnos-dsh) [![npm 30d 12,426](https://img.shields.io/static/v1?label=npm+30d&message=12%2C426&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-failover-search) [![最新发布 2026-12-01](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-01&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@tnnevol/dsh-failover-search)
<!-- END META -->

> **功能**：为 DSH 公共网页检索和取回提供独立的失败回退链，并可按会话选择。

> **亮点**：默认来源失败时，宿主可顺序尝试其他已配置来源，在一条调用中回收结果，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：返回首个成功调用并不衡量来源质量。会话关闭第三方不代表整个 profile 恢复原组件选择，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 公开资料流程中什么操作变少？](#detail-section-11)
  - [Q02 · 搜索和取回各如何处理失败？](#detail-section-12)
  - [Q03 · 会话开关能控制哪些外发和配置？](#detail-section-13)
  - [Q04 · 新版客户端增加什么，成本如何判断？](#detail-section-14)
  - [Q05 · 怎样验证任务收益而非只统计成功？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：同一工作日多次查公开技术资料，遇到提供方或默认取回失效。

使用宿主官方搜索和本地 HTTP 取回，失败时人工重试。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 搜索 | 按来源顺序返回 | 默认结果不评质量 | 
 | 取回 | 本地失败再用平台 | 关闭时仍走本地 | 
 | 会话 | 对两条链选择状态 | 启用可能改全局选择 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | 固定兼容的 DSH Web 与 Tools | 必需 | 注册两种 provider 及传会话身份 | 无法按预期生效 | 
 | 可用来源及授权 | 按路径 | 处理搜索和取回 | 跳过来源或失败 | 
 | Web 客户端 | 可选 | 显示语言与会话设置 | 可另查实际服务 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 选独立 profile，留原官方配置 | 公开资料范围和路径清楚 | 
 | 核对 | 比较搜索与抓取失败路径 | 区分空、失败和实际可用正文 | 
 | 退出 | 关闭第三方并检查 profile 实际选择 | 回到原宿主策略 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 合适宿主和可用来源 | 确认设置与第三方范围 | 实际接入时间未知 | 
 | 持续 | 可能跨多个服务计量 | 检查外发、延迟和配额 | 金额与效果未知 | 
 | 退出 | 留存原配置 | 核验两个 provider | 只翻会话开关不足以恢复全部 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 恢复 | 两条独立路径与取消退出 | 真实成功率 | 
 | 会话范围 | 按工具分发读取当前状态 | 所有宿主入口覆盖 | 
 | 多语言 | Web 字典注册 | 真实展示及兼容 |

> **思考**：返回首个成功调用并不衡量来源质量。会话关闭第三方不代表整个 profile 恢复原组件选择，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：默认来源失败时，宿主可顺序尝试其他已配置来源，在一条调用中回收结果，见 [Q01](#research-q01)、[Q02](#research-q02)。

搜索和取回分别组合，取消与普通失败分支明确。

<a id="detail-section-5"></a>

### 1.4 主要限制

返回首个成功调用并不衡量来源质量。会话关闭第三方不代表整个 profile 恢复原组件选择，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

在可还原的 profile 只对公开资料核对两条路径。[Q05](#research-q05) 有额外来源、重复错误或取消不明时返回宿主原选择。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码确认两条提供方链与客户端接线，未发送请求或检验覆盖、价格、宿主认证。

- 已检查：作者 README、包清单、源码路径 plugins/dsh-failover-search-plugin/cordis.patch.yml、plugins/dsh-failover-search-plugin/package.json、plugins/dsh-failover-search-plugin/src/client/index.tsx、plugins/dsh-failover-search-plugin/src/host/failover-provider.ts、plugins/dsh-failover-search-plugin/src/host/fetch-failover-provider.ts、plugins/dsh-failover-search-plugin/src/index.ts 及固定范围 inventory；组件：plugins/dsh-failover-search-plugin。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定子包的符号、Web 本地化和宿主链路，未检查凭据值或运行服务。
- 下一步：用固定公开语料比较任务结果、失败反应、关闭第三方和退出状态。

**分析版本**

- **仓库**：[FNOSP/fnos-dsh](https://github.com/FNOSP/fnos-dsh)
- **版本号**：8.3.32（[固定提交 024d318](https://github.com/FNOSP/fnos-dsh/tree/024d318405be23ee6cd5ab1ba4c2295b82c0546b)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

用固定公开问题和受控失败记录完成率、触达来源、接续时延及是否取得所需正文，见 [Q05](#research-q05)。

用固定公开语料比较任务结果、失败反应、关闭第三方和退出状态。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 1 | 36 | — | — | 602 |
| .ts | source | 40 | 4756 | 2903 | 1455 | — |
| .tsx | source | 4 | 1061 | 694 | 311 | — |
| .ts | test | 24 | 3408 | 2670 | 295 | — |

</details>

**活跃度**

[![Issue 未关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/FNOSP/fnos-dsh/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 10](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=10&color=737b86&logo=github)](https://github.com/FNOSP/fnos-dsh/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 13](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=13&color=737b86&logo=github)](https://github.com/FNOSP/fnos-dsh/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：研究者能否在公开资料查询遇到服务失败时继续，并核对实际发送范围？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 公开资料流程中什么操作变少？

**研究主题**：场景与需求、贡献与相对优势

#### 完整回答

宿主官方搜索或本地抓取失败时，原办法要人工换来源。子包挂载后把两个 Web 接缝分别设到组合 provider。它能在同一次调用内切到其他已经配置的来源，便于公开查询，但不证明文档内容完整或正确。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-failover-search-plugin/cordis.patch.yml:15-22](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/cordis.patch.yml#L15-L22)

两个固定 provider 及子包挂载。

```text
- id: web
  config:
    searchProvider: dsh-failover-search
    fetchProvider: dsh-failover-search

- insert:
    - id: dsh-failover-search
      name: '@tnnevol/dsh-failover-search'
```

**依据 2 · 源码核查**：[plugins/dsh-failover-search-plugin/src/index.ts:155-181](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/index.ts#L155-L181)

实际事件、搜索注册及抓取组装。

<details>
<summary>查看原文（27行）</summary>

```text
    },
    usage: {
      snapshot: () => usage.snapshot(),
      isFresh: () => usage.isFresh(),
      locallyLimited: label => usage.locallyLimited('tinyfish', label),
    },
    // 门控在每次调用时求值：切换开关对下一次搜索立即生效（AC-04）。
    shouldBypass: () => shouldBypassActiveSession(toggle),
    onAttempt: event => ctx.logger.debug('[failover-search] %s/%s %s (%dms)', event.platform, event.account, event.outcome, event.durationMs),
  })

  ctx.effect(() => ctx.web.registerSearchProvider(provider), 'dsh-failover-search: search provider')

  /**
   * 复合抓取提供方（FNOS-010-11）。
   *
   * 第一跳复用官方 `HttpFetchProvider`：limits 取官方默认档（与 `dsh-web-fetch-http`
   * 未配置时的默认一致），本地语义零变化。平台跳按 TinyFish → Tavily 排序——
   * TinyFish Fetch 免费且服务端渲染，Tavily Extract 消耗套餐配额，作次选。
   *
   * 账号复用 010-04 账号池：同一组 key，取每平台的**轮转头**账号（单次抓取没有
   * 均摊意义，但轮转推进让长期配额消耗仍均摊）。无账号的平台自然跳过。
   */
  const fetchProvider = new CompositeFetchProvider({
    id: FAILOVER_PROVIDER_ID,
    // 与搜索侧 onAttempt 对称：抓取也记逐跳事件，供诊断「这次取回走了哪一跳」。
    shouldBypass: () => shouldBypassActiveSession(toggle),
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-failover-search-plugin/src/index.ts:215-218](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/index.ts#L215-L218)

实际抓取注册。

```text
      },
    ],
  })
  ctx.effect(() => ctx.web.registerFetchProvider(fetchProvider), 'dsh-failover-search: fetch provider')
```

#### 缺口

- 真实失败发生率未知
  **影响**：无法量化省时
  **进一步探讨**：对照原来源搜索及取回一次

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 搜索和取回各如何处理失败？

**研究主题**：功能与机制、工程质量与复用

#### 完整回答

搜索按一次调用的设置快照排来源，关闭第三方会话时直接走官方。可选同平台重试会用另一个候选，成功即返回。抓取则本地优先，其后可经过配置的平台；取消立即停止，全部失败保留本地类别及分类信息。成功和取得足够正文是不同验收条件。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-failover-search-plugin/src/host/failover-provider.ts:124-151](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/host/failover-provider.ts#L124-L151)

搜索选择、退出与门控分支。

<details>
<summary>查看原文（28行）</summary>

```text
  async search(request: WebSearchRequest, signal?: AbortSignal): Promise<WebSearchResult> {
    // 一次搜索开始时快照配置：一次搜索内配置一致，保存后下一次搜索即生效。
    const settings = this.options.readSettings()
    const failures: string[] = []
    this.credentialFailure = undefined

    // 会话级门控（FNOS-010-12-AC-03）：该会话关掉「智能搜索」时不接入本插件——
    // 直接走官方，三方来源一次都不尝试（配额零消耗）。门控在**每次调用**时求值，
    // 因此切换开关对下一次搜索立即生效（AC-04）。
    if (this.options.shouldBypass?.() === true) {
      const result = await this.tryOfficial(request, signal, failures)
      if (result !== undefined) return result
      throw this.finalError(failures)
    }

    for (const sourceId of this.normalizedOrder(settings)) {
      if (sourceId === OFFICIAL_SOURCE_ID) {
        const result = await this.tryOfficial(request, signal, failures)
        if (result !== undefined) return result
        continue
      }

      const platform = sourceId as PlatformId
      const result = await this.tryPlatform(platform, request, settings, signal, failures)
      if (result !== undefined) return result
    }

    throw this.finalError(failures)
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-failover-search-plugin/src/host/failover-provider.ts:245-274](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/host/failover-provider.ts#L245-L274)

同平台尝试与取消。

<details>
<summary>查看原文（30行）</summary>

```text
    // 轮转只在本次可用的候选里推进；同一查询内已尝试过的账号不再重试。
    const start = this.cursors[platform].take(candidates)
    const ordered = [...candidates.slice(start), ...candidates.slice(0, start)]

    for (const [offset, account] of ordered.entries()) {
      // 同平台重试关闭时，只尝试轮转选中的第一个账号。
      if (offset > 0 && !settings.samePlatformRetry) break
      if (signal?.aborted === true) throw new WebError('搜索已取消', WEB_ABORTED)

      const startedAt = Date.now()
      try {
        const result = await adapter.search(request, account.key, signal)
        this.options.onAttempt({
          platform,
          account: account.label,
          outcome: 'succeeded',
          durationMs: Date.now() - startedAt,
        })
        return result
      } catch (error) {
        if (isAborted(error)) throw error
        failures.push(`${platform}/${account.label}：${describeFailure(error)}`)
        this.options.onAttempt({
          platform,
          account: account.label,
          outcome: 'failed',
          durationMs: Date.now() - startedAt,
        })
      }
    }
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-failover-search-plugin/src/host/fetch-failover-provider.ts:99-127](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/host/fetch-failover-provider.ts#L99-L127)

抓取逐跳与错误。

<details>
<summary>查看原文（29行）</summary>

```text
  async fetch(request: WebFetchRequest, signal?: AbortSignal): Promise<WebFetchResult> {
    const failures: { platform: string, error: unknown }[] = []

    for (const hop of this.hops()) {
      if (signal?.aborted) throw new WebError('web fetch aborted', 'WEB_ABORTED')
      if (hop.available === undefined || hop.available()) {
        const startedAt = Date.now()
        try {
          const result = await hop.call(request, signal)
          this.onHop?.({ platform: hop.platform, outcome: 'succeeded', url: request.url, durationMs: Date.now() - startedAt })
          return result
        } catch (error) {
          // 用户中止是终止信号，不是「这条路不通」：直抛，不再尝试任何跳。
          if (isAborted(error)) throw error
          this.onHop?.({ platform: hop.platform, outcome: 'failed', url: request.url, durationMs: Date.now() - startedAt })
          failures.push({ platform: hop.platform, error })
        }
      } else {
        this.onHop?.({ platform: hop.platform, outcome: 'skipped', url: request.url, durationMs: 0 })
        failures.push({ platform: hop.platform, error: new WebError(`fetch hop "${hop.platform}" is unavailable`, 'WEB_PROVIDER_UNAVAILABLE') })
      }
    }

    // 全跳失败：聚合各跳原因抛出。错误码取**本地跳**的码（与纯本地部署一致，AC-02）；
    // 本地跳缺位时用兜底码。消息带上各跳原因，诊断时不丢平台侧细节。
    const local = failures.find(f => f.platform === 'local')
    const code = (local !== undefined ? errorCode(local.error) : undefined) ?? 'WEB_PROVIDER_ERROR'
    const detail = failures.map(f => `${f.platform}: ${f.error instanceof Error ? f.error.message : String(f.error)}`).join('; ')
    throw new WebError(`all fetch hops failed (${detail})`, code)
```

</details>

#### 缺口

- 外部提供方返回质量未知
  **影响**：恢复成功不能代表已拿到完整证据
  **进一步探讨**：记录公开语料返回和失败分类

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 会话开关能控制哪些外发和配置？

**研究主题**：缺陷与关键质疑

#### 完整回答

主插件在网页工具派发的包装里绑定会话标识，搜索与抓取的门控读取该状态。默认只有公开内容也应核对搜索词和取回目标实际派到哪里。打开开关还尝试恢复 profile 的两个 Web 选择；关闭对调用生效，不能代替撤销 provider 设置和独立的已发生请求。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-failover-search-plugin/src/index.ts:137-142](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/index.ts#L137-L142)

工具派发作用域。

```text
  ctx.on('tools/execute', (exec, next) => {
    // 只包装网页工具：其余调用原样放行，不做任何多余包装。
    if (exec.name !== 'web_search' && exec.name !== 'web_fetch') return next()
    const sessionId = (exec.agent as { id?: string } | undefined)?.id
    return runWithSession(sessionId, toggle, () => next())
  })
```

**依据 2 · 源码核查**：[plugins/dsh-failover-search-plugin/src/index.ts:161-181](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/index.ts#L161-L181)

两链读取共用状态。

<details>
<summary>查看原文（21行）</summary>

```text
    // 门控在每次调用时求值：切换开关对下一次搜索立即生效（AC-04）。
    shouldBypass: () => shouldBypassActiveSession(toggle),
    onAttempt: event => ctx.logger.debug('[failover-search] %s/%s %s (%dms)', event.platform, event.account, event.outcome, event.durationMs),
  })

  ctx.effect(() => ctx.web.registerSearchProvider(provider), 'dsh-failover-search: search provider')

  /**
   * 复合抓取提供方（FNOS-010-11）。
   *
   * 第一跳复用官方 `HttpFetchProvider`：limits 取官方默认档（与 `dsh-web-fetch-http`
   * 未配置时的默认一致），本地语义零变化。平台跳按 TinyFish → Tavily 排序——
   * TinyFish Fetch 免费且服务端渲染，Tavily Extract 消耗套餐配额，作次选。
   *
   * 账号复用 010-04 账号池：同一组 key，取每平台的**轮转头**账号（单次抓取没有
   * 均摊意义，但轮转推进让长期配额消耗仍均摊）。无账号的平台自然跳过。
   */
  const fetchProvider = new CompositeFetchProvider({
    id: FAILOVER_PROVIDER_ID,
    // 与搜索侧 onAttempt 对称：抓取也记逐跳事件，供诊断「这次取回走了哪一跳」。
    shouldBypass: () => shouldBypassActiveSession(toggle),
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-failover-search-plugin/src/index.ts:343-359](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/index.ts#L343-L359)

开关和可能的 profile 更新。

<details>
<summary>查看原文（17行）</summary>

```text
    register(FAILOVER_TOGGLE_SET_ENDPOINT, async payload => {
      const request = payload as Partial<ToggleRequest>
      if (request.sessionId === undefined) throw new Error('toggle-set requires a sessionId')
      toggle.setEnabled(request.sessionId, request.enabled === true)
      if (request.enabled === true) {
        try {
          const outcome = await ensureWebSelection(ctx.get('settings') as SettingsFormsLike | undefined)
          if (outcome === 'updated') {
            ctx.logger.info('[failover-search] 已把 web 接缝的搜索/抓取选择切回本插件')
          }
        } catch (error) {
          ctx.logger.warn('[failover-search] 改写 web 接缝选择失败：%s', error instanceof Error ? error.message : String(error))
        }
      }
      const value: ToggleSnapshot = { enabled: toggle.isEnabled(request.sessionId) }
      return value
    })
```

</details>

#### 缺口

- 非该工具路径及真实部署覆盖未知
  **影响**：不能当成全宿主网络权限
  **进一步探讨**：对照下一次调用的实际路径和原配置

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 新版客户端增加什么，成本如何判断？

**研究主题**：依赖、兼容与流程、效果与总成本

#### 完整回答

Web 客户端加入多语字典注册，作用到设置和会话控件；用户应核对显示文本与实际状态。Node 和 DSH 版本限制来自包。多来源意味着额外配置、可能的付费及更长失败链。语言覆盖来源于挂载代码，服务可用与收费均需独立确认。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-failover-search-plugin/package.json:53-77](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/package.json#L53-L77)

版本和 Web 配置。

<details>
<summary>查看原文（25行）</summary>

```text
  "engines": {
    "node": ">=24.9.0",
    "dsh": "0.2.2-rc.5"
  },
  "scripts": {
    "build": "tsdown",
    "dev": "tsdown --watch",
    "typecheck": "tsc -p tsconfig.json",
    "check": "pnpm run typecheck && pnpm run test",
    "prepublishOnly": "pnpm run check",
    "publish:next": "pnpm publish --tag next --access public",
    "test": "vitest run --config vitest.config.ts",
    "test:e2e": "midscene-test --config tests/e2e/midscene.config.ts"
  },
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    },
    "client": {
      "inject": [
        "@deepseek-ai/dsh-client-locale",
        "@deepseek-ai/dsh-client-ui-plugin-manager",
        "@deepseek-ai/dsh-client-ui-primitives",
        "@deepseek-ai/dsh-client-ui-settings"
      ],
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-failover-search-plugin/src/client/index.tsx:51-73](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/client/index.tsx#L51-L73)

服务和字典注册。

<details>
<summary>查看原文（23行）</summary>

```text
export const inject = ['slots', 'locale', 'connection', 'configForms']

/** 用量区块与配置区的文案命名空间。 */
const NS = 'plugins.failoverSearch'

/** Connection 的 RPC 面（装饰性收窄，只用到 `call`）。 */
interface ConnectionRpc {
  call: <T>(channel: string, endpoint: string, payload: unknown, signal?: AbortSignal) => Promise<{ ok: true, value: T } | { ok: false, error: { code: string, message: string } }>
}

/**
 * 挂载配置区与用量区块。
 * @param ctx - 浏览器插件上下文。
 */
export function apply(ctx: ClientContext): void {
  ctx.effect(() => installSemiDshTheme(), 'dsh-failover-search: Semi DSH theme')
  ctx.effect(() => ctx.locale.register(NS, { zh, en }), 'dsh-failover-search: locale')
  ctx.effect(() => ensurePluginLanguages(ctx), 'dsh-failover-search: language pack')
  ctx.effect(
    () => registerPluginDictionaries(ctx, NS, { de, es, fr, it, ja, ko, ru }),
    'dsh-failover-search: locale dictionaries',
  )
  const t = ctx.locale.bind(NS) as (key: UsageLocaleKey) => string
```

</details>

**依据 3 · 源码核查**：[plugins/dsh-failover-search-plugin/src/client/index.tsx:248-254](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/client/index.tsx#L248-L254)

对话输入旁的实际控件槽。

```text
  ctx.slots.inject('conversation.input.left', () => ctx.slots.register({
    name: 'conversation.input.left',
    id: 'dsh-failover-search-toggle',
    order: 10,
    locale: NS,
    inject: (sessionId: string) => ({
      t,
```

#### 缺口

- 实际语言和配额未验
  **影响**：成本可能抵消恢复收益
  **进一步探讨**：比较固定任务的来源、请求和耗时

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 怎样验证任务收益而非只统计成功？

**研究主题**：采用判断、新假设与验证

#### 完整回答

以原官方与本地路径作基线，用公开问题和授权测试环境比较完整正文、失败类别、下一跳、时间和总请求。验证关闭第三方和恢复选择后再使用。若看到无意的多次外发、未完成取消或恢复不明确，改原宿主路径。

#### 证据与依据

**依据 1 · 源码核查**：[plugins/dsh-failover-search-plugin/src/host/fetch-failover-provider.ts:99-127](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/host/fetch-failover-provider.ts#L99-L127)

验证恢复和中止的观测依据。

<details>
<summary>查看原文（29行）</summary>

```text
  async fetch(request: WebFetchRequest, signal?: AbortSignal): Promise<WebFetchResult> {
    const failures: { platform: string, error: unknown }[] = []

    for (const hop of this.hops()) {
      if (signal?.aborted) throw new WebError('web fetch aborted', 'WEB_ABORTED')
      if (hop.available === undefined || hop.available()) {
        const startedAt = Date.now()
        try {
          const result = await hop.call(request, signal)
          this.onHop?.({ platform: hop.platform, outcome: 'succeeded', url: request.url, durationMs: Date.now() - startedAt })
          return result
        } catch (error) {
          // 用户中止是终止信号，不是「这条路不通」：直抛，不再尝试任何跳。
          if (isAborted(error)) throw error
          this.onHop?.({ platform: hop.platform, outcome: 'failed', url: request.url, durationMs: Date.now() - startedAt })
          failures.push({ platform: hop.platform, error })
        }
      } else {
        this.onHop?.({ platform: hop.platform, outcome: 'skipped', url: request.url, durationMs: 0 })
        failures.push({ platform: hop.platform, error: new WebError(`fetch hop "${hop.platform}" is unavailable`, 'WEB_PROVIDER_UNAVAILABLE') })
      }
    }

    // 全跳失败：聚合各跳原因抛出。错误码取**本地跳**的码（与纯本地部署一致，AC-02）；
    // 本地跳缺位时用兜底码。消息带上各跳原因，诊断时不丢平台侧细节。
    const local = failures.find(f => f.platform === 'local')
    const code = (local !== undefined ? errorCode(local.error) : undefined) ?? 'WEB_PROVIDER_ERROR'
    const detail = failures.map(f => `${f.platform}: ${f.error instanceof Error ? f.error.message : String(f.error)}`).join('; ')
    throw new WebError(`all fetch hops failed (${detail})`, code)
```

</details>

**依据 2 · 源码核查**：[plugins/dsh-failover-search-plugin/src/index.ts:343-359](https://github.com/FNOSP/fnos-dsh/blob/024d318405be23ee6cd5ab1ba4c2295b82c0546b/plugins/dsh-failover-search-plugin/src/index.ts#L343-L359)

选择与开关。

<details>
<summary>查看原文（17行）</summary>

```text
    register(FAILOVER_TOGGLE_SET_ENDPOINT, async payload => {
      const request = payload as Partial<ToggleRequest>
      if (request.sessionId === undefined) throw new Error('toggle-set requires a sessionId')
      toggle.setEnabled(request.sessionId, request.enabled === true)
      if (request.enabled === true) {
        try {
          const outcome = await ensureWebSelection(ctx.get('settings') as SettingsFormsLike | undefined)
          if (outcome === 'updated') {
            ctx.logger.info('[failover-search] 已把 web 接缝的搜索/抓取选择切回本插件')
          }
        } catch (error) {
          ctx.logger.warn('[failover-search] 改写 web 接缝选择失败：%s', error instanceof Error ? error.message : String(error))
        }
      }
      const value: ToggleSnapshot = { enabled: toggle.isEnabled(request.sessionId) }
      return value
    })
```

</details>

#### 缺口

- 真实 profile 尚未验证
  **影响**：限公开低敏试用
  **进一步探讨**：记录同一次任务的结果和退出

[返回分类](../../views/categories/RESEARCH-KNOWLEDGE.md) · [返回首页](../../../README.md)

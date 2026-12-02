# DSH Providers Hub

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[a3668ed](https://github.com/iJetLi/dsh-providers-hub/tree/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6)

<!-- BEGIN META -->
[![GitHub ★ 206](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=206&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/iJetLi/dsh-providers-hub) [![npm 30d 14,154](https://img.shields.io/static/v1?label=npm+30d&message=14%2C154&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-providers-hub) [![最新发布 2026-11-30](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-30&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-providers-hub)
<!-- END META -->

> **功能**：集中呈现授权模型目录和账号状态，并提供本地兼容入口。

> **亮点**：目录集中并按需要预热，输出状态独立处理。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：目录、网关接受与提供方授权或用量不能互证。[Q03](#research-q03)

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
  - [Q01 · 统一目录为已授权模型用户增加什么？](#detail-section-11)
  - [Q02 · 取消与显示过内容的失败应如何处理？](#detail-section-12)
  - [Q03 · 网关与账号状态的实际保护边界是什么？](#detail-section-13)
  - [Q04 · 怎样验证调用、拒绝和撤离？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已获供应商授权并需在同一 DSH 宿主查看多个模型的团队

使用独立供应商入口核目录和用量。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型目录 | 查看已配置模型 | 使用资格须独立核 |
| 兼容入口 | 挂载本地客户端 | 先核请求边界 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与已授权供应商 | 必需 | 目录及调用 | 回原入口 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 试验 | 只用单路 | 核授权与请求完成 |
| 退出 | 回原供应商 | 复核账务 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 持续 | 按账单与请求 | 管理目录与账号 | 费用未测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 目录 | 可集中显示 | 可用性未实测 |

> **思考**：目录、网关接受与提供方授权或用量不能互证。[Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：目录集中并按需要预热，输出状态独立处理。[Q01](#research-q01) [Q02](#research-q02)

宿主装入目录服务、模型适配器、余额缓存及兼容网关。

<a id="detail-section-5"></a>

### 1.4 主要限制

目录、网关接受与提供方授权或用量不能互证。[Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

维护已授权模型目录的 DSH 团队，可从单一离线模拟供应商观察。相比逐个服务配置，Hub 集中呈现目录状态并能核对响应结束。若授权、输出或费用对应不上，停止聚合，回原供应商入口。 [Q04](#research-q04)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/index.ts、src/catalog-prewarm.ts、src/aggregate-adapter.ts、src/balance-cache.ts、src/openai-gateway/server.ts、src/openai-gateway/runtime.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：先使用一个已授权或离线模拟供应商，核所选模型、已产出结果、取消和实际用量。以统一目录与原生供应商入口对照延迟和排障时间。若显示与真实授权不一致、活动响应异常拼接或账务不可追溯，则停止试用并回原供应商。

**分析版本**

- **仓库**：[iJetLi/dsh-providers-hub](https://github.com/iJetLi/dsh-providers-hub)
- **版本号**：0.2.1-rc.5（[固定提交 a3668ed](https://github.com/iJetLi/dsh-providers-hub/tree/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6)）
- **版本日期**：2026-12-01（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

按请求记录已见状态与用量可降低排障成本。[Q04](#research-q04)

先使用一个已授权或离线模拟供应商，核所选模型、已产出结果、取消和实际用量。以统一目录与原生供应商入口对照延迟和排障时间。若显示与真实授权不一致、活动响应异常拼接或账务不可追溯，则停止试用并回原供应商。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 65 | 47986 | — | — | 698001 |
| .js | source | 54 | 38264 | 17866 | 19276 | — |
| .mjs | source | 14 | 3365 | 2340 | 756 | — |
| .ts | source | 352 | 238692 | 108277 | 121058 | — |
| .ts | test | 802 | 319106 | 214943 | 80961 | — |
| .md | test | 1 | 445 | — | — | 9634 |

</details>

**活跃度**

[![Issue 未关闭 40](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=40&color=737b86&logo=github)](https://github.com/iJetLi/dsh-providers-hub/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 89](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=89&color=737b86&logo=github)](https://github.com/iJetLi/dsh-providers-hub/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 60](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=60&color=737b86&logo=github)](https://github.com/iJetLi/dsh-providers-hub/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：集中呈现授权模型目录和账号状态，并提供本地兼容入口。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 统一目录为已授权模型用户增加什么？

**研究主题**：场景与需求、贡献与相对优势、功能与机制

#### 完整回答

有多个已授权供应商的团队可在同一宿主管理目录和可用模型。新版目录预热先筛选存在启用账户的供应商，检查异常保守保留，单家失败只记警告。显示模型目录不能证明该模型已授权或可调用。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:7449-7460](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/index.ts#L7449-L7460)

宿主将预热生命周期接进插件。

<details>
<summary>查看原文（12行）</summary>

```text
  ctx.effect(() => startCatalogPrewarm({
    providers: prewarmProviders,
    warm: (provider) => ctx.llm.listModels(provider),
    logger: { warn: (message) => ctx.logger?.warn?.(message) },
  }))


  // ⚠️ **命名对象**（2026-10-08 改，原为 13 个位置参数）：位置参数下改顺序/插队
  // 都会**静默错位**（症状是「某个 provider 用另一个 provider 的凭据续期」），
  // 本仓库历史上因此复发 6 次。命名对象让错位在类型层面不可能，且新增 provider
  // 只加一个键。
  //
```

</details>

**依据 2 · 源码核查**：[src/catalog-prewarm.ts:156-194](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/catalog-prewarm.ts#L156-L194)

预热筛选与独立失败。

<details>
<summary>查看原文（39行）</summary>

```text
export function selectPrewarmProviders(
  providers: readonly string[],
  listAccounts: (provider: string) => readonly { enabled?: boolean }[],
): string[] {
  return providers.filter((provider) => {
    try {
      return listAccounts(provider).some((account) => account.enabled !== false)
    } catch {
      return true
    }
  })
}

/**
 * 启动有界预热，返回**停止函数**（须挂到 `ctx.effect` 上）。
 *
 * 每轮对每个 provider 各调一次 {@link CatalogPrewarmOptions.warm}。
 * 单个 provider 失败**不影响**其余（`Promise.allSettled` 语义）——
 * 一个未登录的 provider 不该让其它 provider 的预热一起消失。
 */
export function startCatalogPrewarm(options: CatalogPrewarmOptions): () => void {
  const delays = options.delaysMs ?? CATALOG_PREWARM_DELAYS_MS
  const schedule = options.schedule ?? defaultSchedule
  let stopped = false
  const cancels: Array<() => void> = []

  /** 跑一轮：逐 provider 触发读取，全部失败都只记日志。 */
  const runRound = async (): Promise<void> => {
    // 逐 provider 独立等待，避免一个 provider 的慢请求拖住其余
    // （它们本就互不依赖，且各自的闸门负责去重与冷却）。
    await Promise.allSettled(options.providers.map(async (provider) => {
      try {
        await options.warm(provider)
      } catch (error) {
        options.logger?.warn?.(
          `[jet-hub] 目录预热失败（${provider}）：${error instanceof Error ? error.message : String(error)}`,
        )
      }
    }))
```

</details>

#### 缺口

- 不同服务的目录与真实可用范围未运行
  **影响**：缓存可见不等于上游授权
  **进一步探讨**：以单个已授权模拟服务核目录新旧和实际调用身份

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 取消与显示过内容的失败应如何处理？

**研究主题**：工程质量与复用、缺陷与关键质疑、功能与机制

#### 完整回答

聚合适配器在已有可见内容前暂存用量帧，开始输出时送出暂存帧；即使没有可见帧，流正常结束也补送最后暂存的用量。只在流正常结束且记录过可见内容时提交实际渠道状态。取消分类命中时直接向上抛，此判断先于是否已有输出；普通错误若已输出也停止。响应无拼接仍不能证明上游没有计费。后台余额刷新为独立流程，未到期的停用账号会被过滤。

#### 证据与依据

**依据 1 · 源码核查**：[src/aggregate-adapter.ts:3087-3100](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/aggregate-adapter.ts#L3087-L3100)

按是否已产出可见响应记录状态。

<details>
<summary>查看原文（14行）</summary>

```text
            if (!emitted && chunk.type === 'usage') {
              pendingUsage = chunk
              continue
            }
            if (isVisibleContent(chunk)) {
              emitted = true
              if (pendingUsage !== undefined) {
                yield pendingUsage
                pendingUsage = undefined
              }
              // ⚠️ **先记「待定」渠道，不立刻写进 Map**（真实缺陷，对抗审计实测证伪）。
              //
              // 规格 §6.3 P3 的原文是「**只在成功时写** —— 写失败候选会让徽标指向一个
              // 刚刚失败、甚至已无额度的渠道」。而旧实现写在「首个可见 chunk」时：
```

</details>

**依据 2 · 源码核查**：[src/aggregate-adapter.ts:3124-3135](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/aggregate-adapter.ts#L3124-L3135)

已有输出后的错误边界。

<details>
<summary>查看原文（12行）</summary>

```text
          if (emitted) {
            // 已经吐过内容：不能切换（否则把两段回答拼在一起）。
            self.ctx.logger?.warn?.(
              `[aggregate] ${target.provider}（${target.realId}）在产出内容后失败，`
              + `不再切换候选（已产出的内容无法撤回）：${String(error)}`,
            )
            throw error
          }
          // ⚠️⚠️ **已开过任何块 ⇒ 不得切换**（含 `text`）。
          //
          // ## 为什么不能按类型豁免（我先前的修法有**实证明文的盲区**）
          //
```

</details>

**依据 3 · 源码核查**：[src/balance-cache.ts:1072-1089](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/balance-cache.ts#L1072-L1089)

新版后台余额刷新与同进程串行约束。

<details>
<summary>查看原文（18行）</summary>

```text
  const tick = async (): Promise<void> => {
    if (running) {
      options.warn?.('[jet-hub] 上一轮余额刷新尚未结束，跳过本轮')
      return
    }
    running = true
    try {
      const accounts = await options.listAccounts()
      // ⚠️ **逐账号串行**（模块头约束 2）：并发打上游会触发风控。**不得** `Promise.all`。
      for (const account of accounts) {
        if (typeof account?.id !== 'string' || typeof account?.provider !== 'string') continue
        const key = keyOf(account.provider, account.id)
        // 停用账号走低频节奏（`staleTtlMs`），启用账号每轮都可能被刷。
        // ⚠️ 缺省起点取 `startEpoch`（`?? 0` 会让判据恒真，见 `startEpoch` 的注释）：
        //    首轮跳过 ⇒ 之后时钟推进到点时它**必**被刷（重新启用时不是死凭据）。
        if (account.enabled === false
          && now() - lastFlushedOr(key) < staleTtlMs) continue
        if (!isDue(account.provider, account.id)) continue
```

</details>

**依据 4 · 源码核查**：[src/aggregate-adapter.ts:3106-3130](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/aggregate-adapter.ts#L3106-L3130)

输出用量、成功提交渠道、取消与已有输出的失败保护。

<details>
<summary>查看原文（25行）</summary>

```text
              pendingProvider = target.provider
            }
            yield chunk
          }
          if (pendingUsage !== undefined) yield pendingUsage
          // ⚠️ 走到这里 = 该候选的流**正常结束**（没有抛错、没有失败帧）⇒ 提交「实际选中」。
          if (pendingProvider !== undefined) {
            // ⚠️ 是**实际发往**的 `target.provider`，不是候选序第一个（带图改道时可能不同）。
            // ⚠️ 同时更新「最近一次」指针：`Map` 的迭代顺序是**插入顺序**，
            //    覆盖已存在的键**不改变**其位置 ⇒ 不能靠它取「最近」。
            self.activeProviderByModel.set(modelKey, pendingProvider)
            self.lastActiveProvider = pendingProvider
          }
          return
        } catch (error) {
          lastError = error
          // ⚠️ 中止/取消**不换候选**，立刻向上抛。
          if (isAbortLike(error, options.signal)) throw error
          if (emitted) {
            // 已经吐过内容：不能切换（否则把两段回答拼在一起）。
            self.ctx.logger?.warn?.(
              `[aggregate] ${target.provider}（${target.realId}）在产出内容后失败，`
              + `不再切换候选（已产出的内容无法撤回）：${String(error)}`,
            )
            throw error
```

</details>

#### 缺口

- 取消与在途上游收费未验证
  **影响**：响应不拼接不等于没有账务或外部副作用
  **进一步探讨**：在离线替身分别核已输出后错误、用户取消与使用回执

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 网关与账号状态的实际保护边界是什么？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、效果与总成本

#### 完整回答

本地兼容网关有自己的访问验证，并独立于供应商账户授权和账务。管理方换绑定时从运行状态移出旧实例，调用 detachListen 停止接新连接，并异步关闭旧实例。旧连接先等待有限的在途收尾，未结束的请求才中断。新监听能否接替、旧响应是否完成和上游收费需独立确认；页面或网关授权都不足以证明租户隔离。

#### 证据与依据

**依据 1 · 源码核查**：[src/openai-gateway/server.ts:81-102](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/openai-gateway/server.ts#L81-L102)

监听变化与在途关闭边界。

<details>
<summary>查看原文（22行）</summary>

```text
  close(options?: { drainActiveMs?: number }): Promise<void>
  /**
   * **只交出监听端口**，把在途请求留给后台排水（Gitee issue IKQODR 缺陷 2）。
   *
   * ## 为什么需要它
   *
   * `listen()` 的绑定地址在创建时定格，所以「允许局域网访问」翻转只能**重建实例**。
   * 而换绑原先是「先 `await close()`、再起新实例」⇒ 两者叠加出两个用户可见后果：
   *
   * 1. **在途流被当场砍断**（`close()` 第一行就 `abort()`，250ms 只够刷缓冲，
   *    实测一轮 6 帧的流只收到 3 帧就被 abort）；
   * 2. **空窗期下游全被拒**（实测换绑窗口内探测到 `ECONNREFUSED`）。
   *
   * 本方法把「交端口」与「关实例」拆开：
   * - `closeIdleConnections()`：清掉空闲 keep-alive（它们不承载在途响应，却会让
   *   close 回调等满 `keepAliveTimeout` 的 120s）；
   * - `close()`：**停止 accept、释放端口**（实测 Node 24：之后同端口可立即重新
   *   `listen()`，已建立的连接不受影响）；
   * - **不 abort**：在途响应继续跑，由后续 `close({ drainActiveMs })` 排水。
   *
   * ⇒ 换绑流程变成「旧实例 detachListen() → 新实例 start() 接管新连接 →
   *   旧实例后台排水」，**端口空窗期缩到近乎为零**，且不砍断在途请求。
```

</details>

**依据 2 · 源码核查**：[src/openai-gateway/server.ts:277-282](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/openai-gateway/server.ts#L277-L282)

网关访问验证入口。

```text
function authorized(request: IncomingMessage, key: string): boolean {
  const value = request.headers.authorization
  return typeof value === 'string' && value === `Bearer ${key}`
}

function getHome(options: OpenAiGatewayOptions): string {
```

**依据 3 · 源码核查**：[src/openai-gateway/runtime.ts:312-322](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/openai-gateway/runtime.ts#L312-L322)

管理方实际先解绑再安排旧实例后台关闭。

<details>
<summary>查看原文（11行）</summary>

```text
    try {
      stale.detachListen()
    } catch (error) {
      const detail = error instanceof Error ? error.message : String(error)
      console.warn(`[openai-gateway] 交出监听端口失败（换绑重建）：${detail}`)
    }
    // 后台排水：给在途请求跑完的窗口（`CLOSE_DRAIN_ACTIVE_MS`），不 await。
    void stale.close({ drainActiveMs: CLOSE_DRAIN_ACTIVE_MS }).catch((error: unknown) => {
      const detail = error instanceof Error ? error.message : String(error)
      console.warn(`[openai-gateway] 旧实例排水失败（换绑重建）：${detail}`)
    })
```

</details>

**依据 4 · 源码核查**：[src/openai-gateway/server.ts:1060-1067](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/openai-gateway/server.ts#L1060-L1067)

实际停收新连接而保留已开始响应。

```text
      // 只清空闲连接：它们不承载在途响应，却会让 close 回调等满 keepAliveTimeout。
      if (typeof current.closeIdleConnections === 'function') current.closeIdleConnections()
      // 停止 accept 并释放端口；回调里的错误按契约忽略（未监听时会有
      // `Server is not running.`，不影响任何状态）。
      try {
        current.close(() => {})
      } catch { /* 已关闭，忽略 */ }
      logger.info('[openai-gateway] 已交出监听端口（在途请求继续跑）')
```

**依据 5 · 源码核查**：[src/openai-gateway/server.ts:969-978](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/openai-gateway/server.ts#L969-L978)

关闭时优先在途收尾，逾时中断。

<details>
<summary>查看原文（10行）</summary>

```text
        if (drainActiveMs > 0 && active.size > 0) {
          const drained = await awaitActiveDrained(drainActiveMs)
          if (!drained) {
            logger.warn(
              `[openai-gateway] 在途请求未在 ${drainActiveMs}ms 内跑完，将中断剩余 ${active.size} 个`,
            )
          }
        }
        // 排水结束后（或 drainActiveMs === 0 的立即路径）才 abort 剩余的。
        for (const controller of active) controller.abort()
```

</details>

#### 缺口

- 配置中的账号隔离和并发存储未运行
  **影响**：访问权限需与账务归属一起核对
  **进一步探讨**：使用单租户模拟网关观察拒绝和退出，避免接入真实凭据

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样验证调用、拒绝和撤离？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

在单一授权或离线供应商替身中同时观察正常、已输出后失败、取消与具体用量。换绑定时分别核新请求是否进入新实例、旧实例的在途请求是否有机会完成，以及逾时能否停止。若目录、最终服务或费用对应不上，先停用 Hub 并回原供应商。

#### 证据与依据

**依据 1 · 源码核查**：[src/catalog-prewarm.ts:176-194](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/catalog-prewarm.ts#L176-L194)

预热错误仅记警告。

<details>
<summary>查看原文（19行）</summary>

```text
export function startCatalogPrewarm(options: CatalogPrewarmOptions): () => void {
  const delays = options.delaysMs ?? CATALOG_PREWARM_DELAYS_MS
  const schedule = options.schedule ?? defaultSchedule
  let stopped = false
  const cancels: Array<() => void> = []

  /** 跑一轮：逐 provider 触发读取，全部失败都只记日志。 */
  const runRound = async (): Promise<void> => {
    // 逐 provider 独立等待，避免一个 provider 的慢请求拖住其余
    // （它们本就互不依赖，且各自的闸门负责去重与冷却）。
    await Promise.allSettled(options.providers.map(async (provider) => {
      try {
        await options.warm(provider)
      } catch (error) {
        options.logger?.warn?.(
          `[jet-hub] 目录预热失败（${provider}）：${error instanceof Error ? error.message : String(error)}`,
        )
      }
    }))
```

</details>

**依据 2 · 源码核查**：[src/openai-gateway/server.ts:81-102](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/openai-gateway/server.ts#L81-L102)

关闭与在途收尾可分别验收。

<details>
<summary>查看原文（22行）</summary>

```text
  close(options?: { drainActiveMs?: number }): Promise<void>
  /**
   * **只交出监听端口**，把在途请求留给后台排水（Gitee issue IKQODR 缺陷 2）。
   *
   * ## 为什么需要它
   *
   * `listen()` 的绑定地址在创建时定格，所以「允许局域网访问」翻转只能**重建实例**。
   * 而换绑原先是「先 `await close()`、再起新实例」⇒ 两者叠加出两个用户可见后果：
   *
   * 1. **在途流被当场砍断**（`close()` 第一行就 `abort()`，250ms 只够刷缓冲，
   *    实测一轮 6 帧的流只收到 3 帧就被 abort）；
   * 2. **空窗期下游全被拒**（实测换绑窗口内探测到 `ECONNREFUSED`）。
   *
   * 本方法把「交端口」与「关实例」拆开：
   * - `closeIdleConnections()`：清掉空闲 keep-alive（它们不承载在途响应，却会让
   *   close 回调等满 `keepAliveTimeout` 的 120s）；
   * - `close()`：**停止 accept、释放端口**（实测 Node 24：之后同端口可立即重新
   *   `listen()`，已建立的连接不受影响）；
   * - **不 abort**：在途响应继续跑，由后续 `close({ drainActiveMs })` 排水。
   *
   * ⇒ 换绑流程变成「旧实例 detachListen() → 新实例 start() 接管新连接 →
   *   旧实例后台排水」，**端口空窗期缩到近乎为零**，且不砍断在途请求。
```

</details>

**依据 3 · 源码核查**：[src/openai-gateway/runtime.ts:312-322](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/openai-gateway/runtime.ts#L312-L322)

生命周期控制层调用。

<details>
<summary>查看原文（11行）</summary>

```text
    try {
      stale.detachListen()
    } catch (error) {
      const detail = error instanceof Error ? error.message : String(error)
      console.warn(`[openai-gateway] 交出监听端口失败（换绑重建）：${detail}`)
    }
    // 后台排水：给在途请求跑完的窗口（`CLOSE_DRAIN_ACTIVE_MS`），不 await。
    void stale.close({ drainActiveMs: CLOSE_DRAIN_ACTIVE_MS }).catch((error: unknown) => {
      const detail = error instanceof Error ? error.message : String(error)
      console.warn(`[openai-gateway] 旧实例排水失败（换绑重建）：${detail}`)
    })
```

</details>

**依据 4 · 源码核查**：[src/openai-gateway/server.ts:969-978](https://github.com/iJetLi/dsh-providers-hub/blob/a3668edf5f2d3c2a3308c5046892c8b127ddc7a6/src/openai-gateway/server.ts#L969-L978)

区分正常收尾和中断剩余。

<details>
<summary>查看原文（10行）</summary>

```text
        if (drainActiveMs > 0 && active.size > 0) {
          const drained = await awaitActiveDrained(drainActiveMs)
          if (!drained) {
            logger.warn(
              `[openai-gateway] 在途请求未在 ${drainActiveMs}ms 内跑完，将中断剩余 ${active.size} 个`,
            )
          }
        }
        // 排水结束后（或 drainActiveMs === 0 的立即路径）才 abort 剩余的。
        for (const controller of active) controller.abort()
```

</details>

#### 缺口

- 账户保留、真实费用和恢复耗时未测
  **影响**：自动化回执和实际账单可能相差
  **进一步探讨**：用故障替身核关闭、请求数和最终渠道，再由管理员按授权核记录

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

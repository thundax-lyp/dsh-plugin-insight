# dsh-agy-link

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[b8962ba](https://github.com/amlyczz/dsh-agy-link/tree/b8962bae920959ede88edb38c890daf66e65ac17)

<!-- BEGIN META -->
[![GitHub ★ 269](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=269&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/amlyczz/dsh-agy-link) [![npm 30d 44,251](https://img.shields.io/static/v1?label=npm+30d&message=44%2C251&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agy-link) [![最新发布 2026-11-29](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-29&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agy-link)
<!-- END META -->

> **功能**：把 Google Antigravity CLI 的模型、流式输出和账号操作接入 DeepSeek Harness。

> **亮点**：[Q01](#research-q01) 可把外部 CLI 的工具进度和续接映射到原会话。[Q02](#research-q02) 使已发现的账号目录优先于过期配额，能收窄某些显示误判。

> **主要限制**：[Q03](#research-q03) 的导入成功仍不足以确认系统凭据已持久化；[Q04](#research-q04) 的媒体策略收紧但要随宿主核查。[Q01](#research-q01) 的默认权限配置也需要单独审阅。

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
  - [Q01 · DSH 模型适配相较独立 CLI 适合哪类任务，续接会发生什么？](#detail-section-11)
  - [Q02 · 切换账号后模型与订阅等级分别何时可信？](#detail-section-12)
  - [Q03 · 账号导入、备份及并发槽释放分别说明了什么？](#detail-section-13)
  - [Q04 · 新版媒体预览和桌面打开的授权边界有什么变化？](#detail-section-14)
  - [Q05 · 哪些用户值得继续观察，何时退回独立 CLI？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：[Q01](#research-q01) 的对象是有可用独立 CLI，却希望保留同一 DSH 会话和工具过程的开发者。

原有做法是离开 DSH 运行 CLI，再手工复制输出。集成可在同一应用保留工具进度，但上游模型和授权仍需要单独维护。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 模型适配 | 调用 CLI 并续接工具流 | 须有可用账号与受控模式 |
| 账号与额度 | 选择账号、查看目录与额度 | 显示与可执行状态分别检查 |
| 媒体预览与打开 | 核对会话中的本机结果 | 需要对应授权和允许根 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH llm 与 commands | 是 | 模型与命令注册 | 主功能无法接线 |
| agy CLI、上游网络及账号 | 按调用必需 | 提供模型和额度 | 插件可挂载但调用不成立 |
| Web 服务与设置槽 | 仅图形管理 | 展示目录和媒体 | 使用受限，需要核查宿主配置 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户使用隔离组态和合成素材 | 保留既有 CLI 工作流 |
| 调用 | 宿主输出同一会话的结果 | 核对实际账号及模式 |
| 退出 | 用户验证结果、清理与退路 | 未知时继续独立 CLI |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 外部账号、网络和本机 CLI | 核对兼容和权限 | 现金成本未知 |
| 持续 | 目录与额度刷新和外部模型 | 维护账户和宿主升级 | 真实频次和消耗未测 |
| 失败恢复 | 重试可能再占容量 | 核对工具结果、状态和可退出性 | 恢复时间未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 工作连续性 | 同一宿主流和工具记录 | 实际节时和外部操作副作用 |
| 账号可见性 | 有效目录和等级复核按条件处理 | 真实模型权益与刷新时效 |
| 本机资源 | 对范围、来源和类型分别检查 | 具体部署的跨会话权限 |

> **思考**：[Q03](#research-q03) 的导入成功仍不足以确认系统凭据已持久化；[Q04](#research-q04) 的媒体策略收紧但要随宿主核查。[Q01](#research-q01) 的默认权限配置也需要单独审阅。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 可把外部 CLI 的工具进度和续接映射到原会话。[Q02](#research-q02) 使已发现的账号目录优先于过期配额，能收窄某些显示误判。

[Q01](#research-q01) 的内存继续与重组分支、[Q02](#research-q02) 的按账号时钟分别呈现会话与目录的一致性边界。[Q04](#research-q04) 将资源范围和打开权限分离。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 的导入成功仍不足以确认系统凭据已持久化；[Q04](#research-q04) 的媒体策略收紧但要随宿主核查。[Q01](#research-q01) 的默认权限配置也需要单独审阅。

<a id="detail-section-6"></a>

### 1.5 使用建议

先按 [Q05](#research-q05) 在隔离配置核对一条纯文本任务的实际账户和权限。任何阶段需要改动真实凭据或无法确认退出状态，都先停用插件并保留 CLI 原流程。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持运行接线、目录和权限机制的有限判断。没有本轮实际安装、模型任务或凭据写入验证。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、package.json、src/client/sections/AccountsPanel.ts、src/common/account-models.ts、src/domain/credentials/backup.ts、src/features/quota/refresh.ts、src/host/adapter.ts、src/host/media-open.ts、src/host/media-route.ts、src/host/models.ts、src/host/plan-tier-reverify.ts、src/host/pool-auth.ts、src/host/quota.ts、src/index.ts、src/provider/attempt-slot.ts、src/provider/call-context.ts、src/transport/http/routes/media.ts、src/transport/http/routes/pool.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定提交的宿主、客户端、配额、凭据处理和媒体路径静态核查。没有读写实际凭据。
- 下一步：先在隔离无敏感数据的 profile 核对账号映射、模式、读写权限和停用状态；真实 Google 服务结果须单独验收。

**分析版本**

- **仓库**：[amlyczz/dsh-agy-link](https://github.com/amlyczz/dsh-agy-link)
- **版本号**：0.6.122（[固定提交 b8962ba](https://github.com/amlyczz/dsh-agy-link/tree/b8962bae920959ede88edb38c890daf66e65ac17)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 提出把账号目录的来源和时间显示到实际运行结果旁，若模拟切换、失败和未确认的实测中没有减少误选和排查，就放弃。

先在隔离无敏感数据的 profile 核对账号映射、模式、读写权限和停用状态；真实 Google 服务结果须单独验收。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 41 | 8885 | — | — | 245678 |
| .mjs | source | 6 | 767 | 561 | 161 | — |
| .mts | source | 2 | 168 | 131 | 20 | — |
| .ts | source | 412 | 80091 | 62648 | 12633 | — |
| .ts | test | 243 | 61825 | 52765 | 4280 | — |
| .mjs | test | 1 | 450 | 359 | 76 | — |
| .mjs | example | 2 | 128 | 108 | 14 | — |
| .md | test | 1 | 43 | — | — | 649 |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/amlyczz/dsh-agy-link/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 94](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=94&color=737b86&logo=github)](https://github.com/amlyczz/dsh-agy-link/issues?q=is%3Aissue+created%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z) [![近30天关闭 94](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=94&color=737b86&logo=github)](https://github.com/amlyczz/dsh-agy-link/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T02%3A09%3A25.610Z..2026-12-02T02%3A09%3A25.610Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：已有 Antigravity CLI 的开发者能否在 DSH 中保留会话和工具结果，新版的账号显示、凭据与本机资源管理在什么条件下可信？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · DSH 模型适配相较独立 CLI 适合哪类任务，续接会发生什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

已有独立 agy 且反复在 DSH 开发的人，可通过宿主模型适配器保留工具进度并继续同一任务。相比切回终端再手工复制对话，增量是把外部 CLI 输出和工具事件接回原宿主生命周期，模型与服务权益依然来自 agy 上游。适配器按末尾工具上下文接续内存记录；若没有可消费结果、遇到满足重试条件的失败或记录已丢失，则回到重新组装提示，不能把重试当作同一外部动作只执行一次。默认权限仍需复核：常规配置默认为跳过确认，辅助链有单独计划模式，实际权限要看调用路径和宿主。

#### 证据与依据

**依据 1 · 源码核查**：[src/index.ts:172-195](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/index.ts#L172-L195)

启用时向宿主注册适配器，并随关闭更新或释放注册。

<details>
<summary>查看原文（24行）</summary>

```text
  let adapterHandle: { replace?: (providers: string[]) => void; dispose?: () => void } | null = null
  const syncAdapterRegistration = (): void => {
    const want = getConfig().enabled
    if (want) {
      if (adapterHandle === null) {
        try {
          adapterHandle = (ctx.llm.registerAdapter([PROVIDER_ID], adapter) as unknown as typeof adapterHandle) ?? {}
          log('registered provider route: ' + PROVIDER_ID)
        } catch (e) {
          log('adapter registration failed: ' + String(e))
        }
      } else if (typeof adapterHandle.replace === 'function') {
        adapterHandle.replace([PROVIDER_ID])
      }
    } else if (adapterHandle !== null) {
      if (typeof adapterHandle.replace === 'function') {
        adapterHandle.replace([])
      } else if (typeof adapterHandle.dispose === 'function') {
        adapterHandle.dispose()
        adapterHandle = null
      }
    }
  }
  syncAdapterRegistration()
```

</details>

**依据 2 · 源码核查**：[src/host/adapter.ts:265-299](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/adapter.ts#L265-L299)

实时记录续接与已终止、失败或丢失情况下重新准备分别处理。

<details>
<summary>查看原文（35行）</summary>

```text
    const bridgeTools = resolveBridgeToolSupport(options.tools, options.system, { planActive: isPlanMode(options.messages, options.system, livePlanMode), aux: isAux })
    // Native tool mirroring continuation spans (v0.3): resume live RunRecording without re-running prompt assembly.
    const continuation = detectContinuation(options.messages)
    if (continuation !== null) {
      const rec = this.deps.runs.get(continuation.runId)
      // Do not re-drive a settled recording that failed account-scoped or lacks finishable events:
      // forget it so prompt assembly can rotate accounts or retry cleanly.
      const deadFailure = rec !== undefined && rec.isSettled ? rec.failureInfo : null
      const mirrorLive = policy.mirrorTools && hasToolSupport && (this.deps.isMirrorToolAvailable?.(sessionKey) ?? true)
      const deadNoResult = rec !== undefined && rec.isSettled && deadFailure === null && !rec.hasFinishableEventFrom(continuation.eventIndex + 1, mirrorLive)
      const deadRevivable = deadFailure !== null && isRevivableFailure(deadFailure.code)
      if (rec !== undefined && !deadNoResult && !deadRevivable && !(deadFailure !== null && this.claimFailover(sessionKey, deadFailure.code))) {
        lease?.resume()
        yield* driveSpanImpl(this.deps, rec, continuation.eventIndex + 1, policy.mirrorTools && hasToolSupport, isCodeMode, goalContext, bridgeTools, options.signal, undefined, false, sessionKey)
        return
      }
      if (rec !== undefined) {
        this.deps.runs.forget(continuation.runId)
        this.warnOnce(
          'dead-continuation:' + continuation.runId,
          deadNoResult
            ? 'agy run ' + continuation.runId + ' settled without a consumable result — retrying this step instead of replaying it'
            : 'agy run ' + continuation.runId + ' settled in ' + (deadFailure?.code ?? '') + ' — retrying this step instead of replaying it'
              + (deadRevivable ? ' with a fresh process' : (deadFailure?.code === Err.NETWORK && this.sharesSingleEgress() ? ' on the same account (shared egress)' : ' on another account')),
        )
      } else {
        this.warnOnce(
          'stale-continuation:' + continuation.runId,
          'agy run ' + continuation.runId + ' is no longer available in memory (server restarted?) — falling back to fresh turn prompt assembly',
        )
      }
    }
    // Session ownership: steer preemption + duplicate debounce AFTER prompt assembly.
    const forcedPlan = !isAux && sessionKey !== '' && (this.deps.consumeForcedPlanMode?.(sessionKey) ?? false)
    const agyPermissionMode = effectivePermissionMode(permissionMode, Boolean(bridgeTools.planExit) || forcedPlan, isAux)
```

</details>

**依据 3 · 源码核查**：[cordis.patch.yml:7-15](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/cordis.patch.yml#L7-L15)

根挂载配置的默认模式及工作区字段。

```text
      config:
        enabled: !!js "process.env.DSH_AGY_ENABLED ?? 'true'"
        agyBin: !!js "process.env.DSH_AGY_BIN ?? ''"
        # permissionMode: skip | plan | accept-edits  (skip passes
        # --dangerously-skip-permissions; see README security notes)
        permissionMode: !!js "process.env.DSH_AGY_MODE ?? 'skip'"
        workspaceRoot: !!js "process.env.DSH_AGY_WORKSPACE_ROOT ?? ''"
        defaultModel: !!js "process.env.DSH_AGY_DEFAULT_MODEL ?? ''"
        defaultEffort: !!js "process.env.DSH_AGY_DEFAULT_EFFORT ?? ''"
```

**依据 4 · 源码核查**：[src/provider/call-context.ts:119-130](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/provider/call-context.ts#L119-L130)

辅助与常规路径选择模式存在分支。

<details>
<summary>查看原文（12行）</summary>

```text
  const isAux = isCompaction || isTitle || isReview || isTranslate || isImage

  // Image may override the configured mode for one call (headless `skip`).
  // Everything else keeps the historical rules: aux runs are read-only plan
  // mode; titles keep the configured mode.
  const imageMode = isImage ? options.agyPermissionMode : undefined
  const permissionMode: PermissionMode =
    imageMode === 'skip' || imageMode === 'auto' || imageMode === 'plan' || imageMode === 'accept-edits'
      ? imageMode
      : isAux && !isTitle && !isImage
        ? 'plan'
        : cfg.permissionMode
```

</details>

#### 缺口

- 实际 CLI 行为和异常后恢复未执行
  **影响**：不能从内存游标推导外部副作用幂等
  **进一步探讨**：在隔离环境通过合成任务分别核对正常收尾及取消状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 切换账号后模型与订阅等级分别何时可信？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

新版在账号自己的非空已发现目录存在时优先使用该目录。没有条件时选择器仍可退到已发现全局目录或备用表，切换回执只确认账号指针，后台探测尚未完成。额度卡片的家族可见性单独有规则：当前账号非空目录优先于陈旧配额，没目录时仍参考缓存与冷却；即使没有其他模型家族，只要当前有模型分项也保留展开。订阅等级另有内存复核窗口。配额刷新在没有人工覆盖且具备探测能力时，可主动对先前 ACP 确认为已到期的账号复核；返回有效等级才登记验证。窗口是复核资格，进程重启、满足刷新条件以及网络均影响实际时间，不能当成 24 小时 SLA。显示出来的目录、账户档位和服务接受实际运行也应分别验收。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/models.ts:207-236](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/models.ts#L207-L236)

已有账号目录优先，缺失时回全局或备用。

<details>
<summary>查看原文（30行）</summary>

```text
  getModelsForAccount(acc: ManagedAccount, pool?: AccountPoolManager | null): readonly CatalogEntry[] {
    const accountCat = this.accountCatalogs.get(acc.id)
    if (accountCat && accountCat.source === 'discovered' && accountCat.models.length > 0) {
      return accountCat.models
    }

    const hasArgon = accountHasArgon(acc, pool, this.current)
    if (this.current.source === 'discovered' && this.current.models.length > 0) {
      const filtered = this.current.models.filter((m) => !(isArgonModel(m.id) && !hasArgon))
      if (hasArgon && !filtered.some((m) => isArgonModel(m.id))) {
        const argonCandidates = [
          ...[...this.accountCatalogs.values()]
            .filter((c) => c.source === 'discovered')
            .flatMap((c) => c.models),
          ...buildFallbackCatalog(this.fallbackDefs),
        ].filter((m) => isArgonModel(m.id))
        const seen = new Set(filtered.map((m) => m.id))
        const extra: CatalogEntry[] = []
        for (const m of argonCandidates) {
          if (!seen.has(m.id)) {
            seen.add(m.id)
            extra.push(m)
          }
        }
        if (extra.length > 0) return [...extra, ...filtered]
      }
      return filtered
    }

    return buildFallbackCatalog(this.fallbackDefs).filter((m) => !(isArgonModel(m.id) && !hasArgon))
```

</details>

**依据 2 · 源码核查**：[src/transport/http/routes/pool.ts:455-469](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/transport/http/routes/pool.ts#L455-L469)

指针切换与目录刷新拆开。

<details>
<summary>查看原文（15行）</summary>

```text
        const targetFamily = family ?? 'google'
        const prev = pool.getActiveAccountId(targetFamily)
        const ok = id !== '' && pool.setActiveAccount(id, targetFamily)
        if (ok) {
          const alreadyNotified = typeof pool.onAccountSwitch === 'function' && id !== prev
          if (!alreadyNotified) {
            notifyPicker()
            if (typeof catalog.forceRefreshAndNotify === 'function') {
              void catalog.forceRefreshAndNotify(id).catch(() => undefined)
            } else if (typeof catalog.forceRefresh === 'function') {
              void catalog.forceRefresh(id).catch(() => undefined)
            }
          }
        }
        sendJson(res as RawRes, ok ? 200 : 400, { ok, pool: pool.getPoolData() })
```

</details>

**依据 3 · 源码核查**：[src/common/account-models.ts:239-260](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/common/account-models.ts#L239-L260)

非空账号目录与缺少发现时的两套家族判断。

<details>
<summary>查看原文（22行）</summary>

```text
export function accountHasFamilyAccess(
  acc: ManagedAccount,
  family: 'anthropic' | 'openai',
  catalogModels?: readonly Pick<AccountModelCatalogItem, 'id'>[],
  now = Date.now(),
): boolean {
  if (Array.isArray(catalogModels) && catalogModels.length > 0) {
    return catalogModels.some((m) => modelFamilyOf(m.id) === family)
  }
  if (acc.quotas?.[family] !== undefined) return true
  const cd = acc.cooldowns?.[family]
  if (cd && cd.cooldownUntil > now) return true
  // "No access" needs evidence that this account was ever asked: a quota refresh
  // that stored buckets, a cooldown it once served, or an answer from model
  // discovery. A freshly added account has none of these — the poll has not run
  // yet — and hiding the expand entry there would remove the very control a user
  // opens to look (it comes back on its own once any of them lands).
  const everAsked =
    (acc.quotas !== undefined && Object.keys(acc.quotas).length > 0) ||
    (acc.cooldowns !== undefined && Object.keys(acc.cooldowns).length > 0) ||
    Array.isArray(catalogModels)
  return !everAsked
```

</details>

**依据 4 · 源码核查**：[src/client/sections/AccountsPanel.ts:123-129](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/client/sections/AccountsPanel.ts#L123-L129)

只要存在可显示分项，仍保留展开按钮。

```text
		const displayAlias = accountDisplayAlias(acc, accIndex, t);

		const hasClaude = accountHasFamilyAccess(acc, 'anthropic', accountModels?.[acc.id], now);
		const hasOpenAi = accountHasFamilyAccess(acc, 'openai', accountModels?.[acc.id], now);
		const childModels = buildAccountModelRows(acc, accountModels?.[acc.id]);
		const canExpand = hasClaude || hasOpenAi || childModels.length > 0;
		const renderQuotaBar = (label: string, familyKey: QuotaFamily): unknown => {
```

**依据 5 · 源码核查**：[src/host/plan-tier-reverify.ts:11-36](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/plan-tier-reverify.ts#L11-L36)

内存时钟记录每个账号验证窗口。

<details>
<summary>查看原文（26行）</summary>

```text
/** How long an ACP-verified tier is trusted before the next background re-check. */
export const ACP_TIER_REVERIFY_MS = 24 * 60 * 60_000

export interface PlanTierReverify {
  /** True when `accountId` has never been verified, or its window has elapsed. */
  (accountId: string): boolean
  /** Record that `accountId` was just verified by `agy acp`. */
  markVerified(accountId: string): void
  /** Drop an account's state (it was removed from the pool). */
  forget(accountId: string): void
}

/** In-memory, per-account windows over an injectable clock. */
export function createPlanTierReverify(now: () => number = Date.now, windowMs = ACP_TIER_REVERIFY_MS): PlanTierReverify {
  const verifiedAt = new Map<string, number>()
  const isDue = (accountId: string): boolean => {
    const at = verifiedAt.get(accountId)
    return at === undefined || now() - at >= windowMs
  }
  return Object.assign(isDue, {
    markVerified: (accountId: string) => {
      verifiedAt.set(accountId, now())
    },
    forget: (accountId: string) => {
      verifiedAt.delete(accountId)
    },
```

</details>

**依据 6 · 源码核查**：[src/features/quota/refresh.ts:207-225](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/features/quota/refresh.ts#L207-L225)

区分强制刷新、人工覆盖与 ACP 已验证过期。

<details>
<summary>查看原文（19行）</summary>

```text
      const cliTier = inferAccountPlanTier({
        groups: deps.lastCliUsageGroups?.(),
        quotas: cliFamilies,
      })
      const shouldProbeAcpTier =
        deps.readCliPlanTier !== undefined
        && account.planTierOverride === undefined
        && (force
          || (account.planTierSource !== 'acp' && cliTier === 'pro')
          || (account.planTierSource === 'acp' && deps.planTierReverifyDue?.(account) === true))
      const acpTier = shouldProbeAcpTier
        ? await deps.readCliPlanTier!(account).catch(() => null)
        : null
      if (acpTier !== null && acpTier !== undefined) {
        deps.pool.setAccountPlanTier?.(account.id, acpTier, 'acp')
      } else if (cliTier !== undefined) {
        deps.pool.setAccountPlanTier?.(account.id, cliTier, 'inferred')
      }
      deps.pool.updateAccountQuotas(account.id, cliFamilies, email)
```

</details>

**依据 7 · 源码核查**：[src/host/quota.ts:332-342](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/quota.ts#L332-L342)

有效探测响应才标记复核。

<details>
<summary>查看原文（11行）</summary>

```text
      bin: this.cliDeps.bin?.(),
      agyVersion: this.agyVersion(),
      env: buildAgyEnvWithProxy({ account, proxy: pickProxy(account.proxyUrl, this.globalProxy()) }),
      preemptAutoUpdate: this.cliDeps.preemptAutoUpdate?.() !== false,
      skipUntil: this.acpTierSkipUntil,
      cliSlotHoldsAccount: (a) => this.cliSlotHoldsAccount(a),
      prepareCliToken: (a, sync) => this.prepareCliToken(a, sync),
    }).then((tier) => {
      if (tier !== null) this.planTierReverify.markVerified(account.id)
      return tier
    })
```

</details>

#### 缺口

- 实际账号权益、网络、热更新周期和模型完成情况未知
  **影响**：额度卡片与选择器都不能当作确认可用
  **进一步探讨**：在受控空账号夹具对照变更、探测失败、手工覆盖和无缓存四种结果

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 账号导入、备份及并发槽释放分别说明了什么？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

导入先验证会话凭据并按账号标识匹配。如果已有独立账号目录，写入和备份在对应分支执行；Windows 已存在系统账号的槽位、主凭据快照与本地镜像写入由同一内部 try 包住，异常被吞后仍会清状态、刷新并返回成功。非 Windows 且非测试上下文中，系统账号文件、备份和系统凭据库也走独立的尽力写回分支，异常同样不会阻断后续成功回执。已有独立目录的写入没有这两处内部 catch，异常会进入外层失败返回；新账号另走暂存和提交。因而需结合账号类型和实际回执判断，不能用 HTTP 成功替代实际登录与磁盘一致性。凭据读取可以回退至备份并尝试修复文件，若写回失败仍可能返回备份中的可读内容。使用者需独立核对持久化及敏感副本管理。并发槽自身的 releaseOnce 保护重复释放，交接场景交还给交接对象；这仅约束该次调用过程，不能证明跨进程退出和系统存储都已恢复。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/pool-auth.ts:282-298](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/pool-auth.ts#L282-L298)

独立目录直接写入，Windows 系统槽位、快照与镜像写入在分支内捕获错误。

<details>
<summary>查看原文（17行）</summary>

```text
      if (existing) {
        if (existing.dir && !existing.systemHome) {
          const stagedFile = writeAgyTokenFile(existing.dir, tokens)
          saveCredentialBackup(stagedFile)
        } else if (process.platform === 'win32') {
          try {
            // Same document the on-disk writer produces — crucially WITH an
            // `expiry`, so a missing field cannot be read as "valid forever".
            const docStr = buildAgyCredentialDoc(tokens)
            this.writeSlot(docStr)
            writePrimaryCredential({ raw: docStr, email, savedAt: Date.now() }, this.pool.dir)
            // Explicit user action (refresh-token import): the file-based mirror
            // follows the new primary unconditionally, like the slot write above.
            syncPrimaryDiskToken(docStr, { baseDir: this.pool.dir, respectExternalSignIn: false, log: this.log })
          } catch {
            // best effort
          }
```

</details>

**依据 2 · 源码核查**：[src/host/pool-auth.ts:299-308](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/pool-auth.ts#L299-L308)

非 Windows 常规运行有独立的系统账号写回分支，异常由分支内捕获。

<details>
<summary>查看原文（10行）</summary>

```text
        } else if (process.env.NODE_TEST_CONTEXT === undefined) {
          try {
            const { homedir } = await import('node:os')
            const primaryFile = writeAgyTokenFile(homedir(), tokens)
            saveCredentialBackup(primaryFile)
            this.writeKeyring(readFileSync(primaryFile, 'utf8'), homedir())
          } catch {
            // best effort
          }
        }
```

</details>

**依据 3 · 源码核查**：[src/host/pool-auth.ts:328-345](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/pool-auth.ts#L328-L345)

新目录另走暂存和提交。未被分支吞掉的异常由外层失败返回处理。

<details>
<summary>查看原文（18行）</summary>

```text
      // New account: create staging slot -> write token -> commit
      const staging = this.pool.createStagingSlot()
      writeAgyTokenFile(staging.dir, tokens)
      const targetAcc = this.pool.commitStagingAccount(staging.id, staging.dir, alias, email, proxyUrl)
      const accountFile = join(targetAcc.dir, '.gemini', 'antigravity-cli', 'antigravity-oauth-token')
      saveCredentialBackup(accountFile)
      this.onIsolatedAccountCommitted?.(targetAcc)
      void this.quota.refreshAccountQuota(targetAcc).catch(() => undefined)
      this.log(`imported refresh token as new account ${targetAcc.id}${email ? ` <${email}>` : ''}`)
      this.setStatus({ phase: 'done', alias: targetAcc.alias || email, code: 'account_activated' })
      this.onUpdate?.()
      return { ok: true, account: targetAcc, isNew: true, email }
    } catch (err) {
      this.fail('exchange_failed', err)
      return {
        ok: false,
        error: err instanceof Error ? err.message : String(err),
        code: 'exchange_failed',
```

</details>

**依据 4 · 源码核查**：[src/host/pool-auth.ts:315-325](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/pool-auth.ts#L315-L325)

账号状态更新及返回成功不与系统写回错误绑定。

<details>
<summary>查看原文（11行）</summary>

```text
        // A completed import is an explicit user action: it may lift even a
        // terminal TOS quarantine (the user may have won an appeal).
        this.pool.clearAuthRequired(existing.id, true)
        this.pool.clearCooldown(existing.id, undefined, true)
        this.pool.updateAccountQuotas(existing.id, existing.quotas ?? {}, email)
        void this.quota.refreshAccountQuota(existing).catch(() => undefined)
        this.log(`imported refresh token for existing account ${existing.id}${email ? ` <${email}>` : ''}`)
        this.setStatus({ phase: 'done', alias: existing.alias || email, code: 'account_activated' })
        this.onAccountReauthenticated?.(existing.id)
        this.onUpdate?.()
        return { ok: true, account: existing, isNew: false, email }
```

</details>

**依据 5 · 源码核查**：[src/domain/credentials/backup.ts:81-112](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/domain/credentials/backup.ts#L81-L112)

尝试恢复但最终仍可能只返回已读备份。

<details>
<summary>查看原文（32行）</summary>

```text
  // 2. File does not exist on disk or lacks a valid refresh token: check if valid backup exists
  const backupFile = file + '.bak'
  const backup = readWithRetry(backupFile)
  if (!backup || !hasRefreshToken(backup)) {
    return (current !== null && current.trim()) ? current : null
  }

  // 3. Restore backup
  for (let attempt = 0; attempt < 3; attempt++) {
    try {
      if (current === null) {
        copyFileSync(backupFile, file, constants.COPYFILE_EXCL)
      } else {
        copyFileSync(backupFile, file)
      }
      log('[agy-link] restored missing or corrupted account credential from backup')
      return backup
    } catch (err) {
      const code = (err as NodeJS.ErrnoException).code
      if (code === 'EEXIST' && current === null) {
        // Concurrently created or restored
        const reRead = readWithRetry(file)
        if (reRead && hasRefreshToken(reRead)) return reRead
      }
      if (attempt < 2 && (code === 'EBUSY' || code === 'EPERM' || code === 'EACCES')) {
        sleepMs(50)
        continue
      }
      break
    }
  }
  return backup
```

</details>

**依据 6 · 源码核查**：[src/provider/attempt-slot.ts:16-32](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/provider/attempt-slot.ts#L16-L32)

一次调用局部释放和交接边界。

<details>
<summary>查看原文（17行）</summary>

```text
  let release = concurrencyRelease
  let released = false
  let handoff: SlotHandoff | null = null
  const releaseOnce = (): void => {
    if (released) return
    released = true
    if (handoff !== null) {
      handoff.dispose()
    } else {
      try {
        credentialLease?.release()
      } catch {
        // best-effort
      }
    }
    release?.()
    release = null
```

</details>

#### 缺口

- 操作系统实际写回、失败恢复及退出副作用未核验
  **影响**：凭据变更会影响常用 CLI 会话，操作不能凭回执判定
  **进一步探讨**：在无真实凭据的独立测试目录审查错误状态与清理逻辑

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 新版媒体预览和桌面打开的授权边界有什么变化？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

与上一版只看见宽路径解析不同，当前预览在连接授权检查、媒体类型检查之后还核对规范化的允许根路径。桌面打开另有更窄的本机请求条件、工作区约束以及文件类型限制。路径解析本身虽然仍决定候选文件，能否提供结果还须经过这些检查。实际根集合可包含活跃会话、配置目录和服务进程等来源，历史会话目录还能用于只读预览。因此不能把宿主级范围看成请求会话的独立权限边界。对浏览器远程访问、代理和宿主认证组合，应在合成数据下单独复核；系统打开的成功回执只说明发起，并不保证用户看见窗口。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/media-route.ts:257-267](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/media-route.ts#L257-L267)

媒体处理先请求宿主连接授权决定。

<details>
<summary>查看原文（11行）</summary>

```text
function resolveAuthorizedMediaTarget(
  req: HttpRequestLike,
  res: HttpResponseLike,
  opts: MediaRequestOptions,
): ResolvedMediaTarget | null {
  const rejection = authorizePluginRequest(req, opts.connection);
  if (rejection !== undefined) {
    res.writeHead(rejection, { 'Content-Type': 'text/plain' });
    res.end(rejection === 401 ? 'authentication required' : 'cross-origin media access denied');
    return null;
  }
```

</details>

**依据 2 · 源码核查**：[src/host/media-route.ts:306-325](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/media-route.ts#L306-L325)

预览要求媒体类型及根范围。

<details>
<summary>查看原文（20行）</summary>

```text
    const ext = extname(filePath).toLowerCase();
    const contentType = MIME_MAP[ext] ?? 'application/octet-stream';
    const isMedia =
      contentType.startsWith('image/') ||
      contentType.startsWith('video/') ||
      contentType.startsWith('audio/') ||
      contentType === 'application/pdf' ||
      ext === '.svg';
    if (!isMedia) {
      res.writeHead(403, { 'Content-Type': 'text/plain' });
      res.end('access denied: not an image');
      return null;
    }

    if (!isConfinementAllowed(filePath, roots)) {
      res.writeHead(403, { 'Content-Type': 'text/plain' });
      res.end('access denied: outside allowed workspace roots');
      return null;
    }

```

</details>

**依据 3 · 源码核查**：[src/host/media-route.ts:87-110](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/media-route.ts#L87-L110)

规范化实际目标与根后再做限制判断。

<details>
<summary>查看原文（24行）</summary>

```text
export function isConfinementAllowed(filePath: string, workspaceRoots?: string | readonly string[]): boolean {
  if (SENSITIVE_PATH_RE.test(filePath)) return false;
  if (workspaceRoots === undefined) return true;
  const rawRoots = typeof workspaceRoots === 'string'
    ? (workspaceRoots ? [workspaceRoots] : [])
    : workspaceRoots.filter((r) => typeof r === 'string' && r !== '');
  if (rawRoots.length === 0) return true;
  let realTarget: string;
  try {
    realTarget = realpathSync(filePath);
  } catch {
    realTarget = resolve(filePath);
  }
  if (SENSITIVE_PATH_RE.test(realTarget)) return false;
  for (const r of rawRoots) {
    let realRoot: string;
    try {
      realRoot = realpathSync(r);
    } catch {
      realRoot = resolve(r);
    }
    const cmpTarget = IS_WIN ? realTarget.toLowerCase() : realTarget;
    const cmpRoot = IS_WIN ? realRoot.toLowerCase() : realRoot;
    if (cmpTarget === cmpRoot || cmpTarget.startsWith(cmpRoot.endsWith(sep) ? cmpRoot : cmpRoot + sep)) {
```

</details>

**依据 4 · 源码核查**：[src/transport/http/routes/media.ts:71-91](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/transport/http/routes/media.ts#L71-L91)

预览范围包括当前会话和已持久化会话的路径来源。

<details>
<summary>查看原文（21行）</summary>

```text
  // Collect active session directories
  if (typeof activeCwds === 'function') {
    for (const c of activeCwds()) {
      if (c && !roots.includes(c)) roots.push(c)
    }
  }

  // Read-only media preview also honours workspaces from persisted sessions so
  // historical chat transcripts can still preview videos/images after a restart.
  if (opts.includePersistedCwds !== false && typeof store?.all === 'function') {
    try {
      for (const binding of Object.values(store.all())) {
        const c = binding?.cwd
        if (typeof c === 'string' && c !== '' && !roots.includes(c) && existsSync(c)) roots.push(c)
      }
    } catch {
      // ignore
    }
  }

  const cwd = process.cwd()
```

</details>

**依据 5 · 源码核查**：[src/host/media-open.ts:139-155](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/media-open.ts#L139-L155)

打开操作的本机限制与预览区分。

<details>
<summary>查看原文（17行）</summary>

```text
): void {
  const method = (req.method ?? 'GET').toUpperCase()
  if (method !== 'POST') {
    res.writeHead(405, { 'Content-Type': 'application/json' })
    res.end(JSON.stringify({ error: 'POST only' }))
    return
  }
  const authRejection = opts.connection?.requestRejection({ headers: req.headers ?? {} })
  if (authRejection !== undefined) {
    res.writeHead(authRejection, { 'Content-Type': 'application/json' })
    res.end(JSON.stringify({ ok: false, error: authRejection === 401 ? 'authentication required' : 'cross-origin open denied' }))
    return
  }
  if (isRemoteOpenBlocked(req)) {
    res.writeHead(403, { 'Content-Type': 'application/json' })
    res.end(JSON.stringify({ ok: false, error: 'cross-origin or remote open denied: host desktop launch is disabled for remote browsers' }))
    return
```

</details>

**依据 6 · 源码核查**：[src/host/media-open.ts:182-202](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/media-open.ts#L182-L202)

桌面打开额外核对范围和类型，回执只反映系统调用发起。

<details>
<summary>查看原文（21行）</summary>

```text
  if (!deps.isConfinementAllowed(filePath, opts.workspaceRoots)) {
    res.writeHead(403, { 'Content-Type': 'application/json' })
    res.end(JSON.stringify({ ok: false, error: 'access denied: path outside allowed workspace roots' }))
    return
  }

  if (!reveal && DANGEROUS_OPEN_EXTS.has(extname(filePath).toLowerCase())) {
    res.writeHead(403, { 'Content-Type': 'application/json' })
    res.end(JSON.stringify({ ok: false, error: 'access denied: executable file type requires reveal=1' }))
    return
  }

  const result = executeOpenInSystem(filePath, reveal)
  if (!result.ok) {
    res.writeHead(500, { 'Content-Type': 'application/json' })
    res.end(JSON.stringify({ ok: false, error: result.error }))
    return
  }

  res.writeHead(200, { 'Content-Type': 'application/json' })
  res.end(JSON.stringify({ ok: true, path: filePath, revealed: reveal }))
```

</details>

#### 缺口

- 代理、跨会话绑定与宿主真实认证未执行
  **影响**：固定源码可核对边界设计，无法确认真实部署中的隔离
  **进一步探讨**：以无敏感内容的两个测试会话核对各自媒体归属和授权报告

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 哪些用户值得继续观察，何时退回独立 CLI？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

建议观察。已有独立 CLI 的开发者先保留常用流程，使用隔离 DSH profile 只对照纯文本及明确权限模式。首次成本包括兼容宿主、Node、CLI、外部授权及网络。持续要维护账户目录和额度探测、客户端兼容和本机媒体范围，失败要确认是否已有 CLI 结果以及停止后的凭据副本状态。没有费用和延迟实测。一个待验证方向是把目录来源、探测时间与实际运行账号关联，同时明确配置、回退和权限范围。比较两个模拟目录及一个探测失败分支，若误认模型和人工排查未减少，或显示阻塞正常任务，就不采用。任何权限边界或凭据状态无可靠结果，继续使用独立 CLI。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:101-110](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/README.md#L101-L110)

作者列出宿主、Node、CLI 与上游联网依赖。

<details>
<summary>查看原文（10行）</summary>

```text
## 📋 前置要求

| 前置项 | 说明 / 验证方式 |
| --- | --- |
| **1. 系统网络代理** | **【必须开启】**（开启 TUN 模式或设置 `HTTPS_PROXY`，确保可连接 Google 服务） |
| **2. DeepSeek Harness (DSH)** | 宿主客户端；`dsh --version` 验证 |
| **3. Node.js ≥ 24** | DSH 运行环境；`node --version` 验证 |
| **4. Google Antigravity `agy` CLI (≥ 1.5)** | 按 [Google 官方安装文档](https://antigravity.google/docs/cli/install) 安装；`agy --version` 验证 |

> 💡 即使 `agy` 尚未登录，也可以直接安装插件；随后点击顶部 `AGY` 徽标或进入「设置 → 插件 → Antigravity」，点击「➕ 添加 Google 账号」即可直接在浏览器中完成登录。
```

</details>

**依据 2 · 源码核查**：[src/index.ts:161-169](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/index.ts#L161-L169)

账号目录有持续刷新及生命周期清理。

```text
  // Catalog freshness without probing from listModels(): refreshIfNeeded()
  // honours its TTL, so this costs at most one `agy models` spawn per window
  // and cannot feed back into a listing loop.
  const catalogPollTimer = setInterval(() => {
    const activeId = services.pool.getActiveAccountId('google')
    void catalog.refreshIfNeeded(activeId).catch(() => undefined)
  }, 30 * 60_000)
  catalogPollTimer.unref?.()
  ctx.effect(() => () => clearInterval(catalogPollTimer))
```

**依据 3 · 源码核查**：[src/host/models.ts:207-236](https://github.com/amlyczz/dsh-agy-link/blob/b8962bae920959ede88edb38c890daf66e65ac17/src/host/models.ts#L207-L236)

可据不同目录来源显示未确认状态。

<details>
<summary>查看原文（30行）</summary>

```text
  getModelsForAccount(acc: ManagedAccount, pool?: AccountPoolManager | null): readonly CatalogEntry[] {
    const accountCat = this.accountCatalogs.get(acc.id)
    if (accountCat && accountCat.source === 'discovered' && accountCat.models.length > 0) {
      return accountCat.models
    }

    const hasArgon = accountHasArgon(acc, pool, this.current)
    if (this.current.source === 'discovered' && this.current.models.length > 0) {
      const filtered = this.current.models.filter((m) => !(isArgonModel(m.id) && !hasArgon))
      if (hasArgon && !filtered.some((m) => isArgonModel(m.id))) {
        const argonCandidates = [
          ...[...this.accountCatalogs.values()]
            .filter((c) => c.source === 'discovered')
            .flatMap((c) => c.models),
          ...buildFallbackCatalog(this.fallbackDefs),
        ].filter((m) => isArgonModel(m.id))
        const seen = new Set(filtered.map((m) => m.id))
        const extra: CatalogEntry[] = []
        for (const m of argonCandidates) {
          if (!seen.has(m.id)) {
            seen.add(m.id)
            extra.push(m)
          }
        }
        if (extra.length > 0) return [...extra, ...filtered]
      }
      return filtered
    }

    return buildFallbackCatalog(this.fallbackDefs).filter((m) => !(isArgonModel(m.id) && !hasArgon))
```

</details>

#### 缺口

- 运行延迟、服务费用、账户条款适用性及用户反馈未知
  **影响**：源码适配不能证明经济收益或常用配置可安全迁移
  **进一步探讨**：同一环境用合成任务分别核对独立 CLI 与宿主结果并记录退出成本

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

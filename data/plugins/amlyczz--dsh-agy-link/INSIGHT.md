# DSH AGY Link

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[50aee3e](https://github.com/amlyczz/dsh-agy-link/tree/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c)

<!-- BEGIN META -->
[![GitHub ★ 317](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=317&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/amlyczz/dsh-agy-link) [![npm 30d 49,506](https://img.shields.io/static/v1?label=npm+30d&message=49%2C506&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agy-link) [![最新发布 2026-12-10](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-10&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-agy-link)
<!-- END META -->

> **功能**：将已有 AGY CLI 接入 DSH 模型入口，管理会话交接和模型配额显示。

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 给出池内会话交接和同窗额度保护。

> **主要限制**：[Q02](#research-q02) 的配额更新与返回不同，[Q03](#research-q03) 的持久失败与 [Q04](#research-q04) 的媒体范围独立。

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
  - [Q01 · 新版会话恢复怎样缩小重复执行风险？](#detail-section-11)
  - [Q02 · 配额、订阅和单次用量为什么需要分别验收？](#detail-section-12)
  - [Q03 · 凭据持久和新的 ACP 交接是否采用同一事务？](#detail-section-13)
  - [Q04 · 媒体预览与 Plan Mode 是否覆盖同一权限边界？](#detail-section-14)
  - [Q05 · 用什么对照判断是否继续使用？](#detail-section-15)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：已有独立 AGY 环境并希望从 DSH 继续外部会话。

在独立 CLI 继续任务，人工核对配额、授权和进程。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

**能力**

#### 可用能力

| 能力 | 用途 | 边界 |
| --- | --- | --- |
| 模型适配 | 连接已授权 CLI | 依赖外部服务 |
| 同窗额度 | 缓解缓存上浮 | 部分返回仍需核对 |

**流程与依赖**

#### 启动与依赖

| 依赖 | 用途 | 缺失时 |
| --- | --- | --- |
| DSH 与已授权 CLI | 工作区调用与恢复 | 无法建立真实会话 |
| 权限模式 | 限制对应请求 | 默认权限需核对 |

#### 启动步骤

| 步骤 | 动作 | 验收 |
| --- | --- | --- |
| 对照 | 用隔离纯文本与固定样本 | 会话结果可比较 |
| 退出 | 核对工具、账号及副本 | 能回独立 CLI |

**效果与成本**

#### 成本

| 阶段 | 资源 | 人工与未知 |
| --- | --- | --- |
| 初次 | 宿主与外部 CLI | 配置时间未知 |
| 持续 | 上游用量及兼容维护 | 额度、延迟和实付未知 |

#### 效果

| 结果 | 证据 | 未知 |
| --- | --- | --- |
| 会话交接 | 旧 owner 释放确认 | 跨池恢复未知 |
| 额度保护 | 同窗不增 | 实际返回与账务未知 |

> **思考**：[Q02](#research-q02) 的配额更新与返回不同，[Q03](#research-q03) 的持久失败与 [Q04](#research-q04) 的媒体范围独立。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 与 [Q02](#research-q02) 给出池内会话交接和同窗额度保护。

[Q01](#research-q01) 按确认关闭控制交接，[Q02](#research-q02) 把同窗保护应用到池。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的配额更新与返回不同，[Q03](#research-q03) 的持久失败与 [Q04](#research-q04) 的媒体范围独立。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q05](#research-q05) 继续观察并保留独立 CLI。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

0.6.153 已核对池内交接、只读失败和缓存额度，历史权限与存储限制继续适用。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、src/features/acp/session-handoff.ts、src/host/service-helpers.ts、src/features/acp/session-ops.ts、src/domain/quota/parse.ts、src/features/quota/refresh.ts、CHANGELOG.md、src/host/recording-helpers.ts、src/host/pool-auth.ts、src/domain/credentials/backup.ts、src/host/media-route.ts、src/host/media-open.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：与最后成功源码 b8962bae920959ede88edb38c890daf66e65ac17 对照。未执行目标代码、提取凭据、登录、调用外部模型或运行真实恢复。
- 下一步：用独立合成 profile 检查会话交接、只读模式和配额返回。

**分析版本**

- **仓库**：[amlyczz/dsh-agy-link](https://github.com/amlyczz/dsh-agy-link)
- **版本号**：0.6.153（[固定提交 50aee3e](https://github.com/amlyczz/dsh-agy-link/tree/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c)）
- **版本日期**：2026-12-10（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q05](#research-q05) 设想可见的窗口、取样和会话归属说明可减少误读。

用独立合成 profile 检查会话交接、只读模式和配额返回。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 27 | 7701 | — | — | 250243 |
| .mjs | source | 6 | 1004 | 775 | 175 | — |
| .mts | source | 2 | 168 | 131 | 20 | — |
| .ts | source | 478 | 98469 | 79157 | 13565 | — |
| .ts | test | 289 | 78413 | 67644 | 4949 | — |
| .mjs | test | 1 | 450 | 359 | 76 | — |
| .mjs | example | 2 | 128 | 108 | 14 | — |
| .md | test | 1 | 43 | — | — | 649 |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/amlyczz/dsh-agy-link/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 121](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=121&color=737b86&logo=github)](https://github.com/amlyczz/dsh-agy-link/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 123](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=123&color=737b86&logo=github)](https://github.com/amlyczz/dsh-agy-link/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：核查固定版本的 ACP 所有权、额度合并及旧边界。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 新版会话恢复怎样缩小重复执行风险？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

旧稿的外部 CLI 生命周期复用和断线后重新组装仍成立。0.6.151 的交接在同一进程池会话恢复前尝试确认旧会话关闭；隔离的旧进程可被终止并等待退出，不能确认时停止交接。这缩小池内重复持有，无法保证跨池、跨进程或外部工作只执行一次。常规默认配置仍是跳过确认。Plan Mode 的稳定 active 修复及只读设定失败即停止仅作用于对应路径。

#### 证据与依据

**依据 1 · 源码核查**：[src/features/acp/session-handoff.ts:347-400](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/features/acp/session-handoff.ts#L347-L400)

关闭确认、退出和失败停止。

<details>
<summary>查看原文（54行）</summary>

```text
  if (opts.signal?.aborted) throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
  const seen = new Set<P>()
  const holders: P[] = []
  for (const proc of candidates) {
    if (proc === opts.except || seen.has(proc)) continue
    seen.add(proc)
    if (isProcessExited(proc)) continue
    if (typeof proc.hasOpenSession !== 'function' || !proc.hasOpenSession(sessionId)) continue
    holders.push(proc)
  }
  const timeoutMs = opts.closeTimeoutMs ?? DEFAULT_HANDOFF_CLOSE_MS
  const exitTimeoutMs = opts.exitTimeoutMs ?? DEFAULT_HANDOFF_EXIT_MS
  for (const proc of holders) {
    if (opts.signal?.aborted) throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
    const hadOtherSessions = (proc.sessionCount ?? 1) > 1
    opts.log?.(
      `[acp-pool] releasing session ${sessionId} from pid=${proc.pid ?? '?'} before resuming on pid=${opts.except?.pid ?? 'new'}`,
    )
    if (proc.isAlive()) {
      try { proc.cancelSession?.(sessionId) } catch { /* peer may already be closing */ }
    }

    let confirmed = false
    if (typeof proc.closeSessionConfirmed === 'function') {
      confirmed = await proc.closeSessionConfirmed(sessionId, timeoutMs, opts.signal)
    } else if (proc.isAlive() && typeof proc.closeSession === 'function') {
      const outcome = await waitLegacyClose(proc.closeSession(sessionId), timeoutMs, opts.signal)
      if (outcome === 'aborted') throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
      confirmed = outcome === 'closed' || isProcessExited(proc)
    } else {
      confirmed = isProcessExited(proc)
    }

    if (opts.signal?.aborted) throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
    if (confirmed || isProcessExited(proc)) continue

    // Already terminating (`!isAlive()`, e.g. prior killTree still escalating): await actual exit.
    if (!proc.isAlive() && typeof proc.waitForExit === 'function') {
      const exited = await proc.waitForExit(exitTimeoutMs, opts.signal)
      if (opts.signal?.aborted) throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
      if (exited && isProcessExited(proc)) continue
    } else if (!hadOtherSessions && opts.forceTerminate) {
      opts.log?.(
        `[acp-pool] pid=${proc.pid ?? '?'} did not confirm close for ${sessionId} within ${timeoutMs}ms — forcibly terminating isolated peer and awaiting exit`,
      )
      opts.forceTerminate(proc)
      const exited = typeof proc.waitForExit === 'function'
        ? await proc.waitForExit(exitTimeoutMs, opts.signal)
        : isProcessExited(proc)
      if (opts.signal?.aborted) throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
      if (exited && isProcessExited(proc)) continue
    }
    throw new AcpSessionHandoffError(
      `ACP session ownership handoff failed for ${sessionId}: previous pid=${proc.pid ?? '?'} did not confirm close or exit`,
```

</details>

**依据 2 · 源码核查**：[src/host/service-helpers.ts:143-151](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/host/service-helpers.ts#L143-L151)

稳定 active 读取。

```text
    const state = planMode.get(agent)
    if (!state || typeof state !== 'object') return undefined
    // `pending:false` only means no transition is waiting; it does NOT mean
    // plan mode is inactive. Stable plan mode is `{ active:true, pending:false }`
    // and must remain read-only (issue #319).
    if (state.pending === true || state.active === true) return true
    if (typeof state.pending === 'boolean' || typeof state.active === 'boolean') return false
    return undefined
  } catch {
```

**依据 3 · 源码核查**：[src/features/acp/session-ops.ts:156-177](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/features/acp/session-ops.ts#L156-L177)

只读模式应用失败处理。

<details>
<summary>查看原文（22行）</summary>

```text
  if (signal?.aborted) throw new Error('ACP session config aborted')
  const { mode, model, effort } = opts
  let appliedMode = prev?.mode ?? ''
  if (prev?.mode !== mode) {
    if (mode !== 'skip') {
      const ok = await host.request('session/set_mode', { sessionId: sid, modeId: mode }, 15_000, signal)
        .then(() => true)
        .catch(() => false)
      if (signal?.aborted) throw new Error('ACP session config aborted')
      if (!ok && mode === 'plan') {
        // Plan mode is a read-only safety contract. Never continue in an unknown
        // or writable ACP mode when the host could not apply it (issue #319).
        throw new Error('ACP plan mode could not be enabled (session/set_mode failed); refusing to run with write permissions')
      }
      if (ok) appliedMode = mode
    } else if (prev?.mode && prev.mode !== 'skip') {
      const ok = await host.request('session/set_mode', { sessionId: sid, modeId: 'default' }, 15_000, signal)
        .then(() => true)
        .catch(() => false)
      if (signal?.aborted) throw new Error('ACP session config aborted')
      if (ok) appliedMode = 'skip'
    } else {
```

</details>

**依据 4 · 源码核查**：[cordis.patch.yml:7-15](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/cordis.patch.yml#L7-L15)

普通配置默认权限。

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

#### 缺口

- 未模拟池变化、进程重启与真实工具
  **影响**：不能保证外部动作只执行一次
  **进一步探讨**：仅以本地对照跟踪会话交接。

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 配额、订阅和单次用量为什么需要分别验收？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

保留上次账号目录优先和切换后后台更新的限制。0.6.153 的 CLI 缓存合并检测同一周或短时重置边界，若新比例比原比例高则保留原值；没有可配对的旧值或窗口重置后接受候选。实际在更新账户池时使用修正，函数仍原样返回 CLI families，不能仅据此保证所有面板和调用者都拿修正值。作者说明另外区分 Plus 和 Pro Trial，单次真实采样缺失时不把会话累计信封当作单次用量。

#### 证据与依据

**依据 1 · 源码核查**：[src/domain/quota/parse.ts:328-360](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/domain/quota/parse.ts#L328-L360)

比较窗口与剩余额度。

<details>
<summary>查看原文（33行）</summary>

```text
export function keepDrainedWindows(
  prev: Partial<Record<ModelFamily, FamilyQuotaInfo>> | undefined,
  incoming: Partial<Record<ModelFamily, FamilyQuotaInfo>>,
): Partial<Record<ModelFamily, FamilyQuotaInfo>> {
  const out: Partial<Record<ModelFamily, FamilyQuotaInfo>> = {}
  for (const [family, next] of Object.entries(incoming) as [ModelFamily, FamilyQuotaInfo | undefined][]) {
    if (!next) {
      out[family] = next
      continue
    }
    const before = prev?.[family]
    if (!before) {
      out[family] = next
      continue
    }
    const merged = { ...next }
    if (
      sameQuotaWindow(before.weeklyResetTime, merged.weeklyResetTime) &&
      typeof before.weeklyFraction === 'number' &&
      (merged.weeklyFraction ?? 1) > before.weeklyFraction
    ) {
      merged.weeklyFraction = before.weeklyFraction
    }
    if (
      sameQuotaWindow(before.resetTime, merged.resetTime) &&
      typeof before.remainingFraction === 'number' &&
      (merged.remainingFraction ?? 1) > before.remainingFraction
    ) {
      merged.remainingFraction = before.remainingFraction
    }
    out[family] = merged
  }
  return out
```

</details>

**依据 2 · 源码核查**：[src/features/quota/refresh.ts:347-360](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/features/quota/refresh.ts#L347-L360)

合并后的存储与原始返回。

<details>
<summary>查看原文（14行）</summary>

```text
          deps.setPlanTierDowngradeHandled?.(account, acpTier !== 'free' && acpTier !== 'plus')
        }
      } else {
        if (shouldProbeAcpTier) deps.notePlanTierProbeFailed?.(account)
        if (cliTier !== undefined) {
          deps.pool.setAccountPlanTier?.(account.id, cliTier, 'inferred', {
            allowDowngrade: account.planTierSource !== 'acp' && (cliGroups?.length ?? 0) > 0,
          })
        }
      }
      // A cached CLI print (its background quota refresh can be cancelled at
      // exit) must not raise a window that can only drain.
      deps.pool.updateAccountQuotas(account.id, keepDrainedWindows(account.quotas, cliFamilies), email)
      return cliFamilies
```

</details>

**依据 3 · 作者声明**：[CHANGELOG.md:13-23](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/CHANGELOG.md#L13-L23)

订阅等级调整。

<details>
<summary>查看原文（11行）</summary>

```text
## 0.6.152 (2026-12-09)

### English

- **Fix(quota, plan): distinguish Google AI Plus / Pro Trial and prevent stale third-party quota from resurrecting downgraded accounts (PR #309, thanks @Ronnoc).** ACP tier metadata now maps `g1-plus-tier` to `plus` and `g1-pro-tier` with `Trial` to `pro-trial`; ACP-verified Plus/Pro Trial resist conservative quota re-inference. Authoritative CLI/REST cleanup removes stale `anthropic` rows only when the snapshot is complete and explicitly omits Claude, while legacy top-level buckets, empty groups, partial CLI output, and unrecognized taxonomies preserve last-known-good data. Explicit group member lists take precedence over generic `3p` bucket names. ACP tier probes are negative-cached only after a real failed attempt, and an explicit downgrade-handled edge prevents repeated ACP resume/close churn on weekly-only accounts.
- **Fix(client): preserve the full HTTPS verification URL in the account badge.** The URL extractor stopped at dots in hostnames/query strings and could truncate the actionable verification link. It now keeps the full URL and strips only trailing sentence punctuation.

### 中文

- **修复(quota / plan)：区分 Google AI Plus 与 Pro Trial，防止陈旧第三方配额把已降级账号重新判为付费（PR #309，感谢 @Ronnoc）。** ACP tier 元数据现在把 `g1-plus-tier` 映射为 `plus`，把带 `Trial` 的 `g1-pro-tier` 映射为 `pro-trial`；ACP 已验证的 Plus/Pro Trial 不再被保守配额推断覆盖。权威 CLI/REST 只有在快照完整且明确不含 Claude 时才清理陈旧 `anthropic` 行；旧版顶层 buckets、空分组、CLI 部分输出和未识别分类都保留 last-known-good。显式分组成员列表优先于通用 `3p` bucket 名称。ACP tier 探针只在真实失败后退避，显式降级边沿状态避免周配额账号反复 ACP resume/close。
- **修复(client)：账号徽章保留完整 HTTPS 验证 URL。** URL 提取器过去会在主机名/查询串中的点处截断，导致可操作的验证链接不完整；现在保留完整 URL，只移除句尾标点。
```

</details>

**依据 4 · 源码核查**：[src/host/recording-helpers.ts:31-53](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/host/recording-helpers.ts#L31-L53)

单次用量选择。

<details>
<summary>查看原文（23行）</summary>

```text
export function selectSpanUsage(
  pending: RawUsage | null,
  _resultRaw: RawUsage | undefined,
): RawUsage | null {
  // The result envelope is CUMULATIVE across the whole agy conversation, not
  // the current context occupancy. Without a per-call breakdown, emitting it
  // inflates DSH's pressure meter by tens of times (issue #320), so omit usage.
  return pending !== null && hasUsageBreakdown(pending) ? pending : null
}

/**
 * True when a usage sample carries a token breakdown rather than a bare input
 * count. Only such samples may stand in for the result envelope's usage; see
 * `RunRecording.finalUsage` and issue #158.
 */
export function hasUsageBreakdown(raw: RawUsage): boolean {
  const positive = (v: number | undefined): boolean => typeof v === 'number' && Number.isFinite(v) && v > 0
  return positive(raw.output_tokens) || positive(raw.cache_read_tokens) ||
    positive(raw.cache_write_tokens) || positive(raw.thinking_tokens) ||
    positive(raw.total_tokens)
}

export interface EmittedUsageBuckets {
```

</details>

#### 缺口

- 未对照两类 quota 来源和真实账号
  **影响**：可见数字和账务仍依上游
  **进一步探讨**：用合成同窗、重置和缺数据样本比对。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 凭据持久和新的 ACP 交接是否采用同一事务？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

上次独立目录、系统槽、备份回读和并发 releaseOnce 的边界不能由本轮修补改变。系统槽同步的内部异常仍需核查实际磁盘和登录；会话交接确认关闭是运行期所有权处理，不会把凭据写入变成原子事务。新的用量缺失保护也不能替代对账号真实可用、存储范围和用户授权的核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/pool-auth.ts:282-325](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/host/pool-auth.ts#L282-L325)

不同路径的写回及回执。

<details>
<summary>查看原文（44行）</summary>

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
        } else if (process.env.NODE_TEST_CONTEXT === undefined) {
          try {
            const { homedir } = await import('node:os')
            const primaryFile = writeAgyTokenFile(homedir(), tokens)
            saveCredentialBackup(primaryFile)
            if (!macFileAuthOnly()) {
              this.writeKeyring(readFileSync(primaryFile, 'utf8'), homedir())
            }
          } catch {
            // best effort
          }
        }
        if (alias?.trim()) {
          this.pool.setAccountAlias(existing.id, alias.trim())
        }
        if (proxyUrl?.trim()) {
          this.pool.setAccountProxy(existing.id, proxyUrl.trim())
        }
        // A completed import is an explicit user action: it may lift even a
        // terminal TOS quarantine (the user may have won an appeal).
        this.pool.clearAuthRequired(existing.id, true)
        this.pool.clearCooldown(existing.id, undefined, true)
        this.pool.updateAccountQuotas(existing.id, existing.quotas ?? {}, email)
        void this.quota.refreshAccountQuota(existing, true).catch(() => undefined)
        this.log(`imported refresh token for existing account ${existing.id}${email ? ` <${email}>` : ''}`)
        this.setStatus({ phase: 'done', alias: existing.alias || email, code: 'account_activated' })
        this.onAccountReauthenticated?.(existing.id)
```

</details>

**依据 2 · 源码核查**：[src/domain/credentials/backup.ts:81-112](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/domain/credentials/backup.ts#L81-L112)

备份回读。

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
```

</details>

**依据 3 · 源码核查**：[src/features/acp/session-handoff.ts:369-400](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/features/acp/session-handoff.ts#L369-L400)

独立的会话交接状态。

<details>
<summary>查看原文（32行）</summary>

```text
    let confirmed = false
    if (typeof proc.closeSessionConfirmed === 'function') {
      confirmed = await proc.closeSessionConfirmed(sessionId, timeoutMs, opts.signal)
    } else if (proc.isAlive() && typeof proc.closeSession === 'function') {
      const outcome = await waitLegacyClose(proc.closeSession(sessionId), timeoutMs, opts.signal)
      if (outcome === 'aborted') throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
      confirmed = outcome === 'closed' || isProcessExited(proc)
    } else {
      confirmed = isProcessExited(proc)
    }

    if (opts.signal?.aborted) throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
    if (confirmed || isProcessExited(proc)) continue

    // Already terminating (`!isAlive()`, e.g. prior killTree still escalating): await actual exit.
    if (!proc.isAlive() && typeof proc.waitForExit === 'function') {
      const exited = await proc.waitForExit(exitTimeoutMs, opts.signal)
      if (opts.signal?.aborted) throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
      if (exited && isProcessExited(proc)) continue
    } else if (!hadOtherSessions && opts.forceTerminate) {
      opts.log?.(
        `[acp-pool] pid=${proc.pid ?? '?'} did not confirm close for ${sessionId} within ${timeoutMs}ms — forcibly terminating isolated peer and awaiting exit`,
      )
      opts.forceTerminate(proc)
      const exited = typeof proc.waitForExit === 'function'
        ? await proc.waitForExit(exitTimeoutMs, opts.signal)
        : isProcessExited(proc)
      if (opts.signal?.aborted) throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
      if (exited && isProcessExited(proc)) continue
    }
    throw new AcpSessionHandoffError(
      `ACP session ownership handoff failed for ${sessionId}: previous pid=${proc.pid ?? '?'} did not confirm close or exit`,
```

</details>

#### 缺口

- 未运行存储故障、登录和备份恢复
  **影响**：不能把成功回执视为已完整持久
  **进一步探讨**：用合成目录与只读样本观察失败落盘。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 媒体预览与 Plan Mode 是否覆盖同一权限边界？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

上次的宿主认证、允许根和桌面打开窄门仍需分别验收。新增只读模式失败即停止发生在 ACP 调度；媒体预览与本机打开仍走宿主路由，不能推断两者获得统一逐会话隔离。用受控 profile 比较纯文本、Plan Mode 和媒体所在范围，退出时核插件关闭与副本留存。

#### 证据与依据

**依据 1 · 源码核查**：[src/host/media-route.ts:257-267](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/host/media-route.ts#L257-L267)

宿主预览检查入口。

<details>
<summary>查看原文（11行）</summary>

```text
      }
    }
    for (const ent of entries) {
      if (ent.isDirectory() && !ent.name.startsWith('.') && !SKIP_DIRS.has(ent.name)) {
        const sub = join(dir, ent.name);
        if (targetRel !== '') {
          const direct = join(sub, targetRel);
          if (existsSync(direct)) return direct;
        }
        const found = searchInDirectory(sub, targetRel, baseName, maxDepth, currentDepth + 1);
        if (found) return found;
```

</details>

**依据 2 · 源码核查**：[src/host/media-open.ts:139-155](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/host/media-open.ts#L139-L155)

本机打开范围。

<details>
<summary>查看原文（17行）</summary>

```text
  req: HttpRequestLike,
  res: HttpResponseLike,
  deps: OpenFileDeps,
  opts: { workspaceRoots?: string | readonly string[]; connection?: ConnectionTrustLike } = {},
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
```

</details>

**依据 3 · 源码核查**：[src/features/acp/session-ops.ts:156-177](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/features/acp/session-ops.ts#L156-L177)

ACP 只读失败停止。

<details>
<summary>查看原文（22行）</summary>

```text
  if (signal?.aborted) throw new Error('ACP session config aborted')
  const { mode, model, effort } = opts
  let appliedMode = prev?.mode ?? ''
  if (prev?.mode !== mode) {
    if (mode !== 'skip') {
      const ok = await host.request('session/set_mode', { sessionId: sid, modeId: mode }, 15_000, signal)
        .then(() => true)
        .catch(() => false)
      if (signal?.aborted) throw new Error('ACP session config aborted')
      if (!ok && mode === 'plan') {
        // Plan mode is a read-only safety contract. Never continue in an unknown
        // or writable ACP mode when the host could not apply it (issue #319).
        throw new Error('ACP plan mode could not be enabled (session/set_mode failed); refusing to run with write permissions')
      }
      if (ok) appliedMode = mode
    } else if (prev?.mode && prev.mode !== 'skip') {
      const ok = await host.request('session/set_mode', { sessionId: sid, modeId: 'default' }, 15_000, signal)
        .then(() => true)
        .catch(() => false)
      if (signal?.aborted) throw new Error('ACP session config aborted')
      if (ok) appliedMode = 'skip'
    } else {
```

</details>

#### 缺口

- 未在远程请求或真实媒体文件验证
  **影响**：范围和桌面副作用须独立核实
  **进一步探讨**：使用合成媒体核对被允许的路径。

<a id="research-q05"></a>

<a id="detail-section-15"></a>

### Q05 · 用什么对照判断是否继续使用？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

维持观察。用独立 CLI 作基线，比较 DSH 的纯文本请求、稳定只读模式和同一会话切换；在第一个合成帐户的两次配额观察中控制窗口是否相同。若回执能区分实测窗口、取样缺失和会话 owner，可能减少误认。用重置前后与旧会话未退出三种样本比较误判和用时，不满足即保留独立 CLI。

#### 证据与依据

**依据 1 · 源码核查**：[src/features/quota/refresh.ts:347-360](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/features/quota/refresh.ts#L347-L360)

回执与持久更新的分界。

<details>
<summary>查看原文（14行）</summary>

```text
          deps.setPlanTierDowngradeHandled?.(account, acpTier !== 'free' && acpTier !== 'plus')
        }
      } else {
        if (shouldProbeAcpTier) deps.notePlanTierProbeFailed?.(account)
        if (cliTier !== undefined) {
          deps.pool.setAccountPlanTier?.(account.id, cliTier, 'inferred', {
            allowDowngrade: account.planTierSource !== 'acp' && (cliGroups?.length ?? 0) > 0,
          })
        }
      }
      // A cached CLI print (its background quota refresh can be cancelled at
      // exit) must not raise a window that can only drain.
      deps.pool.updateAccountQuotas(account.id, keepDrainedWindows(account.quotas, cliFamilies), email)
      return cliFamilies
```

</details>

**依据 2 · 源码核查**：[src/features/acp/session-handoff.ts:380-400](https://github.com/amlyczz/dsh-agy-link/blob/50aee3e1efe6fb2ea2343d686ffa17d8e124d66c/src/features/acp/session-handoff.ts#L380-L400)

未确认旧进程的路径。

<details>
<summary>查看原文（21行）</summary>

```text
    if (opts.signal?.aborted) throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
    if (confirmed || isProcessExited(proc)) continue

    // Already terminating (`!isAlive()`, e.g. prior killTree still escalating): await actual exit.
    if (!proc.isAlive() && typeof proc.waitForExit === 'function') {
      const exited = await proc.waitForExit(exitTimeoutMs, opts.signal)
      if (opts.signal?.aborted) throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
      if (exited && isProcessExited(proc)) continue
    } else if (!hadOtherSessions && opts.forceTerminate) {
      opts.log?.(
        `[acp-pool] pid=${proc.pid ?? '?'} did not confirm close for ${sessionId} within ${timeoutMs}ms — forcibly terminating isolated peer and awaiting exit`,
      )
      opts.forceTerminate(proc)
      const exited = typeof proc.waitForExit === 'function'
        ? await proc.waitForExit(exitTimeoutMs, opts.signal)
        : isProcessExited(proc)
      if (opts.signal?.aborted) throw new Error(`ACP session ownership handoff for ${sessionId} aborted`)
      if (exited && isProcessExited(proc)) continue
    }
    throw new AcpSessionHandoffError(
      `ACP session ownership handoff failed for ${sessionId}: previous pid=${proc.pid ?? '?'} did not confirm close or exit`,
```

</details>

#### 缺口

- 无真实账务或延时
  **影响**：不能量化节约
  **进一步探讨**：先比较受控样本及人工排查。

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

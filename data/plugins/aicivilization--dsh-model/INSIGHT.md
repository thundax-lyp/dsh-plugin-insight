# DSH Model

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[22939fd](https://github.com/AIcivilization/dsh-model/tree/22939fd0f8380292fdd5a2bd7575dfacd523eef2)

<!-- BEGIN META -->
[![GitHub ★ 33](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=33&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/AIcivilization/dsh-model) [![npm 30d 11,117](https://img.shields.io/static/v1?label=npm+30d&message=11%2C117&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-model) [![最新发布 2026-11-26](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-26&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-model)
<!-- END META -->

> **功能**：为 DSH 设置提供本机模型聚合守护进程的控制入口。

> **亮点**：在宿主集中检查模型来源和计划，可按已配置组合继续请求，见 [Q01](#research-q01)、[Q02](#research-q02)。

> **主要限制**：进入免费池或本地 token 限制均不足以断言未扣费。流开始后的失败不改源，见 [Q02](#research-q02)、[Q03](#research-q03)。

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
  - [Q01 · 设置页和守护进程分别负责什么？](#detail-section-11)
  - [Q02 · 怎样判断哪些来源可以进入，是否代表不计费？](#detail-section-12)
  - [Q03 · 何时失败接续换模型，何时只返回已有流？](#detail-section-13)
  - [Q04 · 怎样核对全周期并及时退出？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：在多模型来源间管理配额和故障。

逐个在宿主或供应方设置和核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 | 
 | --- | --- | --- | 
 | 设置 | 控制已有服务 | 需要本机进程 | 
 | 模型候选 | 按条件选可用来源 | 独立核价 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 | 
 | --- | --- | --- | --- | 
 | DSH Web 和本机守护进程 | 控制入口 | 访问实际模型状态 | 返回错误或改手工 | 
 | 来源资格与批准 | 运行 | 决定模型目的地 | 不进入组合 | 

#### 启动步骤

 | 步骤 | 执行者与动作 | 成功判据或失败处理 | 
 | --- | --- | --- | 
 | 准备 | 独立设置记录允许的来源 | 护栏和退路就绪 | 
 | 观察 | 核对显示来源和请求去向 | 能和厂商记录对照 | 
 | 停止 | 恢复宿主原设置并确认服务 | 独立进程需另查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 | 
 | --- | --- | --- | --- | 
 | 首次 | 本地服务与配置 | 逐项审来源 | 未知耗时 | 
 | 持续 | 模型、请求和守护进程 | 核对费用与错误 | 用户费用未测 | 
 | 退出 | 预留原配置 | 分别核对 Web 和服务 | 历史账单独立 | 

#### 效果

 | 效果项 | 当前证据支持 | 尚不能确定 | 
 | --- | --- | --- | 
 | 管理 | 控制通过本地服务 | 认证和可靠性 | 
 | 路由 | 正常和失败响应 | 真实计费和最终完整度 |

> **思考**：进入免费池或本地 token 限制均不足以断言未扣费。流开始后的失败不改源，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：在宿主集中检查模型来源和计划，可按已配置组合继续请求，见 [Q01](#research-q01)、[Q02](#research-q02)。

将来源资格、当前可用、串流完整性及费用分开检查。

<a id="detail-section-5"></a>

### 1.4 主要限制

进入免费池或本地 token 限制均不足以断言未扣费。流开始后的失败不改源，见 [Q02](#research-q02)、[Q03](#research-q03)。

<a id="detail-section-6"></a>

### 1.5 使用建议

先观察隔离环境中的来源管理。[Q04](#research-q04) 费用或外发不明即继续手工。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

静态确认设置、守护进程依赖、候选规则和组合故障，未执行。

- 已检查：作者 README、包清单、源码路径 package.json、plugin/cordis.patch.yml、plugin/index.js、src/combo.ts、src/free/pool.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定包 DSH 控制与本机模型边界；只做普通模型管理。
- 下一步：测试环境核对来源认定与实际账单。

**分析版本**

- **仓库**：[AIcivilization/dsh-model](https://github.com/AIcivilization/dsh-model)
- **版本号**：0.38.7（[固定提交 22939fd](https://github.com/AIcivilization/dsh-model/tree/22939fd0f8380292fdd5a2bd7575dfacd523eef2)）
- **版本日期**：2026-11-26（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

比较独立受控模型清单与人工配置的请求、费用和恢复正确性，见 [Q04](#research-q04)。

测试环境核对来源认定与实际账单。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .js | source | 19 | 6625 | 5470 | 806 | — |
| .md | source | 6 | 1838 | — | — | 38406 |
| .mjs | source | 4 | 292 | 234 | 35 | — |
| .ts | source | 102 | 18108 | 13726 | 3193 | — |
| .ts | test | 46 | 4739 | 4251 | 226 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/AIcivilization/dsh-model/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 4](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=4&color=737b86&logo=github)](https://github.com/AIcivilization/dsh-model/issues?q=is%3Aissue+created%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z) [![近30天关闭 3](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=3&color=737b86&logo=github)](https://github.com/AIcivilization/dsh-model/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T04%3A21%3A16.756Z..2026-12-02T04%3A21%3A16.756Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：模型维护者能否查看可用来源和真实路由，同时控制多源发送与计费风险？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 设置页和守护进程分别负责什么？

**研究主题**：场景与需求、贡献与相对优势、依赖、兼容与流程

#### 完整回答

根插件装载后注册受保护的本机控制路由，检查操作类别，配置缺失和无法连到本机服务时分别返回错误。实际模型请求由独立守护服务负责。插件启动还计划后台设置和版本检查；用 Web 看见页面不代表守护服务可用。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:86-98](https://github.com/AIcivilization/dsh-model/blob/22939fd0f8380292fdd5a2bd7575dfacd523eef2/package.json#L86-L98)

根包与 Web。

<details>
<summary>查看原文（13行）</summary>

```text
  "exports": {
    ".": "./plugin/index.js",
    "./client": "./plugin/client.js",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": {
      "patch": "./plugin/cordis.patch.yml"
    },
    "client": {
      "platform": "web"
    }
  },
```

</details>

**依据 2 · 源码核查**：[plugin/cordis.patch.yml:1-4](https://github.com/AIcivilization/dsh-model/blob/22939fd0f8380292fdd5a2bd7575dfacd523eef2/plugin/cordis.patch.yml#L1-L4)

宿主挂载。

```text
# dsh-model 的 dsh 插件：在「设置」里加一个 dsh-model 分区（来源开关、订阅用量、key 状态）
- insert:
    - id: dsh-model
      name: dsh-model
```

**依据 3 · 源码核查**：[plugin/index.js:265-303](https://github.com/AIcivilization/dsh-model/blob/22939fd0f8380292fdd5a2bd7575dfacd523eef2/plugin/index.js#L265-L303)

启动、路由及允许范围。

<details>
<summary>查看原文（39行）</summary>

```text
export function apply(ctx) {
  const token = randomBytes(24).toString('hex')
  // 等 dsh 自己先起来再装
  const autoTimer = setTimeout(() => void autoSetup().catch(() => {}), 3000)
  autoTimer.unref?.()
  // 后台服务比插件旧就升级（§14.31）：加载后先看一次，之后每 10 分钟
  const verTimer = setTimeout(() => void checkDaemonVersion({ force: true }).catch(() => {}), 15_000)
  verTimer.unref?.()
  const verInterval = setInterval(() => void checkDaemonVersion({ force: true }).catch(() => {}), 10 * 60 * 1000)
  verInterval.unref?.()
  ctx.inject(['webServer'], (webCtx) => {
    const ws = webCtx.webServer
    if (!ws || typeof ws.register !== 'function') return
    const disposers = []
    const track = (d) => disposers.push(d)

    track(
      ws.register({
        kind: 'exact',
        path: '/api-dsh-model/call',
        handler: async (req, res) => {
          const bad = check(req, token)
          if (bad) return json(res, bad.code, { error: { code: 'refused', message: bad.error } })
          let call
          try {
            call = JSON.parse((await readBody(req)) || '{}')
          } catch {
            return json(res, 400, { error: { code: 'invalid_json', message: 'invalid JSON' } })
          }
          const method = String(call.method ?? 'GET').toUpperCase()
          const path = String(call.path ?? '')
          if (!ALLOWED.some(([m, re]) => m === method && re.test(path))) {
            return json(res, 403, { error: { code: 'not_allowed', message: `${method} ${path}` } })
          }
          let cfg
          try {
            cfg = await daemonConfig()
          } catch {
            return json(res, 503, { error: { code: 'daemon_not_configured', message: 'dsh-model daemon not configured (run dsh-model setup)' } })
```

</details>

**依据 4 · 源码核查**：[plugin/index.js:312-317](https://github.com/AIcivilization/dsh-model/blob/22939fd0f8380292fdd5a2bd7575dfacd523eef2/plugin/index.js#L312-L317)

失联。

```text
            const text = await r.text()
            res.writeHead(r.status, { 'content-type': 'application/json; charset=utf-8', 'cache-control': 'no-store' })
            res.end(text || '{}')
          } catch {
            return json(res, 503, { error: { code: 'daemon_unreachable', message: 'dsh-model daemon is not running (run dsh-model repair)' } })
          }
```

#### 缺口

- 实际 host 认证及进程未证
  **影响**：应保留独立基线
  **进一步探讨**：核对测试服务和状态

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 怎样判断哪些来源可以进入，是否代表不计费？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

当前 freeProof 检查目录佐证方式、用户确认、签到状态或实时价格，非实时的旧记录可能被拒绝。候选过滤异常来源及暂不允许对象。用户明确添加的模型和本机／自定义来源走另一路径。token 限制只是一种本地准入，不能保证供应方不计费。

#### 证据与依据

**依据 1 · 源码核查**：[src/free/pool.ts:160-193](https://github.com/AIcivilization/dsh-model/blob/22939fd0f8380292fdd5a2bd7575dfacd523eef2/src/free/pool.ts#L160-L193)

证明方式和时效。

<details>
<summary>查看原文（34行）</summary>

```text
/** 多久没重新核实就不算数（§14.37、§14.40）：各家会改价、会停免费档，过期的宁可不用。60 天起提醒 */
export const VERIFY_MAX_DAYS = 90
export const VERIFY_WARN_DAYS = 60

/** 核实于几天前（北京时间） */
export function verifiedDaysAgo(e: Pick<CatalogEntry, 'verifiedAt'>, now = Date.now()): number | null {
  const t = Date.parse(`${e.verifiedAt}T00:00:00+08:00`)
  return Number.isFinite(t) ? Math.max(0, Math.floor((now - t) / 86_400_000)) : null
}

export function stale(e: Pick<CatalogEntry, 'verifiedAt'>, now = Date.now()): boolean {
  const t = Date.parse(`${e.verifiedAt}T00:00:00+08:00`)
  return !Number.isFinite(t) || now - t > VERIFY_MAX_DAYS * 24 * 60 * 60 * 1000
}

export function freeProof(sourceId: string, model: { id: string; priced?: boolean }, entries: CatalogEntry[], cfg: Pick<PoolConfig, 'confirmed' | 'checkedIn'>, now = Date.now()): CatalogEntry | null {
  const mine = entries.filter((e) => e.kind === 'api' && e.source === sourceId && !e.charges)
  for (const e of mine) {
    if (e.models !== undefined && !new RegExp(e.models, 'i').test(model.id)) continue
    if (e.confirm && !(cfg.confirmed ?? []).includes(sourceId)) continue
    // 要每天签到 / 登录领才有的额度：今天没签上就不算（签到失败时宁可不用）
    if (e.needsCheckin && !(cfg.checkedIn ?? []).includes(e.needsCheckin)) continue
    const how = e.pool ?? 'list'
    // 超过 90 天没重新核实就不算（价格会变、免费档会停）；平台接口实时标价的（priced）不靠我们核实，不受限
    if (how !== 'priced' && stale(e, now)) continue
    if (how === 'account' || how === 'pattern') return e
    if (how === 'priced' && model.priced) return e
    if (how === 'list' && (e.freeModels ?? []).some((x) => x.toLowerCase() === model.id.toLowerCase())) return e
  }
  // 目录里没这家：只认平台自己标了价格为 0 的
  if (!entries.some((e) => e.kind === 'api' && e.source === sourceId) && model.priced) {
    return { id: `${sourceId}:priced`, kind: 'api', source: sourceId, cycle: 'forever', name: sourceId, amount: '', charges: false, url: 'https://invalid.local/', verifiedAt: '' }
  }
  return null
```

</details>

**依据 2 · 源码核查**：[src/free/pool.ts:202-237](https://github.com/AIcivilization/dsh-model/blob/22939fd0f8380292fdd5a2bd7575dfacd523eef2/src/free/pool.ts#L202-L237)

候选、异常和本地上限。

<details>
<summary>查看原文（36行）</summary>

```text
export function poolCandidates(sources: PoolSource[], entries: CatalogEntry[], cfg: PoolConfig, state: Pick<PoolState, 'used'> & Partial<Pick<PoolState, 'spent' | 'suspect'>>): Member[] {
  const exclude = new Set(cfg.exclude ?? [])
  const include = new Set(cfg.include ?? [])
  const out: Member[] = []
  for (const src of sources) {
    // 充值余额变少了的来源：等用户确认前一个都不进（余额兜底）
    if (state.spent?.[src.id] || state.suspect?.[src.id] || (cfg.excludeSources ?? []).includes(src.id)) continue
    const mine = entries.filter((e) => e.kind === 'api' && e.source === src.id)
    const opt = cfg.optIn?.[src.id]
    const capped = opt ? (state.used[src.id] ?? 0) >= opt.capTokens * CAP_RATIO : true
    for (const m of src.models) {
      if (NON_CHAT.test(m.id)) continue
      const alias = `${src.id}/${m.id}`
      if (exclude.has(alias)) continue
      const base = { alias, source: src.id, model: m.id, score: strength(m.id), fast: isFast(m.id) }
      if (src.local) {
        out.push({ ...base, cycle: 'local', charges: false })
        continue
      }
      if (src.custom) {
        out.push({ ...base, cycle: src.custom.cycle, ...(src.custom.until ? { until: src.custom.until } : {}), charges: false })
        continue
      }
      // 能证明不花钱的优先；没有再看用户打开了、设了上限的会扣钱的额度
      const freeHit = freeProof(src.id, m, entries, cfg)
      const paidHit = !freeHit && opt && !capped ? mine.find((e) => e.charges && entryMatches(e, m.id, true)) : undefined
      const hit = freeHit ?? paidHit
      if (hit) {
        out.push({ ...base, cycle: hit.cycle, ...(hit.until ? { until: hit.until } : {}), charges: hit.charges, ...(hit.id.endsWith(':priced') ? {} : { entryId: hit.id }) })
        continue
      }
      // 用户点名加进来的（自己选的，不管收不收费）
      if (include.has(alias)) out.push({ ...base, cycle: 'forever', charges: false })
    }
  }
  return out.sort((a, b) => cycleRank(a) - cycleRank(b) || (a.until ?? '').localeCompare(b.until ?? '') || b.score - a.score || a.alias.localeCompare(b.alias))
```

</details>

#### 缺口

- 来源价格和实际账单未知
  **影响**：不能承诺零费
  **进一步探讨**：用授权测试账单核对

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 何时失败接续换模型，何时只返回已有流？

**研究主题**：缺陷与关键质疑

#### 完整回答

组合在未取消时尝试后续候选，连接失败与部分响应错误可继续，意味着同一内容可能被其他来源处理。成功状态加响应体之后立即开始转发，流中失败只结束该响应，不在已发输出上另起一次切换。要检验完整内容及各实际请求。

#### 证据与依据

**依据 1 · 源码核查**：[src/combo.ts:113-147](https://github.com/AIcivilization/dsh-model/blob/22939fd0f8380292fdd5a2bd7575dfacd523eef2/src/combo.ts#L113-L147)

网络、接受之后的流、错误后续。

<details>
<summary>查看原文（35行）</summary>

```text
    } catch (error) {
      if (run.signal.aborted) {
        run.onAbort?.(model)
        return
      }
      last = { status: 502, text: String((error as Error).message ?? error) }
      tried.push(`${model}: ${last.text.slice(0, 120)}`)
      attempts.push({ model, status: last.status, reason: last.text.slice(0, 160) })
      run.onFailure?.(model, last.status, last.text)
      continue
    }
    if (upstream.ok && upstream.body) {
      if (tried.length) log(`combo ${combo.id}: ${model} answered after ${tried.length} failed (${tried.join(' | ')})`)
      res.writeHead(upstream.status, {
        'Content-Type': upstream.headers.get('content-type') ?? 'application/json',
        'Cache-Control': 'no-cache',
        'X-Dsh-Model-Combo-Model': model,
      })
      const firstByteAt = Date.now()
      res.on('close', () => run.onDone?.({ tried: attempts, answered: model, firstByteMs: firstByteAt - started, totalMs: Date.now() - started }))
      const stream = Readable.fromWeb(upstream.body as Parameters<typeof Readable.fromWeb>[0])
      stream.on('error', (error: unknown) => {
        log(`combo ${combo.id}: ${model} stream failed mid-flight: ${String(error)}`)
        if (res.writable) res.end()
      })
      stream.pipe(res)
      return
    }
    const text = await upstream.text().catch(() => '')
    last = { status: upstream.status, text }
    tried.push(`${model}: HTTP ${upstream.status}`)
    attempts.push({ model, status: upstream.status, reason: errorReason(text) })
    run.onFailure?.(model, upstream.status, text, upstream.headers.get('retry-after'))
    if (!shouldFallBack(upstream.status, text)) break
  }
```

</details>

#### 缺口

- 真实错误和账单未执行
  **影响**：外发和内容完整性需验
  **进一步探讨**：以无敏请求核对响应和日志

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样核对全周期并及时退出？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

用独立 profile 与已批准模型来源，比较人工配置与聚合候选的结果。核对真实计费, 检查取消后是否停在预期位置，分别查宿主路由与独立进程。插件退出路径清理版本检查和路由，不从这里推断独立后台已停止。

#### 证据与依据

**依据 1 · 源码核查**：[plugin/index.js:265-275](https://github.com/AIcivilization/dsh-model/blob/22939fd0f8380292fdd5a2bd7575dfacd523eef2/plugin/index.js#L265-L275)

加载后的后台检查。

<details>
<summary>查看原文（11行）</summary>

```text
export function apply(ctx) {
  const token = randomBytes(24).toString('hex')
  // 等 dsh 自己先起来再装
  const autoTimer = setTimeout(() => void autoSetup().catch(() => {}), 3000)
  autoTimer.unref?.()
  // 后台服务比插件旧就升级（§14.31）：加载后先看一次，之后每 10 分钟
  const verTimer = setTimeout(() => void checkDaemonVersion({ force: true }).catch(() => {}), 15_000)
  verTimer.unref?.()
  const verInterval = setInterval(() => void checkDaemonVersion({ force: true }).catch(() => {}), 10 * 60 * 1000)
  verInterval.unref?.()
  ctx.inject(['webServer'], (webCtx) => {
```

</details>

**依据 2 · 源码核查**：[plugin/index.js:416-432](https://github.com/AIcivilization/dsh-model/blob/22939fd0f8380292fdd5a2bd7575dfacd523eef2/plugin/index.js#L416-L432)

宿主清理。

<details>
<summary>查看原文（17行）</summary>

```text
    try {
      webCtx.effect?.(() => () => {
        clearInterval(verInterval)
        clearTimeout(verTimer)
        for (const d of disposers.reverse()) {
          try {
            d?.()
          } catch {
            // 反注册失败不影响卸载
          }
        }
      }, 'dsh-model: routes')
    } catch {
      // 宿主不支持就算了
    }
  })
}
```

</details>

**依据 3 · 源码核查**：[src/free/pool.ts:202-237](https://github.com/AIcivilization/dsh-model/blob/22939fd0f8380292fdd5a2bd7575dfacd523eef2/src/free/pool.ts#L202-L237)

实际候选。

<details>
<summary>查看原文（36行）</summary>

```text
export function poolCandidates(sources: PoolSource[], entries: CatalogEntry[], cfg: PoolConfig, state: Pick<PoolState, 'used'> & Partial<Pick<PoolState, 'spent' | 'suspect'>>): Member[] {
  const exclude = new Set(cfg.exclude ?? [])
  const include = new Set(cfg.include ?? [])
  const out: Member[] = []
  for (const src of sources) {
    // 充值余额变少了的来源：等用户确认前一个都不进（余额兜底）
    if (state.spent?.[src.id] || state.suspect?.[src.id] || (cfg.excludeSources ?? []).includes(src.id)) continue
    const mine = entries.filter((e) => e.kind === 'api' && e.source === src.id)
    const opt = cfg.optIn?.[src.id]
    const capped = opt ? (state.used[src.id] ?? 0) >= opt.capTokens * CAP_RATIO : true
    for (const m of src.models) {
      if (NON_CHAT.test(m.id)) continue
      const alias = `${src.id}/${m.id}`
      if (exclude.has(alias)) continue
      const base = { alias, source: src.id, model: m.id, score: strength(m.id), fast: isFast(m.id) }
      if (src.local) {
        out.push({ ...base, cycle: 'local', charges: false })
        continue
      }
      if (src.custom) {
        out.push({ ...base, cycle: src.custom.cycle, ...(src.custom.until ? { until: src.custom.until } : {}), charges: false })
        continue
      }
      // 能证明不花钱的优先；没有再看用户打开了、设了上限的会扣钱的额度
      const freeHit = freeProof(src.id, m, entries, cfg)
      const paidHit = !freeHit && opt && !capped ? mine.find((e) => e.charges && entryMatches(e, m.id, true)) : undefined
      const hit = freeHit ?? paidHit
      if (hit) {
        out.push({ ...base, cycle: hit.cycle, ...(hit.until ? { until: hit.until } : {}), charges: hit.charges, ...(hit.id.endsWith(':priced') ? {} : { entryId: hit.id }) })
        continue
      }
      // 用户点名加进来的（自己选的，不管收不收费）
      if (include.has(alias)) out.push({ ...base, cycle: 'forever', charges: false })
    }
  }
  return out.sort((a, b) => cycleRank(a) - cycleRank(b) || (a.until ?? '').localeCompare(b.until ?? '') || b.score - a.score || a.alias.localeCompare(b.alias))
```

</details>

#### 缺口

- 实际费用和守护进程退出不明
  **影响**：观察而非直接接入
  **进一步探讨**：记录一条测试请求的两端结果

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

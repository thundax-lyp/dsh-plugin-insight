# DSH Profile Stats

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

源码版本：[d149fca](https://github.com/Lovenndme/dsh-profile-stats/tree/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3)

<!-- BEGIN META -->
[![GitHub ★ 59](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=59&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Lovenndme/dsh-profile-stats) [![npm 30d 5,047](https://img.shields.io/static/v1?label=npm+30d&message=5%2C047&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-profile-stats) [![最新发布 2026-11-17](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-17&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-profile-stats)
<!-- END META -->

> **功能**：把 DSH 本机会话用量汇总到个人主页，按时间、模型、项目和供应商显示 token 与估算花费。

> **亮点**：[Q01](#research-q01) 用同一日期快照聚合不同供应商和项目。[Q03](#research-q03) 跨刷新保留历史折叠数据。

> **主要限制**：[Q02](#research-q02) 日志计数与估算费用各有边界，缺价和旧日志口径需要明辨。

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
  - [Q01 · 个人如何找到用量主要集中在哪些会话？](#detail-section-11)
  - [Q02 · 报告中的 token、内容分类和花费有何证据差异？](#detail-section-12)
  - [Q03 · 缓存、会话删除和更新检查各产生哪些持久状态？](#detail-section-13)
  - [Q04 · 怎样试用才既能看到价值又不会把数值当账单？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：个人需要解释哪些 DSH 项目和供应商占用量较大。

查看单个会话与服务供应商控制台，再手工分项目核对。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 用量归因 | 看项目、日期和供应商 | 宿主日志完整 |
| 费用估算 | 比较开销趋势 | 显式费率，实际仍看账单 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH Web 与 sessionQuery | 是 | 读取和展示记录 | 直接查看会话 |
| 完整用量日志与费率 | 对应统计需要 | 消费估计 | 部分未知或费用缺失 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 选两家供应商和日期 | 对应原日志 |
| 核对 | 对比分组与日志 | 区分真实计数及估算 |
| 退出 | 回原账单 | 明确差异原因 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 日志扫描 | 校对日期和费率 | 用时未测 |
| 持续 | 本机磁盘与浏览器刷新 | 查异常和遗漏 | 负载未测 |
| 恢复 | 需重扫和再核对 | 检查缓存和供应商 | 效果未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 用量归因 | 原日志和分组 | 覆盖完整性 |
| 费用趋势 | 固定表和用户计费配置 | 真实账单一致性 |

> **思考**：[Q02](#research-q02) 日志计数与估算费用各有边界，缺价和旧日志口径需要明辨。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 用同一日期快照聚合不同供应商和项目。[Q03](#research-q03) 跨刷新保留历史折叠数据。

[Q02](#research-q02) 标准四项与历史回填分开；[Q03](#research-q03) 退役折叠可减少历史累计倒退。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 日志计数与估算费用各有边界，缺价和旧日志口径需要明辨。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 对照已知会话和账单，在确认口径后用作趋势定位。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持用量折叠、缓存和个人主页。未验证实际账单、资源和权限。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、index.js、client.js、README.zh.md、test/aggregate.test.mjs 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：固定根插件和代表性聚合、缓存、费用及界面逻辑；未运行。
- 下一步：[Q04](#research-q04) 比较原日志、导出与供应商同日期结果。

**分析版本**

- **仓库**：[Lovenndme/dsh-profile-stats](https://github.com/Lovenndme/dsh-profile-stats)
- **版本号**：2.4.22（[固定提交 d149fca](https://github.com/Lovenndme/dsh-profile-stats/tree/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3)）
- **版本日期**：2026-12-08（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 同日期对照原日志、面板与实际账单，检查能否更快定位异常。

[Q04](#research-q04) 比较原日志、导出与供应商同日期结果。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 9 | 2403 | — | — | 42939 |
| .js | source | 3 | 7944 | 6655 | 866 | — |
| .mjs | test | 11 | 4240 | 3667 | 220 | — |
| .mjs | source | 3 | 289 | 221 | 47 | — |

</details>

**活跃度**

[![Issue 未关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Lovenndme/dsh-profile-stats/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/Lovenndme/dsh-profile-stats/issues?q=is%3Aissue+created%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z) [![近30天关闭 1](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=1&color=737b86&logo=github)](https://github.com/Lovenndme/dsh-profile-stats/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-10T03%3A23%3A35.372Z..2026-12-10T03%3A23%3A35.372Z)



统计日期：2026-12-10。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：使用多个供应商的个人如何用会话日志定位用量，并判断它是否能对账？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 个人如何找到用量主要集中在哪些会话？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

使用多个模型服务的 DSH 用户，可按日期、项目和供应商观察近期用量并再看账号原账单。原流程逐一查看会话及各服务网站，缺少共同的项目维度。合格结果先核对总量和日期口径，再从项目和账户回到原日志。根包进入 Host 和 Web。宿主从 sessionQuery 扫描整理，浏览器个人主页使用共同快照，不依赖远端供应商给每个项目分类数据。读取旧快照时可先显示之前的结果，后台再扫。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:1-13](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/package.json#L1-L13)

固定用途及真实入口。

<details>
<summary>查看原文（13行）</summary>

```text
{
  "name": "dsh-profile-stats",
  "version": "2.4.22",
  "description": "Personal usage profile page for the DeepSeek Harness Web UI: tokens and spend by range, longest task, activity streaks, cache hit rate, a 12-month token-activity heatmap, model distribution, token stats by content, projects and a per-provider breakdown, all folded from the local session logs.",
  "type": "module",
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./client.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json",
    "./locale/*.json": "./locale/*.json",
    "./icon": "./icon.svg"
```

</details>

**依据 2 · 源码核查**：[cordis.patch.yml:1-9](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/cordis.patch.yml#L1-L9)

实际组合 Host/Web。

```text
# dsh-profile-stats bundle patch。
#
# 单包双面：宿主半区（index.js）读会话日志折叠用量，并注册两个只读路由
#   GET  /api/dsh-profile-stats/snapshot
#   POST /api/dsh-profile-stats/refresh
# 浏览器半区（client.js）在左侧图标栏挂「个人主页」入口，主区渲染用量页。
- insert:
    - id: dsh-profile-stats
      name: dsh-profile-stats
```

**依据 3 · 源码核查**：[index.js:2162-2198](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/index.js#L2162-L2198)

快照及刷新请求。

<details>
<summary>查看原文（37行）</summary>

```text
  ctx.effect(() =>
    ctx.webServer.register({
      kind: 'exact',
      path: SNAPSHOT_PATH,
      handler: (req, res) => {
        if (req.method !== 'GET' && req.method !== 'HEAD') {
          sendJson(res, 405, { ok: false, error: 'method-not-allowed' })
          return
        }
        // 先回当前快照（可能略旧），再在后台补扫，页面永远不用等一次全量扫描。
        kick('view')
        const body = JSON.stringify(snapshotBody())
        const tag = snapshotTag(body)
        // no-cache（不是 no-store）：浏览器留一份，下次带 If-None-Match 来问，没变就回 304
        res.setHeader('etag', tag)
        res.setHeader('cache-control', 'no-cache')
        if (req.headers && req.headers['if-none-match'] === tag) {
          res.statusCode = 304
          res.end()
          return
        }
        res.statusCode = 200
        res.setHeader('content-type', 'application/json; charset=utf-8')
        res.setHeader('content-length', Buffer.byteLength(body))
        res.end(body)
      },
    }),
  )

  ctx.effect(() =>
    ctx.webServer.register({
      kind: 'exact',
      path: REFRESH_PATH,
      handler: (req, res) => {
        if (!acceptPost(req, res, false)) return
        kick('forced')
        sendJson(res, 200, { ok: true, accepted: true, scanning: state.scanning })
```

</details>

**依据 4 · 源码核查**：[client.js:4824-4848](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/client.js#L4824-L4848)

真实导航和主页。

<details>
<summary>查看原文（25行）</summary>

```text
      }

      slots.inject('sidebar.panellist', () =>
        slots.register(
          {
            name: 'sidebar.panellist',
            id: PANEL_ID,
            order: 20,
            label: () => t('panel.title'),
          },
          ProfileIcon,
        ),
      )

      slots.inject('main', () =>
        slots.register(
          {
            name: 'main',
            key: PANEL_ID,
          },
          ProfilePage,
        ),
      )
    }

```

</details>

**依据 5 · 作者声明**：[README.zh.md:27-51](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/README.zh.md#L27-L51)

作者说明聚合场景与导出。

<details>
<summary>查看原文（25行）</summary>

````text
各家中转站、官方直连各走了多少？Token 主要花在了系统提示、工具调用还是模型思考上？折合下来花了多少钱？

dsh-profile-stats 在左侧图标栏加一个「个人主页」，把本机所有会话日志汇总到一页里回答这些问题。

- **装上就能用**：不用填 API Key、不用任何配置。第一次打开扫描一遍本机会话日志，之后每 5 分钟在后台静默补扫。
- **数字有出处**：用量照搬日志里供应商报的数，各区块的合计都由同一份日明细求和，彼此对得上。
- **数据不出本机**：只通过 DSH 的 `ctx.sessionQuery` 读本机日志；唯一的外发请求是查本包在 npm 上的最新版本号。
- **零依赖**：没有运行时依赖，也不依赖其他插件。

## 安装

在 DSH 里打开 **插件 → 添加插件**，粘贴包名：

```text
dsh-profile-stats
```

装好后左侧图标栏会多一个人像图标。第一次打开会显示扫描进度，会话日志多时需要等一会儿；扫描结果会缓存下来，之后打开只补读还在进行或新出现的会话。

## 页面一览

### 页头：时间范围、导出、刷新

- **时间范围**：本日、本周（周一到今天）、本月（1 号到今天）、累计（默认）、自定义日期。它决定用量和花费两个数字、Token 统计、项目和供应商分类显示哪段时间；热力图仍显示全年，但会把范围内的格子描出来。模型分布有自己的开关，不跟它走。
- **导出**：把所选范围导出为 CSV（每天一行：输入、输出、缓存读、缓存写，再按供应商各一列）或 JSON（完整快照）。
````

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 报告中的 token、内容分类和花费有何证据差异？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

读取事件中四类用量，逐步分解未缓存输入、缓存读写及输出；只有总量时替代为未缓存输入。这使旧日志也可计数，但当时的计价分解不确定。Fork 继承事件单独汇总，原件可用时避免重复算，没有原件时借副本恢复部分历史。按内容长度分摊的上下文统计提供相对分布，无法用来对账每类真实 token。花费根据小时、模型及供应商设置估算。缺价或未配费率标记为未知，固定价格表、倍率、包月与账户优惠都可能和实收有差异。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:560-594](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/index.js#L560-L594)

四项用量和仅总量的回填。

<details>
<summary>查看原文（35行）</summary>

```text
function usageParts(usage) {
  const source = usage || {}
  const count = (value) => Math.max(0, toNumber(value))
  return {
    inputTokens: count(source.inputTokens),
    cacheReadTokens: count(source.cacheReadTokens),
    cacheWriteTokens: count(source.cacheWriteTokens),
    outputTokens: count(source.outputTokens),
  }
}

function partsSum(parts) {
  return parts.inputTokens + parts.cacheReadTokens + parts.cacheWriteTokens + parts.outputTokens
}

/**
 * 一步记账用的四项。四项都没有、只给了 totalTokens 时，把总量记作未缓存输入：
 * 否则总量里有它、各项明细与 slots 里没有，费用按 0 算还不提示未定价。
 */
function stepParts(usage) {
  const parts = usageParts(usage)
  if (partsSum(parts) === 0) parts.inputTokens = Math.max(0, toNumber(usage && usage.totalTokens))
  return parts
}

/**
 * 一次模型调用的 token 数 = 未缓存输入 + 缓存读 + 缓存写 + 输出。
 * 不再以 totalTokens 为准：2026-08 ~ 09 的旧版 DSH 日志里有的步骤没写它，旧实现退回「输入 + 输出」，
 * 把缓存整块漏掉了。四项都没有时才用 totalTokens（见 stepParts）。
 */
function stepTokens(usage) {
  return partsSum(stepParts(usage))
}

/** 上游给了 totalTokens 却和四项之和对不上。只计数（进快照 totals，供导出核对），不拿它修正任何数字。 */
```

</details>

**依据 2 · 源码核查**：[index.js:1169-1208](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/index.js#L1169-L1208)

继承事件统计和时间口径。

<details>
<summary>查看原文（40行）</summary>

```text
    const seq = toNumber(event.seq)
    if (seq < inherited) {
      // 继承前缀：只累加用量，不进本体的任务用时/首末时间。
      const turn = event.data && event.data.turn
      if (event.type === 'turn/start' && turn !== undefined && toNumber(event.time) > 0) inheritedTurns[safeKey(turn)] = toNumber(event.time)
      if (event.type === 'turn/end' && turn !== undefined) {
        const started = inheritedTurns[safeKey(turn)]
        if (typeof started === 'number' && toNumber(event.time) >= started && !excludedOnly(inheritedScope, safeKey(turn))) {
          fold.inheritedLongestTurnMs = Math.max(fold.inheritedLongestTurnMs, toNumber(event.time) - started)
        }
        delete inheritedTurns[safeKey(turn)]
        delete inheritedScope.turns[safeKey(turn)]
      }
      const usage = event.type === 'assistant/message' && event.data ? event.data.usage : undefined
      const skipped = Boolean(usage) && skip.has(providerOf(event))
      if (usage) markTurns(inheritedScope, inheritedTurns, skipped ? 'excluded' : 'counted')
      if (usage && !skipped) {
        const parts = stepParts(usage)
        const tokens = partsSum(parts)
        if (tokens > fold.inheritedMaxStepTokens) fold.inheritedMaxStepTokens = tokens
        fold.inheritedTokens += tokens
        fold.inheritedCalls += 1
        fold.inheritedInputTokens += parts.inputTokens
        fold.inheritedOutputTokens += parts.outputTokens
        fold.inheritedCacheReadTokens += parts.cacheReadTokens
        fold.inheritedCacheWriteTokens += parts.cacheWriteTokens
        const time = toNumber(event.time)
        const inheritedModelFamily = modelFamilyOf(event)
        fold.inheritedPerModel[inheritedModelFamily] = toNumber(fold.inheritedPerModel[inheritedModelFamily]) + tokens
        // provider 与主口径一致：不需要日期，一律记。
        const inheritedProvider = providerOf(event)
        fold.inheritedPerProvider[inheritedProvider] =
          toNumber(fold.inheritedPerProvider[inheritedProvider]) + tokens
        if (time > 0) {
          const key = localDayKey(time)
          if (key) addStepToDay(dayMapsOf(fold, true), key, parts, tokens, inheritedProvider, inheritedModelFamily, time, mix)
        }
      }
      if (seq > fold.seq) fold.seq = seq
      continue
```

</details>

**依据 3 · 源码核查**：[index.js:1360-1391](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/index.js#L1360-L1391)

继承前缀聚合判据。

<details>
<summary>查看原文（32行）</summary>

```text
    totals.calls += fold.calls
    totals.usageMismatchCalls += toNumber(fold.usageMismatchCalls)
    for (const [provider, value] of Object.entries(fold.perProvider || {})) {
      totals.byProvider[provider] = toNumber(totals.byProvider[provider]) + toNumber(value)
    }
    for (const [modelFamily, value] of Object.entries(fold.perModel || {})) {
      totals.byModel[modelFamily] = toNumber(totals.byModel[modelFamily]) + toNumber(value)
    }

    const inheritedTokens = toNumber(fold.inheritedTokens)
    /** 这个会话的「自己的」峰值记录；孤儿前缀补回时，前缀里的峰值也算它的。 */
    let sessionTokens = fold.tokens
    let sessionMaxStep = fold.maxStepTokens
    let sessionLongestTurn = fold.longestTurnMs
    if (inheritedTokens > 0) {
      // 前缀是不是「重复计数」，取决于它的原件还在不在语料里。
      // 已知限制：A → B → C 连续 fork、中间的 B 被删而 A 还在时，C 的前缀里属于 A 的那段会被补回、重复计一次
      // （要知道前缀里哪段来自哪个会话，得记逐事件的来源，日志里没有）。
      if (parentPresent(fold.parentSession)) {
        totals.inheritedTokens += inheritedTokens
        totals.inheritedCalls += toNumber(fold.inheritedCalls)
        totals.inheritedSessions += 1
      } else {
        // 原件已不在：这笔花费只有副本有记录，补回总量，否则会少算。
        totals.tokens += inheritedTokens
        totals.calls += toNumber(fold.inheritedCalls)
        totals.orphanedTokens += inheritedTokens
        totals.orphanedSessions += 1
        totals.inputTokens += toNumber(fold.inheritedInputTokens)
        totals.outputTokens += toNumber(fold.inheritedOutputTokens)
        totals.cacheReadTokens += toNumber(fold.inheritedCacheReadTokens)
        totals.cacheWriteTokens += toNumber(fold.inheritedCacheWriteTokens)
```

</details>

**依据 4 · 源码核查**：[client.js:918-973](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/client.js#L918-L973)

模式和按小时估算费用。

<details>
<summary>查看原文（56行）</summary>

```text
    /**
     * 一段日期内的费用（人民币）。slots 是宿主按小时记的 [小时序号, 供应商, 模型, 项目键, 未缓存输入, 缓存读, 缓存写, 输出]。
     * options：{ table（价格表：模型 → [输入, 输出, 缓存读, 缓存写] 美元 / 百万），usdCny（美元兑人民币） }
     *   value     按官方价折算（所有人都有；美元价按汇率换算）。只有计费方式是「官方价」的供应商（直连 DeepSeek）分峰谷，
     *             其余（倍率、包月、不计入、未设置）一律按不分峰谷的统一价（高峰时段价，中转站的「官方价」就是它）
     *   peakValue / peakBase  分峰谷计价的那部分里，高峰时段的部分 / 全部——高峰占比只看这些
     *   spend     按各家计费方式：官方 = value，倍率 = value × 倍数，包月 = value（用量换算成钱；月费只用来对比，见 planCycleStart），
     *             不计入 = 0，未设置 = 不知道（不算进 spend，列在 unset 里）
     *   unpricedTokens  花费要按官方价算、却没有已知官方价的用量（官方 / 倍率 / 包月）：这部分没算进 spend。
     *             不计入的用量不需要官方价，不算在里面
     *   byProject 各项目的花费；用量全部来自未设置 / 不计入的供应商的项目不出现（页面写「—」，不是 ¥0）
     */
    function computeCosts(daily, startKey, endKey, settings, todayKey, options) {
      const table = (options && options.table) || {}
      const usdCny = options && typeof options.usdCny === 'number' && options.usdCny > 0 ? options.usdCny : 1
      const toCny = (amount, currency) => (currency === 'USD' ? amount * usdCny : amount)
      const result = { spend: 0, value: 0, peakValue: 0, peakBase: 0, usdValue: 0, unpricedTokens: 0, byProvider: {}, byProject: {}, unset: [] }
      const rowOf = (id) => {
        if (!Object.prototype.hasOwnProperty.call(result.byProvider, id)) {
          const bill = billingOf(id, settings)
          result.byProvider[id] = { spend: bill.mode === 'unset' ? null : 0, value: 0, unpricedTokens: 0, mode: bill.mode, billing: bill, models: [], unpriced: [] }
        }
        return result.byProvider[id]
      }
      const addProject = (key, amount) => {
        result.byProject[key] = toNumber(result.byProject[key]) + amount
      }
      const entries = indexDaily(daily)
      for (const entry of entries.values()) {
        if ((startKey && entry.date < startKey) || (endKey && entry.date > endKey)) continue
        for (const slot of entry.slots || []) {
          const [hour, id, model, project] = slot
          const input = toNumber(slot[4])
          const read = toNumber(slot[5])
          const write = toNumber(slot[6])
          const output = toNumber(slot[7])
          const tokens = input + read + write + output
          const row = rowOf(id)
          if (!row.models.includes(model)) row.models.push(model)
          const bill = row.billing
          // 只有按官方价计费的（直连 DeepSeek）分峰谷；其余按统一价换算
          const rate = officialRate(model, hour, table, bill.mode !== 'official')
          const value = rate ? toCny((input * rate.miss + read * rate.hit + write * rate.write + output * rate.output) / 1e6, rate.currency) : null
          if (value !== null) {
            row.value += value
            result.value += value
            if (rate.currency === 'USD') result.usdValue += value
            if (rate.timed) {
              result.peakBase += value
              if (rate.peak) result.peakValue += value
            }
          }
          // 这一格的花费要不要用官方价：官方、倍率、包月要；未设置的格子显示的也是官方价
          const needsList = bill.mode === 'official' || bill.mode === 'multiplier' || bill.mode === 'plan' || bill.mode === 'unset'
          if (value === null && needsList) {
            row.unpricedTokens += tokens
```

</details>

**依据 5 · 作者声明**：[README.zh.md:80-85](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/README.zh.md#L80-L85)

作者说明内容分摊。

```text

### Token 统计

Token 花在了哪里：环形图中间是总用量，旁边列出八类内容的占比与估算用量——系统提示词、工具定义、用户消息、注入内容、技能注入、工具调用、模型思考、模型回复。

供应商每一步只报四个用量数字（未缓存输入、缓存读、缓存写、输出），并不区分内容。插件会回放每个会话日志，按内容长度估算这一步上下文里各类内容的比例，再把这一步的真实用量按比例分下去。所以**总数是精确的，分类是估算的**，用量前面会标「≈」。方法参考了 [dsh-context](https://github.com/bowenliang123/dsh-context) 插件。
```

#### 缺口

- 未以真实账户发票和固定日志回验。
  **影响**：面板的估计不能用作财务结算。
  **进一步探讨**：核对手工构造的四类 token 和缺价案例。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 缓存、会话删除和更新检查各产生哪些持久状态？

**研究主题**：依赖、兼容与流程、工程质量与复用、缺陷与关键质疑

#### 完整回答

缓存采用临时文件再替换，写不成时记录后下次重扫。首扫有进度且活动会话会重复读取，已完成可复用。列表暂时空时给予缓冲期，长期不出现的旧会话留退役标记，已折叠过的用量仍可显示。首次安装前已删的历史不能复原。快照会公开给宿主 Web 的对应区域，统计没有直接读取模型 API 账本。除刷新、别名和计费设置，还实装可请求更新和后台检查；旧 Cordis 注释里的两个只读路由不能代表实际全部写路径。部署时要核对实际宿主请求边界和缓存保留。

#### 证据与依据

**依据 1 · 源码核查**：[index.js:1555-1565](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/index.js#L1555-L1565)

使用原子替换缓存，写失败记录。

<details>
<summary>查看原文（11行）</summary>

```text
function writeCache(cache) {
  try {
    const file = cacheFile()
    fs.mkdirSync(path.dirname(file), { recursive: true })
    const temporary = `${file}.${process.pid}.tmp`
    fs.writeFileSync(temporary, JSON.stringify({ ...cache, timeZone: cacheTimeZone() }))
    fs.renameSync(temporary, file)
  } catch (error) {
    // 缓存只是加速层：写不进去就下次重扫，不影响正确性。
    console.warn('[dsh-profile-stats] 缓存写入失败：', error && error.message ? error.message : error)
  }
```

</details>

**依据 2 · 源码核查**：[index.js:1720-1764](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/index.js#L1720-L1764)

过渡空列表、退役与重读。

<details>
<summary>查看原文（45行）</summary>

```text
        const listed = await ctx.sessionQuery.listSessions()
        if (!Array.isArray(listed)) throw new Error('listSessions 没有返回列表')
        /** 会话 id（__proto__ 这种当不了普通对象键的跳过）。 */
        const idOf = (record) => {
          const id = record && record.header && record.header.id
          if (id === undefined || id === null) return ''
          const text = String(id)
          return text && text === safeKey(text) ? text : ''
        }
        const records = listed.filter((record) => idOf(record))
        if (records.length === 0 && Object.keys(state.cache.sessions).length > 0) {
          // 一次空列表多半是宿主那边还没准备好（启动中、目录暂时读不到）：先不动缓存，持续一分钟还是空的再当真
          if (!state.emptySince) state.emptySince = Date.now()
          if (Date.now() - state.emptySince < EMPTY_LISTING_GRACE_MS) return
        }
        state.emptySince = 0
        const ids = new Set(records.map(idOf))
        // 会话被删掉/归档到别处以后，日志已经不在磁盘上，重折不出来：折叠结果留着、只打一个 retired 标记。
        // 旧实现直接 delete，删一次会话就让累计总量、花费、活跃天数往回掉——历史花费不会因为删日志而消失，
        // 所以这里改成「退役保留」：数字不动，只是这些会话不再跟着列表走。
        // 会话重新出现在列表里时，下面的 pending 会把它整份重折一次，标记自动清掉。
        for (const [id, fold] of Object.entries(state.cache.sessions)) {
          if (ids.has(id) || !fold || fold.retired === true) continue
          fold.retired = true
          state.dirty = true
        }
        for (const id of Object.keys(state.errors)) if (!ids.has(id)) delete state.errors[id]
        for (const id of Object.keys(state.loggedErrors)) if (!ids.has(id)) delete state.loggedErrors[id]
        // 「继承前缀的原件还在不在」看缓存里的会话 + 这一轮列出来的会话：
        // 退役保留的老会话也要算在，否则删掉原件后副本的前缀会被补回、和原件重复计一次；
        // 新会话是这一轮才折出来的，必须在列出来时就记上，否则同一轮里副本会把它当成「原件已不在」而补回前缀。
        const known = new Set([...Object.keys(state.cache.sessions), ...ids])
        if (known.size !== state.knownIds.size || [...known].some((id) => !state.knownIds.has(id))) state.dirty = true
        state.knownIds = known

        const pending = []
        for (const record of records) {
          const sessionId = idOf(record)
          const cached = state.cache.sessions[sessionId]
          // 需要读日志的：活着的会话（可能还在追加）、从没折过的会话、上次折的时候还活着、现在结束了的会话
          // （最后一次扫描之后到结束之间写下的那段还没读过），以及退役过（retired）又回到列表里的会话
          // （打标记之后可能又追加过事件，整份重读一次最稳）。已经结束且结束后读过的会话，日志不会再变。
          if (record.live || !cached || !cached.complete || cached.live || cached.retired === true) {
            pending.push({ id: sessionId, live: Boolean(record.live) })
          }
```

</details>

**依据 3 · 源码核查**：[index.js:2203-2249](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/index.js#L2203-L2249)

用户设置写路径。

<details>
<summary>查看原文（47行）</summary>

```text
  ctx.effect(() =>
    ctx.webServer.register({
      kind: 'exact',
      path: BILLING_PATH,
      handler: async (req, res) => {
        if (!acceptPost(req, res, true)) return
        let body
        try {
          body = await readJsonBody(req, ALIAS_BODY_LIMIT)
        } catch (error) {
          sendJson(res, error && error.code === 'too-large' ? 413 : 400, { ok: false, error: error && error.code === 'too-large' ? 'too-large' : 'invalid-json' })
          return
        }
        try {
          const has = (name) => Boolean(body) && typeof body === 'object' && Object.prototype.hasOwnProperty.call(body, name)
          const result = writeBilling(has('provider') ? body.provider : undefined, has('billing') ? body.billing : undefined)
          sendJson(res, result.ok ? 200 : 400, result)
        } catch (error) {
          sendJson(res, 500, { ok: false, error: 'write-failed', message: error && error.message ? error.message : String(error) })
        }
      },
    }),
  )

  ctx.effect(() =>
    ctx.webServer.register({
      kind: 'exact',
      path: ALIAS_PATH,
      handler: async (req, res) => {
        if (!acceptPost(req, res, true)) return
        let body
        try {
          body = await readJsonBody(req, ALIAS_BODY_LIMIT)
        } catch (error) {
          sendJson(res, error && error.code === 'too-large' ? 413 : 400, { ok: false, error: error && error.code === 'too-large' ? 'too-large' : 'invalid-json' })
          return
        }
        try {
          const has = (name) => Boolean(body) && typeof body === 'object' && Object.prototype.hasOwnProperty.call(body, name)
          if (has('excluded')) {
            const result = writeExcluded(has('provider') ? body.provider : undefined, body.excluded)
            if (result.ok && result.changed) rescanExcluded()
            sendJson(res, result.ok ? 200 : 400, result.ok ? { ok: true, aliases: result.aliases } : result)
            return
          }
          const result = writeAlias(has('provider') ? body.provider : undefined, has('name') ? body.name : undefined)
          sendJson(res, result.ok ? 200 : 400, result)
```

</details>

**依据 4 · 源码核查**：[index.js:2257-2279](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/index.js#L2257-L2279)

显式更新和自动检查入口。

<details>
<summary>查看原文（23行）</summary>

```text
  ctx.effect(() =>
    ctx.webServer.register({
      kind: 'exact',
      path: UPDATE_PATH,
      handler: (req, res) => {
        if (!acceptPost(req, res, false)) return
        sendJson(res, 200, startUpdate())
      },
    }),
  )

  // 冷启动就把扫描排上，之后每分钟做一次保鲜检查：用户打开页面时数据已经是新的，不用等扫描。
  ctx.effect(() => {
    const timer = setTimeout(() => kick('background'), 1500)
    const ticker = setInterval(() => kick('background'), BACKGROUND_CHECK_MS)
    const updateTimer = setTimeout(() => {
      refreshUpdateInfo(false).catch(() => {})
    }, 4000)
    return () => {
      clearTimeout(timer)
      clearInterval(ticker)
      clearTimeout(updateTimer)
    }
```

</details>

**依据 5 · 作者声明**：[README.zh.md:158-180](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/README.zh.md#L158-L180)

作者说明退役数据和版本请求。

<details>
<summary>查看原文（23行）</summary>

```text
<summary><b>删掉会话之后数字会变小吗？</b></summary>

不会。删掉（或挪走）的会话，用量仍然留在总量里：它来自的日志已经不在磁盘上、重折不回来，缓存里的折叠结果会带一个 `retired` 标记留着，只是不再更新。这样删一次会话不会让累计 Token、花费、活跃天数往回掉。

已知的限制：装这个版本之前就已经被删掉的会话，缓存里也没有了，补不回来；把一家供应商从整页排掉时，它的用量（包括退役会话里的那部分）仍然会一起不算；把会话全删光也不会让页面归零——想从头开始，删掉 `$DSH_HOME/dsh-profile-stats/cache.json`（Windows：`%USERPROFILE%\.dsh\dsh-profile-stats\cache.json`）。
</details>

<details>
<summary><b>为什么数字一直在小幅变化？</b></summary>

会话还在进行时用量会继续增加，相隔几分钟的两次扫描之间通常有不到 1% 的差异。读不了的会话日志会被跳过并计数，不会被估算补上。
</details>

<details>
<summary><b>更新失败后面板不见了怎么办？</b></summary>

重新打开 **插件**，再安装一次 `dsh-profile-stats` 即可。缓存和设置都保存在 `$DSH_HOME` 里，不在包内，不受影响。
</details>

## 隐私与本机文件

> [!NOTE]
> 所有数字都来自你自己机器上的会话日志（经 `ctx.sessionQuery` 读取）。Token 用量照搬日志里供应商报的数，不猜不估；只有 Token 统计的分类（按内容长短拆分）和花费（按官方价与你的计费设置折算）是估算。唯一的外发请求是每 6 小时读一次本包在 npm 上的版本号，供面板内的更新按钮使用；不上报数据、不碰凭据。
```

</details>

#### 缺口

- 未运行多 profile 的缓存和路由访问。
  **影响**：无法确认真实部署中哪些用户能看名称和路径。
  **进一步探讨**：隔离 profile 观察旧日志删除、导出、更新和缓存。

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样试用才既能看到价值又不会把数值当账单？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

适合想解释项目用量变化的 DSH 用户，先用个人已知会话和两家已设置价格的供应商。首扫读取日志、写缓存并占用本机资源，持续要判断模型别名、费率和数据遗漏。无需改变现有模型或凭据，可关闭面板，用原账单继续检查。固定同一日期和样例，分别比原生会话、插件导出和服务侧账单。用量不一致先排查日志是否含四类字段和继承重复，价格不一致查费用设置而非改历史。只有能按正确分类更快定位异常的情况才有个人采用价值，实际时间及资源未实测。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:52-55](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/package.json#L52-L55)

宿主兼容范围。

```text
  },
  "engines": {
    "dsh": ">=0.2.1-rc.5 <0.3.0-0"
  },
```

**依据 2 · 作者声明**：[README.zh.md:99-111](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/README.zh.md#L99-L111)

作者解释费用估计。

<details>
<summary>查看原文（13行）</summary>

```text
- **删除**：不再用的渠道整页都不算，就像没用过一样（总量、花费、活动、模型、Token 统计、项目都不算它），
  页面会重新扫描一次，几秒钟；删掉的列在设置页最下面，可以恢复。

## 花费怎么算

花费分两步：先把每次调用按官方价折算成钱，再按你给每家供应商设置的计费方式换算。

**第一步：按官方价折算。** 每次调用都按调用时刻的官方价计算。

- **DeepSeek**：内置人民币官方价，包括 2026-08-17 的新价格和 2026-09-10 的 Flash 降价。只有计费方式为「官方价」的供应商（即直连 DeepSeek）区分峰谷：北京时间工作日 9–12 点和 14–18 点为高峰，价格是空闲时段的两倍；周末和 2026 年法定节假日按空闲价。
- **其他计费方式**：全天按高峰价折算。中转站和 coding plan 全天一个价，中转站报的折扣也是以高峰价为基准。
- **其他厂商的模型**：使用内置的 [LiteLLM](https://github.com/BerriAI/litellm) 价格表（仅含厂商官方直售的模型），美元价按汇率换算成人民币。
- **不计价**：2026-08-17 之前的用量，以及没有已知官方价的模型。花费卡悬停时会提示有这部分用量。
```

</details>

**依据 3 · 源码核查**：[test/aggregate.test.mjs:107-167](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/test/aggregate.test.mjs#L107-L167)

源码测试覆盖有无原始会话。

<details>
<summary>查看原文（61行）</summary>

```text
test('aggregate：孤儿继承前缀补回总量与每日明细（原件已不在语料里）', () => {
  const prefix = [
    assistantEvent({ seq: 0, time: DAY_1, input: 200, output: 100, total: 300, provider: 'alpha', model: 'deepseek-v4-1-flash' }),
    assistantEvent({ seq: 1, time: DAY_1, input: 200, output: 100, total: 300, provider: 'alpha', model: 'deepseek-v4-1-flash' }),
  ]
  const copy = foldOf(
    'copy',
    [...prefix, assistantEvent({ seq: 2, time: DAY_2, input: 400, output: 100, total: 500, provider: 'bravo', model: 'deepseek-v4-pro' })],
    { inheritedEventCount: 2 },
  )
  const { totals, daily } = aggregate([copy], NOW, new Set(['copy']))

  assert.equal(totals.tokens, 1100, '总花费 600（前缀）+ 500（本体）都要算进去')
  assert.equal(totals.calls, 3)
  assert.equal(totals.inheritedTokens, 0)
  assert.equal(totals.orphanedTokens, 600)
  assert.equal(totals.orphanedSessions, 1)
  assert.equal(totals.tokensWithInherited, totals.tokens, '已经补进来的前缀不该再被 tokensWithInherited 加一次')

  // 每日明细也必须用「前缀自己的数」，不能把本体的 500 当成前缀金额补到第一天。
  assert.deepEqual(daily.map((entry) => entry.date), ['2026-11-05', '2026-11-06'])
  assert.equal(daily[0].tokens, 600)
  assert.equal(daily[1].tokens, 500)
  assert.deepEqual(daily[0].byProvider, { alpha: 600 })
  assert.deepEqual(daily[1].byProvider, { bravo: 500 })
  assert.equal(daily[0].inputTokens, 400)
  assert.equal(daily[0].outputTokens, 200)
  assert.equal(totals.inputTokens, 800)
  assert.equal(totals.outputTokens, 300)
  assert.deepEqual(totals.byProvider, { alpha: 600, bravo: 500 })
  assert.deepEqual(totals.byModel, { 'deepseek-v4-1-flash': 600, 'deepseek-v4-pro': 500 })
  assert.equal(daily.reduce((sum, entry) => sum + entry.tokens, 0), totals.tokens)
})

test('aggregate：原件还在语料里时不重复计数（前缀只记账、不进总量与每日）', () => {
  const origin = foldOf('origin', [
    assistantEvent({ seq: 0, time: DAY_1, input: 200, output: 100, total: 300, provider: 'alpha', model: 'deepseek-v4-1-flash' }),
    assistantEvent({ seq: 1, time: DAY_1, input: 200, output: 100, total: 300, provider: 'alpha', model: 'deepseek-v4-1-flash' }),
  ])
  const copyFold = foldSnapshot({
    session: { id: 'copy', parentSession: 'origin' },
    inheritedEventCount: 2,
    events: [
      assistantEvent({ seq: 0, time: DAY_1, input: 200, output: 100, total: 300, provider: 'alpha', model: 'deepseek-v4-1-flash' }),
      assistantEvent({ seq: 1, time: DAY_1, input: 200, output: 100, total: 300, provider: 'alpha', model: 'deepseek-v4-1-flash' }),
      assistantEvent({ seq: 2, time: DAY_2, input: 400, output: 100, total: 500, provider: 'bravo', model: 'deepseek-v4-pro' }),
    ],
  })
  assert.equal(copyFold.inheritedTokens, 600)
  const { totals, daily } = aggregate([origin, copyFold], NOW, new Set(['origin', 'copy']))

  assert.equal(totals.tokens, 600 + 500, '两份会话本体 + 原件本体，前缀不算')
  assert.equal(totals.inheritedTokens, 600, '前缀单独记账，供页面核对')
  assert.equal(totals.inheritedSessions, 1)
  assert.equal(totals.orphanedTokens, 0)
  assert.equal(totals.tokensWithInherited, 1700, '日志原始合计 = 去重总量 + 重复前缀')
  assert.deepEqual(daily.map((entry) => entry.date), ['2026-11-05', '2026-11-06'])
  assert.equal(daily[0].tokens, 600, '第一天只有原件本体，副本前缀不重复进每日')
  assert.deepEqual(daily[0].byProvider, { alpha: 600 })
  assert.equal(totals.byProvider.alpha, 600)
})
```

</details>

**依据 4 · 源码核查**：[index.js:1786-1807](https://github.com/Lovenndme/dsh-profile-stats/blob/d149fcadd8bc18f8f6f6b01221d6f28dad96dad3/index.js#L1786-L1807)

读取失败被记录而非补造。

<details>
<summary>查看原文（22行）</summary>

```text
              const snapshot = await ctx.sessionQuery.readSession(target.id)
              const _t1 = Date.now()
              const fold = foldSnapshot(snapshot, excluded)
              fold.live = target.live
              // 会话重新出现在列表里（曾经被删掉）：foldSnapshot 折出来的是新对象，退役标记自然就没了。
              delete fold.retired
              state.cache.sessions[target.id] = fold
              state.dirty = true
              stats.read += 1
              stats.readMs += _t1 - _t0
              stats.foldMs += Date.now() - _t1
              stats.events += Array.isArray(snapshot && snapshot.events) ? snapshot.events.length : 0
              delete state.errors[target.id]
              delete state.loggedErrors[target.id]
            } catch (error) {
              const message = error && error.message ? String(error.message) : String(error)
              state.errors[target.id] = message
              // 读不出来的老会话每轮都会重试（页面上的失败数照常显示），但日志只在「这句话还没打过」时留下：
              // 连续几轮报同一句只会把终端刷满；错因变了、或者恢复成功之后又坏，都算新情况，要重新报。
              if (state.loggedErrors[target.id] !== message) {
                state.loggedErrors[target.id] = message
                console.warn(`[dsh-profile-stats] 会话 ${target.id} 折叠失败：`, message)
```

</details>

#### 缺口

- 未运行固定 host、合成样例或真实账单。
  **影响**：无法证实多供应商对账省时。
  **进一步探讨**：优先用一小段非敏感账本对照。

[返回分类](../../views/categories/PERSONAL-PRODUCTIVITY.md) · [返回首页](../../../README.md)

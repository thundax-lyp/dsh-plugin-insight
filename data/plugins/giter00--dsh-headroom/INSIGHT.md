# DSH Headroom

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[ca5de63](https://github.com/giter00/dsh-headroom/tree/ca5de630fd9a4be1b0e0f900cc3260f52052019d)

<!-- BEGIN META -->
[![GitHub ★ 19](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=19&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/giter00/dsh-headroom)
<!-- END META -->

> **功能**：在工具输出进入 DSH 会话前压缩较长文本，并通过标记支持按需检索保存的原文。

> **亮点**：[Q01](#research-q01) 把按类型压缩嵌入宿主统一接口，[Q02](#research-q02) 用原文标识让模型按需拿回文本。

> **主要限制**：[Q02](#research-q02) 的所谓可逆取决于本地缓存存活、容量和读取授权，[Q03](#research-q03) 的字符统计无法说明真实净节省。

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
  - [Q01 · 后置拦截何时缩短输出，何时保留原样？](#detail-section-11)
  - [Q02 · 按标记检索的原文何时丢失或扩大数据读入？](#detail-section-12)
  - [Q03 · 启发式、ONNX 和收益统计分别代表什么？](#detail-section-13)
  - [Q04 · 如何判断有益，怎样让恢复成本更可控？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：日志和搜索结果占据大量上下文时，使用者希望减少传入模型的文本，同时保留用于复核的原文。

直接截断、让工具缩短输出或用外部日志工具也可减少上下文，但恢复原文主要靠操作者和对应文件。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 自动压缩 | 减少上下文中的长文本 | 按配置、结果形态和阈值排除 |
| 按标记查回 | 返回保存原文以做核对 | 要求 TTL 和容量允许，缓存可用 |
| 字符统计 | 了解当前存储文档长度 | 字符非模型 Token |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 兼容宿主工具钩子 | 必需 | 改写工具结果 | 不应推断有处理 |
| ONNX 评分器 | 可选 | 真实模型评分 | 退回启发式 |
| 原文缓存 | 恢复需要 | 存储可检索文本 | 过期或失败不可取 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备样本 | 用户挑公开输出和基准 | 可得到完整原文 |
| 生成结果 | 宿主运行工具并生成压缩内容 | 仍能定位关键错误 |
| 按需取回 | 模型或用户调用恢复 | 原文一致，错误时停用核查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主、可选模型资源 | 配置排除项及保留期 | 规模未知 |
| 持续 | 压缩、磁盘与可能重新取回 | 核查语义及保留数据 | 节省 Token 未测 |
| 失败恢复 | 保存外部副本 | 找缓存或重跑原工具 | 缓存失效不可直接恢复 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 少传工具文本 | 接受分支替换为压缩文本 | 实际模型付费与任务质量 |
| 原文恢复 | ID 映到有限期文本 | 重启、过期及并发可靠性 |

> **思考**：[Q02](#research-q02) 的所谓可逆取决于本地缓存存活、容量和读取授权，[Q03](#research-q03) 的字符统计无法说明真实净节省。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q01](#research-q01) 把按类型压缩嵌入宿主统一接口，[Q02](#research-q02) 用原文标识让模型按需拿回文本。

[Q01](#research-q01) 按宿主结果决定再改写；[Q02](#research-q02) 把回查缺失显式交代。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q02](#research-q02) 的所谓可逆取决于本地缓存存活、容量和读取授权，[Q03](#research-q03) 的字符统计无法说明真实净节省。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 先用非敏感日志对照，确保全文仍有独立副本，回查失败或影响任务后停用。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码形成有条件可检索的压缩。事实保持、字符到 Token 费用换算及隔离条件仍未知。

- 已检查：作者 README、包清单、源码路径 README.md、cordis.patch.yml、lib/ccr.js、lib/index.js、package.json 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：静态检查接线、条件及缓存，没有执行压缩、效果评估或安装。
- 下一步：在隔离 DSH 用同一任务比较原始与压缩，记录使用量、重取次数、任务答案和旧文是否可找回。

**分析版本**

- **仓库**：[giter00/dsh-headroom](https://github.com/giter00/dsh-headroom)
- **版本号**：0.3.0（[固定提交 ca5de63](https://github.com/giter00/dsh-headroom/tree/ca5de630fd9a4be1b0e0f900cc3260f52052019d)）
- **版本日期**：2026-08-24（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 设想为不同工具安排不同的可恢复条件和保留时限，并观察是否减少长期任务恢复失败。

在隔离 DSH 用同一任务比较原始与压缩，记录使用量、重取次数、任务答案和旧文是否可找回。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 3 | 771 | — | — | 5199 |
| .js | source | 5 | 2067 | 1562 | 350 | — |
| .mjs | source | 6 | 581 | 459 | 65 | — |
| .js | test | 2 | 493 | 426 | 24 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/giter00/dsh-headroom/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/giter00/dsh-headroom/issues?q=is%3Aissue+created%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/giter00/dsh-headroom/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-03T03%3A14%3A37.728Z..2026-12-03T03%3A14%3A37.728Z)



统计日期：2026-12-03。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：输出庞大的工具调用是否能用类型压缩和按需恢复减少 DSH 上下文，同时保持重要证据与任务质量？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 后置拦截何时缩短输出，何时保留原样？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

插件旨在处理终端日志、搜索或报表等大段工具结果。装载后监听 tools/post-execute，先取宿主已有决定，仅在压缩和 CCR 均开启、接受且没有独立 value 字段、存在文本并超过长度阈值时尝试压缩。默认排除自身检索、按配置匹配工具或保护路径，以及部分错误结果。压缩有变化时先把原始文本写入 CCR 内存，再把新的 content 返回给宿主。压缩异常记录警告并返回原决定。相对系统提示要求工具少输出，插件集中处理不能预先控制的输出，工具产生足够短的结果时就不改变其内容。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:248-278](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/index.js#L248-L278)

实际配置、成功类型、文本阈值和保存边界。

<details>
<summary>查看原文（31行）</summary>

```text
/**
 * File-tool safety: never let the display layer change bytes that read/edit or
 * str_replace_editor depend on. `noFoldForTools` skips exact tool names/globs;
 * `noFoldForPatterns` additionally protects paths matching source/config globs
 * (e.g. *.js) even when the tool name is generic (pwsh/node).
 */
function shouldSkipCompression(config, name, args) {
  if (config.noFoldForTools.length > 0 && isGlobMatch(name, config.noFoldForTools)) return true
  if (pathPatternMatches(config, args)) return true
  return false
}

function makePostExecuteListener(config, ccrStore, logger) {
  const limits = resolveLimits(config)
  return async function postExecuteListener(exec, result, next) {
    const decision = await next()
    if (!config.enabled || !config.ccr.enabled) return decision
    if (result.isError && !config.includeErrors) return decision
    const effectiveName = effectiveNameOf(exec)
    const effectiveArguments = effectiveArgumentsOf(exec)
    if (OWN_TOOL_NAMES.has(effectiveName)) return decision
    if (config.excludeTools.length > 0 && isGlobMatch(effectiveName, config.excludeTools)) return decision
    if (shouldSkipCompression(config, effectiveName, effectiveArguments)) return decision
    if (decision === null || typeof decision !== 'object') return decision
    if (decision.kind !== 'accept' || Object.hasOwn(decision, 'value')) return decision

    const sourceBlocks = decision.content ?? result.content
    if (!Array.isArray(sourceBlocks) || sourceBlocks.length === 0) return decision
    const textBlocks = textBlocksOf(sourceBlocks)
    const totalChars = textBlocks.reduce((total, block) => total + block.text.length, 0)
    if (totalChars < config.minChars) return decision
```

</details>

**依据 2 · 源码核查**：[lib/index.js:280-310](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/index.js#L280-L310)

压缩、更换 content 和失败回退。

<details>
<summary>查看原文（31行）</summary>

```text
    try {
      const retrievalId = ccrStore.newId()
      const outcome = typeof limits.kompress?.scorer === 'function'
        ? await compressContentBlocksAsync(sourceBlocks, {
          limits,
          retrievalId,
          withMarker: true
        })
        : compressContentBlocks(sourceBlocks, {
          limits,
          retrievalId,
          withMarker: true
        })
      if (!outcome.changed) return decision

      ccrStore.put({
        id: retrievalId,
        toolName: effectiveName,
        callId: toolId(exec),
        sessionId: sessionId(exec),
        strategy: outcome.strategy,
        originalChars: outcome.originalChars,
        compressedChars: outcome.compressedChars,
        originalText: originalTextOf(sourceBlocks)
      })

      return { ...decision, content: outcome.blocks }
    } catch (error) {
      logger.warn(`dsh-headroom: compressing "${effectiveName}" output failed, leaving it unchanged: ${String(error)}`)
      return decision
    }
```

</details>

**依据 3 · 源码核查**：[lib/index.js:476-494](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/index.js#L476-L494)

真实宿主钩子和工具登记。

<details>
<summary>查看原文（19行）</summary>

```text
  const disposers = []
  try {
    ctx.on('tools/post-execute', makePostExecuteListener(config, ccrStore, logger))
    disposers.push(ctx.tools.register(retrieveTool(ccrStore)))
    disposers.push(ctx.tools.register(compressTool(config)))
    disposers.push(ctx.tools.register(statsTool(ccrStore)))
  } catch (error) {
    for (const dispose of disposers.reverse()) {
      try { dispose() } catch { /* noop */ }
    }
    throw error
  }

  ctx.effect(() => () => {
    for (const dispose of disposers.reverse()) {
      try { dispose() } catch { /* noop */ }
    }
    ccrStore.dispose()
  }, 'dsh-headroom: post-execute compression + CCR tools')
```

</details>

**依据 4 · 作者声明**：[README.md:56-81](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/README.md#L56-L81)

作者解释按内容类型和启发式的参照。

<details>
<summary>查看原文（26行）</summary>

````text
## 实现方式

```mermaid
flowchart LR
  A[ToolRuntime 工具执行完成] --> B[tools/post-execute]
  B --> C{文本块总长 >= minChars?}
  C -- 否 --> Z[原样返回]
  C -- 是 --> D[ContentRouter 类型检测]
  D --> E[json] --> E1[SmartCrusher 透视]
  D --> F[search] --> F1[按文件折叠]
  D --> G[log] --> G1[重复折叠 + 错误保留]
  D --> H[tabular] --> H1[首尾行保留]
  D --> I[text] --> I1[Kompress 逐词打分 + must-keep 保护]
  I1 -. 无收益 .-> I2[回退首尾截断]
  D --> J[code] --> Z
  E1 & F1 & G1 & H1 & I1 & I2 --> K{压缩后 + marker 更小?}
  K -- 否 --> Z
  K -- 是 --> L[写入 CCR store]
  L --> M[替换 decision.content]
  M --> N[模型看到压缩内容 + headroom_retrieve marker]
```

- `lib/compress.js`：纯函数压缩器，无 `node:*` 依赖，可独立测试。
- `lib/kompress.js`：Kompress 风格文本压缩管线（word 级评分 + must-keep 保护），
  参考 Headroom 的 Kompress-v2-base ML 模型；评分器可插拔（默认纯 JS 启发式）。
- `lib/ccr.js`：CCR store，内存 Map + 去抖持久化到 `<DSH_HOME>/storages/`。
````

</details>

#### 缺口

- 各内容类型改变后是否在真实宿主历史保持预期语义
  **影响**：影响是否在需完整记录的任务使用
  **进一步探讨**：用选定日志与有结构的结果分别检查会话内容

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 按标记检索的原文何时丢失或扩大数据读入？

**研究主题**：功能与机制、工程质量与复用、缺陷与关键质疑

#### 完整回答

压缩前记录原文本及工具、会话、调用 ID。模型按标记里的 ID 请求检索，返回存储里的文本；工具回查按 ID 取值，并未按记录上载的会话或调用 ID 匹配请求者，当前实现适合单信任域评估。这个读回也不是原生结构化结果的完整重建，它返回保存的文本。存储容量按数目受限、默认一天到期，先写内存再经短延迟保存本地 JSON。到期或淘汰会找不到；存储缺失或损坏按空仓启动，磁盘写失败只记警告。因此应把“可逆”理解为可用存储和有效标记存在时能够回取文本。原文 JSON 会另外留存敏感工具输出，受限制的日志不宜进入默认持久化环境。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:295-306](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/index.js#L295-L306)

原始文本和关联字段。

<details>
<summary>查看原文（12行）</summary>

```text
      ccrStore.put({
        id: retrievalId,
        toolName: effectiveName,
        callId: toolId(exec),
        sessionId: sessionId(exec),
        strategy: outcome.strategy,
        originalChars: outcome.originalChars,
        compressedChars: outcome.compressedChars,
        originalText: originalTextOf(sourceBlocks)
      })

      return { ...decision, content: outcome.blocks }
```

</details>

**依据 2 · 源码核查**：[lib/index.js:341-359](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/index.js#L341-L359)

按 ID 读内容且返回 found 失败分支。

<details>
<summary>查看原文（19行）</summary>

```text
      render: (_args, value) => {
        if (!value.found) {
          return [{ type: 'text', text: `Headroom retrieval id "${value.id}" was not found or has expired.` }]
        }
        return [{ type: 'text', text: value.content }]
      }
    },
    execute: async (args) => {
      const entry = ccrStore.get(args.id)
      if (entry === undefined) return { id: args.id, found: false }
      return {
        id: args.id,
        found: true,
        content: entry.originalText,
        toolName: entry.toolName,
        originalChars: entry.originalChars,
        compressedChars: entry.compressedChars
      }
    }
```

</details>

**依据 3 · 源码核查**：[lib/ccr.js:63-89](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/ccr.js#L63-L89)

持久化与 TTL 默认；读盘出错从空开始。

<details>
<summary>查看原文（27行）</summary>

```text
/**
 * @param {{ enabled?: boolean, persist?: boolean, ttlMs?: number, maxEntries?: number, storePath?: string, logger?: { warn: (msg: string) => void } }} options
 */
export function createCcrStore(options = {}) {
  const enabled = options.enabled !== false
  const persist = enabled && options.persist !== false
  const ttlMs = Number.isFinite(options.ttlMs) && options.ttlMs > 0 ? options.ttlMs : 24 * 60 * 60 * 1000
  const maxEntries = Number.isSafeInteger(options.maxEntries) && options.maxEntries > 0 ? options.maxEntries : 2000
  const storePath = typeof options.storePath === 'string' && options.storePath.length > 0
    ? options.storePath
    : defaultStorePath()
  const logger = options.logger ?? console

  const map = new Map()
  let ready = null
  let saveTimer = null
  let dirty = false

  async function load() {
    const now = Date.now()
    try {
      const raw = await readFile(storePath, 'utf8')
      const parsed = JSON.parse(raw)
      const loaded = deserializeStore(parsed, now, maxEntries)
      for (const [id, entry] of loaded) map.set(id, entry)
    } catch {
      /* first run, missing file, or corrupt store — start empty */
```

</details>

**依据 4 · 源码核查**：[lib/ccr.js:93-117](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/ccr.js#L93-L117)

短延迟写 JSON，写盘失败仅告警。

<details>
<summary>查看原文（25行）</summary>

```text
  function scheduleSave() {
    if (!persist || saveTimer !== null) return
    dirty = true
    saveTimer = setTimeout(() => {
      saveTimer = null
      void save()
    }, 1000)
    saveTimer?.unref?.()
  }

  let saveChain = Promise.resolve()

  async function save() {
    saveChain = saveChain.then(async () => {
      if (!persist || !dirty) return
      dirty = false
      const payload = serializeStore({ map })
      try {
        await mkdir(dirname(storePath), { recursive: true })
        const tmp = `${storePath}.tmp`
        await writeFile(tmp, JSON.stringify(payload), 'utf8')
        await rename(tmp, storePath)
      } catch (error) {
        logger.warn(`dsh-headroom: saving CCR store failed: ${String(error)}`)
      }
```

</details>

**依据 5 · 源码核查**：[lib/ccr.js:122-169](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/ccr.js#L122-L169)

条目到期与按数量淘汰。

<details>
<summary>查看原文（48行）</summary>

```text
  function pruneLocked() {
    const now = Date.now()
    for (const [id, entry] of map) {
      if (entry.expiresAt !== undefined && entry.expiresAt <= now) map.delete(id)
    }
    while (map.size > maxEntries) {
      const oldest = map.keys().next().value
      if (oldest === undefined) break
      map.delete(oldest)
    }
  }

  function newId() {
    const digest = createHash('sha256')
      .update(`${randomUUID()}:${Date.now()}:${map.size}`)
      .digest('hex')
    return `hr:${digest.slice(0, 16)}`
  }

  function put(entry) {
    const id = entry.id ?? newId()
    const storedAt = Date.now()
    const record = {
      toolName: entry.toolName,
      callId: entry.callId ?? '',
      sessionId: entry.sessionId ?? '',
      strategy: entry.strategy ?? '',
      originalChars: entry.originalChars ?? entry.originalText.length,
      compressedChars: entry.compressedChars ?? 0,
      originalText: entry.originalText,
      storedAt,
      expiresAt: storedAt + ttlMs
    }
    map.set(id, record)
    pruneLocked()
    scheduleSave()
    return id
  }

  function get(id) {
    const entry = map.get(id)
    if (entry === undefined) return undefined
    if (entry.expiresAt !== undefined && entry.expiresAt <= Date.now()) {
      map.delete(id)
      scheduleSave()
      return undefined
    }
    return entry
```

</details>

#### 缺口

- 同宿主多 principal 时，工具执行层是否另有充分约束未检查
  **影响**：影响含私密内容的不同会话共存
  **进一步探讨**：仅在单信任域用非敏感日志试验并审查本机保留策略

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 启发式、ONNX 和收益统计分别代表什么？

**研究主题**：依赖、兼容与流程、效果与总成本、缺陷与关键质疑

#### 完整回答

Node 入口及已发布 ES module 取决于 Cordis、宿主工具与配置服务。默认压缩路径的逐词评分是纯 JS 启发式。配置可选真实 ONNX，初始化成功后接入评分器并设置默认保留比例；失败告警并恢复启发式。首次资源取决于宿主与可选模型文件，运行成本还包括压缩与留存原文，事后检索会重新把文本送入上下文。统计汇总的是当前存储条目和字符数，既不累计所有历史压缩也不能当作模型实际计费 Token。禁用可停止后续改写；先保留需恢复的原文以及会话副本，旧标记不能独立还原。

#### 证据与依据

**依据 1 · 源码核查**：[package.json:15-27](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/package.json#L15-L27)

Node 与通用宿主 JS 导出。

<details>
<summary>查看原文（13行）</summary>

```text
  "engines": {
    "node": ">=22.0.0"
  },
  "packageManager": "pnpm@11.7.0",
  "main": "lib/index.js",
  "exports": {
    ".": "./lib/index.js",
    "./compress": "./lib/compress.js",
    "./kompress": "./lib/kompress.js",
    "./ccr": "./lib/ccr.js",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
  },
```

</details>

**依据 2 · 源码核查**：[lib/index.js:449-474](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/index.js#L449-L474)

可选 ONNX 初始化、默认比例与启发式降级。

<details>
<summary>查看原文（26行）</summary>

```text
export async function apply(ctx, rawConfig = {}) {
  let config = normalizeConfig(rawConfig)
  const logger = ctx.logger ?? console
  const ccrStore = createCcrStore({
    ...config.ccr,
    logger
  })
  await ccrStore.init()

  // Real-model Kompress scoring (opt-in via config.kompress.scorer === 'onnx').
  if (config.kompress.scorer === 'onnx') {
    const built = await createOnnxScorer(config.kompress.onnx ?? {})
    if (built.ok) {
      // The exported model's fused scores cluster high (~0.7-0.99); with the
      // Kompress-default 0.5 threshold nearly every word survives. Switch to
      // top-k keep-ratio unless the user pinned their own calibration.
      const userSetCalibration = rawConfig?.kompress
        && (rawConfig.kompress.targetRatio !== undefined || rawConfig.kompress.scoreThreshold !== undefined)
      const nextKompress = { ...config.kompress, scorer: built.scorer }
      if (!userSetCalibration) nextKompress.targetRatio = 0.55
      config = { ...config, kompress: nextKompress }
      logger.warn(`dsh-headroom: real Kompress-v2-base ONNX scorer active (${built.info.modelFile}, output ${built.info.output}${userSetCalibration ? '' : ', auto targetRatio=0.55'})`)
    } else {
      logger.warn(`dsh-headroom: kompress scorer "onnx" unavailable (${built.error}); using heuristic`)
    }
  }
```

</details>

**依据 3 · 源码核查**：[lib/ccr.js:172-187](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/ccr.js#L172-L187)

统计取现有缓存、使用字符单位。

<details>
<summary>查看原文（16行）</summary>

```text
  function stats() {
    let compressedCalls = 0
    let originalChars = 0
    let compressedChars = 0
    for (const entry of map.values()) {
      compressedCalls += 1
      originalChars += entry.originalChars
      compressedChars += entry.compressedChars
    }
    return {
      compressedCalls,
      originalChars,
      compressedChars,
      savedChars: originalChars - compressedChars,
      storeEntries: map.size
    }
```

</details>

**依据 4 · 作者声明**：[README.md:354-364](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/README.md#L354-L364)

作者说明默认启发式与压缩碎片。

<details>
<summary>查看原文（11行）</summary>

```text
## 已知限制

- **默认评分器是启发式模拟，不是真实模型推理**：`lib/kompress.js` 忠实移植了
  Headroom Kompress-v2-base 的管线结构与评分公式，但默认打分来自确定性纯 JS 启发式；
  需要真实模型语义打分时，可库级注入 ONNX/PyTorch scorer。
- **Kompress 输出是保留词碎片**：为追求高压缩率，默认阈值会删除大量普通词，输出可读性
  有限，适合给模型看要点；精确原文始终可通过 `headroom_retrieve` 逐字节取回。
- **保守不压缩场景**：全部由 must-keep 类词组成的文本、纯重复中文文本会直接走
  head/tail 回退或原样返回，防止把内容删光。
- **模板文本不去重**：高频重复的数字/标识符会逐个保留（must-keep 语义），模板化输出
  可能保留较多重复事实 token，压缩率低于普通散文。
```

</details>

#### 缺口

- 延迟、缓存占用及实际计费 Token 无对照
  **影响**：不能判定净收益与是否适合短任务
  **进一步探讨**：在同宿主以普通工具日志量实际 Token、延迟和检索次数

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 如何判断有益，怎样让恢复成本更可控？

**研究主题**：采用判断、新假设与验证

#### 完整回答

可以在需要查看公开构建日志的个人 DSH profile，先核对压缩后是否还保留定位错误必需的文件、错误顺序和版本，再从标记取样检索原文并与未开启插件的相同任务比较。当原文关键内容无法找回、任务依赖准确片段或不允许落盘原始输出时，关闭该钩子并使用归档的完整工具输出。未来可按工具范围给标记配置有效期、保留数据和恢复责任，比较现有固定缓存和逐工具策略在长任务末尾的回查成功率、响应质量及磁盘占用；如果没有改善或者作用小于配置与重取成本，就维持现状。

#### 证据与依据

**依据 1 · 源码核查**：[lib/index.js:264-278](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/index.js#L264-L278)

显式配置影响是否接入真实处理。

<details>
<summary>查看原文（15行）</summary>

```text
    if (!config.enabled || !config.ccr.enabled) return decision
    if (result.isError && !config.includeErrors) return decision
    const effectiveName = effectiveNameOf(exec)
    const effectiveArguments = effectiveArgumentsOf(exec)
    if (OWN_TOOL_NAMES.has(effectiveName)) return decision
    if (config.excludeTools.length > 0 && isGlobMatch(effectiveName, config.excludeTools)) return decision
    if (shouldSkipCompression(config, effectiveName, effectiveArguments)) return decision
    if (decision === null || typeof decision !== 'object') return decision
    if (decision.kind !== 'accept' || Object.hasOwn(decision, 'value')) return decision

    const sourceBlocks = decision.content ?? result.content
    if (!Array.isArray(sourceBlocks) || sourceBlocks.length === 0) return decision
    const textBlocks = textBlocksOf(sourceBlocks)
    const totalChars = textBlocks.reduce((total, block) => total + block.text.length, 0)
    if (totalChars < config.minChars) return decision
```

</details>

**依据 2 · 源码核查**：[lib/index.js:341-359](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/index.js#L341-L359)

回查成功与缺失并存，适合做判据。

<details>
<summary>查看原文（19行）</summary>

```text
      render: (_args, value) => {
        if (!value.found) {
          return [{ type: 'text', text: `Headroom retrieval id "${value.id}" was not found or has expired.` }]
        }
        return [{ type: 'text', text: value.content }]
      }
    },
    execute: async (args) => {
      const entry = ccrStore.get(args.id)
      if (entry === undefined) return { id: args.id, found: false }
      return {
        id: args.id,
        found: true,
        content: entry.originalText,
        toolName: entry.toolName,
        originalChars: entry.originalChars,
        compressedChars: entry.compressedChars
      }
    }
```

</details>

**依据 3 · 源码核查**：[lib/ccr.js:66-73](https://github.com/giter00/dsh-headroom/blob/ca5de630fd9a4be1b0e0f900cc3260f52052019d/lib/ccr.js#L66-L73)

默认保留参数是对照基线。

```text
export function createCcrStore(options = {}) {
  const enabled = options.enabled !== false
  const persist = enabled && options.persist !== false
  const ttlMs = Number.isFinite(options.ttlMs) && options.ttlMs > 0 ? options.ttlMs : 24 * 60 * 60 * 1000
  const maxEntries = Number.isSafeInteger(options.maxEntries) && options.maxEntries > 0 ? options.maxEntries : 2000
  const storePath = typeof options.storePath === 'string' && options.storePath.length > 0
    ? options.storePath
    : defaultStorePath()
```

#### 缺口

- 逐工具保留策略的有效期收益未验证
  **影响**：不能计为插件已有能力
  **进一步探讨**：比较同样输出和任务条件但不同约束的回查成功与效果

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

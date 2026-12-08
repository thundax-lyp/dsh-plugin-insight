# DSH Download Server

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

源码版本：[9ea169b](https://github.com/Jestions-dev/dsh-download-server/tree/9ea169bdc8cfe001b1736587272b6104633aa95b)

<!-- BEGIN META -->
[![GitHub ★ 342](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=342&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/Jestions-dev/dsh-download-server) [![npm 30d 2,641](https://img.shields.io/static/v1?label=npm+30d&message=2%2C641&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dl-server) [![最新发布 2026-12-06](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-12-06&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-dl-server)
<!-- END META -->

> **功能**：为 DSH 提供全局持久下载队列，支持分段下载、任务状态查询、暂停和恢复。

> **亮点**：让 DSH 能按任务号查一个持续运行的下载，不必将下载循环绑在当前回复；保存的状态也可在宿主重启时复核。[Q01](#research-q01)

> **主要限制**：来源校验器缺失、单流回退、目标目录权限与真实文件完整性仍有边界。不要把队列状态当作结果可信。[Q02](#research-q02)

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
  - [Q01 · 开始下载后是否占有对话，重启时又能保留什么？](#detail-section-11)
  - [Q02 · 哪些中断能继续，什么时候必须放弃临时数据并重取？](#detail-section-12)
  - [Q03 · 与单独下载器相比，何时值得把下载交给 DSH？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：给需要反复获取较大资料且希望在 DSH 继续处理文件的操作者提供后台下载任务。

在外部终端或下载器管理任务，下载结束后将文件路径和状态手工告诉 DSH。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 持久队列 | 跨回复安排下载 | 依赖 DSH 宿主存储 |
| 断点恢复 | 尝试用已保存部分继续 | 部分传输方式重新下载 |
| 摘要验证 | 对照可信发布摘要 | 必须提供正确摘要 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 宿主工具及持久域 | 是 | 调度和恢复 | 插件无法闭合入队 |
| 可信下载源及授权目标 | 是 | 取得合格文件 | 停止并检查来源与目录 |
| 可信摘要 | 完整性检查时 | 验证成品 | 传输完成不保证内容正确 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 核查授权目录和摘要 | 记录可信来源 |
| 入队 | 宿主受理并下载 | 获取任务编号 |
| 核对 | 用户查询状态与校验成品 | 不满足时停用并清理 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 宿主、磁盘和网络 | 确认目标与来源 | 成本未知 |
| 持续 | 传输和片段占用 | 看任务与摘要 | 未测吞吐 |
| 失败 | 从零重取可能重复用量 | 核对暂停与清理 | 频次未知 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 任务可恢复 | 记录与状态恢复路径 | 生产故障恢复 |
| 来源校验 | 对比验证器与可选摘要 | 未提供摘要的文件正确性 |

> **思考**：来源校验器缺失、单流回退、目标目录权限与真实文件完整性仍有边界。不要把队列状态当作结果可信。[Q02](#research-q02)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：让 DSH 能按任务号查一个持续运行的下载，不必将下载循环绑在当前回复；保存的状态也可在宿主重启时复核。[Q01](#research-q01)

明确区分来源变更、内容不匹配和一般传输失败。等待接口传回状态，调用方应读取终结值。

<a id="detail-section-5"></a>

### 1.4 主要限制

来源校验器缺失、单流回退、目标目录权限与真实文件完整性仍有边界。不要把队列状态当作结果可信。[Q02](#research-q02)

<a id="detail-section-6"></a>

### 1.5 使用建议

只在临时授权目录用已知摘要的可信文件试用，不从任务进度猜测成品正确。来源不明或反复恢复失败时回退到手工下载。[Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

源码证实持久队列和多类故障处理，未测宿主崩溃、限流和对照吞吐。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、lib/index.js、lib/queue.js、lib/tools.js、lib/engine/index.js 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：核查持久下载、固定源码的状态与校验。未执行下载、网络实验或多租户隔离相关测试。
- 下一步：用固定文件和授权目录对照一次重启恢复、一次来源改变和一次完整性失败。

**分析版本**

- **仓库**：[Jestions-dev/dsh-download-server](https://github.com/Jestions-dev/dsh-download-server)
- **版本号**：0.9.4（[固定提交 9ea169b](https://github.com/Jestions-dev/dsh-download-server/tree/9ea169bdc8cfe001b1736587272b6104633aa95b)）
- **版本日期**：2026-12-07（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

把版本身份、传输完成和可信摘要验证各自呈现，可能减少错误使用已落盘而未核验的文件。[Q03](#research-q03)

用固定文件和授权目录对照一次重启恢复、一次来源改变和一次完整性失败。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 22 | 3047 | — | — | 26349 |
| .js | source | 17 | 5130 | 3268 | 1474 | — |
| .mjs | source | 2 | 532 | 358 | 134 | — |
| .mjs | test | 30 | 6490 | 5385 | 607 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/Jestions-dev/dsh-download-server/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=2&color=737b86&logo=github)](https://github.com/Jestions-dev/dsh-download-server/issues?q=is%3Aissue+created%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z) [![近30天关闭 2](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=2&color=737b86&logo=github)](https://github.com/Jestions-dev/dsh-download-server/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-08T02%3A40%3A01.776Z..2026-12-08T02%3A40%3A01.776Z)



统计日期：2026-12-08。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：DSH 的长下载能否交给稳定宿主队列，并在重启或来源变化后仍可核对正确文件？

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 开始下载后是否占有对话，重启时又能保留什么？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

适合需要持续下载较大合法数据资料的 DSH 操作者。独立下载器原本也能后台执行；这里增加模型可管理的全局宿主队列及同工作区任务归属。工具受理得到任务号、状态与目标路径，长任务可独立查询。宿主启动先恢复持久域与队列，再注册工具。旧 running 记录会标成由宿主重启导致的暂停，满足设置时回到排队。等待工具超时也可能返回当前状态，而不是下载失败或结束。同目标和首来源的活动任务可复用已知任务，同目标不同来源报告冲突，避免混用任务状态。

#### 证据与依据

**依据 1 · 作者声明**：[README.md:5-8](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/README.md#L5-L8)

作者定位为持久下载队列。

```text
**DLS** — DSH Download Server
A persistent download queue for DeepSeek Harness.

> Downloads should not live inside a session.
```

**依据 2 · 源码核查**：[lib/index.js:97-133](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/index.js#L97-L133)

存储域、传输、引擎及宿主全局连接额度。

<details>
<summary>查看原文（37行）</summary>

```text
  try {
    mark('opening domain')
    const domain = await ctx.storageDomain.open(JobDomain)
    mark('domain open')

    // 代理：配置优先，环境变量兜底。探测与传输共用同一个 dispatcher ——
    // 只让其中一个走代理，会被误判成「远端文件被换了」。
    const proxy = createDispatcher(config)
    if (proxy.url) mark('proxy ready', `${proxy.url} (${proxy.source})${proxy.note ? ` — ${proxy.note}` : ''}`)

    const transport = new Transport({ ...config, quietAria2Missing: true, dispatcher: proxy.dispatcher }, log)
    await transport.init()
    mark('transport ready', `mode=${transport.mode}`)

    // The segmented engine is the default transfer path. aria2 stays wired as an
    // optional fallback: nothing here requires it to exist.
    // 两个包共用一个配额：任务之间的并发是全局的，不是每任务自己的事。
    const quota = new HostQuota({
      defaultLimit: config.connectionsPerJob,
      globalLimit: config.maxConnectionsTotal,
      log,
    })
    const engine = new Engine({
      root: config.partsDir || path.join(os.homedir(), '.dls', 'parts'),
      concurrency: config.connectionsPerJob,
      log,
      quota,
      dispatcher: proxy.dispatcher,
      limits: config.engineLimits,
    })
    mark('engine ready', `connections=${config.connectionsPerJob} global=${config.maxConnectionsTotal}`)

    const queue = new Queue({ domain, transport, engine, config, log })
    await queue.recover()
    mark('queue ready')

    registerTools({ ctx, queue, config })
```

</details>

**依据 3 · 源码核查**：[lib/queue.js:163-195](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/queue.js#L163-L195)

恢复上次未完成任务并安排全局调度。

<details>
<summary>查看原文（33行）</summary>

```text
  /** Reconcile persisted state with reality. Call once before serving. */
  async recover() {
    const resumable = []

    for (const [, record] of this.jobs.entries()) {
      if (record.state === 'running') {
        record.state = 'paused'
        record.pauseReason = 'host_restart'
        record.updatedAt = this.now()
        await this.jobs.put(record.id, record)
        resumable.push(record)
      } else if (record.state === 'paused' && record.pauseReason === 'host_restart') {
        // A previous shutdown may persist the pause before the process exits; such a
        // record still deserves the same resume treatment as a freshly paused one.
        resumable.push(record)
      }
    }

    if (resumable.length > 0) {
      this.log('info', `${resumable.length} job(s) interrupted by a restart -> paused(host_restart)`)
    }

    if (this.config.autoResumeOnHostRestart) {
      for (const record of resumable) {
        await this.resume(record.id, { workspace: record.ownerWorkspace, session: record.ownerSession }, { internal: true })
      }
    }

    await this.#cancelOrphans()

    this.checkpointTimer = setInterval(() => void this.#checkpointAll(), this.config.checkpointSeconds * 1000)
    this.checkpointTimer.unref?.()
    this.#schedule()
```

</details>

**依据 4 · 源码核查**：[lib/queue.js:287-314](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/queue.js#L287-L314)

同路径任务复用与冲突。

<details>
<summary>查看原文（28行）</summary>

```text
    const expanded = expandMirrors(spec.urls)
    const destPath = path.resolve(spec.destPath)
    const key = destKeyOf(destPath)

    // Two jobs writing the same path is a conflict no matter which URL each one
    // uses: aria2 would fight over the same .aria2 control file. Dedupe on the
    // destination, not on the URL — one file can legitimately have many URLs.
    const sameDest = [...this.jobs.entries()].map(([, record]) => record).filter((record) => destKeyOf(record.destPath) === key)

    const active = sameDest.find((record) => !isTerminal(record.state))
    if (active) {
      if (active.urls[0] === expanded.urls[0]) {
        this.log('info', `${active.id} reused by ${caller.session.slice(0, 8)} (same destination and source)`)
        return { ...this.#view(active), deduplicated: true }
      }
      throw new QueueError(
        'dest-in-use',
        `${destPath} is already being downloaded as ${active.id} from ${active.urls[0]}; cancel it first or choose another destination`,
      )
    }

    // A finished job for the same file is what the caller wants far more often
    // than a second download. Only reuse it while the file is still on disk —
    // a deleted file must be fetched again.
    const finished = sameDest.find((record) => record.state === 'completed' && record.urls[0] === expanded.urls[0])
    if (finished && (await fileExists(finished.destPath))) {
      this.log('info', `${finished.id} reused by ${caller.session.slice(0, 8)} (already downloaded)`)
      return { ...this.#view(finished), deduplicated: true }
```

</details>

**依据 5 · 源码核查**：[lib/tools.js:294-317](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/tools.js#L294-L317)

等待返回当前状态，超时时不假设终结。

<details>
<summary>查看原文（24行）</summary>

```text
      tools.register({
        name: 'download_wait',
        output: CANONICAL_OUTPUT,
        description:
          'Block until a job reaches a terminal state (completed / failed / canceled) or the timeout expires. ' +
          'Returns the current job view either way; check state to tell which happened.',
        parameters: {
          type: 'object',
          properties: {
            id: { type: 'string', description: 'Job id such as J#1042.' },
            timeoutSeconds: {
              type: 'number',
              description: 'How long to wait. Default 60, maximum 600.',
            },
          },
          required: ['id'],
          additionalProperties: false,
        },
        async execute(args) {
          const seconds = Math.min(Math.max(Number(args.timeoutSeconds ?? 60), 1), 600)
          try {
            const job = await queue.wait(args.id, seconds * 1000)
            return { ok: true, job }
          } catch (error) {
```

</details>

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 哪些中断能继续，什么时候必须放弃临时数据并重取？

**研究主题**：缺陷与关键质疑、依赖、兼容与流程、工程质量与复用

#### 完整回答

有明确长度和分段进度时引擎能组合片段，并利用可得的长度、ETag 和更新时间比较来源。只在两侧相应值存在时可比，等长替换仍要用可信摘要检查。来源版本改变会抛弃本轮部分数据并从零排队；可信 SHA-256 不匹配会放弃该成品，某个来源可被从本任务余下候选中排除。长度未知时用单流临时文件，失败回来的新尝试从零启动，不保证断点继续。暂停、取消等活动写操作核对任务归属，队列全局共享不代表严格的租户隔离；取消后刻意清除可续传文件。用户应在独立、可丢弃的授权目录和可信来源测试，并核对成品后才交给其他程序。

#### 证据与依据

**依据 1 · 源码核查**：[lib/engine/index.js:117-134](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/engine/index.js#L117-L134)

仅对存在的来源校验器做比较。

<details>
<summary>查看原文（18行）</summary>

```text
export function sameSource(expected, observed) {
  if (!expected) return { same: true }

  if (expected.total > 0 && observed.total > 0 && expected.total !== observed.total) {
    return { same: false, reason: `length ${expected.total} -> ${observed.total}` }
  }

  const before = normalizeEtag(expected.etag)
  const after = normalizeEtag(observed.etag)
  if (before && after && before !== after) {
    return { same: false, reason: `etag ${before} -> ${after}` }
  }

  if (expected.lastModified && observed.lastModified && expected.lastModified !== observed.lastModified) {
    return { same: false, reason: `last-modified ${expected.lastModified} -> ${observed.lastModified}` }
  }

  return { same: true }
```

</details>

**依据 2 · 源码核查**：[lib/engine/index.js:367-383](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/engine/index.js#L367-L383)

分段合并后检查声明的可信摘要。

<details>
<summary>查看原文（17行）</summary>

```text
    // ---- 拼接 ------------------------------------------------------------
    onEvent?.({ type: 'merging', done: set.doneBytes, total })
    await store.merge(destPath, set.plan, (done) => onProgress?.({ done, total, segments: set.parts.slice() }))
    report(true)

    // ---- 校验 ------------------------------------------------------------
    if (expectSha256) {
      const actual = await sha256File(destPath)
      if (actual.toLowerCase() !== expectSha256.toLowerCase()) {
        const error = new EngineError(
          'content-mismatch',
          `sha256 mismatch: expected ${expectSha256}, got ${actual}`,
          { segments: set.parts.slice() },
        )
        throw error
      }
    }
```

</details>

**依据 3 · 源码核查**：[lib/engine/index.js:564-604](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/engine/index.js#L564-L604)

未知长度的单流路径每个新尝试重建临时文件。

<details>
<summary>查看原文（41行）</summary>

```text
  /** 拿不到总长时的兜底：一路流到 `.part`，完成后改名。 */
  async #singleStream({ urls, destPath, headers, signal, onProgress, onEvent, open, dispatcher }) {
    const partPath = `${destPath}.part`
    await fs.mkdir(path.dirname(destPath), { recursive: true })
    let lastError
    for (const url of urls) {
      let handle
      try {
        await fs.rm(partPath, { force: true })
        handle = await fs.open(partPath, 'a')
        let written = 0
        const result = await this.fetchImpl({
          url,
          headers,
          start: 0,
          end: Number.MAX_SAFE_INTEGER,
          totalBytes: -1,
          signal,
          open,
          dispatcher,
          limits: this.limits,
          write: async (chunk) => {
            await handle.write(chunk)
            written += chunk.length
            onProgress?.({ done: written, total: -1, segments: [written] })
          },
          onProgress: () => {},
        })
        await handle.close()
        await fs.rename(partPath, destPath)
        onEvent?.({ type: 'completed', bytes: result.bytes, total: -1 })
        return result.bytes
      } catch (error) {
        lastError = error
        await handle?.close().catch(() => {})
        if (signal?.aborted) throw error
      }
    }
    // 全部候选都失败。单流模式的 `<dest>.part` 是这一轮自己建的（每次尝试开头都会先删），
    // 留着没有任何续传价值，只会让用户在一个失败的任务目录里看见一个 0 字节文件。
    await fs.rm(partPath, { force: true }).catch(() => {})
```

</details>

**依据 4 · 源码核查**：[lib/queue.js:942-956](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/queue.js#L942-L956)

来源变更作废旧部分数据。

<details>
<summary>查看原文（15行）</summary>

```text
    // 远端换了文件。这不是网络失败，重试同一个断点没有意义 ——
    // 旧 part 属于上一个版本，必须整份作废重下，而且不算一次失败。
    if (error?.code === 'file-changed') {
      await this.#dropPartialFiles(record)
      record.bytesCheckpoint = 0
      record.bytesTotal = -1
      record.progress = undefined
      record.validator = undefined
      record.lastError = error.message
      record.state = 'queued'
      delete record.pauseReason
      record.updatedAt = this.now()
      this.log('warn', `${id} source changed on the remote side, restarting from zero: ${error.message}`)
      await this.#persist(id, record)
      return
```

</details>

**依据 5 · 源码核查**：[lib/queue.js:986-1012](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/queue.js#L986-L1012)

内容不匹配与网络重试分开。

<details>
<summary>查看原文（27行）</summary>

```text
  async #failOnContent(id, record, error) {
    await this.#discardArtifact(record)
    record.bytesCheckpoint = 0
    record.bytesTotal = -1
    record.contentFailures = (record.contentFailures ?? 0) + 1
    record.lastError = error.message
    record.updatedAt = this.now()

    if (error.url) {
      record.badUrls = [...(record.badUrls ?? []), error.url]
      this.noteUrlContentFailure(error.url)
    }

    const left = record.urls.filter((url) => !(record.badUrls ?? []).includes(url))
    if (left.length === 0) {
      record.state = 'failed'
      record.lastError = `${error.message}; every candidate source returned the wrong bytes`
      this.log('error', `${id} failed: no candidate source produced the expected content`)
    } else {
      record.state = 'queued'
      delete record.pauseReason
      this.log(
        'warn',
        `${id} content mismatch from ${error.url ?? 'the transfer'}; restarting from zero, ${left.length} source(s) left`,
      )
    }
    await this.#persist(id, record)
```

</details>

**依据 6 · 源码核查**：[lib/queue.js:538-550](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/queue.js#L538-L550)

当前工作区和会话限制活动任务写操作。

<details>
<summary>查看原文（13行）</summary>

```text
  #writable(id, caller) {
    const record = this.#must(id)
    if (!this.#canWrite(record, caller)) {
      throw new QueueError('not-owner', `${id} belongs to another session`)
    }
    return record
  }

  /** @param {import('./types.js').JobRecord} record @param {Caller} caller */
  #canWrite(record, caller) {
    if (isTerminal(record.state)) return true
    return record.ownerWorkspace === caller.workspace && record.ownerSession === caller.session
  }
```

</details>

#### 缺口

- 未做跨会话隔离、代理兼容和宿主崩溃实测。
  **影响**：只能判断部分状态复用和保护，不能承诺生产可靠性。
  **进一步探讨**：在隔离宿主对受控文件源检查断点、目标路径权限和内容拒绝。

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 与单独下载器相比，何时值得把下载交给 DSH？

**研究主题**：效果与总成本、采用判断、新假设与验证

#### 完整回答

若一个会话经常下载多个合法资料且需要后续引用，集中受理和查询可以减少模型等待和不同终端切换；只偶发下载用独立工具很容易。用有独立发布摘要的文件，对照成熟下载器与插件重启后的成品和重复字节，记录总量、空余磁盘、恢复操作和状态判读。新设计可给任务列一条不可误解的已校验标记，明确区分传输落盘、内容校验及版本未知。若对照时代理侧反复限流、来源经常变化或文件摘要无法与可信记录对齐，停止并回到人工下载。

#### 证据与依据

**依据 1 · 源码核查**：[lib/queue.js:185-195](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/queue.js#L185-L195)

恢复策略可能产生自动下载用量。

<details>
<summary>查看原文（11行）</summary>

```text
    if (this.config.autoResumeOnHostRestart) {
      for (const record of resumable) {
        await this.resume(record.id, { workspace: record.ownerWorkspace, session: record.ownerSession }, { internal: true })
      }
    }

    await this.#cancelOrphans()

    this.checkpointTimer = setInterval(() => void this.#checkpointAll(), this.config.checkpointSeconds * 1000)
    this.checkpointTimer.unref?.()
    this.#schedule()
```

</details>

**依据 2 · 源码核查**：[lib/engine/index.js:367-391](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/engine/index.js#L367-L391)

完成前可执行可信摘要核验。

<details>
<summary>查看原文（25行）</summary>

```text
    // ---- 拼接 ------------------------------------------------------------
    onEvent?.({ type: 'merging', done: set.doneBytes, total })
    await store.merge(destPath, set.plan, (done) => onProgress?.({ done, total, segments: set.parts.slice() }))
    report(true)

    // ---- 校验 ------------------------------------------------------------
    if (expectSha256) {
      const actual = await sha256File(destPath)
      if (actual.toLowerCase() !== expectSha256.toLowerCase()) {
        const error = new EngineError(
          'content-mismatch',
          `sha256 mismatch: expected ${expectSha256}, got ${actual}`,
          { segments: set.parts.slice() },
        )
        throw error
      }
    }

    this.active.delete(jobKey)
    onEvent?.({
      type: 'completed',
      bytes: set.doneBytes,
      total,
      seconds: Math.round((Date.now() - startedAt) / 1000),
    })
```

</details>

**依据 3 · 源码核查**：[lib/queue.js:435-478](https://github.com/Jestions-dev/dsh-download-server/blob/9ea169bdc8cfe001b1736587272b6104633aa95b/lib/queue.js#L435-L478)

清理队列和临时片段是独立的空间管理。

<details>
<summary>查看原文（44行）</summary>

```text
  async cleanup(scope, caller) {
    if (!CLEANUP_SCOPES.includes(scope)) {
      throw new QueueError('bad-state', `unknown scope: ${scope}`)
    }

    const mine = [...this.jobs.entries()]
      .map(([, record]) => record)
      .filter((record) => record.ownerWorkspace === caller.workspace && record.ownerSession === caller.session)

    let removedRecords = 0
    let removedCacheFiles = 0
    let removedFiles = 0
    let freedBytes = 0
    const touch = async (file) => {
      try {
        const info = await fs.stat(file)
        await fs.rm(file, { force: true })
        return info.size
      } catch {
        return undefined
      }
    }

    if (scope === 'records' || scope === 'allWithoutFiles' || scope === 'all') {
      const removable = mine.filter((record) => isTerminal(record.state)).map((record) => record.id)
      if (removable.length > 0) {
        removedRecords = await this.jobs.deleteMany(removable)
      }
    }

    if (scope === 'cache' || scope === 'allWithoutFiles' || scope === 'all') {
      for (const record of mine) {
        for (const file of [`${record.destPath}.part`, `${record.destPath}.aria2`]) {
          const freed = await touch(file)
          if (freed !== undefined) removedCacheFiles += 1
          freedBytes += freed ?? 0
        }
        // The segmented engine keeps its pieces in a per-job directory next to
        // the destination. It is the biggest leftover of all, so it belongs here.
        const partsDir = path.join(path.dirname(record.destPath), '.dls-parts', storageKeyOf(record.id))
        const partsFreed = await dirBytes(partsDir)
        if (partsFreed !== undefined) {
          await fs.rm(partsDir, { recursive: true, force: true }).catch(() => {})
          removedCacheFiles += 1
```

</details>

#### 缺口

- 未测实际限流、吞吐和中断时重复字节。
  **影响**：不能把分段的设计推成更快或更省。
  **进一步探讨**：选受控源做普通、重启、改变来源三个同条件任务。

[返回分类](../../views/categories/INFRASTRUCTURE.md) · [返回首页](../../../README.md)

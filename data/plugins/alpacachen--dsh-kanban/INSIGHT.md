# DSH Kanban

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

源码版本：[1ef29e4](https://github.com/alpacachen/dsh-kanban/tree/1ef29e4d0e877ca3aca25dfee03830746506c46e)

<!-- BEGIN META -->
[![GitHub ★ 26](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=26&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/alpacachen/dsh-kanban) [![npm 30d 4,700](https://img.shields.io/static/v1?label=npm+30d&message=4%2C700&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@alpacachen/dsh-kanban) [![最新发布 2026-11-19](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-19&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/@alpacachen/dsh-kanban)
<!-- END META -->

> **功能**：在 DeepSeek Harness 中提供看板和工作流阶段、任务成果及人工审阅。

> **亮点**：[Q02](#research-q02) 原模型输出与持久产物用摘要关联，且保存重试与模型运行分开。

> **主要限制**：[Q03](#research-q03) 存储可读性和用户批准仍不能核实内容正确，也不意味着其他部署权限匹配。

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
  - [Q01 · 看板与工作流如何落到宿主执行？](#detail-section-11)
  - [Q02 · 阶段成功、成果保存和未知失败如何区分？](#detail-section-12)
  - [Q03 · 谁能批准，审批成功能证明什么？](#detail-section-13)
  - [Q04 · 怎样对照手工交接并发现虚假完成？](#detail-section-14)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：负责安排阶段任务的 DSH 团队可以通过看板跟踪工作，把需要重复执行的步骤交给宿主工作流。固定补丁同时插入看板与工作流两个入口。工作流加载协议和宿主执行能力，打开 profile 所属的 SQLite，接上持久会话、附件及真实工作区，然后挂审阅 API、管理工具与调度。与手工发两次提示再贴结果相比，增量主要是同一任务内的阶段身份与结果衔接。看到卡片不意味着已派出会话，须回读阶段身份和独立结果。

手动启动两个 DSH 会话，保存输出并由人确认后再发下一步。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 阶段编排 | 按任务访次连接宿主 Agent | 要求工作目录和宿主 |
| 人工审核 | 以可读附件交接 | 不能代替业务核对 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| 匹配的 DSH profile | 必要 | 提供 Agent 和会话服务 | 无法启动编排 |
| 附件服务及可写目录 | 必要 | 保存阶段结果 | 审核前拒绝读取不出成果 |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 准备 | 用户发布固定流程并在临时 profile 创建任务 | 确认目录与版本 |
| 执行 | 宿主运行阶段并保存输出 | 哈希不符停在失败或未知 |
| 复核 | 用户读取当前成果后决定 | 版本或附件不符先回查 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 首次 | 配置宿主和存储 | 建立最小流程 | 未实测 |
| 持续 | 模型运行与附件保存 | 读取并审核每阶段 | 费率未知 |
| 恢复 | 日志和文件保存 | 核对状态与再次提交 | 未知结果不能盲重试 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 阶段输出 | 比对日志输出哈希及附件 | 任务正确性未证明 |
| 用户审核 | 明确用户决定和可读性条件 | 实际越权和重启未验 |

> **思考**：[Q03](#research-q03) 存储可读性和用户批准仍不能核实内容正确，也不意味着其他部署权限匹配。

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：[Q02](#research-q02) 原模型输出与持久产物用摘要关联，且保存重试与模型运行分开。

[Q02](#research-q02) 区分执行成功、附件保存与未知终态，避免用异常推定无副作用。

<a id="detail-section-5"></a>

### 1.4 主要限制

[Q03](#research-q03) 存储可读性和用户批准仍不能核实内容正确，也不意味着其他部署权限匹配。

<a id="detail-section-6"></a>

### 1.5 使用建议

[Q04](#research-q04) 限虚构两阶段试用，要求核实实际用户与附件。

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定源码支持上述接线。运行结果、采用效果与假设仍待验证。

- 已检查：作者 README、包清单、源码路径 cordis.patch.yml、package.json、workflow/index.ts、workflow/runner.ts 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：检查固定提交中所列源码、宿主补丁及包清单。
- 下一步：仅检查固定源码。未执行目标插件、真实宿主或外部请求。用完全虚构的两阶段文档任务比较手工交接和插件。分别记录会话身份、附件可读、哈希回读、审核结果与耗时。待验证假设是并列显示原尝试、有效附件及用户决定会减少把不完整产物交接到下一阶段。若任一结果不能独立从宿主回查，或记录比手工更慢，就保留原任务协议与人工传递。

**分析版本**

- **仓库**：[alpacachen/dsh-kanban](https://github.com/alpacachen/dsh-kanban)
- **版本号**：1.13.1（[固定提交 1ef29e4](https://github.com/alpacachen/dsh-kanban/tree/1ef29e4d0e877ca3aca25dfee03830746506c46e)）
- **版本日期**：2026-11-27（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

[Q04](#research-q04) 联合展示成果摘要、实际尝试和用户决定可能减少交接误判。

仅检查固定源码。未执行目标插件、真实宿主或外部请求。用完全虚构的两阶段文档任务比较手工交接和插件。分别记录会话身份、附件可读、哈希回读、审核结果与耗时。待验证假设是并列显示原尝试、有效附件及用户决定会减少把不完整产物交接到下一阶段。若任一结果不能独立从宿主回查，或记录比手工更慢，就保留原任务协议与人工传递。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 14 | 1156 | — | — | 20772 |
| .mjs | source | 12 | 2480 | 2291 | 107 | — |
| .js | source | 3 | 8038 | 7484 | 173 | — |
| .ts | source | 27 | 6207 | 5722 | 246 | — |
| .tsx | source | 33 | 3462 | 3270 | 23 | — |
| .tsx | test | 17 | 2746 | 2582 | 5 | — |
| .ts | test | 7 | 453 | 409 | 11 | — |
| .mjs | test | 17 | 4665 | 4366 | 52 | — |

</details>

**活跃度**

[![Issue 未关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/alpacachen/dsh-kanban/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=0&color=737b86&logo=github)](https://github.com/alpacachen/dsh-kanban/issues?q=is%3Aissue+created%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z) [![近30天关闭 0](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=0&color=737b86&logo=github)](https://github.com/alpacachen/dsh-kanban/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-01T06%3A13%3A18.235Z..2026-12-01T06%3A13%3A18.235Z)



统计日期：2026-12-01。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：判断小团队能否在 DSH 组织两阶段的典型任务，并以独立可验的产物交由人审核。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 看板与工作流如何落到宿主执行？

**研究主题**：场景与需求、功能与机制、依赖、兼容与流程

#### 完整回答

负责安排阶段任务的 DSH 团队可以通过看板跟踪工作，把需要重复执行的步骤交给宿主工作流。固定补丁同时插入看板与工作流两个入口。工作流加载协议和宿主执行能力，打开 profile 所属的 SQLite，接上持久会话、附件及真实工作区，然后挂审阅 API、管理工具与调度。与手工发两次提示再贴结果相比，增量主要是同一任务内的阶段身份与结果衔接。看到卡片不意味着已派出会话，须回读阶段身份和独立结果。

#### 证据与依据

**依据 1 · 源码核查**：[cordis.patch.yml:4-8](https://github.com/alpacachen/dsh-kanban/blob/1ef29e4d0e877ca3aca25dfee03830746506c46e/cordis.patch.yml#L4-L8)

装载两入口。

```text
- insert:
    - id: dsh-kanban
      name: "@alpacachen/dsh-kanban"
    - id: dsh-kanban-workflow
      name: "@alpacachen/dsh-kanban/workflow"
```

**依据 2 · 源码核查**：[package.json:6-17](https://github.com/alpacachen/dsh-kanban/blob/1ef29e4d0e877ca3aca25dfee03830746506c46e/package.json#L6-L17)

宿主范围与客户端、工作流出口。

<details>
<summary>查看原文（12行）</summary>

```text
  "engines": {
    "dsh": "0.2.2-rc.5"
  },
  "main": "index.js",
  "exports": {
    ".": "./index.js",
    "./client": "./lib/client.js",
    "./workflow": "./workflow/index.js",
    "./workflow/locale/*.json": "./workflow/locale/*.json",
    "./workflow/icon": "./image.png",
    "./cordis.patch.yml": "./cordis.patch.yml",
    "./package.json": "./package.json"
```

</details>

**依据 3 · 源码核查**：[workflow/index.ts:315-355](https://github.com/alpacachen/dsh-kanban/blob/1ef29e4d0e877ca3aca25dfee03830746506c46e/workflow/index.ts#L315-L355)

持久化、执行器、网关和卸载接线。

<details>
<summary>查看原文（41行）</summary>

```text
export async function apply(ctx) {
  const runtimeRequire = createRequire(ctx.profileContext.installAnchor)
  const protocol = await import(pathToFileURL(runtimeRequire.resolve('@deepseek-ai/dsh-typert-protocol')).href)
  // Keep the deployed store path; this upgrade must not strand existing Tasks.
  const store = openWorkflowStore(join(ctx.profileContext.dir, 'workflow-poc', 'workflow.sqlite'))
  let executor, runner, scheduler, apiFiber, removeTools
  let closing = false
  const assertOpen = () => { if (closing) fail('WF_STOPPING', '工作流正在停止，请准备就绪后重试。') }
  const cleanup = async () => {
    closing = true
    removeTools?.()
    await apiFiber?.dispose()
    await scheduler?.dispose()
    if (runner) await runner.dispose()
    else await executor?.dispose()
    store.close()
  }
  try {
    const { assistantStreamFirstTokenTime } = await import(pathToFileURL(runtimeRequire.resolve('@deepseek-ai/dsh-llm')).href)
    const { installModelSelection } = await import(pathToFileURL(runtimeRequire.resolve('@deepseek-ai/dsh-agent')).href)
    executor = createDshExecutor(ctx, { installModelSelection })
    runner = createWorkflowRunner({ store, executor, attachments: ctx.attachments, workspaceRegistry: ctx.workspaceRegistry,
      onError: error => console.warn('Workflow:', (error as { code?: string })?.code ?? 'WF_INTERNAL') })
    const core = createWorkflowCore({ store, runner, attachments: ctx.attachments, workspaceRegistry: ctx.workspaceRegistry,
      readSessionLog: (id, signal) => readPersistedSession(ctx.sessionPersistence, id, signal), firstTokenTime: assistantStreamFirstTokenTime,
      reconcileNative: (attempt, commit, options) => withStoppedNativeExecution(ctx, attempt, commit, options),
      currentModel: () => { try { return ctx.agentDefaultModel.currentSelection() } catch { return null } },
      modelInfoFor: (selection, signal) => ctx.llm.resolveModelInfo(selection.provider, selection.model, signal),
      profileDir: ctx.profileContext.dir, assertOpen, onScheduleChange: () => scheduler.wake() })
    scheduler = createWorkflowScheduler({ store, createTask: core.createTask,
      onError: error => console.warn('Workflow schedule:', error?.code ?? 'WF_INTERNAL') })
    await runner.start()
    apiFiber = mountWorkflowReviewApi(ctx, core, protocol)
    await apiFiber
    removeTools = mountWorkflowManagementTools(ctx, core)
    scheduler.start()
    return cleanup
  } catch (error) {
    await cleanup()
    throw error
  }
```

</details>

#### 缺口

- 未运行已发布包
  **影响**：不知道版本依赖是否在真实宿主可用
  **进一步探讨**：仅用可丢弃 profile 核对宿主服务和阶段记录

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 阶段成功、成果保存和未知失败如何区分？

**研究主题**：功能与机制、工程质量与复用、贡献与相对优势

#### 完整回答

执行器回传文本及证据，空文本被拒。保存前计算字节摘要，与证据中的实际输出摘要比较。附件存储返回的内容标识与长度也需一致，随后保存阶段结果。代码把保存结果与模型运行区分，重试保存不要求再运行模型。错误路径按是否有静止状态证据区分取消、失败与未知，缺证据不应逆推出没运行。与手工将聊天文本粘进表格相比，这提供可回读的字节一致性，但不能证明输出事实正确。

#### 证据与依据

**依据 1 · 源码核查**：[workflow/runner.ts:185-213](https://github.com/alpacachen/dsh-kanban/blob/1ef29e4d0e877ca3aca25dfee03830746506c46e/workflow/runner.ts#L185-L213)

校验输出、存储及状态分开。

<details>
<summary>查看原文（29行）</summary>

```text
        },
      })
      evidence = result.evidence
      if (typeof result.text !== 'string' || !result.text.trim()) throw failure('WF_OUTPUT_EMPTY', 'The stage returned no textual result.')
      const data = Buffer.from(result.text, 'utf8')
      const hash = digest(data)
      if (evidence?.outputSha256 !== hash) throw failure('WF_OUTPUT_MISMATCH', 'The result does not match the persisted model output.')
      settlement = { attemptId: attempt.id, ownerToken: attempt.ownerToken, outcome: 'succeeded', evidence }
      prepare = async () => {
        // Save bytes before committing their reference. Retrying storage never reruns the model.
        if (!settlement.artifact) {
          const ref = await attachments.saveFile({ data, name: `workflow-${attempt.id}.txt` })
          if (ref.attachmentId !== `sha256:${hash}` || ref.bytes !== data.length) throw failure('WF_ARTIFACT_INVALID', 'Attachment storage returned a mismatched reference.')
          settlement.artifact = { snapshotRef: JSON.stringify(ref), contentHash: hash, byteLength: data.length,
            label: task.currentStage.title, mediaType: 'text/plain; charset=utf-8' }
        }
        await saveStageResult(task, attempt.id, result.text)
      }
    } catch (error) {
      evidence ??= error?.evidence
      if (!dispatched) {
        evidence = { kind: 'workflow-preflight', attemptId: attempt.id, sessionId: attempt.sessionId, requestId: attempt.requestId,
          completed: false, flushConfirmed: false, toolInvocationCount: 0, quiescent: true, ownedJobCount: 0 }
      }
      const outcome = evidence?.quiescent === true
        ? (signal.aborted || error?.outcome === 'cancelled' ? 'cancelled' : 'failed')
        : 'unknown'
      settlement = { attemptId: attempt.id, ownerToken: attempt.ownerToken, outcome, evidence,
        error: { code: error?.code ?? 'WF_EXECUTION_UNKNOWN', message: EXECUTION_FAILURE_MESSAGES[error?.code] ?? '本阶段未能完成，请查看阶段会话核对原因；不会自动重新执行。' } }
```

</details>

**依据 2 · 源码核查**：[workflow/runner.ts:29-49](https://github.com/alpacachen/dsh-kanban/blob/1ef29e4d0e877ca3aca25dfee03830746506c46e/workflow/runner.ts#L29-L49)

回读附件验证长度与哈希。

<details>
<summary>查看原文（21行）</summary>

```text
export async function readArtifactText(attachments, artifact) {
  if (artifact.mediaType !== 'text/plain; charset=utf-8' || !Number.isSafeInteger(artifact.byteLength) || artifact.byteLength < 0) {
    throw failure('WF_ARTIFACT_INVALID', 'The report manifest is invalid.')
  }
  let ref
  try { ref = JSON.parse(artifact.snapshotRef) } catch {
    throw failure('WF_ARTIFACT_INVALID', 'The saved artifact reference is invalid.')
  }
  if (ref?.attachmentId !== `sha256:${artifact.contentHash}` || ref.bytes !== artifact.byteLength || typeof ref.name !== 'string') {
    throw failure('WF_ARTIFACT_INVALID', 'The artifact reference does not match its manifest.')
  }
  const chunks: Buffer[] = []
  let size = 0
  for await (const chunk of attachments.readFileStream(ref)) {
    size += chunk.byteLength
    if (size > artifact.byteLength) throw failure('WF_ARTIFACT_INVALID', 'The saved artifact exceeds its declared size.')
    chunks.push(Buffer.from(chunk))
  }
  const bytes = Buffer.concat(chunks)
  if (size !== artifact.byteLength || digest(bytes) !== artifact.contentHash) {
    throw failure('WF_ARTIFACT_INVALID', 'The saved artifact failed its integrity check.')
```

</details>

#### 缺口

- 未知状态的真实恢复未复现
  **影响**：失败后可能误判阶段外部作用
  **进一步探讨**：用无副作用阶段制造一次附件不可读并核对终态

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 谁能批准，审批成功能证明什么？

**研究主题**：缺陷与关键质疑、效果与总成本、工程质量与复用

#### 完整回答

核心审核要求 actor 为 user。当前 revision 和 reviewId 匹配且申请通过时，先回读有效附件；失读拒绝批准，再调用存储决定并唤醒运行器。它给当前可读产物设门槛，却没有自动评价内容好坏，不能代表客观质量或跨部署权限。首次需配置宿主与项目目录和流程，持续有人检查阶段产物、状态及模型费用，恢复时应保留阶段日志及附件。仅核源码，尚不能量化模型时间和外部资源。

#### 证据与依据

**依据 1 · 源码核查**：[workflow/index.ts:230-241](https://github.com/alpacachen/dsh-kanban/blob/1ef29e4d0e877ca3aca25dfee03830746506c46e/workflow/index.ts#L230-L241)

用户角色与附件回读条件。

<details>
<summary>查看原文（12行）</summary>

```text
    async decideReview(request, actor) {
      assertOpen()
      if (actor?.kind !== 'user') fail('WF_HUMAN_REQUIRED', '审核决定必须由用户在工作流页面确认。')
      const before = store.getTask(request.taskId)
      if (request.decision === 'approved' && before.revision === request.expectedRevision && before.review?.id === request.reviewId) {
        try { await Promise.all(before.effectiveArtifacts.map(artifact => readArtifactText(attachments, artifact))) }
        catch { fail('WF_ARTIFACT_UNAVAILABLE', '审核成果无法读取，不能批准。请先检查附件存储。') }
      }
      assertOpen()
      const task = store.decideReview(request, actor)
      void runner.kick()
      return viewTask(task)
```

</details>

**依据 2 · 源码核查**：[workflow/index.ts:323-330](https://github.com/alpacachen/dsh-kanban/blob/1ef29e4d0e877ca3aca25dfee03830746506c46e/workflow/index.ts#L323-L330)

清理 API、调度器、执行器和存储。

```text
  const cleanup = async () => {
    closing = true
    removeTools?.()
    await apiFiber?.dispose()
    await scheduler?.dispose()
    if (runner) await runner.dispose()
    else await executor?.dispose()
    store.close()
```

#### 缺口

- 未验证当前 Web 请求与实际身份
  **影响**：不能用于多人权限保证
  **进一步探讨**：在受控 profile 核对拥有测试任务的用户和不同生命周期状态

<a id="research-q04"></a>

<a id="detail-section-14"></a>

### Q04 · 怎样对照手工交接并发现虚假完成？

**研究主题**：新假设与验证、采用判断

#### 完整回答

用完全虚构的两阶段文档任务比较手工交接和插件。分别记录会话身份、附件可读、哈希回读、审核结果与耗时。待验证假设是并列显示原尝试、有效附件及用户决定会减少把不完整产物交接到下一阶段。若任一结果不能独立从宿主回查，或记录比手工更慢，就保留原任务协议与人工传递。

#### 证据与依据

**依据 1 · 源码核查**：[workflow/index.ts:49-78](https://github.com/alpacachen/dsh-kanban/blob/1ef29e4d0e877ca3aca25dfee03830746506c46e/workflow/index.ts#L49-L78)

任务投影含成果、历史与审核可用状态。

<details>
<summary>查看原文（30行）</summary>

```text
export async function publicTask(task, attachments, { includeOutputText = true, executing = false } = {}) {
  const outputs = await Promise.all(task.effectiveArtifacts.map(async artifact => {
    const metadata = artifactMetadata(task, artifact)
    if (!includeOutputText) return metadata
    try { return { ...metadata, text: await readArtifactText(attachments, artifact), unavailable: false } }
    catch { return { ...metadata, text: '', unavailable: true } }
  }))
  const attention = task.attention ? { ...(task.attention.code === undefined ? {} : { code: task.attention.code }),
    message: task.attention.message ?? (task.canRetry
      ? '本阶段未能完成，原输入和上游成果已保留。修复原因后可重试此阶段。'
      : '上次执行尚未确认停止。为避免重复操作，不能直接重试；请先核对执行记录和项目中的实际改动。') } : null
  return { ...taskSummary(task), input: task.input, attention,
    executionModel: executionModel(task.currentStage?.modelSelection ?? task.executionConfig?.modelSelection),
    stages: task.definition.stages.map(({ id, title, kind, prompt, returnStageId, modelSelection }) => ({ id, title, kind,
      ...(prompt === undefined ? {} : { prompt }), ...(returnStageId === undefined ? {} : { returnStageId }),
      ...(modelSelection ? { modelSelection: executionModel(modelSelection) } : {}) })),
    currentStageId: task.currentStage.id, outputs, feedback: task.feedback,
    canReview: task.state === 'waiting_review' && outputs.length > 0 && outputs.every(item => !item.unavailable),
    canReconcile: !executing && ['running', 'needs_attention', 'terminating'].includes(task.state) && task.attempts.some(attempt =>
      attempt.quiescedAt == null && (attempt.state === 'unknown' && attempt.executorSnapshot.stopPolicy === PROCESS_POLICY
        || ['prepared', 'running', 'unknown'].includes(attempt.state) && attempt.executorSnapshot.policy === NATIVE_POLICY)),
    review: task.review ? { id: task.review.id, subjectHash: task.review.subjectHash,
      returnStageId: task.review.returnStageId, requestedAt: task.review.requestedAt } : null,
    visits: task.visits.map(({ id, stageId, outcome, openedAt, closedAt }) => ({ id, stageId, state: outcome, startedAt: openedAt, finishedAt: closedAt })),
    attempts: task.attempts.map(attempt => ({ id: attempt.id, sessionId: attempt.sessionId,
      stageId: task.visits.find(visit => visit.id === attempt.visitId)?.stageId ?? '', state: attempt.state,
      startedAt: attempt.createdAt, finishedAt: attempt.settledAt, quiescedAt: attempt.quiescedAt,
      error: attempt.error ? `${attempt.error.code ?? 'WF_EXECUTION_FAILED'}: ${attempt.error.message ?? '执行未完成'}` : null })),
    artifactHistory: task.artifacts.map(artifact => artifactMetadata(task, artifact)),
    reviews: task.reviews.map(({ id, visitId, state, feedback, subject, requestedAt, decidedAt }) => ({ id, stageId: task.visits.find(visit => visit.id === visitId)?.stageId ?? '', state, feedback, artifactIds: subject.artifactIds, requestedAt, decidedAt })),
```

</details>

#### 缺口

- 没有同任务对照结果
  **影响**：不宜声称降低流程成本
  **进一步探讨**：比较合格产物、错派次数、模型及用户总投入

[返回分类](../../views/categories/SOFTWARE-DELIVERY.md) · [返回首页](../../../README.md)

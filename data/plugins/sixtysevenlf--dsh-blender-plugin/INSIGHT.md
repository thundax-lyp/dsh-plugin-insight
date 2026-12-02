# DSH Blender 作业和验收

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)

源码版本：[96b2e08](https://github.com/sixtysevenlf/dsh-blender-plugin/tree/96b2e08fec84d142dab816c5665e83de5d7194fa)

<!-- BEGIN META -->
[![GitHub ★ 2,385](https://img.shields.io/static/v1?label=GitHub+%E2%98%85&message=2%2C385&color=9a742f&logo=github&style=flat&labelColor=555555&logoColor=white)](https://github.com/sixtysevenlf/dsh-blender-plugin) [![npm 30d 16,134](https://img.shields.io/static/v1?label=npm+30d&message=16%2C134&color=4f769b&logo=npm&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blender-plugin) [![最新发布 2026-11-05](https://img.shields.io/static/v1?label=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83&message=2026-11-05&color=557c63&style=flat&labelColor=555555&logoColor=white)](https://www.npmjs.com/package/dsh-blender-plugin)
<!-- END META -->

> **功能**：在 DSH 会话调用 Blender 观察、长作业与验收。

> **亮点**：保留单会话的作业与观察入口，并统一新版作业状态。[Q01](#research-q01) [Q02](#research-q02)

> **主要限制**：取消与产物停止、质量门通过是不同的可核状态。[Q02](#research-q02) [Q03](#research-q03)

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
  - [Q01 · 六工具怎样接入我的 Blender 作业？](#detail-section-11)
  - [Q02 · 新版 wait、cancel 与授权的含义是什么？](#detail-section-12)
  - [Q03 · 哪种试用能识别未过门的产物？](#detail-section-13)

<a id="detail-section-1"></a>

## 1 插件分析

<a id="detail-section-2"></a>

### 1.1 用途与适用场景

> **用途**：需要反复核场景预览及交付状态的 Blender 用户

直接在 Blender 执行并手工记录输出。

<a id="detail-section-3"></a>

### 1.2 能力、流程与成本

#### 能力

| 能力 | 主要用途 | 使用条件与边界 |
| --- | --- | --- |
| 作业 | 执行并取得状态 | 需匹配 Gateway 与 Blender |
| 验收 | 核已检查和降级条件 | 需正确门规则 |

#### 启动与依赖

| 依赖或条件 | 是否必需 | 用途 | 缺失或不满足时 |
| --- | --- | --- | --- |
| DSH 与匹配 Blender 环境 | 必需 | 作业和观察 | 回原 Blender |

#### 启动步骤

| 步骤 | 执行者与动作 | 成功判据或失败处理 |
| --- | --- | --- |
| 试验 | 公开可丢弃副本 | 返回状态和实际文件一致 |
| 对照 | 按缺陷样例检查 | 覆盖与收据可核 |

#### 成本

| 阶段 | 现金与资源成本 | 人工与时间投入 | 已知条件与未知项 |
| --- | --- | --- | --- |
| 试用 | Blender 及本地输出 | 核依赖、渲染和停止 | 未实测 |

#### 效果

| 效果项 | 当前证据支持 | 尚不能确定 |
| --- | --- | --- |
| 作业 | 统一状态可查 | 执行退出未测 |
| 验收 | 清晰覆盖项和判定 | 质量需现场对照 |

> **思考**：取消与产物停止、质量门通过是不同的可核状态。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-4"></a>

### 1.3 工程亮点

> **亮点**：保留单会话的作业与观察入口，并统一新版作业状态。[Q01](#research-q01) [Q02](#research-q02)

六工具经宿主装配，统一队列提供长作业状态及授权，场景门提供覆盖与判定。

<a id="detail-section-5"></a>

### 1.4 主要限制

取消与产物停止、质量门通过是不同的可核状态。[Q02](#research-q02) [Q03](#research-q03)

<a id="detail-section-6"></a>

### 1.5 使用建议

反复处理 Blender 场景的 DSH 用户可以先用副本验证短作业。相比在原界面记每一轮运行，工具把作业状态、观察和验收回执留在会话。若输出、状态或门规则无法核对，就回原 Blender 和场景副本。 [Q03](#research-q03)

<a id="detail-section-7"></a>

### 1.6 核查说明与分析版本

**核查状态**：已检查源码。

固定版本源码核查。现场运行、耗时、服务和成本未验证。

- 已检查：作者 README、包清单、源码路径 package.json、cordis.patch.yml、src/plugin.ts、src/tools/index.ts、src/tools/run/execute.ts、runtime/services/jobs/surface.ts、runtime/services/jobs/queue.ts、blender/python/dsh_blender_runtime/core/gate_impl/run.py 及固定范围 inventory；组件：仓库根。抽读不冒充完整审计，来源和原文嵌入正式快照时保留。
- 未执行：插件安装、目标代码与测试、真实宿主及模型任务。源码存在不等于运行通过。
- 边界：仅研究固定组件与已引证的直接依赖。
- 下一步：保留场景副本和独立输出。用已知缺陷样例比较 DSH 门结果与 Blender 人工检查，逐项核覆盖、跳过、降级和最终判定。门回执只有 pass 时 ok；检查没跑则不归通过。对长任务额外核取消后执行端停止和输出稳定。若出现错状态或证据缺失，就回原 Blender 和场景副本。

**分析版本**

- **仓库**：[sixtysevenlf/dsh-blender-plugin](https://github.com/sixtysevenlf/dsh-blender-plugin)
- **版本号**：3.1.0-alpha.1（[固定提交 96b2e08](https://github.com/sixtysevenlf/dsh-blender-plugin/tree/96b2e08fec84d142dab816c5665e83de5d7194fa)）
- **版本日期**：2026-12-02（固定提交日期，北京时间；不是包发布日期）

<a id="detail-section-8"></a>

## 2 未来设计假设（未验证）

<a id="innovation"></a>

双验收模式可比状态与实际产物的一致性。[Q03](#research-q03)

保留场景副本和独立输出。用已知缺陷样例比较 DSH 门结果与 Blender 人工检查，逐项核覆盖、跳过、降级和最终判定。门回执只有 pass 时 ok；检查没跑则不归通过。对长任务额外核取消后执行端停止和输出稳定。若出现错状态或证据缺失，就回原 Blender 和场景副本。

<a id="detail-section-9"></a>

## 3 辅助信息

<details>
<summary>工程统计</summary>

仅统计 Markdown 和指定的 JavaScript／TypeScript 扩展名；Python 等其他语言不纳入，表格不代表全语言代码规模。

| 扩展名 | 范围 | 文件数 | 总行 | 代码行 | 注释行 | 字数 |
|---|---|---:|---:|---:|---:|---:|
| .md | source | 192 | 30714 | — | — | 560010 |
| .md | example | 2 | 67 | — | — | 807 |
| .mjs | source | 60 | 15792 | 13247 | 1845 | — |
| .ts | source | 310 | 49536 | 43381 | 3705 | — |
| .js | source | 1 | 3578 | 3254 | 197 | — |
| .md | test | 3 | 576 | — | — | 22309 |
| .ts | test | 226 | 37743 | 33932 | 1100 | — |
| .mjs | test | 16 | 5161 | 4578 | 318 | — |

</details>

**活跃度**

[![Issue 未关闭 16](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=Issue+%E6%9C%AA%E5%85%B3%E9%97%AD&message=16&color=737b86&logo=github)](https://github.com/sixtysevenlf/dsh-blender-plugin/issues?q=is%3Aissue+is%3Aopen) [![近30天新建 20](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E6%96%B0%E5%BB%BA&message=20&color=737b86&logo=github)](https://github.com/sixtysevenlf/dsh-blender-plugin/issues?q=is%3Aissue+created%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z) [![近30天关闭 7](https://img.shields.io/static/v1?style=flat&labelColor=555555&logoColor=white&label=%E8%BF%9130%E5%A4%A9%E5%85%B3%E9%97%AD&message=7&color=737b86&logo=github)](https://github.com/sixtysevenlf/dsh-blender-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A2026-11-02T06%3A20%3A43.774Z..2026-12-02T06%3A20%3A43.774Z)



统计日期：2026-12-02。

<a id="detail-section-10"></a>

## 4 研究问题与完整回答

**插件研究总目标**：在 DSH 会话调用 Blender 观察、长作业与验收。

<a id="research-q01"></a>

<a id="detail-section-11"></a>

### Q01 · 六工具怎样接入我的 Blender 作业？

**研究主题**：场景与需求、功能与机制、贡献与相对优势

#### 完整回答

在已有 Blender 场景上重复执行检查和预览时，DSH 用户可从同一会话提交长作业、读取状态和观察图像。仍是六个产品面，旧名字提示迁移；Host 检查后将长作业发给 Gateway。新版统一作业队列，对用户最重要的是把提交回执与最终结果分开。图像仍应与场景和独立观察核对。

#### 证据与依据

**依据 1 · 源码核查**：[src/plugin.ts:167-184](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/96b2e08fec84d142dab816c5665e83de5d7194fa/src/plugin.ts#L167-L184)

宿主检查并有降级诊断。

<details>
<summary>查看原文（18行）</summary>

```text
export function apply(ctx: HostContext, config: Config): void {
  // v2.2.0：随包 skill 自动注册（可选能力；失败不影响工具面）。
  // 放在 degraded 分支之前 —— 即使 schemastery 解析失败、工具降级，技能内容也仍然可用。
  registerBundledSkill(ctx)
  // 3.2：即使 schemastery 不可用也要把用户设置交给网关子进程。
  applyPluginSettings(config)
  // home 是唯一持久数据根：先在 apply() 里幂等创建。失败时带结构化
  // home_unwritable（doctor 的 config.home.layout 读同一结果），需要写盘的
  // 子系统各自跳过，而不是逐个炸。
  const homeLayout = ensureHostHomeLayout()
  if (!homeLayout.ok) {
    console.warn('[dsh-blender] home_unwritable: ' + JSON.stringify(homeLayout.error))
  }

  // v1.0.1（issue #10）：解析失败 ⇒ 降级但不消失（见 registerSchemaDiagnostic）。
  if (!z) {
    registerSchemaDiagnostic(ctx)
    return
```

</details>

**依据 2 · 源码核查**：[src/tools/index.ts:11-23](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/96b2e08fec84d142dab816c5665e83de5d7194fa/src/tools/index.ts#L11-L23)

六工具实际注册与旧名迁移。

<details>
<summary>查看原文（13行）</summary>

```text
export function registerTools(ctx: HostContext, port: number): void {
  // 会话 → 算子 → 执行 → 观察 → 作业 → 只读检查
  registerSession(ctx, port)
  registerOp(ctx, port)
  registerPy(ctx, port)
  registerSee(ctx, port)
  registerRun(ctx, port)
  registerInspect(ctx, port)
  // 旧工具名不再注册；预执行 guard 把 UNKNOWN_TOOL 变成「改用哪个工具」的提示。
  ctx.effect(
    () => ctx.tools.guard((exec) => legacyToolHint(exec.name)),
    'dsh-blender-plugin: legacy-tool-migration-hint',
  )
```

</details>

**依据 3 · 源码核查**：[src/tools/run/execute.ts:188-212](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/96b2e08fec84d142dab816c5665e83de5d7194fa/src/tools/run/execute.ts#L188-L212)

检查宿主、提交长作业并返回结果。

<details>
<summary>查看原文（25行）</summary>

```text
export async function executeRun(port: number, args: Record<string, unknown>): Promise<unknown> {
  const action = text(args.action).trim() || (present(args.kind) ? 'submit' : 'list')
  if (action === 'help') return { text: runHelp() }
  if (!TOOL_ACTION_SETS.blender_run.includes(action))
    return toolError(
      'invalid_params',
      '未知 blender_run action：' + action,
      '可用：' + TOOL_ACTION_SETS.blender_run.join(' | '),
    )
  if (!(await ensureBackend(port)))
    return toolError(
      'gateway_unreachable',
      'Gateway 不可用（127.0.0.1:' + String(port) + '）',
      BACKEND_HINT,
    )
  if (action === 'tune') return tune(port, args)

  if (action === 'submit') {
    const built = submitPayload(args)
    if (typeof built === 'string')
      return toolError('invalid_params', built, 'action=help 查看 render/headless 参数')
    const body = await postQueue(port, built, 60000)
    if (body.ok !== true) return failureOf(body, action)
    return { text: formatSubmit(body.job as Record<string, unknown>) }
  }
```

</details>

**依据 4 · 源码核查**：[runtime/services/jobs/surface.ts:41-56](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/96b2e08fec84d142dab816c5665e83de5d7194fa/runtime/services/jobs/surface.ts#L41-L56)

服务端启动回执与状态读取。

<details>
<summary>查看原文（16行）</summary>

```text
    const op = String(payload.op || 'list')
    const echoed = inputOp || op
    try {
      if (op === 'start') {
        const params = { ...payload }
        delete params.op
        delete params.inputOp
        delete params.surface
        const job = this.queue.submit(caller, params)
        return { ok: true, op: echoed, job }
      }
      if (op === 'status') {
        const job = this.queue.status(caller, String(payload.id || ''))
        return job
          ? { ok: true, op: echoed, job }
          : { ok: false, op: echoed, code: 'queue_unknown_job' }
```

</details>

#### 缺口

- GUI 和无头模式均未运行
  **影响**：同场景预览的质量不能直接推断
  **进一步探讨**：以小场景对照原 Blender 界面、作业号和实际输出

<a id="research-q02"></a>

<a id="detail-section-12"></a>

### Q02 · 新版 wait、cancel 与授权的含义是什么？

**研究主题**：工程质量与复用、缺陷与关键质疑、依赖、兼容与流程

#### 完整回答

此前报告的旧队列授权差别在新版已改变。固定 wait 每次查记录时执行状态授权，独立预算超时只返回 waitTimedOut 和当前快照。cancel 先验证权限，旧账本只读，终结作业回复 alreadyFinished；活动状态交由统一 store 更新并清理本地运行记录。收到 canceled 无法代替确认执行端停止和文件不再变化。

#### 证据与依据

**依据 1 · 源码核查**：[runtime/services/jobs/queue.ts:549-569](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/96b2e08fec84d142dab816c5665e83de5d7194fa/runtime/services/jobs/queue.ts#L549-L569)

wait 的状态授权和超时。

<details>
<summary>查看原文（21行）</summary>

```text
  async wait(
    caller: CallerIdentity,
    id: string,
    timeoutMs = WAIT_DEFAULT_MS,
  ): Promise<Record<string, unknown>> {
    const budget = Math.max(1000, Math.min(WAIT_MAX_MS, Number(timeoutMs) || WAIT_DEFAULT_MS))
    const t0 = Date.now()
    for (;;) {
      const job = this.store.get(id)
      if (!job)
        throw new QueueError(
          queueFailure(
            'queue_unknown_job',
            'No job has id ' + id,
            'Call op=list and use an existing jobId.',
          ),
        )
      this.authorize(caller, job, 'status')
      if (terminalOf(job.state)) return { job, waitedMs: Date.now() - t0, waitTimedOut: false }
      if (Date.now() - t0 >= budget) return { job, waitedMs: Date.now() - t0, waitTimedOut: true }
      await new Promise<void>((resolve) => setTimeout(resolve, 100))
```

</details>

**依据 2 · 源码核查**：[runtime/services/jobs/queue.ts:595-626](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/96b2e08fec84d142dab816c5665e83de5d7194fa/runtime/services/jobs/queue.ts#L595-L626)

授权、旧账本只读和统一取消。

<details>
<summary>查看原文（32行）</summary>

```text
  async cancel(caller: CallerIdentity, id: string): Promise<CancelResult> {
    const before = this.store.get(id)
    if (!before)
      throw new QueueError(
        queueFailure(
          'queue_unknown_job',
          'No job has id ' + id,
          'Call op=list and use an existing jobId.',
        ),
      )
    this.authorize(caller, before, 'cancel')
    if (before.readOnly)
      throw new QueueError(
        queueFailure(
          'job_read_only',
          'Job ' + id + ' came from the legacy ledger and is read-only.',
          'Use status, collect, or list; legacy rows cannot be canceled.',
        ),
      )
    if (terminalOf(before.state)) return { job: before, canceled: false, alreadyFinished: true }
    this.canceling.add(id)
    try {
      const job = await this.store.cancel(id, caller)
      this.discardRuntime(job)
      return {
        job,
        canceled: job.state === 'canceled',
        alreadyFinished: false,
      }
    } finally {
      this.canceling.delete(id)
    }
```

</details>

**依据 3 · 源码核查**：[runtime/services/jobs/surface.ts:58-79](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/96b2e08fec84d142dab816c5665e83de5d7194fa/runtime/services/jobs/surface.ts#L58-L79)

实际回执转接。

<details>
<summary>查看原文（22行）</summary>

```text
      if (op === 'wait')
        return {
          ok: true,
          op: echoed,
          ...(await this.queue.wait(
            caller,
            String(payload.id || ''),
            Number(payload.timeout_ms) || 120000,
          )),
        }
      if (op === 'collect')
        return {
          ok: true,
          op: echoed,
          ...this.queue.collect(caller, String(payload.id || ''), Number(payload.tail) || 4000),
        }
      if (op === 'cancel') {
        const result = (await this.queue.cancel(caller, String(payload.id || ''))) as Record<
          string,
          unknown
        >
        return { ok: true, op: echoed, ...result }
```

</details>

#### 缺口

- 进程停止及调用端实际隔离未实测
  **影响**：队列终态仍可能与设备或文件实际状态不同
  **进一步探讨**：用离线作业替身核无权查询、等待到期和取消后文件稳定性

<a id="research-q03"></a>

<a id="detail-section-13"></a>

### Q03 · 哪种试用能识别未过门的产物？

**研究主题**：采用判断、效果与总成本、新假设与验证

#### 完整回答

保留场景副本和独立输出。用已知缺陷样例比较 DSH 门结果与 Blender 人工检查，逐项核覆盖、跳过、降级和最终判定。门回执只有 pass 时 ok；检查没跑则不归通过。对长任务额外核取消后执行端停止和输出稳定。若出现错状态或证据缺失，就回原 Blender 和场景副本。

#### 证据与依据

**依据 1 · 源码核查**：[blender/python/dsh_blender_runtime/core/gate_impl/run.py:155-177](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/96b2e08fec84d142dab816c5665e83de5d7194fa/blender/python/dsh_blender_runtime/core/gate_impl/run.py#L155-L177)

独立三态及覆盖。

<details>
<summary>查看原文（23行）</summary>

```text
    """三态汇总回执（verdict/coverage/skipped_note/overrides）。"""
    states = [r.get("state") for r in rows]
    verdict = _aggregate(states)
    _checked = [r["id"] for r in rows if r.get("state") in ("pass", "fail", "degraded", "error")]
    _skipped = [r["id"] for r in rows if r.get("state") == "skipped"]
    payload = {"ok": verdict == "pass", "verdict": verdict, "name": sp["name"], "units": sp["units"],
               "tolerance_mm": sp["tolerance_mm"], "spec_source": src, "spec_md5": md5,
               "gates": rows, "ran": len(rows), "total": len(sp["gates"]),
               "failed": [r["id"] for r in rows if r.get("state") in ("fail", "error")],
               "degraded": [r["id"] for r in rows if r.get("state") == "degraded"],
               # v0.9.6+ v3：跳过的门必须看得见，而且**会把顶层压成 degraded**
               # （skipped ≠ 通过；只有每门都真跑过且都过才 pass）
               "skipped": _skipped,
               "coverage": {"gates": len(sp["gates"]), "checked": len(_checked), "skipped": len(_skipped),
                            "all_gates_ran": not _skipped, "checked_ids": _checked, "skipped_ids": _skipped},
               "ms": int((time.time() - t0) * 1000),
               "note": "顶层永远读 verdict（三态）；ok 只在 pass 时为 true —— 任一门 degraded **或 skipped** ⇒"
                       "顶层 degraded（fail 优先）：跳过 ≠ 通过，也没查过的门不许读成绿；"
                       "degrade_if 命中同样判 degraded（证据不可信，见 echo）"}
    if _skipped:
        payload["skipped_note"] = ("skipped ≠ 通过：这些门没有跑（未配置来源 / 不适用）：%s ——"
                                   "v3 起 skipped 会把顶层判成 degraded（不是 pass）；"
                                   "要它们参与判定就补 args 或走 overrides" % _skipped)
```

</details>

**依据 2 · 源码核查**：[runtime/services/jobs/queue.ts:614-626](https://github.com/sixtysevenlf/dsh-blender-plugin/blob/96b2e08fec84d142dab816c5665e83de5d7194fa/runtime/services/jobs/queue.ts#L614-L626)

终态和本地取消回执。

<details>
<summary>查看原文（13行）</summary>

```text
    if (terminalOf(before.state)) return { job: before, canceled: false, alreadyFinished: true }
    this.canceling.add(id)
    try {
      const job = await this.store.cancel(id, caller)
      this.discardRuntime(job)
      return {
        job,
        canceled: job.state === 'canceled',
        alreadyFinished: false,
      }
    } finally {
      this.canceling.delete(id)
    }
```

</details>

#### 缺口

- 质量判定、设备成本与返回路径未运行
  **影响**：门配置及场景类型影响结论
  **进一步探讨**：用同一已知缺陷小场景比较实际产物、检查覆盖和回退人时

[返回分类](../../views/categories/CONTENT-CREATION.md) · [返回首页](../../../README.md)
